**Ciel:** Web a vsetky templaty by mali pouzivat ako default jazyk anglictinu. Vsade kde sa da, by mali byt translation tagy a na vsetko by mal byt preklad do slovenciny.

**Aktualny stav:** vacsina nasich templatov je poslovensky, obcas mame aj v kode nejake textove konstanty bez prekladu.

Tento manual by mal pomoct prekopat web z aktualneho stavu do cieloveho stavu.

## Čo nemusíme prekladať (zatiaľ) -- stačí nám poslovensky

- administrátorské rozhranie 
- ostatné veci, ktoré vidia iba vedúci
- url-ky (asi, ak má niekto iný názor, môžme sa pobiť)

## Templaty

Pre zaciatok by som zacal s prekladom templatov, lebo toho je najviac:
Studijny text k tomu je tu: https://docs.djangoproject.com/en/1.8/topics/i18n/translation/#internationalization-in-template-code --- cast o templatoch.

Slovensky text v templatoch treba nahradit anglickym a obalit prislusnymi `{% trans %}` alebo {% blocktrans %} tagmi.
Potom treba vygenerovat novy prekladovy subor a dat tam originalny slovensky text ako preklad k anglickej verzii.

Prekladovy subor sa generuje takto: **ToDo**

Potom treba skompilovat preklady a pozriet ci vsetko vyzera dobre aj po slovensky aj po anglicky.  
Kompiluje sa to [takto](https://github.com/trojsten/web/wiki/Kompilovanie-prekladov): `django-admin.py compilemessages`   
Ak hej, treba vyrobit PR do webu niekto to reviewne a ak to akceptuje, tak sa to moze mergnut. Prekladove PR by mali mat label translation a nemali by obsahovat nic ine okrem prekladania.

## Text v kóde
Nemalo by ho byť veľa, ale občas sa tomu nedalo vyhnúť

## Javascript
Zatiaľ nepodporujeme. Ak bude treba, tak nejak poriešime.

**ToDo:** dopísať túto časť

## Tipy
- Pozor na všelijaké _whitespace_ vrámci tagov, objavia sa v prekladových súboroch. Veci treba písať konzistentne.
- Ak sa niečo dá reusovať, tak je dobré to reusovať.
- Je dobré používať translation comments aj v kóde, aj v templatoch.
Aktuálne to nepoužívame vôbec, ale nové veci by ich mali obsahovať aspoň tam kde je ich aspoň trošku treba.
- Ak si narazil na niečó čo tu nie je, tak to sem dopíš, aby aj ostatní vedeli. Takisto oprav akúkoľvek chybu tu uvidíš.

***

_Tento manual sa bude priebezne doplnat_

