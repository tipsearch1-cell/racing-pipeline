# Card review packet: Fairyhouse, 2026-12-12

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
{"meeting": "fairyhouse", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:30 Fairyhouse | race_id rac_32307511041 | Irish Stallion Farms EBF Beginners Steeplechase
Chase |  | 2m55y | going Yielding To Soft | Turf | 17 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Barley Lane, Great Attitude). A fair, even gallop is most likely.
- Talk The Talk (hrs_44975196) | 5yo G | 166lb | OR - | draw 0 | jockey J. J. Slevin | trainer Joseph Patrick O'Brien (14d 5/23) | headgear h (1st time) | last run 277 days | form 11F17- | MARKET 36.6% | 09:00 median 2.10 | Matchbook 2.46
    DATA: model 7.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 1 Feb Leopardstown Hurdle 16f Heavy 1/12; 10 Mar Cheltenham Hurdle 16.4f Good To Soft 7/11
    DATA for: Trainer 22% wins (5/23), last 14 days; Has won at this trip or further; First-time headgear
    DATA against: Returns from a 277-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Apolon De Charnie (hrs_56931063) | 4yo G | 160lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 10/38) | headgear - | last run 224 days | form 210- | MARKET 20.9% | 09:00 median 3.50 | Matchbook 4.50
    DATA: model 4.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 13 Mar Cheltenham Hurdle 16.8f Good To Soft 1/20; 2 May Punchestown Hurdle 16f Yielding 10/12
    DATA for: Trainer 26% wins (10/38), last 14 days; Has won at this trip or further
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Returns from a 224-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Karbau (hrs_41345955) | 6yo G | 166lb | OR - | draw 0 | jockey Danny Mullins | trainer W. P. Mullins (14d 10/38) | headgear - | last run 228 days | form /2600- | MARKET 10.8% | 09:00 median 6.50 | Matchbook 9.20
    comment: Karbau showed promise with a second four starts back, and he has run over today's trip and on this going before, while trainer's yard is in cracking form at 26% over the last 14 days.
    DATA: model 6.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 13 Mar Cheltenham Hurdle 16.8f Good To Soft 6/23; 4 Apr Fairyhouse Hurdle 16f Yielding To Soft 12/18; 28 Apr Punchestown Hurdle 16.6f Yielding 13/21
    DATA for: Trainer 26% wins (10/38), last 14 days
    DATA against: Poor recent finishing positions; Returns from a 228-day break; First run over fences in our data
- Arcadian Emperor (hrs_51123870) | 5yo G | 166lb | OR - | draw 0 | jockey Mark Walsh | trainer W. P. Mullins (14d 10/38) | headgear t | last run 34 days | form 221-23 | MARKET 9.6% | 09:00 median 7.50 | Matchbook 10.50
    comment: Arcadian Emperor has been in the frame in each of his last five runs, a third last time out, a second, and a winner three starts back, and he has run over today's trip and going.
    DATA: model 4.6% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 14 Apr Clonmel Hurdle 19.8f Yielding 1/17; 3 Oct Gowran Park Chase 20f Good To Yielding 2/8; 8 Nov Naas (IRE) Chase 16f Good To Yielding 3/8 fig 129
    DATA for: Best recent form figure 129, 9 lb above field average; Trainer 26% wins (10/38), last 14 days; Has won at this trip or further; Good recent finishing positions
- Largy Star (hrs_52236639) | 7yo G | 166lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/37) | headgear - | last run 21 days | form 1231-4 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 20.00
    comment: Largy Star has won twice in his last five starts, including a victory two starts back, and he has run on today's going, but a fourth last time out and a hefty 166 lb on his back temper enthusiasm.
    DATA: model 10.1% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 4 Apr Fairyhouse Hurdle 20f Yielding To Soft 3/25; 1 May Punchestown NH Flat 18.8f Yielding 1/21; 21 Nov Punchestown (IRE) Chase 24f Good To Yielding 4/7 fig 136
    DATA for: Best recent form figure 136, 16 lb above field average; Has won at this trip or further; Good recent finishing positions
- Kel Histoire (hrs_47587596) | 6yo G | 166lb | OR - | draw 0 | jockey Simon Torrens | trainer W. P. Mullins (14d 10/38) | headgear - | last run 32 days | form 554F-6 | MARKET 3.6% | 09:00 median 19.00 | Matchbook 29.00
    comment: The risk is a winless run in his last five, with a sixth last time out and a 166 lb burden.
    DATA: model 5.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 13 Mar Cheltenham Hurdle 20.3f Good To Soft 4/24; 2 May Punchestown Hurdle 20.5f Yielding F/17; 10 Nov Fairyhouse (IRE) Chase 20f Good To Yielding 6/9 fig 126
    DATA for: Best recent form figure 126, 6 lb above field average; Trainer 26% wins (10/38), last 14 days
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Star Of The Week (hrs_51091103) | 5yo G | 166lb | OR - | draw 0 | jockey Ricky Doyle | trainer A L T Moore (14d 0/0) | headgear - | last run 252 days | form 321P- | MARKET 3.3% | 09:00 median 21.00 | Matchbook 32.00
    comment: Star Of The Week won two starts back after a second and a third before that, and he has run over today's trip, but he was pulled up last time out and returns after 252 days off.
    DATA: model 9.9% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 20 Jan Down Royal Hurdle 17.1f Soft 2/20; 22 Feb Naas Hurdle 15.5f Heavy 1/21; 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft PU/20
    DATA for: Has won at this trip or further
    DATA against: Returns from a 252-day break; Pulled up in 1 of its last 3 jumps runs; First run over fences in our data
- Vitorio Piel (hrs_50465828) | 6yo G | 166lb | OR - | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 1/8) | headgear - | last run 59 days | form 3123-3 | MARKET 3.0% | 09:00 median 21.00 | Matchbook 40.00
    comment: Vitorio Piel has hit the frame in all of his last five, with a third last time out, a third two starts back, a second three starts back and a win four starts back, and he has run over today's trip and going.
    DATA: model 7.1% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft 2/20; 29 Apr Punchestown Hurdle 19.3f Yielding 3/14; 14 Oct Punchestown (IRE) Chase 18.5f Good 3/4
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -9.4% vs that field (faded)
- I'm Slippy (hrs_51185911) | 5yo G | 166lb | OR - | draw 0 | jockey Phillip Enright | trainer Robert Tyner (14d 1/4) | headgear - | last run 228 days | form 25072- | MARKET 2.6% | 09:00 median 26.00 | Matchbook 42.00
    comment: I'm Slippy was second last time out and a second five starts back, so he arrives yet to win in recent form but with a sound profile, and he has run over today's trip and going before. The single risk is a 228-day absence, while 166 lb is a big weight to carry.
    DATA: model 7.4% | style Held up (led 3% of runs) | runs in data 4 | last 3: 8 Mar Naas Hurdle 19f Soft To Heavy 10/17; 5 Apr Cork Hurdle 19f Yielding 7/19; 28 Apr Punchestown Hurdle 16.6f Yielding 2/21
    DATA for: Last-run finishing speed +5.5% vs that field (finished strongly)
    DATA against: Returns from a 228-day break; First run over fences in our data
- Barley Lane (hrs_51185827) | 5yo G | 166lb | OR - | draw 0 | jockey Kieren Buckley | trainer Eddie & Patrick Harty (14d 1/4) | headgear - | last run 34 days | form /231-6 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 44.00
    comment: Barley Lane won two starts back and was a third three starts back, but he was only sixth last time out, and he returns after 34 days carrying 166 lb.
    DATA: model 5.5% | style Leader (led 38% of runs) | runs in data 3 | last 3: 9 Jan Naas Hurdle 16f Soft 3/25; 17 Mar Down Royal Hurdle 17.5f Good To Yielding 1/19; 8 Nov Naas (IRE) Chase 16f Good To Yielding 6/8 fig 121
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- Great Attitude (hrs_34253177) | 7yo G | 166lb | OR 130 | draw 0 | jockey Philip Donovan | trainer C. W. J. Farrell (14d 0/1) | headgear - | last run 270 days | form 1/53- | MARKET 0.9% | 09:00 median 67.00 | Matchbook 190.00
    comment: Third last time out, and a winner three starts back, Great Attitude has run over today's trip, but he returns after 270 days off and carries 166 lb, which makes a sharp effort a big ask.
    DATA: model 8.2% | style Leader (led 57% of runs) | runs in data 1 | last 3: 17 Mar Wexford Chase 25f Soft 3/4
    DATA against: Last-run finishing speed -2.0% vs that field (faded); Returns from a 270-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Malbay Madness (hrs_30096689) | 6yo G | 166lb | OR - | draw 0 | jockey P J O'Hanlon | trainer Dermot A McLoughlin (14d 0/10) | headgear h | last run 9 days | form 819506 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 340.00
    comment: Malbay Madness is hard to fancy, having finished sixth last time out and no better than a fifth in his three runs since a win five starts back, while carrying 166 lb. In his favour, he's quick back after nine days and has run over today's trip and going.
    DATA: model 2.9% | style Held up (led 3% of runs) | runs in data 9 | last 3: 31 Oct Down Royal (IRE) Hurdle 17f Good 5/12 fig 116; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 12/15 fig 108; 3 Dec Thurles (IRE) Chase 18.5f Good 6/10
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 116, 4 lb below field average; Trainer 0 wins from 10 runs, last 14 days
- Kill Vanhowe (hrs_51341507) | 5yo G | 166lb | OR - | draw 0 | jockey  | trainer A. J. Martin (14d 0/6) | headgear - | last run 232 days | form 2129- | MARKET 0.4% | 09:00 median 201.00 | Matchbook 360.00
    comment: Kill Vanhowe was beaten into ninth last time out and returns from a long 232-day break, and he is hard to fancy on that evidence, though a second four starts back and a win three starts back show he has a sound recent profile.
    DATA: model 5.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 6 Apr Cork NH Flat 19f Good To Yielding 2/8; 24 Apr Perth NH Flat 16.2f Good 9/11
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Returns from a 232-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Ready For Road (hrs_58133628) | 5yo G | 166lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 4/37) | headgear t | last run 14 days | form 795P-7 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 370.00
    comment: Ready For Road is hard to fancy, winless in his last five with a seventh last time out, a pulled up two starts back and nothing better than a fifth three starts back.
    DATA: model 3.4% | style Held up (led 4% of runs) | runs in data 3 | last 3: 3 Feb Fairyhouse Hurdle 16f Soft To Heavy 5/12; 17 Mar Down Royal Hurdle 20.4f Good To Yielding PU/19; 28 Nov Fairyhouse (IRE) Chase 21f Yielding 7/13
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Rock On Richie (hrs_17394494516) | 6yo G | 166lb | OR - | draw 0 | jockey Eoin Staples(5) | trainer Tom Dreaper (14d 0/1) | headgear - | last run 14 days | form 521-89 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 520.00
    comment: In his favour, he won three starts back, has run over today's trip and going, and is fresh enough after 14 days, though 166 lb is a big burden.
    DATA: model 1.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 4 Nov Wexford (IRE) Chase 15.5f Yielding 8/9 fig 104; 28 Nov Fairyhouse (IRE) Chase 21f Yielding 9/13
    DATA against: Best recent form figure 104, 16 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Sound As A Bell (hrs_49974302) | 5yo G | 166lb | OR - | draw 0 | jockey Brian Hayes | trainer Gavin Cromwell (14d 4/37) | headgear - | last run 32 days | form 0764-8 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 630.00
    comment: Eighth last time out and winless in his last five, with a fourth two starts back his best finish in that run, Sound As A Bell is hard to fancy, though he has run over today's trip and 166 lb is a hefty burden.
    DATA: model 10.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 11 Jan Punchestown Hurdle 16.6f Soft 6/20; 3 Feb Fairyhouse Hurdle 20.2f Soft To Heavy 4/14; 10 Nov Fairyhouse (IRE) Chase 20f Good To Yielding 8/9 fig 111
    DATA against: Best recent form figure 111, 9 lb below field average
