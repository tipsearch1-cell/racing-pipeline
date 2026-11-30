# Card review packet: Ayr, 2026-11-30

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
{"meeting": "ayr", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:00 Ayr | race_id rac_32306035047 | 2027 Ayr Racecourse Memberships Now Available Novices' Handicap Steeple Chase (Go North Forgive 'N Forget Series Qualifier)
Chase | Class 5 | 3m20y | going Soft | Turf | 10 runners | rating band 0-100 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Stay Hopeful (hrs_46483024) | 6yo G | 152lb | OR 83 | draw 0 | jockey Sean Bowen | trainer Cian Collins (14d 2/12) | headgear v | last run 41 days | form 673122 | MARKET 28.4% | 09:00 median 3.00 | Matchbook 3.35 | CHECK (skip line 2.85)
    comment: Still, he's run second twice running, with a win three starts back, and has run over today's trip.
    DATA: model 23.7% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 2 Oct Hexham Chase 24.2f Good 1/7; 18 Oct Sedgefield Chase 21f Good 2/7 fig 80; 20 Oct Hexham Chase 24f Good 2/8 fig 82
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs
- Jet Light (hrs_39431539) | 7yo G | 149lb | OR 80 | draw 0 | jockey Brian Hughes | trainer James Moffatt (14d 0/7) | headgear - | last run 30 days | form 7P/8-5 | MARKET 14.7% | 09:00 median 5.50 | Matchbook 6.80
    comment: Jet Light is winless in his last four, though a fifth last time out, 30 days ago, was his best finish of that run, and he has experience of today's trip and going.
    DATA: model 7.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 13 Apr Hexham Chase 24.2f Good 8/14; 31 Oct Ayr Chase 24f Good To Soft 5/11 fig 78
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 78, 6 lb below field average; Official rating 80, 7 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- The Grey Venture (hrs_50667351) | 6yo G | 168lb | OR 99 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/4) | headgear - | last run 30 days | form 1043-3 | MARKET 12.7% | 09:00 median 7.00 | Matchbook 7.40
    comment: The Grey Venture arrives in solid form, third last time out and again two starts back, with a fourth three starts back and a win five starts back, and he has run over today's trip.
    DATA: model 9.0% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 4 Apr Carlisle Hurdle 19.3f Good 4/10; 20 Apr Kelso Hurdle 18.1f Good 3/9; 31 Oct Ayr Chase 24f Good To Soft 3/11 fig 97
    DATA for: Best recent form figure 97, 13 lb above field average; Official rating 99, 12 lb above field average; Good recent finishing positions
    DATA against: Carries 12 lb more than average
- Monochromix (hrs_32653775) | 8yo G | 162lb | OR 93 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 2/31) | headgear p | last run 12 days | form /54-74 | MARKET 10.8% | 09:00 median 8.00 | Matchbook 8.80
    comment: Monochromix is a fresh and consistent type, a fourth last time out just 12 days ago, and he has run over today's trip and going before.
    DATA: model 10.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 31 Oct Ayr Chase 20.5f Good To Soft 7/10 fig 94; 18 Nov Hexham Chase 20f Good To Soft 4/12 fig 93
    DATA for: Best recent form figure 94, 10 lb above field average; Official rating 93, 6 lb above field average
    DATA against: Carries 6 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Burning It Up (hrs_41052137) | 6yo G | 158lb | OR 89 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 0/13) | headgear p | last run 23 days | form 27-U61 | MARKET 10.3% | 09:00 median 8.00 | Matchbook 9.40
    comment: Won last time out, 23 days ago, and has run over today's trip and going, but he's been patchy otherwise, with a sixth two starts back and an unseated rider before that.
    DATA: model 10.3% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 23 Sep Perth Chase 20.1f Good UR/9; 20 Oct Hexham Chase 24f Good 6/8 fig 82; 7 Nov Kelso Chase 23.5f Good 1/5 fig 87
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Malayalam (hrs_46013793) | 6yo G | 158lb | OR 89 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/31) | headgear p (1st time) | last run 37 days | form /785-3 | MARKET 10.0% | 09:00 median 8.50 | Matchbook 9.40
    comment: Malayalam showed signs of revival with a third last time out, after a fifth, an eighth and a seventh in his earlier runs, but he is winless in his last four and returns after 37 days off.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 10 Feb Ayr Hurdle 20.5f Soft 8/9; 7 Mar Ayr Hurdle 20.5f Soft 5/7; 24 Oct Kelso Chase 23.5f Good 3/5
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -5.5% vs that field (faded)
- Midnight Moonshine (hrs_40096098) | 7yo G | 164lb | OR 95 | draw 0 | jockey Ben Smith(7) | trainer R. Mike Smith (14d 0/3) | headgear p | last run 30 days | form 05657U | MARKET 4.7% | 09:00 median 19.00 | Matchbook 21.00
    comment: The main risk is that he unseated last time out and carries a hefty 164 lb.
    DATA: model 10.4% | style Held up (led 3% of runs) | runs in data 9 | last 3: 7 Sep Perth Hurdle 23.9f Good 5/8; 24 Sep Perth Chase 23.8f Good 7/9; 31 Oct Ayr Chase 24f Good To Soft UR/11
    DATA for: Official rating 95, 8 lb above field average
    DATA against: Carries 8 lb more than average; Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Jo Arengeot Bey Aa (hrs_34652324) | 7yo G | 147lb | OR 78 | draw 0 | jockey Jack Power(5) | trainer Leonard Kerr (14d 0/2) | headgear tp | last run 30 days | form P233P6 | MARKET 4.1% | 09:00 median 19.00 | Matchbook 26.00
    comment: Winless in his last six, with a sixth last time out and a pulled up two starts back, he is hard to fancy; a third three starts back and a second five starts back offer some hope, and he has run over today's trip.
    DATA: model 13.1% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 28 Aug Sedgefield Chase 26.3f Good 3/7; 10 Sep Worcester Chase 23f Good 3/6; 4 Oct Uttoxeter Chase 24f Good PU/7
    DATA for: Has won at this trip or further; Carries 9 lb less than average
    DATA against: Official rating 78, 9 lb below field average; Race comments mention jumping mistakes in 5 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Reliance Kid (hrs_35123501) | 7yo G | 142lb | OR 70 | draw 0 | jockey Peter Kavanagh | trainer Andrew Wilson (14d 0/0) | headgear - | last run 21 days | form 0P9-55 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 46.00
    comment: Reliance Kid is winless in his last five, with a fifth last time out and another fifth two starts back, but a ninth and a pulled up before that make him hard to fancy.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 13 Apr Hexham Chase 24.2f Good 9/14; 19 May Hexham Chase 20.1f Good 5/6; 9 Nov Carlisle Hurdle 19.5f Good To Soft 5/10 fig 66
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 66, 18 lb below field average; Official rating 70, 17 lb below field average; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Wherearethejudges (hrs_51618595) | 6yo G | 164lb | OR 95 | draw 0 | jockey Callum Bewley | trainer Daragh Bourke (14d 0/3) | headgear p (1st time) | last run 68 days | form /58P-P | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    comment: Wherearethejudges has been pulled up in his last two starts, but a fifth and an eighth before that and a 68-day break give him a chance to bounce back, and he has run on today's going before. Carrying 164 lb off 95, the big weight is the main risk.
    DATA: model 4.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 2 Jan Ayr Hurdle 20.5f Soft 8/11; 16 Feb Carlisle Hurdle 19.3f Good To Soft PU/10; 23 Sep Perth Chase 20.1f Good PU/9
    DATA for: Official rating 95, 8 lb above field average; First-time headgear
    DATA against: Poor recent finishing positions; Carries 8 lb more than average; Pulled up in 2 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 12:30 Ayr | race_id rac_32306494116 | Racing To School Celebrates 25 Years Novices' Hurdle Race (Go North Night Nurse Series Qualifier) (Div I) (GBB Race)
