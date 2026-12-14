# Card review packet: Plumpton, 2026-12-14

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
{"meeting": "plumpton", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:30 Plumpton | race_id rac_32307538159 | Weatherbys Racing Bank Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f207y | going Good | Turf | 10 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Quaviste (hrs_46108153) | 6yo G | 164lb | OR 114 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 22/99) | headgear - | last run 13 days | form 254-61 | MARKET 54.8% | 09:00 median 1.62 | Matchbook 1.63
    DATA: model 48.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 28 Feb Kelso Hurdle 16.2f Good To Soft 4/17; 6 Nov Aintree Hurdle 17f Good To Soft 6/10 fig 109; 1 Dec Southwell Hurdle 16f Good To Soft 1/13 fig 114
    DATA for: Best recent form figure 114, 8 lb above field average; Trainer 22% wins (22/99), last 14 days; Last-run finishing speed +3.6% vs that field (finished strongly); Has won at this trip or further
- Nicomede (hrs_64360065) | 3yo G | 142lb | OR - | draw 0 | jockey Jack Tudor | trainer David Pipe (14d 1/13) | headgear - | last run 190 days | form - | MARKET 13.6% | 09:00 median 5.50 | Matchbook 7.80
    DATA: model 4.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 190-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Master Roque (hrs_56559475) | 4yo G | 157lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 0/18) | headgear - | last run 23 days | form 0-23 | MARKET 12.9% | 09:00 median 5.50 | Matchbook 8.40
    DATA: model 12.2% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 21 Mar Newbury NH Flat 16.3f Good To Soft 13/20; 12 May Hereford NH Flat 16.2f Good To Firm 2/4; 21 Nov Huntingdon Hurdle 16f Good 3/13 fig 107
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 18 runs, last 14 days
- Marnier (hrs_51735936) | 4yo G | 157lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 5/26) | headgear - | last run 56 days | form 3 | MARKET 12.4% | 09:00 median 5.75 | Matchbook 8.80
    DATA: model 6.2% | style Held up (led 3% of runs) | runs in data 9 | last 3: 30 Aug Goodwood Flat 16f Soft 6/9; 27 Sep Epsom Downs Flat 12f Good 11/13; 19 Oct Plumpton Hurdle 16f Good 3/5 fig 107
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Hello Max (hrs_17396852739) | 4yo G | 157lb | OR - | draw 0 | jockey James Best | trainer Andy Irvine (14d 0/4) | headgear - | last run 239 days | form 3- | MARKET 3.2% | 09:00 median 21.00 | Matchbook 40.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 239-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Champ Kabai (hrs_56559440) | 4yo G | 157lb | OR - | draw 0 | jockey Bryan Carver | trainer Anthony Honeyball (14d 4/18) | headgear - | last run 40 days | form 29-0 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 120.00
    DATA: model 5.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 1 Jan Cheltenham NH Flat 16.8f Good 9/16; 4 Nov Chepstow Hurdle 16f Good To Soft 10/12
    DATA for: Trainer 22% wins (4/18), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- An Slanaitheoir (hrs_17396899674) | 4yo G | 157lb | OR - | draw 0 | jockey Freddie Mitchell(3) | trainer Richard Rowe (14d 0/6) | headgear - | last run 218 days | form B4-4 | MARKET 0.8% | 09:00 median 76.00 | Matchbook 220.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 218-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Soldier Poet (hrs_59186295) | 5yo G | 157lb | OR - | draw 0 | jockey Tabitha Worsley | trainer Nick Gifford (14d 2/9) | headgear h | last run 17 days | form 254-09 | MARKET 0.5% | 09:00 median 201.00 | Matchbook 380.00
    DATA: model 5.3% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 16 Mar Plumpton NH Flat 17.8f Good To Soft 4/5; 3 Nov Lingfield Hurdle 16f Good 10/11; 27 Nov Newbury Hurdle 16.5f Good To Soft 9/12
    DATA for: Trainer 22% wins (2/9), last 14 days
