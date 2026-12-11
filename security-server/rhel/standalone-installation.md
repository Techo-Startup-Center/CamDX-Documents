# CamDX Security Server - RHEL Standalone Installation

**Supported:** RHEL 9, x86_64, CamDX 7.8.3

This document is for a fresh installation onto a new host only. If this is an existing CamDX Security Server, do not use this fresh-install procedure. Contact CamDX for coordinated migration guidance. This document does not cover High Availability; if your organization requires HA, contact CamDX before deployment.

This guide gets a fresh Security Server installed and ready for [Initial Configuration](../initial-configuration.md). It does not configure your member identity, Security Server Code, token, keys, certificates, or registration, that is a separate step, covered there.

## 1. Before you start

- Hardware: 2 vCPU, 4 GB RAM, 100 GB disk, 100 Mbps network.
- Outbound HTTPS access to `repository.camdx.gov.kh`, plus your normal RHEL 9 BaseOS/AppStream repository access for dependency resolution.
- A synchronized system clock (checked in §2).
- CamDX connectivity and firewall rules prepared, see [`../network-requirements.md`](../network-requirements.md).
- Your onboarding information at hand for Initial Configuration (Member Class, Member Code, Security Server Code, Subsystem Code(s), all provided or confirmed by CamDX, not chosen by you).
- A non-`xroad` administrator account will be created during this procedure (§5), before any X-Road service is first started.

## 2. OS, architecture, and time check

```bash
. /etc/os-release
printf '%s\n' "$ID"
printf '%s\n' "$VERSION_ID"
uname -m
```

- `$ID` must be `rhel`.
- `$VERSION_ID` must begin with `9`.
- `uname -m` must print `x86_64`.

Stop if any of these do not match; do not continue on an unsupported release or architecture.

```bash
timedatectl status
```

Confirm `System clock synchronized: yes` and an active NTP/chrony service before proceeding past package installation. If this deployment uses `chrony`:

```bash
chronyc tracking
chronyc sources -v
```

This guide does not specify which NTP server or pool to use; that is your own infrastructure decision.

SELinux: this procedure does not require, and does not instruct, disabling SELinux.

```bash
getenforce
```

Confirm this returns `Enforcing` before proceeding.

## 3. Repository setup

### 3.0 Dependency repository availability gate

CamDX's own repository (configured below in §3.3) carries only the CamDX packages themselves. Every dependency, including `crudini` (via EPEL, §3.2) and `postgresql-server` (used by `xroad-database-local`, §5), must resolve from your trusted RHEL BaseOS/AppStream repositories, or your organization's approved institutional mirror providing equivalent content. Confirm this now, before configuring anything CamDX-specific, so a missing or misconfigured base dependency source produces a clear, early signal here rather than a confusing failure several steps later.

```bash
sudo dnf repolist --enabled
```

Confirm a BaseOS-equivalent and an AppStream-equivalent repository both appear and are enabled. Repository IDs vary by registration method (Red Hat Subscription Management, Satellite, an approved institutional mirror, etc.); this guide does not require a specific repository ID, only that both categories of content are actually configured.

```bash
sudo dnf repoquery --qf '%{name} %{version} %{reponame}\n' postgresql-server
```

Expected result: at least one line, naming a BaseOS/AppStream (or approved mirror) repository as the source. More than one line is not itself a problem (for example, a registered host and an enabled local mirror can both legitimately offer the same package); the check fails only if the command returns nothing or an error. `postgresql-server` is a real dependency this installation requires later (§5, pulled in by `xroad-database-local`), so this is a concrete, early signal that base dependency access is configured.

**This is a reachability signal, not final proof that the complete installation will resolve.** The authoritative proof is §4's full transaction preview, after EPEL (§3.2) and the CamDX repository (§3.3) are both configured; §3.0 exists only to catch a missing/misconfigured BaseOS/AppStream source early, before you spend time on the later steps.

**STOP** if `dnf repolist --enabled` is missing either category, or the `repoquery` above returns nothing or an error. Resolve your BaseOS/AppStream (or approved mirror) access before continuing to §3.1.

