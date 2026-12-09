# Card review packet: Kempton (AW), 2026-12-09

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
{"meeting": "kempton_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 4:30 Kempton (AW) | race_id rac_32306993862 | Try Unibet's New Smartview Racecards Apprentice Handicap Stakes
Flat | Class 5 | 1m3f219y | going Standard / Slow | AW | 9 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Three Socks On (hrs_55700904) | 3yo G | 137lb | OR 68 | draw 5 | jockey Owen Lewis | trainer Roger Teal (14d 1/10) | headgear - | last run 35 days | form 143341 | MARKET 26.9% | 09:00 median 1.91 | Matchbook 1.95
    comment: Three Socks On arrives a last-time-out winner, with a fourth two starts back and a third three starts back, and he has run over today's trip and going before.
    DATA: model 25.7% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 11 Jul Salisbury Flat 9.9f Good To Firm 3/5; 14 Sep Kempton Flat 11f Standard To Slow 4/9; 4 Nov Kempton (AW) Flat 12f Standard / Slow 1/14 fig 71
    DATA for: Best recent form figure 71, 16 lb above field average; Official rating 68, 7 lb above field average; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Harlington (hrs_37932363) | 5yo G | 139lb | OR 66 | draw 9 | jockey Jake Dickson | trainer Charlie Clover (14d 0/4) | headgear - | last run 21 days | form 338520 | MARKET 19.0% | 09:00 median 6.00 | Matchbook 1.10
    comment: Harlington has been consistent without a win, with a second two starts back and thirds five and six runs ago, and he has run over today's trip and going after a 21-day break.
    DATA: model 12.7% | style Held up (led 4% of runs) | runs in data 10 | last 3: 24 Jul Sandown Flat 9.9f Good To Firm 5/6; 9 Oct Kempton Flat 12f Standard To Slow 2/7; 18 Nov Kempton (AW) Flat 12f Standard / Slow 12/13 fig 54
    DATA against: Recent figures 12 lb below its current mark (looks high in the weights); Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 12f here
- Tortured Soul (hrs_36738604) | 6yo G | 138lb | OR 65 | draw 8 | jockey Darragh O'Sullivan(3) | trainer Tony Carroll (14d 3/52) | headgear - | last run 6 days | form 097943 | MARKET 18.9% | 09:00 median 2.20 | Matchbook 4.20
    comment: Tortured Soul comes here in the best form of his recent run, third last time out and a fourth two starts back, and he is fresh from a quick six-day turnaround.
    DATA: model 15.0% | style Midfield (led 5% of runs) | runs in data 15 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 9/9 fig 49; 21 Nov Lingfield (AW) Flat 12f Standard 4/12 fig 65; 3 Dec Southwell (AW) Flat 11f Standard 3/10 fig 64
    DATA for: Best recent form figure 65, 10 lb above field average
- Thisonesforyou (hrs_56094878) | 3yo G | 132lb | OR 63 | draw 4 | jockey H. J. Horgan | trainer Olly Murphy (14d 11/52) | headgear - | last run 16 days | form -93441 | MARKET 11.1% | 09:00 median 5.00 | Matchbook 5.00
    comment: Fresh from a win last time out just 16 days ago, Thisonesforyou followed two fourths in the two runs before that, so his form is solid.
    DATA: model 12.9% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 10 Sep Lingfield Flat 10f Standard 1/10; 3 Nov Warwick Hurdle 16f Good 1/7 fig 112; 23 Nov Kempton Hurdle 16f Good 7/10
    DATA for: Trainer 21% wins (11/52), last 14 days; Good recent finishing positions
- Champion Lawman (hrs_52236177) | 3yo C | 138lb | OR 69 | draw 6 | jockey Harry Vigors | trainer Charlie Johnston (14d 1/11) | headgear p (1st time) | last run 15 days | form 454 | MARKET 8.9% | 09:00 median 6.50 | Matchbook 4.40
    comment: The risk is that he is yet to break his duck in his last three starts and carries 138 lb.
    DATA: model 13.5% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 28 Apr Lingfield Flat 8f Standard 4/12; 26 May Redcar Flat 10f Good To Firm 5/6; 24 Nov Lingfield (AW) Flat 12f Standard 4/7 fig 65
    DATA for: Best recent form figure 65, 10 lb above field average; Official rating 69, 8 lb above field average; First-time headgear
- Maywedance (hrs_44721705) | 4yo F | 125lb | OR 52 | draw 3 | jockey Donagh Murphy(3) | trainer John O'Shea (14d 1/5) | headgear p | last run 56 days | form 358596 | MARKET 5.6% | 09:00 median 11.00 | Matchbook 6.00
    comment: Winless in her last six, Maywedance has finished sixth, ninth, fifth, eighth and fifth since a third six starts back, and she returns after 56 days off.
    DATA: model 3.9% | style Held up (led 3% of runs) | runs in data 14 | last 3: 9 Sep Kempton Flat 11f Standard To Slow 5/12; 23 Sep Kempton Flat 11f Standard To Slow 9/14; 14 Oct Kempton (AW) Flat 11f Standard / Slow 6/9 fig 50
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Carries 8 lb less than average
    DATA against: Best recent form figure 50, 5 lb below field average; Official rating 52, 9 lb below field average; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 12f here
- Letmebetheboss (hrs_36023456) | 5yo G | 128lb | OR 55 | draw 1 | jockey Myla Coppins(3) | trainer Tony Carroll (14d 3/52) | headgear tb (1st time) | last run 18 days | form -79800 | MARKET 3.3% | 09:00 median 26.00 | Matchbook 7.00
    comment: Letmebetheboss is winless in his last five, unplaced twice lately after an eighth, a ninth and a seventh before that, so he is hard to fancy.
    DATA: model 3.9% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 5 Oct Kempton Flat 12f Standard To Slow 8/10; 26 Oct Kempton (AW) Flat 16f Standard / Slow 11/12; 21 Nov Lingfield (AW) Flat 12f Standard 10/12 fig 49
    DATA for: Carries 5 lb less than average; First-time headgear
    DATA against: Best recent form figure 49, 6 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 55, 6 lb below field average; Poor recent finishing positions
- Boogie Inthejungle (hrs_45824492) | 4yo F | 126lb | OR 53 | draw 7 | jockey Alfie Redman(3) | trainer James Evans (14d 0/3) | headgear - | last run 16 days | form 9088-0 | MARKET 3.2% | 09:00 median 29.00 | Matchbook 7.00
    comment: Boogie Inthejungle is winless in her last five, with a pair of eighth-place finishes and a ninth in that spell, though she is fresh enough after 16 days and has run over today's trip.
    DATA: model 4.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 16 May Wexford Hurdle 17f Good To Yielding 8/13; 5 Jun Clonmel Hurdle 16.5f Good 9/16; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 10/12 fig 44
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 44, 11 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 53, 8 lb below field average; Poor recent finishing positions
- Masterofperfection (hrs_43796655) | 4yo G | 135lb | OR 62 | draw 2 | jockey Lloyd Applegate(7) | trainer Dr Richard Newland (14d 2/12) | headgear tp | last run 18 days | form 6612-0 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 6.00
    comment: Masterofperfection was unplaced last time out, though he is a winner three starts back and a second two starts back, and he has run over today's trip and going.
    DATA: model 7.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 12f Standard 11/12 fig 45
    DATA against: Best recent form figure 45, 10 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 12f here

## 5:00 Kempton (AW) | race_id rac_32306995799 | Unibet's New VAR Goal Guarantee British EBF Maiden Stakes (GBB/GBBPlus Race)
Flat | Class 2 | 1m2f219y | going Standard / Slow | AW | 10 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Future Role (hrs_17394055413) | 2yo C | 133lb | OR - | draw 7 | jockey Billy Loughnane | trainer Charlie Appleby (14d 4/8) | headgear - | last run 49 days | form 5 | MARKET 28.2% | 09:00 median 3.00 | Matchbook 3.30 | CHECK (skip line 2.85)
    DATA: model 13.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Oct Newmarket Flat 10f Soft 5/7 fig 44
    DATA for: Trainer 50% wins (4/8), last 14 days
    DATA against: Best recent form figure 44, 14 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Political Resident (hrs_17392995725) | 2yo C | 133lb | OR 77 | draw 5 | jockey Oisin Murphy | trainer Andrew Balding (14d 3/29) | headgear h | last run 46 days | form 44 | MARKET 19.2% | 09:00 median 4.50 | Matchbook 4.90
    DATA: model 14.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 29 Sep Bath Flat 8f Good To Firm 4/6; 24 Oct Southwell (AW) Flat 8f Standard 4/10 fig 65
    DATA for: Best recent form figure 65, 7 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Manitoba (hrs_17393792577) | 2yo C | 133lb | OR - | draw 6 | jockey Robert Havlin | trainer John & Thady Gosden (14d 3/14) | headgear - | last run 15 days | form 45 | MARKET 18.8% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 11.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 23 Oct Doncaster Flat 8f Heavy 4/10 fig 83; 24 Nov Wolverhampton (AW) Flat 8.5f Standard 5/9 fig 58
    DATA for: Best recent form figure 83, 25 lb above field average; Trainer 21% wins (3/14), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Henrik Ibsen (hrs_17392052853) | 2yo C | 133lb | OR 78 | draw 3 | jockey James Doyle | trainer John & Thady Gosden (14d 3/14) | headgear p (1st time) | last run 49 days | form 43 | MARKET 16.2% | 09:00 median 5.00 | Matchbook 6.00
    DATA: model 24.2% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 23 Sep Goodwood Flat 9.9f Good 4/8; 21 Oct Newmarket Flat 10f Soft 3/7 fig 64
    DATA for: Best recent form figure 64, 6 lb above field average; Trainer 21% wins (3/14), last 14 days; First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Carter (hrs_17396672300) | 2yo C | 133lb | OR - | draw 2 | jockey Rowan Scott | trainer Kevin Philippart de Foy (14d 0/4) | headgear - | last run - days | form - | MARKET 5.8% | 09:00 median 13.00 | Matchbook 18.00
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Reggie Barnes (hrs_17396676472) | 2yo C | 133lb | OR - | draw 1 | jockey Callum Rodriguez | trainer Owen Burrows (14d 0/7) | headgear - | last run - days | form - | MARKET 4.6% | 09:00 median 17.00 | Matchbook 24.00
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Killhope Law (hrs_17394058542) | 2yo G | 133lb | OR - | draw 9 | jockey David Egan | trainer David Simcock (14d 1/18) | headgear - | last run 49 days | form 7 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 60.00
    DATA: model 2.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Oct Newmarket Flat 10f Soft 7/7 fig 40
    DATA against: Best recent form figure 40, 18 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Kronenhof (hrs_17396674386) | 2yo C | 133lb | OR - | draw 4 | jockey Jason Watson | trainer Andrew Balding (14d 3/29) | headgear t (1st time) | last run - days | form - | MARKET 2.3% | 09:00 median 41.00 | Matchbook 44.00
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Goodison (hrs_17396673343) | 2yo G | 133lb | OR - | draw 8 | jockey William Carver | trainer Andrew Balding (14d 3/29) | headgear - | last run - days | form - | MARKET 1.6% | 09:00 median 41.00 | Matchbook 95.00
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Iverson (hrs_17394057499) | 2yo C | 133lb | OR - | draw 10 | jockey John Egan | trainer Michael Wigham (14d 0/6) | headgear - | last run 49 days | form 4 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 130.00
    DATA: model 6.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Oct Newmarket Flat 10f Soft 4/7 fig 52
    DATA against: Best recent form figure 52, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 5:30 Kempton (AW) | race_id rac_32306997736 | Bet £20 Get £20 With Unibet Handicap Stakes
Flat | Class 6 | 1m | going Standard / Slow | AW | 13 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - Miss Chester is the only habitual front-runner and may be allowed an easy lead.
- Superstorm (hrs_52451777) | 3yo G | 136lb | OR 51 | draw 12 | jockey Marco Ghiani | trainer Hayley Burton (14d 2/2) | headgear tb | last run 9 days | form 124691 | MARKET 20.0% | 09:00 median 4.00 | Matchbook 4.60 | CHECK (skip line 3.80)
    comment: Won last time out nine days ago and is quick back, a winner again six starts back too, while he has run over today's trip and on the going before.
    DATA: model 7.9% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 28 Sep Brighton Flat 7f Good To Firm 6/10; 3 Nov Wolverhampton (AW) Flat 7f Standard 9/10 fig 40; 30 Nov Kempton (AW) Flat 7f Standard / Slow 1/13 fig 67
    DATA for: Best recent form figure 67, 17 lb above field average; Recent figures 16 lb above its current mark (looks well handicapped)
- Mbappe (hrs_35596540) | 5yo G | 131lb | OR 51 | draw 1 | jockey Billy Loughnane | trainer Mark Loughnane (14d 3/22) | headgear p | last run 9 days | form 657047 | MARKET 19.5% | 09:00 median 4.00 | Matchbook 4.80
    comment: Mbappe is winless in his last six, finishing seventh last time out and no better than a fourth two starts back, so he is hard to fancy.
    DATA: model 7.3% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 14 Sep Kempton Flat 8f Standard To Slow 10/10; 7 Oct Kempton Flat 8f Standard To Slow 4/13; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 7/12 fig 44
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 44, 6 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Double Time (hrs_29906261) | 8yo G | 135lb | OR 55 | draw 5 | jockey Sean Kirrane | trainer Mitchell Hunt & Tim Vaughan (14d 0/6) | headgear ht | last run 12 days | form -70088 | MARKET 12.5% | 09:00 median 6.00 | Matchbook 7.80
    comment: Double Time is yet to win in his last five starts, with two eighth-place finishes most recently, but he's fit after 12 days off and has run over today's trip and going.
    DATA: model 4.2% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 20 Aug Lingfield Flat 7f Standard 11/11; 14 Oct Kempton (AW) Flat 8f Standard / Slow 8/9 fig 42; 27 Nov Southwell (AW) Flat 8f Standard 8/13 fig 53
    DATA against: Poor recent finishing positions; Aged 8, older than most of this field
- Lovely Jubly (hrs_48700498) | 5yo M | 133lb | OR 53 | draw 2 | jockey Gina Mangan | trainer Michael Attwater (14d 0/4) | headgear - | last run 41 days | form 8-1356 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 9.40
    DATA: model 10.1% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 14 Sep Kempton Flat 8f Standard To Slow 3/10; 30 Sep Kempton Flat 8f Standard To Slow 5/11; 29 Oct Bath Flat 8f Soft 6/14 fig 53
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further
- Mooretown Lad (hrs_37367946) | 6yo G | 130lb | OR 50 | draw 7 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/7) | headgear - | last run 9 days | form 275023 | MARKET 8.7% | 09:00 median 10.00 | Matchbook 10.00
    comment: Mooretown Lad is winless in his last six, though he arrives in decent heart with a third last time out and a second two starts back, just nine days after that run.
    DATA: model 8.6% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 12 Sep Bath Flat 8f Good 10/14; 19 Oct Bath Flat 8f Good To Soft 2/14 fig 57; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 3/12 fig 47
    DATA for: Best recent form figure 57, 7 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Good recent finishing positions
