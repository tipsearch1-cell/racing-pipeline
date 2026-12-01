# Card review packet: Clonmel, 2026-12-01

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
{"meeting": "clonmel", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:50 Clonmel | race_id rac_32306188070 | Adare Manor Opportunity Maiden Hurdle
Hurdle |  | 2m102y | going Yielding To Soft | Turf | 14 runners | rating band - | age 4yo+
DATA pace: Lone leader - Nells Princess is the only habitual front-runner and may be allowed an easy lead.
- The Stags (hrs_17394710417) | 5yo G | 166lb | OR - | draw 0 | jockey Kevin Healy | trainer Gordon Elliott (14d 9/77) | headgear - | last run 17 days | form PP-465 | MARKET 26.5% | 09:00 median 3.00 | Matchbook 3.50 | CHECK (skip line 2.85)
    DATA: model 11.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 30 Oct Down Royal (IRE) Hurdle 22.5f Yielding 6/9 fig 94; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 5/22
    DATA for: Best recent form figure 94, 5 lb above field average; Last-run finishing speed +6.3% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Nells Princess (hrs_52495618) | 6yo M | 159lb | OR - | draw 0 | jockey Jordan Canavan | trainer Declan Queally (14d 0/4) | headgear - | last run 185 days | form 150-6P | MARKET 17.2% | 09:00 median 4.50 | Matchbook 5.50
    DATA: model 15.9% | style Leader (led 29% of runs) | runs in data 3 | last 3: 31 Mar Limerick NH Flat 19f Soft 10/11; 11 May Killarney Hurdle 22.5f Good To Yielding 6/16; 30 May Tramore Hurdle 21.8f Good To Yielding PU/13
    DATA for: Pace: may get an uncontested lead
    DATA against: Poor recent finishing positions; Returns from a 185-day break; Pulled up in 1 of its last 2 jumps runs
- Tribal Thunder (hrs_17389781199) | 5yo G | 166lb | OR - | draw 0 | jockey Harry Sexton | trainer Brian Hassett (14d 0/2) | headgear - | last run 72 days | form 63-950 | MARKET 12.5% | 09:00 median 6.75 | Matchbook 7.00
    DATA: model 9.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 7 Sep Galway Hurdle 16.7f Yielding 5/20; 20 Sep Listowel Hurdle 22f Good 12/16
    DATA against: Last-run finishing speed -5.6% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Elite Ocean (hrs_52055619) | 5yo M | 159lb | OR - | draw 0 | jockey Thomas O'Connor | trainer Thomas Cooper (14d 0/0) | headgear - | last run 37 days | form 3/40-5 | MARKET 12.3% | 09:00 median 5.50 | Matchbook 8.60
    DATA: model 4.4% | style Unknown | runs in data 1 | last 3: 25 Oct Galway (IRE) Hurdle 16f Soft 5/8 fig 99
    DATA for: Best recent form figure 99, 10 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Felix Unger (hrs_60343430) | 4yo G | 166lb | OR - | draw 0 | jockey Cian Cullinan | trainer P G Fahey (14d 0/0) | headgear h (1st time) | last run 274 days | form 85- | MARKET 11.4% | 09:00 median 7.45 | Matchbook 7.80
    DATA: model 11.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 9 Jan Naas NH Flat 16f Soft 8/9; 2 Mar Leopardstown NH Flat 16f Soft To Heavy 5/8
    DATA for: First-time headgear
    DATA against: Returns from a 274-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Attaho (hrs_39699051) | 6yo G | 166lb | OR - | draw 0 | jockey Conor Smithers | trainer Martin Brassil (14d 0/7) | headgear ht | last run 400 days | form 389/P- | MARKET 8.9% | 09:00 median 9.00 | Matchbook 10.50
    DATA: model 5.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 400-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Marine Tycoon (hrs_17393551644) | 5yo G | 166lb | OR - | draw 0 | jockey Alix Balfe | trainer A. J. Martin (14d 0/5) | headgear - | last run 23 days | form U75 | MARKET 2.9% | 09:00 median 21.00 | Matchbook 44.00
    DATA: model 5.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 9 Oct Downpatrick Hurdle 17.3f Good UR/9; 14 Oct Punchestown (IRE) Hurdle 16.5f Good 7/15; 8 Nov Naas (IRE) Hurdle 19f Good To Yielding 5/10
    DATA against: Fell or unseated in 1 of its last 3 jumps runs
- Castle Garden (hrs_17391353000) | 4yo F | 159lb | OR - | draw 0 | jockey Benjamin P Kennedy | trainer Brian Hassett (14d 0/2) | headgear - | last run 14 days | form 39B5 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 50.00
    DATA: model 4.1% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 24 Aug Ballinrobe Hurdle 22.3f Good 9/12; 25 Oct Galway (IRE) Hurdle 21.5f Soft BD/12; 17 Nov Limerick (IRE) Hurdle 18.5f Heavy 5/14 fig 86
    DATA against: Fell or unseated in 1 of its last 3 jumps runs
- Shakita (hrs_46077948) | 4yo F | 159lb | OR 80 | draw 0 | jockey Sean Cleary-Farrell | trainer Thomas Mullins (14d 1/6) | headgear - | last run 19 days | form 00-C90 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 60.00
    DATA: model 8.7% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 7 Jul Tramore Flat 12f Good 7/12; 8 Aug Wexford Hurdle 16.9f Good 9/11; 12 Nov Thurles (IRE) Hurdle 16f Good 12/17 fig 76
    DATA against: Best recent form figure 76, 13 lb below field average; Poor recent finishing positions
- Gerrymadiddler (hrs_17392904984) | 6yo G | 166lb | OR - | draw 0 | jockey Paddy Cody | trainer Liam P Cusack (14d 0/2) | headgear h | last run 14 days | form P-FP | MARKET 1.0% | 09:00 median 81.00 | Matchbook 120.00
    DATA: model 3.5% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 2 Oct Gowran Park Hurdle 16.4f Good F/20; 17 Nov Limerick (IRE) Hurdle 16f Heavy PU/12
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs; Pulled up in 1 of its last 2 jumps runs
- Checkpoint Georgie (hrs_62202182) | 4yo G | 166lb | OR - | draw 0 | jockey John Aherne(2) | trainer A M O'Grady (14d 0/0) | headgear - | last run 14 days | form 00-P | MARKET 1.0% | 09:00 median 51.00 | Matchbook 190.00
    DATA: model 3.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 7 Mar Gowran Park Hurdle 16.2f Heavy 10/18; 26 Mar Clonmel Hurdle 16f Soft 14/16; 17 Nov Limerick (IRE) Hurdle 18.5f Heavy PU/14
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs
- No Loose Ends (hrs_17392531590) | 5yo G | 166lb | OR - | draw 0 | jockey Mr R Sugrue(2) | trainer P. J. Rothwell (14d 1/30) | headgear - | last run 23 days | form P1-07 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 160.00
    DATA: model 5.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 15/20; 8 Nov Naas (IRE) Hurdle 19f Good To Yielding 7/10
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Reafadda (hrs_17390027347) | 4yo G | 166lb | OR - | draw 0 | jockey Brian Barry | trainer John Patrick Ryan (14d 0/7) | headgear - | last run 81 days | form 665 | MARKET 0.8% | 09:00 median 74.00 | Matchbook 230.00
    DATA: model 6.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Aug Galway NH Flat 16f Good 6/6; 21 Aug Kilbeggan NH Flat 16f Good To Yielding 6/11; 11 Sep Ballinrobe NH Flat 16f Good To Yielding 5/5
    DATA against: Last-run finishing speed -8.8% vs that field (faded); First run over hurdles in our data
- Bubbly Irene (hrs_52087203) | 6yo M | 159lb | OR - | draw 0 | jockey Eoin Sheehan(4) | trainer W J Burke (14d 0/1) | headgear - | last run 551 days | form 0/0- | MARKET 0.7% | 09:00 median 81.00 | Matchbook 280.00
    DATA: model 5.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 551-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 12:20 Clonmel | race_id rac_32306190007 | Clonmel Racecourse Supporters Club Only €100 To Join Handicap Hurdle
Hurdle |  | 2m102y | going Yielding To Soft | Turf | 19 runners | rating band 0-100 | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Tingarran Express, Buttermere Ridge, Volez Vous). A contested lead should set things up for horses coming from behind.
- Volez Vous (hrs_38449915) | 7yo M | 144lb | OR 76 | draw 0 | jockey Harry Sexton(7) | trainer P. J. Rothwell (14d 1/30) | headgear p | last run 40 days | form 0-9973 | MARKET 14.3% | 09:00 median 5.00 | Matchbook 6.00 | CHECK (skip line 4.75)
    comment: Volez Vous is winless in her last five and was beaten into ninth in two of her three runs before a third last time out, so she is hard to fancy, especially with a yard 1 from 30 lately. She has run over today's trip and going, which is a small plus.
    DATA: model 9.1% | style Leader (led 43% of runs) | runs in data 7 | last 3: 14 Jul Downpatrick Hurdle 17.8f Good 9/15; 1 Oct Clonmel Hurdle 22.8f Good 7/15; 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 3/16 fig 80
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +2.2% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Official rating 76, 11 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: likely to be taken on for the lead
- Colesberg (hrs_62202189) | 5yo G | 164lb | OR 96 | draw 0 | jockey Jordan Canavan(7) | trainer J P Flavin (14d 1/6) | headgear - | last run 64 days | form 96-734 | MARKET 9.7% | 09:00 median 7.50 | Matchbook 9.00
    comment: Colesberg bids to build on a fourth last time out and a third two starts back, and he has run over today's trip, but he is yet to win in his last five and returns after 64 days off.
    DATA: model 3.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 15 May Kilbeggan Hurdle 18.3f Good 7/16; 16 Aug Tramore Hurdle 16.6f Good To Yielding 3/14; 28 Sep Roscommon Hurdle 15.6f Good To Yielding 4/16
    DATA for: Official rating 96, 9 lb above field average; Last-run finishing speed +3.3% vs that field (finished strongly)
    DATA against: Carries 11 lb more than average
- Theanniversary Man (hrs_35446369) | 7yo G | 160lb | OR 92 | draw 0 | jockey Daniel King | trainer James M Barcoe (14d 0/5) | headgear - | last run 9 days | form 476714 | MARKET 9.4% | 09:00 median 7.50 | Matchbook 9.40
    DATA: model 4.0% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 7/21 fig 80; 17 Nov Limerick (IRE) Hurdle 16f Heavy 1/9 fig 89; 22 Nov Cork (IRE) Hurdle 17f Soft 4/13 fig 78
    DATA for: Best recent form figure 89, 6 lb above field average; Official rating 92, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average
