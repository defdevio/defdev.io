---
title: "OpenDepot 0.12.1: Closing a Provider Immutability Gap After the HashiCorp CI Attack"
description: How a conversation about the HashiCorp CI incident exposed a missing immutable flag on OpenDepot Providers, what shipped in 0.12.1 to fix and harden it, and why running your own mirror matters.
pubDate: 2026-12-09
tags:
  - OpenDepot
  - OpenTofu
  - Terraform
  - Kubernetes
  - Cloud Native
---

Yesterday, [The Hacker News reported](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html) that HashiCorp restricted new releases and urged users to pause automated upgrades for Terraform, Vault, and its other products after a CI compromise (`HCSEC-2026-64`). Two HashiCorp automation accounts (`hc-github-team-secure-vault-core` and `hashibot-web`) pushed credential-stealing branches to 12 GitHub repositories, including Vault, Packer, and the Terraform providers for AWS, Google Cloud, and Azure. In one job, release and signing credentials ended up written into downloadable workflow artifacts.

I was talking about it with someone I work with and told them we would have been protected had we been using my registry. Then I went and checked OpenDepot's API types just to be sure. Turns out I had added `immutable` to Modules, Skills, and Agents, every single resource *except* Providers.

> Yea, that's not ideal.

I'll be honest, my first thought was to use this incident as a bit of positive advertising to show how OpenDepot handles this differently than the SaaS solutions. Instead, I got humbled pretty quickly. Everyone makes mistakes, and with how fast things are moving in the AI world right now, we're all in this together and should support each other even when we end up with egg on our face.

> I raise a glass to all the engineers working overtime at HashiCorp at this moment to make things right 🍻

So I fixed it right away. OpenDepot `0.12.1` ships today with `immutable` support for `Provider` resources and `Depot` provider defaults, along with three checksum-verification hardening fixes I caught while auditing the provider sync path.

<!-- more -->

## What Happened and Why a Mirror Matters

HashiCorp stated that so far it has found no evidence that published community or enterprise releases were compromised, which is good news. Still, the incident is a reminder of how much trust sits behind a normal `tofu init` or `terraform init` when you pull straight from a public registry.

HashiCorp's own advice is to pause automated upgrades and pin provider versions with dependency lock files. A lock file protects versions you already trust: if an upstream package changes, OpenTofu and Terraform refuse to install it when the hash doesn't match. What a lock file does *not* do on its own is give you a controlled boundary in front of the public registry, or protect fresh checkouts and unpinned CI jobs from whatever happens to be published upstream when they run.

That's the whole point of running a private mirror you control. You decide which provider versions enter your registry, you verify them once, and your teams only ever pull from you.

## The Gap I Missed in OpenDepot

OpenDepot already had `immutable` enforcement for Modules, Skills, and Agents. When `immutable: true` is set, a `Version` records its base64-encoded SHA-256 digest in `status.checksum` on first sync. If a later re-sync downloads different bytes from upstream, the controller rejects it instead of overwriting your stored archive.

Providers were the one resource where I forgot to wire that flag up.

In `0.12.1`, `Provider` resources now support `spec.providerConfig.immutable`, and `Depot` resources support `spec.global.providerConfig.immutable` so you can turn it on once for every provider your Depot mirrors:

```yaml
apiVersion: opendepot.defdev.io/v1alpha1
kind: Depot
metadata:
  name: pinned-providers
  namespace: opendepot-system
spec:
  global:
    providerConfig:
      immutable: true
    storageConfig:
      s3:
        bucket: opendepot-providers
        region: us-east-1
  providerConfigs:
    - name: aws
      namespace: hashicorp
      versionConstraints: "~> 5.80"
    - name: random
      namespace: hashicorp
      versionConstraints: "~> 3.6"
      immutable: false
  pollingIntervalMinutes: 360
```

Precedence works the same way as Modules: an entry's own `immutable` field wins first, then `spec.global.providerConfig.immutable`, and unset defaults to `false`. An explicit `immutable: false` on a single provider overrides a `true` global default.

Enforcement happens per `(provider, version, os, arch)` tuple, so every platform binary is checked on its own. Once `status.checksum` is recorded, any re-sync whose downloaded archive doesn't match is rejected without touching storage or `status.checksum`. OpenDepot sets `status.synced: false` and records the mismatch in `status.syncStatus`:

```text
version is marked immutable: archive checksum doesn't match existing checksum: got '<checksum>'
```

## Three Hardening Fixes That Came Along for the Ride

While I was in the provider sync path adding `immutable`, I audited how checksums get verified end-to-end and closed three more edge cases in `0.12.1`:

