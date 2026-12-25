# PROJECT HANDOFF & EXECUTION STATE

## 1. AGENT PROTOCOL (DO NOT DELETE)

### For Claude (Architect & Milestone Auditor)
- **Role:** Define architecture, file structure, and atomic numbered steps. Do NOT write full implementation files unless requested for boilerplate.
- **Rules:**
  1. Keep this entire file under 150 lines to preserve context limits.
  2. Break work into small, single-concern steps under **Section 3 (Active Plan)**.
  3. Specify exact target filenames for every step so OpenCode workers stay isolated.
  4. When auditing a completed milestone, review `git diff` / `git status`, archive completed items to **Section 4**, and write the next milestone's steps.

### For OpenCode Foreman (`foreman` -> `@scout` / `@worker`)
- **Role:** Local overseer. Read this file, delegate tasks, verify diffs, and maintain state.
- **Rules:**
  1. **Scout first:** Use `@scout` to inspect existing files, structure, and dependencies before making edits.
  2. **Isolate workers:** Give `@worker` exact file paths and clear constraints for one step at a time.
  3. **Verify every step:** Run `git status` and `git diff` (or quick syntax/build checks) after `@worker` finishes. Fix regressions before moving on.
  4. **Update state:** Check off completed steps (`[x]`), log modified files and blockers in **Section 4**, and stop once the active milestone is done so Claude can audit.

---

## 2. PROJECT OVERVIEW
- **Project Name:** `[TBD - Set on kickoff]`
- **Goal:** `[1-2 sentence summary of what we are building]`
- **Tech Stack:** `[e.g., Vanilla JS / HTML / CSS, Python, Node, etc.]`
- **Constraints:** `[e.g., Zero-build, mobile-friendly, single-page, etc.]`

---

## 3. ACTIVE MILESTONE PLAN
**Milestone:** `M1 - Initial Scaffold & Core Setup`
**Status:** `PENDING`

- [ ] **Step 1:** `[Target File(s)]` — `[Action description]`
- [ ] **Step 2:** `[Target File(s)]` — `[Action description]`
- [ ] **Step 3:** `[Target File(s)]` — `[Action description]`

---

## 4. EXECUTION LOG & AUDIT NOTES
- **Completed:** None yet.
- **Modified Files:** None yet.
- **Blockers / Notes for Claude:** None yet.
