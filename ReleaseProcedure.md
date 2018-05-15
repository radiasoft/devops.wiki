# How To Release

We deploy all applications in containers.

## Procedure

Until we get a better process, app releases should always involve a GitHub Issue. For Sirepo, we are using
[sirepo/issues](https://github.com/radiasoft/sirepo/issues), because we are working in a larger team. For
JupyterHub, just use [devops/issues](https://github.com/radiasoft/devops/issues).

The only complicated procedure is Sirepo:

1. Create Issue
1. Run one of the following:
  - bash /srv/rsconf/update-alpha.sh sirepo
  - bash /srv/rsconf/update-beta.sh sirepo
1. Test services are functioning properly
1. Close Issue

For Jupyter:

1. Run one of the following, depending on what you changed:
   - bash /srv/rsconf/update-beta.sh jupyter
  - bash /srv/rsconf/update-beta.sh jupyterhub
1. Test services are functioning properly

For Bivio apps:

Provide the list of apps and/or `Bivio` and/or `bivio-perl` to `update-beta.sh`,
e.g. to update `Bivio` and `BivioOrg` simultaneously:

```sh
bash /srv/rsconf/update-beta.sh BivioOrg Bivio
```

Works the same for alpha and prod.

## Updating radiasoft/beamsim

Base image is radiasoft/python2. Make sure to update the simulation code versions
in
[download/installers/code/codes](https://github.com/radiasoft/download/tree/master/installers/code/codes).
Sometimes there's a commit SHA and other times a release. Some codes are a locally
copied binary. You need to know why you are updating `beamsim` in order to know which file to update.

## Build Images

Images are built on apa1 (except owncloud, see above):

```sh
bash /srv/rsconf/build-docker.sh beamsim-part1
bash /srv/rsconf/build-docker.sh beamsim-part2
bash /srv/rsconf/build-docker.sh beamsim
```

This will tag the image with a version and also alpha, dev, and
latest. You build other images similarly.

### Sirepo

Alpha runs fully on fnl6. Restart the Sirepo services:

You probably don't have to update rabbitmq, the update-alpha.sh or update-beta.sh will restart on all servers.
Make sure you promote-docker.sh if you are updating beta.

### Debugging Startup Failure

If there are no celery workers running after restart check the logs:

```sh
journalctl -u sirepo -S -120s
journalctl -t sirepo -S -120s
```

You need to look at both `-u` (`--unit=UNIT`) and `-t` (`--identifier=SYSLOG_IDENTIFIER`), because the
SyslogIdentifier is `systemd` for standard output and error.
