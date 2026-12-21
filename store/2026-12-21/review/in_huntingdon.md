# Card review packet: Huntingdon, 2026-12-21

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


## 12:20 Huntingdon | race_id rac_32308192865 | Celebrating George Alder's 90th Birthday Novices' Handicap Steeple Chase
Chase | Class 5 | 2m0f104y | going Good | Turf | 8 runners | rating band 0-100 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Lheur de Gloire (hrs_58412165) | 5yo G | 166lb | OR 98 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 4/23) | headgear t | last run 26 days | form 6-4145 | MARKET 27.9% | 09:00 median 3.17 | Matchbook 3.40 | CHECK (skip line 3.01)
    comment: Lheur de Gloire has a win three starts back and a fourth two runs ago, and he's fresh enough after 26 days, having run over today's trip and going before. The main risk is that he's been beaten in his last two, including a fifth last time, while carrying 166 lb.
    DATA: model 25.6% | style Held up (led 3% of runs) | runs in data 6 | last 3: 28 May Market Rasen Chase 17.2f Good 1/5; 16 Jun Stratford Chase 17f Good 4/7; 25 Nov Hereford Chase 16f Good 5/6 fig 85
    DATA for: Best recent form figure 85, 6 lb above field average; Official rating 98, 12 lb above field average; Has won at this trip or further
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -4.4% vs that field (faded); Carries 11 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Poncho (hrs_30207716) | 8yo G | 168lb | OR 100 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 3/28) | headgear p | last run 25 days | form /1F-72 | MARKET 24.0% | 09:00 median 3.50 | Matchbook 4.10
    comment: Poncho showed he's back on track with a second last time out, and at 25 days since that run he should be fresh and fit.
    DATA: model 18.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 11 Oct Goodwood Flat 16f Good To Soft 10/12; 3 Nov Lingfield Chase 16f Good 7/8 fig 87; 26 Nov Lingfield Chase 20f Good 2/6 fig 98
    DATA for: Best recent form figure 98, 19 lb above field average; Official rating 100, 14 lb above field average
    DATA against: Carries 13 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs; Fell or unseated in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Leech (hrs_38580598) | 7yo G | 147lb | OR 79 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 0/31) | headgear p | last run 12 days | form 36-472 | MARKET 14.3% | 09:00 median 6.00 | Matchbook 6.80
    comment: Leech finished second last time out only 12 days ago and has run over today's trip and going, though he is yet to win in his last five starts. A trainer without a winner in 31 runs lately and 147 lb temper the appeal.
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 17 Oct Newton Abbot Chase 16.5f Good 4/5 fig 78; 18 Nov Ffos Las Chase 19.5f Good To Soft 7/9 fig 69; 9 Dec Hexham Chase 15.5f Good 2/10 fig 78
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Carries 8 lb less than average
    DATA against: Official rating 79, 8 lb below field average; Trainer 0 wins from 31 runs, last 14 days
- Blackijo Dagrostis (hrs_39296446) | 7yo G | 142lb | OR 73 | draw 0 | jockey Sean Bowen | trainer Matt Sheppard (14d 0/3) | headgear tp | last run 41 days | form 43-6P3 | MARKET 13.5% | 09:00 median 6.50 | Matchbook 7.20
    comment: That said, he was third last time out, has run over today's trip and going, and gets 142 lb off a mark of 73.
    DATA: model 14.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 25 Sep Worcester Chase 16.5f Good 6/9; 17 Oct Stratford Chase 17f Good PU/4; 10 Nov Huntingdon Chase 20f Good 3/6 fig 64
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 64, 15 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 73, 14 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Glance At Me (hrs_29091419) | 8yo M | 155lb | OR 87 | draw 0 | jockey Dillon Butler(10) | trainer Andrew Martin (14d 0/2) | headgear t | last run 4 days | form /99P13 | MARKET 8.8% | 09:00 median 9.00 | Matchbook 12.00
    comment: Glance At Me bounces back from a pulled up with a win two starts back and a third last time out, and she has run over today's trip and going, but a quick four-day turnaround and 155 lb are concerns.
    DATA: model 14.7% | style Held up (led 3% of runs) | runs in data 5 | last 3: 8 Oct Market Rasen Chase 19.2f Good PU/6; 17 Oct Stratford Chase 17f Good 1/4 fig 81; 17 Dec Exeter Chase 17.5f Good 3/3
    DATA for: Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Last-run finishing speed -6.9% vs that field (faded); Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Military Saint (hrs_52055521) | 6yo G | 150lb | OR 82 | draw 0 | jockey Tom Bellamy | trainer David Dennis (14d 0/2) | headgear p (1st time) | last run 16 days | form 1-P675 | MARKET 8.1% | 09:00 median 11.00 | Matchbook 11.50
    comment: Military Saint is hard to fancy, having finished fifth last time out, then a seventh, a sixth and pulled up, with his only win five starts back. He has run on today's going and is fresh enough after 16 days, but 150 lb off an official 82 looks a lot to ask.
    DATA: model 6.3% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 22 Jul Worcester Hurdle 16f Good 6/9; 21 Nov Huntingdon Hurdle 16f Good 7/13; 5 Dec Wetherby Chase 19.5f Good 5/6 fig 66
    DATA for: First-time headgear
    DATA against: Best recent form figure 66, 13 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 4 jumps runs
