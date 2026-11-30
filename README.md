
```bash
sudo apt update && sudo apt -y upgrade
sudo timedatectl set-timezone Asia/Jakarta     # or your own, e.g. Asia/Dubai
sudo reboot
```

```bash
cd /tmp
wget -O jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz "https://github.com/rmdnl/JZ-FleetPulse/raw/refs/heads/main/jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz"
```

```bash
cd /tmp
tar xzf jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz
cd jz-fleetpulse-install_v0.9.11_20261126-1405
sudo bash install.sh
```


```bash
JZ-FleetPulse 0.9.11 installed successfully.

  Portal          https://fleet.example.com      (or http://YOUR-SERVER-IP:8090 without a domain)
  Admin login     fleetadmin   (the password you typed)
  Traccar web     http://YOUR-SERVER-IP:8082   login: admin@fleet.local
  Traccar link    connected

  Service         systemctl status jz-fleetpulse     logs: journalctl -u jz-fleetpulse -f
  Settings file   /etc/jz-fleetpulse.env
  Data            /var/lib/jz-fleetpulse
  Backups         /var/backups/jz-fleetpulse   (made automatically before every upgrade)
  Upgrades        sudo fleetpulse-upgrade install <bundle.tar.gz>

  Next steps:  1. sign in  2. add vehicles in Traccar  3. allow tracker ports
               4. switch off Traccar registration  5. branding  6. mobile app (needs HTTPS)
```

```bash
systemctl status jz-fleetpulse jz-fleetpulse-worker --no-pager | grep -E "service|Active"
curl -s http://127.0.0.1:8090/healthz      # {"ok":true,"version":"0.9.11"...}
curl -s http://127.0.0.1:8090/readyz       # database, Traccar and background worker
```
