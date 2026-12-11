# CamDX Security Server Upgrade and Member Migration

This document is not an upgrade procedure and does not authorize migrating any member's Security Server. It exists so that the availability of validated CamDX 7.8.3 fresh-install documentation and packages is never mistaken for authorization to upgrade an existing, already-deployed Security Server in place.

- **Deploying a brand-new Security Server?** Use the fresh-install guide directly: [Ubuntu](../ubuntu/standalone-installation.md), [RHEL](../rhel/standalone-installation.md), or [Container](../container/deployment.md). This page does not apply to that path.
- **Operating an existing CamDX Security Server?** Read on before taking any action.

## 1. Do not self-upgrade

Do not independently upgrade an existing Security Server using the fresh-install guides, and do not construct your own upgrade sequence, including:

- `apt upgrade` / `apt dist-upgrade` against a repointed repository
- `dnf upgrade` / `dnf downgrade`
- `rpm --force` package replacement
- Scripted package-replacement across the `xroad-*` package set
- Direct database schema manipulation
- Pointing an existing host's package manager at the 7.8.3 repository in place of its current one

An in-place package upgrade of an existing Security Server is not an approved member procedure. Upstream X-Road release notes are not, by themselves, a CamDX migration path: CamDX-specific validation (PKI adaptation behavior, configuration carry-over, per-version compatibility) has not been performed for ad hoc transitions like these.

If your existing Security Server is broken or misbehaving, use [Connectivity Troubleshooting](../troubleshooting/connectivity.md) and CamDX's support channels. Do not treat a fresh-install command sequence as a repair procedure for an existing deployment; the fresh-install guides assume a clean host with no prior CamDX state.

## 2. Current estate and target release

CamDX's deployed Security Server estate runs more than one version; migration proceeds through member-specific, risk-based waves rather than a single uniform cutover. The 7.8.3 fresh-install artifacts validated and approved for new deployments:

| Platform | Artifact |
|---|---|
| Ubuntu 22.04 (Jammy) | `7.8.3-1.ubuntu22.04` |
| Ubuntu 24.04 (Noble) | `7.8.3-1.ubuntu24.04` |
| RHEL 9 | `7.8.3-1.el9` |
| Container | `ghcr.io/techo-startup-center/camdx/security-server`, digest `sha256:711fcc6300b13a36289c3da0a0669f12b9decd46b48bc6807ec018430b252ab7` (tags `7.8.3`, `noble-7.8.3`) |

Validation of these artifacts for fresh installation does not by itself authorize upgrading an existing member; see [Release Notes](../../release-notes/7.8.3.md) for the full validated scope.

## 3. Upgrading an already-deployed 7.8.2 Security Server (maintenance release)

7.8.2 to 7.8.3 is a maintenance release, not a generational jump, but **no in-place upgrade path, for any topology, has been rehearsed or validated for this release.** The rule in §1 above applies identically here: do not self-upgrade. Release-engineering validation for 7.8.3-R1 covered fresh installation and, for the container image, recreation of an already-initialized container at the *same* image version; it did not cover any native in-place package upgrade, any container cross-version image upgrade, or a rehearsed blue-green cutover specifically for this release. Do not describe any of those as tested.

The one CamDX-**approved** mechanism for replacing an already-deployed Security Server, at any source version including 7.8.2, remains [Parallel Replacement / Blue-Green](./parallel-replacement.md). Two further models, identity-preserving blue-green and controlled in-place maintenance upgrade, are documented for native and container deployments at [Native Maintenance Upgrade](./native-maintenance-upgrade.md) and [Container Upgrade](./container-upgrade.md), but only as eligibility criteria and safeguards: neither has been rehearsed or approved for live execution, and both require a separately approved CamDX rehearsal before any live use. The topology notes below identify what to confirm before requesting a CamDX-coordinated migration; none of them are a substitute for that coordination, and none introduce a native remote-database HA architecture or a container/Kubernetes HA architecture that CamDX does not otherwise support.

**Universal recovery principle (applies to every model and topology in this document): consistent application-and-database recovery points, not package or image downgrade alone.** Whatever model is used, recovery means returning to a previously captured, consistent state, never attempting to reverse a package or container-image version in place. Returning to a recovery point has real consequences regardless of model, and these must be accounted for before relying on recovery as a response plan: any write accepted after that recovery point (to either the database or the message log) is not automatically preserved by the recovery itself; message-log state can diverge between the environment being recovered and whatever continued operating; a transaction a client considered completed against the post-change environment may not exist at all in the recovered state; and any external side effect that transaction already triggered (a partner system notified, a downstream consequence already acted upon) is not undone by this recovery, since it is a database/application rollback, not a transactional rollback of the outside world.

