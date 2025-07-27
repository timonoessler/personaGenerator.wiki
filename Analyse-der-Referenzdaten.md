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

## Deskriptive Statistik (Beispielauszug)

| Variable                            | Mittelwert | Std.-Abw. | Min | 25% | 50% | 75% | Max |
|-------------------------------------|------------|-----------|-----|-----|-----|-----|-----|
| `Bearbeitungszeit (Sekunden)`       | 781.81     | 855.65    | 244 | 419 | 567 | 783 | 7155 |
| `Q1`                                | 3.07       | 1.02      | 1   | 2   | 3   | 4   | 5    |
| `Q2A`–`Q2G` *(ähnlich skaliert)*    | ~2.5–3.5   | ~0.8–1.1  | 1   | …   | …   | …   | 5    |

> Einige Variablen wie `Q0` und `Erklärung Datenverarbeitung` weisen **keine Varianz** auf (immer Wert = 1) und sind daher für statistische Analysen ungeeignet.

---

## Erste Beobachtungen

- Die Daten sind **vollständig** (außer `Q3`, das teilweise fehlende Werte enthält).
- Die **Bearbeitungszeit** ist stark unterschiedlich → mögliche **Ausreißer**.
- Die Skalenverteilung spricht für **mittelstarke Zustimmung** in vielen Fragen.
- Es gibt **mehrere Skalenblöcke** (z. B. Q6A–F, Q8A–L), die wahrscheinlich zu **latenten Konstrukten** gruppiert sind.

---






