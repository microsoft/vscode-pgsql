# Changelog

Following VS Code guidance, the PostgreSQL extension uses **odd** minor version numbers for
pre-releases and **even** minor version numbers for stable releases.

Read more about pre-release versioning behavior for extensions in the
[VS Code documentation](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#prerelease-extensions).

## [1.37.1] - YYYY-MM-DD

### Added

- **Schema Visualizer editing (Experimental)** — Opt in with `"pgsql.schemaDesigner.editing": true`. **Do not use this experimental feature on production systems.** Draft edits are saved locally for each database and restored when you reopen the visualizer. You can refresh with a draft open and choose which changes to keep if the same field changed in the database.
- **AI-assisted Schema Visualizer editing (Experimental)** — AI can suggest column and comment changes to existing tables. Suggestions stay in the draft and do not run against the database. <!-- Conditional: keep this entry only if AI-assisted editing ships in 1.37.1. Confirm before finalizing. -->
- **Citus Analyze (Preview)** — Elastic Cluster Management can flag databases whose tables are all local even though multiple nodes can store shards. Set `"pgsql.enableCitusAnalyze": true` to try the read-only distribution check.

### Changed

- **PostgreSQL Language Service (Preview)** — SQL IntelliSense is now on by default. To return to the previous IntelliSense provider, set `"pgsql.experimental.languageService": false` and reload the window. This does not change how queries run.
- **Query Results v2 (Experimental)** — Results stay available when you switch away from the SQL editor or close it. Renaming or saving a query preserves its results under the new name.

### Fixed

- **Execute** keeps the SQL selection and editor from when you invoked the command. If the selection changes during connection setup, Execute still runs the original selection instead of falling back to the whole file.
- **Connection Dialog V2** — Editing a saved connection restores its Azure or Fabric Browse selection, and pinned subscriptions and workspaces stay visible while you scroll.
- **Table definitions** — **Go to Definition** in Language Service Preview and native **Script as Create** load table definitions faster on remote servers by making fewer database round trips.
- Restored the Elastic Cluster Management button when it should be available on the server dashboard.
- [Schema Migrations] Oracle extraction no longer stops because a synonym points to a missing object, and can retry work with fewer workers when Oracle runs out of process memory.
- [Schema Migrations] An in-place PostgreSQL minor upgrade on Azure no longer stops a conversion run.
- [Schema Migrations] Trailing SQL comments no longer prevent deployment package generation or block foreign-key retries. Deployment also preserves sequence names with spaces or special characters and no longer drops a procedure when a function has the same name and inputs.
- [Schema Migrations] Standalone Bash deployment packages now validate files and recover interrupted first runs correctly on macOS.
- [Schema Migrations] The migration dashboard preserves the extracted-object count when extraction finishes without extracting every object.

## [1.37.0] - 2026-12-18

### Added

- **Schema Visualizer editing (Experimental)** — Opt in with `"pgsql.schemaDesigner.editing": true` to create tables directly on the diagram, edit columns inline or in the docked **Edit table** editor, undo or discard draft changes, and review or export the generated SQL migration script.
- **Schema Visualizer MCP tools** — MCP clients can open the Schema Visualizer focused on a schema or table (`pgsql_visualize_schema`), inspect and navigate the open diagram, export images, and propose draft schema edits (`pgsql_schema_designer`).
- **PostgreSQL Language Service (Experimental)** — Opt in with `"pgsql.experimental.languageService": true` (and reload the window) to try the new SQL editor language service, including catalog-aware completions, hover details, navigation, function signature help while typing SQL, and formatting that preserves keyword and unquoted identifier casing.
- **Query Results v2 (Experimental)** — Opt in with `"pgsql.experimental.queryResultsV2": true` on the native backend to try the new streaming query results view, with configurable byte and row limits (`pgsql.results.maxResultBytes` and `pgsql.results.maxResultRows`).
- **Connection Dialog V2** — Browse and apply Azure HorizonDB clusters alongside Azure PostgreSQL Flexible Servers, pin frequently used Azure subscriptions and Microsoft Fabric workspaces, fetch or refresh Azure metadata for pasted Flexible Server hostnames, and get a **Browse Fabric** suggestion for Fabric hosts.
- [Schema Migrations] Select specific schemas and object types after Oracle Discovery to narrow extraction scope and preview required dependencies before creating a migration project.
- [Schema Migrations] Standalone deployment packages now run directly from live `postgres_ddl` SQL files with resumable Bash and native Windows PowerShell (`setup.ps1`) launchers.

### Changed

- **Schema Visualizer (Preview)** — Enabled by default when opening **Visualize Schema** or **Open in Schema Visualizer (Preview)**, removing the opt-in prompt from the classic visualizer. To return to the classic visualizer, set `"pgsql.schemaDesigner.v2": false`.
- [Schema Migrations] Pause and Resume (`pgsql.migration.enablePauseResume`) is now enabled by default for Oracle to PostgreSQL migrations, allowing projects to pause and resume safely across extraction, conversion, final verification, report generation, reloads, or stops.
- **Connection Dialog V2** — **Paste connection string** now opens in a centered modal dialog, with updated Fluent styling and field alignment.
- **Database Agent** — The investigation completion banner now clearly indicates when coverage was limited rather than showing a standard no-issues success state.
- [Schema Migrations] Conversion Object Explorer reopens without reloading and scales to million-object conversions, and **Ask** sends the object's full DDL. Oracle selection preview now allows up to 20 minutes for large schemas, and **Refresh** on the conversion summary appears only when reports or setup are stale.

### Fixed

- Native SSH tunnel connections using `sshAuthenticationType: "agent"` now default to the Windows OpenSSH Authentication Agent named pipe, auto-discover PuTTY Pageant (0.75+) on Windows, and honor `~/.ssh/config` `IdentityAgent` settings across platforms. ([#344](https://github.com/microsoft/vscode-pgsql/issues/344))
- Recoverable idle pool client evictions (such as `idle_session_timeout`) no longer tear down active native connections sharing the same pool.
- Both Connection Dialogs now default IPv6 localhost (`::1`) to `sslmode=prefer`, and connection-string parsing handles bracketed IPv6 URI hosts.
- Copying or right-clicking in the Query Results grid with no active selection no longer fails with a request-handler error.
- In Schema Visualizer (Preview), long tables now keep their full height when zoomed out, and long server names no longer push the toolbar off center.
- [Schema Migrations] Kept confirmed **Resolve** statuses when a post-accept inventory reload fails, preserved visible selections while bulk **Resolve** is pending, and opened saved drafts for not-converted package members without generated PostgreSQL SQL.
- [Schema Migrations] Kept extraction status accurate during dependency fetching and after a refused **Resume**, clarified **Fix with Copilot** startup failures when a tool is unavailable, and preserved source comments, `COMMIT`/`ROLLBACK` statements, explanations for unconverted package members, and Oracle foreign-key and cluster-index metadata.
- [Schema Migrations] Improved Windows long-path (>260 character) and deep-folder handling in `setup.ps1`, prevented Git from altering project line endings, and improved conversion and deployment resilience for large projects (cross-chunk foreign keys, quoted case-sensitive names, `REF` scope ordering, shared routines, server memory/lock retries, stale rebuild fences, and Azure server-address changes).

## [1.36.0] - 2026-12-11

This release brings the `1.35.x` pre-release changes to the stable channel. The native PostgreSQL backend is now the default for stable users. To use PostgreSQL Tools Service instead, set `"pgsql.enableNativeBackend": false` in your user settings and reload the window. Schema Visualizer remains in preview.

The following changes are new since `1.35.1`.

### Added

- **Connection Dialog V2** — Browse Microsoft Fabric workspaces and select a PostgreSQL database. Selecting a database fills in the connection details without saving the profile or connecting.
- [Schema Migrations] Select multiple **Not Converted** objects in the Conversion Object Explorer and mark them as resolved together after fixing them manually. **Resolve** does not execute SQL.

### Changed

- **Schema Visualizer (Preview)** — Table cards have more room for column names and use shorter PostgreSQL type names. Relationship lines fade as their endpoints move off screen.
- **Database Agent** — The Server Dashboard shows the Database Agent tab when the server is enrolled or eligible for setup, without prompting for sign-in during the background check. Issue details show read-only **Operator recommendations** when available.
- [Schema Migrations] Large Oracle projects report progress during long discovery steps. Extraction and conversion scale better, and reports for large inventories remain openable.

### Fixed

- Schema Visualizer shows columns visible in the PostgreSQL catalog even when your role cannot read table rows. If a foreign-key relationship cannot be resolved, the rest of the diagram still opens.
- Database Agent sign-in can recover from an expired Azure session or an older saved connection whose Azure resource uses a different tenant from the database sign-in.
- [Schema Migrations] Oracle extraction retries transient connection failures. If finalization fails, the dashboard explains where it stopped and lets you restart extraction.
- [Schema Migrations] Package members with the same name show their parameter signatures when needed to distinguish overloads. **Compare DDL** opens the SQL for the selected member.
- [Schema Migrations] The final conversion check marks routines as **Not Converted** when it can confirm that they would fail at runtime, such as when they call into a missing schema.

## [1.35.1] - 2026-12-07

### Added

- **Schema Visualizer (Preview)** — Arrange tables by hand, trace relationships across the diagram, fit the diagram to the window, and export it as an image.
- **Connection Dialog V2** — Browse Azure PostgreSQL Flexible Servers, paste a connection string into a new or saved connection, and configure SSH tunnels and SSL settings.
- **Azure US Government (Preview)** — Opt in to browse Azure Government PostgreSQL resources and connect with Microsoft Entra authentication.
- **Accessibility** — Screen readers announce updates in Docker setup, server logs, the results grid, and charts.

### Changed

- The Server Dashboard shows the **Issues** tab for Database Agent by default. It offers a sign-in path when needed and explains when Database Agent is unavailable.
- If a server requires Kerberos, GSS encryption, or SSPI that the native backend cannot provide, the connection error explains how to switch to PostgreSQL Tools Service and opens the relevant setting.
- [Schema Migrations] Large Oracle inventories load progressively, and the migration dashboard shows more detail during conversion finalization. Conversion notes explain data-type changes and objects that need manual review.
- [Schema Migrations] Some Oracle autonomous procedures can use a PostgreSQL `dblink` connection back to the same database to preserve independent commits. The target needs additional setup; unsupported routines are flagged for manual review and excluded from deployment.

### Fixed

- Upgrading no longer starts the extension on PostgreSQL Tools Service just because VS Code still has the old default loaded. An explicit opt-out from the native backend is still honored.
- Saved database passwords stay separate for SSH connections that use the same local database endpoint. ([#317](https://github.com/microsoft/vscode-pgsql/issues/317))
- Azure resource browsing and PostgreSQL sign-in can use different tenants. Connection Dialog V2 also preserves **Save password** when browsing and lets you connect by pressing Enter.
- Query results remain usable after saving or reopening an editor. If fetching more rows fails, the grid no longer treats the failed load as an empty result.
- On the native backend, queries such as `SELECT FROM pg_class` can return rows without columns. ([#274](https://github.com/microsoft/vscode-pgsql/issues/274))
- On the native backend, Object Explorer identifies foreign tables and **Script as Create** generates a foreign-table definition. ([#278](https://github.com/microsoft/vscode-pgsql/issues/278))
- On older Linux hosts that cannot run PostgreSQL Tools Service, native features such as database and schema pickers remain available. The extension explains which features are limited.
- Restored runtime translations in the packaged extension.
- [Schema Migrations] Improved conversion and deployment for large Oracle projects. Validation preserves primary and foreign keys and excludes objects that fail the final check. A transient database disconnect during post-compile validation triggers a retry.
- [Schema Migrations] Reopened project tabs recover current extraction and conversion progress; interrupted extractions can be restarted.

## [1.35.0] - 2026-11-21

### Added

- **Connection Dialog V2** — The experimental dialog supports Microsoft Entra authentication, passwordless connections, advanced connection settings, and organizing saved connections by scope and server group.
- **Microsoft Fabric** — Open Fabric PostgreSQL connection links directly in VS Code.

### Changed

- The native PostgreSQL backend is now the default. To switch to the legacy PostgreSQL Tools Service (PGTS) backend, set `"pgsql.enableNativeBackend": false` in your user `settings.json`, then run **Developer: Reload Window** from the Command Palette.
- Removed the deprecated `@pgsql` chat participant and language-model tools that duplicated PostgreSQL MCP capabilities.

### Fixed

- Connection dialogs accept long Microsoft Entra access tokens pasted into the password field. ([#331](https://github.com/microsoft/vscode-pgsql/issues/331))
- Edit Data lets you select a value for a required Boolean field that hasn't been set. ([#332](https://github.com/microsoft/vscode-pgsql/issues/332))
- Execute Statement works when the selection starts with whitespace.
- Submitting an empty password for a saved connection attempts authentication without changing the saved profile or its password preference.
- Native Object Properties opens faster by reusing metadata queries. Foreign table previews show the expected columns and rows.
- PostgreSQL tools preserve TLS settings, and native SSH connections verify the server's host key.
- [Schema Migrations] Failed conversions no longer open internal reports. Migration fixes show clearer results, and schema comparisons reuse existing drafts rather than opening extra untitled tabs.
- [Schema Migrations] Object comparisons prompt you to choose a database when the connection does not specify one.
- [Schema Migrations] Extraction progress shows a compact, expandable schema list, and Conversion Explorer no longer flickers while loading.
- [Schema Migrations] Concurrent projects keep their authentication, progress, and logs isolated. Oracle schema selection works for catalog-only logins and uses Oracle's metadata to identify system-maintained schemas.
- [Schema Migrations] Conversion and deployment handle more Windows file-lock scenarios. Generated deployment output excludes routines withheld by the final compilation check and explains why they were withheld.

## [1.34.1] - 2026-12-01

Stable patch focused on schema migrations.

### Fixed

- Running a query in an editor with no connection shows the standard "No connection was found" message instead of a migration-specific warning, and stops if you cancel the connection prompt.
- [Schema Migrations] Failed conversions show as failed, open no internal reports, and offer results only when they exist. A conversion is reported complete only after its reports, summary, and setup instructions are ready.
- [Schema Migrations] The migration dashboard keeps progress current after you reopen a project tab, reconnects to running extractions and conversions, and shows dependency resolution, replay, and report generation during finalization. Interrupted Oracle extractions offer **Restart Extraction**.
- [Schema Migrations] Project tabs and notifications stay with the right project, and closing and reopening a tab reuses it. Concurrent projects keep their authentication and logs isolated.
- [Schema Migrations] Fix with Copilot shows clearer results, stays available regardless of repair progress, and no longer limits SQL size. Object comparisons prompt for a database when needed, reuse existing drafts, and no longer open extra untitled tabs.
- [Schema Migrations] Extraction shows a compact, expandable schema list, Conversion Explorer no longer flickers while loading, and open report pages stay current. Oracle schema selection works for catalog-only logins.
- [Schema Migrations] Conversion keeps model requests within budget, converts oversized objects and large partitioned tables from a reduced form, keeps Oracle procedures as PostgreSQL procedures, and no longer marks objects that fail the final check as Converted.
- [Schema Migrations] Conversion and deployment handle more Windows file-lock scenarios. Deployment output excludes routines withheld by the final compilation check and explains why.
- The PostgreSQL Tools Service keeps running when VS Code stops reading its diagnostic output.

## [1.34.0] - 2026-11-12

Stable release.

This release brings the features and fixes introduced in `1.33.*` to the stable channel, including Podman support, SQL NULL highlighting, Azure PostgreSQL maintenance, Fabric PostgreSQL browsing, HorizonDB management, and schema migration improvements. The native PostgreSQL backend remains an opt-in preview.

It also includes the following changes since `1.33.3`.

### Changed

- **[Schema Migrations]** Setup generation is shown as the final conversion step. If generation continues after the initial wait, the migration report remains available and setup instructions become available when generation finishes.
- **DBAgent MCP tools** — Remove `dbagent_approve_action`, `dbagent_reject_action`, `dbagent_create_instruction`, `dbagent_list_instructions`, and `dbagent_revoke_instruction`. `dbagent_acknowledge_issue` closes a Resolved issue.

### Fixed

- **[Schema Migrations]** Refresh Reports updates reports, object mappings, and setup artifacts at their original paths after Resolve or Fix with Copilot, so links continue to open the current artifacts. Setup SQL files retain identity-based names across refreshes.

## [1.33.3] - 2026-11-10

### Changed

- **Microsoft Fabric PostgreSQL authentication** — Connection dialogs explain when a Fabric endpoint requires Microsoft Entra authentication and prevent selecting an unsupported authentication method for those endpoints.
- **[Schema Migrations]** Clarify setup deployment instructions and how to resume interrupted deployments using an existing deployment journal.

### Fixed

- **[Schema Migrations]** Fix with Copilot identifies the selected object explicitly and makes repair tools available when the conversation starts. Resolve guidance explains manual verification and report refresh before accepting an object as converted.
- **[Schema Migrations]** When a selected object's conversion is blocked by a single unconverted direct dependency, Fix with Copilot targets that upstream blocker and reports the repair outcomes for both objects separately.
- **[Schema Migrations]** Coordinate compilation of cyclic dependencies so required types and sequences are available before dependent objects compile, avoiding missing-type errors, lock timeouts, and incorrect fallback conversions.
- **[Schema Migrations]** Retry transient Windows file locks when publishing migration artifacts and cleaning up temporary files, reducing failures that can leave setup instructions unavailable.

## [1.33.2] - 2026-11-09

### Added

- **[Schema Migrations] Fix and Resolve** — Repair individual converted objects from the Conversion Object Explorer with Copilot, validate repairs against a selected PostgreSQL database, and review updated conversion outcomes without rerunning the conversion. **Resolve** lets you explicitly accept an object's conversion status without executing its SQL. Repair progress remains visible even when the object is filtered out or its package is collapsed.
- **Microsoft Fabric PostgreSQL** — Browse and create PostgreSQL databases in Fabric without enabling an experimental setting. Fabric is also highlighted on the connection landing page.
- **Fabric Portal shortcut** — Open a saved Fabric database directly from its connection's **Open In → Fabric Portal** menu, including while disconnected.

### Changed

- **AI chat LMTs with MCP equivalents deprecated** — These LMTs will be removed in a future release in favor of their MCP equivalents. This affects users on VS Code versions earlier than `1.102.0`, the minimum version required for MCP support; the affected tools will be gracefully disabled for those users. LMTs without MCP equivalents are not affected. This is a deprecation warning only; the tools remain available in this release. Upgrade to VS Code `1.102.0` or later to use the equivalent MCP tools.
- **Azure HorizonDB cluster topology** — Navigate larger compute-pool and node layouts with a pannable, zoomable diagram, keyboard controls, and a text-first hierarchy view. Improve readability and endpoint layouts in narrow panels.
- **[Schema Migrations] DDL package** — Conversion, repair, reports, and setup use the per-object DDL package as the source of truth. Setup for package-backed sessions deploys eligible objects from that package rather than a consolidated `deploy.sql`, with clearer deployment errors and interruption handling.

### Fixed

- Saving an untitled SQL editor no longer causes the next execution to fail with `No file corresponding to the given URI`. Existing results remain available after saving. ([#325](https://github.com/microsoft/vscode-pgsql/issues/325))
- Prevent localhost connections from stalling during GSS encryption negotiation on domain-joined Macs. Advanced Connection Settings now offers GSS encryption mode; the default disables GSS encryption for direct loopback connections without disabling Kerberos authentication or changing ordinary TLS settings. Fabric connections keep GSS encryption disabled and require TLS. ([#323](https://github.com/microsoft/vscode-pgsql/issues/323))
- SSH connections retain the database hostname for authentication and TLS certificate verification while routing traffic through the tunnel.
- Object Explorer retains an explicit error and retry action after a failed connection attempt.
- Dashboards opened while disconnected refresh after connecting from Object Explorer. Correct dashboard tab selection after loading Azure metadata, improve HorizonDB chart refresh recovery, and fix HorizonDB Sessions and Deadlocks chart selection.
- AI pipeline runs load when optional workflow metadata is unavailable. Failed run refreshes pause until **Retry runs** is selected, keeping previously loaded runs visible.
- **[Schema Migrations]** Setup instructions open correctly from refreshed reports and remain available when reopening a completed migration with matching setup artifacts. Object views follow repaired DDL files moved out of the drafts folder, and package-member comparisons match quoted and special-character names to the correct artifacts.
- **[Schema Migrations]** Oracle discovery includes stale objects without compilation errors while excluding Oracle-internal objects. Improve cross-schema dependency extraction, include sequences used by column defaults, preserve comments on views and materialized views, and extract evolved types only once.
- **[Schema Migrations]** Improve conversion of partitioned-table keys, event triggers, package-member calls, quoted view columns, and procedure output arguments. Repair validation rechecks affected dependent objects and keeps reports consistent with the DDL package.
- **[Schema Migrations]** Improve Windows handling of long per-object artifact paths and transient directory locks, and preserve existing report pages when a replacement cannot be published.

## [1.33.1] - 2026-10-29

### Added

- **Azure PostgreSQL maintenance** — View and change maintenance schedules for Azure Database for PostgreSQL flexible servers from the dashboard. Review upcoming events and history, configure a custom weekly window in UTC, and reschedule eligible events or apply them immediately with confirmation.
- **Azure HorizonDB cluster overview** — Explore compute pools and writer/reader node topology, high availability, parameter-group sync status, connection endpoints, and cluster metrics from the Horizon Cluster dashboard.
- **Native PostgreSQL backend (opt-in preview)** — Extend the preview to AI Pipelines and Workflows, including workflow and pipeline lists, details, and pipeline graphs, without waiting for the tools service. Enable it with `pgsql.enableNativeBackend`; the existing backend remains the default.
- **Azure connection shortcuts** — Open a saved Azure resource in Azure Portal, or a known PostgreSQL flexible server in Fabric Database Hub, directly from its connection context menu. Available for connected and disconnected profiles that retain the required resource metadata.
- **[Schema Migrations]** Generated setup scripts deploy from the per-object DDL package by default, with per-object deployment results on Bash and PowerShell. A legacy `deploy.sql` fallback remains available when the package cannot be used.

### Changed

- **Azure HorizonDB management** — Update cluster creation, browsing, and management to the latest API and resource model, with pool-based compute and settings, node topology, and separately discovered connection endpoints.
- **[Schema Migrations]** Scratch-database checks run automatically after selecting a database. A **Database checks** card shows server compatibility and PostgreSQL extension results, with **Check again**, extension details, and platform-specific setup guidance.

### Fixed

- Improve Fabric browsing and database creation with remembered account selections, more reliable refresh and connection selection, clearer empty-workspace guidance, and customizable saved connection names.
- Opening Connection String while the connection dialog is loading no longer leaves a blank view.
- Improve Schema Designer handling of quoted identifiers, schema filters, and empty diagrams.
- Improve dashboard reliability with corrected UTC time ranges, better layouts in narrow panels, and fixes for HorizonDB metric collection.
- Improve the native backend preview's recovery from connection loss, JSON export compatibility, and dashboard metric collection.
- **[Schema Migrations]** Improve Oracle package and routine conversion, preserve previously omitted source, and make dependency handling and deployment reports more accurate.
- **[Schema Migrations]** Oracle database links now produce manual-review setup templates with password placeholders, with improved handling of foreign-data-wrapper dependencies.

## [1.33.0] - 2026-10-19

### Added

- **Podman support** — Create local PostgreSQL containers with Docker or Podman. The wizard honors the Container Tools runtime settings and detects Podman when Docker is not installed. ([#76](https://github.com/microsoft/vscode-pgsql/issues/76))
- **SQL NULL highlighting** — Distinguish SQL NULL cells from literal text and empty values with theme-aware highlighting, enabled by default. Customize it with `pgsql.resultsGrid.highlightNullValues` and `pgsql.resultsGrid.nullValueBackgroundColor`; changes apply to existing results without rerunning a query. ([#190](https://github.com/microsoft/vscode-pgsql/issues/190))
- **Native PostgreSQL backend (opt-in preview)** — Extend the preview to Edit Data, Server Dashboard, and connection validation. With `pgsql.enableNativeBackend` enabled, Test Connection and Save & Connect no longer wait for the tools service to start. The existing backend remains the default; native mode does not support `sslcertmode=require`.
- **[Schema Migrations]** Review generated deployment SQL and withheld draft SQL separately in the migration's DDL package, with a manifest recording each object's conversion outcome.

### Changed

- **`@pgsql` chat participant deprecated** — The participant still works in this release, but is planned for removal in the next release. Use **Connect AI** on a database in the **Connections** tree to move to PostgreSQL MCP tools in Agent mode.
- **[Schema Migrations]** Choose Azure HorizonDB or Azure Database for PostgreSQL flexible server explicitly and validate the target before continuing. Azure HorizonDB is selected by default. Targets identified as neither supported Azure platform cannot continue. Extension guidance, setup instructions, and reports now follow the selected platform.

### Fixed

- Query results headers, tabs, and completion notifications identify the database used for that execution after switching databases. Existing results retain their original labels until the next execution. ([#162](https://github.com/microsoft/vscode-pgsql/issues/162))
- Editors warn when a saved connection's credentials change and let you reconnect with confirmation, preserving the editor's database and schema selection instead of silently replacing an active session. ([#162](https://github.com/microsoft/vscode-pgsql/issues/162))
- AI Pipelines and Workflows now show an error with **Retry** if they cannot check database support, instead of remaining on the loading screen. Workflows also fixes incorrect worker-not-ready messages and lets you recheck readiness without reopening the Workbench. ([#311](https://github.com/microsoft/vscode-pgsql/issues/311))
- **[Schema Migrations]** Oracle discovery connection timeouts show a dedicated message with **View logs**. Refresh retains the last successfully validated password when the Oracle connection identity is unchanged.
- **[Schema Migrations]** Compare DDL and Fix with Copilot find converted objects in both deployable and draft folders, including trigger counterparts. Package-member comparisons focus on the selected member.
- **[Schema Migrations]** Conversion Object Explorer uses the same target display names as the report while retaining fully qualified identities in tooltips. Report fallback documents open from both older and newer artifact layouts.
- **[Schema Migrations]** A failure rendering an optional report no longer fails an otherwise completed conversion.
- **[Schema Migrations]** Object-mapping CSV reports keep foreign keys with quoted, numbered names on separate rows instead of dropping them as duplicates.

## [1.32.1] - 2026-10-15

Stable hotfix.

This release brings the schema migration improvements from `1.31.3` to the stable channel.

### Added

- **[Schema Migrations]** Show **Reprocessing...** while conversion recovers objects from failed chunks.
- **[Schema Migrations]** Automatically select Oracle thick mode when a detected client can be loaded, or thin mode when no client is detected. Report configuration errors when a detected client cannot load or switching modes requires a restart.

### Fixed

- **[Schema Migrations]** Keep dashboard progress and available actions consistent, and correct dashboard alignment.
- **[Schema Migrations]** Count packages once, count objects affected by failed chunks, and reconcile conversion outcomes across reports and Object Explorer. Correct target names and package-member diffs.
- **[Schema Migrations]** Continue discovery when source metadata visibility is incomplete, and measure extraction coverage against the discovered scope.
- **[Schema Migrations]** Improve recovery from interrupted Oracle extraction and scratch-connection failures, and prevent unsafe restarts of finished conversion sessions.
- **[Schema Migrations]** Resolve overloaded package members by their source identities when generating the setup package.
- **[Schema Migrations]** Generate the setup package correctly when source package identities include scratch-schema prefixes.
- **[Schema Migrations]** Handle long artifact paths on Windows across extraction, conversion, recovery, and artifact publication.
- **[Schema Migrations]** Reduce post-conversion waiting and improve migration-project loading by limiting concurrent manifest reads.

## [1.31.3] - 2026-10-12

### Added

- **[Schema Migrations]** Show **Reprocessing...** while conversion recovers objects from failed chunks.
- **[Schema Migrations]** Automatically select Oracle thick mode when a detected client can be loaded, or thin mode when no client is detected. Report configuration errors when a detected client cannot load or switching modes requires a restart.

### Fixed

- **[Schema Migrations]** Keep dashboard progress and available actions consistent, and correct dashboard alignment.
- **[Schema Migrations]** Count packages once, count objects affected by failed chunks, and reconcile conversion outcomes across reports and Object Explorer. Correct target names and package-member diffs.
- **[Schema Migrations]** Continue discovery when source metadata visibility is incomplete, and measure extraction coverage against the discovered scope.
- **[Schema Migrations]** Improve recovery from interrupted Oracle extraction and scratch-connection failures, and prevent unsafe restarts of finished conversion sessions.
- **[Schema Migrations]** Resolve overloaded package members by their source identities when generating the setup package.
- **[Schema Migrations]** Reduce post-conversion waiting and improve migration-project loading by limiting concurrent manifest reads.

## [1.32.0] - 2026-10-05

Stable release.

This is the stable release of the features introduced in `1.31.*`. There are no changes since `1.31.2`, but `1.32.0` marks these features as stable for all users.

## [1.31.1 - 1.31.2] - 2026-09-30

### Added

- **Microsoft Fabric PostgreSQL** — Open the Fabric Database Hub without a feature switch. With the opt-in `pgsql.enableFabricBrowse` setting, browse and connect to Fabric PostgreSQL databases and create a database from VS Code.
- **Azure HorizonDB parameter groups** — View and manage server parameter groups from the HorizonDB management experience.
- **Native PostgreSQL backend (opt-in preview)** — Try native Object Explorer, query execution, parameters, result export, plans, Object Properties, and scripting by enabling `pgsql.enableNativeBackend`. The existing backend remains the default.
- **Database Agent issue controls** — Dismiss issues from the dashboard and review their dismissal details.
- **[Schema Migrations]** Discover Oracle source objects and dependent schemas before configuring the PostgreSQL target, with a support matrix and inventory linked to the migration project.
- **[Schema Migrations]** Generate a post-conversion setup package and link its instructions from the run report.
- **[Schema Migrations]** Review a report-backed conversion summary and Object Explorer inventory, including per-object conversion outcomes, and use the improved Refix flow.
- **[Schema Migrations]** Convert directly into target schemas rather than requiring intermediate schemas.

### Fixed

- Opening Query History from the Command Palette after a VS Code reload no longer crashes when query history contains entries. ([#305](https://github.com/microsoft/vscode-pgsql/issues/305))
- Saved connection credentials are retained when connecting to an existing profile from a SQL file. ([#280](https://github.com/microsoft/vscode-pgsql/issues/280))
- Azure Browse no longer repeatedly retries a failed database list request.
- Editing a table no longer loses focus unexpectedly when switching away from its webview.
- **[Schema Migrations]** Discover and conversion reports use consistent Oracle object names and include every PostgreSQL object produced by conversion.
- **[Schema Migrations]** Conversion validation now checks only the relevant target schemas rather than unrelated schemas.
- **[Schema Migrations]** Parallel conversion no longer stalls on `sys_refcursor` catalog locks.

## [1.30.1] - 2026-09-03

### Fixed

- Restored interactive Microsoft Entra sign-in for affected users who encountered a blank browser page and error 70007 when adding or reauthenticating an account. ([#303](https://github.com/microsoft/vscode-pgsql/issues/303))

## [1.30.0] - 2026-08-31

Stable release.

This is the stable release of the features introduced in `1.29.*`. There are no changes since `1.29.1`, but `1.30.0` marks these features as stable for all users.

## [1.29.0 - 1.29.1] - 2026-08-27

### Added

- **Elastic Cluster support** — Elastic clusters in Azure Database for PostgreSQL flexible server now have a dedicated management dashboard for connection endpoints and worker-node topology, Azure Monitor CPU and disk metrics, table distribution, shard placement and skew analysis, colocation groups, and reviewable SQL for table and shard operations. Object Explorer also identifies clusters with distinct connected and disconnected icons and highlights distribution-key columns, while Server Logs points to supported diagnostic alternatives when downloads are unavailable.
- **Azure HorizonDB metrics** — Explore Azure Monitor-backed health and performance metrics, active sessions and wait activity, server details, and Query Store readiness guidance from the Server Dashboard.
- **Customizable Performance Dashboard views** — Choose which charts, metric cards, tables, and trees appear on each dashboard tab, with selections saved independently for each connection.
- **[Schema Migrations]** Review conversion work with a consistent Converted or Not-Converted status and `CVT-NNN` messages that explain the outcome and recommended action. The Grouped and Tasks tabs show the same Action Item population, keep package members together, and show full error details.
- **[Schema Migrations]** Surface customer obligations as Action Items, including autonomous transactions, database links, required extensions, and non-functional bodies.
- **[Schema Migrations]** Add a customer object-mapping summary and cleaner conversion reports.
- **[Schema Migrations]** Diagnose compile-barrier failures so dependency and compile findings are visible and actionable.
- **[Schema Migrations]** Automatically recover failed conversion chunks when a later pass can salvage already-converted records.

### Fixed

- Query Plan Visualizer Buffer Hits now show exclusive/self values when **Self** is selected, and cumulative values for **Total**. ([#292](https://github.com/microsoft/vscode-pgsql/issues/292))
- Azure Browse uses the server's real fully qualified domain name instead of synthesizing `*.postgres.database.azure.com`, so regional and custom Flexible Server endpoints can connect.
- Azure Dashboard metadata discovery now validates Flexible Servers by ARM resource identity, so custom/regional hostnames still get Azure management features.
- Unresolved Azure browse endpoints are no longer turned into guessed hostnames.
- Concurrent Azure management operations now share an in-flight token request, preventing overlapping refreshes from leaving dashboard or Server Logs features stuck loading.
- Oracle schema discovery in a migration project now reports the connection error instead of spinning on **Loading...** forever.
- **[Schema Migrations]** Conversion completion and conversion success are now distinct, while reports consistently identify incomplete or missing artifacts, never-attempted objects, widened conversion scope, empty fallback output, and package-member outcomes.
- **[Schema Migrations]** Reject converted DDL that would execute nothing, and stop shipping broken identifiers or unparseable PL/pgSQL bodies.
- **[Schema Migrations]** Preserve Oracle database-link atomicity instead of silently dropping those guarantees.
- **[Schema Migrations]** A transient failure converting one package member no longer aborts the whole package.
- **[Schema Migrations]** Deploy preparation now enforces roster coverage and can salvage converted records from failed chunks.
- **[Schema Migrations]** `pg_cron` is no longer treated as a generally required target-database extension or used to block jobs conversion.
- **[Schema Migrations]** Conversion no longer fails solely because `plpgsql_check` is unavailable; reports identify when dependency validation was relaxed.
- **[Schema Migrations]** Conversion is more reliable across Windows client configuration, resumed runs, dropped connections, deadlines, failed savepoint rollbacks, large decomposed packages, and Oracle `GOTO` transformations.
- **[Schema Migrations]** Primary-key conversion now handles `ALTER TABLE IF EXISTS` without generating redundant primary-key work.

## [1.28.0] - 2026-07-30

Stable release.

This is the stable release of the features introduced in `1.27.*`.

## [1.27.0 - 1.27.2] - 2026-07-15

### Added

- **Database Backup (Preview)** — Choose **Backup...** from a server or database in Object Explorer to create a `pg_dump` backup. Configure the output format, schema/data scope, object filters, compression, parallel jobs, and advanced options, then monitor or cancel the backup from VS Code. ([#257](https://github.com/microsoft/vscode-pgsql/issues/257))
- **Database Restore (Preview)** — Choose **Restore...** from a server or database in Object Explorer to restore from a backup file. Pick a target database and restore mode (full, schema-only, or data-only), preview the generated command, and watch live progress with the option to cancel. ([#257](https://github.com/microsoft/vscode-pgsql/issues/257))
- **Get Started page** — After saving a new connection, a Get Started tab points you at your likely next step: open a new query, view the performance dashboard, browse features, or start an AI chat scoped to the selected database. Reopen it any time from Object Explorer, or turn the automatic prompt off from the page itself.
- **Azure Database for PostgreSQL Elastic Clusters** — Provision Elastic Cluster (Citus) deployments with a configurable node count. Object Explorer now identifies distributed, reference, local, and distributed-schema tables with distinct icons and labels.
- **[Schema Migrations]** - Convert Oracle object types (`TYPE` and `TYPE BODY`) to PostgreSQL.
- **[Schema Migrations]** - Use plpgsql_check extension for better conversion of programmable objects.
- **[Schema Migrations]** - Use Azure HorizonDB as target.

### Fixed

- Azure metadata requests now work correctly in the packaged extension, so Azure sign-in and resource browsing behave the same as in development builds.
- Edit Data now defaults to stable key-column ordering when no explicit sort is selected.
- Expired Microsoft Entra tokens no longer start duplicate reconnects or cause stuck connection progress, broad pool-timeout warnings, and Object Explorer disconnects during metadata refresh.
- [Schema Migrations] - Support conversion for wrapped Oracle objects, hierarchical queries.
- [Schema Migrations] - Package performance optimization, handle large packages.
- [Schema Migrations] - Fixes for better conversion of dblinks, views, materialized views & ref constraints.
- [Schema Migrations] - Generate deterministic schema-qualified `CREATE TABLE` statements and correctly link sequence ownership, including for trigger-emulated identity columns.
- [Schema Migrations] - More reliable conversion of large packages, and more accurate package-member counts in conversion reports.

## [1.26.0] - 2026-07-01

Stable release.

This is the stable release of the features introduced in `1.25.*`. There are no changes since `1.25.2`, but `1.26.0` marks these features as stable for all users.

## [1.25.0 - 1.25.2] - 2026-06-26

### Added

- **Edit Data** — Edit table rows directly in an editable grid: run the **Edit Data** command from a table’s context menu in Object Explorer, then change cell values, add and delete rows, and save changes back to the database without writing UPDATE/INSERT/DELETE statements by hand. ([#139](https://github.com/microsoft/vscode-pgsql/issues/139))
- **Query Placeholders with Parameter Binding** — Run parameterized queries with typed placeholders and bound parameter values, integrated with the Query Plan Visualizer and an opt-in consent prompt for saving query history. ([#117](https://github.com/microsoft/vscode-pgsql/issues/117))
- **Activity Log in Server Management** — A new Activity Log pane in the server dashboard surfaces Azure control-plane operations for your server directly inside the extension.

### Fixed

- The query results tab now stays where you put it: re-running a query no longer forces the results pane back to the right of the editor, preserving a user-repositioned layout. ([#266](https://github.com/microsoft/vscode-pgsql/issues/266))
- The Schema Designer header colors now meet WCAG AA contrast requirements. ([#269](https://github.com/microsoft/vscode-pgsql/issues/269))
- The connection dialog no longer gets stuck in a stale-selection loop when browsing Azure resources.
- Oracle-to-PostgreSQL migration projects now use the correct settings paths for multi-schema conversions.
- Viewing a database schema no longer crashes when the server has `standard_conforming_strings` turned off. ([#267](https://github.com/microsoft/vscode-pgsql/issues/267))
- [Schema Migrations] - Enable Object conversion that were marked as failed previously because of dependency on objects planned for future conversion and yet not converted.
- [Schema Migrations] - Deploy.sql run issues related to ordering of converted objects. Objects are now stored in order so that deploy.sql run does not throw an error and fallback objects are recovered as successful, if they are compilable post conversion.
- [Schema Migrations] - Consistent quoting of mixed-case relations and identifiers, pin session NLS formats so extracted DDL is deterministic regardless of server locale.
- [Schema Migrations] - Hardens conversion when the LLM returns malformed or empty DDLs during conversion, clamps out-of-range Oracle sequence/identity bounds
- [Schema Migrations] - Fix converson for JSON, REF CURSOR types & recover real object type for mis-typed relation dependencies.
- [Schema Migrations] - Convert wrapped Oracle objects to correct compilable declaration.


## [1.24.0] - 2026-06-01

Stable release.

This is the stable release of the features introduced in `1.23.*`. There are no changes since `1.23.6`, but `1.24.0` marks these features as stable for all users.

## [1.23.0 - 1.23.6] - 2026-05-26

### Added

- **AWS RDS IAM Authentication** — Connect to Amazon RDS and Aurora PostgreSQL databases using AWS RDS IAM credentials, with AWS profile and region support plus automatic credential refresh before signed tokens expire. ([#211](https://github.com/microsoft/vscode-pgsql/issues/211), [#219](https://github.com/microsoft/vscode-pgsql/issues/219))
- **Visualize Durable Workflows and AI Pipelines** - (Preview) Support run and definition visualizations for `pg_durable` and `azure_ai.pipelines` created workflows. See the steps, failures, and timings.
- **Horizon DB Network Settings** — Open Horizon DB network configuration from the server dashboard to manage firewall access from within the extension.
- **HorizonDB Azure browse and metadata support** — Browse HorizonDB clusters from the Azure connection flow. Allow fetching Azure metadata for manually entered HorizonDB hosts so dashboard Azure-management features recognize those connections.
- **Agent Mode Database Tools** — The bundled tools service now exposes additional DBAgent MCP tools through the PostgreSQL MCP server, giving AI assistants richer database-analysis and instruction-management capabilities.
- **[Schema Migrations]** — The migration setup experience now includes GA-ready UI updates, Azure Database for PostgreSQL scratch database wording, Microsoft Foundry model configuration labels, and restored enhanced-conversion engine controls.
- **[Schema Migrations]** — The scratch database step can verify recommended Azure Database for PostgreSQL extensions and show any missing extensions inline before schema conversion starts.

### Changed

- Removed AI Model Management interface from HorizonDB provisioning. Will re-enable when it enters Public Preview stage.

### Fixed

- The integrated `psql` terminal command now works when PostgreSQL reports a two-part server version such as `18.3`, instead of failing with an `Invalid Version` error.
- Deep Object Explorer refresh now recovers after dropped schemas and deleted objects instead of leaving stale nodes or failing during refresh. ([#250](https://github.com/microsoft/vscode-pgsql/issues/250))
- The server dashboard now probes `pg_stat_statements` correctly on autocommit connections, avoiding false warnings that the extension could not query an installed extension. ([#259](https://github.com/microsoft/vscode-pgsql/issues/259))
- Connection timeout failures now show clearer, consistent guidance across the connection dialog, Object Explorer, and post-connect notifications.
- Horizon DB creation failures now distinguish total deployment failures from partial follow-up failures, with raw Azure deployment details available for troubleshooting.
- Dashboard AI actions now use the correct Copilot or AI wording and launch chat correctly in Cursor.
- Saved Query History entries can now execute after the original query editor has been closed.
- Server-management actions are now gated by Azure PostgreSQL platform so unsupported management surfaces are not shown for the wrong server type.
- **[Schema Migrations]** — Oracle to Azure Database for PostgreSQL migration tooling is now generally available.
- **[Schema Migrations]** — Refined project layout, provides easier understanding and navigation
- **[Schema Migrations]** — Improvements in object conversion quality and more detailed reporting.
- **[Schema Migrations]** Scratch database extension verification now handles databases where none of the recommended extensions are installed, and changing the PostgreSQL connection no longer triggers stale verification against the previous database.
- **[Schema Migrations]** Review task pending badges and focus indicators now meet accessibility contrast requirements.

## [1.22.0] - 2026-05-08

Stable release.

This is the stable release of the features introduced in `1.21.*`. There are no changes since `1.21.2`, but `1.22.0` marks these features as stable for all users.

## [1.21.0, 1.21.1, 1.21.2] - 2026-05-05

### Added

- **Performance Dashboard** — Investigate database performance from the Server Dashboard with DB load charts, query activity, wait-event analysis, session health, blocking chains, shared time controls, and Azure-aware metrics.
- **Object Properties** — Inspect DDL and security details, including grants and row-level security policies, across all database object types from Object Explorer.
- **Schema-Aware "New Query"** — Right-click a schema in Object Explorer to open a new query with the appropriate `search_path` already set, so unqualified object references resolve inside that schema without manual setup.
([#238](https://github.com/microsoft/vscode-pgsql/issues/238))
- **PostgreSQL Query Plan Node Icons** — The Query Plan Visualizer now uses PostgreSQL-specific node-type icons across all views (graph, icicle, table, and source) so scan, join, and aggregate nodes are easier to identify at a glance.
- **Editor Coordination with the MSSQL Extension** — When both the PostgreSQL and MSSQL extensions are installed, editor ownership is now negotiated between the two, reducing duplicate toolbar actions and conflicting query execution behavior in shared editors.
([#20](https://github.com/microsoft/vscode-pgsql/issues/20), [#67](https://github.com/microsoft/vscode-pgsql/issues/67), [#118](https://github.com/microsoft/vscode-pgsql/issues/118), [#147](https://github.com/microsoft/vscode-pgsql/issues/147))
- **IntelliSense Respects `search_path`** — Completions now honor the `search_path` supplied in connection options, so unqualified names suggest objects from the expected schemas first.
- **Horizon AI Model Management** — Enable AI Model Management when creating Horizon DB resources.
- **[Schema Migrations]** — New enhanced conversion engine offering better DDL conversions at lesser cost & lesser time.
- **[Schema Migrations]** — Dynamic adaptability of conversion speed based on LLM model TPM quota.
- **[Schema Migrations]** — Condensed view of post-conversion "Review tasks" using grouping & categorization to reduce manual effort.

### Changed

- The `@pgsql` chat participant is no longer automatically prompted by product entry points and is planned for future deprecation in favor of Agent Mode and MCP tools.

### Fixed

- Object scripting for partitioned tables now emits the correct `PARTITION BY` clause and partition definitions instead of falling back to the default storage form. ([#27](https://github.com/microsoft/vscode-pgsql/issues/27))
- `Script as Create` now includes generated column definitions such as `GENERATED ALWAYS AS (...) STORED`. ([#248](https://github.com/microsoft/vscode-pgsql/issues/248))
- Deep refresh now recovers when the selected Object Explorer item has already been deleted, instead of failing with an index error. ([#250](https://github.com/microsoft/vscode-pgsql/issues/250))
- Query execution now works for SQL files whose paths contain spaces, percent signs, brackets, backticks, or encoded path segments.
- Fixed a hang during Docker container creation caused by a task-wrapper race condition. ([#252](https://github.com/microsoft/vscode-pgsql/issues/252))

## [1.20.1] - 2026-05-05

### Fixed

- "Analyze with Copilot" from Dashboard Metrics now passes the correct context to the tool, resolving errors that previously occurred during execution.

## [1.20.0] - 2026-03-31

Stable release.

This is the stable release of the features introduced in `1.19.0`. There are no changes since `1.19.0`, but `1.20.0` marks these features as stable for all users.

## [1.19.0, 1.19.1] - 2026-03-27

### Added

- **Azure HorizonDB Provisioning** — Create and configure Azure HorizonDB clusters directly from the extension, without switching to the Azure Portal. HorizonDB is currently in Private Preview, learn more [here](https://azure.microsoft.com/en-us/products/horizondb).
- **Server Restore / Clone** — Restore or clone Azure Database for PostgreSQL Flexible Server instances directly from the server dashboard. Choose a full backup or a specific point-in-time to recover from, and spin up a new server without leaving VS Code.
- **Improved Object Explorer Refresh** — Refreshing a node now reliably picks up all additions and removals throughout its entire subtree, so new database objects appear and deleted ones disappear without needing to disconnect and reconnect. ([#64](https://github.com/microsoft/vscode-pgsql/issues/64), [#152](https://github.com/microsoft/vscode-pgsql/issues/152), [#199](https://github.com/microsoft/vscode-pgsql/issues/199))
- **Multi-Source Connection Settings** — Connection profiles can now be saved to your user settings, workspace, or folder. Save a profile to your workspace settings to check it into source control alongside your code — giving every team member the right database connections whenever they open the project. A scope selector makes it clear where each new profile will be saved, and duplicate profiles across scopes are automatically removed. ([#191](https://github.com/microsoft/vscode-pgsql/issues/191), [#133](https://github.com/microsoft/vscode-pgsql/issues/133), [#221](https://github.com/microsoft/vscode-pgsql/issues/221))
- **Apache AGE Graph Visualization Improvements** — Improved layout, controls, and usability of the Apache AGE graph visualization panel.
- **Copilot SQL Auto-Attach** — Added an auto-attach setting to automatically attach SQL context to Copilot conversations. Improved modal prompt and tool guidance for SQL attach workflows. ([#233](https://github.com/microsoft/vscode-pgsql/issues/233))
- **Smarter Query Plan Copilot Recommendations** — Copilot analysis of query plans now uses a verification protocol for more reliable and actionable optimization suggestions. ([#234](https://github.com/microsoft/vscode-pgsql/issues/234))
- **Static Query Plan Summarization** — Query plans can now include static summarization to surface high-level plan characteristics without a full Copilot analysis.
- [Schema Migrations] Support for Microsoft Entra Authentication for Azure OpenAI Endpoint.

### Fixed

- `DROP FUNCTION` script generation produced malformed SQL in some cases ([#236](https://github.com/microsoft/vscode-pgsql/issues/236))
- Foreign tables did not appear in IntelliSense completions ([#197](https://github.com/microsoft/vscode-pgsql/issues/197))
- "Script as Create" on a materialized view always generated the DDL for the first materialized view in the schema, regardless of which object was selected ([#237](https://github.com/microsoft/vscode-pgsql/issues/237))
- `START TRANSACTION` was executed incorrectly, causing unexpected transaction state ([#229](https://github.com/microsoft/vscode-pgsql/issues/229))
- DDL generation for objects using built-in trigger functions (e.g. `tsvector_update_trigger`) produced unquoted arguments ([#227](https://github.com/microsoft/vscode-pgsql/issues/227))
- Exporting query results as JSON double-encoded JSON/JSONB column values ([#235](https://github.com/microsoft/vscode-pgsql/issues/235))
- "Enable richer experiences" command was missing from the Command Palette; disambiguated palette labels for related commands ([#232](https://github.com/microsoft/vscode-pgsql/issues/232))
- `pgsql_query_plan` MCP tool `filterType` parameter was not correctly applied in some cases ([233](https://github.com/microsoft/vscode-pgsql/issues/233))
- Connecting via a SQL file before opening the PostgreSQL panel could leave Object Explorer showing only the active server; saved connections are now correctly restored in this path ([#242](https://github.com/microsoft/vscode-pgsql/issues/242))
- Schema visualizer legend now uses less vertical screen space


## [1.18.1, 1.18.2] - 2026-03-15

### Fixed

- [Schema Migrations] Hotfix patches addressing schema migration issues

## [1.18.0] - 2026-02-27

Stable release.

This is the stable release of the features introduced in `1.17.0`. There are no changes since `1.17.0`, but `1.18.0` marks these features as stable for all users.

## [1.17.0] - 2026-02-26

### Added

- **Query Plan Visualization** Explore PostgreSQL EXPLAIN output in four synchronized views: an interactive node graph, icicle chart, sortable table, and raw source. Color-coded severity groups expose performance bottlenecks at a glance, and GitHub Copilot integration provides AI-assisted analysis and optimization suggestions. Launch from the query editor toolbar, the Query Results panel, or the Command Palette. ([read more](README.md#query-plan-visualization))
- **Object Explorer Search** Find database objects by name without expanding the Object Explorer tree. Search across connections, databases, and schemas; filter by object type (tables, views, functions, sequences, and more) or schema name; and click any result to navigate directly to it in the tree. ([read more](README.md#object-explorer-search))
- **Graph Visualization** Apache AGE graph query results are automatically detected and rendered as an interactive node-edge graph directly in the results pane, with per-node callouts, zoom and pan controls, export support, and theme-aware styling. ([read more](README.md#apache-age-graph-visualization))
- **MCP Server** — The extension registers a Model Context Protocol (MCP) server with VS Code, enabling AI assistants to discover and interact with your PostgreSQL databases through a standardized tool interface.
- **Azure Backup Management** — List, create, and delete on-demand backups and configure retention periods for Azure Database for PostgreSQL Flexible Servers directly from VS Code, without switching to the Azure Portal.
- **Azure Server Logs** — Configure log capture settings, set retention periods, and download server and upgrade logs directly from the Server Dashboard for Azure Database for PostgreSQL Flexible Servers.
- [Schema Migrations] Migration service version updated to 2.0.0
- [Schema Migrations] Migration engine now supports GPT5.2 model
- [Schema Migrations] Timeout thresholds for agent conversation and OpenAPI connection
- [Schema Migrations] Object-level conversion now uses JSON-based chunking for more reliable handling of large schemas and cyclic table dependencies.

### Breaking Changes

- The `pgsql_list_servers` Language Model Tool (LMT) has been renamed to `pgsql_list_connection_profiles` to align with the MCP tool name used in templated prompts. Any custom prompts or integrations referencing the old `pgsql_list_servers` tool name must be updated.

### Fixed

- Server parameters multi-select dropdowns now correctly display and match selected values, including case-insensitive comparison against server-returned values
- Docker container creation now validates that a password is provided before starting the container, preventing post-start connection failures
- IntelliSense completions no longer fail to refresh for partitioned tables
- JSON Schema `$ref` resolution warning no longer appears when opening JSON files ([#223](https://github.com/microsoft/vscode-pgsql/issues/223))
- Tool-initiated transactions are rolled back automatically on failure, eliminating the need to manually issue ROLLBACK after a query error ([#166](https://github.com/microsoft/vscode-pgsql/issues/166))

## [1.16.0] - 2026-01-30

Stable release.

This is the stable release of the features introduced in `1.15.0`. There are no changes since `1.15.0`, but `1.16.0` marks these features as stable for all users.

## [1.15.0] - 2026-01-27

### Added

- The extension is now available on Windows 11 ARM64 devices under Prism emulation ([#82](https://github.com/microsoft/vscode-pgsql/issues/82))
- Create new Azure Database for PostgreSQL Flexible Server instances directly from the extension
- Manage Azure Database for PostgreSQL Flexible Server firewall rules, server parameters, and server states directly from the extension
- **Schema filtering** for schema visualization: select specific schemas to include or exclude when visualizing database schemas, accessible from Object Explorer nodes or directly in the visualization tool ([#49](https://github.com/microsoft/vscode-pgsql/issues/49))
- SSL connections now support custom file and "system" `sslrootcert` values, pairing "system" selections with `verify-full` sslmode
- UI elements in Object Explorer and Query Editor will indicate when an active connection is lost
- [Schema Migrations] Additional localization language entries
- [Schema Migrations] Support for Oracle Thick Client Connection
- [Schema Migrations] Best Effort conversion when primary conversion reaches messages limit
- [Schema Migrations] Handle cyclic dependencies in schema objects
- [Schema Migrations] Display success metrics for programmable/non-programmable objects

### Fixed

- Closing query editors returns underlying database connections to the pool for reuse instead of exhausting available connections ([#178](https://github.com/microsoft/vscode-pgsql/issues/178))
- Table results filter panel layout, sizing, and behavior improvements to prevent clipping and improve usability across different panel sizes ([#189](https://github.com/microsoft/vscode-pgsql/issues/189))
- [Schema Migrations] Correctly handle sequence dependencies extraction
- [Schema Migrations] Topological sorting fix in chunking logic to handle cyclic dependencies
- [Schema Migrations] Fix conversion % displayed in report for chunk failures
- [Schema Migrations] Fix connection to Oracle DB using Service ID
- [Schema Migrations] Convert unique indexes as is and not as primary index

## [1.14.0] - 2025-12-17

Stable release.

This is the stable release of the features introduced in `1.13.*`. There are no changes since `1.13.0`, but `1.14.0` marks these features as stable for all users.

## [1.13.0] - 2025-12-15

### Added

- Improved accessibility for Metrics Dashboard with keyboard navigation support for data points and legend controls
- Schema migrations handle appropriate naming of constrains in the coverted DDL statements
- Schema migrations handle conversion of partitions for Oracle to PostgreSQL

### Fixed

- Entra ID authentication now supports Personal Microsoft Accounts (MSA) in addition to work/school accounts ([#183](https://github.com/microsoft/vscode-pgsql/issues/183))
- Connection profiles with duplicate server names, database, and credentials can now be saved, enabling more SSH tunneling and jump host scenarios ([#48](https://github.com/microsoft/vscode-pgsql/issues/48), [#175](https://github.com/microsoft/vscode-pgsql/issues/175))
- Schema migration correctly handle trigger dependencies which caused extraction failures on some schemas

### Changed

- Additional localization language updates

## [1.12.1] - 2025-12-02

### Fixed

- Use new Copilot Chat extension to register @pgsql chat participant, restores "Chat with database" functionality ([#193](https://github.com/microsoft/vscode-pgsql/issues/193))

## [1.12.0] - 2025-11-14

Stable release.

This is the stable release of the features introduced in `1.11.*`. There are no changes since `1.11.4`, but `1.12.0` marks these features as stable for all users.

**Notably, this release makes the Oracle to Azure Database for PostgreSQL migration tooling available for all users in Preview.** This AI-powered feature helps you migrate Oracle database schemas and application code to PostgreSQL. [Learn more](README.md#oracle-to-azure-database-for-postgresql-schema-and-application-conversion-preview).

## [1.11.4] - 2025-11-12

### Added

- [Preview] Oracle to Azure Database for PostgreSQL schema and application conversion ([read more](README.md#oracle-to-azure-database-for-postgresql-schema-and-application-conversion-preview))

### Changed

- macOS arm64 builds no longer require Rosetta 2 emulation

### Fixed

- Prevent corrupt Entra accounts from being saved in connection profiles ([[#164](https://github.com/microsoft/vscode-pgsql/issues/164)])

## [1.11.2, 1.11.3] - 2025-11-06

### Fixed

- Database schema names beginning with `pg` are no longer listed under the "System Schemas" path in Object Explorer

### Changed

- Feedback prompts are not shown when VS Code setting `telemetry.feedback.enabled` is set to `false`

### Added

- Experimental support for Start/Stop/Restart server operations on Azure Database for PostgreSQL Flexible Servers (`pgsql.azureServer.preview.enabled` setting)

## [1.11.0] - 2025-10-16

### Changed

- The extension now includes all platform-specific dependencies and is published per supported platform; no post-install downloads are required. Installs should work for network-restricted environments.
- Updates to improve accessibility and language localization

## [1.10.0] - 2025-10-02

Stable release.

This is the stable release of the features introduced in `1.9.*`. There are no changes since `1.9.1`, but `1.10.0` marks these features as stable for all users.

## [1.9.1] - 2025-10-01

### Fixed

- Stabilize memory consumption in long-running dashboard sessions
- Metric chart x-axis now trims to available data range after user machine sleep or network interruptions
- System metrics normalize rate calculations after user machine wakes from sleep
- Handle Azure API failures during metrics polling

## [1.9.0] - 2025-09-24

### Added

- **Server dashboard** offering high-level metadata plus real-time and historical performance metrics for PostgreSQL servers, providing visibility into server health and workload patterns (historical data available for Azure Database for PostgreSQL Flexible Server). [See more details here](https://aka.ms/pgsql-metrics-feedback).
- **GitHub Copilot Chat integration** for server performance metrics: use natural language to inspect trends, identify bottlenecks, and generate diagnostic SQL.
- Keybinding for "Run Current Statement" in the Query Editor (default: `Ctrl+Shift+Enter`) executes the statement under the cursor without requiring a selection ([#121](https://github.com/microsoft/vscode-pgsql/issues/121), [#103](https://github.com/microsoft/vscode-pgsql/issues/103))
- Dragging an Object Explorer entity into an editor now inserts a correctly double-quoted identifier ([#126](https://github.com/microsoft/vscode-pgsql/issues/126))
- Allow database connections via socket file paths ([#34](https://github.com/microsoft/vscode-pgsql/issues/34))

### Fixed

- Client tools dependency installation is now atomic to prevent partial or corrupted installs ([#144](https://github.com/microsoft/vscode-pgsql/issues/144), [#138](https://github.com/microsoft/vscode-pgsql/issues/138), [#128](https://github.com/microsoft/vscode-pgsql/issues/128))
- "Explain Analyze" toolbar toggle now preserves its correct state for both saved and unsaved SQL files ([#145](https://github.com/microsoft/vscode-pgsql/issues/145))
- Integrated `psql` shell now supports custom binary paths containing spaces on Windows ([#148](https://github.com/microsoft/vscode-pgsql/issues/148))
- Entra auth tokens regenerate when the selected Entra account or tenant changes in the connection dialog
- Removed inadvertent logging of sensitive information in extension logs ([#102](https://github.com/microsoft/vscode-pgsql/issues/102))
- Correct datatype mapping for `oid` values exceeding the Python signed integer limit ([#129](https://github.com/microsoft/vscode-pgsql/issues/129))

### Changed

- Improved connection retry logic and resilience during long-running sessions and transient network interruptions
- Removed deprecated or unused dependencies and upgraded remaining packages

## [1.8.0] - 2025-08-04

Stable release.

This is the stable release of the features introduced in `1.7.*`. There are no changes since `1.7.1`, but `1.8.0` marks these features as stable for all users.

## [1.7.1] - 2025-07-23

### Added

- SSH connection configuration includes ssh-agent support for private key authentication ([#123](https://github.com/microsoft/vscode-pgsql/issues/123))

## [1.7.0] - 2025-07-23

_Pre-release version_

### Added

- SSH connection parameters can now be configured in the Advanced section of the connection dialog. The extension will create an SSH tunnel using the provided credentials, enabling database connections to private networks ([#54](https://github.com/microsoft/vscode-pgsql/issues/54))
- Explicit option for "No Password" authentication type to reduce confusion between missing and intentionally omitted passwords.


### Fixed

- Selecting Entra Authentication type in the Connection String dialog for new connections does not populate default Entra Username or Tenant
- "Script as ..." command on an Object Explorer node with an expired Entra token fails instead of refreshing the token
- New connection attempts that used an incorrect Entra token (from a wrong Entra ID or tenant selection in the UI) will fail even after correcting the settings 
- Connection attempts that fail without error messages are treated as successful by the Object Explorer, but still results in a failed session 
- Unicode characters were incorrectly escaped when embedded in a PostgreSQL array type ([#70](https://github.com/microsoft/vscode-pgsql/issues/70))
- PostgreSQL array values were serialized and displayed as JSON arrays instead of PostgreSQL syntax ([#70](https://github.com/microsoft/vscode-pgsql/issues/70))

### Changed

- When using "Connect with VS Code" from Azure Portal, if the profile already exists, the existing profile dialog opens instead of creating a duplicate. Clicking Connect will now automatically connect using the existing profile. ([#79](https://github.com/microsoft/vscode-pgsql/issues/79), [#38](https://github.com/microsoft/vscode-pgsql/issues/38))


## [1.6.0] - 2025-06-30

Stable release.

This is the stable release of the features introduced in 1.5.0. There are no changes since 1.5.0, but 1.6.0 marks these features as stable for all users.

## [1.5.0] - 2025-06-19

_Pre-release version_

### Added

- Support for selecting Entra Tenant when using Entra ID authentication for PostgreSQL connections ([#17](https://github.com/microsoft/vscode-pgsql/issues/17))
- Support for providing a custom user name or Security Group name when using Entra ID authentication for PostgreSQL connections ([#30](https://github.com/microsoft/vscode-pgsql/issues/30))
- Improved process and thread management for the PostgreSQL Tools Service, including better handling of service restarts and process terminations
- Validate file integrity when downloading PostgreSQL Tools Service archive
- Support for Docker `platform` argument when using custom images for new Docker PostgreSQL creation. This is required for ARM64 architecture support on some images like PostGIS.
- Improved documentation for supported platforms and architectures in the README

### Fixed

- IntelliSense stops working after saving SQL file, or when opening a saved SQL file ([#68](https://github.com/microsoft/vscode-pgsql/issues/68))
- PostgreSQL connection string parsing errors, including issues with underscore characters and connection strings without passwords ([#69](https://github.com/microsoft/vscode-pgsql/issues/69))
- Entra ID token fetching issues and account validation scenarios
- Extension startup crashes caused by invalid or corrupted connection profiles (now validated and ignored on startup)

### Changed

- @pgsql Copilot Chat participant is enabled by default. If GH Copilot Chat is installed, it can be used for chat interactions with your PostgreSQL databases. ([#58](https://github.com/microsoft/vscode-pgsql/issues/58), [#66](https://github.com/microsoft/vscode-pgsql/issues/66))
- Improved layout of command buttons in Query History window

## [1.4.2] - 2025-05-28

### Changed

- Update extension license terms

### Fixed

- Download and extraction errors when installing pgsql tools service archive ([#56](https://github.com/microsoft/vscode-pgsql/issues/56), [#39](https://github.com/microsoft/vscode-pgsql/issues/39), [#13](https://github.com/microsoft/vscode-pgsql/issues/13s))

## [1.4.1] - 2025-05-15

### Fixed

- Broken relative links in bundled README

## [1.3.1] - 2025-05-15

_Pre-release version_

### Fixed

- Update extension metadata for rendering in VS Code Marketplace

## [1.3.0] - 2025-05-14

_Public preview release._

### Added

- Migrate previous `ms-ossdata.vscode-postgresql` extension settings to the new settings on startup

### Fixed

- Handle cases of unexpected EOF streams in the PostgreSQL Tools Service

## [1.2.0] - 2025-05-08

_Initial release to Marketplace for testing public preview._
