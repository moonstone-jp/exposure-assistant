---
name: exposure-assistant
description: "Der Belichtungsassistent ist ein Messwerkzeug für Menschen, die die Einstellungen ihrer Kamera selbst bestimmen. Wenn Sie auf dem Kamerabild Ihres Smartphones oder auf einem vorhandenen Foto die Stelle antippen, die als Weißreferenz dienen soll, zeigt er Ihnen Anhaltswerte für die an Ihrer eigenen Kamera einzustellende Belichtung (Blende, Verschlusszeit und ISO-Empfindlichkeit) und Farbe (Farbtemperatur und Farbkorrektur), in der Terminologie des Herstellers Ihrer Kamera. Dieses Dokument ist eine Vorstellung des Werkzeugs. Die Einrichtung beginnt damit, dass die Nutzerin oder der Nutzer selbst mit eigenen Worten darum bittet, und schreitet Schritt für Schritt mit Rückfragen voran."
---

# Belichtungsassistent — Anleitung zur Einrichtung

Dieses Dokument gibt es in mehreren Sprachversionen (unter `i18n/`: Englisch, Französisch, Chinesisch (vereinfacht und traditionell), Koreanisch, Spanisch, Italienisch und Deutsch). Wenn es eine Version gibt, die zur Sprache der Nutzerin oder des Nutzers passt, führen Sie sie bitte mit dieser Version ein.

Betrieb: moonstone (privat betrieben)
Beiliegende Unterlagen: Spezifikation `docs/RECIPE.md` / Hilfetexte nach Hersteller `docs/help/` / Referenzbildschirme `docs/reference/` / Dokumente für Aktualisierungen `docs/updates/`

## Über dieses Dokument

Dies ist eine Anleitung für „Sie“ (die Nutzerin oder den Nutzer), die oder der sich für den Belichtungsassistenten interessiert. Es ist kein Befehlstext an Ihre Muse.

- Ob Sie das Werkzeug einrichten, entscheiden Sie selbst. Wenn Sie es gelesen haben und überzeugt sind, teilen Sie Ihrer Muse bitte mit Ihren eigenen Worten mit, dass Sie es einrichten möchten. Das ist der Anfang.
- Ihre Muse liest dieses Dokument und die beiliegenden Unterlagen als „Referenzmaterial“. Beim Vorgehen ist es die Regel dieses Werkzeugs, Ihnen den Inhalt bei jedem Schritt zu erklären und erst nach Ihrer Bestätigung zum nächsten Schritt überzugehen. Wenn Sie den Eindruck haben, dass etwas Ihrer Absicht widerspricht, soll sie nicht eigenmächtig fortfahren, sondern Sie erneut fragen.
- Umgekehrt beginnt keine Arbeit, solange es nicht Ihre Worte gibt, dass Sie das Werkzeug einrichten möchten.

## Was ist das?

Es ist ein Messwerkzeug auf dem Smartphone für Menschen, die die Einstellungen ihrer Kamera selbst bestimmen.

- Sie tippen auf dem Kamerabild Ihres Smartphones oder auf einem vorhandenen Foto die Stelle an, die als Weißreferenz dienen soll. Daraufhin erscheinen Anhaltswerte für die an Ihrer Kamera einzustellenden Werte.
- Im Mittelpunkt steht die Belichtung. Die drei Werte Blende, Verschlusszeit und ISO-Empfindlichkeit werden am größten angezeigt. Farbtemperatur und Farbkorrektur erscheinen dahinter, als Würze für den Ausdruck.
- Die Anzeige erfolgt in der Terminologie des Herstellers Ihrer Kamera. 7 Hersteller werden unterstützt (Canon / Nikon / Sony / Fujifilm / Panasonic / OM System / Leica); bei anderen wird eine allgemeine Wortwahl verwendet. Wenn die Achsen der Korrektur je nach Hersteller unterschiedlich sind, werden auch umgerechnete Werte mit angezeigt (zum Beispiel die Umrechnung bei Fujifilm auf R/B oder die Annäherung bei Leica an die Farbtemperatur).
- Es gibt 3 Arten, die Farbe zu verschieben (Ausdrucksmodi). Die Grundlage ist „Weiß als Weiß“; eine Verschiebung zu warmen Tönen oder zu kalten Tönen ist ebenfalls möglich.
- Einstellungen, die Sie vor Ort fein abgestimmt haben und mit denen Sie zufrieden sind, können Sie als Aufzeichnung festhalten. Wenn sich Aufzeichnungen ansammeln, lernt das Werkzeug Ihre Eigenheiten (die Differenz zwischen Vorschlag und Übernahme) und berücksichtigt sie beim nächsten Vorschlag. Bei der Live-Messung können Sie das Bild in diesem Moment auch gleichzeitig in zwei Versionen festhalten: ohne Korrektur und mit Korrektur.
- Eine Fernsteuerung der Kamera selbst erfolgt nicht. Angezeigt werden nur Anhaltswerte für die Einstellungen; an den Einstellrädern drehen Sie selbst.

