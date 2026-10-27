---
id: US-06
title: Config reload
---
# Config reload

As an operator I want to reload the helper's configuration without a restart, so that
a setting change takes effect at once.

## Acceptance criteria

AC1. The configuration file is read as `key = value` lines.
AC2. A reload with a broken file keeps the running configuration and reports the line.
