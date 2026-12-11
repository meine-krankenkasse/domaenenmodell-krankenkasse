# Domänenmodell Krankenkasse

Ein gemeinsames fachliches Modell mit REST-API-Vertrag für Krankenkassen.

Dieses Repository dient als Grundlage für die Abstimmung zwischen Krankenkassen und Partnern, um ein gemeinsames, kassenübergreifend nutzbares Domänenmodell zu entwickeln.

Das offene, erweiterbare Modell bietet Anwendungen und KI-Agenten einen gemeinsamen fachlichen Zugang über Systemgrenzen hinweg. Der erste Entwurf umfasst Personensuche, Stammdaten, Anschriften, Kommunikationsverbindungen und Zahlungskonten mit Salden und Kontobewegungen, das Laden archivierter Dokumente sowie das Lesen und Anlegen von Kontakten und Aufgaben.

Der vollständige Vertrag mit fachlichen Regeln, Schemas, Beispielen und offenen Entscheidungen wird in den modularen Quellen unter [spezifikation/](spezifikation/openapi.yaml) gepflegt. Daraus entsteht automatisch eine eigenständig nutzbare Gesamtdatei; erzeugte Dateien werden nicht eingecheckt.

Entwurfsregeln und Begründungen stehen in den ADRs: [Verfahren](adr/ADR-000-entscheidungen-dokumentieren.md), [REST und HTTP](adr/ADR-001-rest-und-http.md), [Idempotenz](adr/ADR-002-idempotenz.md), [YAGNI](adr/ADR-003-yagni.md), [Benennung](adr/ADR-004-benennung.md), [Dateistruktur](adr/ADR-005-modulare-spezifikation.md), [Partnernummer](adr/ADR-006-partnernummer-veraltet.md), [Datenhaltung](adr/ADR-007-keine-dauerhafte-datenhaltung.md) und [Aufzählungen](adr/ADR-008-erweiterbare-aufzaehlungen.md).

## API-Dokumentation im Browser

