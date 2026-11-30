# JZ-FleetPulse

**Open-source, self-hosted fleet and vehicle management for [Traccar](https://www.traccar.org/).**

JZ-FleetPulse adds fleet operations to Traccar GPS tracking: vehicle and driver records, live tracking, movement history, trip requests, fuel records and estimates, odometer readings, geofences/site visits, maintenance schedules, alerts, and reports.

<blockquote>
<strong>Current release documented upstream:</strong> v0.9.11 (26 November 2026)<br/>
<strong>Supported OS:</strong> Ubuntu Server 22.04 / 24.04 LTS (64-bit)<br/>
<strong>License stated by upstream:</strong> GNU General Public License v3 (GPL-3.0)<br/>
<strong>Default application ports:</strong> FleetPulse 8090, Traccar web 8082, Traccar Client 5055
</blockquote>

This GitHub repository provides the installer bundle. The detailed, illustrated instructions are maintained in the [official installation and Day One guide](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/). Always consult that guide for release-specific installer prompts and upgrade procedures.

## Features

- Fleet dashboard, live GPS tracking, and movement history/playback.
- Vehicle profiles, drivers, departments, and driver assignment history.
- Trip requests, approval, vehicle/driver assignment, and trip completion.
- Fuel refill and receipt records, dated fuel rates, and GPS-distance-based fuel estimates/audits.
- Odometer register and GPS distance tracking.
- Geofences/company sites and site visit records.
- Maintenance schedules and service history.
- Traccar alerts and operational reports, including CSV exports.
- Role-based portal users (Admin, Viewer, Support).
- Android access: the upstream guide describes a Progressive Web App packaged as an APK with PWABuilder.
- Installer-managed services, upgrade backups, health checks, and rollback.

## Requirements

The upstream guide recommends the following for a small fleet:

| Requirement | Guidance |
| --- | --- |
| Operating system | Ubuntu Server 22.04 or 24.04 LTS, 64-bit |
| CPU | 2 vCPU |
| Memory | 2 GB RAM |
| Access | Root or an account with `sudo` |
| Network | Internet access during installation |
| Domain | Required for the documented public HTTPS setup and recommended for production access |

Resource needs increase with fleet size, GPS reporting frequency, and retention period. Traccar can be installed by the installer or an existing Traccar server can be connected.

## Installation

> The commands below match the v0.9.11 bundle currently stored in this repository. Check the repository's Releases/files and the upstream guide before using them for a later version.

### 1. Prepare Ubuntu

Connect to your server over SSH:

```bash
sudo apt update
sudo apt -y upgrade

# Optional: set the server's local time zone.
sudo timedatectl set-timezone Asia/Jakarta

sudo reboot
```

Use the time zone appropriate for your deployment.

### 2. Download the installer bundle

```bash
cd /tmp
wget -O jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz \
  "https://github.com/rmdnl/JZ-FleetPulse/raw/refs/heads/main/jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz"
```

### 3. Extract and run

```bash
cd /tmp
tar xzf jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz
cd jz-fleetpulse-install_v0.9.11_20261126-1405
sudo bash install.sh
```

The installer is interactive. The upstream guide documents prompts for the portal port, portal administrator credentials, whether to install Traccar when it is not detected, and Traccar connection details. Defaults include portal port `8090` and Traccar web port `8082`. Read each prompt carefully and use the values printed by the installer.

**Important:** Save the FleetPulse and Traccar credentials securely. Never publish passwords, tokens, or the contents of `/etc/jz-fleetpulse.env`.

## After installation

The installer prints the actual URLs, service names, and paths for your installation. Common defaults documented upstream:

| Item | Default |
| --- | --- |
| FleetPulse portal | `http://YOUR-SERVER-IP:8090` |
| Traccar web interface | `http://YOUR-SERVER-IP:8082` |
| Traccar Client protocol | `5055/tcp` |
| Portal service | `jz-fleetpulse` |
| Worker service | `jz-fleetpulse-worker` |
| Environment file | `/etc/jz-fleetpulse.env` |
| Application data | `/var/lib/jz-fleetpulse` |
| Upgrade backups | `/var/backups/jz-fleetpulse` |
| Installer log | `/var/log/jz-fleetpulse-install.log` |

These are documented defaults, not a guarantee that every installation uses them.

### Check services and application health

```bash
sudo systemctl status jz-fleetpulse jz-fleetpulse-worker --no-pager
sudo journalctl -u jz-fleetpulse -f
```

If the portal is configured on the default port, the guide documents these local checks:

```bash
curl -fsS http://127.0.0.1:8090/healthz
curl -fsS http://127.0.0.1:8090/readyz
```

The readiness endpoint is intended to report dependencies such as the database, Traccar connection, and background worker.

## Connect a vehicle or GPS tracker

1. Sign in to FleetPulse with the portal administrator account.
2. Open Traccar's web interface and add a device under **Settings → Devices**.
3. Use the tracker IMEI or the device identifier shown in Traccar Client.
4. Configure the GPS device to send data to your server's public hostname/IP and the correct Traccar protocol port.
5. Confirm that Traccar receives a position. The vehicle should then appear in FleetPulse.
6. Complete the vehicle, driver, fuel, and operational records in FleetPulse.

For initial testing, the [Traccar Client](https://www.traccar.org/client/) phone app can act as a GPS tracker. The upstream guide uses port `5055/tcp` for Traccar Client. Hardware tracker ports vary by protocol and model; open only the ports required by your devices and check the manufacturer's instructions and [Traccar documentation](https://www.traccar.org/documentation/).

After creating the required Traccar accounts, disable public user registration in Traccar (**Settings → Server → Registration**).

## Network, domain, and HTTPS

For production use, do not expose every service directly to the internet.

- Restrict SSH (`22/tcp`) and the Traccar web interface (`8082/tcp`) to trusted administrator networks or a VPN.
- Keep the FleetPulse application port (`8090/tcp`) private behind the web proxy where possible.
- Expose only the tracker protocol ports you actually use. For Traccar Client, the guide documents `5055/tcp`; hardware tracker ports depend on protocol.
- For public browser access and the documented Android/PWA workflow, configure a domain whose DNS A record points to the server's public IP, then use the Nginx + HTTPS setup described in the upstream guide.
- Do not assume that opening a port alone configures HTTPS. Follow the guide's reverse-proxy and certificate steps.
- Back up FleetPulse application data and Traccar GPS data separately. Keep an off-server copy and test restoration.

The upstream guide includes an example firewall configuration. Adapt it to your own network, firewall, and tracker protocols rather than blindly opening all listed ports.

## Upgrade, backup, and rollback

The v0.9.11 guide documents the `fleetpulse-upgrade` utility. It describes checksum verification, a full backup before deployment, service restart, health checks, and automatic rollback if an upgrade fails.

Common maintenance commands:

```bash
sudo fleetpulse-upgrade version
sudo fleetpulse-upgrade health
sudo fleetpulse-upgrade backup before-change
sudo fleetpulse-upgrade list
sudo fleetpulse-upgrade rollback
```

A rollback to a named backup, including database restoration, is documented as:

```bash
sudo fleetpulse-upgrade rollback <id> --with-db
```

Use the exact upgrade bundle and procedure in the [upstream guide](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/). Do not assume an installer archive is also an upgrade bundle.

FleetPulse backups are documented under `/var/backups/jz-fleetpulse`. Traccar's GPS database is separate; back up `/opt/traccar/data` when using the default embedded database, or back up the configured external database. A backup stored only on the same server is not sufficient protection against disk or server failure.

## Troubleshooting

- **Portal does not open:** check `systemctl status jz-fleetpulse`, the configured port, and firewall/reverse-proxy settings.
- **Traccar shows disconnected:** confirm Traccar is running and verify its URL and credentials in `/etc/jz-fleetpulse.env`.
- **Tracker is offline:** verify the device identifier, protocol and port, public IP/hostname, NAT forwarding, and SIM data service. Check Traccar's log at `/opt/traccar/logs/tracker-server.log` when using the default installation path.
- **APT/dpkg lock during installation:** wait for Ubuntu's automatic package update to finish. Do not delete package-manager lock files.
- **Installer or Python dependency error:** check DNS/network connectivity and review `/var/log/jz-fleetpulse-install.log`. Redact secrets before sharing logs.
- **Map tiles do not load:** check that the user's browser can reach the configured map tile provider.

For detailed troubleshooting and screenshots, see the [installation and configuration guide](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/).

## Documentation and license

- [JZ-FleetPulse installation, configuration, and Day One guide](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/)
- [Traccar documentation](https://www.traccar.org/documentation/)
- [Traccar Client](https://www.traccar.org/client/)

The upstream project documentation states that JZ-FleetPulse is released under the **GNU General Public License v3**. A corresponding `LICENSE` file should be included in this repository so users can read the license terms alongside the installer. Confirm that the redistributed installer contents and any bundled third-party components comply with their respective licenses.

---

*README reviewed against the upstream guide for v0.9.11 (26 November 2026). Update the bundle filename, release details, and instructions whenever the repository moves to a newer build.*
