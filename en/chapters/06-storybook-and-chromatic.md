# 6 · Catalog with Storybook and Chromatic

**What you will have at the end:** an online catalog with every component, where anyone on the team can see and try each one. Also, an automated visual review that shows what changed on every PR.

## Quick concepts

- **Storybook:** a website with every component in the design system. Each example (a "story") shows the component in one situation: primary button, disabled button, field with an error. You can change the properties on screen and see the result.
- **Chromatic:** a service that publishes Storybook at a link and takes screenshots of every story. On each PR, it compares the screenshots with those from `main` and shows what changed visually. You approve or reject.
- **Secret:** a confidential value (like an access key) stored in GitHub, which automated processes use without anyone seeing it.
- **Workflow:** an automated GitHub process that runs on its own for every PR or change.

## Why this stage exists

Without a catalog, nobody knows what already exists, and each person rebuilds the button their own way. Without visual review, a small CSS change breaks ten components and nobody notices until it's live.

## Step by step

### 1. Set up Storybook

Ask Claude to set up Storybook in the design system package, with:

- a story for each important variant and state;
- a theme switch (Dark and Light) in the catalog toolbar;
- the documentation (the README) shown alongside each component;
- sections organized as in Figma.

Run it on your computer and browse through everything before publishing.

### 2. Create the project on Chromatic

This part is yours, because it involves your account:

1. Sign in to Chromatic with your GitHub account.
2. Create a project linked to the repository.
3. Chromatic shows a **project token**. Copy it.
4. On GitHub, go to **Settings → Secrets and variables → Actions → New repository secret**. Create a secret with the name Claude tells you (for example `CHROMATIC_PROJECT_TOKEN`) and paste the token.

> **Important:** never paste this token into a conversation, a file or a screenshot. If it shows up by mistake, generate a new one in Chromatic and update the secret. Claude doesn't need to see the token: the workflow reads the secret directly from GitHub.

### 3. Create the workflow

Ask Claude for the workflow that publishes Storybook to Chromatic. Ours:

- runs on every PR and every change to `main`;
- **only runs when something visual changes**, which saves snapshots on the free plan;
- re-captures only the affected stories (the feature is called TurboSnap);
- captures each story in the dark theme, the light theme and at mobile size;
- on a PR, visual changes wait for approval; on `main`, they become the new baseline.

### 4. Learn the review cycle

On every PR with a visual change:

1. Chromatic shows the **UI Tests** check as pending.
2. Open the link and look at the screenshots side by side (before and after).
3. If the change is the expected one, **accept** it. If not, reject it, and Claude fixes it.
4. With everything accepted, the PR can be merged.

### 5. Share the link

The Storybook link on `main` is the catalog's address for the team. On the free plan, it's private, and only people with access to the GitHub repository can see it.

## Example requests

```
Set up Storybook in the design system, with a story for each variant
and state, a Dark/Light theme switch and each component's README in
the docs. Organize the sections as in Figma.
```

```
I'm going to publish Storybook on Chromatic. Guide me step by step
through what I need to do in my account and on GitHub, and create the
workflow. The token will go in a secret: don't ask me to paste it here.
```

```
Chromatic is showing this screen [screenshot]. What do I need to do?
```

## Watch out

- **Send screenshots when you get stuck.** While setting up Chromatic, we sent several screens ("now it looks like this"), and Claude guided each step.
- **Be careful with what shows up in screenshots.** Before sending, check there's no token, password or personal data in the image.
- **Keep an eye on the free plan's limit.** That's why the workflow only runs when something visual changes.
- **On `main`, changes become the baseline automatically.** Review carefully on the PR: that's where you approve.

---

[← From Figma to code](05-figma-to-code.md) · [Next: Screens in code →](07-screens-in-code.md)
