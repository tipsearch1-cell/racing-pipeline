# Card review packet: Thurles, 2026-12-19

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


## 11:32 Thurles | race_id rac_32308179306 | Adare Manor Opportunity Handicap Steeplechase
Chase |  | 2m5f88y | going Good | Turf | 14 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (El Champo, Dancing Jeremy, Mount Frisco). A contested lead should set things up for horses coming from behind.
- Walks In June (hrs_40920054) | 6yo G | 163lb | OR 125 | draw 0 | jockey Patrick M O'Brien | trainer Henry de Bromhead (14d 3/29) | headgear t | last run 30 days | form 610-64 | MARKET 17.6% | 09:00 median 4.00 | Matchbook 5.00 | CHECK (skip line 3.80)
    comment: Fourth last time out and a winner four starts back, Walks In June has run over today's trip and going and returns after 30 days, but he has finished sixth in two of his last five and humps 163 lb off an official mark of 125.
    DATA: model 5.1% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 11 Mar Cheltenham Hurdle 21f Good 18/21; 30 Oct Down Royal (IRE) Chase 20f Good 6/7; 19 Nov Thurles (IRE) Chase 21.5f Good 4/8 fig 116
    DATA for: Best recent form figure 116, 11 lb above field average; Official rating 125, 9 lb above field average
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Carries 8 lb more than average
- Watch The Weather (hrs_27428527) | 10yo G | 162lb | OR 124 | draw 0 | jockey Paddy Cody(4) | trainer R P Cody (14d 0/1) | headgear t | last run 27 days | form 333233 | MARKET 10.4% | 09:00 median 7.00 | Matchbook 8.20
    comment: Consistency is his calling card, with a third last time out, another third two starts back and a second three starts back, though he is yet to win in his last six.
    DATA: model 13.0% | style Held up (led 3% of runs) | runs in data 10 | last 3: 26 Sep Listowel Hurdle 20f Good 2/14; 25 Oct Wexford (IRE) Chase 19.5f Soft 3/10 fig 126; 22 Nov Cork (IRE) Chase 21f Yielding To Soft 3/16 fig 125
    DATA for: Best recent form figure 126, 21 lb above field average; Official rating 124, 8 lb above field average; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Jolie Jewel (hrs_38217620) | 7yo M | 152lb | OR 114 | draw 0 | jockey Mr E M Nugent(4) | trainer Brian M McMahon (14d 0/1) | headgear h | last run 44 days | form 263253 | MARKET 10.0% | 09:00 median 8.00 | Matchbook 7.80
    comment: Jolie Jewel is consistent, finishing third last time out, with a second and a third also in her last six, but she is yet to win in that spell. She has run over today's trip and going, though 152 lb and a 44-day break temper the appeal.
    DATA: model 7.2% | style Held up (led 3% of runs) | runs in data 8 | last 3: 28 Sep Roscommon Chase 21.6f Good To Yielding 2/10; 3 Nov Fairyhouse (IRE) Chase 24.5f Good To Yielding 5/7 fig 101; 5 Nov Clonmel (IRE) Chase 21f Good To Yielding 3/4 fig 105
    DATA for: Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights)
- El Champo (hrs_30208458) | 8yo G | 160lb | OR 122 | draw 0 | jockey Mr R Sugrue(4) | trainer P. J. Rothwell (14d 3/29) | headgear p | last run 27 days | form 9-4622 | MARKET 10.0% | 09:00 median 7.00 | Matchbook 9.20
    comment: El Champo has finished second in each of his last two outings, and he has run over today's trip and going before, but he is yet to win in recent form and a 27-day break leaves him with 160 lb to carry.
    DATA: model 7.0% | style Leader (led 43% of runs) | runs in data 7 | last 3: 26 Sep Listowel Chase 22f Good 6/13; 18 Oct Limerick (IRE) Chase 19.5f Good To Yielding 2/8 fig 119; 22 Nov Cork (IRE) Chase 21f Yielding To Soft 2/16 fig 123
    DATA for: Best recent form figure 123, 18 lb above field average; Official rating 122, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 5 lb more than average; Pace: likely to be taken on for the lead
- Sir Allen (hrs_25227811) | 7yo G | 163lb | OR 125 | draw 0 | jockey Sam Coen | trainer Andrew Slattery (14d 3/13) | headgear - | last run 48 days | form /44124 | MARKET 9.3% | 09:00 median 8.50 | Matchbook 8.80
    comment: Sir Allen finished fourth last time out, with a second two starts back and a win three starts back, so he is in solid recent form and has run on today's going.
    DATA: model 5.7% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 3 Oct Gowran Park Chase 20f Good To Yielding 1/8; 14 Oct Punchestown (IRE) Chase 18.5f Good 2/4 fig 123; 1 Nov Cork (IRE) Chase 20f Good To Yielding 4/6
    DATA for: Best recent form figure 123, 18 lb above field average; Official rating 125, 9 lb above field average; Trainer 23% wins (3/13), last 14 days; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Dundaniel (hrs_21328020) | 11yo G | 141lb | OR 103 | draw 0 | jockey Sean Cleary-Farrell(4) | trainer N F Glynn (14d 0/0) | headgear - | last run 30 days | form 5345-8 | MARKET 7.8% | 09:00 median 9.50 | Matchbook 11.00
    comment: Dundaniel has run over today's trip and going, and a third four starts back shows some ability, but he is winless in his last five and was eighth last time out after 30 days off.
    DATA: model 5.2% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 15 Jan Fairyhouse Chase 21f Soft 5/14; 19 Nov Thurles (IRE) Chase 22f Good 8/12 fig 96
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 96, 9 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 103, 13 lb below field average; Last-run finishing speed -4.2% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Aged 11, older than most of this field
- Roc My Haarth (hrs_46515259) | 7yo G | 140lb | OR 101 | draw 0 | jockey Ethan O'Sullivan(4) | trainer Ray Hackett (14d 0/2) | headgear - | last run 13 days | form 1-6640 | MARKET 5.7% | 09:00 median 12.00 | Matchbook 16.50
    comment: Unplaced last time and a sixth, then another sixth, in the three runs before that, so Roc My Haarth's only win in his last five came five starts back, which makes him hard to fancy. He is fresh enough after 13 days and has run over this trip and going, but 140 lb is a stiff burden.
    DATA: model 9.1% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 28 Sep Roscommon Hurdle 24.1f Good To Yielding 6/11; 26 Oct Galway (IRE) Hurdle 24f Heavy 4/19 fig 85; 6 Dec Cork (IRE) Hurdle 20f Yielding To Soft 14/24 fig 78
    DATA for: Has won at this trip or further; Carries 15 lb less than average
    DATA against: Best recent form figure 85, 20 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Official rating 101, 15 lb below field average
- Sporting Glance (hrs_41052312) | 7yo G | 165lb | OR 127 | draw 0 | jockey Carl Millar | trainer Cian Collins (14d 0/5) | headgear t | last run 212 days | form 11F9-1 | MARKET 5.7% | 09:00 median 12.00 | Matchbook 16.50
    DATA: model 12.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 May Limerick Chase 22.7f Good 1/5
    DATA for: Official rating 127, 11 lb above field average; Last-run finishing speed +4.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 10 lb more than average; Returns from a 212-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Spellacy's Cross (hrs_34571362) | 7yo G | 140lb | OR 98 | draw 0 | jockey Jordan Canavan(4) | trainer James M Barcoe (14d 0/3) | headgear - | last run 6 days | form 473108 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 18.00
    comment: Beaten into eighth last time out and unplaced the run before, Spellacy's Cross has slipped since a win three starts back, and back out after just six days he looks hard to fancy at 140 lb off 98.
    DATA: model 3.5% | style Held up (led 3% of runs) | runs in data 10 | last 3: 17 Nov Limerick (IRE) Hurdle 24.5f Heavy 1/10 fig 85; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 12/16; 13 Dec Navan (IRE) Hurdle 25f Yielding 8/14 fig 86
    DATA for: Has won at this trip or further; Carries 15 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 86, 19 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 98, 18 lb below field average; First run over fences in our data
- Dancing Jeremy (hrs_20909315) | 11yo G | 158lb | OR 120 | draw 0 | jockey Conor Smithers(4) | trainer James Andrew Fahey (14d 0/2) | headgear - | last run 259 days | form /514P- | MARKET 4.7% | 09:00 median 15.00 | Matchbook 19.00
    comment: The risk is a 259-day absence after he was pulled up last time, with 158 lb to carry.
    DATA: model 7.5% | style Leader (led 29% of runs) | runs in data 3 | last 3: 19 Feb Thurles Chase 18f Soft To Heavy 1/13; 12 Mar Limerick Chase 22.8f Heavy 4/6; 4 Apr Fairyhouse Chase 21.2f Yielding To Soft PU/17
    DATA against: Returns from a 259-day break; Pulled up in 1 of its last 3 jumps runs; Aged 11, older than most of this field; Pace: likely to be taken on for the lead
