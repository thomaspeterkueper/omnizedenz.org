# NOXIA-Ontogenese × Omnizedenz-Symbole – Mapping-Vorschlag v0.1

Datum: 2026-11-28 · Status: **Vorschlag, keine Kanonänderung, keine produktive Kopplung**
Anlass: `external-tasks/done/EXT-NOXIA-OMNI-20261106-001.md`
Mapping-ID: `MAP:OMNI-NOXIA:ONTOGENESE:0.1.0`

## 1. Zweck und Grenzen

NOXIA erprobt, ob sich Episoden eines ontogenetischen Spracherwerbs von NPCs mit acht Omnizedenz-Symbolen annotieren lassen. Dieses Dokument gleicht die dort verwendeten Messzuordnungen mit den kanonischen Bedeutungen in `omnizedenz.org` ab und schlägt einen versionierten Vertrag für die Annotation vor.

Es gilt:

- Die Omnizedenz verantwortet die **philosophische Bedeutung** der Symbole. NOXIA verantwortet die **experimentelle Operationalisierung** und die Spielmechanik. Ein Mapping ist eine Übersetzung zwischen beiden, kein Beleg für die Bedeutung (vgl. `docs/symbolsprache-abgleich-2026-11-15.md`, Abschnitt „Erprobung bei NOXIA, ohne Ontologiebeweis“).
- Aus einer erfolgreichen Annotation folgt weder eine Grammatik noch NPC-Bewusstsein noch eine Bestätigung der Omnizedenz.
- Mishkenaz-Bezüge (Suffixe `-ira`, *Om-Kin* usw.) sind Querverweise der Symbolseiten, keine Messgrößen. Dieses Mapping verwendet sie nicht.
- Kanon- und Symbolfragen, die hier als offen markiert sind, entscheidet Thomas; dieses Dokument nimmt keine vorweg.

## 2. Provenienz

| Seite | Quelle | Stand |
|---|---|---|
| Omnizedenz-Kanon | `src/content/symbole/{avi,nunc,reso,ori,val,ira,kora,lume}.md` | `main` @ `ec88b7299b212961299629ff478d6529aa6ff661` (17.11.2026) |
| Laufender Symbolabgleich | `docs/symbolsprache-abgleich-2026-11-15.md` (Arbeitsabgleich, kein Kanonbeschluss) | dto. |
| NOXIA-Protokoll | `noxiagame/docs/design/prototypen/598-mehrzweck-objekte/omnizedenz-ontogenesis-v0.1.md` | `noxiagame` `main`, 28.11.2026 |
| NOXIA-Prototypcode | `…/598-mehrzweck-objekte/omnizedenzDevelopment.ts.txt` (`annotateEpisodes`, `assessHigherSymbols`) | dto.; als `.txt` abgelegt, nicht produktiv eingebunden |

Hinweis zur Fundstelle: Die Task nennt `docs/research/omnizedenz-ontogenesis-v0.1.md` und PR #598. PR #598 ist ohne Merge geschlossen; das Protokoll liegt heute unter dem oben genannten Prototypenpfad.

## 3. Abgleich je Symbol

Statusangaben aus den Symbolseiten: `[W]` = gesetzte Werkbedeutung der Symbolsprache, `[H]` = Hypothese. Bewertung des NOXIA-Proxys: **tragfähig** (fängt einen Kern der Bedeutung, mit Vorbehalt), **zu schwach** (fängt nur einen Nebenaspekt), **nicht operationalisiert** (NOXIA misst bewusst nichts).

