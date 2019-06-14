# Db upgrade release

```sh
systemctl stop jupyterhub
/srv/jupyterhub/start jupyterhub upgrade-db
systemctl start jupyterhub
```