**For Model A (independent-identity parallel replacement) specifically: independent-identity replacement, and rollback as traffic cutback to OLD, are this model's own mechanics, not a universal description of every model in this document.** NEW always gets its own Security Server Code and its own database; OLD and NEW never share a writable database or a Security Server identity while both are operating. See [Parallel Replacement](./parallel-replacement.md) §1. Preserve OLD, unmodified and operational, until the agreed acceptance conditions in that procedure's Phase 9 are met; do not retire or disable OLD early. Because OLD's database and message log are never touched by this model, rollback for Model A specifically is traffic cutback to OLD; there is no schema-reversal question, and the recovery-point concerns above mainly bear on state NEW itself accumulated after cutover, not on OLD. Models B and C ([Native Maintenance Upgrade](./native-maintenance-upgrade.md), [Container Upgrade](./container-upgrade.md)) do not have this property, since there is no untouched OLD to cut back to, and remain eligibility/safeguards guidance only, requiring separate CamDX review and rehearsal before any live execution.

| Topology | Eligibility / prerequisites | Recommended approach | Key safeguard |
|---|---|---|---|
| Native standalone, local PostgreSQL | OLD confirmed genuinely at `7.8.2-1.ubuntu22.04` / `7.8.2-1.ubuntu24.04` / `7.8.2-2.el9` via a live package query, not a historical record | Parallel Replacement: build NEW fresh at 7.8.3 | NEW's local database is its own; never attempt to attach NEW to OLD's existing local PostgreSQL data directory |
| Native standalone, remote PostgreSQL | Same version confirmation; additionally confirm which remote PostgreSQL instance/database OLD actually uses | Parallel Replacement: build NEW fresh at 7.8.3 with its **own** remote database (new database/role, not OLD's) | Never point NEW's `db.properties` at OLD's existing remote database; two Security Servers must never share one `serverconf`/`messagelog`/`op-monitor` schema |
| Native HA | Out of scope for this section; see §6 below | Requires separate CamDX coordination | HA upgrade/topology change for 7.8.3 has not been rehearsed |
| Container, embedded PostgreSQL | OLD confirmed running the approved 7.8.2 container image digest | Parallel Replacement: deploy a new container at the 7.8.3 digest, independent identity and embedded database | Do not attempt an in-place image swap on the running container (`docker compose pull && up -d` against the same service with a new image reference); cross-version container upgrade/rollback remains untested and explicitly out of scope for this release, and is not the same operation as the same-version recreation that was validated |
| Container, external PostgreSQL | Same confirmation | Parallel Replacement: deploy a new container at the 7.8.3 digest with its **own** external database | The confirmed container-recreation result (identity/anchor/auth/token/Admin UI retained) was tested for recreation at the *same* image version only; it does not establish that an image-version change behaves the same way; do not conflate the two |
| Existing legacy deployment (7.2.2 / 7.3.2 / 7.4.2) | As already covered by [Parallel Replacement](./parallel-replacement.md) §3 (source-generation handling) | Parallel Replacement, unchanged | No change from the existing approved procedure; NEW is built at 7.8.3 instead of 7.8.2 |

Account for, per [Parallel Replacement](./parallel-replacement.md)'s existing phases, regardless of topology: Security Server identity and registrations (Phase 2/9), AUTH/SIGN keys and certificates (Phase 1/5), software token state (Phase 1/2), database consistency (each topology note above), message logs and archives (Phase 3/6/9), Operational Monitoring (Phase 3/5/9), traffic already completed through OLD at the moment of cutover (Phase 7's own cutover-timing note), DNS/routing/load-balancer cutover mechanics (Phase 4/7), and the acceptance/recovery limitations already stated in Phase 8/9.

## 4. CamDX's approved migration procedure

CamDX's approved member Security Server migration method is **Parallel Replacement / Blue-Green**:

**Parallel Replacement / Blue-Green procedure: APPROVED - FINAL.**

