# Card review packet: Wolverhampton (AW), 2026-12-15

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
{"meeting": "wolverhampton_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 4:30 Wolverhampton (AW) | race_id rac_32307635009 | AWC Apprentice Handicap Stakes
Flat | Class 5 | 1m142y | going Standard | AW | 7 runners | rating band 0-75 | age 3yo+
DATA pace: Lone leader - Danehill Star is the only habitual front-runner and may be allowed an easy lead.
- Knowledge (hrs_60752741) | 3yo G | 134lb | OR 71 | draw 3 | jockey Isobelle Chalmers(3) | trainer Jamie Insole (14d 0/3) | headgear h | last run 62 days | form 885302 | MARKET 22.2% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    comment: The risk is a 62-day layoff, plus he's yet to win in his last six starts and carries 134 lb from stall three.
    DATA: model 14.3% | style Prominent (led 38% of runs) | runs in data 8 | last 3: 1 Sep Wolverhampton Flat 9.5f Standard 3/6; 14 Sep Windsor Flat 8.1f Good To Soft 12/12; 14 Oct Kempton (AW) Flat 8f Standard / Slow 2/10 fig 75
    DATA for: Best recent form figure 75, 5 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Mr Nugget (hrs_41325396) | 5yo G | 137lb | OR 72 | draw 7 | jockey Joe Bradnam(3) | trainer David Simcock (14d 1/15) | headgear - | last run 7 days | form 695237 | MARKET 20.8% | 09:00 median 4.00 | Matchbook 4.90
    comment: Mr Nugget is yet to win in his last six starts, but a third two starts back and a second three starts back show he can get involved, and he has run over today's trip and going. Seventh last time out, back in just seven days, leaves him a midfield sort off 137 lb from stall seven.
    DATA: model 23.0% | style Held up (led 3% of runs) | runs in data 15 | last 3: 16 Nov Wolverhampton (AW) Flat 9.5f Standard 2/12 fig 71; 21 Nov Lingfield (AW) Flat 10f Standard 3/12 fig 68; 8 Dec Wolverhampton (AW) Flat 8.5f Standard 7/12 fig 67
    DATA for: Has won at this trip or further; Good recent finishing positions
- Danehill Star (hrs_36454103) | 5yo G | 135lb | OR 70 | draw 2 | jockey Darragh O'Sullivan | trainer Tony Carroll (14d 4/51) | headgear b | last run 13 days | form 113242 | MARKET 19.6% | 09:00 median 4.50 | Matchbook 5.00
    comment: Danehill Star has been consistent, second last time out and a winner five and six starts back, and he is fresh from a run 13 days ago, having run over today's trip and going.
    DATA: model 18.2% | style Leader (led 43% of runs) | runs in data 19 | last 3: 20 Oct Newcastle (AW) Flat 8f Standard 2/12 fig 70; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 4/12 fig 66; 2 Dec Southwell (AW) Flat 8f Standard 2/12 fig 72
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Galba (hrs_50434706) | 3yo C | 135lb | OR 72 | draw 5 | jockey Matthew Lloyd Slater | trainer Kevin & Lauren Frost (14d 0/10) | headgear - | last run 22 days | form 334416 | MARKET 17.0% | 09:00 median 5.50 | Matchbook 5.50
    comment: Galba won two starts back and has finished in the first four in five of his last six, while his 22-day break looks ideal and he has run over today's trip and going before. The main risk is a sixth last time out, with 135 lb a hefty burden off an official mark of 72.
    DATA: model 17.4% | style Held up (led 5% of runs) | runs in data 11 | last 3: 26 Oct Southwell (AW) Flat 8f Standard 4/9 fig 70; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 1/12 fig 68; 23 Nov Wolverhampton (AW) Flat 8.5f Standard 6/10 fig 64
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Oratorical (hrs_54613713) | 3yo G | 138lb | OR 75 | draw 4 | jockey Jude Maher(5) | trainer David Loughnane (14d 3/12) | headgear - | last run 13 days | form -86089 | MARKET 10.4% | 09:00 median 8.50 | Matchbook 9.40
    DATA: model 7.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 30 Aug Beverley Flat 9.9f Heavy 10/10; 29 Oct Bath Flat 10f Soft 8/12 fig 67; 2 Dec Southwell (AW) Flat 8f Standard 9/10 fig 69
    DATA for: Trainer 25% wins (3/12), last 14 days
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Lunella (hrs_64460249) | 3yo F | 129lb | OR 66 | draw 6 | jockey Oliver Carmichael | trainer Gemma Tutty (14d 2/10) | headgear - | last run 20 days | form 32448 | MARKET 7.3% | 09:00 median 12.00 | Matchbook 13.50
    comment: Lunella is yet to win in her last five, but a second four starts back and a third five back show she can get involved, and she has run over today's trip and going.
    DATA: model 8.2% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 12 Aug Kempton Flat 12f Standard To Slow 4/5; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 4/9 fig 66; 25 Nov Kempton (AW) Flat 11f Standard / Slow 8/11 fig 56
    DATA for: Trainer 20% wins (2/10), last 14 days; Carries 5 lb less than average
    DATA against: Best recent form figure 66, 4 lb below field average; Last-run finishing speed -2.2% vs that field (faded)
- Viking Glory (hrs_55763918) | 3yo G | 131lb | OR 68 | draw 1 | jockey Lloyd Applegate(7) | trainer Dr Richard Newland (14d 1/11) | headgear tb (1st time) | last run 14 days | form 747140 | MARKET 2.5% | 09:00 median 34.00 | Matchbook 40.00
    comment: Viking Glory is hard to fancy after an unplaced run last time out, though he did win three starts back, and a fourth two starts back shows he can bounce around the pack.
    DATA: model 11.6% | style Prominent (led 5% of runs) | runs in data 12 | last 3: 21 Oct Kempton (AW) Flat 7f Standard / Slow 1/10 fig 67; 22 Nov Lingfield (AW) Flat 7f Standard 4/11 fig 64; 1 Dec Wolverhampton (AW) Flat 7f Standard 11/11 fig 46
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -4.2% vs that field (faded)

## 5:00 Wolverhampton (AW) | race_id rac_32307636946 | AWC Finals Day - Newcastle 26th March EBF Novice Stakes (GBB Race)
Flat | Class 4 | 1m142y | going Standard | AW | 11 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Galactic Force (hrs_17396963297) | 3yo G | 133lb | OR - | draw 10 | jockey Harry Davies | trainer Simon Crisford (14d 1/10) | headgear t (1st time) | last run - days | form - | MARKET 33.8% | 09:00 median 2.50 | Matchbook 2.68
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Crown Knott (hrs_63551243) | 3yo G | 133lb | OR - | draw 11 | jockey Billy Loughnane | trainer Mark Loughnane (14d 2/17) | headgear - | wind surgery | last run 20 days | form 63 | MARKET 25.5% | 09:00 median 3.25 | Matchbook 3.75
    DATA: model 23.4% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 16 Apr Newmarket Flat 8f Good 6/10; 25 Nov Kempton (AW) Flat 7f Standard / Slow 3/7 fig 60
    DATA for: Best recent form figure 60, 12 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Moonlight Romance (hrs_17396579473) | 3yo F | 128lb | OR - | draw 3 | jockey David Egan | trainer Marco Botti (14d 4/17) | headgear - | last run - days | form - | MARKET 11.9% | 09:00 median 6.50 | Matchbook 8.80
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 24% wins (4/17), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- All Shall Be Well (hrs_17391593933) | 3yo F | 128lb | OR 62 | draw 2 | jockey Hector Crouch | trainer Jack Jones (14d 2/10) | headgear - | last run 64 days | form 327 | MARKET 10.6% | 09:00 median 7.50 | Matchbook 9.20
    DATA: model 16.0% | style Held up (led 8% of runs) | runs in data 3 | last 3: 3 Sep Lingfield Flat 8f Standard 3/5; 28 Sep Brighton Flat 7f Good To Firm 2/4; 12 Oct Kempton Flat 8f Standard To Slow 7/8
    DATA for: Trainer 20% wins (2/10), last 14 days; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Gods Watching (hrs_17392470053) | 3yo C | 133lb | OR - | draw 9 | jockey Luke Morris | trainer John Butler (14d 0/16) | headgear - | last run 10 days | form 4 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.50
    DATA: model 9.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 5 Dec Newcastle (AW) Flat 8f Standard 4/5 fig 57
    DATA for: Best recent form figure 57, 9 lb above field average
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Stay In Your Lane (hrs_17394423592) | 3yo F | 128lb | OR - | draw 7 | jockey Jack Callan | trainer T. J. Kent (14d 1/4) | headgear - | last run 14 days | form 45 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 29.00
    DATA: model 9.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 28 Oct Kempton (AW) Flat 7f Standard / Slow 4/8 fig 53; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 5/7 fig 46
    DATA for: Best recent form figure 53, 5 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Mohave Desert (hrs_17395641816) | 3yo G | 133lb | OR - | draw 6 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 2/17) | headgear h (1st time) | wind surgery | last run - days | form - | MARKET 3.5% | 09:00 median 22.00 | Matchbook 30.00
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Madam Zaza (hrs_17396318723) | 3yo F | 128lb | OR - | draw 5 | jockey Ashley Lewis(3) | trainer Edward Smyth-Osbourne (14d 0/3) | headgear - | last run 14 days | form 4 | MARKET 3.1% | 09:00 median 28.50 | Matchbook 32.00
    DATA: model 10.6% | style Unknown | runs in data 1 | last 3: 1 Dec Wolverhampton (AW) Flat 8.5f Standard 4/7 fig 47
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Liblex Dream (hrs_17393403538) | 4yo F | 130lb | OR - | draw 8 | jockey Tom Eaves | trainer Ivan Furtado (14d 2/17) | headgear - | last run 21 days | form 8 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 270.00
    DATA: model 5.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 Nov Southwell NH Flat 16f Good 7/7; 24 Nov Wolverhampton (AW) Flat 6f Standard 8/10 fig 52
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Khachaturian (hrs_17392938360) | 3yo G | 133lb | OR - | draw 1 | jockey Finley Marsh | trainer John Mackie (14d 1/5) | headgear - | last run 78 days | form 0 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 5.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Sep Wolverhampton Flat 8.6f Standard 11/11
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Miss Gold (hrs_55700883) | 3yo F | 128lb | OR 37 | draw 4 | jockey Aiden Brookes | trainer David Flood (14d 0/1) | headgear t | last run 15 days | form 998890 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 490.00
    DATA: model 2.1% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 27 Sep Ffos Las Flat 6f Soft 8/11; 5 Oct Kempton Flat 7f Standard To Slow 9/10; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 10/11 fig 21
    DATA against: Best recent form figure 21, 27 lb below field average; Poor recent finishing positions