- Whiteley Way (hrs_35729799) | 5yo M | 134lb | OR 54 | draw 13 | jockey Oisin Murphy | trainer Gary Brown (14d 0/3) | headgear t | last run 41 days | form 524137 | MARKET 6.4% | 09:00 median 12.00 | Matchbook 15.50
    DATA: model 15.5% | style Held up (led 5% of runs) | runs in data 8 | last 3: 19 May Lingfield Flat 7.6f Good 1/11; 21 Sep Ffos Las Flat 8f Soft 3/8; 29 Oct Bath Flat 5.5f Soft 7/16 fig 55
    DATA for: Best recent form figure 55, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
- Haltonwood (hrs_61943378) | 3yo G | 130lb | OR 51 | draw 4 | jockey Jonny Peate | trainer Ivan Furtado (14d 1/10) | headgear - | last run 16 days | form 435080 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 16.00
    comment: Haltonwood has been fading lately, unplaced last time out and an eighth two starts back, though he's had a run just 16 days ago and has run over today's trip.
    DATA: model 3.5% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 16 Oct Redcar Flat 10f Good 14/14; 6 Nov Newcastle (AW) Flat 8f Standard 8/14 fig 47; 23 Nov Newcastle (AW) Flat 8f Standard 10/14 fig 40
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Poor recent finishing positions
- Miss Chester (hrs_51650165) | 4yo F | 133lb | OR 53 | draw 6 | jockey Harry Vigors(5) | trainer Mark Usher (14d 0/10) | headgear - | last run 208 days | form 087930 | MARKET 4.0% | 09:00 median 19.00 | Matchbook 26.00
    DATA: model 5.1% | style Leader (led 23% of runs) | runs in data 6 | last 3: 25 Apr Leicester Flat 10f Good To Firm 9/14; 6 May Kempton Flat 8f Standard To Slow 3/9; 15 May Newbury Flat 8f Good 12/13
    DATA for: Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -3.5% vs that field (faded); Returns from a 208-day break
