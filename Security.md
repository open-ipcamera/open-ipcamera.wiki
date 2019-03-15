IT Security is a HUGE topic, and I've tried to build it into the design of _**open-ipcamera**_ where I could, but here are some things you need to consider about maintaining the integrity of your camera network.  Here are a few aspects of security relating to not only _**open-ipcamera**_'s but really all networked cameras you need to be aware of:

**Local Access**:
---
- Nobody should be able to approach a camera without being either recorded by it, or another camera covering an approach to it.
- These _**Raspberry Pi**_'s contain unencrypted password data.  Although _**open-ipcamera**_ encrypts _**variables-secure.sh**_, clear-text passwords do exist in configuration files for the Dropbox API Access Token, _**/etc/motion/motion.conf**_ and the smtp relay user in _**/etc/msmtprc**_.  Anybody who could gain physical possession of the Pi could see what's on the Pi's MicroSD card.  However, you'd have a picture of the person tampering with the camera and could then change these logins immediately. Position cameras beyond easy reach.

**Remote Access**
---
- **Firewall configuration** is **NOT** configured by _**open-ipcamera**_.  You need to restrict remote access in your cameras in your firewall.  If you have IPv6 connectivity, don't forget to whack some rules in the IPv6 FW tables if your cameras are receiving _**IPv6 Global Unicast network addresses**_.  These are world-reachable and do not sit behind a NAT.
- Join _**open-ipcameras**_ to their own subnet in a DMZ, where you can initiate connections to them, but they cannot initiate a new connection back to your side of the FW.
- SSH Public Key Authentication is configure by _**open-ipcamera**_.  It's strongly advised you do not enable passwords in SSH. Stay with Key-based authentication access
- Use complex passwords for applications.  Don't use silly passwords for _**Motion**_ (the Motion Detection & video streaming app used by _**open-ipcamera**_), or you risk a third-party potentially having parity access to your video streams as yourself in which case your security has now become a liability.  Bad guys can monitor your cameras to be sure you're not around and visit your premises ;-)

**Security Updates**:
---
_**open-ipcamera**_ has the facility to be upgraded in-place. It uses _**Semantic Versioning**_ with the following format: _**MajorRevisions**_._**MinorRevisions**_._**PatchNumber**_  The last two digits are _**PatchNumber**_ and show an update for some bug or security error, whereas any increase in the first two sets of digits indicate new features/improvements of some degree. When you run the upgrade, the tag of the new release is printed detailing what the changes were so you can make an informed decision whether to proceed with the update.

Consultancy is available if you either need help configuring security, or validating your own measure don't have holes in them: [Consultancy_Wiki_Page](https://github.com/open-ipcamera/open-ipcamera/wiki/Consultancy)

Anyway, just some things to consider when setting up your _**open-ipcamera**_ installations
