# Media Stack (VPN Routed)

A complete Docker Compose setup for privacy-focused media management and streaming. This stack routes all network traffic for torrenting and indexer management through a VPN container to ensure IP masking and security.

## Components

### Privacy-Focused (Routed through VPN)
- **Gluetun**: VPN client (supports PIA, Mullvad, NordVPN, etc.) acting as a network gateway.
- **qBittorrent**: Torrent client.
- **Prowlarr**: Indexer manager.
- **Radarr**: Movie management.
- **Sonarr**: TV series management.

### Media Servers (Local Network)
- **Plex**: Professional media server.
- **Jellyfin**: Open-source, privacy-focused media server.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Setup

1.  **Clone or download** this repository to your server.
2.  **Create an `.env` file** in the root directory to configure your environment variables.

### Example `.env` file

You can create a `.env` file with the following structure:

```bash
# VPN Configuration (PIA used in docker-compose.yml)
VPN_SERVICE_PROVIDER=pia
PIA_USER=your_pia_username
PIA_PASSWORD=your_pia_password

# System Configuration
TZ=America/New_York
PUID=1000
PGID=1000

# Media Paths
# This should be the base directory where your configuration and media will live
MEDIA_ROOT=/home/user/docker/media
```

3.  **Start the stack**:
    ```bash
    docker compose up -d
    ```

## Configuration Details

### Network Routing
The following services are configured with `network_mode: "service:gluetun"`. They share the `gluetun` network stack, providing a built-in kill-switch. If the VPN connection drops, these services lose internet access:
- **qBittorrent**
- **Prowlarr**
- **Radarr**
- **Sonarr**

The media servers (**Plex** and **Jellyfin**) are on your local network for easier streaming and remote access.

### Accessing Web UIs
Because some services are routed through `gluetun`, you must access them via the ports mapped in the `gluetun` service. Media servers are accessible directly.

#### VPN-Routed Services:
- **qBittorrent**: `http://<host-ip>:8080`
- **Prowlarr**: `http://<host-ip>:9696`
- **Radarr**: `http://<host-ip>:7878`
- **Sonarr**: `http://<host-ip>:8989`

#### Local Network Services:
- **Plex**: `http://<host-ip>:32400`
- **Jellyfin**: `http://<host-ip>:8096`

### Environment Variables

| Variable | Description | Required |
| :--- | :--- | :--- |
| `PIA_USER` | Private Internet Access username | Yes |
| `PIA_PASSWORD` | Private Internet Access password | Yes |
| `TZ` | System Timezone (e.g., `Europe/London`) | Yes |
| `PUID` | User ID for file permissions | Yes |
| `PGID` | Group ID for file permissions | Yes |
| `MEDIA_ROOT` | Base directory for config and media | Yes |

## Maintenance

**Stopping the stack:**
```bash
docker compose down
```

**Updating images:**
```bash
docker compose pull
docker compose up -d
```
