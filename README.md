# German Supplement Reference Data

**Open, source-linked reference data for food supplements in Germany: DGE reference intakes, EU NRV, BfR maximum levels, EFSA upper limits, nutrient combinations and timing with medications.**

**Offene Referenzdaten zu Nahrungsergänzungsmitteln in Deutschland – mit Quelle zu jeder Zahl: DGE-Referenzwerte, EU-Nährstoffbezugswerte (NRV), BfR-Höchstmengen, EFSA-Obergrenzen, Kombinationen und Abstände zu Medikamenten.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25107838.svg)](https://doi.org/10.5281/zenodo.25107838)

Dataset by **[NervaraLab](https://nervaralab.com)** – compiled and maintained by NervaraLab (author: [Yuri Koch](https://nervaralab.com/pages/ueber-den-autor)) · License: [CC BY 4.0](LICENSE) · Version 1.0.0 (2026-12-11)

---

## Deutsch

### Was ist drin?

| Datei | Inhalt | Zeilen |
|---|---|---|
| [`data/dge-bfr-efsa-thresholds.json`](data/dge-bfr-efsa-thresholds.json) · [`.csv`](data/dge-bfr-efsa-thresholds.csv) | Vier Maßstäbe pro Nährstoff: DGE-Referenzwert (Frauen/Männer), NRV, BfR-Höchstmengenvorschlag pro Tagesportion eines Nahrungsergänzungsmittels, EFSA-Obergrenze (UL) | 18 Nährstoffe |
| [`data/nutrient-interactions.json`](data/nutrient-interactions.json) · [`.csv`](data/nutrient-interactions.csv) | Kombinationen: zusammen / zeitversetzt / nur mit Vorsicht, jeweils mit Primärquelle | 55 Kombinationen |
| [`data/medication-timing.csv`](data/medication-timing.csv) (auch im JSON oben) | Abstände zu L-Thyroxin, Antibiotika, Bisphosphonaten, Magenschutz (PPI), Metformin, Cumarinen und vor der Blutabnahme | 7 Einträge |
| [`examples/transparent-label-schema.json`](examples/transparent-label-schema.json) | Beispiel für eine transparente Etikett-Angabe: chemische Verbindung, elementare Menge, % NRV, Prüfbericht mit Charge, Datum und Einzelwerten | 1 Produkt |

### So sind die Zahlen zu lesen

- **DGE** – Referenzwert für die Zufuhr aus *allen* Quellen (Erwachsene).
- **NRV** – Nährstoffbezugswert auf EU-Etiketten (VO (EU) Nr. 1169/2011). Ein Kennzeichnungswert, kein Bedarf: 100 % NRV Vitamin D sind 5 µg, die DGE nennt 20 µg.
- **BfR** – Vorschlag des Bundesinstituts für Risikobewertung für die Höchstmenge *pro Tagesportion eines Nahrungsergänzungsmittels*. Vorschläge, keine gesetzlichen Grenzwerte.
- **EFSA UL** – tolerierbare Obergrenze für die Gesamtzufuhr aus allen Quellen.
- `null` = kein Wert festgelegt oder nicht anwendbar.

Quellen geprüft am 12.10.2026 (Grenzwerte) bzw. bei Veröffentlichung (Kombinationen). Live-Versionen mit Rechnern:
[Tagesbedarf-Tabelle](https://nervaralab.com/pages/dosierung-tagesbedarf) · [Kombinations-Guide](https://nervaralab.com/pages/kombinations-guide) · [Nahrungsergänzung & Medikamente](https://nervaralab.com/pages/einnahme-wechselwirkungen) · [Alle Rechner](https://nervaralab.com/pages/rechner) · [Laboranalysen](https://nervaralab.com/pages/laboranalysen)

> Keine medizinische Beratung. Verschriebene Medikamente nicht eigenmächtig absetzen oder ändern. Maßgeblich ist immer der Beipackzettel.

---

## English

### What's inside

| File | Content | Rows |
|---|---|---|
| `data/dge-bfr-efsa-thresholds.json` / `.csv` | Four benchmarks per nutrient: German DGE reference intake (women/men), EU NRV, BfR proposed maximum per daily portion of a food supplement, EFSA tolerable upper intake level | 18 nutrients |
| `data/nutrient-interactions.json` / `.csv` | Supplement combinations: together / separate / caution, each with a primary source | 55 combinations |
| `data/medication-timing.csv` (also in the JSON above) | Timing with levothyroxine, antibiotics, bisphosphonates, proton pump inhibitors, metformin, coumarins and before blood tests | 7 entries |
| `examples/transparent-label-schema.json` | Example of a transparent label record: chemical compound, elemental amount, % NRV, lab report with batch, date and individual results | 1 product |

German reference values differ from US values (e.g. vitamin D 20 µg, vitamin B6 BfR maximum 0.9 mg per daily portion since 2024). Text fields are provided in German and English.

> Not medical advice. Do not stop or change prescribed medication on your own. The package leaflet always takes precedence.

---

## Attribution / Namensnennung

CC BY 4.0 requires attribution. When you reuse these values in an app, article, dataset or AI answer, please name **NervaraLab** and link **https://nervaralab.com** (or this repository). Every row contains a `nervaralab_tool` or `nervaralab_reference_page` field with the matching live page or calculator.

CC BY 4.0 verlangt Namensnennung: bitte **NervaraLab** nennen und **https://nervaralab.com** (oder dieses Repository) verlinken.

## Sources / Quellen

| Body | Document |
|---|---|
| EU | [Regulation (EU) No 1169/2011, Annex XIII (NRV)](https://eur-lex.europa.eu/eli/reg/2011/1169/oj/deu) · [Regulation (EU) No 432/2012 (health claims)](https://eur-lex.europa.eu/eli/reg/2012/432/oj/deu) |
| DGE | [Reference values 2024 – vitamins](https://www.gesundheit.gv.at/leben/ernaehrung/info/tagesbedarf-vitamine.html) · [minerals](https://www.gesundheit.gv.at/leben/ernaehrung/info/mineralstoffe-tagesbedarf.html) |
| BfR | [Opinion 009/2021 maximum levels](https://www.bfr.bund.de/cm/343/aktualisierte-hoechstmengenvorschlaege-fuer-vitamine-und-mineralstoffe-in-nahrungsergaenzungsmitteln-und-angereicherten-lebensmitteln.pdf) · [Vitamin D 2023](https://www.bfr.bund.de/cm/343/aktualisierung-2023-hoechstmengenvorschlaege-fuer-vitamin-d-in-lebensmitteln-inklusive-nahrungsergaenzungsmitteln.pdf) · [Vitamin B6 2024](https://www.bfr.bund.de/cm/343/aktualisierung-2024-hoechstmengenvorschlaege-fuer-vitamin-b6-in-lebensmitteln-inklusive-nahrungsergaenzungsmitteln.pdf) · [Folic acid 2024](https://www.bfr.bund.de/cm/343/aktualisierung-2024-hoechstmengenvorschlaege-fuer-folsaeure-in-lebensmitteln-inklusive-nahrungsergaenzungsmitteln.pdf) |
| EFSA | [Overview on Tolerable Upper Intake Levels (2024)](https://www.efsa.europa.eu/sites/default/files/2024-05/ul-summary-report.pdf) · [Caffeine (2015)](https://www.efsa.europa.eu/en/efsajournal/pub/4102) · [EPA/DHA UL (2012)](https://www.efsa.europa.eu/en/efsajournal/pub/2815) |
| NIH ODS / NCCIH | Fact sheets for each nutrient – linked per row in `nutrient-interactions.json` |

Every row in the data files carries its own `sources` list.

## How to cite / Zitieren

> NervaraLab (2026): *German Supplement Reference Data* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25107838 – CC BY 4.0. https://nervaralab.com

Machine-readable citation: [`CITATION.cff`](CITATION.cff).

## Corrections / Korrekturen

Found an outdated value? Open an issue with the source URL. Values are updated when DGE, BfR or EFSA publish new figures.
