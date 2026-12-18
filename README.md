# nordvpn-meshnet

[![License](https://img.shields.io/github/license/r-sf/nordvpn-meshnet?style=for-the-badge)](https://github.com/r-sf/nordvpn-meshnet/blob/main/LICENSE)
![Build status](https://img.shields.io/github/actions/workflow/status/r-sf/nordvpn-meshnet/docker-image.yml?style=for-the-badge)

> **This is a community project and is not affiliated with or supported by NordVPN.** It runs the official NordVPN client in a container and configures it to join Meshnet.

## What is Meshnet?

Meshnet is a peer-to-peer VPN built into the NordVPN app. It connects your devices in a private network, making it possible to access devices remotely or route traffic through another Meshnet device. See [NordVPN's Meshnet documentation](https://meshnet.nordvpn.com/) for details.

## Images and automated builds

Images are published to the GitHub Container Registry:
```text
ghcr.io/r-sf/nordvpn-meshnet
```

Each image is tagged with the NordVPN client version it contains (for example, `6.2.0`) and the `latest` tag.
Images are built for both AMD64 and ARM64.
| Schedule | What happens |
|---|---|
| Weekly | Check for a new NordVPN client release and publish an image when one is available. |
| Monthly | Rebuild the image to pick up base-image security updates. |

Images are checked before publishing:
| Check | What it verifies |
|---|---|
| ShellCheck | Finds common errors in the container's Bash scripts. |
| Hadolint | Checks Dockerfile quality and best practices. |
| Image build | The container image builds successfully. |
| Login smoke test | The client can log in and join Meshnet. |
| Repeated login smoke test | The client can log in and rejoin Meshnet after logging out. |

## Requirements
- A NordVPN account. A free account can enable Meshnet.
- The host must provide the required `iptables` libraries and kernel modules.
- The container needs the `NET_ADMIN` and `NET_RAW` capabilities to create its tunnel interface.
- A NordVPN access token to authenticate the client.

The container makes outgoing connections and does not need ports published for typical Meshnet use. Other use cases may need additional network configuration.

## Quick start
Example configurations are available for [Docker Compose](https://github.com/r-sf/nordvpn-meshnet/tree/main/examples/docker-compose) and [Kubernetes](https://github.com/r-sf/nordvpn-meshnet/tree/main/examples/kubernetes). Choose a deployment method, download its example files, and configure them for your environment.

### Docker Compose
1. Download the [Compose file](https://raw.githubusercontent.com/r-sf/nordvpn-meshnet/main/examples/docker-compose/docker-compose.yml) and [environment file](https://raw.githubusercontent.com/r-sf/nordvpn-meshnet/main/examples/docker-compose/.env) to the same directory on your Docker host.
2. Set `NORDVPN_TOKEN` or `NORDVPN_TOKENFILE` in the `.env`.
3. Keep the `hostname` in `docker-compose.yml` different from `NORDVPN_NICKNAME`; NordVPN rejects a nickname that matches the container hostname.
4. From the directory containing both files, start the container:
   ```bash
   docker compose up -d
   ```

The example persists `/var/lib/nordvpn` in a named volume. Keep this volume to retain the NordVPN device identity across container recreation; without it, the container can register as a new Meshnet peer.

The example also includes Watchtower to update this container when a new image is published. Remove the Watchtower service if you prefer to update manually.

### Kubernetes
Download the [Deployment manifest](https://raw.githubusercontent.com/r-sf/nordvpn-meshnet/main/examples/kubernetes/meshnet-deployment.yaml) and [environment manifest](https://raw.githubusercontent.com/r-sf/nordvpn-meshnet/main/examples/kubernetes/meshnet-env.yaml) to the same directory. Configure `meshnet-env.yaml`, then apply both files from that directory:

```bash
kubectl apply -n <namespace> -f meshnet-env.yaml -f meshnet-deployment.yaml
```

The sample uses a ConfigMap for simplicity. For a real deployment, store the access token in a Kubernetes Secret instead of committing it to a ConfigMap, and update the Deployment to load the token from that Secret.

Set a non-empty `hostname` in the Deployment, and make sure it differs from `NORDVPN_NICKNAME`. The supplied Deployment does not persist `/var/lib/nordvpn`; add a PersistentVolumeClaim and mount it there if the NordVPN device identity must survive pod replacement.

## Access token
Generate an access token in your [Nord Account](https://my.nordaccount.com/):

1. Open **Services → NordVPN**.
2. Find **Access token** and select **Generate new token**.
3. Choose an expiration period. Select **Doesn't expire** only if you are prepared to manage and rotate the token yourself.

Treat the token like a password. Do not commit a real token to source control. You can provide it directly with `NORDVPN_TOKEN` or mount a file and set `NORDVPN_TOKENFILE` to its path; when using a token file, its first line must contain the token.

## Configuration
Set these variables in the Docker Compose `.env` file or Kubernetes environment configuration. Leave optional values empty to use the stated defaults.

### General settings
| Variable | Required | Default | Description |
|---|---:|---|---|
| `NORDVPN_TOKEN` | One token source is required | — | NordVPN access token. Use this or `NORDVPN_TOKENFILE`, not both. |
| `NORDVPN_TOKENFILE` | One token source is required | — | Path to a mounted file containing the access token on its first line. Used only when `NORDVPN_TOKEN` is empty. |
| `NORDVPN_MESHNET_DEBUG` | No | Disabled | Set to any non-empty value to enable more verbose NordVPN service logging. |
| `NORDVPN_HEALTHCHECK_INTERVAL` | No | `300` seconds | How often to check connectivity to the health-check URL. |
| `NORDVPN_HEALTHCHECK_URL` | No | `www.google.com` | URL used to check connectivity. Choose an address that matches the connectivity you want to verify. If the check fails, the container exits. |
| `NORDVPN_NICKNAME` | No | NordVPN default | Nickname shown to Meshnet peers. It must differ from the container's `hostname`. |

The client logs in and enables Meshnet at startup. As of NordVPN client 6.2, post-quantum encryption is enabled by default and cannot run alongside Meshnet, so this container turns it off.

### Meshnet peer permissions
Enter peer names or Meshnet FQDNs as a comma-separated list (for example, `peer-atlas.nord,peer-fuji.nord`). Leave a variable empty when it does not apply.

The container applies all `DENY` settings first, then all `ALLOW` settings. Therefore, an `ALLOW` entry overrides a `DENY` entry for the same peer and permission.

| Variable | Effect |
|---|---|
| `NORDVPN_DENY_PEER_ROUTING` | Prevent listed peers from using this node as a router. |
| `NORDVPN_DENY_PEER_LOCAL` | Prevent listed peers from accessing this node's local network. |
| `NORDVPN_DENY_PEER_FILESHARE` | Prevent listed peers from sharing files with this node. |
| `NORDVPN_DENY_PEER_REMOTE` | Prevent listed peers from remotely accessing this node. |
| `NORDVPN_ALLOW_PEER_ROUTING` | Allow listed peers to use this node as a router. |
| `NORDVPN_ALLOW_PEER_LOCAL` | Allow listed peers to access this node's local network. Routing permission is also required. |
| `NORDVPN_ALLOW_PEER_FILESHARE` | Allow listed peers to share files with this node. |
| `NORDVPN_ALLOW_PEER_REMOTE` | Allow listed peers to remotely access this node. |

These settings are applied directly through the NordVPN client. NordVPN's default permissions may allow file sharing and remote access while denying routing and local-network access; review your account's current settings and configure the peers you need.

## Credits
This project builds on work across several repositories. Thank you to the contributors who created and maintained it:

| Contributor | Repository | Period | Contribution |
|---|---|---|---|
| [MattsTechInfo](https://github.com/MattsTechInfo) | [MattsTechInfo/Meshnet](https://github.com/MattsTechInfo/Meshnet) | July 2023 – September 2024 | Original author of the project. |
| [nmbradley](https://github.com/nmbradley) | [nmbradley/nordvpn-meshnet](https://github.com/nmbradley/nordvpn-meshnet) | July 2026 | Took over the project, modernized the codebase, and added automated builds. |
