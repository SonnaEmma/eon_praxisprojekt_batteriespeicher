# Batteriespeicher und Day-Ahead-Preise

**Praxisprojekt Data Science (MW341) · Hochschule für Wirtschaft und Gesellschaft Ludwigshafen × E.ON Energy Markets · WS 2026/27**

> Wie beeinflussen Ausbau und Nutzung von Batteriespeichern die Höhe und Struktur der deutschen Day-Ahead-Strompreise?

Historische, datengetriebene Analyse des deutschen Day-Ahead-Markts (DE-LU) für **2021–2025** als Grundlage für die
Weiterentwicklung der **hourly Price Forward Curve (hPFC)** von E.ON Energy Markets.

---

## Ergebnisse auf einen Blick

| | Befund |
|---|---|
| **Speicherausbau** | Kapazität von 2,4 auf 25,6 GWh verzehnfacht – 2025 aber nur rund 2 % eines Tagesverbrauchs (Großspeicher > 1 MW: 0,3 %). |
| **Preisform** | Das Tagesprofil ist deutlich steiler geworden. Treiber ist das **Mittagstal** (PV-Ausbau): Mittag/Nacht 1,12 → 0,71, Abend/Nacht stabil bei ≈ 1,4. |
| **Peak-Spread** | Der klassische Peak–Offpeak-Spread (8–20 Uhr) ist gekippt: +16 €/MWh (2021) → −15 €/MWh (2025). |
| **Negative Preise** | Stunden mit Preis ≤ 0: 75 (2022) → 654 (2025). Bei gleicher Residuallast seit 2023 nicht häufiger – es gibt mehr Stunden mit sehr niedriger Residuallast. |
| **Hypothesen H1–H7** | **Keine gestützt.** Der Speicherbestand ist praktisch identisch mit dem Zeittrend (Spearman ρ = 1,00); mit Zeitkontrolle verschwinden alle Effekte. |
| **Prognosetest 2025** | Ein Modell nur mit Residuallast prognostiziert 2025 am besten; jede Speichervariable verschlechtert die Prognose. |

**Fazit:** Ein Batterieeffekt auf die Preisstruktur ist mit öffentlichen Daten weder nachweisbar noch auszuschließen.
Für die hPFC empfiehlt sich ein Profil auf Basis der Residuallast; Speicher sollten als physikalisches Szenario
abgebildet werden, nicht als statistischer Koeffizient.

---

## Projektstruktur

```
eon_praxisprojekt/
├── notebooks/                      Analyse nach CRISP-DM (in dieser Reihenfolge ausführen)
│   ├── 01_data_understanding.ipynb   Rohdaten beschreiben, Qualität prüfen, Datenbeschaffung
│   ├── 02_data_preparation.ipynb     Bereinigen, Speicherbestand je Tag, Zusammenführen, Kennzahlen
│   ├── 03_modeling.ipynb             Korrelationen, Hypothesen H1–H7, Regressionen, Robustheit
│   ├── 04_evaluation.ipynb           Urteil, Mehrfachtests, Out-of-sample-Test, hPFC, Export Power BI
│   └── README.md                     Details zu den Notebooks
├── raw_data/                       Rohdaten MaStR und Preise (MaStR nicht im Repository, siehe unten)
├── data/processed/                 Ergebnisse von 02/03 (werden erzeugt, nicht im Repository)
├── powerbi/                        Power-BI-Dashboard, Anleitung und Farbdesign
│   ├── Batteriespeicher_Dashboard.pbix
│   ├── ANLEITUNG_DASHBOARD.md
│   └── *.csv                         Daten für das Dashboard (werden von 04 erzeugt)
├── stromerzeugung_stuendlich_2021_2025.csv       SMARD: PV, Wind (stündlich)
├── Realisierter_Stromverbrauch_2021_2026_Stunde.csv  SMARD: Netzlast, Residuallast (stündlich)
├── requirements.txt
└── .vscode/                        Einstellungen für VS Code
```

## Datenquellen

