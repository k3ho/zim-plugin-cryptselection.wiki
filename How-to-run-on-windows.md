## Install Plugin
* Download release 0.69.1 to the plugin directory (https://github.com/deshaion/zim-plugin-cryptselection/releases/tag/0.69.1)
## Install PGP
* Download and install **Simple installer for the current GnuPG** from https://gnupg.org/download/index.html
![](https://raw.githubusercontent.com/k3ho/zim-plugin-cryptselection/master/wiki/gnupg_download.jpg)
* reboot (in my case `gpg` command became seen for python only after reboot)
* run command in cmd
`gpg --gen-key`
Keep uid from `gpg --list-keys` for Encryption command. In screenshot it is **Hello**
![](https://raw.githubusercontent.com/k3ho/zim-plugin-cryptselection/master/wiki/gpg_list_keys.jpg)
## Configure plugin in Zim
* encryption command: `gpg --always-trust -ear UID`
* decryption command: `gpg -d`
![](https://raw.githubusercontent.com/k3ho/zim-plugin-cryptselection/master/wiki/preferences.jpg)
