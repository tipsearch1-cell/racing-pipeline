# Card review packet: Thurles, 2026-12-03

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
{"meeting": "thurles", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:30 Thurles | race_id rac_32306273298 | Thurles Racecourse Beginners Steeplechase
Chase |  | 2m2f65y | going Good To Yielding | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Parnell Street, Time Is A Thief, Mode Avion). A contested lead should set things up for horses coming from behind.
- Poniros (hrs_37407377) | 5yo G | 166lb | OR - | draw 0 | jockey Paul Townend | trainer Mr W. P. Mullins (14d 18/69) | headgear - | last run 268 days | form 12/36- | MARKET 39.5% | 09:00 median 2.10 | Matchbook 2.46
    comment: Poniros followed up a winning run four starts back with a second, three starts back, then a third, two starts back, before a sixth last time out, and he returns after 268 days off.
    DATA: model 5.1% | style Unknown | runs in data 2 | last 3: 1 Feb Leopardstown Hurdle 16f Heavy 3/5; 10 Mar Cheltenham Hurdle 16.4f Good To Soft 6/9
    DATA for: Trainer 26% wins (18/69), last 14 days
    DATA against: Returns from a 268-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Le Divin Enfant (hrs_46045398) | 5yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer Mr W. P. Mullins (14d 18/69) | headgear - | last run 305 days | form 4/146- | MARKET 25.4% | 09:00 median 3.25 | Matchbook 3.65
    comment: Le Divin Enfant bagged a win three starts back and was a fourth two runs ago before a sixth last time out, though his 305-day absence raises fitness questions.
    DATA: model 11.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 1 Feb Leopardstown Hurdle 16f Heavy 6/12
    DATA for: Trainer 26% wins (18/69), last 14 days
    DATA against: Returns from a 305-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Le Labo (hrs_50465800) | 6yo G | 166lb | OR - | draw 0 | jockey Mr J L Gleeson | trainer Joseph Patrick O'Brien (14d 3/32) | headgear - | last run 219 days | form /UF13- | MARKET 14.8% | 09:00 median 5.00 | Matchbook 7.00
    comment: The main risk is a 219-day absence, with 166 lb to carry.
    DATA: model 9.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 8 Mar Naas Hurdle 16.4f Soft To Heavy 1/5; 28 Apr Punchestown Hurdle 16.6f Yielding 3/8
    DATA for: Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Returns from a 219-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Free Spirit (hrs_46450145) | 5yo G | 166lb | OR - | draw 0 | jockey Danny Mullins | trainer Mr W. P. Mullins (14d 18/69) | headgear - | last run 219 days | form /1308- | MARKET 8.9% | 09:00 median 8.50 | Matchbook 11.50
    comment: Free Spirit won four starts back and was third three starts back, so the ability is there, and the yard's 18 winners from 69 in the last 14 days suggest he's in good hands. The main risk is a 219-day absence plus an eighth last time out, with 166 lb to carry.
    DATA: model 3.9% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 11 Jan Punchestown Hurdle 16.6f Soft 3/3; 11 Mar Cheltenham Hurdle 21f Good 14/21; 28 Apr Punchestown Hurdle 16.6f Yielding 8/8
    DATA for: Trainer 26% wins (18/69), last 14 days
    DATA against: Last-run finishing speed -3.8% vs that field (faded); Returns from a 219-day break; First run over fences in our data
- Mode Avion (hrs_58596629) | 4yo G | 160lb | OR 126 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/77) | headgear t | last run 29 days | form 60-623 | MARKET 5.3% | 09:00 median 17.00 | Matchbook 17.50
    comment: The risk is that he's yet to win in his last five starts, with 160 lb to carry.
    DATA: model 25.9% | style Leader (led 43% of runs) | runs in data 8 | last 3: 7 Aug Wexford Hurdle 16.8f Good 6/8; 30 Sep Sligo Chase 17.7f Good 2/4; 4 Nov Wexford (IRE) Chase 15.5f Yielding 3/9 fig 113
    DATA for: Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Parnell Street (hrs_48290627) | 6yo G | 166lb | OR - | draw 0 | jockey Mr A P Ryan(3) | trainer A. Slattery (14d 0/12) | headgear - | last run 25 days | form 3243-4 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 48.00
    comment: Parnell Street has been consistent without breaking through, finishing fourth last time out, third two starts back and second four starts back, so he's yet to win in his last five.
    DATA: model 4.8% | style Leader (led 23% of runs) | runs in data 4 | last 3: 19 Feb Thurles Hurdle 20.8f Soft To Heavy 4/4; 8 Mar Naas Hurdle 16.4f Soft To Heavy 3/5; 8 Nov Naas (IRE) Chase 16f Good To Yielding 4/8 fig 121
    DATA for: Best recent form figure 121, 8 lb above field average
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Pace: likely to be taken on for the lead
- Time Is A Thief (hrs_39826892) | 6yo G | 166lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/42) | headgear h | last run 19 days | form F1-234 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 75.00
    comment: Time Is A Thief has been fourth last time out, and a third and a second before that, after a winner four starts back, so the form is consistent if sliding.
    DATA: model 13.9% | style Leader (led 63% of runs) | runs in data 4 | last 3: 27 May Wexford Hurdle 17f Good To Yielding 2/7; 4 Oct Killarney Chase 20.8f Good To Yielding 3/4; 14 Nov Navan (IRE) Chase 17f Yielding 4/7
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -2.0% vs that field (faded); Pace: likely to be taken on for the lead
- Malbay Madness (hrs_30096689) | 6yo G | 166lb | OR - | draw 0 | jockey P J O'Hanlon | trainer Dermot A McLoughlin (14d 0/6) | headgear h | last run 19 days | form 181950 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 180.00
    comment: Two wins in his last six starts, including one four starts back, but he's been unplaced last time out and a fifth two starts back, so the form has cooled.
    DATA: model 6.2% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 25 Sep Listowel Hurdle 16f Good To Yielding 9/15; 31 Oct Down Royal (IRE) Hurdle 17f Good 5/12 fig 116; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 12/15 fig 108
    DATA against: First run over fences in our data
- Accustomed (hrs_40786501) | 6yo G | 166lb | OR - | draw 0 | jockey Danny Gilligan | trainer E D Delany (14d 0/0) | headgear - | last run 23 days | form 517939 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 270.00
    comment: Beaten in a ninth last time out and a ninth three starts back, Accustomed looks hard to fancy, with just one win in his last six starts, five runs ago. He has run over today's trip and going, and a third two starts back offers some hope, but 166 lb is a big burden.
    DATA: model 10.1% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 13 Oct Punchestown Hurdle 23.4f Good 9/18; 3 Nov Fairyhouse (IRE) Hurdle 24f Good To Yielding 3/12 fig 100; 10 Nov Fairyhouse (IRE) Chase 20f Good To Yielding 9/9
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 100, 12 lb below field average
- Bloomhill (hrs_29327172) | 9yo G | 166lb | OR - | draw 0 | jockey Sean Cleary-Farrell(7) | trainer Thomas Cleary (14d 0/0) | headgear - | last run 11 days | form PP2-P7 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 1000.00
    comment: Bloomhill is hard to fancy, having finished seventh last time out after pulling up in three of his last five starts, and he is winless in that spell.
    DATA: model 2.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Jan Thurles Chase 24.8f Heavy PU/9
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs; Aged 9, older than most of this field
- Itaintmebabe (hrs_41190240) | 7yo G | 166lb | OR - | draw 0 | jockey Phillip Enright | trainer Joseph M Daly (14d 0/0) | headgear h | last run 87 days | form 75-0PP | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    comment: Itaintmebabe is hard to fancy, pulled up in his last two outings and winless in his last five, with a layoff of 87 days to overcome.
    DATA: model 6.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 14 May Clonmel Hurdle 19.5f Good To Yielding 13/16; 7 Aug Wexford Hurdle 20.2f Good PU/14; 7 Sep Galway Hurdle 22.4f Yielding PU/19
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Poor recent finishing positions; Pulled up in 2 of its last 3 jumps runs; First run over fences in our data

