# Card review packet: Haydock, 2026-12-02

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
{"meeting": "haydock", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:05 Haydock | race_id rac_32306215188 | CopyBet For Premier League Profit Boosts Female Jockeys' Handicap Hurdle Race (Female Pro-Am Race) (Go North Brindisi Breeze Series Qualifier)
Hurdle | Class 4 | 3m0f58y | going Good | Turf | 6 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - The Final Word is the only habitual front-runner and may be allowed an easy lead.
- So You Know (hrs_47345452) | 5yo G | 170lb | OR 112 | draw 0 | jockey Aamilah Aswat(7) | trainer Kim Bailey & Mat Nicholls (14d 6/20) | headgear t | last run 26 days | form 1227-4 | MARKET 34.7% | 09:00 median 2.50 | Matchbook 2.88
    comment: Fourth last time out after a seventh, but he was second twice and a winner five starts back, and he has run on today's going before.
    DATA: model 30.8% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 8 Mar Warwick Hurdle 16f Good To Soft 2/13; 2 Apr Chepstow Hurdle 19.5f Good To Soft 7/12; 6 Nov Fontwell Hurdle 19f Good 4/8 fig 110
    DATA for: Best recent form figure 110, 11 lb above field average; Official rating 112, 10 lb above field average; Trainer 30% wins (6/20), last 14 days; Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs
- The Final Word (hrs_40766712) | 7yo G | 162lb | OR 104 | draw 0 | jockey Miss Gina Andrews | trainer Paul Nicholls (14d 6/36) | headgear t | wind surgery | last run 34 days | form 1733/4 | MARKET 24.8% | 09:00 median 3.50 | Matchbook 4.00
    comment: Fourth last time out, with a third two starts back and another third three starts back, The Final Word has been running consistently since his win five starts back, and 34 days off should have him fresh.
    DATA: model 24.0% | style Leader (led 57% of runs) | runs in data 1 | last 3: 29 Oct Ffos Las Hurdle 20f Heavy 4/11 fig 102
    DATA for: Pace: may get an uncontested lead
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Granite Sands (hrs_50401722) | 5yo G | 158lb | OR 100 | draw 0 | jockey Isabelle Ryder(5) | trainer David Killahena & Graeme McPherson (14d 0/10) | headgear h | wind surgery | last run 154 days | form 95-355 | MARKET 16.5% | 09:00 median 5.50 | Matchbook 5.80
    comment: Granite Sands has been consistent without a win, a fifth last time out, a fifth two starts back, and a third three starts back, and he has run on today's going before.
    DATA: model 16.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 17 May Stratford Hurdle 22f Good To Firm 3/6; 9 Jun Southwell Hurdle 20.4f Good 5/9; 1 Jul Worcester Hurdle 23f Good 5/10
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Returns from a 154-day break
- Crack Ops (hrs_55177724) | 4yo G | 164lb | OR 107 | draw 0 | jockey Lilly Pinchin | trainer Oliver Greenall & Josh Guerriero (14d 5/30) | headgear p | last run 18 days | form 22-120 | MARKET 11.4% | 09:00 median 8.00 | Matchbook 8.40
    comment: Crack Ops arrives with a strong recent profile, a second two starts back and a winner three starts back, plus a second and another second before that, and he has run on today's going. The risk is an unplaced effort last time out, and he shoulders 164 lb.
    DATA: model 11.8% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 16 May Uttoxeter Hurdle 23.3f Good 1/7; 1 Oct Southwell Hurdle 20.4f Good 2/3; 14 Nov Windsor Hurdle 24f Good 10/12
    DATA for: Official rating 107, 5 lb above field average; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs
- Jacksbar (hrs_38466190) | 7yo M | 149lb | OR 91 | draw 0 | jockey Miss Heidi Palin(5) | trainer Dan Skelton (14d 29/106) | headgear - | last run 28 days | form P122/P | MARKET 9.1% | 09:00 median 10.00 | Matchbook 11.00
    comment: Jacksbar is hard to fancy after being pulled up last time out, and she was also pulled up five starts back, though a second two starts back, another second three starts back and a win four starts back show she can perform.
    DATA: model 6.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft PU/16
    DATA for: Trainer 27% wins (29/106), last 14 days; Carries 11 lb less than average
    DATA against: Official rating 91, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Maillot Blanc (hrs_29313067) | 9yo G | 155lb | OR 97 | draw 0 | jockey Miss Jesika Rennie(7) | trainer N. W. Alexander (14d 0/8) | headgear p | last run 39 days | form 2-1P89 | MARKET 3.4% | 09:00 median 29.00 | Matchbook 27.00
    comment: Maillot Blanc is hard to fancy after a ninth last time out, an eighth two starts back and a pulled up three starts back, though he did score four starts back and has run over today's trip and going.
    DATA: model 9.8% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 7 Jun Perth Hurdle 23.9f Good PU/13; 24 Sep Perth Hurdle 23.9f Good 8/9; 24 Oct Kelso Hurdle 22.5f Good 9/9 fig 86
    DATA against: Best recent form figure 86, 13 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs; Aged 9, older than most of this field

## 12:35 Haydock | race_id rac_32306217125 | CopyBet Support Safer Gambling Novices' Limited Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m5f127y | going Good | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Gatineau Park, Green Book). A fair, even gallop is most likely.
- Emid'io Pepe (hrs_50401876) | 5yo G | 164lb | OR 140 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 29/106) | headgear - | last run 23 days | form /714-1 | MARKET 36.5% | 09:00 median 2.38 | Matchbook 2.70
    comment: Emid'io Pepe won last time out, and a win three starts back gives him two victories in his last four starts, while 23 days since that run suggests he's fresh but fit.
    DATA: model 27.6% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 10 Apr Aintree Hurdle 20f Good To Soft 4/22; 9 Nov Stratford Chase 21f Good To Soft 1/2 fig 140
    DATA for: Official rating 140, 8 lb above field average; Trainer 27% wins (29/106), last 14 days; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Gatineau Park (hrs_40920082) | 6yo G | 162lb | OR 138 | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 6/20) | headgear t | wind surgery | last run 34 days | form 5121-1 | MARKET 24.6% | 09:00 median 3.75 | Matchbook 3.85
    comment: Gatineau Park arrives in cracking form, a winner last time out and again two starts back, with a second three starts back and three wins in his last five starts, while the yard is in good nick too. The risk is the 162 lb he carries, and 34 days off since his last run.
    DATA: model 35.2% | style Leader (led 72% of runs) | runs in data 2 | last 3: 7 Mar Ayr Hurdle 20.5f Soft 1/7; 29 Oct Stratford Chase 19.5f Good To Soft 1/10 fig 134
    DATA for: Official rating 138, 6 lb above field average; Trainer 30% wins (6/20), last 14 days; Last-run finishing speed +4.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 6 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Doujadou (hrs_40095846) | 6yo G | 153lb | OR 129 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/15) | headgear - | last run 234 days | form C1231- | MARKET 16.6% | 09:00 median 5.00 | Matchbook 6.20
    comment: The main risk is a 234-day absence, with 153 lb to carry off a mark of 129.
    DATA: model 23.4% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 13 Feb Chepstow Hurdle 16.1f Soft 2/14; 20 Mar Newbury Hurdle 20.5f Good To Soft 3/8; 12 Apr Ffos Las Hurdle 20f Good To Soft 1/11
    DATA for: Last-run finishing speed +6.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 234-day break; First run over fences in our data
