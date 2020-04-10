# Boot official live-cds
Live-cds are great for using as rescue systems. Our tftp server will offer the kernel and first initrd image, then root fs wil be mounted by NFS.

[Debian livecd](https://github.com/cesetxeberria/pxeserver/wiki/Debian-live-cd)

[Ubuntu livecd](https://github.com/cesetxeberria/pxeserver/wiki/Ubuntu-live-cd)

## Create your custom live-cds
Official livecds are good, but aren't optimized for NFS root. When shutting down, systemd turns off the network and computer hangs at this final step. So it isn't totally off unless you unplug it. To fix this issue it's possible to build your own livecd. In this way, it will be optimized for your needs too.

[Custom Debian livecd](https://github.com/cesetxeberria/pxeserver/wiki/Custom-debian-based-livecd)