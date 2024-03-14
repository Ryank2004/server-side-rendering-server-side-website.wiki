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

## 08/03/2024

Vandaag ben ik van start gegaan met het bouwen van de website. Ik ben natuurlijk mobile first begonnen. Voor deze sprint neem ik een handige tip mee die ik van Declan (De Voorhoede) heb gekregen, namelijk: Zet onder de verschillende elementen media queries met verschillende breakpoints. Wat hij hier mee bedoeld is maak niet 1 media querie voor een groter ontwerp maar kijk per stukje van je website wanneer het lelijk word of juist mooi blijft. 

Ik ben begonnen met het maken van de HTML en ben tijdens het schrijven ook een beetje bezig geweest met algemene styling.

```html

<div class="buurtcampus-informatie">
    <img class="informatie-image" src="/assets/filip-urban-ffJ8Qa0VQU0-unsplash.jpg">
    <div class="informatie-container">
        <h2 class="informatie-titel">Wat is BuurtCampus?</h2>
        <p class="informatie-text">Op Buurtcampus vind je een diverse verzameling van initiatieven variërend van groene projecten, zoals buurtmoestuinen en zwerfvuil opruimacties, tot culturele evenementen zoals straatfeesten en kunstworkshops.
    </div>
</div>

<div class="initiatief-informatie">
    <img class="informatie-image" src="/assets/ABC west.png">
    <div class="informatie-container">
        <h2 class="informatie-titel">De initatieven</h2>
        <p class="informatie-text">Elk initiatief is opgestart door mensen uit de buurt, voor de buurt. Het is een fantastische manier om nieuwe mensen te ontmoeten, je vaardigheden te ontwikkelen, en een positieve impact te hebben op je directe omgeving.
    </div>
</div>

```

Waar het kan gebruik ik dezelfde classes. Dit bespaart dubbel CSS werk. Ik probeer alles ook een duidelijke Class name te geven met kebabcase.
<br>

Hieronder zie je een voorbeeld van mijn algemene styling classes. Ik heb deze bewust op classes gezet en niet op elementen. Hier zie je dus ook dat ik de media querie onder de class zet. Zo heb ik alles netjes bij elkaar gezet en kan ik het helemaal customizen.

```css


ul li {
    list-style: none;
}

a {
    text-decoration: none;
    font-family:  var(--mainFont);
    color: var(--tekstKleur);
}

.text {
    font-family: var(--mainFont);
    font-weight: 300;
    font-size: 1.1em;
    padding-top: .5em;
    color: var(--tekstKleur);
}
.h1 {
    font-family: var(--mainFont);
    font-weight: 600;
    font-size: 2.5em;
    color: var(--tekstKleur);
}

@media screen and (min-width: 900px) {
    
    .h1 {
    font-weight: 800;
    font-size: 4.5em;
    }
}
.h2 {
    font-family: var(--mainFont);
    color: var(--tekstKleur);
    font-weight: 600;
    font-size: 1.5em;
}

@media screen and (min-width: 900px) {
    .h2 {
        font-size: 1.9em;
    }
}

```