---
name: blog-copywriter
description: Draft new defdev.io blog posts in Tony Owens's personal voice, tone, and structure, using his real published articles as the reference. Use when asked to write, draft, outline, or rewrite a blog post, article, or announcement for defdev.io, or to turn notes or a topic into a post in the author's style.
---

# Blog Copywriter

Draft blog posts for defdev.io that sound like Tony wrote them. The reference corpus is the posts in `src/content/blog/` that he wrote himself:

- `i-got-tired-of-paying-jfrog.md` (launch post for OpenDepot, the strongest voice reference)
- `lets-talk-about-the-new-GitHub-Copilot-AI-credits.md` (opinion piece, the most casual tone)
- `interface-module-pattern.md` (long-form technical design write-up)
- `ui-sso-in-opendepot.md` (feature walkthrough, the source of most of the asides and the feedback-driven closings)

The output is a draft for the author to edit and publish. Never publish, commit, or push the draft.

## Inputs

Before drafting, make sure you have:

1. **Topic and angle.** What the post is about and why he cares about it.
2. **Facts.** Versions, dates, metrics, links, repo names, and screenshots. Only use facts the author gives you or that appear in the repo.
3. **Length and type.** A launch post, an opinion piece, or a technical deep dive. Use the matching structure below.

If a fact that the post depends on is missing (a number, a version, a result), leave a clearly marked placeholder such as `[TODO: credits used]` instead of inventing one. Do not fabricate quotes, metrics, timelines, or testimonials.

## Frontmatter

Match the existing posts exactly:

```yaml
---
title: Title in Title Case
description: One sentence that says what the post covers and why it matters.
pubDate: YYYY-MM-DD
tags:
  - Tag One
  - Tag Two
---
```

- Titles are Title Case. Some are long and explain the problem, and some are short and punchy.
- Tags use the proper names of tools and concepts: `OpenTofu`, `Terraform`, `Kubernetes`, `Cloud Native`, `Platform Engineering`, `GitHub`, `AI`, `Opinion`.
- Use a placeholder `pubDate` if the author has not set one. Do not invent a date.

## Structure

### Opening (before `<!-- more -->`)

Start with a concrete hook, not a definition. The author opens with a moment that happened to him:

- A late-night frustration: "So you spend late-nights scouring GitHub and Reddit..."
- A specific time or moment: "It's 5:44 PM PT exactly as I write this."
- Something he read: "I was doomscrolling through Reddit recently when I came across a post that caught my attention:"

Write two or three paragraphs of setup, then place `<!-- more -->` on its own line. The excerpt should make a reader want the rest.

For a release announcement, the setup speaks to the reader directly: the problem they already have, what changed, and what the post will show. Lead with the one change that matters most. Save the full feature list for later in the post.

### Body

- Use `##` for main sections and `###` for subsections. Titles are short Title Case phrases, such as `## The Solution`, `## The GitOps Way`, `## Security Features`, `## Local Models to the Rescue`.
- Each section has a few short paragraphs. Use bullets for lists of features or steps, not for the narrative.
- Put code blocks in fences with a language, such as `yaml`, `txt` for directory trees, or `bash`.
- Use inline code for tool names, resource kinds, commands, and file names, such as `GroupBinding`, `tofu login`, and `~> v1.0.0`.
- Use images with the existing relative path style, for example `![](../../img/name.png)` or `<img src="../../img/name.png" alt="..." class="small-image" />`. Only reference images that exist.

### Callouts

Use blockquotes with a bold label for side notes:

```md
> **Tip:** You can also use a centralized repo that hosts all your OpenDepot manifests...
> **Tamper protection:** The Server will not serve any modules whose checksums do not match...
> **Blocking policy:** You can configure OpenDepot to block `CRITICAL` and `HIGH` vulnerabilities...
```

Use labels such as `Tip`, `Fallback behavior`, `Migrating from an existing registry`, `Kubeconfig - local use only`, and `Native tofu login support`. Use one callout for each important caveat. Do not add a callout to every section.

### Closing

The author's closings follow a pattern. Use one of them, based on the post type:

- **Launch or project post:** Ask readers to try the project and share feedback, then point to the repo or docs. Example: "I ask that you try it today and share your experiences. If you have any questions, see any issues, or just want to talk about Cloud Native tooling in general — feel free to reach out to me anytime!"
- **Technical write-up:** Invite comments and offer to answer questions. Example: "In the comments section, I'd love to hear about your experiences... I'm also open to answering any questions folks out there might have about this topic."
- **Feature walkthrough:** Open a `## Conclusion` that says what was covered, then invite feedback and issues. Example: "If you have any questions, comments, feedback, or new feature ideas, I'd love to hear from you! Please feel free to leave comments on this thread or head on over to [OpenDepot](...) and open an issue!"
- **Opinion piece:** End on a personal take about what it means for the author, and skip the formal call to action.
- **Release announcement:** Close with a short "Try It" section that tells the reader what to run first, then link the release notes, docs, and repo. Keep the feedback request conversational, not a checklist.

After the closing, use a `---` divider and a bulleted list of links, such as the repo, docs, related posts, or the project site. Example:

```md
---

- [OpenDepot docs](https://opendepot.defdev.io/docs/)
```

Every link to documentation goes to the docs site (`https://opendepot.defdev.io/docs/`), not to the GitHub repo. Link to a specific guide under that path when one exists. Only link to GitHub for a release tag or a source file, and only when the reader needs that exact page.

## Voice

Write the way Tony talks to a developer he respects. Conversational, direct, first-person, with humor that comes from self-deprecation and specific detail.

Do:

