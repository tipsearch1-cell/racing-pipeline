# Card review packet: Newcastle (AW), 2026-12-19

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
{"meeting": "newcastle_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 3:05 Newcastle (AW) | race_id rac_32308068897 | Make The Move To Midnite Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 1m2f42y | going Standard | AW | 8 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Maneuver (hrs_55764443) | 3yo F | 137lb | OR 78 | draw 3 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/15) | headgear b (1st time) | last run 19 days | form 23-U24 | MARKET 19.8% | 09:00 median 4.50 | Matchbook 4.80 | CHECK (skip line 4.27)
    comment: Maneuver has been consistent without a win, finishing fourth last time out and second two starts back, and she has run over today's trip and going. Fitness is fine after 19 days, but 137 lb and an unseated three runs ago temper the case.
    DATA: model 14.9% | style Unknown | runs in data 3 | last 3: 2 Oct Newcastle Flat 8f Standard UR/6; 22 Nov Lingfield (AW) Flat 10f Standard 2/10 fig 67; 30 Nov Kempton (AW) Flat 11f Standard / Slow 4/6 fig 61
    DATA for: Trainer 27% wins (4/15), last 14 days; First-time headgear
    DATA against: Best recent form figure 67, 8 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Suddenly I See (hrs_50435133) | 3yo G | 135lb | OR 76 | draw 5 | jockey Oliver Stammers | trainer Charlie Johnston (14d 4/18) | headgear - | last run 11 days | form 160443 | MARKET 19.2% | 09:00 median 4.50 | Matchbook 5.10
    comment: Suddenly I See arrives in fine fettle, third last time out just 11 days ago and fourth in the two runs before, while he has run over today's trip and going before.
    DATA: model 10.0% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 27 Jun Lingfield Flat 9f Good To Firm 4/5; 9 Jul Doncaster Flat 10.2f Good To Firm 4/8; 8 Dec Southwell (AW) Flat 8f Standard 3/10 fig 74
    DATA for: Trainer 22% wins (4/18), last 14 days; Last-run finishing speed +2.2% vs that field (finished strongly)
- Golspie (hrs_35123662) | 6yo G | 131lb | OR 70 | draw 6 | jockey Dylan Hogan | trainer Patrick Morris (14d 3/12) | headgear p | last run 7 days | form 421214 | MARKET 17.3% | 09:00 median 5.00 | Matchbook 5.60
    comment: Golspie has two wins in his last six starts, including a first two starts back, but he was fourth last time out and is back after only seven days.
    DATA: model 18.0% | style Midfield (led 3% of runs) | runs in data 23 | last 3: 23 Nov Newcastle (AW) Flat 10f Standard 2/11 fig 67; 3 Dec Southwell (AW) Flat 11f Standard 1/10 fig 68; 12 Dec Newcastle (AW) Flat 10f Standard 4/14 fig 72
    DATA for: Trainer 25% wins (3/12), last 14 days; Has won at this trip or further; Good recent finishing positions
- Eddaari (hrs_56778358) | 3yo G | 138lb | OR 79 | draw 7 | jockey Clifford Lee | trainer Gary Hanmer (14d 1/8) | headgear - | last run 14 days | form 2-1866 | MARKET 12.3% | 09:00 median 7.50 | Matchbook 7.60
    comment: The main risk is a pair of sixths and an eighth in his last three outings.
    DATA: model 11.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 16 May Newmarket Flat 10f Good 8/8; 19 Nov Newcastle (AW) Flat 10f Standard 6/8 fig 70; 5 Dec Newcastle (AW) Flat 10f Standard 6/11 fig 75
    DATA for: Official rating 79, 5 lb above field average
    DATA against: Poor recent finishing positions
- Dhahabi (hrs_22033340) | 8yo G | 140lb | OR 79 | draw 8 | jockey Edward Greatrex | trainer Ian Williams (14d 2/18) | headgear t | last run 19 days | form 000426 | MARKET 11.2% | 09:00 median 8.00 | Matchbook 8.60
    comment: The risk is a sixth last time out and a winless run in his last six, so he must carry 140 lb from stall eight.
    DATA: model 16.7% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 7 Oct Nottingham Flat 8.3f Good To Soft 4/9; 4 Nov Nottingham Flat 8.5f Soft 2/14 fig 84; 30 Nov Kempton (AW) Flat 8f Standard / Slow 6/11 fig 72
    DATA for: Best recent form figure 84, 10 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 79, 5 lb above field average
    DATA against: Carries 6 lb more than average; Aged 8, older than most of this field
- Silent City (hrs_53476080) | 4yo F | 136lb | OR 75 | draw 2 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/9) | headgear p (1st time) | last run 18 days | form 365885 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 11.00
    comment: The risk is a winless run in her last six starts, with a fifth last time out her best finish since a third six starts back.
    DATA: model 11.1% | style Prominent (led 38% of runs) | runs in data 6 | last 3: 22 Oct Newmarket Flat 8f Soft 8/15 fig 73; 17 Nov Southwell (AW) Flat 8f Standard 8/13 fig 71; 1 Dec Wolverhampton (AW) Flat 9.5f Standard 5/7 fig 75
    DATA for: Trainer 22% wins (2/9), last 14 days; First-time headgear
- Wicksey (hrs_50435147) | 3yo G | 126lb | OR 67 | draw 4 | jockey Andrew Mullen | trainer Ben Haslam (14d 0/4) | headgear - | last run 50 days | form -11192 | MARKET 8.2% | 09:00 median 9.00 | Matchbook 14.00
    DATA: model 11.8% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 29 Jun Stratford Hurdle 16.3f Good To Firm 1/5; 31 Aug Cartmel Hurdle 17.2f Good To Soft 1/6; 30 Oct Wetherby Hurdle 16f Good 6/8 fig 95
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Official rating 67, 7 lb below field average
- Phantom Shadow (hrs_52709783) | 3yo G | 126lb | OR 67 | draw 1 | jockey Rowan Scott | trainer Ewan Whillans (14d 0/10) | headgear t | last run 22 days | form 352174 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 80.00
    comment: Phantom Shadow was fourth last time out after a seventh two starts back, and his win came three starts back, so the recent trend is hard to like.
    DATA: model 6.1% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 8 Aug Ayr Flat 10f Good 7/13; 9 Sep Redcar Flat 10f Good 4/9; 27 Nov Musselburgh Hurdle 15.5f Good To Soft PU/7
    DATA for: Has won at this trip or further; Carries 8 lb less than average
    DATA against: Official rating 67, 7 lb below field average; Trainer 0 wins from 10 runs, last 14 days

