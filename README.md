# KW Granite Club — CCM Replacement PoC (full build)

Single-file working system demo, built Dec 30, 2026 from the draft spec and
read-only CCM inventory in the parent folder. Visual identity recreated from
kwgranite.com public pages (nav labels, granite/ice colours, red/yellow rocks,
99 Seagram Drive header/footer) — no club assets hotlinked; logo/hero are
inline SVG. Principles: clean, easy, obvious flows, minimal complexity.

**Real public content, real scale, fictional people** (upgraded Dec 30, 2026 at
Ron's direction). Public pages mirror kwgranite.com (Curling, Club Events,
Facility Rentals, Our Club, Pro Shop — rates, policies, 100th Anniversary,
sponsors, hours). Seed data matches real aggregate scale from CCM: **566
members** by membership type, **18 published leagues** with real team and
rostered-player counts (281 teams), 581 paid registrations, and the **5 real
upcoming events** with live registered counts. Every person is fictional
("… Demo###", emails `@example.invalid`); board roles carry demo names.
Labelled DEMO in the UI. Nothing touches club systems.

**Live demo:** https://ronmooibroek.github.io/KW-Granite-CCM/ (public repo, published Dec 30, 2026 at Ron's direction; spec and inventory are not in this repo).

## Run / demo
Open the live demo above, open `index.html` in any browser, or `python3 -m http.server 8000` here and
visit `http://localhost:8000`. State persists in `localStorage`
(`kwg-poc-v3`); **Reset demo** (footer) restores seed data.

### Board demo path (~5 minutes)
1. **Home** — public site mirroring kwgranite.com: 100th Anniversary, December newsletter, swag store, holiday hours. The hero's right panel is a **rotating sponsor block** ("Thank you to our sponsors", one sponsor every ~4 seconds, pauses on hover/tap, static list for reduced-motion visitors) — the old rings-and-rocks graphic and the pill above the hero title are gone. Public section navigation is a **mega dropdown** (UX rebuild, Jan 1, 2027): hover/tap Curling, Club Events, Facility Rentals or Our Club in the top nav and a grouped panel opens (Curling → Join / Play / Learn); Esc or an outside click closes it; on desktop the panel drops from the top nav. **On phones (≤820px) the public top nav collapses behind a hamburger (☰)** in the header: tapping it opens a full-screen menu with the same grouped mega structure (Curling → Join / Play / Learn, etc.) and large tap targets; a link tap, the ✕, Esc or the hamburger again closes it. Section pages carry no pill-group sub-nav anymore.
2. **Member Login** — pick Alex Demo1 (Admin). You land on the **Personal
   Dashboard** (structure chosen by Ron, Dec 31, 2026: Personal Dashboard in
   front, App Shell behind it): greeting + good-standing status, then personal
   cards — My Next Game, Today's Ice, My Leagues, Bar Account (balance +
   latest charges), My Events — with club notices below. Every logged-in view
   sits in the **App Shell**: a fixed left sidebar (Dashboard, Ice Calendar,
   Leagues, Members, Register, Bar Account, Events, plus Email for convenors+,
   Bar Operations/Reports for GM/Admin, Admin/Audit for Admin) with the
   current section highlighted on desktop/tablet. **On phones (≤820px) the
   sidebar disappears and a fixed bottom tab bar takes over** — Dashboard,
   Calendar, Leagues, Events, and **More**, which opens a sheet with the
   remaining role-appropriate items (Members, Register, Bar Account, Email,
   Bar Operations/Reports for GM/Admin, Admin/Audit for Admin) plus View
   public site / Log out; the active tab follows the current view and content
   is padded so the bar never covers it. Logged-out visitors keep the classic
   public top-nav site (hamburger menu on phones). Use "View as" Member/Convenor/GM/Admin to show visibility
   differences.
