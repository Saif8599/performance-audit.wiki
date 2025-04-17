## Inhoud

* [Inleiding](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#Inleiding)
* [Lighthouse Performance](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#Lighthouse-Performance)
* [PageSpeed Insights](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#PageSpeed-Insights)
* [WebPageTest](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#WebPageTest)
* [Bronnen](https://github.com/Saif8599/performance-audit/wiki/Performance-Audit#Bronnen)


## Inleiding
Voor deze deeltaak test ik de website van [Lumion](https://lumion.amsterdam/).

![image](https://github.com/user-attachments/assets/36bb628a-5792-43fc-95ce-d99e105a8535)

## Lighthouse Performance

### Mobile 
**Resultaat**

![image](https://github.com/user-attachments/assets/48e99bab-0889-4dee-af84-5191d3c21cdc)

**Diagnostics**

### Desktop
**Resultaat**

![image](https://github.com/user-attachments/assets/920d6745-eb21-4621-aa86-1c8f42ec1c9d)

**Diagnostics**

| Rode probleem                   | Besparing | Betekenis |
|-------------------------------------|----------------------|----------|
| Serve images in next-gen formats | 265 KiB            |     Afbeeldingsformaten zoals WebP en AVIF bieden vaak betere compressie dan PNG of JPEG, wat zorgt voor snellere downloads en minder datagebruik.     |
| Properly size images    | 88 KiB               |   Gebruik afbeeldingen die de juiste afmetingen hebben om mobiele data te besparen en de laadtijd te verbeteren.       |
| Largest Contentful Paint element     | 1.280 ms             |       Dit is het grootste element dat zichtbaar is als je pagina laadt   |
| Reduce unused JavaScript    | 259 KiB              |     Schrap ongebruikte JavaScript en laad scripts pas wanneer nodig     |
| Eliminate render-blocking resources | 120 ms               |   Sommige bestanden houden je pagina tegen om te laden       |

| Gele probleem                                      | Besparing | Betekenis |
|---------------------------------------------------|----------|-----------|
| Image elements do not have explicit width and height | - | Zet vaste afmetingen op afbeeldingen om verschuivingen te voorkomen |
| Minify CSS                                       | 2 KiB    | Verklein CSS-bestanden door onnodige spaties en regels te verwijderen |
| Minify JavaScript                                | 54 KiB   | Maak JavaScript-bestanden kleiner door overtollige tekens te verwijderen |
| Serve static assets with efficient cache policy  | 19 res   | Sla vaste bestanden lokaal op voor snellere herhaalbezoeken |
| Efficiently encode images                        | 10 KiB   | Gebruik betere compressie voor afbeeldingen zonder kwaliteitsverlies |
| Avoid legacy JavaScript for modern browsers      | 12 KiB   | Laad geen overbodige code voor nieuwe browsers |
| Reduce unused CSS                                | 60 KiB   | Verwijder CSS-code die niet gebruikt wordt op de pagina |

## PageSpeed Insights
## WebPageTest
## Bronnen
