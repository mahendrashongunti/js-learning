# Repository Structure & Tutorial Workflow

This repository (`js-learning`) maintains standalone, snapshot copies of each JavaScript tutorial alongside an active working sandbox project:

- **`js-basic-learn/`**: Active working Vite + Vanilla JavaScript sandbox project. New tutorial examples and experiments are developed and tested here first.
- **Tutorial Snapshot Directories** (in the repository root): Completed tutorials are copied from `js-basic-learn/` into dedicated, self-contained directories (`<topic-slug>/`) so each tutorial remains runnable at its own stage.
  *(None archived yet — add each completed snapshot here.)*

## Tutorial Session Lifecycle (For All AI Agents)

1. **Session Start** (when the user starts a new session on `<topic>`):
   - Create/checkout a feature branch from `main` named `feature/<topic_slug>`.
   - Create an empty `js-basic-learn/readmeCopy.md` as the active session draft & Q&A tracker (leaving `js-basic-learn/readme.md` intact until session completion).
   - Do **not** write the tutorial code proactively—wait for the user to code and ask questions.
2. **During Session** (when the user asks questions or shares notes):
   - Answer clearly in chat **and** append the Q&A (question + concise takeaway/code snippet) under `## Session Notes & Q&A` in `js-basic-learn/readmeCopy.md`.
3. **Session Completion** (when the user says *"completed session"*, *"finish session"*, or *"create snapshot"*):
   - Inspect all code/resources in `js-basic-learn/` plus `js-basic-learn/readmeCopy.md` and any tutorial URLs provided.
   - Finalize `js-basic-learn/readmeCopy.md` into a polished tutorial guide, then **move** `js-basic-learn/readmeCopy.md` → `js-basic-learn/readme.md` (never leave `readmeCopy.md` in `js-basic-learn/` or any snapshot).
   - Copy `js-basic-learn/` (excluding `node_modules/`, `dist/`, `.idea/`, `.yarn/install-state.gz`, `*.iml`, and temporary files) into `../<topic-slug>/` (at repo root), verify both build (`yarn build`), and update root `readme.md`, root `AGENTS.md`, and `js-basic-learn/AGENTS.md`.
   - Commit the completed code, docs, and snapshot on the `feature/<topic_slug>` branch and push to `origin`.

## Conventions for Agents

- **No leftover `readmeCopy.md` in snapshots or `main`**: `js-basic-learn/readmeCopy.md` is strictly a temporary in-session draft file; always move it to `js-basic-learn/readme.md` upon completion.
- **Keep root `readme.md` in sync**: When a new tutorial snapshot directory is created from `js-basic-learn/`, add its link under `## Tutorials` in the root `readme.md`.
- **Cross-references**: Tutorial READMEs inside snapshot directories should link to sibling snapshot directories (e.g., `../<previous-topic-slug>/readme.md`) for prerequisite setup rather than stale local files.
