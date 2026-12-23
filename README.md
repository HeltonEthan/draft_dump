# What a draft is worth in Deadlock

I measure how much every hero, duo and counter moves the chance of winning at the top level. The numbers come from **866,155 ranked matches** on the current patch, and I tested them on **537 games of Deadlock Night Shift teams** that the model never learned from.

**The weaker team won 40% of the time when its draft was at least 10 points better, and 16% when it was at least 10 points worse.**

![How often the weaker team won, by how good its draft was](charts/underdogs.png)

- **Points** are points of win chance. +5 turns an even game into 55/45.
- **Games of DNS teams** are 32 Deadlock Night Shift matches, plus the private games where at least four players from one DNS lineup were on the same side.
- **The weaker team** is the one with the worse results in its other games and the lower ranks.
- **±** is a 90% range.

[Team picks](#where-team-drafts-and-the-numbers-disagree) · [Hero strength](#hero-strength) · [Counters](#counters) · [Duos](#duos) · [All 44 hero sheets](heroes/README.md) · [Replacements](#when-your-pick-is-gone) · [Souls](#when-a-better-draft-pays-off) · [YFP vs C9](#example-yfp-against-c9) · [Can you trust it?](#can-you-trust-it) · [Contact](#want-to-see-more)

## Where team drafts and the numbers disagree

![Every hero by strength and by how often teams pick it](charts/team_picks.png)

- **Strong, but rarely picked** (strength, share of games): Baba (+5.9, 12%), Vyper (+5.8, 6%), Victor (+3.7, 2%) and Graves (+3.2, 3%). Some of them may just be banned a lot, which the match data doesn't show.
- **Weak, but picked a lot:** Pocket (−6.4, 41%), Mirage (−4.0, 44%), Mina (−3.6, 33%), Venator (−3.4, 68%) and Shiv (−2.6, 49%).
- **No sign that team favorites are secretly better in team play.** The ten heroes teams pick most compared with ranked are Mirage, The Doorman, Rem, Lady Geist, Solomon, Paige, Warden, Abrams, Venator and Pocket. They won 50.9% of their games, and the model expected 49.3%.
- **The same goes for Mina.** Her teams won 41 of 100 games (41.0%), and the model expected 41.7%.
- **Better teams hardly draft better.** When one team was clearly stronger, it had the better draft 54% of the time.

## Hero strength

![Strength of all 44 heroes with ranges and pick rates](charts/strength.png)

Strength is what a hero adds next to any teammates and against any enemies, when all players are equally good and have mastered their heroes. It isn't a win rate, because a win rate also depends on who plays the hero. Ranked pick rates are from Ascendant and up.

## Counters

These points come on top of both heroes' own strength.

| Counter | Points | What changes most when they meet |
| --- | ---: | --- |
| **Paradox** over Vindicta | +3.0 ± 0.3 | Damage: Paradox +4%, Vindicta −5% |
| **Vindicta** over Baba | +2.9 ± 0.4 | Damage: Vindicta +3%, Baba −4% |
| **Rat King** over McGinnis | +2.7 ± 0.4 | Damage: Rat King +2%, McGinnis −6% |
| **Paige** over Graves | +2.4 ± 0.3 | Damage: Paige +4%, Graves −4% |
| **Seven** over McGinnis | +2.4 ± 0.4 | Damage: Seven +1%, McGinnis −5% |
| **Baba** over Mo & Krill | +2.4 ± 0.4 | Damage: Baba +3%, Mo & Krill −3% |
| **Baba** over Apollo | +2.4 ± 0.4 | Damage: Baba +4%, Apollo −4% |
| **Vindicta** over Dynamo | +2.3 ± 0.3 | Damage: Vindicta +5%, Dynamo −1% |
| **Abrams** over Haze | +2.3 ± 0.3 | Damage: Abrams +2%, Haze −4% |
| **Haze** over Seven | +2.2 ± 0.3 | Damage: Haze +3%, Seven −2% |

The last column shows how each hero's numbers differ from its usual ones when the two meet, in won and lost matches alike.

## Duos

| Better together | Points | Worse together | Points |
| --- | ---: | --- | ---: |
| Paige + Silver | +2.0 ± 0.3 | Haze + Vyper | −2.9 ± 0.4 |
| Drifter + Solomon | +1.9 ± 0.4 | Haze + Wraith | −2.7 ± 0.4 |
| Silver + Solomon | +1.8 ± 0.4 | Paige + Solomon | −2.5 ± 0.4 |
| Billy + Solomon | +1.7 ± 0.4 | Nurse Harrow + Rem | −2.4 ± 0.7 |
| Haze + Solomon | +1.7 ± 0.4 | Abrams + Silver | −2.3 ± 0.4 |
| Haze + Paige | +1.7 ± 0.3 | Nurse Harrow + Paige | −2.3 ± 0.5 |
| Nurse Harrow + Vyper | +1.7 ± 0.4 | Billy + Silver | −2.2 ± 0.3 |
| Drifter + Paige | +1.7 ± 0.3 | Haze + Venator | −2.1 ± 0.4 |
| Seven + Silver | +1.5 ± 0.3 | Drifter + Silver | −2.0 ± 0.3 |
| Billy + Paige | +1.5 ± 0.3 | Vyper + Wraith | −2.0 ± 0.4 |

**Look up any hero:** the [hero sheets](heroes/README.md) show every teammate and every enemy, with ranges.

## When your pick is gone

![Map of the heroes, with lines between heroes that are alike](charts/alike.png)

Lines join heroes whose duos and counters look the same. If your pick is banned or taken, its neighbors fit the same teammates and fear the same enemies.

### Teammates only

![Map of the heroes, with lines between heroes that fit the same teammates](charts/alike_teammates.png)

Use this one to replace a hero in a lineup you have already started: neighbors work well and badly with the same teammates.

### Enemies only

![Map of the heroes, with lines between heroes that have the same matchups](charts/alike_enemies.png)

Use this one when you picked the hero to answer the other team: neighbors are good and bad against the same enemies. A hero without a line has no close match. All three maps show only the closest matches.

## When a better draft pays off

![Extra souls that come with a better draft, by minute](charts/souls.png)

At 25 minutes, a draft that is 10 points better comes with 2,400 ± 2,000 more souls for the team. In lane it brings nothing. At 10 minutes, teams with the better draft are even slightly behind.

## Example: YFP against C9

On December 9, in the NA finals of DNS #68, YFP beat C9 with two very lopsided drafts. Between equally good teams, the model gives YFP 71% in the first of these matches and 72% (± 4) in the second. This is the second:

| YFP | Brings | C9 | Brings |
| --- | ---: | --- | ---: |
| Dynamo | +8.0 | Lady Geist | +1.6 |
| Seven | +7.4 | Abrams | +1.1 |
| Warden | +1.3 | Rem | −0.3 |
| Apollo | +0.6 | Paradox | −2.2 |
| Silver | −0.1 | Mirage | −2.6 |
| Holliday | −2.1 | Pocket | −6.5 |

A hero brings its strength plus half of each of its duos and matchups. Add up both columns and the difference is about the edge of the draft.

One match proves nothing, so here is the bigger picture: across all 45 games of DNS teams with a draft edge of 20 points or more, the side with the better draft won 78%.

## Can you trust it?

| Tested on | Games | Side with the better draft won | The model said |
| --- | ---: | ---: | ---: |
| All games of DNS teams | 537 | 58.7% | 59.7% |

- **The edges are about the right size.** They were 1.08 ± 0.39 times as large as the model says they'd be, allowing for how strong both teams are. 1.00 would be exact.
- **DNS matches alone are too few to judge.** In the 32 I have, the side with the better draft won 16, and the model expected 19.
- **None of these games were used to build the model.** Each is scored with the finished model of its patch, which has also seen ranked matches that were played later.

### How it works

One model looks at all matches at once and splits every result into players and heroes. It knows each player's rank, games on the hero, total games and recent form, so a hero doesn't look strong just because good players pick it. Duos and counters are learned from results and from what changes in the match, such as damage and souls, when two heroes meet.

### Where to be careful

- **Ranked isn't team play.** The numbers are learned from ranked and tested on team games. There are too few team games to test strength (1.15 ± 1.11 times as large as stated on this patch) apart from duos and counters (−0.07 ± 1.43).
- **Heroes a point apart are tied.** Only 20,713 of the ranked matches are Ascendant or higher, so each strength is only known to about ± 1.2 points.
- **It doesn't know your players.** Someone's best hero can be worth more to them than the average says.
- **Bans and pick order** aren't recorded in private games.
- **Duos and counters are all there is, as far as I can see.** I searched for three-hero combos and found no sign of any. Hero strength changes a lot with rank. Letting duos and counters change with rank too didn't make the predictions better.

## Want to see more?

The full tool is private. It can:

- go through a draft one ban and pick at a time and show what the model would pick or ban,
- search the rest of a draft like a chess engine and show where it ends if both teams play it well,
- give more info about why any two heroes might work together or counter each other.

If you play for, coach or draft for a team and want to talk, message ethan32984 on discord.

---

Ranked matches from November 30 to December 22, 2026. Games of DNS teams since November 5, 2026, each scored with a model of its own patch. Match data from [deadlock-api.com](https://deadlock-api.com).
