# restore dumpdb with filer

* dump data

`manage.py dumpdata --natural-foreign > db_dump.json`

or 

`venv/bin/python manage.py dumpdata --exclude auth.permission --exclude contenttypes --natural-foreign > db.json`

* load data

`manage.py loaddata "db_dump.json"`

# errors

* `Models aren't loaded yet.`
    - most likely a dependency problem regarding ploymorphic
    - most likely the problem is that djangocms < 3.1 does not support django 1.8.
    - however, it can also be a filer resp. [mptt problem](https://github.com/divio/django-filer/issues/513)
    - in general, take good care of looking into dependencies and `MIGRATION_MODULES` if updating from `1.6`

* `django.db.migrations.state.InvalidBasesError: Cannot resolve bases for ...`

try to comment out all filer related apps. Migrate. Comment them in again...

* `Problem installing fixture '/project/db_dump.json': Could not load contenttypes.ContentType(pk=1):`

clear database first: `docker-compose run django python ./src/manage.py sqlflush`

enter psql: `docker-compose run postgres bash`, `psql -h postgres -U postgres`

* `module 'html.parser' has no attribute 'HTMLParseError'`

Most likely an incompatibility between django<1.8 and python>=3.5

* `django.db.migrations.state.InvalidBasesError: Cannot resolve bases for [...]`

Check this out: https://stackoverflow.com/questions/30267237/invalidbaseserror-cannot-resolve-bases-for-modelstate-users-groupproxy#31733326


# update django from 1.6 (and south) to >=1.7
1. remove cascade once and for all
2. migrations löschen
3. django 1.7.11 und cms 3.0.18 installieren
4. mit makemigrations neue migrations machen
5. migrate cms —fake
6. migrate easy_thumbnails —fake
7. migrate