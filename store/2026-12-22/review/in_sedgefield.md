# Card review packet: Sedgefield, 2026-12-22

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
{"meeting": "sedgefield", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:15 Sedgefield | race_id rac_32308305211 | Roxyfet Sports Lounge For Private Hire Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m3f188y | going Good | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Lone leader - Myluckymaker is the only habitual front-runner and may be allowed an easy lead.
- Midday Rendezvous (hrs_62549242) | 6yo G | 161lb | OR - | draw 0 | jockey Ian Power | trainer Jennie Candlish (14d 4/25) | headgear - | last run 21 days | form 11-1 | MARKET 33.3% | 09:00 median 2.75 | Matchbook 2.94
    DATA: model 28.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 Mar Newcastle NH Flat 16.9f Good To Soft 1/12; 20 Apr Kelso NH Flat 16.2f Good 1/6; 1 Dec Sedgefield Hurdle 17f Good 1/4 fig 101
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly); Good recent finishing positions
- Myluckymaker (hrs_59186323) | 5yo M | 154lb | OR 113 | draw 0 | jockey Brian Hughes | trainer Daragh Bourke (14d 2/8) | headgear - | last run 63 days | form -22213 | MARKET 30.9% | 09:00 median 2.88 | Matchbook 3.20
    DATA: model 40.1% | style Leader (led 29% of runs) | runs in data 7 | last 3: 18 Sep Downpatrick NH Flat 17.8f Good 2/12; 5 Oct Fairyhouse Hurdle 16f Good 1/6; 20 Oct Hexham Hurdle 20f Good 3/5 fig 105
    DATA for: Trainer 25% wins (2/8), last 14 days; Good recent finishing positions; Pace: may get an uncontested lead
- Mysterland (hrs_64388695) | 4yo G | 161lb | OR - | draw 0 | jockey David Bass | trainer Charlie Longsdon (14d 5/14) | headgear - | last run 36 days | form 411 | MARKET 29.0% | 09:00 median 3.00 | Matchbook 3.55
    DATA: model 25.1% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 14 May Fontwell NH Flat 17.7f Good 4/12; 18 Oct Sedgefield NH Flat 17f Good 1/5 fig 107; 16 Nov Plumpton Hurdle 20.5f Good To Soft 1/6 fig 107
    DATA for: Trainer 36% wins (5/14), last 14 days; Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Mhordart (hrs_59491810) | 5yo G | 154lb | OR 100 | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 1/3) | headgear - | last run 21 days | form 78-772 | MARKET 5.4% | 09:00 median 17.00 | Matchbook 18.50
    DATA: model 3.3% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 10 Oct Hexham Hurdle 16.2f Good 7/9; 5 Nov Newcastle Hurdle 20.5f Good 7/8; 1 Dec Sedgefield Hurdle 20f Good 2/5 fig 111
    DATA for: Best recent form figure 111, 7 lb above field average
- Doagh (hrs_17395447818) | 5yo G | 154lb | OR - | draw 0 | jockey James Murray(10) | trainer Mickey Bowen (14d 1/14) | headgear - | last run 21 days | form 15 | MARKET 1.4% | 09:00 median 67.00 | Matchbook 75.00
    DATA: model 3.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Dec Sedgefield Hurdle 20f Good 5/5 fig 94
    DATA against: Best recent form figure 94, 10 lb below field average; Last-run finishing speed -3.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 12:45 Sedgefield | race_id rac_32308307148 | Sedgefield Racecourse For Outdoor Events EBF 'National Hunt' Maiden Hurdle Race (Qualifier) (GBB Race)
Hurdle | Class 4 | 2m0f178y | going Good | Turf | 3 runners | rating band - | age 4-6yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Popton Point (hrs_59025540) | 5yo M | 151lb | OR 105 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 4/25) | headgear - | last run 13 days | form 112-32 | MARKET 51.4% | 09:00 median 1.83 | Matchbook 1.91
    DATA: model 43.6% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 7 Mar Ayr NH Flat 16f Soft 2/3; 24 Nov Southwell Hurdle 16f Good 3/12 fig 100; 9 Dec Hexham Hurdle 16f Good 2/11 fig 107
    DATA for: Last-run finishing speed +3.9% vs that field (finished strongly); Good recent finishing positions
