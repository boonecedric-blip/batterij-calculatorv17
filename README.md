# Hivolta Batterij Calculator

Een React-applicatie voor het berekenen van de financiële voordelen van batterijopslag in combinatie met zonnepanelen voor de Belgische energiemarkt.

## Functionaliteiten

### Drie Scenario's

1. **Scenario 1: Huidige Situatie** - Alleen PV-panelen met vaste tarieven
2. **Scenario 2: Domme Batterij** - Batterij met vaste afname/injectie tarieven
3. **Scenario 3: Slimme Batterij** - Batterij met dynamische Belpex marktprijzen

### Slimme Batterij Logica

De slimme batterij implementeert een vooruitkijkend algoritme:

- **Laden**: Laadt van PV-overschot (injectie)
- **Ontladen**: Levert energie voor verbruik (afname)
- **Curtailment**: Stopt injectie bij negatieve marktprijzen
- **Arbitrage**: Verkoopt energie uit batterij bij hoge prijzen

### Jaarlijkse Indexatie

De calculator ondersteunt jaarlijkse indexatie van tarieven:
- Standaard: 3% per jaar
- Toegepast op alle tarieven en besparingen
- **Terugverdientijd wordt berekend met cumulatieve geïndexeerde besparingen**

### Terugverdientijd Berekening

De terugverdientijd houdt rekening met stijgende besparingen door indexatie:

```
Jaar 1: €1,200 besparing → Cumulatief: €1,200
Jaar 2: €1,236 besparing (+3%) → Cumulatief: €2,436
Jaar 3: €1,273 besparing (+3%) → Cumulatief: €3,709
...
```

Dit resulteert in een **kortere** terugverdientijd dan zonder indexatie.

### Zelfconsumptie Berekening

- Scenario 1 & 2: (PV - Injectie) / PV × 100%
- Scenario 3: (PV - (Injectie - Arbitrage)) / PV × 100%

### Data Input

- Fluvius CSV-exports (kwartierwaarden)
- Ondersteunt "Actief" en "Dag/Nacht" register formaten
- Data extrapolatie voor incomplete jaren

## Installatie

```bash
npm install
npm start
npm run build
```

## Versie

v19 - Februari 2026
- Fix: Terugverdientijd berekening met cumulatieve indexatie
- Fix: Zelfconsumptie berekening (excl. arbitrage)
- Jaarlijkse indexatie (3% standaard)
