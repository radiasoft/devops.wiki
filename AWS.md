# Amazon Web Services (AWS)

## Setup Instance

From console:
* CentOS 7 Official AMI with HVM
* Use public-ssh security group
* Use existing key
* Encrypt all disks
* 10g root partion

Once booted, get public and private IPs:

* Add IPs to named
* `ssh centos@<public-ip>`
* `sudo su -`
* `cat > /root/.ssh/authorized_keys` -- add key
* Do not logout yet, verify first
* `ssh root@<public-ip>`
* `userdel -r centos`
* `hostname <name>.bivio.biz`
* Logout of original session
* `yum install -y lvm2`
* `fdisk -l` -- determine local volume
* `pvcreate <disk>`
* `vgcreate centos <disk>`

Proceed with [post installation](https://github.com/radiasoft/devops/wiki/CentOS7#post-installation) instructions.

## Verify ssh key fingerprint

You have to convert the ssh private key to [PEM format](https://knowledge.digicert.com/solution/SO26449.html) then [DER format](https://knowledge.digicert.com/solution/SO26449.html), and finally compute md5:

```sh
ssh-keygen -e -m PEM -f ~/.ssh/id_rsa | openssl rsa -RSAPublicKey_in -outform DER | openssl md5 -c
```
