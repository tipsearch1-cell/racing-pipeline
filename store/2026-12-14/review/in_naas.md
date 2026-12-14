# Card review packet: Naas, 2026-12-14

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
{"meeting": "naas", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:50 Naas | race_id rac_32307619513 | BAR 1 Betting Download The App Beginners Steeplechase
Chase |  | 2m4f40y | going Yielding | Turf | 20 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Court Compliance, Sekakarma). A fair, even gallop is most likely.
- Sortudo (hrs_40786305) | 6yo G | 166lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 11/36) | headgear - | last run 278 days | form 1/120- | MARKET 43.8% | 09:00 median 1.67 | Matchbook 1.93
    comment: The main risk is a 278-day absence after an unplaced last run, plus 166 lb on his back.
    DATA: model 7.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 9 Jan Naas Hurdle 20f Soft 2/10; 11 Mar Cheltenham Hurdle 21f Good 13/21
    DATA for: Trainer 31% wins (11/36), last 14 days
    DATA against: Returns from a 278-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Gameofinches (hrs_39296537) | 7yo G | 166lb | OR - | draw 0 | jockey Danny Mullins | trainer W. P. Mullins (14d 11/36) | headgear - | last run 642 days | form F110/ | MARKET 8.8% | 09:00 median 6.50 | Matchbook 12.50
    comment: Gameofinches won two starts back and again three starts back, but he was unplaced last time out and returns after 642 days off, which is a huge concern.
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (11/36), last 14 days
    DATA against: Returns from a 642-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Thedeviluno (hrs_48853833) | 7yo G | 166lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Paul Nolan (14d 1/18) | headgear - | last run 276 days | form 21219- | MARKET 8.3% | 09:00 median 8.50 | Matchbook 10.50
    comment: Thedeviluno has won two of his last five, a first two starts back and another four starts back, but he was only ninth last time out and returns after 276 days off.
    DATA: model 7.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Jan Doncaster Hurdle 24.4f Soft 1/12; 13 Mar Cheltenham Hurdle 24f Good To Soft 9/22
    DATA for: Has won at this trip or further
    DATA against: Returns from a 276-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Legend Du Lemo (hrs_57470917) | 5yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer W. P. Mullins (14d 11/36) | headgear - | last run 386 days | form /6F11- | MARKET 8.2% | 09:00 median 8.50 | Matchbook 11.00
    comment: Legend Du Lemo won last time out and again two starts back, but returns after 386 days off and carries 166 lb. Unexposed and open to improvement, he gets a boost from a yard with 11 winners from 36 in the last 14 days.
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (11/36), last 14 days
    DATA against: Returns from a 386-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Court Compliance (hrs_39996446) | 6yo G | 166lb | OR - | draw 0 | jockey Philip Byrnes | trainer William Durkan (14d 0/3) | headgear - | last run 25 days | form 2216-3 | MARKET 6.2% | 09:00 median 11.00 | Matchbook 14.50
    comment: Court Compliance was third last time out, and a winner three starts back, so the form reads solidly, with a sixth in between, and he has run over today's trip and going.
    DATA: model 7.3% | style Leader (led 63% of runs) | runs in data 4 | last 3: 18 Feb Punchestown Hurdle 20.1f Soft 1/7; 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft 6/20; 19 Nov Thurles (IRE) Chase 21.5f Good 3/8 fig 119
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Jump Allen (hrs_41228733) | 7yo G | 166lb | OR - | draw 0 | jockey Mark Walsh | trainer W. P. Mullins (14d 11/36) | headgear t | last run 226 days | form 21/30- | MARKET 6.0% | 09:00 median 10.00 | Matchbook 17.50
    comment: Jump Allen arrives with a win three starts back and a third two runs ago, and he has run over today's trip and going before, with trainer in sharp form (11/36 in the last 14 days). The main risk is a 226-day absence after an unplaced latest effort, while he also carries 166 lb.
    DATA: model 7.9% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 15 Feb Punchestown Flat 15.8f Heavy 1/14; 13 Mar Cheltenham Hurdle 20.3f Good To Soft 3/24; 2 May Punchestown Hurdle 20.5f Yielding 11/17
    DATA for: Trainer 31% wins (11/36), last 14 days; Good recent finishing positions
    DATA against: Last-run finishing speed -4.0% vs that field (faded); Returns from a 226-day break; First run over fences in our data
- Lord Rouge (hrs_50188411) | 5yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 6/57) | headgear h | last run 303 days | form 2/181- | MARKET 4.6% | 09:00 median 13.00 | Matchbook 25.00
    comment: Won last time out and three starts back, with a second four starts back, but this gelding returns after 303 days off and carries 166 lb, which tempers the appeal.
    DATA: model 4.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 9 Jan Naas Hurdle 20f Soft 8/10; 14 Feb Gowran Park Hurdle 23f Heavy 1/5
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 303-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Espresso Milan (hrs_47684980) | 6yo G | 166lb | OR - | draw 0 | jockey Brian Hayes | trainer W. P. Mullins (14d 11/36) | headgear - | last run 6 days | form 110P-F | MARKET 2.9% | 09:00 median 21.00 | Matchbook 36.00
    comment: Hard to fancy after a fall last time out and a pulled up before that, with only an unplaced effort in between since back-to-back wins four and five starts back.
    DATA: model 3.1% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 13 Mar Cheltenham Hurdle 24f Good To Soft 12/22; 29 Apr Punchestown Hurdle 23.9f Yielding PU/14; 8 Dec Punchestown (IRE) Chase 24f Good To Yielding F/7
    DATA for: Trainer 31% wins (11/36), last 14 days; Has won at this trip or further
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 3 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Powerful (hrs_48886271) | 5yo G | 166lb | OR - | draw 0 | jockey Simon Torrens | trainer Mrs John Harrington (14d 1/6) | headgear - | last run 230 days | form 18181- | MARKET 2.6% | 09:00 median 26.00 | Matchbook 38.00
    comment: Powerful won last time out and has three wins in his last five starts, with a first three starts back and another five back, and he has run over today's trip and going before. The one concern is a 230-day absence, which raises fitness questions off 166 lb.
    DATA: model 7.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 11 Jan Punchestown Hurdle 20.8f Soft To Heavy 1/15; 4 Apr Fairyhouse Hurdle 16f Yielding To Soft 8/18; 28 Apr Punchestown Hurdle 19.4f Yielding 1/24
    DATA for: Last-run finishing speed +5.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 230-day break; First run over fences in our data
- Raise You Up (hrs_50906058) | 5yo G | 166lb | OR - | draw 0 | jockey Donagh Meyler | trainer Ross O'Sullivan (14d 1/10) | headgear - | last run 23 days | form 1141-0 | MARKET 1.8% | 09:00 median 51.00 | Matchbook 40.00
    comment: Three wins in his last five starts is a decent calling card, including a win two starts back, but he was unplaced last time out and returns after 23 days.
    DATA: model 6.3% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 4 Mar Naas Hurdle 16f Soft To Heavy 4/7; 29 Apr Punchestown Hurdle 19.3f Yielding 1/14; 21 Nov Punchestown (IRE) Chase 19f Good To Yielding 11/18
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs
- King Of Aces (hrs_50906345) | 6yo G | 166lb | OR - | draw 0 | jockey John Shinnick | trainer W. P. Mullins (14d 11/36) | headgear - | last run 340 days | form P2/1- | MARKET 1.6% | 09:00 median 41.00 | Matchbook 70.00
    comment: Won last time out and was second two starts back, but he returns after 340 days off and was pulled up three starts back, so fitness is the question.
    DATA: model 11.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 8 Jan Clonmel Hurdle 16.9f Heavy 1/13
    DATA for: Trainer 31% wins (11/36), last 14 days; Last-run finishing speed +12.3% vs that field (finished strongly)
    DATA against: Returns from a 340-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Sept Etoiles (hrs_49145089) | 5yo G | 166lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 6/57) | headgear - | last run 16 days | form 1613-8 | MARKET 1.1% | 09:00 median 41.00 | Matchbook 230.00
    comment: Fresh enough after 16 days, though he was eighth last time out and carries 166 lb.
    DATA: model 3.8% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft 1/20; 22 Apr Perth Hurdle 23.9f Good 3/4; 28 Nov Fairyhouse (IRE) Chase 21f Yielding 8/13
    DATA for: Has won at this trip or further; Good recent finishing positions
- Let's Go Mans (hrs_51373686) | 5yo G | 166lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 3/45) | headgear t | last run 20 days | form 0218-5 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 120.00
    comment: Let's Go Mans was fifth last time out and eighth the run before, so the recent trend is the wrong way, and carrying 166 lb he looks hard to fancy.
    DATA: model 7.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Mar Naas Hurdle 23.8f Soft To Heavy 1/12; 29 Mar Downpatrick Hurdle 21.8f Yielding To Soft 8/14; 24 Nov Tramore (IRE) Chase 21.5f Soft 5/13 fig 94
    DATA for: Has won at this trip or further