## 3:40 Newcastle (AW) | race_id rac_32308070834 | AWC Finals Day At Newcastle 26th March Novice Stakes (GBB Race)
Flat | Class 3 | 7f14y | going Standard | AW | 7 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- On A Boat That Day (hrs_17389295161) | 2yo C | 137lb | OR 87 | draw 2 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/9) | headgear - | last run 14 days | form 31 | MARKET 66.1% | 09:00 median 1.36 | Matchbook 1.36
    DATA: model 46.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 19 Nov Newcastle (AW) Flat 7f Standard 3/7 fig 50; 5 Dec Newcastle (AW) Flat 7f Standard 1/6 fig 67
    DATA for: Best recent form figure 67, 13 lb above field average; Official rating 87, 9 lb above field average; Trainer 22% wins (2/9), last 14 days; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Official (hrs_62168183) | 2yo C | 130lb | OR - | draw 6 | jockey Rowan Scott | trainer Charlie Johnston (14d 4/18) | headgear - | last run - days | form - | MARKET 12.6% | 09:00 median 7.00 | Matchbook 8.20
    DATA: model 7.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (4/18), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Asander (hrs_65224838) | 2yo G | 134lb | OR 77 | draw 3 | jockey Billy Garritty | trainer Michael & David Easterby (14d 1/15) | headgear - | last run 147 days | form 41 | MARKET 11.3% | 09:00 median 6.00 | Matchbook 10.50
    DATA: model 11.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 4 Jul Beverley Flat 7.4f Good To Firm 4/6; 25 Jul Newcastle Flat 6f Standard To Slow 1/14
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Returns from a 147-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Hot Moonstone (hrs_17393848899) | 2yo C | 130lb | OR 70 | draw 5 | jockey George Wood | trainer Jennie Candlish (14d 3/24) | headgear - | last run 30 days | form 42 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 19.50
    DATA: model 15.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 7 Nov Doncaster Flat 6f Good To Soft 4/6 fig 57; 19 Nov Newcastle (AW) Flat 7f Standard 2/7 fig 51
    DATA against: Official rating 70, 8 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Hal'way The Lads (hrs_17393973016) | 2yo C | 130lb | OR - | draw 4 | jockey Joanna Mason | trainer Gemma Tutty (14d 1/9) | headgear - | last run 54 days | form 0 | MARKET 1.8% | 09:00 median 51.00 | Matchbook 80.00
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 26 Oct Redcar Flat 7f Soft 11/11
    DATA against: Last-run finishing speed -6.4% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Seethingsastheyare (hrs_17396521065) | 2yo C | 130lb | OR - | draw 7 | jockey Kaiya Fraser | trainer Rebecca Menzies (14d 2/23) | headgear - | last run 14 days | form 5 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 160.00
    DATA: model 7.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Dec Newcastle (AW) Flat 7f Standard 5/6 fig 37
    DATA against: Best recent form figure 37, 17 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Valerie Rose (hrs_17397253251) | 2yo F | 125lb | OR - | draw 1 | jockey Dale Swift | trainer Brian Ellison (14d 1/11) | headgear - | last run - days | form - | MARKET 1.2% | 09:00 median 51.00 | Matchbook 190.00
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 4:15 Newcastle (AW) | race_id rac_32308072771 | All-Weather Championship Is Back EBF Restricted Maiden Stakes (For Horses In Bands C And D) (GBB Race)
Flat | Class 5 | 6f | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 4 of 10 runners.
- Snorlax (hrs_60820137) | 2yo C | 130lb | OR - | draw 7 | jockey Oisin Orr | trainer William Haggas (14d 2/9) | headgear - | last run - days | form - | MARKET 28.7% | 09:00 median 3.00 | Matchbook 3.05 | CHECK (skip line 2.85)
    DATA: model 6.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- True Heart (hrs_17389882370) | 2yo F | 125lb | OR 73 | draw 10 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 2/19) | headgear - | last run 4 days | form 75233 | MARKET 28.2% | 09:00 median 3.00 | Matchbook 3.15
    DATA: model 30.8% | style Leader (led 38% of runs) | runs in data 5 | last 3: 22 Oct Southwell (AW) Flat 6f Standard 2/8 fig 78; 4 Nov Musselburgh Flat 7f Good To Soft 3/8 fig 55; 15 Dec Wolverhampton (AW) Flat 7f Standard 3/8 fig 49
    DATA for: Best recent form figure 78, 26 lb above field average; Good recent finishing positions; Course: front-runners have won 1.3× their fair share at 6f here
- Lady's Grace (hrs_17391762899) | 2yo F | 128lb | OR 68 | draw 4 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/15) | headgear v | last run 24 days | form 4336 | MARKET 21.0% | 09:00 median 3.75 | Matchbook 4.60
    DATA: model 17.3% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 21 Oct Kempton (AW) Flat 7f Standard / Slow 3/10 fig 67; 2 Nov Chelmsford (AW) Flat 7f Standard 3/12 fig 54; 25 Nov Kempton (AW) Flat 7f Standard / Slow 6/9 fig 51
    DATA for: Best recent form figure 67, 14 lb above field average; Trainer 27% wins (4/15), last 14 days; Good recent finishing positions
    DATA against: Last-run finishing speed -2.0% vs that field (faded)
- Fear The Dark (hrs_17393334700) | 2yo F | 128lb | OR 64 | draw 5 | jockey Andrew Mullen | trainer Ben Haslam (14d 0/4) | headgear - | last run 11 days | form 554 | MARKET 7.7% | 09:00 median 9.50 | Matchbook 14.00
    DATA: model 5.6% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 12 Oct Kempton Flat 8f Standard To Slow 5/10; 21 Oct Newmarket Flat 7f Good To Soft 5/8 fig 44; 8 Dec Wolverhampton (AW) Flat 6f Standard 4/8 fig 51
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly)
- Style Secret (hrs_17397252208) | 2yo C | 130lb | OR - | draw 1 | jockey Rowan Scott | trainer Gemma Tutty (14d 1/9) | headgear - | last run - days | form - | MARKET 4.0% | 09:00 median 19.00 | Matchbook 28.00
    DATA: model 6.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Storm Raider (hrs_17397257423) | 2yo F | 128lb | OR - | draw 6 | jockey Ryan Sexton | trainer Julie Camacho (14d 1/11) | headgear - | last run - days | form - | MARKET 3.1% | 09:00 median 23.00 | Matchbook 42.00
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Over And Above (hrs_17397256380) | 2yo G | 130lb | OR - | draw 3 | jockey Alex Jary(3) | trainer Nigel Tinkler (14d 1/1) | headgear - | last run - days | form - | MARKET 2.8% | 09:00 median 29.00 | Matchbook 42.00
    DATA: model 6.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Lady Martha (hrs_17397255337) | 2yo F | 125lb | OR - | draw 2 | jockey Joanna Mason | trainer Gemma Tutty (14d 1/9) | headgear - | last run - days | form - | MARKET 2.6% | 09:00 median 23.00 | Matchbook 65.00
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Just Be Kaz (hrs_17397254294) | 2yo F | 125lb | OR - | draw 9 | jockey Kieran O'Neill | trainer Ivan Furtado (14d 2/19) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 41.00 | Matchbook 140.00
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Windy Ridge (hrs_17396357314) | 2yo F | 128lb | OR - | draw 8 | jockey Harry Russell | trainer Ollie Pears (14d 1/2) | headgear - | last run 17 days | form 7 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 290.00
    DATA: model 5.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Dec Southwell (AW) Flat 6f Standard 7/9 fig 14
    DATA against: Best recent form figure 14, 38 lb below field average; Last-run finishing speed -3.4% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 4:45 Newcastle (AW) | race_id rac_32308074708 | AWC Season 14 Has Begun Nursery Handicap Stakes
Flat | Class 4 | 6f | going Standard | AW | 5 runners | rating band 0-85 | age 2yo
DATA pace: Lone leader - Valdoro is the only habitual front-runner and may be allowed an easy lead.
- Fully Stocked (hrs_65916823) | 2yo G | 133lb | OR 83 | draw 1 | jockey Sean Dylan Bowen | trainer Jennie Candlish (14d 3/24) | headgear - | last run 5 days | form 432112 | MARKET 47.4% | 09:00 median 1.91 | Matchbook 2.02
    comment: Fully Stocked arrives in cracking nick, second last time out after back-to-back wins, and he has run over today's trip and going before. Quick back-out just five days on is the one risk, with 133 lb to carry from stall one.
    DATA: model 44.4% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 17 Oct Southwell (AW) Flat 6f Standard 1/11 fig 73; 28 Nov Southwell (AW) Flat 6f Standard 1/9 fig 80; 14 Dec Lingfield (AW) Flat 6f Standard 2/6 fig 82
    DATA for: Best recent form figure 82, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- Valdoro (hrs_64487948) | 2yo C | 128lb | OR 78 | draw 3 | jockey Edward Greatrex | trainer Dylan Cunha (14d 1/16) | headgear - | last run 18 days | form 634915 | MARKET 20.5% | 09:00 median 4.50 | Matchbook 4.80
    comment: The main risk is a patchy record, with a ninth three starts back among his recent runs.
    DATA: model 17.8% | style Leader (led 29% of runs) | runs in data 6 | last 3: 24 Sep Newmarket Flat 5f Good 9/11; 19 Oct Southwell (AW) Flat 6f Standard 1/13 fig 79; 1 Dec Kempton (AW) Flat 7f Standard / Slow 5/6 fig 70
    DATA for: Best recent form figure 79, 5 lb above field average; Has won at this trip or further; Pace: may get an uncontested lead; Course: front-runners have won 1.3× their fair share at 6f here