Hurdle | Class 4 | 2m | going Soft | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Lone leader - Tyson Fury is the only habitual front-runner and may be allowed an easy lead.
- Brecharnon (hrs_50842057) | 5yo G | 154lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 31/121) | headgear - | last run 32 days | form 1/4-2 | MARKET 49.6% | 09:00 median 1.73 | Matchbook 1.78
    DATA: model 12.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 18 Feb Southwell NH Flat 15.8f Soft 4/11; 29 Oct Stratford Hurdle 16.5f Good To Soft 2/10 fig 119
    DATA for: Best recent form figure 119, 6 lb above field average; Trainer 26% wins (31/121), last 14 days; Last-run finishing speed +6.9% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Pride Hill (hrs_59742109) | 5yo G | 154lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/49) | headgear - | last run 29 days | form 4-3 | MARKET 22.1% | 09:00 median 3.25 | Matchbook 4.60
    DATA: model 10.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 8 Mar Warwick NH Flat 16f Good To Soft 4/10; 1 Nov Worcester Hurdle 16f Good To Soft 3/16 fig 112
    DATA for: Trainer 22% wins (11/49), last 14 days; Last-run finishing speed +4.7% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Majordomo (hrs_58686817) | 4yo G | 154lb | OR 113 | draw 0 | jockey Jack Power(5) | trainer Lucinda Russell & Michael Scudamore (14d 2/31) | headgear - | last run 30 days | form 11-4 | MARKET 16.0% | 09:00 median 4.50 | Matchbook 6.60
    DATA: model 19.8% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 8 Mar Carlisle Hurdle 17f Good To Soft 1/4; 31 Oct Ayr Hurdle 16f Good To Soft 4/8 fig 111
    DATA for: Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Tyson Fury (hrs_19207909) | 9yo G | 161lb | OR 120 | draw 0 | jockey Erin Dunseath(7) | trainer Noel C. Kelly (14d 0/5) | headgear - | last run 21 days | form 223241 | MARKET 8.0% | 09:00 median 8.50 | Matchbook 13.50
    DATA: model 37.9% | style Leader (led 38% of runs) | runs in data 16 | last 3: 23 Sep Listowel Hurdle 16f Good 4/16; 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 1/13 fig 56; 9 Nov Carlisle Hurdle 17f Good To Soft 1/14 fig 108
    DATA for: Official rating 120, 11 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Best recent form figure 108, 4 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Aged 9, older than most of this field
- Abbey Farmer (hrs_17395518742) | 5yo G | 154lb | OR - | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/14) | headgear - | last run 13 days | form 8 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 190.00
    DATA: model 2.3% | style Unknown | runs in data 1 | last 3: 17 Nov Carlisle Hurdle 17f Soft 8/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lonely Dancer (hrs_17396217552) | 8yo M | 147lb | OR - | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/4) | headgear - | last run 589 days | form 3P311/ | MARKET 1.1% | 09:00 median 56.00 | Matchbook 150.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 589-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Veer (hrs_36036763) | 5yo G | 154lb | OR 94 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 1/11) | headgear t | last run 534 days | form 433- | MARKET 1.0% | 09:00 median 56.00 | Matchbook 220.00
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Official rating 94, 15 lb below field average; Returns from a 534-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Effortless (hrs_61684623) | 4yo G | 154lb | OR - | draw 0 | jockey Ben Smith(5) | trainer R. Mike Smith (14d 0/3) | headgear - | last run 19 days | form 38-8 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 390.00
    DATA: model 3.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Apr Perth NH Flat 16.2f Good 8/11; 11 Nov Ayr Hurdle 16f Good 8/10
    DATA against: Last-run finishing speed -2.9% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Bondi Road (hrs_17393781104) | 5yo G | 154lb | OR - | draw 0 | jockey Callum Bewley | trainer Jean McGregor (14d 0/1) | headgear - | last run 19 days | form /7P-P0 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 1000.00
    DATA: model 0.8% | style Held up (led 8% of runs) | runs in data 2 | last 3: 15 Oct Perth Hurdle 20f Soft PU/8; 11 Nov Ayr Hurdle 16f Good 10/10
    DATA against: Last-run finishing speed -6.2% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Hackley Bay (hrs_63971124) | 4yo G | 154lb | OR - | draw 0 | jockey Ryan Mania | trainer R. Mike Smith (14d 0/3) | headgear - | last run 200 days | form 0-0 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 990.00
    DATA: model 1.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Apr Perth NH Flat 16.2f Good 10/11; 14 May Perth Hurdle 16.2f Good To Soft 10/13
    DATA against: Returns from a 200-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 1:00 Ayr | race_id rac_32306036984 | Racing To School Celebrates 25 Years Novices' Hurdle Race (Go North Night Nurse Series Qualifier) (Div II) (GBB Race)