- Junior Minister (hrs_17393906264) | 5yo G | 158lb | OR - | draw 0 | jockey Jonathan England | trainer Sam England (14d 3/14) | headgear - | last run 37 days | form 2-15 | MARKET 38.8% | 09:00 median 2.31 | Matchbook 2.56
    DATA: model 39.2% | style Unknown | runs in data 2 | last 3: 22 Oct Carlisle NH Flat 17f Good 1/5 fig 105; 15 Nov Cheltenham NH Flat 16.5f Good 5/10
    DATA for: Trainer 21% wins (3/14), last 14 days; Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Close House (hrs_62425188) | 5yo G | 158lb | OR - | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 1/3) | headgear h | last run 16 days | form 3-33F | MARKET 9.8% | 09:00 median 9.00 | Matchbook 10.50
    DATA: model 17.2% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 29 Sep Sedgefield NH Flat 16.8f Good 3/3; 13 Nov Sedgefield Hurdle 17f Good 3/7 fig 102; 6 Dec Kelso Hurdle 16f Good F/14
    DATA against: Fell or unseated in 1 of its last 2 jumps runs

## 1:15 Sedgefield | race_id rac_32308309085 | MW Civils And Groundworks Handicap Steeple Chase (Go North Monet's Garden Series Qualifier) (GBB Race)
Chase | Class 4 | 2m3f65y | going Good | Turf | 5 runners | rating band 0-120 | age 4yo+
DATA pace: Even - Two likely leaders (Lewisham Grove, Nevershedatear). A fair, even gallop is most likely.
- Nevershedatear (hrs_50412649) | 5yo M | 150lb | OR 102 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 4/28) | headgear - | last run 25 days | form 25-411 | MARKET 33.0% | 09:00 median 2.75 | Matchbook 2.96
    DATA: model 25.9% | style Prominent (led 43% of runs) | runs in data 8 | last 3: 16 May Bangor-on-Dee Hurdle 19.6f Good 4/11; 30 Oct Uttoxeter Chase 20f Good 1/11 fig 92; 27 Nov Musselburgh Chase 20.5f Good To Soft 1/6 fig 99
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 99, 8 lb below field average; Official rating 102, 9 lb below field average
- Doctor Blue (hrs_40186419) | 6yo G | 168lb | OR 120 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 0/5) | headgear p | wind surgery | last run 74 days | form 2165-P | MARKET 23.3% | 09:00 median 3.75 | Matchbook 4.40
    DATA: model 15.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 28 Feb Newbury Hurdle 16.3f Good To Soft 5/7; 9 Oct Chepstow Hurdle 16.1f Good To Soft PU/17
    DATA for: Official rating 120, 9 lb above field average
    DATA against: Carries 9 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over fences in our data
- Away For The Night (hrs_47684994) | 7yo G | 159lb | OR 111 | draw 0 | jockey Bryan Carver | trainer Alex Hales (14d 0/10) | headgear - | last run 22 days | form 1-2131 | MARKET 18.4% | 09:00 median 5.00 | Matchbook 5.10
    comment: Away For The Night arrives in cracking form, a winner last time out and three wins in his last five starts, with a third two starts back and a second four starts back, and he has run on today's going before. The risk is the 159 lb he must carry.
    DATA: model 29.5% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 12 Oct Worcester Chase 16.5f Good To Soft 1/9; 3 Nov Lingfield Chase 16f Good 3/8 fig 107; 30 Nov Plumpton Chase 17f Good To Soft 1/6 fig 108
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Lewisham Grove (hrs_50188915) | 5yo G | 165lb | OR 117 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 4/25) | headgear - | last run 29 days | form 152-V6 | MARKET 15.5% | 09:00 median 5.50 | Matchbook 6.60
    comment: The risk is a sixth last time out, and he carries 165 lb off 29 days since that run.
    DATA: model 14.4% | style Leader (led 38% of runs) | runs in data 4 | last 3: 31 Jan Musselburgh Hurdle 23.8f Good To Soft 5/5; 13 Mar Doncaster Hurdle 16.6f Good To Soft 2/4; 23 Nov Huntingdon Hurdle 19.5f Good 6/10 fig 114
    DATA for: Best recent form figure 114, 7 lb above field average; Official rating 117, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average; Race comments mention jumping mistakes in 3 of its last 4 runs; First run over fences in our data
