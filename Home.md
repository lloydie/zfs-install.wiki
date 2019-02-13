# Caveats
* **NOT** production quality.
* **BROKEN, only developers looking to assist with debugging should test !**
* **DONT USE ON DISKS WITH DATA YOU HAVEN'T BACKED UP**

# Status
- setting up testing environment. "proving a little challenging :)"
  - apt cache setup in vagrant machine to act as "cache server"
  - apt cache is provisioned in one script.
  - from their the zfs-install script can run as normal. "Failing, but that is the goal"
  - this makes each test-cycle much faster using the cache and doesn't change the script in any way that it won't run          "standalone"

# Install
**- please run in virtual machine or test machine. **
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

