# Änderungen

## 1.5.0 (2026-11-30)

- Nachtrag am 2026-12-18, ohne neue Werkzeuge: zwei Websites je Arbeitsbereich. Alle sieben Website-Werkzeuge nehmen `website`: `mit_blog` (Vorgabe) ist die Hauptseite, auf der auf Wunsch der Blog unter /blog läuft, `ohne_blog` eine zweite Website, einfach gehostet, nie ein Blog. `website_hochladen` mit `website: ohne_blog` legt sie beim ersten Mal an. `website` meldet zusätzlich den Zustand der anderen (`andere_website`). Jede der zwei braucht ihre eigene Domain
- Nachtrag am 2026-12-18, ohne neue Werkzeuge: `blog_ziel_einstellen` nimmt `ziel: website` und legt den Blog unter /blog auf die Website, die publy.ch für den Betrieb hostet, wie "Website mit Blog" im Tool unter Konto, Hosting. Die Website muss veröffentlicht sein und eine eigene Domain haben (`website_hochladen`, `website_domain_verbinden`); bisherige Beiträge ziehen mit. `blog_einstellungen` meldet diesen Fall als `erscheint_auf: website_bei_publy`
- Nachtrag am 2026-12-15, ohne neue Werkzeuge: Karussells behalten ihre Reihenfolge. `galerie_suchen` liefert ein Karussell immer ganz, seine Blätter zusammen und aufsteigend (`karussell` mit `gruppe`, `blatt`, `von`), dazu `karussells` mit den `bild_ids` in der Reihenfolge zum Planen. Vorher stand ein Karussell dort neueste zuerst und damit verkehrt herum, ohne Angabe, dass die Bilder zusammengehören. Das Upload-Fenster von `fotos_hochladen` ordnet die Fotos nach Dateiname (Zahlen als Zahlen) und zeigt ihre Nummer; in dieser Reihenfolge kommen die `bild_ids` zurück. `bild_ids` in `beitrag_planen`, `beitraege_monat_planen`, `beitrag_entwurf_anlegen` und `beitrag_aendern` beschreibt die Reihenfolge im Beitrag. `bild_hochladen` nimmt `karussell` und `blatt`: so abgelegte Blätter stehen in der Galerie als ein Karussell. Und das Tool zeigt geplante Karussells in Vorschau und beim Duplizieren in der Reihenfolge, in der sie rausgehen, nicht mehr in der, in der bundle.social die Dateien gespeichert hat
- Nachtrag am 2026-12-05, ohne neue Werkzeuge: Formulare gehören jetzt zu Local und publy Premium (vorher nur publy Premium). Die Formular-Werkzeuge funktionieren damit in jedem Arbeitsbereich, der den MCP nutzen darf. `ki_sichtbarkeit` liefert in einem Arbeitsbereich ohne eingerichtete KI-Sichtbarkeit das Ergebnis des einmaligen Vorchecks aus dem Audit auf publy.ch/start als `audit` (Datum, Domain, wie oft genannt, wie viele Antworten geprüft, bei welcher KI nicht genannt)
- Nachtrag am 2026-12-03, ohne neue Werkzeuge: die Domain gilt in beiden Formen. Wer www.kastenwerk.ch verbindet, bekommt kastenwerk.ch als Weiterleitung dazu (A-Eintrag), wer kastenwerk.ch verbindet, wie bisher www.kastenwerk.ch (CNAME). `website_domain_pruefen` holt eine fehlende zweite Form beim Hosting nach. `website_domain_verbinden` und `website_domain_pruefen` liefern `anleitung`, die DNS-Einträge als Text zum Weitergeben an den Domain-Anbieter, derselbe Text wie "Anleitung kopieren" im Tool
- Nachtrag am 2026-12-01, ohne neue Werkzeuge: `website_domain_verbinden` meldet bei einer Domain ohne www die www-Adresse mit an und leitet sie auf die Hauptadresse weiter. Ihr CNAME steht in denselben DNS-Einträgen. Hängt die www-Adresse noch an einem anderen Projekt, sagt das Werkzeug es, und `uebernehmen` holt sie mit
- Sieben neue Werkzeuge, zusammen 113 (40 lesen, 35 entwerfen, 38 veröffentlichen)
- Website hosten: publy.ch hostet ab dem Plan Local eine Website je Arbeitsbereich (im Tool unter Konto, Hosting). Lesen: `website`, `website_datei_lesen`, `website_domain_pruefen`. Veröffentlichen: `website_hochladen` (Text, https-Adresse oder Galeriebild, ganze Website ersetzen oder einzelne Dateien ergänzen und entfernen), `website_status_setzen` (online oder offline), `website_domain_verbinden` (mit den DNS-Einträgen für den Domain-Anbieter), `website_domain_entfernen`
- Alle Website-Werkzeuge sind kostenlos

