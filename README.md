# personal-finance
My Finance Tracker

One file: `index.html`. Upload it to the repo to deploy.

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
