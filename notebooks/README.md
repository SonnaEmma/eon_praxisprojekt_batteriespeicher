# Notebooks – Batteriespeicher & Day-Ahead-Preise

Reihenfolge (CRISP-DM). Jedes Notebook läuft mit **Restart → Run All** von oben nach unten.

| Notebook | Inhalt | liest | schreibt |
|---|---|---|---|
| `01_data_understanding` | Rohdaten beschreiben, Qualität prüfen, Maßnahmenliste | `raw_data/`, SMARD-CSVs | – |
| `02_data_preparation` | Bereinigen, Speicherbestand je Tag, Zusammenführen, Kennzahlen | `raw_data/`, SMARD-CSVs | `data/processed/*.parquet` |
| `03_modeling` | Korrelationen, Hypothesen H1–H7, Regressionen (S1–S6), Robustheit, Obergrenze | `data/processed/` | `modell_ergebnisse.csv`, `obergrenze.csv` |
| `04_evaluation` | Urteil je Hypothese, Mehrfachtests, Plausibilität, Out-of-sample-Test, hPFC-Befunde, Fazit, Export für Power BI | `data/processed/` | `powerbi/*.csv` (Anleitung: `powerbi/ANLEITUNG_DASHBOARD.md`) |

Laufzeit insgesamt unter einer Minute (02 braucht ~15 s für 2,8 Mio. MaStR-Einheiten).

## Einmalig installieren (im aktivierten venv)

```bash
pip install pandas pyarrow numpy matplotlib seaborn statsmodels holidays ipykernel
```

## Was gegenüber den alten Notebooks geändert wurde

- **Eine** Pipeline statt `01_data_exploration(1/2/4/final/final_v2)`, `Final_version`, `Untitled`, `data_modelling*`
- Speicherbestand berücksichtigt jetzt auch **vorübergehende Stilllegungen** und wird gegen eine Stichtagszählung geprüft
- Fehlende Speicherkapazität (48 Einheiten) wird über die typische Speicherdauer geschätzt statt ignoriert
- **Feiertage** zusätzlich zum Wochenende (`arbeitsfrei`)
- Alle Modelle laufen über eine Funktion in **eine Ergebnistabelle** → der Fehler aus Zelle 24
  (`formeln` statt `formeln_zt`) und abgetippte Zahlen im Fazit sind nicht mehr möglich
- Hypothesen-Urteil wird **regelbasiert** aus der Tabelle abgeleitet, inkl. Holm-Korrektur für Mehrfachtests
- Neu: **Pearson vs. Spearman** (01: Preis und Treiber; 03: Korrelationsmatrix, partielle Spearman-Korrelation,
  Spearman-Trendtest), **Interaktionstest** (reagiert der Preis schwächer auf die Residuallast?), **negative Preise**
  (Logit-Modell) und **tiefste Mittagspreise** (Quantilsregression), **Out-of-sample-Test** 2025 (04)
- Neu: alternative Messgrößen (Spread in €/MWh mit Preisniveau-Kontrolle, Abend/Nacht), Monatsdifferenzen-Modell
  (aus `Final_version`), Plausibilitätsvergleich Statistik vs. physikalische Obergrenze
- Entfernt: Korrelationen ohne Kontrollen, Jahresaggregate mit n = 5, doppelte Zellen, Exporte als CSV + Parquet,
  `is_peak` (wurde nicht genutzt)

Die alten Notebooks liegen unverändert in `archive/`.
