# Agent dispatcher

Assign one owner specialist per source repository task, provide exact ID/branch/SHA/acceptance/constraints and claim ownership. Max one active writer per repository; independent repos can run concurrently if actual Claude session and permissions support it.

**Input:** Live linked source `TASKS.md`, current Git SHA, source owner policies. **Output:** session note and master report referencing original task IDs. **Nature:** instruction/runbook, not executable code.
