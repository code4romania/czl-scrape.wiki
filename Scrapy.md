Majoritatea scraperelor scrise în Python sunt bazate pe [scrapy](https://scrapy.org): `cdep`, `dezvoltare`, `dialog`, `justitie`, `mediu`, `sanatate`, `sgg`, `tineret`. Sunt mici diferențe la versiunea de Python folosită, așezarea fișierelor, convenții de nume, și codul de upload, dar în mare, urmează logica standard scrapy: un spider care downloadează pagini de pe site, face query-uri să extragă informația (fie folosesc selectori xpath/css din API-ul scrapy, fie parsează pagina cu beautifulsoup și folosesc API-ul de acolo), o salvează într-un *item* (echivalent unui model), și folosesc un *pipeline* pentru upload către API-ul repository-ului central.

Singura diferență semnificativă este spider-ul - codul care downloadează și parsează paginile. Restul codului poate fi comun, și ar trebui să fie comun, din moment ce API-ul care primește publicațiile este același. Pentru a refolosi codul, trebuie să reorganizăm structura de fișiere, să fie un singur proiect scrapy, cu un spider pentru fiecare site:

```
scrapy/
├──czl_scrape/
│  ├──spiders/
│  │  ├──cdep.py
│  │  ├──dezvoltare.py
│  │  ├──cdep.py
│  │  └──...
│  ├──items.py
│  ├──pipelines.py
│  └──settings.py
├──Readme.md
└──requirements.txt
```

### Configurare
Scraperele au nevoie de configurare pentru:
* cheia de API, cu care se face upload la rezultate
* cheia de sentry, ca să logheze erori

Aceste chei ar trebui să fie introduse prin `settings.py`, sau un fișier `localsettings.py` care să nu fie comis în repository.

### Recomandări pentru scris spiders
* Aruncat excepții cu încredere. Vor fi prinse și logate în sentry.
* Folosit parsing-ul nativ scrapy, cu xpath/css, în loc de beautifulsoup.

### Rulat scrapere
Fiecare scraper are un README cu instrucțiuni despre cum se instalează dependențele și cum se rulează. Scraperul pornește ca un proces care preia informația de pe site, o trimite la API, și se oprește. Erorile sunt trimise la sentry; stream-urile stdout și stderr pot conține informații de debugging. Pentru început, scraperele pot fi pornite zilnic, secvențial (pentru a evita încărcarea API-ului sau a serverului pe care rulează), dintr-un script cron.