- The Blue Room (hrs_40786494) | 6yo G | 153lb | OR 129 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/54) | headgear - | last run 312 days | form 1/12P- | MARKET 14.1% | 09:00 median 6.50 | Matchbook 6.80
    comment: Pulled up last time out and absent for 312 days, The Blue Room is hard to fancy, though a second two starts back and wins three and four starts back show the ability is there.
    DATA: model 9.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Jan Cheltenham Hurdle 20.3f Soft PU/7
    DATA for: Trainer 22% wins (12/54), last 14 days
    DATA against: Returns from a 312-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Green Book (hrs_19107795) | 9yo G | 149lb | OR 125 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/18) | headgear - | wind surgery | last run 284 days | form 4/P06- | MARKET 8.2% | 09:00 median 11.00 | Matchbook 12.00
    comment: The big risk is a 284-day absence after a sixth last time out.
    DATA: model 4.7% | style Leader (led 72% of runs) | runs in data 2 | last 3: 18 Jan Windsor Hurdle 24f Soft 13/15; 21 Feb Chepstow Hurdle 23.6f Soft 6/11
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 125, 7 lb below field average; Returns from a 284-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data; Aged 9, older than most of this field

## 1:05 Haydock | race_id rac_32306219062 | CopyBet Pay First Past The Post Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 3m0f58y | going Good | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Lone leader - Solid Performer is the only habitual front-runner and may be allowed an easy lead.
- Meetmebythelake (hrs_17394728148) | 5yo G | 158lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 29/106) | headgear - | last run 31 days | form 1-2 | MARKET 33.1% | 09:00 median 2.63 | Matchbook 3.05
    DATA: model 24.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Nov Carlisle NH Flat 17f Good To Soft 2/7 fig 109
    DATA for: Trainer 27% wins (29/106), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Le Roi Remi (hrs_52495240) | 5yo G | 158lb | OR - | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/16) | headgear - | last run 27 days | form 167-3 | MARKET 28.1% | 09:00 median 3.25 | Matchbook 3.45
    DATA: model 15.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 21 Feb Kempton NH Flat 16f Good To Soft 6/13; 11 Apr Aintree NH Flat 16.9f Good To Soft 7/20; 5 Nov Newbury Hurdle 19f Good To Soft 3/10 fig 106
    DATA against: Trainer 0 wins from 16 runs, last 14 days