- Mojoe (hrs_47620860) | 6yo G | 166lb | OR - | draw 0 | jockey Alex Harvey | trainer Patrick T Foley (14d 0/7) | headgear - | last run 22 days | form 31P-59 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    comment: Hard to fancy after a ninth last time out and a fifth two starts back, with a pulled up three starts back, though he did win four starts back and has run over today's trip and going.
    DATA: model 2.8% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 2 May Punchestown Hurdle 20.5f Yielding PU/17; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 5/5; 22 Nov Cork (IRE) Chase 21f Yielding To Soft 9/15
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Jit Langy (hrs_32290713) | 7yo G | 166lb | OR - | draw 0 | jockey Aidan Kelly | trainer Padraig Roche (14d 0/5) | headgear h (1st time) | last run 1044 days | form 4215/ | MARKET 0.8% | 09:00 median 67.00 | Matchbook 220.00
    comment: Jit Langy showed solid recent form with a win two starts back and a second three starts back, but he was only fifth last time out and returns after 1044 days off, so fitness is a big question at 166 lb.
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 1044-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Bloomhill (hrs_29327172) | 9yo G | 166lb | OR 85 | draw 0 | jockey  | trainer Thomas Cleary (14d 0/1) | headgear - | last run 11 days | form P2-P77 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 560.00
    comment: Bloomhill is hard to fancy, having finished seventh last time out, another seventh two starts back and pulled up three starts back, and he is yet to win in his last five. He has run over today's trip and is fresh from an 11-day break, while a second four starts back is his best effort, but 166 lb is a big burden.
    DATA: model 3.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 29 Jan Thurles Chase 24.8f Heavy PU/9; 3 Dec Thurles (IRE) Chase 18.5f Good 7/10
    DATA against: Last-run finishing speed -4.4% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Aged 9, older than most of this field
- Shortt Fuse (hrs_61684511) | 5yo M | 159lb | OR - | draw 0 | jockey  | trainer Ms Helen P Markham (14d 0/2) | headgear - | last run 41 days | form 8P7-00 | MARKET 0.3% | 09:00 median 126.00 | Matchbook 1000.00
    comment: Winless in her last five, Shortt Fuse has finished unplaced twice most recently, with a seventh three starts back and a pulled up four starts back, and she's hard to fancy carrying 159 lb after 41 days off.
    DATA: model 2.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 12 Apr Down Royal Hurdle 19.8f Good 7/15; 2 Oct Gowran Park Hurdle 20.2f Good 13/20; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 14/15
    DATA against: Last-run finishing speed -6.4% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs; First run over fences in our data
- Maganey (hrs_17394493473) | 7yo G | 166lb | OR - | draw 0 | jockey Philip Donovan | trainer Seamus Neville (14d 0/1) | headgear - | last run 16 days | form F1-170 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 560.00
    comment: Unexposed and open to improvement, Maganey won twice in his last five starts, a win three starts back and another four starts back, though he was seventh two starts back and unplaced last time out. He returns after 16 days carrying 166 lb.
    DATA: model 0.8% | style Held up (led 8% of runs) | runs in data 2 | last 3: 30 Oct Down Royal (IRE) Chase 20f Good 7/7; 28 Nov Fairyhouse (IRE) Chase 21f Yielding 10/13
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Sekakarma (hrs_35069097) | 9yo G | 166lb | OR - | draw 0 | jockey Harry Sexton(7) | trainer W M Roper (14d 0/0) | headgear - | last run 20 days | form 231708 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 580.00
    comment: Sekakarma has been well beaten in his last three, finishing eighth last time out, unplaced the run before and seventh three starts back, so he is hard to fancy at 166 lb.
    DATA: model 4.9% | style Prominent (led 43% of runs) | runs in data 9 | last 3: 19 Sep Navan Hurdle 19f Good 7/15; 9 Oct Downpatrick Hurdle 21.8f Good 12/14; 24 Nov Tramore (IRE) Chase 21.5f Soft 8/13
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions; Aged 9, older than most of this field
- Farnahoe Rebel (hrs_17395566720) | 7yo G | 166lb | OR - | draw 0 | jockey  | trainer Raymond Hurley (14d 0/0) | headgear - | last run 25 days | form P1-726 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 560.00
    comment: Lightly raced and open to improvement, Farnahoe Rebel was sixth last time out, and a second two starts back, and a winner four starts back, so the form shows a gelding with a touch of ability. He returns after 25 days off, carrying 166 lb.
    DATA: model 2.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 19 Nov Thurles (IRE) Chase 21.5f Good 6/8
    DATA against: Last-run finishing speed -7.7% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 12:20 Naas | race_id rac_32307621450 | Race Displays Handicap Steeplechase
Chase |  | 2m0f0y | going Yielding | Turf | 20 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (Land Of Punt, Following Orders). A fair, even gallop is most likely.
- Duce Bigalow (hrs_38002447) | 7yo G | 156lb | OR 88 | draw 0 | jockey G B Noonan | trainer Colm Ryan (14d 1/2) | headgear - | last run 43 days | form 21-322 | MARKET 25.4% | 09:00 median 3.00 | Matchbook 3.20 | CHECK (skip line 2.85)
    comment: Duce Bigalow has been consistently in the frame, finishing second last time out and second two starts back, with a win four starts back, and he has run over today's trip.
    DATA: model 12.4% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 28 Sep Roscommon Hurdle 20.2f Good To Yielding 3/16; 18 Oct Limerick (IRE) Hurdle 24f Good To Yielding 2/8 fig 86; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 2/21 fig 100
    DATA for: Best recent form figure 100, 20 lb above field average; Recent figures 12 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Land Of Punt (hrs_50622390) | 5yo G | 162lb | OR 94 | draw 0 | jockey Keith Donoghue | trainer Ian Patrick Donoghue (14d 1/10) | headgear t | last run 2 days | form 3-68P1 | MARKET 25.1% | 09:00 median 2.75 | Matchbook 3.55
    comment: Land Of Punt bounces out quickly after winning last time out just two days ago, and he has run over today's trip and on this going before.
    DATA: model 12.2% | style Leader (led 23% of runs) | runs in data 6 | last 3: 1 Oct Clonmel Hurdle 19.7f Good 8/16; 25 Oct Wexford (IRE) Hurdle 17f Soft PU/13; 12 Dec Fairyhouse (IRE) Hurdle 20f Yielding To Soft 1/14 fig 101
    DATA for: Best recent form figure 101, 21 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Official rating 94, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Pulled up in 1 of its last 5 jumps runs; First run over fences in our data
- Stily (hrs_39959696) | 6yo G | 147lb | OR 79 | draw 0 | jockey Sean O'Keeffe | trainer Michael J McDonagh (14d 0/3) | headgear b | last run 20 days | form 664332 | MARKET 9.4% | 09:00 median 7.50 | Matchbook 9.40
    comment: Stily is yet to win in his last six, though a second last time out and a third, two starts back, show he is in decent heart, and he has run over today's trip and going before.
    DATA: model 10.5% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 22 Oct Clonmel (IRE) Chase 21f Good 3/15 fig 75; 5 Nov Clonmel (IRE) Chase 17f Good To Yielding 3/15 fig 77; 24 Nov Tramore (IRE) Chase 21.5f Soft 2/13 fig 79
    DATA for: Good recent finishing positions; Carries 8 lb less than average
    DATA against: Official rating 79, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Charlie's Gift (hrs_50875160) | 6yo G | 154lb | OR 86 | draw 0 | jockey Daniel King | trainer John M Burke (14d 0/0) | headgear p | last run 69 days | form 7FP804 | MARKET 5.4% | 09:00 median 11.00 | Matchbook 19.00
    comment: Charlie's Gift booked a fourth last time out, but he is winless in his last six starts, with a pulled up and a fall in that spell.
    DATA: model 5.1% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 7 Aug Wexford Hurdle 20.2f Good 8/14; 28 Aug Wexford Chase 25f Yielding 12/13; 6 Oct Galway Chase 18.2f Yielding To Soft 4/10
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Hickeys Hill (hrs_38666495) | 7yo G | 151lb | OR 83 | draw 0 | jockey Gavin Brouder | trainer G Mangan (14d 1/2) | headgear t | last run 32 days | form 5-90P8 | MARKET 3.7% | 09:00 median 19.00 | Matchbook 24.00
    comment: Hickeys Hill is hard to fancy, having finished eighth last time out and pulled up two starts back, and he is winless in his last five.
    DATA: model 3.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 16 Jul Killarney Hurdle 20.4f Good 11/15; 7 Sep Galway Hurdle 22.4f Yielding PU/19; 12 Nov Thurles (IRE) Chase 21.5f Good 8/15 fig 71
    DATA against: Best recent form figure 71, 9 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Last-run finishing speed -3.6% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 4 jumps runs
- Struck Oil (hrs_51766239) | 5yo G | 163lb | OR 95 | draw 0 | jockey Eoghan Finegan(5) | trainer Ciaran Murphy (14d 0/8) | headgear t | last run 189 days | form 752-3F | MARKET 3.5% | 09:00 median 17.00 | Matchbook 32.00
    comment: Struck Oil fell last time out and returns after 189 days, but he was third two starts back and second three starts back, and has run over today's trip and going before.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Apr Bellewstown Hurdle 17.1f Yielding 2/16; 8 May Downpatrick Chase 19.5f Good 3/10; 8 Jun Roscommon Chase 16.5f Yielding To Soft F/14
    DATA for: Official rating 95, 8 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 8 lb more than average; Returns from a 189-day break; Fell or unseated in 1 of its last 3 jumps runs
- Arkhill (hrs_50188600) | 7yo G | 161lb | OR 93 | draw 0 | jockey Donagh Meyler | trainer Ross O'Sullivan (14d 1/10) | headgear - | last run 23 days | form 5/F-8F | MARKET 3.1% | 09:00 median 19.00 | Matchbook 36.00
    comment: Arkhill has fallen twice in his last four starts, including last time out 23 days ago, with an eighth two starts back and a fifth four starts back the better efforts, so he is yet to win in that spell.
    DATA: model 2.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 25 May Ballinrobe Chase 17.2f Good 8/12; 21 Nov Punchestown (IRE) Chase 19f Good To Yielding F/18
    DATA for: Official rating 93, 6 lb above field average
    DATA against: Carries 6 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs
