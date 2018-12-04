# DNF/YUM/RPM

## debugging

To get `rpm -vv` out of yum/dnf:

```sh
yum -v --rpmverbosity=debug install -y rscode-elegant
```
