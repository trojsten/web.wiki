1.  Nainštalovať CPython 2.7 (3.2 nepodporujeme kvôli django-wiki, akonáhle
    bude ten podporovať, prejdeme aj my), virtualenv, postgres
2.  vytvorit postgres user-a a databazu pre trojsten
  - odporucany sposob autentifikacie na linuxe je peer, s tym ze username je rovnaky ako login
  - do .env suboru treba potom nastavit `TROJSTENWEB_DATABASE_USER=username` 
3.  `virtualenv --no-site-packages env-trojsten`
4.  `. env-trojsten/bin/activate`
5.  `git clone git@github.com:trojsten/web.git`
6.  `cd web`
7.  `pip install -r requirements.txt; pip install -r requirements.devel.txt`
8.  zakomentovat django debug toolbar v settings/development.py
9.  `./manage.py migrate;`
10. odkomentovat django debug toolbar v settings/development.py
11.  `./manage.py loaddata trojsten/regal/people/fixtures/schools.json fixtures/sites.json ./trojsten/menu/fixtures/*.json
` 
12. `./manage.py createsuperuser`
13.  ???
14.  Profit! `./manage.py runserver`

pokial upgradujete z django 1.6 na django 1.8 prečítajte si https://github.com/trojsten/web/wiki/Upgrade-na-django-1.8