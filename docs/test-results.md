# Test results

## v0.4.0 published release — 2026-12-04

`0.4.0-unraid.1` is published for AMD64 and ARM64. The same image manifest was promoted to `latest`. The release was approved with the upstream German-language issue described below.

- Packaging source: `b56a8975eb167150714e0a19c231e5a80e50098c`.
- [Container CI](https://github.com/MircoBlitz/gods-eye-view/actions/runs/47317840167) passed, including native AMD64 startup and security checks and builds for both architectures.
- [Candidate publication](https://github.com/MircoBlitz/gods-eye-view/actions/runs/47318477803) and [manifest promotion](https://github.com/MircoBlitz/gods-eye-view/actions/runs/47318958945) passed. Anonymous registry requests resolved `latest`, `0.4.0-unraid.1` and `sha-b56a897` to `sha256:c13a41a11044016e86009313663c9799d35c502df0eac628bdd58fffe0523a1a`.
- An anonymous exact-digest ARM64 pull succeeded. The published image ran as UID 1000 with app version `0.4.0` and passed Docker health, root HTTP and expected keyless provider checks at first start, after restart and after recreation. No paid provider calls or deployment took place. The published artifact was not retested in a browser or run on AMD64.
- The [Community Applications template](https://github.com/MircoBlitz/unraid-community-apps/commit/9b14a263969a48cdf9d8e19ff42941147897fa6e) includes the German-language warning. Public XML and icon bytes matched the local files. The owner's Unraid installation test is still outstanding.

## v0.4.0 local preparation — 2026-12-04

Local source preparation only. No commit, source push, registry write, manifest promotion, Community Applications publication or Unraid deployment was performed. No provider credential or paid call was used. The existing published v0.3.0 release below is not evidence for v0.4.0.

Source: `v0.4.0`, commit `1bfcd6603025ec744aefcaa75e7ef824ea7f084d`, returned directly by GitHub's tag-ref API. Downloaded commit-archive SHA-256: `4da8aa49f2d3ee3dd8e31e6f6dd3e9f86fdcce223b1ac95d28a44259b086c718`; both image builds verified it.

| Check | Actual result |
|---|---|
| XML and workflows | Both XML files and all three workflow YAML files parsed; bridge/non-privileged settings, empty optional keys and absence of gateway trust asserted |
| ARM64 build | Exit 0, native Docker Desktop ARM64; app 0.4.0, Node v24.23.0, UID 1000, only port 4173, unchanged `npm run dev`, HTTP health check |
| AMD64 build | Exit 0 under local emulation; app 0.4.0 and Node v24.23.0 inspected with x64 Node; no AMD64 server/browser runtime test |
| Upstream doctor and module boundaries | Both exit 0 unchanged |
| Unchanged upstream unit suite | Follow-up exit 0 from genuine upstream tag checkout and `origin/main`: 19,276 passed, 0 failed, 16 skipped including serialized allocation probes. Initial archive-only failure retained below |
| Separate serialized allocation probes | Exit 0; 1 focus-allocation test and 14 world-overlay allocation tests passed using the upstream runner's flags |
| Upstream production build | Exit 0; large-chunk warning |
| ARM64 health and lifecycle | Compose native `--wait` reached healthy at initial startup, after restart and after force-recreation; each stage passed the same 74 HTTP checks, exit 0 |
| Provider Settings | Status and key writes refused from outside the container, including spoofed localhost Host/Origin; no gateway trust enabled |
| Provider admission | Google, Mapillary, Gemini token, both typed-chat routes, OpenAQ and News refused tested foreign/opaque Origin, cross-site, forwarding-header and foreign-Host requests |
| Missing-key states | Mapillary unconfigured/tiles 503; Google empty unconfigured results; Gemini token and both chats 503 for admitted requests; chats/token without Origin 403; OpenAQ 428 `no_key`; Local News 503 `no_key` for `worldnewsapi` |
| Static-file boundary | `.env.example` and non-secret sentinel fixtures in `.env.validation-sentinel`, `.gev-cache`, `.gev-logs` and `dist` refused with 403 through normal and `/@fs/app/...` paths; fixtures are test doubles, not provider functionality |
| New CI shell checks | Both newly added/expanded chat and provider-boundary steps executed unchanged inside the ARM64 test container, exit 0; workflow YAML parsing is not a GitHub Actions run |
| Real browser | Follow-up completed all three welcome steps; keyless Esri globe, 6,447 aircraft, 1,308 satellites, 82 earthquakes and 750 radio-directory entries observed. Context and the 96-entry Data Library rendered; OpenAQ showed KEY REQUIRED. German locale loading failed; no console-clean verdict |
| Credential-pattern checks | No matching private-key/GitHub/OpenAI/Google token patterns in 14 packaging/documentation/workflow files or the final 1,160-byte container log; heuristic, not a comprehensive audit |
| Exposure and storage | Test port bound only to `127.0.0.1:44173`; container non-privileged with no mounts. No LAN test exposure or persistent application data |

### Failures and coverage limits

The unit environment added Bash and Git only to a disposable container, then ran as `node` with an empty Git repository for upstream file discovery. `src/render/noCesiumOutsideRender.test.mjs` (allow-list only shrinks) and `src/render/viewerAccess.test.mjs` (record only shrinks) failed at `git merge-base HEAD origin/main` because `HEAD` did not exist. The suite therefore stopped before its serialized allocation phase. Running the two unchanged allocation files separately does not turn the full-suite failure into a pass. During that initial run no history was fetched and no baseline commit was fabricated. A later accidental restart of the already-finished unit container was stopped (exit 137); it supplies no additional test verdict.

The first HTTP harness aborted on a 30-second camera-catalog timeout while checking an extra route. The final harness was narrowed to the documented provider boundaries and passed at all three lifecycle stages; it does not establish camera-catalog availability or playback.

Camofox could not open the local address (500). Headless Helium rendered the welcome/globe, but one uppercase welcome wait and one loading-screen visibility predicate timed out; early panel clicks were covered by the loading screen, and later text-selector clicks did not resolve. Final screenshot and DOM confirm rendering only. No console-clean verdict, completed welcome flow, language change, live flight/satellite/earthquake counts, Rail/Data Library interaction, Stories playback, hardware WebUSB or configured-provider E2E is claimed. Lifecycle checks repeat HTTP behavior, not browser flows.

### Authorized follow-up — 2026-12-04

The two monotonicity tests were inspected before fetching history. Both require the genuine merge base with `origin/main`; only a baseline file's confirmed absence permits an upstream skip. A disposable shallow checkout fetched only the official `v0.4.0` tag and default `main` from `https://github.com/bilawalsidhu/gods-eye-view.git`. Tag/HEAD was `1bfcd6603025ec744aefcaa75e7ef824ea7f084d`; `origin/main` was `f160718889d425112ba25250539384a779de8895`, eight commits ahead according to GitHub's compare API. Deepening main to nine commit levels established the genuine merge base at the tag. No baseline refs/commits were invented and no local packaging history or feature branches were accessed.

The real checkout, including its genuine Git metadata, was copied into a disposable container based on the unchanged packaging image. Bash and Git were added only there; tests ran as `node`, with Node v24.23.0, using `GEV_REQUIRE_ALLOCATION_GATE=1 npm test`. Container exit was 0. Ordinary tests reported 19,261 passed, 0 failed, 16 skipped; the same runner then passed 1 focus-allocation and 14 world-overlay allocation tests. Total passed was 19,276. This successful follow-up resolves the initial archive-environment failures without rewriting their earlier result.

The unchanged package image ran natively on ARM64 with only `127.0.0.1:44173` published. Headless Helium completed the three welcome pages through ENTER KEYHOLE. The live UI and console reported 6,447 aircraft, 1,308 satellites and 82 USGS earthquakes; enabling Radio populated 750 directory entries and Context lists without playing a stream. OpenAQ visibly reported KEY REQUIRED without credentials. Opening Data Library displayed 96 entries with provider/license information; no library dataset was added or fetched as a functional test. A screenshot visually confirmed the globe, map marks, layer controls and Context after reload. These observations are bounded live keyless-path coverage, not an exhaustive provider or new-feature E2E.

The browser's uncaught-error list was empty, but its console logged failed dynamic imports of `/src/i18n/locales/de.json?import` during automatic German selection and an explicit German-picker attempt. The UI stayed English, including after a normal reload. The file existed in the image; both curl and a browser fetch subsequently returned HTTP 200 JavaScript (299,471 characters), and captured module requests also reported 200. That initial observation did not establish the cause. The targeted comparison below subsequently reproduced it in unchanged upstream defaults. German switching failed this browser validation and needs an upstream resolution or explicit acceptance before release. Expected missing-Google-key fallback warnings are separate from that error. Container logs also recorded Taiwan camera download failure with Highway Bureau fallback and an Estonian Tarktee timeout; those are external-source availability observations, not proof of a build regression. Radio directory success does not prove audio playback, and no camera stream was played.

Stories playback, Rail operation, timeline scrubbing, configured providers, other languages and hardware WebUSB remain untested. The historical initial-browser limitations above are superseded only for the specific welcome, keyless-layer, Context and Data Library paths exercised in this follow-up. No publication or deployment evidence follows from these local tests.

### Targeted German-locale comparison — 2026-12-04

Both the unchanged packaging Dockerfile and the official v0.4.0 Dockerfile built successfully on ARM64. The official image retained its pinned Node v24.22.2 Debian base and `node scripts/docker-start.mjs` launcher, including its default gateway trust; the packaging image retained Node v24.23.0 Alpine and `npm run dev`, with no gateway trust. Both were keyless, mount-free test containers, published only on `127.0.0.1:44173` and `127.0.0.1:44174`. No auth policy, dependency versions or source were patched. This compares the official Dockerfile/default launcher, not a local host-native startup or the full source-bind-mounted Compose workflow.

Fresh headless Helium contexts opened `/?lang=de` on each server. On both, the actual app loader `setLocale('de')` rejected with `TypeError: Failed to fetch dynamically imported module`; `<html lang>` remained `en`, and the console logged `[i18n] the page language failed to load`. Fresh documents against the subsequently warm servers reproduced the same rejection on both sides, without source changes or HMR edits. This is not explained by a transient cold optimizer or stale page alone.

The exact module path was `/src/i18n/locales/de.json?import`. Both servers returned HTTP 200, `Content-Type: text/javascript`, and 299,471 JavaScript characters. The served `/src/i18n/index.js` retained `de: () => import("/src/i18n/locales/de.json?import", { with: { type: 'json' } })`. Diagnostic imports of that same URL with the JSON type attribute failed in both browsers; importing it as JavaScript without that attribute succeeded in both, returning 4,453 dictionary entries and `ADD` equal to `HINZUFÜGEN`. These diagnostic controls did not change the app loader or constitute a working UI fix. They isolate the JSON-typed import of Vite's JavaScript response as the failing path in the tested engine; HTTP 200 alone does not establish a usable JSON module.

The German dev-server failure therefore reproduces with genuine upstream v0.4.0 defaults as well as this packaging. It is not introduced solely by the Alpine base, newer Node patch or Unraid launcher choice. Scope remains this headless Helium engine and development-server path: other browsers, other locale catalogs and a browser test of production-built locale chunks were not covered. No broad fix or dependency change was made. Both builds, health readiness and diagnostic browser commands completed successfully; the expected locale-rejection results remain functional failures, not passing locale tests. Test-owned containers, images, source archive/tree and browser captures were removed; all three comparison browser sessions closed successfully.

Release recommendation: the full unit-suite gate and bounded core keyless-browser gap are now cleared. Keep v0.4.0 unpublished until the German-language failure is resolved or explicitly accepted, native AMD64 CI passes, and remaining feature-coverage limits are accepted. Then publish and anonymously verify an immutable candidate, promote that exact digest, publish the matching Community Applications template, and have the owner test the final artifact on Unraid. None of those publication/deployment checks was performed here.

## v0.3.0 published release — 2026-10-28

Release `0.3.0-unraid.1` is published for AMD64/ARM64 and promoted to `latest` without rebuilding. The following evidence supersedes the publication gates from local preparation below. No private or paid provider credential was used, and no Unraid deployment test was performed.

- Packaging source commit: `1902e051d6599165341ed31473939771e995dcb1`.
- [Container CI](https://github.com/MircoBlitz/gods-eye-view/actions/runs/40661083855): success; AMD64/ARM64 builds and native AMD64 startup/security checks.
- [Candidate publication](https://github.com/MircoBlitz/gods-eye-view/actions/runs/40770841667): success; version `0.3.0-unraid.1`.
- [Manifest promotion](https://github.com/MircoBlitz/gods-eye-view/actions/runs/40784821439): success; adds `latest` without rebuilding.
- Anonymous registry verification confirmed that `latest`, `0.3.0-unraid.1`, and `sha-1902e05` all resolve to `sha256:462d9ecf2660e1c7ee9d2b197920667a31a772c32a9337b019a087befce9a2c4`.

### Published artifact verification

An anonymous pull using an empty Docker configuration succeeded for that exact index digest. The artifact ran natively on ARM64 as UID/GID 1000 (`node`), with package version `0.3.0`, Node `v24.22.1`, only port `4173`, and `npm run dev`; no gateway trust or provider credentials were supplied.

Docker health, root/security headers, provider admission and missing-credential behavior passed. Provider Settings refused spoofed local Host/Origin requests. Eight provider routes refused tested foreign/opaque Origin, cross-site, foreign-Host and forwarding-header requests. Restart and recreation from the same immutable digest each reached healthy and passed 12 representative root/security/provider checks (24 total), without persistent mounts.

These results do not mean every harness run passed. The initial HTTP harness exited 1 with 89 of 100 assertions passing. Eleven absent-static-path status assumptions failed because those paths returned HTTP 200 HTML, consistent with SPA fallback. File inspection confirmed the targets absent, but response bodies were not inspected. Follow-up checks against the existing `.env.example` and harmless fixtures in actual `/app/dist`, `.gev-cache`, `.gev-logs`, and `.env.candidate-boundary` returned 403 for normal and `/@fs/app/...` URLs (10/10, exit 0). These fixtures were test doubles, not application functionality; no `/rootdist` fixture was used in this published-artifact test.

An initial lifecycle observer accepted an old health event and then failed its immediate state assertion. After inspecting state and event timestamps, the disposable observer was corrected to filter events by action-start time; the subsequent restart/recreation test exited 0. This correction does not turn the earlier failed run into a pass.

The published artifact was runtime-tested only on ARM64. AMD64 manifest/configuration inspection and prior native source CI are not a runtime test of the published AMD64 artifact. No published-artifact browser/WebUI retest, external-feed functional E2E, configured-provider test or Unraid test was performed. The limited final-container log scan found no matching Google/GitHub/OpenAI token patterns in 147 bytes; it was not a comprehensive credential audit. Publication/promotion verification proves image identity, not deployment behavior.

## v0.3.0 local preparation — 2026-10-28

The following results describe local preparation before publication and promotion, not tests of the published artifact. No private or paid provider credential was used, and the running Unraid installation was not changed.

Source: `v0.3.0`, commit `72eb3fdc739991a1286b7f1251de908e9744bb2a`.
Commit archive SHA-256: `64891e03f3469ed5577daa00f982277bd9a07377c9053ae6e85a1f7d1e1ab0c5`.

| Check | Result |
|---|---|
| Source and template checks | Archive hash verified; XML/YAML parsed; both templates have identical configuration fields; new provider credentials optional and empty |
| ARM64 image build | Passed; app 0.3.0, Node v24.22.1, UID 1000, only port 4173, HTTP healthcheck, unchanged `npm run dev` |
| AMD64 image build | Passed; app 0.3.0 and Node v24.22.1 inspected under local emulation |
| Upstream doctor and module boundaries | Passed unchanged |
| Upstream unit suite with allocation gates | 8,808 passed, 2 skipped, 0 failed, including serialized allocation probes |
| Upstream production build | Passed; large-chunk warning only |
| ARM64 keyless startup | Passed through native Compose health readiness |
| Required HTTP checks | 50 passed at each of initial startup, restart, and full recreation |
| Shared Provider Settings | Status and key-write requests refused through the published container port; no automatic gateway trust |
| New provider admission | Google/Mapillary/Gemini refused tested foreign/opaque Origin, cross-site, forwarded, and foreign-Host requests |
| Missing credentials | Mapillary unconfigured; Google empty unconfigured results; admitted Gemini token request HTTP 503 without a key |
| Sensitive-file access | Non-secret sentinel test doubles at `.env`, `pinokio/ENVIRONMENT`, `.gev-cache`, `.gev-logs`, and `dist` were refused with HTTP 403 |
| API error headers | CSP and `X-Content-Type-Options: nosniff` present on tested 403/503 responses; not a full CSP audit |
| Real keyless WebUI | Headless Helium rendered the first-run launcher and Esri globe; 49 earthquakes, 828 satellites, and 6,242 aircraft observed during the test |
| Missing provider UI | Active Fires explicitly unavailable without a FIRMS key |
| Public camera catalog | Initial 30-second timeout; separate later request returned HTTP 200 with 4,000 sources, not proof of individual stream playback |
| AMD64 emulated runtime | Failed with `fatal error: lfstack.push` in esbuild's Go runtime; no native AMD64 verdict follows |
| Credential-pattern check | No obvious private-key/GitHub/OpenAI token patterns in tracked packaging text; heuristic only |
| Targeted security review | No supported defects found in the changed packaging/provider/template/docs/CI path; source-and-evidence review, not a full upstream audit or runtime retest |
| Publication and Unraid update | Not performed during local preparation; subsequent publication/promotion evidence is recorded above |

### Test qualifications

Bash and Git were added only inside a disposable validation container. Its writable layer received an empty Git context so upstream's unchanged file-discovery checks could run; tests ran as `node`. These test-only changes are not present in the shipped Dockerfile.

The HTTP script included an additional invented `/rootdist/validation-sentinel.txt` path. That harmless fixture was served, so each expanded 51-check script exited 1 with 50 required checks passing. This is distinct from the actual root-level `/dist` directory, which was refused. The server is Vite and serves unblocked application assets; these results do not claim arbitrary source-tree paths are private.

The keyless browser check used a separate headless Helium session because remote Camofox could not reach the local loopback port. No Google Chrome download was used. Initial page-error collection was empty, but later console output showed public terrain HTTP 429 throttling and failed terrain tiles. Terrain availability was therefore degraded. Browser interactions were not repeated after recreation; HTTP, health, UID, and startup-process checks were.

All test containers, networks, image tags, sentinel fixtures, and the task-owned browser session were removed. No user container or provider account was modified.

### Remaining verification

The matching [Community Applications template](https://raw.githubusercontent.com/MircoBlitz/unraid-community-apps/main/templates/gods-eye-view.xml) was published at commit `4b335f5e75a3716d37b327d3a0cb97456e602986`. Its 7,919 public bytes matched the tracked file; XML, v0.3.0 metadata, optional new provider fields and Gemini's default of 30 requests/minute were verified.

- Owner's Unraid installation/update through the final published repository, followed by health, WebUI, keyless-layer, restart and recreation checks.
- Billable/optional-provider checks, including Gemini voice and configured Google/Mapillary, remain untested and require separate approved credentials.

## v0.2.1 update — 2026-10-12

Local validation used Docker Desktop on Apple silicon; GitHub CI supplied native AMD64 validation. No private or paid provider credential was configured. Release `0.2.1-unraid.1` is published for AMD64/ARM64 and promoted unchanged to `latest`.

Source: `v0.2.1`, commit `aa16b7c3b0166a89d8c7a6089e0aff53a22faaee`.
Commit archive SHA-256: `a6020d0aa12a952585edee44a4765ab11f511e3f616927645d7ce04ce48487cb`.

| Check | Result |
|---|---|
| ARM64 image build | Passed; non-root `node`, only port 4173, Docker health check |
| AMD64 image build | Passed under local cross-architecture build |
| Upstream unit suite | 5,615 passed, 1 skipped, 0 failed |
| Upstream production build | Passed |
| ARM64 keyless startup | Healthy through native `docker compose up --wait` |
| HTTP boundary | Root and explicit LAN hostname accepted; foreign Host rejected on root and API |
| Response headers | CSP present and `X-Content-Type-Options: nosniff` |
| Shared Provider Settings | `/api/setup/status` refused with HTTP 403 |
| Cost-bearing request origin | Foreign Origin refused with HTTP 403 before provider use |
| Keyless camera catalog | `/api/cctv/sources` returned HTTP 200 |
| Real WebUI | Helium rendered the startup panel and WebGL globe; no uncaught page errors at capture |
| Real keyless data | OpenSky: 12,384 flights, fresh HTTP 200; 828 satellites, nominal/fresh; 52 USGS earthquakes |
| Missing provider | Active Fires honestly reported unavailable without `FIRMS_MAP_KEY` |
| Lifecycle | Restart and full container recreation each became healthy and repeated HTTP/security checks successfully |
| AMD64 emulated runtime | Failed locally: esbuild's Go runtime aborted with `fatal error: lfstack.push`; not treated as a passing runtime test |
| Native AMD64 CI | Passed health, root-page and Host/Origin/shared-settings boundary checks in run `38275797153` |
| Published candidate | Unauthenticated ARM64 pull with an empty Docker configuration succeeded; package version `0.2.1`, UID 1000, healthy, HTTP/security checks passed |
| Promotion | `latest` and `0.2.1-unraid.1` resolve to identical multi-architecture manifest `sha256:3f19aca4cce953379c8b5ac32ab669fa6d01780d9e2b6adb28844ab3f7feddf0` |

### Test environment qualifications

The first unit-suite attempt in the release image found missing Bash and Git-checkout context, which upstream's tests require. A disposable test container installed Bash and Git and initialized the extracted, unchanged source as a Git working tree. The suite then ran as `node`. No production image dependency or upstream test was changed to make those tests pass. An intermediate root-run attempt was refused by Git's ownership check; the successful run used the correct source owner.

The UI test used actual provider responses, not mocked or synthetic feeds. The full Puppeteer tracking-regression harness was not run: its default browser is Google Chrome for Testing, which is prohibited in this environment. The local Helium check is narrower than that harness.

Test containers and their Compose networks were removed. Local images and working evidence remain available for the pending deployment check.

### Published evidence

- Reviewed source commit: `681673b59a2283c807b9ca60bd4aaa7664d24ddb`.
- [Container CI](https://github.com/MircoBlitz/gods-eye-view/actions/runs/38275797153): success; AMD64/ARM64 builds and native AMD64 runtime.
- [Candidate publication](https://github.com/MircoBlitz/gods-eye-view/actions/runs/38276288742): success; version `0.2.1-unraid.1`.
- [Manifest promotion](https://github.com/MircoBlitz/gods-eye-view/actions/runs/38278965377): success; adds `latest` without rebuilding.

The owner explicitly chose to install the final published update on Unraid through the repository and test it there afterward. No private Unraid shell was used for this release preparation.

## Outstanding

- Unraid-specific installation and public-template-path test of this update.
- Billable/optional-provider checks remain untested and require separately approved credentials.

## Previously published release

`0.1.1-unraid.1` was the previous published `latest` image; it is no longer the current release. Its previous recorded multi-architecture manifest is `sha256:ef235a0c94d56569b30bf8b7fe7d7d2a9d8861a1e50b87445b0e98ac9146feec`. The earlier release passed native GitHub CI and keyless Unraid pull/health checks; those results do not validate v0.2.1.
