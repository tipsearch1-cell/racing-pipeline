# Card review packet: Lingfield (AW), 2026-12-09

You are a racing form reviewer. Use ONLY this packet. For every race:

1. Start from each runner's MARKET chance (the sharp-weighted 09:00 price, in %).
2. Change a runner's chance ONLY where the card below gives a specific reason: recent form figures, a comment
   or spotlight line, official rating (OR) vs today's weight, days since last run, trainer's 14-day record,
   headgear or wind surgery first time, draw, trip/going/course clues in the comment, and the DATA lines
   (rebuilt form model, last three runs with figures, run style and race pace, finishing speed). Give a one-line reason
   that names the card fact. No reason on the card = no change. Do not use outside knowledge of the horses.
3. Keep changes moderate: normally within 0.67x to 1.5x of the market chance; never beyond 0.33x to 3x.
   Totals do not need to add to 100; they are rescaled afterwards.
   DATA lines come from our own models, not the card: "model" is a form-only win chance (it ignores the market, so
   treat it as one opinion, not the answer); "fig" is a performance figure (higher = better) for that past run - Flat and jumps (Hurdle/Chase/NH Flat)
   figures are on different scales, so only compare figures from the same code as today's race;
   "for"/"against" are derived facts (figures vs field, vs mark, pace fit, jumping errors, finishing speed).
4. Runners marked CHECK are the market favourite. Give a verdict, BET or SKIP, with a one-line reason:
   BET unless the card or the DATA lines give a specific reason to doubt the favourite (then lower its chance and SKIP).
   You do not need to do any price arithmetic; the price check (skip line shown) is applied afterwards.

Write valid JSON to the out path you were given, exactly this shape (use the exact race_id and horse_id values):
{"meeting": "lingfield_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:54 Lingfield (AW) | race_id rac_32307020980 | AWC Season 14 EBF Maiden Stakes (GBB Race)
Flat | Class 3 | 0m7f1y | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Sunday Slew (hrs_17395647031) | 2yo C | 133lb | OR - | draw 5 | jockey Kieran Shoemark | trainer Ed Walker (14d 1/15) | headgear - | last run 18 days | form 5 | MARKET 50.4% | 09:00 median 1.73 | Matchbook 1.78
    DATA: model 15.2% | style Unknown | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 7f Standard 5/12 fig 53
    DATA for: Best recent form figure 53, 6 lb above field average; Last-run finishing speed +3.3% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Catch Canary (hrs_17396642053) | 2yo C | 133lb | OR - | draw 6 | jockey Callum Hutchinson | trainer Andrew Balding (14d 3/29) | headgear - | last run - days | form - | MARKET 16.2% | 09:00 median 5.00 | Matchbook 5.90
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sadeed (hrs_17396668128) | 2yo C | 133lb | OR - | draw 7 | jockey Jack Callan | trainer Charles Hills (14d 1/4) | headgear - | last run - days | form - | MARKET 15.5% | 09:00 median 5.00 | Matchbook 6.80
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Force Field (hrs_17393789448) | 2yo C | 133lb | OR - | draw 1 | jockey Paddy Bradley | trainer Jim Boyle (14d 0/1) | headgear - | last run 18 days | form 75 | MARKET 7.3% | 09:00 median 10.00 | Matchbook 15.00
    DATA: model 20.3% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 15 Oct Brighton Flat 7f Good 7/12 fig 56; 21 Nov Lingfield (AW) Flat 7f Standard 5/12 fig 45
    DATA for: Best recent form figure 56, 9 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- My Boy Ronnie (hrs_65916816) | 2yo G | 133lb | OR - | draw 2 | jockey Kieren Fox | trainer Simon Pearce (14d 0/1) | headgear - | last run 15 days | form 6 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 46.00
    DATA: model 11.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Nov Lingfield (AW) Flat 6f Standard 6/10 fig 45
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here
- Pitcairn Island (hrs_17396667085) | 2yo G | 133lb | OR - | draw 3 | jockey Jack Doughty | trainer Marcus Tregoning (14d 0/1) | headgear - | last run - days | form - | MARKET 2.6% | 09:00 median 34.00 | Matchbook 40.00
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Deshaies (hrs_17393586063) | 2yo G | 133lb | OR - | draw 9 | jockey Luke Morris | trainer Oliver Cole (14d 0/2) | headgear - | last run 16 days | form 8 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 50.00
    DATA: model 10.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 23 Nov Wolverhampton (AW) Flat 6f Standard 8/12 fig 60
    DATA for: Best recent form figure 60, 13 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Nia Miss (hrs_17389269086) | 2yo F | 128lb | OR - | draw 4 | jockey George Wood | trainer Conrad Allen (14d 0/2) | headgear - | last run 15 days | form 7 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 90.00
    DATA: model 9.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Nov Lingfield (AW) Flat 6f Standard 7/10 fig 34
    DATA against: Best recent form figure 34, 13 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here
- Desert Move (hrs_65519643) | 2yo G | 133lb | OR 51 | draw 10 | jockey Tyler Heard | trainer Simon Dow (14d 0/1) | headgear - | last run 14 days | form 5580 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 290.00
    DATA: model 6.6% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 4 Jul Beverley Flat 5f Good To Firm 5/7; 14 Oct Kempton (AW) Flat 6f Standard / Slow 8/8 fig 24; 25 Nov Kempton (AW) Flat 8f Standard / Slow 13/14 fig 34
    DATA against: Best recent form figure 34, 13 lb below field average; Last-run finishing speed -2.8% vs that field (faded)
- Sueboys (hrs_17391763942) | 2yo F | 128lb | OR - | draw 8 | jockey Nicola Currie | trainer Ollie Sangster (14d 2/13) | headgear - | last run 58 days | form 089 | MARKET 0.6% | 09:00 median 170.00 | Matchbook 210.00
    DATA: model 3.9% | style Held up (led 8% of runs) | runs in data 3 | last 3: 4 Sep Kempton Flat 7f Standard To Slow 13/13; 23 Sep Kempton Flat 8f Standard To Slow 8/9; 12 Oct Kempton Flat 8f Standard To Slow 9/10
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here

## 12:24 Lingfield (AW) | race_id rac_32307022917 | AWC Trials Day - Lingfield 2nd Jan 2027 Novice Stakes (GBB Race)
Flat | Class 4 | 0m6f0y | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Public Affection (hrs_63810866) | 2yo G | 133lb | OR - | draw 9 | jockey Luke Morris | trainer Oliver Cole (14d 0/2) | headgear b (1st time) | last run 7 days | form 642 | MARKET 25.5% | 09:00 median 3.25 | Matchbook 3.75 | CHECK (skip line 3.09)
    DATA: model 22.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 22 Jun Windsor Flat 6.1f Good To Firm 6/13; 25 Jul Ascot Flat 6f Good To Firm 4/9; 2 Dec Southwell (AW) Flat 6f Standard 2/9 fig 68
    DATA for: Best recent form figure 68, 22 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly); First-time headgear
