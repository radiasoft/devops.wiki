# Setting Up Mac

## Follow initial setup

Go through the normal setup process to create your account.

Do not load any other software yet.

## Turn On FileVault

Encrypt the drive by going to System Preferences > Security & Privacy to turn on FileVault. Click "Turn On FileVault..." under the FileVault tab:

![Step 1](i/mac-filevault-1.jpg)

Select "Create a recover key and do not use my iCloud account" and then click "Continue"

![Step 2](i/mac-filevault-2.jpg)

The recovery key will be shown on the next page. Write it down in a permanent location and then click Continue.

![Step 3](i/mac-filevault-3.jpg)

The encryption process will take some time:

![Step 4](i/mac-filevault-4.jpg)

## Install Programs

- [ ] Chrome
- [ ] VirtualBox
- [ ] Vagrant
- [ ] iTerm (optional)
- [ ] setup home and vagrant

```sh
curl radia.run | bash -s home
. ~/.bashrc
radia_run vagrant-sirepo-dev
```

Admin:
- [ ] email alias
- [ ] email smtp
- [ ] github
- [ ] skype
- [ ] hangouts

Paul says later:
- [ ] ownCloud
- [ ] Slack
