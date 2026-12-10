# Card review packet: Newcastle, 2026-12-10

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
{"meeting": "newcastle", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:45 Newcastle | race_id rac_32307104271 | Download The At The Races App Conditional Jockeys' Handicap Hurdle Race
Hurdle | Class 5 | 2m0f190y | going Good | Turf | 10 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Travis Wheatley is the only habitual front-runner and may be allowed an easy lead.
- Travis Wheatley (hrs_41346277) | 6yo G | 168lb | OR 100 | draw 0 | jockey Jack Power | trainer Adam Nicol (14d 3/12) | headgear p | last run 23 days | form 13-837 | MARKET 32.7% | 09:00 median 2.63 | Matchbook 2.86
    comment: Travis Wheatley has two thirds in his last five, one two starts back and another four starts back, and he has run over today's trip and going, while 23 days since his last run keeps him fresh. The risk is a seventh last time out and a hefty 168 lb.
    DATA: model 10.9% | style Leader (led 43% of runs) | runs in data 7 | last 3: 24 May Kelso Hurdle 20.9f Good 8/12; 24 Oct Kelso Hurdle 16f Good 3/6 fig 100; 17 Nov Carlisle Hurdle 17f Soft 7/16 fig 92
    DATA for: Best recent form figure 100, 12 lb above field average; Official rating 100, 10 lb above field average; Trainer 25% wins (3/12), last 14 days; Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Imperial Trooper (hrs_40919445) | 4yo G | 168lb | OR 100 | draw 0 | jockey Luke Scott(3) | trainer Jennie Candlish (14d 9/29) | headgear - | last run 17 days | form 5333 | MARKET 16.3% | 09:00 median 5.00 | Matchbook 6.00
    comment: Imperial Trooper has been placed in each of his last three starts, third last time out, third two starts back and a third three starts back, and returns fresh after 17 days. He has run over today's trip and going, and his yard is in form, though he is yet to win in that spell.
    DATA: model 14.8% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 25 Jul Chester Flat 12.3f Good 8/10; 7 Oct Sedgefield Hurdle 16.8f Good 3/9; 23 Nov Huntingdon Hurdle 16f Good 3/11 fig 103
    DATA for: Best recent form figure 103, 15 lb above field average; Official rating 100, 10 lb above field average; Trainer 31% wins (9/29), last 14 days; Good recent finishing positions
    DATA against: Carries 10 lb more than average
- Donegal (hrs_43002680) | 4yo G | 167lb | OR 99 | draw 0 | jockey Daire McConville(3) | trainer Charlie Longsdon (14d 6/12) | headgear - | last run 17 days | form 27-4 | MARKET 14.1% | 09:00 median 5.50 | Matchbook 7.20
    comment: Fit after 17 days off, Donegal was a second three starts back and a fourth last time out, and he has run over today's trip and going before.
    DATA: model 10.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 12 Jan Hereford Hurdle 16.2f Soft 7/14; 23 Nov Huntingdon Hurdle 16f Good 4/8 fig 96
    DATA for: Best recent form figure 96, 8 lb above field average; Official rating 99, 9 lb above field average; Trainer 50% wins (6/12), last 14 days
    DATA against: Carries 9 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Born Like Me (hrs_50936081) | 5yo G | 158lb | OR 90 | draw 0 | jockey Oscar Palmer(3) | trainer Joel Parkinson & Sue Smith (14d 2/14) | headgear - | last run 14 days | form 0-5426 | MARKET 8.8% | 09:00 median 9.50 | Matchbook 11.00
    comment: Sixth last time out after a second two starts back, he's yet to win in his last five and is fresh enough off a 14-day break, with experience of today's trip and going.
    DATA: model 13.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 12 Jun Market Rasen Hurdle 20.6f Good 4/7; 20 Jul Cartmel Hurdle 22.1f Good 2/9; 26 Nov Market Rasen Hurdle 20.5f Good To Soft 6/10 fig 78
    DATA against: Best recent form figure 78, 10 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Last-run finishing speed -2.1% vs that field (faded)
- Snapaudaciaheros (hrs_412652912) | 6yo M | 151lb | OR 83 | draw 0 | jockey Benjamin Macey | trainer Rebecca Menzies (14d 2/29) | headgear tv | last run 13 days | form P17358 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 16.50
    comment: Beaten into eighth last time out and a fifth the run before, Snapaudaciaheros has been going the wrong way since a third three starts back, which makes her hard to fancy off 151 lb. On the plus side, she is back quickly after 13 days and has run over today's trip and going before.
    DATA: model 9.4% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 20 Oct Hexham Hurdle 16f Good 3/10 fig 87; 3 Nov Sedgefield Hurdle 17f Good 5/11 fig 80; 27 Nov Doncaster Hurdle 19.5f Good 8/8
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Carries 7 lb less than average
    DATA against: Official rating 83, 7 lb below field average; Last-run finishing speed -5.9% vs that field (faded)
- National Question (hrs_29509676) | 6yo G | 152lb | OR 84 | draw 0 | jockey Joshua Thompson | trainer Adam Nicol (14d 3/12) | headgear p | last run 13 days | form 16-587 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 19.00
    comment: In his favour, he won five starts back, has run over today's trip and going, and is fresh enough after 13 days, though 152 lb is a lot to carry.
    DATA: model 9.5% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 13 Jun Hexham Hurdle 16.2f Good 5/10; 27 Oct Newcastle Hurdle 17f Good 8/10; 27 Nov Musselburgh Hurdle 20f Soft 7/8
    DATA for: Trainer 25% wins (3/12), last 14 days; Has won at this trip or further; Carries 6 lb less than average
    DATA against: Official rating 84, 6 lb below field average
- Betteryouthanme (hrs_41190149) | 6yo G | 161lb | OR 93 | draw 0 | jockey William Shanahan | trainer R. Mike Smith (14d 0/7) | headgear - | last run 161 days | form 5-3135 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 19.00
    comment: Betteryouthanme has a solid recent profile, a third two starts back and a winner three starts back, and has run over today's trip and going, but he's coming back after 161 days off and was only fifth last time out.
    DATA: model 17.2% | style Prominent (led 8% of runs) | runs in data 7 | last 3: 7 Jun Perth Hurdle 16.2f Good 1/12; 21 Jun Hexham Hurdle 16.2f Good 3/10; 2 Jul Perth Hurdle 20.2f Good 5/10
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 161-day break
- Jeepydoff Meel (hrs_29523151) | 8yo G | 142lb | OR 72 | draw 0 | jockey Dominic Hislop(5) | trainer Lisa Harrison (14d 0/3) | headgear - | last run 22 days | form 49-R44 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 20.00
    comment: Without a win in his last five, Jeepydoff Meel is hard to fancy, though back-to-back fourths and a refusal and a ninth before that sum up an unreliable profile.
    DATA: model 6.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 29 Aug Cartmel Hurdle 17.2f Good RR/11; 30 Oct Uttoxeter Hurdle 16f Good 4/10 fig 68; 18 Nov Hexham Hurdle 20f Good To Soft 4/9 fig 68
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 68, 20 lb below field average; Official rating 72, 18 lb below field average
- Jedhi Knight (hrs_50339793) | 4yo G | 152lb | OR 84 | draw 0 | jockey Tom Midgley | trainer Paul Midgley (14d 0/2) | headgear - | last run 22 days | form 378-96 | MARKET 3.7% | 09:00 median 23.00 | Matchbook 26.00
    comment: Jedhi Knight is winless in his last five, with a sixth last time out following a ninth, an eighth and a seventh, and a third five starts back is his best recent effort.
    DATA: model 4.4% | style Held up (led 3% of runs) | runs in data 9 | last 3: 30 Aug Beverley Flat 16.1f Heavy 4/7; 20 Oct Hexham Hurdle 16f Good 9/10 fig 78; 18 Nov Hexham Hurdle 20f Good To Soft 6/10 fig 80
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 80, 8 lb below field average; Official rating 84, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 4 runs
- Jolyjump (hrs_38188808) | 7yo G | 160lb | OR 92 | draw 0 | jockey Ben Smith(3) | trainer R. Mike Smith (14d 0/7) | headgear p | last run 11 days | form 48-974 | MARKET 2.5% | 09:00 median 34.00 | Matchbook 46.00
    comment: The risk is a winless run in his last five, with 160 lb on his back.
    DATA: model 3.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 24 Sep Perth Hurdle 20.2f Good 9/12; 31 Oct Ayr Hurdle 16f Good To Soft 7/9 fig 89; 29 Nov Carlisle Hurdle 19.5f Good To Soft 4/9 fig 72

## 1:15 Newcastle | race_id rac_32307106208 | Sky Sports Racing Sky 415 Maiden Hurdle Race (Go North Night Nurse Series Qualifier) (GBB Race)
Hurdle | Class 4 | 2m0f190y | going Good | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Kaldoun des Rocs, Twentysixsoldiers). A fair, even gallop is most likely.
- Chisum (hrs_49757722) | 6yo G | 158lb | OR 109 | draw 0 | jockey William Shanahan(5) | trainer Jennie Candlish (14d 9/29) | headgear - | last run 23 days | form 9/43-2 | MARKET 37.0% | 09:00 median 2.25 | Matchbook 2.50
    DATA: model 12.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Nov Carlisle Hurdle 17f Soft 2/16 fig 107
    DATA for: Best recent form figure 107, 4 lb above field average; Trainer 31% wins (9/29), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Kaldoun des Rocs (hrs_50556499) | 4yo G | 158lb | OR 115 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 24/94) | headgear ht | last run 19 days | form /33-52 | MARKET 23.6% | 09:00 median 3.50 | Matchbook 3.90
    DATA: model 28.4% | style Leader (led 38% of runs) | runs in data 2 | last 3: 25 Oct Market Rasen Hurdle 16.5f Good To Soft 5/11; 21 Nov Huntingdon Hurdle 16f Good 2/13 fig 107
    DATA for: Best recent form figure 107, 4 lb above field average; Trainer 26% wins (24/94), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Twentysixsoldiers (hrs_17395517699) | 4yo G | 158lb | OR - | draw 0 | jockey Sean Quinlan | trainer Billy Aprahamian (14d 0/0) | headgear - | last run 21 days | form 3-4 | MARKET 21.6% | 09:00 median 3.75 | Matchbook 4.40
    DATA: model 5.6% | style Leader (led 57% of runs) | runs in data 1 | last 3: 19 Nov Warwick Hurdle 16f Soft 4/15 fig 109
    DATA for: Best recent form figure 109, 6 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Vino Victrix (hrs_22568434) | 8yo G | 158lb | OR - | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 4/44) | headgear - | last run 496 days | form /- | MARKET 6.5% | 09:00 median 12.00 | Matchbook 16.50
    DATA: model 6.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 496-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Avide (hrs_47531491) | 4yo G | 158lb | OR - | draw 0 | jockey Brian Hughes | trainer Donald McCain (14d 3/30) | headgear t (1st time) | wind surgery | last run 34 days | form 4 | MARKET 4.3% | 09:00 median 19.00 | Matchbook 23.00
    DATA: model 3.6% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 6 Nov Aintree Hurdle 17f Good To Soft 4/4
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -12.8% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Red Savannah (hrs_17396664999) | 4yo F | 151lb | OR - | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 3/23) | headgear - | last run 579 days | form - | MARKET 2.0% | 09:00 median 67.00 | Matchbook 50.00
    DATA: model 6.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 579-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Pedro The Poet (hrs_58347534) | 5yo G | 158lb | OR - | draw 0 | jockey Callum Bewley | trainer Nicky Richards (14d 2/14) | headgear - | last run 23 days | form 60-7 | MARKET 1.6% | 09:00 median 32.50 | Matchbook 220.00
    DATA: model 18.2% | style Held up (led 3% of runs) | runs in data 10 | last 3: 23 Sep Redcar Flat 7f Good 2/12; 16 Oct Redcar Flat 10f Good 3/14 fig 70; 17 Nov Carlisle Hurdle 17f Soft 7/9
    DATA for: Good recent finishing positions
