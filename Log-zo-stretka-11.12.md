tl;dr: riesilo sa co dalej s domenou trojsten.sk, riesilo sa ako sa bude deployovat na viacero domen, vytvorili sa task-y, na ktorych visi nasadenie FKS, KMS a PraSK-u, atd.. task-y boli pridane do github-u, snazil som sa assignut ludi ktori sa k tym taskom uz hlasili na stretku, ak som niekoho assignol zle tak sa odassignite, ak som niekoho zabudol assignite sa, zvysne task-y asi bude treba rozdelit pre kodicov, treba este (staci rychle) stretko kde sa rozdelia dolezite task-y koderom.. 

Long version:
Trojsten.sk web:
 - bude v djangu (v principe +- iba wiki, ale chceme to mat v python-e kvoli lahkosti manazovania)
 - bude oddeleny od zvysku web-ov
 - dizajn by kamila
 - spravuje by sysel
 - content by andrej ( andrejnacl na githube, pridam ho tam ked vytvorim projekt )
 - deadline na beta verziu: 24.12 (idealne)
 - deadline na dizajn: 1.2 (+-)
 - deadline na spustenie: 14.2.
 - ma vlastny repozitar na github-e, vytvorene deadline-y a issues.. 

KMS:
 - chceme template aby sa v logu kms-ka dalo klikat na pismenka
 - Komunikaciu medzi kodermi a KMS riesi Miro

FKS:
 - mozno chceme elektronicke odovzdavanie po termine [#404](../../issues/404)
 - Chceme rozlisovat papierovych riesitelov v databaze (napr. tak ze nebude mat submit s file-om) [#405](../../issues/405)
 - Komunikaciu medzi kodermi a FKS riesi napr. Sysel, Nesquik, Samko Cibulka?
 - Kodit za FKS bude Nesquik?

PRAKS:
 - Ma na starosti sysel, bude kodit viac ludi
 - Spravia sa permission-y
 - Asi sa bude volat prask
 - Webstranka praksu bude mat 2 deadline-y:
  - 1. Do konca vikendu chceme mat spustenu stranku prask.ksp.sk, kde bude wiki s potrebnymi informaciami a idealne este nic ine (teda nechcu tam zavadzat zadania KSP apod.)
  - 2. Do 12.1. chceme mat funkcny web
 - ASAP treba spravit templateovanie na zaklade stranky [#406](../../issues/406)
   - spravi sysel
 - ASAP treba spravit prihlasovanie [#407](../../issues/407)
   - spravi Roman
 - HiPri treba spravit filtrovanie zadani, vysledkov atak dalej [#99](../../issues/99)
 - MedPri treba spravit menu konfigurovatelne (zatial sa bude robit na urovni template) [#100](../issues/100)
 - LoPri treba spravit prihlasovanie cez github z lubovolneho host-u [#264](../../issues/264)

Spolocne pre vsetky seminare (site-specific, viem ze na nieco uz existuju issues ale nechce sa mi teraz zistovat k comu ano a k comu nie)
 - SITE_ID sa bude nastavovat kamilinym middleware-om (ktory bude prislusne upraveny) [#408](../../issues/408)
 - Chceme to bezat pod jednym procesom aby fungovalo taka vec ze prihlasis sa na kms.sk a si prihlaseny aj na ksp.sk [#410](../../issues/410)
 - A teda chceme mat jednu instanciu, jeden proces, jeden konfigurak v apache-ovi apod...
 - Chceme tabulku na upravovanie / pridavanie bodov pre riesitelov, ktori maju aj NEMAJU submit (hlavne kvoli papierovym / jednoduche opravenie zle zadaneho poctu)
 - (Optionally) nechceme pri KMS a FKS zobrazovat "Popis" pri odovzdavani
   - Ked bude moze sa spravit cez upravenie daneho template-u pre prislusne seminare
 - Web (ak bude mat autokompilaciu zadani) chce pri autokompilacii zadani vediet kompilovat aj KMS a FKS zadania, KMS-aci a FKS-aci budu potrebovat pripravit template (idealne budu mat rovnaky)
 - Mozno chceme vybavit viac repozitarov na github-e nech sa zmestia vsetky zadania do git-ovych repozitarov, skusi kamila [#411](../../issues/411)
 - Chceme k ulohe vec, ktora jej body prezenie nejakym validatorom (ak nemoze dany clovek riesit tu ulohu), chceme to aj pre bonus (UFO podla rocnika).... Chceme neplatne submity zobrazovat nejako preskrtnute alebo zasednuto (napr. kludne moze byt vo vysledkovke ze nejaky baklazan zriesil jednotku, ale nech sa mu to nerata do poctu bodov by default) [#413](../../issues/413)
 - bonusy pre riesitelov [#412](../../issues/412)
  - automaticke (UFO podla rocnika)
  - manualne (ked niekto poslal postou oneskorene)
 - Chceme funkciu, ktora rata sucet bodov (napr. sucet su 4 najlepsie z 5 prikladov) [#414](../../issues/414)
 - Chceme mat k cloveku @property pocet ucasti na sustredku daneho seminara [#415](../../issues/415)
 - Chceme mat generator adries na obalky (vsetkym riesitelom, iba papierovym, atd..) [#416](../../issues/416)
 - Chceme mat funkciu, ktorej das zoznam ludi a ku kazdemu cloveku vycheckboxujes prikladiky a ono im to prida do databazy prazdne submity s ?? bodmi (robi sa po odobalkovani prijatych papierovych rieseni KMS/FKS) [#417](../../issues/417)
 - Chceme mat moznost mergovat user-ov, takym tym stylom ze pri registracii bude ze vyber sa v zozname a veduci to vie potvrdit.. [#211](../../issues/211)
 - Chceme mat k ulohe nielen opravovatela ale aj vzorakovacam [#418](../../issues/418)
 - Chceme mat viacero opravovatelov k ulohe [#419](../../issues/419)
 - Chceme mat moznost posielat hromadnu spravu riesitelom danej serie apod... [#420](../../issues/420)

Z aktualnych issues:
 - kamila spravi autodeploy skript, bude pouzity aj na trojsten.sk [#421](../../issues/421)
 - viac sa nestihlo prebrat

Questions:
 - Preco este nie je django 1.7 ked wiki uz mame z mastra?
 - Sysel ma navrh k implementaciu overridovania template-ov, mal by to napisat k tasku ked mu ho vytvorim a assignem, treba to asi schvalit
