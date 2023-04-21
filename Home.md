# ⚡ PageSpeed Insights - Body & Fit
Bij deze deeltaak heb ik ervoor gekozen om de website van Body & Fit te gaan testen. Deze website gebruik ik persoonlijk best vaak en ik was nieuwsgierig wat de uitkomst is van de website. Ik heb de performance getest van de mobiele versie omdat dit het meest gebruikte apparaat is waar mensen shoppen. Persoonlijk gebruik ik de website ook altijd op de mobiel.

## 📏 Metrics en de betekenissen
* **Largest Contentful Paint (LCP)** - LCP geeft aan hoe snel de hoofdinhoud van een webpagina wordt geladen.
* **The First Contentful Paint (FCP)** - FCP meet de tijd vanaf het moment dat de pagina begint te laden tot het moment waarop een deel van de inhoud van de pagina op het scherm wordt weergegeven.
* **Total Blocking Time (TBT)** - TBT meet de totale tijd dat je webpagina is geblokkeerd, waardoor je als gebruiker geen interactie hebt met de pagina.
* **Cumulative Layout Shift (CLS)** - CLS meet voor hoeveel een webpagina onverwacht verschuift.
* **Speed Index (SI)** - SI is een prestatiestatistiek voor het laden van pagina's die meet hoe snel de inhoud van een pagina zichtbaar wordt.

## 📱 Mobiel
Body & Fit doet het qua performance erg slecht. Er kwam een score uit van 38. Body & Fit heeft dus heel wat te doen qua performance om de website te verbeteren. De TBT en LCP zijn rood en hebben dus het meeste aandacht nodig. De andere metrics zijn gemiddeld.

![image](https://user-images.githubusercontent.com/112861033/233441041-6e6e99fa-52e3-48dd-8c7d-225c76eeb39c.png)

Hieronder zijn de `Opportunities` en `Diagnostics` wat Body & Fit eigenlijk zou moeten aanpakken:
![image](https://user-images.githubusercontent.com/112861033/233442148-827bea1e-f89d-42ad-a67f-d9c051578bc5.png)

### ❗ De problemen
1. Het eerste probleem wat we zien is dat er te veel ongebruikte JavScript wordt gerenderd. Hoe je dit kan oplossen is door de ongebruikte JavScript te verwijderen. Hier heb je ook tools voor zoals `Code Splitting` en `Unused Code Eliminator` **(LCP)**.

![image](https://user-images.githubusercontent.com/112861033/233443995-842ad0a8-c9c3-440b-86e1-7964ffe93f92.png)

2. Het volgende probleem is de impact van render-blocking-resources. De mogelijkheid om dit te verminderen is door te vaststellen wat cruciaal is en wat niet. Je kan de `Coverage tab` gebruiken in de Chrome dev-tools om de niet essentiële CSS en JS te identificeren en te kijken hoeveel code er is gebruikt **(FCP & LCP)**.

![image](https://user-images.githubusercontent.com/112861033/233446327-bfd2317e-416d-467f-8804-116682fe988b.png)

3. Code van third-parties kan de laadprestaties aanzienlijk beïnvloeden. Je kunt dit oplossen door het beperken van het aantal overbodige externe providers en probeer code van third-parties te laden nadat uw pagina grotendeels is geladen **(TBT)**.

![image](https://user-images.githubusercontent.com/112861033/233446658-460ee5ca-c230-4224-899b-70cf9b30d071.png)

4. Een volgend probleem is dat de afbeeldingen geen expliciete `width` en `height` hebben. Hoe je dit kan oplossen is door een expliciete `width` en `height` in te stellen voor afbeeldingen om lay-out verschuivingen te verminderen en CLS te verbeteren **(CLS)**.

![image](https://user-images.githubusercontent.com/112861033/233447804-a88d212c-f83d-4691-a23a-a4cdeadd548d.png)

5. De `Speed Index (SI)` heeft een gemiddelde score gekregen. Wilt Body & Fit de score naar groen brengen? Dan moeten ze een snelheid tussen de 0 en 3.4 seconden hebben. Hoe je de snelheid kan verbeteren is eigenlijk door `Diagnostic Audits` te doen. Het aanpakken van eventuele problemen die door deze `Diagnostic Audits` worden ontdekt, zou een bijzonder grote impact moeten hebben:
* [Minimize main thread work](https://developer.chrome.com/docs/lighthouse/performance/mainthread-work-breakdown/)
* [Reduce JavaScript execution time](https://developer.chrome.com/docs/lighthouse/performance/bootup-time/)
* [Ensure text remains visible during webfont load](https://developer.chrome.com/docs/lighthouse/performance/font-display/)

![image](https://user-images.githubusercontent.com/112861033/233449682-a377129d-103f-4bb1-8874-1dbeed5ce1b1.png)
 