# RepoVault 

I'm building an application as a Firefox browser extension (+linux daemon) that can help me organize the repositories and datasets I clone from GitHub, Codeberg, and GitLab, view git repository stats, and sync them at a periodic interval or when I schedule that.

---

*The following is GPT5 output, feel free to skip.*

---

## Overview & Goals

**What & Why (for stakeholders aka me):**
Individuals with many local git repositories and associated datasets need a single place to **catalog, organize, monitor health/stats, and keep them in sync** with remotes (GitHub, GitLab, Codeberg). The **Firefox extension** provides a lightweight UI for browsing/organizing and scheduling syncs. An **optional Linux background component** (daemon) can run scheduled syncs and scans reliably when the browser is closed.

**Primary value:**

* Reduce repo sprawl and “lost clones”
* Provide visibility into repo freshness, size, health, and activity
* Automate syncs on a schedule or ad-hoc
* Keep datasets paired with their repos and findable

**Out of scope (for this feature):**

* Source-code editing
* CI/CD configuration
* Cloud backups beyond git remotes 

---

## User Scenarios & Testing *(mandatory)*

### Primary User Story

As a developer with many local repos and datasets, I want to **see all local clones in one catalog**, tag and group them, **view key stats** (age, size, LFS usage, recent activity, divergence), and **schedule or trigger syncs** so that everything is up to date without manual `git fetch/pull` rituals.

### Acceptance Scenarios

1. **Discovery & Cataloging**

   * **Given** a user points the system at one or more local root directories
   * **When** the system scans for git repositories and known dataset folders
   * **Then** the UI shows a catalog of discovered repos/datasets with origin info, size, last fetch/pull time, and status badges (clean/dirty/diverged)

2. **Organization**

   * **Given** a catalog is present
   * **When** the user creates tags/collections and assigns repos/datasets
   * **Then** the user can filter and view by tag/collection and see counts per group

3. **Stats Visibility**

   * **Given** a repo with a remote (GitHub/GitLab/Codeberg)
   * **When** the user opens its details panel
   * **Then** the panel shows local vs remote default branch divergence, last commit times, size on disk (incl. LFS if used), submodule presence, and last sync outcome

4. **Ad-hoc Sync**

   * **Given** a repo is cataloged and accessible
   * **When** the user clicks “Sync now”
   * **Then** the system performs a safe sync (fetch and apply configured policy) and reports the result and any conflicts

5. **Scheduled Sync**

   * **Given** a schedule exists for a tag/collection or specific repo
   * **When** the schedule elapses
   * **Then** the daemon (if enabled) or a foreground mechanism runs the configured sync and the user can view results and logs in the extension

6. **Notifications**

   * **Given** a scheduled sync completes with issues (conflicts, auth failure, disk full)
   * **When** the user next opens the browser or views the dashboard
   * **Then** they see clear alerts with next actions

### Edge Cases

* Repo moved/renamed on disk → Catalog entry should auto-heal or flag “missing” with a relink flow.
* Remote deleted/private → Show “remote inaccessible” and do not destroy local; offer to update remote URL.
* Local uncommitted changes → Sync must not destroy local changes; surface need for manual intervention.
* Divergence (both sides have new commits) → Present clear options (review/merge/rebase later).
* Submodules present but unmapped → Warn and offer a “sync submodules” policy.
* LFS present but unsupported credentials → Partial sync must fail gracefully and report clearly.
* Very large repos (>10GB) or many (>5k) → Scans and syncs must remain responsive; background them and throttle.
* Disk full / quota exceeded → Abort with actionable error.
* Network offline / proxy required → Defer syncs and queue retries; show status.

---

## Requirements *(mandatory)*

### Functional Requirements

Catalog & Discovery

* **FR-001**: System MUST allow users to specify one or more local root directories to scan for git repositories.
* **FR-002**: System MUST identify git repositories recursively and add them to a catalog with path, remote URL(s), default branch, and last modified time.
* **FR-003**: System MUST allow users to include git “dataset” folders (Git LFS) in the catalog.
* **FR-004**: System MUST refresh the catalog on demand and on a schedule without duplicating entries.

Organization & Metadata

* **FR-005**: Users MUST be able to tag repositories/datasets and create named collections.
* **FR-006**: System MUST support search/filter by name, tag, provider, divergence status, size, and last sync outcome.
* **FR-007**: System MUST store lightweight notes/labels per item (e.g., “archived,” “fork,” “critical”).

Stats & Health

* **FR-008**: System MUST display per-repo stats: on-disk size, large file count, last fetch time, time since last local commit, remote default branch ahead/behind counts, untracked/modified file presence.
* **FR-009**: System SHOULD display submodule presence and whether they’re initialized.
* **FR-010**: System SHOULD display LFS usage if applicable.

Sync

* **FR-011**: Users MUST be able to trigger a **Sync now** action per item or per collection.
* **FR-012**: System MUST allow a **sync policy** per item/collection: {fetch-only | fetch+fast-forward | fetch+rebase | fetch+merge | custom review-only}.
* **FR-013**: System MUST never overwrite uncommitted local changes; conflicts MUST be reported with clear guidance.
* **FR-014**: System MUST support scheduled syncs with frequencies (hourly, daily, weekly) and cron-style times which can be configured but we should have sane defaults.
* **FR-015**: System MUST record last sync status (success/warn/fail) and a brief reason.

