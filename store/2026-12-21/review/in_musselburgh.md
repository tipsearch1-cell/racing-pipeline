# Card review packet: Musselburgh, 2026-12-21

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


## 12:10 Musselburgh | race_id rac_32308233542 | BetGoodwin Festive Daily Price Boosts Maiden Hurdle Race (Go North Night Nurse Series Qualifier) (GBB Race)
Hurdle | Class 4 | 2m3f171y | going Soft | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Neptunes Staircase (hrs_37276232) | 6yo G | 158lb | OR - | draw 0 | jockey Brian Hughes | trainer Adrian Keatley (14d 1/4) | headgear t | last run 68 days | form - | MARKET 26.3% | 09:00 median 3.25 | Matchbook 3.65 | CHECK (skip line 3.09)
    DATA: model 10.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 31 Aug Roscommon Flat 12.1f Good To Yielding 13/15; 28 Sep Down Royal Flat 12.9f Good To Yielding 5/14; 14 Oct Nottingham Flat 16f Good To Soft 5/10 fig 70
    DATA against: First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Jeu de Maine (hrs_51185918) | 5yo G | 158lb | OR - | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 45 days | form 5F-2 | MARKET 24.1% | 09:00 median 3.50 | Matchbook 4.00
    DATA: model 18.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 6 Nov Hexham Hurdle 20f Good 2/9 fig 105
    DATA for: Best recent form figure 105, 9 lb above field average; Last-run finishing speed +4.1% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Oor Wish (hrs_51024183) | 6yo M | 151lb | OR 99 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 1/15) | headgear - | last run 24 days | form 64-733 | MARKET 12.3% | 09:00 median 7.00 | Matchbook 7.80
    DATA: model 16.7% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 13 May Perth Hurdle 20.2f Good To Soft 7/11; 24 Oct Kelso Hurdle 16f Good 3/6 fig 98; 27 Nov Musselburgh Hurdle 15.5f Soft 3/7 fig 95
    DATA for: Good recent finishing positions
- Berkie (hrs_52709167) | 5yo G | 158lb | OR - | draw 0 | jockey Craig Nichol | trainer Oliver Greenall & Josh Guerriero (14d 3/21) | headgear - | last run 589 days | form 2- | MARKET 12.2% | 09:00 median 7.00 | Matchbook 8.00
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 589-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Idole des Carnette (hrs_17397289756) | 4yo G | 158lb | OR - | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 1/5) | headgear - | last run 253 days | form U1- | MARKET 11.4% | 09:00 median 7.25 | Matchbook 8.80
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Returns from a 253-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Arm's of An Angel (hrs_50906254) | 5yo M | 151lb | OR - | draw 0 | jockey Sean Quinlan | trainer David Killahena & Graeme McPherson (14d 0/8) | headgear - | last run 23 days | form /C5-43 | MARKET 8.6% | 09:00 median 9.50 | Matchbook 12.00
    DATA: model 15.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Apr Ludlow NH Flat 15.8f Good 5/14; 28 Oct Huntingdon NH Flat 16f Good 4/9 fig 101; 28 Nov Doncaster Hurdle 16.5f Good 3/6 fig 95
    DATA for: Best recent form figure 101, 5 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Queen Marcia (hrs_50590288) | 5yo M | 151lb | OR - | draw 0 | jockey Jamie Brace(5) | trainer D. J. Jeffreys (14d 0/6) | headgear - | last run 23 days | form 6/46-5 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 7.8% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 14 Feb Ascot NH Flat 15.7f Good To Soft 4/9; 14 Mar Uttoxeter NH Flat 15.8f Soft 6/12; 28 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 5/8 fig 79
    DATA against: Best recent form figure 79, 17 lb below field average
- Absence of Ego (hrs_17394496602) | 5yo G | 158lb | OR - | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 34 days | form 2-78 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 8.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 27 Oct Newcastle NH Flat 17f Good 7/9 fig 98; 17 Nov Carlisle Hurdle 20f Good To Soft 8/14
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Highland Laddie (hrs_60722550) | 6yo G | 158lb | OR - | draw 0 | jockey Danny McMenamin | trainer Sandy Thomson (14d 1/5) | headgear - | last run 340 days | form 0- | MARKET 1.2% | 09:00 median 51.00 | Matchbook 190.00
    DATA: model 6.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 15 Jan Newcastle NH Flat 16.9f Good To Soft 13/15
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Last-run finishing speed -6.1% vs that field (faded); Returns from a 340-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Ellistrin Jarla (hrs_61615022) | 5yo M | 151lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Donald Whillans (14d 0/8) | headgear - | last run 15 days | form 66-U | MARKET 0.4% | 09:00 median 201.00 | Matchbook 420.00
    DATA: model 2.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 3 Mar Newcastle NH Flat 16.9f Good To Soft 6/7; 2 Apr Kelso NH Flat 16.2f Good 6/6; 6 Dec Kelso Hurdle 21f Good UR/10
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Fell or unseated in 1 of its last 1 jumps runs

