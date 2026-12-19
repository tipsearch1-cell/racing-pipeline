# Card review packet: Ascot, 2026-12-19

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
{"meeting": "ascot", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:35 Ascot | race_id rac_32308035968 | Ascot Shop Novices' Handicap Hurdle Race (GBB Race)
Hurdle | Class 4 | 3m0f102y | going Good | Turf | 9 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - Masterius is the only habitual front-runner and may be allowed an easy lead.
- Baile An Or (hrs_51185820) | 5yo G | 159lb | OR 108 | draw 0 | jockey Freddie Gingell | trainer Joe Tizzard (14d 2/28) | headgear - | last run 28 days | form 04-761 | MARKET 30.0% | 09:00 median 3.00 | Matchbook 3.15 | CHECK (skip line 2.85)
    DATA: model 17.5% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 10 Oct Chepstow Hurdle 19.5f Good To Soft 7/13; 29 Oct Ffos Las Hurdle 20f Heavy 6/11 fig 93; 21 Nov Ascot Hurdle 24.5f Good To Firm 1/7 fig 104
    DATA for: Last-run finishing speed +4.2% vs that field (finished strongly); Has won at this trip or further
- Typhoon Warrior (hrs_57718752) | 5yo G | 161lb | OR 110 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/87) | headgear - | last run 25 days | form 366-91 | MARKET 27.7% | 09:00 median 3.25 | Matchbook 3.40
    comment: Typhoon Warrior won last time out, but that came after a ninth, two sixth-place finishes and a third in the previous four runs, so consistency is a concern.
    DATA: model 15.8% | style Held up (led 3% of runs) | runs in data 5 | last 3: 8 Mar Warwick Hurdle 16f Good To Soft 6/11; 9 Oct Chepstow Hurdle 16.1f Good To Soft 9/15; 24 Nov Southwell Hurdle 20.5f Good 1/15 fig 104
    DATA for: Trainer 21% wins (18/87), last 14 days
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Bold Step (hrs_60492418) | 6yo G | 167lb | OR 116 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 5/19) | headgear - | last run 47 days | form 2-21 | MARKET 15.8% | 09:00 median 5.50 | Matchbook 6.00
    comment: Bold Step arrives in cracking form, a winner last time out after two seconds before that, and he has run on today's going before.
    DATA: model 23.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 9 Jan Exeter NH Flat 16.7f Good To Soft 2/11; 19 May Hexham Hurdle 20.1f Good 2/3; 2 Nov Plumpton Hurdle 20.5f Good 1/7 fig 111
    DATA for: Best recent form figure 111, 6 lb above field average; Official rating 116, 6 lb above field average; Trainer 26% wins (5/19), last 14 days; Last-run finishing speed +8.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 6 lb more than average
- That's It Paddy (hrs_61684714) | 5yo G | 165lb | OR 114 | draw 0 | jockey Joe Anderson(3) | trainer Grace Harris (14d 1/8) | headgear - | last run 39 days | form P-6461 | MARKET 7.4% | 09:00 median 10.00 | Matchbook 14.50
    comment: That's It Paddy won last time out after a sixth and a fourth in his previous two runs, and he has run on today's going before.
    DATA: model 7.5% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 9 Aug Downpatrick Hurdle 21.8f Good 4/7; 10 Oct Chepstow Hurdle 19.5f Good To Soft 6/13; 10 Nov Lingfield Hurdle 23f Good 1/5 fig 109
    DATA for: Last-run finishing speed +5.2% vs that field (finished strongly)
- Masterius (hrs_64523277) | 4yo G | 165lb | OR 115 | draw 0 | jockey David Noonan | trainer David Pipe (14d 1/14) | headgear - | last run 22 days | form 223141 | MARKET 5.7% | 09:00 median 12.00 | Matchbook 22.00
    comment: Masterius won last time out and again three starts back, finishing in the first four in each of his last six runs, and he returns after 22 days with experience of today's going. The main risk is the 165 lb he must carry.
    DATA: model 12.7% | style Leader (led 54% of runs) | runs in data 5 | last 3: 13 Oct Southwell NH Flat 15.8f Good 1/4; 31 Oct Ascot Hurdle 15.5f Good To Firm 4/5 fig 96; 27 Nov Doncaster Hurdle 21f Good 1/5 fig 111
    DATA for: Best recent form figure 111, 6 lb above field average; Last-run finishing speed +4.9% vs that field (finished strongly); Good recent finishing positions; Pace: may get an uncontested lead
