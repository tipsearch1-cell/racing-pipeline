# Card review packet: Fairyhouse, 2026-11-29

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


## 12:00 Fairyhouse | race_id rac_32306048606 | BAR 1 Betting Ladies Handicap Steeplechase
Chase |  | 2m5f30y | going Yielding | Turf | 13 runners | rating band - | age 5yo+
DATA pace: Lone leader - Casey West is the only habitual front-runner and may be allowed an easy lead.
- Kobalt St Georges (hrs_39698890) | 6yo G | 155lb | OR 109 | draw 0 | jockey Anna McGuinness(7) | trainer Robert Tyner (14d 0/5) | headgear - | last run 35 days | form 1145-2 | MARKET 21.9% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    comment: Kobalt St Georges bounced back from a mid-form dip with a second last time out, having won four and five starts back, and he has run over today's trip and going.
    DATA: model 17.2% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 22 Feb Naas Chase 20f Heavy 4/12; 19 Mar Cork Hurdle 20f Yielding 5/18; 25 Oct Wexford (IRE) Chase 19.5f Soft 2/10 fig 110
- Vaureal (hrs_38203011) | 7yo G | 168lb | OR 122 | draw 0 | jockey Caragh Monaghan(7) | trainer Ian Patrick Donoghue (14d 0/6) | headgear - | last run 14 days | form 25-107 | MARKET 14.9% | 09:00 median 5.00 | Matchbook 6.60
    comment: Vaureal is a fit gelding, back within 14 days, with a win three starts back and a second five starts back, and he has run over today's trip and going before.
    DATA: model 5.7% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 7 Jun Punchestown Chase 20.2f Good 1/12; 1 Oct Clonmel Hurdle 16.8f Good 11/12; 15 Nov Navan (IRE) Chase 24f Yielding 7/18 fig 116
    DATA for: Best recent form figure 116, 9 lb above field average; Official rating 122, 13 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 13 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Scalpnagoon (hrs_412712048) | 6yo G | 160lb | OR 114 | draw 0 | jockey Ms A M Connolly(7) | trainer Gordon Elliott (14d 7/61) | headgear t | last run 35 days | form 423541 | MARKET 12.1% | 09:00 median 6.00 | Matchbook 8.20
    comment: Scalpnagoon arrives a winner last time out after a 35-day break, and he has run over today's distance and going before.
    DATA: model 11.1% | style Prominent (led 23% of runs) | runs in data 11 | last 3: 21 Aug Kilbeggan Chase 25.8f Good To Yielding 5/8; 24 Sep Perth Chase 20.1f Good 4/5; 25 Oct Wexford (IRE) Chase 19.5f Soft 1/10 fig 114
    DATA for: Best recent form figure 114, 7 lb above field average; Official rating 114, 5 lb above field average
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Il Silenzio (hrs_33774573) | 9yo G | 146lb | OR 100 | draw 0 | jockey Miss Georgie Benson(7) | trainer Martin Brassil (14d 1/7) | headgear tp | last run 20 days | form -41353 | MARKET 9.9% | 09:00 median 8.00 | Matchbook 9.20
    comment: Fit after 20 days off, he has run over today's trip and going, but 146 lb looks a big ask.
    DATA: model 12.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 11 Sep Ballinrobe Chase 23.3f Good To Yielding 3/16; 1 Oct Clonmel Hurdle 19.7f Good 5/16; 9 Nov Punchestown (IRE) Chase 24.5f Good To Yielding 3/12 fig 99
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 99, 8 lb below field average; Official rating 100, 9 lb below field average
- Ma Jacks Hill (hrs_40352438) | 6yo G | 170lb | OR 124 | draw 0 | jockey Miss Charlotte Butler(7) | trainer Gordon Elliott (14d 7/61) | headgear tb | last run 57 days | form 318523 | MARKET 8.8% | 09:00 median 8.50 | Matchbook 11.50
    comment: Ma Jacks Hill arrives in solid form, third last time out and a second two starts back, and he has run over today's trip and going before. Carrying 170 lb is a hefty burden, and 57 days off the track is the main risk.
    DATA: model 9.0% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 8 Aug Kilbeggan Chase 20.2f Good 5/8; 28 Aug Wexford Chase 19.5f Yielding 2/5; 3 Oct Gowran Park Chase 24f Good To Yielding 3/6
    DATA for: Official rating 124, 15 lb above field average; Good recent finishing positions
    DATA against: Carries 15 lb more than average; Race comments mention jumping mistakes in 5 of its last 5 runs
- Attaboyarchie (hrs_28720832) | 9yo G | 146lb | OR 100 | draw 0 | jockey Miss E J Sweeney(7) | trainer Karl Thornton (14d 0/3) | headgear - | last run 29 days | form 2-5U06 | MARKET 7.0% | 09:00 median 10.00 | Matchbook 15.00
    comment: Winless in his last five and a sixth last time out, Attaboyarchie is hard to fancy after an unplaced effort and an unseated rider in the two runs before that. He has run over today's trip and going, and a second five starts back shows some ability, but 146 lb is a big ask.
    DATA: model 6.0% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 21 May Limerick Chase 24.7f Good UR/8; 9 Jun Sligo Hurdle 25.8f Yielding 10/16; 31 Oct Down Royal (IRE) Chase 24f Good 6/12 fig 96
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 96, 11 lb below field average; Official rating 100, 9 lb below field average; Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Casey West (hrs_23281202) | 10yo G | 149lb | OR 103 | draw 0 | jockey Miss P Elvin(7) | trainer P. J. Rothwell (14d 1/35) | headgear p | last run 262 days | form 256P3- | MARKET 5.6% | 09:00 median 15.00 | Matchbook 16.50
    comment: Casey West showed a return to form with a third last time out, though that came 262 days ago and a pulled up two starts back is a worry, while he is yet to win in his last five. He has run over today's trip and going, but carries 149 lb with a yard struggling at 1/35.
    DATA: model 8.1% | style Leader (led 29% of runs) | runs in data 3 | last 3: 8 Feb Navan Chase 24f Heavy 6/17; 14 Feb Gowran Park Chase 19.3f Heavy PU/9; 12 Mar Limerick Chase 22.8f Heavy 3/6
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Carries 6 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 103, 6 lb below field average; Returns from a 262-day break; Pulled up in 1 of its last 3 jumps runs
- Dgalwaygallivantor (hrs_34099527) | 7yo G | 161lb | OR 115 | draw 0 | jockey Miss Ella Herbison(7) | trainer Gavin Cromwell (14d 2/36) | headgear t | last run 35 days | form 13/1-7 | MARKET 5.3% | 09:00 median 13.00 | Matchbook 20.00
    comment: Two wins in his last four starts, including a first two starts back, but he was only seventh last time out and returns after 35 days off.
    DATA: model 7.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Oct Galway (IRE) Chase 22.5f Soft To Heavy 7/9
    DATA for: Official rating 115, 6 lb above field average
    DATA against: Carries 6 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Nolans Rocco (hrs_48854022) | 7yo M | 141lb | OR 95 | draw 0 | jockey Miss S A Carter(7) | trainer Padraig Butler (14d 0/0) | headgear - | last run 56 days | form 21P-70 | MARKET 4.2% | 09:00 median 17.00 | Matchbook 24.00
    comment: Nolans Rocco is hard to fancy after an unplaced run last time, a seventh two starts back and a pulled-up effort before that, and she returns after 56 days off.
    DATA: model 6.0% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 10 Apr Wexford Chase 19.5f Good To Yielding PU/16; 7 Sep Galway Chase 22.5f Yielding 7/11; 4 Oct Killarney Chase 23.5f Good To Yielding 10/15
    DATA for: Has won at this trip or further; Carries 14 lb less than average
    DATA against: Official rating 95, 14 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Begger (hrs_41378386) | 6yo G | 151lb | OR 105 | draw 0 | jockey Ms L A Byrne(7) | trainer W. Harvey (14d 0/2) | headgear - | last run 86 days | form 5-U701 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 32.00
    comment: The one concern is an 86-day break, which leaves fitness to prove, and he carries 151 lb off an official mark of 105.
    DATA: model 2.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 7 May Wexford Chase 23f Good To Yielding UR/8; 28 Jul Galway Chase 18.2f Good 10/10; 4 Sep Kilbeggan Chase 24f Good To Yielding 1/4
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 2 of its last 4 jumps runs
- Soloman Lane (hrs_23111326) | 11yo G | 162lb | OR 116 | draw 0 | jockey Miss J Townend | trainer Martin Hassett (14d 0/3) | headgear - | last run 322 days | form 5/410- | MARKET 3.0% | 09:00 median 21.00 | Matchbook 40.00
    comment: Soloman Lane won two starts back and has run over today's trip and going, but he was unplaced last time out and returns after 322 days off, while carrying 162 lb.
    DATA: model 6.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 11 Jan Punchestown Chase 22.6f Soft 11/13
    DATA for: Official rating 116, 7 lb above field average
    DATA against: Last-run finishing speed -15.4% vs that field (faded); Carries 7 lb more than average; Returns from a 322-day break; Lightly raced: 1 run in our data, so the model has little to go on; Aged 11, older than most of this field