## 12:40 Musselburgh | race_id rac_32308235479 | Iain Robertson Memorial Handicap Hurdle Race
Hurdle | Class 5 | 2m3f171y | going Soft | Turf | 9 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Knighton (hrs_57223124) | 4yo G | 166lb | OR 103 | draw 0 | jockey Ben Smith(5) | trainer Oliver Greenall & Josh Guerriero (14d 3/21) | headgear t | last run 26 days | form 2-2351 | MARKET 24.8% | 09:00 median 3.50 | Matchbook 3.80 | CHECK (skip line 3.32)
    comment: Knighton won last time out and has finished in the first three in four of his last five, so he arrives in good heart after 26 days off, having run over today's trip and going before.
    DATA: model 24.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 8 Oct Market Rasen Hurdle 16.6f Good 3/6; 28 Oct Huntingdon Hurdle 16f Good 5/9 fig 97; 25 Nov Hereford Hurdle 19.5f Good 1/11 fig 103
    DATA for: Best recent form figure 103, 7 lb above field average; Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Karma de Cotte (hrs_40920418) | 6yo G | 166lb | OR 103 | draw 0 | jockey Brian Hughes | trainer Jackie Stephen (14d 0/3) | headgear t | last run 14 days | form 449-61 | MARKET 24.1% | 09:00 median 3.50 | Matchbook 3.95
    comment: Winner last time out and fresh from just 14 days ago, Karma de Cotte has the momentum, though he was sixth two starts back and ninth three starts back, and he has run over today's trip before.
    DATA: model 12.9% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 22 Mar Carlisle Hurdle 19.3f Good To Soft 9/10; 9 Nov Carlisle Hurdle 19.5f Good To Soft 6/10 fig 98; 7 Dec Musselburgh Hurdle 20f Good To Soft 1/12 fig 102
    DATA for: Best recent form figure 102, 6 lb above field average; Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Linalene (hrs_46850888) | 5yo G | 167lb | OR 104 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 34 days | form 722-74 | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.20
    comment: Linalene arrives yet to win in his last five but twice a runner-up, a second three starts back and another four starts back, and he was a fourth last time out, with the freshness of 34 days off and experience of today's going.
    DATA: model 12.0% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 17 Apr Ayr Hurdle 16f Soft 2/8; 15 Oct Perth Hurdle 16f Soft 7/9 fig 87; 17 Nov Carlisle Hurdle 17f Soft 4/10 fig 98
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 4 runs
- Fairly Fulling (hrs_35054866) | 8yo G | 152lb | OR 89 | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 1/6) | headgear tp | last run 44 days | form P41843 | MARKET 10.5% | 09:00 median 8.00 | Matchbook 9.20
    comment: Fairly Fulling was third last time out and has a win four starts back, but he has finished fourth and eighth since that success and was pulled up six starts back, which makes him hard to fancy.
    DATA: model 11.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 23 Sep Perth Hurdle 23.9f Good 8/12; 30 Oct Wetherby Hurdle 21.5f Good 4/11 fig 88; 7 Nov Kelso Hurdle 21f Good 3/11 fig 87
    DATA for: Has won at this trip or further; Carries 10 lb less than average
    DATA against: Best recent form figure 88, 8 lb below field average; Official rating 89, 10 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Walk On Son (hrs_45982223) | 6yo G | 150lb | OR 87 | draw 0 | jockey Jack Power(5) | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear t | last run 24 days | form -4PU43 | MARKET 10.1% | 09:00 median 8.00 | Matchbook 10.00
    comment: Winless in his last five, Walk On Son is hard to fancy given an unseated and a pulled up in his last four runs, though a third last time out and a fourth two starts back show some revival. He has run over today's trip and going, but 150 lb is a big ask.
    DATA: model 8.3% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 23 Sep Perth Chase 20.1f Good UR/9; 20 Oct Hexham Hurdle 16f Good 4/10 fig 88; 27 Nov Musselburgh Hurdle 20f Soft 3/8 fig 86
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 88, 8 lb below field average; Official rating 87, 12 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Kinbara Firstdraft (hrs_34373773) | 7yo G | 160lb | OR 97 | draw 0 | jockey Derek Fox | trainer Leonard Kerr (14d 0/0) | headgear tp | last run 14 days | form 2P5252 | MARKET 9.6% | 09:00 median 9.00 | Matchbook 9.80
    comment: Kinbara Firstdraft finished second last time out, 14 days ago, and has run over today's trip and going, but he's yet to win in his last six starts and carries 160 lb off an official 97.
    DATA: model 7.4% | style Midfield (led 23% of runs) | runs in data 16 | last 3: 11 Nov Ayr Hurdle 19.5f Good 2/10 fig 97; 18 Nov Hexham Chase 20f Good To Soft 5/12 fig 81; 7 Dec Musselburgh Hurdle 20f Good To Soft 2/12 fig 96
    DATA for: Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Rauzan (hrs_32499971) | 6yo G | 163lb | OR 100 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/7) | headgear tp | last run 15 days | form 801850 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.00
    comment: The risk is a poor recent run, with an unplaced effort last time out and a fifth and an eighth before that.
    DATA: model 9.7% | style Midfield (led 23% of runs) | runs in data 11 | last 3: 23 Sep Perth Hurdle 20.2f Good 8/12; 14 Oct Wetherby Hurdle 24f Good To Firm 5/8 fig 97; 6 Dec Kelso Hurdle 22.5f Good 13/16 fig 94
    DATA for: Has won at this trip or further
