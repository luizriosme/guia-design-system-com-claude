# 1 · Plan the design system

**What you will have at the end:** the base decisions made and written down, and a rules file that Claude will follow throughout the project.

## Why this stage exists

Some choices are cheap at the start and expensive later. Renaming a property from one language to another when there are already 40 components and 70 screens means reviewing everything. Deciding up front takes one conversation.

## The decisions worth making now

You don't need to know the answers on your own. Ask Claude to explain each option and recommend one. These are the ones we made, and why.

### 1. Which technology the code will use

We chose **plain HTML, CSS and JavaScript**, with no framework (such as React or Vue). The reasons:

- the site stays lightweight;
- it doesn't depend on a library that may age;
- any developer can maintain it.

The components became **Web Components**: custom HTML elements, such as `<ds-button>`, that work on any page, with or without a framework.

If your team already uses a framework, that's fine. The process in this guide is the same. What matters is deciding first and writing the decision down.

### 2. What foundation the components rest on

Don't start the components from scratch. Choose a mature, accessible **reference component library** and use it as your foundation. We used [Base UI](https://base-ui.com), and it was the decision that gave the project the most confidence.

Base UI is a component library **with no visual style of its own** (called *headless*). It solves the hard, invisible part of each component and leaves the look to you. Its documentation is public and detailed, and that's where we took:

- **the list of components:** which ones exist and which ones a product usually needs (button, field, select, tabs, dialog, menu, tooltip…);
- **the anatomy:** the parts of each component and the name of each one (the trigger, the panel, the icon, the error message…);
- **the states:** open, closed, selected, disabled, invalid;
- **the keyboard:** what Tab, Enter, Esc and the arrow keys do in each component;
- **accessibility:** what the screen reader announces, how focus enters and leaves a dialog.

The look comes from your Figma file and your tokens. The structure and behavior come from Base UI. That way you don't have to invent how a menu should work with the keyboard: you follow a pattern already tested by many people.

**Base UI is a reference, not a dependency.** It's built for React. Since our code is plain HTML, CSS and JavaScript, we didn't install anything from it: we read the documentation and reproduced the anatomy and behavior in our Web Components. If your team uses React, you can use the library itself in your code.

When the reference library releases a new component, it's worth comparing it with what you have. We did that with the password field and adopted what made sense.

### 3. Which language names are written in

We decided:

- **Technical names in English:** components, properties, variants, files and Figma layers. For example, `variant="primary"` and `size="lg"`.
- **Documentation and on-screen text in the team's language** (Portuguese, in our case).

Mixing languages in technical names is confusing. We made this switch halfway through the project, and it cost a full review.

### 4. How Figma names become code

Make the name the same in Figma and in code. `Variant=Primary` in Figma becomes `variant="primary"` in code. That way nobody needs a translation table.

### 5. Who decides when in doubt

Our rule was: **Figma decides the look, the tokens decide the values, and Base UI decides the behavior.** If the code and Figma disagree on how a button looks, Figma wins. If they disagree on a spacing value, the token wins. If the question is what Esc does in a menu, Base UI wins.

### 6. Which themes the product will have

Think now about:

- dark and light themes;
- holiday themes (Christmas, Halloween);
- different brands.

We prepared seasonal themes early. It was easy because all the colors were already variables. If they had been typed directly into the screens, it would have been a huge amount of rework.

### 7. Which icon library to use

Choose **just one**, ideally open and large, and always use it. We used [Lucide](https://lucide.dev). Icons unique to the product (the symbols only it has) live in a separate family, with the same stroke style.

### 8. Minimum accessibility

Define the minimum now:

- minimum **WCAG 2.1 AA** contrast in both themes;
- every control works with the keyboard, with visible focus;
- icon-only buttons have an accessible name.

When it's a rule from the start, Claude checks it on every component.

### 9. What stays out

As important as what goes in. In our project, a desktop application and an installable version of the site (PWA) were dropped along the way. Cutting early avoids spending time on what will not ship.

## The rules file

All of these decisions go into a file called **`CLAUDE.md`**, in the project's main folder. Claude Code reads this file on its own every time it works there. It's how it "remembers" the rules in any conversation, even months later.

A template to start with:

```markdown
# Design system — project rules

## Technical base
- Plain HTML, CSS and JavaScript. No framework in the code that ships to the browser.
- Components are Web Components with the `ds-` prefix (e.g. `<ds-button>`).

## Component foundation
- Base UI (base-ui.com) is the reference for anatomy, states, keyboard and accessibility.
- It is only a reference: nothing from it is installed in the code.

## Tokens
- Color, spacing, radius, typography and shadow come only from tokens.
- In CSS, always use `var(--ds-…)`. Never write a hardcoded color or size.
- The default theme is Dark; Light must also work.

## Names and language
- API in English: components, properties, variants, events, files.
- Documentation and interface text in [your team's language].
- `Variant=Primary` in Figma becomes `variant="primary"` in code.

## Icons
- Only Lucide and the project's own icons.

## Accessibility
- Semantic HTML first.
- Every control works with the keyboard and has visible focus.
- Minimum WCAG 2.1 AA contrast in both themes.

## Design source
- When in doubt: Figma decides the look, tokens decide the values and Base UI decides the behavior.

## Organization
- Every new component gets code, a catalog example and documentation.
```

At the start, while everything is still only in Figma, you can keep these rules in Claude's memory ("remember that…"). Once the repository exists (chapter 5), they move to `CLAUDE.md`.

## Example requests

```
I'm going to create a design system that starts in Figma and later
becomes code. Help me decide: which technology to build the components
with, which language technical names are written in, how Figma names
become code and which component library to use as a reference for
structure and behavior. Explain the options in plain language and
recommend one.
```

```
Based on what we decided, write the project rules in a format you can
always follow. Keep them in your memory and, when we create the
repository, put them in CLAUDE.md.
```

## Watch out

- **Don't skip this stage because you're in a hurry.** Switching the naming language halfway through was the most expensive decision we postponed.
- **Write down the why, not just the what.** Three months from now, someone will ask "why didn't we use React?". The answer needs to be written down.

---

[← Before you start](00-before-you-start.md) · [Next: The foundation in Figma →](02-figma-foundation.md)