- Mighty Oak Lad (hrs_33975242) | 8yo G | 146lb | OR 100 | draw 0 | jockey Sarah Kavanagh(7) | trainer Karl Thornton (14d 0/3) | headgear - | last run 281 days | form 32/PP- | MARKET 2.2% | 09:00 median 34.00 | Matchbook 46.00
    comment: Mighty Oak Lad is hard to fancy after two pulled-up efforts in his last two outings and a 281-day absence, though he has run over today's trip and was second and third in the two runs before those.
    DATA: model 4.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 8 Feb Navan Chase 24f Heavy PU/17; 21 Feb Fairyhouse Chase 23.8f Heavy PU/13
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 100, 9 lb below field average; Returns from a 281-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 2 of its last 2 jumps runs
- Secret She Keeps (hrs_24228596) | 9yo M | 156lb | OR 110 | draw 0 | jockey Ms J I Stokes(7) | trainer Timothy Doyle (14d 0/2) | headgear - | last run 239 days | form 84/P4- | MARKET 1.9% | 09:00 median 34.00 | Matchbook 60.00
    comment: Secret She Keeps filed a fourth last time out, and a fourth three starts back, and has run over today's trip and going before, but she is winless in her last four, pulled up two starts back and returns after 239 days off.
    DATA: model 3.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Apr Fairyhouse Chase 21.2f Yielding To Soft 4/10
    DATA against: Last-run finishing speed -5.0% vs that field (faded); Returns from a 239-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 12:30 Fairyhouse | race_id rac_32306050543 | BAR 1 Betting Juvenile Hurdle (Grade 3)
Hurdle | Class 1 | 2m0f0y | going Yielding | Turf | 8 runners | rating band - | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Interstellar (hrs_63586096) | 3yo G | 154lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 18/58) | headgear - | last run 234 days | form 11- | MARKET 47.5% | 09:00 median 1.83 | Matchbook 1.96
    comment: Unbeaten in his last two starts, winning last time out and again two starts back, Interstellar is unexposed and open to improvement, though he returns after 234 days off and carries 154 lb. His yard is in cracking form, with 18 winners from 58 in the last 14 days.
    DATA: model 9.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (18/58), last 14 days
    DATA against: Returns from a 234-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rare Et Precieux (hrs_62296374) | 3yo G | 150lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 7/61) | headgear t (1st time) | last run 272 days | form 1- | MARKET 27.4% | 09:00 median 3.13 | Matchbook 3.50
    comment: Unexposed gelding who won last time out, but he returns after 272 days off and has only that one recent run to go on, so he may have more to offer. He carries 150 lb.
    DATA: model 8.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 272-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Sea Of Dubka (hrs_57878016) | 3yo F | 147lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 5/37) | headgear - | last run 47 days | form 11 | MARKET 8.9% | 09:00 median 9.50 | Matchbook 11.00
    DATA: model 22.2% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 17 Jul Down Royal Flat 13f Good 1/7; 20 Aug Killarney Hurdle 17f Good 1/11; 13 Oct Punchestown Hurdle 16.2f Good 1/9
    DATA for: Has won at this trip or further; Good recent finishing positions
- Bell Ex Too (hrs_63069622) | 3yo G | 154lb | OR 115 | draw 0 | jockey Michael Kenneally | trainer R P Cody (14d 0/1) | headgear - | last run 22 days | form 151 | MARKET 5.6% | 09:00 median 13.00 | Matchbook 20.00
    comment: Bell Ex Too won last time out and is two from three in recent starts, with a fifth two starts back and a win three starts back, and a 22-day break keeps him fresh.
    DATA: model 28.9% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 11 Sep Ballinrobe Hurdle 18f Good To Yielding 1/13; 13 Oct Punchestown Hurdle 16.2f Good 5/9; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 1/8 fig 109
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- Le Citadin (hrs_17396244670) | 3yo G | 150lb | OR - | draw 0 | jockey Sam Ewing | trainer Gavin Cromwell (14d 2/36) | headgear - | last run 184 days | form - | MARKET 5.1% | 09:00 median 15.00 | Matchbook 21.00
    comment: Unexposed with no recorded form to go on, Le Citadin returns after 184 days off and carries 150 lb. He is yet to win and has scope to improve, though there is little to judge him on at this stage.
    DATA: model 8.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 184-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Aimez Vous Brahms (hrs_62296318) | 3yo G | 150lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 2/36) | headgear - | last run 242 days | form 83- | MARKET 2.4% | 09:00 median 29.00 | Matchbook 50.00
    comment: Lightly raced and unexposed, Aimez Vous Brahms was third last time out, and an eighth two starts back, so he may have more to offer, though he returns after 242 days off and carries 150 lb.
    DATA: model 8.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 242-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rebel Ascendant (hrs_62677664) | 3yo G | 150lb | OR - | draw 0 | jockey Donagh Meyler | trainer Gavin Cromwell (14d 2/36) | headgear - | last run 105 days | form - | MARKET 2.2% | 09:00 median 29.00 | Matchbook 65.00
    comment: Rebel Ascendant is unexposed with no recorded form to go on, so he's open to improvement for now. He returns after 105 days off and carries 150 lb, a weight that adds a question to an otherwise blank profile.
    DATA: model 6.7% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 9 Apr Gowran Park Flat 9.6f Soft 1/8; 11 May Roscommon Flat 10.4f Good 4/5; 16 Aug Curragh Flat 10f Good 4/4
    DATA against: Returns from a 105-day break; First run over hurdles in our data
- Dreoilin (hrs_57008483) | 3yo F | 143lb | OR - | draw 0 | jockey Daniel King | trainer Denis Gerard Hogan (14d 1/15) | headgear t (1st time) | last run 162 days | form - | MARKET 1.0% | 09:00 median 81.00 | Matchbook 140.00
    comment: Dreoilin is lightly raced and unexposed, with no recorded form to go on, so she looks open to improvement. She returns after 162 days off and carries 143 lb.
    DATA: model 6.8% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 19 Apr Curragh Flat 8f Soft 2/13; 10 May Leopardstown Flat 12f Good 7/8; 20 Jun Down Royal Flat 10.4f Soft 8/10
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -5.3% vs that field (faded); Returns from a 162-day break; First run over hurdles in our data

