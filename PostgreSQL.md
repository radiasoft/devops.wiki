# Stuff about Postgres

We configure postgres in
[an include file in rsconf/postgresql](https://github.com/radiasoft/rsconf/blob/master/rsconf/package_data/postgresql/rsconf.conf.jinja).

# pg_restore --jobs=N

We have found pg_restore --jobs=N works reasonably well for a production database (bivio.com).
