# CentOS7

##

You need to setup the following:

1. Network: IPv4 manual; DNS 8.8.8.8; Search bivio.biz; (Do not set hostname.)
1. Software: Minimal install
1. Disk: Maybe need to reclaim space if machine was installed already. Use automatic partitioning.
1. Begin installation
1. Root: set password. Do not create any users.

After the install, init rsonf with key.

set the hostname and install salt:

```bash
curl radia.run | bash -s /rsconf
```

## Notes

https://dougvitale.wordpress.com/2011/12/21/deprecated-linux-networking-commands-and-their-replacements/


http://stackblog.us/2016/04/18/how-to-remotely-install-centosrhel-7-with-an-idrac-express/