- Divine Whisper (hrs_64847062) | 2yo F | 136lb | OR 86 | draw 5 | jockey Jack Callan | trainer George Boughey (14d 4/24) | headgear - | last run 11 days | form 213923 | MARKET 14.3% | 09:00 median 6.00 | Matchbook 7.40
    comment: Divine Whisper arrives in good heart, third last time out and a runner-up two starts back, with only 11 days since her last run and a win five starts back.
    DATA: model 21.2% | style Held up (led 4% of runs) | runs in data 6 | last 3: 10 Oct York Flat 6f Soft 9/10; 18 Nov Kempton (AW) Flat 6f Standard / Slow 2/5 fig 84; 8 Dec Wolverhampton (AW) Flat 5f Standard 3/6 fig 81
    DATA for: Best recent form figure 84, 10 lb above field average; Official rating 86, 7 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Lady Blanche (hrs_63650314) | 2yo F | 126lb | OR 76 | draw 4 | jockey Rowan Scott | trainer K. R. Burke (14d 5/11) | headgear - | last run 21 days | form 31835 | MARKET 13.5% | 09:00 median 6.50 | Matchbook 7.40
    comment: Lady Blanche is a solid threat, a third two starts back and a winner four starts back, with a fresh 21 days since her last run and experience of today's trip and going.
    DATA: model 11.5% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 15 May York Flat 5f Good 8/10; 18 Nov Kempton (AW) Flat 6f Standard / Slow 3/5 fig 72; 28 Nov Southwell (AW) Flat 6f Standard 5/9 fig 73
    DATA for: Trainer 45% wins (5/11), last 14 days; Has won at this trip or further
- Knightbolt (hrs_17390700082) | 2yo C | 120lb | OR 70 | draw 2 | jockey Andrew Mullen | trainer Kevin Ryan (14d 0/2) | headgear - | last run 21 days | form 4830 | MARKET 4.3% | 09:00 median 21.00 | Matchbook 22.00
    comment: Knightbolt is winless in his last four, unplaced last time out after a third two starts back, and he has run over today's trip and going before.
    DATA: model 5.0% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 2 Oct Newcastle Flat 6f Standard 8/12; 5 Nov Southwell (AW) Flat 7f Standard 3/9 fig 54; 28 Nov Southwell (AW) Flat 7f Standard 11/12 fig 54
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 54, 20 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Official rating 70, 9 lb below field average

## 5:15 Newcastle (AW) | race_id rac_32308076645 | AW Trials Day - Lingfield 2nd Jan 2027 Handicap Stakes
Flat | Class 6 | 1m5y | going Standard | AW | 8 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Spent All Me Money (hrs_51308348) | 4yo G | 132lb | OR 58 | draw 1 | jockey Clifford Lee | trainer Hugo Palmer (14d 1/9) | headgear p | last run 8 days | form 003021 | MARKET 30.9% | 09:00 median 2.88 | Matchbook 2.96
    comment: Fresh from a win last time out and a second two starts back, he is in decent heart after just eight days off, and has run over today's trip and going.
    DATA: model 17.9% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 9 Sep Cork Flat 7f Good 11/22; 4 Dec Newcastle (AW) Flat 8f Standard 2/13 fig 60; 11 Dec Southwell (AW) Flat 8f Standard 1/12 fig 60
    DATA for: Has won at this trip or further; Good recent finishing positions
- Dragonflame (hrs_43287741) | 4yo G | 132lb | OR 58 | draw 6 | jockey Kaiya Fraser | trainer Rebecca Menzies (14d 2/23) | headgear v | last run 1 days | form 060711 | MARKET 21.7% | 09:00 median 4.00 | Matchbook 4.40
    DATA: model 16.3% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 21 Nov Newcastle (AW) Flat 12.5f Standard 7/9 fig 48; 4 Dec Newcastle (AW) Flat 8f Standard 1/13 fig 60; 18 Dec Newcastle (AW) Flat 8f Standard 1/11 fig 64
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Tasever (hrs_30765105) | 6yo G | 130lb | OR 56 | draw 8 | jockey David Nolan | trainer Patrick Morris (14d 3/12) | headgear p | last run 7 days | form 077724 | MARKET 12.5% | 09:00 median 7.00 | Matchbook 7.40
    comment: He does come in on a fourth last time out and a second two starts back, has run over today's trip and going, and is back quickly after seven days.
    DATA: model 10.8% | style Prominent (led 23% of runs) | runs in data 17 | last 3: 27 Nov Southwell (AW) Flat 8f Standard 7/13 fig 55; 5 Dec Newcastle (AW) Flat 7f Standard 2/8 fig 57; 12 Dec Newcastle (AW) Flat 8f Standard 4/9 fig 58
    DATA for: Trainer 25% wins (3/12), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 58, 4 lb below field average
- Bajan Bandit (hrs_30192414) | 6yo G | 137lb | OR 63 | draw 2 | jockey Dylan Hogan | trainer Patrick Morris (14d 3/12) | headgear v | last run 7 days | form 321245 | MARKET 9.0% | 09:00 median 9.00 | Matchbook 11.50
    comment: The main risk is a dip in his last two runs, a fourth then a fifth, with only seven days since his last outing.
    DATA: model 14.9% | style Midfield (led 3% of runs) | runs in data 21 | last 3: 5 Nov Chelmsford (AW) Flat 7.5f Standard 2/11 fig 60; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 4/12 fig 65; 12 Dec Wolverhampton (AW) Flat 8.5f Standard 5/7 fig 56
    DATA for: Trainer 25% wins (3/12), last 14 days; Has won at this trip or further
- Titainium (hrs_41130194) | 5yo G | 133lb | OR 59 | draw 3 | jockey Oliver Stammers | trainer Grant Tuer (14d 0/4) | headgear - | last run 16 days | form 694295 | MARKET 8.2% | 09:00 median 9.50 | Matchbook 13.50
    comment: Titainium was fifth last time out, 16 days ago, and has run over today's trip and going, but he is without a win in his last six starts and a second three starts back is his best finish.
    DATA: model 9.9% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 7 Nov Southwell (AW) Flat 8f Standard 2/11 fig 62; 21 Nov Newcastle (AW) Flat 8f Standard 9/13 fig 53; 3 Dec Southwell (AW) Flat 8f Standard 5/10 fig 56