- Linden Arden (hrs_33975298) | 8yo G | 160lb | OR 122 | draw 0 | jockey Niall Moore(2) | trainer David Harry Kelly (14d 0/4) | headgear - | last run 148 days | form 1257-6 | MARKET 4.7% | 09:00 median 15.00 | Matchbook -
    comment: The main risk is a 148-day absence after finishing sixth last time out, a fifth three starts back and a seventh two starts back.
    DATA: model 5.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 2 Mar Leopardstown Hurdle 18.3f Soft To Heavy 5/5; 22 Mar Limerick Chase 19.5f Soft To Heavy 7/8; 24 Jul Kilbeggan Chase 20.4f Good 6/9
    DATA for: Official rating 122, 6 lb above field average; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 5 lb more than average; Returns from a 148-day break
- Nastya (hrs_38089338) | 7yo M | 154lb | OR 116 | draw 0 | jockey Alan O'Sullivan | trainer Henry de Bromhead (14d 3/29) | headgear t | last run 82 days | form F-1PP7 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 29.00
    comment: Nastya won four starts back, but she has finished seventh, pulled up twice and fallen in her other recent runs, and returns after 82 days off.
    DATA: model 3.3% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 22 Jul Wexford Chase 24.7f Good PU/5; 16 Aug Tramore Chase 22f Good To Yielding PU/10; 28 Sep Roscommon Chase 21.6f Good To Yielding 7/10
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 2 of its last 4 jumps runs
- Busselton (hrs_21659750) | 9yo G | 166lb | OR 128 | draw 0 | jockey Rian Lane(4) | trainer E Bolger (14d 1/3) | headgear b | last run 27 days | form 5951-8 | MARKET 2.9% | 09:00 median 41.00 | Matchbook 15.00
    comment: Busselton arrives fresh after 27 days, having won two starts back, and he has run over today's trip and going before.
    DATA: model 11.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 5 Apr Cork Hurdle 16.3f Yielding 5/7; 30 Apr Punchestown Chase 33f Yielding 1/13; 22 Nov Punchestown (IRE) Chase 24.5f Good 8/14
    DATA for: Official rating 128, 12 lb above field average; Has won at this trip or further
    DATA against: Carries 11 lb more than average
- Mount Frisco (hrs_35025529) | 7yo G | 140lb | OR 102 | draw 0 | jockey Michael Kenneally | trainer John Patrick Ryan (14d 0/3) | headgear - | last run 6 days | form 3F-077 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 30.00
    comment: Mount Frisco has finished seventh in each of his last two outings and is winless in his last five, so he is hard to fancy, and a quick return after six days with 140 lb on his back adds to the task. He has run over today's trip and going, and a third five starts back is his best recent effort.
    DATA: model 3.5% | style Leader (led 23% of runs) | runs in data 13 | last 3: 25 Oct Galway (IRE) Chase 18f Soft To Heavy 10/13; 7 Nov Gowran Park (IRE) Chase 16f Good 7/7; 13 Dec Navan (IRE) Chase 16f Yielding To Soft 7/9 fig 88
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 88, 17 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Official rating 102, 14 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead

## 12:07 Thurles | race_id rac_32308181243 | Molony Cup Handicap Steeplechase
Chase |  | 3m136y | going Good | Turf | 19 runners | rating band - | age 5yo+
DATA pace: Strong pace - 3 habitual front-runners (Labondance, Fire Coral, Eternal Reward). A contested lead should set things up for horses coming from behind.
- Knocknagoran Lady (hrs_43097369) | 7yo M | 163lb | OR 107 | draw 0 | jockey Daniel King | trainer Cian Hughes (14d 0/3) | headgear tv | last run 23 days | form 141P53 | MARKET 10.8% | 09:00 median 6.00 | Matchbook 7.20 | CHECK (skip line 5.70)
    DATA: model 4.0% | style Prominent (led 23% of runs) | runs in data 11 | last 3: 19 Sep Navan Hurdle 21f Good PU/15; 10 Nov Fairyhouse (IRE) Hurdle 24.5f Good To Yielding 5/11 fig 103; 26 Nov Thurles (IRE) Chase 25.5f Good 3/14 fig 107
    DATA for: Best recent form figure 107, 10 lb above field average; Official rating 107, 8 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Island McCoo (hrs_31287816) | 9yo G | 152lb | OR 96 | draw 0 | jockey Eoin Staples(5) | trainer Donncha Duggan (14d 0/4) | headgear t | last run 16 days | form 453521 | MARKET 10.7% | 09:00 median 6.00 | Matchbook 7.20
    comment: Island McCoo won last time out and was second the run before, so the form is far from poor, and he is fit after 16 days with experience of today's trip and going.
    DATA: model 5.3% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 5/16 fig 90; 12 Nov Thurles (IRE) Chase 21.5f Good 2/15 fig 91; 3 Dec Thurles (IRE) Chase 21.5f Good 1/16 fig 92
    DATA for: Last-run finishing speed +5.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 92, 5 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Doctor Confusion (hrs_46045356) | 5yo G | 166lb | OR 110 | draw 0 | jockey Patrick M O'Brien(5) | trainer Henry de Bromhead (14d 3/29) | headgear t | last run 30 days | form -84331 | MARKET 9.9% | 09:00 median 6.00 | Matchbook 8.60
    comment: Doctor Confusion won last time out and was third on each of the two runs before that, with fitness not a worry after 30 days off, and he has run on today's going before.
    DATA: model 11.3% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 18 Sep Downpatrick Chase 17.8f Good 3/12; 8 Oct Tramore Chase 20.4f Yielding 3/12; 19 Nov Thurles (IRE) Chase 22f Good 1/12 fig 106
    DATA for: Best recent form figure 106, 9 lb above field average; Official rating 110, 11 lb above field average; Last-run finishing speed +2.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 11 lb more than average
- Eternal Reward (hrs_51185883) | 5yo G | 161lb | OR 105 | draw 0 | jockey Danny Mullins | trainer Ms Margaret Mullins (14d 0/0) | headgear - | last run 28 days | form -06120 | MARKET 8.0% | 09:00 median 8.00 | Matchbook 9.20
    comment: Eternal Reward arrives off a 28-day break having run a second two starts back and a winner three starts back, though he was unplaced last time out, and he has run on today's going before.
    DATA: model 5.4% | style Prominent (led 43% of runs) | runs in data 5 | last 3: 1 Oct Clonmel Hurdle 19.7f Good 1/11; 7 Nov Gowran Park (IRE) Chase 20f Good 2/10 fig 109; 21 Nov Punchestown (IRE) Chase 19f Good To Yielding 13/18
    DATA for: Best recent form figure 109, 12 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 105, 6 lb above field average; Good recent finishing positions
    DATA against: Last-run finishing speed -6.5% vs that field (faded); Carries 6 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Vision De Maine (hrs_34457150) | 7yo G | 156lb | OR 100 | draw 0 | jockey Alan O'Sullivan(5) | trainer Emmet Mullins (14d 2/7) | headgear tp | last run 18 days | form PPP-P7 | MARKET 6.6% | 09:00 median 10.00 | Matchbook 11.00
    comment: Vision De Maine was seventh last time out, 18 days ago, but he pulled up in each of the four runs before that, so he is winless in his last five starts.
    DATA: model 7.2% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 12 Apr Ffos Las Chase 23.8f Good To Soft PU/7; 26 Oct Galway (IRE) Hurdle 24f Heavy PU/19; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 7/15 fig 91
    DATA for: Trainer 29% wins (2/7), last 14 days
    DATA against: Best recent form figure 91, 6 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pulled up in 3 of its last 4 jumps runs
- Labondance (hrs_53358893) | 5yo M | 167lb | OR 111 | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 2/7) | headgear tp | last run 30 days | form -440U7 | MARKET 5.9% | 09:00 median 11.00 | Matchbook 13.00
    comment: Labondance is winless in her last five, with a seventh last time out and an unseated two starts back, though she did finish fourth four and five starts back and has run on today's going before. Carrying 167 lb off 111 is a stiff ask after 30 days off.
    DATA: model 4.0% | style Leader (led 54% of runs) | runs in data 5 | last 3: 13 Oct Punchestown Hurdle 23.4f Good 12/18; 31 Oct Down Royal (IRE) Chase 24f Good UR/12; 19 Nov Thurles (IRE) Chase 22f Good 7/12 fig 106
    DATA for: Best recent form figure 106, 9 lb above field average; Official rating 111, 12 lb above field average; Trainer 29% wins (2/7), last 14 days
    DATA against: Poor recent finishing positions; Carries 12 lb more than average; Fell or unseated in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Orkneys Jack (hrs_51373693) | 7yo G | 151lb | OR 95 | draw 0 | jockey Cian Quirke | trainer L Young (14d 0/2) | headgear - | last run 23 days | form 557574 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 5.20
    DATA: model 3.2% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 6 Oct Galway Chase 22.5f Yielding To Soft 5/8; 12 Nov Thurles (IRE) Chase 18f Good 7/12 fig 89; 26 Nov Thurles (IRE) Chase 25.5f Good 4/14 fig 93
    DATA against: Best recent form figure 93, 4 lb below field average
