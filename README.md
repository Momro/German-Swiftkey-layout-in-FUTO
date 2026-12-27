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