Die [API-Dokumentation](https://meine-krankenkasse.github.io/domaenenmodell-krankenkasse/) stellt die Spezifikation mit Swagger UI dar. Die [vollständige OpenAPI-Datei](https://meine-krankenkasse.github.io/domaenenmodell-krankenkasse/openapi.yaml) steht dort auch zum Herunterladen bereit. Die Dokumentation bietet keine ausführbaren API-Aufrufe.

## Spezifikation bearbeiten und prüfen

Die Quellen gliedern sich in `pfade/`, fachlich gruppierte Schema-Dateien unter `schemas/`, `parameter/` und `antworten/`. Der Einstieg ist `spezifikation/openapi.yaml`; fachliche Regeln und Beispiele stehen bei den jeweiligen Definitionen. Zusammengehörige Schemas, etwa für Anschriften oder Aufgaben, stehen jeweils in einer gemeinsamen Datei. Die verbindlichen Strukturvorgaben beschreibt ADR-005.

Mit Node.js (ab 22.12) und npm (ab 10) im Verzeichnis dieser README ausführen:

```sh
npm ci
npm test
```

`npm test` erzeugt selbst ein frisches temporäres Bündel und prüft Quellen und Gesamtvertrag mit Redocly CLI sowie Schema-Kompilierbarkeit, Beispiele gegen ihre jeweils deklarierten Schemas und Referenzen. Dafür werden der eingebaute Node.js-Test-Runner, Ajv mit JSON Schema 2020-12 und `ajv-formats` sowie `yaml` verwendet. Doppelte YAML-Schlüssel werden abgewiesen. Fachliche Regeln, konkrete Felder, Wertebereiche und Endpunktumfänge werden derzeit nicht durch zusätzliche inhaltliche Tests festgeschrieben. `npm run lint` führt die OpenAPI-Prüfung der Quellen auch einzeln aus.

Für eine lokale Austauschdatei bei Bedarf `npm run bundle` ausführen. Die Ausgabe liegt unter `build/openapi.yaml`; für die Tests ist dieser Schritt nicht erforderlich. Eingecheckt werden ausschließlich die gepflegten Quellen und Projektdateien.

Der Workflow führt Bündelung und Prüfungen auch für Pull Requests aus. Veröffentlicht wird die geprüfte Gesamtdatei vom Hauptbranch.

## Branchmodell (Vorschlag)

Das Modell unterscheidet Vorschläge für einzelne Use Cases, kommende Zielversionen und freigegebene Vertragsversionen. „Release“ bezeichnet eine abgestimmte und zur Veröffentlichung freigegebene Vertragsversion. Die Begründung steht in [ADR-009](adr/ADR-009-branchmodell.md); der Vorschlag ist noch nicht beschlossen.

| Branch | Bedeutung und Verwendung |
| --- | --- |
| `main` | Zunächst abgestimmter Umfang und Zielbranch der ersten kommenden Version. Nach deren abschließender Abstimmung und Freigabe: aktuellste freigegebene Vertragsversion. |
| Versionsbranch (Release-Candidate-Branch) | Sammelt die abgestimmten oder eingeplanten Vertragsänderungen einer kommenden Zielversion. Branch-Namen und Versionierung bleiben offen. Für die erste Version übernimmt zunächst `main` diese Rolle. |
| `feature/<use_case>` | Vorschlag für einen einzelnen Use Case, im Repository oder in einem persönlichen Fork. `<use_case>` steht für einen kurzen, öffentlich geeigneten Namen. |

### Branches und Pull Requests

Versionsbranches entstehen bei konkretem Bedarf vom abgestimmten Stand ihrer Vorgängerversion. Die Grundlage wird im zugehörigen Pull Request dokumentiert.

1. Einen Feature-Branch vom aktuellen Zielbranch erstellen und dort die Änderungen ausarbeiten. Bei offener Zielversion dient zunächst `main` als Grundlage.
2. Einen Pull Request gegen den Zielbranch öffnen, bei laufender Ausarbeitung oder offener Zielversion als Draft. Die Beschreibung nennt den vorgeschlagenen Umfang, die Zielversion beziehungsweise offene Zuordnung und offene Fragen. Vertrauliche Use-Case-Details bleiben außerhalb des öffentlichen Repositorys.
3. Nach Festlegung der Zielversion, fachlicher Abstimmung, Review und erfolgreichen vorhandenen Prüfungen in den Zielbranch mergen. Dokumentierte offene Punkte sind zulässig, wenn die Aufnahme in den geplanten Vertragsumfang abgestimmt ist. Anschließend kann der Feature-Branch gelöscht werden.

Für Forks gilt derselbe Ablauf. Bei offener Zielversion kann ein Draft-PR zunächst gegen `main` gerichtet und später auf den passenden Versionsbranch umgestellt werden. Dieser muss erst existieren, wenn er als PR-Ziel ausgewählt wird. Nach einem Zielwechsel werden Branch-Grundlage, Diff und Prüfungen erneut kontrolliert und der Quellbranch bei Bedarf angepasst. Ohne festgelegte Zielversion bleibt der PR ungemergt.

Korrekturen für mehrere Versionen werden gezielt per Pull Request in die betroffenen Branches übertragen. Während `main` noch die erste Version vorbereitet, werden spätere Versionsbranches nicht als Ganzes dorthin zurückgemergt. Dokumentations- und Pflegeänderungen können auf kurzen `docs/<thema>`- beziehungsweise `chore/<thema>`-Branches mit demselben PR-Verfahren erfolgen.

### Übergang zum Release-Modell

Mit der abschließenden Abstimmung und Freigabe der ersten Vertragsversion wird der Wechsel zur neuen Rolle von `main` ausdrücklich bestätigt und dokumentiert. Danach werden kommende Vertragsversionen in Versionsbranches gesammelt und nach abschließender Abstimmung und Freigabe per Pull Request nach `main` übernommen. Der Merge eines einzelnen Features ersetzt diese Versionsfreigabe nicht. Branch-Namen, Versionierung und Release-Kennzeichnung sind vor der Umstellung festzulegen.

Die über GitHub Pages veröffentlichte Dokumentation zeigt derzeit `main` und damit den abgestimmten Planungsstand der ersten Version. Die automatische Veröffentlichung ersetzt keine abschließende Versionsabstimmung.

## Lizenz

Die Inhalte dieses Repositorys einschließlich Spezifikation, Dokumentation und Tests stehen unter der [Zero-Clause BSD-Lizenz (0BSD)](LICENSE).
