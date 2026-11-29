### [BUG-078] Edge `assign.spec` times out on the frame-5 note field under load — severity: low
**Location**: apps/web/e2e/assign.spec.ts:42
**Status**: open
**Found**: 2026-11-24
**Description**: In the first full `scripts/check.sh` run the edge E2E `assign a note to the whole crew…` timed out (30 s) waiting for the "Note at frame 5" field after five `.` presses: the note form opened at another frame or not at all. The Mac was busy (the edge stack builds after the full web E2E). Rerunning the edge section alone passed 42/42 (38 skipped). Probably the same family as the first-step-key load flakes noted on 2026-11-03.
**Fix**: —

### [BUG-077] `docker load` unpack errors do not stop the deploy — severity: low
**Location**: scripts/deploy.sh (upload step, `gunzip | docker load`)
**Status**: fixed
**Found**: 2026-11-24
**Description**: In the first local deploy (`sha-1b54aa5`), `docker load` on Contabo (containerd image store) printed "Error unpacking image … failed to extract layer … no such file or directory" (web) and "lease does not exist" (worker), yet exited 0 and both images were listed. The feelz and AudioScribe deploys ran on the same host minutes earlier, so concurrent containerd activity is a likely cause. Compose unpacked the images when creating the containers (ready took ~2.5 min) and production works, but the script would not notice a load that really failed until `up`, where `rowlens-deploy` rolls back.
**Fix**: The upload counts only when `docker load` exits 0, its output has no unpack/extract errors, and `docker create --pull never --network none` succeeds for both images (forces every layer to unpack; the throwaway `rowlens-loadcheck-*` container is removed at once). Otherwise it loads once more, then stops before `rowlens-deploy` with nothing changed. Branch claude/fix/077-docker-load-check.