- Mount King (hrs_30330090) | 6yo G | 136lb | OR 62 | draw 7 | jockey Sean Kirrane | trainer Tim Easterby (14d 1/6) | headgear tb | last run 17 days | form 592337 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 16.00
    comment: Mount King is yet to win in his last six, though thirds two and three starts back and a second four runs ago show he's capable of getting involved, and he has run over today's trip and going.
    DATA: model 12.2% | style Held up (led 3% of runs) | runs in data 16 | last 3: 29 Oct Southwell (AW) Flat 8f Standard 3/13 fig 62; 21 Nov Newcastle (AW) Flat 8f Standard 3/13 fig 61; 2 Dec Southwell (AW) Flat 8f Standard 7/12 fig 57
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Starliner (hrs_35729652) | 5yo G | 138lb | OR 64 | draw 5 | jockey William Pyle | trainer Linda Perratt (14d 1/4) | headgear p | last run 14 days | form 188527 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 18.00
    comment: The risk is a seventh last time out and only one win in his last six starts, so consistency is a worry.
    DATA: model 10.0% | style Midfield (led 3% of runs) | runs in data 23 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 5/10 fig 68; 21 Nov Newcastle (AW) Flat 8f Standard 2/13 fig 63; 5 Dec Newcastle (AW) Flat 7f Standard 7/8 fig 50
    DATA for: Best recent form figure 68, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Last-run finishing speed -2.5% vs that field (faded)
- Made All (hrs_37027032) | 5yo G | 136lb | OR 62 | draw 4 | jockey Oisin Orr | trainer Sam England (14d 3/11) | headgear t | last run 7 days | form 365904 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 21.00
    comment: The main risk is that he is yet to win in his last six starts, and 136 lb from stall four is a stiff ask.
    DATA: model 7.9% | style Held up (led 5% of runs) | runs in data 17 | last 3: 27 Oct Wolverhampton (AW) Flat 12f Standard 9/10 fig 56; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 11/12 fig 51; 12 Dec Wolverhampton (AW) Flat 9.5f Standard 4/7 fig 57
    DATA for: Trainer 27% wins (3/11), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 57, 5 lb below field average; Pace: steady gallop likely, hard to come from off the pace

## 5:45 Newcastle (AW) | race_id rac_32308078582 | All-Weather Championship Season 14 Has Begun Handicap Stakes
Flat | Class 6 | 7f14y | going Standard | AW | 10 runners | rating band 0-60 | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Little Roy (hrs_64072988) | 3yo G | 121lb | OR 44 | draw 10 | jockey Edward Greatrex | trainer Hugo Palmer (14d 1/9) | headgear h (1st time) | last run 17 days | form 60935 | MARKET 23.6% | 09:00 median 3.50 | Matchbook 4.10 | CHECK (skip line 3.32)
    comment: He has run over this trip and on this going, and 17 days since his last run is fresh enough.
    DATA: model 8.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 14 Jun Cork Flat 5f Good 9/13; 23 Aug Naas Flat 5f Good 3/19; 2 Dec Southwell (AW) Flat 7f Standard 5/11 fig 41
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Best recent form figure 41, 7 lb below field average; Official rating 44, 8 lb below field average
- Liquid Cooled (hrs_58469243) | 3yo G | 129lb | OR 54 | draw 7 | jockey Andrew Mullen | trainer Ben Haslam (14d 0/4) | headgear - | last run 17 days | form 630714 | MARKET 20.5% | 09:00 median 3.75 | Matchbook 5.00
    comment: Liquid Cooled was a fourth last time out, 17 days ago, and a winner two starts back, so he arrives in decent order and has run over today's trip and going.
    DATA: model 10.8% | style Held up (led 5% of runs) | runs in data 10 | last 3: 30 Oct Newcastle (AW) Flat 6f Standard 7/9 fig 43; 19 Nov Newcastle (AW) Flat 7f Standard 1/13 fig 59; 2 Dec Newcastle (AW) Flat 7f Standard 4/8 fig 49
    DATA for: Best recent form figure 59, 11 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Chapman's Peak (hrs_55978566) | 3yo G | 137lb | OR 62 | draw 6 | jockey Rowan Scott | trainer Ed Dunlop (14d 3/6) | headgear - | last run 10 days | form 423081 | MARKET 14.3% | 09:00 median 5.50 | Matchbook 7.00
    comment: Chapman's Peak arrives a last-time-out winner just ten days ago, and he has run over today's trip and going before, so he is a strong threat. The risk is a modest 8th two starts back, which shows his form can fluctuate under 137 lb from stall six.
    DATA: model 17.6% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 23 Sep Kempton Flat 7f Standard To Slow 13/13; 23 Nov Wolverhampton (AW) Flat 7f Standard 8/11 fig 53; 9 Dec Lingfield (AW) Flat 7f Standard 1/12 fig 60
    DATA for: Best recent form figure 60, 12 lb above field average; Official rating 62, 10 lb above field average; Trainer 50% wins (3/6), last 14 days; Has won at this trip or further
    DATA against: Carries 10 lb more than average
- Archangel Josepi (hrs_56559181) | 3yo G | 129lb | OR 54 | draw 5 | jockey William Pyle | trainer Katie Scott (14d 0/4) | headgear b | last run 7 days | form 526537 | MARKET 11.2% | 09:00 median 8.00 | Matchbook 8.20
    comment: Archangel Josepi is a live threat after a quick seven-day turnaround, having been third two starts back and second five runs ago, and he has run over today's trip and going before. Yet to win in his last six, and a seventh last time out is the worry.
    DATA: model 12.7% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 19 Nov Newcastle (AW) Flat 7f Standard 5/13 fig 58; 2 Dec Newcastle (AW) Flat 7f Standard 3/8 fig 53; 12 Dec Newcastle (AW) Flat 8f Standard 7/9 fig 40
    DATA for: Best recent form figure 58, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Henry Halflight (hrs_61242069) | 3yo G | 135lb | OR 60 | draw 8 | jockey Billy Garritty | trainer Liam Bailey (14d 0/2) | headgear p | last run 17 days | form 806057 | MARKET 10.2% | 09:00 median 8.50 | Matchbook 9.20
    comment: Henry Halflight is yet to win in his last six starts, but he's fresh enough after 17 days off and has run over today's trip and going before.
    DATA: model 10.1% | style Midfield (led 23% of runs) | runs in data 9 | last 3: 20 Oct Newcastle (AW) Flat 8f Standard 12/12 fig 32; 21 Nov Newcastle (AW) Flat 7f Standard 5/13 fig 64; 2 Dec Newcastle (AW) Flat 8f Standard 7/10 fig 53
    DATA for: Best recent form figure 64, 16 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 60, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average
- Ganthorpe (hrs_58347884) | 3yo G | 121lb | OR 46 | draw 2 | jockey Joanna Mason | trainer Michael & David Easterby (14d 1/15) | headgear - | last run 24 days | form 770092 | MARKET 7.2% | 09:00 median 13.00 | Matchbook 12.50
    comment: Ganthorpe bounced back with a second last time out, but that sits among a run of seventh, seventh and two unplaced efforts, and he is yet to win in his last six.
    DATA: model 4.0% | style Prominent (led 5% of runs) | runs in data 14 | last 3: 14 Sep Thirsk Flat 6f Good 10/11; 23 Sep Redcar Flat 7f Good 9/12; 25 Nov Newcastle (AW) Flat 7f Standard 2/12 fig 46
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 46, 6 lb below field average
- Danrana (hrs_54965519) | 3yo F | 127lb | OR 52 | draw 4 | jockey Oisin Orr | trainer Fionn McSharry (14d 0/2) | headgear t (1st time) | last run 17 days | form 058047 | MARKET 4.8% | 09:00 median 19.00 | Matchbook 18.50
    comment: Danrana has run over today's trip and on this going, and 17 days since her last run is fine, but she's winless in her last six, finishing seventh last time out, with a fourth two starts back her best recent effort.
    DATA: model 7.9% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 24 Sep Southwell Flat 8.1f Standard 12/13; 19 Nov Newcastle (AW) Flat 7f Standard 4/13 fig 58; 2 Dec Southwell (AW) Flat 7f Standard 7/11 fig 46
    DATA for: Best recent form figure 58, 10 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); First-time headgear
