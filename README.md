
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
systemctl status jz-fleetpulse jz-fleetpulse-worker --no-pager | grep -E "service|Active"
curl -s http://127.0.0.1:8090/healthz      # {"ok":true,"version":"0.9.11"...}
curl -s http://127.0.0.1:8090/readyz       # database, Traccar and background worker
```
