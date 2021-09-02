_Warning: Computers are weird and human errors happen so make sure to backup anything you can't afford to lose_


1. You already have a VM created (or having used the prebuilt images). You must shut the VM down. Resize the hard disk from the settings. And save the changes.
2. You must now boot from a live Linux ISO (set it to be the first in the boot order)
3. Now we will resize the partition size

```
sudo fdisk -l # List the partition tables 


sudo fdisk /dev/sda # replace /dev/sda with the device whose partition you want to resize (of type Linux filesystem)

# You should get a prompt "Command (m for help):" 
Enter "p" to list the partitions # Identify the partition number you want to resize.  

# Delete that partition
Enter "d" , and enter the desired partition number


# Use the option n to create a new partition. 
Follow the prompts, make sure that you create it with the same starting disk sector as before and leave the last sector as what fdisk recommends by hitting enter

#  Check the partition table to ensure that the partitions are created as required using the p option.
Make sure everything is OK

# Write the changes with the w option when you are sure they are correct.


Then run fsck on that partition "e2fsck /dev/sda2" for example

# Resize the filesystem now so that it expands so you can use the extra space
resize2fs /dev/sda2 # Replace /dev/sda2 with your partition  (this is for ext2/3/4 File System which is what you are probably using, if not use the alternative for your filesystem - you can find out by running `` lsblk -f | grep sda2`` (replace sda2 with the partition that you want to resize to find its filesystem)

# Check if now you have more storage space
You can use your graphical user environment or run df -H. 
```

Following correspondence with @SugarRayLua additions

- an Ubuntu Live ISO would do
- As for resizing I was not aware of the lack of easy way to do it via UTM - so I suggest shut the vm, locate the .qcow2 file. (It will be in `~/Library/Containers/com.utmapp.UTM/Data/Documents/{NAME_OF_YOUR_VM}/Images/`)
- `qemu-img resize image.qcow2 +SIZE` (where SIZE is the size (e.g. 10G for 10 gibibytes).) 
- And then follow the instructions to resize the partition to make use of the extra virtual hard drive space (the .qcow2 expansion) and resizing the filesystem for the same. 


Be wary and be curious!