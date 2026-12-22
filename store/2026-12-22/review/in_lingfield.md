# Card review packet: Lingfield, 2026-12-22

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
{"meeting": "lingfield", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:30 Lingfield | race_id rac_32308295526 | Ossie's 70th Birthday EBF Junior 'National Hunt' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m | going Soft | Turf | 3 runners | rating band - | age 3yo
DATA pace: Unclear - Running styles known for only 0 of 3 runners.
- Golden Chalice (hrs_17397342949) | 3yo G | 154lb | OR - | draw 0 | jockey Sean Bowen | trainer Warren Greatrex (14d 3/21) | headgear - | last run - days | form - | MARKET 46.0% | 09:00 median 2.00 | Matchbook 2.16
    comment: Golden Chalice is unexposed with no recorded form to lean on, so the gelding is open to improvement on debut. He carries 154 lb, and with nothing to judge him by, this is all about what he shows first time.
    DATA: model 33.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Paddy Og (hrs_17397343992) | 3yo C | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Toby Bulgin (14d 0/0) | headgear - | last run - days | form - | MARKET 31.9% | 09:00 median 2.88 | Matchbook 3.15
    comment: Paddy Og is an unexposed colt with no recorded form, so this is a clean slate and there's likely more to come. He carries 154 lb and remains yet to win, which leaves plenty of room for improvement.
    DATA: model 33.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Backstabber (hrs_17397341906) | 3yo G | 154lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 3/27) | headgear - | last run - days | form - | MARKET 22.2% | 09:00 median 4.00 | Matchbook 4.60
    comment: Backstabber is an unraced gelding with no form to go on, so he is totally unexposed and open to improvement. He carries 154 lb on debut, and the lack of any run leaves plenty to learn about him.
    DATA: model 33.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 1:00 Lingfield | race_id rac_32308291652 | Stair And Banister Ltd Conditional Jockeys' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m | going Soft | Turf | 5 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Touquet is the only habitual front-runner and may be allowed an easy lead.
- In Limbo (hrs_29622061) | 8yo G | 162lb | OR 101 | draw 0 | jockey Jack Stenhouse(3) | trainer Chris Honour (14d 2/8) | headgear - | last run 23 days | form 51/743 | MARKET 33.9% | 09:00 median 2.75 | Matchbook 2.80
    comment: The risk is a weight of 162 lb, with just one win in his last five starts.
    DATA: model 11.7% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 28 Oct Newton Abbot Hurdle 17f Good To Soft 7/8 fig 100; 20 Nov Chepstow Hurdle 16f Soft 4/10 fig 100; 29 Nov Ffos Las Chase 16f Good To Soft 3/8 fig 103
    DATA for: Trainer 25% wins (2/8), last 14 days
- Touquet (hrs_37987957) | 7yo G | 168lb | OR 107 | draw 0 | jockey Benjamin Macey | trainer Nick Gifford (14d 1/7) | headgear t | last run 11 days | form 122-82 | MARKET 29.0% | 09:00 median 3.00 | Matchbook 3.40
    comment: Touquet arrives sharp after finishing second last time out just 11 days ago, with seconds also three and four starts back and a win five starts back, and he has run over today's trip and going. The main risk is the 168 lb he must carry, with an eighth two starts back also on the card.
    DATA: model 30.9% | style Leader (led 29% of runs) | runs in data 5 | last 3: 2 Apr Chepstow Chase 16.1f Good To Soft 2/5; 3 Nov Lingfield Chase 16f Good 8/8 fig 85; 11 Dec Doncaster Chase 16.5f Good 2/6 fig 107
    DATA for: Best recent form figure 107, 5 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- The Bellhop (hrs_53211655) | 4yo G | 167lb | OR 112 | draw 0 | jockey Freddie Mitchell | trainer Jamie Moore & Josh Moore (14d 3/27) | headgear b | last run 30 days | form 45-552 | MARKET 25.2% | 09:00 median 3.50 | Matchbook 3.90
    comment: The Bellhop comes here on a high after a second last time out, and he has run over today's trip and going before, with 30 days since that run to freshen him up.
    DATA: model 31.5% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 10 Oct Chepstow Hurdle 16.1f Good To Soft 5/12; 6 Nov Fontwell Hurdle 19f Good 5/8 fig 109; 22 Nov Exeter Hurdle 16.5f Good 2/6 fig 112
    DATA for: Best recent form figure 112, 10 lb above field average; Official rating 112, 8 lb above field average
    DATA against: First run over fences in our data
