# pilae

`pilae` is the agent that connects a server to [Pilae](https://pilae.com) and runs your workspace's apps on it.

It installs, exposes, backs up and updates those apps. This repository holds its published releases and the
[description of its local API](api/local/v1/openapi.yaml). The source is not public; pull requests are not accepted.

## Install

Get a connect token in the [Pilae console](https://console.pilae.com) (**Servers → Connect a server**), then run on
the server:

```sh
curl -fsSL https://get.pilae.com | sudo sh -s -- --token pilae_connect_…
```

| Requirement | Value |
|---|---|
| Operating system | Debian 12, Debian 13 or Ubuntu 24.04 LTS, on a VM or a physical server (systemd as PID 1; containers and WSL are not supported) |
| Architecture | `amd64` or `arm64` |
| Memory | 1 GiB; most apps need 4 GiB |
| Free disk space | 10 GiB where Docker keeps its data (20 GiB recommended), 1 GiB for `/var/lib/pilae` |
| Docker | None needed: the install adds Docker CE. A server with Docker from the distribution, from snap, rootless, or in Swarm mode is refused |
| User | `root`, or a user who can run `sudo` |
| Free local ports | 8443 and 8082 on `127.0.0.1`, and 7380 |
| Network | Outgoing HTTPS (port 443), directly or through a proxy, plus DNS, time and the server's apt sources: see [Outgoing connections](#outgoing-connections) |
| Commands | `curl`, `tar`, `gzip`, `sha256sum`, `mktemp`, `systemctl`, `dpkg` |

The script downloads the archive for the server's architecture and the release's `SHA256SUMS` from this repository's
releases, checks one against the other, and installs nothing when they differ. `pilae` then checks the server before it
uses the token, and stops if a requirement is not met.

A finished install prints `Server connected to Pilae.` with the workspace, the server and its fingerprint. The console
shows the same fingerprint. If the output asks for a confirmation, compare the two before you confirm the server.

### Other ways to run it

| Use | Command |
|---|---|
| Check only: run the checks, change nothing | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --preflight` |
| Check only, with a token: also tests the connection to Pilae; the token stays unused | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --preflight --token pilae_connect_…` |
| Root shell, cloud-init `runcmd` | `curl -fsSL https://get.pilae.com \| sh -s -- --token pilae_connect_…` |
| Token kept out of the command line (bash) | `read -rs PILAE_CONNECT_TOKEN && export PILAE_CONNECT_TOKEN && curl -fsSL https://get.pilae.com \| sudo --preserve-env=PILAE_CONNECT_TOKEN sh` |
| Token in a file (configuration management) | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --token-file /root/pilae-token` |
| Reconnect a server that still holds an identity (restored snapshot, copy to keep): the console's Reconnect line | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --replace --token pilae_connect_…` |
| Network with a proxy and TLS inspection (drop the proxy options without a proxy, the CA options without inspection) | `curl -fsSL --proxy http://proxy.example.com:3128 --cacert /etc/ssl/corp-ca.pem https://get.pilae.com \| sudo sh -s -- --token pilae_connect_… --https-proxy http://proxy.example.com:3128 --ca-file /etc/ssl/corp-ca.pem` |
| Pinned version | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --token pilae_connect_… --version <version>` |
| `get.pilae.com` blocked or down | `curl -fsSL https://github.com/Pilae/agent/releases/latest/download/install.sh \| sudo sh -s -- --token pilae_connect_…` |
| Repair a connected server; an older `pilae` is updated | `curl -fsSL https://get.pilae.com \| sudo sh` |
| Uninstall `pilae`, keep the apps | `curl -fsSL https://get.pilae.com \| sudo sh -s -- --uninstall` |

- A token passed with `--token` is visible to other local users (`ps`) until the install redeems it. It is single use.
  On a server with other local users, use the environment or the `--token-file` variant.
- `--version` chooses the version to install; it does not stop later updates. Check first that the version is not
  [withdrawn](#releases), and not below the `minVersion` of `production` in the
  [release index](https://github.com/Pilae/releases).

## Options

Each option has an environment variable; the option wins. An unknown option stops the script. The
[error reference](docs/errors.md) explains the code a failed command prints.

| Option | Variable | Meaning |
|---|---|---|
| `--token <token>` | `PILAE_CONNECT_TOKEN` | Connect token from the console |
| `--token-file <path>` | `PILAE_INSTALL_TOKEN_FILE` | File holding the token (first line; owned by root, not world-readable) |
| `--version <version>` | `PILAE_INSTALL_VERSION` | Version to install instead of the script's own |
| `--ca-file <path>` | `PILAE_CA_FILE` | PEM file of extra trusted roots |
| `--https-proxy <url>` | `HTTPS_PROXY`, `https_proxy` | Outbound proxy |
| `--no-proxy <list>` | `NO_PROXY`, `no_proxy` | Hosts reached without the proxy |
| `--preflight` | `PILAE_INSTALL_PREFLIGHT=1` | Run the checks, change nothing, leave the token unused |
| `--replace` | `PILAE_INSTALL_REPLACE=1` | Let the token replace an identity still on the server |
| `--uninstall` | `PILAE_INSTALL_UNINSTALL=1` | Remove `pilae`, keep the apps |
| `--yes` | `PILAE_INSTALL_YES=1` | Skip the confirmations; `--uninstall` needs it when there is no terminal |

## Check a download by hand

The install line trusts HTTPS and Pilae's GitHub accounts. To check a release before you run anything, download its
files and compare the digests. This example takes the version that `get.pilae.com` installs, on `amd64`:

```sh
# The version, then its archive, script and checksums
VERSION=$(curl -fsSL https://get.pilae.com | sed -n 's/^RELEASE_VERSION=//p')
FILE=pilae_${VERSION}_linux_amd64.tar.gz
for f in "$FILE" install.sh SHA256SUMS; do
  curl -fsSLO "https://github.com/Pilae/agent/releases/download/v$VERSION/$f"
done
# 1. The files match the release's checksums
sha256sum --check --ignore-missing SHA256SUMS
# 2. The release index lists the same digest for the archive
grep "$FILE" SHA256SUMS
curl -fsSL https://raw.githubusercontent.com/Pilae/releases/main/releases.json | grep -A 1 "/$FILE\""
```

- Step 1 prints `OK` for the archive and for `install.sh`.
- Step 2 prints the archive's line of `SHA256SUMS`, then its `url` and `sha256` in the
  [release index](https://github.com/Pilae/releases). The two digests must be equal.
- If a check fails, do not install, and write to [security@pilae.com](mailto:security@pilae.com).

Then run the script you checked, with the same options as above: `sudo sh install.sh --token pilae_connect_…`

These checks show that the files are complete and match what is published in Pilae's two GitHub repositories. The
releases carry checksums, not a separate signature.

## Releases

Each version is a [GitHub release](https://github.com/Pilae/agent/releases) of this repository, tagged `v<version>`:

| File | Content |
|---|---|
| `pilae_<version>_linux_amd64.tar.gz`, `pilae_<version>_linux_arm64.tar.gz` | The `pilae` binary, its systemd unit files (`units/`), `LICENSE`, `README.md` |
| `pilae_<version>_linux_<arch>.sbom.cdx.json` | The software bill of materials of each archive (CycloneDX) |
| `install.sh` | The installer of this version |
| `state-formats.json` | The files that keep this version's state on the server, with their format numbers |
| `SHA256SUMS` | The SHA-256 of every other file of the release |
| Other archives | Programs Pilae runs on its own servers; never installed on yours |

- The release notes list the versions of Docker Engine, containerd, Docker Compose, Traefik, frpc and restic it uses.
- Pilae does not replace a published file: a fix is a new version.
- A release marked **Pre-release** is not the one `get.pilae.com` installs.
- A withdrawn version must not be installed. It keeps its files, its title ends with ` (withdrawn)`, its notes say why,
  and the [release index](https://github.com/Pilae/releases) lists it under `withdrawn`.

## What it changes on the server

The `pilae` service runs as root, because it manages Docker, system packages and the apps. It acts on instructions it
receives from Pilae: the operations requested in your workspace, and the updates Pilae rolls out. You can restrict
updates, restarts and access to logs in `/etc/pilae/policy.toml`; `sudo pilae policy` shows what is in force.

| Where | What |
|---|---|
| `/opt/pilae`, `/usr/local/bin/pilae` | The program and a link to it |
| `/etc/pilae` | Its configuration |
| `/var/lib/pilae`, `/var/lib/pilae-*`, `/var/cache/pilae`, `/var/log/pilae` | State, the apps' files, backup keys, downloads, logs |
| systemd | Units whose names start with `pilae`; the system users `pilae-gate` and `pilae-tunnel` |
| Docker | Docker CE and its Compose plugin at the release's versions, held in apt (a newer Docker CE is kept); logging, live-restore, address pool and proxy keys in `/etc/docker/daemon.json` |
| System settings | Persistent systemd journal; by default, automatic security updates through `unattended-upgrades` in the maintenance window, which replaces the update origins set before; `systemd-timesyncd` when the server has no time service |
| Firewall | One iptables chain that blocks app containers from the cloud metadata addresses `169.254.0.0/16` and `100.100.100.200`, except DNS |

**Restarts.** By default, Pilae may restart the server in its maintenance window, for example when a system update needs
it. To allow only restarts started by a person, put `schemaVersion = 1` and, under `[reboot]`, `automatic = false` in
`/etc/pilae/policy.toml` (owned by root), then run `sudo pilae config reload`.

- `pilae` does not manage or remove containers it did not create, but Docker updates and restarts affect every
  container: a dedicated server is recommended.
- Pilae itself needs no incoming port: exposed apps are reached through connections that the server opens. The ingress
  listens on `127.0.0.1`, the sign-in gate on an internal Docker network, the local API on a Unix socket for root.
- `sudo pilae doctor --footprint` checks the server, then lists the units, files, users, packages and Docker settings
  that `pilae` recorded outside its own directories.

### Outgoing connections

| To | When |
|---|---|
| `get.pilae.com`, `github.com`, `release-assets.githubusercontent.com` | Install, updates, repair |
| `download.docker.com` and the server's own apt sources | Install, Docker and system updates |
| Pilae | Always: `pilae` opens the connection, and receives its work over it |
| Pilae relays, a certificate authority | When an app is exposed |
| Pilae sign-in | When an app is protected by Pilae sign-in |
| Container registries | App installs and updates |
| The backup storage of your workspace | Backups and restores |
| The system's DNS and time servers | Always |

The exact hosts depend on your workspace. The check-only command with a token tests and names them before the install.
On a connected server, `sudo pilae doctor --egress` checks the server, then prints the full list with the ports.

### What it sends to Pilae

The main categories are:

- Facts about the server: host name, system, CPU, memory, disks, time zone, component versions, pending updates.
- The state and resource use of the server and of each app, with its routes, certificates, backups and operations.
- For apps protected by Pilae sign-in: sign-in, sign-out and refusal events, with the user's identifier, the app's
  address, the IP address and, for a sign-in, the browser's user agent.
- When a connector is used on an app: the app's answers to the connector's requests, which can contain the app's data.
- Logs stay on the server: matching lines are sent when logs are read through Pilae.
- With profile reporting: the installed packages, the apps' images, and which app features are in use, as yes or no,
  versions, choices and ranges of counts. To turn it off, set `profiles = false` under `[report]` in
  `/etc/pilae/config.toml`, then run `sudo pilae config reload`.

### Remove it

`--uninstall` disconnects the server from Pilae and removes the program, its units, settings and users. It keeps Docker
and the other packages it installed, the apps with their data, the backup keys, the logs and your
`/etc/pilae/policy.toml`, and prints what it kept. The apps keep running, but every address served through Pilae stops
working, your own domains included.

## Security

Report vulnerabilities privately to [security@pilae.com](mailto:security@pilae.com), never in a public issue: see
[SECURITY.md](SECURITY.md).

## Help

[Contact Pilae](https://pilae.com/contact), or write to [support@pilae.com](mailto:support@pilae.com).

## Licence

Copyright Pilae SA, all rights reserved: see [LICENSE](LICENSE). The binaries are not open source.
