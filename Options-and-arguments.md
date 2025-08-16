# installation media
You have to tell where the installation medium resides and if you want to make modifications (writable or read-only).
## --iso
This argument points to an iso image which will be mounted at /srv/nfs/mint. This is quick and read-only.
## --rw
Together with --iso it unpacks the content of the iso to /srv/nfs/mint. This allows you to edit the iso content as served to clients. This allows you to modify the preseed files like:
* /srv/nfs/mint/preseed/seed/linuxmint_custom.seed
* /srv/nfs/mint/preseed/skel/Desktop/Linux_user_instruction.pdf
* /srv/nfs/mint/preseed/scripts/post_install.sh
## --cubic
Cubic is an Ubuntu tool to create custom iso images and has also been used to create the linux_repair iso from a mint iso. If you use Cubic you can mount the project directory to /srv/nfs/mint such that clients directly boot from the source instead of from the ISO (which takes quite some time to create)
# Miscellaneous options
## --install_cubic
Install Cubic according to the instructions on the Cubic github page: (https://github.com/PJ-Singh-001/Cubic)
## --comment
This is text that will be put in boot options in the IPXE menu. Here you can describe the mint version for instance.
## --device
The installation will normally pick the correct ethernet interface if you have only one (like on most laptops). In case there are more, the program will show all interfaces and pick one. If this is not the correct one, you specify the interface here.
## --ip
You can specify another IP4 address if the default, 192.168.5.1, is not appropriate for you.
## -h or --help
A short help message