<img src="assets/icon.png" width="128" alt="Spellbook's icon">

# Spellbook

A text expander for your Mac that looks like a book. Type a short trigger and a space in almost any app, and Spellbook replaces it.

| You type | You get |
| --- | --- |
| `/shrug` | ¯\\\_(ツ)\_/¯ |
| `/today` | today's date, in the style you choose |
| `/myip` | your public IP address |

There are three kinds of snippets. **Spells** type fixed text, **charms** are tools with settings, and **hexes** are small scripts you can read and rewrite.

Every feature is free, with no account. The app has no analytics.

Website and help: [spellbook.blisslabs.dev](https://spellbook.blisslabs.dev/)

## Install

```bash
brew install --cask nphardorworse/tap/spellbook
```

Or download it from the [website](https://spellbook.blisslabs.dev/). You need macOS 15 or later, on Apple silicon or Intel.

Spellbook asks for the Accessibility permission, because macOS requires it before an app can notice a trigger and type for you. The [privacy page](https://spellbook.blisslabs.dev/privacy/) says what it sees, what it keeps and when it goes online.

## What this repo is

The app isn't open source. This repo has its [releases](https://github.com/nphardorworse/spellbook/releases) and its [issues](https://github.com/nphardorworse/spellbook/issues), where you can report a bug or ask for a feature.

If a trigger doesn't cast, try the [help page](https://spellbook.blisslabs.dev/help/#not-casting) first.

## Reporting a security problem

Please don't open a public issue. [Report it privately](https://github.com/nphardorworse/spellbook/security/advisories/new) instead. [SECURITY.md](SECURITY.md) says what to include.
