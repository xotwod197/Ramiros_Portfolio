# CLAUDE.md — Portfolio site project notes

**Read this first.** This file is the hand-off between work sessions on different machines and
different Claude accounts. It holds what the site is, the content rules Ramiro has set (these
matter more than the code), and a dated log of every change. **At the end of any session that
changes the site, add an entry to the Changelog below and commit it with the change.** Keep it
short and factual.

This repo is public and the site is live — nothing sensitive goes in this file, the pages, or the
screenshots (see Content rules).

---

## What the site is

Ramiro Herrera's personal portfolio. Static site, GitHub Pages, repo `xotwod197/Ramiros_Portfolio`,
branch `main`, root folder. **Live:** https://xotwod197.github.io/Ramiros_Portfolio/

- Headline on the site and résumé: **"IT Systems Administrator | Network Support"**. Job title in
  Experience stays **Help Desk Technician** at West Coast Magnetics (full-time); Target General
  Merchandise Expert (part-time). No schedule days.
- Public handles: GitHub `xotwod197`, LinkedIn `ramirooherrera`.
- Personal phone **(209) 998-5104** is public on purpose (résumé header + Contact button,
  approved 2026-11-03). Company phone numbers still never appear.
- No custom domain yet (`ramiroomarherrera.com` was tried in Pages settings without owning it;
  `ramiroherrera.com` / `ramiroh.com` were earlier ideas). Don't add a `CNAME` until one is bought.

## Files

| File | Purpose |
|---|---|
| `index.html` | Home: PowerShell-console hero, About, Skills, Experience, short featured-projects teaser, Certifications & education, printable Résumé section, Links, Contact. |
| `projects.html` | All projects with screenshot galleries. Filter All / At WCMagnetics / Personal builds (kept in the URL hash, e.g. `projects.html#work`). |
| `site.css` | Shared stylesheet for both pages — design tokens, layout, motion, print rules. |
| `glass.css` | Windows 11 (Fluent) glass layer loaded after `site.css` on both pages — wallpaper, frosted panels, rounded/pill shapes. |
| `ramiro-herrera-resume.pdf` | Downloadable résumé. Since 2026-11-03 it is **Ramiro's own PDF, exported from his Word résumé**, and `index.html#resume` mirrors its text word for word. Linked next to the Print / Save as PDF button. |
| `og-image.png` | 1200×630 share preview, Windows 11 style (PowerShell window on bloom wallpaper). |
| `images/` | Profile photo + project screenshots (`.webp` preferred). No duplicate image files. |
| `.github/screenshots/` | Before/after shots used in PR descriptions only. |
| `README.md` | Public description of the site, files, editing and deployment. |

## Where things live

