# Development Workflow

## 1. Principles

1.  **Test-Driven Development (TDD):**
    *   Write a failing test before writing any code.
    *   Ensure all tests pass before completing a task.
    *   **Required Coverage:** >80%.

2.  **Commit Strategy:**
    *   **Frequency:** Commit changes ONLY at the end of the entire track.
    *   **Message Format:** `feat/fix(scope): Description`
    *   **Task Summaries:** Include task summaries in the commit message body.

3.  **Push Protocol:**
    *   Automatically push changes to the remote repository ONLY after the track is completed and moved to the archive folder.

## 2. Step-by-Step Process

### Phase 1: Task Execution
For each task in the plan:
1.  **Read Task:** Understand the requirements.
2.  **Write Test:** Create a test case that fails.
3.  **Implement:** Write the minimum code to pass the test.
4.  **Refactor:** Clean up the code while keeping tests green.
5.  **Verify:** Run the full test suite.
6.  **Mark Complete:** Check off the task in `plan.md`.
    *   *Note: Do not commit individual tasks.*

### Phase 2: Track Completion
1.  **Final Verification:** Ensure all tasks are complete and all tests pass.
2.  **Archive:** Move the track folder to the `archive/` directory.
3.  **Commit:** Create a single commit for the entire track.
    *   Message: `feat(track): Complete track <track_id>`
    *   Body: Include summaries of key tasks completed.
4.  **Push:** Push the commit to the remote repository.
    *   Command: `git push origin <branch_name>`

## 3. Review Checklist
- [ ] All tests passed?
- [ ] Coverage >80%?
- [ ] Linter warnings resolved?
- [ ] Documentation updated?