# 7 · Screens in code

**What you will have at the end:** the website's pages in code, matching Figma, on desktop and mobile, built only with the design system's components and ready for the back-end team to connect to real data.

## Why this stage exists

It's the design system's final test. If a whole page can be built only with components and tokens, with no stray CSS and no hacks, the design system is complete. When something is missing, it shows up here.

## Step by step

### 1. Build the site's base first

Before the first page, ask for the structure all pages share:

- **the local server:** a command that opens the site in your browser and reloads when a file changes;
- **the page skeleton:** header, footer, content area, theme;
- **the product pieces:** the components from the "Site" section in Figma (header, footer, banner, cards), each with code, story and README;
- **sample data:** JSON files with realistic content (news, rankings, products). The pages read from there until the back-end exists.

### 2. Build by section, one PR per section

Group the pages as in Figma and do one section per PR:

1. public pages;
2. sign in, sign up, password recovery;
3. lists and rankings;
4. store;
5. logged-in area (in parts);
6. errors and status.

That way each review is a size you can check calmly.

### 3. Compare with Figma, screen by screen

For each page, Claude reads the screen in Figma before building and compares the result afterwards. You check in the browser:

- desktop and mobile;
- light and dark themes;
- do the links and buttons go where they should?
- do the error cases show up?

Examples of what we found this way: menu links that didn't lead to the pages, news category colors that differed between the home page and the list, and a banner whose content was misaligned compared to Figma.

### 4. Leave "hooks" for the back-end

The back-end team will replace the sample data with real data. To make this easier, ask Claude to:

- keep the data in JSON files separate from the pages;
- fire an **event** on every important action (submit a form, buy, sign out), which the back-end can intercept;
- document in the site's README where each piece of data goes.

That way the back-end doesn't need to touch the visuals to integrate.

### 5. Include what the modern web expects

Ask for, on every page:

- a **title and description** for search engines;
- a **share image** (OG Image) and the tags for social networks;
- the site's **icons** (favicon and icons for phones);
- **structured data** for search engines (JSON-LD);
- an **`llms.txt`** file, which explains the site to AIs.

We noted this down during the Figma phase so we wouldn't forget.

### 6. Audit at the end

With every page ready, ask for:

- a sweep of every route (do they all open without errors?);
- a search for stray CSS or values outside the tokens;
- a search for elements that don't exist in the design system;
- a check for broken images.

In our audit, several error pages had their own styles. They were rebuilt using only components.

## Example requests

```
Let's start the screens. First build the site's base: local server,
page skeleton, the pieces from the "Site" section in Figma (with story
and README) and sample data in JSON. Open a PR.
```

```
Continue with the [name] section of the roadmap. For each page: read
the screen in Figma, build it only with components and tokens, check
desktop, mobile and both themes. Tell me what didn't match Figma.
```

```
I'm trying to reach the pages from the header menu and it doesn't
navigate. Check every link on the site.
```

```
Audit every page: routes that don't open, CSS outside the tokens,
elements that don't exist and broken images.
```

## Watch out

- **The back-end may belong to another team.** Our job was to leave the pages ready and the hooks clear. Integration is a separate stage.
- **Product pieces don't move into the design system without thought.** If a piece carries your business's text and rules, it stays in the site. It only becomes a design system component if it's useful for other products.
- **Check on a real phone,** not just by resizing the window, at least for the main screens.

---

[← Catalog with Storybook and Chromatic](06-storybook-and-chromatic.md) · [Next: Social media artwork →](08-social-media.md)
