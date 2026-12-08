# Card review packet: Punchestown, 2026-12-08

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
{"meeting": "punchestown", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:30 Punchestown | race_id rac_32306968681 | Matchbook Betting Exchange Rated Novice Steeplechase
Chase |  | 2m75y | going Good To Yielding | Turf | 4 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Generous Risk (hrs_412693540) | 6yo G | 159lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/77) | headgear - | last run 35 days | form 612P-4 | MARKET 49.0% | 09:00 median 1.83 | Matchbook 1.98
    DATA: model 16.9% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 2/11; 29 Apr Punchestown Hurdle 23.9f Yielding PU/14; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 4/5 fig 111
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 4 jumps runs; First run over fences in our data
- Begorra Man (hrs_48290634) | 6yo G | 159lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/44) | headgear - | last run 43 days | form /222-6 | MARKET 30.1% | 09:00 median 3.00 | Matchbook 3.20
    DATA: model 33.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 21 Mar Navan Hurdle 16f Soft To Heavy 2/23; 29 Apr Punchestown Hurdle 19.3f Yielding 2/10; 26 Oct Galway (IRE) Chase 18f Heavy 6/7 fig 114
    DATA for: Good recent finishing positions
- Bokamsin (hrs_51091068) | 6yo G | 159lb | OR - | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 3/39) | headgear t | last run 17 days | form 5410-7 | MARKET 11.4% | 09:00 median 7.50 | Matchbook 9.00
    DATA: model 29.7% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 4 Mar Naas Hurdle 16f Soft To Heavy 1/7; 4 Apr Fairyhouse Hurdle 16f Yielding To Soft 16/18; 21 Nov Punchestown (IRE) Chase 19f Good To Yielding 7/18 fig 110
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 3 of its last 4 runs
- Tip Of The Wings (hrs_50433103) | 5yo G | 159lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 8/77) | headgear p | last run 17 days | form 612P-F | MARKET 9.5% | 09:00 median 9.00 | Matchbook 11.00
    DATA: model 19.9% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 4 Mar Naas Hurdle 16f Soft To Heavy 2/7; 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft PU/20; 21 Nov Punchestown (IRE) Chase 19f Good To Yielding F/18
    DATA against: Race comments mention jumping mistakes in 3 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs

## 12:00 Punchestown | race_id rac_32306970618 | Irish Stallion Farms EBF Beginners Steeplechase
Chase |  | 2m7f204y | going Good To Yielding | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Hens Tooth, Melbourne Shamrock). A fair, even gallop is most likely.
- Apache Tribe (hrs_47620965) | 6yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/77) | headgear - | last run 234 days | form /5111- | MARKET 37.2% | 09:00 median 2.25 | Matchbook 2.58
    comment: Three wins in his last four starts, including last time out, is a strong profile, and he has run on today's going before.
    DATA: model 35.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 10 Feb Ayr Hurdle 20.5f Soft 1/9; 18 Apr Ayr Hurdle 21.4f Heavy 1/8
    DATA for: Last-run finishing speed +7.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 234-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- You Proof (hrs_39699107) | 6yo G | 166lb | OR - | draw 0 | jockey Paul Townend | trainer Mr W. P. Mullins (14d 15/49) | headgear - | last run 221 days | form 5/175- | MARKET 27.6% | 09:00 median 3.25 | Matchbook 3.35
    comment: You Proof counts a win three starts back among his recent runs, and the gelding has slipped to a fifth and a seventh since, so the 221-day absence is the one concern.
    DATA: model 5.3% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 7/11; 1 May Punchestown Hurdle 20.6f Yielding 5/8
    DATA for: Trainer 31% wins (15/49), last 14 days
    DATA against: Returns from a 221-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Espresso Milan (hrs_47684980) | 6yo G | 166lb | OR - | draw 0 | jockey Danny Mullins | trainer Mr W. P. Mullins (14d 15/49) | headgear - | last run 223 days | form /110P- | MARKET 19.1% | 09:00 median 4.33 | Matchbook 5.10
    comment: Hard to fancy after being pulled up last time out and a long 223 days off, with an unplaced effort before that, though he won three and four starts back and the yard is in cracking form at 15 from 49 in the last 14 days.
    DATA: model 10.7% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 18 Jan Thurles Hurdle 22f Yielding 1/6; 13 Mar Cheltenham Hurdle 24f Good To Soft 12/22; 29 Apr Punchestown Hurdle 23.9f Yielding PU/14
    DATA for: Trainer 31% wins (15/49), last 14 days
    DATA against: Returns from a 223-day break; Race comments mention jumping mistakes in 3 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs; First run over fences in our data
- Kalypso'chance (hrs_41072668) | 6yo G | 166lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 8/77) | headgear - | last run 262 days | form /2143- | MARKET 7.7% | 09:00 median 11.00 | Matchbook 13.00
    comment: Kalypso'chance has been in the frame in three of his last four, with a third last time out and a win three starts back, and he has run over today's trip.
    DATA: model 12.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Mar Navan Hurdle 22.7f Soft To Heavy 3/5
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Returns from a 262-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Built By Ballymore (hrs_29842484) | 8yo G | 166lb | OR 124 | draw 0 | jockey Mark Walsh | trainer Martin Brassil (14d 0/3) | headgear tb | last run 262 days | form 493UP- | MARKET 3.9% | 09:00 median 21.00 | Matchbook 27.00
    DATA: model 19.8% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 15 Feb Punchestown Chase 27.3f Heavy 3/14; 8 Mar Naas Chase 24.8f Soft To Heavy UR/15; 21 Mar Navan Chase 23.7f Soft To Heavy PU/12
    DATA against: Returns from a 262-day break; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Melbourne Shamrock (hrs_38089303) | 7yo G | 166lb | OR - | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 1/8) | headgear - | last run 248 days | form 2410P- | MARKET 2.9% | 09:00 median 26.00 | Matchbook 40.00
    comment: The main risk is a 248-day absence after being pulled up last time out, with 166 lb to carry.
    DATA: model 8.5% | style Leader (led 43% of runs) | runs in data 4 | last 3: 22 Feb Naas Hurdle 23.1f Heavy 1/9; 12 Mar Cheltenham Hurdle 24f Good 20/24; 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft PU/20
    DATA against: Returns from a 248-day break; Pulled up in 1 of its last 4 jumps runs; First run over fences in our data
- Hens Tooth (hrs_34166720) | 8yo G | 166lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Mr W. P. Mullins (14d 15/49) | headgear - | last run 23 days | form 061P-6 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 75.00
    comment: A winner three starts back and a yard in form (15 from 49) offer some hope, but 166 lb is a big burden.
    DATA: model 7.7% | style Leader (led 79% of runs) | runs in data 4 | last 3: 28 Feb Navan Hurdle 22f Heavy 1/6; 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft PU/20; 15 Nov Navan (IRE) Chase 20.5f Yielding 6/8
    DATA for: Trainer 31% wins (15/49), last 14 days
    DATA against: Pulled up in 1 of its last 4 jumps runs

