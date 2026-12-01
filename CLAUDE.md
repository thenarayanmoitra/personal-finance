# Finance tracker: standing rules for every session

This repo is Pratim's personal finance tracker. It holds his real money records. One deployable file, `index.html`, vanilla JS, no build step.

A redesign is in progress. The full brief is `redesign/PROMPT.md`. Read it before any work on the interface.

These rules hold in every session, whatever the task:

1. **Data is never lost, changed or invented.** Do not rename, delete, reshape or repurpose any storage key or field. Amounts are integer paise. See `redesign/DATA-CONTRACT.md`.
2. **Develop only with `?nosync=1` in the address.** Never load the app without it. Never call Supabase. Never push, deploy or upload anything.
3. **No sample or seed data.** Every value in `redesign/screens/` is sample and must never be typed into code. New features start empty.
4. **Everything Pratim sees is editable by him.** No name, list, threshold or record may be fixed in code with no way for him to change it.
5. **Nothing he uses today disappears.** `redesign/FUNCTION-MAP.md` lists every page, sheet and fold that must still be reachable.
6. **His backup file in `redesign/private/` is private.** Never commit it, never print its contents. Report counts and pass or fail only.
7. **Stop and ask** before any migration, any change to sync, security, backup or restore code, any deletion of a function, and any step that could alter stored data.
8. Visible text in the app follows his copy rules: no hyphens, colons, semicolons or dashes, sentence case, plain verbs.

## Compact instructions
When compacting, keep these eight rules, the current phase number from `redesign/PROMPT.md`, the list of additive storage changes made so far, and any open question waiting on Pratim.