- Jumble Light (hrs_34665344) | 7yo G | 161lb | OR 93 | draw 0 | jockey Alan King(7) | trainer Mark Michael McNiff (14d 0/3) | headgear - | last run 52 days | form 44P-40 | MARKET 2.6% | 09:00 median 19.00 | Matchbook 60.00
    comment: The risk is a 52-day break after an unplaced last run, with 161 lb to carry.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 17 Mar Down Royal Hurdle 20.4f Good To Yielding PU/14; 30 Sep Sligo Chase 17.7f Good 4/7; 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 11/12
    DATA for: Official rating 93, 6 lb above field average
    DATA against: Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Wildhorserider (hrs_48289668) | 6yo G | 156lb | OR 88 | draw 0 | jockey Eoin Staples(5) | trainer Terence O'Brien (14d 0/6) | headgear - | last run 13 days | form 06-P00 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 40.00
    comment: Wildhorserider is hard to fancy, unplaced in his last two and pulled up three starts back, with a sixth four starts back his best recent finish and nothing better.
    DATA: model 2.4% | style Held up (led 3% of runs) | runs in data 6 | last 3: 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19; 17 Nov Limerick (IRE) Hurdle 21f Heavy 10/14; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 12/15 fig 77
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs; First run over fences in our data
- Bruno From Mars (hrs_39826794) | 7yo G | 148lb | OR 80 | draw 0 | jockey Jordan Gainford | trainer Conor David Maxwell (14d 0/3) | headgear t | last run 216 days | form 4307-0 | MARKET 2.2% | 09:00 median 23.00 | Matchbook 60.00
    comment: Without a win in his last five, Bruno From Mars was unplaced last time out and a seventh two starts back, though a third four starts back shows he can hit the frame, and he has run over today's trip and going.
    DATA: model 4.3% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 18 Feb Punchestown Hurdle 20.1f Soft 11/16; 29 Mar Downpatrick Hurdle 21.8f Yielding To Soft 7/14; 12 May Sligo Hurdle 17.8f Good 12/15
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 80, 7 lb below field average; Last-run finishing speed -9.2% vs that field (faded); Poor recent finishing positions; Returns from a 216-day break; First run over fences in our data
- Knockbrack Rambler (hrs_35321769) | 9yo G | 162lb | OR 94 | draw 0 | jockey Phillip Enright | trainer Brendan Maurice Walsh (14d 0/5) | headgear - | last run 20 days | form 58P-18 | MARKET 2.2% | 09:00 median 21.00 | Matchbook 70.00
    comment: Knockbrack Rambler won two starts back but was only eighth last time out, and he has a pulled up and another eighth elsewhere in his last five; he has run over today's trip and going, and is fresh enough after 20 days, though 162 lb is a hefty burden.
    DATA: model 5.1% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 16 Apr Limerick Hurdle 19.3f Soft To Heavy PU/13; 1 Jun Listowel Chase 19f Yielding 1/6; 24 Nov Tramore (IRE) Chase 21.5f Soft 8/13 fig 89
    DATA for: Best recent form figure 89, 9 lb above field average; Official rating 94, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Harry's Dream (hrs_39208127) | 6yo G | 161lb | OR 93 | draw 0 | jockey Anna McGuinness(7) | trainer P. J. Rothwell (14d 2/35) | headgear p | last run 20 days | form 428-00 | MARKET 2.1% | 09:00 median 19.00 | Matchbook 140.00
    comment: The concern is a pair of unplaced runs lately, and 161 lb is a stiff burden off 93.
    DATA: model 3.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 17 Mar Wexford Hurdle 16f Soft 8/10; 12 Nov Thurles (IRE) Chase 18f Good 10/10; 24 Nov Tramore (IRE) Chase 21.5f Soft 11/13
    DATA for: Official rating 93, 6 lb above field average
    DATA against: Poor recent finishing positions; Carries 6 lb more than average
- Get It Right (hrs_29931657) | 8yo G | 163lb | OR 95 | draw 0 | jockey Danny Power(7) | trainer Sean Aherne (14d 0/2) | headgear p | last run 2 days | form P00-30 | MARKET 2.1% | 09:00 median 26.00 | Matchbook 65.00
    comment: Back out just two days after an unplaced run, Get It Right is winless in his last five and managed a third two starts back, though he has run over today's trip and going before.
    DATA: model 3.2% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 17 Nov Limerick (IRE) Hurdle 16f Heavy 3/9 fig 75; 12 Dec Fairyhouse (IRE) Hurdle 16f Yielding To Soft 11/16 fig 79
    DATA for: Official rating 95, 8 lb above field average
    DATA against: Recent figures 16 lb below its current mark (looks high in the weights); Carries 8 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Amron Diamond (hrs_35054698) | 7yo G | 140lb | OR 72 | draw 0 | jockey Josh Williamson(3) | trainer James M Barcoe (14d 0/4) | headgear - | last run 25 days | form P-0090 | MARKET 2.0% | 09:00 median 29.00 | Matchbook 60.00
    comment: Winless in his last five, Amron Diamond was unplaced last time out and a ninth two starts back, though he has run over today's trip and going and returns after 25 days.
    DATA: model 3.9% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 28 Sep Roscommon Hurdle 20.2f Good To Yielding 11/16; 5 Nov Clonmel (IRE) Chase 17f Good To Yielding 9/15 fig 63; 19 Nov Thurles (IRE) Hurdle 16f Good 12/17
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 63, 17 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 72, 15 lb below field average; Last-run finishing speed -5.7% vs that field (faded); Poor recent finishing positions
- Vairue (hrs_24506524) | 10yo G | 140lb | OR 72 | draw 0 | jockey Shane Markey(7) | trainer Ms Helen P Markham (14d 0/2) | headgear - | last run 32 days | form 7F9400 | MARKET 1.9% | 09:00 median 29.00 | Matchbook 80.00
    comment: Vairue is hard to fancy, winless in his last six with two unplaced runs most recently and a fourth three starts back his best finish in that spell.
    DATA: model 2.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 10 Oct Fairyhouse Hurdle 16f Good 4/15; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 19/21; 12 Nov Thurles (IRE) Hurdle 16f Good 10/16 fig 65
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 65, 15 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 72, 15 lb below field average; Fell or unseated in 1 of its last 5 jumps runs; First run over fences in our data; Aged 10, older than most of this field
- Following Orders (hrs_46697252) | 6yo G | 153lb | OR 85 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/35) | headgear b | last run 39 days | form PF0870 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 70.00
    DATA: model 3.9% | style Leader (led 23% of runs) | runs in data 9 | last 3: 18 Sep Downpatrick Chase 23.5f Good 8/15; 6 Oct Galway Chase 18.2f Yielding To Soft 7/10; 5 Nov Clonmel (IRE) Chase 17f Good To Yielding 11/15 fig 75
    DATA against: Best recent form figure 75, 5 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Poor recent finishing positions; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Mags Nelson (hrs_40920208) | 7yo G | 168lb | OR 100 | draw 0 | jockey Ricky Doyle | trainer Ross O'Sullivan (14d 1/10) | headgear - | last run 13 days | form 3-4400 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 90.00
    comment: He has run over today's trip, but carrying 168 lb is the main risk, and he is yet to win in his last five starts.
    DATA: model 2.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 14 Oct Punchestown (IRE) Chase 21.5f Good 4/8 fig 96; 12 Nov Thurles (IRE) Chase 18f Good 11/12; 1 Dec Clonmel (IRE) Chase 18f Yielding To Soft 13/14
    DATA for: Best recent form figure 96, 16 lb above field average; Official rating 100, 13 lb above field average
    DATA against: Carries 13 lb more than average
- Vallon Du Plessis (hrs_48290711) | 6yo G | 148lb | OR 80 | draw 0 | jockey Conor Stone-Walsh | trainer Tom Dreaper (14d 0/3) | headgear - | last run 268 days | form P6P77- | MARKET 1.4% | 09:00 median 51.00 | Matchbook 85.00
    comment: Vallon Du Plessis is hard to fancy, winless in his last five with two pulled-up efforts and back-to-back seventh-place finishes, and he returns after 268 days off.
    DATA: model 2.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 8 Feb Navan Hurdle 21.8f Heavy PU/11; 8 Mar Naas Hurdle 16.4f Soft To Heavy 7/10; 21 Mar Navan Chase 17f Soft To Heavy 7/9
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 80, 7 lb below field average; Last-run finishing speed -3.9% vs that field (faded); Poor recent finishing positions; Returns from a 268-day break; Pulled up in 1 of its last 4 jumps runs
- Annie Questions (hrs_34253499) | 8yo M | 140lb | OR 72 | draw 0 | jockey Mr M J Walsh(7) | trainer Brendan Maurice Walsh (14d 0/5) | headgear h | last run 32 days | form 180405 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 95.00
    comment: Annie Questions has managed just one win in her last six starts, back six runs ago, and a fifth last time out, with a fourth three starts back, is the best she's offered since; carrying 140 lb after 32 days off is a tough ask.
    DATA: model 3.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 17 Jul Killarney Chase 23f Good 4/15; 28 Aug Wexford Hurdle 20.5f Yielding 10/14; 12 Nov Thurles (IRE) Chase 21.5f Good 5/15 fig 68
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 68, 12 lb below field average; Official rating 72, 15 lb below field average
- Barton Sky (hrs_38002601) | 8yo G | 158lb | OR 90 | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/6) | headgear tp (1st time) | last run 32 days | form -5070P | MARKET 1.0% | 09:00 median 51.00 | Matchbook 190.00
    comment: Barton Sky was pulled up last time out and has been without a win in his last five starts, with a seventh three starts back his best recent finish bar a fifth five starts back.
    DATA: model 0.8% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 31 Aug Downpatrick Chase 19.5f Good 7/7; 24 Sep Listowel Chase 22f Good 11/11; 12 Nov Thurles (IRE) Chase 21.5f Good PU/15
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs

