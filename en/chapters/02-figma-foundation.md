# 2 · The foundation in Figma

**What you will have at the end:** Figma variables organized (colors, spacing, radius, typography and shadows), with dark and light themes, and an icon library ready to use.

## Why this stage exists

Figma **variables** are the design system's **tokens**: named values, such as `color/text/primary` or `spacing/md`. Every piece uses the name, never the raw value.

That's what lets you:

- switch from light to dark theme with one click;
- change a color across the whole product at once;
- carry the same values into code without copying them by hand.

## Step by step

### 1. Create the variables in layers

The organization that worked has two layers:

- **Primitives:** the raw palette. For example, `purple/500 = #7C3AED` and `gray/900 = #111827`. Nobody uses them directly.
- **Semantic:** the meaning. For example, `color/bg/surface`, `color/text/primary` and `color/border/default`. They point to a primitive, and each theme points to a different one.

Then create the collections for **spacing**, **radius**, **typography** (family, size, weight, line height) and **shadow**.

You can create the variables by hand or ask Claude. We did both: we created a base, and Claude reviewed it and pointed out what was missing.

### 2. Ask for a review of what's missing

Before moving on to components, ask Claude to look at the variables with the components you plan to build in mind. In our case, it found:

- a focus state with no color of its own;
- icon sizes with no token;
- a special corner shape with no token at all.

### 3. Link text styles to the variables

Figma's **text styles** (Heading, Body, Caption…) need to use the font variables, not typed values. We forgot this and only found out in a review: the styles had fixed sizes that didn't follow the variables. Ask for this link right at the start.

### 4. Define the themes

In the semantic color collection, create one **mode** per theme, such as Dark and Light. Each semantic variable points to a different primitive in each mode.

For holiday themes, the solution was a separate collection, with only the colors that change (the accent color, for example). The other values stay the same. We ran a pilot with Christmas, approved it, and then created Halloween and New Year.

### 5. Set up the icon library

We asked Claude to bring the whole Lucide library into Figma, as components, organized by the same categories as the library's website. That was more than 2,000 icons on their own page.

From then on, every icon in every component or screen comes from there.

Icons unique to the product, which the library didn't have, were drawn in the same stroke style and kept in a separate category.

### 6. Organize the file

The page structure we used:

| Page | What for |
|---|---|
| **Components** | The components, grouped in sections, each with its documentation |
| **Icons** | The icon library |
| **Screens** | The final screens, desktop and mobile |
| **Assets** | Logos, images, app icons and social media artwork |
| **Research** | References and old screens that served as a starting point |
| **Iterations** | Discarded versions, kept for reference |

## Example requests

```
Review the variables in my Figma file with the components we are going
to create in mind (button, field, card, table, menu). Tell me what is
missing and which names are confusing. Don't change anything yet.
```

```
I want to use the Lucide icon library in this project, always. Bring
the icons into an "Icons" page as components, organized by the
categories on the Lucide website.
```

```
The text styles are not using the font variables. Link all of them to
the family, size, weight and line height variables.
```

```
Besides the Dark and Light themes, I want holiday themes. How do I
prepare the variables for this without duplicating everything? Run a
pilot with Christmas so I can evaluate it.
```

## Watch out

- **No hardcoded values.** If a component has a color typed by hand, it won't change with the theme. Ask for regular reviews: "find values that don't use a variable".
- **Name by meaning, not by appearance.** `color/text/danger` stays correct if red becomes orange; `color/red` doesn't.
- **Test the light theme early.** Several of our contrast problems only showed up in the light theme, after things were done.

---

[← Plan](01-plan.md) · [Next: Components in Figma →](03-figma-components.md)