- Ice Show (hrs_63810131) | 3yo F | 132lb | OR 57 | draw 9 | jockey Mark Winn | trainer David O'Meara (14d 1/13) | headgear h | last run 17 days | form 603105 | MARKET 4.5% | 09:00 median 19.00 | Matchbook 22.00
    DATA: model 21.9% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 2 Oct Newcastle Flat 7.1f Standard 1/12; 12 Oct Newcastle Flat 8f Standard 12/13; 2 Dec Newcastle (AW) Flat 7f Standard 5/8 fig 48
    DATA for: Official rating 57, 5 lb above field average; Has won at this trip or further
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights)
- Arc La Shari (hrs_58745512) | 3yo F | 123lb | OR 48 | draw 3 | jockey Jack Callan | trainer Ivan Furtado (14d 2/19) | headgear - | last run 16 days | form 070676 | MARKET 3.2% | 09:00 median 29.00 | Matchbook 29.00
    comment: Arc La Shari is winless in her last six, finishing sixth last time out and seventh two starts back, though she's fresh enough after 16 days and has run over today's trip and going.
    DATA: model 6.1% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 5 Oct Kempton Flat 7f Standard To Slow 6/10; 17 Oct Southwell (AW) Flat 6f Standard 7/12 fig 48; 3 Dec Southwell (AW) Flat 6f Standard 6/13 fig 46
    DATA against: Poor recent finishing positions
- Rohini (hrs_55304207) | 3yo F | 121lb | OR 39 | draw 1 | jockey Faye McManoman | trainer Brian Rothwell (14d 0/2) | headgear p | last run 15 days | form 7-8760 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 590.00
    comment: Rohini is hard to fancy, winless in her last five and finishing unplaced last time, with a sixth, seventh, eighth and seventh before that.
    DATA: model 0.9% | style Held up (led 4% of runs) | runs in data 4 | last 3: 7 Jul Wolverhampton Flat 5.1f Standard 7/7; 3 Aug Ripon Flat 6f Good 6/6; 4 Dec Newcastle (AW) Flat 5f Standard 13/14 fig 0
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 0, 48 lb below field average; Recent figures 39 lb below its current mark (looks high in the weights); Official rating 39, 13 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 6:15 Newcastle (AW) | race_id rac_32308080519 | Midnite Ain't Your Grandad's Bookie Handicap Stakes (Div I)
Flat | Class 6 | 6f | going Standard | AW | 12 runners | rating band 0-65 | age 3yo+
DATA pace: Lone leader - Lord Abama is the only habitual front-runner and may be allowed an easy lead.
- Habrdi (hrs_36454159) | 5yo G | 134lb | OR 64 | draw 9 | jockey James Sullivan | trainer Ruth Carr (14d 0/14) | headgear p | last run 15 days | form 623422 | MARKET 14.5% | 09:00 median 5.50 | Matchbook 6.40 | CHECK (skip line 5.22)
    comment: Habrdi has been placed in four of his last six, including seconds last time out and two starts back, and he's fresh from a 15-day break with experience of today's trip and going.
    DATA: model 11.1% | style Prominent (led 8% of runs) | runs in data 12 | last 3: 11 Jun Catterick Flat 7f Good To Soft 4/6; 21 Nov Newcastle (AW) Flat 6f Standard 2/13 fig 64; 4 Dec Newcastle (AW) Flat 6f Standard 2/13 fig 65
    DATA for: Best recent form figure 65, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Tiriac (hrs_32538737) | 6yo G | 133lb | OR 63 | draw 6 | jockey David Nolan | trainer Paul Midgley (14d 0/4) | headgear - | wind surgery | last run 50 days | form 656466 | MARKET 14.1% | 09:00 median 6.00 | Matchbook 6.00
    comment: The risk is a winless run, with sixth last time out and no finish better than fourth in his last six, plus 50 days off.
    DATA: model 9.0% | style Held up (led 4% of runs) | runs in data 11 | last 3: 1 Oct Nottingham Flat 6.1f Good 4/15; 13 Oct Leicester Flat 6f Good To Soft 6/18; 30 Oct Newcastle (AW) Flat 6f Standard 6/11 fig 59
- Raatea (hrs_19681459) | 9yo G | 135lb | OR 65 | draw 11 | jockey Rowan Scott | trainer Julie Camacho (14d 1/11) | headgear hp | last run 14 days | form 040076 | MARKET 12.8% | 09:00 median 6.50 | Matchbook 7.20
    comment: His 74 rating sits well clear of his official mark of 65, off 135 lb from stall 11.
    DATA: model 5.3% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 7 Nov Doncaster Flat 7f Good To Soft 12/12 fig 34; 23 Nov Newcastle (AW) Flat 6f Standard 7/8 fig 57; 5 Dec Newcastle (AW) Flat 6f Standard 6/9 fig 61
    DATA for: Official rating 65, 6 lb above field average
    DATA against: Poor recent finishing positions; Carries 6 lb more than average; Aged 9, older than most of this field
- Brazen Idol (hrs_23566452) | 7yo G | 135lb | OR 65 | draw 4 | jockey Sean Dylan Bowen | trainer John Ryan (14d 0/2) | headgear - | last run 10 days | form 004272 | MARKET 12.1% | 09:00 median 6.50 | Matchbook 7.80
    comment: The one concern is that he's yet to win in his last six starts, carrying 135 lb from draw 4.
    DATA: model 20.3% | style Prominent (led 5% of runs) | runs in data 12 | last 3: 12 Oct Newcastle Flat 6f Standard 2/12; 20 Oct Newcastle (AW) Flat 5f Standard 7/13 fig 57; 9 Dec Kempton (AW) Flat 6f Standard / Slow 2/11 fig 68
    DATA for: Best recent form figure 68, 10 lb above field average; Official rating 65, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Lord Abama (hrs_27166524) | 7yo G | 126lb | OR 56 | draw 10 | jockey Jack Callan | trainer Michael Dods (14d 0/4) | headgear b | last run 17 days | form 341315 | MARKET 8.4% | 09:00 median 10.00 | Matchbook 11.00
    comment: He has run over today's trip and going and is fit after 17 days, though 126 lb from draw 10 is a lot to carry.
    DATA: model 8.3% | style Leader (led 29% of runs) | runs in data 14 | last 3: 6 Nov Newcastle (AW) Flat 6f Standard 3/14 fig 55; 23 Nov Newcastle (AW) Flat 6f Standard 1/13 fig 58; 2 Dec Newcastle (AW) Flat 6f Standard 5/14 fig 48
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead; Course: front-runners have won 1.3× their fair share at 6f here
- Bright (hrs_34874399) | 6yo G | 133lb | OR 63 | draw 2 | jockey Jonny Peate | trainer Mark Loughnane (14d 1/18) | headgear p | last run 15 days | form 700893 | MARKET 8.3% | 09:00 median 8.00 | Matchbook 14.00
    comment: The one worry is a string of modest efforts before that, including a ninth two starts back.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 30 Oct Newcastle (AW) Flat 6f Standard 8/11 fig 59; 21 Nov Newcastle (AW) Flat 6f Standard 9/13 fig 55; 4 Dec Newcastle (AW) Flat 6f Standard 3/13 fig 63
    DATA for: Best recent form figure 63, 5 lb above field average
- Too Much (hrs_33177837) | 6yo M | 132lb | OR 62 | draw 5 | jockey Kaiya Fraser | trainer David Thompson (14d 0/4) | headgear h | last run 15 days | form 862823 | MARKET 7.6% | 09:00 median 9.00 | Matchbook 14.00
    comment: Too Much arrives fresh from a creditable third last time out, 15 days ago, and a second two starts back, with experience of today's trip and going. She remains winless in her last six, though, and 132 lb from stall five asks plenty.
    DATA: model 9.8% | style Prominent (led 5% of runs) | runs in data 12 | last 3: 21 Nov Newcastle (AW) Flat 6f Standard 8/13 fig 52; 23 Nov Newcastle (AW) Flat 5f Standard 2/13 fig 61; 4 Dec Newcastle (AW) Flat 5f Standard 3/14 fig 68
    DATA for: Best recent form figure 68, 10 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
