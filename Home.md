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