## 12:50 Naas | race_id rac_32307623387 | Irish Stallion Farms EBF Academy Hurdle
Hurdle |  | 2m1f40y | going Yielding | Turf | 12 runners | rating band - | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Noon Blu Dodville (hrs_17394395431) | 3yo G | 154lb | OR - | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 2/11) | headgear t | last run 22 days | form F2 | MARKET 35.9% | 09:00 median 2.20 | Matchbook 2.26
    comment: Runner-up last time out and back after just 22 days, Noon Blu Dodville looks fit and in form, and he has run over today's trip before.
    DATA: model 16.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 25 Oct Wexford (IRE) Hurdle 18f Soft F/8; 22 Nov Cork (IRE) Hurdle 17f Soft 2/10 fig 77
    DATA for: Best recent form figure 77, 8 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Glenageary (hrs_17395210014) | 3yo F | 147lb | OR - | draw 0 | jockey Danny Mullins | trainer W. P. Mullins (14d 11/36) | headgear - | last run 8 days | form 62 | MARKET 18.2% | 09:00 median 4.00 | Matchbook 5.10
    comment: The main risk is the 147 lb she carries, and she is yet to win in her last two starts.
    DATA: model 13.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 9 Nov Punchestown (IRE) Hurdle 18.5f Good To Yielding 6/9; 6 Dec Cork (IRE) Hurdle 17.5f Yielding To Soft 2/6 fig 73
    DATA for: Best recent form figure 73, 4 lb above field average; Trainer 31% wins (11/36), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Zephyrus Power (hrs_17396562785) | 3yo F | 147lb | OR - | draw 0 | jockey Sean Flanagan | trainer Liz Doyle (14d 0/4) | headgear - | last run 8 days | form U | MARKET 16.4% | 09:00 median 4.50 | Matchbook 5.60
    comment: Unseated her rider last time out just eight days ago, so Zephyrus Power remains unexposed with next to nothing on the formbook, and a filly yet to win in her recent form could easily improve, and she carries just 147 lb.
    DATA: model 4.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 6 Dec Cork (IRE) Hurdle 17.5f Yielding To Soft UR/6
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Hansel The Purse (hrs_17393732083) | 3yo G | 154lb | OR - | draw 0 | jockey Jordan Gainford | trainer Michael Mulvany (14d 1/8) | headgear - | last run 22 days | form 424 | MARKET 8.8% | 09:00 median 10.00 | Matchbook 10.00
    comment: Hansel The Purse arrives in solid recent form, fourth last time out and a second two starts back, and he's fresh enough at 22 days since his last run, with experience over today's trip. The risk is that he's yet to win in his last three starts and carries 154 lb.
    DATA: model 9.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 Oct Punchestown Hurdle 18.9f Good 4/6; 25 Oct Wexford (IRE) Hurdle 18f Soft 2/8 fig 68; 22 Nov Cork (IRE) Hurdle 17f Soft 4/10 fig 64
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- Corporal Wojtek (hrs_17396953910) | 3yo G | 154lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Shane Crawley (14d 0/2) | headgear - | last run - days | form - | MARKET 5.2% | 09:00 median 15.00 | Matchbook 19.50
    comment: Corporal Wojtek is unexposed on his debut with no form to go on, so he's open to improvement. He carries 154 lb, and with nothing yet to judge him on, he's one to learn about on the day.
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Ten Gears (hrs_17394397517) | 3yo G | 154lb | OR - | draw 0 | jockey Eoin Staples(5) | trainer Gavin Cromwell (14d 3/45) | headgear - | last run 50 days | form P | MARKET 3.9% | 09:00 median 21.00 | Matchbook 27.00
    comment: Lightly raced and unexposed, Ten Gears was pulled up last time out and returns after 50 days off, so he looks open to improvement, though he is yet to win in his sole recent start and carries 154 lb here.
    DATA: model 7.3% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Oct Wexford (IRE) Hurdle 18f Soft PU/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Lead By Example (hrs_17395216272) | 3yo G | 154lb | OR - | draw 0 | jockey Kieren Buckley | trainer Edward Buckley (14d 0/2) | headgear - | last run 34 days | form 6 | MARKET 3.0% | 09:00 median 29.00 | Matchbook 29.00
    comment: The main risk is the 154 lb he carries, with him yet to win in recent form.
    DATA: model 7.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 10 Nov Fairyhouse (IRE) Hurdle 17f Good To Yielding 6/14 fig 68
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Flip A Coin (hrs_17395859803) | 3yo G | 154lb | OR - | draw 0 | jockey Shane Markey(7) | trainer Anthony McCann (14d 0/2) | headgear h | last run 22 days | form 5 | MARKET 2.6% | 09:00 median 34.00 | Matchbook 36.00
    comment: Flip A Coin is winless in his last start, a fifth 22 days ago, and he is hard to fancy while carrying 154 lb.
    DATA: model 6.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 5/10 fig 59
    DATA against: Best recent form figure 59, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Way Horn (hrs_17393736255) | 3yo G | 154lb | OR - | draw 0 | jockey Mark McDonagh | trainer Sean O O'Brien (14d 0/0) | headgear - | last run 22 days | form 6F | MARKET 2.1% | 09:00 median 51.00 | Matchbook 46.00
    comment: Way Horn is hard to fancy, winless in his last two starts, having fallen last time out and finished a sixth two starts back.
    DATA: model 5.5% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 14 Oct Punchestown Hurdle 18.9f Good 6/6; 22 Nov Cork (IRE) Hurdle 17f Soft F/10
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs
- Sendtwoout (hrs_17396957039) | 3yo G | 154lb | OR - | draw 0 | jockey Caragh Monaghan(7) | trainer Ian Patrick Donoghue (14d 1/10) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 51.00 | Matchbook 60.00
    comment: Sendtwoout is an unexposed debutant with no recorded form to go on, so he's one to learn about rather than judge. He carries 154 lb, and there should be scope for improvement as he gains experience.
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Howya Lad (hrs_17396955996) | 3yo G | 154lb | OR - | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/6) | headgear - | last run - days | form - | MARKET 1.4% | 09:00 median 67.00 | Matchbook 60.00
    comment: Howya Lad is an unraced gelding with no form to assess, so he's entirely unexposed and open to improvement.
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Downings Bay (hrs_17394393345) | 3yo G | 154lb | OR - | draw 0 | jockey Harry Sexton(7) | trainer J G Burns (14d 0/0) | headgear - | last run 34 days | form P | MARKET 0.8% | 09:00 median 151.00 | Matchbook 95.00
    comment: Downings Bay is unexposed after just one recent outing, when he was pulled up last time out 34 days ago, so there should be scope for improvement. He is yet to win in that limited form and carries 154 lb.
    DATA: model 4.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 10 Nov Fairyhouse (IRE) Hurdle 17f Good To Yielding PU/14
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 1:20 Naas | race_id rac_32307625324 | BAR 1 Betting Bet 10 Get 50 Maiden Hurdle
Hurdle |  | 2m3f0y | going Yielding | Turf | 16 runners | rating band - | age 4yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mes Chers Freres (hrs_58033430) | 4yo G | 161lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 11/36) | headgear - | last run 422 days | form 4- | MARKET 41.0% | 09:00 median 2.00 | Matchbook 2.08
    DATA: model 6.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (11/36), last 14 days
    DATA against: Returns from a 422-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Gallows Hill (hrs_17395149520) | 4yo G | 161lb | OR - | draw 0 | jockey Shane O'Callaghan(3) | trainer T M Walsh (14d 1/2) | headgear - | last run 23 days | form 4 | MARKET 27.2% | 09:00 median 2.88 | Matchbook 3.25
    DATA: model 6.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 4/22 fig 108
    DATA for: Last-run finishing speed +6.8% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Whenthesunshines (hrs_17396961211) | 4yo F | 154lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/37) | headgear - | last run 232 days | form 1- | MARKET 10.6% | 09:00 median 5.50 | Matchbook 11.50
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 232-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Michael Frances (hrs_17395865018) | 4yo G | 161lb | OR - | draw 0 | jockey Ricky Doyle | trainer Martin Hassett (14d 0/3) | headgear - | last run 22 days | form 3 | MARKET 6.8% | 09:00 median 9.00 | Matchbook 17.00
    DATA: model 6.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 3/15 fig 110
    DATA for: Best recent form figure 110, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Old Score (hrs_17395856674) | 4yo G | 161lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 6/57) | headgear - | last run 22 days | form F | MARKET 4.0% | 09:00 median 17.00 | Matchbook 30.00
    DATA: model 3.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft F/15
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Clounanna (hrs_17396558613) | 4yo G | 161lb | OR - | draw 0 | jockey Daniel King | trainer Connor King (14d 1/3) | headgear - | last run 260 days | form P- | MARKET 3.5% | 09:00 median 23.00 | Matchbook 29.00
    DATA: model 6.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 260-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Pit River (hrs_7000000784) | 4yo G | 161lb | OR - | draw 0 | jockey Shane Markey(7) | trainer Gordon Elliott (14d 6/57) | headgear - | last run 144 days | form 9 | MARKET 1.3% | 09:00 median 41.00 | Matchbook 150.00
    DATA: model 12.6% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 23 Jul Wexford NH Flat 16.7f Good 9/14
    DATA for: Last-run finishing speed +5.1% vs that field (finished strongly)
    DATA against: Returns from a 144-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Ballyhoura (hrs_17394401689) | 4yo G | 161lb | OR - | draw 0 | jockey Mark Walsh | trainer P. J. Rothwell (14d 2/35) | headgear - | last run 50 days | form 9 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 5.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Oct Wexford (IRE) Hurdle 20.5f Soft 9/11
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Dark Summit (hrs_51678900) | 4yo G | 161lb | OR - | draw 0 | jockey Eoin Staples(5) | trainer Paul W Flynn (14d 0/8) | headgear - | last run 9 days | form 89 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 6.0% | style Held up (led 3% of runs) | runs in data 13 | last 3: 20 Oct Curragh (IRE) Flat 10f Yielding 2/24 fig 64; 22 Nov Cork (IRE) Hurdle 17f Soft 8/15 fig 97; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 9/17
    DATA against: Best recent form figure 97, 8 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Alabama Girl (hrs_17396958082) | 4yo F | 154lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Sean Aherne (14d 0/2) | headgear - | last run - days | form - | MARKET 0.8% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Ellenrode (hrs_17391400978) | 4yo G | 161lb | OR - | draw 0 | jockey Sean Flanagan | trainer Eric Larkin (14d 0/0) | headgear - | last run - days | form - | MARKET 0.7% | 09:00 median 81.00 | Matchbook 240.00
    DATA: model 6.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Lacken Pillar (hrs_17396959125) | 4yo G | 161lb | OR - | draw 0 | jockey Tiernan Power Roche | trainer Gordon Michael Doyle (14d 0/0) | headgear - | last run - days | form - | MARKET 0.6% | 09:00 median 101.00 | Matchbook 240.00
    DATA: model 6.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Vinted Vinnie (hrs_17394492430) | 4yo G | 161lb | OR - | draw 0 | jockey Simon Torrens | trainer Mr Noel C. Kelly (14d 0/6) | headgear - | last run 40 days | form 0 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 240.00
    DATA: model 5.7% | style Unknown | runs in data 1 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 12/14
    DATA against: Last-run finishing speed -2.7% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Morris From Mayo (hrs_17393384764) | 4yo G | 161lb | OR - | draw 0 | jockey Danny Mullins | trainer R Donohoe (14d 1/2) | headgear - | last run 18 days | form 889 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 460.00
    DATA: model 2.7% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 6 Oct Galway NH Flat 16.6f Yielding To Soft 8/8; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 8/12; 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 9/18
    DATA against: Last-run finishing speed -4.1% vs that field (faded); Poor recent finishing positions