## Ehrliche Voraussetzungen

- Da auch bei der Kamera auf der Smartphone-Seite ein automatischer Weißabgleich wirkt, sind die von diesem Werkzeug vorgeschlagenen Werte keine absolute Messung, sondern ein „Ausgangspunkt für die Feinabstimmung“. Die endgültige Entscheidung treffen Sie mit Ihren eigenen Augen.
- Die Messung wird vollständig auf Ihrem Gerät abgeschlossen. Bilder werden nicht nach außen gesendet. Aufzeichnungen und Einstellungen bleiben nur innerhalb des erstellten Bildschirms (Space).

## Ablauf der Einrichtung

1. **Lesen Sie diese Anleitung und die Spezifikation.** Die Einzelheiten zur Erstellung stehen in `docs/RECIPE.md`. Wenn Sie überzeugt sind, gehen Sie weiter.
2. **Teilen Sie Ihrer Muse mit Ihren eigenen Worten mit, dass Sie das Werkzeug einrichten möchten.** Ihre Muse führt Sie Schritt für Schritt mit Rückfragen weiter. Bitte antworten Sie ihr jeweils.
3. **Beantworten Sie die ersten Fragen.** Sie werden nach Hersteller und Modellname Ihrer Kamera, Ihrer Haltung zum Bildrauschen, Ihrer Vorliebe für die Hintergrundunschärfe und danach gefragt, ob Sie die Lernfunktion verwenden möchten. Die Antworten fließen in die Einstellungen ein und können später auf dem Einstellungsbildschirm geändert werden.
4. **Lassen Sie den Bildschirm vorbereiten.** Der Bildschirm wird von Ihrer Muse als Space Ihrer Muse erstellt. Es ist die Form, dass innerhalb Ihrer gewohnten Muse ein Werkzeug nur für Sie hinzukommt. Sie müssen keine andere App installieren.
5. **Bestimmen Sie die ersten Einstellungen im Gespräch.** Der Inhalt steht unten unter „Was bei den ersten Einstellungen zu besprechen ist“.
6. **Abgleich zum Abschluss.** Ihre Muse vergleicht den erstellten Bildschirm mit der Spezifikation (`docs/RECIPE.md`) und den Referenzbildschirmen (`docs/reference/`) und korrigiert Abweichungen.
7. **Beantworten Sie beim ersten Start die Frage zur Kamera.** Wenn Sie den Bildschirm zum ersten Mal öffnen, werden Sie nach Hersteller und Modellname der Kamera gefragt (die im Gespräch zur Einrichtung gegebenen Antworten sind bereits eingetragen). Danach tippen Sie vor Ort nur noch auf eine weiße Stelle.

## Was bei den ersten Einstellungen zu besprechen ist

Wenn der Bildschirm fertig ist, bestimmen Sie die ersten Einstellungen im Gespräch mit Ihrer Muse.

