# Hired on Easy Mode

Ein Claude-Skill, der aus einem Link zur Stellenanzeige alle Bewerbungsunterlagen erstellt. Er ist die Nicht-Notion-Version eines Notion-Agents, der das bisher automatisch in einer Datenbank erledigt hat. Alles läuft lokal in Markdown-Dateien, ohne Konto und ohne Notion.

## Was du bekommst

Du gibst einen Link, der Skill liefert:

- **Über mich** (höchstens 68 Wörter), auf die Stelle zugeschnitten
- **Geforderte Unterlagen** aus der Anzeige, mit Platzhaltern für Gehalt und Starttermin
- **Anschreiben** als Entwurf (BBB-Prinzip, Skill-Sektion, konkretes Beispiel, passende Anrede)
- **Unternehmensprofil** mit Research und Lücken klar markiert
- **Interview-Vorbereitung** mit möglichen Fragen, Antwort-Stichpunkten und eigenen Fragen ans Unternehmen

## Benutzen

```
/bewerbung https://beispiel.de/jobs/frontend-entwickler
```

Beim ersten Mal fragt der Skill dich nach deinem Profil und legt `profil.md` an. Danach genügt der Link. Ergebnisse liegen in:

```
bewerbungen/<firma>-<rolle>/bewerbung.md
unternehmen/<firma>.md
```

Ein erneuter Aufruf für dieselbe Stelle aktualisiert die Dateien, statt neue anzulegen.

## Installieren

**Claude Code (Terminal):**

```bash
git clone https://github.com/Paulito12209/hired-on-easy-mode.git
mkdir -p ~/.claude/skills
cp -R hired-on-easy-mode/skills/bewerbung ~/.claude/skills/
```

Danach in Claude Code `/bewerbung <Link>` eingeben.

**Claude Desktop:** Den Ordner `skills/bewerbung` als ZIP packen und in den Einstellungen unter den Skills hochladen. Dann in einem neuen Chat `/bewerbung` und den Link eingeben.

Wie sich die kleine Schnellleiste der Desktop-App öffnen lässt, steht in den Einstellungen der App (Tastenkürzel dort einsehbar und änderbar).

## Profil

Vorlage: [`profil/profil.example.md`](profil/profil.example.md). Kopiere sie nach `profil.md` und fülle sie aus. `profil.md`, `bewerbungen/` und `unternehmen/` stehen in der `.gitignore` und werden nie hochgeladen.

## Grundsätze

- Nichts wird erfunden. Alles stammt aus der Anzeige, der Unternehmenswebsite oder deinem Profil.
- Nichts wird versendet. Du bekommst Entwürfe.
- Keine Floskeln, 1 bis 2 konkrete Beispiele statt Behauptungen.

## Herkunft

Die Anweisungen sind aus dem Notion-Custom-Agent „CV Taylor“ abgeleitet und von Notion-Datenbanken auf Dateien umgestellt: Die Bewerbungsdatenbank wird zu `bewerbungen/`, die Unternehmensdatenbank zu `unternehmen/`, Relationen werden zu Links im Dateikopf.
