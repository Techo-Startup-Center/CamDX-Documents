# CamDX Native Security Server Maintenance Upgrade - 7.8.2 to 7.8.3

This document covers upgrading an already-deployed, native (Ubuntu or RHEL) CamDX Security Server from the approved 7.8.2 maintenance baseline to 7.8.3. It does not cover the container image (see [Container Upgrade](./container-upgrade.md)) or Central Server (a separate CamDX-side track; see [Upgrade and Migration](./README.md) §7).

**Approved 7.8.2 source baselines this document applies to:**

| Platform | Baseline |
|---|---|
| Ubuntu 22.04 (Jammy) | `7.8.2-1.ubuntu22.04` |
| Ubuntu 24.04 (Noble) | `7.8.2-1.ubuntu24.04` |
| RHEL 9 | `7.8.2-2.el9` |

A host not genuinely at one of these exact versions (confirmed by a live package query, not a historical record) is not in scope for this document; contact CamDX.

**Execution authorization boundary: this document does not authorize executing any of the three models below against a production Security Server.** It defines eligibility, prerequisites, and safeguards. Live execution of Model B or Model C requires a separately approved CamDX rehearsal first; Model A is the one already-approved, documented procedure ([Parallel Replacement](./parallel-replacement.md)).

## 1. Three migration models - do not treat Model A as the only possible design

### Model A - Independent-identity parallel replacement

**Status: approved, documented, the default recommendation.**

NEW is a clean 7.8.3 deployment with its own new Security Server Code, built and validated alongside OLD, which keeps operating throughout. Full procedure: [Parallel Replacement](./parallel-replacement.md). This is the lowest-risk model because OLD is never touched at the software level and the two environments never share identity or database state.

### Model B - Identity-preserving blue-green replacement

**Status: eligibility/safeguards only - not yet rehearsed; requires CamDX-approved rehearsal before any live use.**

GREEN is a clean 7.8.3 deployment built to eventually assume BLUE's *existing* Security Server Code and registered identity, rather than operating under a new one. GREEN is built and validated while fully isolated from production traffic and from BLUE's live database; it does not go live until a single, controlled activation event.

**Why this is harder than Model A, and what it requires:**

- **Exclusive production identity activation.** BLUE's Security Server Code, AUTH/SIGN certificates, and registration state can only be "live" (actively serving traffic, actively the registered holder of that identity) on exactly one of BLUE or GREEN at any moment. There is no coexistence window where both are simultaneously active under the same identity: that is not a supported intermediate state, and attempting it risks duplicate/conflicting registration and certificate state at the Central Authority.
- **Consistent authoritative database state.** At the activation moment, GREEN must take over BLUE's database (or an exact, synchronized copy of it) as of a single, well-defined point in time. GREEN and BLUE must never both hold independent writable access to what is supposed to be one authoritative dataset; that is the identity-preserving model's version of the "never share a writable database" principle in [Parallel Replacement](./parallel-replacement.md) §1, applied at the point of cutover instead of avoided by never sharing identity at all.
- **GREEN isolated until activation.** Build and validate GREEN exactly as Model A's NEW is built and validated (Phases 1-2 of [Parallel Replacement](./parallel-replacement.md) are directly reusable for this), but GREEN is registered and activated under BLUE's identity only at the single cutover event, not progressively.
- **No exact cutover procedure is documented here.** The precise mechanics of transferring an existing Security Server Code's registration and certificate state from BLUE to GREEN at a single point in time are not an established, CamDX-validated procedure as of this document. **Do not invent one.** A deployment considering Model B must contact CamDX for a specifically designed and approved cutover procedure before any live use.

### Model C - Controlled in-place maintenance upgrade

**Status: eligibility/safeguards only - not rehearsed for 7.8.2 to 7.8.3; requires CamDX-approved rehearsal before any live use.**

The existing host is upgraded in place: the same Security Server Code, the same database, the same running environment, with packages replaced by the package manager. No second environment is built.

**Why this requires more caution than Models A/B, and what eligibility looks like:**

