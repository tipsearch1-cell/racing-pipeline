# Card review packet: Punchestown, 2026-12-17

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


## 12:27 Punchestown | race_id rac_32307757040 | Matchbook Backing Irish Racing 3-Y-O Maiden Hurdle
Hurdle |  | 2m0f0y | going Yielding To Soft | Turf | 16 runners | rating band - | age 3yo
DATA pace: Even - Two likely leaders (Captain Con, Tanzanite Diamond). A fair, even gallop is most likely.
- Rum Tum Tiger (hrs_62645443) | 3yo G | 154lb | OR - | draw 0 | jockey Harry Cobden | trainer W. P. Mullins (14d 8/39) | headgear - | last run 236 days | form 25- | MARKET 47.7% | 09:00 median 1.62 | Matchbook 1.79
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (8/39), last 14 days
    DATA against: Returns from a 236-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Tsunawatari (hrs_63908761) | 3yo F | 147lb | OR - | draw 0 | jockey J. J. Slevin | trainer Joseph Patrick O'Brien (14d 5/23) | headgear - | last run 242 days | form 3- | MARKET 15.1% | 09:00 median 4.50 | Matchbook 6.60
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (5/23), last 14 days
    DATA against: Returns from a 242-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Sir Benji (hrs_63104671) | 3yo G | 154lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 1/42) | headgear h (1st time) | last run 44 days | form 2 | MARKET 11.1% | 09:00 median 5.50 | Matchbook 10.00
    DATA: model 12.0% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 4 Jul Naas Flat 7f Good 5/6; 27 Jul Galway Flat 12.4f Good 11/15; 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 2/13 fig 106
    DATA for: Best recent form figure 106, 18 lb above field average; Last-run finishing speed +4.8% vs that field (finished strongly); First-time headgear
- Ohara (hrs_53994024) | 3yo G | 154lb | OR - | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/7) | headgear - | last run 59 days | form - | MARKET 7.6% | 09:00 median 10.00 | Matchbook 12.50
    DATA: model 10.0% | style Midfield (led 8% of runs) | runs in data 8 | last 3: 30 Aug Goodwood Flat 11.2f Soft 4/6; 19 Sep Chester Flat 10.3f Heavy 4/9; 19 Oct Pontefract Flat 10f Heavy 3/9 fig 82
    DATA for: Last-run finishing speed +3.2% vs that field (finished strongly)
    DATA against: First run over hurdles in our data
- Itica (hrs_58033759) | 3yo G | 154lb | OR - | draw 0 | jockey Daniel King | trainer Andrew McNamara (14d 0/1) | headgear - | last run 69 days | form - | MARKET 6.9% | 09:00 median 11.00 | Matchbook 13.50
    DATA: model 7.0% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 10 Sep Doncaster Flat 11.9f Good To Soft 7/9; 25 Sep Haydock Flat 14f Soft 2/5; 9 Oct York Flat 13.9f Good To Soft 4/9
    DATA against: First run over hurdles in our data
- Storzando (hrs_66494225) | 3yo G | 154lb | OR - | draw 0 | jockey Charlie O'Dwyer(3) | trainer Conor O'Dwyer (14d 0/4) | headgear - | last run 63 days | form - | MARKET 2.7% | 09:00 median 23.00 | Matchbook 44.00
    DATA: model 12.7% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 19 Sep Gowran Park Flat 9.5f Yielding To Soft 4/10; 30 Sep Bellewstown Flat 7.9f Soft To Heavy 2/8; 15 Oct Curragh (IRE) Flat 9f Yielding To Soft 2/19 fig 68
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data
- Nustty (hrs_17393692449) | 3yo G | 154lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 1/42) | headgear - | last run 32 days | form U | MARKET 2.2% | 09:00 median 41.00 | Matchbook 38.00
    DATA: model 5.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 Oct Roscommon Flat 10.4f Soft 8/11; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding UR/15
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Plug In Hybrid (hrs_17390264108) | 3yo G | 154lb | OR - | draw 0 | jockey Donagh Meyler | trainer Noel Meade (14d 0/6) | headgear - | last run 52 days | form U | MARKET 1.3% | 09:00 median 41.00 | Matchbook 150.00
    DATA: model 5.9% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 31 Aug Roscommon Flat 12.1f Good To Yielding 6/15; 26 Sep Curragh Flat 10f Yielding 16/18; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy UR/10
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 1 jumps runs
- Tanzanite Diamond (hrs_57255184) | 3yo G | 154lb | OR - | draw 0 | jockey Patrick M O'Brien(5) | trainer Adrian McGuinness (14d 3/23) | headgear - | last run 21 days | form 7 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 120.00
    DATA: model 8.5% | style Leader (led 29% of runs) | runs in data 11 | last 3: 5 Oct Killarney Flat 11.2f Soft 4/12; 15 Oct Curragh (IRE) Flat 14f Yielding To Soft 18/21; 26 Nov Thurles (IRE) Hurdle 16f Good 7/10 fig 93
    DATA for: Best recent form figure 93, 5 lb above field average
- Eschweiler (hrs_52297490) | 3yo G | 154lb | OR - | draw 0 | jockey Sean Cleary-Farrell(7) | trainer Barry J Fitzgerald (14d 0/1) | headgear h (1st time) | last run 57 days | form - | MARKET 0.9% | 09:00 median 126.00 | Matchbook 90.00
    DATA: model 2.9% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 12 Jun Gowran Park Flat 7f Yielding 12/12; 9 Oct Dundalk Flat 7f Standard 14/14; 21 Oct Navan (IRE) Flat 6f Yielding 21/21
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; First run over hurdles in our data
- Matada (hrs_63104657) | 3yo G | 154lb | OR - | draw 0 | jockey Eoin Staples(5) | trainer Gavin Cromwell (14d 1/42) | headgear - | last run 32 days | form 9 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 95.00
    DATA: model 1.7% | style Held up (led 4% of runs) | runs in data 4 | last 3: 5 May Gowran Park Flat 8f Good To Yielding 12/16; 23 May Curragh Flat 10f Good 14/15; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 9/15 fig 86
    DATA against: Poor recent finishing positions
- Captain Con (hrs_54998048) | 3yo G | 154lb | OR - | draw 0 | jockey Sam Ewing | trainer Noel Meade (14d 0/6) | headgear - | last run 22 days | form 7 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 8.3% | style Prominent (led 43% of runs) | runs in data 8 | last 3: 5 Sep Navan Flat 10f Good 10/21; 11 Sep Ballinrobe Hurdle 18f Good To Yielding 7/13; 25 Nov Dundalk (AW) (IRE) Flat 16f Standard 11/14 fig 38
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Poor recent finishing positions
- Pimlico Piranha (hrs_65519776) | 3yo C | 154lb | OR - | draw 0 | jockey Kieren Buckley | trainer Brendan W Duke (14d 0/0) | headgear - | last run 57 days | form - | MARKET 0.6% | 09:00 median 151.00 | Matchbook 190.00
    DATA: model 3.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 26 Jun Curragh Flat 10f Good 10/11; 12 Aug Gowran Park Flat 9.5f Good To Firm 15/16; 21 Oct Navan (IRE) Flat 14f Yielding 23/23
    DATA against: Poor recent finishing positions; First run over hurdles in our data
- The Monday Club (hrs_65938936) | 3yo G | 154lb | OR - | draw 0 | jockey Ricky Doyle | trainer Brendan W Duke (14d 0/0) | headgear t (1st time) | last run 80 days | form - | MARKET 0.6% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 4.6% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 6 Aug Leopardstown Flat 9f Good 14/14; 15 Sep Punchestown Flat 9.1f Good 9/14; 28 Sep Down Royal Flat 11f Good To Yielding 12/14
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; First run over hurdles in our data
- Moon Aura (hrs_63422506) | 3yo F | 147lb | OR 84 | draw 0 | jockey Shane Markey(7) | trainer C A McBratney (14d 0/5) | headgear p | last run 26 days | form P708 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 250.00
    DATA: model 6.1% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 31 Oct Down Royal (IRE) Hurdle 17f Good 7/8; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 10/15 fig 66; 21 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 8/10
    DATA against: Best recent form figure 66, 22 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 4 jumps runs
- Pilbara Kid (hrs_17395901523) | 3yo F | 147lb | OR - | draw 0 | jockey Caragh Monaghan(7) | trainer Ian Patrick Donoghue (14d 1/12) | headgear - | last run 26 days | form 0 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 320.00
    DATA: model 2.3% | style Unknown | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 10/10
    DATA against: Last-run finishing speed -5.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 12:57 Punchestown | race_id rac_32307758977 | Support Your On-Course Bookmakers Maiden Hurdle
