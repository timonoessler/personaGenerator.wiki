# Projektdokumentation: Generation Z – Fragebogenexplorer

Diese Dokumentation beschreibt detailliert die Funktionsweise der Module und deren Zusammenspiel im Projekt zur Analyse und zum Vergleich von Original- und synthetisch erzeugten Umfragedaten der Generation Z.

---

## Webanwendung (Streamlit-Frontend)

Die Weboberfläche basiert auf **Streamlit** und ermöglicht interaktive Visualisierungen und Analysen.

### Hauptfunktionalität:

- Die Anwendung lädt den **Originaldatensatz** (Excel) sowie die **synthetisch generierten Persona-Antworten** (JSON).
- Nutzer:innen können über ein Dropdown-Menü eine bestimmte Frage auswählen.
- Die Anwendung zeigt für jede Frage:
  - Die Originalverteilung der Antworten
  - Optional: Die synthetische Verteilung (vergleichend)
- Die Visualisierung erfolgt über `matplotlib`, und die Verteilungen werden tabellarisch ergänzt.

### Parameterverwaltung:

- URL-Query-Parameter (`?selection=Q1&compare=true`) steuern die Vorauswahl der Frage und den Vergleichsmodus.
- Der Zustand (z. B. aktuelle Auswahl) wird in der `st.session_state` gespeichert und synchronisiert.

---

## Datenverarbeitung (Modul: `data_loader.py`)

Dieses Modul verarbeitet Original- und synthetische Daten und bereitet sie für die Analyse vor.

### Funktionen:

- `load_data(path: str) -> pd.DataFrame`:
  - Lädt Excel-Datei mit Fragebogendaten
  - Wandelt `-99` als fehlend, ersetzt `NaN` → `-99`
  - Alle Fragenummern (`Q...`) werden in Integer-Felder überführt

- `load_synth_json(path: str) -> pd.DataFrame`:
  - Lädt komplex strukturierte JSON-Dateien mit verschachtelten Antwortformaten
  - Wandelt Freitext, Single-Choice und Multi-Choice in tabellarische Form
  - Erkennt spezielle Formate wie `Q17` (Mehrfachangabe), `Q3` (Freitext)
  - Ergänzt fehlende Spalten gemäß `question_meta`, um einen vollständigen DataFrame zu erzeugen

---

## Metadatenstruktur (Modul: `meta.py`)

Das Modul enthält die vollständige **Fragemetastruktur** in Form eines Dictionaries `question_meta`.

### Struktur:

- Jeder Schlüssel (`Q1`, `Q2A`, ...) beschreibt eine Frage oder Unterfrage
- Informationen pro Frage:
  - `text`: Vollständiger Fragetext
  - `type`: `single`, `multiple`, `freetext`, `group`
  - `labels`: Mapping von Antwortcodes auf Text (z. B. {1: "Ja", 2: "Nein"})
  - `parent`: Gruppenzugehörigkeit bei Unterfragen

Dieses Mapping wird für Visualisierung, Parsing und Typerkennung verwendet.

---

## Visualisierung (Modul: `explore.py`)

Das Visualisierungsmodul erzeugt Plots und Tabellen zur Antwortverteilung.

### Funktionen:

- `explore_single(df, key, meta, color='C0')`:
  - Visualisiert eine Single-Choice-Frage
  - Zeigt Balkendiagramm und Prozentwerte für jede Antwortoption

- `explore_multiple(df, key, meta, colors=(...))`:
  - Visualisiert Multiple-Choice-Fragen (z. B. bei `Q17`)
  - Balken in verschiedenen Farben, Ausgabe als DataFrame

- `explore_freetext(df, key, meta, color='C0')`:
  - Zeigt die Top-10 häufigsten Freitextantworten als horizontales Balkendiagramm

Alle Funktionen liefern:
- Ein `matplotlib`-Figure-Objekt
- Eine Pandas-Tabelle mit Häufigkeiten bzw. Prozentwerten

---

## Datenbereinigung (Modul: `clean_personas.py`)

Kommandozeilentool zur Vereinheitlichung synthetischer Persona-Daten.

### Schritte:

1. Entfernt überflüssige Schlüssel wie `persona_id`
2. Vereinheitlicht `"name"` → `"persona"`
3. Bündelt `"answers"` unter `"responses"`

**Eingabe/Output:**  
Nutzt standardmäßig `"persona_beer_answers_regional.json"` und schreibt `"persona_beer_answers_clean.json"`.

**Aufrufbeispiel:**
```bash
python clean_personas.py -i input.json -o output.json
```

---

## Datenexport (Modul: `extract_csv.py`)

Exportiert bereinigte JSON-Personas in `.csv` und `.xlsx`.

### Funktionen:

- Flacht verschachtelte Strukturen ab (z. B. `"Frage 2": {"1": ..., "2": ...}` → `"Frage 2_1"`, ...)
- Entfernt Sonderzeichen aus Spaltennamen für Excel-Kompatibilität
- Sortiert Spalten logisch nach Fragestruktur (zuerst Q1, dann Q2_1, etc.)
- Speichert Ausgabe sowohl als `.csv` als auch `.xlsx`

**Aufruf:**
```bash
python extract_csv.py -i input.json -o output.csv
```

---

## Automatisiertes Screenshot-Tool (Modul: `screenshot.py`)

Erzeugt automatisch Screenshots aller Frageseiten aus der Streamlit-App.

### Ablauf:

- Nutzt `selenium` mit einem Headless-Chrome-Browser
- Iteriert über alle Fragencodes (`Q1`, `Q2A`, ...)
- Öffnet jeweils die Webansicht mit `?selection=<frage>&compare=true`
- Speichert Screenshot als `.png` im `screenshots/`-Ordner

**Einsatz:** Für Doku, Review oder Präsentation der grafischen Ausgaben

---

## Abhängigkeiten

- `streamlit`
- `pandas`
- `matplotlib`
- `selenium`
- `webdriver_manager`
- `openpyxl`
