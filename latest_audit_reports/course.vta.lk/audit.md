# Website Audit: https://course.vta.lk/

- Completed: 2026-12-11 06:15
- Overall result: ⚫ Level 0
- Vantage: 135.119.239.130 (US, github-actions)

## ⚫ Level 0: ✅

A site is classified as `⚫ Level 0` when it is unavailable or unusable, or when there is not enough evidence to establish that it meets `🔴 Level 1`.

Baseline website grade

## 🔴 Level 1: ❌

To pass `🔴 Level 1`, the website must be available, usable, and clearly associated with the government institution. It must load reliably with valid DNS, HTTP, and TLS behavior.

Redirect left the expected domain: course.vta.lk to www.vtasl.gov.lk; Probe 1: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for 'course.vta.lk'. (_ssl.c:1011); TLS certificate does not match the hostname

| Test | Result | Details |
| --- | --- | --- |
| dns_resolves | ✅ | Public DNS resolved |
| domain_not_parked | ✅ | No parked-domain marker found |
| site_not_defaced | ✅ | No defacement marker found |
| content_relevant | ✅ | No unrelated-content marker found |
| hosting_configured | ✅ | No generic-hosting marker found |
| http_available | ✅ | HTTP probes did not all fail |
| redirect_related | ❌ | Redirect left the expected domain: course.vta.lk to www.vtasl.gov.lk |
| tls_browser_trusted | ❌ | Probe 1: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for 'course.vta.lk'. (_ssl.c:1011) |
| tls_not_expired | ❓ | TLS expiry check did not run |
| tls_hostname_matches | ❌ | TLS certificate does not match the hostname |