Hurdle |  | 2m0f0y | going Yielding To Soft | Turf | 25 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Petit Secret (hrs_34760250) | 7yo G | 166lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 8/39) | headgear - | last run 194 days | form 1/38-F | MARKET 23.6% | 09:00 median 2.75 | Matchbook 3.50
    DATA: model 7.9% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 2 Mar Leopardstown Hurdle 16f Soft To Heavy 3/16; 4 Apr Fairyhouse Hurdle 20f Yielding To Soft 8/25; 6 Jun Punchestown Hurdle 19.2f Good To Yielding F/17
    DATA for: Trainer 21% wins (8/39), last 14 days
    DATA against: Returns from a 194-day break; Race comments mention jumping mistakes in 2 of its last 3 runs; Fell or unseated in 1 of its last 3 jumps runs
- Bulgaden Castle (hrs_50433124) | 5yo G | 166lb | OR 116 | draw 0 | jockey Harry Cobden | trainer P. J. Rothwell (14d 2/30) | headgear - | last run 53 days | form 3222-5 | MARKET 23.5% | 09:00 median 2.50 | Matchbook 4.40
    DATA: model 23.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Feb Punchestown Hurdle 16.7f Soft 2/16; 7 Mar Gowran Park Hurdle 16.2f Heavy 2/18; 25 Oct Galway (IRE) Hurdle 21.5f Soft 5/12 fig 101
    DATA for: Best recent form figure 101, 7 lb above field average; Good recent finishing positions
- Blue Rebel (hrs_17395851459) | 4yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 5/59) | headgear - | last run 18 days | form 1-8 | MARKET 17.3% | 09:00 median 3.75 | Matchbook 4.90
    DATA: model 2.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 29 Nov Fairyhouse (IRE) NH Flat 16f Yielding 8/16 fig 96
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Kill Vanhowe (hrs_51341507) | 5yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer A. J. Martin (14d 0/3) | headgear - | last run 237 days | form 2129- | MARKET 8.5% | 09:00 median 6.50 | Matchbook 13.00
    DATA: model 5.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 6 Apr Cork NH Flat 19f Good To Yielding 2/8; 24 Apr Perth NH Flat 16.2f Good 9/11
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Returns from a 237-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Way With Words (hrs_61456150) | 4yo G | 166lb | OR - | draw 0 | jockey  | trainer J P Dempsey (14d 1/4) | headgear - | last run 26 days | form 2-29 | MARKET 4.5% | 09:00 median 13.00 | Matchbook 23.00
    DATA: model 10.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Mar Leopardstown NH Flat 16f Soft To Heavy 2/8; 6 Oct Galway NH Flat 16.6f Yielding To Soft 2/8; 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 9/22
    DATA for: Good recent finishing positions
- Alfalfa (hrs_26116748) | 8yo G | 166lb | OR - | draw 0 | jockey Mr D Doyle(5) | trainer Timothy Doyle (14d 0/3) | headgear - | last run 14 days | form 5 | MARKET 3.9% | 09:00 median 15.00 | Matchbook 25.00
    DATA: model 6.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 4 Oct Curragh Flat 12f Yielding 3/12; 15 Oct Curragh (IRE) Flat 14f Yielding To Soft 12/21 fig 57; 3 Dec Thurles (IRE) Hurdle 16f Good To Yielding 5/15 fig 98
    DATA for: Best recent form figure 98, 4 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Kinbara Fiftyfifty (hrs_63388801) | 4yo G | 166lb | OR - | draw 0 | jockey Sam Ewing | trainer Rory Anthony Devine (14d 0/5) | headgear - | last run 42 days | form 0-4 | MARKET 2.7% | 09:00 median 21.00 | Matchbook 38.00
    DATA: model 2.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 28 Apr Punchestown NH Flat 16.6f Yielding 14/18; 5 Nov Clonmel (IRE) Hurdle 16.5f Good 4/11 fig 105
    DATA for: Best recent form figure 105, 11 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Attaho (hrs_39699051) | 6yo G | 166lb | OR - | draw 0 | jockey Conor Brassil(3) | trainer Martin Brassil (14d 0/2) | headgear ht | last run 16 days | form 89/P-7 | MARKET 1.9% | 09:00 median 51.00 | Matchbook 29.00
    DATA: model 2.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 7/14 fig 79
    DATA against: Best recent form figure 79, 15 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Baldilou (hrs_17394332851) | 5yo G | 166lb | OR - | draw 0 | jockey Phillip Enright | trainer Mark Michael McNiff (14d 0/3) | headgear - | last run 23 days | form P23-46 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 65.00
    DATA: model 3.1% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 23 Oct Sligo (IRE) Hurdle 20.5f Yielding 4/9 fig 95; 24 Nov Tramore (IRE) Hurdle 16f Soft To Heavy 6/15
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Bambi Fever (hrs_17389189818) | 5yo M | 159lb | OR - | draw 0 | jockey John Shinnick | trainer Timothy Townend (14d 0/0) | headgear - | last run 21 days | form 8280 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 85.00
    DATA: model 4.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 3 Sep Kilbeggan NH Flat 19f Good To Yielding 2/10; 13 Oct Punchestown NH Flat 16.2f Good 8/14; 26 Nov Thurles (IRE) Hurdle 16f Good 11/17
    DATA against: Last-run finishing speed -2.7% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Deja Bleu (hrs_17396232154) | 5yo G | 166lb | OR - | draw 0 | jockey P J O'Hanlon | trainer Dermot A McLoughlin (14d 0/12) | headgear - | last run - days | form - | MARKET 1.2% | 09:00 median 51.00 | Matchbook 90.00
    DATA: model 3.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Forever Optimistic (hrs_17392518031) | 4yo G | 166lb | OR - | draw 0 | jockey Philip Byrnes | trainer Edward Cawley (14d 0/4) | headgear - | last run - days | form - | MARKET 1.2% | 09:00 median 67.00 | Matchbook 80.00
    DATA: model 3.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mrs Wright (hrs_17394884598) | 4yo F | 159lb | OR - | draw 0 | jockey Sean Flanagan | trainer Paul Nolan (14d 2/23) | headgear - | last run 12 days | form 60 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 70.00
    DATA: model 2.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 6/14 fig 81; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 16/26
    DATA against: Best recent form figure 81, 13 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Getinthekew (hrs_17396014167) | 4yo G | 166lb | OR - | draw 0 | jockey  | trainer E Sheehy (14d 0/2) | headgear - | last run 21 days | form 7U-787 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 70.00
    DATA: model 2.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 7/18
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Prophet's Path (hrs_42452130) | 5yo G | 166lb | OR - | draw 0 | jockey Brian Hayes | trainer Liam P Cusack (14d 0/2) | headgear - | last run 19 days | form 0 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 65.00
    DATA: model 1.5% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 4 Oct Curragh Flat 12f Yielding 11/12; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 23/25
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- A Soldier's Rose (hrs_17396230068) | 5yo M | 159lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Paul Nolan (14d 2/23) | headgear - | last run 12 days | form F-0 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 65.00
    DATA: model 1.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 20/26
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Ocean Warrior (hrs_17396236326) | 5yo G | 166lb | OR - | draw 0 | jockey Simon Torrens | trainer Karl Thornton (14d 0/2) | headgear h (1st time) | last run 11 days | form F-9 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 75.00
    DATA: model 2.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 6 Dec Cork (IRE) Hurdle 17.5f Yielding To Soft 9/20
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Rocky Alfonso (hrs_7000000714) | 4yo G | 166lb | OR - | draw 0 | jockey  | trainer John Joseph Hanlon (14d 0/7) | headgear - | last run 12 days | form 45300 | MARKET 0.8% | 09:00 median 126.00 | Matchbook 90.00
    DATA: model 3.8% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 6 Oct Galway NH Flat 16.6f Yielding To Soft 3/8; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 10/12; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 14/17
    DATA against: Last-run finishing speed -4.9% vs that field (faded)