- Monrocco Moonlight (hrs_34166776) | 7yo G | 157lb | OR - | draw 0 | jockey David Bass | trainer Lawney Hill (14d 0/0) | headgear ht | last run 14 days | form 2P-149 | MARKET 0.4% | 09:00 median 185.50 | Matchbook 480.00
    DATA: model 3.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 30 Nov Plumpton Hurdle 16f Good To Soft 9/9
    DATA against: Last-run finishing speed -3.4% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Aged 7, older than most of this field
- Vale Magic (hrs_17393691406) | 4yo G | 157lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/29) | headgear - | last run 40 days | form 69 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 600.00
    DATA: model 2.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 17 Oct Newton Abbot NH Flat 17f Good 6/7 fig 96; 4 Nov Chepstow Hurdle 16f Good To Soft 9/12
    DATA against: Best recent form figure 96, 10 lb below field average; Trainer 0 wins from 29 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 1:00 Plumpton | race_id rac_32307540096 | G.E.White & Sons Agricultural Buildings Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 3m1f157y | going Good | Turf | 5 runners | rating band 0-120 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Always Busy (hrs_32030768) | 8yo G | 155lb | OR 107 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 9/35) | headgear t | last run 13 days | form 3-F651 | MARKET 31.8% | 09:00 median 2.88 | Matchbook 3.00
    comment: Fresh from a last-time-out win just 13 days ago, he has run over today's trip and on this going, and his yard is in form with nine winners from 35 lately. The risk is a hefty 155 lb, with a fifth and a sixth in the two runs before that win.
    DATA: model 18.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 6 Jun Hexham Chase 24.2f Good 6/9; 10 Jul Worcester Chase 23f Good 5/5; 1 Dec Sedgefield Chase 26.5f Good 1/6 fig 103
    DATA for: Trainer 26% wins (9/35), last 14 days; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Carries 5 lb less than average
    DATA against: Best recent form figure 103, 6 lb below field average; Official rating 107, 5 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Diplomatic Ash (hrs_38188815) | 7yo G | 162lb | OR 114 | draw 0 | jockey Tom Cannon | trainer Jamie Moore & Josh Moore (14d 5/26) | headgear tp | last run 24 days | form 2-1713 | MARKET 24.6% | 09:00 median 3.40 | Matchbook 4.20
    comment: He has run over today's trip and going before, though 162 lb is a hefty burden.
    DATA: model 16.1% | style Held up (led 5% of runs) | runs in data 6 | last 3: 15 Oct Fontwell Chase 19.5f Good To Soft 7/7; 5 Nov Plumpton Chase 25.5f Good 1/4 fig 110; 20 Nov Ascot Chase 24f Good 3/9 fig 115
    DATA for: Best recent form figure 115, 6 lb above field average; Last-run finishing speed +3.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Ferret Jeeter (hrs_31672921) | 9yo G | 155lb | OR 107 | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 4/18) | headgear t | last run 39 days | form 1211-3 | MARKET 18.1% | 09:00 median 5.00 | Matchbook 5.40
    comment: Carrying 155 lb after 39 days off is a big ask.
    DATA: model 22.6% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 16 Mar Plumpton Chase 25.7f Good To Soft 1/7; 8 Apr Fontwell Hurdle 25.8f Good To Soft 1/4; 5 Nov Plumpton Chase 25.5f Good 3/4 fig 106
    DATA for: Trainer 22% wins (4/18), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Official rating 107, 5 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Jubilant (hrs_38305603) | 7yo G | 168lb | OR 120 | draw 0 | jockey Jonathan Burke | trainer James Owen (14d 7/41) | headgear - | last run 42 days | form 6P-135 | MARKET 17.7% | 09:00 median 5.00 | Matchbook 5.60
    comment: The main risk is a fifth last time out and a 42-day break, with 168 lb to carry.
    DATA: model 23.8% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 26 May Plumpton Hurdle 25f Good 1/5; 4 Oct Uttoxeter Hurdle 23.3f Good 3/5; 2 Nov Plumpton Chase 25.5f Good 5/6 fig 112
    DATA for: Official rating 120, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Last-run finishing speed -3.4% vs that field (faded); Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Melton Mossy (hrs_37381631) | 7yo G | 160lb | OR 112 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/29) | headgear - | last run 24 days | form -5412U | MARKET 7.8% | 09:00 median 12.00 | Matchbook 12.00
    comment: Melton Mossy bounced back from a fourth and a fifth to win three starts back, then followed with a second, and he has run over today's trip and going before. The risk is that he unseated last time out, and the yard is 0/29 in the last 14 days.
    DATA: model 19.0% | style Held up (led 5% of runs) | runs in data 7 | last 3: 5 Oct Stratford Chase 22.6f Good To Firm 1/9; 5 Nov Plumpton Chase 25.5f Good 2/4 fig 110; 20 Nov Catterick Chase 25f Good UR/4
    DATA against: Trainer 0 wins from 29 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 1:30 Plumpton | race_id rac_32307542033 | Kalm Club Christmas Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f116y | going Good | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Meetmebythelake (hrs_17394728148) | 5yo G | 158lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 22/99) | headgear - | last run 43 days | form 1-2 | MARKET 36.8% | 09:00 median 2.25 | Matchbook 2.58
    DATA: model 31.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Nov Carlisle NH Flat 17f Good To Soft 2/7 fig 109
    DATA for: Best recent form figure 109, 5 lb above field average; Trainer 22% wins (22/99), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Treasure Born (hrs_17396733837) | 5yo G | 158lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 7/21) | headgear - | last run 218 days | form 3-F | MARKET 31.7% | 09:00 median 2.75 | Matchbook 2.92
    DATA: model 10.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 33% wins (7/21), last 14 days
    DATA against: Returns from a 218-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Fine Tuning (hrs_60492446) | 5yo G | 158lb | OR - | draw 0 | jockey Ben Godfrey | trainer Anthony Honeyball (14d 4/18) | headgear t | last run 36 days | form 24-2 | MARKET 19.5% | 09:00 median 4.00 | Matchbook 5.20
    DATA: model 18.0% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 15 Jan Wincanton NH Flat 15.2f Heavy 2/10; 17 Mar Exeter NH Flat 16.7f Good To Soft 4/10; 8 Nov Ffos Las Hurdle 20f Soft 2/9 fig 107
    DATA for: Trainer 22% wins (4/18), last 14 days; Good recent finishing positions
