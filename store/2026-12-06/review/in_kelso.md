# Card review packet: Kelso, 2026-12-06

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
{"meeting": "kelso", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:05 Kelso | race_id rac_32306709123 | Alan Clarkson Big Birthday Celebration 'National Hunt' Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m0f51y | going Good To Soft | Turf | 14 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Attin (hrs_63551222) | 5yo G | 159lb | OR - | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/11) | headgear - | last run 25 days | form 1-2 | MARKET 58.3% | 09:00 median 1.40 | Matchbook 1.55
    DATA: model 35.2% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 11 Apr Newcastle NH Flat 16.9f Good 1/10; 11 Nov Ayr Hurdle 16f Good 2/10 fig 105
    DATA for: Best recent form figure 105, 14 lb above field average; Last-run finishing speed +3.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Close House (hrs_62425188) | 5yo G | 159lb | OR - | draw 0 | jockey Brian Hughes | trainer Chris Grant (14d 1/5) | headgear h (1st time) | wind surgery | last run 23 days | form 3-33 | MARKET 8.8% | 09:00 median 8.00 | Matchbook 12.00
    DATA: model 4.7% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 18 Apr Ayr NH Flat 16f Heavy 3/9; 29 Sep Sedgefield NH Flat 16.8f Good 3/3; 13 Nov Sedgefield Hurdle 17f Good 3/7 fig 102
    DATA for: Best recent form figure 102, 11 lb above field average; Trainer 20% wins (1/5), last 14 days; Good recent finishing positions; First-time headgear
- Jackson Court (hrs_17394127380) | 5yo G | 159lb | OR - | draw 0 | jockey Sean Bowen | trainer N. W. Alexander (14d 1/12) | headgear - | last run 36 days | form 351-U | MARKET 8.0% | 09:00 median 9.00 | Matchbook 13.00
    DATA: model 7.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 31 Oct Ayr Hurdle 16f Good To Soft UR/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Step Inside Love (hrs_17396218595) | 5yo G | 159lb | OR - | draw 0 | jockey Ryan Mania | trainer Sandy Thomson (14d 0/2) | headgear - | last run - days | form - | MARKET 7.3% | 09:00 median 11.00 | Matchbook 13.00
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Camden Bard (hrs_17396216509) | 6yo G | 159lb | OR - | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 638 days | form 4371/ | MARKET 6.0% | 09:00 median 12.00 | Matchbook 17.50
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 638-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Cool Off (hrs_17395261121) | 4yo G | 159lb | OR - | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/9) | headgear h (1st time) | last run 25 days | form 524 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 29.00
    DATA: model 5.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Nov Ayr Hurdle 16f Good 4/10 fig 96
    DATA for: Best recent form figure 96, 5 lb above field average; First-time headgear
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Middle Please (hrs_62296682) | 6yo G | 159lb | OR - | draw 0 | jockey Gregor Walkingshaw(7) | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run - days | form - | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Vienna Blue (hrs_17395175595) | 5yo M | 152lb | OR - | draw 0 | jockey James Best | trainer Daniel Bourne (14d 0/0) | headgear t | last run 25 days | form RP55-6 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 190.00
    DATA: model 2.9% | style Unknown | runs in data 1 | last 3: 11 Nov Ayr NH Flat 16f Good 6/6 fig 63
    DATA against: Best recent form figure 63, 28 lb below field average; Last-run finishing speed -8.1% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Laser des Mottes (hrs_17393562074) | 5yo G | 159lb | OR - | draw 0 | jockey Richie McLernon | trainer Stuart Coltherd (14d 0/5) | headgear - | last run 35 days | form 46 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 160.00
    DATA: model 5.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 10 Oct Hexham NH Flat 16.2f Good 4/6; 1 Nov Carlisle NH Flat 17f Good To Soft 6/7 fig 91
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Onyerbike (hrs_17395519785) | 7yo G | 159lb | OR - | draw 0 | jockey Jack Power(5) | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 19 days | form P112/6 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 150.00
    DATA: model 4.2% | style Unknown | runs in data 1 | last 3: 17 Nov Carlisle Hurdle 17f Soft 6/9
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Jubilate (hrs_17396108037) | 3yo G | 144lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Rebecca Menzies (14d 2/22) | headgear - | last run 9 days | form 5 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 3.1% | style Unknown | runs in data 1 | last 3: 27 Nov Doncaster Hurdle 16.5f Good 5/6
    DATA against: Last-run finishing speed -5.5% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Koa Beau (hrs_64968085) | 5yo G | 159lb | OR - | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 1/13) | headgear t (1st time) | last run 18 days | form 388 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 6.0% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 24 May Kelso NH Flat 16.2f Good 3/6; 27 Oct Newcastle NH Flat 17f Good 8/9 fig 91; 18 Nov Hexham Hurdle 16f Good To Soft 8/9
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -2.3% vs that field (faded)
- Dotinthedistance (hrs_48353375) | 6yo M | 152lb | OR - | draw 0 | jockey Patrick Wadge | trainer Jackie Stephen (14d 0/1) | headgear - | last run 710 days | form 3/ | MARKET 0.8% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 710-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Bondi Road (hrs_17393781104) | 5yo G | 159lb | OR - | draw 0 | jockey Peter Kavanagh | trainer Jean McGregor (14d 0/1) | headgear - | last run 25 days | form /7P-P0 | MARKET 0.6% | 09:00 median 67.00 | Matchbook 1000.00
    DATA: model 1.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 15 Oct Perth Hurdle 20f Soft PU/8; 11 Nov Ayr Hurdle 16f Good 10/10
    DATA against: Last-run finishing speed -6.2% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 12:35 Kelso | race_id rac_32306711060 | EBF Mares' 'National Hunt' Novices' Hurdle Race (EBF Mares' NH Novices' Hurdle Series Qualifier) (GBB Race)
Hurdle | Class 4 | 2m4f189y | going Good To Soft | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Lone leader - Double Annie is the only habitual front-runner and may be allowed an easy lead.
- Divine Diva (hrs_50188663) | 5yo M | 161lb | OR - | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 30/105) | headgear - | last run 23 days | form /30-1P | MARKET 30.3% | 09:00 median 2.75 | Matchbook 3.10
    DATA: model 7.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 9 Apr Aintree NH Flat 16.9f Good To Soft 16/20; 11 Oct Chepstow Hurdle 19.5f Good To Soft 1/7; 13 Nov Cheltenham Hurdle 21f Good PU/8
    DATA for: Trainer 29% wins (30/105), last 14 days
    DATA against: Pulled up in 1 of its last 2 jumps runs