- Mule Skinner (hrs_61911584) | 4yo G | 161lb | OR - | draw 0 | jockey Liam McKenna(3) | trainer Dermot A McLoughlin (14d 0/13) | headgear - | last run 16 days | form 35-89 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 440.00
    DATA: model 10.1% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 13 Jun Downpatrick NH Flat 18.8f Good 8/8; 28 Nov Fairyhouse (IRE) NH Flat 16f Yielding 9/11
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Kims Word (hrs_17395899437) | 4yo F | 154lb | OR - | draw 0 | jockey Donagh Meyler | trainer Ross O'Sullivan (14d 1/10) | headgear - | last run 23 days | form 0 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 460.00
    DATA: model 3.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 17/22
    DATA against: Last-run finishing speed -12.9% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 1:50 Naas | race_id rac_32307627261 | Connolly's RED MILLS Irish EBF Auction & Median Maiden Hurdle
Hurdle |  | 2m3f0y | going Yielding | Turf | 13 runners | rating band - | age 4-5yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Luxor Love (hrs_17394958651) | 5yo G | 166lb | OR - | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 4/37) | headgear - | last run 30 days | form P/1-3 | MARKET 48.8% | 09:00 median 1.73 | Matchbook 1.83
    DATA: model 5.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 3/22 fig 118
    DATA for: Best recent form figure 118, 16 lb above field average; Last-run finishing speed +7.8% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Tiktok Casey (hrs_52495415) | 5yo M | 159lb | OR - | draw 0 | jockey Sam Ewing | trainer Peter Fahey (14d 0/2) | headgear - | last run 135 days | form 3139-4 | MARKET 15.3% | 09:00 median 5.00 | Matchbook 6.40
    DATA: model 7.7% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 1 Feb Leopardstown NH Flat 16f Heavy 3/9; 9 Apr Aintree NH Flat 16.9f Good To Soft 9/20; 1 Aug Galway Hurdle 16.8f Good To Yielding 4/19
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Returns from a 135-day break
- Gonewild (hrs_59928057) | 5yo G | 166lb | OR - | draw 0 | jockey Conor Brassil(3) | trainer Martin Brassil (14d 0/2) | headgear t | last run 227 days | form 734- | MARKET 11.4% | 09:00 median 6.50 | Matchbook 8.80
    DATA: model 10.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 5 Apr Cork NH Flat 19f Yielding 3/16; 1 May Punchestown NH Flat 18.8f Yielding 4/21
    DATA for: Last-run finishing speed +8.9% vs that field (finished strongly)
    DATA against: Returns from a 227-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Marble Hill (hrs_63776335) | 4yo G | 166lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 3/45) | headgear - | last run 27 days | form 2-33 | MARKET 8.7% | 09:00 median 8.50 | Matchbook 12.00
    DATA: model 11.8% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 18 Apr Bellewstown NH Flat 17.1f Yielding 2/15; 26 Oct Galway (IRE) NH Flat 16.5f Heavy 3/7 fig 103; 17 Nov Limerick (IRE) NH Flat 16f Heavy 3/8 fig 91
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data
- Whitepark Lady (hrs_64590659) | 4yo F | 159lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 6/57) | headgear - | last run 215 days | form 3 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 20.00
    DATA: model 3.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 13 May Punchestown Hurdle 16f Good To Yielding 3/8
    DATA for: Last-run finishing speed +4.5% vs that field (finished strongly)
    DATA against: Returns from a 215-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Birdie Conway (hrs_63202895) | 4yo F | 159lb | OR - | draw 0 | jockey Donagh Meyler | trainer Noel Meade (14d 0/6) | headgear - | last run 35 days | form 6-43 | MARKET 3.5% | 09:00 median 23.00 | Matchbook 28.00
    DATA: model 9.8% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 28 Apr Punchestown NH Flat 16.6f Yielding 6/19; 6 Oct Galway NH Flat 16.6f Yielding To Soft 4/8; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 3/11 fig 96
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Best recent form figure 96, 6 lb below field average
- Don't Hold Back (hrs_17394377700) | 4yo G | 166lb | OR - | draw 0 | jockey Sean Flanagan | trainer Paul Nolan (14d 1/18) | headgear h | last run 39 days | form PF-5 | MARKET 3.0% | 09:00 median 17.00 | Matchbook 65.00
    DATA: model 12.3% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Nov Clonmel (IRE) Hurdle 16.5f Good 5/11 fig 105
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Back In Favour (hrs_52709363) | 5yo M | 159lb | OR - | draw 0 | jockey James Smith(3) | trainer Anthony McCann (14d 0/2) | headgear h | last run 16 days | form -83306 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 8.4% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 23 Sep Listowel NH Flat 20f Good 3/11; 13 Oct Punchestown NH Flat 16.2f Good 12/14; 28 Nov Fairyhouse (IRE) NH Flat 16f Yielding 6/11 fig 87
    DATA against: Best recent form figure 87, 15 lb below field average; First run over hurdles in our data
- Rathnaleen Aj (hrs_17390412214) | 4yo F | 159lb | OR - | draw 0 | jockey Michael Kenneally(3) | trainer Edward F Power (14d 1/4) | headgear - | last run 112 days | form 60 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 220.00
    DATA: model 2.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 7 Aug Wexford NH Flat 16.7f Good 6/12; 24 Aug Ballinrobe NH Flat 16.2f Good 10/11
    DATA against: Returns from a 112-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Sylvie Power (hrs_66399347) | 4yo G | 166lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Liz Doyle (14d 0/4) | headgear - | last run 155 days | form 5 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 240.00
    DATA: model 2.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 12 Jul Sligo Hurdle 17.4f Good 5/11
    DATA against: Returns from a 155-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Mon Sheriffe (hrs_52896956) | 5yo G | 166lb | OR 85 | draw 0 | jockey Phillip Enright | trainer Mrs Julie Cashin (14d 0/0) | headgear - | last run 130 days | form 6P-U50 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 260.00
    DATA: model 16.2% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 5 Jun Clonmel Hurdle 16.5f Good UR/16; 24 Jul Kilbeggan Hurdle 18.9f Good 5/10; 6 Aug Sligo Hurdle 17.9f Good 15/16
    DATA against: Returns from a 130-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Idaho Sunrise (hrs_17396012081) | 5yo G | 166lb | OR - | draw 0 | jockey G B Noonan | trainer Eoin Christopher McCarthy (14d 0/5) | headgear - | last run 18 days | form 0 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 610.00
    DATA: model 3.5% | style Unknown | runs in data 1 | last 3: 26 Nov Thurles (IRE) Hurdle 20f Good 10/16
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Last Apache (hrs_62813072) | 5yo G | 166lb | OR - | draw 0 | jockey Eoghan Finegan(5) | trainer Ciaran Murphy (14d 0/8) | headgear - | last run 18 days | form 6-F | MARKET 0.4% | 09:00 median 151.00 | Matchbook 500.00
    DATA: model 5.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 21 Mar Navan NH Flat 16f Soft 6/9; 26 Nov Thurles (IRE) Hurdle 20f Good F/16
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs

## 2:20 Naas | race_id rac_32307629198 | BAR 1 Casino Maiden Hurdle
Hurdle |  | 2m3f0y | going Yielding | Turf | 22 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Ellis Redding (hrs_51341675) | 5yo G | 166lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 3/45) | headgear p (1st time) | last run 49 days | form P/15-6 | MARKET 21.8% | 09:00 median 3.50 | Matchbook 3.80 | CHECK (skip line 3.32)
    DATA: model 8.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 5 Apr Cork NH Flat 19f Yielding 5/16; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 6/10
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Finest Band (hrs_17392984252) | 5yo G | 166lb | OR - | draw 0 | jockey Sean Flanagan | trainer Barry Connell (14d 0/3) | headgear t | last run 36 days | form 06 | MARKET 15.9% | 09:00 median 4.33 | Matchbook 5.70
    DATA: model 2.0% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 28 Sep Roscommon NH Flat 15.6f Good To Yielding 13/16; 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 6/12 fig 92
    DATA for: Best recent form figure 92, 7 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Pros And Cons (hrs_61456430) | 5yo G | 166lb | OR - | draw 0 | jockey Alan O'Sullivan(5) | trainer Seamus Neville (14d 0/1) | headgear - | last run 16 days | form 11-275 | MARKET 12.3% | 09:00 median 5.00 | Matchbook 8.40
    DATA: model 3.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 6 Apr Cork NH Flat 19f Good To Yielding 7/8; 5 Nov Clonmel (IRE) Hurdle 16.5f Good 7/11 fig 93; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 5/25 fig 101
    DATA for: Best recent form figure 101, 16 lb above field average
- Coq Noir (hrs_51557968) | 5yo G | 166lb | OR - | draw 0 | jockey  | trainer Gordon Elliott (14d 6/57) | headgear - | last run 36 days | form 1/6-8 | MARKET 8.2% | 09:00 median 8.50 | Matchbook 11.50
    DATA: model 6.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 17 Mar Wexford NH Flat 16f Soft 6/8; 8 Nov Naas (IRE) Hurdle 19f Good To Yielding 8/10
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Found It (hrs_61012665) | 5yo M | 159lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 6/57) | headgear h (1st time) | last run 20 days | form 217-7 | MARKET 8.0% | 09:00 median 9.00 | Matchbook 11.00
    DATA: model 10.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 2 May Punchestown NH Flat 16f Yielding 7/16; 24 Nov Tramore (IRE) NH Flat 16f Soft To Heavy 7/12 fig 87
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Josh's Jury (hrs_57008315) | 5yo G | 166lb | OR - | draw 0 | jockey Sean Cleary-Farrell(7) | trainer Barry J Fitzgerald (14d 0/0) | headgear - | last run 67 days | form 8-55 | MARKET 7.8% | 09:00 median 9.00 | Matchbook 12.00
    DATA: model 11.4% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 21 Jul Ballinrobe NH Flat 15.5f Good 5/13; 8 Oct Tramore NH Flat 16f Yielding 5/8
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- McAllister (hrs_58962932) | 5yo G | 166lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Paul Nolan (14d 1/18) | headgear - | last run 40 days | form 60-9 | MARKET 7.4% | 09:00 median 7.50 | Matchbook 15.50
    DATA: model 11.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 9/14
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Cross Of Moanrue (hrs_17392713072) | 6yo G | 166lb | OR - | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/35) | headgear - | last run 16 days | form 38-296 | MARKET 6.2% | 09:00 median 12.00 | Matchbook 14.50
    DATA: model 3.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 9/15; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 6/25 fig 92
    DATA for: Best recent form figure 92, 7 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- King Idaho (hrs_59678794) | 5yo G | 166lb | OR - | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/12) | headgear - | last run 13 days | form 6-08 | MARKET 4.0% | 09:00 median 13.00 | Matchbook 38.00
    DATA: model 7.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 13/20; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 8/18
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Line Speed (hrs_59186505) | 7yo G | 166lb | OR - | draw 0 | jockey Ian Power | trainer John E & Thomas Kiely (14d 0/2) | headgear - | last run 11 days | form 558-87 | MARKET 1.3% | 09:00 median 41.00 | Matchbook 110.00
    DATA: model 2.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 5 Apr Cork NH Flat 19f Yielding 8/16; 14 Nov Navan (IRE) NH Flat 16f Good To Yielding 8/9 fig 88; 3 Dec Thurles (IRE) Hurdle 22.5f Good To Yielding 7/16
    DATA against: Poor recent finishing positions
- Rock On Suzie (hrs_17393629869) | 4yo F | 159lb | OR - | draw 0 | jockey Jordan Gainford | trainer Gordon Elliott (14d 6/57) | headgear - | last run 18 days | form 79 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 150.00
    DATA: model 3.6% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 7/11 fig 86; 26 Nov Thurles (IRE) Hurdle 16f Good 9/17 fig 78
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Hill Of Berries (hrs_17392977994) | 4yo G | 166lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer J P Dempsey (14d 1/2) | headgear - | last run 35 days | form 08 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 1.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 28 Sep Roscommon Hurdle 15.6f Good To Yielding 13/13; 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 8/10
    DATA against: Last-run finishing speed -2.6% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Royal Mal (hrs_58565290) | 5yo G | 166lb | OR - | draw 0 | jockey Donagh Meyler | trainer Mrs Gillian Callaghan (14d 0/1) | headgear - | last run 9 days | form F35-00 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 180.00
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 6 Apr Cork NH Flat 19f Good To Yielding 5/8; 22 May Downpatrick Hurdle 18.8f Good To Yielding 13/15; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 13/26
- It's Buster's Way (hrs_65451407) | 5yo G | 166lb | OR - | draw 0 | jockey Gavin Brouder | trainer Sabrina J Harty (14d 0/2) | headgear - | last run 9 days | form 0070 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 240.00
    DATA: model 2.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 3 Aug Cork NH Flat 18f Good 14/17; 1 Oct Clonmel Hurdle 19.7f Good 7/11; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 12/26
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Kaspar Des Bordes (hrs_17394957608) | 6yo G | 166lb | OR - | draw 0 | jockey G B Noonan | trainer Eoin Christopher McCarthy (14d 0/5) | headgear - | last run 11 days | form 34F-60 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 240.00
    DATA: model 2.4% | style Held up (led 8% of runs) | runs in data 2 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 6/15; 3 Dec Thurles (IRE) Hurdle 16f Good To Yielding 15/15
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Gerrymadiddler (hrs_17392904984) | 6yo G | 166lb | OR - | draw 0 | jockey Paddy Cody(7) | trainer Liam P Cusack (14d 0/2) | headgear h | last run 13 days | form P-FP8 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 280.00
    DATA: model 2.5% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 2 Oct Gowran Park Hurdle 16.4f Good F/20; 17 Nov Limerick (IRE) Hurdle 16f Heavy PU/12; 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 8/14 fig 78
    DATA against: Best recent form figure 78, 7 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs
- Deadly Diva (hrs_17394960737) | 6yo M | 159lb | OR - | draw 0 | jockey Michael Kenneally(3) | trainer Edward F Power (14d 1/4) | headgear - | last run 9 days | form P89 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 300.00
    DATA: model 4.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 5 Nov Clonmel (IRE) NH Flat 16.5f Good 8/12; 5 Dec Navan (IRE) NH Flat 16f Good To Yielding 9/13 fig 59
    DATA against: Best recent form figure 59, 26 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Long Story (hrs_65069081) | 6yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer John Neilan (14d 0/0) | headgear - | last run 32 days | form 795007 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 300.00
    DATA: model 1.3% | style Held up (led 3% of runs) | runs in data 7 | last 3: 28 Sep Roscommon NH Flat 15.6f Good To Yielding 15/16; 25 Oct Galway (IRE) Hurdle 21.5f Soft 10/12; 12 Nov Thurles (IRE) Hurdle 20f Good 7/11
    DATA against: Last-run finishing speed -4.2% vs that field (faded); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Park On The Green (hrs_17393944855) | 6yo M | 159lb | OR - | draw 0 | jockey Mr D Doyle(5) | trainer Timothy Doyle (14d 0/4) | headgear - | last run 11 days | form 7U0 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 460.00
    DATA: model 2.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 17 Oct Limerick (IRE) NH Flat 17f Good To Yielding 7/8; 19 Nov Thurles (IRE) Hurdle 22.5f Good UR/14; 3 Dec Thurles (IRE) Hurdle 22.5f Good To Yielding 11/16
    DATA against: Last-run finishing speed -5.1% vs that field (faded); Poor recent finishing positions; Fell or unseated in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Bridgie Browne (hrs_63171724) | 6yo M | 159lb | OR - | draw 0 | jockey Niall Moore(5) | trainer W J Martin (14d 0/2) | headgear - | last run 8 days | form 8-0P0 | MARKET 0.4% | 09:00 median 126.00 | Matchbook 990.00
    DATA: model 1.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 16 May Wexford NH Flat 16f Good To Yielding 11/14; 3 Jul Wexford Hurdle 24.5f Good PU/11; 6 Dec Cork (IRE) Hurdle 17.5f Yielding To Soft 10/20
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 2 jumps runs
- Attack Or Defend (hrs_17395462420) | 5yo G | 166lb | OR - | draw 0 | jockey Kieren Buckley | trainer D Broad (14d 0/1) | headgear - | last run 11 days | form F3F-00 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 600.00
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 22/22; 3 Dec Thurles (IRE) Hurdle 16f Good To Yielding 12/15
    DATA against: Last-run finishing speed -2.0% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Creevybeg (hrs_63586222) | 4yo F | 159lb | OR - | draw 0 | jockey  | trainer C A McBratney (14d 0/5) | headgear - | last run 9 days | form 0-00 | MARKET 0.3% | 09:00 median 126.00 | Matchbook 1000.00
    DATA: model 1.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 12 Apr Down Royal Hurdle 19.8f Good 14/15; 31 May Kilbeggan Hurdle 19.1f Good To Yielding 12/14; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 17/17
    DATA against: Last-run finishing speed -7.7% vs that field (faded); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 2:50 Naas | race_id rac_32307631135 | Naas Racecourse Membership On Sale Now Mares Maiden Hurdle