| Symbol | Kanonische Bedeutung (Kurzform, Status, Ebene) | NOXIA v0.1 | Bewertung | Vorschlag v0.1 |
|---|---|---|---|---|
| ∅ Avi | Schöpferische Unbestimmtheit – Offenheit vor einer konkreten Festlegung. `[W]`, symbolsprache | Wort erstmals gehört (`unseen_word_potential`) | **zu schwach** – Neuheit ist nicht Unbestimmtheit; ein neues Wort kann sofort eindeutig gebunden werden | Avi markiert ein Wort, das gehört wurde, aber **noch keine stabile Szenenbindung** hat (Assoziation unter Schwelle oder auf mehrere Kandidaten verteilt). Erstes Hören allein: nur `novelty`, kein Avi |
| ◉ Nunc | Das dynamische Jetzt – wo Potenzial auf Handlung trifft; Lage verändert sich durch Handeln. `[W]` | jede protokollierte Episode (`episode_recorded`) | **zu schwach** – Nunc verlangt Handlung/Wahl, nicht bloßes Protokoll | Nunc nur für Episoden, in denen der Lerner **selbst handelt oder wählt** (eigene Äußerung, Zeigen, Antwort). Passive Episoden: `episode`, kein Nunc |
| ⇌ Reso | Wechselseitiges Antworten und Wahrnehmen in Beziehung; kein Wahrheits- oder Moraltest. `[W]`, ethik | Ko-Vorkommen von Wort, Szene und Aufmerksamkeit, ausdrücklich `observed: false` | **tragfähig als Vorbehalt** – NOXIA trennt Ko-Vorkommen korrekt von Resonanz | Reso erst bei **beobachteter Wechselseitigkeit**: Äußerung des Lerners → Antwort des Gegenübers → Anpassung des Lerners innerhalb derselben Interaktion. Ko-Vorkommen bleibt `cooccurrence` |
| ⟳ Ori | Wiederkehr von Prozessen auf verändertem Grund; Rekursion mit Gedächtnis. `[W]` | Wort kommt in späterer Episode wieder vor (`word_recurrence`) | **teilweise** – Wiederkehr ja, „veränderter Grund“ fehlt | Ori für Wiederkehr eines Wortes **in veränderter Szene oder veränderter Bedeutungsgewichtung**. Identische Wiederholung: `repetition`, kein Ori |
| ∇ Val | Entfaltung – Wachstum von Einfachheit zu Komplexität, ohne Verlust. `[W]` | vorhandene Assoziationsgewichte > 0, ausdrücklich nur Proxy | **zu schwach** – Gewichte zeigen Lernen, nicht Komplexitätszuwachs | Val für **Zunahme struktureller Komplexität** über Zeit (z. B. Mehrwortäußerungen, Generalisierung auf neue Kombinationen) bei Erhalt früherer Zuordnungen. Gewichte allein: `association` |
| ⟴ Ira | Rückkopplung und Selbstreflexion – bemerken, dass das eigene Wahrnehmen die Beziehung verändert. `[W]` | nicht operationalisiert | **richtig zurückhaltend** | Möglicher späterer Prüffall: Lerner erkennt und korrigiert **eigene** Fehlzuordnung ohne äußere Korrektur. Bis zu einem validierten Messverfahren `not_measured` |
| ⊕ Kora | Integration von Dissonanz – Konflikt als Information; Schatten Verschmelzung. **`[H]`**, ethik, Kernprinzip; Schärfung laut Abgleich 15.11. offen | nicht operationalisiert | **richtig zurückhaltend**; zusätzlich Ebenenwechsel (ethisches Kernprinzip → kognitiver Lernvorgang) | Keine Operationalisierung in v0.1. Falls später: Integration zweier widersprüchlicher Benennungen **unter Erhalt beider Unterscheidungen**; das Zusammenfallen zweier Kategorien wäre der Schatten (Verschmelzung), nicht Kora. Vor jeder Nutzung Rückfrage an die Omnizedenz |
| ∫ Lume | Verkörperung – Wissen, das durch Erleben zu gelebter Weisheit wird. `[W]`; Bildsprache laut Abgleich 15.11. zu prüfen | nicht operationalisiert | **richtig zurückhaltend** | Möglicher späterer Prüffall: Wort, das nachweisbar **durch eigenes Handeln** statt durch Beobachtung gelernt wurde (Vergleich Handlungs- vs. Beobachtungsepisoden). Keine Aussage über „Seele“ oder Weisheit |

## 4. Vorgeschlagener Vertrag (v0.1, nur Annotation)

