sudo apt update && sudo apt -y upgrade
sudo timedatectl set-timezone Asia/Jakarta     # or your own, e.g. Asia/Dubai
sudo reboot


cd /tmp
wget -O jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz "https://github.com/rmdnl/JZ-FleetPulse/raw/refs/heads/main/jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz"


cd /tmp
tar xzf jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz
cd jz-fleetpulse-install_v0.9.11_20261126-1405
sudo bash install.sh
