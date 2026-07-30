Current status

LEMS is currently in pre-1.0 development.

The protocol, registries and conformance suite are still evolving.
Breaking changes may occur before version 1.0.



# LEMS-Go (Reference Implementation)

LEMS (Life Event Messaging Standard) ist ein sicheres, asynchrones Protokoll zur Übertragung von Fachereignissen (Life Events) zwischen verteilten Registern und Fachverfahren, insbesondere im öffentlichen Sektor.

Dieses Repository enthält die **offizielle Referenzimplementierung** in Go (v0.9.x). 
Sie beweist die technische Machbarkeit des Protokolls und dient als Vorlage für eigene Implementierungen.

## Zweck und Abgrenzung

LEMS-Go ist eine Referenzimplementierung.
- **Produktionsreif (`// STABILITY: production`)**: Kryptographie (Ed25519, SHA-256), das Kerndatenmodell (Umschlag, Eigenschaften) und die Schema-Validierung.
- **Referenz / Demo (`// STABILITY: reference`)**: Polling-Engine, In-Memory-Status, SQLite-Persistenz, eingebettete UI und Simulationen. Für einen hochverfügbaren Betrieb (Uni-Pilot, Produktivbetrieb) müssen diese Layer durch robuste Enterprise-Komponenten ersetzt werden (z. B. PostgreSQL/Kafka, OIDC-Auth).

## Architektur

Das System besteht aus drei logischen Komponenten:

1. **Publisher (Server)**: Erzeugt Nachrichten, signiert sie und legt sie ab. Stellt die `/api/v1/*`-Schnittstellen bereit.
2. **Relay (Transport)**: Ein reiner Forwarding-Knoten ohne kryptographische Rechte. Reicht Nachrichten vom Publisher an externe Empfänger durch (Transportverschlüsselung, aber keine Änderung an der LEMS-Signatur).
3. **Recipient (Client)**: Holt Nachrichten ab (Polling), prüft Struktur, Signaturen und Mandate und sendet kryptographisch abgesicherte Acknowledgements (ACKs) zurück.

## Vertrauens- und Signaturmodell

- **Ed25519 & SHA-256**: Jede Nachricht wird beim Erstellen mit einem Ed25519-Schlüssel signiert.
- **End-to-End-Integrität**: Relays oder Transportknoten können den `TraceLog` (Metadaten) anpassen, verändern aber nie den `ContentHash` oder die Signatur.
- **Binding Check**: Der Recipient prüft streng, ob der verwendete Public Key (`credentialId`) rechtmäßig dem Absender (`publisherId`) zugeordnet ist.

## Ablauf einer Nachricht (inkl. Trace)

1. Publisher erzeugt Nachricht und signiert sie. Zustand: `available`. (Trace: `created`, `publisher_to_relay`)
2. Client führt Polling durch (`GET /api/v1/messages`). (Trace: `recipient_poll`)
3. Client prüft Signatur und Mandate. Schlägt dies fehl, wird abgelehnt.
4. Client sendet ACK (`POST /api/v1/acknowledgements`). (Trace: `ack_to_relay`)
5. Publisher erhält ACK und schließt den Vorgang ab (Zustand: z.B. `processed`). Die UI zeigt die vollständige Roundtrip-Zeit und alle beteiligten Knoten an.

## Installation & Start der Demo

Vorbedingungen: Go 1.23+

```bash
# Repository klonen & bauen
git clone https://github.com/user/lems-go.git
cd lems-go
go build -o lems-server.exe ./cmd/lems-server/
go build -o lems-client.exe ./cmd/lems-client/

# Server (Publisher) starten - auf https://localhost:8443
./lems-server.exe

# Client (Recipient) in einem zweiten Terminal starten - auf http://localhost:8081
./lems-client.exe
```

Beide Server generieren beim ersten Start selbstsignierte TLS-Zertifikate und Ed25519-Schlüsselpaare.
Das **Server Dashboard** ist unter `https://localhost:8443` erreichbar, das **Client Dashboard** unter `http://localhost:8081`.

## Simulationen & Integrationstests

Die Demo enthält eine integrierte Test-Suite (Simulation-UI), um echte Netzwerk- und Kryptografiefehler zu testen. Die Tests manipulieren die Daten real, sodass die LEMS-Pipeline (z.B. Signaturprüfung) die korrekten fachlichen Ablehnungen erzeugt.

- **Tampered Message**: Inhalt wird nach der Signatur verändert -> Client lehnt ab.
- **Duplicate Message**: ID wird doppelt gesendet -> Server DB lehnt ab.
- **Unknown Credential (404)**: Unbekannte Credential-ID -> Client lehnt ab.
- **Binding Mismatch**: Signatur ok, aber Publisher-ID passt nicht zur Credential -> Client lehnt ab.
- **Invalid Signature**: Signatur-Bytes korrumpiert -> Client lehnt ab.
- **Expired Mandate**: Das Zustellmandat ist abgelaufen -> Client lehnt ab.
- **Lost ACK**: Client verarbeitet erfolgreich, aber das ACK geht verloren -> Publisher wartet.

## Security-Hinweise

- In v0.9 gibt es **keine** Zugriffskontrolle (RBAC) oder OIDC-Authentifizierung für die APIs.
- Private Keys liegen derzeit unverschlüsselt auf dem lokalen Dateisystem (`./data/keys/`).
- Dies ist absichtlich so gehalten, um den Einstieg einfach zu machen. Für Produktion (`v1.x`) muss dies gehärtet werden.

## Roadmap

- **v0.9.0** Funktionsfähige Referenzimplementierung *(Aktuell)*
- **v0.9.1** Echte Negativ- und Resilience-Tests *(Erledigt)*
- **v0.9.2** README und OpenAPI synchronisiert *(Erledigt)*
- **v0.9.x** Fehlerbereinigung und Spezifikationsentwurf
- **v1.0.0** Erste eingefrorene LEMS-Protokollspezifikation
- **v1.1** Conformance Suite
- **v1.2** Security & RBAC (OIDC, JWT)
- **v1.3** Echte Mandates & Policies DB
- **v1.4** Docker & Production Deployment
- **v1.5** Pilot an Universität
- **v2.0** Erste produktive Installation