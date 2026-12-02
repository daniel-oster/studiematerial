# Projektanteckningar: Klimat och energi (Naturkunskap 1b, kapitel 3)

Det här syns inte på sidan. Det är en överlämning till den som bygger vidare.

Version 5, 2026-12-02. v1: lärarens lista. v2: Sarahs egna uppgifter. v3–v4: jämförelse mot bokens sidor. v5: komprimerad från 57 kort / 54 PDF-sidor till 33 kort / 26 sidor.

## Vad det är

Studiesida inför provet om **klimat och energi** (naturkunskap 1b, kapitel 3), för Sarah. Samma utseende och Läs/Förhör-upplägg som statsskick-sidan: E-svar öppet, högre nivå utfällbart, minnesknep, trafikljus och förhörskort.

Sidan: `sarah/klimat-energi/studiematerial/index.html` (fristående HTML, `layout: null`). Provsidan med kortet: `sarah/klimat-energi/index.md`. PDF: `klimat-och-energi.pdf` bredvid sidan.

Sarah går i ES26ESM: prov måndag 7/12 kl. 9.50–11.05, sal 219 (ES26BIF har fredag 4/12). Läraren skriver att uppgifterna som gjorts på lektionstid är till nytta under provet.

## Underlag (finns inte i repot)

Repot är publikt, så originalfilerna ligger inte här. De var:

- Lärarens lista "Att kunna inför provet ht-26: Klimat och energi" (punkt 1–8 och "mer än godkänt").
- Sarahs uppgift **Energikällor** (boken s. 87–94): hon valde **vindkraft** och **fossila bränslen**. Nio frågor: förnybar/fossilfri, hur fungerar, energiomvandling, fördelar/nackdelar, andel av Sveriges el, miljöpåverkan, lagring och leveranssäkerhet, resurser och återvinning, framtid.
- Sarahs inlämning **Klimatförändringar** (boken s. 64–81, frågorna 1–14 på s. 276, plus avslutande delen A, B, FN och C).
- **Bokens sidor 64–80 och 87–93** (foton) har jämförts med texten. Bokens exempel och siffror är inbyggda och markerade "boken" eller "Exempel i boken". **Saknas:** s. 81–86 och 94 samt frågorna på s. 276. Rubrikerna på inlämningens fråga 1–14 är därför fortfarande gjorda utifrån Sarahs svar.
- Rättningar efter bokens text: utan växthuseffekten ca **35 grader** kallare (inte −18/+15), 2024 var **1,6 °C** över förindustriell tid, metan fångar cirka **30 gånger** mer värme **per molekyl**, haven har tagit upp ca **en fjärdedel** av koldioxiden, solen ger jorden lika mycket energi på **två timmar** som vi använder på ett år, Arktis värms **mer än dubbelt så fort**, Sverige var **+2,2 °C** 2024, Island är enda landet med helt förnybar el, fråga 9 gäller **tippningspunkter**. Sarahs svar på fråga 1 (växthuset) stämmer med boken. Nytt kort om IPCC:s tre scenarier.
- Lärarens filmklipp är länkade i en utfällbar ruta i början (Sliplay kräver skolinloggning).

## Struktur (version 5)

| Del | id | Innehåll | Kort |
|---|---|---|---|
| 1 Växthuseffekten | `#del1` | punkt 1–2, inl. 1–4, 7–8, 10, 13 | växthuset/atmosfären, naturlig–förstärkt, gaserna, varför, väder–klimat, polerna och albedo |
| 2 Konsekvenser | `#del2` | punkt 3, inl. 5, 9, 11, 12 | natur (med korallblekning), människor, Sverige, tippningspunkter, IPCC-scenarier |
| 3 Åtgärder | `#del3` | punkt 4, inl. 6, A, B, FN | minska, anpassa, världen (Paris, globala målen), du själv |
| 4 Energi: grunden | `#del4` | punkt 5–6, inl. C | energiomvandling, förnybar, fossil, varför byta räcker inte |
| 5 Energikällorna | `#del5` | punkt 7 | tabell + fossila bränslen (olja, kol, gas i ett kort), kärnkraft, vatten, sol, bio, geotermi |
| 6 Din fördjupning | `#del6` | punkt 8, Sarahs uppgift | 9 frågor i 5 kort (vind mot fossilt sida vid sida) + jämförelse |
| 7 Högre betyg | `#del7` | mer än godkänt, inl. 14 | hela kedjan, hur man utvecklar ett svar |
| 8 Begrepp | `#del8` | – | 38 ord, `b-<ord>` |
| Kvällen före | `#kvallen` | – | – |

