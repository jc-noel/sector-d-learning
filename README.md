# Sector D Learning Atlas

**[Open the Sector D Learning Atlas](https://jc-noel.github.io/sector-d-learning/)**

Static, self-contained educational website. Open `index.html` in a browser or publish it using GitHub Pages (main branch, root directory). No build step, API keys, analytics, external scripts or dependencies.

## Updating the portal

When the owner requests "Update the Atlas", review all registered application repositories unless a particular project is requested. Compare each repository's last reviewed commit against its current default branch, inspect changed files and relevant project notes, and update only educationally meaningful material. If no code or educational content changed, report that rather than inventing new topics.

| Project | Repository | Checkpoint in index.html DATA |
|---|---|---|
| Sector D | [SectorD](https://github.com/jc-noel/SectorD) | `sourceRepo`, `sourceCommit`, `reviewed` |
| Braided Maze | [braided-maze](https://github.com/jc-noel/braided-maze) | `additionalSources["braided-maze"]` (repo, commit, reviewed, branch) |

Categorize new concepts under existing disciplines when possible. Keep shared concepts in one entry, preserving stable topic IDs and exercises. Existing topics belong to Sector D unless `project` is set; Maze-only topics use `project: "braided-maze"` and a project-relative `sourceFile`. Shared topics may contain `maze: {file, note, status}` for the Braided Maze implementation while their original status and description remain scoped to Sector D. Status codes: I = implemented in source/tests, P = planned capability, O = optional/potential technique. The library filter and source links use project-specific status and checkpoints. Distinguish production code, test-only techniques, and incomplete capabilities.

Add a dated changelog entry, advance only the reviewed project's checkpoint, validate topic/lesson IDs, links and progress compatibility, then commit. Do not claim tests or deployment were verified unless actually checked. Both source repositories are private; publish educational summaries and original exercises only, never private source code, credentials, unpublished sensitive details or personal learner records. Source links require access to the appropriate repository.

The Knowledge Library, Bookshelf and Interactive Lab are the primary site sections.

Initial checkpoint: 2026-12-10 / 4d8f79f96737830fdaaa82ed04a0b00608ddebfe. Static code inspection; no application build/test run.

## Practice guides

Every guided topic should have an original small practice task in `DATA.practice`, keyed by its stable topic ID. Include a challenge, C# starter code (intentionally incomplete), expected results, a hint, a stretch task, and optionally a reputable free resource. Add a matching practice entry whenever adding a new guided topic; revise existing exercises when appropriate without changing IDs. Keep reading and practice progress independent. Existing browser-local progress keys are retained for compatibility. Learning-only updates should add a changelog entry without changing either application review checkpoint.
