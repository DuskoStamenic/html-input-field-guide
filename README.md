# HTML input field guide

A reference to all 22 HTML input types, written with keyboard and screen reader users in mind. Each type has a live demo, practical guidance and markup you can copy.

![The page for the range input: a sidebar listing input types, a working volume slider on a marigold band, and sections on when to use it and accessibility](screenshot.png)

## What each page covers

- **Try it**: a working field that shows the value it would send.
- **When to use it**: what the type is good for, and when another type is the better choice.
- **Accessibility**: labels, hints, error messages and target sizes, with WCAG references where they apply.
- **Keyboard**: the keys that work in the field and what they do.
- **Screen readers**: a typical announcement. Exact wording differs between NVDA, JAWS, VoiceOver and TalkBack.
- **Markup**: the demo's code, with a copy button.
- **Avoid**: common mistakes.

## Start with forms

The introduction covers what every input depends on: labels and hints, grouping, error handling, keyboard navigation, screen readers and touch. Its sample form has working error handling. Submit it empty to see an error summary that takes focus and links to each field.

## Input types

| Category | Types |
| --- | --- |
| Text entry | `text` `email` `password` `search` `tel` `url` |
| Numbers and ranges | `number` `range` |
| Date and time | `date` `time` `datetime-local` `month` `week` |
| Choices | `checkbox` `radio` `color` |
| Files | `file` |
| Buttons | `submit` `button` `reset` `image` |
| Hidden | `hidden` |

Filter the list by type or category in the sidebar. Every type has its own link, such as `index.html#date`.

## Built with

A single HTML file with CSS and JavaScript, no dependencies or build step. Light and dark themes follow your system setting. Type is set in Outfit and Public Sans, loaded from Google Fonts.
