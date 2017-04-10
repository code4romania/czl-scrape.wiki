Majoritatea scraperelor scrise în Python la hackaton sunt bazate pe [Scrapy](https://scrapy.org):
* `cdep`
* `dezvoltare`
* `dialog`
* `justitie`
* `mediu`
* `sanatate`
* `sgg`
* `tineret`.

Există mici diferențe între scrapere:
* versiunea de Python folosită
* așezarea fișierelor
* convenții de nume
* codul de upload

În mare, însă, scraperele urmează toate logica standard Scrapy - un spider care:
* downloadează pagini de pe site
* face query-uri să extragă informația
    * fie folosesc selectori XPath/CSS din API-ul Scrapy
    * fie parsează pagina cu BeautifulSoup și folosesc API-ul de acolo
* o salvează într-un *item*, echivalentul unui model
* folosește un *pipeline* pentru upload către API-ul repository-ului central

Singura diferență semnificativă este spider-ul - codul care downloadează și parsează paginile. Restul codului poate fi comun, și ar trebui să fie comun, din moment ce API-ul care primește publicațiile este același.


### Structură
Pentru a refolosi codul, structura de fișiere este reorganizată astfel incât să fie un singur proiect Scrapy, cu un spider pentru fiecare site:

```
scrapy/
├──czl_scrape/
│  ├──spiders/
│  │  ├──cdep.py
│  │  ├──dezvoltare.py
│  │  ├──dialog.py
│  │  └──...
│  ├──items.py
│  ├──pipelines.py
│  └──settings.py
├──Readme.md
└──requirements.txt
```


### Configurare
Scraperele au nevoie de configurare pentru:
* cheia de API cu care se face upload la rezultate
* cheia de Sentry ca să logheze erori

Aceste chei ar trebui să fie introduse printr-un fișier `localsettings.py` care să nu fie comis în repository.


### Recomandări pentru scris spiders
* Codul trebuie scris peste Python 3.6
* Aruncat excepții cu încredere. Vor fi prinse și logate în Sentry
* Folosit parsing-ul nativ Scrapy cu XPath/CSS în loc de Beautiful Soup
* Erorile sau avertizările sunt trimise la Sentry; stream-ul `stderr` poate conține informații de debugging
    * Mai multe detalii vizavi de logare sunt in [Ghidul pentru Logging](https://github.com/code4romania/czl-scrape/wiki/Ghid-Pentru-Logging)


### Rulat scrapere
Fiecare scraper are un README cu instrucțiuni despre cum se instalează dependențele și cum se rulează. Scraperul pornește ca un proces care preia informația de pe site, o trimite la API și se oprește.

Pentru început, scraperele pot fi pornite zilnic, secvențial (pentru a evita încărcarea API-ului sau a serverului pe care rulează), dintr-un script cron.