## 12:30 Punchestown | race_id rac_32306972555 | Matchbook Betting Exchange Mares Novice Hurdle (Listed)
Hurdle | Class 1 | 2m3f35y | going Good To Yielding | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Ash Hobbs (hrs_49974225) | 5yo M | 158lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 3/39) | headgear - | last run 39 days | form /54-11 | MARKET 46.5% | 09:00 median 1.83 | Matchbook 2.02
    DATA: model 20.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 31 Mar Limerick NH Flat 19f Soft 4/11; 10 Oct Fairyhouse Hurdle 16f Good 1/12; 30 Oct Down Royal (IRE) Hurdle 17f Good To Yielding 1/7 fig 126
    DATA for: Best recent form figure 126, 20 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly); Good recent finishing positions
- Wicked Pleasure (hrs_59928155) | 5yo M | 151lb | OR - | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 3/39) | headgear - | last run 47 days | form 33-41 | MARKET 19.6% | 09:00 median 4.33 | Matchbook 4.80
    DATA: model 19.7% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 14 Feb Gowran Park NH Flat 17f Heavy 3/7; 28 Sep Roscommon Hurdle 20.2f Good To Yielding 4/15; 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 1/12 fig 102
    DATA for: Last-run finishing speed +9.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Moonverrin (hrs_59186120) | 5yo M | 151lb | OR - | draw 0 | jockey Ricky Doyle | trainer Martin Hassett (14d 0/2) | headgear - | last run 16 days | form 2110-2 | MARKET 18.3% | 09:00 median 4.50 | Matchbook 5.20
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 1 Feb Leopardstown NH Flat 16f Heavy 1/9; 11 Mar Cheltenham NH Flat 16.4f Good 11/21; 22 Nov Cork (IRE) Hurdle 17f Soft 2/15 fig 107
    DATA for: Good recent finishing positions
- Brosna Queen (hrs_52451665) | 6yo M | 151lb | OR 112 | draw 0 | jockey Danny Mullins | trainer S G Carey (14d 0/2) | headgear - | last run 30 days | form -51850 | MARKET 6.7% | 09:00 median 11.00 | Matchbook 16.50
    DATA: model 9.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 20 Sep Listowel Hurdle 18.5f Good 8/18; 30 Oct Down Royal (IRE) Hurdle 17f Good To Yielding 5/7 fig 120; 8 Nov Naas (IRE) Hurdle 20f Good To Yielding 12/20 fig 107
    DATA for: Best recent form figure 120, 14 lb above field average; Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Born Believing (hrs_59429475) | 5yo M | 151lb | OR 108 | draw 0 | jockey J. J. Slevin | trainer Ms Claire O'Connell (14d 0/9) | headgear t | last run 12 days | form 15-535 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 22.00
    DATA: model 24.1% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 28 Sep Roscommon Hurdle 20.2f Good To Yielding 5/15; 5 Oct Fairyhouse Hurdle 20f Good 3/10; 26 Nov Thurles (IRE) Hurdle 16f Good 5/17 fig 96
    DATA for: Last-run finishing speed +5.4% vs that field (finished strongly)
    DATA against: Best recent form figure 96, 10 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Dedudefromhouston (hrs_60787713) | 5yo M | 151lb | OR - | draw 0 | jockey Sean Flanagan | trainer Colin Bowe (14d 0/1) | headgear - | last run 29 days | form 112-81 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 50.00
    DATA: model 9.3% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 7 May Wexford NH Flat 17f Good To Yielding 8/10; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 1/11 fig 94
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Best recent form figure 94, 12 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Look At You (hrs_63171325) | 4yo F | 151lb | OR - | draw 0 | jockey Philip Byrnes | trainer John F O'Neill (14d 0/0) | headgear - | last run 46 days | form 3-2 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 300.00
    DATA: model 5.5% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 31 Mar Limerick Hurdle 16f Soft 3/11; 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 2/13 fig 95
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 95, 11 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Becca Sommers (hrs_65068752) | 5yo M | 151lb | OR - | draw 0 | jockey Cian Quirke | trainer David Harry Kelly (14d 1/3) | headgear - | last run 194 days | form 4 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 380.00
    DATA: model 5.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 28 May Limerick Hurdle 19.9f Soft 4/15
    DATA against: Returns from a 194-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 1:00 Punchestown | race_id rac_32306974492 | Matchbook 50/50 Series Irish EBF Maiden Hurdle
Hurdle |  | 2m3f35y | going Good To Yielding | Turf | 17 runners | rating band - | age 4yo+
DATA pace: Lone leader - Boundfornowhere is the only habitual front-runner and may be allowed an easy lead.
- Lultimatom (hrs_51123772) | 5yo G | 166lb | OR - | draw 0 | jockey Paul Townend | trainer Mr W. P. Mullins (14d 15/49) | headgear - | last run 228 days | form 1/522- | MARKET 43.4% | 09:00 median 1.73 | Matchbook 1.86
    DATA: model 16.5% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 18 Jan Fakenham NH Flat 16f Good To Soft 2/4; 24 Apr Kilbeggan NH Flat 16.5f Good To Yielding 2/14
    DATA for: Trainer 31% wins (15/49), last 14 days; Last-run finishing speed +8.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 228-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Porthill (hrs_29735363) | 8yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer Mr W. P. Mullins (14d 15/49) | headgear - | last run 360 days | form 2/34- | MARKET 15.3% | 09:00 median 4.00 | Matchbook 6.80
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (15/49), last 14 days
    DATA against: Returns from a 360-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Cool Companion (hrs_17394715632) | 4yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/77) | headgear - | last run 213 days | form U | MARKET 15.0% | 09:00 median 5.00 | Matchbook 5.20
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 213-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Tamara Jane (hrs_53539654) | 6yo M | 159lb | OR - | draw 0 | jockey Eoin Staples(5) | trainer Jonathan Fogarty (14d 0/0) | headgear t | last run 96 days | form 51-343 | MARKET 6.6% | 09:00 median 8.50 | Matchbook 17.50
    DATA: model 15.6% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 16 May Wexford NH Flat 16f Good To Yielding 3/14; 1 Aug Galway NH Flat 16.8f Good To Yielding 4/18; 3 Sep Kilbeggan NH Flat 19f Good To Yielding 3/10
    DATA for: Good recent finishing positions
    DATA against: Returns from a 96-day break; First run over hurdles in our data
