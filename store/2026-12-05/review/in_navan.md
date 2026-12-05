# Card review packet: Navan, 2026-12-05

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
{"meeting": "navan", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:37 Navan | race_id rac_32306953185 | Mervyn Gray Construction Maiden Hurdle (Div I)
Hurdle |  | 2m | going Good To Yielding | Turf | 17 runners | rating band - | age 4yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Which Flannerys (hrs_65451428) | 4yo G | 161lb | OR - | draw 0 | jockey J. J. Slevin | trainer Joseph Patrick O'Brien (14d 1/30) | headgear - | last run 131 days | form 22 | MARKET 38.4% | 09:00 median 1.91 | Matchbook 2.20
    DATA: model 17.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 Jun Punchestown NH Flat 16.5f Good To Yielding 2/18; 27 Jul Galway NH Flat 16.6f Yielding 2/13
    DATA for: Last-run finishing speed +7.9% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 131-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Nightmare Has (hrs_58962904) | 4yo G | 161lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/68) | headgear - | last run - days | form - | MARKET 22.1% | 09:00 median 3.25 | Matchbook 3.90
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Roze (hrs_17396596161) | 4yo F | 154lb | OR - | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 4/38) | headgear - | last run 55 days | form 45-2 | MARKET 10.9% | 09:00 median 6.50 | Matchbook 8.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Railwayview Lady (hrs_53993912) | 4yo F | 154lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 4/42) | headgear - | last run 9 days | form 5R | MARKET 4.1% | 09:00 median 17.00 | Matchbook 24.00
    DATA: model 9.7% | style Held up (led 4% of runs) | runs in data 6 | last 3: 10 Sep Doncaster Flat 11.9f Good To Soft 6/9; 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 5/13 fig 96; 26 Nov Thurles (IRE) Hurdle 16f Good RR/17
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- East Wall (hrs_17394402732) | 4yo G | 161lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Paul Nolan (14d 1/10) | headgear - | last run 31 days | form 4 | MARKET 3.9% | 09:00 median 17.00 | Matchbook 25.00
    DATA: model 9.3% | style Unknown | runs in data 1 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 4/14 fig 90
    DATA against: Best recent form figure 90, 4 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Hard Ball (hrs_17395855631) | 4yo G | 161lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 10/68) | headgear - | last run 13 days | form 6 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 26.00
    DATA: model 4.5% | style Unknown | runs in data 1 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 6/15 fig 106
    DATA for: Best recent form figure 106, 12 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- All Decked Out (hrs_17396231111) | 4yo F | 154lb | OR - | draw 0 | jockey Simon Torrens | trainer Eddie & Patrick Harty (14d 0/3) | headgear - | last run - days | form - | MARKET 2.8% | 09:00 median 29.00 | Matchbook 36.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Eamon's Dream (hrs_57654471) | 4yo G | 161lb | OR - | draw 0 | jockey Benjamin P Kennedy(7) | trainer Seamus Fahey (14d 0/2) | headgear - | last run 11 days | form 0-04 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 42.00
    DATA: model 4.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 28 Apr Punchestown NH Flat 16.6f Yielding 12/18; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 13/22; 24 Nov Tramore (IRE) Hurdle 16f Soft To Heavy 4/15 fig 93
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Striking Distance (hrs_17395900480) | 4yo F | 154lb | OR - | draw 0 | jockey Daniel King | trainer Ross O'Sullivan (14d 1/15) | headgear - | last run 14 days | form F33-8 | MARKET 2.1% | 09:00 median 36.00 | Matchbook 50.00
    DATA: model 4.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 8/22 fig 86
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly)
    DATA against: Best recent form figure 86, 8 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Wild Swan (hrs_17395857717) | 4yo F | 154lb | OR - | draw 0 | jockey Brian Hayes | trainer C A Murphy (14d 0/9) | headgear - | last run 14 days | form F | MARKET 2.1% | 09:00 median 41.00 | Matchbook 48.00
    DATA: model 2.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding F/22
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Noble Trix (hrs_64325758) | 4yo G | 161lb | OR - | draw 0 | jockey Danny Mullins | trainer S. R. B. Crawford (14d 1/3) | headgear ht (1st time) | last run 13 days | form 00P | MARKET 1.8% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 3.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 4 May Down Royal NH Flat 17.4f Good 12/12; 6 Jun Punchestown NH Flat 16.5f Good To Yielding 15/18
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -11.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Walkwithmyfriend (hrs_17391685717) | 4yo G | 161lb | OR - | draw 0 | jockey Jordan Gainford | trainer James William Kenny (14d 0/0) | headgear - | last run 21 days | form 4-4690 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 65.00
    DATA: model 7.1% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 19 Sep Navan NH Flat 15.8f Good 6/13; 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 9/15 fig 94; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 12/22
    DATA against: Poor recent finishing positions
- Cotacachi (hrs_17396362529) | 4yo F | 154lb | OR - | draw 0 | jockey Ben Harvey | trainer Cian Collins (14d 1/14) | headgear - | last run - days | form - | MARKET 1.6% | 09:00 median 51.00 | Matchbook 75.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- An Capaill Oir (hrs_65035880) | 4yo G | 161lb | OR - | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/6) | headgear - | last run 194 days | form 9 | MARKET 0.7% | 09:00 median 126.00 | Matchbook 140.00
    DATA: model 4.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 May Ballinrobe NH Flat 16.7f Good 9/11
    DATA against: Last-run finishing speed -8.0% vs that field (faded); Returns from a 194-day break; Lightly raced: 1 run in our data, so the model has little to go on
- In Gusto (hrs_17395863975) | 4yo G | 161lb | OR - | draw 0 | jockey Philip Donovan | trainer Gerard Edmund O'Leary (14d 0/2) | headgear - | last run 9 days | form 0 | MARKET 0.7% | 09:00 median 126.00 | Matchbook 150.00
    DATA: model 3.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 14/18
    DATA against: Last-run finishing speed -6.2% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Jetson Jane (hrs_17395156821) | 4yo F | 154lb | OR - | draw 0 | jockey Eoin Staples(5) | trainer Paul Nolan (14d 1/10) | headgear - | last run 11 days | form 00 | MARKET 0.7% | 09:00 median 126.00 | Matchbook 150.00
    DATA: model 6.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 12/17; 24 Nov Tramore (IRE) Hurdle 16f Soft To Heavy 11/15
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Its My Twist (hrs_63776328) | 4yo G | 161lb | OR - | draw 0 | jockey James Smith(3) | trainer Paul Mulligan (14d 0/1) | headgear h (1st time) | last run 221 days | form 00- | MARKET 0.4% | 09:00 median 126.00 | Matchbook 400.00
    DATA: model 2.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Apr Kilbeggan NH Flat 16.5f Good To Yielding 11/14; 28 Apr Punchestown NH Flat 16.6f Yielding 18/18
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -15.6% vs that field (faded); Returns from a 221-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace

## 12:12 Navan | race_id rac_32306840839 | Mervyn Gray Construction Maiden Hurdle (Div II)
Hurdle |  | 2m | going Good To Yielding | Turf | 18 runners | rating band - | age 4yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Ignite The Moment (hrs_62135913) | 4yo G | 161lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Paul Nolan (14d 1/10) | headgear - | last run 27 days | form F0-3 | MARKET 27.6% | 09:00 median 2.63 | Matchbook 3.15
    DATA: model 7.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 28 Apr Punchestown NH Flat 16.6f Yielding 10/18; 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 3/12 fig 110
    DATA for: Best recent form figure 110, 13 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Mustang De Mee (hrs_62256131) | 4yo G | 161lb | OR - | draw 0 | jockey Daniel King | trainer W. P. Mullins (14d 16/60) | headgear - | last run 279 days | form 522- | MARKET 26.2% | 09:00 median 2.75 | Matchbook 3.35
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 27% wins (16/60), last 14 days
    DATA against: Returns from a 279-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Greenbrier (hrs_17393741470) | 4yo G | 161lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/68) | headgear - | last run 30 days | form 34 | MARKET 13.7% | 09:00 median 5.50 | Matchbook 6.20
    DATA: model 13.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 5 Nov Clonmel (IRE) NH Flat 16.5f Good 4/12 fig 89
    DATA against: Best recent form figure 89, 8 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Band'or (hrs_17394383958) | 4yo G | 161lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/42) | headgear - | last run - days | form - | MARKET 11.4% | 09:00 median 6.00 | Matchbook 8.40
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Coolnagrattan (hrs_64325716) | 4yo G | 161lb | OR - | draw 0 | jockey Danny Mullins | trainer W R Crawford (14d 0/0) | headgear ht | last run 38 days | form 4 | MARKET 6.2% | 09:00 median 11.00 | Matchbook 16.00
    DATA: model 11.3% | style Held up (led 5% of runs) | runs in data 7 | last 3: 18 Sep Dundalk Flat 10.7f Standard 7/11; 9 Oct Dundalk Flat 12f Standard 3/7; 28 Oct Dundalk (AW) (IRE) Flat 12f Standard 5/13 fig 68
    DATA against: First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Apples Delight (hrs_17395461377) | 4yo G | 161lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 10/68) | headgear - | last run 21 days | form 0 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 50.00
    DATA: model 3.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 14/22
    DATA against: Last-run finishing speed -3.8% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Dark Summit (hrs_51678900) | 4yo G | 161lb | OR - | draw 0 | jockey Eoin Staples(5) | trainer Paul W Flynn (14d 0/6) | headgear - | last run 13 days | form 8 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 55.00
    DATA: model 13.2% | style Midfield (led 23% of runs) | runs in data 12 | last 3: 7 Oct Navan Flat 10.1f Yielding 3/16; 20 Oct Curragh (IRE) Flat 10f Yielding 2/24 fig 64; 22 Nov Cork (IRE) Hurdle 17f Soft 8/15 fig 97
    DATA for: Good recent finishing positions
