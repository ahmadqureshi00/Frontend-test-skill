---
name: frontend-hard-test
description: >-
  Universal hard frontend testing script for any web application: ERP, CRM, POS,
  e-commerce, SaaS dashboard, admin panel, booking system, or business website
  with forms. Use whenever Ahmad says "hard test karo frontend ka", asks for a
  hard/full frontend test, a bug hunt, or whole-app frontend QA on any project.
  Walk every screen, element, function and chain as a real user, attack wrong
  inputs, permissions, layout, scroll, devices and silent truncation, and report
  bugs by severity with evidence. Frontend only, plus the frontend link with
  backend and database as the user sees it (data loading, saving, totals,
  chains); never backend core or database structure testing.
---

# Frontend Hard Test

## Standing orders (Ahmad, 2026-12-23)

- When Ahmad says "hard test karo frontend ka" (or asks for a hard/full frontend
  test or bug hunt) on any project, run the full script below, adapted to that
  project: replace the example names (bill, party, product) with the project's
  own names (order, customer, item), map its screens, roles and chains first,
  then follow the phases in order. Do not shrink it to a happy-path pass.
- This skill is a living document. Whenever a new testing technique, bug class
  or check is discovered in any project, add it to the right phase of this
  script in the same round, record it in the repo CHANGELOG, keep the internal
  skill copy and the public GitHub repo copy identical, push the update to the
  public repo, and tell Ahmad in one line what was added. Never put private
  data, credentials, client names or project secrets into the public version;
  generalize the lesson first.
- Copies: internal skill at `~/workspace/custom-skills/frontend-hard-test/`,
  repo package at `~/workspace/frontend-hard-test/`, standalone script at
  `~/workspace/your_files/frontend-testing-script-universal.md`. Update all
  three together so they never drift.

---

# Universal Frontend Testing Script

A complete, reusable frontend testing playbook for any web application:
ERP, CRM, POS, e-commerce, SaaS dashboard, admin panel, booking system,
school/hospital system, or a simple business website with forms.

**Scope rule:** This script tests the **frontend**, and the frontend's link
with the backend and database as a user sees it: data loading, saving,
totals, chains between screens, and what comes back after save. It does
**not** test backend core logic, database structure, schema design, or
server internals. If a frontend test proves data is wrong after save,
record it as a frontend-visible bug and hand it over; do not redesign the
database inside this script.

**How to use:** Follow the phases in order. Do not skip ahead to pretty
screens before inventory, safety, and data setup are done. Every phase has
a purpose, exact steps, what to look at (the "nature" of the check), and
pass/fail signs. A tester or an AI agent can run this script on a totally
different project by replacing the example names (bill, party, product)
with that project's names (order, customer, item).

---

## 1. Purpose and principles

### 1.1 What frontend testing must prove

1. Every screen opens, for every role that should see it, and does not
   open for roles that should not.
2. Every element on every screen works: button, input, dropdown, picker,
   grid, tab, menu, link, icon, checkbox, toggle, date field.
3. Every function works end to end as a chain, not only alone: create,
   save, reopen, edit, print, report, and the next screen that consumes it.
4. Numbers shown are true: totals foot, balances move, reports agree with
   documents.
5. The user is never silently misled: no silent truncation, no fake
   success, no empty list that really means "error", no save that quietly
   does something else (for example opening a preview).
6. Layout is honest on every device: nothing clipped, squeezed, overlapped,
   or unreachable by scroll, keyboard, or touch.

### 1.2 Principles (learned the hard way)

- **Test as the user, not as the developer.** Use the real login, real
  menus, real mouse and keyboard. A check count is not proof; a silent
  failure on the user's screen is a bug, never the user's mistake.
- **Whole-class, not instance.** When one dropdown shows only the first 50
  parties, assume every dropdown does. Fix and retest the class.
- **Happy path last.** Wrong inputs, empty states, slow network, old cache,
  double clicks, and second users find more bugs than correct data.
- **Fresh install, real config.** Test the exact deployment path the user
  runs: fresh login, real environment values, shared secrets wired to
  every service that needs them. A dev fallback that masks missing config
  is a bug hiding place.
- **Reference data is sacred.** Never create test bills in live/reference
  data. Use a scratch copy. Verify record counts before and after.
- **Screenshot evidence.** Open and inspect every screenshot yourself
  before claiming what it shows. Measure geometry (widths, gaps, overflow)
  instead of trusting eyes alone.
