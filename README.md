# KW Granite Club — CCM Replacement PoC (full build)

Single-file working system demo, built Dec 30, 2026 from the draft spec and
read-only CCM inventory in the parent folder. Visual identity recreated from
kwgranite.com public pages (nav labels, granite/ice colours, red/yellow rocks,
99 Seagram Drive header/footer) — no club assets hotlinked; logo/hero are
inline SVG. Principles: clean, easy, obvious flows, minimal complexity.

**All data is fictional** (every person is a "Demo", emails `@example.invalid`),
labelled DEMO in the UI. Nothing touches club systems.

**Live demo:** https://ronmooibroek.github.io/KW-Granite-CCM/ (public repo, published Dec 30, 2026 at Ron's direction; spec and inventory are not in this repo).

## Run / demo
Open the live demo above, open `index.html` in any browser, or `python3 -m http.server 8000` here and
visit `http://localhost:8000`. State persists in `localStorage`
(`kwg-poc-v2`); **Reset demo** (footer) restores seed data.

### Board demo path (~5 minutes)
1. **Home** — public site: hero, events, leagues, rentals, join.
2. **Member Login** — pick Alex Demo1 (Admin). Dashboard per role; use
   "View as" Member/Convenor/GM/Admin to show visibility differences.
3. **Ice Calendar** — week + day-by-sheet views (ice sheets only for public/member/convenor; switch View as GM/Admin to see Meeting Room, Banquet Hall and Bar bookings too); tap a slot to book; try
   double-booking Sheet A Monday 7 PM (blocked); book inside Wednesday Night
   Men block (intrusion warning); download iCal; change log below.
4. **Leagues → Monday Night Open** — standings, enter a result under Games,
   standings move; generate round-robin; export/import games CSV; spares.
5. **Register** — membership + leagues, HST calc, mock Stripe, receipt.
6. **Bar Account** — charge a member (GM/Admin), standing flips to
   not-in-good-standing; pay mock, flips back; statement + arrears aging.
7. **Events** — coupon, capacity, full event → waitlist, registrant CSV/XLSX.
8. **Email / Reports / Admin / Audit** — auto-derived lists, mock send with
   stats; live reports with CSV/XLSXX; season/fees settings, user roles,
   rollover mock; full audit trail with export.

## What's built (all working in-browser)
Public website (home/about/leagues/events/rentals/pro shop/contact/join) ·
mock login + role switcher with real visibility · role dashboards · calendar
week/day, book/edit/cancel, conflict blocking, league-block intrusion warning,
maintenance blocks, iCal download, utilization, change log · leagues with
divisions/teams/rosters, round-robin generation, results → live standings,
spares join/leave, free agents, volunteers, games CSV import/export · members
search/filter, profile edit, membership types/fees, good standing tied to
balance, arrears, waitlist offer-spot · registration with tax calc, mock
Stripe, receipt, mock refund · bar/house accounts: charge, statement,
mock pay, statements run, arrears aging · events create/edit with multiple dates (consecutive or not) and a required ice-allocation choice (ice needed: sheets + from/until times, half-hours allowed; or explicit no-ice-needed) that auto-books the calendar and stays aligned — calendar-side edit/cancel of event ice is blocked, edit the event instead; conflicts need explicit double-book confirmation; deleting an event releases its ice; coupons,
capacity/waitlist, registrant CSV/XLSXX export · email auto-lists, compose,
mock send + open stats, templates · reports (revenue, membership, arrears,
utilization) CSV/XLSX · admin settings, user/role management, season rollover
mock · audit log + export · global search · toasts/confirm dialogs/empty
states · phone-first responsive.

## Mocked (labelled)
Stripe checkout/refunds (no charge), email sending/opens, authentication
(pick-a-user), contact form, pro-shop checkout, season rollover execution,
all data. XLSX export is a real Office Open XML workbook generated in-browser (no library); every export offers CSV and XLSX.

## Verification
JS syntax check passed. Headless runtime suite: 36/36 — all 19 views render,
login, conflict + intrusion detection, standings compute, result → standings,
charge → standing flip → pay → restored, registration recorded, full-event
waitlist, round-robin generation, CSV/XLSX content, email lists, role denial,
persistence. Served locally HTTP 200 (81 KB). No real-phone visual check yet —
eyeball before showing the board.

## Known gaps
No backend/database/multi-user sync; no real auth/MFA; bar POS workflow
illustrative pending discovery; standings points are simple W2/T1 (league
points systems vary); calendar is hourly slots, not minute-level; month view
not included; accessibility pass still needed.

## Permissions (Dec 30, 2026)
Exports and member standing/balances are not visible in public or member views (members see only their own account). Convenors can export league data and see member details/standing only for their own league(s); full directory, reports, registrants, statements, iCal and arrears are GM/Admin (audit export Admin only). Enforced in the UI and in the export handlers; denied attempts are audit-logged.

Calendar visibility (Dec 30, 2026): public, member and convenor views show ice-sheet bookings only (Sheets A–F). Meeting Room, Banquet Hall and Bar bookings — including the recent-changes log and the booking form's resource list — are GM/Admin only, enforced in the view/edit/cancel/save handlers as well as on screen. Role checks require login, so the public view never inherits a demo Admin role.