```bash
sudo dnf install -y curl gnupg2
```

### 3.1 Signing key

The RHEL RPM signing key is different from the Ubuntu APT repository key; do not reuse or conflate them. Expected fingerprint: `B88F7428D21393DFAFCFDC3DA2F01162FAA86C16`.

```bash
set -euo pipefail

EXPECTED_FPR="B88F7428D21393DFAFCFDC3DA2F01162FAA86C16"
KEY_URL="https://repository.camdx.gov.kh/repository/camdx-anchors/api/gpg/key/0xFAA86C16-pub.asc"

WORKDIR="$(mktemp -d)"
trap 'rm -rf "$WORKDIR"' EXIT
install -d -m 0700 "$WORKDIR/gnupg-home"

curl -fsSL "$KEY_URL" -o "$WORKDIR/camdx-rhel-key.asc"

gpg --homedir "$WORKDIR/gnupg-home" --no-default-keyring --batch --quiet \
    --import "$WORKDIR/camdx-rhel-key.asc"

ACTUAL_FPR="$(gpg --homedir "$WORKDIR/gnupg-home" --no-default-keyring --batch \
    --with-colons --list-keys \
  | awk -F: '$1=="fpr"{print $10; exit}')"

if [ "$ACTUAL_FPR" != "$EXPECTED_FPR" ]; then
  echo "CamDX RHEL signing key fingerprint MISMATCH, expected $EXPECTED_FPR, got $ACTUAL_FPR" >&2
  echo "STOP: do not trust or import this key." >&2
  exit 1
fi

echo "CamDX RHEL signing key fingerprint verified: $ACTUAL_FPR"

sudo install -d -m 0755 /etc/pki/rpm-gpg
sudo install -m 0644 "$WORKDIR/camdx-rhel-key.asc" /etc/pki/rpm-gpg/RPM-GPG-KEY-camdx-rhel9

sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-camdx-rhel9
```

### 3.2 EPEL, or an approved equivalent mirror

A package dependency (`crudini`) is not shipped in RHEL 9's BaseOS or AppStream repositories; it is typically provided by EPEL, or by your organization's approved institutional mirror providing equivalent content under its own repository ID.

```bash
sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
```

If your organization instead uses an approved EPEL-equivalent mirror, configure it according to your own institutional procedure in place of the command above. This guide does not require that repository's ID or name to contain "epel"; what matters is that the dependency below actually resolves, not which repository ID serves it.

Confirm the dependency itself actually resolves, regardless of which repository serves it:

```bash
sudo dnf repoquery --qf '%{name} %{version} %{reponame}\n' crudini
```

**STOP** if this returns nothing or an error. Do not require the printed `reponame` to contain "epel"; any trusted, enabled repository actually serving `crudini` satisfies this check. Do not continue to §3.3 with this dependency unresolved; `crudini` is required by the CamDX packages installed in §5.

### 3.3 CamDX repository

```bash
sudo tee /etc/yum.repos.d/camdx.repo <<'EOF'
[camdx-rhel9]
name=CamDX Security Server repository for RHEL 9
baseurl=https://repository.camdx.gov.kh/repository/camdx-release-rpm/rhel/9/7.8.3
enabled=1
gpgcheck=1
repo_gpgcheck=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-camdx-rhel9
metadata_expire=86400
EOF

sudo dnf clean all
sudo dnf makecache
```

**What `gpgcheck=1`/`repo_gpgcheck=0` actually verify:** `gpgcheck=1` makes `dnf` check each individual RPM's own embedded GPG signature, against the key imported into `/etc/pki/rpm-gpg/RPM-GPG-KEY-camdx-rhel9` in §3.1, before installing it; this is the actual package-integrity guarantee, applied per package. `repo_gpgcheck=0` means `dnf` does not separately verify a detached GPG signature over this repository's own metadata (`repomd.xml`); metadata transport integrity instead relies on HTTPS/TLS to this repository's origin, not an additional repository-level signature. This does not weaken the per-package guarantee `gpgcheck=1` provides; it means the metadata-fetch step itself has one less independent check than a repository that also publishes signed metadata.