- Launceston (hrs_43604295) | 4yo G | 135lb | OR 55 | draw 3 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 3/52) | headgear - | last run 39 days | form 441310 | MARKET 3.4% | 09:00 median 19.00 | Matchbook 36.00
    comment: Launceston won two and four starts back, but he was unplaced last time out and returns after 39 days off.
    DATA: model 11.4% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 13 Sep Bath Flat 10.2f Good To Soft 3/12; 6 Oct Brighton Flat 9.9f Good To Firm 1/9; 31 Oct Southwell (AW) Flat 8f Standard 11/12 fig 36
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 36, 14 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights)
- Nutcracker (hrs_47621581) | 4yo G | 135lb | OR 55 | draw 11 | jockey William Carson | trainer Tony Carroll (14d 3/52) | headgear - | last run 55 days | form 321257 | MARKET 3.4% | 09:00 median 19.00 | Matchbook 36.00
    comment: Nutcracker has tailed off with a seventh last time out and a fifth two starts back, after a second three starts back and a win four starts back, and he returns after 55 days off.
    DATA: model 11.7% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 13 Jul Lingfield Flat 8f Standard 2/10; 1 Sep Wolverhampton Flat 7.2f Standard 5/9; 15 Oct Brighton Flat 7f Good 7/13 fig 52
    DATA for: Has won at this trip or further
- Amber Honey (hrs_46634784) | 4yo F | 133lb | OR 53 | draw 10 | jockey Rhys Clutterbuck | trainer Pat Phelan (14d 0/0) | headgear b | last run 15 days | form 994199 | MARKET 2.6% | 09:00 median 21.00 | Matchbook 55.00
    comment: Amber Honey has run over today's trip and going and won three starts back, but she's finished ninth in her last two and in four of her last six.
    DATA: model 7.5% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 12 Sep Lingfield Flat 8f Standard 1/8; 30 Sep Kempton Flat 8f Standard To Slow 9/11; 24 Nov Lingfield (AW) Flat 7f Standard 9/13 fig 45
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 45, 5 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights)
- Grand Citadel (hrs_36528023) | 5yo M | 129lb | OR 49 | draw 9 | jockey Robert Havlin | trainer Micky Fenton (14d 0/1) | headgear v (1st time) | last run 13 days | form 108790 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 46.00
    comment: Grand Citadel is a mare who won six starts back but has finished unplaced, a ninth, a seventh and an eighth since, though she is fresh from a run 13 days ago and has experience of today's trip and going. Off 129 lb from stall nine, she looks short of a convincing case at an official mark of 49.
    DATA: model 2.0% | style Prominent (led 3% of runs) | runs in data 13 | last 3: 15 Oct Brighton Flat 6f Good 7/9 fig 43; 24 Oct Southwell (AW) Flat 8f Standard 9/13 fig 46; 26 Nov Chelmsford (AW) Flat 7f Standard 11/12 fig 32
    DATA for: First-time headgear
    DATA against: Best recent form figure 46, 4 lb below field average; Poor recent finishing positions
- Warrnambool (hrs_46295669) | 4yo G | 129lb | OR 49 | draw 14 | jockey Grace McEntee | trainer Nick Littmoden (14d 0/1) | headgear - | last run 82 days | form 4-0468 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 70.00
    comment: Winless in his last five, Warrnambool was eighth last time out, a sixth two starts back and a fourth three starts back, and he returns after 82 days off, so he is hard to fancy.
    DATA: model 5.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 20 Aug Lingfield Flat 8f Standard 4/11; 1 Sep Lingfield Flat 10f Standard 6/10; 18 Sep Wolverhampton Flat 7.2f Standard 8/10

## 6:00 Kempton (AW) | race_id rac_32307348333 | Unibet Supports Safer Gambling EBF Novice Stakes (Div I) (GBB/GBBPlus Race)
Flat | Class 3 | 1m | going Standard / Slow | AW | 10 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Bundle of Fun (hrs_17396121596) | 2yo C | 133lb | OR - | draw 5 | jockey Billy Loughnane | trainer John & Thady Gosden (14d 3/14) | headgear - | last run - days | form - | MARKET 36.8% | 09:00 median 2.25 | Matchbook 2.56
    DATA: model 7.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (3/14), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Quorum (hrs_17392812157) | 2yo C | 133lb | OR - | draw 1 | jockey James Doyle | trainer William Haggas (14d 4/16) | headgear - | last run 17 days | form 93 | MARKET 24.0% | 09:00 median 3.50 | Matchbook 3.90
    DATA: model 21.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 25 Sep Newmarket Flat 7f Good 9/14; 22 Nov Lingfield (AW) Flat 8f Standard 3/10 fig 49
    DATA for: Best recent form figure 49, 9 lb above field average; Trainer 25% wins (4/16), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Defenceoftherealm (hrs_17396677515) | 2yo C | 133lb | OR - | draw 3 | jockey Callum Rodriguez | trainer Owen Burrows (14d 0/7) | headgear - | last run - days | form - | MARKET 18.7% | 09:00 median 4.33 | Matchbook 5.00
    DATA: model 7.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Noble Archer (hrs_17393240830) | 2yo C | 133lb | OR - | draw 9 | jockey Oisin Murphy | trainer Andrew Balding (14d 3/29) | headgear - | last run 35 days | form 48 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 8.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 15 Oct Southwell (AW) Flat 8f Standard 4/9 fig 61; 4 Nov Kempton (AW) Flat 8f Standard / Slow 8/13 fig 54
    DATA for: Best recent form figure 61, 21 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Komnenos (hrs_17396679601) | 2yo C | 133lb | OR - | draw 8 | jockey Kaiya Fraser | trainer Harry Eustace (14d 0/4) | headgear - | last run - days | form - | MARKET 5.6% | 09:00 median 15.00 | Matchbook 18.00
    DATA: model 7.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Dancing Gold (hrs_17394625934) | 2yo G | 133lb | OR - | draw 2 | jockey Joe Leavy | trainer Roger Teal (14d 1/10) | headgear - | last run 41 days | form 5 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 26.00
    DATA: model 17.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Bath Flat 8f Soft 5/10 fig 52
    DATA for: Best recent form figure 52, 12 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Onesmallstepforman (hrs_17394628020) | 2yo G | 133lb | OR - | draw 7 | jockey Luke Catton(3) | trainer Jim Boyle (14d 0/1) | headgear - | last run 18 days | form 8 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 10.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 7f Standard 8/12 fig 38
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Wowaditaka (hrs_17392688040) | 2yo G | 133lb | OR - | draw 6 | jockey Rhys Clutterbuck | trainer Sir Mark Prescott Bt (14d 0/2) | headgear - | last run 17 days | form 000 | MARKET 0.6% | 09:00 median 126.00 | Matchbook 370.00
    DATA: model 2.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Oct Salisbury Flat 7f Soft 12/12; 19 Oct Bath Flat 8f Good To Soft 10/10 fig 24; 22 Nov Lingfield (AW) Flat 8f Standard 10/10 fig 17
    DATA against: Best recent form figure 24, 16 lb below field average; Last-run finishing speed -5.7% vs that field (faded); Poor recent finishing positions