- Boundfornowhere (hrs_51831521) | 5yo G | 166lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 3/39) | headgear - | last run 246 days | form P/18- | MARKET 5.0% | 09:00 median 12.00 | Matchbook 21.00
    DATA: model 9.4% | style Leader (led 57% of runs) | runs in data 1 | last 3: 6 Apr Cork NH Flat 19f Good To Yielding 8/8
    DATA for: Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -18.5% vs that field (faded); Returns from a 246-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Easily Distracted (hrs_59645565) | 5yo M | 159lb | OR - | draw 0 | jockey Simon Torrens | trainer Patrick T Foley (14d 0/6) | headgear - | last run 330 days | form 43- | MARKET 3.6% | 09:00 median 21.00 | Matchbook 25.00
    DATA: model 7.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 12 Jan Punchestown NH Flat 16.2f Soft To Heavy 3/13
    DATA for: Last-run finishing speed +10.0% vs that field (finished strongly)
    DATA against: Returns from a 330-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Jetanna (hrs_17396661870) | 5yo G | 166lb | OR - | draw 0 | jockey Eoghan Finegan(5) | trainer Ciaran Murphy (14d 0/9) | headgear - | last run 38 days | form 1 | MARKET 3.1% | 09:00 median 21.00 | Matchbook 36.00
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Irragh (hrs_61718335) | 4yo G | 166lb | OR - | draw 0 | jockey James Smith(3) | trainer Gordon Elliott (14d 8/77) | headgear h | last run 17 days | form 0 | MARKET 1.0% | 09:00 median 126.00 | Matchbook 110.00
    DATA: model 3.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 10/22
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Dusty Mills (hrs_17395218358) | 6yo G | 166lb | OR - | draw 0 | jockey Cian Quirke | trainer Bernard Martin Crowley (14d 0/1) | headgear - | last run 16 days | form S2-48 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 140.00
    DATA: model 4.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 4/10 fig 89; 22 Nov Cork (IRE) Hurdle 17f Soft 8/15
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Haydens Star (hrs_63171696) | 4yo G | 166lb | OR - | draw 0 | jockey Ricky Doyle | trainer Eamon Courtney (14d 0/3) | headgear - | last run 12 days | form 6-6 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 140.00
    DATA: model 2.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 2 Apr Clonmel Hurdle 15.9f Soft 6/7; 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 6/18
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- West To Capri (hrs_17396354185) | 5yo G | 166lb | OR - | draw 0 | jockey J. J. Slevin | trainer P. A. Fahy (14d 2/4) | headgear - | last run 254 days | form PFP- | MARKET 0.9% | 09:00 median 126.00 | Matchbook 140.00
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 254-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Devonshire Bridge (hrs_17395463463) | 6yo M | 159lb | OR - | draw 0 | jockey Phillip Enright | trainer John E & Thomas Kiely (14d 0/1) | headgear - | last run - days | form - | MARKET 0.9% | 09:00 median 81.00 | Matchbook 180.00
    DATA: model 4.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Banada Breeze (hrs_17395898394) | 4yo F | 159lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Mrs Denise Foster (14d 0/1) | headgear - | last run 17 days | form 6 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 140.00
    DATA: model 3.6% | style Unknown | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 6/22 fig 89
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Dooks (hrs_63171682) | 4yo G | 166lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 8/77) | headgear - | last run 17 days | form 40-0 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 4.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 2 Apr Clonmel Hurdle 15.9f Soft 4/7; 28 Apr Punchestown NH Flat 16.6f Yielding 16/19; 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 11/22
- Blueys Unicorse (hrs_46913461) | 8yo G | 166lb | OR - | draw 0 | jockey Gavin Brouder | trainer D M Christie (14d 0/1) | headgear - | last run 3 days | form 1/20-0 | MARKET 0.7% | 09:00 median 151.00 | Matchbook 140.00
    DATA: model 3.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 10/26
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Aged 8, older than most of this field
- Port Mor (hrs_60561025) | 6yo G | 166lb | OR - | draw 0 | jockey Donagh Meyler | trainer Eoin Griffin (14d 0/2) | headgear t (1st time) | last run 331 days | form P- | MARKET 0.7% | 09:00 median 101.00 | Matchbook 180.00
    DATA: model 2.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Jan Punchestown Hurdle 16.6f Soft PU/20
    DATA for: First-time headgear
    DATA against: Returns from a 331-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- No Loose Ends (hrs_17392531590) | 5yo G | 166lb | OR - | draw 0 | jockey Tiernan Power Roche | trainer P. J. Rothwell (14d 2/28) | headgear - | last run 7 days | form P1-070 | MARKET 0.6% | 09:00 median 126.00 | Matchbook 200.00
    DATA: model 1.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 15/20; 8 Nov Naas (IRE) Hurdle 19f Good To Yielding 7/10; 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 11/14
    DATA against: Poor recent finishing positions

## 1:30 Punchestown | race_id rac_32306976429 | Matchbook Betting Exchange Hurdle
Hurdle |  | 2m156y | going Good To Yielding | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Blake (hrs_37275427) | 5yo G | 166lb | OR 139 | draw 0 | jockey Donagh Meyler | trainer Noel Meade (14d 2/15) | headgear p | last run 17 days | form 2F2-22 | MARKET 41.6% | 09:00 median 2.20 | Matchbook 2.26
    comment: Blake has finished second in three of his last four starts, including last time out, and comes here fresh from a 17-day break, having run over today's trip and going before.
    DATA: model 28.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 27 Sep Curragh Flat 16.8f Heavy 8/30; 30 Oct Down Royal (IRE) Hurdle 17f Good To Yielding 2/4 fig 133; 21 Nov Punchestown (IRE) Hurdle 16.5f Good To Yielding 2/4 fig 147
    DATA for: Best recent form figure 147, 25 lb above field average; Official rating 139, 16 lb above field average; Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Majolique (hrs_52896767) | 4yo F | 159lb | OR 131 | draw 0 | jockey Paul Townend | trainer Mr W. P. Mullins (14d 15/49) | headgear - | last run 220 days | form 135- | MARKET 36.0% | 09:00 median 2.50 | Matchbook 2.60
    comment: Majolique arrives with a win and a third in her last three starts, a fifth last time out the only blemish, and she has run over today's trip, while her trainer's 15 from 49 in the last fortnight adds weight to the case. The main risk is a 220-day absence, plus 159 lb on an official mark of 131.
    DATA: model 25.0% | style Held up (led 5% of runs) | runs in data 3 | last 3: 22 Feb Naas Hurdle 15.5f Heavy 1/5; 6 Apr Fairyhouse Hurdle 16f Yielding To Soft 3/9; 2 May Punchestown Hurdle 16f Yielding 5/12
    DATA for: Official rating 131, 8 lb above field average; Trainer 31% wins (15/49), last 14 days; Good recent finishing positions
    DATA against: Returns from a 220-day break; Pace: steady gallop likely, hard to come from off the pace
- Ebony King (hrs_53808846) | 5yo G | 166lb | OR 133 | draw 0 | jockey Cian Quirke | trainer A. Slattery (14d 0/8) | headgear - | last run 17 days | form 1F2-F3 | MARKET 17.8% | 09:00 median 4.33 | Matchbook 6.00
    comment: Ebony King booked a third last time out, 17 days ago, and has run over today's trip and going before, with a second three starts back and a win five starts back. Carrying 166 lb is a hefty burden, and two falls in his last five starts add jumping risk.
    DATA: model 11.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 25 Sep Listowel Flat 14f Good To Yielding 1/13; 3 Oct Gowran Park Hurdle 16.3f Good To Yielding F/5; 21 Nov Punchestown (IRE) Hurdle 16.5f Good To Yielding 3/4 fig 140
    DATA for: Best recent form figure 140, 18 lb above field average; Official rating 133, 10 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Fell or unseated in 1 of its last 3 jumps runs
