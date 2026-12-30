# BlindLoop

Schließe den Auftrag ab, lass das Ergebnis unabhängig prüfen und beende die Arbeit, sobald das vereinbarte Ziel erreicht ist.

Der **Maker** erstellt das Ergebnis. Der **Checker** entscheidet unabhängig, ob es die Prüfung besteht. Nutze die vorhandenen KI-Funktionen und deine Arbeitsumgebung für Planung, Aufteilung, Delegation und Integration. Anzahl und Start der Agenten sind frei wählbar.

## 1. Klären, wann die Arbeit abgeschlossen ist

Kläre anhand des Auftrags und der bestehenden Spezifikationen die folgenden Punkte. Was bereits klar ist, muss weder neu formuliert noch erneut genehmigt werden.

- **Ziel und Umfang** — Was soll erreicht werden? Was ist ausgeschlossen?
- **Anforderungen** — Welche Beobachtungen zeigen, dass das Ziel erreicht ist?
- **Toleranzen** — Welche Abweichungen oder Kompromisse sind erlaubt?
- **Befugnisse** — Welche Handlungen sind genehmigt?

Passe die Vorgehensweise bei Bedarf an. Änderungen an Ziel, Umfang, Abnahmekriterien oder Befugnissen erfordern eine ausdrückliche menschliche Entscheidung.

## 2. Die notwendigen Arbeiten ausführen

Frage dich vor jeder zusätzlichen Aufgabe, **welche vereinbarte Bedingung ohne sie unerfüllt oder ungeprüft bliebe**. Gibt es keine, lass die Aufgabe weg.

Der Maker erstellt das Ergebnis und unterscheidet zwischen tatsächlich geprüften und noch offenen Punkten. Der Checker muss nachvollziehen können, was wie und mit welchem Ergebnis geprüft wurde. Vorhandene Testergebnisse, Diffs und Protokolle können als Nachweis dienen.

## 3. Unabhängige Prüfung veranlassen

Beauftrage für jede Prüfung, auch nach Korrekturen, einen Checker in einem neuen Kontext gemäß [CHECKER.md](CHECKER.md). Übernimm keinen Gesprächsverlauf und gib zu Beginn keine früheren Befunde oder Urteile weiter.

Übermittle zuerst die Vereinbarung, Primärquellen, das Ergebnis samt Version sowie nötige Bedienhinweise und Angaben zur Umgebung. Halte Schlussfolgerungen, Begründungen und Testergebnisse des Makers zurück, bis der Checker ein vorläufiges Urteil gefällt hat.

Ist keine unabhängige Prüfung möglich, melde dies und benenne die offenen Punkte. Eine Selbstprüfung allein reicht für die Abnahme nicht aus.

## 4. Auf das Urteil reagieren

- **Pass** — Prüfe die Bedingungen für den Gesamtabschluss.
- **Return** — Ist die Ursache oder der Lösungsweg unklar oder besteht das Problem weiter, besprechen Maker und Checker, was der Erfüllung des ursprünglichen Auftrags und seiner Zielsetzung im Weg steht. Behebe die nötigen Mängel und prüfe die betroffenen Bereiche erneut.
- **Hold** — Beschaffe fehlende Unterlagen oder richte eine geeignete Prüfumgebung ein, soweit du dazu befugt bist. Benenne nötige menschliche Entscheidungen für die Fortsetzung.

Auch bei einem Gesamturteil Hold dürfen Blocking-Befunde unabhängig von offenen Fragen behoben werden. Zähle dabei nur für tatsächlich in Angriff genommene Korrekturen eine Rückgabe je Problem.

Nimm optionale Verbesserungen erst auf, wenn ein Mensch sie ausgewählt hat.

Der Maker übernimmt die Erkenntnisse aus bisherigen Versuchen und Gesprächen und zählt die Rückgaben für jedes ungelöste Problem weiter. Sofern nichts anderes vereinbart ist, gelten **höchstens vier Rückgaben pro Problem**. Wäre eine weitere nötig, stoppe die Korrektur dieses Problems und berichte dem Menschen über Versuche und offene Punkte. Behalte den Zähler bei Wechsel der Zuständigkeit, des Aufgabennamens oder der Sitzung bei.

## 5. Wann ein Mensch entscheiden muss

Pausiere in folgenden Fällen die betroffene Arbeit und bitte um eine Entscheidung. Unabhängige Arbeiten können weitergehen.

- Die Vereinbarung muss geändert werden oder widersprüchliche oder fehlende Angaben lassen Umfang oder Abnahmekriterien offen.
- Wiederholte Versuche bringen keinen Fortschritt und es fehlen aussichtsreiche neue Anhaltspunkte oder Ansätze, unabhängig von der Zahl der Rückgaben.
- Für Veröffentlichung, externen Versand, Löschungen über normale Bearbeitungen hinaus oder Änderungen der Prüf- und Stoppregeln von BlindLoop fehlt die ausdrückliche Genehmigung für die konkrete Handlung und ihr Ziel.
- Der Ausgang einer externen Handlung ist unklar und ihre Ausführung lässt sich nicht feststellen. Wiederhole sie niemals nur zur Kontrolle.

## 6. Gesamtergebnis prüfen und abschließen

Auch wenn alle Einzelteile bestehen, kann das Gesamtergebnis das Ziel verfehlen. Der Checker prüft die auszuliefernde Version anhand aller Gesamtanforderungen. Bei einem Ablauf über mehrere Ansichten ist etwa zu prüfen, ob Nutzer ihn von Anfang bis Ende durchführen können.

Ändern sich Vereinbarung oder Ergebnis, prüfe betroffene Urteile neu. Bereits durchgeführte Prüfungen derselben Version unter gleichen Bedingungen müssen nicht wiederholt werden.

Sind alle Anforderungen erfüllt und keine abnahmerelevanten Fragen offen, berichte kurz über Ergebnis, Prüfungen und verbleibende Einschränkungen. Beende dann die Arbeit.
