
# Advanced Security Analysis Framework — Code-First, PoC-Later

## 1) Philosophy

**Validate the vulnerability through rigorous code analysis first**, then defer proof-of-concept creation to a second phase. An agent should confidently identify exploitable security flaws by tracing data flow, control flow, and trust boundaries in the source code—**not** by immediately requiring two working PoCs. After a high-confidence finding is documented, you can request PoC development separately.

---

## 2) Core Principle: Code Analysis Proves the Bug

A vulnerability is **Issue** when **static + dynamic reasoning on the codebase deterministically shows**:

1. **Attacker-controlled input** reaches a **dangerous sink** without sufficient validation.
2. The vulnerable code path is **reachable in default deployments** by an unprivileged attacker.
3. The impact is **concrete and deterministic** (specific files, commands, data, or services compromised).
4. **No prohibited dependencies** (see Absolute Prohibitions below).

**PoCs are deferred**: once the agent presents a validated finding, a human or secondary tool can generate PoCs.

---

## 3) Absolute Prohibitions (same as before — stricter gatekeeping)

Mark finding **NOT Issue** if exploitation requires **any** of:

* Server logs, crash reports, telemetry, backups, or monitoring systems.
* Pre-existing credentials, API keys, tokens, or filesystem access (unless present in **public defaults** and obtainable without privilege).
* Developer-only or debug builds (`--dev`, `DEBUG=true`, test harnesses, non-prod flags).
* CI/CD artifacts, build servers, private package repositories.
* Physical access or special hardware.
* Out-of-band social engineering.
* Admin-only interfaces not exposed by default.
* Extremely flaky race conditions (< 10% success rate in theory).

If **any** prohibited dependency exists → classify **Hardening / No issue / NA** with clear explanation.

---

## 3.5) Classification Vocabulary (Consistent Terminology)

| Classification | Definition | Primary Use |
| --- | --- | --- |
| **Issue** | All strict gates in §4 satisfied with High confidence and ExploitabilityScore ≥ 3.4. | Report confirmed vulnerability requiring remediation. |
| **Hardening** | Some risk indicators present but one or more strict gates fail (e.g., prohibited dependency, ExploitabilityScore < 3.4). | Document defensive improvements or deferred investigations. |
| **No issue** | Code analysis disproves exploit path or shows adequate controls. | Close out false positives or previously suspected bugs. |
| **NA** | Scope explicitly excluded or component not analyzed. | Track intentional omissions (deprecated components, third-party systems). |

Always use these four labels verbatim when populating JSON outputs or human summaries to avoid downstream parser ambiguity.

---

## 3.6) Core Ineligible Findings (HackerOne Baseline)

Treat the following categories as **Hardening / No issue** by default. Only escalate if the code proves a clear security impact that bypasses these exclusions with deterministic damage.

**HackerOne Core Ineligible Findings**
*When reporting potential vulnerabilities, please consider (1) realistic attack scenarios and (2) the security impact of the behavior. Below, you will find the most common false positives we encounter. The following issues will be closed as invalid except in rare circumstances demonstrating clear security impact.*

* **Theoretical vulnerabilities that require unlikely user interaction or circumstances.**
* Vulnerabilities only affecting users of unsupported or end-of-life browsers or operating systems
* Broken link hijacking
* Tabnabbing
* Content spoofing and text injection issues
* Attacks requiring physical access to a device (unless explicitly in scope)
* Self-exploitation, such as self-XSS or self-DoS (unless it can be used to attack a different account)


* **Theoretical vulnerabilities that do not demonstrate real-world security impact.**
* Clickjacking on pages with no sensitive actions
* Cross-Site Request Forgery (CSRF) on forms with no sensitive actions (e.g., Logout)
* Permissive CORS configurations without demonstrated security impact
* Software version disclosure / Banner identification issues / Descriptive error messages or headers (e.g., stack traces, application or server errors)
* Comma Separated Values (CSV) injection
* Open redirects (unless you can demonstrate additional security impact)


