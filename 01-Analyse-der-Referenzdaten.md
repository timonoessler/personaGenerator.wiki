# Analyse des Referenzdatensatzes  
**Dateiname:** `Koehler_Iselborn_Rohdatensatz_Zenodo.xlsx`  
**Tabelle:** `verwertbare Nettostichprobe`  
**Anzahl Fälle:** `536` vollständige Einträge  
**Anzahl Variablen:** `89`

---

## Kontext und Hintergrund

Der Datensatz stammt aus einer empirischen sozialwissenschaftlichen Untersuchung. Die Stichprobe besteht aus 536 Befragten, die einen standardisierten Fragebogen ausgefüllt haben. Dabei wurden verschiedene Dimensionen erhoben, vermutlich über **Likert-Skalen** (z. B. 1 = „Stimme nicht zu“ bis 5 = „Stimme voll zu“).

---

## Struktur des Datensatzes

| Spalte                   | Beschreibung                                       |
|--------------------------|----------------------------------------------------|
| `Fall`                   | Laufende Fallnummer (1–536)                        |
| `Status`                 | Textbasierte Statusangabe (z. B. „verwertbar“)     |
| `Bearbeitungszeit`       | Zeit für das Ausfüllen des Fragebogens (Sekunden) |
| `Q1–Q17E`                | Hauptitems der Befragung                          |
| `Q2A–Q12I`               | Subskalen / Dimensionen einzelner Fragen          |
| `Q3`                     | Offenes oder kategoriales Feld (teilweise leer)   |

---

# Deskriptive Statistik – Verwertbare Nettostichprobe