## 12:05 Thurles | race_id rac_32306275235 | Racing Again December 19th Handicap Steeplechase
Chase |  | 2m5f115y | going Good To Yielding | Turf | 19 runners | rating band 0-100 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Depalma, Onefortheditch, Andyourbirdcansing). A contested lead should set things up for horses coming from behind.
- Onefortheditch (hrs_30122974) | 8yo M | 158lb | OR 90 | draw 0 | jockey Conor Smithers(7) | trainer Eamonn Francis Gallagher (14d 1/2) | headgear - | last run 9 days | form 6-5UU1 | MARKET 23.9% | 09:00 median 3.00 | Matchbook 3.60 | CHECK (skip line 2.85)
    comment: The risk is the 158 lb on her back, plus two unseated rides in the two runs before that win.
    DATA: model 3.8% | style Leader (led 23% of runs) | runs in data 8 | last 3: 5 Nov Clonmel (IRE) Chase 17f Good To Yielding UR/15; 12 Nov Thurles (IRE) Chase 21.5f Good UR/15; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 1/10 fig 108
    DATA for: Best recent form figure 108, 20 lb above field average; Recent figures 18 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 2 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Island McCoo (hrs_31287816) | 9yo G | 158lb | OR 90 | draw 0 | jockey Eoin Staples(5) | trainer Donncha Duggan (14d 0/4) | headgear t | last run 21 days | form 845352 | MARKET 10.3% | 09:00 median 7.00 | Matchbook 8.40
    comment: Island McCoo showed his best form last time with a second, following a run of fifths and a third, and he has run over today's trip and going, but he is yet to win in his last six starts.
    DATA: model 8.3% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 30 Sep Sligo Chase 21f Good 3/15; 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 5/16 fig 90; 12 Nov Thurles (IRE) Chase 21.5f Good 2/15 fig 91
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Mister Loolah (hrs_48854001) | 6yo G | 156lb | OR 88 | draw 0 | jockey Luke Burke Ott(7) | trainer Alexander Ott (14d 0/3) | headgear - | last run 11 days | form B-4F36 | MARKET 9.0% | 09:00 median 8.50 | Matchbook 9.00
    DATA: model 3.2% | style Held up (led 4% of runs) | runs in data 6 | last 3: 22 Oct Clonmel (IRE) Chase 21f Good F/15; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 3/21 fig 104; 22 Nov Cork (IRE) Hurdle 17f Soft 6/13
    DATA for: Best recent form figure 104, 16 lb above field average; Recent figures 16 lb above its current mark (looks well handicapped); Pace: a contested lead should suit its hold-up style
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- My Good Pal (hrs_34746621) | 7yo G | 151lb | OR 83 | draw 0 | jockey Mr B M Coonan(7) | trainer Gavin Cromwell (14d 4/49) | headgear tp | last run 30 days | form 852951 | MARKET 7.4% | 09:00 median 9.50 | Matchbook 12.00
    comment: Fresh from a win last time out, My Good Pal has run over today's trip and going and is back after 30 days, but his form before that was patchy, with a fifth and a ninth before the win, and 151 lb is a stiff burden off 83.
    DATA: model 8.2% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 24 Aug Ballinrobe Hurdle 22.3f Good 9/16; 30 Sep Sligo Chase 25.8f Good 5/12; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 1/15 fig 92
    DATA for: Recent figures 9 lb above its current mark (looks well handicapped); Last-run finishing speed +4.4% vs that field (finished strongly)
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Depalma (hrs_38433507) | 7yo G | 166lb | OR 98 | draw 0 | jockey Kevin A Murphy(7) | trainer M K Flannery (14d 0/2) | headgear - | last run 16 days | form 321232 | MARKET 7.2% | 09:00 median 8.50 | Matchbook 13.50
    comment: Depalma has finished in the first three in each of his last six starts, including a second last time out and a win four starts back, and he returns fit after 16 days having run over today's trip and going.
    DATA: model 7.3% | style Leader (led 43% of runs) | runs in data 5 | last 3: 28 Sep Newton Abbot Chase 25.8f Good 2/3; 17 Oct Stratford Chase 22.5f Good 3/4 fig 96; 17 Nov Limerick (IRE) Hurdle 21f Heavy 2/14 fig 101
    DATA for: Best recent form figure 101, 13 lb above field average; Official rating 98, 11 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 11 lb more than average; Pace: likely to be taken on for the lead
- Laska Du Breuil (hrs_52055486) | 5yo G | 162lb | OR 94 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/49) | headgear tb (1st time) | last run 24 days | form -10054 | MARKET 6.5% | 09:00 median 9.50 | Matchbook 15.00
    comment: Laska Du Breuil was fourth last time out and fifth two starts back, a solid enough profile, and he has run over today's trip and going before, but his only win in the last five came five starts back.
    DATA: model 4.3% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 16/20; 8 Oct Tramore Chase 20.4f Yielding 5/12; 9 Nov Punchestown (IRE) Chase 24.5f Good To Yielding 4/12 fig 92
    DATA for: Official rating 94, 7 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Orlando Spirit (hrs_412672925) | 6yo G | 153lb | OR 85 | draw 0 | jockey Sean O'Keeffe | trainer Paul Power (14d 0/1) | headgear - | last run 204 days | form 0238-4 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 17.50
    comment: Orlando Spirit is winless in his last five and returns after 204 days off, which makes him hard to fancy, though a fourth last time out, a third three starts back and a second four starts back show he can get involved.
    DATA: model 9.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 19 Mar Cork Hurdle 17.1f Yielding 3/22; 16 Apr Limerick Hurdle 19.3f Soft To Heavy 8/14; 13 May Punchestown Hurdle 24f Good To Yielding 4/18
    DATA for: Last-run finishing speed +6.8% vs that field (finished strongly); Pace: a contested lead should suit its hold-up style
    DATA against: Returns from a 204-day break; First run over fences in our data
- Snow Punt (hrs_29621851) | 9yo G | 166lb | OR 98 | draw 0 | jockey Philip Byrnes | trainer Brendan Maurice Walsh (14d 0/4) | headgear t | last run 196 days | form P223-6 | MARKET 4.4% | 09:00 median 12.00 | Matchbook 28.00
    comment: Snow Punt is yet to win in his last five starts but has two seconds and a third in that run, though he was sixth last time out and returns after 196 days off.
    DATA: model 11.1% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 2 Apr Clonmel Chase 23.2f Soft 2/14; 12 Apr Down Royal Chase 26.2f Good 3/15; 21 May Limerick Chase 22.7f Good 6/12
    DATA for: Official rating 98, 11 lb above field average; Good recent finishing positions
    DATA against: Carries 11 lb more than average; Returns from a 196-day break; Pulled up in 1 of its last 5 jumps runs
- Doyen Wolf (hrs_21327656) | 10yo G | 150lb | OR 82 | draw 0 | jockey Danny Gilligan | trainer J. R. Finn (14d 0/1) | headgear - | last run 121 days | form 50P-38 | MARKET 4.3% | 09:00 median 11.00 | Matchbook 38.00
    comment: Winless in his last five and beaten into eighth last time out, Doyen Wolf is hard to fancy after 121 days off and with 150 lb to carry. A third two starts back and previous experience on today's going are the best of it.
    DATA: model 5.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 15 Jan Fairyhouse Hurdle 20f Soft PU/15; 12 May Sligo Hurdle 20f Good 3/16; 4 Aug Roscommon Chase 21.6f Yielding To Soft 8/13
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Last-run finishing speed -4.7% vs that field (faded); Returns from a 121-day break; Pulled up in 1 of its last 3 jumps runs
- Miss Lia (hrs_40352319) | 6yo M | 155lb | OR 87 | draw 0 | jockey Shane O'Callaghan(3) | trainer P. J. Rothwell (14d 1/29) | headgear p | last run 9 days | form -06754 | MARKET 3.7% | 09:00 median 19.00 | Matchbook 25.00
    comment: Miss Lia is yet to win in her last five starts but has been creeping closer, a fourth last time out after a fifth two starts back, and she is fit enough after just nine days off. She has run over today's trip and going, though 155 lb and a yard managing just one winner from 29 temper enthusiasm.
    DATA: model 3.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 9 Aug Downpatrick Hurdle 21.8f Good 7/10; 28 Sep Roscommon Chase 21.6f Good To Yielding 5/10; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 4/10 fig 81
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 81, 7 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs
- Joe's Turn (hrs_24494680) | 10yo G | 158lb | OR 90 | draw 0 | jockey Phillip Enright | trainer Mark Michael McNiff (14d 0/3) | headgear t | last run 24 days | form -86610 | MARKET 2.5% | 09:00 median 19.00 | Matchbook 60.00
    comment: Joe's Turn won two starts back and has run over today's trip and going, but he was unplaced last time out and carries 158 lb off an official mark of 90.
    DATA: model 6.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 21 Aug Kilbeggan Chase 25.8f Good To Yielding 6/14; 4 Oct Killarney Chase 23.5f Good To Yielding 1/15; 9 Nov Punchestown (IRE) Chase 24.5f Good To Yielding 11/12
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -8.2% vs that field (faded)
- Vroomvroomboo (hrs_38532858) | 8yo M | 145lb | OR 77 | draw 0 | jockey  | trainer James Andrew Fahey (14d 0/0) | headgear tp (1st time) | last run 21 days | form 806686 | MARKET 2.5% | 09:00 median 23.00 | Matchbook 50.00
    comment: Winless in her last six, Vroomvroomboo has finished sixth, eighth, sixth, sixth, unplaced and eighth, so it is hard to fancy her under 145 lb. She has run over today's trip and going and is fit enough after 21 days, but nothing suggests a step up.
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 9 Oct Downpatrick Hurdle 21.8f Good 6/14; 3 Nov Fairyhouse (IRE) Hurdle 24f Good To Yielding 8/12 fig 74; 12 Nov Thurles (IRE) Chase 21.5f Good 6/15 fig 71
    DATA for: Carries 10 lb less than average; First-time headgear
    DATA against: Best recent form figure 74, 14 lb below field average; Official rating 77, 10 lb below field average; Poor recent finishing positions
- Rockstown Girl (hrs_30865527) | 8yo M | 166lb | OR 98 | draw 0 | jockey  | trainer A. McCann (14d 0/8) | headgear tb | last run 25 days | form 6742P4 | MARKET 2.4% | 09:00 median 19.00 | Matchbook 65.00
    comment: The risk is 166 lb on her back and no win in her last six.
    DATA: model 2.6% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 9 Oct Downpatrick Chase 19.5f Good 2/8; 22 Oct Clonmel (IRE) Chase 21f Good PU/15; 8 Nov Naas (IRE) Chase 16f Good To Yielding 4/4
    DATA for: Official rating 98, 11 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 11 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Mastermind (hrs_10051468) | 12yo G | 140lb | OR 72 | draw 0 | jockey  | trainer Ms Helen P Markham (14d 0/1) | headgear - | last run 24 days | form 01-639 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 46.00
    comment: Mastermind was only ninth last time out, having been a third two starts back and a winner four starts back, and he is hard to fancy off 140 lb.
    DATA: model 2.9% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 8 May Downpatrick Chase 23.7f Good 6/11; 9 Oct Downpatrick Chase 23.7f Good 3/14; 9 Nov Punchestown (IRE) Chase 24.5f Good To Yielding 9/12 fig 65
    DATA for: Has won at this trip or further; Carries 15 lb less than average
    DATA against: Best recent form figure 65, 23 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 72, 15 lb below field average; Aged 12, older than most of this field
