# How To Release

We deploy all applications in containers.

## Sirepo Releases

There is always an outstanding
[Alpha Release [pending]](https://github.com/radiasoft/sirepo/issues?q=is%3Aissue+is%3Aopen+alpha+release+pending)
issue. This issue is updated automatically with new commits to master by
[travis-ci.org](https://www.travis-ci.org/github/radiasoft/sirepo).

When a release is starts (below), the pending moves to a timestamped issue title using
[pykern.pkcli.github](https://github.com/radiasoft/pykern/blob/master/pykern/pkcli/github.py).
Past alpha releases are aggregated into beta release issues, which are further aggregated into production release issues.

Past releases can be found by searching on:

* [alpha release in:title is:closed](https://github.com/radiasoft/sirepo/issues?q=is%3Aissue+is%3Aclosed+"alpha+release"+in%3Atitle)
* [beta release in:title is:closed](https://github.com/radiasoft/sirepo/issues?q=is%3Aissue+is%3Aclosed+"beta+release"+in%3Atitle)
* [prod release in:title is:closed](https://github.com/radiasoft/sirepo/issues?q=is%3Aissue+is%3Aclosed+"prod+release"+in%3Atitle)

## Sirepo Schedule

Sirepo is released regularly as follows:

* On Monday 10:00 MDT beta is promoted and pushed to prod.
* On Monday 16:00 MDT master is built and pushed to alpha.
* On Wednesday 10:00 MDT alpha is promoted and pushed to beta.

When there are bugs, we'll try to fix them within the week. If we
can't get a stable beta release by Friday, we won't push it to
production, and it will have to wait a week.

When there are bugs in production after a Monday push, we'll address
them immediately during the day on Monday when the developers are fresh.

If Monday is a holiday, the schedule shifts by a day, but otherwise
stays the same.

## Sirepo Procedure

The following creates or promotes a release of the radiasoft/sirepo Docker image:

1. Run one of the following:
  - bash update.sh alpha sirepo
  - bash update.sh beta sirepo
  - bash update.sh prod sirepo
1. Test services are functioning properly
1. Run one of the following on cori:
  - radia_run nersc-sirepo-update alpha
  - radia_run nersc-sirepo-update beta
  - radia_run nersc-sirepo-update prod
1. Close Issue

## Jupyter Procedure

Jupyter is similar to Sirepo, but no issues are created
automatically. If you need to get testers, create an issue for beta, but otherwise,
you only need to create prod issues.

The alpha procedure is:

1. Run one of the following, depending on what you changed:
   - bash update.sh alpha jupyter
   - bash update.sh alpha jupyterhub
1. Test services are functioning properly

For beta:

1. bash update.sh alpha jupyter
1. Test services are functioning properly

For prod:

1. [Create a Prod Release issue](https://github.com/radiasoft/jupyter.radiasoft.org/issues/new), which documents the changes.
1. bash update.sh prod jupyter
1. Test services are functioning properly
1. Close the Prod Release issue

Past releases can be found by searching on:

* [prod release in:title is:closed](https://github.com/radiasoft/jupyter.radiasoft.org/issues?q=is%3Aissue+is%3Aclosed+%22prod+release%22+in%3Atitle)

## Bivio apps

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
