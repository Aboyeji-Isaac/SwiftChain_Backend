# Proof assets

Test-run evidence referenced from pull request descriptions. This branch holds
images only — it is not part of any pull request's diff and is never merged.

Each image is rendered from that run's actual `jest --json` output (test names,
per-test durations and totals are the real values), on a machine without a TTY,
where jest suppresses its own test tree.
