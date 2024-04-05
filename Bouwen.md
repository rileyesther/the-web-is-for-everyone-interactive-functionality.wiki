# Bouwen

**Het opzetten van de server:**

Ik ben begonnen met het opzetten van de server door het importeren van het `express` pakket. Vervolgens heb ik een nieuwe Express-app aangemaakt en de EJS-template engine ingesteld om dynamische HTML-pagina's te renderen. Daarnaast heb ik ervoor gezorgd dat statische bestanden, zoals CSS en JavaScript, worden opgehaald uit de `public` map.

```javascript
import express from 'express';

const app = express();

app.set('view engine', 'ejs');
app.set('views', './views');
app.use(express.static('public'));
app.use(express.urlencoded({extended: true}));
```

**Het ophalen van data vanuit een externe API:**

Om data op te halen vanuit een externe API, heb ik de functie `fetchJson` geïmporteerd om JSON-gegevens van een URL te kunnen halen. Vervolgens heb ik de URL van de API gedefinieerd, waar mijn website de benodigde gegevens kan vinden.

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

Voor interactie heb ik een zoekfunctionaliteit toegevoegd met een eventlistener op een zoekknop. Hierdoor kunnen gebruikers zoeken naar specifieke huizen op basis van zoek opdrachten zoals stad, prijs, etc.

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

Om gebruikers meer opties te geven bij het zoeken naar huizen, heb ik een keuzemenu toegevoegd. In dit menu kun je kiezen hoe je de huizen wilt sorteren, bijvoorbeeld op recentheid, alfabetische volgorde of van goedkoop naar duur.

Hier is een voorbeeld van hoe het werkt:

```javascript
document.addEventListener('DOMContentLoaded', function() {
    const sortMenu = document.getElementById('sort-menu');
    const housesContainer = document.getElementById('houses-container');

    sortMenu.addEventListener('change', function() {
        const selectedOption = sortMenu.value;

        fetch(`/houses?sort=${selectedOption}`)
            .then(response => {
                if (!response.ok) {
                    throw new Error('Failed to fetch sorted houses data');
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
                console.error('Error fetching sorted houses data:', error);
            });
    });
});
```
Met dit stukje code kun je bijvoorbeeld selecteren om de huizen op "recentheid" te sorteren. Als je dat doet, toont de website de nieuwste huizen bovenaan.

**Event Listener toevoegen:** Het eerste wat de code doet, is wachten tot de HTML-pagina volledig is geladen. Dit wordt gedaan met document.addEventListener('DOMContentLoaded', function() {...});. Dit zorgt ervoor dat de code pas wordt uitgevoerd als alle elementen op de pagina klaar zijn om te worden gemanipuleerd.

**Elementen selecteren:** Vervolgens zoekt de code naar twee elementen op de pagina: het keuzemenu (dropdown-menu) en het gedeelte waar de huizen worden weergegeven. Dit wordt gedaan met document.getElementById('sort-menu') en document.getElementById('houses-container').

**Event Listener toevoegen aan het keuzemenu:** De code voegt een event listener toe aan het keuzemenu. Dit betekent dat wanneer de gebruiker een optie selecteert in het keuzemenu, er iets zal gebeuren. In dit geval wordt er een functie uitgevoerd telkens wanneer de waarde van het keuzemenu verandert. Dit wordt gedaan met sortMenu.addEventListener('change', function() {...});.

**Geselecteerde optie ophalen:** Binnen de functie wordt eerst de geselecteerde optie uit het keuzemenu gehaald. Dit wordt gedaan met sortMenu.value.

**Data ophalen en huizen sorteren:** Vervolgens wordt er data opgehaald van de server met behulp van de geselecteerde optie. Dit gebeurt door een fetch-verzoek te sturen naar de server en de geselecteerde optie mee te sturen als een queryparameter (bijvoorbeeld /houses?sort=recentheid). De server zal de huizen dan sorteren op basis van de gekozen optie en de gesorteerde lijst terugsturen naar de client.

**Huizen weergeven:** Zodra de gesorteerde lijst met huizen is ontvangen, wordt de inhoud van het gedeelte waar de huizen worden weergegeven leeggemaakt en worden de gesorteerde huizen één voor één toegevoegd aan dit gedeelte.



**Styling toevoegen:**

Om de huisstijl van Funda aan te houden heb ik CSS-styling toegepast met flexbox en grid lay-outs om elementen op een mooie en profesionele  manier te plaatsen. Ook heb ik aangepaste lettertypen toegevoegd zodat het lijkt alsof mijn pagina nu al als het ware op de Funda website te vinden is.

```css
/* CSS-styling voor positionering van elementen */
/* Flexbox en grid layout */
/* Aangepaste lettertypen */
```

**Foutafhandeling:**

Ik heb ervoor gezorgd dat mijn applicatie goed omgaat met fouten. Bijvoorbeeld, als het niet lukt om gegevens op te halen vanuit de API, wordt er een bericht met de fout getoond in de console.

```javascript
fetch(`/houses?city=${searchTerm}`)
    .then(response => {
        if (!response.ok) {
            throw new Error('Failed to fetch houses data');
        }
        return response.json();
    })
    .then(data => {
        // Verwerk ontvangen gegevens
    })
    .catch(error => {
        console.error('Error fetching houses data:', error);
    }); 
```

**Optimalisatie:**

Tot slot heb ik de code geoptimaliseerd door herhaaldelijk te testen en eventuele fouten snel op te lossen. Ik heb ook de code herzien en vereenvoudigd voor een betere leesbaarheid en onderhoud.

