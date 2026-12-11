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

## Anforderungsprozess und Branchmodell (Vorschlag)

Alle Beteiligten können Use Cases in die gemeinsame Anforderungssammlung einbringen. Die fachlich Verantwortlichen priorisieren sie gemeinsam und bündeln sie zu sinnvollen Produktinkrementen. Die Projektverantwortlichen koordinieren die Ausarbeitung der priorisierten Use Cases als Änderungen am API-Vertrag in GitHub; Beiträge externer Mitwirkender sind willkommen.

Das Branchmodell bildet diese Zuordnung zu Zielversionen ab. Ein Merge in die Zielversion bedeutet, dass der Use Case zu ihrem abgestimmten Vertragsumfang gehört beziehungsweise für sie eingeplant ist. Er belegt noch keine technische Umsetzung. Die Begründung und den Übergang zum Release-Modell beschreibt [ADR-009](adr/ADR-009-branchmodell.md); der Vorschlag ist noch nicht beschlossen.

| Branch | Bedeutung und Verwendung |
| --- | --- |
| `main` | Im vorgesehenen Release-Modell: Vertragsstand des aktuellsten umgesetzten und freigegebenen Releases. Bis zur ersten Umsetzung gilt die Übergangsregel: `main` enthält den abgestimmten Umfang der ersten kommenden Version und ist selbst deren Zielbranch. |
| Versionsbranch (Release-Candidate-Branch) | Sammelt die abgestimmten oder eingeplanten Vertragsänderungen einer kommenden Zielversion. „Release Candidate“ bezeichnet hier den vorbereiteten Vertragsumfang und bestätigt keine fertige Implementierung. Branch-Namen und Versionierung werden noch gemeinsam festgelegt. Für die erste Version wird während der Übergangsphase kein paralleler Versionsbranch geführt. |
| `feature/<use_case>` | Enthält den Vorschlag für einen einzelnen Use Case, im Repository oder in einem persönlichen Fork. Grundlage ist der vorgesehene Zielbranch, bei offener Zielversion zunächst `main`. Nach Abstimmung wird der Beitrag per Pull Request in die festgelegte Zielversion gemergt. `<use_case>` steht für einen kurzen, öffentlich geeigneten Namen. |

### Ablauf für einen Use Case

1. Use Case beschreiben, gemeinsam priorisieren und einem Produktinkrement beziehungsweise einer Zielversion zuordnen. Für die erste Version ist der Zielbranch `main`. Weitere Versionsbranches werden bei konkretem Bedarf vom abgestimmten Stand ihrer Vorgängerversion abgezweigt; die Grundlage wird im zugehörigen Pull Request dokumentiert. Ein erster Vorschlag darf schon vor Priorisierung und Zuordnung eingebracht werden.
2. Vom aktuellen Zielbranch, bei offener Zielversion zunächst von `main`, einen `feature/<use_case>`-Branch im Repository oder im persönlichen Fork erstellen und dort die erforderlichen Änderungen an Spezifikation, Beispielen und Dokumentation ausarbeiten.
3. Einen Pull Request gegen diesen Zielbranch öffnen, bei laufender Ausarbeitung oder offener Zielversion als Draft. Beschreibung: fachlicher Bedarf, vorgeschlagener Umfang, Zielversion beziehungsweise offene Zuordnung und offene Fragen. Vertrauliche Use-Case-Details bleiben außerhalb des öffentlichen Repositorys.
4. Nach Priorisierung, Festlegung der Zielversion, fachlicher Abstimmung, Review und erfolgreichen vorhandenen Prüfungen in den zugehörigen Zielbranch mergen. Offene Punkte dürfen bleiben, wenn sie ausdrücklich dokumentiert sind und die Aufnahme in den geplanten Umfang abgestimmt ist. Anschließend kann der Feature-Branch gelöscht werden.
5. Die technische Umsetzung auf Grundlage des abgestimmten Vertragsumfangs organisieren. Sind weitere Entwicklungsteams erforderlich, werden die nötigen Anforderungen über die vereinbarten Anforderungswege eingebracht. Umsetzung und Freigabe werden gesondert bestätigt.

Beiträge aus persönlichen Forks folgen demselben Ablauf wie Beiträge aus Branches im Repository. Ist die Zielversion noch offen, kann ein Draft-Pull-Request zunächst gegen `main` eröffnet werden; die offene Zuordnung wird in der Beschreibung vermerkt. Vor dem Merge wird die Zielversion festgelegt und der Pull Request gegebenenfalls auf einen inzwischen angelegten Versionsbranch umgestellt. Der Zielbranch muss erst existieren, wenn er als PR-Ziel ausgewählt wird. Nach einem Zielwechsel werden Branch-Grundlage, PR-Diff und Prüfungen erneut kontrolliert und der Quellbranch bei Bedarf angepasst, damit keine fremden Änderungen mit übernommen werden. Vorschläge ohne festgelegte Zielversion bleiben ungemergt.

Korrekturen für mehrere Versionen werden gezielt per Pull Request in die betroffenen Branches übertragen; spätere Versionsbranches werden in dieser Übergangsphase nicht als Ganzes nach `main` zurückgemergt. Reine Dokumentations- und Pflegeänderungen können auf kurzen `docs/<thema>`- beziehungsweise `chore/<thema>`-Branches mit demselben PR-Verfahren erfolgen.

Erweiterungen bestehender Schnittstellen durchlaufen denselben fachlichen Ablauf. Ihr Umfang wird möglichst zügig abgestimmt und einer Zielversion zugeordnet.

### Übergang zum Release-Modell

Mit der ersten umgesetzten und freigegebenen Version ist die Umstellung vorgesehen: `main` bildet dann den Vertragsstand des aktuellsten Releases ab. Neue Umfänge werden in Versionsbranches gesammelt und erst nach bestätigter Umsetzung und Freigabe per Pull Request nach `main` übernommen. Die Umstellung wird gemeinsam ausdrücklich bestätigt und dokumentiert; sie tritt nicht allein durch einen Merge oder eine Dokumentationsveröffentlichung ein. Branch-Namen, Versionierung und Release-Kennzeichnung sind vorher noch festzulegen.

Die über GitHub Pages veröffentlichte Dokumentation zeigt derzeit `main` und damit den abgestimmten Planungsstand der ersten Version. Die Veröffentlichung sagt nichts über die technische Verfügbarkeit der beschriebenen Fähigkeiten aus.

## Lizenz

Die Inhalte dieses Repositorys einschließlich Spezifikation, Dokumentation und Tests stehen unter der [Zero-Clause BSD-Lizenz (0BSD)](LICENSE).
