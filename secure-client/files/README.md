# Referenzdateien des ModPacks

`files/` enthaelt Referenzdateien fuer die Allowlist. **Der Client laedt daraus nichts nach**
und ersetzt keine Dateien. Fehlt eine erlaubte Datei im Spiel oder stimmt ihr SHA-256 nicht,
meldet der Client die Abweichung; der Betreiber bzw. Spieler muss sie selbst beheben.

## Zuordnung

Der relative Pfad aus dem `file`-Feld eines Allowlist-Eintrags zeigt auf die Referenzdatei
unter `secure-client/`:

| Allowlist-Liste | Repository-Pfad | Spielordner |
|---|---|---|
| `resourcePacks` | `files/resourcepacks/<Dateiname>` | `<gameDir>/resourcepacks/` |
| `shaders` | `files/shaders/<Dateiname>` | `<gameDir>/shaderpacks/` |

Der SHA-256 im Eintrag muss zum exakten Inhalt der Referenzdatei passen. Dateinamen und
Pfade muessen exakt dem `file`-Feld entsprechen; Dateien nicht umbenennen. Der Checker
prueft, dass jede referenzierte Datei vorhanden ist.

Die Mods werden nicht als JARs in `files/` abgelegt. Offizielle Mods werden ueber ihre
`url` dokumentiert; der Client laedt sie nicht von dort. Die einzige Ausnahme fuer einen
Download ist das Selbst-Update von Secure Client Additions aus dem eigenen Allowlist-Eintrag.
