# make custom miZy ram disk

its very easy ) 

## Prepare

* **initrd.dir** - rootfs (put all files there in this dir)

## Pack

* `mksquashfs initrd.dir Initrd.sfs -b 512k -comp lzo` - make raw squashfs image **Initrd.sfs**
* `mkimage -A arm -O linux -T ramdisk -C none -a 0x43300000 -e 0x43300000 -n uInitrd -d Initrd.sfs uInitrd.sfs` - make packed ramdisk **uInitrd.sfs**

### Compression 

* best squashfs compress ratio args: `-b 512k -comp xz -Xdict-size 512k -Xbcj arm`
* fastest unpack args: `-b 512k -comp lzo`
* or average level args: `-b 512k -comp gzip`

## ram disk is ready

now u can use **uInitrd.sfs** as [miZy ram disk](https://github.com/hyphop/miZy-spi-image-builder) 


## About miZy

[miZy - github page ](https://github.com/hyphop/miZy)  - tiny fast embedded linux [miZy progect](https://hyphop.github.io/mizy/)









