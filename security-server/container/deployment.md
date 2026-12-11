# CamDX Security Server - Container Deployment

This document is for new container deployments. If this is an existing CamDX Security Server, do not use this fresh-deployment procedure. Contact CamDX for coordinated migration guidance. This document is not an HA guide; if your organization requires HA, contact CamDX before deployment.

This guide gets a fresh Security Server deployed and ready for [Initial Configuration](../initial-configuration.md). It does not configure your member identity, Security Server Code, token, keys, certificates, or registration, that is a separate step, covered there.

**Three distinct milestones, not one:** (1) this guide's own completion is a *fresh deployment*, a running, unconfigured Security Server; (2) completing [Initial Configuration](../initial-configuration.md) is *CamDX onboarding/registration*, connecting it to your member identity and the CamDX governing authority; (3) *production acceptance* is a separate milestone after both of the above. Production acceptance itself applies to every deployment model, not only containers; what is specific to a container deployment is the additional [Container Production Hardening Checklist](./production-hardening-checklist.md) this guide points to below, covering concerns (Docker host hardening, volume persistence, published-port exposure) that have no equivalent in a native Ubuntu/RHEL deployment. Do not treat any one of these three milestones as implying the next.

**Before production handoff:** complete the [Container Production Hardening Checklist](./production-hardening-checklist.md). It also requires `message-body-logging=false` (see [Initial Configuration](../initial-configuration.md)); applying this on a container deployment currently requires CamDX-provided container configuration guidance. Contact CamDX for this, and for any other checklist item flagged as requiring CamDX coordination, before going to production.

## 1. Image identity

| Field | Value |
|---|---|
| Repository | `ghcr.io/techo-startup-center/camdx/security-server` |
| Approved tags | `7.8.3`, `noble-7.8.3` (both resolve to the digest below) |
| Immutable digest | `sha256:711fcc6300b13a36289c3da0a0669f12b9decd46b48bc6807ec018430b252ab7` |
| Image ID | `sha256:c976038c553fc3938840dc061de34bf8d02a6ea5dd2c5ad02f0f666ffffd5b88` |
| Platform | `linux/amd64` only |
| Visibility | Public, anonymous pull |

`:latest` is not published. Do not rebuild or republish this image; pull and deploy the existing artifact.

The previous `7.8.2`/`noble-7.8.2` tags remain published, unchanged, at their own prior digest: they are not overwritten by this release and remain available for any deployment not yet ready to move to `7.8.3`.

## 2. Before you start

- Docker Engine and Docker Compose v2. (Validated at `28.4.0`/`v2.39.2`; no other version independently established as a minimum.)
- `x86_64`/`linux/amd64` host, the only platform the published image supports.
- Outbound HTTPS access to `ghcr.io` to pull the image (public, no authentication required).
- A synchronized system clock, required before certificate/registration/timestamping operations.
- The Security Server's public-facing FQDN prepared and resolvable.
- CamDX runtime connectivity reachable from the host running the container, see [`../network-requirements.md`](../network-requirements.md).
- External PostgreSQL connectivity, if using the recommended default pattern (§6), either co-located on the same Docker host/network or reachable over the network.
- **Working hostname resolution on the container's network.** The container's own initialization depends on DNS/name resolution and TLS setup succeeding on first start; a fully network-isolated launch (`docker run --network none`, or an equivalent configuration with no DNS path at all) causes hostname-resolution and TLS-initialization failures during that first start and is not supported. Use Docker's normal bridge networking (as in §4's Compose scaffold) or an equivalent network mode that provides working DNS resolution.

The native Ubuntu/RHEL package-install prerequisites (EPEL, SELinux tooling, `firewalld`, `dnf`/`apt` bootstrap) do not apply here; the container's runtime dependencies are already in the image.

## 3. Pull and verify the image

For a controlled deployment, pin the immutable digest, do not deploy against a mutable tag.

```bash
docker pull ghcr.io/techo-startup-center/camdx/security-server@sha256:711fcc6300b13a36289c3da0a0669f12b9decd46b48bc6807ec018430b252ab7
```

