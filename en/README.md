# From Figma to code with Claude: a guide to building your own design system

🇧🇷 [Português](../README.md) | 🇺🇸 English

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](../LICENSE)

This guide shows, step by step, how to build a complete design system with Claude's help:

- tokens;
- components;
- screens;
- code;
- a published catalog;
- social media artwork;
- a skill that teaches other people (and other AIs) to build in the same standard.

The components are built on [Base UI](https://base-ui.com), an open, accessible library used as the foundation for structure and behavior. The look is entirely yours.

Everything here comes from a real project, built in a little over ten days by a designer talking to Claude. We tell you the path that worked, the decisions we made, the mistakes that cost us time and the requests that worked, so you can repeat it with your own project.

> The reference project was built in Portuguese, and the [original version](../README.md) of this guide is in Portuguese too. Every request in this translation works just as well in English or any other language.

## Who it is for

For anyone who wants a real design system, even if they have never built one:

- **Design:** you will be able to take what you draw in Figma all the way to code, without depending on someone else for every step.
- **Product:** you will understand the stages, what each one delivers and where the risks are.
- **Development:** you will see how to organize the repository, the tokens, the components and the automated review.
- **People who have never touched any of this:** every new term is explained the first time it shows up, and the [glossary](appendices/glossary.md) collects them all.

You don't need to know how to code. You need to know how to explain what you want and how to review what you get. Claude writes the code, and you decide.

## How to read it

The chapters follow the order in which the work happens. Each one has:

- **What you will have at the end:** the result of the chapter.
- **Why this stage exists:** the problem it solves.
- **Step by step:** what to do, in order.
- **Example requests:** text to paste into Claude and adapt to your project.
- **Watch out:** what went wrong for us and how to avoid it.

If you are in a hurry, read chapters 1 and 11 first. They tell you what to plan and what not to repeat.

## Contents

| | Chapter | What you learn |
|---|---|---|
| 0 | [Before you start](chapters/00-before-you-start.md) | Tools, accounts and how to talk to Claude |
| 1 | [Plan the design system](chapters/01-plan.md) | The base decisions, the component foundation (Base UI) and the rules that guide everything else |
| 2 | [The foundation in Figma](chapters/02-figma-foundation.md) | Variables (tokens), themes and an icon library |
| 3 | [Components in Figma](chapters/03-figma-components.md) | Starting from Base UI, variants, states, accessibility and documentation for each component |
| 4 | [Screens and prototype](chapters/04-screens-and-prototype.md) | Building screens only with components, error cases and the clickable prototype |
| 5 | [From Figma to code](chapters/05-figma-to-code.md) | The repository, tokens in code and the components |
| 6 | [Catalog with Storybook and Chromatic](chapters/06-storybook-and-chromatic.md) | Publishing the components and reviewing visual changes on every change |
| 7 | [Screens in code](chapters/07-screens-in-code.md) | Building the real pages in small batches |
| 8 | [Social media artwork](chapters/08-social-media.md) | Posts, covers and share images generated from code |
| 9 | [A skill for Claude](chapters/09-claude-skill.md) | Teaching Claude to build in your standard, for anyone |
| 10 | [Publish and share](chapters/10-publish-and-share.md) | Version 1.0, automated checks and onboarding the team |
| 11 | [Lessons learned](chapters/11-lessons-learned.md) | What we would do the same and what we would do differently |

**Appendices**

- [Ready-made requests](appendices/requests.md): the requests from every chapter, in one place.
- [Glossary](appendices/glossary.md): the guide's terms, in plain language.
- [Checklist](appendices/checklist.md): a list to track your project from start to finish.

## What the reference project delivered

To give you a sense of scale:

- a few hundred variables in Figma, with light and dark themes and holiday themes (Christmas, Halloween and New Year);
- a single icon library, organized by category;
- 46 components in code, each with documentation, examples and visual tests;
- around 70 website pages, on desktop and mobile;
- artwork for 7 social media formats, exported as PNG with one command;
- a skill that lets anyone on the team ask for a new screen in plain language and get it in the standard.

You don't need to get to all of that. The guide works for a design system with five components or with fifty.

## License

This guide is licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](../LICENSE). You can read, copy, share, translate and adapt it, including for commercial use, as long as you give credit and link to this repository.

The example requests and code snippets can be copied into your own project without giving credit.

## Contributing

Found something confusing, outdated, or that worked differently for you? Open an issue or a pull request. The guide gets better with the people who use it.