- Thats Where Its At (hrs_17396732794) | 5yo G | 158lb | OR - | draw 0 | jockey James Bowen | trainer Billy Aprahamian (14d 1/7) | headgear - | wind surgery | last run 254 days | form 6314- | MARKET 5.9% | 09:00 median 13.00 | Matchbook 18.00
    DATA: model 10.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 254-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- War Officer (hrs_17396901760) | 5yo G | 158lb | OR - | draw 0 | jockey Freddie Mitchell(3) | trainer Richard Rowe (14d 0/6) | headgear - | last run 302 days | form 32- | MARKET 3.0% | 09:00 median 23.00 | Matchbook 44.00
    DATA: model 10.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 302-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Dance Again (hrs_50667050) | 5yo M | 151lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Andy Irvine (14d 0/4) | headgear - | wind surgery | last run 288 days | form 2/7- | MARKET 1.4% | 09:00 median 46.00 | Matchbook 120.00
    DATA: model 5.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Mar Huntingdon NH Flat 15.8f Good To Soft 7/12
    DATA for: Last-run finishing speed +6.1% vs that field (finished strongly)
    DATA against: Returns from a 288-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Back In Fashion (hrs_17396900717) | 6yo G | 158lb | OR - | draw 0 | jockey Marc Goldstein | trainer Sheena West (14d 0/3) | headgear - | last run - days | form - | MARKET 0.8% | 09:00 median 101.00 | Matchbook 230.00
    DATA: model 10.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Alfred Spero (hrs_53504220) | 4yo G | 158lb | OR - | draw 0 | jockey Tom Cannon | trainer Cynthia Woods (14d 0/1) | headgear - | last run 41 days | form 67 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 240.00
    DATA: model 4.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 22 Jan Southwell Flat 11.1f Standard 1/12; 3 Oct Fontwell Hurdle 17.7f Good 6/11; 3 Nov Lingfield Hurdle 16f Good 7/11 fig 95
    DATA against: Best recent form figure 95, 9 lb below field average; Pace: steady gallop likely, hard to come from off the pace