- Solid Performer (hrs_52495282) | 8yo G | 158lb | OR 115 | draw 0 | jockey Kielan Woods | trainer Donald McCain (14d 2/34) | headgear p (1st time) | last run 21 days | form 32F4-2 | MARKET 18.7% | 09:00 median 5.00 | Matchbook 5.10
    DATA: model 27.1% | style Leader (led 83% of runs) | runs in data 5 | last 3: 5 Mar Haydock Hurdle 21.2f Good To Soft F/8; 28 Mar Uttoxeter Hurdle 23.3f Good To Soft 4/6; 11 Nov Bangor-on-Dee Hurdle 23f Good 2/4 fig 104
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); First-time headgear; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Aged 8, older than most of this field
- Ludois (hrs_17394723976) | 5yo G | 158lb | OR - | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 1/22) | headgear - | last run 27 days | form 51-2 | MARKET 18.6% | 09:00 median 5.00 | Matchbook 5.10
    DATA: model 16.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newcastle Hurdle 20.5f Good 2/8 fig 109
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Ted's Gift (hrs_35416703) | 7yo G | 158lb | OR - | draw 0 | jockey Kevin Brogan | trainer Gary Hanmer (14d 1/7) | headgear - | last run 928 days | form 32165/ | MARKET 1.6% | 09:00 median 41.00 | Matchbook 85.00
    DATA: model 15.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 928-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:35 Haydock | race_id rac_32306220999 | FDL Packaging Group Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m2f191y | going Good | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Lone leader - Intense Appeal is the only habitual front-runner and may be allowed an easy lead.
- Rattlin Home (hrs_57470119) | 5yo G | 163lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 29/106) | headgear - | last run 36 days | form 12-1 | MARKET 62.7% | 09:00 median 1.40 | Matchbook 1.44
    DATA: model 31.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 21 Feb Kempton NH Flat 16f Good To Soft 2/13; 27 Oct Bangor-on-Dee Hurdle 16.5f Good 1/11 fig 116
    DATA for: Best recent form figure 116, 10 lb above field average; Trainer 27% wins (29/106), last 14 days; Last-run finishing speed +4.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Poets Whisper (hrs_61911339) | 5yo G | 156lb | OR - | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 1/10) | headgear - | last run 23 days | form 1-2 | MARKET 25.4% | 09:00 median 3.00 | Matchbook 4.00
    DATA: model 24.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 2 Apr Kelso NH Flat 16.2f Good 1/6; 9 Nov Carlisle Hurdle 17f Good To Soft 2/14 fig 115
    DATA for: Best recent form figure 115, 9 lb above field average; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Maxi Twist (hrs_17393785276) | 4yo G | 156lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/54) | headgear - | last run 42 days | form 1-4 | MARKET 5.5% | 09:00 median 11.00 | Matchbook 24.00
    DATA: model 12.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 21 Oct Worcester NH Flat 16f Good To Soft 4/6 fig 102
    DATA for: Trainer 22% wins (12/54), last 14 days
    DATA against: Best recent form figure 102, 4 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Heaven Can Wait (hrs_50401687) | 5yo G | 156lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 3/31) | headgear t | wind surgery | last run 391 days | form 4/7- | MARKET 1.6% | 09:00 median 38.50 | Matchbook 95.00
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 391-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Venezuelan (hrs_45887674) | 4yo G | 156lb | OR - | draw 0 | jockey Kevin Brogan | trainer Gary Hanmer (14d 1/7) | headgear p | last run 32 days | form 25 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 110.00
    DATA: model 9.4% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 22 Aug Chester Flat 15.9f Good To Soft 8/9; 4 Oct Uttoxeter Hurdle 15.8f Good 2/8; 31 Oct Wetherby Hurdle 16f Good 5/6 fig 104
