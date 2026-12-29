# The Human Firewall

Think Before You Scroll — Episode 001

Your decisions are your defense.

A free-to-play educational simulation of everyday digital security decisions. No technical background is required.


## Play online

[Play The Human Firewall](https://gabbyb-cloud.github.io/the-human-firewall/)

Free educational gameplay. No account required.

## V1.0 release verification

- All six repository files matched the approved release package before this documentation update.
- Deployed HTML matched the approved local HTML using SHA-256.
- HTTPS enforcement and private vulnerability reporting were enabled.
- Sampled live gameplay generated no additional network requests after the initial page load.
- Mobile presentation was inspected at a 400-pixel viewport.

These targeted checks are not a comprehensive security audit, accessibility certification or cross-browser assessment.

## Play locally

Open `index.html` in a modern browser with JavaScript enabled. Choose a quick mission (5 cases) or an extended mission (7 cases). Inspect fictional evidence, choose a response and read the explanation. Each correct answer earns 100 XP. Copy your result voluntarily or play again.

## Topics

Phishing, suspicious QR codes, AI confidentiality, authentication codes, software updates, invoice fraud and password hygiene.

## Design

Standalone HTML, CSS and JavaScript; no build step, external dependencies, accounts or application backend. See [Privacy](PRIVACY.md) and [Security](SECURITY.md).

## Verification and limitations

The preserved RC1 was manually exercised in Microsoft Edge, including both mission modes, scoring, replay, clipboard copying, basic keyboard interaction and sampled network activity. A 400-pixel emulated viewport was inspected. These checks are not comprehensive security, browser compatibility or accessibility certification. XP is displayed on progression; evidence may collapse after answering. Clipboard availability depends on the browser; manual copying is supported.

The HTML retains its RC1 browser title to preserve the verified bytes. Public hosting and targeted post-deployment checks were completed on December 29, 2026.

## License

All rights reserved. Free educational gameplay and official public link sharing are permitted under the terms in [LICENSE](LICENSE). Public distribution by the owner remains subject to separate release approval. No broad open-source license is granted.

Educational use only; quiz results are not professional security assessments.