- Andyourbirdcansing (hrs_35828023) | 8yo M | 157lb | OR 89 | draw 0 | jockey Alan O'Sullivan(5) | trainer John Patrick Ryan (14d 0/10) | headgear - | last run 7 days | form 001770 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 48.00
    comment: Andyourbirdcansing has a win four starts back, but she's been unplaced last time out and a seventh in each of the two runs before, so the form is drifting.
    DATA: model 3.8% | style Leader (led 29% of runs) | runs in data 10 | last 3: 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 7/13; 3 Nov Fairyhouse (IRE) Chase 24.5f Good To Yielding 7/7 fig 82; 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 10/18
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 82, 6 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -4.7% vs that field (faded); Poor recent finishing positions; Pace: likely to be taken on for the lead
- Futurum Regem (hrs_14995246) | 10yo G | 145lb | OR 77 | draw 0 | jockey Patrick M O'Brien(5) | trainer Hugh Paul Finegan (14d 0/1) | headgear b | last run 14 days | form 578-80 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 44.00
    comment: Futurum Regem has been well beaten lately, unplaced last time out and an eighth two starts back, yet he is fresh enough after 14 days and has run over today's trip and going.
    DATA: model 2.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 10 Nov Fairyhouse (IRE) Hurdle 20.5f Good To Yielding 8/11 fig 83; 19 Nov Thurles (IRE) Hurdle 20f Good 10/13 fig 88
    DATA for: Recent figures 11 lb above its current mark (looks well handicapped); Carries 10 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 77, 10 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Zolpharine (hrs_34253730) | 8yo G | 152lb | OR 84 | draw 0 | jockey Daniel King | trainer John Patrick Ryan (14d 0/10) | headgear t | last run 16 days | form 057P2P | MARKET 2.0% | 09:00 median 29.00 | Matchbook 55.00
    comment: Pulled up last time out and again three starts back, Zolpharine is hard to fancy, though he was second two starts back and has run over today's trip and going before, returning after 16 days.
    DATA: model 3.7% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 22 Oct Clonmel (IRE) Chase 21f Good PU/15; 5 Nov Clonmel (IRE) Chase 17f Good To Yielding 2/15 fig 85; 17 Nov Limerick (IRE) Hurdle 21f Heavy PU/10
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- St Anthonys Corner (hrs_41598067) | 6yo M | 146lb | OR 78 | draw 0 | jockey Simon Torrens | trainer Norman Lee (14d 0/1) | headgear b | last run 16 days | form 00-P06 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 95.00
    comment: St Anthonys Corner was sixth last time out just 16 days ago, but she is winless in her last five starts and was pulled up three starts back.
    DATA: model 1.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 11 Sep Ballinrobe Hurdle 21.9f Good To Yielding PU/11; 4 Oct Killarney Hurdle 17f Good 16/16; 17 Nov Limerick (IRE) Hurdle 16f Heavy 6/9
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 78, 9 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs; First run over fences in our data
- How Decc (hrs_29327123) | 8yo G | 152lb | OR 84 | draw 0 | jockey Philip Donovan | trainer James Andrew Fahey (14d 0/0) | headgear t | last run 14 days | form /P-400 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 100.00
    comment: He has run over today's trip and going, and 14 days since his last run keeps him fit, but 152 lb is a burden.
    DATA: model 7.8% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 13 Oct Punchestown Hurdle 20f Good 4/17; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 13/22 fig 69; 19 Nov Thurles (IRE) Hurdle 16f Good 10/12 fig 82
    DATA against: Best recent form figure 82, 6 lb below field average; Last-run finishing speed -3.3% vs that field (faded); First run over fences in our data

## 12:40 Thurles | race_id rac_32306277172 | Irish Stallion Farms EBF Academy Hurdle
Hurdle |  | 2m4f0y | going Good | Turf | 5 runners | rating band - | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Lakeshore (hrs_17395250691) | 3yo G | 154lb | OR - | draw 0 | jockey Simon Torrens | trainer Mrs J. Harrington (14d 0/5) | headgear - | last run 23 days | form 2 | MARKET 49.0% | 09:00 median 1.83 | Matchbook 1.90
    comment: Lakeshore finished second last time out and returns after 23 days, a fresh enough gap, while having run on today's going before.
    DATA: model 19.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 10 Nov Fairyhouse (IRE) Hurdle 17f Good To Yielding 2/14 fig 76
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Green Heritage (hrs_17393731040) | 3yo G | 154lb | OR - | draw 0 | jockey Jordan Gainford | trainer Cian Collins (14d 2/12) | headgear t | last run 11 days | form 33 | MARKET 22.4% | 09:00 median 3.50 | Matchbook 4.70
    comment: Green Heritage arrives sharp after 11 days off, with a third last time out and another third two starts back, and he has run on today's going before.
    DATA: model 26.8% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 14 Oct Punchestown Hurdle 18.9f Good 3/6; 22 Nov Cork (IRE) Hurdle 17f Soft 3/10 fig 75
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Quatre Saison (hrs_17395252777) | 3yo G | 154lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/77) | headgear - | last run 23 days | form 0 | MARKET 18.5% | 09:00 median 4.50 | Matchbook 5.40
    comment: Lightly raced and unexposed, Quatre Saison was unplaced on his only recent start 23 days ago, so there should be scope for improvement. He is yet to win in that limited form and carries 154 lb.
    DATA: model 10.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 10 Nov Fairyhouse (IRE) Hurdle 17f Good To Yielding 12/14
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Red Acres (hrs_17395861889) | 3yo G | 154lb | OR - | draw 0 | jockey Phillip Enright | trainer Michael Butler (14d 0/0) | headgear - | last run - days | form - | MARKET 5.7% | 09:00 median 19.00 | Matchbook 16.50
    comment: Red Acres is an unraced gelding with no recorded form, so he's wholly unexposed and open to improvement on debut. He carries 154 lb, and the lack of any run to judge leaves plenty of room for progress.
    DATA: model 22.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Cub Fox (hrs_17396358357) | 3yo F | 147lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Ian Patrick Donoghue (14d 0/7) | headgear - | last run - days | form - | MARKET 4.5% | 09:00 median 21.00 | Matchbook 21.00
    comment: Cub Fox is an unexposed debutant with no form to assess, so she is a blank page and open to any amount of improvement. She carries 147 lb on her first start.
    DATA: model 20.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 1:15 Thurles | race_id rac_32306279109 | Thurles Maiden Hurdle
Hurdle |  | 1m7f172y | going Good | Turf | 18 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Whisky Lads (hrs_61911563) | 5yo G | 158lb | OR 113 | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/42) | headgear - | last run 25 days | form 6-32 | MARKET 52.0% | 09:00 median 1.40 | Matchbook 1.68
    DATA: model 23.8% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 22 Feb Naas Hurdle 15.5f Heavy 6/21; 14 Oct Punchestown (IRE) Hurdle 16.5f Good 3/15 fig 96; 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 2/12 fig 106
    DATA for: Best recent form figure 106, 9 lb above field average; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- Low Kick (hrs_50402366) | 5yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/77) | headgear h | last run 25 days | form 3219-4 | MARKET 25.2% | 09:00 median 2.88 | Matchbook 3.50
    DATA: model 8.4% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 22 Feb Naas NH Flat 15.5f Heavy 1/6; 29 Apr Punchestown NH Flat 16.6f Yielding 9/10; 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 4/12 fig 102
    DATA for: Best recent form figure 102, 5 lb above field average; Has won at this trip or further
- Marhaba Ghaiyyath (hrs_47065060) | 4yo G | 166lb | OR - | draw 0 | jockey Mr J L Gleeson | trainer John Joseph Hanlon (14d 0/5) | headgear - | last run 14 days | form 3 | MARKET 8.1% | 09:00 median 7.50 | Matchbook 15.50
    DATA: model 6.1% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 2 May Newmarket Flat 9f Good To Firm 12/12; 30 Jun Musselburgh Flat 8.9f Good 8/9; 19 Nov Thurles (IRE) Hurdle 16f Good 3/12 fig 116
    DATA for: Best recent form figure 116, 19 lb above field average
