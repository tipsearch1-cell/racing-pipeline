# Card review packet: Musselburgh, 2026-12-07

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
{"meeting": "musselburgh", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:45 Musselburgh | race_id rac_32306829217 | Download The BetGoodwin Betting App Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m3f171y | going Good To Soft | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Lone leader - Timefortom is the only habitual front-runner and may be allowed an easy lead.
- Ballydine Boy (hrs_59186575) | 5yo G | 158lb | OR - | draw 0 | jockey Kevin Brogan | trainer Olly Murphy (14d 13/54) | headgear - | last run 25 days | form 614-12 | MARKET 49.2% | 09:00 median 1.80 | Matchbook 1.89
    DATA: model 22.2% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 26 Mar Clonmel NH Flat 16f Soft 4/8; 21 Oct Worcester NH Flat 16f Good To Soft 1/6 fig 111; 12 Nov Market Rasen Hurdle 16.5f Good To Soft 2/10 fig 109
    DATA for: Best recent form figure 111, 10 lb above field average; Trainer 24% wins (13/54), last 14 days; Good recent finishing positions
- Timefortom (hrs_49110453) | 6yo G | 158lb | OR 111 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 4/38) | headgear - | last run 75 days | form 22P5-4 | MARKET 19.0% | 09:00 median 4.33 | Matchbook 5.20
    DATA: model 21.6% | style Leader (led 54% of runs) | runs in data 3 | last 3: 15 Jan Newcastle Hurdle 20.3f Good To Soft PU/16; 23 Apr Perth Hurdle 20.2f Good 5/9; 23 Sep Perth Hurdle 20.2f Good 4/12
    DATA for: Official rating 111, 5 lb above field average; Pace: may get an uncontested lead
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Largy Silver (hrs_17395664762) | 5yo G | 158lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Jessica Bedi (14d 0/11) | headgear t | last run 17 days | form 1-2 | MARKET 15.4% | 09:00 median 5.00 | Matchbook 6.80
    DATA: model 5.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Nov Catterick Hurdle 19.5f Good 2/6 fig 106
    DATA for: Best recent form figure 106, 4 lb above field average
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Bohemond Antioch (hrs_45856041) | 5yo G | 158lb | OR 112 | draw 0 | jockey Brian Hughes | trainer Donald McCain (14d 3/31) | headgear - | last run 20 days | form 22U7-3 | MARKET 12.9% | 09:00 median 6.00 | Matchbook 8.20
    DATA: model 25.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 17 Apr Ayr Hurdle 16f Soft 7/8; 17 Nov Carlisle Hurdle 17f Soft 3/9 fig 106
    DATA for: Best recent form figure 106, 4 lb above field average; Official rating 112, 6 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Hopeless Dancer (hrs_56338324) | 5yo G | 158lb | OR 94 | draw 0 | jockey Harry Reed | trainer Tim Reed (14d 0/0) | headgear - | last run 20 days | form 232-8P | MARKET 2.4% | 09:00 median 29.00 | Matchbook 60.00
    DATA: model 13.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 Nov Hexham Hurdle 20f Good 8/9 fig 83; 17 Nov Carlisle Hurdle 24.5f Soft PU/11
    DATA against: Best recent form figure 83, 18 lb below field average; Official rating 94, 12 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Effortless (hrs_61684623) | 4yo G | 158lb | OR - | draw 0 | jockey Ben Smith(5) | trainer R. Mike Smith (14d 0/2) | headgear - | last run 26 days | form 38-8 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 300.00
    DATA: model 7.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Apr Perth NH Flat 16.2f Good 8/11; 11 Nov Ayr Hurdle 16f Good 8/10
    DATA against: Last-run finishing speed -2.9% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Countryman Joe (hrs_52526502) | 6yo G | 158lb | OR - | draw 0 | jockey Callum Bewley | trainer Jane Walton (14d 0/0) | headgear - | last run 238 days | form 68P0- | MARKET 0.3% | 09:00 median 151.00 | Matchbook 1000.00
    DATA: model 2.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 13 Feb Kelso NH Flat 16.2f Heavy 8/9; 25 Mar Hexham Hurdle 20.1f Soft PU/13; 13 Apr Hexham Hurdle 16.2f Good 11/11
    DATA against: Last-run finishing speed -6.1% vs that field (faded); Poor recent finishing positions; Returns from a 238-day break; Race comments mention jumping mistakes in 2 of its last 2 runs; Pulled up in 1 of its last 2 jumps runs
- Hackley Bay (hrs_63971124) | 4yo G | 158lb | OR - | draw 0 | jockey Ryan Mania | trainer R. Mike Smith (14d 0/2) | headgear - | last run 207 days | form 0-0 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 1000.00
    DATA: model 2.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Apr Perth NH Flat 16.2f Good 10/11; 14 May Perth Hurdle 16.2f Good To Soft 10/13
    DATA against: Returns from a 207-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 1:15 Musselburgh | race_id rac_32306831154 | BetGoodwin Best Odds Guaranteed Novices' Limited Handicap Hurdle Race
Hurdle | Class 5 | 1m7f124y | going Good To Soft | Turf | 13 runners | rating band 0-95 | age 3yo+
DATA pace: Lone leader - Captain Ted is the only habitual front-runner and may be allowed an easy lead.
- Junkyard Dog (hrs_45855180) | 4yo G | 156lb | OR 84 | draw 0 | jockey Brian Hughes | trainer Iain Jardine (14d 1/14) | headgear v | last run 30 days | form 45067- | MARKET 23.7% | 09:00 median 3.25 | Matchbook 3.90 | CHECK (skip line 3.09)
    comment: Junkyard Dog is winless in his last five, with a seventh last time out and a sixth two starts back, though he has run over today's trip and going and returns after 30 days off.
    DATA: model 18.4% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 3 Sep Newcastle Flat 10.2f Standard 4/9; 1 Oct Newcastle Flat 12.4f Standard 2/11; 7 Nov Southwell (AW) Flat 16.5f Standard 4/10 fig 69
