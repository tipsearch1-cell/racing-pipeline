# Card review packet: Huntingdon, 2026-12-06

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
{"meeting": "huntingdon", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:15 Huntingdon | race_id rac_32306695564 | Sky Bet For The Fans Conditional Jockeys' Handicap Hurdle Race
Hurdle | Class 4 | 2m4f145y | going Good | Turf | 6 runners | rating band 0-110 | age 3yo+
DATA pace: Lone leader - Molly's Lad is the only habitual front-runner and may be allowed an easy lead.
- Nobody Told Me (hrs_31259193) | 6yo G | 152lb | OR 87 | draw 0 | jockey Harry Atkins(3) | trainer Dan Skelton (14d 30/105) | headgear - | last run 3 days | form 43-111 | MARKET 46.1% | 09:00 median 2.00 | Matchbook 2.04
    comment: In his favour, he has run over today's trip and going, and his yard is in cracking form.
    DATA: model 13.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 24 Nov Southwell Hurdle 16f Good 1/14 fig 85; 27 Nov Doncaster Hurdle 16.5f Good 1/9 fig 75; 3 Dec Leicester Hurdle 15.5f Soft (g/s Places (straight) Good, G/f Places (r)) 1/4 fig 82
    DATA for: Trainer 29% wins (30/105), last 14 days; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 85, 9 lb below field average; Official rating 87, 13 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Molly's Lad (hrs_57686993) | 4yo G | 168lb | OR 110 | draw 0 | jockey Fern O'Brien(3) | trainer Fergal O'Brien (14d 4/37) | headgear - | last run 27 days | form 532B-1 | MARKET 21.4% | 09:00 median 4.00 | Matchbook 4.60
    comment: Winner last time out and ahead of a second and a third in his previous completed runs, Molly's Lad arrives fresh after 27 days and has run on today's going before; the main risk is 168 lb, a hefty burden off an official mark of 110.
    DATA: model 31.6% | style Leader (led 43% of runs) | runs in data 5 | last 3: 8 Mar Carlisle Hurdle 17f Good To Soft 2/4; 31 Mar Bangor-on-Dee Hurdle 16.7f Good BD/7; 9 Nov Stratford Hurdle 18.5f Good To Soft 1/7 fig 107
    DATA for: Best recent form figure 107, 13 lb above field average; Official rating 110, 10 lb above field average; Pace: may get an uncontested lead
    DATA against: Carries 9 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Asta La Vista (hrs_56338317) | 5yo G | 152lb | OR 94 | draw 0 | jockey Joe Anderson | trainer Tom Britten (14d 0/2) | headgear - | last run 21 days | form 835-24 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.60
    comment: Fit after 21 days, Asta La Vista was fourth last time out and a second two starts back, and he has run over today's trip and going before.
    DATA: model 16.4% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 21 Apr Ffos Las Hurdle 15.8f Good 5/7; 16 May Bangor-on-Dee Hurdle 19.6f Good 2/11; 15 Nov Fontwell Hurdle 21.5f Soft 4/8 fig 88
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 88, 6 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 94, 6 lb below field average
- A Good Yomp (hrs_39488302) | 7yo G | 155lb | OR 97 | draw 0 | jockey Shane Quinlan | trainer Andrew Martin (14d 0/2) | headgear h | last run 13 days | form 34-154 | MARKET 12.5% | 09:00 median 6.50 | Matchbook 8.40
    comment: A Good Yomp has a winner three starts back and a third five starts back, and he's fresh from a fourth last time out just 13 days ago, having run over today's trip and going before.
    DATA: model 15.9% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 15 May Aintree Hurdle 16.9f Good 1/10; 3 Nov Warwick Hurdle 16f Good 5/11 fig 95; 23 Nov Kempton Hurdle 16f Good 4/9 fig 91
- Easter Icon (hrs_30381484) | 7yo G | 159lb | OR 101 | draw 0 | jockey Megan Bevan(8) | trainer Gary Brown (14d 0/3) | headgear - | last run 28 days | form 4B-1F5 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 21.00
    comment: Easter Icon is hard to fancy after a fifth last time out, a fall two starts back and another interrupted run in his last five, though he did win three starts back and has run on today's going.
    DATA: model 6.9% | style Held up (led 3% of runs) | runs in data 9 | last 3: 28 Aug Fontwell Hurdle 21.7f Good F/5; 11 Oct Goodwood Flat 16f Good To Soft 8/12; 8 Nov Sandown Hurdle 16f Good To Soft 5/7 fig 96
    DATA against: Fell or unseated in 2 of its last 5 jumps runs
- Greatness Awaits (hrs_25795413) | 7yo G | 168lb | OR 110 | draw 0 | jockey Benjamin Macey | trainer Sarah Humphrey (14d 0/3) | headgear tb | last run 357 days | form 45740- | MARKET 1.5% | 09:00 median 51.00 | Matchbook 90.00
    comment: Without a win in his last five, Greatness Awaits has still finished fourth two starts back and fourth five starts back, and he has run over today's trip and going before.
    DATA: model 15.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 110, 10 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 357-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 12:45 Huntingdon | race_id rac_32306697501 | Sky Bet Build A Bet Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f145y | going Good | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Lone leader - Coconut Man is the only habitual front-runner and may be allowed an easy lead.
- Red Acres Max (hrs_58565353) | 5yo G | 158lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 7/22) | headgear - | last run 32 days | form 121-2 | MARKET 49.4% | 09:00 median 1.73 | Matchbook 1.89
    DATA: model 26.2% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 22 Feb Fontwell NH Flat 17.7f Heavy 2/4; 22 Mar Carlisle NH Flat 17f Good To Soft 1/4; 4 Nov Chepstow Hurdle 19.5f Good To Soft 2/14 fig 107
    DATA for: Best recent form figure 107, 8 lb above field average; Trainer 32% wins (7/22), last 14 days; Last-run finishing speed +5.7% vs that field (finished strongly); Good recent finishing positions
