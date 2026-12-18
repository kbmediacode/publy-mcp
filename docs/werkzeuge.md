# Werkzeuge

113 Werkzeuge in drei Rechtestufen: 40 zum Lesen, 35 zum Entwerfen, 38 zum Veröffentlichen. Die genauen Namen, Beschreibungen, Eingabeschemata und Annotationen, wie der Server sie bei `tools/list` liefert, stehen in [tools.json](../tools.json). Die Datei wird aus dem Code des Servers erzeugt. Dieselbe Liste mit Anleitung steht unter [publy.ch/docs/mcp/werkzeuge/](https://publy.ch/docs/mcp/werkzeuge/).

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
| `galerie_suchen` | Bilder und Designs aus der Galerie, optional nach einem Wort. Ein Karussell kommt immer ganz, seine Blätter stehen zusammen und in ihrer Reihenfolge (`karussell.blatt`, Blatt 1 ist das Deckblatt). `karussells` nennt je Karussell die `bild_ids` in der Reihenfolge zum Planen | `suche`, `anzahl` |
| `betriebswissen` | Bestätigte Angaben des Betriebs: Firma, Standort, Angebote mit Preisen, Rechtliches, was nie behauptet werden darf | keine |
| `ki_sichtbarkeit` | Wie oft ChatGPT, Perplexity, Gemini und Claude den Betrieb nennen, bei welchen Fragen er fehlt und wer statt ihm genannt wird. Ist die KI-Sichtbarkeit nicht eingerichtet, kommt das Ergebnis des einmaligen Vorchecks aus dem Audit mit (`audit`), falls es eines gibt | keine |
| `ki_fragen` | Die gemessenen Fragen mit Id, Status, Kategorie, Priorität und ob der Betrieb in den letzten 35 Tagen genannt wurde | `status`, `nur_luecken`, `kategorie`, `suche`, `anzahl` |
| `freigaben_offen` | Alles, was auf ein Ja wartet: Blogentwürfe und gespeicherte Antwortentwürfe | keine |
| `blog_entwurf_lesen` | Voller Text eines Blogbeitrags (Markdown) mit Titel, Meta-Beschreibung, Termin und Status | `id` |

### QR-Codes, Formulare, Antworten, Marke, Vor Ort und Blog lesen

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `qr_codes_auflisten` | Die gezählten QR-Codes des Betriebs (Studio, QR-Codes), der dringendste zuerst: Name, Ziel, Kurzlink, Scans gesamt und in den letzten 30 Tagen und das Zustandswort (Nie gescannt, Eingeschlafen, Rückläufig, Neu, Aktiv) mit Erklärung. | keine |
| `qr_code_scans` | Die Scans je Tag (Zürcher Kalendertage) für einen QR-Code oder, ohne id, für alle Codes zusammen, mit Summe und bestem Tag. | `id`, `tage` |
| `formulare_auflisten` | Die Formulare des Betriebs (Studio, Formulare) mit Id, Status (online oder entwurf), öffentlicher Adresse auf gopubly.ch, Zahl der Eingänge und ungelesenen, letztem Eingang und Zahl der Felder, dazu die sechs Vorlagen für formular_anlegen. Formulare gehören zu Local und publy Premium. | keine |
| `formular_lesen` | Ein Formular vollständig: Texte, Schritte mit Feldern (in der Form, die formular_aufbau_setzen nimmt), Regeln des Reiters Logik, Benachrichtigung, Weiterleitung, Status und Adresse. | `id` |
| `antwort_vorgaben` | Die Bausteine (feste Sätze, die der Betrieb im Antwortfeld mit einem Klick einsetzt) und die Abschlusszeile unter jeder Antwort, wie in publy.ch unter "Bausteine und Abschlusszeile". | keine |
| `bewertungs_widget` | Das Bewertungs-Widget für die eigene Website, wie im Reiter Widget unter Bewertungen: ein oder aus, ab wie vielen Sternen, wie viele Bewertungen es zeigt, die ganze Gestaltung (Layout, Farben, Schrift, Ecken, Inhalt), die öffentliche Adresse und beide Einbaucodes (mit Script oder als reiner iframe). | keine |
| `bewertungslink` | Der Link, über den Kunden direkt eine Google-Bewertung schreiben, wie unter Bewertungen, "Mehr Bewertungen bekommen": für Mails, Rechnungen, Plakate oder einen QR-Code. | keine |
| `betriebsangaben_auflisten` | Das ganze Betriebswissen mit Ids, wie unter Marke, Betrieb in publy.ch: Vorschläge aus Website, Google und PDFs (Prüfliste), bestätigte Angaben (auch interne) und auf Wunsch verworfene, je mit Quelle, Fundstelle und bei Änderungsvorschlägen dem bisherigen Wert. | `status`, `gruppe`, `anzahl` |
| `marke` | Die Gestaltung der Marke wie unter Marke, Gestaltung in publy.ch: Name, Kurzbeschreibung, Website, Farben, Schriften, Eckenradius, Logo und Icon (mit allen hinterlegten zur Auswahl), Medien-Galerie und Produktfotos. | keine |
| `baustellen_auflisten` | Die Baustellen aus Vor Ort, je mit Id, Name, Adresse, Chip (die Strasse) und Ort. | keine |
| `blog_einstellungen` | Der Reiter Einstellungen der KI-Sichtbarkeit: ob der Blog läuft, Schlagzahl, Freigabe, wo die Beiträge erscheinen (Ziel, Adresse, verbundenes System ohne Zugangsdaten) und das Aussehen des Blogs (Erscheinungsbild, Titel, Farben, Form, Logo, Autor, Impressum, Bilder und Bildordner). | keine |

### Website lesen

Die Websites, die publy.ch für den Betrieb hostet (Konto, Hosting, ab Local). Zwei je Arbeitsbereich: `website: mit_blog` ist die Hauptseite, auf Wunsch mit dem Blog unter /blog (Vorgabe), `website: ohne_blog` eine zweite Website, einfach gehostet, nie ein Blog. Jedes Werkzeug unten nimmt diese Angabe.

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `website` | Eine der zwei Websites: Adresse, Zustand (keine Website, Entwurf, online, offline), eigene Domain mit ihrem Stand, letzte Veröffentlichung und die Dateien der veröffentlichten Fassung | `website` |
| `website_datei_lesen` | Der Text einer Datei der Website (HTML, CSS, JavaScript und andere Textdateien), ohne Pfad die Startseite | `pfad`, `website` |
| `website_domain_pruefen` | Fragt nach, ob die eigene Domain schon auf publy.ch zeigt, und nennt sonst die fehlenden DNS-Einträge, dazu `anleitung` als Text zum Weitergeben an den Domain-Anbieter. Fehlt beim Hosting die zweite Form der Domain (mit oder ohne www), wird sie dabei als Weiterleitung nachgeholt | `website` |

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
| `bewertungen_automatik` | Wie publy.ch Bewertungen automatisch beantwortet, ob die Antworten als automatisch gekennzeichnet sind, mit den letzten automatischen Antworten | keine |

## Entwerfen

Nichts davon wird öffentlich.

| Werkzeug | Was es tut | Eingaben | Credits |
|---|---|---|---|
| `beitragstext_vorschlagen` | Social-Media-Text in der Stimme des Betriebs, mit seinem Betriebswissen, optional zu einem Galeriebild | `thema`, `kanaele`, `laenge`, `hashtags`, `bild_id` | 0.1 |
| `antwort_vorschlagen` | Bis zu drei Antworten auf eine Bewertung oder einen Kommentar. Die erste Fassung liegt danach als Entwurf in der Inbox, gesendet wird nichts. | `quelle`, `id`, `anzahl` | 0.1 |
| `beitrag_entwurf_anlegen` | Beitrag mit Text und Bildern oder einem Video als Entwurf im Kalender. Der Betrieb plant ihn selbst ein. | `text`, `kanaele`, `bild_ids`, `video_id`, `youtube_titel`, `youtube_format`, `termin` | keine |
| `google_beitrag_entwurf` | Google-Beitrag (Neuigkeit, Event oder Angebot) als Entwurf im Kalender | wie `google_beitrag_planen`, `termin` freiwillig | keine |
| `blog_nachbessern` | Titel, Meta-Beschreibung und einzelne Textstellen eines Blogentwurfs ändern. War er schon freigegeben, wird er wieder Entwurf und braucht eine neue Freigabe. | `id`, `titel`, `meta_beschreibung`, `ersetzen` | keine |
| `blog_zurueckweisen` | Blogentwurf mit einer Anmerkung zurückweisen. Der nächste Schreiblauf berücksichtigt sie. | `id`, `anmerkung` | keine |
| `betriebsangabe_vorschlagen` | Eine Angabe für das Betriebswissen vorschlagen. Sie gilt erst, wenn der Betrieb sie bestätigt. | `gruppe`, `schluessel`, `titel`, `wert`, `preis` | keine |
| `fotos_hochladen` | Öffnet im Chat ein Upload-Fenster für bis zu 10 Fotos (JPEG, PNG, WebP, vom Telefon auch HEIC). Die Fotos stehen nach Dateiname und tragen ihre Nummer. Die `bild_ids` kommen danach in dieser Reihenfolge als Nachricht zurück. | `hinweis`, `anzahl` | keine |
| `bild_hochladen` | Legt ein fertiges Bild in die Galerie, per Link, Base64 oder `upload_id`. Ein Karussellblatt bekommt `karussell` (derselbe Name für alle Blätter) und `blatt` (1 ist das Deckblatt), dann steht das Karussell in der Galerie zusammen und in seiner Reihenfolge | `url`, `daten_base64`, `upload_id`, `beschreibung`, `karussell`, `blatt` | keine |
| `bild_upload_link` | Signierte Adresse für einen HTTP-PUT, zwei Stunden gültig, für grosse oder lokale Dateien | `typ` | keine |
| `video_upload_link` | Signierte Adresse für ein fertiges Video (MP4 oder MOV, bis 190 MB), zwei Stunden gültig | `typ` | keine |
| `video_hochladen` | Prüft das Video an den ersten Bytes und gibt eine `video_id` zurück, die die Planungswerkzeuge statt `bild_ids` annehmen | `url`, `upload_id` | keine |
| `ki_frage_hinzufuegen` | Nimmt eine eigene Frage in die Messung der KI-Sichtbarkeit auf, mit denselben Regeln wie im Tool (höchstens 150 aktive und 30 eigene Fragen) | `frage` | keine |
| `ki_frage_entfernen` | Nimmt eine Frage aus der Messung. Sie wird archiviert, nicht gelöscht. | `id` | keine |

### QR-Codes, Formulare, Antworten, Marke, Vor Ort und Blog entwerfen

| Werkzeug | Was es tut | Eingaben | Credits |
|---|---|---|---|
| `qr_code_anlegen` | Legt einen gezählten QR-Code an, wie der Schalter "Scans zählen" in publy.ch. | `ziel`, `name` |  |
| `formular_anlegen` | Legt ein Formular als Entwurf an, aus einer Vorlage und auf Wunsch gleich mit eigenen Texten oder eigenem Aufbau (schritte ersetzt die Schritte der Vorlage). | `vorlage`, `titel`, `ueberschrift`, `unterzeile`, `kennzeichen`, `knopf_absenden`, `knopf_weiter`, `knopf_zurueck`, `danke_titel`, `danke_text`, `datenschutz_hinweis`, `zusagen`, `schritte` |  |
| `formular_texte_aendern` | Ändert Titel, Ueberschrift, Unterzeile, Knöpfe, Dankestext, Datenschutzhinweis und Zusagen eines Formulars. | `id`, `titel`, `ueberschrift`, `unterzeile`, `kennzeichen`, `knopf_absenden`, `knopf_weiter`, `knopf_zurueck`, `danke_titel`, `danke_text`, `datenschutz_hinweis`, `zusagen` |  |
| `formular_aufbau_setzen` | Ersetzt die Schritte und Felder eines Formulars durch die übergebene Liste. | `id`, `schritte` |  |
| `formular_eingang_gelesen` | Markiert einen Eingang eines Formulars als gelesen oder wieder als ungelesen, wie in publy.ch unter Formulare, Eingänge. | `id`, `gelesen` |  |
| `baustein_anlegen` | Legt einen Baustein an (höchstens 8, je 500 Zeichen). | `text`, `gilt` |  |
| `baustein_aendern` | Ändert den Text oder den Geltungsbereich (bewertung, kommentar, beides) eines Bausteins. | `nummer`, `text`, `gilt`, `bisher` |  |
| `baustein_loeschen` | Entfernt einen Baustein. | `nummer`, `bisher` |  |
| `abschlusszeile_setzen` | Setzt die Zeile unter jeder Antwort auf Bewertungen und Kommentare, etwa "Ihr Team der Schreinerei Muster" (eine Zeile, höchstens 120 Zeichen). | `abschlusszeile` |  |
| `betriebsangabe_uebernehmen` | Übernimmt Vorschläge ins Betriebswissen, wie "Übernehmen" in der Prüfliste von publy.ch; mehrere Ids wie "Alle übernehmen". | `ids` |  |
| `betriebsangabe_aendern` | Ändert Wert, Titel, Preis, Enddatum oder Sichtbarkeit einer Angabe im Betriebswissen, wie "Ändern" in publy.ch. | `id`, `wert`, `titel`, `preis`, `gueltig_bis`, `intern`, `uebernehmen` |  |
| `betriebsangabe_verwerfen` | Verwirft Vorschläge oder nimmt bestätigte Angaben aus dem Betriebswissen, wie "Verwerfen" und "Entfernen" in publy.ch. | `ids` |  |
| `schreibweise_setzen` | Wie publy.ch für den Betrieb schreibt, wie der Fragebogen Schreibweise unter Marke, Betrieb: Anrede, Ton und Sprache gelten für jeden Text, Länge, Einstieg, Titel, Fachbegriffe, Beispiele, Abschluss und Richtlinien nur für den Blog. | `anrede`, `ton`, `sprache`, `laenge`, `einstieg`, `titel`, `fachbegriffe`, `beispiele`, `abschluss`, `richtlinien` |  |
| `betrieb_neu_lesen` | Liest die Website (bis zu zehn Seiten, mit Impressum) und, wenn verbunden, das Google-Profil neu und legt daraus Vorschläge für das Betriebswissen an, wie "Website und Google neu lesen" in publy.ch. | `website` |  |
| `marke_aendern` | Ändert Name, Kurzbeschreibung, Farben (Hex wie #09333F), Schriften und Eckenradius der Marke, wie das Board unter Marke, Gestaltung. | `name`, `kurzbeschreibung`, `farben`, `schrift_titel`, `schrift_text`, `eckenradius` |  |
| `marke_bild_setzen` | Setzt Logo oder Icon der Marke oder legt ein Bild in die Medien-Galerie oder zu den Produktfotos, wie unter Marke, Gestaltung. | `art`, `bild_id`, `nummer` |  |
| `marke_bild_entfernen` | Entfernt ein Logo, Icon, Bild der Medien-Galerie oder Produktfoto aus der Marke, wie das X unter Marke, Gestaltung. | `art`, `nummer` |  |
| `baustelle_anlegen` | Legt eine Baustelle für Vor Ort an: Name (Schlagzeile des Deckblatts, höchstens 80 Zeichen) und Adresse (Unterzeile, höchstens 120 Zeichen, etwa "Sonnenweg 12, 6212 St. | `name`, `adresse` |  |
| `baustelle_aendern` | Ändert Name oder Adresse einer Baustelle aus Vor Ort. | `id`, `name`, `adresse` |  |
| `baustelle_loeschen` | Löscht eine Baustelle aus Vor Ort. | `id` |  |
| `vor_ort_text_vorschlagen` | Schreibt aus 1 bis 6 Fotos einer fertigen Arbeit und ein paar Stichworten einen Vor-Ort-Beitrag, wie Studio, Vor Ort in publy.ch: einen Kerntext, eine Fassung je Kanal, die Hashtags für den ersten Kommentar, das Leitfoto und Alt-Texte. | `bild_ids`, `stichworte`, `baustelle_id`, `ort`, `kanaele` | 0.1 |

## Veröffentlichen

Diese Werkzeuge stellen etwas öffentlich oder ändern es. Der Assistent zeigt vorher den genauen Inhalt und wartet auf ein ausdrückliches Ja.

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `beitrag_planen` | Plant einen Beitrag mit Text und Bildern oder einem Video auf einen oder mehrere Kanäle, mindestens fünf Minuten im Voraus. YouTube nimmt nur Video. Die Reihenfolge von `bild_ids` ist die Reihenfolge im Karussell. | `text`, `kanaele`, `bild_ids`, `video_id`, `youtube_titel`, `youtube_format`, `termin` |
| `beitraege_monat_planen` | Plant bis zu 31 Beiträge auf einmal, davon höchstens drei mit Video. Ist einer fehlerhaft, wird keiner geplant. | `beitraege` |
| `beitrag_verschieben` | Gibt einem geplanten Beitrag oder Entwurf einen neuen Termin. Das Ergebnis nennt den alten. | `id`, `termin` |
| `beitrag_aendern` | Ersetzt Text oder Medien eines geplanten Beitrags. Das Ergebnis nennt, was vorher galt. | `id`, `text`, `bild_ids`, `video_id` |
| `beitrag_loeschen` | Löscht einen geplanten, entworfenen oder fehlgeschlagenen Beitrag. Bereits veröffentlichte Beiträge bleiben. | `id` |
| `blog_schlagzahl_setzen` | Wie viele Blogbeiträge im Monat erscheinen: 2, 4, 8, 16, 20 oder 30 | `beitraege_pro_monat` |
| `blog_freigabe_einstellen` | Ob jeder Blogbeitrag vor dem Erscheinen freigegeben werden muss (manuell) oder nach bestandener Prüfung von selbst erscheint (automatisch) | `freigabe` |
| `antwort_senden` | Sendet eine Antwort öffentlich unter eine Google-Bewertung oder einen Kommentar | `quelle`, `id`, `text` |
| `blog_freigeben` | Gibt einen Blogentwurf frei. Er erscheint am geplanten Termin auf dem Blog des Betriebs. | `id` |

### QR-Codes, Formulare, Widget und Blog veröffentlichen

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `qr_code_ziel_aendern` | Hängt das Ziel eines gezählten QR-Codes um, wie "Ziel umhängen" in publy.ch: der nächste Scan des gedruckten Codes landet am neuen Ziel. | `id`, `ziel`, `name` |
| `qr_code_loeschen` | Gibt einen gezählten QR-Code auf und macht seinen Platz frei, wie "Aufgeben" in publy.ch. | `id`, `trotz_scans` |
| `formular_einstellungen_setzen` | Die Einstellungen aus dem Reiter Teilen: Adresse auf gopubly.ch (adresse_kurz, ändern bricht schon verteilte Links), wohin Eingänge gemeldet werden (leer: an den Inhaber), ob sofort oder als Übersicht am Abend, Weiterleitung auf eine eigene Dankeseite und die eigene Datenschutzerklärung (beide nur https, leer entfernt sie). | `id`, `adresse_kurz`, `benachrichtigung_email`, `sofort_melden`, `weiterleitung_url`, `datenschutz_url` |
| `formular_veroeffentlichen` | Stellt ein Formular online: es ist danach unter seiner Adresse auf gopubly.ch für jeden erreichbar und nimmt Eingänge an. | `id` |
| `formular_zurueckziehen` | Nimmt ein Formular offline: unter seiner Adresse ist es nicht mehr erreichbar und nimmt keine Eingänge mehr an. | `id` |
| `formular_loeschen` | Löscht ein Formular endgültig, samt allen Eingängen (sie hängen am Formular und lassen sich nicht wiederherstellen). | `id`, `eintraege_loeschen_ok` |
| `formular_eingang_loeschen` | Löscht einen Eingang eines Formulars endgültig, etwa auf Wunsch der Person, die ihn geschickt hat. | `id` |
| `bewertungs_widget_einstellen` | Stellt das Bewertungs-Widget ein, wie der Reiter Widget in publy.ch. | `eingeschaltet`, `ab_sternen`, `layout`, `ausgangslage`, `farben`, `schrift`, `ecken`, `kante`, `schatten`, `abstand`, `anzahl`, `textlaenge`, `ueberschrift`, `kopf`, `profilbild`, `datum`, `google_zeichen`, `antwort_inhaber`, `knopf_bewerten` |
| `blog_betrieb_einstellen` | Lässt die KI-Sichtbarkeit laufen (tägliche Messung, Plan, Schreiben und Veröffentlichen der Blogbeiträge) oder hält sie an, wie der Schalter in den Einstellungen. | `betrieb` |
| `blog_ziel_einstellen` | Wo die Blogbeiträge erscheinen, wie "Ziel der Beiträge" in den Einstellungen: subdomain (der Blog, den publy.ch ausliefert), verbindung (das schon verbundene System des Betriebs, etwa WordPress, Shopify oder ein Repo; die Verbindung bleibt beim Wechsel bestehen) oder website (der Blog unter /blog auf der Website, die publy.ch hostet; braucht eine veröffentlichte Website mit eigener Domain). | `ziel`, `modus` |
| `blog_aussehen_aendern` | Ändert das Aussehen des Blogs wie der Kasten Aussehen in den Einstellungen der KI-Sichtbarkeit: Erscheinungsbild (website: Farben und Schrift der eigenen Website, publy: schlicht), Titel, Untertitel, Link zur Website, Farben (Hex), Übersicht, Ecken, Logo und Symbol (bild_id aus der Galerie, marke für das Logo der Marke, leer entfernt), Autor, Impressum- und Datenschutz-Adresse, Bilder an oder aus, Bildquelle (erzeugen oder eigene), Bildstil und der eigene Bildordner. | `erscheinungsbild`, `titel`, `untertitel`, `link_zur_website`, `farben`, `uebersicht`, `ecken`, `logo`, `symbol`, `autor_name`, `autor_rolle`, `impressum`, `datenschutz`, `bilder_an`, `bildquelle`, `bildstil`, `bilder_ordner_hinzufuegen`, `bilder_ordner_entfernen` |

### Website veröffentlichen

| Werkzeug | Was es tut | Eingaben |
|---|---|---|
| `website_hochladen` | Lädt Dateien auf die Website und veröffentlicht sie sofort. Je Datei Text (`inhalt`), eine https-Adresse (`url`) oder ein Bild aus der Galerie (`bild_id`). `ersetzen` macht aus den Dateien die ganze Website, `ergaenzen` baut auf der veröffentlichten Fassung auf und kann Pfade entfernen. Höchstens 50 Dateien je Aufruf | `dateien`, `modus`, `entfernen`, `website` |
| `website_status_setzen` | Schaltet die Website online oder offline. Offline bleiben Dateien und Domain erhalten | `status`, `website` |
| `website_domain_verbinden` | Hängt die eigene Domain an und liefert die DNS-Einträge für den Domain-Anbieter. Die zweite Form der Domain kommt mit und leitet auf die eingetragene weiter: zu kastenwerk.ch www.kastenwerk.ch (CNAME), zu www.kastenwerk.ch kastenwerk.ch (A-Eintrag), beide stehen in denselben Einträgen. `anleitung` ist derselbe Text wie "Anleitung kopieren" im Tool. Bis sie wirken, bleibt die Website unter gopubly.ch erreichbar | `domain`, `uebernehmen`, `website` |
| `website_domain_entfernen` | Löst die eigene Domain. Die Website steht danach nur noch unter gopubly.ch | `website` |

Unter gopubly.ch erscheint eine Website nicht bei Google. Dafür braucht sie die eigene Domain.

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
| `bewertungen_automatik_einstellen` | Schaltet die automatische Antwort auf Bewertungen ein oder aus und stellt sie ein: ab wie vielen Sternen, auch reine Sternwertungen, Tonalität, Zusatzvorgaben, Ortsbegriffe, und ob unter jeder Antwort „Automatisch beantwortet.“ steht (Vorgabe an) | `eingeschaltet`, `ab_sternen`, `auch_ohne_text`, `tonalitaet`, `zusatzvorgaben`, `ortsbegriffe`, `als_automatisch_kennzeichnen` |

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

**Ein Karussell aus der Galerie planen**

1. Neue Blätter mit `bild_hochladen` und `karussell` plus `blatt` ablegen, dann steht das Karussell in der Galerie zusammen. `galerie_suchen` zeigt es ganz und in seiner Reihenfolge
2. `beitrag_planen` mit `bild_ids` genau aus `karussells[].bild_ids`, nicht umstellen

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
