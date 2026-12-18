---
name: primevue
description: PrimeVue v4 component patterns and Tailwind integration. Use when writing or styling PrimeVue components.
---

# PrimeVue v4 Conventions

Assume PrimeVue v4 is installed when answering Vue questions. Use the Composition API with `<script setup>`.

## Usage
- Register components via the PrimeVue plugin or import per component.
- Prefer official presets and theming over hand-rolled overrides.

## Tailwind integration
- TailwindCSS is available; when needed, apply utility classes through the component passthrough (`pt`) or the unstyled/preset mechanism rather than overriding internal DOM.
- Keep utility usage consistent with the project's styling layer.

## API detail
- All documentation must come from the v4 subdomain. Do NOT follow links from the index into `https://primevue.org/...`; that domain serves v5 docs with a different API.
- Enumerate component slugs from the index: `https://v4.primevue.org/llms/llms.txt`.
- Fetch per-component markdown directly from the v4 subdomain: `https://v4.primevue.org/<component>.md` (e.g. `https://v4.primevue.org/button.md`, `https://v4.primevue.org/datatable.md`). Slugs are lowercase, no separator (DataTable -> `datatable`, InputText -> `inputtext`, Navbar -> `menubar`).
- Each component page contains Usage examples plus the Props, Events, Pass Through Options, CSS Classes, and Design Tokens tables.
- Avoid `https://v4.primevue.org/llms/llms-full.txt` unless the entire docs set is genuinely required; it concatenates every page and is far too large for context.
