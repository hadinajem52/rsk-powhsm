# rsk-powhsm — Code Recon Report (Security / Trust Boundaries)

This document is a **code-first reconnaissance** of this repository focused on:
- mapping **entry points**, **trust boundaries**, and **data flows**
- identifying **high-impact sinks** (OS / filesystem / network / parsing)
- documenting **deterministic risk patterns** and **hardening actions**

It is written to support defensive review and threat modeling. It intentionally avoids exploit payloads or step-by-step offensive instructions.

---

## 0) Scope & “Front Doors” (Externally Reachable Surfaces)

### A. Python middleware TCP manager (JSON-over-TCP)

Primary remotely reachable surface if bound to a non-loopback interface.

- Server loop and request parsing: `middleware/comm/server.py`
  - Reads **one line** per connection: `rfile.readline().strip()` and `json.loads(data)`
    - See `line = rfile.readline().strip()` in `middleware/comm/server.py:50`
    - Dispatches into protocol handler: `self.protocol.handle_request(request)` in `middleware/comm/server.py:67`
  - Uses `socketserver.TCPServer` (single-threaded) in `middleware/comm/server.py:149`
  - Replies with `json.dumps(...) + "\n"` in `middleware/comm/server.py:84-93`

**Implication:** any untrusted party who can connect to this TCP listener can reach protocol parsing and device command dispatch.

### B. SGX untrusted TCP server (APDU framing)

- TCP server implementation in C: `firmware/src/sgx/src/untrusted/io.c`
  - `start_server()` with `gethostbyname()`, `socket()`, `bind()`, `listen()` at `io.c:54-103`
  - Accept loop: `accept_connection()` at `io.c:105-115`
  - Read framing: 4-byte length then payload inside `io_exchange()` at `io.c:141+`

**Implication:** if this listener is exposed (depends on deployment), it becomes a raw framing surface into APDU processing.

### C. TCPSigner simulator TCP server (APDU framing)

- Simulator TCP server: `firmware/src/tcpsigner/src/hsmsim_io.c`
  - Similar listen/accept pattern: `start_server()` at `hsmsim_io.c:95-144`, accept at `hsmsim_io.c:153-163`
  - Framing: 4-byte length then `read()` at `hsmsim_io.c:240-276`

**Implication:** primarily a test/integration surface, but still important for fuzzing/robustness.

### D. CLI / admin tooling

These aren’t “public network servers”, but they are trust-boundary surfaces (file inputs, outbound requests):
- `middleware/client.py` sends JSON over TCP to the manager
- `middleware/admin/*` performs:
  - outbound HTTPS requests (Intel attestation services, CRLs)
  - JSON-RPC calls to an RSK node endpoint
  - reading/writing authorization and certificate material

---

## 1) Passive Architecture Review (What It Is)

At a high level, the repo implements a “powHSM” style signer with multiple platforms:
- **Ledger** (signer + UI apps) accessed via middleware
- **Intel SGX** (enclave + untrusted host interface) accessed via middleware
- **x86 TCP signer** (simulator)

The Python middleware exposes a TCP manager that accepts **JSON requests** and routes them into platform-specific dongle/APDU operations.

---

## 2) Trust Boundary Map (Where Data Stops Being Doubted)

### Middleware network boundary → protocol boundary

- TCP network input is decoded UTF-8 and parsed as JSON in `middleware/comm/server.py:48-87`.
- After `json.loads`, the request becomes a Python dictionary and is validated by `HSM2Protocol.__internal_handle_request()` in `middleware/comm/protocol.py:106-149`.

Key validation gates:
- Request must be a `dict` and must include `command` and, for most commands, `version` (`protocol.py:106-120`).
- Command must exist in `_known_commands` (`protocol.py:122-126`).
- Command-specific validation is invoked via `_validation_mappings` (`protocol.py:127-130`).

### Key ID parsing trust boundary

- `_validate_key_id()` converts the user-supplied `keyId` string into a structured `BIP32Path` **in-place**:
  - `request["keyId"] = BIP32Path(request["keyId"])` (`middleware/comm/protocol.py:248-266`)

This is good for ensuring downstream code gets a validated object, but it is also a key trust boundary: failures here become protocol-level errors.

### Authorization / attestation trust boundary

At the protocol layer:
- `auth` is optional for `sign` (mandatory=False), but if present must contain:
  - hex `receipt` and a non-empty `receipt_merkle_proof` list of non-empty hex strings (`middleware/comm/protocol.py:268-314`).

The higher-level “authorized signing” decision is implemented deeper in platform-specific logic (Ledger/SGX dongle/protocol code) and in documented protocol flows.

---

## 3) Technology Fingerprint + Sink Inventory

### A. Network sinks