- **Honest limits.** If the live app could not run and you only audited
  code, say so. Static audit and live testing are different evidence.

---

## 2. Setup, test data, and safety

### 2.1 Environment checklist

- [ ] Exact build/version under test recorded (commit, build number, date).
- [ ] Deployment path matches production: same compose/config, same ports,
      same environment variable names, secrets present in every service
      that must share them.
- [ ] Fresh login works from a clean browser profile (no saved session).
- [ ] Wrong password shows a clear error, not a silent bounce back to login.
- [ ] Session expiry behaviour known: what happens mid-form when the
      session dies (message, redirect, unsaved work warning).
- [ ] Test users ready for every role: admin, normal employee, restricted
      user (few rights), view-only user, user with zero rights.
- [ ] At least two tenants/companies/branches if the app has them, with
      different data, to test switching and isolation.

### 2.2 Test data plan

Prepare data that exposes bugs, not data that hides them:

| Data kind | Why |
|---|---|
| Small data (1 record) | Empty/near-empty states, singular labels |
| Large data (thousands) | Caps, pagination, search completeness, speed |
| Names starting A and Z | Alphabetical caps (the "only A parties" bug) |
| Long names, Urdu/RTL names, special characters (`%`, `_`, `'`, `&`) | Overflow, search wildcards, escaping |
| Duplicate names, duplicate codes | Picker ambiguity, wrong record opened |
| Zero values, negative values, very large values | Totals, validation, formatting |
| Old dates, future dates, cross-year ranges, leap day | Date filters, as-of reports |
| Records in every status | Status filters, chain rules |

### 2.3 Safety rules

- Writes only on scratch/test data. Read-only checks on reference data.
- Record counts/totals of key tables or lists before testing; verify the
  same counts after, except scratch additions you made on purpose.
- Never test delete/restore/year-end style destructive actions on real
  data. If the app has a never-delete policy, verify delete is disabled
  with a visible reason, including on touch devices (no hover-only text).
- Backup/restore from the UI: wrong file, wrong password, cancelled
  dialog, and failure must fail closed, never proceed unauthenticated.

---

## 3. Inventory mapping (always first)

Before clicking anything, map the whole frontend. Most missed bugs live
on screens nobody listed.

1. **Menu map:** every top menu, submenu, flyout, sidebar item, tab, and
   where each lands. Count them (example: DEFINE 19, TRANSECTION 12,
   VOUCHERS 5, REPORTS 45). A screen not in the map will not be tested.
2. **Route map:** every URL the frontend can open, including detail pages
   (`/sale/123`), print pages, settings, and hidden/admin pages.
3. **Role map:** which roles see which menus; which buttons each role gets
   (add, edit, delete, print, export).
4. **Chain map:** which screens feed which: delivery order to bill, bill
   to payment, purchase to stock, document to ledger to report. Draw the
   chains; Phase 8 tests them.
5. **Element census per screen type:** forms, grids, pickers, reports,
   lists, dashboards. Note shared components (one picker used everywhere
   means one bug everywhere, and one fix everywhere).
6. **Known decisions list:** behaviour that looks like a bug but is a
   decision (never-delete, disabled modules, warn-only vs hard block).
   Do not silently change decisions during testing; report them separately.

Deliverable: an inventory table the rest of the script ticks off.

---

## 4. Static audit (code reading, before live testing)

Static audit finds what live clicking misses, especially silent caps and
permission holes. Read the frontend code (and only the frontend-facing
contract of APIs) looking for:

- **Silent caps:** `slice(0, 50)`, `TOP 50`, `LIMIT 200`, page size used
  as a total. Every cap needs a count, a show-more, or a warning.
- **Save behaviour:** where does save navigate? Save must save and stay
  (or follow the product rule); Preview and Print are separate buttons
  with separate behaviour. Check new vs edit mode differences.
- **Picker scope:** which records each picker may offer (cash leg must not
  offer customers; customer picker must not offer header accounts).
- **Permission checks:** buttons enabled without rights, print/export
  gated only in UI, Ctrl+P bypass, direct URL access.
- **Clear/empty handling:** blank field sent as `undefined` so the old
  value survives while success is shown.
- **Error handling:** failures rendered as empty lists, zero cards, or
  "Loading..." forever; raw server/SQL errors leaked to the UI.
