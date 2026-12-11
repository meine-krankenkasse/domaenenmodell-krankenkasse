# ADR-009: Use-Case-Vorschläge in Zielversionen integrieren

Status: Vorgeschlagen.

## Kontext

Der abgestimmte Umfang der ersten kommenden Version liegt bereits auf `main`. Alle Beteiligten sollen Use Cases einbringen können. Die gemeinsame fachliche Priorisierung bündelt sie zu Produktinkrementen; die Projektverantwortlichen koordinieren deren Ausarbeitung als API-Vertrag. Der Prozess dieses Repositorys endet bei der abschließend abgestimmten Vertragsversion. Das Branchmodell soll diesen Anforderungsprozess und den späteren Übergang zu freigegebenen Vertragsreleases abbilden. Die Versionierung und die Namen der Versionsbranches sind noch offen.

## Entscheidung

Vorgeschlagen wird ein Branchmodell mit drei Rollen: `main`, Versionsbranches zur Vorbereitung kommender Vertragsreleases (Release-Candidate-Branches) und kurzlebigen Feature-Branches je Use Case. Die README beschreibt den Arbeitsablauf. „Release“ bezeichnet eine abgestimmte und zur Veröffentlichung freigegebene Vertragsversion; ein Release-Candidate-Branch sammelt deren vorgesehenen Umfang bis zur abschließenden Abstimmung.

Bis zur abschließenden Abstimmung und Freigabe der ersten Vertragsversion übernimmt `main` die Rolle des Zielbranches für den abgestimmten ersten Umfang. Ein zusätzlicher Versionsbranch mit demselben Zweck entfällt. Weitere Versionsbranches entstehen erst bei konkretem Bedarf auf Grundlage des abgestimmten Vorgängerstands.

Feature-Branches können im Repository oder in persönlichen Forks liegen. Erste Vorschläge sind auch vor der Priorisierung möglich. Sie entstehen vom vorgesehenen Zielbranch; bei noch offener Zielversion dient zunächst `main` als Grundlage und Ziel eines Draft-Pull-Requests. Vor dem Merge erfolgen die gemeinsame Priorisierung und die Festlegung der Zielversion. Der Pull Request wird gegebenenfalls auf einen inzwischen angelegten Versionsbranch umgestellt. Nach einem Zielwechsel werden Branch-Grundlage, Änderungen und Prüfungen erneut kontrolliert.

Beiträge werden nach fachlicher Abstimmung, Review und erfolgreichen vorhandenen Prüfungen per Pull Request in ihre festgelegte Zielversion integriert. Der Merge bestätigt die Aufnahme in deren vorgesehenen Vertragsumfang; die abschließende Abstimmung der gesamten Version erfolgt gesondert. Noch offene Punkte müssen erkennbar bleiben. Dokumentations- und Pflegeänderungen folgen demselben PR-Verfahren.

Erweiterungen bestehender Schnittstellen folgen demselben fachlichen Prozess und sollen möglichst zügig abgestimmt werden.

Mit der abschließenden Abstimmung und Freigabe der ersten Vertragsversion ist die Umstellung auf das Release-Modell vorgesehen: `main` enthält die aktuellste freigegebene Vertragsversion, während Versionsbranches kommende Umfänge sammeln. Diese werden nach abschließender Abstimmung und Freigabe der jeweiligen Vertragsversion per Pull Request nach `main` übernommen. Die Umstellung wird ausdrücklich gemeinsam bestätigt und dokumentiert; Branch-Namen, Versionierung und Release-Kennzeichnung werden vorher festgelegt.

## Konsequenzen

Der vorhandene erste Umfang bleibt ohne Umbau der Branchstruktur nutzbar. Neue Vorschläge und ihre Zielversionen sind anhand der Pull Requests nachvollziehbar. Ein zusätzlicher dauerhafter Integrationsbranch ist nicht erforderlich.

Die Aufnahme einzelner Beiträge in eine Zielversion und die abschließende Abstimmung der gesamten Vertragsversion bleiben unterscheidbar. Die automatische Veröffentlichung über GitHub Pages ersetzt keine Versionsabstimmung; während der Übergangsphase zeigt sie den Planungsstand auf `main`.

Parallele Zielversionen erfordern die gezielte Übernahme gemeinsamer Korrekturen. Ein vollständiger Rückmerge späterer Versionsbranches nach `main` würde in der Übergangsphase den Umfang der ersten Version ungewollt erweitern und ist deshalb nicht vorgesehen.

Dieser Vorschlag ändert keine Repository-Einstellungen oder Workflows. Technisch erzwungene Review- und Merge-Regeln sind damit noch nicht eingerichtet.
