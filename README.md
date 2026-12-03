# Hired on Easy Mode

Du hast eine Stellenanzeige gefunden und willst dich bewerben? Gib Claude den Link. Du bekommst fertige Entwürfe für deine Bewerbung, ohne alles von Hand zu schreiben.

## Checkliste: Kann es losgehen?

- [ ] Ich habe die **Claude Desktop App** (kostenlos herunterladen auf claude.ai/download).
- [ ] Ich bin dort eingeloggt.
- [ ] Ich habe Claude den **Link zu diesem Repo** gegeben, damit er den Skill einrichtet (siehe Schritt 1).
- [ ] Ich habe Claude meine **Eckdaten** gegeben (Lebenslauf, Erfahrung, Skills), einmalig (siehe Schritt 2).
- [ ] Ich habe einen **Link zu einer Stellenanzeige** zur Hand.

Alles abgehakt? Dann weiter.

## Was ist das hier?

Ein „Skill“ ist eine Anleitung, die Claude auf Abruf befolgt. Dieser Skill heißt `bewerbung`. Er macht aus **einem Link** zur Stellenanzeige:

1. **Über mich**: ein kurzer Text über dich (höchstens 68 Wörter), passend zur Stelle.
2. **Geforderte Unterlagen**: was die Firma von dir verlangt (Anschreiben, Zeugnisse, Gehaltsvorstellung …).
3. **Anschreiben**: ein Entwurf, konkret und ohne Floskeln.
4. **Firmen-Steckbrief**: was die Firma macht, was man über sie weiß und was unklar ist.
5. **Vorbereitung aufs Gespräch**: mögliche Fragen, Stichpunkte für deine Antworten und eigene Fragen an die Firma.

Claude erfindet nichts. Alles stammt aus der Anzeige, der Firmenwebsite oder deinen eigenen Angaben. Claude schickt auch nichts ab. Du bekommst nur Entwürfe, die du prüfst.

## So richtest du es ein (einmalig)

### Schritt 1: Skill bei Claude anlegen

Einfachste Variante, ohne Technik: Öffne die Claude Desktop App und schreibe:

> Lege aus diesem GitHub-Repo einen Skill an: https://github.com/Paulito12209/hired-on-easy-mode (Ordner `skills/bewerbung`). Er soll mit `/bewerbung` aufrufbar sein.

Wenn du lieber das Terminal benutzt (Claude Code):

```bash
git clone https://github.com/Paulito12209/hired-on-easy-mode.git
mkdir -p ~/.claude/skills
cp -R hired-on-easy-mode/skills/bewerbung ~/.claude/skills/
```

### Schritt 2: Deine Eckdaten hinterlegen

Beim ersten Aufruf fragt Claude dich nach deinen Eckdaten (Name, Erfahrung, Ausbildung, Skills, Projekte) und speichert sie in einer Datei `profil.md` **auf deinem Rechner**. Du kannst auch die Vorlage [`profil/profil.example.md`](profil/profil.example.md) selbst ausfüllen.

Deine `profil.md` und alle Ergebnisse werden nie in dieses Repo hochgeladen.

## So benutzt du es (jedes Mal)

Tippe in Claude:

```
/bewerbung https://link-zur-stellenanzeige.de
```

Warte kurz. Du findest die Ergebnisse als Dateien in deinem Arbeitsordner:

```
bewerbungen/<firma>-<rolle>/bewerbung.md     Über mich, Unterlagen, Anschreiben
unternehmen/<firma>.md                        Firmen-Steckbrief und Gesprächsvorbereitung
```

Rufst du den Befehl für dieselbe Stelle noch einmal auf, werden die Dateien aktualisiert statt doppelt angelegt.

## Der Schnellzugriff

Du musst dafür nicht erst das große Claude-Fenster öffnen. Bei der Claude Desktop App gibt es eine kleine Eingabeleiste, die über allem anderen erscheint. Dort reicht es, `/bewerbung` und den Link einzufügen.

**Auf dem Mac:** Drücke **zweimal schnell die Option-Taste (⌥)**. Die Leiste erscheint. Das Kürzel lässt sich in der App unter Einstellungen, Allgemein ändern (zum Beispiel auf Option + Leertaste). Beim ersten Mal fragt macOS nach Rechten (Bedienungshilfen und Bildschirmaufnahme). Die App muss dafür laufen, sie darf im Hintergrund sein.

**Auf Windows:** Laut Claude-Hilfe gibt es die Schnelleingabe bisher nur auf dem Mac. Auf Windows öffnest du einfach die Claude Desktop App und tippst `/bewerbung` mit dem Link in ein neues Gespräch. Manche Quellen nennen auch `Strg + Alt + Leertaste`. Das ist nicht bestätigt, probiere es aus oder schau in den Einstellungen der App nach.

## Wenn etwas nicht klappt

- **Claude kennt `/bewerbung` nicht:** Der Skill ist noch nicht angelegt. Mache Schritt 1 erneut und starte ein neues Gespräch.
- **Die Anzeige lässt sich nicht öffnen** (zum Beispiel hinter einem Login): Claude sagt das und legt kein Anschreiben an. Kopiere den Text der Anzeige ins Gespräch.
- **Das Ergebnis klingt nicht nach dir:** Ergänze in deiner `profil.md` unter „Präferenzen“ den gewünschten Ton und ein paar eigene Beispielsätze.

## Gut zu wissen

- Alles bleibt auf deinem Rechner. Es gibt kein Konto und keinen Server bei diesem Projekt.
- Die Anweisungen stammen aus einem Notion-Agenten, der dasselbe in einer Notion-Datenbank gemacht hat. Hier sind daraus normale Dateien geworden, damit es ohne Notion funktioniert.
- Wenn du etwas ändern willst, steht der Ablauf in [`skills/bewerbung/SKILL.md`](skills/bewerbung/SKILL.md) und die Regeln für Anschreiben, Firmen-Steckbrief und Gespräch in [`skills/bewerbung/references/`](skills/bewerbung/references/).
