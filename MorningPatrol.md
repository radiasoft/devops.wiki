# Spot check nightly activities

# fnl2

```sh
# journalctl -u github_bkp -S -1d|grep -v begin$
-- Logs begin at Tue 2018-04-03 19:25:28 UTC, end at Sun 2018-04-29 13:12:15 UTC. --
Apr 29 03:00:11 fnl2b.bivio.biz systemd[1]: Starting github_bkp...
Apr 29 05:07:45 fnl2b.bivio.biz github_bkp[9109]: /home/vagrant/.pyenv/versions/2.7.12/envs/py2/lib/python2.7/site-packages/pykern/pkcli/github.py:57:backup DONE
Apr 29 05:07:51 fnl2b.bivio.biz systemd[1]: Started github_bkp.
# journalctl -u btest -S -1d|grep -i fail
Apr 29 12:33:55 fnl2b.bivio.biz btest[18042]: login-failed.btest: PASSED
```

# fnl226

```sh
# find /bkp/m*/c*/fnl5b.*/srv/sirepo/db/user -mtime -1|wc
     29      29    2574
# ls -al /bkp/m*/c*/fnl2b.bivio.biz/srv/rs_mariadb/db_bkp/$(date +%Y%m%d)*/*.gz|wc
      3      27     420
# gunzip -c /bkp/m*/c*/fnl2b.bivio.biz/srv/rs_mariadb/db_bkp/$(date +%Y%m%d)*/own*.gz|head -1
-- MySQL dump 10.16  Distrib 10.2.14-MariaDB, for debian-linux-gnu (x86_64)
```