- Rock Dj (hrs_50402485) | 6yo G | 151lb | OR 103 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 3/17) | headgear t (1st time) | last run 68 days | form 5452-5 | MARKET 9.9% | 09:00 median 9.00 | Matchbook 10.00
    comment: The risk is a 68-day layoff, plus 151 lb on an official mark of 103.
    DATA: model 14.9% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 21 Mar Kelso Hurdle 20.9f Good To Soft 5/14; 13 Apr Hexham Hurdle 20.1f Good 2/10; 15 Oct Perth Chase 20f Soft 5/7
    DATA for: Carries 8 lb less than average; First-time headgear
    DATA against: Official rating 103, 8 lb below field average

## 1:45 Sedgefield | race_id rac_32308311022 | Winning Connections Conference Hire Handicap Hurdle Race (Go North Sea Pigeon Series Qualifier)
Hurdle | Class 5 | 2m0f178y | going Good | Turf | 9 runners | rating band 0-105 | age 3yo+
DATA pace: Even - Two likely leaders (Ez Tiger, Character Testing). A fair, even gallop is most likely.
- Shah (hrs_17393195981) | 5yo G | 144lb | OR 81 | draw 0 | jockey Jonathan England | trainer Sam England (14d 3/14) | headgear - | last run 28 days | form -21777 | MARKET 19.4% | 09:00 median 4.50 | Matchbook 5.00 | CHECK (skip line 4.27)
    comment: Shah showed promise with a win four starts back and a second five starts back, but he has finished seventh in each of his last three, so he is still unexposed and open to improvement. He returns after 28 days carrying 144 lb.
    DATA: model 5.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 16 Oct Uttoxeter Hurdle 16f Good 7/10; 7 Nov Uttoxeter Hurdle 16f Good 7/13; 24 Nov Southwell Hurdle 16f Good 7/12
    DATA for: Trainer 21% wins (3/14), last 14 days; Carries 14 lb less than average
    DATA against: Official rating 81, 14 lb below field average; Poor recent finishing positions
- Character Testing (hrs_35336427) | 5yo G | 162lb | OR 99 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 3/17) | headgear tv | last run 21 days | form 442162 | MARKET 17.8% | 09:00 median 4.50 | Matchbook 5.80
    comment: Second last time out and a winner three starts back, he has been consistent, and he has run over today's trip and going, but a sixth two runs ago and 162 lb on an official mark of 99 make life tough.
    DATA: model 10.4% | style Leader (led 54% of runs) | runs in data 19 | last 3: 3 Nov Sedgefield Hurdle 17f Good 1/11 fig 99; 13 Nov Southwell Hurdle 16f Good 6/11 fig 76; 1 Dec Sedgefield Hurdle 17f Good 2/8 fig 100
    DATA for: Best recent form figure 100, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Langton Wold (hrs_25027233) | 7yo G | 151lb | OR 88 | draw 0 | jockey Brian Hughes | trainer Brian Ellison (14d 1/13) | headgear tp | last run 21 days | form /54U33 | MARKET 16.3% | 09:00 median 5.50 | Matchbook 5.80
    comment: Langton Wold arrives on a solid note with a third last time out and another third two starts back, and he has run over today's trip and going before. Yet he is winless in his last five and carries 151 lb off an official mark of 88, which limits the margin for error.
    DATA: model 12.3% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 10 Oct Hexham Chase 15.6f Good UR/7; 3 Nov Sedgefield Chase 16.5f Good 3/8 fig 89; 1 Dec Sedgefield Hurdle 17f Good 3/8 fig 87
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 89, 6 lb below field average; Official rating 88, 7 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Inca Prince (hrs_22607284) | 8yo G | 162lb | OR 99 | draw 0 | jockey Sean Quinlan | trainer Ruth Jefferson (14d 1/6) | headgear h | last run 310 days | form /6432- | MARKET 14.9% | 09:00 median 6.00 | Matchbook 6.40
    comment: Inca Prince was second last time out and third two starts back, a rising profile for a gelding who has run over today's trip and on this going before.
    DATA: model 20.4% | style Unknown | runs in data 2 | last 3: 25 Jan Sedgefield Hurdle 16.8f Good To Soft 3/7; 15 Feb Musselburgh Hurdle 15.6f Soft 2/9
    DATA for: Good recent finishing positions
    DATA against: Returns from a 310-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Zenato (hrs_37774513) | 5yo G | 164lb | OR 101 | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 4/27) | headgear tp (1st time) | last run 20 days | form 15-PP4 | MARKET 10.3% | 09:00 median 8.50 | Matchbook 9.40
    comment: The main risk is the 164 lb burden, plus two pulled-up runs before that.
    DATA: model 7.2% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 16 Oct Uttoxeter Hurdle 16f Good PU/10; 12 Nov Hereford Hurdle 16f Good To Firm PU/9; 2 Dec Catterick Hurdle 15.5f Good 4/8 fig 100
    DATA for: Best recent form figure 100, 5 lb above field average; Official rating 101, 6 lb above field average; First-time headgear
    DATA against: Carries 6 lb more than average; Pulled up in 2 of its last 3 jumps runs
