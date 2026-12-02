# Projektanteckningar: Klimat och energi (Naturkunskap 1b, kapitel 3)

Det här syns inte på sidan. Det är en överlämning till den som bygger vidare.

Version 1, 2026-12-02.

## Vad det är

Studiesida inför provet om **klimat och energi** (naturkunskap 1b, kapitel 3), för Sarah. Samma utseende och Läs/Förhör-upplägg som statsskick-sidan: E-svar öppet, högre nivå utfällbart, minnesknep, trafikljus och förhörskort.

Sidan: `sarah/klimat-energi/studiematerial/index.html` (fristående HTML, `layout: null`). Provsidan med kortet: `sarah/klimat-energi/index.md`. PDF: `klimat-och-energi.pdf` bredvid sidan.

Provdatum enligt lärarens lista: Es26esm/ter måndag 7/12 kl. 9.50–11.05 (sal 219), Es26bif fredag 4/12 kl. 8.30–9.45 (sal 202). Provsidan anger bara "vecka 49–50" eftersom det inte är känt vilken klass Sarah går i.

## Underlag (finns inte i repot)

- Lärarens lista "Att kunna inför provet ht-26: Klimat och energi" (PDF), punkt 1–8 och "för mer än godkänt".
- **Bokens kapitel 3, Sarahs inlämning om klimatförändringar och hennes uppgift om två energikällor har inte funnits med.** Innehållet bygger därför på lärarens punkter och allmän kunskap i Naturkunskap 1b. Inga sidhänvisningar. Texter, siffror och exempel bör stämmas av mot boken och Sarahs egna svar. Där boken säger något annat gäller boken.
- Lärarens filmklipp (UR Play, Sliplay) är länkade i en utfällbar ruta i början. Sliplay kräver inloggning via skolan. Quizen i lärarens dokument saknar länkar i PDF:en och är därför inte länkade.

## Struktur

| Del | id | Lärarens punkt | Kort |
|---|---|---|---|
| 1 Växthuseffekten | `#del1` | 1–2 | K1–K5 |
| 2 Konsekvenser | `#del2` | 3 | K6–K8 |
| 3 Åtgärder | `#del3` | 4 | K9–K12 |
| 4 Energi: grunden | `#del4` | 5–6 | K13–K15 |
| 5 De olika energikällorna | `#del5` | 7–8 | K16–K24 (olja, kol, naturgas, kärnkraft, vatten, vind, sol, bio, övrigt) |
| 6 Fördjupa och resonera | `#del6` | "mer än godkänt" | K25–K29 |
| 7 Begrepp | `#del7` | – | 48 st, `b-<ord>` |
| Kvällen före | `#kvallen` | – | – |

Korten numreras automatiskt i ordning (K1, K2 …). Del 6 innehåller en checklista med nio frågor att svara på om *varje* energikälla, som Sarah kan använda på sina två egna källor, och ett modellsvar som jämför vindkraft och kärnkraft.

## Pedagogiska val

1. Fällorna är utpekade: fossilfri är inte samma sak som förnybar (kärnkraft), förnybar är inte alltid utan miljöpåverkan, el och vätgas är energibärare och inte energikällor, väder och klimat.
2. Varje kort har ett minnesknep. Återkommande bilder: filten (växthuseffekten), badkaret (stäng kranen = minska, torka golvet = anpassa), IS–HAV–ARTER, MAT–VATTEN–HEM–HÄLSA, SPARA–BYT–SKYDDA, Klyv–Koka–Kör (kärnkraft).
3. Alla energikällor har samma uppbyggnad (omvandling, förnybar?, fossil?, fördelar och nackdelar) så att de går att använda som mall för fördjupningen.

## Siffror som kan skilja sig från boken

- Koldioxidhalt: ca 280 ppm före industrialiseringen, över 420 ppm nu.
- Uppvärmning hittills: "drygt 1 °C".
- Metan ca 25–30 gånger starkare än koldioxid per kilo över 100 år.
- Sveriges el: ca 40 % vatten, 30 % kärnkraft, 20 % vind, avrundat. Ändras från år till år. Sex reaktorer.
- Mål: Parisavtalet 2015 (klart under 2 °C, helst 1,5 °C), Sverige nettonoll 2045, EU klimatneutralt 2050.
- Verkningsgrad: bensinmotor ca 25 %, elmotor 80–90 %. Värmepump ca 3 kWh värme per kWh el.

## Design och teknik

Samma CSS och skript som statsskick-sidan, kopierade in i den fristående filen. Skillnader: delarnas accenter (`#del1`–`#del7`), lagringsnyckeln `klimat-energi-lampor-v1` och urvalen i förhöret (`vaxthus`, `konsek`, `atgard`, `energi`, `kallor`, `hog`, `begrepp`).

- `article.item[data-card][data-group]` är ett kort. `[data-back]` markerar det som visas på kortets baksida i förhöret.
- Texterna finns bara i HTML-filen. Ändra där, bygg sedan om PDF:en.

## PDF

```
node _verktyg/sida-till-pdf/render.js sarah/klimat-energi/studiematerial/index.html sarah/klimat-energi/studiematerial/klimat-och-energi.pdf
```

33 sidor. "Kvällen före" ryms på en sida. Efter ändringar i texten: kontrollera att kvällen före fortfarande ryms på en sida och att inget kort blivit för högt.
