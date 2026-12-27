# German SwiftKey layout in FUTO

Deutsche QWERTZ-Tastaturbelegung für FUTO Keyboard, orientiert an SwiftKey.

Die offiziellen Informationen zu Custom Layouts findest du in der [FUTO-Dokumentation](https://docs.keyboard.futo.tech/settings/customlayouts).

## Layouts

- `layouts/0-swiftkey-qwertz.yaml`: Buchstabenebene mit Long-press-Hinweisen
- `layouts/1-swiftkey-numbers.yaml`: vollständige Zahlen- und Zeichenebene
- `layouts/2-swiftkey-symbols.yaml`: zusätzliche Sonderzeichenebene

## Installation in FUTO

Die Seitenverknüpfungen verwenden die positionsabhängigen FUTO-Namen `custom0`, `custom1` und `custom2`. Lege die Dateien unter **Developer Settings → Custom layouts** deshalb in dieser Reihenfolge an:

1. `0-swiftkey-qwertz.yaml` als **Custom Layout 0**
2. `1-swiftkey-numbers.yaml` als **Custom Layout 1**
3. `2-swiftkey-symbols.yaml` als **Custom Layout 2**

Danach in der Sprachliste **SwiftKey QWERTZ** auswählen. Die Bedienung erfolgt über **?123** zu den Zahlen und **#+=** zu den Sonderzeichen. **ABC** auf den Zahlen- und Sonderzeichen-Seiten führt direkt zurück zu den Buchstaben.

Falls bereits andere Custom Layouts vorhanden sind oder die Reihenfolge abweicht, müssen die Werte unter `layoutSetOverrides` in `layouts/0-swiftkey-qwertz.yaml` an die tatsächlichen Indizes angepasst werden. Das Verschieben von Custom Layouts ändert diese Indizes. Vorausgesetzt wird eine FUTO-Version, die `customN`-Verknüpfungen in `layoutSetOverrides` unterstützt.

## Theme

`themes/swiftkey-gray-blue.zip` ist ein importierbares Advanced Theme für **FUTO Keyboard 0.1.30 oder neuer**. Es verwendet leicht gerundete hellgraue Tasten sowie dunkle Funktionstasten mit blauer Beschriftung und Symbolen. Hinweise werden zentriert und tiefer gesetzt; Text und Hinweise sind vergrößert. Die vertikalen Tastenabstände sind um 30 % reduziert.

Zum Installieren in **FUTO Settings → Themes** die Importfunktion öffnen und die ZIP-Datei auswählen. Die bearbeitbaren Quelldateien liegen unter `themes/swiftkey/`.

Die Long-press-Optionen nutzen `center_hints`, `scale_text = 1.15` und `scale_hints = 1.2`. Das obere Asset-Padding verschiebt die Hints leicht nach unten; `gap = [1, 0.70, 1, 0.70]` verringert die vertikalen Abstände. Das [FUTO-Theme-Format](https://docs.keyboard.futo.tech/theme/advanced) erlaubt weiterhin keine freie Positionierung oder beliebige Skalierung der eigentlichen Popup-Box.
