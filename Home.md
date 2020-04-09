# How to configure a PXE server
## With Debian & dnsmasq as proxyDHCP
We can use 3 different boot loaders
* Pxelinux
* Grub
* ipxe

## Secure boot
The only way to pxe-boot a computer using secure boot is to use grub. Sadly, when using a dhcp-proxy server grub doesn't get all the necessary info. So you must use a proper dhcp server.

# What can I boot with my PXE server
* Linux installers
* Linux live systems
* Windows installer