- **Date/time:** UTC vs local timezone (wrong date between midnight and
  5am), culture-sensitive parsing, invalid month returning 500 not 400.
- **Number handling:** float dust, rounding that makes displayed rows not
  foot to the total, discount percent vs amount precedence.
- **Dead controls:** buttons wired to nothing, shortcuts claimed in help
  text but not implemented, menu items disabled for everyone because no
  rights rows exist.

Record each finding with file evidence. Then confirm live in Phase 5 onward;
static findings are suspects, live repro is proof.

---

## 5. Live user testing: shell, login, navigation

Test in this order; later phases assume these pass.

### 5.1 Login and session

- Fresh login, wrong password, empty fields, caps lock, very long input.
- Default selections sensible (company/branch default), all options present.
- After login the landing screen matches the role: employee lands on work
  area, admin tools only for admins, no leftover previous-user data.
- Logout, then Back button: protected screens must not reopen from cache.
- Two tabs, same user: actions in one tab do not corrupt the other.

### 5.2 Menus and navigation

- Every menu item opens the right screen with the right title.
- Flyouts/submenus: open on hover and click, keyboard navigable, never
  clipped at screen edges, never hidden under status bars at short heights.
- Menu at small heights: last items reachable by scroll inside the menu.
- Unsaved form + menu click: warning before discarding; typing in search
  or calculator must not cause false dirty warnings.
- Window/tab behaviour: open, drag, resize, close, tile/split if offered;
  window never sticks flush to the top bar, never escapes the workspace,
  position remembered or reset predictably.
- Company/tenant/branch switch: closes open documents, never carries a
  document id into the new company, lands on a clean workspace, menus and
  rights refresh, failure mid-switch does not split the session.

### 5.3 Record navigation

- First/previous/next/last buttons: correct neighbours, disabled at edges,
  edit rights respected, duplicate document numbers handled.
- Open by number/search (for example F3): found, not-found message,
  wrong-company number rejected.
- Detail screens: same navigation, no stale record after URL change.

---

## 6. Element-by-element checklist (every screen)

For each screen in the inventory, walk every element. This is the
"har chhota element" pass.

### 6.1 Inputs

- Label present, aligned, not overflowing into the input; required marked.
- Type, delete, paste, undo; max length; wrong type (letters in number,
  impossible date, negative where not allowed) gives a clear message.
- Auto-filled values (rate from product, balance from party): fill on
  select, editable after, manual edit not overwritten by a late async
  fill, zero master value falls back sensibly (for example last rate).
- Clear button: clears fully, focus returns sensibly, layout does not jump
  or shrink the input so edges misalign.
- Date inputs: picker opens, manual typing works, timezone correct,
  from-date after to-date validated.

### 6.2 Buttons

- Every button does its named job and only that job: Save saves, Preview
  previews, Print prints, Delete follows policy, Close closes.
- Disabled state when not allowed, with a reason the user can see
  (not hover-only).
- Shape and size consistent: tick/cross compact and square-ish, not tall
  ovals; text fully inside the button, never squeezed or overflowing;
  touch target at least about 40px on coarse pointers.
- Double click / double submit: one record created, button shows busy
  state, second click ignored or safely rejected.

### 6.3 Dropdowns and pickers (highest bug density)

- **Completeness:** all records reachable, not only the first 50/200.
  Show count ("Showing 1,829 of 1,829"), show-more/show-all, or server
  search. Test a Z-name and a middle-name record.
- **Search:** by name, code, phone, and every field the user expects;
  `%` and `_` treated as literal text, not wildcards; fast typing does
  not race (old results never overwrite new); debounce present.
- **Scope:** only valid records offered for that field (see 4).
- **Duplicates:** same-name records distinguishable (code/phone shown).
- **Keyboard:** arrows, Enter, Esc, Tab closes the dropdown, focus lands
  on the next field; hidden clear buttons are not tabbable.
- **Saved value display:** reopening a saved document shows saved names,
  not empty search boxes; code shown if name missing.
- **Load failure:** error message, not an empty dropdown that looks like
  "no data".

### 6.4 Grids and line editors

- Add line, edit line, tick/confirm line, remove line, cancel line (Esc).
- Fixed visible rows (for example 5-6) with internal vertical scroll;
  no horizontal scroll hiding tick/cross; last column wide enough for
  its buttons; buttons fully inside the row.
