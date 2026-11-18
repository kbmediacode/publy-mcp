# Verbinden

Voraussetzung: ein Arbeitsbereich in publy.ch mit Plan **Local** oder **publy Premium**. Jedes Mitglied des Arbeitsbereichs kann einen Assistenten verbinden.

## Die Adressen

**Gemeinsame Adresse** für alle:

```
https://auth.publy.ch/functions/v1/mcp
```

Beim Anmelden wählst du, welchen Arbeitsbereich der Assistent sehen soll. Hast du nur einen mit passendem Plan, ist er schon vorgewählt. Die Verbindung bleibt danach an diesen einen Arbeitsbereich gebunden.

**Adresse je Arbeitsbereich**, zu finden in publy.ch unter **Einrichtung → MCP**:

```
https://auth.publy.ch/functions/v1/mcp/<kennung>
```

Diese Adresse brauchst du, wenn du mehrere Arbeitsbereiche im selben Assistenten verbinden willst, oder für einen Zugangsschlüssel (Cursor, Claude Code). Die Kennung besteht aus 20 Zeichen. Die Adresse allein gibt keinen Zugriff: Wer sie benutzt, muss sich trotzdem anmelden oder einen Zugangsschlüssel haben.

Erneuerst du die Adresse eines Arbeitsbereichs, werden alle verbundenen Assistenten und alle Zugangsschlüssel dieses Arbeitsbereichs getrennt, auch die über die gemeinsame Adresse.

## ChatGPT

1. In ChatGPT die Einstellungen öffnen, dann **Connectors**.
2. Einen neuen Connector anlegen und die gemeinsame Adresse einfügen.
3. Mit deinem publy.ch-Konto anmelden, den Arbeitsbereich wählen und erlauben.

## Claude (claude.ai, Desktop, Mobil)

1. In Claude die Einstellungen öffnen, dann **Connectors**.
2. **Benutzerdefinierten Connector hinzufügen** und die gemeinsame Adresse einfügen.
3. Mit deinem publy.ch-Konto anmelden, den Arbeitsbereich wählen und erlauben.

In Claude erscheint beim Werkzeug `fotos_hochladen` ein Upload-Fenster direkt im Chat.

## Claude Code

Mit Anmeldung im Browser:

```bash
claude mcp add --transport http publy https://auth.publy.ch/functions/v1/mcp
```

Oder mit Zugangsschlüssel (in publy.ch unter **Einrichtung → MCP** anlegen):

```bash
claude mcp add --transport http publy https://auth.publy.ch/functions/v1/mcp/<kennung> \
  --header "Authorization: Bearer <schlüssel>"
```

## Cursor und andere Clients mit Konfigurationsdatei

Clients, die OAuth für Remote-Server beherrschen, brauchen nur die gemeinsame Adresse:

```json
{
  "mcpServers": {
    "publy": { "url": "https://auth.publy.ch/functions/v1/mcp" }
  }
}
```

Mit Zugangsschlüssel:

```json
{
  "mcpServers": {
    "publy": {
      "url": "https://auth.publy.ch/functions/v1/mcp/<kennung>",
      "headers": { "Authorization": "Bearer <schlüssel>" }
    }
  }
}
```

## Der erste Aufruf

Ein guter Anfang ist eine Frage wie „Was ist heute in publy offen?“. Der Assistent ruft dann `lage_heute` auf. `arbeitsbereich` zeigt den verbundenen Arbeitsbereich, den Plan, die verbleibenden Aktionen und die Rechte des Zugangs.

## Trennen

In publy.ch unter **Einrichtung → MCP** stehen alle Zugänge mit dem Zeitpunkt ihrer letzten Nutzung. Jeder Zugang lässt sich dort widerrufen, auch von anderen Mitgliedern des Arbeitsbereichs.
