# Card review packet: Carlisle, 2026-12-13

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
{"meeting": "carlisle", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:02 Carlisle | race_id rac_32307435498 | PricedUp Bet Novices' Hurdle Race (Go North Night Nurse Series Qualifier) (GBB Race)
Hurdle | Class 4 | 2m1f0y | going Good To Soft | Turf | 12 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Rattlin Home (hrs_57470119) | 5yo G | 161lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 20/91) | headgear - | last run 47 days | form 12-1 | MARKET 65.2% | 09:00 median 1.29 | Matchbook 1.39
    DATA: model 25.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 21 Feb Kempton NH Flat 16f Good To Soft 2/13; 27 Oct Bangor-on-Dee Hurdle 16.5f Good 1/11 fig 116
    DATA for: Best recent form figure 116, 14 lb above field average; Trainer 22% wins (20/91), last 14 days; Last-run finishing speed +4.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Majordomo (hrs_58686817) | 4yo G | 154lb | OR 113 | draw 0 | jockey Jack Power(5) | trainer Lucinda Russell & Michael Scudamore (14d 3/36) | headgear - | last run 43 days | form 11-4 | MARKET 16.9% | 09:00 median 4.33 | Matchbook 6.00
    DATA: model 22.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 8 Mar Carlisle Hurdle 17f Good To Soft 1/4; 31 Oct Ayr Hurdle 16f Good To Soft 4/8 fig 111
    DATA for: Best recent form figure 111, 9 lb above field average; Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Onehellofalaugh (hrs_17396731751) | 4yo G | 154lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 0/21) | headgear - | last run 308 days | form 1- | MARKET 5.8% | 09:00 median 11.00 | Matchbook 21.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 21 runs, last 14 days; Returns from a 308-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Eroico (hrs_41379457) | 4yo F | 147lb | OR - | draw 0 | jockey Ryan Mania | trainer Martin Todhunter (14d 0/2) | headgear - | last run 18 days | form 63 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 50.00
    DATA: model 3.0% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 1 Aug Hamilton Flat 13.1f Good 6/10; 9 Nov Carlisle Hurdle 17f Good To Soft 6/14 fig 98; 25 Nov Wetherby Hurdle 16f Good 3/8 fig 98
    DATA against: Race comments mention jumping mistakes in 2 of its last 2 runs
- Old Colony (hrs_17395160993) | 4yo G | 154lb | OR - | draw 0 | jockey Brian Hughes | trainer Donald McCain (14d 3/23) | headgear - | last run 15 days | form 3-74 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 46.00
    DATA: model 8.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 9 Nov Carlisle Hurdle 17f Good To Soft 7/14; 28 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 4/8 fig 98
    DATA for: Last-run finishing speed +3.2% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Wicklow Way (hrs_52205307) | 4yo G | 154lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/16) | headgear - | last run 12 days | form 2 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 60.00
    DATA: model 10.2% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 8 Aug Ayr Flat 10f Good 4/12; 30 Oct Newcastle (AW) Flat 10f Standard 4/14 fig 54; 1 Dec Sedgefield Hurdle 17f Good 2/4 fig 104
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly)
- Black Aquila (hrs_17396840223) | 6yo G | 154lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer John Dawson (14d 0/1) | headgear t (1st time) | last run 246 days | form P3343- | MARKET 1.4% | 09:00 median 51.00 | Matchbook 95.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 246-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Abbey Farmer (hrs_17395518742) | 5yo G | 154lb | OR - | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 3/12) | headgear - | last run 26 days | form 8 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 170.00
    DATA: model 2.9% | style Unknown | runs in data 1 | last 3: 17 Nov Carlisle Hurdle 17f Soft 8/10
    DATA for: Trainer 25% wins (3/12), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Office Banter (hrs_64360912) | 4yo G | 154lb | OR - | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 0/10) | headgear - | last run 32 days | form 64 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 190.00
    DATA: model 11.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 May Kelso NH Flat 16.2f Good 6/10; 11 Nov Ayr NH Flat 16f Good 4/6 fig 94
    DATA against: Best recent form figure 94, 8 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Pfingstberg (hrs_33303921) | 6yo G | 154lb | OR - | draw 0 | jockey Joe Williamson | trainer Mark Walford (14d 2/16) | headgear t | last run 8 days | form 66 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 240.00
    DATA: model 2.8% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 5 Oct Pontefract Flat 18f Good 6/6; 28 Nov Doncaster Hurdle 16.5f Good 6/6 fig 87; 5 Dec Wetherby Hurdle 16f Good 6/8 fig 90
    DATA against: Best recent form figure 90, 12 lb below field average; Poor recent finishing positions
- Noble Thistle (hrs_17394721890) | 4yo G | 154lb | OR - | draw 0 | jockey Patrick Wadge | trainer Jackie Stephen (14d 1/6) | headgear - | last run 43 days | form 22-7 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 260.00
    DATA: model 2.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 31 Oct Ayr Hurdle 16f Good To Soft 7/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Mymatemac (hrs_17395164122) | 4yo G | 154lb | OR - | draw 0 | jockey Callum Bewley | trainer Martin Todhunter (14d 0/2) | headgear - | last run 26 days | form U0P | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 1.5% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 9 Nov Carlisle Hurdle 17f Good To Soft 12/14; 17 Nov Carlisle Hurdle 20f Good To Soft PU/14
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs

## 12:32 Carlisle | race_id rac_32307437435 | PricedUp Now With Best Odds Guaranteed Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m4f198y | going Good To Soft | Turf | 7 runners | rating band 0-140 | age 4yo+
DATA pace: Lone leader - Walking On A Dream is the only habitual front-runner and may be allowed an easy lead.
- Kings Champion (hrs_49821618) | 6yo G | 152lb | OR 124 | draw 0 | jockey Harry Cobden | trainer Olly Murphy (14d 9/50) | headgear - | last run 42 days | form 3123-3 | MARKET 47.0% | 09:00 median 1.91 | Matchbook 2.04
    comment: Kings Champion arrives with a solid book of recent form, third last time out, another third two starts back and a second three starts back, and he has run over today's trip and going before. The main risk is his 152 lb burden after 42 days off.
    DATA: model 23.9% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 3 Feb Taunton Hurdle 19f Heavy 2/8; 21 Apr Ffos Las Hurdle 20f Good 3/12; 1 Nov Worcester Chase 20f Good To Soft 3/13 fig 130
    DATA for: Best recent form figure 130, 6 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Walking On A Dream (hrs_38089296) | 7yo G | 151lb | OR 123 | draw 0 | jockey Jack Power(5) | trainer Lucinda Russell & Michael Scudamore (14d 3/36) | headgear - | last run 42 days | form 2812-1 | MARKET 22.2% | 09:00 median 4.00 | Matchbook 4.40
    comment: Winner last time out and a second two starts back, with another win three starts back, he's in cracking recent form and has run over today's trip and going before.
    DATA: model 20.9% | style Leader (led 54% of runs) | runs in data 4 | last 3: 6 Mar Ayr Chase 20.5f Soft 1/3; 22 Apr Perth Chase 20.1f Good 2/7; 1 Nov Carlisle Chase 21f Good 1/4 fig 116
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Best recent form figure 116, 8 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Gamesters Guy (hrs_37807119) | 7yo G | 160lb | OR 132 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 0/21) | headgear t | wind surgery | last run 239 days | form 1522P- | MARKET 10.9% | 09:00 median 8.00 | Matchbook 9.20
    comment: The risks are a 239-day absence, a pulled-up effort last time out and a stable 0/21 lately.
    DATA: model 10.7% | style Held up (led 5% of runs) | runs in data 4 | last 3: 13 Feb Chepstow Chase 19.4f Soft 2/4; 5 Mar Haydock Chase 19.9f Good To Soft 2/2; 18 Apr Ayr Chase 24.1f Heavy PU/11
    DATA for: Official rating 132, 6 lb above field average
    DATA against: Trainer 0 wins from 21 runs, last 14 days; Carries 6 lb more than average; Returns from a 239-day break; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Sean Og (hrs_31022446) | 8yo G | 143lb | OR 115 | draw 0 | jockey Sean Quinlan | trainer Dianne Sayer (14d 0/2) | headgear - | last run 37 days | form 414222 | MARKET 7.0% | 09:00 median 13.00 | Matchbook 14.00
    comment: Sean Og has finished second in each of his last three starts, which is a decent run, but he's yet to turn that into a win since scoring five starts back.
    DATA: model 12.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 24 Sep Perth Chase 23.8f Good 2/9; 22 Oct Carlisle Chase 24.5f Good To Firm 2/5 fig 111; 6 Nov Hexham Chase 20f Good 2/6 fig 114
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 11 lb less than average
    DATA against: Best recent form figure 114, 10 lb below field average; Official rating 115, 11 lb below field average
- Iron Bridge (hrs_24228743) | 10yo G | 164lb | OR 136 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 2/34) | headgear p | last run 24 days | form 231-P5 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 20.00
    comment: Iron Bridge has a win and a second and third in his last five, and he has run over today's trip and going, so his 24-day break is no concern. The main risk is a pulled up two starts back, plus a fifth last time, while carrying 164 lb.
    DATA: model 16.1% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 15 Apr Haydock Chase 25.6f Good 1/7; 14 Oct Ffos Las Chase 24f Soft PU/8; 19 Nov Warwick Chase 24f Soft 5/8 fig 131
    DATA for: Best recent form figure 131, 7 lb above field average; Official rating 136, 10 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Marty McFly (hrs_29327130) | 8yo G | 152lb | OR 124 | draw 0 | jockey Brian Hughes | trainer Sandy Thomson (14d 0/10) | headgear tp | last run 7 days | form 1P-81P | MARKET 4.4% | 09:00 median 21.00 | Matchbook 22.00
    comment: Pulled up last time out and only seven days ago, Marty McFly is hard to fancy on a quick turnaround, though he has won twice in his last five starts, a first two starts back and another five back, and has run over today's trip and going.
    DATA: model 9.1% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 15 Oct Perth Hurdle 16f Soft 8/9; 31 Oct Wetherby Chase 19.5f Good 1/8 fig 123; 6 Dec Kelso Chase 17f Good To Soft PU/8
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Pulled up in 2 of its last 5 jumps runs
- Il Ridoto (hrs_24102631) | 9yo G | 159lb | OR 131 | draw 0 | jockey Danny McMenamin | trainer Henry Hogarth (14d 0/0) | headgear tp | last run 16 days | form 720P-4 | MARKET 3.4% | 09:00 median 26.00 | Matchbook 32.00
    DATA: model 6.9% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 12 Mar Cheltenham Chase 26.3f Good 15/23; 17 Apr Ayr Chase 20.5f Soft PU/9; 27 Nov Doncaster Chase 19f Good 4/6 fig 129
    DATA for: Best recent form figure 129, 5 lb above field average
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs

## 1:02 Carlisle | race_id rac_32307439372 | Pertemps Network Handicap Hurdle Race (Pertemps Hurdle Series Qualifier) (GBB Race)
Hurdle | Class 2 | 3m1f0y | going Good To Soft | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Smugglers Haven, Knomorediamonds). A fair, even gallop is most likely.
- Sanilam (hrs_50590309) | 6yo G | 142lb | OR 125 | draw 0 | jockey Brian Hughes | trainer Sandy Thomson (14d 0/10) | headgear h | wind surgery | last run 42 days | form 411P-4 | MARKET 18.6% | 09:00 median 4.50 | Matchbook 5.20 | CHECK (skip line 4.27)
    comment: Sanilam showed up well enough when fourth last time out, and he has won twice in his last five, but a pulled up two starts back and a 42-day break leave questions.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 20 Mar Musselburgh Hurdle 19.8f Good To Soft 1/10; 17 Apr Ayr Hurdle 21.4f Soft PU/11; 1 Nov Carlisle Hurdle 20f Good To Soft 4/10 fig 127
    DATA for: Best recent form figure 127, 9 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Gillane (hrs_41052725) | 6yo G | 150lb | OR 134 | draw 0 | jockey Shane Fitzgerald | trainer Gavin Cromwell (14d 3/37) | headgear t | last run 28 days | form 321-12 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 6.40
    comment: Gillane's recent form reads well, with a second last time out, and a winner two and three starts back, and he has run on today's going.
    DATA: model 8.1% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 18 Apr Bellewstown NH Flat 17.1f Yielding 1/15; 2 Oct Gowran Park Hurdle 20.2f Good 1/17; 15 Nov Navan (IRE) Hurdle 20f Good To Yielding 2/6 fig 112
    DATA for: Official rating 134, 6 lb above field average; Good recent finishing positions
    DATA against: Best recent form figure 112, 6 lb below field average; Recent figures 22 lb below its current mark (looks high in the weights)
- Nab Wood (hrs_34526184) | 9yo G | 149lb | OR 133 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 3/12) | headgear - | last run 274 days | form 16104- | MARKET 14.4% | 09:00 median 6.00 | Matchbook 6.60
    comment: The main risk is a 274-day absence, with 149 lb to carry.
    DATA: model 8.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 18 Jan Windsor Hurdle 24f Soft 10/15; 14 Mar Uttoxeter Hurdle 23.3f Soft 4/17
    DATA for: Official rating 133, 5 lb above field average; Trainer 25% wins (3/12), last 14 days; Last-run finishing speed +4.0% vs that field (finished strongly)
    DATA against: Returns from a 274-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Tashkhan (hrs_23048564) | 8yo G | 142lb | OR 125 | draw 0 | jockey Sean Quinlan | trainer Brian Ellison (14d 1/13) | headgear - | last run 15 days | form 3534-4 | MARKET 12.4% | 09:00 median 7.00 | Matchbook 7.60
    comment: Tashkhan is consistent, finishing fourth last time out, fourth two starts back and third three starts back, and he returns just 15 days later having run over today's trip and going before. He is yet to win in his last five, so the main risk is that he keeps finding one or two too good.
    DATA: model 6.4% | style Held up (led 4% of runs) | runs in data 9 | last 3: 19 Oct Pontefract Flat 18f Heavy 4/9 fig 91; 7 Nov Doncaster Flat 12f Good To Soft 16/23 fig 73; 28 Nov Newcastle Hurdle 20.5f Good 4/9 fig 125
    DATA for: Best recent form figure 125, 7 lb above field average
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs
- Knomorediamonds (hrs_37987894) | 6yo G | 142lb | OR 123 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 3/36) | headgear - | last run 43 days | form 2431-5 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 10.00
    comment: Knomorediamonds signed off with a fifth last time out after a win two starts back, and he has run over today's trip and going before, though 43 days off the track raises fitness questions.
    DATA: model 9.7% | style Leader (led 29% of runs) | runs in data 4 | last 3: 16 Feb Carlisle Hurdle 17f Good To Soft 3/10; 17 Apr Ayr Hurdle 21.4f Soft 1/11; 31 Oct Ayr Hurdle 24.5f Good To Soft 5/7 fig 117
    DATA for: Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 4 runs
- Iroko (hrs_26861625) | 8yo G | 168lb | OR 152 | draw 0 | jockey Harry Cobden | trainer Oliver Greenall & Josh Guerriero (14d 0/21) | headgear t | last run 246 days | form /2102- | MARKET 9.5% | 09:00 median 9.00 | Matchbook 10.00
    DATA: model 20.6% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 10 Mar Cheltenham Chase 25f Good To Soft 10/22; 11 Apr Aintree Chase 34.3f Good To Soft 2/34
    DATA for: Official rating 152, 24 lb above field average; Last-run finishing speed +9.0% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 21 runs, last 14 days; Carries 22 lb more than average; Returns from a 246-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Royal Gladiator (hrs_52056011) | 5yo G | 142lb | OR 125 | draw 0 | jockey P J O'Hanlon | trainer Ian Patrick Donoghue (14d 1/8) | headgear t (1st time) | last run 28 days | form 2410-8 | MARKET 8.1% | 09:00 median 11.00 | Matchbook 11.50
    comment: Royal Gladiator was eighth last time out and unplaced the start before, so the recent trend is poor, though he did win three starts back and has run on today's going before.
    DATA: model 6.0% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 19 Mar Cork Hurdle 20f Yielding 1/21; 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 10/11; 15 Nov Navan (IRE) Hurdle 21f Good To Yielding 8/16 fig 109
    DATA for: First-time headgear
    DATA against: Best recent form figure 109, 9 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights)
- Smugglers Haven (hrs_35054985) | 7yo M | 142lb | OR 123 | draw 0 | jockey Miss Lily Bradstock(7) | trainer Sara Bradstock (14d 0/2) | headgear - | last run 22 days | form F-1235 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 18.50
    comment: Smugglers Haven showed a fine run of form with a second, third and a win in the spell before a fifth last time out, 22 days ago, so she's drifting the wrong way.
    DATA: model 14.2% | style Leader (led 63% of runs) | runs in data 4 | last 3: 7 Jul Uttoxeter Hurdle 23.3f Good 2/11; 19 Aug Worcester Chase 23f Good 3/6; 21 Nov Ascot Hurdle 24.5f Good To Firm 5/8 fig 119
    DATA for: Good recent finishing positions