- Robbie Diamonds (hrs_64135253) | 4yo G | 166lb | OR - | draw 0 | jockey J. J. Slevin | trainer P. A. Fahy (14d 1/8) | headgear - | last run 60 days | form 0-679 | MARKET 0.8% | 09:00 median 151.00 | Matchbook 70.00
    DATA: model 1.9% | style Held up (led 4% of runs) | runs in data 4 | last 3: 9 May Killarney NH Flat 17f Good To Yielding 6/13; 2 Oct Gowran Park Hurdle 16.4f Good 7/13; 18 Oct Limerick (IRE) Hurdle 16.5f Good To Yielding 9/11
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 2 runs; Pace: steady gallop likely, hard to come from off the pace
- Bubbly Irene (hrs_52087203) | 6yo M | 159lb | OR - | draw 0 | jockey Alan O'Sullivan(5) | trainer W J Burke (14d 0/0) | headgear - | last run 16 days | form 0/0-9 | MARKET 0.6% | 09:00 median 201.00 | Matchbook 75.00
    DATA: model 1.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 9/14
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Rossie Girl (hrs_17394886684) | 4yo F | 159lb | OR - | draw 0 | jockey Jordan Gainford | trainer Paul Nolan (14d 2/23) | headgear - | last run 12 days | form 00 | MARKET 0.6% | 09:00 median 201.00 | Matchbook 70.00
    DATA: model 1.6% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 13/14; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 15/17
    DATA against: Last-run finishing speed -6.4% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Berkshire Echo (hrs_52451651) | 6yo G | 166lb | OR - | draw 0 | jockey Liam McKenna(3) | trainer Martin Hassett (14d 0/4) | headgear - | last run 11 days | form 0/4-00 | MARKET 0.6% | 09:00 median 201.00 | Matchbook 70.00
    DATA: model 1.8% | style Held up (led 8% of runs) | runs in data 2 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 12/15; 6 Dec Cork (IRE) Hurdle 17.5f Yielding To Soft 16/20
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Jetson Jane (hrs_17395156821) | 4yo F | 159lb | OR - | draw 0 | jockey Ross Berry(7) | trainer Paul Nolan (14d 2/23) | headgear - | last run 12 days | form 000 | MARKET 0.6% | 09:00 median 201.00 | Matchbook 75.00
    DATA: model 1.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 12/17; 24 Nov Tramore (IRE) Hurdle 16f Soft To Heavy 11/15; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 16/17
    DATA against: Last-run finishing speed -7.7% vs that field (faded); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Two Pats (hrs_17395288239) | 5yo G | 166lb | OR - | draw 0 | jockey Richard Condon(5) | trainer Louise G Lyons (14d 0/0) | headgear t | last run 19 days | form 90 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 1.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 12 Nov Thurles (IRE) Hurdle 20f Good 9/11; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 24/25
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Mirrorbelle (hrs_17391403064) | 5yo M | 159lb | OR - | draw 0 | jockey Carl Millar(5) | trainer E D Delany (14d 0/1) | headgear - | last run 12 days | form P00 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 0.7% | style Held up (led 4% of runs) | runs in data 3 | last 3: 13 Oct Punchestown Hurdle 20f Good PU/13; 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 15/15; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 24/26
    DATA against: Last-run finishing speed -9.3% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 1:27 Punchestown | race_id rac_32307760914 | Follow The Action With Racecard.ie Mares Handicap Hurdle
Hurdle |  | 2m0f0y | going Yielding To Soft | Turf | 14 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Mo Ghille Mar, Potters Queen, Tingarran Express). A contested lead should set things up for horses coming from behind.
- Powerful Rosie (hrs_57654569) | 4yo F | 145lb | OR 89 | draw 0 | jockey Harry Sexton(7) | trainer Liz Doyle (14d 0/6) | headgear - | last run 21 days | form 056-8F | MARKET 19.8% | 09:00 median 4.00 | Matchbook 4.60 | CHECK (skip line 3.80)
    comment: Powerful Rosie fell last time out and is winless in her last five, with an eighth and a sixth before that, so she is hard to fancy under 145 lb.
    DATA: model 7.2% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 2 Apr Clonmel Hurdle 15.9f Soft 6/16; 4 May Down Royal Hurdle 17.4f Good 8/20; 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding F/18
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 89, 10 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 4 jumps runs
- Galileo Springs (hrs_412712069) | 6yo M | 165lb | OR 109 | draw 0 | jockey Conor Smithers(7) | trainer Martin Brassil (14d 0/2) | headgear t | last run 30 days | form 213-F1 | MARKET 19.5% | 09:00 median 4.00 | Matchbook 4.70
    comment: A 30-day break is no concern, and she has run over today's trip and going, though 165 lb is a notable burden.
    DATA: model 12.3% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 21 Sep Listowel Flat 12f Yielding 7/11; 15 Oct Curragh (IRE) Flat 14f Yielding To Soft 4/21 fig 65; 17 Nov Limerick (IRE) Hurdle 16f Heavy 1/9 fig 111
    DATA for: Best recent form figure 111, 15 lb above field average; Official rating 109, 10 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average; Fell or unseated in 1 of its last 2 jumps runs
- Maxios Prime (hrs_46450201) | 5yo M | 157lb | OR 101 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/30) | headgear p (1st time) | last run 23 days | form 434-P5 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 9.20
    comment: The risk is a pulled up two starts back and a fifth last time, plus 157 lb.
    DATA: model 12.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 21 Mar Navan Hurdle 16f Soft To Heavy 4/12; 11 May Killarney Hurdle 20.2f Good To Yielding PU/12; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 5/10
    DATA for: First-time headgear; Pace: a contested lead should suit its hold-up style
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Cathryns Ruby (hrs_40786669) | 9yo M | 163lb | OR 107 | draw 0 | jockey Alan O'Sullivan(5) | trainer Patrick T Foley (14d 0/6) | headgear t | last run 30 days | form 336-14 | MARKET 9.7% | 09:00 median 8.00 | Matchbook 9.60
    comment: Cathryns Ruby arrives in solid recent form, a fourth last time out and a winner two starts back, and she has run over today's trip and going before.
    DATA: model 14.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 4 Mar Naas Hurdle 18.8f Soft To Heavy 6/11; 25 Oct Wexford (IRE) Hurdle 17f Soft 1/13 fig 106; 17 Nov Limerick (IRE) Hurdle 16f Heavy 4/9 fig 87
    DATA for: Best recent form figure 106, 10 lb above field average; Official rating 107, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average
- Louve D'Irlande (hrs_56655144) | 5yo M | 166lb | OR 110 | draw 0 | jockey Sean O'Keeffe | trainer Paul Nolan (14d 2/23) | headgear - | last run 53 days | form 010-5 | MARKET 6.6% | 09:00 median 8.75 | Matchbook 19.50
    comment: Louve D'Irlande was a fifth last time out and a winner three starts back, and she has run on today's going, but 53 days off and 166 lb on her back give her plenty to do.
    DATA: model 4.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 Mar Cheltenham Hurdle 16.8f Good 20/22; 25 Oct Wexford (IRE) Hurdle 20.5f Soft 5/7 fig 90
    DATA for: Official rating 110, 11 lb above field average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 90, 6 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights); Carries 11 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Potters Queen (hrs_17394784470) | 5yo M | 156lb | OR 100 | draw 0 | jockey Phillip Enright | trainer G Mangan (14d 0/2) | headgear ht | last run 21 days | form 3P-P44 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 15.50
    comment: Potters Queen has been fourth in her last two starts, which is a step up from the pulled-up efforts before them, and she's fresh enough after 21 days and has run over today's trip.
    DATA: model 4.3% | style Leader (led 38% of runs) | runs in data 3 | last 3: 1 Nov Cork (IRE) Hurdle 16f Good To Yielding PU/19; 12 Nov Thurles (IRE) Hurdle 20f Good 4/11 fig 82; 26 Nov Thurles (IRE) Hurdle 16f Good 4/17 fig 95
    DATA for: Last-run finishing speed +5.1% vs that field (finished strongly)
    DATA against: Pulled up in 1 of its last 3 jumps runs; Pace: likely to be taken on for the lead
- Foxy Footprints (hrs_51186051) | 5yo M | 146lb | OR 90 | draw 0 | jockey Josh Williamson(3) | trainer M F Morris (14d 0/3) | headgear - | last run 12 days | form 490-6 | MARKET 5.6% | 09:00 median 13.00 | Matchbook 17.00
    comment: Foxy Footprints is winless in her last four, finishing sixth last time out, unplaced two starts back, ninth three starts back and fourth four starts back, so she is hard to fancy.
    DATA: model 4.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 6/26
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 90, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Miss Georgina (hrs_52055955) | 6yo M | 152lb | OR 96 | draw 0 | jockey Danny Mullins | trainer Andrew Lee (14d 0/0) | headgear - | last run 25 days | form 443-7P | MARKET 5.6% | 09:00 median 13.00 | Matchbook 18.00
    comment: Pulled up last time out, a seventh two starts back and a third three starts back, so Miss Georgina is winless in her last five and arrives off a 25-day break.
    DATA: model 8.4% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 26 Mar Clonmel Hurdle 18.9f Soft 3/12; 10 May Cork Hurdle 19.2f Good 7/15; 22 Nov Cork (IRE) Chase 21f Yielding To Soft PU/13
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Chosen Shant (hrs_23828336) | 10yo M | 152lb | OR 96 | draw 0 | jockey J. J. Slevin | trainer Aengus King (14d 0/2) | headgear p | last run 42 days | form 636434 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 21.00
    comment: Chosen Shant has been consistent without a win, finishing fourth last time out and third two starts back, and she has run over today's trip and going before.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 11 Oct Cork Chase 17.6f Good 4/7; 25 Oct Wexford (IRE) Hurdle 17f Soft 3/13 fig 91; 5 Nov Clonmel (IRE) Chase 21f Good To Yielding 4/4 fig 104
    DATA for: Best recent form figure 104, 8 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Aged 10, older than most of this field
