---
id: US-01
title: Cell restart
---
# Cell restart

As an operator I want to restart one cell without touching the rest of the node, so
that a stuck cell comes back quickly.

## Acceptance criteria

AC1. A restart command brings the cell back to service within 5 seconds.
AC2. Active alarms of the cell are still shown after the restart.