- Cheap Sandwiches (hrs_50906093) | 5yo G | 153lb | OR 81 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 2/16) | headgear p (1st time) | last run 13 days | form 45-569 | MARKET 21.3% | 09:00 median 3.75 | Matchbook 4.40
    comment: The 153 lb burden is the reservation.
    DATA: model 6.4% | style Held up (led 4% of runs) | runs in data 6 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 5/10; 29 Oct Stratford Hurdle 16.5f Good To Soft 6/9; 24 Nov Southwell Hurdle 16f Good 9/14 fig 69
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Best recent form figure 69, 16 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 81, 6 lb below field average
- Curious Mrs Fox (hrs_36454278) | 5yo M | 157lb | OR 85 | draw 0 | jockey Joshua Thompson(5) | trainer David Thompson (14d 1/8) | headgear - | last run 34 days | form 423224 | MARKET 9.8% | 09:00 median 8.00 | Matchbook 9.40
    comment: Curious Mrs Fox is yet to win in her last six starts, though she has been placed in four of them, including a second two starts back, and she has run over today's trip and going.
    DATA: model 20.1% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 24 Sep Perth Hurdle 16.2f Good 2/9; 18 Oct Sedgefield Hurdle 20f Good 2/8 fig 85; 3 Nov Sedgefield Hurdle 20f Good 4/11 fig 87
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly); Good recent finishing positions
- Rupert The Prince (hrs_50036413) | 4yo G | 153lb | OR 81 | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 2/23) | headgear tp | last run 20 days | form 8-25 | MARKET 8.1% | 09:00 median 9.00 | Matchbook 12.00
    comment: Lightly raced and yet to win, Rupert The Prince was fifth last time out after a second two starts back, and returns after 20 days off. He looks unexposed and open to improvement, carrying 153 lb off an official mark of 81.
    DATA: model 7.7% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 8 Jun Pontefract Flat 17.1f Good 12/12; 4 Jul Carlisle Flat 17.2f Good 5/6; 17 Nov Carlisle Hurdle 17f Soft 5/9
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 81, 6 lb below field average
- Miss Arabella (hrs_32567794) | 8yo M | 160lb | OR 88 | draw 0 | jockey Patrick Wadge | trainer Sandy Thomson (14d 0/7) | headgear - | last run 30 days | form 237/78 | MARKET 6.1% | 09:00 median 12.00 | Matchbook 16.00
    comment: Miss Arabella is winless in her last five, with an eighth last time out and a pair of sevenths before that, though a third and a second sit further back in the form. She has run over today's trip and going and returns after 30 days, but 160 lb is a hefty burden.
    DATA: model 3.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 15 Oct Perth Hurdle 16f Soft 7/9 fig 90; 7 Nov Kelso Hurdle 21f Good 8/11 fig 83
    DATA for: Best recent form figure 90, 5 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Luna Grace (hrs_57686972) | 4yo F | 166lb | OR 94 | draw 0 | jockey Gregor Walkingshaw(7) | trainer Lucinda Russell & Michael Scudamore (14d 4/38) | headgear - | last run 64 days | form 33-333 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 16.00
    comment: Luna Grace has finished third in each of her last five starts, a model of consistency, and she has run over today's trip and on this going before.
    DATA: model 10.8% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 24 May Kelso Hurdle 16.2f Good 3/9; 7 Sep Perth Hurdle 16.2f Good 3/4; 4 Oct Kelso Hurdle 16.2f Good To Firm 3/3
    DATA for: Official rating 94, 7 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Captain Ted (hrs_52709293) | 5yo G | 163lb | OR 91 | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 1/7) | headgear p (1st time) | last run 41 days | form 7283-5 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 16.00
    comment: The risk is that he's winless in his last five and carries 163 lb after 41 days off.
    DATA: model 5.3% | style Leader (led 57% of runs) | runs in data 1 | last 3: 27 Oct Newcastle Hurdle 17f Good 5/6 fig 102
    DATA for: Best recent form figure 102, 17 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); First-time headgear; Pace: may get an uncontested lead
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lecanvey Lady (hrs_17393085423) | 5yo M | 158lb | OR 86 | draw 0 | jockey Ryan Mania | trainer Martin Todhunter (14d 0/4) | headgear p | last run 20 days | form P-6P45 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 18.50
    comment: Lecanvey Lady has shown a bit more lately, a fifth last time out and a fourth two starts back after being pulled up before that, and she's fresh enough after 20 days.
    DATA: model 2.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 22 Oct Carlisle Hurdle 17f Good PU/13; 5 Nov Newcastle Hurdle 20.5f Good 4/8 fig 91; 17 Nov Carlisle Hurdle 17f Soft 5/10
    DATA for: Best recent form figure 91, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped)
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Paragon (hrs_43637041) | 4yo G | 156lb | OR 84 | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 0/6) | headgear p | last run 41 days | form 4-6447 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 20.00
    comment: Paragon is winless in his last five, finishing seventh last time out after a fourth two starts back and another fourth three starts back, and he returns after 41 days off.
    DATA: model 10.9% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 28 May Market Rasen Hurdle 16.6f Good 4/7; 9 Jun Southwell Hurdle 15.8f Good 4/11; 27 Oct Newcastle Hurdle 17f Good 7/10 fig 73
    DATA against: Best recent form figure 73, 12 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Veer (hrs_36036763) | 5yo G | 166lb | OR 94 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/11) | headgear ht | last run 541 days | form 433- | MARKET 2.7% | 09:00 median 21.00 | Matchbook 50.00
    comment: The one concern is a 541-day absence, which leaves fitness the big question under 166 lb.
    DATA: model 5.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 94, 7 lb above field average
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 7 lb more than average; Returns from a 541-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Argentum (hrs_39061393) | 4yo F | 155lb | OR 83 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/3) | headgear - | last run 46 days | form 9-57 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 48.00
    comment: Lightly raced and yet to win, Argentum has finished a seventh last time out, a fifth two starts back and a ninth three starts back, so she remains unexposed with scope for progress. She returns after 46 days off and carries 155 lb.
    DATA: model 3.1% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 4 Jul Leicester Flat 10f Good To Firm 8/10; 10 Oct Hexham Hurdle 16.2f Good 5/9; 22 Oct Carlisle Hurdle 17f Good 7/13
