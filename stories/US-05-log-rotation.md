---
id: US-05
title: Log rotation
---
# Log rotation

As an operator I want the helper's log to rotate, so that it never fills the disk.

## Acceptance criteria

AC1. The log is rotated when it reaches the size limit.
AC2. Only the newest N rotated files are kept.