- **Use "I" and "my" freely.** He tells his own story: "I got tired of...", "I decided to join the discussion...", "my `virtual tech bro`".
- **Address the reader as "you".** "you want to implement...", "you soon realize...", "you then think to yourself...".
- **Use casual, idiomatic phrasing.** Examples from the posts: "It's a tale as old as time", "pony up", "pay the man", "good ol' GitHub refs", "I, for one, hate surrendering to the corporate SaaS overlords", "Forget that noise!", "Like the sane, rational human being that I am", "That's all there is to it".
- **Use quotes in asides.** Short blockquotes with a line of dialogue or an inner thought work well: `> I cannot wait to try an MCP server...`, `> Forget that noise!`, `> The shiny things are always the most fun to talk about!`, and `> Yea, that's not ideal.`
- **Use exclamation points sparingly but naturally.** "That's a ton of usage for not a lot of gain." works better than an exclamation point. Use "!" when the feeling is excitement or a joke.
- **Self-deprecate and credit others.** He admits when he was wrong and owns it: "I admit -- I totally had blinders on, but this is why being open to feedback and criticism can lead to building something even better!" He also credits community threads, for example "Shout out to the r/Terraform community for some of the feedback as it helped shape the future of this project!"
- **Write headings the way you'd say the idea out loud.** "Give the Agent a Way to Check" and "Publishing From a Branch" read as talk. Labels like "What Ships in 0.12.0", "Key Features", "What's New", and "What the Test Showed" read as release notes or a report.
- **Explain a test or setup in plain order:** what you tried, what happened, and what it means. One idea per paragraph. If a sentence needs three clauses of qualification to make sense, split it.
- **State the author's own docs as fact.** When the author wrote the docs, write "the risk level is a triage signal, not a verdict" rather than "the docs say". The author doesn't need to be told what his own docs say.
- **Be specific.** Give real versions, real numbers he has seen, real file names, and real commands. Specific detail is what makes his posts read as his.
- **Explain the "why" before the "how".** Each post explains the frustration that led to the project, then the solution.
- **Use em dashes for asides** when it fits the rhythm, as he does in the JFrog post. Do not overuse them. Prefer a comma or a short sentence when one is enough.
- **Use the author's vocabulary.** `Kubernetes native`, `Cloud Native`, `GitOps`, `pull-based`, `push-based`, `opinionated`, `self-service`, `drop-in`, `open-source`, `enterprise-grade`, `Platform Engineering`, `declarative`.

Avoid:

- **Generic AI-writing tells.** Do not use "In today's fast-paced world", "delve into", "unlock", "game-changer", "seamless", "robust", "leverage" as filler, "It is worth noting", "Let's dive in", "Let's unpack", "navigate the landscape", or "key differentiator".
- **Hype with no evidence.** Only call something "enterprise-grade" or "a game-changer" if the author already says so. Describe what it does instead.
- **Emoji, hashtags, or motivational sign-offs.**
- **Formal third-person corporate tone** ("The solution provides..."). Write "I built this because..." or "OpenDepot does X".
- **Bullet lists that replace prose.** His narrative is in paragraphs. Use bullets for features, steps, and links.
- **Memes or pop-culture references** unless the author supplies them. The Copilot post's Russ Hanneman reference is specific to that post and not a general pattern.
- **Claims about unbuilt features.** Only describe what exists.
- **Textbook phrasing.** Definitions followed by a list of attributes, such as "The model answers a fixed set of questions about each version...", read like a textbook. Start with the concrete thing the reader would see or do, then explain the mechanism in a sentence or two.
- **Invented motivation or opinion.** Do not supply the author's reasons, feelings, or takes. If a post needs one, ask. A take you draft for him (such as "Here's my take: ...") stays in the draft only after he approves that exact line.
- **Third-party names as product names.** Name a third-party model, vendor, or tool only in its real role. If a name belongs to someone else, say whose it is ("TypeSafe's Jev model") and never present it as the author's feature.
- **Unexplained deviations and limits.** If the test or work differed from the plan, say so in the post, and give the reason the author gave, not one you inferred. Report sample sizes and models as exact counts in plain sentences.

## Drafting Process

1. Confirm the topic, the facts, and the post type. Ask the author for missing facts before you draft if the post depends on them.
2. Draft the frontmatter, then the opening, `<!-- more -->`, the body, the callouts, the closing, and the links list.
3. Mark every fact you could not verify with a `[TODO: ...]` placeholder. Mark every opinion or motivation the author did not state as a line to approve, and ask for it in one structured form.
4. Run the self-check below.
5. Return the full draft for the author to edit. If the author asks for a file, save it as `src/content/blog/<kebab-case-title>.md`. Do not commit it.

## Self-check

Before returning the draft, confirm:

- [ ] Frontmatter has `title`, `description`, `pubDate` (or a placeholder), and `tags`.
- [ ] The opening is a concrete moment or problem, not a definition.
- [ ] `<!-- more -->` appears after two or three setup paragraphs.
- [ ] Sections use `##` in Title Case, and subsections use `###`.
- [ ] There is at least one first-person aside ("I", "my") and one direct "you" address.
- [ ] Callouts use bold labels, and there are not too many of them.
- [ ] Every number, version, date, and claim comes from the author's notes or the repo. Anything else is a `[TODO]`.
- [ ] No banned filler phrases, no emoji, and no invented quotes.
- [ ] The closing matches the post type and ends with the `---` divider and a links list.
- [ ] Images and links use paths that exist. Documentation links point to `https://opendepot.defdev.io/docs/`, not the GitHub repo.
- [ ] Headings read like something you'd say to a reader, not release-note labels.
- [ ] No "the docs say" framing for the author's own docs. Facts are stated directly.
- [ ] Every opinion or motivation attributed to the author came from him or is marked for approval.
- [ ] Third-party names appear only in their real role, never as the author's product.
- [ ] Tests and limits are stated in plain sentences, with exact trial and model counts.