- Barrakilla Vage (hrs_40225108) | 7yo G | 161lb | OR 89 | draw 0 | jockey Derek Fox | trainer Stuart Coltherd (14d 0/7) | headgear h | last run 231 days | form 544P6- | MARKET 1.9% | 09:00 median 34.00 | Matchbook 70.00
    comment: Without a win in his last five, Barrakilla Vage has at least been in the first six in four of them, including a sixth last time out, and he has run over today's trip and going before. Against that, he returns after 231 days off and carries 161 lb from an official mark of 89.
    DATA: model 4.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 25 Mar Hexham Hurdle 16.2f Soft PU/9; 20 Apr Kelso Hurdle 18.1f Good 6/9
    DATA against: Last-run finishing speed -4.6% vs that field (faded); Returns from a 231-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Zebra Star (hrs_30123352) | 6yo M | 157lb | OR 85 | draw 0 | jockey Ben Smith(5) | trainer R. Mike Smith (14d 0/2) | headgear ht | last run 26 days | form 697 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 160.00
    comment: Zebra Star is hard to fancy, having finished seventh last time out, with a ninth and a sixth before that, and she is winless in her last three starts.
    DATA: model 1.9% | style Held up (led 4% of runs) | runs in data 9 | last 3: 23 Sep Perth Hurdle 16.2f Good 6/10; 15 Oct Perth Hurdle 16f Soft 9/9; 11 Nov Ayr Hurdle 16f Good 7/10
    DATA against: Last-run finishing speed -2.3% vs that field (faded); Poor recent finishing positions

## 1:45 Musselburgh | race_id rac_32306833091 | Jamieson Novices' Handicap Steeple Chase (Go North Forgive 'N Forget Series Qualifier) (GBB Race)
Chase | Class 4 | 2m4f68y | going Good To Soft | Turf | 5 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - Jentobello is the only habitual front-runner and may be allowed an easy lead.
- Jentobello (hrs_51557646) | 6yo G | 156lb | OR 109 | draw 0 | jockey Brian Hughes | trainer Iain Jardine (14d 1/14) | headgear b | last run 41 days | form 3-4213 | MARKET 26.2% | 09:00 median 3.50 | Matchbook 3.60 | CHECK (skip line 3.32)
    DATA: model 23.8% | style Leader (led 43% of runs) | runs in data 4 | last 3: 15 Sep Uttoxeter Hurdle 19.9f Good 2/9; 4 Oct Kelso Hurdle 20.9f Good To Firm 1/3; 27 Oct Newcastle Hurdle 17f Good 3/6 fig 110
    DATA for: Best recent form figure 110, 4 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: First run over fences in our data
- Triple Crown Ted (hrs_49111132) | 6yo G | 160lb | OR 113 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 4/38) | headgear - | last run 234 days | form 14127- | MARKET 23.7% | 09:00 median 3.75 | Matchbook 4.10
    comment: The risk is a 234-day absence and a seventh last time out.
    DATA: model 23.5% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 13 Feb Kelso Hurdle 16.2f Heavy 1/9; 7 Mar Ayr Hurdle 16f Soft 2/7; 17 Apr Ayr Hurdle 16f Soft 7/15
    DATA for: Good recent finishing positions
    DATA against: Returns from a 234-day break; First run over fences in our data
- Kientzheim (hrs_46295074) | 6yo M | 162lb | OR 115 | draw 0 | jockey Richie McLernon | trainer Ben Haslam (14d 0/8) | headgear - | last run 28 days | form 35P441 | MARKET 19.6% | 09:00 median 4.33 | Matchbook 5.10
    DATA: model 20.4% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 29 Aug Cartmel Chase 17.3f Good 4/5; 7 Oct Sedgefield Chase 16.4f Good 4/4; 9 Nov Carlisle Chase 20f Good 1/7 fig 111
    DATA for: Best recent form figure 111, 5 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Jericoacoara (hrs_34623190) | 7yo G | 158lb | OR 111 | draw 0 | jockey Danny McMenamin | trainer Micky Hammond & Becky Smith (14d 2/20) | headgear - | last run 23 days | form 322-15 | MARKET 17.3% | 09:00 median 5.00 | Matchbook 5.80
    comment: Jericoacoara makes plenty of appeal, having won two starts back and finished in the frame in three of his other recent runs, and he has run over today's trip and going before. The main risk is the 158 lb he carries, after a fifth last time out.
    DATA: model 16.6% | style Held up (led 5% of runs) | runs in data 5 | last 3: 20 Apr Kelso Hurdle 22.7f Good 2/11; 6 May Kelso Hurdle 22.7f Good 1/5; 14 Nov Wetherby Hurdle 21.5f Good 5/6 fig 107
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -2.3% vs that field (faded); First run over fences in our data
- Le Coup d'Envoi (hrs_51272760) | 5yo G | 156lb | OR 109 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 2/16) | headgear t | last run 53 days | form 448-33 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.80
    comment: Yet to win in his last five, Le Coup d'Envoi has been thereabouts with a third last time out and another third two starts back, but 53 days off and a 156 lb burden make him hard to fancy.
    DATA: model 15.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 15 Oct Perth Hurdle 20f Soft 3/8 fig 95
    DATA against: Best recent form figure 95, 11 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on