- Lyrical Park (hrs_61276705) | 5yo G | 163lb | OR - | draw 0 | jockey Sean Flanagan | trainer Gerard Edmund O'Leary (14d 0/2) | headgear p | last run 31 days | form 40-081 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 70.00
    comment: Lyrical Park won last time out, which is a real positive, but an eighth and two unplaced efforts before that make him hard to fancy, and he carries 163 lb off a 31-day break.
    DATA: model 10.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 2 Oct Gowran Park Hurdle 16.4f Good 11/20; 17 Oct Limerick (IRE) Hurdle 19f Good To Yielding 8/18 fig 90; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 1/7 fig 112
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 112, 10 lb below field average
- Likealightswitch (hrs_53328261) | 5yo M | 159lb | OR 105 | draw 0 | jockey Harry Sexton(7) | trainer Adrian Sexton (14d 0/2) | headgear - | last run 16 days | form 10-404 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 100.00
    comment: Fourth last time out and a fourth three starts back, but unplaced in between and without a win since five starts back, so she is hard to fancy at 159 lb.
    DATA: model 10.8% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 2 Oct Gowran Park Hurdle 16.4f Good 4/6; 17 Oct Limerick (IRE) Hurdle 17f Good To Yielding 12/15; 22 Nov Punchestown (IRE) Hurdle 18f Good To Yielding 4/7 fig 110
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 110, 12 lb below field average; Official rating 105, 18 lb below field average
- Solsbury Hill (hrs_41090987) | 7yo G | 166lb | OR 109 | draw 0 | jockey Charlie O'Dwyer(3) | trainer Conor O'Dwyer (14d 0/0) | headgear t | last run 24 days | form 90-U60 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 180.00
    comment: The main risk is a winless recent run, with a sixth two starts back his best finish in his last five.
    DATA: model 11.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 30 Jun Wexford Chase 16f Good UR/13; 8 Aug Wexford Chase 15.5f Good 6/6; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 10/15 fig 101
    DATA against: Best recent form figure 101, 21 lb below field average; Official rating 109, 14 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Pink Sheet Pony (hrs_58065567) | 4yo F | 150lb | OR - | draw 0 | jockey Patrick M O'Brien(5) | trainer John G Carr (14d 0/0) | headgear - | last run 14 days | form 00 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 1000.00
    comment: Pink Sheet Pony is unexposed and yet to win, with two unplaced efforts in her last two starts, but she's back quickly after 14 days and may have more to offer. She carries 150 lb, and there's room for improvement.
    DATA: model 3.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 17/17; 24 Nov Tramore (IRE) Hurdle 16f Soft To Heavy 12/15
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 2:05 Punchestown | race_id rac_32306978366 | Connolly's RED MILLS Irish EBF Auction & Median Maiden Hurdle
Hurdle |  | 2m156y | going Good To Yielding | Turf | 8 runners | rating band - | age 4-5yo
DATA pace: Even - Two likely leaders (Payslip, She Was The One). A fair, even gallop is most likely.
- She Was The One (hrs_17390038820) | 4yo F | 159lb | OR - | draw 0 | jockey Daniel King | trainer Denis Gerard Hogan (14d 1/21) | headgear - | last run 12 days | form -32163 | MARKET 35.0% | 09:00 median 2.50 | Matchbook 2.54
    DATA: model 7.6% | style Leader (led 43% of runs) | runs in data 5 | last 3: 25 Sep Listowel NH Flat 16f Good To Yielding 1/14; 14 Nov Cheltenham NH Flat 16.5f Good 6/10 fig 105; 26 Nov Thurles (IRE) Hurdle 20f Good 3/16 fig 102
    DATA for: Best recent form figure 105, 10 lb above field average; Last-run finishing speed +7.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Dawn Cassidy (hrs_17396663956) | 4yo F | 159lb | OR - | draw 0 | jockey Brian Hayes | trainer Mr W. P. Mullins (14d 15/49) | headgear - | last run - days | form - | MARKET 23.7% | 09:00 median 3.25 | Matchbook 4.20
    DATA: model 9.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (15/49), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Dunleer Crystal (hrs_57071763) | 5yo G | 166lb | OR 109 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/77) | headgear - | last run 12 days | form 233P-7 | MARKET 18.8% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 16.8% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 10 Apr Wexford Hurdle 20f Good To Yielding 3/8; 29 Apr Punchestown Hurdle 19.3f Yielding PU/14; 26 Nov Thurles (IRE) Hurdle 20f Good 7/16 fig 99
    DATA for: Best recent form figure 99, 4 lb above field average
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Mastertown Miss (hrs_63171717) | 4yo F | 159lb | OR 96 | draw 0 | jockey Cian Quirke | trainer David Harry Kelly (14d 1/3) | headgear - | last run 14 days | form 8-443P | MARKET 9.9% | 09:00 median 8.50 | Matchbook 9.40
    DATA: model 25.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 11 Sep Ballinrobe Hurdle 18f Good To Yielding 4/15; 4 Oct Killarney Hurdle 17f Good 3/8; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy PU/10
    DATA against: Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Payslip (hrs_59186337) | 5yo M | 159lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/44) | headgear - | last run 44 days | form 22-27 | MARKET 9.1% | 09:00 median 8.00 | Matchbook 14.00
    DATA: model 15.5% | style Leader (led 38% of runs) | runs in data 2 | last 3: 14 Jul Downpatrick NH Flat 18.8f Good 2/10; 25 Oct Wexford (IRE) NH Flat 17.5f Soft 7/8
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Kilbunny Crossbite (hrs_17396662913) | 4yo F | 159lb | OR - | draw 0 | jockey Danny Mullins | trainer Richard J O'Hara (14d 0/0) | headgear - | last run 17 days | form P-P | MARKET 1.8% | 09:00 median 34.00 | Matchbook 100.00
    DATA: model 9.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Thats It Now (hrs_17396367744) | 4yo G | 166lb | OR - | draw 0 | jockey Phillip Enright | trainer Philip M Byrne (14d 0/0) | headgear - | last run - days | form - | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Cant Stopthe Clock (hrs_17394810545) | 5yo M | 159lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Edward F Power (14d 1/4) | headgear h | last run 10 days | form 70 | MARKET 0.7% | 09:00 median 126.00 | Matchbook 180.00
    DATA: model 6.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 31 Oct Down Royal (IRE) NH Flat 17f Good 7/14 fig 81; 28 Nov Fairyhouse (IRE) NH Flat 16f Yielding 10/11
    DATA against: Best recent form figure 81, 14 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data