- Clovelly Charm (hrs_57439354) | 5yo M | 154lb | OR - | draw 0 | jockey Jonathan Burke | trainer P A Fahy (14d 1/6) | headgear - | last run 22 days | form 5134 | MARKET 19.4% | 09:00 median 4.33 | Matchbook 4.80
    DATA: model 13.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 12 Jul Sligo NH Flat 18.3f Good 1/11; 28 Aug Down Royal NH Flat 17.4f Good 3/11; 14 Nov Cheltenham NH Flat 16.5f Good 4/10 fig 102
    DATA for: Best recent form figure 102, 6 lb above field average; Good recent finishing positions
    DATA against: First run over hurdles in our data
- Double Annie (hrs_17394323464) | 4yo F | 154lb | OR - | draw 0 | jockey Jack Power(5) | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 25 days | form P1-1 | MARKET 17.7% | 09:00 median 4.50 | Matchbook 5.50
    DATA: model 5.3% | style Leader (led 57% of runs) | runs in data 1 | last 3: 11 Nov Ayr NH Flat 16f Good 1/6 fig 91
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Pace: may get an uncontested lead
    DATA against: Best recent form figure 91, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Changemyluck (hrs_58535260) | 6yo M | 154lb | OR 104 | draw 0 | jockey Sean Quinlan | trainer Stuart Coltherd (14d 0/5) | headgear - | last run 230 days | form 83225- | MARKET 9.6% | 09:00 median 9.00 | Matchbook 9.60
    DATA: model 28.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 28 Feb Kelso Hurdle 16.2f Good To Soft 2/8; 2 Apr Kelso Hurdle 16.2f Good 2/10; 20 Apr Kelso Hurdle 18.1f Good 5/9
    DATA for: Last-run finishing speed +4.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 230-day break
- Loveatfirstglance (hrs_47985651) | 6yo M | 154lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Ruth Jefferson (14d 1/7) | headgear - | last run 575 days | form 34/2- | MARKET 9.4% | 09:00 median 8.50 | Matchbook 10.50
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 575-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Guts And Glory (hrs_61684196) | 4yo F | 161lb | OR 101 | draw 0 | jockey Ryan Mania | trainer Katie Scott (14d 0/10) | headgear t | last run 75 days | form 225-12 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 12.50
    DATA: model 26.7% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 11 Apr Chepstow Hurdle 16.1f Good To Soft 5/7; 25 Aug Stratford Hurdle 18.7f Good To Firm 1/8; 22 Sep Warwick Hurdle 19f Good To Firm 2/6
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- No Airs Or Graces (hrs_17394075230) | 4yo F | 154lb | OR - | draw 0 | jockey Richie McLernon | trainer Neil Mulholland (14d 2/30) | headgear - | last run 46 days | form 5-5 | MARKET 2.7% | 09:00 median 34.00 | Matchbook 42.00
    DATA: model 3.9% | style Unknown | runs in data 1 | last 3: 21 Oct Worcester Hurdle 16f Good To Soft 5/9 fig 96
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lady O'Larkin (hrs_17395122402) | 5yo M | 154lb | OR - | draw 0 | jockey Patrick Wadge | trainer Jackie Stephen (14d 0/1) | headgear - | last run 574 days | form 2- | MARKET 1.3% | 09:00 median 67.00 | Matchbook 100.00
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 574-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lady Bamburgh (hrs_60527775) | 5yo M | 154lb | OR - | draw 0 | jockey Danny McMenamin | trainer Micky Hammond & Becky Smith (14d 2/18) | headgear - | last run 256 days | form B47- | MARKET 0.8% | 09:00 median 101.00 | Matchbook 200.00
    DATA: model 3.3% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 22 Jan Huntingdon NH Flat 15.8f Soft BD/10; 13 Feb Kelso NH Flat 16.2f Heavy 4/9; 25 Mar Hexham NH Flat 16.2f Soft 7/8
    DATA against: Last-run finishing speed -10.2% vs that field (faded); Returns from a 256-day break; First run over hurdles in our data
- Ellistrin Jarla (hrs_61615022) | 5yo M | 154lb | OR - | draw 0 | jockey Craig Nichol | trainer Donald Whillans (14d 0/3) | headgear - | last run 248 days | form 66- | MARKET 0.8% | 09:00 median 81.00 | Matchbook 260.00
    DATA: model 1.8% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 3 Mar Newcastle NH Flat 16.9f Good To Soft 6/7; 2 Apr Kelso NH Flat 16.2f Good 6/6
    DATA against: Last-run finishing speed -5.3% vs that field (faded); Returns from a 248-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Nufinbutdatruth (hrs_56843976) | 6yo M | 154lb | OR - | draw 0 | jockey Peter Kavanagh | trainer Jean McGregor (14d 0/1) | headgear - | last run 207 days | form 89-P | MARKET 0.5% | 09:00 median 81.00 | Matchbook 990.00
    DATA: model 1.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 13 May Perth Hurdle 20.2f Good To Soft PU/11
    DATA against: Returns from a 207-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 1:10 Kelso | race_id rac_32306712997 | CSY Architects Handicap Hurdle Race (Go North Brindisi Breeze Series Qualifier)
Hurdle | Class 4 | 2m6f151y | going Good To Soft | Turf | 16 runners | rating band 0-115 | age 3yo+
DATA pace: Lone leader - Eloi du Puy is the only habitual front-runner and may be allowed an easy lead.
- Hourman (hrs_57622208) | 5yo G | 168lb | OR 115 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 29 days | form 763-13 | MARKET 16.4% | 09:00 median 4.00 | Matchbook 6.60 | CHECK (skip line 3.80)
    comment: Hourman arrives in solid recent form, third last time out, and a winner two starts back, with a further third three starts back after 29 days off.
    DATA: model 15.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 25 Mar Hexham Hurdle 20.1f Soft 3/13; 10 Oct Hexham Hurdle 16.2f Good 1/9; 7 Nov Kelso Hurdle 21f Good 3/11 fig 112
    DATA for: Best recent form figure 112, 10 lb above field average; Official rating 115, 9 lb above field average; Good recent finishing positions
    DATA against: Carries 9 lb more than average
