# 10 · Publish and share

**What you will have at the end:** version 1.0 tagged, the documentation reviewed, an automated check on every PR, and the team with access and a clear path for their first day.

## Why this stage exists

A design system only one person knows how to use isn't a design system. This stage turns a personal project into something the team adopts.

## Step by step

### 1. Ask for a "ready to share" review

Before inviting anyone, ask Claude for a full audit, as if it were the first person on the team arriving. Ours checked:

- **install from scratch:** does cloning the repository into a new folder and running the install work?
- **commands:** do the scripts generate everything with no difference from what's saved?
- **pages:** do all routes open without errors and without broken elements?
- **catalog:** does Storybook build?
- **security:** is there a password, token or sensitive data in the repository history?
- **documentation:** does the README explain what it is, how to install it and where to start?

The result came with a verdict ("ready, with these open items") and a list of what was missing.

### 2. Review all the documentation

Ask for a review of every document:

- **README:** what it is, how to install, the commands and links to everything else;
- **CONTRIBUTING:** how to work on the project, including a **"First day on the team"** section;
- **roadmap:** the finished stages and the real open items;
- **decisions:** the reason behind each choice;
- **CHANGELOG:** the history of what changed in each version;
- **skill guide.**

Take the chance to remove what's out of scope. We removed an entire stage (an installable app) that was no longer going to happen.

### 3. Turn on the automated check

Create a workflow that runs on every PR and checks:

- the design system rules (the `skill:check` from chapter 9);
- whether the token CSS is in sync with the JSON;
- whether the skill's catalogs are in sync with the code.

If something fails, the PR shows the error and what to do. That way the rules apply to everyone, not just to whoever remembers them.

### 4. Tag version 1.0

Ask Claude to:

1. update the version in the project files to `1.0.0`;
2. close the CHANGELOG for that version;
3. after the merge, create the **tag** `v1.0.0` and a **release** on GitHub with the summary.

The version gives the team a reference point: "this works from 1.0 onward".

### 5. Invite the team

- **GitHub:** under **Settings → Collaborators**, invite each person:
  - write access, for people who will open PRs;
  - read access, for people who will only use it.
- **Figma:** share the file.
- **Catalog:** the Storybook link works with the GitHub account of anyone who has access to the repository.

> **About protecting `main`:** on free GitHub, private repositories don't have rules that stop someone from pushing a change straight to `main`. That requires a paid plan or an organization. Without it, the "everything through PRs" rule is an agreement, written down in CONTRIBUTING.

### 6. Make the first day easy

The simplest message that works for a newcomer:

```
I invited you to the repository [link].
1. Accept the GitHub invite and the Figma one.
2. Clone the repository and open Claude Code in the folder.
3. Ask: "Read the README and CONTRIBUTING and guide me through my
   first day on this project."
```

Since the documentation lives in the repository, the person's Claude reads it and guides them. You don't need to write a separate manual.

### 7. Public or private?

- **Private:** the design system carries the product's identity, or the code is strategic.
- **Public:** you want outside contributions or to show the work.

If you open it up, first ask for a review of what's in the history and choose a license.

## Example requests

```
Do a general review of the project as if you were the first person on
the team arriving. Are we ready to share? Test installing from
scratch, every page, the catalog, and look for sensitive data in the
history. Give me a verdict and the list of open items.
```

```
Review all the documentation and the README. Make sure there's a
first-day-on-the-team section and a usage guide for the skill.
```

```
Create a workflow that runs on every PR and checks the design system
rules, the tokens and the skill's catalogs. Update the version to
1.0.0 and, after the merge, create the tag and the release.
```

```
What instructions can I send to the person I invited? Something short.
```

## Watch out

- **Don't wait for it to be perfect.** Share it with the open items listed. Newcomers help resolve them.
- **The welcome message should be short.** The first version we wrote was too long. The one that worked had three steps.
- **Review permissions.** Write access only for people who will actually open PRs.

---

[← A skill for Claude](09-claude-skill.md) · [Next: Lessons learned →](11-lessons-learned.md)