- Row height even; long names/Urdu text do not double row height or clip.
- Line totals recompute on every change; header totals equal line sums;
  displayed rounded rows foot to the displayed total.
- Validation per line: zero rate/qty warning, missing product/godown,
  stock/credit/date warnings shown once, in one dialog, not double-counted.

### 6.5 Tabs, panels, cards

- Every tab opens, content loads, switching tabs keeps unsaved work or
  warns; tab labels not truncated; active tab obvious.
- Cards/panels: even gaps, aligned edges, equal heights where expected,
  buttons bottom-aligned, no ragged blank columns.
- Stat cards: real numbers; on error show a dash/message, never fake zero.

---

## 7. Forms: create, save, edit, preview, print

Run this for every document/form type (bill, order, voucher, master record).

1. **New form:** defaults correct (date today in local timezone, next
   number shown or "on save", default company/godown).
2. **Fill wrong first:** save empty, save half-filled; every missing field
   named in one clear message; focus moves to the first problem.
3. **Fill correct:** totals live-update; warnings (credit limit, negative
   stock, backdated) warn-and-confirm or hard-block per product rule.
4. **Save:** exactly one record created; success message with document
   number; **stays on the form** unless the product rule says otherwise;
   no surprise preview/print. Save twice quickly: still one record.
5. **Reopen:** every saved value returns exactly, including line names,
   rates, descriptions, links (order number on the bill).
6. **Edit:** change a value, save, reopen; cleared fields stay cleared
   (blank must not resurrect the old value); rename to spaces-only rejected.
7. **Preview:** shows the document as it will print, all lines, totals
   add up, header shows company/date/filters where relevant.
8. **Print:** prints only the document, black on white, no menus/status/
   wallpaper/buttons; grid expands beyond visible rows; repeating headers
   on multi-page; wide tables fit (landscape if needed); row cap, if any,
   is stated on the print itself ("printed X of Y rows").
9. **Export/CSV:** same rows as preview, cap stated, formula-injection
   safe (leading `=`, `+`, `-`, `@` neutralised), filename sane,
   permission required, search/filters honoured.
10. **Delete/cancel:** follows policy; if never-delete, button disabled
    with visible reason; cancel of unsaved work warns.

## 8. Function and chain testing (the heart)

Individual screens passing is not enough. Test chains a real user walks,
on scratch data, verifying numbers at every step.

### 8.1 Chain patterns (adapt names per project)

| Chain | Verify |
|---|---|
| Order -> Bill | Lines/customer preload, link saved, same order cannot be billed twice, party mismatch blocked |
| Bill -> Payment | Due list shows bill, partial payment reduces due, over-allocation blocked incl. duplicate lines, full payment removes from due |
| Purchase -> Stock | Stock increases by qty, rate/cost updates, product ledger agrees |
| Sale -> Stock/Ledger | Stock decreases, customer balance increases by net, ledger drill opens the right document |
| Return -> Original | Return links original, stock/balance reverse correctly |
| Master -> Document | New party/product appears in pickers immediately, edited name shows everywhere |
| Document -> Report | Report totals move by exactly the document amount, filters include/exclude it correctly |
| Voucher -> Ledger | Both legs post, balanced totals, cash/bank leg scope enforced |

### 8.2 Chain rules to attack

- Repeat conversion (same order billed twice, same PO converted twice).
- Broken links: clear the link field, does it unlink? Edit the source
  after conversion, does the target stay consistent?
- Cross-tenant links: document from company A referenced in company B.
- Backdated documents in closed periods; documents after "as-of" date
  leaking into as-of reports; cross-year ranges dropping rows.
- Totals truth: opening balance excluded from period totals; shared
  accounts not double-counted; running balance scoped per godown/branch.
- Drill-down keys: clicking a ledger row opens that exact document,
  every document type, not dead text.

## 9. Lists, search, filter, sort, pagination

- List loads with correct count; count matches rows reachable by paging.
- Search finds records beyond the first page and beyond alphabetical caps.
- Filters combine correctly; undeclared/hidden filters never silently
  narrow results; clearing a filter restores full list.
- Sort ascending/descending, stable with duplicates.
- Pagination: first/last/prev/next, page size change, total pages true,
  deep page after deletions does not strand the user.
- Silent truncation anywhere (list, export, print, due list) is a bug
  unless a visible notice states the cap and the true total.