## 2:15 Musselburgh | race_id rac_32306835028 | BetGoodwin Money Back Nose Losers Handicap Hurdle Race
Hurdle | Class 5 | 2m7f180y | going Good To Soft | Turf | 14 runners | rating band 0-105 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Scottish Dancer, Benefit Ben, Junior des Mottes). A contested lead should set things up for horses coming from behind.
- Lester Mail (hrs_47033070) | 5yo G | 160lb | OR 97 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 2/16) | headgear t | last run 30 days | form 54-432 | MARKET 16.8% | 09:00 median 4.50 | Matchbook 5.60 | CHECK (skip line 4.27)
    comment: Lester Mail arrives in rising form, second last time out and third the run before, and he has run on today's going before. Yet to win in his last five starts, though, so finding that final gear off 160 lb is the main risk.
    DATA: model 10.9% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 6 May Kelso Hurdle 20.9f Good 4/8; 20 Oct Hexham Hurdle 20f Good 3/9 fig 94; 7 Nov Kelso Hurdle 21f Good 2/11 fig 96
    DATA for: Best recent form figure 96, 13 lb above field average; Official rating 97, 9 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Local Derby (hrs_41378456) | 6yo G | 167lb | OR 104 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 2/16) | headgear p (1st time) | last run 245 days | form 91U11- | MARKET 16.5% | 09:00 median 4.50 | Matchbook 5.90
    comment: Local Derby has won three of his last five, including last time out and two starts back, and has run over today's trip and going before.
    DATA: model 17.1% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 22 Feb Fontwell Hurdle 21.7f Heavy UR/7; 17 Mar Exeter Hurdle 23.1f Good To Soft 1/17; 6 Apr Plumpton Hurdle 25f Good 1/6
    DATA for: Official rating 104, 16 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Carries 14 lb more than average; Returns from a 245-day break; Fell or unseated in 1 of its last 4 jumps runs
- Anamanda (hrs_27751696) | 7yo M | 143lb | OR 80 | draw 0 | jockey Dominic Hislop(7) | trainer N. W. Alexander (14d 2/16) | headgear - | last run 37 days | form 542-04 | MARKET 13.1% | 09:00 median 6.00 | Matchbook 7.20
    comment: Winless in her last five, Anamanda was fourth last time out 37 days ago, and a second three starts back is her best finish in that spell.
    DATA: model 5.7% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 20 Mar Musselburgh Hurdle 23.8f Good To Soft 2/6; 23 Sep Perth Hurdle 23.9f Good 10/12; 31 Oct Ayr Hurdle 24.5f Good To Soft 4/12 fig 79
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 79, 4 lb below field average; Official rating 80, 8 lb below field average
- Billable Grant (hrs_24228603) | 9yo G | 149lb | OR 86 | draw 0 | jockey Brian Hughes | trainer Jackie Stephen (14d 0/4) | headgear - | last run 30 days | form 405-21 | MARKET 10.0% | 09:00 median 7.50 | Matchbook 9.40
    comment: Billable Grant arrives a last-time-out winner, with a second two starts back, and he has run over today's trip and going before, but carrying 149 lb off an official 86 after 30 days off looks a big ask.
    DATA: model 6.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 22 Oct Carlisle Hurdle 20f Good 2/13 fig 78; 7 Nov Kelso Hurdle 21f Good 1/11 fig 84
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Out On Her Own (hrs_51618630) | 6yo M | 142lb | OR 77 | draw 0 | jockey Conor O'Farrell | trainer Dianne Sayer (14d 0/1) | headgear - | last run 24 days | form 2545F2 | MARKET 9.2% | 09:00 median 8.00 | Matchbook 10.50
    comment: Out On Her Own is winless in her last six, though she was second last time out, 24 days ago, and has run over today's trip and going before.
    DATA: model 5.9% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 18 Jul Cartmel Chase 17.3f Good 5/8; 18 Oct Sedgefield Chase 21f Good F/7; 13 Nov Southwell Chase 24.5f Good 2/5 fig 75
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 75, 8 lb below field average; Official rating 77, 11 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Benefit Ben (hrs_30454466) | 8yo G | 158lb | OR 95 | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 3/8) | headgear b | last run 30 days | form 60F4-0 | MARKET 8.9% | 09:00 median 9.00 | Matchbook 10.50
    comment: Unplaced last time out and a fourth two starts back, Benefit Ben is winless in recent starts, though he has run over today's trip and going and returns after 30 days off.
    DATA: model 7.3% | style Leader (led 72% of runs) | runs in data 5 | last 3: 19 Mar Sedgefield Chase 21.1f Good F/11; 2 Apr Kelso Chase 21.6f Good 4/10; 7 Nov Kelso Hurdle 21f Good 11/11 fig 87
    DATA for: Official rating 95, 7 lb above field average; Trainer 38% wins (3/8), last 14 days
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Fell or unseated in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Scottish Dancer (hrs_29890063) | 7yo G | 168lb | OR 105 | draw 0 | jockey Harry Reed | trainer Tim Reed (14d 0/0) | headgear p | last run 54 days | form 0-3122 | MARKET 7.4% | 09:00 median 9.50 | Matchbook 13.50
    comment: Scottish Dancer arrives in cracking form, runner-up last time out and again two starts back, with a win three starts back, and he has run over today's trip. The risk is a 54-day absence, while 168 lb is a hefty burden.
    DATA: model 15.9% | style Leader (led 72% of runs) | runs in data 7 | last 3: 8 Sep Bangor-on-Dee Hurdle 23.1f Good 1/8; 2 Oct Hexham Hurdle 23.3f Good 2/5; 14 Oct Wetherby Hurdle 24f Good To Firm 2/8 fig 102
    DATA for: Best recent form figure 102, 19 lb above field average; Official rating 105, 17 lb above field average; Good recent finishing positions
    DATA against: Carries 15 lb more than average; Pace: likely to be taken on for the lead
- Reflection of You (hrs_37701342) | 7yo M | 153lb | OR 90 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 4/38) | headgear p | last run 25 days | form P13-48 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 18.00
    comment: Reflection of You has a win four starts back and a third and a fourth in the last five, but she was eighth last time out 25 days ago, and she has run over today's trip and going before.
    DATA: model 6.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Feb Musselburgh Hurdle 23.8f Good To Soft 3/8; 24 Sep Perth Hurdle 23.9f Good 4/9; 12 Nov Market Rasen Hurdle 23f Good To Soft 8/8
