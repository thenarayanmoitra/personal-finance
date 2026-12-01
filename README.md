# personal-finance
My Finance Tracker

One file: `index.html`. Upload it to the repo to deploy.

## v27 (1 Dec 2026), five rooms. On the `redesign` branch, not live yet
- The 13 page rail is replaced by five rooms, each answering one question: Today (can I spend), Activity (where did it go), Plan (is the month on track), Wealth (am I getting richer), Work (did I get paid). A bar at the bottom on the phone, a bar at the top on desktop, with the Add key always there.
- Today has three parts: Now (safe to spend, what needs me, what is next), This month and Review.
- Activity sorts six ways, groups four ways and filters by category, how it was paid, amount, split, fund and needs a tag. Saved views keep any of that under a name. On a wide screen you can tick rows and tag, move or remove them together, or do it from the keyboard.
- Quick add is one sheet with five kinds, sums in the amount, repeat chips for what you log again and again, your own ways to pay, and Save and add another.
- Tag inbox: imported rows the app could only guess at wait there, one at a time, with look alikes tagged together. What the app has learned is a list you can change.
- Plan gains Bills: every dated charge on one list, with the lowest your bank gets if nothing else changes.
- Your lists and rules, in Profile: 56 limits that were fixed in code, the lists that were fixed in code, spending categories with a rename that carries across every record, your name, and a switch for the progress system.
- Tap a main figure to see how it was worked out, down to the entries behind it.
- A new start screen whose three lines tick as the real steps finish.
- Escape closes the sheet in front, not every sheet.
- Nothing from v26 was removed. Add `&ui=old` to the address to see v26 over the same data. That switch stays for this release.
- No change to storage keys, `SCHEMA` (2), `BACKUP_VERSION` (18), sync, merge, encryption, lock, sign in, backups, restore or import parsing. One line was added to `impCommit`. The two tax rebate fallbacks are now in paise. 81 places that held a fixed limit read it from a setting, with the old number as the fallback.
- 201 self tests, the 106 from v26 among them. The golden master in `tests/` compares every stored key and 1,822 figures with v26 on the real backup: 0 mismatches.

**Storage added in v27.** No key is new. Every field is optional, absent on data made before v27, and ignored and carried along by v26.

| Where | Field | What it holds |
| --- | --- | --- |
| an entry in `pf2_lb` | `nt` | 1 while an imported entry still needs a tag. Its category holds the same fallback as before, so no total changes |
| an entry in `pf2_lb` | `pay` | The id of one of your own ways to pay. A label only |
| `pf2_ui` | `actSort`, `actGroup` | The last order and grouping in Activity |
| `pf2_ui` | `views` | Saved views, one record for each under its own id |
| `pf2_ui` | `rep` | Repeat chips you pinned or hid. The chips themselves are worked out, not stored |
| `pf2_ui.set` | `payWays` | Your ways to pay |
| `pf2_ui.set` | `v` | A limit you changed |
| `pf2_ui.set` | `l` | A list you changed |
| `pf2_ui.set` | `gx` | Progress switched off, and trophies you hid |
| `pf2_ui.set` | `who` | Your name, once you change it |
| `pf2_ui.set` | `cloudFull` | The time the app finished making sure every list is in the cloud copy |

**Still to come, each on your say:** release B of the freeze (the built in defaults leave the code, see `redesign/FREEZE.md`), removing `?ui=old` and the old shell, and redrawing the last v26 charts so Chart.js can go.

## v26 (30 Nov 2026), red and white
- Net worth: the Emergency Fund, Travel Fund and any other fund can count themselves. Open Update values, turn on "Count my funds for me" once, and set Cash to only the cash in hand. From then on each fund is its own line that follows the Funds page. The sheet shows the total before you save.
- EMIs and subscriptions: every row has Edit and Remove (Undo brings it back). Subscriptions has its own Add. The edit sheet can remove, or mark an EMI as paid off early.
- Once a year: a list for insurance, domains and memberships, with a heads up three weeks before each renewal. Reminders only, they are not added to monthly totals or safe to spend.
- Charts no longer redraw every time the app checks the cloud or a group is folded. They rebuild only when the numbers change.
- Budget: tap a planned amount to change that line. Search (Cmd K) can add or edit any EMI, subscription, renewal or fund.
- The look: soft grey page with white cards, light page headers in place of the black bands, one red bank card on Today, red marks the page you are on, softer corners. Same eleven colours and three typefaces.
- Dark mode: filter pills, calendar days and a few badges that were unreadable now have proper contrast.
- No change to storage keys or sync. Two new fields inside the existing `pf2_auto` record (`nwFunds`, `yearly`). 106 self tests.

## v25 (24 Nov 2026), the red pen look
- The whole app now follows my brand guidelines. White page, charcoal type, hairline rules, one 4px corner.
- Eleven colours only. Red is kept for the Add button, what is late or over, and three pen marks (the underline under the main figure, the highlighter, the handwritten note).
- Newsreader for titles and big figures, Google Sans Flex for the rest, Caveat for the note.
- The tax pack and the monthly report export in the same style.
- Menu items, page titles, sheet titles, form labels and buttons are in sentence case.
- New icon. Upload `index.html` and the four `FAV` files together.
- No change to data, storage keys, sync, sums or what any button does. Same 92 self tests.

## v21 (30 Oct 2026)
- Sums typed straight into any amount field (150+30, 3x450, 899-10%), with calculator keys on the phone.
- Income can be marked as being for a later month ("Paid early" on Agency, or the chips on the logbook), so an invoice cleared ahead of time ticks off the right month.
- The SIP corpus is a pot of its own on Investments, with a goal that shows on the Goals page.
- Tax: FIRA status per remittance, advance tax instalments, and a one-file year pack for the CA.
- Security: the cloud copy can be sealed with a passphrase (AES-GCM, key derived on the device), plus an optional PIN lock with auto-lock and background blur.
- Sign in to sync (email magic link or 6-digit code) so Supabase row-level security can be turned on; see SUPABASE-AUTH-PLAN.md for the dashboard steps and order.
- Performance page rebuilt to read at a glance; heroes shaped per page; three fonts; flat ink panels; one date style; one notice at a time; settings sheet; phone logging flow.

Test locally with `?nosync=1` so no load touches the cloud.