- Lihyan (hrs_29226547) | 8yo G | 142lb | OR 123 | draw 0 | jockey Charlie Maggs | trainer Rebecca Menzies (14d 2/20) | headgear h | last run 16 days | form -46056 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 24.00
    comment: The risk is a winless record in his last five, with a sixth last time out, and 142 lb to carry.
    DATA: model 9.2% | style Held up (led 3% of runs) | runs in data 8 | last 3: 24 Oct Cheltenham Hurdle 24f Good 11/19 fig 118; 7 Nov Aintree Hurdle 24.5f Good To Soft 5/14 fig 121; 27 Nov Newbury Hurdle 24.5f Good To Soft 6/13 fig 117
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly)
- Jalisco Star (hrs_32682608) | 8yo M | 142lb | OR 114 | draw 0 | jockey Benjamin Macey(5) | trainer Laura Horsfall (14d 0/4) | headgear t | last run 17 days | form 145-P3 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    comment: Third last time out, but Jalisco Star pulled up two starts back and has won only once in her last five, a fifth start back being the sole victory.
    DATA: model 7.3% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 27 Mar Wetherby Hurdle 24.1f Good 5/6; 11 Oct Chepstow Hurdle 23.6f Good To Soft PU/10; 26 Nov Market Rasen Hurdle 23f Good To Soft 3/9 fig 112
    DATA against: Best recent form figure 112, 6 lb below field average; Official rating 114, 14 lb below field average; Pulled up in 1 of its last 5 jumps runs

## 1:33 Carlisle | race_id rac_32307441309 | John Budden Memorial Handicap Steeple Chase (Go North One Man Series Qualifier) (GBB Race)
Chase | Class 4 | 1m7f207y | going Good To Soft | Turf | 7 runners | rating band 0-110 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Kazar Forez (hrs_40166056) | 6yo G | 165lb | OR 107 | draw 0 | jockey Sean Quinlan | trainer Micky Hammond & Becky Smith (14d 1/15) | headgear - | last run 18 days | form 1113-3 | MARKET 28.4% | 09:00 median 3.25 | Matchbook 3.30 | CHECK (skip line 3.09)
    comment: Kazar Forez arrives with three wins in his last five starts, adding a third last time out and another third two runs back, and he has run over today's trip and going before. Fitness looks fine after 18 days off, but 165 lb is the main risk.
    DATA: model 20.6% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 30 Jan Catterick Hurdle 15.7f Soft 1/5; 6 Mar Ayr Hurdle 20.5f Soft 3/10; 25 Nov Wetherby Chase 15f Good 3/6 fig 106
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Oh Clare (hrs_46892258) | 6yo M | 168lb | OR 110 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 2/34) | headgear t (1st time) | wind surgery | last run 34 days | form /212-3 | MARKET 21.0% | 09:00 median 4.00 | Matchbook 4.80
    comment: Oh Clare arrives in cracking form, third last time out, a second two starts back, a winner three starts back, and she has run on today's going before.
    DATA: model 25.6% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 3 Feb Carlisle Hurdle 19.3f Good To Soft 2/7; 9 Nov Carlisle Chase 20f Good 3/7 fig 107
    DATA for: Official rating 110, 7 lb above field average; Good recent finishing positions; First-time headgear
    DATA against: Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- That One (hrs_39469101) | 7yo G | 163lb | OR 105 | draw 0 | jockey Callum Bewley | trainer James Walton (14d 0/1) | headgear - | last run 14 days | form 69F-71 | MARKET 13.4% | 09:00 median 6.50 | Matchbook 7.40
    comment: The 163 lb burden and a seventh two starts back are the only reservations.
    DATA: model 9.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 21 Feb Newcastle Hurdle 16.9f Good To Soft 9/9; 13 Apr Hexham Chase 15.6f Good F/11; 19 May Hexham Hurdle 20.1f Good 7/10
    DATA against: Last-run finishing speed -2.7% vs that field (faded); Poor recent finishing positions; Fell or unseated in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Great Pepper (hrs_32568620) | 8yo G | 170lb | OR 112 | draw 0 | jockey Leah Noreci(7) | trainer James Moffatt (14d 3/7) | headgear p | last run 43 days | form 62P5-6 | MARKET 11.5% | 09:00 median 7.50 | Matchbook 8.60
    comment: The risk is a patchy recent book of a sixth and a fifth, plus 43 days off and 170 lb.
    DATA: model 10.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 22 Mar Carlisle Chase 15.9f Good To Soft PU/12; 22 Apr Perth Chase 20.1f Good 5/7; 31 Oct Ayr Chase 20.5f Good To Soft 6/10 fig 111
    DATA for: Official rating 112, 9 lb above field average; Trainer 43% wins (3/7), last 14 days
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Canunclecani (hrs_39296523) | 7yo G | 158lb | OR 100 | draw 0 | jockey Patrick Wadge | trainer Jackie Stephen (14d 1/6) | headgear - | last run 300 days | form 02403- | MARKET 10.7% | 09:00 median 8.50 | Matchbook 9.00
    comment: Without a win in his last five starts, Canunclecani is hard to fancy after 300 days off and carrying 158 lb, though a third last time out, and a second four starts back, show he can get involved.
    DATA: model 13.8% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 2 Jan Ayr Hurdle 20.5f Soft 4/11; 29 Jan Ayr Hurdle 24.3f Soft 10/13; 16 Feb Carlisle Chase 20f Good To Soft 3/8
    DATA for: Last-run finishing speed +4.1% vs that field (finished strongly)
    DATA against: Returns from a 300-day break
