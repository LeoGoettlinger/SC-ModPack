# SC-ModPack

Das **ModPack-Repo** des NoRisk Clients. Es ist die **Single Source of Truth** fuer die gesamte
Konfiguration des [Secure Client Additions](https://github.com/LeoGoettlinger/Secure-Client)-Mod.

* Die Mod laedt ihre Konfiguration zur Laufzeit aus diesem Repo.
* Es gibt **keine lokale Config-Datei** auf dem Client.
* Der Server hat **keine Config-Datei** - er liest dieselben Dateien wie der Client.

Die vollstaendige Spezifikation steht in [Prompt.md](Prompt.md).

## Struktur

```
secure-client/
├── main.json                      # Server-IP, Feature-Schalter, erzwungene Config-Dateien
├── allowlist.json                 # Erlaubte Mods, Resource Packs, Shader, Agents
├── allowed-usernames.json         # Benutzernamen ohne Pruefungen
├── disabled-norisk-functions.json # Zu deaktivierende NoRisk-Module
├── bans.json                      # Sperren und Deaktivierungen
├── files/                         # nur Dateien, die es nirgends anders gibt
└── forced-configs/                # Config-Dateien, die erzwungen werden
```

## Aktueller Stand

| Datei | Stand |
|---|---|
| `main.json` | `server.address = play.samplecraft.net`, Port `25565` (SRV-Eintrag loest den Port auf) |
| `allowlist.json` | 26 Eintraege: die Mod **selbst** (`secureclientadditions` 1.1.4, mit `url` + `sha256`), die 23 Mods des Packs `norisk-prod` und die beiden Nightly-Mods `nrc-mini` / `nrc-standalone` (MC 26.3 / Fabric), alle mit `url` |
| `allowed-usernames.json` | `Sample_Craft` (Administrator, bleibt drin) |
| `disabled-norisk-functions.json` | leer - es wird aktuell **kein** NoRisk-Modul abgeschaltet |
| `bans.json` | leer |
| `files/` | leer - das offizielle Pack besteht nur aus Mods, siehe unten |
| `forced-configs/` | keine erzwungenen Configs |

`sha256` fehlt bei den 25 NoRisk-Mods (nur die Mod selbst hat einen), weil die JARs in der
Umgebung des letzten Laufs nicht erreichbar waren (`maven.norisk.gg` und `api.modrinth.com`
gesperrt). Seit Mod-Version 1.1.3 hat das eine Folge: **ein Eintrag ohne Hash wird nicht
heruntergeladen** - die Datei waere sonst ungeprueft im Spiel. Die 25 Eintraege sind damit
derzeit wirkungslos (sie zeigen nur, was geholt werden *soll*), aber nicht schaedlich.
Sobald die echten JARs unter `secure-client/files/mods/` liegen, traegt der Generator die
Hashes ein und die Eintraege werden wieder wirksam.

> **Warum das dringend war:** Auf `main` stand hier noch `1.1.1`. Ein Client auf 1.1.3 haette
> sich damit auf die alte JAR **zurueckgestuft** - und genau die konnte sich beim
> Selbst-Update selbst loeschen. Die Allowlist nennt die Version, die der Client haben soll,
> nicht umgekehrt.

> **Keine Version aus dem Pack eintragen.** Die Build-IDs aus der Tabelle in `Prompt.md`
> (`bAZQdGpg`, `26.4.4986007-working+fabric.26.3`) sind IDs des Launchers, nicht
> Mod-Versionen. Der Client vergleicht `version` mit dem `fabric.mod.json` der installierten
> Mod - eine Build-ID wuerde als Verletzung gelten und **alle Mods loeschen**. Entweder
> `version: ""` (dann wird nichts geprueft) oder die Version aus dem JAR zusammen mit
> `versionFromJar: true`.

## Stand des NoRisk-Packs

Der Generator liest das Pack `norisk-prod` aus `nrc-configs`. Am 2026-12-14 hat NoRisk
`entityculling` und `moreculling` aus allen Packs entfernt und die `nrc-*`-Builds
erneuert (ausserdem einen neuen Sodium-Build `WpLMZKBh`). Ein Lauf von
`generate_allowlist.py` hat das uebernommen: 23 Mods aus dem Pack, dazu die Mod selbst
und die beiden Nightly-Mods.

## Die Mod aktualisiert sich selbst

Seit **1.1.0** laedt sich Secure Client Additions aus diesem Repo selbst nach. Dafuer steht
die Mod als **erster** Eintrag in `secure-client/allowlist.json`:

```json
{
  "id": "secureclientadditions",
  "name": "Secure Client Additions",
  "version": "1.1.3",
  "versionFromJar": true,
  "sha256": "d85d77744ec62facdab54b1119677f52d4aa896170f73da1a2a8acaadc107480",
  "url": "https://github.com/LeoGoettlinger/Secure-Client/releases/download/v1.1.3/secure-client-additions-1.1.3.jar",
  "target": "secure-client-additions-1.1.3.jar"
}
```

Der Client vergleicht `version` mit der laufenden Version. Gleich = nichts passiert.
Verschieden = er holt die Datei von `url`, prueft sie gegen `sha256` und ersetzt die JAR.
Danach startet das Spiel neu.

**Bei einem neuen Release** muessen `version`, `sha256` und `url` zusammen passen. Den Hash
liefert die GitHub-API (ohne Tag immer das juengste Release):

```bash
gh api repos/LeoGoettlinger/Secure-Client/releases/latest \
  --jq '.tag_name, (.assets[] | .name + " " + .digest + " " + .browser_download_url)'
```

**Der Hash muss zur Version passen** - jeder Release hat seinen eigenen. Ein Hash eines
anderen Releases fuehrt dazu, dass der Client die Datei verwirft und gar kein Update macht.

Ein Hash passt immer nur zu **einer** Version - mit dem Hash eines alten Releases verwirft
der Client die Datei und macht kein Update. `scripts/update_modpack.py` pflegt den Eintrag
automatisch.

## Allowlist erzeugen

Die Allowlist wird **nicht von Hand** gepflegt, sondern aus dem offiziellen NoRisk-Pack erzeugt:

```bash
python3 scripts/generate_allowlist.py
```

Das Skript laedt das Pack `norisk-prod` fuer Minecraft **26.3** mit **Fabric** aus
<https://github.com/NoRiskClient/nrc-configs>, loest je Mod die Download-Adresse auf
(Maven bei den `nrc-*`-Mods, Modrinth bei den uebrigen) und schreibt
`secure-client/allowlist.json` mit `url` und `target` je Mod.

Nicht erreichbare Hosts werden uebersprungen, nicht abgebrochen - der Lauf dauert dann
ein paar Minuten, weil je Adresse erst das Zeitlimit ablaeuft.

Alternativ (oder ohne Netz) liest das Skript eine installierte NoRisk-Instanz:

```bash
python3 scripts/generate_allowlist.py ~/.local/share/PrismLauncher/instances/noriskclient/new
```

Nur die Download-Adressen ansehen, ohne etwas zu schreiben:

```bash
python3 scripts/generate_allowlist.py --no-download
```

## Warum die Mods nicht im Repo liegen

Die Mods des offiziellen Packs stehen **mit ihrer Adresse** in der Allowlist, nicht als JAR.
Der Client laedt sie - wie der offizielle Launcher mit seinem `mod_cache` - in
`<gameDir>/secure-client-additions/cache/mod_cache/` und legt sie von dort in den
`mods`-Ordner. Vorteile: das Repo bleibt klein, und die Mods sind immer die des offiziellen
Packs.

Unter `secure-client/files/` landet nur, was es nirgends anders gibt. Das offizielle Pack
`norisk-prod` besteht **ausschliesslich aus Mods** - es enthaelt **keine** Resource Packs und
**keine** Shader. Erst ein Lauf mit einem Instanzpfad legt solche Dateien unter `files/` ab.

## Der Client laedt immer alles neu

Fehlt eine erlaubte Datei im Spielverzeichnis oder hat sie einen anderen Inhalt als in der
Allowlist angegeben, wird sie ersetzt und das Spiel neu gestartet. Nach einem Reset werden
die Dateien genauso wiederhergestellt.

## Basis-URL

Standardmaessig liest die Mod aus:

```
https://raw.githubusercontent.com/LeoGoettlinger/SC-ModPack/main/secure-client/
```

Ueberschreiben laesst sich die Basis-URL auf Client-Seite:

* System-Property: `-Dsecureclientadditions.repoBaseUrl=https://example.com/pfad/`
* Umgebungsvariable: `SECURECLIENTADDITIONS_REPO_BASE_URL=https://example.com/pfad/`
* Datei: `<gameDir>/secure-client-additions/repo-url.txt`

`main.json` muss immer unter dem Basis-URL-Pfad liegen und heisst immer `main.json`.

## Wichtige Regeln

* **Nicht gelistete Mods werden entfernt** und das Spiel wird neu gestartet.
  Ausgenommen sind nur `secureclientadditions`, `fabric-api` und `fabricloader`.
* Ein Eintrag **ohne** `sha256` erlaubt die Mod, prueft aber nur den Namen.
* Ein Eintrag **ohne** `version` ignoriert den Versionsvergleich.
* `blockedKeywords` sperrt Mods immer - auch wenn sie auf der Allowlist stehen.
  Der Vergleich ist ein **Substring** auf ID und Name (normalisiert, ohne Leerzeichen und
  Bindestriche). Deshalb stehen dort nur eindeutige Clientnamen - ein kurzes oder
  allgemeines Wort wuerde normale Mods mitreffen.
* `resourcePacks` und `shaders` sind **absichtlich leer**: damit wird die Kategorie nicht
  geprueft und jeder Spieler behaelt seine Shader und Texture Packs. Mit einem Eintrag wird
  die Liste zur Positivliste - alles andere gilt dann als Verletzung. Das offizielle Pack
  besteht nur aus Mods und enthaelt weder Packs noch Shader.
* `agents` ist eine **Sonderliste**: ist sie leer, ist **jede** Injection verboten.
* Benutzernamen aus `allowed-usernames.json` werden von **allen** Pruefungen ausgenommen.
* `restoreMissingFiles` (Standard `true`) laedt erlaubte Dateien nach, wenn sie fehlen oder
  einen anderen SHA-256 haben.
* `agents` ist eine **Sonderliste**: ist sie leer, ist **jede** Injection verboten.
* `Sample_Craft` ist der fest eingetragene Administrator und darf aus
  `allowed-usernames.json` nicht entfernt werden.
* Der NoRisk Client ist ein Utility-Client, kein Hack-Client. In
  `disabled-norisk-functions.json` stehen deshalb **Module** wie `ZoomModule` oder
  `FreeLookModule`, nicht Cheat-Funktionen. Der Server schaltet sie mit dem Payload der
  offiziellen [NoRisk Server API](https://docs.norisk.gg) ab.

## Skripte

Die Skripte unter `scripts/` sind **Werkzeug, kein Inhalt**. Sie stammen aus dem Mod-Repo
<https://github.com/LeoGoettlinger/Secure-Client> und werden hier nur mitgepflegt:

| Skript | Zweck |
|---|---|
| `scripts/check_prompt.py` | prueft, dass `Prompt.md` und die Dateien unter `secure-client/` zusammenpassen |
| `scripts/generate_allowlist.py` | erzeugt `allowlist.json` (und bei einer Instanz `files/`) |
| `scripts/update_modpack.py` | alles in einem Schritt: Allowlist erzeugen, pruefen, committen |

```bash
python3 scripts/check_prompt.py secure-client --strict   # muss mit "Fehler: 0" enden
```

`--strict` prueft zusaetzlich die Dateien ausserhalb von `secure-client/` (Skripte, `Prompt.md`).
Fehlende Hashes meldet der Checker als `WARN`, nicht als Fehler.

Alles in einem Schritt aus einer installierten Instanz (committet, pusht **nicht**):

```bash
python3 scripts/update_modpack.py /pfad/zu/deiner/Instanz .
python3 scripts/update_modpack.py /pfad/zu/deiner/Instanz . --dry-run   # nur zeigen
```

Das Skript fasst `allowed-usernames.json`, `bans.json`, `disabled-norisk-functions.json`
und `forced-configs/` **nicht** an - die gehoeren dem Betreiber.

## Verweise

* Mod-Repo: <https://github.com/LeoGoettlinger/Secure-Client>
* NoRisk Client Launcher: <https://github.com/NoRiskClient/noriskclient-launcher>
* NoRisk Configs (offizielle Packs): <https://github.com/NoRiskClient/nrc-configs>
* NoRisk Server API: <https://github.com/NoRiskClient/nrc-server-api>
* Fabric: <https://fabricmc.net/develop/>
