# AIUXUI Design System

React components generated from the Figma design system and synced to this repo.

## Setup

```bash
npm install
npm run dev
```

## Syncing components from Figma

1. Open your **design system file** in Figma.
2. Run the **Talk to Figma** plugin and join the **default** channel.
3. In Cursor, ask: *"Push the components from the Figma design system to my GitHub repo as React components."*

Components will be added under `src/components/design-system/` and exported from the design system index.

## Project structure

- `src/components/design-system/` – Figma-derived React components
- `src/App.tsx` – Showcase that imports and renders design system components