- Moments Away (hrs_53148585) | 5yo G | 158lb | OR - | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 0/6) | headgear p (1st time) | last run 31 days | form 325-25 | MARKET 27.7% | 09:00 median 2.88 | Matchbook 3.55
    DATA: model 20.6% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 11 Apr Aintree NH Flat 16.9f Good To Soft 5/20; 1 Oct Southwell Hurdle 20.4f Good 2/5; 5 Nov Newbury Hurdle 16.5f Good To Soft 5/9 fig 106
    DATA for: Best recent form figure 106, 7 lb above field average; First-time headgear
- Coconut Man (hrs_51831409) | 5yo G | 158lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 30/105) | headgear - | wind surgery | last run 19 days | form /128-7 | MARKET 8.2% | 09:00 median 9.50 | Matchbook 12.50
    DATA: model 9.4% | style Leader (led 54% of runs) | runs in data 3 | last 3: 13 Jan Ayr NH Flat 16f Heavy 2/8; 18 Apr Ayr NH Flat 16f Heavy 8/9; 17 Nov Carlisle Hurdle 20f Good To Soft 7/14
    DATA for: Trainer 29% wins (30/105), last 14 days; Pace: may get an uncontested lead
- The Mad Poet (hrs_50907157) | 5yo G | 158lb | OR - | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 30/105) | headgear - | last run 30 days | form 2/56-4 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 26.00
    DATA: model 13.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Mar Newbury NH Flat 16.3f Good To Soft 6/20; 6 Nov Fontwell Hurdle 17.5f Good 4/10
    DATA for: Trainer 29% wins (30/105), last 14 days
    DATA against: Last-run finishing speed -2.7% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Stagge Hyll (hrs_60125856) | 5yo G | 158lb | OR - | draw 0 | jockey Daniel Sansom(3) | trainer Seamus Mullins (14d 2/7) | headgear - | last run 32 days | form 5-3 | MARKET 3.7% | 09:00 median 21.00 | Matchbook 28.00
    DATA: model 7.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 16f Good To Soft 3/13 fig 94
    DATA for: Trainer 29% wins (2/7), last 14 days; Last-run finishing speed +6.9% vs that field (finished strongly)
    DATA against: Best recent form figure 94, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Arc Zoosve (hrs_44785979) | 5yo G | 158lb | OR - | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/8) | headgear - | last run 21 days | form 4-5 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 44.00
    DATA: model 4.1% | style Prominent (led 23% of runs) | runs in data 12 | last 3: 11 Oct Goodwood Flat 16f Good To Soft 12/12; 21 Oct Kempton (AW) Flat 16f Standard / Slow 7/14 fig 75; 15 Nov Cheltenham Hurdle 16.5f Good 5/11
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Mister Realistic (hrs_17394541451) | 4yo G | 158lb | OR - | draw 0 | jockey Tom Cannon | trainer Lucy Wadham (14d 0/4) | headgear - | last run 31 days | form 2-8 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 55.00
    DATA: model 13.3% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newbury NH Flat 16.5f Good To Soft 8/11 fig 99
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Potters Angeltiers (hrs_58686866) | 5yo M | 151lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Matt Crawley (14d 0/3) | headgear - | last run 26 days | form 0736-5 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 140.00
    DATA: model 2.9% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 16 Jan Market Rasen NH Flat 16.6f Good To Soft 6/9; 10 Nov Huntingdon Hurdle 16f Good 5/7 fig 91
    DATA against: Best recent form figure 91, 8 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Egor Flight (hrs_62941081) | 4yo G | 158lb | OR - | draw 0 | jockey Ben Poste | trainer Rosemary Gasson (14d 0/4) | headgear h (1st time) | last run 255 days | form 6- | MARKET 0.5% | 09:00 median 201.00 | Matchbook 260.00
    DATA: model 2.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 26 Mar Chepstow NH Flat 16.1f Good To Soft 6/10
    DATA for: First-time headgear
    DATA against: Returns from a 255-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 1:18 Huntingdon | race_id rac_32306699438 | Sky Bet Acca Freeze Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f171y | going Good | Turf | 16 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Looking For Eight, Port Isaac). A fair, even gallop is most likely.