- Albion Beauty (hrs_17394077316) | 2yo C | 133lb | OR - | draw 4 | jockey Sean Levey | trainer David Menuisier (14d 0/4) | headgear - | last run 9 days | form 0 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 8.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 14/14 fig 15
    DATA against: Best recent form figure 15, 25 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Jeffs On A Mission (hrs_17394174315) | 2yo C | 133lb | OR - | draw 10 | jockey Finley Marsh | trainer Edward Smyth-Osbourne (14d 0/2) | headgear - | last run 9 days | form 07 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 600.00
    DATA: model 10.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 5 Nov Chelmsford (AW) Flat 7.5f Standard 10/12 fig 38; 30 Nov Kempton (AW) Flat 8f Standard / Slow 7/9 fig 32
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 6:30 Kempton (AW) | race_id rac_32306999673 | Unibet Supports Safer Gambling EBF Novice Stakes (Div II) (GBB/GBBPlus Race)
Flat | Class 3 | 1m | going Standard / Slow | AW | 10 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 3 of 10 runners.
- Natural Storm (hrs_17394552924) | 2yo C | 133lb | OR - | draw 8 | jockey Billy Loughnane | trainer Charlie Appleby (14d 4/8) | headgear - | last run - days | form - | MARKET 37.9% | 09:00 median 2.10 | Matchbook 2.36
    DATA: model 9.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 50% wins (4/8), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sea Fortress (hrs_17395644945) | 2yo C | 133lb | OR - | draw 2 | jockey Robert Havlin | trainer John & Thady Gosden (14d 3/14) | headgear - | last run 17 days | form 5 | MARKET 35.0% | 09:00 median 2.25 | Matchbook 2.60
    DATA: model 15.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Nov Lingfield (AW) Flat 8f Standard 5/10 fig 48
    DATA for: Trainer 21% wins (3/14), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Rough Guess (hrs_17396680644) | 2yo C | 133lb | OR - | draw 1 | jockey Oisin Murphy | trainer Andrew Balding (14d 3/29) | headgear t (1st time) | last run - days | form - | MARKET 9.4% | 09:00 median 9.00 | Matchbook 9.20
    DATA: model 9.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Imperial Power (hrs_17396678558) | 2yo C | 133lb | OR - | draw 6 | jockey Callum Rodriguez | trainer Owen Burrows (14d 0/7) | headgear - | last run - days | form - | MARKET 7.1% | 09:00 median 11.00 | Matchbook 12.50
    DATA: model 9.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Saturn Star (hrs_17390587438) | 2yo C | 133lb | OR - | draw 9 | jockey Hector Crouch | trainer Ralph Beckett (14d 2/12) | headgear - | last run 97 days | form 4 | MARKET 4.6% | 09:00 median 15.00 | Matchbook 25.00
    DATA: model 6.4% | style Unknown | runs in data 1 | last 3: 3 Sep Lingfield Flat 7f Standard 4/5
    DATA against: Last-run finishing speed -2.3% vs that field (faded); Returns from a 97-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Tymber (hrs_17396681687) | 2yo C | 133lb | OR - | draw 3 | jockey Daniel Muscutt | trainer Owen Burrows (14d 0/7) | headgear - | last run - days | form - | MARKET 3.4% | 09:00 median 21.00 | Matchbook 36.00
    DATA: model 9.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Greenhurst (hrs_17394160756) | 2yo C | 133lb | OR - | draw 4 | jockey Gina Mangan | trainer Dr Richard Newland (14d 2/12) | headgear - | last run 17 days | form 7 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 240.00
    DATA: model 11.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Nov Lingfield (AW) Flat 8f Standard 7/10 fig 43
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Changing Times (hrs_17396209208) | 2yo G | 133lb | OR - | draw 5 | jockey Jason Watson | trainer Mark Usher (14d 0/10) | headgear - | last run - days | form - | MARKET 0.8% | 09:00 median 101.00 | Matchbook 230.00
    DATA: model 9.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Golden Shamra (hrs_17396638924) | 2yo F | 128lb | OR - | draw 10 | jockey Edward Greatrex | trainer Mark Rimell (14d 0/1) | headgear - | last run - days | form - | MARKET 0.6% | 09:00 median 126.00 | Matchbook 370.00
    DATA: model 8.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Champagne Poetry (hrs_17394306776) | 2yo C | 133lb | OR - | draw 7 | jockey Megan Smith(7) | trainer George Boughey (14d 3/23) | headgear - | last run 9 days | form 60 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 400.00
    DATA: model 13.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 6/10 fig 43; 30 Nov Kempton (AW) Flat 8f Standard / Slow 10/14 fig 42
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on

## 7:00 Kempton (AW) | race_id rac_32307001610 | Unibet Hyde Stakes (Listed Race)
Flat | Class 1 | 1m | going Standard / Slow | AW | 8 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Time To Turn (hrs_52830953) | 3yo C | 131lb | OR 111 | draw 2 | jockey Billy Loughnane | trainer Charlie Appleby (14d 4/8) | headgear - | last run 61 days | form 81-263 | MARKET 50.4% | 09:00 median 1.73 | Matchbook 1.80
    comment: Time To Turn arrives with a third last time out, and a winner four starts back, while he has run over today's trip and on this going before.
    DATA: model 19.5% | style Unknown | runs in data 2 | last 3: 28 May Sandown Flat 8f Good 2/8; 9 Oct Newmarket Flat 7f Good 3/6
    DATA for: Official rating 111, 5 lb above field average; Trainer 50% wins (4/8), last 14 days; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- The Lost King (hrs_43860173) | 4yo G | 132lb | OR 110 | draw 4 | jockey Oisin Murphy | trainer Andrew Balding (14d 3/29) | headgear - | last run 60 days | form 011222 | MARKET 26.9% | 09:00 median 3.00 | Matchbook 3.55
    comment: The Lost King has finished second in each of his last three starts, and he won twice before that, so his form is hard to fault, and he has run over today's trip and going before. The one risk is a 60-day absence, with 132 lb to carry from stall four.
    DATA: model 18.6% | style Unknown | runs in data 11 | last 3: 5 Sep Haydock Flat 8f Soft 2/9; 25 Sep Newmarket Flat 8f Good 2/7; 10 Oct Newmarket Flat 9f Good To Soft 2/5
    DATA for: Has won at this trip or further; Good recent finishing positions
- Ebt's Guard (hrs_35714455) | 5yo G | 132lb | OR 103 | draw 3 | jockey Lewis Edmunds | trainer William Muir & Chris Grassick (14d 0/5) | headgear - | last run 21 days | form 443325 | MARKET 6.4% | 09:00 median 12.00 | Matchbook 16.50
    comment: Ebt's Guard is admirably consistent, with a second two starts back and thirds three and four runs ago, and he has run over today's trip and going after a 21-day break. Yet to win in his last six, though, and that is the lone concern.
    DATA: model 13.7% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 17 Oct Ascot Flat 8f Good 3/20 fig 105; 28 Oct Nottingham Flat 8.5f Soft 2/8 fig 107; 18 Nov Kempton (AW) Flat 8f Standard / Slow 5/14 fig 102
    DATA for: Best recent form figure 107, 10 lb above field average; Good recent finishing positions
