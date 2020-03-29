# Návod

## Prerekvizity

- git (duh)
- [Docker](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)
  - Ak nechceme stále sudo-vať, tak po inštalácií pridať svojho usera do
    group-y `docker`
  - Ak vám to systém nespustí automaticky, treba spustiť docker service
  - Ak ste na Windowse, tak si viete stiahnuť [Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows/) (funguje aj pre Home edition).
- [docker-compose](https://docs.docker.com/compose/install/#install-compose)

## Inštalácia

1. `~/ $ git clone git@github.com:trojsten/web.git`
2. `~/ $ cd web`
3. `~/web $ docker-compose up`
4. Otvorime druhu konzolu
5. Zoženieme si dump databázy (spytame sa napr. na slacku, alebo pozri nižšie návod ako postupovať bez dumpu) a restorneme pomocou
   ```bash
   docker-compose up -d db
   # nájdeme id kontajnera cez "docker ps -a", bude mať napravo pri mene "web_db_1", id má tvar "0babdccdd907"
   docker exec -i "ID_KONTAJNERA" pg_restore -h 172.18.0.2 --no-owner --clean -U trojsten -d trojsten < trojstenweb-2018-01-21.sql
   ```
   Dá sa importnúť aj z vonku ak má človek nainštalovaný postgres:
   ```bash
   pg_restore -h 172.18.0.2 --no-owner --clean -U trojsten -d trojsten trojstenweb-2018-01-21.sql
   ```
   `trojstenweb-2018-01-21.sql` prípadne nahradíť názvom zohnatého dumpu. 
6. `zabijeme ten prvý docker-compose`
7. `~/web $ docker-compose run web ./manage.py migrate`
    - Ak nefunguje, alternatíva je: `docker-compose run web python3 manage.py migrate`
8. `~/web $ docker-compose run web ./manage.py createsuperuser`
9. Vypneme (napr. s Ctrl+C) `docker-compose` a opäť ho spustíme -
   `~/web $ docker-compose up`.
10. Profit! Odteraz pokiaľ chceme začať robiť na projekte, stačí spustiť
   `~/web $ docker-compose up`.
11. Web potom nájdeme spustený na adrese `http://localhost:8000/`
    - na Windowse môže byť docker spustený na inej adrese -- zistiť sa to dá pomocou `docker-machine ip default `, napr. `http://192.168.99.100:8000/`

## Rozbehanie bez dumpu:
1. Vykonáme prvé 4 ktoky predošlého návodu.
2. Namiesto piateho kroku vytvoríme databázu pomocou `docker exec -i "ID__WEB_KONTAJNERA" ./manage.py migrate`
3. Inicializujeme databázu pomocou `docker exec -i "ID__WEB_KONTAJNERA" ./manage.py loaddata trojsten/fixtures/*.json`
4. Pokračujeme od kroku 8 v predošlom návode.

## Starý návod

### Prerekvizity

- na inštaláciu niektorých balíčkov treba python-dev
  `sudo aptitude install python-dev`
- na macu treba nainštalovať *gettext* (aj nalinkovať)
- na FreeBSD treba nainštalovať (zavislosti pillow-u a psycopg2):
  - `databases/postgresql95-client`
  - `graphics/jpeg`
  - `graphics/tiff`
  - `graphics/webp`
  - `graphics/lcms2`
  - `print/freetype2`

### Inštalácia (Python 2.7)

1. Nainštalovať CPython 2.7, virtualenv, postgres
    ubuntu: `sudo apt-get install postgresql postgresql-server-dev-9.4`
    prípadne iné verzie.
    Konfigurácia:
    - nastavíme heslo: `sudo -u postgres psql postgres`, `\password postgres`

2. Vytvoriť postgres user-a a databázu pre trojsten
    - odporúčaný spôsob autentifikácie na linuxe je peer, s tým že username je
      rovnaký ako login
    - vyrobíme usera `CREATE USER username;` pridáme mu právo vyrábať db
      `ALTER USER username CREATEDB;`
    - prihlásime sa ako `username` a vyrobíme db `CREATE DATABASE trojsten;`
      alebo z command line `createdb trojsten`
    - do .env suboru treba potom nastaviť `TROJSTENWEB_DATABASE_USER=username`

3. `virtualenv --no-site-packages env-trojsten`
4. `. env-trojsten/bin/activate`
5. `git clone git@github.com:trojsten/web.git`
6. `cd web`
7. `pip install -r requirements.devel.txt`
8. (optional): Ak chceme databázu s dátami, stiahneme:
    `https://people.ksp.sk/~sysel/web/sanitized-16-06-06.sql` a importujeme
    prikazom `pg_restore -d trojsten < sanitized-16-06-06.sql`
    - Ak by hento nefungovalo, skúste na elementovy
      `/home/vlejd/data/trojstenweb.sql`

9. `./manage.py migrate;`
10. `./manage.py loaddata trojsten/people/fixtures/schools.json trojsten/fixtures/sites.json trojsten/menu/fixtures/*.json`
11. `./manage.py createsuperuser`
12. `cd trojsten; python ../manage.py compilemessages; cd ..`
13. `./run_login.sh` (alternatívne si môžete nastaviť
    `TROJSTENWEB_LOGIN_PROVIDER_URL=https://betalogin.trojsten.sk`)
14. Profit! `./manage.py runserver`

Alternatívne si môžete namiesto krokov _8-10_ stiahnuť dump databázy zo servera
a nahrať ho do db pomocou `psql trojstenweb < latest.sql` (za trojstenweb
dosadte meno vašej DB).

### Alternatívna inštalácia (Python 3.5)

Postupujeme rovnakým spôsobom ako pri inštalácii v python 2.7, s niektorými
výnimkami:

- V prvom kroku nainštalujeme Python 3.5 namiesto 2.7
- V treťom kroku povieme virtualenv-u nech vytvára 3.5-kový virtualenv
  `virtualenv -p $(which python3) --no-site-packages env-trojsten`
- Pred 7. krokom nainštalujeme pip-tools pomocou `pip install pip-tools`
- Vždy pred inštalovaním requirementov ich prerobíme na trojkové pomocou
  `bash build_requirements.sh` (vrátane prvého inštalovania requirementov
  v 7. kroku)

### Troubleshooting

- pokiaľ upgradujete z django 1.6 na django 1.8 prečítajte si
  [TOTO](https://github.com/trojsten/web/wiki/Upgrade-na-django-1.8)
- pokiaľ máte problém s inštaláciou psycopg cez pip, môžete predtým skúsiť
  nainštalovať psycopg ako balíček, čo nainštalujete všetky závislosti. Na
  debian systémoch to spravíte príkazom
  `sudo aptitude install python-psycopg2`. Alternatívne zistite,čo všetko vám
  k tomu treba.
- pokiaľ máte problém s inštaláciou pillow,
  [TU](https://pillow.readthedocs.org/en/latest/installation.html) sú
  závislosti
