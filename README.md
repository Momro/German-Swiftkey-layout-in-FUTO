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

## Long-press-Aktionen

Im Buchstaben-Layer sind zusätzliche FUTO-Aktionen hinterlegt:

| Taste | Long-press-Aktion |
| --- | --- |
| **Z** | Undo |
| **X** | Cut |
| **C** | Copy |
| **V** | Paste |
| **R** | Redo |

Die bisherigen Long-press-Zeichen auf diesen Tasten bleiben jeweils erhalten.

## Theme

`themes/swiftkey-gray-blue-v6.zip` ist ein importierbares Advanced Theme für **FUTO Keyboard 0.1.30 oder neuer** und erscheint als **SwiftKey Grau Blau V6**. Es verwendet gerundete hellgraue Tasten sowie dunkle Funktionstasten mit blauer Beschriftung und Symbolen. Text und Hinweise sind vergrößert; die Hints sitzen durch `center_hints = false` tiefer, aber rechts statt mittig.

Zum Installieren in **FUTO Settings → Themes** die Importfunktion öffnen und die ZIP-Datei auswählen. Die bearbeitbaren Quelldateien liegen unter `themes/swiftkey/`.

Für kleinere Zeilenabstände verwenden alle drei Layouts `rowHeightMode: FillHeight`; `gap = [1, 0.5, 1, 0.5]` halbiert zusätzlich den verbleibenden vertikalen Abstand. Text und Hinweise skalieren mit `scale_text = 1.15` und `scale_hints = 1.2`. Das [FUTO-Theme-Format](https://docs.keyboard.futo.tech/theme/advanced) erlaubt weiterhin keine freie Positionierung oder beliebige Skalierung der eigentlichen Popup-Box.
