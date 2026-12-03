# DermSight reliability pass

## Scope
- Refresh the app in a clean browser session and verify its current behavior before changing code.
- Exercise text chat, image upload, report download, New Consultation, dark mode, and a narrow-screen layout.
- Fix only verified reliability issues in those existing workflows; preserve the clinical design and safe medical guidance.
- Run the existing tests and production build, then recheck the preview and logs.

## Technical details
- Use the live preview and deployed function/storage responses to validate real flows.
- Add focused tests for any changed business or data-safety rules.
- Do not restart the dev server unless diagnostics show it is necessary.