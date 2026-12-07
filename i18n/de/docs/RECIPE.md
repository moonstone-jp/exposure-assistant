# Belichtungsassistent — Spezifikation der Umsetzung (Version 1.0.2)

Dies ist eine Spezifikation, die die Anforderungen beschreibt, die ein Werkzeug namens Belichtungsassistent erfüllen muss, in ihrer vollständigen Form. Es ist keine Anleitung mit Arbeitsschritten zum Erstellen. Die Art der Umsetzung entscheidet die Muse, die das Werkzeug erstellt, mit ihrer eigenen Vorgehensweise und in Absprache mit ihrer Nutzerin oder ihrem Nutzer. Wenn eine Form gewünscht wird, die von den Anforderungen abweicht, ist dies erst nach Absprache mit der Nutzerin oder dem Nutzer zu tun.

Die Anleitung am Eingang ist die beiliegende `SKILL.md`, der Text der Hilfe nach Hersteller steht in `docs/help/`, und die maßgebliche Vorlage für das Aussehen der Bildschirme steht in `docs/reference/`.

(Anmerkung: Der Vertriebsname dieses Werkzeugs ist „Belichtungsassistent“. Der Name der persönlichen App der ursprünglichen Verfasserin oder des ursprünglichen Verfassers erscheint weder auf den Bildschirmen noch in den Texten. Die Besitzerin oder der Besitzer kann dem eigenen Bildschirm später einen beliebigen Namen geben.)

## Einordnung dieses Werkzeugs

- **Im Vordergrund steht die „Belichtung“.** Anhaltswerte für Blende / Verschlusszeit / ISO-Empfindlichkeit auszugeben ist die Hauptaufgabe, und unter den Vorschlägen erscheinen die drei Werte der Belichtung am größten und zuerst.
- **Die Farbanpassung ist „Würze“.** Farbtemperatur und Farbkorrektur erscheinen hinter der Belichtung, als Würze für den Ausdruck. Im Namen des Werkzeugs und in den Überschriften der Bildschirme wird kein Funktionsname der Farbanpassung herausgestellt.
- Das Ziel sind allgemein „Dinge, die weiß abgebildet werden sollen“ (Brautkleider, Schneelandschaften, weiße Produkte, weiße Wände und Gebäude und Ähnliches). Es wird keine Ausrichtung auf ein bestimmtes Motiv, eine bestimmte Einzelperson oder ein bestimmtes Modell vorgenommen.
- Der Bildschirm ist eine Web-App, die im Browser des Smartphones der Besitzerin oder des Besitzers geöffnet wird, und wird als Space von Muse erstellt. Es ist keine Form, bei der eine andere App installiert wird.
- Es gibt keine Funktion zur Fernsteuerung der Kamera selbst. Dieses Werkzeug gibt nur „Anhaltswerte für die Einstellungen“ aus, und die tatsächlichen Einstellungen nimmt die Besitzerin oder der Besitzer an der eigenen Kamera vor.
- Die Messung wird auf dem Gerät abgeschlossen, und Bilder werden nicht nach außen gesendet.

## Ehrliche Voraussetzungen (Gedanken, die auch auf dem Bildschirm gezeigt werden)

- Auf das Kamerabild des Smartphones ist bereits der automatische Weißabgleich auf der Smartphone-Seite angewendet. Daher kann aus dem Bild die absolute Farbtemperatur der Lichtquelle nicht direkt gemessen werden.
- Die Messung dieses Werkzeugs ist ein Verfahren der relativen Korrektur. Es misst, wie stark eine „Stelle, die weiß sein sollte“ auf dem Bildschirm derzeit zu Gelb / Blau und Grün / Magenta verschoben erscheint, und schlägt einen Wert in der Richtung vor, die diese Abweichung aufhebt, als den an der Kamera einzustellenden Wert.
- Die vorgeschlagenen Werte sind keine absolute Messung, sondern ein „Ausgangspunkt für die Feinabstimmung“. Diese Voraussetzung wird der Nutzerin oder dem Nutzer in der Form vermittelt, dass sie im Abschnitt „Ehrlicher Hinweis“ der Bedienungshilfe und in einer Zeile am Ende des Vorschlagsbereichs steht.

## Aufbau der Bildschirme

### Gesamtform

- Ganz oben auf dem Bildschirm erscheinen weder Titel noch Beschreibungstext (der Name erscheint auf der Rahmenseite des Bildschirms). Das erste Element ist die Reihe der Tabs.
- Es gibt 5 Tabs: **Live-Messung / Aus Foto messen / Aufzeichnungen und Lernen / Einstellungen / Bedienungshilfe**.
- Die Schaltflächen der 5 Tabs sind einheitlich gelb. Der ausgewählte Tab ist dunkelgelb + fett + mit dunkler innerer Kontur, die nicht ausgewählten Tabs sind in derselben Gelbfarbe, abgeschwächt.
- Ganz unten auf dem Bildschirm wird ein Abstand sichergestellt, der sich nicht mit der Systemnavigation des Smartphones überlagert (der größere Wert aus dem unteren Abstand des sicheren Bereichs und 2.5rem).
- **Auf den Messbildschirmen (Live-Messung / Aus Foto messen) erscheint kein erklärender Text.** Die Führung übernehmen die Namen der Schaltflächen und die ihnen beigegebenen Vorlese-Beschriftungen. Erklärender Text wird in der „Bedienungshilfe“ gesammelt. Ausnahmen sind nur Warnhinweise, die zu einer Handlung auffordern müssen (Hinweis bei geringer Zuverlässigkeit der Ablesung), und kurze Anmerkungen, die zum Vorschlag gehören.
- Aufzeichnungen und Einstellungen werden an einem serverseitigen Ablageort des Bildschirms (Space) selbst gespeichert. Es ist keine Bauweise, die sich nur auf den lokalen Speicher des Browsers verlässt; auch nach Schließen und erneutem Öffnen bleiben Aufzeichnungen, Einstellungen und Lernergebnisse erhalten.

### Frage zur Kamera beim ersten Start