- The Honey Thief (hrs_62168267) | 2yo G | 133lb | OR - | draw 6 | jockey Kieran Shoemark | trainer Archie Watson (14d 1/5) | headgear - | last run 46 days | form 6 | MARKET 23.1% | 09:00 median 3.75 | Matchbook 3.95
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Persian Coast (hrs_17392615030) | 2yo F | 128lb | OR 70 | draw 4 | jockey Laura Pearson | trainer Kevin Philippart de Foy (14d 0/4) | headgear - | last run 14 days | form 43 | MARKET 19.6% | 09:00 median 4.33 | Matchbook 4.70
    DATA: model 26.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 16 Nov Wolverhampton (AW) Flat 6f Standard 4/13 fig 64; 25 Nov Newcastle (AW) Flat 6f Standard 3/8 fig 74
    DATA for: Best recent form figure 74, 28 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Kahala Heat (hrs_17396312465) | 2yo F | 128lb | OR - | draw 3 | jockey Jack Callan | trainer George Boughey (14d 3/23) | headgear - | last run - days | form - | MARKET 18.3% | 09:00 median 4.33 | Matchbook 5.30
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- The Dark Prince (hrs_17395027489) | 2yo G | 133lb | OR - | draw 2 | jockey Alistair Rawlinson | trainer Stuart Williams (14d 1/8) | headgear - | last run 34 days | form 7 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 21.00
    DATA: model 7.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Nov Southwell (AW) Flat 7f Standard 7/9 fig 47
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Babybojangles (hrs_17396669171) | 2yo C | 133lb | OR - | draw 10 | jockey Cieren Fallon | trainer Adam Kirby (14d 2/16) | headgear h (1st time) | last run - days | form - | MARKET 2.5% | 09:00 median 34.00 | Matchbook 46.00
    DATA: model 6.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Brigand (hrs_17394667654) | 2yo C | 133lb | OR - | draw 8 | jockey Paddy Bradley | trainer Jim Boyle (14d 0/1) | headgear - | last run 21 days | form 76 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 48.00
    DATA: model 4.3% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 30 Oct Newmarket Flat 6f Good To Soft 7/7 fig 40; 18 Nov Kempton (AW) Flat 6f Standard / Slow 6/12 fig 42
    DATA against: Best recent form figure 42, 4 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Starman Waiting (hrs_17394671826) | 2yo G | 133lb | OR - | draw 5 | jockey George Wood | trainer George Scott (14d 0/1) | headgear - | last run 18 days | form 89 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 70.00
    DATA: model 10.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 30 Oct Newmarket Flat 7f Good To Soft 8/10 fig 34; 21 Nov Lingfield (AW) Flat 7f Standard 9/12 fig 37
    DATA against: Best recent form figure 37, 9 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Potters Liberty (hrs_64167957) | 2yo G | 133lb | OR - | draw 7 | jockey Tyler Heard | trainer Simon Dow (14d 0/1) | headgear h (1st time) | last run 223 days | form 7 | MARKET 1.2% | 09:00 median 81.00 | Matchbook 80.00
    DATA: model 4.1% | style Unknown | runs in data 1 | last 3: 30 Apr Lingfield Flat 6f Standard 7/7
    DATA for: First-time headgear
    DATA against: Returns from a 223-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Harriet Vane (hrs_64967994) | 2yo F | 128lb | OR - | draw 1 | jockey Nicola Currie | trainer Michael Attwater (14d 0/4) | headgear - | last run 21 days | form 00 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 260.00
    DATA: model 3.5% | style Unknown | runs in data 2 | last 3: 23 May Windsor Flat 6.1f Good To Firm 12/12; 18 Nov Kempton (AW) Flat 6f Standard / Slow 11/11 fig 10
    DATA against: Best recent form figure 10, 36 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 12:54 Lingfield (AW) | race_id rac_32307024854 | Midnite Ain't Your Grandad's Bookie Handicap Stakes
Flat | Class 6 | 1m4f0y | going Standard | AW | 14 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Eighty Eight (hrs_25825541) | 7yo G | 133lb | OR 57 | draw 4 | jockey Cieren Fallon | trainer James Owen (14d 4/39) | headgear - | last run 16 days | form 339213 | MARKET 31.0% | 09:00 median 2.62 | Matchbook 2.72
    comment: He has run over today's trip and going before, though he carries 133 lb.
    DATA: model 32.8% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 2/10 fig 53; 5 Nov Chelmsford (AW) Flat 10f Standard 1/13 fig 62; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 3/12 fig 63
    DATA for: Best recent form figure 63, 13 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Alembic (hrs_62779374) | 3yo G | 127lb | OR 55 | draw 13 | jockey Luke Morris | trainer Sir Mark Prescott Bt (14d 0/2) | headgear p (1st time) | last run 40 days | form 76748 | MARKET 18.3% | 09:00 median 4.00 | Matchbook 5.00
    comment: Alembic is yet to win in his last five, with an eighth last time out and a fourth two starts back his best finish, though he has run on today's going and returns after 40 days off.
    DATA: model 12.1% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 13 Apr Newcastle Flat 8f Standard 7/8; 19 Oct Southwell (AW) Flat 8f Standard 4/14 fig 56; 30 Oct Newcastle (AW) Flat 10f Standard 8/14 fig 48
    DATA for: Best recent form figure 56, 6 lb above field average; First-time headgear
- Goldfinder (hrs_59710728) | 3yo G | 131lb | OR 59 | draw 14 | jockey Kieran Shoemark | trainer Patrick Chamings (14d 1/3) | headgear v (1st time) | last run 35 days | form 250249 | MARKET 15.1% | 09:00 median 5.00 | Matchbook 6.00
    comment: The risk is a ninth last time out and a 35-day break, while he carries 131 lb.
    DATA: model 13.2% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 9 Sep Kempton Flat 11f Standard To Slow 2/12; 5 Oct Wolverhampton Flat 12.2f Standard 4/11; 4 Nov Kempton (AW) Flat 12f Standard / Slow 9/14 fig 56
    DATA for: Best recent form figure 56, 6 lb above field average; Official rating 59, 6 lb above field average; First-time headgear
