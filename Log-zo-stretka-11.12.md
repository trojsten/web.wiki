Trojsten.sk web:
 - bude v djangu (v principe +- iba wiki, ale chceme to mat v python-e kvoli lahkosti manazovania)
 - bude oddeleny od zvysku web-ov
 - dizajn by kamila
 - spravuje by sysel
 - content by andrej ( andrejnacl na githube, pridam ho tam ked vytvorim projekt )
 - deadline na beta verziu: 24.12 (idealne)
 - deadline na dizajn: 1.2 (+-)
 - deadline na spustenie: 14.2.

 - bude mat vlastny git repozitar (spravi Roman)

KMS:
 - chceme template aby sa v logu kms-ka dalo klikat na pismenka
 - Komunikaciu medzi kodermi a seminarmi riesi Miro

FKS:
 - mozno chceme elektronicke odovzdavanie po termine
 - Chceme rozlisovat papierovych riesitelov v databaze (napr. tak ze nebude mat submit s file-om)
 - Komunikaciu medzi kodermi a seminarmi riesi napr. Sysel, Nesquik, Samko Cibulka

PRAKS:
 - Ma na starosti sysel, bude kodit viac ludi
 - Spravia sa permission-y
 - Asi sa bude volat prask
 - Webstranka praksu bude mat 2 deadline-y:
  - 1. Do konca vikendu chceme mat spustenu stranku prask.ksp.sk, kde bude wiki s potrebnymi informaciami a idealne este nic ine (teda nechcu tam zavadzat zadania KSP apod.)
  - 2. Do 12.1. chceme mat funkcny web
 - ASAP treba spravit templateovanie na zaklade stranky
   - spravi sysel
 - ASAP treba spravit prihlasovanie
   - spravi Roman
 - HiPri treba spravit filtrovanie zadani, vysledkov atak dalej
 - MedPri treba spravit menu konfigurovatelne (zatial sa bude robit na urovni template)
 - LoPri treba spravit prihlasovanie cez github z lubovolneho host-u

Spolocne pre vsetky seminare (site-specific, viem ze na nieco uz existuju issues ale nechce sa mi teraz zistovat k comu ano a k comu nie)
 - SITE_ID sa bude nastavovat kamilinym middleware-om (ktory bude prislusne upraveny)
 - Chceme to bezat pod jednym procesom aby fungovalo taka vec ze prihlasis sa na kms.sk a si prihlaseny aj na ksp.sk
 - A teda chceme mat jednu instanciu, jeden proces, jeden konfigurak v apache-ovi apod...
 - Chceme tabulku na upravovanie / pridavanie bodov pre riesitelov, ktori maju aj NEMAJU submit (hlavne kvoli papierovym / jednoduche opravenie zle zadaneho poctu)
 - (Optionally) nechceme pri KMS a FKS zobrazovat "Popis" pri odovzdavani
 - Web (ak bude mat autokompilaciu zadani) chce pri autokompilacii zadani vediet kompilovat aj KMS a FKS zadania, KMS-aci a FKS-aci budu potrebovat pripravit template (idealne budu mat rovnaky)
 - Mozno chceme vybavit viac repozitarov na github-e nech sa zmestia vsetky zadania do git-ovych repozitarov, skusi kamila
 - Chceme k ulohe vec, ktora jej body prezenie nejakym validatorom (ak nemoze dany clovek riesit tu ulohu), chceme to aj pre bonus (UFO podla rocnika).... Chceme neplatne submity zobrazovat nejako preskrtnute alebo zasednuto (napr. kludne moze byt vo vysledkovke ze nejaky baklazan zriesil jednotku, ale nech sa mu to nerata do poctu bodov by default)
 - bonusy pre riesitelov
  - automaticke (UFO podla rocnika)
  - manualne (ked niekto poslal postou oneskorene)
 - Chceme funkciu, ktora rata sucet bodov (napr. sucet su 4 najlepsie z 5 prikladov)
 - Chceme mat k cloveku @property pocet ucasti na sustredku daneho seminara
 - Chceme mat generator adries na obalky (vsetkym riesitelom, iba papierovym, atd..)
 - Chceme mat funkciu, ktorej das zoznam ludi a ku kazdemu cloveku vycheckboxujes prikladiky a ono im to prida do databazy prazdne submity s ?? bodmi (robi sa po odobalkovani prijatych papierovych rieseni KMS/FKS)
 - Chceme mat moznost mergovat user-ov, takym tym stylom ze pri registracii bude ze vyber sa v zozname a veduci to vie potvrdit.. 
 - Chceme mat k ulohe nielen opravovatela ale aj vzorakovacam
 - Chceme mat viacero opravovatelov k ulohe
 - Chceme mat moznost posielat hromadnu spravu riesitelom danej serie apod...

Z aktualnych issues:
 - kamila spravi autodeploy skript, bude pouzity aj na trojsten.sk
 - viac sa nestihlo prebrat

Questions:
 - Preco este nie je django 1.7 ked wiki uz mame z mastra?
 - Sysel ma navrh k implementaciu overridovania template-ov, mal by to napisat k tasku ked mu ho vytvorim a assignem, treba to asi schvalit

Do zajtra budu vytvorene task-y a ludia sa mozu poassignovat, pre koderov na riesenie otvorenych issues asi bude treba este jedno stretko..