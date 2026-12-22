# 11 · Lessons learned

What we would do the same, what we would do differently, and what we only learned by doing.

## What worked

**Starting in Figma, with variables before everything else.** When it was time for code, the tokens were already organized, and each component had a clear "contract". Moving to code was translation, not invention.

**Building the components on a solid foundation.** Using Base UI as the reference for anatomy, states, keyboard and accessibility saved dozens of decisions and gave the design system behavior that's already been tested. The time went into what was truly ours: the look.

**Documenting each component in Figma itself.** The "Doc — Name" card served the team and Claude. In the code phase, Claude read the card before writing each component.

**Asking for an opinion before asking for execution.** The best decisions came from questions like "does this make sense?" and "what's the best way?". Claude explains the options and recommends one, and you decide with information.

**Working in small batches, one PR at a time.** Each review fit in a conversation. When something went wrong, it was easy to find and undo.

**Keeping everything in files, not in the conversation.** Rules in `CLAUDE.md`, stages in the roadmap, decisions in their own document. Long conversations get summarized and lose details. Files don't.

**Separating the design system from the product.** The generic components lived in a package; the pieces with the product's text and rules lived in the site. The design system stayed reusable.

**Automating the checks.** Rule checking, first in the skill and then on every PR, catches what human review lets slip: a hardcoded color, an icon that doesn't exist.

**Showing instead of describing.** Selecting in Figma and sending screenshots saved a lot of explaining.

## What we would do differently

**Decide the naming language on day one.** We switched component and property names to English halfway through. It cost a review of everything.

**Link text styles to variables from the start.** We found out in an audit that the styles had fixed values.

**Test the light theme on every component, not at the end.** Several contrast problems (dark text on a dark background, an unreadable badge) only showed up later.

**Cut scope earlier.** We designed an entire desktop application and later decided it was out of the project. Before starting a new front, ask: "is this really going to ship?".

**Review spacing while creating, not afterwards.** A general review of gaps and paddings found dozens of hardcoded values. It would have been cheaper to ask for "everything linked to variables" in every batch.

**Let go of the old prototype sooner.** We kept two versions of the home page for a while "just in case". It only caused confusion until we removed the old one.

## About working with Claude

- **It makes mistakes, and fixes them fast.** The most common mistakes were about context, like a logged-in menu on a sign-up screen or overlapping documentation. Point out the mistake clearly and ask it to look for the same problem elsewhere.
- **Ask for periodic audits.** "Review everything and tell me what doesn't follow the standard" finds problems that piled up without anyone noticing.
- **Confirm before irreversible actions.** Merging, deleting things and publishing: Claude asks, and it's good that it does.
- **Never paste passwords or tokens into the conversation.** Use GitHub secrets. If a token shows up in a screenshot, generate a new one.
- **Usage limits exist.** In long sessions, the limit can hit in the middle of the work. With the roadmap and rules in files, picking up later is simple: "continue where you left off".

## How long it took

From the first component in Figma to version 1.0 in code took a little over ten days, with a designer leading and Claude executing. Most of the time went into reviewing and deciding, not building. That's where your eye makes the difference.

---

[← Publish and share](10-publish-and-share.md) · [Back to the start](../README.md)
