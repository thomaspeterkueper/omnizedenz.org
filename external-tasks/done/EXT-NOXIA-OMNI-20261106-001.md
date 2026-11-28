---
id: EXT-NOXIA-OMNI-20261106-001
title: Omnizedenz-Symbolik für NOXIA-Ontogenese fachlich abgleichen
status: done
source: NOXIA
target: OMNI
created: 2026-11-06
requested_by: T.P.K.
priority: medium
affects: [NOXIA, OMNI, MISH]
supersedes: []
---

## Anlass
NOXIA untersucht ontogenetischen Spracherwerb und annotiert Episoden versuchsweise mit Omnizedenz-Symbolen.

## Gewünschte Änderung
Kanonische Bedeutungen, Symbolinventar, Version und Belegstellen für Avi/Nunc/Reso/Ori/Val/Ira/Kora/Lume prüfen. Trennen: philosophische Bedeutung, experimentelle Operationalisierung, ungeklärte Hypothesen. Einen versionierten Mapping-Vertrag als Vorschlag erarbeiten; keine automatische Änderung des philosophischen Kanons.

## Begründung
Fachliche Source-of-Truth-Grenzen wahren, experimentelle Befunde und philosophische/linguistische Kanonentscheidungen getrennt halten.

## Betroffene Repositories
- thomaspeterkueper/noxiagame
- thomaspeterkueper/omnizedenz.org
- thomaspeterkueper/mishkenaz.org

## Erwartetes Ergebnis
Dokumentierter, versionierter Mapping-Vorschlag mit Provenienz, Ungewissheiten und reproduzierbaren Prüffällen. Keine automatische produktive Kopplung.

## Hinweise
NOXIA-Ausgangspunkt: PR #598, docs/research/omnizedenz-ontogenesis-v0.1.md. Kanonische External Task nach ECO-ARC-0006.

## Erledigt

Status: done – Ökosystem-Kreislauf (Claude), 28.11.2026, Branch `claude/EXT-NOXIA-OMNI-20261106-001`.

## Umgesetzt

- Mapping-Vorschlag `docs/anschluesse/2026-11-28-noxia-ontogenese-symbol-mapping-v0.1.md` (`MAP:OMNI-NOXIA:ONTOGENESE:0.1.0`): kanonische Bedeutung, Status und Fundstelle je Symbol (Kanonstand `main`@`ec88b72`), Abgleich mit dem NOXIA-Prototyp, getrennt nach philosophischer Bedeutung, experimenteller Operationalisierung und offenen Hypothesen; Vertragsentwurf (nur lesende Annotation) und reproduzierbare Prüffälle PF-01 bis PF-07.
- Befund: Die NOXIA-Proxys für Avi, Nunc, Ori und Val fangen nur Nebenaspekte; Reso, Ira, Kora und Lume sind im Prototyp bereits richtig zurückhaltend. Kora (`[H]`, ethisches Kernprinzip) bleibt unoperationalisiert; ob es auf Lernvorgänge abgebildet werden soll, ist eine Kanonfrage für Thomas.
- Keine Änderung an `src/content/symbole/` und keine produktive Kopplung.
- Rückmeldung an NOXIA als Umschlag `.kueper/outbox/EXT-NOXIA-OMNI-20261106-001--NOXIA--ontogenese-symbol-mapping.json`.
- Fundstelle: Das NOXIA-Protokoll liegt nicht unter `docs/research/`, sondern unter `noxiagame/docs/design/prototypen/598-mehrzweck-objekte/` (PR #598 ohne Merge geschlossen).
