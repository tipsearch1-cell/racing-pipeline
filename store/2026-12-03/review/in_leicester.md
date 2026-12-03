# Card review packet: Leicester, 2026-12-03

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
{"meeting": "leicester", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:14 Leicester | race_id rac_32306426321 | Hegarty Solicitors Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f113y | going Good | Turf | 3 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Fortis Et Liber (hrs_52709083) | 5yo G | 160lb | OR 112 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 30/102) | headgear - | last run 7 days | form 2R272 | MARKET 83.3% | 09:00 median 1.13 | Matchbook 1.17
    DATA: model 26.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 31 Aug Downpatrick Hurdle 21.8f Good 2/9; 2 Oct Gowran Park Hurdle 20.2f Good 7/17; 26 Nov Taunton Hurdle 16.5f Good To Firm 2/6 fig 104
    DATA for: Trainer 29% wins (30/102), last 14 days; Last-run finishing speed +3.6% vs that field (finished strongly); Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Earnest Belief (hrs_52418212) | 4yo G | 160lb | OR 102 | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 3/39) | headgear tp | wind surgery | last run 85 days | form -43334 | MARKET 14.0% | 09:00 median 6.00 | Matchbook 7.60
    DATA: model 67.3% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 1 Jul Worcester Hurdle 16f Good 3/11; 22 Jul Worcester Hurdle 16f Good 3/9; 9 Sep Sedgefield Hurdle 21.2f Good 4/5
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -2.9% vs that field (faded)
- Retro Rocket (hrs_65225328) | 3yo G | 145lb | OR - | draw 0 | jockey James Best | trainer Martin Keighley (14d 0/6) | headgear - | last run 13 days | form 6 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 44.00
    DATA: model 6.5% | style Held up (led 4% of runs) | runs in data 6 | last 3: 6 Aug Southwell Flat 8.1f Standard 8/10; 31 Aug Ripon Flat 9.8f Soft 8/10; 20 Nov Catterick Hurdle 15.5f Good 6/10 fig 77
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 12:49 Leicester | race_id rac_32306428258 | Racecourse Live Streams On Racing TV Extra 'National Hunt' Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f110y | going Good | Turf | 3 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Kaydence (hrs_52677198) | 6yo M | 151lb | OR 107 | draw 0 | jockey Lewis Saunders(5) | trainer Olly Murphy (14d 11/46) | headgear - | wind surgery | last run 204 days | form 1882-3 | MARKET 80.5% | 09:00 median 1.17 | Matchbook 1.20
    DATA: model 65.1% | style Unknown | runs in data 3 | last 3: 5 Mar Wincanton Hurdle 15.2f Good To Soft 8/13; 14 Apr Newton Abbot Hurdle 21.6f Good 2/10; 13 May Perth Hurdle 20.2f Good To Soft 3/11
    DATA for: Trainer 24% wins (11/46), last 14 days; Good recent finishing positions
    DATA against: Returns from a 204-day break
- Rhythm of Life (hrs_50402401) | 5yo M | 151lb | OR 95 | draw 0 | jockey Harry Reed | trainer Nick Scholfield (14d 0/11) | headgear - | last run 58 days | form -34444 | MARKET 14.3% | 09:00 median 6.00 | Matchbook 7.40
    DATA: model 24.8% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 20 Sep Plumpton Hurdle 20.5f Good 4/6; 2 Oct Hexham Hurdle 16.2f Good 4/6; 6 Oct Huntingdon Hurdle 19.6f Good 4/5
    DATA against: Trainer 0 wins from 11 runs, last 14 days
