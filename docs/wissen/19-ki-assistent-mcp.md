# KI-Assistenten verbinden (MCP)

Stand: 19. November 2026. Gilt für die App unter publy.ch/dashboard.

## Was das ist

Unter **Einrichtung, MCP** verbindest du einen KI-Assistenten wie ChatGPT, Claude, Cursor oder Claude Code mit deinem Arbeitsbereich. Der Assistent sieht dann, was heute offen ist, liest Bewertungen, Kommentare, Beiträge und Kennzahlen, schreibt Beiträge und Antworten in der Stimme deines Betriebs und plant sie ein, wenn du Ja sagst. MCP steht für Model Context Protocol, den offenen Standard, über den Assistenten mit Werkzeugen sprechen.

## Wer es nutzen kann

- Ab **Local**, auch mit publy Premium. Im Gratis-Plan steht der Eintrag nicht in der Seitenleiste.
- Jedes Mitglied des Arbeitsbereichs: Eigentümer, Kundenzugang, Betreuung, Team.
- Endet der Plan: "MCP gehört zu Local und publy Premium. Bestehende Zugänge bleiben stehen, arbeiten aber erst wieder mit einem dieser Pläne."

## Verbinden

**ChatGPT und Claude:** In den Einstellungen unter Connectors einen eigenen Connector anlegen, die Adresse `https://auth.publy.ch/functions/v1/mcp` einfügen, mit dem publy.ch-Konto anmelden, Arbeitsbereich und Rechte wählen und erlauben.

**Cursor und Claude Code:** Im Bereich MCP unter "Zugänge" einen **Zugangsschlüssel anlegen** (Name, zum Beispiel "Cursor auf dem Laptop", und Rechte). Der Schlüssel wird nur einmal angezeigt. Dazu die Adresse des Arbeitsbereichs aus dem Kasten "Adresse" verwenden. Die Anleitung mit fertigem Befehl bzw. JSON steht im Bereich selbst.

Eine Verbindung gilt für genau einen Arbeitsbereich. Für mehrere Arbeitsbereiche im selben Assistenten nimmst du die eigene Adresse jedes Arbeitsbereichs aus dem Kasten "Adresse". "Adresse erneuern" trennt alle Assistenten und Schlüssel dieses Arbeitsbereichs.

## Rechte

| Recht | Erlaubt |
|---|---|
| Lesen | immer an: Kennzahlen, Bewertungen, Kommentare, Beiträge, Anfragen, Galerie, Betriebswissen, KI-Sichtbarkeit, Blogentwürfe |
| Entwerfen | Texte und Antworten vorschlagen, Entwürfe anlegen, Blogentwürfe nachbessern. Nichts davon erscheint öffentlich. |
| Veröffentlichen | Beiträge planen, Antworten senden, Blogentwürfe freigeben. Der Assistent fragt vorher nach. |

Neue Schlüssel haben von Haus aus Lesen und Entwerfen.

## Was der Assistent kann und nicht kann

Kann: lesen (siehe oben), Fotos direkt im Chat hochladen (in Claude öffnet sich ein Upload-Fenster), fertige Bilder in die Galerie legen und einplanen, Beitragstexte und Antworten vorschlagen, Beiträge und ganze Monate planen, Antworten auf Bewertungen und Kommentare senden, Blogentwürfe freigeben.

Kann nicht: Kanäle verbinden oder trennen, Plan, Zahlung oder Zugänge ändern, etwas löschen, QR-Codes oder Formulare anlegen, Bilder erzeugen. Das alles geht in der App.

## Kosten

Der Zugang kostet nichts zusätzlich. Ein Textvorschlag und ein Antwortvorschlag kosten je 1 Aktion aus dem Monatskontingent. Alles andere ist kostenlos.

## Sicherheit und Protokoll

- Was der Assistent liest, geht an seinen Anbieter, etwa OpenAI oder Anthropic, auch Namen aus Bewertungen und Anfragen.
- Jeder Aufruf steht im **Protokoll** unten im Bereich: Zeit, Werkzeug, Zugang, Ergebnis.
- Je Zugang siehst du angelegt am, zuletzt benutzt und Aufrufe in 30 Tagen. "Widerrufen" trennt ihn sofort und endgültig.

## Häufige Fragen

**Warum sehe ich den Eintrag MCP nicht?**
Der Arbeitsbereich ist im Gratis-Plan. MCP gibt es ab Local.

**Kann der Assistent ohne mein Ja etwas veröffentlichen?**
Nur mit dem Recht "Veröffentlichen", und auch dann fragt er vorher ausdrücklich nach und zeigt den genauen Text.

**Mehr Technik?** Werkzeugliste: [../werkzeuge.md](../werkzeuge.md), Anleitung: [../verbinden.md](../verbinden.md), Daten: [../sicherheit-und-daten.md](../sicherheit-und-daten.md).
