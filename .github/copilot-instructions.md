# AnimalVerse Studio — UI Design Lock

The repository's existing UI is locked by default. Follow the complete mandatory policy in the root AGENTS.md.

Never redesign, restyle, rearrange, resize, replace, add, remove, rename, hide, or reorder visible UI elements without the user's explicit approval for that exact change. Feature requests and bug fixes do not grant UI-change permission.

Prefer non-visual logic fixes and make the smallest possible scoped diff. Do not modify CSS, shared components, layout, design tokens, spacing, typography, colors, icons, buttons, or responsive behavior as collateral work. If a requested fix requires a visual change, stop and explain the exact proposed change; wait for approval before editing.

After changes, inspect the diff and reject unrelated UI changes. Approval for one specific change does not authorize any other UI change. When uncertain, preserve the current UI and ask.