- Just Forty (hrs_50188033) | 5yo G | 154lb | OR 93 | draw 0 | jockey Chad Bament | trainer Michael Madgwick (14d 0/2) | headgear - | last run 10 days | form 5PP-P5 | MARKET 6.0% | 09:00 median 15.00 | Matchbook 16.50
    comment: Just Forty is hard to fancy, pulled up in three of his last five and yet to win in that spell, though a fifth last time out and a quick 10-day turnaround hint at some life.
    DATA: model 8.0% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 12 Jan Hereford Chase 20.9f Soft PU/11; 15 Oct Fontwell Hurdle 21.5f Good To Soft PU/6; 12 Dec Lingfield Chase 20f Good To Soft 5/9 fig 85
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 85, 17 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 93, 11 lb below field average; Last-run finishing speed -3.2% vs that field (faded); Pulled up in 2 of its last 3 jumps runs
- Iskar d'Airy (hrs_29394435) | 8yo G | 167lb | OR 106 | draw 0 | jockey Cian Murphy(10) | trainer Jamie Moore & Josh Moore (14d 3/27) | headgear - | last run 419 days | form 1/153- | MARKET 5.8% | 09:00 median 15.00 | Matchbook 17.50
    comment: Iskar d'Airy won twice in his last four starts, taking a first three starts back and another four back, and was third last time out, while he has run over today's trip. The big risk is a 419-day absence, with 167 lb to carry too.
    DATA: model 17.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 419-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:30 Lingfield | race_id rac_32308293589 | Jim Wilds Little Christmas Cracker Mares' Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m3f110y | going Soft | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Madam To You, Miss Spec). A fair, even gallop is most likely.
- Madam To You (hrs_62393863) | 4yo F | 158lb | OR - | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 0/8) | headgear - | last run 29 days | form 1-2 | MARKET 31.1% | 09:00 median 2.75 | Matchbook 2.94
    DATA: model 6.0% | style Leader (led 57% of runs) | runs in data 1 | last 3: 23 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 2/12 fig 107
    DATA for: Best recent form figure 107, 6 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Royale Navy (hrs_17397340863) | 5yo M | 158lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/17) | headgear - | last run 604 days | form 21/ | MARKET 20.0% | 09:00 median 4.00 | Matchbook 4.90
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 35% wins (6/17), last 14 days
    DATA against: Returns from a 604-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Western Charm (hrs_59645495) | 5yo M | 158lb | OR 96 | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 1/19) | headgear - | last run 26 days | form 195-44 | MARKET 13.9% | 09:00 median 6.00 | Matchbook 6.80
    DATA: model 14.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 12 Apr Wincanton NH Flat 15.2f Good 5/5; 29 Oct Stratford Hurdle 22f Good To Soft 4/9 fig 99; 26 Nov Lingfield Hurdle 19.5f Good 4/9 fig 89
