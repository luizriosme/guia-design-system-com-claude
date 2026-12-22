# Ready-made requests

Every example request in the guide, by chapter. Copy it, replace what's in brackets and adapt it to your project.

## [0 · Before you start](../chapters/00-before-you-start.md)

```
I want to create a design system for my product [describe it in one line].
It will start in Figma and later become code. Before doing anything,
help me understand the stages and what I need to prepare.
```

## [1 · Plan the design system](../chapters/01-plan.md)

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

## [2 · The foundation in Figma](../chapters/02-figma-foundation.md)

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

## [3 · Components in Figma](../chapters/03-figma-components.md)

```
Let's create the design system's components using Base UI
(base-ui.com) as the foundation for anatomy, states, keyboard and
accessibility. The look comes from our variables. Propose a build
order, starting with the simplest ones, grouped in batches. For each
component: variants, sizes, every state (including focus), everything
linked to variables and a "Doc — Name" card next to it, with the link
to the Base UI reference.
```

```
Is there a way to keep both corner styles and choose which one to use
on the button, like a variant? If so, apply the same property to the
other components where it makes sense.
```

```
The component I have selected has low contrast in the light theme.
Fix it using the right variables and check the other components for
the same problem.
```

```
Audit every component: variables, documentation, English names, focus
states and contrast in both themes. Show me the list before fixing.
```

## [4 · Screens and prototype](../chapters/04-screens-and-prototype.md)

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

## [5 · From Figma to code](../chapters/05-figma-to-code.md)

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

## [6 · Catalog with Storybook and Chromatic](../chapters/06-storybook-and-chromatic.md)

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

## [7 · Screens in code](../chapters/07-screens-in-code.md)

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

## [8 · Social media artwork](../chapters/08-social-media.md)

```
Create a post template for every social network we use, in every size
each one recommends, using the design system. Make it a component with
properties to swap the title, text, image and button.
```

```
Based on the selected image, create the profile pictures and covers
for each social network, and the site's share image.
```

```
Bring the social media artwork into code, with a command that exports
the PNG at the right size. Put everything in Storybook in a "Social
media" section.
```

## [9 · A skill for Claude](../chapters/09-claude-skill.md)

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

## [10 · Publish and share](../chapters/10-publish-and-share.md)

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