- Cuzco du Mathan (hrs_24263708) | 8yo G | 146lb | OR 88 | draw 0 | jockey Danny McMenamin | trainer James Moffatt (14d 3/7) | headgear v | last run 26 days | form 4-7833 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 12.50
    comment: Yet to win in his last five starts, Cuzco du Mathan is hard to fancy, though back-to-back thirds latest, the last of them 26 days ago, show he is in decent heart and he has run over today's trip and going before.
    DATA: model 12.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 18 Jul Cartmel Chase 17.3f Good 8/8; 31 Aug Cartmel Chase 17.3f Good To Soft 3/6; 17 Nov Carlisle Chase 16f Good To Soft 3/6
    DATA for: Trainer 43% wins (3/7), last 14 days; Good recent finishing positions; Carries 15 lb less than average
    DATA against: Official rating 88, 15 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Raffles Wonder (hrs_27237546) | 9yo G | 155lb | OR 97 | draw 0 | jockey Rebecca Hitchen(7) | trainer Sam England (14d 4/12) | headgear ht | last run 26 days | form P48-59 | MARKET 6.8% | 09:00 median 13.00 | Matchbook 14.50
    comment: Raffles Wonder has been out of the first four in his last two runs, a ninth last time out and a fifth two starts back, and he is yet to win in recent starts, though 26 days since his last run and prior experience of today's trip and going help.
    DATA: model 7.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 22 Mar Carlisle Chase 15.9f Good To Soft 8/12; 19 May Hexham Chase 15.6f Good 5/5; 17 Nov Carlisle Hurdle 17f Soft 9/10
    DATA for: Trainer 33% wins (4/12), last 14 days; Carries 6 lb less than average
    DATA against: Official rating 97, 6 lb below field average; Pace: steady gallop likely, hard to come from off the pace

## 2:08 Carlisle | race_id rac_32307443246 | PricedUp Boosted Prices Daily Handicap Hurdle Race (Go North Cab On Target Series Qualifier)
Hurdle | Class 5 | 2m3f61y | going Good To Soft | Turf | 12 runners | rating band 0-105 | age 4yo+
DATA pace: Even - Two likely leaders (Devon Skies, Knockeranna Rose). A fair, even gallop is most likely.
- Jack Dempsey (hrs_46974886) | 6yo G | 149lb | OR 86 | draw 0 | jockey Ryan Mania | trainer Ian Duncan (14d 0/2) | headgear - | last run 32 days | form 5-P923 | MARKET 16.0% | 09:00 median 5.00 | Matchbook 5.90 | CHECK (skip line 4.75)
    comment: Third last time out and a second two starts back suggest Jack Dempsey is finding form, and he has run over today's trip after 32 days off, but he is yet to win in his last five and carries 149 lb off 86.
    DATA: model 6.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 7 Jun Perth Hurdle 16.2f Good 9/12; 22 Oct Carlisle Hurdle 20f Good 2/13 fig 84; 11 Nov Ayr Hurdle 19.5f Good 3/10 fig 88
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 86, 6 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Knockeranna Rose (hrs_51800413) | 6yo G | 143lb | OR 80 | draw 0 | jockey Conor Rabbitt(3) | trainer Susan Corbett (14d 0/7) | headgear p (1st time) | last run 26 days | form -40233 | MARKET 14.4% | 09:00 median 5.50 | Matchbook 6.60
    comment: Winless in his last five, Knockeranna Rose has at least been consistent, with a third last time out, another third two starts back and a second three starts back, and he has run over today's trip and going.
    DATA: model 11.1% | style Leader (led 29% of runs) | runs in data 10 | last 3: 2 Oct Hexham Hurdle 20.1f Good 2/6; 22 Oct Carlisle Hurdle 20f Good 3/13 fig 74; 17 Nov Carlisle Hurdle 17f Soft 3/10 fig 84
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 12 lb less than average; First-time headgear
    DATA against: Best recent form figure 84, 6 lb below field average; Official rating 80, 12 lb below field average
- Funny Hunny (hrs_17392037208) | 6yo M | 166lb | OR 103 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 20/91) | headgear - | last run 25 days | form 32/444 | MARKET 13.3% | 09:00 median 6.00 | Matchbook 7.20
    comment: Funny Hunny arrives consistent, with a fourth last time out, a fourth two starts back and a fourth three starts back, and she has run over today's trip and going before after 25 days off.
    DATA: model 6.7% | style Held up (led 8% of runs) | runs in data 3 | last 3: 7 Oct Worcester Hurdle 16f Good 4/12; 22 Oct Ffos Las Hurdle 20f Soft 4/8 fig 94; 18 Nov Ffos Las Hurdle 20f Good To Soft 4/12 fig 90
    DATA for: Official rating 103, 10 lb above field average; Trainer 22% wins (20/91), last 14 days
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs
- Rickety Gate (hrs_21461636) | 11yo G | 149lb | OR 86 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 3/12) | headgear p (1st time) | last run 32 days | form P-7741 | MARKET 11.2% | 09:00 median 7.50 | Matchbook 8.00
    comment: Rickety Gate won last time out, but that sits alongside a fourth two starts back, two sevenths and a pulled up in his last five, so consistency is a worry.
    DATA: model 14.8% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 6 Jun Hexham Hurdle 20.1f Good 7/10; 22 Oct Carlisle Hurdle 20f Good 4/13 fig 81; 11 Nov Ayr Hurdle 19.5f Good 1/10 fig 87
    DATA for: Trainer 25% wins (3/12), last 14 days; Last-run finishing speed +3.5% vs that field (finished strongly); Has won at this trip or further; Carries 6 lb less than average; First-time headgear
    DATA against: Official rating 86, 6 lb below field average; Pulled up in 1 of its last 5 jumps runs; Aged 11, older than most of this field
