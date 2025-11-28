# Contributing to BLACKOUT Vendor Threat Intelligence

## How to Contribute

### Reporting a New Vendor

Found a vendor engaging in pre-consent tracking or using defeat devices?

1. **Document using our methodology**
   - Follow [investigation-guide.md](./methodology/investigation-guide.md)
   - Capture HAR files for both normal and auditor modes
   - Record timestamps and screenshots

2. **Sanitize your evidence**
   - Remove all real PII (emails, names, IPs)
   - Replace with `[REDACTED]` placeholders
   - Keep structure and timing intact

3. **Create an evidence package**
   ```
   evidence/vendor-name/
     README.md           # Summary
     timeline.md         # Timing analysis
     payload-comparison.md
     /artifacts          # HAR files, screenshots
   ```

4. **Submit a Pull Request**
   - Fork this repository
   - Add your evidence package
   - Submit PR with clear description

### Adding Detection Signatures

Found a new detection pattern?

1. Add to appropriate JSON file in `/signatures`
2. Include:
   - Unique ID
   - Description
   - Detection patterns
   - Vendors observed using pattern

### Improving Methodology

Documentation improvements welcome:

- Clarifications to existing guides
- New investigation techniques
- Tool recommendations

---

## Code of Conduct

### Professional Standards
- Focus on technical findings, not personal attacks
- Document facts, not speculation
- Cite sources for claims

### Evidence Standards
- All evidence must be reproducible
- Methods must be documented
- PII must be sanitized

### Legal Boundaries
- Only analyze publicly accessible data
- Do not attempt unauthorized access
- Do not publish unsanitized PII

---

## Review Process

1. **Technical Review**: Methodology correctness
2. **Legal Review**: Compliance with publication guidelines
3. **Verification**: Can findings be reproduced?

Pull requests require approval from maintainers.

---

## Questions?

Open an issue for:
- Clarification on methodology
- Help with evidence collection
- Coordination on new investigations
