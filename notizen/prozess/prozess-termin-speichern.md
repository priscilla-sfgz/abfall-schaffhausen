# Entwicklungsschritt: «Termin speichern»

App: Abfall Schaffhausen (https://abfall-schaffhausen.vercel.app)
Ausgewählter Schritt: Wie man Abfuhrtermine im Kalender speichert – vom Stern zum Balken.

---

## 1. Idee

Man soll die Termine für «Abfallart + Strasse» speichern können. Sie erscheinen dann im Kalender-Tab und lösen Push-Erinnerungen aus.

Mein Prompt (21.11.2026):
> «Stern mit Dropdown "Alle Termine / nur diesen Termin". Klickt man daneben, werden alle Termine gespeichert. Stern wegtippen löscht alle Termine. Immer die Kombination Abfall + Strasse.»

Vorbild: Stern als «Favorit», wie man ihn aus vielen Apps kennt.

## 2. Erstes Resultat

Ein Stern oben rechts im grünen Kopf des Ergebnisses. Antippen öffnet die Auswahl «Alle Termine speichern / Nur nächsten Termin speichern».

Bilder: `1-stern.png`, `2-stern-auswahl.png` (Version `603265a`)

## 3. Hindernis

Beim Testen fiel auf: **Es war nicht klar, dass man mit dem Stern Termine speichert.**

Mein Prompt (27.11.2026):
> «Es ist nicht ganz klar, wie man einen Termin hinzufügt (Klick auf den Stern). Wie kann ich das machen, ohne dass es zu fest auffällt oder unangenehm aussieht?»

Ein Symbol allein ist nicht selbsterklärend. Gleichzeitig sollte die Lösung das ruhige Design nicht stören.

## 4. Gezielte Entscheidungen

Claude schlug drei Varianten vor: Wort neben dem Stern, einmaliger Hinweis als Sprechblase, gelber Knopf in der Karte. Ich habe keine davon genommen, sondern eine eigene Lösung beschrieben:

> «Was wenn wir unter dem Block des Ergebnisses einen grauen Balken direkt anhängen mit "Termin speichern"? Und den Stern wegnehmen? Wenn die Strasse nicht angegeben ist, soll stehen "Zum Speichern Strasse wählen".»

Danach habe ich den Balken in kleinen Schritten verbessert, jeweils mit einem eigenen Commit:

| Version | Beobachtung | Entscheidung |
|---|---|---|
| `a913f3f` | Grauer Balken funktioniert, Text ist klar | Stern entfernt, Text statt Symbol |
| `25ca911` | Zu wenig Kontrast; Auswahl erscheint *über* dem Balken | dunkleres Grau, gelber Stern ohne Kontur, Auswahl *unter* den Balken |
| `f79570f` | Grau wirkt fremd im Schwarz-Gelb-Design | weiss wie die Abschnitte, mit Strich darüber |
| `0c43f5d` | Text zentriert, Strich zu dick | linksbündig wie die Abschnitt-Titel |
| `9944c8e` | Strich schwarz, die anderen Linien sind grau | grauer Strich wie alle anderen Linien |

Leitgedanke bei jeder Entscheidung: **Gleiches gleich gestalten.** Der Balken soll aussehen wie ein weiterer Abschnitt der Karte, nicht wie ein Fremdkörper.

Bilder: `3-grauer-balken.png`, `4-dunkler-menue-unten.png`, Übersicht: `0-alle-versionen.png`

## 5. Resultat

Unten an der Ergebnis-Karte steht «☆ Termin speichern», linksbündig und mit grauer Linie wie die anderen Abschnitte. Nach dem Speichern steht dort «★ Termin gespeichert» mit gelbem Stern. Ohne Strasse steht «Zum Speichern Strasse wählen», und Antippen springt ins Strassenfeld.

Bilder: `5-resultat.png`, `6-resultat-auswahl.png` (Version `9944c8e`)

**Was ich gelernt habe:**
- Ein Wort ist eindeutiger als ein Symbol. Den Fehler hat erst ein Test mit anderen Personen gezeigt.
- Kleine Schritte mit je einem Commit machen den Weg nachvollziehbar und jederzeit umkehrbar.
- Feste Design-Regeln wie «weisse Flächen, gleiche Linien, linksbündig» helfen beim Entscheiden.
