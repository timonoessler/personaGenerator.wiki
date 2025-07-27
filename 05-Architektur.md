# Architekturübersicht – Persona Generator

Diese Architektur beschreibt die modulare Struktur des **Persona Generator**-Systems zur automatisierten Erstellung, Beschreibung und Befragung synthetischer Personas. Die Anwendung besteht aus mehreren spezialisierten Komponenten, die über Datenflüsse und API-Kommunikation integriert sind.

---

## Architekturdiagramm (logisch)

```mermaid
graph TD
  A[Datengenerierung<br>dataset_generator.py] -->|CSV| B[Persona-Erzeugung<br>persona_generator.py]
  B -->|JSON mit Personas| C[Antwortgenerierung<br>answerer.py]
  C -->|Antworten JSON| D[Persistenz<br>persona_beer_answers_regional.json]
  C -->|ChatGPT API| E[api_connection.py]
  E --> F[tool_box.py]
```

---

## Komponentenbeschreibung

### 1. **`dataset_generator.py`** – Datenfabrik

Erzeugt 500 realistische, zufallsbasierte Demografie-Einträge für Generation Z:
- Altersgruppen & Geschlecht
- Herkunft, Bildung, Einkommen, Erwerbstätigkeit
- Freizeitpräferenzen (multivariat)
- Gesundheitsbewusstsein

**Ausgabe:**  
Eine CSV-Datei `erweiterter_persona_datensatz.csv` zur weiteren Verwendung in der Personaerzeugung.

---

### 2. **`persona_generator.py`** – Persona-Beschreibung via GPT

Lädt:
- Demografische CSV-Daten
- Mapping für Code→Text aus Encodings
- Namensliste

Dann wird pro Eintrag:
- Ein GPT-Prompt erzeugt, der die Person ausführlich beschreibt
- Eine regionale Bierpräferenz hinzugefügt
- Die finale Persona (inkl. `beer_preference`) wird als JSON gespeichert

**Ziel:** Erzeugung von realitätsnahen Persona-Beschreibungen auf Textbasis.

**Ausgabe:** `persona_results.json`

---

### 3. **`answerer.py`** – Fragebeantwortung durch LLM

Ablauf:
- Lädt: Personas, Fragen, Antwortformat
- Batchweise Beantwortung durch GPT (über `api_call_json`)
- Ergebnis = strukturierte JSON-Antworten für alle Fragen

**Besonderheiten:**
- Strukturierte Antwortformate mit Validierung
- JSON Parsing und Fehlerbehandlung
- Automatisiertes Speichern nach jedem Batch

**Ausgabe:** `persona_beer_answers_regional.json`

---

### 4. **`api_connection.py`** – GPT-API-Anbindung

Bietet zwei Methoden zur Kommunikation mit OpenAI:
- `api_call()`: Standardantworten
- `api_call_json()`: JSON-formatierte Antworten

Verwendet API-Key aus `tool_box.read_config()`.

---

### 5. **`tool_box.py`** – Hilfsmodul

- Lädt Konfigurationsdateien
- Ermöglicht zentrale API-Schlüsselverwaltung via `config.cfg`

---

## Dateistruktur (ausgewählte Teile)

```
src/
├── helpers/
│   └── tool_box.py
├── models/
│   ├── api_connection.py
│   └── dataset_generator.py
├── persona_generator.py
└── answerer.py
```

---

## Datenfluss (vereinfacht)

```mermaid
flowchart TD
    D1[dataset_generator.py\nErzeugt synthetische Demografie]
    D2[erweiterter_persona_datensatz.csv]

    G1[persona_generator.py\nErzeugt GPT-basierte Personas]
    G2[persona_results.json]

    A1[input_questions.json]
    A2[answer_format.json]

    Q1[answerer.py\nErzeugt Antworten über API]
    Q2[persona_beer_answers_regional.json]

    API[api_connection.py\nGPT API-Anbindung]

    D1 --> D2
    D2 --> G1
    G1 --> G2
    G2 --> Q1
    A1 --> Q1
    A2 --> Q1
    Q1 --> Q2
    Q1 --> API
    API --> Q1
```

---

## Laufzeitabfolge

1. `dataset_generator.py`: Erstellt Zufallsdatensatz
2. `persona_generator.py`: Baut GPT-beschriebene Personas daraus
3. `answerer.py`: Lässt alle Personas Antworten erzeugen
4. Ergebnisse liegen als JSON-Dateien vor und sind bereit zur Auswertung

---

## Besonderheiten

- **Batchweise Verarbeitung:** Schont API-Limits, robust gegen Ausfälle
- **Zentrale Antwortstrukturierung:** Antwortformat über JSON-Schema
- **Regionale Bierwahl:** Integration regionaler Logik in Personas
- **Wiederverwendbarkeit:** Alle Module einzeln test- und ausführbar