- Berwick Law (hrs_59186148) | 5yo M | 142lb | OR 89 | draw 0 | jockey Mr Lucas Murphy(7) | trainer Iain Jardine (14d 0/13) | headgear h | last run 43 days | form 7857-3 | MARKET 15.0% | 09:00 median 5.00 | Matchbook 6.40
    comment: Winless in her last five, Berwick Law was third last time out but had finished no better than fifth in the four runs before, and a 43-day break adds doubt.
    DATA: model 3.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 29 Jan Ayr Hurdle 16f Soft 5/8; 20 Mar Musselburgh Hurdle 19.8f Good To Soft 7/7; 24 Oct Kelso Hurdle 22.5f Good 3/9 fig 88
    DATA for: Carries 17 lb less than average
    DATA against: Best recent form figure 88, 14 lb below field average; Official rating 89, 17 lb below field average; Trainer 0 wins from 13 runs, last 14 days
- Monaco Rules (hrs_40625319) | 6yo G | 161lb | OR 108 | draw 0 | jockey Conor O'Farrell | trainer Micky Hammond & Becky Smith (14d 2/18) | headgear - | last run 19 days | form /42-75 | MARKET 9.2% | 09:00 median 8.50 | Matchbook 10.00
    comment: Monaco Rules is winless in his last four, though a second three starts back shows he can get involved, and he has run on today's going before. A fifth last time out and a seventh the run before keep him in the midfield picture, while 161 lb is a stiff burden.
    DATA: model 6.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 9 May Hexham Hurdle 20.1f Good To Soft 7/12; 17 Nov Carlisle Hurdle 17f Soft 5/16 fig 105
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Evaluation (hrs_20662383) | 8yo G | 167lb | OR 114 | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 2/6) | headgear t | last run 53 days | form 324-23 | MARKET 8.7% | 09:00 median 9.00 | Matchbook 10.50
    comment: The risk is 53 days off the track, plus 167 lb to carry.
    DATA: model 8.2% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 26 Sep Haydock Flat 14f Heavy 8/9; 4 Oct Kelso Hurdle 20.9f Good To Firm 2/7; 14 Oct Wetherby Hurdle 19.5f Good To Firm 3/5 fig 109
    DATA for: Best recent form figure 109, 7 lb above field average; Official rating 114, 8 lb above field average; Trainer 33% wins (2/6), last 14 days; Last-run finishing speed +4.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Boston Jury (hrs_43859837) | 6yo G | 154lb | OR 101 | draw 0 | jockey Brian Hughes | trainer Andrew Hamilton (14d 0/0) | headgear - | last run 25 days | form -6P72U | MARKET 6.9% | 09:00 median 11.00 | Matchbook 13.50
    comment: Boston Jury is hard to fancy, winless in his last five and coming off an unseated last time out, with a pulled up and a sixth also in that run. A second two starts back and a run over today's trip offer some hope, but 154 lb is a stiff ask.
    DATA: model 3.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 23 Sep Perth Hurdle 20.2f Good 7/12; 24 Oct Kelso Hurdle 16f Good 2/6 fig 101; 11 Nov Ayr Hurdle 20.5f Good UR/9
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 101, 5 lb below field average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Pitwood Road (hrs_34961934) | 8yo M | 167lb | OR 114 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/11) | headgear - | last run 228 days | form /1273- | MARKET 6.7% | 09:00 median 12.00 | Matchbook 13.50
    comment: Pitwood Road signed off with a third last time out, and she has also won four starts back, so she arrives with a solid profile and has run on today's going before. The risk is a 228-day absence, which leaves fitness the one question under 167 lb.
    DATA: model 6.7% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 27 Jan Newcastle Hurdle 20.3f Soft 2/7; 21 Mar Kelso Hurdle 24.5f Good To Soft 7/9; 22 Apr Perth Hurdle 20.2f Good 3/7
    DATA for: Official rating 114, 8 lb above field average; Good recent finishing positions
    DATA against: Carries 8 lb more than average; Returns from a 228-day break; Race comments mention jumping mistakes in 2 of its last 3 runs
- Jeriko de Baune (hrs_34253765) | 7yo G | 167lb | OR 114 | draw 0 | jockey Sean Bowen | trainer Jackie Stephen (14d 0/1) | headgear - | last run 29 days | form 63P-56 | MARKET 6.4% | 09:00 median 12.00 | Matchbook 15.50
    comment: Jeriko de Baune has finished sixth last time out and a fifth two starts back, and he is winless in his last five, though a third four starts back shows he has some ability. He has run over today's trip and going and is fresh after 29 days, but 167 lb is a lot to carry off 114.
    DATA: model 5.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 5 Apr Cork Hurdle 24.1f Yielding PU/16; 12 May Sligo Hurdle 25.8f Good 5/12; 7 Nov Kelso Hurdle 21f Good 6/11 fig 112
    DATA for: Best recent form figure 112, 10 lb above field average; Official rating 114, 8 lb above field average
    DATA against: Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Lets Mingle (hrs_40225164) | 6yo M | 166lb | OR 113 | draw 0 | jockey Gregor Walkingshaw(7) | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 25 days | form 157712 | MARKET 5.4% | 09:00 median 13.00 | Matchbook 19.00
    comment: Lets Mingle arrives in good heart after a second last time out and a win two starts back, and she has run over today's trip and going, though carrying 166 lb is a hefty burden and her form earlier in the sequence was patchy, with a seventh three starts back.
    DATA: model 10.4% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 24 Sep Perth Hurdle 23.9f Good 7/11; 24 Oct Kelso Hurdle 22.5f Good 1/9 fig 108; 11 Nov Ayr Hurdle 20.5f Good 2/9 fig 112
    DATA for: Best recent form figure 112, 10 lb above field average; Official rating 113, 7 lb above field average; Last-run finishing speed +2.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- The Grey Venture (hrs_50667351) | 6yo G | 152lb | OR 99 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/2) | headgear - | last run 36 days | form 1043-3 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 18.50
    comment: The Grey Venture arrives with consistent form, a third last time out, a third two starts back, and a win five starts back, and he has run on today's going before.
    DATA: model 3.9% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 4 Apr Carlisle Hurdle 19.3f Good 4/10; 20 Apr Kelso Hurdle 18.1f Good 3/9; 31 Oct Ayr Chase 24f Good To Soft 3/11 fig 97
    DATA for: Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 97, 5 lb below field average; Official rating 99, 7 lb below field average