- Downtown Nashville (hrs_61911157) | 4yo G | 168lb | OR 105 | draw 0 | jockey Jamie Hamilton | trainer Alison Hamilton (14d 0/1) | headgear p | last run 74 days | form -43242 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    comment: Downtown Nashville has been consistent, finishing second last time out, a fourth two starts back, and a second three starts back, and he has run over today's trip.
    DATA: model 11.5% | style Unknown | runs in data 4 | last 3: 15 Aug Perth NH Flat 16.2f Good 2/4; 6 Sep Fontwell Hurdle 19.1f Good 4/5; 8 Oct Market Rasen Hurdle 20.6f Good 2/3
    DATA for: Official rating 105, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Shooting (hrs_55210701) | 4yo G | 168lb | OR 105 | draw 0 | jockey Dominic Hislop(7) | trainer N. W. Alexander (14d 1/15) | headgear v (1st time) | last run 24 days | form /3P-PP | MARKET 1.0% | 09:00 median 51.00 | Matchbook 260.00
    comment: Lightly raced and open to improvement, Shooting is yet to win in recent starts and was pulled up in his last three outings, with a third four starts back his best finish. He returns after 24 days off, carrying 168 lb off an official mark of 105.
    DATA: model 2.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 15 Oct Perth Hurdle 16f Soft PU/9; 27 Nov Musselburgh Hurdle 15.5f Soft PU/6
    DATA for: Official rating 105, 6 lb above field average; First-time headgear
    DATA against: Carries 6 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 2 of its last 2 jumps runs

## 1:10 Musselburgh | race_id rac_32308237416 | M&S Elite Roofing And Cladding Handicap Steeple Chase (Go North Monet's Garden Series Qualifier)
Chase | Class 5 | 2m4f68y | going Soft | Turf | 7 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Slievehill is the only habitual front-runner and may be allowed an easy lead.
- Parish Star (hrs_34746593) | 6yo M | 153lb | OR 78 | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 1/5) | headgear t | last run 14 days | form 53-226 | MARKET 35.6% | 09:00 median 2.50 | Matchbook 2.68
    comment: She has run over today's trip.
    DATA: model 30.2% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 28 May Market Rasen Hurdle 20.6f Good 2/8; 26 Jun Cartmel Hurdle 22.1f Good 2/9; 7 Dec Musselburgh Chase 23.5f Good To Soft 6/13 fig 77
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 77, 9 lb below field average; Official rating 78, 7 lb below field average
- Getaway Master (hrs_24373006) | 9yo G | 160lb | OR 85 | draw 0 | jockey Danny McMenamin | trainer Micky Hammond & Becky Smith (14d 2/13) | headgear p | last run 26 days | form -47084 | MARKET 17.6% | 09:00 median 5.00 | Matchbook 5.50
    DATA: model 21.4% | style Held up (led 4% of runs) | runs in data 8 | last 3: 22 Oct Carlisle Hurdle 20f Good 10/13; 6 Nov Hexham Hurdle 23.5f Good 8/10 fig 80; 25 Nov Wetherby Hurdle 24f Good 4/12 fig 82
    DATA for: Last-run finishing speed +3.9% vs that field (finished strongly)
    DATA against: Best recent form figure 82, 4 lb below field average; First run over fences in our data; Aged 9, older than most of this field
- Blue du Neuf (hrs_37096003) | 6yo G | 167lb | OR 92 | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 1/6) | headgear t | wind surgery | last run 74 days | form 4P5B-3 | MARKET 14.8% | 09:00 median 6.00 | Matchbook 6.60
    comment: The main risk is a 74-day absence, plus 167 lb to carry while yet to win recently.
    DATA: model 12.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 21 Mar Navan Hurdle 16f Soft To Heavy 5/23; 5 Apr Fairyhouse Hurdle 16.5f Yielding To Soft BD/25; 8 Oct Market Rasen Chase 19.2f Good 3/6
    DATA for: Official rating 92, 7 lb above field average
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- The Brave Guy (hrs_40225178) | 6yo G | 168lb | OR 93 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 4/25) | headgear p (1st time) | last run 12 days | form 9-5626 | MARKET 14.7% | 09:00 median 6.00 | Matchbook 6.60
    DATA: model 10.4% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 13 Jun Uttoxeter Hurdle 19.9f Good 6/12; 24 Nov Southwell Hurdle 24.5f Good 2/9 fig 95; 9 Dec Hexham Hurdle 23.5f Good 6/10 fig 86
    DATA for: Best recent form figure 95, 9 lb above field average; Official rating 93, 8 lb above field average; First-time headgear
    DATA against: Last-run finishing speed -2.0% vs that field (faded); Carries 8 lb more than average; First run over fences in our data