## 2:00 Plumpton | race_id rac_32307543970 | Lisdowney Brickwork R Venn Memorial Handicap Steeple Chase
Chase | Class 5 | 2m3f166y | going Good | Turf | 8 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Sea Thrift is the only habitual front-runner and may be allowed an easy lead.
- Killarney (hrs_17394598816) | 6yo G | 163lb | OR 94 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 4/14) | headgear - | last run 6 days | form 25-771 | MARKET 40.8% | 09:00 median 2.20 | Matchbook 2.30
    comment: The risk is 163 lb off an official mark of 94 after two sevenths before that win.
    DATA: model 11.7% | style Held up (led 5% of runs) | runs in data 4 | last 3: 15 Nov Fontwell Hurdle 17.5f Soft 7/13; 27 Nov Newbury Hurdle 16.5f Good To Soft 7/12; 8 Dec Fontwell Chase 19.5f Good To Soft 1/6 fig 97
    DATA for: Best recent form figure 97, 9 lb above field average; Trainer 29% wins (4/14), last 14 days; Last-run finishing speed +3.8% vs that field (finished strongly); Has won at this trip or further
- Hard Stare (hrs_48853868) | 6yo G | 157lb | OR 88 | draw 0 | jockey Sam Twiston-Davies | trainer Anthony Honeyball (14d 4/18) | headgear t | last run 38 days | form 73-322 | MARKET 20.8% | 09:00 median 3.88 | Matchbook 4.90
    comment: Hard Stare arrives yet to win in his last five, though a second last time out, another second two starts back and a third three starts back show he's bang in the mix, and he has run on today's going.
    DATA: model 20.8% | style Held up (led 4% of runs) | runs in data 5 | last 3: 20 May Ffos Las Hurdle 23.9f Good To Soft 3/8; 2 Nov Plumpton Chase 25.5f Good 2/4 fig 85; 6 Nov Fontwell Chase 26f Good To Soft 2/6 fig 86
    DATA for: Trainer 22% wins (4/18), last 14 days; Last-run finishing speed +4.1% vs that field (finished strongly); Good recent finishing positions
