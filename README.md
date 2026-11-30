# JZ-FleetPulse

**Self-hosted fleet and vehicle management portal built around [Traccar](https://www.traccar.org/).**

JZ-FleetPulse combines GPS tracking with day-to-day fleet operations, including vehicle and driver records, trip requests, fuel monitoring, maintenance scheduling, reports, and a web dashboard. It is designed to run on your own Ubuntu server.

> **Current installer bundle in this repository:** `v0.9.11`  
> **Supported OS:** Ubuntu Server 22.04 LTS and 24.04 LTS (64-bit)  
> **Default portal port:** `8090`  
>
> This repository currently distributes the installer bundle. For the complete feature walkthrough, configuration details, screenshots, and upgrade guidance, see the [upstream installation guide](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/).

## What it includes

- Fleet management portal powered by Python, Flask, and Gunicorn.
- Traccar integration for live GPS positions, movement history, and tracker events.
- Vehicle, driver, and assignment records.
- Trip request and journey workflow.
- Fuel refills, dated fuel rates, and GPS-based fuel estimates.
- Maintenance schedules and service records.
- Dashboard, alerts, and operational reports.
- SQLite-backed portal data and systemd services.
- Upgrade utility with automatic backups and rollback support.

## Requirements

| Component | Minimum / supported |
| --- | --- |
| Operating system | Ubuntu Server 22.04 or 24.04 LTS, 64-bit |
| CPU | 2 vCPU |
| RAM | 2 GB (4 GB recommended when running Traccar on the same server) |
| Disk | 20 GB (40 GB+ recommended for growing GPS history) |
| Access | SSH account with `sudo` privileges |
| Network | Internet access during installation |

A fresh Ubuntu server is recommended. If Traccar is already installed, the installer can be configured to connect to that existing instance.

## Install

### 1. Prepare Ubuntu

Connect to the server over SSH:

```bash
sudo apt update
sudo apt -y upgrade

# Optional: set your server's local time zone.
sudo timedatectl set-timezone Asia/Jakarta

sudo reboot
```

Use the time zone appropriate for your deployment. The example above is for Western Indonesia.

### 2. Download the installer bundle

The current bundle is stored in this repository:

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

Follow the interactive prompts. The installer asks for the portal port and administrator credentials, and whether to install Traccar if it is not already detected. If Traccar is on another server, provide its reachable URL and an account that can access the required devices.

**Keep the portal administrator and Traccar credentials safe.** Do not paste passwords, secret keys, or the contents of `/etc/jz-fleetpulse.env` into public issues.

## After installation

The installer displays the actual portal URL and a summary of the services and paths. Typical defaults are:

| Item | Default |
| --- | --- |
| FleetPulse portal | `http://YOUR-SERVER-IP:8090` |
| Traccar web interface | `http://YOUR-SERVER-IP:8082` |
| Portal systemd service | `jz-fleetpulse` |
| Worker systemd service | `jz-fleetpulse-worker` |
| Environment file | `/etc/jz-fleetpulse.env` |
| Application data | `/var/lib/jz-fleetpulse` |
| Upgrade backups | `/var/backups/jz-fleetpulse` |
| Installer log | `/var/log/jz-fleetpulse-install.log` |

The values above assume the default ports and a same-server Traccar installation. Use the URLs and settings printed by your installer if you selected different values.

### Check service status and health

```bash
systemctl status jz-fleetpulse jz-fleetpulse-worker --no-pager

# These examples assume the portal is listening on its default port (8090).
curl -fsS http://127.0.0.1:8090/healthz
curl -fsS http://127.0.0.1:8090/readyz
```

`/healthz` checks whether the application is responding. `/readyz` reports readiness dependencies, including the database, Traccar connection, and background worker.

Follow the application log with:

```bash
sudo journalctl -u jz-fleetpulse -f
```

## Connect vehicles and GPS trackers

1. Sign in to the FleetPulse portal using the administrator credentials created during installation.
2. Open the Traccar web interface and add each vehicle as a Traccar device. Use the tracker IMEI or the identifier shown by the Traccar Client app.
3. Configure the GPS tracker or Traccar Client with your server's public hostname/IP and the correct Traccar device protocol port.
4. Confirm that Traccar receives a position. The vehicle should then appear in FleetPulse.
5. Complete the vehicle, driver, fuel, and operational settings in the portal.

For phone-based testing, use the [Traccar Client](https://www.traccar.org/client/) app. Hardware tracker commands and protocol ports vary by model and firmware; consult the device manual and Traccar documentation.

## Network and security

Do not expose every service port to the public internet.

- Restrict SSH (`22/tcp`) and the Traccar web interface (`8082/tcp`) to trusted administrator networks or a VPN.
- Keep the FleetPulse portal port (`8090/tcp`) private where possible. For public access, put it behind a properly configured HTTPS reverse proxy.
- Open only the tracker protocol ports required by the devices you use, and forward them to the Traccar server as needed.
- Disable Traccar user registration after creating the required accounts.
- Use HTTPS for browser access and mobile app features that require a secure context.
- Back up FleetPulse data and Traccar's GPS database separately. Keep an off-server copy and test restoration.

The ports above are defaults and examples, not a substitute for checking your actual Traccar configuration and firewall.

## Upgrade, backup, and rollback

The installed `fleetpulse-upgrade` utility supports version checks, health checks, backups, listing backups, upgrades, and rollback. Typical commands:

```bash
sudo fleetpulse-upgrade version
sudo fleetpulse-upgrade health
sudo fleetpulse-upgrade backup before-change
sudo fleetpulse-upgrade list
```

Install and rollback commands depend on the upgrade bundle and the backup you select. Follow the [upstream guide](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/) for the current procedure. Also back up Traccar's data directory (commonly `/opt/traccar/data`) or its external database separately.

## Troubleshooting

- **Portal does not open:** check `systemctl status jz-fleetpulse`, the configured port, and firewall rules.
- **Traccar is disconnected:** verify that Traccar is running and that the URL and credentials in `/etc/jz-fleetpulse.env` are correct.
- **Tracker stays offline:** verify its identifier, protocol/port, public IP or hostname, NAT forwarding, and SIM data service. Check `/opt/traccar/logs/tracker-server.log`.
- **Map tiles do not load:** the user's browser needs internet access to reach the selected map tile provider.
- **Need more detail:** consult the [installation and configuration guide](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/).

When opening a public issue, include the relevant error messages and environment details, but redact passwords, tokens, private IPs, hostnames, and personal/vehicle information.

## Documentation and upstream project

- [Installation, configuration, and day-one guide](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/)
- [Traccar documentation](https://www.traccar.org/documentation/)
- [Traccar Client](https://www.traccar.org/client/)

The upstream project documentation identifies JZ-FleetPulse as free software under **GNU GPL v3**. This repository should include the corresponding `LICENSE` file (or a clear copy of the upstream license) so the license grant is available alongside the redistributed installer bundle.

---

*Version and bundle filename in this README reflect the repository's current `v0.9.11` installer. Update this section whenever a newer bundle is published.*