- Native Policy (hrs_58745806) | 6yo G | 166lb | OR - | draw 0 | jockey Philip Byrnes | trainer Edward Cawley (14d 1/3) | headgear - | last run 270 days | form 0099- | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    comment: Native Policy returns from a 270-day break after finishing ninth last time out and ninth two starts back, so he is winless in his last four and lightly raced, with scope to improve if the layoff has helped. He carries 166 lb.
    DATA: model 1.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 17 Jan Navan Hurdle 22f Soft To Heavy 12/12; 8 Mar Naas Hurdle 19f Soft To Heavy 9/14; 17 Mar Wexford Hurdle 16f Soft 9/10
    DATA against: Last-run finishing speed -5.7% vs that field (faded); Poor recent finishing positions; Returns from a 270-day break; First run over fences in our data

## 12:00 Fairyhouse | race_id rac_32307512978 | Easter Festival Early Bird Rated Novice Steeplechase
Chase |  | 2m5f | going Yielding To Soft | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Port Authority (hrs_50433152) | 6yo G | 157lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/67) | headgear - | last run 43 days | form 1/14-3 | MARKET 32.7% | 09:00 median 2.80 | Matchbook 3.00
    DATA: model 11.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 30 Oct Down Royal (IRE) Chase 20f Good 3/7 fig 124
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Vicar Street (hrs_43637132) | 7yo G | 161lb | OR 137 | draw 0 | jockey Mark Walsh | trainer W. P. Mullins (14d 10/38) | headgear t | last run 41 days | form 2-3123 | MARKET 24.3% | 09:00 median 3.75 | Matchbook 4.00
    DATA: model 26.2% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 31 Jul Galway Chase 22.5f Yielding To Soft 1/9; 3 Oct Gowran Park Chase 20f Good To Yielding 2/5; 1 Nov Cork (IRE) Chase 20f Good To Yielding 3/6
    DATA for: Official rating 137, 7 lb above field average; Trainer 26% wins (10/38), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs
- Gin Tonic (hrs_51831612) | 5yo G | 161lb | OR - | draw 0 | jockey Eoin Staples(5) | trainer Paul Nolan (14d 0/14) | headgear b | last run 20 days | form 2PP-P1 | MARKET 18.2% | 09:00 median 5.00 | Matchbook 5.40
    DATA: model 8.1% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft PU/20; 1 Aug Galway Hurdle 22.5f Good To Yielding PU/20; 22 Nov Cork (IRE) Chase 21f Yielding To Soft 1/15 fig 119
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Pulled up in 3 of its last 4 jumps runs
- The Big Clubman (hrs_39431679) | 6yo G | 161lb | OR 130 | draw 0 | jockey Sean O'Keeffe | trainer Paul Nolan (14d 0/14) | headgear - | last run 21 days | form 522-17 | MARKET 17.9% | 09:00 median 5.00 | Matchbook 5.60
    DATA: model 40.6% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 30 Apr Punchestown Hurdle 23.5f Yielding 2/24; 4 Nov Wexford (IRE) Chase 15.5f Yielding 1/9 fig 122; 21 Nov Punchestown (IRE) Chase 24f Good To Yielding 7/7 fig 132
    DATA for: Best recent form figure 132, 10 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Look Sport (hrs_52495541) | 5yo G | 161lb | OR 124 | draw 0 | jockey Sean Flanagan | trainer Paul Nolan (14d 0/14) | headgear t | last run 39 days | form 14P1 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 15.50
    DATA: model 13.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 30 Jul Galway Hurdle 20.7f Yielding To Soft 4/6; 18 Sep Downpatrick Hurdle 21.5f Good PU/9; 3 Nov Fairyhouse (IRE) Chase 24.5f Good To Yielding 1/7 fig 115
    DATA for: Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Best recent form figure 115, 8 lb below field average; Official rating 124, 6 lb below field average; Trainer 0 wins from 14 runs, last 14 days; Pulled up in 1 of its last 4 jumps runs

## 12:30 Fairyhouse | race_id rac_32307514915 | Sign Up To GavinLynchRacing.com 3-Y-O Maiden Hurdle
Hurdle |  | 2m55y | going Yielding To Soft | Turf | 17 runners | rating band - | age 3yo
DATA pace: Even - Two likely leaders (Madjid, Blackisthenewblack). A fair, even gallop is most likely.
- No Tears (hrs_17396885072) | 3yo F | 147lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 10/38) | headgear - | last run 281 days | form - | MARKET 41.3% | 09:00 median 1.73 | Matchbook 1.96
    DATA: model 4.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 26% wins (10/38), last 14 days
    DATA against: Returns from a 281-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Glen Echo (hrs_64073191) | 3yo G | 154lb | OR - | draw 0 | jockey Kieren Buckley | trainer Gavin Cromwell (14d 4/37) | headgear - | last run 27 days | form 2 | MARKET 11.2% | 09:00 median 6.00 | Matchbook 7.40
    DATA: model 11.2% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 31 Aug Roscommon Flat 12.1f Good To Yielding 2/16; 8 Oct Thurles Flat 12.7f Yielding 9/14; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 2/15 fig 103
    DATA for: Best recent form figure 103, 13 lb above field average; Good recent finishing positions
- Amadeo (hrs_64846439) | 3yo G | 154lb | OR - | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 1/8) | headgear - | last run 96 days | form - | MARKET 8.5% | 09:00 median 9.00 | Matchbook 9.40
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 96-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Blissful Bonita (hrs_57504188) | 3yo F | 147lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 4/37) | headgear - | last run 33 days | form 3 | MARKET 8.3% | 09:00 median 9.00 | Matchbook 9.20
    DATA: model 13.1% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 27 Aug Navan Flat 14f Good 4/18; 8 Oct Thurles Flat 16.6f Yielding To Soft 1/13; 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 3/10 fig 93
    DATA for: Last-run finishing speed +4.9% vs that field (finished strongly); Good recent finishing positions
- Chairmanforlife (hrs_63422527) | 3yo G | 154lb | OR - | draw 0 | jockey Ricky Doyle | trainer Mrs J. Harrington (14d 1/4) | headgear - | last run 62 days | form P25 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 17.50
    DATA: model 8.1% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 20 Aug Killarney Hurdle 17f Good PU/11; 20 Sep Listowel Hurdle 16f Good 2/11; 11 Oct Cork Hurdle 15.5f Good 5/10
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Sounds Great (hrs_58133446) | 3yo F | 147lb | OR - | draw 0 | jockey Simon Torrens | trainer Mrs J. Harrington (14d 1/4) | headgear - | last run 21 days | form 5 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 21.00
    DATA: model 6.0% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 5 Oct Killarney Flat 11.2f Soft 3/7; 20 Oct Curragh (IRE) Flat 12f Yielding 2/7 fig 70; 21 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 5/10 fig 83
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 83, 7 lb below field average
- Itica (hrs_58033759) | 3yo G | 154lb | OR - | draw 0 | jockey  | trainer Andrew McNamara (14d 0/0) | headgear - | last run 64 days | form - | MARKET 4.0% | 09:00 median 17.00 | Matchbook 28.00
    DATA: model 4.9% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 10 Sep Doncaster Flat 11.9f Good To Soft 7/9; 25 Sep Haydock Flat 14f Soft 2/5; 9 Oct York Flat 13.9f Good To Soft 4/9
    DATA against: First run over hurdles in our data
- No More Hiding (hrs_59025288) | 3yo F | 147lb | OR - | draw 0 | jockey Sam Ewing | trainer Ian Patrick Donoghue (14d 0/7) | headgear h (1st time) | last run 54 days | form - | MARKET 3.6% | 09:00 median 19.00 | Matchbook 25.00
    DATA: model 8.0% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 4 Sep Down Royal Flat 12.9f Good 2/13; 28 Sep Down Royal Flat 11f Good To Yielding 1/14; 19 Oct Gowran Park (IRE) Flat 12f Soft 2/14 fig 73
    DATA for: Good recent finishing positions; First-time headgear
    DATA against: First run over hurdles in our data
