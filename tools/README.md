# BLACKOUT Investigation Tools

Open-source tools for investigating tracking vendors.

## Available Tools

### HAR Analyzer
Analyze HAR files for pre-consent tracking patterns.

```bash
# Coming soon
python har-analyzer.py capture.har
```

### Consent Timing Verifier
Compare data transmission timing vs consent banner display.

```bash
# Coming soon
node consent-timing.js --har capture.har --screenshot screenshot.png
```

### Defeat Device Detector
Automated comparison of behavior with/without detection flags.

```bash
# Coming soon
npx defeat-device-check https://target-site.com
```

---

## Contributing

Tools should:
1. Be open source (MIT license)
2. Work with standard browser exports (HAR, screenshots)
3. Be reproducible by others
4. Not require access to internal systems

---

## Roadmap

- [ ] HAR payload extractor
- [ ] Consent timing analyzer
- [ ] Automated webdriver comparison
- [ ] Signature scanner
- [ ] Report generator