## 1:00 Fairyhouse | race_id rac_32306052480 | BAR 1 Betting Porterstown Handicap Steeplechase (Listed)
Chase | Class 1 | 3m5f110y | going Yielding | Turf | 16 runners | rating band - | age 4yo+
DATA pace: Lone leader - Will Do is the only habitual front-runner and may be allowed an easy lead.
- Bossofthebrownies (hrs_34457045) | 7yo G | 155lb | OR 139 | draw 0 | jockey Josh Williamson(3) | trainer M F Morris (14d 0/4) | headgear t | last run 25 days | form 1332-2 | MARKET 15.8% | 09:00 median 4.50 | Matchbook 6.00 | CHECK (skip line 4.27)
    comment: Bossofthebrownies arrives in solid form, runner-up in his last two starts and third twice before that, but he has won only once in his last five, back at the start of that run.
    DATA: model 7.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 9 Jan Naas Chase 24.8f Soft 3/6; 25 Jan Naas Chase 24.6f Heavy 2/8; 4 Nov Wexford (IRE) Chase 23f Yielding 2/4 fig 138
    DATA for: Best recent form figure 138, 8 lb above field average; Good recent finishing positions
- Iceberg Theory (hrs_34457031) | 7yo G | 143lb | OR 127 | draw 0 | jockey Jordan Gainford | trainer Paul Nolan (14d 2/12) | headgear p | last run 42 days | form 115P-3 | MARKET 13.4% | 09:00 median 5.50 | Matchbook 6.80
    DATA: model 6.7% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 10 Mar Cheltenham Chase 29.9f Good To Soft 5/17; 2 May Punchestown Chase 24.5f Yielding PU/21; 18 Oct Limerick (IRE) Chase 24f Good To Yielding 3/11 fig 126
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 126, 4 lb below field average; Official rating 127, 8 lb below field average; Pulled up in 1 of its last 3 jumps runs
- Blaze The Way (hrs_38649765) | 8yo G | 153lb | OR 137 | draw 0 | jockey Danny Mullins | trainer Ms Margaret Mullins (14d 0/1) | headgear p | last run 24 days | form 57P-03 | MARKET 11.5% | 09:00 median 6.50 | Matchbook 8.00
    comment: Blaze The Way comes here on the back of a third last time out, a step up on a patchy run of form that includes a pulled up three starts back, and he has run on today's going before.
    DATA: model 3.8% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 18 Apr Ayr Chase 31.8f Heavy PU/16; 26 Sep Listowel Chase 22f Good 10/13; 5 Nov Clonmel (IRE) Chase 21f Good To Yielding 3/3 fig 137
    DATA for: Best recent form figure 137, 7 lb above field average
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Captain Cody (hrs_29622138) | 8yo G | 163lb | OR 147 | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 18/58) | headgear - | last run 211 days | form 7F5U6- | MARKET 11.3% | 09:00 median 6.50 | Matchbook 8.00
    comment: Captain Cody has been mixed in his recent runs, but he has run on today's going before and his yard is flying, with 18 winners from 58 in the last fortnight. A 211-day absence and 163 lb on his back are the main worries, and he is yet to score in his last five.
    DATA: model 7.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 21 Feb Fairyhouse Chase 26f Heavy 5/9; 11 Apr Aintree Chase 34.3f Good To Soft UR/34; 2 May Punchestown Chase 24.5f Yielding 6/21
    DATA for: Official rating 147, 12 lb above field average; Trainer 31% wins (18/58), last 14 days
    DATA against: Last-run finishing speed -4.1% vs that field (faded); Carries 11 lb more than average; Returns from a 211-day break; Race comments mention jumping mistakes in 3 of its last 4 runs; Fell or unseated in 2 of its last 4 jumps runs
- Quai De Bourbon (hrs_32735458) | 7yo G | 168lb | OR 152 | draw 0 | jockey Sean Cleary-Farrell(7) | trainer W. P. Mullins (14d 18/58) | headgear p | last run 232 days | form /PP3F- | MARKET 7.0% | 09:00 median 10.00 | Matchbook 14.00
    comment: Quai De Bourbon has run over today's trip and going, and a third two starts back is his best recent effort, while a yard landing 18 of 58 in the last fortnight adds weight. The main risk is a 232-day absence after a fall last time out, plus 168 lb.
    DATA: model 8.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 22 Jan Gowran Park Chase 25f Heavy PU/18; 2 Mar Leopardstown Chase 21.5f Soft To Heavy 3/16; 11 Apr Aintree Chase 34.3f Good To Soft F/34
    DATA for: Official rating 152, 17 lb above field average; Trainer 31% wins (18/58), last 14 days
    DATA against: Carries 16 lb more than average; Returns from a 232-day break; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs
- Built By Ballymore (hrs_29842484) | 8yo G | 140lb | OR 124 | draw 0 | jockey Daniel King | trainer Martin Brassil (14d 1/7) | headgear tb | last run 253 days | form 493UP- | MARKET 6.4% | 09:00 median 11.00 | Matchbook 15.50
    comment: Built By Ballymore is hard to fancy: he was pulled up last time out, unseated two starts back, and returns after 253 days off.
    DATA: model 4.7% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 15 Feb Punchestown Chase 27.3f Heavy 3/14; 8 Mar Naas Chase 24.8f Soft To Heavy UR/15; 21 Mar Navan Chase 23.7f Soft To Heavy PU/12
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 124, 11 lb below field average; Returns from a 253-day break; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Folly Master (hrs_35054817) | 8yo G | 149lb | OR 133 | draw 0 | jockey Donagh Meyler | trainer Tom Dreaper (14d 0/2) | headgear - | last run 35 days | form 5224-6 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 16.00
    comment: Folly Master is winless in his last five and was beaten into sixth last time out, so he's hard to fancy, though back-to-back seconds three and four starts back show he can go close.
    DATA: model 5.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 3 Feb Fairyhouse Hurdle 20.2f Soft To Heavy 2/10; 7 Mar Gowran Park Chase 16f Heavy 4/13; 25 Oct Galway (IRE) Chase 22.5f Soft To Heavy 6/9 fig 124
    DATA against: Best recent form figure 124, 6 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Better Days Ahead (hrs_28903721) | 8yo G | 168lb | OR 152 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 7/61) | headgear tp | last run 14 days | form /226-0 | MARKET 5.5% | 09:00 median 12.00 | Matchbook 18.50
    comment: Better Days Ahead was runner-up twice in his last four, a second three starts back and another four starts back, and he is back after just 14 days, with experience of today's trip and going.
    DATA: model 11.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 28 Feb Navan Chase 20.4f Heavy 2/4; 6 Apr Fairyhouse Chase 29.1f Yielding To Soft 6/30; 15 Nov Navan (IRE) Chase 24f Yielding 13/18
    DATA for: Official rating 152, 17 lb above field average
    DATA against: Carries 16 lb more than average
- Patter Merchant (hrs_38002468) | 7yo G | 144lb | OR 128 | draw 0 | jockey Danny Gilligan | trainer Gordon Elliott (14d 7/61) | headgear p | last run 14 days | form 30P7-U | MARKET 4.5% | 09:00 median 15.00 | Matchbook 22.00
    comment: Patter Merchant has been short on results lately, unseating last time out after a seventh two starts back, and he's yet to win in his last five.
    DATA: model 4.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 10 Mar Cheltenham Chase 25f Good To Soft PU/22; 6 Apr Fairyhouse Chase 24.5f Yielding To Soft 7/17; 15 Nov Navan (IRE) Chase 24f Yielding UR/18
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 128, 7 lb below field average; Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Will Do (hrs_29622166) | 9yo G | 142lb | OR 126 | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 7/61) | headgear b | last run 14 days | form PP-32P | MARKET 3.8% | 09:00 median 17.00 | Matchbook 29.00
    comment: Pulled up last time out and in three of his last five, though he was second two starts back and third three back, and he returns after 14 days having run over today's trip and going.
    DATA: model 7.0% | style Leader (led 29% of runs) | runs in data 7 | last 3: 24 Sep Listowel Chase 22f Good 3/11; 25 Oct Galway (IRE) Chase 22.5f Soft To Heavy 2/6 fig 118; 15 Nov Navan (IRE) Chase 24f Yielding PU/18
    DATA for: Carries 10 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 118, 12 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 126, 9 lb below field average; Pulled up in 3 of its last 5 jumps runs
