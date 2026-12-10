# EvalHub

A contest platform for college programming clubs with sandboxed code judging.

> Status: in development (started 11 Dec 2026)

## What it does (planned)
- Admins create problems, test cases and timed contests
- Participants submit Python / C++ code
- A worker runs each submission in a locked-down Docker container and stores a verdict
- Live leaderboard (Redis sorted set, rebuildable from PostgreSQL)
- Rate-limited AI hints that never see hidden tests

## Architecture
_To be written on Day 20._

## Local setup
_To be written on Day 20 (target: 5 commands)._

## Design decisions
See [DECISIONS.md](DECISIONS.md).

## Threat model and limitations
_To be written. Built for trusted club use, not the open internet._

## Evaluation results
_Hint evaluation numbers go here on Day 12, measured by you._