- The Bay Warrior (hrs_21938392) | 8yo G | 133lb | OR 57 | draw 9 | jockey Rose Dawes(3) | trainer Mark Usher (14d 0/10) | headgear p | last run 23 days | form 427206 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 12.00
    comment: The Bay Warrior has been in the frame twice in his last six, finishing second three starts back and again five starts back, and he has run over today's trip and going before. A sixth last time out and a lack of a win in that spell temper the appeal, though 23 days since his last run keeps him fresh enough.
    DATA: model 8.6% | style Prominent (led 38% of runs) | runs in data 10 | last 3: 3 Sep Lingfield Flat 10f Standard 2/7; 23 Sep Kempton Flat 11f Standard To Slow 10/14; 16 Nov Wolverhampton (AW) Flat 12f Standard 6/11 fig 53
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -2.1% vs that field (faded); Carries 6 lb more than average; Aged 8, older than most of this field
- Perzaaneh (hrs_58844023) | 4yo F | 133lb | OR 57 | draw 8 | jockey Callum Hutchinson | trainer Patrick Chamings (14d 1/3) | headgear h | last run 18 days | form 6876 | MARKET 5.3% | 09:00 median 13.00 | Matchbook 19.00
    comment: Perzaaneh has finished sixth, seventh, eighth and sixth in her last four starts, so she is yet to win in that spell, though she has run over today's trip and going and comes back after just 18 days.
    DATA: model 1.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 7 Oct Kempton Flat 11f Standard To Slow 8/8; 26 Oct Kempton (AW) Flat 12f Standard / Slow 7/9 fig 48; 21 Nov Lingfield (AW) Flat 12f Standard 6/12 fig 56
    DATA for: Best recent form figure 56, 6 lb above field average
    DATA against: Poor recent finishing positions; Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Soy Loco (hrs_49389144) | 4yo G | 134lb | OR 58 | draw 7 | jockey Paddy Bradley | trainer Simon Dow (14d 0/1) | headgear h (1st time) | last run 18 days | form 550-08 | MARKET 4.8% | 09:00 median 13.00 | Matchbook 24.00
    DATA: model 4.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 4 Nov Kempton (AW) Flat 8f Standard / Slow 13/13; 21 Nov Lingfield (AW) Flat 12f Standard 8/12 fig 56
    DATA for: Best recent form figure 56, 6 lb above field average; Official rating 58, 5 lb above field average; First-time headgear
    DATA against: Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Opal Rose (hrs_40859595) | 5yo M | 122lb | OR 46 | draw 11 | jockey Jack Callan | trainer Joe Tickle (14d 0/7) | headgear h | last run 20 days | form 707 | MARKET 4.2% | 09:00 median 17.00 | Matchbook 25.00
    comment: Opal Rose is hard to fancy, having finished seventh last time out, unplaced two starts back and seventh three starts back, and she is yet to win in that spell.
    DATA: model 1.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 9 Oct Kempton Flat 8f Standard To Slow 7/10; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 10/10 fig 29; 19 Nov Lingfield (AW) Flat 8f Standard 7/9 fig 37
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 37, 13 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 46, 7 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Beachborough Girl (hrs_45855257) | 4yo F | 135lb | OR 59 | draw 12 | jockey Dylan Hogan | trainer Julia & Shelley Birkett (14d 0/0) | headgear tp | last run 16 days | form 271580 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 32.00
    comment: The risk is a slide since, unplaced last time out and an eighth two starts back, under 135 lb.
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 9 | last 3: 16 Jun Wolverhampton Flat 9.5f Standard 5/11; 4 Nov Kempton (AW) Flat 8f Standard / Slow 8/13 fig 49; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 12/12 fig 28
    DATA for: Official rating 59, 6 lb above field average
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Carries 8 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Private Project (hrs_53294493) | 3yo F | 121lb | OR 49 | draw 1 | jockey Kieran O'Neill | trainer Pat Phelan (14d 0/0) | headgear - | last run 25 days | form 931637 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 36.00
    comment: Fitness is no issue for Private Project, back after 25 days with a third two starts back and a win four starts back, and she has run over today's trip and going.
    DATA: model 5.4% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 6 Oct Brighton Flat 9.9f Good To Firm 3/9; 15 Oct Brighton Flat 10f Good 7/11 fig 44; 14 Nov Windsor Hurdle 16f Good 10/14
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 44, 6 lb below field average
- Monks Mead (hrs_35513611) | 5yo G | 121lb | OR 45 | draw 15 | jockey Tyler Heard | trainer Mark Usher (14d 0/10) | headgear - | last run 34 days | form 434668 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 50.00
    comment: Monks Mead is hard to fancy, having finished eighth last time out and sixth, sixth in the two runs before that, so he is yet to win in his last six starts.
    DATA: model 3.6% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 24 Aug Brighton Flat 8f Good To Firm 6/9; 6 Oct Brighton Flat 9.9f Good To Firm 6/9; 5 Nov Chelmsford (AW) Flat 10f Standard 8/13 fig 42
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 42, 8 lb below field average; Official rating 45, 8 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions
- Pure Theory (hrs_43507429) | 4yo F | 121lb | OR 45 | draw 3 | jockey Oliver Carmichael(5) | trainer Stephanie Cassidy (14d 0/0) | headgear p | last run 22 days | form 056727 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 85.00
    comment: Pure Theory is winless in her last six, beaten into seventh last time out, and only a second two starts back stands out in a modest run of form.
    DATA: model 1.4% | style Midfield (led 29% of runs) | runs in data 12 | last 3: 15 Aug Lingfield Flat 10f Standard 7/8; 10 Sep Lingfield Flat 12f Standard 2/9; 17 Nov Southwell (AW) Flat 12f Standard 7/9 fig 34
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 34, 16 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 45, 8 lb below field average; Last-run finishing speed -2.4% vs that field (faded)
- Katalyst (hrs_54027176) | 3yo F | 130lb | OR 58 | draw 5 | jockey Ryan Kavanagh(3) | trainer William Muir & Chris Grassick (14d 0/5) | headgear b | last run 9 days | form 917700 | MARKET 1.5% | 09:00 median 34.00 | Matchbook 180.00
    comment: Katalyst, a winner five starts back, has been unplaced in her last two and a seventh three starts back, though she's quick back after nine days and has run over today's trip and going.
    DATA: model 4.6% | style Midfield (led 5% of runs) | runs in data 13 | last 3: 26 Oct Kempton (AW) Flat 11f Standard / Slow 7/10 fig 51; 4 Nov Kempton (AW) Flat 12f Standard / Slow 12/14 fig 30; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 11/11 fig 19
    DATA for: Official rating 58, 5 lb above field average
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Last-run finishing speed -3.9% vs that field (faded); Poor recent finishing positions
- Sporty Socks (hrs_52742172) | 3yo F | 117lb | OR 45 | draw 6 | jockey Laura Pearson | trainer William Stone (14d 1/3) | headgear - | last run 140 days | form 53-766 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 140.00
    comment: Sporty Socks is winless in her last five, with sixth-place finishes in her last two outings and a layoff of 140 days to shake off, so she is hard to fancy.
    DATA: model 1.8% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 28 Apr Yarmouth Flat 10.1f Good 7/10; 2 Jul Yarmouth Flat 8f Good To Firm 6/7; 22 Jul Leicester Flat 8.2f Good To Firm 6/6
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 45, 8 lb below field average; Poor recent finishing positions; Returns from a 140-day break
- Liberty Bird (hrs_40819695) | 4yo F | 122lb | OR 46 | draw 2 | jockey Tom Kiely-Marshall(3) | trainer James Evans (14d 0/3) | headgear - | last run 34 days | form P79740 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 190.00
    comment: Winless in her last six, Liberty Bird was unplaced last time out after a fourth two starts back, though she has run over today's trip and going before and is 34 days fresh.
    DATA: model 2.9% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 29 Sep Wolverhampton Flat 8.6f Standard 7/8; 15 Oct Southwell (AW) Flat 8f Standard 4/14 fig 48; 5 Nov Chelmsford (AW) Flat 10f Standard 10/14 fig 27
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 46, 7 lb below field average