- St Marys Wantage (hrs_62645527) | 4yo F | 158lb | OR - | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 6/23) | headgear - | last run 53 days | form 0-3 | MARKET 13.1% | 09:00 median 6.00 | Matchbook 7.40
    DATA: model 8.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 18 Mar Huntingdon NH Flat 15.8f Good 10/14; 30 Oct Uttoxeter Hurdle 16f Good 3/13 fig 102
    DATA for: Trainer 26% wins (6/23), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Miss Spec (hrs_17394533107) | 5yo M | 158lb | OR - | draw 0 | jockey Fern O'Brien(5) | trainer Fergal O'Brien (14d 4/27) | headgear - | last run 33 days | form 1-43 | MARKET 11.3% | 09:00 median 7.00 | Matchbook 8.60
    DATA: model 9.7% | style Leader (led 57% of runs) | runs in data 2 | last 3: 28 Oct Newton Abbot NH Flat 17f Good To Soft 4/7 fig 86; 19 Nov Warwick NH Flat 16f Soft 3/16 fig 97
    DATA for: Last-run finishing speed +3.8% vs that field (finished strongly)
    DATA against: Best recent form figure 97, 4 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Kayleigh (hrs_50842015) | 6yo M | 158lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Robert Stephens (14d 1/6) | headgear - | last run 297 days | form 4/4- | MARKET 5.9% | 09:00 median 13.00 | Matchbook 17.00
    DATA: model 8.9% | style Unknown | runs in data 1 | last 3: 28 Feb Newbury NH Flat 16.3f Good To Soft 4/8
    DATA against: Returns from a 297-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Shallow Bowles (hrs_51650095) | 6yo M | 158lb | OR 105 | draw 0 | jockey Mr Daniel Williams(7) | trainer Nick Scholfield (14d 2/10) | headgear - | last run 33 days | form 4846-P | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 24.2% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 29 Jan Thurles Hurdle 15.8f Heavy 4/18; 10 Feb Limerick Hurdle 15.7f Heavy 6/11; 19 Nov Warwick Hurdle 21f Soft PU/9
    DATA for: Official rating 105, 6 lb above field average; Trainer 20% wins (2/10), last 14 days
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Dairylane Daisy (hrs_34571404) | 8yo M | 158lb | OR 95 | draw 0 | jockey Charlie Price | trainer Camilla Poulton (14d 0/1) | headgear - | last run 742 days | form 69424/ | MARKET 1.2% | 09:00 median 67.00 | Matchbook 100.00
    DATA: model 13.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 742-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Emerald Ocean (hrs_56559377) | 5yo M | 158lb | OR - | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Ryan Hatch (14d 1/4) | headgear t | last run 220 days | form 0-7 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 220.00
    DATA: model 2.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 14 Mar Uttoxeter NH Flat 15.8f Soft 12/12; 16 May Uttoxeter Hurdle 19.9f Good 7/8
    DATA against: Returns from a 220-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Queens Glance (hrs_65549960) | 4yo F | 158lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Mark Rimell (14d 0/2) | headgear - | last run 12 days | form 4750 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 380.00
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 4 | last 3: 30 Jun Stratford NH Flat 16.3f Good To Firm 7/7; 4 Sep Worcester NH Flat 16f Good 5/9; 10 Dec Warwick Hurdle 16f Good To Soft 12/17

## 2:00 Lingfield | race_id rac_32308297463 | Surrey National Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 3m4f178y | going Soft | Turf | 9 runners | rating band 0-135 | age 5yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Catch Catchfire (hrs_38579387) | 7yo G | 149lb | OR 107 | draw 0 | jockey Sean Bowen | trainer Ian Williams (14d 2/26) | headgear p | last run 26 days | form U2PP-9 | MARKET 22.9% | 09:00 median 3.75 | Matchbook 4.20 | CHECK (skip line 3.56)
    comment: Catch Catchfire is hard to fancy, having finished ninth last time out and been pulled up in the two runs before that, though a second four starts back shows he has a run in him.
    DATA: model 9.8% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 20 Feb Exeter Chase 30.7f Heavy PU/8; 14 Mar Uttoxeter Chase 34f Soft PU/16; 26 Nov Market Rasen Hurdle 23f Good To Soft 9/9
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 107, 9 lb below field average; Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 2 of its last 4 jumps runs
- Jaccours (hrs_38017469) | 7yo G | 157lb | OR 115 | draw 0 | jockey Charlie Price | trainer Robbie Llewellyn (14d 0/6) | headgear p | last run 15 days | form P6-2P1 | MARKET 17.5% | 09:00 median 5.00 | Matchbook 5.40
    comment: Jaccours won last time out, but he was pulled up twice in his last five starts and his form has been inconsistent, so he is hard to fancy under 157 lb.
    DATA: model 10.2% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 14 Oct Ffos Las Chase 28f Soft 2/7 fig 110; 21 Nov Haydock Chase 25.5f Good PU/6; 7 Dec Ffos Las Chase 25.5f Good To Soft 1/13 fig 115
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Passing Well (hrs_27983263) | 9yo G | 162lb | OR 120 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/17) | headgear t | last run 647 days | form 23233/ | MARKET 16.7% | 09:00 median 5.00 | Matchbook 5.80
    comment: The main risk is a 647-day absence, with 162 lb to carry too.
    DATA: model 10.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 35% wins (6/17), last 14 days
    DATA against: Returns from a 647-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Karnaval Point (hrs_42847455) | 6yo G | 163lb | OR 121 | draw 0 | jockey Mr Lucas Murphy(7) | trainer David Pipe (14d 2/19) | headgear tb | last run 38 days | form 356236 | MARKET 9.6% | 09:00 median 9.00 | Matchbook 10.00
    comment: The main risk is a sixth last time out after 38 days off, and he is still yet to win in his last six starts.
    DATA: model 16.4% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 7 Oct Worcester Chase 23f Good 2/6; 24 Oct Cheltenham Chase 25f Good To Soft 3/9 fig 120; 14 Nov Cheltenham Chase 25f Good 6/9 fig 117
    DATA for: Best recent form figure 120, 5 lb above field average; Official rating 121, 5 lb above field average; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- My Gift To You (hrs_28891597) | 8yo G | 161lb | OR 119 | draw 0 | jockey Harry Cobden | trainer James Owen (14d 7/45) | headgear tv | last run 31 days | form -15363 | MARKET 8.7% | 09:00 median 9.00 | Matchbook 12.00
    DATA: model 11.2% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 28 Jun Uttoxeter Hurdle 23.3f Good 3/10; 23 Oct Cheltenham Chase 25f Good To Soft 6/11 fig 113; 21 Nov Ascot Chase 29.5f Good To Firm 3/8 fig 118
    DATA for: Has won at this trip or further; Good recent finishing positions