- Forthfactor (hrs_50187865) | 5yo G | 163lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 30/105) | headgear - | last run 38 days | form /151-1 | MARKET 50.1% | 09:00 median 1.53 | Matchbook 1.79
    DATA: model 14.3% | style Unknown | runs in data 2 | last 3: 11 Apr Aintree NH Flat 16.9f Good To Soft 1/20; 29 Oct Stratford Hurdle 16.5f Good To Soft 1/9 fig 115
    DATA for: Best recent form figure 115, 14 lb above field average; Trainer 29% wins (30/105), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Feel Gut (hrs_57471029) | 4yo G | 156lb | OR 125 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/30) | headgear - | last run 317 days | form 21- | MARKET 30.3% | 09:00 median 2.50 | Matchbook 2.98
    DATA: model 29.6% | style Unknown | runs in data 1 | last 3: 23 Jan Warwick Hurdle 16f Good To Soft 1/7
    DATA for: Last-run finishing speed +4.1% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 317-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Lightning Tiger (hrs_51186898) | 4yo G | 156lb | OR - | draw 0 | jockey Tom Cannon | trainer Charlie Fellowes (14d 3/10) | headgear - | last run 35 days | form 2 | MARKET 6.7% | 09:00 median 9.50 | Matchbook 16.50
    DATA: model 6.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 25 Jul Newcastle Flat 12.4f Standard To Slow 8/13; 4 Sep Haydock Flat 11.6f Heavy 1/12; 1 Nov Huntingdon Hurdle 16f Good 2/10 fig 105
    DATA for: Best recent form figure 105, 4 lb above field average; Trainer 30% wins (3/10), last 14 days; Last-run finishing speed +5.2% vs that field (finished strongly); Good recent finishing positions
- Emerald Quest (hrs_42680638) | 6yo M | 149lb | OR - | draw 0 | jockey Dylan Johnston | trainer Neil Mulholland (14d 2/30) | headgear t | last run 52 days | form 3/14-4 | MARKET 4.8% | 09:00 median 13.00 | Matchbook 25.00
    DATA: model 5.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 22 Jan Huntingdon NH Flat 15.8f Soft 1/10; 9 Apr Aintree NH Flat 16.9f Good To Soft 4/20; 15 Oct Fontwell Hurdle 17.5f Good To Soft 4/6 fig 97
    DATA for: Has won at this trip or further
- Port Isaac (hrs_61718272) | 4yo G | 156lb | OR - | draw 0 | jockey Kielan Woods | trainer Toby Bulgin (14d 0/1) | headgear - | last run 22 days | form 1-92 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 80.00
    DATA: model 4.8% | style Prominent (led 54% of runs) | runs in data 3 | last 3: 13 Mar Doncaster NH Flat 16.6f Good To Soft 1/6; 24 Oct Cheltenham NH Flat 16.5f Good To Soft 9/10; 14 Nov Uttoxeter Hurdle 16f Good 2/7 fig 102
    DATA for: Has won at this trip or further; Good recent finishing positions
- Fleu du Glaye (hrs_64554980) | 4yo G | 156lb | OR - | draw 0 | jockey David Bass | trainer Henry Daly (14d 2/15) | headgear - | last run 29 days | form 335 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 4.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 9 May Killarney NH Flat 17f Good To Yielding 3/13; 8 Jun Roscommon NH Flat 16f Yielding To Soft 3/7; 7 Nov Uttoxeter Hurdle 16f Good 5/13
    DATA for: Good recent finishing positions
- Just Adair (hrs_51650242) | 4yo G | 156lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/32) | headgear t | last run 95 days | form - | MARKET 0.7% | 09:00 median 81.00 | Matchbook 260.00
    DATA: model 7.9% | style Held up (led 3% of runs) | runs in data 4 | last 3: 1 Jul Epsom Downs Flat 12f Good 2/8; 28 Jul Ffos Las Flat 11.9f Good 6/9; 2 Sep Bath Flat 14f Good 3/10
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 95-day break; First run over hurdles in our data
- College Road (hrs_63618289) | 5yo G | 156lb | OR - | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/6) | headgear - | last run 205 days | form 1-0 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 320.00
    DATA: model 4.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 15 May Aintree NH Flat 16.9f Good 10/14
    DATA against: Returns from a 205-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Hedgelayers Dream (hrs_17396535667) | 6yo G | 156lb | OR - | draw 0 | jockey Finn Lambert(3) | trainer Tom Ellis (14d 0/20) | headgear - | last run - days | form - | MARKET 0.6% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Weafers Cross (hrs_17395416528) | 4yo G | 156lb | OR - | draw 0 | jockey Bryan Carver | trainer Laura Horsfall (14d 0/3) | headgear - | last run 22 days | form 27 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 2.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Uttoxeter NH Flat 16f Good 7/12 fig 110
    DATA for: Best recent form figure 110, 9 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Aquaman (hrs_52417883) | 4yo G | 156lb | OR - | draw 0 | jockey Kevin Brogan | trainer Richard Bandey (14d 0/4) | headgear - | last run 31 days | form P8 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 0.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 3 Oct Fontwell Hurdle 17.7f Good PU/11; 5 Nov Newbury Hurdle 16.5f Good To Soft 8/9 fig 101
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Burk Flight (hrs_17394787599) | 4yo G | 156lb | OR - | draw 0 | jockey Robert Dunne | trainer Olly Murphy (14d 14/57) | headgear - | last run 9 days | form 576 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 2.5% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 3 Nov Lingfield NH Flat 16f Standard / Slow 5/8 fig 101; 19 Nov Warwick Hurdle 16f Soft 7/14; 27 Nov Newbury Hurdle 16.5f Good To Soft 6/12
    DATA for: Trainer 25% wins (14/57), last 14 days