- Beim ersten Start, wenn noch keine Einstellungen gespeichert sind, erscheint vor dem Hauptbildschirm ein Bildschirm, der nach der Kamera fragt. Für Personen, deren Einstellungen bereits gespeichert sind, erscheint er nicht. Auch wenn „Sonstige / Allgemein“ gewählt wird, wird dies als beantwortet behandelt.
- Aufbau: Überschrift „お使いのカメラを教えてください“ / 1 Zeile Erklärung (je nach gewähltem Hersteller wechseln die Darstellungsweise der vorgeschlagenen Werte und die Terminologie der Hilfe. Dies kann später auf dem Einstellungsbildschirm geändert werden) / Schaltflächen für die Hersteller (8 in 2 Spalten angeordnet) / Eingabefeld für den Modellnamen (optional) / Schaltfläche „Mit dieser Kamera beginnen“.
- Dieser Bildschirm wird auf Japanisch angezeigt, weil er vor der Spracheinstellung erscheint.
- Der Referenzbildschirm ist `docs/reference/onboarding.jpg`.

### Live-Messung

- Vor dem Start: Die Stelle des Bildes hat einen dunklen Hintergrund, und es erscheinen nur der eine Satz „Tippen Sie bitte die Stelle an, die als Weißreferenz dienen soll.“ und die Schaltfläche „Kamera starten“. Das Bildelement bleibt verborgen, bis das Bild zu fließen beginnt (weil, wenn ein leeres Bildelement gezeigt wird, der Unfall eintritt, dass das Standard-Wiedergabezeichen des Browsers gestreckt angezeigt wird).
- Während des Betriebs: Wenn Sie das Bild antippen, wird diese Stelle gemessen. An der angetippten Stelle erscheint eine kreisförmige Markierung. Die Messung wird während des Betriebs etwa alle 350 Millisekunden wiederholt, und der Vorschlag wird jedes Mal aktualisiert. Die Anfangsposition des Messpunkts ist die Mitte des Bildschirms, etwas oberhalb.
- **Die Schaltfläche zum Anhalten erscheint überlagert oben rechts auf dem Bild.** Wenn sie am unteren Rand des Bildschirms erscheint, überlagert sie sich mit der Systemnavigation von Android (Schaltfläche für die Aufgabenansicht) und kann nicht mehr gedrückt werden.
- Reihe für Vorschau und gleichzeitige Aufnahme: Unter dem Bild sind die Schaltfläche „Gedrückt halten für Vorschau“ und rechts daneben eine runde Aufnahmeschaltfläche (Durchmesser 48 Pixel) in derselben Reihe angeordnet.
  - Gedrückt halten für Vorschau: Nur solange gedrückt wird, wird das Aussehen nach der Korrektur über das Bild gelegt, und ein Abzeichen mit dem derzeit vorgeschlagenen Kelvin-Wert wird beigegeben. Die Farbverschiebung der Vorschau verschiebt sich auch in die Richtung des ausgewählten Ausdrucksmodus (bei warmen Tönen wärmer, bei kalten Tönen kühler). Es ist keine Form, bei der der Modus ignoriert und immer zu Weiß verschoben wird. Die Einzelheiten der Berechnung stehen unter „Berechnung der Vorschau“.
  - Gleichzeitige Aufnahme: Wenn die Aufnahmeschaltfläche gedrückt wird, werden 2 Bilder des Bildes in diesem Moment aufgenommen. Eines unverändert ohne Korrektur und eines mit derselben Korrektur wie die Vorschau. Wenn noch keine Messung vorliegt, kann sie nicht gedrückt werden, und der Grund dafür erscheint unter der Schaltfläche. Die 2 aufgenommenen Bilder werden nebeneinander angezeigt, jedes kann auf dem Gerät gespeichert werden, und es gibt auch eine Schaltfläche, um sie zusammen zu löschen. Die Überschriften sind „Ohne Korrektur“ und „Mit Korrektur (Kelvin-Wert)“. Die Verarbeitung der Aufnahme geht bis zu einer Breite von 1280 Pixeln, bei einer JPEG-Qualität von höchstens 0.85. Einzelheiten stehen unter „Gleichzeitige Aufnahme“.
- Der Referenzbildschirm ist `docs/reference/live.jpg` (Zustand vor dem Start).

### Aus Foto messen

- Der Wortlaut an der Stelle zur Auswahl einer Datei ist „Wählen Sie bitte ein Foto“.
- Das Foto wird angezeigt, und die angetippte Stelle wird mit derselben Methode wie bei der Live-Messung gemessen. Der Vorschlag erscheint in dem Bereich, der mit der Live-Messung gemeinsam ist (siehe unten). Auch die Vorschau durch Gedrückthalten wirkt für Fotos in gleicher Weise. Die gleichzeitige Aufnahme ist eine Funktion nur der Live-Messung.
- Der Referenzbildschirm ist `docs/reference/photo.jpg`.

### Bereich der Vorschläge (gemeinsam für Live-Messung und Aus Foto messen)

Schon vor der Messung wird nur der Wechsel des Ausdrucksmodus angezeigt (wenn keine Messung vorliegt, wird die Karte „Noch keine Messung“ beigegeben). Nach der Messung erscheint Folgendes in dieser Reihenfolge.

