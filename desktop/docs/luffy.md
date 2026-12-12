# Luffy - HA kiosk

1. Install and run Raspberry Pi Imager
   ```bash
   nix-shell -p rpi-imager
   sudo rpi-imager
   ```
1. Flash Raspberry Pi OS onto a USB stick
   - Device: Raspberry Pi 4
   - OS: Raspberry Pi OS (64-bit)
   - Storage: Select USB stick
   - Customisation
     - Hostname: luffy
     - Localisation
       - Keyboard layout: us
     - Remote access
       - Enable SSH: Yes
       - Auth mechanism: Public key
1. Enable passwordless sudo (needed for e.g. screen brightness)
   ```bash
    echo "${USER:?} ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/passwordless
    sudo chmod 440 /etc/sudoers.d/passwordless
   ```
1. Install ydotool to allow sending text from SSH
   ```bash
   # Enable backports
   . /etc/os-release
   echo "deb http://deb.debian.org/debian ${VERSION_CODENAME:?}-backports main" | sudo tee /etc/apt/sources.list.d/backports.list

   # Update package list
   sudo apt update

   # Install and enable ydotool
   sudo apt install -t ${VERSION_CODENAME:?}-backports ydotool
   systemctl --user enable --now ydotool.service
   ```
1. Install https://github.com/leukipp/touchkio
   ```bash
   wget -q https://raw.githubusercontent.com/leukipp/touchkio/main/install.sh

   # REVIEW!
   less install.sh

   # Install
   bash install.sh
   ```
1. When touchkia asks `Start touchkio setup? (Y/n)`, press enter and fill the following values:
   ```
   Enter WEB url (http://192.168.1.42:8123): https://ha.jensw.eu/dashboard-luffy/0
   Enter WEB theme (dark):
   Enter WEB zoom level (1.25): 0.95
   Enter WEB widget enabled (true):
   Enter WEB pager enabled (true):

   Connect to MQTT Broker? (y/N): y

   Enter MQTT url (mqtt://192.168.1.42:1883): mqtt://mqtt.jensw.eu
   Enter MQTT user (user): <See password manager>
   Enter MQTT password (password): <See password manager>
   Enter MQTT discovery prefix (homeassistant):
   ```
1. Login to Home Assistant
   ```bash
   ydotool type "USERNAME" # See password manager
   ydotool key 15 # Tab
    ydotool type "PASSWORD" # See password manager
   ydotool key 28 # Enter
   ```

## Hiding top and side bar

1. Install `browser_mod` from the Home Assistant Marketplace
2. In the Browser Mod settings, configure the following:
   - Hide sidebar:
     - User: Luffy Kiosk
     - Value: true
   - Hide header:
     - User: Luffy Kiosk
     - Value: true