- Dartmoor Pirate (hrs_33774643) | 7yo G | 168lb | OR 126 | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 1/19) | headgear tp (1st time) | last run 46 days | form 11UP-P | MARKET 8.3% | 09:00 median 10.00 | Matchbook 12.00
    DATA: model 13.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 28 Feb Doncaster Chase 26f Soft UR/8; 2 May Punchestown Chase 24.5f Yielding PU/21; 6 Nov Aintree Chase 25f Good To Soft PU/12
    DATA for: Official rating 126, 10 lb above field average; First-time headgear
    DATA against: Poor recent finishing positions; Carries 10 lb more than average; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 2 of its last 4 jumps runs
- Ventura Highway (hrs_35015421) | 6yo G | 162lb | OR 120 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 3/27) | headgear t | last run 37 days | form 067-75 | MARKET 6.7% | 09:00 median 12.00 | Matchbook 15.50
    comment: Ventura Highway has been without a win in his last five starts, finishing fifth last time out after a seventh and another seventh before that, though he has run on today's going before. A 37-day break and 162 lb under a mark of 120 make this a tough ask.
    DATA: model 6.8% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 6 May Newton Abbot Chase 21f Good 7/7; 15 Nov Fontwell Chase 27.5f Soft 5/11 fig 115
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Miralago (hrs_26023669) | 8yo G | 153lb | OR 111 | draw 0 | jockey Lorcan Murtagh | trainer Georgina Nicholls (14d 0/4) | headgear tp | last run 17 days | form 3P5-64 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 17.00
    comment: Miralago is winless in his last five, though a fourth last time out, 17 days ago, shows he's in reasonable shape, and he has run on today's going before.
    DATA: model 11.7% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 2 Apr Chepstow Chase 19.4f Good To Soft 5/6; 15 Oct Fontwell Chase 19.5f Good To Soft 6/7; 5 Dec Chepstow Chase 19.5f Good To Soft 4/9 fig 109
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 109, 6 lb below field average; Official rating 111, 5 lb below field average; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Gold Clermont (hrs_21267190) | 10yo M | 147lb | OR 105 | draw 0 | jockey Chad Bament(5) | trainer Andy Irvine (14d 0/8) | headgear p | last run 32 days | form P31-P6 | MARKET 3.5% | 09:00 median 26.00 | Matchbook 28.00
    comment: Gold Clermont is hard to fancy after a sixth last time out and a pulled up two starts back, with two pulled-up efforts in her last five. On the plus side, she won three starts back, has run over today's trip and going, and returns after 32 days off, though 147 lb is a hefty burden.
    DATA: model 10.7% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 24 Apr Fontwell Chase 26f Good 1/5; 9 May Hexham Chase 24.2f Good To Soft PU/8; 20 Nov Chepstow Chase 23.5f Good 6/11
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 105, 11 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -2.2% vs that field (faded); Pulled up in 2 of its last 5 jumps runs; Aged 10, older than most of this field