- Mister Class (hrs_17393179293) | 4yo G | 161lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 4/42) | headgear - | last run 60 days | form 0 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 90.00
    DATA: model 5.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 6 Oct Galway Hurdle 16.6f Yielding 11/20
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Spanish Agent (hrs_64555029) | 4yo G | 161lb | OR - | draw 0 | jockey James Smith(3) | trainer Gordon Elliott (14d 10/68) | headgear - | last run 21 days | form 0 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 75.00
    DATA: model 3.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 11/22
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Rocky Alfonso (hrs_7000000714) | 4yo G | 161lb | OR - | draw 0 | jockey Harry Sexton(7) | trainer John Joseph Hanlon (14d 0/6) | headgear - | last run 28 days | form 4530 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 85.00
    DATA: model 8.1% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 19 Sep Navan NH Flat 15.8f Good 5/13; 6 Oct Galway NH Flat 16.6f Yielding To Soft 3/8; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 10/12
- Toye Stud (hrs_17394711460) | 4yo G | 161lb | OR - | draw 0 | jockey Sean Flanagan | trainer C A McBratney (14d 0/0) | headgear - | last run 14 days | form B | MARKET 1.5% | 09:00 median 81.00 | Matchbook 50.00
    DATA: model 2.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding BD/22
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Evans Wishes (hrs_64135218) | 4yo G | 161lb | OR - | draw 0 | jockey Phillip Enright | trainer Mark Michael McNiff (14d 0/4) | headgear - | last run 40 days | form 6 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 150.00
    DATA: model 6.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 26 Oct Galway (IRE) NH Flat 16.5f Heavy 6/7 fig 91
    DATA against: Best recent form figure 91, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Alto Rey (hrs_17395460334) | 4yo G | 161lb | OR - | draw 0 | jockey Brian Hayes | trainer C A Murphy (14d 0/9) | headgear - | last run 14 days | form U | MARKET 1.0% | 09:00 median 51.00 | Matchbook 200.00
    DATA: model 2.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding UR/22
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Evening Stroll (hrs_17393941726) | 4yo F | 154lb | OR - | draw 0 | jockey Peter Smithers(5) | trainer Padraig Roche (14d 0/5) | headgear - | last run 14 days | form B | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 2.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding BD/22
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Galantacht (hrs_17395854588) | 4yo F | 154lb | OR - | draw 0 | jockey Donagh Meyler | trainer Ross O'Sullivan (14d 1/15) | headgear - | last run 14 days | form 0 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 190.00
    DATA: model 3.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 13/22
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Creevybeg (hrs_63586222) | 4yo F | 154lb | OR - | draw 0 | jockey Shane Markey(7) | trainer C A McBratney (14d 0/0) | headgear - | last run 188 days | form 0-0 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 210.00
    DATA: model 2.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 Apr Down Royal Hurdle 19.8f Good 14/15; 31 May Kilbeggan Hurdle 19.1f Good To Yielding 12/14
    DATA against: Last-run finishing speed -11.1% vs that field (faded); Returns from a 188-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Rossie Girl (hrs_17394886684) | 4yo F | 154lb | OR - | draw 0 | jockey Jordan Gainford | trainer Paul Nolan (14d 1/10) | headgear - | last run 31 days | form 0 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 280.00
    DATA: model 3.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 13/14
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Rightly Snookered (hrs_17394490344) | 4yo F | 154lb | OR - | draw 0 | jockey Alex Harvey | trainer Shane Crawley (14d 0/0) | headgear - | last run 35 days | form 0 | MARKET 0.3% | 09:00 median 126.00 | Matchbook 1000.00
    DATA: model 1.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 31 Oct Down Royal (IRE) Hurdle 17f Good 12/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 12:45 Navan | race_id rac_32306842776 | Tote Download The Tote App Maiden Hurdle
Hurdle |  | 2m | going Good To Yielding | Turf | 29 runners | rating band - | age 4yo+
DATA pace: Lone leader - Charismatic Kid is the only habitual front-runner and may be allowed an easy lead.
- Charismatic Kid (hrs_59399718) | 5yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/68) | headgear t | last run 21 days | form 131-2 | MARKET 45.7% | 09:00 median 1.50 | Matchbook 1.64
    DATA: model 11.2% | style Leader (led 54% of runs) | runs in data 3 | last 3: 2 Feb Leopardstown NH Flat 16f Heavy 3/7; 6 Apr Fairyhouse NH Flat 16f Yielding To Soft 1/12; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 2/22 fig 120
    DATA for: Best recent form figure 120, 26 lb above field average; Last-run finishing speed +7.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Glens Anthem (hrs_62813058) | 5yo M | 159lb | OR - | draw 0 | jockey Daniel King | trainer W. P. Mullins (14d 16/60) | headgear - | last run 220 days | form 17- | MARKET 15.3% | 09:00 median 4.00 | Matchbook 5.40
    DATA: model 11.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 21 Mar Navan NH Flat 16f Soft 1/9; 29 Apr Punchestown NH Flat 16.6f Yielding 7/16
    DATA for: Trainer 27% wins (16/60), last 14 days; Has won at this trip or further
    DATA against: Returns from a 220-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Low Kick (hrs_50402366) | 5yo G | 166lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gordon Elliott (14d 10/68) | headgear h | last run 27 days | form 3219-4 | MARKET 7.5% | 09:00 median 7.00 | Matchbook 14.00
    DATA: model 5.5% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 22 Feb Naas NH Flat 15.5f Heavy 1/6; 29 Apr Punchestown NH Flat 16.6f Yielding 9/10; 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 4/12 fig 102
    DATA for: Best recent form figure 102, 8 lb above field average; Has won at this trip or further
- Midtown Manhattan (hrs_51831535) | 5yo G | 166lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/38) | headgear h | last run 30 days | form 1/92R | MARKET 4.0% | 09:00 median 12.00 | Matchbook 32.00
    DATA: model 8.8% | style Unknown | runs in data 3 | last 3: 25 May Ballinrobe Hurdle 22.5f Good 9/15; 5 Oct Fairyhouse Hurdle 16f Good 2/11; 5 Nov Clonmel (IRE) Hurdle 19.5f Good RO/12
    DATA against: Fell or unseated in 1 of its last 3 jumps runs
- Working Class Hero (hrs_41190212) | 6yo G | 166lb | OR - | draw 0 | jockey James Smith(3) | trainer Thomas Gibney (14d 1/2) | headgear - | last run 206 days | form 3P/2-2 | MARKET 3.9% | 09:00 median 15.00 | Matchbook 25.00
    DATA: model 9.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 2 May Punchestown NH Flat 16f Yielding 2/16; 13 May Punchestown NH Flat 16f Good To Yielding 2/13
    DATA for: Last-run finishing speed +12.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 206-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- On The One Road (hrs_17396364615) | 5yo G | 166lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 10/68) | headgear - | last run - days | form - | MARKET 3.6% | 09:00 median 15.00 | Matchbook 30.00
    DATA: model 2.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mrs Wright (hrs_17394884598) | 4yo F | 159lb | OR - | draw 0 | jockey Sean Flanagan | trainer Paul Nolan (14d 1/10) | headgear - | last run 31 days | form 6 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 32.00
    DATA: model 2.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 6/14 fig 81
    DATA against: Best recent form figure 81, 13 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Muckanagh Lough (hrs_49578165) | 6yo G | 166lb | OR - | draw 0 | jockey Simon Torrens | trainer Patrick T Foley (14d 0/7) | headgear - | last run 27 days | form 220-5U | MARKET 1.9% | 09:00 median 34.00 | Matchbook 50.00
    DATA: model 4.4% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 1 May Punchestown NH Flat 18.8f Yielding 10/21; 2 Oct Gowran Park Hurdle 20.2f Good 5/17; 8 Nov Naas (IRE) Hurdle 19f Good To Yielding UR/10
    DATA against: Fell or unseated in 1 of its last 2 jumps runs
