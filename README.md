# Hyperbelt

![Hyperbelt](docs/media/banner.png)

Eine inoffizielle Mod für [Satisfactory](https://www.satisfactorygame.com/). Sie umfasst sechs Stufen von Förderbändern und Liften, deren Geschwindigkeit jeweils pro Spielstand festgelegt werden kann. Hinzu kommt das „Flux“-System, bei dem die Geschwindigkeit individuell eingestellt werden kann – von 1.200 bis zu 120.000 Einheiten pro Minute (240.000 beim Flux-System), ohne dass dabei Gegenstände verloren gehen. Erhältlich über [ficsit.app](https://ficsit.app/mod/Hyperbelt) oder via [GitHub-Releases](https://github.com/josh-tf/hyperbelt/releases/latest).

![A Hyperbelt Flux running at 240,000 items a minute](docs/media/flux-240k.jpg)

Erstellt für Satisfactory 1.2.6 (CL520140) Mit SML 3.12.1. Windows client, plus Windows und Linux dedicated servers. Kompatibel mit [Teleport Logistics](https://ficsit.app/mod/TeleportLogistics).

**Warum keine Gegenstände verloren gehen.** Die meisten Mods für schnellere Förderbänder erhöhen lediglich den Geschwindigkeitswert des Bandes. Ab einer Rate von einigen tausend Gegenständen pro Minute kann ein Objekt innerhalb eines einzelnen Spiel-Frames eine so große Strecke zurücklegen, dass dies vom zugrunde liegenden Mechanismus des Spiels nicht mehr korrekt verarbeitet wird – die Folge: Gegenstände verschwinden, Bänder blockieren oder die am Ende angeschlossenen Maschinen kommen nicht mehr hinterher. „Hyperbelt“ hingegen hält die Geschwindigkeit innerhalb eines sicheren Bereichs: Die Zeitspanne eines Frames wird in mehrere kleine Einzelschritte unterteilt – allerdings nur für die schnellen Förderbänder sowie die daran angeschlossenen Gebäude –, wobei für jeden dieser Schritte der originale Logik-Code des Spiels ausgeführt wird. Kein Gegenstand legt pro Schritt eine größere Strecke zurück, als es bei einem Standard-Förderband der Stufe 6 (Mk.6) der Fall wäre. Da der Rest der Fabrik exakt wie im unmodifizierten Spiel funktioniert, hängt die zusätzliche Rechenlast allein von der Anzahl der schnellen Förderbänder ab – nicht von der Gesamtgröße deiner Fabrik.

## Los gehts

1. Erforsche den **Hyperbelt**-Forschungsbaum im MAM, Stufe für Stufe.
2. Baue ein **Hyperbelt**- oder **Hyperlift**-Element über das Baumenü: Sie verfügen über eigene Abschnitte, die sich hinter denen für Förderbänder (Conveyor Belts) und Förderlifte (Conveyor Lifts) befinden. Möchtest du sie lieber an einem zentralen Ort haben? Gehe im Pausenmenü auf **Mods** > **Hyperbelt** > **Show in the Hyper build menu tab** (Im „Hyper“-Baumenü-Tab anzeigen). Dadurch werden sie in einen eigenen „Hyper“-Tab verschoben, der bei entsprechender Installation auch die „Hyperpipes“ und „Hyperspawner“ enthält.
3. Um die Geschwindigkeit einer Stufe anzupassen, öffne das Pausenmenü und wähle **Mod Savegame Settings** .
4. Betrachte ein bereits platziertes **Hyperbelt**- oder **Hyperlift**-Element, um dessen Geschwindigkeit zu sehen.

| Rang | Standard-Geschwindigkeit | Entwicklung (MAM) | Band (Lift kostet doppelt) |
| --- | --- | --- | --- |
| Mk.1 | 2,400 / min | 100 Alclad Aluminumblech, 100 Aluminumgehäuse, 50 Computer | 2 Alclad Aluminumblech |
| Mk.2 | 10,000 / min | 50 Supercomputer, 50 Turbomotor, 50 verschweisster modularer Rahmen | 2 Alclad Aluminumblech, 1 Kühlkörper |
| Mk.3 | 30,000 / min | 100 Ficsit-Trigon, 50 Zeitkristall, 25 Überlagerungsoszillator | 1 Ficsit-Trigon, 1 Zeitkristall, 1 Kühlkörper |
| Mk.4 | 60,000 / min | 100 SAM Fluktuator, 100 Zeitkristall, 50 Kühlsysteme | 1 Ficsit-Trigon, 1 Zeitkristall, 1 SAM Fluktuator |
| Mk.5 | 90,000 / min | 100 Dunkle-Materie-Kristall, 25 Druckumwandlungswürfel, 25 Neural-Quantum Prozessor | 2 Ficsit-Trigon, 1 Zeitkristall, 1 Dunkle-Materie-Kristall |
| Mk.6 | 120,000 / min | 50 Singularitätszelle, 50 Neural-Quantum Prozessor, 100 verschweisster modularer Rahmen | 2 Ficsit-Trigon, 2 Zeitkristall, 1 Singularitätszelle |
| Flux | per Eingabe, pro Band | 200 Zeitkristall, 100 Dunkle-Materie-Kristall, 50 Überlagerungsoszillator | 2 Ficsit-Trigon, 2 Zeitkristall, 2 SAM Fluktuator |

Der Schieberegler für jede Stufe reicht von 1.200 bis 120.000 Einheiten pro Minute; die Einstellungen bleiben im Spielstand erhalten. Eine Änderung am Schieberegler wirkt sich auf alle Förderbänder dieser Stufe aus – es sei denn, die Option **„Förderbänder behalten ihre ursprüngliche Platzierungsgeschwindigkeit“** (im selben Menü) ist aktiviert: In diesem Fall behält jedes Förderband die Geschwindigkeit, die für seine Stufe zum Zeitpunkt des Baus galt; eine neue Geschwindigkeit gilt nur für Förderbänder, die erst danach gebaut werden. Bereits platzierte Förderbänder behalten die Geschwindigkeit, die sie zum Zeitpunkt der Aktivierung dieser Option hatten. Änderungen an den Schiebereglern oder der Option werden sofort wirksam.

Für **„Hyperbelt Flux“** und **„Hyperlift Flux“** gibt es keinen Schieberegler. Interagiere mit einem bereits platzierten Element (über die Interaktionstaste) und gib einen Geschwindigkeitswert ein – bis zu 240.000 Einheiten pro Minute. Alle damit verbundenen „Flux“-Förderbänder und -Lifte übernehmen diese Geschwindigkeit. Mit der Taste „E“ oder „Esc“ lässt sich das Fenster schließen. Ein „Flux“-Element, das an ein bestehendes System angeschlossen wird, übernimmt dessen Geschwindigkeit; wird es separat platziert, startet es mit dem zuletzt eingegebenen Wert. Von einem „Flux“-Förderband können keine Gegenstände manuell per Hand entnommen werden.

Ein Förderbandsystem, das mit einer Geschwindigkeit von 1.200 Einheiten pro Minute (entspricht dem Standard-Mk.6-Band) oder weniger arbeitet, verhält sich exakt so, wie es das Spiel vorgibt. Dasselbe gilt für schnellere Systeme, bei denen sich die Objekte pro Frame um weniger als einen Meter bewegen (z. B. ein Mk.1-Band bei mehr als ca. 48 FPS). Ein schnelleres System beansprucht – abhängig von seiner Geschwindigkeit – etwas CPU-Leistung des Hosts, solange sich Objekte darauf bewegen; ist das System leer oder durch einen Rückstau blockiert, verursacht es nahezu keine zusätzliche CPU-Last. Der übrige Teil der Fabrik bleibt davon unberührt.

**[How it works](https://github.com/josh-tf/hyperbelt/wiki/How-it-works)** · [Report a problem](https://github.com/josh-tf/hyperbelt/issues)

Verwende auf dem Host und den Clients jeweils dieselbe Mod-Version und lege ein Backup der Spielstände an, mit denen du Tests durchführst.

## Bei der Übersetzung helfen

Ab Version 0.11.0 passt sich Hyperbelt der Sprache deines Spiels an. Hyperbelt ist in den folgenden Sprachen verfügbar: Englisch, Deutsch, Französisch, Italienisch, Spanisch, brasilianisches Portugiesisch, Polnisch, Russisch, Ukrainisch, Japanisch, Koreanisch sowie vereinfachtes und traditionelles Chinesisch.

Da die Übersetzungen mithilfe von KI erstellt wurden, können manche Formulierungen fehlerhaft klingen. Korrekturen sowie Ergänzungen für weitere Sprachen sind jederzeit willkommen:

- **Über GitHub:** Bearbeite die Datei für deine Sprache im Ordner [translations](https://github.com/josh-tf/hyperbelt/tree/main/translations) und reiche einen „Pull Request“ ein. Um eine neue Sprache hinzuzufügen, kopiere die Datei `en.po` und fülle die entsprechenden `msgstr`-Felder aus.
- **Per E-Mail:** Sende den englischen Textabschnitt zusammen mit deinem Verbesserungsvorschlag an `satisfactory (at) josh.tf`.

## Siehe auch:
- **[Hyperpipes](https://ficsit.app/mod/Hyperpipes)** ([GitHub](https://github.com/josh-tf/hyperpipes)): Sechs Rohrleitungsstufen plus „Flux“ – für einen Durchsatz von bis zu 60.000 m³ Flüssigkeit pro Minute.
- **[Teleport Logistics](https://ficsit.app/mod/TeleportLogistics)** ([GitHub](https://github.com/josh-tf/teleport-logistics)): Transportiere Gegenstände und Flüssigkeiten zwischen weit entfernten Fabriken und reise bequem zwischen deinen Außenposten.
- **[Hypertweaks](https://ficsit.app/mod/Hypertweaks)** ([GitHub](https://github.com/josh-tf/hypertweaks)): 27 „Quality of Life“-Einstellungen; standardmäßig sind alle deaktiviert, bis du sie aktivierst.
- **[Hyperdepot](https://ficsit.app/mod/Hyperdepot)** ([GitHub](https://github.com/josh-tf/hyperdepot)): Leite Gegenstände aus dem „Dimensional Depot“ auf Förderbänder; lade sie per Tastendruck hoch oder fülle den Bestand auf.
- **[Hyperspawner](https://ficsit.app/mod/Hyperspawner)** ([GitHub](https://github.com/josh-tf/hyperspawner)): Erzeuger (Spawner) und Vernichter (Sinks) für Gegenstände und Flüssigkeiten – ideal zu Testzwecken.

## Development

```sh
bash scripts/build.sh
```

The banner and logo in `docs/media` come from `scripts/make-media.py` (renders) and `node scripts/make-banner.mjs` (layout).

[Belt and lift models](docs/lift-models.md) · [Research notes](research/README.md)

`translations/` holds the text of the mod, one `.po` file per language. English comes from the source, so change it there and run `python3 scripts/localize.py`. To add a language, copy `en.po` to its code (`de.po`, `pt-BR.po`) and translate each `msgstr`. The build compiles them into the mod.

## Credits

Belt and lift models are the game's own Mk.6 parts with per-tier lights. The Flux speed window uses [SFUIKIT](https://github.com/deantendo/sfuikit) artwork by Deantendo and Treelo (CC BY-SA 4.0, [notice](Hyperbelt/Resources/SFUIKIT-NOTICE.md)). Satisfactory and FICSIT belong to Coffee Stain.