1. **Art der Farbverschiebung (Ausdrucksmodus)**: Überschrift „Art der Farbverschiebung (Ausdrucksmodus)“ und die 3 Schaltflächen „Weiß als Weiß / Warme Töne / Kalte Töne“. Beim Umschalten wird der Vorschlag aus derselben Messung neu erstellt.
2. **Anhaltswerte für die Belichtung (für manuelles Fotografieren)**: Die 3 Werte Blende (Blendenzahl) / Verschlusszeit / ISO-Empfindlichkeit erscheinen in großer Schrift. Eine Anmerkung zum Aufbau wird beigegeben. Auch die Helligkeit der Szene (Messwert des EV) wird klein angezeigt.
3. **Grad der Hintergrundunschärfe**: Umschaltung in 5 Stufen (Bis zum Hintergrund zeigen / Etwas abblenden / Standard / Unschärfe wirken lassen / Maximal unscharf). Der Anfangswert wird aus der Vorliebe für Unschärfe in den Einstellungen bestimmt. Bei Änderung ändert sich die Blende der Belichtung entsprechend.
4. **Anhaltswerte für die Farbe**: Der Kelvin-Wert erscheint in großer Schrift (die Beschriftung ist die Bezeichnung der Farbtemperatur des Herstellers). Ein Anhalt in Worten für den Bereich des Lichts (zum Beispiel: in der Nähe von Tageslicht, Bereich von Bewölkung bis Schatten) wird beigegeben. Eine Leiste für die Abweichung Blau ⇔ Gelb und ein Satz, der die Abweichung des Messpunkts in Worte fasst, erscheinen. Wenn es eine Verschiebung zu Grün oder zu Magenta gibt, ist auch dieser Umstand in dem einen Satz enthalten. Wenn die Zuverlässigkeit der Ablesung gering ist (Zuverlässigkeit unten 0.35), erscheint eine Warnung, die dazu auffordert, erneut eine ruhige, helle weiße Stelle anzutippen. Wenn eine Korrektur durch das Lernen wirkt, erscheint eine Zeile mit diesem Hinweis.
5. **Farbkorrektur und Bildgestaltung**: Die Korrektur auf 2 Achsen erscheint mit der Bezeichnung und Schreibweise des Herstellers (Beispiel: B4 / G6). Neben der Korrektur gibt es eine Schaltfläche „Ansehen, wie man es an der Kamera einstellt“, mit der man zur Bedienungshilfe wechseln kann. Der Anhalt für die Bildgestaltung erscheint mit dem Namen der Bildgestaltungsfunktion des Herstellers. Auch ein Satz mit dem Grund für die Bildgestaltung wird beigegeben. Wenn eine Umrechnung nach Hersteller erforderlich ist, erscheint die Anmerkung zur Umrechnung in der Nähe hiervon (siehe „Schreibweise und Umrechnung nach Hersteller“).
6. **Schaltfläche für die Aufzeichnung**: „Wenn Sie durch Feinabstimmung zufrieden sind, geben Sie die Einstellungen ein“. Beim Drücken öffnet sich das Eingabefeld für die Aufzeichnung (siehe unten).
7. Unter dem Bereich erscheint nur eine Zeile des ehrlichen Hinweises: „Die vorgeschlagenen Werte sind Anhaltswerte. Zum Schluss vollenden Sie mit dem rückseitigen Display und Ihren Augen.“

## Berechnung der Messung

Die Messung ist eine deterministische Berechnung, die auf dem Gerät abgeschlossen wird. Die Eingaben sind die Pixel eines kreisförmigen Bereichs, dessen Mittelpunkt die angetippte Stelle ist (der Radius beträgt 9 % der kurzen Seite des Bildes), und die durchschnittliche Helligkeit des gesamten Bildschirms. Bei der Live-Messung wird das Bild zum Messen auf eine Breite von höchstens 480 Pixeln verkleinert. Bei der Messung aus einem Foto wird das Foto auf eine Breite von höchstens 1280 Pixeln verkleinert.

### Farbabweichung

- Die sRGB-Werte der Pixel werden in lineares RGB umgewandelt: `線形 = s/12.92（s ≦ 0.04045 のとき）`, andernfalls `線形 = ((s + 0.055) / 1.055) ^ 2.4`. Dabei ist `s` ein auf 0 bis 1 normierter Wert.
- Die Durchschnittsfarbe des Messbereichs (lineares RGB) sei lr / lg / lb (jede Komponente wird mit einer Untergrenze von 0.0008 begrenzt).
- Abweichung in Richtung Gelb: `warmBias = clamp(log2(lr / lb) × 0.55, -1, 1)`. + bedeutet Gelbstich.
- Abweichung in Richtung Grün: `greenBias = clamp(log2(lg / √(lr × lb)) × 0.9, -1, 1)`. + bedeutet Grün, − bedeutet Magenta.
- Helligkeit des Messpunkts: `pointLuma = clamp((0.2126×lr + 0.7152×lg + 0.0722×lb) ^ 0.45, 0, 1)`. Sie wird für die Beurteilung des Anhalts für die Bildgestaltung verwendet.

### Kelvin-Wert

- Die Grundlage ist 5200K (entspricht der Voreinstellung Tageslicht). Je mehr der Messpunkt zu Gelb neigt, desto niedriger wird der vorgeschlagene Kelvin-Wert, und je mehr er zu Blau neigt, desto höher wird er.
- Kelvin-Wert der Messung selbst (ohne Lernen und Modus): `rawKelvin = clamp(100単位に丸めた (5200 − warmBias × 4200), 2500, 10000)`.
- Vorgeschlagener Kelvin-Wert: `kelvin = clamp(100単位に丸めた (5200 − warmBias × 4200 + 学習のケルビン補正 + 表現モードの寄せ幅), 2500, 10000)`.
- Der Anhalt in Worten für den Kelvin-Wert wird in den folgenden Bändern ausgegeben.
  - 2800 oder darunter: Bereich des tief warmen Lichts von Kerzen und Glühlampen
  - 3300 oder darunter: Warmes Licht in der Nähe von Wolframlicht (3200K)
  - 4200 oder darunter: Bereich des Innenraumlichts von Leuchtstofflampen und LED
  - 4900 oder darunter: Licht nahe einem bewölkten Himmel am Morgen und Abend
  - 5600 oder darunter: In der Nähe von Tageslicht (5200K) und Sonnenlicht (5500K)
  - 6800 oder darunter: Bereich von Bewölkung (6000K) bis Schatten (7000K)
  - Darüber: Bereich des kühlen Lichts mit Neigung zu Schatten und blauem Himmel

### Farbkorrektur (2 Achsen)

- 1. Achse (Blau ⇔ Bernstein, + ist die B-Seite): `shiftBA = clamp(丸めた (warmBias × 4) + 学習の第1軸補正, -9, 9)`.
- 2. Achse (Grün ⇔ Magenta, + ist die G-Seite): `shiftMG = clamp(丸めた (−greenBias × 26 × 0.35) + 学習の第2軸補正, -9, 9)`. Bei einer Messung mit Neigung zu Grün wird zur M-Seite ausgegeben, bei einer Messung mit Neigung zu Magenta zur G-Seite.
- Unterscheidung der Worte für die Abweichung: Wenn `|warmBias| < 0.08`, ein Satz ohne Abweichung; wenn `warmBias > 0`, ein Satz für Gelbstich; wenn `warmBias < 0`, ein Satz für Blaustich. Wenn `|greenBias| ≧ 0.12`, wird in demselben Satz der Umstand der Neigung zu Grün / zu Magenta hinzugefügt.

### Helligkeit (EV) und Zuverlässigkeit

