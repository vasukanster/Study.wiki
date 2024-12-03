Virtualization is a technology that allows you to run multiple virtual instances of computers (called virtual machines, or VMs) on a single physical machine. It creates a virtual environment that behaves like a real computer with its own operating system (OS), applications, and resources. Virtualization is used for various purposes, including testing, resource optimization, running multiple operating systems simultaneously, and creating isolated environments for security or development.

## Types of Virtualization

### Full Virtualization:

* The virtual machine is fully isolated from the host system. The virtual machine runs an operating system and applications just like a real physical computer.
* The hypervisor (software that manages VMs) provides the necessary resources for the VM without needing direct access to the host OS.
* Examples: VMware, KVM (Kernel-based Virtual Machine), VirtualBox.

### Paravirtualization:

* The virtual machine runs its own operating system, but the OS is modified to be aware of the hypervisor. The VM communicates directly with the hypervisor for more efficient resource management.
* Paravirtualization improves performance compared to full virtualization but requires modification of the guest OS.
* Example: Xen (when using paravirtualization mode).

### Containerization (Lightweight Virtualization):

* While not technically full virtualization, containers allow you to run isolated environments on a host OS using technologies like Docker and Kubernetes. Containers share the host's OS kernel but run applications in isolated environments.
* Containers are more lightweight and faster than full virtual machines but lack some of the complete isolation of VMs.
* Example: Docker, Podman, LXC.

## Hypervisors

A hypervisor is the software layer that enables virtualization by managing the creation, execution, and operation of virtual machines. There are two types of hypervisors:

### Type 1 Hypervisor (Bare-metal):

Runs directly on the host machine hardware without a host operating system.
It controls the hardware and manages virtual machines, providing better performance and efficiency.
Example: VMware ESXi, Microsoft Hyper-V, Xen.

### Type 2 Hypervisor (Hosted):

Runs on top of a host operating system. The host OS manages the physical hardware, and the hypervisor runs as an application within it.
Type 2 hypervisors are generally easier to set up and use, but they are less efficient than Type 1 hypervisors.
Example: VMware Workstation, VirtualBox, Parallels Desktop.