- Forbidden Cargo (hrs_17395067123) | 5yo G | 158lb | OR - | draw 0 | jockey Tom Midgley(3) | trainer Mark Walford (14d 2/19) | headgear h (1st time) | last run 11 days | form P7 | MARKET 1.0% | 09:00 median 201.00 | Matchbook 110.00
    DATA: model 2.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 6 Nov Hexham Hurdle 20f Good PU/9; 29 Nov Carlisle Hurdle 19.5f Good To Soft 7/8
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Icy Glen (hrs_57758428) | 5yo G | 158lb | OR - | draw 0 | jockey Peter Kavanagh | trainer Joel Parkinson & Sue Smith (14d 2/14) | headgear - | last run 28 days | form 60-6 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 170.00
    DATA: model 4.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 12 Nov Market Rasen Hurdle 16.5f Good To Soft 6/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Who's The Goat (hrs_65642563) | 6yo G | 158lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Micky Hammond & Becky Smith (14d 2/17) | headgear - | last run 16 days | form UP | MARKET 0.8% | 09:00 median 126.00 | Matchbook 200.00
    DATA: model 4.1% | style Held up (led 5% of runs) | runs in data 5 | last 3: 26 Sep Ripon Flat 12f Good 6/9; 13 Nov Sedgefield Hurdle 17f Good UR/7; 24 Nov Southwell Hurdle 16f Good PU/12
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 2 jumps runs; Pulled up in 1 of its last 2 jumps runs
- Beluga Lagoon (hrs_17395001414) | 4yo G | 158lb | OR - | draw 0 | jockey Mr Thomas Easterby(7) | trainer Tim Easterby (14d 1/14) | headgear - | last run 12 days | form U156 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 320.00
    DATA: model 7.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 6 Nov Hexham Hurdle 20f Good 5/9; 28 Nov Newcastle Hurdle 17f Good 6/10 fig 88
    DATA against: Best recent form figure 88, 15 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 1:45 Newcastle | race_id rac_32307110082 | Follow @AtTheRaces On X 'Chasing Excellence' Beginners' Steeple Chase (GBB Race)
