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
├── admins.json                    # Administratoren des Servers, mit UUID
├── disabled-norisk-functions.json # Zu deaktivierende NoRisk-Module
├── bans.json                      # Sperren und Deaktivierungen
├── files/                         # nur Dateien, die es nirgends anders gibt
└── forced-configs/                # Config-Dateien, die erzwungen werden
```

## Aktueller Stand

| Datei | Stand |
|---|---|
| `main.json` | `server.address = play.samplecraft.net`, Port `25565` (SRV-Eintrag loest den Port auf) |
| `allowlist.json` | 80 Mods: `secureclientadditions` 1.2.2, 23 Mods aus `norisk-prod`, die Nightly-Alternativen `nrc-mini` / `nrc-standalone` und 54 weitere Eintraege aus der Instanz. Dazu 26 Resource Packs, 20 Shader und 1 Agent (`log4j`, nur Name). Rustic Delight steht auf 1.8.0. Die Allowlist hat keine `owner`-Felder; `optional` steht nur bei `secureclientadditions`, `nrc-mini` und `nrc-standalone`. `kickOnNotAllowedMod: true` |
| `allowed-usernames.json` | `Sample_Craft` (Administrator, bleibt drin) |
| `admins.json` | `Sample_Craft` mit seiner UUID - die Spieler, die auf dem Server handeln duerfen |
| `disabled-norisk-functions.json` | leer - es wird aktuell **kein** NoRisk-Modul abgeschaltet |
| `bans.json` | leer |
| `files/` | 26 Resource Packs und 20 Shader unter den Pfaden aus ihren `file`-Feldern; keine Mod-JARs |
| `forced-configs/` | keine erzwungenen Configs |

Die 25 Mods des offiziellen Packs haben absichtlich keinen `sha256`: NoRisk liefert je
Loader und Minecraft-Version unterschiedliche Baustufen. Die 54 zusaetzlichen Mod-Eintraege
stammen aus der Instanz und haben jeweils einen Hash aus der JAR; sie nennen weder `url` noch
`file`. Die 46 Referenzdateien fuer Resource Packs und Shader liegen unter `files/resourcepacks/`
beziehungsweise `files/shaders/` genau an den Pfaden ihrer `file`-Felder. Der Allowlist-Eintrag
fuer Rustic Delight pinnt die Instanz-JAR 1.8.0 mit SHA-256. Die offizielle
Allowlist-Quelle wird im PR unveraendert uebernommen; ihre Felder werden nicht von Hand
angepasst.

### Die korrigierte Allowlist

Der offizielle NoRisk-Launcher und sein eingebauter Mod-Downloader koennen Dateien in
Cache- und Instanzordnern ablegen. Der Pfad allein beweist nicht, wer eine Datei verwaltet.

Die korrigierte `allowlist.json` enthaelt absichtlich **keine `owner`-Felder**. Herkunft wird
in dieser Datei nicht behauptet; `owner`-Werte duerfen nicht nachtraeglich aus Dateinamen
oder Pfaden erraten und hinzugefuegt werden. Fuer weitere Aenderungen ist die korrigierte
Quelldatei massgeblich.

**Fuer den Betrieb wichtig:** bekommt das offizielle Pack eine neue Mod, die diese
Allowlist noch nicht kennt, werden die Spieler entfernt, bis die Allowlist neu erzeugt
wurde. Abhilfe: `kickOnNotAllowedMod` auf `false` setzen - dann wird nur gemeldet.

Der Stand passt: `norisk-prod` aus `NoRiskClient/nrc-configs` fuehrt fuer **MC 26.3 /
Fabric** genau die **23** Mods, die diese Allowlist nennt. `nrc-mixin-bootstrap` und
`optifine` stehen zwar im Pack, haben aber **keine** Kompatibilitaet fuer 26.3 - sie
werden bei `norisk-prod` gar nicht installiert.

> **Keine Version aus dem Pack eintragen.** Build-IDs des Launchers sind keine Mod-Versionen.
> Eine gesetzte Version muss aus dem `fabric.mod.json` stammen und mit
> `versionFromJar: true` markiert sein. Falsche Eintraege loesen eine Abweichungsmeldung aus;
> der Server veraendert oder loescht keine Dateien.

## Stand des NoRisk-Packs

Der offizielle Pack-Teil der Allowlist entspricht `norisk-prod` fuer MC 26.3 / Fabric:
23 Produktionsmods plus die Alternativen `nrc-mini` und `nrc-standalone`. Zusaetzlich stehen
die Mod selbst und 54 weitere Mods aus der Instanz in der korrigierten Datei. Die 25
Launcher-Pack-Eintraege haben absichtlich keine festgeschriebene Version oder SHA-256,
weil der Launcher je Loader und Minecraft-Version unterschiedliche Builds liefern kann.
Rustic Delight wurde bewusst auf Version 1.8.0 aktualisiert; der Hash stammt aus der
Instanz-JAR und der Eintrag nennt `versionFromJar: true`.

## Die Mod aktualisiert sich selbst

Seit **1.1.0** laedt sich Secure Client Additions aus diesem Repo selbst nach. Dafuer steht
die Mod als **erster** Eintrag in `secure-client/allowlist.json`:

```json
{
  "id": "secureclientadditions",
  "name": "Secure Client Additions",
  "version": "1.2.2",
  "versionFromJar": true,
  "sha256": "fa89516b084091444b42dbb86230aa21e216a798102c6060b17ca8c325f91d33",
  "target": "secure-client-additions-1.2.2.jar",
  "url": "https://github.com/LeoGoettlinger/Secure-Client/releases/download/v1.2.2/secure-client-additions-1.2.2.jar",
  "optional": true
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

## Allowlist verwalten

`secure-client/allowlist.json` ist die freizugebende Liste. Der aktuelle Stand wurde als
korrigierte Datei aus dem Secure-Client-Repo uebernommen; bestehende SHA-256-Werte,
Adressen und Eintraege werden nicht durch einen unkontrollierten Generator-Lauf ersetzt.

Die Skripte koennen weiterhin beim Erzeugen und Pruefen helfen:

```bash
python3 scripts/generate_allowlist.py
python3 scripts/check_prompt.py secure-client --strict
```

Der Generator liest das offizielle Pack `norisk-prod` fuer Minecraft **26.3** mit
**Fabric** sowie optional eine installierte Instanz. Nach jedem Generator-Lauf den Diff
pruefen, damit die korrigierte Allowlist und ihre Eintraege erhalten bleiben.

## Dateien im Repo

Die 25 Eintraege des offiziellen Produktions- und Nightly-Packs nennen Download-Adressen;
die JARs selbst bleiben ausserhalb dieses Repos. Die 54 zusaetzlichen Instanz-Mods sind
entsprechend der korrigierten Allowlist eingetragen und werden hier nicht als JAR abgelegt.

Die 26 Resource Packs und 20 Shader werden dagegen als Referenzdateien in
`secure-client/files/` mit SHA-256 gefuehrt. Ihre Pfade muessen exakt den jeweiligen `file`-Feldern entsprechen.

`restoreMissingFiles` ist ein historisches Feld ohne Wirkung: Der Client stellt keine
Dateien aus `files/` oder von `url` wieder her. Nur die Secure Client Additions-Mod laedt
beim Selbst-Update ihre eigene JAR. Der Server protokolliert und setzt die Allowlist durch;
er schreibt, benennt, sperrt oder loescht keine Dateien.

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

* **Nicht gelistete Dateien werden gemeldet, nicht veraendert.** Der Client loescht,
  benennt oder sperrt keine Datei. Der Start-Warnbildschirm und der Beitritt melden
  Abweichungen; der Server weist Spieler mit nicht erlaubten Befunden ab. Ausgenommen
  von der Mod-Pruefung sind `secureclientadditions`, `fabric-api` und `fabricloader`.
* Mods werden unabhaengig vom Speicherort gegen die Allowlist geprueft. Eine Mod aus
  dem Mod-Cache oder Mod-Installer ist nicht automatisch erlaubt; steht sie nicht in der
  Allowlist, wird sie gemeldet und der Server kann den Spieler abweisen.
* Die korrigierte Allowlist enthaelt **keine `owner`-Felder**. Das ist beabsichtigt; keine
  Besitzerangaben aus einem Dateipfad ableiten oder von Hand ergaenzen.
* `optional` ist nur bei `secureclientadditions`, `nrc-mini` und `nrc-standalone` gesetzt.
* **Agenten und JVM-Injektionen** werden ebenfalls gemeldet. Ein Agenten-Fund stoppt
  den Spielstart nicht; der Beitritt wird blockiert und der Server wertet den Report aus.
  Der Eintrag `log4j` erlaubt nur genau die Launcher-Option ohne Agent-Datei gleichen Namens.
* Ein Eintrag **ohne** `sha256` erlaubt die Mod, prueft aber nur den Namen.
* Ein Eintrag **ohne** `version` ignoriert den Versionsvergleich.
* `blockedKeywords` meldet Mods immer als Verstoss - auch wenn sie auf der Allowlist stehen.
  Der Vergleich ist ein **Substring** auf ID und Name (normalisiert, ohne Leerzeichen und
  Bindestriche). Deshalb stehen dort nur eindeutige Clientnamen - ein kurzes oder
  allgemeines Wort wuerde normale Mods mitreffen. Dateien werden dadurch nicht veraendert.
* `resourcePacks` und `shaders` sind **Positivlisten**: ist die Allowlist gelesen und die
  Liste leer, ist in der Kategorie **nichts erlaubt**. Der aktuelle Stand erlaubt 26 Resource
  Packs und 20 Shader; die Dateien liegen unter den Pfaden aus ihren `file`-Feldern.
* `agents` ist eine **Sonderliste**: ist sie leer, ist **jede** Injection verboten.
* Benutzernamen aus `allowed-usernames.json` werden von **allen** Pruefungen ausgenommen.
* `restoreMissingFiles` ist historisch und hat keine Wirkung mehr: der Client laedt keine
  erlaubten Dateien nach oder ersetzt sie. Die einzige Download-Ausnahme ist das
  Selbst-Update der Secure Client Additions-Mod.
* **Die Administratoren des Servers** stehen in `admins.json`. Der Nachweis ist die
  **UUID** des Kontos, nicht der Name: auf einem Server im Offline-Modus darf jeder jeden
  Namen benutzen. Ein Eintrag **ohne** UUID wird nur ueber den Namen erkannt - das ist
  schwaecher, und der Server schreibt dann eine Warnung in sein Log. Eine leere Liste
  heisst: niemand darf auf dem Server handeln.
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
| `scripts/test_generate_allowlist.py` | Regressionstests des Generators (Eintraege, Hashes und Leerlisten) |
| `scripts/check_launcher.py` | vergleicht die Mods des offiziellen NoRisk-Launchers mit der Allowlist |
| `scripts/test_check_launcher.py` | Regressionstests des Launcher-Pruefers (Mod-Cache, Mod-Installer, Sperren) |
| `scripts/update_modpack.py` | alles in einem Schritt: Allowlist erzeugen, pruefen, committen |

```bash
python3 scripts/check_prompt.py secure-client --strict   # muss mit "Fehler: 0" enden
```

Den Launcher gegen die Allowlist pruefen - das Skript liest die Listendatei des offiziellen
Launchers (`nrc_fabric_mods_*.txt`), teilt jede Datei so zu wie der Client und meldet
jede Mod, die laeuft, aber nicht in der Allowlist steht:

```bash
python3 scripts/check_launcher.py "<Instanz>" --allowlist secure-client/allowlist.json
```

`--strict` prueft zusaetzlich die Dateien ausserhalb von `secure-client/` (Skripte, `Prompt.md`).
Fehlende Hashes meldet der Checker als `WARN`, nicht als Fehler.

Alles in einem Schritt aus einer installierten Instanz (committet, pusht **nicht**):

```bash
python3 scripts/update_modpack.py /pfad/zu/deiner/Instanz .
python3 scripts/update_modpack.py /pfad/zu/deiner/Instanz . --dry-run   # nur zeigen
```

Das Skript fasst `allowed-usernames.json`, `admins.json`, `bans.json`,
`disabled-norisk-functions.json` und `forced-configs/` **nicht** an - die gehoeren dem
Betreiber.

## Verweise

* Mod-Repo: <https://github.com/LeoGoettlinger/Secure-Client>
* NoRisk Client Launcher: <https://github.com/NoRiskClient/noriskclient-launcher>
* NoRisk Configs (offizielle Packs): <https://github.com/NoRiskClient/nrc-configs>
* NoRisk Server API: <https://github.com/NoRiskClient/nrc-server-api>
* Fabric: <https://fabricmc.net/develop/>