- Lecanvey Lady (hrs_17393085423) | 5yo M | 160lb | OR 85 | draw 0 | jockey Callum Bewley | trainer Martin Todhunter (14d 0/2) | headgear p | last run 14 days | form -6P454 | MARKET 11.3% | 09:00 median 8.00 | Matchbook 8.80
    comment: Lecanvey Lady is consistent without cracking it, finishing fourth last time out, a fifth two starts back and a fourth three starts back, and she is fresh enough after 14 days.
    DATA: model 9.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 5 Nov Newcastle Hurdle 20.5f Good 4/8 fig 91; 17 Nov Carlisle Hurdle 17f Soft 5/10; 7 Dec Musselburgh Hurdle 15.5f Good To Soft 4/13 fig 87
    DATA for: Best recent form figure 91, 5 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped)
    DATA against: Pulled up in 1 of its last 4 jumps runs; First run over fences in our data
- Blazing Court (hrs_29523046) | 8yo G | 151lb | OR 76 | draw 0 | jockey Mr John Dixon(7) | trainer John Dixon (14d 0/0) | headgear p | last run 44 days | form P72054 | MARKET 3.9% | 09:00 median 22.00 | Matchbook 26.00
    comment: Blazing Court is winless in his last six, with a fourth last time out and a fifth two starts back offering little to chase, and he returns after 44 days off.
    DATA: model 3.0% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 29 Aug Cartmel Chase 21.2f Good 10/11; 2 Oct Hexham Chase 20.1f Good 5/5; 7 Nov Kelso Hurdle 22.5f Good 4/4
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 76, 9 lb below field average
- Slievehill (hrs_28903826) | 9yo G | 159lb | OR 84 | draw 0 | jockey Jamie Brace(5) | trainer D. J. Jeffreys (14d 0/6) | headgear p (1st time) | last run 18 days | form 0P-30P | MARKET 2.2% | 09:00 median 34.00 | Matchbook 60.00
    comment: The risk is obvious: he was pulled up last time out and is winless in his last five.
    DATA: model 13.5% | style Leader (led 43% of runs) | runs in data 4 | last 3: 8 Oct Market Rasen Hurdle 20.6f Good 3/5; 3 Nov Sedgefield Hurdle 20f Good 10/11; 3 Dec Market Rasen Chase 19f Good To Soft PU/10
    DATA for: First-time headgear; Pace: may get an uncontested lead
    DATA against: Pulled up in 2 of its last 4 jumps runs; Aged 9, older than most of this field

