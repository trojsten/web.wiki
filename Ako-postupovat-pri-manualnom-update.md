1. `git pull # update source code`
1. `source ~/env-trojstenweb-2.7/bin/activate # load virtualenv`
1. `pip install -r requirements.txt # update packages`
1. <strike>`pip install -r requirements.devel.txt # update additional packages`<strike>
1. `python manage.py syncdb # create new tables`
1. `python manage.py migrate # update existing tables`
1. `python manage.py collectstatic # update static files`
1. `touch trojsten/trojstenweb.wsgi # reload all files`

Toto bude soon spracovane ako skript a ked bude spraveny maintenance ( #223 ), tak sa bude zapinat pred pull-om a vypinat po touch trojsten/trojstenweb.wsgi

