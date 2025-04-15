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



***
User Timing marks and measures
All text remains visible during webfont loads
Lazy load third-party resources with facades
Largest Contentful Paint image was not lazily loaded
Avoid large layout shifts
Uses passive listeners to improve scrolling performance
Avoids document.write()
Avoid non-composited animations
Has a <meta name="viewport"> tag with width or initial-scale




#### Bronnen Lighthouse Performance test
 - [Lighthouse performance scoring](https://developer.chrome.com/docs/lighthouse/performance/)
 - [Web Vitals](https://web.dev/articles/vitals)
 - [My Challenge to the Web Performance Community — Philip Walton van Google](https://philipwalton.com/articles/my-challenge-to-the-web-performance-community/)

### PageSpeed Insights


### WebPageTest






