# Power-BI-Dashboard: Batteriespeicher und Day-Ahead-Preise

Die Daten erzeugt **Abschnitt 8 von `notebooks/04_evaluation.ipynb`**. Ändern sich die Daten: 02 → 03 → 04 ausführen,
dann in Power BI auf **Aktualisieren** klicken.

Das Dashboard folgt den Punkten aus dem Projektauftrag („Nutzen für die hPFC“): Speicherparameter, stündliche Price
Shapes, Peak-/Off-Peak-Spreads, negative Preise, Interaktionen mit PV, Wind und Last sowie die Ergebnisse.

---

## 1. Daten importieren

1. **Start → Daten abrufen → Text/CSV** und nacheinander alle acht Dateien aus diesem Ordner laden.
2. Im Vorschaufenster prüfen: **Dateiursprung 65001: Unicode (UTF-8)**, **Trennzeichen: Semikolon**. Dann **Laden**.
3. **Kontrolle der Zahlen:** In `fakt_stunde` muss `Preis_EUR_MWh` in der ersten Zeile **50,87** sein (nicht 5087).
   Falls falsch: *Datei → Optionen → Aktuelle Datei → Regionale Einstellungen → Gebietsschema für den Import:
   Deutsch (Deutschland)*, dann die Tabellen aktualisieren.
4. Datentypen in **Power Query** (Daten transformieren) prüfen:
   - `Datum` in allen Tabellen: **Datum**
   - `Zeitstempel` in `fakt_stunde`: **Datum/Uhrzeit**
   - `Spread_rel`, `Mittag_rel`, `Abend_rel`, `Preis_rel` u. a.: **Dezimalzahl** (leere Zellen sind gewollt: Tage mit
     Tagesmittel ≤ 10 €/MWh)

## 2. Datenmodell

**Modellansicht → Beziehungen** (Power BI schlägt sie meist selbst vor, bitte prüfen):

| Von (1) | Nach (*) | Richtung |
|---|---|---|
| `dim_datum[Datum]` | `fakt_stunde[Datum]` | einfach |
| `dim_datum[Datum]` | `fakt_tag[Datum]` | einfach (Power BI schlägt evtl. 1:1 vor → auf **1:n**, einfache Richtung stellen) |
| `dim_stunde[Stunde]` | `fakt_stunde[Stunde]` | einfach |

Die vier Ergebnistabellen (`modell_ergebnisse`, `hypothesen_urteil`, `prognose_vergleich`, `profil_backtest`) bleiben
**ohne Beziehung**.

Weitere Einstellungen:
- `dim_datum` → **Als Datumstabelle markieren** (Spalte `Datum`).
- **Sortieren nach Spalte** (Spalte markieren → Spaltentools):
  `Monatsname` nach `Monat` · `Wochentag` nach `Wochentag_Nr` · `Jahreszeit` nach `Jahreszeit_Nr` ·
  `Residuallast_Band` nach `Residuallast_Band_Nr` · `prognose_vergleich[Modell]` nach `Modell_Nr`.
- `Jahr`, `Stunde`, `Monat` u. Ä.: **Zusammenfassung: Nicht zusammenfassen** (sonst summiert Power BI die Jahreszahlen).
- Farben: **Ansicht → Designs → Nach Designs suchen → `eon_praxisprojekt_theme.json`** (gleiche Farben wie die Präsentation).

## 3. Measures

Neue leere Tabelle anlegen (*Start → Daten eingeben → Name „Kennzahlen“ → Laden*) und dort diese Measures erstellen
(*Neues Measure*):

```DAX
Ø Preis = AVERAGE ( fakt_stunde[Preis_EUR_MWh] )

Median Preis relativ = MEDIAN ( fakt_stunde[Preis_rel] )
P10 Preis relativ = PERCENTILE.INC ( fakt_stunde[Preis_rel], 0.10 )
P90 Preis relativ = PERCENTILE.INC ( fakt_stunde[Preis_rel], 0.90 )

Stunden ≤ 0 = SUM ( fakt_stunde[Preis_null_oder_neg] )
Anteil ≤ 0 = DIVIDE ( [Stunden ≤ 0], COUNTROWS ( fakt_stunde ) )            -- Format: Prozent

Ø Spread Peak–Offpeak = AVERAGE ( fakt_tag[Spread_Peak_Offpeak] )
Ø Spread Abend–Mittag = AVERAGE ( fakt_tag[Spread_Abend_Mittag] )
Median Spread relativ = MEDIAN ( fakt_tag[Spread_rel] )
Median Mittag/Nacht = MEDIAN ( fakt_tag[Mittag_zu_Nacht] )
Median Abend/Nacht = MEDIAN ( fakt_tag[Abend_zu_Nacht] )

Speicher gesamt (GWh) = LASTNONBLANKVALUE ( dim_datum[Datum], SUM ( fakt_tag[Speicher_GWh] ) )
Großspeicher (GWh) = LASTNONBLANKVALUE ( dim_datum[Datum], SUM ( fakt_tag[Speicher_gross_GWh] ) )
Leistung gesamt (GW) = LASTNONBLANKVALUE ( dim_datum[Datum], SUM ( fakt_tag[Leistung_GW] ) )
Speicher in % Tagesverbrauch = LASTNONBLANKVALUE ( dim_datum[Datum], SUM ( fakt_tag[Speicher_pct_Tagesverbrauch] ) ) / 100   -- Format: Prozent
```