- Mister Adam (hrs_46697343) | 4yo G | 166lb | OR - | draw 0 | jockey Thomas O'Connor(7) | trainer G. O'Leary (14d 0/7) | headgear - | last run 45 days | form /- | MARKET 2.1% | 09:00 median 29.00 | Matchbook 70.00
    DATA: model 3.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 19 Oct Gowran Park (IRE) Flat 12f Soft 8/14 fig 76
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Khormor Syd (hrs_46077360) | 5yo G | 166lb | OR - | draw 0 | jockey Alan O'Sullivan(5) | trainer Gillian Scott (14d 0/3) | headgear t | last run 44 days | form 6- | MARKET 1.8% | 09:00 median 34.00 | Matchbook 110.00
    DATA: model 11.2% | style Held up (led 3% of runs) | runs in data 6 | last 3: 11 Jun Leopardstown Flat 9f Soft 1/17; 15 Oct Curragh (IRE) Flat 9f Yielding To Soft 7/19 fig 63; 20 Oct Curragh (IRE) Flat 10f Yielding 9/24 fig 57
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Cetshwayo (hrs_17395217315) | 5yo G | 158lb | OR - | draw 0 | jockey  | trainer Mrs Lorna Fowler (14d 0/2) | headgear - | last run 24 days | form 9 | MARKET 1.4% | 09:00 median 48.00 | Matchbook 100.00
    DATA: model 2.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 9/10
    DATA against: Last-run finishing speed -3.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Nothingtodowithyou (hrs_35054740) | 7yo G | 158lb | OR - | draw 0 | jockey Luke Burke Ott(7) | trainer Alexander Ott (14d 0/3) | headgear - | last run 11 days | form 28U/95 | MARKET 1.3% | 09:00 median 41.00 | Matchbook 140.00
    DATA: model 1.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 5 Nov Clonmel (IRE) Hurdle 19.5f Good 9/12; 22 Nov Cork (IRE) Hurdle 17f Soft 5/15 fig 94
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Wungudi (hrs_43164597) | 5yo M | 151lb | OR - | draw 0 | jockey  | trainer David Kenneth Budds (14d 0/1) | headgear ht (1st time) | last run 56 days | form /- | MARKET 1.1% | 09:00 median 51.00 | Matchbook 200.00
    DATA: model 2.8% | style Unknown | runs in data 2 | last 3: 5 Aug Sligo Flat 13.3f Yielding 11/14; 8 Oct Thurles Flat 12.7f Yielding 4/14
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly); First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Alfalfa (hrs_26116748) | 8yo G | 166lb | OR - | draw 0 | jockey Mr D Doyle(5) | trainer Timothy Doyle (14d 0/1) | headgear - | last run 49 days | form /- | MARKET 1.0% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 12.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 27 Sep Curragh Flat 10f Heavy 6/18; 4 Oct Curragh Flat 12f Yielding 3/12; 15 Oct Curragh (IRE) Flat 14f Yielding To Soft 12/21 fig 57
    DATA against: First run over hurdles in our data; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Vlhova (hrs_42226107) | 4yo F | 159lb | OR - | draw 0 | jockey Conor Smithers(7) | trainer G. O'Leary (14d 0/7) | headgear - | last run 44 days | form /- | MARKET 1.0% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 6.8% | style Held up (led 4% of runs) | runs in data 5 | last 3: 21 Sep Listowel Flat 8f Yielding 11/15; 11 Oct Naas Flat 10.7f Soft 11/12; 20 Oct Curragh (IRE) Flat 8f Yielding 6/23 fig 66
    DATA against: Poor recent finishing positions; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Oyster Cottage (hrs_17394381872) | 5yo G | 158lb | OR - | draw 0 | jockey Danny Mullins | trainer John McConnell (14d 0/16) | headgear - | last run 39 days | form F2-0 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 3.7% | style Unknown | runs in data 1 | last 3: 25 Oct Wexford (IRE) Hurdle 17f Soft 12/13
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Eddie The Legend (hrs_17396235283) | 6yo G | 158lb | OR - | draw 0 | jockey  | trainer Barry John Walsh (14d 0/1) | headgear - | last run 32 days | form P-PP5 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 3.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Kaspar Des Bordes (hrs_17394957608) | 6yo G | 158lb | OR - | draw 0 | jockey G B Noonan | trainer Eoin Christopher McCarthy (14d 0/7) | headgear - | last run 11 days | form 34F-6 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 190.00
    DATA: model 2.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 6/15
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sanctity Of Space (hrs_42912408) | 5yo M | 151lb | OR - | draw 0 | jockey Alex Harvey | trainer John McConnell (14d 0/16) | headgear - | last run 18 days | form 70 | MARKET 0.6% | 09:00 median 151.00 | Matchbook 200.00
    DATA: model 2.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 4 Sep Down Royal Flat 18.6f Good 11/13; 25 Oct Galway (IRE) Hurdle 16f Soft 7/8 fig 83; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 13/17 fig 83
    DATA against: Best recent form figure 83, 14 lb below field average; Trainer 0 wins from 16 runs, last 14 days; Poor recent finishing positions
- Eagle Doll (hrs_63650139) | 6yo M | 151lb | OR - | draw 0 | jockey E Walsh | trainer Eoin Christopher McCarthy (14d 0/7) | headgear - | last run 16 days | form P-U96 | MARKET 0.6% | 09:00 median 151.00 | Matchbook 250.00
    DATA: model 1.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 1 Nov Cork (IRE) Hurdle 16f Good To Yielding UR/19; 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 9/12 fig 72; 17 Nov Limerick (IRE) Hurdle 18.5f Heavy 6/14 fig 82
    DATA against: Best recent form figure 82, 15 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Earthsong (hrs_46975124) | 4yo F | 159lb | OR - | draw 0 | jockey Sean Flanagan | trainer Denis Gerard Hogan (14d 1/19) | headgear - | last run 7 days | form 0 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 290.00
    DATA: model 4.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 22 Jun Ballinrobe Flat 13f Yielding 8/8; 12 Oct Roscommon Flat 12.2f Soft 14/16; 26 Nov Thurles (IRE) Hurdle 16f Good 12/17
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Attack Or Defend (hrs_17395462420) | 5yo G | 158lb | OR - | draw 0 | jockey Kieren Buckley | trainer D Broad (14d 0/0) | headgear - | last run 19 days | form F3F-0 | MARKET 0.4% | 09:00 median 126.00 | Matchbook 440.00
    DATA: model 1.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 22/22
    DATA against: Last-run finishing speed -7.7% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Cerulean Summer (hrs_37407944) | 5yo M | 159lb | OR - | draw 0 | jockey John Aherne(7) | trainer Lawrence Walshe (14d 0/1) | headgear tp (1st time) | last run 32 days | form 77P | MARKET 0.4% | 09:00 median 151.00 | Matchbook 400.00
    DATA: model 1.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Oct Killarney Hurdle 17f Good 7/8; 18 Oct Limerick (IRE) Hurdle 16.5f Good To Yielding 7/7; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding PU/19
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs

## 1:50 Thurles | race_id rac_32306281046 | Book Your Christmas Party Here On December 19th Rated Novice Hurdle
Hurdle |  | 1m7f172y | going Good | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Louiescall, Rokanako). A fair, even gallop is most likely.
- Rokanako (hrs_54304558) | 5yo G | 159lb | OR 111 | draw 0 | jockey Cian Quirke | trainer Edward F Power (14d 0/1) | headgear h | last run 28 days | form 225231 | MARKET 16.6% | 09:00 median 5.00 | Matchbook 5.60 | CHECK (skip line 4.75)
    DATA: model 13.2% | style Leader (led 43% of runs) | runs in data 8 | last 3: 11 Oct Cork NH Flat 19f Good 2/7; 30 Oct Down Royal (IRE) NH Flat 17f Good To Yielding 3/8 fig 103; 5 Nov Clonmel (IRE) Hurdle 16.5f Good 1/11 fig 110
    DATA for: Has won at this trip or further; Good recent finishing positions
- Telegram Sam (hrs_62136123) | 4yo G | 159lb | OR 111 | draw 0 | jockey Sean Flanagan | trainer Adrian Murray (14d 0/3) | headgear - | last run 66 days | form P-431 | MARKET 15.7% | 09:00 median 5.00 | Matchbook 6.20
    DATA: model 14.1% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 25 May Ballinrobe NH Flat 16.7f Good 4/11; 3 Sep Kilbeggan Hurdle 16f Good To Yielding 3/14; 28 Sep Roscommon Hurdle 15.6f Good To Yielding 1/13
    DATA for: Last-run finishing speed +5.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Le Roi Du Livet (hrs_52862488) | 5yo G | 164lb | OR 116 | draw 0 | jockey Brian Hayes | trainer Philip Fenton (14d 0/3) | headgear - | last run 29 days | form 47-215 | MARKET 13.8% | 09:00 median 6.50 | Matchbook 6.40
    DATA: model 13.3% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 10 May Cork Hurdle 17.3f Good 2/8; 30 May Tramore Hurdle 16.2f Good To Yielding 1/15; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 5/8 fig 113
    DATA for: Has won at this trip or further; Good recent finishing positions
- Eben Zaabeel (hrs_37192295) | 5yo G | 161lb | OR 113 | draw 0 | jockey Daniel King | trainer A. J. Martin (14d 0/5) | headgear ht | last run 20 days | form 0-120 | MARKET 11.8% | 09:00 median 7.00 | Matchbook 8.00
    DATA: model 5.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 3 Oct Fontwell Hurdle 17.7f Good 2/11; 11 Oct Naas Flat 16f Soft 15/17; 13 Nov Cheltenham Hurdle 16.5f Good 13/16 fig 108
    DATA for: Has won at this trip or further
- Tonightsagoodnight (hrs_17394333894) | 4yo G | 168lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Noel C. Kelly (14d 0/4) | headgear - | last run 41 days | form FS-1 | MARKET 8.5% | 09:00 median 7.00 | Matchbook 16.00
    DATA: model 5.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Oct Sligo (IRE) Hurdle 20.5f Yielding 1/9 fig 108
    DATA for: Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Louiescall (hrs_36416457) | 5yo G | 161lb | OR 113 | draw 0 | jockey Danny Gilligan | trainer David Harry Kelly (14d 0/3) | headgear t (1st time) | last run 63 days | form 928-16 | MARKET 7.9% | 09:00 median 11.00 | Matchbook 11.50
    DATA: model 11.8% | style Leader (led 54% of runs) | runs in data 6 | last 3: 30 Aug Cork Flat 12f Yielding 3/18; 21 Sep Listowel Flat 14.2f Yielding 2/15; 1 Oct Clonmel Hurdle 22.8f Good 6/6
    DATA for: Has won at this trip or further; Good recent finishing positions; First-time headgear
