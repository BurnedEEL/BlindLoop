# Prüfung des Gesamtsystems

Dieses optionale Modul hilft vor Veröffentlichungen oder bei zusammengeführten Änderungen, Unstimmigkeiten zwischen Teilen zu finden. Ist es vereinbart, prüft der Checker gemäß [CHECKER.md](../CHECKER.md) die auszuliefernde Version.

## Prüfumfang vom Ziel ableiten

Bestimme anhand von Auftrag und Primärquellen den Einstieg der Nutzer und das angestrebte Ergebnis. Beziehe auch Bereiche außerhalb der direkten Änderungen ein, wenn vereinbarte Bedingungen betroffen sein könnten, etwa Funktionen mit gemeinsamen Daten oder Einstellungen.

## Zusammenspiel prüfen

Nutze die für Ergebnis und Vereinbarung relevanten Prüfpunkte.

- **Übergaben** — Verwende die tatsächliche Ausgabe eines Schritts im nächsten. Prüfe Werte, Formate, Einheiten und Reihenfolge.
- **Bestehendes Verhalten** — Prüfe andere betroffene Nutzungswege auf weiterhin erforderliches Verhalten.
- **Gesamtwirkung** — Auch einzeln korrekte Änderungen können zusammen das ursprüngliche Ziel gefährden oder unnötigen Aufwand verursachen. Erfüllt das Gesamtergebnis Ziel und Anforderungen, gilt eine weitere Erleichterung als **Suggestion**.
- **Auslieferung und Verweise** — Prüfe benötigte Änderungen in der ausgelieferten Version sowie zugehörige Dokumentation, Links und Einstellungen. Prüfe nach Umbenennungen oder Verschiebungen, ob noch veraltete Verweise vorhanden sind.

Produktfilter und CSV-Export können ihre Einzeltests bestehen, obwohl der Filter den Export nie erreicht. Filtere in der Oberfläche, exportiere direkt aus dieser Ansicht und vergleiche Produkte und Reihenfolge mit der Anzeige.

## Urteil

Fasse Version, geprüfte Wege, Ergebnisse und Nachweise zusammen und beurteile das Ganze. Ist ein abnahmerelevanter Weg ungeprüft, wähle **Hold** und benenne die fehlende Prüfung. Einzelne Erfolge reichen für die Gesamtabnahme nicht aus.

Prüfe nach einer Korrektur den fehlerhaften Weg und betroffene Bereiche erneut. Gültige Ergebnisse für dieselbe Version unter gleichen Bedingungen sind wiederverwendbar. Melden Einzel- und Gesamtprüfung bei derselben Einreichung dasselbe Problem, zählt nur eine Rückgabe.

Eine bestandene Gesamtprüfung genehmigt weder Veröffentlichung noch externen Versand.
