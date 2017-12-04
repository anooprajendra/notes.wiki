## Create SLES 11 SP3 Virtual Machine
1. Create a new virtual machine in KVM with minimal settings.
   **SPECS**
   * 4GB Memory
   * 2GB Disk Space
   * 1 Network Interface
1. Boot up Machine with SLES 11.3 DVD
1. Choose Expert Partitioning, and use the entire 2 GB disk for root
1. Choose Software Selection, and disable all patterns except Base/Minimal Install
1. Wait for the install to finish
1. When it reboots, choose DHCP for network configuration
1. In the user creation section, set root password as "vagrant".
1. Create a new group called "vagrant".
1. Create a new user called "vagrant" with password "vagrant"
1. Finish Installation.
1. Add vagrant to sudoers file
   ```
   # tail -1 /etc/sudoers
   vagrant ALL = NOPASSWD: ALL
   ```
1. Change /etc/sysconfig/network/ifcfg-eth0 to have persistent DHCP
   ```
   BOOTPROTO='dhcp'
   STARTMODE='auto'
   DHCLIENT_SET_DEFAULT_ROUTE='yes'
   PERSISTENT_DHCLIENT=1
   ```
1. Remove udev network rule.
   > This will force the installation to recreate it on reboot.
1. Add SSH to Firewall rules
   > Change the /etc/sysconfig/SuSEfirewall2 file, and set the
   > `FW_SERVICES_EXT_TCP` variable to "ssh".
   > `FW_SERVICES_EXT_TCP="ssh"`
1. Create .ssh directory for vagrant user
   ```
   # su - vagrant
   # mkdir -p .ssh
   # chmod 0700 .ssh
   ```
1. Download the vagrant insecure public key
   ```
   # wget -O .ssh/authorized_keys \
          --no-check-certificate  \
          https://raw.githubusercontent.com/hashicorp/vagrant/master/keys/vagrant.pub
   # chmod 0600 .ssh/authorized_keys
   ```