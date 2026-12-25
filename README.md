# Mobile game product portfolio: Demir Ferit Lübiç

I'm in the final year of an engineering M.Sc. at Politecnico di Torino, and I work on mobile game product analysis: feature design, experiments and player retention. I also play puzzle games every day (Toon Blast level 2,024, Match Villains level 768).

## Toon Blast: a second chance after losing a Crown Rush streak

[Case study, notebook and charts](https://github.com/demirferitlubic/toon-blast-crown-rush-optimization)

One loss at the maximum Crown Rush tier takes away six boosters at once. I designed Comeback Assist, which gives a small boost on the next attempt, and asked whether it is worth building.

- With 5% of weekly players eligible, it brings half of the uplift I would ask for. At 10% it passes.
- A model of the streak rules suggests that 5% is too low, so the first step is to measure the real share.
- The A/B test assigns players after they decline the extra moves and needs 3,068 players to detect a +5 pp higher retry rate.

## Cookie Cats: should the first gate move from level 30 to level 40?

[Report, notebook and data](https://github.com/demirferitlubic/cookie_cats_case_study)

An analysis of a public A/B test with 90,189 players, in Python and Excel.

- Level 40 lowered day-7 retention by 0.82 pp (p = 0.0016), and the groups were unbalanced.
- 60% of that gap comes from players the gate could not have affected. The best estimate for the gate itself is 0.33 pp, and zero is possible.
- I would keep level 30, find the cause of the imbalance, and test again with players assigned when they reach the gate.

Independent projects, not affiliated with or endorsed by any company. No internal company data was used.
