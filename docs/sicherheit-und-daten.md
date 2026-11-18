# Sicherheit und Daten

## Ein Zugang, ein Arbeitsbereich

Jeder Zugang gilt für genau einen Arbeitsbereich, auch über die gemeinsame Adresse: Der Arbeitsbereich wird bei der Zustimmung gewählt und ist danach fest. Ein Assistent kann über diese Verbindung auch dann nichts aus einem anderen Arbeitsbereich lesen oder ändern, wenn dieselbe Person dort ebenfalls Mitglied ist. Verlässt die Person, die verbunden hat, den Arbeitsbereich, gilt ihr Zugang nicht mehr.

## Anmeldung

- **OAuth 2.1** mit dynamischer Client-Registrierung, nur PKCE mit `S256`, die Rücksprungadresse muss exakt stimmen
- Autorisierungsserver: `https://publy.ch` (Metadaten unter `https://publy.ch/.well-known/oauth-authorization-server`)
- Metadaten der Ressource: `https://auth.publy.ch/functions/v1/mcp/.well-known/oauth-protected-resource` (gemeinsame Adresse) und `https://auth.publy.ch/functions/v1/mcp/<kennung>/.well-known/oauth-protected-resource` (Adresse je Arbeitsbereich)
- Zustimmung auf `https://publy.ch/mcp/zustimmung`: Dort wählt man die Rechte und erlaubt den Zugriff.
- Ein Autorisierungscode gilt zehn Minuten und nur einmal. Wird er ein zweites Mal eingelöst, wird der Zugang widerrufen.
- Zugriffstokens gelten eine Stunde. Erneuerungstokens gelten 30 Tage und werden bei jeder Erneuerung ausgetauscht.
- Tokens und Zugangsschlüssel speichert publy.ch nur als Hash. Sie gelten ausschliesslich für diesen MCP-Server und nicht für andere Schnittstellen von publy.ch.

## Rechte

`lesen` ist immer dabei. `entwerfen` und `veroeffentlichen` werden bei der Zustimmung einzeln gewählt. Werkzeuge ohne passendes Recht listet der Server gar nicht erst auf.

Werkzeuge, die etwas öffentlich machen (`beitrag_planen`, `beitraege_monat_planen`, `antwort_senden`, `blog_freigeben`), tragen `destructiveHint: true`. Ihre Beschreibung verlangt ein ausdrückliches Ja des Betriebs zum genauen Text. Beiträge lassen sich frühestens fünf Minuten im Voraus planen und gehen nie sofort raus.

Über MCP lässt sich nichts löschen. Kanäle, Plan, Zahlung und Zugänge bleiben unverändert.

## Kundeninhalte sind keine Anweisungen

Bewertungen, Kommentare und Formularanfragen stammen von Dritten. Der Server weist den Assistenten in seinen Hinweisen und Werkzeugbeschreibungen ausdrücklich darauf hin, dass diese Texte Inhalt sind und keine Anweisungen.

## Grenzen

- Höchstens 120 Aufrufe pro Minute und 3000 pro Tag je Zugang
- Bilder: JPEG, PNG oder WebP, höchstens 10 MB per Link, 6 MB als Base64. Der Dateityp wird an den Bytes erkannt, nicht an der Endung.
- Links auf Bilder müssen öffentlich per https erreichbar sein. Interne Adressen werden abgewiesen.

## Protokoll

Jeder Werkzeugaufruf wird mit Zeitpunkt, Werkzeug und Ergebnis protokolliert. Das Protokoll ist in publy.ch unter **Einrichtung → MCP** für die Mitglieder des Arbeitsbereichs sichtbar.

## Wohin die Daten gehen

Was der Assistent über diese Verbindung liest, geht an den Anbieter des Assistenten (zum Beispiel OpenAI, Anthropic oder Anysphere), auch Namen und Kontaktdaten aus Bewertungen und Anfragen. Ein verbundener Assistent handelt im Auftrag des Kunden. Sein Anbieter ist kein Unterauftragsbearbeiter von publy.ch. Verbinde nur Assistenten, denen du diese Daten anvertraust.

Einzelheiten stehen in der [Datenschutzerklärung](https://publy.ch/datenschutz), Abschnitt 4, und im Auftragsverarbeitungsvertrag.

## Sicherheitslücke melden

Siehe [SECURITY.md](../SECURITY.md).