## 1:24 Lingfield (AW) | race_id rac_32307026791 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 6 | 1m7f170y | going Standard | AW | 7 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Notable Charm (hrs_52709706) | 3yo G | 126lb | OR 53 | draw 4 | jockey Tyler Heard | trainer Marcus Tregoning (14d 0/1) | headgear b | last run 17 days | form 645231 | MARKET 26.4% | 09:00 median 3.25 | Matchbook 3.60 | CHECK (skip line 3.09)
    DATA: model 20.2% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 21 Sep Wolverhampton Flat 16.5f Standard 2/5; 29 Sep Wolverhampton Flat 16.5f Standard 3/11; 22 Nov Lingfield (AW) Flat 16f Standard 1/8 fig 55
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Calshot Spit (hrs_37446850) | 6yo G | 138lb | OR 60 | draw 7 | jockey Rose Dawes(3) | trainer Sheena West (14d 0/2) | headgear - | last run 8 days | form 8/9224 | MARKET 23.6% | 09:00 median 3.50 | Matchbook 4.20
    comment: Calshot Spit comes here sharp after eight days off, with a fourth last time out and a second two starts back, and he has run over today's trip and going before.
    DATA: model 32.6% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 3 Nov Lingfield Hurdle 19.5f Good 4/9 fig 101; 22 Nov Lingfield (AW) Flat 16f Standard 2/8 fig 62; 1 Dec Kempton (AW) Flat 16f Standard / Slow 4/12 fig 58
    DATA for: Best recent form figure 62, 11 lb above field average; Official rating 60, 8 lb above field average; Course: prominent racers have won 1.3× their fair share at 16f here
    DATA against: Carries 9 lb more than average
- Stitching Wheel (hrs_45126039) | 4yo F | 130lb | OR 52 | draw 3 | jockey Luke Morris | trainer James Owen (14d 4/39) | headgear t | last run 13 days | form 125654 | MARKET 23.5% | 09:00 median 3.75 | Matchbook 4.00
    comment: Fourth last time out and fit after just 13 days, Stitching Wheel has run over today's trip and going, but she has finished fifth, sixth and fifth before that and won six starts back.
    DATA: model 12.9% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 6 Oct Southwell Flat 14.1f Standard 6/11; 17 Oct Catterick Flat 14f Good 5/10 fig 50; 26 Nov Chelmsford (AW) Flat 13.5f Standard 4/13 fig 50
- Beggarman (hrs_20471976) | 9yo G | 128lb | OR 50 | draw 6 | jockey Callum Hutchinson | trainer Hughie Morrison (14d 1/8) | headgear - | last run 13 days | form 240877 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.40
    DATA: model 8.8% | style Held up (led 5% of runs) | runs in data 8 | last 3: 22 Oct Southwell (AW) Flat 14f Standard 8/12 fig 51; 7 Nov Southwell (AW) Flat 16.5f Standard 7/10 fig 46; 26 Nov Chelmsford (AW) Flat 13.5f Standard 7/13 fig 48
    DATA against: Poor recent finishing positions; Aged 9, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Everest (hrs_41845643) | 7yo M | 130lb | OR 52 | draw 1 | jockey Kieran Shoemark | trainer Jamie Moore & Josh Moore (14d 7/34) | headgear p | last run 15 days | form 317242 | MARKET 10.2% | 09:00 median 8.00 | Matchbook 10.00
    comment: Everest arrives in fine fettle, second last time out and 15 days fresh, with a second and a fourth in her last three runs, and she has run over today's trip and going before. The main risk is a hefty 130 lb, which could stretch her against these.
    DATA: model 16.9% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 13 Jun Bath Flat 17.1f Good 2/8; 3 Nov Lingfield Hurdle 16f Good 4/9 fig 93; 24 Nov Southwell Hurdle 16f Good 10/14
    DATA for: Trainer 21% wins (7/34), last 14 days
- Abila (hrs_55882344) | 4yo F | 124lb | OR 45 | draw 2 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 1/22) | headgear - | last run 13 days | form 506678 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    comment: Abila is hard to fancy, beaten in all her last six starts and finishing eighth last time out, with a trainer who is out of form at one winner from 22.
    DATA: model 3.3% | style Held up (led 3% of runs) | runs in data 6 | last 3: 25 May Leicester Flat 11.8f Good To Firm 6/7; 25 Jun Leicester Flat 11.8f Good To Firm 7/8; 26 Nov Chelmsford (AW) Flat 13.5f Standard 8/13 fig 39
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 39, 12 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 45, 7 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Lunar Power (hrs_22523613) | 8yo G | 128lb | OR 50 | draw 5 | jockey Charlie Tucker(7) | trainer Laura Mongan (14d 0/1) | headgear p | last run 64 days | form -56779 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 140.00
    comment: The risk is a 64-day absence and a run of finishes sliding the wrong way.
    DATA: model 5.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 18 May Lingfield Flat 16.3f Good 7/10; 6 Jul Lingfield Flat 12f Standard 7/9; 6 Oct Brighton Flat 11.9f Good To Firm 9/9
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Poor recent finishing positions

## 1:54 Lingfield (AW) | race_id rac_32307028728 | AWC Finals Day At Newcastle 26th March Handicap Stakes
Flat | Class 6 | 0m7f1y | going Standard | AW | 12 runners | rating band 0-60 | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Barry The Worm (hrs_53081427) | 3yo G | 130lb | OR 55 | draw 5 | jockey Alistair Rawlinson | trainer Edward Smyth-Osbourne (14d 0/2) | headgear - | last run 19 days | form 614223 | MARKET 22.1% | 09:00 median 3.75 | Matchbook 4.20 | CHECK (skip line 3.56)
    DATA: model 16.8% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 27 Oct Wolverhampton (AW) Flat 6f Standard 2/12 fig 57; 3 Nov Wolverhampton (AW) Flat 7f Standard 2/11 fig 57; 20 Nov Wolverhampton (AW) Flat 6f Standard 3/13 fig 57
    DATA for: Best recent form figure 57, 9 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Chapman's Peak (hrs_55978566) | 3yo G | 135lb | OR 60 | draw 4 | jockey Kieran Shoemark | trainer Ed Dunlop (14d 3/7) | headgear - | wind surgery | last run 16 days | form 842308 | MARKET 15.2% | 09:00 median 5.00 | Matchbook 6.40
    comment: Chapman's Peak has been in the frame before, a second four starts back and a third three starts back, but he's slipped to an eighth last time out and is winless in his last six.
    DATA: model 13.7% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 2 Sep Kempton Flat 7f Standard To Slow 3/6; 23 Sep Kempton Flat 7f Standard To Slow 13/13; 23 Nov Wolverhampton (AW) Flat 7f Standard 8/11 fig 53
    DATA for: Best recent form figure 53, 5 lb above field average; Official rating 60, 7 lb above field average; Trainer 43% wins (3/7), last 14 days
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 6 lb more than average
- Tie Fighter (hrs_54712280) | 3yo G | 133lb | OR 58 | draw 2 | jockey Paddy Bradley | trainer Simon Dow (14d 0/1) | headgear - | last run 44 days | form 748563 | MARKET 13.7% | 09:00 median 6.00 | Matchbook 6.80
    comment: Tie Fighter bounces in off a third last time out, and he has run over today's trip and going before, though he is yet to win in his last six starts.
    DATA: model 12.7% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 25 Aug Lingfield Flat 7f Standard 5/8; 12 Sep Lingfield Flat 7f Standard 6/9; 26 Oct Kempton (AW) Flat 6f Standard / Slow 3/12 fig 68
    DATA for: Best recent form figure 68, 20 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped)
