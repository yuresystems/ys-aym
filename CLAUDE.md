# CLAUDE.md

## Checks

Before saying a change is done, run `bash scripts/check.sh` (lint, typecheck, tests and build for this stack) and fix what fails. In cloud sessions the Stop hook runs it for you and sends you back if it fails.
Review rules live in `REVIEW.md`. Use the `verify` skill to check a change end to end.
