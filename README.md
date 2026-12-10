# Trialscreening MDO Pancreas (bèta)

Webapp om tijdens het MDO Pancreas snel te zien voor welke lopende DPCG-studies een patiënt in aanmerking komt.

**Status:** bèta, in ontwikkeling. De uitkomst is een hulpmiddel en vervangt het studieprotocol niet. Controleer geschiktheid altijd met het protocol en de studiecoördinator.

## Wat de app doet
- Je vult diagnose, stadium, route, behandelfase en kerncriteria in. Onbekend laten mag.
- Elke studie komt in *passend*, *passend onder voorbehoud*, *nog checken* of *niet geschikt*.
- Er gaan geen gegevens naar een server. Alles draait in de browser. Alleen het gekozen centrum wordt lokaal in de browser onthouden.

## Bronnen
- Studies en criteria: [DPCG.nl, lopende studies](https://dpcg.nl/studies/lopende-studies/). PREOPANC-6 komt uit de DPCG-nieuwsbrief van juni 2026.
- Alleen lopende DPCG-studies, zonder basisregistraties (PACAP, PROMISE-P, PancreasParel).

## Studies bijwerken
De studies staan in `index.html` in de lijst `const S=[ ... ]`. Per studie:
- `n`: naam
- `d`: type (`rct`, `int`, `diag`, `obs` of `reg`)
- `sites`: deelnemende centra
- `st`: status en label
- `c`: criteria, als regel en controle
- `m`: punten om handmatig te checken
- `src`: bron

Werkwijze:
1. Maak een branch en pas de studie aan.
2. Open een pull request en laat een tweede persoon de criteria inhoudelijk controleren.
3. Merge naar `main`. GitHub Pages zet de nieuwe versie binnen een paar minuten online.
4. Noteer de wijziging in `CHANGELOG.md`.

## Contact
drs. J.Q.M. (Janis) Königs, arts-onderzoeker HPB-chirurgie, Erasmus MC: j.konigs@erasmusmc.nl
Promotor: prof. dr. B. (Bas) Groot Koerkamp, Erasmus MC

Gemaakt met Claude.