- Sea Thrift (hrs_41052375) | 7yo M | 168lb | OR 99 | draw 0 | jockey Robbie David(5) | trainer Daisy Hitchins (14d 1/4) | headgear - | last run 14 days | form 1212-2 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 7.20
    comment: Sea Thrift arrives in cracking form, second last time out and a runner-up again two starts back, with a winner three starts back, and she's fresh from a 14-day break and has run over today's trip and going. The risk is the 168 lb, a hefty burden off an official mark of 99.
    DATA: model 22.9% | style Leader (led 63% of runs) | runs in data 5 | last 3: 2 Mar Southwell Chase 15.8f Soft 1/3; 5 Apr Plumpton Chase 17f Good 2/4; 30 Nov Plumpton Chase 20f Good To Soft 2/7 fig 100
    DATA for: Best recent form figure 100, 12 lb above field average; Official rating 99, 10 lb above field average; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Helios Allen (hrs_23240721) | 9yo G | 149lb | OR 80 | draw 0 | jockey Jonathan Burke | trainer Ben Case (14d 1/7) | headgear p | last run 23 days | form 223413 | MARKET 9.9% | 09:00 median 8.50 | Matchbook 10.00
    comment: Helios Allen has been consistent, with a third last time out, a winner two starts back and a fourth three starts back, and he has run over today's trip and going.
    DATA: model 8.1% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 3 Nov Lingfield Chase 20f Good 4/7 fig 74; 10 Nov Huntingdon Chase 20f Good 1/6 fig 82; 21 Nov Huntingdon Chase 20f Good 3/9 fig 76
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 82, 6 lb below field average; Official rating 80, 9 lb below field average
- Kill The Groove (hrs_41072689) | 6yo M | 151lb | OR 82 | draw 0 | jockey Tom Cannon | trainer Karen Jewell (14d 0/1) | headgear t | last run 42 days | form 35-3P3 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 17.50
    comment: Kill The Groove arrives in fair order, third last time out and a third three starts back too, and she has run over today's trip and going before.
    DATA: model 6.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 5 May Hereford Chase 16f Good 3/9; 9 Jun Southwell Chase 15.8f Good PU/7; 2 Nov Plumpton Chase 20f Good 3/9 fig 78
    DATA for: Last-run finishing speed +4.1% vs that field (finished strongly); Carries 7 lb less than average
    DATA against: Best recent form figure 78, 10 lb below field average; Official rating 82, 7 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Everyonesacritic (hrs_35150528) | 7yo G | 155lb | OR 86 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/29) | headgear - | last run 26 days | form 315-36 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 34.00
    comment: Beaten into sixth last time out after a third two starts back, Everyonesacritic is hard to fancy, with a winner four starts back his best recent form and a trainer 0/29 lately.
    DATA: model 10.6% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 26 Feb Ludlow Chase 23.8f Good To Soft 5/8; 21 Oct Fontwell Chase 18f Soft 3/5 fig 83; 18 Nov Ffos Las Chase 19.5f Good To Soft 6/9 fig 80
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 83, 5 lb below field average; Trainer 0 wins from 29 runs, last 14 days
- Birdman Bob (hrs_27315750) | 9yo G | 160lb | OR 91 | draw 0 | jockey Caoilin Quinn | trainer Andy Irvine (14d 0/4) | headgear p | last run 14 days | form P/12-P | MARKET 3.2% | 09:00 median 26.00 | Matchbook 34.00
    comment: Birdman Bob won three starts back and was second two runs ago, but he was pulled up last time out just 14 days ago, so that needs bouncing back from.
    DATA: model 5.5% | style Unknown | runs in data 1 | last 3: 30 Nov Plumpton Chase 20f Good To Soft PU/7
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Bongo Man (hrs_38809596) | 6yo G | 164lb | OR 95 | draw 0 | jockey Gavin Sheehan | trainer Billy Aprahamian (14d 1/7) | headgear - | last run 32 days | form P27-4P | MARKET 2.3% | 09:00 median 34.00 | Matchbook 46.00
    comment: Bongo Man is without a win lately, but he was second four starts back and a fourth two starts back, has run on today's going, and returns fresh after 32 days off.
    DATA: model 13.8% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 6 Apr Hereford Hurdle 16.2f Good 7/10; 22 May Worcester Chase 16.5f Good 4/5; 12 Nov Market Rasen Chase 21.5f Good To Soft PU/7
    DATA for: Official rating 95, 6 lb above field average
    DATA against: Carries 6 lb more than average; Pulled up in 2 of its last 5 jumps runs

## 2:30 Plumpton | race_id rac_32307545907 | Dawson Hart Solicitors Handicap Hurdle Race
Hurdle | Class 5 | 2m4f116y | going Good | Turf | 6 runners | rating band 0-105 | age 3yo+
DATA pace: Lone leader - Eliza Dolittle is the only habitual front-runner and may be allowed an easy lead.
- Zeus Forlonge (hrs_65161621) | 4yo G | 168lb | OR 105 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 9/56) | headgear t | last run 30 days | form 0-623 | MARKET 36.3% | 09:00 median 2.50 | Matchbook 2.62
    comment: Zeus Forlonge arrives in good heart after a third last time out and a second two starts back, and he has run over today's trip and on this going before.
    DATA: model 17.6% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 14 Nov Uttoxeter Hurdle 20f Good 3/8 fig 106
    DATA for: Best recent form figure 106, 18 lb above field average; Official rating 105, 15 lb above field average
    DATA against: Carries 15 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Eliza Dolittle (hrs_30865751) | 8yo M | 144lb | OR 81 | draw 0 | jockey Tabitha Worsley | trainer Nick Gifford (14d 2/9) | headgear - | last run 30 days | form 66-334 | MARKET 18.4% | 09:00 median 4.50 | Matchbook 5.60
    comment: Eliza Dolittle is winless in her last five, though a fourth last time out, after a third two starts back and another third three starts back, shows she is competitive.
    DATA: model 25.2% | style Leader (led 54% of runs) | runs in data 6 | last 3: 4 May Fakenham Hurdle 23.4f Good 3/6; 19 Oct Plumpton Hurdle 20.5f Good 3/7 fig 82; 14 Nov Windsor Hurdle 20f Good 4/11 fig 80
    DATA for: Trainer 22% wins (2/9), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 82, 6 lb below field average; Official rating 81, 9 lb below field average
