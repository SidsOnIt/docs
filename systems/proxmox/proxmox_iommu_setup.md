ProxMox Setup for PCIe Passthrough

-Ensure your cpu/mobo support IOMMU and enable all related settings to for iommu, some manufacturers use different names for this technology, it may be split up into multiple options needing to be switched in the firmware as well-

- Legacy Systems; Add IOMMU Support- (Do Both 1/2)

run:

nano /etc/default/grub

(change correct bullion to on)

GRUB_CMDLINE_LINUX_DEFAULT=“quiet intel_iommu=on”

- OR -

GRUB_CMDLINE_LINUX_DEFAULT=“quiet amd_iommu=on”

Save file and close

run (it won’t work otherwise):

update-grub

- EFI Boot Systems; Add IOMMU Support- (Do Both 2/2)

nano /etc/kernel/cmdline

(add correct line from below)

intel_iommu=on

- OR -

amd_iommu=on

Save file and close

run:

proxmox-boot-tool refresh

- Load VFIO modules at boot-

run:

nano /etc/modules

(add these, with an extra space under comment lines end)

vfio

vfio_iommu_type1

vfio_pci

vfio_virqfd

Save file and close

- Blacklist graphic drivers (optional)-

echo “options vfio_iommu_type1 allow_unsafe_interrupts=1” > /etc/modprobe.d/iommu_unsafe_interrupts.conf

echo “options kvm ignore_msrs=1” > /etc/modprobe.d/kvm.conf

echo “blacklist nouveau” >> /etc/modprobe.d/blacklist.conf

echo “blacklist nvidia” >> /etc/modprobe.d/blacklist.conf

- Configure GPU for PCIe Passthrough-
- Find your GPU
    
    lspci
    
- Enter the PCI identifier
    
    lspci -n -s 82:00 -v
    
- Copy the HEX values from your GPU here:
    
    echo “options vfio-pci ids=####.####,####.#### disable_vga=1”> /etc/modprobe.d/vfio.conf
    
- Apply all changes-

update-initramfs -u -k all

–REBOOT–