- Novelista (hrs_45474814) | 4yo G | 157lb | OR 107 | draw 0 | jockey James Bowen | trainer Warren Greatrex (14d 3/17) | headgear - | last run 41 days | form 62-27 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 18.50
    comment: Novelista has been a runner-up in two of his last four, a second two starts back and another three starts back, and his 41-day break suggests he should be fresh, having already run on today's going.
    DATA: model 8.7% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 2 May Goodwood Flat 16f Good 7/7; 6 Sep Fontwell Hurdle 19.1f Good 2/5; 8 Nov Sandown Hurdle 20f Good To Soft 7/8
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs
- Saint Invictus (hrs_49578025) | 5yo G | 156lb | OR 105 | draw 0 | jockey Bryan Carver | trainer Syd Hosie (14d 0/7) | headgear h | last run 16 days | form 7-0763 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 34.00
    comment: Carrying 156 lb off 105 is a big ask.
    DATA: model 1.9% | style Held up (led 4% of runs) | runs in data 5 | last 3: 23 Oct Cheltenham Hurdle 20f Good To Soft 7/7; 4 Nov Chepstow Hurdle 19.5f Good To Soft 6/14 fig 97; 3 Dec Wincanton Hurdle 24.5f Good To Firm 3/6 fig 100
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 100, 5 lb below field average; Official rating 105, 5 lb below field average
- Corsican Caper (hrs_31698016) | 6yo G | 151lb | OR 100 | draw 0 | jockey Gavin Sheehan | trainer Kevin & Lauren Frost (14d 0/10) | headgear - | last run 14 days | form 4-3185 | MARKET 3.0% | 09:00 median 29.00 | Matchbook 36.00
    comment: Corsican Caper was fifth last time out and eighth the run before, so the form has cooled since a win three starts back, and he carries 151 lb.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 12 | last 3: 27 Oct Catterick Flat 16f Soft 9/12; 14 Nov Windsor Hurdle 24f Good 8/12 fig 92; 5 Dec Aintree Hurdle 24.5f Good 5/9 fig 99
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 99, 6 lb below field average; Official rating 100, 10 lb below field average; Trainer 0 wins from 10 runs, last 14 days
- Snap Fish (hrs_35430717) | 7yo G | 168lb | OR 117 | draw 0 | jockey Rex Dingle | trainer Harry Ryall (14d 1/3) | headgear t | last run 596 days | form 141/2- | MARKET 2.1% | 09:00 median 41.00 | Matchbook 48.00
    comment: Snap Fish has two wins in his last four starts, including a second last time out and a victory two starts back, and he has run over today's trip and going before. The big risk is a 596-day absence, and he carries 168 lb.
    DATA: model 8.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 117, 7 lb above field average
    DATA against: Carries 7 lb more than average; Returns from a 596-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:10 Ascot | race_id rac_32308037905 | Howden Handicap Steeple Chase (GBB Race)
Chase | Class 2 | 2m2f181y | going Good | Turf | 8 runners | rating band 0-150 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Wreckless Eric (hrs_38580563) | 6yo G | 151lb | OR 127 | draw 0 | jockey Kielan Woods | trainer Jonjo & A.J. O'Neill (14d 1/33) | headgear p | last run 21 days | form 203-22 | MARKET 25.1% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    comment: Wreckless Eric has finished second last time out, second two starts back and third three starts back, so he is consistent and yet to win in that spell. He has run over today's trip and going, but the main risk is a stable struggling at 1/33 lately.
    DATA: model 21.4% | style Held up (led 4% of runs) | runs in data 7 | last 3: 24 Apr Chepstow Hurdle 16.1f Good 3/5; 29 Oct Ffos Las Chase 19.5f Good 2/6 fig 126; 28 Nov Newbury Chase 16.5f Good 2/11 fig 126
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Demnat (hrs_23240714) | 9yo G | 147lb | OR 123 | draw 0 | jockey Tom Bellamy | trainer Venetia Williams (14d 3/20) | headgear - | last run 21 days | form P329/5 | MARKET 22.4% | 09:00 median 4.00 | Matchbook 4.30
    comment: Fifth last time out and a second three starts back show Demnat can still run well, and he has run over today's trip and going, but he's yet to win in his last five and a ninth two starts back adds inconsistency. Carrying 147 lb off 123, he looks a mid-pack type.
    DATA: model 7.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 28 Nov Newbury Chase 22.5f Good 5/17 fig 121
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Carries 5 lb less than average
    DATA against: Official rating 123, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Clap of Thunder (hrs_37686873) | 6yo G | 144lb | OR 120 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 5/18) | headgear - | last run 33 days | form /43-41 | MARKET 18.8% | 09:00 median 4.50 | Matchbook 5.40
    DATA: model 21.4% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 28 Oct Huntingdon Chase 20f Good 4/9 fig 112; 16 Nov Plumpton Chase 17f Good 1/6 fig 120
    DATA for: Trainer 28% wins (5/18), last 14 days; Last-run finishing speed +2.8% vs that field (finished strongly); Carries 8 lb less than average
    DATA against: Best recent form figure 120, 5 lb below field average; Official rating 120, 8 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Etalon (hrs_27698342) | 9yo G | 164lb | OR 140 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/87) | headgear tp | last run 22 days | form -35P42 | MARKET 11.9% | 09:00 median 7.50 | Matchbook 8.20
    comment: Etalon comes here in good heart after a second last time out, just 22 days ago, and has run over today's trip and on this going before.
    DATA: model 9.1% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 14 Oct Ffos Las Chase 24f Soft PU/6; 7 Nov Aintree Chase 20f Good To Soft 4/11 fig 130; 27 Nov Newbury Chase 20f Good 2/5 fig 141
    DATA for: Best recent form figure 141, 16 lb above field average; Official rating 140, 12 lb above field average; Trainer 21% wins (18/87), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Carries 12 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Rightsotom (hrs_30672054) | 7yo G | 145lb | OR 121 | draw 0 | jockey Freddie Gingell | trainer Joe Tizzard (14d 2/28) | headgear - | last run 49 days | form F3P-00 | MARKET 11.4% | 09:00 median 8.00 | Matchbook 8.40
    comment: Rightsotom has run over today's trip and going, but he's winless in his last five, with unplaced efforts last time out and two starts back and a third four starts back his best finish.
    DATA: model 6.7% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 14 Mar Kempton Chase 18f Good PU/6; 10 Oct Chepstow Hurdle 19.5f Good To Soft 14/17; 31 Oct Ascot Hurdle 15.5f Good To Firm 12/16 fig 109
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 109, 16 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 121, 7 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 4 jumps runs
- Scarface (hrs_27139749) | 9yo G | 158lb | OR 134 | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 2/28) | headgear p | last run 43 days | form 531-P4 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 21.00
    comment: The one worry is a pulled-up effort two starts back and a 43-day break, with 158 lb to carry.
    DATA: model 13.6% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 4 Apr Newton Abbot Chase 21f Good 1/6; 14 Oct Ffos Las Chase 24f Soft PU/6; 6 Nov Hexham Chase 20f Good 4/6 fig 131
    DATA for: Best recent form figure 131, 6 lb above field average; Official rating 134, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Mark of Gold (hrs_16761563) | 9yo G | 168lb | OR 144 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 3/22) | headgear - | last run 602 days | form 33161/ | MARKET 4.0% | 09:00 median 21.00 | Matchbook 26.00
    comment: Mark of Gold won last time out and again three starts back, with a sixth two starts back the only blip in a solid run, and he has run over today's trip and going before. The huge risk is a 602-day absence, with 168 lb to carry too.
    DATA: model 13.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 144, 16 lb above field average
    DATA against: Carries 16 lb more than average; Returns from a 602-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Dr T J Eckleburg (hrs_22829009) | 8yo G | 142lb | OR 116 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 0/34) | headgear p | last run 69 days | form 3330-4 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 65.00
    comment: Yet to win in his last five, Dr T J Eckleburg was fourth last time out and has been off 69 days, while his trainer is 0 from 34 lately and he carries 142 lb. In his favour, he has run over today's trip and going, and has been third three times in that spell.
    DATA: model 7.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 21 Feb Chepstow Chase 16.1f Soft 3/5; 9 Apr Aintree Chase 15.8f Good To Soft 11/15; 11 Oct Chepstow Hurdle 16.1f Good To Soft 4/8
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 116, 12 lb below field average; Trainer 0 wins from 34 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace

## 1:45 Ascot | race_id rac_32308039842 | Howden Noel Novices' Steeple Chase (Grade 2) (GBB Race)
Chase | Class 1 | 2m2f181y | going Good | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Lone leader - Sober Glory is the only habitual front-runner and may be allowed an easy lead.
- Sober Glory (hrs_412693498) | 6yo G | 158lb | OR 153 | draw 0 | jockey Ben Jones | trainer Philip Hobbs & Johnson White (14d 4/13) | headgear - | last run 31 days | form 1124-1 | MARKET 56.8% | 09:00 median 1.67 | Matchbook 1.73
    DATA: model 37.5% | style Leader (led 63% of runs) | runs in data 5 | last 3: 10 Mar Cheltenham Hurdle 16.4f Good To Soft 2/11; 10 Apr Aintree Hurdle 16.5f Good To Soft 4/6; 18 Nov Ffos Las Chase 16f Good To Soft 1/4 fig 136
    DATA for: Official rating 153, 13 lb above field average; Trainer 31% wins (4/13), last 14 days; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Royal Infantry (hrs_34252855) | 7yo G | 158lb | OR 143 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/87) | headgear t | last run 22 days | form 95-112 | MARKET 22.3% | 09:00 median 4.00 | Matchbook 4.70
    DATA: model 23.0% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 20 Oct Hexham Chase 20f Good 1/3 fig 133; 6 Nov Aintree Chase 25f Good To Soft 1/3 fig 130; 27 Nov Newbury Chase 20f Good 2/5 fig 144
    DATA for: Best recent form figure 144, 10 lb above field average; Trainer 21% wins (18/87), last 14 days; Has won at this trip or further; Good recent finishing positions
- Callisto du Nord (hrs_59961307) | 4yo G | 150lb | OR 138 | draw 0 | jockey Tom Bellamy | trainer Venetia Williams (14d 3/20) | headgear - | last run 45 days | form 115-11 | MARKET 12.6% | 09:00 median 7.50 | Matchbook 8.00
    DATA: model 14.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Folie Golith (hrs_51491909) | 4yo F | 143lb | OR 135 | draw 0 | jockey Sean Bowen | trainer Faye Bramley (14d 1/10) | headgear - | last run 35 days | form 262-13 | MARKET 4.3% | 09:00 median 21.00 | Matchbook 24.00
    DATA: model 14.7% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 16 Oct Uttoxeter Chase 16f Good 1/3 fig 122; 14 Nov Cheltenham Chase 16f Good 3/5 fig 133
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Official rating 135, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Fiercely Proud (hrs_32278477) | 7yo G | 158lb | OR 133 | draw 0 | jockey Kielan Woods | trainer Ben Pauling (14d 5/19) | headgear - | wind surgery | last run 26 days | form 0100-3 | MARKET 4.0% | 09:00 median 23.00 | Matchbook 26.00
    DATA: model 10.0% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 13 Mar Cheltenham Hurdle 20.3f Good To Soft 12/24; 10 Apr Aintree Hurdle 20f Good To Soft 13/22; 23 Nov Bangor-on-Dee Chase 17.5f Good To Soft 3/4 fig 124
    DATA for: Trainer 26% wins (5/19), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 124, 10 lb below field average; Official rating 133, 7 lb below field average