## 2:30 Lingfield | race_id rac_32308299400 | James (Jimmy) Cumber Memorial Novices' Handicap Steeple Chase
Chase | Class 5 | 2m6f10y | going Soft | Turf | 10 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (Camshaft, Jukebox Joker). A fair, even gallop is most likely.
- Pop's Folly (hrs_47098807) | 6yo G | 160lb | OR 92 | draw 0 | jockey James Best | trainer Georgina Nicholls (14d 0/4) | headgear p | last run 26 days | form 63P-P1 | MARKET 21.4% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    comment: The main risk is consistency, as he was pulled up in two of the three runs before that success.
    DATA: model 15.0% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 17 Mar Exeter Hurdle 23.1f Good To Soft PU/17; 12 Oct Worcester Chase 20f Good PU/9; 26 Nov Lingfield Chase 20f Good 1/6 fig 88
    DATA for: Official rating 92, 6 lb above field average
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Le Galli Bier (hrs_50187809) | 5yo G | 168lb | OR 100 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 3/27) | headgear tp | last run 38 days | form 2U35-3 | MARKET 18.3% | 09:00 median 4.50 | Matchbook 5.60
    comment: Third last time out and a third three starts back, Le Galli Bier is consistent and has run over today's trip and going before, though he is yet to win in his last five.
    DATA: model 14.8% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 23 Feb Plumpton Chase 19.8f Soft 3/5; 27 Mar Fontwell Chase 19.5f Good To Soft 5/8; 14 Nov Windsor Chase 22f Good 3/6 fig 100
    DATA for: Best recent form figure 100, 14 lb above field average; Official rating 100, 14 lb above field average; Good recent finishing positions
    DATA against: Carries 13 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Gorcombe And Wise (hrs_48853735) | 6yo G | 150lb | OR 82 | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/20) | headgear - | last run 299 days | form 88/71- | MARKET 16.8% | 09:00 median 5.00 | Matchbook 5.80
    comment: Gorcombe And Wise won last time out, but that came after a seventh and two eighths, and he returns from a 299-day absence with a yard 0 from 20 lately.
    DATA: model 17.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 29 Jan Wincanton Hurdle 19.8f Heavy 7/11; 26 Feb Taunton Hurdle 19f Good To Soft 1/9
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Returns from a 299-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Jukebox Joker (hrs_412694884) | 6yo G | 152lb | OR 84 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/33) | headgear - | last run 21 days | form 128-33 | MARKET 12.0% | 09:00 median 7.25 | Matchbook 7.80
    comment: Jukebox Joker has been placed in each of his last two, finishing third last time out and third two starts back, and has run on today's going before, but a trainer 0/33 in the last 14 days and 152 lb on his back temper enthusiasm.
    DATA: model 11.4% | style Prominent (led 43% of runs) | runs in data 5 | last 3: 26 Feb Ludlow Hurdle 21.2f Good To Soft 8/8; 5 May Ffos Las Hurdle 20f Good 3/10; 1 Dec Southwell Hurdle 20.5f Good To Soft 3/9 fig 81
    DATA for: Last-run finishing speed +3.6% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 81, 5 lb below field average; Trainer 0 wins from 33 runs, last 14 days; First run over fences in our data
- Camshaft (hrs_60250127) | 5yo M | 163lb | OR 95 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 0/32) | headgear p | wind surgery | last run 51 days | form 1-13P5 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 10.00
    comment: The risk is a 51-day layoff after a pulled up and a fifth, with her yard 0/32 in the last 14 days.
    DATA: model 16.2% | style Leader (led 83% of runs) | runs in data 7 | last 3: 15 Jul Uttoxeter Hurdle 23.3f Good 3/10; 28 Aug Fontwell Hurdle 25.8f Good PU/5; 1 Nov Huntingdon Hurdle 25f Good 5/8 fig 92
    DATA for: Best recent form figure 92, 6 lb above field average; Official rating 95, 9 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 32 runs, last 14 days; Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs; First run over fences in our data