- Lovis de Sceaux (hrs_50401736) | 5yo G | 150lb | OR 82 | draw 0 | jockey James Best | trainer Sarah-Jayne Davies (14d 0/5) | headgear - | last run 343 days | form 6U589- | MARKET 1.9% | 09:00 median 41.00 | Matchbook 60.00
    comment: The risk is a 343-day layoff and a ninth last time out.
    DATA: model 2.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 12 Jan Hereford Hurdle 16.2f Soft 9/12
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Returns from a 343-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Aristobulus (hrs_24064474) | 7yo G | 159lb | OR 91 | draw 0 | jockey Lee Edwards | trainer Sarah-Jayne Davies (14d 0/5) | headgear - | last run 1091 days | form 3F412/ | MARKET 1.4% | 09:00 median 51.00 | Matchbook 90.00
    comment: The main risk is a 1091-day absence, with 159 lb to carry too.
    DATA: model 10.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 1091-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 12:50 Huntingdon | race_id rac_32308194802 | CopyBet Support Safer Gambling Mares' Novices' Hurdle Race (Herring Queen Mares' Novices' Hurdle Series Qualifier) (GBB Race)
Hurdle | Class 4 | 1m7f171y | going Good | Turf | 14 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Pure Ocean, Rose of Knocknamoe). A fair, even gallop is most likely.
- Belladaball (hrs_59645544) | 5yo M | 163lb | OR 123 | draw 0 | jockey Harry Cobden | trainer Gavin Cromwell (14d 0/36) | headgear t | last run 78 days | form 0-4F15 | MARKET 24.8% | 09:00 median 3.25 | Matchbook 3.70 | CHECK (skip line 3.09)
    DATA: model 19.4% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 3 Aug Cork Hurdle 17f Good F/18; 19 Aug Sligo Hurdle 17.7f Good 1/9; 4 Oct Killarney Hurdle 17f Good To Yielding 5/7
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 36 runs, last 14 days; Fell or unseated in 1 of its last 4 jumps runs
- Glory Be To Sea (hrs_17397294971) | 6yo M | 156lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 7/43) | headgear - | last run 793 days | form P1/ | MARKET 13.3% | 09:00 median 6.00 | Matchbook 7.00
    DATA: model 5.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 793-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Bella Decree (hrs_62169884) | 4yo F | 156lb | OR - | draw 0 | jockey Ben Jones | trainer Emma Lavelle (14d 3/18) | headgear - | last run 44 days | form 8-5 | MARKET 12.5% | 09:00 median 6.50 | Matchbook 7.40
    DATA: model 6.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Mar Newbury NH Flat 16.3f Good To Soft 8/20; 7 Nov Uttoxeter NH Flat 16f Good 5/14 fig 109
    DATA for: Best recent form figure 109, 14 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Pure Ocean (hrs_58843960) | 5yo M | 156lb | OR - | draw 0 | jockey Harry Bannister | trainer Richard Bandey (14d 1/6) | headgear - | last run 22 days | form 522-6 | MARKET 10.4% | 09:00 median 8.00 | Matchbook 8.60
    DATA: model 11.2% | style Leader (led 38% of runs) | runs in data 3 | last 3: 27 Jan Newcastle NH Flat 16.3f Soft 2/8; 18 Mar Huntingdon Hurdle 19.6f Good 2/6; 29 Nov Ffos Las Hurdle 16f Good To Soft 6/15 fig 86
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 86, 8 lb below field average
- Silent Temptation (hrs_60787720) | 5yo M | 156lb | OR - | draw 0 | jockey Tom Bellamy | trainer Alan King (14d 1/21) | headgear - | last run 228 days | form 312-4 | MARKET 9.9% | 09:00 median 8.00 | Matchbook 9.40
    DATA: model 10.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 7 May Wexford NH Flat 17f Good To Yielding 4/10
    DATA against: Returns from a 228-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Moyanna (hrs_62326411) | 5yo M | 156lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Tom George (14d 0/5) | headgear - | last run 50 days | form 3-32 | MARKET 8.8% | 09:00 median 9.00 | Matchbook 11.00
    DATA: model 11.2% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 7 Mar Hereford NH Flat 16.2f Good 3/14; 7 Oct Sedgefield NH Flat 16.8f Good 3/7; 1 Nov Huntingdon Hurdle 19.5f Good 2/4 fig 97
    DATA for: Good recent finishing positions
- Crystalate (hrs_60722529) | 4yo F | 156lb | OR - | draw 0 | jockey Robert Dunne | trainer Olly Murphy (14d 7/43) | headgear - | last run 11 days | form 4-2235 | MARKET 6.7% | 09:00 median 11.00 | Matchbook 15.00
    DATA: model 5.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 7 Oct Worcester NH Flat 16f Good 2/10; 13 Nov Southwell Hurdle 16f Good 3/7 fig 100; 10 Dec Warwick Hurdle 16f Good To Soft 5/16 fig 98
    DATA for: Best recent form figure 100, 6 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions
- Rock N Roll Pinkie (hrs_34295758) | 6yo M | 156lb | OR - | draw 0 | jockey William Shanahan(5) | trainer Ivan Furtado (14d 2/21) | headgear - | last run 54 days | form /- | MARKET 3.9% | 09:00 median 21.00 | Matchbook 28.00
    DATA: model 7.6% | style Held up (led 3% of runs) | runs in data 9 | last 3: 6 Sep York Flat 16.3f Good To Soft 5/12; 14 Oct Nottingham Flat 16f Good To Soft 6/10 fig 69; 28 Oct Nottingham Flat 14f Soft 8/13 fig 65
    DATA against: First run over hurdles in our data