### [BUG-076] Local image builds fail on ghcr.io base images with "denied" — severity: medium
**Location**: worker/Dockerfile:9 (`COPY --from=ghcr.io/astral-sh/uv:0.12`), scripts/deploy.sh (build step)
**Status**: fixed
**Found**: 2026-11-24
**Description**: The first local dry run built rowlens-web but failed the worker: `failed to fetch oauth token: denied`. Ewout's Mac has a ghcr.io token in Docker Desktop's keychain that GitHub now rejects (private and public ghcr images alike); the Docker CLI uses it even with an empty `DOCKER_CONFIG`, falling back to the keychain helper. Anonymous `curl` to ghcr.io works.
**Fix**: `scripts/deploy.sh` builds with a throwaway client config whose credential helper never returns credentials, so base images are pulled anonymously; nothing in `~/.docker` or the keychain is read or changed. `docker logout ghcr.io` on the Mac would also clear it (Ewout's call). Branch claude/ci/local-deploy-contabo.

### [BUG-075] Editing `scripts/deploy.sh` while it runs breaks the run, which can still exit 0 — severity: low
**Location**: scripts/deploy.sh
**Status**: fixed
**Found**: 2026-11-24
**Description**: bash reads a script while running it. Rewriting the file during a dry run made it die with a syntax error after the build, and the wrapper still reported exit 0. A real deploy could stop between upload and the server step.
**Fix**: The script body is one `{ … exit; }` block, so bash parses all of it before running; a later edit can't change a running deploy. The server step is also guarded by its end marker and the image-tag check. Branch claude/ci/local-deploy-contabo.

### [BUG-077] A rower can't pick club members or add names for a training's crew — severity: medium
**Location**: apps/web/src/server/api/rowers.ts:116, apps/web/src/server/api/lineups.ts:115
**Status**: fixed
**Found**: 2026-11-21
**Description**: With unified accounts a rower making a training saw only themselves and rowers from trainings they could already see (2 of the pilot club's 10 members), saving others failed, and adding a name was switched off. The crew should come from the whole club, and someone without an account can be added by name.
**Fix**: Migration 0034 (`rowlens_crew_target`, `rowlens_crew_candidates`, `rowlens_add_crew_name`); `GET /api/sessions/:id/rowers?crew=true` and `POST /api/sessions/:id/rowers` for whoever may edit the training; lineups and angle measurements accept those crew members. Club admins link a name to an account later in Club administration (existing `rowlens_link_legacy_person`). Amends ADR-0021.

### [BUG-074] Rowers of the owning club don't see an example's notes — severity: medium
**Location**: apps/web/src/server/db/migrations/0031_example_feedback.sql (`annotation_role_read`), apps/web/src/client/sessions/filter.ts (`withExamples`)
**Status**: fixed
**Found**: 2026-11-21
**Description**: A member of the club that owns an example who can also read the training normally (shared with the club or with them, in the crew, or made it) opens it through the normal training/video pages and `/api/videos/:id/annotations`. There the normal rower rule applies (only notes shared with or written by them), so the publisher's notes and drawings are missing, although every other signed-in account sees them through `/api/examples/:id`. Reproduced by a db test: 200 with 0 notes for a rower of the owning club, example shared with the club.
**Fix**: Migration 0033: the ordinary annotation read policy also admits the publisher's annotations of a published example (`rowlens_published_example_annotation`), only on videos the viewer already sees. Branch claude/fix/example-notes-for-members.

### [BUG-073] Admin creator select overflows the training page on iPhone — severity: low
**Location**: apps/web/src/client/styles.css (`.creator`)
**Status**: fixed
**Found**: 2026-11-17
**Description**: On a training page as RowLens/club admin, the "Maker" select (coach e-mail addresses) and its hint were 448px wide on a 390px iPhone 13 screen, so the page scrolled sideways. Found by the new publish-from-training browser test.
**Fix**: Constrain the creator label, select and hint to the container width (`max-width: 100%`, `min-width: 0`, wrapping). The iPhone WebKit visibility case now passes the no-horizontal-scroll check.

### [BUG-072] Help management controls duplicate after catalog loading — severity: low
**Location**: apps/web/src/client/help/Examples.tsx
**Status**: fixed
**Found**: 2026-11-16
**Description**: Create and existing-picker siblings reused the same actor key, causing React reconciliation to duplicate the create button after catalog state changed. The new picker confirmation also inherited34px global controls despite a44px scoped rule.
**Fix**: Use distinct actor-scoped sibling keys and a more specific44px picker confirmation rule. Browser regressions failed on all three viewports before the correction; final verification is recorded in TEST.md.

### [BUG-071] Native example-creation selects are too short for touch — severity: low
**Location**: apps/web/src/client/styles.css
**Status**: fixed
**Found**: 2026-11-16
**Description**: Visual review and a measured iPhone WebKit regression found 24px club/boat selects in the new Help creation form, below the required forgiving touch target.
**Fix**: Scope minimum/actual 44px select height to the example-creation form. Tests measure every input/select/button and the complete final twelve-case browser run passes on iPhone and both laptop sizes.

### [BUG-070] Paused example note jumps stall the decoded picture in Linux WebKit — severity: medium
**Location**: apps/web/src/client/help/ExamplePage.tsx, apps/web/src/client/player/frames.ts
**Status**: fixed
**Found**: 2026-11-16
**Description**: Clicking below-video notes scrolls the paused picture out of view. A synchronous scroll-back and seek acknowledges currentTime.35 but leaves the decoded image and rVFC metadata at0. After allowing a paint, GStreamer reports the seek time.35, which the former midpoint rule rounds to11 instead of10.
**Fix**: Reveal the stage, allow an intervening paint using cancellable animation-frame callbacks, then seek. Use the first quarter of the CFR interval rather than its midpoint, retaining a timestamp boundary margin through240fps. Display remains callback-derived. All eight new arithmetic regressions fail before/pass after; actual picture fingerprint and all nine browser tests pass in matching Linux Playwright1.64.1, including iPhone WebKit. Remote CI still needs to verify the repair.

### [BUG-069] Browser helper readiness can intermittently expire during account/filter navigation — severity: low
**Location**: apps/web/e2e/unified-users.spec.ts:81; apps/web/e2e/helpers.ts
**Status**: open
**Found**: 2026-11-16
**Description**: An initial WebKit directory run reached the Users page but its newly added filter was absent; a separate heavily loaded run completed login verification while the status response remained pending beyond the helper's 5-second account-menu assertion. No product access defect was reproduced. Targeted and complete serialized reruns pass (34 unified, 9 sharing).
**Fix**: Preserve initial traces under /tmp/rowlens-example-unified-initial and /tmp/rowlens-example-sharing-delayed; investigate readiness if it recurs. No unrelated product or timeout change in the example-feedback fix.

### [BUG-068] Example viewer omits saved notes and drawing overlays — severity: medium
**Location**: apps/web/src/client/help/ExamplePage.tsx; apps/web/src/server/repositories/examples.ts
**Status**: fixed
**Found**: 2026-11-15
**Description**: User found examples in Help but cannot see their notes/lines. Example API intentionally excludes annotations under restrictive RLS; the example player also lacks drawing/note overlays, even for already supplied boat lines.
**Fix**: Approved ADR-0030/migration0031 freeze the original publisher and admit only their own example annotations under restrictive RLS. Safe projection and read-only drawing/text/boat-line overlays with frame navigation are implemented; 700 web/DB and 109 browser cases pass locally. No production rollout yet.

### [BUG-064] Delayed primary-club initialization overwrites manual choices or navigation — medium
**Location**: apps/web/src/client/sessions/SessionsPage.tsx
**Status**: fixed
**Found**: 2026-11-15
**Description**: Sharing browser setup selected Alpha before settings loaded, then the delayed Beta
primary preference reset it. A captured WebKit trace also showed the pending filter URL mirror
return to Sessions after the user clicked Clubs. Both violate an explicit user choice.
**Fix**: Track manual club choices during initialization, preserve other draft filters, and verify
the live pathname before mirroring query parameters. Dedicated delayed-response regressions cover
manual selection and leaving the list on all three browser sizes.

### [BUG-062] Rower training visibility exceeds creator/participant scope — medium
**Location**: apps/web/src/server/db/migrations/0019_club_training_permissions.sql
**Status**: fixed
**Found**: 2026-11-15
**Description**: The earlier approved club-wide read policy does not meet the revised requirement:
rowers must see only trainings they created or participate in. Parent feedback checks must enforce
this even for old own/shared feedback. Staff access and deliberately published examples are separate.
**Fix**: ADR-0028/migration 0029 adds creator/lineup read scope, parent feedback checks and isolated
read-only authenticated example access, with API/SQL and browser regressions.

### [BUG-063] Lineup browser fixture submits before asynchronous rower selection — low
**Location**: apps/web/e2e/lineup.spec.ts
**Status**: fixed
**Found**: 2026-11-15
**Description**: A typed name satisfies the input-value assertion before inline account creation
selects the rower. The captured save request contained seat 1 only, so the server correctly saved
one seat and the reload assertion failed.
**Fix**: Wait for the picker to close after completed selection before saving; desktop/mobile
focused checks pass. No product behavior change was needed for this test race.

# BUGS

Known issues and fix status. Format: see `~/.claude/CLAUDE.md`.

### [BUG-067] CI serializes independent checks and retests documentation — severity: low
**Location**: .github/workflows/ci.yml
**Status**: fixed locally; CI validation pending
**Found**: 2026-11-10
**Description**: Edge/image checks wait for every web browser variant despite consuming no output
from that job. Documentation-only PR #181 also runs all application/Docker suites (13m19s).
**Fix**: Conservative Markdown-only selection with full-suite fallback, and parallel independent
jobs. All code/configuration changes still require every existing suite; manual deployment is unchanged.

### [BUG-066] Web CI exhausted its budget during slow dependency preparation — low
**Location**: .github/workflows/ci.yml:41
**Status**: fixed in candidate; awaiting fresh CI
**Found**: 2026-11-10
**Description**: The 15-minute web job repeatedly times out after successful tests when browser/media
package preparation is slow, blocking otherwise valid releases (42795678658, prior 42781740051).
**Fix**: Allow 25 minutes for that job; retain every check and require a fully green run before merge.

### [BUG-065] Visible version used a hash instead of sequential numbers — low
**Location**: apps/web/src/client/useAppVersion.ts; .github/workflows/images.yml
**Status**: fixed locally; awaiting release
**Found**: 2026-11-10
**Description**: The displayed v0.0.0+sha-... identified a build, but did not meet the owner's
requirement for a numeric sequential version.
**Fix**: Generate major.minor.<image workflow run number>, bake it into the client and image
metadata, and display it identically on login/header. Reruns retain the number; 660 web/DB and
six focused browser checks plus an actual Docker image verification pass. See ADR-0027.

### [BUG-064] Drawing endpoints remained unsaved until a separate Save action — medium
**Location**: apps/web/src/client/drawing/DrawingLayer.tsx
**Status**: fixed locally; 48 editing browser checks pass, awaiting release
**Found**: 2026-11-10
**Description**: Completing a drawing still required the Save strip, so its endpoints could be lost
when leaving drawing mode. The requested selected-object direct deletion control was absent.
**Fix**: Save automatically on the last point, retain/retry failed writes on the original frame,
and expose direct deletion for a selected editable object with existing tenant-scoped endpoints.

### [BUG-063] Built version/header display omitted from deployment — low
**Location**: apps/web/src/client/ui/AppHeader.tsx; apps/web/src/client/useAppVersion.ts
**Status**: fixed locally; PR #177 awaiting release
**Found**: 2026-11-10
**Description**: The already-built eace60b brand/version commit stayed on the local club-editor
branch. Isolating training reuse for PR #175 excluded it, leaving production with a raw build tag
on login and no release/build version in the signed-in header. The omission was not reported.
**Fix**: Restore the existing product files on a branch based on live main, with red-before/green-after
login/header checks, real-length SHA layout and semantic-tag cases. Retain unrelated work separately;
no production rollout has been performed for this repair.

### [BUG-062] Rejected uploads retained a physical-asset quota reservation — medium
**Location**: apps/web/src/server/db/migrations/0028_training_video_reuse.sql:140
**Status**: fixed locally before release
**Found**: 2026-11-09
**Description**: Review of the new physical-asset quota helper found it counted rejected uploads,
whose bytes have already been removed. This could falsely exhaust the upload cap. Existing quota
behavior excludes rejected uploads; shared recordings must still be charged exactly once.
**Fix**: Exclude assets whose canonical status is rejected. The existing-data/old-image migration
regression fails with 75 reserved bytes instead of 60 before the fix, and verifies rejection and
last-entry deletion release the reservation. No production incident or deployment.

### [BUG-058] CI signup screenshots and shared directory quota exhausted — medium
**Location**: apps/web/e2e/unified-users.spec.ts; apps/web/e2e/server.ts
**Status**: fixed locally; fresh CI pending
**Found**: 2026-11-08 (PR #163 CI run 42468395663)
**Description**: Linux WebKit could not capture accumulated global request lists above 32767 device pixels, and fast shared-IP tests/retries exhausted the 30/minute public registration-directory limit.
**Fix**: Capture the asserted request element rather than the unbounded page. Add a validated registration-directory limit (production default remains 30/minute); only the synthetic E2E server configures 1000. A database regression enforces the configured limit. No production setting changed.

### [BUG-057] New cross-club pagination dropped microsecond ties — medium
**Location**: apps/web/src/server/repositories/session-list.ts; apps/web/src/server/auth/unified-gate.ts
**Status**: fixed locally before release
**Found**: 2026-11-08
**Description**: During implementation, JavaScript Date precision truncated PostgreSQL timestamps in the new list cursor, skipping remaining rows with the same timestamp after the first 100 results.
**Fix**: Preserve UTC microseconds in SQL cursor text and use stable date/timestamp/UUID ordering. Database regression verifies 103 tied/multi-club rows appear exactly once across pages. Not deployed.

### [BUG-056] Registration codes bounce at Microsoft due to sender authentication — high
**Location**: shared trustable.nl DNS; docs/security/bug-056-registration-mail-auth.md
**Status**: in-progress (DNS repair verified; awaiting fresh registration mail receipt)
**Found**: 2026-11-08
**Description**: Registration OTP is issued and SMTP accepts it, but three provider records show later bounces. Microsoft returns 550 5.7.1 AS9031519 for missing sender authentication. Live DNS lacks send-subdomain SPF and DMARC; configured DKIM exists. Some existing-login mail is delivered; the issue is not restricted by account age.
**Fix**: Prepared exact two-record DNS addition and end-to-end receipt checks in docs/security/bug-056-registration-mail-auth.md. Owner added both records; 10/10 authoritative/public DNS checks pass. No agent test mail sent; retain open until a fresh registration mail is received.

### [BUG-054] Active production kernel has a critical vendor IPv4/TCP advisory — critical
**Location**: docs/security/2026-11-07-production-dependabot-review.md; trustable-prod kernel 6.8.0-147-generic
**Status**: fixed (patched kernel running; post-reboot checks pass)
**Found**: 2026-11-07 (read-only production security review)
**Description**: Canonical identifies CVE-2026-98432 as critical with potential remote code execution in IPv4 TCP handling; the initial CVE page still described Noble's fix as in progress. Production's kernel is in that affected family and has public TCP services. Independent of Dependabot; no exploit or compromise was demonstrated. Additional current-kernel advisories require review.
**Fix**: Follow-up verifies 6.8.0-149.149 in ordinary noble-updates and its downloaded changelog contains the fix. Executed the explicitly approved pinned four-package helper and full-server reboot. At 2026-11-07 20:17 UTC, fresh SSH confirms kernel149, all eight service images preserved, Docker/UFW active, five public HTTP checks passing and unchanged database aggregates/permissions (26 migrations). Old kernel147 remains installed. See docs/security/bug-054-kernel-remediation.md. Other findings in BUG-055 remain open.

### [BUG-055] Existing container and shared-runtime security maintenance backlog — high
**Location**: apps/web/Dockerfile; worker/Dockerfile; docs/security/2026-11-07-production-dependabot-review.md
**Status**: open
**Found**: 2026-11-07 (image and host package review)
**Description**: Exact image scans flag existing zlib/media-library/npm-tooling advisories; the shared Docker 29.2.1 runtime predates later security fixes. Raw scanner totals include repeated, unused-tool and optional-feature matches, so they are not confirmed independent exploit paths. Two moderate application dependency advisories remain; Python production audit has none. No Dependabot proposal was merged or caused these findings.
**Fix**: Prepare manually reviewed image/dependency/media-hardening changes and a separately approved shared-host maintenance plan. Preserve vendor severity/reachability distinctions and regression checks; do not merge bot updates or automatically change the host.

### [BUG-053] Repeat signup confirmation showed the first club choice — low
**Location**: apps/web/src/server/db/migrations/0025_explicit_registration.sql (rowlens_my_registration)
**Status**: fixed (deployed sha-a47111c)
**Found**: 2026-11-07 (final review of PR #159)
**Description**: The immutable first signup record was also used for the confirmation banner, so a repeat signup for another club could show the original choice even though its actual application was correct. Clubless copy also described current membership rather than the submitted choice.
**Fix**: The own confirmation projection uses the latest successfully verified signup intent, including explicit no-club, without exposing proof secrets or mutating history. Copy describes the signup choice. Focused database and laptop/iPhone regressions preserve existing identity/memberships and initial registration history.

### [BUG-052] Registration has no club choice or clubless request record — medium
**Location**: apps/web/src/client/auth/LoginGate.tsx; apps/web/src/client/sessions/RequireAuth.tsx; apps/web/src/server/auth/unified-gate.ts
**Status**: fixed (deployed sha-a47111c)
**Found**: 2026-11-07 (production feedback after PR #157)
**Description**: Email entry only requests a login code. Club choice requires later verification and name completion, and the Requests view includes only explicitly submitted club applications. There is no distinct registration form or administrator-visible clubless registration record.
**Fix**: Approved ADR-0024/migration 0025 separates login/signup, binds optional club choice to email proof and atomically records registration/application. Global Requests includes clubless signup and decided statuses; club administrators see only their selected club. Account club/status pages no longer require names first. Verified with 608 web/DB tests, final focused 42/42 and 28 laptop/iPhone WebKit cases.

### [BUG-051] Enabled-auth release image smoke lacked SMTP fixtures — low
**Location**: .github/workflows/ci.yml
**Status**: fixed
**Found**: 2026-11-07 (CI run 42390255322)
**Description**: Enabling unified authentication in release images caused the isolated image smoke to fail production configuration validation because SMTP fixtures were absent.
**Fix**: Supply synthetic SMTP configuration to the smoke container; keep production validation intact. CI checks ready status and enabled unified authentication without sending mail.

### [BUG-050] Concurrent/recycled email could redirect a club admission — high
**Location**: apps/web/src/server/db/migrations/0024_account_management.sql
**Status**: fixed
**Found**: 2026-11-07 (unreleased identity concurrency review)
**Description**: Email-keyed provisioning/admission could read an address before its verified change and write a grant afterward; a later editor submission could target a different account that reused the old address.
**Fix**: Bind editor grants to immutable account ID and expected membership state. Coordinate confirmation, OTP/provisioning/adoption, approval and initial-admin writers through identity/mailbox/admission locks and fresh email checks. A real queued-lock regression rejects stale admission and a recycled-address form, while the updated address grants only the intended account.

### [BUG-047] Club-admin email confirmation could transfer other-club authority — high
**Location**: apps/web/src/server/db/migrations/0024_account_management.sql
**Status**: fixed
**Found**: 2026-11-07 (during unreleased implementation review)
**Description**: New-mailbox proof alone would allow a club administrator to change a member's login to a mailbox they control, inheriting that member's other-club/global authority.
**Fix**: Club initiators cannot confirm for another user. The target must authenticate their existing account and enter the new-mailbox code on the owner confirmation page; requester authority is rechecked. SQL/API and laptop/iPhone browser regressions preserve other-club membership/roles and reject the initiator's confirmation.

### [BUG-048] Empty reserved-address arrays produced invalid email-proof SQL — medium
**Location**: apps/web/src/server/auth/account-management.ts
**Status**: fixed
**Found**: 2026-11-07 (new integration tests)
**Description**: Direct Drizzle interpolation of an empty address array generated a SQL list rather than a typed text-array value; request tests returned 500.
**Fix**: Build the bound array from JSON text through jsonb_array_elements_text. Tests cover empty and configured address lists, protected sources/destinations and duplicate addresses.

### [BUG-049] Null SQL proof/authority inputs needed explicit refusal — medium
**Location**: apps/web/src/server/db/migrations/0024_account_management.sql
**Status**: fixed
**Found**: 2026-11-07 (unreleased permission-layer review)
**Description**: HTTP validation rejects null, but SQL three-valued comparisons alone would not reliably refuse a null hash or null role state in a direct protected-function call.
**Fix**: Explicit null guards for hashes, expected/enabled authority and identity revision, plus a verified-target requirement. Direct app-role SQL regressions reject null proof/authority inputs and API tests reject unverified targets.

### [BUG-046] Global account settings incorrectly required a selected club — medium
**Location**: apps/web/src/server/auth/unified-gate.ts:168
**Status**: fixed
**Found**: 2026-11-07
**Description**: The global Users page could list accounts without memberships, but its settings API still required an explicit club when multiple clubs existed. A platform administrator with no selected club received 404.
**Fix**: Scope only the exact administrative user-settings route to the global account for persisted platform actors. Tenant administrators retain live club/target-membership checks. Protected account read/save audits use UUIDs in the repository transaction; a regression verifies an account with zero memberships, revision conflict and withdrawn platform authority.

### [BUG-045] Unified club member list included unused access addresses — medium
**Location**: apps/web/src/server/api/access.ts:128
**Status**: fixed
**Found**: 2026-11-07
**Description**: The unified club member list inherited the legacy allowlist register and could show addresses without a club membership. A membership without a matching grant was also mislabeled server-managed, obscuring role editing.
**Fix**: In unified mode, enumerate actual current-club memberships and mark membership-only entries editable unless explicitly server-managed. Integration coverage checks all members, exclusion of other-club/account-only users, role assignment and cross-club denial. Legacy feature-off behavior remains.

### [BUG-044] Platform bootstrap fails on audit parameter type inference — medium
**Location**: apps/web/src/server/db/grant-platform-admin-cli.ts:25
**Status**: fixed
**Found**: 2026-11-07
**Description**: The operator bootstrap reused one parameter in UUID and text contexts without first fixing its type. PostgreSQL rejected the audit insert with 42P08 and rolled back the administrator grant.
**Fix**: Cast the parameter to UUID explicitly, then convert that UUID to audit text. Real CLI subprocess integration tests cover a verified grant, repeat invocation with exactly one audit event, unverified-account refusal and email non-disclosure.

### [BUG-043] Missing club context could silently select a different membership — medium
**Location**: apps/web/src/server/auth/unified-gate.ts:122
**Status**: fixed
**Found**: 2026-11-07
**Description**: An old tab or API client without a club UUID could use the first available club after memberships changed. Both clubs were authorized, but a mutation could land in an unintended club.
**Fix**: Require explicit context on club content routes whenever more than one club is available. Global account operations remain independent, and tests require 404 for ambiguous reads and training creation while explicit A/B requests keep their own roles.

### [BUG-042] Upload responses could precede commit and busy-slot release — high
**Location**: apps/web/src/server/api/uploads.ts:171
**Status**: fixed
**Found**: 2026-11-07
**Description**: PR CI observed a completed upload before its processing job was visible and an immediate termination still returning 423. Reply.send inside the transaction acknowledged the request before COMMIT/final cleanup.
**Fix**: Return plain transaction outcomes and send only after commit and slot release. A deferred PostgreSQL commit gate fails before the fix and passes after; 13 upload tests, 541 full web/DB tests and 6 upload/permissions browser cases pass locally.

### [BUG-038] Account-first admission could bypass existing admin safeguards — high
**Location**: apps/web/src/server/api/access.ts:160
**Status**: fixed
**Found**: 2026-11-07
**Description**: The new admission path needed the same immutable server-admin, self-demotion and last-club-admin protections as existing role updates. A global administrator's independent non-admin club role must remain editable.
**Fix**: Check server-managed identities before the new path and enforce existing-member safeguards in the serialized SQL operation. An integration regression covers self, last-admin, server-admin and global-admin-as-rower cases.

### [BUG-039] Legacy session adoption could revive a withdrawn proof — high
**Location**: apps/web/src/server/auth/unified-gate.ts:86
**Status**: fixed
**Found**: 2026-11-07
**Description**: Fallback lookup must not accept a legacy bearer after its adopted account proof is revoked, and old logout must invalidate the adopted proof during an upgrade/rollback window.
**Fix**: Lock before adoption, preserve token revocation on conflicts, synchronize legacy logout, and re-resolve the account proof without an independent permissive fallback. Tests verify legacy logout, membership revocation and account logout-others.

### [BUG-040] Tenant-only account-access policies allowed role mutations without club-admin RLS — high
**Location**: apps/web/src/server/db/schema.ts:169
**Status**: fixed
**Found**: 2026-11-07
**Description**: API admin guards protected access management, but membership/access tables lacked restrictive policies rejecting role writes from ordinary same-club contexts.
**Fix**: Add restrictive membership/access/access-log policies in migration 0022, with direct SQL self-escalation and two-club regressions.

### [BUG-041] Account-only routing considered query text — medium
**Location**: apps/web/src/server/auth/unified-gate.ts:153
**Status**: fixed
**Found**: 2026-11-07
**Description**: Checking the entire request URL for the own-profile prefix could let an account-only session reach a protected club handler by putting that prefix in a query. Tenant RLS still denied actual club data.
**Fix**: Match the server's registered route prefix, with a regression requiring a plain 404 for the crafted query.

### [BUG-036] Long club names could push the header outside a laptop viewport — low
**Location**: apps/web/src/client/styles.css:3446
**Status**: fixed
**Found**: 2026-11-07
**Description**: A valid 76-character unbroken club name widened the header beyond a 1000 px window. A browser regression reproduced document overflow before the fix.
**Fix**: Constrain the brand container and ellipsize the club label; preserve the full accessible name/title. Test on laptop and iPhone WebKit.

### [BUG-037] A pending invitation could restore a broader role after admission — high
**Location**: apps/web/src/server/db/migrations/0020_unified_accounts.sql:169
**Status**: fixed
**Found**: 2026-11-07
**Description**: Approving a new member as rower must not retain an older coach grant that provisioning could restore on a later login. Direct admission and subsequent revocation must also keep application state consistent.
**Fix**: Commit matching membership/access roles and application decisions atomically; revocation preserves the account and applies the reapplication cooldown. Integration regressions cover both paths.

### [BUG-035] Native club selectors were undersized on iPhone WebKit — low
**Location**: apps/web/src/client/styles.css:3441
**Status**: fixed
**Found**: 2026-11-07
**Description**: The new club-management selectors could render below the 44 px touch target on WebKit even with min-height. The browser layout check caught it.
**Fix**: Set explicit selector height alongside minimum height and verify on iPhone WebKit and low laptop. Administrator selector also receives an explicit accessible name for stable label-based interaction.

### [BUG-034] Permission migration could broaden old web handlers before their replacement — high
**Location**: apps/web/src/server/db/migrations/0019_club_training_permissions.sql, apps/web/src/server/db/tenant.ts
**Status**: fixed in [#155](https://github.com/ewoutbarendregt/rowlens/pull/155) (not merged/deployed)
**Found**: 2026-11-06, final release-order review before any production action
**Description**: Deployment migrates before replacing the web container; the prior image's media handlers assume visible trainings are writable. Broad new reads plus strict new writes could let those old handlers touch files after a zero-row deletion. Rolling back to the old image would recreate that mismatch.
**Fix**: The new server sets a fixed per-transaction permission capability, never from request input. Migration 0019 uses the new read/write split only for that capability; missing context keeps the old image's existing visibility/write scope aligned. Unknown capabilities deny training access. A regression first exposed an extra legacy-visible ownerless training, then verifies old and new role semantics together; no extra migration/table/dependency or server reconfiguration.

### [BUG-033] Slow upload chunks could exceed the parent-lock transaction timeout — high
**Location**: apps/web/src/server/api/uploads.ts (`appendChunk`)
**Status**: fixed in [#155](https://github.com/ewoutbarendregt/rowlens/pull/155) (not merged/deployed)
**Found**: 2026-11-06, slow-stream regression during #154 implementation
**Description**: Holding a parent lock during streaming exposed the connection's normal 15-second idle-transaction timeout. A slow phone upload could lose its authorization lock and fail when saving progress.
**Fix**: Disable that idle limit only within the authorized upload transaction; bound each chunk stream to five minutes, destroying a stalled source and releasing its lock. A 16-second stream regression first reproduced the disconnected transaction, then requires successful upload and persisted progress.

### [BUG-032] Upload could retain stale ownership after a concurrent creator transfer — high
**Location**: apps/web/src/server/repositories/training-access.ts (`lockEditableSession`)
**Status**: fixed in [#155](https://github.com/ewoutbarendregt/rowlens/pull/155) (not merged/deployed)
**Found**: 2026-11-06, concurrency regression during #154 implementation
**Description**: An upload waiting on a locked session used a pre-transfer authorization snapshot. After an admin transferred the creator, the old owner could still append bytes and receive 204.
**Fix**: Hold the parent row lock and recheck edit permission in a fresh SQL statement before any media effect. Integration test waits for an actual database lock, commits the transfer and requires refusal with the original bytes intact; it failed with 204 before the fix and passes afterward.

### [BUG-031] Saving a profile could discard unsaved role choices — medium
**Location**: apps/web/src/client/admin/AccessPage.tsx (`AccessRow`)
**Status**: fixed locally (codex/feat/151-admin-user-settings)
**Found**: 2026-11-06, combined role/profile form verification
**Description**: A users-list refresh replaced role-array references and reset pending role checkboxes, including after saving that same person's profile.
**Fix**: Keep an explicit role draft and its original expected-role snapshot until save/cancel/reload; list refreshes do not erase it. Browser test first failed on the unchecked Coach box, then passed after the fix; concurrent role changes return 409 while preserving the draft until an explicit reload.

### [BUG-030] A transient focus-refresh failure could discard an open edit — medium
**Location**: apps/web/src/client/auth/useAuth.ts (`refreshAuth`, `loadState`)
**Status**: fixed locally (codex/feat/151-admin-user-settings)
**Found**: 2026-11-06, final review of focus synchronization
**Description**: A failed/503 authentication refresh on window focus was treated as a closed login gate, unmounting an authenticated page and its draft even when the server had not rejected the session.
**Fix**: Preserve the last confirmed authentication state on transport/server failures; explicit disabled/access-denied responses still clear access. Browser coverage simulates a 503 during an open profile draft and checks that an explicit session rejection still closes it.

### [BUG-029] Expanded user settings overlapped Save on phones — medium
**Location**: apps/web/src/client/styles.css (`.list__item.access > .access__settings`)
**Status**: fixed locally (codex/feat/151-admin-user-settings)
**Found**: 2026-11-06, mobile browser verification of the new admin editor
**Description**: Generic list-child flex/grid rules overrode the expanded editor's intended full width, allowing long controls to overlap its Save action.
**Fix**: Give the expanded editor an explicit full-width flex row, single-column fields and constrained selects; keep row actions in a separate flex group. Verify real taps and document overflow on phone and low laptop windows.

### [BUG-028] An open own-profile form could overwrite a newer admin edit — medium
**Location**: apps/web/src/client/ui/ProfileForm.tsx, apps/web/src/server/api/profile.ts
**Status**: fixed locally (codex/feat/151-admin-user-settings)
**Found**: 2026-11-06, inspection while implementing centralized admin settings
**Description**: Local component state retained the old name/boat after a remote account update; saving the entire old form without a revision could replace the newer profile.
**Fix**: Untouched forms use refreshed account values; a draft captures its revision and preserves edits across refreshes. Stale saves return 409 and require an inline reload. Preference writes are partial, revision checked and serialized separately; legacy own-profile requests remain compatible.

### [BUG-027] Expanded inline stroke editor could widen the phone table — low
**Location**: apps/web/src/client/styles.css (`.strokes__table`)
**Status**: fixed locally (codex/feat/85-inline-stroke-tools)
**Found**: 2026-11-06, screenshot review during the inline moment controls change
**Description**: The first implementation let expanded confirmation content size the table, producing internal horizontal scrolling and clipped text even though the page itself did not overflow.
**Fix**: Constrain table layout and action-column widths; override numeric header nowrap so headings cannot overlap. E2E checks both table scroll width/offset and document overflow, including expanded confirmation on laptop, 1000×540 and iPhone WebKit.

### [BUG-024] Point placement showed an unwanted progress menu — low
**Location**: apps/web/src/client/drawing/DrawingLayer.tsx (`.drawing-confirm`)
**Status**: fixed locally (codex/fix/141-direct-drawing-points; pending review)
**Found**: 2026-11-05, Ewout: wants the first dot directly, then the second, without a "Point 1 of 2" menu
**Description**: After the first point, the drawing controls appeared with a point counter; measurement attributes could show the strip before any point. This interrupted the requested direct point-placement flow.
**Fix**: Render drawing/measurement controls only after all two or three points are placed. The first tap still shows its visible point/ring immediately; partial angles keep their points without a menu. Adjustment, Save/Redo/Cancel and rower/joint choices remain available after completion, including fullscreen. Removed the unused NL/EN point-counter copy; no geometry or save changes.

### [BUG-023] Catch and finish removal was hidden behind toggling the exact frame — medium
**Location**: apps/web/src/client/strokes/StrokesPanel.tsx, apps/web/src/client/sessions/VideoPage.tsx
**Status**: fixed locally (codex/feat/85-remove-stroke-marks; pending review)
**Found**: 2026-11-05, Ewout: catch and finish marks could not be removed through an obvious action
**Description**: The API already deletes stroke marks, but the UI only exposed deletion by pressing the same kind again on its exact frame. There was no explicit removal action for a listed catch, finish or half-slide mark.
**Fix**: A coach/admin can expand "Edit or delete marks" in Strokes and delete any stored mark with an inline confirmation. The request targets the chosen mark's frame independently of the current playback frame; errors retain the mark, and reloaded data updates timeline/timings. Keyboard/current-frame toggling remains supported. No database or permission changes.

### [BUG-022] Slow playback and pause fail intermittently on a physical iPhone after drawing — high
**Location**: apps/web/src/client/player/Player.tsx, apps/web/src/client/ui/PressButton.tsx, apps/web/src/client/drawing/DrawingLayer.tsx
**Status**: in-progress (candidate fix on codex/fix/bug-022-playback-controls; physical iPhone confirmation pending)
**Found**: 2026-11-05, Ewout on production `sha-5ef325b`, usually after a line or angle
**Description**: On the physical iPhone, tapping 0.25×/0.5× leaves 1× selected and playback at normal speed; pause sometimes also ignores the tap. Exact production source built locally passes normal pointer/click tests (9/9), so the original physical gesture is not fully reproduced. Suppressing the compatibility mouse click in a focused WebKit test reproduces the ignored speed button (expected selected=true, got false), which identifies a matching activation failure mode rather than a media-rate calculation error.
**Fix**: Speed and play/pause buttons now activate once on a valid primary-pointer release inside the button; they keep keyboard/assistive click activation, cancel on pointer cancellation/leave, and ignore the later compatibility click to avoid toggling twice. Drawing drags explicitly release pointer capture on up/cancel and clear abandoned drags on lost capture. The missing-click regression goes from failing to passing, with actual media-clock progression and pause checks. The original physical iPhone sequence still needs confirmation; do not treat this as proof of the underlying Safari cause.

### [BUG-021] The measurement bar covered drawing points on small pictures — medium
**Location**: apps/web/src/client/drawing/DrawingLayer.tsx, apps/web/src/client/styles.css (`.drawing-confirm`)
**Status**: fixed locally (codex/fix/141-unobstructed-editing; pending review)
**Found**: 2026-11-05, editing review at 1000×540; the bar also occupies a large part of an iPhone picture
**Description**: The rower/joint/save overlay intercepts clicks in the lower part of the video. The angle E2E passed on a large desktop but could not place a knee and ankle at y=0.7 on a low laptop window. Native WebKit selects also measured only 20 px tall despite `min-height`, making the choices hard to tap.
**Fix**: Put drawing and measurement controls directly below the picture inside the fullscreen player; keep the full picture available and explicitly size selects/buttons to 44 px. Regression checks cover overlap, touch-target height, persistence after reload and fullscreen on laptop, low laptop and iPhone WebKit. Test setup now scrolls the picture into view before coordinate input; rapid-seek coverage remains in the player suite (BUG-012 is still open).

### [BUG-020] The strokes E2E asserted a catch jump that only held while a removal was in flight — low
**Location**: apps/web/e2e/strokes.spec.ts (the ↑ check after `i`)
**Status**: fixed (opencode/docs/141-deploy)
**Found**: 2026-11-05, the `edge` CI job on the deployment-log PR (#143), twice in a row on a slower runner (27 passed, 1 failed), while it passed locally and on `main`'s merge commit minutes earlier
**Description**: The test pressed `i` (taking the catch at frame 85 off) and then asserted that ↑ lands on 85. `neighbourCatch` jumps to the previous catch *strictly before* the frame, so once the deletion had landed the jump went to 50; the assertion only held while the sidebar still showed the old marks, which is why it passed on a fast machine and failed under load.
**Fix**: Check ↑ (85 → 50) and ↓ (50 → 85) with every mark in place, before taking the catch off.

### [BUG-019] A just-selected drawing was dropped again on WebKit — medium
**Location**: apps/web/src/client/drawing/DrawingLayer.tsx (`.drawing__catcher`)
**Status**: fixed (opencode/feat/141-draggable-drawings)
**Found**: 2026-11-05, iPhone 13 WebKit check on the edge stack (scratch spec, touch)
**Description**: A tap on a saved drawing selected it (rings appeared) and the same tap dropped it: the catcher that carries the presses of a selected drawing is mounted *during* that press, and WebKit sends the click to whatever is under the finger when it lifts — the catcher — so its "tap beside it drops the selection" handler ran on the very tap that selected. Chromium sends the click to the common ancestor of press and release and happened to be fine, so the desktop E2E passed while a real Safari would not.
**Fix**: The catcher drops a selection only when the press started on it (`catcherPress` ref, reset on every press and on a drag).

### [BUG-018] The invisible press area of a point skipped its own centre (Chromium) — medium
**Location**: apps/web/src/client/drawing/DrawingLayer.tsx, apps/web/src/client/styles.css (`.drawing__handle-hit`)
**Status**: fixed (opencode/feat/141-draggable-drawings)
**Found**: 2026-11-05, edge E2E: pressing a ring of a selected boat line hit the catcher instead of the ring, so nothing could be dragged
**Description**: The ring's press area was a transparent `<circle>` with `pointer-events: stroke`, 56 px wide through `vector-effect: non-scaling-stroke`. In Chromium the hit area of that non-scaling stroke does not cover the circle's centre: probing showed the catcher at the centre and at ±12 px, the circle only from ~20 px outwards. The painted strokes (lines, dash patterns) are unaffected, which is why only small circles showed it. Measured with a scratch page (`elementFromPoint` at offsets) before changing anything.
**Fix**: The press is never tested by the DOM: the layer finds the nearest point of the selected drawing in screen pixels (`handleAt`, 28 px reach, the same as while drawing) on a catcher that sits on top of the drawings. The rings are what you see.

### [BUG-017] Boat-line taps in the angles E2E don't register on emulated iPhone WebKit — low
**Location**: apps/web/e2e/angles.spec.ts:61, apps/web/src/client/drawing/DrawingLayer.tsx (suspected)
**Status**: open
**Found**: 2026-11-03, edge E2E on Playwright's iPhone 13 WebKit with touch (scratch config)
**Description**: After "Draw boat line" the two `touchscreen.tap`s place no point, so the test times out with the prompt still open. The same run on `main` fails the same way, so it predates the zoom change; drawing a line with a finger on a zoomed picture in the same setup works. Unknown whether a real iPhone is affected (the coaches drew boat lines on one after #135).
**Fix**: —

### [BUG-016] A rower added in the lineup is sometimes missing after saving — medium
**Location**: apps/web/src/client/lineup/LineupCard.tsx, apps/web/src/client/rowers/RowerPicker.tsx (suspected)
**Status**: open
**Found**: 2026-11-03, local edge E2E while the Mac was under load (load average 6–17)
**Description**: In four edge runs the last rower picked or added inline into a lineup was missing from the saved lineup (lineup.spec: the stroke seat empty after a reload although it showed the name before Save; angles.spec and sessions.spec failing because of the missing rower). Not seen in CI and not tied to the change being tested. Cause not found yet; candidates are the inline add finishing after Save, or a page reload of the session overwriting the seats. Update 2026-11-03: one cause of lineup.spec failures on a local edge database kept between runs: the test searched the picker with `desktopchrom`, which matches every earlier run's Anna, and the picker shows 8 matches, so the new one was missing. The test now searches by its whole tag. The original symptom (a picked rower missing after Save) is not explained by this.
**Fix**: —

### [BUG-015] With classic (always visible) scrollbars the video tools row wraps at 1000 px — low
**Location**: apps/web/src/client/styles.css (`.player__toolbar`)
**Status**: open
**Found**: 2026-11-03, layout check on claude/feat/angle-measures
**Description**: The tools row above the picture needs 621 px. At a 1000 px window with overlay scrollbars (the macOS default) the player column is 628 px wide and it fits; with a 15 px scrollbar it is 613 px, the row wraps and the player column at 1000×540 is 546 px instead of 512, so its bottom row needs a little scroll. The video keeps its size.
**Fix**: —

### [BUG-014] Merging roster entries can fail when one sat in a session the merger can't see — medium
**Location**: apps/web/src/server/api/lineups.ts (`mergeLineupSeats`), apps/web/src/server/api/moments.ts (`mergeMomentRowers`)
**Status**: open
**Found**: 2026-11-03, while adding angle measurements to the merge
**Description**: Since #108 coaches see only their own sessions. A merge runs with the merging member's role policies, so lineup seats or note assignments in sessions they can't see are skipped, and deleting the merged rower then hits the restricting foreign key (an error instead of a merge). Angle measurements avoid this through a definer function limited to the club (ADR-0017).
**Fix**: — (same approach as `rowlens_merge_angle_measures`, or let only the admin merge).

### [BUG-013] Sessions-list E2E hung on the hidden filter toggle — medium
**Location**: apps/web/e2e/sessions.spec.ts:33
**Status**: fixed (claude/fix/sessions-e2e-race)
**Found**: 2026-11-03, local E2E twice, then CI on `main` after #128 (desktop Chromium, retry too); this blocked the images for `sha-2a9dfb8`
**Description**: The test asked right after loading whether the search field was visible and, if not, clicked the "Filters" toggle. On a laptop the filters open just after the first render, and since #123 the toggle is hidden there, so an early check led to a click that waited for a hidden element until the 30 s timeout (the CI trace ends on that click).
**Fix**: Wait for the filter block first, then click the toggle only when it is visible (a phone). The app's behaviour was right; the test raced it.

### [BUG-012] Player "quick presses" E2E flaked once on iPhone WebKit — low
**Location**: apps/web/e2e/player.spec.ts:42
**Status**: open
**Found**: 2026-11-02, local E2E on iPhone 13 WebKit (scratch config; not in CI)
**Description**: The frame counter didn't reach the expected frame after rapid key presses in one of four runs; three reruns passed. Chromium (CI) has never shown it. Likely timing in WebKit's seek events under load. 2026-11-03 (claude/feat/video-page-layout): again once in a full WebKit run; the player spec alone passed 3 × 7. Seen only in full runs, so load after other specs is the likely trigger.
**Fix**: —. Reproduced 2026-11-05 in the strokes WebKit setup (10 quick steps landed on frame 8); that setup now waits for each step so deletion can be tested independently. The dedicated player quick-press regression is unchanged; the app issue remains open.

### [BUG-011] A long word in a session title widened the page on a phone — low
**Location**: apps/web/src/client/styles.css (`.page h1`, `.lineup__boat select`)
**Status**: fixed (#116)
**Found**: 2026-11-02, CI E2E on PR #116 (mobile Chromium)
**Description**: The session heading didn't wrap long words, and the lineup's "copy from an earlier session" select grew to its longest option. With the E2E's long titles a 375 px phone page became 490–526 px wide, so a click on "Upload" landed beside the button and the upload test timed out.
**Fix**: `overflow-wrap: anywhere` on page headings; the lineup selects are capped to their grid track. The lineup E2E now asserts no horizontal overflow on a phone.

### [BUG-010] Login e-mails never left the server: outbound port 465 is blocked — high
**Location**: apps/web/src/server/auth/mail.ts (`smtpDelivery`), `/opt/rowlens/.env` (`SMTP_PORT`)
**Status**: fixed (#114, deployed `sha-6fbd5a6` with `SMTP_PORT=587`; first real login verified 2026-11-02)
**Found**: 2026-11-02, first real login on production after deploying `sha-5ee4d69`
**Description**: The runbook prescribed Resend's port 465, but trustable-prod (Hetzner) blocks outbound 465; 587 is open and is what AudioScribe uses. The code was stored and the request answered 202, but the mail connection hung for nodemailer's default 2-minute timeout, so no mail arrived and the log said nothing for minutes. Plain 587 alone would also have let a stripped STARTTLS send the API key unencrypted.
**Fix**: Port 587 with `requireTLS` (STARTTLS is mandatory on every port except 465), 10 s connection/greeting timeouts so failures show in the log quickly; unit tests for both. Server: `SMTP_PORT=587`.

### [BUG-009] A first deploy could silently skip the migrations — high
**Location**: infra/deploy/rowlens-deploy (`migrate`)
**Status**: fixed (needs the deploy script reinstalled with `install.sh` at the next deploy)
**Found**: 2026-11-01, CI rehearsal on PR #97
**Description**: `migrate` asked `docker compose config` whether a migrate service exists, without ROWLENS_TAG and with errors suppressed. On a first deploy there is no release.env to supply the tag; newer Compose enforces `${ROWLENS_TAG:?}` during `config`, so the check failed, read as "no migrate service", the migrations were skipped and the app couldn't log in to the database. Production (release.env present) was not affected.
**Fix**: pass the tag; a failing `config` stops the deploy (exit 2) before anything restarts. Stub tests: config sees the tag; config failure stops the deploy (both fail on the old script).
### [BUG-007] Phone clip processed at 31.58 fps instead of 30, ~5 % duplicate frames — high
**Location**: worker/src/rowlens_worker/video/probe.py (`_nominal`)
**Status**: fixed (videos processed before stay as they are; re-upload to fix)
**Found**: 2026-11-01, Ewout's screenshot showed "31.58 fps"
**Description**: The clip's frames sit on a 600 Hz timestamp grid, 19 ticks apart with gaps (r_frame_rate 600/19 = 31.58, average 29.99). The worker took r_frame_rate because it was within 20 % of the average, and made a constant 31.58 fps rendition: 2740 frames from 2603, so ~5 % duplicates — misleading when stepping frame by frame.
**Fix**: prefer the average if it is a common rate (within 1 %), then r_frame_rate if common, then the old rule. Test with the clip's real numbers.

### [BUG-008] Portrait video on a laptop: a narrow strip, controls stretched below — medium
**Location**: apps/web/src/client/styles.css (video page layout)
**Status**: fixed
**Found**: 2026-11-01, Ewout's laptop screenshot ("this does not look good on the laptop")
**Description**: The laptop layout put controls under the video, sized for landscape. A portrait video got the height left over (small in a low window) and lots of empty space beside it.
**Fix**: from 1000 px, portrait video stands left at full available height, its controls in a column beside it, notes on the right. Two attempts made the video 0×0 (an auto margin, then a percentage width inside an auto-sized column); both caught by measuring the stage size in the layout script.

### [BUG-005] iPhone shows only the top of a portrait video — high
**Location**: apps/web/src/client/styles.css (`.player__stage`, `.player__video`)
**Status**: fixed (in production until the next deploy)
**Found**: 2026-11-01, by Ewout on his iPhone ("alleen de bovenste helft")
**Description**: The stage was a 16:9 box (aspect-ratio) with the video at `height: 100%`. Safari ignores that percentage inside an aspect-ratio box, so a portrait video (540×960) became 358×636 px inside a 358×201 stage and was cut off. Chrome sized it correctly, so the Chromium tests passed.
**Fix**: video absolutely positioned in the stage; the stage takes the video's own shape (`--aspect`), at most 60 % of the screen height on phones; checked in WebKit at iPhone size (landscape, portrait, full screen).

### [BUG-006] Flaky test: broken upload connection — low
**Location**: apps/web/src/server/media/store.test.ts:32
**Status**: fixed
**Found**: 2026-11-01
**Description**: The test broke the stream after a fixed 20 ms, sometimes before the first chunk reached the disk.
**Fix**: break it once the bytes are on disk; 15/15 passes.

### [BUG-004] Quick frame steps get lost (player) — high
**Location**: apps/web/src/client/player/usePlayer.ts:102
**Status**: fixed (in production until the next deploy)
**Found**: 2026-11-01, by the notes E2E (10 quick `.` presses ended at frame 4, 7 or 9)
**Description**: `onSeeked` cleared the pending step target unconditionally. A `seeked` of a seek that a newer step had already replaced, or a step right after a seek but before requestVideoFrameCallback reported the new frame, made the next step count from an older frame. Every lost step is a wrong frame for a rower or coach pressing or holding the step buttons.
**Fix**: ignore `seeked` while a newer seek is in flight (`video.seeking`); on a finished seek, count on from the seek's target. Regression test: 20 quick presses must land on frame 20 (fails 12/12 with the old code, passes 12/12 now).

### [BUG-003] Renditions 3× larger than low-bitrate phone uploads — medium
**Location**: worker/src/rowlens_worker/video/transcode.py:34
**Status**: fixed
**Found**: 2026-11-01 (first real clip on production)
**Description**: A 576p, 0.76 Mbit/s, 8 MB upload got 27 MB of renditions: play-1080 was produced for any source above 540p (a near-copy at 576p), and CRF had no bitrate ceiling. That eats the 30 GB cap three times faster than needed.
**Fix**: play-1080 only from 720p; capped CRF relative to the source bitrate (PR, see DOCUMENTATION 2026-11-01).

### [BUG-002] Edge E2E upload refused with 507 on CI runners — low
**Location**: infra/compose/docker-compose.edge.yml:34
**Status**: fixed
**Found**: 2026-11-01
**Description**: GitHub runners' disks are above 85 % in use once Docker images and Chrome are installed, so the 85 % disk pause (ADR-0006) refused every test upload (507 `disk_full`). Earlier PRs never ran the upload in the edge job (no test clip there before #90).
**Fix**: test stacks (edge compose, e2e/server.ts) set `DISK_PAUSE_RATIO=0.99`; production keeps 0.85 (PR #90).

### [BUG-001] E2E server fails to start once DATABASE_URL is required in production — medium
**Location**: apps/web/playwright.config.ts:30
**Status**: fixed
**Found**: 2026-11-01
**Description**: #86 made `DATABASE_URL` required with `NODE_ENV=production`; Playwright's web server ran `dist/server/main.js` in production mode without a database, so CI's E2E step couldn't start (local checks had covered the edge stack, not this suite).
**Fix**: `e2e/server.ts` starts a throwaway Postgres via Testcontainers, migrates it, then runs the server (PR #86).