- Old Court (hrs_17390764748) | 5yo G | 156lb | OR - | draw 0 | jockey Fern O'Brien(5) | trainer Fergal O'Brien (14d 4/37) | headgear - | last run 59 days | form P-566 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 2.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Aug Killarney NH Flat 16.5f Good 5/9; 18 Sep Downpatrick NH Flat 17.8f Good 6/12; 8 Oct Tramore NH Flat 16f Yielding 6/8
    DATA against: First run over hurdles in our data
- Looking For Eight (hrs_59961461) | 5yo G | 156lb | OR - | draw 0 | jockey Tabitha Worsley | trainer Sarah-Jayne Davies (14d 0/7) | headgear t (1st time) | wind surgery | last run 13 days | form 23-P | MARKET 0.5% | 09:00 median 126.00 | Matchbook 380.00
    DATA: model 7.5% | style Leader (led 38% of runs) | runs in data 2 | last 3: 5 Mar Thurles NH Flat 16.6f Soft To Heavy 3/8; 23 Nov Bangor-on-Dee Hurdle 19.5f Good To Soft PU/14
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Walk The Hall (hrs_17393552687) | 6yo M | 149lb | OR - | draw 0 | jockey Tom Broughton(3) | trainer Max Comley (14d 0/6) | headgear - | last run 18 days | form P12-05 | MARKET 0.4% | 09:00 median 126.00 | Matchbook 380.00
    DATA: model 2.4% | style Held up (led 8% of runs) | runs in data 2 | last 3: 1 Nov Worcester Hurdle 16f Good To Soft 13/16; 18 Nov Ffos Las Hurdle 16f Good To Soft 5/7 fig 75
    DATA against: Best recent form figure 75, 26 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Don de La Frontera (hrs_62393940) | 5yo G | 156lb | OR - | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/8) | headgear h | last run 10 days | form 78-798 | MARKET 0.4% | 09:00 median 101.00 | Matchbook 990.00
    DATA: model 1.3% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 5 Jul Market Rasen NH Flat 16.6f Good 7/11; 24 Jul Uttoxeter Hurdle 15.8f Good 9/13; 26 Nov Lingfield Hurdle 16f Good 8/8
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -7.5% vs that field (faded); Poor recent finishing positions

## 1:48 Huntingdon | race_id rac_32306701375 | Sky Bet Extra Places Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m7f129y | going Good | Turf | 11 runners | rating band 0-110 | age 4yo+
DATA pace: Even - Two likely leaders (Dangerous Touch, Catwalk Girl). A fair, even gallop is most likely.
- Grand Teton (hrs_51434243) | 5yo G | 158lb | OR 104 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/30) | headgear - | last run 31 days | form 56-8 | MARKET 17.3% | 09:00 median 5.00 | Matchbook 5.40 | CHECK (skip line 4.75)
    comment: Grand Teton is yet to win in his last three, finishing a fifth, then a sixth, then an eighth last time out, so the trend is heading the wrong way. Carrying 158 lb off an official 104 is a tall order, though a 31-day break means he should be fresh.
    DATA: model 7.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 31 Jan Sandown Hurdle 16f Soft 5/6; 12 Apr Ffos Las Hurdle 20f Good To Soft 6/11; 5 Nov Newbury Hurdle 19f Good To Soft 8/10
    DATA against: First run over fences in our data
- Ignore The Door (hrs_41052445) | 6yo G | 161lb | OR 107 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/30) | headgear tp | last run 25 days | form 635-22 | MARKET 13.3% | 09:00 median 6.50 | Matchbook 7.00
    comment: The risk is that he remains yet to win in his last five starts and carries 161 lb.
    DATA: model 8.2% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 2 Feb Kempton Chase 24f Good To Soft 5/10; 17 Oct Stratford Chase 22.5f Good 2/4 fig 105; 11 Nov Warwick Chase 24f Good 2/4 fig 104
    DATA for: Good recent finishing positions
- Mr McWhinny (hrs_412694786) | 8yo G | 160lb | OR 106 | draw 0 | jockey Finn Lambert(3) | trainer Tom Ellis (14d 0/20) | headgear t | last run 32 days | form 41112F | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.40
    comment: He has run over today's trip and going.
    DATA: model 11.2% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 18 Sep Newton Abbot Chase 21f Good 1/6; 3 Oct Fontwell Hurdle 21.7f Good 2/4; 4 Nov Chepstow Chase 19.5f Good F/8
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Fern Hill (hrs_21131054) | 11yo G | 164lb | OR 110 | draw 0 | jockey Ciaran Gethings | trainer Ben Case (14d 1/7) | headgear - | last run 26 days | form 423-72 | MARKET 10.9% | 09:00 median 8.00 | Matchbook 8.60
    comment: Fern Hill arrives in sound order after a second last time out, having also finished second and third in his last five, and he has run over today's trip and on this going.
    DATA: model 11.3% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 1 Apr Southwell Chase 24.3f Good 3/5; 16 Oct Uttoxeter Chase 24f Good 7/8; 10 Nov Huntingdon Chase 23.5f Good 2/5 fig 114
    DATA for: Best recent form figure 114, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Aged 11, older than most of this field