## 5:30 Wolverhampton (AW) | race_id rac_32307638883 | AWC Season 14 EBF Fillies' Restricted Novice Stakes (For Horses In Bands C And D) (GBB Race)
Flat | Class 4 | 7f36y | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mashooga (hrs_66432282) | 2yo F | 135lb | OR - | draw 2 | jockey Marco Ghiani | trainer William Knight (14d 0/1) | headgear - | last run 159 days | form 1 | MARKET 41.5% | 09:00 median 2.10 | Matchbook 2.20
    DATA: model 17.8% | style Unknown | runs in data 1 | last 3: 9 Jul Newbury Flat 6f Good To Firm 1/11
    DATA against: Returns from a 159-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Aintnostoppinusnow (hrs_63811384) | 2yo F | 128lb | OR - | draw 6 | jockey Laura Pearson | trainer David Loughnane (14d 3/12) | headgear - | last run 7 days | form 2 | MARKET 17.9% | 09:00 median 4.33 | Matchbook 5.70
    DATA: model 25.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Dec Wolverhampton (AW) Flat 6f Standard 2/8 fig 54
    DATA for: Best recent form figure 54, 5 lb above field average; Trainer 25% wins (3/12), last 14 days; Last-run finishing speed +3.0% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Holy Roman Star (hrs_17396966426) | 2yo F | 128lb | OR - | draw 8 | jockey Billy Loughnane | trainer Jack Channon (14d 0/3) | headgear - | last run - days | form - | MARKET 16.4% | 09:00 median 5.00 | Matchbook 5.90
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- True Heart (hrs_17389882370) | 2yo F | 125lb | OR 73 | draw 5 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 2/17) | headgear - | last run 41 days | form 7523 | MARKET 15.9% | 09:00 median 5.00 | Matchbook 6.40
    DATA: model 18.7% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 6 Oct Southwell Flat 7.1f Standard 5/13; 22 Oct Southwell (AW) Flat 6f Standard 2/8 fig 78; 4 Nov Musselburgh Flat 7f Good To Soft 3/8 fig 55
    DATA for: Best recent form figure 78, 29 lb above field average; Good recent finishing positions
- Black Magician (hrs_17396207122) | 2yo F | 128lb | OR - | draw 4 | jockey George Wood | trainer Lemos De Souza (14d 0/7) | headgear - | last run 15 days | form 6 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 18.00
    DATA: model 9.5% | style Unknown | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 6/9 fig 39
    DATA against: Best recent form figure 39, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Amorance (hrs_17392203045) | 2yo F | 128lb | OR - | draw 1 | jockey Daniel Muscutt | trainer James Horton (14d 1/2) | headgear b (1st time) | last run 15 days | form 8 | MARKET 1.1% | 09:00 median 81.00 | Matchbook 170.00
    DATA: model 6.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 30 Nov Wolverhampton (AW) Flat 6f Standard 8/9 fig 38
    DATA for: First-time headgear
    DATA against: Best recent form figure 38, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Atina Superiore (hrs_17394186831) | 2yo F | 128lb | OR - | draw 7 | jockey Luke Morris | trainer Ed de Giles (14d 0/2) | headgear - | last run 8 days | form 70 | MARKET 0.7% | 09:00 median 151.00 | Matchbook 230.00
    DATA: model 8.6% | style Unknown | runs in data 2 | last 3: 25 Nov Kempton (AW) Flat 7f Standard / Slow 7/10 fig 36; 7 Dec Lingfield (AW) Flat 8f Standard 10/10 fig 21
    DATA against: Best recent form figure 36, 13 lb below field average; Last-run finishing speed -5.4% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Mega Puzzle (hrs_17396321852) | 2yo F | 125lb | OR - | draw 3 | jockey Kieran O'Neill | trainer Nikki Evans (14d 0/3) | headgear - | last run 14 days | form 8 | MARKET 0.5% | 09:00 median 176.00 | Matchbook 330.00
    DATA: model 5.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 1 Dec Wolverhampton (AW) Flat 7f Standard 8/8
    DATA against: Last-run finishing speed -9.0% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 6:00 Wolverhampton (AW) | race_id rac_32307640820 | AW Trials Day - Lingfield 2nd January Handicap Stakes
Flat | Class 5 | 7f36y | going Standard | AW | 10 runners | rating band 0-70 | age 3yo+
DATA pace: Lone leader - Get An Attitude is the only habitual front-runner and may be allowed an easy lead.
- Ribble Emperor (hrs_53390190) | 4yo G | 128lb | OR 63 | draw 2 | jockey Billy Loughnane | trainer Mark Loughnane (14d 2/17) | headgear - | last run 52 days | form -90300 | MARKET 23.3% | 09:00 median 3.75 | Matchbook 3.95 | CHECK (skip line 3.56)
    comment: The risk is a 52-day absence after two unplaced runs.
    DATA: model 7.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 26 May Dundalk Flat 7f Standard 3/11; 31 May Listowel Flat 6.3f Good 11/13; 24 Oct Southwell (AW) Flat 7f Standard 13/14 fig 44
    DATA against: Best recent form figure 44, 15 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights)