- Wild Wild Wind (hrs_51650025) | 5yo M | 150lb | OR 82 | draw 0 | jockey Cian Quirke | trainer M A Cahill (14d 0/2) | headgear - | last run 229 days | form 32842- | MARKET 8.4% | 09:00 median 7.00 | Matchbook 13.00
    comment: Second last time out and a third five starts back show Wild Wild Wind is in the frame regularly, and she has run over today's trip and going before, but she is yet to win in her last five and returns after 229 days off.
    DATA: model 12.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 19 Mar Cork Hurdle 17.1f Yielding 8/22; 2 Apr Clonmel Hurdle 15.9f Soft 4/16; 16 Apr Limerick Hurdle 16.2f Soft To Heavy 2/14
    DATA for: Last-run finishing speed +4.8% vs that field (finished strongly)
    DATA against: Returns from a 229-day break
- Comanche Moon (hrs_41090917) | 6yo G | 158lb | OR 90 | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/6) | headgear p (1st time) | last run 199 days | form /479-0 | MARKET 7.3% | 09:00 median 9.00 | Matchbook 13.00
    comment: Comanche Moon has been unplaced last time out, a ninth two starts back, and a seventh three starts back, so he's winless in recent starts and returns after 199 days off.
    DATA: model 7.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 17 Mar Wexford Hurdle 16f Soft 7/10; 16 Apr Limerick Hurdle 16.2f Soft To Heavy 9/14; 16 May Wexford Hurdle 17f Good To Yielding 12/14
    DATA for: First-time headgear; Pace: a contested lead should suit its hold-up style
    DATA against: Last-run finishing speed -2.6% vs that field (faded); Poor recent finishing positions; Returns from a 199-day break; Race comments mention jumping mistakes in 2 of its last 4 runs
- No Bother Aoife (hrs_59609816) | 3yo F | 148lb | OR 95 | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 3/44) | headgear t | last run 95 days | form 433 | MARKET 6.7% | 09:00 median 9.00 | Matchbook 16.50
    comment: No Bother Aoife has been thereabouts in recent starts, with a third last time out, a third two starts back and a fourth three starts back, and she has run over today's trip. Yet to win in that spell, she returns after 95 days off and carries 148 lb off 95.
    DATA: model 9.7% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 17 Jul Killarney Hurdle 17f Good 4/12; 10 Aug Ballinrobe Hurdle 16.5f Good 3/13; 28 Aug Down Royal Hurdle 17.4f Good 3/9
    DATA for: Official rating 95, 8 lb above field average; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Returns from a 95-day break
- Brackens Jet (hrs_59928582) | 5yo G | 159lb | OR 91 | draw 0 | jockey Carl Millar(5) | trainer Edward Cawley (14d 1/2) | headgear - | last run 245 days | form 077- | MARKET 6.7% | 09:00 median 11.00 | Matchbook 13.50
    comment: Brackens Jet is hard to fancy, winless in his last three with a seventh last time out, another seventh two starts back and an unplaced run before that, and he returns after 245 days off.
    DATA: model 3.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 22 Feb Naas Hurdle 15.5f Heavy 7/21; 31 Mar Limerick Hurdle 16f Soft 7/12
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Carries 6 lb more than average; Returns from a 245-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Ozark's Walk (hrs_52087252) | 6yo G | 152lb | OR 84 | draw 0 | jockey  | trainer Riceal Dunne (14d 0/1) | headgear - | last run 19 days | form 009-05 | MARKET 6.1% | 09:00 median 12.50 | Matchbook 13.50
    DATA: model 3.5% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 17 Mar Down Royal Hurdle 17.5f Good To Yielding 9/19; 6 Jul Roscommon Hurdle 15.9f Good 11/15; 12 Nov Thurles (IRE) Hurdle 16f Good 5/16 fig 85
- Buttermere Ridge (hrs_36035881) | 5yo G | 152lb | OR 84 | draw 0 | jockey Phillip Enright | trainer Oliver McKiernan (14d 0/5) | headgear ht | last run 33 days | form 0/0P0- | MARKET 4.4% | 09:00 median 13.00 | Matchbook 25.00
    comment: Unplaced in each of his last four starts, including being pulled up two starts back, Buttermere Ridge remains winless and unexposed, so there could be improvement to come after 33 days off. He carries 152 lb off an official mark of 84.
    DATA: model 13.0% | style Leader (led 23% of runs) | runs in data 8 | last 3: 21 Sep Listowel Flat 8f Yielding 3/15; 12 Oct Roscommon Flat 7.5f Soft 4/14; 29 Oct Punchestown (IRE) Flat 7f Yielding 1/11 fig 66
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data; Pace: likely to be taken on for the lead
- Tingarran Express (hrs_29212813) | 9yo M | 166lb | OR 98 | draw 0 | jockey Simon Torrens | trainer Miss Denise Marie O'Shea (14d 0/0) | headgear - | last run 54 days | form -62935 | MARKET 4.2% | 09:00 median 13.00 | Matchbook 30.00
    comment: The risk is a 54-day absence, plus 166 lb and a fifth last time out.
    DATA: model 9.0% | style Leader (led 23% of runs) | runs in data 6 | last 3: 3 Jul Wexford Chase 19.5f Good 9/13; 14 Aug Tramore Hurdle 16.4f Good 3/9; 8 Oct Tramore Hurdle 16f Yielding 5/9
    DATA for: Official rating 98, 11 lb above field average
    DATA against: Last-run finishing speed -2.5% vs that field (faded); Carries 13 lb more than average; Pace: likely to be taken on for the lead
- Out Moll's Gap (hrs_49974057) | 5yo G | 141lb | OR 73 | draw 0 | jockey Sean O'Keeffe | trainer Brendan Maurice Walsh (14d 0/2) | headgear - | last run 229 days | form 0/PP0- | MARKET 3.9% | 09:00 median 19.00 | Matchbook 23.00
    comment: Unplaced last time out and pulled up in the two runs before that, Out Moll's Gap returns after 229 days off, yet to win in his last four starts. He is unexposed and open to improvement off 141 lb, but the form offers little to lean on.
    DATA: model 2.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 8 Jan Clonmel Hurdle 16.9f Heavy PU/14; 16 Apr Limerick Hurdle 16.2f Soft To Heavy 12/14
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 73, 14 lb below field average; Last-run finishing speed -4.3% vs that field (faded); Returns from a 229-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Dunmore (hrs_64555071) | 3yo G | 143lb | OR 90 | draw 0 | jockey Alan O'Sullivan(5) | trainer Anthony Mullins (14d 0/1) | headgear - | last run 36 days | form 767 | MARKET 3.7% | 09:00 median 19.00 | Matchbook 26.00
    comment: He has run over today's trip and had 36 days off, but 143 lb off an official 90 is a big ask.
    DATA: model 1.7% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 20 Sep Listowel Hurdle 16f Good 7/11; 13 Oct Punchestown Hurdle 16.2f Good 6/9; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 7/10
    DATA for: Carries 10 lb less than average
    DATA against: Poor recent finishing positions
- That's It Girl (hrs_17391510493) | 4yo F | 155lb | OR 87 | draw 0 | jockey Eoin Staples(5) | trainer Gavin Cromwell (14d 3/44) | headgear - | last run 27 days | form 800 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 27.00
    comment: That's It Girl is winless in her last three, unplaced twice and an eighth three starts back, and carrying 155 lb off an official mark of 87 looks a big ask.
    DATA: model 1.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 28 Aug Down Royal Hurdle 17.4f Good 8/10; 2 Oct Gowran Park Hurdle 16.4f Good 16/20; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 10/14 fig 78
    DATA against: Best recent form figure 78, 5 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Convincing (hrs_42715358) | 5yo G | 162lb | OR 94 | draw 0 | jockey Eoghan Finegan(5) | trainer Ciaran Murphy (14d 0/8) | headgear b | last run 22 days | form 07-140 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 32.00
    comment: Last seen unplaced 22 days ago, Convincing did win three starts back and was a fourth two starts back, and he has run over today's trip.
    DATA: model 4.0% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 26 Aug Bellewstown Hurdle 17.2f Good 4/15; 10 Sep Laytown Flat 7f Standard 8/9; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 18/22
    DATA for: Official rating 94, 7 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -6.6% vs that field (faded); Carries 9 lb more than average
- Blues Street (hrs_63202720) | 4yo G | 159lb | OR 91 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 3/44) | headgear - | last run 36 days | form 7-0P | MARKET 2.3% | 09:00 median 26.00 | Matchbook 50.00
    comment: Lightly raced and yet to win in recent starts, Blues Street was pulled up last time out after an unplaced effort and a seventh three starts back, so he arrives after 36 days off with 159 lb and plenty to prove, though he looks unexposed.
    DATA: model 1.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 24 Apr Kilbeggan Hurdle 16.5f Good To Yielding 7/14; 6 Oct Galway Hurdle 16.6f Yielding 16/20; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy PU/20
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Poor recent finishing positions; Carries 6 lb more than average; Pulled up in 1 of its last 3 jumps runs
- Stormy Jenn (hrs_21995148) | 9yo M | 140lb | OR 72 | draw 0 | jockey Sean Cleary-Farrell(7) | trainer P Cluskey (14d 0/0) | headgear - | last run 116 days | form 3P-F00 | MARKET 1.9% | 09:00 median 29.00 | Matchbook 70.00
    comment: Stormy Jenn is hard to fancy, unplaced in her last two, having fallen and been pulled up before that, and she returns after 116 days off. On the plus side, she has run over today's trip and was third five starts back, though she is winless in her last five and carries 140 lb.
    DATA: model 3.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 30 May Tramore Hurdle 16.2f Good To Yielding F/15; 14 Jul Downpatrick Hurdle 17.8f Good 13/15; 7 Aug Wexford Hurdle 16.8f Good 12/14
    DATA for: Carries 13 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 72, 15 lb below field average; Last-run finishing speed -3.4% vs that field (faded); Poor recent finishing positions; Returns from a 116-day break; Fell or unseated in 1 of its last 3 jumps runs
- Millbrook Queen (hrs_41191290) | 7yo M | 147lb | OR 79 | draw 0 | jockey  | trainer A. J. Martin (14d 0/5) | headgear - | last run 28 days | form 000/0 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 65.00
    comment: Unexposed and open to improvement, Millbrook Queen is yet to hit the target in her last four starts, unplaced each time, but returns fresh after 28 days off and carries 147 lb off an official mark of 79.
    DATA: model 2.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 13/15
    DATA for: Carries 6 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 79, 8 lb below field average; Last-run finishing speed -4.3% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Titanium (hrs_28891485) | 7yo G | 165lb | OR 97 | draw 0 | jockey  | trainer Ciaran Murphy (14d 0/8) | headgear v | last run 19 days | form /30-0U | MARKET 1.7% | 09:00 median 34.00 | Matchbook 85.00
    comment: He's yet to score in his last four and unseated last time, so bouncing back from that is the main risk under 165 lb.
    DATA: model 4.1% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 29 Oct Punchestown (IRE) Flat 8f Yielding 10/14 fig 60; 1 Nov Curragh (IRE) Flat 8f Yielding To Soft 16/21 fig 55; 12 Nov Thurles (IRE) Hurdle 16f Good UR/16
    DATA for: Official rating 97, 10 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Carries 12 lb more than average; Fell or unseated in 1 of its last 2 jumps runs
