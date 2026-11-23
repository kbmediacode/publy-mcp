# Werkzeuge

25 Werkzeuge in drei Rechtestufen. Die genauen Namen, Beschreibungen, Eingabeschemata und Annotationen, wie der Server sie bei `tools/list` liefert, stehen in [tools.json](../tools.json).

**Credits:** Werkzeuge mit einer Zahl verbrauchen so viele Credits aus dem Monatsguthaben des Arbeitsbereichs. Alle anderen sind kostenlos.

## Lesen

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `lage_heute` | Was heute offen ist: unbeantwortete Bewertungen und Kommentare, ungelesene Anfragen, Blogentwürfe vor der Freigabe, gespeicherte Antwortentwürfe | – |
| `arbeitsbereich` | Name und Plan des Arbeitsbereichs, verbundene Kanäle, verbleibende Credits im Monat, Rechte dieses Zugangs | – |
| `kennzahlen` | Zahlen für 7, 30 oder 90 Tage: Beiträge und Aufrufe, Follower je Kanal, neue Google-Bewertungen und Schnitt, Anfragen, Nennungen in KI-Antworten | `tage` |
| `bewertungen_auflisten` | Google-Bewertungen mit Sternen, Text und vorhandener Antwort, auf Wunsch nur unbeantwortete | `nur_offen`, `anzahl` |
| `kommentare_auflisten` | Kommentare unter den eigenen Beiträgen auf Instagram, Facebook und weiteren Kanälen | `nur_offen`, `anzahl` |
| `beitraege_auflisten` | Veröffentlichte Beiträge mit Kanal, Datum, Link und gemessenen Zahlen | `tage` |
| `anfragen_auflisten` | Anfragen aus den Formularen des Betriebs mit den ausgefüllten Feldern | `tage`, `nur_ungelesen` |
| `galerie_suchen` | Bilder und Designs aus der Galerie, optional nach einem Wort | `suche`, `anzahl` |
| `betriebswissen` | Bestätigte Angaben des Betriebs: Firma, Standort, Angebote mit Preisen, Rechtliches, was nie behauptet werden darf | – |
| `ki_sichtbarkeit` | Wie oft ChatGPT, Perplexity, Gemini und Claude den Betrieb nennen, bei welchen Fragen er fehlt und wer statt ihm genannt wird | – |
| `freigaben_offen` | Alles, was auf ein Ja wartet: Blogentwürfe und gespeicherte Antwortentwürfe | – |
| `blog_entwurf_lesen` | Voller Text eines Blogbeitrags (Markdown) mit Titel, Meta-Beschreibung, Termin und Status | `id` |

## Entwerfen

Nichts davon wird öffentlich.

| Werkzeug | Was es tut | Eingaben | Credits |
|---|---|---|---|
| `beitragstext_vorschlagen` | Social-Media-Text in der Stimme des Betriebs, mit seinem Betriebswissen, optional zu einem Galeriebild | `thema`, `kanaele`, `laenge`, `hashtags`, `bild_id` | 0.1 |
| `antwort_vorschlagen` | Bis zu drei Antworten auf eine Bewertung oder einen Kommentar. Die erste Fassung liegt danach als Entwurf in der Inbox, gesendet wird nichts. | `quelle`, `id`, `anzahl` | 0.1 |
| `beitrag_entwurf_anlegen` | Beitrag mit Text und Bildern als Entwurf im Kalender. Der Betrieb plant ihn selbst ein. | `text`, `kanaele`, `bild_ids`, `termin` | – |
| `blog_nachbessern` | Titel, Meta-Beschreibung und einzelne Textstellen eines Blogentwurfs ändern | `id`, `titel`, `meta_beschreibung`, `ersetzen` | – |
| `blog_zurueckweisen` | Blogentwurf mit einer Anmerkung zurückweisen. Der nächste Schreiblauf berücksichtigt sie. | `id`, `anmerkung` | – |
| `betriebsangabe_vorschlagen` | Eine Angabe für das Betriebswissen vorschlagen. Sie gilt erst, wenn der Betrieb sie bestätigt. | `gruppe`, `schluessel`, `titel`, `wert`, `preis` | – |
| `fotos_hochladen` | Öffnet im Chat ein Upload-Fenster für bis zu 10 Fotos (JPEG, PNG, WebP, vom Telefon auch HEIC). Die `bild_ids` kommen danach als Nachricht zurück. | `hinweis`, `anzahl` | – |
| `bild_hochladen` | Legt ein fertiges Bild in die Galerie, per Link, Base64 oder `upload_id` | `url`, `daten_base64`, `upload_id`, `beschreibung` | – |
| `bild_upload_link` | Signierte Adresse für einen HTTP-PUT, zwei Stunden gültig, für grosse oder lokale Dateien | `typ` | – |

## Veröffentlichen

Diese Werkzeuge stellen etwas öffentlich. Der Assistent zeigt vorher den genauen Text und wartet auf ein ausdrückliches Ja.

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `beitrag_planen` | Plant einen Beitrag mit Text und Bildern auf einen oder mehrere Kanäle, mindestens fünf Minuten im Voraus | `text`, `kanaele`, `bild_ids`, `termin` |
| `beitraege_monat_planen` | Plant bis zu 31 Beiträge auf einmal. Ist einer fehlerhaft, wird keiner geplant. | `beitraege` |
| `antwort_senden` | Sendet eine Antwort öffentlich unter eine Google-Bewertung oder einen Kommentar | `quelle`, `id`, `text` |
| `blog_freigeben` | Gibt einen Blogentwurf frei. Er erscheint am geplanten Termin auf dem Blog des Betriebs. | `id` |

Kanäle für `kanaele`: `instagram`, `facebook`, `linkedin`, `twitter`, `tiktok`, `youtube`, `pinterest`, `threads`. Instagram, TikTok, YouTube und Pinterest brauchen mindestens ein Bild.

## Ressource (MCP Apps)

| URI | Typ | Zweck |
|---|---|---|
| `ui://publy/fotos-hochladen` | `text/html;profile=mcp-app` | Upload-Fenster für `fotos_hochladen`. In Clients ohne MCP Apps (zum Beispiel ChatGPT) gibt es einen Text-Rückfall über `bild_hochladen` und `bild_upload_link`. |

## Typischer Ablauf

1. `lage_heute`: Was ist offen?
2. `bewertungen_auflisten` mit `nur_offen`, dann `antwort_vorschlagen`
3. Der Betrieb liest die Antwort und sagt Ja, dann `antwort_senden`
4. `fotos_hochladen`, danach `beitragstext_vorschlagen` mit `bild_id`, dann `beitrag_planen`
