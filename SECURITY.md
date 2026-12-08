# Security Policy

If you find a security vulnerability, please do not open a public issue and do not disclose it on social media.

Email **support@loomoya.com** with a subject starting with `[security]`, and include as much of the following as possible:

- The affected component and version (`loomoya --version`)
- Reproduction steps or a minimal example
- Impact and your initial assessment
- How you would like to be credited (optional)

We will confirm receipt as soon as we can and follow up once a fix is released. Please give us reasonable time to address the issue, and do not disclose details publicly before then.

## Areas of particular interest

- Extracted commands treated as executable input (supply chain risk)
- Unauthorized access to the local console and LSP services
- Sensitive information leakage in audit logs or methodology packages
- Known vulnerabilities in dependencies or build artifacts

## Out of scope

- Service issues in third-party dependencies (npm, Cloudflare, GitHub, etc.)
- Version-number or banner disclosure alone
- Issues that require physical access to the device