- Ava's Friend Bill (hrs_17395805567) | 5yo G | 158lb | OR - | draw 0 | jockey Robert Dunne | trainer Rob Summers (14d 0/1) | headgear - | last run 12 days | form 5 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 20.00
    DATA: model 10.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Ascot Hurdle 21.5f Good To Firm 5/6 fig 95
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 1:24 Leicester | race_id rac_32306430195 | Join Racing TV Today Mares' Novices' Hurdle Race (Herring Queen Mares' Novices' Hurdle Series Qualifier) (GBB Race)
Hurdle | Class 3 | 1m7f113y | going Good | Turf | 3 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Thatsnotmyname (hrs_63875448) | 5yo M | 160lb | OR - | draw 0 | jockey Ben Jones | trainer Dan Horsford (14d 2/5) | headgear - | last run 10 days | form 0-86F1 | MARKET 49.5% | 09:00 median 1.83 | Matchbook 2.00
    DATA: model 25.0% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 6 Jun Worcester Hurdle 16f Good 6/8; 26 Oct Hereford Hurdle 16f Good To Firm F/12; 23 Nov Kempton Hurdle 16f Good 1/3 fig 89
    DATA for: Trainer 40% wins (2/5), last 14 days; Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Mythical Bird (hrs_43730582) | 4yo F | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Hughie Morrison (14d 1/9) | headgear - | last run 37 days | form - | MARKET 45.7% | 09:00 median 2.00 | Matchbook 2.12
    DATA: model 59.1% | style Held up (led 8% of runs) | runs in data 10 | last 3: 18 Sep Newbury Flat 10f Good 5/8; 25 Sep Newmarket Flat 9f Good 4/10; 27 Oct Wolverhampton (AW) Flat 9.5f Standard 5/8 fig 73
    DATA against: First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Assured (hrs_41090861) | 5yo M | 154lb | OR - | draw 0 | jockey Lee Edwards | trainer Tom Gretton (14d 0/7) | headgear h | last run 12 days | form 60 | MARKET 4.8% | 09:00 median 19.00 | Matchbook 22.00
    DATA: model 15.9% | style Held up (led 4% of runs) | runs in data 8 | last 3: 19 Oct Bath Flat 17f Good To Soft 8/11 fig 31; 10 Nov Huntingdon Hurdle 16f Good 6/7 fig 84; 21 Nov Huntingdon Hurdle 16f Good 12/13
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 1:59 Leicester | race_id rac_32306432132 | Hi-Chrome Lift Services Handicap Hurdle Race
Hurdle | Class 4 | 2m4f110y | going Good | Turf | 5 runners | rating band 0-120 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Welsh Charger (hrs_29422449) | 8yo G | 168lb | OR 119 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Alastair Ralph (14d 0/9) | headgear - | last run 53 days | form 6U67-8 | MARKET 31.7% | 09:00 median 2.88 | Matchbook 3.05
    comment: Carrying 168 lb is the one reservation.
    DATA: model 13.2% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 12 Feb Taunton Hurdle 16.5f Heavy 6/7; 18 Apr Ayr Hurdle 16f Heavy 7/8; 11 Oct Chepstow Hurdle 16.1f Good To Soft 8/8
    DATA for: Official rating 119, 8 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -4.0% vs that field (faded); Poor recent finishing positions; Carries 8 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Aimeric (hrs_29801800) | 7yo G | 164lb | OR 115 | draw 0 | jockey William Shanahan(5) | trainer Jennie Candlish (14d 9/26) | headgear - | last run 19 days | form 442118 | MARKET 26.6% | 09:00 median 3.25 | Matchbook 3.80
    comment: Aimeric has two wins in his last six starts, taking the last of them two starts back and the one before three starts back, and he has run over today's trip and arrives fresh off a 19-day break with a yard in form. The main risk is a eighth last time out, plus 164 lb on his back.
    DATA: model 30.5% | style Held up (led 3% of runs) | runs in data 8 | last 3: 14 Sep Sedgefield Hurdle 19.9f Good 1/10; 7 Oct Sedgefield Hurdle 21.2f Good 1/7; 14 Nov Cheltenham Hurdle 24f Good 8/10
    DATA for: Trainer 35% wins (9/26), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -10.8% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- King Jon Oliver (hrs_51091054) | 6yo G | 161lb | OR 112 | draw 0 | jockey Robert Dunne | trainer Olly Murphy (14d 11/46) | headgear b (1st time) | last run 19 days | form 1P4P-P | MARKET 16.3% | 09:00 median 5.50 | Matchbook 6.00
    comment: The big risk is his form, as he has pulled up in his last two outings and carries 161 lb.
    DATA: model 20.5% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 28 Mar Uttoxeter Hurdle 23.3f Good To Soft 4/11; 23 Apr Perth Hurdle 20.2f Good PU/8; 14 Nov Windsor Chase 20f Good PU/5
    DATA for: Trainer 24% wins (11/46), last 14 days; Has won at this trip or further; First-time headgear
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 3 of its last 5 jumps runs
- Snapius (hrs_24758412) | 7yo G | 152lb | OR 103 | draw 0 | jockey Callum Pritchard | trainer James Owen (14d 7/47) | headgear v | last run 11 days | form 414-24 | MARKET 15.1% | 09:00 median 6.00 | Matchbook 6.60
    comment: Snapius was fourth last time out, 11 days ago, and has only one win in his last five starts, a victory four starts back, so he has been hard to fancy for the top spot.
    DATA: model 16.2% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 10 May Ludlow Hurdle 21.2f Good 2/8; 22 May Worcester Hurdle 20f Good 4/7; 22 Nov Lingfield (AW) Flat 16f Standard 7/8 fig 28
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 103, 8 lb below field average; Last-run finishing speed -4.0% vs that field (faded)
- Spot On Soph (hrs_22655857) | 10yo M | 157lb | OR 108 | draw 0 | jockey Rebecca Hitchen(7) | trainer Sam England (14d 6/24) | headgear t | last run 34 days | form 5-1124 | MARKET 10.4% | 09:00 median 8.50 | Matchbook 9.60
    comment: She has run over today's trip, but 157 lb and 34 days off the track are the main risk.
    DATA: model 19.6% | style Held up (led 3% of runs) | runs in data 6 | last 3: 1 Oct Southwell Hurdle 20.4f Good 1/3; 8 Oct Market Rasen Hurdle 23.1f Good 2/8; 30 Oct Wetherby Hurdle 19.5f Good 4/4 fig 96
    DATA for: Trainer 25% wins (6/24), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 12 lb below its current mark (looks high in the weights); Last-run finishing speed -2.0% vs that field (faded); Aged 10, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 2:34 Leicester | race_id rac_32306434069 | Leicester Christmas Meeting 28th December - Book Now Novices' Limited Handicap Hurdle Race
