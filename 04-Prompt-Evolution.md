# Prompt-Evolution: Von einfacher Persona-Eingabe zu strukturierter Simulation

## Ausgangspunkt: Prompt 1 (Basis-Version)

```text
Deine Aufgabe ist es den gegeben Fragebogen als die folgende Persona auszufüllen. Du darfst nicht halluzinieren. Deine Antworten sollten sich an den gegebenen Merkmalen der Persona orientieren. Versuche dich so gut wie möglich in die Persona hineinzuversetzen. Beantworte die Fragen anhand der vorgegebenen Antwortmöglichkeiten.

Du bist [name], [name] ist ein/eine [gender]. [name] ist [age] Jahre alt und lebt in der / auf dem [location] in Baden-Württemberg, einem Bundesland von Deutschland. [name] hat den folgenden Bildungsgrad: [education]. [name] ist [marital status]. [name] ist [employment] und verdient [income]€ pro Jahr. [name] verbringt ihre / seine Freizeit gerne damit: [recreational activities].

Folgende Beschreibung präzisiert die Persona [name] weiter, beachte neben den gegebenen Merkmalen der Persona auch diese Beschreibung:

[Description]

Das ist der auszufüllende Fragebogen:

[Fragebogen]
```

---

## Schritt 1: Wiederholung über mehrere Personas

**Ziel:** Mehrere Personas automatisch bearbeiten.

```text
Beantworte den Fragebogen nicht nur für eine, sondern für jede Persona aus der Liste `persona_result.json`.
```

---

## Schritt 2: Einbindung strukturierter Datenquellen

**Ziel:** Ersetze feste Felder durch strukturierte JSON-Dateien.

```text
Verwende die Attribute aus `persona_result.json` und die Fragen aus `input_questions.json`.
```

---

## Schritt 3: Präzisierung der Antwortlogik

**Ziel:** Modell soll nur gültige Antwortoptionen verwenden.

```text
Nutze die 'options', die zu den Fragen gehören, um die Fragen zu beantworten.
```

---

## Schritt 4: Behandlung von Mehrfachantworten

**Ziel:** Unterstützung von Multiple-Choice-Fragen.

```text
Achte darauf, dass manche Fragen mehrere Antwortmöglichkeiten haben.
```

---

## Schritt 5: Definition eines strikten Antwortformats

**Ziel:** Strukturierte, maschinell auswertbare Antwortdaten.

```text
Gib die Antworten im Format `answer_format.json` unter dem Schlüssel 'answers' aus.
```

Beispiel:

```json
{
  "answers": [
    {
      "persona_id": 1,
      "Q1": 4,
      "Q2": [1, 3]
    }
  ]
}
```

---

## Schritt 6: Kontextspezifische Ergänzung (Regionale Bierwahl)

**Ziel:** Kontextlogik einbauen, z. B. regionale Präferenzen.

```text
Wähle anhand der beer_preference bei Frage 3 eine passende existierende Biermarke – bevorzugt aus Baden-Württemberg.
```

---

## Schritt 7: Konsistenzprüfung

**Ziel:** Vermeidung widersprüchlicher Angaben.

```text
Achte auf stringente Antworten innerhalb einer Persona.
```

Beispiel: Kein Fitnessstudio + täglicher Kraftsport = inkonsistent.

---

## Zusammenfassung der Evolution

| Schritt | Fokus                                    | Nutzen                              |
|--------:|------------------------------------------|-------------------------------------|
| 1       | Mehrere Personas                         | Skalierung                          |
| 2       | Strukturierte Eingabequellen             | Automatisierung, Wiederverwendbarkeit |
| 3       | Nutzung vorgegebener Antwortoptionen     | Präzision, keine Halluzination      |
| 4       | Unterstützung von Mehrfachantworten      | Realitätsnähe                       |
| 5       | Antwortformat definieren (`answer_format.json`) | Kompatibilität & Auswertung       |
| 6       | Kontextsensitive Ergänzung (Biermarke)   | Realismus, regionale Einbettung     |
| 7       | Konsistenz innerhalb der Antworten       | Glaubwürdigkeit der Persona         |

## Endversion: Prompt 2 (Vollständig integriert & strukturiert)

```text
Beantworte nacheinander als jeweils eine Persona aus der Liste (persona_result.json) die Fragen (input_questions.json).
Nutze die 'options', die zu den Fragen gehören, um die Fragen zu beantworten. Daraus ergeben sich numerische
Werte als Antworten. Achte darauf, dass manche Fragen mehrere Antwortmöglichkeiten haben,
die du dann in der Antwort berücksichtigen musst.
Gib die Antworten als ein JSON-Objekt mit dem Schlüssel 'answers' aus, wobei 'answers'
eine Liste von Antwort-Objekten (jeweils eines pro Persona) ist.
Nutze als Antwortformat answer_format.json, um die Antworten zu strukturieren.

Wähle anhand der beer_preference bei Frage 3 eine passende existierende Biermarke.
Bevorzugt aus der Region Baden-Württemberg. Achte zusätzlich auf stringente Antworten innerhalb einer
Persona.

persona_result.json:
[Beispielhafte Persona-Liste]

input_questions.json:
[Fragenkatalog mit Antwortoptionen]

answer_format.json:
[Struktur für Antwortobjekt]
```