- Cregane Ned (hrs_20324577) | 12yo G | 148lb | OR 80 | draw 0 | jockey G B Noonan | trainer Paul O'Flynn (14d 0/0) | headgear - | last run 549 days | form 74/00- | MARKET 1.1% | 09:00 median 51.00 | Matchbook 120.00
    comment: The one concern is a 549-day absence after unplaced runs in his last two starts.
    DATA: model 3.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 80, 7 lb below field average; Returns from a 549-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 12, older than most of this field

## 12:50 Clonmel | race_id rac_32306191944 | Jim Strang & Sons Kilsheelan (Peugeot) Hurdle
Hurdle |  | 2m6f | going Yielding To Soft | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Absurde (hrs_23176692) | 8yo G | 154lb | OR 146 | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 18/68) | headgear - | last run 30 days | form 1/027- | MARKET 60.6% | 09:00 median 1.44 | Matchbook 1.57
    comment: A seventh last time out is a blemish, but he's had 30 days to recover and the yard's 18 winners from 68 in the last fortnight is a positive.
    DATA: model 11.7% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 27 Sep Curragh Flat 16.8f Heavy 25/30; 20 Oct Curragh (IRE) Flat 12f Yielding 2/8 fig 88; 1 Nov Curragh (IRE) Flat 16.5f Yielding 11/11
    DATA for: Official rating 146, 25 lb above field average; Trainer 26% wins (18/68), last 14 days
    DATA against: Last-run finishing speed -13.9% vs that field (faded)
- More Coko (hrs_43605555) | 6yo G | 154lb | OR 127 | draw 0 | jockey Brian Hayes | trainer W. P. Mullins (14d 18/68) | headgear ht | last run 109 days | form 2F66-2 | MARKET 19.1% | 09:00 median 4.50 | Matchbook 5.20
    comment: Runner-up last time out and a second five starts back, this gelding has run over today's trip and on the going before, and he arrives with the yard in cracking form (18/68 in the last 14 days). The one concern is a 109-day absence, with 154 lb to carry off 127.
    DATA: model 16.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 7 Mar Gowran Park Chase 16f Heavy 6/13; 5 Apr Fairyhouse Chase 16.6f Yielding To Soft 6/12; 14 Aug Tramore Chase 21.8f Good 2/5
    DATA for: Official rating 127, 6 lb above field average; Trainer 26% wins (18/68), last 14 days
    DATA against: Returns from a 109-day break; Fell or unseated in 1 of its last 5 jumps runs; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Fad Eadrainn (hrs_35446355) | 8yo G | 164lb | OR 122 | draw 0 | jockey Alan O'Sullivan(5) | trainer Patrick T Foley (14d 0/6) | headgear tb | last run 23 days | form 354-60 | MARKET 9.2% | 09:00 median 9.65 | Matchbook 10.50
    comment: The risk is a latest run that finished unplaced, plus 164 lb.
    DATA: model 15.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 30 Apr Punchestown Hurdle 23.5f Yielding 4/24; 3 Oct Gowran Park Hurdle 24.2f Good To Yielding 6/11; 8 Nov Naas (IRE) Hurdle 20f Good To Yielding 15/20 fig 111
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Way Down South (hrs_37701594) | 7yo G | 154lb | OR 105 | draw 0 | jockey Daniel King | trainer Gillian Scott (14d 0/2) | headgear tp | last run 19 days | form -35171 | MARKET 5.0% | 09:00 median 19.00 | Matchbook 19.00
    comment: He has run over today's trip and going, is fresh enough after 19 days, and carries 154 lb off 105.
    DATA: model 30.5% | style Prominent (led 29% of runs) | runs in data 15 | last 3: 8 Oct Tramore Hurdle 20.3f Yielding 1/7; 18 Oct Limerick (IRE) Hurdle 19.5f Good To Yielding 7/14 fig 93; 12 Nov Thurles (IRE) Chase 21.5f Good 1/15 fig 104
    DATA for: Last-run finishing speed +4.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Official rating 105, 16 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Klass Langy (hrs_45630046) | 6yo G | 154lb | OR 120 | draw 0 | jockey Harry Sexton(7) | trainer Patrick Griffin (14d 0/0) | headgear - | last run 254 days | form /9645- | MARKET 4.0% | 09:00 median 21.00 | Matchbook 26.00
    comment: The big risk is a 254-day absence, with 154 lb to carry on an official mark of 120.
    DATA: model 17.5% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 14 Feb Gowran Park Chase 19.3f Heavy 4/9; 22 Mar Limerick Chase 24.7f Soft To Heavy 5/7
    DATA against: Last-run finishing speed -3.7% vs that field (faded); Returns from a 254-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Krabat (hrs_23111319) | 11yo G | 154lb | OR 106 | draw 0 | jockey Sean O'Keeffe | trainer Michael J McDonagh (14d 0/3) | headgear - | last run 190 days | form 2140-7 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    comment: Krabat has a win and a second in his last five starts, but he was only seventh last time out and returns after 190 days off, so fitness is a question.
    DATA: model 8.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 10 Apr Wexford Chase 19.5f Good To Yielding 4/15; 28 Apr Punchestown Hurdle 19.4f Yielding 14/24; 25 May Ballinrobe Chase 19.6f Good 7/13
    DATA against: Official rating 106, 15 lb below field average; Last-run finishing speed -3.0% vs that field (faded); Returns from a 190-day break; Aged 11, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 1:20 Clonmel | race_id rac_32306193881 | Thanks To All For Your Support In 2026 (Q.R.) Maiden Hurdle
Hurdle |  | 2m3f60y | going Yielding To Soft | Turf | 21 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Saint Tropez (hrs_62813086) | 5yo G | 158lb | OR - | draw 0 | jockey Mr P. W. Mullins | trainer W. P. Mullins (14d 18/68) | headgear - | last run - days | form - | MARKET 26.3% | 09:00 median 2.63 | Matchbook 3.00
    DATA: model 3.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 26% wins (18/68), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Leonard Vallis (hrs_57223460) | 5yo G | 166lb | OR - | draw 0 | jockey Mr D Allen(7) | trainer Terence O'Brien (14d 0/3) | headgear - | last run 22 days | form 2014-F | MARKET 19.6% | 09:00 median 3.50 | Matchbook 4.00
    DATA: model 8.6% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 5 Feb Thurles NH Flat 16.2f Soft 1/12; 6 Apr Fairyhouse NH Flat 16f Yielding To Soft 4/12; 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding F/10
    DATA against: Fell or unseated in 1 of its last 1 jumps runs
- Reckless (hrs_48643980) | 5yo G | 158lb | OR 116 | draw 0 | jockey Mr H C Swan | trainer Gordon Elliott (14d 9/77) | headgear - | last run 24 days | form /524-2 | MARKET 11.8% | 09:00 median 5.50 | Matchbook 7.80
    DATA: model 21.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Jan Fairyhouse Hurdle 20f Yielding 2/18; 7 Mar Gowran Park NH Flat 18f Heavy 4/9; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 2/7 fig 103
    DATA for: Best recent form figure 103, 6 lb above field average; Official rating 116, 13 lb above field average; Good recent finishing positions
- Le Vent d'Ex (hrs_49757778) | 5yo G | 158lb | OR 105 | draw 0 | jockey Mr Finian Maguire | trainer Michael Winters (14d 0/2) | headgear - | last run 14 days | form 000022 | MARKET 7.5% | 09:00 median 9.50 | Matchbook 10.50
    DATA: model 2.3% | style Held up (led 3% of runs) | runs in data 6 | last 3: 8 Oct Tramore Chase 20.4f Yielding 11/12; 5 Nov Clonmel (IRE) Hurdle 16.5f Good 2/11 fig 103; 17 Nov Limerick (IRE) Hurdle 16f Heavy 2/12 fig 112
    DATA for: Best recent form figure 112, 15 lb above field average; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Blue Johnl (hrs_17389452654) | 4yo G | 158lb | OR 102 | draw 0 | jockey Mr J Dunne(7) | trainer John Patrick Ryan (14d 0/7) | headgear - | last run 26 days | form 982362 | MARKET 7.3% | 09:00 median 7.50 | Matchbook 14.00
    DATA: model 13.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 26 Sep Listowel Hurdle 16f Good 3/12; 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 6/13 fig 94; 5 Nov Clonmel (IRE) Hurdle 19.5f Good 2/12 fig 104
    DATA for: Best recent form figure 104, 7 lb above field average; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- It's Good To Talk (hrs_61684532) | 5yo G | 158lb | OR - | draw 0 | jockey Mr J L Gleeson | trainer Emmet Mullins (14d 3/11) | headgear - | last run 47 days | form 29- | MARKET 5.1% | 09:00 median 15.00 | Matchbook 15.00
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 8 | last 3: 5 Sep Navan Flat 10f Good 17/21; 27 Sep Curragh Flat 10f Heavy 8/18; 15 Oct Curragh (IRE) Flat 14f Yielding To Soft 3/21 fig 65
    DATA for: Trainer 27% wins (3/11), last 14 days
    DATA against: First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Tea Biscuit (hrs_61684469) | 4yo G | 158lb | OR - | draw 0 | jockey Mr B T Stone(7) | trainer Conor Houlihan (14d 0/2) | headgear - | last run 200 days | form 4-2 | MARKET 3.2% | 09:00 median 22.00 | Matchbook 25.00
    DATA: model 4.6% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 Feb Gowran Park Hurdle 16f Heavy 4/10; 15 May Kilbeggan NH Flat 18.5f Good 2/11
    DATA for: Last-run finishing speed +6.9% vs that field (finished strongly)
    DATA against: Returns from a 200-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Techno Kid (hrs_17393183465) | 5yo G | 158lb | OR - | draw 0 | jockey  | trainer Cian Collins (14d 2/11) | headgear - | last run 226 days | form 31- | MARKET 2.6% | 09:00 median 23.00 | Matchbook 40.00
    DATA: model 3.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 226-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Adamas (hrs_17394780298) | 6yo M | 151lb | OR - | draw 0 | jockey Mr A P Ryan(3) | trainer Henry de Bromhead (14d 5/41) | headgear - | last run 16 days | form 1/8 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 32.00
    DATA: model 1.8% | style Unknown | runs in data 1 | last 3: 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 8/17 fig 92
    DATA against: Best recent form figure 92, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Julie Liath (hrs_50906114) | 11yo M | 151lb | OR - | draw 0 | jockey Mr P Verling(7) | trainer P J Healy (14d 0/0) | headgear - | last run 177 days | form 341-33 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 46.00
    DATA: model 4.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 6 Apr Cork NH Flat 16f Yielding 4/8; 11 May Killarney Hurdle 22.5f Good To Yielding 3/16; 7 Jun Punchestown Hurdle 21.6f Good 3/18
    DATA for: Last-run finishing speed +6.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 177-day break; Aged 11, older than most of this field