- Crystal Glade (hrs_63618695) | 4yo F | 156lb | OR - | draw 0 | jockey Paul O'Brien | trainer Pam Sly (14d 4/4) | headgear - | last run 25 days | form 4-56 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 26.00
    DATA: model 8.1% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 14 Apr Market Rasen NH Flat 16.6f Good 4/8; 11 May Southwell NH Flat 15.8f Good 5/10; 26 Nov Market Rasen NH Flat 16.5f Good To Soft 6/9 fig 102
    DATA for: Best recent form figure 102, 8 lb above field average
    DATA against: First run over hurdles in our data
- Rue de Lota (hrs_49939169) | 6yo M | 156lb | OR - | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 15/82) | headgear - | last run 242 days | form 8/5- | MARKET 2.6% | 09:00 median 21.00 | Matchbook 70.00
    DATA: model 2.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 23 Apr Warwick NH Flat 16f Good 5/8
    DATA against: Returns from a 242-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Atlantic Blue (hrs_61455723) | 5yo M | 156lb | OR - | draw 0 | jockey David Bass | trainer Henry Daly (14d 0/8) | headgear - | last run 26 days | form 74-5 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 130.00
    DATA: model 2.7% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 7 Feb Warwick NH Flat 16f Heavy 7/8; 16 Mar Ffos Las NH Flat 15.8f Soft 4/5; 25 Nov Wetherby Hurdle 16f Good 5/8 fig 90
    DATA against: Best recent form figure 90, 4 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Sightforsoreeyes (hrs_17395221487) | 5yo M | 156lb | OR - | draw 0 | jockey Beau Morgan(5) | trainer Tom George (14d 0/5) | headgear - | last run 11 days | form 0 | MARKET 0.9% | 09:00 median 101.00 | Matchbook 130.00
    DATA: model 2.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 10 Dec Warwick Hurdle 16f Good To Soft 14/16
    DATA against: Last-run finishing speed -4.9% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Eliza Williams (hrs_17395623042) | 4yo F | 156lb | OR - | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 1/8) | headgear - | last run 32 days | form 0 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 270.00
    DATA: model 3.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 19 Nov Warwick NH Flat 16f Soft 11/16 fig 92
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Rose of Knocknamoe (hrs_52897040) | 6yo M | 156lb | OR - | draw 0 | jockey Fern O'Brien(5) | trainer Fergal O'Brien (14d 4/24) | headgear - | last run 11 days | form 67-F70 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 270.00
    DATA: model 3.2% | style Leader (led 72% of runs) | runs in data 5 | last 3: 21 Oct Worcester Hurdle 16f Good To Soft F/9; 10 Nov Huntingdon Hurdle 16f Good 7/7 fig 80; 10 Dec Warwick Hurdle 16f Good To Soft 13/17
    DATA against: Best recent form figure 80, 14 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 3 jumps runs

## 1:20 Huntingdon | race_id rac_32308196739 | CopyBet Pay First Past The Post EBF Fillies' Junior 'National Hunt' Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f171y | going Good | Turf | 6 runners | rating band - | age 3yo
DATA pace: Even - Two likely leaders (Annies Pass, Leslie's Pride). A fair, even gallop is most likely.
- Annies Pass (hrs_17393313840) | 3yo F | 152lb | OR - | draw 0 | jockey Sean Bowen | trainer Charlie Longsdon (14d 4/14) | headgear - | last run 30 days | form 22 | MARKET 59.4% | 09:00 median 1.53 | Matchbook 1.59
    comment: Annies Pass has been second in both recent starts, last time out and again two runs back, and she returns after 30 days with experience of today's trip and going.
    DATA: model 42.7% | style Leader (led 57% of runs) | runs in data 2 | last 3: 17 Oct Market Rasen NH Flat 16.5f Good 2/6 fig 121; 21 Nov Huntingdon NH Flat 16f Good 2/12 fig 96
    DATA for: Best recent form figure 121, 41 lb above field average; Trainer 29% wins (4/14), last 14 days; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Leslie's Pride (hrs_17395613655) | 3yo F | 152lb | OR - | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 5/20) | headgear - | last run 32 days | form 3 | MARKET 19.5% | 09:00 median 4.50 | Matchbook 5.00
    comment: The main risk is that 152 lb is a hefty burden and she is yet to win in her recent form.
    DATA: model 10.9% | style Leader (led 57% of runs) | runs in data 1 | last 3: 19 Nov Warwick Hurdle 16f Soft 3/4 fig 59
    DATA for: Trainer 25% wins (5/20), last 14 days
    DATA against: Best recent form figure 59, 21 lb below field average; Last-run finishing speed -2.4% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Destinee's Child (hrs_17397297057) | 3yo F | 152lb | OR - | draw 0 | jockey Ned Fox(3) | trainer Clive Boultbee-Brooks (14d 1/7) | headgear - | last run - days | form - | MARKET 10.5% | 09:00 median 8.50 | Matchbook 9.40
    comment: Destinee's Child is a debutant with no recorded form, so she is unexposed and open to improvement. She carries 152 lb on her first outing, and there is nothing yet to judge her on.
    DATA: model 16.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Saq of Gold (hrs_17395615741) | 3yo F | 152lb | OR - | draw 0 | jockey Tom Bellamy | trainer James Owen (14d 7/44) | headgear - | last run 32 days | form 4 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 18.00
    comment: The one concern is 152 lb, a hefty burden for a filly yet to win in recent form.
    DATA: model 8.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 19 Nov Warwick Hurdle 16f Soft 4/4 fig 51
    DATA against: Best recent form figure 51, 29 lb below field average; Last-run finishing speed -2.5% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Miss Moffett (hrs_17393415011) | 3yo F | 152lb | OR - | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 15/82) | headgear - | last run 50 days | form 6P | MARKET 3.1% | 09:00 median 23.00 | Matchbook 50.00
    comment: Lightly raced and unexposed, Miss Moffett pulled up last time out and was a sixth two starts back, so she is yet to win in her recent form. She returns after 50 days off, carrying 152 lb, with scope for improvement.
    DATA: model 10.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 7 Oct Worcester Hurdle 16f Good 6/8; 1 Nov Worcester Hurdle 16f Good To Soft PU/5
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Poppy's Mist (hrs_17394610289) | 3yo F | 152lb | OR - | draw 0 | jockey Lorcan Murtagh | trainer Mitchell Hunt & Tim Vaughan (14d 0/7) | headgear - | last run 11 days | form 7U2 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 140.00
    comment: The main risk is a hefty 152 lb, plus she is yet to win in her last three starts.
    DATA: model 11.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 11 Nov Warwick NH Flat 16f Good 7/7 fig 90; 3 Dec Wincanton Hurdle 15f Good To Firm UR/6; 10 Dec Taunton Hurdle 16.5f Good To Firm 2/4 fig 69
    DATA for: Best recent form figure 90, 10 lb above field average
    DATA against: Fell or unseated in 1 of its last 2 jumps runs