- Kish Bank (hrs_38089359) | 7yo G | 143lb | OR 127 | draw 0 | jockey Kevin Healy(7) | trainer Gordon Elliott (14d 7/61) | headgear p | last run 14 days | form 1P20-0 | MARKET 3.6% | 09:00 median 19.00 | Matchbook 29.00
    comment: Kish Bank has been unplaced in his last two outings and pulled up four starts back, so he is hard to fancy, though a second three starts back and a win five starts back show some ability.
    DATA: model 4.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 21 Mar Navan Chase 23.7f Soft To Heavy 2/12; 1 May Punchestown Chase 20.2f Yielding 13/22; 15 Nov Navan (IRE) Chase 24f Yielding 11/18
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 127, 8 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Favori De Champdou (hrs_17474499) | 11yo G | 166lb | OR 150 | draw 0 | jockey Keith Donoghue | trainer Gordon Elliott (14d 7/61) | headgear b | last run 232 days | form F1126- | MARKET 3.3% | 09:00 median 17.00 | Matchbook 38.00
    comment: Favori De Champdou won twice in his last five, a winner three starts back and again four starts back, then a second two starts back, and he has run over today's trip and on this going. The main risk is a 232-day absence after a sixth last time out, with 166 lb to carry.
    DATA: model 12.2% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 24 Jan Cheltenham Chase 29.3f Soft 1/16; 11 Mar Cheltenham Chase 29.3f Good 2/14; 11 Apr Aintree Chase 34.3f Good To Soft 6/34
    DATA for: Official rating 150, 15 lb above field average; Last-run finishing speed +6.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 14 lb more than average; Returns from a 232-day break; Aged 11, older than most of this field
- Search For Glory (hrs_29829198) | 9yo G | 161lb | OR 145 | draw 0 | jockey James Smith(3) | trainer Gordon Elliott (14d 7/61) | headgear tb | last run 14 days | form 2PUP-9 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 36.00
    comment: Search For Glory has a solitary second five starts back to point to, but he has since managed a ninth last time out after a pulled up, an unseated and another pulled up.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 10 Mar Cheltenham Chase 25f Good To Soft UR/22; 6 Apr Fairyhouse Chase 29.1f Yielding To Soft PU/30; 15 Nov Navan (IRE) Chase 24f Yielding 9/18 fig 137
    DATA for: Best recent form figure 137, 7 lb above field average; Official rating 145, 10 lb above field average
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 9 lb more than average; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 2 of its last 4 jumps runs
- Born Braver (hrs_32682622) | 8yo G | 149lb | OR 133 | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 2/36) | headgear p | last run 28 days | form 010P-F | MARKET 2.6% | 09:00 median 23.00 | Matchbook 46.00
    comment: Born Braver is hard to fancy after a fall last time out and a pulled up two starts back, with his only win coming four starts back. He has run over today's trip and going and is back after 28 days, but 149 lb is a big ask.
    DATA: model 4.6% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 6 Apr Fairyhouse Chase 29.1f Yielding To Soft 10/30; 2 May Punchestown Chase 31.3f Yielding PU/19; 1 Nov Cork (IRE) Chase 28f Good To Yielding F/9
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Prends Garde A Toi (hrs_34361439) | 7yo G | 146lb | OR 130 | draw 0 | jockey Eoghan Finegan(5) | trainer Gordon Elliott (14d 7/61) | headgear p | last run 28 days | form F4PP-7 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 50.00
    comment: Prends Garde A Toi is winless in his last five, with a seventh last time out following two pulled-up runs, though he has run on today's going and returns after 28 days.
    DATA: model 3.5% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 12 Mar Cheltenham Chase 26.3f Good PU/23; 6 Apr Fairyhouse Chase 24.5f Yielding To Soft PU/17; 1 Nov Cork (IRE) Chase 28f Good To Yielding 7/9
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 130, 5 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 2 of its last 5 jumps runs
- Clonmeen (hrs_23165324) | 11yo G | 140lb | OR 112 | draw 0 | jockey Alix Balfe(7) | trainer William P Murphy (14d 1/2) | headgear b | last run 211 days | form 6941P- | MARKET 0.7% | 09:00 median 81.00 | Matchbook 250.00
    comment: Clonmeen was pulled up last time out and has been off for 211 days, which makes him hard to fancy, though he did win two starts back and has run on today's going before.
    DATA: model 3.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 21 Feb Fairyhouse Chase 23.8f Heavy 4/13; 6 Apr Fairyhouse Chase 24.5f Yielding To Soft 1/17; 2 May Punchestown Chase 24.5f Yielding PU/21
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 112, 23 lb below field average; Returns from a 211-day break; Pulled up in 1 of its last 3 jumps runs; Aged 11, older than most of this field

## 1:30 Fairyhouse | race_id rac_32306054417 | BAR 1 Betting Royal Bond Novice Hurdle (Grade 2)
Hurdle | Class 1 | 2m0f0y | going Yielding | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Lone leader - Skerry Hill is the only habitual front-runner and may be allowed an easy lead.
- Skerry Hill (hrs_49974267) | 5yo G | 158lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 7/61) | headgear - | last run 29 days | form 1/11-1 | MARKET 57.0% | 09:00 median 1.57 | Matchbook 1.68
    DATA: model 17.7% | style Leader (led 57% of runs) | runs in data 2 | last 3: 18 Apr Ayr NH Flat 16f Heavy 1/9; 31 Oct Down Royal (IRE) Hurdle 17f Good 1/12 fig 106
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Best recent form figure 106, 14 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Magnifico Conti (hrs_62068720) | 4yo G | 158lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 18/58) | headgear - | last run 279 days | form 1- | MARKET 25.5% | 09:00 median 3.25 | Matchbook 3.95
    DATA: model 8.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (18/58), last 14 days
    DATA against: Returns from a 279-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Switch From Diesel (hrs_36908144) | 7yo M | 151lb | OR 127 | draw 0 | jockey Conor Stone-Walsh | trainer Ross O'Sullivan (14d 1/20) | headgear - | last run 30 days | form 8-1122 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 21.00
    DATA: model 14.2% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 22 Jun Ballinrobe Flat 13f Yielding 3/8; 3 Oct Gowran Park Hurdle 16.3f Good To Yielding 2/6; 30 Oct Down Royal (IRE) Hurdle 17f Good To Yielding 2/7 fig 129
    DATA for: Best recent form figure 129, 9 lb above field average; Has won at this trip or further; Good recent finishing positions
- Huntin Boots (hrs_60343444) | 4yo G | 158lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 7/61) | headgear - | last run 1 days | form 25-R11 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 29.00
    DATA: model 12.5% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 25 Oct Wexford (IRE) Hurdle 20.5f Soft REF/11; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 1/12 fig 111; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 1/4 fig 137
    DATA for: Best recent form figure 137, 17 lb above field average; Has won at this trip or further