- Lunar Contact (hrs_29622495) | 8yo G | 155lb | OR 92 | draw 0 | jockey Miss Rebekah Duffy(7) | trainer Susan Corbett (14d 0/6) | headgear tp | last run 31 days | form 162U-U | MARKET 3.6% | 09:00 median 19.00 | Matchbook 32.00
    comment: The risk is obvious, as he unseated his rider in each of his last two outings and carries 155 lb.
    DATA: model 4.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Mar Catterick Chase 25.2f Good 2/7; 13 Apr Hexham Chase 24.2f Good UR/7; 6 Nov Hexham Chase 24f Good UR/7
    DATA against: Fell or unseated in 2 of its last 3 jumps runs; First run over hurdles in our data
- Junior des Mottes (hrs_34457038) | 7yo G | 149lb | OR 86 | draw 0 | jockey Ben Smith(5) | trainer Leonard Kerr (14d 0/0) | headgear p | last run 20 days | form 132-3P | MARKET 3.1% | 09:00 median 23.00 | Matchbook 34.00
    comment: He has run over today's trip and going, though, and 20 days since his last run keeps him fresh.
    DATA: model 3.7% | style Leader (led 43% of runs) | runs in data 7 | last 3: 14 Mar Fontwell Hurdle 21.7f Soft 2/5; 31 Oct Ayr Hurdle 24.5f Good To Soft 3/12 fig 85; 17 Nov Carlisle Hurdle 24.5f Soft PU/11
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Jem In Em (hrs_29327018) | 8yo G | 165lb | OR 102 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 4/38) | headgear tb | last run 26 days | form 2P23/8 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 50.00
    comment: Jem In Em is yet to win in his last five, but a third two starts back and a second three starts back show he's in the frame often enough, and he's run over today's trip and going.
    DATA: model 3.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Nov Ayr Hurdle 20.5f Good 8/9
    DATA for: Official rating 102, 14 lb above field average; Pace: a contested lead should suit its hold-up style
    DATA against: Last-run finishing speed -4.2% vs that field (faded); Carries 12 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Robert d'Ores (hrs_28220409) | 9yo G | 154lb | OR 91 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/3) | headgear p | last run 31 days | form -76317 | MARKET 2.3% | 09:00 median 31.00 | Matchbook 48.00
    comment: Robert d'Ores arrives off a seventh last time out, though he won two starts back and has run over today's trip and going, while 154 lb and a 31-day break leave him plenty to prove.
    DATA: model 7.9% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 2 Oct Hexham Hurdle 23.3f Good 3/5; 20 Oct Hexham Hurdle 23.5f Good 1/5 fig 82; 6 Nov Hexham Hurdle 23.5f Good 7/10 fig 86
    DATA for: Has won at this trip or further; Good recent finishing positions
- Gone With The Tide (hrs_34571376) | 7yo G | 142lb | OR 67 | draw 0 | jockey Joe Williamson | trainer Alison Hamilton (14d 0/1) | headgear - | last run 26 days | form PP9-P8 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 130.00
    comment: Gone With The Tide has been below par lately, with an eighth last time out and three pulled-up efforts in his last five starts, though he has run on today's going before and returns after 26 days.
    DATA: model 2.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 23 Apr Perth Hurdle 16.2f Good 9/14; 19 May Hexham Chase 20.1f Good PU/6; 11 Nov Ayr Hurdle 19.5f Good 8/10 fig 55
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 55, 28 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 67, 21 lb below field average; Last-run finishing speed -3.9% vs that field (faded); Poor recent finishing positions; Pulled up in 2 of its last 4 jumps runs
- Bray Dale (hrs_28825083) | 9yo G | 142lb | OR 66 | draw 0 | jockey Nathan Moscrop | trainer Catch Bissett (14d 0/0) | headgear p | last run 26 days | form 8P-500 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 260.00
    comment: Winless in his last five and unplaced on his last two starts, Bray Dale has at least run on today's going before and returns after 26 days off.
    DATA: model 1.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 2 May Hexham Hurdle 16.2f Good 5/6; 31 Oct Ayr Hurdle 24.5f Good To Soft 10/12; 11 Nov Ayr Hurdle 19.5f Good 10/10
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 66, 22 lb below field average; Last-run finishing speed -7.7% vs that field (faded); Pulled up in 1 of its last 5 jumps runs

## 2:45 Musselburgh | race_id rac_32306836965 | BetGoodwin The Traditional British Bookmaker Handicap Steeple Chase
Chase | Class 5 | 2m7f138y | going Good To Soft | Turf | 13 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Wearelongterm is the only habitual front-runner and may be allowed an easy lead.
- Parish Star (hrs_34746593) | 6yo M | 148lb | OR 80 | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 3/8) | headgear t | last run 164 days | form 153-22 | MARKET 15.8% | 09:00 median 4.50 | Matchbook 6.60 | CHECK (skip line 4.27)
    comment: She has run on today's going before, which is a small positive.
    DATA: model 13.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 2 Apr Kelso Hurdle 20.9f Good 3/8; 28 May Market Rasen Hurdle 20.6f Good 2/8; 26 Jun Cartmel Hurdle 22.1f Good 2/9
    DATA for: Trainer 38% wins (3/8), last 14 days; Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions; Carries 5 lb less than average
    DATA against: Returns from a 164-day break