## 1:50 Huntingdon | race_id rac_32308198676 | CopyBet Supporting UK Horse Racing Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m7f129y | going Good | Turf | 7 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Kalhandrion is the only habitual front-runner and may be allowed an easy lead.
- Kalhandrion (hrs_40766698) | 6yo G | 167lb | OR 109 | draw 0 | jockey Charlie Price | trainer Richard Hobson (14d 1/3) | headgear t | last run 37 days | form 2U13-5 | MARKET 20.7% | 09:00 median 4.45 | Matchbook 4.50 | CHECK (skip line 4.23)
    comment: The main risk is a fifth last time out and 37 days off, carrying 167 lb.
    DATA: model 17.7% | style Leader (led 54% of runs) | runs in data 5 | last 3: 20 Feb Exeter Chase 24.2f Heavy 1/4; 17 Mar Wetherby Chase 24.2f Good To Soft 3/4; 14 Nov Uttoxeter Chase 24f Good 5/7 fig 107
    DATA for: Best recent form figure 107, 6 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Rip Wheeler (hrs_39431371) | 6yo G | 167lb | OR 109 | draw 0 | jockey Robert Dunne | trainer Jamie Moore & Josh Moore (14d 3/28) | headgear p | last run 25 days | form 241-23 | MARKET 17.2% | 09:00 median 5.00 | Matchbook 5.70
    comment: Rip Wheeler arrives in cracking recent form, third last time out, a second two starts back and a winner three starts back, and he has run on today's going.
    DATA: model 11.9% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 8 Apr Fontwell Chase 21.6f Good To Soft 1/4; 16 Nov Plumpton Hurdle 20.5f Good To Soft 2/12 fig 101; 26 Nov Lingfield Hurdle 19.5f Good 3/7 fig 100
    DATA for: Good recent finishing positions
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs
- Law of Supply (hrs_28824775) | 8yo G | 169lb | OR 111 | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 0/9) | headgear ht | last run 26 days | form F2-222 | MARKET 14.4% | 09:00 median 5.75 | Matchbook 7.20
    comment: Yet to win in that spell, though 169 lb is a hefty burden.
    DATA: model 20.2% | style Held up (led 4% of runs) | runs in data 4 | last 3: 1 Oct Southwell Chase 24.3f Good 2/4; 2 Nov Southwell Chase 24.5f Good 2/8 fig 113; 25 Nov Hereford Chase 25f Good 2/5 fig 107
    DATA for: Best recent form figure 113, 12 lb above field average; Official rating 111, 5 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Carries 5 lb more than average
- Hot To Go (hrs_49578144) | 5yo G | 167lb | OR 109 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Nigel & Willy Twiston-Davies (14d 4/20) | headgear - | last run 335 days | form 2/815- | MARKET 13.9% | 09:00 median 6.00 | Matchbook 7.20
    comment: The big risk is a 335-day absence, plus a fifth last time out, so fitness is the question.
    DATA: model 8.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Jan Leicester Hurdle 20.5f Heavy 5/8
    DATA for: Trainer 20% wins (4/20), last 14 days
    DATA against: Last-run finishing speed -2.9% vs that field (faded); Returns from a 335-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Petty Cash (hrs_23931264) | 9yo G | 165lb | OR 107 | draw 0 | jockey David Bass | trainer Henry Daly (14d 0/8) | headgear - | last run 42 days | form 263P-2 | MARKET 12.7% | 09:00 median 7.00 | Matchbook 7.60
    comment: The risk is a 42-day absence under 165 lb, plus a pulled up two starts back.
    DATA: model 14.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 18 Feb Ludlow Chase 23.8f Soft 3/7; 20 Mar Newbury Chase 22.4f Good To Soft PU/11; 9 Nov Stratford Chase 22.5f Good To Soft 2/8 fig 106
    DATA for: Best recent form figure 106, 5 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Midweek Voices (hrs_34961871) | 7yo G | 162lb | OR 104 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 7/43) | headgear - | last run 43 days | form 05P7-9 | MARKET 11.5% | 09:00 median 7.50 | Matchbook 8.60
    comment: Carrying 162 lb after 43 days off, he remains winless in his last five.
    DATA: model 12.7% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 22 Mar Limerick Chase 24.7f Soft To Heavy PU/7; 19 Apr Tramore Chase 21.6f Yielding 7/12; 8 Nov Ffos Las Hurdle 24f Soft 9/11
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Mixedwave (hrs_24228890) | 9yo G | 150lb | OR 92 | draw 0 | jockey Paul O'Brien | trainer Pam Sly (14d 4/4) | headgear - | last run 18 days | form 4233-4 | MARKET 9.6% | 09:00 median 9.00 | Matchbook 10.50
    comment: Mixedwave is consistent but winless in his last five, finishing fourth last time out, with a third two starts back and another third three starts back, so he keeps finding one or two too good.
    DATA: model 14.0% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 11 Mar Huntingdon Chase 23.6f Good 3/6; 27 Mar Wetherby Chase 24.2f Good 3/9; 3 Dec Market Rasen Chase 24f Good To Soft 4/11 fig 79
    DATA for: Good recent finishing positions; Carries 14 lb less than average
    DATA against: Best recent form figure 79, 22 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Official rating 92, 14 lb below field average