Scheduling & Daemonization

* **FR-016**: System MUST provide schedules that continue to run when the browser is closed **if** the optional daemon is enabled.
* **FR-017**: Without the daemon, System MUST warn users that schedules run only while the browser/extension is active.
* **FR-018**: System MUST allow per-schedule enable/disable and one-off runs.

Integrations & Providers

* **FR-019**: System MUST treat provider as metadata (GitHub, GitLab, Codeberg) and not require provider APIs for basic git sync.
* **FR-020**: System SHOULD optionally surface remote metadata (e.g., repo archived/private) when credentials are available.
* **FR-021**: System MUST support multiple remotes per repo and allow the user to choose which remote participates in scheduled syncs.

Auth & Credentials

* **FR-022**: System MUST operate with existing local credentials where possible (no mandatory credential storage).
* **FR-023**: If remote API usage is enabled, System MUST provide a secure way to reference credentials/tokens without exposing them in UI logs, use the default linux key manager for this.
* **FR-024**: System MUST not transmit local paths or repo lists to third parties.

Notifications & Reporting

* **FR-025**: System MUST show a dashboard of recent sync outcomes and pending issues.
* **FR-026**: System SHOULD provide desktop/browser notifications on failure or warnings (user-controllable).
* **FR-027**: System MUST provide export of the catalog (paths, metadata, schedules) for backup/sharing.

Performance & Scale

* **FR-028**: System MUST handle catalogs of at least 1000 items with responsive UI (e.g., 1k repos).
* **FR-029**: Scans MUST provide progress and be cancelable.
* **FR-030**: Sync operations MUST be rate-limited and queued to avoid network/provider abuse.

Error Handling

* **FR-031**: For each operation, System MUST present actionable errors (auth, network, disk, permissions).
* **FR-032**: System MUST retain the last N operation logs per item \[NEEDS CLARIFICATION: N].

Privacy & Compliance

* **FR-033**: System MUST operate locally by default.
* **FR-034**: System MUST provide a data deletion flow (remove catalog entry and purge associated local metadata).
* **FR-035**: System MUST document what file system paths are read and how often.

Accessibility & Internationalization

* **FR-036**: UI MUST be usable with keyboard navigation and screen readers.
* **FR-037**: System SHOULD support time/date and number formats appropriate to locale.

*Ambiguities explicitly flagged:*

* **FR-038**: “Dataset” sync semantics for non-git folders aka Git FLS.
* **FR-039**: Proxy settings and corporate CA scenarios are not needed.
* **FR-040**: Multi-device behavior is not needed, this is for a developers machine.

### Non-Functional Requirements

* **NFR-001**: Catalog refresh of 1,000 repos finishes quickly on SSD+fast network.
* **NFR-002**: UI operations remain responsive (<100ms median interaction latency) while background scans/syncs run.
* **NFR-003**: Scheduled operations tolerate transient network failures with exponential backoff.
* **NFR-004**: No data leaves the user’s machine unless explicitly enabled integrations are configured.

---

## Key Entities

* **Repository**

  * Represents a local git clone. Attributes: local path, remotes (name→URL), default branch, size, LFS flag, submodule flag, tags, collections, last scan, last sync status, ahead/behind counts.
* **Dataset**

  * A local data directory linked to a repo or standalone. Attributes: path, associated repo (optional), size, discovery rule, tags, collections, last scan/sync status.
* **Collection**

  * A user-defined group of repositories/datasets for bulk actions and scheduling. Attributes: name, members, schedule(s).
* **Tag**

  * Lightweight label. Attributes: name, color (optional), assigned items.
* **Schedule**

  * Defines when and how to run syncs. Attributes: cadence, time window, target (item/collection), sync policy, enabled flag, last run, next run.
* **Sync Job**

  * A single execution unit. Attributes: target, policy, start/end time, outcome, message summary, log reference.
* **Provider**

  * Metadata about origin platform. Attributes: type (GitHub/GitLab/Codeberg), URL, API-enabled flag (optional).
* **Credential Reference**

  * Pointer to how remote access is authorized. Attributes: method type, usage scope
* **Notification**

  * User-facing alert. Attributes: severity, title, message, related item(s), timestamp, read/unread.

Relationships (high level, non-technical):

* Repositories/Datasets ∈ Collections; Repositories may link to Datasets; Schedules attach to either items or Collections; Sync Jobs materialize per Schedule or ad-hoc.

---

## Assumptions & Dependencies

* User has read access to local file system paths selected.
* Git operations are available on the host system
* Browser extension sandboxing may limit background execution; hence optional daemon for reliable scheduling.


### Notes

* “Linux daemon?” is not optional if you want reliable schedules while the browser is closed. **scheduling reliability** is a must-have.
* Define **sync policy defaults**. “Fetch-only” avoids harm; anything that modifies working trees needs explicit opt-in and clear conflict handling.
* **Datasets** can explode complexity. We will only focus on Git LFS. lock scope to this and dont resync by default.