# Vorab-Check: Lohnt sich die Bewerbung?

Läuft bei jedem `/bewerbung <Link>` als erster Schritt, bevor Texte entstehen. Ziel: keine Zeit mit Stellen verlieren, die nicht passen oder gar nicht besetzt werden sollen.

## 1. Eckdaten aus der Anzeige

Lies die Anzeige und halte fest. Fehlt eine Angabe, schreibe „nicht angegeben“, rate nicht.

- Firma, Rolle, Senioritätslevel
- Arbeitsort und Arbeitsmodell: Remote, hybrid oder vor Ort. Bei Remote auch Einschränkungen (Land, Zeitzone, Reisetätigkeit)
- Gehalt oder Gehaltsspanne, mit Angabe, ob brutto oder netto, pro Monat oder pro Jahr
- Vertragsart: unbefristet, befristet, Probezeit, Vollzeit oder Teilzeit
- Kernaufgaben (3 bis 5 Stichpunkte)
- Muss-Anforderungen und Kann-Anforderungen getrennt
- Sprachen und Niveau
- Arbeitgeber oder Vermittler: Ist die Firma, für die man arbeiten würde, genannt?

## 2. Abgleich mit dem Profil

Die Kriterien stehen in `profil.md` im Abschnitt „Suchkriterien“. Fehlt der Abschnitt, frage einmal nach (Arbeitsmodell, Mindestgehalt, Wunschrollen, Ausschlüsse) und ergänze ihn.

Prüfe jedes Kriterium und markiere es mit **erfüllt**, **nicht erfüllt** oder **unklar**:

- **Arbeitsmodell:** passt es zur Vorgabe, etwa „nur Remote“?
- **Gehalt:** Liegt die Angabe über dem Mindestgehalt? Ist das Mindestgehalt netto angegeben und die Anzeige brutto, schätze grob um und schreibe dazu, dass es eine Schätzung ist. Wenn die Anzeige kein Gehalt nennt: „unklar“ und als Frage fürs Gespräch notieren. Ein Bonus oder eine Provision zählt nicht zum Fixgehalt.
- **Rolle:** gehört sie zu den Wunschrollen, zu den Notlösungen oder zu den Ausschlüssen? Achte auf versteckte Vertriebsaufgaben: Kaltakquise, Outbound-Telefonate, Abschlussziele, Upselling-Quoten.
- **Muss-Anforderungen:** Welche erfüllt das Profil belegt, welche fehlen? Nichts dazuerfinden.
- **Sprache und Ort:** passt das zu den Angaben im Profil?

## 3. Geisterstellen-Check

Suche nach Warnsignalen. Belege jedes mit dem, was du gesehen hast.

- **Alter:** Veröffentlichungsdatum ermitteln. Älter als etwa 30 Tage ist ein Warnsignal, älter als 60 Tage ein starkes.
- **Firmenseite:** Steht dieselbe Stelle auf der Karriereseite der Firma oder in ihrem Bewerbungssystem (zum Beispiel Greenhouse, Lever, Ashby, Personio, Join)? Wenn ja, diesen direkten Link notieren und für die Bewerbung empfehlen. Wenn nein, ist das ein Warnsignal.
- **Wiederholt ausgeschrieben:** Taucht dieselbe Stelle mehrfach mit neuem Datum auf?
- **Vermittler:** Wird die Firma nicht genannt oder steht dort „im Auftrag eines Partners“, ist das ein Warnsignal.
- **Vage Anzeige:** keine klaren Aufgaben, kein Team, kein Vorgesetzter, nur Schlagworte.
- **Betrugsmerkmale:** Zahlung verlangt, sensible Daten (Ausweis, Kontonummer) schon vor dem Gespräch, Kontakt nur über Messenger, unrealistisch hohes Gehalt. Bei solchen Merkmalen sofort abbrechen und warnen.

Ergebnis: **wirkt echt**, **zweifelhaft** oder **wahrscheinlich Geisterstelle**, mit einem Satz Begründung.

## 4. Urteil

Genau eines:

- **Bewerben:** alle Ausschlusskriterien erfüllt, keine starken Warnsignale.
- **Mit Vorbehalt:** etwas ist unklar (meist das Gehalt) oder es gibt leichte Warnsignale. Nenne, was im Gespräch oder vorher zu klären ist.
- **Überspringen:** ein Ausschlusskriterium ist nicht erfüllt, oder es ist wahrscheinlich eine Geisterstelle oder ein Betrug.

## 5. Was danach passiert

- **Bewerben** und **Mit Vorbehalt:** Der normale Ablauf aus `SKILL.md` läuft weiter. Bei „Mit Vorbehalt“ kommen die offenen Punkte in die Interview-Vorbereitung als eigene Fragen.
- **Überspringen:** Kein Anschreiben, keine Unternehmensseite. Lege nur `bewerbung.md` mit Kopf und Abschnitt **Vorab-Check** an, mit `status: übersprungen`. So wird dieselbe Stelle nicht noch einmal geprüft. Will die Person sich trotzdem bewerben, sagt sie das, und der normale Ablauf läuft.

## Format des Abschnitts in `bewerbung.md`

```
## Vorab-Check

Urteil: Bewerben | Mit Vorbehalt | Überspringen
Echtheit: wirkt echt | zweifelhaft | wahrscheinlich Geisterstelle (Grund)
Direkter Bewerbungslink: … (oder „nicht gefunden“)

| Kriterium | Anzeige | Ergebnis |
|---|---|---|
| Arbeitsmodell | … | erfüllt / nicht erfüllt / unklar |
| Gehalt | … | … |
| Rolle | … | … |
| Muss-Anforderungen | … | … |
| Sprache, Ort | … | … |

Offene Fragen: …
```