## 2:20 Huntingdon | race_id rac_32308200613 | CopyBet For Darts Profit Boosts Handicap Hurdle Race
Hurdle | Class 4 | 1m7f171y | going Good | Turf | 7 runners | rating band 0-120 | age 4yo
DATA pace: Lone leader - Provision is the only habitual front-runner and may be allowed an easy lead.
- Cotton Socks (hrs_58931166) | 4yo G | 150lb | OR 99 | draw 0 | jockey Tom Cannon | trainer Lucy Wadham (14d 0/7) | headgear p (1st time) | last run 23 days | form 31-642 | MARKET 27.2% | 09:00 median 3.25 | Matchbook 3.55 | CHECK (skip line 3.09)
    comment: Cotton Socks was second last time out after a fourth two starts back, and he has run over today's trip and going, with 23 days since his last run keeping him fresh.
    DATA: model 12.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 16 Oct Uttoxeter Hurdle 16f Good 6/10 fig 91; 9 Nov Stratford Hurdle 18.5f Good To Soft 4/7 fig 86; 28 Nov Doncaster Hurdle 16.5f Good To Soft 2/5 fig 99
    DATA for: Has won at this trip or further; Carries 10 lb less than average; First-time headgear
    DATA against: Best recent form figure 99, 4 lb below field average; Official rating 99, 10 lb below field average
- Cayman Dancer (hrs_50065575) | 4yo G | 168lb | OR 117 | draw 0 | jockey Freddie Mitchell(3) | trainer Jamie Moore & Josh Moore (14d 3/28) | headgear - | last run 17 days | form 6-41V4 | MARKET 18.1% | 09:00 median 4.50 | Matchbook 5.70
    DATA: model 13.3% | style Held up (led 4% of runs) | runs in data 6 | last 3: 19 Oct Plumpton Hurdle 16f Good 4/5 fig 104; 2 Nov Plumpton Hurdle 16f Good 1/6 fig 117; 4 Dec Sandown Hurdle 16f Soft 4/9 fig 117
    DATA for: Best recent form figure 117, 14 lb above field average; Official rating 117, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average
- Dark Tide Rising (hrs_17390790823) | 4yo G | 155lb | OR 104 | draw 0 | jockey Jonathan England | trainer Sam England (14d 3/13) | headgear - | last run 34 days | form 431230 | MARKET 16.8% | 09:00 median 5.00 | Matchbook 5.90
    comment: Dark Tide Rising followed a win four starts back with a second, then a third, before an unplaced run last time out, and he has run over today's trip and going before.
    DATA: model 21.4% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 2 Oct Hexham Hurdle 16.2f Good 2/6; 10 Oct Hexham Hurdle 16.2f Good 3/9; 17 Nov Carlisle Hurdle 17f Soft 10/16
    DATA for: Trainer 23% wins (3/13), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Official rating 104, 5 lb below field average
- Provision (hrs_55392876) | 4yo G | 164lb | OR 113 | draw 0 | jockey Isabelle Ryder(5) | trainer Barry Brennan (14d 1/8) | headgear - | last run 33 days | form -3313F | MARKET 16.3% | 09:00 median 5.50 | Matchbook 5.80
    comment: In his favour, he has run over today's trip and going, and was a third two starts back, with a win three starts back.
    DATA: model 14.2% | style Leader (led 54% of runs) | runs in data 8 | last 3: 8 Sep Bangor-on-Dee Hurdle 16.7f Good 3/8; 10 Oct Chepstow Hurdle 16.1f Good To Soft F/12; 18 Nov Kempton (AW) Flat 16f Standard / Slow 3/7 fig 62
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Sears Crossing (hrs_52087609) | 4yo G | 161lb | OR 110 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 7/43) | headgear - | last run 31 days | form 2-60 | MARKET 11.6% | 09:00 median 7.25 | Matchbook 8.60
    comment: His last run was unplaced, though, and 161 lb is a stiff burden to shoulder.
    DATA: model 6.6% | style Held up (led 4% of runs) | runs in data 3 | last 3: 24 Apr Perth Hurdle 16.2f Good 2/8; 15 Oct Perth Hurdle 16f Soft 6/9 fig 107; 20 Nov Chepstow Hurdle 16f Soft 10/14
    DATA against: Last-run finishing speed -7.0% vs that field (faded)