- Tingarran Express (hrs_29212813) | 9yo M | 152lb | OR 96 | draw 0 | jockey Carl Millar(5) | trainer Miss Denise Marie O'Shea (14d 0/0) | headgear t | last run 16 days | form 629350 | MARKET 3.6% | 09:00 median 19.00 | Matchbook 29.00
    comment: Tingarran Express is winless in her last six, though a third three starts back and a second five starts back show she can get involved, and she has run over today's trip and going.
    DATA: model 9.8% | style Leader (led 43% of runs) | runs in data 7 | last 3: 14 Aug Tramore Hurdle 16.4f Good 3/9; 8 Oct Tramore Hurdle 16f Yielding 5/9; 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 11/16 fig 83
    DATA against: Best recent form figure 83, 13 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Pace: likely to be taken on for the lead
- Mo Ghille Mar (hrs_36035454) | 5yo M | 166lb | OR 110 | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/7) | headgear p | last run 40 days | form 415352 | MARKET 3.5% | 09:00 median 17.00 | Matchbook 38.00
    comment: Mo Ghille Mar arrives on the back of a second last time out, with a win five starts back in a consistent recent record, and she has run over today's trip and going before.
    DATA: model 7.2% | style Prominent (led 43% of runs) | runs in data 13 | last 3: 10 Oct Fairyhouse Chase 16.5f Good 3/6; 28 Oct Newton Abbot Chase 16.5f Good To Soft 5/5; 7 Nov Gowran Park (IRE) Chase 16f Good 2/4 fig 108
    DATA for: Best recent form figure 108, 12 lb above field average; Official rating 110, 11 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 11 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Little Bonnie (hrs_58596587) | 4yo F | 150lb | OR 94 | draw 0 | jockey Peter Smithers(5) | trainer Padraig Roche (14d 0/5) | headgear - | last run 73 days | form 60-6 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 34.00
    comment: Little Bonnie is yet to win in her last three, finishing sixth last time out, unplaced next, then a sixth, and she returns after 73 days off carrying 150 lb off an official mark of 94.
    DATA: model 5.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Oct Fairyhouse Hurdle 20f Good 6/10
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Saoirses Choice (hrs_64780996) | 6yo M | 150lb | OR 94 | draw 0 | jockey Alix Balfe(7) | trainer Francis Casey (14d 0/0) | headgear t | last run 21 days | form 499U6 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 55.00
    comment: Saoirses Choice is winless in her last five, with a sixth last time out after unseating two runs earlier, though she has run over today's trip and going and returns after 21 days.
    DATA: model 1.3% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 28 Aug Down Royal Hurdle 17.4f Good UR/10; 10 Oct Naas Flat 7f Soft 10/11; 26 Nov Thurles (IRE) Hurdle 16f Good 6/17 fig 83
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly)
    DATA against: Best recent form figure 83, 13 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Poor recent finishing positions; Fell or unseated in 1 of its last 3 jumps runs
- Pink Sheet Pony (hrs_58065567) | 4yo F | 145lb | OR 89 | draw 0 | jockey Patrick M O'Brien(5) | trainer John G Carr (14d 0/2) | headgear h (1st time) | last run 9 days | form 006 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 95.00
    DATA: model 2.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 17/17; 24 Nov Tramore (IRE) Hurdle 16f Soft To Heavy 12/15; 8 Dec Punchestown (IRE) Hurdle 16.5f Good To Yielding 6/6 fig 88
    DATA for: Carries 10 lb less than average; First-time headgear; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 88, 8 lb below field average; Official rating 89, 10 lb below field average; Last-run finishing speed -2.8% vs that field (faded); Poor recent finishing positions

## 1:57 Punchestown | race_id rac_32307762851 | Overround LIVE Sponsored By Matchbook Handicap Hurdle
Hurdle |  | 2m0f0y | going Yielding To Soft | Turf | 16 runners | rating band 0-100 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Wild Wild Wind (hrs_51650025) | 5yo M | 153lb | OR 83 | draw 0 | jockey Cian Quirke | trainer M A Cahill (14d 0/4) | headgear - | last run 16 days | form 2842-4 | MARKET 17.9% | 09:00 median 4.33 | Matchbook 5.00 | CHECK (skip line 4.11)
    DATA: model 15.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 2 Apr Clonmel Hurdle 15.9f Soft 4/16; 16 Apr Limerick Hurdle 16.2f Soft To Heavy 2/14; 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 4/16 fig 85
- Diamond Dollar (hrs_37890776) | 7yo G | 166lb | OR 96 | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/7) | headgear - | last run 52 days | form 511F-P | MARKET 10.9% | 09:00 median 6.50 | Matchbook 8.80
    comment: Diamond Dollar won twice in his last five starts, taking a win three starts back and another four starts back, and has run over today's trip and going before.
    DATA: model 10.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 11 Jan Punchestown Chase 19.5f Soft 1/11; 20 Jan Down Royal Chase 24f Yielding To Soft F/8; 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19
    DATA for: Official rating 96, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Lizzymac (hrs_58596650) | 5yo M | 152lb | OR 82 | draw 0 | jockey Conor Smithers(7) | trainer Maike Magnussen (14d 1/1) | headgear - | last run 16 days | form 8067-6 | MARKET 9.7% | 09:00 median 8.00 | Matchbook 9.00
    comment: Lizzymac is hard to fancy, winless in her last five and finishing sixth, seventh, sixth, unplaced and eighth, with a sixth last time out only 16 days ago.
    DATA: model 3.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 12 Jan Punchestown Hurdle 19.3f Soft To Heavy 6/10; 16 Apr Limerick Hurdle 19.3f Soft To Heavy 7/14; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 6/15 fig 79
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 82, 5 lb below field average; Poor recent finishing positions
- Lakota Blue (hrs_45855292) | 5yo G | 167lb | OR 97 | draw 0 | jockey Mr N. McParlan | trainer Sean McParlan (14d 0/1) | headgear t (1st time) | last run 167 days | form /363-9 | MARKET 8.5% | 09:00 median 7.50 | Matchbook 13.00
    comment: The main risk is a ninth last time out and a 167-day absence.
    DATA: model 6.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 3 Jul Wexford Hurdle 17.2f Good 9/13
    DATA for: Official rating 97, 10 lb above field average; First-time headgear
    DATA against: Carries 10 lb more than average; Returns from a 167-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Jack's Sister (hrs_57942066) | 5yo M | 160lb | OR 90 | draw 0 | jockey Simon Torrens | trainer Patrick T Foley (14d 0/6) | headgear p (1st time) | last run 21 days | form 6-48 | MARKET 7.4% | 09:00 median 8.50 | Matchbook 14.50
    comment: Jack's Sister is winless in her last three, finishing eighth last time out, a fourth two starts back and a sixth three starts back, though she has run over today's trip and returns after 21 days.
    DATA: model 6.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 18 Feb Punchestown Hurdle 20.1f Soft 6/7; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 4/7 fig 95; 26 Nov Thurles (IRE) Hurdle 16f Good 8/17 fig 77
    DATA for: Best recent form figure 95, 13 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); First-time headgear
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs; Pace: steady gallop likely, hard to come from off the pace
- Centaq (hrs_51373665) | 6yo G | 152lb | OR 82 | draw 0 | jockey Alix Balfe(7) | trainer Dermot A McLoughlin (14d 0/12) | headgear tp | last run 35 days | form 4682P6 | MARKET 6.9% | 09:00 median 11.00 | Matchbook 14.50
    comment: Centaq was sixth last time out after being pulled up two starts back, though a second three starts back shows he can bounce back, and he has run over today's trip and going.
    DATA: model 9.8% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 18 Sep Downpatrick Hurdle 17.8f Good 2/12; 9 Oct Downpatrick Hurdle 17.3f Good PU/8; 12 Nov Thurles (IRE) Hurdle 16f Good 6/17 fig 81
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 82, 5 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Mary's Pride (hrs_24506503) | 9yo G | 164lb | OR 94 | draw 0 | jockey Sarah Kavanagh(7) | trainer Edward Cawley (14d 0/4) | headgear p | last run 32 days | form -27060 | MARKET 6.8% | 09:00 median 11.00 | Matchbook 14.00
    comment: Mary's Pride has run over today's trip and on this going, and a second five starts back shows the ability is there, though he's been unplaced last time out.
    DATA: model 9.0% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 12 Jul Sligo Hurdle 17.4f Good 10/12; 19 Sep Navan Hurdle 15.8f Good 6/13; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 12/25
    DATA for: Official rating 94, 7 lb above field average
    DATA against: Poor recent finishing positions; Carries 7 lb more than average; Aged 9, older than most of this field