- Abduction (hrs_21743631) | 8yo G | 135lb | OR 70 | draw 4 | jockey Jason Watson | trainer Charlie Wallis (14d 0/2) | headgear - | last run 17 days | form 436328 | MARKET 21.5% | 09:00 median 4.00 | Matchbook 4.40
    comment: Abduction showed his hand with a second two starts back and a third three starts back, and returns just 17 days after an eighth last time out, having run over today's trip and going before.
    DATA: model 16.5% | style Midfield (led 3% of runs) | runs in data 18 | last 3: 12 Oct Newcastle Flat 7.1f Standard 3/13; 4 Nov Musselburgh Flat 7f Soft 2/12 fig 73; 28 Nov Southwell (AW) Flat 7f Standard 8/12 fig 64
    DATA for: Best recent form figure 73, 14 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Mighty Vega (hrs_51273138) | 3yo G | 132lb | OR 67 | draw 8 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/19) | headgear tp | last run 14 days | form 075009 | MARKET 16.0% | 09:00 median 5.50 | Matchbook 5.90
    comment: The risk is obvious: he's carrying 132 lb from stall eight and has finished no better than fifth in recent form.
    DATA: model 6.0% | style Held up (led 5% of runs) | runs in data 16 | last 3: 5 Nov Chelmsford (AW) Flat 7.5f Standard 11/11 fig 54; 22 Nov Lingfield (AW) Flat 7f Standard 10/11 fig 60; 1 Dec Wolverhampton (AW) Flat 7f Standard 9/11 fig 62
    DATA for: Trainer 26% wins (5/19), last 14 days; Has won at this trip or further
    DATA against: Poor recent finishing positions
- Good Karma (hrs_29736280) | 6yo G | 122lb | OR 57 | draw 9 | jockey Ethan Tindall(5) | trainer John David Riches (14d 0/1) | headgear p | last run 22 days | form 433669 | MARKET 10.2% | 09:00 median 8.00 | Matchbook 9.80
    comment: In his favour, he has run over today's trip and going, and he finished third five starts back.
    DATA: model 4.3% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 26 Sep Ripon Flat 6f Good 6/11; 7 Nov Southwell (AW) Flat 8f Standard 6/11 fig 54; 23 Nov Wolverhampton (AW) Flat 7f Standard 9/11 fig 47
    DATA for: Has won at this trip or further; Carries 9 lb less than average
    DATA against: Best recent form figure 54, 5 lb below field average; Official rating 57, 9 lb below field average; Poor recent finishing positions
- Sapphire Steps (hrs_52709531) | 3yo F | 135lb | OR 70 | draw 1 | jockey Tom Eaves | trainer David Evans (14d 1/11) | headgear - | last run 12 days | form 840694 | MARKET 7.3% | 09:00 median 12.00 | Matchbook 13.00
    comment: Sapphire Steps arrives fit after a fourth last time out just 12 days ago, and she has run over today's trip and on this going before.
    DATA: model 5.4% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 4 Sep Ascot Flat 7f Good 6/8; 7 Oct Nottingham Flat 10.2f Good To Soft 9/10; 3 Dec Chelmsford (AW) Flat 6f Standard 4/6 fig 68
    DATA for: Best recent form figure 68, 9 lb above field average
- Slack Bob (hrs_55700911) | 3yo G | 133lb | OR 68 | draw 10 | jockey Marco Ghiani | trainer Clare Hobson (14d 0/2) | headgear - | last run 54 days | form 213650 | MARKET 7.0% | 09:00 median 11.00 | Matchbook 15.50
    comment: Slack Bob was unplaced last time out and is a fifth two starts back after a win five starts back, so the form has cooled, and 54 days off is a gap.
    DATA: model 9.1% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 6 Jul Ayr Flat 7.2f Good 6/11; 19 Aug Kempton Flat 7f Standard To Slow 5/10; 22 Oct Newmarket Flat 7f Soft 12/12
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -6.8% vs that field (faded)
- Get An Attitude (hrs_58993284) | 3yo F | 132lb | OR 67 | draw 7 | jockey Clifford Lee | trainer Michael Keady (14d 0/3) | headgear - | last run 19 days | form 22-24 | MARKET 6.4% | 09:00 median 12.00 | Matchbook 16.50
    comment: She has run over today's trip and going and is fit after 19 days, but 132 lb from draw 7 is a big ask.
    DATA: model 17.9% | style Leader (led 38% of runs) | runs in data 2 | last 3: 26 Jan Wolverhampton Flat 7.2f Standard 2/8; 26 Nov Chelmsford (AW) Flat 7f Standard 4/6 fig 58
    DATA for: Pace: may get an uncontested lead
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- Foothold (hrs_49143885) | 3yo G | 135lb | OR 70 | draw 3 | jockey Paddy Bradley | trainer Adam Kirby (14d 3/21) | headgear h | last run 13 days | form 254510 | MARKET 3.4% | 09:00 median 25.50 | Matchbook 30.00
    comment: Unplaced last time out, though he did win two starts back, and his other recent finishes of fifth, fourth and fifth leave him hard to fancy at 135 lb from stall three.
    DATA: model 16.7% | style Held up (led 5% of runs) | runs in data 7 | last 3: 1 May Goodwood Flat 9.9f Good 5/7; 13 May Bath Flat 8f Firm 1/5; 2 Dec Southwell (AW) Flat 8f Standard 10/10 fig 44
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 44, 15 lb below field average; Recent figures 26 lb below its current mark (looks high in the weights); Last-run finishing speed -4.2% vs that field (faded)
- Reader (hrs_49143703) | 3yo F | 133lb | OR 68 | draw 6 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 3/21) | headgear - | last run 13 days | form 334520 | MARKET 2.7% | 09:00 median 34.00 | Matchbook 38.00
    comment: Reader was beaten last time out but was second two starts back, and she's been in the frame regularly, with a third five and six starts back. Fresh from a 13-day break, she has run over today's trip and going, yet she's winless in her last six and carries 133 lb from stall 6.
    DATA: model 10.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 14 Sep Thirsk Flat 8f Good 5/9; 15 Oct Brighton Flat 8f Good 2/14 fig 75; 2 Dec Southwell (AW) Flat 8f Standard 12/12 fig 42
    DATA for: Best recent form figure 75, 16 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped)
    DATA against: Last-run finishing speed -5.9% vs that field (faded)
- Banner Beauty (hrs_45824485) | 4yo F | 127lb | OR 62 | draw 5 | jockey William Carson | trainer Tony Carroll (14d 4/51) | headgear - | last run 13 days | form 6-0000 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 48.00
    comment: Banner Beauty has been unplaced in her last four outings after a sixth five starts back, though she is back quickly after 13 days and has run over today's trip and going before.
    DATA: model 5.4% | style Held up (led 3% of runs) | runs in data 5 | last 3: 8 Aug Wexford Hurdle 16.9f Good PU/11; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 10/11 fig 53; 2 Dec Southwell (AW) Flat 8f Standard 11/12 fig 53
    DATA against: Best recent form figure 53, 6 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 6:30 Wolverhampton (AW) | race_id rac_32307972047 | All Weather Championships Handicap Stakes (Div I)
Flat | Class 6 | 7f36y | going Standard | AW | 11 runners | rating band 0-55 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Tam Lin (hrs_44786490) | 4yo G | 131lb | OR 51 | draw 8 | jockey Jason Watson | trainer Michael Appleby (14d 7/29) | headgear - | last run 7 days | form 884535 | MARKET 26.9% | 09:00 median 3.25 | Matchbook 3.35 | CHECK (skip line 3.09)
    comment: The main risk is that he is yet to win in his last six starts.
    DATA: model 16.0% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 24 Nov Lingfield (AW) Flat 7f Standard 5/13 fig 50; 26 Nov Chelmsford (AW) Flat 7f Standard 3/12 fig 62; 8 Dec Southwell (AW) Flat 7f Standard 5/14 fig 50
    DATA for: Best recent form figure 62, 13 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Trainer 24% wins (7/29), last 14 days
- Searchingtheblues (hrs_42803859) | 4yo F | 135lb | OR 55 | draw 4 | jockey Robert Havlin | trainer Mark Usher (14d 0/14) | headgear p | last run 49 days | form 024960 | MARKET 13.5% | 09:00 median 5.75 | Matchbook 7.40
    comment: Yet to win in her last six, she's unplaced last time and 49 days off, so fitness is the risk.
    DATA: model 8.8% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 23 Sep Kempton Flat 7f Standard To Slow 9/13; 6 Oct Leicester Flat 7f Good To Firm 6/10; 27 Oct Wolverhampton (AW) Flat 7f Standard 10/11 fig 43
    DATA against: Best recent form figure 43, 6 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Trainer 0 wins from 14 runs, last 14 days; Poor recent finishing positions
