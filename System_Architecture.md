# Variables:
To achieve unattended installation & consistency in builds, key values in both system & application configuration files have been variablized.  No manual editing of files other than adding values to following (2) files **BEFORE** executing _**open-ipcamera**_ install script required:
- _**variables-secure.sh**_: This file is where sensitive data is variablized and only sourced by a few scripts which configure users or require sensitive data input.  File encrypted with user's GPG Public Key after install and moved to persistent location for archival purposes.
- _**variables.sh**_: Non-sensitive user data lives here and is sourced by **ALL** scripts.  It's retained after the full install and sourced during subsequent "**open-ipcamera**_" upgrades.

# Install Script: "_**open-ipcamera-config.sh**_"
The script "_**open-ipcamera-config.sh**_" calls all other files, which in turn source the variables & _**functions.sh**_.  This modular design makes it easy to add or modify features.

After providing the required values in _**variables-secure.sh**_ & _**variables.sh**_, execute the install script (remain user "_**pi**_"):\
    `cd open-ipcamera`\
    `sudo open-ipcamera-config.sh`

# Storage: Local
- **USB Flash Storage**: storage checked for presence of exFAT formatted USB Flash thumb drive and if fount, _**open-ipcamera**_ automagically configures automounting of it. Motion detected images are written to this USB Flash storage to avoid hammering the MicroSD car the OS lives on.  Also, application logging for _**Motion**_ & _**MSMTP**_ write their logs here.
- **MicroSD Card**: Linux OS lives here and SystemD writes persistent log data here (couldn't abstract Systemd logging; can't be pointed away from _**/var**_ on the SD card)

# Storage: Cloud
The user supplies their Dropbox API Access Token in _**variables-secure.sh**_ and the _**dropbox-accessToken.sh**_ automatically configures the access.  Images are written to USB Storage, then after being successfully transferred to Dropbox, the USB copies are deleted ensuring the local storage never fills to 100% and if the _**open-ipcamera**_ is stolen, the bad guys can't know what it recorded ;-)

# Authentication:
- **Local Access:** Auto-login disabled and default password for user _**pi**_ changed to value specified in "_**variables-secure.sh**_.  "root user's password is also set according to variable specified in _**vvariables-secure.sh**_
- **Remote Access:** SSH Public Key access configured in _**/etc/ssh/sshd_config**_ for user _**pi**_ with the Public Key pasted into a variable in _**variables.sh**_

# Package Management:
Changing the package list is simple: just edit the appropriate text file to add or remove a package(s) **BEFORE** executing the install script _**open-ipcamera-config.sh**_:
- _**packages-list-optional.txt**_: Add/remove packages from list
- _**packages-list-purge.txt**_: Add/remove packages from list
- _**packages-list-required.txt**_ **NOTE:** only **ADD** to this list, do **NOT** delete any "_**required**_" packages from it or you will **BREAK** the open-ipcamera install process!

These package lists are loaded into arrays and iteratively parsed in loops to install/remove system packages by the script _**packages.sh**_

# User Management:
Linux & Application users are only created/modified during the initial install of _**open-camera**_:
- "_**pi**_" User: Default password changed, added to the Group "motion"
- "_**root**_" User: Default password changed
- "_**Motion**_" User: A user for the streaming & motion dection application is set
- "_**SNMP**_" User: Read-Only SNMP v3 user created and its' _**Auth**_ & _**Encrypt**_ passwords set

Usernames & passwords are set for these users in _**variables-secure.sh**_ and this file is sourced by the scripts that configure these users.  After the initial install, _**variables-secure.sh**_ is GPG encrypted.  Changing passwords and adding users is at this point an end-user responsibility.

# Monitoring
- **SNMP:** An _**SNMP v3**_ Read-Only user is configured during the full install according to the _**Auth**_ & _**Encrypt**_ passwords the user set in _**variables-secure.sh**_.  Management of SNMP users is a manual task after the initial install of _**open-ipcamera**_
- **Heat-Alerts:** A SystemD _**SERVICE**_ is configured to execute using a SystemD _**TIMER**_ to test the _**Raspberry Pi's**_ temp and test it against the values for the warn and shutdown variables the user entered in _**variables.sh**_. An email alerts are sent if either of these thresholds are reached.

# Upgrades
Releases are tagged in _**Git**_ according to the _**Symantic Versioning**_ scheme. Since there's no local _**Git**_ repo after an an install or upgrade- they're deleted- the version of the current installation on a local file _** /home/pi/open-ipcamera-scripts/version.txt**_ is checked against the latest tag found on _**Github.com**_.  The local & remote tags are compared and if the tag found on Github is greater, the script does a `git clone`, pulling-down latest _**open-ipcamera**_ release into Pi and prints last annotated tag for. User reviews changes and can either proceed or back out of the upgrade by exiting the script.

To perform an _**upgrade**_ (remain user "_**pi**_"):\
    `cd open-ipcamera-scripts`\
    `sudo ./open-ipcamera_upgrade.sh`

If the user presses "**ENTER**", local _**variables.sh**_ current and new _**variables.sh**_files are merged and checked for new empty variables. If any found, script alerts user they require data and exists. If **NOT**, script proceeds with upgrade.  Unlike a full install, an upgrade uses the _**variables.sh**_ file you already completed so it's a lot quicker and (generally) requires not much effort you the user's part.

The upgrade script executes _**open-ipcamera-config**_. Scripts the main install script calls which are designed to only be executed ONCE are wrapped in conditional logic which tests for the change and if found, install script will now not call this subsidiary script.  The version specified in /home/pi/open-ipcamera-scripts/version.txt**_ is upgraded to the one just installed, the _**variables.sh**_ file copied back to a persistent location and the local upgrade repo deleted.

# Encryption
The script _**encryption.sh**_ downloads the KeyID of the Public Key user specified in _**variables.sh**_ as well as _**open-ipcamera**_ Developer's Public Key used to GPG sign tagged releases in Github.com. The gnupg keyserver can be flaky, so script just loops until its' successfully downloaded both Public Keys. **NO** private GPG keys live on the _**open-ipcamera**_ host.

At the end of the full install, _**variables-secure.sh**_ is encrypted with the **USER's** Public Key (not the Developer's) and moved to a persistent location for archival before the install directory is deleted at the end. Presently this is the only file encrypted by _**open-ipcamera**_

Might be a bit more to it all, but these are the key points of interest about the _**open-ipcamera**_ architecture