- Striking Midnight (hrs_58686831) | 4yo G | 156lb | OR - | draw 0 | jockey Callum Bewley | trainer Joel Parkinson & Sue Smith (14d 2/14) | headgear - | last run 20 days | form 32-95 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    DATA: model 5.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 22 Oct Carlisle Hurdle 17f Good 9/13; 12 Nov Market Rasen Hurdle 20.5f Good To Soft 5/9 fig 103
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Intense Appeal (hrs_17394497645) | 5yo G | 156lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Oliver Signy (14d 0/2) | headgear t | last run 12 days | form U5R-76 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 190.00
    DATA: model 4.4% | style Leader (led 57% of runs) | runs in data 1 | last 3: 20 Nov Chepstow NH Flat 16f Soft 6/10 fig 97
    DATA for: Pace: may get an uncontested lead
    DATA against: Best recent form figure 97, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Ameilya (hrs_35828044) | 5yo M | 149lb | OR 95 | draw 0 | jockey Derek Fox | trainer Stuart Coltherd (14d 0/3) | headgear - | last run 155 days | form 070/0- | MARKET 0.5% | 09:00 median 126.00 | Matchbook 400.00
    DATA: model 3.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Jun Musselburgh Flat 7.1f Good 8/8
    DATA against: Last-run finishing speed -4.8% vs that field (faded); Returns from a 155-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Some Good Men Gone (hrs_47773915) | 4yo G | 156lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Jessica Bedi (14d 0/11) | headgear - | last run 18 days | form 6P | MARKET 0.4% | 09:00 median 151.00 | Matchbook 270.00
    DATA: model 1.8% | style Held up (led 4% of runs) | runs in data 4 | last 3: 25 Apr Navan Flat 10.2f Good To Yielding 22/23; 31 Oct Wetherby Hurdle 16f Good 6/6; 14 Nov Wetherby Hurdle 19.5f Good PU/3
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions; Pulled up in 1 of its last 2 jumps runs

## 2:05 Haydock | race_id rac_32306222936 | CopyBet Proudly Backs UK Horse Racing Veterans' Handicap Steeple Chase (Leg 10 Of The Stayers' Veterans' Chase Series)
Chase | Class 2 | 3m1f125y | going Good | Turf | 8 runners | rating band 0-150 | age 9yo+
DATA pace: Lone leader - Gustavian is the only habitual front-runner and may be allowed an easy lead.
- Fanion d'Estruval (hrs_18487686) | 11yo G | 156lb | OR 137 | draw 0 | jockey Sean Bowen | trainer Rebecca Curtis (14d 1/15) | headgear - | wind surgery | last run 49 days | form 7340/3 | MARKET 20.9% | 09:00 median 4.33 | Matchbook 4.40 | CHECK (skip line 4.11)
    comment: The one concern is a 49-day layoff, plus 156 lb and no win in his last five starts.
    DATA: model 13.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 14 Oct Ffos Las Chase 24f Soft 3/8 fig 135
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Your Darling (hrs_18415390) | 11yo G | 164lb | OR 145 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 7/42) | headgear - | last run 32 days | form 231P-2 | MARKET 18.4% | 09:00 median 4.50 | Matchbook 5.40
    comment: Your Darling arrives in good heart after finishing second last time out, and he has been in the first three in four of his last five, including a win three starts back. He has run on today's going, though the pulled-up effort two starts back and 164 lb are the worries.
    DATA: model 15.6% | style Held up (led 4% of runs) | runs in data 5 | last 3: 30 Mar Ludlow Chase 23.8f Good 1/6; 2 May Punchestown Chase 24.5f Yielding PU/21; 31 Oct Ascot Chase 24f Good 2/10 fig 149
    DATA for: Best recent form figure 149, 11 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +4.6% vs that field (finished strongly)
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Top of The Bill (hrs_23103948) | 10yo G | 164lb | OR 145 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 2/21) | headgear p | last run 235 days | form /192F- | MARKET 15.8% | 09:00 median 5.50 | Matchbook 6.20
    comment: Top of The Bill fell last time out after a second two starts back, and he returns from 235 days off, so fitness is a question; he has run over today's trip and going, but 164 lb and a 141 rating, sixth of eight, point to a midfield finish.
    DATA: model 11.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 Feb Haydock Chase 28.4f Good To Soft 2/11; 11 Apr Aintree Chase 34.3f Good To Soft F/34
    DATA against: Returns from a 235-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs; Fell or unseated in 1 of its last 2 jumps runs