- Strange Ways (hrs_17395891093) | 5yo G | 166lb | OR - | draw 0 | jockey  | trainer C A Murphy (14d 0/9) | headgear - | last run 13 days | form 2-0 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 70.00
    DATA: model 1.5% | style Unknown | runs in data 1 | last 3: 22 Nov Punchestown (IRE) Hurdle 22f Good To Yielding 12/15
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- A Soldier's Rose (hrs_17396230068) | 5yo M | 159lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Paul Nolan (14d 1/10) | headgear - | last run 216 days | form F- | MARKET 1.5% | 09:00 median 51.00 | Matchbook 65.00
    DATA: model 2.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 216-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Blueys Unicorse (hrs_46913461) | 8yo G | 166lb | OR - | draw 0 | jockey Gavin Brouder | trainer D M Christie (14d 0/0) | headgear - | last run 344 days | form 21/20- | MARKET 1.2% | 09:00 median 81.00 | Matchbook 70.00
    DATA: model 2.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 344-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Finnellatimes (hrs_17393748771) | 5yo M | 159lb | OR - | draw 0 | jockey Patrick M O'Brien(5) | trainer Dermot A McLoughlin (14d 0/8) | headgear - | last run 27 days | form 67 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 95.00
    DATA: model 4.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 Oct Punchestown NH Flat 16.2f Good 6/14; 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 7/17 fig 79
    DATA against: Best recent form figure 79, 15 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Deja Bleu (hrs_17396232154) | 5yo G | 166lb | OR - | draw 0 | jockey P J O'Hanlon | trainer Dermot A McLoughlin (14d 0/8) | headgear - | last run - days | form - | MARKET 1.1% | 09:00 median 101.00 | Matchbook 85.00
    DATA: model 2.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Bonnie Gold (hrs_52055325) | 5yo G | 166lb | OR - | draw 0 | jockey Kieren Buckley | trainer Gordon Elliott (14d 10/68) | headgear - | last run 21 days | form /34-17 | MARKET 1.0% | 09:00 median 81.00 | Matchbook 95.00
    DATA: model 2.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 7/22
    DATA for: Last-run finishing speed +3.6% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Colwyn Bay (hrs_63171738) | 7yo G | 166lb | OR - | draw 0 | jockey  | trainer P. J. Rothwell (14d 1/33) | headgear - | last run 135 days | form 30-F00 | MARKET 1.0% | 09:00 median 81.00 | Matchbook 110.00
    DATA: model 0.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 14 Jun Downpatrick Hurdle 18.8f Good F/14; 3 Jul Wexford Hurdle 20.2f Good 11/14; 23 Jul Wexford Hurdle 16.7f Good 12/13
    DATA against: Last-run finishing speed -7.7% vs that field (faded); Poor recent finishing positions; Returns from a 135-day break; Fell or unseated in 1 of its last 3 jumps runs
- C'est Le Capri (hrs_17395890050) | 5yo G | 166lb | OR - | draw 0 | jockey Brian Hayes | trainer C A Murphy (14d 0/9) | headgear - | last run 13 days | form P1-0 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 120.00
    DATA: model 1.6% | style Unknown | runs in data 1 | last 3: 22 Nov Punchestown (IRE) Hurdle 22f Good To Yielding 11/15
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Filippi (hrs_17394379786) | 5yo G | 166lb | OR - | draw 0 | jockey J. J. Slevin | trainer Adrian Murray (14d 1/3) | headgear - | last run 35 days | form 0 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 100.00
    DATA: model 1.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 31 Oct Down Royal (IRE) Hurdle 17f Good 10/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Foxy Footprints (hrs_51186051) | 5yo M | 159lb | OR - | draw 0 | jockey Josh Williamson(3) | trainer M F Morris (14d 0/4) | headgear - | last run 342 days | form 490- | MARKET 0.9% | 09:00 median 126.00 | Matchbook 100.00
    DATA: model 2.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 342-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Cetshwayo (hrs_17395217315) | 5yo G | 166lb | OR - | draw 0 | jockey John Shinnick | trainer Mrs Lorna Fowler (14d 0/2) | headgear - | last run 26 days | form 9 | MARKET 0.8% | 09:00 median 126.00 | Matchbook 120.00
    DATA: model 1.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 9/10
    DATA against: Last-run finishing speed -3.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Royal Mal (hrs_58565290) | 5yo G | 166lb | OR - | draw 0 | jockey  | trainer Mrs Gillian Callaghan (14d 0/0) | headgear - | last run 197 days | form 4F35-0 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 180.00
    DATA: model 4.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 6 Apr Cork NH Flat 19f Good To Yielding 5/8; 22 May Downpatrick Hurdle 18.8f Good To Yielding 13/15
    DATA against: Returns from a 197-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Tatum (hrs_35650153) | 5yo M | 159lb | OR - | draw 0 | jockey Donagh Meyler | trainer Noel Meade (14d 2/13) | headgear - | last run 7 days | form 0 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 140.00
    DATA: model 4.8% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 28 Sep Down Royal Flat 12.9f Good To Yielding 10/10; 8 Oct Thurles Flat 16.6f Yielding To Soft 5/13; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 14/25
- Giomibe (hrs_17395471807) | 5yo G | 166lb | OR - | draw 0 | jockey Conor Smithers(7) | trainer Paul Traynor (14d 0/2) | headgear - | last run 21 days | form FF-9 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 320.00
    DATA: model 1.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) NH Flat 16f Good To Yielding 9/9 fig 87
    DATA against: Best recent form figure 87, 7 lb below field average; Last-run finishing speed -5.3% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Getaway Tobin (hrs_62170892) | 5yo M | 159lb | OR - | draw 0 | jockey Alex Harvey | trainer John McConnell (14d 0/17) | headgear t | last run 89 days | form 0-4500 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 360.00
    DATA: model 1.4% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 13 Jun Hexham NH Flat 16.2f Good 5/8; 4 Jul Bellewstown Hurdle 17.2f Good 14/16; 7 Sep Galway Hurdle 16.7f Yielding 12/20
    DATA against: Trainer 0 wins from 17 runs, last 14 days
- It's Buster's Way (hrs_65451407) | 5yo G | 166lb | OR - | draw 0 | jockey Benjamin P Kennedy(7) | trainer Sabrina J Harty (14d 0/2) | headgear - | last run 65 days | form 007 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 400.00
    DATA: model 1.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 6 Jun Punchestown NH Flat 16.5f Good To Yielding 14/18; 3 Aug Cork NH Flat 18f Good 14/17; 1 Oct Clonmel Hurdle 19.7f Good 7/11
    DATA against: Poor recent finishing positions
- Morale Boost (hrs_17391930822) | 8yo G | 166lb | OR - | draw 0 | jockey Alan O'Sullivan(5) | trainer Gary McGill (14d 0/2) | headgear - | last run 77 days | form 25-P90 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 400.00
    DATA: model 1.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 7 Sep Galway Hurdle 16.7f Yielding 9/20; 19 Sep Navan Hurdle 21f Good 12/15
    DATA against: Last-run finishing speed -12.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Miss Bo Peep (hrs_17394709374) | 6yo M | 159lb | OR - | draw 0 | jockey Shane Markey(7) | trainer C A McBratney (14d 0/0) | headgear - | last run - days | form - | MARKET 0.3% | 09:00 median 151.00 | Matchbook 400.00
    DATA: model 2.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mirrorbelle (hrs_17391403064) | 5yo M | 159lb | OR - | draw 0 | jockey Carl Millar(5) | trainer E D Delany (14d 0/1) | headgear - | last run 32 days | form P0 | MARKET 0.2% | 09:00 median 151.00 | Matchbook 1000.00
    DATA: model 0.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 Oct Punchestown Hurdle 20f Good PU/13; 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 15/15
    DATA against: Last-run finishing speed -16.8% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Ataboymiley (hrs_17390232818) | 6yo G | 166lb | OR - | draw 0 | jockey Tiernan Power Roche | trainer P. J. Rothwell (14d 1/33) | headgear - | last run 27 days | form F00 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 0.9% | style Held up (led 4% of runs) | runs in data 3 | last 3: 4 Aug Roscommon Hurdle 15.5f Yielding To Soft F/13; 2 Oct Gowran Park Hurdle 16.4f Good 14/20; 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 10/12
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 3 jumps runs
- Awayoutback (hrs_17394893985) | 5yo G | 166lb | OR - | draw 0 | jockey Ben Harvey | trainer Cian Collins (14d 1/14) | headgear - | last run 21 days | form P-200 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 2.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 12/15; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 17/22
    DATA against: Last-run finishing speed -5.3% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on

## 1:20 Navan | race_id rac_32306844713 | Tote Guarantee, Never Beaten By SP Navan Novice Hurdle (Grade 2)
Hurdle | Class 1 | 2m4f | going Good To Yielding | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Minella Machine, Soul Asylum). A fair, even gallop is most likely.
- With Nolimit (hrs_51341416) | 5yo G | 160lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/68) | headgear - | last run 20 days | form 291-11 | MARKET 49.7% | 09:00 median 1.83 | Matchbook 1.93
    DATA: model 19.0% | style Midfield (led 8% of runs) | runs in data 6 | last 3: 29 Apr Punchestown NH Flat 16.6f Yielding 1/10; 30 Oct Down Royal (IRE) Hurdle 22.5f Yielding 1/9 fig 104; 15 Nov Navan (IRE) Hurdle 20f Good To Yielding 1/6 fig 115
    DATA for: Has won at this trip or further; Good recent finishing positions
- Minella Machine (hrs_51831752) | 5yo G | 157lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/38) | headgear - | last run 27 days | form 1/41-1 | MARKET 24.1% | 09:00 median 3.75 | Matchbook 3.95
    DATA: model 14.9% | style Leader (led 38% of runs) | runs in data 2 | last 3: 17 Mar Wexford NH Flat 16f Soft 1/8; 8 Nov Naas (IRE) Hurdle 19f Good To Yielding 1/10 fig 106
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 106, 9 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Soul Asylum (hrs_58316006) | 5yo G | 157lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 10/68) | headgear - | last run 13 days | form 216-31 | MARKET 12.8% | 09:00 median 6.50 | Matchbook 8.20
    DATA: model 14.5% | style Leader (led 63% of runs) | runs in data 4 | last 3: 30 Apr Punchestown NH Flat 16.4f Yielding 6/10; 25 Oct Wexford (IRE) Hurdle 17f Soft 3/13 fig 110; 22 Nov Cork (IRE) Hurdle 17f Soft 1/15 fig 124
    DATA for: Best recent form figure 124, 9 lb above field average; Good recent finishing positions
