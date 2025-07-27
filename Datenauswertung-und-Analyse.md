# Projekt-Dokumentation: Generation Z – Fragebogenexplorer

Diese Dokumentation beschreibt die Module und Funktionen des Projekts zum Vergleich von Original- und synthetischen Fragebogendaten der Generation Z.

---

## Struktur der Module

### `app.py`

Streamlit-Webanwendung zur interaktiven Visualisierung und zum Vergleich von Original- und synthetischen Umfragedaten.

**Funktionen:**
- Lädt Originaldaten (`xlsx`) und synthetische Antworten (`json`)
- Zeigt Fragen zur Auswahl an (basierend auf `question_meta`)
- Visualisiert Antwortverteilungen (Barplots oder Freitext-Top10)
- Ermöglicht Vergleich Original vs. Synthese

**Verwendete Module:** `streamlit`, `meta`, `data_loader`, `explore`

---

### `data_loader.py`

Lädt und verarbeitet die Originaldaten und die synthetisch generierten Personas.

**Funktionen:**
- `load_data(path)`: Lädt `.xlsx`, ersetzt `-99`, wandelt in `Int64`
- `load_synth_json(path)`: Liest komplexe JSON-Struktur, wandelt sie in DataFrame um und normalisiert verschachtelte Antwortformate

**Besonderheiten:**
- Kennt spezielle Fragen wie `Q3` (Freitext) und `Q17` (multiple)
- Nutzt `question_meta` zur Interpretation

---

### `meta.py`

Metadaten der Umfrage: Definitionen aller Fragen inklusive Typ (`single`, `multiple`, `freetext`) und Labels.

**Struktur:**
- `question_meta`: dict mit Schlüssel = Frageschlüssel (z. B. `Q2A`) und Werten wie `text`, `labels`, `type`, `parent`

---

### `explore.py`

Visualisierung einzelner Fragen mit `matplotlib`.

**Funktionen:**
- `explore_single(df, key, meta)`: Einzelauswahl-Fragen (Barplot)
- `explore_multiple(df, key, meta)`: Mehrfachauswahl-Fragen (Barplot)
- `explore_freetext(df, key, meta)`: Top 10 Freitextantworten (Horizontalbar)

**Ausgabe:** Matplotlib-Figur und Pandas-DataFrame als Zusammenfassung

---

### `clean_personas.py`

Kommandozeilentool zum Vereinheitlichen von Persona-JSON-Dateien.

**Funktionen:**
- Entfernt `persona_id`
- Vereinheitlicht `"name"` → `"persona"`
- Vereinheitlicht `"answers"` → `"responses"`

**CLI-Aufruf:**  
```bash
python clean_personas.py -i input.json -o output.json
```

---

### `extract_csv.py`

Extrahiert Antworten aus JSON in CSV und Excel für weiterführende Analysen.

**Funktionen:**
- Entfernt Sonderzeichen aus Keys für Excel-Kompatibilität
- Erstellt Spalten für verschachtelte Antworten
- Schreibt zwei Ausgaben: `.csv` und `.xlsx`

**CLI-Aufruf:**
```bash
python extract_csv.py -i input.json -o output.csv
```

---

### `screenshot.py`

Automatisiertes Screenshot-Tool zur Visualisierung aller Fragenseiten in der Webanwendung.

**Ablauf:**
- Öffnet per Selenium jede Frage (URL-Query)
- Erzeugt PNG-Screenshot pro Seite
- Nutzt `meta.py` für die Fragenschlüssel

**Technik:** `selenium`, `webdriver_manager`, `chromedriver` (headless)

---

## Abhängigkeiten

- `streamlit`
- `pandas`
- `matplotlib`
- `selenium`
- `webdriver_manager`
- `openpyxl` (für `.xlsx`)