- Thing For The Hot (hrs_58628045) | 3yo G | 154lb | OR - | draw 0 | jockey P J O'Hanlon | trainer Andrew McNamara (14d 0/0) | headgear - | last run 63 days | form - | MARKET 3.6% | 09:00 median 19.00 | Matchbook 27.00
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Contador (hrs_17393744599) | 3yo G | 154lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/67) | headgear t (1st time) | last run 42 days | form 75 | MARKET 3.1% | 09:00 median 21.00 | Matchbook 32.00
    DATA: model 4.0% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 13 Oct Punchestown Hurdle 16.2f Good 7/9; 31 Oct Down Royal (IRE) Hurdle 17f Good 5/8 fig 90
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- Madjid (hrs_55634257) | 3yo G | 154lb | OR - | draw 0 | jockey Daniel King | trainer Denis Gerard Hogan (14d 2/20) | headgear - | last run 61 days | form - | MARKET 1.8% | 09:00 median 41.00 | Matchbook 65.00
    DATA: model 7.7% | style Leader (led 57% of runs) | runs in data 10 | last 3: 2 Sep Kempton Flat 11f Standard To Slow 2/5; 26 Sep Southwell Flat 12.1f Standard 5/8; 12 Oct Yarmouth Flat 11.5f Good To Soft 9/12
    DATA against: First run over hurdles in our data
- Nephin Mountain (hrs_53841067) | 3yo G | 154lb | OR - | draw 0 | jockey Sean Flanagan | trainer Michael Mulvany (14d 1/6) | headgear - | last run 27 days | form 7 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 80.00
    DATA: model 7.8% | style Midfield (led 4% of runs) | runs in data 17 | last 3: 7 Oct Navan Flat 10.1f Yielding 11/16; 19 Oct Gowran Park (IRE) Flat 7f Yielding 4/13 fig 62; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 7/15 fig 92
- Mountbatten (hrs_59025407) | 3yo G | 154lb | OR - | draw 0 | jockey Michael Kenneally(3) | trainer Denis Gerard Hogan (14d 2/20) | headgear - | last run 16 days | form U | MARKET 1.2% | 09:00 median 81.00 | Matchbook 95.00
    DATA: model 6.2% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 9 Oct Kempton Flat 12f Standard To Slow 3/7; 23 Oct Wolverhampton (AW) Flat 12f Standard 5/5 fig 38; 26 Nov Thurles (IRE) Hurdle 16f Good UR/10
    DATA against: Fell or unseated in 1 of its last 1 jumps runs
- Matada (hrs_63104657) | 3yo G | 154lb | OR - | draw 0 | jockey  | trainer Gavin Cromwell (14d 4/37) | headgear - | last run 27 days | form 9 | MARKET 0.7% | 09:00 median 126.00 | Matchbook 190.00
    DATA: model 1.2% | style Held up (led 4% of runs) | runs in data 4 | last 3: 5 May Gowran Park Flat 8f Good To Yielding 12/16; 23 May Curragh Flat 10f Good 14/15; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 9/15 fig 86
    DATA against: Best recent form figure 86, 4 lb below field average; Poor recent finishing positions
- Blackisthenewblack (hrs_58165296) | 3yo F | 147lb | OR - | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/3) | headgear - | last run 16 days | form 6 | MARKET 0.7% | 09:00 median 126.00 | Matchbook 200.00
    DATA: model 2.4% | style Prominent (led 43% of runs) | runs in data 5 | last 3: 16 May Thirsk Flat 12f Good 10/11; 19 Jun Goodwood Flat 12f Good 8/8; 26 Nov Thurles (IRE) Hurdle 16f Good 6/10 fig 86
    DATA against: Best recent form figure 86, 4 lb below field average; Poor recent finishing positions
- Connor Of Mali (hrs_57504202) | 3yo G | 154lb | OR 88 | draw 0 | jockey Phillip Enright | trainer L J Archdeacon (14d 0/0) | headgear h (1st time) | last run 83 days | form P9U48 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 4.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 10 Aug Ballinrobe Hurdle 16.5f Good UR/13; 20 Aug Killarney Hurdle 17f Good 4/11; 20 Sep Listowel Hurdle 16f Good 8/11
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -3.7% vs that field (faded); Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Queen Of Astolat (hrs_57654373) | 3yo F | 147lb | OR - | draw 0 | jockey  | trainer Denis Gerard Hogan (14d 2/20) | headgear - | last run 17 days | form 8 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 240.00
    DATA: model 2.5% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 12 Oct Roscommon Flat 12.2f Soft 11/16; 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 8/10; 25 Nov Dundalk (AW) (IRE) Flat 16f Standard 6/14 fig 44
    DATA against: Poor recent finishing positions

## 1:05 Fairyhouse | race_id rac_32307516852 | William Hill Challenge Series Handicap Hurdle
Hurdle |  | 2m55y | going Yielding To Soft | Turf | 19 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Max Meridius (hrs_40260661) | 5yo G | 162lb | OR 94 | draw 0 | jockey Sean Cleary-Farrell(7) | trainer Thomas Mullins (14d 0/6) | headgear - | last run 23 days | form 105533 | MARKET 13.5% | 09:00 median 5.00 | Matchbook 6.80 | CHECK (skip line 4.75)
    comment: Max Meridius has finished third in each of his last two outings, which is a solid platform after a fifth three starts back, and he returns fresh after 23 days and has run over today's trip.
    DATA: model 4.2% | style Prominent (led 23% of runs) | runs in data 15 | last 3: 20 Oct Curragh (IRE) Flat 10f Yielding 14/24 fig 52; 12 Nov Thurles (IRE) Hurdle 16f Good 3/16 fig 94; 19 Nov Thurles (IRE) Hurdle 16f Good 3/17 fig 92
    DATA for: Best recent form figure 94, 10 lb above field average; Official rating 94, 5 lb above field average; Last-run finishing speed +5.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- The Flying Rambler (hrs_63357315) | 4yo G | 161lb | OR 93 | draw 0 | jockey Keith Donoghue | trainer J P Dempsey (14d 0/0) | headgear h | last run 50 days | form 7-8044 | MARKET 11.9% | 09:00 median 6.00 | Matchbook 7.20
    comment: The main risk is a 50-day absence, plus 161 lb on his back and he is yet to win in his last five.
    DATA: model 9.7% | style Held up (led 3% of runs) | runs in data 5 | last 3: 1 Aug Galway Hurdle 16.8f Good To Yielding 13/19; 28 Sep Roscommon Hurdle 15.6f Good To Yielding 4/13; 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 4/13 fig 87
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs; Pace: steady gallop likely, hard to come from off the pace
- Nukie's Artic (hrs_48643896) | 6yo G | 153lb | OR 85 | draw 0 | jockey Jack Kennedy | trainer Eoin Christopher McCarthy (14d 0/6) | headgear t | last run 41 days | form 86-U24 | MARKET 11.4% | 09:00 median 6.50 | Matchbook 7.40
    comment: Nukie's Artic arrives with a fourth last time out and a second two starts back, though he is winless in his last five and unseated three runs ago.
    DATA: model 9.5% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 28 Aug Wexford Hurdle 16.9f Yielding UR/12; 28 Sep Roscommon Hurdle 15.6f Good To Yielding 2/16; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 4/21 fig 85
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Arctic Piper (hrs_40669041) | 7yo M | 155lb | OR 87 | draw 0 | jockey Michael Kenneally(3) | trainer R Donohoe (14d 1/1) | headgear - | last run 16 days | form 909361 | MARKET 10.5% | 09:00 median 6.50 | Matchbook 8.40
    comment: Fresh from a win last time out just 16 days ago, Arctic Piper has run over today's trip and going, but a sixth two starts back and a ninth four starts back show she's been inconsistent, and 155 lb is a hefty burden.
    DATA: model 4.8% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 13 Oct Punchestown Hurdle 16.2f Good 3/11; 12 Nov Thurles (IRE) Hurdle 16f Good 6/16 fig 82; 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 1/18 fig 89
    DATA for: Best recent form figure 89, 5 lb above field average; Last-run finishing speed +6.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Million Dollar Man (hrs_61276544) | 5yo G | 154lb | OR 86 | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 4/37) | headgear - | last run 65 days | form -60007 | MARKET 6.6% | 09:00 median 11.00 | Matchbook 13.00
    comment: Million Dollar Man is winless in his last five, with a seventh last time out and three unplaced runs before a sixth five starts back, and he returns after 65 days off.
    DATA: model 3.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 4 Jul Bellewstown Hurdle 17.2f Good 15/16; 7 Sep Galway Hurdle 16.7f Yielding 16/20; 8 Oct Tramore Hurdle 16f Yielding 7/9
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Bethpage Theatre (hrs_64325688) | 5yo M | 160lb | OR 92 | draw 0 | jockey Ethan O'Sullivan(7) | trainer Peter Fahey (14d 0/1) | headgear - | last run 32 days | form 96P0P1 | MARKET 5.6% | 09:00 median 11.00 | Matchbook 17.00
    comment: Bethpage Theatre won last time out, but that came after two pulled-up efforts in her previous four starts, and she carries 160 lb off an official mark of 92.
    DATA: model 4.3% | style Held up (led 3% of runs) | runs in data 7 | last 3: 24 Sep Listowel Hurdle 16f Good 10/14; 13 Oct Punchestown Hurdle 20f Good PU/15; 10 Nov Fairyhouse (IRE) Hurdle 20.5f Good To Yielding 1/10 fig 79
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 79, 5 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Pulled up in 2 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Beat The Devil (hrs_51650298) | 4yo G | 163lb | OR 95 | draw 0 | jockey Josh Williamson(3) | trainer Patrick Magee (14d 0/5) | headgear t | last run 23 days | form -97406 | MARKET 5.3% | 09:00 median 11.00 | Matchbook 21.00
    comment: Beat The Devil is winless in his last five, but he returns after 23 days with a sixth last time out and has run over today's trip.
    DATA: model 4.0% | style Held up (led 5% of runs) | runs in data 20 | last 3: 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 4/12 fig 97; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 13/25; 19 Nov Thurles (IRE) Hurdle 16f Good 6/17 fig 96
    DATA for: Best recent form figure 97, 13 lb above field average; Official rating 95, 6 lb above field average; Last-run finishing speed +4.4% vs that field (finished strongly)
    DATA against: Carries 7 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Telnobody (hrs_40920376) | 6yo M | 168lb | OR 100 | draw 0 | jockey Shane O'Callaghan(3) | trainer Ross O'Sullivan (14d 0/10) | headgear - | last run 519 days | form 0/321- | MARKET 5.0% | 09:00 median 12.00 | Matchbook 23.00
    comment: The one big risk is a 519-day absence, with 168 lb to carry.
    DATA: model 5.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 100, 11 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 12 lb more than average; Returns from a 519-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Fay Og (hrs_63104643) | 3yo G | 152lb | OR 99 | draw 0 | jockey Sam Ewing | trainer W R Crawford (14d 0/0) | headgear - | last run 27 days | form 765 | MARKET 4.8% | 09:00 median 15.00 | Matchbook 18.00
    comment: Fay Og has finished fifth, sixth and seventh in his last three starts, so he is yet to win in that spell, and a 27-day break since his last run keeps him fresh.
    DATA: model 1.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 30 Sep Bellewstown Flat 7.9f Soft To Heavy 6/8; 31 Oct Down Royal (IRE) Hurdle 17f Good 6/8 fig 83; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 5/15 fig 95
    DATA for: Best recent form figure 95, 11 lb above field average; Official rating 99, 10 lb above field average