- Rauzan (hrs_32499971) | 6yo G | 156lb | OR 103 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/9) | headgear tp | last run 53 days | form 680185 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 22.00
    comment: Rauzan has just one win in his last six starts, a victory three starts back, and he has since followed it with an eighth, then a fifth last time out, after 53 days off.
    DATA: model 6.6% | style Midfield (led 23% of runs) | runs in data 10 | last 3: 31 Aug Cartmel Hurdle 22.1f Good To Soft 1/8; 23 Sep Perth Hurdle 20.2f Good 8/12; 14 Oct Wetherby Hurdle 24f Good To Firm 5/8 fig 97
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 97, 5 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days
- Trolley Boy (hrs_27126883) | 8yo G | 166lb | OR 113 | draw 0 | jockey Richie McLernon | trainer Neil Mulholland (14d 2/30) | headgear - | last run 793 days | form 21232/ | MARKET 3.8% | 09:00 median 17.00 | Matchbook 30.00
    comment: The one big risk is a 793-day absence, with 166 lb to carry as well.
    DATA: model 5.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 113, 7 lb above field average
    DATA against: Carries 7 lb more than average; Returns from a 793-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Eloi du Puy (hrs_28969591) | 8yo G | 163lb | OR 110 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 1/12) | headgear p | last run 29 days | form 5217-9 | MARKET 3.4% | 09:00 median 24.00 | Matchbook 26.00
    comment: Eloi du Puy has run over today's trip and on this going, and he won three starts back after a second four runs ago, but he comes here off a ninth and a seventh.
    DATA: model 5.5% | style Leader (led 43% of runs) | runs in data 4 | last 3: 23 Feb Ayr Hurdle 20.5f Soft 1/11; 21 Mar Kelso Hurdle 20.9f Good To Soft 7/14; 7 Nov Kelso Hurdle 21f Good 9/11 fig 107
    DATA for: Best recent form figure 107, 5 lb above field average; Pace: may get an uncontested lead
- Bollin Matilda (hrs_33260346) | 8yo M | 148lb | OR 95 | draw 0 | jockey Murray Dodd(5) | trainer Donald Whillans (14d 0/3) | headgear - | last run 36 days | form 2212-0 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 30.00
    comment: Bollin Matilda was unplaced last time out after a second, a win three starts back and two seconds in her last five, so the profile is respectable, and she has run on today's going.
    DATA: model 9.2% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 20 Mar Musselburgh Hurdle 23.8f Good To Soft 1/13; 22 Apr Perth Hurdle 23.9f Good 2/10; 31 Oct Ayr Hurdle 24.5f Good To Soft 11/12
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 11 lb less than average
    DATA against: Official rating 95, 11 lb below field average
- Starlyte (hrs_23055970) | 9yo M | 146lb | OR 93 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear tp | last run 29 days | form -34469 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 36.00
    comment: Starlyte is winless in her last five, and a ninth last time out follows a sixth and two fourths, so the trend is the wrong way.
    DATA: model 4.5% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 16 Sep Kelso Hurdle 20.9f Good To Firm 4/5; 4 Oct Kelso Hurdle 20.9f Good To Firm 6/7; 7 Nov Kelso Hurdle 21f Good 9/11 fig 86
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 86, 16 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 93, 13 lb below field average
- Forged Well (hrs_35335797) | 7yo G | 158lb | OR 105 | draw 0 | jockey Callum Bewley | trainer Martin Todhunter (14d 0/3) | headgear p (1st time) | last run 261 days | form F1U60- | MARKET 2.3% | 09:00 median 34.00 | Matchbook 40.00
    comment: Forged Well won four starts back, but he's been unplaced last time out, a sixth two starts back and unseated before that, and he returns after 261 days off.
    DATA: model 5.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Feb Musselburgh Chase 31.3f Good To Soft UR/7; 19 Feb Sedgefield Hurdle 27f Soft 6/7; 20 Mar Musselburgh Hurdle 23.8f Good To Soft 10/13
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -9.8% vs that field (faded); Poor recent finishing positions; Returns from a 261-day break; Fell or unseated in 1 of its last 3 jumps runs
- An Mhi (hrs_27428716) | 9yo G | 168lb | OR 115 | draw 0 | jockey Conor Rabbitt(3) | trainer William Young Jnr (14d 0/0) | headgear tp (1st time) | last run 19 days | form 6/P-FP | MARKET 0.7% | 09:00 median 101.00 | Matchbook 230.00
    DATA: model 1.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 31 Oct Ayr Hurdle 24.5f Good To Soft F/7; 17 Nov Carlisle Hurdle 17f Soft PU/16
    DATA for: Official rating 115, 9 lb above field average; First-time headgear
    DATA against: Carries 9 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs; Pulled up in 1 of its last 2 jumps runs

