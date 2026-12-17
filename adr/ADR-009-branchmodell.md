# ADR-009: Use-Case-Vorschläge in Zielversionen integrieren

Status: Vorgeschlagen.

## Kontext

Der abgestimmte Umfang der ersten Version der API-Spezifikation liegt bereits auf `main`. An den Branches soll erkennbar sein, welche Änderungen als Vorschlag vorliegen, für eine Zielversion eingeplant oder bereits freigegeben sind. Die Versionierung und die Namen der Versionsbranches sind noch offen.

## Entscheidung

Das vorgeschlagene Branchmodell umfasst `main`, Versionsbranches (Release-Candidate-Branches) und kurzlebige Feature-Branches je Use Case. Ein Release ist eine abgestimmte und zur Veröffentlichung freigegebene Version der API-Spezifikation. Ein Versionsbranch sammelt die dafür vorgesehenen Änderungen bis zur abschließenden Abstimmung. Die README beschreibt den Arbeitsablauf.

Bis zur abschließenden Abstimmung und Freigabe der ersten Version ist `main` deren Zielbranch. Ein zusätzlicher Versionsbranch mit demselben Zweck entfällt. Weitere Versionsbranches entstehen erst bei konkretem Bedarf auf Grundlage des abgestimmten Vorgängerstands.

Feature-Branches können im Repository oder in persönlichen Forks liegen. Sie entstehen vom vorgesehenen Zielbranch; bei noch offener Zielversion dient zunächst `main` als Grundlage und Ziel eines Draft-Pull-Requests. Vor dem Merge wird die Zielversion festgelegt und der Pull Request gegebenenfalls auf einen inzwischen angelegten Versionsbranch umgestellt. Nach einem Zielwechsel werden Branch-Grundlage, Änderungen und Prüfungen erneut kontrolliert.

Beiträge werden nach fachlicher Abstimmung, Review und erfolgreichen vorhandenen Prüfungen per Pull Request in ihre festgelegte Zielversion integriert. Mit dem Merge gehört der Beitrag zum geplanten Umfang der Zielversion. Die abschließende Abstimmung der gesamten Version erfolgt gesondert. Noch offene Punkte müssen erkennbar bleiben. Dokumentations- und Pflegeänderungen folgen demselben PR-Verfahren.

Mit der Freigabe der ersten Version der API-Spezifikation bestätigen und dokumentieren wir gemeinsam den Wechsel zum Release-Modell. Ab dann enthält `main` die jeweils neueste freigegebene Version. Weitere Versionen bereiten wir in eigenen Versionsbranches vor und übernehmen sie nach abschließender Abstimmung und Freigabe per Pull Request nach `main`. Branch-Namen, Versionierung und Release-Kennzeichnung legen wir vor der Umstellung fest.

## Konsequenzen

Der vorhandene erste Umfang bleibt ohne Umbau der Branchstruktur nutzbar. Neue Vorschläge und ihre Zielversionen sind anhand der Pull Requests nachvollziehbar. Ein zusätzlicher dauerhafter Integrationsbranch ist nicht erforderlich.

Die Aufnahme einzelner Beiträge in eine Zielversion und die abschließende Abstimmung der gesamten Version bleiben unterscheidbar. Die automatische Veröffentlichung über GitHub Pages ersetzt keine Versionsabstimmung; während der Übergangsphase zeigt sie den Planungsstand auf `main`.

Parallele Zielversionen erfordern die gezielte Übernahme gemeinsamer Korrekturen. Ein vollständiger Rückmerge späterer Versionsbranches nach `main` würde in der Übergangsphase den Umfang der ersten Version ungewollt erweitern und ist deshalb nicht vorgesehen.

Dieser Vorschlag ändert keine Repository-Einstellungen oder Workflows. Technisch erzwungene Review- und Merge-Regeln sind damit noch nicht eingerichtet.