- The Iron Chef (hrs_52496283) | 5yo G | 158lb | OR - | draw 0 | jockey  | trainer John McConnell (14d 0/18) | headgear - | last run 37 days | form 544-F | MARKET 1.9% | 09:00 median 34.00 | Matchbook 48.00
    DATA: model 2.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 25 Oct Galway (IRE) Hurdle 21.5f Soft F/12
    DATA against: Trainer 0 wins from 18 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Sharp As Glass (hrs_51865982) | 6yo G | 158lb | OR - | draw 0 | jockey Mr D Doyle(5) | trainer S Curling (14d 1/2) | headgear ht | last run 72 days | form 1223-0 | MARKET 1.7% | 09:00 median 48.50 | Matchbook 46.00
    DATA: model 5.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 6 Apr Cork NH Flat 19f Good To Yielding 3/8; 20 Sep Listowel Hurdle 22f Good 11/16
    DATA against: Last-run finishing speed -6.0% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Hee Hiles (hrs_17390473751) | 4yo F | 151lb | OR - | draw 0 | jockey Mr L P Shanahan(7) | trainer T M Walsh (14d 0/3) | headgear - | last run 22 days | form 7065 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 85.00
    DATA: model 1.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 19 Sep Navan NH Flat 15.8f Good 10/13; 10 Oct Fairyhouse Hurdle 16f Good 6/12; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 5/11 fig 90
    DATA against: Best recent form figure 90, 7 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- King Idaho (hrs_59678794) | 5yo G | 158lb | OR - | draw 0 | jockey Miss A L Fitzgibbon(7) | trainer Charles Byrnes (14d 0/6) | headgear - | last run 36 days | form 6-0 | MARKET 1.2% | 09:00 median 81.00 | Matchbook 65.00
    DATA: model 4.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 13/20
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Teaghlach (hrs_17396237369) | 7yo M | 151lb | OR - | draw 0 | jockey Miss L Costello(7) | trainer John Andrew Kinsella (14d 0/0) | headgear - | last run - days | form - | MARKET 1.1% | 09:00 median 101.00 | Matchbook 70.00
    DATA: model 2.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- West To Capri (hrs_17396354185) | 5yo G | 158lb | OR - | draw 0 | jockey  | trainer P A Fahy (14d 0/5) | headgear - | last run 247 days | form PFP- | MARKET 0.9% | 09:00 median 101.00 | Matchbook 100.00
    DATA: model 3.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 247-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rio Doce (hrs_35828149) | 6yo G | 158lb | OR - | draw 0 | jockey Mr J C Barry | trainer John Andrew Kinsella (14d 0/0) | headgear t | last run 41 days | form 00/ | MARKET 0.8% | 09:00 median 101.00 | Matchbook 100.00
    DATA: model 3.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 12 Jun Gowran Park Flat 9.5f Yielding 14/15; 12 Oct Roscommon Flat 12.2f Soft 2/16; 21 Oct Navan (IRE) Flat 14f Yielding 3/23 fig 56
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data
- Hillview Lass (hrs_17394782384) | 6yo M | 151lb | OR - | draw 0 | jockey Mr B Leahy(7) | trainer Donncha Duggan (14d 0/3) | headgear - | last run 12 days | form P42-09 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 100.00
    DATA: model 1.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 10/19; 19 Nov Thurles (IRE) Hurdle 16f Good 9/12 fig 80
    DATA against: Best recent form figure 80, 17 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Ruled By The Sun (hrs_63650132) | 5yo G | 158lb | OR 90 | draw 0 | jockey Mr L Hackett(7) | trainer Ray Hackett (14d 0/7) | headgear t | last run 12 days | form 7P0474 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 100.00
    DATA: model 2.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 11 Oct Cork Hurdle 20.5f Good 4/7; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 7/10; 19 Nov Thurles (IRE) Hurdle 16f Good 4/12 fig 95
    DATA against: Official rating 90, 13 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- The Poitin Maker (hrs_17395572978) | 7yo G | 158lb | OR - | draw 0 | jockey Mr C J Shine(7) | trainer Donncha Duggan (14d 0/3) | headgear - | last run 689 days | form UPP/ | MARKET 0.7% | 09:00 median 176.00 | Matchbook 95.00
    DATA: model 3.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 689-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Two Seconds (hrs_51650123) | 6yo M | 151lb | OR - | draw 0 | jockey Ms A Power(7) | trainer Diarmuid P Ryan (14d 0/0) | headgear - | last run 309 days | form 45P- | MARKET 0.7% | 09:00 median 151.00 | Matchbook 140.00
    DATA: model 1.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 15 Jan Fairyhouse Hurdle 20f Soft 5/12; 26 Jan Punchestown Hurdle 19f Heavy PU/16
    DATA against: Returns from a 309-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 1:50 Clonmel | race_id rac_32306585155 | William Hill Challenge Series Handicap Hurdle (Div I)
Hurdle |  | 2m3f60y | going Yielding To Soft | Turf | 17 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Lord De Choisel (hrs_61911479) | 5yo G | 163lb | OR 93 | draw 0 | jockey Kieren Buckley | trainer Eoin Doyle (14d 0/1) | headgear tp | last run 14 days | form 7-8601 | MARKET 13.6% | 09:00 median 5.00 | Matchbook 6.40 | CHECK (skip line 4.75)
    comment: Fresh from a win last time out 14 days ago, Lord De Choisel has run over today's trip and going, but that success follows an unplaced run, a sixth, an eighth and a seventh.
    DATA: model 13.4% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 6/16 fig 86; 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 12/20 fig 81; 17 Nov Limerick (IRE) Hurdle 21f Heavy 1/14 fig 90
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs
- Where Are You Now (hrs_53081175) | 5yo G | 163lb | OR 93 | draw 0 | jockey Phillip Enright | trainer Miss Hilary McLoughlin (14d 0/2) | headgear - | last run 30 days | form -67PU4 | MARKET 10.3% | 09:00 median 7.20 | Matchbook 7.80
    DATA: model 5.6% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 6 Jul Roscommon Hurdle 23.8f Good PU/16; 4 Sep Kilbeggan Chase 20.4f Good To Yielding UR/9; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding 4/14 fig 82
    DATA against: Best recent form figure 82, 6 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Mane Attraction (hrs_50666952) | 6yo G | 150lb | OR 80 | draw 0 | jockey Mr E M Nugent(7) | trainer Norman Lee (14d 0/0) | headgear - | last run 39 days | form 060-34 | MARKET 9.8% | 09:00 median 7.00 | Matchbook 9.00
    comment: He has run on today's going, but 150 lb is a hefty burden.
    DATA: model 8.0% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 4 Oct Killarney Hurdle 22.8f Good To Yielding 3/13; 23 Oct Sligo (IRE) Hurdle 20.5f Yielding To Soft 4/12 fig 78
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 78, 10 lb below field average; Official rating 80, 9 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Aleish Lass (hrs_34457010) | 7yo M | 164lb | OR 94 | draw 0 | jockey Mike O'Connor | trainer Michael Winters (14d 0/2) | headgear - | last run 14 days | form 05P-02 | MARKET 9.8% | 09:00 median 6.50 | Matchbook 9.60
    comment: The risk is a hefty 164 lb, with her recent form otherwise patchy and still yet to win in her last five.
    DATA: model 5.6% | style Held up (led 3% of runs) | runs in data 4 | last 3: 12 Mar Limerick Chase 22.8f Heavy PU/16; 5 Nov Clonmel (IRE) Chase 17f Good To Yielding 12/15; 17 Nov Limerick (IRE) Hurdle 16f Heavy 2/9 fig 96
    DATA for: Best recent form figure 96, 8 lb above field average; Official rating 94, 5 lb above field average
    DATA against: Carries 5 lb more than average; Pulled up in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- No Big Deal (hrs_34002983) | 6yo G | 164lb | OR 94 | draw 0 | jockey Josh Williamson(3) | trainer Charles O'Brien (14d 0/0) | headgear t | last run 49 days | form 98-849 | MARKET 8.7% | 09:00 median 8.50 | Matchbook 9.40
    comment: Winless in his last five and beaten into ninth last time out, No Big Deal still has a fourth two starts back to build on, and has run over today's trip and going before.
    DATA: model 13.8% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 19 Sep Navan Hurdle 19f Good 8/16; 2 Oct Gowran Park Hurdle 20.2f Good 4/20; 13 Oct Punchestown Hurdle 20f Good 9/17
    DATA for: Official rating 94, 5 lb above field average
    DATA against: Carries 5 lb more than average
- Vision De Maine (hrs_34457150) | 7yo G | 166lb | OR 96 | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 3/11) | headgear tp | last run 36 days | form 3PPP-P | MARKET 7.9% | 09:00 median 9.00 | Matchbook 11.00
    comment: Vision De Maine arrives fresh after 36 days off, with his sole recent placing a third five starts back, and he has run on today's going before.
    DATA: model 9.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 16 Jan Market Rasen Chase 23.9f Soft PU/8; 12 Apr Ffos Las Chase 23.8f Good To Soft PU/7; 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19
    DATA for: Official rating 96, 7 lb above field average; Trainer 27% wins (3/11), last 14 days
    DATA against: Poor recent finishing positions; Carries 7 lb more than average; Pulled up in 3 of its last 3 jumps runs
- G N Jefferson (hrs_62582520) | 5yo G | 161lb | OR 91 | draw 0 | jockey Alex Harvey | trainer John McConnell (14d 0/18) | headgear t | last run 49 days | form 096735 | MARKET 7.5% | 09:00 median 10.25 | Matchbook 10.50
    DATA: model 8.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 9 Aug Downpatrick Hurdle 21.8f Good 7/7; 1 Oct Clonmel Hurdle 19.7f Good 3/16; 13 Oct Punchestown Hurdle 20f Good 5/17
    DATA against: Trainer 0 wins from 18 runs, last 14 days