## 2:40 Punchestown | race_id rac_32307294097 | Overround Live, Brought To You By Matchbook Handicap Hurdle (Div I)
Hurdle |  | 3m23y | going Good To Yielding | Turf | 20 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Gatehouse Boy is the only habitual front-runner and may be allowed an easy lead.
- Welcome Aboard (hrs_49325955) | 6yo G | 160lb | OR 92 | draw 0 | jockey Simon Torrens | trainer Aidan Anthony Howard (14d 0/3) | headgear t | last run 316 days | form 0/397- | MARKET 17.8% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    comment: Welcome Aboard has been without a win in his last four, with a seventh last time out and a ninth two starts back, and he returns after 316 days off. He has run over today's trip and going and a third three starts back shows some ability, but 160 lb is a big burden.
    DATA: model 7.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 26 Jan Punchestown Hurdle 23f Heavy 7/13
    DATA against: Returns from a 316-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Trixaboutmaisie (hrs_56961576) | 5yo M | 151lb | OR 83 | draw 0 | jockey Alan O'Sullivan(5) | trainer Colin Bowe (14d 0/1) | headgear - | last run 29 days | form 0-7020 | MARKET 9.5% | 09:00 median 7.00 | Matchbook 9.20
    comment: Winless in her last five and unplaced last time out, Trixaboutmaisie is hard to fancy, though a second two starts back shows she can bridge the gap, and she has run over today's trip and going.
    DATA: model 6.9% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 23 Jul Wexford Hurdle 24f Good 11/14; 13 Oct Punchestown Hurdle 20f Good 2/17; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 11/22 fig 77
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 77, 6 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 83, 6 lb below field average; Race comments mention jumping mistakes in 4 of its last 4 runs
- Beeverstown Boy (hrs_17393180336) | 6yo G | 166lb | OR 98 | draw 0 | jockey Paddy Cody(7) | trainer M A Cahill (14d 0/3) | headgear - | last run 26 days | form 633 | MARKET 8.6% | 09:00 median 8.00 | Matchbook 9.60
    comment: Beeverstown Boy arrives in decent heart, third last time out and a third two starts back, and he has run on today's going before after a 26-day break. Yet to win in his last three, he carries 166 lb off 98, which is the main risk.
    DATA: model 10.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 6/17; 23 Oct Sligo (IRE) Hurdle 20.5f Yielding 3/9 fig 98; 12 Nov Thurles (IRE) Hurdle 20f Good 3/11 fig 90
    DATA for: Best recent form figure 98, 15 lb above field average; Official rating 98, 10 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs
- Lost Features (hrs_46903234) | 6yo M | 149lb | OR 81 | draw 0 | jockey Philip Donovan | trainer Darren Collins (14d 0/0) | headgear - | last run 39 days | form 8P5031 | MARKET 8.5% | 09:00 median 8.00 | Matchbook 9.80
    comment: She has run over today's trip and going, which helps, yet the weight looks a big ask.
    DATA: model 5.0% | style Held up (led 3% of runs) | runs in data 8 | last 3: 10 Aug Ballinrobe Hurdle 22.5f Good 15/16; 8 Oct Tramore Hurdle 20.3f Yielding 3/7; 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 1/20 fig 75
    DATA for: Last-run finishing speed +5.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 75, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 81, 8 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Bridge View Star (hrs_56590926) | 6yo G | 161lb | OR 93 | draw 0 | jockey Philip Byrnes | trainer W J O'Doherty (14d 0/0) | headgear - | last run 21 days | form 46-U04 | MARKET 6.3% | 09:00 median 11.00 | Matchbook 14.00
    comment: Fourth last time out and a fourth five starts back show Bridge View Star is competitive, and he has run on today's going, but he is yet to win in his last five and unseated three starts back.
    DATA: model 4.7% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 7 Sep Galway Hurdle 16.7f Yielding UR/20; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 12/21 fig 83; 17 Nov Limerick (IRE) Hurdle 21f Heavy 4/14 fig 87
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Fell or unseated in 1 of its last 3 jumps runs
- Lummi Island (hrs_35650293) | 8yo G | 155lb | OR 87 | draw 0 | jockey Eoin Staples(5) | trainer Michael Roche (14d 0/1) | headgear p | last run 68 days | form 8554-8 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 13.50
    comment: Lummi Island is winless in his last five, finishing eighth last time out and fourth two starts back, though he has run over today's trip and going before.
    DATA: model 2.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 1 Oct Clonmel Hurdle 22.8f Good 8/15
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Pacy Macie (hrs_60343493) | 5yo M | 151lb | OR 83 | draw 0 | jockey Mr B J Walsh(7) | trainer Barry John Walsh (14d 0/2) | headgear - | last run 26 days | form -36573 | MARKET 5.5% | 09:00 median 10.00 | Matchbook 20.00
    comment: Pacy Macie is winless in her last five, though a third last time out and a third five starts back show she can get involved; a seventh and a sixth in between make her hard to trust.
    DATA: model 2.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 28 Aug Wexford Hurdle 24.2f Yielding 5/12; 19 Sep Navan Hurdle 21f Good 7/15; 12 Nov Thurles (IRE) Hurdle 23f Good 3/7 fig 78
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 78, 5 lb below field average; Official rating 83, 6 lb below field average
- Westandtogether (hrs_41325165) | 6yo M | 162lb | OR 94 | draw 0 | jockey Conor Stone-Walsh | trainer Mrs Denise Foster (14d 0/1) | headgear - | last run 252 days | form /0518- | MARKET 5.4% | 09:00 median 12.00 | Matchbook 17.00
    comment: Westandtogether won two starts back but was only eighth last time out, and she returns after 252 days off with 162 lb to carry.
    DATA: model 9.6% | style Held up (led 4% of runs) | runs in data 3 | last 3: 26 Jan Punchestown Hurdle 19f Heavy 5/16; 8 Feb Navan Hurdle 21.8f Heavy 1/11; 31 Mar Limerick Hurdle 21.3f Soft 8/14
    DATA for: Official rating 94, 6 lb above field average
    DATA against: Carries 6 lb more than average; Returns from a 252-day break
- Aine's Lad (hrs_39698960) | 7yo G | 168lb | OR 100 | draw 0 | jockey James Smith(3) | trainer Matthew J Smith (14d 0/1) | headgear - | last run 182 days | form 0213-0 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 15.50
    comment: Aine's Lad has a winner three starts back and a third two starts back to his name, and he has run over today's trip and going, but he was unplaced last time out and returns after 182 days off.
    DATA: model 10.3% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 5 Feb Thurles Hurdle 22.9f Soft 1/17; 21 Feb Fairyhouse Chase 23.8f Heavy 3/13; 9 Jun Sligo Hurdle 25.8f Yielding 12/16
    DATA for: Official rating 100, 12 lb above field average; Good recent finishing positions
    DATA against: Carries 12 lb more than average; Returns from a 182-day break
- Sights Unseen (hrs_41750702) | 7yo M | 166lb | OR 98 | draw 0 | jockey Alix Balfe(7) | trainer Dermot A McLoughlin (14d 0/10) | headgear p | last run 39 days | form 500-48 | MARKET 3.9% | 09:00 median 17.00 | Matchbook 23.00
    comment: The risk is a poor recent return, with an eighth last time out and yet to win in her last five starts.
    DATA: model 4.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Jan Fairyhouse Hurdle 26f Yielding 10/17; 5 Oct Fairyhouse Hurdle 24f Good 4/13; 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 8/20 fig 95
    DATA for: Best recent form figure 95, 12 lb above field average; Official rating 98, 10 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 10 lb more than average