```bash
docker image inspect ghcr.io/techo-startup-center/camdx/security-server@sha256:711fcc6300b13a36289c3da0a0669f12b9decd46b48bc6807ec018430b252ab7 \
  --format '{{.Id}} {{.Architecture}}/{{.Os}}'
```

Expected output:

```text
sha256:c976038c553fc3938840dc061de34bf8d02a6ea5dd2c5ad02f0f666ffffd5b88 amd64/linux
```

If the local Image ID does not match exactly, stop. Do not deploy an unverified image; re-pull the exact digest above, or escalate to CamDX.

## 4. Deployment architecture

A two-service Docker Compose architecture: the Security Server container, and a separate `postgres:16` container for the recommended external-database pattern (§6).

**`postgres/compose.yaml`** (the shared network and the external database):

```yaml
services:
  postgres:
    image: postgres:16
    container_name: camdx-postgres
    restart: unless-stopped

    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}

    volumes:
      - camdx-postgres-data:/var/lib/postgresql/data

    networks:
      - camdx

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d postgres"]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 10s

networks:
  camdx:
    name: camdx

volumes:
  camdx-postgres-data:
    name: camdx-postgres-data
```

**`security-server/compose.yaml`** (the CamDX Security Server, joining the network above):

```yaml
services:
  security-server:
    image: ghcr.io/techo-startup-center/camdx/security-server@sha256:711fcc6300b13a36289c3da0a0669f12b9decd46b48bc6807ec018430b252ab7
    container_name: camdx-security-server
    restart: unless-stopped

    networks:
      - camdx

    volumes:
      - camdx-security-server-etc-xroad:/etc/xroad

    environment:
      XROAD_DB_HOST: camdx-postgres
      XROAD_DB_PORT: "5432"
      XROAD_DB_PWD: ${XROAD_DB_PWD}
      XROAD_ADMIN_USER: ${XROAD_ADMIN_USER}
      XROAD_ADMIN_PASSWORD: ${XROAD_ADMIN_PASSWORD}
      XROAD_TOKEN_PIN: ${XROAD_TOKEN_PIN}

    ports:
      - "127.0.0.1:4000:4000"
      - "8080:8080"
      - "8443:8443"
      - "5500:5500"
      - "5577:5577"
      - "127.0.0.1:5588:5588"

networks:
  camdx:
    external: true

volumes:
  camdx-security-server-etc-xroad:
    name: camdx-security-server-etc-xroad
```

Create the deployment root and the two subdirectories these compose files expect, then save each block above into the matching file:

```bash
mkdir -p postgres security-server
```

Save the first block above as `postgres/compose.yaml`, and the second as `security-server/compose.yaml`. All commands in this guide from here on assume you are running them from this deployment root (the directory directly containing `postgres/` and `security-server/`), not from inside either subdirectory.

Two separate `.env` files are required, one per compose file (§10). Both must exist and be populated before either service is started.

## 5. Persistence

The named volume `/etc/xroad` must survive container recreation. It holds the entire configuration tree (`conf.d/local.ini`, `services/`, generated certificates, per-service database credentials in `db.properties`, and the software-token autologin PIN file if used).

The following does **not** persist across container recreation (`docker compose up -d --force-recreate` or equivalent):

- `docker logs` output (tied to the container ID, not a volume).
- `/var/log/supervisor/` (ephemeral writable layer).

Capture `docker logs` output before any deliberate container recreation if recent history might be needed. Do not recreate this container relying only on the container's own writable layer; the named volumes are what make recreation safe.

If using the local-PostgreSQL path (§6) instead of the external-database pattern, `/var/lib/postgresql/16/main` must also be persisted via its own volume.

**Runtime-generated TLS credentials.** The image does not ship with any pre-generated internal/admin TLS key or certificate baked in; X-Road's internal and Admin UI TLS material is generated fresh at first container initialization and stored under `/etc/xroad/ssl/`, inside the persisted `/etc/xroad` volume from §4: it survives container recreation along with the rest of that tree, and is not regenerated on a later start as long as the volume is reused. (The local-PostgreSQL path's own, separate TLS material for the embedded database, relevant only if you use the non-recommended pattern in §6, lives under `/etc/ssl/`, outside this persisted tree, and is regenerated on every container that starts without its own prior state; this is specific to that database's own default TLS setup, not a property of the image or of Ubuntu generally.)

