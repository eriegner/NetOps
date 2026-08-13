# NetOps Dashboard Repository

A shared workspace for developing, reviewing, and versioning Splunk NetOps dashboards and related configuration. This repository exists to give the team a single source of truth for dashboard definitions, field normalization logic, and supporting artifacts — so changes are tracked, reviewable, and recoverable over time.

## Purpose

Splunk dashboards are typically edited directly in the UI, which makes it difficult to:

- See what changed between iterations
- Collaborate on updates without overwriting each other's work
- Roll back to a known-good version
- Review changes before promoting to production

This repository addresses those gaps by storing dashboard XML and sample data under version control. The goal is straightforward: **make dashboard development a collaborative, auditable process** rather than a series of one-off exports.

## What's in This Repository


| Directory                               | Contents                                                               |
| --------------------------------------- | ---------------------------------------------------------------------- |
| `Netops Operations Dashboard Versions/` | Versioned exports of the main NetOps Operations Dashboard (Simple XML) |
| `Homepage Dashboard/`                   | NetOps homepage dashboard definitions                                  |
| `SNOW Tracker/`                         | ServiceNow tracker dashboard versions                                  |
| `Samples/`                              | Sample event data for validating extractions and panel logic           |




## Dashboards



### NetOps Operations Dashboard

The primary single-pane-of-glass view for network operations monitoring. It aggregates events from multiple vendor sources (Palo Alto, SolarWinds, Meraki, Aruba, and others), normalizes fields such as hostname, site, severity, vendor, and device type, and provides filtering, trend analysis, and drill-down panels for NOC and NetOps teams.

The latest version is typically the highest-numbered file in `Netops Operations Dashboard Versions/`.

### Supporting Dashboards

- **NetOps Homepage** — landing page and navigation entry point
- **SNOW Tracker** — ServiceNow incident and change tracking views



## Working with Dashboard Versions

Dashboard files are exported from Splunk as Simple XML (`.txt` files in this repo) and named with a version suffix (e.g., `NetOps Dashboard V15.0.txt`).

**Recommended workflow:**

1. **Pull** the latest from this repository before starting changes
2. **Import** the current version into your Splunk dev environment
3. **Make changes** in the Splunk UI or by editing the XML directly
4. **Export** the updated dashboard from Splunk
5. **Save** the export with an incremented version number
6. **Commit** with a clear message describing what changed and why
7. **Open a pull request** for team review before promoting to production

When committing a new version, include a brief summary of what changed — new panels, filter updates, base search modifications, bug fixes, etc.

## Collaboration Guidelines

- **Use branches** for in-progress work; merge to `main` only after review
- **One version per milestone** — avoid overwriting existing version files; create a new version instead
- **Reference issues or tickets** in commit messages when applicable
- **Do not commit secrets** — HEC tokens, API keys, and credentials belong in Splunk configuration, not in this repository
- **Include sample data thoughtfully** — sample events in `Samples/` should be sanitized and used for development validation only



## Deployment

Dashboards stored here are not automatically deployed to Splunk. Promotion to dev or production environments is a manual step:

1. Review and merge the approved version in this repository
2. Import the dashboard XML into the target Splunk environment (dev first, then production)
3. Validate panels, filters, and base search behavior against live indexes
4. Confirm with the team before cutting over NOC display views