- Our Power (hrs_11067266) | 11yo G | 159lb | OR 140 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 0/3) | headgear b | last run 221 days | form /F642- | MARKET 13.3% | 09:00 median 6.00 | Matchbook 7.80
    DATA: model 13.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 15 Jan Wincanton Chase 26.7f Heavy 4/7; 25 Apr Sandown Chase 28.7f Good 2/11
    DATA against: Returns from a 221-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- O'Connell (hrs_30315824) | 10yo G | 156lb | OR 137 | draw 0 | jockey Gavin Sheehan | trainer Joel Parkinson & Sue Smith (14d 2/14) | headgear - | last run 340 days | form 2/312- | MARKET 11.7% | 09:00 median 7.00 | Matchbook 8.80
    comment: In his favour, he was second last time out, a winner two starts back, and has run over today's trip and going.
    DATA: model 10.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 340-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Gustavian (hrs_18100908) | 11yo G | 151lb | OR 132 | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 1/17) | headgear t | last run 26 days | form 144F-8 | MARKET 9.1% | 09:00 median 10.00 | Matchbook 10.50
    comment: Gustavian was beaten into eighth last time out and fell two starts back, so confidence is thin, though he did win five starts back and has run over today's trip and going.
    DATA: model 11.6% | style Leader (led 29% of runs) | runs in data 4 | last 3: 21 Feb Kempton Chase 24f Good To Soft 4/13; 23 Mar Kempton Chase 24f Good F/5; 6 Nov Aintree Chase 25f Good To Soft 8/12 fig 129
    DATA for: Carries 9 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 129, 9 lb below field average; Official rating 132, 9 lb below field average; Last-run finishing speed -2.9% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Twig (hrs_19919459) | 11yo G | 162lb | OR 143 | draw 0 | jockey Beau Morgan(5) | trainer Ben Pauling (14d 7/42) | headgear p | last run 157 days | form 170-37 | MARKET 8.2% | 09:00 median 11.00 | Matchbook 11.50
    comment: The main risk is a 157-day absence, and a seventh last time out with 162 lb on his back.
    DATA: model 16.2% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 11 Apr Aintree Chase 34.3f Good To Soft 15/34; 23 May Bangor-on-Dee Chase 24.1f Good 3/7; 28 Jun Uttoxeter Chase 24f Good 7/13
    DATA against: Returns from a 157-day break
- Capodanno (hrs_20283697) | 10yo G | 168lb | OR 149 | draw 0 | jockey Harry Cobden | trainer Neil Mulholland (14d 0/16) | headgear t | last run 277 days | form P43/P- | MARKET 2.5% | 09:00 median 29.00 | Matchbook 46.00
    comment: Capodanno has been off for 277 days and pulled up last time out, but a third two starts back and a fourth three starts back show the ability is there, and he has run over today's trip and going.
    DATA: model 8.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Feb Newbury Chase 26f Good To Soft PU/9
    DATA for: Official rating 149, 8 lb above field average
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Carries 8 lb more than average; Returns from a 277-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 2:40 Haydock | race_id rac_32306224873 | CopyBet Overnight Best Odds Guaranteed Handicap Hurdle Race (Go North Cab On Target Series Qualifier)
Hurdle | Class 4 | 2m2f191y | going Good | Turf | 11 runners | rating band 0-120 | age 3yo+
DATA pace: Lone leader - Winds of Winter is the only habitual front-runner and may be allowed an easy lead.
- Corner Forward (hrs_58196502) | 5yo G | 156lb | OR 108 | draw 0 | jockey Harry Cobden | trainer Anthony Honeyball (14d 1/17) | headgear - | last run 24 days | form 6683-1 | MARKET 33.3% | 09:00 median 2.62 | Matchbook 2.74
    comment: He has run over today's trip and going before.
    DATA: model 11.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 12 Feb Taunton Hurdle 16.5f Heavy 8/9; 21 Apr Ffos Las Hurdle 15.8f Good 3/7; 8 Nov Ffos Las Hurdle 20f Soft 1/8 fig 101
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 101, 4 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Queen Maeve (hrs_59961496) | 4yo F | 154lb | OR 106 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 29/106) | headgear - | last run 36 days | form 5341-4 | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.20
    comment: She has run over today's trip and going, and the yard is in form.
    DATA: model 9.5% | style Held up (led 4% of runs) | runs in data 4 | last 3: 19 Mar Ludlow Hurdle 15.8f Good 4/12; 25 Apr Sandown Hurdle 16f Good 1/8; 27 Oct Bangor-on-Dee Hurdle 19.5f Good 4/10 fig 102
    DATA for: Trainer 27% wins (29/106), last 14 days; Last-run finishing speed +3.1% vs that field (finished strongly); Carries 5 lb less than average
    DATA against: Official rating 106, 5 lb below field average