## 2:20 Ascot | race_id rac_32308175432 | Howden Long Walk Hurdle Race (Grade 1) (GBB Race)
Hurdle | Class 1 | 3m0f102y | going Good | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Soldier Reeves (hrs_50188446) | 5yo G | 161lb | OR 152 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/87) | headgear t | last run 22 days | form 2342-1 | MARKET 29.6% | 09:00 median 3.00 | Matchbook 3.30 | CHECK (skip line 2.85)
    comment: Soldier Reeves arrives a last-time-out winner, with a second two starts back and a run of solid finishes, fresh enough after 22 days and he has run over today's trip. The one concern is 161 lb, a hefty burden to carry.
    DATA: model 17.3% | style Held up (led 8% of runs) | runs in data 4 | last 3: 11 Mar Cheltenham Hurdle 21f Good 4/21; 11 Apr Aintree Hurdle 20f Good To Soft 2/12; 27 Nov Newbury Hurdle 24.5f Good To Soft 1/8 fig 153
    DATA for: Trainer 21% wins (18/87), last 14 days; Last-run finishing speed +7.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Feet of A Dancer (hrs_33975284) | 7yo M | 154lb | OR 149 | draw 0 | jockey Sean O'Keeffe | trainer Paul Nolan (14d 2/21) | headgear - | last run 35 days | form 1213-1 | MARKET 19.0% | 09:00 median 4.50 | Matchbook 5.40
    DATA: model 12.3% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 24 Jan Doncaster Hurdle 24.4f Soft 1/8; 12 Mar Cheltenham Hurdle 20.3f Good 3/7; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 1/7 fig 144
    DATA for: Last-run finishing speed +6.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 144, 7 lb below field average
- Impose Toi (hrs_32538835) | 8yo G | 161lb | OR 157 | draw 0 | jockey Harry Cobden | trainer Nicky Henderson (14d 5/19) | headgear - | last run 22 days | form 12PF-3 | MARKET 16.3% | 09:00 median 5.50 | Matchbook 5.90
    comment: The risk is a fell and a pulled up in the two runs before that, and he carries 161 lb.
    DATA: model 8.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 12 Mar Cheltenham Hurdle 24f Good PU/10; 11 Apr Aintree Hurdle 24.7f Good To Soft F/11; 27 Nov Newbury Hurdle 24.5f Good To Soft 3/8 fig 156
    DATA for: Best recent form figure 156, 5 lb above field average; Official rating 157, 5 lb above field average; Trainer 26% wins (5/19), last 14 days; Last-run finishing speed +5.4% vs that field (finished strongly)
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Honesty Policy (hrs_45855411) | 6yo G | 161lb | OR 155 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 5/43) | headgear t | last run 233 days | form /353P- | MARKET 11.6% | 09:00 median 8.00 | Matchbook 8.20
    comment: Honesty Policy has been thereabouts in defeat, with a third two starts back and another third four starts back, and he has run over today's trip and going before.
    DATA: model 12.3% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 12 Mar Cheltenham Hurdle 24f Good 5/10; 11 Apr Aintree Hurdle 24.7f Good To Soft 3/11; 30 Apr Punchestown Hurdle 23.5f Yielding PU/8
    DATA against: Returns from a 233-day break; Pulled up in 1 of its last 3 jumps runs
- Matty's Getaway (hrs_35430661) | 7yo G | 161lb | OR 149 | draw 0 | jockey Ciaran Gethings | trainer Kim Bailey & Mat Nicholls (14d 0/10) | headgear t | last run 28 days | form 12-111 | MARKET 9.3% | 09:00 median 9.50 | Matchbook 10.50
    DATA: model 19.3% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 9 May Haydock Hurdle 24.3f Good To Soft 1/15; 11 Oct Chepstow Hurdle 23.6f Good To Soft 1/10; 21 Nov Haydock Hurdle 24.5f Good 1/9 fig 145
    DATA for: Last-run finishing speed +5.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 145, 6 lb below field average; Trainer 0 wins from 10 runs, last 14 days
- Ma Shantou (hrs_38288460) | 7yo G | 161lb | OR 153 | draw 0 | jockey Ben Jones | trainer Emma Lavelle (14d 2/17) | headgear - | last run 22 days | form 0118-4 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 16.00
    comment: Ma Shantou won twice in his last five starts, a winner three starts back and four starts back, but he has since managed an eighth then a fourth last time out, 22 days ago. He has run over this trip and on this going, though 161 lb is a hefty burden for a midfield type.
    DATA: model 9.8% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 24 Jan Cheltenham Hurdle 24f Soft 1/6; 12 Mar Cheltenham Hurdle 24f Good 8/10; 27 Nov Newbury Hurdle 24.5f Good To Soft 4/8 fig 151
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further
- Strong Leader (hrs_30096829) | 9yo G | 161lb | OR 153 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 6/39) | headgear p | last run 22 days | form 26P-12 | MARKET 5.8% | 09:00 median 15.00 | Matchbook 17.50
    comment: Strong Leader arrives in cracking nick, second last time out and a winner two starts back, with a fresh 22-day gap and experience of today's trip and going.
    DATA: model 11.3% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 11 Apr Aintree Hurdle 24.7f Good To Soft PU/11; 31 Oct Wetherby Hurdle 24f Good 1/3 fig 154; 27 Nov Newbury Hurdle 24.5f Good To Soft 2/8 fig 155
    DATA for: Best recent form figure 155, 4 lb above field average; Last-run finishing speed +5.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Wade Out (hrs_35150304) | 7yo G | 161lb | OR 147 | draw 0 | jockey Gavin Sheehan | trainer Olly Murphy (14d 6/39) | headgear b | last run 22 days | form 1461-8 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 55.00
    comment: Two wins in his last five and experience of today's trip and going do offer some hope.
    DATA: model 9.1% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 10 Mar Cheltenham Chase 29.9f Good To Soft 6/17; 11 Apr Aintree Hurdle 24.7f Good To Soft 1/22; 27 Nov Newbury Hurdle 24.5f Good To Soft 8/8
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -15.9% vs that field (faded)