Hurdle | Class 4 | 2m | going Soft | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- A Sight To Sea (hrs_52495674) | 5yo G | 161lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 31/121) | headgear - | last run 26 days | form 1-1 | MARKET 56.7% | 09:00 median 1.50 | Matchbook 1.57
    DATA: model 51.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 16f Good To Soft 1/12 fig 113
    DATA for: Best recent form figure 113, 22 lb above field average; Trainer 26% wins (31/121), last 14 days; Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Seanchai (hrs_17396176875) | 4yo G | 154lb | OR - | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 2/11) | headgear - | last run 275 days | form 1- | MARKET 24.9% | 09:00 median 3.00 | Matchbook 3.95
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 275-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Camden Bard (hrs_17396216509) | 6yo G | 154lb | OR - | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/31) | headgear - | last run 632 days | form 4371/ | MARKET 8.0% | 09:00 median 8.50 | Matchbook 14.00
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 632-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Cool Off (hrs_17395261121) | 4yo G | 154lb | OR - | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 1/11) | headgear - | last run 19 days | form 524 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 55.00
    DATA: model 5.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Nov Ayr Hurdle 16f Good 4/10 fig 96
    DATA for: Best recent form figure 96, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Jackson Court (hrs_17394127380) | 5yo G | 154lb | OR - | draw 0 | jockey Brian Hughes | trainer N. W. Alexander (14d 0/13) | headgear - | last run 30 days | form 351-U | MARKET 2.2% | 09:00 median 26.00 | Matchbook 75.00
    DATA: model 6.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 31 Oct Ayr Hurdle 16f Good To Soft UR/8
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Step Inside Love (hrs_17396218595) | 5yo G | 154lb | OR - | draw 0 | jockey Ryan Mania | trainer Sandy Thomson (14d 1/5) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 29.00 | Matchbook 70.00
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Dotinthedistance (hrs_48353375) | 6yo M | 147lb | OR - | draw 0 | jockey Patrick Wadge | trainer Jackie Stephen (14d 0/1) | headgear - | last run 704 days | form 3/ | MARKET 1.1% | 09:00 median 46.00 | Matchbook 210.00
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 704-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Vienna Blue (hrs_17395175595) | 5yo M | 147lb | OR - | draw 0 | jockey Nathan Moscrop | trainer Daniel Bourne (14d 0/0) | headgear t | last run 19 days | form RP55-6 | MARKET 0.9% | 09:00 median 51.00 | Matchbook 340.00
    DATA: model 3.0% | style Unknown | runs in data 1 | last 3: 11 Nov Ayr NH Flat 16f Good 6/6 fig 63
    DATA against: Best recent form figure 63, 28 lb below field average; Last-run finishing speed -8.1% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Saint Cunning (hrs_64590680) | 5yo G | 154lb | OR - | draw 0 | jockey Ben Smith(7) | trainer R. Mike Smith (14d 0/3) | headgear - | last run 19 days | form 556 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 2.7% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 14 May Perth NH Flat 16.2f Good To Soft 5/8; 7 Jun Perth Hurdle 20.2f Good 5/7; 11 Nov Ayr Hurdle 16f Good 6/10
- Laser des Mottes (hrs_17393562074) | 5yo G | 154lb | OR - | draw 0 | jockey Craig Nichol | trainer Stuart Coltherd (14d 0/4) | headgear - | last run 29 days | form 46 | MARKET 0.8% | 09:00 median 69.00 | Matchbook 220.00
    DATA: model 4.6% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 10 Oct Hexham NH Flat 16.2f Good 4/6; 1 Nov Carlisle NH Flat 17f Good To Soft 6/7 fig 91
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data

## 1:30 Ayr | race_id rac_32306038921 | Racing To School Celebrates 25 Years Handicap Hurdle Race (Go North Brindisi Breeze Series Qualifier)
Hurdle | Class 5 | 3m70y | going Soft | Turf | 15 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (Guernesey, Junior des Mottes). A fair, even gallop is most likely.
- Le Grand Vert (hrs_19866749) | 10yo G | 155lb | OR 82 | draw 0 | jockey Mr Oran McGill(5) | trainer Noel C. Kelly (14d 0/5) | headgear tv | last run 31 days | form P684P9 | MARKET 16.5% | 09:00 median 4.33 | Matchbook 5.80 | CHECK (skip line 4.11)
    comment: The main risk is a poor recent record, with a pulled up two starts back and 155 lb to carry.
    DATA: model 6.2% | style Held up (led 3% of runs) | runs in data 13 | last 3: 7 Sep Perth Hurdle 23.9f Good 4/8; 26 Sep Listowel Chase 23.8f Good PU/14; 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 9/20 fig 76
    DATA for: Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Mickthesoldier (hrs_33975179) | 8yo G | 156lb | OR 83 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/17) | headgear - | last run 41 days | form P-7347 | MARKET 10.4% | 09:00 median 7.50 | Matchbook 8.60
    comment: Mickthesoldier is hard to fancy, beaten into seventh last time out and winless in his last five, with a pulled up five starts back hardly helping. A third three starts back is the best of it, and he returns after 41 days off, though 156 lb is a stiff burden off 83.
    DATA: model 4.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 9 May Hexham Hurdle 16.2f Good To Soft 3/6; 25 May Cartmel Hurdle 22.1f Good 4/10; 20 Oct Hexham Hurdle 20f Good 7/9 fig 75
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights)
- Half Track (hrs_23433627) | 10yo G | 161lb | OR 88 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 0/13) | headgear - | last run 39 days | form 8U5P-3 | MARKET 10.1% | 09:00 median 8.00 | Matchbook 8.80
    comment: Half Track bounced back with a third last time out after a pulled up and a fifth in the previous runs, and he has run over today's trip and going, but he is winless in his last five and must carry 161 lb off 88 after 39 days off.
    DATA: model 6.3% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 27 Jan Newcastle Hurdle 23.7f Soft PU/9; 22 Oct Carlisle Hurdle 20f Good 3/13 fig 88
    DATA for: Best recent form figure 88, 11 lb above field average
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Coylton King (hrs_48644561) | 6yo G | 164lb | OR 91 | draw 0 | jockey Ryan Mania | trainer Ian Duncan (14d 0/0) | headgear - | last run 222 days | form F6U29- | MARKET 9.3% | 09:00 median 8.50 | Matchbook 9.80
    comment: The main risk is a 222-day absence after a ninth last time out.
    DATA: model 9.9% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 10 Feb Ayr Hurdle 24.3f Soft UR/9; 7 Mar Ayr Hurdle 24.3f Soft 2/6; 22 Apr Perth Hurdle 23.9f Good 9/10
    DATA for: Official rating 91, 7 lb above field average
    DATA against: Last-run finishing speed -8.4% vs that field (faded); Carries 6 lb more than average; Returns from a 222-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 2 of its last 5 jumps runs
- Bollin Matilda (hrs_33260346) | 8yo M | 168lb | OR 95 | draw 0 | jockey Murray Dodd(5) | trainer Donald Whillans (14d 0/4) | headgear - | last run 30 days | form 2212-0 | MARKET 8.3% | 09:00 median 8.50 | Matchbook 12.00
    comment: Bollin Matilda arrives off an unplaced effort last time out, but she was second two starts back, a winner three starts back and second again four and five starts back, and she has run over today's trip and going before.
    DATA: model 15.9% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 20 Mar Musselburgh Hurdle 23.8f Good To Soft 1/13; 22 Apr Perth Hurdle 23.9f Good 2/10; 31 Oct Ayr Hurdle 24.5f Good To Soft 11/12
    DATA for: Official rating 95, 11 lb above field average; Good recent finishing positions
    DATA against: Carries 10 lb more than average
