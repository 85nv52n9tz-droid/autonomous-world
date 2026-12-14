# Autonomous World — historical civilisation design

Mobile-first living world, independent of Vice, no paid services. This document supersedes any futuristic setting assumptions. Start in Stone Age and progress through Bronze, Iron, Classical, Medieval, Renaissance, Industrial and Modern ages. Ages are per civilisation, not global timers; require discoveries, resources and infrastructure. Initial target 100 autonomous inhabitants, interactive terrain, local saves and pause/1x/2x/5x/10x controls. Characters have needs, skills, relationships and individual decisions. Build gathering, farming, construction, trade, diplomacy, population growth and technology incrementally. Player observes and optionally intervenes; no compulsory micromanagement. Historical ages are stylised gameplay abstractions, not exact historical chronology.

## Implementation order
1. Terrain, simulation clock, seeded world and mobile map.
2. Character needs, movement, gathering and survival.
3. Settlements, inventories, construction and farming.
4. Trade, factions, diplomacy and research prerequisites.
5. Age-specific buildings, tools and economic transitions.
6. Player inspection, optional interventions, statistics and save/load.
7. Automated invariant tests and playable alpha.

Use rule-based local simulation, no external inference or paid assets. Start with lightweight procedural graphics; improve art after core mechanics. Development agents follow AGENTS.md; independent persistent agents are not yet configured. Never edit Vice.
