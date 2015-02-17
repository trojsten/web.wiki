Submitovatko chce byt samostatna appka: roman
 - Model SubmitTask obsahujuci id-cko task-u na testovaci a podporovane typy
 - Submit a Task budu odkazovat na SubmitTask
 - Ak ma uloha len jeden podporovany typ, nebude mat typ-y vypisane
 - high-pri kvoli liahni

Bude TrojstenLogin OAuth provider, cez ktory sa bude prihlasovat: mio
 - Chce byt JS v login-e ktory bude check-ovat ci je clovek prihlaseny na login.trojsten.sk, a ak hej tak automaticky prihlasi
 - high-pri kvoli liahni

External submit API: roman
 - chce byt sucastou submitovatka
 - nechce pouzivat oauth
 - SubmitTask chce mat svoje secret-y
 - med-pri

Permissions: sysel
 - user-ov nebudu vediet upravovat stredoskolaci
 - veci naviazane na sutaz budu vyzadovat prava k tej sutazi (group membership)
 - high-pri kvoli baklazanovi

Menu: sysel
 - casom bude

Nove komenty: nesquik
 - chceme fluent comments soon
 - high pri aby sa dalo prejst na django 1.7
 - chce byt general discussion

Notifikacie: 
 - chceme notifikacie o novom kole, novej serii, finalnych vysledkoch etc
 - chceme maily
 - chceme visible button na rss v novinkach
 - lo-pri

Skoly:
 - Pomigrovat databazu vsetkych skol ( http://www.uips.sk/registre/zoznamy-skol-sz-v-exceli )
 - Lo-pri

Akcie:
 - chceme zoznamy ucastnikov (automaticky generovane) (mozno aj s osobnymi udajmi pre ucastnikov sustredenia pre sustredenia)
 - fotky z akcie link na g+
 - komentare z akcie
 - report z akcie link na wiki
 - link na prihlasku pre buduce akcie
 - deadline na prihlasovanie

Verejne akcie:
 - casom

Facebook bot:
 - chceme post-ovat veci, na ktore su notifikacie na facebook pejdzu

Kalendar:
 - automaticky generovany kalendar akcii a terminov 
 - mozno export do google kalendar-a

Markdown editor na odovzdavanie popisov:
 - Lo-pri
 - vyhoda save-ov
 - inline komenty od veducich

vecer/zajtra updatnem issues, snad som na nic nezabudol, ak som na daco zabudol kludne upravte..., za dvojbodky su napisani ludia, ktori sa na tie veci assignli pocas stretka.., upravte log a assignite sa na danu issue... 