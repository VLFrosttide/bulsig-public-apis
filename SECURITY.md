# Security

## Reporting a vulnerability

Please do not open a public issue for a security problem. Contact the Bulsig
insurance office directly and include:

- the affected endpoint or document;
- reproduction steps;
- the impact you believe it has;
- any suggested fix.

## API keys

- API keys are shown once. Store them in a secret manager or environment
  variable, never in git.
- Use one key per client/server and revoke it immediately if it leaks.
- A key is bound to one broker and to registered IPs/CIDRs (default deny).
- Do not put keys, personal data, policy documents or customer data in issues,
  pull requests or examples.

## Data

Requests and documents contain personal data. Do not include real customer data
in bug reports or test fixtures; redact names, VINs, addresses and blanc numbers.
