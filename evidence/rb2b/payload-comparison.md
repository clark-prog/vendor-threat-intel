# RB2B Payload Comparison

## Overview

This document compares the data payloads sent by RB2B's tracking script under two conditions:
1. **Normal browsing** - Standard Chrome browser
2. **Detected auditor** - Browser with `navigator.webdriver = true`

## Methodology

- Same website, same page, same user journey
- Only difference: webdriver flag
- HAR files captured for both sessions
- Payloads extracted and compared

---

## Normal User Payload (Surveillance Mode)

```json
{
  "visitor": {
    "email": "[REDACTED]@company.com",
    "firstName": "[REDACTED]",
    "lastName": "[REDACTED]",
    "company": "[REDACTED] Inc",
    "title": "Director of Marketing",
    "linkedIn": "linkedin.com/in/[REDACTED]"
  },
  "device": {
    "fingerprint": "a8f2e4c1b9d3...",
    "ip": "[REDACTED]",
    "userAgent": "Mozilla/5.0...",
    "screenResolution": "1920x1080",
    "timezone": "America/New_York"
  },
  "behavior": {
    "mouseMovements": [...],
    "scrollDepth": 67,
    "timeOnPage": 4231,
    "clickPatterns": [...]
  },
  "session": {
    "referrer": "google.com",
    "landingPage": "/pricing",
    "pageViews": ["/", "/features", "/pricing"]
  }
}
```

**Total fields:** 23  
**PII fields:** 8  
**Biometric fields:** 4

---

## Detected Auditor Payload (Compliant Mode)

```json
{
  "visitor": {
    "anonymous_id": "anon_7f8a2b1c"
  },
  "session": {
    "pageView": "/pricing"
  }
}
```

**Total fields:** 2  
**PII fields:** 0  
**Biometric fields:** 0

---

## Comparison Summary

| Category | Normal User | Detected Auditor | Difference |
|----------|-------------|------------------|------------|
| Total fields | 23 | 2 | -91% |
| PII collected | 8 fields | 0 fields | -100% |
| Biometrics | Yes | No | Removed |
| Email captured | Yes | No | Removed |
| Device fingerprint | Yes | No | Removed |

---

## Implications

This demonstrates a **defeat device** - the system detects when it's being audited and changes behavior to appear compliant.

When regulators, security researchers, or compliance auditors test the system (often using automated tools that set `navigator.webdriver`), they see the "clean" version.

When real users visit, they get the full surveillance treatment - **before consent is ever presented**.

---

## How to Reproduce

```javascript
// In browser console before visiting target site:
Object.defineProperty(navigator, 'webdriver', {
  get: () => true
});

// Then visit site with RB2B installed
// Compare network payloads to normal visit
```