## 2:55 Ascot | race_id rac_32306852461 | Howden Silver Cup Handicap Steeple Chase (Premier Handicap) (GBB Race)
Chase | Class 1 | 2m7f185y | going Good | Turf | 13 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Viroflay, Bluey). A fair, even gallop is most likely.
- Bluey (hrs_34457402) | 7yo M | 152lb | OR 136 | draw 0 | jockey Harry Cobden | trainer Emma Lavelle (14d 2/17) | headgear - | last run 23 days | form 121-31 | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.40 | CHECK (skip line 5.22)
    comment: Bluey arrives in cracking form, a winner last time out and three wins in her last five, with a third and a second in between, and she has run over today's trip and going.
    DATA: model 11.3% | style Leader (led 63% of runs) | runs in data 5 | last 3: 14 Apr Market Rasen Chase 21.4f Good 1/7; 7 Nov Aintree Chase 20f Good To Soft 3/11 fig 137; 26 Nov Market Rasen Chase 24f Good To Soft 1/5 fig 136
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 137, 7 lb below field average; Official rating 136, 9 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Victtorino (hrs_27397825) | 8yo G | 161lb | OR 145 | draw 0 | jockey Jack Kennedy | trainer Venetia Williams (14d 3/20) | headgear - | last run 364 days | form P7/05- | MARKET 14.3% | 09:00 median 6.00 | Matchbook 6.60
    comment: A fifth last time out is encouraging, but the big risk is a 364-day absence under 161 lb.
    DATA: model 6.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 364-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- July Flower (hrs_34990970) | 7yo M | 158lb | OR 142 | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 3/29) | headgear - | last run 235 days | form 11354- | MARKET 11.8% | 09:00 median 7.50 | Matchbook 7.80
    comment: July Flower won twice in her last five starts, though that was four and five starts back, and she's since been a fifth, then a fourth last time out, and hasn't run for 235 days. She has run over today's trip and going, but a weight of 158 lb and that long absence temper the appeal.
    DATA: model 5.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 13 Mar Cheltenham Chase 20.6f Good To Soft 5/8; 28 Apr Punchestown Chase 25f Yielding 4/9
    DATA against: Returns from a 235-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Masaccio (hrs_16761871) | 9yo G | 163lb | OR 147 | draw 0 | jockey Tom Bellamy | trainer Alan King (14d 1/19) | headgear - | last run 44 days | form 3331/1 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 9.80
    DATA: model 7.1% | style Unknown | runs in data 1 | last 3: 5 Nov Newbury Hurdle 24.5f Good To Soft 1/16 fig 143
    DATA for: Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- First Confession (hrs_38203130) | 7yo G | 165lb | OR 149 | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 2/28) | headgear - | last run 21 days | form F10-11 | MARKET 9.2% | 09:00 median 8.00 | Matchbook 12.00
    comment: First Confession arrives in cracking nick, having won last time out and two starts back, with three wins in his last five, and he has run over today's trip and going.
    DATA: model 6.6% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 10 Mar Cheltenham Chase 29.9f Good To Soft 10/17; 11 Nov Bangor-on-Dee Chase 24f Good 1/5 fig 131; 28 Nov Newcastle Chase 24f Good 1/10 fig 144
    DATA for: Last-run finishing speed +5.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Viroflay (hrs_22782830) | 9yo G | 163lb | OR 147 | draw 0 | jockey Mr Lucas Murphy(7) | trainer Paul Nicholls (14d 2/21) | headgear - | last run 49 days | form 120-11 | MARKET 9.1% | 09:00 median 9.00 | Matchbook 11.00
    comment: Viroflay arrives on a hat-trick bid, having won last time out and two starts back, with three wins in his last five starts, and he has run over today's trip and going before.
    DATA: model 13.2% | style Leader (led 29% of runs) | runs in data 4 | last 3: 10 Apr Aintree Chase 21.1f Good To Soft 17/27; 13 May Newton Abbot Chase 25.8f Good 1/3; 31 Oct Ascot Chase 24f Good 1/10 fig 149
    DATA for: Best recent form figure 149, 5 lb above field average; Last-run finishing speed +4.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs
- Leave of Absence (hrs_27451928) | 9yo G | 152lb | OR 136 | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 1/18) | headgear tp (1st time) | last run 28 days | form 359-03 | MARKET 7.9% | 09:00 median 9.00 | Matchbook 14.00
    comment: Third last time out and a third five starts back show he can get involved, and he has run over today's trip and going, but he is yet to win in his last five and was only unplaced, ninth and fifth in between.
    DATA: model 5.2% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 11 Apr Aintree Chase 25f Good To Soft 9/13; 6 Nov Aintree Chase 25f Good To Soft 10/12 fig 134; 21 Nov Haydock Chase 21.5f Good 3/3
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Best recent form figure 134, 10 lb below field average; Official rating 136, 9 lb below field average; Last-run finishing speed -5.0% vs that field (faded); Race comments mention jumping mistakes in 4 of its last 5 runs
- Blow Your Wad (hrs_28489034) | 8yo G | 167lb | OR 151 | draw 0 | jockey Freddie Mitchell(3) | trainer Jamie Moore & Josh Moore (14d 3/22) | headgear tp | last run 28 days | form 2412-1 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.50
    comment: Won last time out and a winner three starts back too, with a second in between, so this gelding arrives in cracking form after 28 days off, and he has run over today's trip and going before. The main risk is the 167 lb burden.
    DATA: model 17.4% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 2 Apr Chepstow Chase 19.4f Good To Soft 1/6; 25 Apr Sandown Chase 22.7f Good 2/5; 21 Nov Ascot Chase 21f Good To Firm 1/3 fig 150
    DATA for: Best recent form figure 150, 6 lb above field average; Official rating 151, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Resplendent Grey (hrs_33110455) | 8yo G | 168lb | OR 152 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 6/39) | headgear v (1st time) | last run 34 days | form 0205-2 | MARKET 5.6% | 09:00 median 15.00 | Matchbook 17.50
    comment: The one concern is that he's winless in his last five starts.
    DATA: model 7.7% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 10 Mar Cheltenham Chase 25f Good To Soft 15/22; 25 Apr Sandown Chase 28.7f Good 5/11; 15 Nov Cheltenham Chase 27.5f Good 2/8 fig 152
    DATA for: Best recent form figure 152, 8 lb above field average; Official rating 152, 7 lb above field average; First-time headgear
    DATA against: Carries 7 lb more than average
- Bad (hrs_32638312) | 7yo G | 158lb | OR 142 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 5/19) | headgear - | wind surgery | last run 252 days | form 54238- | MARKET 4.6% | 09:00 median 19.00 | Matchbook 21.00
    comment: Winless in his last five and beaten into eighth last time, Bad returns after 252 days off, which is hard to overlook, though a third and a second two and three starts back show he can run well.
    DATA: model 7.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 17 Jan Ascot Chase 21.1f Soft 2/9; 21 Feb Kempton Chase 20.5f Good To Soft 3/9; 11 Apr Aintree Chase 25f Good To Soft 8/13
    DATA for: Trainer 26% wins (5/19), last 14 days; Good recent finishing positions
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Returns from a 252-day break
- The Doyen Chief (hrs_33080705) | 9yo G | 155lb | OR 139 | draw 0 | jockey James Bowen | trainer Nick Scholfield (14d 1/7) | headgear - | last run 21 days | form 29P-2U | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    comment: Without a win in his last five and coming off an unseated last time out, The Doyen Chief is hard to fancy, with a pulled up and a ninth also in the book. A second two starts back and experience of today's trip and going help, though 155 lb is a big ask.
    DATA: model 4.7% | style Held up (led 4% of runs) | runs in data 6 | last 3: 2 May Punchestown Chase 24.5f Yielding PU/21; 25 Oct Market Rasen Chase 27.5f Good To Soft 2/4 fig 138; 28 Nov Newbury Chase 26f Good UR/16
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 138, 6 lb below field average; Official rating 139, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Master Chewy (hrs_27428681) | 9yo G | 165lb | OR 149 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 5/18) | headgear - | last run 28 days | form 256-43 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 50.00
    DATA: model 4.7% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 12 Mar Cheltenham Chase 20.6f Good 6/7; 6 Nov Aintree Chase 25f Good To Soft 4/12 fig 150; 21 Nov Ascot Chase 21f Good To Firm 3/3 fig 143
    DATA for: Best recent form figure 150, 6 lb above field average; Trainer 28% wins (5/18), last 14 days
    DATA against: Last-run finishing speed -2.2% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 5 runs
- Le Patron (hrs_30864673) | 8yo G | 160lb | OR 144 | draw 0 | jockey David Noonan | trainer Jamie Moore & Josh Moore (14d 3/22) | headgear p | wind surgery | last run 22 days | form 105P/4 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 190.00
    comment: Le Patron arrives fresh enough after 22 days, having finished fourth last time out and has run on today's going before, but he pulled up two starts back and his only win in the last five came five starts back.
    DATA: model 3.1% | style Unknown | runs in data 1 | last 3: 27 Nov Newbury Chase 20f Good 4/5
    DATA against: Last-run finishing speed -2.3% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 3:30 Ascot | race_id rac_32306854398 | Festive Handicap Hurdle Race (Premier Handicap) (GBB Race)