## 1:40 Kelso | race_id rac_32306714934 | Bruce Farms Scottish Borders National Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 4m0f90y | going Good To Soft | Turf | 10 runners | rating band 0-140 | age 4yo+
DATA pace: Lone leader - Golden Point is the only habitual front-runner and may be allowed an easy lead.
- Golden Point (hrs_37207891) | 7yo M | 166lb | OR 123 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 29 days | form 11P-21 | MARKET 20.7% | 09:00 median 4.00 | Matchbook 4.80 | CHECK (skip line 3.80)
    comment: Winner last time out and a second two starts back, with three wins in her last five starts, though a pulled up three starts back shows the form isn't flawless.
    DATA: model 15.1% | style Leader (led 54% of runs) | runs in data 3 | last 3: 14 Mar Uttoxeter Chase 24f Soft PU/6; 15 Oct Perth Chase 24f Soft 2/6 fig 117; 7 Nov Kelso Chase 28f Good 1/3 fig 118
    DATA for: Best recent form figure 118, 9 lb above field average; Official rating 123, 6 lb above field average; Pace: may get an uncontested lead
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 3 jumps runs
- Bridge Court (hrs_34859790) | 7yo G | 148lb | OR 105 | draw 0 | jockey Ryan Mania | trainer Sandy Thomson (14d 0/2) | headgear p | last run 25 days | form 514-62 | MARKET 18.7% | 09:00 median 4.50 | Matchbook 5.20
    comment: Bridge Court was a second last time out after a sixth and a fourth, with his one win four starts back, and he has run on today's going after 25 days off.
    DATA: model 8.5% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 21 Mar Kelso Chase 21.6f Good To Soft 4/10; 15 Oct Perth Chase 20f Soft 6/8 fig 95; 11 Nov Ayr Chase 24f Good 2/6 fig 102
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 102, 7 lb below field average; Official rating 105, 12 lb below field average
- Young Jack (hrs_30122869) | 8yo G | 167lb | OR 124 | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 1/5) | headgear p | last run 232 days | form 82215- | MARKET 12.9% | 09:00 median 7.00 | Matchbook 7.20
    comment: Young Jack has a solid recent profile, a winner two starts back and twice a runner-up before that, and he has run on today's going. The main risk is a 232-day absence, with a fifth last time out and 167 lb to carry.
    DATA: model 16.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 13 Feb Kelso Chase 21.6f Heavy 2/6; 14 Mar Newcastle Chase 23.4f Good To Soft 1/4; 18 Apr Ayr Chase 24.1f Heavy 5/11
    DATA for: Official rating 124, 7 lb above field average; Trainer 20% wins (1/5), last 14 days; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Returns from a 232-day break; Race comments mention jumping mistakes in 2 of its last 5 runs
- Blakey Boy (hrs_42452193) | 6yo G | 153lb | OR 110 | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 1/13) | headgear p | last run 25 days | form 11P-43 | MARKET 10.4% | 09:00 median 8.00 | Matchbook 9.40
    comment: Blakey Boy won two starts in succession before a pulled up, then a fourth and a third last time out, so the form is patchy, and he has run on today's going.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 18 Apr Ayr Chase 24.1f Heavy PU/11; 20 Oct Hexham Hurdle 23.5f Good 4/5 fig 101; 11 Nov Ayr Chase 24f Good 3/6 fig 107
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 110, 7 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Whistle Stop Tour (hrs_34166734) | 8yo G | 166lb | OR 123 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear tp | last run 25 days | form 35P0-1 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 10.00
    comment: The main risk is the 166 lb he carries, with a pulled up and an unplaced run in the previous three starts.
    DATA: model 8.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 21 Feb Newcastle Chase 33.3f Good To Soft PU/10; 24 Apr Perth Hurdle 26.6f Good 12/12; 11 Nov Ayr Chase 24f Good 1/6 fig 119
    DATA for: Best recent form figure 119, 10 lb above field average; Official rating 123, 6 lb above field average
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Grozni (hrs_21512316) | 10yo G | 167lb | OR 124 | draw 0 | jockey Brian Hughes | trainer Sandy Thomson (14d 0/2) | headgear v | last run 35 days | form 5614-8 | MARKET 9.6% | 09:00 median 8.50 | Matchbook 10.50
    comment: The risk is an eighth last time out, and a 35-day break, under 167 lb.
    DATA: model 6.1% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 1 Feb Musselburgh Chase 31.3f Good To Soft 4/7; 1 Nov Carlisle Chase 26f Good 8/8
    DATA for: Official rating 124, 7 lb above field average
    DATA against: Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Brucejack (hrs_27697264) | 9yo G | 162lb | OR 119 | draw 0 | jockey Jonathan Burke | trainer P A Fahy (14d 1/6) | headgear - | last run 22 days | form 17-833 | MARKET 7.7% | 09:00 median 11.00 | Matchbook 12.50
    comment: Brucejack arrives in decent heart after back-to-back thirds, though he was only eighth and seventh before that, his win coming five starts back, and he has run on today's going and returns after 22 days.
    DATA: model 11.6% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 8/14; 31 Oct Down Royal (IRE) Chase 24f Good 3/12 fig 112; 14 Nov Cheltenham Chase 25f Good 3/9 fig 116
    DATA for: Best recent form figure 116, 7 lb above field average; Good recent finishing positions
- Planned Paradise (hrs_23281153) | 10yo G | 156lb | OR 113 | draw 0 | jockey Ellis Collier(5) | trainer Christian Williams (14d 2/22) | headgear p | last run 29 days | form 11P-53 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 20.00
    comment: Planned Paradise bounced back to be third last time out, and he has won twice in his last five starts, though a fifth and a pulled up sit in between.
    DATA: model 5.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 6 Apr Plumpton Chase 28.5f Good PU/10; 4 May Fakenham Chase 29.1f Good 5/10; 7 Nov Kelso Chase 28f Good 3/3 fig 108
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Puddlesinthepark (hrs_29012774) | 8yo G | 145lb | OR 102 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/21) | headgear p | last run 33 days | form 65-6P3 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    comment: Winless in his last five, Puddlesinthepark is hard to fancy, with a pulled up two starts back and a trainer going 1 from 21 lately, though a third last time out and prior experience on today's going give him some hope off 145 lb.
    DATA: model 5.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 23 May Cartmel Chase 25.5f Good 6/8; 14 Oct Ffos Las Chase 28f Soft PU/7; 3 Nov Sedgefield Chase 26.5f Good 3/4 fig 96
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 96, 13 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 102, 15 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Shannon Royale (hrs_28904008) | 8yo G | 168lb | OR 125 | draw 0 | jockey James Best | trainer Martin Keighley (14d 0/6) | headgear v (1st time) | last run 43 days | form P755-P | MARKET 2.0% | 09:00 median 41.00 | Matchbook 55.00
    comment: Carrying 168 lb is the one concern.
    DATA: model 12.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 29 Mar Downpatrick Chase 28.5f Yielding To Soft 5/15; 30 Apr Punchestown Chase 33f Yielding 5/13; 24 Oct Cheltenham Chase 25f Good To Soft PU/9
    DATA for: Official rating 125, 8 lb above field average; First-time headgear
    DATA against: Carries 8 lb more than average; Pulled up in 2 of its last 5 jumps runs