- Snapaudaciaheros (hrs_412652912) | 6yo M | 144lb | OR 81 | draw 0 | jockey Charlie Maggs | trainer Rebecca Menzies (14d 3/21) | headgear tb (1st time) | last run 12 days | form 173584 | MARKET 8.3% | 09:00 median 10.00 | Matchbook 12.50
    comment: Snapaudaciaheros was fourth last time out and only 12 days ago, but she has just one win in her last six, a victory six starts back, and was eighth two starts back.
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 3 Nov Sedgefield Hurdle 17f Good 5/11 fig 80; 27 Nov Doncaster Hurdle 19.5f Good 8/8; 10 Dec Newcastle Hurdle 17f Good 4/10 fig 80
    DATA for: Carries 14 lb less than average; First-time headgear
    DATA against: Best recent form figure 80, 15 lb below field average; Official rating 81, 14 lb below field average
- Bruce Banner (hrs_44015860) | 4yo G | 164lb | OR 101 | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 3/21) | headgear p | last run 25 days | form 1P-24 | MARKET 6.1% | 09:00 median 15.00 | Matchbook 15.50
    comment: The main risk is the 164 lb he must carry.
    DATA: model 9.9% | style Prominent (led 23% of runs) | runs in data 13 | last 3: 16 Oct Newcastle (AW) Flat 12.5f Standard 9/12 fig 44; 9 Nov Carlisle Hurdle 17f Good To Soft 2/14 fig 103; 27 Nov Musselburgh Hurdle 15.5f Soft 4/6 fig 94
    DATA for: Best recent form figure 103, 8 lb above field average; Official rating 101, 6 lb above field average
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 3 jumps runs
- Ez Tiger (hrs_24141264) | 9yo G | 168lb | OR 105 | draw 0 | jockey Bryan Carver | trainer Alex Hales (14d 0/10) | headgear t | last run 11 days | form 279132 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 19.00
    comment: Ez Tiger arrives in good heart, second last time out and fresh from a win three starts back, and he has run over today's trip and going before after just 11 days off.
    DATA: model 20.7% | style Leader (led 43% of runs) | runs in data 6 | last 3: 19 Oct Plumpton Hurdle 16f Good 1/6 fig 100; 5 Nov Plumpton Hurdle 16f Good 3/4 fig 98; 11 Dec Doncaster Hurdle 16.5f Good 2/5 fig 100
    DATA for: Best recent form figure 100, 5 lb above field average; Official rating 105, 10 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 10 lb more than average; Aged 9, older than most of this field
- Fedneys Park (hrs_40096070) | 6yo M | 160lb | OR 97 | draw 0 | jockey Richie McLernon | trainer Ben Haslam (14d 0/5) | headgear - | last run 102 days | form 04-000 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 70.00
    comment: Fedneys Park is winless in her last five, unplaced in three of her last four and a fourth four starts back the best of it, and she returns after 102 days off.
    DATA: model 8.1% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 16 May Wexford Hurdle 17f Good To Yielding 10/14; 14 Jun Downpatrick Hurdle 17.8f Good 10/10; 11 Sep Ballinrobe Chase 17.2f Good To Yielding 13/16
    DATA against: Last-run finishing speed -9.4% vs that field (faded); Poor recent finishing positions; Returns from a 102-day break

