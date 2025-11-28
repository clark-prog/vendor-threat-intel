# BLACKOUT Vendor Threat Intelligence

Open-source intelligence on surveillance vendors, defeat device patterns, and pre-consent tracking mechanisms in the GTM/MarTech ecosystem.

## What This Repository Contains

### `/evidence`
Sanitized forensic evidence packages from vendor investigations:
- HAR file analysis showing pre-consent data collection
- Payload comparisons (normal user vs detected auditor)
- Defeat device detection patterns
- Timeline reconstructions

### `/signatures`
Detection signatures for identifying:
- Pre-consent tracking scripts
- Defeat device fingerprinting (Weeping Angel patterns)
- Biometric data collection
- Cross-site visitor identification

### `/methodology`
How we conduct investigations:
- Detection techniques
- Evidence collection standards
- Webdriver fingerprinting detection
- Legal compliance frameworks (GDPR, CCPA, ePrivacy)

### `/tools`
Open-source tools for your own investigations:
- HAR file analyzer
- Consent timing verifier
- Defeat device detector

---

## Key Findings

### The Weeping Angel Pattern
Named after Doctor Who's creatures that only move when not observed, several vendors implement **defeat devices** that detect security auditors and modify their behavior:

```
navigator.webdriver === true  →  Compliant behavior
navigator.webdriver === false →  Full surveillance mode
```

This pattern has been documented in:
- [RB2B Investigation](./evidence/rb2b/)
- [Additional vendors under investigation]

### Pre-Consent Data Collection
Multiple vendors collect personally identifiable information (PII) including:
- Email addresses
- Full names
- Company information
- Behavioral biometrics

**Before** any consent mechanism is presented to the user.

---

## How to Use This Research

### For Security Teams
Use the signatures in `/signatures` to detect these patterns on your own properties.

### For Legal/Compliance
The evidence packages provide documentation suitable for regulatory complaints.

### For Researchers
Methodology documentation explains our detection techniques so findings can be independently verified.

---

## Contributing

Found a vendor engaging in similar practices?

1. Document using our [methodology guidelines](./methodology/investigation-guide.md)
2. Sanitize any PII from evidence
3. Submit a PR with your findings

---

## Legal

This research is conducted under principles of:
- Security research (identifying vulnerabilities)
- Consumer protection (documenting deceptive practices)
- Public interest journalism

All evidence is collected from publicly accessible websites using standard browser tools.

---

## Maintained By

[BLACKOUT](https://deployblackout.com) - Vendor threat intelligence for the teams that actually buy the software.