Chase | Class 3 | 3m | going Good | Turf | 4 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Carlenrig (hrs_47807109) | 6yo G | 159lb | OR 138 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 24/94) | headgear - | last run 22 days | form /21F-2 | MARKET 68.4% | 09:00 median 1.36 | Matchbook 1.42
    comment: Carlenrig comes here in cracking nick, second last time out and a winner three starts back, with only a fall in between blotting the copybook.
    DATA: model 21.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Jan Doncaster Hurdle 24.4f Soft F/12; 18 Nov Ffos Las Chase 16f Good To Soft 2/4 fig 126
    DATA for: Best recent form figure 126, 10 lb above field average; Official rating 138, 16 lb above field average; Trainer 26% wins (24/94), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs; Fell or unseated in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Lawrenny (hrs_38073987) | 7yo G | 159lb | OR 121 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 9/29) | headgear p | last run 16 days | form /P5-43 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 7.80
    comment: Lawrenny steps up on a third last time out, with a fourth and a fifth before that, and returns just 16 days later with a yard firing at 9 from 29 in the last fortnight and previous experience on today's going. The risk is that he is yet to win in recent starts and carries 159 lb.
    DATA: model 20.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 31 Mar Newcastle Hurdle 20.3f Good To Soft 5/6; 9 May Hexham Hurdle 20.1f Good To Soft 4/12; 24 Nov Southwell Hurdle 16f Good 3/8 fig 118
    DATA for: Trainer 31% wins (9/29), last 14 days
    DATA against: First run over fences in our data
