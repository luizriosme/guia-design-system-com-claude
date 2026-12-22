# 4 · Screens and prototype

**What you will have at the end:** every screen of the product in Figma, on desktop and mobile, built only with components, with error cases mapped out and a clickable prototype.

## Why this stage exists

Screens put the design system to a real test. Building a whole page is how you discover:

- the missing component;
- the variant nobody anticipated;
- the spacing that doesn't work on mobile.

Better to find out in Figma than in code.

## Step by step

### 1. Map the screens that exist

If the product already has a website or an old prototype, put screenshots on a reference page (ours was called **Research**). Ask Claude to:

1. list each screen;
2. suggest a build order;
3. say which components each screen will use and which are missing.

### 2. Start with the most important screen

The first screen (in our case, the home page) is the one that changes the most. On it you will:

- create the product's own components (header, footer, main banner, specific cards);
- test layout variations;
- decide patterns that the other screens inherit.

It's worth exploring more than one version. We made a new home page, compared it with the old one and asked Claude to evaluate them against current user experience standards. We adopted the new one and **removed the old one for good**, updating every screen to the new pattern. Keeping two versions "just in case" only creates confusion.

### 3. Separate what belongs to the design system from what belongs to the product

Not every component belongs to the design system:

- **Design system:** generic, useful for any product. Button, field, table, dialog.
- **Product:** carries your business's text, data and rules. A header with your menu, a pricing card, an events banner.

We organized the product ones in their own section ("Site"). In code, this separation becomes two folders (chapter 5). It's what keeps the design system reusable.

### 4. Think about every state of the screen

For each screen, map out:

- **logged in and logged out:** the header and the content change;
- **error cases:** empty field, wrong password, expired code, no connection;
- **empty state:** the list with no items;
- **loading.**

We asked Claude, for example: "on the sign-in screen, map every error case, such as clicking sign in without entering a username or password".

### 5. Do desktop and mobile

For each screen, make both versions. Apply a grid (layout guide) to both and ask Claude to adjust components and screens to respect the margins and columns.

Components that change a lot between sizes (like the header, which becomes a collapsible menu on mobile) deserve their own variants, including the open menu.

### 6. Don't forget the "boring" pages

These are the ones every product needs and nobody designs:

- errors (404, 500, no permission, access blocked);
- maintenance;
- unsupported browser;
- terms of use and privacy.

We made a section just for "Errors and status", and they all use the same components.

### 7. Build the clickable prototype

With the screens ready, we asked Claude to create a prototype on a separate page, connecting the screens and the hover states, **without touching the original screens**. It's for testing the flow with other people before code.

### 8. Prepare the assets

The **Assets** page holds:

- logos and background images;
- app icons for iOS, Android and the web favicon;
- profile pictures and covers for each social network;
- the **share image** (OG Image), which appears when someone pastes the site's link into a chat or social network.

Claude generates size variations from a base image.

## Example requests

```
The Research page has screenshots of the current website. Map each
screen, suggest an order for rebuilding them with the design system
and say which components are missing for each one.
```

```
Compare the current home page with the test version and evaluate
which one better follows modern user experience standards. Recommend
one, then update the other screens to the chosen pattern.
```

```
On the sign-in screen, map every error case and create a screen for
each one in Figma: empty fields, wrong password, locked account,
expired code.
```

```
Create a clickable prototype on the Prototype page connecting the
screens, with the buttons' hover states. Don't change anything on the
Screens page.
```

## Watch out

- **Check each screen's context.** Claude put the logged-in header on the sign-up screen, where the person doesn't have an account yet. This kind of mistake is easy to spot and easy to fix.
- **Ask for a list before building many screens.** "Map and make a plan" before "build everything" avoids rework.
- **Keep discarded explorations on a separate page,** not mixed with the final screens.

---

[← Components in Figma](03-figma-components.md) · [Next: From Figma to code →](05-figma-to-code.md)