- Moorish Castle (hrs_51373595) | 6yo G | 154lb | OR 98 | draw 0 | jockey J. J. Slevin | trainer P. A. Fahy (14d 1/9) | headgear - | last run 25 days | form P-0105 | MARKET 5.4% | 09:00 median 12.00 | Matchbook 16.00
    comment: Fifth last time out and a winner three starts back, Moorish Castle has run over today's trip and going and is fresh enough after 25 days, but he's otherwise unplaced in his other recent runs and carries 154 lb off 98, which looks a tall order.
    DATA: model 5.6% | style Prominent (led 38% of runs) | runs in data 7 | last 3: 23 Oct Sligo (IRE) Hurdle 25.5f Yielding To Soft 1/9 fig 96; 9 Nov Punchestown (IRE) Chase 24.5f Good To Yielding 10/12 fig 87; 24 Nov Tramore (IRE) Chase 21.5f Soft 5/13 fig 96
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Ceroc (hrs_28295127) | 8yo G | 168lb | OR 112 | draw 0 | jockey Mr R Sugrue(7) | trainer Andrew Slattery (14d 3/13) | headgear tb | last run 23 days | form P1321U | MARKET 5.3% | 09:00 median 12.00 | Matchbook 14.00
    comment: Top weight of 168 lb is the main risk.
    DATA: model 9.8% | style Midfield (led 23% of runs) | runs in data 10 | last 3: 22 Oct Clonmel (IRE) Chase 21f Good 2/10 fig 110; 3 Nov Fairyhouse (IRE) Chase 24.5f Good To Yielding 1/7 fig 108; 26 Nov Thurles (IRE) Chase 25.5f Good UR/14
    DATA for: Best recent form figure 110, 13 lb above field average; Official rating 112, 13 lb above field average; Trainer 23% wins (3/13), last 14 days; Has won at this trip or further
    DATA against: Carries 13 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Teenage Kiss (hrs_50402569) | 5yo M | 166lb | OR 110 | draw 0 | jockey Charlie O'Dwyer(3) | trainer Conor O'Dwyer (14d 0/5) | headgear p | last run 28 days | form 5-1220 | MARKET 5.1% | 09:00 median 12.00 | Matchbook 16.00
    comment: Teenage Kiss was second two starts back, and a second three starts back, after a win four starts back, but she was unplaced last time out and has to carry 166 lb off an official mark of 110.
    DATA: model 7.8% | style Held up (led 4% of runs) | runs in data 7 | last 3: 30 Jun Wexford Chase 23f Good 2/12; 8 Aug Wexford Chase 25f Good 2/7; 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 15/18
    DATA for: Official rating 110, 11 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 11 lb more than average
- I C U In My Dreams (hrs_46233593) | 6yo M | 146lb | OR 90 | draw 0 | jockey Mike O'Connor | trainer Conor Houlihan (14d 0/1) | headgear - | last run 25 days | form 16-696 | MARKET 4.3% | 09:00 median 15.00 | Matchbook 19.00
    comment: She's been beaten in her last four, with a sixth last time out and a win five starts back her only success in recent form, but a 25-day break is no concern and she has run on today's going before.
    DATA: model 2.5% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 15 May Aintree Hurdle 20f Good 6/8; 12 Nov Thurles (IRE) Chase 18f Good 9/10; 24 Nov Tramore (IRE) Chase 21.5f Soft 6/13 fig 87
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 87, 10 lb below field average; Official rating 90, 9 lb below field average; Poor recent finishing positions
- Fire Coral (hrs_32090744) | 7yo M | 162lb | OR 106 | draw 0 | jockey Phillip Enright | trainer S Curling (14d 0/2) | headgear tp | last run 30 days | form 383117 | MARKET 3.3% | 09:00 median 21.00 | Matchbook 22.00
    comment: Fire Coral won two starts back and three starts back, but she was only seventh last time out, and she carries 162 lb off an official mark of 106.
    DATA: model 7.4% | style Prominent (led 43% of runs) | runs in data 8 | last 3: 25 Sep Listowel Hurdle 22f Good To Yielding 1/14; 6 Oct Galway Hurdle 22.3f Yielding To Soft 1/7; 19 Nov Thurles (IRE) Chase 21.5f Good 7/8
    DATA for: Official rating 106, 7 lb above field average; Good recent finishing positions
    DATA against: Last-run finishing speed -7.4% vs that field (faded); Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Kyle Valley (hrs_35150472) | 8yo M | 142lb | OR 86 | draw 0 | jockey  | trainer P. J. Rothwell (14d 3/29) | headgear p | last run 567 days | form P82/1- | MARKET 3.1% | 09:00 median 21.00 | Matchbook 25.00
    comment: Kyle Valley won last time out and was second two starts back, after being pulled up and finishing eighth, but she has been off for 567 days since.
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 86, 13 lb below field average; Returns from a 567-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Three By Two (hrs_23787890) | 10yo M | 148lb | OR 92 | draw 0 | jockey Josh Williamson(3) | trainer Denis Paul Murphy (14d 0/0) | headgear p | last run 27 days | form 476-0P | MARKET 2.8% | 09:00 median 26.00 | Matchbook 25.00
    DATA: model 3.0% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 4 Feb Punchestown Chase 24.9f Soft To Heavy 6/10; 9 Oct Downpatrick Chase 23.7f Good 10/14; 22 Nov Punchestown (IRE) Chase 24.5f Good PU/14
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 92, 7 lb below field average; Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Toor Khov (hrs_34268514) | 8yo G | 161lb | OR 105 | draw 0 | jockey Liam Quinlan | trainer Ms M Flynn (14d 0/3) | headgear - | last run 6 days | form 4-0P09 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 25.00
    comment: The big risk is form that reads a ninth last time out and winless in his last five, while he carries 161 lb.
    DATA: model 3.1% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 19 Nov Thurles (IRE) Chase 22f Good PU/12; 22 Nov Cork (IRE) Hurdle 24f Soft 14/16; 13 Dec Navan (IRE) Hurdle 25f Yielding 9/14 fig 99
    DATA for: Official rating 105, 6 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Heroes of Renown (hrs_16855440) | 12yo G | 143lb | OR 87 | draw 0 | jockey  | trainer John Joseph Hanlon (14d 0/9) | headgear b | last run 23 days | form 330PU5 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 25.00
    comment: Heroes of Renown showed a bit of life when fifth last time out after an unseated and a pulled up, and he has run over today's trip and going, but he is yet to win in his last six starts.
    DATA: model 2.5% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding PU/20; 10 Nov Fairyhouse (IRE) Chase 24f Good To Yielding UR/5; 26 Nov Thurles (IRE) Chase 25.5f Good 5/14 fig 85
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 85, 12 lb below field average; Official rating 87, 12 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs; Aged 12, older than most of this field
- Nolans Rocco (hrs_48854022) | 7yo M | 149lb | OR 93 | draw 0 | jockey Michael Kenneally(3) | trainer Padraig Butler (14d 0/1) | headgear - | last run 20 days | form 1P-70P | MARKET 2.6% | 09:00 median 23.00 | Matchbook 30.00
    comment: Nolans Rocco is hard to fancy, pulled up last time out and again four starts back, with a seventh three starts back and a win five starts back her only bright spot. She has run on today's going and returns after 20 days, but 149 lb off 93 is a lot to ask.
    DATA: model 3.9% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 7 Sep Galway Chase 22.5f Yielding 7/11; 4 Oct Killarney Chase 23.5f Good To Yielding 10/15; 29 Nov Fairyhouse (IRE) Chase 21f Yielding PU/11
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 93, 6 lb below field average; Poor recent finishing positions; Pulled up in 2 of its last 5 jumps runs
- Schiehallion (hrs_37395211) | 9yo G | 151lb | OR 95 | draw 0 | jockey Alix Balfe(7) | trainer Dermot A McLoughlin (14d 0/13) | headgear v | last run 30 days | form P0416P | MARKET 2.6% | 09:00 median 26.00 | Matchbook 32.00
    comment: Pulled up last time out and sixth two starts back, Schiehallion is hard to fancy, though he did win three starts back and has run over today's trip and going before.
    DATA: model 5.0% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 9 Oct Downpatrick Chase 23.7f Good 1/14; 3 Nov Fairyhouse (IRE) Chase 24.5f Good To Yielding 6/7 fig 91; 19 Nov Thurles (IRE) Chase 22f Good PU/12
    DATA against: Best recent form figure 91, 6 lb below field average; Trainer 0 wins from 13 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Spanish John (hrs_31851477) | 8yo G | 142lb | OR 86 | draw 0 | jockey  | trainer P. A. Fahy (14d 1/9) | headgear t | last run 25 days | form 0-8300 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 28.00
    comment: Spanish John has been unplaced in his last two outings and is yet to win in his last five, with a third three starts back the only real highlight.
    DATA: model 5.2% | style Held up (led 4% of runs) | runs in data 8 | last 3: 23 Oct Sligo (IRE) Hurdle 25.5f Yielding To Soft 3/9 fig 87; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 14/22 fig 79; 24 Nov Tramore (IRE) Chase 21.5f Soft 10/13
    DATA for: Carries 13 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 87, 10 lb below field average; Official rating 86, 13 lb below field average