- Die durchschnittliche Helligkeit des gesamten Bildschirms wird ermittelt, indem das Ganze grob abgetastet wird (Schrittweite ist kurze Seite ÷ 60) und der Durchschnitt der Helligkeit des linearen RGB `0.2126×lr + 0.7152×lg + 0.0722×lb` gebildet wird.
- `EV100 = clamp(9 + log2(max(平均輝度, 0.004) / 0.35), 1, 16)`. Dies ist die Umrechnung, dass eine durchschnittliche Helligkeit in der Nähe von 0.35 EV 9 entspricht, und da die Belichtung des Smartphone-Bildes normiert wird, ist es kein absoluter EV, sondern ein Anhaltswert.
- Die Zuverlässigkeit ist der Anteil der „verwendbaren Pixel“ innerhalb des Messbereichs. Verwendbare Pixel sind Pixel, deren maximaler Kanal kleiner als 254 und deren minimaler Kanal größer als 6 ist (sie sinkt, wenn es viele überbelichtete oder abgesoffene Stellen gibt). Wenn die Zuverlässigkeit unter 0.35 liegt, erscheint im Bereich der Vorschläge eine Warnung, die zum erneuten Antippen auffordert.

## Aufbau der Belichtung

Die Blende wird aus dem Grad der Unschärfe bestimmt, Verschlusszeit und ISO-Empfindlichkeit werden aus der Helligkeit der Szene (EV100) und der Haltung zum Bildrauschen bestimmt.

### Blende (Entsprechung zum Grad der Unschärfe)

| Grad der Unschärfe | Zielblende |
|---|---|
| Bis zum Hintergrund zeigen | F11 |
| Etwas abblenden | F8 |
| Standard | F5.6 |
| Unschärfe wirken lassen | F2.8 |
| Maximal unscharf | F1.8 |

Die Schritte der Blende, die bei der Eingabe einer Aufzeichnung gewählt werden können, sind F1.4 / 1.8 / 2.0 / 2.8 / 3.5 / 4.0 / 5.6 / 8 / 11 / 16 / 22.

### Verschlusszeit und ISO

- Wenn die Haltung zum Bildrauschen „Unter der Voraussetzung, dass das Bildrauschen bei der Entwicklung reduziert wird, die ISO-Empfindlichkeit aktiv erhöhen“ ist: Die Basis-Verschlusszeit ist 1/125, die Obergrenze der ISO-Empfindlichkeit ist 32000.
- Wenn sie „Bildrauschen gering halten (ISO-Empfindlichkeit zurückhaltend)“ ist: Die Basis-Verschlusszeit ist 1/60, die Obergrenze der ISO-Empfindlichkeit ist 6400.
- Der Aufbau erfolgt in dieser Reihenfolge. Es sei `必要EV = log2(絞り² / 基準シャッター)` und `感度上昇段数 = 必要EV − EV100`.
  1. Wenn die Zahl der Stufen der Empfindlichkeitserhöhung 0 oder darunter ist (das Licht reicht aus): Die ISO-Empfindlichkeit bleibt bei 100, und die Verschlusszeit wird auf den Standard-Schritt gesetzt, der `絞り² / 2^EV100` am nächsten ist. Die Anmerkung hat den Sinn: „Das Licht reicht aus. Mit der niedrigsten ISO-Empfindlichkeit 100 können die Tonwerte von Weiß am schönsten erhalten werden.“
  2. Wenn die erforderliche ISO-Empfindlichkeit (`100 × 2^感度上昇段数`) bei der Obergrenze oder darunter liegt: Die Verschlusszeit wird auf die Basis-Verschlusszeit festgelegt, und die ISO-Empfindlichkeit wird auf den ersten Standard-Schritt aufgerundet, der den erforderlichen Wert übersteigt. Die Anmerkung hat im aktiven Modus den Sinn: „Die Verschlusszeit ist an der Grenze gegen Verwackeln festgelegt, und das fehlende Licht wurde mit der ISO-Empfindlichkeit gewonnen. Dies ist ein Aufbau unter der Voraussetzung, dass das Bildrauschen bei der Entwicklung verarbeitet werden kann.“, und im zurückhaltenden Modus den Sinn: „Die Verschlusszeit wurde bis auf (Basis) gesenkt, um die ISO-Empfindlichkeit gering zu halten. Wenn sie noch langsamer wird, verwackelt es leicht, daher wird nur der fehlende Teil mit der ISO-Empfindlichkeit erhöht.“
  3. Wenn es auch bei der Obergrenze der ISO-Empfindlichkeit nicht reicht: Die ISO-Empfindlichkeit wird auf die Obergrenze gesetzt, und die Verschlusszeit wird bis auf den Standard-Schritt gesenkt, der `絞り² / (2^EV100 × (上限 / 100))` am nächsten ist. Die Anmerkung hat den Sinn: „Die ISO-Empfindlichkeit wurde bis zur Obergrenze erhöht. Nur um den Teil, der trotzdem fehlt, wurde die Verschlusszeit gesenkt. Achten Sie auf Verwackeln; mit einem Stativ sind Sie beruhigt.“
- Die Standard-Schritte der ISO-Empfindlichkeit sind 100 / 125 / 160 / 200 / 250 / 320 / 400 / 500 / 640 / 800 / 1000 / 1250 / 1600 / 2000 / 2500 / 3200 / 4000 / 5000 / 6400 / 8000 / 10000 / 12800 / 16000 / 20000 / 25600 / 32000.
- Die Standard-Schritte der Verschlusszeit sind die allgemeinen Schritte von 1/8000 bis 30 Sekunden (Schreibweise als Bruch wie 1/125, 1/60, ab 1 Sekunde Schreibweise in Sekunden). „Am nächsten“ ist der Schritt, bei dem die Differenz im Logarithmus (log2) am kleinsten ist.

### Anhalt für die Bildgestaltung (Konzept)

Die vorgeschlagene Bildgestaltung wird zuerst als Konzept bestimmt und über die Entsprechung unter „Schreibweise und Umrechnung nach Hersteller“ in den Namen des Herstellers umgewandelt.

- Wenn die Helligkeit des Messpunkts (pointLuma) größer als 0.82 ist: getreuer Typ. Der Grund hat den Sinn: „Es ist eine Szene, bei der der Messpunkt ziemlich hell ist. Um Überbelichtung zu unterdrücken und die Textur von Weiß zu erhalten, ist der getreue Typ sicher.“
- Wenn EV100 kleiner als 6.5 ist: neutraler Typ. Der Grund hat den Sinn: „In einer dunklen Szene gehen die Weißtöne verloren, wenn der Kontrast zu stark erhöht wird. Erhalten Sie die Tonwerte mit dem neutralen Typ und vollenden Sie bei der Entwicklung.“
- Andernfalls: Standardtyp. Der Grund hat den Sinn: „Wenn Sie unsicher sind, der Standardtyp. Er bringt den Glanz von Weiß und die Geschlossenheit des Ganzen ins Gleichgewicht.“

