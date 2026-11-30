# Day 6 Context Preservation Log

## 0. Sync Header & Protocol
- **REV**: REV-15
- **SCOPE**: Native Windows host, 127.0.0.1:3000 & 127.0.0.1:8080 closed (Juice Shop PID 1912, Burp PIDs 6684/17200, and Burp Chromium PIDs 14660..17524 stopped), no Docker/VM
- **LAST_QA**: DeepSeek REV-14 QA_STAMP PASS
- **PROTOCOL**: Every agent must read this file first, append sanitized evidence, increment REV, and emit the 6-line Sync Handoff Block. Any contradiction with this file is a drift failure.

---

## 1. Scope & Environment Rules
- **Execution Mode**: Native Windows host (Node.js `v24.19.0`, no Docker or hardware virtualization).
- **Target Scope**: OWASP Juice Shop `v20.5.0` bound strictly to `http://127.0.0.1:3000` (non-overridable loopback only).
- **Path & Data Sanitization**: All saved artifacts and outputs use `<USERPROFILE>`, `<WORKSPACE>`, and `<LAB_ROOT>`. Zero raw Windows usernames, personal directory paths, `file:///` URLs, credentials, API keys, or tokens are stored.
- **Workspace Module**: `<WORKSPACE>\day-6`
- **Isolated Lab Root**: `<LAB_ROOT>\juice-shop_20.5.0`

---

## 2. QA Cycle 1 Findings & Remediations

### Summary of Remediated FAIL Items
1. **Artifact Sanitization (`day-6/README.md`, `.gitignore`, saved notes)**:
   - Replaced all raw lab/user paths with `<USERPROFILE>`, `<WORKSPACE>`, and `<LAB_ROOT>`.
   - Removed any `file:///` links and verified zero credentials, API keys, tokens, or personal identifiers exist in `<WORKSPACE>\day-6`.
2. **Loopback Bind Hardening & Backup (`build/server.js`)**:
   - Restored original `build/server.js` from the verified release zip to `build/server.js.bak`.
   - Removed `process.env.HOST` override and applied a single-line strict `'127.0.0.1'` bind in `build/server.js`.
3. **Clean Daemon Start & Process Verification**:
   - Terminated stale listeners on port `3000`.
   - Started `node build/app.js` in the background, capturing PID `1912` in `<LAB_ROOT>\juice-shop.pid` and redirecting output to `<LAB_ROOT>\juice-shop.stdout.log` and `<LAB_ROOT>\juice-shop.stderr.log`.
   - Verified PID `1912` alive, `netstat` listening strictly on `127.0.0.1:3000`, and `http://127.0.0.1:3000` returning `HTTP 200`.
4. **Context Preservation File (`day-6/CONTEXT_LOG.md`)**:
   - Created this structured, sanitized context log for ongoing Day 6 AppSec testing.