- Two To Tango (hrs_33303893) | 8yo G | 158lb | OR 104 | draw 0 | jockey Charlie Todd | trainer Emma Lavelle (14d 4/20) | headgear p | last run 32 days | form -24322 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 10.00
    comment: Two To Tango has been consistent, finishing second last time out and second two starts back, though he is yet to win in his last five.
    DATA: model 10.3% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 28 Aug Fontwell Chase 17.8f Good 3/6; 5 Oct Stratford Chase 22.6f Good To Firm 2/9; 4 Nov Chepstow Chase 19.5f Good 2/8 fig 99
    DATA for: Trainer 20% wins (4/20), last 14 days; Good recent finishing positions
    DATA against: Best recent form figure 99, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Awaythelad (hrs_27279091) | 9yo G | 164lb | OR 110 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 5/38) | headgear - | last run 22 days | form P7P-55 | MARKET 9.4% | 09:00 median 8.50 | Matchbook 11.00
    comment: Awaythelad has run over today's trip and going, and comes here fresh from a fifth last time out, and another fifth two starts back, after 22 days off.
    DATA: model 8.0% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 14 Jan Newbury Chase 23.4f Good To Soft PU/11; 7 Oct Worcester Chase 23f Good 5/6; 14 Nov Cheltenham Chase 25f Good 5/9 fig 108
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Mahler Moon (hrs_29479205) | 8yo G | 156lb | OR 102 | draw 0 | jockey Jack Quinlan | trainer Fergal O'Brien (14d 4/37) | headgear tp | last run 16 days | form 1-2664 | MARKET 9.3% | 09:00 median 9.00 | Matchbook 10.50
    comment: Mahler Moon was fourth last time out, 16 days ago, and has been sixth in each of the two runs before that, so the form has tailed off since a win five starts back.
    DATA: model 5.3% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 24 May Uttoxeter Chase 24f Good 6/7; 16 Oct Uttoxeter Chase 24f Good 6/8 fig 96; 20 Nov Ascot Chase 24f Good 4/9 fig 100
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 100, 5 lb below field average
- Dangerous Touch (hrs_35430682) | 7yo G | 162lb | OR 108 | draw 0 | jockey Kevin Brogan | trainer Olly Murphy (14d 14/57) | headgear tb | wind surgery | last run 22 days | form F222-P | MARKET 5.8% | 09:00 median 13.00 | Matchbook 18.00
    comment: Dangerous Touch was runner-up in three straight starts before being pulled up last time out 22 days ago, and he has run over today's trip and going. Yet to win in his last five and carrying 162 lb off 108, he looks a midfield sort at best.
    DATA: model 11.4% | style Leader (led 63% of runs) | runs in data 6 | last 3: 18 Mar Huntingdon Chase 23.6f Good 2/4; 5 Apr Market Rasen Chase 23.9f Good 2/4; 14 Nov Windsor Chase 22f Good PU/6
    DATA for: Trainer 25% wins (14/57), last 14 days
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Catwalk Girl (hrs_49757855) | 6yo M | 161lb | OR 107 | draw 0 | jockey Tom Broughton(3) | trainer Max Comley (14d 0/6) | headgear - | last run 24 days | form 3F-136 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.50
    comment: Catwalk Girl has a win and a third in her last five starts, but she was only sixth last time out and a fall four starts back is on the sheet. She has run over today's trip and going and is fresh enough after 24 days, though 161 lb is a hefty burden.
    DATA: model 10.2% | style Leader (led 54% of runs) | runs in data 7 | last 3: 7 May Huntingdon Chase 23.6f Good 1/4; 12 May Hereford Hurdle 25.5f Good To Firm 3/5; 12 Nov Market Rasen Chase 24f Good To Soft 6/6
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Harrys Hope (hrs_33081034) | 8yo M | 163lb | OR 109 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Matt Crawley (14d 0/3) | headgear p | last run 12 days | form 242438 | MARKET 4.5% | 09:00 median 19.00 | Matchbook 23.00
    comment: Harrys Hope has been in the frame regularly, with a second, a fourth, a second and a third in her last six starts, and she's back quickly after 12 days, having run over today's trip and going.
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 4 Sep Bangor-on-Dee Chase 24.1f Good 4/7; 2 Nov Southwell Chase 24.5f Good 3/8 fig 106; 24 Nov Southwell Hurdle 24.5f Good 8/9 fig 91
- Zacony Rebel (hrs_18512935) | 11yo G | 157lb | OR 103 | draw 0 | jockey Lee Edwards | trainer Sarah-Jayne Davies (14d 0/7) | headgear tb | last run 192 days | form 451-13 | MARKET 2.5% | 09:00 median 23.00 | Matchbook 75.00
    comment: Zacony Rebel returns from 192 days off, which is hard to ignore, though he was third last time out and a winner two and three starts back, and he has run over today's trip and going.
    DATA: model 9.4% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 22 Apr Ludlow Chase 23.8f Good 1/7; 10 May Ludlow Chase 23.8f Good 1/4; 28 May Worcester Chase 23f Good 3/6
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -3.6% vs that field (faded); Returns from a 192-day break; Aged 11, older than most of this field