- Two And Two (hrs_59609830) | 3yo F | 135lb | OR 60 | draw 1 | jockey Luke Morris | trainer Simon Hodgson (14d 0/4) | headgear - | last run 15 days | form 574861 | MARKET 13.4% | 09:00 median 5.50 | Matchbook 7.80
    comment: Two And Two arrives fresh from a win last time out just 15 days ago, and she has run over today's trip and going before, so there is plenty to like. The risk is a patchy record behind that success, with a sixth and an eighth in the two runs before it, while she carries 135 lb from stall one.
    DATA: model 14.4% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 29 Oct Bath Flat 5f Soft 8/15 fig 57; 19 Nov Lingfield (AW) Flat 7f Standard 6/13 fig 54; 24 Nov Lingfield (AW) Flat 7f Standard 1/11 fig 57
    DATA for: Best recent form figure 57, 9 lb above field average; Official rating 60, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Pimentel (hrs_55794977) | 3yo F | 130lb | OR 55 | draw 9 | jockey Jack Doughty | trainer Marcus Tregoning (14d 0/1) | headgear - | last run 15 days | form -62376 | MARKET 9.2% | 09:00 median 9.00 | Matchbook 10.00
    comment: Pimentel is winless in her last five, though a third three starts back and a second four starts back show she can get involved, and she has run over today's trip and going. Sixth last time out and carrying 130 lb from stall nine keep her in the midfield.
    DATA: model 11.8% | style Held up (led 5% of runs) | runs in data 5 | last 3: 30 Jun Brighton Flat 7f Good To Firm 3/6; 22 Jul Leicester Flat 6f Good To Firm 7/8; 24 Nov Lingfield (AW) Flat 7f Standard 6/11 fig 50
    DATA against: Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here
- Real Gold (hrs_56406735) | 3yo F | 123lb | OR 48 | draw 11 | jockey Kieran O'Neill | trainer Rachel Cook & John Bridger (14d 0/3) | headgear b | last run 15 days | form 768471 | MARKET 6.6% | 09:00 median 11.00 | Matchbook 16.50
    DATA: model 4.3% | style Prominent (led 4% of runs) | runs in data 12 | last 3: 12 Sep Lingfield Flat 7f Standard 4/8; 6 Oct Brighton Flat 6f Good To Firm 7/9; 24 Nov Lingfield (AW) Flat 7f Standard 1/13 fig 47
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Official rating 48, 5 lb below field average
- Davorge Nation (hrs_54059635) | 3yo G | 129lb | OR 54 | draw 6 | jockey Neil Callan | trainer Tony Carroll (14d 3/52) | headgear - | last run 17 days | form 7-6949 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 19.50
    comment: The risk is a ninth last time out, though 129 lb is no hefty burden.
    DATA: model 6.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 16 Jul Thirsk Flat 5f Good To Firm 9/9; 14 Sep Windsor Flat 5.1f Good To Soft 4/12; 22 Nov Lingfield (AW) Flat 5f Standard 9/10 fig 34
    DATA against: Best recent form figure 34, 14 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights); Last-run finishing speed -2.0% vs that field (faded)
- Poetic Grace (hrs_49143304) | 3yo F | 121lb | OR 44 | draw 7 | jockey Tom Kiely-Marshall(3) | trainer Conrad Allen (14d 0/2) | headgear b | last run 34 days | form 556435 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 21.00
    comment: She has run over today's trip and going, but carrying 121 lb from draw 7 after 34 days off, little points to a change.
    DATA: model 5.2% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 12 Sep Lingfield Flat 8f Standard 4/9; 5 Oct Kempton Flat 7f Standard To Slow 3/10; 5 Nov Chelmsford (AW) Flat 6f Standard 5/10 fig 40
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 40, 8 lb below field average; Official rating 44, 9 lb below field average
- Venetian Romance (hrs_54933781) | 3yo F | 128lb | OR 53 | draw 8 | jockey Kieren Fox | trainer Michael Attwater (14d 0/4) | headgear p | last run 14 days | form 269568 | MARKET 4.3% | 09:00 median 19.00 | Matchbook 23.00
    comment: Yet to win in her last six, with a fifth, sixth and eighth in recent runs, so she must reverse that slide from stall eight.
    DATA: model 3.1% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 6 Oct Brighton Flat 8f Good To Firm 5/10; 27 Oct Wolverhampton (AW) Flat 7f Standard 6/9 fig 50; 25 Nov Kempton (AW) Flat 8f Standard / Slow 8/12 fig 49
- Militzie (hrs_61110945) | 3yo F | 132lb | OR 57 | draw 10 | jockey Jack Dace(5) | trainer Stuart Williams (14d 1/8) | headgear - | last run 239 days | form 4679 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 40.00
    comment: Militzie is winless in her last four, with a ninth last time out following a seventh and a sixth, and she returns after 239 days off.
    DATA: model 5.0% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 3 Mar Wolverhampton Flat 7.2f Standard 6/8; 26 Mar Chelmsford Flat 6f Standard 7/11; 14 Apr Lingfield Flat 7f Standard 9/10
    DATA against: Poor recent finishing positions; Returns from a 239-day break
- Case Study (hrs_56188846) | 3yo F | 127lb | OR 52 | draw 3 | jockey Charlie Tucker(7) | trainer Laura Mongan (14d 0/1) | headgear p | last run 18 days | form 820485 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 60.00
    comment: Case Study is winless in her last six and hard to fancy, having finished eighth two starts back and fifth last time out, though she is fit after 18 days and has run over today's trip and going before. A second five starts back is her best recent finish.
    DATA: model 3.3% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 21 Jul Wolverhampton Flat 8.6f Standard 4/10; 23 Sep Kempton Flat 8f Standard To Slow 8/10; 21 Nov Lingfield (AW) Flat 8f Standard 5/10 fig 50
- Miss Ayala (hrs_52641477) | 3yo F | 121lb | OR 45 | draw 12 | jockey Tyler Heard | trainer Mark Usher (14d 0/10) | headgear - | last run 9 days | form -56660 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    comment: Miss Ayala is winless in her last five, with three sixths and a fifth before an unplaced effort last time, so she is hard to fancy at 121 lb from stall 12.
    DATA: model 3.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 2 Feb Wolverhampton Flat 7.2f Standard 6/9; 4 May Bath Flat 5.7f Good 6/10; 30 Nov Kempton (AW) Flat 7f Standard / Slow 12/13 fig 20
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 20, 28 lb below field average; Recent figures 25 lb below its current mark (looks high in the weights); Official rating 45, 8 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions

## 2:24 Lingfield (AW) | race_id rac_32307030665 | Midnite It's Actually Pretty Good Handicap Stakes
Flat | Class 6 | 0m5f6y | going Standard | AW | 8 runners | rating band 0-65 | age 3yo+
DATA pace: Even - Two likely leaders (Level Up, Jm Jhingree). A fair, even gallop is most likely.
- Nuevo Slovo (hrs_51273187) | 3yo G | 132lb | OR 62 | draw 5 | jockey Paddy Bradley | trainer Simon Pearce (14d 0/1) | headgear b | last run 17 days | form 460781 | MARKET 26.5% | 09:00 median 3.25 | Matchbook 3.65 | CHECK (skip line 3.09)
    comment: The risk is a patchy record, with an eighth and a seventh in the two runs before that win.
    DATA: model 13.4% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 29 Sep Bath Flat 5.7f Good To Firm 7/9; 20 Oct Yarmouth Flat 6f Soft 8/9 fig 39; 22 Nov Lingfield (AW) Flat 5f Standard 1/10 fig 67
    DATA for: Best recent form figure 67, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +3.1% vs that field (finished strongly); Has won at this trip or further
