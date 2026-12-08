---
name: frappe-site-migration
description: Plan, rehearse, and verify a Frappe or ERPNext upgrade, schema patch, backfill, site move, or restore. Use when a deployment changes persistent data or when the user needs a migration or recovery runbook.
---

# Frappe Site Migration

## Before execution

- Record the target site and hosting model, installed and target app revisions, database and file dependencies, and any background jobs or integrations affected. Use the deployment tooling already in place and check migration order against the installed versions.
- Review schema sync, patches, fixtures, and backfills that will run. For a retryable backfill, define how records are identified and what happens if it stops partway. Capture comparable pre-migration totals or samples for the specific business data affected.
- Identify the recovery point, downtime or read-only window, and recovery method. Verify that recoverable backups cover the database, required public and private files, and secured configuration or encryption material needed for that site. Keep all backup content and secrets outside version control. An older code revision by itself cannot reverse a schema migration.

## Rehearse and verify

1. Restore an authorized, sanitized copy to an isolated test site with compatible app versions. Disable outbound email and live integrations on the rehearsal site when they could affect other systems.
2. Rehearse the migration with the release's intended version and deployment path. Record duration, the first failure if one occurs, and whether the documented resume or recovery path works. Leave failed patches visible and diagnose them before retrying.
3. Compare old and new data with the same filters and precision. Check the changed workflow, affected role access, and jobs, files, or reports involved in the release. Use business checks such as warehouse balances or document status counts when the patch touches those records.

## Apply when authorized

Perform production changes only within the user's authorized site and release scope. Confirm the current recovery point and target immediately before applying. On failure, preserve evidence, stop dependent steps, and follow the agreed recovery plan. Report the applied versions, health checks, and any checks still pending before calling the release complete.

[Database Migrations](https://docs.frappe.io/framework/user/en/database-migrations) · [Bench Migrate](https://docs.frappe.io/framework/user/en/bench/reference/migrate) · [Bench Backup](https://docs.frappe.io/framework/user/en/bench/reference/backup) · [Bench Restore](https://docs.frappe.io/framework/user/en/bench/reference/restore)
