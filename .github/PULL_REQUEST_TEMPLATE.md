# Pull request

## What changes

One line per meaningful change, with the issue it closes: `Closes #...`.

## Why

The problem it fixes or the request it answers.

## How I tested it

The exact commands you ran, with their result, and any test added.

## What it looks like

A screenshot for every changed window and state (before and after, light and
dark, a long language and a right-to-left one, phone width for the website),
embedded from the `pr-shots` branch. A change with nothing to see shows its
proof instead (tables, logs) and says so.

## Checklist

- [ ] one coherent change in this pull request
- [ ] `ROADMAP.md` updated: the item moved to done or added, statuses true
- [ ] `cargo build`, `cargo test` and `cargo clippy --all-targets` pass without
  warnings
- [ ] `cargo fmt --all` run
- [ ] `CHANGELOG.md` and the docs updated for user-visible changes
- [ ] no secrets, personal data, generated files or private notes in the diff
- [ ] review comments resolved