- Diamond Dreamer (hrs_32210241) | 6yo G | 126lb | OR 56 | draw 8 | jockey Kieran Shoemark | trainer Patrick Chamings (14d 1/3) | headgear b | last run 17 days | form 607443 | MARKET 17.2% | 09:00 median 5.00 | Matchbook 5.60
    comment: Yet to win in recent starts, that lack of a breakthrough is the main risk.
    DATA: model 18.8% | style Held up (led 5% of runs) | runs in data 12 | last 3: 28 Sep Brighton Flat 5.3f Good To Firm 4/9; 26 Oct Kempton (AW) Flat 6f Standard / Slow 4/12 fig 66; 22 Nov Lingfield (AW) Flat 5f Standard 3/10 fig 59
    DATA for: Best recent form figure 66, 4 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped)
- Level Up (hrs_25810869) | 7yo G | 135lb | OR 65 | draw 4 | jockey Neil Callan | trainer David Evans (14d 1/16) | headgear b | last run 20 days | form 186386 | MARKET 16.2% | 09:00 median 5.50 | Matchbook 5.80
    comment: Level Up has run over today's trip and going before, and a third three starts back is the best of his recent finishes since a win six starts back.
    DATA: model 13.3% | style Leader (led 38% of runs) | runs in data 21 | last 3: 19 Oct Bath Flat 5f Good To Soft 3/8 fig 65; 28 Oct Nottingham Flat 5f Soft 8/9 fig 44; 19 Nov Lingfield (AW) Flat 5f Standard 6/7 fig 59
    DATA for: Official rating 65, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Sheik Yerbouti (hrs_61521614) | 5yo G | 128lb | OR 58 | draw 7 | jockey Kieran O'Neill | trainer Grace Harris (14d 0/9) | headgear - | last run 17 days | form 375104 | MARKET 10.5% | 09:00 median 8.50 | Matchbook 9.00
    comment: Sheik Yerbouti was a fourth last time out, and a winner three starts back, but he was unplaced the run in between and has one win in his last six.
    DATA: model 22.1% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 2 Oct Wolverhampton Flat 5.1f Standard 1/11; 19 Oct Wolverhampton (AW) Flat 5f Standard 11/11 fig 36; 22 Nov Lingfield (AW) Flat 5f Standard 4/10 fig 60
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Balon d'Or (hrs_34932730) | 5yo G | 128lb | OR 58 | draw 6 | jockey Tyler Heard | trainer Simon Dow (14d 0/1) | headgear p | last run 42 days | form 415904 | MARKET 8.7% | 09:00 median 9.00 | Matchbook 13.00
    comment: Fourth last time out and a winner five starts back, Balon d'Or has run over today's trip and going, but he's managed just the one win in his last six and returns after 42 days off.
    DATA: model 10.4% | style Held up (led 3% of runs) | runs in data 10 | last 3: 14 Sep Windsor Flat 5.1f Good To Soft 9/12; 15 Oct Brighton Flat 7f Good 12/13 fig 13; 28 Oct Kempton (AW) Flat 6f Standard / Slow 4/11 fig 59
    DATA for: Has won at this trip or further
- Jm Jhingree (hrs_41152937) | 4yo G | 133lb | OR 63 | draw 2 | jockey Alistair Rawlinson | trainer Simon Hodgson (14d 0/4) | headgear p | last run 114 days | form 718309 | MARKET 7.3% | 09:00 median 12.50 | Matchbook 12.50
    comment: The main risk is a 114-day absence after a ninth last time out.
    DATA: model 8.2% | style Leader (led 54% of runs) | runs in data 10 | last 3: 17 Jul Hamilton Flat 5f Good To Firm 3/5; 1 Aug Hamilton Flat 5f Good 11/11; 17 Aug Catterick Flat 6f Good 9/9
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -4.4% vs that field (faded); Returns from a 114-day break
- Trafalger (hrs_42943803) | 5yo G | 129lb | OR 59 | draw 10 | jockey Jack Callan | trainer Ben Case (14d 0/6) | headgear tp | wind surgery | last run 38 days | form -85520 | MARKET 7.3% | 09:00 median 10.00 | Matchbook 15.50
    DATA: model 5.2% | style Prominent (led 38% of runs) | runs in data 6 | last 3: 12 Sep Bath Flat 5.7f Good 2/8; 1 Oct Nottingham Flat 6.1f Good 12/15; 1 Nov Huntingdon Hurdle 16f Good PU/10
- Everydaysasaturday (hrs_53960284) | 3yo G | 120lb | OR 50 | draw 3 | jockey Luke Morris | trainer Tony Carroll (14d 3/52) | headgear - | last run 44 days | form 705046 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 16.50
    comment: Winless in his last six, Everydaysasaturday was sixth last time out and a fourth two starts back, so he is hard to fancy after 44 days off.
    DATA: model 8.6% | style Held up (led 4% of runs) | runs in data 7 | last 3: 1 Jul Thirsk Flat 6f Good To Firm 16/18; 6 Oct Brighton Flat 6f Good To Firm 4/9; 26 Oct Kempton (AW) Flat 6f Standard / Slow 6/12 fig 52
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 52, 10 lb below field average; Official rating 50, 9 lb below field average

## 2:54 Lingfield (AW) | race_id rac_32307032602 | Make The Move To Midnite Handicap Stakes
Flat | Class 4 | 0m6f0y | going Standard | AW | 9 runners | rating band 0-85 | age 3yo+
DATA pace: Even - Two likely leaders (Akirra, Tenbob Tommy). A fair, even gallop is most likely.
- Hucklesbrook (hrs_41503966) | 4yo G | 135lb | OR 85 | draw 9 | jockey Kieran Shoemark | trainer Roger Teal (14d 1/10) | headgear p (1st time) | last run 18 days | form 480363 | MARKET 19.2% | 09:00 median 4.50 | Matchbook 5.00 | CHECK (skip line 4.27)
    comment: Hucklesbrook was third last time out and a third three starts back, comes here fresh from an 18-day break, and has run over today's trip and going before.
    DATA: model 21.7% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 15 Aug Newbury Flat 5.2f Good To Firm 3/12; 26 Sep Haydock Flat 5f Heavy 6/10; 21 Nov Lingfield (AW) Flat 6f Standard 3/11 fig 83
    DATA for: Best recent form figure 83, 6 lb above field average; Official rating 85, 8 lb above field average; Good recent finishing positions; First-time headgear
    DATA against: Carries 8 lb more than average
- Intervention (hrs_20260646) | 9yo G | 116lb | OR 65 | draw 5 | jockey Tom Kiely-Marshall(3) | trainer Michael Appleby (14d 7/28) | headgear p | last run 6 days | form 301271 | MARKET 16.7% | 09:00 median 5.00 | Matchbook 5.90
    comment: He has run over today's trip and going, and carries 116 lb from draw 5.
    DATA: model 9.6% | style Prominent (led 3% of runs) | runs in data 21 | last 3: 2 Nov Chelmsford (AW) Flat 7f Standard 2/13 fig 73; 16 Nov Wolverhampton (AW) Flat 7f Standard 7/11 fig 68; 3 Dec Chelmsford (AW) Flat 6f Standard 1/6 fig 70
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Trainer 25% wins (7/28), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 11 lb less than average
    DATA against: Best recent form figure 73, 4 lb below field average; Official rating 65, 12 lb below field average; Aged 9, older than most of this field
