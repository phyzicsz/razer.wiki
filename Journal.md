To get the Intel Wireless AC 9560 card working:

`sudo add-apt-repository ppa:canonical-hwe-team/backport-iwlwifi`

`sudo apt-get update`

`sudo apt-get install backport-iwlwifi-dkms`

To "fix" sleep issue (/etc/default/grub):

GRUB_CMDLINE_LINUX="button.lid_init_state=open" (dont forget to sudo update-grub)