- Wings of Arion (hrs_61171838) | 6yo G | 144lb | OR 76 | draw 0 | jockey Shane Fenelon(5) | trainer Mickey Bowen (14d 1/14) | headgear - | last run 21 days | form 608-5 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 14.00
    comment: Wings of Arion is hard to fancy, winless in his last four with a fifth last time out, an eighth two starts back and a sixth four starts back, and he carries 144 lb off an official mark of 76.
    DATA: model 1.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 13 Feb Chepstow Hurdle 16.1f Soft 11/14; 1 Mar Ffos Las Hurdle 20f Heavy 8/9; 1 Dec Sedgefield Chase 26.5f Good 5/6 fig 68
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 68, 18 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 76, 10 lb below field average; Last-run finishing speed -3.7% vs that field (faded)
- Cauvicourt (hrs_39488274) | 6yo G | 166lb | OR 98 | draw 0 | jockey Ben Poste | trainer Nikki Evans (14d 0/3) | headgear - | last run 34 days | form 9232/7 | MARKET 5.4% | 09:00 median 17.00 | Matchbook 17.50
    comment: The one risk is a seventh last time out, and he is yet to win in his last five, while 166 lb is a hefty burden.
    DATA: model 5.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 18 Nov Ffos Las Hurdle 20f Good To Soft 7/11 fig 85
    DATA for: Official rating 98, 12 lb above field average
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights); Carries 11 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Lady Harriett (hrs_34690306) | 7yo M | 142lb | OR 72 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 1/14) | headgear p | last run 121 days | form PP-560 | MARKET 5.3% | 09:00 median 17.00 | Matchbook 18.00
    comment: Lady Harriett is winless in her last five, with two pulled-up efforts and only a sixth and a fifth to show recently, and she returns after 121 days off, so she is hard to fancy.
    DATA: model 9.6% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 4 May Warwick Hurdle 25f Good 5/8; 25 May Cartmel Hurdle 22.1f Good 6/11; 23 Aug Worcester Hurdle 20f Good 11/13
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 72, 14 lb below field average; Returns from a 121-day break; Pulled up in 2 of its last 5 jumps runs
- Vicomte Le Brave (hrs_17393689320) | 7yo G | 161lb | OR 93 | draw 0 | jockey Tom Cannon | trainer Cynthia Woods (14d 0/2) | headgear tp | last run 28 days | form -P3567 | MARKET 2.1% | 09:00 median 41.00 | Matchbook 55.00
    comment: Lightly raced and open to improvement, Vicomte Le Brave is yet to win but showed a third four starts back, and he returns after 28 days off following a seventh last time out, carrying 161 lb off an official mark of 93.
    DATA: model 3.8% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 21 Oct Worcester Chase 20f Good To Soft 5/6; 2 Nov Plumpton Hurdle 20.5f Good 6/7; 24 Nov Southwell Chase 24.5f Good 7/9
    DATA for: Official rating 93, 7 lb above field average
    DATA against: Carries 6 lb more than average
- Engaging Sam (hrs_28110229) | 9yo G | 142lb | OR 67 | draw 0 | jockey Marc Goldstein | trainer Paddy Butler (14d 0/1) | headgear v | last run 258 days | form /657U- | MARKET 1.6% | 09:00 median 34.00 | Matchbook 120.00
    comment: Engaging Sam unseated last time out and has been without a win in his last four starts, with a seventh and a fifth before that, while a 258-day absence raises fitness doubts.
    DATA: model 4.8% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 23 Feb Plumpton Hurdle 25f Soft 7/9; 8 Apr Fontwell Chase 19.5f Good To Soft UR/7
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 67, 19 lb below field average; Returns from a 258-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs; Aged 9, older than most of this field

