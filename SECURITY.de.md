🇩🇪 Deutsch | 🇬🇧 [English](SECURITY.md)

# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist ein Kurs für Anfänger, kein Produkt mit Bereitschaftsdienst. Eine
Antwort kann ein paar Tage dauern. Ein Dankeschön gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release.

## Das Wichtigste zuerst: dieser Code ist zum Lernen, nicht zum Betreiben

Der Beispielcode in [`courses/`](courses/) ist auf **Verständlichkeit**
geschrieben, nicht auf Härtung. Zwei Kurse bauen einen echten Server:

- `courses/10-rest-api` — eine Tasks-API mit Express
- `courses/11-notes-app` — eine Notiz-Anwendung mit Express und SQLite

Beide haben **keine Anmeldung, keine Rechteprüfung und keine Begrenzung der
Anfragen**. Sie sind dafür gedacht, auf dem eigenen Rechner zu laufen, während
man den Kurs durcharbeitet. Wer sie unverändert ins Netz stellt, stellt eine
offene Datenbank ins Netz. Das ist kein Fehler des Kurses — aber es gehört
gesagt, und es steht deshalb hier.

Dass dieser Beispielcode nicht abgesichert ist, ist also **keine** Meldung.
Eine Meldung ist es, wenn der Kurs eine unsichere Vorgehensweise **als richtig
lehrt** — etwa eine SQL-Abfrage durch Zeichenkettenverkettung oder
ungeprüfte Ausgabe ins DOM, ohne das zu benennen. Anfänger schreiben ab, was
hier steht. Ein solcher Fund wiegt schwerer als eine Lücke in einem Werkzeug,
das nur ich benutze.

## Weitere Angriffsfläche

- **Die Abhängigkeiten der Beispiele.** Jeder Express-Kurs hat sein eigenes
  Lockfile. Dependabot hält sie aktuell, und die Sicherheitswarnungen sind
  eingeschaltet — wer den Kurs klont, soll sich keine bekannte Schwachstelle
  mitinstallieren.
- **Die CI.** Sie prüft Verweise und die Paare der zweisprachigen Dateien.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Verweise und zweisprachige Dateipaare werden geprüft | `.github/workflows/ci.yml` |
| Jedes Beispiel mit Abhängigkeiten hat ein eigenes Lockfile | `courses/*/code/package-lock.json` |
| Dependabot wöchentlich, Sicherheitswarnungen, private Meldung | `.github/dependabot.yml`, Repository-Einstellungen |