- Operation Gimcrack (hrs_29227212) | 6yo G | 131lb | OR 61 | draw 3 | jockey Paul Mulrennan | trainer Bryan & Beth Smart (14d 0/6) | headgear - | last run 28 days | form 062318 | MARKET 6.0% | 09:00 median 15.00 | Matchbook 14.50
    comment: Operation Gimcrack was well beaten when eighth last time out, though he won two starts back and has been in the frame in two of his other recent runs; he has run over today's trip and going.
    DATA: model 10.1% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 20 Aug Newcastle Flat 6f Standard 3/14; 19 Sep Newcastle Flat 6f Standard 1/10; 21 Nov Newcastle (AW) Flat 7f Standard 8/13 fig 52
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 52, 6 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Asadjumeirah (hrs_21964040) | 8yo G | 128lb | OR 58 | draw 12 | jockey Ethan Tindall(5) | trainer Antony Brittain (14d 0/9) | headgear tp | last run 15 days | form 161237 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 19.50
    comment: Fifteen days since his last run and previous experience of today's trip and going are small positives, with him carrying 128 lb from draw 12.
    DATA: model 8.1% | style Midfield (led 3% of runs) | runs in data 17 | last 3: 19 Sep Newcastle Flat 6f Standard 2/10; 7 Oct Nottingham Flat 6.1f Good To Soft 3/14; 4 Dec Newcastle (AW) Flat 6f Standard 7/13 fig 55
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Ottawa (hrs_46233789) | 4yo G | 123lb | OR 53 | draw 1 | jockey Cian Horgan(5) | trainer Liam Bailey (14d 0/2) | headgear tp | last run 17 days | form 004533 | MARKET 4.5% | 09:00 median 15.00 | Matchbook 26.00
    comment: Ottawa is winless in his last six, though back-to-back thirds last time out and two starts back show he is not out of form, and he has run over today's trip and going.
    DATA: model 4.7% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 21 Sep Hamilton Flat 6f Soft 5/7; 27 Oct Catterick Flat 6f Soft 3/10 fig 53; 2 Dec Newcastle (AW) Flat 6f Standard 3/14 fig 53
    DATA for: Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 53, 5 lb below field average; Official rating 53, 6 lb below field average
- Kitaab (hrs_26342974) | 7yo G | 116lb | OR 45 | draw 7 | jockey Aiden Brookes | trainer Philip Kirby (14d 0/12) | headgear - | last run 15 days | form 470994 | MARKET 3.6% | 09:00 median 17.00 | Matchbook 36.00
    comment: He has run over today's trip and going and is fresh enough after 15 days, but that is thin comfort from draw 7.
    DATA: model 0.9% | style Prominent (led 4% of runs) | runs in data 14 | last 3: 16 Oct Newcastle (AW) Flat 7f Standard 9/9 fig 28; 30 Oct Newcastle (AW) Flat 7f Standard 9/10 fig 19; 4 Dec Newcastle (AW) Flat 6f Standard 4/13 fig 43
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 43, 15 lb below field average; Official rating 45, 14 lb below field average; Trainer 0 wins from 12 runs, last 14 days
- Sunday River (hrs_49141869) | 3yo F | 128lb | OR 58 | draw 8 | jockey Dale Swift | trainer Brian Ellison (14d 1/11) | headgear p | last run 16 days | form -33050 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 34.00
    comment: Sunday River is hard to fancy, unplaced last time out and without a win in her last five starts, though a third four starts back and another five starts back show she can hit the frame.
    DATA: model 4.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 26 Oct Redcar Flat 6f Heavy 13/14 fig 34; 23 Nov Newcastle (AW) Flat 5f Standard 5/13 fig 56; 3 Dec Southwell (AW) Flat 6f Standard 11/13 fig 47

## 6:45 Newcastle (AW) | race_id rac_32308363321 | Midnite Ain't Your Grandad's Bookie Handicap Stakes (Div II)
Flat | Class 6 | 6f | going Standard | AW | 11 runners | rating band 0-65 | age 3yo+
DATA pace: Even - Two likely leaders (Lumenbourg, Water of Leith). A fair, even gallop is most likely.
- Lumenbourg (hrs_37807098) | 5yo G | 131lb | OR 61 | draw 2 | jockey Rhys Elliott(5) | trainer Katie Scott (14d 0/4) | headgear v | last run 1 days | form 230334 | MARKET 19.3% | 09:00 median 4.33 | Matchbook 4.60 | CHECK (skip line 4.11)
    comment: Lumenbourg is consistent without getting his head in front, finishing fourth last time out, and third two and three starts back, but he is yet to win in his last six. He has run over today's trip and going and is back after just one day, and carries a mid-range 131 lb from stall two.
    DATA: model 15.9% | style Leader (led 43% of runs) | runs in data 12 | last 3: 23 Nov Newcastle (AW) Flat 6f Standard 3/10 fig 63; 2 Dec Newcastle (AW) Flat 6f Standard 3/11 fig 63; 18 Dec Newcastle (AW) Flat 6f Standard 4/7 fig 58
    DATA for: Best recent form figure 63, 6 lb above field average; Has won at this trip or further; Good recent finishing positions; Course: front-runners have won 1.3× their fair share at 6f here
- Woolridge (hrs_54712217) | 4yo G | 133lb | OR 63 | draw 7 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/21) | headgear p | last run 15 days | form 813041 | MARKET 14.6% | 09:00 median 5.50 | Matchbook 6.40
    comment: Winner last time out and two wins in his last six starts, with a fourth two starts back, Woolridge arrives fresh after 15 days and has run over today's trip and going before.
    DATA: model 11.9% | style Prominent (led 29% of runs) | runs in data 13 | last 3: 5 Nov Chelmsford (AW) Flat 6f Standard 10/10 fig 42; 25 Nov Newcastle (AW) Flat 5f Standard 4/14 fig 61; 4 Dec Newcastle (AW) Flat 6f Standard 1/13 fig 64
    DATA for: Best recent form figure 64, 7 lb above field average; Trainer 24% wins (5/21), last 14 days; Has won at this trip or further
