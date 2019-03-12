_**open-ipcamera**_ does **NOT** require a mail relay to be configured.  However, if you want to receive motion detection & heat alerts, as well as receive an email telling you the address your _**open-ipcamera**_ was assigned on a network, details for a working mail relay must be provided in _**variables-secure.sh**_ prior to installing open-ipcamera.

There are (2) Options for receiving alerts from your _**open-ipcamera**_:
---
- **Option A**: **Self-Hosted Mail Relay**.  Difficult without skills configuring mailservers, which are complex beasts.  A dedicated SASL user should be configured, the username and password for which will be plugged-in to _**variables-secure.sh**_ Setting up your own mailserver will be a big project in itself if you're not au fait with them.
- **Option B**: **gSuite Mail Account**. Easiest. Enable relaying in your gSuite account and plug-in login details to _**variables-secure.sh**_. Setup a dedicated gSuite account to avoid compromise of business mail were this account compromised.

Dropbox will still shift the pictures up to your account even without a mail relay, but you just wouldn't be notified of a detection event.  You could periodically just check for pictures in the Dropbox app on your phone, but obviously you will not know about detection events in real-time.

**Trust me:** the alerting feature is slick and you want it.