- Sapphire Jewel (hrs_63171402) | 4yo F | 160lb | OR 90 | draw 0 | jockey Michael Kenneally(3) | trainer Colin Motherway (14d 0/1) | headgear - | last run 23 days | form 30-660 | MARKET 6.4% | 09:00 median 12.00 | Matchbook 14.00
    comment: Sapphire Jewel is winless in her last five, with an unplaced effort last time out and a pair of sixths before that, though a third five starts back shows she can pick up a cheque.
    DATA: model 5.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 2 Oct Gowran Park Hurdle 16.4f Good 6/13; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 6/11 fig 90; 24 Nov Tramore (IRE) Hurdle 16f Soft To Heavy 10/15
    DATA for: Best recent form figure 90, 8 lb above field average
    DATA against: Poor recent finishing positions
- Convincing (hrs_42715358) | 5yo G | 163lb | OR 93 | draw 0 | jockey Eoghan Finegan(5) | trainer Ciaran Murphy (14d 0/8) | headgear b | last run 16 days | form 7-1408 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 17.00
    DATA: model 6.0% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 10 Sep Laytown Flat 7f Standard 8/9; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 18/22; 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 8/16 fig 89
    DATA for: Best recent form figure 89, 7 lb above field average; Official rating 93, 6 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Carries 6 lb more than average
- Ballyteigue Bay (hrs_52741920) | 6yo G | 160lb | OR 90 | draw 0 | jockey Ross Berry(7) | trainer J A Berry (14d 0/0) | headgear - | last run 56 days | form 0P-856 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 24.00
    comment: Winless in his last five, Ballyteigue Bay has slipped back with a sixth last time out after a fifth two starts back, and has run over today's trip, but 56 days off and 160 lb temper enthusiasm.
    DATA: model 4.4% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 31 May Kilbeggan NH Flat 15.7f Good To Yielding 8/10; 2 Oct Gowran Park Hurdle 16.4f Good 5/20; 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 6/12
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Rough And Tough (hrs_34774978) | 6yo G | 163lb | OR 93 | draw 0 | jockey Jordan Gainford | trainer Michael Mulvany (14d 1/10) | headgear - | last run 19 days | form 800 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 18.00
    comment: Rough And Tough is hard to fancy, unplaced in his last two outings and an eighth three starts back, so he is winless in his last three starts.
    DATA: model 3.7% | style Held up (led 3% of runs) | runs in data 5 | last 3: 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 8/12 fig 80; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 21/22; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 13/25
    DATA for: Official rating 93, 6 lb above field average
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Banphrionsa Alainn (hrs_58565416) | 5yo M | 143lb | OR 73 | draw 0 | jockey Dylan O'Connor(7) | trainer John Joseph Hanlon (14d 0/7) | headgear - | last run 28 days | form -05P09 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 36.00
    comment: Winless in her last five and beaten in all of them, Banphrionsa Alainn was a ninth last time out, 28 days ago, and pulled up three starts back, so she is hard to fancy under 143 lb.
    DATA: model 4.0% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 31 Aug Downpatrick Hurdle 17.8f Good PU/11; 19 Sep Navan Hurdle 19f Good 11/16; 19 Nov Thurles (IRE) Hurdle 16f Good 9/17 fig 65
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 65, 17 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 73, 14 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Zaryagle (hrs_52677590) | 5yo G | 149lb | OR 79 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/30) | headgear p | last run 32 days | form 6P-08P | MARKET 2.5% | 09:00 median 32.00 | Matchbook 36.00
    comment: Carrying 149 lb off an official mark of 79 after 32 days off, he needs to reverse a poor run of finishes.
    DATA: model 4.5% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 7 Aug Wexford Hurdle 20.2f Good 11/14; 10 Oct Fairyhouse Hurdle 16f Good 8/15; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding PU/25
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 79, 8 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs
- Slea Head (hrs_51557604) | 8yo G | 142lb | OR 72 | draw 0 | jockey Sean O'Keeffe | trainer Peter Maher (14d 0/1) | headgear t | last run 14 days | form 00P-P4 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 46.00
    comment: Winless in his last five, Slea Head was a fourth last time out but pulled up in the two runs before that, so he is hard to fancy.
    DATA: model 2.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 Nov Thurles (IRE) Hurdle 16f Good PU/17; 3 Dec Thurles (IRE) Hurdle 16f Good To Yielding 4/15 fig 68
    DATA for: Last-run finishing speed +5.2% vs that field (finished strongly); Carries 15 lb less than average
    DATA against: Best recent form figure 68, 14 lb below field average; Official rating 72, 15 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Tsavo Park (hrs_412693603) | 7yo G | 163lb | OR 93 | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/7) | headgear t | last run 188 days | form P4-875 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 48.00
    DATA: model 4.0% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 8 May Downpatrick Chase 19.5f Good 8/10; 28 May Worcester Hurdle 20f Good 7/9; 12 Jun Market Rasen Chase 19.2f Good 5/6
    DATA for: Official rating 93, 6 lb above field average
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Carries 6 lb more than average; Returns from a 188-day break; Pulled up in 1 of its last 5 jumps runs
- Eagle Doll (hrs_63650139) | 6yo M | 161lb | OR 91 | draw 0 | jockey G B Noonan | trainer Eoin Christopher McCarthy (14d 0/3) | headgear - | last run 14 days | form P-U967 | MARKET 2.0% | 09:00 median 29.00 | Matchbook 70.00
    comment: Eagle Doll is winless in her last five, finishing seventh last time out, a sixth two starts back and a ninth three runs ago, with an unseated and a pulled up before that.
    DATA: model 4.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 9/12 fig 72; 17 Nov Limerick (IRE) Hurdle 18.5f Heavy 6/14 fig 82; 3 Dec Thurles (IRE) Hurdle 16f Good To Yielding 7/15 fig 85
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 2:27 Punchestown | race_id rac_32307764788 | Watch The Matchbook Cheltenham Trail Maiden Hurdle
Hurdle |  | 2m4f0y | going Yielding To Soft | Turf | 13 runners | rating band - | age 4yo+
DATA pace: Lone leader - Sine Qua Non is the only habitual front-runner and may be allowed an easy lead.
- Love Sign d'Aunou (hrs_52055283) | 5yo G | 166lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 8/39) | headgear - | last run 232 days | form 1/108- | MARKET 50.2% | 09:00 median 1.62 | Matchbook 1.82
    DATA: model 11.4% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 25 Jan Naas NH Flat 18.7f Heavy 1/10; 11 Mar Cheltenham NH Flat 16.4f Good 14/21; 29 Apr Punchestown NH Flat 16.6f Yielding 8/10
    DATA for: Trainer 21% wins (8/39), last 14 days
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Returns from a 232-day break; First run over hurdles in our data
- Sine Qua Non (hrs_47345249) | 6yo G | 166lb | OR - | draw 0 | jockey Harry Cobden | trainer Padraig Roche (14d 0/5) | headgear - | last run 25 days | form 3/3P-2 | MARKET 32.2% | 09:00 median 2.38 | Matchbook 2.94
    DATA: model 19.6% | style Leader (led 29% of runs) | runs in data 3 | last 3: 8 Mar Naas Hurdle 19f Soft To Heavy 3/14; 4 Apr Fairyhouse Hurdle 20f Yielding To Soft PU/25; 22 Nov Punchestown (IRE) Hurdle 22f Good To Yielding 2/15 fig 114
    DATA for: Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 3 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Powerful Paddy (hrs_48853826) | 7yo G | 166lb | OR - | draw 0 | jockey Jordan Gainford | trainer Michael Mulvany (14d 1/10) | headgear - | last run 275 days | form 26/22- | MARKET 9.2% | 09:00 median 7.00 | Matchbook 13.00
    DATA: model 23.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 5 Feb Thurles Hurdle 20.4f Soft 2/14; 17 Mar Down Royal Hurdle 17.5f Good To Yielding 2/19
    DATA for: Good recent finishing positions
    DATA against: Returns from a 275-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Bonnie Gold (hrs_52055325) | 5yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 5/59) | headgear - | last run 12 days | form 34-178 | MARKET 1.9% | 09:00 median 26.00 | Matchbook 120.00
    DATA: model 4.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 7/22; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 8/26
    DATA for: Last-run finishing speed +4.7% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Are You There (hrs_65451673) | 7yo M | 159lb | OR - | draw 0 | jockey Gavin Brouder | trainer T M Walsh (14d 2/2) | headgear - | last run 193 days | form 6 | MARKET 1.9% | 09:00 median 29.00 | Matchbook 100.00
    DATA: model 5.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 7 Jun Punchestown NH Flat 16.4f Good 6/10
    DATA for: Last-run finishing speed +4.2% vs that field (finished strongly)
    DATA against: Returns from a 193-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Cloudy Rosie (hrs_17390099314) | 5yo M | 159lb | OR - | draw 0 | jockey Michael Kenneally(3) | trainer Richard Morrissey (14d 0/0) | headgear tp (1st time) | last run 56 days | form 32-437 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 200.00
    DATA: model 7.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 3 Aug Cork NH Flat 18f Good 4/17; 8 Oct Tramore NH Flat 16f Yielding 3/8; 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 7/12
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -3.5% vs that field (faded)
- Shuil Gealanta (hrs_17397002931) | 4yo F | 159lb | OR - | draw 0 | jockey Alan O'Sullivan(5) | trainer John E & Thomas Kiely (14d 0/2) | headgear - | last run - days | form - | MARKET 0.8% | 09:00 median 67.00 | Matchbook 300.00
    DATA: model 4.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Conductor Of War (hrs_17397001888) | 7yo G | 166lb | OR - | draw 0 | jockey Luke Carberry(7) | trainer Anthony McCann (14d 0/4) | headgear - | last run 649 days | form 544/ | MARKET 0.7% | 09:00 median 67.00 | Matchbook 410.00
    DATA: model 5.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 649-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rio Doce (hrs_35828149) | 6yo G | 166lb | OR - | draw 0 | jockey J. J. Slevin | trainer John Andrew Kinsella (14d 0/0) | headgear t | last run 16 days | form 00/5 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 420.00
    DATA: model 9.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 12 Oct Roscommon Flat 12.2f Soft 2/16; 21 Oct Navan (IRE) Flat 14f Yielding 3/23 fig 56; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 5/18
    DATA for: Good recent finishing positions
