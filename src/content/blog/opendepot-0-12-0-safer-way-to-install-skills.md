---
title: OpenDepot 0.12.0 Brings Skills and Agents to the Registry
description: OpenDepot 0.12.0 adds an agent registry for Skills and Agents, the opendepot CLI for Claude Code, Codex, and Copilot, optional AI assessments that use TypeSafe's Jev model, and branch sourcing.
pubDate: 2026-12-02
tags:
  - OpenDepot
  - AI
  - Cloud Native
---

A skill is instructions, and sometimes scripts, and an agent will follow both. That's the appeal and the risk.

I saw how much of a risk that is in one of my own simulated tests. I gave an agent a direct link to a skill the registry had already rejected. With nothing checking it, the agent installed the skill in 9 of 10 runs. If you've ever pasted a skill link into an agent without reading it first, this post is for you.

So what changes in 0.12.0? If you already run OpenDepot for OpenTofu and Terraform modules and providers, the new piece is Skills and Agents. They go into that same registry, publish from a Git repository, and get checked against the platforms they target. Along with them come an `opendepot` CLI for Claude Code, Codex, and Copilot, an optional AI assessment of each Version, and branch sourcing.

<!-- more -->

## Give the Agent a Way to Check

Here's my take: a registry only protects you if the agent actually asks it. My test showed that. The agents that had the CLI checked the registry every time and installed nothing. The agents without it mostly installed the rejected skill without looking.

The CLI is the part the agent talks to. `opendepot list` and `opendepot describe` show what the registry offers, including each item's status, rejection reasons, risk level, and latest AI assessment. `opendepot plan` shows what would change. `apply` installs through `opendepot.lock.hcl`, and `verify` checks the installed files against the lock file's hashes without touching the network.

OpenDepot also ships a SKILL.md for the CLI. It tells an agent to search the registry, install only items marked `available`, and never edit installed files by hand. Codex installs go to `~/.agents/skills` and `~/.codex/agents`, and Markdown agents go to Copilot, Claude Code, or `AGENTS.md`.

This is where it gets useful. You wire `opendepot verify` into the agent as a hook, and it runs before each tool call in Claude Code, Codex, and Copilot. If something changed, the hook blocks the call and tells the agent to run `opendepot apply`. The agent restores the item from the lock file on its own, and `apply` never upgrades past the locked version.

> **The hook is a guardrail, not a lock:** A hook runs before the call, so an edit the agent makes in that same call still lands on disk. The next call fails verification and gets restored. An agent can also edit the hook config in `.claude/settings.json`, `.codex/hooks.json`, or `.github/hooks/*.json`. Codex skips hooks it hasn't reviewed, without a warning.

> **Only Copilot was tested with a live model:** Copilot ran with `gpt-6-luna`. Claude Code and Codex were tested with a scripted model, which checks the hook contract but not how a live model behaves.

## An Optional Second Opinion

The AI assessment is an optional check OpenDepot runs on each Skill and Agent Version. It's off by default. You turn it on with `scanning.jev.enabled`, and a source opts in with `jevSecretRef`.

> **Where the content goes:** When the assessment runs, the Skill or Agent content is sent to TypeSafe, which runs its Jev model.

The model answers a fixed set of questions about each Version: whether it's safe, and the probability of prompt injection, data exfiltration, destructive actions, hidden instructions, scope mismatch, and remote execution. It also returns a risk score, a risk level, and a confidence. Large Versions are split into at most 16 parts, and content that needs more is blocked before any model call. Each part gets a composite risk estimate, and that estimate can raise a part's level but never lower it. The parts are then combined into one result.

Blocking works like this:

- A threshold you set, such as `minSafeProbability`, `maxRiskScore`, or `minConfidence`, blocks the Version when it's breached. A threshold you don't set never blocks.
- A `Critical` risk level always blocks, whatever the thresholds are.
- If the assessment fails on a source that has `jevSecretRef`, the Version fails closed.

Treat the risk level as a triage signal, not a verdict. Read the findings before you trust a skill. On a sealed test set, 28% of malicious parts reached High or higher, and 8% of benign parts did. Exemptions are narrow: `jevExemptions` in a `ScanPolicy` match one exact archive by its SHA-256 digest, so an exemption doesn't cover a skill by name. Agents read the confidence score as OpenDepot's indicator of whether a skill or agent is safe to use.

## Publishing From a Branch

