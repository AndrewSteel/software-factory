# Modelle pro Container und pro Skill

Welches Claude-Modell die Factory nutzt, steht in `/etc/software-factory/config.json`. Es gibt drei Ebenen:

```json
"model": "opus",
"models":      { "check": "sonnet", "build": "opus", "accept": "opus", "improve": "opus" },
"skillModels": { "architecture": "opus", "build": "sonnet", "qa": "sonnet" }
```

| Feld | Gilt für | Wirkt über | Ohne Eintrag |
|---|---|---|---|
| `model` | alle Container | Standardwert | `opus` |
| `models.<phase>` | einen Container (eine Phase) | `claude --model …` beim Start des Containers | `model` |
| `skillModels.<skill>` | einen Workflow-Skill | `model:` im Frontmatter des Skills, beim Start des Containers eingetragen | Modell des Containers |

Modellnamen sind Aliase (`opus`, `sonnet`, `haiku`) oder volle Modell-IDs.

## Container und Skills

Pro Issue startet der Runner einen Container **pro Phase**, nicht pro Skill. Die Skills `architecture`, `build` und `qa` laufen nacheinander im **selben Bau-Container** und in derselben Claude-Session:

```
Bau-Container: Start (models.build) → architecture (skillModels.architecture) → build (skillModels.build) → qa (skillModels.qa) → PR, Meldung
```

- `models` legt fest, mit welchem Modell ein Container startet und arbeitet, solange kein Skill mit eigenem Modell aktiv ist.
- `skillModels` wechselt innerhalb des Containers das Modell, sobald der Agent den Skill aufruft. In Prüfung und Abnahme laufen diese Skills nicht. Dort gilt allein `models`.

Offen: Ob Claude Code im Modus `-p` nach dem Ende eines Skills zum Startmodell zurückkehrt oder beim Modell des Skills bleibt, ist noch nicht im Betrieb geprüft. Betroffen ist nur der Schluss des Bau-Laufs nach `qa` (PR anlegen, Meldung). Prüfung siehe unten.

## Wann welcher Eintrag in `models` greift

| Eintrag | Container startet, wenn … |
|---|---|
| `check` | ein neues Issue mit Label `factory` kommt · du auf eine Rückfrage aus der Prüfung antwortest · du ein abgelehntes Issue kommentierst · ein Prüf-Lauf verloren ging |
| `build` | die Prüfung bestanden ist (*Freigegeben*) · die Abnahme zurückgibt (*Rework*) · du auf dem PR einen Änderungswunsch kommentierst · du auf eine Rückfrage aus dem Bau antwortest oder einen fehlgeschlagenen Bau kommentierst |
| `accept` | der Bau den PR gemeldet hat (*Abnahme*) |
| `improve` | du `factory-improve` aufrufst oder `improve.everyDays` fällig ist |

Nach dem Nutzungslimit (*Pausiert*) setzt die Factory den Lauf in derselben Phase fort, also mit demselben Eintrag.

## Änderungen übernehmen

Der Runner liest die Config in jedem Durchlauf neu (alle `pollSeconds`). Neue Modelle gelten für jeden **danach gestarteten** Container, ohne Neustart. Laufende Container behalten ihre Modelle. Nur die Zeile `runner:started` im Log zeigt die Werte vom letzten Neustart.

Datei nicht direkt bearbeiten, sondern über eine temporäre Datei, damit der Runner nie halbes JSON liest:

```bash
jq '.skillModels.build = "sonnet"' /etc/software-factory/config.json > /tmp/c && mv /tmp/c /etc/software-factory/config.json && chmod 600 /etc/software-factory/config.json
```

## Prüfen, welches Modell arbeitet

1. **Runner hat die Config übernommen:**
   ```bash
   journalctl -u software-factory | grep -E 'runner:started|job:started'
   ```
   `job:started` nennt pro Lauf Phase und Modell des Containers.
2. **Container hat die Werte bekommen** (nur solange er läuft):
   ```bash
   docker logs <container> 2>&1 | grep -E 'Starte Claude Code|nutzt Modell'
   docker exec <container> sh -c 'grep -H "^model:" ~/.claude/skills/*/SKILL.md'
   ```
3. **Tatsächlich genutztes Modell:** im Job-Ordner `/var/lib/software-factory/jobs/<owner>__<repo>__<issue>/claude.jsonl`. Die Datei wird bei jeder Phase überschrieben, also direkt nach dem Lauf prüfen.
   ```bash
   jq -r 'select(.subtype=="init") | .model' claude.jsonl     # Startmodell
   jq -r 'select(.type=="assistant" and .parent_tool_use_id==null)
     | .message.model as $m
     | ([.message.content[]? | select(.type=="tool_use" and .name=="Skill") | .input.skill] | join(",")) as $s
     | if $s != "" then "\($m)  → Skill: \($s)" else $m end' claude.jsonl | uniq -c
   ```
   Nach `→ Skill: <name>` sollte das Modell aus `skillModels` folgen. Subagenten sind ausgeblendet, sie dürfen ein anderes Modell nutzen.

`metrics.jsonl` hält pro Lauf das Modell des Containers fest (`model`). Das ist der eingestellte Wert, nicht der gemessene, und ohne die Skill-Modelle.

Bleibt das Modell nach einem Skill-Aufruf gleich, obwohl Schritt 2 stimmt, greift `model:` im Frontmatter im Modus `-p` nicht. Dann müssten architecture, build und qa in getrennte Container.