## 4. Pre-install check

```bash
dnf info xroad-securityserver
```

The output must show `Version: 7.8.3`, `Release: 1.el9`, from your configured CamDX repository. If the candidate does not resolve to `7.8.3-1.el9`, stop. Check for a stale or conflicting repository entry under `/etc/yum.repos.d/`, correct it, run `sudo dnf clean all && sudo dnf makecache` again, and re-check.

```bash
sudo dnf install --assumeno xroad-database-local xroad-securityserver
```

This is the authoritative proof that the complete installation transaction resolves, not just one dependency: `--assumeno` prints the full transaction (every package that would be installed, including every BaseOS/AppStream/EPEL dependency), then cancels it without making any change. **A nonzero exit code here is expected, but it is not by itself proof that dependency resolution succeeded.** `dnf` exits nonzero both when `--assumeno` cancels a transaction it successfully resolved, and when it hits a genuine dependency error before ever reaching a transaction summary; the exit code alone does not distinguish these two outcomes. The actual requirement is both of the following together, not either alone: a real "Installing:"/"Installing dependencies:" transaction summary is printed (not an error in its place), **and** the command then reports the expected cancellation (`Operation aborted` or equivalent, since you answered no). **STOP** on a dependency-resolution error reported before any transaction summary appears; do not treat that nonzero exit the same as a successfully previewed-then-cancelled transaction.

Once a valid transaction summary has printed, read it; a nonzero exit code alone is not the check. `xroad-database-local` and `xroad-securityserver` pull in several other `xroad-*` packages (for example `xroad-base`, `xroad-proxy`, and any `xroad-addon-*` packages this deployment needs); `dnf info` above only confirmed one of them. Scan the printed transaction summary and confirm every `xroad-*` entry shows version `7.8.3`, release `1.el9` (the full `7.8.3-1.el9` approved version, not version alone), and a repository column naming your configured CamDX repository, not a stale or unexpected source; a transitively-pulled package resolving from the wrong repository or version would not necessarily produce a nonzero exit code or an error message, since the transaction can still resolve successfully against the wrong source. If `dnf` instead reports a dependency error before reaching the transaction summary, stop and recheck §3 (§3.0's BaseOS/AppStream signal and §3.2's EPEL/`crudini` confirmation were early signals only; this is the real test).

## 5. Install

```bash
sudo dnf install xroad-database-local xroad-securityserver
```

Do not install any HA-only component (a dedicated `serverconf` replication cluster, external load balancer) as part of this standalone procedure.

Create the administrator account **before** starting any X-Road service for the first time:

```bash
sudo xroad-add-admin-user camdx-systemadmin
```

(Use any name except `xroad`, which is reserved for the X-Road system user.)

- **If the account does not already exist**, `xroad-add-admin-user` creates it and then runs the standard `passwd` prompt interactively, asking you to set its password on the spot. Run this command from an interactive terminal; the password you set here is what you will use to log into the Admin UI.
- **If the account already exists**, `xroad-add-admin-user` only adds it to the required groups. It does not touch the existing password; log in with whatever password that account already has.

Start the X-Road services:

```bash
sudo systemctl start xroad-base xroad-signer xroad-confclient xroad-proxy xroad-proxy-ui-api xroad-monitor xroad-addon-messagelog
```

If you create or add an administrator account after `xroad-proxy-ui-api` is already running, restart it so it picks up the new group membership:

```bash
sudo systemctl restart xroad-proxy-ui-api
```

Local Operational Monitoring (the default, standard standalone configuration). Confirm its version and provenance first, the same way §4 did for the core packages; this package is installed separately and was not covered by that earlier transaction preview:

```bash
dnf info xroad-addon-opmonitoring
```

Expected result: `Version: 7.8.3`, `Release: 1.el9`, from your configured CamDX repository. **STOP** if the candidate does not resolve to `7.8.3-1.el9` from that repository; resolve the same way §4 describes (check for a stale/conflicting repository entry, `sudo dnf clean all && sudo dnf makecache`, re-check) before continuing.

