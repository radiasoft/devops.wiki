# How To Release

We deploy all applications in containers.

Configuration for CentOS is maintained in the Bivio repos.

The blades are configured by salt-conf, but we have frozen the config for now so we need to be careful with updates.

## Procedure

Until we get a better process, app releases should always involve a GitHub Issue. For Sirepo, we are using
[sirepo/issues](https://github.com/radiasoft/sirepo/issues), because we are working in a larger team. For
JupyterHub, just use [devops/issues](https://github.com/radiasoft/devops/issues).

The only complicated procedure is Sirepo:

1. Create Issue
1. (optional) Tag alpha as beta and push
1. (optional) Update and restart beta services
1. Update (pull) and restart alpha services
1. Test services are functioning properly
1. Close Issue

For other apps:

1. Create Issue
1. Update (pull) and restart services
1. Test services are functioning properly
1. Close Issue

## Updating Images

You may have to update dependencies such as base images. A build always is based
off an alpha channel except when the base image is explicitly named.

### radiasoft/beamsim

Base image is radiasoft/python2. Make sure to update the simulation code versions
in
[radiasoft/beamsim/codes](https://github.com/radiasoft/containers/tree/master/radiasoft/beamsim/codes).
Sometimes there's a commit SHA and other times a release. Some codes are a locally
copied binary. You need to know why you are updating `beamsim` in order to know which file to update.

### radiasoft/beamsim-jupyter

Base image is radiasoft/beamsim. Other versions are in [radiasoft/beamsim-jupyter/build.sh](https://github.com/radiasoft/containers/tree/master/radiasoft/beamsim-jupyter/build.sh). Some are SHA's and others explicit releases.

### radiasoft/jupyterhub

Update the version in
[radiasoft/jupyterhub/build.sh](https://github.com/radiasoft/containers/tree/master/radiasoft/jupyterhub/build.sh).

### radiasoft/owncloud

Owncloud is very different. Images are built in /etc/sysconfig/owncloud-init
on apa11, not apa1. Look through it before doing anything. Probably should be
changed to use radiasoft/containers.

### radiasoft/postgresql-jupyterhub

Update the version in
[radiasoft/postgresql-jupyterhub/build.sh](https://github.com/radiasoft/containers/tree/master/radiasoft/postgresql-jupyterhub/build.sh).

### radiasoft/rabbitmq

Update the version in
[radiasoft/rabbitmq/build.sh](https://github.com/radiasoft/containers/tree/master/radiasoft/rabbitmq/build.sh).

### radiasoft/sirepo

No versions (master). Note that sirepo needs radiasoft/rabbitmq to be installed

Since SRW is changing frequently, we rebuild SRW along with Sirepo in
this container. Just something to know if you are expecting beamsim
and sirepo to have the same version. That may not be true.

## Build Images

Images are built on apa1 (except owncloud, see above):

```sh
su - bdev
cd ~bdev/src/radiasoft/containers && git pull && build_push=1 bin/build docker radiasoft/beamsim
```

This will tag the image with a version and also alpha, dev, and
latest. You build other images similarly.

You have to pull radiasoft/containers, but the rest of the files are dynamically
pulled.

## Update and Restart Services

IMPORTANT: Make sure the system is quiescent. Sirepo and Jupyter can have long running jobs.

### Jupyter

Jupyter runs on apa20 with a proxy on apa11. apa19 and apa25 are part of the MPI cluster
so you have to release there, too.

Jobs on the cluster can run for days. Make sure the systems are not running a job or ask the job owner(s).

You can restart jupyterhub and beamsim-jupyter containers independently. Usually, you don't have to restart jupyterhub and almost
never postgresql-jupyterhub.

First, pull the beamsim-jupyter container on all machines:

```sh
apa19# docker pull radiasosft/beamsim-jupyter:beta
apa20# docker pull radiasosft/beamsim-jupyter:beta
apa25# docker pull radiasosft/beamsim-jupyter:beta
```

If there are no active processes on apa20, you can stop and
remove all containers:

```sh
docker rm -f $(docker ps -a --format '{{.Names}}'|grep ^jupyter-)
```

With active processes, only remove the stopped containers:

```sh
docker rm $(docker ps -a --format '{{.Names}}'|grep ^jupyter-)
```

Contact the users of the active containers and have them stop their servers. There's no way for them to remove the container from the GUI so you'll have to remove it for them.

### Sirepo

Alpha runs fully on dfw4. Restart the Sirepo services:

```sh
service celery-sirepo update_and_restart && service sirepo restart && service flower-sirepo restart
```

You probably don't have to update rabbitmq, but if you do:

```sh
service rabbitmq update_and_restart && service celery-sirepo update_and_restart && service sirepo restart && service flower-sirepo restart
```

To tag the current alpha release for beta, run the following on dfw4 as root:
```sh
docker tag -f radiasoft/sirepo:alpha radiasoft/sirepo:beta
docker push radiasoft/sirepo:beta
```

Beta runs on apa11 (front-end), apa19 and apa25 (back-ends). Back-ends are manually configured, update them first:

```sh
docker pull radiasoft/sirepo:beta && systemctl restart celery-sirepo
```

Then on apa11:

```sh
service sirepo update_and_restart && service flower-sirepo restart

# also restart rabbitmq
service rabbitmq update_and_restart
```

If you have to update rabbitmq, do this, note the machines:

```sh
apa11# service sirepo stop && service celery-sirepo stop
apa19# systemctl stop celery-sirepo
apa11# service rabbitmq update_and_restart
apa19# systemctl start celery-sirepo
apa11# service celery-sirepo update_and_restart && service sirepo start
```

### DB Upgrade

The current procedure is complicated by the fact that you have to have celery running when the upgrade is running:

```sh
apa11# docker pull radiasoft/sirepo:beta; service sirepo stop; service flower-sirepo stop
apa19# docker pull radiasoft/sirepo:beta; systemctl restart celery-sirepo
apa11# docker run -it --rm -v /var/lib/sirepo:/vagrant -v /var/db/sirepo:/var/db/sirepo radiasoft/sirepo:beta bash
/# su - vagrant
[py2; vagrant]$ eval $(grep ^export bivio-service)
[py2; vagrant]$ sirepo db upgrade
[py2; vagrant]$ exit
/# exit
apa11# service sirepo start; service flower-sirepo start
```

### Debugging Startup Failure

If there are no celery workers running after restart check the logs:

```sh
apa19# journalctl -u celery-sirepo
```

and check the celery status:

```sh
apa19# systemctl status celery-sirepo
```