## 1:40 Musselburgh | race_id rac_32308239353 | BetGoodwin Rated Great On Trustpilot Handicap Hurdle Race (Go North Brindisi Breeze Series Qualifier)
Hurdle | Class 5 | 2m7f180y | going Soft | Turf | 7 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Forged Well (hrs_35335797) | 7yo G | 168lb | OR 103 | draw 0 | jockey Ryan Mania | trainer Martin Todhunter (14d 0/2) | headgear v | last run 15 days | form 1U60-5 | MARKET 25.8% | 09:00 median 3.50 | Matchbook 3.65 | CHECK (skip line 3.32)
    comment: Forged Well is fresh from a run 15 days ago and has already shown he can win, scoring five starts back, while he has run over today's trip and on this going before.
    DATA: model 12.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 19 Feb Sedgefield Hurdle 27f Soft 6/7; 20 Mar Musselburgh Hurdle 23.8f Good To Soft 10/13; 6 Dec Kelso Hurdle 22.5f Good 5/16 fig 103
    DATA for: Best recent form figure 103, 10 lb above field average; Official rating 103, 10 lb above field average
    DATA against: Carries 10 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Billable Grant (hrs_24228603) | 9yo G | 155lb | OR 90 | draw 0 | jockey Brian Hughes | trainer Jackie Stephen (14d 0/3) | headgear - | last run 14 days | form 05-212 | MARKET 23.2% | 09:00 median 3.75 | Matchbook 4.20
    comment: He has run over today's trip and on this going, and he is fresh enough after 14 days.
    DATA: model 19.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Oct Carlisle Hurdle 20f Good 2/13 fig 78; 7 Nov Kelso Hurdle 21f Good 1/11 fig 84; 7 Dec Musselburgh Hurdle 24f Good To Soft 2/14 fig 86
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 86, 7 lb below field average
- U S Marshall (hrs_47345312) | 6yo G | 162lb | OR 97 | draw 0 | jockey Charlie Maggs | trainer Oliver Greenall & Josh Guerriero (14d 3/21) | headgear tp | wind surgery | last run 30 days | form 552-6P | MARKET 14.8% | 09:00 median 5.75 | Matchbook 6.80
    comment: U S Marshall has run over today's trip and on this going, and a second three starts back shows he can bring his best, while a 30-day break and a 162 lb burden keep him firmly in the mix. The risk is a pulled-up effort last time out.
    DATA: model 24.1% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 4 Apr Huntingdon Hurdle 20.7f Good 2/7; 22 Oct Carlisle Hurdle 20f Good 6/13 fig 94; 21 Nov Huntingdon Hurdle 25f Good PU/11
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Gonnino (hrs_46850832) | 7yo G | 152lb | OR 87 | draw 0 | jockey Callum Bewley | trainer Gary Rutherford (14d 0/2) | headgear - | last run 44 days | form 4-5455 | MARKET 13.7% | 09:00 median 6.50 | Matchbook 7.00
    comment: Gonnino has finished fifth, fifth, fourth, fifth and fourth in his last five, so he is consistent but yet to win, and a 44-day break leaves fitness a question.
    DATA: model 15.8% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 24 Sep Perth Hurdle 16.2f Good 4/9; 22 Oct Carlisle Hurdle 20f Good 5/13 fig 87; 7 Nov Kelso Hurdle 21f Good 5/11 fig 86
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 87, 6 lb below field average; Official rating 87, 6 lb below field average
- Half Track (hrs_23433627) | 10yo G | 153lb | OR 88 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 1/15) | headgear - | last run 14 days | form U5P-35 | MARKET 10.3% | 09:00 median 8.50 | Matchbook 9.60
    comment: Half Track was fifth last time out, 14 days ago, and a third two starts back shows he can get involved, though he is winless in his last five and has a pulled up and an unseated in that spell. He has run over today's trip and going, but 153 lb is a big ask off 88.
    DATA: model 9.7% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 27 Jan Newcastle Hurdle 23.7f Soft PU/9; 22 Oct Carlisle Hurdle 20f Good 3/13 fig 88; 7 Dec Musselburgh Hurdle 20f Good To Soft 5/12 fig 84
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 88, 5 lb below field average; Official rating 88, 5 lb below field average; Pulled up in 1 of its last 3 jumps runs
- Evenwood Sonofagun (hrs_21326921) | 8yo G | 163lb | OR 98 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/7) | headgear tp | last run 14 days | form 678424 | MARKET 9.7% | 09:00 median 9.00 | Matchbook 10.50
    comment: Fit and in decent nick after a fourth last time out just 14 days ago, Evenwood Sonofagun also showed a second two starts back, and he has run over today's trip and going before. The main risk is that he's yet to win in his last six starts, and 163 lb is a big burden.
    DATA: model 11.2% | style Held up (led 3% of runs) | runs in data 10 | last 3: 7 Nov Kelso Hurdle 21f Good 4/11 fig 99; 27 Nov Musselburgh Hurdle 20f Soft 2/8 fig 101; 7 Dec Musselburgh Hurdle 20f Good To Soft 4/12 fig 97
    DATA for: Best recent form figure 101, 8 lb above field average
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Lunar Contact (hrs_29622495) | 8yo G | 154lb | OR 89 | draw 0 | jockey Miss Rebekah Duffy(7) | trainer Susan Corbett (14d 1/6) | headgear tp | last run 14 days | form 62U-U0 | MARKET 2.5% | 09:00 median 34.00 | Matchbook 42.00
    comment: Lunar Contact is a live threat: he has run over today's trip and on this going, finished second four starts back, and returns just 14 days after his last outing.
    DATA: model 7.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 13 Apr Hexham Chase 24.2f Good UR/7; 6 Nov Hexham Chase 24f Good UR/7; 7 Dec Musselburgh Hurdle 24f Good To Soft 10/14
    DATA against: Poor recent finishing positions; Fell or unseated in 2 of its last 4 jumps runs