- Row actions (view/edit/print) open the correct record; edit form
  scrolls into view and takes focus, click never looks dead.
- Empty result vs error vs still-loading are three different, clear states.

## 10. Reports (frontend view)

For every report in the inventory:

1. Opens with sensible defaults; required selectors cannot be left in a
   broken blank state; selectors complete (all parties, Z-name test).
2. Run with narrow and wide ranges; cross-year; from after to validated.
3. Totals foot to displayed rows; subtotals labelled partial if partial;
   grand total visible/sticky while scrolling; show-more/show-all honest.
4. As-of reports exclude future events; aging buckets never negative;
   grouping does not merge distinct parties.
5. Drill-down from report rows opens correct documents.
6. Print/CSV per 7.8/7.9, including permission and cap notices.
7. Header states company, period, filters, row count, as-of date.
8. Restricted user sees only granted accounts/parties; all-party reports
   denied; restriction applied before any cap, not after.

## 11. Permissions from the frontend

- Menu visibility, button enablement, and direct-URL access agree with
  rights. A button that lets the user do all the work then fails with 403
  is a bug; gate it in the UI and on the server.
- Print, export, search, and view are separate rights; test each.
  Ctrl+P must not bypass a missing print right.
- Revoking the last grant must not silently grant everything
  ("no grants = unrestricted" trap); confirm dangerous changes.
- Pending selections (account chosen for user A) must clear when switching
  to user B, so rights never land on the wrong person.
- Rights changes apply without stale menus; failed rights fetch shows an
  error with retry, not "everything disabled forever".
- Tampered URLs (other company id, `0x2`, `1e2`, duplicate parameters)
  are rejected, never honoured.

## 12. Layout, spacing, scroll, overflow

The pixel pass. Measure, do not eyeball only.

- **Gaps:** consistent spacing scale; stacked fields have the same gap as
  grid fields; input edges align in a column; clear buttons do not shrink
  inputs out of alignment.
- **Shape:** buttons consistent radius/size; no pill borders where the
  design forbids them; tick/cross not stretched; text inside buttons.
- **Truncation:** long labels/names ellipsize or wrap by design, never
  overlap the next field; tooltips where truncated.
- **Scroll:** exactly one main scroll container per screen; every control
  reachable by wheel, scrollbar, and keyboard at short heights
  (1366x660) as well as tall; sticky headers/footers/pagers do not cover
  rows; no triple nested scrollbars; scroll cue visible when content
  continues.
- **Overflow:** no horizontal page scroll at 360/390/430/768/1366/1440;
  action columns reachable on mobile (sticky if needed).
- **Window behaviour:** floating windows keep a gap from the top bar,
  drag clamped inside workspace, never full-screen unless designed.
- **Transparency:** panels opaque over wallpaper/background; text readable
  over every background the user can set.

## 13. Responsive, devices, browsers

- Widths: 360, 390, 430 (phones), 768 (tablet), 1366, 1440 (desktop),
  plus one short-height desktop (1366x660).
- Real device classes: iPhone Safari and Android Chrome behaviour differ;
  Chromium emulation does not prove iOS. Form controls need
  `min-width:0; max-width:100%`, 16px font on coarse pointers to stop
  iOS focus zoom, text-size-adjust, dvh with vh fallback.
- Touch: targets about 40px+, hover-only explanations replaced with
  visible text, dropdowns usable by touch, drag handles reachable.
- Browsers: Chrome, Safari, Edge, Firefox latest; check date inputs,
  print output, and file download in each.
- Zoom 125%/200% and OS font scaling: layout survives, nothing clipped.

## 14. States: loading, empty, error, success

Every screen and widget must show four honest states:

- **Loading:** indicator, controls not half-usable, no layout jump when
  data arrives; "Loading..." never forever (timeout becomes error).
- **Empty:** explains why and what to do next ("No parties yet, add one"),
  different from error.
- **Error:** plain-language message, what failed, retry path; never raw
  SQL/stack text; never fake zeros or empty lists.
- **Success:** confirms what happened with identifiers (document number,
  amount), and where to go next.

Also: stale data after another user edits (refresh prompt or clear
message), offline/slow network (save button busy, no duplicate on retry,
work not lost), and partial failure (one widget fails, rest of screen
still works).

## 15. Validation and wrong-input attack list

