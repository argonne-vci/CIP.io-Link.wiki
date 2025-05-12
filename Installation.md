# Installation
## Requirements

### :computer: Hardware

CIP.io Link is designed to run on a **local server** or **edge device**. Although it may be possible to deploy
CIP.io Link on a single board computer such as a Raspberry Pi 5, all testing has been done on an Intel slim platform
devices such as Dell Optiplex and Lenovo/Intel NUC devices. The following hardware specifications are recommended:

- Minimum 8GB RAM
- Minimum 128GB SSD/HDD
- i5 or equivalent processor
- Hardwired Ethernet or Wi-Fi connection
- OS installation:
  - Mouse and keyboard
  - USB port for initial installation of OS if not already installed

## :penguin: Operating System

- Linux (Ubuntu 24.04 LTS recommended, desktop works well)

Currently, this installation has only been tested on Ubuntu 24.04 LTS. We hope to add other Linux variations in the future. The installation script is designed to run on a fresh install of Ubuntu 24.04 LTS.

Once the OS/Linux is installed, it requires that you have root access (sudo) in order to install Docker and other parts.

CIP.io Link is designed to run headless (no monitor, keyboard, or mouse) and can be accessed via a web browser on another device on the same network. You may wish to enable SSH access to the device to manage it remotely.

## :scroll: The Install script

*[ :point_right: You may wish to read this entire README file and [Wiki](https://github.com/Argonne-National-Laboratory/CIP.io-Link/wiki) prior to running the install script]*

Open up a command line terminal (CLI) and change the current working folder to the location you wish to install CIP.io Link. You must have permissions in this folder to create files and folders.
Upon execution of the installation script, a new folder will be created named CIP.io-Link. This is where everything is installed and run from.

You do not need to initially run the script as a root user (sudo). The script will prompt you for your root password when it runs.

To install, click the "[copy]" button in the following code sample, then paste the script into your terminal window to execute it.

---

```bash

wget -q https://raw.githubusercontent.com/Argonne-VCI/CIP.io-Link/main/scripts/install.sh -O /tmp/install.sh && \
    chmod +x /tmp/install.sh && \
    /tmp/install.sh
```

---

The above lines of code will do the following:

- Download the initial install script to the /tmp folder on your system and run it
- Verify that git, curl, jq, and Docker are installed
- Download the remainder of the files needed from this repository
  - There is no need to manually "**git clone**" this repository before installation. The script will do that for you.
- Prompt you for information needed to run CIP.io-Link
  - Create a default user and password used by the various components/containers
  - Prompt you for the port number you wish to associate with the CSMS URL
  - Prompt you for a route (or path) to associate with the CSMS URL
  - It will create a random password used by ValKey (Redis). Taking the default is recommended.
- Set up and configure various Docker containers and run them

When finished, a URL for accessing the CIP.io-Link dashboard will be displayed. You can enter that into a browser to access the dashboard.

