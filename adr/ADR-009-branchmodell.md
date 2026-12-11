# ADR-009: Use-Case-Vorschläge in Zielversionen integrieren

Status: Vorgeschlagen.

## Kontext

Der abgestimmte Umfang der ersten Version liegt bereits auf `main`; eine erste umgesetzte Version gibt es noch nicht. Alle Beteiligten sollen Use Cases einbringen können. Die gemeinsame fachliche Priorisierung bündelt sie zu Produktinkrementen; die Projektverantwortlichen koordinieren deren Ausarbeitung als API-Vertrag. Das Branchmodell soll diesen Anforderungsprozess und den späteren Übergang zu freigegebenen Releases abbilden. Die Versionierung und die Namen der Versionsbranches sind noch offen.

## Entscheidung

Vorgeschlagen wird ein Branchmodell mit drei Rollen: `main`, Versionsbranches zur Vorbereitung kommender Releases (Release-Candidate-Branches) und kurzlebigen Feature-Branches je Use Case. Die README beschreibt den Arbeitsablauf. Ein Release-Candidate-Branch enthält den vorgesehenen Vertragsumfang; seine Bezeichnung bestätigt keine fertige Implementierung.

Bis zur ersten umgesetzten Version übernimmt `main` die Rolle des Zielbranches für den abgestimmten ersten Umfang. Ein zusätzlicher Versionsbranch mit demselben Zweck entfällt. Weitere Versionsbranches entstehen erst bei konkretem Bedarf auf Grundlage des abgestimmten Vorgängerstands.

Feature-Branches können im Repository oder in persönlichen Forks liegen. Erste Vorschläge sind auch vor der Priorisierung möglich. Sie entstehen vom vorgesehenen Zielbranch; bei noch offener Zielversion dient zunächst `main` als Grundlage und Ziel eines Draft-Pull-Requests. Vor dem Merge erfolgen die gemeinsame Priorisierung und die Festlegung der Zielversion. Der Pull Request wird gegebenenfalls auf einen inzwischen angelegten Versionsbranch umgestellt. Nach einem Zielwechsel werden Branch-Grundlage, Änderungen und Prüfungen erneut kontrolliert.

Beiträge werden nach fachlicher Abstimmung, Review und erfolgreichen vorhandenen Prüfungen per Pull Request in ihre festgelegte Zielversion integriert. Der Merge bestätigt die Aufnahme in den Vertragsumfang beziehungsweise die Planung für diese Version. Er bestätigt keine technische Umsetzung. Noch offene Punkte müssen erkennbar bleiben. Dokumentations- und Pflegeänderungen folgen demselben PR-Verfahren.

Nach der fachlichen Einplanung wird die technische Umsetzung organisiert. Anforderungen an weitere Entwicklungsteams werden bei Bedarf über die vereinbarten Anforderungswege eingebracht. Erweiterungen bestehender Schnittstellen folgen demselben Prozess und sollen möglichst zügig abgestimmt werden.

Mit der ersten umgesetzten und freigegebenen Version ist die Umstellung auf das Release-Modell vorgesehen: `main` enthält den Vertragsstand des aktuellsten Releases, während Versionsbranches kommende Umfänge sammeln. Diese werden erst nach bestätigter Umsetzung und Freigabe per Pull Request nach `main` übernommen. Die Umstellung wird ausdrücklich gemeinsam bestätigt und dokumentiert; Branch-Namen, Versionierung und Release-Kennzeichnung werden vorher festgelegt.

## Konsequenzen

Der vorhandene erste Umfang bleibt ohne Umbau der Branchstruktur nutzbar. Neue Vorschläge und ihre Zielversionen sind anhand der Pull Requests nachvollziehbar. Ein zusätzlicher dauerhafter Integrationsbranch ist nicht erforderlich.

Der Umsetzungsstatus muss unabhängig von der Branch-Zuordnung erkennbar sein. Insbesondere stellt die Veröffentlichung von `main` über GitHub Pages während der Übergangsphase einen Planungsstand dar.

Parallele Zielversionen erfordern die gezielte Übernahme gemeinsamer Korrekturen. Ein vollständiger Rückmerge späterer Versionsbranches nach `main` würde in der Übergangsphase den Umfang der ersten Version ungewollt erweitern und ist deshalb nicht vorgesehen.

Dieser Vorschlag ändert keine Repository-Einstellungen oder Workflows. Technisch erzwungene Review- und Merge-Regeln sind damit noch nicht eingerichtet.