## Berechnung der Vorschau

- Die Vorschau ist eine Anzeige, bei der die Kanalverstärkung, durch die der Messpunkt als neutrales Weiß / Grau erscheint, auf das gesamte Bild angewendet wird. Die Verstärkung wird durch die Messung zum Zeitpunkt des Beginns der Vorschau festgelegt, und solange gedrückt wird, schwankt das Bild nicht durch Aktualisierungen der Messung. Das Neuzeichnen wird auf etwa 11 Bilder pro Sekunde begrenzt, und die Verarbeitung erfolgt bis zu einer Breite von 480 Pixeln.
- Berechnung der Verstärkung (das lineare RGB der Durchschnittsfarbe des Messpunkts sei lr / lg / lb, deren Durchschnitt sei avg):
  - Rohe Verstärkung: `rawR = avg / lr`, `rawG = avg / lg`, `rawB = avg / lb`. Sie wird auf Grün als Grundlage normiert (jede Verstärkung wird durch rawG geteilt).
  - Aufschlag der Farbkorrektur: `ba = shiftBA × 0.022`, `mg = shiftMG × 0.02`. Verschiebung des Ausdrucksmodus: `tint = モードの寄せ幅 × 0.00012`.
  - `r = clamp(rawR × (1 − ba × 0.6) × (1 + tint), 0.55, 1.9)`
  - `g = clamp(rawG × (1 + mg), 0.55, 1.9)`
  - `b = clamp(rawB × (1 + ba) × (1 − tint), 0.55, 1.9)`
- Extreme Verstärkungen führen zu Clipping und zum Zusammenbruch der Farben, daher werden sie auf 0.55 bis 1.9 begrenzt.

## Gleichzeitige Aufnahme

- Die gleichzeitige Aufnahme ist eine Funktion der Live-Messung. Aus dem Bildausschnitt in diesem Moment werden 2 Bilder aufgenommen: eines ohne Korrektur und eines, das mit derselben Verstärkung wie die Vorschau korrigiert ist (bis zu einer Breite von 1280 Pixeln, JPEG-Qualität 0.85).
- Die 2 Bilder werden an Ort und Stelle nebeneinander angezeigt, und jedes kann auf dem Gerät gespeichert werden. Das Paar befindet sich nur innerhalb des Bildschirms, bis es einer Aufzeichnung angehängt und gespeichert wird; wenn es angehängt und gespeichert wird, wird es verbraucht (es verschwindet vom Bildschirm).
- Die 2 einer Aufzeichnung angehängten Bilder werden zusammen mit der Aufzeichnung auf der Serverseite gespeichert und auch in der Liste der Aufzeichnungen nebeneinander angezeigt. Dem Bild mit Korrektur wird bei jeder Anzeige der Hinweis „Annäherung auf der Smartphone-Seite“ beigegeben. Wenn eine Aufzeichnung gelöscht wird, werden auch die angehängten Bilder zusammen gelöscht.

## Ausdrucksmodus (Art der Farbverschiebung)

- Alle 3 Ausdrucksmodi sind ständig wirksam, und zu Beginn ist es „Weiß als Weiß“. Der Wechsel des Modus wird schon vor der Messung angezeigt.
- Die Standard-Verschiebungsbreiten sind Weiß als Weiß = 0K, Warme Töne = +400K, Kalte Töne = −400K. Die Verschiebungsbreite wird zum vorgeschlagenen Kelvin-Wert addiert und spiegelt sich auch in der Farbverschiebung der Vorschau in derselben Richtung wider.
- Die Verschiebungsbreite wird durch das Lernen angepasst (siehe „Berechnung des Lernens“). Wenn das Lernen wirkt, wird die angepasste Verschiebungsbreite verwendet.

## Schreibweise und Umrechnung nach Hersteller

Die vorgeschlagenen Werte selbst (Kelvin, Korrektur auf 2 Achsen, Belichtung) sind für alle Hersteller gemeinsam. Unterschiedlich ist nur, „wie dieser Wert auf der Kameraseite genannt wird und wo er eingestellt wird“. Solange kein Hersteller gewählt ist (Sonstige / Allgemein), wird mit allgemeinen Worten (Farbtemperatur, Farbtonkorrektur) ausgegeben, und die Bezeichnung eines bestimmten Herstellers wird nicht behauptet.

| Hersteller | Bezeichnung der Farbtemperatur | Bezeichnung der Korrektur | Bezeichnung der Bildgestaltung | Namen der Bildgestaltung (getreuer Typ / neutraler Typ / Standardtyp) |
|---|---|---|---|---|
| Canon | Weißabgleich (K-Angabe) | WB-Verschiebung | Bildstil | Getreue Einstellung / Neutral / Standard |
| Nikon | Weißabgleich (Angabe der Farbtemperatur) | Feinabstimmung des Weißabgleichs | Picture Control | Flach / Neutral / Standard |
| Sony | Weißabgleich (Angabe der Farbtemperatur) | Farbtonkorrektur | Kreativer Look | FL (filmähnlich) / NT (neutral) / ST (Standard) |
| Fujifilm | Weißabgleich (Einstellung der Farbtemperatur) | WB-Verschiebung | Filmsimulation | ETERNA / Kino (oder PRO Neg. Std) / PRO Neg. Std / PROVIA / Standard |
| OM System | Weißabgleich (CWB) | Korrektur des Weißabgleichs | Bildmodus | Muted / Natural (schwache Vollendung) / Natural |
| Panasonic | Weißabgleich (Angabe der Farbtemperatur) | Feinabstimmung des Weißabgleichs | Fotostil | Flach / Natürlich / Standard |
| Leica | Einstellung der Farbtemperatur | Farbkorrektur (keine numerische Eingabe) | Filmmodus | Natürlich / Natürlich / Standard |
| Sonstige / Allgemein | Farbtemperatur | Farbtonkorrektur | Einstellung der Bildgestaltung | Getreuer Typ / Neutraler Typ (geringer Kontrast) / Standardtyp |

