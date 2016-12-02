# restore dumpdb with filer

1. dump data

`manage.py dumpdata --natural-foreign > db_dump.json`

2. load data

`manage.py loaddata "db_dump.json"`