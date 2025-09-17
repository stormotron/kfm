[K]VM [F]requency [M]eter version 0.0.1
=======================================

KFM is free software for measuring processor speed of QEMU-KVM virtual machine. This software measures speed indirectly, via the TSC timer. While the accuracy of absolute readings may suffer (there may be small errors), the accuracy of relative readings should be within normal limits. Thus, this software can be used as a tool for evaluating performance in a first approximation, comparing two hypervisors, and measuring stability. The program is supplied as a bootable image (kfm.img) consisting of an MBR record, a Stage2 bootloader, and a 32-bit system kernel that performs tests and displays system information.

1) This image can be written entirely to disk. Please note that in this case, you will lose all data stored on your drive. To do this, copy the image to your disk as follows:

```
# dd if=kfm.img of=/dev/vd<YOUR_DRIVE_ID>
```

2) You can also load this software using grub2 (+memdisk) from your virtual machine using the following configuration:

```
menuentry "KFM" {
    set kfm_img="/boot/kfm.img"
    set memdisk="/boot/memdisk"

    linux16 $memdisk
    initrd16 $kfm_img
}
```

![Screenshot](sample.jpg)