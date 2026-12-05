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
├── files/                         # Die erlaubten Dateien (Mods, Packs, Shader)
└── forced-configs/                # Config-Dateien, die erzwungen werden
```

## Allowlist erzeugen

Die Allowlist wird **nicht von Hand** gepflegt, sondern aus dem offiziellen NoRisk-Pack erzeugt:

```bash
python3 scripts/generate_allowlist.py
```

Das Skript laedt das Pack `norisk-prod` fuer Minecraft **26.3** mit **Fabric** aus
<https://github.com/NoRiskClient/nrc-configs>, loest je Mod die Download-Adresse auf
(Maven bei den `nrc-*`-Mods, Modrinth bei den uebrigen), laedt die JARs, ermittelt
ID, Anzeigename, Version und SHA-256 aus dem `fabric.mod.json`, legt die JARs unter
`secure-client/files/mods/` ab und schreibt `secure-client/allowlist.json`.

Alternativ (oder ohne Netz) liest das Skript eine installierte NoRisk-Instanz:

```bash
python3 scripts/generate_allowlist.py ~/.local/share/PrismLauncher/instances/noriskclient/new
```

Nur die Download-Adressen ansehen, ohne etwas zu schreiben:

```bash
python3 scripts/generate_allowlist.py --no-download
```

`secure-client/allowlist.json` und `secure-client/files/mods/` gehoeren danach zusammen
committet und gepusht - die JARs sind der Lieferweg, ohne sie kann der Client die
erlaubten Mods nicht wiederherstellen.

### Aktueller Stand (noch offen)

`secure-client/allowlist.json` enthaelt bereits alle **25 Mods** des Produktionspacks mit
`id`, `name` und der Build-Version aus dem offiziellen Pack, aber **noch keine `sha256`-
und `file`-Werte** - die JARs wurden noch nicht geladen. Solange `sha256` fehlt, prueft der
Client nur Name/ID; der Versionsvergleich greift trotzdem, weil `version` gesetzt ist.

Zum Vervollstaendigen auf einem Rechner mit Netz:

```bash
python3 scripts/generate_allowlist.py   # schreibt Hashes und kopiert die JARs
python3 scripts/check_prompt.py secure-client --strict
git add secure-client/allowlist.json secure-client/files/mods
git commit -m "Allowlist mit Hashes und JARs erzeugen"
```

Hinweis: Der Modrinth-Maven-Proxy liefert die JARs bei einigen Mods nur unter einem
generischen Dateinamen aus. Passt ein `fabric.mod.json` nicht zur erwarteten Mod, den
Eintrag von Hand mit dem echten Release-Dateinamen aus Modrinth nachziehen.

## Der Client laedt immer alles neu

Die Mod laedt die erlaubten Dateien bei **jedem Start** neu herunter. Stimmt der Inhalt
nicht mit der Allowlist ueberein, wird die Datei ersetzt und das Spiel neu gestartet.
Damit ist dieses Repo die Quelle der Wahrheit - auch fuer die Dateien selbst.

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

## Erste Schritte

1. `secure-client/main.json` enthaelt bereits die Serveradresse:
   ```json
   "server": { "address": "play.samplecraft.net", "port": 25565, "label": "Server Spielen" }
   ```
   Der Port bleibt `25565`, damit der SRV-Eintrag von `play.samplecraft.net` greift.
2. `secure-client/allowed-usernames.json` enthaelt `Sample_Craft` (Administrator, bleibt drin).
3. `secure-client/disabled-norisk-functions.json` ist absichtlich **leer** - es wird aktuell
   kein NoRisk-Modul abgeschaltet.
4. `secure-client/bans.json` ist leer.
5. Allowlist samt JARs erzeugen (siehe oben) und beides committen.
6. `python3 scripts/check_prompt.py secure-client --strict` laufen lassen - am Ende muss
   `Fehler: 0` stehen.
7. Alles auf `main` pushen - der Client liest die Dateien ohne Build-Schritt.

## Wichtige Regeln

* **Nicht gelistete Mods werden entfernt** und das Spiel wird neu gestartet.
  Ausgenommen sind nur `secureclientadditions`, `fabric-api` und `fabricloader`.
* Ein Eintrag **ohne** `sha256` erlaubt die Mod, prueft aber nur den Namen.
* Ein Eintrag **ohne** `version` ignoriert den Versionsvergleich.
* `blockedKeywords` sperrt Mods immer - auch wenn sie auf der Allowlist stehen.
  Der Vergleich ignoriert Leerzeichen und Bindestriche, `"kill aura"` sperrt also auch `KillAura`.
* Benutzernamen aus `allowed-usernames.json` werden von **allen** Pruefungen ausgenommen.
* `restoreMissingFiles` (Standard `true`) laedt erlaubte Dateien aus `files/` nach, wenn sie
  fehlen oder einen anderen SHA-256 haben. Steht es auf `false`, wird nichts nachgeladen.
* `agents` ist eine **Sonderliste**: ist sie leer, ist **jede** Injection verboten.
  Das gilt auch fuer `resourcePacks` und `shaders`, sobald dort Eintraege stehen.
* `Sample_Craft` ist der fest eintragene Administrator und darf aus
  `allowed-usernames.json` nicht entfernt werden.
* Der NoRisk Client ist ein Utility-Client, kein Hack-Client. In
  `disabled-norisk-functions.json` stehen deshalb **Module** wie `ZoomModule` oder
  `FreeLookModule`, nicht Cheat-Funktionen. Der Server schaltet sie mit dem Payload der
  offiziellen [NoRisk Server API](https://docs.norisk.gg) ab.
* Ist die Basis-URL nicht erreichbar, wird **nichts** geprueft und **nichts** geloescht -
  der Client wartet dann auf die Konfiguration.

## Woerter, die `blockedKeywords` immer treffen

Die Blockliste wirkt auf den Namen und die ID einer Mod. Damit auch der NoRisk-Funktionsname
`KillAura` als Mod-Name erkannt wird, koennen Leerzeichen und Bindestriche weggelassen werden.

## Skripte

Die Skripte unter `scripts/` sind **Werkzeug, kein Inhalt**. Sie stammen aus dem Mod-Repo
<https://github.com/LeoGoettlinger/Secure-Client> (`scripts/check_prompt.py`, `docs/sc-modpack.patch`)
und werden hier nur mitgepflegt:

| Skript | Zweck |
|---|---|
| `scripts/check_prompt.py` | prueft, dass `Prompt.md` und die Dateien unter `secure-client/` zusammenpassen |
| `scripts/generate_allowlist.py` | erzeugt `allowlist.json` und `files/mods/` aus dem offiziellen NoRisk-Pack oder einer Instanz |

```bash
python3 scripts/check_prompt.py secure-client --strict   # muss mit "Fehler: 0" enden
```

`--strict` prueft zusaetzlich die Dateien ausserhalb von `secure-client/` (Skripte, `Prompt.md`).

## Verweise

* Mod-Repo: <https://github.com/LeoGoettlinger/Secure-Client>
* NoRisk Client Launcher: <https://github.com/NoRiskClient/noriskclient-launcher>
* NoRisk Configs (offizielle Packs): <https://github.com/NoRiskClient/nrc-configs>
* Fabric: <https://fabricmc.net/develop/>