- The Besty Woman (hrs_50667302) | 5yo M | 157lb | OR 109 | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 4/42) | headgear - | last run 29 days | form 43-12P | MARKET 7.4% | 09:00 median 11.00 | Matchbook 13.00
    DATA: model 12.8% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 16 May Wexford NH Flat 16f Good To Yielding 1/14; 24 Sep Listowel Hurdle 16f Good 2/17; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding PU/8
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Johnny Blue (hrs_35699587) | 7yo G | 160lb | OR 112 | draw 0 | jockey J. J. Slevin | trainer Joseph Patrick O'Brien (14d 3/32) | headgear - | last run 642 days | form 2402B/ | MARKET 7.0% | 09:00 median 11.00 | Matchbook 14.50
    DATA: model 8.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 642-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Mystic Rose (hrs_41053768) | 4yo F | 156lb | OR 108 | draw 0 | jockey Josh Williamson(3) | trainer Patrick Magee (14d 1/3) | headgear - | last run 20 days | form -64120 | MARKET 6.9% | 09:00 median 11.00 | Matchbook 14.50
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 1/13 fig 97; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 2/8 fig 110; 13 Nov Cheltenham Hurdle 16.5f Good 11/16 fig 107
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Approval (hrs_36428084) | 5yo G | 160lb | OR 112 | draw 0 | jockey Gearoid Brouder(5) | trainer E McNamara (14d 0/5) | headgear ht | last run 46 days | form 0532U | MARKET 4.4% | 09:00 median 17.00 | Matchbook 24.00
    DATA: model 9.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 22 Aug Killarney Hurdle 16.5f Good 3/16; 23 Sep Listowel Hurdle 16f Good 2/16; 18 Oct Limerick (IRE) Hurdle 16.5f Good To Yielding UR/11
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs

## 2:25 Thurles | race_id rac_32306282983 | Thurles Novice Handicap Hurdle
Hurdle |  | 1m7f172y | going Good | Turf | 18 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Calm Flight Ahead is the only habitual front-runner and may be allowed an easy lead.
- Footstepstoglory (hrs_53539675) | 5yo G | 164lb | OR 96 | draw 0 | jockey Daniel King | trainer David Harry Kelly (14d 0/3) | headgear t | last run 32 days | form 852-01 | MARKET 19.5% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    DATA: model 11.8% | style Held up (led 3% of runs) | runs in data 6 | last 3: 10 Jul Cork Hurdle 17.3f Good 17/23; 4 Oct Killarney Hurdle 17f Good 1/16; 1 Nov Curragh (IRE) Flat 12f Yielding 4/19 fig 78
    DATA for: Official rating 96, 7 lb above field average; Last-run finishing speed +5.5% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 7 lb more than average
- The Monkey Pole (hrs_49974519) | 6yo G | 168lb | OR 100 | draw 0 | jockey Miss Ella Herbison(7) | trainer N Dooly (14d 0/1) | headgear - | last run 16 days | form 5545D2 | MARKET 14.3% | 09:00 median 5.00 | Matchbook 5.70
    comment: The risk is that he's yet to win in his last six starts and carries 168 lb.
    DATA: model 4.6% | style Prominent (led 29% of runs) | runs in data 10 | last 3: 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 5/21 fig 100; 12 Nov Thurles (IRE) Chase 18f Good 2/10 fig 100; 17 Nov Limerick (IRE) Hurdle 16f Heavy 2/9 fig 96
    DATA for: Best recent form figure 100, 14 lb above field average; Official rating 100, 11 lb above field average; Good recent finishing positions
    DATA against: Carries 11 lb more than average
- Ozark's Walk (hrs_52087252) | 6yo G | 152lb | OR 84 | draw 0 | jockey Philip Byrnes | trainer Riceal Dunne (14d 0/1) | headgear - | last run 21 days | form 009-05 | MARKET 14.1% | 09:00 median 5.00 | Matchbook 5.80
    comment: Ozark's Walk showed a bit of improvement when fifth last time out, 21 days ago, and he has run over today's trip and going before.
    DATA: model 4.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 17 Mar Down Royal Hurdle 17.5f Good To Yielding 9/19; 6 Jul Roscommon Hurdle 15.9f Good 11/15; 12 Nov Thurles (IRE) Hurdle 16f Good 5/16 fig 85
- Figero (hrs_55241676) | 5yo G | 168lb | OR 100 | draw 0 | jockey Donagh Meyler | trainer Thomas Mullins (14d 0/6) | headgear t | last run 14 days | form 150681 | MARKET 8.4% | 09:00 median 7.50 | Matchbook 11.00
    comment: Figero won last time out just 14 days ago and has run over today's trip and going, so he arrives fresh and in form; the risk is a patchy middle spell of an eighth and a sixth, plus 168 lb on his back.
    DATA: model 9.1% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 6 Oct Galway Hurdle 16.6f Yielding To Soft 6/11; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 8/8; 19 Nov Thurles (IRE) Hurdle 16f Good 1/17 fig 98
    DATA for: Best recent form figure 98, 12 lb above field average; Official rating 100, 11 lb above field average; Last-run finishing speed +5.1% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 11 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Atlantic Wonder (hrs_29243354) | 9yo G | 141lb | OR 73 | draw 0 | jockey Conor Stone-Walsh | trainer A. J. Martin (14d 0/5) | headgear t | last run 14 days | form P-5654 | MARKET 7.8% | 09:00 median 9.50 | Matchbook 10.50
    comment: Winless in his last five, Atlantic Wonder has finished fourth last time out, a fifth two starts back and a sixth three starts back, so he is hard to fancy off 141 lb.
    DATA: model 7.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 6/13 fig 65; 5 Nov Clonmel (IRE) Chase 17f Good To Yielding 5/15 fig 73; 19 Nov Thurles (IRE) Hurdle 16f Good 4/17 fig 73
    DATA for: Last-run finishing speed +4.5% vs that field (finished strongly); Carries 16 lb less than average
    DATA against: Best recent form figure 73, 13 lb below field average; Official rating 73, 16 lb below field average; Pulled up in 1 of its last 5 jumps runs; Aged 9, older than most of this field
- Ddakji (hrs_59961482) | 4yo G | 158lb | OR 90 | draw 0 | jockey Conor Smithers(7) | trainer Conor Houlihan (14d 0/3) | headgear h | last run 21 days | form -98657 | MARKET 6.0% | 09:00 median 12.75 | Matchbook 13.00
    comment: Ddakji has finished seventh last time out, with a fifth two starts back, and is yet to win in his last five, though he has run over today's trip and going before and returns after 21 days.
    DATA: model 1.8% | style Held up (led 4% of runs) | runs in data 5 | last 3: 8 Oct Tramore Hurdle 16f Yielding 6/8; 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 5/12; 12 Nov Thurles (IRE) Hurdle 16f Good 7/16 fig 87
- Marian Place (hrs_52741878) | 6yo G | 165lb | OR 97 | draw 0 | jockey Mark McDonagh | trainer Charles Byrnes (14d 0/11) | headgear - | last run 25 days | form 7-67 | MARKET 5.5% | 09:00 median 11.00 | Matchbook 19.00
    comment: Marian Place has finished seventh, sixth and seventh in his last three starts, so he is winless in recent form, though he has run over today's trip and going before and returns after 25 days.
    DATA: model 2.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 18 Oct Limerick (IRE) Hurdle 16.5f Good To Yielding 6/11; 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 7/12 fig 91
    DATA for: Best recent form figure 91, 5 lb above field average; Official rating 97, 8 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days; Carries 8 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Calm Flight Ahead (hrs_58963184) | 5yo G | 168lb | OR 100 | draw 0 | jockey Miss P Elvin(7) | trainer P. J. Rothwell (14d 1/29) | headgear b | last run 56 days | form 0-P114 | MARKET 5.0% | 09:00 median 12.00 | Matchbook 20.00
    comment: Won two starts back and three starts back before a fourth last time out, and he has run on today's going, but a 56-day break, a stable out of form (1/29 in the last 14 days) and 168 lb on an official mark of 100 temper enthusiasm.
    DATA: model 15.8% | style Leader (led 43% of runs) | runs in data 8 | last 3: 19 Aug Sligo Hurdle 17.7f Good 1/13; 18 Sep Downpatrick Hurdle 17.8f Good 1/10; 8 Oct Tramore Chase 20.4f Yielding 4/12
    DATA for: Official rating 100, 11 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Carries 11 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Speakasyoufind (hrs_52709041) | 5yo G | 152lb | OR 84 | draw 0 | jockey Shane O'Callaghan(3) | trainer P. J. Rothwell (14d 1/29) | headgear - | last run 21 days | form 26F940 | MARKET 3.8% | 09:00 median 17.00 | Matchbook 25.00
    comment: Unplaced last time out, and a fourth two starts back, Speakasyoufind is yet to win in his last six, though he has run over today's trip and going and returns after 21 days.
    DATA: model 4.8% | style Held up (led 3% of runs) | runs in data 8 | last 3: 28 Sep Roscommon Hurdle 15.6f Good To Yielding 9/16; 9 Oct Downpatrick Hurdle 17.3f Good 4/5; 12 Nov Thurles (IRE) Hurdle 16f Good 14/17 fig 78
    DATA against: Best recent form figure 78, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Fell or unseated in 1 of its last 5 jumps runs
- Frontier Rose (hrs_54644555) | 5yo M | 147lb | OR 79 | draw 0 | jockey  | trainer Thomas Coyle (14d 0/2) | headgear h | last run 16 days | form 650544 | MARKET 3.4% | 09:00 median 17.00 | Matchbook 30.00
    comment: Frontier Rose has finished fourth in her last two outings but is winless in her last six starts, and a string of fifth and sixth finishes before that makes her hard to fancy.
    DATA: model 10.5% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 5/16 fig 84; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding 4/13 fig 76; 17 Nov Limerick (IRE) Hurdle 16f Heavy 4/9
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 10 lb less than average
    DATA against: Official rating 79, 10 lb below field average