## 2:15 Sedgefield | race_id rac_32308312959 | Virtus FM Handicap Steeple Chase (Go North One Man Series Qualifier)
Chase | Class 5 | 2m0f77y | going Good | Turf | 6 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Applejack Poet is the only habitual front-runner and may be allowed an easy lead.
- Yourcardismarked (hrs_59367203) | 5yo G | 158lb | OR 90 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 4/25) | headgear t | last run 28 days | form 5805-2 | MARKET 43.5% | 09:00 median 2.10 | Matchbook 2.18
    comment: Yourcardismarked arrives in his best form, a second last time out after a fifth two starts back, and has run over today's trip and going before.
    DATA: model 22.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 14 Mar Fontwell Hurdle 17.7f Soft 10/11; 21 Apr Ffos Las Hurdle 20f Good 5/10; 24 Nov Southwell Hurdle 16f Good 2/14 fig 93
    DATA for: Best recent form figure 93, 4 lb above field average; Official rating 90, 8 lb above field average
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; First run over fences in our data
- Alidam (hrs_52741367) | 5yo G | 168lb | OR 100 | draw 0 | jockey William Shanahan(5) | trainer Jennie Candlish (14d 4/25) | headgear ht | last run 21 days | form 39-021 | MARKET 24.0% | 09:00 median 3.75 | Matchbook 4.00
    comment: Alidam arrives in cracking nick, a winner last time out and second two starts back, just 21 days ago, and he has run over today's trip and on this going before.
    DATA: model 17.8% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 7 Jun Perth Hurdle 16.2f Good 11/12; 13 Nov Sedgefield Chase 19.5f Good 2/5 fig 90; 1 Dec Sedgefield Chase 21f Good 1/7 fig 96
    DATA for: Best recent form figure 96, 7 lb above field average; Official rating 100, 18 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 17 lb more than average
- Applejack Poet (hrs_30541329) | 9yo G | 152lb | OR 84 | draw 0 | jockey Callum Pritchard | trainer Barry Murphy (14d 1/4) | headgear p | last run 20 days | form 8F3213 | MARKET 13.6% | 09:00 median 6.50 | Matchbook 7.40
    comment: Applejack Poet arrives in sound form, third last time out, a winner two starts back and second three starts back, and he's fresh enough after 20 days off. He has run over today's trip and going, though 152 lb is a hefty burden off a mark of 84.
    DATA: model 17.7% | style Leader (led 57% of runs) | runs in data 11 | last 3: 17 Oct Stratford Chase 17f Good 2/4 fig 75; 3 Nov Sedgefield Chase 16.5f Good 1/8 fig 84; 2 Dec Catterick Chase 15.5f Good 3/4 fig 81
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Best recent form figure 84, 5 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Huit Reflets (hrs_24555363) | 9yo G | 146lb | OR 78 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 3/17) | headgear v | last run 25 days | form 267644 | MARKET 12.2% | 09:00 median 7.25 | Matchbook 8.00
    comment: Huit Reflets is winless in his last six, with a fourth last time out, another fourth two starts back and a run of sixth and seventh finishes before that, so he is hard to fancy. He has run over today's trip and going and the 25-day break is no concern, but 146 lb is a big burden.
    DATA: model 21.4% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 20 Oct Hexham Hurdle 16f Good 6/10 fig 83; 3 Nov Sedgefield Chase 16.5f Good 4/8 fig 75; 27 Nov Musselburgh Chase 20.5f Good To Soft 4/6 fig 70
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 5 lb less than average
    DATA against: Best recent form figure 83, 6 lb below field average
- Zara's Universe (hrs_20496224) | 10yo M | 142lb | OR 69 | draw 0 | jockey Danny McMenamin | trainer Andrew Crook (14d 0/1) | headgear v (1st time) | wind surgery | last run 50 days | form 2745-7 | MARKET 4.1% | 09:00 median 19.00 | Matchbook 28.00
    comment: Zara's Universe is winless in her last five, with a seventh last time out and a fifth before that, and she returns after 50 days off. She has run over today's trip and on this going, and a second five starts back shows ability, but 142 lb makes life tough.
    DATA: model 9.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 1 Jan Catterick Chase 15.7f Good 4/5; 24 Feb Catterick Chase 15.7f Good To Soft 5/9; 2 Nov Southwell Hurdle 20.5f Good 7/11
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Official rating 69, 13 lb below field average; Last-run finishing speed -3.8% vs that field (faded)
- Red Trail (hrs_29509753) | 7yo M | 142lb | OR 69 | draw 0 | jockey Charlie Maggs | trainer Mike Sowersby (14d 0/3) | headgear t | last run 26 days | form 0P567P | MARKET 2.5% | 09:00 median 26.00 | Matchbook 60.00
    comment: The risk is obvious: she was pulled up last time out and is winless in her last six starts.
    DATA: model 11.7% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 28 Aug Sedgefield Hurdle 16.8f Good 6/10; 14 Sep Sedgefield Hurdle 16.8f Good 7/10; 26 Nov Market Rasen Chase 19f Good To Soft PU/9
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 69, 13 lb below field average; Poor recent finishing positions; Pulled up in 2 of its last 5 jumps runs

