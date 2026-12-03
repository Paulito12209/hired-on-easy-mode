# Unternehmensseite

Datei: `unternehmen/<firma>.md`. Der Name kommt bevorzugt aus der Anzeige (Logo, „Über uns“), sonst aus der Unternehmens-URL.

## Kopf

```
---
firma: …
website: …
stellenlink: …
angebot: kurz, ein Satz
keywords: [ … ]
bewerbungen:
  - ../bewerbungen/<firma>-<rolle>/bewerbung.md
stand: JJJJ-MM-TT, Scan ok
---
```

Neue Bewerbungen werden in `bewerbungen` ergänzt, bestehende bleiben.

## Inhalt

Der Inhalt darf nie leer bleiben. Auch wenn die Website wenig hergibt, legst du die Struktur an und markierst Lücken klar.

### 1. Unternehmensprofil (Research)

- Kurzüberblick (ein Absatz)
- Gründung und Historie (sonst „Unklar“)
- Produkte und Services (sonst „Nicht eindeutig auffindbar“)
- Mission und Werte (sonst „Unklar“)
- Kunden und Zielgruppen (sonst „Unklar“)
- Aktuelles (News, Blog), nur wenn relevant, sonst „Nichts Relevantes gefunden“

### 2. Interview-Vorbereitung

Siehe `interview.md`.

## Wenn kaum Infos auffindbar sind

- Überschriften trotzdem anlegen.
- Je Abschnitt 3 bis 6 Bullets, die klar sagen, was fehlt („Auf der Website nicht ersichtlich: Produkte und Services“).
- In `stand` einen kurzen Hinweis (zum Beispiel „Scan ok, aber Website sehr dünn“).
- Die Interview-Vorbereitung bleibt vollständig, sie lässt sich aus Rolle und Keywords ableiten.
- Keine Fakten erfinden. Belegtes und Hypothesen getrennt halten.