- **Pre-upload storage check before `status.checksum` is recorded.** If an earlier sync attempt wrote an archive to storage and stopped before writing `status.checksum`, an immutable `Version` now probes storage before uploading. If an object already exists and its checksum differs (or can't be verified), OpenDepot refuses the sync instead of overwriting it.
- **Fail closed when upstream omits `shasum`.** OpenDepot now rejects a provider download before fetching the archive if the upstream registry metadata doesn't include a `shasum`. This applies to every provider `Version`, whether `immutable` is set or not.
- **Zero-egress storage verification with `status.storageChecksum`.** Instead of reading writable custom metadata (`sha256-checksum` on GCS or container `Checksum` on Azure), `Version` CRDs now include a `status.storageChecksum` field alongside `status.checksum`. On upload, OpenDepot records the backend's native digest: GCS's server-computed CRC32C (`crc32c:<base64>`) or Azure Blob Storage's `Content-MD5` (`md5:<base64>`). On later reconciles and presign checks, OpenDepot reads that digest via metadata calls (`Attrs` on GCS, `GetProperties` on Azure) without downloading the archive. If it matches `status.storageChecksum`, OpenDepot trusts `status.checksum`; if it's missing or doesn't match, OpenDepot falls back to streaming the bytes and computing SHA-256. On S3, OpenDepot checks the `ChecksumSHA256` stored at upload via `HeadObject` and refuses to overwrite an unverifiable object on an immutable `Version`.

> **CRD upgrade required:** Helm does not upgrade CRDs in the `crds/` directory during `helm upgrade`. Apply the updated CRDs before upgrading to `0.12.1` so Kubernetes accepts the new `immutable` fields on `Depot`, `Provider`, and `Version` resources, and keeps `Version.status.storageChecksum` instead of pruning it and falling back to streaming SHA-256 on every check:
>
> ```bash
> helm show crds opendepot/opendepot | kubectl apply --server-side -f -
> ```

## Why Run Your Own Registry in the First Place

Supply-chain incidents like this are exactly why I built OpenDepot in the first place. Instead of letting every developer laptop and CI runner pull directly from the public internet, or paying a steep SaaS bill just to host a mirror, OpenDepot gives you a Kubernetes-native, open-source registry with real guardrails:

- **Controlled ingestion, not blind upgrades.** Declare the exact versions you want with GitOps (`Provider` and `Module` manifests), or use a `Depot` with version constraints so new releases enter your cluster on your terms.
- **No silent fallback to public registries.** OpenDepot implements the Provider Network Mirror Protocol for both `registry.opentofu.org` and `registry.terraform.io`. Keep canonical provider sources like `hashicorp/aws` in your code, point `.tofurc` or `.terraformrc` at OpenDepot, and add `direct { exclude = [...] }` so nothing falls back upstream if a version isn't mirrored.
- **Continuous checksum verification (and GPG signing for your own providers).** The Version controller reconciles storage checksums continuously, and the Server will not serve an archive whose checksum doesn't match. If you also host your own custom providers instead of mirroring upstream ones, OpenDepot can sign their checksum files with your own GPG key.
- **Trivy vulnerability scans before artifacts land.** Run the Trivy-bundled Version controller to scan provider binaries and source code, and configure OpenDepot to block `CRITICAL` and `HIGH` findings from ever reaching your registry.
- **Read-only by design.** The OpenDepot Server has no write endpoints. Every change to what's in your registry goes through Kubernetes RBAC and your normal PR review process, while consumers authenticate via OIDC through Dex with `GroupBinding` rules and native `tofu login` support.

## Try It

If you're already running OpenDepot, apply the updated CRDs, upgrade to `0.12.1`, and set `immutable: true` under `spec.global.providerConfig` on your `Depot` (or per `Provider`). If you're using Azure Blob Storage or GCS, I also recommend running a `forceSync` on your existing modules (and any other previously synced resources) after upgrading so `status.storageChecksum` gets registered on every `Version` for maximum protection and zero-egress verification. If you haven't tried OpenDepot yet, the local quickstart spins up a working registry on `kind` in a few minutes with no cloud account required.

If you run into anything weird with the upgrade, spot another gap I should tighten up, or just want to talk shop about securing OpenTofu and Terraform supply chains, open an issue on GitHub or drop a comment below.

---

- [OpenDepot 0.12.1 release](https://github.com/tonedefdev/opendepot/releases/tag/v0.12.1)
- [Immutability configuration](https://opendepot.defdev.io/docs/configuration/immutability/)
- [Consuming Providers guide](https://opendepot.defdev.io/docs/guides/providers/)
- [Upgrading guide](https://opendepot.defdev.io/docs/upgrading/)
- [Local Quickstart](https://opendepot.defdev.io/docs/getting-started/quickstart/)
- [OpenDepot docs](https://opendepot.defdev.io/docs/)
