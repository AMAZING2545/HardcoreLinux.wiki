## note

this is not GNU/Linux and some things might be incompatible with GNU based distros

## basic usage:

### installing a package
flashman install /path/to/package.tar

### list installed packages
flashman list

### uninstall a package
flashman uninstall package

### uninstall a package (forced)
sh /etc/installer/packages/uninstall

flashman uninstall package

### info about a package (version, dependencies)
flashman info package

### install remote package
curl https://raw.githubusercontent.com/AMAZING2545/HardcoreLinux/refs/heads/main/repo/list.sha256 | grep package

curl https://raw.githubusercontent.com/AMAZING2545/HardcoreLinux/refs/heads/main/repo/package.tar -o /tmp/package.tar

sha256sum /tmp/package.tar

flashman install /tmp/package.tar

### start service
initctl start service

### stop service
initctl stop service

### service info
initctl info service

### changing passwords
echo -e "password\npassword" | passwd user

### adding startup service
echo 'echo "service" >> /system/tmp/services'>> /system/scripts/00001-services