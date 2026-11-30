# Sample Execution Output & Payloads

This document illustrates sanitized readiness gate evaluation results, HubSpot `PATCH` payloads, Slack unlock notifications, and final run summaries for `n8n-outbound-cold-domain-provisioning-warmup-readiness-gate`.

---

## 1. Domain Readiness Evaluation Output (`Evaluate Domain DNS, Age & Warmup Checklist`)

```json
{
  "record_id": "7001002003",
  "domain": "zzz_TEST_outreach-sender.example.invalid",
  "tracker_account_id": "acct-9001",
  "is_ready": true,
  "readiness_status": "READY_FOR_CAMPAIGN",
  "failed_checks": [],
  "checklist": {
    "domain_age_days": { "actual": 21, "required": 14, "passed": true },
    "mx_record": { "passed": true, "count": 2 },
    "spf_record": { "passed": true },
    "dkim_record": { "selector": "s1", "passed": true },
    "dmarc_record": { "passed": true },
    "tracking_cname": { "subdomain": "track.zzz_TEST_outreach-sender.example.invalid", "passed": true },
    "warmup_days": { "actual": 23, "required": 21, "passed": true },
    "warmup_volume": { "actual": 310, "required": 250, "passed": true }
  },
  "is_changed": true,
  "gate_hash": "4e19c82a7f03b511",
  "evaluated_at": "2026-11-30T08:00:09.120Z",
  "dry_run": false,
  "outbound_platform": "smartlead",
  "slack_channel": "YOUR_SLACK_CHANNEL_NAME"
}