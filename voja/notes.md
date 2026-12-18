# Voja playtest notes

## 2026-12-12 — Opening turns

The [spec](./spec.md) asks for Voja and three Elves by turn four, then an
attack by turn five. I manually played through ten generated hands from
[the local list](./deck.md). Five met the target. Four more could cast Voja
with fewer Elves. Hand 6 lacked red mana.

### Method

Multiplayer draw on turn one, no opponents or removal. First mulligan free,
then London mulligans to five. Kept two to four lands including land backs,
a potential green source and early acceleration (including conditional
ramp like Gyre Sage). The screen counted Thornspire Verge as potential
green and omitted Torgal. Kept the last five regardless. Hand 10 bottomed
Aura Shards and Inspiring Call. Fixed the next draws after searches for
comparison, assuming fetched cards come from outside those draws.

| Hand | Mulligans | Seven before bottoming | Draws T1 through T4 |
| --- | --- | --- | --- |
| 1 | 1 | Wood Elves, Plains, Champions of the Perfect, Yavimaya, Roaming Throne, Simulacrum Shaper, Fyndhorn Elves | Thornspire Verge, Forest, Temple Garden, Disciple of Freyalise // Garden of Freyalise |
| 2 | 0 | Champions of the Perfect, Sol Ring, Evolution Witness, Sunpetal Grove, Leaf-Crowned Visionary, Simulacrum Shaper, Windswept Heath | Fyndhorn Elves, Marwyn, Stomping Ground, Kutzil |
| 3 | 0 | Teferi's Protection, Elvish Mystic, Aura Shards, Cemetery Prowler, Disciple of Freyalise, Rootbound Crag, Blasphemous Act | Yavimaya, Plains, Forest, Maskwood Nexus |
| 4 | 1 | Goblin Anarchomancer, Sol Ring, Selfless Safewright, Canopy Vista, Joraga Treespeaker, Elvish Mystic, Arena of Glory | Yavimaya, Tolsimir, Maskwood Nexus, Rootbound Crag |
| 5 | 0 | Skyshroud Elf, The Great Henge, Shalai and Hallar, Sacred Foundry, Command Tower, Erode, Chandra's Ignition | Overgrown Farmland, Thornspire Verge, Forest, Farseek |
| 6 | 0 | Bramblewood Paragon, Goblin Anarchomancer, Sol Ring, Plains, Brushland, Bountiful Promenade, Erode | Boros Charm, Elvish Warmaster, Blasphemous Act, Heroic Intervention |
| 7 | 1 | Arid Mesa, Windswept Heath, Evolution Witness, Forest, Aura Shards, Farseek, Canopy Vista | Mountain, Rootbound Crag, Chandra's Ignition, Simulacrum Shaper |
| 8 | 0 | Mutable Explorer, Mountain, Spire Garden, Joraga Treespeaker, Farseek, Blasphemous Act, Plains | Annie Joins Up, Paradise Druid, Bountiful Promenade, Stomping Ground |
| 9 | 0 | The Great Henge, Bloom Tender, Overgrown Zealot, Finale of Devastation, Plains, Forest, Rockfall Vale | Kutzil, Boros Charm, Arid Mesa, Devoted Druid |
| 10 | 3 | Goblin Anarchomancer, Aura Shards, Sacred Foundry, Sol Ring, Inspiring Call, Heroic Intervention, Bramblewood Paragon | Karplusan Forest, Grand Warlord Radha, Beast Whisperer, Command Tower |

### Lines checked

| Hand | Current list through turn four | After proposed swaps |
| --- | --- | --- |
| 1 | Pass. Fyndhorn Elves, Wood Elves fetching Stomping Ground, Simulacrum Shaper, Voja. | Pass |
| 2 | Pass. Fetch Temple Garden, play Fyndhorn, then Marwyn and Simulacrum Shaper. | Pass |
| 3 | Miss. Mystic and Cemetery Prowler leave one Elf. | Pass. Dwynen's Elite after Mystic makes the third body. |
| 4 | Pass. Yavimaya and Mystic, then Treespeaker and Sol Ring. Maskwood Nexus on turn three makes Anarchomancer the third Elf on turn four before Voja. | Pass. Birchlore Rangers is already an Elf. |
| 5 | Miss. Skyshroud Elf and Shalai and Hallar leave two Elves. | Same |
| 6 | Miss. Warmaster and Paragon can make three Elves including a token, but there's no red. | Pass. Birchlore Rangers taps two Elves for red alongside Sol Ring and lands. |
| 7 | Miss. Farseek fixes mana but Evolution Witness is the only Elf. | Same |
| 8 | Pass. Level Treespeaker and cast Farseek on turn two. Play Paradise Druid and Mutable Explorer on turn three. | Pass |
| 9 | Pass. Bloom Tender, then Finale for Priest of Titania. Four lands, Tender and Priest pay for Devoted Druid and Voja on turn four. | Pass |
| 10 | Miss. Anarchomancer, Radha and Paragon include only two Elves. | Pass. Karplusan Forest casts Rangers, then Sol Ring and Paragon on turn two, Radha on three and Voja on four. |

The revised hands reached 8/10 with the same keeps. These swaps were chosen
after seeing the hands. Two improvements came from drawing the same slot.
Use a fresh sample before estimating the success rate. Each pass allows
Voja to attack on turn five without interference. These tests do not
measure protection, recovery, or turn 6–8 multiplayer wins.

### Changes to test

- Goblin Anarchomancer → Birchlore Rangers
- Cemetery Prowler → Dwynen's Elite
- All Will Be One → Allosaurus Shepherd
- Baeloth Barrityl, Entertainer → Champion of Lambholt

Only the first two swaps changed these ten outcomes. In fresh games, track
whether cutting Prowler hurts the draw engine, whether Champion gets the
team through blockers, and whether the last opponent falls by turn eight.
Record the first elimination separately. Repeat the removal and wipe tests
in the spec before trimming protection.