- Miss Bella Vista (hrs_55545532) | 5yo M | 140lb | OR 72 | draw 0 | jockey Patrick M O'Brien(5) | trainer Dermot A McLoughlin (14d 0/10) | headgear - | last run 35 days | form 0900-6 | MARKET 3.9% | 09:00 median 17.00 | Matchbook 23.00
    comment: Miss Bella Vista is winless in her last five, with a sixth last time out her best finish in that run and nothing but unplaced efforts and a ninth behind it.
    DATA: model 3.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 6/15 fig 71
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 71, 12 lb below field average; Official rating 72, 16 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Gatehouse Boy (hrs_49389228) | 6yo G | 162lb | OR 94 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/28) | headgear b (1st time) | last run 23 days | form 0P-50P | MARKET 3.5% | 09:00 median 19.00 | Matchbook 30.00
    DATA: model 5.0% | style Leader (led 38% of runs) | runs in data 3 | last 3: 25 Sep Listowel Hurdle 18.6f Good To Yielding 5/14; 13 Oct Punchestown Hurdle 20f Good 11/17; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding PU/25
    DATA for: Official rating 94, 6 lb above field average; First-time headgear; Pace: may get an uncontested lead
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 3 jumps runs
- Solar Generation (hrs_58565444) | 5yo G | 159lb | OR 91 | draw 0 | jockey Phillip Enright | trainer Mark Michael McNiff (14d 0/3) | headgear t | last run 46 days | form 00-5P7 | MARKET 3.0% | 09:00 median 21.00 | Matchbook 30.00
    comment: Solar Generation is winless in his last five, with a seventh last time out and a pulled up two starts back, so he is hard to fancy after 46 days off.
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 4 | last 3: 15 May Kilbeggan Hurdle 15.7f Good 5/14; 21 Aug Kilbeggan Hurdle 18.9f Good To Yielding PU/15; 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 7/12 fig 80
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 4 jumps runs
- Allroadsleadtorome (hrs_59895731) | 5yo G | 155lb | OR 87 | draw 0 | jockey Alex Harvey | trainer John McConnell (14d 1/20) | headgear p (1st time) | last run 34 days | form -57997 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 34.00
    comment: Allroadsleadtorome is winless in his last five, finishing seventh last time out and a ninth two starts back, and he returns after 34 days with a trainer struggling at 1/20.
    DATA: model 2.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 14 Jun Downpatrick Hurdle 18.8f Good 9/14; 4 Jul Bellewstown Hurdle 17.2f Good 9/16; 4 Nov Wexford (IRE) Hurdle 20f Yielding 7/13
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -3.3% vs that field (faded); Poor recent finishing positions
- Jacenry (hrs_34652751) | 7yo G | 155lb | OR 87 | draw 0 | jockey Carl Millar(5) | trainer W. Harvey (14d 0/4) | headgear - | last run 13 days | form 27FP/0 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 40.00
    comment: Jacenry has been out of sorts lately, unplaced last time, pulled up two starts back and a faller three starts back, though a second five starts back shows he has ability.
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Nov Wetherby Hurdle 24f Good 10/12 fig 88
    DATA for: Best recent form figure 88, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Esticky End (hrs_21686623) | 8yo G | 155lb | OR 87 | draw 0 | jockey Dylan Robinson | trainer Tom McGuinness (14d 0/2) | headgear - | last run 5 days | form 110PP8 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 38.00
    comment: Esticky End is hard to fancy after finishing eighth last time out and being pulled up in his two runs before that, and he's back quickly after only five days.
    DATA: model 2.6% | style Held up (led 5% of runs) | runs in data 11 | last 3: 12 Nov Thurles (IRE) Chase 21.5f Good PU/15; 25 Nov Dundalk (AW) (IRE) Flat 16f Standard RR/14; 3 Dec Thurles (IRE) Hurdle 16f Good To Yielding 8/15 fig 78
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly)
    DATA against: Best recent form figure 78, 5 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pulled up in 2 of its last 5 jumps runs
- Orinoco Walk (hrs_53359691) | 8yo M | 148lb | OR 80 | draw 0 | jockey Brian Barry(7) | trainer Riceal Dunne (14d 0/2) | headgear - | last run 23 days | form 90-0P8 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 50.00
    comment: Winless in her last five, Orinoco Walk was eighth last time out and pulled up two starts back, though a 23-day break and experience over today's trip and going are in her favour.
    DATA: model 3.5% | style Held up (led 5% of runs) | runs in data 7 | last 3: 10 May Cork Hurdle 24.4f Good 10/21; 27 May Wexford Hurdle 24f Good To Yielding PU/14; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 8/25
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 80, 8 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Kalsman (hrs_30541336) | 8yo G | 163lb | OR 95 | draw 0 | jockey Mr E P Powell(7) | trainer Liam Lennon (14d 0/0) | headgear h | last run 29 days | form 24P480 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 65.00
    comment: The risk is a winless last six starts, including an unplaced effort last time out, under a hefty 163 lb.
    DATA: model 4.1% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 9 Oct Downpatrick Chase 19.5f Good 4/8; 30 Oct Down Royal (IRE) Chase 16.5f Good To Yielding 8/9 fig 83; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 12/22 fig 89
    DATA for: Best recent form figure 89, 6 lb above field average; Official rating 95, 6 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Imperial Tune (hrs_23332603) | 10yo G | 147lb | OR 79 | draw 0 | jockey Danny Power(7) | trainer Liam Casey (14d 0/0) | headgear - | last run 43 days | form 98-0FP | MARKET 1.2% | 09:00 median 67.00 | Matchbook 85.00
    DATA: model 3.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 10 May Cork Hurdle 24.4f Good 11/21; 15 Jun Kilbeggan Hurdle 24.5f Good F/14; 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 79, 10 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs; Aged 10, older than most of this field