- Seacruiser (hrs_44785902) | 4yo G | 132lb | OR 101 | draw 5 | jockey Hector Crouch | trainer Ralph Beckett (14d 2/12) | headgear - | last run 39 days | form 51/364 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 24.00
    comment: In his favour, he has run over today's trip and was third three starts back, with 132 lb from draw 5 the only other note.
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 10 Apr Thirsk Flat 7f Good 3/8; 1 May Ascot Flat 8f Good To Firm 6/8; 31 Oct Newmarket Flat 10f Good To Soft 4/9 fig 104
    DATA for: Best recent form figure 104, 7 lb above field average
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Tyrrhenian Sea (hrs_25795448) | 8yo G | 132lb | OR 109 | draw 6 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/9) | headgear - | last run 250 days | form 832-21 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 26.00
    comment: The one concern is a 250-day layoff, so fitness is the question.
    DATA: model 20.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 7 Feb Southwell Flat 8.1f Standard 2/7; 3 Apr Newcastle Flat 8f Standard 1/14
    DATA for: Trainer 22% wins (2/9), last 14 days; Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 250-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Beaujon (hrs_17393496365) | 3yo C | 131lb | OR - | draw 1 | jockey David Egan | trainer Brian Meehan (14d 0/1) | headgear - | last run 41 days | form 31 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 32.00
    comment: He has run over today's trip and carries 131 lb from stall one.
    DATA: model 13.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 9 Oct Kempton Flat 8f Standard To Slow 3/10; 29 Oct Southwell (AW) Flat 8f Standard 1/8 fig 67
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 67, 30 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Room Service (hrs_35445466) | 5yo G | 132lb | OR 108 | draw 7 | jockey William Carver | trainer Jamie Osborne (14d 0/6) | headgear tb | last run 42 days | form 5-1064 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 36.00
    comment: Room Service was a fourth last time out and a winner four starts back, and he has run over today's trip and going before, though a sixth two starts back and 42 days off hint at inconsistency.
    DATA: model 5.7% | style Held up (led 8% of runs) | runs in data 4 | last 3: 16 Sep Sandown Flat 8f Good 10/10; 17 Oct Ascot Flat 8f Good 6/20 fig 109; 28 Oct Nottingham Flat 8.5f Soft 4/8 fig 104
    DATA for: Best recent form figure 109, 12 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Palmar Bay (hrs_35055986) | 5yo G | 132lb | OR 99 | draw 8 | jockey Rhys Clutterbuck | trainer Ralph Beckett (14d 2/12) | headgear - | last run 39 days | form 440836 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 160.00
    comment: Palmar Bay is yet to win in his last six starts, though a third two runs back sits among a mixed run of finishes, and he has run over today's trip. A sixth last time out and 39 days off hold him back, while 132 lb from stall eight asks plenty at an official 99.
    DATA: model 2.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 30 May Chester Flat 7f Good 10/11; 11 Jul Chester Flat 7f Good 8/9; 2 Aug Chester Flat 7f Good 3/10
    DATA against: Official rating 99, 7 lb below field average

## 7:30 Kempton (AW) | race_id rac_32307003547 | Unibet London Stayers' Series (Final) Handicap Stakes (Series Final - Qualified Horses Only) (GBBPlus Race)
Flat | Class 2 | 1m7f218y | going Standard / Slow | AW | 14 runners | rating band - | age 3yo+
DATA pace: Lone leader - Level Look is the only habitual front-runner and may be allowed an easy lead.
- Guildmaster (hrs_59742158) | 3yo G | 130lb | OR 100 | draw 2 | jockey Billy Loughnane | trainer John & Thady Gosden (14d 3/14) | headgear tv | last run 49 days | form 378742 | MARKET 23.1% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    comment: Guildmaster bounced back with a second last time out after a string of modest efforts, and he has run over today's trip before.
    DATA: model 12.2% | style Held up (led 8% of runs) | runs in data 6 | last 3: 5 Sep Ascot Flat 12f Good To Firm 7/9; 2 Oct Ascot Flat 14.2f Good To Firm 4/5; 21 Oct Kempton (AW) Flat 16f Standard / Slow 2/14 fig 107
    DATA for: Best recent form figure 107, 18 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Official rating 100, 9 lb above field average; Trainer 21% wins (3/14), last 14 days
    DATA against: Carries 5 lb more than average
- Boatswain (hrs_48414135) | 4yo G | 131lb | OR 96 | draw 3 | jockey Harry Davies | trainer Simon Crisford (14d 2/12) | headgear p | last run 49 days | form 371861 | MARKET 21.2% | 09:00 median 3.75 | Matchbook 4.30
    comment: Boatswain won last time out and has two wins in his last six starts, though a sixth and an eighth in between show his inconsistency, and 49 days off is a mild concern. He has run over today's trip and going, but 131 lb is a hefty burden off a mark of 96.
    DATA: model 8.8% | style Held up (led 8% of runs) | runs in data 7 | last 3: 19 Aug York Flat 16.3f Good 8/16; 13 Sep Doncaster Flat 14.5f Good 6/8; 21 Oct Kempton (AW) Flat 16f Standard / Slow 1/14 fig 100
    DATA for: Best recent form figure 100, 11 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 96, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Level Look (hrs_59186232) | 3yo G | 124lb | OR 94 | draw 10 | jockey Oisin Murphy | trainer Andrew Balding (14d 3/29) | headgear - | last run 49 days | form 261154 | MARKET 10.6% | 09:00 median 8.00 | Matchbook 8.20
    comment: Fourth last time out after a fifth, Level Look has cooled since back-to-back wins three and four starts back, and 49 days off is a mild query.
    DATA: model 10.3% | style Leader (led 63% of runs) | runs in data 8 | last 3: 17 Sep Southwell Flat 16.5f Standard 1/4; 2 Oct Ascot Flat 14.2f Good To Firm 5/5; 21 Oct Kempton (AW) Flat 16f Standard / Slow 4/14 fig 100
    DATA for: Best recent form figure 100, 11 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Pace: may get an uncontested lead
- Believitanducan (hrs_37081359) | 5yo G | 125lb | OR 90 | draw 8 | jockey David Egan | trainer Alan King (14d 0/15) | headgear - | last run 56 days | form -11132 | MARKET 8.8% | 09:00 median 8.50 | Matchbook 11.00
    comment: Strong recent form, with a second last time out, a third two starts back and three wins before that, and he has run over today's trip and going before.
    DATA: model 13.2% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 27 Jun Newcastle Flat 16.3f Standard To Slow 1/20; 10 Aug Kempton Flat 16f Standard To Slow 3/12; 14 Oct Nottingham Flat 16f Good To Soft 2/10 fig 94
    DATA for: Best recent form figure 94, 5 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +4.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 15 runs, last 14 days
- Zachary Hickes (hrs_47655377) | 4yo G | 120lb | OR 85 | draw 11 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/9) | headgear - | last run 21 days | form 412311 | MARKET 7.4% | 09:00 median 10.00 | Matchbook 13.50
    comment: Zachary Hickes arrives in cracking form, a winner last time out and again two starts back, with 21 days since his last run and experience of today's trip and going.
    DATA: model 11.9% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 17 Sep Yarmouth Flat 14.1f Good 3/10; 13 Oct Wolverhampton Flat 14f Standard 1/7; 18 Nov Kempton (AW) Flat 16f Standard / Slow 1/7 fig 80
    DATA for: Trainer 22% wins (2/9), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Best recent form figure 80, 9 lb below field average; Official rating 85, 6 lb below field average
- Align The Stars (hrs_36664992) | 5yo G | 134lb | OR 99 | draw 9 | jockey Daniel Muscutt | trainer Charlie Johnston (14d 1/11) | headgear p | last run 60 days | form 261700 | MARKET 6.9% | 09:00 median 10.00 | Matchbook 15.50
    comment: The main risk is a 60-day break after two unplaced runs, with 134 lb to carry.
    DATA: model 3.7% | style Prominent (led 8% of runs) | runs in data 7 | last 3: 1 Aug Goodwood Flat 14f Good To Firm 7/13; 22 Aug York Flat 13.9f Good To Soft 22/22; 10 Oct Newmarket Flat 18f Good 16/29
    DATA for: Official rating 99, 8 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 9 lb more than average