## 2:45 Sedgefield | race_id rac_32308314896 | SG Petch Hyundai Durham Handicap Hurdle Race
Hurdle | Class 5 | 2m3f188y | going Good | Turf | 8 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Charles Morin is the only habitual front-runner and may be allowed an easy lead.
- Luckie Devil (hrs_48953142) | 6yo G | 150lb | OR 82 | draw 0 | jockey Ella McGarry(10) | trainer Nicky Richards (14d 4/12) | headgear - | last run 11 days | form P-9711 | MARKET 47.8% | 09:00 median 1.83 | Matchbook 1.93
    comment: The one concern is carrying 150 lb after those wins.
    DATA: model 25.9% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 23 Sep Perth Hurdle 23.9f Good 7/12; 3 Nov Sedgefield Hurdle 20f Good 1/11 fig 77; 11 Dec Doncaster Hurdle 19.5f Good 1/7 fig 78
    DATA for: Trainer 33% wins (4/12), last 14 days; Last-run finishing speed +6.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Natural Ability (hrs_29212890) | 8yo G | 155lb | OR 87 | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 1/3) | headgear tv | last run 21 days | form -P7161 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 6.80
    comment: Natural Ability won last time out and has two wins in his last five, with a sixth two starts back, a win three starts back, and a fresh 21-day gap; he has run over today's trip and going.
    DATA: model 19.2% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 18 Oct Sedgefield Hurdle 20f Good 1/8 fig 83; 3 Nov Sedgefield Chase 16.5f Good 6/8 fig 74; 1 Dec Sedgefield Hurdle 17f Good 1/8 fig 87
    DATA for: Best recent form figure 87, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs
- The Foreman (hrs_30084992) | 8yo G | 149lb | OR 81 | draw 0 | jockey Oscar Palmer(5) | trainer Joel Parkinson & Sue Smith (14d 1/13) | headgear - | last run 35 days | form 8/66-9 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 10.00
    comment: The Foreman is hard to fancy, winless in his last four with a ninth last time out, a sixth two starts back, another sixth three starts back and an eighth four starts back.
    DATA: model 10.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 16 Feb Carlisle Hurdle 17f Good To Soft 6/10; 8 Mar Carlisle Hurdle 17f Good To Soft 6/10; 17 Nov Carlisle Hurdle 17f Soft 9/10
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 81, 5 lb below field average; Poor recent finishing positions
- Rupert The Prince (hrs_50036413) | 4yo G | 146lb | OR 78 | draw 0 | jockey Charlie Maggs | trainer Rebecca Menzies (14d 3/21) | headgear tb | last run 15 days | form 8-258 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 15.50
    comment: Rupert The Prince is hard to fancy, beaten into eighth last time out and a fifth two starts back, and he is winless in his last four despite a second three starts back.
    DATA: model 5.4% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 4 Jul Carlisle Flat 17.2f Good 5/6; 17 Nov Carlisle Hurdle 17f Soft 5/9; 7 Dec Musselburgh Hurdle 15.5f Good To Soft 8/13 fig 63
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 63, 17 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Official rating 78, 8 lb below field average
- T Or Coffey (hrs_36470994) | 5yo G | 168lb | OR 100 | draw 0 | jockey Lewis Stones(3) | trainer Jennie Candlish (14d 4/25) | headgear t | last run 88 days | form 31-683 | MARKET 6.6% | 09:00 median 11.00 | Matchbook 17.50
    comment: T Or Coffey signed off with a third last time out and has a win four starts back, with experience of today's trip and going, while 168 lb is a hefty burden off an official mark of 100. The main risk is an 88-day break, so fitness is the question.
    DATA: model 9.4% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 22 Jul Worcester Hurdle 16f Good 6/7; 25 Aug Stratford Hurdle 18.7f Good To Firm 8/8; 25 Sep Worcester Hurdle 16f Good 3/9
    DATA for: Official rating 100, 14 lb above field average
    DATA against: Carries 14 lb more than average