## 2:10 Musselburgh | race_id rac_32308241290 | Sticking Out Cuzani Christmas Cracker Handicap Steeple Chase (Go North Red Rum Series Qualifier) (GBB Race)
Chase | Class 4 | 2m7f138y | going Soft | Turf | 9 runners | rating band 0-120 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Always Busy (hrs_32030768) | 8yo G | 167lb | OR 107 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 4/25) | headgear t | last run 7 days | form -F6511 | MARKET 33.4% | 09:00 median 2.50 | Matchbook 2.92
    comment: He has run over today's trip and going before.
    DATA: model 10.3% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 10 Jul Worcester Chase 23f Good 5/5; 1 Dec Sedgefield Chase 26.5f Good 1/6 fig 103; 14 Dec Plumpton Chase 25.5f Good 1/5 fig 105
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- One More Stroke (hrs_34073277) | 7yo G | 164lb | OR 111 | draw 0 | jockey Callum Bewley | trainer Daragh Bourke (14d 1/8) | headgear t | last run 26 days | form /45-54 | MARKET 16.2% | 09:00 median 5.50 | Matchbook 5.80
    comment: One More Stroke is consistent, finishing fourth last time out and fifth two starts back, and he has run over today's trip and going before.
    DATA: model 8.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 31 Oct Ayr Chase 20.5f Good To Soft 5/10 fig 110; 25 Nov Wetherby Chase 24f Good 4/10 fig 109
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Another High Five (hrs_41052396) | 6yo G | 155lb | OR 102 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear p | last run 39 days | form 225-83 | MARKET 14.6% | 09:00 median 6.00 | Matchbook 6.60
    comment: Winless in his last five, though he was third last time out and had a second four and five starts back, and he has run over today's trip and going.
    DATA: model 12.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 28 Apr Punchestown Hurdle 19.4f Yielding 5/24; 24 Sep Perth Chase 23.8f Good 8/9; 12 Nov Market Rasen Chase 24f Good To Soft 3/6 fig 100
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 100, 6 lb below field average; Official rating 102, 6 lb below field average
- Dearkeithandkaty (hrs_48247612) | 5yo G | 163lb | OR 110 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 0/31) | headgear p | last run 26 days | form 22-P15 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.40
    comment: In his favour, he won two starts back and has run over today's trip and going.
    DATA: model 15.5% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 22 May Worcester Hurdle 23f Good PU/11; 22 Oct Carlisle Chase 20f Good 1/4 fig 107; 25 Nov Wetherby Chase 24f Good 5/10 fig 105
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 31 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Finn Lough (hrs_34457276) | 7yo G | 164lb | OR 111 | draw 0 | jockey Charlie Maggs | trainer Oliver Greenall & Josh Guerriero (14d 3/21) | headgear tp | last run 31 days | form 72F-81 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 13.00
    comment: The risk is the burden of 164 lb, plus an eighth and a fall in the two runs before that win.
    DATA: model 10.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 14 Mar Newcastle Chase 23.4f Good To Soft F/4; 27 Oct Bangor-on-Dee Chase 24f Good To Soft 8/13 fig 101; 20 Nov Catterick Chase 25f Good 1/4 fig 106
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Inis Oirr (hrs_27997347) | 9yo G | 156lb | OR 103 | draw 0 | jockey Gregor Walkingshaw(7) | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear p | last run 78 days | form -22343 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 23.00
    comment: Consistent sort who has been in the first four in each of his last five starts, finishing third last time out, and he has run over today's trip and on this going. Yet to win in that spell and carrying 156 lb after 78 days off, so rustiness is the one concern.
    DATA: model 10.0% | style Prominent (led 29% of runs) | runs in data 10 | last 3: 12 Jul Perth Chase 23.8f Good 3/7; 24 Sep Perth Chase 23.8f Good 4/9; 4 Oct Kelso Chase 26.2f Good To Firm 3/3
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
- Meetmeinthemorning (hrs_35243467) | 9yo G | 154lb | OR 101 | draw 0 | jockey Ryan Mania | trainer Sandy Thomson (14d 1/5) | headgear - | last run 390 days | form 272/3- | MARKET 4.3% | 09:00 median 19.00 | Matchbook 24.00
    comment: Meetmeinthemorning arrives yet to win in his last four starts, but a third last time out and a second two starts back show he is competitive, and he has run over today's trip and going.
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days; Carries 7 lb less than average
    DATA against: Official rating 101, 7 lb below field average; Returns from a 390-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Kahavari (hrs_45630025) | 6yo G | 168lb | OR 115 | draw 0 | jockey Craig Nichol | trainer Oliver Greenall & Josh Guerriero (14d 3/21) | headgear ht (1st time) | last run 37 days | form 221-66 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 26.00
    comment: Kahavari won three starts back and was second in the two runs before that, and he has run over today's trip and going before; two sixths since, after 37 days off, are the worry, and 168 lb is a hefty burden.
    DATA: model 13.3% | style Held up (led 3% of runs) | runs in data 7 | last 3: 25 Apr Sandown Chase 20.1f Good 1/4; 31 Oct Wetherby Chase 19.5f Good 6/8 fig 106; 14 Nov Uttoxeter Chase 24f Good 6/7 fig 111
    DATA for: Best recent form figure 111, 4 lb above field average; Official rating 115, 7 lb above field average; First-time headgear
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Trac (hrs_23380147) | 9yo G | 161lb | OR 108 | draw 0 | jockey Danny McMenamin | trainer Micky Hammond & Becky Smith (14d 2/13) | headgear b | last run 26 days | form 5116-P | MARKET 2.2% | 09:00 median 34.00 | Matchbook 55.00
    comment: Trac won three and four starts back, but he was pulled up last time out after a sixth two starts back, so the form has tailed off; he has run on today's going and returns after 26 days.
    DATA: model 11.6% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 16 Feb Carlisle Chase 20f Good To Soft 1/8; 22 Mar Carlisle Chase 20f Good To Soft 6/13; 25 Nov Wetherby Chase 24f Good PU/10
    DATA against: Pulled up in 1 of its last 3 jumps runs