- Lirakali (hrs_59928638) | 5yo G | 158lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 5/37) | headgear - | last run 35 days | form 221 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 34.00
    DATA: model 14.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 May Clonmel NH Flat 16.7f Good To Yielding 2/10; 2 Oct Gowran Park Hurdle 16.4f Good 2/20; 25 Oct Wexford (IRE) Hurdle 17f Soft 1/13 fig 110
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 110, 10 lb below field average
- Bud Fox (hrs_49578123) | 5yo G | 158lb | OR 123 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 2/36) | headgear - | last run 26 days | form 7-5431 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 36.00
    DATA: model 19.1% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 3 Sep Kilbeggan Hurdle 16f Good To Yielding 4/14; 23 Sep Listowel Hurdle 16f Good 3/16; 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 1/15 fig 125
    DATA for: Best recent form figure 125, 5 lb above field average; Last-run finishing speed +5.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Mr Hollywood (hrs_34874210) | 6yo G | 158lb | OR 124 | draw 0 | jockey Brian Hayes | trainer W. P. Mullins (14d 18/58) | headgear - | last run 37 days | form 314 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 44.00
    DATA: model 13.9% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 29 Jul Galway Hurdle 22f Good 1/20; 22 Aug York Flat 13.9f Good To Soft 20/22; 23 Oct Cheltenham Hurdle 20f Good To Soft 4/7 fig 115
    DATA for: Trainer 31% wins (18/58), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 115, 5 lb below field average

## 2:00 Fairyhouse | race_id rac_32304266566 | BAR 1 Betting Drinmore Novice Steeplechase (Grade 1)
Chase | Class 1 | 2m4f55y | going Yielding | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Lone leader - Love Me Tender is the only habitual front-runner and may be allowed an easy lead.
- Love Me Tender (hrs_53148578) | 5yo G | 164lb | OR - | draw 0 | jockey Harry Cobden | trainer W. P. Mullins (14d 18/58) | headgear t | last run 28 days | form 45-411 | MARKET 39.8% | 09:00 median 2.25 | Matchbook 2.38
    DATA: model 11.9% | style Leader (led 43% of runs) | runs in data 8 | last 3: 23 Sep Listowel Hurdle 16f Good 1/16; 24 Sep Listowel Chase 22f Good 1/11; 1 Nov Cork (IRE) Chase 20f Good To Yielding 1/6 fig 141
    DATA for: Best recent form figure 141, 16 lb above field average; Trainer 31% wins (18/58), last 14 days; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Ballyfad (hrs_52236751) | 5yo G | 164lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 7/61) | headgear - | last run 19 days | form 1203-2 | MARKET 21.7% | 09:00 median 4.00 | Matchbook 4.50
    DATA: model 8.1% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 11 Mar Cheltenham Hurdle 21f Good 10/21; 11 Apr Aintree Hurdle 20f Good To Soft 3/12; 10 Nov Fairyhouse (IRE) Chase 20f Good To Yielding 2/9 fig 131
    DATA for: Best recent form figure 131, 6 lb above field average; Good recent finishing positions
- Matin Midi Et Soir (hrs_51434481) | 4yo G | 155lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 5/37) | headgear t | last run 30 days | form /218-1 | MARKET 14.4% | 09:00 median 5.50 | Matchbook 7.20
    DATA: model 8.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 2 May Punchestown Hurdle 16f Yielding 8/12; 30 Oct Down Royal (IRE) Chase 20f Good 1/7 fig 123
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- King Alexander (hrs_29622481) | 8yo G | 164lb | OR 148 | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 18/58) | headgear - | last run 67 days | form 146-16 | MARKET 10.4% | 09:00 median 8.50 | Matchbook 9.20
    DATA: model 10.2% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 29 Apr Punchestown Chase 20.4f Yielding 6/14; 29 Jul Galway Chase 22.5f Good 1/22; 23 Sep Listowel Chase 23.8f Good 6/18
    DATA for: Trainer 31% wins (18/58), last 14 days; Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Come Walk With Me (hrs_40493831) | 7yo G | 164lb | OR 146 | draw 0 | jockey Keith Donoghue | trainer Edward Cawley (14d 0/1) | headgear - | last run 213 days | form 54211- | MARKET 8.0% | 09:00 median 10.00 | Matchbook 13.50
    DATA: model 21.9% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 3 Mar Leopardstown Chase 17f Yielding 2/6; 5 Apr Fairyhouse Chase 16.6f Yielding To Soft 1/12; 30 Apr Punchestown Chase 16.3f Yielding 1/20
    DATA for: Last-run finishing speed +7.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 213-day break
- Shadow Paddy (hrs_412693036) | 6yo G | 164lb | OR 142 | draw 0 | jockey G B Noonan | trainer Eoin Christopher McCarthy (14d 0/7) | headgear t | last run 57 days | form P-1114 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 13.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 17 Jul Killarney Chase 17f Good 1/7; 30 Jul Galway Chase 18.2f Yielding To Soft 1/7; 3 Oct Gowran Park Chase 20f Good To Yielding 4/5
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Bowensonfire (hrs_40553436) | 6yo G | 164lb | OR 137 | draw 0 | jockey Danny Gilligan | trainer Gordon Elliott (14d 7/61) | headgear h | last run 37 days | form -42331 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 17.5% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 22 Aug Killarney Chase 17f Good 3/5; 3 Oct Gowran Park Chase 20f Good To Yielding 3/5; 23 Oct Cheltenham Chase 16f Good To Soft 1/5 fig 122
    DATA for: Good recent finishing positions
    DATA against: Official rating 137, 6 lb below field average
- Kazansky (hrs_39996509) | 6yo G | 164lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 7/61) | headgear - | last run 14 days | form 12P7-3 | MARKET 1.1% | 09:00 median 81.00 | Matchbook 110.00
    DATA: model 2.1% | style Held up (led 4% of runs) | runs in data 4 | last 3: 13 Mar Cheltenham Hurdle 24f Good To Soft PU/22; 29 Apr Punchestown Hurdle 23.9f Yielding 7/14; 15 Nov Navan (IRE) Chase 20.5f Yielding 3/8 fig 121
    DATA against: Best recent form figure 121, 4 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Pat's Legacy (hrs_58745813) | 6yo G | 164lb | OR - | draw 0 | jockey P J O'Hanlon | trainer Ian Patrick Donoghue (14d 0/6) | headgear - | last run 35 days | form 2410-1 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 300.00
    DATA: model 5.8% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 17 Mar Down Royal Hurdle 20.4f Good To Yielding 1/19; 28 Apr Punchestown Hurdle 19.4f Yielding 19/24; 25 Oct Wexford (IRE) Chase 19.5f Soft 1/13 fig 113
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 113, 12 lb below field average

## 2:30 Fairyhouse | race_id rac_32304268503 | BAR 1 Betting Hatton's Grace Hurdle (Grade 1)
Hurdle | Class 1 | 2m4f0y | going Yielding | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Lone leader - Maxxum is the only habitual front-runner and may be allowed an easy lead.
- Teahupoo (hrs_22829380) | 9yo G | 164lb | OR 161 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 7/61) | headgear - | last run 213 days | form /1163- | MARKET 34.6% | 09:00 median 2.63 | Matchbook 2.84
    comment: Teahupoo counts two wins in his last four starts, a winner three and four starts back, and he was third last time out, so the form stacks up.
    DATA: model 28.0% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 12 Mar Cheltenham Hurdle 24f Good 6/10; 30 Apr Punchestown Hurdle 23.5f Yielding 3/8
    DATA for: Official rating 161, 8 lb above field average; Last-run finishing speed +3.9% vs that field (finished strongly)
    DATA against: Returns from a 213-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Wodhooh (hrs_32567745) | 6yo M | 157lb | OR 154 | draw 0 | jockey Danny Gilligan | trainer Gordon Elliott (14d 7/61) | headgear - | last run 211 days | form /1113- | MARKET 30.5% | 09:00 median 3.00 | Matchbook 3.20
    comment: Wodhooh won three on the spin before a third last time out, and she has run over today's trip and going, but 211 days off is a long absence and 157 lb on an official 154 is a hefty burden.
    DATA: model 26.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 12 Mar Cheltenham Hurdle 20.3f Good 1/7; 2 May Punchestown Hurdle 20.5f Yielding 3/4
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 211-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Jimmy Du Seuil (hrs_35337561) | 7yo G | 164lb | OR 156 | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 18/58) | headgear - | last run 213 days | form 14F32- | MARKET 27.6% | 09:00 median 3.25 | Matchbook 3.60
    comment: The main risk is a 213-day absence, though he carries 164 lb off a mark of 156.
    DATA: model 16.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Feb Leopardstown Chase 21.5f Heavy F/4; 5 Apr Fairyhouse Chase 20f Yielding To Soft 3/8; 30 Apr Punchestown Hurdle 23.5f Yielding 2/8
    DATA for: Trainer 31% wins (18/58), last 14 days; Last-run finishing speed +6.4% vs that field (finished strongly)
    DATA against: Returns from a 213-day break; Race comments mention jumping mistakes in 2 of its last 3 runs; Fell or unseated in 1 of its last 3 jumps runs
