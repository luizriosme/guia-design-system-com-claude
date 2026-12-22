# 9 · A skill for Claude

**What you will have at the end:** a skill inside the repository that teaches Claude to build in your design system's standard. Anyone on the team asks for a screen, a flow or a post in plain language and gets something consistent with the rest, without knowing the project in depth.

## Quick concepts

- **Skill:** a package of instructions and reference material that Claude loads when a request is about that subject. It's like a manual it reads before working.
- **Eval (skill test):** an example request with criteria for "what a good result looks like". It's used to check whether the skill actually helps.

## Why this stage exists

`CLAUDE.md` states the rules. The skill goes further:

- **the process:** what to look for before building, how to build, how to check;
- **the catalog:** which components, pieces, tokens and icons exist;
- **the recipes:** how to do each kind of deliverable (public page, form, table, post).

Without the skill, Claude gets a lot right, but it may invent a new look or miss a component that already exists. With it, it looks first and checks at the end.

## Step by step

### 1. Decide where the skill lives

We put the skill **inside the repository** (`.claude/skills/ds/`). Any Claude Code session opened in the folder already loads the skill, and it has access to the real code: it reads the READMEs and copies similar pages, instead of relying on a copy that goes stale.

### 2. Ask for the structure

Our skill has:

```
.claude/skills/ds/
  SKILL.md             the process: understand the request → find what exists → build → check
  references/
    recipes.md         hand-written recipes: page, form, table, post…
    components.md      generated catalog of components
    site.md            generated catalog of site pieces and pages
    tokens.md          generated catalog of tokens
    icons.md           generated catalog of icons
  scripts/
    build-catalog.mjs  generates the catalogs from the repository
    check.mjs          checks whether a file follows the rules
  evals/               test requests and criteria
```

### 3. Generate the catalogs automatically

The catalogs are generated from the repository itself with one command (`npm run skill`). The source of truth stays in the READMEs and tokens, and the skill never goes out of date by accident.

### 4. Create the automated check

A script (`npm run skill:check`) flags what breaks the rules:

- a hardcoded color or size instead of a token;
- an element that doesn't exist in the design system;
- an icon that doesn't exist in the library;
- a framework in the code.

It's there for the skill to check its own work, and for anyone before opening a PR.

### 5. Test with and without the skill

We wrote three test requests: a public page, a logged-in screen and a post. We ran each one **with** and **without** the skill and compared.

- With the skill, all three passed every criterion.
- Without the skill, the result was similar on one of the pages, but without the check at the end.

The test showed where the skill added value (focus and verification), and what to adjust in the recipes.

### 6. Write a usage guide

The skill is for other people to use. Write a short guide (`docs/skill.md`), with:

- what it does;
- how to ask, with examples;
- what happens after the request;
- how to review the result.

## How someone on the team uses it

1. Clones the repository and opens Claude Code in the folder.
2. Asks the way they'd ask a teammate:

```
create the FAQ page, in the same style as the other public pages
```

3. Claude:
   - looks for similar pages and components;
   - builds the page;
   - runs the check;
   - shows the result and what it couldn't verify.

To call the skill directly, start with a slash and its name: `/ds create the page…`.

## Example requests

```
I want a Claude Code skill inside the repository so other people can
build screens, flows and posts in the design system's standard. It
should look for what already exists before building, use only tokens
and components, and check the result at the end. Also create tests
with and without the skill so we can compare.
```

```
Write a guide teaching the team how to use the skill: how to ask, what
happens and how to review.
```

## Watch out

- **The skill doesn't replace human review.** It raises the odds of getting it right, but someone still needs to look at the result in the browser and compare it with Figma.
- **Keep the catalogs up to date.** Put `npm run skill` on the list of things to do when creating a new component. In chapter 10, this becomes an automated check.
- **Test with real requests,** the way the team would ask, not with perfect requests.

---

[← Social media artwork](08-social-media.md) · [Next: Publish and share →](10-publish-and-share.md)
