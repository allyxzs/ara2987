# Contributing to ARA 2987 — Home Chronicler · Music at Home

Thanks for helping the Home Chronicler remember the soundtrack of a household.

## Local-first principles
- Works offline from `index.html`; no accounts, no tracking, no required network calls.
- Chronicle entries, tags, people and playlists stay in browser storage on the device.
- Export is explicit and local; never upload a family's diary anywhere.

## Run the tests
```sh
node tests/run.mjs
```
Tests must pass before and after your change. Add a check in `tests/run.mjs` for new strings or chronicling rules (entries, tags, anniversaries).

## i18n parity (EN / PT / ES)
- Every user-facing string in English, Português (pt-BR) and Español.
- Keep `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` in sync: same sections, same meaning, natural wording.

## Making changes
1. Keep changes specific to the Chronicler: entries, milestones, seasons, recaps, consent.
2. Test offline; verify language switching, saved entries and local export.
3. Run `node tests/run.mjs`; describe the memory-keeping improvement and i18n updates.

## Accessibility & consent
Keyboard navigation, visible focus and contrast are part of done. Features naming people must respect consent and easy deletion.
