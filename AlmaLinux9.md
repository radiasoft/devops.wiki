This is like the [CentOS7 wiki](https://github.com/radiasoft/devops/wiki/CentOS7) but for AlmaLinux9

## dnf update

Before you run dnf update, you should probably stop  services, e.g.

```sh
systemtl stop jupyterhub
```

Then run and reboot:

```sh
dnf update -y
rsc
reboot
```

You'll need to [reconnect to the idrac_console](DellConsole).

After reboot, remove the old kernel:

```sh
yum remove $(rpm -qa | grep ^kernel-3 | grep -v $(uname -r))
```