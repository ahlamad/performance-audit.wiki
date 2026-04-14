# Lighthouse Performance Mobile:
<img width="810" height="696" alt="Screenshot 2026-04-14 at 16 36 21" src="https://github.com/user-attachments/assets/620d3d4c-6044-4d3f-b2a1-07b8ec2fc268" />

## Diagnostics
### First Contentful Paint 3.4 s 🔺
De FCP hoort gemiddeld onder 1.8 seconden en dat is hier.
> First Contentful Paint (FCP) measures the time from when the user first navigated to the page to when any part of the page's content is rendered on the screen. For this metric, "content" refers to text, images (including background images), <svg> elements, or non-white <canvas> elements.

### Largest Contentful Paint

What is LCP?
LCP reports the render time of the largest [image, text block, or video](https://web.dev/articles/lcp#what-elements-are-considered) visible in the viewport, relative to when the user first navigated to the page.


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


# Lighthouse Performance Desktop:
<img width="806" height="725" alt="Screenshot 2026-04-14 at 16 34 33" src="https://github.com/user-attachments/assets/859491c1-2f96-47e4-87f5-4fd953e025b0" />
