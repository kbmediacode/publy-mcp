<p align="center">
  <img src="assets/logo.png" alt="publy.ch" width="280">
</p>

# publy.ch MCP-Server

Verbinde ChatGPT, Claude, Cursor oder Claude Code mit deinem Arbeitsbereich in [publy.ch](https://publy.ch). Dein Assistent sieht dann, was heute offen ist, liest Bewertungen, Kommentare und Kennzahlen, schreibt Beiträge und Antworten in der Stimme deines Betriebs und plant sie ein, wenn du Ja sagst. Dein Google-Unternehmensprofil pflegt er vollständig: Öffnungszeiten, Feiertage, Beschreibung, Kategorien, Fotos, Leistungen, Merkmale, Einzugsgebiet und Google-Beiträge.

**publy.ch ist ein Social-Media-Werkzeug für Betriebe in der Schweiz.** Kern ist das Erstellen, Gestalten und Planen von Beiträgen für Instagram, Facebook, LinkedIn, X, TikTok, YouTube, Pinterest und Threads. Dazu kommen Kommentare, Google-Bewertungen, QR-Codes und Poster, Formulare, Blog und KI-Sichtbarkeit. Den ganzen Produktumfang und was davon über MCP geht zeigt [docs/was-publy-macht.md](docs/was-publy-macht.md).

> **English:** see [README.en.md](README.en.md).

**Hinweis:** In diesem Repository liegt kein Quellcode. Der Server wird von publy.ch betrieben. Hier stehen Beschreibung, Werkzeugliste und Anleitung.

## Auf einen Blick

| | |
|---|---|
| Art | Gehosteter Remote-MCP-Server, nichts zu installieren |
| Transport | Streamable HTTP, zustandslos |
| Adresse | `https://auth.publy.ch/functions/v1/mcp`. Den Arbeitsbereich wählst du beim Anmelden. |
| Anmeldung | OAuth 2.1 mit PKCE (ChatGPT, Claude) oder Zugangsschlüssel als Bearer-Token (Cursor, Claude Code) |
| Protokollversionen | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| Werkzeuge | 113, davon 27 für das Google-Unternehmensprofil, siehe [docs/werkzeuge.md](docs/werkzeuge.md) und [tools.json](tools.json) |
| Anleitung | [publy.ch/docs/mcp/](https://publy.ch/docs/mcp/), für Agenten auch als Markdown: [publy.ch/docs/mcp.md](https://publy.ch/docs/mcp.md) |
| MCP Apps | Upload-Fenster für Fotos direkt im Chat (`ui://publy/fotos-hochladen`) |
| Voraussetzung | Arbeitsbereich mit Plan **Local** oder **publy Premium** |
| Sprache | Deutsch |

## Was der Assistent kann

- **Social Media:** Beitragstexte in der Stimme des Betriebs schreiben, Beiträge mit Bildern oder Video als Entwurf anlegen und auf bis zu acht Kanälen einplanen, auch einen ganzen Monat auf einmal, geplante Beiträge verschieben, ändern und löschen, veröffentlichte Beiträge und ihre Zahlen lesen
- **KI-Sichtbarkeit:** lesen, wie oft ChatGPT, Perplexity, Gemini und Claude den Betrieb nennen, gemessene Fragen aufnehmen und entfernen, die Zahl der Blogbeiträge im Monat und die Freigabe einstellen, dazu Ziel, Aussehen und Laufen des Blogs, auch den Blog unter /blog auf der Website, die publy.ch hostet. Dazu die zwei gehosteten Websites (eine mit Blog, eine ohne): hochladen, online oder offline schalten, Domain verbinden
- **Google-Unternehmensprofil:** das ganze Profil lesen und pflegen: Beschreibung, Telefon, Website, Kategorien, Öffnungszeiten, Feiertage und weitere Zeiten wie Lieferung, Einzugsgebiet, Eröffnungsdatum, Fotos, Merkmale, Leistungen, Speisekarte und Knöpfe wie «Termin buchen». Dazu Google-Beiträge (Neuigkeit, Event, Angebot) planen, den Profil-Check mit Punktzahl und die Suchbegriffe lesen, Bewertungsantworten ändern und die automatische Antwort einstellen
- **QR-Codes und Formulare:** gezählte QR-Codes anlegen, umhängen und ihre Scans lesen, Formulare anlegen (auch aus Vorlagen), Texte und Felder ändern, veröffentlichen und ihre Eingänge verwalten
- **Antworten, Marke und Vor Ort:** Bausteine und Abschlusszeile der Antworten pflegen, das Bewertungs-Widget einstellen, Marke und Betriebswissen samt Prüfliste und Schreibweise pflegen, Baustellen anlegen und Vor-Ort-Texte vorschlagen
- **Lesen:** was heute offen ist, Kennzahlen, Google-Bewertungen, Kommentare, geplante und veröffentlichte Beiträge, Formularanfragen, Galerie, Betriebswissen, KI-Sichtbarkeit und Blogentwürfe
- **Fotos im Chat hochladen:** In Claude öffnet sich ein Fenster, du ziehst die Fotos hinein und der Assistent plant sie ein
- **Eigene Bilder und Videos übernehmen:** Bilder und Videos (MP4 oder MOV), die dein Assistent, ein Bild- oder Video-Werkzeug oder du selbst erstellt hast, lassen sich mit einem Beitrag einplanen, auch als Reel, auf TikTok und auf YouTube
- **Entwerfen:** Beitragstexte und Antworten vorschlagen, Beiträge als Entwurf anlegen, Blogentwürfe nachbessern oder zurückweisen, Angaben für das Betriebswissen vorschlagen
- **Veröffentlichen** (nur mit diesem Recht): Beiträge planen, auch einen ganzen Monat auf einmal, geplante Beiträge verschieben, ändern und löschen, Antworten senden, Blogentwürfe freigeben, den Blog steuern und das Google-Profil ändern. Der Assistent fragt vorher ausdrücklich nach.

Kanäle: Instagram, Facebook, LinkedIn, X (Twitter), TikTok, YouTube, Pinterest und Threads, je nachdem, was im Arbeitsbereich verbunden ist.

### Was dieser Zugang nicht kann

Das betrifft nur den MCP-Zugang. In der App kann publy.ch das alles, siehe [docs/was-publy-macht.md](docs/was-publy-macht.md).

- Poster und Vorlagen gestalten und das Bild eines QR-Codes zeichnen (der Server liefert den Kurzlink des Codes)
- Kanäle oder das Google-Profil verbinden und trennen
- Plan, Zahlung oder Zugänge ändern
- Bereits veröffentlichte Social-Media-Beiträge löschen
- Google-Bewertungen löschen, das kann nur Google
- Den Geschäftstyp bei Google wechseln oder das Profil dauerhaft schliessen

publy.ch erzeugt über diesen Zugang keine Bilder und keine Videos. Fertige Bilder und Videos nimmt der Server aber an.

## Verbinden in drei Schritten

1. Im Assistenten einen eigenen Connector oder MCP-Server mit dieser Adresse anlegen:
   ```
   https://auth.publy.ch/functions/v1/mcp
   ```
2. Mit deinem publy.ch-Konto anmelden.
3. Den Arbeitsbereich und die Rechte wählen und erlauben.

Eine Verbindung gilt für einen Arbeitsbereich. Für einen zweiten Arbeitsbereich im selben Assistenten nimmst du dessen eigene Adresse aus **Einrichtung → MCP** (`https://auth.publy.ch/functions/v1/mcp/<kennung>`).

Die Anleitung für jeden Assistenten steht in [docs/verbinden.md](docs/verbinden.md).

## Rechte

Beim Verbinden legst du fest, was der Assistent darf:

| Recht | Erlaubt |
|---|---|
| **Lesen** | Kennzahlen, Bewertungen, Google-Profil, Kommentare, Beiträge, Blog, Anfragen, KI-Sichtbarkeit und Galerie ansehen. Immer dabei. |
| **Entwerfen** | Texte und Antworten vorschlagen, Entwürfe anlegen, Blogentwürfe nachbessern. Nichts davon erscheint öffentlich. |
| **Veröffentlichen** | Beiträge planen, Antworten senden, Blogentwürfe freigeben, das Google-Profil ändern. Der Assistent fragt vorher nach. |

Werkzeuge, für die ein Zugang kein Recht hat, sieht der Assistent gar nicht.

## Kosten

Der Zugang selbst kostet nichts zusätzlich. Zwei Werkzeuge verbrauchen je 0.1 Credit aus dem Monatsguthaben des Arbeitsbereichs, weil dabei ein Sprachmodell schreibt: `beitragstext_vorschlagen` und `antwort_vorschlagen`. Alles andere ist kostenlos, auch alle Werkzeuge für das Google-Profil.

## Sicherheit und Daten

Kurzfassung: Ein Zugang gilt für genau einen Arbeitsbereich und lässt sich in publy.ch jederzeit widerrufen. Jeder Aufruf wird protokolliert. **Was der Assistent liest, geht an seinen Anbieter** (zum Beispiel OpenAI oder Anthropic), auch Namen aus Bewertungen und Anfragen. Details stehen in [docs/sicherheit-und-daten.md](docs/sicherheit-und-daten.md).

## Links

- Website: https://publy.ch
- Datenschutz: https://publy.ch/datenschutz
- AGB: https://publy.ch/agb
- Impressum: https://publy.ch/impressum
- Kontakt: team@publy.ch

## Anbieter

KBX GmbH, Im Feld 9, 6212 St. Erhard, Schweiz
