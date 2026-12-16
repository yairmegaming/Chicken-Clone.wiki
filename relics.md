# Relics

Craft relics on the **Expeditions** tab using Academy Marks and Resonance Shards. Each relic can
be crafted once and permanently multiplies its stat:

| Relic | Marks | Shards | Effect |
| --- | ---: | ---: | --- |
| Essence Lens | 2 | 5 | +10% essence sale value |
| Courier Wayfinder | 3 | 10 | +10% courier trips per minute |
| Summoning Bell | 4 | 15 | +10% summoning-energy recovery |

Crafted relics survive realm advancement and ascension. Marks come from one-time academy
[milestones](https://github.com/yairmegaming/Chicken-Clone/wiki/milestones) and trial rewards; Shards come from
[expeditions](https://github.com/yairmegaming/Chicken-Clone/wiki/expeditions) and trial rewards.

An attempt snapshots relics owned by the main academy when it starts; later crafting does not change
that attempt. Relics cannot be crafted inside a trial academy.

## Relevant code

- [GameManager.cs](https://github.com/yairmegaming/Chicken-Clone/blob/master/Assets/Scripts/GameManager.cs): costs, crafting, and effects.
- [AcademyProgression.cs](https://github.com/yairmegaming/Chicken-Clone/blob/master/Assets/Scripts/AcademyProgression.cs): relic types and saved data.
