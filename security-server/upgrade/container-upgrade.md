# CamDX Container Security Server Maintenance Upgrade - 7.8.2 to 7.8.3

This document covers upgrading an already-deployed CamDX Security Server container from the approved 7.8.2 image to 7.8.3. It does not cover native (Ubuntu/RHEL) deployments (see [Native Maintenance Upgrade](./native-maintenance-upgrade.md)) or Central Server.

**Approved 7.8.2 source baseline this document applies to:** the image at `ghcr.io/techo-startup-center/camdx/security-server`, tags `7.8.2`/`noble-7.8.2`.

| Field | Approved 7.8.2 (source) value |
|---|---|
| Registry digest | `sha256:95fa519adf660cf6e61a037ba9250dfdb1467ec06d6a292dbfccc09db7d71c0b` |
| Image configuration ID | `sha256:c4f62f32d57f7cfbeba4ecdfe825a7ea5c8daa4e70e1d7f986a54b518f27e1ce` |

**`docker inspect <container> --format '{{.Image}}'` returns the local Image ID (what this document calls the image configuration ID), not the registry manifest digest - these are two different values and must not be conflated.** Verify the *existing, already-deployed* container (the one being considered for upgrade) against the 7.8.2 values above specifically, not the 7.8.3 values below: its `docker inspect ... --format '{{.Image}}'` output must match the 7.8.2 image configuration ID, confirming it was actually built from the approved 7.8.2 image content, not merely that a `7.8.2` tag happens to be configured. Do not treat a matching tag name alone as sufficient; tags are mutable labels, the image configuration ID is not.

**Do not conflate this source (7.8.2) verification with the separate target (7.8.3) verification.** The 7.8.3 target image this document upgrades *to* has its own, different identifiers, documented in [Container Deployment](../container/deployment.md) §1: registry digest `sha256:711fcc...`, image configuration ID `sha256:c976...`. Verify the target by pulling and inspecting it per that document's §3, using its own values; verifying the source container above does not substitute for that, and the two checks confirm different things (what is currently running vs. what would be pulled).