- Junior des Mottes (hrs_34457038) | 7yo G | 159lb | OR 86 | draw 0 | jockey Derek Fox | trainer Leonard Kerr (14d 0/2) | headgear p | last run 13 days | form 132-3P | MARKET 6.3% | 09:00 median 11.00 | Matchbook 15.50
    comment: On the plus side, he was third two starts back, second three starts back, and has run over today's trip and going.
    DATA: model 4.9% | style Leader (led 43% of runs) | runs in data 7 | last 3: 14 Mar Fontwell Hurdle 21.7f Soft 2/5; 31 Oct Ayr Hurdle 24.5f Good To Soft 3/12 fig 85; 17 Nov Carlisle Hurdle 24.5f Soft PU/11
    DATA for: Best recent form figure 85, 8 lb above field average; Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Maura Jeanne (hrs_24277225) | 9yo M | 163lb | OR 90 | draw 0 | jockey Callum Bewley | trainer Ian Duncan (14d 0/0) | headgear tp | last run 30 days | form 526-59 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 16.00
    comment: Maura Jeanne is winless in her last five, with a ninth last time out following a fifth and a sixth, though a second four starts back shows some ability. She has run over today's trip and going and returns after 30 days, but 163 lb is a hefty burden.
    DATA: model 8.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 22 Apr Perth Hurdle 23.9f Good 6/10; 13 May Perth Hurdle 26.6f Good To Soft 5/11; 31 Oct Ayr Hurdle 24.5f Good To Soft 9/12
    DATA for: Official rating 90, 6 lb above field average
    DATA against: Carries 5 lb more than average
- Lewa House (hrs_23558521) | 10yo G | 142lb | OR 69 | draw 0 | jockey Sean Quinlan | trainer Catch Bissett (14d 0/1) | headgear tv | last run 12 days | form 06P-84 | MARKET 5.9% | 09:00 median 12.00 | Matchbook 17.00
    DATA: model 4.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 25 Mar Hexham Chase 24.2f Soft PU/10; 31 Oct Ayr Chase 24f Good To Soft 8/11; 18 Nov Hexham Hurdle 20f Good To Soft 4/10 fig 65
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 65, 12 lb below field average; Official rating 69, 15 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Jet Noir (hrs_61012644) | 5yo G | 155lb | OR 82 | draw 0 | jockey Patrick Wadge | trainer Jackie Stephen (14d 0/1) | headgear - | last run 24 days | form 97-659 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 17.00
    comment: Jet Noir is hard to fancy, winless in his last five and beaten into ninth last time out, with a fifth two starts back his best finish in that run. He's only 24 days since his last outing and runs off an official mark of 82, but carrying 155 lb leaves plenty to prove.
    DATA: model 3.9% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 2 May Hexham Hurdle 16.2f Good 6/9; 15 Oct Perth Hurdle 20f Soft 5/8; 6 Nov Hexham Hurdle 23.5f Good 9/10 fig 77
    DATA against: Race comments mention jumping mistakes in 3 of its last 4 runs
- Raceview Road (hrs_34166573) | 8yo G | 159lb | OR 86 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/4) | headgear - | last run 13 days | form 647P-P | MARKET 5.3% | 09:00 median 15.00 | Matchbook 17.50
    DATA: model 7.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 3 Feb Carlisle Chase 24.5f Good To Soft 7/14; 2 Apr Kelso Chase 23.4f Good PU/8; 17 Nov Carlisle Hurdle 24.5f Soft PU/11
    DATA against: Poor recent finishing positions; Pulled up in 2 of its last 4 jumps runs
- Secret Secret (hrs_18504409) | 10yo G | 165lb | OR 92 | draw 0 | jockey Brian Hughes | trainer James Moffatt (14d 0/7) | headgear p | last run 30 days | form 535368 | MARKET 5.3% | 09:00 median 13.00 | Matchbook 19.50
    comment: Secret Secret is winless in his last six, with an eighth last time out following a sixth two starts back, though a third three starts back shows he can still go close. He has run over today's trip and going, but 165 lb and a 30-day break leave plenty to prove.
    DATA: model 7.4% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 31 Aug Cartmel Hurdle 22.1f Good To Soft 3/8; 24 Sep Perth Hurdle 23.9f Good 6/9; 31 Oct Ayr Hurdle 24.5f Good To Soft 8/12 fig 86
    DATA for: Best recent form figure 86, 9 lb above field average; Official rating 92, 8 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 7 lb more than average
- Cuillin Ridge (hrs_47773803) | 6yo G | 165lb | OR 92 | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 1/12) | headgear b (1st time) | last run 44 days | form 421-5P | MARKET 4.2% | 09:00 median 15.00 | Matchbook 26.00
    comment: Cuillin Ridge won three starts back and was second the run before, but he was pulled up last time out and was only fifth two starts ago, so the form has tailed off. He has run over today's trip and going, yet 165 lb off 92 and a 44-day break leave questions.
    DATA: model 9.0% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 1 Mar Huntingdon Hurdle 25f Good To Soft 1/7; 6 Jun Hexham Hurdle 20.1f Good 5/10; 17 Oct Market Rasen Hurdle 23f Good PU/8
    DATA for: Official rating 92, 8 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Carries 7 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Guernesey (hrs_20979392) | 10yo G | 167lb | OR 94 | draw 0 | jockey Joshua Thompson(5) | trainer Jackie Stephen (14d 0/1) | headgear p | last run 240 days | form 22454- | MARKET 3.8% | 09:00 median 17.00 | Matchbook 29.00
    DATA: model 7.8% | style Leader (led 54% of runs) | runs in data 3 | last 3: 30 Jan Catterick Hurdle 25.3f Soft 4/8; 19 Feb Sedgefield Hurdle 27f Soft 5/7; 4 Apr Carlisle Hurdle 25f Good 4/10
    DATA for: Official rating 94, 10 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 240-day break
- Strathcatcha (hrs_52641449) | 6yo M | 144lb | OR 71 | draw 0 | jockey Danny McMenamin | trainer Gary Rutherford (14d 0/3) | headgear - | last run 17 days | form 7PP2-4 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 60.00
    comment: Winless in her last five, Strathcatcha is hard to fancy, with two pulled-up efforts and a seventh in that run, though a fourth last time out and a second two starts back show some revival.
    DATA: model 1.9% | style Held up (led 4% of runs) | runs in data 5 | last 3: 25 Mar Hexham Hurdle 20.1f Soft PU/13; 11 Apr Newcastle Hurdle 23.7f Good 2/4; 13 Nov Sedgefield Hurdle 21f Good 4/4 fig 62
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 62, 15 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 71, 13 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Pulled up in 2 of its last 5 jumps runs
- Bray Dale (hrs_28825083) | 9yo G | 142lb | OR 66 | draw 0 | jockey Dominic Hislop(7) | trainer Catch Bissett (14d 0/1) | headgear p | last run 19 days | form 8P-500 | MARKET 1.0% | 09:00 median 51.00 | Matchbook 160.00
    comment: Winless in his last five, Bray Dale was unplaced last time out and only a fifth three starts back stands out, though he is fresh enough after 19 days and has run on today's going.
    DATA: model 1.9% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 2 May Hexham Hurdle 16.2f Good 5/6; 31 Oct Ayr Hurdle 24.5f Good To Soft 10/12; 11 Nov Ayr Hurdle 19.5f Good 10/10
    DATA for: Carries 16 lb less than average
    DATA against: Official rating 66, 18 lb below field average; Last-run finishing speed -7.7% vs that field (faded); Pulled up in 1 of its last 5 jumps runs