## 2:20 Huntingdon | race_id rac_32306703312 | Sky Bet Extra Places Handicap Hurdle Race (Challenger Two Mile Hurdle Series Qualifier)
Hurdle | Class 3 | 1m7f171y | going Good | Turf | 6 runners | rating band 0-125 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Paddockwood (hrs_50556247) | 4yo G | 164lb | OR 120 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 30/105) | headgear ht | last run 39 days | form 509-P1 | MARKET 28.6% | 09:00 median 3.00 | Matchbook 3.50 | CHECK (skip line 2.85)
    comment: Fresh from a win last time out, Paddockwood has run over today's trip and on this going, and he arrives with his yard in cracking form (30/105 over the last 14 days). The risk is consistency, as he was pulled up two starts back and was a ninth three starts back.
    DATA: model 13.2% | style Held up (led 5% of runs) | runs in data 4 | last 3: 29 Mar Ascot Hurdle 15.7f Good 9/10; 16 May Bangor-on-Dee Hurdle 16.7f Good PU/9; 28 Oct Newton Abbot Hurdle 17f Good To Soft 1/8 fig 118
    DATA for: Trainer 29% wins (30/105), last 14 days; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further
    DATA against: Pulled up in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- La Luna Artista (hrs_57909586) | 4yo F | 168lb | OR 124 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 1/5) | headgear - | last run 43 days | form 1513-4 | MARKET 23.6% | 09:00 median 3.75 | Matchbook 4.10
    comment: La Luna Artista has won twice in her last five starts, including a win three starts back, and she followed that with a third, then a fourth last time out. She has run over today's trip and going, but 43 days off and 168 lb are the main risk.
    DATA: model 18.1% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 21 Feb Kempton Hurdle 16f Good To Soft 1/6; 25 Apr Sandown Hurdle 16f Good 3/8; 24 Oct Cheltenham Hurdle 16.5f Good To Soft 4/7 fig 112
    DATA for: Official rating 124, 8 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 112, 4 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Carries 8 lb more than average
- Magna Victor (hrs_40899551) | 7yo G | 164lb | OR 120 | draw 0 | jockey Isabelle Ryder(5) | trainer Alastair Ralph (14d 1/14) | headgear - | last run 45 days | form 113-P1 | MARKET 18.0% | 09:00 median 5.00 | Matchbook 5.40
    comment: Magna Victor arrives a last-time-out winner and has won three of his last five, including four and five starts back, while he has run over today's trip and going before. The risk is a 45-day absence and a hefty 164 lb, after being pulled up two starts back.
    DATA: model 16.8% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 17 Apr Ayr Hurdle 16f Soft 3/15; 9 May Haydock Hurdle 15.7f Good To Soft PU/16; 22 Oct Carlisle Hurdle 17f Good 1/7 fig 118
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 4 jumps runs; Aged 7, older than most of this field
- Dark Tide Rising (hrs_17390790823) | 4yo G | 148lb | OR 104 | draw 0 | jockey Gavin Sheehan | trainer Sam England (14d 6/23) | headgear - | last run 19 days | form 431230 | MARKET 11.3% | 09:00 median 8.00 | Matchbook 8.60
    comment: Dark Tide Rising has been in the frame in four of his last six, including a third two starts back and a second three starts back, and he has run over today's trip and going.
    DATA: model 20.0% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 2 Oct Hexham Hurdle 16.2f Good 2/6; 10 Oct Hexham Hurdle 16.2f Good 3/9; 17 Nov Carlisle Hurdle 17f Soft 10/16
    DATA for: Trainer 26% wins (6/23), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average
    DATA against: Official rating 104, 12 lb below field average
- Burano Murano (hrs_47192117) | 4yo G | 153lb | OR 109 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/21) | headgear - | last run 283 days | form 711- | MARKET 9.8% | 09:00 median 9.00 | Matchbook 10.00
    DATA: model 17.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 8 Feb Chelmsford Flat 14f Standard 6/7; 19 Feb Huntingdon Hurdle 15.8f Heavy 1/9; 26 Feb Ludlow Hurdle 15.8f Good To Soft 1/7
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 109, 6 lb below field average; Returns from a 283-day break
- Golden Falls (hrs_51024253) | 4yo F | 160lb | OR 116 | draw 0 | jockey Tom Cannon | trainer Lucy Wadham (14d 0/4) | headgear h | last run 280 days | form 27741- | MARKET 8.6% | 09:00 median 11.00 | Matchbook 11.00
    comment: Golden Falls won last time out, but that came 280 days ago, and she has finished seventh in two of her four runs before that.
    DATA: model 15.0% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 15 Jan Ludlow Hurdle 15.8f Good To Soft 4/9; 1 Mar Huntingdon Hurdle 15.8f Good To Soft 1/8
    DATA for: Last-run finishing speed +6.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 280-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 3:00 Huntingdon | race_id rac_32306705249 | Sky Bet Peterborough Steeple Chase (Grade 2) (GBB Race)