```json
{
  "mapping_id": "MAP:OMNI-NOXIA:ONTOGENESE:0.1.0",
  "status": "proposal",
  "omnizedenz_ref": "omnizedenz.org@ec88b7299b212961299629ff478d6529aa6ff661",
  "mode": "read_only_annotation",
  "affects_learning": false,
  "symbols": {
    "Avi":  { "tag_when": "word_heard_without_stable_binding", "fallback_tag": "novelty", "evidence": "observed" },
    "Nunc": { "tag_when": "episode_with_learner_action", "fallback_tag": "episode", "evidence": "observed" },
    "Reso": { "tag_when": "observed_reciprocal_exchange", "fallback_tag": "cooccurrence", "evidence": "observed" },
    "Ori":  { "tag_when": "word_recurs_in_changed_scene", "fallback_tag": "repetition", "evidence": "observed" },
    "Val":  { "tag_when": "structural_complexity_increase_with_retention", "fallback_tag": "association", "evidence": "derived" },
    "Ira":  { "tag_when": null, "fallback_tag": "not_measured" },
    "Kora": { "tag_when": null, "fallback_tag": "not_operationalized", "requires_owner_decision": true },
    "Lume": { "tag_when": null, "fallback_tag": "not_measured" }
  },
  "rules": [
    "Jedes Tag trägt Symbol, Regel-ID, Mapping-Version und Episodenreferenz.",
    "Fallback-Tags sind neutrale Beobachtungen und tragen kein Omnizedenz-Symbol.",
    "Eine neue Mapping-Version überschreibt keine historischen Annotationen.",
    "Annotationen beeinflussen den Lerner nicht (Gruppe B des NOXIA-Protokolls)."
  ]
}
```

Der Vertrag ist ein Vorschlag. Übernimmt NOXIA ihn, liegt die Implementierung (Schwellenwerte, Episodenschema) in `noxiagame`; Änderungen an den Bedeutungsspalten laufen über einen Request an `omnizedenz.org`.

## 5. Reproduzierbare Prüffälle

Alle Fälle gehen von einem leeren Lexikon aus; Episoden in chronologischer Reihenfolge.

| ID | Episoden (Tag · Szene · Äußerung · Aufmerksamkeit · Handlung) | Erwartung v0.1 |
|---|---|---|
| PF-01 | 1 · {ball} · „ball“ · ball · keine | `novelty`, `episode`, `cooccurrence`; **kein** Avi (eindeutige Bindung: ein Szenenelement, Aufmerksamkeit darauf), **kein** Nunc, **kein** Reso |
| PF-02 | 1 · {ball, hund} · „wuff“ · keine · keine; 2 · {hund} · „wuff“ · hund · keine | Tag 1: Avi (keine stabile Bindung, zwei Kandidaten); Tag 2: Ori (veränderte Szene) |
| PF-03 | 1 · {ball} · „ball“ · ball · keine; 2 · {ball} · „ball“ · ball · keine | Tag 2: `repetition`, **kein** Ori (identische Szene) |
| PF-04 | 1 · {ball} · Lerner sagt „ball“ → Gegenüber antwortet „ja, ball“ → Lerner wiederholt | Nunc (eigene Handlung) und Reso (Wechselseitigkeit beobachtet) |
| PF-05 | 1–5 · Einzelwörter; 6 · „ball rot“ für eine nie gezeigte Kombination, frühere Zuordnungen erhalten | Val an Tag 6; bei Verlust früherer Zuordnungen kein Val |
| PF-06 | beliebige Episoden | Ira, Kora, Lume nie gesetzt; Ausgabe `not_measured` bzw. `not_operationalized` |
| PF-07 | Gegenversuch: Symbole zufällig zugeordnet | Auswertungsmetriken des Lerners unverändert (Gruppe B ≙ Baseline A) |

## 6. Offene Punkte

- **Kora** ist im Kanon `[H]` und wird nach dem Abgleich vom 15.11.2026 noch geschärft (geschütztes Nein, keine automatische Integration). Ob ein ethisches Kernprinzip überhaupt auf einen Lernvorgang abgebildet werden soll, ist eine Kanonfrage für Thomas.
- **Lume:** Trennung von Bildsprache und Behauptung steht im Abgleich vom 15.11.2026 noch aus; das Mapping verwendet nur den Handlungsaspekt.
- **Glossarversionierung** (historisch / aktuell / vorgeschlagen) existiert noch nicht; bis dahin referenziert der Vertrag den Commit von `main`.
- Schwellenwerte („stabile Bindung“, „veränderte Szene“) legt NOXIA fest und dokumentiert sie im eigenen Repository.

## 7. Weiteres Vorgehen

- NOXIA kann den Vorschlag prüfen und, falls gewünscht, in `annotateEpisodes`/`assessHigherSymbols` übernehmen. Ein Request an `noxiagame` liegt in `.kueper/outbox/` dieses Repositories bei.
- Keine Änderung an `src/content/symbole/`.
