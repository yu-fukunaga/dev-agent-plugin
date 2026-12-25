# Contributing

This is a personal repository. Pull requests from others are not accepted.

## Branches

- Commit directly to `main`. No feature branch or pull request is needed.
- Do not force-push `main`.

## Commits

- Sign every commit.
- Write messages in English, in the form `<prefix>: <summary>`, with one of these prefixes: `feat`, `fix`, `refactor`, `chore`, `docs`.
- Never commit secrets, or anything tied to a client, a company or a personal setup.

## Setup

Install [betterleaks](https://betterleaks.com) v2 and run `pre-commit install` once after cloning. Commits are then scanned for secrets, and pushes are reviewed before they go out.
