# Prepare the server
First of all we have to prepare our PXE server using one of these bootloaders

* [Pxelinux](https://github.com/cesetxeberria/pxeserver/wiki/Pxelinux)
* [GRUB](https://github.com/cesetxeberria/pxeserver/wiki/GRUB)
* [ipxe](https://github.com/cesetxeberria/pxeserver/wiki/ipxe)

We also need to [configure it as a nfs server](https://github.com/cesetxeberria/pxeserver/wiki/Set-up-a-NFS-server).

Get the [Windows 10 installation iso](https://www.microsoft.com/en-us/software-download/windows10ISO). Get the link and download it using wget.

# Prepare Windows PE img for memdisk (syslinux and grub bios only)

As root user install wimtools and cabextract
```
apt-get install wimtools cabextract
```

Create a new folder for the img file and copy memdisk to this folder.
```
mkdir -p /home/tftp/winpeimg
cp /usr/lib/syslinux/memdisk /home/tftp/winpeimg/
```

Enter the newly created directory, create a new one and mount the Windows 10 installation iso. Then create a minimal Windows PE image using mkwinpeimg and umount the iso.
```
cd /home/tftp/winpeimg
mkdir iso
mount Win10_1909_English_x32.iso iso
mkwinpeimg --windows-dir=./iso winpe.img
umount iso
```

## Add Windows PE img to your boot menu.
This method is for bios clients only. There's no way to boot a Windows PE image with memdisk in uefi mode.
### Using syslinux
>nano /home/tftp/syslinux/bios/pxelinux.cfg/default
```
label WindowsPE
 kernel tftp/winpeimg/memdisk  
 initrd tftp/winpeimg/winpe.img    
 append raw
```

### Using grub
>nano /home/tftp/grub/grub.cfg
```
menuentry "Windows PE img" {
 linux /systems/winpeimg/memdisk raw
 initrd /systems/winpeimg/winpe.img
}
```

# Prepare Windows PE files for wimboot (grub and ipxe only)
Create a new folder for the Windows PE files. Enter the newly created directory, download latest [wimboot](https://github.com/ipxe/wimboot) release and extract it.

```
mkdir -p /home/tftp/winpewim
cd /home/tftp/winpewim
wget http://git.ipxe.org/releases/wimboot/wimboot-latest.zip
aunpack wimboot-latest.zip
cp wimboot-2.6.0-signed/wimboot .
rm -R wimboot-2.6.0-signed
```

Create a new directory and mount the Windows 10 installation iso. Then copy `boot/bcd`, `boot/boot.sdi` and `sources/boot.wim` files and umount the iso.

```
cd /home/tftp/winpeimg
mkdir iso
mount Win10_1909_English_x32.iso iso
cp iso/boot/bcd .
cp iso/boot/boot.sdi .
cp iso/sources/boot.wim .
umount iso
```

## Add wimboot to your boot menu.
This method doesn't work with syslinux or grub in efi clients. ipxe works on both bios and efi clients. 
### Using grub
>nano /home/tftp/grub/grub.cfg
```
menuentry "Windows PE" {
 linux /systems/winpewim/wimboot
 initrd /systems/winpewim/bcd
 initrd /systems/winpewim/boot.sdi
 initrd /systems/winpewim/boot.wim
}
```

### Using ipxe
>nano /home/tftp/ipxe/default.ipxe
```
:winpe
kernel /systems/winpewim/wimboot gui
initrd /systems/winpewim/bcd BCD
initrd /systems/winpewim/boot.sdi boot.sdi
initrd /systems/winpewim/boot.wim boot.wim
boot ||
goto MENU
```