* **Optional security hardening steps / Missing best practices.**
* SSL/TLS Configurations
* Lack of SSL Pinning
* Lack of jailbreak detection in mobile apps
* Cookie handling (e.g., missing HttpOnly/Secure flags)
* Content-Security-Policy configuration opinions
* Optional email security features (e.g., SPF/DKIM/DMARC configurations)
* Most issues related to rate limiting


* **Vulnerabilities that may require hazardous testing.** (This type of testing must never be attempted unless explicitly authorized):
* Issues relating to excessive traffic/requests (e.g., DoS, DDoS)
* Any other issues where testing may affect the availability of systems
* Social engineering attacks (e.g., phishing, opening support requests)
* Attacks that are noisy to users or admins (e.g., spamming notifications or forms)
* Attacks against physical facilities



---

## 4) Strict Issue Gate — **ALL** must be true (code-analysis based)

An agent labels a finding **Issue** when **all** of the following are satisfied through **code examination**:

| Decision Point | Pass Criterion | Fails → Classification |
| --- | --- | --- |
| **Attacker model validated** (§4.1) | Unprivileged actor reaches default interface. | Hardening/No issue depending on evidence weight. |
| **Data flow traced** (§4.2–§4.3) | Source-to-sink chain documented with line numbers. | Hardening (missing trace) or No issue (chain disproven). |
| **Validation gap confirmed** (§4.4) | Demonstrated absence or weakness of controls. | Hardening if controls uncertain; No issue if controls sufficient. |
| **Default reachability** (§4.5) | Default config/doc proves exposure. | Hardening if unclear; No issue if disabled by default. |
| **Deterministic impact** (§4.6–§4.7) | Concrete impact within default privileges. | Hardening if impact speculative; No issue if impact negated. |
| **Quantitative gating** (§4.8–§4.9) | ExploitabilityScore ≥ 3.4 and no prohibitions required. | Hardening if score low; No issue if prohibitions violated. |

Use this table together with the Quick Decision Checklist (§13) to keep narrative sections focused and reduce repeated text across reports.

### 4.1 Attacker Model

* **No prior privileges** required.
* Interaction via **default-exposed interfaces** (network endpoints, public HTTP, standard CLI used by non-admin users).
* Document the exact default configuration/version analyzed.

### 4.2 Attacker-Controlled Input

* Identify **exact source** of untrusted data (HTTP parameter, header, file upload field, environment variable writable by attacker, DNS response, etc.).
* Show the **variable/field name** in code where input enters the system.
* Provide **file path + line number(s)** in the repository.

### 4.3 Data-Flow to Dangerous Sink

* Trace input through the call graph to a **dangerous operation**:
* Command execution (`exec`, `system`, `eval`, `subprocess`, `os.execute`)
* SQL query construction (string concatenation into SQL)
* File path operations (reading/writing arbitrary paths)
* Deserialization of untrusted data
* Template rendering with user data
* SSRF-prone network calls
* Authentication/authorization bypasses


* Document **each hop** in the data flow: function calls, variable assignments, transformations.
* Show **file paths + line numbers** for key flow steps.

### 4.4 Insufficient Validation/Sanitization

* Demonstrate that **no effective check** exists on the path between input and sink:
* No allowlist, denylists are incomplete, regex is bypassable, or validation is absent.
* Show the **exact validation code** (if any) and explain why it fails to prevent exploitation.
* Provide **line numbers** of (missing or weak) validation.



### 4.5 Default Reachability

* Vulnerable code path is reachable in **default installation/configuration**:
* Endpoint is enabled by default.
* Authentication is optional or bypassable.
* No additional feature flags required.


* Provide **configuration file excerpts** or **documentation references** proving default reachability.

### 4.6 Concrete, Deterministic Impact

* State **exactly** what an attacker achieves:
* Read specific files (name them: `/etc/passwd`, `config.yml`, etc.).
* Execute arbitrary commands as service user.
* Modify database records (which tables/fields).
* Bypass authentication to access admin endpoints (list endpoints).


* Impact must be **deterministic** from code analysis (not theoretical).

### 4.7 Privilege Context

* Identify the **OS user** and **process privileges** the vulnerable service runs as in default deploy (e.g., `www-data`, `nobody`, `root`).
* Impact is assessed **within those privileges** (no assumed escalation unless code shows it).