## 2:00 Ayr | race_id rac_32306040858 | Nairns's Oatcakes Handicap Steeple Chase (Go North One Man Series Qualifier) (GBB Race)
Chase | Class 4 | 2m110y | going Soft | Turf | 6 runners | rating band 0-120 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (From The Clouds, Netywell, Platin Moon). A contested lead should set things up for horses coming from behind.
- Minella Marathon (hrs_51341388) | 5yo G | 168lb | OR 118 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 31/121) | headgear - | wind surgery | last run 46 days | form /176-2 | MARKET 45.9% | 09:00 median 2.00 | Matchbook 2.08
    comment: Minella Marathon was runner-up last time out, but a sixth and a seventh in the two runs before that, plus 46 days off, make him hard to fancy under 168 lb, and he is rated below his official mark of 118. He has run on today's going and his trainer is in form, which is some encouragement.
    DATA: model 20.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 17 Jan Ascot Hurdle 21.7f Soft 6/8; 15 Oct Perth Chase 20f Soft 2/8 fig 116
    DATA for: Best recent form figure 116, 8 lb above field average; Trainer 26% wins (31/121), last 14 days; Pace: a contested lead should suit its hold-up style
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Platin Moon (hrs_48323296) | 5yo G | 153lb | OR 103 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 0/13) | headgear - | last run 30 days | form 131P-3 | MARKET 16.0% | 09:00 median 5.50 | Matchbook 6.20
    comment: Platin Moon was third last time out, but he pulled up two starts back and has been off 30 days, while carrying 153 lb.
    DATA: model 16.0% | style Leader (led 63% of runs) | runs in data 5 | last 3: 6 Mar Ayr Hurdle 16f Soft 1/7; 23 Apr Perth Hurdle 20.2f Good PU/8; 31 Oct Ayr Chase 16.5f Good To Soft 3/5 fig 100
    DATA for: Has won at this trip or further; Carries 10 lb less than average
    DATA against: Best recent form figure 100, 8 lb below field average; Official rating 103, 10 lb below field average; Trainer 0 wins from 13 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Great Pepper (hrs_32568620) | 8yo G | 162lb | OR 112 | draw 0 | jockey Brian Hughes | trainer James Moffatt (14d 0/7) | headgear p | last run 30 days | form 62P5-6 | MARKET 14.3% | 09:00 median 6.00 | Matchbook 7.20
    comment: Great Pepper has run over today's trip and on this going, and a month's break since a sixth last time out leaves him fresh, with a second four starts back the best of his recent efforts.
    DATA: model 12.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 22 Mar Carlisle Chase 15.9f Good To Soft PU/12; 22 Apr Perth Chase 20.1f Good 5/7; 31 Oct Ayr Chase 20.5f Good To Soft 6/10 fig 111
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Netywell (hrs_24028746) | 9yo G | 164lb | OR 114 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 2/31) | headgear - | last run 268 days | form 8F843- | MARKET 9.2% | 09:00 median 9.00 | Matchbook 11.50
    comment: The one concern is a 268-day layoff, plus 164 lb on his back.
    DATA: model 24.3% | style Leader (led 38% of runs) | runs in data 2 | last 3: 29 Jan Ayr Chase 16.5f Soft 4/11; 7 Mar Ayr Chase 16.5f Soft 3/5
    DATA against: Returns from a 268-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- From The Clouds (hrs_28903798) | 9yo G | 166lb | OR 116 | draw 0 | jockey Jack Power(5) | trainer Lucinda Russell & Michael Scudamore (14d 2/31) | headgear t | wind surgery | last run 37 days | form /246-3 | MARKET 7.7% | 09:00 median 11.00 | Matchbook 13.00
    comment: The main risk is that he is yet to win in his last four starts, and 37 days off the track.
    DATA: model 14.3% | style Leader (led 54% of runs) | runs in data 3 | last 3: 13 Jan Ayr Chase 16.5f Heavy 4/5; 10 Feb Ayr Chase 16.5f Soft 6/6; 24 Oct Kelso Chase 17f Good 3/4 fig 106
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Pace: likely to be taken on for the lead
- Cossack Chach (hrs_28014091) | 6yo G | 166lb | OR 116 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/31) | headgear tp | last run 23 days | form /P-346 | MARKET 7.0% | 09:00 median 13.00 | Matchbook 14.50
    comment: Cossack Chach arrives fresh enough after 23 days, having improved from a pulled up four starts back to a third, then a fourth, and he has run over today's trip and going before.
    DATA: model 13.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 21 Jun Hexham Chase 15.6f Good 3/7; 15 Oct Perth Chase 20f Soft 4/7 fig 109; 7 Nov Aintree Chase 16f Good To Soft 6/10 fig 106
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)

## 2:30 Ayr | race_id rac_32306042795 | Festive Dining At Western House Hotel Handicap Hurdle Race
Hurdle | Class 5 | 2m3f110y | going Soft | Turf | 15 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Jonquilla is the only habitual front-runner and may be allowed an easy lead.
- Westin Pimpernel (hrs_61911556) | 4yo F | 158lb | OR 90 | draw 0 | jockey Sean Bowen | trainer Gordon Elliott (14d 10/82) | headgear - | last run 21 days | form 00-P51 | MARKET 19.0% | 09:00 median 3.75 | Matchbook 5.20 | CHECK (skip line 3.56)
    comment: Westin Pimpernel won last time out, but that came after a fifth, a pulled up and two unplaced efforts, and she carries 158 lb off an official mark of 90.
    DATA: model 8.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 31 May Kilbeggan Hurdle 19.1f Good To Yielding PU/14; 13 Oct Punchestown Hurdle 20f Good 5/15; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 1/22 fig 81
    DATA for: Last-run finishing speed +3.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Best recent form figure 81, 7 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 5 jumps runs