Die Speicher-Measures zeigen den Bestand am **letzten Tag** der Auswahl (ein Bestand darf nicht summiert werden).

## 4. Seiten und Visuals

Auf jeder Seite: oben ein **Titel als Frage** und ein Textfeld mit **einem Satz Erkenntnis**. Datenschnitte (Slicer)
für `dim_datum[Jahr]`, `dim_datum[Jahreszeit]` und `dim_datum[Tagtyp]` auf den Seiten 2–5 anlegen und über
*Ansicht → Datenschnitte synchronisieren* koppeln.

### Seite 1 – Wie stark wachsen die Speicher?
| Visual | Felder |
|---|---|
| 4 Karten | `Speicher gesamt (GWh)`, `Großspeicher (GWh)`, `Leistung gesamt (GW)`, `Speicher in % Tagesverbrauch` |
| Liniendiagramm | X: `dim_datum[Datum]` · Y: Mittelwert `fakt_tag[Speicher_GWh]` und `fakt_tag[Speicher_gross_GWh]` |
| Säulendiagramm | X: `dim_datum[Jahr]` · Y: `Ø Preis` (zeigt das Krisenjahr 2022 als Sonderfall) |

Erkenntnis: *Kapazität rund verzehnfacht – aber 2025 nur rund 2 % eines Tagesverbrauchs.*

### Seite 2 – Wie verändern sich die stündlichen Price Shapes?
| Visual | Felder |
|---|---|
| Liniendiagramm | X: `dim_stunde[Stunde_Label]` · Y: `Median Preis relativ` · Legende: `dim_datum[Jahr]` |
| Liniendiagramm (Band) | X: `dim_stunde[Stunde_Label]` · Y: `P10`, `Median`, `P90 Preis relativ` · mit Jahres-Slicer auf ein Jahr |
| Matrix (Heatmap) | Zeilen: `dim_datum[Monatsname]` · Spalten: `dim_stunde[Stunde]` · Werte: `Median Preis relativ` · *Bedingte Formatierung → Hintergrundfarbe → Farbskala* |

Tipp: Im Liniendiagramm die Jahresfarben unter *Format → Linien* von hell (2021) nach dunkel (2025) setzen.
Erkenntnis: *Das Mittagstal vertieft sich jedes Jahr; mittags streut der Preis am stärksten (P10 liegt 2025 unter 0).*

### Seite 3 – Wie entwickeln sich die Spreads?
| Visual | Felder |
|---|---|
| Liniendiagramm | X: `dim_datum[Jahr_Monat]` · Y: `Ø Spread Peak–Offpeak` und `Ø Spread Abend–Mittag` |
| Gruppiertes Säulendiagramm | X: `fakt_tag[Residuallast_Quartil]` · Y: `Ø Spread Abend–Mittag` · Legende: `dim_datum[Jahr]` |
| Liniendiagramm | X: `dim_datum[Jahr]` · Y: `Median Mittag/Nacht`, `Median Abend/Nacht` |

Erkenntnis: *Der klassische Peak–Offpeak-Spread ist gekippt (2021: +16 €/MWh, 2025: −15 €/MWh): Der Peak-Block
(8–20 Uhr) ist durch PV billiger als Offpeak. Die Veränderung kommt vom Mittag – der Abend bleibt zum Nachtpreis stabil.*

### Seite 4 – Wann fallen die Preise auf null oder darunter?
| Visual | Felder |
|---|---|
| Säulendiagramm | X: `dim_datum[Jahr]` · Y: `Stunden ≤ 0` · Datenbeschriftungen an |
| Matrix (Heatmap) | Zeilen: `dim_stunde[Stunde_Label]` · Spalten: `dim_datum[Jahr]` · Werte: `Anteil ≤ 0` · Farbskala |
| Liniendiagramm | X: `fakt_stunde[Residuallast_Band]` · Y: `Anteil ≤ 0` · Legende: `dim_datum[Jahr]` |