- Kolkata Knight (hrs_49144088) | 3yo G | 129lb | OR 79 | draw 7 | jockey William Cox | trainer Tom Dascombe (14d 0/0) | headgear t | last run 105 days | form 084052 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.40
    comment: The main risk is a 105-day absence, and he is yet to win in his last six starts.
    DATA: model 6.1% | style Prominent (led 8% of runs) | runs in data 7 | last 3: 30 Jul Goodwood Flat 5f Good To Firm 15/18; 14 Aug Epsom Downs Flat 6f Good To Firm 5/8; 26 Aug Kempton Flat 6f Standard To Slow 2/11
    DATA against: Returns from a 105-day break
- Seven Questions (hrs_35336917) | 5yo G | 128lb | OR 78 | draw 2 | jockey Jack Dace(5) | trainer Robert Cowell (14d 0/8) | headgear - | last run 2 days | form 048754 | MARKET 12.8% | 09:00 median 7.00 | Matchbook 7.40
    comment: Seven Questions was a fourth last time out, and he is back just two days later, though he has been winless in his last six, with a fifth, a seventh and an eighth before that.
    DATA: model 15.0% | style Prominent (led 4% of runs) | runs in data 12 | last 3: 30 Oct Newmarket Flat 5f Good To Soft 7/13 fig 75; 21 Nov Lingfield (AW) Flat 6f Standard 5/11 fig 75; 7 Dec Wolverhampton (AW) Flat 6f Standard 4/9 fig 72
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Tenbob Tommy (hrs_47313693) | 5yo G | 126lb | OR 76 | draw 4 | jockey George Bass | trainer Sheena West (14d 0/2) | headgear - | last run 77 days | form 113276 | MARKET 11.5% | 09:00 median 7.50 | Matchbook 8.40
    comment: Tenbob Tommy has tailed off since back-to-back wins five and six starts back, finishing a seventh and then a sixth last time out, and the 77-day break adds to the doubt.
    DATA: model 10.0% | style Leader (led 38% of runs) | runs in data 6 | last 3: 17 Aug Windsor Flat 6.1f Good To Firm 2/8; 11 Sep Salisbury Flat 6f Soft 7/8; 23 Sep Goodwood Flat 6f Good 6/15
    DATA for: Has won at this trip or further
- Brosay (hrs_40225717) | 4yo G | 132lb | OR 82 | draw 3 | jockey Nicola Currie | trainer Charlie Pike (14d 0/8) | headgear b | last run 18 days | form 922638 | MARKET 10.0% | 09:00 median 9.00 | Matchbook 8.40
    comment: Brosay arrives fresh enough after 18 days, having finished third two starts back and second twice before that, and has run over today's trip and going.
    DATA: model 15.3% | style Held up (led 5% of runs) | runs in data 14 | last 3: 1 Oct Salisbury Flat 6f Soft 6/14; 11 Oct Goodwood Flat 6f Good To Soft 3/13; 21 Nov Lingfield (AW) Flat 6f Standard 8/11 fig 76
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days
- Supreme King (hrs_31005933) | 6yo G | 129lb | OR 79 | draw 6 | jockey Neil Callan | trainer David Evans (14d 1/16) | headgear - | last run 18 days | form 633539 | MARKET 9.2% | 09:00 median 8.50 | Matchbook 12.00
    DATA: model 9.2% | style Midfield (led 4% of runs) | runs in data 19 | last 3: 1 Oct Salisbury Flat 6f Soft 5/14; 31 Oct Newmarket Flat 6f Good To Soft 3/10 fig 79; 21 Nov Lingfield (AW) Flat 6f Standard 9/11 fig 71
    DATA for: Has won at this trip or further
- Logi Bear (hrs_49142107) | 3yo G | 126lb | OR 76 | draw 1 | jockey Luke Morris | trainer John Butler (14d 1/14) | headgear p | last run 34 days | form 921791 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 16.50
    comment: Logi Bear won last time out and four starts back, but those wins are bracketed by a ninth and a seventh, so his form is hard to trust.
    DATA: model 8.4% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 31 Aug Epsom Downs Flat 6f Good To Soft 7/7; 12 Oct Newcastle Flat 6f Standard 9/11; 5 Nov Southwell (AW) Flat 6f Standard 1/9 fig 78
    DATA for: Has won at this trip or further
- Akirra (hrs_54242636) | 3yo G | 126lb | OR 76 | draw 8 | jockey George Wood | trainer Conrad Allen (14d 0/2) | headgear h (1st time) | last run 173 days | form 214-58 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 100.00
    comment: Akirra has run over today's trip and going and won four starts back, but he has faded to a fifth and then an eighth since, and returns after 173 days off.
    DATA: model 4.7% | style Leader (led 57% of runs) | runs in data 2 | last 3: 28 May Sandown Flat 5f Good 5/8; 19 Jun Goodwood Flat 5f Good 8/8
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -3.6% vs that field (faded); Returns from a 173-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 3:24 Lingfield (AW) | race_id rac_32307034539 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 5 | 1m2f0y | going Standard | AW | 13 runners | rating band 0-75 | age 3yo+
DATA pace: Lone leader - Salvezza is the only habitual front-runner and may be allowed an easy lead.
- Druids Glen (hrs_57315874) | 3yo C | 133lb | OR 72 | draw 1 | jockey W. M. Lordan | trainer Aidan O'Brien (14d 0/1) | headgear b (1st time) | last run 230 days | form 56-4 | MARKET 18.8% | 09:00 median 3.75 | Matchbook 5.40 | CHECK (skip line 3.56)
    comment: Druids Glen is winless in his last three, finishing a fourth last time out, a sixth two starts back and a fifth three starts back, and a 230-day absence makes him hard to fancy.
    DATA: model 12.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 23 Apr Dundalk Flat 12f Standard 4/7
    DATA for: First-time headgear
    DATA against: Returns from a 230-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Cancan In The Rain (hrs_30980838) | 6yo G | 134lb | OR 71 | draw 11 | jockey Neil Callan | trainer Gihan Arnolda (14d 2/5) | headgear - | last run 18 days | form 830656 | MARKET 16.6% | 09:00 median 5.00 | Matchbook 5.40
    comment: The risk is a winless run, with sixth last time out and a sixth three starts back, while he carries 134 lb from draw 11.
    DATA: model 7.7% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 24 Sep Newmarket Flat 8f Good 6/12; 9 Oct Kempton Flat 8f Standard To Slow 5/10; 21 Nov Lingfield (AW) Flat 10f Standard 6/12 fig 65
    DATA for: Trainer 40% wins (2/5), last 14 days
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Metallo (hrs_34471017) | 5yo G | 138lb | OR 75 | draw 7 | jockey Luke Morris | trainer John Butler (14d 1/14) | headgear p | last run 13 days | form 402032 | MARKET 12.0% | 09:00 median 7.00 | Matchbook 7.60
    comment: Metallo comes here in cracking nick, second last time out and third the start before, with just 13 days since that run and experience of today's trip and going.
    DATA: model 15.7% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 10 Oct York Flat 7.9f Soft 13/20; 2 Nov Chelmsford (AW) Flat 10f Standard 3/8 fig 74; 26 Nov Chelmsford (AW) Flat 10f Standard 2/10 fig 74
    DATA for: Best recent form figure 74, 9 lb above field average; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Caledonian (hrs_43228864) | 4yo G | 134lb | OR 71 | draw 4 | jockey Callum Shepherd | trainer David Simcock (14d 1/18) | headgear - | last run 13 days | form 455136 | MARKET 11.5% | 09:00 median 6.50 | Matchbook 8.40
    comment: Caledonian was beaten into sixth last time out but has a third two starts back and a win three starts back, and he returns quickly after 13 days, having run over today's trip and going before.
    DATA: model 11.5% | style Held up (led 8% of runs) | runs in data 8 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 1/9 fig 69; 22 Nov Lingfield (AW) Flat 10f Standard 3/8 fig 67; 26 Nov Chelmsford (AW) Flat 10f Standard 6/10 fig 66
    DATA for: Best recent form figure 69, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