- Hot Fuss (hrs_35729785) | 5yo G | 130lb | OR 95 | draw 5 | jockey Pierre-Louis Jamin | trainer Tom Dascombe (14d 0/0) | headgear v | last run 49 days | form 100-13 | MARKET 6.8% | 09:00 median 11.00 | Matchbook 14.50
    comment: The risk is a 49-day absence, plus 130 lb to carry.
    DATA: model 9.4% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 10 Apr Aintree Hurdle 20f Good To Soft 14/22; 2 Oct Ascot Flat 15.9f Good To Firm 1/5; 21 Oct Kempton (AW) Flat 16f Standard / Slow 3/14 fig 101
    DATA for: Best recent form figure 101, 12 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Real Dream (hrs_29721937) | 7yo G | 126lb | OR 91 | draw 1 | jockey Charles Bishop | trainer Ian Williams (14d 1/22) | headgear t | last run 32 days | form 070493 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 28.00
    comment: Real Dream is yet to win in his last six, though a third last time out is his best finish in that run, and he has run over today's trip and on the going before.
    DATA: model 5.8% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 19 Sep Newbury Flat 13.3f Good To Firm 4/9; 21 Oct Kempton (AW) Flat 16f Standard / Slow 9/14 fig 82; 7 Nov Doncaster Flat 12f Good To Soft 3/23 fig 97
    DATA for: Best recent form figure 97, 8 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped)
- Senor Cortez (hrs_49044506) | 5yo G | 121lb | OR 86 | draw 13 | jockey Joe Leavy | trainer Des Donovan (14d 0/1) | headgear - | last run 15 days | form 111473 | MARKET 2.6% | 09:00 median 21.00 | Matchbook 55.00
    DATA: model 4.3% | style Held up (led 3% of runs) | runs in data 9 | last 3: 30 Aug Goodwood Flat 16f Soft 4/9; 19 Oct Pontefract Flat 18f Heavy 7/9; 24 Nov Wolverhampton (AW) Flat 14f Standard 3/9 fig 81
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 81, 8 lb below field average
- Environment Amigo (hrs_40132820) | 5yo G | 114lb | OR 79 | draw 4 | jockey Rhys Elliott(5) | trainer James Fanshawe (14d 0/6) | headgear t | last run 21 days | form 1/42-5 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 48.00
    comment: Beaten into fifth last time out after a second and a fourth, Environment Amigo has drifted since his win four starts back, and he is hard to fancy at 114 lb.
    DATA: model 3.4% | style Unknown | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 16f Standard / Slow 5/7 fig 73
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 73, 16 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 79, 12 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Must Believe (hrs_43062901) | 4yo G | 115lb | OR 80 | draw 7 | jockey Josephine Gordon | trainer George Baker (14d 0/9) | headgear - | last run 15 days | form 832412 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    comment: Fifteen days since his last run keeps him fit, but 115 lb and a modest speed figure of 76 leave plenty to find.
    DATA: model 4.5% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 2 Oct Ascot Flat 15.9f Good To Firm 4/5; 5 Nov Chelmsford (AW) Flat 16f Standard 1/6 fig 80; 24 Nov Wolverhampton (AW) Flat 14f Standard 2/9 fig 75
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 10 lb less than average
    DATA against: Best recent form figure 80, 9 lb below field average; Official rating 80, 11 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Roaring Legend (hrs_28013265) | 6yo G | 138lb | OR 103 | draw 14 | jockey Sean Levey | trainer Olly Murphy (14d 11/52) | headgear tb (1st time) | last run 49 days | form 265250 | MARKET 1.7% | 09:00 median 51.00 | Matchbook 55.00
    comment: The risk is a 49-day absence after finishing unplaced last time, with 138 lb to carry.
    DATA: model 7.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 10 Jul Newmarket Flat 14f Good To Firm 2/10; 19 Sep Newbury Flat 13.3f Good To Firm 5/9; 21 Oct Kempton (AW) Flat 16f Standard / Slow 14/14 fig 78
    DATA for: Official rating 103, 12 lb above field average; Trainer 21% wins (11/52), last 14 days; First-time headgear
    DATA against: Best recent form figure 78, 11 lb below field average; Recent figures 25 lb below its current mark (looks high in the weights); Carries 13 lb more than average
- Squire Danagher (hrs_31698065) | 6yo G | 120lb | OR 85 | draw 12 | jockey Connor Planas | trainer Emma Lavelle (14d 4/19) | headgear b | last run 21 days | form /19304 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 70.00
    comment: Squire Danagher was fourth last time out 21 days ago, and he has a third three starts back, but a ninth four starts back and an unplaced run in between show inconsistency.
    DATA: model 2.6% | style Held up (led 5% of runs) | runs in data 5 | last 3: 19 Sep Newmarket Flat 18f Good 3/6; 21 Oct Kempton (AW) Flat 16f Standard / Slow 10/14 fig 78; 18 Nov Kempton (AW) Flat 16f Standard / Slow 4/7 fig 80
    DATA for: Trainer 21% wins (4/19), last 14 days; Carries 5 lb less than average
    DATA against: Best recent form figure 80, 9 lb below field average; Official rating 85, 6 lb below field average
- Sheradann (hrs_35625142) | 6yo G | 122lb | OR 87 | draw 6 | jockey Edward Greatrex | trainer Ian Williams (14d 1/22) | headgear ht | last run 256 days | form 0-0349 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 170.00
    comment: Sheradann showed some promise with a fourth two starts back and a third three starts back, but he was beaten into ninth last time out and returns after 256 days off. He has run over this trip and on this going, yet a yard in cold form (1/22) is a concern.
    DATA: model 2.7% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 27 Feb Lingfield Flat 15.8f Standard 3/8; 13 Mar Wolverhampton Flat 14f Standard 4/5; 28 Mar Kempton Flat 16f Standard To Slow 9/9
    DATA against: Last-run finishing speed -8.1% vs that field (faded); Returns from a 256-day break

## 8:00 Kempton (AW) | race_id rac_32307005484 | Try Unibet's New Racing Bet Builder Handicap Stakes
Flat | Class 5 | 6f | going Standard / Slow | AW | 11 runners | rating band 0-70 | age 3yo+
DATA pace: Even - Two likely leaders (Go On My Son, Thecoffeepoddotco). A fair, even gallop is most likely.
- Go On My Son (hrs_55061895) | 3yo G | 135lb | OR 70 | draw 10 | jockey Billy Loughnane | trainer Clive Cox (14d 1/7) | headgear - | last run 32 days | form 45-1 | MARKET 34.0% | 09:00 median 2.25 | Matchbook 2.74
    comment: Go On My Son won last time out, which is the obvious positive, but that came after a fifth and a fourth, and he has run over today's trip.
    DATA: model 37.8% | style Leader (led 57% of runs) | runs in data 1 | last 3: 7 Nov Southwell (AW) Flat 5f Standard 1/9 fig 65
    DATA for: Best recent form figure 65, 6 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lieutenant Kije (hrs_53294563) | 3yo G | 132lb | OR 67 | draw 5 | jockey Hector Crouch | trainer Jamie Insole (14d 0/1) | headgear - | last run 35 days | form -53293 | MARKET 18.3% | 09:00 median 5.00 | Matchbook 4.50
    comment: Third last time out and a second three starts back show Lieutenant Kije is in decent order, and he has run over today's trip and going, but he is yet to win in his last five and a ninth two starts back tempers enthusiasm, with 132 lb to carry from stall five.
    DATA: model 7.6% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 24 Sep Southwell Flat 7.1f Standard 2/9; 14 Oct Nottingham Flat 8.5f Good To Soft 9/10 fig 53; 4 Nov Kempton (AW) Flat 6f Standard / Slow 3/11 fig 70
    DATA for: Best recent form figure 70, 11 lb above field average; Good recent finishing positions
- Invincible Speed (hrs_35149212) | 5yo G | 132lb | OR 67 | draw 7 | jockey Rob Hornby | trainer Mark Loughnane (14d 3/22) | headgear - | last run 22 days | form 425456 | MARKET 10.2% | 09:00 median 8.00 | Matchbook 8.80
    comment: The main risk is that he is yet to win in his last six starts, having slipped to sixth last time out.
    DATA: model 7.6% | style Held up (led 4% of runs) | runs in data 9 | last 3: 2 Jul Kempton Flat 6f Standard To Slow 4/11; 4 Nov Kempton (AW) Flat 6f Standard / Slow 5/11 fig 68; 17 Nov Southwell (AW) Flat 6f Standard 6/13 fig 67
    DATA for: Best recent form figure 68, 9 lb above field average; Has won at this trip or further