## 2:10 Kelso | race_id rac_32305320294 | Tradesmen's Plate Handicap Hurdle Race (Premier Handicap) (GBB Race)
Hurdle | Class 1 | 2m4f189y | going Good To Soft | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Lone leader - Handlethekettle is the only habitual front-runner and may be allowed an easy lead.
- Norman Fletcher (hrs_33051522) | 7yo G | 152lb | OR 122 | draw 0 | jockey Jamie Brace(5) | trainer Nigel & Willy Twiston-Davies (14d 4/32) | headgear v | last run 20 days | form 322F11 | MARKET 19.1% | 09:00 median 4.50 | Matchbook 5.00 | CHECK (skip line 4.27)
    DATA: model 5.7% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 23 Oct Cheltenham Hurdle 20f Good To Soft F/11; 13 Nov Cheltenham Hurdle 21f Good 1/18 fig 117; 16 Nov Plumpton Hurdle 20.5f Good To Soft 1/10 fig 115
    DATA for: Last-run finishing speed +5.5% vs that field (finished strongly); Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 117, 7 lb below field average; Official rating 122, 6 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- The G Wizard (hrs_39431623) | 6yo G | 148lb | OR 118 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 1/12) | headgear - | last run 36 days | form 239-31 | MARKET 12.8% | 09:00 median 6.50 | Matchbook 7.80
    comment: Won last time out and has hit the frame in four of his last five, but a ninth three starts back shows the inconsistency, and he carries 148 lb off an official mark of 118 after 36 days off.
    DATA: model 9.8% | style Held up (led 3% of runs) | runs in data 5 | last 3: 20 Mar Musselburgh Hurdle 19.8f Good To Soft 9/10; 24 Sep Perth Hurdle 23.9f Good 3/11; 31 Oct Ayr Hurdle 24.5f Good To Soft 1/7 fig 112
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 10 lb less than average
    DATA against: Best recent form figure 112, 12 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 118, 10 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Indeevar Bleu (hrs_34542641) | 8yo G | 168lb | OR 138 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 14/57) | headgear t (1st time) | wind surgery | last run 240 days | form 1/218- | MARKET 12.6% | 09:00 median 7.00 | Matchbook 7.40
    comment: The risk is a 240-day absence and an eighth last time, with 168 lb to carry.
    DATA: model 12.4% | style Unknown | runs in data 1 | last 3: 10 Apr Aintree Hurdle 20f Good To Soft 8/22
    DATA for: Official rating 138, 10 lb above field average; Trainer 25% wins (14/57), last 14 days; First-time headgear
    DATA against: Carries 10 lb more than average; Returns from a 240-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Brookside La (hrs_46295837) | 6yo G | 153lb | OR 123 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 30/105) | headgear - | last run 25 days | form 133-11 | MARKET 10.3% | 09:00 median 8.00 | Matchbook 9.60
    comment: Brookside La arrives in cracking form, having won last time out and two starts back, with a third and another win before that, and he has run over this trip and going.
    DATA: model 14.9% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 4 Apr Haydock Hurdle 24.3f Good 3/8; 7 Oct Worcester Hurdle 20f Good 1/10; 11 Nov Bangor-on-Dee Hurdle 19.5f Good 1/4 fig 118
    DATA for: Trainer 29% wins (30/105), last 14 days; Good recent finishing positions
    DATA against: Best recent form figure 118, 6 lb below field average
- Karoline Banbou (hrs_37341815) | 6yo M | 152lb | OR 122 | draw 0 | jockey Brian Hughes | trainer Faye Bramley (14d 0/14) | headgear - | last run 28 days | form -68843 | MARKET 9.2% | 09:00 median 8.00 | Matchbook 12.00
    comment: Karoline Banbou arrives in improving shape after a third last time out, and a fourth two starts back, with 28 days since her last run and experience of today's trip and going. Yet she is winless in her last five and carries 152 lb off an official mark of 122, which looks a lot to ask.
    DATA: model 3.9% | style Held up (led 3% of runs) | runs in data 7 | last 3: 26 Sep Market Rasen Hurdle 16.6f Good 8/12; 16 Oct Uttoxeter Hurdle 20f Good 4/6 fig 114; 8 Nov Sandown Hurdle 20f Good To Soft 3/8 fig 121
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 122, 6 lb below field average; Trainer 0 wins from 14 runs, last 14 days
- Wise Eagle (hrs_21028140) | 9yo G | 158lb | OR 128 | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 2/6) | headgear - | last run 35 days | form 633-22 | MARKET 8.7% | 09:00 median 10.00 | Matchbook 11.00
    comment: Wise Eagle arrives in solid form, second last time out and again two starts back, with a third four starts back too, yet he's winless in his last five and has been finding one too good.
    DATA: model 7.3% | style Held up (led 5% of runs) | runs in data 8 | last 3: 24 May Kelso Hurdle 16.2f Good 2/4; 19 Oct Pontefract Flat 18f Heavy 5/9 fig 73; 1 Nov Carlisle Hurdle 20f Good To Soft 2/10 fig 130
    DATA for: Best recent form figure 130, 6 lb above field average; Trainer 33% wins (2/6), last 14 days; Good recent finishing positions