## 12:42 Thurles | race_id rac_32308183180 | Billy Harney Memorial Irish EBF Boreen Belle Mares Novice Hurdle (Listed)
Hurdle | Class 1 | 1m7f165y | going Good | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Mahollia, Palinca, She Was The One). A contested lead should set things up for horses coming from behind.
- Palinca (hrs_17394403775) | 4yo F | 151lb | OR - | draw 0 | jockey Darragh O'Keeffe | trainer Henry de Bromhead (14d 3/29) | headgear - | last run 45 days | form 1-1 | MARKET 50.2% | 09:00 median 1.80 | Matchbook 1.88
    DATA: model 22.7% | style Leader (led 57% of runs) | runs in data 1 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 1/14 fig 102
    DATA for: Last-run finishing speed +5.2% vs that field (finished strongly); Has won at this trip or further
    DATA against: Best recent form figure 102, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Cornelienne (hrs_37633155) | 5yo M | 151lb | OR 123 | draw 0 | jockey Mark Walsh | trainer Joseph Patrick O'Brien (14d 3/21) | headgear - | last run 48 days | form 42-1 | MARKET 16.4% | 09:00 median 5.50 | Matchbook 5.90
    DATA: model 12.8% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 5 Aug Sligo Flat 10.5f Yielding 5/5; 27 Sep Curragh Flat 16.8f Heavy 26/30; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 1/19 fig 111
    DATA for: Best recent form figure 111, 4 lb above field average; Official rating 123, 5 lb above field average; Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 2 runs
- Mahollia (hrs_17396009995) | 4yo F | 151lb | OR - | draw 0 | jockey Brian Hayes | trainer W. P. Mullins (14d 7/35) | headgear - | last run 23 days | form 1-1 | MARKET 10.7% | 09:00 median 7.50 | Matchbook 9.60
    DATA: model 8.8% | style Leader (led 57% of runs) | runs in data 1 | last 3: 26 Nov Thurles (IRE) Hurdle 16f Good 1/17 fig 108
    DATA for: Trainer 20% wins (7/35), last 14 days; Last-run finishing speed +4.9% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Divaboriva (hrs_41346536) | 7yo M | 151lb | OR 114 | draw 0 | jockey Daniel King | trainer Jonathan Sweeney (14d 0/1) | headgear - | last run 23 days | form 255-23 | MARKET 9.1% | 09:00 median 9.50 | Matchbook 11.00
    DATA: model 32.7% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft 5/20; 10 May Cork Hurdle 19.2f Good 2/15; 26 Nov Thurles (IRE) Hurdle 16f Good 3/17 fig 103
    DATA for: Last-run finishing speed +5.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 103, 4 lb below field average; Aged 7, older than most of this field
- She Was The One (hrs_17390038820) | 4yo F | 151lb | OR 117 | draw 0 | jockey Michael Kenneally | trainer Denis Gerard Hogan (14d 2/21) | headgear - | last run 11 days | form 321631 | MARKET 7.9% | 09:00 median 11.00 | Matchbook 12.50
    DATA: model 15.7% | style Leader (led 63% of runs) | runs in data 6 | last 3: 14 Nov Cheltenham NH Flat 16.5f Good 6/10 fig 105; 26 Nov Thurles (IRE) Hurdle 20f Good 3/16 fig 102; 8 Dec Punchestown (IRE) Hurdle 16.5f Good To Yielding 1/7 fig 110
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Coole Cafe (hrs_59399697) | 4yo F | 151lb | OR - | draw 0 | jockey Sam Ewing | trainer Ian Patrick Donoghue (14d 1/12) | headgear - | last run 23 days | form 7113-2 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 18.00
    DATA: model 7.3% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 22 Mar Limerick NH Flat 16.2f Soft To Heavy 1/7; 29 Apr Punchestown NH Flat 16.6f Yielding 3/16; 26 Nov Thurles (IRE) Hurdle 16f Good 2/17 fig 108
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions

## 1:17 Thurles | race_id rac_32308185117 | WTW Willis Handicap Hurdle
Hurdle |  | 1m7f165y | going Good | Turf | 12 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Firebrand, Euro Maker, Ocean Murphy). A contested lead should set things up for horses coming from behind.
- The Captain's Word (hrs_57878170) | 5yo G | 160lb | OR 122 | draw 0 | jockey Darragh O'Keeffe | trainer Henry de Bromhead (14d 3/29) | headgear - | last run 35 days | form 423-15 | MARKET 24.2% | 09:00 median 3.25 | Matchbook 3.90 | CHECK (skip line 3.09)
    comment: Last seen finishing fifth after a win two starts back, The Captain's Word has run over today's trip and going and has been in the first five in each of his last five outings, though 160 lb and a 35-day break temper enthusiasm.
    DATA: model 6.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 2 May Punchestown NH Flat 16f Yielding 3/16; 2 Oct Gowran Park Hurdle 16.4f Good 1/20; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 5/8 fig 107
    DATA for: Official rating 122, 9 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 107, 8 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 2 runs
- Euro Maker (hrs_51766225) | 5yo G | 143lb | OR 105 | draw 0 | jockey Patrick M O'Brien(5) | trainer Adrian Murray (14d 0/2) | headgear - | last run 37 days | form -91301 | MARKET 19.9% | 09:00 median 3.50 | Matchbook 5.20
    comment: Euro Maker won last time out and four starts back, with a third three starts back, so the form is sound, but a 37-day break and 143 lb make him hard to fancy.
    DATA: model 17.0% | style Leader (led 23% of runs) | runs in data 6 | last 3: 7 Sep Galway Hurdle 16.7f Yielding 3/20; 25 Sep Listowel Hurdle 16f Good To Yielding 12/15; 12 Nov Thurles (IRE) Hurdle 16f Good 1/17 fig 105
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 105, 10 lb below field average; Official rating 105, 8 lb below field average; Pace: likely to be taken on for the lead
- Bunker Buster (hrs_62813044) | 4yo G | 163lb | OR 125 | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/10) | headgear h | last run 27 days | form 3-U143 | MARKET 16.4% | 09:00 median 5.00 | Matchbook 5.50
    DATA: model 12.0% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 17 Oct Limerick (IRE) Hurdle 17f Yielding 1/16 fig 113; 8 Nov Naas (IRE) Hurdle 16f Good To Yielding 4/4 fig 105; 22 Nov Punchestown (IRE) Hurdle 16.5f Good To Yielding 3/7 fig 121
    DATA for: Best recent form figure 121, 6 lb above field average; Official rating 125, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 12 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Ocean Murphy (hrs_57654562) | 4yo G | 141lb | OR 103 | draw 0 | jockey Harry Sexton(7) | trainer P. J. Rothwell (14d 3/29) | headgear p | last run 30 days | form 912165 | MARKET 10.2% | 09:00 median 7.50 | Matchbook 9.40
    comment: He has run on today's going and carries 141 lb off 103, so that weight is hard to ignore.
    DATA: model 5.0% | style Leader (led 63% of runs) | runs in data 8 | last 3: 24 Aug Ballinrobe Hurdle 18.2f Good 1/5; 2 Oct Gowran Park Hurdle 20.2f Good 6/14; 19 Nov Thurles (IRE) Hurdle 20f Good 5/13 fig 101
    DATA for: Has won at this trip or further; Carries 10 lb less than average
    DATA against: Best recent form figure 101, 14 lb below field average; Official rating 103, 10 lb below field average; Pace: likely to be taken on for the lead
- Sea Eagle (hrs_31741031) | 6yo G | 160lb | OR 122 | draw 0 | jockey Thomas O'Connor(7) | trainer Gerard O'Leary (14d 1/3) | headgear - | last run 20 days | form U-2410 | MARKET 6.5% | 09:00 median 12.00 | Matchbook 14.50
    comment: The risk is that he was unplaced last time out.
    DATA: model 14.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 15 Oct Perth Hurdle 16f Soft 4/9 fig 109; 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 1/9 fig 121; 29 Nov Fairyhouse (IRE) Hurdle 16f Yielding 11/15 fig 104
    DATA for: Best recent form figure 121, 6 lb above field average; Official rating 122, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Fiveonefive (hrs_30672138) | 8yo G | 166lb | OR 128 | draw 0 | jockey Mr R Sugrue(7) | trainer Cian Collins (14d 0/5) | headgear p | last run 28 days | form 319983 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.50
    DATA: model 5.1% | style Held up (led 4% of runs) | runs in data 11 | last 3: 23 Oct Cheltenham Hurdle 16.5f Good To Soft 9/11 fig 123; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 8/15 fig 124; 21 Nov Ascot Hurdle 19.5f Good To Firm 3/3 fig 139
    DATA for: Best recent form figure 139, 24 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Official rating 128, 15 lb above field average; Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 15 lb more than average
