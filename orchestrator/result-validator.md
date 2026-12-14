# Result validator

Compare agent report to original source/commit, real test assertions, screenshots and independent read-only Claude reviewer verdict. Reject stale SHA, fabricated/skipped PASS or missing mobile/native evidence. Notify builder for repairs.

**Input:** Live linked source `TASKS.md`, current Git SHA, source owner policies. **Output:** session note and master report referencing original task IDs. **Nature:** instruction/runbook, not executable code.