- **Work PC git clone:** `C:\My Apps\Ramiro's Portfolio\` — edit here, commit, push. GitHub Pages
  rebuilds `main` automatically.
- **Home PC git clone:** `C:\Users\miroh\Documents\Websites\Portfolio\` (cloned 2026-10-15).
  Ramiro pushes from PowerShell there (`git push origin main`); no GitHub Desktop on this PC.
- `IMG_0745.JPG` in the home clone is a local-only source photo — it is in `.git/info/exclude`
  and must never be committed. The site photo is `images/profile.jpg`.
- Job-tailored previews live **outside** the repo (in `Documents\Websites\`) so they can never
  be pushed.
- Two Claude accounts are used (work + home). Neither can see the other's chat history — this
  file is the shared memory.

## Design

- v2 "console" design (adopted Oct 2026, Ramiro loves it): light mode, PowerShell-console hero,
  sticky sidebar nav, Geist + JetBrains Mono (restyled from Bricolage Grotesque + IBM Plex Mono),
  teal accent, wide fluid layout, circular profile photo next to the name.
- Phone layout: menu button, headline first, shorter page, tighter console block.
- Résumé section: card is a fading preview (`.resume-wrap`, `--resume-peek`) with a centred
  expand button below it, on every screen size; print shows it in full.
- Projects page: Quick Look / Apple Photos-style screenshot viewer (large image over the blurred
  page, filmstrip of the other views, spring open/close), draggable + scrollable thumbnail strips.
- **Scrollspy (home sidebar):** current = section with the most visible height; last section at
  page bottom; nav click locks the highlight until the visitor scrolls. Keep the `.nw` hyphen
  spans out of descendant `span` selectors (use `> span`).
- **Glass look — Windows 11 Fluent (adopted 2026-10-16):** Ramiro's experience is Windows, so the
  site leans Windows, not Mac, while keeping the Apple-like polish (glass, springs, pill buttons).
  Windows 11 light "bloom" blue wallpaper (fixed), Mica/acrylic frosted panels (`backdrop-filter`
  blur + saturate, white edge, soft shadow), Windows-style rounded corners (panels 12px, nav items
  8px, console window 8px). Buttons / chips / filters stay pill-shaped, sidebar icons circular.
  Console = Windows PowerShell window: PS icon + title left, minimize / maximize / close right
  (close hovers red). **No Mac traffic-light dots.** Nav current section = Windows 11 Settings
  style: soft grey tint + short teal bar on the left that stretches while the pill slides.
  Desktop sidebar is a floating rounded glass panel; phone header a floating glass bar. Plain
  white fallback under `prefers-reduced-transparency`; print stays plain. All in `glass.css`.
  (A macOS version came first on 2026-10-15 and was replaced.)
- **Motion (Oct 2026):** subtle, Apple-feel but not obviously Apple. Spring easing
  (`--ease-spring`, reuses `--lb-spring`) for movement, `--ease-out` for colour/shadow. Hover =
  small lift (buttons 1px, sidebar icons 2px, link cards 3px) + soft `--shadow-lift`; lifts only
  inside `@media (hover: hover)` so phones don't get sticky hovers. Press = quick shrink
  (0.92–0.985) that springs back. Home nav has one sliding "pill" (styled by `glass.css` as a rounded teal tint) that
  follows the scrollspy section; `projects.html` keeps the static teal border. Every motion is
  switched off under `prefers-reduced-motion`; print layout unaffected. All in the MOTION block
  of `site.css`.
- **Text wrapping:** hyphenated words never split across lines (the `.nw` script at the bottom of
  each page handles it automatically; keep it when editing). Don't use `background-attachment:
  fixed`; put fixed backgrounds on a `position: fixed` layer.
- **Cache-busting:** the `site.css` / `glass.css` links carry `?v=YYYYMMDD`; bump it whenever
  either stylesheet changes so visitors don't get old CSS with new HTML.
- **Constraints:** no external dependencies besides Google Fonts; any PowerShell shown must be
  **PS 5.1 compatible**; keep anchor IDs `#about #skills #experience #projects #certifications
  #resume #links #contact`.

## Content rules — these are firm

- **Company name:** the employer is **West Coast Magnetics** — use the full name wherever there's
  room (console Employer line, hero intro, About, key facts, Experience, résumé, projects intro).
  **WCMagnetics** is fine only where space is tight: sidebar subtitle, the "At WCMagnetics" filter,
  card kickers and group labels.
- **Naming in public:** the task tracker is **"My Task App"** / "Task App" (never "Flux"); the
  notes app is **"MyNotes"** / "my notes app" (never "WCM Notes"); the help-desk tool is
  **"ProTight (ProSuite)"** (not ConnectWise ProSuite); the documentation library app is
  **"Docs Library"** / "my docs library" (never "WCM Docs" — image files are `docs-library-*`). The customer-specific RF script in the
  Python 3 migration is always "the RF-spec compile script" — never the customer name or its part numbers.
- **Certs:** A+ shown as earned **2026**, no month. Network+ and CCNA shown as in progress.
- **About:** stat card is **200+ computers / 100+ users**. Do **not** feature the 100+
  Windows 10→11 upgrades there.
