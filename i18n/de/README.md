# Belichtungsassistent

Dies ist ein Messwerkzeug auf dem Smartphone für Menschen, die die Einstellungen ihrer Kamera selbst bestimmen. Wenn Sie auf dem Kamerabild Ihres Smartphones oder auf einem vorhandenen Foto die Stelle antippen, die als Weißreferenz dienen soll, erscheinen Anhaltswerte für die an Ihrer eigenen Kamera einzustellenden Werte.

Im Mittelpunkt steht die Belichtung. Die drei Werte Blende, Verschlusszeit und ISO-Empfindlichkeit werden am größten angezeigt. Farbtemperatur und Farbkorrektur erscheinen dahinter, als Würze für den Ausdruck.

- Die Anzeige erfolgt in der Terminologie des Herstellers Ihrer Kamera. Die unterstützten Hersteller sind die 7 Canon / Nikon / Sony / Fujifilm / Panasonic / OM System / Leica. Wenn die Achsen der Korrektur je nach Hersteller unterschiedlich sind, werden auch umgerechnete Werte mit angezeigt.
- Es gibt 3 Arten, die Farbe zu verschieben (Ausdrucksmodi): „Weiß als Weiß“, „Warme Töne“ und „Kalte Töne“.
- Einstellungen, die Sie vor Ort fein abgestimmt haben und mit denen Sie zufrieden sind, bleiben als Aufzeichnung erhalten; wenn sich Aufzeichnungen ansammeln, lernt das Werkzeug Ihre Eigenheiten und berücksichtigt sie beim nächsten Vorschlag.
- Eine Fernsteuerung der Kamera selbst erfolgt nicht. Angezeigt werden nur Anhaltswerte für die Einstellungen. Da auch auf der Smartphone-Seite ein automatischer Weißabgleich wirkt, sind die vorgeschlagenen Werte keine absolute Messung, sondern ein „Ausgangspunkt für die Feinabstimmung“, und die endgültige Entscheidung treffen Sie mit Ihren eigenen Augen.

Ihr Bildschirm wird als Space von Muse erstellt. Es ist die Form, dass innerhalb Ihrer gewohnten Muse ein Werkzeug nur für Sie hinzukommt. Sie müssen keine andere App installieren. Die Messung wird auf dem Gerät abgeschlossen, und Bilder werden nicht nach außen gesendet.

Betrieb: moonstone (privat betrieben)
Lizenz: Apache License 2.0 (beiliegende `LICENSE`)

> Muse ist ein Dienst von Meta. Der Belichtungsassistent ist ein inoffizielles Werkzeug, das moonstone privat erstellt, und steht in keiner Verbindung zu Meta.

## Zur Einrichtung

Lesen Sie bitte zuerst die Anleitung für Personen, die das Werkzeug einrichten.

- **Anleitung zur Einrichtung: [SKILL.md](SKILL.md)**
- Die Einzelheiten zur Erstellung stehen in der Spezifikation [docs/RECIPE.md](docs/RECIPE.md).

Die Einrichtung beginnt damit, dass die Person, die das Werkzeug einrichtet, ihrer eigenen Muse mit eigenen Worten mitteilt, dass sie es einrichten möchte. Ihre Muse erstellt den Bildschirm als Ihren Space, Schritt für Schritt mit Rückfragen.

## Wie Sie das Paket übernehmen

Dieser Ablageort wird im Format der Agent Skills verteilt (ein Paket mit `SKILL.md` als Eingang).

Legen Sie den gesamten Ordner, in dem sich `SKILL.md` befindet, in den Skill-Ablageort Ihres eigenen Agenten. Der Name des Ablageorts unterscheidet sich je nach Agent (bei Claude Code zum Beispiel ein Ort wie `~/.claude/skills/exposure-assistant/`). Legen Sie auch die beiliegenden `docs/` mit, ohne die Anordnung der Ordner zu verändern.

## Inhalt

| Ablageort | Inhalt |
|---|---|
| `SKILL.md` | Eingang. Anleitung zum Werkzeug und Regeln |
| `docs/RECIPE.md` | Spezifikation (Anforderungen an die Bildschirme, Berechnungen für Messung, Belichtung und Lernen, Schreibweisen und Umrechnungen nach Hersteller, Verfahren zum Vergleichen und Korrigieren) |
| `docs/help/` | Hilfetexte nach Hersteller (für 7 Hersteller und ein Inhaltsverzeichnis). Text der Hilfebildschirme |
| `docs/reference/` | Referenzbildschirme (6 Screenshots vom tatsächlichen Gerät der ursprünglichen Verfasserin oder des ursprünglichen Verfassers) |
| `docs/updates/` | Dokumente für Aktualisierungen nach Version (jetzige vollständige Form der geänderten Teile) |
| `version.json` | Aktuelle Version |
| `CHANGELOG.md` | Änderungsprotokoll |

## Zu den Versionen

Die Version wird in `version.json` veröffentlicht, und das Änderungsprotokoll liegt in `CHANGELOG.md`.

Der Umgang mit Aktualisierungen wird bei den ersten Einstellungen nur einmal festgelegt. Wenn festgelegt ist, dass automatisch aktualisiert werden darf, werden künftige Aktualisierungen ohne Rückfrage übernommen, und Sie werden nach jedem Abschluss benachrichtigt. Andernfalls schlägt die Muse, die das Werkzeug eingerichtet hat, der Nutzerin oder dem Nutzer eine neue Version vor, wenn es eine gibt, und übernimmt sie erst nach Zustimmung. Bei einer Aktualisierung wird das Dokument für Aktualisierungen der jeweiligen Version (`docs/updates/`) gelesen, und der Bildschirm wird mit der Spezifikation und den Referenzbildschirmen verglichen und korrigiert.

## Betrieb

Betrieb: moonstone (privat betrieben)
