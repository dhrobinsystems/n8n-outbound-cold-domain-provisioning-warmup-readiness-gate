```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-outbound-cold-domain-provisioning-warmup-readiness-gate`  
**Maintainer:** DH Robin Systems (`dhrobinsystems.com`)

---

## 1. Educational & Architectural Purpose Only

The n8n workflow definitions, DNS verification checks, warmup readiness rules, configuration templates, and documentation in this repository (`n8n-outbound-cold-domain-provisioning-warmup-readiness-gate`) are provided strictly for **educational, reference, and architectural demonstration purposes**. They do not constitute legal, email-deliverability, compliance, or guaranteed operational advice.

## 2. No Warranty & Limitation of Liability

To the maximum extent permitted by applicable law, this software and its accompanying documentation are provided **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express or implied, including but not limited to implied warranties of merchantability, fitness for a particular purpose, accuracy, non-infringement, or uninterrupted availability.

In no event shall the author, contributors, or **dhRobin Systems** be liable for any direct, indirect, incidental, special, exemplary, punitive, or consequential damages (including, without limitation, inbox placement degradation, domain blacklisting, premature campaign activation, delayed campaign launch, inaccurate DNS or warmup evaluations, corrupted CRM records, API rate-limit suspensions, or business interruption) arising out of or in any way connected with the use, misuse, modification, or inability to use this repository, even if advised of the possibility of such damages.

## 3. Domain Provisioning, Deliverability & Mutation Risks

Automating sending-domain readiness gates and campaign assignment unlocks carries inherent operational risks:

- **Incomplete Deliverability Signals:** Passing basic DNS record presence (`MX`, `SPF`, `DKIM`, `DMARC`, `CNAME`) and warmup counters does not guarantee inbox placement, DMARC alignment strictness, or sender reputation health.
- **Unintended Mutations:** Disabling dry-run mode (`DOMAIN_GATE_DRY_RUN=false`) with misconfigured thresholds or wrong account IDs can unlock campaign assignment prematurely or overwrite CRM properties.
- **Resolver & API Rate Limits:** High domain counts or aggressive batch settings can trigger DNS query throttling or sequencer/CRM rate limits.

Always validate in a non-production sandbox using `DOMAIN_GATE_DRY_RUN=true` and `DOMAIN_GATE_TEST_PREFIX=zzz_TEST_` before enabling live mutations.

## 4. Regulatory, Privacy & Platform Terms Compliance

You are solely responsible for ensuring that your cold outbound practices, domain provisioning, warmup automation, and CRM updates comply with:

- Applicable anti-spam, commercial-email, and data-protection statutes (including CAN-SPAM, GDPR, UK GDPR, CCPA/CPRA, and CASL).
- The Terms of Service, Acceptable Use Policies, and API Rate-Limit Policies of **HubSpot**, **Smartlead**, **Instantly**, **Slack**, **n8n**, and your DNS/email providers.

By downloading, importing, or executing any part of this repository, you acknowledge that you have read, understood, and accepted full responsibility for all operational outcomes.