- The Jeweller's Pet (hrs_35243264) | 7yo G | 165lb | OR 96 | draw 0 | jockey Ryan Mania | trainer Ian Duncan (14d 0/0) | headgear v (1st time) | last run 19 days | form 432-84 | MARKET 15.7% | 09:00 median 5.00 | Matchbook 5.80
    comment: Fourth last time out and a second three starts back show The Jeweller's Pet is competitive, and he's fresh enough after 19 days, having run over today's trip and going.
    DATA: model 6.9% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 23 Feb Ayr Hurdle 20.5f Soft 2/11; 20 Oct Hexham Hurdle 20f Good 8/9 fig 90; 11 Nov Ayr Hurdle 20.5f Good 4/9 fig 92
    DATA for: Official rating 96, 5 lb above field average; First-time headgear
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Karma de Cotte (hrs_40920418) | 6yo G | 168lb | OR 99 | draw 0 | jockey Brian Hughes | trainer Jackie Stephen (14d 0/1) | headgear t | last run 21 days | form 3449-6 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 12.00
    comment: Karma de Cotte is winless in his last five, though a third five starts back and a pair of fourths show he is consistent, and he returns fresh after 21 days having run over today's trip. Carrying 168 lb off 99 is a hefty task, and a sixth last time out suggests he is a midfield type.
    DATA: model 7.8% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 21 Feb Newcastle Hurdle 16.9f Good To Soft 4/12; 22 Mar Carlisle Hurdle 19.3f Good To Soft 9/10; 9 Nov Carlisle Hurdle 19.5f Good To Soft 6/10 fig 98
    DATA for: Best recent form figure 98, 10 lb above field average; Official rating 99, 8 lb above field average
    DATA against: Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Heritier (hrs_27068048) | 9yo G | 148lb | OR 79 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 1/11) | headgear tp | last run 21 days | form 8476-6 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 11.50
    comment: Heritier has finished sixth in each of his last two outings and is yet to score in his last five starts, with a fourth four starts back his best recent effort.
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 4 | last 3: 22 Mar Carlisle Hurdle 17f Good To Soft 7/11; 4 Apr Carlisle Hurdle 19.3f Good 6/7; 9 Nov Carlisle Hurdle 17f Good To Soft 6/14 fig 72
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 72, 16 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 79, 12 lb below field average; Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 4 runs
- Galahad Threepwood (hrs_21343007) | 9yo G | 162lb | OR 93 | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 1/11) | headgear p | last run 26 days | form 366/3- | MARKET 7.5% | 09:00 median 11.00 | Matchbook 12.00
    comment: Third last time out and a third four starts back, Galahad Threepwood is fresh enough after 26 days and has run over today's trip and going before.
    DATA: model 11.1% | style Held up (led 3% of runs) | runs in data 7 | last 3: 22 Sep Southwell Flat 16.5f Standard 2/9; 12 Oct Musselburgh Flat 16f Good To Soft 2/8; 4 Nov Musselburgh Flat 16f Soft 2/11 fig 51
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data
- So Many Roads (hrs_28248696) | 9yo G | 164lb | OR 95 | draw 0 | jockey Jamie Hamilton | trainer Donald Whillans (14d 0/4) | headgear - | last run 250 days | form 73154- | MARKET 7.4% | 09:00 median 11.00 | Matchbook 12.50
    comment: Fourth last time out, with a win three starts back, gives So Many Roads some solid recent form, and he has run over today's trip and going before. A 250-day absence and 164 lb on his back temper the appeal, though.
    DATA: model 14.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Jan Ayr Hurdle 20.5f Soft 1/19; 10 Feb Ayr Hurdle 20.5f Soft 5/9; 25 Mar Hexham Hurdle 20.1f Soft 4/14
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 250-day break
- Big Jon (hrs_58596692) | 6yo G | 146lb | OR 77 | draw 0 | jockey Danny McMenamin | trainer Rebecca Menzies (14d 0/23) | headgear h | last run 267 days | form 67007- | MARKET 5.9% | 09:00 median 13.00 | Matchbook 16.00
    comment: Big Jon is winless in his last five, with a seventh last time out and nothing better than a sixth five starts back, and he returns after 267 days off with a yard 0/23 lately.
    DATA: model 1.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 15 Jan Newcastle Hurdle 16.9f Good To Soft 11/12; 13 Feb Kelso Hurdle 16.2f Heavy 10/11; 8 Mar Carlisle Hurdle 17f Good To Soft 7/10
    DATA for: Carries 14 lb less than average
    DATA against: Official rating 77, 14 lb below field average; Trainer 0 wins from 23 runs, last 14 days; Last-run finishing speed -2.5% vs that field (faded); Poor recent finishing positions; Returns from a 267-day break
- Largy Meadow (hrs_55061580) | 6yo G | 164lb | OR 95 | draw 0 | jockey Ben Smith(7) | trainer R. Mike Smith (14d 0/3) | headgear t | last run 19 days | form 2P-296 | MARKET 5.7% | 09:00 median 12.00 | Matchbook 18.50
    comment: Largy Meadow is winless in his last five, though a second three starts back and another five starts back show he can get involved, and he has run over today's trip and going. A sixth last time out after a ninth leaves him a touch patchy, and 164 lb is a big weight to carry.
    DATA: model 8.4% | style Held up (led 5% of runs) | runs in data 9 | last 3: 14 May Perth Hurdle 20.2f Good To Soft 2/6; 7 Jun Perth Hurdle 16.2f Good 9/12; 11 Nov Ayr Hurdle 19.5f Good 6/10 fig 90
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Kinbara Firstdraft (hrs_34373773) | 7yo G | 164lb | OR 95 | draw 0 | jockey Derek Fox | trainer Leonard Kerr (14d 0/2) | headgear tp | last run 12 days | form 52P525 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 21.00
    comment: Fit after just 12 days, Kinbara Firstdraft has run over today's trip and going before and was second two starts back, but he's yet to win in his last six and was only fifth last time out.
    DATA: model 4.7% | style Held up (led 3% of runs) | runs in data 15 | last 3: 5 Nov Newcastle Chase 20f Good 5/9 fig 82; 11 Nov Ayr Hurdle 19.5f Good 2/10 fig 97; 18 Nov Hexham Chase 20f Good To Soft 5/12 fig 81
    DATA for: Best recent form figure 97, 9 lb above field average
    DATA against: Pulled up in 1 of its last 5 jumps runs
- El Jefe (hrs_19768658) | 9yo G | 168lb | OR 99 | draw 0 | jockey Conor Rabbitt(3) | trainer Andrew Hamilton (14d 0/0) | headgear t | last run 68 days | form 3464-P | MARKET 4.4% | 09:00 median 18.75 | Matchbook 21.00
    comment: The risk is a pulled-up effort last time out and a 68-day absence.
    DATA: model 6.8% | style Held up (led 3% of runs) | runs in data 6 | last 3: 23 Feb Ayr Hurdle 20.5f Soft 6/11; 7 Mar Ayr Hurdle 16f Soft 4/7; 23 Sep Perth Hurdle 16.2f Good PU/10
    DATA for: Official rating 99, 8 lb above field average
    DATA against: Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Velvet Vulcan (hrs_31070067) | 7yo G | 151lb | OR 82 | draw 0 | jockey Nathan Moscrop | trainer R. Mike Smith (14d 0/3) | headgear ht | last run 201 days | form 2466-3 | MARKET 4.0% | 09:00 median 15.00 | Matchbook 36.00
    comment: Without a win in his last five starts and absent for 201 days, Velvet Vulcan is hard to fancy, though a third last time out and a second five starts back show some ability.
    DATA: model 6.8% | style Held up (led 4% of runs) | runs in data 6 | last 3: 6 Mar Ayr Hurdle 16f Soft 6/7; 24 Apr Perth Hurdle 20.2f Good 6/10; 13 May Perth Hurdle 20.2f Good To Soft 3/9
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Official rating 82, 9 lb below field average; Returns from a 201-day break; Race comments mention jumping mistakes in 3 of its last 5 runs
- Norah's Legacy (hrs_37987880) | 6yo G | 165lb | OR 96 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/17) | headgear - | last run 655 days | form 55246/ | MARKET 3.3% | 09:00 median 21.00 | Matchbook 34.00
    comment: The main risk is a 655-day absence, with 165 lb on his back.
    DATA: model 5.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 96, 5 lb above field average
    DATA against: Carries 5 lb more than average; Returns from a 655-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lunar Contact (hrs_29622495) | 8yo G | 161lb | OR 92 | draw 0 | jockey Miss Rebekah Duffy(7) | trainer Susan Corbett (14d 1/12) | headgear tp | last run 24 days | form 162U-U | MARKET 2.6% | 09:00 median 23.00 | Matchbook 50.00
    comment: The main risk is that he unseated his rider in his last two outings, and he carries 161 lb.
    DATA: model 6.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Mar Catterick Chase 25.2f Good 2/7; 13 Apr Hexham Chase 24.2f Good UR/7; 6 Nov Hexham Chase 24f Good UR/7
    DATA against: Fell or unseated in 2 of its last 3 jumps runs; First run over hurdles in our data