- Nugentstown Sue (hrs_46416363) | 7yo M | 144lb | OR 76 | draw 0 | jockey Patrick M O'Brien(5) | trainer Hugh Paul Finegan (14d 0/1) | headgear - | last run 14 days | form 500-P8 | MARKET 3.1% | 09:00 median 21.00 | Matchbook 30.00
    comment: Nugentstown Sue is winless in her last five, with an eighth last time out and a pulled up two starts back, so she is hard to fancy at 144 lb. In her favour, she has run over today's trip and going before and is back quickly after 14 days.
    DATA: model 3.7% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 5 Sep Navan Flat 10f Good 19/21; 5 Oct Fairyhouse Hurdle 16f Good PU/16; 19 Nov Thurles (IRE) Hurdle 16f Good 8/17 fig 69
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 69, 17 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 76, 13 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 2 jumps runs
- Booklight (hrs_41534836) | 4yo F | 164lb | OR 96 | draw 0 | jockey  | trainer C A McBratney (14d 0/2) | headgear - | last run 18 days | form 740 | MARKET 1.9% | 09:00 median 23.00 | Matchbook 120.00
    comment: Booklight is winless in her last three, unplaced last time out after a fourth two starts back, though she's fresh enough off an 18-day break and has run over today's trip and going.
    DATA: model 1.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 5 Oct Fairyhouse Hurdle 20f Good 7/10; 30 Oct Down Royal (IRE) Hurdle 22.5f Yielding 4/9 fig 93; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 14/17 fig 87
    DATA for: Best recent form figure 93, 7 lb above field average; Official rating 96, 7 lb above field average
    DATA against: Carries 7 lb more than average
- Crystal Yeats (hrs_51831395) | 5yo G | 159lb | OR 91 | draw 0 | jockey  | trainer Noel C. Kelly (14d 0/4) | headgear - | last run 19 days | form /307-0 | MARKET 1.6% | 09:00 median 29.00 | Matchbook 100.00
    comment: Crystal Yeats has been below his best lately, unplaced last time out and a seventh two starts back, though a third four starts back shows he can get involved, and he has run over today's trip and going.
    DATA: model 5.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 5 Apr Fairyhouse Hurdle 16.5f Yielding To Soft 13/25; 20 Apr Tramore Hurdle 16.4f Good To Yielding 7/11; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 20/22
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Poor recent finishing positions
- Albatala (hrs_30138073) | 7yo M | 165lb | OR 97 | draw 0 | jockey Dylan Kidd(7) | trainer John McConnell (14d 0/16) | headgear tp | last run 16 days | form P0/2U7 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 85.00
    comment: Albatala was seventh last time out, 16 days ago, and a second three starts back shows she has ability, though she unseated two starts back and is winless in her last five.
    DATA: model 9.3% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 7 Oct Navan Flat 10.1f Yielding 7/16; 25 Oct Wexford (IRE) Hurdle 17f Soft UR/13; 17 Nov Limerick (IRE) Hurdle 16f Heavy 7/9
    DATA for: Official rating 97, 8 lb above field average
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Poor recent finishing positions; Carries 8 lb more than average; Fell or unseated in 1 of its last 3 jumps runs
- Esticky End (hrs_21686623) | 8yo G | 155lb | OR 87 | draw 0 | jockey Dylan Robinson | trainer Tom McGuinness (14d 0/2) | headgear - | last run 8 days | form 2110PP | MARKET 1.3% | 09:00 median 41.00 | Matchbook 95.00
    comment: Esticky End is hard to fancy after being pulled up in his last two starts, though he won four and five starts back, and he has run over today's trip and going before.
    DATA: model 2.4% | style Held up (led 5% of runs) | runs in data 10 | last 3: 25 Oct Wexford (IRE) Hurdle 17f Soft PU/13; 12 Nov Thurles (IRE) Chase 21.5f Good PU/15; 25 Nov Dundalk (AW) (IRE) Flat 16f Standard RR/14
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions; Pulled up in 2 of its last 5 jumps runs
- Deeter (hrs_59928624) | 5yo G | 156lb | OR 88 | draw 0 | jockey G B Noonan | trainer Eoin Christopher McCarthy (14d 0/7) | headgear p (1st time) | last run 32 days | form P-069P | MARKET 1.3% | 09:00 median 51.00 | Matchbook 80.00
    comment: Deeter was pulled up last time out and again five starts back, with a ninth and a sixth in between, so he is yet to win in his last five and looks unexposed rather than exposed. Returning after 32 days off at 156 lb, he may have more to offer.
    DATA: model 2.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 7 Sep Galway Hurdle 16.7f Yielding 6/20; 24 Sep Listowel Hurdle 16f Good 9/14; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding PU/21
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 4 jumps runs
- Final Decision (hrs_32751229) | 7yo M | 155lb | OR 87 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 1/29) | headgear p | last run 14 days | form 0/0000 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 120.00
    comment: The concern is five unplaced runs in a row, with 155 lb and a stable struggling for form.
    DATA: model 2.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 10 Aug Ballinrobe Hurdle 16.5f Good 14/14; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding 11/13; 19 Nov Thurles (IRE) Hurdle 16f Good 14/17
    DATA against: Last-run finishing speed -14.7% vs that field (faded); Poor recent finishing positions
- Slea Head (hrs_51557604) | 8yo G | 140lb | OR 72 | draw 0 | jockey Sean O'Keeffe | trainer Peter Maher (14d 0/0) | headgear t | last run 21 days | form 800P-P | MARKET 0.8% | 09:00 median 126.00 | Matchbook 190.00
    comment: Slea Head is winless in his last five, having been pulled up on each of his last two outings and unplaced before that, so he is hard to fancy at 140 lb.
    DATA: model 1.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 12 Nov Thurles (IRE) Hurdle 16f Good PU/17
    DATA for: Carries 17 lb less than average
    DATA against: Official rating 72, 17 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 3:00 Thurles | race_id rac_32306284920 | www.thurlesraces.ie Maiden Hurdle
Hurdle |  | 2m6f154y | going Good | Turf | 17 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Caprison (hrs_17392526375) | 4yo G | 166lb | OR - | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/49) | headgear - | last run 29 days | form 955 | MARKET 32.7% | 09:00 median 2.38 | Matchbook 2.72
    DATA: model 7.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 19 Sep Navan NH Flat 15.8f Good 9/13; 14 Oct Punchestown (IRE) Hurdle 16.5f Good 5/15 fig 91; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 5/14 fig 99
    DATA for: Best recent form figure 99, 13 lb above field average; Last-run finishing speed +3.1% vs that field (finished strongly)
- Pinndar (hrs_59928701) | 5yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer Thomas Cooper (14d 0/2) | headgear - | last run 271 days | form 5P- | MARKET 13.5% | 09:00 median 5.50 | Matchbook 6.80
    DATA: model 13.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 14 Jan Fairyhouse NH Flat 16f Yielding 5/9; 7 Mar Gowran Park NH Flat 18f Heavy PU/9
    DATA against: Returns from a 271-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Lady Cosmo (hrs_51341787) | 6yo M | 159lb | OR - | draw 0 | jockey Paddy Cody(7) | trainer R P Cody (14d 0/2) | headgear - | last run 19 days | form /168-0 | MARKET 10.7% | 09:00 median 7.00 | Matchbook 8.60
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Feb Punchestown Hurdle 22.8f Soft 6/6; 12 Apr Down Royal Hurdle 19.8f Good 8/15; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 10/22
    DATA against: Poor recent finishing positions
- Madison Twist (hrs_65225370) | 4yo G | 166lb | OR - | draw 0 | jockey Sean Flanagan | trainer Liz Doyle (14d 1/4) | headgear - | last run 29 days | form 775 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 12.50
    DATA: model 8.5% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 31 May Kilbeggan NH Flat 15.7f Good To Yielding 7/10; 28 Sep Roscommon NH Flat 15.6f Good To Yielding 7/16; 4 Nov Wexford (IRE) NH Flat 17f Yielding 5/7 fig 85
    DATA against: First run over hurdles in our data
- Minella Maverick (hrs_17391809834) | 5yo G | 166lb | OR 89 | draw 0 | jockey J. J. Slevin | trainer John Patrick Ryan (14d 0/10) | headgear - | last run 21 days | form 075 | MARKET 6.6% | 09:00 median 10.00 | Matchbook 16.50
    DATA: model 8.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 20 Sep Listowel Hurdle 22f Good 10/16; 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 7/12; 12 Nov Thurles (IRE) Hurdle 23f Good 5/7 fig 90
    DATA for: Best recent form figure 90, 4 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Bog Cross (hrs_17393380592) | 8yo G | 166lb | OR 89 | draw 0 | jockey John Shinnick | trainer Miss M Harding (14d 0/0) | headgear h | last run 28 days | form F5-777 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 13.50
    DATA: model 10.8% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 18 Oct Limerick (IRE) Hurdle 16.5f Good To Yielding 7/11; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 7/20; 5 Nov Clonmel (IRE) Hurdle 19.5f Good 7/12
    DATA against: Poor recent finishing positions; Aged 8, older than most of this field
