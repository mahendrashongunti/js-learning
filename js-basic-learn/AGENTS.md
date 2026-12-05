# Workspace Context (`js-basic-learn`)

`js-basic-learn/` is the **active working sandbox** inside the parent `js-learning` repository (Vite + Vanilla JavaScript with Yarn).

- Completed tutorials are archived as standalone copies in the parent directory (`../`):
  *(None archived yet — add each completed snapshot directory here.)*
- When referencing prerequisite/base setup from an earlier tutorial, link to its archived directory (e.g., `../<previous-topic-slug>/readme.md`).

---

## Tutorial Session Workflow (For All AI Agents)

Follow this 3-phase workflow whenever the user starts, works through, or completes a tutorial session in `js-basic-learn/`:

### Phase 1: Session Start
Triggered when the user says they are starting a new session (e.g., *"start a new session on `<topic>`"* or *"moving to next session on `<topic>`"*):
1. **Create a feature branch** from `main` named `feature/<topic_slug>` (e.g., `feature/js_variables_scope` or `feature/async-promises`). If the branch already exists and is checked out, stay on it.
2. **Create an empty draft file** `js-basic-learn/readmeCopy.md` (do **not** overwrite `js-basic-learn/readme.md` yet—it holds the previous session's finished guide until this session completes).
3. **Wait for the user to code**: Do **not** implement the tutorial code proactively unless the user explicitly asks you to write code.

### Phase 2: During the Session (Q&A Tracking)
Triggered whenever the user asks questions, shares doubts, or pastes notes/URLs while coding:
1. Answer the question clearly and concisely in chat.
2. **Track the Q&A in `js-basic-learn/readmeCopy.md`**: Append the question and a clear, concise explanation/code snippet under a `## Session Notes & Q&A` section in `js-basic-learn/readmeCopy.md` so no learnings are lost.

### Phase 3: Session Completion & Snapshot
Triggered when the user says *"completed session"* (or *"finish session"* / *"complete readme and create snapshot"*):
1. **Review the actual workspace**: Inspect all new/modified files in `js-basic-learn/src/`, `index.html`, `package.json`, `vite.config.js`, any tutorial URLs shared, and all tracked notes/Q&As in `js-basic-learn/readmeCopy.md`.
2. **Finalize the guide in `js-basic-learn/readmeCopy.md`**: Polish it into a complete, self-contained tutorial README (overview, key concepts, code snippets matching actual `js-basic-learn` files, how to run/test, tracked Q&As integrated cleanly, common traps/FAQs, references, and cross-links to `../<previous-snapshot>/readme.md`).
3. **Replace `readme.md` (no leftover duplicate)**: Move `js-basic-learn/readmeCopy.md` → `js-basic-learn/readme.md`. Never leave `readmeCopy.md` or `readmecopy.md` in `js-basic-learn/` or in any snapshot directory.
4. **Create the standalone snapshot** in `../<topic-slug>/` by copying `js-basic-learn/` while excluding `node_modules/`, `dist/`, `.idea/`, `.yarn/install-state.gz`, `*.iml`, and any temporary files.
5. **Verify builds**: Run `yarn build` in `js-basic-learn/` and verify the snapshot (`yarn --cwd ../<topic-slug> install --immutable` or `yarn build` if dependencies are installed, ensuring `dist/` is cleaned up if untracked/not needed).
6. **Sync repository indexes**:
   - Add the new snapshot link under `## Tutorials` in `../readme.md`.
   - Add the new snapshot directory to `../AGENTS.md` and `js-basic-learn/AGENTS.md`.
7. **Commit & Push**: Stage the changes on `feature/<topic_slug>`, create a clear commit, and push the feature branch to `origin`.