- Matching Energy (hrs_52236079) | 5yo G | 164lb | OR 101 | draw 0 | jockey Callum Bewley | trainer Daragh Bourke (14d 1/6) | headgear - | last run 34 days | form 852-5F | MARKET 10.1% | 09:00 median 8.00 | Matchbook 9.60
    comment: Matching Energy fell last time out, but he was a fifth two starts back and a second three starts back, and he has run over today's trip and going before.
    DATA: model 8.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 4 Apr Carlisle Hurdle 19.3f Good 2/7; 15 Oct Perth Hurdle 16f Soft 5/9 fig 101; 9 Nov Carlisle Hurdle 19.5f Good To Soft F/10
    DATA for: Best recent form figure 101, 11 lb above field average; Official rating 101, 8 lb above field average
    DATA against: Carries 8 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Loopy Mag (hrs_17394718761) | 5yo G | 168lb | OR 105 | draw 0 | jockey Peter Kavanagh | trainer Joel Parkinson & Sue Smith (14d 1/15) | headgear - | last run 25 days | form P1-33 | MARKET 9.9% | 09:00 median 8.00 | Matchbook 9.80
    comment: Loopy Mag arrives in solid form, third last time out, another third two starts back and a winner three starts back, and he has run on today's going before after a fresh 25-day break.
    DATA: model 7.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 31 Oct Wetherby Hurdle 16f Good 3/6 fig 103; 18 Nov Hexham Hurdle 16f Good To Soft 3/9 fig 106
    DATA for: Best recent form figure 106, 16 lb above field average; Official rating 105, 12 lb above field average; Good recent finishing positions
    DATA against: Carries 12 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Heritier (hrs_27068048) | 9yo G | 142lb | OR 79 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/11) | headgear tp | last run 34 days | form 8476-6 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 14.50
    comment: Heritier has finished sixth in each of his last two outings and is winless in his last five, though he has run over today's trip and going before and returns after 34 days off.
    DATA: model 4.2% | style Held up (led 8% of runs) | runs in data 4 | last 3: 22 Mar Carlisle Hurdle 17f Good To Soft 7/11; 4 Apr Carlisle Hurdle 19.3f Good 6/7; 9 Nov Carlisle Hurdle 17f Good To Soft 6/14 fig 72
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 72, 18 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 79, 14 lb below field average; Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 4 runs
- Dusky Days (hrs_24846549) | 9yo G | 150lb | OR 87 | draw 0 | jockey Leah Noreci(7) | trainer James Moffatt (14d 3/7) | headgear p | last run 16 days | form 868525 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 17.00
    comment: Dusky Days is winless in his last six, with a fifth last time out and a second two starts back the only real highlights among some modest finishes, so he is hard to fancy.
    DATA: model 7.5% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 22 Oct Carlisle Hurdle 20f Good 5/13 fig 80; 7 Nov Kelso Hurdle 21f Good 2/11 fig 88; 27 Nov Doncaster Hurdle 19.5f Good 5/8 fig 82
    DATA for: Trainer 43% wins (3/7), last 14 days; Carries 6 lb less than average
    DATA against: Official rating 87, 6 lb below field average
- Eagle's Cairn (hrs_48644547) | 6yo G | 158lb | OR 95 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 3/18) | headgear - | last run 235 days | form 6PPP5- | MARKET 3.8% | 09:00 median 17.00 | Matchbook 30.00
    comment: Fifth last time out and returning from a long 235-day break, Eagle's Cairn has run over today's trip and going, but he pulled up in three of the previous four and is winless in his last five.
    DATA: model 2.4% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 16 Feb Carlisle Hurdle 19.3f Good To Soft PU/10; 25 Mar Hexham Hurdle 20.1f Soft PU/13; 22 Apr Perth Hurdle 20.2f Good 5/8
    DATA against: Returns from a 235-day break; Pulled up in 3 of its last 4 jumps runs
- Bunker Bay (hrs_26607371) | 7yo G | 158lb | OR 95 | draw 0 | jockey Joshua Thompson(5) | trainer Micky Hammond & Becky Smith (14d 1/15) | headgear t | last run 158 days | form 28-112 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 29.00
    comment: Bunker Bay's recent form reads well, a second last time out and a winner two starts back and again three starts back, and he has run on today's going.
    DATA: model 16.0% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 12 Jun Market Rasen Hurdle 20.6f Good 1/7; 19 Jun Market Rasen Hurdle 20.6f Good 2/10; 8 Jul Catterick Flat 15.9f Good To Firm 3/5
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 158-day break
- Les's Legacy (hrs_23596636) | 9yo G | 154lb | OR 91 | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 0/7) | headgear tp | last run 26 days | form 853U35 | MARKET 3.4% | 09:00 median 23.00 | Matchbook 29.00
    comment: Les's Legacy arrives fit enough after 26 days, with a third two starts back and a fifth last time out, and he has run over today's trip and on this going before. Yet to win in his last six, he carries 154 lb off 91, and that weight is the main risk.
    DATA: model 8.2% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 20 Oct Hexham Hurdle 20f Good UR/9; 7 Nov Kelso Hurdle 21f Good 3/11 fig 92; 17 Nov Carlisle Hurdle 17f Soft 5/10 fig 87
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Devon Skies (hrs_40592188) | 7yo M | 165lb | OR 102 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/14) | headgear - | last run 20 days | form P144-P | MARKET 1.9% | 09:00 median 34.00 | Matchbook 70.00
    comment: The main risk is a pulled-up effort last time out, with 165 lb to carry.
    DATA: model 7.4% | style Leader (led 63% of runs) | runs in data 4 | last 3: 26 Feb Wetherby Hurdle 19.7f Soft 4/6; 4 Apr Carlisle Hurdle 19.3f Good 4/4; 23 Nov Huntingdon Hurdle 19.5f Good PU/10
    DATA for: Official rating 102, 10 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average; Pulled up in 1 of its last 4 jumps runs

