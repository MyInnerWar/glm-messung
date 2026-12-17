# GLM-Messung

Messseite für den Reinigungsplaner der Niederberger Gruppe. Sie liest Messwerte eines Laser-Entfernungsmessers per Bluetooth und gibt sie als Teilflächen (Länge × Breite) an das Aufmaß im Reinigungsplaner weiter.

Adresse: https://myinnerwar.github.io/glm-messung/

Inoffizielle Anbindung, nicht von Bosch. Werte vor der Übernahme mit dem Display vergleichen.

## Voraussetzungen

- Android-Handy mit **Chrome**. Andere Browser und iPhone können kein Bluetooth aus einer Webseite heraus.
- In Android: Bluetooth und Standort eingeschaltet, Chrome hat die Berechtigung „Geräte in der Nähe“.
- Die MeasureOn-App ist beendet („Beenden erzwingen“). Das GLM nimmt nur eine Verbindung gleichzeitig an.

## Ablauf

1. Seite in Chrome öffnen, Bluetooth am GLM einschalten.
2. „GLM verbinden“ tippen und das Gerät wählen. Erscheint es nicht: „GLM nicht in der Liste?“ tippen, dann zeigt Chrome alle Bluetooth-Geräte.
3. Je Teilfläche erst die Länge, dann die Breite messen:
   - **am Gerät:** Messtaste drücken, der Wert erscheint automatisch;
   - **vom Handy:** „Messung vom Handy auslösen“ – das erste Tippen schaltet den Laser ein, das zweite („Jetzt messen“) misst.
4. Nischen oder Säulen: vor der Messung „Diese Teilfläche ist ein Abzug“ ankreuzen.
5. „Für den Planer kopieren“ tippen.
6. Im Reinigungsplaner den Raum öffnen, unter Fläche „Messwerte einfügen“ aufklappen, einfügen und „Als Teilflächen übernehmen“ tippen.
7. Hier „Liste leeren“ und mit dem nächsten Raum weitermachen.

Die Liste bleibt beim Neuladen der Seite erhalten (nur auf diesem Handy).

Format der kopierten Liste, ein Paar je Zeile, Werte in Metern:

```
5,235 × 4,010
2,000 × 1,500
Abzug 0,500 × 0,500
```

## Unterstützte Geräte

| Gerät / Protokoll | Bluetooth-Dienst | Stand |
|---|---|---|
| Bosch GLM 50 C (älteres Protokoll, meldet sich als „Bosch GLM50C“) | `00005301-0000-0041-5253-534f46540000` | Mit echtem Gerät getestet: Messung am Gerät und vom Handy |
| Bosch, neueres Protokoll (z. B. GLM 50-27 C/CG) | `02a6c0d0-0451-4000-b000-fb3210111989` | Nach Angaben anderer Entwickler eingebaut, nicht mit echtem Gerät getestet |

Andere Hersteller (z. B. Leica DISTO) sind noch nicht eingebaut. Geräte mit **Tastaturmodus** brauchen diese Seite nicht: Sie schreiben ihren Wert direkt ins Feld „Länge“ bzw. „Breite“ im Reinigungsplaner. Dort springt Enter von Länge zu Breite und weiter zur nächsten Teilfläche.

## Bezugskante und Korrektur

- **Messung am Gerät:** Der übertragene Wert entspricht dem Display, also der am GLM eingestellten Bezugskante.
- **Messung vom Handy:** Das GLM 50 C misst dann ab der Vorderkante. Die Seite rechnet 106 mm dazu und liefert damit den Wert ab der Hinterkante (geprüft bei 1,6 m und 3,0 m). Wer ab der Vorderkante misst, stellt das unter „Korrektur und Einstellungen“ um.
- Unter „Korrektur und Einstellungen“ lässt sich zusätzlich eine feste Korrektur in Millimetern eintragen.

## Fehlersuche

- **Gerät nicht in der Liste:** Bleibt auch „GLM nicht in der Liste?“ leer, fehlen Chrome Berechtigungen oder der Standort ist aus. Erscheinen andere Geräte, aber nicht das GLM: Bluetooth am GLM neu einschalten, MeasureOn beenden, das GLM in den Android-Bluetooth-Einstellungen ggf. entkoppeln.
- **„Falsches Gerät?“:** Das Gerät bietet keinen bekannten Bosch-Dienst an. Protokoll kopieren und weitergeben.
- **Es kommen keine Werte an:** „Übertragung neu einschalten“ tippen.

## Protokoll / neue Geräte

Unter „Protokoll der Bluetooth-Daten“ zeichnet die Seite jeden Verbindungsschritt und alle empfangenen Daten auf („Protokoll kopieren“). Für ein neues Gerät reicht eine Testsitzung: verbinden, einige Strecken messen, Display-Werte notieren und das Protokoll weitergeben. Daraus lässt sich die Anbindung für die ganze Gerätefamilie bauen.

## Technik

Eine einzelne Datei `index.html`, ohne Server und ohne Abhängigkeiten außer Google Fonts. Bluetooth über die Web-Bluetooth-Schnittstelle von Chrome. Messwerte und Einstellungen liegen nur im Browser des Handys (`localStorage`).
