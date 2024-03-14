## Code Conventies

1. Remove trailing white spaces

Geen onnodige spaties achterlaten!

✅
```html
<p>Wel goed!</p>
```
❌
```html
<p>Niet goed </p>
```

2. Class naming

Gebruik specifieke of generieke class names.

✅
```html
.gallery {}
.login {}
.aux {}
.alt {}
```
❌
```html
.hi {}
.hi2 {}
.random {}
.lol {}
```

3. Two space indents

gebruik 2 spaces. Geen tab!

✅
```html
<header>
  <p>Goed zo!</p>
</header>
```
❌
```html
<header>
      <p>Goed zo!</p>
</header>
```

## CSS nesten

Bij css nesten kan je ervoor zorgen dat je in een keer een heel deel van je css kan 'collapsen' hier een voorbeeld:
```CSS
.marketplace { 
  & {
    display: flex;
    justify-content: center;
    align-items: center;
  }

  & h3 {
    font-family: var(--main-font);
    font-weight: lighter;
  }
}
```
In dit stukje is te zien dat de h3 in de class 'marketplace' is genest. Dit maakt het overzichtelijker en je treedt minder in herhaling op. Anders zou je telkens weer '.marketplace' moeten opschrijven en nu hoeft dat niet. Ook zit de 'h3' in de '.marketplace' waardoor je met een klik op de knop de hele css van '.marketplace' dicht kan klappen.

## Custom Properties

Ook maken we gebruik custom properties. Zo hebben we een :root waar allerlei kleuren in staan;
```CSS
:root {
    --primaireKleur: #ffffff;
    --secundaireKleur: #0a3250;
    --tertiaireKleur: #46aa64;
    --mainFont: "AvantGardeGothicMedium";
  }
```
Dit is handig omdat we nu op een punt bovenin het css bestand alle kleuren en basis properties hebben staan, zodat het duidelijk en overzichtelijk is en daarbij is het heel makkelijk om aanpassingen te maken, aangezien je nu maar op 1 plek iets hoeft aan te passen wat verder effect op je hele site heeft. Wat werken een stuk efficienter maakt.

Ook in het 'css nesten' voorbeeld zijn het gebruik van custom properties te zien.

## 07/03/2024

**Routes maken**

Door te kijken naar de sitemap die ik heb gemaakt wist ik welke pagina's ik moest maken en wat daar de routes van zou moeten worden. De volgende stap is de routes zelf schrijven in VScode. Dat gebeurt als volgt:

``` javascript
app.get('/', function (request, response) {
    // fetchJson("https://fdnd-agency.directus.app/admin/content/dh_services").then((apiData) => {

    response.render('index')
    })

```
met '/' word de homepagina bedoel. Wanneer de browser zich hierop bevind haalt hij alle data uit de API op. Op de laatste regel zie je dat de index pagina word gerenderd als response. Dit is het ejs bestand van de homepagina.

Op deze manier maak je voor alle pagina's verschillende routes. Als je kijkt naar de initiatieven pagina zie je gelijk verschil. Je ziet dat de URL anders is en dat er een ander ejs bestand word gerenderd. Ook vertaal je de data naam naar een naam naar keuze voor in het ejs bestand.

``` javascript

app.get('/initiatieven', function (request, response){
    fetchJson('https://fdnd-agency.directus.app/items/dh_services').then((initiatievenData) => {

    response.render('initiatieven', {initiatieven: initiatievenData.data})
    })

})

```