2b. **Inline editing** (Jan 1, 2027) — logged in as Admin (Alex Demo1), an
   "Editing: on" chip shows in the user bar: tap any page text (hero, section
   intros, card text, league names/descriptions) and type — Enter or tap away
   saves instantly with a "Saved ✓" toast. Switch to Casey Demo3 (Convenor):
   the same tap-to-edit works **only on his own leagues** (Monday Night Open,
   Wednesday Night Men — name, day/time line, description, on the league page
   and on the Leagues cards); trying it on another league is denied and
   logged. Every edit and denial lands in the **Audit Log** as
   old text → new text. Edits persist (localStorage). Rates, fees, balances
   and scores are *not* free-text editable — they stay in their controlled
   flows (awaiting Ron's ruling).
3. **Ice Calendar** — week + day-by-sheet views (ice sheets only for public/member/convenor; switch View as GM/Admin to see Meeting Room, Banquet Hall and Bar bookings too); tap a slot to book; try
   double-booking Sheet A Monday 7 PM (blocked); book inside Wednesday Night
   Men block (intrusion warning); download iCal; change log below.
4. **Leagues → Monday Night Open** (42 teams, 173 rostered — real scale) — standings, enter a result under Games,
   standings move; generate round-robin; export/import games CSV; spares.
5. **Register** — membership + leagues, HST calc, mock Stripe, receipt.
6. **Bar Account** — charge a member (GM/Admin), standing flips to
   not-in-good-standing; pay mock, flips back; statement + arrears aging.
7. **Events** — the 5 real events (100th Bonspiel/Lunch/Dinner Dance, Founders, Crokispiel) at live registered counts; register, waitlist, registrant CSV/XLSX; edit an event's ice allocation and watch the calendar follow.
8. **Email / Reports / Admin / Audit** — auto-derived lists, mock send with
   stats; live reports with CSV/XLSX; season/fees settings, user roles,
   rollover mock; full audit trail with export (including inline-edit entries
   with old → new text).

## What's built (all working in-browser)
Public website mirroring the live menu (Home; Curling: Become a Member, Rates 2026-2027, Leagues, Registration Policy, Rental Leagues, Learn to Curl, Curling 101, Tips, Delivery Stick; Club Events: Club Calendar, Bonspiel & Event Registration, Yoga; Facility Rentals: Ice/Banquets/Meeting Rooms; Our Club: About, 100th Anniversary, Board (demo names), Code of Conduct, Newsletters, Sponsorship, Sponsors, Links; Pro Shop; Privacy/Refund) ·
mega dropdown public navigation (grouped panels, no pill-group sub-nav) · rotating sponsor thank-you block in the hero · uniform cards with fixed line budgets (title 2 lines, description 3–4 lines, "…more" expands in place) and buttons pinned to a common card baseline · inline text editing for Admin (any page text) and Convenors (own league only), every edit audit-logged old → new and persisted · mock login + role switcher with real visibility · personal dashboard (per-member cards from their own games/leagues/balance/event registrations) inside an App Shell sidebar for all logged-in views · calendar
week/day, book/edit/cancel, conflict blocking, league-block intrusion warning,
maintenance blocks, iCal download, utilization, change log · leagues with
divisions/teams/rosters, round-robin generation, results → live standings,
spares join/leave, free agents, volunteers, games CSV import/export · members
search/filter, profile edit, membership types/fees, good standing tied to
balance, arrears, waitlist offer-spot · registration with tax calc, mock
Stripe, receipt, mock refund · bar/house accounts: charge, statement,
mock pay, statements run, arrears aging · events create/edit with multiple dates (consecutive or not) and a required ice-allocation choice (ice needed: sheets + from/until times, half-hours allowed; or explicit no-ice-needed) that auto-books the calendar and stays aligned — calendar-side edit/cancel of event ice is blocked, edit the event instead; conflicts need explicit double-book confirmation; deleting an event releases its ice; coupons,
capacity/waitlist, registrant CSV/XLSX export · email auto-lists, compose,
mock send + open stats, templates · reports (revenue, membership, arrears,
utilization) CSV/XLSX · admin settings, user/role management, season rollover
mock · audit log + export · global search · toasts/confirm dialogs/empty
states · phone-first responsive.

## Mocked (labelled)
Stripe checkout/refunds (no charge), email sending/opens, authentication
(pick-a-user), contact form, pro-shop checkout, season rollover execution,
all data. XLSX export is a real Office Open XML workbook generated in-browser (no library); every export offers CSV and XLSX.

## Verification
Headless jsdom suite 275/275 (Jan 1, 2027, phone navigation): all 40 views render for public/member/convenor/GM/admin; CSS structure verified at the 820px phone breakpoint (hamburger shown, inline main nav hidden, sidebar hidden, bottom tab bar fixed when logged in, body bottom padding, ≥48px menu targets); hamburger button present with an accessible label, full-screen phone menu opens with the grouped mega structure (Join / Play / Learn), links navigate and close it, Esc and re-tap close it, logged-in menu swaps Member Login for My Club; bottom tab bar appears only when logged in, active tab follows the view (including the league→Leagues alias, More active on Bar Account), tab taps navigate; More sheet is role-correct (Member: Members/Register/Bar Account only — no Bar Operations/Reports/Admin/Audit; Convenor adds Email only; GM adds Bar Operations/Reports; Admin adds Admin/Audit Log), items navigate and close the sheet, Esc closes it; desktop sidebar still present in markup when logged in and absent logged out; regressions re-verified — sponsor block (7 sponsors), mega dropdown, Admin-only inline editing affordances, Bar Operations denial + audit for members. Real phone rendering still needs Ron's eyeball.
Headless jsdom suite 265/265 (Jan 1, 2027, UX rebuild): all 40 views render for public/member/convenor/GM/admin; hero pill and rings-and-rocks graphic absent, sponsor block present with all 7 sponsors, rotation timer running, advancing on the real 4 s timer, pausing on hover, and a static list under reduced-motion; pill-group sub-nav absent from all section pages; mega dropdown opens with correct groups, links navigate, Esc/outside-click/toggle close it; event and league cards carry clamped titles/descriptions, "…more" expand/collapse, and buttons in a bottom-pinned footer; Admin inline edit of the hero title saves, persists across a reload, and writes an audit entry with old → new (visible in the Audit Log view); Convenor edits his own league, is denied (and audit-logged) on another league by both the save handler and a click; Members see no editing affordance and no chip; Bar Operations denial, ice-only calendar, export denial, GM exports and real XLSX all still verified.
Headless jsdom suite 45/45 (Dec 31, 2026, dashboard + app-shell restructure): all 40 views render for public/member/convenor/GM/admin, sidebar present and navigable for every role (absent when logged out), dashboard cards verified against the logged-in member's own data (next game league/sheet from their roster, leagues listed, balance identical to the Bar page), Bar Operations/Reports denials still audit-logged, member export denial audit-logged, GM CSV/XLSX and BarOps XLSX exports download, ice-only calendar for member/convenor, facility calendar for GM. Earlier suite 28/28 (Dec 30, 2026 upgrade): exact member-type counts
(566), exact league team/rostered counts (18 leagues, 281 teams, no member
rostered twice in a league), 581 paid registrations, 5 events at live
registered counts (68/5/19/72/2), all 39 views render for public/member/
convenor/GM/admin, list rendering capped at 100 rows, ice-only calendar for
public/member/convenor, export permissions, event↔ice sync incl. multi-date
and no-ice release, XLSX validated with openpyxl, state JSON ~379 KB.
Grep confirms no real board surnames and no kwgranite.com emails other than
info@/gm@/proshop@. No real-phone visual check yet — eyeball before showing
the board.

## Known gaps
About/Newsletters pages are thin on the live site (no extractable body), so
the demo carries summaries; sponsor names are styled text, not logo images (hero sponsor block rotates them; Sponsors page lists them); no
pickleball page exists publicly (noted on Ice Rentals). No backend/database/multi-user sync; no real auth/MFA; bar POS workflow
illustrative pending discovery; standings points are simple W2/T1 (league
points systems vary); calendar is hourly slots, not minute-level; month view
not included; accessibility pass still needed.

## Permissions (Dec 30, 2026)
Exports and member standing/balances are not visible in public or member views (members see only their own account). Convenors can export league data and see member details/standing only for their own league(s); full directory, reports, registrants, statements, iCal and arrears are GM/Admin (audit export Admin only). Enforced in the UI and in the export handlers; denied attempts are audit-logged.

Calendar visibility (Dec 30, 2026): public, member and convenor views show ice-sheet bookings only (Sheets A–F). Meeting Room, Banquet Hall and Bar bookings — including the recent-changes log and the booking form's resource list — are GM/Admin only, enforced in the view/edit/cancel/save handlers as well as on screen. Role checks require login, so the public view never inherits a demo Admin role.
