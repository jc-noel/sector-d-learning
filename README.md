# Sector D Learning Atlas

**[Open the Sector D Learning Atlas](https://jc-noel.github.io/sector-d-learning/)**

Static, self-contained educational website. Open `index.html` in a browser or publish it using GitHub Pages (main branch, root directory). No build step, API keys, analytics, external scripts or dependencies.

## Updating the portal

When the owner requests a review, read the portal's `DATA` object in `index.html` to identify the previous `sourceCommit`. Compare that checkpoint to the current default branch of the private SectorD repository. Inspect changed files and relevant project notes. Categorize new concepts under existing groups or create a new group if necessary. Update descriptions and implementation statuses (`I` = implemented in source/tests, `P` = planned capability, `O` = optional/potential technique). Preserve topic IDs so existing learning progress survives. Add a dated entry at the start of `changes`, update `reviewed` and `sourceCommit`, verify the static site, then commit the revised file. Do not claim tests were executed unless actually run. Do not embed private source code, credentials, or unpublished sensitive details. Public Pages visitors can see learning summaries, repo references and the review checkpoint, but source links require private repository access.

Progress is local to each browser. Export and import via the Updates page to transfer it. The learning path and demonstrations are suggested teaching aids, not project requirements.

Initial checkpoint: 2026-12-10 / 4d8f79f96737830fdaaa82ed04a0b00608ddebfe. Static code inspection; no application build/test run.

## Practice guides

Every guided topic should have an original small practice task in `DATA.practice`, keyed by its stable topic ID. Include a challenge, C# starter code (intentionally incomplete), expected results, a hint, a stretch task, and optionally a reputable free resource. Add a matching practice entry whenever adding a new guided topic; revise existing exercises when appropriate without changing IDs. Keep reading and practice progress independent. Both are stored locally and included in the schema-1 export (older exports without `practiced` remain supported). Learning-only updates should add a changelog entry without changing the application review checkpoint.

## Curriculum

The [Curriculum](curriculum-chapter-01.html) adds Applied Computer Science with C# alongside the existing reference Atlas. Chapter 1 includes six lessons, practice, quizzes, a cumulative assessment and the Sealed Ruins capstone. Later chapters remain planned. Chapter 1 content has been reviewed; browser and C# execution validation remain pending. It does not establish learner mastery.

Both pages share the original browser-local Atlas study and practice keys, plus `sector-d-learning-curriculum-v1` for separate course progress. The Updates page links to the common progress screen, which exports schema-1 data with an optional `curriculum` extension and accepts older schema-1 exports. Do not publish private learner records or assessment submissions. No application source review checkpoint has changed.