- Halfway House Lad (hrs_33644408) | 7yo G | 153lb | OR 85 | draw 0 | jockey Leah Noreci(7) | trainer James Moffatt (14d 1/3) | headgear - | last run 17 days | form 11PP82 | MARKET 13.4% | 09:00 median 6.00 | Matchbook 7.00
    comment: Halfway House Lad bounced back from a pair of pulled-up efforts with a second last time out, 17 days ago, and has run over today's trip and going, but he's a winner only five and six starts back and a stone-plus burden of 153 lb off 85 is no help.
    DATA: model 9.1% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 18 Jul Cartmel Chase 25.5f Good PU/10; 29 Aug Cartmel Chase 21.2f Good 8/11; 20 Nov Catterick Chase 25f Good 2/8 fig 86
    DATA for: Last-run finishing speed +3.9% vs that field (finished strongly); Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Burning It Up (hrs_41052137) | 6yo G | 157lb | OR 89 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 2/16) | headgear p | last run 30 days | form 27-U61 | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.00
    comment: Burning It Up arrives a winner last time out after 30 days off, and he has run over today's trip and going, but a sixth and an unseated in the previous three starts show inconsistency, while 157 lb is a hefty burden off a mark of 89.
    DATA: model 8.0% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 23 Sep Perth Chase 20.1f Good UR/9; 20 Oct Hexham Chase 24f Good 6/8 fig 82; 7 Nov Kelso Chase 23.5f Good 1/5 fig 87
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Rob Roy Macgregor (hrs_32751124) | 8yo G | 151lb | OR 83 | draw 0 | jockey Craig Nichol | trainer Sandy Thomson (14d 0/7) | headgear p | last run 19 days | form 23-544 | MARKET 10.1% | 09:00 median 7.50 | Matchbook 9.80
    comment: Rob Roy Macgregor arrives fit after 19 days, with two fourths and a fifth in his last three and a second and third before that, and he has run over today's trip and going.
    DATA: model 9.5% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 2 May Hexham Chase 24.2f Good 5/13; 31 Oct Ayr Chase 24f Good To Soft 4/11 fig 81; 18 Nov Hexham Chase 32f Good To Soft 4/7 fig 77
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Mr Ramoon (hrs_49326025) | 6yo G | 168lb | OR 100 | draw 0 | jockey Conor Rabbitt(3) | trainer Susan Corbett (14d 0/6) | headgear - | last run 12 days | form /9-725 | MARKET 9.7% | 09:00 median 8.00 | Matchbook 10.00
    DATA: model 4.6% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 13 Jun Hexham Hurdle 16.2f Good 7/9; 4 Oct Kelso Hurdle 20.9f Good To Firm 2/3; 25 Nov Wetherby Hurdle 24f Good 5/12 fig 97
    DATA for: Best recent form figure 97, 14 lb above field average; Official rating 100, 15 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Carries 15 lb more than average; First run over fences in our data
- Wearelongterm (hrs_32356982) | 9yo G | 159lb | OR 91 | draw 0 | jockey Brian Hughes | trainer Dianne Sayer (14d 0/1) | headgear p | last run 30 days | form P7U312 | MARKET 9.0% | 09:00 median 9.00 | Matchbook 10.50
    DATA: model 11.4% | style Leader (led 43% of runs) | runs in data 8 | last 3: 23 Sep Perth Chase 20.1f Good 3/9; 24 Oct Kelso Chase 23.5f Good 1/5 fig 82; 7 Nov Kelso Chase 23.5f Good 2/5 fig 90
    DATA for: Best recent form figure 90, 7 lb above field average; Official rating 91, 6 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Carries 6 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Monochromix (hrs_32653775) | 8yo G | 161lb | OR 93 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 4/38) | headgear p | last run 19 days | form /54-74 | MARKET 7.4% | 09:00 median 10.00 | Matchbook 13.50
    comment: Monochromix comes here sharp after 19 days off, with a fourth last time out, and he has run over today's trip and going before.
    DATA: model 8.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 31 Oct Ayr Chase 20.5f Good To Soft 7/10 fig 94; 18 Nov Hexham Chase 20f Good To Soft 4/12 fig 93
    DATA for: Best recent form figure 94, 11 lb above field average; Official rating 93, 8 lb above field average
    DATA against: Carries 8 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Dr Shirocco (hrs_21395360) | 11yo G | 142lb | OR 72 | draw 0 | jockey Harry Reed | trainer Sandy Forster (14d 0/0) | headgear - | last run 19 days | form 6-3446 | MARKET 5.8% | 09:00 median 12.00 | Matchbook 18.00
    comment: Winless in his last five, Dr Shirocco was sixth last time out, and a pair of fourths following a third four starts back show he rarely threatens.
    DATA: model 5.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 19 May Hexham Chase 24.2f Good 4/6; 13 Jun Hexham Chase 24.2f Good 4/7; 18 Nov Hexham Chase 20f Good To Soft 6/12 fig 67
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 67, 16 lb below field average; Official rating 72, 13 lb below field average
- Midnight Moonshine (hrs_40096098) | 7yo G | 163lb | OR 95 | draw 0 | jockey Ben Smith(5) | trainer R. Mike Smith (14d 0/2) | headgear p | last run 37 days | form 05657U | MARKET 5.4% | 09:00 median 15.00 | Matchbook 17.50
    DATA: model 8.1% | style Held up (led 3% of runs) | runs in data 9 | last 3: 7 Sep Perth Hurdle 23.9f Good 5/8; 24 Sep Perth Chase 23.8f Good 7/9; 31 Oct Ayr Chase 24f Good To Soft UR/11
    DATA for: Official rating 95, 10 lb above field average
    DATA against: Carries 10 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Jo Arengeot Bey Aa (hrs_34652324) | 7yo G | 146lb | OR 78 | draw 0 | jockey Derek Fox | trainer Leonard Kerr (14d 0/0) | headgear tp | last run 37 days | form P233P6 | MARKET 4.1% | 09:00 median 17.00 | Matchbook 26.00
    comment: He has run over today's trip and going, and a third three starts back offers some hope, but 146 lb is a big ask.
    DATA: model 10.2% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 28 Aug Sedgefield Chase 26.3f Good 3/7; 10 Sep Worcester Chase 23f Good 3/6; 4 Oct Uttoxeter Chase 24f Good PU/7
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Official rating 78, 7 lb below field average; Race comments mention jumping mistakes in 5 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Uptown Harry (hrs_13003634) | 12yo G | 156lb | OR 88 | draw 0 | jockey Callum Bewley | trainer Jane Walton (14d 0/0) | headgear v | last run 41 days | form 234P-4 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 29.00
    comment: Uptown Harry was fourth last time out and has been in the frame before, with a third four starts back and a second five starts back, though a pulled up two runs ago and no win in his last five starts temper things.
    DATA: model 7.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 22 Mar Carlisle Chase 24.5f Good To Soft 4/12; 23 Apr Perth Chase 23.8f Good PU/8; 27 Oct Newcastle Chase 20f Good 4/6 fig 80
    DATA for: Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 5 jumps runs; Aged 12, older than most of this field
