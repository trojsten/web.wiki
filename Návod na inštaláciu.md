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
