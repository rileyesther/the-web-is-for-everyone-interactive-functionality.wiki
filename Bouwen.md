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