- Leitzel (hrs_31368701) | 6yo M | 153lb | OR 85 | draw 0 | jockey Alan O'Sullivan(5) | trainer Sean McParlan (14d 0/0) | headgear t (1st time) | last run 27 days | form 00-056 | MARKET 4.1% | 09:00 median 17.00 | Matchbook 22.00
    comment: Leitzel is yet to win in her last five starts, though a sixth last time out and a fifth two starts back suggest she is edging in the right direction after 27 days off.
    DATA: model 4.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 4 May Down Royal Hurdle 17.4f Good 13/20; 9 Aug Downpatrick Hurdle 17.8f Good 5/9; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 6/25 fig 66
    DATA for: First-time headgear
    DATA against: Best recent form figure 66, 18 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights)
- Frontier Rose (hrs_54644555) | 5yo M | 147lb | OR 79 | draw 0 | jockey Alex Harvey | trainer Thomas Coyle (14d 0/0) | headgear h | last run 25 days | form 650544 | MARKET 3.7% | 09:00 median 19.00 | Matchbook 25.00
    comment: Frontier Rose is winless in her last six, with a fourth last time out and another fourth two starts back the best of it, so she is hard to fancy off 147 lb.
    DATA: model 7.7% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 5/16 fig 84; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding 4/13 fig 76; 17 Nov Limerick (IRE) Hurdle 16f Heavy 4/9
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 9 lb less than average
    DATA against: Official rating 79, 10 lb below field average
- Get It Right (hrs_29931657) | 8yo G | 155lb | OR 87 | draw 0 | jockey Sean O'Keeffe | trainer Sean Aherne (14d 0/1) | headgear p | last run 25 days | form 1P00-3 | MARKET 3.2% | 09:00 median 21.00 | Matchbook 28.00
    comment: Third last time out and fresh enough after 25 days, Get It Right had little to shout about before that, with two unplaced runs and a pulled up before those, and a win five starts back is his only success.
    DATA: model 3.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Nov Limerick (IRE) Hurdle 16f Heavy 3/9 fig 75
    DATA against: Best recent form figure 75, 9 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Daisy Fingall (hrs_48853805) | 6yo M | 161lb | OR 93 | draw 0 | jockey Danny Power(7) | trainer Henry de Bromhead (14d 3/33) | headgear - | last run 30 days | form /027-0 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 42.00
    comment: Daisy Fingall is winless in her last four, though a second three starts back shows she has some ability, and she has run over today's trip and going before after 30 days off.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 31 Mar Limerick Hurdle 16f Soft 2/12; 18 Apr Bellewstown Hurdle 17.1f Yielding 7/16; 12 Nov Thurles (IRE) Hurdle 16f Good 12/16
    DATA against: Carries 5 lb more than average
- Centaq (hrs_51373665) | 6yo G | 150lb | OR 82 | draw 0 | jockey  | trainer Dermot A McLoughlin (14d 0/10) | headgear tp | last run 30 days | form 4682P6 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 44.00
    comment: Centaq is winless in his last six, with a sixth last time out and a pulled up two starts back, so he is hard to fancy.
    DATA: model 6.8% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 18 Sep Downpatrick Hurdle 17.8f Good 2/12; 9 Oct Downpatrick Hurdle 17.3f Good PU/8; 12 Nov Thurles (IRE) Hurdle 16f Good 6/17 fig 81
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 82, 7 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Talas Kera (hrs_55061601) | 5yo M | 159lb | OR 91 | draw 0 | jockey Eoghan Finegan(5) | trainer John G Carr (14d 0/1) | headgear - | last run 18 days | form 404210 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 46.00
    comment: Talas Kera won two starts back and was a second the start before that, but she was unplaced last time out, 18 days ago, and has run over today's trip and going.
    DATA: model 10.4% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 2/13; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding 1/13 fig 87; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 13/15
    DATA for: Has won at this trip or further; Good recent finishing positions
- Dark Berkshire (hrs_54432448) | 6yo G | 140lb | OR 72 | draw 0 | jockey  | trainer P. J. Rothwell (14d 1/22) | headgear b | last run 30 days | form 369598 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 55.00
    comment: Dark Berkshire is winless in his last six, finishing eighth last time out and ninth two starts back, and he drops no weight under 140 lb with a trainer in poor form at 1/22. He has run over today's trip and going before, and a third six starts back is the one bright spot.
    DATA: model 4.6% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 9 Oct Downpatrick Hurdle 17.3f Good 5/8; 23 Oct Sligo (IRE) Hurdle 20.5f Yielding To Soft 9/12 fig 59; 12 Nov Thurles (IRE) Hurdle 16f Good 8/16 fig 68
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 68, 16 lb below field average; Official rating 72, 17 lb below field average
- Cascando (hrs_51185841) | 5yo G | 160lb | OR 92 | draw 0 | jockey Phillip Enright | trainer Robert Tyner (14d 1/4) | headgear - | last run 20 days | form P14-00 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 55.00
    comment: Lightly raced and open to improvement, Cascando won four starts back and was a fourth three starts back, though he's been unplaced in his last two outings. Back after 20 days and carrying 160 lb, he looks unexposed enough to have more to offer.
    DATA: model 2.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 19 Apr Tramore Hurdle 16f Yielding 4/15; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 11/20; 22 Nov Cork (IRE) Hurdle 17f Soft 11/15
- Crystal Yeats (hrs_51831395) | 5yo G | 159lb | OR 91 | draw 0 | jockey Erin Dunseath(7) | trainer Noel C. Kelly (14d 0/6) | headgear - | last run 28 days | form /307-0 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 65.00
    comment: Crystal Yeats has been unplaced last time out, a seventh two starts back, and is yet to win in his last four starts, so he is hard to fancy.
    DATA: model 3.8% | style Held up (led 5% of runs) | runs in data 3 | last 3: 5 Apr Fairyhouse Hurdle 16.5f Yielding To Soft 13/25; 20 Apr Tramore Hurdle 16.4f Good To Yielding 7/11; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 20/22
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Zaryagle (hrs_52677590) | 5yo G | 147lb | OR 79 | draw 0 | jockey  | trainer P. J. Rothwell (14d 1/22) | headgear p | last run 27 days | form 6P-08P | MARKET 1.6% | 09:00 median 51.00 | Matchbook 65.00
    comment: The main risk is a yard going cold at 1/22 in the last 14 days.
    DATA: model 3.1% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 7 Aug Wexford Hurdle 20.2f Good 11/14; 10 Oct Fairyhouse Hurdle 16f Good 8/15; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding PU/25
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 79, 10 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs

## 1:37 Fairyhouse | race_id rac_32307518789 | Fairyhouse Christmas Parties Maiden Hurdle
Hurdle |  | 3m | going Yielding To Soft | Turf | 17 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Too Hot To Trot (hrs_59186568) | 5yo G | 158lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 3/33) | headgear - | last run 41 days | form 26-23 | MARKET 29.8% | 09:00 median 2.38 | Matchbook 2.94
    DATA: model 11.0% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 16 Apr Limerick NH Flat 19.3f Soft To Heavy 6/9; 20 Sep Listowel Hurdle 22f Good 2/16; 1 Nov Cork (IRE) Hurdle 24.5f Good To Yielding 3/6 fig 120
    DATA for: Best recent form figure 120, 19 lb above field average; Good recent finishing positions
- Heldam (hrs_50188404) | 5yo G | 158lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 10/38) | headgear - | last run 225 days | form 1/635- | MARKET 23.3% | 09:00 median 3.25 | Matchbook 3.60
    DATA: model 11.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 15 Feb Punchestown NH Flat 15.8f Heavy 3/4; 1 May Punchestown NH Flat 18.8f Yielding 5/21
    DATA for: Trainer 26% wins (10/38), last 14 days; Last-run finishing speed +7.7% vs that field (finished strongly)
    DATA against: Returns from a 225-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Water Mill (hrs_17394712503) | 5yo G | 158lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/67) | headgear - | last run 20 days | form 2-23 | MARKET 15.7% | 09:00 median 4.50 | Matchbook 5.70
    DATA: model 8.4% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 30 Oct Down Royal (IRE) Hurdle 22.5f Yielding 2/9 fig 101; 22 Nov Punchestown (IRE) NH Flat 16.5f Good To Yielding 3/10 fig 103
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Inthelineoffire (hrs_17395150563) | 5yo G | 158lb | OR - | draw 0 | jockey Josh Williamson(3) | trainer M F Morris (14d 0/3) | headgear - | last run 20 days | form 5 | MARKET 7.8% | 09:00 median 9.00 | Matchbook 12.00
    DATA: model 3.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 22 Nov Punchestown (IRE) Hurdle 22f Good To Yielding 5/15 fig 106
    DATA for: Best recent form figure 106, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Got The Honours (hrs_17394887727) | 5yo G | 158lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/37) | headgear t | last run 35 days | form 31-3 | MARKET 7.4% | 09:00 median 10.00 | Matchbook 12.50
    DATA: model 12.4% | style Unknown | runs in data 1 | last 3: 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 3/7 fig 106
    DATA for: Best recent form figure 106, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Red Shea (hrs_17389685243) | 4yo G | 165lb | OR - | draw 0 | jockey Daniel King | trainer Cian Hughes (14d 0/2) | headgear - | last run 74 days | form 21 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 21.00
    DATA: model 10.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 3 Aug Cork NH Flat 18f Good 2/17; 29 Sep Sedgefield NH Flat 16.8f Good 1/3
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Game Theatre (hrs_59429097) | 5yo G | 158lb | OR - | draw 0 | jockey Brian Hayes | trainer Henry de Bromhead (14d 3/33) | headgear - | last run 83 days | form 414-8 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 40.00
    DATA: model 9.8% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 2 Apr Clonmel NH Flat 19.5f Soft 4/9; 20 Sep Listowel Hurdle 22f Good 8/16
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Bois d'Angos (hrs_50221318) | 6yo G | 166lb | OR - | draw 0 | jockey Alex Harvey | trainer John McConnell (14d 2/21) | headgear - | last run 48 days | form /310-3 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 50.00
    DATA: model 5.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 12 Mar Limerick NH Flat 16.9f Heavy 1/7; 30 Apr Punchestown NH Flat 16.4f Yielding 10/10; 25 Oct Galway (IRE) Hurdle 21.5f Soft 3/12 fig 101
    DATA for: Good recent finishing positions