## 1.4.0 (2026-11-29)

- Nachtrag am selben Abend, ohne neue Werkzeuge: `bewertungen_automatik_einstellen` nimmt `als_automatisch_kennzeichnen`. Automatische Antworten auf Google-Bewertungen tragen seither die Zeile „Automatisch beantwortet.“, Vorgabe an. `bewertungen_automatik` meldet die Einstellung als `als_automatisch_gekennzeichnet`
- Nachtrag: `blog_nachbessern` nimmt bei einem schon freigegebenen Beitrag die Freigabe zurück. Er wird wieder Entwurf und muss neu freigegeben werden

- 43 neue Werkzeuge, zusammen 106 (37 lesen, 35 entwerfen, 34 veröffentlichen). Jeder Bereich, der für Kunden live ist, lässt sich jetzt über MCP bedienen
- QR-Codes: `qr_codes_auflisten`, `qr_code_scans`, `qr_code_anlegen`, `qr_code_ziel_aendern`, `qr_code_loeschen`
- Formulare: `formulare_auflisten`, `formular_lesen`, `formular_anlegen` (auch aus Vorlagen), `formular_texte_aendern`, `formular_aufbau_setzen`, `formular_einstellungen_setzen`, `formular_veroeffentlichen`, `formular_zurueckziehen`, `formular_loeschen`, `formular_eingang_gelesen`, `formular_eingang_loeschen`. Formulare gehören zu publy Premium
- Antworten und Bewertungen: `antwort_vorgaben`, `baustein_anlegen`, `baustein_aendern`, `baustein_loeschen`, `abschlusszeile_setzen`, `bewertungs_widget`, `bewertungs_widget_einstellen`, `bewertungslink`
- Marke und Betriebswissen: `marke`, `marke_aendern`, `marke_bild_setzen`, `marke_bild_entfernen`, `betriebsangaben_auflisten`, `betriebsangabe_uebernehmen`, `betriebsangabe_aendern`, `betriebsangabe_verwerfen`, `schreibweise_setzen`, `betrieb_neu_lesen`
- Vor Ort: `baustellen_auflisten`, `baustelle_anlegen`, `baustelle_aendern`, `baustelle_loeschen`, `vor_ort_text_vorschlagen` (0.1 Credit)
- Blog: `blog_einstellungen`, `blog_betrieb_einstellen`, `blog_ziel_einstellen`, `blog_aussehen_aendern`
- `tools.json` nennt je Werkzeug das Recht (`recht`)

## 1.3.0 (2026-11-29)