- All Well And Good (hrs_42326627) | 6yo G | 165lb | OR 117 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/54) | headgear - | last run 35 days | form 2/21-3 | MARKET 11.0% | 09:00 median 7.50 | Matchbook 8.80
    comment: All Well And Good has finished in the frame in each of his last four starts, third last time out, and a winner two starts back, so he looks a solid selection on overall profile. He has run on today's going, though 35 days off and 165 lb are small reservations.
    DATA: model 10.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Oct Newton Abbot Hurdle 17f Good To Soft 3/8 fig 116
    DATA for: Best recent form figure 116, 11 lb above field average; Official rating 117, 6 lb above field average; Trainer 22% wins (12/54), last 14 days
    DATA against: Carries 6 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Tintintin (hrs_32356191) | 7yo G | 162lb | OR 114 | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 3/31) | headgear t | last run 70 days | form 7P9-71 | MARKET 10.4% | 09:00 median 7.50 | Matchbook 9.60
    comment: The risk is a 70-day absence and 162 lb on his back.
    DATA: model 8.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 14 Jan Newbury Hurdle 16.3f Good To Soft 9/11; 23 Aug Worcester Hurdle 20f Good 7/8; 23 Sep Perth Hurdle 16.2f Good 1/10
    DATA for: Last-run finishing speed +3.8% vs that field (finished strongly)
- High Dancer (hrs_39959395) | 6yo G | 167lb | OR 119 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 1/10) | headgear p | last run 26 days | form 3-2167 | MARKET 7.9% | 09:00 median 9.50 | Matchbook 13.50
    comment: The main risk is a weight of 167 lb after 26 days off.
    DATA: model 13.6% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 21 Jun Hexham Hurdle 16.2f Good 1/5; 18 Jul Cartmel Hurdle 22.1f Good 6/13; 6 Nov Hexham Hurdle 20f Good 7/9 fig 108
    DATA for: Official rating 119, 8 lb above field average
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Last-run finishing speed -3.5% vs that field (faded); Carries 8 lb more than average
- Blues Singer (hrs_40186391) | 6yo G | 165lb | OR 117 | draw 0 | jockey Tom Bellamy | trainer Alan King (14d 2/22) | headgear - | last run 22 days | form 3914-V | MARKET 7.8% | 09:00 median 10.00 | Matchbook 13.00
    comment: Blues Singer won three starts back and was fourth two runs ago, but the void last time out leaves his latest form unclear, and a ninth four starts back shows his inconsistency.
    DATA: model 19.8% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 21 Feb Kempton Hurdle 16f Good To Soft 9/12; 11 Mar Huntingdon Hurdle 15.8f Good 1/15; 13 Apr Hexham Hurdle 16.2f Good 4/11
    DATA for: Official rating 117, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Itsinthename (hrs_57877911) | 5yo G | 156lb | OR 108 | draw 0 | jockey Jack Quinlan | trainer Nick Scholfield (14d 1/12) | headgear tp | last run 26 days | form 167-P5 | MARKET 6.9% | 09:00 median 12.00 | Matchbook 14.00
    comment: Fifth last time out and fit enough after 26 days, Itsinthename has a win five starts back to point to, but he has been pulled up two starts back and finished no better than a sixth or seventh in between.
    DATA: model 4.6% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 9 Apr Taunton Hurdle 16.5f Good 7/7; 16 May Bangor-on-Dee Hurdle 16.7f Good PU/9; 6 Nov Aintree Hurdle 17f Good To Soft 5/10 fig 106
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Cowper Hall (hrs_42226821) | 6yo G | 167lb | OR 119 | draw 0 | jockey Aamilah Aswat(7) | trainer Charles & Adam Pogson (14d 0/1) | headgear - | last run 236 days | form 41U52- | MARKET 2.3% | 09:00 median 26.00 | Matchbook 65.00
    DATA: model 11.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Jan Tramore Chase 15.8f Soft UR/9; 29 Jan Thurles Chase 20.9f Heavy 5/9; 10 Apr Wexford Hurdle 20f Good To Yielding 2/14
    DATA for: Official rating 119, 8 lb above field average; Last-run finishing speed +4.3% vs that field (finished strongly)
    DATA against: Carries 8 lb more than average; Returns from a 236-day break; Fell or unseated in 1 of its last 3 jumps runs