- Premier Tenor (hrs_63357329) | 4yo G | 158lb | OR 107 | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 15/82) | headgear ht | last run 30 days | form 32PV7 | MARKET 5.9% | 09:00 median 15.00 | Matchbook 17.00
    comment: The main risk is a seventh last time out and a pulled up three starts back.
    DATA: model 17.9% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 11 Jun Worcester Hurdle 16f Good 2/9; 25 Sep Worcester Hurdle 20f Good PU/9; 21 Nov Huntingdon Hurdle 16f Good 7/11 fig 90
    DATA against: Best recent form figure 90, 13 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Rose Warrior (hrs_51491454) | 4yo G | 167lb | OR 116 | draw 0 | jockey Ian Power | trainer Jennie Candlish (14d 4/25) | headgear p | last run 19 days | form 84411 | MARKET 4.2% | 09:00 median 21.00 | Matchbook 24.00
    DATA: model 14.4% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 4 Oct Uttoxeter Hurdle 15.8f Good 4/8; 14 Nov Uttoxeter Hurdle 16f Good 1/7 fig 104; 2 Dec Catterick Hurdle 15.5f Good 1/8 fig 104
    DATA for: Official rating 116, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 12 lb below its current mark (looks high in the weights); Carries 7 lb more than average

## 2:50 Huntingdon | race_id rac_32308202550 | CopyBet Overnight Best Odds Guaranteed Handicap Steeple Chase
Chase | Class 5 | 2m3f189y | going Good | Turf | 10 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (Ballyhiho, Cloudy Wednesday). A fair, even gallop is most likely.
- Kally des Bruyeres (hrs_37096094) | 6yo G | 168lb | OR 100 | draw 0 | jockey Tom Bellamy | trainer David Dennis (14d 0/2) | headgear - | last run 30 days | form -F52P1 | MARKET 23.9% | 09:00 median 3.50 | Matchbook 4.00 | CHECK (skip line 3.32)
    comment: He carries 168 lb, and the pulled up two starts back is the one blemish, but the recent upturn stands out.
    DATA: model 24.3% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 12 Oct Worcester Chase 16.5f Good To Soft 2/9; 30 Oct Uttoxeter Chase 20f Good PU/11; 21 Nov Huntingdon Chase 20f Good 1/9 fig 94
    DATA for: Best recent form figure 94, 7 lb above field average; Official rating 100, 11 lb above field average; Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 11 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Rap Soul (hrs_46913510) | 7yo G | 164lb | OR 96 | draw 0 | jockey Harry Bannister | trainer Richard Bandey (14d 1/6) | headgear - | last run 27 days | form 113-P4 | MARKET 18.9% | 09:00 median 4.50 | Matchbook 5.00
    comment: Rap Soul won two starts in a row four and five runs back, then was a third three starts back before a pulled up and a fourth last time out. He has run over today's trip and going, and the 27-day break looks fine, though carrying 164 lb is the main risk.
    DATA: model 8.9% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 8 Apr Fontwell Chase 19.5f Good To Soft 3/7; 22 Oct Ffos Las Chase 19.5f Soft PU/9; 24 Nov Southwell Chase 20.5f Good 4/10 fig 94
    DATA for: Best recent form figure 94, 7 lb above field average; Official rating 96, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Grain Trade (hrs_33774671) | 7yo G | 160lb | OR 92 | draw 0 | jockey Robert Dunne | trainer Billy Aprahamian (14d 1/12) | headgear t | last run 27 days | form 4F-373 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 6.40
    comment: Grain Trade was third last time out and a third three starts back, and he has run over today's trip and going, but he is winless in his last five and was a seventh two starts ago.
    DATA: model 10.8% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 14 May Fontwell Chase 17.8f Good 3/8; 27 Oct Bangor-on-Dee Chase 17.5f Good To Soft 7/9 fig 77; 24 Nov Southwell Chase 20.5f Good 3/10 fig 91
    DATA for: Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Calli Black (hrs_30454564) | 8yo M | 146lb | OR 78 | draw 0 | jockey David Bass | trainer David Weston (14d 0/1) | headgear t | last run 39 days | form 77-854 | MARKET 11.5% | 09:00 median 7.00 | Matchbook 8.80
    comment: Calli Black is winless in her last five, with a fourth last time out the best of a string of fifth, eighth and two sevenths, so she is hard to fancy carrying 146 lb off a mark of 78.
    DATA: model 5.9% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 1 Jul Worcester Chase 20f Good 8/9; 12 Oct Worcester Chase 20f Good 5/9; 12 Nov Market Rasen Chase 21.5f Good To Soft 4/7 fig 76
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 76, 11 lb below field average; Official rating 78, 11 lb below field average
- Bravethewaves (hrs_27301729) | 9yo G | 152lb | OR 84 | draw 0 | jockey Toby Wynne | trainer Oliver Greenall & Josh Guerriero (14d 3/21) | headgear tb | last run 27 days | form 5-03P2 | MARKET 10.1% | 09:00 median 8.50 | Matchbook 9.60
    comment: Without a win in his last five, Bravethewaves is hard to fancy, with a pulled up two starts back and just one top-three finish besides last time's second.
    DATA: model 9.5% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 4 Oct Uttoxeter Chase 24f Good 3/7; 30 Oct Uttoxeter Chase 20f Good PU/11; 24 Nov Southwell Chase 20.5f Good 2/10 fig 82
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 82, 5 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Ballyhiho (hrs_40095790) | 6yo M | 163lb | OR 95 | draw 0 | jockey Tom Broughton(3) | trainer D. J. Jeffreys (14d 0/6) | headgear t | last run 70 days | form 345-17 | MARKET 7.4% | 09:00 median 11.50 | Matchbook 13.00
    DATA: model 11.7% | style Prominent (led 43% of runs) | runs in data 4 | last 3: 28 Mar Stratford Chase 19.4f Good 5/5; 25 May Huntingdon Chase 19.9f Good To Firm 1/4; 12 Oct Worcester Chase 16.5f Good To Soft 7/9
    DATA for: Official rating 95, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Henrysbrotherjack (hrs_39239851) | 7yo G | 164lb | OR 96 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 7/43) | headgear - | last run 18 days | form 1/9-4P | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.50
    comment: The big risk is that he was pulled up last time out, and he carries 164 lb.
    DATA: model 4.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 11 Nov Warwick Hurdle 19f Good 4/5; 3 Dec Market Rasen Chase 19f Good To Soft PU/10
    DATA for: Official rating 96, 7 lb above field average
    DATA against: Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Cloudy Wednesday (hrs_23332568) | 10yo G | 155lb | OR 87 | draw 0 | jockey Tabitha Worsley | trainer Caroline Fryer (14d 0/0) | headgear p | last run 30 days | form P-3226 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 38.00
    DATA: model 14.4% | style Leader (led 43% of runs) | runs in data 7 | last 3: 19 May Huntingdon Chase 19.9f Good To Firm 2/5; 25 May Huntingdon Chase 23.6f Good To Firm 2/4; 21 Nov Huntingdon Chase 20f Good 6/9
    DATA for: Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs; Aged 10, older than most of this field