**Execution authorization boundary: this document does not authorize executing any model below against a production container deployment.** It defines eligibility, prerequisites, and safeguards. Live execution of any model requires a separately approved CamDX rehearsal; cross-version container image upgrade/rollback remains explicitly untested and waived for 7.8.3-R1 (this release's engineering decision).

## 1. Three migration models

### Model A - Independent-identity parallel replacement

**Status: the underlying pattern is approved (per [Parallel Replacement](./parallel-replacement.md)); applying it specifically to a container-to-container replacement has not itself been rehearsed.**

A new container is deployed from the `7.8.3`/`noble-7.8.3` image, with its own new Security Server Code and its own database (external PostgreSQL recommended, per [Container Deployment](../container/deployment.md) §6 - never point the new container at the old container's existing database). The old container keeps running throughout, exactly as Model A's native equivalent. This reuses [Parallel Replacement](./parallel-replacement.md)'s phases directly, substituting "deploy a new container at the 7.8.3 digest" for "build NEW" wherever that procedure says to build a fresh Security Server.

### Model B - Identity-preserving blue-green replacement

**Status: eligibility/safeguards only - not rehearsed; requires CamDX-approved rehearsal before any live use.**

A new (GREEN) container is built from the 7.8.3 image and validated in isolation, intending to eventually take over the existing container's (BLUE's) Security Server Code and registration, rather than operating under a new one. The same exclusivity principle from [Native Maintenance Upgrade](./native-maintenance-upgrade.md) §1 Model B applies identically: BLUE's identity can be live on only one of BLUE or GREEN at a time, and GREEN must take over a single, consistent copy of BLUE's database at a well-defined cutover instant, never two independent writable copies. **No exact cutover procedure for a container-to-container identity handover is documented here; do not invent one.** Contact CamDX before any live use.

### Model C - Controlled in-place maintenance upgrade (image swap)

**Status: eligibility/safeguards only - explicitly untested, explicitly out of scope for this release; requires CamDX-approved rehearsal before any live use.**

The running container is replaced with a new container from the 7.8.3 image, reusing the same persistent volumes (`/etc/xroad` and, for the external-PostgreSQL pattern, the same external database; for the embedded-PostgreSQL pattern, the database's own data volume as well).

**This is explicitly not the same operation as the same-version container recreation that was validated** (recreating a container from the *same* image digest, confirmed to retain identity/anchor/auth/token/Admin-UI state - see [Container Deployment](../container/deployment.md) §13). A cross-version image swap additionally requires the new image's entrypoint/application code to correctly read and, where needed, migrate the state left in those volumes by the *old* image version. This has not been tested for the 7.8.2-to-7.8.3 image pair and is explicitly out of scope as untested release-engineering scope for this release.

**Account for, before considering this model eligible for a given deployment:** image digest verification (confirm the exact approved 7.8.3 digest is pulled, per [Container Deployment](../container/deployment.md) §3 - do not deploy against a mutable tag); a verified backup of the `/etc/xroad` volume and the external database, taken immediately before the swap and confirmed restorable; the actual schema-migration behavior of the new image's entrypoint against a database last written to by the old image version (not independently verified here); credential continuity (`XROAD_DB_PWD`/`XROAD_ADMIN_*`/`XROAD_TOKEN_PIN` are only consumed at first initialization per container - a recreated container does not re-run first-initialization logic against an already-initialized volume, so these environment variables' behavior on a cross-version swap specifically has not been confirmed); and a defined, rehearsed post-swap acceptance check.

**No executable upgrade command sequence is provided here, illustrative or otherwise.** Do not construct one by analogy to an ordinary Compose image update (pulling a new tag and recreating the service) - that pattern is exactly what this section describes as unapproved, not a procedure to follow. Contact CamDX for a specifically designed and approved procedure before any live use.

## 2. Topology applicability

| Topology | Model A | Model B | Model C |
|---|---|---|---|
| Container, embedded PostgreSQL | Eligibility/safeguards only - the embedded path's own recreation behavior is not established at all (see [Container Deployment](../container/deployment.md) §6), so a cross-version swap on this topology is even less established than on the external-PostgreSQL topology | Eligibility/safeguards only, not rehearsed | Eligibility/safeguards only, not rehearsed, explicitly out of scope |
| Container, external PostgreSQL | Eligibility/safeguards only, pattern approved, container-specific execution not rehearsed | Eligibility/safeguards only, not rehearsed | Eligibility/safeguards only, not rehearsed, explicitly out of scope |
| Container/Kubernetes HA | Container/Kubernetes HA is not currently a standard CamDX deployment option (see [Deployment Model Selector](../deployment-models.md) Model F). Do not invent a container/Kubernetes HA upgrade architecture. | Not applicable | Not applicable |

## 3. Recovery semantics for this document's models

See [Upgrade and Migration](./README.md) §3 for the full discussion, and [Container Deployment](../container/deployment.md) §13 for the container-specific restart/recreate/reboot distinctions. In summary:

- Rollback relies on a consistent application-and-database recovery point taken before the change, never a bare image downgrade back to the `7.8.2` tag as a substitute for verifying the volumes themselves are in a consistent pre-upgrade state. The recovery scope is not just `/etc/xroad`: it includes, as applicable to the deployment's topology, the `/etc/xroad` configuration volume, the database (the external PostgreSQL instance's own backup/recovery point, or, for the embedded-PostgreSQL pattern, that database's own data volume), and the message-log archive and backup files under `/var/lib/xroad`. Per [Container Deployment](../container/deployment.md) §5, the validated scaffold does **not** currently persist `/var/lib/xroad` in a named volume; if a deployment has not separately arranged for this, those archive/backup files are not captured by a container-volume recovery point at all, and that gap must be accounted for (and resolved with CamDX, per §5) before relying on recovery as a response plan, independent of which of these three models is used.
- Restoring a container's persistent volumes to a prior snapshot and restoring the container's image to a prior tag are two different recovery actions; a rollback plan for any of these models must address both, not assume reverting the image tag alone reverses the volumes' state.
- None of these models guarantees zero downtime. Model A's coexistence window (two containers, two identities, traffic steered between them) is the only one of the three with an established, documented coexistence mechanism at all (reusing [Parallel Replacement](./parallel-replacement.md)); Models B and C have not been rehearsed well enough to characterize their actual downtime window.
- Completed transactions, message-log records, and Operational Monitoring data written by the old container before any cutover/swap remain exactly where they were written (the database and message-log archive in use, external or embedded) and are not affected by which container is currently running against them, provided that state itself is not separately modified. As with any recovery-point-based rollback, a write accepted after the point being restored to is not preserved by the restore, and any external side effect already triggered by it is not undone.

## 4. What this document does not authorize

No live execution of any model against a production container deployment. No cross-version container upgrade/rollback (explicitly out of scope for this release, untested). No container/Kubernetes HA architecture. No claim that Model A's pattern has been rehearsed specifically for a container-to-container 7.8.2-to-7.8.3 replacement, only that the underlying independent-identity pattern is approved in general.

## 5. References

- [Upgrade and Migration](./README.md), [Parallel Replacement](./parallel-replacement.md), [Native Maintenance Upgrade](./native-maintenance-upgrade.md).
- [Container Deployment](../container/deployment.md), [Container Production Hardening Checklist](../container/production-hardening-checklist.md).
- CamDX's approved rollback principle (consistent recovery points, never a bare downgrade); cross-version container upgrade/rollback remains untested and out of scope for this release.