**Persistent member AUTH/SIGN keys.** The software token and the signer's AUTH/SIGN key material live under `/etc/xroad/signer/`, inside the same persisted `/etc/xroad` volume: they survive container recreation identically to the rest of the configuration tree, subject to the automatic token re-activation behavior in §10/§12 (the token requires `XROAD_TOKEN_PIN` to be supplied again on the container that reads it).

**The validated Compose scaffold shown in §4 persists `/etc/xroad` and the external PostgreSQL data volume, but does not currently mount `/var/lib/xroad` as a separate volume.** Upstream uses `/var/lib/xroad` for backup files and messagelog archive files produced by the archiver process. This is distinct from the messagelog database itself, which is stored in the external PostgreSQL volume and is persisted exactly as described above; only the separate archive/backup files under `/var/lib/xroad` are not currently covered by a named volume in this scaffold. If these archive/backup files must survive container recreation, contact CamDX for the approved persistence/backup treatment before production use.

## 6. Database model

**Recommended: external PostgreSQL**, the pattern shown in §4. Set via environment variables:

| Variable | Purpose | Default if unset |
|---|---|---|
| `XROAD_DB_HOST` | External PostgreSQL host | `127.0.0.1` (triggers the local-DB path instead) |
| `XROAD_DB_PORT` | External PostgreSQL port | `5432` |
| `XROAD_DB_PWD` | PostgreSQL superuser password, used only once at first container initialization | none, required for the external-DB path on first init |
| `XROAD_DATABASE_NAME` | Optional database-name prefix used when constructing per-service role names at first init | unset |

Use the official `postgres:16` image, not a CamDX-modified one.

`postgres:16` is a mutable tag, not a pinned digest; CamDX has not published an immutable PostgreSQL digest for this deployment. Do not assume a later pull of `postgres:16` necessarily gives you the identical PostgreSQL artifact that was originally validated. Do not substitute an arbitrary digest and treat it as CamDX-validated. If your deployment requires immutable PostgreSQL image pinning, coordinate with CamDX on the artifact to record/use.

**Credential rotation:** `XROAD_DB_PWD` is consumed only at first initialization. Changing the environment variable on an already-initialized external database does not change the stored PostgreSQL role password. To rotate it on a running deployment:

1. Update the PostgreSQL role interactively, so the new value is never typed on the command line, never appears in shell history, and never appears in `ps` output while the command runs:
   ```bash
   docker exec -it camdx-postgres psql -U postgres
   ```
   then, at the `psql` prompt:
   ```text
   \password postgres
   ```
   Enter the new value twice when prompted. This takes effect immediately. Do not use `ALTER ROLE postgres WITH PASSWORD '...'` with the value written inline, whether on the command line or inside a script; that exposes it in shell history and in `ps` output for the duration of the command.
2. Then update both `.env` files so they stay consistent: `POSTGRES_PASSWORD` in `postgres/.env`, and `XROAD_DB_PWD` in `security-server/.env`. Populate them non-interactively (for example `read -rs`, per §10), not by typing the value where a shell or editor might record it.

Never print or echo the real credential value while performing this rotation.

The image also supports a local (embedded) PostgreSQL path (leave `XROAD_DB_HOST` unset). **What this path has actually been confirmed to do:** a fresh container using it starts cleanly, initializes `messagelog`, `op-monitor`, `postgres`, and `serverconf` databases inside the container, establishes a TLS-encrypted local connection to its own embedded PostgreSQL instance, and reaches a working Admin UI. This is smoke-test acceptance (confirmation that the path functions on first start), not the same thing as the recreation/recovery coverage the external-PostgreSQL pattern has (§13): the embedded path has not been tested through a container recreation, so identity/anchor/token/Admin-UI persistence across recreation is not established for it. If you are considering the embedded path as your production pattern, contact CamDX first; the external-database pattern above remains the recommended one, with the broader validated coverage.