- Jonquilla (hrs_50123493) | 7yo M | 168lb | OR 99 | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 0/23) | headgear - | last run 248 days | form 4/22P- | MARKET 2.4% | 09:00 median 29.00 | Matchbook 44.00
    comment: Jonquilla was pulled up last time out and returns after 248 days off, which makes her hard to fancy, with a yard 0/23 in the last 14 days and 168 lb to carry. On the plus side, she was second two and three starts back and has run over this trip and going before.
    DATA: model 6.3% | style Leader (led 57% of runs) | runs in data 1 | last 3: 27 Mar Wetherby Hurdle 24.1f Good PU/15
    DATA for: Official rating 99, 8 lb above field average; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 23 runs, last 14 days; Carries 8 lb more than average; Returns from a 248-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Blazing Echo (hrs_58196579) | 5yo G | 147lb | OR 78 | draw 0 | jockey Peter Kavanagh | trainer Eloise Quayle (14d 0/0) | headgear h (1st time) | last run 244 days | form 9P080- | MARKET 1.6% | 09:00 median 41.00 | Matchbook 120.00
    comment: Blazing Echo is hard to fancy: he's winless in his last five, with an eighth two starts back and a ninth five back, and he returns after 244 days off.
    DATA: model 1.8% | style Held up (led 4% of runs) | runs in data 4 | last 3: 3 Feb Carlisle Hurdle 17f Good To Soft 12/12; 21 Feb Newcastle Hurdle 16.9f Good To Soft 8/12; 31 Mar Newcastle Hurdle 16.9f Good To Soft 11/13
    DATA for: Carries 13 lb less than average; First-time headgear
    DATA against: Official rating 78, 13 lb below field average; Last-run finishing speed -2.9% vs that field (faded); Poor recent finishing positions; Returns from a 244-day break; Pulled up in 1 of its last 4 jumps runs

## 3:00 Ayr | race_id rac_32306044732 | Hogmanay Ball At Western House Novices' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m4f110y | going Soft | Turf | 8 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - Rock On Jet is the only habitual front-runner and may be allowed an easy lead.
- Kap Boy (hrs_37520952) | 7yo G | 168lb | OR 116 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/49) | headgear - | wind surgery | last run 227 days | form 13395- | MARKET 18.4% | 09:00 median 4.50 | Matchbook 5.30 | CHECK (skip line 4.27)
    comment: The main risk is a 227-day absence, with 168 lb to carry.
    DATA: model 13.9% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 18 Jan Windsor Hurdle 24f Soft 9/15; 17 Apr Ayr Hurdle 20.5f Soft 5/9
    DATA for: Official rating 116, 6 lb above field average; Trainer 22% wins (11/49), last 14 days
    DATA against: Last-run finishing speed -2.1% vs that field (faded); Carries 6 lb more than average; Returns from a 227-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Jehol de Thaix (hrs_42452186) | 7yo G | 160lb | OR 108 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/14) | headgear - | last run 224 days | form /6216- | MARKET 16.0% | 09:00 median 5.50 | Matchbook 5.80
    comment: The main risk is a 224-day absence, plus 160 lb and a sixth last time out.
    DATA: model 16.0% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 5 Mar Haydock Hurdle 21.2f Good To Soft 2/9; 31 Mar Newcastle Hurdle 22f Good To Soft 1/8; 20 Apr Kelso Hurdle 22.7f Good 6/11
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 224-day break; Race comments mention jumping mistakes in 3 of its last 3 runs; First run over fences in our data
- Irish Champ (hrs_39996481) | 6yo G | 167lb | OR 115 | draw 0 | jockey J. J. Slevin | trainer S. R. B. Crawford (14d 1/4) | headgear ht | last run 227 days | form 43272- | MARKET 15.6% | 09:00 median 5.50 | Matchbook 6.20
    comment: Irish Champ was second last time out and, with a second three starts back and a third four back, he's been in the frame regularly, while he has run over today's trip and going before. The main risk is a 227-day absence, with 167 lb to carry too.
    DATA: model 13.0% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 23 Feb Ayr Hurdle 19.5f Soft 2/5; 17 Mar Down Royal Hurdle 20.4f Good To Yielding 7/19; 17 Apr Ayr Hurdle 24.3f Soft 2/15
    DATA for: Official rating 115, 5 lb above field average; Last-run finishing speed +2.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 5 lb more than average; Returns from a 227-day break; First run over fences in our data
- My Kiwi Girl (hrs_40352473) | 7yo M | 161lb | OR 109 | draw 0 | jockey Brian Hughes | trainer N. W. Alexander (14d 0/13) | headgear t | last run 30 days | form 1/P5-2 | MARKET 14.9% | 09:00 median 5.75 | Matchbook 6.40
    comment: My Kiwi Girl bounced back from a pulled up with a fifth, then a second last time out, and she has run over today's trip and going, but she's been off 30 days and carries 161 lb.
    DATA: model 7.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 31 Oct Ayr Chase 20.5f Good To Soft 2/10 fig 109
    DATA for: Best recent form figure 109, 8 lb above field average
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Rock On Jet (hrs_38203060) | 7yo G | 155lb | OR 103 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/4) | headgear h | last run 30 days | form /P34-3 | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.40
    comment: A 30-day break is fine, though he is yet to win in recent form and carries 155 lb.
    DATA: model 8.4% | style Leader (led 54% of runs) | runs in data 3 | last 3: 2 Jan Ayr Chase 16.5f Soft 3/4; 13 Apr Hexham Chase 15.6f Good 4/11; 31 Oct Ayr Chase 20.5f Good To Soft 3/10 fig 104
    DATA for: Good recent finishing positions; Carries 7 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 103, 7 lb below field average
