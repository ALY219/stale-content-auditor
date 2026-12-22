# Stale Content Auditor

Automated Confluence Cloud space auditing, freshness scoring, and compliance governance built natively on **Atlassian Forge**.

- **App Key:** `dev.complytic.stale-content-auditor`
- **Version:** `2.0.0` (Build `2000000`)
- **Platform:** Confluence Cloud (Forge)
- **Privacy Policy:** https://www.complytic.dev/privacy-policy

## Highlights

- **Instant Space Audits:** Scan Confluence spaces to surface aging, neglected, and outdated pages with clear staleness indicators.
- **Compliance & Governance:** Prioritize SOPs, security policies, and runbooks for review or archiving ahead of ISO, SOC 2, or internal audits.
- **Native Atlassian Forge:** Runs on Atlassian cloud infrastructure using metadata-only auditing with no external servers storing personal data.

## Installation & Setup

1. Install **Stale Content Auditor** in your Atlassian Cloud site via Atlassian Marketplace (or deploy via Forge CLI for internal testing: `forge install`).
2. Approve the requested Confluence read/audit permissions when prompted.
3. Open the app from your Confluence space or app menu and select a space to run your first audit.

## How Freshness Scoring Works

- Evaluates page metadata (such as last-modified timestamps and review cadence) to group pages into actionable review queues.
- Designed to help documentation owners triage high-risk compliance pages before stale runbooks cause incidents.

## Security & Data Privacy

- Built on Forge hosting so audit metadata stays within your Atlassian ecosystem.
- Review our full data handling practices at [Complytic Privacy Policy](https://www.complytic.dev/privacy-policy).

## Support & Feedback

- **Issues & Feature Requests:** Open an issue in this repository's **Issues** tab.
- **License:** Subject to the license and EULA selected on the Atlassian Marketplace listing (Bonterms Standard EULA baseline where applicable).