- Clifton Hill (hrs_17396886115) | 5yo G | 158lb | OR - | draw 0 | jockey Phillip Enright | trainer M A Cahill (14d 0/4) | headgear - | last run 272 days | form P1- | MARKET 1.2% | 09:00 median 81.00 | Matchbook 100.00
    DATA: model 4.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 272-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Life Goes On (hrs_40647257) | 6yo G | 158lb | OR - | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 1/22) | headgear - | last run 972 days | form 1/ | MARKET 1.2% | 09:00 median 51.00 | Matchbook 160.00
    DATA: model 4.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 972-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- The Goose's Acre (hrs_47655503) | 6yo G | 158lb | OR 94 | draw 0 | jockey Alan O'Sullivan(5) | trainer Eamon Courtney (14d 0/3) | headgear p | last run 30 days | form 009P-2 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 120.00
    DATA: model 6.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 14 Apr Clonmel Chase 15.6f Yielding 9/9; 20 Apr Tramore Chase 21.7f Good To Yielding PU/12; 12 Nov Thurles (IRE) Hurdle 23f Good 2/7 fig 92
    DATA for: Last-run finishing speed +3.2% vs that field (finished strongly)
    DATA against: Best recent form figure 92, 9 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Glendaars Fortune (hrs_34361348) | 8yo M | 151lb | OR - | draw 0 | jockey Danny Mullins | trainer W R Crawford (14d 0/0) | headgear - | last run 1024 days | form 21375/ | MARKET 0.6% | 09:00 median 101.00 | Matchbook 380.00
    DATA: model 3.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 1024-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Miss Corlay (hrs_17396887158) | 4yo F | 150lb | OR - | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/3) | headgear - | last run - days | form - | MARKET 0.5% | 09:00 median 126.00 | Matchbook 510.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Imboundtosay (hrs_17392934188) | 6yo G | 158lb | OR - | draw 0 | jockey  | trainer W M Roper (14d 0/0) | headgear - | last run 60 days | form 48 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 530.00
    DATA: model 1.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 26 Sep Listowel NH Flat 16f Good 4/6; 13 Oct Punchestown Hurdle 20f Good 8/13
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Easter Snow (hrs_17395220444) | 4yo F | 150lb | OR - | draw 0 | jockey Michael Kenneally(3) | trainer Denis Gerard Hogan (14d 2/20) | headgear t (1st time) | last run 16 days | form 74-480 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 500.00
    DATA: model 1.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 8/11 fig 82; 26 Nov Thurles (IRE) Hurdle 16f Good 10/17
    DATA for: First-time headgear
    DATA against: Best recent form figure 82, 19 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Risen Tide (hrs_17393309668) | 5yo M | 151lb | OR - | draw 0 | jockey J. J. Slevin | trainer Ms Claire O'Connell (14d 0/6) | headgear t | last run 68 days | form 3P-P9 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 620.00
    DATA: model 1.0% | style Unknown | runs in data 1 | last 3: 5 Oct Fairyhouse Hurdle 20f Good 9/10
    DATA against: Last-run finishing speed -15.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Miracle Mile (hrs_17396569043) | 6yo G | 158lb | OR - | draw 0 | jockey Tiernan Power Roche | trainer P. J. Rothwell (14d 1/22) | headgear - | last run 6 days | form 0 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 700.00
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 6 Dec Cork (IRE) Hurdle 17.5f Yielding To Soft 18/20
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 2:10 Fairyhouse | race_id rac_32307683434 | William Hill Challenge Series Handicap Hurdle (Div I)
Hurdle |  | 2m4f30y | going Yielding To Soft | Turf | 19 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Juke Box Rock (hrs_37687391) | 7yo G | 167lb | OR 99 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/37) | headgear - | last run 43 days | form /321-2 | MARKET 17.6% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    comment: Juke Box Rock arrives in cracking form, runner-up last time out, a winner two starts back, and a second three starts back, and he has run over today's trip before. The main risk is 167 lb on his back after a 43-day break.
    DATA: model 8.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 2/20 fig 95
    DATA for: Best recent form figure 95, 9 lb above field average; Official rating 99, 10 lb above field average; Last-run finishing speed +5.8% vs that field (finished strongly)
    DATA against: Carries 10 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Jolly Potter (hrs_34874455) | 7yo G | 148lb | OR 80 | draw 0 | jockey Alan O'Sullivan(5) | trainer James Andrew Fahey (14d 0/1) | headgear ht | last run 25 days | form -00432 | MARKET 13.5% | 09:00 median 4.50 | Matchbook 6.80
    comment: Without a win in his last five, Jolly Potter at least arrives in an improving groove, second last time out and third the run before, after 25 days off.
    DATA: model 6.3% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 1 Oct Clonmel Hurdle 19.7f Good 4/16; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 3/15 fig 80; 17 Nov Limerick (IRE) Hurdle 24.5f Heavy 2/10 fig 77
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 80, 6 lb below field average; Official rating 80, 9 lb below field average
- Where Are You Now (hrs_53081175) | 5yo G | 166lb | OR 98 | draw 0 | jockey Phillip Enright | trainer Miss Hilary McLoughlin (14d 1/4) | headgear - | last run 11 days | form 67PU41 | MARKET 12.2% | 09:00 median 5.50 | Matchbook 7.20
    comment: Fresh from a win last time out just 11 days ago, he's in good heart, though a fourth two starts back follows an unseated and a pulled up, so consistency is a concern.
    DATA: model 8.3% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 4 Sep Kilbeggan Chase 20.4f Good To Yielding UR/9; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding 4/14 fig 82; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 1/15 fig 101
    DATA for: Best recent form figure 101, 15 lb above field average; Official rating 98, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 4 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Western Shores (hrs_65225398) | 5yo M | 158lb | OR 90 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/67) | headgear t | last run 32 days | form 565573 | MARKET 8.3% | 09:00 median 6.00 | Matchbook 15.50
    comment: Third last time out, Western Shores is winless in her last six and otherwise finished fifth or worse, though she has run over today's trip and returns after 32 days.
    DATA: model 4.0% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 3 Sep Kilbeggan Hurdle 19f Good To Yielding 5/8; 6 Oct Galway Hurdle 22.3f Yielding To Soft 7/7; 10 Nov Fairyhouse (IRE) Hurdle 20.5f Good To Yielding 3/10 fig 85
- The Eggler (hrs_51155958) | 5yo G | 159lb | OR 91 | draw 0 | jockey James Smith(3) | trainer Brian M McMahon (14d 0/0) | headgear - | last run 153 days | form 58P-16 | MARKET 5.3% | 09:00 median 13.00 | Matchbook 16.50
    DATA: model 8.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 May Sligo Hurdle 20f Good 1/16; 12 Jul Sligo Hurdle 20.5f Good 6/14
    DATA for: Has won at this trip or further
    DATA against: Returns from a 153-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Another Glendaars (hrs_41629490) | 7yo G | 161lb | OR 93 | draw 0 | jockey  | trainer W R Crawford (14d 0/0) | headgear - | last run 155 days | form 67/646 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 16.50
    comment: Another Glendaars is yet to win in his last five, with a sixth last time out and a fourth two starts back, and he returns after 155 days off.
    DATA: model 5.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 28 May Limerick Hurdle 19.9f Soft 6/9; 13 Jun Downpatrick Hurdle 21.8f Good 4/13; 10 Jul Kilbeggan Hurdle 24.8f Good 6/15
    DATA for: Last-run finishing speed +4.6% vs that field (finished strongly)
    DATA against: Returns from a 155-day break
- Western Opera (hrs_48922160) | 6yo M | 143lb | OR 75 | draw 0 | jockey  | trainer Kieran Callaghan (14d 0/1) | headgear t | last run 56 days | form P54640 | MARKET 4.6% | 09:00 median 15.00 | Matchbook 18.00
    comment: Western Opera is winless in her last six, with an unplaced effort last time out, a fourth, sixth, fourth and fifth before that, and a pulled up six starts back, while 56 days off the track and 143 lb add to the doubts.
    DATA: model 5.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 24 Jul Kilbeggan Hurdle 18.9f Good 6/16; 25 Sep Listowel Hurdle 22f Good To Yielding 4/14; 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 13/16
    DATA for: Carries 14 lb less than average
    DATA against: Official rating 75, 14 lb below field average
