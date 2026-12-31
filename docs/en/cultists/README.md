# 01 · Cultists

[Home](../../../README.md) · [简体中文](../../zh-CN/cultists/README.md)

> Historical study: around early 2025 or earlier; assembled on 2026-12-31. Not all findings have been retested in the current version. Illustrated guides, map annotations, and evidence will be added gradually.

## 1. Research context

Cultists differ from ordinary bosses. Three friends and I spent roughly two weeks observing them during a high spawn-rate event, including a period with a 100% spawn rate. We cross-checked observations using in-game thermal optics, direct visual observation, and multiple observers watching different areas. Some spawning events coincided with frame drops or packet loss in that version, which helped us identify when to observe.

Key observations included seeing Cultists appear one after another after killing the Goons on Customs at night; simultaneous observations around 23:00; and cases where no Cultists appeared while players occupied a spawn area, but they appeared after those players left. Frame drops and packet loss are supporting signals only, not proof of spawning on their own.

Original posts and some footage were lost during device migration. The precise patch, event dates, sample counts and server mode remain to be confirmed. This is a retrospective gameplay study, not a description of the game's source code.

### Evidence labels

- **Observation**: personally witnessed or repeatedly observed according to the author's recollection; original records are not yet complete.
- **Inference**: an experience-based pattern, not rigorously tested statistically.
- **Hypothesis**: a possible explanation, not an established mechanism.
- **Retest pending**: not verified in the current version, or potentially changed.

## 2. Spawning and lifecycle

| ID | Historical finding or hypothesis | Status |
|---|---|---|
| C-S01 | The recorded window at the time was 23:00–05:00. Cultists could appear on raid entry at night or when the clock reached 23:00 during a raid started earlier. Later versions changed the window; retesting is needed. | Observation / inference |
| C-S02 | On a night Customs raid I directly witnessed Cultists appearing one after another after killing the Goons. Further encounters also featured Cultists appearing after a map boss died. | Observation |
| C-S03 | During the high spawn-rate event, observers watching separate areas witnessed spawning around 23:00, accompanied by packet loss. Packet loss alone is insufficient evidence. | Observation |
| C-S04 | Occupying the spawn area appeared to prevent actual spawning; delayed generation was observed after players left. The trigger, retry behavior and distance thresholds remain unknown. | Observation |
| C-S05 | We inferred that different events may perform separate probability checks; each point could spawn successfully once per raid, with one group on most maps and potentially two on Shoreline. Independence and batch counts lack formal statistics. | Inference |
| C-S06 | Whether the death of all other players can trigger an extra spawn event. | Hypothesis |
| C-S07 | Existing bosses might block Cultist spawns by occupying the area until death or departure; a separate death-triggered check is also possible. | Hypothesis |
| C-S08 | Initial spawn locations and final positions need not match. Glukhar has been observed moving toward his station after spawning, which is relevant context for coexistence. | Observation / to verify |

### Conceptual spawn model (not source code)

```mermaid
flowchart TD
    A["Clock enters window / night raid entry / boss death"] --> B["Possible spawn check"]
    B --> C{"Probability or other conditions met?"}
    C -->|No| D["No spawn on this check"]
    C -->|Yes| E{"Spawn area available?"}
    E -->|Yes| F["Cultists appear"]
    E -->|No| G["Possible waiting or retry"]
    G --> E
```

Whether boss death triggers a new independent roll or releases an existing occupancy condition still needs separate testing. The two explanations should not be treated as identical.

## 3. Non-combat behavior and aggression

| ID | Historical finding or hypothesis | Status |
|---|---|---|
| C-B01 | While inactive, Cultists could lie prone, make strange laughing sounds, and watch passing players. | Observation |
| C-B02 | Detecting a player did not necessarily cause immediate attack. Aiming or approaching could change their aggression; some approaches to players facing away led to poisoned knife attacks. | Observation |
| C-B03 | Without combat, a Cultist could follow a player for a while, give up, and return to its original hiding area. | Observation |
| C-B04 | After the Priest died, followers could enter a sustained highly aggressive state with continued targeting and attacks. Duration and range were not measured. | Observation |
| C-B05 | When a guard near the Priest died, distant Cultists were observed moving to fill positions near the Priest; deaths farther away did not necessarily cause the same response. | Observation |
| C-B06 | Some Cultists looted weapons from dead allies or bosses. Whether they actually used the recovered weapons remains unconfirmed. | Observation |
| C-B07 | Guard distribution appeared tied to the Priest and terrain, with repeatable formations. Preset templates and guard slots are explanatory models, not confirmed source code. | Inference / hypothesis |
| C-B08 | In versions with reduced bodily heat signatures, gear and weapons could still produce recognizable thermal outlines, depending on optics, background, and version. | Observation |
| C-B09 | Despite reduced footstep feedback, some surface-dependent audio could still be audible. Details may change by version. | Observation |
| C-B10 | Encounters with other boss groups were uncommon; historical observations included groups ignoring one another or occupying separate areas. This is not a statement of current faction rules. | Observation |

## 4. From encounters to understanding

We began with group observation and synchronized combat tests, then investigated guard replacement around the Priest, and later focused more on hiding, aggression, environmental audio and terrain. With repeated formation encounters, I gradually learned to infer the rough distribution of a group from one observed Cultist. This is experience-based, not proof that every raid uses an identical layout.

### Illustrated guides (planned)

Map-specific notes, comparisons between historical and current versions, screenshots, videos, formation diagrams and counterexamples will be added as available. No verifiable original map-position diagram is currently attached, so no fabricated screenshots or observation data are presented.

## 5. External references

See the [public reference index](../../../evidence/README.md). Community reports and guides provide cross-checks, not proof of every historical conclusion or priority of discovery.

## 6. Current-version retest checklist

- [ ] Record patch, mode, map, entry time, spawn time and conditions.
- [ ] Distinguish death-triggered checks, occupancy release and periodic retries.
- [ ] Test independence of event rolls and differences in spawn batches by map.
- [ ] Retest the Priest death and guard replacement behavior; record counterexamples.
- [ ] Compare thermal optics and versions of audio behavior.
- [ ] Add historical recordings and illustrated map guides with version labels.