- Reliance Kid (hrs_35123501) | 7yo G | 142lb | OR 70 | draw 0 | jockey Peter Kavanagh | trainer Andrew Wilson (14d 0/0) | headgear - | last run 28 days | form 0P9-55 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 55.00
    comment: Reliance Kid is winless in his last five, with a pulled up four starts back and a ninth three runs ago, though two fifths since show some improvement.
    DATA: model 3.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 13 Apr Hexham Chase 24.2f Good 9/14; 19 May Hexham Chase 20.1f Good 5/6; 9 Nov Carlisle Hurdle 19.5f Good To Soft 5/10 fig 66
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 66, 17 lb below field average; Official rating 70, 15 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Steady The Ship (hrs_21250026) | 10yo G | 144lb | OR 76 | draw 0 | jockey Toby Wynne | trainer Steph Cameron (14d 0/0) | headgear - | last run 211 days | form PPP0-7 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    comment: Steady The Ship has been out of form, a seventh last time out after three pulled-up efforts, and he returns from 211 days off, but he has run over today's trip and on this going.
    DATA: model 1.3% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 15 Feb Musselburgh Chase 20.3f Soft PU/6; 27 Mar Wetherby Hurdle 24.1f Good 12/15; 10 May Ludlow Hurdle 21.2f Good 7/8
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 76, 9 lb below field average; Last-run finishing speed -5.1% vs that field (faded); Poor recent finishing positions; Returns from a 211-day break; Pulled up in 1 of its last 3 jumps runs

## 3:15 Musselburgh | race_id rac_32306838902 | Bet Clever BetGoodwin Handicap Hurdle Race
Hurdle | Class 5 | 2m3f171y | going Good To Soft | Turf | 12 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Jonquilla is the only habitual front-runner and may be allowed an easy lead.
- Dancing Fruits (hrs_57470070) | 5yo G | 164lb | OR 95 | draw 0 | jockey Patrick Wadge | trainer Sandy Thomson (14d 0/7) | headgear - | last run 37 days | form P57-66 | MARKET 21.7% | 09:00 median 3.75 | Matchbook 4.20 | CHECK (skip line 3.56)
    comment: Dancing Fruits has finished sixth in each of his last two, though he's yet to win in his recent form and has been no better than fifth in that spell. He has run on today's going and returns after 37 days, but 164 lb is a hefty burden for a midfield type.
    DATA: model 14.6% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 14 Apr Clonmel Hurdle 19.8f Yielding 7/17; 8 May Downpatrick Hurdle 18.8f Good 6/14; 31 Oct Ayr Hurdle 16f Good To Soft 6/9 fig 93
    DATA for: Official rating 95, 5 lb above field average
    DATA against: Poor recent finishing positions; Carries 6 lb more than average
- Evenwood Sonofagun (hrs_21326921) | 8yo G | 168lb | OR 99 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/11) | headgear tp | last run 10 days | form 267842 | MARKET 16.8% | 09:00 median 4.50 | Matchbook 5.80
    comment: The risk is the 168 lb he carries, and he's yet to win in his last six.
    DATA: model 11.7% | style Held up (led 3% of runs) | runs in data 9 | last 3: 24 Oct Kelso Hurdle 22.5f Good 8/9 fig 92; 7 Nov Kelso Hurdle 21f Good 4/11 fig 99; 27 Nov Musselburgh Hurdle 20f Soft 2/8 fig 101
    DATA for: Best recent form figure 101, 8 lb above field average; Official rating 99, 9 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 10 lb more than average
- Watcha Snoop (hrs_49142667) | 3yo G | 148lb | OR 96 | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 3/8) | headgear t | last run 33 days | form 234 | MARKET 13.2% | 09:00 median 6.00 | Matchbook 7.00
    DATA: model 7.4% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 29 Sep Sedgefield Hurdle 16.8f Good 3/7; 14 Oct Wetherby Hurdle 16f Good To Firm 4/7 fig 82; 4 Nov Musselburgh Flat 12.5f Soft 4/10 fig 59
    DATA for: Official rating 96, 6 lb above field average; Trainer 38% wins (3/8), last 14 days; Last-run finishing speed +2.2% vs that field (finished strongly); Carries 10 lb less than average
    DATA against: Best recent form figure 82, 11 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 3 runs
- Karma de Cotte (hrs_40920418) | 6yo G | 168lb | OR 99 | draw 0 | jockey Brian Hughes | trainer Jackie Stephen (14d 0/4) | headgear t | last run 28 days | form 3449-6 | MARKET 11.7% | 09:00 median 6.50 | Matchbook 8.20
    comment: Karma de Cotte has run over today's trip and on this going, and he comes here fresh after 28 days off, with a third five starts back the best of his recent efforts.
    DATA: model 10.8% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 21 Feb Newcastle Hurdle 16.9f Good To Soft 4/12; 22 Mar Carlisle Hurdle 19.3f Good To Soft 9/10; 9 Nov Carlisle Hurdle 19.5f Good To Soft 6/10 fig 98
    DATA for: Best recent form figure 98, 5 lb above field average; Official rating 99, 9 lb above field average
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Half Track (hrs_23433627) | 10yo G | 157lb | OR 88 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 2/16) | headgear - | last run 46 days | form 8U5P-3 | MARKET 11.3% | 09:00 median 7.00 | Matchbook 8.20
    comment: The risk is a patchy record, with a pulled up and an unseated in his last five starts, plus 157 lb and 46 days off.
    DATA: model 8.3% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 27 Jan Newcastle Hurdle 23.7f Soft PU/9; 22 Oct Carlisle Hurdle 20f Good 3/13 fig 88
    DATA against: Best recent form figure 88, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Aged 10, older than most of this field
