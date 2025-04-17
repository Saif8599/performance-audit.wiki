## Inhoud

* [Inleiding](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#Inleiding)
* [Lighthouse Performance](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#Lighthouse-Performance)
* [PageSpeed Insights](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#PageSpeed-Insights)
* [WebPageTest](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#WebPageTest)
* [Bronnen](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#Bronnen)


## Inleiding
Voor deze deeltaak test ik de website van [Lumion](https://lumion.amsterdam/).

![image](https://github.com/user-attachments/assets/36bb628a-5792-43fc-95ce-d99e105a8535)
![image](https://github.com/user-attachments/assets/9fb3332e-3433-4cc0-898f-7fd56aed6c54)

## Lighthouse Performance

### Mobile 
**Resultaat**

![image](https://github.com/user-attachments/assets/48e99bab-0889-4dee-af84-5191d3c21cdc)

**Diagnostics**

| Rode probleem | Besparing | Betekenis|
|------------------------------------------------|----------|-----------|
| Largest Contentful Paint element               | 7,880 ms | Dit is het grootste element (bv. header/afbeelding) dat gebruikers als eerste zien laden |
| Eliminate render-blocking resources            | 2,160 ms | Bestanden die de paginalading blokkeren (laad belangrijke CSS/JS eerst) |
| Serve images in next-gen formats               | 265 KiB  | Gebruik moderne afbeeldingsformaten (WebP/AVIF) voor kleinere bestanden |
| Reduce unused CSS                              | 74 KiB   | Verwijder ongebruikte CSS-code die onnodig wordt geladen |
| Reduce unused JavaScript                       | 264 KiB  | Schrap onnodige JavaScript-code die de pagina vertraagt |
| Minify JavaScript                              | 54 KiB   | Verwijder spaties/regels uit JavaScript voor kleinere bestanden |
| Properly size images                           | 19 KiB   | Gebruik afbeeldingen op het juiste formaat (niet te groot) |
| Efficiently encode images                      | 10 KiB   | Optimaliseer afbeeldingen zonder zichtbaar kwaliteitsverlies |

| Gele probleem | Besparing | Betekenis |
|---------------------------------------------------|----------|-----------|
| Image elements do not have explicit width and height | - | Zet vaste afmetingen op afbeeldingen om verschuivingen te voorkomen |
| Minify CSS                                       | 2 KiB    | Verklein CSS-bestanden door onnodige spaties en regels te verwijderen |
| Minify JavaScript                                | 54 KiB   | Maak JavaScript-bestanden kleiner door overtollige tekens te verwijderen |
| Serve static assets with efficient cache policy  | - | Sla vaste bestanden lokaal op voor snellere herhaalbezoeken |
| Avoid legacy JavaScript for modern browsers      | 12 KiB   | Laad geen overbodige code voor nieuwe browsers |

### Desktop
**Resultaat**

![image](https://github.com/user-attachments/assets/920d6745-eb21-4621-aa86-1c8f42ec1c9d)

**Diagnostics**

| Rode probleem | Besparing | Betekenis |
|-------------------------------------|----------------------|----------|
| Serve images in next-gen formats | 265 KiB            |     Afbeeldingsformaten zoals WebP en AVIF bieden vaak betere compressie dan PNG of JPEG, wat zorgt voor snellere downloads en minder datagebruik.     |
| Properly size images    | 88 KiB               |   Gebruik afbeeldingen die de juiste afmetingen hebben om mobiele data te besparen en de laadtijd te verbeteren.       |
| Largest Contentful Paint element     | 1.280 ms             |       Dit is het grootste element dat zichtbaar is als je pagina laadt   |
| Reduce unused JavaScript    | 259 KiB              |     Schrap ongebruikte JavaScript en laad scripts pas wanneer nodig     |
| Eliminate render-blocking resources | 120 ms               |   Sommige bestanden houden je pagina tegen om te laden       |

| Gele probleem | Besparing | Betekenis |
|---------------------------------------------------|----------|-----------|
| Image elements do not have explicit width and height | - | Zet vaste afmetingen op afbeeldingen om verschuivingen te voorkomen |
| Minify CSS                                       | 2 KiB    | Verklein CSS-bestanden door onnodige spaties en regels te verwijderen |
| Minify JavaScript                                | 54 KiB   | Maak JavaScript-bestanden kleiner door overtollige tekens te verwijderen |
| Serve static assets with efficient cache policy  | - | Sla vaste bestanden lokaal op voor snellere herhaalbezoeken |
| Efficiently encode images                        | 10 KiB   | Gebruik betere compressie voor afbeeldingen zonder kwaliteitsverlies |
| Avoid legacy JavaScript for modern browsers      | 12 KiB   | Laad geen overbodige code voor nieuwe browsers |
| Reduce unused CSS                                | 60 KiB   | Verwijder CSS-code die niet gebruikt wordt op de pagina |

## PageSpeed Insights
### Mobile
**Resultaat**

![image](https://github.com/user-attachments/assets/944e2f3f-f473-449f-96d2-dc0be23c2212)

### Desktop
**Resultaat**

![image](https://github.com/user-attachments/assets/63093f90-1207-46ba-b97a-f1dec7f43319)

**Verschillen tussen Lighthous en PageSpeed Insights**

Uit de tests blijkt dat de website op smartphones veel trager laadt dan op computers.

### Vergelijking

| Tool               | Mobile | Desktop | Verschil |
|--------------------|--------|---------|----------|
| Lighthouse         | 71     | 96      | +25      |
| PageSpeed Insights | 67     | 96      | +29      |


### Mobile
* Lighthouse: 71
* PageSpeed Insights: 67

Mogelijke oorzaken in performance:

* Zwaardere CPU/network throttling van waardoor het minder snel laad.
* Lighthouse laadt grootste content sneller

### Desktop
* Score op Lighthouse: 96
* Score PageSpeed Insights: 96

Mogelijke oorzaken in performance:

* Zwaardere CPU/network throttling van waardoor het minder snel laad.
* Lighthouse laadt grootste content sneller

## WebPageTest

![image](https://github.com/user-attachments/assets/8d425f32-8c6c-481d-baa5-2dab145e4f02)

De [waterfall chart](https://www.webpagetest.org/result/250417_BiDc9M_8YX/1/details/#waterfall_view_step1) toont duidelijke knooppunten bij het laden van de pagina, Denk hierbij aan:

Render-blokkades: 
* CSS- en JS-bestanden (zoals app.css en pdf.js) houden de pagina 800–900 ms tegen.

Grote afbeeldingen:
* PNG/JPEG-bestanden (bv. clock-png-27.png) nemen onnodig veel tijd in beslag (tot 885 ms).

Externe bronnen:
* Google Analytics vertraagt de pagina door met 1085ms

## Bronnen

* [PageSpeed Test](https://pagespeed.web.dev/analysis/https-lumion-amsterdam/juyw9ccro3?form_factor=mobile)
* [PageSpeed Insights Docs](https://developers.google.com/speed/docs/insights/v5/about)
* [WebPageTest](https://www.webpagetest.org/result/250417_BiDc9M_8YX/1/details/#step1_request)
* [How to read a WebPageTest Waterfall View chart](https://nooshu.com/blog/2019/10/02/how-to-read-a-wpt-waterfall-chart/)