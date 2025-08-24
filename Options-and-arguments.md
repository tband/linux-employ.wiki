# Installation media
You have to specify where the installation medium resides and if you want to make modifications (writable or read-only). There are three options: 
1. read-only iso if the ISO is completely prepared for installation and no modifications are needed.
2. Writable iso to which preseed data will be added. This works with Mint 22.1 or 22.2 which you download in advance.
3. Cubic workarea. This is a byproduct from using Cubic and will directly be served to clients to install.
## --iso <linux.iso>
This argument points to an iso image which will be mounted at /srv/nfs/mint. This is quick and read-only.
## --rw
Together with --iso it unpacks the content of the iso to /srv/nfs/mint. This allows you to edit the iso content as served to clients. This allows you to modify the preseed files like:
* /srv/nfs/mint/preseed/seed/linuxmint_custom.seed
* /srv/nfs/mint/preseed/skel/Desktop/Linux_user_instruction.pdf
* /srv/nfs/mint/preseed/scripts/post_install.sh
* /srv/nfs/mint/preseed/etc/apt/sources.list.d/official-package-repositories.list
* /srv/nfs/mint/preseed/pkgs/fswebcam_20140113-2_amd64.deb  
   (all deb packages you add to preseed/pkg will be installed. You don't need Cubic for that.)
## --cubic <project_folder>
Cubic is an Ubuntu tool to create custom iso images and has also been used to create the linux_repair iso from a mint iso. The specified project directory is mounted to /srv/nfs/mint such that clients directly boot from the source instead of from the ISO (which takes quite some time to create)
# Miscellaneous options
## --install_cubic
Install Cubic according to the instructions on the Cubic github page: (https://github.com/PJ-Singh-001/Cubic)
## --comment "Linux Mint 22.2"
This is text that will be put in the boot options of the IPXE menu. Here you can describe the mint version for instance.
## --device
The installation will normally pick the correct ethernet interface if you have only one (like on most laptops). In case there are more, the program will show all interfaces and pick one. If this is not the correct one, you specify the interface here.
## --ip
You can specify another IP4 address if the default, 192.168.5.1, is not appropriate for you.
## --nat
Enable network address translation (NAT). You specify the adapter that has internet access, for instance the WiFi adapter. Find the adapter with the "nmcli d" command.
During installation not a lot of data is used as nearly all is present in the ISO. The installer typically does DNS lookups but no heavy downloads. Once the clients boots his new computer, updates might lead to additional traffic. Enabling this speeds up the installation a bit due to less timeouts.
## --nonat
Disable network address translation (NAT). This is the default, but if you have enabled it before, this can disable it again.

    ./install.sh --nonat
## --check
This option can be used after installation. It reports the status of the 4 services. A correct output should look like this:

    $ ./install.sh --check
    ● isc-dhcp-server.service - ISC DHCP IPv4 server
         Loaded: loaded (/usr/lib/systemd/system/isc-dhcp-server.service; enabled; preset: enabled)
         Active: active (running) since Sun 2025-08-24 23:43:18 CEST; 6min ago
    --
    ● tftpd-hpa.service - LSB: HPA's tftp server
         Loaded: loaded (/etc/init.d/tftpd-hpa; generated)
         Active: active (running) since Sun 2025-08-24 23:24:39 CEST; 25min ago
    --
    ● apache2.service - The Apache HTTP Server
         Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
         Active: active (running) since Sun 2025-08-24 23:24:35 CEST; 25min ago
    ● nfs-server.service - NFS server and services
         Loaded: loaded (/usr/lib/systemd/system/nfs-server.service; enabled; preset: enabled)
         Active: active (exited) since Sun 2025-08-24 23:43:18 CEST; 6min ago

## -h or --help
A short help message