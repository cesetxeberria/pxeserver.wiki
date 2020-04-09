# How to configure a PXE server
## With Debian & dnsmasq as proxyDHCP
We can use 3 different boot loaders
### Pxelinux
Pros:
* Simple to configure.
* Easy to read config files.

Cons:
* Need separate files for EFI and bios.
* Can't do secure boot.
* Can't load Windows WIM fles in EFI or bios mode

[Setup a Debian PXE server with dnsmasq & pxelinux](https://github.com/cesetxeberria/pxeserver/wiki/Set-up-a-debian-pxe-server-with-syslinux)
### Grub
Pros:
* Same configuration for EFI & bios mode.
* Flexible menus.
* Can do secure boot. But NOT in dhcp-proxy mode (see below).

Cons:
* Not so simple to configure. Menu files can be a pain in the ass.
* Need some workarounds for proxy-dhcp.
* Can't load Windows WIM files in EFI mode

[Setup a Debian PXE server with dnsmasq & grub](https://github.com/cesetxeberria/pxeserver/wiki/Set-up-a-debian-pxe-server-with-grub)

### ipxe
Pros:
* Can load Windows WIM files in bios and EFI mode.
* Same configuration for EFI & bios mode.
* Flexible menus.

Cons:
* Can't do secure boot.

[Setup a Debian PXE server with dnsmasq, ipxe & FOG's precompiled files](https://github.com/cesetxeberria/pxeserver/wiki/Set-up-a-debian-pxe-server-with-ipxe-using-FOG-files)

[Setup a Debian PXE server with dnsmasq, ipxe & Debian's precompiled files](https://github.com/cesetxeberria/pxeserver/wiki/Set-up-a-debian-pxe-server-with-ipxe-using-standard-debian-files)

[Setup a Debian PXE server with dnsmasq, ipxe & our own compiled files](https://github.com/cesetxeberria/pxeserver/wiki/Set-up-a-debian-pxe-server-with-ipxe-using-custom-compiled-files)

## Secure boot
The only way to pxe-boot a computer using secure boot is to use grub. Sadly, when using a dhcp-proxy server grub doesn't get all the necessary info. So you must use a proper dhcp server.

# What can I boot with my PXE server
Whatever you want!

## Linux installers
Debian installer

## Linux live systems
Debian livecd
Ubuntu livecd

## Windows installer
### Bios mode only
WindowsPE with pxelinux & memdisk
WindowsPE with grub & wimboot

### Bios & UEFI
WindowsPE with ipxe & wimboot