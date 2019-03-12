# open-ipcamera FEATURES:
You won't find this many features in expense network cameras marketed to enterprise:
- **Update in-place** functionality:  No need to uninstall/re-install when a new release is cut
- Automatically configures IPv4 & IPv6 addressing in any required config files
- Camera emails you its' address so you can locate it on a network without a local connection
- Enables camera in Raspbian and disables red LED activity light
- Sets Kernel driver for camera to automatically load on boot
- Installs & configs _**Motion**_ video camera package
- Installs & configs _**MSMTP**_ package for email alerts on motion detection
- Abstracts data from MicroSD card storage which hosts the OS to a USB flashdrive formatted for EXFAT
- Automounts ExFAT formatted USB Flash Drive storage on ALL 4 USB Ports and unmounts it after 5 minutes of inactivity
- Uploads camera evidence to a Dropbox account in cloud
- Sets CPU Affinity run OS process on CPUs 0-2 and the application process exclusively on CPU 3 to ensure zero contention
- SNMP V3 configured
- Heat Monitoring for user configurable thresholds: **WARN** & **SHUTDOWN**
- Changes default editor FROM nano TO standardized vim
- Sets hostname to value you specified in a variable
- Disables Autologin and sets passwords for users _**pi**_ & _**root**_
- Configs passwordless login by adding a Public Key **YOU** specify in a variable to _**~/.ssh/authorized\_keys**_ and configuring _**/etc/ssh/sshd\_config**_
- Configs an ECDSA 521 bit SSH Keypair
- Configs GPG Public Key Encryption
- Disables boot splash screen so errors can be observed as host rises-up
- Creates a graph showing the order SystemD services rise-up in to aid in troubleshooting
- Troubleshooting script automates fault analysis (to a degree) using a structured approach

And best of all: _**No back door installed on your cameras from dishonest vendors!**_. You can review the code that configures your camera and be 200% sure you're the only one with access to it!  