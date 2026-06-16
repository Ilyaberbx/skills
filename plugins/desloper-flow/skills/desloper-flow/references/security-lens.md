# SECURITY LENS — Audit

Agent C's checklist. Read the code like an attacker. Grade against any security rules in `config.rulesDirs`. Sort findings by severity. Each finding: file:line, the vector, a concrete attack path, fix idea.

> If the host has a richer security-review skill installed, run it and treat this as the floor.

## Mandatory vectors (stack-agnostic)

### 1. DoS / abuse
- Is every expensive or unauthenticated endpoint rate-limited / throttled? (e.g. a throttler middleware, a gateway limit.)
- Is cacheable, expensive content actually cached so a flood can't hammer the origin?
- Any unbounded input (huge body, deep recursion, regex catastrophic backtracking, zip/JSON bombs)?

### 2. Auth & access control
- Is every protected route actually behind the auth guard? Hunt for a handler that forgot it.
- Broken object-level auth: can user A read/modify user B's resource by changing an id?
- Privilege escalation: does any role/permission check rely on client-supplied data?

### 3. Secret leakage
- Do logs, error responses, or stack traces emit secrets, API keys, private keys, JWTs, full credentials, or full wallet/account addresses?
- Does the logger's redaction/allowlist actually cover every sensitive field? (e.g. a Pino-style redaction list — confirm it's complete.)
- Secrets committed to the repo, baked into the client bundle, or passed via insecure channels?

### 4. Injection & untrusted input
- SQL/NoSQL/command/template injection: is untrusted input parameterized/escaped everywhere?
- SSRF, path traversal, unsafe deserialization, XSS sinks in client code.
- Missing input validation at trust boundaries.

### 5. Malicious-actor walkthrough
- Pick a real abuse goal (take over an account, drain a balance, read another tenant's data) and trace whether the code stops you. Report the path you'd take and where it breaks (or doesn't).

## Severity guide

- **critical** — exploitable now: account takeover, secret leak, auth bypass, RCE.
- **high** — serious weakness needing a precondition (specific role, race, config).
- **medium** — defense-in-depth gap; hard to exploit alone.
- **low** — hardening nicety. (Desloper DEFERS low.)

The named tools above (throttler, Pino, JWT, wallet addresses) are EXAMPLES — map each vector to the repo's actual stack. Security agents may follow a real auth/secret thread BEYOND the blast-radius scope.