Hurdle | Class 5 | 2m4f110y | going Good | Turf | 7 runners | rating band 0-95 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Burning Embers (hrs_57439242) | 5yo M | 166lb | OR 90 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 30/102) | headgear p | last run 21 days | form 66-624 | MARKET 29.7% | 09:00 median 3.00 | Matchbook 3.25 | CHECK (skip line 2.85)
    comment: Fourth last time out and a second two starts back suggest Burning Embers is heading the right way, and she returns fresh after 21 days with a yard in cracking form (30/102 in the last 14 days). The risk is that she is yet to win in her last five starts, and carrying 166 lb is a big ask.
    DATA: model 24.2% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 6/8; 19 Oct Plumpton Hurdle 25f Good 2/5 fig 86; 12 Nov Market Rasen Hurdle 23f Good To Soft 4/8 fig 88
    DATA for: Official rating 90, 7 lb above field average; Trainer 29% wins (30/102), last 14 days
    DATA against: Carries 6 lb more than average
- Zaraquelle (hrs_44721733) | 4yo F | 165lb | OR 89 | draw 0 | jockey Callum Pritchard | trainer James Owen (14d 7/47) | headgear t | last run 10 days | form 2-2452 | MARKET 22.7% | 09:00 median 4.00 | Matchbook 4.20
    comment: Zaraquelle is in cracking order, second last time out just ten days ago and runner-up in two of her other recent outings, and she has run over today's trip. The main risk is that she is yet to win in her last five starts, with 165 lb to carry.
    DATA: model 10.4% | style Held up (led 4% of runs) | runs in data 7 | last 3: 28 Oct Huntingdon Hurdle 16f Good 4/9 fig 89; 10 Nov Lingfield Hurdle 16f Good 5/9 fig 81; 23 Nov Huntingdon Hurdle 20.5f Good 2/8 fig 87
    DATA for: Official rating 89, 6 lb above field average
    DATA against: Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Viva Vincente (hrs_59059280) | 5yo G | 163lb | OR 87 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/22) | headgear - | last run 29 days | form 6050-8 | MARKET 18.0% | 09:00 median 5.00 | Matchbook 5.40
    comment: The main risk is a yard going cold at 1/22 over the last fortnight.
    DATA: model 11.5% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 11 Feb Hereford Hurdle 16.2f Heavy 5/13; 25 Feb Wincanton Hurdle 15.2f Good To Soft 15/18; 4 Nov Chepstow Hurdle 19.5f Good To Soft 8/16
    DATA against: Last-run finishing speed -4.5% vs that field (faded)
