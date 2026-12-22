# 8 · Social media artwork

**What you will have at the end:** post templates, profile pictures, covers and a share image made with the design system, exported as PNG at each network's correct size with one command.

## Why this stage exists

The brand doesn't live only on the website. Posts and covers made by hand, each one differently, break the consistency the design system built. With artwork made from the same tokens and components:

- whoever creates a post just picks the format and swaps the text and image;
- the result follows the standard automatically;
- under a holiday theme, the artwork changes color along with the site.

## Step by step

### 1. Design the templates in Figma

On the **Assets** page, ask Claude for a post template for each network and each recommended size:

- square and portrait feed;
- stories;
- short video;
- video thumbnail;
- community banner.

Also ask for each network's profile pictures and covers, and the site's share image.

We turned the post into a component with properties (format, title, text, image and button), so content can be swapped without breaking the layout.

### 2. Bring it into code

Each template becomes a piece in code, in its own folder (`apps/social`), using the same tokens and components as the site. Each network's sizes live in a single configuration file, read by the pieces, the gallery and the exporter.

### 3. Export as PNG with one command

A script opens the piece in Chrome with no window and saves the PNG at its final size. For example:

```bash
npm run social -- post --format stories --title "Scheduled maintenance" --text "Back at 2 pm"
```

The file comes out ready to publish.

### 4. Put it in the catalog

The artwork shows up in Storybook in a **Social media** section, so everyone can see the available formats.

## Example requests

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

## Watch out

- **Artwork is an image and doesn't change with the viewer's theme.** Choose one theme (ours was dark) and lock it. We had a post that, when pulled in the light theme, ended up with dark text over the image, unreadable.
- **Each network's sizes are not tokens.** They're requirements of each platform. Keep them in a configuration file and review them from time to time, because networks change.
- **Avoid a single word alone on the last line** of headlines. Adjust the text or the line break.

---

[← Screens in code](07-screens-in-code.md) · [Next: A skill for Claude →](09-claude-skill.md)