- Salvezza (hrs_17389809360) | 3yo G | 129lb | OR 68 | draw 12 | jockey Kieran Shoemark | trainer Ed Walker (14d 1/15) | headgear t | wind surgery | last run 35 days | form 5447 | MARKET 10.2% | 09:00 median 8.50 | Matchbook 8.20
    comment: Salvezza is winless in his last four, finishing a seventh last time out after a fourth, a fourth and a fifth before that, and a 35-day break does little to ease concerns.
    DATA: model 6.7% | style Leader (led 29% of runs) | runs in data 4 | last 3: 16 Aug Southwell Flat 8.1f Standard 4/10; 10 Sep Lingfield Flat 8f Standard 4/8; 4 Nov Nottingham Flat 10f Soft 7/9 fig 62
    DATA for: Pace: may get an uncontested lead
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- King's Hand (hrs_44076025) | 4yo G | 138lb | OR 75 | draw 6 | jockey Jack Callan | trainer Joseph Parr (14d 0/3) | headgear h | last run 18 days | form 124129 | MARKET 9.4% | 09:00 median 8.00 | Matchbook 10.50
    comment: King's Hand won three starts back and six starts back, with a second two starts back, but he was only ninth last time out, 18 days ago.
    DATA: model 12.3% | style Held up (led 5% of runs) | runs in data 8 | last 3: 18 May Lingfield Flat 10f Good 1/8; 28 May Yarmouth Flat 10.1f Good To Firm 2/4; 21 Nov Lingfield (AW) Flat 10f Standard 9/12 fig 68
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 5 lb more than average
- Epictetus (hrs_31005954) | 6yo G | 138lb | OR 75 | draw 3 | jockey Ashley Lewis(3) | trainer Jamie Osborne (14d 0/6) | headgear t | last run 19 days | form 160896 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 12.50
    comment: Epictetus has run over today's trip and on this going, and he returns after just 19 days, so fitness is no concern, though his last three runs have been modest (sixth last time out).
    DATA: model 4.1% | style Prominent (led 5% of runs) | runs in data 20 | last 3: 19 Sep Chester Flat 10.3f Heavy 8/9; 23 Oct Wolverhampton (AW) Flat 9.5f Standard 9/12 fig 73; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 6/11 fig 70
    DATA for: Best recent form figure 73, 8 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 5 lb more than average
- Sir Edward Lear (hrs_44450805) | 5yo G | 130lb | OR 67 | draw 8 | jockey George Wood | trainer James Owen (14d 4/39) | headgear p | last run 23 days | form 0-5456 | MARKET 4.6% | 09:00 median 15.00 | Matchbook 25.00
    DATA: model 6.0% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 17 Oct Market Rasen Hurdle 16.5f Good 6/8 fig 88; 1 Nov Huntingdon Hurdle 16f Good 4/10 fig 93; 16 Nov Plumpton Hurdle 16f Good To Soft 2/8 fig 103
- Moonlight Warrior (hrs_57103438) | 3yo G | 136lb | OR 75 | draw 5 | jockey Callum Hutchinson | trainer Andrew Balding (14d 3/29) | headgear - | last run 33 days | form 41-00 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 30.00
    DATA: model 5.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 19 Oct Southwell (AW) Flat 8f Standard 11/11 fig 58; 6 Nov Newcastle (AW) Flat 10f Standard 13/14 fig 59
    DATA against: Best recent form figure 59, 6 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Last-run finishing speed -4.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Jack Sparowe (hrs_31550519) | 7yo G | 132lb | OR 69 | draw 13 | jockey Jack Doughty | trainer John Butler (14d 1/14) | headgear - | last run 118 days | form 641235 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 60.00
    comment: Fifth last time out after a third and a second in the two runs before, Jack Sparowe was in the frame before his latest run, and he has run over today's trip and going.
    DATA: model 6.4% | style Held up (led 4% of runs) | runs in data 10 | last 3: 29 May Wolverhampton Flat 12.2f Standard 2/12; 13 Jun Leicester Flat 10f Good 3/10; 13 Aug Lingfield Flat 10f Standard 5/8
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 118-day break; Aged 7, older than most of this field
- Marsh Benham (hrs_24854599) | 7yo G | 133lb | OR 70 | draw 9 | jockey Jack Dace(5) | trainer George Baker (14d 0/9) | headgear - | last run 13 days | form 753999 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 95.00
    comment: Marsh Benham has finished ninth in each of his last three starts, though a third four starts back shows he can do better, and he's back quickly after 13 days.
    DATA: model 4.5% | style Held up (led 4% of runs) | runs in data 11 | last 3: 26 Oct Leicester Flat 8f Soft 9/10; 30 Oct Newmarket Flat 8f Good To Soft 9/15 fig 63; 26 Nov Chelmsford (AW) Flat 10f Standard 9/10 fig 56
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days; Poor recent finishing positions; Aged 7, older than most of this field
- Rogue Exile (hrs_7000000399) | 3yo G | 132lb | OR 71 | draw 2 | jockey Paddy Bradley | trainer Roger Teal (14d 1/10) | headgear - | last run 85 days | form 2177 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 85.00
    comment: On the plus side, he has won three starts back, has run on today's going before, and runs from draw 2.
    DATA: model 6.4% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 1 Aug Lingfield Flat 7f Good To Firm 1/5; 18 Aug Chepstow Flat 7.1f Good To Firm 7/7; 15 Sep Wolverhampton Flat 7.2f Standard 7/7
- Wind Summer (hrs_56961807) | 3yo G | 121lb | OR 60 | draw 14 | jockey Kieran O'Neill | trainer Luke Dace (14d 0/2) | headgear - | last run 18 days | form 014000 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 320.00
    comment: Wind Summer has been unplaced in his last three starts, and his only win in recent form came five starts back, so he is hard to fancy; he has run over today's trip and going, though, and is back after 18 days off.
    DATA: model 1.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 22 Oct Newmarket Flat 8f Soft 12/13 fig 33; 4 Nov Kempton (AW) Flat 7f Standard / Slow 11/11 fig 28; 21 Nov Lingfield (AW) Flat 8f Standard 10/11 fig 51
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 51, 14 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 60, 11 lb below field average; Last-run finishing speed -2.1% vs that field (faded); Poor recent finishing positions
