# ANIMALVERSE STUDIO — PERMANENT UI DESIGN LOCK

STATUS: LOCKED BY DEFAULT. NO UI REDESIGN WITHOUT EXPLICIT USER APPROVAL.

## Mandatory rules for every contributor and coding agent
1. Preserve the existing UI exactly: layout, page structure, panels, tabs, navigation, component hierarchy, positions, dimensions, spacing, colors, typography, icons, labels, button styles, responsive behavior, and interaction patterns.
2. A feature request or bug report is NOT permission to redesign, restyle, reorganize, modernize, clean up, or optimize the UI.
3. Make the smallest possible change. Prefer logic, state, validation, storage, and backend changes that do not alter the rendered interface.
4. Do not add, remove, move, rename, resize, restyle, replace, hide, or reorder any visible UI element unless the user explicitly approves that exact UI change.
5. Do not change CSS, design tokens, global styles, shared components, page layout, or responsive breakpoints as collateral work. If a functional fix genuinely requires touching these, stop and ask first.
6. Before any proposed UI change, describe exactly which element(s) will change, what will change, and what will remain untouched. Wait for explicit approval before editing.
7. Approval is narrow: permission for one named change does not authorize adjacent, additional, or future UI changes.
8. If the scope is ambiguous or visual impact is uncertain, do not proceed with the potentially visual change. Ask the user.
9. Preserve existing features and behavior. Do not remove functionality to simplify implementation.
10. Before and after any code change, inspect the diff. Reject unrelated UI/CSS changes. Run available tests/build checks.
11. Do not claim a UI lock is technically enforced by this document alone. Treat this as a mandatory contributor/agent policy; repository branch protection and required review should also be enabled in GitHub settings.

## Required change workflow
- Identify the exact requested feature/bug and relevant code.
- Record the current baseline commit.
- Make the smallest scoped change.
- Verify the diff contains no unauthorized UI changes.
- Report changed files, behavior, tests and commit.
- If UI modification is necessary, request approval before making it.

## User authorization phrase
Only a clear, explicit instruction from the user approving a specifically described UI modification authorizes that modification.

DEFAULT: KEEP THE CURRENT UI EXACTLY AS IT IS.
