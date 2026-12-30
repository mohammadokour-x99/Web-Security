📝 X-Original-URL / X-Rewrite-URL – Security Notes
🔹 Definition

X-Original-URL and X-Rewrite-URL are non-standard HTTP headers used by proxies or web servers to:

Store the original request path
Support URL rewriting / routing
Help backend servers know what the intended path was

👉 These headers are supposed to be internal only, not controlled by users.

🔹 How they work (normal flow)
Client sends:
GET /public
Proxy rewrites internally:
/admin
Proxy adds header:
X-Original-URL: /admin
Backend uses this header for routing
⚠️ Vulnerability (Core Idea)

👉 If the backend trusts these headers from the client, an attacker can control routing.

This creates a trust boundary issue:

Proxy enforces security
Backend trusts headers
Attacker injects headers
🔥 Authentication Bypass
Scenario:
/admin → protected
/public → open
Attack:
GET /public
X-Original-URL: /admin
Result:
Proxy sees /public → allows
Backend sees /admin → serves admin page

✅ Bypass authentication

🔓 Privilege Escalation
Scenario:
/user → normal user
/admin/delete → admin only
Attack:
GET /user
X-Original-URL: /admin/delete
Result:
Backend executes admin action

✅ Privilege escalation

🧪 Related Headers to Test

Try these during testing:

X-Original-URL
X-Rewrite-URL
X-Forwarded-For (IP spoofing)
X-Forwarded-Host
X-Host
X-Forwarded-Proto
🧪 Testing Techniques
Change header values:
X-Original-URL: /admin
Try encoding:
/%61dmin
Try case variations:
x-original-url
Add multiple headers
🧨 Root Cause
Backend trusts user-controlled headers
Security enforced only at proxy
No validation at backend
🛡️ Prevention
❌ Do NOT trust X-* headers from clients
✅ Strip these headers at proxy level
✅ Enforce auth at backend (not only proxy)
✅ Use strict routing validation