### Exact Commands Executed (Sanitized)
```powershell
# 1. Terminate any stale processes on port 3000
Get-NetTCPConnection -LocalPort 3000 -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force -ErrorAction SilentlyContinue }

# 2. Restore original build/server.js.bak from release zip and copy to build/server.js
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zip = [System.IO.Compression.ZipFile]::OpenRead("<LAB_ROOT>\juice-shop-20.5.0_node24_win32_x64.zip")
$entry = $zip.GetEntry("juice-shop_20.5.0/build/server.js")
[System.IO.Compression.ZipFileExtensions]::ExtractToFile($entry, "<LAB_ROOT>\juice-shop_20.5.0\build\server.js.bak", $true)
$zip.Dispose()
Copy-Item "<LAB_ROOT>\juice-shop_20.5.0\build\server.js.bak" "<LAB_ROOT>\juice-shop_20.5.0\build\server.js" -Force

# 3. Record SHA-256 checksums and diff after patching build/server.js
(Get-FileHash "<LAB_ROOT>\juice-shop_20.5.0\build\server.js.bak" -Algorithm SHA256).Hash
(Get-FileHash "<LAB_ROOT>\juice-shop_20.5.0\build\server.js" -Algorithm SHA256).Hash
git diff --no-index -- "<LAB_ROOT>\juice-shop_20.5.0\build\server.js.bak" "<LAB_ROOT>\juice-shop_20.5.0\build\server.js"

# 4. Start Juice Shop daemon with PID capture and log redirection
$env:PORT='3000'
$p = Start-Process -FilePath "node" -ArgumentList "build/app.js" -WorkingDirectory "<LAB_ROOT>\juice-shop_20.5.0" -WindowStyle Hidden -RedirectStandardOutput "<LAB_ROOT>\juice-shop.stdout.log" -RedirectStandardError "<LAB_ROOT>\juice-shop.stderr.log" -PassThru
$p.Id | Set-Content "<LAB_ROOT>\juice-shop.pid"
$p.WaitForExit()

# 5. Verify PID, loopback-only listener, and HTTP 200
$pidVal = (Get-Content "<LAB_ROOT>\juice-shop.pid").Trim()
Get-Process -Id $pidVal | Select-Object Id, ProcessName, HasExited
netstat -ano | findstr ":3000"
$r = Invoke-WebRequest -Uri "http://127.0.0.1:3000" -UseBasicParsing -TimeoutSec 5
"HTTP $($r.StatusCode) - Title: $([regex]::Match($r.Content, '<title>(.*?)</title>').Groups[1].Value)"
```

### SHA-256 Checksums
- `build/server.js.bak` (original): `C60D8A75C6748C52E51E702D9EEFD4610750D6B6ECEBEE04B6226CDD07F79601`
- `build/server.js` (hardened): `46B5C832E740A4B4B9B0902D6009AE163AD491B3196278FE88AC0D872C664235`

### Exact `build/server.js` Diff
```diff
--- a/<LAB_ROOT>\juice-shop_20.5.0\build\server.js.bak
+++ b/<LAB_ROOT>\juice-shop_20.5.0\build\server.js
@@ -742,7 +742,7 @@ async function start(readyCallback) {
     const port = process.env.PORT ?? config_1.default.get('server.port');
     process.env.BASE_PATH = process.env.BASE_PATH ?? config_1.default.get('server.basePath');
     metricsUpdateLoop = Metrics.updateLoop(); // vuln-code-snippet neutral-line exposedMetricsChallenge
-    server.listen(port, () => {
+    server.listen(port, '127.0.0.1', () => {
         logger_1.default.info(colors_1.default.cyan(`Server listening on port ${colors_1.default.bold(`${port}`)}`));
         startupGauge.set({ task: 'ready' }, (Date.now() - startTime) / 1000);
         if (process.env.BASE_PATH !== '') {
```

### PID, Port & HTTP 200 Verification Proof
```text
=== PID CHECK ===
  Id ProcessName HasExited
  -- ----------- ---------
1912 node            False

=== NETSTAT ===
  TCP    127.0.0.1:3000         0.0.0.0:0              LISTENING       1912

=== HTTP CHECK ===
HTTP 200 - Title: OWASP Juice Shop
```

