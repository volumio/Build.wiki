In windows you can directly convert a "Volumio Audiophile Music Player for PC (X86/X64).img" file to .vmdk with VirtualBox: 
- Go to your VirtualBox install folder and open a windows terminal here
- type: VBoxManage convertfromraw "path to the\volumio-x.xxx-xxxx-xx-xx-x86.img" "path to the new\volumio.vmdk" --format VMDK
- You can use the new .vmdk file in a new volumio virtual machine
- May work with VmWare ...