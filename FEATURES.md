## Examples in the training list — local, not deployed (2026-11-17)

RowLens examples appear as normal cards (label Voorbeeld) in every signed-in user's training list,
under any club filter; search, dates, rower, boat and the checkboxes apply to them. Viewers outside
the owning club open them read-only in the normal training and video pages. Uitleg is text only;
RowLens admins publish an existing training from the training page. Plan:
docs/plans/examples-in-training-list.md.

## Help management and example feedback — deployed (2026-11-16)

Production **0.0.65 /sha-a42e2f1**, approved with “Merge en deploy”; #190/#191 merged and
CI/images/deploy green. Help create/edit/rename/existing-selection and publisher-only example
feedback are live. Readiness/DB32, retained publisher material and unchanged neighboring services
verified. Details: docs/runbooks/server-setup.md and DOCUMENTATION.md.

## Help example management (2026-11-16)

RowLens admins can create, rename, open the original editor and select existing club trainings
from Help. Existing publication requires inline audience confirmation and keeps the original owner;
only the selecting administrator’s annotations join the example. NL/EN controls and notices included.
Final combined web717/browser115 and parent Linux9 pass; no production rollout.

## Help example management — partially implemented locally (2026-11-16)

RowLens administrators can create a new example from Help, change its actual training title inline,
and open the normal training editor in the correct club. These reuse existing permissions and
publication behavior. Selecting an existing ordinary training is requested and awaits approval of
the proposed publication boundary. Stacked on example-feedback PR #190; no production rollout.

## Example notes and drawings — local review (2026-11-16)

Approved publisher-authored example feedback is now included read-only, with fixed publisher
attribution across creator transfers, drawing/boat-line overlays, text overlays and frame navigation.
Other authors/private metadata remain excluded. NL/EN management notices explain publication.
ADR-0030/migration0031; no production rollout yet. Validation is green: 700 web/DB,109 browser and42 edge cases; see TEST.md.

## 2026-11-15 — Whole-training sharing within the club

Implemented locally: rowers share their own trainings and coaches/admins share club trainings with
all current/future club members or selected individual accounts. Recipients remain read-only and
private feedback keeps its own permissions. Saving, conflict reload and inline revocation are in a
collapsed Training sharing card, with current club/audience and NL/EN Help. ADR-0029/migration0030;
local review http://127.0.0.1:5175/projects/rowlens/. New PR is stacked on #184; not deployed.

## 2026-11-15 — Restricted rower trainings, primary club and usage guide

Implemented locally: rowers read their own/participating trainings only, including cox; staff keep
club access. Primary club is an account preference and the initial training filter. Administrator
examples have a separate authenticated, cross-club read-only player independent of filters.
Private feedback stays private. Permanent NL/EN Help navigation explains current functionality.
ADR-0028/migration 0029; local review http://127.0.0.1:5175/projects/rowlens/. Not deployed.

# FEATURES

## CI feedback (2026-11-10)

Independent edge/image checks run alongside web; a conservative documentation-only path avoids
application/Docker tests while retaining policy, secrets and selector regression checks. All
code/configuration changes retain the full suite. Release and manual deployment gates unchanged.

## Sequential numeric release label (2026-11-10)