## 2:43 Carlisle | race_id rac_32307445183 | PricedUp BOG From 10am Handicap Steeple Chase (Go North Red Rum Series Qualifier)
Chase | Class 5 | 3m2f19y | going Good To Soft | Turf | 11 runners | rating band 0-105 | age 4yo+
DATA pace: Lone leader - No Regrets is the only habitual front-runner and may be allowed an easy lead.
- Cote d'Ange (hrs_50187858) | 5yo G | 160lb | OR 97 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/10) | headgear p | last run 25 days | form 0834-1 | MARKET 24.8% | 09:00 median 3.25 | Matchbook 3.80 | CHECK (skip line 3.09)
    DATA: model 19.0% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 22 Feb Hereford Hurdle 21.7f Soft 3/7; 12 Apr Ffos Las Hurdle 23.9f Good To Soft 4/14; 18 Nov Ffos Las Chase 24f Good To Soft 1/15 fig 90
    DATA for: Official rating 97, 6 lb above field average; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- I See The Sea (hrs_35336091) | 7yo G | 155lb | OR 92 | draw 0 | jockey Ryan Mania | trainer Christopher Kellett (14d 0/0) | headgear b | last run 23 days | form P375-4 | MARKET 12.4% | 09:00 median 6.00 | Matchbook 8.40
    comment: I See The Sea has been winless in his last five, though a fourth last time out and a third four starts back show he is competitive, and he has run over today's trip and going.
    DATA: model 8.7% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 31 Mar Bangor-on-Dee Chase 24.1f Good 7/10; 13 Apr Hexham Chase 24.2f Good 5/14; 20 Nov Catterick Chase 25f Good 4/8 fig 93
    DATA for: Best recent form figure 93, 7 lb above field average
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Redeeming Love (hrs_40786452) | 6yo M | 157lb | OR 94 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/16) | headgear t | last run 18 days | form 733-66 | MARKET 11.8% | 09:00 median 7.50 | Matchbook 7.80
    comment: Redeeming Love has finished sixth in her last two outings and was third three and four starts back, so she is consistent without a win in her last five starts.
    DATA: model 7.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 13 Apr Hexham Chase 24.2f Good 3/14; 9 Nov Carlisle Chase 20f Good 6/7 fig 92; 25 Nov Wetherby Chase 24f Good 6/10 fig 88
    DATA for: Best recent form figure 92, 6 lb above field average
- Cave Hill (hrs_34221117) | 7yo G | 142lb | OR 74 | draw 0 | jockey Charlie Maggs | trainer Ian Duncan (14d 0/2) | headgear tp | last run 43 days | form 939-42 | MARKET 10.6% | 09:00 median 7.50 | Matchbook 9.20
    comment: Cave Hill showed a bit last time with a second, but he is winless in his last five and has a pair of ninths in that sequence, so he is hard to fancy.
    DATA: model 9.8% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 31 Mar Newcastle Chase 20.1f Good To Soft 9/10; 2 May Hexham Chase 20.1f Good 4/13; 31 Oct Ayr Chase 24f Good To Soft 2/11 fig 72
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 72, 14 lb below field average; Official rating 74, 17 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Jet Light (hrs_39431539) | 7yo G | 143lb | OR 80 | draw 0 | jockey Leah Noreci(7) | trainer James Moffatt (14d 3/7) | headgear - | last run 43 days | form 7P/8-5 | MARKET 10.2% | 09:00 median 8.00 | Matchbook 9.40
    comment: Jet Light is winless in his last four, with a fifth last time out, an eighth two starts back and a pulled up three starts back, so he is hard to fancy after 43 days off.
    DATA: model 5.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 13 Apr Hexham Chase 24.2f Good 8/14; 31 Oct Ayr Chase 24f Good To Soft 5/11 fig 78
    DATA for: Trainer 43% wins (3/7), last 14 days; Carries 12 lb less than average
    DATA against: Best recent form figure 78, 8 lb below field average; Official rating 80, 11 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Super Citizen (hrs_17664864) | 12yo G | 158lb | OR 95 | draw 0 | jockey Brian Hughes | trainer Lucinda Hughes (14d 1/2) | headgear p | last run 14 days | form 23-437 | MARKET 9.9% | 09:00 median 8.50 | Matchbook 8.80
    comment: The main risk is a seventh last time out, with 158 lb to carry.
    DATA: model 9.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 2 Oct Hexham Chase 24.2f Good 4/7; 20 Oct Hexham Chase 24f Good 3/8 fig 98; 29 Nov Carlisle Chase 26f Good To Soft 7/9 fig 86
    DATA for: Best recent form figure 98, 12 lb above field average
    DATA against: Aged 12, older than most of this field
- Malayalam (hrs_46013793) | 6yo G | 152lb | OR 89 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 3/36) | headgear p (1st time) | last run 50 days | form /785-3 | MARKET 8.5% | 09:00 median 9.50 | Matchbook 11.50
    comment: Malayalam showed his best form last time with a third, though a fifth and an eighth before that leave him winless in his last four, and 50 days off is a factor.
    DATA: model 5.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 10 Feb Ayr Hurdle 20.5f Soft 8/9; 7 Mar Ayr Hurdle 20.5f Soft 5/7; 24 Oct Kelso Chase 23.5f Good 3/5
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -5.5% vs that field (faded)
- No Regrets (hrs_18311041) | 12yo G | 168lb | OR 105 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 3/12) | headgear p | last run 32 days | form -12346 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 21.00
    comment: No Regrets has finished 1st, 2nd, 3rd, 4th and then sixth last time out, a steady decline across his last five, and he has run over today's trip and going before after 32 days off.
    DATA: model 8.6% | style Leader (led 29% of runs) | runs in data 6 | last 3: 7 Sep Perth Chase 23.8f Good 3/4; 10 Oct Hexham Chase 24.2f Good 4/9; 11 Nov Ayr Chase 24f Good 6/6 fig 101
    DATA for: Best recent form figure 101, 15 lb above field average; Official rating 105, 14 lb above field average; Trainer 25% wins (3/12), last 14 days; Pace: may get an uncontested lead
    DATA against: Carries 13 lb more than average; Aged 12, older than most of this field