- Dallas Star (hrs_35767613) | 5yo G | 157lb | OR 124 | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 1/9) | headgear - | last run 22 days | form 124 | MARKET 6.3% | 09:00 median 15.00 | Matchbook 15.50
    DATA: model 16.7% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 19 Sep Navan Hurdle 15.8f Good 1/16; 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 2/6 fig 123; 13 Nov Cheltenham Hurdle 21f Good 4/8 fig 123
    DATA for: Best recent form figure 123, 8 lb above field average; Good recent finishing positions
- State Pension (hrs_39996621) | 6yo G | 157lb | OR 126 | draw 0 | jockey Cian Quirke | trainer David Harry Kelly (14d 1/5) | headgear - | last run 21 days | form 35-312 | MARKET 5.5% | 09:00 median 17.00 | Matchbook 19.00
    DATA: model 27.7% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 19 Sep Navan Hurdle 15.8f Good 3/16; 5 Oct Fairyhouse Hurdle 16f Good 1/11; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 2/8 fig 112
    DATA for: Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly); Good recent finishing positions
- Touch The Clouds (hrs_52709384) | 5yo G | 157lb | OR - | draw 0 | jockey Daniel King | trainer Ross O'Sullivan (14d 1/15) | headgear - | last run 40 days | form 33-02 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 75.00
    DATA: model 7.2% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 25 Jan Naas NH Flat 18.7f Heavy 3/10; 28 Sep Roscommon NH Flat 15.6f Good To Yielding 10/16; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 2/20 fig 109
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 109, 6 lb below field average

## 1:55 Navan | race_id rac_32306058291 | Bective Stud, Tea Rooms & Apartments Handicap Hurdle (Listed)
Hurdle | Class 1 | 3m1f80y | going Good To Yielding | Turf | 20 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Jalon d'Oudairies, Hi Ho Idaho, Kashchei). A contested lead should set things up for horses coming from behind.
- Paddy's Milestone (hrs_35243726) | 7yo G | 143lb | OR 122 | draw 0 | jockey Sam Ewing | trainer S. R. B. Crawford (14d 1/3) | headgear - | last run 20 days | form 1/15-1 | MARKET 10.5% | 09:00 median 7.00 | Matchbook 8.40 | CHECK (skip line 6.65)
    comment: Three wins in his last four starts, including last time out, is hard to ignore, and he's fresh enough after 20 days and has run on today's going.
    DATA: model 4.2% | style Unknown | runs in data 1 | last 3: 15 Nov Navan (IRE) Hurdle 21f Good To Yielding 1/16 fig 117
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 117, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Jalon d'Oudairies (hrs_34571222) | 7yo G | 154lb | OR 133 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/68) | headgear - | last run 218 days | form 22106- | MARKET 9.4% | 09:00 median 7.50 | Matchbook 9.80
    comment: Jalon d'Oudairies was sixth last time out and unplaced the run before, though he won three starts back and was second four and five starts back. A 218-day absence and 154 lb off a mark of 133 give him plenty to prove, despite having run on today's going before.
    DATA: model 4.2% | style Leader (led 38% of runs) | runs in data 3 | last 3: 7 Feb Naas Hurdle 18.5f Soft To Heavy 1/12; 13 Mar Cheltenham Hurdle 24f Good To Soft 13/22; 1 May Punchestown Hurdle 20.6f Yielding 6/8
    DATA for: Official rating 133, 6 lb above field average
    DATA against: Last-run finishing speed -3.4% vs that field (faded); Carries 6 lb more than average; Returns from a 218-day break; Pace: likely to be taken on for the lead
- Oscars Brother (hrs_34665456) | 8yo G | 160lb | OR 139 | draw 0 | jockey Daniel King | trainer Connor King (14d 1/1) | headgear - | last run 221 days | form 113U5- | MARKET 9.0% | 09:00 median 8.00 | Matchbook 10.00
    comment: The risk is 221 days off the track after a fifth last time out, with 160 lb to carry.
    DATA: model 5.3% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 11 Mar Cheltenham Chase 25f Good 4/14; 11 Apr Aintree Chase 34.3f Good To Soft UR/34; 28 Apr Punchestown Chase 25f Yielding 5/9
    DATA for: Official rating 139, 12 lb above field average
    DATA against: Carries 12 lb more than average; Returns from a 221-day break; Fell or unseated in 1 of its last 4 jumps runs; First run over hurdles in our data
- Showurappreciation (hrs_32982404) | 8yo G | 148lb | OR 127 | draw 0 | jockey Mark Walsh | trainer Jonathan Sweeney (14d 0/1) | headgear - | last run 243 days | form 31112- | MARKET 8.2% | 09:00 median 9.00 | Matchbook 11.00
    comment: Showurappreciation shows a strong recent profile, second last time out and a winner two, three and four starts back, and he has run on today's going before. Against that, 243 days off is a long absence, and 148 lb is a hefty burden.
    DATA: model 8.4% | style Held up (led 3% of runs) | runs in data 4 | last 3: 28 Feb Navan Hurdle 20f Heavy 1/7; 21 Mar Navan Chase 23.7f Soft To Heavy 1/12; 6 Apr Fairyhouse Chase 29.1f Yielding To Soft 2/30
    DATA for: Last-run finishing speed +6.4% vs that field (finished strongly); Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Returns from a 243-day break
- Blake (hrs_37275427) | 5yo G | 160lb | OR 139 | draw 0 | jockey Donagh Meyler | trainer Noel Meade (14d 2/13) | headgear p | last run 14 days | form 2F2-22 | MARKET 7.8% | 09:00 median 8.50 | Matchbook 13.00
    comment: Blake has finished second in three straight starts and again in a fifth start back, a consistent record, and he's fresh from a run 14 days ago with experience of today's going. Yet to win in his last five, he carries 160 lb off 139, which is the main risk.
    DATA: model 6.9% | style Held up (led 3% of runs) | runs in data 7 | last 3: 27 Sep Curragh Flat 16.8f Heavy 8/30; 30 Oct Down Royal (IRE) Hurdle 17f Good To Yielding 2/4 fig 133; 21 Nov Punchestown (IRE) Hurdle 16.5f Good To Yielding 2/4 fig 147
    DATA for: Best recent form figure 147, 23 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Official rating 139, 12 lb above field average; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 12 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Agameoftwohalves (hrs_58745778) | 5yo G | 141lb | OR 120 | draw 0 | jockey Josh Williamson(3) | trainer Gordon Elliott (14d 10/68) | headgear - | last run 239 days | form 66411- | MARKET 7.3% | 09:00 median 9.50 | Matchbook 13.50
    comment: Back-to-back winners last time out and two starts back is a real positive, but he returns after 239 days off and carries 141 lb off an official 120.
    DATA: model 7.4% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 15 Jan Fairyhouse Hurdle 16f Soft 4/16; 4 Feb Punchestown Hurdle 19.1f Soft To Heavy 1/7; 10 Apr Wexford Hurdle 24f Good To Yielding 1/5
    DATA for: Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 120, 7 lb below field average; Returns from a 239-day break; Race comments mention jumping mistakes in 2 of its last 3 runs