- Ahead of Fashion (hrs_51272998) | 3yo G | 135lb | OR 55 | draw 11 | jockey Marco Ghiani | trainer Tony Carroll (14d 4/51) | headgear - | last run 78 days | form 456488 | MARKET 12.9% | 09:00 median 6.65 | Matchbook 7.20
    comment: The risk is a 78-day absence after two eighth-placed finishes, and he is yet to win in his last six starts.
    DATA: model 6.4% | style Midfield (led 23% of runs) | runs in data 9 | last 3: 1 Sep Lingfield Flat 8f Standard 4/5; 14 Sep Kempton Flat 8f Standard To Slow 8/10; 28 Sep Wolverhampton Flat 8.6f Standard 8/12
- Based (hrs_56844060) | 3yo G | 134lb | OR 54 | draw 6 | jockey Taylor Fisher | trainer William Knight (14d 0/1) | headgear - | last run 15 days | form 407423 | MARKET 12.2% | 09:00 median 6.50 | Matchbook 8.00
    comment: Based arrives in sound form, third last time out and a second two starts back, fresh from a 15-day break, and he has run over today's trip and going before.
    DATA: model 21.4% | style Held up (led 5% of runs) | runs in data 11 | last 3: 21 Sep Wolverhampton Flat 7.2f Standard 4/9; 15 Oct Southwell (AW) Flat 7f Standard 2/11 fig 61; 30 Nov Kempton (AW) Flat 7f Standard / Slow 3/13 fig 64
    DATA for: Best recent form figure 64, 15 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Romanovich (hrs_30344804) | 7yo G | 131lb | OR 51 | draw 5 | jockey Connor Planas | trainer John O'Shea (14d 1/5) | headgear b | last run 22 days | form 570561 | MARKET 10.8% | 09:00 median 7.00 | Matchbook 9.40
    comment: Won last time out, 22 days ago, and has run over today's trip and going, but a sixth and a fifth before that suggest he's yet to string results together.
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 28 Sep Wolverhampton Flat 7.2f Standard 5/11; 3 Nov Wolverhampton (AW) Flat 7f Standard 6/11 fig 43; 23 Nov Wolverhampton (AW) Flat 7f Standard 1/11 fig 50
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Aged 7, older than most of this field
- Jackson Street (hrs_36207507) | 5yo G | 126lb | OR 46 | draw 1 | jockey William Carson | trainer Michael Attwater (14d 0/12) | headgear - | last run 21 days | form 375574 | MARKET 7.7% | 09:00 median 10.00 | Matchbook 13.00
    comment: Fourth last time out and a third six starts back are the best of his recent efforts, though Jackson Street is winless in his last six and has finished fifth or worse in all of the other four.
    DATA: model 3.8% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 21 Sep Wolverhampton Flat 7.2f Standard 5/9; 7 Oct Kempton Flat 8f Standard To Slow 7/13; 24 Nov Lingfield (AW) Flat 7f Standard 4/11 fig 42
    DATA against: Best recent form figure 42, 7 lb below field average; Trainer 0 wins from 12 runs, last 14 days
- Blue Jay Way (hrs_31755773) | 6yo G | 127lb | OR 47 | draw 9 | jockey Ethan Tindall(5) | trainer John David Riches (14d 0/1) | headgear - | last run 13 days | form 497420 | MARKET 4.3% | 09:00 median 18.00 | Matchbook 24.00
    comment: Blue Jay Way is winless in his last six and unplaced last time out, though a second two starts back shows he can get involved, and he has run over today's trip and going.
    DATA: model 9.8% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 13 Oct Wolverhampton Flat 7.2f Standard 4/9; 27 Oct Catterick Flat 6f Soft 2/10 fig 59; 2 Dec Southwell (AW) Flat 7f Standard 10/11 fig 37
    DATA for: Best recent form figure 59, 10 lb above field average; Recent figures 12 lb above its current mark (looks well handicapped)
- Candy Warhol (hrs_25745853) | 7yo G | 129lb | OR 49 | draw 12 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/19) | headgear tp | last run 7 days | form 260075 | MARKET 3.8% | 09:00 median 20.00 | Matchbook 27.00
    comment: Candy Warhol is yet to win in his last six starts, though a fifth last time out and a second six starts back show he can get involved, and he has run over today's trip and going.
    DATA: model 7.8% | style Midfield (led 4% of runs) | runs in data 20 | last 3: 2 Nov Chelmsford (AW) Flat 7f Standard 10/13 fig 30; 26 Nov Chelmsford (AW) Flat 6f Standard 7/11 fig 40; 8 Dec Wolverhampton (AW) Flat 6f Standard 5/9 fig 40
    DATA for: Trainer 26% wins (5/19), last 14 days
    DATA against: Best recent form figure 40, 9 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Aged 7, older than most of this field
- Rianka (hrs_64072414) | 3yo F | 132lb | OR 52 | draw 2 | jockey Luke Morris | trainer Martin Dunne (14d 1/6) | headgear t | last run 25 days | form 571958 | MARKET 3.6% | 09:00 median 16.00 | Matchbook 42.00
    comment: Rianka has finished eighth, a fifth and a ninth in her last three runs, so the form is hard to fancy, though she did win four starts back and has run over today's trip and going.
    DATA: model 7.3% | style Held up (led 5% of runs) | runs in data 8 | last 3: 13 Aug Windsor Flat 6.1f Good To Firm 9/11; 12 Sep Lingfield Flat 6f Standard 5/10; 20 Nov Wolverhampton (AW) Flat 6f Standard 8/13 fig 47
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Indy's Angel (hrs_42680505) | 4yo F | 126lb | OR 46 | draw 3 | jockey Aiden Brookes | trainer Philip Kirby (14d 2/16) | headgear p | last run 11 days | form 273020 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 36.00
    comment: Winless in her last six and unplaced last time out, Indy's Angel is hard to fancy, though a second two starts back and a third four starts back show she can get close, and she has run over today's trip and going.
    DATA: model 6.5% | style Prominent (led 29% of runs) | runs in data 12 | last 3: 22 Aug Redcar Flat 6f Good 11/16; 30 Sep Catterick Flat 6f Good 2/10; 4 Dec Newcastle (AW) Flat 6f Standard 10/13 fig 33
    DATA against: Best recent form figure 33, 16 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights)
- Neptune Legend (hrs_24907848) | 7yo G | 133lb | OR 53 | draw 7 | jockey Stevie Donohoe | trainer Tony Carroll (14d 4/51) | headgear - | last run 15 days | form 059008 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 95.00
    comment: Neptune Legend is winless in his last six, with an eighth last time out and a fifth five starts back his best recent finishes, though he's fresh enough after 15 days and has run over today's trip and going.
    DATA: model 5.5% | style Held up (led 5% of runs) | runs in data 18 | last 3: 29 Oct Bath Flat 5f Soft 12/15 fig 51; 19 Nov Lingfield (AW) Flat 7f Standard 12/13 fig 42; 30 Nov Wolverhampton (AW) Flat 5f Standard 8/10 fig 42
    DATA against: Poor recent finishing positions; Aged 7, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 7:00 Wolverhampton (AW) | race_id rac_32307642757 | All Weather Championships Handicap Stakes (Div II)
Flat | Class 6 | 7f36y | going Standard | AW | 11 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - On Key is the only habitual front-runner and may be allowed an easy lead.
- Barry The Worm (hrs_53081427) | 3yo G | 135lb | OR 55 | draw 8 | jockey Finley Marsh | trainer Edward Smyth-Osbourne (14d 0/3) | headgear - | last run 6 days | form 142234 | MARKET 34.8% | 09:00 median 2.38 | Matchbook 2.64
    comment: Barry The Worm has hit the frame in four of his last six, finishing a third two starts back and a second three starts back, and he's fit after just six days off, with experience of today's trip and going. The risk is a fourth last time out and a winless run since his success six starts back, while he carries 135 lb from stall eight.
    DATA: model 21.1% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 3 Nov Wolverhampton (AW) Flat 7f Standard 2/11 fig 57; 20 Nov Wolverhampton (AW) Flat 6f Standard 3/13 fig 57; 9 Dec Lingfield (AW) Flat 7f Standard 4/12 fig 53
    DATA for: Best recent form figure 57, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- Mister Sky Blue (hrs_43605611) | 4yo G | 126lb | OR 46 | draw 9 | jockey Joanna Mason | trainer Gemma Tutty (14d 2/10) | headgear - | last run 13 days | form 444339 | MARKET 12.4% | 09:00 median 6.50 | Matchbook 7.60
    comment: Mister Sky Blue is yet to win in his last six, but two thirds, two and three starts back, and a run of fourths show he is consistent. A ninth last time out and 126 lb from stall nine temper that, though he has run over this trip and going and is fit after 13 days off.
    DATA: model 7.0% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 25 Nov Newcastle (AW) Flat 7f Standard 3/12 fig 46; 1 Dec Wolverhampton (AW) Flat 7f Standard 3/9 fig 42; 2 Dec Southwell (AW) Flat 7f Standard 9/11 fig 35
    DATA for: Trainer 20% wins (2/10), last 14 days; Good recent finishing positions
