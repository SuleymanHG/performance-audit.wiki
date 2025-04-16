# Lumion Amsterdam
Lumion Amsterdam is mijn oude middelbare school
Voor deze opdracht doe ik een performance-audit op de website van mijn oude middelbare school. Voor ouders is het belangrijk dat ze snel informatie kunnen vinden over inschrijvingen, ouderavonden of contact met de school. Leerlingen gebruiken de site bijvoorbeeld voor praktische info over lesmateriaal of activiteiten. Als de website traag is of slecht werkt op mobiel, zorgt dat voor frustratie en afhakers. Een snelle en gebruiksvriendelijke site helpt om deze groepen beter te bereiken en maakt de communicatie een stuk effectiever.

## Lighthouse Performance test

#### Mobile test
![Schermafbeelding 2025-04-15 223559](https://github.com/user-attachments/assets/ce064b14-a4f7-43cc-aaa5-0a4027858b77)

### Gesimuleerde situatie en extra gegevens
![afbeelding](https://github.com/user-attachments/assets/f391ce8c-0e5c-417d-a3d3-d0a0ac3d8cd8)

## Passed audits

| **Audit** | **Omschrijving** |
|-----------|------------------|
| **Defer offscreen images** | Defer ofscreen images houd in dat de foto's pas worden ingeladen als ze te zien zijn op het scherm dit wordt ook wel lazy loading genoemd. |
| **Enable text compression** | Dit houd in dat text gebaseerde bronnen gecomprimeerd worden, bijvoorbeeld Javascript of CSS die niet gecomprimeerd is zou dus geminimized moeten worden. |
| **Preconnect to required origins** | Er wordt gebruik gemaakt van bijvoorbeeld `<link rel=preconnect>`, dat zorgt ervoor dat het verzoek naar de benodigde oorsprong meteen wordt gedaan, zodat er minder laadtijd is. |
| **Avoid multiple page redirects** | Houd in dat je niet teveel redirects hebt in je pagina, dus bezoekers landen meteen op de homepage als ze naar home willen en hebben geen tussenstappen. |
| **Use HTTP/2** | HTTP/2 ookwel Hyper Text Tranfer Protocol 2 is een protocool die wordt gebruikt voor het transferen van data. Je hebt bijvoorbel dook HTTP/1.1, deze zou hij aangeven als een probleem, sinds het een verouderde verisie is van HTTP/2. HTTP/2 is een sneller veiligere en betere versie van HTTP/1.1 |
| **Use video formats for animated content** | Betekent dat je goede formaat gebruikt voor geanimeerde of video content, dus in plaats van de verouderde GIF in je site maak je gebruik van bijvoorbeeld MPEG4/WebM-video's. |
| **Remove duplicate modules in JavaScript bundles** | Verwijderen van dubbele Javascript code. |
| **Preload Largest Contentful Paint image** | Dit houd in dat je [LCP (large contentful paint)](https://web.dev/articles/optimize-lcp?utm_source=lighthouse&utm_medium=devtools#optimize_when_the_resource_is_discovered) laadtijd lager is dan 2.5s voor minimaal 75% van de pagina bezoeken. |
| **User Timing marks and measures** | Dit is een api die je in je code kan toevoegen, hiermee kan je timinggegevens halen uit je code om te zien waar veel tijd aan wordt besteed. |
| **All text remains visible during webfont loads** | Dit houdt in dat je best practices gebruikt voor het gebruik van webfont. Webfont kunnen de bijvoorbeeld de LCP beïnvloeden, omdat het grote bestanden kunnen zijn die ingeladen moeten worden. |
| **Lazy load third-party resources with facades** | Dit gaat over 3e partij resources die je toevoegd aan je website, stel je voegt een Youtube video toe aan je site. inplaats van het meteen laden van de video kan je een ervoor zorgen dat het de content pas laad als iemand het wil afspelen. |
| **Largest Contentful Paint image was not lazily loaded** | Normaal gezien is goed als je images etc lazy load, maar bijvoorbeeld in het geval van een hero-section is het beter als je dat niet gebruikt sinds het de eerste een grootste vlak van content is die een gebruiker ziet in de homepage. |
| **Avoid large layout shifts** | Betekent dat je grote verplaatsingen van elementen vermijd tijdens het scrollen of na het klikken van een knop. |
| **Uses passive listeners to improve scrolling performance** | Je kan passive toevoegen in je eventlisteners die zorgen ervoor dat de browser niet wacht, normaal gezien wacht de browser om te zien of de eventlisteners het scrollen verhinderd dit vermijd dat. |
| **Avoids document.write()** | Je gebruik geen `document.write()` dit wordt bijvoorbeeld gebruikt om scripts van derden in te laden in je Javascript. Dit moet je vermijden sinds het voor langere laadtijden zorgt. |
| **Has a <meta name="viewport"> tag with width or initial-scale** | Elke HTML document heeft standaard `<meta name="viewport" content="width=device-width, initial-scale=1">` staan in de head, dit zorgt ervoor dat je [300ms minder tik vertraging](https://developer.chrome.com/blog/300ms-tap-delay-gone-away?utm_source=lighthouse&utm_medium=devtools&hl=nl) hebt. |
## Avoid non-composited animations

**Avoid non-composited animations**

Dit houd in dat je gecomponeerde animaties gebruikt in je code, in het voorbeeld hieronder is het duidelijker te zien.

**Non-composited animation:**
```css
/* Niet ideaal */
.element {
  animation: move 1s ease;
}

@keyframes move {
  from { top: 0; }
  to { top: 100px; }
} 
```

**Composited animation:**
```css
/* Veel beter */
.element {
  animation: move 1s ease;
  will-change: transform;
}

@keyframes move {
  from { transform: translateY(0); }
  to { transform: translateY(100px); }
}
```

***



#### Desktop test
![Schermafbeelding 2025-04-16 011049](https://github.com/user-attachments/assets/9a2baea2-224e-49ae-abae-9bd63ea3a2db)

## Diagnostics
1. Largest Contentful Paint element 7,930 ms
1. Eliminate render-blocking resources Potential savings of 1,220 ms
1. Serve images in next-gen formats Potential savings of 265 KiB
1. Reduce unused JavaScript Potential savings of 268 KiB
1. Reduce unused CSS Potential savings of 49 KiB
1. Minify JavaScript Potential savings of 52 KiB
1. Avoid serving legacy JavaScript to modern browsers Potential savings of 11 KiB
1. Efficiently encode images Potential savings of 10 KiB
1. Page prevented back/forward cache restoration 1 failure reason
1. Image elements do not have explicit width and height
1. Minify CSS Potential savings of 2 KiB
1. Serve static assets with an efficient cache policy 18 resources found
1. Properly size images Potential savings of 19 KiB



#### Bronnen Lighthouse Performance test
 - [Lighthouse performance scoring](https://developer.chrome.com/docs/lighthouse/performance/)
 - [Web Vitals](https://web.dev/articles/vitals)
 - [My Challenge to the Web Performance Community — Philip Walton van Google](https://philipwalton.com/articles/my-challenge-to-the-web-performance-community/)

## PageSpeed Insights

### Mobile test
![Schermafbeelding 2025-04-16 011800](https://github.com/user-attachments/assets/144592bb-e8a9-45cb-8e6a-212d23acd34a)

## Diagnostics
1. LCP-element (grootste weergave met content) 7.280 ms	
1. Verwijder bronnen die de weergave blokkeren Potentiële besparing van 1.150 ms	
1. Lever afbeeldingen in moderne indelingen Potentiële besparing van 265 KiB	
1. Beperk niet-gebruikt JavaScript Potentiële besparing van 289 KiB	
1. Beperk niet-gebruikte css Potentiële besparing van 74 KiB	
1. Verklein JavaScript Potentiële besparing van 60 KiB	
1. Geef afbeeldingen het juiste formaat Potentiële besparing van 19 KiB	
1. Laad afbeeldingen die niet in beeld zijn nog niet Potentiële besparing van 32 KiB	
1. Codeer afbeeldingen op een efficiënte manier Potentiële besparing van 10 KiB	
1. Voorkomen dat verouderde JavaScript wordt geleverd aan moderne browsers Potentiële besparing van 14 KiB	
1. Afbeeldingselementen hebben geen expliciete width en height	
1. Verklein de css Potentiële besparing van 2 KiB	
1. Lever statische items met een efficiënt cachebeleid 18 bronnen gevonden 

## Passed Audits
1. Zet tekstcompressie aan
1. Maak vooraf verbinding met vereiste herkomsten
1. Eerste reactietijd van server was kort Hoofddocument duurde 50 ms	
1. Vermijd meerdere pagina-omleidingen
1. Gebruik video-indelingen voor content met animaties
1. Dubbele modules verwijderen uit JavaScript-bundels
1. Afbeelding voor Grootste weergave met content (LCP) vooraf laden
1. Vermijdt enorme netwerkpayloads Totale grootte was 1.011 KiB	
1. Vermijdt een overmatige grote DOM 251 elementen	
1. Markeringen en metingen voor gebruikerstiming
1. JavaScript-uitvoeringstijd 0,2 s	
1. Primaire threadbewerkingen minimaliseren 0,5 s	
1. Alle tekst blijft zichtbaar tijdens het laden van weblettertypen
1. Resources van derden laden via lazy loading met façades
1. Afbeelding voor Grootste weergave met content (LCP) is niet geladen met lazy loading
1. Grote indelingsverschuivingen vermijden
1. Gebruikt passieve listeners voor de verbetering van de scrollprestaties
1. Vermijdt document.write()
1. Niet-samengestelde animaties vermijden
1. Bevat een <meta name="viewport">-tag met width of initial-scale 


### Desktop test
![Schermafbeelding 2025-04-16 011914](https://github.com/user-attachments/assets/b36c6e78-8c9a-4096-a318-628fd318fbf7)

## Diagnostics
1. Lever afbeeldingen in moderne indelingen Potentiële besparing van 265 KiB	
1. Geef afbeeldingen het juiste formaat Potentiële besparing van 201 KiB	
1. Beperk niet-gebruikte css Potentiële besparing van 74 KiB	
1. Verwijder bronnen die de weergave blokkeren Potentiële besparing van 410 ms	
1. Afbeeldingselementen hebben geen expliciete width en height	
1. Verklein de css Potentiële besparing van 2 KiB	
1. Verklein JavaScript Potentiële besparing van 60 KiB	
1. Lever statische items met een efficiënt cachebeleid 19 bronnen gevonden	
1. Codeer afbeeldingen op een efficiënte manier Potentiële besparing van 10 KiB
1. Voorkomen dat verouderde JavaScript wordt geleverd aan moderne browsers Potentiële besparing van 14 KiB	
1. Beperk niet-gebruikt JavaScript Potentiële besparing van 289 KiB


## Passed Audits
1. Vermijd meerdere pagina-omleidingen
1. Gebruik video-indelingen voor content met animaties
1. Dubbele modules verwijderen uit JavaScript-bundels
1. Afbeelding voor Grootste weergave met content (LCP) vooraf laden
1. Vermijdt enorme netwerkpayloads Totale grootte was 1.165 KiB	
1. Vermijdt een overmatige grote DOM 251 elementen	
1. Markeringen en metingen voor gebruikerstiming
1. JavaScript-uitvoeringstijd 0,1 s	
1. Primaire threadbewerkingen minimaliseren 0,5 s	
1. Alle tekst blijft zichtbaar tijdens het laden van weblettertypen
1. Resources van derden laden via lazy loading met façades
1. Afbeelding voor Grootste weergave met content (LCP) is niet geladen met lazy loading
1. Gebruikt passieve listeners voor de verbetering van de scrollprestaties
1. Vermijdt document.write()
1. Niet-samengestelde animaties vermijden
1. Bevat een <meta name="viewport">-tag met width of initial-scale 



#### Bronnen PageSpeed Insights
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [About PageSpeed Insights](https://developers.google.com/speed/docs/insights/v5/about)
- [Overview of CrUX](https://developer.chrome.com/docs/crux)

## WebPageTest

### Waterfall chart
![Schermafbeelding 2025-04-16 013101](https://github.com/user-attachments/assets/0af26b43-1525-44e6-bad3-63ceb3dc0f1f)



#### Bronnen WebPageTest

- [WebPageTest](https://www.webpagetest.org/)
- [How to read a WebPageTest Waterfall View chart](https://nooshu.com/blog/2019/10/02/how-to-read-a-wpt-waterfall-chart/)



