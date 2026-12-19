# ioBroker.hue-extended – Lidl/Tuya-Farbpatch

Fork von [ioBroker.hue-extended](https://github.com/iobroker-community-adapters/ioBroker.hue-extended) für ioBroker mit einem Patch, damit Lidl-/Tuya-Leuchten an der Hue Bridge ohne die bisherigen HSVtoHEX-Scripte korrekte Farben in HomeKit/Yahka liefern.

Basis ist `hue-extended` **2.0.1** (Upstream-Commit `1de8967`). Geändert wurde nur `hue-extended.js`.

## Was war das Problem?

Bei der Option `hueToXY` hat `hue-extended` den Hue-Wert nach der Umrechnung in den Bridge-Bereich (0–65535) direkt an `color-convert` übergeben. `color-convert` erwartet aber Grad (0–360); Saturation und Brightness gingen mit 0–254 statt 0–100 hinein. Das führte bei Nicht-Philips-Lampen zu falschen XY-Farbwerten.

Der bisherige Workaround (HSVtoHEX-Scripte je Lampe, virtuelle Hue/Saturation-States in Yahka) hat funktioniert, weil `hue-extended` beim `hex`/`rgb`/`hsv`-Zweig die HSV-Werte vorher korrekt vorberechnet. Zusätzlich hatte dieser Umweg aber Nachteile:

- Sättigungsskala 0–255 im Yahka-`level255` gegen 0–100 im Script,
- Sättigungsänderungen ohne Hue-Änderung wurden nicht verarbeitet,
- der `hex`-Pfad setzte in `hue-extended` zusätzlich `bri=254` (Helligkeitssprung),
- für jede neue Lampe musste ein weiteres Script angelegt werden.

## Was ändert der Patch?

- Hue/Saturation werden vor der XY-Berechnung auf Grad/Prozent normalisiert.
- Auch eine reine Sättigungsänderung wird nach XY umgerechnet.
- Der zuletzt angeforderte Hue-Wert wird gemerkt, weil die Hue Bridge im XY-/CT-Modus weiterhin ihren alten Hue-Wert meldet.
- Diese veralteten Bridge-Hue-Werte überschreiben den `action.hue`-State nicht mehr.
- Die Helligkeit bleibt unabhängig von der Farbe.

Damit kann Yahka direkt auf die Hue-States schreiben – ohne HSVtoHEX-Scripte.

## Yahka-Konfiguration (HomeKit)

Für jede betroffene Lampe unter `hue-extended.0.lights.<Lampe>`:

| Charakteristik | Ziel | Hinweis |
|---|---|---|
| Hue | `action.hue` | passthrough, 0–360 |
| Saturation | `action.saturation` | `scaleInt`, 0–100 → 0–254 |
| Brightness | `action.level` | wie bisher |
| On | `action.on` | wie bisher |
| ColorTemperature | `action.colorTemperature` | wie bisher |

Die vorherigen Scripte `HSVtoHEX_*` können danach deaktiviert werden.

## Getestet

Live an zwei Hue Bridges (BSB002) mit Tuya TS0505B:

- `_TZ3000_qd7hej8u` (Deckenlampe, Deckenlampe Vorne)
- `_TZ3210_r0xgkft5` (Stimmungslicht)

Über die Hue-API gemessene XY-Werte:

| Aktion | erwartet xy | gemessen xy |
|---|---|---|
| Hue 120°, Sat 254 | 0.3211, 0.5979 | 0.3211, 0.5979 |
| Hue 240°, Sat 254 | 0.1098, 0.0479 | 0.1098, 0.0479 |
| danach nur Sat 127 | 0.2075, 0.1827 | 0.2075, 0.1827 |
| Hue 60 + Sat 200 zusammen | 0.4352, 0.4970 | 0.4352, 0.4970 |

Die Helligkeit blieb dabei unverändert.

## Installation

Diesen Fork über die GitHub-URL in ioBroker als Adapter installieren (Admin → Adapter → „Install from custom URL“) bzw. die Datei `hue-extended.js` in einer bestehenden Installation ersetzen. Danach `hue-extended` neu starten.

Der Patch als Datei liegt bei: [`hue-extended-hue-to-xy-fix.patch`](hue-extended-hue-to-xy-fix.patch).

## Hinweis

`hue-extended` ist upstream als **DEPRECATED** markiert; die Weiterentwicklung wurde eingestellt. Dieses Repo ist ein unabhängiger Fork mit einem kleinen Bugfix und kein offizielles Release des ursprünglichen Projekts. Die vollständige Original-README liegt in [`README-upstream.md`](README-upstream.md).

Lizenz: MIT (siehe [`LICENSE`](LICENSE)).
