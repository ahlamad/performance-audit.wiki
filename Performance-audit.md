# Lighthouse Performance Mobile:
<img width="810" height="696" alt="Screenshot 2026-04-14 at 16 36 21" src="https://github.com/user-attachments/assets/620d3d4c-6044-4d3f-b2a1-07b8ec2fc268" />

## Diagnostics
### First Contentful Paint 3.4 s 🔺
De FCP hoort gemiddeld onder 1.8 seconden en dat is hier.
> First Contentful Paint (FCP) measures the time from when the user first navigated to the page to when any part of the page's content is rendered on the screen. For this metric, "content" refers to text, images (including background images), <svg> elements, or non-white <canvas> elements.

### Largest Contentful Paint

What is LCP?
LCP reports the render time of the largest [image, text block, or video](https://web.dev/articles/lcp#what-elements-are-considered) visible in the viewport, relative to when the user first navigated to the page.

---

### Ezelsbruggetje
* FCP = eerste iets zichtbaar
* LCP = grootste ding zichtbaar
* TBT = hoe lang de pagina niet reageerde
* CLS = hoeveel dingen verschoven
* CPU = de rekenkracht van het apparaat

---

### Reduce Javascript execution time 🔺
Google raadt aan om onder de 2 seconden te zitten als het gaat over hoelang de browser bezig is met het verwerken van de JavaScript-bestanden. 

_Je kan ongebruikte bestanden het beste verwijderen en/of splits grote JS-bestanden_

**Bron: https://developer.chrome.com/docs/lighthouse/performance/bootup-time?hl=nl**


### Minimize main-thread work 🔺
De audit geeft aan hoeveel totale CPU-tijd de browser nodig heeft om HTML, CSS en JavaScript te verwerken op de main thread. Wanneer deze tijd hoog is (zoals 7,5s), ontstaan er lange taken die de interactie vertragen, waardoor de pagina minder responsief wordt.

**Bron: https://developer.chrome.com/docs/lighthouse/performance/mainthread-work-breakdown?hl=nl**


### Reduce unused JavaScript 🔺
Er wordt te veel ongebruikte JS ingeladen op pagina's waar de JS niet nodig lijkt te zijn. 

_De Performance Lighthouse geeft aan dat het handig is om de JS pas te laden op de pagina's waar het nodig is of pas bij de gebruikersinteractie._

**Bron: https://developer.chrome.com/docs/lighthouse/performance/unused-javascript?utm_source=lighthouse&utm_medium=devtools&hl=nl**


### Image elements do not have explicit width and height 🟧
Afbeeldingen hebben een expliciete wijdte en lengte nodig, zodat de pagina tijdens het laden genoeg ruimte kan reserveren voor de afbeeldingen. Zo blijft de layout stabiel.

**Bron: https://web.dev/articles/optimize-cls?utm_source=lighthouse&utm_medium=devtools#images_without_dimensions**


## Passed audits
### Layout shifts 🟢
Er zijn geen layoutverschuivingen gedetecteerd tijdens het laden van de pagina. Dit kan gebeuren tijdens het veranderen van lettertype als de pagina aan het laden is.

### Document request latency 🟢
> De initiële documentaanvraag voor de pagina is het belangrijkst, omdat alle netwerkaanvragen en pagina-inhoud hiervan afhankelijk zijn. Het optimaliseren van de initiële documentaanvraag verbetert de prestaties. [bron](https://developer.chrome.com/docs/performance/insights/document-latency?utm_source=lighthouse&utm_medium=devtools&hl=nl)

De initiële HTML-aanvraag wordt snel verwerkt, dit is belangrijk voor mobiel, omdat de serverresponse sneller reageert en daarbij de pagina dan sneller begint met renderen.

### Minify CSS en JS. 🟢
Volgens de test zijn de CSS en Js bestanden toch wel opgeschoond. Onnodige code is genest of weggehaald 

[Bron
](https://developer.chrome.com/docs/lighthouse/performance/unminified-css?utm_source=lighthouse&utm_medium=devtools&hl=nl)


### Optimize viewport 🟢
De viewport is correct geschaald voor op mobiel. Als dit niet zo was dan krijgt de gebruiker moeite met leesbaahrheid en moet hij bijvoorbeeld inzoomen

[bron
](https://developer.chrome.com/docs/performance/insights/viewport?utm_source=lighthouse&utm_medium=devtools&hl=nl)

# Lighthouse Performance Desktop:
<img width="806" height="725" alt="Screenshot 2026-04-14 at 16 34 33" src="https://github.com/user-attachments/assets/859491c1-2f96-47e4-87f5-4fd953e025b0" />


## Overeenkomsten 🟢
1. Goede optimalisaties

CSS en JavaScript zijn in beide gevallen geminimaliseerd

2. Geen layout shifts

Op beide platformen zijn geen significante layoutverschuivingen gedetecteerd
Dit betekent een goede [CLS-score](https://web.dev/articles/cls)

3. Snelle document request latency

De initiële HTML-request is zowel op mobile als desktop snel
Dit zorgt ervoor dat de pagina snel kan beginnen met renderen

4. Goede viewport-instellingen

De viewport is correct ingesteld
De website schaalt goed op verschillende schermformaten

## Verschillen 🔺
1. Performance-impact is groter op mobile

Mobile apparaten hebben vaak tragere netwerken. Hierdoor zijn problemen zoals JavaScript-verwerking en laadtijden kritischer

2. JavaScript performance

Op desktop is duidelijk zichtbaar dat:
JavaScript execution time te hoog is, er wordt veel ongebruikte JavaScript wordt geladen
Op mobile is dit minder zichtbaar als probleem

3. Main-thread work

Desktop laat zware main-thread taken zien (±3.3s)
Dit beïnvloedt interactiviteit, maar is op desktop minder merkbaar door snellere CPU’s

4. Payload

Desktop test laat een zeer grote totale payload zien (±28 MB)
Dit is vooral problematisch op mobile netwerken. Mobile gebruikers ervaren hierdoor relatief meer vertraging.

5. Afbeeldingen (dimensions)

Probleem met ontbrekende width/height komt vooral terug in desktop diagnostics
Dit kan indirect ook mobile beïnvloeden via layout shifts


# Pagespeed Insights
## Klik op foto voor de test Mobile

* De werkelijkheid komt bijna niet overeen met die van de lighthouse test. Dus de meeste gebruikers in werkelijkheid hebben betere verbinding.

[<img width="1035" height="806" alt="Screenshot 2026-04-17 at 00 28 30" src="https://github.com/user-attachments/assets/11fe0f42-8a49-4b20-ae5e-ec55b8d75f7d" />](https://pagespeed.web.dev/analysis/https-merrachi-com/54qs0iqk1c?form_factor=mobile)


## Klik op foto voor de test Desktop

[<img width="1033" height="810" alt="Screenshot 2026-04-17 at 00 34 22" src="https://github.com/user-attachments/assets/5dbb32d5-93f0-47af-8a19-3b17bc2ac3c7" />](https://pagespeed.web.dev/analysis/https-merrachi-com/54qs0iqk1c?form_factor=desktop)

# [WebPageTest](https://portal.catchpoint.com/ui/Symphony/InstantTest/Webpage/964753/Details?t=wf)
<img width="1368" height="739" alt="Screenshot 2026-04-17 at 00 42 41" src="https://github.com/user-attachments/assets/1df4a380-d532-467d-9bf0-83edad62c877" />
<img width="1359" height="728" alt="Screenshot 2026-04-17 at 00 42 57" src="https://github.com/user-attachments/assets/36809a2f-1cb3-4aae-b937-6a59a7bc1e1a" />