Hurdle |  | 2m0f0y | going Yielding | Turf | 23 runners | rating band - | age 4yo+
DATA pace: Lone leader - Celestial Tune is the only habitual front-runner and may be allowed an easy lead.
- Contorsion (hrs_53148158) | 4yo F | 161lb | OR - | draw 0 | jockey Mark Walsh | trainer Joseph Patrick O'Brien (14d 5/24) | headgear - | last run 43 days | form - | MARKET 18.0% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    DATA: model 8.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 5 May Gowran Park Flat 14f Good To Yielding 5/10; 20 Oct Curragh (IRE) Flat 12f Yielding 1/8 fig 87; 1 Nov Curragh (IRE) Flat 12f Yielding 2/12 fig 96
    DATA for: Trainer 21% wins (5/24), last 14 days; Last-run finishing speed +2.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: First run over hurdles in our data
- Coole Cafe (hrs_59399697) | 4yo F | 161lb | OR - | draw 0 | jockey Sam Ewing | trainer Ian Patrick Donoghue (14d 1/10) | headgear h | last run 18 days | form 7113-2 | MARKET 14.0% | 09:00 median 4.33 | Matchbook 5.80
    DATA: model 9.5% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 22 Mar Limerick NH Flat 16.2f Soft To Heavy 1/7; 29 Apr Punchestown NH Flat 16.6f Yielding 3/16; 26 Nov Thurles (IRE) Hurdle 16f Good 2/17 fig 108
    DATA for: Best recent form figure 108, 10 lb above field average; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Latosca Du Houx (hrs_50590323) | 5yo M | 161lb | OR - | draw 0 | jockey Brian Hayes | trainer W. P. Mullins (14d 11/36) | headgear h (1st time) | last run 229 days | form 1R- | MARKET 11.6% | 09:00 median 6.00 | Matchbook 6.00
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 10 Feb Ayr NH Flat 16f Soft 1/7; 29 Apr Punchestown NH Flat 16.6f Yielding RO/16
    DATA for: Trainer 31% wins (11/36), last 14 days; Has won at this trip or further; First-time headgear
    DATA against: Returns from a 229-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Kirsca De Thaix (hrs_46514664) | 6yo M | 161lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 11/36) | headgear - | last run 1127 days | form 1/ | MARKET 10.8% | 09:00 median 7.00 | Matchbook 6.60
    DATA: model 3.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (11/36), last 14 days
    DATA against: Returns from a 1127-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Royale Walk (hrs_17395474936) | 5yo M | 161lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/37) | headgear t | last run 29 days | form 1-2 | MARKET 9.8% | 09:00 median 6.00 | Matchbook 8.00
    DATA: model 3.1% | style Unknown | runs in data 1 | last 3: 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 2/17 fig 105
    DATA for: Best recent form figure 105, 8 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Royal Hillsborough (hrs_49789600) | 6yo M | 161lb | OR - | draw 0 | jockey Sean Flanagan | trainer S. R. B. Crawford (14d 2/14) | headgear - | last run 316 days | form P/232- | MARKET 8.2% | 09:00 median 8.00 | Matchbook 9.20
    DATA: model 8.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Feb Leopardstown NH Flat 16f Heavy 2/9
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly)
    DATA against: Returns from a 316-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Celestial Tune (hrs_50875167) | 5yo M | 161lb | OR - | draw 0 | jockey Daniel King | trainer Thomas Cooper (14d 0/5) | headgear t | last run 229 days | form /11P2- | MARKET 7.1% | 09:00 median 9.00 | Matchbook 10.50
    DATA: model 7.1% | style Leader (led 38% of runs) | runs in data 2 | last 3: 1 Feb Leopardstown NH Flat 16f Heavy PU/9; 29 Apr Punchestown NH Flat 16.6f Yielding 2/16
    DATA for: Last-run finishing speed +6.1% vs that field (finished strongly); Pace: may get an uncontested lead
    DATA against: Returns from a 229-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Michonne (hrs_45226447) | 4yo F | 161lb | OR 120 | draw 0 | jockey Donagh Meyler | trainer Mrs John Harrington (14d 1/6) | headgear - | last run 64 days | form 725-3 | MARKET 3.9% | 09:00 median 15.00 | Matchbook 21.00
    DATA: model 4.6% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 16 Sep Clonmel Flat 16.8f Yielding 11/11; 2 Oct Gowran Park Hurdle 16.4f Good 3/13; 11 Oct Naas Flat 16f Soft 17/17
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- Tintara (hrs_52236681) | 5yo M | 161lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 6/57) | headgear - | last run 29 days | form F229-4 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 22.00
    DATA: model 3.0% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 6 Apr Cork NH Flat 16f Yielding 2/8; 29 Apr Punchestown NH Flat 16.6f Yielding 9/16; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 4/17 fig 94
- Railwayview Lady (hrs_53993912) | 4yo F | 161lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 3/45) | headgear - | last run 9 days | form 5R7 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 50.00
    DATA: model 2.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 5/13 fig 96; 26 Nov Thurles (IRE) Hurdle 16f Good RR/17; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 7/17 fig 91
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly)
- Are You There (hrs_65451673) | 7yo M | 161lb | OR - | draw 0 | jockey  | trainer T M Walsh (14d 1/2) | headgear - | last run 190 days | form 6 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 65.00
    DATA: model 5.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 7 Jun Punchestown NH Flat 16.4f Good 6/10
    DATA for: Last-run finishing speed +4.2% vs that field (finished strongly)
    DATA against: Returns from a 190-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Bluebell Breeze (hrs_65225405) | 4yo F | 161lb | OR - | draw 0 | jockey Miss Charlotte Butler(7) | trainer A D Leahy (14d 0/0) | headgear - | last run 23 days | form 747914 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 75.00
    DATA: model 7.0% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 28 Sep Roscommon Hurdle 20.2f Good To Yielding 9/15; 25 Oct Galway (IRE) NH Flat 16f Soft 1/6 fig 98; 21 Nov Punchestown (IRE) NH Flat 16.5f Good To Yielding 4/9 fig 91
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 2 runs
- Whelkeen View (hrs_17393979274) | 4yo F | 161lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Paul Nolan (14d 1/18) | headgear - | last run 20 days | form 35 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 80.00
    DATA: model 4.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 25 Oct Wexford (IRE) Hurdle 20.5f Soft 3/11 fig 105; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 5/10 fig 99
    DATA for: Best recent form figure 105, 8 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Onlyonecece (hrs_17396570086) | 4yo F | 161lb | OR - | draw 0 | jockey Niall Moore(5) | trainer Donncha Duggan (14d 1/6) | headgear - | last run - days | form - | MARKET 1.1% | 09:00 median 81.00 | Matchbook 75.00
    DATA: model 3.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Big Budgie (hrs_51155930) | 6yo M | 161lb | OR - | draw 0 | jockey Phillip Enright | trainer Mrs Julie Cashin (14d 0/0) | headgear - | last run 98 days | form 8/70 | MARKET 1.1% | 09:00 median 81.00 | Matchbook 80.00
    DATA: model 2.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 7 Jun Punchestown NH Flat 16.4f Good 7/10; 7 Sep Galway NH Flat 16.7f Soft 11/18
    DATA against: Returns from a 98-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Reilly's Pocket (hrs_17394404818) | 4yo F | 161lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Paul Nolan (14d 1/18) | headgear - | last run 50 days | form 6 | MARKET 0.9% | 09:00 median 101.00 | Matchbook 100.00
    DATA: model 1.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Oct Wexford (IRE) Hurdle 20.5f Soft 6/11 fig 95
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Gotawinnerinyou (hrs_64135225) | 4yo F | 161lb | OR - | draw 0 | jockey  | trainer P. A. Fahy (14d 2/9) | headgear - | last run 20 days | form 0-99 | MARKET 0.8% | 09:00 median 151.00 | Matchbook 75.00
    DATA: model 1.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 28 Apr Punchestown NH Flat 16.6f Yielding 11/18; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 9/11; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 9/10
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Poor recent finishing positions
- Finnellatimes (hrs_17393748771) | 5yo M | 161lb | OR - | draw 0 | jockey Patrick M O'Brien(5) | trainer Dermot A McLoughlin (14d 0/13) | headgear - | last run 9 days | form 670 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 130.00
    DATA: model 5.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 13 Oct Punchestown NH Flat 16.2f Good 6/14; 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 7/17 fig 79; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 17/26
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Best recent form figure 79, 18 lb below field average; Trainer 0 wins from 13 runs, last 14 days; Poor recent finishing positions
- Hetty Parker (hrs_17391026541) | 4yo F | 161lb | OR - | draw 0 | jockey Josh Williamson(3) | trainer J P Dempsey (14d 1/2) | headgear - | last run 16 days | form 60 | MARKET 0.8% | 09:00 median 201.00 | Matchbook 75.00
    DATA: model 2.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 19 Aug Sligo NH Flat 18.6f Good 6/8; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 15/25
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- My Vonnie (hrs_41750667) | 5yo M | 161lb | OR - | draw 0 | jockey James Smith(3) | trainer M M Rice (14d 0/1) | headgear p | last run 38 days | form /- | MARKET 0.7% | 09:00 median 201.00 | Matchbook 75.00
    DATA: model 3.7% | style Prominent (led 38% of runs) | runs in data 9 | last 3: 25 Sep Dundalk Flat 12f Standard 10/14; 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 5/13 fig 50; 6 Nov Dundalk (AW) (IRE) Flat 12f Standard 9/10 fig 26
    DATA against: Last-run finishing speed -2.6% vs that field (faded); First run over hurdles in our data
