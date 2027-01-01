<p align="center">
  <a href="https://ag.tavardt.com/nz/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# DMARC, SPF & DKIM Auditor (NZISM Email)

[![CI](https://github.com/TAVARDT-New-Zealand/dmarc-spf-nzism-email-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-New-Zealand/dmarc-spf-nzism-email-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/nz/dmarc-checker/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

New Zealand Information Security Manual (NZISM / NCSC-NZ) email authentication controls (DMARC, SPF, DKIM).

***

## 1. Technical & Anti-Spoofing Scope

Audits `v=DMARC1` (`p=reject`/`quarantine`/`rua`), `v=spf1` (`-all`), and public `DKIM` keys over DNS-over-HTTPS with zero external dependencies.

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python guardian.py your-domain.co.nz
python guardian.py your-domain.co.nz --selector google --markdown --strict
```

```text
============================================================================
  TAVARDT: DMARC, SPF & DKIM Auditor (NZISM Email)
============================================================================
  Domain: your-domain.co.nz
  Score:  [####################] 100/100 (Grade A+)
  Status: PROTECTED (>= 80)
============================================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: DMARC & SPF Audit
on: [push, pull_request]

jobs:
  email-auth:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-New-Zealand/dmarc-spf-nzism-email-auditor@v1
        with:
          target: your-domain.co.nz
          selector: "google"
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this support NZISM (NCSC-NZ) email security?

NZISM recommends SPF, DKIM, and DMARC enforcement (`p=reject`) to protect `.co.nz` and `.govt.nz` communications from phishing.

### 2. Why is `p=none` scored lower than `p=reject`?

`p=none` monitors traffic without blocking spoofed emails; `p=reject` enforces full rejection.

### 3. Does it need third-party DNS libraries?

No. Everything runs on Python stdlib via DNS-over-HTTPS.

### 4. How do I audit a specific DKIM selector?

Pass `--selector <name>` via CLI or `selector` input in the GitHub Action.

### 5. Can it gate deployments in GitHub Actions?

Yes, set `strict: "true"` to fail builds scoring below 80/100.

***

## Useful Links

* **Free Web Checker:** https://tools.tavardt.com/nz/dmarc-checker/
* **Corporate Portal:** https://ag.tavardt.com/nz/
* **Technical Contact:** https://ag.tavardt.com/nz/contact/

***

## Licence

Distributed under the MIT Licence. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