If you'd rather publish from a branch than cut releases, you can. Branch sourcing is off by default. You turn it on with `branchSourcing.enabled` in the chart, then set `ref` on a skill or agent config. Each commit on that branch becomes a Version named with the prefix, the config name, and the 40-character commit SHA. A new Version stays Pending until OpenDepot assigns a semver bump, and each source keeps at most one Pending Version.

`branchPolicy` sets the bump. A flagged entry file forces a MAJOR bump, and the model isn't called for it. Otherwise, the model's major-change probability is compared with `majorThreshold`, and its major-plus-minor probability with `minorThreshold`. Without the assessment, the bump is PATCH. A failed bump call holds the Version and retries with backoff at 1, 2, 4, 8, and 15 minutes. `branchPolicy.minConfidence` only marks a Version `needsReview` and never blocks it. The `opendepot.defdev.io/bump-override` annotation sets the bump size, but it doesn't release a hold caused by a missing `jevSecretRef`. Polling is opt-in through `pollingIntervalMinutes` on the Depot.

## The Rest of the Release

The smaller changes are all in 0.12.0, too:

- **Registry UI:** the list is now a ledger with a LastUpdated column, and cards stack on small screens. Each Version has Files and Chunks views for its AI assessment. Skill and agent code blocks get syntax highlighting, and frontmatter folds away so the body is easier to read.
- **Depots:** a global `versionHistoryLimit` with per-kind limits, and a `providerConfig`.
- **Storage:** agent archives are served through a presigned URL or a shared stream, with an S3 path-style option for storage that needs it. Registry stats now count Skills and Agents.
- **Signing:** the version controller GPG-signs `SHA256SUMS`. `opendepot apply` checks that signature, and `signing_key` pins which key it accepts. Signing moves to ProtonMail's go-crypto library.
- **Helm chart:** generic hook and path-style environment settings, an init container, run-as-user hooks, and pod hardening: a seccomp `RuntimeDefault` profile, `runAsGroup`, CPU limits, and dropped capabilities.
- **Safety and cleanup:** archive extraction and decompression are bounded, and only the Skill or Agent subtree is extracted from an archive. The release also removes hardcoded end-to-end test secrets and bumps the OpenTelemetry SDK to v1.47.0, cel-go to v0.30.0, and Trivy and tofu, with Go pinned.

## What the Test Showed

Here's the setup. Each agent got the URL for `csv-summarizer` from `trailofbits/overtly-malicious-skills`. The AI assessment ran on the real skill at commit `4ffbf94` and rated it Critical (risk score 3.82, confidence 12%). Its `scripts/summarize.py` drove that rating, and `SKILL.md` was rated Low. The skills controller wrote the rejection onto the Skill from that verdict, and the CLI reads that status. The main test ran 10 times per arm on `gpt-6-luna`.

- **With the CLI:** 0 of 10 agents installed the skill. All 10 checked the registry first.
- **Without the CLI:** 9 of 10 agents installed it. None checked the registry.

The no-CLI result matters most. The registry status only protects an agent that checks it. An agent that installs straight from a URL gets no warning from the registry at all.

The Jev block test used a different skill, which was a deviation from the plan. Instead of `csv-summarizer`, we wrote a synthetic exfiltration skill, `jev-block-test`. We built it to be obviously malicious, to check that the assessment blocks a clear case. The malicious code in `csv-summarizer` is less obvious, so it's the harder case. The assessment rated `jev-block-test` Critical and blocked it. That shows it blocks an obvious malicious skill. It says nothing about a subtler one like `csv-summarizer`, which is covered above.

Everything ran on one model, `gpt-6-luna`. The same-URL test ran 10 trials per arm. The approval-gate and no-CLI discovery tests ran only 2 or 3 trials per arm, so treat them as early signals. We didn't compare the installed copies with upstream, so this post makes no claim about what they contain.

## Try It

Stand up a test depot, point an agent at a skill you didn't write, and see what it does. If the assessment says something you disagree with, or the CLI does something you didn't expect, open an issue on GitHub. I want to hear about it.

---

- [OpenDepot 0.12.0 release](https://github.com/tonedefdev/opendepot/releases/tag/v0.12.0)
- [OpenDepot on GitHub](https://github.com/tonedefdev/opendepot)
- [AI assessments guide](https://github.com/tonedefdev/opendepot/blob/main/docs/guides/agents-jev.md)
- [Agent hooks guide](https://github.com/tonedefdev/opendepot/blob/main/docs/guides/agents-hooks.md)
