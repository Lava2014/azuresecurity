---
layout: post
title: "A Small Azure WAF Configuration Detail That Could Leave Your APIs Exposed"
date: 2026-12-10
categories: [Azure Security]
tags: [Azure, Azure WAF, Cloud Security, Cyber Security, API Security, Application Gateway, DevSecOps]
---

# 🔐 A Small Azure WAF Configuration Detail That Could Leave Your APIs Exposed

With automated and AI-assisted cyberattacks becoming increasingly sophisticated, organisations are investing heavily in application security.

But are we always configuring our existing security controls correctly?

Here's an important Azure Application Gateway Web Application Firewall (WAF) behaviour worth understanding.

## An Allow rule is NOT an exclusive allowlist.

Imagine an organisation exposing an Employee Profile API:

`https://portal.contoso.com/api/employee/profile`

The security requirement:

✅ Only approved IP addresses should access the Employee Profile API.

❌ Everyone else should be blocked.

You configure the following custom WAF rule:

### Rule 100: AllowTrustedClients

**Action:** ALLOW

**Conditions:**
- Source IP matches `192.0.2.10` or `192.0.2.20`
- Request URI equals `/api/employee/profile`

Now consider two requests.

### Request 1 – Trusted IP

`192.0.2.10` → `/api/employee/profile`

**Result: Explicitly ALLOWED.**

The request bypasses subsequent custom WAF rules and managed WAF rule inspection.

### Request 2 – Untrusted IP

`203.0.113.50` → `/api/employee/profile`

**Result: The Allow rule does not match.**

Does Azure WAF automatically block this request?

**No!**

The request continues through the remaining applicable custom rules and managed WAF rules.

If no subsequent rule blocks the request, it may reach the backend application.

This is where an important misunderstanding can arise.

**Allowing specific IP addresses is not the same as blocking all other IP addresses.**

## 🛡️ A Better Approach

If your security requirement is to restrict API access to approved IP addresses, consider implementing an explicit Block rule.

### Rule 90: BlockUntrustedClients

**Action:** BLOCK

**Conditions:**

1. Request URI equals `/api/employee/profile`.
2. Source IP does NOT match the approved IP list:
   - `192.0.2.10`
   - `192.0.2.20`

Configure the source IP condition using IPMatch with the negation condition enabled.

Ensure the rule has an appropriate priority so it is evaluated before conflicting custom rules.

### Expected behaviour

| Source IP | API endpoint | WAF result |
|---|---|---|
| 192.0.2.10 | /api/employee/profile | Continues to managed WAF inspection |
| 192.0.2.20 | /api/employee/profile | Continues to managed WAF inspection |
| 203.0.113.50 | /api/employee/profile | Explicitly BLOCKED |

With this approach:

- Approved IP addresses are not explicitly allowed using an Allow action.
- Unapproved IP addresses are explicitly blocked.
- Approved requests continue through managed WAF protections such as DRS/CRS and Bot Protection, subject to the configured policy.

**The important distinction is that we are using a Block rule for untrusted traffic rather than an Allow rule for trusted traffic.**

## 🔎 Important considerations

A few additional points to remember when configuring Azure Application Gateway WAF:

🔹 **Rule priority matters:** Lower numerical priority values are evaluated first.

🔹 **Exact URI matching:** Prefer exact URI matching for fixed API paths rather than broad matching conditions.

🔹 **Allow action behaviour:** An explicit Allow action bypasses subsequent custom rules and managed WAF inspection.

🔹 **WAF mode:** Ensure the WAF policy is in Prevention mode if you expect matching Block rules to actively block requests. Detection mode only logs the event.

🔹 **Authentication and authorisation:** IP-based restrictions should complement application-level authentication and authorisation, not replace them.

🔹 **Testing:** Always test both trusted and untrusted source IP addresses before deploying changes into production.

## 💡 My Key Takeaway

**ALLOW means "Allow matching requests."**

It does not mean "Block everything else."

An Allow action can also bypass important managed WAF protections, which is something security and cloud engineering teams should carefully consider when designing custom rules.

As organisations strengthen their defences against emerging cyber threats, understanding the behaviour of existing security controls is equally important.

**A security control is only as effective as the logic behind its configuration.**

---

### Microsoft References

1. [Azure Application Gateway WAF – Custom Rules](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview)

2. [Create and Use WAF v2 Custom Rules](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/create-custom-waf-rules)

3. [Azure Application Gateway WAF – Exceptions and Allow Rules](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-exceptions)

---

#AzureWAF #CloudSecurity #CyberSecurity #Azure #APISecurity #CloudEngineering #DevSecOps
