1.  Nainštalovať CPython 2.7 (3.2 nepodporujeme kvôli django-wiki, akonáhle
    bude ten podporovať, prejdeme aj my), virtualenv
2.  `virtualenv --no-site-packages env-trojsten`
3.  `. env-trojsten/bin/activate`
4.  `git clone git@github.com:trojsten/web.git`
5.  `cd web`
6.  `pip install -r requirements.txt; pip install -r requirements.devel.txt`
7.  `./manage.py syncdb; ./manage.py migrate`
8.  ???
9.  Profit!