## 2:40 Musselburgh | race_id rac_32308243227 | Gamble Responsibly With BetGoodwin Handicap Hurdle Race
Hurdle | Class 3 | 2m3f171y | going Soft | Turf | 7 runners | rating band 0-130 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Evaluation (hrs_20662383) | 8yo G | 162lb | OR 122 | draw 0 | jockey Brian Hughes | trainer Adam Nicol (14d 1/5) | headgear t | last run 11 days | form 4-2321 | MARKET 48.2% | 09:00 median 1.83 | Matchbook 2.02
    comment: Won last time out and has been in the first three in four of his last five, so Evaluation arrives fit after 11 days, and he has run over today's trip.
    DATA: model 15.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 14 Oct Wetherby Hurdle 19.5f Good To Firm 3/5 fig 109; 6 Dec Kelso Hurdle 22.5f Good 2/16 fig 117; 10 Dec Newcastle Hurdle 20.5f Good 1/8 fig 116
    DATA for: Best recent form figure 117, 5 lb above field average; Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +4.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Foster's Fortune (hrs_37889810) | 7yo G | 157lb | OR 117 | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 1/3) | headgear - | last run 34 days | form 123P/1 | MARKET 16.3% | 09:00 median 5.50 | Matchbook 6.00
    comment: Foster's Fortune won last time out and has two wins in his last five, yet he is hard to fancy after being pulled up two starts back and carrying 157 lb.
    DATA: model 15.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 17 Nov Carlisle Hurdle 17f Soft 1/16 fig 113
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Making Headway (hrs_29735762) | 8yo G | 161lb | OR 121 | draw 0 | jockey Craig Nichol | trainer Oliver Greenall & Josh Guerriero (14d 3/21) | headgear p | last run 983 days | form 24140/ | MARKET 16.1% | 09:00 median 5.50 | Matchbook 6.00
    comment: The big risk is a 983-day absence, plus 161 lb and an unplaced effort last time.
    DATA: model 13.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 983-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Ginger Mail (hrs_27237287) | 10yo G | 144lb | OR 104 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 1/15) | headgear - | last run 16 days | form 30P-5R | MARKET 9.8% | 09:00 median 9.00 | Matchbook 9.80
    comment: The big risk is reliability, given he refused last time and was pulled up three starts back.
    DATA: model 13.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 17 Apr Ayr Hurdle 16f Soft PU/15; 31 Oct Ayr Hurdle 16f Good To Soft 5/9 fig 103; 5 Dec Wetherby Hurdle 16f Good RR/5
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 103, 9 lb below field average; Official rating 104, 15 lb below field average; Pulled up in 1 of its last 5 jumps runs; Aged 10, older than most of this field
- Dream's Ka (hrs_59551338) | 4yo G | 156lb | OR 116 | draw 0 | jockey Ryan Mania | trainer Katie Scott (14d 1/6) | headgear t | last run 23 days | form 218148 | MARKET 4.1% | 09:00 median 21.00 | Matchbook 25.00
    comment: On the plus side, he won twice in his last six starts, has run over today's trip and returns after 23 days.
    DATA: model 16.3% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 16 Sep Kelso Hurdle 20.9f Good To Firm 1/5; 7 Nov Kelso Hurdle 21f Good 4/11 fig 115; 28 Nov Newcastle Hurdle 20.5f Good 8/9
    DATA for: Has won at this trip or further
- Wendrock (hrs_44264458) | 5yo G | 168lb | OR 128 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 143 days | form P0-467 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 28.00
    comment: A 143-day break is the one reservation, though he sits on an official 128 and carries 168 lb.
    DATA: model 10.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 6 Jun Punchestown Chase 24.7f Good To Yielding 4/8; 30 Jun Wexford Chase 16f Good 6/6; 31 Jul Galway Chase 22.5f Yielding To Soft 7/9
    DATA for: Official rating 128, 9 lb above field average
    DATA against: Last-run finishing speed -10.3% vs that field (faded); Carries 9 lb more than average; Returns from a 143-day break; Pulled up in 1 of its last 5 jumps runs
- Highwind (hrs_33375090) | 6yo G | 165lb | OR 125 | draw 0 | jockey Nathan Moscrop | trainer Katie Scott (14d 1/6) | headgear p | last run 21 days | form 18900/ | MARKET 1.6% | 09:00 median 51.00 | Matchbook 80.00
    comment: The main risk is form, as he has been unplaced in his last two outings and carries 165 lb.
    DATA: model 15.3% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 16 Sep Clonmel Flat 16.8f Yielding 3/11; 10 Oct Newmarket Flat 18f Good 26/29; 30 Nov Wolverhampton (AW) Flat 16.5f Standard 5/5
    DATA for: Official rating 125, 6 lb above field average
    DATA against: Last-run finishing speed -7.1% vs that field (faded); Carries 6 lb more than average; First run over hurdles in our data

