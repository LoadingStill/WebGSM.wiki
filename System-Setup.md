# LGSM-WebGUI Setup Guide and Supported Environments

This is a comprehensive guide in progress on setting up and running LGSM-WebGUI, along with the list of currently supported environments.

## Supported Operating System:
- [Debian 12](https://www.debian.org/download)

### Debian 12 Installation Guide:
You can choose from two guides for installation on Debian 12:

- [LinuxTechi Guide](https://www.linuxtechi.com/how-to-install-debian-12-step-by-step/)
- [Official Debian 12 Installation Guide](https://www.debian.org/releases/bookworm/amd64/)

Both guides provide instructions for installing on a virtual machine (VM) or bare metal. Using a VM is recommended for easier management.

#### Running LGSM-WebGUI in a Virtual Machine:

If you prefer a VM setup, you can use various hypervisors based on your operating system:

**Windows OS:**
- [VMware Workstation 17 Player](https://www.vmware.com/go/getplayer-win)
- [Windows Hyper-V](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/about/)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

**Linux:**
- [Virt-Manager](https://virt-manager.org/)
- [Gnome-Boxes](https://help.gnome.org/users/gnome-boxes/stable/)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

### Required Software:

To run LGSM-WebGUI, you need the following software:

- Python3
  - [Python 3.11.4 Information](https://www.python.org/downloads/release/python-3114/)
  - [Python 3.11.4 Download](https://www.python.org/downloads/release/python-3114/)

- Flask
  - [Install Flask on Windows](https://flask.palletsprojects.com/en/2.3.x/installation/)
    - Open CMD
    - `pip install Flask`
  - Updating Flask on Windows:
    - Open CMD
    - `python.exe -m pip install --upgrade pip`

### Integrated Development Environment (IDE) Setup:

You can choose from different IDEs for LGSM-WebGUI development:
 This really is a personal choice.
- [PyCharm Pro](https://www.jetbrains.com/pycharm/): My preferred option. They also have a [community version](https://www.jetbrains.com/pycharm/download/?section=windows) just scroll to the bottom of the page!
- [Visual Studio Code](https://code.visualstudio.com/): A suitable alternative for LGSM-WebGUI development.
  - Note: Personal preference plays a role in selecting the IDE.

Feel free to choose the tools and setups that work best for you. Let's dive into the world of LGSM-WebGUI and simplify game server management!