- Port Mor (hrs_60561025) | 6yo G | 166lb | OR - | draw 0 | jockey Donagh Meyler | trainer Eoin Griffin (14d 0/2) | headgear t | last run 9 days | form P-F | MARKET 0.5% | 09:00 median 151.00 | Matchbook 400.00
    DATA: model 2.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 11 Jan Punchestown Hurdle 16.6f Soft PU/20; 8 Dec Punchestown (IRE) Hurdle 19f Good To Yielding F/15
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs; Pulled up in 1 of its last 2 jumps runs
- All For Brooke (hrs_51185813) | 5yo G | 166lb | OR - | draw 0 | jockey Phillip Enright | trainer Oliver McKiernan (14d 0/2) | headgear t | last run 275 days | form 90/P- | MARKET 0.4% | 09:00 median 201.00 | Matchbook 480.00
    DATA: model 1.3% | style Unknown | runs in data 1 | last 3: 17 Mar Down Royal Hurdle 17.5f Good To Yielding PU/19
    DATA against: Returns from a 275-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Miss Bo Peep (hrs_17394709374) | 6yo M | 159lb | OR - | draw 0 | jockey Sean Flanagan | trainer C A McBratney (14d 0/5) | headgear - | last run 12 days | form 0 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 640.00
    DATA: model 2.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 21/26
    DATA against: Last-run finishing speed -2.1% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Creevybeg (hrs_63586222) | 4yo F | 159lb | OR - | draw 0 | jockey Shane Markey(7) | trainer C A McBratney (14d 0/5) | headgear - | last run 12 days | form 0-00 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 670.00
    DATA: model 1.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 12 Apr Down Royal Hurdle 19.8f Good 14/15; 31 May Kilbeggan Hurdle 19.1f Good To Yielding 12/14; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 17/17
    DATA against: Last-run finishing speed -7.7% vs that field (faded); Poor recent finishing positions

## 2:57 Punchestown | race_id rac_32307766725 | Matchbook Betting Exchange Handicap Hurdle
Hurdle |  | 2m4f0y | going Yielding To Soft | Turf | 25 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (John Dixen, Toor Moon). A fair, even gallop is most likely.
- Comanche Moon (hrs_41090917) | 6yo G | 160lb | OR 92 | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/7) | headgear p | last run 5 days | form 79-023 | MARKET 14.0% | 09:00 median 5.00 | Matchbook 5.60 | CHECK (skip line 4.75)
    comment: Comanche Moon arrives in rising form, third last time out and second two starts back, and he's quick to reappear after just five days, having already run over today's trip and on this going. The risk is that he's yet to win in his last five starts and carries a hefty 160 lb.
    DATA: model 2.7% | style Held up (led 3% of runs) | runs in data 6 | last 3: 16 May Wexford Hurdle 17f Good To Yielding 12/14; 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 2/16 fig 94; 12 Dec Fairyhouse (IRE) Hurdle 20f Yielding To Soft 3/15 fig 94
    DATA for: Best recent form figure 94, 7 lb above field average; Official rating 92, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Jonzac (hrs_40553555) | 6yo G | 149lb | OR 81 | draw 0 | jockey  | trainer Gordon Elliott (14d 5/59) | headgear - | last run 30 days | form P09P-P | MARKET 7.9% | 09:00 median 7.50 | Matchbook 11.50
    comment: Jonzac is yet to win in his last five starts and has been pulled up in three of them, including his last two, so he needs a big bounce back. Off 149 lb and 30 days since his last run, he has little to recommend him on that evidence.
    DATA: model 0.7% | style Held up (led 3% of runs) | runs in data 5 | last 3: 21 Feb Newcastle Hurdle 16.9f Good To Soft 9/12; 5 Mar Haydock Hurdle 21.2f Good To Soft PU/8; 17 Nov Limerick (IRE) Hurdle 21f Heavy PU/14
    DATA against: Poor recent finishing positions; Pulled up in 3 of its last 5 jumps runs
- Tudorista (hrs_54494755) | 5yo M | 162lb | OR 94 | draw 0 | jockey Cian Quirke | trainer Edward F Power (14d 1/4) | headgear - | last run 14 days | form 523371 | MARKET 7.7% | 09:00 median 7.50 | Matchbook 12.00
    comment: Fresh from a win last time out just 14 days ago, Tudorista has also finished third, three starts back, and third again, four starts back, and she has run over today's trip.
    DATA: model 16.3% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 3/15 fig 87; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 7/22 fig 85; 3 Dec Thurles (IRE) Hurdle 22.5f Good To Yielding 1/16 fig 91
    DATA for: Best recent form figure 91, 4 lb above field average; Official rating 94, 8 lb above field average; Last-run finishing speed +7.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Journey So Far (hrs_40095664) | 6yo G | 166lb | OR 98 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 1/42) | headgear - | last run 101 days | form 8-6196 | MARKET 6.5% | 09:00 median 9.25 | Matchbook 13.50
    comment: Journey So Far won three starts back and has run on today's going before, though he returns after 101 days off and was sixth last time out.
    DATA: model 9.5% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 29 May Tramore Chase 21.8f Good 1/10; 2 Aug Galway Chase 22.5f Good 9/18; 7 Sep Galway Hurdle 22.4f Yielding 6/19
    DATA for: Official rating 98, 12 lb above field average; Has won at this trip or further
    DATA against: Carries 12 lb more than average; Returns from a 101-day break
- Shanroe Nelson (hrs_40606013) | 7yo G | 145lb | OR 77 | draw 0 | jockey Daniel King | trainer Karl Thornton (14d 0/2) | headgear - | last run 245 days | form 63P5P- | MARKET 5.7% | 09:00 median 13.00 | Matchbook 11.50
    comment: Shanroe Nelson is hard to fancy, pulled up last time out and returning from a 245-day break, with another pulled up three starts back and yet to win in his last five starts. He has run over today's trip and going and a third four starts back is his best finish, but 145 lb is a big ask.
    DATA: model 5.5% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 21 Feb Fairyhouse Chase 23.8f Heavy PU/13; 12 Mar Limerick Hurdle 22.8f Heavy 5/15; 16 Apr Limerick Hurdle 19.3f Soft To Heavy PU/14
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 77, 9 lb below field average; Returns from a 245-day break; Pulled up in 2 of its last 4 jumps runs
- The Ducks Walk (hrs_48853973) | 8yo G | 160lb | OR 92 | draw 0 | jockey Miss Ella Herbison(7) | trainer N Dooly (14d 0/1) | headgear - | last run 9 days | form 01623U | MARKET 5.6% | 09:00 median 11.00 | Matchbook 15.00
    DATA: model 2.9% | style Held up (led 4% of runs) | runs in data 11 | last 3: 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 2/22 fig 91; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 3/15 fig 90; 8 Dec Punchestown (IRE) Hurdle 24f Yielding UR/20
    DATA for: Best recent form figure 91, 4 lb above field average; Official rating 92, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Toor Moon (hrs_26767713) | 9yo G | 140lb | OR 72 | draw 0 | jockey Ethan O'Sullivan(7) | trainer Ms M Flynn (14d 0/2) | headgear - | last run 9 days | form U0P492 | MARKET 5.6% | 09:00 median 12.00 | Matchbook 14.50
    comment: He did finish second last time out just nine days ago, and has run over today's trip and going before.
    DATA: model 2.2% | style Leader (led 38% of runs) | runs in data 13 | last 3: 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 4/22 fig 73; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 9/16 fig 58; 8 Dec Punchestown (IRE) Hurdle 24f Yielding 2/20 fig 72
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 73, 14 lb below field average; Official rating 72, 14 lb below field average; Pulled up in 1 of its last 5 jumps runs; Aged 9, older than most of this field
- Another Glendaars (hrs_41629490) | 7yo G | 161lb | OR 93 | draw 0 | jockey Danny Mullins | trainer W R Crawford (14d 0/3) | headgear - | last run 160 days | form 67/646 | MARKET 5.5% | 09:00 median 12.00 | Matchbook 15.00
    comment: Another Glendaars is winless in his last five, with a fourth two starts back his best finish among a string of sixth and seventh places, and he returns after a 160-day break.
    DATA: model 6.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 28 May Limerick Hurdle 19.9f Soft 6/9; 13 Jun Downpatrick Hurdle 21.8f Good 4/13; 10 Jul Kilbeggan Hurdle 24.8f Good 6/15
    DATA for: Official rating 93, 7 lb above field average; Last-run finishing speed +4.6% vs that field (finished strongly)
    DATA against: Carries 7 lb more than average; Returns from a 160-day break
