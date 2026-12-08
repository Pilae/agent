# pilae

`pilae` is the agent that connects a server to [Pilae](https://pilae.com): it installs, exposes, backs up and updates
the apps of a Pilae workspace on that server.

This repository holds **releases only**: the `pilae` archives, their `SHA256SUMS`, `install.sh` and, from the first
release on, the customer documentation (`docs/`) and the description of the local API (`api/local/v1/openapi.yaml`).
The source code is private and the binaries are not open source ([LICENSE](LICENSE)). Every file here is written by
Pilae's release workflow; pull requests are not accepted.

## Install

Get a connect token in the Pilae console (**Servers → Connect a server**), then run on the server:

```sh
curl -fsSL https://get.pilae.com | sudo sh -s -- --token pilae_connect_…
```

| Requirement | Value |
|---|---|
| Operating system | Debian 12, Debian 13 or Ubuntu 24.04 LTS, on a VM or a physical server (systemd as PID 1; containers and WSL are not supported) |
| Architecture | `amd64` or `arm64` |
| User | `root`, or a user who can run `sudo` |
| Network | HTTPS (port 443) to `github.com` and `release-assets.githubusercontent.com`, directly or through a proxy |
| Commands | `curl`, `tar`, `gzip`, `sha256sum`, `mktemp`, `systemctl`, `dpkg` |

`https://get.pilae.com` serves the `install.sh` of the current stable release. The script downloads the archive for
the server's architecture and the release's `SHA256SUMS` from this repository's releases, checks the archive against
it, and installs nothing when they differ.

### Other ways to run it

| Use | Command |
|---|---|
| Root shell, cloud-init `runcmd` | `curl -fsSL https://get.pilae.com \| sh -s -- --token pilae_connect_…` |
| Token kept out of the command line | `read -rs PILAE_CONNECT_TOKEN && export PILAE_CONNECT_TOKEN && curl -fsSL https://get.pilae.com \| sudo --preserve-env=PILAE_CONNECT_TOKEN sh` |
| Token in a file (configuration management) | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --token-file /root/pilae-token` |
| Reconnect a server that still holds an identity (restored snapshot, copy to keep): the console's Reconnect line | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --replace --token pilae_connect_…` |
| Network with a proxy and TLS inspection (drop the proxy options without a proxy, the CA options without inspection) | `curl -fsSL --proxy http://proxy.corp.example:3128 --cacert /etc/ssl/corp-ca.pem https://get.pilae.com \| sudo sh -s -- --token pilae_connect_… --https-proxy http://proxy.corp.example:3128 --ca-file /etc/ssl/corp-ca.pem` |
| Check only: run the checks, change nothing | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --preflight` |
| Check only, with a token: also checks the token, which stays unused | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --preflight --token pilae_connect_…` |
| Pinned version | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --token pilae_connect_… --version 1.0.0` |
| `get.pilae.com` blocked or down | `curl -fsSL https://github.com/Pilae/agent/releases/download/v1.0.0/install.sh \| sudo sh -s -- --token pilae_connect_…` |
| Uninstall `pilae`, keep the apps | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --uninstall` |

A token passed with `--token` is visible to other local users (`ps`) until the install redeems it, usually within a
minute; it is single use. On a server with other local users, use the environment or the `--token-file` variant.

### Flags

Each flag has an environment variable twin; the flag wins.

| Flag | Variable | Meaning |
|---|---|---|
| `--token <t>` | `PILAE_CONNECT_TOKEN` | Connect token from the console |
| `--token-file <path>` | `PILAE_INSTALL_TOKEN_FILE` | File holding the token (first line; owned by root, not world-readable) |
| `--version <semver>` | `PILAE_INSTALL_VERSION` | Version to install instead of the script's own |
| `--ca-file <path>` | `PILAE_CA_FILE` | PEM bundle of extra trusted roots |
| `--https-proxy <url>` | `HTTPS_PROXY`, `https_proxy` | Outbound proxy |
| `--no-proxy <list>` | `NO_PROXY`, `no_proxy` | Proxy exclusions |
| `--preflight` | `PILAE_INSTALL_PREFLIGHT=1` | Run the checks, change nothing, consume nothing |
| `--replace` | `PILAE_INSTALL_REPLACE=1` | Let the token replace an identity still on the server |
| `--uninstall` | `PILAE_INSTALL_UNINSTALL=1` | Remove `pilae`, keep the apps |
| `--yes` | `PILAE_INSTALL_YES=1` | Skip confirmations |

An unknown flag stops the script. Running the line again on a connected server without a token repairs the
installation.

## Check a download by hand

The install line trusts HTTPS and Pilae's GitHub accounts. To check a release yourself before running anything,
download its files and compare the digests. Example for version `1.0.1` on `amd64`:

```sh
# 0. Download the archive and the script of the release
curl -fsSLO https://github.com/Pilae/agent/releases/download/v1.0.1/pilae_1.0.1_linux_amd64.tar.gz
curl -fsSLO https://github.com/Pilae/agent/releases/download/v1.0.1/install.sh
# 1. The archive matches its release's checksums
curl -fsSLO https://github.com/Pilae/agent/releases/download/v1.0.1/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
# 2. The index lists the same digest
curl -fsSL https://raw.githubusercontent.com/Pilae/releases/main/releases.json | grep pilae_1.0.1_linux_amd64
```

Step 1 must print `OK` for every file you downloaded. Step 2 shows the release index's entry for the archive: its
SHA-256 must equal the archive's line in `SHA256SUMS`. Then run the checked script with `sudo sh install.sh --token …`
(same flags as above).

If a digest does not match, do not install, and write to [security@pilae.com](mailto:security@pilae.com)
([SECURITY.md](SECURITY.md)).

## Releases

Each version `v<version>` is a GitHub Release of this repository with:

| Asset | Content |
|---|---|
| `pilae_<version>_linux_amd64.tar.gz`, `pilae_<version>_linux_arm64.tar.gz` | The `pilae` binary, its systemd unit files (`units/`), `LICENSE`, `README.md` |
| `pilae_<version>_linux_<arch>.sbom.cdx.json` | CycloneDX SBOM of each archive |
| `install.sh` | The installer of this version |
| `state-formats.json` | The on-disk state formats this version writes |
| `SHA256SUMS` | The SHA-256 of every asset of the release |
| Other archives with their SBOMs | Programs Pilae runs on its own servers; never installed on yours |

- An asset is never replaced once published: a fix is a new version.
- A version is published as a pre-release; once it becomes stable, it loses the pre-release flag and becomes GitHub's
  "latest".
- A withdrawn version keeps its assets; its title ends with ` (withdrawn)` and its notes say why.
- Connected servers receive new versions through Pilae's rollouts.

## Security

Report vulnerabilities privately to [security@pilae.com](mailto:security@pilae.com), never in a public issue. See
[SECURITY.md](SECURITY.md).

## Licence

The binaries and the other files of this repository and its releases: see [LICENSE](LICENSE).
