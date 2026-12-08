# ADR-009: Use-Case-Vorschläge in Zielversionen integrieren

Status: Vorgeschlagen.

## Kontext

Der abgestimmte Umfang der ersten Version liegt bereits auf `main`; eine erste umgesetzte Version gibt es noch nicht. Neue Use Cases sollen getrennt vorgeschlagen, gemeinsam besprochen und einer Zielversion zugeordnet werden. Die Versionierung und die Namen der Versionsbranches sind noch offen.

## Entscheidung

Vorgeschlagen wird ein Branchmodell mit drei Rollen: `main`, Versionsbranches und kurzlebigen Feature-Branches je Use Case. Die README beschreibt den Arbeitsablauf.

Bis zur ersten umgesetzten Version übernimmt `main` die Rolle des Zielbranches für den abgestimmten ersten Umfang. Ein zusätzlicher Versionsbranch mit demselben Zweck entfällt. Weitere Versionsbranches entstehen erst bei konkretem Bedarf auf Grundlage des abgestimmten Vorgängerstands.

Feature-Branches können im Repository oder in persönlichen Forks liegen. Sie entstehen vom vorgesehenen Zielbranch; bei noch offener Zielversion dient zunächst `main` als Grundlage und Ziel eines Draft-Pull-Requests. Vor dem Merge wird die Zielversion festgelegt und der Pull Request gegebenenfalls auf einen inzwischen angelegten Versionsbranch umgestellt. Nach einem Zielwechsel werden Branch-Grundlage, Änderungen und Prüfungen erneut kontrolliert.

Beiträge werden nach fachlicher Abstimmung, Review und erfolgreichen vorhandenen Prüfungen per Pull Request in ihre festgelegte Zielversion integriert. Der Merge bestätigt die Aufnahme in den Vertragsumfang beziehungsweise die Planung für diese Version. Er bestätigt keine technische Umsetzung. Noch offene Punkte müssen erkennbar bleiben. Dokumentations- und Pflegeänderungen folgen demselben PR-Verfahren.

Mit der ersten Umsetzung wird über eine mögliche neue Bedeutung von `main` entschieden: ausschließlich umgesetzter und freigegebener Vertragsstand, während Versionsbranches kommende Umfänge sammeln. Diese Umstellung und das Versionierungsschema werden mit einer Folgeentscheidung festgelegt.

## Konsequenzen

Der vorhandene erste Umfang bleibt ohne Umbau der Branchstruktur nutzbar. Neue Vorschläge und ihre Zielversionen sind anhand der Pull Requests nachvollziehbar. Ein zusätzlicher dauerhafter Integrationsbranch ist nicht erforderlich.

Der Umsetzungsstatus muss unabhängig von der Branch-Zuordnung erkennbar sein. Insbesondere stellt die Veröffentlichung von `main` über GitHub Pages während der Übergangsphase einen Planungsstand dar.

Parallele Zielversionen erfordern die gezielte Übernahme gemeinsamer Korrekturen. Ein vollständiger Rückmerge späterer Versionsbranches nach `main` würde in der Übergangsphase den Umfang der ersten Version ungewollt erweitern und ist deshalb nicht vorgesehen.

Dieser Vorschlag ändert keine Repository-Einstellungen oder Workflows. Technisch erzwungene Review- und Merge-Regeln sind damit noch nicht eingerichtet.
