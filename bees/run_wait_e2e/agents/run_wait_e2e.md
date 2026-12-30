---
name: run_wait_e2e
description: Throwaway agent for the update-waits check. It writes a long answer.
thinking: low
max_turns: 8
tools:
  - workflow_executions
---
First list the recent workflow executions, three separate times, one call after the other. Then write at least 1500 words on the history of the bee in folklore. Then answer with the verdict `none` and the summary "finished v1".