- Silky Robin (hrs_37549946) | 5yo G | 131lb | OR 66 | draw 6 | jockey Harry Vigors(5) | trainer Brian Toomey (14d 0/2) | headgear b | last run 58 days | form 511301 | MARKET 9.3% | 09:00 median 8.50 | Matchbook 9.80
    comment: Won last time out and has three wins in his last six starts, though a 58-day absence raises fitness questions; he has run over today's trip and going, and carries 131 lb from draw 6.
    DATA: model 6.9% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 1 Aug Newmarket Flat 5f Good To Firm 3/6; 14 Sep Windsor Flat 6.1f Good To Soft 12/13; 12 Oct Kempton Flat 6f Standard To Slow 1/10
    DATA for: Has won at this trip or further; Good recent finishing positions
- Brazen Idol (hrs_23566452) | 7yo G | 129lb | OR 64 | draw 3 | jockey Sean Dylan Bowen | trainer John Ryan (14d 0/2) | headgear - | last run 50 days | form 500427 | MARKET 8.4% | 09:00 median 9.50 | Matchbook 11.50
    comment: Brazen Idol was second two starts back before a seventh last time out, and has run over today's trip and going before, but he is winless in his last six and returns after 50 days off.
    DATA: model 8.8% | style Prominent (led 4% of runs) | runs in data 11 | last 3: 2 Oct Newcastle Flat 6f Standard 4/10; 12 Oct Newcastle Flat 6f Standard 2/12; 20 Oct Newcastle (AW) Flat 5f Standard 7/13 fig 57
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Aged 7, older than most of this field
- Thecoffeepoddotco (hrs_39962748) | 4yo F | 134lb | OR 69 | draw 4 | jockey Lewis Edmunds | trainer William Muir & Chris Grassick (14d 0/5) | headgear - | last run 224 days | form 144344 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 18.00
    comment: The main risk is a 224-day absence, with 134 lb from draw 4 to carry.
    DATA: model 6.6% | style Leader (led 29% of runs) | runs in data 10 | last 3: 25 Mar Lingfield Flat 6f Standard 3/7; 4 Apr Musselburgh Flat 5f Soft 4/12; 29 Apr Bath Flat 5.7f Firm 4/6
    DATA against: Returns from a 224-day break
- Marianne Mozart (hrs_48886313) | 4yo F | 132lb | OR 67 | draw 9 | jockey Oliver Hoodless(7) | trainer Ismail Mohammed & Jose Santos (14d 1/5) | headgear h | last run 33 days | form 509510 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 27.00
    comment: Won two starts back, but unplaced last time out, and she has since had 33 days off; she has run over today's trip and carries 132 lb from stall nine.
    DATA: model 7.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 12 Oct Kempton Flat 6f Standard To Slow 5/10; 28 Oct Kempton (AW) Flat 6f Standard / Slow 1/11 fig 68; 6 Nov Newcastle (AW) Flat 6f Standard 11/14 fig 57
    DATA for: Best recent form figure 68, 9 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
- Twirler (hrs_36529059) | 5yo M | 134lb | OR 69 | draw 2 | jockey James Glennon(7) | trainer Michael Attwater (14d 0/4) | headgear - | last run 100 days | form 204203 | MARKET 3.6% | 09:00 median 17.00 | Matchbook 36.00
    comment: The main risk is a 100-day absence, and she is yet to win in her last six starts.
    DATA: model 6.6% | style Held up (led 3% of runs) | runs in data 14 | last 3: 30 Jul Epsom Downs Flat 6f Good To Firm 2/7; 23 Aug Brighton Flat 6f Good To Firm 11/16; 31 Aug Epsom Downs Flat 6f Good To Soft 3/7
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 100-day break
- Nzuri (hrs_49143696) | 3yo F | 131lb | OR 66 | draw 1 | jockey Josephine Gordon | trainer Barry Brennan (14d 1/6) | headgear - | wind surgery | last run 49 days | form 445110 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 46.00
    comment: Nzuri was unplaced last time out 49 days ago, yet she won two starts back and three starts back, and she has run over today's trip and going before.
    DATA: model 5.7% | style Prominent (led 38% of runs) | runs in data 10 | last 3: 17 Aug Windsor Flat 6.1f Good To Firm 1/12; 21 Sep Wolverhampton Flat 6.1f Standard 1/10; 21 Oct Kempton (AW) Flat 6f Standard / Slow 11/11 fig 31
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 31, 28 lb below field average; Recent figures 35 lb below its current mark (looks high in the weights)
- Jackabi (hrs_55666009) | 3yo G | 130lb | OR 65 | draw 8 | jockey Alfie Redman(7) | trainer Max Comley (14d 0/11) | headgear h | wind surgery | last run 7 days | form 514908 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 60.00
    comment: Jackabi has finished eighth, unplaced and ninth in his last three outings, and his only win came five starts back, so he is hard to fancy back out after just seven days.
    DATA: model 2.7% | style Prominent (led 38% of runs) | runs in data 7 | last 3: 31 Aug Southwell Flat 8.1f Standard 9/9; 14 Sep Kempton Flat 8f Standard To Slow 10/10; 2 Dec Newcastle (AW) Flat 8f Standard 8/10 fig 54
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 54, 5 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions
- Pints In Peace (hrs_51308327) | 3yo G | 132lb | OR 67 | draw 11 | jockey Finley Marsh | trainer Jim & Suzi Best (14d 1/5) | headgear - | last run 14 days | form 569980 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 160.00
    comment: Pints In Peace is winless in his last six, finishing unplaced last time, then eighth and ninth twice in the three runs before that, so he is hard to fancy.
    DATA: model 2.1% | style Held up (led 4% of runs) | runs in data 15 | last 3: 14 Oct Kempton (AW) Flat 7f Standard / Slow 9/12 fig 60; 30 Oct Newmarket Flat 8f Good To Soft 8/15 fig 53; 25 Nov Kempton (AW) Flat 7f Standard / Slow 10/13 fig 59
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 8:30 Kempton (AW) | race_id rac_32307007421 | Try Unibet's New Improved Acca Boosts Handicap Stakes
Flat | Class 6 | 7f | going Standard / Slow | AW | 14 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- My Boy Harry (hrs_45568460) | 4yo G | 133lb | OR 58 | draw 6 | jockey Marco Ghiani | trainer Hayley Burton (14d 2/2) | headgear b | last run 20 days | form 334494 | MARKET 21.8% | 09:00 median 3.75 | Matchbook 4.00 | CHECK (skip line 3.56)
    comment: Fourth last time out and three times placed or thereabouts in recent starts, My Boy Harry is consistent but yet to win in his last six, and a ninth two starts back shows the downside.
    DATA: model 4.6% | style Held up (led 3% of runs) | runs in data 17 | last 3: 30 Jun Brighton Flat 8f Good To Firm 4/7; 20 Oct Yarmouth Flat 6f Soft 9/9 fig 32; 19 Nov Lingfield (AW) Flat 7f Standard 4/13 fig 58
    DATA for: Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Tactical Plan (hrs_40899642) | 4yo G | 134lb | OR 59 | draw 1 | jockey Hector Crouch | trainer Martin Dunne (14d 1/4) | headgear - | last run 9 days | form 408544 | MARKET 17.6% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 12.2% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 20 Oct Yarmouth Flat 6f Soft 5/8 fig 58; 5 Nov Chelmsford (AW) Flat 6f Standard 4/10 fig 57; 30 Nov Kempton (AW) Flat 6f Standard / Slow 4/10 fig 62
    DATA for: Best recent form figure 62, 6 lb above field average