- Walkineezy (hrs_7000000735) | 4yo G | 168lb | OR 98 | draw 0 | jockey Daniel King | trainer Denis Gerard Hogan (14d 1/15) | headgear - | last run 22 days | form 60643 | MARKET 5.5% | 09:00 median 10.00 | Matchbook 23.00
    comment: Walkineezy was third last time out and fourth two starts back, a steady upturn after a sixth three runs ago, and he returns fresh after 22 days.
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 24 Sep Listowel Hurdle 16f Good 6/14; 5 Oct Fairyhouse Hurdle 16f Good 4/6; 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 3/10 fig 101
    DATA for: Best recent form figure 101, 14 lb above field average; Official rating 98, 9 lb above field average
    DATA against: Carries 9 lb more than average
- Zolpharine (hrs_34253730) | 8yo G | 154lb | OR 84 | draw 0 | jockey  | trainer John Patrick Ryan (14d 0/7) | headgear t | last run 14 days | form 057P2P | MARKET 4.9% | 09:00 median 13.00 | Matchbook 20.00
    comment: Zolpharine is a patchy sort, pulled up last time out and again three starts back, though a second two runs ago shows he can still be competitive.
    DATA: model 5.1% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 22 Oct Clonmel (IRE) Chase 21f Good PU/15; 5 Nov Clonmel (IRE) Chase 17f Good To Yielding 2/15 fig 85; 17 Nov Limerick (IRE) Hurdle 21f Heavy PU/10
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Wildhorserider (hrs_48289668) | 6yo G | 160lb | OR 90 | draw 0 | jockey Eoin Staples(5) | trainer Terence O'Brien (14d 0/3) | headgear - | last run 14 days | form 006-P0 | MARKET 4.5% | 09:00 median 15.00 | Matchbook 19.50
    comment: Wildhorserider is winless in his last five, with a sixth three starts back the best of it and a pulled up two starts back, though he's fresh enough after 14 days and has run over today's trip and going.
    DATA: model 5.5% | style Held up (led 3% of runs) | runs in data 5 | last 3: 2 Apr Clonmel Hurdle 19.5f Soft 6/12; 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19; 17 Nov Limerick (IRE) Hurdle 21f Heavy 10/14
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Messire Des Bordes (hrs_63202783) | 4yo G | 162lb | OR 92 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 3/44) | headgear t (1st time) | last run 30 days | form 8-000 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 23.00
    comment: Lightly raced and unexposed, Messire Des Bordes is yet to win in his last four starts, finishing unplaced in his last three after an eighth four starts back, so he may have more to offer. He returns after 30 days off carrying 162 lb.
    DATA: model 2.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 9 May Killarney Hurdle 17f Good To Yielding 13/14; 23 Sep Listowel Hurdle 16f Good 13/16; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 17/21
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Elbow Lane (hrs_58963289) | 5yo G | 157lb | OR 87 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 1/30) | headgear - | last run 36 days | form 7097-P | MARKET 3.6% | 09:00 median 19.00 | Matchbook 25.00
    comment: Elbow Lane is hard to fancy, pulled up last time out after a seventh and a ninth in the two runs before that, and he is winless in his last five with a yard going 1/30 lately.
    DATA: model 4.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 17 Mar Wexford Hurdle 16f Soft 9/14; 2 Apr Clonmel Hurdle 15.9f Soft 7/13; 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Faerie Tales (hrs_43228115) | 4yo F | 156lb | OR 86 | draw 0 | jockey Benjamin P Kennedy(7) | trainer P G Fahey (14d 0/0) | headgear - | last run 39 days | form 3487 | MARKET 2.7% | 09:00 median 23.00 | Matchbook 40.00
    comment: Faerie Tales is winless in her last four, finishing seventh last time out and eighth the run before, and she carries 156 lb off an official mark of 86, which makes her hard to fancy.
    DATA: model 3.4% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 28 Aug Wexford Hurdle 16.9f Yielding 4/12; 23 Sep Listowel Hurdle 16f Good 8/16; 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 7/13 fig 74
    DATA against: Best recent form figure 74, 14 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 4 runs
- Pakens Rock (hrs_15942199) | 13yo G | 165lb | OR 95 | draw 0 | jockey Niall Moore(5) | trainer Donncha Duggan (14d 0/3) | headgear - | last run 19 days | form 74-950 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 42.00
    DATA: model 4.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 24 Sep Listowel Hurdle 20f Good 9/15; 18 Oct Limerick (IRE) Hurdle 19.5f Good To Yielding 5/14 fig 94; 12 Nov Thurles (IRE) Hurdle 16f Good 11/16 fig 80
    DATA for: Best recent form figure 94, 6 lb above field average; Official rating 95, 6 lb above field average
    DATA against: Carries 6 lb more than average; Aged 13, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Lizzymac (hrs_58596650) | 5yo M | 153lb | OR 83 | draw 0 | jockey Philip Donovan | trainer Maike Magnussen (14d 0/0) | headgear - | last run 229 days | form 08067- | MARKET 2.1% | 09:00 median 34.00 | Matchbook 42.00
    comment: Winless in her last five, Lizzymac was seventh last time out and a sixth two starts back, and she returns after 229 days off, so fitness is a worry under 153 lb.
    DATA: model 2.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 12 Jan Punchestown Hurdle 19.3f Soft To Heavy 6/10; 16 Apr Limerick Hurdle 19.3f Soft To Heavy 7/14
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 83, 6 lb below field average; Returns from a 229-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Thecouncillorswife (hrs_38666453) | 7yo M | 147lb | OR 77 | draw 0 | jockey Alan O'Sullivan(5) | trainer Michael Roche (14d 0/0) | headgear - | last run 286 days | form /0050- | MARKET 1.8% | 09:00 median 51.00 | Matchbook 46.00
    comment: Thecouncillorswife returns after 286 days off, winless in her last four, with a fifth two starts back her best finish; she looks unexposed and open to improvement, and she carries 147 lb off an official mark of 77.
    DATA: model 1.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 Jan Punchestown Hurdle 19.3f Soft To Heavy 5/10; 18 Feb Punchestown Hurdle 16.7f Soft 14/16
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 77, 12 lb below field average; Last-run finishing speed -4.8% vs that field (faded); Returns from a 286-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Wild As Fire (hrs_23218650) | 10yo G | 142lb | OR 72 | draw 0 | jockey Sarah Kavanagh(7) | trainer Edward Cawley (14d 1/2) | headgear p | last run 334 days | form 83/0P- | MARKET 1.5% | 09:00 median 51.00 | Matchbook 60.00
    comment: Wild As Fire is hard to fancy after being pulled up last time out and then returning from a 334-day absence, and he is winless in his last four. A third three starts back and experience of today's trip and going offer some hope, though 142 lb is a big ask.
    DATA: model 2.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Jan Tramore Chase 22.8f Soft PU/14
    DATA for: Carries 17 lb less than average
    DATA against: Official rating 72, 17 lb below field average; Returns from a 334-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 2:25 Clonmel | race_id rac_32306195818 | William Hill Challenge Series Handicap Hurdle (Div II)
Hurdle |  | 2m3f60y | going Yielding To Soft | Turf | 16 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - John Dixen is the only habitual front-runner and may be allowed an easy lead.
- The Cobblers Wife (hrs_52897285) | 8yo M | 156lb | OR 85 | draw 0 | jockey Danny Mullins | trainer Anthony Mullins (14d 0/1) | headgear - | last run 14 days | form -P1422 | MARKET 16.8% | 09:00 median 4.75 | Matchbook 5.20 | CHECK (skip line 4.51)
    comment: The Cobblers Wife arrives in solid nick, runner-up last time out and again two starts back, with a win four starts back, and she has run over today's trip and going before after a fresh 14-day turnaround.
    DATA: model 12.1% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 31 Aug Downpatrick Chase 19.5f Good 4/15; 4 Nov Wexford (IRE) Hurdle 20f Yielding 2/13 fig 81; 17 Nov Limerick (IRE) Hurdle 21f Heavy 2/10 fig 81
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Dark Lieutenant (hrs_57008245) | 5yo G | 163lb | OR 92 | draw 0 | jockey J. J. Slevin | trainer P A Fahy (14d 0/5) | headgear - | last run 32 days | form 08U-20 | MARKET 11.6% | 09:00 median 7.00 | Matchbook 7.40
    DATA: model 6.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 12 Apr Down Royal Hurdle 22f Good UR/10; 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 2/16 fig 95; 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 11/20 fig 86
    DATA for: Best recent form figure 95, 15 lb above field average; Official rating 92, 8 lb above field average
    DATA against: Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Spellacy's Cross (hrs_34571362) | 7yo G | 163lb | OR 92 | draw 0 | jockey Ricky Doyle | trainer James M Barcoe (14d 0/5) | headgear - | last run 14 days | form -34731 | MARKET 11.2% | 09:00 median 5.50 | Matchbook 10.50
    comment: Spellacy's Cross won last time out just 14 days ago, with a third two starts back, and has run over today's trip and going before.
    DATA: model 11.2% | style Held up (led 3% of runs) | runs in data 8 | last 3: 9 Jun Sligo Hurdle 25.8f Yielding 7/16; 4 Nov Wexford (IRE) Hurdle 20f Yielding 3/13 fig 80; 17 Nov Limerick (IRE) Hurdle 24.5f Heavy 1/10 fig 85
    DATA for: Best recent form figure 85, 5 lb above field average; Official rating 92, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 8 lb more than average
- Springboard (hrs_39978218) | 7yo G | 156lb | OR 85 | draw 0 | jockey Sean O'Keeffe | trainer Michael J McDonagh (14d 0/3) | headgear t (1st time) | last run 9 days | form 951963 | MARKET 11.0% | 09:00 median 7.00 | Matchbook 8.40
    comment: Springboard returned to form with a third last time out just nine days ago, and he has run over today's trip and going, but a sixth and a ninth before that and a single win four starts back show inconsistency.
    DATA: model 3.1% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 25 Oct Galway (IRE) Chase 18f Soft To Heavy 9/13; 12 Nov Thurles (IRE) Chase 18f Good 6/12 fig 86; 22 Nov Cork (IRE) Hurdle 17f Soft 3/13 fig 81
    DATA for: Best recent form figure 86, 6 lb above field average; First-time headgear
