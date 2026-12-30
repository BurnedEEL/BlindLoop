[English](../../README.md) | [日本語](../ja/README.md) | [한국어](../ko/README.md) | [简体中文](../zh-CN/README.md) | [繁體中文](../zh-TW/README.md) | [Français](../fr/README.md) | **Deutsch** | [Русский](../ru/README.md)

# BlindLoop

**Delegiere Arbeit an eine KI, prüfe das Ergebnis am Auftrag und höre auf, sobald das Ziel erreicht ist.**

Kennst du diese Probleme bei größeren KI-Aufträgen?

- Die Arbeit entfernt sich allmählich vom ursprünglichen Ziel.
- Die KI feilt an Details, während die Hauptfunktion unfertig bleibt.
- Sie meldet den Abschluss, ohne das Ergebnis je ausgeführt zu haben.
- Eine zweite KI wiederholt bei der Prüfung einfach die Erklärung der ersten.
- Jede Prüfung liefert neue Verbesserungsideen und die Arbeit nimmt kein Ende.

BlindLoop ist eine schlanke Markdown-Anleitung, die solche Probleme bei der Arbeit mit KI-Werkzeugen wie Codex und Claude Code verringern soll.

## Merkmale

- **Zwei Dateien zum Einstieg** — Keine spezielle Softwareinstallation und kein zusätzliches Aufgabenboard.
- **Vertraute KI nutzen** — Deine KI plant und verteilt die Arbeit. Vor jeder Zusatzaufgabe prüft sie, ob diese für den Auftrag nötig ist.
- **Unabhängige Prüfung per Blind Review** — Der **Checker** vergleicht das tatsächliche Ergebnis mit dem Auftrag, bevor er die Erklärung der Rolle **Maker** liest.
- **Klarer Abschluss** — Nur was für die vereinbarten Bedingungen nötig ist, wird nachgebessert. Optionale Verbesserungen bleiben außen vor, bis du sie auswählst.

## Einstieg

1. Lege [BLINDLOOP.md](BLINDLOOP.md) und [CHECKER.md](CHECKER.md) im selben für die KI lesbaren Ordner ab.
2. Ergänze deinen üblichen Auftrag um diesen Satz.

   > Erledige diese Aufgabe gemäß BLINDLOOP.md.

Enthält ein Dokument oder Issue schon Anforderungen oder Abschlusskriterien, reicht ein Verweis. Du kannst deine bisherige Spezifikation und Fortschrittsverwaltung weiterverwenden.

### Wie viel kannst du delegieren?

Kann deine KI die Prüfung mit getrenntem Gesprächsverlauf delegieren, das Urteil empfangen und weiterarbeiten, übernimmt sie nötige Korrekturen und Nachprüfungen ohne neue Anweisung nach jeder Runde.

Ohne Delegation kannst du den Checker in einer neuen Sitzung um Prüfung bitten und das Urteil an die ursprüngliche Sitzung weiterleiten. Start und Automatisierung der Agenten hängen von deiner Umgebung ab.

### Beispielauftrag

> Korrigiere gemäß BLINDLOOP.md den CSV-Export der Produktliste.
> Beim Export einer gefilterten Liste enthält die CSV-Datei auch Produkte, die nicht angezeigt werden.
> Produkte und Reihenfolge sollen der Anzeige entsprechen. Spaltennamen und Dateiname sollen unverändert bleiben.

Der Checker filtert die Liste, exportiert die CSV-Datei und vergleicht sie mit der Anzeige.

| Beobachtung | Urteil |
|---|---|
| Produkte stimmen, Reihenfolge weicht ab. | **Return** (Rückgabe). Auch die Reihenfolge ist vorgegeben. |
| Testdaten zur Prüfung des Filters fehlen. | **Hold** (Zurückstellen). Benötigte Daten bestimmen. |
| Produkte, Reihenfolge, Spaltennamen und Dateiname stimmen. | **Pass** (Bestanden). Hier endet die Arbeit, auch wenn eine Spaltenauswahl praktisch wäre. |

## Unabhängig prüfen

Maker und Checker sind Rollen. Anzahl und Start der Agenten bestimmst du. Entscheidend ist, **was der Checker zu Beginn weiß**.

1. Der Checker leitet das erwartete Ergebnis aus Auftrag, Spezifikationen und Primärquellen ab und prüft dann das tatsächliche Ergebnis.
2. Nach dem vorläufigen Urteil gleicht der Checker Erklärung und Testergebnisse des Makers mit den eigenen Beobachtungen ab.
3. Nach einer Rückgabe können Maker und Checker besprechen, was das Erreichen des Ziels verhindert. Der Maker nutzt die Erkenntnisse für die Korrektur. Ein neuer Checker prüft die überarbeitete Fassung ohne den bisherigen Gesprächsverlauf.

Auch ein separater Agent kann durch den übernommenen Verlauf die Schlussfolgerungen des Makers kennen. Falls eine getrennte Delegation unmöglich ist, starte eine neue Sitzung mit [CHECKER.md](CHECKER.md). Stelle den Zugriff auf dieselbe Version des Ergebnisses sicher.

Ohne unabhängige Prüfung meldet die KI offene Punkte und erteilt keine Freigabe.

## Wann die Arbeit endet oder pausiert

- **Ziel erreicht** — Einzelteile und Gesamtergebnis erfüllen die Anforderungen.
- **Korrekturen stocken** — Standardmäßig sind vier Rückgaben pro Problem möglich. Bei ausbleibendem Fortschritt ohne aussichtsreichen Ansatz fragt die KI schon früher nach.
- **Menschliche Entscheidung nötig** — Die KI pausiert betroffene Arbeiten vor Änderungen der Abnahmekriterien oder vor einer noch nicht genehmigten Veröffentlichung oder externen Übermittlung.

## Optionale Hilfsmittel

Nenne das gewünschte Prüfmodul im Auftrag oder in der bestehenden Spezifikation. Dafür brauchst du keine Vorlage.

> Überarbeite die Ansicht gemäß BLINDLOOP.md. Nutze bei der Prüfung auch modules/ui_review.md.

| Datei | Einsatz |
|---|---|
| `templates/CURRENT_SPEC.md` | Ziel und Abnahmekriterien festhalten. |
| `templates/BOARD.md` | Offene Probleme und Rückgabezähler über Sitzungen hinweg übernehmen. |
| `modules/ui_review.md` | Oberfläche und Bedienbarkeit genauer prüfen. |
| `modules/whole_review.md` | Das Gesamtergebnis etwa vor einer Veröffentlichung genauer untersuchen. |

## Einsatzbereich und Grenzen

BlindLoop eignet sich für überprüfbare Ergebnisse wie Fehlerkorrekturen, Umsetzung einer Spezifikation oder Abgleich mit Primärquellen. Bei der Ideenfindung ist oft noch offen, was ein gutes Ergebnis ausmacht. Dann fehlt die Grundlage für ein Urteil.

BlindLoop besteht aus Markdown-Anweisungen. Agentenstart, getrennte Gesprächsverläufe und Zugriffsrechte hängen von der Umgebung ab. Auch unabhängige Prüfungen können Fehler übersehen. Nutze für folgenreiche Handlungen wie Veröffentlichung und Löschung auch die Berechtigungen und Freigabefunktionen deiner Umgebung.

## Lizenz

[MIT License](https://github.com/BurnedEEL/BlindLoop/blob/main/LICENSE)