- Big Jon (hrs_58596692) | 6yo G | 146lb | OR 77 | draw 0 | jockey Danny McMenamin | trainer Rebecca Menzies (14d 2/23) | headgear h | last run 274 days | form 67007- | MARKET 7.4% | 09:00 median 11.00 | Matchbook 13.00
    comment: Big Jon is winless in his last five, finishing seventh last time out and no better than sixth in that spell, and he returns after 274 days off, so fitness is a real question.
    DATA: model 1.4% | style Held up (led 4% of runs) | runs in data 3 | last 3: 15 Jan Newcastle Hurdle 16.9f Good To Soft 11/12; 13 Feb Kelso Hurdle 16.2f Heavy 10/11; 8 Mar Carlisle Hurdle 17f Good To Soft 7/10
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 77, 13 lb below field average; Last-run finishing speed -2.5% vs that field (faded); Poor recent finishing positions; Returns from a 274-day break
- Kinbara Firstdraft (hrs_34373773) | 7yo G | 164lb | OR 95 | draw 0 | jockey Derek Fox | trainer Leonard Kerr (14d 0/0) | headgear tp | last run 19 days | form 52P525 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 21.00
    comment: Kinbara Firstdraft has been in the frame twice in his last six, finishing second two starts back and again five starts back, and he has run over today's trip and on this going. A fifth last time out, 19 days ago, and 164 lb are the hurdles, with no win in that spell.
    DATA: model 5.7% | style Held up (led 3% of runs) | runs in data 15 | last 3: 5 Nov Newcastle Chase 20f Good 5/9 fig 82; 11 Nov Ayr Hurdle 19.5f Good 2/10 fig 97; 18 Nov Hexham Chase 20f Good To Soft 5/12 fig 81
    DATA for: Official rating 95, 5 lb above field average
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Velvet Vulcan (hrs_31070067) | 7yo G | 151lb | OR 82 | draw 0 | jockey Ben Smith(5) | trainer R. Mike Smith (14d 0/2) | headgear ht | last run 208 days | form 2466-3 | MARKET 5.0% | 09:00 median 13.00 | Matchbook 23.00
    comment: Winless in his last five and absent for 208 days, Velvet Vulcan is hard to fancy, even with a third last time out and a second five starts back.
    DATA: model 9.4% | style Held up (led 4% of runs) | runs in data 6 | last 3: 6 Mar Ayr Hurdle 16f Soft 6/7; 24 Apr Perth Hurdle 20.2f Good 6/10; 13 May Perth Hurdle 20.2f Good To Soft 3/9
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly); Carries 6 lb less than average
    DATA against: Official rating 82, 8 lb below field average; Returns from a 208-day break; Race comments mention jumping mistakes in 3 of its last 5 runs
- Jonquilla (hrs_50123493) | 7yo M | 168lb | OR 99 | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 2/23) | headgear - | last run 255 days | form 4/22P- | MARKET 3.5% | 09:00 median 21.00 | Matchbook 29.00
    comment: Jonquilla was runner-up two and three starts back, but she was pulled up last time and returns after 255 days off, so fitness is a question.
    DATA: model 8.8% | style Leader (led 57% of runs) | runs in data 1 | last 3: 27 Mar Wetherby Hurdle 24.1f Good PU/15
    DATA for: Official rating 99, 9 lb above field average; Pace: may get an uncontested lead
    DATA against: Carries 10 lb more than average; Returns from a 255-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Hidor de Bersy (hrs_23537815) | 9yo G | 167lb | OR 98 | draw 0 | jockey Mrs Vicki Sollitt(7) | trainer Steph Cameron (14d 0/0) | headgear - | last run 292 days | form 4/214- | MARKET 1.9% | 09:00 median 29.00 | Matchbook 95.00
    comment: Hidor de Bersy arrives with solid recent form, a winner two starts back, a second three starts back, and a fourth last time out, and he has run over today's trip and going before.
    DATA: model 18.2% | style Unknown | runs in data 1 | last 3: 18 Feb Southwell Hurdle 20.4f Soft 4/11
    DATA for: Official rating 98, 8 lb above field average
    DATA against: Carries 10 lb more than average; Returns from a 292-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Bracing Brook (hrs_58283036) | 7yo M | 142lb | OR 71 | draw 0 | jockey Dominic Hislop(7) | trainer Catch Bissett (14d 0/0) | headgear - | last run 26 days | form PP-P9 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 200.00
    comment: Lightly raced and yet to win, Bracing Brook returns 26 days after a ninth last time out, having been pulled up in her three starts before that. She carries 142 lb and remains unexposed, so there could be improvement to come.
    DATA: model 1.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 23 Apr Perth Hurdle 20.2f Good PU/7; 13 May Perth Hurdle 20.2f Good To Soft PU/11; 11 Nov Ayr Hurdle 16f Good 9/10
    DATA for: Carries 16 lb less than average
    DATA against: Official rating 71, 19 lb below field average; Last-run finishing speed -4.4% vs that field (faded); Poor recent finishing positions; Pulled up in 2 of its last 3 jumps runs
- Blazing Echo (hrs_58196579) | 5yo G | 147lb | OR 78 | draw 0 | jockey Peter Kavanagh | trainer Eloise Quayle (14d 0/0) | headgear h (1st time) | last run 251 days | form 9P080- | MARKET 1.1% | 09:00 median 67.00 | Matchbook 200.00
    comment: Winless in his last five, with an eighth two starts back and a ninth five runs ago the best of it, Blazing Echo returns after 251 days off and carries 147 lb.
    DATA: model 2.4% | style Held up (led 4% of runs) | runs in data 4 | last 3: 3 Feb Carlisle Hurdle 17f Good To Soft 12/12; 21 Feb Newcastle Hurdle 16.9f Good To Soft 8/12; 31 Mar Newcastle Hurdle 16.9f Good To Soft 11/13
    DATA for: Carries 10 lb less than average; First-time headgear
    DATA against: Official rating 78, 12 lb below field average; Last-run finishing speed -2.9% vs that field (faded); Poor recent finishing positions; Returns from a 251-day break; Pulled up in 1 of its last 4 jumps runs