Status: implemented and verified locally; [PR #180](https://github.com/ewoutbarendregt/rowlens/pull/180) awaits review/release. Login and signed-in header show
only digits and dots, e.g. 0.0.59. The existing image-build counter advances the last component;
retries keep it. See ADR-0027. No additional production deployment has been performed.

## Automatic drawing save and direct selection delete (2026-11-10)

Status: merged as 7ed27be (#179); combined production release with #180 is explicitly authorized. Final point automatically persists
lines, arrows, angles and manual measurements/references. Selected editable objects expose a
compact trash icon (44px target) and delete immediately; failures remain visible/retryable.
Production remains sha-b9c983c. See ADR-0017 addendum.

## Brand and release/build display (2026-11-10)

Status: in progress (restored locally from eace60b; not merged/deployed). Show release + build in the
signed-in header and login, retain focus on rowing and make the RowLens brand return to trainings.
Root release is 0.0.0; build tags continue to identify each deployment. No release-policy change.

## Own-training/video reuse workflow (2026-11-09)

Status: in progress (implementation and local verification complete; not merged). Created by me filter,
same-club media reuse with independent feedback/analysis, and authorized read-only source annotation
references with creator/source switches. See ADR-0026 and docs/plans/training-video-reuse.md.
PR [#175](https://github.com/ewoutbarendregt/rowlens/pull/175) is ready for review. Production remains unchanged.

Status: `planned` · `in progress` · `done`. Priority per MoSCoW. Issues live on GitHub; this is the overview.
Statuses reviewed 2026-11-02 ("done" = merged to `main`; not necessarily deployed).

## Initial admission notifications and multi-club overview — local implementation (2026-11-08)

Approved scope implemented on `codex/feat/club-application-notifications` (ADR-0025, migration 0026,
27 migrations locally). New verified club signup queues individual NL/EN mail for current club
admins only; later club applications do not send these emails. Initial clubless signup and an
explicit clubless fallback after initial club rejection enter protected platform review, with
notifications/accept/reject links for RowLens admins. Decisions preserve account and unrelated
membership rights. Link GETs are read-only; sign-in preserves the review target and decisions need
inline confirmation/current authority/CSRF. Durable leases, deduplication and bounded retry survive
restarts; accepted means SMTP acceptance, not inbox delivery.

Training overview aggregates authorized clubs under separate TenantContext/RLS, with club and
actual-participation filters (cox seat 0 included), stable microsecond cursor pagination and explicit
club context when opening/creating. Existing profile completion and private feedback rules remain.
Local API readiness is healthy; dev UI: http://localhost:5174/projects/rowlens/. With SMTP absent,
the local entry point logs protected decision URLs as `development admission notification` in
/tmp/rowlens-unified-dev.log; synthetic injected delivery is used for tests.

Checks: **621** full web/DB, **38** focused, **34** browser (1000x540 Chromium and iPhone13 WebKit),
**50** worker and **77** deploy-script tests pass; typecheck/lint/build and formatting checked.
Browser screenshots inspected; checkbox uses the existing 44px touch label. The first browser run
found a bypassed name gate, duplicate email text and an unlabeled filter; fixed before final green
34/34. An introduced pagination precision error was fixed (BUG-057). Local function definition was
refreshed after the final platform-authority locking change; fresh test databases run the full
migration. No production merge/deploy, actual email or shared-server change performed.

## Explicit signup and optional club choice — deployed sha-a47111c (2026-11-07)

- Separate Sign in/Create account forms; signup chooses an active club or No club before email
  confirmation. Proof binds the choice; verification creates registration and optional request
  atomically. Existing accounts/roles survive retries; no automatic membership for new applicants.
- Registration result and club requests are accessible before names. Global Requests includes
  clubless registration and decided/archived club requests; club admins see their selected club's
  requests. Existing admission/role editing remains scoped and audited.
- Implemented locally with approved migration 0025 (26 total), ADR-0024; 608 web/DB and
  28 laptop/iPhone WebKit checks pass (plus final focused 42/42 account checks). Merged #159 and deployed;
  two public production form checks pass. Admin email notifications,
  historical signup reconstruction and branding remain outside this follow-up.

## Unified accounts and club admission — deployed sha-dd71f78 (2026-11-07)

| Feature | Status |
| --- | --- |
| Account requests and email verification, account-only profile/status | done; PR #157, deployed |
| Several clubs per account; roles and access per club; club choice | done; PR #157, deployed |
| User table: 17-field filtering/sorting, column selection, paging and full editor | done; deployed, verification in TEST.md |
| Verified email changes with owner confirmation and protected global role controls | done; deployed, migration 0024 applied |
| Users navigation: all accounts for platform admins, own-club members for club admins | done; deployed, zero-membership editing covered |
| Club administration: all members, role assignment and Requests tab | done; deployed, verification in TEST.md |
| RowLens-admin club directory with create/edit/archive/restore | done; deployed, verification in TEST.md |
| Club-admin admission and rejection of applications | done; PR #157, deployed |
| RowLens-admin club management and full content/user settings access | done; PR #157, deployed |
| Retire Rowers UI/CRUD/inline creation; account-backed selectors | done; unified-user flag enabled in production |
| Explicit historical identity mapping and canonical account backfill | done; 7 real production mappings await administrator action |
| Club logos and chosen interface design | planned later, not implemented |

This direction supersedes the earlier no-account roster and name-only claiming goals below.

## Focus now: coach & rower workflow (epic #102)

Set by Ewout on 2026-11-02: the next work makes RowLens useful for coaches and rowers, before
growth features. Suggested order:

| Feature | Who | Priority | Status | Issue |
|---|---|---|---|---|
| Club roster: add rowers without an account, pick known rowers | coach | must | done locally, PR open | #104 |
| Session lineup: who sat in which seat (coastal boats first) | coach | must | done locally, PR open | #103 |
| Crew from the whole club (unified accounts): any club member, add a name without an account, club admin links it to an account later (BUG-077, ADR-0021 amendment) | rower | must | done locally, PR open | — |
| Assign a note to one or more rowers | coach | must | done locally, PR open | #105 |
| Show notes in the video, on/off toggle | coach, rower | must | done locally, PR open | #106 |
| Note visibility: share with a teammate or the whole crew | rower | must | done locally with #40 (role visibility), PR open | #112 |
| First login: claim notes made under my name | rower | must | decision needed (name matching) | #110 |
| Sessions list as start page: filter and sort; admin sees all, others their own | everyone | must | done locally, PR open | #108 |
| Look of the mockups (Classical): login, header, sessions table per month | everyone | must | done locally, PR open | ADR-0014 |
| Video page from the mockups; author = your account | coach, rower | must | author + notes in video (#125) and layout 1e (#128) deployed; "For" chips per seat done locally, PR open | ADR-0014 |
| Technique analysis: what coaches look at first (blade, angles per phase, crew uniformity, wrist; the head coach's full list: upper body, hand and blade height, slip, rolls, boat speed) | coach | must | backlog, after stroke marks (#85); boat speed needs a decision (video vs. imported sensor data) | #127 |
| My notes: feedback for me from every coach, with the video moment | rower | must | planned | #109 |
| Reassign a note to someone else | rower | should | decision needed (free or coach-approved) | #111 |
| Dictate a note and transcribe it | coach | should | decision needed (where transcription runs, ADR-0010) | #107 |
| Mark strokes: catch, half slide, finish; rate, drive, recovery, ratio per stroke | coach | must | deployed (ADR-0016) | #85 |
| Jump to the previous / next stroke moment from the player controls; off with a hint without marks | coach, rower | must | done locally, PR open | #85 |
| Angles per rower and phase: knee, hip, elbow, upper body vs boat (boat line per moment); finger-friendly drawing | coach | must | deployed (ADR-0017) | #127 |
| Boat line found in every frame (waterline bow to stern, follows it out of the picture); coach's line wins and steers the search; bow side once per video | coach | must | withdrawn 2026-11-28: after upload only the renditions; draw the boat line yourself (ADR-0018) | #127 |
| Names in the account menu; default boat; rename a session; who made it and when; videos first on the session page | everyone | must | done locally, PR open | — |
| Zoom into part of the picture (pinch, ⌘/Ctrl + scroll, + − 0, corner buttons; drag to pan); controls stay usable, drawings zoom along | coach, rower | must | done locally, PR open | — |
| Move a saved drawing, measurement or boat line on the picture by dragging its points; choose a measurement's rower and joint in the picture; drawings only on their own frame | coach | must | deployed (#142, ADR-0017 addendum); control placement fix pending review | #141 |
| Editing controls below the picture: unobstructed lines/angles/boat lines, 44 px controls, fullscreen; focused laptop + iPhone WebKit regression suite | coach | must | fixed locally, pending review (BUG-021) | #141 |
| Playback after touch drawing: speed and pause activate on pointer release, with keyboard support and explicit release of drawing captures | coach, rower | must | candidate fix locally; physical iPhone confirmation pending (BUG-022) | — |
| Choose a moment to delete via a trash icon on each stroke row, with inline confirmation; retain loose-mark removal | coach | must | updated locally, pending review; replaces the separate mark editor | #85 |
| Direct drawing points: visible first dot, no progress menu between taps; adjust/save controls after completion | coach, rower | must | done locally, pending review (BUG-024) | #141 |

Needed alongside, because rowers must be able to log in and be told about feedback: e-mail login
configured on production (#28–#30), notifications (#62/#63), annotation status (#61), and the privacy
statement covering roster names of people without an account (#64).

## M0 Foundation

| Feature | Priority | Status |
|---|---|---|
| Monorepo, CI (lint/type/test/build/scan), templates, ADRs | must | done |
| Base-path-aware web skeleton + health endpoints | must | done (#19), live at trustable.nl/projects/rowlens |
| Manual CD to trustable-prod with rollback (no staging: local + prod only) | must | done (#25, #98) |
| Media storage (directory store, 30 GB cap, 85 % disk pause) | must | done; disk alerts (#36) planned |
| E-mail OTP login, sessions, CSRF, rate limits | must | done (#101), not yet configured on production (needs Resend) |
| i18n framework NL/EN | must | in progress: Dutch default + language switch done locally, PR open (ADR-0015); catalog format and lint rule planned (#34) |
| Observability: structured logs, error tracking, metrics | must | planned (#35) |
| DB backups off-server + restore test | must | planned (#37); pre-deploy backups exist |

## M1 MVP

| Feature | Priority | Status |
|---|---|---|
| Clubs, memberships, crews, roles rower/coach | must | in progress: club + membership exist; crews (#41) and roster (#104) to do |
| Invitations by e-mail | must | in progress: admins admit people with a role + invitation mail (PR open); token links later (#42) |
| Tenant isolation (RLS) + cross-club tests | must | done for current tables (#39) |
| Sessions with optional metadata | must | in progress: create/list/delete done; lineup (#103) and other metadata to do |
| Resumable phone upload (tus) | must | done; real-device 4K test (#45) to do |
| Transcoding (CFR, short GOP, renditions, poster) | must | done; thumbnail sprite (#52) to do |
| Player: 0.25/0.5/1×, ±1 frame, ±0.1 s, loop, fullscreen iOS/Android, keyboard | must | done; scrub thumbnails (#52), Android check (#51) and accessibility pass (#56) to do |
| Conversation per session with timestamp links | must | planned (#57, #58) |
| Annotations: text, line, arrow, angle; open/resolved/focus | must | text and drawings done (#59, #60); status (#61) planned |
| E-mail notifications with opt-out | must | planned (#62, #63) |
| Delete sessions/videos (hard delete) | must | session delete done; audit log (#43/#50) to do |
| Privacy statement, data export, account deletion, audit log | must | planned (#64–#66, #43) |

## M2 Analysis (outline)

Pose estimation · stroke phases · stroke rate / ratio / rhythm · crew sync · traceability UI ·
reference model comparison · rower-facing explanations + drills · eval suite in CI — all `should`.

## M3 Growth (outline)

Club self-onboarding · side-by-side comparison · trends · goals · more languages · PWA push — `could`.

## Stroke controls update (2026-11-06)

- Inline per-row moment selection replaces the separate removal section; no whole-stroke deletion.
- ↓ Catch / ↑ Finish frame tools above the video, including phone/fullscreen, are implemented locally for review.

## Admin user settings (#151)

Approved 2026-11-06 and implemented locally (ADR-0019): one central account/profile/preferences set;
all seven non-empty rower/coach/admin combinations. Admin → Users searches the current club's
accounts and edits profile, roles and all five display/video preferences. Never-signed-in access
grants show their account status. E-mail remains a read-only login identity.

Rower-only users see Trainings and own settings; the standalone Rowers route/directory and roster
writes are denied by API guards and RLS. Training-scoped crew names remain available. Coach/admin
capabilities are additive. Account preferences synchronize across devices; explicit legacy import
fills only uninitialized fields, revisions prevent stale overwrites, and administrative edits are
audited atomically. Local checks pass, including full local/edge E2E and the iPhone WebKit/1000×540 matrix. PR [#152](https://github.com/ewoutbarendregt/rowlens/pull/152) is open; not merged or deployed.

## Club training browsing and editing (#154)

Implemented locally after approval: all club trainings visible to rowers, coaches and
admins. Foreign trainings are fully read-only for rower-only users, including their own previously
authored feedback. Coaches/admins may edit others' trainings; combined roles retain those rights.
Separate read/write UI/API/RLS permissions and pre-media guards, with no cross-club widening.
Migration 0019 and API/UI implementation are verified locally, including iPhone WebKit/1000×540.
Ready in [#155](https://github.com/ewoutbarendregt/rowlens/pull/155); see docs/plans/154-club-training-readonly.md and ADR-0020. Not merged/deployed.