- The Green Man (hrs_29761508) | 7yo G | 134lb | OR 64 | draw 4 | jockey Clifford Lee | trainer Philip Kirby (14d 0/12) | headgear tv | last run 26 days | form 046757 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 6.60
    comment: Yet to win in his last six, he is a seventh last time out, so that is the one reservation.
    DATA: model 9.4% | style Held up (led 4% of runs) | runs in data 14 | last 3: 12 Oct Newcastle Flat 6f Standard 7/11; 30 Oct Newcastle (AW) Flat 6f Standard 5/11 fig 66; 23 Nov Newcastle (AW) Flat 6f Standard 7/10 fig 63
    DATA for: Best recent form figure 66, 9 lb above field average
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Havanagreattime (hrs_36302553) | 5yo G | 132lb | OR 62 | draw 9 | jockey James Sullivan | trainer Ruth Carr (14d 0/14) | headgear - | last run 15 days | form 009925 | MARKET 12.4% | 09:00 median 6.00 | Matchbook 8.40
    comment: Havanagreattime showed a glimmer with a second two starts back and a fifth last time out just 15 days ago, and he has run over today's trip and going, but he is winless in his last six and carries 132 lb from stall 9.
    DATA: model 12.7% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 6 Nov Newcastle (AW) Flat 6f Standard 9/14 fig 60; 21 Nov Newcastle (AW) Flat 6f Standard 2/13 fig 64; 4 Dec Newcastle (AW) Flat 6f Standard 5/13 fig 61
    DATA for: Best recent form figure 64, 7 lb above field average
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Blazing Son (hrs_21648984) | 8yo G | 134lb | OR 64 | draw 11 | jockey Paul Mulrennan | trainer Bryan & Beth Smart (14d 0/6) | headgear - | last run 15 days | form 308136 | MARKET 12.1% | 09:00 median 7.00 | Matchbook 7.40
    comment: The main risk is a sixth last time out, while he carries 134 lb from draw 11.
    DATA: model 20.5% | style Prominent (led 23% of runs) | runs in data 12 | last 3: 2 Oct Newcastle Flat 6f Standard 1/10; 6 Nov Newcastle (AW) Flat 6f Standard 3/14 fig 66; 4 Dec Newcastle (AW) Flat 6f Standard 6/13 fig 62
    DATA for: Best recent form figure 66, 9 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Pit Boss (hrs_40725888) | 4yo G | 126lb | OR 56 | draw 1 | jockey Cian Horgan(5) | trainer Liam Bailey (14d 0/2) | headgear tb | last run 14 days | form 836492 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.00
    comment: Pit Boss was second last time out, but he is yet to win in his last six starts and has finished ninth, fourth, sixth, third and eighth before that, so he is hard to fancy.
    DATA: model 7.8% | style Held up (led 4% of runs) | runs in data 18 | last 3: 6 Nov Newcastle (AW) Flat 6f Standard 4/14 fig 60; 2 Dec Newcastle (AW) Flat 6f Standard 9/11 fig 48; 5 Dec Newcastle (AW) Flat 7f Standard 2/8 fig 55
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Ay Gee Ell (hrs_42615867) | 4yo G | 131lb | OR 61 | draw 5 | jockey David Nolan | trainer Paul Midgley (14d 0/4) | headgear - | wind surgery | last run 140 days | form 048997 | MARKET 6.5% | 09:00 median 12.00 | Matchbook 14.50
    comment: The risk is a poor recent book, with a seventh last time out and 140 days off.
    DATA: model 3.2% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 16 Jun Beverley Flat 5f Good 9/9; 11 Jul Chester Flat 5.1f Good 9/11; 1 Aug Doncaster Flat 6f Good To Firm 7/8
    DATA against: Poor recent finishing positions; Returns from a 140-day break
- Water of Leith (hrs_21972587) | 8yo G | 127lb | OR 57 | draw 10 | jockey Lauren Young(5) | trainer Jim Goldie (14d 0/9) | headgear - | last run 15 days | form 365069 | MARKET 6.2% | 09:00 median 11.00 | Matchbook 17.50
    comment: Water of Leith is yet to win in his last six, with a ninth last time out and a sixth two starts back, though a third six starts back shows a better level, and he has run over today's trip and going.
    DATA: model 5.4% | style Prominent (led 43% of runs) | runs in data 18 | last 3: 8 Aug Ayr Flat 5f Good 12/12; 23 Nov Newcastle (AW) Flat 5f Standard 6/13 fig 55; 4 Dec Newcastle (AW) Flat 5f Standard 9/14 fig 55
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Poor recent finishing positions; Aged 8, older than most of this field
- Dark Kestrel (hrs_31492755) | 6yo G | 135lb | OR 65 | draw 6 | jockey Cam Hardie | trainer Antony Brittain (14d 0/9) | headgear tv | last run 15 days | form 738608 | MARKET 4.0% | 09:00 median 17.00 | Matchbook 32.00
    comment: The risk is a form line of an eighth last time out and a third five starts back as his only top-three finish.
    DATA: model 7.6% | style Held up (led 4% of runs) | runs in data 15 | last 3: 21 Jul Nottingham Flat 6.1f Good To Firm 6/8; 17 Nov Southwell (AW) Flat 5f Standard 10/13 fig 60; 4 Dec Newcastle (AW) Flat 5f Standard 8/10 fig 57
    DATA for: Official rating 65, 6 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Poor recent finishing positions; Carries 5 lb more than average
- Cast No Shadow (hrs_36386959) | 5yo G | 128lb | OR 58 | draw 3 | jockey Oisin Orr | trainer Hugo Palmer (14d 1/9) | headgear b | last run 26 days | form 807-80 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 65.00
    comment: Winless in his last five, Cast No Shadow has finished unplaced, eighth, seventh, unplaced and eighth, so he is hard to fancy, though he has run over today's trip and going before and returns after 26 days.
    DATA: model 4.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 22 Jan Southwell Flat 5f Standard 8/8; 23 Nov Newcastle (AW) Flat 5f Standard 12/13 fig 47
    DATA against: Best recent form figure 47, 10 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- East Tyrone (hrs_41130110) | 4yo G | 116lb | OR 43 | draw 8 | jockey Aiden Brookes | trainer Philip Kirby (14d 0/12) | headgear p | last run 15 days | form 733990 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 110.00
    comment: East Tyrone is yet to win in his last six starts and comes here unplaced last time, with a ninth two starts back and another ninth three starts back, so he is hard to fancy. On the plus side, he has run over today's trip and going, was third four and five starts back, and is fresh enough after 15 days.
    DATA: model 1.4% | style Held up (led 3% of runs) | runs in data 14 | last 3: 21 May Catterick Flat 7f Good 9/11; 5 Jun Thirsk Flat 6f Good 9/10; 4 Dec Newcastle (AW) Flat 6f Standard 12/13 fig 29
    DATA for: Has won at this trip or further; Carries 14 lb less than average
    DATA against: Best recent form figure 29, 28 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Official rating 43, 16 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Poor recent finishing positions

## 7:15 Newcastle (AW) | race_id rac_32308082456 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 6 | 5f | going Standard | AW | 13 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - Until Dawn is the only habitual front-runner and may be allowed an easy lead.
- Uncle Sam (hrs_412652982) | 4yo G | 137lb | OR 57 | draw 1 | jockey Oisin Orr | trainer Ray Craggs (14d 1/3) | headgear p | last run 7 days | form 323121 | MARKET 33.6% | 09:00 median 2.38 | Matchbook 2.64
    comment: Uncle Sam arrives in cracking form, a winner last time out, a second two starts back, and another winner three starts back, and he has run over today's trip and going before.
    DATA: model 23.5% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 21 Nov Newcastle (AW) Flat 5f Standard 1/14 fig 58; 2 Dec Newcastle (AW) Flat 6f Standard 2/14 fig 58; 12 Dec Wolverhampton (AW) Flat 5f Standard 1/11 fig 56
    DATA for: Best recent form figure 58, 6 lb above field average; Official rating 57, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Gustav Graves (hrs_24698562) | 8yo G | 132lb | OR 52 | draw 11 | jockey Joanna Mason | trainer Derek Shaw (14d 0/7) | headgear - | last run 7 days | form 685353 | MARKET 11.2% | 09:00 median 6.00 | Matchbook 9.60
    comment: Gustav Graves was third last time out, and a fifth two starts back, a solid enough profile, and he has run over today's trip and on this going before, but he is yet to win in his last six starts.
    DATA: model 10.9% | style Held up (led 5% of runs) | runs in data 14 | last 3: 23 Nov Wolverhampton (AW) Flat 5f Standard 3/10 fig 53; 30 Nov Wolverhampton (AW) Flat 5f Standard 5/10 fig 51; 12 Dec Wolverhampton (AW) Flat 5f Standard 3/11 fig 50
    DATA for: Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Ganesha (hrs_35624883) | 5yo G | 130lb | OR 50 | draw 13 | jockey Rowan Scott | trainer Phillip Makin (14d 0/7) | headgear p | last run 28 days | form 605075 | MARKET 8.3% | 09:00 median 10.00 | Matchbook 11.00
    comment: The main risk is that he is winless in his last six starts, never finishing closer than fifth.
    DATA: model 4.2% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 12 Oct Musselburgh Flat 5f Good To Soft 12/14; 4 Nov Musselburgh Flat 5f Soft 7/11 fig 43; 21 Nov Newcastle (AW) Flat 5f Standard 5/14 fig 50