- Kinturk Nelson (hrs_50402422) | 7yo G | 161lb | OR 93 | draw 0 | jockey  | trainer Thomas Gibney (14d 0/2) | headgear - | last run 294 days | form 07337- | MARKET 4.1% | 09:00 median 17.00 | Matchbook 21.00
    comment: Winless in his last five, Kinturk Nelson was seventh last time out, though he was third two starts back and a third again three starts back, and he has run over today's trip and going before.
    DATA: model 8.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 12 Jan Punchestown Hurdle 19.3f Soft To Heavy 3/16; 21 Feb Fairyhouse Hurdle 20.2f Heavy 7/16
    DATA against: Last-run finishing speed -5.0% vs that field (faded); Returns from a 294-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Miss Mini Bee (hrs_38532732) | 7yo M | 168lb | OR 100 | draw 0 | jockey Eoghan Finegan(5) | trainer Patrick T Foley (14d 0/6) | headgear ht | last run 20 days | form 53P-39 | MARKET 4.0% | 09:00 median 17.00 | Matchbook 22.00
    comment: Miss Mini Bee is fresh enough after 20 days off and has finished third twice in her last five starts, the latest of those two starts back, while she has run over today's trip and on this going before.
    DATA: model 6.7% | style Held up (led 4% of runs) | runs in data 6 | last 3: 10 Apr Wexford Hurdle 20f Good To Yielding PU/14; 25 Oct Wexford (IRE) Hurdle 20.5f Soft 3/7 fig 91; 22 Nov Cork (IRE) Chase 21f Yielding To Soft 9/13
    DATA for: Best recent form figure 91, 5 lb above field average; Official rating 100, 11 lb above field average
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Carries 11 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Chesterbaylad (hrs_44690233) | 5yo G | 143lb | OR 75 | draw 0 | jockey Josh Williamson(3) | trainer Ms Helen P Markham (14d 0/0) | headgear - | last run 30 days | form 180703 | MARKET 3.9% | 09:00 median 15.00 | Matchbook 23.00
    comment: Chesterbaylad is hard to fancy after finishing unplaced, seventh and unplaced again before a third last time out, with his only win coming six starts back.
    DATA: model 2.9% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 7/16 fig 78; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 16/21; 12 Nov Thurles (IRE) Hurdle 16f Good 3/17 fig 78
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 78, 8 lb below field average; Official rating 75, 14 lb below field average
- Land Of Punt (hrs_50622390) | 5yo G | 162lb | OR 94 | draw 0 | jockey Conor Stone-Walsh | trainer Ian Patrick Donoghue (14d 0/7) | headgear t | last run 48 days | form 33-68P | MARKET 3.8% | 09:00 median 17.00 | Matchbook 25.00
    comment: The risk is a recent decline, ending with a pulled up last time out 48 days ago, while carrying 162 lb.
    DATA: model 7.0% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 15 May Aintree Hurdle 16.9f Good 6/10; 1 Oct Clonmel Hurdle 19.7f Good 8/16; 25 Oct Wexford (IRE) Hurdle 17f Soft PU/13
    DATA for: Official rating 94, 5 lb above field average
    DATA against: Poor recent finishing positions; Carries 5 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Wild As Fire (hrs_23218650) | 10yo G | 140lb | OR 72 | draw 0 | jockey Sarah Kavanagh(7) | trainer Edward Cawley (14d 1/3) | headgear p | last run 11 days | form 3/0P-3 | MARKET 3.7% | 09:00 median 17.00 | Matchbook 25.00
    comment: Winless in his last four, Wild As Fire was third last time out only 11 days ago, but a pulled up and an unplaced effort before that show inconsistency, and 140 lb is a stiff burden.
    DATA: model 2.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 1 Jan Tramore Chase 22.8f Soft PU/14; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 3/15 fig 75
    DATA for: Carries 17 lb less than average
    DATA against: Best recent form figure 75, 11 lb below field average; Official rating 72, 17 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Aged 10, older than most of this field
- Qaasid (hrs_22259580) | 8yo G | 167lb | OR 99 | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/3) | headgear p | last run 33 days | form -10P58 | MARKET 3.3% | 09:00 median 21.00 | Matchbook 26.00
    comment: Qaasid has run over today's trip and going before, and his last win came five starts back, though he has been well beaten since, with an eighth last time out and a fifth two starts back.
    DATA: model 4.4% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 2 Jul Limerick Hurdle 20f Good PU/14; 25 Oct Wexford (IRE) Hurdle 17f Soft 5/13 fig 93; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 8/22 fig 97
    DATA for: Best recent form figure 97, 11 lb above field average; Official rating 99, 10 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Lariat (hrs_15233379) | 10yo G | 146lb | OR 78 | draw 0 | jockey Brian Hayes | trainer Liam P Cusack (14d 0/1) | headgear tv | last run 17 days | form 9-PP02 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 44.00
    DATA: model 3.5% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 19 Sep Navan Hurdle 19f Good 12/16; 23 Oct Sligo (IRE) Hurdle 20.5f Yielding To Soft 2/12 fig 76; 25 Nov Dundalk (AW) (IRE) Flat 16f Standard 7/14 fig 32
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 76, 10 lb below field average; Official rating 78, 11 lb below field average; Pulled up in 2 of its last 4 jumps runs; Aged 10, older than most of this field
- Minority Interest (hrs_40767223) | 6yo G | 162lb | OR 94 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 1/22) | headgear p | last run 216 days | form 1805-0 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 42.00
    comment: Unplaced last time out and a fifth two starts back, this gelding's only win in his last five came five starts back, and he returns after 216 days off.
    DATA: model 5.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 7 Mar Gowran Park Hurdle 20f Heavy 10/13; 22 Mar Limerick Hurdle 16.2f Soft To Heavy 5/13; 10 May Cork Hurdle 19.2f Good 12/15
    DATA for: Official rating 94, 5 lb above field average
    DATA against: Last-run finishing speed -6.4% vs that field (faded); Carries 5 lb more than average; Returns from a 216-day break
- Grace's Legacy (hrs_54304397) | 4yo F | 151lb | OR 83 | draw 0 | jockey Jordan Gainford | trainer Cian Collins (14d 0/14) | headgear tb (1st time) | last run 35 days | form -7U63P | MARKET 1.9% | 09:00 median 34.00 | Matchbook 55.00
    comment: Pulled up last time out and winless in her last five, Grace's Legacy is hard to fancy, though a third two starts back shows some ability and she has run on today's going before.
    DATA: model 3.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 28 Sep Roscommon Hurdle 15.6f Good To Yielding 6/16; 8 Oct Tramore Hurdle 16f Yielding 3/8; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding PU/14
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Official rating 83, 6 lb below field average; Trainer 0 wins from 14 runs, last 14 days; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Whiskey Serenade (hrs_47620909) | 6yo M | 152lb | OR 84 | draw 0 | jockey Alex Harvey | trainer Thomas Coyle (14d 0/0) | headgear - | last run 25 days | form 276699 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 55.00
    comment: Whiskey Serenade has finished ninth in her last two outings, and a second six starts back is her best finish in that spell, though she has run over today's trip and returns after 25 days.
    DATA: model 3.4% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 26 Aug Bellewstown Hurdle 20.5f Good 6/16; 5 Oct Fairyhouse Hurdle 24f Good 9/14; 17 Nov Limerick (IRE) Hurdle 21f Heavy 9/14
    DATA against: Poor recent finishing positions
- Santa Paula (hrs_43859963) | 6yo M | 161lb | OR 93 | draw 0 | jockey Alix Balfe(7) | trainer Dermot A McLoughlin (14d 0/10) | headgear - | last run 35 days | form 033068 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 75.00
    comment: Santa Paula has been beaten in her last two, an eighth last time out and a sixth two starts back, though she was third four and five starts back, so she is yet to win in her last six.
    DATA: model 2.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 11 Sep Ballinrobe Hurdle 18f Good To Yielding 12/15; 9 Oct Downpatrick Hurdle 17.3f Good 6/9; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding 8/13
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions
- Albatala (hrs_30138073) | 7yo M | 163lb | OR 95 | draw 0 | jockey Dylan Kidd(7) | trainer John McConnell (14d 2/21) | headgear tp | last run 9 days | form 0/2U79 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 90.00
    comment: Albatala is yet to win in her last five outings and comes here on the back of a ninth and a seventh, though a second four starts back shows some ability.
    DATA: model 2.8% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 25 Oct Wexford (IRE) Hurdle 17f Soft UR/13; 17 Nov Limerick (IRE) Hurdle 16f Heavy 7/9; 3 Dec Thurles (IRE) Hurdle 16f Good To Yielding 9/15 fig 83
    DATA for: Official rating 95, 6 lb above field average
    DATA against: Recent figures 12 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average; Fell or unseated in 1 of its last 4 jumps runs

## 2:47 Fairyhouse | race_id rac_32307520726 | William Hill Challenge Series Handicap Hurdle (Div II)
Hurdle |  | 2m4f30y | going Yielding To Soft | Turf | 19 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Sheer Raz (hrs_46233635) | 6yo G | 164lb | OR 94 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/37) | headgear t | last run 27 days | form 35-37U | MARKET 14.8% | 09:00 median 4.33 | Matchbook 5.80 | CHECK (skip line 4.11)
    comment: Unseated last time out is the one concern, and he is yet to win in recent form.
    DATA: model 11.3% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 13 May Punchestown Hurdle 24f Good To Yielding 3/18; 31 May Kilbeggan Hurdle 19.1f Good To Yielding 7/14; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding UR/25
    DATA for: Official rating 94, 9 lb above field average
    DATA against: Carries 9 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Ballinaboola Gold (hrs_53328317) | 5yo M | 152lb | OR 75 | draw 0 | jockey  | trainer R Donohoe (14d 1/1) | headgear p | last run 4 days | form 95P131 | MARKET 11.7% | 09:00 median 5.00 | Matchbook 8.00
    comment: Ballinaboola Gold won last time out and has a winner three starts back too, with a third two starts back, and she has run over today's trip and going.
    DATA: model 4.0% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 7 Aug Wexford Hurdle 20.2f Good 5/14; 16 Aug Tramore Chase 15.6f Good To Yielding PU/8; 8 Dec Punchestown (IRE) Hurdle 24f Yielding 1/20 fig 78
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 78, 4 lb below field average; Official rating 75, 10 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Comanche Moon (hrs_41090917) | 6yo G | 162lb | OR 92 | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/11) | headgear - | last run 11 days | form 479-02 | MARKET 10.7% | 09:00 median 6.00 | Matchbook 8.20
    comment: Comanche Moon bounced back with a second last time out, just 11 days ago, and has run on today's going, but he's yet to win in his last five starts and carries 162 lb off an official mark of 92.
    DATA: model 9.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 16 Apr Limerick Hurdle 16.2f Soft To Heavy 9/14; 16 May Wexford Hurdle 17f Good To Yielding 12/14; 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 2/16 fig 94
    DATA for: Best recent form figure 94, 12 lb above field average; Official rating 92, 7 lb above field average
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 7 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Johnny Cakes (hrs_36970332) | 7yo G | 155lb | OR 85 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 1/22) | headgear p | last run 18 days | form 55-432 | MARKET 8.2% | 09:00 median 7.50 | Matchbook 11.50
    comment: Johnny Cakes arrives in a steady groove, second last time out, then a third two starts back, and he has run over today's trip and going before, though he is yet to win in his last five starts.
    DATA: model 3.6% | style Held up (led 4% of runs) | runs in data 6 | last 3: 23 Oct Sligo (IRE) Hurdle 25.5f Yielding To Soft 4/9 fig 83; 17 Nov Limerick (IRE) Hurdle 21f Heavy 3/10 fig 73; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 2/15 fig 84
    DATA for: Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Its Not Over Yet (hrs_34598151) | 7yo M | 165lb | OR 95 | draw 0 | jockey Alan O'Sullivan(5) | trainer Oliver McKiernan (14d 0/3) | headgear tb | last run 9 days | form 838533 | MARKET 7.9% | 09:00 median 8.00 | Matchbook 11.50
    DATA: model 4.5% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 3 Nov Fairyhouse (IRE) Hurdle 24f Good To Yielding 5/12 fig 92; 22 Nov Cork (IRE) Hurdle 24f Soft 3/16 fig 95; 3 Dec Thurles (IRE) Hurdle 22.5f Good To Yielding 3/16 fig 93
    DATA for: Best recent form figure 95, 13 lb above field average; Official rating 95, 10 lb above field average; Last-run finishing speed +3.9% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 10 lb more than average