Bei der Anzeige der Korrektur ist auf der 1. Achse die B-Seite positiv (Beispiel: B4), die A-Seite negativ (Beispiel: A2), auf der 2. Achse ist die G-Seite positiv (Beispiel: G6), die M-Seite negativ (Beispiel: M1), und wenn beide 0 sind, ist es „±0“.

### Hersteller, die unmittelbar umgerechnet werden können

- Bei Canon, Nikon und Panasonic sind sowohl die Namen der Achsen als auch ihre Richtung dieselben wie beim Vorschlag des Werkzeugs, und sie können unmittelbar umgerechnet werden. Die Farbtemperatur von Canon beträgt 2500 bis 10000K, in Schritten von 100K.
- Auf dem Korrekturbildschirm von Nikon und Panasonic ist die Anzeige oben G und unten M, und darauf, dass dies gegenüber der M/G-Anzeige des Werkzeugs oben und unten umgekehrt ist, wird in der Hilfe hingewiesen.

### OM System (Begrenzung auf die Obergrenze)

- Die Bezeichnung für die Angabe der Farbtemperatur ist CWB, und der Einstellungsbereich beträgt 2000 bis 14000K. Der Vorschlag des Werkzeugs liegt innerhalb dieses Bereichs.
- Die Korrektur geht auf jeder Achse bis ±7. Wenn der Vorschlag ±7 übersteigt, wird der begrenzte Wert (der auf ±7 gebrachte Wert) in der Nähe des Vorschlags auf dem Messbildschirm mit angezeigt.

### Sony (Obergrenze der Farbtemperatur)

- Der Einstellungsbereich der Farbtemperatur beträgt 2500 bis 9900K. Wenn der Vorschlag des Werkzeugs 9900K übersteigt, erscheint auf dem Messbildschirm ein Hinweis, dass auf 9900K abzustimmen ist.
- Die Schrittweite der Zahlenwerte der Korrektur (Farbfilter) ist feiner als die Zahl der Stufen des Werkzeugs, und als Anhalt gilt, zuerst dieselbe Zahl einzugeben. Das Maximum auf jeder Achse ist 7. Ob die Zahl der Stufen des Werkzeugs und der Zahlenwert von Sony in der Wirkung vollständig übereinstimmen, ist unbestätigt, und dieser Umstand wird in der Hilfe ausdrücklich angegeben.

### Fujifilm (Umrechnung auf R/B)

- Der Bildschirm der Korrektur hat die 2 Achsen R (Rot ⇔ Cyan) und B (Blau ⇔ Gelb) und unterscheidet sich in den Achsen vom Vorschlag des Werkzeugs (Blau ⇔ Bernstein, Magenta ⇔ Grün). Die umgerechneten R- / B-Werte werden in der Nähe des Vorschlags auf dem Messbildschirm mit angezeigt.
- Die Umrechnung ist die Vorstellung, die 2 Achsen um 45 Grad zu drehen und in die Koordinaten von R/B zu übertragen. Mit B-Menge = Menge der B-Seite der 1. Achse, A-Menge = Menge der A-Seite, G-Menge = Menge der G-Seite der 2. Achse, M-Menge = Menge der M-Seite:
  - `R ＝ (A量 − B量) ＋ (M量 − G量)`
  - `B ＝ (B量 − A量) ＋ (M量 − G量)`
  - R und B werden jeweils auf −9 bis +9 begrenzt.
- Rechenbeispiele:
  - Vorschlag „B4“ → R −4, B +4
  - Vorschlag „G6“ → R −6, B −6
  - Vorschlag „B4, G6“ → R −9 (rechnerisch −10, wird aber auf die Untergrenze −9 begrenzt), B −2
  - Vorschlag „A2, M1“ → R +3, B −1
- Zu dieser Umrechnung ist eine offizielle Umrechnungstabelle von Fujifilm unbestätigt; in der Hilfe wird ausdrücklich angegeben, dass sie als Anhalt zu behandeln ist und unter Beobachtung des Ergebnisses anzupassen ist.

### Leica (Annäherung an die Farbtemperatur)

- Bei den wichtigsten Modellen gibt es keinen Menüpunkt, um den Korrekturbetrag als Zahlenwert einzugeben. Die Richtung Blau ⇔ Bernstein ist die Richtung der Farbtemperatur selbst, daher nähert man sich durch Bewegen des Werts der Einstellung der Farbtemperatur an. Die Farbtemperatur nach der Annäherung wird in der Nähe des Vorschlags auf dem Messbildschirm mit angezeigt.
- Die Berechnung der Annäherung erfolgt in Mired, mit 1 Stufe = etwa 5 Mired: `寄せた色温度 ＝ 100単位に丸めた (1,000,000 / (1,000,000 / 提示ケルビン ＋ 第1軸の段階 × 5))`, der Bereich wird auf 2000 bis 11500K begrenzt.
  - Beispiel: 5100K, B4 → etwa 4600K.
- Die Richtung Magenta ⇔ Grün kann mit der Farbtemperatur nicht angenähert werden. Auf dem Messbildschirm und in der Hilfe wird angegeben, dass nur so weit angenähert wird, wie es mit der Farbtemperatur möglich ist, und der Rest durch Anpassung nach der Aufnahme abgestimmt wird.
- Der Bereich der Einstellung der Farbtemperatur beträgt 2000 bis 11500K, und der Vorschlag des Werkzeugs liegt innerhalb dieses Bereichs.

### Umgang mit Modellen, bei denen der Kelvin-Wert nicht direkt angegeben werden kann

- Die Abgrenzung nach Modellen wird nicht verfolgt. Das alternative Verfahren wird einheitlich so geschrieben: „Wenn es im Menü [Farbtemperatur] gibt, verwenden Sie bitte diese. Wenn nicht, gehen Sie nach dem Verfahren Voreinstellung + Korrektur vor.“ Es ist die Form, dass die Person, die es verwendet, in das Menü der eigenen Kamera sieht und entscheidet.
- Das Grundgerüst des alternativen Verfahrens ist die Form, die Voreinstellung zu wählen, die dem Vorschlag am nächsten ist, als Grundlage, und die übrige Differenz mit der Korrektur anzunähern. Die Anhaltswerte für die Farbtemperatur der Voreinstellungen stehen nach Hersteller in den Hilfetexten (`docs/help/`).

## Aufzeichnungen und Lernen

### Eingabe einer Aufzeichnung