- Lance Les Des (hrs_38884657) | 7yo G | 162lb | OR 110 | draw 0 | jockey Sean Quinlan | trainer N. W. Alexander (14d 0/13) | headgear - | last run 227 days | form 33212- | MARKET 9.6% | 09:00 median 9.00 | Matchbook 10.00
    comment: Placed in all five recent runs, including a second last time out and a win two starts back, but this gelding returns after 227 days off and carries 162 lb.
    DATA: model 20.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 13 Feb Kelso Hurdle 16.2f Heavy 2/9; 6 Mar Ayr Hurdle 16f Soft 1/12; 17 Apr Ayr Hurdle 16f Soft 2/15
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Returns from a 227-day break; First run over fences in our data
- Buzz Iceclear (hrs_45855404) | 6yo G | 160lb | OR 108 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/16) | headgear - | last run 34 days | form 1386-6 | MARKET 9.4% | 09:00 median 9.00 | Matchbook 10.50
    comment: Buzz Iceclear has slipped since winning five starts back, with a third four starts back followed by an eighth, then a sixth, and a sixth again last time out, so he is hard to fancy.
    DATA: model 8.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 29 Jan Ayr Hurdle 24.3f Soft 8/13; 17 Mar Wetherby Hurdle 24.1f Good To Soft 6/10; 27 Oct Bangor-on-Dee Hurdle 23f Good 6/9 fig 97
    DATA against: Best recent form figure 97, 4 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Last-run finishing speed -3.8% vs that field (faded); Poor recent finishing positions; First run over fences in our data
- Le Coup d'Envoi (hrs_51272760) | 5yo G | 161lb | OR 109 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 0/13) | headgear t | last run 46 days | form 448-33 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 23.00
    comment: Winless in his last five, Le Coup d'Envoi has been placed in his last two outings, a third last time out and another third two starts back, and has run over today's trip and going.
    DATA: model 11.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 15 Oct Perth Hurdle 20f Soft 3/8 fig 95
    DATA against: Best recent form figure 95, 6 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on

## 3:30 Ayr | race_id rac_32306046669 | Ayr Racecourse Gift Vouchers For Christmas Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m | going Soft | Turf | 11 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 2 of 11 runners.
- Crystal Spectre (hrs_17394129466) | 4yo G | 156lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 31/121) | headgear - | last run 39 days | form 2-2 | MARKET 32.3% | 09:00 median 2.50 | Matchbook 2.90
    comment: Crystal Spectre arrives with back-to-back seconds, runner-up last time out and a second two starts back, so he is knocking on the door, and the in-form yard (31 from 121, 26% in the last 14 days) adds weight to the case.
    DATA: model 9.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Oct Carlisle NH Flat 17f Good 2/5 fig 107
    DATA for: Trainer 26% wins (31/121), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Cool Companion (hrs_17394715632) | 4yo G | 156lb | OR - | draw 0 | jockey Sean Bowen | trainer Gordon Elliott (14d 10/82) | headgear - | last run 205 days | form U | MARKET 27.8% | 09:00 median 3.00 | Matchbook 3.30
    comment: Lightly raced and unexposed, Cool Companion unseated last time out and returns after 205 days off, so there should be plenty of scope for improvement. He carries 156 lb and is yet to win in his recent form, which is a thin guide.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 205-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Timberwacker (hrs_17396223810) | 5yo G | 156lb | OR - | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/14) | headgear - | last run - days | form - | MARKET 12.3% | 09:00 median 6.50 | Matchbook 8.20
    comment: Timberwacker is a complete unknown on debut, so there's no form to lean on, but that leaves him unexposed and open to improvement. He carries 156 lb, and his first run should reveal plenty.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- York Hall (hrs_17396192520) | 4yo G | 156lb | OR - | draw 0 | jockey J. J. Slevin | trainer S. R. B. Crawford (14d 1/4) | headgear - | last run - days | form - | MARKET 7.2% | 09:00 median 11.00 | Matchbook 13.50
    comment: York Hall is an unraced gelding with no form to go on, so he is completely unexposed and open to improvement. He carries 156 lb on debut, and the lack of a previous run leaves plenty of scope for progress.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Baz And Stokes (hrs_17396219638) | 5yo G | 156lb | OR - | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 1/11) | headgear - | last run 253 days | form P1- | MARKET 5.3% | 09:00 median 15.00 | Matchbook 18.50
    comment: Winner last time out after being pulled up two starts back, Baz And Stokes returns from 253 days off and looks unexposed on limited form. He carries 156 lb, and there could be more to come from the gelding.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 253-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Sometouch (hrs_17396191477) | 4yo G | 156lb | OR - | draw 0 | jockey Brian Hughes | trainer Daragh Bourke (14d 0/3) | headgear - | last run - days | form - | MARKET 5.3% | 09:00 median 16.75 | Matchbook 18.00
    comment: Sometouch is an unexposed debutant with no recorded form, so he is open to improvement from the outset. He carries 156 lb, and his first run should show what he can do.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sea Loch (hrs_17396222767) | 4yo G | 156lb | OR - | draw 0 | jockey Mr Kit Alexander(5) | trainer N. W. Alexander (14d 0/13) | headgear - | last run - days | form - | MARKET 2.4% | 09:00 median 34.00 | Matchbook 48.00
    comment: Sea Loch is unexposed with no recorded form, so this is a clean-sheet debut and there's no evidence yet of how he handles distance or going. He's open to improvement, though carrying 156 lb is a notable burden.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Double Barrel (hrs_17396220681) | 4yo G | 156lb | OR - | draw 0 | jockey Craig Nichol | trainer Donald Whillans (14d 0/4) | headgear - | last run - days | form - | MARKET 2.4% | 09:00 median 41.00 | Matchbook 42.00
    comment: Double Barrel is totally unexposed, with no recorded form to go on, so this gelding's debut is one to watch for signs of improvement. He carries 156 lb, and the profile is a blank page rather than a negative.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Milano Lady (hrs_57504363) | 5yo M | 149lb | OR - | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/17) | headgear - | last run 19 days | form 3-2 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 60.00
    comment: Milano Lady arrives in cracking nick, a second last time out and a third two starts back, with only 19 days since that run and experience of today's trip. The one concern is that she is yet to win in her last two starts, and 149 lb is a hefty burden.
    DATA: model 5.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 11 Nov Ayr NH Flat 16f Good 2/6 fig 83
    DATA for: Last-run finishing speed +3.4% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Charlie Chook (hrs_17396185219) | 5yo G | 156lb | OR - | draw 0 | jockey Callum Bewley | trainer Daragh Bourke (14d 0/3) | headgear - | last run - days | form - | MARKET 1.8% | 09:00 median 41.00 | Matchbook 70.00
    comment: Charlie Chook is unexposed on debut with no recorded form to go on, so he's open to improvement from the outset. The gelding carries 156 lb, and it's a case of seeing what he shows first time out.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mark (hrs_17396188348) | 4yo G | 156lb | OR - | draw 0 | jockey Bruce Lynn | trainer Eloise Quayle (14d 0/0) | headgear - | last run - days | form - | MARKET 1.1% | 09:00 median 51.00 | Matchbook 140.00
    comment: Mark is a debutant with no recorded form, so he is completely unexposed and open to improvement. He carries 156 lb, and his first run should show far more about his profile than any paper assessment can.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