- Green Angel (hrs_51185890) | 5yo G | 159lb | OR 113 | draw 0 | jockey J. J. Slevin | trainer S. R. B. Crawford (14d 0/9) | headgear t | last run 29 days | form /443-4 | MARKET 11.2% | 09:00 median 8.00 | Matchbook 9.20
    comment: Green Angel has been consistent, finishing fourth last time out, a third two starts back, and a fourth in each of the two runs before that, and he has run over today's trip and going before. Fresh enough after 29 days, he is yet to win in his last four, and the 159 lb burden is the main risk.
    DATA: model 33.8% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 10 Feb Ayr Hurdle 20.5f Soft 4/9; 17 Apr Ayr Hurdle 16f Soft 3/8; 11 Nov Ayr Chase 24f Good 4/6 fig 110
    DATA against: Best recent form figure 110, 6 lb below field average; Official rating 113, 9 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Joltin N Jiving (hrs_40786627) | 6yo G | 159lb | OR 116 | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 3/30) | headgear - | last run 17 days | form 52-43U | MARKET 6.7% | 09:00 median 12.50 | Matchbook 16.50
    comment: Joltin N Jiving has been consistent before his latest unseating, with a third two starts back, a fourth three runs ago and a second four starts back, and he has run on today's going. Yet to win in his last five, he must bounce back after that unseated rider last time.
    DATA: model 24.4% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 4 Jun Uttoxeter Chase 20.9f Good 4/5; 1 Nov Carlisle Chase 21f Good 3/4 fig 111; 23 Nov Bangor-on-Dee Chase 24f Good To Soft UR/12
    DATA against: Best recent form figure 111, 5 lb below field average; Official rating 116, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs

## 2:15 Newcastle | race_id rac_32307108145 | Follow @attheraces On Instagram Handicap Hurdle Race (Go North Cab On Target Series Qualifier)
Hurdle | Class 4 | 2m4f62y | going Good | Turf | 8 runners | rating band 0-115 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Evaluation (hrs_20662383) | 8yo G | 167lb | OR 114 | draw 0 | jockey Brian Hughes | trainer Adam Nicol (14d 3/12) | headgear t | last run 4 days | form 24-232 | MARKET 39.9% | 09:00 median 2.25 | Matchbook 2.20
    DATA: model 15.5% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 4 Oct Kelso Hurdle 20.9f Good To Firm 2/7; 14 Oct Wetherby Hurdle 19.5f Good To Firm 3/5 fig 109; 6 Dec Kelso Hurdle 22.5f Good 2/16 fig 117
    DATA for: Best recent form figure 117, 12 lb above field average; Official rating 114, 6 lb above field average; Trainer 25% wins (3/12), last 14 days; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Double Digits (hrs_32682636) | 8yo G | 164lb | OR 111 | draw 0 | jockey Joshua Thompson(5) | trainer Ann Hamilton (14d 0/4) | headgear - | last run 23 days | form -22533 | MARKET 15.7% | 09:00 median 5.50 | Matchbook 6.20
    comment: Double Digits arrives consistent, with a third last time out, a third two starts back and a second five starts back, and he has run on today's going before after a 23-day break.
    DATA: model 19.1% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 2 Oct Hexham Hurdle 16.2f Good 5/7; 18 Oct Sedgefield Hurdle 17f Good 3/9 fig 111; 17 Nov Carlisle Hurdle 17f Soft 3/16 fig 109
    DATA for: Best recent form figure 111, 6 lb above field average; Good recent finishing positions
- El Gavilan (hrs_47773922) | 5yo G | 163lb | OR 110 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 24/94) | headgear - | last run 15 days | form 15P-55 | MARKET 13.6% | 09:00 median 6.00 | Matchbook 7.40
    comment: El Gavilan has finished a fifth last time out, and a fifth two starts back, with a win five starts back his only success in recent runs; he has run over today's trip and going and is fresh enough after 15 days.
    DATA: model 15.2% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 12 Apr Ffos Las Hurdle 20f Good To Soft PU/10; 22 Oct Ffos Las Hurdle 24f Soft 5/8 fig 104; 25 Nov Wetherby Hurdle 19.5f Good 5/9 fig 110
    DATA for: Best recent form figure 110, 5 lb above field average; Trainer 26% wins (24/94), last 14 days; Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Vanilla Dancer (hrs_35596610) | 7yo M | 155lb | OR 102 | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 2/9) | headgear - | last run 20 days | form -49613 | MARKET 8.4% | 09:00 median 9.50 | Matchbook 12.50
    comment: Vanilla Dancer arrives fresh from a third last time out, and a winner two starts back, after 20 days off, and she has run over today's trip and going before.
    DATA: model 9.0% | style Midfield (led 23% of runs) | runs in data 9 | last 3: 29 Sep Sedgefield Hurdle 19.9f Good 6/8; 22 Oct Carlisle Hurdle 20f Good 1/13 fig 99; 20 Nov Catterick Hurdle 25.5f Good 3/8 fig 99
    DATA for: Trainer 22% wins (2/9), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 99, 6 lb below field average; Official rating 102, 6 lb below field average
- Largy Meadow (hrs_55061580) | 6yo G | 148lb | OR 95 | draw 0 | jockey Ben Smith(5) | trainer R. Mike Smith (14d 0/7) | headgear t | last run 29 days | form 2P-296 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 14.00
    comment: Largy Meadow is hard to fancy after a sixth last time out and a ninth two starts back, and he is winless in his last five, with a pulled up in that run.
    DATA: model 8.4% | style Held up (led 5% of runs) | runs in data 9 | last 3: 14 May Perth Hurdle 20.2f Good To Soft 2/6; 7 Jun Perth Hurdle 16.2f Good 9/12; 11 Nov Ayr Hurdle 19.5f Good 6/10 fig 90
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 90, 15 lb below field average; Official rating 95, 13 lb below field average; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Just Call Me Lucy (hrs_37774611) | 8yo M | 161lb | OR 108 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/19) | headgear - | last run 258 days | form 42515- | MARKET 6.7% | 09:00 median 13.00 | Matchbook 14.50
    comment: The risk is a 258-day absence and 161 lb on her back.
    DATA: model 18.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 27 Jan Newcastle Hurdle 20.3f Soft 5/7; 26 Feb Wetherby Hurdle 19.7f Soft 1/6; 27 Mar Wetherby Hurdle 21.3f Good 5/16
    DATA for: Last-run finishing speed +4.7% vs that field (finished strongly)
    DATA against: Returns from a 258-day break