Try each on every form type; expect a clear message, no crash, no save:

- Empty, spaces-only, extremely long, emoji, RTL text, HTML/script text
  (must render as text, never execute), SQL-looking text, `%`, `_`, quotes.
- Numbers: negative, zero, decimal where integer expected, thousand
  separators, currency symbols, scientific notation, huge values.
- Dates: invalid day/month, future, far past, from after to, leap day.
- Duplicate master records (same name/code), rename to existing name.
- Amounts that do not balance (voucher debit not equal credit), discount
  over 100%, qty over stock, payment over due.
- File inputs: wrong type, huge file, empty file, renamed extension.

## 16. Keyboard and accessibility

- Full task completion by keyboard alone: Tab order logical, focus visible,
  Enter moves to next field where the workflow expects it, Esc cancels
  line/dialog, shortcuts (F1-F5, Ctrl+S) work everywhere claimed and do
  not fight the browser.
- Focus management: dialog opens focused, closes back to the opener;
  error summary moves focus to first problem; dropdowns close on Tab.
- Labels tied to inputs for screen readers; colour is never the only
  signal (money in/out also has sign/label); contrast passes on the
  actual backgrounds used.
- Reduced motion respected; no essential information only in animation.

## 17. Performance feel (frontend)

- First load and screen switches feel instant on office hardware; any
  list taking seconds shows progress and is reported (a 36-second voucher
  list is a bug, half a second is the bar).
- Typing in search does not lag or refetch whole lists per keystroke/line.
- Large grids/reports cap DOM rows with show-more while print stays full.
- Images/wallpapers sized sensibly; no layout shift while loading.

## 18. Network, cache, concurrency (frontend effects)

- Slow connection: saves show busy state, double-submit impossible,
  timeouts message clearly and offer safe retry.
- Dropped connection mid-save: user told whether it saved; retry does not
  duplicate.
- Old cache after deploy: hard refresh guidance, versioned assets, stale
  JS never talks to new API silently.
- Two users editing the same record: second save warned or clearly
  overwritten by rule, never silent corruption.
- Same user, two tabs/companies: switching in one tab does not poison
  the other.

## 19. Frontend security surface

- Direct URLs, tampered ids, other-tenant ids, non-decimal ids rejected.
- Export/print/search endpoints enforce the same rights as screens.
- Session cookie flags, logout invalidation, back-button after logout.
- User text rendered safely everywhere (lists, print, CSV, filenames).
- Health/debug endpoints do not leak counts or internals to the UI.
- Rate limiting visible behaviour: repeated failed logins slow down.

## 20. Language, dates, numbers, currency

- Dates in local timezone everywhere, including near midnight; one format
  consistently; report periods labelled with real dates.
- Numbers: grouping, decimals, negative style consistent; totals foot to
  displayed rows; currency symbol/placement consistent.
- RTL/Urdu text: renders, searches, prints, SMS segment counts correct;
  mixed-direction names do not break layout.
- Every user-facing string in the product language; no raw keys, no
  leftover placeholder text, help/shortcut hints match reality.

## 21. Visual regression

- Screenshot every screen type at 1440, 1366x660, and 390 before and
  after fixes; inspect each image yourself; compare geometry numbers
  (gap, width, overflow) not only pictures.
- Keep a named screenshot set per release (screen-state-width) so the
  next round diffs against it.
- Print previews screenshotted/PDF-checked: page count, clipping, totals.

## 22. Bug recording: severity and format

### Severity

| Level | Meaning | Examples |
|---|---|---|
| Critical | Security/data loss, wrong money silently | Cross-company read, restore without auth, duplicate billing |
| High | Chain broken, totals wrong, work blocked | Over-allocation, save opens preview, rights bypass |
| Medium | Function impaired, workaround exists | Picker search gaps, dead shortcuts, stale panels |
| Low | Spacing/alignment/polish | Uneven gap, ragged cards, hover-only reasons |

### Bug report template

```
ID / Severity / Screen / Role / Company / Device+width
Steps (exact clicks/keys, test data used)
Expected:
Actual:
Evidence: screenshot name, measured values, counts before/after
Whole-class check: where else this pattern exists
Decision needed? (product rule unclear)
```

Count bugs by severity, keep one list, mark fixed/remaining/decision.
Never silently change a product decision while fixing.

## 23. Regression suite (after every fix round)