- Das Eingabefeld für die Aufzeichnung öffnet sich in einem Zustand, in dem die vorgeschlagenen Werte bereits eingetragen sind. Es ist die Form, dass die Besitzerin oder der Besitzer sie auf die Werte korrigiert, die sie oder er tatsächlich abgestimmt hat und mit denen sie oder er zufrieden ist, und speichert.
- Einträge: Szene (Pflicht, Zeichenkette, Beispiel: Weißes Gebäude am Abend) / Farbtemperatur (Kelvin-Wert) / ISO-Empfindlichkeit / 1. Achse und 2. Achse der Farbkorrektur (in der Schreibweise des Herstellers, −9 bis +9) / Blende (aus den Schritten der Standard-Blendenzahlen wählen) / Verschlusszeit (aus den Standard-Schritten wählen) / Einstellung der Bildgestaltung (aus den Namen der Bildgestaltung dieses Herstellers wählen) / Notiz (optional).
- Wenn es die 2 Bilder der gleichzeitigen Aufnahme gibt, erscheint das Kontrollkästchen „Die 2 Bilder der gleichzeitigen Aufnahme dieser Aufzeichnung anhängen“ (Anfangszustand ist die Seite des Anhängens). Beim Anhängen werden die 2 Bilder zusammen mit der Aufzeichnung gespeichert.
- In der Aufzeichnung werden auch Werte gespeichert, die nicht nach außen erscheinen: der Ausdrucksmodus in diesem Moment, der vorgeschlagene Kelvin-Wert (einschließlich Lernen und Modus), der Kelvin-Wert der Messung selbst (ohne Lernen und Modus). Sie werden zum Material für das Lernen.

### Liste der Aufzeichnungen

- Sie werden in der Reihenfolge neueste zuerst angeordnet. Bei jeder Aufzeichnung erscheinen: Name der Szene / Datum / Ausdrucksmodus / eine Zeile mit den Werten der Einstellungen (Blende, Verschlusszeit, ISO-Empfindlichkeit, Kelvin-Wert, Korrektur auf 2 Achsen, Name der Bildgestaltung) / Differenz zwischen Vorschlag und Übernahme (wenn es einen vorgeschlagenen Kelvin-Wert gibt) / die 2 angehängten Bilder (nebeneinander) / Notiz / Schaltfläche zum Löschen. Beim Löschen werden auch die angehängten Bilder zusammen gelöscht.

### Zustand des Lernens

- Am Anfang des Bildschirms für Aufzeichnungen und Lernen erscheint eine Karte mit dem Zustand des Lernens. Der Inhalt ist: Zahl der Aufzeichnungen / Zahl der Aufzeichnungen, die mit den vorgeschlagenen Werten verglichen werden können / Eigenheit bei Kelvin (zu wie viel Kelvin gegenüber dem Vorschlag die Neigung besteht, zufrieden zu sein) / Eigenheit bei der Farbkorrektur (Median der 2 Achsen) / Verschiebungsbreite der Ausdrucksmodi (Warme Töne und Kalte Töne, wenn sie durch das Lernen angepasst wurde, mit diesem Hinweis) / häufig verwendete Einstellung der Bildgestaltung.
- Wenn das Lernen in den Einstellungen ausgeschaltet ist, wird ausdrücklich angegeben, dass die Aufzeichnungen bleiben, die Korrektur aber nicht berücksichtigt wird.

### Berechnung des Lernens (auf der Serverseite, zusammengefasst aus allen gespeicherten Aufzeichnungen)

- Eigenheit bei Kelvin: Für Aufzeichnungen mit „Weiß als Weiß“ der Median von „übernommener Kelvin-Wert − vorgeschlagener Kelvin-Wert“. Wenn es keine Aufzeichnung mit „Weiß als Weiß“ gibt, wird ersatzweise für alle Aufzeichnungen der Median von „übernommener Kelvin-Wert − (Kelvin-Wert der Messung selbst + Standard-Verschiebungsbreite dieses Modus)“ verwendet. Gerundet wird auf Einheiten von 50 Kelvin.
- Eigenheit bei der Farbkorrektur: Für alle Aufzeichnungen der Median der übernommenen Korrekturwerte selbst (für jede der 2 Achsen getrennt). Sie wird auf ganze Zahlen gerundet zur Korrektur des Vorschlags addiert.
- Verschiebungsbreite der Ausdrucksmodi: Für jeden Modus wird der Median von „übernommener Kelvin-Wert − (Kelvin-Wert der Messung selbst + Eigenheit bei Kelvin + Standard-Verschiebungsbreite)“ zur Standard-Verschiebungsbreite addiert. Gerundet wird auf Einheiten von 50 Kelvin, und die Verschiebungsbreite selbst bleibt innerhalb eines Bereichs von ±800 Kelvin gegenüber Neutral. Die Verschiebungsbreite von „Weiß als Weiß“ bleibt 0.
- Häufig verwendete Bildgestaltung: Die Einstellung der Bildgestaltung, die unter den Aufzeichnungen am häufigsten gewählt wurde.
- Nur wenn das Lernen eingeschaltet ist, werden diese Korrekturen automatisch im Vorschlag berücksichtigt. Wenn das Lernen ausgeschaltet ist, ist die Korrektur 0, und für die Verschiebungsbreite der Modi werden die Standardwerte verwendet (die Verschiebungsbreite selbst wirkt auch im ausgeschalteten Zustand).

### Form der Daten

- Aufzeichnung (für 1 Eintrag): Szene / Ausdrucksmodus / übernommener Kelvin-Wert / 2 Achsen der Korrektur / Blende / Verschlusszeit / ISO-Empfindlichkeit / Name der Bildgestaltung / vorgeschlagener Kelvin-Wert (kann fehlen) / Kelvin-Wert der Messung selbst (kann fehlen) / Ablageort der 2 Bilder der gleichzeitigen Aufnahme (nur bei Aufzeichnungen mit Anhang) / Notiz / Datum und Uhrzeit der Aufzeichnung.
- Einstellungen (nur 1 Eintrag wird gehalten): Hersteller / Modellname / Haltung zum Bildrauschen / Vorliebe für Unschärfe / Vorhandensein des Lernens / Anzeigesprache / Datum und Uhrzeit der Aktualisierung. Ob Einstellungen gespeichert sind, ist die Beurteilung dafür, ob die Frage beim ersten Start gezeigt wird.

## Einstellungen

Die Einträge sind die folgenden 6. Beim Speichern werden sie auf der Serverseite aufgezeichnet und bleiben auch nach erneutem Öffnen erhalten.

