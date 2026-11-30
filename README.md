# Day 6: Native OWASP Juice Shop Lab Setup (Localhost-Only)

## Environment & Isolation
- **Application**: OWASP Juice Shop `v20.5.0` (prebuilt `node24_win32_x64` release)
- **Runtime**: Native Node.js `v24.19.0` on Windows x64 (no Docker or hardware virtualization)
- **Workspace**: `<WORKSPACE>\day-6`
- **Isolated Lab Directory**: `<LAB_ROOT>\juice-shop_20.5.0` (outside `<USERPROFILE>` sensitive directories)
- **Bind Address**: Strictly `http://127.0.0.1:3000` (loopback only, non-overridable)

---

## Setup & Hardening Summary

1. **Download & Integrity Check**:
   - Downloaded `juice-shop-20.5.0_node24_win32_x64.zip` and its `.md5` file from the official GitHub release into `<LAB_ROOT>`.
   - Verified MD5 checksum: `fe982470f61d50c700177d55228826c0`.
   - Extracted archive into `<LAB_ROOT>\juice-shop_20.5.0`.

2. **Loopback-Only Binding Patch (`build/server.js`)**:
   - **Finding**: By default, `build/server.js` invokes `server.listen(port, ...)`, which binds to all interfaces (`0.0.0.0` / `::`) and exposes the intentionally vulnerable app on the local network.
   - **Fix**: Preserved original `build/server.js.bak` (`SHA-256: C60D8A75C6748C52E51E702D9EEFD4610750D6B6ECEBEE04B6226CDD07F79601`) and patched `build/server.js` (`SHA-256: 46B5C832E740A4B4B9B0902D6009AE163AD491B3196278FE88AC0D872C664235`) to pass `'127.0.0.1'` directly to `server.listen(port, '127.0.0.1', ...)` without any `HOST` override.

3. **Startup & Verification**:
   - Started `build/app.js` in the background, capturing PID `1912` in `<LAB_ROOT>\juice-shop.pid` and redirecting stdout/stderr to `<LAB_ROOT>\juice-shop.stdout.log` and `<LAB_ROOT>\juice-shop.stderr.log`.
   - Verified PID `1912` (`node`, `HasExited: False`).
   - Verified `netstat -ano` shows `TCP 127.0.0.1:3000 0.0.0.0:0 LISTENING 1912` (zero `0.0.0.0` or `::` listeners).
   - Verified `Invoke-WebRequest http://127.0.0.1:3000` returns `HTTP 200` (`OWASP Juice Shop`).

---

## Daily Report

### 1. Done
- Created clean `<WORKSPACE>\day-6\` module with `.gitignore`, `README.md`, and `CONTEXT_LOG.md`.
- Installed and checksum-verified OWASP Juice Shop `v20.5.0` natively in `<LAB_ROOT>\juice-shop_20.5.0`.
- Preserved `build/server.js.bak` and hardened `build/server.js` to enforce strict, non-overridable `127.0.0.1:3000` loopback binding.
- Started the server cleanly in the background (PID `1912`) and confirmed `127.0.0.1:3000` (`LISTENING`) and `HTTP 200` response.

### 2. Learned
- Node's `http.Server.listen(port)` defaults to wildcard binding (`::` / `0.0.0.0`) when no host argument is supplied; intentionally vulnerable lab targets must hardcode `127.0.0.1` to prevent LAN exposure.
- Using official prebuilt Node-version-matched release archives avoids native C++ build-tool compilation issues on Windows.

### 3. Blocked
- **All-interfaces default bind & HOST override**: Resolved by restoring `build/server.js.bak` and patching `build/server.js` with a strict `'127.0.0.1'` argument.
- **Non-fatal startup warnings**: `ALCHEMY_API_KEY` not set (Web3 challenges), `http://localhost:11434/v1` unreachable (Ollama LLM challenges), and `./infrastructure` missing (coding challenges). All core web app challenges remain functional.

### 4. Next Actions
- Begin Day 6 OWASP Juice Shop reconnaissance and HTTP/Burp inspection against `http://127.0.0.1:3000`.
- Record sanitized HTTP evidence and findings in `<WORKSPACE>\day-6\CONTEXT_LOG.md`.

---

*AI Tooling Attribution: Assisted by Antigravity (Gemini 4 Hydrogen).*