- Dynamite Defense (hrs_40819569) | 5yo G | 142lb | OR 71 | draw 0 | jockey Lee Edwards | trainer Sarah-Jayne Davies (14d 0/5) | headgear p | last run 27 days | form 3P5307 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 55.00
    comment: Winless in his last six, Dynamite Defense was only seventh last time and was pulled up five starts back, so he is hard to fancy; he has run over today's trip and going, and a third three starts back is the best of it.
    DATA: model 2.4% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 12 Oct Worcester Chase 16.5f Good To Soft 3/9; 1 Nov Worcester Chase 20f Good To Soft 11/15; 24 Nov Southwell Chase 20.5f Good 7/10
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 71, 18 lb below field average; Pulled up in 1 of its last 5 jumps runs
- River Robe (hrs_35321762) | 7yo M | 156lb | OR 88 | draw 0 | jockey James Best | trainer Sarah-Jayne Davies (14d 0/5) | headgear - | last run 641 days | form 57434/ | MARKET 1.6% | 09:00 median 41.00 | Matchbook 95.00
    comment: River Robe has been consistent without a win, finishing fourth last time out and a third two starts back, and she has run over today's trip and going before.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 641-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 3:20 Huntingdon | race_id rac_32308204487 | Merry Christmas From Huntingdon Racecourse Handicap Hurdle Race
Hurdle | Class 5 | 2m3f137y | going Good | Turf | 11 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - After Many Days is the only habitual front-runner and may be allowed an easy lead.
- Moi Mon Vieux (hrs_64621466) | 4yo G | 152lb | OR 80 | draw 0 | jockey Paul O'Brien | trainer Richard Hobson (14d 1/3) | headgear t | last run 10 days | form 446342 | MARKET 24.1% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    comment: Yet to win in his last six, he must now carry 152 lb, which is the main risk.
    DATA: model 5.8% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 14 Nov Uttoxeter Hurdle 16f Good 3/12 fig 85; 27 Nov Doncaster Hurdle 16.5f Good 4/9 fig 78; 11 Dec Doncaster Hurdle 19.5f Good 2/7 fig 79
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +5.9% vs that field (finished strongly); Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 80, 7 lb below field average
- Frost Moon (hrs_51557996) | 5yo M | 168lb | OR 96 | draw 0 | jockey Harry Cobden | trainer Dan Skelton (14d 15/82) | headgear - | last run 40 days | form /84-34 | MARKET 21.0% | 09:00 median 4.00 | Matchbook 4.50
    comment: Frost Moon arrives with a solid profile, having finished fourth last time out and third two starts back, and she has experience of today's going.
    DATA: model 15.1% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 1 Apr Southwell NH Flat 15.8f Good 4/10; 21 Oct Worcester Hurdle 16f Good To Soft 3/9 fig 103; 11 Nov Bangor-on-Dee Hurdle 16.5f Good 4/7 fig 103
    DATA for: Best recent form figure 103, 17 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Official rating 96, 9 lb above field average
    DATA against: Carries 9 lb more than average
- Little Pi (hrs_32597831) | 8yo G | 161lb | OR 89 | draw 0 | jockey Troy Walsh(7) | trainer Sam Allwood (14d 2/3) | headgear p | last run 26 days | form 33-783 | MARKET 19.5% | 09:00 median 4.00 | Matchbook 5.10
    comment: Winless in his last five, Little Pi was third last time out and has three thirds in that spell, but an eighth and a seventh in between show his inconsistency.
    DATA: model 12.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 11 Oct Chepstow Hurdle 19.5f Good To Soft 7/13; 29 Oct Stratford Hurdle 18.5f Good To Soft 8/11 fig 82; 25 Nov Hereford Hurdle 19.5f Good 3/11 fig 90
    DATA for: Best recent form figure 90, 4 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further
