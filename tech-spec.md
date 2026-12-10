# Tech-Spec: Neue Website Radwerk Mitte

> Fiktive Übungsfirma. Alle Personen, Zahlen und Kunden sind erfunden.
> Backup-Datei für den Kurs "KI in Unternehmen: Strategische Anwendung", Business Trends Academy. Nutzt sie, wenn eure eigene Spec noch nicht fertig ist.

Das PRD sagt, was gebaut wird und warum. Diese Spec sagt, wie.

## 1. Technik

- Reines HTML, CSS und JavaScript. Kein Framework (kein React, kein Vite) und kein Build-Schritt.
- Grund: Die Seite soll ohne Umweg auf GitHub Pages laufen, und am 18.12. kommt ein Chatbot per Einbettungscode dazu.
- Läuft durch Doppelklick auf index.html im Browser.

## 2. Dateien

```
radwerk-seite/
├── PRD.md
├── tech-spec.md
├── design.md
├── CLAUDE.md
├── index.html
├── style.css
├── script.js
└── bilder/
```

- Alles auf einer Seite (index.html), Abschnitte mit Sprungmarken: #filialen, #werkstatt, #dienstrad, #karriere, #kontakt
- Dateinamen klein, ohne Leerzeichen und Umlaute

## 3. Aufbau der Seite

| Abschnitt | HTML | Inhalt |
|---|---|---|
| Kopf | `<header>` mit `<nav>` | Logo, Links zu allen Abschnitten |
| Einstieg | `<section id="start">` | Leitsatz, Button "Beratung anfragen" |
| Filialen | `<section id="filialen">` | Kassel und Göttingen, Adresse (Beispielstraße 1), Öffnungszeiten als Tabelle |
| Werkstatt | `<section id="werkstatt">` | Leistungen als Liste, Weg zum Termin |
| Dienstrad | `<section id="dienstrad">` | Drei Schritte, Ansprechperson, Formular |
| Karriere | `<section id="karriere">` | Stelle Zweiradmechatroniker:in |
| Fuß | `<footer id="kontakt">` | Kontakt, Hinweis "Fiktive Übungsfirma" |

## 4. Formular Dienstrad

- Felder: Name, Firma, Mail, Anzahl Räder (Zahl), Nachricht (optional)
- Pflichtfelder mit `required`, Mail mit `type="email"`
- Beim Absenden verhindert script.js das Senden und zeigt "Danke, wir melden uns." unter dem Formular
- Es werden keine Daten gespeichert oder verschickt

## 5. Gestaltung

Die Regeln stehen in design.md (Radwerk-Designvorgaben). Kurzfassung:

- Farben: Radblau #1f5fbf, Nachtblau #0a1424 für Text, Koralle #ff6b4a nur als Fläche mit dunklem Text, höchstens einmal pro Bildschirm
- Schrift: Plus Jakarta Sans, sonst die Systemschrift
- Keine Verläufe, keine Glow-Effekte
- Logo nur als Datei (radwerk-mitte-wortmarke-icon.svg), nie nachzeichnen

## 6. Qualität

- Mobil zuerst, Umbruch ab 768 px Breite
- Kontrast mindestens 4,5 : 1
- Jedes Bild mit alt-Text, Bilder unter 200 KB
- Gesamte Seite unter 1 MB
- Keine externen Skripte außer der Schrift

## 7. Arbeitsweise mit Git

- Nach jedem funktionierenden Schritt ein Commit mit einer kurzen Nachricht, was jetzt geht
- Neue Funktionen ab Montag auf einem eigenen Branch, Freigabe per Pull Request

## 8. Offene Fragen an die Kundin

- Soll der Dienstrad-Bereich das Klinikum-Pilotprojekt als Beispiel nennen?
- Gibt es echte Fotos der Filialen, oder bleiben es Platzhalter?