|      |   count |   mean |    std |   min |    25% |   50% |    75% |   max |
|------|---------|--------|--------|-------|--------|-------|--------|-------|
| Fall |     536 | 268.5  | 154.87 |     1 | 134.75 | 268.5 | 402.25 |   536 |
| Bearbeitungszeit
(Sekunden)      |     536 | 781.81 | 855.65 |   244 | 419    | 567   | 782.75 |  7155 |
| Erklärung 
Datenverarbeitung      |     536 |   1    |   0    |     1 |   1    |   1   |   1    |     1 |
| Q0   |     536 |   1    |   0    |     1 |   1    |   1   |   1    |     1 |
| Q1   |     536 |   3.07 |   1.02 |     1 |   2    |   3   |   4    |     5 |
| Q2A  |     536 |   2.25 |   4.42 |   -99 |   2    |   2   |   3    |     3 |
| Q2B  |     536 |   2.09 |   7.61 |   -99 |   2    |   3   |   3    |     3 |
| Q2C  |     536 |   0.45 |   9.67 |   -99 |   1    |   1   |   2    |     3 |
| Q2D  |     536 |   0.04 |  11.42 |   -99 |   1    |   1   |   2    |     3 |
| Q2E  |     536 |   0.37 |  13.73 |   -99 |   2    |   2   |   3    |     3 |
| Q2F  |     536 |  -0.92 |  18.31 |   -99 |   2    |   3   |   3    |     3 |
| Q2G  |     536 |  -1.4  |  18.74 |   -99 |   2    |   2   |   3    |     3 |
| Q4A  |     536 |  -0.57 |  17.84 |   -99 |   2    |   3   |   3    |     3 |
| Q4B  |     536 |  -0.35 |  15.59 |   -99 |   1    |   2   |   3    |     3 |
| Q4C  |     536 |  -3.31 |  21.19 |   -99 |   1    |   1   |   2    |     3 |
| Q4D  |     536 |   0.05 |  13.69 |   -99 |   1    |   2   |   2    |     3 |
| Q4E  |     536 |  -1.55 |  17.67 |   -99 |   1    |   2   |   2    |     3 |
| Q4F  |     536 |  -2.3  |  18.56 |   -99 |   1    |   1   |   1    |     3 |
| Q4G  |     536 |  -3.98 |  21.91 |   -99 |   1    |   1   |   1    |     3 |
| Q4H  |     536 |  -3.6  |  21.12 |   -99 |   1    |   1   |   1    |     3 |
| Q5   |     536 |   0.76 |  11.54 |   -99 |   1    |   2   |   3    |     5 |
| Q6A  |     536 |  -0.08 |  17.41 |   -99 |   2    |   3   |   4    |     5 |
| Q6B  |     536 |  -0.46 |  16.78 |   -99 |   1    |   2   |   3    |     5 |
| Q6C  |     536 |   0.76 |  16.98 |   -99 |   3    |   4   |   5    |     5 |
| Q6D  |     536 |  -1.37 |  19.28 |   -99 |   1    |   2   |   3    |     5 |
| Q6E  |     536 |  -3.95 |  24.39 |   -99 |   1    |   2   |   3    |     5 |
| Q6F  |     536 |  -1.49 |  19.26 |   -99 |   1    |   2   |   3    |     5 |
| Q7A  |     536 |  -0.82 |  20.83 |   -99 |   3    |   4   |   4    |     5 |
| Q7B  |     536 |  -3.25 |  24.18 |   -99 |   2    |   3   |   4    |     5 |
| Q7C  |     536 |  -0.73 |  20.38 |   -99 |   3    |   4   |   4    |     5 |
| Q7D  |     536 |  -1.75 |  21.1  |   -99 |   2    |   3   |   4    |     5 |
| Q7E  |     536 |  -3.25 |  23.37 |   -99 |   1    |   2   |   4    |     5 |
| Q7F  |     536 |  -3.05 |  22.14 |   -99 |   1    |   2   |   3    |     5 |
| Q8A  |     536 |  -4.5  |  29.33 |   -99 |   4    |   5   |   5    |     5 |
| Q8B  |     536 | -11.96 |  36.77 |   -99 |   2    |   3   |   4    |     5 |
| Q8C  |     536 |  -6.74 |  30.92 |   -99 |   3    |   4   |   4    |     5 |
| Q8D  |     536 | -13.88 |  37.51 |   -99 |   1    |   2   |   3    |     5 |
| Q8E  |     536 | -19.84 |  41.88 |   -99 |   1    |   2   |   3    |     5 |
| Q8F  |     536 | -13.16 |  37.32 |   -99 |   2    |   3   |   4    |     5 |
| Q8G  |     536 | -13.7  |  37.6  |   -99 |   2    |   2   |   3    |     5 |
| Q8H  |     536 | -14.9  |  38.58 |   -99 |   1    |   2   |   3    |     5 |
| Q8I  |     536 | -13.24 |  37.8  |   -99 |   2    |   3   |   4    |     5 |
| Q8J  |     536 | -12.61 |  36.23 |   -99 |   1    |   2   |   3    |     5 |
| Q8K  |     536 | -10.99 |  35.55 |   -99 |   2    |   3   |   4    |     5 |
| Q8L  |     536 |  -9.63 |  34.12 |   -99 |   2    |   3   |   4    |     5 |
| Q9A  |     536 |  -4.52 |  25.02 |   -99 |   1    |   2   |   3    |     5 |
| Q9B  |     536 |  -4.59 |  27.23 |   -99 |   2    |   3   |   4    |     5 |
| Q9C  |     536 | -11.33 |  34.31 |   -99 |   1    |   1   |   3    |     5 |
| Q9D  |     536 | -17.54 |  39.54 |   -99 |   1    |   1   |   2    |     5 |
| Q9E  |     536 | -18.4  |  40.3  |   -99 |   1    |   1   |   2    |     5 |
| Q9F  |     536 | -13.51 |  36.12 |   -99 |   1    |   1   |   2    |     5 |
| Q9G  |     536 |  -8.7  |  32.11 |   -99 |   1    |   2   |   4    |     5 |
| Q9H  |     536 |  -2.31 |  22.76 |   -99 |   2    |   3   |   4    |     5 |
| Q9I  |     536 |  -3.6  |  24.88 |   -99 |   1    |   3   |   4    |     5 |
| Q9J  |     536 | -11.46 |  33.97 |   -99 |   1    |   1   |   2    |     5 |
| Q9K  |     536 |  -3.51 |  26.43 |   -99 |   3    |   4   |   5    |     5 |
| Q9L  |     536 | -13.79 |  36.52 |   -99 |   1    |   1   |   2    |     5 |
| Q10A |     536 |  -8.55 |  30.94 |   -99 |   1    |   1   |   3    |     5 |
| Q10B |     536 |  -8.5  |  31.27 |   -99 |   1    |   2   |   3    |     5 |
| Q10C |     536 |  -5.2  |  29.13 |   -99 |   3    |   4   |   5    |     5 |
| Q11A |     536 | -13.94 |  36.71 |   -99 |   1    |   1   |   2    |     5 |
| Q11B |     536 |  -9.21 |  33.12 |   -99 |   1    |   3   |   4    |     5 |
| Q11C |     536 | -10.4  |  34.39 |   -99 |   1    |   3   |   4    |     5 |
| Q11D |     536 |  -8.27 |  32.26 |   -99 |   2    |   3   |   4    |     5 |
| Q11E |     536 | -12.49 |  35.48 |   -99 |   1    |   2   |   2.25 |     5 |
| Q11F |     536 | -13.38 |  36.43 |   -99 |   1    |   2   |   3    |     5 |
| Q11G |     536 |  -9.6  |  32.38 |   -99 |   1    |   2   |   3    |     5 |
| Q11H |     536 | -11.9  |  34.9  |   -99 |   1    |   2   |   2    |     5 |
| Q11I |     536 |  -7.56 |  31.28 |   -99 |   2    |   3   |   4    |     5 |
| Q12A |     536 | -23.86 |  44.51 |   -99 | -99    |   2   |   3    |     5 |
| Q12B |     536 | -21.19 |  42.96 |   -99 |   1    |   2   |   3    |     5 |
| Q12C |     536 | -24.49 |  44.78 |   -99 | -99    |   2   |   3    |     5 |
| Q12D |     536 | -27.81 |  46.07 |   -99 | -99    |   1   |   2    |     5 |
| Q12E |     536 | -21.13 |  42.99 |   -99 |   1    |   2   |   3    |     5 |
| Q12F |     536 | -23.23 |  44.23 |   -99 | -99    |   2   |   3    |     5 |
| Q12G |     536 | -24.25 |  44.71 |   -99 | -99    |   2   |   3    |     5 |
| Q12H |     536 | -32.8  |  47.71 |   -99 | -99    |   1   |   2    |     5 |
| Q12I |     536 | -16.37 |  40.35 |   -99 |   2    |   3   |   4    |     5 |
| Q13  |     536 |  -8.04 |  29.21 |   -99 |   1    |   1   |   2    |     3 |
| Q14  |     536 |  -2.37 |  32.82 |   -99 |   6    |   8   |  10    |    15 |
| Q15  |     536 |  -8.33 |  30.14 |   -99 |   1    |   1   |   1    |    17 |
| Q16  |     536 |  -7.28 |  30.13 |   -99 |   1    |   3   |   3    |     9 |
| Q17A |     536 |  -2.72 |  16.91 |   -99 |   0    |   0   |   0    |     1 |
| Q17B |     536 |  -2.95 |  16.86 |   -99 |   0    |   0   |   0    |     1 |
| Q17C |     536 |  -2.61 |  16.93 |   -99 |   0    |   0   |   1    |     1 |
| Q17D |     536 |  -2.78 |  16.9  |   -99 |   0    |   0   |   0    |     1 |
| Q17E |     536 |  -2.8  |  16.89 |   -99 |   0    |   0   |   0    |     1 |

> Einige Variablen wie `Q0` und `Erklärung Datenverarbeitung` weisen **keine Varianz** auf (immer Wert = 1) und sind daher für statistische Analysen ungeeignet.

---

## Erste Beobachtungen

- Die Daten sind **vollständig** (außer `Q3`, das teilweise fehlende Werte enthält).
- Die **Bearbeitungszeit** ist stark unterschiedlich → mögliche **Ausreißer**.
- Die Skalenverteilung spricht für **mittelstarke Zustimmung** in vielen Fragen.
- Es gibt **mehrere Skalenblöcke** (z. B. Q6A–F, Q8A–L), die wahrscheinlich zu **latenten Konstrukten** gruppiert sind.

---