- Able Astra (hrs_57816178) | 3yo F | 130lb | OR 50 | draw 2 | jockey Hector Crouch | trainer Clive Cox (14d 0/6) | headgear - | last run 50 days | form 495533 | MARKET 10.3% | 09:00 median 7.00 | Matchbook 10.50
    comment: Able Astra has been placed in her last two, a third last time out and another third two starts back, and has run over today's trip and going, but she is yet to win in her last six and returns after 50 days off.
    DATA: model 12.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 29 Sep Wolverhampton Flat 7.2f Standard 5/10; 15 Oct Southwell (AW) Flat 7f Standard 3/13 fig 59; 26 Oct Southwell (AW) Flat 7f Standard 3/11 fig 51
    DATA for: Best recent form figure 59, 10 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Last-run finishing speed +2.8% vs that field (finished strongly); Good recent finishing positions
- Park Lane Penny (hrs_50434524) | 3yo F | 132lb | OR 52 | draw 7 | jockey Tom Eaves | trainer Ivan Furtado (14d 2/17) | headgear - | last run 87 days | form 982152 | MARKET 8.8% | 09:00 median 9.00 | Matchbook 11.00
    DATA: model 18.2% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 16 Jul Thirsk Flat 8f Good To Firm 1/13; 8 Aug Redcar Flat 8f Good To Firm 5/8; 19 Sep Newcastle Flat 10.2f Standard 2/11
    DATA for: Has won at this trip or further; Good recent finishing positions
- On Key (hrs_44417639) | 4yo G | 135lb | OR 55 | draw 1 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/19) | headgear p | last run 22 days | form 374298 | MARKET 8.5% | 09:00 median 9.50 | Matchbook 11.50
    comment: The risk is form that has tailed off, with an eighth last time and a ninth before that.
    DATA: model 7.4% | style Leader (led 29% of runs) | runs in data 21 | last 3: 13 Oct Wolverhampton Flat 6.1f Standard 2/12; 27 Oct Wolverhampton (AW) Flat 7f Standard 9/9 fig 41; 23 Nov Wolverhampton (AW) Flat 7f Standard 8/11 fig 50
    DATA for: Trainer 26% wins (5/19), last 14 days; Has won at this trip or further; Pace: may get an uncontested lead
- Fistral Beach (hrs_35417326) | 5yo M | 133lb | OR 53 | draw 3 | jockey Jack Doughty | trainer John Mackie (14d 1/5) | headgear p | last run 19 days | form 237007 | MARKET 7.4% | 09:00 median 11.00 | Matchbook 13.00
    comment: Fistral Beach has run over today's trip and going and was third and second five and six starts back, but she's been unplaced in three of her last four, including a seventh last time out, 19 days ago.
    DATA: model 3.7% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 14 Jul Wolverhampton Flat 7.2f Standard 10/10; 5 Nov Southwell (AW) Flat 7f Standard 10/10 fig 32; 26 Nov Chelmsford (AW) Flat 7f Standard 7/12 fig 50
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Poor recent finishing positions
- Cloch Nua (hrs_26649840) | 7yo G | 131lb | OR 51 | draw 5 | jockey Zak Wheatley | trainer Tony Culhane & Stella Barclay (14d 0/3) | headgear - | last run 15 days | form 366340 | MARKET 6.7% | 09:00 median 12.00 | Matchbook 14.00
    comment: Cloch Nua is yet to win in his last six starts, though a third three starts back and a fourth two starts back show he is capable of running into the places, and he has run over today's trip and going.
    DATA: model 10.5% | style Held up (led 3% of runs) | runs in data 8 | last 3: 17 Oct Southwell (AW) Flat 8f Standard 3/11 fig 54; 6 Nov Newcastle (AW) Flat 8f Standard 4/14 fig 52; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 11/12 fig 41
    DATA for: Best recent form figure 54, 5 lb above field average
- Spirited Dancer (hrs_39060392) | 4yo F | 126lb | OR 46 | draw 4 | jockey Luke Morris | trainer Tony Carroll (14d 4/51) | headgear - | last run 56 days | form 862555 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 20.00
    comment: Spirited Dancer has been consistent, with three straight fifths and a second four starts back, and she has run over today's trip and on this going before.
    DATA: model 8.9% | style Held up (led 4% of runs) | runs in data 12 | last 3: 13 Sep Bath Flat 5f Good To Soft 5/13; 2 Oct Wolverhampton Flat 5.1f Standard 5/11; 20 Oct Newcastle (AW) Flat 5f Standard 5/10 fig 43
    DATA against: Best recent form figure 43, 6 lb below field average
- Macs Dilemma (hrs_22392034) | 8yo G | 128lb | OR 48 | draw 6 | jockey William Carson | trainer John O'Shea (14d 1/5) | headgear - | last run 49 days | form 707-57 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 34.00
    comment: A 49-day break is the one reservation, though he runs off an official mark of 48 from stall six.
    DATA: model 3.2% | style Held up (led 8% of runs) | runs in data 2 | last 3: 28 Sep Wolverhampton Flat 7.2f Standard 5/11; 27 Oct Wolverhampton (AW) Flat 7f Standard 7/9 fig 41
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 41, 8 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Toy Soldier (hrs_39961607) | 4yo G | 126lb | OR 45 | draw 12 | jockey Lexie Clarkson(7) | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear - | last run 20 days | form 755888 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    comment: Toy Soldier is hard to fancy, having finished eighth in each of his last three outings and yet to win in his last six starts, with a fifth four starts back his best recent effort.
    DATA: model 4.5% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 29 Sep Ayr Flat 7.2f Heavy 8/11; 16 Oct Newcastle (AW) Flat 7f Standard 8/8 fig 28; 25 Nov Newcastle (AW) Flat 7f Standard 8/12 fig 42
    DATA against: Best recent form figure 42, 7 lb below field average; Official rating 45, 5 lb below field average; Poor recent finishing positions
- Elemma (hrs_52054961) | 3yo F | 132lb | OR 52 | draw 10 | jockey Cam Hardie | trainer Richard & Peter Fahey (14d 3/16) | headgear p (1st time) | wind surgery | last run 13 days | form 457008 | MARKET 0.9% | 09:00 median 51.00 | Matchbook 270.00
    comment: Elemma is winless in her last six, with an eighth last time out and a run of unplaced efforts before that, so she is hard to fancy.
    DATA: model 2.9% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 25 Jun Newcastle Flat 7.1f Standard To Slow 13/13; 8 Aug Ayr Flat 6f Good 13/13; 2 Dec Newcastle (AW) Flat 7f Standard 8/8
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions

## 7:30 Wolverhampton (AW) | race_id rac_32307644694 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 6 | 6f20y | going Standard | AW | 11 runners | rating band 0-55 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Zoulu Warrior (hrs_412693288) | 4yo G | 135lb | OR 55 | draw 5 | jockey Billy Loughnane | trainer Heather Main (14d 0/3) | headgear p | last run 49 days | form 075006 | MARKET 37.4% | 09:00 median 2.25 | Matchbook 2.38
    DATA: model 11.2% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 7 Sep Windsor Flat 6.1f Good 10/13; 23 Sep Kempton Flat 7f Standard To Slow 11/13; 27 Oct Wolverhampton (AW) Flat 7f Standard 6/11 fig 51
    DATA for: Best recent form figure 51, 5 lb above field average
    DATA against: Poor recent finishing positions