- How About No (hrs_37613569) | 6yo G | 161lb | OR 113 | draw 0 | jockey Gavin Sheehan | trainer Lizzie Quinlan (14d 1/8) | headgear v (1st time) | last run 223 days | form /54PP- | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    comment: The main risk is obvious: he was pulled up in his last two outings and returns after 223 days off.
    DATA: model 3.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 1 Feb Musselburgh Hurdle 19.8f Good To Soft PU/12; 23 Apr Perth Hurdle 16.2f Good PU/12
    DATA for: First-time headgear
    DATA against: Returns from a 223-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 2 of its last 2 jumps runs
- Winds of Winter (hrs_35700000) | 8yo M | 152lb | OR 104 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/0) | headgear - | last run 25 days | form 532460 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 80.00
    comment: Winds of Winter has been in the frame twice in her last six, a second four starts back and a third five back, but she's tailed off since with a sixth and then an unplaced run last time out.
    DATA: model 5.4% | style Leader (led 23% of runs) | runs in data 8 | last 3: 2 Oct Hexham Hurdle 16.2f Good 4/7; 22 Oct Carlisle Hurdle 17f Good 6/7 fig 99; 7 Nov Kelso Hurdle 21f Good 10/11 fig 98
    DATA for: Carries 7 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 99, 6 lb below field average; Official rating 104, 7 lb below field average
- Famous Liss (hrs_29621991) | 8yo G | 149lb | OR 101 | draw 0 | jockey Derek Fox | trainer Stuart Coltherd (14d 0/3) | headgear - | last run 23 days | form 5U/6-F | MARKET 1.1% | 09:00 median 67.00 | Matchbook 180.00
    comment: Famous Liss is hard to fancy, having fell last time out and unseated three starts back, with a sixth two starts back and a fifth four starts back the best of it and no win in his last four.
    DATA: model 2.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 9 Nov Carlisle Hurdle 17f Good To Soft F/14
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 101, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs

## 3:13 Haydock | race_id rac_32306226810 | CopyBet BOG Now For Racing Handicap Steeple Chase (Go North Monet's Garden Series Qualifier) (GBB Race)
Chase | Class 4 | 2m3f203y | going Good | Turf | 9 runners | rating band 0-110 | age 4yo+
DATA pace: Even - Two likely leaders (Krak, Rock On Jet). A fair, even gallop is most likely.
- Joyau Allen (hrs_34253282) | 7yo G | 163lb | OR 110 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/21) | headgear - | last run 31 days | form 7836-1 | MARKET 48.2% | 09:00 median 1.80 | Matchbook 1.96
    comment: Fresh from a win last time out, Joyau Allen has run over today's trip and going and arrives after 31 days off, but he is mixed otherwise, with a sixth two starts back, and 163 lb is a hefty burden.
    DATA: model 24.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 3 Feb Taunton Hurdle 19f Heavy 3/7; 29 Mar Ascot Hurdle 23.6f Good 6/8; 1 Nov Worcester Chase 20f Good To Soft 1/15 fig 105
    DATA for: Trainer 24% wins (5/21), last 14 days; Last-run finishing speed +5.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Lasko des Obeaux (hrs_51341479) | 5yo G | 160lb | OR 107 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 2/28) | headgear - | last run 31 days | form 2336-7 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.60
    comment: Seventh last time out and a sixth the start before, Lasko des Obeaux has slipped from a run of thirds and a second, and he remains winless in his last five.
    DATA: model 10.2% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 3 Feb Carlisle Hurdle 17f Good To Soft 3/12; 9 Mar Plumpton Hurdle 20.5f Good To Soft 6/6; 1 Nov Worcester Chase 20f Good To Soft 7/15 fig 104
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly)
- Count Adhemar (hrs_47744242) | 6yo G | 156lb | OR 103 | draw 0 | jockey Kielan Woods | trainer Donald McCain (14d 2/34) | headgear - | last run 23 days | form 5221-2 | MARKET 12.1% | 09:00 median 7.00 | Matchbook 8.20
    comment: Count Adhemar arrives in cracking form, second last time out, a winner two starts back, and with a second three and four starts back, and he has run over today's trip and going.
    DATA: model 14.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 14 Mar Newcastle Chase 16.3f Good To Soft 2/6; 4 Apr Haydock Chase 19.9f Good 1/6; 9 Nov Stratford Chase 19.5f Good To Soft 2/6 fig 103
    DATA for: Has won at this trip or further; Good recent finishing positions
