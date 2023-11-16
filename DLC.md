## Analyseren

Samen met ons team hebben we grondig gekeken naar onze website om te bepalen welke onderdelen als afzonderlijke componenten kunnen worden gebouwd. Deze componenten worden op meerdere plekken gebruikt en zijn daarom geschikt als herbruikbare bouwstenen. Hieronder vind je een overzicht van de geïdentificeerde componenten:

1. **Navigatiebalk**
2. **Zoekfunctie**
3. **Team-items**
4. **Speler-items**
5. **Visuele statistieken** (blokjes met nummers en kleurtjes)
6. **"Scorekeeper" lijsten** (de lijst met spelersnamen of rugnummers)

Elk teamlid heeft een specifiek onderdeel op zich genomen, en ik ben verantwoordelijk voor de navigatiebalk.

## Ontwerpen

Voor het ontwerp van de navigatiebalk heb ik een grondige verkenning uitgevoerd, gebruikmakend van een morphological chart. Hieronder vind je de resultaten van de chart, opgedeeld in Stijl, Indeling, Positionering, Animaties en Inclusiviteit, met elk drie bedachte opties.

**Morphological Chart**

<img width="800" alt="Schermafbeelding 2023-11-16 om 15 32 10" src="https://github.com/rosahoffer/dont-repeat-yourself-component-building-block/assets/112861375/e3239143-10c9-4ab9-80e1-9576142814c6">

Na het opstellen van de chart ben ik aan de slag gegaan met het ontwerpen van 8 verschillende variaties voor de navigatiebalk, vormgegeven met behulp van Figma.

**8 Variaties Navigatiebalk**

<img width="1000" alt="Schermafbeelding 2023-11-16 om 12 54 50" src="https://github.com/rosahoffer/dont-repeat-yourself-component-building-block/assets/112861375/b540e976-f4f2-41dc-8bb3-568660e44424">

Na het verkrijgen van een positieve beoordeling, ben ik overgegaan tot het maken van een breakdownschets voor het navigatiebalkcomponent. Hierbij lag de focus op:

- **Responsiveness:** Zorgen dat de navigatiebalk effectief werkt op diverse schermgroottes en apparaten.
  
- **Progressive Enhancement:** Geleidelijk functionaliteiten toevoegen, beginnend met basisfunctionaliteit en vervolgens uitbreiden voor geavanceerdere gebruikers.

- **Performance:** Optimaliseren van de prestaties om een snelle laadtijd van de navigatiebalk te waarborgen.

- **Toegankelijkheid:** Implementeren van toegankelijkheidsnormen, zoals ARIA-labels, om ervoor te zorgen dat de navigatiebalk bruikbaar is voor alle gebruikers, inclusief die met beperkingen.

Deze aspecten zijn geïntegreerd in mijn ontwerpproces. Hieronder zie je de breakdownschets die ik heb ontworpen voor de navigatiebalk.

**Breakdownschets Navigatiebalk**

<img width="400" alt="Schermafbeelding 2023-11-16 om 15 34 05" src="https://github.com/rosahoffer/dont-repeat-yourself-component-building-block/assets/112861375/a119da85-da11-4302-94df-9f858f34e280">

## Bouwen

Voor de opzet van de navigatiebalk heb ik Svelte geïnstalleerd in mijn projectdirectory. Alvorens daadwerkelijk met de bouw te beginnen, heb ik de globale CSS toegevoegd die afkomstig was uit het vorige Ulti.TV-project. Hierdoor kan ik het component opbouwen met behulp van eerder gedefinieerde variabelen.

Om de toegankelijkheid te verbeteren, heb ik alt-attributen en ARIA-labels toegevoegd. Daarnaast heb ik een focus state toegevoegd aan de navigatieknoppen, waardoor duidelijk is welke link op dat moment de focus heeft.

Voor de prestaties van dit component heb ik lazy loading geïmplementeerd voor afbeeldingen, zodat deze pas worden geladen wanneer ze binnen het zicht van de gebruiker komen.

Wat betreft progressive enhancement heb ik een semantische HTML-structuur opgezet, wat niet alleen de leesbaarheid van mijn code verbetert, maar ook bijdraagt aan de toegankelijkheid.

_Hier is een voorbeeld van hoe ik navigatieknoppen heb toegevoegd:_

```html
<nav aria-label="Main Navigation">
  <a href="/" class="nav-button" aria-label="Home">
    <img src="/images/home-icon.svg" alt="Home Button Icon" loading="lazy">
    <span>Home</span>
  </a>
```

## Testen

**Lighthouse-test:**

Ik heb het component grondig getest op toegankelijkheid en prestaties door middel van een Lighthouse-test. De resultaten van de prestatietest toonden een score van 100, terwijl de toegankelijkheidstest een score van 93 opleverde. Hieronder zie je de screenshot van de testresultaten:

***

_Performance-test:_

<img width="600" alt="Schermafbeelding 2023-11-16 om 14 50 16" src="https://github.com/rosahoffer/dont-repeat-yourself-component-building-block/assets/112861375/2947a42f-0f5b-4d0a-9e6a-ae13c3d3ffdd">

***

_Toegankelijkheidstest:_

<img width="600" alt="Schermafbeelding 2023-11-16 om 15 00 26" src="https://github.com/rosahoffer/dont-repeat-yourself-component-building-block/assets/112861375/e7f59eaa-3dbc-45f9-84f9-eca43c7f1a1e">


***

**Screenreadertest:**

Ook heb ik een screenreadertest uitgevoerd, waarbij de voice-over alle navigatieknoppen keurig benoemde. Hieronder vind je een screenshot van deze voice-over test:

<img width="500" alt="Schermafbeelding 2023-11-16 om 14 40 12" src="https://github.com/rosahoffer/dont-repeat-yourself-component-building-block/assets/112861375/a5f45c43-745c-4219-b662-2f11ade24816">