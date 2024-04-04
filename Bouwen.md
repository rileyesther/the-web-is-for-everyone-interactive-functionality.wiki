# Bouwen

**Het opzetten van de server:**

Ik ben begonnen met het opzetten van de server door het importeren van het `express` pakket. Vervolgens heb ik een nieuwe Express-app aangemaakt en de EJS-template engine ingesteld om dynamische HTML-pagina's te renderen. Daarnaast heb ik ervoor gezorgd dat statische bestanden, zoals CSS en JavaScript, worden opgehaald uit de `public` map, wat zorgt voor een betere scheiding van concerns en een efficiëntere server-client interactie.

```javascript
import express from 'express';

const app = express();

app.set('view engine', 'ejs');
app.set('views', './views');
app.use(express.static('public'));
app.use(express.urlencoded({extended: true}));
```

**Het ophalen van data vanuit een externe API:**

Om data op te halen vanuit een externe API, heb ik de functie `fetchJson` geïmporteerd om JSON-gegevens van een URL te kunnen halen. Vervolgens heb ik de URL van de API gedefinieerd, waar mijn webapplicatie de benodigde gegevens kan vinden.

```javascript
import fetchJson from './helpers/fetch-json.js';

const apiUrl = 'https://fdnd-agency.directus.app/items/f_houses';
```

**Renderen van de homepage:**

Ik heb een route gedefinieerd voor de homepagina (`/`), waarbij ik de gegevens van de API ophaal en doorstuur naar de `index.ejs` template. Dit stelt de template in staat om dynamisch huizen te genereren op basis van de ontvangen data.

```javascript
app.get('/', function (req, res) {
    fetchJson(apiUrl).then((apiData)  => {
        res.render('index', {houses: apiData.data})
    })
})
```

**Interactie toevoegen:**

Voor interactie heb ik een zoekfunctionaliteit geïmplementeerd met een eventlistener op een zoekknop. Hierdoor kunnen gebruikers zoeken naar specifieke huizen op basis van criteria zoals stad, prijs, etc.

```javascript
document.addEventListener('DOMContentLoaded', function() {
    const citySearch = document.getElementById('city-search');
    const searchButton = document.querySelector('.search-button');
    const housesContainer = document.getElementById('houses-container');

    searchButton.addEventListener('click', function() {
        searchHouses();
    });

    function searchHouses() {
        const searchTerm = citySearch.value.trim().toLowerCase();

        fetch(`/houses?city=${searchTerm}`)
            .then(response => {
                if (!response.ok) {
                    throw new Error('Failed to fetch houses data');
                }
                return response.json();
            })
            .then(data => {
                housesContainer.innerHTML = '';
                data.forEach(house => {
                    const houseElement = createHouseElement(house);
                    housesContainer.appendChild(houseElement);
                });
            })
            .catch(error => {
                console.error('Error fetching houses data:', error);
            });
    }
});
```

**Styling toevoegen:**

Voor visuele aantrekkelijkheid heb ik CSS-styling toegepast met flexbox en grid lay-outs om elementen op een mooie manier te positioneren. Ook heb ik aangepaste lettertypen toegevoegd voor een unieke uitstraling.

```css
/* CSS-styling voor positionering van elementen */
/* Flexbox en grid layout */
/* Aangepaste lettertypen */
```

**Foutafhandeling:**

Ik heb rekening gehouden met foutafhandeling om de robuustheid van mijn applicatie te waarborgen. Bijvoorbeeld, als het ophalen van gegevens vanuit de API mislukt, wordt er een foutmelding weergegeven in de console.

**Optimalisatie:**

Tot slot heb ik de code geoptimaliseerd door herhaaldelijk te testen en eventuele fouten snel op te lossen. Ik heb ook de code herzien en vereenvoudigd voor een betere leesbaarheid en onderhoud.

**Code Conventies en Principes in de Webapplicatie:**

Bij het ontwikkelen van de webapplicatie heb ik me gehouden aan verschillende code conventies en principes om de leesbaarheid, onderhoudbaarheid en efficiëntie van de code te verbeteren. Hieronder volgen enkele van de belangrijkste conventies en principes die zijn toegepast, met voorbeelden van de code die ik heb geschreven:

1. **Duidelijke Variabele Namen:**
   - Variabelen zijn benoemd met duidelijke en betekenisvolle namen die de functie of inhoud ervan beschrijven. Bijvoorbeeld:

   ```javascript
   const citySearch = document.getElementById('city-search');
   const searchButton = document.querySelector('.search-button');
   ```

2. **Consistente Indentatie en Spatiëring:**
   - De code is geïndenteerd en gespatieerd volgens een consistente conventie, zoals bijvoorbeeld het gebruik van vier spaties voor elke inspringing. Dit helpt bij het visueel structureren van de code en maakt het gemakkelijker om blokken code te onderscheiden. Bijvoorbeeld:

   ```javascript
   app.get('/artikel/:slug', function (request, response) {
       Promise.all([
           fetchJson(apiPosts + '?slug=' + request.params.slug),
           fetchJson(apiShares + "?filter[slug][_eq]=" + request.params.slug)
       ]).then(([apiData, shareData ]) => {
           response.render("article.ejs", {
               article : apiData[0],
               share : shareData.data[0].shares
           });
       })
   })
   ```

3. **Gebruik van Modules en Import/Export:**
   - Om de code modulair en goed georganiseerd te houden, zijn functionaliteiten gegroepeerd in afzonderlijke modules en worden deze geïmporteerd en geëxporteerd waar nodig. Bijvoorbeeld:

   ```javascript
   import express from 'express';
   import fetchJson from './helpers/fetch-json.js';
   ```

4. **DRY (Don't Repeat Yourself) Principes:**
   - Herhaalde code is vermeden door gemeenschappelijke functies te abstraheren en te hergebruiken waar mogelijk. Bijvoorbeeld:

   ```javascript
   function searchHouses() {
       // Zoeken naar huizen op basis van zoekterm
   }
   ```

5. **Error Handling:**
   - De code is voorzien van adequate foutafhandeling om robuustheid te garanderen. Bijvoorbeeld:

   ```javascript
   .catch(error => {
       console.error('Error fetching houses data:', error);
   });
   ```

6. **Gebruik van ES6+ Functies en Syntax:**
   - Waar mogelijk zijn moderne JavaScript functies en syntaxis zoals arrow functions, destructuring, en template literals gebruikt. Bijvoorbeeld:

   ```javascript
   .then(response => response.json())
   .then(data => {
       // Verwerken van ontvangen data
   })
   ```

7. **Commentaar en Documentatie:**
   - Essentiële delen van de code zijn voorzien van commentaar om de functionaliteit en het doel ervan te verduidelijken. Bijvoorbeeld:

   ```javascript
   // Render de gefilterde huizen
   data.forEach(house => {
       const houseElement = createHouseElement(house);
       housesContainer.appendChild(houseElement);
   });
   ```

8. **Schaalbaarheid en Onderhoudbaarheid:**
   - Bij het ontwerpen van de architectuur van de applicatie is rekening gehouden met schaalbaarheid en onderhoudbaarheid. Bijvoorbeeld:

   ```javascript
   app.get('/', function (req, res) {
       // Afhandelen van het verzoek voor de startpagina
   });
   ```

Door deze conventies en principes toe te passen, wordt de algehele kwaliteit van de code verbeterd en wordt een solide basis gelegd voor een goed functionerende en gemakkelijk te onderhouden webapplicatie.