- Charles Morin (hrs_37673370) | 5yo G | 153lb | OR 77 | draw 0 | jockey Shane Fenelon(5) | trainer Barry Murphy (14d 0/6) | headgear b | last run 30 days | form /4-682 | MARKET 14.5% | 09:00 median 6.00 | Matchbook 6.80
    comment: Charles Morin was second last time out after an eighth and a sixth in the two runs before, so he arrives in better heart after 30 days off, and he has run over today's trip.
    DATA: model 21.8% | style Midfield (led 29% of runs) | runs in data 14 | last 3: 13 Oct Wolverhampton Flat 12.2f Standard 5/11; 26 Oct Hereford Hurdle 19.5f Good To Firm 8/12; 3 Nov Sedgefield Hurdle 20f Good 2/11 fig 81
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +4.5% vs that field (finished strongly); Carries 7 lb less than average
    DATA against: Best recent form figure 81, 6 lb below field average; Official rating 77, 6 lb below field average
- Wispit Twob (hrs_58596622) | 4yo F | 163lb | OR 87 | draw 0 | jockey James Best | trainer Martin Keighley (14d 0/6) | headgear p | last run 15 days | form P-P816 | MARKET 9.4% | 09:00 median 9.00 | Matchbook 11.00
    comment: Hard to fancy: Wispit Twob was sixth last time out, and the win came two starts back amid a pair of pulled-up efforts and an eighth in her last five.
    DATA: model 17.3% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 16 Sep Kelso Hurdle 18.1f Good To Firm 8/8; 21 Oct Worcester Hurdle 20f Good To Soft 1/10 fig 83; 18 Nov Ffos Las Hurdle 20f Good To Soft 6/11 fig 79
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 83, 4 lb below field average; Pulled up in 2 of its last 5 jumps runs
- Georgie's Lady (hrs_63357364) | 4yo F | 162lb | OR 86 | draw 0 | jockey Charlie Todd | trainer David Dennis (14d 1/4) | headgear - | last run 19 days | form 9645U7 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 29.00
    comment: Carrying 162 lb is the one reservation.
    DATA: model 11.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 15 Oct Fontwell Hurdle 17.5f Good To Soft 5/6 fig 95; 1 Nov Huntingdon Hurdle 20.5f Good UR/7; 14 Nov Windsor Hurdle 20f Good 7/11 fig 84
    DATA for: Best recent form figure 95, 8 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped)
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Celine Man (hrs_29592892) | 8yo G | 145lb | OR 68 | draw 0 | jockey Ben Poste | trainer J. R. Jenkins (14d 1/9) | headgear tp | wind surgery | last run 36 days | form /P8-7P | MARKET 2.1% | 09:00 median 26.00 | Matchbook 95.00
    comment: Celine Man is hard to fancy, pulled up last time out and again four starts back, with a seventh and an eighth in between, and he is winless in his last four.
    DATA: model 3.4% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 19 Feb Huntingdon Hurdle 15.8f Heavy 8/9; 13 Oct Southwell Hurdle 20.4f Good 7/11; 28 Oct Huntingdon Hurdle 19.5f Good PU/6
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 68, 15 lb below field average; Poor recent finishing positions; Pulled up in 2 of its last 4 jumps runs; Aged 8, older than most of this field

