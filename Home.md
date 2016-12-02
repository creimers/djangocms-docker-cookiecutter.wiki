# restore dumpdb with filer

* dump data

`manage.py dumpdata --natural-foreign > db_dump.json`

* load data

`manage.py loaddata "db_dump.json"`

# 'Models aren't loaded yet.' error
most likely the problem is that djangocms < 3.1 does not support django 1.8.