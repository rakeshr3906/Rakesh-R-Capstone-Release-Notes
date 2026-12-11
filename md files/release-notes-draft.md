# SampleApp Release Notes: 2.4.0 and 2.5.0

| | |
|---|---|
| **Product** | SampleApp |
| **Releases covered** | 2.4.0 (2026-10-15), 2.5.0 (2026-12-03) |
| **Jira project** | Capstone Project (CP) |
| **Tracking epic** | CP-24 (SampleApp releases 2.4.0 and 2.5.0) |
| **Document status** | Draft, pending review |

---

## Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | 2026-12-10 | Rakesh Ravindran | Initial draft generated from Jira epic CP-24 |
| | | | |

---

## Overview

SampleApp 2.4.0 adds dark mode, report export and a faster list endpoint. It also fixes a session timeout, a date filter bug and a security issue in the comments field. The breaking change in this release is removal of the v1 token endpoint.

SampleApp 2.5.0 adds real-time collaborative editing, webhooks for item events, per-project notification settings and keyboard shortcuts. API key authentication is deprecated in this release and will be removed in 3.0.0.

### Action required

| Release | Change | What you need to do |
|---|---|---|
| 2.4.0 | `/v1/token` endpoint removed (CP-13) | Migrate to `/v2/oauth/token`. Requests to `/v1/token` now return HTTP 410 Gone. |
| 2.4.0 | Security fix in the comments field (CP-14) | Upgrade to 2.4.0. We recommend all customers upgrade. |
| 2.5.0 | API key authentication deprecated (CP-20) | Switch to OAuth 2.0 before API keys are removed in 3.0.0. Responses now include a `Deprecation` header. |

### Summary

| Release | Date | Customer-facing items |
|---|---|---|
| 2.4.0 | 2026-10-15 | 7 |
| 2.5.0 | 2026-12-03 | 5 (plus 2 known issues) |

---

## Release 2.4.0 (2026-10-15)

| Key | Type | Issue | Resolution |
|---|---|---|---|
| CP-5 | Story | Dark mode for the web dashboard | You can switch the dashboard between Light, Dark and System themes under Settings > Appearance. Your choice is saved to your account. |
| CP-6 | Story | Export reports to CSV and XLSX | The Reports page has an Export button. Exports respect active filters and are limited to 100,000 rows. |
| CP-8 | Bug | Users signed out after 15 minutes of activity | Fixed. Sessions now stay alive while you are working. |
| CP-9 | Bug | "Last 7 days" report filter returned 6 days for users east of UTC | Fixed. The filter returns the correct date range in all time zones. |
| CP-11 | Task (Improvement) | `GET /v1/items` slow on large accounts | Added a database index and pagination defaults. The endpoint is about 70% faster on large accounts. |
| CP-13 | Story | Deprecated `/v1/token` endpoint removed (breaking change) | Removed. Use `/v2/oauth/token`. Requests to the old endpoint return HTTP 410 Gone. |
| CP-14 | Bug | Input in the comments field was not sanitized (security) | Fixed. We recommend all customers upgrade. |

### Known issues in 2.4.0

- Per-project notification settings are not available in 2.4.0. They are delivered in 2.5.0 (CP-17).
- Chart tooltips are clipped on screens narrower than 400 px (CP-10). This is cosmetic and is not fixed in this release.

---

## Release 2.5.0 (2026-12-03)

| Key | Type | Issue | Resolution |
|---|---|---|---|
| CP-15 | Epic | Real-time collaborative editing | Teams can edit documents together in real time, with live cursors and presence indicators. Up to 10 people can edit at once. Available on Team and Business plans only. |
| CP-16 | Story | Webhooks for item events | You can subscribe to `item.created`, `item.updated` and `item.deleted` events through signed webhooks (HMAC-SHA256). Failed deliveries are retried up to 3 times with exponential backoff. |
| CP-17 | Story | Per-project notification settings | Notification preferences can be set per project, overriding your global defaults. |
| CP-19 | Task (Improvement) | Keyboard shortcuts for common actions | Added `N` (create an item), `/` (open search) and `?` (show all shortcuts). |
| CP-20 | Story | API key authentication deprecated | Deprecated. API keys will be removed in 3.0.0. Use OAuth 2.0. Responses include a `Deprecation` header. |

### Known issues in 2.5.0

- Export to XLSX fails with HTTP 500 when a report name contains `/` or `\` (CP-18). This is a regression from the 2.4.0 export feature (CP-6). It is not fixed in this release.
- The app can crash on launch on Android 9 (CP-21). A fallback was added, but the issue is still reproducible on some Android 8 devices (SAMP-230, not fixed in this release).

---

## Notes

- **Please confirm before publishing:**
  - CP-13 (`/v1/token` removal) is still "In Progress" in Jira, although release 2.4.0 has shipped. Confirm the change is in 2.4.0 before publishing the breaking-change note.
  - CP-18 and CP-21 are "Not fixed" in Jira, but their engineer drafts say the issues are fixed. They are listed as known issues here. Move them to the release tables if they are fixed.
  - CP-7 (SAMP-103) and CP-17 (SAMP-203) have the same summary. SAMP-103 was carried over to 2.5.0, so CP-7 is left out of the 2.4.0 table and CP-17 is used instead. Close CP-7 as a duplicate if that is right.
  - CP-15 (SAMP-201) is a standalone epic, not a child of CP-24. It is included because it carries the `release-2.5.0` label.
  - CP-14 (security) has a CVE pending. Add the CVE ID once it is assigned. Exploit details are intentionally omitted.
- **Excluded as internal:** CP-12 (SAMP-108, CI runner upgrade) and CP-22 (SAMP-208, test fixture refactor).
- **Source coverage:** All 18 source IDs in the epic description are accounted for. SAMP-101 to SAMP-110 map to CP-5 to CP-14, SAMP-201 maps to CP-15, and SAMP-202 to SAMP-208 map to CP-16 to CP-22.
- Remove this Notes section before publishing.