- Luna Beaux (hrs_51273173) | 3yo F | 132lb | OR 52 | draw 4 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/2) | headgear - | last run 7 days | form 445462 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 6.00
    comment: Luna Beaux comes here sharp after a second last time out just seven days ago, and she has run over today's trip and going before.
    DATA: model 11.3% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 8 Jul Chepstow Flat 7.1f Good To Firm 4/6; 3 Nov Wolverhampton (AW) Flat 7f Standard 6/10 fig 45; 8 Dec Wolverhampton (AW) Flat 6f Standard 2/10 fig 56
    DATA for: Best recent form figure 56, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Mister Moet (hrs_52117359) | 3yo G | 133lb | OR 47 | draw 6 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/19) | headgear b | last run 7 days | form 004771 | MARKET 10.5% | 09:00 median 8.00 | Matchbook 9.00
    DATA: model 10.9% | style Prominent (led 3% of runs) | runs in data 21 | last 3: 3 Nov Wolverhampton (AW) Flat 5f Standard 7/9 fig 39; 24 Nov Wolverhampton (AW) Flat 6f Standard 7/13 fig 41; 8 Dec Wolverhampton (AW) Flat 6f Standard 1/10 fig 52
    DATA for: Best recent form figure 52, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Trainer 26% wins (5/19), last 14 days; Has won at this trip or further
- Masai Angel (hrs_53743501) | 3yo G | 132lb | OR 52 | draw 3 | jockey David Nolan | trainer Richard & Peter Fahey (14d 3/16) | headgear h | last run 26 days | form 057350 | MARKET 10.3% | 09:00 median 7.00 | Matchbook 10.00
    comment: Masai Angel is yet to win in his last six, unplaced last time out and a fifth two starts back, so he is hard to fancy, though a third three starts back and prior experience of today's trip and going offer some respite.
    DATA: model 15.4% | style Held up (led 3% of runs) | runs in data 10 | last 3: 27 Oct Wolverhampton (AW) Flat 6f Standard 3/12 fig 55; 7 Nov Southwell (AW) Flat 6f Standard 5/11 fig 50; 19 Nov Newcastle (AW) Flat 7f Standard 10/13 fig 35
    DATA for: Best recent form figure 55, 9 lb above field average
    DATA against: Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Due Date (hrs_28535101) | 6yo G | 132lb | OR 52 | draw 10 | jockey Joe Leavy | trainer Charlie Wallis (14d 0/2) | headgear v | last run 19 days | form 624352 | MARKET 9.8% | 09:00 median 8.00 | Matchbook 9.80
    comment: Due Date arrives in cracking order, second last time out and 19 days fresh, with a second and a third among his last six runs, and he has run over today's trip and on this going before.
    DATA: model 13.2% | style Midfield (led 23% of runs) | runs in data 11 | last 3: 15 Sep Wolverhampton Flat 6.1f Standard 3/12; 24 Oct Southwell (AW) Flat 6f Standard 5/11 fig 50; 26 Nov Chelmsford (AW) Flat 6f Standard 2/11 fig 56
    DATA for: Best recent form figure 56, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions
- Havana Joy (hrs_41564943) | 4yo F | 132lb | OR 52 | draw 2 | jockey Jason Watson | trainer Charles Hills (14d 2/5) | headgear - | wind surgery | last run 52 days | form 9-6670 | MARKET 4.1% | 09:00 median 19.00 | Matchbook 25.00
    comment: The main risk is a poor recent run, unplaced last time and a sixth three starts back, plus 52 days off, with 132 lb to carry from draw 2.
    DATA: model 4.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 21 Apr Wolverhampton Flat 6.1f Standard 6/6; 29 May Brighton Flat 7f Good To Firm 7/7; 24 Oct Southwell (AW) Flat 6f Standard 10/11 fig 36
    DATA for: Trainer 40% wins (2/5), last 14 days
    DATA against: Best recent form figure 36, 10 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Just Dreaming (hrs_49143164) | 3yo F | 132lb | OR 52 | draw 7 | jockey Clifford Lee | trainer John Gallagher (14d 0/1) | headgear ht | last run 15 days | form 752494 | MARKET 4.0% | 09:00 median 15.00 | Matchbook 34.00
    comment: Winless in her last six, Just Dreaming was fourth last time out, 15 days ago, and a second four starts back is the best of her recent form.
    DATA: model 6.2% | style Prominent (led 38% of runs) | runs in data 6 | last 3: 24 Aug Windsor Flat 6.1f Good To Firm 4/5; 16 Sep Sandown Flat 5f Good 9/10; 30 Nov Wolverhampton (AW) Flat 5f Standard 4/10 fig 52
    DATA for: Best recent form figure 52, 6 lb above field average
- Basholo (hrs_25746112) | 7yo M | 131lb | OR 51 | draw 11 | jockey Zak Wheatley | trainer Tony Culhane & Stella Barclay (14d 0/3) | headgear - | last run 15 days | form 406606 | MARKET 3.3% | 09:00 median 17.00 | Matchbook 50.00
    comment: Basholo has finished sixth last time out and sixth again three starts back, yet to win in her last six, though she's fresh enough after 15 days and has run over today's trip and going before.
    DATA: model 5.0% | style Held up (led 4% of runs) | runs in data 9 | last 3: 15 Sep Wolverhampton Flat 5.1f Standard 6/9; 19 Oct Wolverhampton (AW) Flat 5f Standard 10/11 fig 40; 30 Nov Wolverhampton (AW) Flat 5f Standard 6/10 fig 45
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Warrnambool (hrs_46295669) | 4yo G | 129lb | OR 49 | draw 9 | jockey Grace McEntee | trainer Nick Littmoden (14d 1/3) | headgear - | last run 6 days | form -04680 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 50.00
    comment: Winless in his last five, Warrnambool was unplaced last time out and a sixth three starts back is his best finish since a fourth four runs ago, so he is hard to fancy.
    DATA: model 8.7% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 1 Sep Lingfield Flat 10f Standard 6/10; 18 Sep Wolverhampton Flat 7.2f Standard 8/10; 9 Dec Kempton (AW) Flat 8f Standard / Slow 10/13 fig 30
    DATA against: Best recent form figure 30, 16 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights); Poor recent finishing positions
- The Bear of Saints (hrs_42226891) | 4yo G | 131lb | OR 51 | draw 1 | jockey William Carson | trainer John O'Shea (14d 1/5) | headgear - | last run 49 days | form /03739 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 85.00
    comment: The Bear of Saints has twice finished third in his last five, including two starts back, and has run over today's trip and going, but he's yet to win in that spell and was only ninth last time, 49 days ago.
    DATA: model 9.3% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 24 Aug Windsor Flat 5.1f Good To Firm 7/9; 27 Sep Ffos Las Flat 6f Soft 3/11; 27 Oct Wolverhampton (AW) Flat 5f Standard 9/9 fig 29
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 29, 17 lb below field average; Recent figures 22 lb below its current mark (looks high in the weights)
- Pop Dancer (hrs_19288997) | 9yo G | 133lb | OR 53 | draw 8 | jockey Luke Morris | trainer Tony Carroll (14d 4/51) | headgear - | last run 64 days | form 00-650 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    comment: Pop Dancer is winless in his last five, with a fifth two starts back and a sixth three starts back his best efforts, and he returns after 64 days off.
    DATA: model 4.3% | style Held up (led 8% of runs) | runs in data 3 | last 3: 5 Aug Brighton Flat 5.3f Good To Firm 6/6; 1 Sep Brighton Flat 5.3f Good 5/6; 12 Oct Kempton Flat 6f Standard To Slow 10/10
    DATA against: Aged 9, older than most of this field; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here

