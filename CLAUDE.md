# CLAUDE.md: Radwerk-Seite

Neue Website für Radwerk Mitte (fiktive Übungsfirma, alle Personen, Zahlen und Kunden sind erfunden). Kursprojekt der Business Trends Academy.

## Specs zuerst lesen

- [PRD.md](PRD.md): was gebaut wird, für wen, woran die Kundin "fertig" erkennt
- [tech-spec.md](tech-spec.md): Technik und Dateistruktur
- [design.md](design.md): Farben, Schrift, Logo, Bausteine, Bilder, Texte
- [notizen.md](notizen.md): Notizen zum Kundengespräch

Bei Widerspruch gilt: PRD vor tech-spec vor design.

## Technik

- Reines HTML, CSS und JavaScript, kein Framework, kein Build-Schritt
- Läuft per Doppelklick auf index.html, später GitHub Pages
- Alles in [index.html](index.html), Bilder in `bilder/`
- Am 18.12. kommt ein Chatbot per Einbettungscode dazu

## Design-Regeln (Kurzfassung, Details in design.md)

- Radblau `#1f5fbf` für Buttons, Links, Überschriften; Koralle `#ff6b4a` nur als Fläche mit dunklem Text, höchstens ein Element pro Bildschirm
- Fließtext mindestens 16 px, Zeilenabstand 1,5
- Logo nur als Datei `bilder/radwerk-mitte-wortmarke-icon.svg`, nie nachbauen oder umfärben
- Buttons mit Verb beschriften, Status immer mit Icon und Wort
- KI-erzeugte Bilder sichtbar mit "KI-generiert" kennzeichnen, Bilder immer mit Alternativtext

## Texte

Per Sie, sachlich, hilfsbereit, warm. Ein konkretes Detail statt einer Floskel. Keine Superlative ohne Beleg, keine absoluten Zusagen wie "wartungsfrei", keine Reichweite ohne Bedingung. Keine erfundenen Namen oder Zahlen über das hinaus, was in den Specs steht.

## Arbeitsweise

- Nicht committen oder pushen ohne ausdrückliche Bitte
- Kleine, gezielte Änderungen an index.html statt Neuschreiben