- Cappa Hill (hrs_40494265) | 6yo G | 151lb | OR 113 | draw 0 | jockey Rian Lane(7) | trainer Sean Joseph Allen (14d 0/0) | headgear tp (1st time) | last run 37 days | form 549345 | MARKET 3.8% | 09:00 median 22.00 | Matchbook 26.00
    comment: Cappa Hill has run over today's trip and going, and a fifth last time out follows a fourth two starts back and a third three starts back, so he is consistent. He is yet to win in his last six, though, and 151 lb off a mark of 113 is a stiff ask after 37 days off.
    DATA: model 14.2% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 20 Sep Listowel Chase 17.7f Good 3/12; 11 Oct Cork Chase 17.6f Good 4/8; 12 Nov Thurles (IRE) Chase 18f Good 5/12 fig 107
    DATA for: First-time headgear
    DATA against: Best recent form figure 107, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Firebrand (hrs_37836554) | 6yo G | 153lb | OR 115 | draw 0 | jockey Michael Kenneally(3) | trainer John Patrick Ryan (14d 0/3) | headgear b | last run 20 days | form 541230 | MARKET 3.7% | 09:00 median 21.00 | Matchbook 27.00
    comment: Firebrand has been solid without winning lately, a third two starts back and a second three starts back following a win four starts back, though he was unplaced last time out. He has run over today's trip and going and is fresh enough after 20 days, but 153 lb is a hefty burden.
    DATA: model 10.8% | style Leader (led 79% of runs) | runs in data 7 | last 3: 4 Oct Killarney Hurdle 17f Good To Yielding 2/7; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 3/8 fig 115; 29 Nov Fairyhouse (IRE) Hurdle 16f Yielding 14/15
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Walhaan (hrs_15441566) | 10yo G | 144lb | OR 106 | draw 0 | jockey Josh Williamson(3) | trainer Ciaran Murphy (14d 0/8) | headgear v | last run 8 days | form /690-P | MARKET 3.7% | 09:00 median 21.00 | Matchbook 26.00
    comment: The risk is obvious: he was pulled up last time out eight days ago and is winless in his last four.
    DATA: model 4.8% | style Held up (led 5% of runs) | runs in data 11 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 6/14 fig 72; 20 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 4/13 fig 67; 11 Dec Dundalk (AW) (IRE) Flat 12f Standard 9/14 fig 64
    DATA for: Carries 7 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 106, 7 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Pulled up in 1 of its last 1 jumps runs; Aged 10, older than most of this field
- Zuzukel (hrs_35992033) | 6yo G | 140lb | OR 101 | draw 0 | jockey Daniel King | trainer A. J. Martin (14d 0/4) | headgear ht | last run 63 days | form 82F9-0 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 32.00
    comment: Winless in his last five, Zuzukel was unplaced last time out and has a ninth and a fall in the book since a second four starts back, while 63 days off adds fitness doubt.
    DATA: model 5.4% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 20 Jan Down Royal Hurdle 17.1f Soft F/8; 18 Apr Bellewstown Hurdle 17.1f Yielding 9/16; 17 Oct Limerick (IRE) Hurdle 17f Good To Yielding 11/15
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 101, 12 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 3 jumps runs
- Faithful Follower (hrs_41171802) | 7yo G | 145lb | OR 107 | draw 0 | jockey Niall Moore(5) | trainer Paul Hennessy (14d 0/0) | headgear - | last run 183 days | form 43F10- | MARKET 1.4% | 09:00 median 41.00 | Matchbook 100.00
    comment: Faithful Follower won two starts back but was unplaced last time and returns after 183 days off, which makes him hard to fancy, though he has run over today's trip and going before.
    DATA: model 1.6% | style Held up (led 4% of runs) | runs in data 3 | last 3: 11 Apr Bellewstown Flat 11.4f Soft 13/15; 5 May Gowran Park Flat 8f Good To Yielding 15/16; 19 Jun Limerick Flat 12.3f Soft 11/12
    DATA for: Carries 6 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 107, 6 lb below field average; Last-run finishing speed -4.9% vs that field (faded); Poor recent finishing positions; Returns from a 183-day break; First run over hurdles in our data
- The Friday Man (hrs_26756044) | 9yo G | 146lb | OR 108 | draw 0 | jockey Tiernan Power Roche | trainer Moses McCabe (14d 0/0) | headgear t | last run 39 days | form 54-9P0 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 100.00
    comment: The Friday Man has been struggling lately, unplaced last time out and pulled up two starts back, though a fourth four starts back shows he can be competitive.
    DATA: model 3.0% | style Held up (led 5% of runs) | runs in data 3 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 9/14; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding PU/14; 10 Nov Fairyhouse (IRE) Hurdle 24.5f Good To Yielding 11/11
    DATA for: Carries 5 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs

## 1:52 Thurles | race_id rac_32308367195 | William Hill Challenge Series Maiden Hurdle (Div I)
Hurdle |  | 1m7f165y | going Good | Turf | 19 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mailloche (hrs_58195473) | 4yo G | 166lb | OR - | draw 0 | jockey Brian Hayes | trainer W. P. Mullins (14d 7/35) | headgear h (1st time) | last run 48 days | form 342-4 | MARKET 39.0% | 09:00 median 1.73 | Matchbook 2.46
    DATA: model 11.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 4/10 fig 91
    DATA for: Trainer 20% wins (7/35), last 14 days; First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- It's Good To Talk (hrs_61684532) | 5yo G | 166lb | OR - | draw 0 | jockey Mr J L Gleeson | trainer Emmet Mullins (14d 2/7) | headgear - | last run 18 days | form 29-4 | MARKET 17.8% | 09:00 median 4.33 | Matchbook 4.90
    DATA: model 11.7% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 27 Sep Curragh Flat 10f Heavy 8/18; 15 Oct Curragh (IRE) Flat 14f Yielding To Soft 3/21 fig 65; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 4/18
    DATA for: Trainer 29% wins (2/7), last 14 days
- Bold Script (hrs_17395850416) | 5yo G | 166lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 5/43) | headgear - | last run 21 days | form 2-0 | MARKET 15.7% | 09:00 median 5.00 | Matchbook 5.50
    DATA: model 4.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 10/25 fig 93
    DATA for: Best recent form figure 93, 4 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Forthill (hrs_46975138) | 4yo F | 159lb | OR - | draw 0 | jockey Danny Mullins | trainer Anthony Mullins (14d 0/2) | headgear - | last run 134 days | form - | MARKET 7.3% | 09:00 median 8.00 | Matchbook 17.00
    DATA: model 10.4% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 11 Apr Bellewstown Flat 11.4f Soft 10/15; 12 Jul Dundalk Flat 10.7f Standard 3/6; 7 Aug Gowran Park Flat 12.5f Good 5/9
    DATA against: Returns from a 134-day break; First run over hurdles in our data
- Deralo Ir (hrs_51186191) | 4yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer A. J. Martin (14d 0/4) | headgear - | last run 66 days | form 8 | MARKET 3.9% | 09:00 median 19.00 | Matchbook 28.00
    DATA: model 5.8% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 18 Aug Roscommon Flat 12.2f Good To Yielding 6/16; 21 Sep Listowel Flat 14.2f Yielding 9/15; 14 Oct Punchestown (IRE) Hurdle 16.5f Good 8/15
    DATA against: Poor recent finishing positions
- The Mighty Mallard (hrs_17395571935) | 4yo G | 166lb | OR - | draw 0 | jockey Alix Balfe(7) | trainer Francis Casey (14d 0/1) | headgear - | last run 30 days | form 5 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 25.00
    DATA: model 4.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 19 Nov Thurles (IRE) Hurdle 16f Good 5/12 fig 98
    DATA for: Best recent form figure 98, 9 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Eleen Alana (hrs_66463411) | 5yo M | 159lb | OR - | draw 0 | jockey Michael Kenneally(3) | trainer Eoin Griffin (14d 0/4) | headgear - | last run 23 days | form 30777 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 42.00
    DATA: model 5.7% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 18 Sep Downpatrick NH Flat 17.8f Good 7/12; 10 Oct Fairyhouse NH Flat 16f Good 7/10; 26 Nov Thurles (IRE) Hurdle 16f Good 7/17 fig 78
    DATA against: Best recent form figure 78, 11 lb below field average; Poor recent finishing positions
