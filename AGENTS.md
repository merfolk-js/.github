# AGENTS.md

Guidance for AI agents and contributors working in this repository.

## What this is

The merfolk-js organization's shared GitHub files. Nothing here is built, tested or deployed.

- `profile/README.md`: the org profile shown at <https://github.com/merfolk-js>.
- `FUNDING.yml`: the Sponsor button for every merfolk-js repository without its own.
- `README.md`: this repository's own one-line description.

## The logo is a link into merfolk-js/brand

`profile/README.md` shows the horizontal lockups straight from merfolk-js/brand's `main` branch
(`https://github.com/merfolk-js/brand/raw/main/logo/lockup-horizontal-on-*.svg`). They are links,
not copies, so a change to the lockups there shows up here on its own, but a rename or move there
breaks the profile. When merfolk-js/brand renames or moves a lockup, change the links here in the
same task. merfolk-js/brand's AGENTS.md lists this repository for that reason.

Keep the two lockups as a pair, one for each GitHub theme:

```html
<img src="…/lockup-horizontal-on-light.svg#gh-light-mode-only" alt="merfolk-js" height="72">
<img src="…/lockup-horizontal-on-dark.svg#gh-dark-mode-only" alt="merfolk-js" height="72">
```

Do not use `<picture>` with a `prefers-color-scheme` source. It follows the reader's OS, not
their GitHub theme, so a reader whose two settings differ sees the wrong lockup.

## The project table

The profile's table lists the org's published projects, and mermaid-lint, a sister project in
`jasonworden/mermaid-lint`, below it in words. When a project is added, renamed or retired, update
the table here and the cards in `src/projects.ts` in `merfolk-js/merfolkjs.com` together, so the
profile and the homepage list the same projects.
