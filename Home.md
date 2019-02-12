# Welcome to the zfs-install

This project was originally forked from [ghfields/rpooler](https://github.com/ghfields/rpooler). thanks garrett.
_but to be honest in its current state it doesn't not represent basically anything in original script ;(._

While many people have scripted the various wiki's documenting the process to get ZOL, each of these solutions generally offer a single distribution install. Alot have various scripts for various distributions. This project's goal is to combine all the distributions into a single script.

In particular the zpool setup is something i'm going to spend alot of time on. With full vdev support.

# Status
- **NOT** production quality.
_**- unstable, only developers looking to assist with debugging should test !**_
- im having issues with grub/uefi/bios. If anyone can shed debug, that would be awesome !
- initial vagrant ubuntu/bionic64 builds.


- user input may be required, fully automatic build needs further testing.
- please run in virtual machine or test machine.  
***DONT USE ON DISKS WITH DATA YOU HAVEN'T BACKED UP**

# Install
- run zfs-install.sh on machine.
or
- zfs-install/test/ubuntu/bionic64/vagrant up
 
# Todo
- initial portability refactor, waiting code review.
- beta ubuntu/bionic64 "first os"
 - various TODO and FIXME in zfs-install.sh
- Vagrantfile
- Travis
- Packer
- beta release.

# Packer
- I'm new to packer but this tool is awesome. Just going through docs etc.

- Consideration of the potential of this tools capabilities in relation to this project needs further investigation. 

- It provides all the hooks necessary and is well hashicorp well respected code quality etc. Any and possible all "scripted" code would be well served being moving into the hashicorp work flow, with all the benefits, providers etc furthermore once i understand the entire capabilities i believe additional capabilities not even an option in the standard "script" environment are simple available. Primarily the intergration with the entire hashicorp suite provide the "right" path moving forward.

