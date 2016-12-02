# restore dumpdb with filer

* dump data

`manage.py dumpdata --natural-foreign > db_dump.json`

* load data

`manage.py loaddata "db_dump.json"`

# errors

* `Models aren't loaded yet.`

most likely the problem is that djangocms < 3.1 does not support django 1.8.

* `django.db.migrations.state.InvalidBasesError: Cannot resolve bases for ...`

try to comment out all filer related apps. Migrate. Comment them in again...

* `Problem installing fixture '/project/db_dump.json': Could not load contenttypes.ContentType(pk=1):`

clear database first: `docker-compose run django python ./src/manage.py sqlflush`

enter psql: `docker-compose run postgres bash`, `psql -h postgres -U postgres`