- Hurricane Bailey (hrs_38649695) | 7yo M | 157lb | OR 89 | draw 0 | jockey Paddy Hanlon(3) | trainer E Sheehy (14d 0/2) | headgear - | last run 522 days | form 75P/0- | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    comment: Winless in her last four, Hurricane Bailey has a fifth and a seventh to show from three and four starts back, but was pulled up two runs ago, was unplaced last time and returns after 522 days off.
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 522-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 3:15 Punchestown | race_id rac_32306980303 | Overround Live, Brought To You By Matchbook Handicap Hurdle (Div II)
Hurdle |  | 3m23y | going Good To Yielding | Turf | 20 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Plain Or Battered is the only habitual front-runner and may be allowed an easy lead.
- Stay Hopeful (hrs_46483024) | 6yo G | 145lb | OR 77 | draw 0 | jockey Phillip Enright | trainer Cian Collins (14d 0/16) | headgear v | last run 49 days | form 673122 | MARKET 13.8% | 09:00 median 5.50 | Matchbook 5.80 | CHECK (skip line 5.22)
    comment: Stay Hopeful arrives in cracking recent form, second last time out, another second two starts back and a win three starts back, and he has run over today's trip and going.
    DATA: model 10.4% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 2 Oct Hexham Chase 24.2f Good 1/7; 18 Oct Sedgefield Chase 21f Good 2/7 fig 80; 20 Oct Hexham Chase 24f Good 2/8 fig 82
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 82, 5 lb below field average; Official rating 77, 7 lb below field average; Trainer 0 wins from 16 runs, last 14 days; Race comments mention jumping mistakes in 3 of its last 5 runs
- Westin Pimpernel (hrs_61911556) | 4yo F | 151lb | OR 84 | draw 0 | jockey Josh Williamson(3) | trainer Gordon Elliott (14d 8/77) | headgear p (1st time) | last run 29 days | form 00-P51 | MARKET 12.7% | 09:00 median 4.50 | Matchbook 8.00
    comment: Won last time out, a fine reminder of her ability, but she was pulled up and unplaced in two of the three runs before that, and carrying 151 lb off 84 with a 29-day break makes her hard to fancy.
    DATA: model 4.9% | style Held up (led 3% of runs) | runs in data 7 | last 3: 31 May Kilbeggan Hurdle 19.1f Good To Yielding PU/14; 13 Oct Punchestown Hurdle 20f Good 5/15; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 1/22 fig 81
    DATA for: Last-run finishing speed +3.8% vs that field (finished strongly); First-time headgear
    DATA against: Best recent form figure 81, 6 lb below field average; Pulled up in 1 of its last 5 jumps runs
- The Ducks Walk (hrs_48853973) | 8yo G | 160lb | OR 92 | draw 0 | jockey Miss Ella Herbison(7) | trainer N Dooly (14d 0/1) | headgear - | last run 14 days | form 601623 | MARKET 10.6% | 09:00 median 7.00 | Matchbook 7.80
    comment: Third last time out and a second two starts back suggest The Ducks Walk is in decent shape, and he's fresh from a 14-day break, having run over today's trip and on this going before.
    DATA: model 11.1% | style Held up (led 4% of runs) | runs in data 10 | last 3: 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 6/20 fig 85; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 2/22 fig 91; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 3/15 fig 90
    DATA for: Best recent form figure 91, 4 lb above field average; Official rating 92, 8 lb above field average; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Lady Felicia (hrs_64590666) | 5yo M | 161lb | OR 93 | draw 0 | jockey Simon Torrens | trainer Aidan Anthony Howard (14d 0/3) | headgear tp (1st time) | last run 67 days | form 4544 | MARKET 8.1% | 09:00 median 8.50 | Matchbook 10.50
    comment: Lady Felicia has finished fourth, fourth, fifth and fourth in her last four starts, so she is consistent but yet to win, and she returns after 67 days off. She has run over today's trip and going, though 161 lb is a stiff burden off an official mark of 93.
    DATA: model 6.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 21 Jul Ballinrobe Hurdle 17.4f Good 5/13; 21 Aug Kilbeggan Hurdle 24.8f Good To Yielding 4/8; 2 Oct Gowran Park Hurdle 20.2f Good 4/13
    DATA for: Official rating 93, 9 lb above field average; First-time headgear
    DATA against: Carries 9 lb more than average
- Smackwater Jack (hrs_13397748) | 12yo G | 168lb | OR 100 | draw 0 | jockey Conor Stone-Walsh | trainer Mrs Denise Foster (14d 0/1) | headgear - | last run 35 days | form 299182 | MARKET 6.8% | 09:00 median 10.00 | Matchbook 14.50
    comment: Smackwater Jack finished second last time out and was a winner three starts back, so he arrives in decent nick after 35 days off, and he has run over today's trip and on the going before. Top weight of 168 lb is the one reservation.
    DATA: model 8.3% | style Prominent (led 23% of runs) | runs in data 13 | last 3: 5 Oct Fairyhouse Hurdle 24f Good 1/13; 13 Oct Punchestown Hurdle 23.4f Good 8/18; 3 Nov Fairyhouse (IRE) Hurdle 24f Good To Yielding 2/12 fig 98
    DATA for: Best recent form figure 98, 11 lb above field average; Official rating 100, 16 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 16 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Aged 12, older than most of this field
- Ballinaboola Gold (hrs_53328317) | 5yo M | 143lb | OR 75 | draw 0 | jockey Alan O'Sullivan(5) | trainer R Donohoe (14d 1/2) | headgear p | last run 9 days | form 795P13 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 11.50
    comment: She has run over today's trip and going, and is back quickly after nine days off.
    DATA: model 6.2% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 23 Jul Wexford Hurdle 24f Good 9/14; 7 Aug Wexford Hurdle 20.2f Good 5/14; 16 Aug Tramore Chase 15.6f Good To Yielding PU/8
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 75, 9 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Cosmo Renfro (hrs_31055444) | 9yo G | 159lb | OR 91 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/44) | headgear - | last run 327 days | form PP2P3- | MARKET 6.1% | 09:00 median 13.00 | Matchbook 13.00
    comment: The risk is a 327-day absence, plus three pulled-up efforts in his last five.
    DATA: model 8.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 15 Jan Fairyhouse Hurdle 20f Soft 3/15
    DATA for: Official rating 91, 7 lb above field average; Last-run finishing speed +5.0% vs that field (finished strongly)
    DATA against: Carries 7 lb more than average; Returns from a 327-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Mellem (hrs_45598483) | 7yo G | 153lb | OR 85 | draw 0 | jockey Thomas O'Connor(7) | trainer Mark Fahey (14d 0/8) | headgear - | last run 21 days | form 40-75P | MARKET 5.4% | 09:00 median 13.00 | Matchbook 16.00
    comment: Pulled up last time out and winless in his last five, Mellem needs a bounce back, though a fifth two starts back shows he's not hopeless, and he has run over today's trip and going.
    DATA: model 5.2% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 13 Oct Punchestown Hurdle 20f Good 7/15; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 5/22 fig 86; 17 Nov Limerick (IRE) Hurdle 21f Heavy PU/10
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pulled up in 1 of its last 3 jumps runs
- Blackwater Soldier (hrs_29735811) | 9yo G | 151lb | OR 83 | draw 0 | jockey Jordan Gainford | trainer David Richard Barry (14d 0/0) | headgear p (1st time) | last run 52 days | form 09/820 | MARKET 5.0% | 09:00 median 13.00 | Matchbook 17.50
    comment: Blackwater Soldier is yet to win in his last five, though a second two starts back shows he has some ability, and he has run on today's going before.
    DATA: model 7.0% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 24 Aug Ballinrobe Hurdle 22.3f Good 8/16; 4 Oct Killarney Hurdle 22.8f Good To Yielding 2/13; 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 13/18
    DATA for: First-time headgear