- Handlethekettle (hrs_39148130) | 7yo G | 152lb | OR 122 | draw 0 | jockey Jonathan Burke | trainer Jamie Snowden (14d 7/22) | headgear - | last run 14 days | form 11-222 | MARKET 7.7% | 09:00 median 11.00 | Matchbook 12.50
    comment: Handlethekettle arrives in cracking form, a second last time out, a second two starts back and another second three starts back after back-to-back wins, and he has run over today's trip.
    DATA: model 8.9% | style Leader (led 57% of runs) | runs in data 3 | last 3: 4 Sep Worcester Hurdle 20f Good 2/8; 30 Oct Wetherby Hurdle 19.5f Good 2/4 fig 121; 22 Nov Exeter Hurdle 18.5f Good 2/5 fig 126
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Trainer 32% wins (7/22), last 14 days; Good recent finishing positions; Carries 6 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 122, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 3 runs
- Idem (hrs_27414639) | 8yo G | 168lb | OR 138 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 29 days | form 25P-11 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 16.50
    comment: Won last time out and again two starts back, so Idem arrives in cracking form, with experience of today's trip and going and a 29-day break. The main risk is carrying 168 lb, a hefty burden to shoulder.
    DATA: model 11.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 11 Apr Aintree Hurdle 24.7f Good To Soft PU/22; 24 Sep Perth Hurdle 23.9f Good 1/11; 7 Nov Aintree Hurdle 24.5f Good To Soft 1/14 fig 133
    DATA for: Best recent form figure 133, 9 lb above field average; Official rating 138, 10 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Nells Son (hrs_20260142) | 11yo G | 159lb | OR 129 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/11) | headgear - | last run 29 days | form 5P83-1 | MARKET 5.6% | 09:00 median 15.00 | Matchbook 17.50
    comment: Nells Son arrives a last-time-out winner, with a third two starts back, and has run over today's trip and going before, while a 29-day break suggests he is fresh.
    DATA: model 9.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 14 Mar Uttoxeter Hurdle 19.9f Soft 8/14; 24 Apr Perth Hurdle 20.2f Good 3/7; 7 Nov Kelso Hurdle 21f Good 1/11 fig 125
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs; Aged 11, older than most of this field
- Ike Sport (hrs_30628402) | 8yo G | 167lb | OR 137 | draw 0 | jockey Mr Lucas Murphy(7) | trainer Neil Mulholland (14d 2/30) | headgear ht | last run 34 days | form 92-1P1 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 18.50
    comment: Ike Sport arrives a last-time-out winner, with another success three starts back and a second four runs ago, and he has run over today's trip and on the going before. Fitness looks fine after 34 days off, though 167 lb is a hefty burden.
    DATA: model 7.1% | style Held up (led 3% of runs) | runs in data 7 | last 3: 15 May Aintree Hurdle 20f Good 1/10; 10 Oct Chepstow Hurdle 19.5f Good To Soft PU/17; 2 Nov Plumpton Hurdle 20.5f Good 1/12 fig 138
    DATA for: Best recent form figure 138, 14 lb above field average; Official rating 137, 9 lb above field average; Last-run finishing speed +6.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 9 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Both Barrels (hrs_32911067) | 8yo G | 159lb | OR 129 | draw 0 | jockey Craig Nichol | trainer Donald Whillans (14d 0/3) | headgear - | last run 281 days | form /8161- | MARKET 2.9% | 09:00 median 29.00 | Matchbook 36.00
    comment: Won last time out and again three starts back, with a sixth and an eighth around those wins, and he has run over today's trip and going before.
    DATA: model 9.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 17 Jan Haydock Hurdle 24.3f Good To Soft 6/10; 28 Feb Kelso Hurdle 20.9f Good To Soft 1/8
    DATA for: Last-run finishing speed +7.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 281-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 2:45 Kelso | race_id rac_32306716871 | Paxtons Are No.1 For Kverneland Machinery Novices' Limited Handicap Steeple Chase (Registered As The Paris Pike Novices' Chase) (GBB Race)
Chase | Class 3 | 2m7f96y | going Good To Soft | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Stride On (hrs_46450362) | 6yo G | 158lb | OR 127 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 25 days | form 2412-2 | MARKET 28.9% | 09:00 median 3.00 | Matchbook 3.50 | CHECK (skip line 2.85)
    comment: Stride On arrives in cracking nick, second last time out and again two starts back, with a win three starts back, after a 25-day break, and he has run on today's going before. The one risk is the 158 lb he must carry, which could blunt him.
    DATA: model 18.6% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 23 Feb Ayr Hurdle 19.5f Soft 1/5; 18 Apr Ayr Hurdle 21.4f Heavy 2/8; 11 Nov Ayr Chase 20.5f Good 2/3 fig 122
    DATA for: Best recent form figure 122, 8 lb above field average; Official rating 127, 5 lb above field average; Good recent finishing positions
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs
- Welonlyhavedone (hrs_40920187) | 6yo G | 164lb | OR 133 | draw 0 | jockey Brian Hughes | trainer Sandy Thomson (14d 0/2) | headgear - | last run 25 days | form 3PU-31 | MARKET 27.5% | 09:00 median 3.25 | Matchbook 3.60
    DATA: model 16.2% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 6 Apr Fairyhouse Hurdle 21.5f Yielding To Soft UR/15; 20 Oct Hexham Chase 20f Good 3/3 fig 122; 11 Nov Ayr Chase 20.5f Good 1/3 fig 126
    DATA for: Best recent form figure 126, 12 lb above field average; Official rating 133, 11 lb above field average; Last-run finishing speed +2.0% vs that field (finished strongly)
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 11 lb more than average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Kado Sacree (hrs_48853994) | 6yo G | 151lb | OR 120 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 14/57) | headgear - | last run 52 days | form 661-12 | MARKET 21.1% | 09:00 median 4.50 | Matchbook 4.50
    comment: Kado Sacree arrives in cracking form, second last time out after back-to-back wins two and three starts back, and he has run on today's going before. The main risk is a 52-day absence under 151 lb.
    DATA: model 32.0% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 4 Apr Carlisle Hurdle 19.3f Good 1/4; 14 May Perth Hurdle 20.2f Good To Soft 1/6; 15 Oct Perth Chase 20f Soft 2/7 fig 117
    DATA for: Trainer 25% wins (14/57), last 14 days; Good recent finishing positions
- Rocheval (hrs_37987915) | 6yo G | 145lb | OR 112 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 40 days | form 644P-3 | MARKET 12.4% | 09:00 median 7.50 | Matchbook 7.80
    comment: The risk is a 40-day break, plus a pulled up two starts back and a winless run in his last five starts under 145 lb.
    DATA: model 13.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 29 Jan Ayr Hurdle 24.3f Soft 4/13; 17 Apr Ayr Hurdle 24.3f Soft PU/15; 27 Oct Newcastle Chase 23.5f Good 3/4 fig 109
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 109, 5 lb below field average; Official rating 112, 10 lb below field average; Pulled up in 1 of its last 3 jumps runs
- Whiskey On Ice (hrs_45855390) | 6yo G | 147lb | OR 116 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 1/12) | headgear - | last run 29 days | form 3521-3 | MARKET 10.0% | 09:00 median 9.00 | Matchbook 10.00
    comment: He has also run over today's trip and going.
    DATA: model 20.0% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 1 Feb Musselburgh Hurdle 23.8f Good To Soft 2/8; 3 Mar Newcastle Hurdle 23.7f Good To Soft 1/9; 7 Nov Kelso Hurdle 22.5f Good 3/4 fig 98
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 98, 16 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Official rating 116, 6 lb below field average; First run over fences in our data