- Jacenry (hrs_34652751) | 7yo G | 154lb | OR 86 | draw 0 | jockey Alex Harvey | trainer William Harvey (14d 1/3) | headgear - | last run 9 days | form 7FP/03 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 16.50
    DATA: model 2.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 25 Nov Wetherby Hurdle 24f Good 10/12 fig 88; 8 Dec Punchestown (IRE) Hurdle 24f Good To Yielding 3/20 fig 82
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- La Rocca Lass (hrs_41813891) | 6yo M | 140lb | OR 72 | draw 0 | jockey Conor Stone-Walsh | trainer Ian Patrick Donoghue (14d 1/12) | headgear t | last run 32 days | form 00-05P | MARKET 4.2% | 09:00 median 15.00 | Matchbook 19.50
    comment: La Rocca Lass is hard to fancy after being pulled up last time out, and she is winless in her last five starts, with a fifth two starts back her best finish in that run.
    DATA: model 5.3% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 7 Aug Wexford Hurdle 16.8f Good 10/14; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 5/15 fig 73; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding PU/25
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 73, 14 lb below field average; Official rating 72, 14 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Kalico Leader (hrs_17389190861) | 7yo G | 168lb | OR 100 | draw 0 | jockey Mr Finn Buckley(7) | trainer Edward Buckley (14d 0/3) | headgear h | last run 65 days | form -25F34 | MARKET 3.5% | 09:00 median 19.00 | Matchbook 23.00
    comment: Kalico Leader was fourth last time out, and a third two starts back shows he can get involved, though he is winless in his last five and returns after 65 days off. He has run over today's trip, but 168 lb and an 89 rating, eighth of 22, make this a midfield task.
    DATA: model 4.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 19 Sep Navan Hurdle 21f Good F/15; 1 Oct Clonmel Hurdle 19.7f Good 3/11; 13 Oct Punchestown Hurdle 20f Good 4/13
    DATA for: Official rating 100, 14 lb above field average
    DATA against: Carries 14 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Lady Cosmo (hrs_51341787) | 6yo M | 155lb | OR 87 | draw 0 | jockey Michael Kenneally(3) | trainer R P Cody (14d 0/1) | headgear t (1st time) | last run 14 days | form 168-03 | MARKET 3.4% | 09:00 median 19.00 | Matchbook 24.00
    comment: Lady Cosmo bounced back with a third last time out just 14 days ago, and she has a win five starts back, but the unplaced run, eighth and sixth in between show inconsistency, while 155 lb is a hefty burden off a mark of 87.
    DATA: model 2.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 12 Apr Down Royal Hurdle 19.8f Good 8/15; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 10/22; 3 Dec Thurles (IRE) Hurdle 22.5f Good To Yielding 3/16 fig 92
    DATA for: Best recent form figure 92, 5 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +7.3% vs that field (finished strongly); First-time headgear
- Bumble Bee Bet (hrs_35123536) | 8yo G | 165lb | OR 97 | draw 0 | jockey Miss A L Fitzgibbon | trainer Charles Byrnes (14d 0/7) | headgear - | last run 1191 days | form 15982/ | MARKET 3.4% | 09:00 median 13.00 | Matchbook 40.00
    DATA: model 3.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 97, 11 lb above field average
    DATA against: Carries 11 lb more than average; Returns from a 1191-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Menez Are (hrs_17392714115) | 4yo G | 153lb | OR 85 | draw 0 | jockey Phillip Enright | trainer Paul John Gilligan (14d 0/2) | headgear - | last run 28 days | form 5P-086 | MARKET 3.0% | 09:00 median 21.00 | Matchbook 28.00
    comment: The main risk is that those finishes show no sign yet of a breakthrough.
    DATA: model 1.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 25 Sep Listowel Hurdle 18.6f Good To Yielding 11/15; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 8/20; 19 Nov Thurles (IRE) Hurdle 16f Good 6/12 fig 95
    DATA for: Best recent form figure 95, 8 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped)
    DATA against: Poor recent finishing positions
- Yolanda's Star (hrs_59928169) | 6yo M | 157lb | OR 89 | draw 0 | jockey Sarah Kavanagh(7) | trainer Edward F Power (14d 1/4) | headgear - | last run 149 days | form 0835 | MARKET 2.8% | 09:00 median 22.00 | Matchbook 32.00
    comment: Yolanda's Star showed some promise with a third two starts back and a fifth last time out, but she is winless in her last four and returns after 149 days off.
    DATA: model 7.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 7 Jun Punchestown Hurdle 21.6f Good 8/18; 15 Jun Kilbeggan Hurdle 15.9f Good 3/12; 21 Jul Ballinrobe Hurdle 22.2f Good 5/16
    DATA against: Returns from a 149-day break
- Walkmethroughit (hrs_40646921) | 6yo G | 148lb | OR 80 | draw 0 | jockey Sean O'Keeffe | trainer Kieran Callaghan (14d 0/1) | headgear - | last run 23 days | form PP-7P0 | MARKET 2.8% | 09:00 median 23.00 | Matchbook 30.00
    comment: Walkmethroughit is hard to fancy, pulled up in three of his last five and unplaced last time, with a seventh three starts back his best recent finish. He has run over today's trip and is fresh enough after 23 days, but 148 lb off 80 looks a lot to ask.
    DATA: model 4.6% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 24 Jul Kilbeggan Chase 20.4f Good 7/14; 18 Sep Downpatrick Chase 23.5f Good PU/15; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 10/15
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 80, 6 lb below field average; Poor recent finishing positions; Race comments mention jumping mistakes in 5 of its last 5 runs; Pulled up in 3 of its last 5 jumps runs
- John Dixen (hrs_57654527) | 4yo G | 142lb | OR 74 | draw 0 | jockey Shane O'Callaghan(3) | trainer P. J. Rothwell (14d 2/30) | headgear b | last run 16 days | form 60327F | MARKET 2.7% | 09:00 median 23.00 | Matchbook 34.00
    comment: John Dixen is winless in his last six and fell last time out, with a seventh two starts back, so he is hard to fancy at 142 lb off an official mark of 74.
    DATA: model 5.9% | style Prominent (led 43% of runs) | runs in data 7 | last 3: 18 Sep Downpatrick Hurdle 17.8f Good 2/12; 11 Oct Cork Hurdle 18.9f Good 7/14; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft F/16
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 74, 12 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Bayswater Bloom (hrs_57071777) | 5yo M | 153lb | OR 85 | draw 0 | jockey Philip Donovan | trainer Miss Evanna McCutcheon (14d 0/3) | headgear t | last run 11 days | form 7839U7 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 44.00
    comment: Bayswater Bloom has been winless in her last six, with a seventh last time out and an unseated two starts back, though a third four starts back shows she can get involved.
    DATA: model 2.0% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 9/12; 12 Nov Thurles (IRE) Hurdle 20f Good UR/11; 6 Dec Cork (IRE) Hurdle 20f Yielding To Soft 7/24 fig 82
    DATA against: Best recent form figure 82, 5 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs
- Go Mike Go (hrs_49325864) | 7yo G | 155lb | OR 87 | draw 0 | jockey Harry Sexton(7) | trainer Peter McCreery (14d 0/1) | headgear p | last run 35 days | form UU/0P4 | MARKET 1.6% | 09:00 median 29.00 | Matchbook 75.00
    comment: Go Mike Go is hard to fancy, winless in his last five with two unseated rides and a pulled up in that spell, though a fourth last time out is a step forward. He has run over today's trip and runs off 155 lb after 35 days off.
    DATA: model 2.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 10/17; 17 Oct Limerick (IRE) Hurdle 19f Good To Yielding PU/18; 12 Nov Thurles (IRE) Hurdle 23f Good 4/7 fig 90
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Matcho d'Agrostis (hrs_63357560) | 4yo G | 150lb | OR 82 | draw 0 | jockey Eoin Staples(5) | trainer Paul Nolan (14d 2/23) | headgear - | last run 30 days | form F-F000 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 65.00
    comment: Unexposed and open to improvement, Matcho d'Agrostis has been unplaced in his last three outings and fell in the two runs before, so he remains yet to win in recent form. He returns after 30 days off, carrying 150 lb off an official mark of 82.
    DATA: model 1.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 6 Jun Punchestown Hurdle 16.5f Good To Yielding 16/22; 4 Jul Bellewstown Hurdle 17.2f Good 12/16; 17 Nov Limerick (IRE) Hurdle 18.5f Heavy 10/14
    DATA against: Poor recent finishing positions; Fell or unseated in 2 of its last 5 jumps runs