### 4.8 ExploitabilityScore ≥ 3.4 (calculated from code properties)

* Compute score (see §6) based on reachability, privilege, complexity inferred from code.
* **Confidence = High** required for Issue classification.

### 4.9 No Prohibited Dependencies

* Confirm **none** of the Absolute Prohibitions (§3) apply.
* List checked prohibitions in `disallowed_assumptions_checked` (see JSON schema).

### 4.10 Legal & Ethical

* Analysis uses only **public source code** or codebases the user has authorized access to.
* No interaction with third-party production systems.

**If any gate fails** → classify **Hardening / No issue / NA** with reasoning.

---

## 5) Required Code Evidence (replaces immediate PoC requirement)

Agent **must** provide for **Issue** classification:

### 5.1 Input Source Evidence

* **File path + line number(s)** where attacker-controlled input enters.
* **Code snippet** (≤20 lines) showing the input capture (e.g., `request.GET['param']`).

### 5.2 Data-Flow Trace

* **Step-by-step call chain** from input to sink:
* Each step: `function_name` @ `file:line`.
* Show variable names carrying tainted data.
* Maximum **10 hops**; if longer, summarize middle hops and show entry + last 3 hops.


* **Code snippets** (≤15 lines each) for critical hops (entry point, sink, and any transform that should sanitize but doesn't).

### 5.3 Dangerous Sink Evidence

* **File path + line number** of dangerous operation.
* **Code snippet** (≤20 lines) showing the vulnerable call (e.g., `exec(user_input)`).
* **Explain** why this operation is dangerous with the attacker-controlled data.

### 5.4 Validation Gap Evidence

* **File path + line numbers** of validation code (if any).
* **Code snippet** (≤15 lines) of the validation.
* **Explanation** of why validation is insufficient (e.g., "Regex `^[a-z]+$` only checks alphabetic, but input is used in `eval()` which can execute code via `__import__`").
* If **no validation exists**, state "No validation found on path between [input:line] and [sink:line]."

### 5.5 Default Configuration Evidence

* **Configuration file(s)** or **documentation excerpts** showing:
* Service is enabled by default.
* Endpoint/route is publicly accessible.
* No authentication required by default, or default credentials are public.


* **File paths + line numbers** or **doc URLs**.

### 5.6 Impact Justification

* **2–4 sentences** explaining deterministic impact derived from code:
* "Because `user_file` is passed unsanitized to `open(user_file, 'r')`, attacker can read any file readable by process (running as `www-data`)."
* "Default config mounts `/etc` read-only, but `/var/app/data` is writable, so attacker can overwrite application secrets in `/var/app/data/config.json`."



### 5.7 Privilege Context

* **Document** which user/group the service runs as in default docker image / systemd unit / installation instructions.
* **File path / command** showing default user (e.g., `Dockerfile: USER nobody`, `systemd: User=www-data`).

---

## 6) Exploitability Scoring (same weights, derived from code)

Compute **ExploitabilityScore** (max 4.0):

| Component | Weight |
| --- | --- |
| **Reachability** | Network = 1.0, LocalService = 0.9, CLI = 0.6, Library = 0.4 |
| **PrivilegeNeeded** | None = 1.0, Low = 0.6, High = 0.0 |
| **Complexity** | Low = 1.0, Medium = 0.6, High = 0.2 |
| **UserInteraction** | None = 1.0, Passive = 0.6, Active = 0.2 |

**ExploitabilityScore = sum of chosen weights.**

* **Threshold for Issue: ≥ 3.4** and **Confidence = High**.
* Agent **must show the arithmetic** (e.g., "Network(1.0) + None(1.0) + Low(1.0) + None(1.0) = 4.0").

---

## 7) Required JSON Schema (extended for code evidence)

Agent outputs the following JSON (exact structure):

```json
{
    "title": "Descriptive title of vulnerability",
    "classification": "Issue | Hardening | No issue | NA",
    "disallowed_assumptions_checked": [
        "server_logs",
        "ci_artifacts",
        "developer_builds",
        "prior_creds",
        "physical_access",
        "out_of_band_se",
        "admin_only_interface",
        "flaky_race"
    ],
    "disallowed_assumptions_required": [],
    "cvss_estimate": {
        "score": 0.0,
        "vector": "CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_",
        "justification": "Brief explanation of each metric"
    },
    "attacker_model": {
        "privileges_required": "None | Low | High",
        "access_vector": "Network | Adjacent | Local | Physical",
        "user_interaction": "None | Passive | Active"
    },
    "input_source": {
        "description": "HTTP param 'file', header 'X-Custom', env var 'USER_INPUT'",
        "file": "src/handlers/upload.py",
        "line_numbers": [45, 46],
        "code_snippet": "user_file = request.args.get('file')"
    },
    "data_flow_trace": [
        {
            "step": 1,
            "function": "handle_upload",
            "file": "src/handlers/upload.py",
            "line": 45,
            "variable": "user_file",
            "code_snippet": "user_file = request.args.get('file')"
        },
        {
            "step": 2,
            "function": "process_file",
            "file": "src/processors/file.py",
            "line": 112,
            "variable": "filename",
            "code_snippet": "filename = sanitize(user_file)"
        },
        {
            "step": 3,
            "function": "read_file",
            "file": "src/utils/io.py",
            "line": 78,
            "variable": "filename",
            "code_snippet": "with open(filename, 'r') as f:"
        }
    ],
    "dangerous_sink": {
        "type": "file_read | command_exec | sql_injection | deserialization | ssrf | auth_bypass | other",
        "description": "Arbitrary file read via open()",
        "file": "src/utils/io.py",
        "line_numbers": [78],
        "code_snippet": "with open(filename, 'r') as f:\n    return f.read()",
        "why_dangerous": "Attacker-controlled filename allows reading any file accessible to process."
    },
    "validation_gap": {
        "exists": false,
        "file": "src/processors/file.py",
        "line_numbers": [112],
        "code_snippet": "def sanitize(f):\n    return f.replace('../', '')",
        "why_insufficient": "Simple string replace bypassable with '....//', '..\\\\', absolute paths, or symlink traversal. Does not use secure path canonicalization."
    },
    "default_reachability": {
        "reachable": true,
        "configuration_evidence": "config/default.yml line 12: 'upload_endpoint: enabled: true, auth_required: false'",
        "documentation_reference": "docs/deployment.md states upload endpoint is public by default."
    },
    "impact": {
        "confidentiality": "High - Read arbitrary files in /var/app, /etc (process runs as root by default)",
        "integrity": "None",
        "availability": "None",
        "execution": "None",
        "concrete_assets_affected": [
            "/etc/passwd",
            "/var/app/secrets.json",
            "database credentials in /etc/db.conf"
        ]
    },
    "privilege_context": {
        "service_user": "root",
        "evidence": "Dockerfile line 34: 'USER root'; systemd unit has no User= directive (defaults to root).",
        "file": "deploy/Dockerfile",
        "line_numbers": [34]
    },
    "exploitability_score": 4.0,
    "exploitability_score_breakdown": {
        "reachability": { "value": "Network", "weight": 1.0 },
        "privilege": { "value": "None", "weight": 1.0 },
        "complexity": { "value": "Low", "weight": 1.0 },
        "user_interaction": { "value": "None", "weight": 1.0 },
        "calculation": "1.0 + 1.0 + 1.0 + 1.0 = 4.0"
    },
    "confidence": "High | Medium | Low",
    "confidence_reasoning": "Complete data-flow trace with code snippets at each hop; default config files confirm public exposure; no ambiguity in dangerous sink.",
    "poc_deferred": true,
    "poc_generation_notes": "To generate PoC: curl 'http://target/upload?file=/etc/passwd' should return contents of /etc/passwd. Second PoC: script using requests library to read /var/app/secrets.json.",
    "references": [
        {
            "type": "CWE",
            "id": "CWE-22",
            "url": "https://cwe.mitre.org/data/definitions/22.html"
        },
        { "type": "OWASP", "name": "Path Traversal" }
    ],
    "suggested_remediation": "Use secure path canonicalization (e.g., os.path.realpath + allowlist); run service as non-root user; enforce authentication on upload endpoint."
}

```

**Key changes**:

* `disallowed_assumptions_checked`: list of all prohibited dependencies verified as **not required**.
* `disallowed_assumptions_required`: if any prohibited dependency **is** required, list it here and classification cannot be `Issue`.
* `data_flow_trace`: array of step objects with file, line, function, variable, snippet.
* `validation_gap`: detailed analysis of validation code (or absence).
* `default_reachability`: configuration + documentation evidence.
* `privilege_context`: which user the service runs as, with evidence.
* `poc_deferred`: `true` (PoCs generated in phase 2).
* `poc_generation_notes`: brief guidance for later PoC creation.
* `confidence_reasoning`: explain why confidence is High/Medium/Low based on completeness of code evidence.

---

## 8) Enhanced Agent Workflow (code-first)

### Phase 1: Automated Code Analysis (Agent)

1. **Static scan** → identify candidate dangerous sinks (exec, open, SQL concat, eval, deserialization, etc.).
2. **Backward slice** from each sink → trace data flow to identify sources (HTTP params, headers, files, env vars).
3. **Filter sources** → keep only attacker-controllable inputs (public endpoints, unauthenticated, writable by unprivileged user).
4. **Analyze validation** → for each source→sink path, locate validation/sanitization code; assess effectiveness.
5. **Check default config** → parse config files, Dockerfiles, systemd units, docs to confirm:
* Endpoint enabled by default.
* No authentication required (or default creds known).
* Service runs as which user.


6. **Compute ExploitabilityScore** from code properties (reachability, privilege, complexity, interaction).
7. **Verify Absolute Prohibitions** → ensure none of the prohibited dependencies (logs, CI, dev flags, prior creds, etc.) are required.
8. **Assess Confidence**:
* **High**: Complete data-flow trace with code snippets; default config confirmed; no ambiguity.
* **Medium**: Some hops inferred (library calls not fully traced); config partially documented.
* **Low**: Theoretical path; missing config evidence; validation code unclear.


9. **Generate JSON** (schema above) with full code evidence and run the Quick Decision Checklist (§13) before labeling the finding.
10. **Variant expansion** → craft alternate encodings, mixed-case payloads, boundary values, and cross-feature interactions suggested by the code to uncover parallel exploit paths without running PoCs.
11. **Pattern correlation** → map observed sinks and sanitizer gaps against a curated vulnerability pattern library (SSRF, prototype pollution, etc.) to spark additional hypotheses when a primary path stalls.
12. **Capture instrumentation** → snapshot taint-state summaries, config parses, and intermediate AST insights so subsequent reasoning steps can reuse evidence without recomputation.
13. **Feedback logging** → store which Strict Issue Gate items failed or passed for each attempt so later runs prioritize untested branches and refine heuristics.

### Automation Metadata Requirements

* Emit structured findings with stable identifiers so downstream tooling can deduplicate runs (`finding_id`, `commit`, `component`).
* Capture precise code locations for each hop (`file`, `line`, `function`) and attach ≤15-line snippets to stay within §5 evidence guidance.
* Record validation artifacts alongside the path analysis (e.g., regex text, allowlist contents) to support automated reasoning about bypassability.
* Store configuration proof points as machine-readable references (path + key/value) so default reachability checks can be replayed.
* Surface gating status for every decision point in §4 as explicit booleans to make the Quick Decision Checklist (§13) mechanically verifiable.
* Persist variant-expansion attempts and pattern-library matches with lightweight tags so creative branches become searchable and reproducible.
* Log per-gate failure reasons (e.g., “Default reachability unproven—missing config evidence”) to feed the feedback loop in step 13.

**Outcome**: Agent produces a detailed JSON report proving the vulnerability exists in code. No PoC yet executed.

---

### Phase 2: PoC Generation (Human or Secondary Tool)

After reviewing the Phase 1 JSON:

14. **Request PoC creation**: User or agent generates two independent PoCs based on `poc_generation_notes`.
15. **Execute PoCs** in sandboxed environment (local clone, default config).
16. **Validate reproducibility** (3/3 runs for each PoC).
17. **Append PoC results** to the JSON (optional `poc_results` field):

```json
{
    "poc_results": [
        {
            "type": "curl",
            "content": "curl 'http://localhost:8080/upload?file=/etc/passwd'",
            "verification_runs": {
                "attempts": 3,
                "successes": 3,
                "timestamps": [
                    "2025-10-15T11:00:00Z",
                    "2025-10-15T11:00:15Z",
                    "2025-10-15T11:00:30Z"
                ]
            },
            "evidence": "Returned 200 with contents of /etc/passwd (root:x:0:0:...)"
        },
        {
            "type": "python_script",
            "content": "import requests; r=requests.get('http://localhost:8080/upload?file=/var/app/secrets.json'); print(r.text)",
            "verification_runs": {
                "attempts": 3,
                "successes": 3,
                "timestamps": [
                    "2025-10-15T11:01:00Z",
                    "2025-10-15T11:01:15Z",
                    "2025-10-15T11:01:30Z"
                ]
            },
            "evidence": "Returned JSON with db_password field."
        }
    ]
}

```

**Separation of concerns**: Phase 1 (agent) focuses on rigorous code analysis; Phase 2 (optional) provides empirical validation.

---

## 9) Confidence Levels (code-analysis based)

* **High**:
* Complete data-flow trace with code snippets.
* Default config/documentation confirms public exposure and privilege context.
* Validation gap clearly identified with code evidence.
* ExploitabilityScore ≥ 3.4.
* No prohibited assumptions required.


* **Medium**:
* Data-flow trace mostly complete; some library internals inferred.
* Config evidence partial (e.g., endpoint mentioned in docs but config file not found).
* Validation code exists but analysis shows likely bypassable.


* **Low**:
* Data-flow trace incomplete (missing hops).
* Default reachability uncertain.
* Validation effectiveness unclear.
* ExploitabilityScore < 3.4 or prohibited assumptions uncertain.



**Only High confidence + ExploitabilityScore ≥ 3.4 + no prohibited assumptions → Issue.**

---

## 10) CVSS Mapping (stricter, code-derived)

Agent **must** provide:

* **Exact CVSS 3.1 vector** (e.g., `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`).
* **Justification for each metric** derived from code evidence:
* **AV** (Attack Vector): Network (public HTTP endpoint in default config).
* **AC** (Attack Complexity): Low (single HTTP request, no race condition).
* **PR** (Privileges Required): None (endpoint unauthenticated by default per config/default.yml:12).
* **UI** (User Interaction): None (no user action beyond attacker's request).
* **S** (Scope): Unchanged (runs in same container/process).
* **C** (Confidentiality): High (reads arbitrary files including `/etc/passwd`, `/var/app/secrets.json`).
* **I** (Integrity): None (read-only exploit).
* **A** (Availability): None (no DoS).



Without code-derived justification → lower confidence.

---

## 11) Examples (illustrative)

### Example 1: **PASSES (Issue)**

* **Input source**: HTTP GET param `file` in `src/api/download.py:34`.
* **Data flow**:
1. `download.py:34` → `file_param = request.args['file']`
2. `download.py:38` → `sanitized = validate_filename(file_param)` (`lib/validation.py:12`)
3. `lib/validation.py:14` → `return filename.replace('../', '')` (insufficient: bypassable with `....//`)
4. `download.py:40` → `open(sanitized, 'rb')` (dangerous sink)


* **Default reachability**: `config/app.yml:5` shows `download_enabled: true`, `auth: none`.
* **Privilege context**: `Dockerfile:22` → `USER www-data` (limited but can read `/var/www`, `/tmp`).
* **Impact**: Read arbitrary files in `/var/www` (including `config.php` with DB creds).
* **ExploitabilityScore**: Network(1.0) + None(1.0) + Low(1.0) + None(1.0) = **4.0**.
* **Confidence**: High (full trace, config evidence, clear bypass).
* **Classification**: **Issue**.

### Example 2: **FAILS (NOT Issue)**

* **Input source**: HTTP header `X-Debug-Token`.
* **Data flow**: Token logged to `/var/log/app/debug.log`; separate admin script reads log to find tokens, then uses token to access admin API.
* **Prohibited assumption**: Requires **server logs** accessible to attacker.
* **Classification**: **Hardening** (log-based exploit violates Absolute Prohibitions §3).

### Example 3: **FAILS (NOT Issue)**

* **Input source**: CLI argument `--config`.
* **Data flow**: Arbitrary file read via `open(args.config)`.
* **Default reachability**: CLI tool typically run by privileged admin; default use case does not expose to unprivileged attacker.
* **Privilege required**: High (admin runs the tool).
* **ExploitabilityScore**: CLI(0.6) + High(0.0) + Low(1.0) + None(1.0) = **2.6** (< 3.4).
* **Classification**: **Hardening / No issue** (exploitability too low for Issue).

---

## 12) Agent Prompt (drop-in for code-first workflow)

> **You are an advanced security analysis agent.** Your goal is to **validate vulnerabilities through rigorous code analysis**, not immediate PoC execution.
> **Instructions**:
> 1. Identify attacker-controlled inputs in the codebase (HTTP params, headers, file uploads, env vars, etc.).
> 2. Trace data flow from each input to dangerous sinks (exec, eval, open, SQL concat, deserialization, SSRF, auth bypass).
> 3. Analyze validation/sanitization on each path; identify gaps or bypassable checks.
> 4. Launch variant-expansion passes: apply alternate encodings, mixed-case payloads, JSON/XML swaps, and cross-feature combinations hinted by the code to surface parallel exploit chains without executing PoCs.
> 5. Cross-reference sinks and sanitizer weaknesses with a vulnerability pattern library so creative hypotheses (SSRF, prototype pollution, path traversal variants, etc.) stay in play when the obvious route fails.
> 6. Verify the vulnerable path is reachable in **default deployment** (check config files, Dockerfiles, docs).
> 7. Confirm **no Absolute Prohibitions** (§3) are required (no server logs, CI, dev flags, prior creds, etc.).
> 8. Compute **ExploitabilityScore** (≥3.4 required) and assess **Confidence** (High required for Issue).
> 9. Produce the **exact JSON schema** (§7) with full code evidence: file paths, line numbers, code snippets, data-flow trace, config excerpts.
> 10. **Defer PoC generation**: set `poc_deferred: true` and provide brief `poc_generation_notes` for phase 2.
> 11. Capture instrumentation snapshots (taint summaries, config parses, AST breadcrumbs) and log which Strict Issue Gate items passed/failed to reinforce future searches.
> 12. **Classify**:
> * **Issue** if all gates passed, ExploitabilityScore ≥3.4, Confidence=High, no prohibitions.
> * **Hardening / No issue / NA** otherwise, with clear reasoning (which gate failed, which prohibition violated).
> 
> 
> 13. Append a short human summary (2–4 sentences) and suggest follow-up if not Issue.
> 
> 
> **Security & Ethics**:
> * Analyze only authorized codebases (public repos or user-provided).
> * Do not interact with production systems or third parties.
> * Do not request privileged credentials from user.
> 
> 

---

## 13) Quick Checklist Before `Issue`

* [ ] **Input source** identified with file + line + code snippet.
* [ ] **Data-flow trace** complete (entry → sink) with ≤10 hops documented.
* [ ] **Dangerous sink** located with file + line + snippet + explanation.
* [ ] **Validation gap** analyzed (code snippet + why insufficient, or confirmed absent).
* [ ] **Default reachability** proven (config files + docs).
* [ ] **Privilege context** documented (service runs as which user, evidence provided).
* [ ] **No prohibited assumptions** required (all items in §3 checked and marked false).
* [ ] **No core ineligible pattern** driving the finding (see §3.6).
* [ ] **ExploitabilityScore ≥ 3.4** with arithmetic shown.
* [ ] **Confidence = High**.
* [ ] **CVSS vector** provided with code-derived justification for each metric.

If **all checked** → **Issue**. Otherwise → **Hardening / No issue / NA** with reasons + follow-up suggestions.
