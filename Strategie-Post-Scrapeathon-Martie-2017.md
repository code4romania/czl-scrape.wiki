Acest document e scris dupa scrapeathonul din martie 2017.

### Context
După un eveniment de succes, monitorizam proiecte din 24 de surse distincte de date. Documentul asta explorează dintr-o perspectiva tehnica, pe scurt, ce opțiuni avem ca sa continuam sa transformam conceptul CZL in realitate.

Conform planului stabilit in cadrul echipei, proiectul intra in etapa de UX si asta in trei faze: research, design si validare. In mod normal, echipa de dev joaca un rol mai puțin prolific in aceasta etapa fiind mai degrabă un element de sprijin decât un jucător principal.

Experiența ne spune însă ca exista lucruri pe care echipa de dev le poate contribui in proiect pana când proiectul de UX e complet. Ne rămâne atunci sa găsim un echilibru de bun-simt intre a aștepta ca partea de UX sa fie 100% gata si a implementa proiectul după instinctul de inginer. Partea dificila consta in a identifica lucrurile cele mai util de implementat in timpul pe care îl avem la dispoziție.


### Unde suntem cu sursele de date?
Ar fi util sa descriem cum stăm pe partea de surse de date. Datele din tabelele de mai jos sunt adaptate din pagina de rezultate a scrapeathon-ului din martie – pagina originala este [Rezultate Scrapeathon Martie 2017](https://github.com/code4romania/czl-scrape/wiki/Rezultate-Scrapeathon-Martie-2017).

Tabelul de mai jos grupează sursele de date după stare. 

|Stare|Număr
|-----|-----
|Complet|22
|In lucru|1
|Neverificat|1
|Dificil de parsat|3
|Date vechi|1

Sunt 24 de scrapere scrise, 23 complete si unul in lucru. Trei dintre sursele de date sunt dificil - daca nu imposibil - de parsat, iar o sursa de date conține date vechi.

![Rezultatele dupa stare](czl-scrape-results-by-state.png)

Din cele trei site-uri dificil de parsat, unul este al Președinției. Deși ar reprezenta un set de date interesant, Președinția nu este o sursa de proiecte legislative. Ca urmare, _putem trata site-ul Președinției ca pe o problema secundara_.

Ne rămân așadar doua site-uri de ministere care nu sunt acoperite in acest moment de vreun scraper. Fiind surse de proiecte legislative, _cele doua site-uri (Ministerul pentru Românii de Pretutindeni si Ministerul Turismului) reprezintă o problema prioritara_.

Recapituland:
1. Trebuie sa clarificam starea site-ului Ministerului pentru Românii de Pretutindeni
1. Trebuie sa clarificam starea site-ului Ministerului Turismului
1. (Optional, prioritate secundara) Trebuie sa clarificam starea site-ului Presedintiei


### Unde suntem cu scraperele?
Tabelul de mai jos grupează scraperele după platforma pe care sunt construite.

Am ales in mod intenționat sa omit versiunile platformelor respective. Versiunile sunt consecvente mai puțin in cazul Python – unde avem Python 2.7 si Python 3.6. _O potențiala migrare a scraperelor scrise peste Python 2.7 spre Python 3.6 reprezintă un efort relativ nesemnificativ așa ca pentru simplitate am omis asta din date_.

|Platformă|Număr
|---------|-----
|NodeJS|8
|Python|8
|Java|5
|PHP|2
|C#|1

Numărul relativ mare de platforme înseamnă un cost mare de deployment si întreținere:
* Fiecare combinație de platforma si tip al scraperelor necesita un tip diferit de deployment si asta înseamnă un efort ridicat
* Fiecare combinație de platforma si structura a scraperelor necesita expertiza diferita pentru întreținere si asta se traduce cel mai probabil într-un număr mai mare de oameni

![Rezultatele dupa platforma](czl-scrape-results-by-platform.png)

Un obiectiv al nostru este sa ținem costul proiectului la minim. Reducerea diversității de platforme ar ajuta in direcția asta. _O soluție este, deci, sa migram scraperele scrise peste platforme mai putin folosite: C#, PHP si Java_.

Scraperul scris in C# este singurul pe care nu l-am putea deploya pe aceeași infrastructura precum pe celelalte. Asta il face un candidat bun pentru o prima migrare.

Totodata putem adopta o strategie in care portam scraperele in ordinea crescatoare a numarului de scrapere de pe platforma respectiva. Asta ar insemna ca portam scraperul C# intai, apoi scraperele PHP si in cele din urma scraperele Java.

Ca urmare putem spune ca:
* Prioritatea unu pentru migrare este scraperul C#
* Prioritatea doi pentru migrare sunt scraperele PHP
* Prioritatea trei pentru migrare sunt scraperele Java

In mod ideal, execuția celor trei bucăți de lucru se face secvențial si in ordinea de mai sus.

In paralel cu acest efort, trebuie sa concretizam efortul depus in cadrul scrapeathonului si _sa deployem scraperele ca procese long-running sau executate periodic_. Avand in vedere eterogenitatea setului de scrapere, acest efort va fi relativ insemnat. Migrarea scraperelor scrise peste platformele minoritare va ajuta in a micsora acest efort. Ar fi atunci oportun sa incepem cu deploymentul scraperelor scrise peste platformele majoritate - Python si NodeJS.

Recapituland, avem doua directii la care putem lucra in paralel:
1. Migrare
    1. Trebuie sa migram scraperul C#
    1. Trebuie sa migram scraperele PHP
    1. (Optional) Trebuie sa migram scraperele Java
1. Deployment
    1. Trebuie sa deployem scraperele Python
    1. Trebuie sa deployem scraperele NodeJS
    1. (Optional) Trebuie sa deployem scraperele Java


### Unde suntem cu proiectul?
Scraperele reprezinta doar o parte din proiectul CZL. Ele asigura datele pentru trackerul legislativ. Scopul trackerului legislativ este sa faca transparent procesul de elaborare a deciziilor la nivelul administratiei centrale si al Parlamentului. Acest proces relativ complex reprezinta domeniul proiectului.

_Definind regulile care stau la baza procesului de elaborare a deciziilor putem determina un model (simplificat) al acestui proces_. Acest model simplificat va servi la designul tehnic al proiectului.

Recapituland, avem urmatoarele lucruri de facut:
1. descrierea procesului de elaborare a deciziilor si identificarea regulilor care stau la baza lui
1. definirea unui model simplificat care acopera problemele pe care urmarim sa le rezolvam in cadrul proiectului
1. designul aplicatiei

Acesti pasi, in special primii doi, necesita expertiza in domeniu si mai putin efort tehnic. Odata ce ajungem la un model satisfacator al domeniului, putem vorbi despre design si implementare si deci o nevoie mai mare de efort tehnic. Ma astept ca UX-ul sa fie implicat in toate etapele.