- Opposite Ends (hrs_29212897) | 8yo G | 166lb | OR 95 | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/6) | headgear - | last run 66 days | form 3B14-5 | MARKET 9.5% | 09:00 median 7.50 | Matchbook 10.00
    comment: The main risk is a 66-day absence, plus a fifth last time out and 166 lb on his back.
    DATA: model 16.3% | style Held up (led 3% of runs) | runs in data 7 | last 3: 16 Apr Limerick Hurdle 19.3f Soft To Heavy 1/14; 20 Apr Tramore Chase 21.7f Good To Yielding 4/12; 26 Sep Listowel Hurdle 22f Good 5/17
    DATA for: Official rating 95, 11 lb above field average; Last-run finishing speed +4.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 11 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Toor Moon (hrs_26767713) | 9yo G | 143lb | OR 72 | draw 0 | jockey Ethan O'Sullivan(7) | trainer Ms M Flynn (14d 0/3) | headgear - | last run 22 days | form 00U0P4 | MARKET 7.3% | 09:00 median 10.00 | Matchbook 13.50
    comment: Toor Moon showed some signs of life with a fourth last time out, but he is winless in his last six and was pulled up two starts back, so reliability is a concern.
    DATA: model 2.7% | style Prominent (led 29% of runs) | runs in data 11 | last 3: 21 Jul Ballinrobe Hurdle 22.2f Good 12/16; 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 4/22 fig 73
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 73, 7 lb below field average; Official rating 72, 12 lb below field average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Rebel Cowgirl (hrs_38002279) | 7yo M | 158lb | OR 87 | draw 0 | jockey Phillip Enright | trainer M A Cahill (14d 0/2) | headgear - | last run 229 days | form 43516- | MARKET 4.5% | 09:00 median 17.00 | Matchbook 20.00
    comment: Winner two starts back but sixth last time out, Rebel Cowgirl has run over today's trip and going before, yet returns after 229 days off and carries 158 lb.
    DATA: model 8.4% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 5 Feb Thurles Hurdle 22.9f Soft 5/17; 18 Feb Punchestown Hurdle 20.1f Soft 1/16; 16 Apr Limerick Hurdle 19.3f Soft To Heavy 6/14
    DATA for: Has won at this trip or further
    DATA against: Returns from a 229-day break
- Finnians Row (hrs_23490061) | 10yo G | 166lb | OR 95 | draw 0 | jockey Liam McKenna(3) | trainer Dermot A McLoughlin (14d 0/7) | headgear tb | last run 39 days | form -11051 | MARKET 4.4% | 09:00 median 13.00 | Matchbook 28.00
    comment: Finnians Row won last time out and has three wins in his last five starts, having also run over today's trip and going before.
    DATA: model 6.6% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 28 Jul Galway Chase 18.2f Good 16/20; 31 Aug Downpatrick Chase 17.8f Good 5/6; 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 1/13 fig 90
    DATA for: Best recent form figure 90, 10 lb above field average; Official rating 95, 11 lb above field average; Has won at this trip or further
    DATA against: Carries 11 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Aged 10, older than most of this field
- Drumadeise (hrs_64036693) | 5yo M | 148lb | OR 77 | draw 0 | jockey Sean Cleary-Farrell(7) | trainer P Corkery (14d 0/0) | headgear p | last run 57 days | form 00U025 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 21.00
    comment: Drumadeise is winless in her last six, with a fifth last time out after 57 days off, and she was unseated four starts back, so she is hard to fancy.
    DATA: model 4.5% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 22 Aug Killarney Hurdle 20.2f Good 14/15; 26 Sep Listowel Hurdle 22f Good 2/17; 5 Oct Fairyhouse Hurdle 24f Good 5/14
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 77, 7 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Cry Before Dawn (hrs_59058517) | 6yo M | 157lb | OR 86 | draw 0 | jockey Simon Torrens | trainer Patrick T Foley (14d 0/6) | headgear h | last run 243 days | form 00398- | MARKET 3.4% | 09:00 median 22.00 | Matchbook 28.00
    comment: Returning after 243 days off, Cry Before Dawn has been beaten in her last two, an eighth last time out and a ninth two starts back, though a third three starts back shows some ability and she has run on today's going before.
    DATA: model 6.1% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 26 Feb Clonmel Hurdle 16.3f Heavy 3/9; 4 Mar Naas Hurdle 16f Soft To Heavy 9/17; 2 Apr Clonmel Hurdle 15.9f Soft 8/16
    DATA against: Returns from a 243-day break
- Le Fanu (hrs_29691249) | 10yo G | 160lb | OR 89 | draw 0 | jockey Josh Williamson(3) | trainer Brendan Maurice Walsh (14d 0/2) | headgear - | last run 22 days | form 54-100 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 30.00
    comment: Le Fanu won three starts back and has run over today's trip and going, while a 22-day break suggests he should come fresh.
    DATA: model 5.1% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 30 May Listowel Hurdle 20.4f Yielding 1/18; 2 Jul Limerick Hurdle 22.5f Good 15/18; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 17/22 fig 80
    DATA for: Has won at this trip or further
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Aged 10, older than most of this field
- John Dixen (hrs_57654527) | 4yo G | 145lb | OR 74 | draw 0 | jockey Harry Sexton(7) | trainer P. J. Rothwell (14d 1/30) | headgear b | last run 51 days | form -60327 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 34.00
    comment: Seventh last time out and now 51 days off, John Dixen is hard to fancy, with a trainer going 1 from 30 lately and no win in his last five starts. A second two starts back and a third three starts back, plus experience on today's going, give some hope.
    DATA: model 7.4% | style Leader (led 43% of runs) | runs in data 6 | last 3: 31 Aug Downpatrick Hurdle 17.8f Good 3/11; 18 Sep Downpatrick Hurdle 17.8f Good 2/12; 11 Oct Cork Hurdle 18.9f Good 7/14
    DATA for: Good recent finishing positions; Carries 10 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 74, 10 lb below field average
- Finnicky Filly (hrs_39978204) | 8yo M | 143lb | OR 72 | draw 0 | jockey Daniel King | trainer John Patrick Ryan (14d 0/7) | headgear t | last run 14 days | form 050677 | MARKET 2.8% | 09:00 median 21.00 | Matchbook 42.00
    comment: Winless in her last six, Finnicky Filly has finished seventh in each of her last two outings, so she is hard to fancy, though she has run over today's trip and going and is back quickly after 14 days.
    DATA: model 4.3% | style Held up (led 4% of runs) | runs in data 18 | last 3: 11 Oct Cork Hurdle 18.9f Good 6/14; 22 Oct Clonmel (IRE) Chase 21f Good 7/15; 17 Nov Limerick (IRE) Hurdle 21f Heavy 7/14 fig 61
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 61, 19 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 72, 12 lb below field average; Poor recent finishing positions
- George Dundee (hrs_17393178250) | 5yo G | 157lb | OR 86 | draw 0 | jockey John Shinnick | trainer Terence O'Brien (14d 0/3) | headgear - | last run 19 days | form -51005 | MARKET 2.8% | 09:00 median 21.00 | Matchbook 60.00
    comment: Lightly raced and open to improvement, George Dundee was a fifth last time out, 19 days ago, and has a winner four starts back on his page, so he remains unexposed. He carries 157 lb off an official mark of 86.
    DATA: model 1.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 2 Oct Gowran Park Hurdle 16.4f Good 17/20; 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 10/12; 12 Nov Thurles (IRE) Hurdle 20f Good 5/11
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
- Young Mans Game (hrs_58811361) | 5yo G | 160lb | OR 89 | draw 0 | jockey Alan O'Sullivan(5) | trainer Matthew A Daly (14d 0/0) | headgear - | last run 36 days | form 00-9 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    comment: Lightly raced and yet to win, Young Mans Game was ninth last time out after two unplaced efforts, so the form offers little to go on. A 36-day break and 160 lb on his back leave him unexposed, with scope to improve on a modest profile.
    DATA: model 1.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 3 Jan Cork Hurdle 16.9f Yielding To Soft 10/17; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 9/20
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Thehardandthewild (hrs_41052382) | 8yo G | 146lb | OR 75 | draw 0 | jockey Benjamin P Kennedy(7) | trainer Denis Hickey (14d 0/1) | headgear p (1st time) | last run 22 days | form /0PP-0 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 55.00
    comment: Thehardandthewild is hard to fancy, unplaced last time out after being pulled up in two of the three runs before that, and he is winless in his last four starts.
    DATA: model 2.8% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 15 Jan Fairyhouse Hurdle 20f Soft PU/15; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 15/22 fig 69
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Best recent form figure 69, 11 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 75, 9 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs

## 3:00 Clonmel | race_id rac_32306197755 | Next Race Meeting January 7th Novice Handicap Steeplechase
Chase |  | 2m2f48y | going Yielding To Soft | Turf | 14 runners | rating band - | age 4yo+
DATA pace: Lone leader - Courtbrack Boy is the only habitual front-runner and may be allowed an easy lead.
- Potters Pal (hrs_50188432) | 5yo G | 156lb | OR 108 | draw 0 | jockey Danny Gilligan | trainer G Mangan (14d 0/1) | headgear ht | last run 19 days | form 1P-312 | MARKET 17.4% | 09:00 median 4.33 | Matchbook 5.30 | CHECK (skip line 4.11)
    comment: Potters Pal arrives in good heart, second last time out and a winner two starts back, with 19 days since that run and experience of today's trip and going.
    DATA: model 11.4% | style Held up (led 3% of runs) | runs in data 8 | last 3: 23 Sep Listowel Hurdle 18.6f Good 3/18; 25 Sep Listowel Chase 19f Good To Yielding 1/14; 12 Nov Thurles (IRE) Chase 18f Good 2/12 fig 112
    DATA for: Best recent form figure 112, 12 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +6.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Courtbrack Boy (hrs_54644541) | 6yo G | 154lb | OR 106 | draw 0 | jockey John Shinnick | trainer Terence O'Brien (14d 0/3) | headgear h | last run 26 days | form 2142-1 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 5.70
    comment: Winner last time out and twice successful in his last five starts, with a second two starts back, so the form reads well, and he has run over today's trip and going.
    DATA: model 10.2% | style Leader (led 43% of runs) | runs in data 5 | last 3: 26 Mar Clonmel Hurdle 18.9f Soft 4/16; 19 Apr Tramore Chase 15.5f Yielding 2/10; 5 Nov Clonmel (IRE) Chase 17f Good To Yielding 1/15 fig 103
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Moylussa (hrs_39826934) | 7yo G | 156lb | OR 108 | draw 0 | jockey Daniel King | trainer Maike Magnussen (14d 0/0) | headgear v (1st time) | last run 23 days | form 332623 | MARKET 12.9% | 09:00 median 5.50 | Matchbook 7.80
    comment: Moylussa arrives in solid shape, third last time out and second two starts back, though he is yet to win in his last six outings.
    DATA: model 11.7% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 24 Sep Listowel Hurdle 20f Good 6/15; 11 Oct Cork Chase 17.6f Good 2/7; 8 Nov Naas (IRE) Chase 20f Good To Yielding 3/9 fig 107
    DATA for: Best recent form figure 107, 7 lb above field average; Good recent finishing positions; First-time headgear
