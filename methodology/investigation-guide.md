# Vendor Investigation Guide

## Overview

This guide documents the methodology for investigating tracking vendors for pre-consent data collection and defeat device patterns.

---

## Prerequisites

### Tools Required
- Modern browser (Chrome recommended)
- Browser DevTools
- HAR file analyzer
- Optional: Playwright/Puppeteer for automated comparison

### Knowledge Required
- Basic understanding of HTTP requests/responses
- Familiarity with browser DevTools Network tab
- Understanding of consent requirements (GDPR, CCPA, ePrivacy)

---

## Phase 1: Target Identification

### Finding Targets
1. **Direct identification**: Visit suspect vendor's website
2. **Customer site analysis**: Find sites using the vendor's scripts
3. **DNS enumeration**: Identify tracking domains associated with vendor

---

## Phase 2: Evidence Collection

### Setup
1. Use a fresh browser profile (no cookies/history)
2. Open DevTools before navigating
3. Enable these DevTools settings:
   - Network → Preserve log ✓
   - Network → Disable cache ✓
   - Application → Clear storage

### Capture Procedure

#### Normal User Mode
```
1. Navigate to target site
2. DO NOT interact with consent banner
3. Wait 10 seconds
4. Record:
   - HAR export (Network → Export HAR)
   - Screenshot (full page)
   - Console logs
   - Application → Cookies snapshot
   - Application → Local Storage snapshot
```

#### Auditor Detection Mode
```
1. Before navigating, run in console:
   Object.defineProperty(navigator, 'webdriver', {get: () => true})

2. Navigate to same target site
3. Wait 10 seconds
4. Record same artifacts as above
```

### What to Capture
| Artifact | Purpose |
|----------|--------|
| HAR file | Complete network traffic with timing |
| Screenshots | Visual state at key moments |
| Console logs | JavaScript errors/warnings |
| Cookie snapshot | Pre-consent cookies |
| Storage snapshot | Pre-consent localStorage |

---

## Phase 3: Analysis

### Timeline Reconstruction
1. Import HAR into analyzer
2. Identify first request to tracking domain
3. Note timestamp
4. Identify consent banner appearance
5. Calculate delta

```
If: first_tracking_request < consent_banner_displayed
Then: Pre-consent violation documented
```

### Defeat Device Detection
Compare Normal vs Auditor mode:
```
If: payload_normal.fields.length >> payload_auditor.fields.length
Then: Defeat device pattern detected
```

---

## Phase 4: Documentation

### Evidence Package Structure
```
/vendor-name
  README.md           # Summary of findings
  timeline.md         # Millisecond reconstruction
  payload-comparison.md
  /artifacts
    normal-mode.har
    auditor-mode.har
    screenshot-*.png
```

### Sanitization
Before publishing:
- Remove real email addresses
- Remove real names
- Remove real IP addresses
- Remove session tokens
- Keep structure and timing intact

---

## Ethical Guidelines

### Do
- Collect only publicly accessible data
- Use standard browser tools
- Document methodology transparently
- Sanitize PII before publishing
- Focus on systemic issues, not individuals

### Don't
- Attempt to access private systems
- Collect data beyond what's necessary
- Publish unsanitized PII
- Make claims beyond evidence
- Target individuals (focus on vendors)