- Until Dawn (hrs_42451892) | 4yo F | 133lb | OR 53 | draw 5 | jockey Tom Eaves | trainer Alan Brown (14d 0/7) | headgear p (1st time) | last run 8 days | form 367784 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 11.50
    comment: The risk is a winless sequence in her last six starts, with a third six starts back her best finish.
    DATA: model 10.5% | style Leader (led 57% of runs) | runs in data 7 | last 3: 25 Nov Newcastle (AW) Flat 5f Standard 7/14 fig 53; 4 Dec Newcastle (AW) Flat 5f Standard 8/14 fig 57; 11 Dec Southwell (AW) Flat 5f Standard 4/12 fig 56
    DATA for: Best recent form figure 57, 5 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); First-time headgear; Pace: may get an uncontested lead
- Knicks (hrs_35730023) | 5yo G | 135lb | OR 55 | draw 14 | jockey Billy Garritty | trainer Michael & David Easterby (14d 1/15) | headgear - | last run 25 days | form 730440 | MARKET 7.8% | 09:00 median 11.00 | Matchbook 11.00
    DATA: model 10.5% | style Held up (led 4% of runs) | runs in data 13 | last 3: 5 Oct Pontefract Flat 5f Good 4/12; 27 Oct Catterick Flat 6f Soft 4/10 fig 65; 24 Nov Wolverhampton (AW) Flat 6f Standard 11/13 fig 43
    DATA for: Best recent form figure 65, 13 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Official rating 55, 5 lb above field average
    DATA against: Carries 5 lb more than average
- South Shore Island (hrs_42005376) | 4yo G | 126lb | OR 46 | draw 3 | jockey Molly Keegan-Price(7) | trainer Lizzie Quinlan (14d 0/10) | headgear tp | last run 15 days | form 245335 | MARKET 7.7% | 09:00 median 10.00 | Matchbook 12.50
    comment: South Shore Island has been consistent without a win, finishing third twice and second six starts back, and he returns just 15 days after a fifth last time out.
    DATA: model 7.2% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 19 Sep Newcastle Flat 5f Standard 3/9; 25 Nov Newcastle (AW) Flat 5f Standard 3/14 fig 51; 4 Dec Newcastle (AW) Flat 5f Standard 5/14 fig 52
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Reenie's Dream (hrs_51766792) | 4yo F | 131lb | OR 51 | draw 10 | jockey Paul Mulrennan | trainer Bryan & Beth Smart (14d 0/6) | headgear h | last run 17 days | form 841660 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 17.50
    comment: Reenie's Dream won four starts back but has since managed a sixth, another sixth and an unplaced effort last time, though she's fresh enough after 17 days and has run over today's trip and going.
    DATA: model 5.5% | style Held up (led 8% of runs) | runs in data 10 | last 3: 12 Oct Newcastle Flat 6f Standard 6/12; 23 Nov Newcastle (AW) Flat 6f Standard 6/13 fig 50; 2 Dec Newcastle (AW) Flat 6f Standard 12/14 fig 42
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Shatin Venture (hrs_36035916) | 5yo G | 126lb | OR 46 | draw 12 | jockey Kaiya Fraser | trainer Linda Perratt (14d 1/4) | headgear - | last run 24 days | form 599230 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 22.00
    DATA: model 6.1% | style Held up (led 8% of runs) | runs in data 9 | last 3: 25 Sep Newcastle Flat 5f Standard 2/8; 16 Oct Newcastle (AW) Flat 5f Standard 3/10 fig 46; 25 Nov Newcastle (AW) Flat 5f Standard 10/14 fig 37
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 46, 6 lb below field average
- Great Success (hrs_55882456) | 3yo G | 126lb | OR 45 | draw 2 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/21) | headgear b | last run 28 days | form 500594 | MARKET 4.0% | 09:00 median 17.00 | Matchbook 28.00
    comment: Winless in his last six, Great Success is hard to fancy, though a fourth last time out, 28 days ago, is his best recent effort and he has run over today's trip and on this going.
    DATA: model 4.1% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 16 Oct Newcastle (AW) Flat 5f Standard 5/10 fig 47; 26 Oct Southwell (AW) Flat 5f Standard 9/9 fig 21; 21 Nov Newcastle (AW) Flat 5f Standard 4/14 fig 49
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Trainer 24% wins (5/21), last 14 days
- Auntie Jo (hrs_41877675) | 4yo F | 130lb | OR 50 | draw 9 | jockey Sean Dylan Bowen | trainer Katie Scott (14d 0/4) | headgear - | last run 15 days | form 373687 | MARKET 3.9% | 09:00 median 17.00 | Matchbook 28.00
    comment: Auntie Jo is winless in her last six, with a seventh last time out and a third six starts back the best of a patchy run, though she's fresh enough after 15 days and has run over today's trip and going.
    DATA: model 5.2% | style Held up (led 4% of runs) | runs in data 20 | last 3: 7 Nov Southwell (AW) Flat 6f Standard 6/11 fig 49; 25 Nov Newcastle (AW) Flat 5f Standard 8/14 fig 48; 4 Dec Newcastle (AW) Flat 5f Standard 7/14 fig 53
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Wrestling Revenue (hrs_36234639) | 5yo G | 131lb | OR 51 | draw 8 | jockey Andrew Mullen | trainer Stephen Hanlon (14d 0/1) | headgear - | last run 24 days | form 756540 | MARKET 2.7% | 09:00 median 23.00 | Matchbook 44.00
    comment: Winless in his last six, Wrestling Revenue has at least been consistent, finishing fourth two starts back and fifth three starts back before going unplaced last time, and he has run over today's trip and going. Off 131 lb from stall eight, he looks short of a leading chance.
    DATA: model 6.7% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 12 Sep Musselburgh Flat 5f Good 5/11; 16 Oct Redcar Flat 5f Good 4/10 fig 53; 25 Nov Newcastle (AW) Flat 5f Standard 12/14 fig 41
- Pinpoint (hrs_34473257) | 5yo G | 126lb | OR 44 | draw 6 | jockey Tom Kiely-Marshall(3) | trainer Suzzanne France (14d 0/2) | headgear - | last run 53 days | form 624365 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 55.00
    comment: Pinpoint is winless in his last six, though a second five starts back and a third three starts back show he can reach the frame, but he was only fifth last time out and returns after 53 days off.
    DATA: model 4.9% | style Held up (led 4% of runs) | runs in data 7 | last 3: 8 Aug Redcar Flat 5f Good To Firm 3/7; 9 Sep Redcar Flat 6f Good 6/16; 27 Oct Catterick Flat 6f Soft 5/10 fig 36
    DATA against: Best recent form figure 36, 16 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 44, 6 lb below field average
- The Cyprus Pearl (hrs_61943371) | 3yo F | 126lb | OR 46 | draw 4 | jockey Sean Kirrane | trainer Alan Brown (14d 0/7) | headgear - | last run 194 days | form 9969 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 320.00
    comment: The Cyprus Pearl has finished ninth, sixth, ninth and ninth in her last four, and she returns after 194 days off, so she is hard to fancy.
    DATA: model 0.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 29 Apr Southwell Flat 6.1f Standard 9/9; 19 May Newcastle Flat 5f Standard 6/6; 8 Jun Carlisle Flat 5.8f Soft 9/9
    DATA against: Poor recent finishing positions; Returns from a 194-day break