- Rightfolksplease (hrs_34153595) | 8yo G | 149lb | OR 101 | draw 0 | jockey Donagh Meyler | trainer Declan Queally (14d 0/4) | headgear tp | last run 17 days | form 0/2114 | MARKET 11.9% | 09:00 median 5.50 | Matchbook 9.00
    comment: Rightfolksplease won two and three starts back before a fourth last time out, and he's fresh enough after 17 days with experience of today's trip and going.
    DATA: model 9.8% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 8 Aug Wexford Chase 15.5f Good 1/6; 13 Aug Tramore Hurdle 16f Good 1/6; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 4/15 fig 104
    DATA for: Best recent form figure 104, 4 lb above field average; Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
- Space Warrior (hrs_41013952) | 5yo G | 140lb | OR 90 | draw 0 | jockey Sean Cleary-Farrell(7) | trainer Thomas Mullins (14d 1/6) | headgear - | last run 19 days | form 996676 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 12.00
    comment: Space Warrior is winless in his last six, finishing sixth last time out and no better than sixth in that spell, so he is hard to fancy at 140 lb.
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 9 | last 3: 13 Oct Punchestown Hurdle 23.4f Good 6/18; 25 Oct Galway (IRE) Hurdle 16f Soft 7/8 fig 84; 12 Nov Thurles (IRE) Chase 18f Good 6/10 fig 90
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 90, 10 lb below field average; Official rating 90, 16 lb below field average; Poor recent finishing positions
- Onlymammycanloveme (hrs_41597199) | 7yo G | 166lb | OR 118 | draw 0 | jockey J. J. Slevin | trainer Seamus Neville (14d 0/4) | headgear - | last run 217 days | form P2118- | MARKET 7.7% | 09:00 median 11.00 | Matchbook 11.50
    comment: Won two starts back and three starts back, with a second four starts back, so this gelding's form reads strongly despite an eighth last time out.
    DATA: model 9.6% | style Held up (led 3% of runs) | runs in data 6 | last 3: 19 Mar Cork Hurdle 20f Yielding 1/18; 5 Apr Cork Hurdle 24.1f Yielding 1/16; 28 Apr Punchestown Hurdle 19.4f Yielding 8/24
    DATA for: Official rating 118, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 12 lb more than average; Returns from a 217-day break; Pulled up in 1 of its last 5 jumps runs
- Haveigotnewsforyou (hrs_40493803) | 7yo G | 162lb | OR 114 | draw 0 | jockey Simon Torrens | trainer C A Murphy (14d 0/13) | headgear - | last run 176 days | form 1/9U-4 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 19.00
    comment: The main risk is a 176-day absence, plus 162 lb on his back.
    DATA: model 3.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Jan Gowran Park Chase 20f Heavy 9/9; 3 Mar Leopardstown Chase 21.5f Soft UR/9; 8 Jun Roscommon Chase 16.5f Yielding To Soft 4/8
    DATA for: Official rating 114, 8 lb above field average
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Carries 8 lb more than average; Returns from a 176-day break; Fell or unseated in 1 of its last 3 jumps runs
- Piccolo Player (hrs_58347555) | 5yo G | 146lb | OR 98 | draw 0 | jockey Peter Smithers(5) | trainer John Patrick Ryan (14d 0/7) | headgear - | last run 37 days | form 633458 | MARKET 4.3% | 09:00 median 19.00 | Matchbook 21.00
    comment: Piccolo Player was eighth last time out after a fifth two starts back, though he has finished third, four starts back, and third again, five starts back, and he has run over today's trip and going.
    DATA: model 4.6% | style Held up (led 3% of runs) | runs in data 12 | last 3: 31 Aug Downpatrick Chase 17.8f Good 4/6; 11 Oct Cork Chase 17.6f Good 5/8; 25 Oct Galway (IRE) Chase 18f Soft To Heavy 8/13 fig 86
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 86, 14 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 98, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Is Charlie Around (hrs_47313994) | 7yo G | 154lb | OR 106 | draw 0 | jockey Ricky Doyle | trainer Eamon Courtney (14d 0/2) | headgear t | last run 243 days | form 23F26- | MARKET 3.9% | 09:00 median 19.00 | Matchbook 26.00
    DATA: model 7.8% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 26 Feb Clonmel Hurdle 16.3f Heavy F/8; 26 Mar Clonmel Chase 16f Soft 2/8; 2 Apr Clonmel Chase 23.2f Soft 6/14
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Returns from a 243-day break; Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Trasna Na Pairce (hrs_37488885) | 7yo G | 163lb | OR 115 | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 5/41) | headgear - | last run 114 days | form -52744 | MARKET 3.6% | 09:00 median 17.00 | Matchbook 34.00
    comment: Trasna Na Pairce has been consistent, with a fourth last time out, another fourth two starts back and a second four starts back, and he has run over today's trip before.
    DATA: model 5.8% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 30 Jun Wexford Chase 16f Good 7/13; 22 Jul Wexford Chase 15.5f Good 4/7; 9 Aug Downpatrick Hurdle 17.8f Good 4/5
    DATA for: Official rating 115, 9 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 114-day break; Race comments mention jumping mistakes in 2 of its last 5 runs
- Miss Pronunciation (hrs_28191156) | 9yo M | 162lb | OR 114 | draw 0 | jockey Aidan Kelly | trainer Padraig Roche (14d 0/5) | headgear t | last run 254 days | form 34P44- | MARKET 3.2% | 09:00 median 17.00 | Matchbook 42.00
    DATA: model 6.6% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 14 Jan Fairyhouse Chase 21.7f Yielding PU/9; 4 Feb Punchestown Chase 22.2f Soft To Heavy 4/7; 22 Mar Limerick Chase 19.5f Soft To Heavy 4/8
    DATA for: Official rating 114, 8 lb above field average
    DATA against: Carries 8 lb more than average; Returns from a 254-day break; Pulled up in 1 of its last 3 jumps runs
- Danny The Champ (hrs_52297854) | 5yo G | 144lb | OR 96 | draw 0 | jockey Conor Stone-Walsh | trainer John McConnell (14d 0/18) | headgear - | last run 233 days | form 09093- | MARKET 2.7% | 09:00 median 29.00 | Matchbook 36.00
    comment: Without a win in his last five outings and returning after 233 days off, Danny The Champ is hard to fancy, with a ninth and another unplaced run before last time's third.
    DATA: model 3.6% | style Held up (led 3% of runs) | runs in data 4 | last 3: 12 Jan Punchestown Hurdle 19.3f Soft To Heavy 15/16; 2 Mar Leopardstown Hurdle 18.3f Soft To Heavy 9/18; 12 Apr Down Royal Hurdle 22f Good 3/10
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 96, 10 lb below field average; Trainer 0 wins from 18 runs, last 14 days; Returns from a 233-day break; First run over fences in our data
- Ballybrittas (hrs_34373731) | 7yo G | 151lb | OR 103 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 1/30) | headgear p | last run 58 days | form -51388 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 38.00
    comment: Ballybrittas has run over today's trip and on the going, and won four starts back, but he has finished eighth in each of his last two and returns after 58 days off. A stable going 1 from 30 and 151 lb on his back add to the task.
    DATA: model 6.4% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 8 Aug Wexford Chase 15.5f Good 3/6; 11 Sep Ballinrobe Chase 17.2f Good To Yielding 8/16; 4 Oct Killarney Chase 17f Good To Yielding 8/10
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Mags Nelson (hrs_40920208) | 7yo G | 151lb | OR 103 | draw 0 | jockey Jordan Gainford | trainer Ross O'Sullivan (14d 1/23) | headgear - | last run 19 days | form 83-440 | MARKET 2.0% | 09:00 median 29.00 | Matchbook 80.00
    comment: Without a win in his last five, Mags Nelson was unplaced last time out and has finished fourth twice since a third four starts back, so he is hard to fancy at 151 lb from a yard going 1/23 lately. Only a fairly fresh 19 days off and a mark of 103 offer any comfort.
    DATA: model 3.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 30 Sep Sligo Chase 25.8f Good 4/8; 14 Oct Punchestown (IRE) Chase 21.5f Good 4/8 fig 96; 12 Nov Thurles (IRE) Chase 18f Good 11/12
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Last-run finishing speed -2.3% vs that field (faded)

## 3:35 Clonmel | race_id rac_32306199692 | William Hill Challenge Series Beginners Steeplechase
Chase |  | 2m61y | going Yielding To Soft | Turf | 18 runners | rating band - | age 4yo+
DATA pace: Strong pace - 5 habitual front-runners (Kir, Straight John, Strutter, Baymount, Kentucky Beach). A contested lead should set things up for horses coming from behind.
- The Store Boy (hrs_51832326) | 6yo G | 166lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 5/41) | headgear t | last run 27 days | form F2-132 | MARKET 24.5% | 09:00 median 2.63 | Matchbook 3.60
    comment: The Store Boy booked a second last time out, with a third before that and a win three starts back, so he arrives in sound form after 27 days off, and he has run over today's trip.
    DATA: model 6.2% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 26 May Ballinrobe Hurdle 16.1f Good 1/15; 6 Jul Roscommon Hurdle 15.9f Good 3/6; 4 Nov Wexford (IRE) Chase 15.5f Yielding 2/9 fig 120
    DATA for: Best recent form figure 120, 13 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Straight John (hrs_51186009) | 5yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 9/77) | headgear t | last run 52 days | form 2137-P | MARKET 10.7% | 09:00 median 7.00 | Matchbook 7.60
    comment: Straight John was pulled up last time out and has been off for 52 days, but he has a win four starts back and a third three starts back, and has run over today's trip and going before.
    DATA: model 6.3% | style Leader (led 23% of runs) | runs in data 5 | last 3: 4 Mar Naas Hurdle 16f Soft To Heavy 3/7; 29 Apr Punchestown Hurdle 19.3f Yielding 7/24; 10 Oct Fairyhouse Chase 21.2f Good PU/6
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Kir (hrs_39431777) | 6yo G | 166lb | OR - | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 5/41) | headgear - | last run 37 days | form P369-2 | MARKET 9.9% | 09:00 median 7.50 | Matchbook 8.00
    comment: Kir turned in a second last time out after a ninth and a sixth, and he has run over today's trip and going before.
    DATA: model 5.0% | style Leader (led 38% of runs) | runs in data 3 | last 3: 15 Feb Punchestown Hurdle 22.7f Heavy 6/10; 19 Mar Cork Hurdle 24.2f Yielding 9/10; 25 Oct Wexford (IRE) Chase 19.5f Soft 2/13 fig 112
    DATA for: Best recent form figure 112, 5 lb above field average
    DATA against: Pace: likely to be taken on for the lead