- Python: `socketserver.TCPServer` and `StreamRequestHandler` (`middleware/comm/server.py:23+`)
- C: POSIX sockets (`socket`, `bind`, `listen`, `accept`, `read`, `send`) in:
  - `firmware/src/sgx/src/untrusted/io.c`
  - `firmware/src/tcpsigner/src/hsmsim_io.c`

### B. Filesystem sinks

- Python: many CLI/admin utilities read/write files (keys, authorization files, pubkeys, output signatures)
  - Examples: `middleware/signonetime.py:65,82`; `middleware/admin/signer_authorization.py:35,91`
- C: file I/O in SGX untrusted “keyvalue store”:
  - `fopen()` in `firmware/src/sgx/src/untrusted/keyvalue_store.c:82-171`
- C: generic JSON file read/write utilities:
  - `read_json_file()` and `write_json_file()` in `firmware/src/hal/x86/src/json.c:31-80`

### C. Parsing / serialization sinks

- Python JSON: `json.loads()` from network input (`middleware/comm/server.py:65`)
- Python `ast.literal_eval()`:
  - used in `middleware/lbutils.py:35` to parse `ledgerblue` tool output

### D. Outbound HTTP sinks

- Intel PCS CRL fetching: `requests.get(url)` in `middleware/admin/x509_utils.py:35-49`
- Intel TCB/QE identity fetching: `requests.get(url)` in `middleware/admin/sgx_utils.py:116-180`
- Root of trust fetching: `requests.get(path)` in `middleware/admin/attestation_utils.py:128-144`
- RSK JSON-RPC: `requests.post(self.url, ...)` in `middleware/admin/rsk_client.py:52-77`

---

## 4) Data Flow Traces (Backward Slice Highlights)

### Path 1: TCP JSON request → protocol dispatch

1) Network read and decode
- `middleware/comm/server.py:50-66`

2) JSON parse
- `middleware/comm/server.py:65`

3) Protocol dispatch (version + command validation)
- `middleware/comm/protocol.py:106-149`

4) Command-specific validation
- `_validation_mappings[command](request)` (`middleware/comm/protocol.py:127-130`)

5) Operation dispatch
- `_mappings[command](request)` (`middleware/comm/protocol.py:142-149`)

### Path 2: `sign` request → `keyId` parsing + auth/message validation

- `sign` validation entry: `middleware/comm/protocol.py:389-406`
  - `keyId` parsed into `BIP32Path` (`protocol.py:391-394` → `protocol.py:248-266`)
  - `auth` validated if present (`protocol.py:396-400` → `protocol.py:268-314`)
  - `message` validated with strict shape requirements (`protocol.py:401-405` → `protocol.py:316-372`)

---

## 5) Logic & State Mapping (Adversarial Pass)

### A. Manager binding defaults vs deployment reality

- Defaults are loopback-friendly:
  - default host is `localhost` and default port is `9999` in `middleware/user/options.py:32-67`.

**Risk pattern:** The code allows binding to arbitrary interfaces (`--bind`), and there is no built-in authentication or TLS at the middleware TCP server layer. A misconfiguration that binds to `0.0.0.0` effectively exposes the signing control plane.

### B. Fail-stop behavior → potential remote DoS

- The request handler escalates certain errors into a server shutdown:
  - `RequestHandlerError` triggers `self.shutdown()` (`middleware/comm/server.py:104-111`).

If an unauthenticated remote client can trigger a `RequestHandlerError` or `RequestHandlerShutdown` via crafted requests or protocol edge cases, the result can be a **denial of service**.

### C. Input size / complexity risks

- TCP server reads a whole line via `readline()` with no explicit max length (`middleware/comm/server.py:50`).
- Protocol permits `receipt_merkle_proof` as an unbounded list of hex strings (`middleware/comm/protocol.py:293-312`) with no max element count/size at this layer.

**Risk pattern:** a client can attempt memory/CPU exhaustion by sending very large single-line JSON bodies.

### D. SGX untrusted key-value store semantics

- Files stored as `./kvstore-<sanitized-key>.dat` (`firmware/src/sgx/src/untrusted/keyvalue_store.c:32-80`).
- Key sanitization collapses non-alnum runs to a single `-` (`keyvalue_store.c:42-67`).

**Risk pattern:**
- collision: different keys can map to the same sanitized filename
- host tampering / rollback: as untrusted storage, the host can delete/modify these files unless higher-level integrity protections exist

---

## 6) Prioritized Findings (Impact / Reachability / Confidence)

Scores are “review confidence” based on direct code evidence.

### P1 — Unauthenticated TCP control plane exposure if bound externally