- I Love My Baie (hrs_30540769) | 8yo G | 144lb | OR 123 | draw 0 | jockey J. J. Slevin | trainer S. R. B. Crawford (14d 1/3) | headgear p | last run 20 days | form /U07-5 | MARKET 5.6% | 09:00 median 13.00 | Matchbook 17.50
    DATA: model 2.8% | style Unknown | runs in data 1 | last 3: 15 Nov Navan (IRE) Hurdle 21f Good To Yielding 5/16 fig 121
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Hi Ho Idaho (hrs_52055752) | 5yo G | 142lb | OR 121 | draw 0 | jockey Jordan Gainford | trainer Cian Collins (14d 1/14) | headgear t | last run 16 days | form 2-1822 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 17.50
    comment: Hi Ho Idaho arrives in decent heart with a second last time out and another second two starts back, plus a win four starts back, and he has run on today's going.
    DATA: model 4.8% | style Prominent (led 43% of runs) | runs in data 6 | last 3: 20 Aug Killarney Hurdle 17f Good 8/10; 23 Sep Listowel Hurdle 24f Good 2/14; 19 Nov Thurles (IRE) Hurdle 22.5f Good 2/4 fig 117
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly); Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 117, 7 lb below field average; Official rating 121, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Koori Star (hrs_34860105) | 8yo G | 141lb | OR 120 | draw 0 | jockey Brian Hayes | trainer Peter Fahey (14d 0/2) | headgear - | last run 27 days | form 86-967 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 17.50
    comment: Koori Star has finished seventh, sixth, ninth, sixth and eighth in his last five starts, so he's yet to win in that spell, though he has run over today's trip and going and returns after 27 days.
    DATA: model 3.9% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 1 Aug Galway Hurdle 22.5f Good To Yielding 9/20; 21 Aug Kilbeggan Chase 25.8f Good To Yielding 6/8; 8 Nov Naas (IRE) Chase 20f Good To Yielding 7/9
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 120, 7 lb below field average; Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 5 runs
- Kashchei (hrs_41090938) | 6yo G | 142lb | OR 121 | draw 0 | jockey Carl Millar(5) | trainer Cian Collins (14d 1/14) | headgear p | last run 42 days | form 1P2124 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 19.50
    comment: Kashchei has been in the frame in four of his last six, including a win three starts back, but he was only fourth last time out and 42 days off the track is a concern.
    DATA: model 4.7% | style Leader (led 29% of runs) | runs in data 10 | last 3: 18 Sep Downpatrick Hurdle 21.5f Good 1/9; 1 Oct Clonmel Hurdle 22.8f Good 2/6; 24 Oct Cheltenham Hurdle 24f Good 4/6 fig 110
    DATA for: Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 110, 14 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 121, 6 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Beckett Rock (hrs_37807049) | 7yo G | 160lb | OR 139 | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 4/38) | headgear - | last run 27 days | form 425P-3 | MARKET 4.1% | 09:00 median 15.00 | Matchbook 26.00
    comment: Beckett Rock showed up well when third last time out, and 27 days since that run is a sensible gap, though he was pulled up two starts back and is yet to win in his last five. He has run on today's going, but 160 lb is a hefty burden.
    DATA: model 6.3% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 11 Mar Cheltenham Hurdle 21f Good 5/24; 2 May Punchestown Chase 24.5f Yielding PU/21; 8 Nov Naas (IRE) Hurdle 20f Good To Yielding 3/20 fig 140
    DATA for: Best recent form figure 140, 16 lb above field average; Official rating 139, 12 lb above field average
    DATA against: Carries 12 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Will The Wise (hrs_38089352) | 7yo G | 158lb | OR 137 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/42) | headgear t | last run 73 days | form 021-0P | MARKET 3.8% | 09:00 median 19.00 | Matchbook 25.00
    comment: The risk is a poor recent profile: pulled up last time and unplaced since that win, after 73 days off.
    DATA: model 4.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 10 Apr Aintree Chase 21.1f Good To Soft 1/27; 29 Jul Galway Chase 22.5f Good 11/22; 23 Sep Listowel Chase 23.8f Good PU/18
    DATA for: Official rating 137, 10 lb above field average
    DATA against: Carries 10 lb more than average; Pulled up in 1 of its last 4 jumps runs; First run over hurdles in our data
- World of Fortunes (hrs_35068866) | 8yo M | 156lb | OR 135 | draw 0 | jockey Mr R Sugrue(7) | trainer James William Kenny (14d 0/0) | headgear - | last run 49 days | form 421D-3 | MARKET 3.5% | 09:00 median 19.00 | Matchbook 30.00
    comment: World of Fortunes was third last time out and a winner three starts back, though she was disqualified in between, and she has run on today's going before.
    DATA: model 6.3% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 18 Apr Ayr Hurdle 24.3f Heavy 2/9; 25 Sep Listowel Flat 14f Good To Yielding 4/13; 17 Oct Limerick (IRE) Hurdle 23.5f Good To Yielding 3/6 fig 135
    DATA for: Best recent form figure 135, 11 lb above field average; Official rating 135, 8 lb above field average; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Harpy Eagle (hrs_50622495) | 5yo G | 140lb | OR 115 | draw 0 | jockey Phillip Enright | trainer R P Cody (14d 0/3) | headgear - | last run 27 days | form 122124 | MARKET 3.4% | 09:00 median 19.00 | Matchbook 30.00
    comment: Harpy Eagle has been consistent, with two wins and two seconds in his last six starts, and he has run on today's going, but a fourth last time out and a 140 lb burden under an official mark of 115 are hard to overlook.
    DATA: model 5.7% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 14 Oct Punchestown (IRE) Hurdle 20f Good 1/13 fig 113; 25 Oct Galway (IRE) Hurdle 20.5f Soft 2/5 fig 102; 8 Nov Naas (IRE) Hurdle 20f Good To Yielding 4/20 fig 115
    DATA for: Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 115, 9 lb below field average; Official rating 115, 12 lb below field average
- The Lovely Man (hrs_33274766) | 7yo G | 143lb | OR 122 | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 4/42) | headgear t | last run 219 days | form 11610- | MARKET 2.6% | 09:00 median 26.00 | Matchbook 40.00
    comment: Three wins in his last five starts is a strong profile, including a win two starts back, but he was unplaced last time out and returns after 219 days off.
    DATA: model 4.9% | style Held up (led 3% of runs) | runs in data 4 | last 3: 15 Feb Punchestown Chase 27.3f Heavy 6/14; 8 Mar Naas Chase 24.8f Soft To Heavy 1/15; 30 Apr Punchestown Hurdle 23.5f Yielding 14/24
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Carries 5 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Returns from a 219-day break
- Ayiko (hrs_34788656) | 7yo G | 141lb | OR 120 | draw 0 | jockey Cian Quirke | trainer S. R. B. Crawford (14d 1/3) | headgear tp | last run 231 days | form 245P4- | MARKET 2.6% | 09:00 median 23.00 | Matchbook 44.00
    comment: Ayiko was fourth last time out, with a second five starts back, but he is winless in his last five and was pulled up two runs ago.
    DATA: model 3.0% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 17 Mar Down Royal Chase 20.4f Good To Yielding 5/7; 6 Apr Fairyhouse Chase 24.5f Yielding To Soft PU/17; 18 Apr Ayr Chase 24.1f Heavy 4/11
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 120, 7 lb below field average; Returns from a 231-day break; Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs; First run over hurdles in our data
- Teed Up (hrs_21689339) | 9yo G | 140lb | OR 119 | draw 0 | jockey Sean O'Keeffe | trainer Emmet Mullins (14d 1/9) | headgear t | last run 40 days | form 000-34 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 46.00
    comment: Fourth last time out and a third two starts back, Teed Up is heading the right way, but he is winless in his last five and returns after 40 days off. He has run on today's going and carries 140 lb off 119, which looks a tough ask.
    DATA: model 3.7% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 2 Aug Galway Hurdle 16.7f Good 3/17; 16 Sep Clonmel Flat 16.8f Yielding 10/11; 26 Oct Galway (IRE) Hurdle 22f Heavy 4/12 fig 119
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 119, 5 lb below field average; Official rating 119, 8 lb below field average
- Better Days Ahead (hrs_28903721) | 8yo G | 166lb | OR 145 | draw 0 | jockey Conor Smithers(7) | trainer Gordon Elliott (14d 10/68) | headgear tp | last run 20 days | form /226-0 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 75.00
    DATA: model 7.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 28 Feb Navan Chase 20.4f Heavy 2/4; 6 Apr Fairyhouse Chase 29.1f Yielding To Soft 6/30; 15 Nov Navan (IRE) Chase 24f Yielding 13/18
    DATA for: Official rating 145, 18 lb above field average; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 18 lb more than average
- My Trump Card (hrs_29622516) | 8yo G | 140lb | OR 117 | draw 0 | jockey Dylan Kidd(7) | trainer John McConnell (14d 0/17) | headgear - | last run 25 days | form 681654 | MARKET 1.8% | 09:00 median 34.00 | Matchbook 65.00
    comment: My Trump Card was a fourth last time out and has been consistent in finishing mid-pack, with a win four starts back the highlight of his last six.
    DATA: model 2.7% | style Held up (led 3% of runs) | runs in data 9 | last 3: 23 Sep Listowel Hurdle 24f Good 6/14; 3 Oct Gowran Park Hurdle 24.2f Good To Yielding 5/11; 10 Nov Fairyhouse (IRE) Hurdle 24.5f Good To Yielding 4/11 fig 118
    DATA for: Carries 8 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 118, 6 lb below field average; Official rating 117, 10 lb below field average; Trainer 0 wins from 17 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs
- Kiltealy Park (hrs_34253471) | 7yo M | 143lb | OR 122 | draw 0 | jockey Alan O'Sullivan(5) | trainer Paul Nolan (14d 1/10) | headgear b | last run 126 days | form 86P-10 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 85.00
    comment: Kiltealy Park won two starts back, but she was unplaced last time and pulled up three runs ago, so her form is patchy, and a 126-day absence adds to the doubt.
    DATA: model 2.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Apr Fairyhouse Chase 21.2f Yielding To Soft PU/10; 27 May Wexford Hurdle 24f Good To Yielding 1/4; 1 Aug Galway Hurdle 22.5f Good To Yielding 15/20
    DATA for: Carries 5 lb less than average
    DATA against: Last-run finishing speed -6.0% vs that field (faded); Returns from a 126-day break; Pulled up in 1 of its last 3 jumps runs

