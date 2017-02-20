# Travis-CI Configuration

`DOCKER_RADIASOFT_LOGIN` is the value of `~/.docker/config.json` in a container build. You will need to login once with

```
docker login
```

Then serialize (remove space) the string, making sure to surround with single quotes.

`RADIASOFT_TRAVIS_TOKEN` needs to be configured by first on a dev machine:

```sh
gem install travis -v 1.8.6 --no-rdoc --no-ri
travis login --org
travis token --org | cat
```

The token will then need to be set for all repos that want to trigger next builds (currently only containers support this with build_trigger_travis_next).

The user has to be someone with admin privs on repos.