- Burning Like Fire (hrs_17389186689) | 4yo F | 167lb | OR 100 | draw 0 | jockey Eoin Staples(5) | trainer Denis Gerard Hogan (14d 1/21) | headgear - | last run 21 days | form 3-0024 | MARKET 4.7% | 09:00 median 11.00 | Matchbook 32.00
    DATA: model 2.5% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 28 Aug Wexford Hurdle 24.2f Yielding 10/12; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 2/14 fig 99; 17 Nov Limerick (IRE) Hurdle 16f Heavy 4/12 fig 100
    DATA for: Best recent form figure 100, 13 lb above field average; Official rating 100, 16 lb above field average
    DATA against: Carries 15 lb more than average
- Plain Or Battered (hrs_28400505) | 9yo G | 158lb | OR 90 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/28) | headgear b | last run 206 days | form 6322-P | MARKET 3.7% | 09:00 median 17.00 | Matchbook 28.00
    DATA: model 6.9% | style Leader (led 23% of runs) | runs in data 6 | last 3: 26 Mar Clonmel Chase 23.6f Soft 2/14; 24 Apr Kilbeggan Hurdle 24.7f Good To Yielding 2/16; 16 May Wexford Chase 25.5f Good To Yielding PU/11
    DATA for: Official rating 90, 6 lb above field average; Pace: may get an uncontested lead
    DATA against: Carries 6 lb more than average; Returns from a 206-day break; Pulled up in 1 of its last 5 jumps runs
- Wolfhill (hrs_36416443) | 8yo G | 163lb | OR 95 | draw 0 | jockey Harry Sexton(7) | trainer David Harry Kelly (14d 1/3) | headgear - | last run 14 days | form 071/78 | MARKET 3.3% | 09:00 median 21.00 | Matchbook 30.00
    comment: The main risk is his form since, a seventh then an eighth last time out, while carrying 163 lb.
    DATA: model 5.1% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 7/15 fig 95; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 8/15
    DATA for: Best recent form figure 95, 8 lb above field average; Official rating 95, 11 lb above field average
    DATA against: Carries 11 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Magic Hands Noel (hrs_58596657) | 5yo M | 144lb | OR 76 | draw 0 | jockey Alex Harvey | trainer Gerard Keane (14d 1/4) | headgear - | last run 46 days | form 000-6P | MARKET 3.0% | 09:00 median 23.00 | Matchbook 32.00
    comment: Magic Hands Noel is hard to fancy, pulled up last time out and winless in her last five starts, with a sixth two starts back her best recent finish.
    DATA: model 2.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 15 Jan Fairyhouse Hurdle 20f Soft 15/15; 19 Sep Navan Hurdle 19f Good 6/16; 23 Oct Sligo (IRE) Hurdle 20.5f Yielding To Soft PU/12
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 76, 8 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs
- Toor Moon (hrs_26767713) | 9yo G | 140lb | OR 72 | draw 0 | jockey Ethan O'Sullivan(7) | trainer Ms M Flynn (14d 0/2) | headgear - | last run 7 days | form 0U0P49 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 36.00
    comment: Toor Moon is winless in recent starts, with a ninth last time out and a fourth two starts back, though he is back quickly after seven days and has run over today's trip and going before.
    DATA: model 2.3% | style Prominent (led 29% of runs) | runs in data 12 | last 3: 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 4/22 fig 73; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 9/16 fig 58
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 73, 14 lb below field average; Official rating 72, 12 lb below field average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Katie's Casper (hrs_38532830) | 7yo M | 142lb | OR 74 | draw 0 | jockey P J O'Hanlon | trainer Dermot A McLoughlin (14d 0/10) | headgear tp | last run 39 days | form 250990 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 55.00
    comment: Katie's Casper is hard to fancy, unplaced last time and a ninth two and three starts back, yet to win in her last six, though a second six starts back shows she has a bit of ability.
    DATA: model 3.3% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 7 Sep Galway Hurdle 22.4f Yielding 9/19; 9 Oct Downpatrick Hurdle 21.8f Good 9/14; 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 15/20
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 74, 10 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -2.2% vs that field (faded); Poor recent finishing positions
- Senorita Diana (hrs_63586236) | 4yo F | 145lb | OR 78 | draw 0 | jockey Sam Ewing | trainer P. A. Fahy (14d 2/4) | headgear - | last run 28 days | form 0-9008 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 80.00
    comment: Senorita Diana is winless in her last five, finishing eighth last time out and unplaced in the other four, so she is hard to fancy at 145 lb off an official mark of 78.
    DATA: model 0.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 13/17; 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 10/12; 10 Nov Fairyhouse (IRE) Hurdle 20.5f Good To Yielding 8/10 fig 74
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 74, 13 lb below field average; Official rating 78, 6 lb below field average; Poor recent finishing positions
- Tea In The Park (hrs_39699240) | 6yo G | 155lb | OR 87 | draw 0 | jockey Ricky Doyle | trainer Eamon Courtney (14d 0/3) | headgear - | last run 9 days | form 252U-4 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 120.00
    comment: Fourth last time out just nine days ago, and a second five starts back and another three starts back, so this unexposed gelding is yet to win but looks open to improvement, carrying 155 lb off an official mark of 87.
    DATA: model 3.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Imbolc (hrs_33274969) | 8yo G | 140lb | OR 72 | draw 0 | jockey Daniel King | trainer E Sheehy (14d 0/2) | headgear b | last run 43 days | form PF00-P | MARKET 1.0% | 09:00 median 81.00 | Matchbook 100.00
    comment: Imbolc is yet to win in his last five starts, which include a fall and two pulled-up efforts, the latest 43 days ago, so reliability is a concern.
    DATA: model 1.9% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 19 Mar Cork Hurdle 17.1f Yielding 18/22; 12 Apr Down Royal Hurdle 24f Good 12/19; 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 72, 12 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs
- Gethegoodtimesroll (hrs_57008252) | 8yo G | 150lb | OR 82 | draw 0 | jockey Sean O'Keeffe | trainer Peter Maher (14d 0/1) | headgear p | last run 29 days | form 5P-480 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    comment: Gethegoodtimesroll is yet to win in his last five starts, with an unplaced effort last time out and a fourth three starts back as his best recent finish.
    DATA: model 1.9% | style Held up (led 4% of runs) | runs in data 3 | last 3: 1 May Punchestown Chase 20.2f Yielding PU/13; 12 Jul Sligo Hurdle 17.4f Good 8/12; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 19/22
    DATA against: Last-run finishing speed -5.4% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs
- Annilogs Flame (hrs_48644596) | 6yo M | 149lb | OR 81 | draw 0 | jockey Brian Barry(7) | trainer Riceal Dunne (14d 0/2) | headgear - | last run 266 days | form /800P- | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    comment: Lightly raced and yet to win, Annilogs Flame was pulled up last time out and unplaced in the two runs before that, so she returns after 266 days off with little to go on but plenty of scope to improve, and she carries 149 lb off an official mark of 81.
    DATA: model 1.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 3 Feb Fairyhouse Hurdle 16f Soft To Heavy 11/15; 17 Mar Down Royal Hurdle 20.4f Good To Yielding PU/14
    DATA against: Returns from a 266-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