## 2:30 Navan | race_id rac_32306846650 | Tote 20k Placepot Foxrock Handicap Steeplechase (Listed)
Chase | Class 1 | 2m4f150y | going Yielding | Turf | 14 runners | rating band 0-150 | age 4yo+
DATA pace: Lone leader - The Busy Fool is the only habitual front-runner and may be allowed an easy lead.
- Wingmen (hrs_29523263) | 8yo G | 158lb | OR 140 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/68) | headgear - | last run 21 days | form 2920-1 | MARKET 24.9% | 09:00 median 3.25 | Matchbook 3.65 | CHECK (skip line 3.09)
    comment: Fresh from a win last time out 21 days ago, Wingmen has run over today's trip and going and was second three starts back, though he was unplaced two runs ago and carries 158 lb off 140.
    DATA: model 11.9% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 5 Apr Cork Chase 17.2f Yielding 2/7; 1 May Punchestown Chase 20.2f Yielding 10/22; 14 Nov Navan (IRE) Chase 17f Yielding 1/7 fig 125
    DATA for: Last-run finishing speed +5.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Recent figures 15 lb below its current mark (looks high in the weights)
- Shuffle The Deck (hrs_39699009) | 6yo G | 152lb | OR 134 | draw 0 | jockey Mark Walsh | trainer T M Walsh (14d 0/3) | headgear - | last run 218 days | form 43336- | MARKET 23.5% | 09:00 median 3.25 | Matchbook 4.00
    comment: Without a win in his last five, Shuffle The Deck was sixth last time out after three thirds in the previous four runs, and a 218-day absence plus 152 lb is a lot to ask.
    DATA: model 13.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 15 Feb Punchestown Chase 22.9f Heavy 3/7; 5 Apr Fairyhouse Chase 16.6f Yielding To Soft 3/12; 1 May Punchestown Chase 20.2f Yielding 6/22
    DATA for: Good recent finishing positions
    DATA against: Returns from a 218-day break
- Jacob's Ladder (hrs_38433493) | 7yo G | 166lb | OR 148 | draw 0 | jockey Eoghan Finegan(5) | trainer Gordon Elliott (14d 10/68) | headgear p | last run 35 days | form 1143-2 | MARKET 10.8% | 09:00 median 6.50 | Matchbook 9.60
    comment: Jacob's Ladder arrives off a second last time out and a third two starts back, having won four and five starts back, and he has run over today's trip and going.
    DATA: model 7.5% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 5 Apr Fairyhouse Chase 20f Yielding To Soft 4/8; 30 Apr Punchestown Chase 16.3f Yielding 3/5; 31 Oct Down Royal (IRE) Chase 19.5f Good 2/5 fig 121
    DATA for: Official rating 148, 11 lb above field average; Good recent finishing positions
    DATA against: Best recent form figure 121, 5 lb below field average; Recent figures 27 lb below its current mark (looks high in the weights); Carries 11 lb more than average
- The Busy Fool (hrs_37193240) | 8yo G | 141lb | OR 123 | draw 0 | jockey Shane O'Callaghan(3) | trainer P. J. Rothwell (14d 1/33) | headgear - | last run 286 days | form /0003- | MARKET 6.3% | 09:00 median 12.00 | Matchbook 15.00
    comment: The Busy Fool was third last time out but is winless in his last four and has been off for 286 days, which makes him hard to fancy, with a stable managing just 1/33 lately.
    DATA: model 5.5% | style Leader (led 57% of runs) | runs in data 1 | last 3: 22 Feb Naas Chase 20f Heavy 3/12
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Carries 14 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 123, 14 lb below field average; Returns from a 286-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Da Capo Glory (hrs_24206042) | 9yo G | 147lb | OR 129 | draw 0 | jockey Phillip Enright | trainer Padraig Butler (14d 0/1) | headgear b | last run 20 days | form -22555 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 15.50
    comment: Da Capo Glory has finished fifth in each of his last three outings after a pair of seconds before that, and he's yet to win in that spell. He has run over today's trip and going, but 147 lb off a mark of 129 looks a tough ask.
    DATA: model 6.2% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 10 Jul Cork Hurdle 24f Good 5/9; 25 Oct Galway (IRE) Chase 22.5f Soft To Heavy 5/6; 15 Nov Navan (IRE) Chase 24f Yielding 5/18 fig 123
    DATA for: Carries 8 lb less than average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Official rating 129, 8 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Release The Beast (hrs_37687412) | 7yo G | 150lb | OR 132 | draw 0 | jockey Sean Flanagan | trainer Paul Nolan (14d 1/10) | headgear ht | last run 21 days | form 224U-P | MARKET 5.9% | 09:00 median 11.00 | Matchbook 19.00
    comment: Winless in his last five, Release The Beast has been placed twice, finishing second five starts back and another second four starts back, but he has since slipped to a fourth, an unseated rider and then pulled up last time, 21 days ago. He has run over today's trip and going, though 150 lb is a hefty burden.
    DATA: model 8.8% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 11 Mar Cheltenham Chase 15.9f Good 4/20; 30 Apr Punchestown Chase 16.3f Yielding UR/20; 14 Nov Cheltenham Chase 20f Good PU/10
    DATA against: Race comments mention jumping mistakes in 3 of its last 3 runs; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs
- O'Toole (hrs_23962015) | 10yo G | 151lb | OR 133 | draw 0 | jockey J. J. Slevin | trainer S. R. B. Crawford (14d 1/3) | headgear tp | last run 243 days | form /201P- | MARKET 4.6% | 09:00 median 17.00 | Matchbook 21.00
    comment: O'Toole won two starts back and has run over today's trip and going, but he was pulled up last time out and returns after 243 days off, so fitness is a question under 151 lb.
    DATA: model 5.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 2 Mar Leopardstown Chase 21.5f Soft To Heavy 1/16; 6 Apr Fairyhouse Chase 29.1f Yielding To Soft PU/30
    DATA for: Has won at this trip or further
    DATA against: Returns from a 243-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Raglan Road (hrs_32982460) | 8yo G | 148lb | OR 130 | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 4/38) | headgear - | last run 148 days | form 71P-1P | MARKET 3.5% | 09:00 median 21.00 | Matchbook 30.00
    comment: Raglan Road is hard to fancy after being pulled up last time out and returning from 148 days off, with a pulled up three starts back too. Two wins in his last five and experience of today's trip and going help, but 148 lb is a big burden.
    DATA: model 7.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 1 May Punchestown Chase 20.2f Yielding PU/22; 7 Jun Punchestown Chase 24.8f Good 1/3; 10 Jul Kilbeggan Chase 25.4f Good PU/14
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Official rating 130, 7 lb below field average; Returns from a 148-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Thedevilscoachman (hrs_20828731) | 10yo G | 159lb | OR 141 | draw 0 | jockey Donagh Meyler | trainer Noel Meade (14d 2/13) | headgear t | last run 643 days | form 43221/ | MARKET 3.4% | 09:00 median 21.00 | Matchbook 32.00
    comment: Thedevilscoachman won last time out and was second twice before that, a consistent profile, and he has run over today's trip and on this going.
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 643-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Sportinthepark (hrs_34859888) | 7yo G | 145lb | OR 127 | draw 0 | jockey Sam Ewing | trainer Noel Meade (14d 2/13) | headgear p | last run 20 days | form 10P-5P | MARKET 3.2% | 09:00 median 21.00 | Matchbook 36.00
    comment: Sportinthepark is hard to fancy after being pulled up last time out and again three starts back, with a fifth two starts back the only other recent showing since a win five starts back. He has run over this trip and going, but 145 lb is a big burden.
    DATA: model 6.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 21 Feb Fairyhouse Hurdle 20.2f Heavy PU/8; 26 Oct Galway (IRE) Hurdle 22f Heavy 5/12 fig 121; 15 Nov Navan (IRE) Chase 24f Yielding PU/18
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 121, 5 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 127, 10 lb below field average; Pulled up in 2 of its last 3 jumps runs
- Senior Chief (hrs_24592680) | 9yo G | 162lb | OR 144 | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/38) | headgear p | last run 609 days | form P1696/ | MARKET 2.4% | 09:00 median 26.00 | Matchbook 48.00
    comment: Senior Chief has been out 609 days, and his last three runs read sixth, ninth, sixth, though he won four starts back and has run over today's trip and going.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 144, 7 lb above field average
    DATA against: Carries 7 lb more than average; Returns from a 609-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Answer To Kayf (hrs_32881681) | 10yo G | 166lb | OR 148 | draw 0 | jockey John Shinnick | trainer Terence O'Brien (14d 0/6) | headgear - | last run 238 days | form /1440- | MARKET 2.3% | 09:00 median 29.00 | Matchbook 55.00
    comment: A winner four starts back, followed by a fourth three starts back and another fourth two starts back, he has run over today's trip and going and shades in on a 148 rating, but 238 days off and 166 lb are the concerns.
    DATA: model 6.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Jan Gowran Park Chase 25f Heavy 4/18; 21 Feb Fairyhouse Chase 26f Heavy 4/9; 11 Apr Aintree Chase 34.3f Good To Soft 11/34
    DATA for: Official rating 148, 11 lb above field average
    DATA against: Carries 11 lb more than average; Returns from a 238-day break
- Croke Park (hrs_29326801) | 8yo G | 158lb | OR 140 | draw 0 | jockey Josh Williamson(3) | trainer Gordon Elliott (14d 10/68) | headgear p | last run 20 days | form 00-250 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 60.00
    comment: Croke Park brings a runner-up effort three starts back and a fifth two outings ago, and he has run over today's trip and on the going before, returning after 20 days off.
    DATA: model 2.5% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 14 Oct Punchestown (IRE) Chase 23f Good 2/4 fig 142; 31 Oct Down Royal (IRE) Chase 24f Good 5/5; 15 Nov Navan (IRE) Chase 24f Yielding 12/18
    DATA for: Best recent form figure 142, 16 lb above field average