## 8:00 Wolverhampton (AW) | race_id rac_32307646631 | AWC 14 Handicap Stakes
Flat | Class 6 | 1m142y | going Standard | AW | 13 runners | rating band 0-55 | age 4yo+
DATA pace: Lone leader - Man Is King is the only habitual front-runner and may be allowed an easy lead.
- Book of Life (hrs_31966137) | 6yo G | 131lb | OR 51 | draw 2 | jockey Paddy Bradley | trainer Patrick Morris (14d 5/17) | headgear p | last run 11 days | form 244334 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 6.80 | CHECK (skip line 5.70)
    comment: Book of Life is consistent, finishing fourth last time out, a third two starts back and another third three starts back, and he has run over today's trip and going before, but he is yet to win in his last six outings.
    DATA: model 9.3% | style Held up (led 3% of runs) | runs in data 20 | last 3: 6 Nov Newcastle (AW) Flat 8f Standard 3/14 fig 53; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 3/13 fig 55; 4 Dec Newcastle (AW) Flat 8f Standard 4/13 fig 54
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Trainer 29% wins (5/17), last 14 days; Good recent finishing positions
- Tortola (hrs_43667351) | 4yo F | 127lb | OR 47 | draw 9 | jockey Gina Mangan | trainer Alastair Ralph (14d 2/8) | headgear - | last run 3 days | form 078402 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 6.80
    comment: Tortola is winless in her last six, yet she was second last time out, just three days ago, and has run over today's trip and going before.
    DATA: model 5.1% | style Held up (led 8% of runs) | runs in data 10 | last 3: 21 Sep Wolverhampton Flat 7.2f Standard 4/10; 3 Nov Wolverhampton (AW) Flat 7f Standard 10/11 fig 34; 12 Dec Wolverhampton (AW) Flat 8.5f Standard 2/7 fig 55
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Trainer 25% wins (2/8), last 14 days
- King of Speed (hrs_23566361) | 7yo G | 130lb | OR 50 | draw 10 | jockey Billy Loughnane | trainer Mark Loughnane (14d 2/17) | headgear t | last run 45 days | form 353800 | MARKET 12.7% | 09:00 median 5.00 | Matchbook 9.40
    comment: King of Speed has been unplaced in his last two outings after a third four starts back, and he returns after 45 days off.
    DATA: model 3.4% | style Prominent (led 4% of runs) | runs in data 11 | last 3: 13 Jun Bath Flat 8f Good 8/11; 6 Jul Wolverhampton Flat 8.6f Standard 12/13; 31 Oct Southwell (AW) Flat 8f Standard 12/14 fig 36
    DATA against: Best recent form figure 36, 16 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Popeye Doyle (hrs_39961208) | 4yo G | 135lb | OR 55 | draw 3 | jockey Darragh O'Sullivan(7) | trainer Jessica Bedi (14d 1/7) | headgear tb | last run 18 days | form 976586 | MARKET 12.0% | 09:00 median 6.50 | Matchbook 8.00
    comment: Popeye Doyle is winless in his last six, finishing sixth last time out, and has been no better than a fifth three starts back, though he has run over today's trip and going and is fit after 18 days off.
    DATA: model 5.9% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 28 Sep Wolverhampton Flat 9.5f Standard 5/10; 29 Oct Southwell (AW) Flat 8f Standard 8/13 fig 53; 27 Nov Southwell (AW) Flat 8f Standard 6/13 fig 55
- African Spirit (hrs_37289504) | 5yo G | 133lb | OR 53 | draw 11 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 2/19) | headgear b (1st time) | last run 22 days | form 333173 | MARKET 9.8% | 09:00 median 8.00 | Matchbook 9.80
    comment: African Spirit arrives in solid order, third last time out and a winner three starts back, with five thirds or better in his last six, and he has run over today's trip and going before.
    DATA: model 16.5% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 29 Sep Wolverhampton Flat 8.6f Standard 1/8; 24 Oct Southwell (AW) Flat 8f Standard 7/13 fig 49; 23 Nov Newcastle (AW) Flat 8f Standard 3/14 fig 62
    DATA for: Best recent form figure 62, 10 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Last-run finishing speed +3.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; First-time headgear
- Merapi (hrs_53960305) | 4yo F | 135lb | OR 55 | draw 7 | jockey Lewis Edmunds | trainer Michael Keady (14d 0/3) | headgear v | last run 15 days | form 264872 | MARKET 9.6% | 09:00 median 9.00 | Matchbook 9.40
    comment: The risk is a winless record in her last six starts, with three finishes of sixth or worse in that spell.
    DATA: model 9.1% | style Held up (led 8% of runs) | runs in data 10 | last 3: 12 Oct Yarmouth Flat 8f Good To Soft 8/12; 22 Nov Lingfield (AW) Flat 10f Standard 7/12 fig 49; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 2/12 fig 53
- Pitney (hrs_34471045) | 5yo G | 135lb | OR 55 | draw 13 | jockey William Carson | trainer Michael Attwater (14d 0/12) | headgear v | last run 25 days | form 250451 | MARKET 7.5% | 09:00 median 11.25 | Matchbook 12.50
    comment: The one reservation is a modest record in the runs before that, with a fifth and a fourth.
    DATA: model 15.7% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 19 Oct Bath Flat 8f Good To Soft 4/14 fig 57; 29 Oct Bath Flat 8f Soft 5/14 fig 59; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 1/13 fig 60
    DATA for: Best recent form figure 60, 8 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Cy Twombly (hrs_45887639) | 4yo G | 130lb | OR 50 | draw 8 | jockey Finley Marsh | trainer John Mackie (14d 1/5) | headgear b | last run 15 days | form 883736 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 14.00
    comment: Cy Twombly is winless in his last six, with a sixth last time out and just two thirds in that spell, so he is hard to fancy at 130 lb from stall eight.
    DATA: model 5.5% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 10 Oct Southwell Flat 8.1f Standard 7/12; 31 Oct Southwell (AW) Flat 8f Standard 3/14 fig 56; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 6/12 fig 45
    DATA for: Best recent form figure 56, 4 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days
- Bass Player (hrs_29842631) | 7yo G | 134lb | OR 54 | draw 4 | jockey Matthew Lloyd Slater(7) | trainer Kevin & Lauren Frost (14d 0/10) | headgear t | last run 18 days | form -90530 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.00
    comment: The risk is a weight of 134 lb and no win in his last five starts.
    DATA: model 7.3% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 31 May Nottingham Flat 8.3f Good 5/7; 25 Jun Leicester Flat 7f Good To Firm 3/5; 27 Nov Southwell (AW) Flat 8f Standard 12/13 fig 43
    DATA against: Best recent form figure 43, 9 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Trainer 0 wins from 10 runs, last 14 days
- Create (hrs_30455194) | 6yo M | 129lb | OR 49 | draw 1 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/19) | headgear p | last run 42 days | form 107324 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 28.00
    comment: Fourth last time out, after a second two starts back and a third three starts back, she's been consistent without winning since six starts ago, and 42 days off is a slight query.
    DATA: model 8.5% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 28 Sep Wolverhampton Flat 7.2f Standard 3/11; 13 Oct Wolverhampton Flat 7.2f Standard 2/9; 3 Nov Wolverhampton (AW) Flat 7f Standard 4/11 fig 47
    DATA for: Trainer 26% wins (5/19), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 47, 5 lb below field average
- Man Is King (hrs_26874862) | 7yo G | 133lb | OR 53 | draw 5 | jockey Luke Morris | trainer David Flood (14d 0/1) | headgear t | last run 15 days | form 546595 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 50.00
    comment: Winless in his last six, Man Is King was a fifth last time out, fifteen days ago, and has run over today's trip and going before, but a ninth two starts back and no better than a fourth in that spell leave him short of a strong case.
    DATA: model 2.7% | style Leader (led 57% of runs) | runs in data 22 | last 3: 15 Jul Bath Flat 11.6f Firm 5/8; 7 Nov Southwell (AW) Flat 12f Standard 9/10 fig 25; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 5/12 fig 51
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
- Fozzy Osbourne (hrs_64967952) | 5yo G | 132lb | OR 52 | draw 12 | jockey Joe Leavy | trainer Grace Harris (14d 1/6) | headgear tp | last run 15 days | form 563509 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 75.00
    comment: Fozzy Osbourne is winless in his last six, finishing ninth last time out and without a top-three finish since a third four starts back, so he is hard to fancy.
    DATA: model 4.3% | style Held up (led 3% of runs) | runs in data 8 | last 3: 9 Aug Chepstow Flat 8.1f Good To Firm 11/12; 18 Nov Ffos Las Hurdle 16f Good To Soft PU/9; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 9/12 fig 49
    DATA against: Poor recent finishing positions