- Farmer Jimmy (hrs_40205879) | 6yo G | 160lb | OR 92 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 3/17) | headgear - | last run 270 days | form 4P764- | MARKET 6.6% | 09:00 median 12.00 | Matchbook 15.50
    DATA: model 15.2% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 22 Jan Wetherby Hurdle 24.1f Soft 7/9; 18 Feb Southwell Hurdle 20.4f Soft 6/11; 27 Mar Wetherby Hurdle 24.1f Good 4/15
    DATA for: Official rating 92, 6 lb above field average; Last-run finishing speed +4.8% vs that field (finished strongly)
    DATA against: Carries 6 lb more than average; Returns from a 270-day break
- Charles Morin (hrs_37673370) | 5yo G | 144lb | OR 76 | draw 0 | jockey Callum Pritchard | trainer Barry Murphy (14d 1/4) | headgear b | last run 19 days | form 4-6826 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 18.00
    comment: Charles Morin was a sixth last time out after a second two starts back, and he is winless in his last five, though 19 days since his last run keeps him fit.
    DATA: model 10.9% | style Prominent (led 43% of runs) | runs in data 15 | last 3: 26 Oct Hereford Hurdle 19.5f Good To Firm 8/12; 3 Nov Sedgefield Hurdle 20f Good 2/11 fig 81; 3 Dec Leicester Hurdle 20.5f Soft (g/s Places (straight) Good, G/f Places (r)) 6/7
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 10 lb less than average
    DATA against: Official rating 76, 10 lb below field average
- Dramatic License (hrs_40553499) | 6yo G | 161lb | OR 93 | draw 0 | jockey Callum Bewley | trainer John Wainwright (14d 0/1) | headgear t | last run 27 days | form 0P-P77 | MARKET 3.0% | 09:00 median 29.00 | Matchbook 38.00
    DATA: model 3.9% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 8 May Market Rasen Hurdle 23.1f Good PU/8; 30 Oct Wetherby Hurdle 21.5f Good 7/11 fig 93; 25 Nov Wetherby Hurdle 19.5f Good 7/8
    DATA for: Best recent form figure 93, 13 lb above field average; Official rating 93, 7 lb above field average
    DATA against: Last-run finishing speed -8.9% vs that field (faded); Poor recent finishing positions; Carries 7 lb more than average; Pulled up in 2 of its last 5 jumps runs

