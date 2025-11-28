# The Weeping Angel Pattern

## Named Reference

> "Don't blink. Don't even blink. Blink and you're dead."
> — The Doctor, "Blink" (2007)

In Doctor Who, the Weeping Angels are creatures that appear as stone statues when observed but move (and attack) the moment you look away.

This pattern in tracking software works the same way: **the system behaves differently when it knows it's being watched.**

---

## Technical Definition

A **Weeping Angel** pattern (also known as a **defeat device**) is code that:

1. Detects when it's being observed/tested/audited
2. Modifies its behavior to appear compliant
3. Resumes invasive behavior when observation ends

---

## Detection Methods Used

### 1. WebDriver Flag
The most common detection method:
```javascript
if (navigator.webdriver === true) {
  // Auditor detected - behave nicely
  collectMinimalData();
} else {
  // Real user - full surveillance
  collectEverything();
}
```

The `navigator.webdriver` property is automatically set to `true` by browser automation tools (Selenium, Puppeteer, Playwright).

### 2. Automation Tool Artifacts
Scripts check for automation-specific properties:
```javascript
// Selenium detection
if (window._selenium || window.callSelenium) { ... }

// Puppeteer detection
if (navigator.plugins.length === 0) { ... }

// Playwright detection
if (window.__playwright) { ... }
```

### 3. DevTools Detection
Some scripts detect when DevTools are open:
```javascript
// Size-based detection
if (window.outerHeight - window.innerHeight > 200) {
  // DevTools likely open
}
```

---

## Why This Matters

### Regulatory Audits Fail
When regulators audit a website:
- They often use automated tools
- These tools trigger defeat device detection
- The site appears compliant
- Violations go undetected

### Security Research Fails
When researchers investigate:
- Standard tools get detected
- "Clean" behavior is observed
- Real tracking goes undocumented

---

## Real-World Analogy: Volkswagen

In 2015, Volkswagen was caught using **defeat devices** in diesel vehicles:
- Cars detected when they were being emissions tested
- During tests: low emissions mode
- On real roads: high emissions, better performance

Volkswagen paid $30B+ in fines and settlements.

The same pattern applied to software:
- Script detects when it's being audited
- During audits: minimal, compliant data collection
- For real users: full surveillance, maximum data extraction

---

## How to Detect

### Method 1: Comparative Analysis
1. Visit site normally → capture HAR
2. Visit with `navigator.webdriver = true` → capture HAR
3. Compare payloads
4. Significant differences = defeat device

### Method 2: Code Analysis
1. Obtain tracking script source
2. Search for detection patterns (see signatures)
3. Find conditional branches based on detection
4. Document behavior differences

---

## Legal Implications

The existence of a defeat device suggests:
- **Knowledge**: Vendor knows behavior is problematic
- **Intent**: Deliberate deception, not accidental non-compliance
- **Bad faith**: Cannot claim "we didn't know"

This can escalate:
- Civil violations → potential fraud
- Accidental non-compliance → willful misconduct
- Standard fines → exemplary damages

---

## See Also

- [Defeat Device Detection Signatures](../signatures/defeat-device-patterns.json)
- [RB2B Investigation](../evidence/rb2b/)
- [Investigation Guide](./investigation-guide.md)