## 3:08 Leicester | race_id rac_32306436006 | Next Meeting @leicesterraces Wednesday 9th December Handicap Hurdle Race
Hurdle | Class 5 | 1m7f113y | going Good | Turf | 5 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Mc'flo is the only habitual front-runner and may be allowed an easy lead.
- Nobody Told Me (hrs_31259193) | 6yo G | 164lb | OR 74 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 30/102) | headgear - | last run 6 days | form 543-11 | MARKET 68.3% | 09:00 median 1.33 | Matchbook 1.40
    comment: Nobody Told Me arrives in cracking nick, having won last time out and again two starts back, and he's back quickly after just six days with a yard firing at 29%. He has run over today's trip, though 164 lb is a hefty burden to carry.
    DATA: model 18.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 26 Mar Chepstow Hurdle 16.1f Good To Soft 3/7; 24 Nov Southwell Hurdle 16f Good 1/14 fig 85; 27 Nov Doncaster Hurdle 16.5f Good 1/9 fig 75
    DATA for: Recent figures 11 lb above its current mark (looks well handicapped); Trainer 29% wins (30/102), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Chambers (hrs_45661714) | 4yo G | 156lb | OR 80 | draw 0 | jockey Harry Kimber | trainer Faye Bramley (14d 0/14) | headgear - | last run 19 days | form 667F | MARKET 14.7% | 09:00 median 5.50 | Matchbook 7.20
    comment: The risk is a fall last time out, following a seventh and two sixths, and he is yet to win in recent starts.
    DATA: model 31.8% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 31 Jul Newcastle Flat 16.3f Standard To Slow 4/9; 29 Oct Southwell (AW) Flat 11f Standard 1/10 fig 63; 14 Nov Uttoxeter Hurdle 16f Good F/12
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Fell or unseated in 1 of its last 4 jumps runs
- Mc'flo (hrs_52021319) | 5yo M | 154lb | OR 78 | draw 0 | jockey Jay Tidball(5) | trainer Anthony Carson (14d 0/1) | headgear - | last run 32 days | form 4P5842 | MARKET 9.6% | 09:00 median 8.50 | Matchbook 11.00
    comment: Mc'flo arrives in her best form, beaten only into second last time out after a month off, and she has run over today's trip before. The risk is that she is yet to win in her last six outings and carries 154 lb off a mark of 78.
    DATA: model 16.8% | style Leader (led 63% of runs) | runs in data 13 | last 3: 5 Sep Stratford Hurdle 22f Good 8/9; 19 Oct Plumpton Hurdle 16f Good 4/6 fig 56; 1 Nov Huntingdon Hurdle 16f Good 2/5 fig 86
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Pace: may get an uncontested lead
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Model Approach (hrs_40646774) | 5yo G | 168lb | OR 92 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/22) | headgear b | last run 203 days | form 763-1P | MARKET 4.4% | 09:00 median 17.00 | Matchbook 30.00
    comment: Model Approach won two starts back and was a third three starts back, form that stands out in this field, and he has run over today's trip before.
    DATA: model 29.5% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 2 Mar Southwell Chase 15.8f Soft 3/3; 5 May Ffos Las Hurdle 15.8f Good 1/12; 14 May Fontwell Chase 17.8f Good PU/8
    DATA for: Official rating 92, 13 lb above field average; Has won at this trip or further
    DATA against: Carries 11 lb more than average; Returns from a 203-day break; Pulled up in 1 of its last 5 jumps runs
- Blazing Gaden (hrs_59430056) | 5yo G | 145lb | OR 69 | draw 0 | jockey Nick Slatter(3) | trainer D. J. Jeffreys (14d 0/4) | headgear - | last run 2 days | form 665-P5 | MARKET 3.0% | 09:00 median 29.00 | Matchbook 36.00
    comment: Winless in his last five, Blazing Gaden has finished fifth last time out, pulled up two starts back, and no better than a fifth three starts back, so he is hard to fancy.
    DATA: model 3.6% | style Held up (led 4% of runs) | runs in data 10 | last 3: 1 Sep Lingfield Flat 6f Standard 4/4; 15 Sep Wolverhampton Flat 6.1f Standard 11/12; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 8/12 fig 28
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 69, 10 lb below field average; Pulled up in 1 of its last 5 jumps runs
