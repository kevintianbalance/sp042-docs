---
id: US-04
title: Heartbeat
---
# Heartbeat

As a supervisor I want each node helper to send a heartbeat, so that a silent helper
is noticed.

## Acceptance criteria

AC1. A heartbeat is sent at a fixed interval, 5 seconds by default.
AC2. Three missed heartbeats raise an alarm.
