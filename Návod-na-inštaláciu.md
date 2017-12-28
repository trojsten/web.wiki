## Prerekvizity
- na instalaciu niektorych balickov treba python-dev `sudo aptitude install python-dev`
- na macu treba nainstalovat *gettext* (aj nalinkovat)
- na FreeBSD treba nainstalovat (zavislosti pillow-u a psycopg2):
  - `databases/postgresql95-client`
  - `graphics/jpeg`
  - `graphics/tiff`
  - `graphics/webp`
  - `graphics/lcms2`
  - `print/freetype2`


## Inštalácia (Python 2.7)
1.  Nainštalovať CPython 2.7, virtualenv, postgres  
    ubuntu: `sudo apt-get install postgresql postgresql-server-dev-9.4` pripadne ine verzie. 
    Konfiguracia:
    - nastavime heslo: `sudo -u postgres psql postgres`, `\password postgres`    
2.  vytvorit postgres user-a a databazu pre trojsten
  - odporucany sposob autentifikacie na linuxe je peer, s tym ze username je rovnaky ako login
  - vyrobime usera `CREATE USER username;` pridame mu pravo vyrabat db `ALTER USER username CREATEDB;`
  - prihlasime sa ako `username` a vyrobime db `CREATE DATABASE trojsten;` alebo z command line `createdb trojsten`
  - do .env suboru treba potom nastavit `TROJSTENWEB_DATABASE_USER=username` 
3.  `virtualenv --no-site-packages env-trojsten`
4.  `. env-trojsten/bin/activate`
5.  `git clone git@github.com:trojsten/web.git`
6.  `cd web`
7.  `pip install -r requirements.devel.txt`
8.  (optional): Ak chceme databazu z datami, stiahneme: https://people.ksp.sk/~sysel/web/sanitized-16-06-06.sql a importujeme prikazom `pg_restore -d trojsten < sanitized-16-06-06.sql`
Ak by hento nefungovalo, skuste na elementovy `/home/vlejd/data/trojstenweb.sql`
8.  `./manage.py migrate;`
9.  `./manage.py loaddata trojsten/people/fixtures/schools.json trojsten/fixtures/sites.json trojsten/menu/fixtures/*.json
` 
10. `./manage.py createsuperuser`
13. `cd trojsten; python ../manage.py compilemessages; cd ..`
14. `./run_login.sh` (alternativne si mozte nastavit `TROJSTENWEB_LOGIN_PROVIDER_URL=https://betalogin.trojsten.sk`)
15.  Profit! `./manage.py runserver`

alternativne si mozte namiesto krokov _8-10_ stiahnut dump databazy zo servra a nahrat ho do db pomocou `psql trojstenweb < latest.sql` (za trojstenweb dosaddte meno vasej DB)


## Alternatívna inštalácia (Python 3.5)
Postupujeme rovnakým spôsobom ako pri inštalácii v python 2.7, s niektorými výnimkami:

- V prvom kroku nainštalujeme Python 3.5 namiesto 2.7
- V treťom kroku povieme virtualenv-u nech vytvára 3.5-kový virtualenv `virtualenv -p $(which python3) --no-site-packages env-trojsten`
- Pred 7. krokom nainštalujeme pip-tools pomocou `pip install pip-tools`
- Vždy pred inštalovaním requirementov ich prerobíme na trojkové pomocou `bash build_requirements.sh` (vrátane prvého inštalovania requirementov v 7. kroku)

## Docker Kontajner (este sa na tom pracuje)

```
docker build . -t trojsten-web
docker run -i -e PYTHONUNBUFFERED=0 -v /cesta/trojsten/media:/var/media -p 127.0.0.1:8000:8000 trojsten-web
```
Nahradiť `cesta` vašou cestou k `media` adresáru repozitára.

## Troubleshooting

- pokial upgradujete z django 1.6 na django 1.8 prečítajte si https://github.com/trojsten/web/wiki/Upgrade-na-django-1.8
- pokial mate problem s instalaciou psycopg cez pip, mozte predtym skusit nainstalovat psycopg ako balicek, co nainstaluje vsetky zavislosti. Na debian systemoch je to spravite prikazom `sudo aptitude install python-psycopg2
`. Alternativne zistite co vsetko vam k tomu treba.
- pokial mate problem s instalaciou pillow, tu su zavislosti: https://pillow.readthedocs.org/en/latest/installation.html