- Northern Cracksman (hrs_36354304) | 5yo G | 130lb | OR 50 | draw 6 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 2/17) | headgear t | last run 371 days | form 57000- | MARKET 1.4% | 09:00 median 67.00 | Matchbook 80.00
    comment: Winless in his last five, with three unplaced efforts since a seventh and a fifth, and now returning after 371 days off, Northern Cracksman is hard to fancy.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 371-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 8:30 Wolverhampton (AW) | race_id rac_32307648568 | Midnite It's Actually Pretty Good Handicap Stakes
Flat | Class 6 | 1m4f51y | going Standard | AW | 10 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Cavalry Call (hrs_34471794) | 5yo G | 132lb | OR 49 | draw 7 | jockey Billy Loughnane | trainer Patrick Morris (14d 5/17) | headgear - | last run 7 days | form 008321 | MARKET 32.5% | 09:00 median 2.63 | Matchbook 2.82
    comment: Cavalry Call arrives in cracking nick, a winner last time out, a second two starts back, and a third three starts back, with just seven days since that success and experience of today's trip and going.
    DATA: model 12.2% | style Prominent (led 23% of runs) | runs in data 11 | last 3: 5 Nov Chelmsford (AW) Flat 10f Standard 3/13 fig 53; 26 Nov Chelmsford (AW) Flat 13.5f Standard 2/13 fig 48; 8 Dec Southwell (AW) Flat 11f Standard 1/12 fig 58
    DATA for: Recent figures 9 lb above its current mark (looks well handicapped); Trainer 29% wins (5/17), last 14 days; Last-run finishing speed +4.2% vs that field (finished strongly); Good recent finishing positions
- Sevenkingsmustdie (hrs_62941165) | 4yo G | 137lb | OR 59 | draw 10 | jockey Luke Morris | trainer Alan King (14d 0/19) | headgear - | last run 47 days | form 057314 | MARKET 21.2% | 09:00 median 4.00 | Matchbook 4.50
    comment: The main risk is a 47-day break, which leaves fitness a question.
    DATA: model 20.3% | style Held up (led 3% of runs) | runs in data 8 | last 3: 1 Sep Wolverhampton Flat 12.2f Standard 3/6; 29 Sep Wolverhampton Flat 12.2f Standard 1/6; 29 Oct Southwell (AW) Flat 14f Standard 4/12 fig 57
    DATA for: Official rating 59, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 19 runs, last 14 days; Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Far Far Out (hrs_56811433) | 3yo G | 134lb | OR 60 | draw 9 | jockey William Carson | trainer Tony Carroll (14d 4/51) | headgear - | last run 8 days | form 042112 | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.40
    comment: Far Far Out arrives in fine nick, a second last time out after wins two and three starts back, and he's fresh from a run just eight days ago with experience of today's trip and going.
    DATA: model 22.1% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 5 Nov Chelmsford (AW) Flat 10f Standard 1/14 fig 62; 24 Nov Lingfield (AW) Flat 10f Standard 1/14 fig 63; 7 Dec Wolverhampton (AW) Flat 12f Standard 2/10 fig 64
    DATA for: Best recent form figure 64, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 60, 7 lb above field average; Good recent finishing positions
- Pseudonym (hrs_65549918) | 3yo F | 134lb | OR 60 | draw 2 | jockey Harry Vigors(5) | trainer Ollie Sangster (14d 3/16) | headgear - | last run 13 days | form 96766 | MARKET 10.0% | 09:00 median 7.75 | Matchbook 9.80
    DATA: model 11.6% | style Held up (led 3% of runs) | runs in data 5 | last 3: 3 Oct Southwell Flat 7.1f Standard 7/11; 4 Nov Kempton (AW) Flat 12f Standard / Slow 6/14 fig 60; 2 Dec Southwell (AW) Flat 14f Standard 6/9 fig 55
    DATA for: Best recent form figure 60, 6 lb above field average; Official rating 60, 7 lb above field average
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Five Moons (hrs_59862551) | 3yo F | 134lb | OR 60 | draw 4 | jockey Robert Havlin | trainer Simon Crisford (14d 1/10) | headgear p | last run 18 days | form 460365 | MARKET 9.7% | 09:00 median 8.00 | Matchbook 11.50
    comment: Five Moons has run over today's trip and on this going, and she arrives fit after 18 days, with a third three starts back her best recent finish.
    DATA: model 10.0% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 12 Oct Yarmouth Flat 14.1f Good To Soft 3/11; 22 Oct Southwell (AW) Flat 14f Standard 6/12 fig 60; 27 Nov Southwell (AW) Flat 12f Standard 5/13 fig 62
    DATA for: Best recent form figure 62, 8 lb above field average; Official rating 60, 7 lb above field average
- Imola (hrs_36779883) | 5yo M | 138lb | OR 60 | draw 1 | jockey Hector Crouch | trainer Joey Ramsden (14d 0/7) | headgear v | last run 12 days | form 047627 | MARKET 6.4% | 09:00 median 12.00 | Matchbook 15.50
    comment: The risk is a seventh last time out, and she remains winless in her last six starts.
    DATA: model 9.3% | style Midfield (led 3% of runs) | runs in data 16 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 6/12 fig 57; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 2/12 fig 68; 3 Dec Southwell (AW) Flat 8f Standard 7/10 fig 51
    DATA for: Best recent form figure 68, 14 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Official rating 60, 7 lb above field average
    DATA against: Carries 6 lb more than average
- Late Claim (hrs_53633118) | 5yo M | 124lb | OR 45 | draw 5 | jockey Finlay Bassett(7) | trainer John Mackie (14d 1/5) | headgear tp | last run 7 days | form 378633 | MARKET 3.8% | 09:00 median 18.00 | Matchbook 30.00
    comment: She has run over today's trip and going and is back quickly after seven days, though she is hard to fancy at 124 lb.
    DATA: model 6.1% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 21 Sep Wolverhampton Flat 12.2f Standard 6/9; 28 Sep Wolverhampton Flat 14f Standard 3/10; 8 Dec Wolverhampton (AW) Flat 12f Standard 3/10 fig 43
    DATA for: Trainer 20% wins (1/5), last 14 days; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 43, 11 lb below field average; Official rating 45, 8 lb below field average
- Virtual Hug (hrs_21687722) | 8yo G | 126lb | OR 48 | draw 3 | jockey Kieran O'Neill | trainer Nikki Evans (14d 0/3) | headgear t | last run 42 days | form 344606 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 50.00
    comment: Winless in his last six, Virtual Hug was sixth last time out 42 days ago, and he's hard to fancy with just a third six starts back as his best recent finish.
    DATA: model 2.9% | style Held up (led 5% of runs) | runs in data 11 | last 3: 21 Aug Ffos Las Flat 11.9f Good 6/10; 13 Sep Bath Flat 14f Good To Soft 11/12; 3 Nov Wolverhampton (AW) Flat 12f Standard 6/11 fig 48
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 48, 6 lb below field average; Official rating 48, 5 lb below field average; Poor recent finishing positions; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Bluenose Belle (hrs_22771840) | 8yo M | 133lb | OR 55 | draw 8 | jockey Seamus Cronin(3) | trainer Richard Phillips (14d 0/6) | headgear - | last run 250 days | form 2603/9 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 160.00
    comment: Bluenose Belle is yet to win in her last five starts and was ninth last time out, but a third two starts back shows she can reach the frame, and she has run over today's trip and going.
    DATA: model 4.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Feb Wolverhampton Flat 12.2f Standard 9/12; 11 Mar Huntingdon Hurdle 15.8f Good 5/9; 9 Apr Taunton Hurdle 16.5f Good F/8
    DATA against: Returns from a 250-day break; Aged 8, older than most of this field
- Blazing Gaden (hrs_59430056) | 5yo G | 124lb | OR 36 | draw 6 | jockey Alice Bond(5) | trainer D. J. Jeffreys (14d 0/4) | headgear - | last run 14 days | form 9408 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 200.00
    comment: Blazing Gaden is winless in his last four, finishing eighth last time out and ninth four starts back, with only a fourth three starts back to cling to.
    DATA: model 0.4% | style Held up (led 4% of runs) | runs in data 10 | last 3: 1 Sep Lingfield Flat 6f Standard 4/4; 15 Sep Wolverhampton Flat 6.1f Standard 11/12; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 8/12 fig 28
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 28, 26 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 36, 17 lb below field average; Pace: steady gallop likely, hard to come from off the pace