- Casheldale Lad (hrs_37110731) | 6yo G | 164lb | OR 150 | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 7/61) | headgear h | last run 15 days | form 1F3-93 | MARKET 6.2% | 09:00 median 15.00 | Matchbook 16.00
    comment: Casheldale Lad looks a strong threat, a third last time out only 15 days ago, with a third three starts back and a win five starts back, and he has run over today's trip and going. The main risk is a hefty 164 lb, with a ninth two starts back also in the book.
    DATA: model 16.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 30 Jul Galway Hurdle 16.1f Yielding To Soft 9/20; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 3/7 fig 135
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Maxxum (hrs_28295113) | 9yo G | 164lb | OR 145 | draw 0 | jockey Jordan Gainford | trainer Gordon Elliott (14d 7/61) | headgear - | last run 123 days | form 31-400 | MARKET 1.1% | 09:00 median 81.00 | Matchbook 100.00
    comment: Maxxum has a win four starts back and a fourth three starts back, and he has run over today's trip and going before, while carrying 164 lb off an official mark of 145 keeps him in the picture. The risk is a 123-day absence after two unplaced runs.
    DATA: model 12.7% | style Leader (led 29% of runs) | runs in data 6 | last 3: 11 May Killarney Chase 20.5f Good To Yielding 4/8; 25 May Ballinrobe Chase 23.4f Good 10/16; 29 Jul Galway Chase 22.5f Good 16/22
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Official rating 145, 8 lb below field average; Last-run finishing speed -3.5% vs that field (faded); Returns from a 123-day break

## 3:07 Fairyhouse | race_id rac_32305316420 | BAR 1 Casino Handicap Hurdle (Listed)
Hurdle | Class 1 | 2m0f0y | going Yielding | Turf | 15 runners | rating band - | age 4yo+
DATA pace: Lone leader - Firebrand is the only habitual front-runner and may be allowed an easy lead.
- Lazare de Star (hrs_50666840) | 5yo G | 156lb | OR 132 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 7/61) | headgear h | last run 238 days | form 21228- | MARKET 14.0% | 09:00 median 6.00 | Matchbook 6.20 | CHECK (skip line 5.70)
    comment: Lazare de Star has three seconds and a win in his last five, but he was eighth last time out and returns after 238 days off, which raises fitness doubts.
    DATA: model 7.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 17 Jan Navan Hurdle 16f Soft To Heavy 2/8; 15 Feb Punchestown Hurdle 15.8f Heavy 2/4; 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 8/11
    DATA for: Good recent finishing positions
    DATA against: Returns from a 238-day break
- Ben Hur (hrs_43228066) | 4yo G | 151lb | OR 127 | draw 0 | jockey Sam Ewing | trainer Noel Meade (14d 2/14) | headgear - | last run 29 days | form 215-2U | MARKET 13.5% | 09:00 median 5.00 | Matchbook 7.80
    comment: Ben Hur was unseated last time out but was second two starts back and won four runs ago, and he has run over today's trip and going before.
    DATA: model 11.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 20 Aug Leopardstown Flat 13f Good To Yielding 1/11; 24 Sep Listowel Hurdle 16f Good 2/13; 31 Oct Down Royal (IRE) Hurdle 17f Good UR/12
    DATA against: Fell or unseated in 1 of its last 2 jumps runs
- Lieber Nicc (hrs_34788803) | 7yo G | 153lb | OR 129 | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 5/37) | headgear - | last run 29 days | form 53/1-3 | MARKET 9.3% | 09:00 median 8.50 | Matchbook 9.80
    comment: Lieber Nicc arrives in solid recent form, third last time out and a winner two starts back, and he has run over today's trip and going before.
    DATA: model 8.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 31 Oct Down Royal (IRE) Hurdle 17f Good 3/12 fig 128
    DATA for: Best recent form figure 128, 4 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Venusienne (hrs_37276260) | 6yo M | 157lb | OR 133 | draw 0 | jockey Harry Cobden | trainer W. P. Mullins (14d 18/58) | headgear h | last run 65 days | form /1-318 | MARKET 9.1% | 09:00 median 9.00 | Matchbook 9.60
    comment: Venusienne won two starts back and four starts back, but she was eighth last time out and returns after 65 days off, which leaves a question over fitness. She has run over today's trip and going, and the yard is in form, though 157 lb is a hefty burden.
    DATA: model 8.6% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 15 Jun Kilbeggan Hurdle 18.9f Good 3/8; 29 Jul Galway Hurdle 16.5f Good 1/20; 25 Sep Listowel Hurdle 16f Good To Yielding 8/15
    DATA for: Official rating 133, 5 lb above field average; Trainer 31% wins (18/58), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Sea Eagle (hrs_31741031) | 6yo G | 145lb | OR 121 | draw 0 | jockey Thomas O'Connor(7) | trainer G. O'Leary (14d 0/6) | headgear - | last run 20 days | form 6U-241 | MARKET 8.8% | 09:00 median 8.00 | Matchbook 11.50
    comment: Sea Eagle won last time out and has a fourth and a second in the two runs before that, with fresh enough legs after 20 days and experience of today's trip and going.
    DATA: model 8.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 28 Sep Down Royal Flat 12.9f Good To Yielding 2/14; 15 Oct Perth Hurdle 16f Soft 4/9 fig 109; 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 1/9 fig 121
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 121, 7 lb below field average; Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Balko d'Ange (hrs_39959192) | 6yo G | 158lb | OR 134 | draw 0 | jockey Brian Hayes | trainer Philip Fenton (14d 1/3) | headgear - | last run 21 days | form 6F0-22 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 12.50
    comment: Balko d'Ange arrives in fine heart, a second last time out and another second two starts back, and he has run over today's trip and going before after a fresh 21-day break. Yet to win in his last five, he carries 158 lb, which is the one concern.
    DATA: model 8.3% | style Held up (led 5% of runs) | runs in data 6 | last 3: 28 Apr Punchestown Hurdle 16.6f Yielding 14/21; 26 Oct Galway (IRE) Hurdle 22f Heavy 2/12 fig 131; 8 Nov Naas (IRE) Hurdle 20f Good To Yielding 2/20 fig 134
    DATA for: Best recent form figure 134, 10 lb above field average; Official rating 134, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Starting Fifteen (hrs_50875216) | 5yo G | 159lb | OR 135 | draw 0 | jockey Sean Flanagan | trainer E McNamara (14d 0/9) | headgear - | last run 28 days | form 175-04 | MARKET 6.6% | 09:00 median 12.00 | Matchbook 14.00
    comment: Starting Fifteen showed he still has ability when fourth last time out after 28 days off, and he has run over today's trip and going before.
    DATA: model 11.8% | style Held up (led 5% of runs) | runs in data 6 | last 3: 25 Sep Listowel Hurdle 16f Good To Yielding 4/15; 15 Oct Curragh (IRE) Flat 12f Yielding To Soft 6/12 fig 59; 1 Nov Curragh (IRE) Flat 12f Yielding 3/19 fig 78
    DATA for: Official rating 135, 7 lb above field average; Last-run finishing speed +8.2% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Carries 7 lb more than average
