# Volta Coffee Roasters – KI-gestützte Bestellvorbereitung

**[English](README.md) | [Deutsch](README.de.md)**

Ein n8n-Lernprojekt, das mehrsprachige Großhandelsbestellungen in strukturierte Daten überführt, feste Prüfungen ausführt und anschließend einen Gmail-Entwurf oder eine interne Slack-Meldung vorbereitet. Die Lösung verbindet sprachliche KI-Auswertung mit regelbasierten Prüfungen und menschlicher Kontrolle über Kundenkommunikation.

**Autor:** Marko Peros · **Kurs:** MSIT / Masterschool, First Automations and Agent Concepts · **Zeitraum:** November–Dezember 2026

Das Geschäftsszenario wurde im Kurs vorgegeben; es handelt sich nicht um ein kommerzielles Kundenprojekt. Der Kurs wurde absolviert und das Projekt eingereicht. Ein Zertifikat oder Bewertungsergebnis wird hier nicht behauptet. Der veröffentlichte Workflow ist eine bereinigte Konfigurationsvorlage, keine gehostete Demo und kein produktionsreifer Dienst.

## Das Problem

Im Szenario erhält eine Kaffeerösterei rund 20 Großhandelsbestellungen pro Woche in unterschiedlichen Sprachen und Formulierungen. Mitarbeitende müssen Kunden, Produkte, Mengen und besondere Wünsche zuordnen. Ziel ist, Routinebestellungen vorzubereiten und Unsicherheiten zur menschlichen Klärung sichtbar zu machen.

## Meine Umsetzung

- Formularbasierter n8n-Workflow mit Airtable-Kunden- und Produktdaten, Gmail-Entwürfen, Slack-Meldungen und zwei KI-Schritten über OpenRouter.
- Kataloggestütztes Auslesen von Produkten und Mengen; deutsche Übersetzung bei anderen Eingangssprachen als Deutsch und Englisch unter Erhalt des Originals.
- JavaScript-Prüfungen für Kundenzuordnung, Produkt-IDs, Verfügbarkeit und gültige Mengen sowie Vergleich mit hinterlegten Bestellmustern.
- Begrenzte Klassifizierung mit anschließender Prüfung der JSON-Ausgabe und festen Ausgabewegen. Die KI greift nicht direkt auf Gmail- oder Airtable-Werkzeuge zu.
- Dokumentierte Tests, Korrekturen und Grenzen. Genutzt wurde selbstgehostetes n8n auf einem während der Lernarbeit gemeinsam eingerichteten Oracle-Server. Serverzugang und Bereitstellungskonfiguration sind nicht Teil dieses Repositorys.

## Ablauf

```mermaid
flowchart TD
    A[Bestellformular] --> B{Eingang gültig?}
    B -->|Nein| X[Klärung speichern und Slack informieren]
    B -->|Ja| C[Produktkatalog aus Airtable laden]
    C --> D[KI liest Bestellung und übersetzt bei Bedarf]
    D --> E{Kunde gefunden?}
    E -->|Nein| X
    E -->|Ja| F[Produkte, Verfügbarkeit und Mengen prüfen]
    F --> G[Mengen mit Kundenmuster vergleichen]
    G --> H[KI wählt einen begrenzten Bearbeitungsweg]
    H --> I{Entscheidung und feste Prüfungen gültig?}
    I -->|Nein| J[Interne Warnung und technischer Abbruch]
    I -->|Ja| K{Klassifizierung}
    K -->|standard| L[Gmail-Entwurf und Airtable-Eintrag]
    K -->|needs_review| M[Airtable-Eintrag und Slack-Prüfmeldung]
    K -->|needs_clarification| N[Airtable-Eintrag und Slack-Klärung]
```

Die Darstellung fasst den abgegebenen JSON-Export einschließlich Agentenebene zusammen. Die frühere Übersichtsgrafik aus der Abgabe zeigt noch den regelbasierten Vergleichsweg und wird deshalb nicht als aktuelle Architektur verwendet.