- Leo Messy (hrs_62361250) | 6yo G | 150lb | OR 80 | draw 0 | jockey Harry Sexton(7) | trainer Thomas Gibney (14d 0/2) | headgear t | last run 27 days | form -83405 | MARKET 7.6% | 09:00 median 8.00 | Matchbook 12.00
    comment: He has run over today's trip and had 27 days to recover, but 150 lb is a hefty burden.
    DATA: model 9.8% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 19 Sep Navan Hurdle 19f Good 4/15; 13 Oct Punchestown Hurdle 20f Good 10/17; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 5/25 fig 67
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 67, 15 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights)
- Clonbury Court (hrs_61277328) | 4yo G | 151lb | OR 81 | draw 0 | jockey Donagh Meyler | trainer J P Dempsey (14d 0/0) | headgear p (1st time) | last run 27 days | form 00-079 | MARKET 6.3% | 09:00 median 11.00 | Matchbook 12.50
    comment: Clonbury Court is winless in his last five, beaten in all of them and coming off a ninth last time out and a seventh two starts back, so he is hard to fancy.
    DATA: model 3.1% | style Held up (led 4% of runs) | runs in data 7 | last 3: 23 Sep Listowel Hurdle 18.6f Good 14/18; 23 Oct Sligo (IRE) Hurdle 20.5f Yielding To Soft 7/12 fig 80; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 9/25
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Drumadeise (hrs_64036693) | 5yo M | 147lb | OR 77 | draw 0 | jockey Sean Cleary-Farrell(7) | trainer P Corkery (14d 0/1) | headgear p | last run 11 days | form 0U0254 | MARKET 6.2% | 09:00 median 11.00 | Matchbook 12.50
    comment: Winless in her last six, Drumadeise was fourth last time out, 11 days ago, and a fifth two starts back, so she is hard to fancy under 147 lb.
    DATA: model 6.3% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 26 Sep Listowel Hurdle 22f Good 2/17; 5 Oct Fairyhouse Hurdle 24f Good 5/14; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 4/16 fig 75
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 75, 7 lb below field average; Official rating 77, 8 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- G N Jefferson (hrs_62582520) | 5yo G | 161lb | OR 91 | draw 0 | jockey Alex Harvey | trainer John McConnell (14d 2/21) | headgear t | last run 60 days | form 096735 | MARKET 3.7% | 09:00 median 17.00 | Matchbook 24.00
    comment: G N Jefferson was fifth last time out and a third two starts back, yet he is winless in his last six and returns after 60 days off.
    DATA: model 6.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 9 Aug Downpatrick Hurdle 21.8f Good 7/7; 1 Oct Clonmel Hurdle 19.7f Good 3/16; 13 Oct Punchestown Hurdle 20f Good 5/17
    DATA for: Official rating 91, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Chosen Diamond (hrs_21614789) | 10yo G | 162lb | OR 92 | draw 0 | jockey Sean O'Keeffe | trainer Edward Cawley (14d 1/3) | headgear p | last run 270 days | form 8963P- | MARKET 3.6% | 09:00 median 15.00 | Matchbook 30.00
    comment: Chosen Diamond has been off 270 days and was pulled up last time out, but he was third two starts back and has run over today's trip and going before.
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 7 Feb Naas Hurdle 15.7f Soft To Heavy 6/12; 28 Feb Navan Hurdle 20f Heavy 3/7; 17 Mar Wexford Chase 19.5f Soft PU/16
    DATA for: Official rating 92, 7 lb above field average
    DATA against: Carries 7 lb more than average; Returns from a 270-day break; Pulled up in 1 of its last 3 jumps runs; Aged 10, older than most of this field
- Rebel Cowgirl (hrs_38002279) | 7yo M | 156lb | OR 86 | draw 0 | jockey Phillip Enright | trainer M A Cahill (14d 0/4) | headgear - | last run 11 days | form 3516-0 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 27.00
    comment: Rebel Cowgirl won three starts back but has been unplaced last time and a sixth two starts back since, though she's back quickly after 11 days and has run over today's trip and going.
    DATA: model 9.9% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 18 Feb Punchestown Hurdle 20.1f Soft 1/16; 16 Apr Limerick Hurdle 19.3f Soft To Heavy 6/14; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 10/16
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Booklight (hrs_41534836) | 4yo F | 166lb | OR 96 | draw 0 | jockey Sean Flanagan | trainer C A McBratney (14d 0/4) | headgear - | last run 27 days | form 740 | MARKET 3.1% | 09:00 median 17.00 | Matchbook 40.00
    comment: Booklight is winless in her last three, unplaced last time, a fourth two starts back and a seventh three runs ago, though 27 days since her last run is a sensible gap and she has run over today's trip.
    DATA: model 1.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 5 Oct Fairyhouse Hurdle 20f Good 7/10; 30 Oct Down Royal (IRE) Hurdle 22.5f Yielding 4/9 fig 93; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 14/17 fig 87
    DATA for: Best recent form figure 93, 11 lb above field average; Official rating 96, 11 lb above field average
    DATA against: Carries 11 lb more than average
- La Rocca Lass (hrs_41813891) | 6yo M | 142lb | OR 72 | draw 0 | jockey  | trainer Ian Patrick Donoghue (14d 0/7) | headgear t | last run 27 days | form 00-05P | MARKET 3.1% | 09:00 median 23.00 | Matchbook 29.00
    comment: La Rocca Lass is hard to fancy after being pulled up last time, with a fifth two starts back her best recent effort and three unplaced runs before that.
    DATA: model 6.0% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 7 Aug Wexford Hurdle 16.8f Good 10/14; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 5/15 fig 73; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding PU/25
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 73, 9 lb below field average; Official rating 72, 13 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Madame Masque (hrs_34253422) | 7yo M | 157lb | OR 87 | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 3/33) | headgear tb (1st time) | last run 18 days | form 00-050 | MARKET 2.6% | 09:00 median 21.00 | Matchbook 40.00
    comment: Madame Masque is winless in her last five, with a fifth two starts back the best of a lean recent run, though 18 days since her last outing keeps her fresh enough.
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 21 Jul Ballinrobe Hurdle 22.2f Good 11/15; 26 Oct Galway (IRE) Hurdle 24f Heavy 5/19 fig 82; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 15/15
    DATA for: First-time headgear
- Fox Walk (hrs_17389173130) | 5yo G | 164lb | OR 94 | draw 0 | jockey Conor Stone-Walsh | trainer Noel C. Kelly (14d 0/6) | headgear - | last run 39 days | form -13500 | MARKET 2.4% | 09:00 median 23.00 | Matchbook 50.00
    comment: Fox Walk has tailed off since a win five starts back, unplaced in his last two outings, and returns after 39 days carrying 164 lb off an official mark of 94.
    DATA: model 2.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 31 Aug Downpatrick Hurdle 17.8f Good 5/9; 19 Sep Navan Hurdle 15.8f Good 12/16; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 13/15 fig 82
    DATA for: Official rating 94, 9 lb above field average
    DATA against: Recent figures 12 lb below its current mark (looks high in the weights); Last-run finishing speed -2.4% vs that field (faded); Carries 9 lb more than average
- Catchyoulater (hrs_38449894) | 7yo G | 150lb | OR 80 | draw 0 | jockey  | trainer Edward Cawley (14d 1/3) | headgear - | last run 364 days | form P00/8- | MARKET 1.5% | 09:00 median 41.00 | Matchbook 80.00
    comment: Catchyoulater is hard to fancy, winless in his last four with an eighth last time out and a pulled up four starts back, and he returns after 364 days off.
    DATA: model 3.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 5 lb less than average
    DATA against: Returns from a 364-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Renard De Noir (hrs_38002384) | 8yo G | 142lb | OR 72 | draw 0 | jockey Peter Smithers(5) | trainer Ms Helen P Markham (14d 0/0) | headgear - | last run 18 days | form 0009/0 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 90.00
    comment: Renard De Noir has been unplaced in four of his last five, including last time out, but he has run on today's going and returns fresh after 18 days.
    DATA: model 1.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 12/15
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 72, 13 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Glendaars Crystal (hrs_64036707) | 5yo M | 145lb | OR 75 | draw 0 | jockey Patrick M O'Brien(5) | trainer Dermot A McLoughlin (14d 0/10) | headgear - | last run 64 days | form 709680 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 90.00
    comment: Glendaars Crystal is yet to win in her last six, with an eighth two starts back and a sixth three starts back the best of it, and she returns after 64 days off. Lightly raced on the evidence here, she looks open to improvement, though 145 lb is a notable burden.
    DATA: model 3.1% | style Held up (led 4% of runs) | runs in data 6 | last 3: 6 Aug Sligo Hurdle 17.9f Good 6/13; 18 Sep Downpatrick Hurdle 17.8f Good 8/12; 9 Oct Downpatrick Hurdle 21.8f Good 11/14
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 75, 10 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Fairy Meadow (hrs_49325780) | 9yo G | 157lb | OR 87 | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/3) | headgear ht | last run 18 days | form 038000 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    comment: Fairy Meadow has been unplaced in his last three starts and is yet to win in recent form, with a third five starts back his only podium finish, though he's fresh enough after 18 days off.
    DATA: model 1.4% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 10 Oct Fairyhouse Hurdle 16f Good 13/15; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 14/21; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 11/15
    DATA against: Poor recent finishing positions