- Hersteller (8 Auswahlmöglichkeiten)
- Modellname (optional)
- Haltung zum Bildrauschen (2 Auswahlmöglichkeiten: Unter der Voraussetzung, dass das Bildrauschen bei der Entwicklung reduziert wird, die ISO-Empfindlichkeit aktiv erhöhen / Bildrauschen gering halten (ISO-Empfindlichkeit zurückhaltend))
- Vorliebe für Unschärfe (Stark unscharf / Normal / Durchgehend scharf)
- Lernen (Umschaltung Verwenden / Nicht verwenden)
- Anzeigesprache (Japanisch / Englisch)

Anfangswerte (wenn noch nichts gespeichert ist): Der Hersteller ist Sonstige / Allgemein, der Modellname ist leer, die Haltung zum Bildrauschen ist „ISO-Empfindlichkeit aktiv erhöhen“, die Vorliebe für Unschärfe ist „Normal“, das Lernen ist Verwenden, die Anzeigesprache ist Japanisch.

Wenn der Hersteller geändert wird, richten sich die Schreibweise der vorgeschlagenen Werte und die Führung der Hilfe nach der Bezeichnung und den Menüs dieses Herstellers. Während Sonstige / Allgemein gilt, wird mit allgemeinen Worten geschrieben. Die Vorliebe für Unschärfe entspricht dem Anfangswert für den Grad der Unschärfe im Messbereich (Stark unscharf → Unschärfe wirken lassen, Normal → Standard, Durchgehend scharf → Bis zum Hintergrund zeigen).

## Bedienungshilfe

Der erklärende Text wird vollständig hier gesammelt. Der Aufbau ist wie folgt.

- Am Anfang erscheint die Erklärung dieses Werkzeugs (derselbe Inhalt wie die Erklärung, die oben auf dem Bildschirm war).
- Es folgt die Führung zu dem ausgewählten Hersteller und Modellnamen.
- Karte „Reihenfolge des Eingebens“: 1. Blende, Verschlusszeit und ISO-Empfindlichkeit abstimmen (M-Modus) / 2. Farbtemperatur (Bezeichnung des Herstellers) abstimmen / 3. Mit der Korrektur (Bezeichnung des Herstellers) fein abstimmen / 4. Bildgestaltung (Bezeichnung des Herstellers) wählen / 5. Eine Probeaufnahme machen, Weiß auf dem rückseitigen Display prüfen und, wenn zufrieden, in diesem Werkzeug aufzeichnen.
- Text nach Hersteller: Wie die Farbtemperatur abgestimmt wird / Wie die Farbkorrektur abgestimmt wird / Einstellung der Bildgestaltung / Wie die Belichtung abgestimmt wird / Alternatives Verfahren, wenn keine direkte Angabe möglich ist. Für den Text ist der Entwurf in `docs/help/` maßgeblich, und der Entwurf des ausgewählten Herstellers wird unverändert eingefügt (der Abschnitt „Quellen“ des Entwurfs ist eine Aufzeichnung der Überprüfung und erscheint nicht auf dem Bildschirm). Bei Sonstige / Allgemein erscheint ein Verfahren, das mit für alle Hersteller gemeinsamen Begriffen geschrieben ist (Belichtung / Farbtemperatur / mit Abbildung der 2 Achsen der Korrektur / Bildgestaltung / alternatives Verfahren).
- Der Abschnitt mit der Erklärung des EV und der Abschnitt mit dem ehrlichen Hinweis (Voraussetzung des automatischen Weißabgleichs auf der Smartphone-Seite, dass die vorgeschlagenen Werte ein Ausgangspunkt sind, dass die endgültige Entscheidung bei den Augen der Besitzerin oder des Besitzers liegt) erscheinen zum Schluss.
- Zuletzt erscheint ein Abschnitt mit dem Titel „Wenn die Kamera nicht startet“. Sein Text lautet wie folgt. „Wenn Sie auf ‚Kamera starten‘ tippen und die Kamera nicht startet, prüfen Sie in den Einstellungen Ihres Telefons → Apps → Muse, ob die Kamera eingeschaltet ist. Wurde der Zugriff einmal abgelehnt, kann der Bildschirm Sie nicht erneut fragen; die Änderung muss in den Einstellungen erfolgen. Öffnen Sie nach dem Einschalten die Muse-App erneut und versuchen Sie es noch einmal. Unter Android wählen Sie für die Kamera-Berechtigung ‚Nur während der Nutzung der App erlauben‘.“
- Der Referenzbildschirm ist `docs/reference/help-canon.jpg` (im Fall von Canon).

## Sprache

- Die Sprache der Bildschirme ist Japanisch und Englisch. Sie wird mit der Anzeigesprache in den Einstellungen umgeschaltet, wird gespeichert und bleibt auch nach erneutem Öffnen erhalten. Nur der Bildschirm mit der Frage zur Kamera beim ersten Start ist auf Japanisch, weil er vor der Spracheinstellung erscheint.
- Die Bezeichnungen der Hersteller und die Namen der Bildgestaltung wechseln auch auf Englisch zur jeweiligen Bezeichnung des Herstellers. Der Master der Entwürfe für den Hilfetext ist Japanisch, und auf dem englischen Bildschirm erscheinen bei Canon und bei Allgemein englische Verfahrenstexte (die Übersetzung der Entwürfe der anderen Hersteller ist der Bereich, den die Muse, die das Werkzeug erstellt, entsprechend der Sprache ihrer Nutzerin oder ihres Nutzers übernimmt).

## Abgleich mit den Referenzbildschirmen

Für die Einzelheiten des Aussehens, die sich nicht vollständig in Worte fassen lassen, halten die beiliegenden Referenzbildschirme die richtige Antwort bereit. Nach dem Erstellen und nach dem Übernehmen einer Aktualisierung gibt es als Abschluss den Arbeitsschritt, jeden Bildschirm mit den Referenzbildschirmen zu vergleichen und Abweichungen zu korrigieren.

| Referenzbildschirm | Bildschirm |
|---|---|
| reference/onboarding.jpg | Frage zur Kamera beim ersten Start |
| reference/live.jpg | Live-Messung (vor dem Start) |
| reference/photo.jpg | Aus Foto messen |
| reference/records.jpg | Aufzeichnungen und Lernen |
| reference/settings.jpg | Einstellungen |
| reference/help-canon.jpg | Bedienungshilfe (Canon) |
