# How To Release
n
We deploy all applications in containers.

## Procedure

Until we get a better process, app releases should always involve a
GitHub Issue. For Sirepo, we are using
[sirepo/issues](https://github.com/radiasoft/sirepo/issues), because
we are working in a larger team. For JupyterHub, just use
[devops/issues](https://github.com/radiasoft/devops/issues).

The only complicated procedure is Sirepo:

1. Create Issue
2. Run one of the following:
  - bash update.sh alpha sirepo
  - bash update.sh beta sirepo
  - bash update.sh prod sirepo
3. Test services are functioning properly
4. Run one of the following on cori:
  - radia_run nersc-sirepo-update alpha
  - radia_run nersc-sirepo-update beta
  - radia_run nersc-sirepo-update prod
5. Close Issue

For Jupyter:

1. Run one of the following, depending on what you changed:
   - bash update.sh alpha jupyter
   - bash update.sh alpha jupyterhub
1. Test services are functioning properly

For Bivio apps:

Provide the list of apps and/or `Bivio` and/or `bivio-perl` to `update.sh`,
e.g. to update `Bivio` and `Societas` simultaneously:

```sh
bash update.sh alpha Societas Bivio
```

Works the same for alpha, beta, and prod.

## Build Codes & Images

Build codes:

```sh
bash build-code.sh srw
```

Images are built on fnl1 (except owncloud, see above):

```sh
bash build-docker.sh beamsim
```

This will tag the image with a version and also alpha, dev, and
latest. You build other images similarly.

### Sirepo

Alpha runs fully on fnl6. Restart the Sirepo services:

```sh
bash rsc.sh alpha sirepo
```

Beta runs on fnl5 and a couple of backends:

```sh
bash rsc.sh beta sirepo
```

You probably don't have to update rabbitmq, the update-alpha.sh or
update-beta.sh will restart on all servers.

### Debugging Startup Failure

If there are no celery workers running after restart check the logs:

```sh
journalctl -u sirepo -S -2m
journalctl -t sirepo -S -2m
```

You need to look at both `-u` (`--unit=UNIT`) and `-t`
(`--identifier=SYSLOG_IDENTIFIER`), because the SyslogIdentifier is
`systemd` for standard output and error.