- Flaming Norman (hrs_58196530) | 5yo G | 157lb | OR 104 | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 3/12) | headgear - | last run 40 days | form 940P-5 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 27.00
    comment: Flaming Norman was fifth last time out but pulled up two starts back, and he is yet to win in his last five outings.
    DATA: model 2.4% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 21 Feb Newcastle Hurdle 16.9f Good To Soft 11/12; 14 Mar Newcastle Hurdle 16.9f Good To Soft PU/9; 31 Oct Ayr Hurdle 16f Good To Soft 5/8 fig 104
    DATA for: Trainer 25% wins (3/12), last 14 days
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Glen Road (hrs_40394452) | 7yo G | 170lb | OR 117 | draw 0 | jockey Peter Kavanagh | trainer Joel Parkinson & Sue Smith (14d 2/14) | headgear - | last run 44 days | form 642P-P | MARKET 3.7% | 09:00 median 19.00 | Matchbook 34.00
    comment: The risk is two pulled-up runs in a row, and he carries 170 lb after 44 days off.
    DATA: model 12.4% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 7 Mar Sandown Chase 20.1f Soft 2/5; 21 Mar Kelso Chase 21.6f Good To Soft PU/10; 27 Oct Bangor-on-Dee Chase 20.5f Good To Soft PU/13
    DATA for: Official rating 117, 9 lb above field average
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs; First run over hurdles in our data

## 2:45 Newcastle | race_id rac_32307112019 | Free Race Replays On attheraces.com Handicap Steeple Chase (Go North Monet's Garden Series Qualifier) (GBB Race)
Chase | Class 4 | 2m4f19y | going Good | Turf | 10 runners | rating band 0-120 | age 4yo+
DATA pace: Strong pace - 4 habitual front-runners (Diamond Dealer, Tanking Along, Move With The Beat, Looking Splendid). A contested lead should set things up for horses coming from behind.
- Irish Champ (hrs_39996481) | 6yo G | 163lb | OR 115 | draw 0 | jockey J. J. Slevin | trainer S. R. B. Crawford (14d 0/9) | headgear ht | last run 237 days | form 43272- | MARKET 23.1% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    comment: Runs well without cracking it, with a second last time out and a third and another second in his last five, and he has run over today's trip and going before.
    DATA: model 12.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 23 Feb Ayr Hurdle 19.5f Soft 2/5; 17 Mar Down Royal Hurdle 20.4f Good To Yielding 7/19; 17 Apr Ayr Hurdle 24.3f Soft 2/15
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 237-day break; First run over fences in our data
- Diamond Dealer (hrs_34252841) | 7yo G | 170lb | OR 122 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 24/94) | headgear t | last run 47 days | form 1P21-5 | MARKET 19.0% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 18.0% | style Leader (led 79% of runs) | runs in data 3 | last 3: 26 Feb Wetherby Chase 24.2f Soft 2/6; 21 Mar Kelso Chase 21.6f Good To Soft 1/10; 24 Oct Cheltenham Chase 25f Good To Soft 5/9 fig 113
    DATA for: Official rating 122, 8 lb above field average; Trainer 26% wins (24/94), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs; Pace: likely to be taken on for the lead
- Looking Splendid (hrs_32911074) | 8yo G | 163lb | OR 115 | draw 0 | jockey Ryan Mania | trainer Gary Rutherford (14d 0/5) | headgear - | last run 12 days | form 12-314 | MARKET 14.5% | 09:00 median 6.00 | Matchbook 6.60
    comment: Looking Splendid has won twice in his last five starts, a first two starts back and another five back, and ran a fourth last time out only 12 days ago, yet carrying 163 lb he is hard to fancy.
    DATA: model 11.4% | style Leader (led 54% of runs) | runs in data 5 | last 3: 24 May Kelso Chase 21.6f Good 3/5; 5 Nov Newcastle Chase 20f Good 1/5 fig 108; 28 Nov Newcastle Chase 20f Soft 4/9 fig 111
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: likely to be taken on for the lead
- Tanking Along (hrs_38979192) | 7yo G | 166lb | OR 118 | draw 0 | jockey Brian Hughes | trainer Patrick Neville (14d 1/4) | headgear tp | last run 40 days | form 225114 | MARKET 10.8% | 09:00 median 8.00 | Matchbook 9.00
    DATA: model 18.0% | style Leader (led 63% of runs) | runs in data 9 | last 3: 29 Sep Sedgefield Chase 21.1f Good 1/4; 15 Oct Perth Chase 20f Soft 1/8 fig 113; 31 Oct Wetherby Chase 19.5f Good 4/8 fig 115
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: likely to be taken on for the lead
- Always A Reason (hrs_34073158) | 7yo G | 154lb | OR 106 | draw 0 | jockey Danny McMenamin | trainer Rebecca Menzies (14d 2/29) | headgear t | wind surgery | last run 252 days | form 11525- | MARKET 10.7% | 09:00 median 8.00 | Matchbook 9.00
    comment: Returning after 252 days off, Always A Reason was beaten into fifth last time out, and that long absence plus carrying 154 lb makes him hard to fancy.
    DATA: model 9.6% | style Held up (led 3% of runs) | runs in data 5 | last 3: 21 Feb Newcastle Chase 16.3f Good To Soft 5/6; 21 Mar Kelso Chase 21.6f Good To Soft 2/10; 2 Apr Kelso Chase 23.4f Good 5/8
    DATA for: Has won at this trip or further; Carries 8 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 106, 8 lb below field average; Returns from a 252-day break