## 3:15 Sedgefield | race_id rac_32308316833 | Patricia Hodgson Is Nearly 70 Mares' Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m0f178y | going Good | Turf | 12 runners | rating band - | age 4-5yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Sarah's Sister (hrs_17395397754) | 4yo F | 156lb | OR - | draw 0 | jockey Harry Reed | trainer Nick Scholfield (14d 2/10) | headgear - | last run 38 days | form 17 | MARKET 33.5% | 09:00 median 2.50 | Matchbook 2.64
    comment: The main risk is the 156 lb she must carry.
    DATA: model 5.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Cheltenham NH Flat 16.5f Good 7/10 fig 105
    DATA for: Best recent form figure 105, 6 lb above field average; Trainer 20% wins (2/10), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Izzy Tin (hrs_17397334605) | 4yo F | 156lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 4/27) | headgear - | last run - days | form - | MARKET 14.2% | 09:00 median 5.50 | Matchbook 6.80
    comment: Unraced and open to any amount of improvement, Izzy Tin makes her debut with no form to assess, so she is an unexposed filly who must show what she can do. She carries 156 lb.
    DATA: model 8.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Slainte Mo Chara (hrs_17395667891) | 4yo F | 156lb | OR - | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 1/3) | headgear - | last run 32 days | form 2 | MARKET 10.8% | 09:00 median 7.00 | Matchbook 9.20
    comment: The main risk is the 156 lb she carries, and she is yet to win in her recent form.
    DATA: model 7.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Nov Catterick NH Flat 15.5f Good 2/7 fig 100
    DATA for: Last-run finishing speed +4.3% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Mini Kate (hrs_17397337734) | 4yo F | 156lb | OR - | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 0/5) | headgear - | last run - days | form - | MARKET 9.1% | 09:00 median 7.50 | Matchbook 12.00
    comment: Unraced and open to plenty of improvement, Mini Kate makes her debut with no form to assess, so she's an unknown quantity. She carries 156 lb, and everything about her remains to be revealed.
    DATA: model 8.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Chiquita Milano (hrs_64522941) | 4yo F | 156lb | OR - | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 2/10) | headgear - | last run 50 days | form 38 | MARKET 8.4% | 09:00 median 9.50 | Matchbook 11.00
    comment: The main risk is an eighth last time out and a 50-day absence.
    DATA: model 12.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 11 May Southwell NH Flat 15.8f Good 3/10; 2 Nov Southwell NH Flat 16f Good 8/12 fig 94
    DATA for: Trainer 20% wins (2/10), last 14 days; Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Best recent form figure 94, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Yeats' Legacy (hrs_17397338777) | 4yo F | 156lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 4/28) | headgear - | wind surgery | last run - days | form - | MARKET 7.1% | 09:00 median 11.00 | Matchbook 14.00
    comment: Yeats' Legacy is unexposed and open to improvement, with no recorded form on her debut, so there is nothing to mark her down on. She carries 156 lb, and the stable's plans for her remain a mystery.
    DATA: model 8.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Lucky Linda (hrs_17397336691) | 4yo F | 156lb | OR - | draw 0 | jockey James Murray(10) | trainer Mickey Bowen (14d 1/14) | headgear - | last run - days | form - | MARKET 4.2% | 09:00 median 17.00 | Matchbook 27.00
    comment: Lucky Linda is an unraced filly with no form to assess, so she is wholly unexposed and open to improvement. She carries 156 lb on debut, and there is nothing yet to show what she can do.
    DATA: model 8.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Brown Eyes Falco (hrs_17395978705) | 4yo F | 156lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 3/17) | headgear - | last run 27 days | form 4 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 25.00
    comment: Carrying 156 lb is the one reservation, but her fitness and conditions suit.
    DATA: model 6.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Nov Wetherby NH Flat 16f Good 4/9 fig 103
    DATA for: Best recent form figure 103, 4 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Lily's Wish (hrs_17397335648) | 4yo F | 156lb | OR - | draw 0 | jockey Jack Power(5) | trainer Joel Parkinson & Sue Smith (14d 1/13) | headgear - | last run - days | form - | MARKET 3.0% | 09:00 median 26.00 | Matchbook 40.00
    comment: Lily's Wish is unraced, so she's a clean slate with no form to go on and plenty of scope to improve. She carries 156 lb on debut, and with nothing on her record she's unexposed.
    DATA: model 8.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Fortuna Nova (hrs_17397333562) | 4yo F | 156lb | OR - | draw 0 | jockey Nathan Moscrop | trainer Jessica Bedi (14d 0/7) | headgear - | last run 45 days | form P2 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 60.00
    comment: Lightly raced and unexposed, Fortuna Nova showed promise when second last time out, following a pulled up effort two starts back, and she looks open to further progress. She returns after 45 days off and is yet to win in her last two starts, carrying 156 lb.
    DATA: model 8.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Grey Day (hrs_17391470859) | 4yo F | 156lb | OR - | draw 0 | jockey Joshua Thompson(5) | trainer Micky Hammond & Becky Smith (14d 2/14) | headgear - | last run 116 days | form 8 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 55.00
    comment: Grey Day was only eighth on her last start and returns after 116 days off, so she is hard to fancy, though she has run over today's trip and on this going before. Carrying 156 lb is a stiff ask for a winless filly.
    DATA: model 8.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Aug Sedgefield NH Flat 16.8f Good 8/9
    DATA against: Returns from a 116-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Betsy Bluesky (hrs_17395167251) | 4yo F | 156lb | OR - | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 0/8) | headgear - | last run 43 days | form 5 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 60.00
    comment: Betsy Bluesky was only fifth last time out and is yet to win in her recent form, so she is hard to fancy after 43 days off under 156 lb.
    DATA: model 7.3% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 9 Nov Carlisle NH Flat 17f Good To Soft 5/11 fig 93
    DATA against: Best recent form figure 93, 6 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