- Sa Fureur (hrs_27428513) | 9yo G | 163lb | OR 145 | draw 0 | jockey Kieren Buckley | trainer Gordon Elliott (14d 10/68) | headgear - | last run 20 days | form 204-F0 | MARKET 1.3% | 09:00 median 41.00 | Matchbook 120.00
    comment: The risk is a winless recent record, with an unplaced effort last time out and a fall before that, off 163 lb.
    DATA: model 5.2% | style Held up (led 5% of runs) | runs in data 6 | last 3: 6 Apr Fairyhouse Chase 19.8f Yielding To Soft 4/6; 11 May Killarney Chase 20.5f Good To Yielding F/8; 15 Nov Navan (IRE) Hurdle 21f Good To Yielding 11/16
    DATA for: Official rating 145, 8 lb above field average
    DATA against: Carries 8 lb more than average; Fell or unseated in 1 of its last 5 jumps runs

## 3:05 Navan | race_id rac_32306848587 | Bet With Tote.ie On Racing & Sports Beginners Steeplechase
Chase |  | 2m4f150y | going Yielding | Turf | 15 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Forty Coats, Jet To Monte Carlo, Timesareachanging). A contested lead should set things up for horses coming from behind.
- Proactif (hrs_56930972) | 4yo G | 158lb | OR - | draw 0 | jockey Mark Walsh | trainer W. P. Mullins (14d 16/60) | headgear - | last run 243 days | form 1191- | MARKET 34.3% | 09:00 median 2.38 | Matchbook 2.60
    comment: The one concern is a 243-day absence, so fitness is the main risk.
    DATA: model 12.6% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 14 Jan Fairyhouse Hurdle 16f Yielding 1/8; 13 Mar Cheltenham Hurdle 16.8f Good To Soft 9/20; 6 Apr Fairyhouse Hurdle 16f Yielding To Soft 1/9
    DATA for: Trainer 27% wins (16/60), last 14 days; Good recent finishing positions
    DATA against: Returns from a 243-day break; First run over fences in our data
- Classical Creek (hrs_41053054) | 6yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/68) | headgear - | last run 20 days | form 3/17-2 | MARKET 22.1% | 09:00 median 3.50 | Matchbook 4.30
    comment: Classical Creek was second last time out, 20 days ago, and won three starts back, though a seventh two starts back shows his consistency has wobbled.
    DATA: model 7.4% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 9 Jan Naas Hurdle 20f Soft 7/10; 15 Nov Navan (IRE) Chase 20.5f Yielding 2/8 fig 130
    DATA for: Best recent form figure 130, 11 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Shuttle Diplomacy (hrs_38884811) | 6yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer Thomas Cooper (14d 0/3) | headgear t | last run 269 days | form P7217- | MARKET 8.5% | 09:00 median 8.00 | Matchbook 12.50
    comment: Shuttle Diplomacy won two starts back and was second three starts back, and he has run over today's trip and going, but he was seventh last time out and returns after 269 days off.
    DATA: model 6.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 25 Jan Naas Hurdle 18.7f Heavy 1/16; 11 Mar Cheltenham Hurdle 21f Good 7/21
    DATA against: Returns from a 269-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Hello Neighbour (hrs_44295279) | 5yo G | 166lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/42) | headgear h | last run 66 days | form 7031-3 | MARKET 8.4% | 09:00 median 9.00 | Matchbook 11.50
    comment: Hello Neighbour arrives in cracking recent form, third last time out and a winner two starts back, with a third three starts back too, and he has run over today's trip and going before.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 4 Apr Fairyhouse Hurdle 16f Yielding To Soft 3/18; 2 May Punchestown Hurdle 20.5f Yielding 1/17; 30 Sep Sligo Chase 17.7f Good 3/4
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- I Started A Joke (hrs_40096042) | 7yo G | 166lb | OR - | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/13) | headgear - | last run 34 days | form 1233-P | MARKET 6.6% | 09:00 median 11.00 | Matchbook 15.00
    comment: I Started A Joke arrives off a pulled-up effort last time, which is the concern, though he was third twice and second before that, and he won five starts back.
    DATA: model 5.6% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 3/11; 29 Apr Punchestown Hurdle 23.9f Yielding 3/14; 1 Nov Cork (IRE) Chase 20f Good To Yielding PU/6
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Jet To Monte Carlo (hrs_51124325) | 5yo G | 166lb | OR - | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 1/9) | headgear - | last run 21 days | form 251P-3 | MARKET 4.1% | 09:00 median 19.00 | Matchbook 24.00
    comment: Jet To Monte Carlo was third last time out, 21 days ago, and has run over today's trip and going, but a pulled up two starts back and a 166 lb burden temper the case.
    DATA: model 8.6% | style Leader (led 43% of runs) | runs in data 5 | last 3: 6 Apr Fairyhouse Hurdle 16f Yielding To Soft 1/21; 28 Apr Punchestown Hurdle 16.6f Yielding PU/21; 14 Nov Navan (IRE) Chase 17f Yielding 3/7 fig 116
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly)
    DATA against: Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Forty Coats (hrs_39431532) | 7yo G | 166lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/38) | headgear - | last run 20 days | form /737-4 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 36.00
    comment: Forty Coats was fourth last time out and a third three starts back, so he has shown some placed form, and he's had 20 days to recover while having run over today's trip and going.
    DATA: model 5.5% | style Leader (led 57% of runs) | runs in data 3 | last 3: 18 Jan Thurles Hurdle 20f Yielding 3/11; 11 Mar Cheltenham Hurdle 21f Good 7/24; 15 Nov Navan (IRE) Chase 20.5f Yielding 4/8 fig 121
    DATA against: Pace: likely to be taken on for the lead
- Kopeck De Mee (hrs_38684506) | 6yo G | 166lb | OR - | draw 0 | jockey Simon Torrens | trainer W. P. Mullins (14d 16/60) | headgear - | last run 20 days | form /F02-5 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 38.00
    comment: Kopeck De Mee comes here after a fifth last time out and a second two starts back, and he has run over today's trip and going before, with a yard hitting 16 from 60 lately. Yet to win in his last four, and 166 lb is a hefty burden, which is the main risk.
    DATA: model 5.0% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 11 Mar Cheltenham Hurdle 21f Good 10/24; 2 May Punchestown Hurdle 20.5f Yielding 2/17; 15 Nov Navan (IRE) Chase 20.5f Yielding 5/8 fig 117
    DATA for: Trainer 27% wins (16/60), last 14 days
- Yeshil (hrs_40553786) | 6yo G | 166lb | OR - | draw 0 | jockey J. J. Slevin | trainer Henry de Bromhead (14d 4/38) | headgear - | last run 245 days | form /13PP- | MARKET 2.6% | 09:00 median 26.00 | Matchbook 46.00
    comment: Yeshil has a win and a third in his last four, but he was pulled up in his last two outings and returns after 245 days off. He has run over today's trip and going before, though top weight of 166 lb is a stiff ask for a midfield sort.
    DATA: model 3.4% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 2 Feb Leopardstown Hurdle 22.2f Heavy PU/8; 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft PU/20
    DATA against: Returns from a 245-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 2 of its last 2 jumps runs; First run over fences in our data
- Franciscan Rock (hrs_28607999) | 9yo G | 166lb | OR 128 | draw 0 | jockey Josh Williamson(3) | trainer M F Morris (14d 0/4) | headgear tp | last run 16 days | form 527-75 | MARKET 1.8% | 09:00 median 34.00 | Matchbook 80.00
    comment: The main risk is a winless recent run, with fifths and sevenths since, and 166 lb to carry.
    DATA: model 5.8% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 30 Apr Punchestown Hurdle 23.5f Yielding 7/8; 10 Nov Fairyhouse (IRE) Chase 20f Good To Yielding 7/9 fig 109; 19 Nov Thurles (IRE) Chase 21.5f Good 5/8 fig 113
    DATA against: Best recent form figure 113, 6 lb below field average; Aged 9, older than most of this field
- Dubhain (hrs_52055402) | 6yo G | 166lb | OR 114 | draw 0 | jockey Sean Flanagan | trainer S. R. B. Crawford (14d 1/3) | headgear ht | last run 205 days | form 3550-1 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 120.00
    comment: Dubhain won last time out, but that came 205 days ago and he was unplaced two starts back, so a long layoff is a concern.
    DATA: model 10.7% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 17 Mar Down Royal Hurdle 17.5f Good To Yielding 5/19; 4 Apr Fairyhouse Hurdle 20f Yielding To Soft 10/25; 14 May Perth Hurdle 20.2f Good To Soft 1/5
    DATA for: Has won at this trip or further
    DATA against: Returns from a 205-day break; Race comments mention jumping mistakes in 3 of its last 4 runs; First run over fences in our data