## 3:22 Fairyhouse | race_id rac_32307522663 | Irish Stallion Farms EBF 4-Y-O Fillies Flat Race
NH Flat |  | 2m55y | going Yielding To Soft | Turf | 19 runners | rating band - | age 4yo
DATA pace: Lone leader - Bride Of Arainn is the only habitual front-runner and may be allowed an easy lead.
- Fleur Dino (hrs_17390032562) | 4yo F | 159lb | OR - | draw 0 | jockey Mr P. W. Mullins | trainer W. P. Mullins (14d 10/38) | headgear - | last run 133 days | form 2 | MARKET 46.9% | 09:00 median 1.50 | Matchbook 1.66
    DATA: model 16.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Aug Galway NH Flat 16.8f Good To Yielding 2/18
    DATA for: Trainer 26% wins (10/38), last 14 days; Last-run finishing speed +7.2% vs that field (finished strongly)
    DATA against: Returns from a 133-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Bride Of Arainn (hrs_17395154735) | 4yo F | 159lb | OR - | draw 0 | jockey Mr H C Swan | trainer Ian Patrick Donoghue (14d 0/7) | headgear - | last run 34 days | form 3 | MARKET 12.1% | 09:00 median 4.50 | Matchbook 8.80
    comment: Bride Of Arainn was third last time out and returns after 34 days, having run over today's trip before, though she remains yet to win in her last start and carries a hefty 159 lb.
    DATA: model 14.8% | style Leader (led 57% of runs) | runs in data 1 | last 3: 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 3/17 fig 96
    DATA for: Best recent form figure 96, 7 lb above field average; Pace: may get an uncontested lead
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Inner Bloom (hrs_17395477022) | 4yo F | 159lb | OR - | draw 0 | jockey Mr Finian Maguire | trainer M P Fogarty (14d 0/1) | headgear - | last run 27 days | form 6P-5 | MARKET 10.2% | 09:00 median 7.00 | Matchbook 7.80
    DATA: model 2.8% | style Unknown | runs in data 1 | last 3: 15 Nov Navan (IRE) NH Flat 16f Good To Yielding 5/8 fig 102
    DATA for: Best recent form figure 102, 13 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Brosna Daughter (hrs_17396889244) | 4yo F | 159lb | OR - | draw 0 | jockey Mr P A King(3) | trainer S G Carey (14d 0/2) | headgear - | last run - days | form - | MARKET 8.1% | 09:00 median 9.50 | Matchbook 9.80
    comment: Brosna Daughter is an unraced filly with no recorded form to go on, so she is wholly unexposed and open to plenty of improvement.
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Coffeemorninggirls (hrs_17393980317) | 4yo F | 159lb | OR - | draw 0 | jockey Mr J L Gleeson | trainer Paul Nolan (14d 0/14) | headgear - | last run 48 days | form 4 | MARKET 4.0% | 09:00 median 19.00 | Matchbook 19.50
    comment: The main risk is that she is yet to win in her recent form and has plenty of weight to carry.
    DATA: model 5.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Oct Wexford (IRE) Hurdle 20.5f Soft 4/11 fig 100
    DATA for: Best recent form figure 100, 11 lb above field average
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Lest Ye Forget (hrs_60343395) | 4yo F | 159lb | OR - | draw 0 | jockey Ms A Power(7) | trainer Patrick John Kiely (14d 0/1) | headgear - | last run 18 days | form 5-34 | MARKET 2.8% | 09:00 median 23.00 | Matchbook 32.00
    comment: Lest Ye Forget arrives fresh from an 18-day break, having finished fourth last time out and a third two starts back, and she has run over today's trip and going before. She is yet to win in her last three starts, and carrying 159 lb is the main risk.
    DATA: model 4.9% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 3 Jan Cork NH Flat 16f Yielding To Soft 5/9; 25 Oct Wexford (IRE) NH Flat 17.5f Soft 3/8 fig 95; 24 Nov Tramore (IRE) NH Flat 16f Soft To Heavy 4/12 fig 92
    DATA for: Best recent form figure 95, 6 lb above field average
- Nolans Fair Day (hrs_17394420463) | 4yo F | 159lb | OR - | draw 0 | jockey Mr D Doyle(5) | trainer Padraig Butler (14d 0/2) | headgear - | last run 48 days | form 4 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 48.00
    comment: Nolans Fair Day is hard to fancy, as the filly was only fourth last time out and is yet to win in her recent form, with 48 days off since.
    DATA: model 4.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Oct Galway (IRE) NH Flat 16f Soft 4/6 fig 87
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Kyleasha (hrs_17396891330) | 4yo F | 159lb | OR - | draw 0 | jockey Mr D O'Sullivan(7) | trainer P. A. Fahy (14d 2/6) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 41.00 | Matchbook 60.00
    comment: Kyleasha is an unexposed filly with no recorded form to go on, so she's open to improvement on debut. She carries 159 lb, and with nothing yet to judge her by, she's one to learn about rather than lean on.
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Fiery Robin (hrs_64295014) | 4yo F | 159lb | OR - | draw 0 | jockey Mr E P O'Brien(5) | trainer P. A. Fahy (14d 2/6) | headgear - | last run 34 days | form 0-0 | MARKET 1.4% | 09:00 median 81.00 | Matchbook 55.00
    comment: Fiery Robin is hard to fancy, unplaced in both recent starts and winless in that spell, and she carries a hefty 159 lb after 34 days off.
    DATA: model 4.5% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 2 May Punchestown NH Flat 16f Yielding 11/16; 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 10/17 fig 69
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Best recent form figure 69, 20 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Artofthepossible (hrs_17396888201) | 4yo F | 159lb | OR - | draw 0 | jockey Miss A B O'Connor | trainer A. McCann (14d 0/2) | headgear t (1st time) | last run - days | form - | MARKET 1.4% | 09:00 median 51.00 | Matchbook 85.00
    comment: Artofthepossible is unexposed on her debut, with no form to judge her by, so she is open to any amount of improvement. She carries 159 lb, and her first run should reveal plenty.
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Stary Stary Night (hrs_17396894459) | 4yo F | 159lb | OR - | draw 0 | jockey Mr A P Ryan(3) | trainer Aengus King (14d 0/1) | headgear - | last run - days | form - | MARKET 1.3% | 09:00 median 51.00 | Matchbook 90.00
    comment: Unraced and open to plenty of improvement, this filly makes her debut with no form to go on, so she is an unexposed sort whose ability is yet to be shown. She carries 159 lb.
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Steel Wishes (hrs_17396895502) | 4yo F | 159lb | OR - | draw 0 | jockey Mr Finn Tegetmeier(7) | trainer Miss Jennifer Anne Lynch (14d 0/2) | headgear - | last run - days | form - | MARKET 1.3% | 09:00 median 67.00 | Matchbook 75.00
    comment: Steel Wishes is unexposed with no recorded form to go on, so she arrives a blank canvas and open to improvement. She carries 159 lb, and there's no evidence yet on distance or ground.
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Euro Honey (hrs_17396890287) | 4yo F | 159lb | OR - | draw 0 | jockey Mr Oran McGill(5) | trainer Adrian Murray (14d 1/3) | headgear - | last run - days | form - | MARKET 1.2% | 09:00 median 51.00 | Matchbook 90.00
    comment: Euro Honey is an unexposed debutant with no recorded form to go on, so she is open to improvement from the outset. She carries 159 lb and is yet to win, so there is plenty still to learn about her.
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Orderoferyn (hrs_17396845438) | 4yo F | 159lb | OR - | draw 0 | jockey  | trainer Ian Patrick Donoghue (14d 0/7) | headgear - | last run 21 days | form 43 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 140.00
    comment: Lightly raced and unexposed, Orderoferyn has finished a third last time out and a fourth two starts back, so she's yet to win but showing signs she can improve. She returns after 21 days and carries 159 lb.
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Share A Dream (hrs_63202923) | 4yo F | 159lb | OR - | draw 0 | jockey  | trainer W. Harvey (14d 0/3) | headgear - | last run 17 days | form 0-6 | MARKET 1.2% | 09:00 median 81.00 | Matchbook 70.00
    comment: Sixth last time out and unplaced the start before, Share A Dream is yet to win in her last two starts, though she has run over today's trip and is fresh enough after 17 days.
    DATA: model 5.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 28 Apr Punchestown NH Flat 16.6f Yielding 17/19; 25 Nov Wetherby NH Flat 16f Good 6/9 fig 90
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Klass Ella (hrs_17395157864) | 4yo F | 159lb | OR - | draw 0 | jockey Mr Dara McGill(5) | trainer Ciaran Murphy (14d 0/6) | headgear - | last run 34 days | form 9 | MARKET 1.2% | 09:00 median 126.00 | Matchbook 65.00
    comment: Klass Ella is hard to fancy, having finished ninth last time out and yet to win in her recent form, and she carries 159 lb.
    DATA: model 3.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 9/17 fig 74
    DATA against: Best recent form figure 74, 15 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Oriental Coleen (hrs_17396893416) | 4yo F | 159lb | OR - | draw 0 | jockey Mr L P Shanahan(7) | trainer M G Quinn (14d 0/0) | headgear - | last run - days | form - | MARKET 0.9% | 09:00 median 67.00 | Matchbook 160.00
    comment: Oriental Coleen is an unraced filly with no form to assess, so she is a complete unknown and open to plenty of improvement. She carries 159 lb on what looks a debut, and there is nothing yet to separate her from the pack.
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Amal Angel (hrs_17395153692) | 4yo F | 159lb | OR - | draw 0 | jockey  | trainer Dermot A McLoughlin (14d 0/10) | headgear t (1st time) | last run 34 days | form 0 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 220.00
    comment: Lightly raced and unexposed, Amal Angel has only one recent run to go on, an unplaced effort last time out 34 days ago, so she is yet to win and open to improvement. She carries 159 lb here.
    DATA: model 2.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 16/17
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- A Chairde Go Leir (hrs_17390250549) | 4yo F | 159lb | OR - | draw 0 | jockey Mr J Costello(7) | trainer P. A. Fahy (14d 2/6) | headgear - | last run 18 days | form 8U8 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 240.00
    comment: Lightly raced and unexposed, A Chairde Go Leir has yet to win, finishing eighth last time out, after unseating two starts back and a eighth three starts back. Back within 18 days, the filly carries 159 lb and may have more to offer.
    DATA: model 1.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 16 Aug Tramore NH Flat 16.6f Good To Yielding 8/12; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding UR/11; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 8/10
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 2 jumps runs