- Modcon (hrs_17393631955) | 4yo G | 166lb | OR - | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 3/29) | headgear - | last run 70 days | form 6 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 48.00
    DATA: model 6.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 10 Oct Fairyhouse NH Flat 16f Good 6/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Grandioso (hrs_48052396) | 6yo G | 166lb | OR - | draw 0 | jockey Ross Berry(7) | trainer J A Berry (14d 0/1) | headgear - | last run 32 days | form P/P-F4 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 4.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 17 Nov Limerick (IRE) Hurdle 18.5f Heavy 4/14 fig 87
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Rocky Alfonso (hrs_7000000714) | 4yo G | 166lb | OR - | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/9) | headgear - | last run 14 days | form 45300 | MARKET 1.5% | 09:00 median 67.00 | Matchbook 65.00
    DATA: model 6.5% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 6 Oct Galway NH Flat 16.6f Yielding To Soft 3/8; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 10/12; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 14/17
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -4.9% vs that field (faded)
- In Gusto (hrs_17395863975) | 4yo G | 166lb | OR - | draw 0 | jockey Philip Donovan | trainer Gerard Edmund O'Leary (14d 0/2) | headgear - | last run 14 days | form 00 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 3.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 14/18; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 12/17
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- A Hug Or Two (hrs_17394378743) | 5yo G | 166lb | OR - | draw 0 | jockey  | trainer Richard James Daniels (14d 0/0) | headgear - | last run 30 days | form 07 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 200.00
    DATA: model 2.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 17/20; 19 Nov Thurles (IRE) Hurdle 16f Good 7/12 fig 88
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Thats It Now (hrs_17396367744) | 4yo G | 166lb | OR - | draw 0 | jockey Gavin Brouder | trainer Philip M Byrne (14d 0/1) | headgear - | last run 11 days | form 5 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 220.00
    DATA: model 3.3% | style Unknown | runs in data 1 | last 3: 8 Dec Punchestown (IRE) Hurdle 16.5f Good To Yielding 5/7
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Madison Twist (hrs_65225370) | 4yo G | 166lb | OR - | draw 0 | jockey  | trainer Liz Doyle (14d 0/7) | headgear - | last run 16 days | form 7758 | MARKET 0.6% | 09:00 median 113.50 | Matchbook 220.00
    DATA: model 5.6% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 28 Sep Roscommon NH Flat 15.6f Good To Yielding 7/16; 4 Nov Wexford (IRE) NH Flat 17f Yielding 5/7 fig 85; 3 Dec Thurles (IRE) Hurdle 22.5f Good To Yielding 8/16
- Carey's Dream (hrs_17395528129) | 4yo F | 159lb | OR - | draw 0 | jockey Mike O'Connor | trainer Gillian Scott (14d 0/2) | headgear - | last run 23 days | form 0 | MARKET 0.5% | 09:00 median 201.00 | Matchbook 260.00
    DATA: model 2.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 15/18
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sea Senor (hrs_46013597) | 4yo G | 166lb | OR - | draw 0 | jockey Eoghan Finegan(5) | trainer Ciaran Murphy (14d 0/8) | headgear h | last run 23 days | form 0 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 260.00
    DATA: model 3.5% | style Unknown | runs in data 1 | last 3: 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 11/18
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -4.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Quinta Dourada (hrs_17394962823) | 5yo M | 159lb | OR - | draw 0 | jockey Phillip Enright | trainer Miss Hilary McLoughlin (14d 0/3) | headgear - | last run 27 days | form 08 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 260.00
    DATA: model 2.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 13/17; 22 Nov Punchestown (IRE) NH Flat 16.5f Good To Yielding 8/10
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Sumdreamer (hrs_17396366701) | 5yo M | 159lb | OR - | draw 0 | jockey  | trainer Donncha Duggan (14d 0/4) | headgear - | last run 13 days | form 0 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 1000.00
    DATA: model 2.6% | style Unknown | runs in data 1 | last 3: 6 Dec Cork (IRE) Hurdle 17.5f Yielding To Soft 17/20
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Getinthekew (hrs_17396014167) | 4yo G | 166lb | OR - | draw 0 | jockey Harry Sexton(7) | trainer E Sheehy (14d 0/2) | headgear - | last run 23 days | form 7U-787 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 4.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 7/18
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 2:27 Thurles | race_id rac_32308187054 | William Hill Challenge Series Maiden Hurdle (Div II)
Hurdle |  | 1m7f165y | going Good | Turf | 19 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Mountain Sky, Quest For Answers). A fair, even gallop is most likely.
- Pelican Hill (hrs_17396353142) | 5yo G | 166lb | OR - | draw 0 | jockey Mr P. W. Mullins | trainer W. P. Mullins (14d 7/35) | headgear - | last run 286 days | form 1- | MARKET 41.8% | 09:00 median 1.73 | Matchbook 1.85
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (7/35), last 14 days
    DATA against: Returns from a 286-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Quest For Answers (hrs_59186379) | 5yo G | 166lb | OR 112 | draw 0 | jockey Josh Williamson(3) | trainer M F Morris (14d 0/2) | headgear - | last run 46 days | form 1-522 | MARKET 17.0% | 09:00 median 3.75 | Matchbook 5.20
    DATA: model 17.7% | style Leader (led 79% of runs) | runs in data 3 | last 3: 13 May Punchestown Hurdle 24f Good To Yielding 5/7; 14 Oct Punchestown (IRE) Hurdle 16.5f Good 2/15 fig 95; 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 2/15 fig 106
    DATA for: Best recent form figure 106, 14 lb above field average; Last-run finishing speed +2.9% vs that field (finished strongly); Good recent finishing positions
- Red Seagull (hrs_62645324) | 4yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer N Stokes (14d 0/0) | headgear - | last run 23 days | form 26-25 | MARKET 12.1% | 09:00 median 5.50 | Matchbook 7.00
    DATA: model 13.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 28 Apr Punchestown NH Flat 16.6f Yielding 6/18; 5 Nov Clonmel (IRE) NH Flat 16.5f Good 2/12 fig 98; 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 5/18 fig 87
    DATA for: Best recent form figure 98, 6 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly)
- Kanzler (hrs_49757624) | 5yo G | 166lb | OR - | draw 0 | jockey  | trainer W. P. Mullins (14d 7/35) | headgear h | last run 35 days | form 1/7 | MARKET 8.9% | 09:00 median 6.00 | Matchbook 12.50
    DATA: model 2.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) NH Flat 16f Good To Yielding 7/9 fig 97
    DATA for: Best recent form figure 97, 5 lb above field average; Trainer 20% wins (7/35), last 14 days
    DATA against: Last-run finishing speed -5.3% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Bishop Of Rome (hrs_17393982403) | 5yo G | 166lb | OR - | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 3/29) | headgear - | last run 46 days | form 45 | MARKET 5.7% | 09:00 median 11.50 | Matchbook 15.00
    DATA: model 7.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 5/15 fig 99
    DATA for: Best recent form figure 99, 7 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Spanish Agent (hrs_64555029) | 4yo G | 166lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 5/43) | headgear - | last run 14 days | form 06 | MARKET 3.3% | 09:00 median 19.00 | Matchbook 29.00
    DATA: model 2.8% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 11/22; 5 Dec Navan (IRE) Hurdle 16f Good To Yielding 6/17 fig 88
    DATA for: Last-run finishing speed +5.6% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Blue Johnl (hrs_17389452654) | 4yo G | 166lb | OR 100 | draw 0 | jockey J. J. Slevin | trainer John Patrick Ryan (14d 0/3) | headgear - | last run 18 days | form 82362P | MARKET 2.9% | 09:00 median 19.00 | Matchbook 40.00
    DATA: model 14.5% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 6/13 fig 94; 5 Nov Clonmel (IRE) Hurdle 19.5f Good 2/12 fig 104; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft PU/18
    DATA for: Best recent form figure 104, 12 lb above field average
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Mountain Sky (hrs_53476052) | 4yo G | 166lb | OR - | draw 0 | jockey Philip Donovan | trainer Gerard Edmund O'Leary (14d 0/2) | headgear - | last run 127 days | form 5227 | MARKET 2.0% | 09:00 median 23.00 | Matchbook 70.00
    DATA: model 9.0% | style Prominent (led 43% of runs) | runs in data 4 | last 3: 2 Jul Limerick NH Flat 16.5f Good 2/8; 4 Aug Roscommon NH Flat 15.5f Yielding To Soft 2/13; 14 Aug Tramore NH Flat 16.4f Good 7/7
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -19.9% vs that field (faded); Returns from a 127-day break; First run over hurdles in our data
- In Around Thehouse (hrs_17391193421) | 5yo G | 166lb | OR - | draw 0 | jockey  | trainer S Curling (14d 0/2) | headgear - | last run 20 days | form F-33U2 | MARKET 1.8% | 09:00 median 31.50 | Matchbook 65.00
    DATA: model 7.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Aug Kilbeggan NH Flat 16f Good To Yielding 3/11
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Affiniseaandbeyond (hrs_17395219401) | 5yo M | 159lb | OR - | draw 0 | jockey Paddy Cody(7) | trainer Eoin Doyle (14d 0/0) | headgear - | last run 21 days | form P2-40 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 75.00
    DATA: model 1.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 4/11 fig 91; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 16/25
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Trinity Belle (hrs_17394491387) | 4yo F | 159lb | OR - | draw 0 | jockey Shane Markey(7) | trainer Ross O'Sullivan (14d 3/15) | headgear - | last run 34 days | form 4-80 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 70.00
    DATA: model 2.1% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 8/14 fig 73; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 16/17
    DATA for: Trainer 20% wins (3/15), last 14 days
    DATA against: Best recent form figure 73, 19 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Pelelive (hrs_17396229025) | 4yo G | 166lb | OR - | draw 0 | jockey Simon Torrens | trainer Miss Ellmarie Holden (14d 0/0) | headgear t (1st time) | last run 21 days | form P-UPP | MARKET 0.8% | 09:00 median 126.00 | Matchbook 120.00
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Gregwell (hrs_64522822) | 4yo G | 166lb | OR - | draw 0 | jockey Tiernan Power Roche | trainer P. J. Rothwell (14d 3/29) | headgear - | last run 23 days | form 50 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 330.00
    DATA: model 1.9% | style Unknown | runs in data 2 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 5/14 fig 90; 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 17/18
    DATA against: Last-run finishing speed -2.4% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Mane Road (hrs_17395531258) | 6yo G | 166lb | OR - | draw 0 | jockey Phillip Enright | trainer J F O'Shea (14d 0/0) | headgear - | last run 32 days | form P | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 1.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 17 Nov Limerick (IRE) Hurdle 16f Heavy PU/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Outlaw Thief (hrs_17392715158) | 5yo G | 166lb | OR - | draw 0 | jockey Cian Quirke | trainer Paul Stephen Kiely (14d 0/1) | headgear - | last run 69 days | form P5-9P | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 1.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 25 Sep Listowel Hurdle 18.6f Good To Yielding 9/15; 11 Oct Cork Hurdle 20.5f Good PU/7
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- The Poitin Maker (hrs_17395572978) | 7yo G | 166lb | OR - | draw 0 | jockey Niall Moore(5) | trainer Donncha Duggan (14d 0/4) | headgear t (1st time) | last run 13 days | form UPP/00 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 2.2% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 10/18; 6 Dec Cork (IRE) Hurdle 17.5f Yielding To Soft 18/20
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Cant Stopthe Clock (hrs_17394810545) | 5yo M | 159lb | OR - | draw 0 | jockey Michael Kenneally(3) | trainer Edward F Power (14d 1/5) | headgear h | last run 11 days | form 706 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 990.00
    DATA: model 2.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 31 Oct Down Royal (IRE) NH Flat 17f Good 7/14 fig 81; 28 Nov Fairyhouse (IRE) NH Flat 16f Yielding 10/11; 8 Dec Punchestown (IRE) Hurdle 16.5f Good To Yielding 6/7
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 81, 11 lb below field average; Poor recent finishing positions
- Easter Snow (hrs_17395220444) | 4yo F | 159lb | OR - | draw 0 | jockey Alan Casey(7) | trainer Denis Gerard Hogan (14d 2/21) | headgear - | last run 7 days | form 4-480P | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 2.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 8/11 fig 82; 26 Nov Thurles (IRE) Hurdle 16f Good 10/17; 12 Dec Fairyhouse (IRE) Hurdle 24f Yielding To Soft PU/16
    DATA against: Best recent form figure 82, 10 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs
- Beacon Storm (hrs_29735531) | 9yo M | 159lb | OR - | draw 0 | jockey  | trainer Alexander Ott (14d 0/0) | headgear - | last run 20 days | form RP-27P | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 3.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on; Aged 9, older than most of this field

## 3:00 Thurles | race_id rac_32308188991 | Horse & Jockey Hotel Rated Novice Hurdle
Hurdle |  | 2m6f63y | going Good | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Siege Of Carthage, Rokanako). A fair, even gallop is most likely.
- Ravendark (hrs_48643973) | 5yo G | 166lb | OR 118 | draw 0 | jockey Mr J Dunne(7) | trainer Gordon Elliott (14d 5/43) | headgear - | last run 27 days | form 36-3 | MARKET 23.7% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    DATA: model 7.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Nov Punchestown (IRE) Hurdle 22f Good To Yielding 3/15 fig 106
    DATA for: Official rating 118, 11 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Rokanako (hrs_54304558) | 5yo G | 158lb | OR 110 | draw 0 | jockey Michael Kenneally(3) | trainer Edward F Power (14d 1/5) | headgear h | last run 16 days | form 252313 | MARKET 18.0% | 09:00 median 4.50 | Matchbook 5.40
    DATA: model 20.3% | style Leader (led 63% of runs) | runs in data 9 | last 3: 30 Oct Down Royal (IRE) NH Flat 17f Good To Yielding 3/8 fig 103; 5 Nov Clonmel (IRE) Hurdle 16.5f Good 1/11 fig 110; 3 Dec Thurles (IRE) Hurdle 16f Good To Yielding 3/10 fig 96
    DATA for: Best recent form figure 110, 7 lb above field average; Trainer 20% wins (1/5), last 14 days; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs
- Zambezi Moon (hrs_51341815) | 6yo G | 159lb | OR 111 | draw 0 | jockey J. J. Slevin | trainer David Richard Barry (14d 0/1) | headgear - | last run 37 days | form 1-5621 | MARKET 17.1% | 09:00 median 4.50 | Matchbook 5.70
    DATA: model 9.6% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 25 May Ballinrobe Hurdle 22.5f Good 6/15; 25 Sep Listowel Hurdle 18.6f Good To Yielding 2/15; 12 Nov Thurles (IRE) Hurdle 23f Good 1/7 fig 108
    DATA for: Best recent form figure 108, 5 lb above field average; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Thisain'tthat (hrs_61078570) | 6yo G | 153lb | OR 105 | draw 0 | jockey Daniel King | trainer M A Molloy (14d 0/0) | headgear - | last run 21 days | form 562-76 | MARKET 14.0% | 09:00 median 6.00 | Matchbook 6.60
    DATA: model 8.7% | style Held up (led 3% of runs) | runs in data 6 | last 3: 14 Apr Clonmel Hurdle 19.8f Yielding 2/9; 10 May Cork Hurdle 17.3f Good 7/8; 28 Nov Fairyhouse (IRE) Hurdle 20f Yielding 6/18 fig 102
- Fairlander (hrs_50433047) | 5yo G | 153lb | OR 105 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 3/29) | headgear - | last run 21 days | form 430-10 | MARKET 8.3% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 11.2% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 28 Apr Punchestown Hurdle 19.4f Yielding 15/24; 7 Jun Punchestown Hurdle 19.1f Good 1/16; 28 Nov Fairyhouse (IRE) Hurdle 20f Yielding 15/18 fig 93
    DATA against: Best recent form figure 93, 10 lb below field average
- Little Ginger (hrs_61684539) | 5yo G | 160lb | OR 112 | draw 0 | jockey Danny Mullins | trainer James Andrew Fahey (14d 0/2) | headgear - | last run 30 days | form -10214 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 14.00
    DATA: model 15.6% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 18 Sep Downpatrick Hurdle 17.8f Good 2/15; 9 Oct Downpatrick Hurdle 21.8f Good 1/6; 19 Nov Thurles (IRE) Hurdle 22.5f Good 4/4 fig 102
    DATA for: Official rating 112, 5 lb above field average; Good recent finishing positions
    DATA against: Last-run finishing speed -3.4% vs that field (faded)
- Siege Of Carthage (hrs_48289773) | 6yo G | 163lb | OR 115 | draw 0 | jockey Phillip Enright | trainer Josh Halley (14d 0/2) | headgear p | last run 39 days | form 335249 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 15.00
    DATA: model 4.2% | style Leader (led 43% of runs) | runs in data 10 | last 3: 11 Oct Cork Hurdle 24.2f Good 2/3; 1 Nov Cork (IRE) Hurdle 24.5f Good To Yielding 4/6 fig 115; 10 Nov Fairyhouse (IRE) Hurdle 24.5f Good To Yielding 9/11 fig 106
    DATA for: Best recent form figure 115, 12 lb above field average; Official rating 115, 8 lb above field average
- Kingside Lady (hrs_64780730) | 4yo F | 153lb | OR 105 | draw 0 | jockey Dylan Kidd(7) | trainer John McConnell (14d 2/24) | headgear - | last run 86 days | form 1014 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 75.00
    DATA: model 5.3% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 4 Jul Bellewstown NH Flat 17.2f Good 13/16; 8 Aug Wexford Hurdle 16.9f Good 1/11; 24 Sep Perth Hurdle 20.2f Good 4/5
