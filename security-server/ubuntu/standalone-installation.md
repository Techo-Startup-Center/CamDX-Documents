# Install CamDX Security Server on Ubuntu

**Supported:** Ubuntu 24.04 LTS, Ubuntu 22.04 LTS, amd64, CamDX 7.8.3

This guide gets a fresh Security Server installed and ready for [Initial Configuration](../initial-configuration.md). It does not configure your member identity, Security Server Code, token, keys, certificates, or registration. That is a separate step, covered there.

## 1. Before you start

- A fresh, supported Ubuntu host (22.04 or 24.04, amd64), not an existing Security Server.
- Root/sudo access.
- The Security Server's FQDN/DNS prepared, if you have one ready.
- A synchronized system clock.
- CamDX connectivity and firewall rules prepared, see [`../network-requirements.md`](../network-requirements.md).
- Your onboarding information at hand for the next step (Member Class, Member Code, Security Server Code, Subsystem Code(s), all provided or confirmed by CamDX, not chosen by you).

## 2. Get the documentation repository and installer

Prerequisite: `git` installed on this host (`sudo apt-get install -y git` if not already present). Installing `git` itself depends on this host's own trusted Ubuntu repositories (the standard `archive.ubuntu.com`/`security.ubuntu.com` sources, or your organization's approved mirror) already being functional; this is a separate, ordinary APT operation, not anything CamDX-specific.

**If `apt-get install git` (or any `apt-get update`/`install` on this host) fails with an error naming a CamDX repository source or key, do not bypass signature verification to get past it** (do not add `--allow-unauthenticated`, do not disable `gpgcheck`/`signed-by`, do not remove the key requirement). This indicates a broken or stale CamDX repository configuration left over from a prior attempt, not a problem with `git` or Ubuntu's own repositories. Apply the same safe remediation the installer itself applies to this exact condition, scoped to what the offending file actually contains: **if it is a dedicated CamDX source file** (typically under `/etc/apt/sources.list.d/`, containing only CamDX entries), back up and move the whole file outside the active APT sources directory, without deleting the referenced signing keyring, then retry. **If instead it is a shared source file that also contains unrelated, legitimate repository entries**, do not move or remove the whole file; preserve those unrelated entries and disable only the offending CamDX entry or stanza within it (comment it out, or remove only that stanza from a deb822 file), leaving the rest of the file and its other repositories intact, then retry. This is the same fail-closed principle the installer's own pre-existing-source check applies in §3 below; resolve it here the same way rather than working around it.

Clone the published repository, explicitly specifying its `main` branch, which carries the current, released documentation and installer; do not use an older branch or a downloaded single-file copy of the script:

```bash
git clone --branch main https://github.com/Techo-Startup-Center/CamDX-Documents.git
cd CamDX-Documents/security-server/scripts
```

All commands below assume this directory (`security-server/scripts` inside the clone) as your working directory. The installer still performs its own full trusted-repository verification (signing-key fingerprint check, repository-specific `signed-by` configuration) when it runs; cloning this documentation repository over HTTPS is a separate, ordinary `git` operation and does not substitute for, weaken, or bypass that verification.

## 3. Recommended installation

From the working directory established above, run a read-only readiness check first, before making any change:

```bash
sudo bash ./install-ubuntu.sh --preflight
```

**Resolve every `FAIL` this reports before proceeding.** Preflight makes no change to this host; it only reports what the real run would encounter, including the same fail-closed checks described in §2 above (an existing installer-owned CamDX repository file, an existing or partial Security Server, an unsupported platform). Do not run the real installation while a blocking `FAIL` is still outstanding; resolve it, then re-run `--preflight` to confirm it is clear.

Once preflight is clear, run the real installation:

```bash
sudo bash ./install-ubuntu.sh
```

The script will:
- confirm this host is a supported platform and architecture;
- refuse to continue if a Security Server is already installed here, or if the host's X-Road package/`/etc/xroad` state is partial or ambiguous;
- ask for (or accept via `--admin-user`) the administrator account to use for the Admin UI. If that account does not already exist, you will be asked to set its OS password interactively (it authenticates through this host's normal PAM login, the same as any other account). If it already exists, it is used as-is and its password is never changed;
- verify the CamDX repository signing key, configure the repository, and confirm both the exact expected package version and that it is actually being offered by the CamDX repository (not a conflicting source) before installing anything;
- install the Security Server with a local database and local Operational Monitoring (CamDX's default path).

Run `bash ./install-ubuntu.sh --help` for all options.

If your environment cannot use the supported installer, contact CamDX before performing a manual installation.

## 4. Verify

```bash
sudo ./camdx-ss-check
```

Expected output ends with:

```text
Summary: PASS=... WARN=0 FAIL=0 SKIP=...

READY FOR INITIAL CONFIGURATION
```

If it instead reports `ACTION REQUIRED`, resolve the listed `FAIL` items before continuing, see [Installation failed?](#7-installation-failed) below.

## 5. Admin UI

```text
https://<SECURITY_SERVER_FQDN_OR_IP>:4000
```

Access should be limited to your authorized administration network, see [`../network-requirements.md`](../network-requirements.md).

## 6. Continue

**Installation is complete. Member/CamDX registration is not.**

Continue to [Initial Configuration](../initial-configuration.md) to connect this Security Server to your member identity and complete registration.

## 7. Installation failed?

See the [Troubleshooting index](../troubleshooting/README.md). Preserve the exact error text/code before contacting CamDX.

## 8. References

- [`../network-requirements.md`](../network-requirements.md), [`../initial-configuration.md`](../initial-configuration.md), [`../troubleshooting/README.md`](../troubleshooting/README.md).
- [`../scripts/install-ubuntu.sh`](../scripts/install-ubuntu.sh), [`../scripts/camdx-ss-check`](../scripts/camdx-ss-check).