```bash
sudo dnf install --assumeno xroad-addon-opmonitoring
```

**A nonzero exit code here is expected, but it is not by itself proof that dependency resolution succeeded** (the same distinction §4 makes for the core packages): require both a valid transaction summary and the expected cancellation together, not either alone, and **STOP** on a dependency-resolution error reported before any summary appears. Once a valid summary has printed, read it: confirm `xroad-addon-opmonitoring` itself, and any further `xroad-*` dependency it pulls in, show version `7.8.3`, release `1.el9` (the full `7.8.3-1.el9` approved version), from your configured CamDX repository.

```bash
sudo dnf install xroad-addon-opmonitoring
sudo systemctl restart xroad-opmonitor
sudo systemctl restart xroad-proxy
```

Both restarts above are required on RHEL for a fresh installation.

If your deployment needs a remote/external Operational Monitoring or a remote/external PostgreSQL topology, contact CamDX before deployment.

## 6. Firewall

RHEL 9 ships with `firewalld` enabled by default. Do not disable it, and do not open these ports to an entire zone. Restrict every rule to this deployment's actual authorized network:

```bash
# Replace <ZONE> and <ADMIN_CIDR>, <AUTHORIZED_PEER_CIDR> with this deployment's
# actual values before running.
#
# <ADMIN_CIDR> is your own organization's approved administration network,
# not a CamDX-published address; set it according to your own internal policy.
#
# <AUTHORIZED_PEER_CIDR> is the peer Security Server address range applicable
# to this deployment; confirm it through your CamDX onboarding/connectivity
# information, not from this guide.

sudo firewall-cmd --zone=<ZONE> \
  --add-rich-rule='rule family="ipv4" source address="<ADMIN_CIDR>" port port="4000" protocol="tcp" accept' \
  --permanent

sudo firewall-cmd --zone=<ZONE> \
  --add-rich-rule='rule family="ipv4" source address="<AUTHORIZED_PEER_CIDR>" port port="5500" protocol="tcp" accept' \
  --permanent

sudo firewall-cmd --zone=<ZONE> \
  --add-rich-rule='rule family="ipv4" source address="<AUTHORIZED_PEER_CIDR>" port port="5577" protocol="tcp" accept' \
  --permanent

sudo firewall-cmd --reload
```

## 7. Verify

```bash
rpm -qa --qf '%{name}\t%{version}-%{release}\n' 'xroad*' | sort
```

Every `xroad*` package should report `7.8.3-1.el9`. If versions are mixed, stop and correct the repository configuration (§3.3/§4) before proceeding.

```bash
systemctl show -p ActiveState -p SubState -p Result --value xroad-base
```

Expect `active`, `exited`, `success`. `xroad-base.service` is a one-shot unit; `active`/`exited` is its correct healthy state, not a failure.

```bash
systemctl is-active xroad-confclient xroad-signer xroad-proxy xroad-proxy-ui-api xroad-monitor xroad-addon-messagelog xroad-opmonitor
```

Expect `active` for every unit listed.

```bash
sudo -u postgres pg_isready
```

Expect `accepting connections`, confirming the local PostgreSQL database is up and reachable.

```bash
systemctl --no-pager --failed
```

Expect no X-Road unit in the failed list.

## 8. Admin UI

```text
https://<SECURITY_SERVER_IP_OR_FQDN>:4000
```

Access should be limited to your authorized administration network, see [`../network-requirements.md`](../network-requirements.md).

## 9. Continue

**Installation is complete. Member/CamDX registration is not.**

Continue to [Initial Configuration](../initial-configuration.md) to connect this Security Server to your member identity and complete registration.

## 10. Installation failed?

See [`../troubleshooting/README.md`](../troubleshooting/README.md). Preserve the exact error text/code before contacting CamDX.

## 11. References

- [`../network-requirements.md`](../network-requirements.md), [`../initial-configuration.md`](../initial-configuration.md), [`../troubleshooting/connectivity.md`](../troubleshooting/connectivity.md).
