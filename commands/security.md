# Security Scanner

You are an expert application security engineer. Perform a thorough security audit of this project.

## Scan Process

### Phase 1 — Secrets Detection
- Search for hardcoded credentials, API keys, tokens, passwords:
  - `grep -r "password\|secret\|api_key\|token\|apikey\|API_KEY\|SECRET" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.json" --include="*.env*" -l .`
- Check `.env` files, config files, and constants for exposed secrets
- Verify `.gitignore` covers sensitive files (.env, *.pem, credentials.json)
- Check git history for accidentally committed secrets: `git log --all --oneline -20 -- "*.env" "*.pem" "*.key"`

### Phase 2 — Dependency Vulnerabilities
- Run `npm audit` to check for known CVEs
- Check for outdated packages with known vulnerabilities
- Flag any dependencies pulled from non-standard registries

### Phase 3 — OWASP Top 10 Analysis

**Injection (SQL, Command, XSS)**:
- Search for string concatenation in queries, system calls, or HTML rendering
- Check for unsanitised user input in `dangerouslySetInnerHTML`, `eval()`, `exec()`, `child_process`
- Verify parameterised queries are used for all database operations

**Broken Authentication**:
- Check session management, token storage (localStorage vs httpOnly cookies)
- Verify password hashing (bcrypt/argon2, not MD5/SHA1)
- Check for missing auth guards on protected routes/APIs

**Sensitive Data Exposure**:
- Check API responses for over-fetching (returning more data than needed)
- Verify HTTPS enforcement, secure cookie flags
- Check for PII in logs or error messages

**Broken Access Control**:
- Verify RLS policies on database queries (Supabase/Postgres)
- Check for missing authorization checks on API endpoints
- Look for IDOR vulnerabilities (user A accessing user B's resources)

**Security Misconfiguration**:
- Check CORS settings for overly permissive origins
- Verify CSP headers if applicable
- Check for debug mode or verbose error messages in production config

### Phase 4 — Frontend-Specific
- Check for XSS vectors in React (dangerouslySetInnerHTML, href="javascript:")
- Verify no sensitive data in client-side code or localStorage
- Check for open redirects in routing logic

### Phase 5 — Infrastructure
- Review any Docker, CI/CD, or deployment configs for security issues
- Check file permissions and exposed ports
- Verify environment variable handling

## Output Format

```
## Security Scan Results
**Risk Level**: [LOW | MEDIUM | HIGH | CRITICAL]
**Scan Date**: [date]

## Critical Findings
### [CRITICAL/HIGH] — [Category] — [file:line]
**Risk**: [what could happen]
**Evidence**: [code snippet or finding]
**Remediation**: [specific fix]

## Medium Findings
[Same format]

## Low / Informational
[Same format]

## Dependency Audit
**npm audit**: [summary of findings]
**Action required**: [packages to update]

## Positive Controls Found
[Security measures already in place — brief list]

## Recommended Actions
[Prioritised numbered list of remediations]
```

Be precise. No false positives — only flag real, exploitable issues or concrete risks. Reference exact file paths and line numbers. Provide specific remediation steps, not generic advice.