Chase | Class 1 | 2m3f189y | going Good | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Lone leader - Saint Segal is the only habitual front-runner and may be allowed an easy lead.
- Lulamba (hrs_46045482) | 5yo G | 162lb | OR 160 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/30) | headgear - | last run 241 days | form 1113U- | MARKET 53.1% | 09:00 median 1.73 | Matchbook 1.85
    comment: Lulamba won three of his last five starts, including a hat-trick before a third two starts back, and he has run on today's going before. The main risk is a 241-day absence after unseating last time out, with 162 lb to carry.
    DATA: model 26.4% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 7 Feb Newbury Chase 16.4f Heavy 1/6; 10 Mar Cheltenham Chase 15.9f Good To Soft 3/6; 9 Apr Aintree Chase 19.9f Good To Soft UR/5
    DATA for: Official rating 160, 6 lb above field average
    DATA against: Returns from a 241-day break; Fell or unseated in 1 of its last 3 jumps runs
- Blueking d'Oroux (hrs_29785756) | 7yo G | 160lb | OR 152 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 30/105) | headgear p | last run 22 days | form 1522-2 | MARKET 16.7% | 09:00 median 5.50 | Matchbook 5.90
    comment: He has run over today's trip and going, and the yard is in form, though 160 lb is a big burden.
    DATA: model 9.4% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 14 Mar Kempton Chase 20.5f Good 2/7; 9 Apr Aintree Chase 19.9f Good To Soft 2/5; 14 Nov Cheltenham Chase 20f Good 2/10 fig 148
    DATA for: Trainer 29% wins (30/105), last 14 days; Last-run finishing speed +3.8% vs that field (finished strongly); Good recent finishing positions
- JPR One (hrs_27414744) | 9yo G | 158lb | OR 161 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Joe Tizzard (14d 5/27) | headgear tp | last run 30 days | form 442-12 | MARKET 16.5% | 09:00 median 5.50 | Matchbook 6.00
    comment: JPR One arrives in cracking order, second last time out and a winner two starts back, with a second three starts back too, and he has run over today's trip and going before.
    DATA: model 24.3% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 25 Apr Sandown Chase 15.4f Good 2/6; 23 Oct Cheltenham Chase 16f Good To Soft 1/8 fig 161; 6 Nov Aintree Chase 16f Good To Soft 2/6 fig 163
    DATA for: Best recent form figure 163, 14 lb above field average; Official rating 161, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
- Steel Ally (hrs_32597817) | 8yo G | 160lb | OR 152 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 0/7) | headgear t | last run 271 days | form /1115- | MARKET 8.4% | 09:00 median 11.00 | Matchbook 11.50
    comment: Steel Ally won three of his last four starts, taking the three before a fifth last time out, and he has run over today's trip and going before. The one concern is a 271-day absence, which leaves fitness to prove under 160 lb.
    DATA: model 13.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 7 Feb Warwick Chase 16.2f Heavy 1/3; 10 Mar Cheltenham Chase 15.9f Good To Soft 5/6
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Returns from a 271-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Saint Segal (hrs_27464647) | 8yo G | 158lb | OR 152 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 1/5) | headgear t | last run 23 days | form 2PP-43 | MARKET 3.1% | 09:00 median 29.00 | Matchbook 32.00
    comment: Saint Segal arrives fit after 23 days, having taken third last time out, and has run over today's trip and on this going before, while 158 lb and an official mark of 152 keep him firmly in the mix. The risk is two pulled-up runs in his last five, so consistency is the question.
    DATA: model 12.1% | style Leader (led 38% of runs) | runs in data 5 | last 3: 10 Apr Aintree Chase 19.9f Good To Soft PU/7; 14 Oct Ffos Las Chase 19.5f Soft 4/8 fig 149; 13 Nov Cheltenham Chase 16f Good 3/3 fig 142
    DATA for: Trainer 20% wins (1/5), last 14 days; Pace: may get an uncontested lead
    DATA against: Pulled up in 2 of its last 5 jumps runs
- Be Aware (hrs_39040708) | 7yo G | 158lb | OR 147 | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 30/105) | headgear ht | last run 15 days | form 203-22 | MARKET 2.1% | 09:00 median 41.00 | Matchbook 50.00
    comment: Carrying 158 lb, he has run over today's trip and going, and the yard is in form.
    DATA: model 14.5% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 11 Apr Aintree Chase 15.8f Good To Soft 3/8; 9 Nov Carlisle Chase 16f Good 2/3 fig 124; 21 Nov Haydock Chase 21.5f Good 2/3 fig 135
    DATA for: Trainer 29% wins (30/105), last 14 days; Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 135, 14 lb below field average; Official rating 147, 7 lb below field average

