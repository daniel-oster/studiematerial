# Projektanteckningar: Olika sidor av språket (Svenska)

Det här syns inte på sidan. Det är en överlämning till den som bygger vidare.

Version 2, 2026-12-02. Kortad från 19 till 8 PDF-sidor.

## Vad det är

Studiesida till lärarens instuderingsfrågor 1–13 "Olika sidor av språket" (ht 26). Samma utseende och Läs/Förhör-upplägg som `sarah/statsskick/studiematerial/`: E-svar öppet, högre nivå utfällbart, minnesknep, trafikljus och förhörskort.

Sidan: `sarah/sprak/studiematerial/index.html` (fristående HTML, `layout: null`). Provsidan med kortet: `sarah/sprak/index.md`. PDF: `olika-sidor-av-spraket.pdf`.

## Underlag (finns inte i repot)

Lärarens frågedokument (frågorna 1–13). Sarahs egna svar på fråga 1–9 fanns i dokumentet och användes som utgångspunkt, men de är inte kopierade hit eftersom repot är publikt. Läroboken har inte funnits tillgänglig: definitionerna är allmänna och sidan uppmanar Sarah att kolla mot bokens formuleringar.

## Struktur

| Del | id | Frågor | Kort |
|---|---|---|---|
| 1 Du och andra | `#del1` | 1–2 | F1–F2 |
| 2 Dialekter | `#del2` | 3–5 | F3–F5 |
| 3 Grupper | `#del3` | 6–9 | F6–F9 |
| 4 Situation och nutid | `#del4` | 10–13 | F10–F13 |
| 5 Begrepp | `#begrepp` | 8 ord som inte har en egen fråga | `b-<ord>` |
| Kvällen före | `#kvallen` | – | – |

Fråga 4, 5 och 13 är åsiktsfrågor: E-svaret är ett kort exempelsvar, och svarsmallen står en gång i Kvällen före.

## Version 2: vad som kortades

- Högre nivå har högst 2–3 steg per fråga, utan korshänvisningar.
- Rutorna per fråga är borttagna utom där de rättar fel (nu inne i högre nivå).
- Begreppen som redan är egna frågor (idiolekt, sociolekt, slang, prestige …) är borttagna ur ordlistan.
- Kvällen före har 8 knep i stället för 13.
- Utskrift: delarna börjar inte på ny sida (bara Kvällen före), en rubrik hålls ihop med första kortet, kort delas inte, och texten är något mindre.

## Rättelser av vanliga fel i Sarahs svar (i "Tre saker att vara noga med" m.fl.)

- "dialektjustering" → dialektutjämning
- regional dialekt och regionalt standardspråk blandas ihop
- nya sätt att prata bland unga kallades "nya dialekter", men är sociolekter/kronolekter
- "kvinnor ska prata mindre" → förväntningar, inte faktum

## Bygg

Sidan genererades från statsskick-sidans CSS och skript med ett engångsskript (inte incheckat). Texterna finns bara i HTML-filen. PDF:

```
node _verktyg/sida-till-pdf/render.js sarah/sprak/studiematerial/index.html sarah/sprak/studiematerial/olika-sidor-av-spraket.pdf
```

## Kvar att göra

- Jämför definitionerna (särskilt regionalt/neutralt standardspråk, sociolekt, etnolekt) med lärobokens.
- Provdatum saknas i `index.md`.