- Arch Empire (hrs_39431672) | 6yo G | 145lb | OR 121 | draw 0 | jockey Danny Gilligan | trainer Gordon Elliott (14d 7/61) | headgear - | last run 15 days | form -68992 | MARKET 6.5% | 09:00 median 12.00 | Matchbook 14.00
    comment: Arch Empire is winless in his last five and finished 9th, 9th and 8th in three of the four runs before a second last time out, which makes him hard to fancy.
    DATA: model 4.0% | style Held up (led 4% of runs) | runs in data 7 | last 3: 28 Jul Galway Chase 18.2f Good 9/10; 31 Oct Down Royal (IRE) Hurdle 17f Good 9/12 fig 110; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 2/15 fig 122
    DATA for: Last-run finishing speed +4.5% vs that field (finished strongly); Carries 7 lb less than average
    DATA against: Official rating 121, 7 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Ballysax Hank (hrs_37276022) | 7yo G | 150lb | OR 126 | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 2/36) | headgear - | last run 213 days | form 28660- | MARKET 6.1% | 09:00 median 13.00 | Matchbook 15.50
    comment: Ballysax Hank has been quiet lately, with a sixth two starts back and another sixth three starts back, but he is yet to win in that spell and was second five starts back.
    DATA: model 6.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 2 Feb Leopardstown Chase 17f Heavy 6/14; 11 Mar Cheltenham Chase 15.9f Good 6/20; 30 Apr Punchestown Chase 16.3f Yielding 11/20
    DATA against: Poor recent finishing positions; Returns from a 213-day break; First run over hurdles in our data
- Slurricane (hrs_35729645) | 5yo G | 144lb | OR 120 | draw 0 | jockey Shane O'Callaghan(3) | trainer Ross O'Sullivan (14d 1/20) | headgear p | last run 66 days | form 09-073 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 22.00
    comment: Slurricane ran a creditable third last time out, and he has run over today's trip and going before, but he is winless in his last five and returns after 66 days off.
    DATA: model 2.6% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 1 Aug Galway Hurdle 16.8f Good To Yielding 14/20; 24 Aug Ballinrobe Chase 23.3f Good 7/7; 24 Sep Listowel Hurdle 20f Good 3/15
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 120, 8 lb below field average
- Helvic Dream (hrs_19052565) | 9yo G | 166lb | OR 142 | draw 0 | jockey Conor Smithers(7) | trainer Noel Meade (14d 2/14) | headgear t | last run 49 days | form 200-61 | MARKET 4.0% | 09:00 median 17.00 | Matchbook 26.00
    DATA: model 7.1% | style Held up (led 3% of runs) | runs in data 7 | last 3: 12 Sep Leopardstown Flat 13f Good 15/21; 25 Sep Listowel Hurdle 16f Good To Yielding 1/15; 11 Oct Naas Flat 16f Soft 14/17
    DATA for: Official rating 142, 14 lb above field average; Has won at this trip or further
    DATA against: Carries 14 lb more than average; Aged 9, older than most of this field
- Stuntman Steve (hrs_34746628) | 7yo G | 151lb | OR 127 | draw 0 | jockey Alix Balfe(7) | trainer Gavin Cromwell (14d 2/36) | headgear b | last run 29 days | form PU5361 | MARKET 3.3% | 09:00 median 15.00 | Matchbook 55.00
    comment: Last-time winner who has run over today's trip and going, and 29 days off is no concern, but he was only sixth two starts back, has unseated and pulled up in recent runs, and 151 lb off a mark of 127 is a big ask.
    DATA: model 3.4% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 31 Aug Downpatrick Chase 17.8f Good 3/6; 30 Sep Sligo Chase 17.7f Good 6/7; 31 Oct Down Royal (IRE) Hurdle 17f Good 1/12 fig 123
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Wholelotofbusiness (hrs_38433311) | 7yo G | 146lb | OR 122 | draw 0 | jockey G B Noonan | trainer Eoin Christopher McCarthy (14d 0/7) | headgear t | last run 65 days | form 0-3883 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 32.00
    comment: On the plus side, he was third last time out, and he has run over today's trip and going before.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 1 Jun Listowel Hurdle 16f Yielding 8/8; 1 Aug Galway Hurdle 16.8f Good To Yielding 8/20; 25 Sep Listowel Hurdle 16f Good To Yielding 3/15
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Carries 6 lb less than average
    DATA against: Official rating 122, 6 lb below field average
- Firebrand (hrs_37836554) | 6yo G | 140lb | OR 115 | draw 0 | jockey Daniel King | trainer John Patrick Ryan (14d 0/9) | headgear b | last run 22 days | form 254123 | MARKET 2.7% | 09:00 median 23.00 | Matchbook 46.00
    comment: Firebrand arrives in decent nick, third last time out, a second two starts back and a winner three starts back, and he has run over today's trip and going.
    DATA: model 6.5% | style Leader (led 63% of runs) | runs in data 6 | last 3: 7 Sep Galway Hurdle 16.7f Yielding 1/20; 4 Oct Killarney Hurdle 17f Good To Yielding 2/7; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 3/8 fig 115
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 115, 9 lb below field average; Official rating 115, 13 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Jabbar (hrs_26740651) | 7yo G | 153lb | OR 129 | draw 0 | jockey Alan O'Sullivan(5) | trainer G. O'Leary (14d 0/6) | headgear - | last run 45 days | form 34-22U | MARKET 1.5% | 09:00 median 51.00 | Matchbook 70.00
    comment: Jabbar was runner-up twice in the two runs before unseating last time out, so he's consistent when he stays aboard, though he's yet to win in recent starts and returns after 45 days.
    DATA: model 2.1% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 16 Sep Clonmel Flat 16.8f Yielding 7/11; 11 Oct Naas Flat 16f Soft 16/17; 15 Oct Perth Chase 16f Soft UR/4
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs

## 3:41 Fairyhouse | race_id rac_32306056354 | BAR 1 Casino (Pro/Am) Flat Race
NH Flat |  | 2m0f0y | going Yielding | Turf | 19 runners | rating band - | age 4yo
DATA pace: Unclear - Running styles known for only 5 of 19 runners.
- Monzon Sport (hrs_17396247799) | 4yo G | 164lb | OR - | draw 0 | jockey Mr P. W. Mullins | trainer W. P. Mullins (14d 18/58) | headgear - | last run 273 days | form 1- | MARKET 33.7% | 09:00 median 2.25 | Matchbook 2.64
    comment: Unexposed gelding who won his latest outing, though he returns after 273 days off and carries 164 lb, so fitness is the question. The trainer's yard is flying at 18 from 58 in the last fortnight, and there should be more to come.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (18/58), last 14 days
    DATA against: Returns from a 273-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Monster Truck (hrs_17396227982) | 4yo G | 164lb | OR - | draw 0 | jockey Mr H C Swan | trainer Gordon Elliott (14d 7/61) | headgear - | last run 266 days | form 1- | MARKET 18.7% | 09:00 median 4.00 | Matchbook 4.90
    comment: Unexposed gelding who won last time out, his only recent start, and he returns after 266 days off; he carries 164 lb, and with so little form on his card there looks to be scope for improvement.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 266-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Whatareuthinkin (hrs_17396251971) | 4yo G | 164lb | OR - | draw 0 | jockey Mr D G Lavery | trainer Gavin Cromwell (14d 2/36) | headgear - | last run - days | form - | MARKET 10.0% | 09:00 median 8.00 | Matchbook 8.80
    comment: Whatareuthinkin is an unraced gelding with no form to assess, so he is totally unexposed and open to improvement. He carries 164 lb on debut, and what he shows first time out will be the guide.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Dream Time Baby (hrs_17396246756) | 4yo G | 164lb | OR - | draw 0 | jockey Mr B T Stone(7) | trainer Emmet Mullins (14d 3/10) | headgear - | last run - days | form - | MARKET 6.1% | 09:00 median 13.00 | Matchbook 14.50
    comment: Dream Time Baby is unexposed, with no recorded form to go on, so this debut is all about potential and he could well improve for the experience. He shoulders 164 lb, a hefty burden for a newcomer.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 30% wins (3/10), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Tiger Island (hrs_17393738341) | 4yo G | 164lb | OR - | draw 0 | jockey Mr J L Gleeson | trainer Paul Nolan (14d 2/12) | headgear - | last run 43 days | form 2-4 | MARKET 5.9% | 09:00 median 11.00 | Matchbook 17.50
    DATA: model 8.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 17 Oct Limerick (IRE) Hurdle 17f Yielding 4/16 fig 106
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Blue Rebel (hrs_17395851459) | 4yo G | 164lb | OR - | draw 0 | jockey Mr J Dunne(7) | trainer Gordon Elliott (14d 7/61) | headgear - | last run 274 days | form 1- | MARKET 5.5% | 09:00 median 13.00 | Matchbook 18.00
    comment: Unexposed gelding who won his only recent start, though that came 274 days ago, so fitness is the question. Carrying 164 lb, he is lightly raced and open to improvement on what that single win shows.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 274-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Islria (hrs_64135232) | 4yo G | 164lb | OR - | draw 0 | jockey Mr Finn Tegetmeier(7) | trainer Noel Meade (14d 2/14) | headgear - | last run - days | form - | MARKET 5.3% | 09:00 median 15.00 | Matchbook 17.50
    comment: Islria is unraced, so he arrives with no recorded form and plenty to prove, and that makes him an unexposed type who could easily improve.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Ballyadam Star (hrs_63776293) | 4yo G | 164lb | OR - | draw 0 | jockey Mr D Allen(7) | trainer Terence O'Brien (14d 0/4) | headgear - | last run 34 days | form 5-5 | MARKET 2.5% | 09:00 median 23.00 | Matchbook 50.00
    comment: Ballyadam Star has finished fifth last time out, and a fifth two starts back, and he has run over today's trip and on this going before, while carrying 164 lb is a stiff ask and the main risk.
    DATA: model 10.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 28 Apr Punchestown NH Flat 16.6f Yielding 5/18; 26 Oct Galway (IRE) NH Flat 16.5f Heavy 5/7 fig 86
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Anationonceagain (hrs_58596517) | 4yo F | 157lb | OR - | draw 0 | jockey Mr Finn Buckley(7) | trainer Gordon Elliott (14d 7/61) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 29.00 | Matchbook 60.00
    comment: Anationonceagain is unexposed, with no recorded form to go on, so this debut leaves plenty of room for improvement. She carries 157 lb, and with nothing to judge her on yet, she's one to learn about.
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Gain Line (hrs_61012728) | 4yo G | 164lb | OR - | draw 0 | jockey Miss A B O'Connor | trainer Padraig Roche (14d 0/5) | headgear - | last run 308 days | form 6- | MARKET 1.8% | 09:00 median 34.00 | Matchbook 70.00
    comment: Gain Line is hard to fancy after a sixth last time out and 308 days off the track, so fitness is a real question, and he is yet to win in his recent form.
    DATA: model 2.6% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Jan Naas Hurdle 15.9f Heavy 6/12
    DATA against: Returns from a 308-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Ace Receiver (hrs_17395467635) | 4yo G | 164lb | OR - | draw 0 | jockey Mr L P Shanahan(7) | trainer Ross O'Sullivan (14d 1/20) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 34.00 | Matchbook 95.00
    comment: Ace Receiver is an unraced gelding, so he's totally unexposed and open to improvement, though he carries 164 lb on debut and his yard is quiet, with one winner from 20 in the last fortnight.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- The President (hrs_65225041) | 4yo F | 157lb | OR - | draw 0 | jockey Mr H Cheref(7) | trainer Gordon Elliott (14d 7/61) | headgear - | last run 150 days | form 36 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 140.00
    comment: The President showed enough with a third two starts back to suggest she can make an impact, and she has run over today's trip, though she's yet to win in her last two outings.
    DATA: model 6.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 30 May Listowel NH Flat 16.5f Yielding 3/9; 2 Jul Limerick NH Flat 16.5f Good 6/8
    DATA against: Returns from a 150-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Commander Bob (hrs_17396245713) | 4yo G | 164lb | OR - | draw 0 | jockey Mr J P O'Rourke(7) | trainer Adrian Murray (14d 0/2) | headgear h (1st time) | last run - days | form - | MARKET 1.0% | 09:00 median 51.00 | Matchbook 190.00
    comment: Commander Bob is an unexposed debutant with no recorded form to go on, so he's open to any amount of improvement.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- The Other Man (hrs_17395897351) | 4yo G | 164lb | OR - | draw 0 | jockey Conor Smithers(7) | trainer Paul Traynor (14d 0/0) | headgear - | last run - days | form - | MARKET 0.9% | 09:00 median 51.00 | Matchbook 230.00
    comment: The Other Man is unexposed and yet to show his hand on the racecard, with no recorded form to go on, so any improvement is a matter of potential. He carries 164 lb on what looks a debut.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Scarlet Weasel (hrs_17396249885) | 4yo G | 164lb | OR - | draw 0 | jockey Mr Oran McGill(5) | trainer Aidan Anthony Howard (14d 0/3) | headgear h (1st time) | last run - days | form - | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    comment: Scarlet Weasel is unexposed with no recorded form to go on, so he arrives a blank canvas and open to improvement. He carries 164 lb, and there is little to judge beyond that until he shows what he can do.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- The Aussie Warbler (hrs_17393386850) | 4yo G | 164lb | OR - | draw 0 | jockey Mr D O'Sullivan(7) | trainer Tom Dreaper (14d 0/2) | headgear - | last run 54 days | form 5 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 240.00
    comment: The main risk is the 164 lb on his back, and he is yet to win in his recent form.
    DATA: model 2.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 6 Oct Galway NH Flat 16.6f Yielding To Soft 5/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Bob Ned (hrs_17396225896) | 4yo G | 164lb | OR - | draw 0 | jockey Anna McGuinness(7) | trainer Paul Traynor (14d 0/0) | headgear - | last run - days | form - | MARKET 0.7% | 09:00 median 81.00 | Matchbook 240.00
    comment: Bob Ned is an unexposed debutant with no recorded form to go on, so any improvement is a matter of opinion rather than evidence. He carries 164 lb, and his first outing should reveal plenty about what he can do.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Malpaso (hrs_17391929779) | 4yo G | 164lb | OR - | draw 0 | jockey Alix Balfe(7) | trainer Dermot A McLoughlin (14d 0/6) | headgear - | last run 29 days | form 0 | MARKET 0.6% | 09:00 median 81.00 | Matchbook 370.00
    comment: Malpaso is unexposed with just one recent run, an unplaced effort last time out 29 days ago, so he remains open to improvement. He's yet to win in that short spell and shoulders 164 lb.
    DATA: model 6.8% | style Unknown | runs in data 1 | last 3: 31 Oct Down Royal (IRE) NH Flat 17f Good 13/14
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Its My Party (hrs_17395147434) | 4yo G | 164lb | OR - | draw 0 | jockey Mr B Mulligan(7) | trainer Paul Mulligan (14d 0/0) | headgear - | last run - days | form - | MARKET 0.5% | 09:00 median 101.00 | Matchbook 300.00
    comment: Its My Party is unexposed with no recorded form, so this is a debut or near-debut, and he looks open to improvement.
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
