# Element notes from the first version

Copied from the old game design document (`docs/GDD.md` at commit `56bbecc`). This is source material for the
new version, not a decided design: everything here is open to change. The last
section lists what the old game really did; where the notes above it disagree, that section is right.

## Elements and combinations

| Tier | Elements | How you get them |
|---|---|---|
| Main | Fire, Air, Mineral, Water, Earth (nature/plants) | Coming-of-age ceremony roll; later via story or special items |
| Rare | Light, Dark | Very rare ceremony roll; story or items |
| Man-made ("Arts") | Music, Art, others later | Not rolled. Story, mentors, or relics. Treated as a separate category so we can add more freely |

**Starting elements (proposed, all tunable in data):** exactly 1 guaranteed; ~15% chance of a 2nd; ~3% of a 3rd; ~2% for Light or Dark (own roll). Can be pushed toward "all elements" late game via story and items.

**Combinations.** Any 2 main elements produce a combined element. Ten pairs, defined in a data table:

| Pair | Combo | Pair | Combo |
|---|---|---|---|
| Fire + Water | Steam | Water + Mineral | Crystal / Brine |
| Fire + Air | Lightning / Storm | Air + Earth | Spore / Pollen |
| Fire + Earth | Ash / Ember | Air + Mineral | Sand / Dust |
| Fire + Mineral | Magma | Earth + Mineral | Amber / Petrify |
| Water + Air | Frost | Water + Earth | Swamp / Growth |

(Names are placeholders. Combo requires owning both elements, *or* hitting an enemy already affected by one element with the other.)

**Light / Dark are modifiers, not combos.** Combined with another element they add a buff (Light: heal, shield, reveal, cleanse) or a debuff (Dark: curse, drain, blind, fear).

**Element mastery** levels with use and unlocks passives and tiers of effect.

## Elements vs skills

- **Element** = an affinity from the world. Determines which damage types and passives you have, your mana flavor, and which skills you can *use*.
- **Skill** = a learned ability obtained, taught, found or inherited. Can be element-tagged (needs that affinity) or untagged (anyone can use).
- **Passives** can come from an element, a skill, or both.
- **Non-elementalists:** skills only. Two kinds for the player: **Sealed** (can never hold elements) and **Attunable** (can gain elements via item or story). NPCs can be either.

## Later additions

- **Born without elements.** The ceremony has an 8% chance of granting no element. Such characters
  are *attunable*: they learn the **martial** skill set (stamina-powered, physical, no element),
  tend to roll more traits, and can still gain elements later through items or story. *Sealed*
  characters get the same martial set but can never hold elements.
- **Element locking (Q):** lock up to 3 elements (needs two or more); LMB then fires one fused
  bolt hitting with each element in turn, so their combos trigger in a single shot, and is
  disabled until then. With no elements, Q is locked and LMB is a straight slash (melee classes)
  or a knife throw (ranged classes). Area skills are on F (level 5) and specials on R (reward).
- **Imbue (E):** a toggle. Coat your blade in your element(s) so slashes carry them (and set up
  combos). Ranged classes shoot with RMB only while imbued; the melee class (Vanguard) always
  slashes and uses elements through imbue, fused casts and abilities.
- **More combos:** *resonance* (3 hits of one element in a row) and martial *Rend* (3 physical
  hits in a row).
- **Attributes shape skills and elements:** Intellect drives spell damage, each element has a
  governing attribute that scales its status effects, and individual skills scale their size,
  speed, knockback or cooldown from an attribute.
- **More elements cost more.** A fused cast costs +30% mana per extra element and each hit is weaker. Q
  can lock every element you own (the fuse needs two). A blade holds only one imbued element. **Elemental
  Harmony** (the multi-element passive) now gives small bonuses but makes every spell cost 4% more per
  extra element.
- **Death costs elements; the story can end.** Dying with elements: lose one at random, and its mastery
  starts over. Dying with none: the character is gone and you create a new one.
- **Light and Dark** (the rare elements) now have four skills each, eleven combos with the main elements and with
  each other (Twilight), a resonance and monster variants from the second dungeon. They are gained from the
  second dungeon's bosses (Crypt Lich: Dark gem, Tide Titan: Light gem) or, rarely, at the ceremony.
- **Elements are different from one another.** Fire: heavy, bursts on impact. Water: cheap and fast, slows, wide pools. Air: the fastest bolt,
  pierces two, shoves. Mineral: slowest and hardest, stuns. Earth: a fan of three thorns, wide root ring. Light: near-instant piercing lance.
  Dark: slow homing bolt that drains life. The altar in the training grounds shows the numbers side by side.
- **Elemental variants (monsters).** A variant resists its own element and is weak to the one that beats it
  (water > fire > earth > water, mineral > air > mineral).

## Combos as built in the old game

Two different elements on one enemy:

| Pair | Name | Damage | Effect |
|---|---|---|---|
| Air + Earth | Spore | x1.2 | damage over time, 3.0 s |
| Air + Fire | Lightning | x1.6 | stun, 0.8 s |
| Air + Mineral | Sand | x1.2 | slow, 2.5 s |
| Air + Water | Frost | x1.3 | root, 1.5 s |
| Earth + Fire | Ash | x1.3 | damage over time, 3.0 s |
| Earth + Mineral | Amber | x1.2 | root, 1.8 s |
| Earth + Water | Growth | x1.2 | root, 1.2 s |
| Fire + Mineral | Magma | x1.5 | damage over time, 3.0 s |
| Fire + Water | Steam | x1.4 | takes +25% damage, 3.0 s |
| Mineral + Water | Crystal | x1.3 | stun, 0.7 s |
| Air + Light | Halo | x1.3 | stun, 0.8 s |
| Earth + Light | Bloom | x1.2 | root, 1.5 s |
| Fire + Light | Solar Flare | x1.6 | damage over time, 3.0 s |
| Light + Mineral | Gleam | x1.3 | takes +25% damage, 3.5 s |
| Light + Water | Dawn Mist | x1.3 | slow, 2.5 s |
| Air + Dark | Miasma | x1.3 | damage over time, 3.0 s |
| Dark + Earth | Blight | x1.3 | damage over time, 3.0 s |
| Dark + Fire | Hellfire | x1.6 | damage over time, 3.0 s |
| Dark + Mineral | Obsidian | x1.4 | stun, 0.8 s |
| Dark + Water | Abyss | x1.3 | root, 1.5 s |
| Dark + Light | Twilight | x1.8 | takes +25% damage, 4.0 s |

Three hits of the same element in a row (resonance):

| Element | Name | Damage | Effect |
|---|---|---|---|
| Fire | Blaze | x1.3 | damage over time, 3.0 s |
| Water | Drench | x1.2 | slow, 3.0 s |
| Earth | Overgrowth | x1.2 | root, 2.0 s |
| Air | Gale | x1.25 | stun, 0.7 s |
| Mineral | Fracture | x1.4 | takes +25% damage, 3.5 s |
| Light | Smite | x1.3 | stun, 0.8 s |
| Dark | Wither | x1.3 | damage over time, 3.0 s |
