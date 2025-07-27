# 🧍‍♀️🧍‍♂️ Persona-Attributsübersicht

## 🎯 Grundstruktur der Persona-Attribute

Die folgenden Merkmale werden bei der Erstellung von 100 unterschiedlichen Personas berücksichtigt:

| Merkmal                | Ausprägungen / Verteilung |
|------------------------|---------------------------|
| **Name**               | Freitext (z. B. "Jonas M.") |
| **Geschlecht**         | Männlich (52,4 %), Weiblich (47,6 %) |
| **Alter**              | 16–20 Jahre (28,8 %), 21–25 Jahre (34,2 %), 26–30 Jahre (37,0 %) |
| **Wohnort**            | Stadt (18,5 %), Land (81,5 %) |
| **Bildungsgrad**       | Ohne Abschluss (2,5 %), Hauptschule (16,3 %), Realschule (30,7 %), Fachhochschulreife (7,4 %), Allgemeine Hochschulreife (43,2 %) |
| **Familienstand**      | Ledig (91 %), Verheiratet (9 %) |
| **Erwerbstätigkeit**   | Ja (63 %), Nein (37 %) |
| **Freizeitverhalten**  | Freunde treffen (81 %), Familie (63 %), Ausgehen (42 %), Sport draußen (40 %), Natur (39 %) |
| **Einkommen (Median jährlich)** | 16–24 Jahre: 15.400 €, 25–34 Jahre: 41.800 € |
| **Gesundheitsbewusstsein** | Skala 0.51–1.00 |

### 📚 Quellenverweise

- Alter & Geschlecht: [Demografie BW](https://www.demografie-portal.de/DE/Fakten/bevoelkerung-altersstruktur-baden-wuerttemberg.html)
- Wohnort: [Statistik BW](https://www.statistik-bw.de/Service/Veroeff/Monatshefte/20160401)
- Bildungsgrad: [Statista Bildung](https://de.statista.com/statistik/daten/studie/1425255/umfrage/umfrage-zur-schulbildung-nach-generationen/)
- Familienstand: [Statistik BW Ehestand](https://www.statistik-bw.de/Presse/Pressemitteilungen/2023194)
- Erwerbstätigkeit: [Statistik BW Erwerbstätigkeit](https://www.statistik-bw.de/Arbeit/Erwerbsbeteiligung/MZ-ET-QuotAltGeschl.jsp)
- Freizeitverhalten: [Statista Freizeit Z](https://de.statista.com/statistik/daten/studie/792021/umfrage/lieblingsfreizeitbeschaeftigungen-generation-z/)
- Gesundheitsbewusstsein: [Pronova BKK](https://www.pronovabkk.de/unternehmen/presse/pressemitteilungen/pressemitteilungen-2022/gesundheitsbewusstsein-der-generation-z-waechst.html)
- Einkommen: [Business Insider](https://www.businessinsider.de/wirtschaft/finanzen/so-viel-geld-verdienen-die-menschen-in-deutschland-mit-20-30-und-40-jahren-im-durchschnitt/)

---

## 🧩 Template für die Persona-Generierung (Prompt-Template)

```text
Deine Aufgabe ist es den gegeben Fragebogen als die folgende Persona auszufüllen. Du darfst nicht halluzinieren. Deine Antworten sollten sich an den gegebenen Merkmalen der Persona orientieren. Versuche dich so gut wie möglich in die Persona hineinzuversetzen. Beantworte die Fragen anhand der vorgegebenen Antwortmöglichkeiten.

Du bist [name], [name] ist ein/eine [gender]. [name] ist [age] Jahre alt und lebt in der / auf dem [location] in Baden-Württemberg, einem Bundesland von Deutschland. [name] hat den folgenden Bildungsgrad: [education]. [name] ist [marital status]. [name] ist [employment] und verdient [income]€ pro Jahr. [name] verbringt ihre / seine Freizeit gerne damit: [recreational activities].

Folgende Beschreibung präzisiert die Persona [name] weiter, beachte neben den gegebenen Merkmalen der Persona auch diese Beschreibung:

[Description]

Das ist der auszufüllende Fragebogen:

[Fragebogen]
```

---

## 🗂️ Attribut-Matrix zur Datenabdeckung

| Merkmal             | Beschreibung                                 | Beispielwerte                                       | Vorhanden |
|---------------------|----------------------------------------------|-----------------------------------------------------|-----------|
| Bildung             | Schulabschluss oder Bildungsweg              | z. B. "Abitur", "Studium", "Ausbildung"             | ✅ Ja      |
| Beruf / Tätigkeit   | Beschäftigungsstatus oder Berufsbild         | z. B. "Schüler", "Student", "Azubi", "Berufseinsteiger" | ✅ Ja  |
| Einkommen           | Monatliches Einkommen (oder jährlich)        | z. B. "unter 500 €", "1000–1500 €", "über 2000 €"    | ✅ Ja      |
| Freizeitverhalten   | Typische Hobbies                             | z. B. "Gaming", "Sport", "Clubbing", "Social Media" | ✅ Ja      |

### ❌ Ignorierte Merkmale

| Merkmal             | Beschreibung                                 | Beispielwerte                                       |
|---------------------|----------------------------------------------|-----------------------------------------------------|
| Konsumhäufigkeit    | Wie oft wird Bier konsumiert?                | "Nie", "Gelegentlich", "Wöchentlich", "Täglich"     |
| Beliebte Sorten     | Bevorzugte Biersorte                         | "Pils", "Weizen", "Radler", "IPA", "Alkoholfrei"    |
| Konsumanlässe       | Wann wird Bier konsumiert?                   | "Mit Freunden", "Alleine", "Auf Partys", "Zum Essen"|
| Einflussfaktoren    | Entscheidungsgründe                          | "Preis", "Marke", "Nachhaltigkeit", "Alkoholfreiheit"|
| Probierfreudigkeit  | Offenheit für neue Sorten                    | Skala 1–5                                           |

---

