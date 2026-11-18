# Verbinden

Voraussetzung: ein Arbeitsbereich in publy.ch mit Plan **Local** oder **publy Premium**. Jedes Mitglied des Arbeitsbereichs kann einen Assistenten verbinden.

## Die Adresse

In publy.ch unter **Einrichtung → MCP** steht die Adresse deines Arbeitsbereichs:

```
https://auth.publy.ch/functions/v1/mcp/<kennung>
```

Die Kennung besteht aus 20 Zeichen und gehört zu genau einem Arbeitsbereich. Die Adresse allein gibt keinen Zugriff: Wer sie benutzt, muss sich trotzdem anmelden oder einen Zugangsschlüssel haben.

Du kannst die Adresse im selben Bereich neu erzeugen. Danach sind alle verbundenen Assistenten und alle Zugangsschlüssel getrennt und müssen neu verbunden werden.

## ChatGPT

1. In ChatGPT die Einstellungen öffnen, dann **Connectors**.
2. Einen neuen Connector anlegen und die Adresse einfügen.
3. Mit deinem publy.ch-Konto anmelden und auf der Seite, die sich öffnet, erlauben.

## Claude (claude.ai, Desktop, Mobil)

1. In Claude die Einstellungen öffnen, dann **Connectors**.
2. **Benutzerdefinierten Connector hinzufügen** und die Adresse einfügen.
3. Mit deinem publy.ch-Konto anmelden und auf der Seite, die sich öffnet, erlauben.

In Claude erscheint beim Werkzeug `fotos_hochladen` ein Upload-Fenster direkt im Chat.

## Claude Code

1. In publy.ch unter **Einrichtung → MCP** einen Zugangsschlüssel anlegen und kopieren.
2. Im Terminal:

```bash
claude mcp add --transport http publy https://auth.publy.ch/functions/v1/mcp/<kennung> \
  --header "Authorization: Bearer <schlüssel>"
```

## Cursor und andere Clients mit Konfigurationsdatei

1. In publy.ch einen Zugangsschlüssel anlegen und kopieren.
2. In den MCP-Einstellungen eintragen:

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

Clients, die OAuth für Remote-Server können, brauchen keinen Schlüssel. Es genügt die Adresse.

## Der erste Aufruf

Ein guter Anfang ist eine Frage wie „Was ist heute in publy offen?“. Der Assistent ruft dann `lage_heute` auf. `arbeitsbereich` zeigt Plan, verbleibende Aktionen und die Rechte des Zugangs.

## Trennen

In publy.ch unter **Einrichtung → MCP** stehen alle Zugänge mit dem Zeitpunkt ihrer letzten Nutzung. Jeder Zugang lässt sich dort widerrufen, auch von anderen Mitgliedern des Arbeitsbereichs.