Erkenntnis: *Unter 5 GW Residuallast ist ein Preis ≤ 0 seit 2023 der Normalfall (2025: ca. 70 % der Stunden).*

### Seite 5 – Was treibt die Preise?
| Visual | Felder |
|---|---|
| Streudiagramm | X: `fakt_tag[RL_Spread_GW]` · Y: `fakt_tag[Spread_rel]` · Legende: `dim_datum[Jahr]` · Werte: `fakt_tag[Datum]` (damit jeder Tag ein Punkt ist) |
| Streudiagramm | X: `fakt_tag[PV_Mittag_GW]` · Y: `fakt_tag[Mittag_rel]` · Legende: `dim_datum[Jahr]` · Werte: `fakt_tag[Datum]` |
| Liniendiagramm | X: `fakt_stunde[Residuallast_Band]` · Y: `Ø Preis` · Legende: `dim_datum[Jahr]` (Merit-Order je Jahr) |

Erkenntnis: *Der Spread folgt der Residuallast-Differenz zwischen Abend und Mittag – und die wächst mit dem PV-Ausbau.*

### Seite 6 – Was bedeutet das für die hPFC?
| Visual | Felder |
|---|---|
| Tabelle | `hypothesen_urteil`: `Hypothese`, `Aussage`, `Speicher`, `Urteil` |
| Gruppiertes Säulendiagramm | `prognose_vergleich` · X: `Kennzahl` · Y: `MAE` · Legende: `Modell` |
| Liniendiagramm | `profil_backtest` · X: `Testjahr` · Y: `Bias_Mittag` · Legende: `Profil` |
| optional: Tabelle | `modell_ergebnisse` mit Filter `Zeitkontrolle = 1`: `Hypothese`, `Spezifikation`, `Speicher`, `Koeffizient`, `KI_unten`, `KI_oben`, `p_Holm`, `Richtung` |

Erkenntnis: *Kein Speichereffekt nachweisbar; ein Profil auf Basis der Residuallast prognostiziert 2025 am besten,
ein eingefrorenes Profil überschätzt die Mittagspreise systematisch.*

## 5. Kontrollwerte

Stimmen diese Werte, ist der Import korrekt:

| Prüfung | Erwarteter Wert |
|---|---|
| `Stunden ≤ 0` je Jahr 2021–2025 | 146 · 75 · 325 · 519 · 654 |
| `Ø Preis` je Jahr 2021–2025 | 96,8 · 235,4 · 95,2 · 78,5 · 89,3 €/MWh |
| `Speicher gesamt (GWh)` ohne Filter | 25,57 |
| `Großspeicher (GWh)` ohne Filter | 3,91 |
| `Median Preis relativ`, 2025, 13:00 Uhr | 0,59 |
| `Anteil ≤ 0`, 2025, Band 0–5 GW | 69,7 % |
| `Ø Spread Peak–Offpeak` 2021 / 2025 | 16,4 / −14,6 €/MWh |

## 6. Dateien

| Datei | Zeilen | Schlüssel | Inhalt |
|---|---|---|---|
| `fakt_stunde.csv` | 43.824 | `Datum`, `Stunde` | Preis, relativer Preis, Preis ≤ 0, PV, Wind, Netz- und Residuallast, Residuallast-Band |
| `fakt_tag.csv` | 1.826 | `Datum` | Peak/Offpeak, Fensterpreise, Spreads, negative Stunden, Speicherbestand, Residuallast-Quartil |
| `dim_datum.csv` | 1.826 | `Datum` | Jahr, Quartal, Monat, Wochentag, Feiertag, arbeitsfrei, Tagtyp, Jahreszeit |
| `dim_stunde.csv` | 24 | `Stunde` | Uhrzeit, Tagesfenster (Nacht/Mittag/Abend), Börsen-Peak 8–20 Uhr |
| `modell_ergebnisse.csv` | 86 | – | alle Schätzungen aus 03 inkl. Holm-korrigierter p-Werte |
| `hypothesen_urteil.csv` | 16 | – | Urteil je Hypothese und Speichervariable |
| `prognose_vergleich.csv` | 15 | – | Out-of-sample-Test 2025 |
| `profil_backtest.csv` | 8 | – | Backtest eingefrorener Profile |

Definitionen: Mittag = 11–15 Uhr, Abend = 17–21 Uhr, Nacht = 0–6 Uhr, Peak = 8–20 Uhr; relative Preise = Stundenpreis ÷
Tagesmittel (Tage mit Tagesmittel ≤ 10 €/MWh leer); Großspeicher = Einheiten > 1 MW.
