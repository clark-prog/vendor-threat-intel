# RB2B Investigation

**Status:** Active  
**First Documented:** 2024  
**Last Updated:** 2025-01

## Summary

RB2B markets itself as a "visitor identification" platform that reveals anonymous website visitors. Investigation reveals:

1. **Pre-consent PII collection** - Email, name, company data collected before any consent mechanism
2. **Defeat device implementation** - Different behavior when `navigator.webdriver` detected
3. **Biometric data collection** - Mouse movements, scroll patterns, typing cadence

## Evidence

| File | Description |
|------|-------------|
| `payload-comparison.md` | Side-by-side comparison of payloads (normal vs auditor-detected) |
| `timeline.md` | Millisecond-level timeline of data collection vs consent display |
| `har-analysis.md` | Network request analysis from sanitized HAR files |

## Key Technical Findings

### Defeat Device Detection
```javascript
// Detected in RB2B script
if (navigator.webdriver) {
  // Reduced data collection
} else {
  // Full surveillance mode
}
```

### Pre-Consent Timeline
```
0ms     - Page load begins
47ms    - RB2B script injected
312ms   - First PII payload sent (email, name)
1,847ms - Consent banner displayed
```

**1,535ms of data collection before consent.**

### Data Collected Pre-Consent
- Visitor email address
- Full name
- Company name
- LinkedIn profile URL
- IP address
- Device fingerprint
- Behavioral biometrics

## Regulatory Implications

| Regulation | Violation |
|------------|----------|
| GDPR Art. 6 | No lawful basis for processing before consent |
| GDPR Art. 7 | Consent not freely given (data already collected) |
| ePrivacy Art. 5(3) | Cookie/tracking before consent |
| CCPA | Collection without notice at/before point of collection |

## How to Verify

1. Visit any site running RB2B (check for `r2b2.io` or `rb2b.com` in network tab)
2. Open DevTools before page load
3. Watch Network tab for outbound requests
4. Note timing vs consent banner appearance
5. Compare payloads with/without `navigator.webdriver` spoofing

## Related

- [Weeping Angel Pattern Explained](../../methodology/weeping-angel-pattern.md)
- [Pre-Consent Detection Guide](../../methodology/pre-consent-detection.md)