- Grey Jude (hrs_50875181) | 5yo G | 166lb | OR - | draw 0 | jockey  | trainer Connor King (14d 0/0) | headgear - | last run 216 days | form 21229- | MARKET 8.7% | 09:00 median 8.50 | Matchbook 9.40
    DATA: model 6.6% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 7 Feb Naas Hurdle 18.5f Soft To Heavy 2/5; 2 Mar Leopardstown Hurdle 16f Soft To Heavy 2/6; 29 Apr Punchestown Hurdle 19.3f Yielding 9/14
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -9.8% vs that field (faded); Returns from a 216-day break; First run over fences in our data
- The Nagger Reidy (hrs_35446327) | 7yo G | 166lb | OR - | draw 0 | jockey Brian Hayes | trainer S G Carey (14d 1/3) | headgear - | last run 23 days | form 2160-0 | MARKET 6.9% | 09:00 median 9.00 | Matchbook 14.50
    comment: The Nagger Reidy won four starts back and was second five starts back, but he has been unplaced in his last two runs, which tempers the case.
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 17 Jan Navan Hurdle 20.2f Soft To Heavy 6/13; 8 Mar Naas Hurdle 19f Soft To Heavy 11/17; 8 Nov Naas (IRE) Hurdle 20f Good To Yielding 10/20 fig 115
    DATA for: Best recent form figure 115, 8 lb above field average
    DATA against: Poor recent finishing positions; First run over fences in our data
- Collaborative (hrs_32808895) | 6yo G | 166lb | OR - | draw 0 | jockey Phillip Enright | trainer Oliver McKiernan (14d 0/5) | headgear b | last run 190 days | form 2243-4 | MARKET 4.5% | 09:00 median 15.00 | Matchbook 19.00
    comment: Consistent sort who has finished in the first four in each of his last five starts, including a second five starts back, and he has run over today's trip and going before.
    DATA: model 6.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 22 Feb Naas Hurdle 15.5f Heavy 4/16; 16 Apr Limerick Hurdle 21.5f Soft To Heavy 3/8; 25 May Ballinrobe Hurdle 22.5f Good 4/16
    DATA for: Last-run finishing speed +6.2% vs that field (finished strongly)
    DATA against: Returns from a 190-day break; Race comments mention jumping mistakes in 2 of its last 3 runs; First run over fences in our data
- Found A Diamond (hrs_47345172) | 6yo G | 166lb | OR 114 | draw 0 | jockey Shane Markey(7) | trainer Ross O'Sullivan (14d 1/23) | headgear - | last run 241 days | form 51334- | MARKET 4.4% | 09:00 median 17.00 | Matchbook 18.50
    comment: Found A Diamond was fourth last time out, with a third two starts back and another third three starts back, and he has run over today's trip and on the going before. Against that, he's been off 241 days, carries 166 lb, and has a trainer going 1/23 lately.
    DATA: model 10.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 Jan Fairyhouse Hurdle 24f Yielding 3/9; 14 Feb Haydock Hurdle 24.3f Good To Soft 3/13; 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft 4/20
    DATA for: Good recent finishing positions
    DATA against: Returns from a 241-day break; First run over fences in our data
- Ifallgoeswell (hrs_45887814) | 6yo G | 166lb | OR - | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/6) | headgear - | last run 22 days | form 3517-4 | MARKET 4.3% | 09:00 median 15.00 | Matchbook 23.00
    comment: Fourth last time out, 22 days ago, and a winner three starts back, Ifallgoeswell has run over today's trip and is fresh enough, but a seventh two starts back and top weight-type burden of 166 lb temper the appeal.
    DATA: model 4.0% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 10 Apr Wexford Hurdle 20f Good To Yielding 1/8; 29 Apr Punchestown Hurdle 19.3f Yielding 7/14; 9 Nov Punchestown (IRE) Chase 16.5f Good To Yielding 4/7 fig 103
    DATA for: Has won at this trip or further
- Bulgaden Castle (hrs_50433124) | 5yo G | 166lb | OR - | draw 0 | jockey  | trainer P. J. Rothwell (14d 1/30) | headgear - | last run 37 days | form 3222-5 | MARKET 4.1% | 09:00 median 17.00 | Matchbook 21.00
    comment: Bulgaden Castle is yet to win in his last five starts, though three seconds and a third in that run show he gets close, and he has run over today's trip and going.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Feb Punchestown Hurdle 16.7f Soft 2/16; 7 Mar Gowran Park Hurdle 16.2f Heavy 2/18; 25 Oct Galway (IRE) Hurdle 21.5f Soft 5/12 fig 101
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 101, 6 lb below field average; First run over fences in our data
- Strutter (hrs_34788880) | 7yo G | 166lb | OR - | draw 0 | jockey J. J. Slevin | trainer Joseph Patrick O'Brien (14d 3/35) | headgear - | last run 247 days | form 11/7P- | MARKET 3.6% | 09:00 median 19.00 | Matchbook 24.00
    comment: Strutter won twice in his last four starts, a winner three starts back and four starts back, but he was pulled up last time out, after a seventh two starts back, and returns from 247 days off carrying 166 lb.
    DATA: model 4.0% | style Leader (led 38% of runs) | runs in data 2 | last 3: 3 Mar Leopardstown Chase 21.5f Soft 7/9; 29 Mar Downpatrick Chase 19.5f Yielding To Soft PU/9
    DATA against: Returns from a 247-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Pace: likely to be taken on for the lead
- Oaks Soldier (hrs_51865961) | 6yo G | 166lb | OR - | draw 0 | jockey Ricky Doyle | trainer Eamon Courtney (14d 0/2) | headgear - | last run 27 days | form 8421-7 | MARKET 3.2% | 09:00 median 19.00 | Matchbook 34.00
    comment: In his favour, he won two starts back, a second followed three starts back, and he has run over today's trip and going.
    DATA: model 4.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 5 Mar Thurles Hurdle 22.9f Soft 2/13; 6 Apr Cork Hurdle 23.2f Good To Yielding 1/13; 4 Nov Wexford (IRE) Chase 15.5f Yielding 7/9 fig 106
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -2.0% vs that field (faded)
- Icare d'Aubrelle (hrs_28916538) | 8yo G | 166lb | OR 112 | draw 0 | jockey Daniel King | trainer Thomas Cooper (14d 0/0) | headgear h | last run 247 days | form 9P4P4- | MARKET 3.1% | 09:00 median 21.00 | Matchbook 32.00
    DATA: model 6.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 1 Jan Tramore Hurdle 16.8f Soft PU/10; 29 Mar Downpatrick Chase 19.5f Yielding To Soft 4/9
    DATA against: Returns from a 247-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Welluknow (hrs_50935983) | 7yo G | 166lb | OR - | draw 0 | jockey Keith Donoghue | trainer M A Molloy (14d 0/2) | headgear - | last run 259 days | form 31010- | MARKET 3.1% | 09:00 median 21.00 | Matchbook 34.00
    comment: Welluknow returns after 259 days off and was unplaced last time out, which makes him hard to fancy, though he won two starts back and four starts back, and has run over today's trip and going.
    DATA: model 4.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 15 Jan Fairyhouse Hurdle 20f Soft 1/5; 17 Mar Down Royal Hurdle 20.4f Good To Yielding 13/19
    DATA for: Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Last-run finishing speed -4.0% vs that field (faded); Returns from a 259-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Ring Of Kerry (hrs_51123828) | 6yo G | 166lb | OR - | draw 0 | jockey Danny Gilligan | trainer Cian Collins (14d 2/11) | headgear t | last run 53 days | form 9013-5 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 48.00
    comment: Ring Of Kerry is hard to fancy after 53 days off, with a fifth last time out and only one win in his last five starts, a first-placed run three starts back. He has run over today's trip and was third two starts back, but 166 lb is a hefty burden.
    DATA: model 4.3% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 9 Oct Downpatrick Chase 19.5f Good 5/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Kentucky Beach (hrs_39996523) | 6yo G | 166lb | OR - | draw 0 | jockey  | trainer P. J. Rothwell (14d 1/30) | headgear t | last run 27 days | form 263P-6 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 55.00
    comment: Kentucky Beach is yet to win in his last five, though a third three starts back and a second five starts back show he can go close, and he has run over today's trip and going. A sixth last time out, a pulled up before that, 166 lb and a stable out of form hold him back.
    DATA: model 5.2% | style Leader (led 43% of runs) | runs in data 4 | last 3: 6 Apr Fairyhouse Hurdle 16f Yielding To Soft 3/21; 19 Apr Tramore Hurdle 16f Yielding PU/15; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 6/8 fig 92
    DATA against: Best recent form figure 92, 15 lb below field average; Last-run finishing speed -4.2% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs; First run over fences in our data; Pace: likely to be taken on for the lead
- Baymount (hrs_59928099) | 5yo M | 159lb | OR - | draw 0 | jockey Danny Mullins | trainer Anthony Mullins (14d 0/1) | headgear - | last run 18 days | form 342149 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 44.00
    comment: Baymount was beaten into ninth last time out, and she has only a fourth two starts back since a win three starts back, so it is hard to fancy her under 159 lb.
    DATA: model 5.6% | style Leader (led 79% of runs) | runs in data 8 | last 3: 8 Oct Tramore Hurdle 20.3f Yielding 1/7; 25 Oct Wexford (IRE) Hurdle 20.5f Soft 4/7 fig 93; 13 Nov Cheltenham Hurdle 16.5f Good 9/16 fig 104
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 4 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs; First run over fences in our data; Pace: likely to be taken on for the lead
- Something Noble (hrs_45887492) | 4yo G | 160lb | OR - | draw 0 | jockey Eoghan Finegan(5) | trainer Ciaran Murphy (14d 0/8) | headgear - | last run 184 days | form 1510-P | MARKET 1.7% | 09:00 median 41.00 | Matchbook 60.00
    comment: Something Noble won twice in his last five starts, including a win three starts back, and has run over today's trip and going before, but he was pulled up last time out and returns after 184 days off.
    DATA: model 2.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Mar Limerick Hurdle 16.2f Soft To Heavy 1/13; 18 Apr Bellewstown Hurdle 17.1f Yielding 10/12; 31 May Kilbeggan Chase 20.4f Good To Yielding PU/10
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Returns from a 184-day break; Pulled up in 1 of its last 3 jumps runs
- King In Love (hrs_38884790) | 6yo G | 166lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Sean Aherne (14d 0/2) | headgear - | last run 37 days | form 350-78 | MARKET 1.3% | 09:00 median 67.00 | Matchbook 65.00
    comment: King In Love is winless in his last five, beaten into eighth last time out and a seventh two starts back, so he is hard to fancy; he has run over today's trip and going, and a third five starts back is his best finish.
    DATA: model 2.6% | style Held up (led 3% of runs) | runs in data 4 | last 3: 8 Mar Naas Hurdle 19f Soft To Heavy 16/17; 11 May Killarney Hurdle 20.2f Good To Yielding 7/12; 25 Oct Wexford (IRE) Chase 19.5f Soft 8/13
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Poor recent finishing positions
