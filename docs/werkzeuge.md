# Werkzeuge

63 Werkzeuge in drei Rechtestufen: 26 zum Lesen, 14 zum Entwerfen, 23 zum Veröffentlichen. Die genauen Namen, Beschreibungen, Eingabeschemata und Annotationen, wie der Server sie bei `tools/list` liefert, stehen in [tools.json](../tools.json). Die Datei wird aus dem Code des Servers erzeugt. Dieselbe Liste mit Anleitung steht unter [publy.ch/docs/mcp/werkzeuge/](https://publy.ch/docs/mcp/werkzeuge/).

**Credits:** Werkzeuge mit einer Zahl verbrauchen so viele Credits aus dem Monatsguthaben des Arbeitsbereichs. Alle anderen sind kostenlos.

## Lesen

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `lage_heute` | Was heute offen ist: unbeantwortete Bewertungen und Kommentare, ungelesene Anfragen, Blogentwürfe vor der Freigabe, gespeicherte Antwortentwürfe | keine |
| `arbeitsbereich` | Name und Plan des Arbeitsbereichs, verbundene Kanäle, verbleibende Credits im Monat, Rechte dieses Zugangs | keine |
| `kennzahlen` | Zahlen für 7, 30 oder 90 Tage: Beiträge und Aufrufe, Follower je Kanal, neue Google-Bewertungen und Schnitt, Anfragen, Nennungen in KI-Antworten | `tage` |
| `bewertungen_auflisten` | Google-Bewertungen mit Sternen, Text und vorhandener Antwort, auf Wunsch nur unbeantwortete | `nur_offen`, `anzahl` |
| `kommentare_auflisten` | Kommentare unter den eigenen Beiträgen auf Instagram, Facebook und weiteren Kanälen | `nur_offen`, `anzahl` |
| `beitraege_auflisten` | Veröffentlichte Beiträge mit Kanal, Datum, Link und gemessenen Zahlen | `tage` |
| `beitraege_geplant` | Geplante, entworfene und fehlgeschlagene Beiträge mit id, Status, Termin, Kanälen, Textanfang und Medienart. Die id brauchen Verschieben, Ändern und Löschen. | `von`, `bis`, `kanal`, `anzahl` |
| `anfragen_auflisten` | Anfragen aus den Formularen des Betriebs mit den ausgefüllten Feldern | `tage`, `nur_ungelesen` |
| `galerie_suchen` | Bilder und Designs aus der Galerie, optional nach einem Wort | `suche`, `anzahl` |
| `betriebswissen` | Bestätigte Angaben des Betriebs: Firma, Standort, Angebote mit Preisen, Rechtliches, was nie behauptet werden darf | keine |
| `ki_sichtbarkeit` | Wie oft ChatGPT, Perplexity, Gemini und Claude den Betrieb nennen, bei welchen Fragen er fehlt und wer statt ihm genannt wird | keine |
| `ki_fragen` | Die gemessenen Fragen mit Id, Status, Kategorie, Priorität und ob der Betrieb in den letzten 35 Tagen genannt wurde | `status`, `nur_luecken`, `kategorie`, `suche`, `anzahl` |
| `freigaben_offen` | Alles, was auf ein Ja wartet: Blogentwürfe und gespeicherte Antwortentwürfe | keine |
| `blog_entwurf_lesen` | Voller Text eines Blogbeitrags (Markdown) mit Titel, Meta-Beschreibung, Termin und Status | `id` |

### Google-Unternehmensprofil lesen

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `google_profil` | Das Profil live von Google: Name, Beschreibung, Telefon, Website, Kategorien, Adresse, Einzugsgebiet mit Orten, Öffnungszeiten je Wochentag, kommende Feiertage, weitere Zeiten (Lieferung, Abholung …) samt den möglichen Arten, Eröffnungsdatum, Status, Bewertungslink und Maps-Link. Guter Einstieg vor jeder Änderung. | keine |
| `google_profil_check` | Punktzahl von 100, Punkte je Bereich und die offenen Punkte mit dem grössten Gewinn zuerst, je mit Ratschlag und dem Werkzeug, das ihn behebt | `neu_rechnen` |
| `google_kennzahlen` | Aufrufe, Website-Klicks, Anrufe und Routen der letzten 30 Tage mit Vergleich, dazu die Suchbegriffe, über die das Profil gefunden wurde | `suchbegriffe` |
| `google_fotos` | Fotos und Videos im Profil mit Rolle, Link und Beschreibung | keine |
| `google_merkmale` | Gesetzte und mögliche Merkmale (rollstuhlgerecht, WLAN, Kartenzahlung, Social-Media-Links …) mit Art und Werten | `nur_gesetzte` |
| `google_leistungen` | Leistungen mit Beschreibung und Preis, dazu die vordefinierten Leistungsarten der Kategorien | keine |
| `google_speisekarte` | Die Speisekarte in Googles Form, nur für Gastronomie | keine |
| `google_aktionslinks` | Knöpfe wie Termin buchen, Tisch reservieren, Bestellen oder Online-Shop | keine |
| `google_kategorien_suchen` | Sucht im festen Kategorienverzeichnis von Google | `suche`, `land` |
| `google_orte_suchen` | Sucht Gemeinden, Kantone oder Länder für das Einzugsgebiet und liefert ihre Place-ID | `suche`, `land` |
| `google_beitraege` | Geplante und veröffentlichte Google-Beiträge (Neuigkeit, Event, Angebot) mit Status und Link | `anzahl` |
| `bewertungen_automatik` | Wie publy.ch Bewertungen automatisch beantwortet, mit den letzten automatischen Antworten | keine |

## Entwerfen

Nichts davon wird öffentlich.

| Werkzeug | Was es tut | Eingaben | Credits |
|---|---|---|---|
| `beitragstext_vorschlagen` | Social-Media-Text in der Stimme des Betriebs, mit seinem Betriebswissen, optional zu einem Galeriebild | `thema`, `kanaele`, `laenge`, `hashtags`, `bild_id` | 0.1 |
| `antwort_vorschlagen` | Bis zu drei Antworten auf eine Bewertung oder einen Kommentar. Die erste Fassung liegt danach als Entwurf in der Inbox, gesendet wird nichts. | `quelle`, `id`, `anzahl` | 0.1 |
| `beitrag_entwurf_anlegen` | Beitrag mit Text und Bildern oder einem Video als Entwurf im Kalender. Der Betrieb plant ihn selbst ein. | `text`, `kanaele`, `bild_ids`, `video_id`, `youtube_titel`, `youtube_format`, `termin` | keine |
| `google_beitrag_entwurf` | Google-Beitrag (Neuigkeit, Event oder Angebot) als Entwurf im Kalender | wie `google_beitrag_planen`, `termin` freiwillig | keine |
| `blog_nachbessern` | Titel, Meta-Beschreibung und einzelne Textstellen eines Blogentwurfs ändern | `id`, `titel`, `meta_beschreibung`, `ersetzen` | keine |
| `blog_zurueckweisen` | Blogentwurf mit einer Anmerkung zurückweisen. Der nächste Schreiblauf berücksichtigt sie. | `id`, `anmerkung` | keine |
| `betriebsangabe_vorschlagen` | Eine Angabe für das Betriebswissen vorschlagen. Sie gilt erst, wenn der Betrieb sie bestätigt. | `gruppe`, `schluessel`, `titel`, `wert`, `preis` | keine |
| `fotos_hochladen` | Öffnet im Chat ein Upload-Fenster für bis zu 10 Fotos (JPEG, PNG, WebP, vom Telefon auch HEIC). Die `bild_ids` kommen danach als Nachricht zurück. | `hinweis`, `anzahl` | keine |
| `bild_hochladen` | Legt ein fertiges Bild in die Galerie, per Link, Base64 oder `upload_id` | `url`, `daten_base64`, `upload_id`, `beschreibung` | keine |
| `bild_upload_link` | Signierte Adresse für einen HTTP-PUT, zwei Stunden gültig, für grosse oder lokale Dateien | `typ` | keine |
| `video_upload_link` | Signierte Adresse für ein fertiges Video (MP4 oder MOV, bis 190 MB), zwei Stunden gültig | `typ` | keine |
| `video_hochladen` | Prüft das Video an den ersten Bytes und gibt eine `video_id` zurück, die die Planungswerkzeuge statt `bild_ids` annehmen | `url`, `upload_id` | keine |
| `ki_frage_hinzufuegen` | Nimmt eine eigene Frage in die Messung der KI-Sichtbarkeit auf, mit denselben Regeln wie im Tool (höchstens 150 aktive und 30 eigene Fragen) | `frage` | keine |
| `ki_frage_entfernen` | Nimmt eine Frage aus der Messung. Sie wird archiviert, nicht gelöscht. | `id` | keine |

## Veröffentlichen

Diese Werkzeuge stellen etwas öffentlich oder ändern es. Der Assistent zeigt vorher den genauen Inhalt und wartet auf ein ausdrückliches Ja.

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `beitrag_planen` | Plant einen Beitrag mit Text und Bildern oder einem Video auf einen oder mehrere Kanäle, mindestens fünf Minuten im Voraus. YouTube nimmt nur Video. | `text`, `kanaele`, `bild_ids`, `video_id`, `youtube_titel`, `youtube_format`, `termin` |
| `beitraege_monat_planen` | Plant bis zu 31 Beiträge auf einmal, davon höchstens drei mit Video. Ist einer fehlerhaft, wird keiner geplant. | `beitraege` |
| `beitrag_verschieben` | Gibt einem geplanten Beitrag oder Entwurf einen neuen Termin. Das Ergebnis nennt den alten. | `id`, `termin` |
| `beitrag_aendern` | Ersetzt Text oder Medien eines geplanten Beitrags. Das Ergebnis nennt, was vorher galt. | `id`, `text`, `bild_ids`, `video_id` |
| `beitrag_loeschen` | Löscht einen geplanten, entworfenen oder fehlgeschlagenen Beitrag. Bereits veröffentlichte Beiträge bleiben. | `id` |
| `blog_schlagzahl_setzen` | Wie viele Blogbeiträge im Monat erscheinen: 2, 4, 8, 16, 20 oder 30 | `beitraege_pro_monat` |
| `blog_freigabe_einstellen` | Ob jeder Blogbeitrag vor dem Erscheinen freigegeben werden muss (manuell) oder nach bestandener Prüfung von selbst erscheint (automatisch) | `freigabe` |
| `antwort_senden` | Sendet eine Antwort öffentlich unter eine Google-Bewertung oder einen Kommentar | `quelle`, `id`, `text` |
| `blog_freigeben` | Gibt einen Blogentwurf frei. Er erscheint am geplanten Termin auf dem Blog des Betriebs. | `id` |

### Google-Unternehmensprofil ändern

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `google_profil_aendern` | Beschreibung (bis 750 Zeichen), Telefon, Website, Haupt- und weitere Kategorien, Status (vorübergehend geschlossen oder offen), Eröffnungsdatum, Einzugsgebiet (bis 20 Orte, als Name oder Place-ID). Name und Adresse nur mit `neupruefung_ok`, weil Google danach neu prüft. Mit `nur_pruefen` prüft Google, ohne zu speichern. | `beschreibung`, `telefon`, `weitere_telefone`, `website`, `hauptkategorie`, `weitere_kategorien`, `status`, `eroeffnungsdatum`, `einzugsgebiet`, `name`, `adresse`, `neupruefung_ok`, `nur_pruefen` |
| `google_oeffnungszeiten_setzen` | Öffnungszeiten je Wochentag in einfacher Schreibweise (`"08:00-12:00, 13:30-18:00"`, `"geschlossen"`, über Mitternacht, `"24h"`), Feiertage und Betriebsferien, weitere Zeiten je Art (Lieferung, Abholung, Happy Hour …). Nur Genanntes ändert sich. | `woche`, `sonderzeiten`, `sonderzeiten_entfernen`, `weitere_zeiten`, `weitere_zeiten_entfernen`, `nur_pruefen` |
| `google_foto_hinzufuegen` | Legt ein Galeriebild mit Rolle ins Profil (Titelbild, Logo, aussen, innen, Team, Produkt …) | `bild_id`, `rolle`, `beschreibung` |
| `google_foto_entfernen` | Entfernt ein Foto aus dem Profil. Das Bild in der Galerie bleibt. | `id` |
| `google_merkmale_setzen` | Setzt oder entfernt Merkmale | `setzen`, `entfernen` |
| `google_leistungen_setzen` | Leistungen hinzufügen, entfernen oder die ganze Liste ersetzen, mit Beschreibung und Preis | `modus`, `leistungen` |
| `google_speisekarte_setzen` | Ersetzt die ganze Speisekarte | `speisekarten` |
| `google_aktionslink_setzen` | Legt einen Knopf an oder ändert ihn | `id`, `art`, `url`, `bevorzugt` |
| `google_aktionslink_entfernen` | Entfernt einen Knopf | `id` |
| `google_beitrag_planen` | Plant einen Google-Beitrag: Neuigkeit, Event oder Angebot, optional mit Bild und Knopf | `typ`, `text`, `bild_id`, `knopf`, `knopf_url`, `titel`, `beginn`, `ende`, `gutschein`, `einloese_url`, `bedingungen`, `termin` |
| `google_beitrag_loeschen` | Löscht einen Beitrag, der nur im Google-Profil läuft | `id` |
| `bewertungsantwort_aendern` | Ersetzt die bestehende Antwort unter einer Google-Bewertung | `id`, `text` |
| `bewertungsantwort_loeschen` | Nimmt die Antwort unter einer Google-Bewertung zurück. Die Bewertung selbst bleibt. | `id` |
| `bewertungen_automatik_einstellen` | Schaltet die automatische Antwort auf Bewertungen ein oder aus und stellt sie ein: ab wie vielen Sternen, auch reine Sternwertungen, Tonalität, Zusatzvorgaben, Ortsbegriffe | `eingeschaltet`, `ab_sternen`, `auch_ohne_text`, `tonalitaet`, `zusatzvorgaben`, `ortsbegriffe` |

Kanäle für `kanaele`: `instagram`, `facebook`, `linkedin`, `twitter`, `tiktok`, `youtube`, `pinterest`, `threads`. Instagram, TikTok, YouTube und Pinterest brauchen mindestens ein Bild. Google-Beiträge laufen über die eigenen Werkzeuge `google_beitrag_*`.

### Was beim Google-Profil bewusst fehlt

- Bewertungen löschen: Das kann nur Google, auf Meldung.
- Fragen und Antworten: Google hat sie am 3. November 2025 abgeschafft.
- Profil verbinden, Standort wählen, Verifizierung: nur in der App.
- Geschäftstyp wechseln (Ladenlokal oder nur beim Kunden) und «dauerhaft geschlossen»: Beides ändert, ob und wie das Profil erscheint, und lässt sich bei Google kaum rückgängig machen. Das macht der Betrieb bei Google selbst.
- Videos ins Profil laden: Über diesen Weg nimmt Google nur Fotos an.

## Ressource (MCP Apps)

| URI | Typ | Zweck |
|---|---|---|
| `ui://publy/fotos-hochladen` | `text/html;profile=mcp-app` | Upload-Fenster für `fotos_hochladen`. In Clients ohne MCP Apps (zum Beispiel ChatGPT) gibt es einen Text-Rückfall über `bild_hochladen` und `bild_upload_link`. |

## Typische Abläufe

**Was ist heute zu tun?**

1. `lage_heute`
2. `bewertungen_auflisten` mit `nur_offen`, dann `antwort_vorschlagen`
3. Der Betrieb liest die Antwort und sagt Ja, dann `antwort_senden`
4. `fotos_hochladen`, danach `beitragstext_vorschlagen` mit `bild_id`, dann `beitrag_planen`

**Den Plan der Woche anpassen**

1. `beitraege_geplant` mit `von` und `bis`: was steht an, mit welcher id?
2. `beitrag_verschieben` für einen neuen Termin, `beitrag_aendern` für einen anderen Text oder ein anderes Bild, `beitrag_loeschen`, wenn er nicht mehr raus soll. Jedes Ergebnis nennt, was vorher galt.

**Ein Video als Reel, auf TikTok und YouTube**

1. `video_upload_link`, die Datei per HTTP PUT hochladen, dann `video_hochladen` mit der `upload_id` (oder direkt mit einer `url`)
2. `beitrag_planen` mit der `video_id`, für YouTube mit `youtube_titel` und `youtube_format` (`short` oder `video`)

**KI-Sichtbarkeit nachschärfen**

1. `ki_sichtbarkeit` und `ki_fragen` mit `nur_luecken`: bei welchen Fragen fehlt der Betrieb?
2. `ki_frage_hinzufuegen` für eine Frage, die echte Kunden stellen, `ki_frage_entfernen` für eine, die nicht mehr passt
3. `blog_schlagzahl_setzen`, wenn mehr Beiträge die Lücken schliessen sollen

**Google-Profil in Ordnung bringen**

1. `google_profil_check` mit `neu_rechnen`: Was fehlt, und mit welchem Werkzeug geht es?
2. `google_profil`: den Stand lesen, bevor etwas geändert wird
3. Ändern, zuerst mit `nur_pruefen`, dann nach dem Ja des Betriebs echt: etwa `google_profil_aendern` (Beschreibung, Eröffnungsdatum, Einzugsgebiet), `google_oeffnungszeiten_setzen` (Feiertage), `google_leistungen_setzen`, `google_merkmale_setzen`
4. `fotos_hochladen`, dann `google_foto_hinzufuegen` mit passender Rolle
5. `google_beitrag_planen` für eine Neuigkeit oder ein Angebot