- Rock On Jet (hrs_38203060) | 7yo G | 156lb | OR 103 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/0) | headgear h | last run 32 days | form /P34-3 | MARKET 6.8% | 09:00 median 11.00 | Matchbook 16.00
    comment: The main risk is the 156 lb he must carry, yet he is still without a win in his last four starts.
    DATA: model 9.6% | style Leader (led 54% of runs) | runs in data 3 | last 3: 2 Jan Ayr Chase 16.5f Soft 3/4; 13 Apr Hexham Chase 15.6f Good 4/11; 31 Oct Ayr Chase 20.5f Good To Soft 3/10 fig 104
    DATA for: Good recent finishing positions
- Timmys Jet Away (hrs_52709125) | 5yo G | 158lb | OR 105 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 5/30) | headgear t | last run 25 days | form 1544-5 | MARKET 5.4% | 09:00 median 15.00 | Matchbook 19.00
    DATA: model 6.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 7 Nov Uttoxeter Chase 20f Good 5/7
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Windsurfer (hrs_37095975) | 7yo G | 157lb | OR 104 | draw 0 | jockey Mr Charlie Case(7) | trainer Ben Case (14d 1/7) | headgear - | wind surgery | last run 31 days | form 4332-0 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 21.00
    comment: Windsurfer arrives with a solid profile, having finished second two starts back and third in the two runs before that, and he has run over today's trip and going before. Last time's unplaced effort after 31 days off is the main risk, while 157 lb is a hefty burden for a yet-to-win gelding.
    DATA: model 9.5% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 29 Jan Wincanton Chase 20.2f Heavy 3/7; 17 Feb Market Rasen Chase 19.2f Soft 2/6; 1 Nov Worcester Chase 20f Good To Soft 10/15
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -7.0% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 3 runs
- Ned Tanner (hrs_23634240) | 10yo G | 161lb | OR 108 | draw 0 | jockey Danny McMenamin | trainer N. W. Alexander (14d 0/8) | headgear p | last run 25 days | form P5-334 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 25.00
    comment: Ned Tanner has been consistent without a win, finishing fourth last time out, with a third two starts back and another third three starts back, and he has run over today's trip and going before.
    DATA: model 8.8% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 14 May Perth Chase 23.8f Good To Soft 3/6; 15 Oct Perth Chase 20f Soft 3/7 fig 108; 7 Nov Kelso Chase 23.5f Good 4/4 fig 97
    DATA for: Best recent form figure 108, 4 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs; Aged 10, older than most of this field
- Krak (hrs_47985616) | 6yo G | 165lb | OR 112 | draw 0 | jockey Will Featherstone(7) | trainer Charles & Adam Pogson (14d 0/1) | headgear - | last run 35 days | form 432255 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 36.00
    comment: Krak has been in the frame in three of his last six, with a second four starts back and another second three starts back, and he returns after 35 days having run over today's trip and going.
    DATA: model 9.5% | style Leader (led 83% of runs) | runs in data 9 | last 3: 8 Sep Bangor-on-Dee Chase 17.4f Good 2/4; 13 Oct Hereford Hurdle 19.7f Good To Firm 5/8; 28 Oct Huntingdon Chase 20f Good 5/9 fig 100
    DATA for: Official rating 112, 6 lb above field average
    DATA against: Best recent form figure 100, 4 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Last-run finishing speed -4.4% vs that field (faded); Carries 6 lb more than average
- Diligent Militia (hrs_41052277) | 7yo G | 157lb | OR 104 | draw 0 | jockey Rex Dingle | trainer Mitchell Hunt & Tim Vaughan (14d 1/6) | headgear tp | wind surgery | last run 212 days | form 5P44-P | MARKET 1.6% | 09:00 median 51.00 | Matchbook 80.00
    comment: Diligent Militia is hard to fancy, pulled up last time out and winless in his last five, with a 212-day absence adding rust to the doubts. A pair of fourths two and three starts back and previous experience on today's going are about all he has going for him under 157 lb.
    DATA: model 6.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 2 Apr Chepstow Chase 16.1f Good To Soft 4/5; 4 May Warwick Chase 20f Good PU/8
    DATA against: Returns from a 212-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