- Elf neue Werkzeuge, zusammen 63 (26 lesen, 14 entwerfen, 23 veröffentlichen)
- Geplante Beiträge verwalten: `beitraege_geplant` (Liste mit id), `beitrag_verschieben`, `beitrag_aendern`, `beitrag_loeschen`. Ein Beitrag eines anderen Arbeitsbereichs gilt als unbekannt, auch wenn jemand seine Kennung kennt.
- Videos: `video_upload_link` und `video_hochladen` (MP4 oder MOV, bis 190 MB). `beitrag_planen`, `beitraege_monat_planen`, `beitrag_entwurf_anlegen` und `beitrag_aendern` nehmen eine `video_id`, YouTube mit `youtube_titel` und `youtube_format`.
- KI-Sichtbarkeit steuern: `ki_fragen`, `ki_frage_hinzufuegen`, `ki_frage_entfernen`, `blog_schlagzahl_setzen`, `blog_freigabe_einstellen`
- `antwort_vorschlagen` speichert die erste Fassung jetzt als Entwurf, die Inbox füllt ihr Antwortfeld damit vor. `blog_zurueckweisen` ist freigeschaltet: der nächste Schreiblauf liest die Anmerkung.
- Anleitung auf publy.ch: [publy.ch/docs/mcp/](https://publy.ch/docs/mcp/), für Agenten als Markdown

## 1.2.0 (2026-11-27)

- Das ganze Google-Unternehmensprofil: 27 neue Werkzeuge, zusammen 52
- Lesen: `google_profil`, `google_profil_check` (mit dem Werkzeug je offenem Punkt), `google_kennzahlen` (Aufrufe, Klicks, Anrufe, Routen, Suchbegriffe), `google_fotos`, `google_merkmale`, `google_leistungen`, `google_speisekarte`, `google_aktionslinks`, `google_kategorien_suchen`, `google_orte_suchen`, `google_beitraege`, `bewertungen_automatik`
- Entwerfen: `google_beitrag_entwurf`
- Veröffentlichen: `google_profil_aendern` (auch Eröffnungsdatum und Einzugsgebiet), `google_oeffnungszeiten_setzen` (Woche, Feiertage, weitere Zeiten wie Lieferung), `google_foto_hinzufuegen`, `google_foto_entfernen`, `google_merkmale_setzen`, `google_leistungen_setzen`, `google_speisekarte_setzen`, `google_aktionslink_setzen`, `google_aktionslink_entfernen`, `google_beitrag_planen`, `google_beitrag_loeschen`, `bewertungsantwort_aendern`, `bewertungsantwort_loeschen`, `bewertungen_automatik_einstellen`
- Alle Google-Werkzeuge sind kostenlos. Änderungen lassen sich mit `nur_pruefen` von Google prüfen, ohne zu speichern
- `tools.json` wird jetzt aus dem Code des Servers erzeugt

## 1.1.2 (2026-11-23)

- publy.ch rechnet in einer Währung: Credits statt Aktionen und KI-Credits. `beitragstext_vorschlagen` und `antwort_vorschlagen` kosten je 0.1 Credit
- `arbeitsbereich` meldet die verbleibenden Credits im Monat (Felder `credits_uebrig`, `credits_im_monat`)

## 1.1.1 (2026-11-19)

- Produktüberblick [docs/was-publy-macht.md](docs/was-publy-macht.md) und englisch: Social Media als Kern, alle Bereiche inklusive QR-Codes, jeweils mit dem Hinweis, was über MCP geht
- README: Social Media zuerst, «Was dieser Zugang nicht kann» gilt ausdrücklich nur für den MCP-Zugang

## 1.1.0 (2026-11-18)

- Gemeinsame Adresse `https://auth.publy.ch/functions/v1/mcp`: den Arbeitsbereich wählt man beim Anmelden
- Die Adresse je Arbeitsbereich bleibt für mehrere Arbeitsbereiche und Zugangsschlüssel

## 1.0.0 (2026-11-18)

- Erste öffentliche Beschreibung des Servers
- 25 Werkzeuge in den Stufen Lesen, Entwerfen und Veröffentlichen
- Upload-Fenster für Fotos im Chat (MCP Apps, `ui://publy/fotos-hochladen`)
- Fertige Bilder per Link, Base64 oder Upload-Adresse in die Galerie legen
- Seit 2026-11-16 kann jedes Mitglied eines Arbeitsbereichs mit Local oder publy Premium verbinden