- Ephyra (hrs_36386938) | 5yo M | 142lb | OR 76 | draw 0 | jockey Chad Bament(5) | trainer Andy Irvine (14d 0/4) | headgear - | last run 28 days | form 2P-P53 | MARKET 13.2% | 09:00 median 7.00 | Matchbook 7.20
    DATA: model 14.8% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 4 May Fakenham Hurdle 20f Good PU/8; 6 Nov Fontwell Hurdle 17.5f Good 5/10 fig 72; 16 Nov Plumpton Hurdle 25f Good To Soft 3/7 fig 76
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 76, 12 lb below field average; Official rating 76, 14 lb below field average; Pulled up in 2 of its last 5 jumps runs
- Bread And Butter (hrs_20387024) | 11yo G | 142lb | OR 79 | draw 0 | jockey Freddie Mitchell(3) | trainer Cynthia Woods (14d 0/1) | headgear t | last run 28 days | form -64244 | MARKET 11.5% | 09:00 median 7.50 | Matchbook 8.80
    comment: On the plus side, he has run over today's trip and going, and a second three starts back shows he can go close.
    DATA: model 11.6% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 19 Oct Plumpton Hurdle 20.5f Good 2/7 fig 81; 10 Nov Huntingdon Hurdle 20.5f Good 4/5 fig 71; 16 Nov Plumpton Hurdle 20.5f Good To Soft 4/12 fig 78
    DATA for: Last-run finishing speed +5.9% vs that field (finished strongly); Carries 11 lb less than average
    DATA against: Best recent form figure 81, 7 lb below field average; Official rating 79, 11 lb below field average; Aged 11, older than most of this field
- Snapius (hrs_24758412) | 7yo G | 165lb | OR 102 | draw 0 | jockey Amber Jackson-Fennell(7) | trainer James Owen (14d 7/41) | headgear v | last run 11 days | form 14-243 | MARKET 10.5% | 09:00 median 8.50 | Matchbook 9.40
    comment: Snapius arrives fit after an 11-day turnaround, finishing third last time out, and a fourth two starts back, with a second three starts back, while he has run over today's trip and going before.
    DATA: model 14.3% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 22 May Worcester Hurdle 20f Good 4/7; 22 Nov Lingfield (AW) Flat 16f Standard 7/8 fig 28; 3 Dec Leicester Hurdle 20.5f Soft (g/s Places (straight) Good, G/f Places (r)) 3/5 fig 94
    DATA for: Best recent form figure 94, 6 lb above field average; Official rating 102, 12 lb above field average
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Carries 12 lb more than average
- Macari (hrs_37686922) | 6yo G | 159lb | OR 96 | draw 0 | jockey Marc Goldstein | trainer Sheena West (14d 0/3) | headgear - | last run 74 days | form 541/4- | MARKET 10.1% | 09:00 median 8.50 | Matchbook 10.00
    comment: Macari showed he can win when successful two starts back, and he followed that with a fourth last time out, while he has run over today's trip and going before.
    DATA: model 16.4% | style Held up (led 3% of runs) | runs in data 8 | last 3: 3 Jul Sandown Flat 14f Good 8/8; 14 Sep Windsor Flat 11.4f Good To Soft 6/9; 1 Oct Salisbury Flat 14.2f Soft 9/10
    DATA for: Official rating 96, 6 lb above field average
    DATA against: Last-run finishing speed -7.4% vs that field (faded); Poor recent finishing positions; Carries 6 lb more than average

## 3:00 Plumpton | race_id rac_32307547844 | Kalm Club Christmas Handicap Hurdle Race
Hurdle | Class 5 | 1m7f207y | going Good | Turf | 4 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Imperial Trooper (hrs_40919445) | 4yo G | 168lb | OR 100 | draw 0 | jockey Luke Scott(3) | trainer Jennie Candlish (14d 9/35) | headgear - | last run 4 days | form 53331 | MARKET 54.8% | 09:00 median 1.67 | Matchbook 1.79
    comment: Won last time out, just four days ago, and has finished third in each of the three runs before that, so Imperial Trooper arrives in cracking nick with a yard firing at 26%.
    DATA: model 27.0% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 7 Oct Sedgefield Hurdle 16.8f Good 3/9; 23 Nov Huntingdon Hurdle 16f Good 3/11 fig 103; 10 Dec Newcastle Hurdle 17f Good 1/10 fig 106
    DATA for: Best recent form figure 106, 19 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 100, 10 lb above field average; Trainer 26% wins (9/35), last 14 days; Last-run finishing speed +3.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 10 lb more than average