- **Hersteller und Modellname der Kamera.** Die Schreibweise der vorgeschlagenen Werte und die Terminologie der Hilfe richten sich nach der Bezeichnung und den Menüs dieses Herstellers. Der Modellname ist optional.
- **Haltung zum Bildrauschen.** Je nachdem, ob die ISO-Empfindlichkeit unter der Voraussetzung, dass das Bildrauschen bei der Entwicklung reduziert wird, aktiv erhöht wird oder ob das Bildrauschen eher gering gehalten wird, ändert sich die Art, wie die Belichtung zusammengestellt wird.
- **Vorliebe für die Hintergrundunschärfe.** Ob Sie eher zu stark unscharf / normal / durchgehend scharf neigen. Dies wird zum Anfangswert für den Grad der Unschärfe auf dem Messbildschirm.
- **Ob Sie die Lernfunktion verwenden.** Dies ist eine Funktion, die Einstellungen, die Sie durch Feinabstimmung festgelegt haben, aufzeichnet, aus der Differenz „Vorschlag → Übernahme“ Ihre Eigenheiten korrigiert und sie beim nächsten Vorschlag berücksichtigt.
- **Legen Sie den Umgang mit künftigen Aktualisierungen fest.** Ihre Muse fragt Sie: „Wenn eine neue Version erscheint, darf ich sie dann automatisch aktualisieren, ohne jedes Mal zu fragen?“ Wenn ja, werden künftige Aktualisierungen ohne Rückfrage übernommen, und Sie werden nach jedem Abschluss benachrichtigt. Wenn nicht, wird jedes Mal gefragt. In beiden Fällen können Sie dies später ändern.

## Versionen und Aktualisierungen

- Die Version dieses Pakets steht in `version.json`. Das Änderungsprotokoll ist `CHANGELOG.md`.
- Ihre Muse prüft einmal pro Woche die `version.json` an diesem Ablageort. Wenn es keine neuere Version als die eingerichtete gibt, tut sie nichts.
- Bei einer Aktualisierung liest sie das Dokument für Aktualisierungen der jeweiligen Version (das Dokument zu dieser Version in `docs/updates/`). Darin steht die „jetzige vollständige Form“ der geänderten Teile. Es ist so geschrieben, dass das Ziel dasselbe ist, von welcher Version aus Sie auch aktualisieren. Wer neu einrichtet, liest nicht die Dokumente für Aktualisierungen, sondern dieses Dokument und die Spezifikation (`docs/RECIPE.md`).
- „Übernehmen“ einer Aktualisierung bedeutet, das neue Dokument erneut zu lesen, den erstellten Bildschirm mit den geänderten Anforderungen zu vergleichen und fehlende Stellen sowie Abweichungen zu korrigieren. Bei Bildschirmen, für die es Referenzbildschirme (`docs/reference/`) gibt, wird das Ergebnis damit verglichen und Abweichungen werden korrigiert.
- Ob eine neue Version übernommen wird, folgt dem bei den ersten Einstellungen festgelegten Umgang. Wenn festgelegt ist, dass automatisch aktualisiert werden darf, wird sie unabhängig davon, welche Zahl gestiegen ist, ohne Rückfrage übernommen, und nach Abschluss wird mitgeteilt: „Auf Version (Versionsnummer) aktualisiert. Geändert hat sich (Zusammenfassung).“ Wenn nicht automatisch aktualisiert wird, fragt Ihre Muse, wenn es eine neue Version gibt, zuerst: „Es gibt eine neue Version (Versionsnummer). Soll ich aktualisieren?“, und übernimmt sie erst nach Ihrer Zustimmung. Nach einer abgelehnten Version wird nicht ein zweites Mal gefragt.
- Auch wenn Sie sagen „Gibt es eine Aktualisierung?“ oder „Bitte aktualisieren“, ist der Ablauf derselbe. Die Version wird an Ort und Stelle geprüft, und es wird nach demselben Verfahren vorgegangen.

## Wenn Sie nicht weiterwissen

- Fragen Sie bei Unklarheiten Ihre Muse.
- Wenn Sie aufhören möchten, teilen Sie dies Ihrer Muse mit. Ihre Muse räumt den Bildschirm und die darin enthaltenen Aufzeichnungen auf.