## 7. Operational Monitoring

Operational Monitoring capability is required for every CamDX Security Server. Local Operational Monitoring is baked into this image and runs automatically from first start; there is no separate install step.

No `xroad-proxy` restart is required for OPMON in the container path (unlike the RHEL native installer); OPMON is already running from the container's first start.

**What has been validated, precisely:**

- Local collection of operational-monitoring data by this container's own `xroad-opmonitor` process: **confirmed**.
- Retrieval of that data by a remote monitoring client using the standard `getSecurityServerOperationalData` SOAP query: **confirmed** (a test query against a running container returned a non-empty result set).
- A separate, independently-deployed external OPMON node (its own Security Server-adjacent monitoring deployment, as distinct from a client simply querying this container) running against this container image: **not established** by the evidence this guide is based on.
- Downstream ingestion of this container's operational data by CamDX Meter: **not independently established** by the evidence this guide is based on.

If your deployment requires a separate external OPMON-node topology, or needs CamDX Meter ingestion confirmed for a container deployment specifically, contact CamDX before relying on it in production.

## 8. Process model

The container does not use systemd. Process supervision is handled by Supervisor (`supervisord`). Every managed process logs to the container's own stdout stream, visible via `docker logs`.

No `HEALTHCHECK` is baked into the image itself; the health-check mechanism is the `5588` HTTP endpoint (§9), which your own Compose `healthcheck:` or orchestrator probe should invoke.

## 9. Ports

| Port | Role | Recommended exposure |
|---|---|---|
| `4000` | Admin UI | `127.0.0.1` only (or your authorized administration network) |
| `5500` | Security Server peer traffic | Published, per [`../network-requirements.md`](../network-requirements.md) |
| `5577` | Security Server peer traffic, OCSP-related | Published, per [`../network-requirements.md`](../network-requirements.md) |
| `5588` | Health-check endpoint | `127.0.0.1` only (or your authorized monitoring network) |
| `8080` | Client-proxy (consumer information system) HTTP | Published, scope to your trusted network |
| `8443` | Client-proxy (consumer information system) HTTPS | Published, scope to your trusted network |

Do not publish PostgreSQL (`5432`) externally. Restrict the Admin UI and health endpoint to your authorized administrator/monitoring network rather than binding them to `0.0.0.0`.

**Reaching the loopback-bound Admin UI (`4000`) from a remote administration workstation.** The validated Compose scaffold in §4 binds `4000`/`5588` to `127.0.0.1`, meaning only processes on the Docker host itself can connect directly; this is intentional, not a defect to work around by rebinding to `0.0.0.0`. To reach the Admin UI securely from your own workstation, use an SSH local port forward to the host, explicitly binding the local side to the loopback interface too, then browse to the forwarded local port:

```bash
ssh -N -L 127.0.0.1:4000:127.0.0.1:4000 <ADMIN_OS_USER>@<DOCKER_HOST>
```