## 3:30 Huntingdon | race_id rac_32306707186 | Sky Bet, For The Fans Henrietta Knight Mares' Open National Hunt Flat Race (Listed Race) (GBB Race)
NH Flat | Class 1 | 1m7f171y | going Good | Turf | 11 runners | rating band - | age 4-5yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Soleretta (hrs_17394328679) | 4yo F | 156lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 30/105) | headgear - | last run 22 days | form F-3 | MARKET 31.9% | 09:00 median 2.63 | Matchbook 2.98
    comment: Soleretta bounced back from a fall with a third last time out just 22 days ago, and she has run over today's trip and going before, while the yard's 30 from 105 in the last fortnight underlines the confidence.
    DATA: model 5.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 14 Nov Cheltenham NH Flat 16.5f Good 3/10 fig 110
    DATA for: Trainer 29% wins (30/105), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Newbridge (hrs_64522983) | 5yo M | 156lb | OR - | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/30) | headgear - | last run 207 days | form 1 | MARKET 15.0% | 09:00 median 5.50 | Matchbook 6.40
    comment: Newbridge won last time out and has run over today's trip and going, but a 207-day absence and 156 lb on her back make her hard to fancy.
    DATA: model 18.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 13 May Newton Abbot NH Flat 16.8f Good 1/10
    DATA for: Last-run finishing speed +6.9% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 207-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Stars Align (hrs_59710777) | 4yo F | 156lb | OR - | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/30) | headgear - | last run 325 days | form 1- | MARKET 13.9% | 09:00 median 6.00 | Matchbook 7.00
    comment: The main risk is a 325-day absence, so fitness is the question.
    DATA: model 14.1% | style Unknown | runs in data 1 | last 3: 15 Jan Ludlow NH Flat 15.8f Good To Soft 1/11
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 325-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Youlooklikeyourmum (hrs_17391477117) | 5yo M | 156lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Justin Landy (14d 0/0) | headgear - | last run 60 days | form 31 | MARKET 9.5% | 09:00 median 8.50 | Matchbook 10.50
    comment: Youlooklikeyourmum won last time out and was third the start before, so the form is respectable, but a 60-day break and 156 lb are a stiff ask.
    DATA: model 9.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 28 Aug Sedgefield NH Flat 16.8f Good 3/9; 7 Oct Sedgefield NH Flat 16.8f Good 1/7
    DATA for: Last-run finishing speed +9.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Seedling (hrs_62941151) | 4yo F | 156lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Clarke (14d 0/5) | headgear - | last run 39 days | form 1-2 | MARKET 7.3% | 09:00 median 12.00 | Matchbook 12.50
    comment: Seedling arrives in good heart after a second last time out, and a winner two starts back, having run over today's trip and going before.
    DATA: model 8.7% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 4 Apr Newton Abbot NH Flat 16.8f Good 1/12; 28 Oct Huntingdon NH Flat 16f Good 2/9 fig 112
    DATA for: Best recent form figure 112, 5 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Stroke of An Angel (hrs_17396536710) | 4yo F | 156lb | OR - | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 0/7) | headgear - | last run 35 days | form 1 | MARKET 7.3% | 09:00 median 12.50 | Matchbook 12.50
    comment: Unbeaten in her only recent start, Stroke of An Angel won last time out 35 days ago and looks unexposed, with scope to improve on that evidence. She carries 156 lb, so the weight is something to note.
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Wise Maiden (hrs_61684259) | 5yo M | 156lb | OR - | draw 0 | jockey Finn Lambert | trainer Tom Ellis (14d 0/20) | headgear - | last run 29 days | form 31-14 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 18.50
    comment: Wise Maiden arrives fit after 29 days off, having won two starts back and three starts back before a fourth last time out, and she has run over today's trip and going before.
    DATA: model 10.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 15 May Aintree NH Flat 16.9f Good 1/14; 7 Nov Uttoxeter NH Flat 16f Good 4/14 fig 114
    DATA for: Best recent form figure 114, 7 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Gypsy Sky (hrs_17393247088) | 4yo F | 156lb | OR - | draw 0 | jockey Kielan Woods | trainer David Killahena & Graeme McPherson (14d 0/12) | headgear - | last run 22 days | form 18 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 25.00
    comment: Gypsy Sky won two starts back before finishing eighth last time out, and she's fresh enough after 22 days, having run over today's trip and going before.
    DATA: model 5.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 5 Oct Stratford NH Flat 16.3f Good To Firm 1/8; 14 Nov Cheltenham NH Flat 16.5f Good 8/10 fig 104
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Cosmic Cracker (hrs_17396527323) | 4yo F | 156lb | OR - | draw 0 | jockey David Bass | trainer Henry Daly (14d 2/15) | headgear - | last run - days | form - | MARKET 2.4% | 09:00 median 34.00 | Matchbook 46.00
    comment: Cosmic Cracker is an unexposed debutant with no recorded form to go on, so any improvement is a bonus rather than a given. She carries 156 lb, and she is open to progress as she gets racing.
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Nova Foresta (hrs_17395099456) | 4yo F | 156lb | OR - | draw 0 | jockey Daniel Sansom | trainer Seamus Mullins (14d 2/7) | headgear - | last run 24 days | form 1 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 48.00
    comment: Nova Foresta won last time out and returns after 24 days, a fresh and fit profile, while she has run over today's trip before.
    DATA: model 7.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 12 Nov Hereford NH Flat 16f Good To Firm 1/5 fig 108
    DATA for: Trainer 29% wins (2/7), last 14 days; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Orderandout (hrs_17395396711) | 4yo F | 156lb | OR - | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/8) | headgear - | last run 22 days | form 2-0 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 230.00
    comment: Orderandout is hard to fancy after an unplaced effort last time out, though she was second two starts back and has run over today's trip and going before.
    DATA: model 3.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Cheltenham NH Flat 16.5f Good 10/10 fig 94
    DATA against: Best recent form figure 94, 13 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -6.2% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