Hurdle | Class 1 | 1m7f157y | going Good | Turf | 14 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Pioneer Pete (hrs_51186828) | 6yo G | 168lb | OR 143 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 1/33) | headgear - | last run 34 days | form 2-1111 | MARKET 17.6% | 09:00 median 4.50 | Matchbook 5.60 | CHECK (skip line 4.27)
    comment: The concern is a stable out of form at 1/33 over the last 14 days, plus 168 lb and a 34-day break.
    DATA: model 16.2% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 5 Sep Stratford Hurdle 16.3f Good 1/6; 9 Oct Chepstow Hurdle 16.1f Good To Soft 1/17; 15 Nov Cheltenham Hurdle 16.5f Good 1/17 fig 139
    DATA for: Best recent form figure 139, 10 lb above field average; Official rating 143, 13 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 13 lb more than average; Course: prominent racers have won 0.7× their fair share at 16f here
- Khrisma (hrs_39678807) | 6yo M | 153lb | OR 128 | draw 0 | jockey Harry Cobden | trainer Nicky Henderson (14d 5/19) | headgear - | last run 235 days | form 121P4- | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.00
    comment: Khrisma won three starts back and five starts back, but she was pulled up two starts back, was only fourth last time out, and returns after 235 days off.
    DATA: model 8.0% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 17 Feb Market Rasen Hurdle 16.6f Soft 1/9; 21 Mar Kelso Hurdle 16.2f Good To Soft PU/15; 28 Apr Punchestown Hurdle 16.6f Yielding 4/21
    DATA for: Trainer 26% wins (5/19), last 14 days; Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 235-day break; Pulled up in 1 of its last 3 jumps runs; Course: prominent racers have won 0.7× their fair share at 16f here
- All In You (hrs_39020905) | 6yo G | 157lb | OR 132 | draw 0 | jockey James Bowen | trainer Warren Greatrex (14d 3/17) | headgear h | last run 43 days | form 21P4-1 | MARKET 11.2% | 09:00 median 7.00 | Matchbook 8.80
    comment: All In You won last time out and has two wins in his last five starts, with a fourth two starts back, and he has run over today's trip and going before.
    DATA: model 8.8% | style Held up (led 3% of runs) | runs in data 7 | last 3: 13 Sep Doncaster Flat 14.5f Good 4/8; 10 Oct York Flat 13.9f Good To Soft 5/12; 6 Nov Aintree Hurdle 17f Good To Soft 1/7 fig 131
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Pulled up in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Trustintimes (hrs_46265534) | 5yo G | 157lb | OR 132 | draw 0 | jockey Bryan Carver | trainer Harry Fry (14d 2/8) | headgear - | last run 25 days | form 1120-1 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 9.60
    DATA: model 9.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 14 Oct Nottingham Flat 8.3f Good To Soft 4/14; 31 Oct Ascot Hurdle 15.5f Good To Firm 1/16 fig 134; 24 Nov Lingfield (AW) Flat 12f Standard 3/7 fig 71
    DATA for: Best recent form figure 134, 5 lb above field average; Trainer 25% wins (2/8), last 14 days; Has won at this trip or further; Good recent finishing positions; Course: midfield runners have won 1.4× their fair share at 16f here
- Maestro Conti (hrs_58715111) | 4yo G | 168lb | OR 143 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/87) | headgear - | last run 254 days | form 11125- | MARKET 9.1% | 09:00 median 8.50 | Matchbook 11.00
    comment: The big risk is a 254-day absence, with a fifth last time out and 168 lb to carry.
    DATA: model 9.5% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 24 Jan Cheltenham Hurdle 16.8f Soft 1/10; 13 Mar Cheltenham Hurdle 16.8f Good To Soft 2/20; 9 Apr Aintree Hurdle 16.9f Good To Soft 5/10
    DATA for: Official rating 143, 13 lb above field average; Trainer 21% wins (18/87), last 14 days; Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Course: midfield runners have won 1.4× their fair share at 16f here
    DATA against: Carries 13 lb more than average; Returns from a 254-day break
- Tennessee Tango (hrs_46449781) | 6yo G | 151lb | OR 126 | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 2/28) | headgear t | last run 34 days | form 1P6-32 | MARKET 7.6% | 09:00 median 10.00 | Matchbook 13.50
    DATA: model 4.1% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 6 Apr Plumpton Hurdle 20.5f Good 6/12; 9 Oct Chepstow Hurdle 16.1f Good To Soft 3/17; 15 Nov Cheltenham Hurdle 16.5f Good 2/17 fig 124
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 124, 5 lb below field average; Pulled up in 1 of its last 5 jumps runs; Course: prominent racers have won 0.7× their fair share at 16f here
- Cosmic Connection (hrs_50666847) | 5yo G | 161lb | OR 136 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 5/23) | headgear - | last run 28 days | form 211-93 | MARKET 7.1% | 09:00 median 12.00 | Matchbook 13.00
    comment: Cosmic Connection brings strong recent form, with back-to-back wins three and four starts back and a third last time out, and he has run over today's trip and going before. Carrying 161 lb is the main risk, though a ninth two starts back shows he can have an off day.
    DATA: model 8.2% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 25 Apr Sandown Hurdle 16f Good 1/15; 9 Oct Chepstow Hurdle 19.5f Good To Soft 9/11; 21 Nov Haydock Hurdle 15.5f Good 3/8 fig 135
    DATA for: Best recent form figure 135, 6 lb above field average; Official rating 136, 6 lb above field average; Trainer 22% wins (5/23), last 14 days; Has won at this trip or further; Good recent finishing positions; Course: midfield runners have won 1.4× their fair share at 16f here
    DATA against: Carries 6 lb more than average