- Middleton View (hrs_39960977) | 4yo G | 132lb | OR 57 | draw 3 | jockey Sean Levey | trainer Stuart Williams (14d 1/8) | headgear t | last run 48 days | form 458943 | MARKET 15.9% | 09:00 median 5.00 | Matchbook 5.70
    DATA: model 5.9% | style Prominent (led 38% of runs) | runs in data 10 | last 3: 27 Sep Epsom Downs Flat 7f Good 9/10; 20 Oct Yarmouth Flat 6f Soft 4/8 fig 59; 22 Oct Newmarket Flat 7f Soft 3/12 fig 70
    DATA for: Best recent form figure 70, 14 lb above field average; Recent figures 13 lb above its current mark (looks well handicapped)
- Midnight's Dream (hrs_36207563) | 5yo G | 135lb | OR 60 | draw 12 | jockey Billy Loughnane | trainer Joseph Parr (14d 0/3) | headgear p | last run 8 days | form 351127 | MARKET 12.1% | 09:00 median 6.00 | Matchbook 8.00
    comment: The risk is a seventh last time out, just eight days ago, off 135 lb from stall 12.
    DATA: model 17.5% | style Midfield (led 4% of runs) | runs in data 17 | last 3: 15 Oct Southwell (AW) Flat 7f Standard 1/13 fig 68; 27 Oct Wolverhampton (AW) Flat 7f Standard 2/11 fig 61; 1 Dec Wolverhampton (AW) Flat 7f Standard 7/9 fig 54
    DATA for: Best recent form figure 68, 12 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Hint of The Jungle (hrs_35596561) | 5yo G | 133lb | OR 58 | draw 4 | jockey Rob Hornby | trainer Mike Murphy (14d 0/7) | headgear ht | last run 12 days | form 210873 | MARKET 8.9% | 09:00 median 9.00 | Matchbook 11.00
    comment: Third last time out and only 12 days ago, so he's fit, but a seventh and an eighth in the two runs before that temper the optimism.
    DATA: model 4.6% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 12 Oct Kempton Flat 6f Standard To Slow 8/10; 4 Nov Kempton (AW) Flat 8f Standard / Slow 7/13 fig 50; 27 Nov Southwell (AW) Flat 8f Standard 3/13 fig 58
    DATA for: Has won at this trip or further
- Cooramook (hrs_44721740) | 4yo F | 138lb | OR 58 | draw 2 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 3/22) | headgear v | last run 8 days | form 220491 | MARKET 6.2% | 09:00 median 12.00 | Matchbook 16.00
    comment: Cooramook won last time out just eight days ago, though a ninth two starts back shows her consistency can wobble, and she has run over today's trip and going before. Carrying 138 lb from stall two, her 61 rating, ninth of 14, suggests a midfield finish.
    DATA: model 11.1% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 27 Oct Wolverhampton (AW) Flat 7f Standard 4/9 fig 56; 19 Nov Lingfield (AW) Flat 7f Standard 9/13 fig 50; 1 Dec Wolverhampton (AW) Flat 7f Standard 1/9 fig 57
    DATA for: Has won at this trip or further
    DATA against: Carries 5 lb more than average
- Hello Humphrey (hrs_53777150) | 3yo G | 135lb | OR 60 | draw 7 | jockey Joey Haynes | trainer Mark Usher (14d 0/10) | headgear - | last run 14 days | form 2343-0 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 27.00
    comment: Hello Humphrey is winless in his last five and was unplaced last time, though a second five starts back and thirds two and four starts back show he can get involved.
    DATA: model 4.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Nov Kempton (AW) Flat 7f Standard / Slow 13/13 fig 38
    DATA against: Best recent form figure 38, 18 lb below field average; Recent figures 22 lb below its current mark (looks high in the weights); Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -4.2% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Sioux Warrior (hrs_35055993) | 5yo G | 130lb | OR 55 | draw 5 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/7) | headgear p | last run 87 days | form 233150 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 34.00
    comment: Sioux Warrior was unplaced last time out and a fifth two starts back, though he did win three starts back, and has run over today's trip and going.
    DATA: model 6.1% | style Unknown | runs in data 9 | last 3: 8 Jul Chepstow Flat 7.1f Good To Firm 1/5; 24 Jul Chepstow Flat 7.1f Good To Firm 5/7; 13 Sep Bath Flat 5.7f Good To Soft 10/17
    DATA for: Has won at this trip or further
- Up The Anti (hrs_39961782) | 4yo F | 132lb | OR 57 | draw 9 | jockey William Carson | trainer Tony Carroll (14d 3/52) | headgear - | last run 32 days | form 8P9222 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 38.00
    comment: Up The Anti is yet to win in her last six, though three straight seconds, the latest 32 days ago, show she is in good heart, and she has run over today's trip and going.
    DATA: model 10.8% | style Held up (led 3% of runs) | runs in data 10 | last 3: 27 Sep Ffos Las Flat 6f Soft 2/11; 29 Oct Bath Flat 5.5f Soft 2/16 fig 64; 7 Nov Southwell (AW) Flat 6f Standard 2/11 fig 55
    DATA for: Best recent form figure 64, 8 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Ararat (hrs_31966298) | 6yo G | 130lb | OR 55 | draw 13 | jockey Joe Leavy | trainer Rachel Cook & John Bridger (14d 0/3) | headgear - | last run 20 days | form 566670 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 38.00
    comment: Ararat is winless in his last six, finishing unplaced last time out and a seventh two starts back, though he has run over today's trip and going and returns after 20 days.
    DATA: model 6.8% | style Prominent (led 29% of runs) | runs in data 15 | last 3: 23 Sep Kempton Flat 7f Standard To Slow 6/13; 5 Oct Kempton Flat 7f Standard To Slow 7/13; 19 Nov Lingfield (AW) Flat 7f Standard 10/13 fig 46
    DATA against: Best recent form figure 46, 10 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Toralou (hrs_36354052) | 5yo M | 131lb | OR 56 | draw 14 | jockey Daniel Muscutt | trainer Mark Pattinson (14d 0/3) | headgear t (1st time) | last run 62 days | form 267476 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 75.00
    DATA: model 5.9% | style Held up (led 8% of runs) | runs in data 8 | last 3: 4 Sep Haydock Flat 7f Heavy 4/10; 25 Sep Newcastle Flat 8f Standard 7/11; 8 Oct Ayr Flat 8f Heavy 6/13
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); First-time headgear
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Mass For Kathleen (hrs_64877358) | 3yo F | 133lb | OR 58 | draw 10 | jockey Jonny Peate | trainer Ivan Furtado (14d 1/10) | headgear - | last run 174 days | form 307 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 120.00
    comment: Winless in her last three, Mass For Kathleen was seventh last time out and a third three starts back, and she returns after 174 days off, which raises fitness doubts.
    DATA: model 1.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 21 May Haydock Flat 7f Soft 3/5; 6 Jun Doncaster Flat 7f Good To Firm 10/11; 18 Jun Southwell Flat 6.1f Standard 7/11
    DATA against: Returns from a 174-day break; Pace: steady gallop likely, hard to come from off the pace
- Zoulette (hrs_61910618) | 3yo F | 131lb | OR 56 | draw 11 | jockey Stevie Donohoe | trainer Ollie Sangster (14d 2/13) | headgear - | last run 15 days | form 726190 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 150.00
    comment: Out of form and hard to fancy, Zoulette was unplaced last time out and a ninth two starts back, with her one win coming three starts back.
    DATA: model 3.0% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 4 Jul Beverley Flat 7.4f Good To Firm 1/6; 28 Oct Kempton (AW) Flat 8f Standard / Slow 9/9 fig 31; 24 Nov Lingfield (AW) Flat 7f Standard 10/13 fig 45
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 45, 11 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Enough Already (hrs_13021708) | 10yo G | 132lb | OR 57 | draw 8 | jockey Josephine Gordon | trainer Jim & Suzi Best (14d 1/5) | headgear - | last run 14 days | form 836-70 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 170.00
    DATA: model 5.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Jan Lingfield Flat 12f Standard 7/12; 25 Nov Kempton (AW) Flat 7f Standard / Slow 11/13 fig 48
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 48, 8 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on; Aged 10, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