- Boo Radley (hrs_55241648) | 5yo G | 154lb | OR 106 | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/9) | headgear ht | last run 44 days | form -9B184 | MARKET 2.0% | 09:00 median 29.00 | Matchbook 85.00
    DATA: model 8.1% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 4 Sep Kilbeggan Hurdle 19.7f Good To Yielding 1/9; 14 Oct Punchestown (IRE) Hurdle 20f Good 8/13 fig 101; 5 Nov Clonmel (IRE) Hurdle 24f Good 4/7 fig 103
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Fell or unseated in 1 of its last 5 jumps runs
- Burning Like Fire (hrs_17389186689) | 4yo F | 153lb | OR 99 | draw 0 | jockey Philip Donovan | trainer Denis Gerard Hogan (14d 2/21) | headgear - | last run 11 days | form -00249 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 150.00
    DATA: model 5.6% | style Held up (led 4% of runs) | runs in data 5 | last 3: 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 2/14 fig 99; 17 Nov Limerick (IRE) Hurdle 16f Heavy 4/12 fig 100; 8 Dec Punchestown (IRE) Hurdle 24f Yielding 9/20 fig 91
    DATA against: Official rating 99, 8 lb below field average
- Minella Maverick (hrs_17391809834) | 5yo G | 153lb | OR 87 | draw 0 | jockey Donagh Meyler | trainer John Patrick Ryan (14d 0/3) | headgear - | last run 16 days | form 0750 | MARKET 0.5% | 09:00 median 101.00 | Matchbook 500.00
    DATA: model 4.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 22 Oct Clonmel (IRE) Hurdle 17f Good To Yielding 7/12; 12 Nov Thurles (IRE) Hurdle 23f Good 5/7 fig 90; 3 Dec Thurles (IRE) Hurdle 22.5f Good To Yielding 10/16
    DATA against: Best recent form figure 90, 13 lb below field average; Official rating 87, 20 lb below field average; Last-run finishing speed -4.7% vs that field (faded)

## 3:35 Thurles | race_id rac_32308190928 | Irish Stallion Farms EBF Mares Flat Race
NH Flat |  | 1m7f165y | going Good | Turf | 13 runners | rating band - | age 4yo+
DATA pace: Lone leader - Maptite Chipie is the only habitual front-runner and may be allowed an easy lead.
- Certavi Et Vici (hrs_17391683631) | 5yo M | 165lb | OR - | draw 0 | jockey Mr H C Swan | trainer Gordon Elliott (14d 5/43) | headgear - | last run 55 days | form 32 | MARKET 26.9% | 09:00 median 2.75 | Matchbook 3.15
    comment: She has run over today's trip and going, but 55 days off and 165 lb are against her.
    DATA: model 8.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 25 Sep Listowel NH Flat 16f Good To Yielding 3/14; 25 Oct Wexford (IRE) NH Flat 17.5f Soft 2/8 fig 92
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Arivabodiva (hrs_64780968) | 5yo M | 165lb | OR - | draw 0 | jockey Mr M O'Flynn(7) | trainer Jonathan Sweeney (14d 0/1) | headgear - | last run - days | form - | MARKET 13.9% | 09:00 median 5.50 | Matchbook 6.20
    comment: Arivabodiva is unexposed with no recorded form to go on, so this is a pure debut, and she is open to any amount of improvement. She carries 165 lb, which gives little to work with beyond the unknown.
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Dancing Symbol (hrs_17390031519) | 4yo F | 165lb | OR - | draw 0 | jockey Mr A P Ryan(3) | trainer Andrew Slattery (14d 3/13) | headgear - | last run 122 days | form 24 | MARKET 12.9% | 09:00 median 5.50 | Matchbook 7.00
    comment: Dancing Symbol is yet to win in her last two starts, but a second two starts back and a fourth last time out show she's in the right sort of form, and she has run over today's trip and on this going.
    DATA: model 14.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 8 Aug Wexford NH Flat 16f Good 2/7; 19 Aug Sligo NH Flat 18.6f Good 4/8
    DATA for: Trainer 23% wins (3/13), last 14 days
    DATA against: Returns from a 122-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Molly des Bruyeres (hrs_17391513622) | 4yo F | 165lb | OR - | draw 0 | jockey Mr M J Love(7) | trainer Ciaran Murphy (14d 0/8) | headgear p (1st time) | last run 70 days | form 72 | MARKET 9.5% | 09:00 median 8.00 | Matchbook 9.20
    comment: The risk is a 70-day absence, plus 165 lb on her back.
    DATA: model 10.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 28 Aug Down Royal NH Flat 17.4f Good 7/11; 10 Oct Chepstow NH Flat 16.1f Good To Soft 2/8
    DATA for: Last-run finishing speed +4.8% vs that field (finished strongly); First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Storm Ella (hrs_17396603462) | 4yo F | 165lb | OR - | draw 0 | jockey Mr R W Barron(5) | trainer Charles Byrnes (14d 0/10) | headgear - | last run - days | form - | MARKET 8.1% | 09:00 median 9.00 | Matchbook 13.00
    comment: Storm Ella is an unraced filly with no recorded form, so she is wholly unexposed and open to improvement. She carries 165 lb on her debut, and she has plenty to prove.
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Banada Breeze (hrs_17395898394) | 4yo F | 165lb | OR - | draw 0 | jockey Mr P. W. Mullins | trainer Mrs Denise Foster (14d 0/3) | headgear h (1st time) | last run 11 days | form 66 | MARKET 7.3% | 09:00 median 12.00 | Matchbook 11.50
    comment: The risk is a pair of sixth-place finishes, and she is yet to win in that spell while carrying 165 lb.
    DATA: model 4.9% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 6/22 fig 89; 8 Dec Punchestown (IRE) Hurdle 19f Good To Yielding 6/15 fig 98
    DATA for: Best recent form figure 98, 6 lb above field average; First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Maptite Chipie (hrs_64780982) | 4yo F | 165lb | OR - | draw 0 | jockey Ms N M Bradley(7) | trainer Eoin Griffin (14d 0/4) | headgear - | last run 204 days | form 2 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 13.50
    comment: The one concern is a 204-day absence, so fitness is the question.
    DATA: model 6.8% | style Leader (led 57% of runs) | runs in data 1 | last 3: 29 May Tramore NH Flat 16f Good 2/11
    DATA for: Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Returns from a 204-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Elusive Moon (hrs_17391914134) | 4yo F | 165lb | OR - | draw 0 | jockey Mr B Doyle Murphy(7) | trainer Liz Doyle (14d 0/7) | headgear - | last run 41 days | form 66 | MARKET 4.9% | 09:00 median 21.00 | Matchbook 16.50
    comment: Elusive Moon is winless in her last two starts, a sixth last time out and another sixth two starts back, and that after 41 days off, so she is hard to fancy.
    DATA: model 9.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 7 Sep Galway NH Flat 16.7f Soft 6/18; 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 6/17 fig 87
    DATA against: Best recent form figure 87, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Artofthepossible (hrs_17396888201) | 4yo F | 165lb | OR - | draw 0 | jockey Mr J Dunne(7) | trainer Anthony McCann (14d 1/7) | headgear t (1st time) | last run - days | form - | MARKET 2.8% | 09:00 median 34.00 | Matchbook 32.00
    comment: Artofthepossible is an unexposed filly with no recorded form to go on, so she is open to improvement on her debut. She carries 165 lb, and with nothing yet shown on a racecourse, she is one to take on trust.
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Uisneach (hrs_17397288713) | 5yo M | 165lb | OR - | draw 0 | jockey Miss S A Carter(7) | trainer Mrs Audrey Dooley (14d 0/0) | headgear - | last run - days | form - | MARKET 2.2% | 09:00 median 41.00 | Matchbook 50.00
    comment: Unraced and unexposed, Uisneach has no form to assess on her debut, so any improvement is still to be uncovered. She shoulders 165 lb, a notable burden for a newcomer.
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Royal Ascend (hrs_17397287670) | 4yo F | 165lb | OR - | draw 0 | jockey Mr L Hackett(7) | trainer Ray Hackett (14d 0/2) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 41.00 | Matchbook 50.00
    comment: Royal Ascend is an unexposed filly with no recorded form, so she makes her debut with plenty of scope for improvement. She carries 165 lb, and there's nothing here to judge her on beyond that.
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Bohemien Girl (hrs_17397285584) | 4yo F | 165lb | OR - | draw 0 | jockey Mr D Doyle(5) | trainer Timothy Doyle (14d 0/5) | headgear - | last run - days | form - | MARKET 2.0% | 09:00 median 41.00 | Matchbook 60.00
    comment: Bohemien Girl is an unexposed debutante with no recorded form, so there's plenty of scope for improvement, and she shoulders 165 lb on her first outing.
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Membling (hrs_61521565) | 6yo M | 165lb | OR - | draw 0 | jockey Mr C J Shine(7) | trainer M A Molloy (14d 0/0) | headgear - | last run 21 days | form 8-0 | MARKET 0.5% | 09:00 median 201.00 | Matchbook 260.00
    comment: Lightly raced and yet to win, Membling returns 21 days after an unplaced effort last time, with an eighth two starts back, so she's unexposed and open to improvement. She carries 165 lb here.
    DATA: model 3.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 10 Feb Limerick Hurdle 15.7f Heavy 8/11; 28 Nov Fairyhouse (IRE) Hurdle 16f Yielding 21/25
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