- Mr McLoughlan (hrs_50433229) | 6yo G | 153lb | OR 128 | draw 0 | jockey Gavin Sheehan | trainer Adrian Keatley (14d 1/2) | headgear h | last run 20 days | form 36-611 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 14.00
    DATA: model 5.6% | style Held up (led 5% of runs) | runs in data 7 | last 3: 9 May Haydock Hurdle 15.7f Good To Soft 6/16; 2 Oct Hexham Hurdle 16.2f Good 1/7; 29 Nov Carlisle Hurdle 17f Good To Soft 1/3 fig 125
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Mister Ursus (hrs_46667628) | 5yo G | 152lb | OR 127 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 6/39) | headgear - | last run 34 days | form 211-35 | MARKET 6.6% | 09:00 median 11.00 | Matchbook 16.00
    comment: Won twice in his last five, taking victories three and four starts back, but he was only fifth last time out, 34 days ago, and he carries 152 lb.
    DATA: model 6.0% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 23 Apr Perth Hurdle 16.2f Good 1/12; 17 Oct Newton Abbot Hurdle 17f Good 3/7 fig 127; 15 Nov Cheltenham Hurdle 16.5f Good 5/17 fig 122
    DATA for: Has won at this trip or further; Good recent finishing positions; Course: midfield runners have won 1.4× their fair share at 16f here
- Morning Mayhem (hrs_52741941) | 5yo G | 153lb | OR 128 | draw 0 | jockey Kielan Woods | trainer Nick Scholfield (14d 1/7) | headgear p | last run 34 days | form 122673 | MARKET 4.1% | 09:00 median 19.00 | Matchbook 24.00
    comment: Third last time out and a winner six starts back, Morning Mayhem has run over today's trip and going, but he's managed just one win in his last six starts and a seventh two starts back shows his inconsistency.
    DATA: model 4.7% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 23 Oct Cheltenham Hurdle 20f Good To Soft 6/11 fig 128; 31 Oct Ascot Hurdle 15.5f Good To Firm 7/16 fig 130; 15 Nov Cheltenham Hurdle 16.5f Good 3/17 fig 124
    DATA for: Has won at this trip or further; Course: midfield runners have won 1.4× their fair share at 16f here
- Way of Stars (hrs_44450217) | 4yo G | 144lb | OR 119 | draw 0 | jockey Mr Lucas Murphy(7) | trainer David Pipe (14d 1/14) | headgear t | last run 14 days | form 10-234 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 27.00
    comment: Way of Stars has been creeping the wrong way, finishing a fourth last time out, a third two starts back and a second three starts back, and he's only fresh enough after 14 days.
    DATA: model 3.6% | style Held up (led 3% of runs) | runs in data 6 | last 3: 10 Oct Chepstow Hurdle 16.1f Good To Soft 2/12; 13 Nov Cheltenham Hurdle 16.5f Good 3/16 fig 118; 5 Dec Aintree Hurdle 17f Good 4/8 fig 118
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 11 lb less than average
    DATA against: Best recent form figure 118, 11 lb below field average; Official rating 119, 11 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Moveit Like Minnie (hrs_25040652) | 9yo G | 150lb | OR 125 | draw 0 | jockey Amber Jackson-Fennell(7) | trainer Nigel & Willy Twiston-Davies (14d 5/18) | headgear tv | last run 29 days | form 19-231 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 30.00
    DATA: model 8.6% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 2 Oct Hexham Hurdle 16.2f Good 2/7; 31 Oct Ascot Hurdle 15.5f Good To Firm 3/16 fig 125; 20 Nov Ascot Hurdle 15.5f Good 1/8 fig 131
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Trainer 28% wins (5/18), last 14 days; Last-run finishing speed +4.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 9, older than most of this field; Course: prominent racers have won 0.7× their fair share at 16f here
- Turenne (hrs_50556506) | 4yo G | 142lb | OR 117 | draw 0 | jockey David Noonan | trainer David Pipe (14d 1/14) | headgear ht | wind surgery | last run 287 days | form 52F34- | MARKET 1.0% | 09:00 median 71.00 | Matchbook 130.00
    comment: Turenne is hard to fancy after 287 days off, and he is yet to win in his last five starts, though a fourth last time out and a third two starts back show some ability.
    DATA: model 4.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 30 Jan Ffos Las Hurdle 15.8f Heavy 3/8; 7 Mar Sandown Hurdle 16f Soft 4/6
    DATA for: Carries 13 lb less than average; Course: midfield runners have won 1.4× their fair share at 16f here
    DATA against: Official rating 117, 13 lb below field average; Returns from a 287-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Give It To Me Oj (hrs_41305131) | 5yo G | 157lb | OR 132 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 3/22) | headgear - | last run 14 days | form 560-69 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 130.00
    DATA: model 3.0% | style Midfield (led 8% of runs) | runs in data 5 | last 3: 6 Jun Epsom Downs Flat 12f Soft 6/13; 21 Nov Haydock Hurdle 19f Good 6/6 fig 121; 5 Dec Sandown Hurdle 16f Soft 9/11
    DATA for: Course: midfield runners have won 1.4× their fair share at 16f here
    DATA against: Best recent form figure 121, 8 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Last-run finishing speed -5.7% vs that field (faded); Poor recent finishing positions