## 3:00 Lingfield | race_id rac_32308301337 | Drainage Solutions (JP) Ltd Handicap Hurdle Race
Hurdle | Class 4 | 2m7f0y | going Soft | Turf | 6 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Has Troke is the only habitual front-runner and may be allowed an easy lead.
- Presenting Milan (hrs_44264472) | 6yo G | 166lb | OR 106 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Robert Hawker (14d 0/2) | headgear - | last run 4 days | form /1-322 | MARKET 40.7% | 09:00 median 2.20 | Matchbook 2.38
    comment: Presenting Milan arrives in cracking nick, a second last time out and another second two starts back, with a win four starts back, and he has run over today's trip and going before. Only four days since his last run and 166 lb on his back is the main risk.
    DATA: model 12.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 21 Oct Worcester Hurdle 20f Good To Soft 3/8 fig 105; 24 Nov Southwell Hurdle 20.5f Good 2/15 fig 103; 18 Dec Uttoxeter Hurdle 23.5f Soft 2/15 fig 109
    DATA for: Best recent form figure 109, 9 lb above field average; Last-run finishing speed +9.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- Glance of Glory (hrs_51988937) | 6yo G | 166lb | OR 106 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 2/18) | headgear p | last run 9 days | form 8-31F1 | MARKET 24.6% | 09:00 median 3.62 | Matchbook 3.95
    comment: Glance of Glory arrives in cracking nick, a winner last time out just nine days ago and again three starts back, with a third four starts back also in the book.
    DATA: model 29.9% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 3 Oct Fontwell Hurdle 21.7f Good 1/4; 27 Oct Bangor-on-Dee Hurdle 23f Good F/9; 13 Dec Southwell Hurdle 20.5f Good To Soft 1/11 fig 108
    DATA for: Best recent form figure 108, 8 lb above field average; Last-run finishing speed +4.4% vs that field (finished strongly)
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Ami Bondhu (hrs_34637813) | 7yo G | 155lb | OR 95 | draw 0 | jockey Tabitha Worsley | trainer Nick Gifford (14d 1/7) | headgear - | wind surgery | last run 37 days | form 0333-1 | MARKET 14.2% | 09:00 median 6.50 | Matchbook 6.80
    comment: He has run on today's going before.
    DATA: model 18.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 9 Feb Plumpton Hurdle 25f Soft 3/6; 23 Feb Plumpton Hurdle 25f Soft 3/9; 15 Nov Fontwell Hurdle 21.5f Soft 1/8 fig 89
    DATA for: Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 89, 11 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 95, 8 lb below field average
- Jukebox Fury (hrs_37890055) | 7yo G | 167lb | OR 107 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 6/23) | headgear - | last run 242 days | form 11/40- | MARKET 9.5% | 09:00 median 9.50 | Matchbook 10.50
    comment: Jukebox Fury won two of his last four starts, taking victory three and four starts back, and he has run on today's going before, with the in-form yard going well at 6 from 23. The main risk is a 242-day absence, plus a fourth two starts back and an unplaced run last time out.
    DATA: model 14.7% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 16 Mar Ffos Las Hurdle 20f Soft 4/8; 24 Apr Perth Hurdle 26.6f Good 11/12
    DATA for: Trainer 26% wins (6/23), last 14 days
    DATA against: Last-run finishing speed -4.9% vs that field (faded); Returns from a 242-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Stratton Oakmont (hrs_21290941) | 10yo G | 168lb | OR 108 | draw 0 | jockey Harry Cobden | trainer Kayley Woollacott (14d 2/8) | headgear p | last run 44 days | form 170P-6 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 18.50
    DATA: model 14.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 14 Feb Ascot Hurdle 23.6f Good To Soft 11/18; 22 Mar Exeter Hurdle 23.1f Good PU/8; 8 Nov Ffos Las Hurdle 24f Soft 6/11 fig 96
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Recent figures 12 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs; Aged 10, older than most of this field
- Has Troke (hrs_23905735) | 9yo G | 159lb | OR 99 | draw 0 | jockey Harry Bannister | trainer Alex Hales (14d 0/10) | headgear - | last run 28 days | form /357-4 | MARKET 5.1% | 09:00 median 18.75 | Matchbook 18.50
    comment: Has Troke is hard to fancy, winless in his last four and beaten in a fourth last time out after a seventh and a fifth, though a third four starts back shows he can go close. He has run over today's trip and going, but 159 lb is a big burden.
    DATA: model 9.7% | style Leader (led 54% of runs) | runs in data 3 | last 3: 23 Jan Warwick Hurdle 25f Good To Soft 5/9; 17 Feb Market Rasen Hurdle 23.1f Soft 7/9; 24 Nov Southwell Hurdle 24.5f Good 4/9 fig 96
    DATA for: Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 3 runs

