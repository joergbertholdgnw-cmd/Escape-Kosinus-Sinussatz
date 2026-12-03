# Das Vermessungsamt – Escape-Spiele zum Sinus- und Kosinussatz

Digitale Escape-Spiele für Mathematik, Jahrgang 9 (Gymnasium). Jedes Spiel ist eine einzelne HTML-Datei, die ohne Installation im Browser läuft, auf Tablet, Smartphone oder PC. Die Seiten laden nichts von fremden Servern.

| Datei | Inhalt | Lösungswort |
|---|---|---|
| `teil1/index.html` | Teil 1: Sinussatz, 8 Räume in 3 Stufen, Meisterfrage, 1 Sternchen-Aufgabe | DREIECKE |
| `teil2/index.html` | Teil 2: Sinus- und Kosinussatz im Vergleich, 8 Akten in 3 Stufen, Meisterfrage, 2 Sternchen-Aufgaben | GEOMETER |
| `index.html` | Startseite mit Links zu beiden Teilen | |
| `vorlagen/` | Planung, Lösungen und Coding-Prompts zu beiden Teilen, mit Änderungsnotiz zu Version 2 | |

## Ablauf

1. **Ordnen:** gegebene Größen zuordnen (Was liegt sich gegenüber? Ist ein vollständiges Paar bekannt?)
2. **Entscheiden:** Verfahren und Begründung wählen
3. **Rechnen:** Ergebnis eingeben (Komma oder Punkt; Toleranz meist ±0,1 bei Längen, ±0,2° bei Winkeln)
4. **Prüfen:** Plausibilität beurteilen

- **Stufe III (Planen):** In den letzten Räumen bzw. Akten wird zuerst nur das Ergebnis gefragt. Wer nicht weiterkommt, blendet mit „Ich brauche eine Struktur“ die Teilschritte ein (zählt als Tipp).
- **Hinweise:** Bei falschen Antworten gibt es gestufte Hinweise und gezielte Hinweise zu typischen Fehlern (Bogenmaß, Wurzel vergessen, Klammerfehler, Außen- statt Innenwinkel, zweite Lösung übersehen), nie die Lösung.
- **Kontrollfrage:** Nach zwei Fehlversuchen beim Entscheiden muss zuerst die Frage „Ist ein vollständiges Paar bekannt?“ richtig beantwortet werden.
- **Ausgang:** Vor dem Lösungswort steht eine Meisterfrage ohne Teilschritte.
- **Sternchen-Aufgaben:** Nach dem Ausgang gibt es freiwillige Zusatzaufgaben für Schnelle (ohne Buchstaben).

## Hinweise für Lehrkräfte

- **Lehrkraft-Modus:** `teil1/index.html?lehrkraft=1` bzw. `teil2/index.html?lehrkraft=1` öffnet eine Auswahl, mit der man zu jeder Aufgabe springen kann. Übersprungene Aufgaben liefern keinen Buchstaben, und im Ergebnis steht ein Vermerk, dass der Lehrkraft-Modus genutzt wurde.
- **Spielstand:** Er wird nur lokal im Browser gespeichert (localStorage). Beim erneuten Öffnen fragt das Spiel, ob weitergespielt oder neu begonnen werden soll. Das hilft bei geteilten Tablets.
- **Auswertung:** Am Ende zeigt das Spiel Fehlversuche und Tipps pro Aufgabe und pro Arbeitsschritt (Ordnen, Entscheiden, Rechnen, Prüfen, Modellieren, Planen) sowie eine Selbsteinschätzung. Alles lässt sich als Text kopieren, auf Wunsch mit Kürzel. Unten auf der Seite gibt es außerdem „Zwischenstand kopieren“ für alle, die nicht fertig werden.
- **Werte ändern:** Alle Aufgaben, Lösungen, Hinweise und typischen Fehlwerte stehen im Datenteil am Anfang des Scripts (`ROOMS`, `DOOR`, `BONUS`). Der Teil darunter ist die Spiel-Engine. Sie ist in beiden Dateien identisch.
- **Stoppuhr:** Antippen blendet die Zeit aus.

## Auf der Website mathe-koenner

Teil 2 wird von der Website mathe-koenner direkt aus diesem Repository übernommen (Ordner `teil2`). Änderungen hier kommen spätestens nach dem nächtlichen Lauf dort an.

## Online bereitstellen (GitHub Pages)

Unter *Settings → Pages* als Quelle „Deploy from a branch“, Branch `main`, Ordner `/ (root)` wählen. Danach ist die Startseite unter `https://joergbertholdgnw-cmd.github.io/escape-kosinus-sinussatz/` erreichbar.
