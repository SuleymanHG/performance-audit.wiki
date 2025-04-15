# Lumion Amsterdam
Lumion Amsterdam is mijn oude middelbare school
Voor deze opdracht doe ik een performance-audit op de website van mijn oude middelbare school. Voor ouders is het belangrijk dat ze snel informatie kunnen vinden over inschrijvingen, ouderavonden of contact met de school. Leerlingen gebruiken de site bijvoorbeeld voor praktische info over lesmateriaal of activiteiten. Als de website traag is of slecht werkt op mobiel, zorgt dat voor frustratie en afhakers. Een snelle en gebruiksvriendelijke site helpt om deze groepen beter te bereiken en maakt de communicatie een stuk effectiever.

## Lighthouse Performance test

#### Mobile test
![Schermafbeelding 2025-04-15 223559](https://github.com/user-attachments/assets/ce064b14-a4f7-43cc-aaa5-0a4027858b77)

### Gesimuleerde situatie en extra gegevens
![afbeelding](https://github.com/user-attachments/assets/f391ce8c-0e5c-417d-a3d3-d0a0ac3d8cd8)

## Passed audits

***

**Defer offscreen images**

Defer ofscreen images houd in dat de foto's pas worden ingeladen als ze te zien zijn op het scherm dit wordt ook wel lazy loading genoemd.

***

**Enable text compression**

Dit houd in dat text gebaseerde bronnen gecomprimeerd worden, bijvoorbeeld Javascript of CSS die niet gecomprimeerd is zou dus geminimized moeten worden.
****

**Preconnect to required origins**

Er wordt gebruik gemaakt van bijvoorbeeld `<link rel=preconnect>`, dat zorgt ervoor dat het verzoek naar de benodigde oorsprong meteen wordt gedaan, zodat er minder laadtijd is.

***

**Avoid multiple page redirects**

Houd in dat je niet teveel redirects hebt in je pagina, dus bezoekers landen meteen op de homepage als ze naar home willen en hebben geen tussenstappen.

***

**Use HTTP/2**

HTTP/2 ookwel Hyper Text Tranfer Protocol 2 is een protocool die wordt gebruikt voor het transferen van data. Je hebt bijvoorbel dook HTTP/1.1, deze zou hij aangeven als een probleem, sinds het een verouderde verisie is van HTTP/2. HTTP/2 is een sneller veiligere en betere versie van HTTP/1.1

***

**Use video formats for animated content**

Betekent dat je goede formaat gebruikt voor geanimeerde of video content, dus in plaats van de verouderde GIF in je site maak je gebruik van bijvoorbeeld MPEG4/WebM-video's.

***

**Remove duplicate modules in JavaScript bundles**

Verwijderen van dubbele Javascript code.

***

**Preload Largest Contentful Paint image**

Dit houd in dat je [LCP (large contentful paint)](https://web.dev/articles/optimize-lcp?utm_source=lighthouse&utm_medium=devtools#optimize_when_the_resource_is_discovered) laadtijd lager is dan 2.5s voor minimaal 75% van de pagina bezoeken. 


***

**User Timing marks and measures**

Dit is een api die je in je code kan toevoegen, hiermee kan je timinggegevens halen uit je code om te zien waar veel tijd aan wordt besteed.

***

**All text remains visible during webfont loads**

Dit houdt in dat je best practices gebruikt voor het gebruik van webfont. Webfont kunnen de bijvoorbeeld de LCP beïnvloeden, omdat het grote bestanden kunnen zijn die ingeladen moeten worden.

***

**Lazy load third-party resources with facades**

Dit gaat over 3e partij resources die je toevoegd aan je website, stel je voegt een Youtube video toe aan je site. inplaats van het meteen laden van de video kan je een ervoor zorgen dat het de content pas laad als iemand het wil afspelen.

***

**Largest Contentful Paint image was not lazily loaded**

Normaal gezien is goed als je images etc lazy load, maar bijvoorbeeld in het geval van een hero-section is het beter als je dat niet gebruikt sinds het de eerste een grootste vlak van content is die een gebruiker ziet in de homepage.

***

**Avoid large layout shifts**

Betekent dat je grote verplaatsingen van elementen vermijd tijdens het scrollen of na het klikken van een knop.

***

**Uses passive listeners to improve scrolling performance**

Je kan passive toevoegen in je eventlisteners die zorgen ervoor dat de browser niet wacht, normaal gezien wacht de browser om te zien of de eventlisteners het scrollen verhinderd dit vermijd dat.

***

**Avoids document.write()**

Je gebruik geen `document.write()` dit wordt bijvoorbeeld gebruikt om scripts van derden in te laden in je Javascript. Dit moet je vermijden sinds het voor langere laadtijden zorgt.

***

**Avoid non-composited animations**

Dit houd in dat je gecomponeerde animaties gebruikt in je code, in het voorbeeld hieronder is het duidelijker te zien.

**Non-composited animation:**
```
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
```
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

**Has a <meta name="viewport"> tag with width or initial-scale**

Elke HTML document heeft standaard `<meta name="viewport" content="width=device-width, initial-scale=1">` staan in de head, dit zorgt ervoor dat je [300ms minder tik vertraging](https://developer.chrome.com/blog/300ms-tap-delay-gone-away?utm_source=lighthouse&utm_medium=devtools&hl=nl) hebt.

***

#### Bronnen Lighthouse Performance test
 - [Lighthouse performance scoring](https://developer.chrome.com/docs/lighthouse/performance/)
 - [Web Vitals](https://web.dev/articles/vitals)
 - [My Challenge to the Web Performance Community — Philip Walton van Google](https://philipwalton.com/articles/my-challenge-to-the-web-performance-community/)

### PageSpeed Insights


### WebPageTest






