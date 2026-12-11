# Pulse metrics: how Strain, Body age and the rings are worked out

All code is in `index.html`, in the block marked `Strain and Body age`.

## Strain (0 to 21)

WHOOP Strain is a 0 to 21 score of cardiovascular load. It grows with how high your heart rate goes and how long it stays there. It is logarithmic, so going from 10 to 20 is much harder than going from 0 to 10. WHOOP sets 21 as the score for a whole day spent at maximum heart rate. WHOOP does not publish its exact formula, so Pulse rebuilds a score with the same rules:

1. **Per-minute load (Banister TRIMP).** For each heart-rate sample, x = (HR − resting HR) / (max HR − resting HR).
   - Men: load = minutes × x × 0.64 × e^(1.92·x)
   - Women: load = minutes × x × 0.86 × e^(1.67·x)
2. **Only effort counts.** Samples under 20% of heart-rate reserve add nothing. That covers sitting, desk work and sleep. Gaps of more than 5 minutes between samples are treated as the strap not being worn.
3. **Log curve:** Strain = 21 × ln(1 + T/3) / ln(1 + 860/3), capped at 21 (T = the day's total load).

The curve was tuned so typical days land in WHOOP's published bands: Light 0 to 9, Moderate 10 to 13, Strenuous 14 to 17, All out 18 to 21. Checked with a 30-year-old man (resting 58, max 187):

| Day | Load | Strain |
|---|---|---|
| Lazy day (1 h light moving) | 15 | 6.7 |
| 40 min moderate run | 58 | 11.2 |
| 90 min football at 75% HRR | 183 | 15.3 |
| Match + 45 min gym | 241 | 16.3 |
| Marathon (3.5 h at 82% HRR) | 535 | 19.2 |
| 24 h at max HR | 6,286 | 21.0 |

- **Workout strain** is the same formula over just the workout window.
- **Zones** use WHOOP's 5 zones by % of max HR: zones 1 to 3 = 50 to 80% (moderate), zones 4 to 5 = 80% and up (hard).
- **Max HR** = 208 − 0.7 × age (Tanaka). Resting HR comes from Google Health's daily resting heart rate.
- **History:** Pulse saves each day's strain, zone minutes, steps, resting HR and body age at every sync (in `days` on the phone, last 200 days). Disconnect and Erase delete it.

## Body age

This follows the idea behind WHOOP Age, which looks at nine metrics: hours of sleep, sleep consistency, time in zones 1 to 3, time in zones 4 to 5, strength training, steps, VO₂max, resting heart rate and lean body mass. WHOOP's weights are not public, so Pulse uses its own, shown openly in the app:

**Body age = your age + the sum of the rows below**, limited to your age ± 15 and never under 18.

| Row | How | Years |
|---|---|---|
| Cardio fitness | VO₂max ≈ 15.3 × maxHR / restingHR (men; 14.5 women), the Uth heart-rate ratio method. Fitness age = the age at which that VO₂max is average in the HUNT 3 study (men 54.4 / 49.1 / 47.2 / 42.6 / 39.2 / 35.3 for ages 20s to 70+; women 43.0 / 40.0 / 38.4 / 34.4 / 31.1 / 28.3). Counts half the gap, because the estimate is about ±8% | ± up to 7 |
| Hours of sleep | 14-night average: under 6 h +1.5, under 7 h +0.75, 7 to 9 h −0.5, over 9 h +0.5 | |
| Sleep consistency | Spread of mid-sleep time, 5+ nights: ≤30 min −0.5, ≤60 min 0, ≤90 min +0.5, more +1 | |
| Daily steps | Average of the last 6 full days: 10k+ −1, 8k+ −0.5, 5k+ 0, under 5k +1 | |
| Zones 1 to 3 | This week: 150+ min −0.5, 75+ min 0, less +0.5 (WHO moderate guideline) | |
| Zones 4 to 5 | This week: 75+ min −0.5, 30+ min 0, less +0.5 (WHO vigorous guideline) | |
| Strength | Sessions this week: 2+ −0.5, 1 0, none +0.5 (WHO) | |
| BMI | 18.5 to 24.9: 0; 25 to 29.9: +0.5; 30+: +1.5; under 18.5: +0.5. Reads high for muscular athletes; Pulse has no lean-mass data | |

Resting heart rate is already inside VO₂max, so it is not counted twice. Body age is a motivation tool, not a medical test.

## Rings

| Ring | Fills to | Colour token |
|---|---|---|
| Outer: Strain | your strain target (Settings, default 12) | `--strain` |
| Middle: Steps | your step goal | `--acc` |
| Inner: Sleep | your sleep goal (Settings, default 8 h), last night | `--sl` |

## Sources

- WHOOP Strain scale and the 21 = 24 h at max HR limit: whoop.com/thelocker (How does WHOOP Strain work, Ask us anything: Strain)
- WHOOP Age nine metrics: WHOOP Podcast 323 and the Healthspan articles
- Banister TRIMP weighting: Morton, Fitz-Clarke & Banister 1990
- VO₂max from the heart-rate ratio: Uth et al., Eur J Appl Physiol 2004 (15.3, men); Uth 2005 (14.5, women)
- VO₂max norms: Loe et al., HUNT 3 Fitness Study, PLoS One 2013