- Lar Na Pairce (hrs_51124416) | 5yo G | 168lb | OR 100 | draw 0 | jockey  | trainer E Bolger (14d 1/3) | headgear b (1st time) | last run 25 days | form 790-0 | MARKET 1.5% | 09:00 median 29.00 | Matchbook 80.00
    comment: Lar Na Pairce is yet to win in his last four starts, finishing unplaced twice before a ninth and a seventh, so he looks unexposed and open to improvement. He returns after 25 days off, carrying 168 lb off an official mark of 100.
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 10/13
    DATA for: Official rating 100, 14 lb above field average; First-time headgear
    DATA against: Carries 14 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Portetta (hrs_41033804) | 5yo M | 151lb | OR 83 | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/7) | headgear p (1st time) | last run 30 days | form 6906U0 | MARKET 1.3% | 09:00 median 41.00 | Matchbook 90.00
    comment: Portetta is yet to win in her last six, with an unplaced effort last time and an unseated two starts back, though a sixth three starts back shows she can be competitive. She has run over today's trip and going, but 151 lb off 83 looks a stiff ask.
    DATA: model 3.8% | style Held up (led 3% of runs) | runs in data 7 | last 3: 13 Oct Punchestown Hurdle 20f Good 6/15; 4 Nov Wexford (IRE) Hurdle 20f Yielding UR/13; 17 Nov Limerick (IRE) Hurdle 21f Heavy 11/14
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs
- Gethegoodtimesroll (hrs_57008252) | 8yo G | 147lb | OR 79 | draw 0 | jockey  | trainer Peter Maher (14d 0/1) | headgear p | last run 9 days | form P-480P | MARKET 1.0% | 09:00 median 67.00 | Matchbook 110.00
    comment: Gethegoodtimesroll has been pulled up in two of his last five and was pulled up last time out, with a fourth four starts back his best recent finish, so he is winless and a quick return after nine days is a worry.
    DATA: model 1.9% | style Held up (led 3% of runs) | runs in data 4 | last 3: 12 Jul Sligo Hurdle 17.4f Good 8/12; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 19/22; 8 Dec Punchestown (IRE) Hurdle 24f Yielding PU/20
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 79, 7 lb below field average; Poor recent finishing positions; Pulled up in 2 of its last 4 jumps runs
- Jenny's Bar (hrs_62361166) | 6yo M | 150lb | OR 82 | draw 0 | jockey James Smith(3) | trainer Thomas Gibney (14d 1/6) | headgear - | last run 223 days | form 5P-6 | MARKET 1.0% | 09:00 median 41.00 | Matchbook 190.00
    comment: Jenny's Bar is yet to win in her last three, showing a sixth last time out, a pulled up two starts back and a fifth three starts back, and she returns after 223 days off carrying 150 lb. Lightly raced and unexposed, she could have more to offer.
    DATA: model 0.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 7 Mar Gowran Park Hurdle 16.2f Heavy 5/10; 22 Mar Limerick Hurdle 19f Soft To Heavy PU/8; 8 May Downpatrick Hurdle 21.8f Good 6/7
    DATA against: Returns from a 223-day break; Pulled up in 1 of its last 3 jumps runs
- Cappaho (hrs_47837293) | 6yo M | 146lb | OR 78 | draw 0 | jockey Peter Smithers(5) | trainer David Harry Kelly (14d 0/4) | headgear - | last run 500 days | form 9PP80- | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    comment: Cappaho has been unplaced last time out, with an eighth two starts back and two pulled-up efforts in her last five, and she returns after 500 days off.
    DATA: model 2.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 78, 8 lb below field average; Returns from a 500-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 3:27 Punchestown | race_id rac_32307768662 | Merry Christmas From All At Matchbook Flat Race
NH Flat |  | 2m0f0y | going Yielding To Soft | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Airforce Marshal (hrs_17393783190) | 5yo G | 168lb | OR - | draw 0 | jockey Mr J Dunne(7) | trainer Gordon Elliott (14d 5/59) | headgear - | last run 33 days | form P/1-4 | MARKET 33.1% | 09:00 median 2.44 | Matchbook 2.70
    comment: Airforce Marshal bounced back from a pulled-up effort to win two starts back, then finished a fourth last time out, and he has run over today's trip.
    DATA: model 6.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) NH Flat 16f Good To Yielding 4/9 fig 107
    DATA for: Best recent form figure 107, 14 lb above field average; Last-run finishing speed +3.4% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Quinlan (hrs_17392710986) | 4yo G | 168lb | OR - | draw 0 | jockey Mr L P Shanahan(7) | trainer Mr Ross O'Sullivan (14d 3/15) | headgear t | last run 28 days | form U2 | MARKET 17.5% | 09:00 median 5.00 | Matchbook 4.70
    comment: The main risk is that 168 lb burden, plus an unseated two starts back.
    DATA: model 9.5% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding UR/12; 19 Nov Thurles (IRE) Hurdle 16f Good 2/12 fig 102
    DATA for: Best recent form figure 102, 9 lb above field average; Trainer 20% wins (3/15), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs
- The Gloves Are Off (hrs_17393010327) | 4yo G | 168lb | OR - | draw 0 | jockey Mr Finian Maguire | trainer Gerard O'Leary (14d 1/5) | headgear t (1st time) | last run 68 days | form U3-2 | MARKET 17.1% | 09:00 median 5.00 | Matchbook 4.90
    comment: The one concern is a 68-day absence, though he is still yet to win in recent starts and carries 168 lb.
    DATA: model 38.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 10 Oct Hexham NH Flat 16.2f Good 2/6
    DATA for: Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +6.6% vs that field (finished strongly); First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Native Deal (hrs_40880077) | 6yo G | 168lb | OR - | draw 0 | jockey Miss A B O'Connor | trainer Anthony McCann (14d 0/4) | headgear t | last run 30 days | form 5/64-2 | MARKET 17.0% | 09:00 median 4.33 | Matchbook 5.60
    comment: The one concern is that he is yet to win in his last four starts.
    DATA: model 7.4% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 17 Jan Navan NH Flat 16f Soft To Heavy 4/8; 17 Nov Limerick (IRE) NH Flat 16f Heavy 2/8 fig 98
    DATA for: Best recent form figure 98, 5 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Order Of The King (hrs_17394961780) | 5yo G | 168lb | OR - | draw 0 | jockey Mr E Mahon(7) | trainer Aengus King (14d 0/2) | headgear - | last run 42 days | form U-6 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 18.00
    comment: Winless in his last two, Order Of The King was sixth last time out and unseated two starts back, so he is hard to fancy, and a 42-day break adds to the doubts.
    DATA: model 11.3% | style Unknown | runs in data 1 | last 3: 5 Nov Clonmel (IRE) NH Flat 16.5f Good 6/12 fig 75
    DATA against: Best recent form figure 75, 18 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Moot Hall (hrs_17390837758) | 5yo M | 161lb | OR - | draw 0 | jockey Ms N M Bradley(7) | trainer Eoin Griffin (14d 0/2) | headgear h | last run 47 days | form 056 | MARKET 3.5% | 09:00 median 26.00 | Matchbook 24.00
    comment: Moot Hall is hard to fancy, winless in her last three, with a sixth last time out and a fifth two starts back, and she returns after 47 days off.
    DATA: model 5.8% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 16 Aug Tramore NH Flat 16.6f Good To Yielding 11/12; 13 Oct Punchestown NH Flat 16.2f Good 5/14; 31 Oct Down Royal (IRE) NH Flat 17f Good 6/14 fig 83
    DATA against: Best recent form figure 83, 10 lb below field average
- Cappacurry Khan (hrs_17396226939) | 4yo G | 168lb | OR - | draw 0 | jockey Mr A P Ryan(3) | trainer L Young (14d 0/1) | headgear - | last run - days | form - | MARKET 3.3% | 09:00 median 29.00 | Matchbook 29.00
    comment: Cappacurry Khan is unexposed with no recorded form to go on, so he arrives as a debut runner open to plenty of improvement. He carries 168 lb, and with nothing on his record yet, he is one to learn about on the day.
    DATA: model 10.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Abel To Run (hrs_17397003974) | 6yo G | 168lb | OR - | draw 0 | jockey Mr D Doyle(5) | trainer Timothy Doyle (14d 0/3) | headgear - | last run - days | form - | MARKET 3.3% | 09:00 median 29.00 | Matchbook 24.00
    comment: He carries 168 lb, and with no form to judge, he's one to learn from rather than rely on.
    DATA: model 10.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