- Foinix (hrs_30441110) | 6yo G | 148lb | OR 80 | draw 0 | jockey Sean Bowen | trainer Jim & Suzi Best (14d 0/6) | headgear - | last run 34 days | form 5565-2 | MARKET 24.1% | 09:00 median 3.75 | Matchbook 4.20
    comment: Foinix bounced back with a second last time out after three finishes of fifth or sixth, and he has run over today's trip and going before. Yet to win in his last five starts, though, and carrying 148 lb off a mark of 80 is the main risk.
    DATA: model 18.9% | style Held up (led 3% of runs) | runs in data 12 | last 3: 6 Oct Brighton Flat 11.9f Good To Firm 2/9; 4 Nov Kempton (AW) Flat 12f Standard / Slow 10/14 fig 45; 10 Nov Lingfield Hurdle 16f Good 2/9 fig 82
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Good recent finishing positions; Carries 10 lb less than average
    DATA against: Best recent form figure 82, 5 lb below field average; Official rating 80, 10 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Graeme The Grey (hrs_46449809) | 6yo G | 156lb | OR 88 | draw 0 | jockey Tabitha Worsley | trainer Nick Gifford (14d 2/9) | headgear h (1st time) | last run 28 days | form 346-76 | MARKET 13.9% | 09:00 median 6.50 | Matchbook 7.00
    comment: Fit after 28 days off, he has run over today's trip and going and drops back in as a live threat, his third five starts ago the best of his recent efforts. The risk is a winless run, with sixth, seventh and sixth in his last three, and 156 lb to carry.
    DATA: model 11.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 8 Apr Fontwell Hurdle 19.1f Good To Soft 6/12; 21 Oct Fontwell Hurdle 19f Soft 7/11; 16 Nov Plumpton Hurdle 16f Good To Soft 6/8 fig 78
    DATA for: Trainer 22% wins (2/9), last 14 days; First-time headgear
    DATA against: Best recent form figure 78, 9 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Model Approach (hrs_40646774) | 5yo G | 159lb | OR 91 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/29) | headgear v | last run 11 days | form 63-1P4 | MARKET 7.2% | 09:00 median 13.00 | Matchbook 14.00
    comment: Fourth last time out and back quickly after just 11 days, Model Approach has run over today's trip and going before, and a win three starts back shows he can get his head in front.
    DATA: model 42.6% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 5 May Ffos Las Hurdle 15.8f Good 1/12; 14 May Fontwell Chase 17.8f Good PU/8; 3 Dec Leicester Hurdle 15.5f Soft (g/s Places (straight) Good, G/f Places (r)) 4/4 fig 81
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 81, 6 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Trainer 0 wins from 29 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs

## 3:30 Plumpton | race_id rac_32307549781 | weatherbysshop.co.uk Mares' Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m1f169y | going Good | Turf | 11 runners | rating band - | age 4-5yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Pretty Fortunate (hrs_63809669) | 4yo F | 156lb | OR - | draw 0 | jockey James Bowen | trainer Nicky Henderson (14d 4/24) | headgear - | last run 230 days | form 7- | MARKET 27.8% | 09:00 median 2.88 | Matchbook 3.45
    DATA: model 11.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Apr Punchestown NH Flat 16.6f Yielding 7/18
    DATA for: Last-run finishing speed +6.0% vs that field (finished strongly)
    DATA against: Returns from a 230-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Alabama Way (hrs_17395125531) | 4yo F | 156lb | OR - | draw 0 | jockey Bryan Carver | trainer Harry Fry (14d 1/7) | headgear - | last run 37 days | form 1-3 | MARKET 18.9% | 09:00 median 4.33 | Matchbook 5.00
    comment: Alabama Way arrives in good heart, a third last time out and a winner two starts back, and she has run on today's going before.
    DATA: model 12.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 7 Nov Uttoxeter NH Flat 16f Good 3/14 fig 113
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Longhouse Lady (hrs_17395628257) | 4yo F | 156lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 22/99) | headgear - | last run 246 days | form F- | MARKET 15.9% | 09:00 median 5.00 | Matchbook 6.20
    comment: Lightly raced and unexposed, Longhouse Lady fell on her latest outing and returns after 246 days off, so she has plenty to prove. She is yet to win in her last start, and carrying 156 lb she remains open to improvement.
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (22/99), last 14 days
    DATA against: Returns from a 246-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Crystal Bee (hrs_17396903846) | 4yo F | 156lb | OR - | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 4/14) | headgear - | last run 218 days | form 3-1 | MARKET 12.2% | 09:00 median 6.50 | Matchbook 8.00
    comment: Unexposed filly who won last time out, with a third two starts back, so there's scope for more to come. She returns after 218 days off and carries 156 lb, but the limited form gives little to go on beyond that.
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 29% wins (4/14), last 14 days
    DATA against: Returns from a 218-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Diamond Lily (hrs_61975403) | 4yo F | 156lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Ben Clarke (14d 1/10) | headgear - | last run 292 days | form 4- | MARKET 7.8% | 09:00 median 11.00 | Matchbook 12.00
    comment: The one concern is a 292-day absence, so fitness is the main risk.
    DATA: model 16.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Feb Wincanton NH Flat 15.2f Good To Soft 4/14
    DATA for: Last-run finishing speed +7.7% vs that field (finished strongly)
    DATA against: Returns from a 292-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Sadhbh's A Singer (hrs_17395982877) | 4yo F | 156lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 5/36) | headgear h (1st time) | last run 267 days | form 21- | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.00
    comment: Unexposed filly who won last time out and was second two starts back, so the profile is clean but light, with room to progress. She returns after 267 days off and carries 156 lb, so fitness is the question.
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 267-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Milliedram (hrs_62582597) | 5yo M | 163lb | OR - | draw 0 | jockey Isabelle Ryder(5) | trainer Barry Brennan (14d 1/6) | headgear - | last run 99 days | form 51 | MARKET 4.3% | 09:00 median 19.00 | Matchbook 24.00
    comment: Milliedram won last time out after a fifth two starts back, and she has run over today's trip and going, but 99 days off and 163 lb on her back make her hard to fancy.
    DATA: model 10.2% | style Held up (led 8% of runs) | runs in data 2 | last 3: 13 May Newton Abbot NH Flat 16.8f Good 5/10; 6 Sep Fontwell NH Flat 17.7f Good 1/5
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 99-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Clear Folly (hrs_17396902803) | 4yo F | 156lb | OR - | draw 0 | jockey Liam Harrison | trainer Emma Lavelle (14d 0/16) | headgear - | last run - days | form - | MARKET 3.4% | 09:00 median 26.00 | Matchbook 29.00
    comment: Clear Folly is an unraced debutante with no form to go on, so she is totally unexposed and open to improvement, and she carries 156 lb on her first look at a racecourse.
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Glad To Be Alive (hrs_58566060) | 4yo F | 156lb | OR - | draw 0 | jockey Luke Scott(3) | trainer Dr Richard Newland (14d 1/12) | headgear - | last run 204 days | form 6 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 120.00
    comment: The concern is a 204-day absence after a sixth last time out, so sharpness is the question.
    DATA: model 7.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 May Fontwell NH Flat 17.7f Good 6/6
    DATA against: Last-run finishing speed -2.5% vs that field (faded); Returns from a 204-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Elfiliamos (hrs_17396904889) | 4yo F | 156lb | OR - | draw 0 | jockey Marc Goldstein | trainer Sheena West (14d 0/3) | headgear - | last run - days | form - | MARKET 1.2% | 09:00 median 67.00 | Matchbook 130.00
    comment: Elfiliamos is unexposed on debut with no form to assess, so any improvement is a matter of potential rather than evidence. She carries 156 lb, and she remains open to progress as a newcomer.
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mountain Gem (hrs_17395098413) | 4yo F | 156lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Karen Jewell (14d 0/1) | headgear - | last run 36 days | form 6 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 240.00
    DATA: model 2.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 8 Nov Sandown NH Flat 16f Good To Soft 6/6 fig 80
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
