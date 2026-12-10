# Sector D Learning Atlas

Static, self-contained educational website. Open `index.html` in a browser or publish it using GitHub Pages (main branch, root directory). No build step, API keys, analytics, external scripts or dependencies.

## Updating the portal

When the owner requests a review, read the portal's `DATA` object in `index.html` to identify the previous `sourceCommit`. Compare that checkpoint to the current default branch of the private SectorD repository. Inspect changed files and relevant project notes. Categorize new concepts under existing groups or create a new group if necessary. Update descriptions and implementation statuses (`I` = implemented in source/tests, `P` = planned capability, `O` = optional/potential technique). Preserve topic IDs so existing learning progress survives. Add a dated entry at the start of `changes`, update `reviewed` and `sourceCommit`, verify the static site, then commit the revised file. Do not claim tests were executed unless actually run. Do not embed private source code, credentials, or unpublished sensitive details. Public Pages visitors can see learning summaries, repo references and the review checkpoint, but source links require private repository access.

Progress is local to each browser. Export and import via the Updates page to transfer it. The learning path and demonstrations are suggested teaching aids, not project requirements.

Initial checkpoint: 2026-12-10 / 4d8f79f96737830fdaaa82ed04a0b00608ddebfe. Static code inspection; no application build/test run.
