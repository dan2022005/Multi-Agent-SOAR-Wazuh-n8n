# Security Policy

## Scope and supported deployments

Multi-Agent SOAR Wazuh n8n is an experimental project for authorized defensive
security research and education. It integrates Wazuh alerts, n8n workflows,
AI-assisted analysis, threat intelligence, Telegram approval, and SSH-based
active response. It is intended for controlled lab environments and is not
validated for production use. No formal security maintenance SLA is offered.

## Reporting a vulnerability

Please use the repository's **Security → Report a vulnerability** feature if
private vulnerability reporting is enabled:

https://github.com/dan2022005/Multi-Agent-SOAR-Wazuh-n8n/security

If private reporting is unavailable, request a private reporting channel in a
GitHub issue without including exploit details, credentials, or personal data.

Include the affected workflow and revision, impact, reproduction steps in an
authorized lab, and suggested mitigation where possible. Redact secrets and
sensitive logs. Please allow a reasonable opportunity to investigate before
public disclosure.

## Secure deployment checklist

- Store API keys, bot tokens, and SSH credentials in n8n's credential manager;
  never commit them, raw alerts, or private workflow exports.
- Replace example addresses and identifiers and reconnect credentials after
  importing the public workflow templates. Keep workflows inactive until tested.
- Authenticate Wazuh-to-n8n webhooks and restrict network access to the endpoints.
- Validate TLS certificates for Wazuh Indexer connections.
- Treat incoming alerts, tool results, and AI outputs as untrusted data.
- Validate response targets against trusted incident evidence and protected
  address lists. Never interpolate unvalidated input into privileged commands.
- Require authorized human approval bound to an incident and a specific action;
  prevent replay and enforce approval expiration.
- Use least-privilege SSH accounts, narrowly scoped sudo permissions, and
  verifiable, reversible response actions.
- Maintain audit logs, test rollback, and review false positives and failures.
- Review third-party dependencies and data-sharing implications before sending
  security logs to external AI or threat intelligence services.

## Known limitations

The current lab workflow exports require additional hardening, including
webhook authentication, certificate verification, strict validation of
active-response inputs, and incident-bound approval and replay protection.
AI classifications can be inaccurate and structured output does not guarantee
factual correctness. Do not enable privileged automated responses on production
systems until these controls have been implemented and tested.

## Responsible use

Only deploy and test this project on systems you own or are explicitly
authorized to administer. Third-party components retain their own licenses
and security policies.
