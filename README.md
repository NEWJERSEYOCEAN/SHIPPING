NJOS GROUP V21 — 11-Language Switch + 3D Globe Recovery

Fixed:
1. Removed the premature language initializer that stopped app.js with a JavaScript initialization error.
2. The language selector now binds once and updates the current SPA view in place without page reload.
3. Preserves the current page/module and avoids returning to the opening screen.
4. Corrected the Three.js ESM URL used by the interactive globe.
5. Added a local realistic Earth fallback so the globe area never becomes blank if the online 3D engine is unavailable.

Open index.html. For the full interactive 3D globe, keep an internet connection available. The local fallback remains visible if the 3D library cannot be reached.