A new 7.8.3 Security Server (NEW) is deployed fresh, under its own new Security Server Code, alongside the existing Security Server (OLD), which keeps operating throughout. NEW is validated, traffic is transitioned to it in a controlled manner, and OLD is retired only after NEW is accepted and the rollback window has closed. The full operator procedure is documented in [Parallel Replacement](./parallel-replacement.md).

**Approval of this procedure is not authorization for any member to independently build, register, or cut over to a parallel Security Server.** Execution against a real member requires CamDX authorization and coordination for that specific migration, as part of an assigned migration wave.

An in-place transformation of an existing host (rather than a new, clean deployment under a new Security Server Code) is not CamDX's approved method. Eligibility criteria and safeguards for this kind of model are documented for reference at [Native Maintenance Upgrade](./native-maintenance-upgrade.md) and [Container Upgrade](./container-upgrade.md), but neither document provides an executable upgrade transaction, and live execution requires a separately approved CamDX rehearsal first.

## 5. Migration readiness

Before any production migration wave, CamDX confirms readiness across: source-version inventory, configuration/PKI compatibility, Security Server registration and certificate/token continuity, Operational Monitoring and message-log behavior across the transition, host/platform compatibility, coexistence with members still on an older version, traffic steering and cutover, provider-side coexistence, dual observability of OLD and NEW during the transition, and controlled retirement of OLD. The operational detail a migrating member needs for traffic steering, dual observability, and retirement is in [Parallel Replacement](./parallel-replacement.md); CamDX tracks the items above, and they do not change that member-facing procedure.

CamDX notifies and coordinates maintenance windows with members as part of each migration wave; no wave sizes, counts, or dates are defined by this document.

## 6. High Availability boundary

HA migration is not covered by this document. Existing HA deployments remain supported, but HA upgrade or a topology change requires separate coordination with CamDX; see [Ubuntu HA](../ubuntu/high-availability-installation.md) and [RHEL HA](../rhel/high-availability-installation.md). Do not construct an HA rolling upgrade, load-balancer cutover, database failover, token replication, or active/passive switch on your own.

## 7. Central Server boundary

Central Server validation and migration is a separate CamDX-side track, unrelated to member action. Nothing in this document authorizes Central Server production migration, a DNS cutover for Central Server, or closure of overall CamDX production rollout.

## 8. X-Road 8 boundary

X-Road 8 is separate, pre-release engineering work. It is not the current production baseline, not the source or target of this 7.8.3 migration, and not part of the member migration path described above.

## 9. Status summary

```text
Fresh Ubuntu install:                          Supported
Fresh RHEL install:                            Supported
Fresh container deployment:                    Supported

Parallel Replacement / Blue-Green procedure:    APPROVED - FINAL
Production member rollout:                     NOT AUTHORIZED
Member migration execution:                    Requires CamDX authorization per wave

In-place member upgrade:                       Not an approved member procedure

HA migration:                                  Requires CamDX coordination; existing HA supported
Central Server production migration:           Separate track / not authorized by this document
X-Road 8:                                      Separate, non-production track
```

This is a status summary, not a schedule; no dates, wave counts, or durations are attached to any row above.

```text
Native in-place upgrade (any topology, 7.8.2 -> 7.8.3):  Not rehearsed; not an approved member procedure
Container cross-version image upgrade (7.8.2 -> 7.8.3):  Not rehearsed; explicitly out of scope
Blue-green cutover specifically for 7.8.3-R1:             Not yet rehearsed as a live migration;
                                                           procedure itself is APPROVED - FINAL (§4)
```

## 10. References

- [Ubuntu Standalone Installation](../ubuntu/standalone-installation.md), [RHEL Standalone Installation](../rhel/standalone-installation.md), [Container Deployment](../container/deployment.md).
- [Initial Configuration](../initial-configuration.md), [Network Requirements](../network-requirements.md), [Connectivity Troubleshooting](../troubleshooting/connectivity.md).
- [Release Notes 7.8.3](../../release-notes/7.8.3.md).
- [Parallel Replacement](./parallel-replacement.md): the detailed, approved member migration procedure, including the 7.8.2→7.8.3 maintenance-release topology notes in §3 above.
- [Native Maintenance Upgrade](./native-maintenance-upgrade.md), [Container Upgrade](./container-upgrade.md): eligibility criteria and safeguards for the identity-preserving blue-green and controlled in-place maintenance models referenced in §3 above; not executable procedures and not yet rehearsed or approved for live use.
