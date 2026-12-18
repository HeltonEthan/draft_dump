Overview:

KEEP IN MIND: This isn't by any means a fully technical detail of the model and numbers, just a general explanation of it and its results

Most recent test of model:

<img width="829" height="700" alt="image" src="https://github.com/user-attachments/assets/9a49c53c-371b-4087-9b40-a51330285195" />


These numbers and results all come from my statistical model of deadlock drafts, fitted on 594,192 ranked matches from the current patch (Nov 30 to Dec 16) and read at asc+. It measures how much every character, pair of teammates and each pair of matchups change the chance of winning. In 585 high elo scrims and tourney games, the draft edge the model predicted results at the same size it states.

The model goes through every available ranked game this patch and is designed to separate how much each win came from the players and how much from the characters. That covers every character on its own, every pair of teammates, and every character against one another. A character who is worth +5 points turns an even 50/50 game into a 55/45 game.


Accuracy on the ranked ladder:

On 2 days the model didn't see in fitting (The numbers in here are current, I last refitted 12/16/2026) on three different patches, it called the winner ~62.4% of ranked matches (tested on 59,631 ranked matches this patch). Its edges were the right size at all the ranks (real/stated 0.99 +- 0.02 overall). In other words, on those 60k matches, drafts the model put at 5 to 10 points ahead were expected to win 55.5% of the time and won 55.7% and drafts more than 15 points ahead expected to win 66.7% and won 66.5%.


Hero Strength at Asc+:

Dynamo is rated as the strongest hero and pocket as the weakest. The strength column in the character_strength file that list the entire rosters strengths, is by default asc+!! +- is the 90% range. The strength file also has a column with a character's "as played" value, with the teammates and opponents it have actually had this patch (because there is most definitely a soft form of role queue, making other characters play each other more or less). It is within 2.5 points of strength on every character, so who a character is drafted with doesn't explain why its strong or weak. Strength was seen to be the largest contributing factor of an individual character, its not the only tho as synergy and counter effects add up over the 11 other characters in the draft.


Pro and organized games:

In 585 high elo private lobbies this patch (scrims, league games, tourneys, dns matches), the models draft edge held at full size once the teams' rank gap was accounted for: 1.11 +- 0.25 times the stated edge.
Games: every full private-lobby game from Nov 30 to Dec 16: 12 players, 12 different characters, 15+ min, and a recorded winner. 585 of them had at least 10/12 players ranked and averaged asc+ and 244 averaged eternus.
Stronger teams usually drafted worse (according to the model)... ~2.7 points worse per rank of gap (The matchmaker is better at draft than pros?)! Organized teams also like to use a lot of characters the model rates as weak. Versus asc+ ranked, organized lobbies picked mirage 3x as often, and pocket, ven, paradox, and big blue about 1.5 to 1.8x as often. Seven, Vyper, and Haze are picked around half as often or less (don't have the ban data D:). TEAMS PLAYING THEIR FAVORITES DID NOT WIN MORE THAN THE MODEL EXPECTED!! (Theory: maybe the players who climbed on worse/ harder characters are the best players?)


The hero charts:

character_interactions have one picture per hero, at asc+:
Top: with each teammate. Points of win chance the pair adds beyond both characters' own strength, best to worst.
Bottom: against each enemy. Points for the hero beyond both strengths, above zero, the hero wins the matchup.
Shaded band: the 90% range. Where it crosses zero the model cant tell the effect from nothing.


The roles folder:

This folder has 3 network graphs called enemy, teammates_&_enemies, and teammates.png. These are similarity networks between character interactions. The similarity networks ultimately led to finding low rank decompositions of the hero interaction matrix interestingly enough! Some of the largest traits are the other files in the folder.


Limits to consider:

- This has been a WIP for about a month, and is by no means the final model, just one I thought was compelling enough to show the results of
- Thin data at the top
- Edges might be a little too large in top ranked games, have made efforts to fix this, and have made significant progress, however I still think its a little large and its still a WIP area
- it only knows averages, not your players. It assumes everyone has mastered every hero. Someone's best character can be worth more to them than the average says.
- Finished drafts only in pro games (limited ban data, and no set draft in ranked)
- Pairs only. Looked for any signs of higher order interactions, found none, but cannot rule out small ones.
- Only stuff in the repo for THIS PATCH (Nov 30 to Dec 16)


Maybe you'll find this interesting!

Dec 9th on the DNS #68 NA finals YFP upset C9 breaking their streak, interestingly, the model rates YFP's draft as having a 70% edge match 1 and 72% edge match 2, the largest edge seen out of all 585 organized matches, and the largest edge I've ever seen the model give in a DNS game in any patch!!

Match 1:

<img width="453" height="350" alt="image" src="https://github.com/user-attachments/assets/4cd5b48a-ec29-4509-9985-e77c70c2afaa" />

Match 2:

<img width="450" height="348" alt="image" src="https://github.com/user-attachments/assets/9be83110-79da-49f9-81dc-e696e02c1918" />


  Another Interesting fact:
  
HERO SYNERGIES DO NOT CHANGE WITH RANK (Observed synergies in brick ~= observed synergies asc+), WHEREAS HERO STRENGTH AND COUNTERS DO!! I suspect hero synergies have much MUCH less to do with specific abilities or playstyle and more so to do with how a character inherently influences game state, I believe this to also be the largest influencing factor of counters as well (*for the most part*, see look at paradox.png for funny graph)


  Note:
  
  The project is in a separate repo, its private. There are more tools that the project has that are not showcased here, like a drafting tool that uses the same algorithms as chess engines to play a draft each pick/ban at a time. Testing was extremely rigorous and is what my computer spent most of the time doing (mid desktop so not that much compute rip) :D


  Also, predictions based on aggregated win rates alone suck (some like 53% accuracy), and a model built around just aggregated win rate stats and aggregated win rate pairwise data was meh (capped at about 55% accuracy versus the every match model sitting at 62.4%), and guessing was no shit... ~50% accuracy
