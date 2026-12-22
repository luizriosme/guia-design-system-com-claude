# 3 · Components in Figma

**What you will have at the end:** the design system's components in Figma, with variants, states and short documentation next to each one.

## Why this stage exists

The component in Figma is the "contract" for what will become code. If the variants, states and names are right here, moving to code becomes translation, not invention.

## Step by step

### 1. Start from Base UI

Before drawing the first component, open the [Base UI documentation](https://base-ui.com) (the foundation chosen in [chapter 1](01-plan.md)). For each component, it answers the questions that cause the most rework:

| Question | Where Base UI answers it | What it becomes in your Figma file |
|---|---|---|
| Which components do I need? | The list of components | Your inventory, plus the ones specific to your product |
| What parts is it made of? | The anatomy section | The component's layers, with the same names in English |
| What states does it have? | The state attributes (open, selected, disabled, invalid…) | The `State` variants |
| How does it work with the keyboard? | The accessibility and keyboard section | The "Behavior" part of the documentation |
| What does the screen reader announce? | The accessibility section | The "Accessibility" part of the documentation |

In practice, we asked Claude: "read the component's page on Base UI and build ours with the same anatomy and the same states, using our variables". The result was born with the right structure and with the names the code would use.

Base UI doesn't decide the look. Colors, shapes, sizes and spacing come from your variables. It doesn't limit the inventory either: components it doesn't have (in our case, a 6-digit verification code field) were created following the same way of thinking about anatomy, states and keyboard.

### 2. Ask for a build order

Start from the Base UI list and add what is specific to your product. Components depend on each other. The text field uses an icon, and the login card uses a field and a button. Ask Claude for an order that starts with the simplest ones. Ours looked roughly like this:

1. **Basics:** button, icon, badge, avatar, separator.
2. **Forms:** text field, password, select, checkbox, radio, switch, verification code.
3. **Feedback:** alert, toast, loading indicator, empty state.
4. **Navigation:** tabs, pagination, breadcrumb, menu.
5. **Structure:** card, table, dialog, tooltip.

It proposes a group, you approve, it builds, you review. Then comes the next group.

### 3. Use variants instead of copies

A **variant** is a version of the same component that changes one property. Examples:

- `Variant`: Primary, Secondary, Ghost, Destructive;
- `Size`: sm, md, lg;
- `State`: Default, Hover, Focus, Disabled.

A case that illustrates it well: we wanted buttons with rounded corners and buttons with chamfered corners (cut diagonally). The first idea was to make a new component. The right question was: "can I choose the shape the way I choose Primary or Secondary?". We could: it became the `Shape` property, with the values `Radius` and `Chamfer`. One component, two shapes, and every other component started accepting the same property.

### 4. Link everything to variables

Every color, spacing, radius and shadow in the component needs to use a variable. Ask for this explicitly, and check it afterwards.

We did a spacing review halfway through and found dozens of gaps and paddings with hardcoded numbers.

### 5. Include every state

For each interactive component, ask for the states:

- default;
- hover;
- keyboard focus;
- pressed;
- disabled;
- loading, when it makes sense;
- error, on fields.

The **focus** state is the most forgotten and the most important for people who navigate with the keyboard.

### 6. Document each component

Next to each component, we created a card called **"Doc — Component name"**, with:

- **What it's for** and when to use it (and when not to);
- **Reference:** the link to the component's page on Base UI, when there is one;
- **Anatomy:** the parts of the component;
- **Properties and variants**, with the names that go into code;
- **Behavior:** what happens on click, on keyboard, on error;
- **Accessibility:** contrast, focus, how a screen reader reads it;
- **Code:** an example of how it will be used.

This documentation serves three audiences: the design team, the development team and Claude, which reads the cards before writing the code.

A rule that helped: **every new component gets its documentation card, without having to ask.** Keep this in the project rules.

### 7. Organize in sections

Group the components in numbered Figma **sections** (01 · Basics, 02 · Forms…). With dozens of components, finding things quickly becomes a problem.

### 8. Audit before moving on

When the components are ready, ask for a general review:

- does everything use variables?
- do the anatomy and states match the Base UI reference?
- does every component have documentation?
- do the names follow the English standard?
- are there loose, duplicated or unused components?
- does contrast pass in both themes?

## Example requests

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

## Watch out

- **Review each batch before moving on.** Small mistakes repeat in the next components if they're not fixed early. We had a badge with text that was too dark and an avatar with no image option, and both showed up in the batch review.
- **Watch out for overlapping documentation.** When creating many cards, Claude sometimes places one on top of another. Ask it to check the positioning.
- **Clean up the leftovers.** Test examples and loose instances pile up. Ask for them to be deleted once you approve.

---

[← The foundation in Figma](02-figma-foundation.md) · [Next: Screens and prototype →](04-screens-and-prototype.md)
