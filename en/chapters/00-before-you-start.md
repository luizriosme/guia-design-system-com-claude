# 0 · Before you start

**What you will have at the end:** the tools installed, the accounts created and a way of talking to Claude that works.

## What a design system is, in one sentence

It's the set of pieces, rules and documentation that makes everything in a product look like the same family. The pieces are buttons, fields and cards. The rules say which colors, spacing and fonts to use. Instead of redrawing a button on every screen, everyone uses the same button, and when it changes, it changes everywhere.

## The tools

| Tool | What it's for | Does it cost money? |
|---|---|---|
| **Claude**, with **Claude Code** | Talking, planning, creating in Figma and writing the code | Requires a paid Claude plan |
| **Base UI** | The foundation for the components: anatomy, states, keyboard and accessibility for each one. Used as a reference, by reading its documentation | Free and open |
| **Figma** | Designing the variables, components and screens | You can start on the free plan. Some variable features (such as multiple theme modes) may require a paid plan: check first |
| **GitHub** | Storing the code, history and reviews | Free for private and public repositories |
| **Node.js** | Running the project's scripts on your computer | Free |
| **Chromatic** | Publishing the component catalog and comparing visuals on every change | Has a free plan with a monthly snapshot limit |
| **Google Chrome** | Viewing the site and exporting artwork as PNG | Free |

### Claude Code

Claude Code is Claude working directly on your computer. It reads and writes files, runs commands and uses connectors. You can use it in the Claude desktop app (Code tab), in the terminal or inside a code editor.

If you have never used a terminal, the desktop app is the easiest path. You talk to it like a chat, and it shows what it is doing.

### Connecting Figma to Claude

Claude can only read and change your Figma file through a **connector** (also called an MCP). Two kinds help:

- **The official Figma connector:** reads the file, takes screenshots of screens and creates and edits elements.
- **A connector that reads your selection:** with it, you select something in Figma and say "what I have selected". It saves a lot of explaining.

Turn on the connectors in Claude's settings and run a simple test before starting: "list the pages in my Figma file".

## The accounts

Create, or set aside, before you start:

1. A **GitHub** account.
2. A **Figma** account, with the project file created.
3. A **Chromatic** account, signing in with GitHub. You will only use it in chapter 6.

## How to talk to Claude

This matters more than any tool.

**Ask for one thing at a time, but share the bigger goal.** "I want a design system in plain HTML, CSS and JavaScript that will later become code. For now, let's start with the color variables." Claude makes better decisions when it knows where you are headed.

**Ask for an opinion before asking for execution.** The best moments of the project started with "help me understand the best way" or "does this make sense?". It explains the options, recommends one, and you decide.

**Show instead of describing.** Select it in Figma, send a screenshot or paste the link. "The text on the selected card has no contrast in the light theme" is faster than explaining where the card is.

**Review and correct without fear.** Claude makes mistakes. In our project, it put the logged-in menu on a sign-up screen, left dark text on a dark background and stacked documentation cards on top of each other. Just say what is wrong, and it fixes it.

**Ask it to check its own work.** "Review every component and see if any uses a hardcoded value instead of a variable" finds problems you would not see.

**Short answers work.** It often ends with a question or a list of options. "Option A", "yes, go ahead" or "keep it like this" are enough.

## Long conversations and memory

A very long conversation is summarized automatically, and details can get lost. That's why the project keeps what matters in files, not just in the conversation:

- the **project rules**, in a file Claude always reads (chapter 1);
- the **roadmap**, with the stages and what is done (chapter 5);
- the **decisions**, with the reason for each one.

If you need to stop halfway, these files are how you and Claude get back to the right spot.

## Example request

```
I want to create a design system for my product [describe it in one line].
It will start in Figma and later become code. Before doing anything,
help me understand the stages and what I need to prepare.
```

---

[Next: Plan the design system →](01-plan.md)
