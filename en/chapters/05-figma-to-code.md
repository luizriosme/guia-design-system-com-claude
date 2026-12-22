# 5 · From Figma to code

**What you will have at the end:** a GitHub repository with the tokens generated from Figma, the icons and the components in code, and a roadmap with the project's stages.

## Why this stage exists

Up to here, the design system only exists as a drawing. In code, it becomes something the product actually uses. And with Figma well organized, Claude can read each component and its documentation and write the equivalent code.

## Quick concepts

- **Repository:** the project folder, with its full history of changes, stored on GitHub.
- **Branch:** a working copy of the project where you make a change without affecting the main version (`main`).
- **Commit:** a "save" with a description of what changed.
- **Pull request (PR):** the request to merge a branch into `main`. It's where the change is reviewed before going in.
- **Merge:** joining the approved branch into `main`.

You don't need to type these commands. Ask Claude ("open a PR", "go ahead and merge"), and it does it.

## Step by step

### 1. Create the repository and the roadmap

Create an empty repository on GitHub, private to begin with, and give Claude the link. Before writing code, ask for a **staged roadmap**: what comes first, what each stage delivers and how to know it's done. Ours looked like this:

| Stage | Delivers |
|---|---|
| 1 · Base | Folder structure, rules, initial documentation |
| 2 · Tokens | Figma variables become CSS |
| 3 · Icons | Icon library in code |
| 4 · Components | The components in code, in batches |
| 5 · Catalog | Storybook published with visual review |
| 6 · Screens | The website's pages |
| 7 · Social media and skill | Exportable artwork and the Claude skill |

The roadmap lives in a file in the repository (`docs/roadmap.md`) and is updated after every finished stage. It's what lets you stop and come back days later without getting lost.

### 2. Organize the folders

The structure we used, in a single repository:

```
packages/ds/        the design system: tokens, styles, components, icons and catalog
apps/site/          the website's screens, built only with the design system
apps/social/        social media artwork
docs/               roadmap and decisions
CLAUDE.md           the project rules
```

The design system is kept separate from the website. That way it stays generic and can be used in other products.

### 3. Bring the tokens from Figma into code

The tokens become **neutral JSON files** (not tied to any platform). A script reads these files and **generates** the CSS with the variables, for example `--ds-color-text-primary`.

The important rule is: **the token CSS is generated, never edited by hand.** If a color changes, it changes in Figma, then in the JSON, and you run the command again.

In CSS, components only use `var(--ds-…)`. Never a hardcoded color or size.

### 4. Bring the icons

A script turns the icons (the library's and your own) into a format the components load by name, like `<ds-icon name="search">`.

### 5. Build the components in batches

In the same order as Figma, one batch at a time, each batch in a PR. For each component, Claude:

1. reads the component and its documentation card in Figma;
2. writes the code as a Web Component (`<ds-button>`, `<ds-field>`…);
3. creates the catalog example (chapter 6);
4. writes a README in the team's language.

This is where the foundation chosen in chapter 1 pays off again. Since the Figma components already followed [Base UI](https://base-ui.com)'s anatomy and states, the code reproduces the same structure:

- the component's parts have the same names;
- the states become attributes the CSS uses (for example, `data-open` or `data-disabled`);
- the keyboard, focus and screen reader announcements follow what its documentation describes.

For each component, Claude reads three sources: the documentation card in Figma (look), the tokens (values) and the Base UI page (behavior). Each component's README points to the reference used, so whoever maintains it knows where each decision came from.

### 6. Review in the browser

After each batch, open the catalog or the page and test:

- click and keyboard (Tab, Enter, Esc, arrows);
- light and dark themes;
- mobile size.

We found several problems this way: an icon that didn't show up in a field, an invisible vertical separator and a corner shape that wasn't applied to a dialog.

### 7. Always work through PRs

Every change follows the same flow:

1. Claude creates a branch;
2. makes the change and checks it;
3. you review;
4. it opens the PR;
5. you approve;
6. it merges.

Nothing goes straight into `main`. The PR history becomes the project's story.

## Example requests

```
I created the repository [link]. Before writing code, build a staged
roadmap to take the design system from Figma to code: what each stage
delivers and how to know it's done. Save it in docs/roadmap.md.
```

```
Let's start the tokens. Read the Figma variables, create the JSON
files and a script that generates the CSS. The generated CSS must not
be edited by hand. Open a PR when you're done.
```

```
Move on to the next batch of components in the roadmap. For each one:
read the "Doc —" card in Figma and the component's page on Base UI,
write the Web Component with the same anatomy and keyboard behavior,
the catalog example and the README. Test the keyboard and both themes.
```

## Watch out

- **One PR per batch, not one giant PR.** Small PRs are easy to review and easy to undo.
- **Check before merging.** Ask "does the code already follow this standard?" before approving. Claude checks and tells you what's missing.
- **When Base UI releases something new,** evaluate before adopting. When we saw a new password field and a new list box in Base UI, we asked Claude to compare them with what we had. We adopted the password field and left the list for when a screen needed it.

---

[← Screens and prototype](04-screens-and-prototype.md) · [Next: Catalog with Storybook and Chromatic →](06-storybook-and-chromatic.md)