| Quelle | Inhalt | Auflösung | Datei |
|---|---|---|---|
| [Marktstammdatenregister](https://www.marktstammdatenregister.de) (Bundesnetzagentur) | Batteriespeicher: Leistung je Einheit, Kapazität je Anlage, Inbetriebnahme, Stilllegung | je Einheit | `raw_data/batterie_*_raw.parquet` |
| [Energy-Charts](https://www.energy-charts.info) (Fraunhofer ISE) | Day-Ahead-Preis DE-LU | 1 h, ab 01.10.2025 15 min | `raw_data/prices_raw.parquet` |
| [SMARD](https://www.smard.de) (Bundesnetzagentur) | Erzeugung PV, Wind on-/offshore | 1 h | `stromerzeugung_stuendlich_2021_2025.csv` |
| [SMARD](https://www.smard.de) (Bundesnetzagentur) | Netzlast, Pumpspeicher, Residuallast | 1 h | `Realisierter_Stromverbrauch_2021_2026_Stunde.csv` |

## Einrichtung

Voraussetzung: Python 3.14, VS Code mit den Erweiterungen **Python** und **Jupyter**.

```bash
# Virtuelle Umgebung anlegen und aktivieren (Git Bash)
python -m venv venv
source venv/Scripts/activate        # PowerShell: venv\Scripts\activate

# Pakete installieren
pip install -r requirements.txt
```

In VS Code den Ordner `eon_praxisprojekt` öffnen und in jedem Notebook oben rechts den Kernel **venv** wählen.

### MaStR-Rohdaten beschaffen

Die beiden MaStR-Dateien sind zu groß für GitHub und deshalb nicht im Repository. So entstehen sie neu:

1. In `notebooks/01_data_understanding.ipynb`, Abschnitt *Datenbeschaffung*, `NEU_LADEN = True` setzen.
2. Die Zelle ausführen. Sie lädt mit `open-mastr` **nur** die Tabellen `EinheitenStromSpeicher` und
   `AnlagenStromSpeicher` (nicht den ganzen MaStR-Gesamtexport) und speichert nur die verwendeten Spalten nach `raw_data/`.
3. Danach `NEU_LADEN = False` zurücksetzen.

Das MaStR wird täglich aktualisiert; ein neuer Download kann deshalb leicht andere Zahlen ergeben (Nachmeldungen).
Die Ergebnisse in diesem Repository beruhen auf dem Stand vom **18.10.2026**.

## Ausführen

Die Notebooks in der Reihenfolge **01 → 02 → 03 → 04** jeweils mit **Restart → Run All** ausführen
(zusammen unter einer Minute). Jeder Schritt prüft seine Ergebnisse mit `assert`, sodass Fehler sofort auffallen.

| Notebook | liest | schreibt |
|---|---|---|
| 01 | Rohdaten | – |
| 02 | Rohdaten | `data/processed/*.parquet` |
| 03 | `data/processed/` | `data/processed/modell_ergebnisse.csv`, `obergrenze.csv` |
| 04 | `data/processed/` | `powerbi/*.csv` |

## Power-BI-Dashboard

`powerbi/Batteriespeicher_Dashboard.pbix` öffnen und auf **Aktualisieren** klicken, nachdem 04 gelaufen ist.
Sechs Seiten: Speicherausbau · Price Shapes · Spreads · Negative Preise · Treiber · Ergebnisse.
Aufbau, Measures und Kontrollwerte: [`powerbi/ANLEITUNG_DASHBOARD.md`](powerbi/ANLEITUNG_DASHBOARD.md).

## Methodik in Kürze

- **Relative Preise:** Stundenpreis ÷ Tagesmittel, damit das Preisniveau (Gas, CO₂, Krisenjahr 2022) die Struktur nicht überdeckt.
- **Vergleich bei gleicher Residuallast:** Die Residuallast (Last − PV − Wind) ist der wichtigste Preistreiber und wird in jedem Modell kontrolliert.
- **Spezifikationsleiter:** von naiv (S1) bis streng (S3 Zeittrend, S4 Jahres-Dummies); OLS mit HAC-Standardfehlern, Logit (Preise ≤ 0), Quantilsregression (tiefste Mittagspreise).
- **Regelbasiertes Urteil:** vorab festgelegte Regel mit Holm-Korrektur für 24 Tests; alle Zahlen im Fazit stammen aus einer zentralen Ergebnistabelle.
- **Robustheit:** ohne 2022, Monatsdifferenzen, alternative Messgrößen, Spearman-Korrelationen, physikalische Obergrenze, Out-of-sample-Test 2025.

## Grenzen

Keine Einsatzdaten der Speicher (nur installierte Kapazität) · Speicherausbau kollinear mit der Zeit · rund 85 % der
Kapazität sind Heimspeicher · Gas-/CO₂-Preise und Importe nicht berücksichtigt · Beobachtungsdaten, keine Kausalität.
Details in `04_evaluation.ipynb`, Abschnitt *Grenzen der Analyse*.

## Team

[Namen des Teams] · Betreuung: Prof. Dr. Maximilian Coblenz (HWG-LU) · Projektpartner: Dr. Fabian Kächele, Retail Portfolio Modelling, E.ON Energy Markets
