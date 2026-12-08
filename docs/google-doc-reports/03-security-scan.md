# Google Doc — Security Scan (`/security-scan`)

**Paste into Google Doc** — copy from the title line below to the end.

---

Security Scan Report — [Project Name]

Project: [URL or path]
Audit date: [YYYY-MM-DD]
Auditor: RaveDigital
Scope: [headers / patch / code / full security]
Resources: [URL / code / SSH]
Not available: [list]

Executive summary

[1–2 paragraphs: patch posture, headers, critical risks]

Finding counts

Severity | Count
--- | ---
Critical | 
High | 
Medium | 
Low | 

Patch level

Check | Result | Evidence
--- | --- | ---
bin/magento --version |  | 
Latest APSB compared |  | 
/magento_version public |  | 

Response headers

Header | Expected | Observed | Status
--- | --- | --- | ---
Strict-Transport-Security | Present |  | 
Content-Security-Policy | Restrictive |  | 
X-Frame-Options | SAMEORIGIN |  | 
X-Content-Type-Options | nosniff |  | 
Referrer-Policy | Present |  | 
Permissions-Policy | Present |  | 
Cache debug headers | Absent in prod |  | 

Admin & accounts

Check | Result | Evidence
--- | --- | ---
Admin path not /admin |  | 
2FA |  | 
Password minimum length |  | 

Code security patterns

# | Title | Severity | Evidence | Recommendation | Effort | Priority
--- | --- | --- | --- | --- | --- | ---
1 |  |  |  |  |  | 

Secrets & permissions

Check | Result | Evidence
--- | --- | ---
env.php in git history |  | 
crypt_key present |  | 
World-writable dirs |  | 

All findings

# | Title | Severity | Evidence | Recommendation | Effort | Priority
--- | --- | --- | --- | --- | --- | ---
1 |  |  |  |  |  | 

Positive controls observed
- 

Unable to verify
- 

Commands / URLs checked
- 
