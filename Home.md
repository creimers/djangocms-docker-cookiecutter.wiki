# restore dumpdb with filer

* dump data

`manage.py dumpdata --natural-foreign > db_dump.json`

* load data

`manage.py loaddata "db_dump.json"`