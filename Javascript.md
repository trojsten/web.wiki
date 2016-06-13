## Integracia kompilovaneho JS do Djanga

- nesnazit sa integrovat js do djanga
- mat js_src v kazdej appke, kde budu js zdrojaky, ktore mozu obsahovat cokolvek (ES6, JSX, require...)
- mat v kazdej appke aj nejaky webpack alebo cosi, co veci pokompiluje a umiestni do static
- drzat v repozitari aj skompilovany js
- web bude vidiet len skompilovany js, o povodne zdrojaky sa nebude starat
- velke libky sa budu pouzivat z CDN externe (ak nejaka appka velmi silno potrebuje inu verziu, tak sa to tam moze dokompilovat)