- Ballin Bay (hrs_33205123) | 8yo G | 167lb | OR 104 | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 2/20) | headgear p | last run 19 days | form 1117-8 | MARKET 4.0% | 09:00 median 17.00 | Matchbook 30.00
    comment: Ballin Bay won three on the spin before a seventh two starts back and an eighth last time out, yet he's back after 19 days and has run over today's trip and going before.
    DATA: model 15.1% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 19 Mar Sedgefield Chase 26.3f Good 1/3; 4 Apr Carlisle Hurdle 25f Good 7/10; 24 Nov Southwell Hurdle 20.5f Good 8/15
    DATA for: Official rating 104, 13 lb above field average; Has won at this trip or further
    DATA against: Carries 12 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Croagh Patrick (hrs_22790782) | 11yo G | 142lb | OR 72 | draw 0 | jockey Sean Quinlan | trainer Gillian Boanas (14d 0/2) | headgear b | last run 14 days | form 5564U5 | MARKET 1.9% | 09:00 median 51.00 | Matchbook 55.00
    comment: Croagh Patrick is winless in his last six, with a fifth last time out and an unseated two starts back among a string of mid-division finishes, so he's hard to fancy under 142 lb.
    DATA: model 4.6% | style Held up (led 3% of runs) | runs in data 9 | last 3: 20 Oct Hexham Chase 24f Good 4/8 fig 66; 6 Nov Hexham Chase 24f Good UR/7; 29 Nov Carlisle Chase 26f Good To Soft 5/9 fig 65
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 66, 20 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 72, 19 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Wasdell Dundalk (hrs_18602626) | 11yo G | 163lb | OR 100 | draw 0 | jockey Peter Kavanagh | trainer Lisa Harrison (14d 0/3) | headgear - | last run 14 days | form 2P46P8 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 160.00
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 8 | last 3: 24 Sep Perth Chase 23.8f Good 6/9; 17 Nov Carlisle Hurdle 24.5f Soft PU/11; 29 Nov Carlisle Chase 24.5f Good To Soft 8/10
    DATA for: Official rating 100, 9 lb above field average
    DATA against: Poor recent finishing positions; Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs

## 3:18 Carlisle | race_id rac_32307447120 | Merry Christmas Mares' Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m1f0y | going Good To Soft | Turf | 11 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 3 of 11 runners.
- Jezebel Eyes (hrs_17395626171) | 4yo F | 156lb | OR - | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/10) | headgear - | last run 287 days | form 1- | MARKET 37.6% | 09:00 median 2.25 | Matchbook 2.42
    comment: Winner last time out in her only recent start, Jezebel Eyes returns after 287 days off and looks unexposed, with scope to progress. She carries 156 lb, and the long absence is the question on her return.
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 287-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Ilians Way (hrs_17396843352) | 4yo F | 156lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 20/91) | headgear - | last run 231 days | form 1- | MARKET 33.0% | 09:00 median 2.50 | Matchbook 2.80
    comment: Ilians Way won last time out in her only recent start, but returns after 231 days off the track and carries 156 lb. She is lightly raced and unexposed, so there could be more to come, though the long break is worth noting.
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (20/91), last 14 days
    DATA against: Returns from a 231-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Watch Me Dance (hrs_17396847524) | 5yo M | 156lb | OR - | draw 0 | jockey Brian Hughes | trainer Lucinda Hughes (14d 1/2) | headgear - | last run - days | form - | MARKET 8.2% | 09:00 median 9.25 | Matchbook 12.50
    comment: Watch Me Dance is an unexposed mare with no recorded form, so this is a debut and the profile is a blank page with scope to improve. She carries 156 lb, and she is yet to win.
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Pether's Daisy (hrs_17391473988) | 4yo F | 156lb | OR - | draw 0 | jockey Callum Bewley | trainer Ewan Whillans (14d 0/10) | headgear - | last run 64 days | form 3 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 23.00
    comment: The main risk is the 156 lb she carries, and she is yet to win in her recent form.
    DATA: model 15.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 10 Oct Hexham NH Flat 16.2f Good 3/6
    DATA for: Last-run finishing speed +6.3% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Coulter's Candy (hrs_17396842309) | 4yo F | 156lb | OR - | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 3/18) | headgear - | last run - days | form - | MARKET 3.5% | 09:00 median 21.00 | Matchbook 32.00
    comment: Coulter's Candy is an unraced filly with no form to assess, so she is a complete unknown and could easily improve. She carries 156 lb on her debut, and any ability remains to be shown.
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sogann's Secret (hrs_17396846481) | 4yo F | 156lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer John Dawson (14d 0/1) | headgear - | last run - days | form - | MARKET 3.2% | 09:00 median 26.00 | Matchbook 30.00
    comment: Unexposed filly with no recorded form to go on, so she arrives a blank canvas and open to improvement.
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Braw Lass (hrs_17396841266) | 4yo F | 156lb | OR - | draw 0 | jockey Dominic Hislop(7) | trainer N. W. Alexander (14d 3/18) | headgear - | last run - days | form - | MARKET 2.9% | 09:00 median 29.00 | Matchbook 34.00
    comment: Unraced and open to improvement, Braw Lass is a blank canvas on debut with no form to go on, so she remains thoroughly unexposed. She carries 156 lb, and there is plenty of scope for her to progress from here.
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Orderoferyn (hrs_17396845438) | 4yo F | 156lb | OR - | draw 0 | jockey P J O'Hanlon | trainer Ian Patrick Donoghue (14d 1/8) | headgear - | last run 22 days | form 43 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 50.00
    comment: Lightly raced and open to improvement, Orderoferyn arrives fresh from a third last time out, and a fourth two starts back, only 22 days ago. She is yet to win in that short spell and carries 156 lb, so there may still be more to come.
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Angela's Rose (hrs_17395536473) | 4yo F | 156lb | OR - | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 0/7) | headgear - | last run 25 days | form 4 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 65.00
    DATA: model 6.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 18 Nov Hexham NH Flat 16f Good To Soft 4/7 fig 96
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lady Dynamo (hrs_17396844395) | 4yo F | 156lb | OR - | draw 0 | jockey Danny McMenamin | trainer Daragh Bourke (14d 1/6) | headgear h (1st time) | last run - days | form - | MARKET 1.8% | 09:00 median 34.00 | Matchbook 100.00
    comment: Lady Dynamo is unexposed on her debut, with no form to judge her by and plenty of scope to improve. She carries 156 lb, so this is one to learn from before drawing firm conclusions.
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Tee Zee Dee (hrs_17394656181) | 4yo F | 156lb | OR - | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/14) | headgear - | last run 44 days | form 6 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 460.00
    comment: The main risk is that she is yet to win in her recent form.
    DATA: model 6.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 30 Oct Uttoxeter NH Flat 16f Good 6/8 fig 82
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
