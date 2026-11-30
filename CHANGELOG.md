# Changelog

All notable changes to `n8n-outbound-cold-domain-provisioning-warmup-readiness-gate` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-30

### Added
- **Multi-Signal Readiness Gate Evaluator:** Added pre-flight evaluation for registrar domain age (`MIN_DOMAIN_AGE_DAYS`), `MX`, `SPF`, `DKIM`, `DMARC`, custom tracking `CNAME`, and warmup maturity (`MIN_WARMUP_DAYS` and `MIN_WARMUP_SENT`).
- **HubSpot Readiness State & Checklist Persistence:** Added `sending_campaign_unlocked`, `sending_readiness_status`, `sending_readiness_checklist_json`, and `sending_gate_last_hash` updates with 16-char SHA-256 idempotency.
- **Safety Gates & Staged Rollout Controls:** Added `DOMAIN_GATE_DRY_RUN=true` default gate and `DOMAIN_GATE_TEST_PREFIX` filtering for safe staging validation.
- **Sequencer Unlock & Slack Alerting:** Added campaign-assignment unlock call and Slack Block Kit notification when a domain passes all readiness checks in live mode.
- **Rate-Limit Batching & Documentation:** Added batch iteration with cool-down delays, retry backoff, `README.md`, `DISCLAIMER.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.