- **Projects page = exactly these 12 cards** (don't add others unless Ramiro names them):
  WCM Toolbox · Docs Library · Python 3 Migration (lab data compile scripts) · WCM IP Scanner · Silent Deployments (SOLIDWORKS, Windows 11, WorldShip,
  Printers) · Lab Instrument Automation & Support · Employee Onboarding Document Suite ·
  Shift Dashboard · My Task App · MyNotes · Pocket (phone-first money tracker) ·
  Home Lab.
- **Removed on purpose — never re-add** (home page, projects page, résumé section, or PDF):
  Sage 100 activity dashboard, Photo Wall, CCNA study console, CompTIA A+/Network+ study hubs,
  production work-instruction kiosks, hard-problem case files, the shared-account sign-in
  tracker, the OneDrive folder rollback, and the cubicle status board (removed 2026-10-30 — the
  Shift Dashboard card stands alone; the "digital signage" job duty that mentions supporting
  floor status boards is a different thing and stays).
- **Galleries show the whole app:** refreshing screenshots replaces views in place; never cut a
  gallery down to only the latest changes (2026-12-18).
- **Links:** no per-project source links on cards; GitHub is one general profile link.
  Screenshots only.
- **Screenshots must be sanitised:** pixelate/censor default passwords, Sage logins, VPN guide
  names, and **all** company contact details — phone numbers and extensions, emails, street
  address / PO box, `www.wcmagnetics.com` and portal links — including in footers and letterhead.
  Demo data where possible.
- **Résumé stays consistent with the site.** Two pages max. Since 2026-11-03 Ramiro supplies the
  résumé himself (Word file + PDF export): when he sends a new one, replace
  `ramiro-herrera-resume.pdf` with his PDF and update `index.html#resume` to match it exactly.
  The Word file is not committed. The résumé header shows his phone number (his choice), not the
  portfolio URL. If the site's résumé is edited without a new file from him, fall back to
  regenerating the PDF (home PC method: headless Chromium print of `index.html#resume`, Letter,
  scale 0.83, margins 0.45in top/bottom and 0.55in sides, pages 1–2).
- When tailoring for a job, build a preview copy outside the repo first; only change the live
  site once Ramiro approves.
- Home page shows only a short featured teaser (WCM Toolbox & IP Scanner, Docs Library, Python 3
  Migration, My Task App, MyNotes);
  the full list lives on `projects.html`.

## Changelog (newest first)

### 2026-12-18, Pocket card (work PC via Claude)
- **Pocket card now has a 9-view gallery** (it had one image). `images/pocket.jpg` replaced in place with
  the same three-phone layout (home, calendar, activity) rendered from the updated app, and it stays first;
  new views: `pocket-summary` (month summary), `pocket-paychecks` (paycheck planner + pay-stub tax helper),
  `pocket-plan` (budgets, goals, debt payoff), `pocket-insights` (insights + bills), `pocket-custom`
  (holidays, any-emoji picker, add sheet), `pocket-dark`, `pocket-computer-calendar`,
  `pocket-computer-summary` (macOS layout). All carry `?v=20261218`.
- Sample data only: generic job names ("Day job", "Weekend job") and example pay. **Never show Ramiro's
  real pay, rate or employer in Pocket screenshots** (the Pocket repo is public too).
- Card text updated for the Dec 2026 Pocket release (month summary, payday logic, pay-stub helper,
  yearly holidays, any emoji, Playwright tests + layout audit); chips + `Playwright tests`.
  Résumé section/PDF not changed (résumé comes from Ramiro's Word file).

### 2026-12-18, later (work PC via Claude)
- **Employee Onboarding Document Suite card refreshed for the new documents** (Ramiro sent the new
  PDFs + `Show-WCMWelcome.ps1`). Gallery now 8 views, old ones kept and updated:
  `onboarding-laptop` (full 3-page laptop pack, replaced), new `onboarding-laptop-sharefile`
  (Sage on page 1, ShareFile page), `onboarding-desktop` (replaced: Sage moved to page 1, quick app
  reference), new `onboarding-spanish` (Configuración de su Computadora), `onboarding-welcome`
  (replaced: laptop window with three phone lines + portal link, new tips) and new
  `onboarding-welcome-desktop`; `onboarding-prep` and `onboarding-checklist` unchanged (Ramiro: those
  two are current). Replaced/new files carry `?v=20261218`. Laptop "Template1" (2-page subset) and
  desktop "Template2" (Foxit Reader instead of Editor) are mentioned in the text, not shown.
- Censored before saving (blurred, same style as before): letterhead address + phone block, footer
  website + phone, help-desk email and portal link, default passwords, email fields, Sage password
  and user code, VPN guide names, ShareFile subdomain/email. The welcome window is a recreation of the
  script's XAML (same sizes/colours, Inter for Segoe UI) with demo machine details and the contact
  lines blurred - WPF can't run on the render box (the earlier welcome shot was made the same way).
- Card text: versions (laptop pack, ShareFile, desktop Reader/Editor, Spanish), what each page covers,
  and how the welcome screen works (Run key, PS 7 / 5.1, laptop vs desktop detection, per-user
  dismissal, PDQ). Chips: + `PowerShell / WPF`, `PDQ Deploy`.

### 2026-12-18 (work PC via Claude)
- **Older gallery views restored, re-rendered from the current apps** (Ramiro: the 2026-12-17
  update dropped them; he wants every part of each app shown, not just the new features). Galleries
  now keep the new shots *and* the feature views:
  - WCM Toolbox (13): home, quick open (new `wcm-toolbox-quickopen`), Repair Windows, Transfer User
    Files + test run, App Updates (winget), Add Printers, printers on the PC with duplicates, M365
    language-pack removal with timers, Hardware Health, Session History, confirm sheet, Settings.
  - Shift Dashboard (9): today, break alert with rainbow clock, before shift, Shift complete,
    7-day weather, calendar, schedule settings, clock settings, StandBy.
  - Same filenames as the views deleted on 2026-12-17 (`wcm-toolbox-transfer`, `-transfer-test`,
    `-updates`, `-printers`, `-printer-status`, `-m365`, `-hardware`, `-confirm`; `shift-dash-weather`,
    `-clock`, `-alert`, `-before`, `-done`), rendered from the v1.9 `ui.html` / current
    `shift-dashboard.html` with the same demo data (LAB-07/12, jdoe/asmith, `DOMAIN\helpdesk`,
    `PRINTSRV01.corp.local`, `\\FILESRV`, 10.0.x IPs; Christmas week for the Shift Dashboard).
    Re-added files carry `?v=20261218`. The old Python 2.7 Env view was **not** brought back (Python 2
    is gone from the lab since the Python 3 migration).
- **Rule:** when a card's screenshots are refreshed, replace views in place and keep showing every
  feature — don't shrink a gallery to only the newest changes.

### 2026-12-17, evening (work PC via Claude)
- **Python 2 line replaced, Python 3 migration added to the résumé** (Ramiro asked). Home Experience
  (tooling): the "Revived a legacy Python 2.7 … offline pip install" bullet is now the Python 3
  migration (8 data-compile scripts, no add-on packages, cell-by-cell check, Python 2 removed via
  PDQ Deploy in one day). Excel/VBA & Python skill line: "legacy script support" → "lab data-compile
  scripts".
- Résumé: new first bullet under Selected projects, "Python 3 Migration — …", in `index.html#resume`
  and in `ramiro-herrera-resume.pdf`. The PDF was **not** regenerated: the bullet was inserted into
  Ramiro's own exported PDF (page 2, same Carlito 10 pt / teal bullet, everything below moved down
  27.9 pt; page 1 untouched; still 2 pages; text extracts once and in order). His Word résumé does
  not have this bullet yet — see Open items.

### 2026-12-17, later (work PC via Claude)
- **New card: Python 3 Migration — Lab Data Compile Scripts** (At WCMagnetics, after Docs Library):
  8 network-analyzer compile scripts moved from Python 2.7 to Python 3 with no add-on packages
  (built-in modules only, .xlsx and charts written directly), PowerShell test harness (1,601 cells,
  6 of 7 identical, 1 difference from a re-measured unit), PDQ Deploy packages (silent all-users
  Python 3.15.3 + verify, Python 2 removal with PATH and .py association repair), same-day rollout,
  documentation + reusable doc kit. Filter counts now 12 / 8 / 4; card rule updated to 12 cards.
- Gallery (no screenshots were supplied, so these are renders of the project's own documentation
  and HTML test report, 1600×1000 WebP): `python3-migration-docs`, `-test-report`, `-results`,
  `-no-packages`, `-pdq`. Pixelated before saving: share/local paths, the test PC name, an
  engineer's name, the customer name and its part numbers, and all WCM part numbers; footers with
  contact details are not in frame. Approved by Ramiro before adding.
- Home teaser: added a Python 3 Migration line; "eleven projects" → "twelve", "11" → "12".
- Résumé section and PDF untouched (Ramiro will update his Word résumé himself if wanted).

### 2026-12-17 (work PC via Claude)
- **New card: Docs Library** (At WCMagnetics, second after WCM Toolbox) — Ramiro's local IT
  documentation library (PowerShell HttpListener on localhost, PS 5.1 + 7, no admin, installable
  Chrome/Edge app with VBS launcher + startup shortcut; live docs folder with categories and one card
  per HTML/PDF/Word set; full-text search with snippets, pins, recents, built-in viewer; Apple-style
  UI with real springs) plus the 57-doc conversion into one Apple-style HTML + PDF + Word format.
  Public name "Docs Library" (rule added under Naming in public). Gallery: `docs-library-home`,
  `-category`, `-search`, `-viewer` (.webp, 1600×1000). Filter counts now 11 / 7 / 4; card rule
  updated to 11 cards.
- **WCM Toolbox card → v1.9:** 42 tools in eleven groups; text adds Session History, the detached
  Repair Windows, and the v1.9 customisation (favorites, drag-to-reorder with springs, Ctrl+K quick
  open, recent-computers menu, role-coloured buttons, category-coloured tiles, done alerts,
  settings file). Gallery replaced by four shots: `wcm-toolbox-home.webp` (1920×1200, replaced in
  place), new `wcm-toolbox-repair`, `-history`, `-settings`. Deleted the nine v1.8 shots
  (`-confirm`, `-hardware`, `-m365`, `-printer-status`, `-printers`, `-python`, `-transfer`,
  `-transfer-test`, `-updates`).
- **Shift Dashboard card → current file:** text adds add/remove breaks and the one-tap break/lunch
  switch, the new calendar day states (holiday off / holiday being worked / out of office, click
  any date or weekday to toggle), hideable payday/holiday countdowns, and the week card leaving
  days off out. Gallery replaced by four: `shift-dash-today`, `-calendar`, `-schedule` (replaced in
  place) and `-standby`; deleted `-weather`, `-clock`, `-alert`, `-before`, `-done`.
- Home teaser: added a Docs Library line; "ten projects" → "eleven", "10 projects" → "11".
- All shots rendered headless from the real `ui.html` / `shift-dashboard.html` with stand-in APIs
  and made-up data only: demo PCs (`LAB-12`, `ITDESK-01`, `SHIP-03` …), `DOMAIN\helpdesk`, 10.0.x
  IPs, invented doc titles and a sample doc; the WCM Docs footer email was removed before
  rendering, the Toolbox print-server name, customer/part identifiers and ProgramData path were
  replaced. Frozen clocks (Docs 2026-12-17, Shift Dashboard Mon 2026-12-21, Christmas week, mocked
  Stockton forecast). Web fonts were offline, so Inter stands in for SF Pro / Segoe UI / Plus
  Jakarta Sans. Every gallery `src` carries `?v=20261217` because several filenames were reused.
- No CSS change (no `?v=` bump on stylesheets); résumé section and PDF untouched.

### 2026-11-06, later (work PC via Claude)
- **WCM Toolbox card → ten-view gallery** for the v1.8 Toolbox (41 tools in eleven groups):
  replaced in place `wcm-toolbox-home.webp` (1920×1200), `wcm-toolbox-python.webp`,
  `wcm-toolbox-hardware.webp`, `wcm-toolbox-confirm.webp`; new `wcm-toolbox-transfer.webp`
  (Transfer User Files with the grouped switches), `wcm-toolbox-transfer-test.webp` (its test run),
  `wcm-toolbox-updates.webp` (App Updates / winget with picked apps),
  `wcm-toolbox-printers.webp` (Add Printers from the print server),
  `wcm-toolbox-printer-status.webp` (printers on a PC with duplicates flagged) and
  `wcm-toolbox-m365.webp` (M365 language-pack removal mid-run: progress bar with step + total
  timers, running badge). All 1600×1000 (16:10) WebP except home. Gallery `src`s carry
  `?v=20261106` so the four replaced files aren't served from cache.
- Rendered from the real `ui.html` with a mock API and demo data only: `ITDESK-01`, `LAB-07/12/14/15`,
  `DOMAIN\helpdesk`, users `jdoe` / `asmith`, `PRINTSRV01.corp.local`, `FILESRV`, 10.0.x IPs,
  generic printer names; internal server names, the domain and the Python tool's
  customer/part identifiers were replaced in the tool texts before rendering. The Toolbox font
  (Plus Jakarta Sans, Google Fonts) isn't reachable from the render box, so Inter stands in.
- Card text: 41 tools in eleven groups; adds shut down, user-file transfer (test run first, old PC
  only read), winget app updates with a never-upgrade list, printers from the print server with
  duplicate clean-up, M365 language-pack removal, run timers and per-connection session logs.
  New chip `winget`. No CSS or résumé change, so no `?v=` bump on site.css and no PDF regen.

### 2026-11-06 (work PC via Claude)
- **MyNotes card: five new screenshots** for the current app (Log out pill in the sidebar,
  Synced cloud indicator, long titles fitting the selection highlight). Same filenames,
  replaced in place: `mynotes.webp`, `mynotes-read.webp`, `mynotes-menu.webp`,
  `mynotes-tags.webp`, `mynotes-settings.webp` (1600×1000, 16:10). Demo notebook only —
  generic CompTIA A+ study notes, work-style runbooks, a home-lab plan; no hostnames, no
  company details. Rendered headless with a mock API; the app's default system font
  (Segoe UI) was stood in by Inter, code font is the real JetBrains Mono.
- **MyNotes database moved to Neon** (Render's free Postgres expires): card text now says
  "Node/Express backend on Render and Postgres on Neon", adds the cloud sync indicator and
  one-click log out; chip `Postgres` → `Postgres (Neon)`; split-view and read-view alt text
  updated to match the new shots. Home teaser line updated the same way. No CSS change, so no
  `?v=` bump.
- `images/mynotes.jpg` is not referenced by any page (leftover).
- Merged with the 2026-11-03 home/cloud commits (new résumé PDF, phone button) via rebase;
  only conflict was this changelog.

### 2026-11-03 (cloud (Claude Projects))
- **New résumé from Ramiro replaces the old one.** `ramiro-herrera-resume.pdf` swapped for his own
  2-page PDF (exported from his Word résumé). `index.html#resume` updated to match it: contact
  block now ends with his phone number instead of the portfolio URL, and the Help Desk bullets
  are his new nine (merged/reordered; the separate lab-instrument, WorldShip, onboarding-suite and
  cabling bullets were folded in or dropped as in his file). Summary, Target, education, certs,
  projects, skills and languages were already identical. No CSS change, no `?v=` bump. Résumé
  rule under Content rules updated.
- **Phone number on the site** (Ramiro asked: "keep the number and put it on my portfolio"): the
  Contact section now has a second pill button `tel:+12099985104` "(209) 998-5104" beside "Send
  me a message" (new `.contact-actions` row, right-aligned on desktop, stacked left on phones),
  and the intro line ends "or give me a call". `site.css?v=20261103` on both pages.

### 2026-10-30, later (work PC via Claude)
- **Status board removed; Shift Dashboard card rebuilt for its Apple-style redesign.** Card
  renamed "Shift Dashboard", new three-paragraph description covering every feature (drag/arrow-key
  break markers, pre-shift countdown, Shift complete screen, 5-min alerts as banner + desktop
  notification + chime, week bar with payday/holiday chips, holiday banner, calendar with paydays
  off weekends/closures, computed Easter, click-to-mark OOO, 7-day Open-Meteo forecast, per-weekday
  schedules + today-only override, 7 clock fonts, solid/rainbow/glow, 24-hour, seconds, 9 accents,
  StandBy, light/dark). Chips: HTML / JS · Open-Meteo API · Web Notifications · localStorage.
  Gallery = nine new `shift-dash-*.webp` (today, weather, calendar, settings schedule, settings
  clock, StandBy, break alert + rainbow clock, before shift, shift complete), rendered from the
  real `shift-dashboard.html` with a frozen demo clock (Mon 2026-11-23, Thanksgiving week) and a
  mocked Stockton forecast; light theme except StandBy, which is dark by design. Optional clock
  fonts were rendered with stand-ins (no web fonts offline), so the Clock-settings tile previews
  are approximate. Deleted the nine `status-board-*.webp` and the three old `shift-dashboard*.webp`.
  Home Experience bullet now describes the shift dashboard only. Résumé untouched (its signage
  bullet is a job duty), so no PDF regen; no CSS change, no `?v=` bump. Card count still 10.

### 2026-10-30 (work PC via Claude)
- **WCM Toolbox card → four-view gallery** for the v1.3 Toolbox (MyNotes-style light glass,
  37 tools in ten groups): `wcm-toolbox-home.webp` (home grid at 1920×1200 so all 37 tiles and
  every rail group show — new filename so browsers don't serve the cached old shot; the old
  `wcm-toolbox.webp` was removed) plus new
  `wcm-toolbox-hardware.webp` (Hardware Health with findings), `wcm-toolbox-python.webp`
  (Python 2.7 Env after a three-PC install) and `wcm-toolbox-confirm.webp` (Force Restart
  confirm sheet). Rendered from the real `ui.html` with demo data only — demo hostnames
  (`ITDESK-01`, `LAB-12/14/15`), a generic `DOMAIN\helpdesk` credential, made-up results; the
  Python tool's customer/part identifiers replaced with "Legacy compile scripts". Light theme,
  16:10, 1600 px WebP. Card text rewritten for the current tool set; chip `WinRM` → `WinRM /
  DCOM`. Card count unchanged (10). No CSS or résumé change, so no `?v=` bump or PDF regen.

### 2026-10-19, later (work PC via Claude)
- **Résumé show/hide now works everywhere.** Before, the toggle only did anything under 960px
  (desktop showed the button but the full résumé was always open). Now the résumé card is a
  preview on every screen size — capped at 30rem (22rem on phones) with a white fade — and a
  centred "Show full résumé ▾" button under the card expands it in place with an animated
  height change; "Show less" collapses and scrolls the card top back into view. The button
  moved out of the Download/Print bar to below the card. Print always gets the whole résumé.
  `?v=20261019b`.

### 2026-10-19 (work PC via Claude)
- **Nav highlight fix:** Links and Contact never became current — the IntersectionObserver band
  (20–35% of the viewport) could not be reached by the short sections at the end of the page.
  Scrollspy rewritten: the current section is the one occupying the most of the viewport, the
  last section wins at the very bottom, and a nav click locks the highlight on the chosen
  section until the visitor scrolls on their own (wheel / touch / keys). `#hash` on load honoured.
- **Phone fixes:** the hyphen-wrapping script's `<span class="nw">` was being styled as a block
  by `.status .what span` (certification lines broke into five lines on phones) — selector is now
  `> span` (same for `.resume-bar > span`). On touch-only devices the "Print / Save as PDF"
  button and its intro line are hidden and a one-line hint says to use Download PDF, then the
  share button to save to Files. `?v=20261019` on `site.css` (both pages).
- Résumé PDF on iPhone: the `download` link itself is unchanged (same-origin, works in Safari);
  the problem reported was most likely the print sheet. Still to confirm on Ramiro's phone.

### 2026-10-16 (work PC via Claude)
- MyNotes card: five new screenshots from the updated app (glass note cards, resizable columns,
  quick delete / right-click menu, Find Tags, Settings with the title-bar colour row). Shot from a
  demo notebook with generic study/IT content — no internal hostnames, no retired projects.
  `mynotes-menu.webp` added; the four existing files replaced in place. Card text gained one
  sentence on resizing, quick delete and colours. No CSS change, so no `?v=` bump.

### 2026-10-16, night (home PC via Claude, Projects)
- Text looked cut off: hyphenated words split across lines ("56-" / "port", "auto-" / "start",
  4–8 per page). A small script on both pages wraps every hyphenated word in `<span class="nw">`
  (`white-space: nowrap`), skipping code and the console; `text-wrap: pretty` on bullets and
  paragraphs. Also moved the bloom wallpaper from body `background-attachment: fixed` to a fixed
  `body::before` layer (fixed backgrounds make Chrome repaint on scroll, which can leave text
  half-drawn). Checked 390–1920px: no overflow, no hyphen splits. CSS `?v=` bumped; résumé PDF
  regenerated (still 2 pages).

### 2026-10-16, later (home PC via Claude, Projects)
- Company name: "WCMagnetics" → "West Coast Magnetics" in the console Employer line, hero
  intro, About, key facts, Experience, résumé and the projects-page intro; short form kept in the
  sidebar subtitle, filter button, card kickers and group label. Résumé PDF regenerated
  (2 pages). Share image doesn't name the company, so unchanged. Rule added under Content rules.

### 2026-10-16 (home PC via Claude, Projects)
- Share image `og-image.png` redone in the Windows 11 style: bloom wallpaper behind a Windows
  PowerShell window (minimize / maximize / close), name, headline, focus, certs, site URL.
  `og:image` / `twitter:image` URLs now end in `?v=YYYYMMDD` so LinkedIn and others refetch;
  bump it whenever the image changes.
- Windows 11 restyle (approved from a preview in `Documents\Websites\Portfolio-windows-preview\`):
  console title bar now Windows PowerShell with minimize / maximize / close instead of Mac dots;
  bloom-blue wallpaper, 12px Fluent corners, Windows 11 Settings-style nav indicator. Changed
  `glass.css` and the console markup in `index.html`. No content or résumé changes.
- Nav highlight fix: on the live site the sliding pill sat below the nav list (under Contact).
  Cause: a cached old `site.css` with the new script, so the pill measured from the sidebar
  instead of the list. Pill now measures against the list with `getBoundingClientRect`, forces
  the list to `position: relative`, and re-measures after fonts load. Stylesheet links now carry
  `?v=YYYYMMDD` so browsers fetch fresh CSS after a push.

### 2026-10-15 (home PC via Claude, Projects)
- macOS glass restyle: new `glass.css` linked after `site.css` on `index.html` and
  `projects.html`. Ramiro first disliked the plain look with motion alone, approved the glass
  preview ("LOVE IT"). No content or résumé changes, so the PDF was not regenerated. Rules under
  Design → Glass look.
- Motion polish (uncommitted when written; Ramiro commits and pushes from PowerShell): spring
  hover/press on buttons, sidebar icon links, Links cards, nav links and the menu button; sliding
  active-section pill in the home-page sidebar nav (moves with the scrollspy, re-measures on
  resize and when the phone menu opens). Reduced-motion respected; phone layout and print
  checked. No content, headline or résumé changes, so the PDF was not regenerated. Motion rules
  recorded under Design.

### 2026-10-15 (home PC)
- Added this home-PC clone and the notes above; this changelog entry.
- `55eaa3e` Home + résumé: added hardware replacement, printers / Zebra label printers, barcode scanners,
  digital signage (dashboards and status boards on floor TVs/tablets) and client-side networking
  (DHCP, DNS, static IP) — new "hardware, printers & floor devices" duty group, new "Printers,
  scanners & signage" skill, résumé bullets and skills line. Tools chips: 10 highlighted (added
  Microsoft Office 365, Active Directory, Windows 11, "DHCP, DNS, Static IP", TCP/IP networking,
  Zebra, barcode scanners, digital signage). Headline unchanged. Résumé PDF regenerated (2 pages): to fit, the two
  PowerShell-tools bullets were merged into the WCM Toolbox bullet, the "Engineering & business
  applications" skills line was dropped, and Languages was shortened to one line.
- A job-tailored version with a different title was previewed but **not** adopted — Ramiro
  wants the site kept original, headline unchanged.
- LinkedIn (separate from the site, updated by Claude in Chrome): Help Desk Technician
  description and ~20 skills added on 2026-10-09; that description still mentions the removed
  work-instruction kiosks and needs a rewrite to match these rules. A mistaken "Ivanti" skill
  should be deleted.

### 2026-10-15 (work PC)
- `cb3d3a5` Projects: draggable, scrollable thumbnail strips.
- `6f54ce9` Projects: restored the Lab Instrument and Onboarding cards (dropped by mistake in
  the previous commit).
- `05a1920` Projects: Shift Dashboard & Status Board gallery with every status; dropped the
  sign-in tracker.
- `97063b3` / `cd198bc` Projects: sanitised screenshot gallery for the Employee Onboarding
  Document Suite card.
- `64bd251` Projects: sanitised screenshot gallery for the Lab Instrument Automation card.
- `339f879` Removed the retired projects from the home page and résumé section; regenerated
  `ramiro-herrera-resume.pdf`.
- `0e29128` Projects: removed six cards (see "Removed on purpose"), updated counts.
- `c5d267d` Projects: Quick Look-style screenshot viewer, gallery thumbnail styles, added the
  missing screenshots (Task App views, WCM Toolbox, WCM IP Scanner).
- `e3159ca` MyNotes card: four-view light-mode gallery.
- `e7164c7` **Split projects onto their own page** (`projects.html`, shared `site.css`), new
  work projects, updated skills/résumé, Task App screenshot.
- Added this `CLAUDE.md`.

### 2026-10-14 (evening, via PRs #1–#6)
- Phone layout: menu button, headline first, shorter page.
- Circular profile photo next to the name; larger name.
- README added.
- Restyle: Geist + JetBrains Mono, wider fluid layout, tighter phone terminal.
- Pocket card added; My Notes card updated for the online version.
- Source links dropped from project cards; screenshots only.
- Share preview `og-image.png` with `og:image` / `twitter:image`; canonical and `og:url` point
  at the GitHub Pages URL.

### 2026-09-23 → 2026-09-25
- v2 console redesign (`portfolio-v2.html` → `index.html`) adopted as the site; several
  upload/replace rounds; `CNAME` added and removed (no domain owned).

### 2026-03-11
- Initial v1 site (cream background, blue accent, DM Serif/DM Sans/DM Mono).

## Open items

- **Ramiro's Word résumé needs the new "Python 3 Migration" Selected-projects bullet** (added to the
  PDF and site on 2026-12-17). Add it to the Word file before the next export, or the next PDF will
  drop it. Exact text is the first bullet under Selected projects in `index.html#resume`.

- **Résumé MyNotes line still says "Node/Express and Postgres on Render"** (`index.html#resume`
  and the PDF). The database moved to Neon on 2026-11-06, so it should read "Node/Express on
  Render and Postgres on Neon". Per the 2026-11-03 résumé rule this comes from Ramiro's Word
  résumé: he updates the Word file and exports the PDF, then `index.html#resume` is matched to it.
- `images/mynotes.jpg` is unused — delete it if nothing else needs it (no duplicate images rule).
- Custom domain: still choosing a name; nothing registered.
- Keep adding certs / projects / job changes as they happen — only ones Ramiro names.