- **What:** `middleware/comm/server.py` implements a raw TCP JSON command interface with no auth/TLS.
- **Where:** parsing + dispatch in `middleware/comm/server.py:48-156` and protocol routing in `middleware/comm/protocol.py:106-149`.
- **Impact:** if exposed beyond localhost, remote clients can invoke protocol commands (including signing flows) subject only to protocol-level checks.
- **Confidence:** High (code-level)

**Mitigations:**
- Keep bind address on loopback by default in deployments; enforce via config management.
- Add an authenticated transport (mutual TLS / local UNIX socket / OS firewall rules) and/or an application-layer authentication step.

### P1 — Remote DoS via oversized JSON line / server single-threading

- **What:** `readline()` without explicit maximum length + single-threaded `socketserver.TCPServer`.
- **Where:** `middleware/comm/server.py:50` and `middleware/comm/server.py:149-155`.
- **Impact:** attacker can attempt memory pressure or hold the single server thread.
- **Confidence:** High

**Mitigations:**
- Enforce maximum request size (e.g., bounded read) and timeouts.
- Consider `ThreadingTCPServer` or explicit concurrency control.

### P2 — SGX untrusted IO oversized-payload handling is heavy and potentially fragile

- **What:** On oversized length, the code reads/skips payload using a 1 MiB stack buffer (`discard_buffer`) and tracks `offset` until `offset == rx`.
- **Where:** `firmware/src/sgx/src/untrusted/io.c:178-235`.
- **Impact:** a malicious client can force high bandwidth / CPU consumption; edge-case length handling can become tricky.
- **Confidence:** Medium (requires runtime behavior validation)

**Mitigations:**
- Skip using a small fixed buffer and clamp reads to remaining bytes.
- Add connection-level timeouts and rate limiting.

### P3 — `ast.literal_eval()` on tool output (local) can be abused for resource usage

- **What:** Parses ledgerblue output with `ast.literal_eval(line)`.
- **Where:** `middleware/lbutils.py:29-43`.
- **Impact:** if an attacker can influence `raw_output`, could cause resource exhaustion; not a direct remote vector by itself.
- **Confidence:** Medium

**Mitigations:**
- Prefer `json.loads()` if the expected payload is JSON; or add caps/guards.

### P3 — `read_json_file()` does not verify `fread()` length

- **What:** allocates buffer for file_size but doesn’t check full read; passes buffer to `cJSON_ParseWithLength`.
- **Where:** `firmware/src/hal/x86/src/json.c:31-63`.
- **Impact:** potential parsing of partial/uninitialized data on I/O error; likely low reachability.
- **Confidence:** Medium

**Mitigations:**
- Check return value of `fread()` equals `file_size`.

### P3 — Outbound HTTP calls have no explicit timeouts

- **What:** several `requests.get()` / `requests.post()` calls use default timeout behavior.
- **Where:** `middleware/admin/x509_utils.py:35-49`, `middleware/admin/sgx_utils.py:116-180`, `middleware/admin/attestation_utils.py:136-144`, `middleware/admin/rsk_client.py:55-64`.
- **Impact:** hangs in automation; operational DoS rather than security bypass.
- **Confidence:** High

**Mitigations:**
- Add conservative timeouts + retries with backoff.

---

## 7) Hardening Checklist (Actionable)

### Middleware TCP server
- Add a max request size and per-connection read timeout.
- Add authentication and/or restrict bind addresses by policy.
- Consider concurrency (`ThreadingTCPServer`) and request accounting.
- Ensure malformed inputs cannot cause global shutdown.

### SGX / TCPSigner framing
- Clamp read sizes to remaining expected bytes (avoid over-reading).
- Add timeouts and connection lifecycle controls.
- Add fuzz regression tests around framing edge cases.

### Admin utilities
- Add timeouts on outbound requests.
- Validate file paths and inputs strictly for CLI tools that write sensitive output.

---

## Appendix A — Referenced Code Locations

- TCP server request parsing and dispatch: `middleware/comm/server.py:48-156`
- Protocol request gate / version / command validation: `middleware/comm/protocol.py:106-149`
- `keyId` validation into `BIP32Path`: `middleware/comm/protocol.py:248-266`
- `sign` validation: `middleware/comm/protocol.py:389-406`
- Default bind host/port: `middleware/user/options.py:26-67`
- SGX untrusted TCP framing: `firmware/src/sgx/src/untrusted/io.c:54-241`
- TCPSigner framing: `firmware/src/tcpsigner/src/hsmsim_io.c:201-292`
- SGX untrusted KV store file naming/sanitization: `firmware/src/sgx/src/untrusted/keyvalue_store.c:32-171`
- JSON file read/write helper: `firmware/src/hal/x86/src/json.c:31-80`
- ledgerblue output parsing: `middleware/lbutils.py:29-43`
