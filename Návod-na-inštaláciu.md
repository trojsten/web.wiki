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
9.  `./manage.py syncdb; ./manage.py migrate;`
10. odkomentovat django debug toolbar v settings/development.py
11.  `./manage.py loaddata trojsten/regal/people/fixtures/schools.json fixtures/schools.json ./trojsten/menu/fixtures/*.json
` 
12. `./manage.py createsuperuser`
13.  ???
14.  Profit!

Pokiaľ ste mali vytvorenú databázu pred tým, ako sme zaviedli South, treba
vykonať nasledovný príkaz hneď ako pullnete commit, v ktorom bol zavedený
South:
```bash
for app in tasks people contests; do ./manage.py migrate trojsten.regal.$app 0001 --fake; done
```

Dôvod je ten, že South si v databáze značí, ktoré migrácie už boli
aplikované a ktoré nie. Ak ste mali už vytvorenú databázu pred Southom,
South nemá poznačené, že prvá verzia modelov z aplikácií tasks, people
a contests je vytvorená, preto by sa ich snažil vytvoriť nanovo, čo sa
nepodarí.

Preto treba Southu povedať, že prvú migráciu má preskočiť a ostatné
aplikovať normálne.