| Klassifizierung | Ausgabe | Gespeicherter Status |
| --- | --- | --- |
| `standard` | Gmail-Entwurf zur menschlichen Freigabe | `draft_created` |
| `needs_review` | Interne Slack-Prüfmeldung | `pending_review` |
| `needs_clarification` | Interne Slack-Klärungsmeldung | `pending_clarification` |

Ungültige Eingaben und unbekannte Kunden besitzen eigene Klärungszweige. Ungültige Agentenausgaben führen zur technischen Warnung und zum Abbruch. **Kundenantworten werden niemals automatisch versendet.**

## Werkzeuge und Entscheidungen

**n8n · Airtable · Slack · Gmail · OpenRouter · JavaScript · JSON**

Der abgegebene Workflow verwendet in beiden KI-Schritten `google/gemini-3.1-flash-lite`. Diese Angabe dokumentiert die Modellwahl im Projekt; Verfügbarkeit und Verhalten in einer anderen Umgebung sind nicht zugesichert.

Die erste KI interpretiert Sprache. Produkt- und Mengenprüfungen bleiben feste Logik. Die zweite KI bewertet den Kontext und liefert genau `classification`, `tool` und `reason`. Ein Code-Schritt prüft erlaubte Werte und ihre Zuordnung. Für `standard` müssen zusätzlich die festen Kunden-, Produkt-, Bestands- und Mengenprüfungen erfüllt sein. Kundenantworten bleiben Entwürfe.

„Agent“ bezeichnet hier diese begrenzte KI-Entscheidung als **Basic LLM Chain**. Es gibt keine autonome Schleife, kein Gedächtnis und keine direkten Werkzeuge für externe Aktionen. Der regelbasierte Vergleichsknoten und der absichtliche Fehlertest bleiben wie im Abgabeexport vom normalen Ausführungspfad getrennt.

## Dokumentierte Tests

Laut Abgabe wurden am 30. November 2026 zehn vorgegebene Fälle jeweils dreimal ausgeführt:

| Fall | Szenario | Soll-Klasse | Dokumentierte Treffer für Klasse/Status |
| --- | --- | --- | --- |
| 01 | Übliche House-Blend-Menge | `standard` | 3/3 |
| 02 | Explizite Bestellung auf Portugiesisch | `standard` | 3/3 |
| 03 | Zwei ausdrücklich genannte Produkte und Mengen | `standard` | 3/3 |
| 04 | Ersatzwunsch und Liefertermin | `needs_review` | 3/3 |
| 05 | Mengenänderung und unbestimmter Single-Origin | `needs_review` | 3/3 |
| 06 | Produkt nicht verfügbar | `needs_review` | 3/3 |
| 07 | „Das Übliche“ ohne Artikel oder Mengen | `needs_clarification` | 3/3 |
| 08 | Unklare Mengen/Bestätigung | `needs_clarification` | 3/3 |
| 09 | Normale Menge mit Eillieferung | `needs_review` | 3/3 |
| 10 | Geänderte Menge für eine Veranstaltung | `needs_review` | 3/3 |

Alle 30 dokumentierten Klassifizierungen und Airtable-Statuswerte entsprachen den vorgegebenen Erwartungen. **Das ist keine allgemeine Genauigkeitsangabe.** Nicht jedes Ausgabefeld und das Ausbleiben unerwünschter Gegen-Ausgaben wurden in jedem Lauf separat belegt. Die Serie fand vor der letzten Ergänzung der Schlüsselwortsuche für Dringlichkeit/Änderungen statt; danach bestätigten vier gezielte Kontrollläufe die erwarteten Wege auf dem geänderten Stand.

Weitere dokumentierte Prüfungen betrafen einen unbekannten Kunden mit kroatischem Text, einen absichtlich ungültigen Agentenweg, die Slack-Warnung mit Abbruch und die Rückkehr zum normalen Ablauf. Korrigiert wurden unter anderem Markdown-Markierungen um JSON, fehlende/falsche Verfügbarkeitswerte, ein falsch geschriebener Feldname und eine zu vorsichtige Deutung von „the usual“. Das sind historische Projektergebnisse, keine erneute Ausführung der öffentlichen Vorlage.

## Workflow ansehen oder anpassen