- After Many Days (hrs_35337659) | 7yo M | 161lb | OR 89 | draw 0 | jockey David Bass | trainer Henry Daly (14d 0/8) | headgear v (1st time) | last run 45 days | form 2229-5 | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.40
    comment: Three seconds in her last five give her a solid profile, but she was only fifth last time out after a ninth, is yet to win in that spell and returns after 45 days.
    DATA: model 15.5% | style Leader (led 43% of runs) | runs in data 5 | last 3: 18 Mar Hereford Hurdle 19.7f Good 2/8; 22 Apr Ludlow Hurdle 21.2f Good 9/11; 6 Nov Hexham Hurdle 23.5f Good 5/10 fig 86
    DATA for: First-time headgear; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Casting Aspersions (hrs_34470653) | 7yo G | 168lb | OR 96 | draw 0 | jockey Fern O'Brien(5) | trainer Fergal O'Brien (14d 4/24) | headgear t | last run 440 days | form 1/117- | MARKET 5.3% | 09:00 median 15.00 | Matchbook 19.00
    DATA: model 8.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 96, 9 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 440-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Charlie My Boy (hrs_27371862) | 9yo G | 163lb | OR 91 | draw 0 | jockey Jack Quinlan | trainer J. R. Jenkins (14d 1/7) | headgear t | last run 30 days | form 268318 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 22.00
    DATA: model 14.1% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 6 Oct Huntingdon Hurdle 19.6f Good 3/7; 1 Nov Huntingdon Hurdle 25f Good 1/8 fig 87; 21 Nov Huntingdon Hurdle 25f Good 8/11
    DATA for: Has won at this trip or further; Good recent finishing positions
- Georgie's Lady (hrs_63357364) | 4yo F | 157lb | OR 85 | draw 0 | jockey Tom Bellamy | trainer David Dennis (14d 0/2) | headgear p (1st time) | last run 18 days | form 645U74 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 29.00
    DATA: model 4.6% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 1 Nov Huntingdon Hurdle 20.5f Good UR/7; 14 Nov Windsor Hurdle 20f Good 7/11 fig 84; 3 Dec Leicester Hurdle 20.5f Soft (g/s Places (straight) Good, G/f Places (r)) 4/7 fig 81
    DATA for: First-time headgear
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Whispering Royal (hrs_32952535) | 6yo G | 152lb | OR 80 | draw 0 | jockey Isabelle Ryder(5) | trainer Barry Brennan (14d 1/8) | headgear - | last run 389 days | form 64P43- | MARKET 3.2% | 09:00 median 24.50 | Matchbook 34.00
    comment: Whispering Royal returns from 389 days off after a third last time out, and a fourth two starts back, but he is yet to win in his last five and was pulled up three runs ago. He has run over today's trip and going, though 152 lb is a big ask off 80.
    DATA: model 6.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 80, 7 lb below field average; Returns from a 389-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Midnight Ginger (hrs_20530916) | 10yo M | 168lb | OR 96 | draw 0 | jockey Dillon Butler(10) | trainer Andrew Martin (14d 0/2) | headgear p (1st time) | last run 244 days | form 08748- | MARKET 2.7% | 09:00 median 24.50 | Matchbook 46.00
    DATA: model 10.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 20 Feb Warwick Hurdle 19f Soft 4/6; 21 Apr Ffos Las Hurdle 20f Good 8/10
    DATA for: Official rating 96, 9 lb above field average; First-time headgear
    DATA against: Last-run finishing speed -2.2% vs that field (faded); Carries 9 lb more than average; Returns from a 244-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Aged 10, older than most of this field
- Celine Man (hrs_29592892) | 8yo G | 144lb | OR 72 | draw 0 | jockey James Best | trainer J. R. Jenkins (14d 1/7) | headgear tp | wind surgery | last run 18 days | form P8-7P1 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 48.00
    comment: Winner last time out and only 18 days ago, but that came after a pulled up, a seventh and an eighth in his previous runs, and he has twice failed to finish.
    DATA: model 1.6% | style Held up (led 4% of runs) | runs in data 5 | last 3: 13 Oct Southwell Hurdle 20.4f Good 7/11; 28 Oct Huntingdon Hurdle 19.5f Good PU/6; 3 Dec Leicester Hurdle 20.5f Soft (g/s Places (straight) Good, G/f Places (r)) 1/7 fig 66
    DATA for: Has won at this trip or further; Carries 15 lb less than average
    DATA against: Best recent form figure 66, 20 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 72, 15 lb below field average; Pulled up in 2 of its last 5 jumps runs
- Whatmakes Honey B (hrs_34759998) | 7yo M | 152lb | OR 80 | draw 0 | jockey Ned Fox(3) | trainer Harriet Brown (14d 0/2) | headgear t | last run 244 days | form 94P66- | MARKET 0.8% | 09:00 median 101.00 | Matchbook 180.00
    comment: Winless in her last five, with a pulled up and a ninth in that sequence and back-to-back sixths latest, Whatmakes Honey B is hard to fancy, not helped by 244 days off and 152 lb.
    DATA: model 5.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 25 Feb Wincanton Chase 20.2f Good To Soft PU/9; 24 Mar Taunton Hurdle 23.9f Good 6/10; 21 Apr Ffos Las Hurdle 20f Good 6/7
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 80, 7 lb below field average; Last-run finishing speed -2.5% vs that field (faded); Poor recent finishing positions; Returns from a 244-day break; Pulled up in 1 of its last 5 jumps runs