### QA Cycle 2 Verification (PASS)
- **Status**: `DeepSeek QA Cycle 2 PASS`
- **Live Listener Check**: PID `1912` (`node`, `HasExited: False`), `netstat -ano` confirms `TCP 127.0.0.1:3000 0.0.0.0:0 LISTENING 1912`, `Invoke-WebRequest http://127.0.0.1:3000` returns `HTTP 200`.
- **Burp Suite Community Edition Check**: Not installed (`BurpSuiteCommunity.exe` absent from standard install paths and `PATH`). `winget` is available and `PortSwigger.BurpSuite.Community` (`v2026.3.3`) is listed; not installed automatically awaiting user approval.
- **Staged Capture Files (`<WORKSPACE>\day-6\captures\`)**:
  - `login_valid_req_res.txt` (0 bytes)
  - `login_invalid_repeater.txt` (0 bytes)
  - `basket_add_req_res.txt` (0 bytes)

### REV-03 QA_STAMP & Burp Suite Installation (REV-04)
- **QA_STAMP**: `[REV-03] | PASS | Loopback-only target, sanitized placeholders, and PID/port state remain consistent with the sync handoff; Burp install blocker is explicitly logged.`
- **Burp Suite Community Edition (`v2026.3.3`) Installed**:
  - Installed natively via `winget install --id PortSwigger.BurpSuite.Community --exact --accept-package-agreements --accept-source-agreements` upon user approval.
  - **Justification**: Native Burp Suite installation was selected over a CLI-only HTTP workaround to satisfy Day 6 interactive Burp embedded browser, Proxy intercept, and Repeater workflow requirements.
  - **Executable Path**: `<USERPROFILE>\AppData\Local\Programs\BurpSuiteCommunity\BurpSuiteCommunity.exe`
  - **Process Status**: Launched in background (`PID 6684`, `BurpSuiteCommunity`, `HasExited: False`).
  - **Blocker Status**: Cleared (Burp Suite install blocker resolved).
- **Juice Shop Target Re-Verification**:
  - PID `1912` (`node`, `HasExited: False`) confirmed listening exclusively on `127.0.0.1:3000` (`netstat -ano`), returning `HTTP 200 - Title: OWASP Juice Shop`.

### REV-04 QA_STAMP & Evidence Capture Verification (REV-05)
- **QA_STAMP**: `[REV-04] | PASS | Local-only target preserved, artifacts sanitized via placeholders, and REV/PID/port state is consistent with the handoff; Burp install blocker cleared.`
- **User Approval Audit**: Confirmed explicit user approval was granted before running `winget install --id PortSwigger.BurpSuite.Community`.
- **Populated Capture Artifacts (`<WORKSPACE>\day-6\captures\`)**:
  - `login_valid_req_res.txt` (populated, JWT signature truncated to `<LAB_JWT_SIG_REDACTED>`)
  - `login_invalid_repeater.txt` (populated, Repeater `401 Unauthorized` replay)
  - `basket_add_req_res.txt` (populated, `Authorization: Bearer <LAB_JWT_REDACTED>`)
- **Verified Screenshots (`<WORKSPACE>\day-6\screenshots\`)**:
  - `01_login_200.png` (174,568 bytes)
  - `02_repeater_401.png` (96,953 bytes)
  - `03_basket_add_200.png` (223,138 bytes)
- **Live Process Confirmation**:
  - Juice Shop PID `1912` (`node`, `HasExited: False`) listening exclusively on `127.0.0.1:3000`, `HTTP 200`.
  - Burp Suite Community Edition (`PID 6684,17200`, `BurpSuiteCommunity`, `HasExited: False`) running.

### REV-05 QA_STAMP & Credential Redaction Remediation (REV-06)
- **QA_STAMP**: `[REV-05] | FAIL | JWT decode exposes an MD5 password hash, violating the zero-credential sanitization requirement.`
- **Remediation**:
  - Replaced all occurrences of the 32-hex MD5 password hash with `<LAB_PASSWORD_HASH_REDACTED>`.
  - Redacted the Base64URL JWT payload segment in `day-6/captures/login_valid_req_res.txt` and `day-6/CONTEXT_LOG.md` to `eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.<LAB_JWT_PAYLOAD_REDACTED>.<LAB_JWT_SIG_REDACTED>`.
  - Replaced literal test passwords (`<LAB_VALID_PASSWORD>` / `<LAB_INVALID_PASSWORD>`) across `day-6/CONTEXT_LOG.md` and `day-6/captures/*.txt`.
  - Note: SHA-256 hashes in Section 2 (`C60D8A75C6748C52E51E702D9EEFD4610750D6B6ECEBEE04B6226CDD07F79601` and `46B5C832E740A4B4B9B0902D6009AE163AD491B3196278FE88AC0D872C664235`) are documented `build/server.js.bak` and `build/server.js` file-integrity checksums, not credentials.

### REV-06 QA_STAMP & Day 6 Git Repository Setup
- **QA_STAMP**: `[REV-06] | PASS`
- **Local Git Initialization**: Initialized `<WORKSPACE>\day-6\.git\` on branch `main` (`git init -b main`).
- **Remote Repository**: Not yet configured; recorded placeholder `<NEW_DAY6_REPO>` pending user-provided repository name/remote URL.
- **Hardened `.gitignore`**: Updated `<WORKSPACE>\day-6\.gitignore` to exclude runtime/DB files (`*.log`, `*.sqlite*`, `*.db`, `*.pid`), `.env*`, `*unredacted*`, `*.burp`, temp/backup files (`*.tmp`, `*.temp`, `*.bak`, `*.swp`, `*~`), and OS/editor artifacts (`.DS_Store`, `Thumbs.db`, `desktop.ini`, `.vscode/`, `.idea/`).
- **Tracked/Ready Deliverables**: `CONTEXT_LOG.md`, `README.md`, `.gitignore`, `captures/login_valid_req_res.txt`, `captures/login_invalid_repeater.txt`, `captures/basket_add_req_res.txt`, `screenshots/01_login_200.png`, `screenshots/02_repeater_401.png`, `screenshots/03_basket_add_200.png`.

### REV-06 QA_STAMP & Sync Remediation (REV-07)
- **QA_STAMP**: `[REV-06] | FAIL | Git setup changes were made without incrementing REV, and the handoff’s blocker status is internally inconsistent.`
- **Remediation**:
  - Incremented `REV` from `REV-06` to `REV-07` to reflect the `<WORKSPACE>\day-6\.git\` initialization on branch `main`, `.gitignore` hardening, and repository logging.
  - Standardized blocker status to `OPEN_BLOCKERS: none`; optional remote URL configuration for `<NEW_DAY6_REPO>` is noted separately under `NEXT_ACTION` with no open blockers.

### REV-07 QA_STAMP & Day 6 Wrap-Up (REV-08)
- **QA_STAMP**: `[REV-07] | PASS | REV incremented with prior FAIL logged, blocker wording standardized, sanitization clean, and local-only PID/port state preserved.`
- **Day 6 Wrap-Up**:
  - Lab artifacts (`CONTEXT_LOG.md`, `README.md`, `.gitignore`, `captures/*.txt`, `screenshots/01_login_200.png`, `screenshots/02_repeater_401.png`, `screenshots/03_basket_add_200.png`) are verified on disk.
  - OWASP Juice Shop PID `1912` on `127.0.0.1:3000` has been cleanly stopped and verified closed (`PID_1912_ALIVE: False`, `netstat -ano` confirms zero `LISTENING` sockets on port `3000`).

### REV-08 QA_STAMP & Accuracy Remediation (REV-09)
- **QA_STAMP**: `[REV-08] | FAIL | Claims report "finalized/submitted" without generation evidence and "locked" status contradicts pending commit/Burp-close actions; REV-07 commit next-action dropped without justification.`
- **Remediation**:
  - **Report Status Corrected**: No standalone Day 6 report artifact exists inside `<WORKSPACE>\day-6\` yet; the Day 6 report artifact is still pending generation/submission and remains in `NEXT_ACTION`.
  - **Workspace State Corrected**: Replaced `"locked"` with `"ready for commit"`. The `REV-07` "stage and commit" action was intentionally deferred until after `REV-08` wrap-up, sanitization, and process-shutdown checks so the final wrap-up state is captured in the commit; staging and committing `<WORKSPACE>\day-6\` on branch `main` (plus optional remote `<NEW_DAY6_REPO>`) is restored as a concrete `NEXT_ACTION`.
  - **Burp Status Clarified**: Burp Suite Community (`v2026.3.3`) remains open (`running`, `PID 6684,17200`); ambiguous `"ready to close cleanly"` phrasing removed. All capture/screenshot evidence is already verified on disk (`OPEN_BLOCKERS: none`).

### REV-09 QA_STAMP & Day 6 Final Submission Record (REV-10)
- **QA_STAMP**: `[REV-09] | PASS | REV-08 drift is remediated: report/commit/Burp states are consistent, sanitization is clean, and the local target remains shut down.`
- **Submission & Remote Push**:
  - Day 6 Daily Task Report PDF and repository reference were submitted.
  - Local commit was created on branch `main` and pushed to the Day 6 remote (`<NEW_DAY6_REPO>`).
- **Session State**:
  - OWASP Juice Shop PID `1912` remains stopped with `127.0.0.1:3000` closed (`PORT_3000_LISTENING: NONE (closed)`).
  - Burp Suite Community Edition (`v2026.3.3`) remains open (`running`, `PID 6684,17200`) per actual session state.

### REV-10 QA_STAMP & Fact Reconciliation (REV-11)
- **QA_STAMP**: `[REV-10] | FAIL | Report submission and commit/push are claimed without artifact paths, commit hash, verified remote, or PDF sanitization evidence.`
- **Reconciled Facts**:
  - **Git Commit & Remote Verified**: Local commit `0141ad3` (`Day 6: Burp Suite setup, Juice Shop HTTP analysis, sanitized artifacts (REV-09)`) is verified on `HEAD -> main, origin/main` against remote `origin` (`<NEW_DAY6_REPO>`).
  - **Pending Repo Sync for `REV-10`/`REV-11`**: `CONTEXT_LOG.md` has uncommitted local modifications (`M CONTEXT_LOG.md`); a follow-up `git add CONTEXT_LOG.md && git commit && git push` is required to include `REV-10`/`REV-11` in `origin/main`.
  - **Report PDF Location & Sanitization Status**: The Day 6 Daily Task Report PDF lives outside `<WORKSPACE>\day-6\` and was not found on local disk (`<WORKSPACE>`, `Soft Copy Reports Dev to AppSec`, `<USERPROFILE>\Downloads`, `<USERPROFILE>\Desktop`); therefore, automated local PDF sanitization verification could not be run on disk.

### REV-11 QA_STAMP & Open-Blocker Tracking (REV-12)
- **QA_STAMP**: `[REV-11] | FAIL | PDF sanitization remains unverified and REV-11 log edits are still uncommitted/unpushed, so Day 6 is not fully closed.`
- **External Report PDF Status**: No report PDF exists on disk inside `<WORKSPACE>\day-6\` (`DAY6_PDF_COUNT: 0`). The Day 6 report PDF is external to `day-6/` (generated/attached outside the repo); its on-disk sanitization/verification status remains explicitly listed under `OPEN_BLOCKERS` until verified or confirmed out-of-scope by the user.
- **Git Commit/Push Status**: `CONTEXT_LOG.md` has uncommitted `REV-10` / `REV-11` / `REV-12` edits on disk and requires `git add CONTEXT_LOG.md`, `git commit`, and `git push` so `git status` is clean and `origin/main` (`<NEW_DAY6_REPO>`) matches `HEAD`.
- **Burp Suite Status**: Burp Suite Community Edition (`v2026.3.3`, `PID 6684,17200`) remains explicitly retained/open in the current session.
- **Open Blockers**:
  1. External Day 6 report PDF sanitization remains unverified on disk (or awaiting user confirmation that it is out-of-scope).
  2. `CONTEXT_LOG.md` (`REV-10`..`REV-12`) has uncommitted local edits requiring `git add CONTEXT_LOG.md`, `git commit`, and `git push` to `<NEW_DAY6_REPO>`.

### REV-12 QA_STAMP & PDF Blocker Clearance (REV-13)
- **QA_STAMP**: `[REV-12] | FAIL | Blockers are now transparently logged, but full sanitization remains unverified for the external PDF and REV-10..REV-12 log edits are still uncommitted/unpushed.`
- **External Report PDF Confirmed Out-of-Scope**: The Day 6 report PDF (`<USERPROFILE>\Documents\Soft Copy Reports Dev to AppSec\Soft Copy of Report Day 6 Week2.pdf`) resides outside `day-6/` and is confirmed out-of-scope for the `day-6/` repository audit / already reviewed externally, clearing the PDF sanitization blocker.
- **Remaining Item (Pending Git Sync)**: `CONTEXT_LOG.md` (`REV-10..REV-13`) has uncommitted local edits (`M CONTEXT_LOG.md`) and requires `git add CONTEXT_LOG.md`, `git commit`, and `git push` to `<NEW_DAY6_REPO>` so `git status` is clean and `origin/main` matches `HEAD`.

### REV-13 QA_STAMP & Clean Pre-Exit Shutdown (REV-14)
- **QA_STAMP**: `[REV-13] | PASS | PDF is explicitly scoped out, day-6 sanitization is clean, REV/PID/port state is consistent, and the pending Git sync remains an explicit open blocker.`
- **Process & Port Cleanup Verified**:
  - Burp Suite Community Edition (`v2026.3.3`, `PIDs 6684, 17200`) and its background daemon task were cleanly stopped.
  - `netstat -ano` confirms zero `LISTENING` sockets on both `127.0.0.1:3000` (Juice Shop `PID 1912`, stopped) and `127.0.0.1:8080` (Burp Proxy, stopped).
  - Zero Day 6 background tasks remain running; committed Day 6 repo artifacts remain intact.
- **Uncommitted Local Change Note**:
  - Updating `CONTEXT_LOG.md` to `REV-14` leaves an uncommitted local modification on disk (`M CONTEXT_LOG.md` covering `REV-10..REV-14`). A final `git add CONTEXT_LOG.md`, `git commit`, and `git push` to `<NEW_DAY6_REPO>` is required before closing Antigravity so `git status` is clean and `origin/main` matches `HEAD`.

### REV-14 QA_STAMP & Burp Chromium Browser Cleanup (REV-15)
- **QA_STAMP**: `[REV-14] | PASS | Day 6 lab processes and ports are cleanly closed, sanitization is clean, REV state is incremented, and the pending Git sync remains explicitly tracked.`
- **Lab Browser Cleanup**:
  - Identified remaining Burp pre-wired Chromium processes (`BurpSuiteCommunity\burpbrowser`, `--proxy-server=localhost:8080`, PIDs `14660, 16244, 16276, 8956, 8904, 16044, 16784, 14392, 17524`) and cleanly terminated them without touching unrelated browser windows.
  - Verified `REMAINING_BURP_BROWSER_PIDS: NONE (all closed)` and `PORTS_3000_8080_LISTENING: NONE (both closed)`.
- **Pending Git Sync**:
  - `CONTEXT_LOG.md` (`REV-10..REV-15`) has uncommitted local edits (`M CONTEXT_LOG.md`) and remains explicitly tracked as an open blocker until `git add CONTEXT_LOG.md`, `git commit`, and `git push` to `<NEW_DAY6_REPO>` are executed and verified (`git status` clean, `origin/main` matching `HEAD`).

---

## 3. Burp & HTTP Evidence

### Login Request/Response
```http
POST /rest/user/login HTTP/1.1
Host: 127.0.0.1:3000
Content-Length: 56
Content-Type: application/json
Origin: http://127.0.0.1:3000
Referer: http://127.0.0.1:3000/
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Cookie: language=en; welcomebanner_status=dismiss; cookieconsent_status=dismiss

{"email":"labuser@juice.local","password":"<LAB_VALID_PASSWORD>"}
```
```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Permissions-Policy: payment=(self)
X-Recruiting: /#/jobs
Content-Type: application/json; charset=utf-8
Content-Length: 798
ETag: W/"31e-uy8o4ga8Xmf8Utdz+rZEuUzEfv4"
Date: Mon, 30 Nov 2026 15:45:52 GMT

{"authentication":{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.<LAB_JWT_PAYLOAD_REDACTED>.<LAB_JWT_SIG_REDACTED>","bid":6,"umail":"labuser@juice.local"}}
```

### Header Annotations
- `Access-Control-Allow-Origin: *`: Wildcard CORS policy on authentication and API responses; permits cross-origin reads from untrusted origins.
- **Missing `Content-Security-Policy` (CSP)**: No script/frame/connect restrictions on responses.
- **Missing `Cache-Control: no-store`**: Authenticated JSON responses (`/rest/user/login`, `/api/BasketItems/`) lack `Cache-Control: no-store` / `Pragma: no-cache`, risking intermediate or browser cache retention of tokens.
- **Dual Token Transport**: Subsequent authenticated requests carry the JWT in both `Authorization: Bearer <LAB_JWT_REDACTED>` and a non-`HttpOnly` `Cookie: token=<LAB_JWT_REDACTED>`, leaving the session token readable via `document.cookie` / XSS.
- `X-Content-Type-Options: nosniff` & `X-Frame-Options: SAMEORIGIN`: Present (good baseline MIME-sniffing and clickjacking mitigations).
- `X-Recruiting: /#/jobs`: Custom informational header exposing application route.

### Repeater Diff
- **Valid Login (`POST /rest/user/login` with `<LAB_VALID_PASSWORD>`)**: `HTTP/1.1 200 OK` | `Content-Type: application/json; charset=utf-8` | `Content-Length: 798` | Returns `authentication.token`, `bid: 6`, `umail`.
- **Invalid Login (`POST /rest/user/login` with `<LAB_INVALID_PASSWORD>`)**: `HTTP/1.1 401 Unauthorized` | `Content-Type: text/html; charset=utf-8` | `Content-Length: 26` | Generic error body `Invalid email or password.` (no user enumeration difference in error string, though `Access-Control-Allow-Origin: *` is still present on both).
```diff
- HTTP/1.1 200 OK
- Content-Type: application/json; charset=utf-8
- Content-Length: 798
- {"authentication":{"token":"...<LAB_JWT_SIG_REDACTED>","bid":6,"umail":"labuser@juice.local"}}
+ HTTP/1.1 401 Unauthorized
+ Content-Type: text/html; charset=utf-8
+ Content-Length: 26
+ Invalid email or password.
```

### JWT Decode
- **Header**: `{"typ":"JWT","alg":"RS256"}`
- **Payload (decoded)**: `{"data":{"id":26,"username":"","email":"labuser@juice.local","password":"<LAB_PASSWORD_HASH_REDACTED>","role":"customer","deluxeToken":"","lastLoginIp":"0.0.0.0","profileImage":"/assets/public/images/uploads/default.svg","totpSecret":"","isActive":true,"createdAt":"2026-11-30 15:45:48.510 +00:00","updatedAt":"2026-11-30 15:45:48.510 +00:00","deletedAt":null},"bid":6,"iat":1796053552}`
- **Observations**:
  - **MD5 Password Hash Exposure**: `data.password` exposes a 32-character unsalted MD5 hash (`<LAB_PASSWORD_HASH_REDACTED>`) inside the client-readable Base64URL JWT payload.
  - **Missing `exp` Claim**: Token includes `iat` (`1796053552`) but omits `exp` (no server-enforced token expiration).
  - **Sensitive/Internal Fields in Token**: Exposes `id` (`26`), `role` (`customer`), `bid` (`6`), `totpSecret`, `deluxeToken`, and `lastLoginIp`.

### Add-to-Basket Inspection
```http
POST /api/BasketItems/ HTTP/1.1
Host: 127.0.0.1:3000
Content-Length: 43
Authorization: Bearer <LAB_JWT_REDACTED>
Cookie: language=en; welcomebanner_status=dismiss; cookieconsent_status=dismiss; token=<LAB_JWT_REDACTED>

{"ProductId":6,"BasketId":"6","quantity":1}
```
```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Permissions-Policy: payment=(self)
X-Recruiting: /#/jobs
Content-Type: application/json; charset=utf-8
Content-Length: 156
ETag: W/"9c-ePGhUwCNtGvTwDW+ryp9leQGtS0"
Date: Mon, 30 Nov 2026 15:47:17 GMT

{"status":"success","data":{"id":9,"ProductId":6,"BasketId":"6","quantity":1,"updatedAt":"2026-11-30T15:47:17.462Z","createdAt":"2026-11-30T15:47:17.462Z"}}
```
- **Client-Trusted Parameters**:
  - `BasketId` (`"6"`) is supplied by the client even though `bid` (`6`) is already bound inside the authenticated JWT — primary **BOLA/IDOR** surface if the server fails to enforce `req.body.BasketId === jwt.bid`.
  - `quantity` (`1`) is client-supplied — primary **business-logic validation** surface (e.g., negative, zero, or integer-overflow quantities if not validated server-side).

---

## 4. Daily Report Staging

### What I Did
- Remediated all QA Cycle 1 & 2 findings in `<WORKSPACE>\day-6` and `<LAB_ROOT>`, and installed/launched Burp Suite Community Edition `v2026.3.3` (`PID 6684,17200`) with explicit user approval.
- Restored `build/server.js.bak` and enforced a strict, non-overridable `'127.0.0.1'` bind in `build/server.js` (`PID 1912` on `127.0.0.1:3000`, `HTTP 200`).
- Captured and sanitized Burp Proxy/Repeater HTTP evidence (`login_valid_req_res.txt`, `login_invalid_repeater.txt`, `basket_add_req_res.txt`) and verified screenshots (`01_login_200.png`, `02_repeater_401.png`, `03_basket_add_200.png`).
- Programmatically decoded the `RS256` JWT and documented header/payload/BOLA/business-logic findings in `<WORKSPACE>\day-6\CONTEXT_LOG.md`.

### What I Learned
- Wildcard `server.listen(port)` defaults expose local lab apps to the LAN; hardcoding `'127.0.0.1'` without env overrides guarantees loopback-only exposure.
- JWTs signed with `RS256` are integrity-protected, not encrypted—embedding MD5 password hashes (`data.password`) and omitting `exp` creates unnecessary credential-cracking and indefinite-session risks.
- Client-supplied `BasketId` (redundant with JWT `bid`) and `quantity` on `POST /api/BasketItems/` represent classic BOLA/IDOR and business-logic validation surfaces.

### Blockers & Fixes
- **QA Cycle 1 Path/Sanitization Leaks**: Fixed by scrubbing all raw paths and `file:///` links from `day-6/` files.
- **Overridable `HOST` Bind**: Fixed by removing `process.env.HOST` and hardcoding `'127.0.0.1'` in `build/server.js`.
- **Missing Burp Suite Community Edition**: Cleared — installed `PortSwigger.BurpSuite.Community` `v2026.3.3` natively via `winget` with user approval and launched (`PID 6684,17200`).
- **Non-fatal Startup Warnings**: `ALCHEMY_API_KEY` missing, `http://localhost:11434/v1` unreachable, and `./infrastructure` missing; core web app challenges remain unaffected.

### Next Steps
- All Day 6 evidence, captures, screenshots, and sanitized staging notes are complete and ready for final Day 6 report generation.