![image](https://github.com/user-attachments/assets/3086f51b-cb3b-4588-a61b-eadfbe299b8f)

## KVM

KVM (Kernel-based Virtual Machine) is a popular open-source virtualization technology built into the Linux kernel. It enables you to run multiple virtual machines (VMs) on a physical machine by turning the Linux kernel into a hypervisor. KVM allows you to virtualize entire systems (i.e., running full operating systems) on a host machine, providing isolation, resource management, and efficient utilization of system resources.

* Hardware Virtualization: KVM leverages hardware virtualization features provided by modern CPUs, such as Intel VT-x and AMD-V, to improve performance.
* Integration with Linux: KVM is built directly into the Linux kernel, so no additional software or hypervisor is required. It integrates seamlessly with Linux-based systems.

### KVM Architecture
KVM is made up of two main components
* KVM Kernel Module: This is the core of KVM and is part of the Linux kernel. It provides the infrastructure for managing virtual machines and hardware virtualization.
* QEMU (Quick Emulator): While KVM provides the virtualization capability, QEMU is used to handle the I/O and management of virtual machines. QEMU provides emulation for devices like hard drives, network interfaces, and graphics. QEMU works in conjunction with KVM to create fully virtualized systems.

![image](https://github.com/user-attachments/assets/64a6f4a0-6653-499e-8b94-0c67daf0a922)

### Key Components in a KVM Setup
* Libvirt: A toolkit that provides an API for managing virtualization technologies. It is commonly used for managing KVM virtual machines through tools like virt-manager or virsh.
* Virt-Manager: A GUI-based management tool that allows users to create, manage, and control KVM virtual machines.
* VirtIO: A set of drivers designed for high-performance I/O virtualization. VirtIO drivers are used to provide efficient network and disk I/O in KVM VMs.

### How to Set Up KVM on Linux

1. check for Hardware Virtualization Support (>1 means supports)

        $ egrep -c '(vmx|svm)' /proc/cpuinfo

2.  Install KVM and Required Packages

        $ sudo apt update
        $ sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager

3. Verify Installation (you should see kvm and kvm_intel or kvm_amd)

        $ lsmod | grep kvm

4. Start and Enable the libvirt Service

        $ sudo systemctl enable libvirtd
        $ sudo systemctl start libvirtd

5. Create Virtual Machines

    using the virt-manager GUI

        $ virt-manager

    virsh command-line tool

        $ sudo virt-install --name myvm --ram 2048 --disk path=/var/lib/libvirt/images/myvm.qcow2,size=10 --vcpus 2 --os-type linux --os-variant ubuntu20.04 --network network=default --cdrom /path/to/ubuntu.iso

6. Access Virtual Machines (You can then connect to the VM using a console tool like virt-viewer or virt-manager.)

        $ sudo virsh start myvm

## Your VM in Azure Cloud

To upload your own virtual machine (VM) to Microsoft Azure, you need to follow a process that involves creating a custom VM image and then uploading it to Azure's cloud storage (Azure Blob Storage) before finally creating a VM from that image. Below are the detailed steps to upload and deploy your own VM in Azure:

### Prerequisites:

* Azure Subscription: You must have an active Azure account/subscription.
* Azure CLI: Install and configure Azure Command Line Interface (CLI).
* Azure Storage Account: You'll need an Azure storage account to upload the VM disk image.
* Azure Virtual Machine: You need to have a VM image that you want to upload (e.g., from a local system or an existing VM).

### Steps to Upload Your Own VM to Azure Cloud

**Step 1:** Prepare Your VM Image

Before uploading your VM to Azure, you must prepare a disk image of your local VM Convert VM to VHD format (if necessary). Azure supports VHD (Virtual Hard Disk) and not the VMDK (VMware) format. If your VM is in a format like VMDK, you'll need to convert it to VHD.

If the VM is using a .vmdk file, you can convert it using VMware tools or qemu-img on Linux or using Vmdk2Vhd.exe

    $ qemu-img convert -f vmdk -O vhd yourvm.vmdk yourvm.vhd
	
If you're using VirtualBox, you can use the following command:

    $ VBoxManage clonehd yourvm.vdi yourvm.vhd --format VHD

If you're using Hyper-V, you can export the VM and convert its .vhdx to .vhd if necessary using

    $ Convert-VHD -Path "C:\path\to\yourvm.vhdx" -DestinationPath "C:\path\to\yourvm.vhd"

**Step 2:** Create a Storage Account in Azure by login to azure account, you can achive via UI provided from azure or using cli as below

Login to Azure

    $ az login
	
Create a Resource Group (if you don't already have one)

    $ az group create --name myResourceGroup --location eastus
	
Create a Storage Account: You need a storage account to upload the VM image. You can create a new one

    $ az storage account create --name mystorageaccount --resource-group myResourceGroup --location eastus --sku Standard_LRS
	
Create a Container in the Storage Account: Containers are used to organize the data in Azure Blob storage.

    $ az storage container create --name vhds --account-name mystorageaccount

**Step 3:** Upload the VHD File to Azure Blob Storage, you can achive via UI provided from azure or using cli as below

Get the Storage Account Key:

    $ account_key=$(az storage account keys list --resource-group myResourceGroup --account-name mystorageaccount --query '[0].value' --output tsv)

Upload the VHD File: Use the Azure CLI to upload your VHD file to the Blob Storage container you created earlier:

    $ az storage blob upload --container-name vhds --file /path/to/yourvm.vhd --name yourvm.vhd --account-name mystorageaccount --account-key $account_key
	
**Step 4:** Create a Virtual Machine Image from the VHD, you can achive via UI provided from azure or using cli as below

Create a Managed Image: After uploading the VHD, use it to create an image in Azure:

    $ az image create --resource-group myResourceGroup --name myCustomVMImage --source https://mystorageaccount.blob.core.windows.net/vhds/yourvm.vhd

**Step 5:** Deploy the Virtual Machine Using the Custom Image

Create the VM from the Image: Once the image is created, you can use it to create a new virtual machine:

    $ az vm create --resource-group myResourceGroup --name myCustomVM --image myCustomVMImage --size Standard_DS1_v2 --admin-username azureuser --generate-ssh-keys

Access the VM: Once the VM is created, you can access it using the provided SSH key (if applicable) or through the Azure portal.

    $ ssh azureuser@<your-vm-public-ip>

Ref:
1) https://www.cloud4u.com/blog/virtualization/
2) https://doc.opensuse.org/documentation/leap/virtualization/html/book-virtualization/cha-kvm-intro.html
3) https://phoenixnap.com/kb/hyper-v-ubuntu
4) https://techwithjasmin.com/virtualization/convert-vmdk-to-vhdx-and-run-it-on-hyper-v/
5) https://www.nakivo.com/blog/hyper-v-nested-virtualization-on-azure-complete-guide/