```statblock
name: Alpha Radroach
desc: "Cockroaches were a common pest in pre-War America, and after the bombs fell and brought about a nuclear apocalypse, not much changed. Dubbed as radroaches for their radioactive bite, these creatures are far larger than their ancestors but are still as much of a pest. Often infesting ruined buildings, rubbish heaps, and other dark, dank locations, they attack their prey by jumping at them and attacking with their pincers. While easy to deal with in small numbers, swarms can easily overwhelm the unprepared and devastate settlements if leftunchecked."
level: "13"
type: "Normal Creature"
keywords: "Mutated Insect"
xp: "10"
body_attr: 12
mind: 4
melee: "2"
guns: ""
other: "2"
hp: "8"
initiative: 16
modifier: "9"
defense: 2
ac: "2"
phys_dr: "6"
energy_dr: "0"
rad_dr: Immune
poison_dr: Immune
attacks:
  - name: "BITE: BODY + Melee (TN 14)"
    desc: "8 D6  [[Radioactive]] Physical damage"
special_abilities:
  - name: "ALPHA:"
    desc: "*Level:* The creature is one level higher than normal. Make the following changes:\n\n- Add +1 to the creature’s Body or Mind\n- Add +1 to one of the creature’s skills\n- Adjust Initiative in line with increased Body or Mind\n- Add +1 HP, or +2 if Body was increased\n- Add either +1 to one type of damage resistance on all locations, or +1 D6 to one attack\n\n*Special Abilities:* The creature gains the Aggressive and the Leader of the Pack abilities:\n\n*Aggressive:* The creature is quick to action when it senses prey. When the creature enters a scene, immediately generate 1 Action Point. If the creature is an ally, then this goes into the group pool. If the creature is an enemy, then it goes into the GM’s pool. \n\n*Leader of the Pack:* The creature leads a group of its kind. All Normal creatures of the same kind and lower level within Close range may re-roll 1d20 on all tests while this creature is still alive."
  - name: "IMMUNE TO RADIATION:"
    desc: "The radroach reduces all Radiation damage suffered to 0 and cannot suffer any damage or effects from radiation."
  - name: "IMMUNE TO POISON:"
    desc: "The radroach reduces all Poison damage suffered to 0 and cannot suffer any damage or effects from poison."
  - name: "LITTLE:"
    desc: "The radroach is smaller than most characters. The radroach’s normal HP is reduced to Body + ½ level (rounded up), but its Defense is increased by 1. Further, it is slain by any hit which inflicts an Injury."
  - name: "SNEAKY:"
    desc: "A radroach has a TN of 10 for Sneak tests, and rolls +1d20 on sneak attacks."
scavenge_rules:
  - name: "BUTCHERY:"
    desc: "Scavengers can butcher a dead radroach with a successful **END + Survival** test with a difficulty of 0.\n This yields:\n 1 portion of [[Radroach Meat]]."
skills:

```