(`-N` forwards only, without opening a remote shell; the explicit `127.0.0.1:` on the local side of `-L` keeps the forwarded port bound to your own workstation's loopback interface too, not every interface it has.) Leave that session running, then browse to `https://127.0.0.1:4000` on your own workstation; the connection is tunneled over SSH to the host's loopback interface, never exposed on any other network interface. Add `-L 127.0.0.1:5588:127.0.0.1:5588` to the same command if your monitoring tooling also needs the health endpoint this way. Do not substitute a Compose port-binding change (e.g. `0.0.0.0:4000:4000`) for this tunnel as a convenience; that removes the loopback restriction for every host network interface, not just for your own access.

**The SSH tunnel secures the network path only; it does not verify the Admin UI's TLS certificate for you.** The certificate your browser sees at `https://127.0.0.1:4000` is the one generated locally at the container's first initialization (§5), self-signed and not issued by a certificate authority your browser already trusts; your browser will show a certificate warning for it regardless of the tunnel. **Confirming you reached the intended `<DOCKER_HOST>` through the SSH destination you specified is not certificate verification; it only confirms the network path, not the certificate presented at the end of it.** Before accepting the warning, verify the certificate's actual fingerprint through a trusted administrative channel independent of the browser connection you are verifying, for example by connecting directly on the Docker host itself (the same access already used to deploy this container), not through the tunnel being checked:

```bash
openssl s_client -connect 127.0.0.1:4000 -servername <SECURITY_SERVER_FQDN_OR_IP> </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256
```

Compare that fingerprint, character for character, against the one your browser shows for the certificate before accepting it; only accept the warning once they match. Do not instruct other administrators to simply dismiss or ignore future certificate warnings on this same URL as a matter of habit; an unexpected change in the certificate after the first connection is itself a reason to stop and re-verify the fingerprint, not to click through again.

**Docker's own port publishing is independent of your host firewall, and must be established before the containers start and verified again after, not assumed.** Docker manipulates `iptables`/`nftables` rules directly to implement the `ports:` mappings above, and on many hosts this takes effect regardless of `ufw`/`firewalld` rules configured through the normal OS firewall tooling; a port you believe is blocked at the OS firewall layer can still be reachable because Docker published it directly. Establish your Docker-aware network access restrictions (host firewall rules that account for Docker's own `iptables`/`nftables` behavior, not rules written as if Docker were not present) before running §11's `up -d` steps, not afterward as cleanup.

After startup, verify what is actually exposed, from both sides:

```bash
docker port camdx-security-server
sudo ss -tlnp | grep -E ':(4000|5500|5577|5588|8080|8443)\b'
```

Then test from **both** an authorized source network and an unauthorized one, not only one or the other: from a host on your authorized administration/monitoring network, confirm `4000`/`5588` are reachable (directly, or through the SSH tunnel above) and `5500`/`5577` (and `8080`/`8443` if used) are reachable as intended; separately, from a host on a network that should **not** have access, confirm the same ports are *not* reachable. A port that is unreachable from one arbitrary external host is not proof it is correctly restricted from every unauthorized network; testing only the authorized side, or only the unauthorized side, is not sufficient either. Do not rely on the Compose file's port-binding syntax alone as proof of what is actually exposed in production; verify it from both directions.

## 10. Secrets handling

Never place real secrets directly in a committed compose file. Use two separate, `chmod 600`, git-ignored `.env` files:

```bash
# postgres/.env - chmod 600, never committed
POSTGRES_PASSWORD='REPLACE_WITH_POSTGRES_SUPERUSER_PASSWORD'
```

```bash
# security-server/.env - chmod 600, never committed
XROAD_DB_PWD='REPLACE_WITH_POSTGRES_SUPERUSER_PASSWORD'
XROAD_ADMIN_USER='REPLACE_WITH_ADMIN_USERNAME'
XROAD_ADMIN_PASSWORD='REPLACE_WITH_ADMIN_PASSWORD'
XROAD_TOKEN_PIN='REPLACE_WITH_SOFTWARE_TOKEN_PIN'
```

```bash
chmod 600 postgres/.env security-server/.env
```

`POSTGRES_PASSWORD` and `XROAD_DB_PWD` must initially be set to the identical value; both refer to the same PostgreSQL superuser role. Keep them consistent after any rotation (§6).

Use single-quoted values (`KEY='value'`) in both `.env` files if a secret contains `$` or `#`; Compose's dotenv parser only treats single-quoted values as fully literal. Populate `.env` non-interactively (for example, reading from `read -rs` and writing with `printf`) rather than with an interactive editor, to avoid introducing hidden control characters into a secret value.

## 11. Deployment sequence

Run every command below from the deployment root, the directory that directly contains the `postgres/` and `security-server/` subdirectories.

1. Complete §2 to §4 (host prerequisites, image pull and verification, deployment directory and the two `compose.yaml` files created as §4 describes).
2. Create `postgres/.env`, populate `POSTGRES_PASSWORD`, `chmod 600`.
3. Create `security-server/.env`, populate `XROAD_DB_PWD`, `XROAD_ADMIN_USER`, `XROAD_ADMIN_PASSWORD`, `XROAD_TOKEN_PIN`, `chmod 600`. `XROAD_DB_PWD` must initially match `POSTGRES_PASSWORD`.
4. Validate the PostgreSQL compose file's variable interpolation:
   ```bash
   docker compose --env-file postgres/.env -f postgres/compose.yaml config -q
   ```
   A clean exit means the `.env` file resolved correctly.