- Line Speed (hrs_59186505) | 7yo G | 166lb | OR - | draw 0 | jockey I. J. Power | trainer John E & Thomas Kiely (14d 0/1) | headgear - | last run 19 days | form 7558-8 | MARKET 3.6% | 09:00 median 19.00 | Matchbook 28.00
    DATA: model 7.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 7 Mar Gowran Park NH Flat 18f Heavy 5/9; 5 Apr Cork NH Flat 19f Yielding 8/16; 14 Nov Navan (IRE) NH Flat 16f Good To Yielding 8/9 fig 88
    DATA against: Last-run finishing speed -5.6% vs that field (faded); First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Sea Swirl (hrs_17393429613) | 6yo M | 159lb | OR - | draw 0 | jockey John Aherne(7) | trainer Lawrence Walshe (14d 0/1) | headgear - | last run 28 days | form /FP-86 | MARKET 3.3% | 09:00 median 17.00 | Matchbook 50.00
    DATA: model 2.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 8 Oct Tramore NH Flat 16f Yielding 8/8; 5 Nov Clonmel (IRE) Hurdle 19.5f Good 6/12 fig 66
    DATA against: Best recent form figure 66, 20 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sacramental (hrs_46758292) | 8yo G | 166lb | OR 88 | draw 0 | jockey Thomas O'Connor(7) | trainer J. R. Finn (14d 0/1) | headgear - | last run 308 days | form 0P/0P- | MARKET 3.2% | 09:00 median 13.00 | Matchbook 85.00
    DATA: model 7.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 15 Jan Fairyhouse Hurdle 20f Soft 12/15; 29 Jan Thurles Hurdle 22.6f Heavy PU/10
    DATA against: Returns from a 308-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Ilen's Dream (hrs_17392520117) | 6yo G | 166lb | OR - | draw 0 | jockey Ricky Doyle | trainer Gearoid O'Loughlin (14d 0/1) | headgear t (1st time) | last run 33 days | form 88 | MARKET 2.6% | 09:00 median 34.00 | Matchbook 38.00
    DATA: model 2.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 28 Sep Roscommon NH Flat 15.6f Good To Yielding 8/16; 31 Oct Down Royal (IRE) Hurdle 17f Good 8/12
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Churchroad Harry (hrs_17393181379) | 5yo G | 166lb | OR - | draw 0 | jockey Danny Gilligan | trainer Cian Collins (14d 2/12) | headgear t (1st time) | last run 19 days | form P2-00 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 40.00
    DATA: model 2.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 15/17; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 18/22
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -3.7% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Barrow Side Boy (hrs_63776307) | 4yo G | 166lb | OR - | draw 0 | jockey Danny Mullins | trainer P A Fahy (14d 1/6) | headgear - | last run 25 days | form 8-06 | MARKET 1.9% | 09:00 median 29.00 | Matchbook 75.00
    DATA: model 2.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 2 May Punchestown NH Flat 16f Yielding 8/16; 2 Oct Gowran Park Hurdle 20.2f Good 14/17; 8 Nov Naas (IRE) Hurdle 19f Good To Yielding 6/10
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Gethegoodtimesroll (hrs_57008252) | 8yo G | 166lb | OR 82 | draw 0 | jockey  | trainer Peter Maher (14d 0/0) | headgear p | last run 24 days | form 5P-480 | MARKET 1.4% | 09:00 median 34.00 | Matchbook 120.00
    DATA: model 10.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 1 May Punchestown Chase 20.2f Yielding PU/13; 12 Jul Sligo Hurdle 17.4f Good 8/12; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 19/22
    DATA against: Official rating 82, 5 lb below field average; Last-run finishing speed -5.4% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- George's Order (hrs_17391932908) | 5yo M | 159lb | OR - | draw 0 | jockey Rian Lane(7) | trainer Sean Joseph Allen (14d 0/0) | headgear - | last run 16 days | form 069 | MARKET 1.3% | 09:00 median 41.00 | Matchbook 150.00
    DATA: model 1.5% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 7 Sep Galway NH Flat 16.7f Soft 15/18; 18 Oct Limerick (IRE) Hurdle 16.5f Good To Yielding 6/7; 17 Nov Limerick (IRE) Hurdle 18.5f Heavy 9/14
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 2 runs
- Park On The Green (hrs_17393944855) | 6yo M | 159lb | OR - | draw 0 | jockey Mr D Doyle(5) | trainer Timothy Doyle (14d 0/1) | headgear - | last run 14 days | form 7U | MARKET 1.2% | 09:00 median 41.00 | Matchbook 180.00
    DATA: model 4.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 17 Oct Limerick (IRE) NH Flat 17f Good To Yielding 7/8; 19 Nov Thurles (IRE) Hurdle 22.5f Good UR/14
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Pearl Of Shirocco (hrs_57223481) | 5yo M | 159lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Cian Hughes (14d 0/1) | headgear - | last run 403 days | form 70- | MARKET 1.1% | 09:00 median 51.00 | Matchbook 180.00
    DATA: model 3.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 403-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Eagle River (hrs_52495366) | 5yo M | 159lb | OR - | draw 0 | jockey Liam Quinlan | trainer Ms M Flynn (14d 0/2) | headgear - | last run 14 days | form F4-P00 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 380.00
    DATA: model 2.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 11 May Killarney Hurdle 22.5f Good To Yielding PU/16; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 13/19; 19 Nov Thurles (IRE) Hurdle 22.5f Good 11/14
    DATA against: Last-run finishing speed -8.2% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 3:33 Thurles | race_id rac_32306286857 | Premier County Mares Handicap Hurdle
Hurdle |  | 2m6f154y | going Good | Turf | 19 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (Tango Theatre, Tudorista). A fair, even gallop is most likely.
- Ersudaly (hrs_46233628) | 6yo M | 158lb | OR 88 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 10/77) | headgear p | last run 55 days | form F-7082 | MARKET 13.7% | 09:00 median 5.00 | Matchbook 6.20 | CHECK (skip line 4.75)
    comment: Ersudaly bounced back with a second last time out after an eighth two starts back, and she has run over today's trip and going, but she is yet to win in her last five and returns after 55 days carrying 158 lb.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 6 | last 3: 14 Jul Downpatrick Hurdle 21.8f Good 11/12; 23 Jul Wexford Hurdle 24f Good 8/13; 9 Oct Downpatrick Hurdle 21.8f Good 2/14
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Mount Shenshan (hrs_33274843) | 8yo M | 163lb | OR 93 | draw 0 | jockey Sean Cleary-Farrell(7) | trainer Thomas Mullins (14d 0/6) | headgear t | last run 9 days | form 061143 | MARKET 11.1% | 09:00 median 6.50 | Matchbook 7.60
    comment: Third last time out, and a winner three starts back and four starts back, she arrives fit after just nine days and has run over today's trip and going.
    DATA: model 3.8% | style Held up (led 3% of runs) | runs in data 14 | last 3: 22 Oct Clonmel (IRE) Chase 21f Good 1/15 fig 89; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 4/12 fig 90; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 3/10 fig 89
    DATA for: Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs
- Tudorista (hrs_54494755) | 5yo M | 157lb | OR 87 | draw 0 | jockey Cian Quirke | trainer Edward F Power (14d 0/1) | headgear - | last run 24 days | form 052337 | MARKET 9.3% | 09:00 median 8.00 | Matchbook 9.00
    comment: Tudorista is yet to win in her last six, and a seventh last time out follows a pair of thirds, so she has been consistent without finishing the job.
    DATA: model 11.5% | style Prominent (led 43% of runs) | runs in data 8 | last 3: 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 3/18 fig 86; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 3/15 fig 87; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 7/22 fig 85
    DATA for: Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Mystery Decision (hrs_17390030476) | 7yo M | 168lb | OR 98 | draw 0 | jockey Mr Finn Tegetmeier(7) | trainer Hugh Paul Finegan (14d 0/1) | headgear tp (1st time) | last run 14 days | form 564P53 | MARKET 8.0% | 09:00 median 10.00 | Matchbook 9.80
    comment: Mystery Decision showed some promise when third last time out, just 14 days ago, and has run over today's trip and on this going, but she is winless in her last six and was a fifth two starts back.
    DATA: model 1.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 26 Aug Bellewstown Hurdle 20.5f Good 6/14; 30 Oct Down Royal (IRE) Hurdle 22.5f Yielding 5/9 fig 83; 19 Nov Thurles (IRE) Hurdle 22.5f Good 3/14 fig 93
    DATA for: Best recent form figure 93, 6 lb above field average; Official rating 98, 9 lb above field average; Last-run finishing speed +5.4% vs that field (finished strongly); First-time headgear
    DATA against: Carries 9 lb more than average
- Good Bye Milan (hrs_25810771) | 9yo M | 156lb | OR 86 | draw 0 | jockey Conor Smithers(7) | trainer Gillian Scott (14d 0/3) | headgear tp | last run 26 days | form 30-001 | MARKET 7.0% | 09:00 median 9.00 | Matchbook 13.00
    comment: Fresh from a win last time out 26 days ago, Good Bye Milan has run over today's trip and going before, but she was unplaced in the three starts prior, and 156 lb is a stiff burden off an official mark of 86.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 11 Oct Cork Hurdle 18.9f Good 11/14; 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 13/16 fig 65; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding 1/14 fig 87
- Star Cave (hrs_50666819) | 6yo M | 161lb | OR 91 | draw 0 | jockey Alan O'Sullivan(5) | trainer Patrick T Foley (14d 0/7) | headgear ht | last run 63 days | form 2-4925 | MARKET 6.0% | 09:00 median 12.00 | Matchbook 13.50
    comment: Star Cave was a fifth last time out after a second two starts back, but she is winless in her last five and returns from 63 days off under 161 lb.
    DATA: model 7.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 4 Aug Roscommon Hurdle 20.2f Yielding To Soft 9/16; 28 Aug Wexford Hurdle 24.2f Yielding 2/12; 1 Oct Clonmel Hurdle 22.8f Good 5/6
