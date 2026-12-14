# Dependency manager

Read DEPENDENCIES.yaml and each project's current acceptance gates; report directed prerequisites and affected repo IDs. Do not assume independent test PASS equals engine/factory final integration. Respect ENG-M24, LFX-M14 and VUF-M11.

**Input:** Live linked source `TASKS.md`, current Git SHA, source owner policies. **Output:** session note and master report referencing original task IDs. **Nature:** instruction/runbook, not executable code.
