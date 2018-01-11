### Create SLES 11 SP3 Virtual Machine Image
1. Create a new virtual machine in KVM with minimal settings.
   #### Virtual Machine Specifications
   * 4GB Memory
   * 8GB Disk Space (Make sure to use the VirtIO driver)
   * 1 Network Interface
1. Boot up Machine with SLES 12.3 DVD
1. Choose LVM based partitioning proposal
1. Choose Expert Partitioning, and use the entire 8 GB disk for root.
   > Make sure to remove the `swap` partition.
1. Choose Software Selection, and disable all patterns except Base/Minimal Install
1. Wait for the install to finish
1. When it reboots, choose DHCP for network configuration
1. In the user creation section, set root password as "vagrant".
1. Finish Installation.
1. Create a new group called "vagrant".
   ```
   # groupadd vagrant
   ```
1. Create a new user called "vagrant", in group "vagrant" with password "vagrant".
   ```
   # useradd -m vagrant
   # passwd vagrant
   ```
1. Add vagrant to sudoers file
   ```
   # cat /etc/sudoers.d/vagrant
   vagrant ALL = NOPASSWD: ALL
   ```
1. Change /etc/sysconfig/network/ifcfg-eth0 to have persistent DHCP
   ```
   BOOTPROTO='dhcp'
   STARTMODE='auto'
   PERSISTENT_DHCLIENT=1
   ```
1. Unset `DHCLIENT_SET_HOSTNAME`, and `DHCLIENT_SET_DEFAULT_ROUTE` in `/etc/sysconfig/network/dhcp`
   ```
   # grep DHCLIENT_SET_ /etc/sysconfig/network/dhcp
   DHCLIENT_SET_HOSTNAME="no"
   DHCLIENT_SET_DEFAULT_ROUTE="no"
   ```
1. Remove udev network rule.
   ```
   # rm -rf /etc/udev/rules.d/70-persistent-net.rules
   ```
   > This will force the installation to recreate it on reboot.
1. Remove the default Zypper repo, that points to the CD drive.
   ```
   # rm -rf /etc/zypp.repos.d/*.repo
   ```
   > When a CD is not mounted, Zypper will not fail
1. Add SSH to Firewall rules
   > Change the /etc/sysconfig/SuSEfirewall2 file
   > Set the `FW_CONFIGURATIONS_EXT` variable to "sshd".
   > `FW_CONFIGURATIONS_EXT="sshd"`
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
1. Power Off the VM.

### Convert Image to Vagrant Libvirt image.
1. On the hypervisor, create a staging area for the SLES 11 SP3 box.
   ```
   # mkdir -p /export/sles12sp3-staging/
   # cd /export/sles12sp3-staging/
   ```
1. Convert the QEMU Image to qcow2 image called `box.img`
   ```
   # qemu-img convert -p -O qcow2 /export/vms/sles12sp3.qcow2 ./box.img
       (100.00/100%)
   ```
1. Create `metadata.json` file.
   ```
   {
        "provider": "libvirt",
        "format": "qcow2",
        "virtual_size": 8
    }
    ```
   This indicates that the image is in the QCOW2 format; It's for the libvirt provider,
   and the size of the image is 8 GB.
1. Optional: Create a Vagrant file to provide some default configs.
   ```
   Vagrant.configure('2') do |config|
        config.vm.synced_folder ".", "/vagrant", type: "rsync"
        config.vm.provider :libvirt do |libvirt|
                libvirt.driver = 'kvm'
                libvirt.connect_via_ssh = false
                libvirt.username = 'root'
                libvirt.storage_pool_name = 'default'
        end
   end
   ```
1. Compress the 3 files into a tar.gz file.
   ```
   # tar czvf sles12-sp3.box metadata.json box.img Vagrantfile
   metadata.json
   box.img
   Vagrantfile
   ```
1. Add the newly created vagrant box to your environment
   ```
   # vagrant box add --name sles12sp3 sles12-sp3.box
   ```
1. Done! You can now use the sles12sp3 box to bring up a Vagrant box running SLES 12 SP3.

### Maintenance
When the box requires maintenance - such as modifying a file on the machine, or adding more configuration,
the box must be booted into.

On every boot, the system creates the `/etc/udev/rules.d/70-persistent-net.rules` file that must be removed.