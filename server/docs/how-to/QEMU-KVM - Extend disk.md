# QEMU/KVM: Extend disk

1. Shutdown the VM
2. On the VM host: `sudo qemu-img resize /srv/libvirt/images/vm.qcow2 +50G`
3. Attach a GParted disk to the VM and update boot order to boot from the GParted disk
4. Start the VM
5. Use GParted to extend the existing partition to use the new space
6. Extend the LV using `sudo lvextend -l +100%FREE /dev/mapper/vg0-root` (Option `-r` to resize FS errors on `execpv`). Use `-L +2G` to extend by a specific size.
7. Run `sudo e2fsck -f /dev/mapper/vg0-root` (prerequisite for resize2fs)
8. Extend the FS using `sudo resize2fs /dev/mapper/vg0-root`
9. Shutdown the VM and detach the GParted disk
10. Start the VM and verify the new disk space is available using `df -h`