- Eaglewood (hrs_40352291) | 6yo M | 166lb | OR 96 | draw 0 | jockey Phillip Enright | trainer Leonard Paul Flynn (14d 0/0) | headgear - | last run 26 days | form -0953F | MARKET 6.0% | 09:00 median 12.00 | Matchbook 15.50
    comment: Eaglewood fell last time out but was third two starts back, and 26 days off is a sensible break; she has run on today's going before and is yet to win in her last five.
    DATA: model 9.5% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 21 Aug Kilbeggan Hurdle 18.9f Good To Yielding 5/9; 1 Oct Clonmel Hurdle 19.7f Good 3/11; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding F/13
    DATA for: Official rating 96, 7 lb above field average
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Larkins Lane (hrs_40899516) | 7yo M | 160lb | OR 90 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 1/29) | headgear p | last run 41 days | form 184233 | MARKET 5.6% | 09:00 median 11.00 | Matchbook 18.50
    comment: Larkins Lane has been thereabouts lately, with a third last time out, another third two starts back and a second three starts back, but she's winless since the one success six starts back. A 41-day break, a stable out of form at 1/29 and 160 lb all count against her, though she has run on today's going.
    DATA: model 10.0% | style Held up (led 3% of runs) | runs in data 11 | last 3: 3 Sep Kilbeggan Hurdle 19f Good To Yielding 2/16; 2 Oct Gowran Park Hurdle 20.2f Good 3/20; 23 Oct Sligo (IRE) Hurdle 20.5f Yielding To Soft 3/12 fig 88
    DATA for: Good recent finishing positions
- Its Not Over Yet (hrs_34598151) | 7yo M | 165lb | OR 95 | draw 0 | jockey  | trainer Oliver McKiernan (14d 0/6) | headgear tb | last run 11 days | form 383853 | MARKET 5.3% | 09:00 median 12.00 | Matchbook 18.00
    comment: The risk is that she is yet to win in her last six starts and carries 165 lb.
    DATA: model 8.5% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 25 Sep Listowel Hurdle 22f Good To Yielding 8/14; 3 Nov Fairyhouse (IRE) Hurdle 24f Good To Yielding 5/12 fig 92; 22 Nov Cork (IRE) Hurdle 24f Soft 3/16 fig 95
    DATA for: Best recent form figure 95, 8 lb above field average; Official rating 95, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Scathach (hrs_59928666) | 6yo M | 156lb | OR 86 | draw 0 | jockey  | trainer Ross O'Sullivan (14d 1/21) | headgear p | last run 34 days | form 836060 | MARKET 5.0% | 09:00 median 13.00 | Matchbook 17.50
    comment: Scathach has been unplaced in her last two runs, with a sixth two starts back, and she is yet to win in her last six, though she has run over today's trip and going.
    DATA: model 7.2% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 3 Aug Cork Hurdle 18f Good 12/18; 26 Sep Listowel Hurdle 22f Good 6/17; 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 10/20 fig 82
    DATA for: Last-run finishing speed +3.4% vs that field (finished strongly)
    DATA against: Best recent form figure 82, 4 lb below field average; Poor recent finishing positions
- Kayla's Friend (hrs_50667400) | 6yo M | 167lb | OR 97 | draw 0 | jockey Sean Flanagan | trainer James William Hannon (14d 0/0) | headgear t | last run 16 days | form 518623 | MARKET 4.5% | 09:00 median 13.00 | Matchbook 23.00
    comment: Kayla's Friend arrives in good heart after a third last time out and a second two starts back, just 16 days since her last run, and she has run over today's trip and on this going before.
    DATA: model 3.2% | style Held up (led 4% of runs) | runs in data 8 | last 3: 8 Oct Tramore Hurdle 20.3f Yielding 6/7; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 2/15 fig 96; 17 Nov Limerick (IRE) Hurdle 21f Heavy 3/14 fig 97
    DATA for: Best recent form figure 97, 10 lb above field average; Official rating 97, 8 lb above field average; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Bethpage Theatre (hrs_64325688) | 5yo M | 162lb | OR 92 | draw 0 | jockey Ethan O'Sullivan(7) | trainer Peter Fahey (14d 0/5) | headgear - | last run 23 days | form 96P0P1 | MARKET 4.3% | 09:00 median 12.00 | Matchbook 29.00
    comment: Fresh from a last-time-out win and fit after 23 days, Bethpage Theatre has run on today's going, but that victory followed two pulled-up efforts in her previous four runs.
    DATA: model 4.3% | style Held up (led 3% of runs) | runs in data 7 | last 3: 24 Sep Listowel Hurdle 16f Good 10/14; 13 Oct Punchestown Hurdle 20f Good PU/15; 10 Nov Fairyhouse (IRE) Hurdle 20.5f Good To Yielding 1/10 fig 79
    DATA against: Best recent form figure 79, 8 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Pulled up in 2 of its last 5 jumps runs
- Hey Babbs (hrs_50622572) | 6yo M | 162lb | OR 92 | draw 0 | jockey P J O'Hanlon | trainer Dermot A McLoughlin (14d 0/6) | headgear tp | last run 87 days | form 5P03-F | MARKET 3.4% | 09:00 median 15.00 | Matchbook 34.00
    DATA: model 6.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 17 Mar Down Royal Hurdle 20.4f Good To Yielding 15/19; 18 Apr Bellewstown Hurdle 24f Yielding 3/15; 7 Sep Galway Hurdle 22.4f Yielding F/19
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Fervida (hrs_54432483) | 6yo M | 142lb | OR 72 | draw 0 | jockey  | trainer J A Berry (14d 0/1) | headgear p | last run 30 days | form U74000 | MARKET 3.3% | 09:00 median 15.00 | Matchbook 38.00
    comment: Fervida is hard to fancy, unplaced in her last three and yet to win in her last six, with a fourth four starts back her best finish of late. She has run on today's going and returns after 30 days, but 142 lb is a big ask.
    DATA: model 2.8% | style Held up (led 4% of runs) | runs in data 9 | last 3: 5 Oct Fairyhouse Hurdle 24f Good 10/14; 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 10/16 fig 67; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 10/15 fig 60
    DATA for: Carries 17 lb less than average
    DATA against: Best recent form figure 67, 20 lb below field average; Official rating 72, 17 lb below field average; Poor recent finishing positions
- Prophetess Miriam (hrs_52708992) | 6yo M | 157lb | OR 87 | draw 0 | jockey Ben Harvey | trainer Cian Collins (14d 2/12) | headgear ht | last run 60 days | form -89988 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 36.00
    DATA: model 2.9% | style Held up (led 4% of runs) | runs in data 5 | last 3: 4 Aug Roscommon Hurdle 15.5f Yielding To Soft 9/13; 19 Sep Navan Hurdle 21f Good 8/15; 4 Oct Killarney Hurdle 22.8f Good To Yielding 8/13
    DATA against: Poor recent finishing positions
- Grace's Legacy (hrs_54304397) | 4yo F | 153lb | OR 83 | draw 0 | jockey  | trainer Cian Collins (14d 2/12) | headgear tb (1st time) | last run 26 days | form -7U63P | MARKET 1.9% | 09:00 median 23.00 | Matchbook 90.00
    comment: Pulled up last time out and winless in her last five, Grace's Legacy is hard to fancy, with a third two starts back her only real bright spot in a patchy run. She has run on today's going and returns after 26 days, but 153 lb is a big ask.
    DATA: model 4.3% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 28 Sep Roscommon Hurdle 15.6f Good To Yielding 6/16; 8 Oct Tramore Hurdle 16f Yielding 3/8; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding PU/14
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Official rating 83, 6 lb below field average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Free A Minute (hrs_41597150) | 7yo M | 151lb | OR 81 | draw 0 | jockey Peter Smithers(5) | trainer Charlie Keegan (14d 0/0) | headgear - | last run 16 days | form 400775 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 65.00
    comment: Free A Minute was a fifth last time out, 16 days ago, and has run over today's trip and going, but she's winless in her last six and was only a seventh two starts back.
    DATA: model 1.1% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 24 Aug Ballinrobe Hurdle 22.3f Good 7/12; 13 Oct Punchestown Hurdle 20f Good 7/13; 17 Nov Limerick (IRE) Hurdle 21f Heavy 5/10
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 81, 8 lb below field average
- Datzdjazz (hrs_58962876) | 4yo F | 161lb | OR 91 | draw 0 | jockey Daniel King | trainer Denis Gerard Hogan (14d 1/19) | headgear - | last run 51 days | form 809-P | MARKET 1.0% | 09:00 median 51.00 | Matchbook 140.00
    comment: Datzdjazz is hard to fancy, pulled up last time out and without a win in her last four starts, with a ninth and an eighth also in that run.
    DATA: model 1.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 13 Oct Punchestown Hurdle 20f Good PU/17
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Tango Theatre (hrs_17757509) | 11yo M | 162lb | OR 92 | draw 0 | jockey Paddy Cleary(7) | trainer John McConnell (14d 0/16) | headgear tv | last run 59 days | form -5829P | MARKET 1.0% | 09:00 median 51.00 | Matchbook 130.00
    comment: The risk is plain: she was pulled up last time out, and 162 lb after 59 days off is a big ask.
    DATA: model 5.1% | style Prominent (led 43% of runs) | runs in data 5 | last 3: 7 Aug Wexford Hurdle 24f Good 2/13; 19 Aug Sligo Hurdle 25.8f Good 9/11; 5 Oct Fairyhouse Hurdle 24f Good PU/14
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs; Aged 11, older than most of this field