- Cracker's Diamond (hrs_17395529172) | 5yo M | 161lb | OR - | draw 0 | jockey Liam Quinlan | trainer Ray Hackett (14d 0/1) | headgear - | last run 18 days | form 0 | MARKET 0.6% | 09:00 median 201.00 | Matchbook 90.00
    DATA: model 1.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 26 Nov Thurles (IRE) Hurdle 16f Good 14/17
    DATA against: Last-run finishing speed -5.2% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Miss Stargazer (hrs_17394778212) | 4yo F | 161lb | OR - | draw 0 | jockey Rian Lane(7) | trainer E Bolger (14d 1/2) | headgear - | last run 22 days | form 00 | MARKET 0.6% | 09:00 median 201.00 | Matchbook 100.00
    DATA: model 1.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 11/19; 22 Nov Cork (IRE) Hurdle 17f Soft 14/15
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Quinta Dourada (hrs_17394962823) | 5yo M | 161lb | OR - | draw 0 | jockey  | trainer Miss Hilary McLoughlin (14d 1/5) | headgear - | last run 22 days | form 08 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 200.00
    DATA: model 2.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 13/17; 22 Nov Punchestown (IRE) NH Flat 16.5f Good To Yielding 8/10
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data

## 3:20 Naas | race_id rac_32307633072 | John Thomas McNamara Series (Q.R.) Handicap Hurdle
Hurdle |  | 2m0f0y | going Yielding | Turf | 12 runners | rating band - | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Pavilion End, Marelly, Cry Before Dawn). A contested lead should set things up for horses coming from behind.
- Club Manager (hrs_32567759) | 6yo G | 171lb | OR 108 | draw 0 | jockey Mr L P Shanahan | trainer Ross O'Sullivan (14d 1/10) | headgear p | last run 50 days | form 2824-6 | MARKET 16.8% | 09:00 median 4.50 | Matchbook 5.70 | CHECK (skip line 4.27)
    comment: Club Manager has run over today's trip and on this going, and he was second twice in his last five starts, with a fourth two starts back before a sixth last time out.
    DATA: model 14.0% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 25 Jan Naas Hurdle 18.7f Heavy 4/13; 1 Oct Bellewstown Flat 12.3f Soft To Heavy 9/11; 25 Oct Wexford (IRE) Hurdle 17f Soft 6/13 fig 101
    DATA for: Best recent form figure 101, 7 lb above field average; Official rating 108, 10 lb above field average
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 2 runs
- Better Times (hrs_47837433) | 6yo G | 168lb | OR 105 | draw 0 | jockey Mr E P Cloke(4) | trainer S G Carey (14d 0/4) | headgear t (1st time) | last run 29 days | form 478939 | MARKET 10.8% | 09:00 median 7.50 | Matchbook 8.60
    comment: Better Times arrives fresh after 29 days and has run on today's going before, while a third two starts back shows he can bridge the gap at 168 lb off 105.
    DATA: model 8.4% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 3 Oct Gowran Park Hurdle 24.2f Good To Yielding 9/11; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding 3/14 fig 103; 15 Nov Navan (IRE) Hurdle 21f Good To Yielding 9/16
    DATA for: Best recent form figure 103, 9 lb above field average; Official rating 105, 8 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Carries 8 lb more than average
- Jaadil (hrs_35528612) | 5yo M | 154lb | OR 91 | draw 0 | jockey Mr J G Chute(4) | trainer E McNamara (14d 0/2) | headgear - | last run 32 days | form PF953P | MARKET 10.7% | 09:00 median 8.50 | Matchbook 8.20
    comment: Jaadil was pulled up last time out and is winless in her last six, with a fell and another pulled up in that spell, so she is hard to fancy at 154 lb.
    DATA: model 9.9% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 24 Sep Listowel Hurdle 16f Good 5/13; 18 Oct Limerick (IRE) Hurdle 19.5f Good To Yielding 3/14 fig 89; 12 Nov Thurles (IRE) Hurdle 16f Good UR/16
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 89, 5 lb below field average; Official rating 91, 6 lb below field average; Fell or unseated in 2 of its last 5 jumps runs
- Cry Before Dawn (hrs_59058517) | 6yo M | 148lb | OR 85 | draw 0 | jockey Mr J J Berry(2) | trainer Patrick T Foley (14d 0/7) | headgear h | last run 13 days | form 0398-P | MARKET 10.5% | 09:00 median 8.20 | Matchbook 8.60
    comment: Pulled up last time out and beaten in an eighth and a ninth before that, Cry Before Dawn is hard to fancy, and she remains winless in her last five starts.
    DATA: model 7.3% | style Leader (led 43% of runs) | runs in data 5 | last 3: 4 Mar Naas Hurdle 16f Soft To Heavy 9/17; 2 Apr Clonmel Hurdle 15.9f Soft 8/16; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft PU/16
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 85, 12 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Jerisk Star (hrs_33903989) | 7yo G | 162lb | OR 99 | draw 0 | jockey Mr B Doyle Murphy(4) | trainer Liz Doyle (14d 0/4) | headgear t | last run 206 days | form /1UF-0 | MARKET 8.3% | 09:00 median 10.00 | Matchbook 11.00
    comment: The risk is a 206-day absence, with a fall and an unseating in his last three outings.
    DATA: model 7.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 May Downpatrick Chase 19.5f Good To Yielding 10/14
    DATA against: Returns from a 206-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Pavilion End (hrs_38884804) | 6yo G | 166lb | OR 103 | draw 0 | jockey Mr B M Coonan | trainer Charles O'Brien (14d 0/3) | headgear - | last run 62 days | form 5750-0 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 12.2% | style Leader (led 23% of runs) | runs in data 10 | last 3: 20 Aug Leopardstown Flat 13f Good To Yielding 3/11; 18 Sep Dundalk Flat 12f Standard 9/10; 13 Oct Punchestown Hurdle 16.2f Good 10/11
    DATA for: Official rating 103, 6 lb above field average
    DATA against: Carries 6 lb more than average; Pace: likely to be taken on for the lead
- Chef's Kiss (hrs_39431721) | 6yo G | 156lb | OR 93 | draw 0 | jockey Mr J L Scallan | trainer P. J. Rothwell (14d 2/35) | headgear - | last run 552 days | form 373/8- | MARKET 7.6% | 09:00 median 11.00 | Matchbook 12.00
    comment: Chef's Kiss was beaten into eighth last time out, though he had a third two starts back, and he returns after 552 days off, which is a major question mark.
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 552-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rockstown Girl (hrs_30865527) | 8yo M | 166lb | OR 103 | draw 0 | jockey Mr R M McParland(2) | trainer Anthony McCann (14d 0/2) | headgear tp | last run 11 days | form 742P44 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 13.50
    comment: Fourth last time out and again two starts back, with a second four starts back, Rockstown Girl is consistent and fresh after 11 days, and she has run over today's trip and going.
    DATA: model 1.4% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 22 Oct Clonmel (IRE) Chase 21f Good PU/15; 8 Nov Naas (IRE) Chase 16f Good To Yielding 4/4; 3 Dec Thurles (IRE) Chase 21.5f Good 4/16 fig 94
    DATA for: Official rating 103, 6 lb above field average; Has won at this trip or further
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Gamigin (hrs_24115427) | 8yo G | 172lb | OR 109 | draw 0 | jockey Mr J Dunne | trainer Mr Noel C. Kelly (14d 0/6) | headgear tp | last run 212 days | form 0266-1 | MARKET 6.2% | 09:00 median 8.50 | Matchbook 24.00
    comment: The main risk is a 212-day absence, plus 172 lb on his back.
    DATA: model 14.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 7 Mar Ayr Hurdle 16f Soft 6/7; 29 Mar Downpatrick Hurdle 17.8f Yielding To Soft 6/10; 16 May Wexford Hurdle 17f Good To Yielding 1/14
    DATA for: Official rating 109, 12 lb above field average; Last-run finishing speed +5.5% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 12 lb more than average; Returns from a 212-day break
- Marelly (hrs_27428632) | 9yo G | 161lb | OR 98 | draw 0 | jockey Mr B J Walsh | trainer P. J. Rothwell (14d 2/35) | headgear b | last run 258 days | form 13942- | MARKET 5.8% | 09:00 median 9.00 | Matchbook 27.00
    comment: Marelly arrives having finished second last time out, with a third four starts back and a win five starts back, and he has run over today's trip and going before.
    DATA: model 10.9% | style Leader (led 79% of runs) | runs in data 5 | last 3: 7 Mar Gowran Park Hurdle 16.2f Heavy 9/11; 22 Mar Limerick Hurdle 16.2f Soft To Heavy 4/13; 31 Mar Limerick Chase 17.9f Soft 2/6
    DATA for: Has won at this trip or further
    DATA against: Returns from a 258-day break; Aged 9, older than most of this field; Pace: likely to be taken on for the lead
- Man Down (hrs_17391270603) | 5yo G | 155lb | OR 92 | draw 0 | jockey Mr C J Shine | trainer Donncha Duggan (14d 1/6) | headgear - | last run 20 days | form 0679U9 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 17.00
    comment: Man Down is winless in recent starts, with a ninth last time out, an unseated two starts back and a ninth three starts back, so he is hard to fancy.
    DATA: model 4.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 17 Oct Limerick (IRE) Hurdle 19f Good To Yielding 9/18 fig 84; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding UR/14; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 9/15
    DATA for: Carries 6 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 84, 10 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 92, 6 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs
- Poetic Parable (hrs_66463404) | 5yo M | 147lb | OR 84 | draw 0 | jockey Mr S Cotter(2) | trainer Ross O'Sullivan (14d 1/10) | headgear - | last run 40 days | form 700 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    comment: Lightly raced and yet to win, Poetic Parable returns after 40 days with a seventh three starts back and two unplaced runs since, so there could be more to come from this unexposed mare, who carries 147 lb off an official mark of 84.
    DATA: model 3.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 6 Jul Roscommon Hurdle 15.9f Good 7/15; 2 Oct Gowran Park Hurdle 16.4f Good 12/20; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 11/14
    DATA for: Carries 14 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 84, 14 lb below field average; Poor recent finishing positions