- Hombre de Guerra (hrs_33644842) | 8yo G | 166lb | OR 118 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 4/44) | headgear t | last run 34 days | form 863-43 | MARKET 9.4% | 09:00 median 9.00 | Matchbook 10.50
    comment: Third last time out, and a fourth two starts back, show Hombre de Guerra heading the right way, and he has run over today's trip and going before.
    DATA: model 12.1% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 17 Apr Ayr Chase 20.5f Soft 3/9; 15 Oct Perth Chase 20f Soft 4/8 fig 117; 6 Nov Hexham Chase 20f Good 3/6 fig 117
    DATA for: Good recent finishing positions
- Move With The Beat (hrs_34745928) | 7yo G | 164lb | OR 116 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/12) | headgear t | last run 20 days | form 11-152 | MARKET 5.6% | 09:00 median 15.00 | Matchbook 18.00
    comment: Runner-up last time out and a winner three starts back, four starts back and five starts back, he arrives fresh enough after 20 days and has run over today's trip and going.
    DATA: model 6.3% | style Leader (led 63% of runs) | runs in data 7 | last 3: 13 May Newton Abbot Chase 21f Good 1/4; 3 Oct Fontwell Chase 19.5f Good 5/6; 20 Nov Catterick Chase 25f Good 2/4 fig 113
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Pace: likely to be taken on for the lead
- Geryville (hrs_20049841) | 10yo G | 162lb | OR 114 | draw 0 | jockey Conor O'Farrell | trainer Micky Hammond & Becky Smith (14d 2/17) | headgear b | last run 26 days | form 135-85 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 46.00
    comment: Geryville has run over today's trip and on the going before, and he arrives fresh off a 26-day break after a win five starts back and a third four starts back, though two fifths and an eighth since temper the case, and 162 lb is a hefty burden.
    DATA: model 4.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 11 Apr Newcastle Chase 20.1f Good 5/5; 31 Oct Wetherby Chase 19.5f Good 8/8; 14 Nov Wetherby Chase 19.5f Good 5/5
    DATA against: Aged 10, older than most of this field
- Tommys Law (hrs_34253688) | 7yo G | 148lb | OR 100 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 4/44) | headgear t | last run 23 days | form 22P/UP | MARKET 2.7% | 09:00 median 29.00 | Matchbook 44.00
    comment: Tommys Law is hard to fancy after pulling up last time out, unseating two starts back and pulling up three starts back, though he was second four and five starts back and has run on today's going.
    DATA: model 4.4% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 15 Oct Perth Chase 20f Soft UR/8; 17 Nov Carlisle Chase 16f Good To Soft PU/6
    DATA for: Carries 14 lb less than average
    DATA against: Official rating 100, 14 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs; Fell or unseated in 1 of its last 2 jumps runs; Pulled up in 1 of its last 2 jumps runs
- Twoshotsoftequila (hrs_23596622) | 9yo G | 166lb | OR 118 | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 2/29) | headgear - | last run 278 days | form 11/PP- | MARKET 1.6% | 09:00 median 41.00 | Matchbook 90.00
    comment: The risk is a 278-day absence after two pulled-up efforts.
    DATA: model 3.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 14 Feb Haydock Chase 19.9f Good To Soft PU/11; 7 Mar Ayr Chase 20.5f Soft PU/6
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Returns from a 278-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 2 of its last 2 jumps runs