- Timesareachanging (hrs_35054782) | 7yo G | 166lb | OR - | draw 0 | jockey Philip Donovan | trainer A. Slattery (14d 0/7) | headgear - | last run 60 days | form 1325-P | MARKET 1.4% | 09:00 median 41.00 | Matchbook 95.00
    comment: Timesareachanging was pulled up last time out and has been off for 60 days, which makes him hard to fancy, though a second three starts back and a win five starts back show he has had his moments.
    DATA: model 4.5% | style Leader (led 43% of runs) | runs in data 5 | last 3: 21 Mar Navan Hurdle 22.7f Soft To Heavy 2/5; 18 Apr Ayr Hurdle 21.4f Heavy 5/8; 6 Oct Galway Chase 18.2f Yielding To Soft PU/8
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Son Of Anarchy (hrs_38203256) | 7yo G | 166lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 10/68) | headgear - | last run 235 days | form 41388- | MARKET 1.1% | 09:00 median 51.00 | Matchbook 200.00
    comment: Son Of Anarchy has finished eighth in each of his last two starts and returns after 235 days off, which makes him hard to fancy, though he has run over today's trip and was a winner four starts back, with a third three starts back.
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 17 Jan Navan Hurdle 20.2f Soft To Heavy 3/13; 2 Feb Leopardstown Hurdle 24.1f Heavy 8/21; 14 Apr Clonmel Chase 15.6f Yielding 8/9
    DATA against: Last-run finishing speed -2.3% vs that field (faded); Returns from a 235-day break; Race comments mention jumping mistakes in 2 of its last 3 runs
- Butcher Hollow (hrs_34073165) | 7yo G | 166lb | OR - | draw 0 | jockey Ricky Doyle | trainer Thomas Cooper (14d 0/3) | headgear t | last run 490 days | form 31/U0- | MARKET 1.0% | 09:00 median 51.00 | Matchbook 240.00
    comment: Butcher Hollow is hard to fancy after 490 days off, having been unplaced last time out and unseated two starts back, and he shoulders 166 lb. In his favour, he won three starts back, a win that sits beside a third four runs ago, and he has run over today's trip and going.
    DATA: model 5.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 490-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Chase The Moon (hrs_51341486) | 5yo G | 166lb | OR - | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 1/33) | headgear - | last run 13 days | form 619-78 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 450.00
    comment: Chase The Moon is hard to fancy, having finished eighth, seventh and ninth in his last three starts, and his yard is out of form at 1/33 over the last 14 days.
    DATA: model 6.4% | style Held up (led 4% of runs) | runs in data 5 | last 3: 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft 9/20; 25 Oct Wexford (IRE) Chase 19.5f Soft 7/13; 22 Nov Cork (IRE) Chase 21f Yielding To Soft 8/15
    DATA for: Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 5 runs

## 3:38 Navan | race_id rac_32306850524 | Tote Always SP Or Better Flat Race
NH Flat |  | 2m | going Good To Yielding | Turf | 13 runners | rating band - | age 4yo+
DATA pace: Unclear - Running styles known for only 4 of 13 runners.
- Hernando De Soto (hrs_17394708331) | 5yo G | 168lb | OR - | draw 0 | jockey Mr H C Swan | trainer Gordon Elliott (14d 10/68) | headgear - | last run 615 days | form 1/ | MARKET 45.7% | 09:00 median 1.80 | Matchbook 1.87
    comment: Unexposed gelding who won last time out in his only recent start, though he returns after 615 days off and carries 168 lb. Lightly raced and open to improvement, he still has plenty to prove after such a long absence.
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 615-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Green Venture (hrs_63202755) | 4yo G | 168lb | OR - | draw 0 | jockey Mr P. W. Mullins | trainer W. P. Mullins (14d 16/60) | headgear - | last run - days | form - | MARKET 23.2% | 09:00 median 3.50 | Matchbook 3.70
    comment: Green Venture is unraced and makes his debut carrying 168 lb, so he's wholly unexposed and open to improvement, while the yard arrives in good form with 16 from 60 in the last 14 days.
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 27% wins (16/60), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Kauto Kid (hrs_17396601376) | 4yo G | 168lb | OR - | draw 0 | jockey Mr Finian Maguire | trainer Colm Ryan (14d 0/0) | headgear - | last run - days | form - | MARKET 8.0% | 09:00 median 9.00 | Matchbook 13.00
    comment: Kauto Kid is an unexposed debutant with no recorded form to lean on, so he is open to any amount of improvement. He carries 168 lb, and there is little to go on beyond that until he shows what he can do.
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Bellahill (hrs_17390481052) | 6yo G | 168lb | OR - | draw 0 | jockey Mr D G Lavery | trainer S. R. B. Crawford (14d 1/3) | headgear - | last run 25 days | form 3/23 | MARKET 6.2% | 09:00 median 12.00 | Matchbook 16.50
    comment: Bellahill arrives in cracking nick, placed in all three recent runs with a third last time out, a second two starts back and a third three starts back, and he has run over today's trip and going before.
    DATA: model 20.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Aug Kilbeggan NH Flat 16f Good To Yielding 2/11; 10 Nov Fairyhouse (IRE) NH Flat 16f Good To Yielding 3/5 fig 103
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Ivebeenkewadesert (hrs_63171360) | 4yo G | 168lb | OR - | draw 0 | jockey Mr B T Stone(7) | trainer Declan Queally (14d 0/5) | headgear t | last run 188 days | form 9-02 | MARKET 3.7% | 09:00 median 17.00 | Matchbook 36.00
    comment: The concern is a 188-day absence, plus 168 lb on his back.
    DATA: model 5.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 31 Mar Limerick Hurdle 16f Soft 9/11; 10 May Cork Hurdle 17.3f Good 13/14; 31 May Kilbeggan NH Flat 15.7f Good To Yielding 2/10
    DATA for: Last-run finishing speed +5.1% vs that field (finished strongly)
    DATA against: Returns from a 188-day break
- Mossy Fen King (hrs_17396241541) | 5yo G | 168lb | OR - | draw 0 | jockey Mr J Dunne(7) | trainer Cian Collins (14d 1/14) | headgear - | last run 258 days | form 5/P41- | MARKET 2.6% | 09:00 median 23.00 | Matchbook 60.00
    comment: Won last time out, a fourth two starts back and a pulled up before that, so this lightly raced gelding looks unexposed and open to more progress. He returns after 258 days off and carries 168 lb, so fitness is the question.
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 258-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Gain Line (hrs_61012728) | 4yo G | 168lb | OR - | draw 0 | jockey Mr J L Gleeson | trainer Padraig Roche (14d 0/5) | headgear - | last run 314 days | form 6- | MARKET 2.4% | 09:00 median 34.00 | Matchbook 42.00
    comment: The main risk is fitness, given he returns after 314 days off.
    DATA: model 4.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Jan Naas Hurdle 15.9f Heavy 6/12
    DATA against: Returns from a 314-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Banlaoch (hrs_17396597204) | 5yo M | 161lb | OR - | draw 0 | jockey Mr N. McParlan | trainer S. R. B. Crawford (14d 1/3) | headgear - | last run - days | form - | MARKET 2.2% | 09:00 median 29.00 | Matchbook 70.00
    comment: Banlaoch is a completely unexposed mare with no recorded form to lean on, so there's plenty of scope for improvement. She carries 161 lb on what looks a very lightly raced profile, and her ability remains untested.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- One Del (hrs_17396248842) | 4yo G | 168lb | OR - | draw 0 | jockey Mr Oran McGill(5) | trainer Shane Crawley (14d 0/0) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 34.00 | Matchbook 100.00
    comment: One Del is an unraced debutant with no form to go on, so he is unexposed and open to any amount of improvement. He carries 168 lb, a hefty weight to be giving away on his first start.
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Silverado Blue (hrs_17396602419) | 5yo M | 161lb | OR - | draw 0 | jockey Mr L P Shanahan(7) | trainer C A McBratney (14d 0/0) | headgear - | last run 56 days | form 3-P1 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 120.00
    comment: Silverado Blue won last time out, having been pulled up two starts back and finished third three starts back, and she returns after 56 days off. Lightly raced and open to improvement, she carries 161 lb.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Cracken Smile (hrs_17396600333) | 4yo G | 168lb | OR - | draw 0 | jockey Mr D McGill(5) | trainer Ian Patrick Donoghue (14d 0/8) | headgear - | last run 21 days | form 4-36P | MARKET 1.3% | 09:00 median 51.00 | Matchbook 150.00
    comment: Lightly raced and open to improvement, Cracken Smile was pulled up last time out, but he showed more before that, with a third three starts back and a sixth two runs ago. He is yet to win in recent starts and returns after 21 days carrying 168 lb.
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- The New Blue (hrs_59678766) | 4yo G | 168lb | OR - | draw 0 | jockey Mr W R Hamilton(7) | trainer Paul Traynor (14d 0/2) | headgear - | last run 355 days | form 0- | MARKET 0.7% | 09:00 median 101.00 | Matchbook 320.00
    comment: The main risk is fitness, as he returns after 355 days off and was unplaced in his only recent start.
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 355-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Deadly Diva (hrs_17394960737) | 6yo M | 161lb | OR - | draw 0 | jockey Miss Charlotte Butler(7) | trainer Edward F Power (14d 1/3) | headgear - | last run 30 days | form P8 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 340.00
    comment: Lightly raced and unexposed, Deadly Diva was eighth last time out and pulled up the start before, so she has plenty to prove, but 30 days since that run and a light profile leave room for improvement. She carries 161 lb.
    DATA: model 7.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Nov Clonmel (IRE) NH Flat 16.5f Good 8/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