- There is no separate GREEN/NEW environment to validate before affecting production; a failure affects the only copy that exists.
- Eligibility depends on confirming, for the specific host: the installed baseline is genuinely one of the versions in the table above; no local modification to the package-managed configuration exists that an upgrade transaction might not anticipate; a tested, restorable backup/recovery point (both application configuration and database) exists and has itself been verified restorable, not merely created.
- **Account for, before considering this model eligible for a given host:** package/image verification (the upgrade must install the exact verified 7.8.3-R1 packages from the production repository, with the same signature/provenance checks as a fresh install - see [Ubuntu Standalone Installation](../ubuntu/standalone-installation.md) §2/[RHEL Standalone Installation](../rhel/standalone-installation.md) §3 for the checks a fresh install already performs); a verified backup taken immediately before the upgrade; the actual Liquibase schema migration path from 7.8.2 to 7.8.3 (the 7.8.2-to-7.8.3 changed-file set contains no new Liquibase migration files for `serverconf`/`messagelog`/`op-monitor`, which lowers but does not eliminate schema-migration risk - this has not been independently re-verified against the live databasechangelog state of a real 7.8.2 deployment as part of this document); credential/configuration continuity (`db.properties`, `/etc/xroad.properties`, the software token, AUTH/SIGN certificates all remain in place and must not be touched by the upgrade transaction); and a defined, rehearsed post-upgrade acceptance check before the host is considered upgraded.
- **No executable upgrade transaction is provided here.** Do not construct one by analogy to the fresh-install guides' package list; a fresh install and an in-place upgrade transaction are not the same operation, and `apt`/`dnf upgrade` against a live, configured Security Server has not been rehearsed for this version pair. Contact CamDX for a specifically designed and approved upgrade procedure before any live use.

## 2. Topology applicability

| Topology | Model A | Model B | Model C |
|---|---|---|---|
| Native standalone, local PostgreSQL | Eligible, approved | Eligibility/safeguards only, not rehearsed | Eligibility/safeguards only, not rehearsed |
| Native standalone, remote PostgreSQL | Eligible, approved (NEW gets its own remote database, never OLD's) | Eligibility/safeguards only, not rehearsed | Eligibility/safeguards only, not rehearsed; remote-database consistency (§3) is a hard prerequisite |
| Native HA | Out of scope here; see [Upgrade and Migration](./README.md) §6 - requires separate CamDX coordination regardless of model | Out of scope here | Out of scope here; do not construct a rolling native HA in-place upgrade on your own - no such procedure is documented or approved |

## 3. Recovery semantics for this document's models

See [Upgrade and Migration](./README.md) §3 for the full discussion. In summary, for whichever model is used:

- Rollback relies on a consistent application-and-database recovery point taken before the change, per CamDX's approved rollback principle, never a bare package downgrade.
- For Model A, rollback is traffic cutback to OLD (already documented in [Parallel Replacement](./parallel-replacement.md) Phase 8); OLD's database was never touched, so there is no schema-reversal question.
- For Models B and C, a schema migration applied during the upgrade cannot always be cleanly reversed by restoring an application-level backup alone if the database itself has already been migrated forward and has since accepted new writes; restoring to the pre-upgrade recovery point is the documented approach, not attempting to "downgrade" a migrated schema.
- None of these models, for any topology, guarantees zero downtime. Model A's coexistence window minimizes member-visible disruption at cutover but is not downtime-free (the cutover moment itself is a discrete traffic-steering change); Models B and C have not been rehearsed well enough to characterize their actual downtime window at all.

## 4. What this document does not authorize

No live execution of Model B or Model C against any deployment. No native remote-database HA architecture beyond what [Deployment Model Selector](../deployment-models.md) already documents. No rolling native HA upgrade procedure - none is invented here. No claim that any model in this document has been rehearsed for the 7.8.2-to-7.8.3 transition; Model A's underlying procedure is approved as a migration mechanism, but a live 7.8.2-to-7.8.3 execution of it has not itself been rehearsed as part of this release.

## 5. References

- [Upgrade and Migration](./README.md), [Parallel Replacement](./parallel-replacement.md).
- [Ubuntu Standalone Installation](../ubuntu/standalone-installation.md), [RHEL Standalone Installation](../rhel/standalone-installation.md).
- CamDX's approved rollback principle (consistent application-and-database recovery points, never a bare package downgrade).