## 3:15 Newcastle | race_id rac_32307113956 | Free Bets On attheraces.com Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m0f190y | going Good | Turf | 11 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 2 of 11 runners.
- Timberwacker (hrs_17396223810) | 5yo G | 156lb | OR - | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/14) | headgear - | last run - days | form - | MARKET 21.7% | 09:00 median 3.75 | Matchbook 4.20 | CHECK (skip line 3.56)
    comment: Timberwacker is an unraced gelding with no form to go on, so he is completely unexposed and open to improvement.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- I'll Start Monday (hrs_17395340389) | 4yo G | 156lb | OR - | draw 0 | jockey Conor O'Farrell | trainer John Dawson (14d 0/4) | headgear - | last run 27 days | form 2 | MARKET 17.3% | 09:00 median 4.50 | Matchbook 5.60
    comment: I'll Start Monday finished second last time out and is fresh enough after 27 days, while he has run on today's going before.
    DATA: model 7.0% | style Unknown | runs in data 1 | last 3: 13 Nov Southwell NH Flat 16f Good 2/7 fig 104
    DATA for: Best recent form figure 104, 7 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Maliko des Pins (hrs_17394131552) | 4yo G | 156lb | OR - | draw 0 | jockey Brian Hughes | trainer Lucinda Hughes (14d 1/2) | headgear - | last run 49 days | form 3 | MARKET 16.3% | 09:00 median 5.00 | Matchbook 5.80
    comment: The main risk is a 49-day absence, which could leave him short of peak fitness.
    DATA: model 8.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Oct Carlisle NH Flat 17f Good 3/5 fig 105
    DATA for: Best recent form figure 105, 8 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- York Hall (hrs_17396192520) | 4yo G | 156lb | OR - | draw 0 | jockey J. J. Slevin | trainer S. R. B. Crawford (14d 0/9) | headgear - | last run - days | form - | MARKET 13.4% | 09:00 median 6.50 | Matchbook 7.00
    comment: York Hall is unexposed with no recorded form to go on, so he arrives a blank canvas and open to improvement. He carries 156 lb on what looks a stiff introduction, and he is one to learn from.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Master Jo (hrs_17396221724) | 4yo G | 156lb | OR - | draw 0 | jockey Toby Wynne | trainer Oliver Greenall & Josh Guerriero (14d 3/25) | headgear - | last run - days | form - | MARKET 12.9% | 09:00 median 6.70 | Matchbook 7.20
    comment: Master Jo is an unraced gelding with no form to go on, so he is entirely unexposed and open to improvement.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sometouch (hrs_17396191477) | 4yo G | 156lb | OR - | draw 0 | jockey Sean Quinlan | trainer Daragh Bourke (14d 1/7) | headgear - | last run - days | form - | MARKET 7.1% | 09:00 median 12.00 | Matchbook 13.50
    comment: Sometouch is an unraced debutant with no form to go on, so he's an unexposed type who could easily improve. He shoulders 156 lb on that first start, and there is plenty to learn about him.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Milano Lady (hrs_57504363) | 5yo M | 149lb | OR - | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 3/16) | headgear - | last run 29 days | form 3-2 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 32.00
    comment: Milano Lady arrives in good heart, a second last time out and a third two starts back, and she has run over today's trip and going before, so the profile fits. The one concern is that she is yet to win in her last two starts.
    DATA: model 6.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 11 Nov Ayr NH Flat 16f Good 2/6 fig 83
    DATA for: Last-run finishing speed +3.4% vs that field (finished strongly)
    DATA against: Best recent form figure 83, 14 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Cashmere Baby (hrs_17396722364) | 4yo G | 156lb | OR - | draw 0 | jockey Callum Bewley | trainer Ewan Whillans (14d 1/15) | headgear - | last run - days | form - | MARKET 3.0% | 09:00 median 23.00 | Matchbook 42.00
    comment: Cashmere Baby is an unraced gelding with no recorded form to lean on, so he's completely unexposed and open to improvement. He carries 156 lb on debut, and there's plenty to learn about him.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Le Sebliarno (hrs_17396724450) | 5yo G | 156lb | OR - | draw 0 | jockey Joshua Thompson(5) | trainer Micky Hammond & Becky Smith (14d 2/17) | headgear - | last run - days | form - | MARKET 2.3% | 09:00 median 38.50 | Matchbook 42.00
    comment: Le Sebliarno is unexposed with no recorded form to go on, so this gelding's debut is a step into the unknown. He carries 156 lb, and with so little known he looks open to improvement.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Fleet Street Flyer (hrs_52710399) | 5yo G | 156lb | OR - | draw 0 | jockey Nathan Moscrop | trainer David Thompson (14d 1/8) | headgear - | last run 576 days | form 4- | MARKET 1.5% | 09:00 median 51.00 | Matchbook 95.00
    comment: The one concern is a 576-day absence, so fitness is a real question.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 576-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Delta Lion (hrs_17396723407) | 4yo G | 156lb | OR - | draw 0 | jockey Oscar Palmer(5) | trainer Andrew Crook (14d 0/2) | headgear - | last run - days | form - | MARKET 1.1% | 09:00 median 67.00 | Matchbook 200.00
    comment: Delta Lion is a blank canvas on his debut, with no recorded form to lean on, so he's wholly unexposed and open to improvement. He carries 156 lb, and he's yet to win, so there's plenty to learn about him.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