1. [`workflow/Volta_Bestellungen.vorlage.json`](workflow/Volta_Bestellungen.vorlage.json) herunterladen und in der eigenen n8n-Instanz über **Import from File** importieren. Siehe [offizielle n8n-Dokumentation](https://docs.n8n.io/workflows/export-import/).
2. Den Workflow während der Einrichtung inaktiv lassen. Knoten, Ausdrücke und Prompts bleiben bewusst deutsch, damit die ursprüngliche Implementierung erhalten bleibt.
3. Eigene Airtable-, Slack-, Gmail- und OpenRouter-Zugangsdaten zuweisen. Sämtliche `YOUR_...`-Platzhalter ersetzen und Basis, Tabellen sowie Slack-Kanal in n8n neu auswählen.
4. Die unten aufgeführten Datenstrukturen anlegen und alle Zuordnungen prüfen. Kurs-Ausgangsdaten und die zehn Original-Eingabedatensätze sind nicht enthalten. Die historischen Ergebnisse lassen sich deshalb nicht allein aus diesem Repository reproduzieren.
5. Modellwahl, Knotenkompatibilität und Berechtigungen für die eigene Umgebung prüfen. Die genaue n8n-Anwendungsversion ließ sich aus der Abgabe nicht feststellen; die `typeVersion`-Werte der Knoten bleiben erhalten. Import und vollständige Ausführung der bereinigten Vorlage wurden nicht in einer frischen Instanz überprüft.

### Vom Workflow verwendete Airtable-Felder

| Tabelle | Verwendete Felder |
| --- | --- |
| `Customers` | `customer_id`, `email`, `usual_pattern` |
| `Products` | `product_id`, `name`, `type`, `in_stock` |
| `Wholesale_Orders` | `order_id`, `customer_id`, `received_at`, `raw_order_text`, `translated_order_text`, `parsed_items`, `classification`, `agent_reason`, `status` |

`usual_pattern` enthält das Bestellmuster als Text. `in_stock` wird als Wahrheitswert behandelt. `received_at` wird als Datum/Uhrzeit zugeordnet; `parsed_items` als Text gespeichert. Klassifizierungs- und Statusfelder müssen die oben genannten Werte annehmen können. Die Formularfelder heißen im Original `Kunden Email` und `Bestelltext`; Ausdrücke hängen von diesen Namen ab. Dies ist eine Zuordnungsreferenz, kein vollständiger Airtable-Basisexport.

## Grenzen und nächste Verbesserungen

- Eine gültige Produkt-ID beweist keine inhaltlich korrekte sprachliche Zuordnung.
- Der Mengenvergleich erkennt begrenzte Freitextmuster mit expliziten Kilogrammangaben. Er ist kein allgemeines Modell der Bestellhistorie.
- Schlüsselwörter und KI können Liefertermine oder Veranstaltungskontext falsch als Dringlichkeit deuten.
- Die Parserausgabe hat keine vollständige Schemaprüfung. Fehler vor dem Routing-Fallback werden nicht zentral gemeldet.
- Keine Dublettenprüfung, automatische Neukundenanlage, Lagerabbuchung, Zahlungsabwicklung oder Röstplanung.

Vor einem echten Einsatz wären vollständige Parserprüfung, zentrale Fehlerbehandlung, strukturierte Kundenmuster, Dublettenerkennung und breitere Tests nächste Schritte. Diese Verbesserungen sind hier nicht umgesetzt.

## Umfang der Veröffentlichung

Zugangsdaten-Verweise, zwischengespeicherte Ressourcen-URLs/-Namen, Bereitstellungsmetadaten und ursprüngliche Airtable-/Slack-Kennungen wurden entfernt oder ersetzt. Prompts, Code, Knotenversionen und Verbindungen bleiben erhalten. Interne Serveradresse, Live-Formular, Airtable-Freigabe, Kurs-PDF und Kundeneingabedaten sind nicht enthalten.

Die ursprüngliche Kursabgabe bleibt separat erhalten. Dieses Repository zeigt meine Lernumsetzung und dokumentierten Grenzen; es beansprucht keine Rechte am Kursszenario oder an fremden Werkzeugen.