## 3:30 Lingfield | race_id rac_32308303274 | Sky Sports Racing Virgin 512 Handicap Hurdle Race
Hurdle | Class 5 | 2m3f110y | going Soft | Turf | 7 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Emerald Tir (hrs_56559321) | 5yo G | 161lb | OR 98 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Ryan Hatch (14d 1/4) | headgear t | last run 5 days | form 43541 | MARKET 57.4% | 09:00 median 1.57 | Matchbook 1.65
    DATA: model 24.8% | style Held up (led 5% of runs) | runs in data 5 | last 3: 29 Oct Stratford Hurdle 16.5f Good To Soft 5/9; 9 Nov Stratford Hurdle 16.5f Good To Soft 4/12 fig 95; 17 Dec Ffos Las Hurdle 20f Good To Soft 1/10 fig 99
    DATA for: Last-run finishing speed +6.2% vs that field (finished strongly); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Laurier des Obeaux (hrs_51866437) | 5yo G | 167lb | OR 104 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 3/27) | headgear - | last run 32 days | form /354-8 | MARKET 13.4% | 09:00 median 6.00 | Matchbook 8.00
    DATA: model 11.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 27 Feb Newbury Hurdle 20.5f Good To Soft 4/6; 20 Nov Chepstow Hurdle 19.5f Soft 8/11
    DATA for: Official rating 104, 7 lb above field average
    DATA against: Last-run finishing speed -5.3% vs that field (faded); Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Affinitive (hrs_62941137) | 4yo G | 166lb | OR 103 | draw 0 | jockey Brendan Powell | trainer Henrietta C Knight (14d 1/7) | headgear - | last run 32 days | form 52-34 | MARKET 10.1% | 09:00 median 8.50 | Matchbook 10.00
    comment: Affinitive arrives consistent, with a fourth last time out, a third two starts back and a second three starts back, yet he is without a win in his last four starts and has run over today's trip before.
    DATA: model 16.9% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 18 Apr Bangor-on-Dee NH Flat 16.7f Good 2/11; 30 Oct Uttoxeter Hurdle 20f Good 3/4 fig 95; 20 Nov Ascot Hurdle 19.5f Good 4/7 fig 94
    DATA for: Official rating 103, 6 lb above field average; Good recent finishing positions
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Last-run finishing speed -2.1% vs that field (faded); Carries 6 lb more than average
- Don't Rein Me In (hrs_57909628) | 4yo G | 163lb | OR 100 | draw 0 | jockey Ciaran Gethings | trainer Chris Honour (14d 2/8) | headgear - | last run 15 days | form 047-55 | MARKET 6.8% | 09:00 median 13.00 | Matchbook 14.50
    comment: Fit after just 15 days off, Don't Rein Me In has been consistent without a win, finishing fifth in each of his last two, and he has run on today's going before.
    DATA: model 5.9% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 22 Mar Exeter Hurdle 16.7f Good 7/9; 5 Sep Stratford Hurdle 16.3f Good 5/6; 7 Dec Ffos Las Hurdle 16f Good To Soft 5/12 fig 95
    DATA for: Trainer 25% wins (2/8), last 14 days; Last-run finishing speed +2.0% vs that field (finished strongly)
- My Granny Lily (hrs_28891646) | 8yo M | 143lb | OR 80 | draw 0 | jockey David Noonan | trainer Nigel Hawke (14d 2/11) | headgear b | last run 402 days | form PP4/1- | MARKET 6.3% | 09:00 median 15.00 | Matchbook 15.00
    comment: My Granny Lily won last time out but that came 402 days ago, and she was pulled up in two of the three runs before it, so a long layoff is hard to overlook.
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 17 lb less than average
    DATA against: Official rating 80, 17 lb below field average; Returns from a 402-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Lipstick (hrs_44975140) | 5yo G | 168lb | OR 105 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/33) | headgear - | last run 32 days | form 834-P | MARKET 3.5% | 09:00 median 26.00 | Matchbook 28.00
    DATA: model 22.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 21 Feb Chepstow Hurdle 16.1f Soft 4/9; 20 Nov Chepstow Hurdle 19.5f Soft PU/11
    DATA for: Official rating 105, 8 lb above field average
    DATA against: Trainer 0 wins from 33 runs, last 14 days; Carries 8 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Lucky Rose (hrs_33391029) | 8yo M | 153lb | OR 90 | draw 0 | jockey Freddie Mitchell(3) | trainer Camilla Poulton (14d 0/1) | headgear - | last run 524 days | form 2/317- | MARKET 2.5% | 09:00 median 26.00 | Matchbook 60.00
    comment: Lucky Rose is hard to fancy after a seventh last time out and a 524-day absence, though she carries 153 lb. On the plus side, she won two starts back, was third three starts back, and has run over today's trip and going.
    DATA: model 10.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 90, 7 lb below field average; Returns from a 524-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