## 3:15 Kelso | race_id rac_32306718808 | Tamdhu Richard Landale Handicap Steeple Chase (GBB Race)
Chase | Class 2 | 2m1f14y | going Good To Soft | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Lone leader - Doyen du Bar is the only habitual front-runner and may be allowed an easy lead.
- Hold The Serve (hrs_47620937) | 6yo G | 159lb | OR 130 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 14/57) | headgear t | last run 37 days | form 115-21 | MARKET 31.5% | 09:00 median 2.88 | Matchbook 3.00
    comment: Won last time out and has three wins in his last five starts, with a second in between, while he has run over today's trip and going before.
    DATA: model 13.7% | style Held up (led 5% of runs) | runs in data 5 | last 3: 11 Apr Aintree Hurdle 24.7f Good To Soft 5/22; 15 Oct Perth Chase 16f Soft 2/4 fig 126; 30 Oct Uttoxeter Chase 16f Good 1/3 fig 123
    DATA for: Trainer 25% wins (14/57), last 14 days; Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Spectacularsunrise (hrs_48112225) | 6yo G | 166lb | OR 137 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 4/32) | headgear - | last run 21 days | form 96-1FF | MARKET 19.0% | 09:00 median 4.50 | Matchbook 5.30
    comment: Fell on each of his last two starts, which clouds the picture, though he won three starts back and has run over today's trip and going before.
    DATA: model 13.6% | style Held up (led 4% of runs) | runs in data 6 | last 3: 24 Sep Perth Chase 20.1f Good 1/5; 24 Oct Cheltenham Chase 20f Good F/9; 15 Nov Cheltenham Chase 20f Good F/8
    DATA for: Has won at this trip or further
    DATA against: Fell or unseated in 2 of its last 5 jumps runs
- Traprain Law (hrs_26988367) | 8yo G | 163lb | OR 134 | draw 0 | jockey Mr Lucas Murphy(7) | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear t | last run 44 days | form 2133-2 | MARKET 14.8% | 09:00 median 5.50 | Matchbook 7.00
    comment: Traprain Law arrives in cracking form, a second last time out and a third on each of the two starts before that, with a win four starts back, and he has run over today's trip and going before.
    DATA: model 13.5% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 31 Jan Musselburgh Chase 20.3f Good To Soft 3/8; 18 Apr Ayr Chase 16.5f Heavy 3/7; 23 Oct Cheltenham Chase 16f Good To Soft 2/8 fig 135
    DATA for: Best recent form figure 135, 10 lb above field average; Good recent finishing positions
- Doyen du Bar (hrs_24277197) | 10yo G | 168lb | OR 139 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/11) | headgear - | last run 19 days | form 3231-4 | MARKET 11.7% | 09:00 median 7.50 | Matchbook 8.40
    comment: Doyen du Bar arrives in solid recent form, a winner two starts back, then a fourth last time out, and he's been in the first three in four of his last five outings; he's fresh enough after 19 days and has run over today's trip and going. The main risk is his 168 lb burden.
    DATA: model 18.3% | style Leader (led 57% of runs) | runs in data 3 | last 3: 16 Jan Market Rasen Chase 21.4f Good To Soft 3/8; 28 Feb Kelso Chase 17.1f Good To Soft 1/8; 17 Nov Carlisle Hurdle 17f Soft 4/16 fig 117
    DATA for: Official rating 139, 7 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Best recent form figure 117, 8 lb below field average; Recent figures 22 lb below its current mark (looks high in the weights); Carries 7 lb more than average
- Daytime Dreaming (hrs_40075875) | 6yo G | 159lb | OR 130 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/20) | headgear - | last run 30 days | form 4112-5 | MARKET 9.3% | 09:00 median 10.00 | Matchbook 10.00
    comment: Fifth last time out and 30 days off, Daytime Dreaming has cooled since a second two starts back and back-to-back wins before that.
    DATA: model 9.7% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 27 Feb Newbury Chase 16.4f Good To Soft 1/4; 28 Mar Uttoxeter Chase 20f Good To Soft 2/7; 6 Nov Aintree Chase 16f Good To Soft 5/6 fig 118
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 118, 8 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Trainer 0 wins from 20 runs, last 14 days
- Brookie (hrs_29229879) | 9yo G | 164lb | OR 135 | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 4/22) | headgear tb | last run 30 days | form 80F-44 | MARKET 6.8% | 09:00 median 13.00 | Matchbook 14.50
    comment: Brookie has shown improved form lately, finishing fourth last time out and fourth two starts back, and he has run over today's trip and on this going before.
    DATA: model 8.5% | style Held up (led 3% of runs) | runs in data 5 | last 3: 25 Apr Sandown Chase 15.4f Good F/6; 31 Oct Ascot Chase 17f Good 4/11 fig 134; 6 Nov Aintree Chase 16f Good To Soft 4/6 fig 131
    DATA for: Best recent form figure 134, 8 lb above field average
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Marty McFly (hrs_29327130) | 8yo G | 153lb | OR 124 | draw 0 | jockey Brian Hughes | trainer Sandy Thomson (14d 0/2) | headgear tp | last run 36 days | form 11P-81 | MARKET 4.2% | 09:00 median 21.00 | Matchbook 24.00
    DATA: model 6.9% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 17 Apr Ayr Chase 16.5f Soft PU/9; 15 Oct Perth Hurdle 16f Soft 8/9; 31 Oct Wetherby Chase 19.5f Good 1/8 fig 123
    DATA for: Has won at this trip or further; Carries 8 lb less than average
    DATA against: Official rating 124, 8 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Coup de Coeur (hrs_24468038) | 8yo G | 159lb | OR 130 | draw 0 | jockey Conor O'Farrell | trainer Micky Hammond & Becky Smith (14d 2/18) | headgear - | last run 195 days | form U122-1 | MARKET 2.8% | 09:00 median 34.00 | Matchbook 36.00
    comment: Winner last time out, with a second two and three starts back and another win four starts back, this gelding arrives in cracking form, and he has run over today's trip and going before. The one concern is a 195-day layoff, with 159 lb to carry as well.
    DATA: model 15.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 22 Mar Carlisle Chase 15.9f Good To Soft 2/12; 22 Apr Perth Chase 16f Good 2/7; 25 May Cartmel Chase 17.3f Good 1/3
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 195-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