## 3:10 Musselburgh | race_id rac_32308245164 | BetGoodwin 2-Up Early Payout Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 4 | 1m7f124y | going Soft | Turf | 10 runners | rating band - | age 4-5yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Falconella (hrs_62645541) | 4yo F | 149lb | OR - | draw 0 | jockey Brian Hughes | trainer David Killahena & Graeme McPherson (14d 0/8) | headgear ht (1st time) | wind surgery | last run 25 days | form 4-4 | MARKET 20.6% | 09:00 median 4.00 | Matchbook 4.70 | CHECK (skip line 3.80)
    comment: The main risk is her profile as a filly yet to win in her last two starts.
    DATA: model 9.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 Apr Hereford NH Flat 16.2f Good 4/11; 26 Nov Market Rasen NH Flat 16.5f Good To Soft 4/9 fig 104
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Desert Boy (hrs_17397290799) | 4yo G | 156lb | OR - | draw 0 | jockey Ryan Mania | trainer Sandy Thomson (14d 1/5) | headgear - | last run 240 days | form F- | MARKET 18.1% | 09:00 median 4.50 | Matchbook 5.40
    comment: Desert Boy is unexposed, with just the one recent start ending in a fall last time out, and he returns after 240 days off, so fitness is a question. He carries 156 lb and remains winless in recent form, with scope to improve.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Returns from a 240-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Jimmy The Jet (hrs_63203462) | 4yo G | 156lb | OR - | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/7) | headgear - | last run 33 days | form 3-2 | MARKET 15.6% | 09:00 median 5.50 | Matchbook 5.90
    comment: Carrying 156 lb is the one reservation after 33 days off.
    DATA: model 10.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 2 Apr Kelso NH Flat 16.2f Good 3/6; 18 Nov Hexham NH Flat 16f Good To Soft 2/7 fig 107
    DATA for: Best recent form figure 107, 5 lb above field average; Last-run finishing speed +3.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Magic Feld (hrs_64487983) | 4yo G | 156lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/17) | headgear - | last run 226 days | form 4 | MARKET 15.0% | 09:00 median 5.50 | Matchbook 6.40
    DATA: model 13.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 9 May Haydock NH Flat 15.7f Good To Soft 4/9
    DATA for: Last-run finishing speed +4.5% vs that field (finished strongly)
    DATA against: Returns from a 226-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Saint de Gemix (hrs_17393786319) | 4yo G | 156lb | OR - | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/26) | headgear - | last run 67 days | form F-24 | MARKET 9.7% | 09:00 median 8.25 | Matchbook 10.00
    comment: Saint de Gemix is yet to win in his last three starts, a fourth last time out and a second two starts back, but a fall three starts back and 67 days off make him hard to fancy under 156 lb.
    DATA: model 10.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 15 Oct Perth NH Flat 16f Soft 4/4 fig 97
    DATA against: Best recent form figure 97, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Glitter N Gold (hrs_17397291842) | 4yo G | 156lb | OR - | draw 0 | jockey Patrick Wadge | trainer Sandy Thomson (14d 1/5) | headgear - | last run - days | form - | MARKET 8.1% | 09:00 median 11.00 | Matchbook 11.50
    comment: He carries 156 lb on debut, and with no form to lean on, he is an unexposed type with plenty to prove.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Finsbury Fields (hrs_17396186262) | 4yo G | 156lb | OR - | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 3/20) | headgear h | last run 22 days | form 4 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 20.00
    comment: The main risk is that he's yet to win in recent form and shoulders 156 lb.
    DATA: model 6.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Nov Carlisle NH Flat 17f Good To Soft 4/6 fig 100
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Carlungie (hrs_63323722) | 4yo G | 156lb | OR - | draw 0 | jockey Danny McMenamin | trainer Peter Niven (14d 0/4) | headgear - | wind surgery | last run 254 days | form 5- | MARKET 3.4% | 09:00 median 23.00 | Matchbook 32.00
    comment: Carlungie is lightly raced and unexposed, with just a fifth last time out to go on, and he returns after 254 days off, so a bit of improvement wouldn't surprise while he carries 156 lb.
    DATA: model 10.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Apr Newcastle NH Flat 16.9f Good 5/10
    DATA against: Returns from a 254-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Learn To Fly (hrs_17397293928) | 4yo G | 156lb | OR - | draw 0 | jockey Craig Nichol | trainer Donald Whillans (14d 0/8) | headgear - | last run - days | form - | MARKET 2.5% | 09:00 median 34.00 | Matchbook 44.00
    comment: Learn To Fly is unexposed on the figures, with no recorded form to lean on, so this gelding's debut is a step into the unknown. He carries 156 lb and looks open to improvement.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Ponteland (hrs_57255688) | 5yo G | 156lb | OR - | draw 0 | jockey Nathan Moscrop | trainer David Thompson (14d 0/5) | headgear h (1st time) | last run 447 days | form 7- | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    comment: Ponteland returns from a 447-day absence after a seventh last time out, and he is winless in recent form, which makes him hard to fancy.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 447-day break; Lightly raced: 0 runs in our data, so the model has little to go on