Korten numreras automatiskt (K1–K33).

### Hur komprimeringen gick till

Version 4 hade mycket dubblering: inlämningens 18 kort upprepade del 1–3, vindkraft och olja/kol/gas fanns både i del 5 och del 6, och del 8 upprepade del 3–4. I version 5:

- **Inlämningen är inbakad i ämneskorten.** Rubriken anger vilken fråga kortet täcker (”inl. 4 och 10”), och rutan ”Från din inlämning” (i högre nivå) säger vad Sarah skrev rätt och vad som kan bli bättre.
- **Fördjupningens 9 frågor** står i 5 kort, parvis (2–3, 4+6, 5+7, 8–9), med rutan ”Från din uppgift om energikällor”.
- Vindkraft finns bara i del 6. Olja, kol och naturgas är ett kort i del 5 som pekar till del 6.
- ”Varför är klimatfrågan svår” ingår i kortet om världen, ”Varför räcker det inte att byta” i del 4 (med inl. C).
- Högre nivå har högst 4 steg per kort. Begreppen är 38 i stället för 54 (bort: sådant som bara upprepar ett kort, t.ex. atmosfär, extremväder, fjärrvärme).
- Utskriften: delarna flyter ihop (ingen ny sida per del), korten får delas mellan sidor, och begreppen skrivs i tre kolumner. Start-sidans instruktioner och vägkarta skrivs inte ut.
- Lamporna sparas under en ny nyckel (`klimat-energi-lampor-v2`) eftersom korten har nya nummer.

## Pedagogiska val

1. Fällorna är utpekade: fossilfri är inte samma sak som förnybar (kärnkraft), förnybar är inte alltid utan miljöpåverkan, el och vätgas är energibärare, väder och klimat.
2. Varje kort har ett minnesknep: filten, hunden och hundägaren (bokens bild), roddbåten (tippningspunkter), badkaret (minska/anpassa), IS–HAV–ARTER, MAT–VATTEN–HEM–HÄLSA, SPARA–BYT–SKYDDA, Klyv–Koka–Kör.
3. Bokens kunskapsmål (s. 64) står överst på sidan.
4. Rättelserna av Sarahs svar är vänliga och konkreta, och det som var rätt sägs också.

## Siffror (från boken där det står ”boken”)

- Utan växthuseffekten ca 35 grader kallare. Koldioxid: ca 280 ppm förr, över 420 ppm nu. 2024: +1,6 °C globalt, +2,2 °C i Sverige.
- Metan ca 30 gånger mer per molekyl. Haven har tagit upp ca en fjärdedel av koldioxiden. Avskogning drygt 10 % av utsläppen.
- Sveriges el: ca 40 % vatten, 30 % kärnkraft, 20 % vind, 2 % sol, 1–2 % fossilt (avrundat). Biobränslen ca en fjärdedel av energitillförseln.
- Parisavtalet 2015: under 2, helst 1,5 grader. Sverige nettonoll 2045. UNEP: dagens beslut ger ca 3 grader. Svensk konsumtion ca 8 ton CO₂ per person, 4 ton 2030 och 1 ton 2050 för 1,5 grader.

## Design och teknik

Samma CSS och skript som statsskick-sidan, kopierade in i den fristående filen. Skillnader: delarnas accenter (`#del1`–`#del8`), lagringsnyckeln `klimat-energi-lampor-v2` och urvalen i förhöret (`vaxthus`, `konsek`, `atgard`, `energi`, `kallor`, `fordj`, `hog`, `begrepp`).

- `article.item[data-card][data-group]` är ett kort. `[data-back]` markerar det som visas på kortets baksida i förhöret.
- Texterna finns bara i HTML-filen. Ändra där, bygg sedan om PDF:en.

## PDF

```
node _verktyg/sida-till-pdf/render.js sarah/klimat-energi/studiematerial/index.html sarah/klimat-energi/studiematerial/klimat-och-energi.pdf
```

26 sidor. "Kvällen före" ryms på en sida och börjar alltid på ny sida. En extra `<style>` med `@media print` efter mallens CSS gör utskriften tät (se "Hur komprimeringen gick till"). Efter ändringar i texten: kontrollera att kvällen före fortfarande ryms på en sida och att inga kortnummer eller delrubriker hamnar ensamma längst ner på en sida.