5. Start PostgreSQL:
   ```bash
   docker compose --env-file postgres/.env -f postgres/compose.yaml up -d
   ```
6. Confirm PostgreSQL is healthy before proceeding:
   ```bash
   docker compose --env-file postgres/.env -f postgres/compose.yaml ps
   ```
7. Validate the Security Server compose file's variable interpolation:
   ```bash
   docker compose --env-file security-server/.env -f security-server/compose.yaml config -q
   ```
8. Start the Security Server:
   ```bash
   docker compose --env-file security-server/.env -f security-server/compose.yaml up -d
   ```
9. Proceed to §12's readiness checks before handing off to Initial Configuration.

## 12. Verify

Before [Initial Configuration](../initial-configuration.md) (does not require the software token to be initialized):

```bash
docker compose --env-file security-server/.env -f security-server/compose.yaml ps
docker inspect camdx-security-server --format '{{.RestartCount}}'
docker exec camdx-security-server supervisorctl status
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:5588/
curl -sk -o /dev/null -w '%{http_code}\n' https://127.0.0.1:4000/
```

Expect the container `running`, `RestartCount` `0`, the expected Supervisor programs `RUNNING` (`postgres` correctly `STOPPED` if using the external-DB pattern), and both `curl` checks returning `200`. Also confirm the PostgreSQL container shows `healthy`.

```bash
docker inspect camdx-security-server --format '{{json .Mounts}}'
```

Confirm `/etc/xroad` is backed by the named volume (`camdx-security-server-etc-xroad`), not the container's writable layer.

After [Initial Configuration](../initial-configuration.md) is complete:

```bash
docker exec camdx-security-server signer-console list-tokens
```

Expect the token to show `OK, writable, available, active`, with no `USER_PIN_INCORRECT` in recent `docker logs`.

## 13. Restart, recreate, and reboot

| Event | What happens | Notes |
|---|---|---|
| Container restart (`docker restart`, or after a Docker daemon restart) | Same container ID; `docker logs` history persists | Identity, certificates, registration, token auto-unlock, and global configuration remain intact |
| Container recreation (`docker compose up -d --force-recreate`) | New container ID; `docker logs` and `/var/log/supervisor` are lost | Named-volume-backed state (`/etc/xroad`, external PostgreSQL data) persists, provided the volumes from §4/§5 are used |
| Host reboot | Docker daemon restarts; containers with `restart: unless-stopped` come back automatically | Existing container, not recreated |

**Confirmed by recreation testing, for the recommended pattern only (external PostgreSQL, persistent `/etc/xroad` as in §4):** Security Server identity, the configuration anchor, administrator authentication, automatic software-token activation, and Admin UI accessibility were all retained after a container recreation. This result is specific to that exact pattern; do not extrapolate it to a cross-version image upgrade (7.8.2 to 7.8.3 container upgrade/rollback remains untested; contact CamDX before attempting one) or to the embedded-PostgreSQL path (§6), which was not covered by this recreation test.

Do not assume persistence across recreation merely because restart or reboot succeeded; recreation is a materially different event (new container ID, ephemeral layer discarded).

## 14. Continue

**Deployment is complete. Member/CamDX registration is not, and neither is production acceptance.**

Continue to [Initial Configuration](../initial-configuration.md) to connect this Security Server to your member identity and complete registration. Once registration is complete, complete the [Container Production Hardening Checklist](./production-hardening-checklist.md) before any production handoff.

## 15. Deployment failed?

See [`../troubleshooting/README.md`](../troubleshooting/README.md). Preserve the exact error text/code before contacting CamDX.

## 16. References

- [`../network-requirements.md`](../network-requirements.md), [`../initial-configuration.md`](../initial-configuration.md), [`../troubleshooting/README.md`](../troubleshooting/README.md).