Run the whole suite, not only the fixed screens. Minimum:

1. Static checks: typecheck, production build, lint; backend build only
   as it affects frontend contracts.
2. Route sweep: every route opens for an allowed role, denied for others,
   zero overflow at standard widths.
3. Scroll reachability: every screen, last control reachable at short
   height and phone width.
4. Gating suite: menus/buttons/print/export per role.
5. Chain suite: the Phase 8 chains on scratch data with number checks.
6. Picker suite: completeness, Z-search, keyboard, scope.
7. Visual suite: screenshot set inspected.
8. Fresh login on production-like config; reference counts unchanged.

A fix that breaks another area is a new bug; integration testing after
parallel fixes is mandatory, because merges create their own bugs
(paging overflow, export-gate holes, timeouts found only integrated).

## 24. Pass/fail and sign-off

**Pass requires all of:**

- [ ] Inventory fully ticked; no untested screen/menu/role.
- [ ] Zero Critical/High open; Medium/Low listed with owner or decision.
- [ ] Chains verified with numbers on scratch data; reference untouched.
- [ ] Save/Preview/Print behaviour correct on every form.
- [ ] Pickers complete; no silent truncation anywhere.
- [ ] Layout pass at all widths; screenshots inspected.
- [ ] Regression suite green; fresh-login production-path test done.
- [ ] Remaining decisions written down for the owner, not buried.

**Sign-off note:** build/version, date, tester, data used, counts
verified, open items, and the exact steps for the owner to update and
recheck on their own machine.

## 25. Reusable templates

### 25.1 Screen test card (copy per screen)

```
Screen: ______  Route: ______  Roles: ______  Widths: 1440 / 660h / 390
Elements walked: inputs __ buttons __ pickers __ grid __ tabs __
Create/save/reopen/edit: __  Preview/print/export: __
Wrong inputs: __  Empty/error/loading: __  Keyboard: __
Layout: gaps __ alignment __ scroll __ overflow __
Chain in: ______  Chain out: ______  Numbers verified: __
Bugs filed: ______  Screenshot: ______
```

### 25.2 Chain test card

```
Chain: ______ -> ______ -> ______
Scratch records created: ______  Amounts/qty: ______
Step results with numbers: ______
Repeat/duplicate attack: ______  Cross-tenant attack: ______
Report/ledger agreement: ______  Cleanup/notes: ______
```

### 25.3 Round summary

```
Build: ______  Date: ______  Tester: ______
Screens tested: __/__  Chains: __/__  Bugs: C__ H__ M__ L__
Fixed this round: ______  Remaining: ______  Decisions: ______
Regression: ______  Reference counts before/after: ______
Owner recheck steps: ______
```

## 26. Worked example: Lagacy ERP bug hunt, 2026-12-23

How this script produced 84 bugs (5 Critical, 28 High, 41 Medium, 7 Low)
on a real ERP, and how each maps to the phases above:

- **Owner-reported (Phase 6/7):** party dropdown only A-names
  (`slice(0,50)`, picker completeness, 6.3); Save opened preview on every
  document (7.4); Cash Account gap uneven, Clear button shrinking the
  input (12). All three confirmed, all whole-class.
- **Static audit (Phase 4):** cross-company `0x2` id bypass, report APIs
  without rights, restore fail-open, dev secret fallback, silent caps in
  selectors/CSV/print, clear-field resurrection.
- **Chain attacks (Phase 8):** same delivery order billed repeatedly,
  sale-to-DO link dropped, double-submit duplicates, voucher
  over-allocation, due list truncated at 1000 with unreconciled totals.
- **Reports (Phase 10):** cross-year rows dropped, as-of reports leaking
  future events, ledger totals including opening, drill links wrong key.
- **Layout (Phase 12/13):** window sticking to top bar, Remove button
  squeezed, tick/cross tall ovals, DEFINE scroll unreachable at short
  heights, mobile status bar clipping Exit.
- **Fix and regression (Phase 23):** four specialist owners by area plus
  integration; live chains 17/17 on scratch data, gating 74/74, scroll
  1,315 checks, picker showing 1,829 of 1,829 parties, voucher list
  36s down to under a second, reference counts exact before/after.

Lesson for any project: the owner found 3 bugs by using the app; the
script found 84 by walking every element, attacking every chain, and
refusing silent behaviour. Run the whole script, every release.
