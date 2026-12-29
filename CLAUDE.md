# Inventory

## Current stage: planning

We plan the project in `overview.html` before writing any app code.

## Language

- **UI:** Hungarian only, including exports, print and error messages shown to users.
- **Everything else:** English. This covers code, comments, docs, commit messages and `overview.html`.

## overview.html

`overview.html` in the repo root is both the developer docs and the planning document.
We keep using it during implementation.

- **Standalone:** one HTML file using Vue 3. No build step.
- **Tabs:** starts with Readme, User flows and System architecture. More will be added later.
- **Tab format:** use what suits the content: an interactive chart (draggable, zoomable), a documentation page, or something else.
- **State:** switching tabs or refreshing the page must preserve the selected tab, zoom, pan and similar view state. It is kept in `localStorage` only.
- **Content:** each tab carries the app documentation for its topic.
- **Brevity:** keep visible content BRIEF, with no walls of text. Put extra detail in collapsible sections.
- **Status tags:** mark flows and components as `open`, `decided` or `built`.
- **Editing:** change the `CONTENT` block at the top of the script. There is no in-page editing.
