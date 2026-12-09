# Card review packet: Dundalk (AW), 2026-12-09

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
{"meeting": "dundalk_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 3:00 Dundalk (AW) | race_id rac_32306955122 | Christmas Party Nights At Dundalk Stadium Claiming Race
Flat |  | 1m4f | going Standard | AW | 9 runners | rating band - | age 3yo+
DATA pace: Lone leader - Tyson Fury is the only habitual front-runner and may be allowed an easy lead.
- Tyson Fury (hrs_19207909) | 9yo G | 134lb | OR 85 | draw 9 | jockey Erin Dunseath(10) | trainer Noel C. Kelly (14d 0/6) | headgear p | last run 30 days | form 106081 | MARKET 33.5% | 09:00 median 2.50 | Matchbook 2.76
    comment: Tyson Fury won last time out and has two wins in his last six starts, returning after 30 days with experience of today's trip and going.
    DATA: model 39.0% | style Leader (led 38% of runs) | runs in data 16 | last 3: 23 Sep Listowel Hurdle 16f Good 4/16; 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 1/13 fig 56; 9 Nov Carlisle Hurdle 17f Good To Soft 1/14 fig 108
    DATA for: Official rating 85, 14 lb above field average; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Aged 9, older than most of this field
- Sonoran (hrs_44907534) | 4yo G | 142lb | OR 77 | draw 2 | jockey Colin Keane | trainer Denis Gerard Hogan (14d 2/20) | headgear t | last run 26 days | form 951018 | MARKET 17.4% | 09:00 median 4.50 | Matchbook 5.60
    comment: The main risk is an eighth last time out, though 26 days since that run should leave him fresh, and he carries 142 lb.
    DATA: model 18.3% | style Held up (led 8% of runs) | runs in data 10 | last 3: 9 Oct Dundalk Flat 8f Standard 12/13; 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 1/11 fig 76; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 8/10 fig 69
    DATA for: Best recent form figure 76, 17 lb above field average; Official rating 77, 6 lb above field average
- Satono Chevalier (hrs_25263385) | 8yo G | 124lb | OR 71 | draw 6 | jockey Mel Sheridan(7) | trainer M K Flannery (14d 0/3) | headgear p | last run 12 days | form 006777 | MARKET 14.0% | 09:00 median 6.00 | Matchbook 6.60
    comment: Satono Chevalier has been beaten in his last six outings, finishing seventh last time out, and he is back quickly after 12 days.
    DATA: model 8.4% | style Prominent (led 3% of runs) | runs in data 16 | last 3: 21 Sep Listowel Flat 9f Yielding 7/13; 4 Oct Curragh Flat 12f Yielding 7/12; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 7/14 fig 68
    DATA for: Best recent form figure 68, 9 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions
- Storm Eric (hrs_27329827) | 7yo G | 124lb | OR 59 | draw 5 | jockey Rory Mulligan(5) | trainer Jamie Flynn (14d 0/0) | headgear t | last run 26 days | form 231039 | MARKET 11.9% | 09:00 median 7.50 | Matchbook 7.60
    comment: Beaten into ninth last time out, Storm Eric looks hard to fancy, though he was third two starts back, won four starts back, and has run over today's trip and going before.
    DATA: model 3.9% | style Prominent (led 8% of runs) | runs in data 14 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 10/14 fig 51; 6 Nov Dundalk (AW) (IRE) Flat 12f Standard 3/10 fig 55; 13 Nov Dundalk (AW) (IRE) Flat 12f Standard 9/14 fig 54
    DATA against: Best recent form figure 55, 4 lb below field average; Official rating 59, 12 lb below field average
- Palmezzano (hrs_46697357) | 4yo G | 126lb | OR 72 | draw 3 | jockey J M Sheridan | trainer Denis Gerard Hogan (14d 2/20) | headgear b | last run 14 days | form -46190 | MARKET 10.0% | 09:00 median 7.50 | Matchbook 10.50
    comment: The risk is a poor recent trend, with an unplaced run last time and a ninth two starts back.
    DATA: model 5.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 13 Feb Dundalk Flat 12f Standard 1/10; 30 Oct Dundalk (AW) (IRE) Flat 12f Standard 9/9 fig 57; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 10/11
    DATA for: Has won at this trip or further
- Jolly Jack Tar (hrs_39604719) | 5yo G | 130lb | OR 90 | draw 1 | jockey W. J. Lee | trainer Denis Gerard Hogan (14d 2/20) | headgear b (1st time) | last run 7 days | form /10-00 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 14.00
    comment: Quick back-up run just seven days after his last outing keeps him fit, and he has won once in his last four starts, four starts back, while he has run on today's going before.
    DATA: model 18.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 4 Sep Ascot Flat 8f Good 13/13; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 13/14 fig 58
    DATA for: Official rating 90, 19 lb above field average; First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Solomon Coop (hrs_37110836) | 5yo G | 128lb | OR 62 | draw 4 | jockey Adam Browne-Souza(7) | trainer M J Tynan (14d 0/0) | headgear b (1st time) | last run 59 days | form 00-059 | MARKET 2.9% | 09:00 median 34.00 | Matchbook 38.00
    comment: Solomon Coop is hard to fancy, winless in his last five starts and a ninth last time out after a fifth two starts back, with 59 days since that run.
    DATA: model 3.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Sep Down Royal Flat 10.7f Good 11/14; 16 Sep Clonmel Flat 9.8f Yielding 5/9; 11 Oct Naas Flat 10.7f Soft 9/12
    DATA for: First-time headgear
    DATA against: Official rating 62, 9 lb below field average
- Holly Holy (hrs_47655391) | 4yo F | 122lb | OR 59 | draw 7 | jockey Chris Hayes | trainer Eddie & Patrick Harty (14d 0/3) | headgear t | last run 40 days | form 6305-0 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 50.00
    comment: A third four starts back and previous experience on today's going are the only real positives.
    DATA: model 2.5% | style Unknown | runs in data 1 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 11/14 fig 45
    DATA against: Best recent form figure 45, 14 lb below field average; Official rating 59, 12 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Victors Spirit (hrs_55916196) | 5yo G | 128lb | OR 66 | draw 8 | jockey Killian Leonard | trainer Tom McGuinness (14d 0/2) | headgear h | last run 21 days | form 257300 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    comment: Victors Spirit has run over today's trip and going, and a third three starts back sits among a recent run of finishes that includes a second six starts back, but he has been unplaced in his last two and is yet to win in that spell.
    DATA: model 1.6% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 5 Jul Southwell Flat 11.1f Standard 3/8; 19 Oct Gowran Park (IRE) Flat 12f Soft 13/14; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 13/13
    DATA against: Official rating 66, 5 lb below field average

## 3:35 Dundalk (AW) | race_id rac_32307344459 | Happy Christmas From All At Dundalk Stadium Handicap (Div I)
Flat |  | 1m2f150y | going Standard | AW | 14 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Montevetro (hrs_54494314) | 3yo G | 136lb | OR 57 | draw 11 | jockey J M Sheridan | trainer Denis Gerard Hogan (14d 2/20) | headgear p | last run 5 days | form 908072 | MARKET 19.9% | 09:00 median 3.75 | Matchbook 4.60 | CHECK (skip line 3.56)
    comment: Montevetro bounced back with a second last time out just five days ago, and he has run over today's trip and on this going, but he is winless in his last six and was well beaten before that.
    DATA: model 9.7% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 13/14 fig 22; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 7/10 fig 54; 4 Dec Dundalk (AW) (IRE) Flat 12f Standard 2/14 fig 57
    DATA for: Best recent form figure 57, 7 lb above field average; Official rating 57, 5 lb above field average
- Local Lad (hrs_41596842) | 4yo G | 141lb | OR 59 | draw 2 | jockey Danny O'Leary(10) | trainer G. O'Leary (14d 0/8) | headgear b | last run 5 days | form 000065 | MARKET 12.0% | 09:00 median 6.00 | Matchbook 7.80
    DATA: model 11.6% | style Held up (led 4% of runs) | runs in data 6 | last 3: 20 Oct Curragh (IRE) Flat 10f Yielding 23/24; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 6/14 fig 55; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 58
    DATA for: Best recent form figure 58, 8 lb above field average; Official rating 59, 7 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 8 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- John La Bear (hrs_54712392) | 3yo G | 136lb | OR 57 | draw 12 | jockey Colin Keane | trainer Ross O'Sullivan (14d 1/14) | headgear tp (1st time) | last run 14 days | form -70998 | MARKET 11.8% | 09:00 median 7.00 | Matchbook 7.40
    DATA: model 8.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 16 Sep Clonmel Flat 9.8f Yielding 9/14; 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 9/12 fig 53; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 8/14 fig 54
    DATA for: Best recent form figure 54, 4 lb above field average; Official rating 57, 5 lb above field average; First-time headgear
    DATA against: Poor recent finishing positions
- Suerte (hrs_43417969) | 4yo F | 131lb | OR 49 | draw 9 | jockey Nina Doherty(10) | trainer Ms Sheila Lavery (14d 1/2) | headgear t | last run 19 days | form 007285 | MARKET 9.5% | 09:00 median 8.50 | Matchbook 9.00
    comment: Suerte arrives fit after 19 days, having run over today's trip and going before, and a second three starts back shows she has some ability. Yet winless in her last six, with a fifth last time out, she carries 131 lb from draw 9 and looks a midfield type.
    DATA: model 6.2% | style Held up (led 5% of runs) | runs in data 10 | last 3: 7 Oct Navan Flat 10.1f Yielding 2/16; 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 8/14 fig 44; 20 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/13 fig 47
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Doctor Grace (hrs_31188206) | 6yo M | 136lb | OR 54 | draw 6 | jockey Cillian Rowan(10) | trainer Adrian McGuinness (14d 4/21) | headgear v | last run 5 days | form 904138 | MARKET 9.1% | 09:00 median 8.50 | Matchbook 9.60
    comment: Doctor Grace was beaten into eighth last time out, just five days ago, though she was a third two starts back and a winner three starts back, and she has run over today's trip and going.
    DATA: model 11.8% | style Midfield (led 8% of runs) | runs in data 20 | last 3: 13 Nov Dundalk (AW) (IRE) Flat 12f Standard 1/14 fig 54; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 3/14 fig 57; 4 Dec Dundalk (AW) (IRE) Flat 12f Standard 8/14 fig 47
    DATA for: Best recent form figure 57, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
- Wegotogether (hrs_51800651) | 4yo F | 141lb | OR 59 | draw 8 | jockey Donagh O'Connor | trainer Gavin Cromwell (14d 4/47) | headgear tp | last run 33 days | form 814046 | MARKET 8.3% | 09:00 median 8.50 | Matchbook 11.50
    DATA: model 15.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 21 Sep Listowel Flat 8f Yielding 10/15; 30 Sep Bellewstown Flat 7.9f Soft To Heavy 4/14; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 6/14 fig 55
    DATA for: Best recent form figure 55, 5 lb above field average; Official rating 59, 7 lb above field average
    DATA against: Carries 8 lb more than average
- Captain Ciano (hrs_42451906) | 4yo G | 127lb | OR 45 | draw 5 | jockey James Ryan | trainer T G McCourt (14d 0/6) | headgear ht | last run 21 days | form 000587 | MARKET 6.9% | 09:00 median 12.00 | Matchbook 12.00
    comment: Captain Ciano is winless in his last six, finishing seventh last time out and eighth two starts back, so he is hard to fancy.
    DATA: model 4.8% | style Held up (led 5% of runs) | runs in data 12 | last 3: 19 Oct Gowran Park (IRE) Flat 8.5f Soft 5/16 fig 46; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 8/14 fig 44; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 7/13 fig 42
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 45, 7 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Thompson Gunner (hrs_42226135) | 5yo G | 137lb | OR 55 | draw 1 | jockey Nicola Burns(5) | trainer John McConnell (14d 1/21) | headgear - | last run 35 days | form 355750 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 18.50
    comment: The main risk is a stable out of form at 1/21 and a 35-day absence after an unplaced run last time.
    DATA: model 7.1% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 10 Sep Laytown Flat 6f Standard 7/10; 9 Oct Dundalk Flat 10.7f Standard 5/14; 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 14/14 fig 39
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 39, 11 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Last-run finishing speed -2.7% vs that field (faded)
- Real Petite (hrs_48819022) | 4yo F | 134lb | OR 52 | draw 14 | jockey Jimmy Dalton(7) | trainer Thomas Mullins (14d 0/6) | headgear p | last run 41 days | form 086418 | MARKET 4.8% | 09:00 median 11.00 | Matchbook 29.00
    comment: Real Petite won two starts back after finishing fourth before that, but she was eighth last time out and returns after 41 days off.
    DATA: model 11.0% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 19 Sep Gowran Park Flat 8f Yielding To Soft 4/16; 19 Oct Gowran Park (IRE) Flat 8.5f Soft 1/16 fig 62; 29 Oct Punchestown (IRE) Flat 7f Yielding 8/11 fig 45
    DATA for: Best recent form figure 62, 12 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped)
- Syosset (hrs_44450707) | 5yo G | 135lb | OR 53 | draw 7 | jockey Jack Kearney | trainer John McConnell (14d 1/21) | headgear - | last run 21 days | form 13-700 | MARKET 3.7% | 09:00 median 19.00 | Matchbook 27.00
    comment: Syosset has gone unplaced in his last two outings after a seventh three starts back, though he did win five starts back and has run over today's trip and going before.
    DATA: model 4.5% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 8 Sep Bangor-on-Dee Hurdle 16.7f Good 4/6; 18 Sep Dundalk Flat 10.7f Standard 11/14; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 11/13 fig 39
    DATA against: Best recent form figure 39, 11 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights)
- Rosanella (hrs_17392594170) | 3yo F | 124lb | OR 45 | draw 4 | jockey Chris Hayes | trainer Josh Halley (14d 0/1) | headgear t (1st time) | last run 33 days | form 0077 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 26.00
    comment: Rosanella is winless in her last four, finishing seventh on her last two starts, and that makes her hard to fancy on a 33-day break.
    DATA: model 1.6% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 7 Oct Navan Flat 5.8f Yielding 12/13; 16 Oct Dundalk (AW) (IRE) Flat 6f Standard 7/9 fig 50; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/14 fig 42
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 9 lb less than average; First-time headgear
    DATA against: Official rating 45, 7 lb below field average; Poor recent finishing positions
- Ginnos Oasis (hrs_17393614224) | 3yo G | 130lb | OR 51 | draw 3 | jockey Rory Mulligan(5) | trainer Cian Hughes (14d 0/2) | headgear - | last run 49 days | form 009 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 65.00
    comment: Ginnos Oasis is hard to fancy, beaten in all three recent runs including a ninth last time out and now returning after 49 days off.
    DATA: model 1.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 10 Oct Naas Flat 8f Soft 12/13; 18 Oct Leopardstown (IRE) Flat 9f Good 12/15; 21 Oct Navan (IRE) Flat 14f Yielding 9/12 fig 48
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Jess Abi (hrs_53993940) | 4yo F | 128lb | OR 46 | draw 13 | jockey Joseph Harnett(7) | trainer Mark Fahey (14d 0/7) | headgear - | last run 35 days | form 078-00 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 60.00
    comment: Jess Abi has been unplaced last time out and two starts back, with a seventh four starts back the best of her recent finishes, so she is yet to win in her last five starts.
    DATA: model 3.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 9 Oct Dundalk Flat 7f Standard 10/14; 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 11/14 fig 37
    DATA against: Best recent form figure 37, 13 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 46, 6 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Brigids Charm (hrs_17389792672) | 3yo F | 124lb | OR 45 | draw 10 | jockey Keithen Kennedy(5) | trainer Mark Fahey (14d 0/7) | headgear - | last run 68 days | form 700 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 85.00
    comment: Brigids Charm is hard to fancy, unplaced in her last two outings and a seventh three starts back, and she returns after 68 days off.
    DATA: model 3.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 15 Aug Dundalk Flat 7f Standard 7/14; 26 Sep Curragh Flat 9f Yielding 17/17; 2 Oct Dundalk Flat 7f Standard 11/13
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 45, 7 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 4:10 Dundalk (AW) | race_id rac_32306957059 | Happy Christmas From All At Dundalk Stadium Handicap (Div II)
Flat |  | 1m2f150y | going Standard | AW | 14 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Robot Rock (hrs_53269181) | 4yo G | 140lb | OR 57 | draw 9 | jockey Robbie Colgan | trainer A. J. Martin (14d 0/7) | headgear t | last run 21 days | form 080622 | MARKET 25.0% | 09:00 median 3.00 | Matchbook 3.45 | CHECK (skip line 2.85)
    comment: Robot Rock arrives in good heart with a second last time out and another second two starts back, fresh from a 21-day break, and he has run over today's trip and going before. The risk is that he is yet to win in his last six starts.
    DATA: model 23.7% | style Midfield (led 8% of runs) | runs in data 7 | last 3: 11 Jul Navan Flat 10.2f Good 6/12; 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 2/14 fig 55; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 2/13 fig 58
    DATA for: Best recent form figure 58, 13 lb above field average; Official rating 57, 10 lb above field average; Good recent finishing positions
    DATA against: Carries 11 lb more than average
- Prada's World (hrs_45007403) | 4yo F | 134lb | OR 51 | draw 11 | jockey Adam Caffrey | trainer Noel C. Kelly (14d 0/6) | headgear p | last run 21 days | form 0-0425 | MARKET 20.4% | 09:00 median 3.75 | Matchbook 4.30
    comment: Fifth last time out and a second two starts back suggest Prada's World is in reasonable heart after 21 days off, and she has run over today's trip and going, but she is yet to win in her last five and carries 134 lb from stall 11.
    DATA: model 18.5% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 8 Oct Thurles Flat 8.3f Yielding 4/14; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 2/14 fig 55; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/13 fig 50
    DATA for: Best recent form figure 55, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Tempted Angel (hrs_61078780) | 3yo F | 133lb | OR 53 | draw 13 | jockey W. J. Lee | trainer Mark Fahey (14d 0/7) | headgear h | last run 21 days | form 068041 | MARKET 17.8% | 09:00 median 4.50 | Matchbook 4.80
    comment: Won last time out and is fresh enough at 21 days, but the filly has little else to lean on beyond a fourth two starts back, and she has run over today's trip and going.
    DATA: model 9.8% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 1 Sep Gowran Park Flat 8f Yielding 15/16; 29 Oct Punchestown (IRE) Flat 7f Yielding 4/12 fig 52; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 1/13 fig 52
    DATA for: Best recent form figure 52, 7 lb above field average; Official rating 53, 6 lb above field average; Has won at this trip or further
- Captain Hanley (hrs_47064955) | 6yo G | 132lb | OR 49 | draw 8 | jockey Colin Keane | trainer Eamonn O'Connell (14d 0/0) | headgear t | last run 19 days | form 425647 | MARKET 9.2% | 09:00 median 8.50 | Matchbook 10.00
    comment: Captain Hanley has run over today's trip and going, and a second five starts back shows he can go close, but he's yet to win in his last six and was seventh last time out.
    DATA: model 7.1% | style Held up (led 3% of runs) | runs in data 13 | last 3: 8 Aug Kilbeggan Hurdle 16f Good 4/11; 16 Aug Tramore Hurdle 16.6f Good To Yielding 5/8; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 7/14 fig 46
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Miss Glenville (hrs_46013632) | 6yo M | 128lb | OR 45 | draw 7 | jockey Conor Cusack(7) | trainer Paul Power (14d 0/1) | headgear tp | last run 14 days | form 9-5973 | MARKET 6.5% | 09:00 median 11.00 | Matchbook 14.00
    comment: Miss Glenville bounced back with a third last time out, 14 days ago, after finishes of seventh, ninth and fifth before that, and she has run over today's trip and going.
    DATA: model 7.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 8 Oct Thurles Flat 8.3f Yielding 9/14; 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 7/14 fig 44; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 49
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
- Onyeisi (hrs_53211620) | 3yo G | 120lb | OR 40 | draw 3 | jockey Nathan Crosse | trainer Karl Thornton (14d 1/3) | headgear b | last run 21 days | form 700906 | MARKET 4.8% | 09:00 median 15.00 | Matchbook 19.50
    comment: Onyeisi is winless in his last six, though a sixth last time out, 21 days ago, is his best finish in that spell, and he has run over today's trip and going.
    DATA: model 3.1% | style Held up (led 5% of runs) | runs in data 14 | last 3: 18 Sep Dundalk Flat 10.7f Standard 9/14; 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 13/14 fig 30; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 6/13 fig 39
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 39, 6 lb below field average; Official rating 40, 7 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Kartayaz (hrs_21678685) | 9yo G | 123lb | OR 34 | draw 14 | jockey Zoe McMullan(10) | trainer G A Kingston (14d 0/1) | headgear - | last run 69 days | form 880005 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 34.00
    comment: Kartayaz is hard to fancy, winless in his last six with a fifth last time out his best finish in that spell, and he returns after 69 days off.
    DATA: model 2.8% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 18 May Roscommon Flat 12.1f Yielding To Soft 13/16; 28 Sep Down Royal Flat 11f Good To Yielding 10/14; 1 Oct Bellewstown Flat 12.3f Soft To Heavy 5/11
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 34, 13 lb below field average; Aged 9, older than most of this field
- Barretstown (hrs_21837641) | 8yo G | 131lb | OR 48 | draw 1 | jockey Charlie O'Dwyer(5) | trainer Conor O'Dwyer (14d 0/1) | headgear p | last run 19 days | form 008430 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 32.00
    comment: He is yet to win in his last six, but a 48 mark looks workable from stall 1.
    DATA: model 4.6% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 9 Oct Dundalk Flat 10.7f Standard 4/14; 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 3/13 fig 69; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 13/14
    DATA for: Best recent form figure 69, 24 lb above field average; Recent figures 21 lb above its current mark (looks well handicapped)
    DATA against: Last-run finishing speed -5.6% vs that field (faded)
- Goldsmith (hrs_24685892) | 7yo G | 136lb | OR 53 | draw 10 | jockey Seamie Heffernan | trainer H D McGuigan (14d 0/1) | headgear h | last run 21 days | form 700-00 | MARKET 2.1% | 09:00 median 26.00 | Matchbook 75.00
    comment: The risk is a form line of four unplaced efforts and a seventh, leaving him winless in his last five starts.
    DATA: model 4.5% | style Held up (led 8% of runs) | runs in data 2 | last 3: 29 May Down Royal Flat 7f Good 13/14; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 39
    DATA for: Official rating 53, 6 lb above field average
    DATA against: Best recent form figure 39, 6 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Waystar (hrs_38217767) | 5yo M | 125lb | OR 42 | draw 4 | jockey Siobhan Rutledge | trainer John McConnell (14d 1/21) | headgear p | last run 271 days | form 702-07 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 65.00
    comment: Waystar returns after 271 days off, having been seventh last time out, though she was second three starts back and has run over today's trip and going before; a yard managing just 1/21 lately and a winless recent run temper things.
    DATA: model 4.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 13 Jan Dundalk Flat 10.7f Standard 12/14; 13 Mar Dundalk Flat 10.7f Standard 7/14
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Returns from a 271-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Hydream (hrs_64523221) | 3yo F | 123lb | OR 43 | draw 2 | jockey Leigh Roche | trainer Miss Evanna McCutcheon (14d 0/1) | headgear - | last run 187 days | form 080 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 60.00
    comment: Hydream is hard to fancy: unplaced last time out, an eighth two starts back and winless in her last three, with 187 days off since.
    DATA: model 1.6% | style Held up (led 4% of runs) | runs in data 3 | last 3: 9 May Naas Flat 8f Good 11/13; 19 May Cork Flat 7f Soft To Heavy 8/12; 5 Jun Fairyhouse Flat 9.9f Good 11/13
    DATA for: Carries 6 lb less than average
    DATA against: Poor recent finishing positions; Returns from a 187-day break; Pace: steady gallop likely, hard to come from off the pace
- Legato (hrs_17391875543) | 3yo G | 129lb | OR 49 | draw 6 | jockey Wesley Joyce | trainer Michael Mulvany (14d 0/4) | headgear - | last run 21 days | form 0099 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 100.00
    comment: Legato is hard to fancy, having finished ninth on each of his last two outings and unplaced in the two before that, so he is winless in recent starts.
    DATA: model 2.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 21 Sep Listowel Flat 8f Yielding 11/14; 10 Oct Naas Flat 8f Soft 9/13; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 9/13 fig 34
    DATA against: Best recent form figure 34, 11 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Hoover Dam (hrs_38400516) | 5yo G | 135lb | OR 52 | draw 12 | jockey Luke McAteer | trainer Luke Comer (14d 0/0) | headgear - | last run 880 days | form 43007/ | MARKET 1.1% | 09:00 median 51.00 | Matchbook 130.00
    comment: The main risk is a long 880 days since his last run, after a seventh last time out.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 52, 5 lb above field average
    DATA against: Carries 6 lb more than average; Returns from a 880-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Kayamite (hrs_42615951) | 4yo F | 123lb | OR 38 | draw 5 | jockey R. P. Cleary | trainer Chris Timmons (14d 0/1) | headgear t | last run 41 days | form 080300 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 130.00
    comment: Kayamite is winless in her last six, unplaced last time and two starts back, with a third three starts back the only bright spot, so she is hard to fancy after 41 days off.
    DATA: model 3.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 12 Oct Roscommon Flat 7.5f Soft 3/14; 19 Oct Gowran Park (IRE) Flat 8.5f Soft 14/16 fig 10; 29 Oct Punchestown (IRE) Flat 7f Yielding 10/11 fig 12
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 12, 33 lb below field average; Recent figures 26 lb below its current mark (looks high in the weights); Official rating 38, 9 lb below field average; Last-run finishing speed -4.5% vs that field (faded)

## 4:45 Dundalk (AW) | race_id rac_32306958996 | Dundalk Stadium Gift Vouchers Available Online Fillies Maiden
Flat |  | 1m | going Standard | AW | 14 runners | rating band - | age 2yo
DATA pace: Lone leader - Beauxvarus is the only habitual front-runner and may be allowed an easy lead.
- Lavolta (hrs_17393963629) | 2yo F | 128lb | OR - | draw 12 | jockey Colin Keane | trainer D K Weld (14d 1/1) | headgear - | last run - days | form - | MARKET 29.7% | 09:00 median 2.75 | Matchbook 2.82
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Miss Cashman Hooke (hrs_17391063046) | 2yo F | 128lb | OR 85 | draw 1 | jockey W. J. Lee | trainer Miss Natalia Lupini (14d 0/9) | headgear - | last run 21 days | form 402 | MARKET 28.7% | 09:00 median 2.75 | Matchbook 3.05
    DATA: model 14.2% | style Held up (led 8% of runs) | runs in data 3 | last 3: 23 Aug Naas Flat 5.9f Good 4/15; 12 Sep Leopardstown Flat 7f Good 10/10; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 68
    DATA for: Best recent form figure 68, 20 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Chesham (hrs_63810215) | 2yo F | 128lb | OR - | draw 5 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 1/8) | headgear - | last run 208 days | form 7 | MARKET 13.6% | 09:00 median 5.00 | Matchbook 7.40
    DATA: model 5.7% | style Unknown | runs in data 1 | last 3: 15 May Leopardstown Flat 7f Good 7/7
    DATA against: Returns from a 208-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Legal Binding (hrs_17396657698) | 2yo F | 128lb | OR - | draw 7 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 2/21) | headgear - | last run - days | form - | MARKET 10.4% | 09:00 median 7.50 | Matchbook 9.00
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Kariata (hrs_17395788879) | 2yo F | 128lb | OR - | draw 14 | jockey Seamie Heffernan | trainer J. P. Murtagh (14d 3/5) | headgear - | last run 19 days | form 7 | MARKET 3.3% | 09:00 median 22.00 | Matchbook 32.00
    DATA: model 11.0% | style Unknown | runs in data 1 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/13 fig 55
    DATA for: Best recent form figure 55, 7 lb above field average; Trainer 60% wins (3/5), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Eclipsing Moon (hrs_17396655612) | 2yo F | 128lb | OR - | draw 10 | jockey Keithen Kennedy(5) | trainer Mrs J. Harrington (14d 1/3) | headgear - | last run - days | form - | MARKET 2.8% | 09:00 median 23.00 | Matchbook 44.00
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Emmas Glory (hrs_17394012650) | 2yo F | 128lb | OR - | draw 3 | jockey Rory Mulligan(5) | trainer Andrew Kinirons (14d 1/1) | headgear - | last run 51 days | form P | MARKET 1.9% | 09:00 median 51.00 | Matchbook 42.00
    DATA: model 7.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 19 Oct Gowran Park (IRE) Flat 8.5f Soft PU/15
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Beauxvarus (hrs_17394334937) | 2yo F | 128lb | OR - | draw 13 | jockey Adam Grant(7) | trainer Henry de Bromhead (14d 4/40) | headgear - | last run 14 days | form 95 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 70.00
    DATA: model 6.4% | style Leader (led 57% of runs) | runs in data 2 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 8f Standard 9/14 fig 57; 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 52
    DATA for: Best recent form figure 57, 9 lb above field average; Pace: may get an uncontested lead
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Fire In The Air (hrs_17395786793) | 2yo F | 128lb | OR - | draw 6 | jockey Declan McDonogh | trainer Joseph Patrick O'Brien (14d 2/21) | headgear - | last run 19 days | form 0 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 100.00
    DATA: model 5.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 13/13 fig 31
    DATA against: Best recent form figure 31, 17 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Bridal Queen (hrs_17393949027) | 2yo F | 128lb | OR - | draw 11 | jockey Jack Kearney | trainer John Joseph Murphy (14d 0/1) | headgear - | last run 53 days | form 0 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 100.00
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Oct Leopardstown (IRE) Flat 8.5f Good 10/10 fig 43
    DATA against: Best recent form figure 43, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Whiptail (hrs_17395793051) | 2yo F | 128lb | OR - | draw 9 | jockey Robbie Colgan | trainer Henry de Bromhead (14d 4/40) | headgear - | last run 19 days | form 8 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 95.00
    DATA: model 9.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 8/13 fig 55
    DATA for: Best recent form figure 55, 7 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Arddin (hrs_17395785750) | 2yo F | 128lb | OR - | draw 8 | jockey Chris Hayes | trainer Joseph Patrick O'Brien (14d 2/21) | headgear - | last run 19 days | form 0 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    DATA: model 6.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 12/13 fig 38
    DATA against: Best recent form figure 38, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Big City Girl (hrs_17392878909) | 2yo F | 128lb | OR - | draw 2 | jockey Leigh Roche | trainer Robson De Aguiar (14d 1/8) | headgear - | last run 14 days | form 90 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 9.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 25 Sep Dundalk Flat 7f Standard 9/13; 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/14 fig 35
    DATA against: Best recent form figure 35, 13 lb below field average; Last-run finishing speed -3.8% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Tumbling Tammy (hrs_17396658741) | 2yo F | 128lb | OR - | draw 4 | jockey James Ryan | trainer Patrick Magee (14d 1/3) | headgear - | last run - days | form - | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 5:15 Dundalk (AW) | race_id rac_32306960933 | DundalkStadium.com Fillies Maiden
Flat |  | 1m | going Standard | AW | 16 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Nautic Star (hrs_55700820) | 3yo F | 129lb | OR 75 | draw 5 | jockey Keithen Kennedy(5) | trainer Mrs J. Harrington (14d 1/3) | headgear - | last run 49 days | form 332342 | MARKET 21.4% | 09:00 median 3.50 | Matchbook 3.70 | CHECK (skip line 3.32)
    DATA: model 22.0% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 5 Sep Navan Flat 8.1f Good 3/18; 21 Sep Fairyhouse Flat 7f Good 4/17; 21 Oct Navan (IRE) Flat 7f Yielding 2/13 fig 81
    DATA for: Best recent form figure 81, 27 lb above field average; Good recent finishing positions
- Stooked (hrs_17389044841) | 3yo F | 129lb | OR 73 | draw 11 | jockey Colin Keane | trainer G. M. Lyons (14d 1/4) | headgear - | last run 21 days | form 2202 | MARKET 20.1% | 09:00 median 3.80 | Matchbook 3.80
    DATA: model 15.9% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 24 Jul Cork Flat 6f Good To Firm 2/13; 18 Aug Roscommon Flat 7.5f Good To Yielding 11/15; 18 Nov Dundalk (AW) (IRE) Flat 6f Standard 2/12 fig 76
    DATA for: Best recent form figure 76, 22 lb above field average; Good recent finishing positions
- Romantic Beauty (hrs_17396659784) | 3yo F | 129lb | OR - | draw 16 | jockey Gavin Ryan | trainer Mark Fahey (14d 0/7) | headgear - | last run - days | form - | MARKET 9.7% | 09:00 median 7.50 | Matchbook 8.40
    DATA: model 4.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Marked By Thunder (hrs_17391578288) | 3yo F | 129lb | OR - | draw 1 | jockey Jack Kearney | trainer John Joseph Murphy (14d 0/1) | headgear - | last run 99 days | form 5 | MARKET 8.1% | 09:00 median 9.00 | Matchbook 11.00
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Sep Gowran Park Flat 7f Yielding 5/14
    DATA against: Returns from a 99-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- My Shayla (hrs_65869468) | 3yo F | 129lb | OR 71 | draw 4 | jockey Robbie Colgan | trainer David Marnane (14d 0/5) | headgear t | last run 95 days | form 626 | MARKET 7.8% | 09:00 median 9.00 | Matchbook 11.00
    DATA: model 9.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 12 Jul Dundalk Flat 8f Standard 6/10; 20 Aug Leopardstown Flat 8f Good To Yielding 2/13; 5 Sep Navan Flat 8.1f Good 6/18
    DATA against: Returns from a 95-day break; Pace: steady gallop likely, hard to come from off the pace
- Ravishing (hrs_55091841) | 3yo F | 129lb | OR - | draw 7 | jockey  | trainer Denis Gerard Hogan (14d 2/20) | headgear - | last run 58 days | form 3-4 | MARKET 5.8% | 09:00 median 7.50 | Matchbook 32.00
    DATA: model 7.4% | style Unknown | runs in data 1 | last 3: 12 Oct Kempton Flat 6f Standard To Slow 4/7
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Palace Fever (hrs_17392597299) | 3yo F | 129lb | OR - | draw 12 | jockey W. J. Lee | trainer W. McCreery (14d 0/2) | headgear t | last run 40 days | form 84 | MARKET 4.9% | 09:00 median 12.00 | Matchbook 22.00
    DATA: model 5.3% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 21 Sep Fairyhouse Flat 7f Good 8/17; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 4/14 fig 57
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Christabelle Jules (hrs_57315937) | 3yo F | 129lb | OR - | draw 2 | jockey Chris Hayes | trainer D K Weld (14d 1/1) | headgear - | last run - days | form - | MARKET 4.9% | 09:00 median 13.00 | Matchbook 19.50
    DATA: model 4.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Dandymaria (hrs_65224859) | 3yo F | 129lb | OR 67 | draw 9 | jockey Donagh O'Connor | trainer A Oliver (14d 1/2) | headgear b (1st time) | last run 51 days | form 403650 | MARKET 3.8% | 09:00 median 17.00 | Matchbook 25.00
    DATA: model 4.3% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 5 Sep Navan Flat 8.1f Good 6/18; 2 Oct Dundalk Flat 7f Standard 5/13; 19 Oct Gowran Park (IRE) Flat 7f Yielding 10/13 fig 54
    DATA for: First-time headgear
- Subtle Shade (hrs_17394487215) | 3yo F | 129lb | OR - | draw 3 | jockey Declan McDonogh | trainer Joseph Patrick O'Brien (14d 2/21) | headgear - | last run 21 days | form 857 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 26.00
    DATA: model 4.9% | style Held up (led 8% of runs) | runs in data 3 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 8/14 fig 47; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/13 fig 55; 18 Nov Dundalk (AW) (IRE) Flat 6f Standard 7/12 fig 52
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Martella (hrs_17396654569) | 3yo F | 129lb | OR - | draw 17 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 2/21) | headgear t (1st time) | last run 290 days | form 8 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 28.00
    DATA: model 4.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 290-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Palina (hrs_55978496) | 3yo F | 129lb | OR - | draw 8 | jockey Seamie Heffernan | trainer Kevin Thomas Coleman (14d 0/4) | headgear - | last run 49 days | form 39 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 44.00
    DATA: model 4.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 3 May Cork Flat 10.5f Soft To Heavy 3/10; 21 Oct Navan (IRE) Flat 7f Yielding 9/13 fig 45
    DATA against: Best recent form figure 45, 9 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Pianello (hrs_17395283024) | 3yo F | 129lb | OR - | draw 10 | jockey Adam Browne-Souza(7) | trainer A. Slattery (14d 0/6) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 41.00 | Matchbook 40.00
    DATA: model 4.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Allez Magh Glas (hrs_17394890856) | 3yo F | 129lb | OR - | draw 15 | jockey  | trainer M J Tynan (14d 0/0) | headgear - | last run 35 days | form 7 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 85.00
    DATA: model 2.7% | style Unknown | runs in data 1 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 7/8 fig 51
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Anaverna (hrs_65519895) | 3yo F | 129lb | OR - | draw 6 | jockey  | trainer M M Rice (14d 0/0) | headgear - | last run 26 days | form 0009 | MARKET 0.9% | 09:00 median 101.00 | Matchbook 110.00
    DATA: model 0.6% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 25 Sep Dundalk Flat 6f Standard 11/14; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 14/14 fig 31; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 9/9
    DATA against: Best recent form figure 31, 23 lb below field average; Poor recent finishing positions
- Arizona Babe (hrs_17395078596) | 3yo F | 129lb | OR - | draw 14 | jockey Adam Caffrey | trainer Daniel James Murphy (14d 0/7) | headgear - | last run 21 days | form 40 | MARKET 0.9% | 09:00 median 151.00 | Matchbook 75.00
    DATA: model 2.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 6 Nov Dundalk (AW) (IRE) Flat 5f Standard 4/5 fig 40; 18 Nov Dundalk (AW) (IRE) Flat 6f Standard 10/12 fig 32
    DATA against: Best recent form figure 40, 14 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 5:45 Dundalk (AW) | race_id rac_32306962870 | Irishinjuredjockeys.com Nursery Handicap
Flat |  | 6f | going Standard | AW | 13 runners | rating band - | age 2yo
DATA pace: Lone leader - Shafters Legacy is the only habitual front-runner and may be allowed an easy lead.
- Professor Finnegan (hrs_17392595213) | 2yo G | 141lb | OR 73 | draw 13 | jockey Ross Fagan(10) | trainer J. P. Murtagh (14d 3/5) | headgear b | last run 28 days | form 0891 | MARKET 20.8% | 09:00 median 3.50 | Matchbook 4.80 | CHECK (skip line 3.32)
    DATA: model 11.5% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 7 Oct Navan Flat 8.2f Yielding 8/9; 21 Oct Navan (IRE) Flat 6f Yielding 9/14 fig 52; 11 Nov Dundalk (AW) (IRE) Flat 6f Standard 1/8 fig 76
    DATA for: Best recent form figure 76, 26 lb above field average; Official rating 73, 13 lb above field average; Trainer 60% wins (3/5), last 14 days; Has won at this trip or further
    DATA against: Carries 13 lb more than average
- Sonny Hayes (hrs_17392272926) | 2yo C | 128lb | OR 60 | draw 8 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 1/8) | headgear - | last run 26 days | form 400 | MARKET 13.8% | 09:00 median 5.50 | Matchbook 6.80
    comment: Sonny Hayes has been unplaced in his last two starts after a fourth three starts back, so he's yet to win in recent form, though he returns fresh after 26 days and has run over today's trip and going.
    DATA: model 17.2% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 29 Sep Cork Flat 5f Soft 4/12; 20 Oct Curragh (IRE) Flat 6f Yielding 11/13 fig 42; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 10/11 fig 46
    DATA against: Recent figures 14 lb below its current mark (looks high in the weights)
- Lady H (hrs_17391299807) | 2yo F | 129lb | OR 61 | draw 10 | jockey Conor Cusack(7) | trainer Henry de Bromhead (14d 4/40) | headgear - | last run 28 days | form 0004 | MARKET 11.1% | 09:00 median 7.00 | Matchbook 7.80
    comment: The risk is that she remains winless in her last four starts, with three unplaced runs before that fourth.
    DATA: model 5.4% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 17 Sep Naas Flat 5.9f Yielding 10/21; 25 Sep Dundalk Flat 7f Standard 10/13; 11 Nov Dundalk (AW) (IRE) Flat 6f Standard 4/8 fig 66
    DATA for: Best recent form figure 66, 16 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped)
- Lucy's Promise (hrs_65519860) | 2yo F | 127lb | OR 59 | draw 12 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 4/21) | headgear - | last run 95 days | form 768037 | MARKET 10.9% | 09:00 median 7.50 | Matchbook 8.00
    DATA: model 9.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 20 Aug Leopardstown Flat 7f Good To Yielding 11/14; 27 Aug Navan Flat 5.8f Good 3/8; 5 Sep Navan Flat 5.8f Good 7/13
    DATA against: Returns from a 95-day break
- James Anthony (hrs_17394341195) | 2yo C | 136lb | OR 68 | draw 6 | jockey Adam Browne-Souza(7) | trainer Donal Commins (14d 0/1) | headgear - | last run 7 days | form 086 | MARKET 9.0% | 09:00 median 9.00 | Matchbook 9.00
    comment: James Anthony has run over today's trip and on this going, and he's back quickly after seven days, but he's winless in his last three, with a sixth last time out and an eighth two starts back.
    DATA: model 11.0% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 8f Standard 14/14 fig 46; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 8/11 fig 54; 2 Dec Dundalk (AW) (IRE) Flat 5f Standard 6/12 fig 45
    DATA for: Best recent form figure 54, 4 lb above field average; Official rating 68, 8 lb above field average
    DATA against: Recent figures 14 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 8 lb more than average
- Proper Naughty (hrs_62169219) | 2yo F | 137lb | OR 69 | draw 7 | jockey Seamie Heffernan | trainer Miss Natalia Lupini (14d 0/9) | headgear - | last run 19 days | form 300 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 12.50
    comment: Proper Naughty showed her best with a third three starts back and returns just 19 days after her last run, having run over today's trip and going before. The risk is two unplaced efforts since, and she is yet to win in her last three, carrying 137 lb from draw 7.
    DATA: model 14.6% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 3 Aug Windsor Flat 6.1f Good To Firm 3/6; 22 Aug Newmarket Flat 6f Good 13/18; 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 10/13 fig 46
    DATA for: Official rating 69, 9 lb above field average
    DATA against: Recent figures 23 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -2.1% vs that field (faded); Carries 9 lb more than average
- Mickian Thomas (hrs_17390956660) | 2yo C | 119lb | OR 47 | draw 2 | jockey Rory Mulligan(5) | trainer Rory Anthony Devine (14d 0/1) | headgear p | last run 19 days | form 06075 | MARKET 6.7% | 09:00 median 12.00 | Matchbook 14.00
    comment: Winless in his last five, Mickian Thomas was fifth last time out, 19 days ago, and was beaten in every run before that, which makes him hard to fancy.
    DATA: model 2.7% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 15 Sep Punchestown Flat 8.1f Good 14/14; 7 Oct Navan Flat 5.8f Yielding 7/10; 20 Nov Dundalk (AW) (IRE) Flat 5f Standard 5/9 fig 33
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 33, 17 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Official rating 47, 13 lb below field average
- Stellar Path (hrs_64846803) | 2yo F | 119lb | OR 47 | draw 11 | jockey R. P. Cleary | trainer Kieran P Cotter (14d 0/2) | headgear - | last run 12 days | form 889083 | MARKET 5.8% | 09:00 median 12.00 | Matchbook 17.50
    comment: Third last time out, just twelve days ago, suggests Stellar Path is in better heart, and she has run over today's trip and going, but she is winless in her last six and was well beaten in the three runs before that.
    DATA: model 5.9% | style Prominent (led 38% of runs) | runs in data 7 | last 3: 16 Aug Curragh Flat 5f Good 10/10; 17 Sep Naas Flat 5f Yielding 8/14; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/8 fig 45
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 45, 5 lb below field average; Official rating 47, 13 lb below field average
- Shafters Legacy (hrs_64294783) | 2yo F | 137lb | OR 69 | draw 4 | jockey Jimmy Dalton(7) | trainer A. Slattery (14d 0/6) | headgear - | last run 145 days | form 8035 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 24.00
    comment: Shafters Legacy was fifth last time out and third two starts back, so she's been in the mix, and she has run over today's trip before, but she's winless in her last four and returns after 145 days off. Carrying 137 lb from draw 4, her 65 rating leaves her seventh of 14.
    DATA: model 5.0% | style Prominent (led 43% of runs) | runs in data 4 | last 3: 14 Jun Cork Flat 6f Good 13/14; 19 Jun Down Royal Flat 5f Soft 3/8; 17 Jul Down Royal Flat 5f Good 5/5
    DATA for: Official rating 69, 9 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 145-day break
- No Time Faults (hrs_64102423) | 2yo F | 119lb | OR 51 | draw 5 | jockey Julian Pietropaolo(5) | trainer Kevin Thomas Coleman (14d 0/4) | headgear p | last run 12 days | form 600085 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 36.00
    comment: No Time Faults is fresh enough after 12 days and finished fifth last time, while she has run over today's trip and going before. Yet she is winless in her last six, with an eighth two starts back, and her best effort so far in that spell is only that fifth last time out.
    DATA: model 2.7% | style Held up (led 3% of runs) | runs in data 6 | last 3: 5 Aug Sligo Flat 6f Yielding 11/12; 27 Aug Navan Flat 5.8f Good 8/8; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/8 fig 45
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 45, 5 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 51, 9 lb below field average
- Blue Glory (hrs_17393397280) | 2yo G | 131lb | OR 63 | draw 9 | jockey J M Sheridan | trainer Aengus King (14d 0/1) | headgear p (1st time) | last run 14 days | form 9008 | MARKET 2.8% | 09:00 median 29.00 | Matchbook 38.00
    comment: Blue Glory is winless in his last four, finishing eighth last time out after two unplaced runs and a ninth, and he looks hard to fancy carrying 131 lb from draw 9.
    DATA: model 3.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 15 Oct Curragh (IRE) Flat 8f Soft 15/15; 1 Nov Curragh (IRE) Flat 8f Yielding To Soft 23/23; 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 8/14 fig 43
    DATA for: First-time headgear
    DATA against: Best recent form figure 43, 7 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Syrah (hrs_17390804382) | 2yo F | 119lb | OR 51 | draw 3 | jockey Nathan Crosse | trainer Charles Weld (14d 0/0) | headgear h | last run 28 days | form 085467 | MARKET 2.6% | 09:00 median 21.00 | Matchbook 55.00
    comment: Syrah is winless in her last six, finishing seventh last time out and no better than a fourth three starts back, so she is hard to fancy.
    DATA: model 4.3% | style Held up (led 5% of runs) | runs in data 6 | last 3: 28 Sep Down Royal Flat 5f Good To Yielding 4/6; 23 Oct Dundalk (AW) (IRE) Flat 5f Standard 6/10 fig 48; 11 Nov Dundalk (AW) (IRE) Flat 6f Standard 7/8 fig 35
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 51, 9 lb below field average; Last-run finishing speed -2.2% vs that field (faded)
- Sevengrandchildren (hrs_17393393108) | 2yo C | 126lb | OR 58 | draw 14 | jockey Wesley Joyce | trainer Michael Mulvany (14d 0/4) | headgear t | last run 7 days | form 0009 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 55.00
    comment: Sevengrandchildren is hard to fancy, having finished ninth last time out and unplaced in each of his three runs before that, and he is back after just seven days.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 21 Oct Navan (IRE) Flat 6f Yielding 14/14 fig 33; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/14 fig 47; 2 Dec Dundalk (AW) (IRE) Flat 8f Standard 9/9 fig 45
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 6:15 Dundalk (AW) | race_id rac_32306964807 | Irish Stallion Farms EBF Maiden
Flat |  | 7f | going Standard | AW | 15 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Farmerspolish (hrs_17393546429) | 2yo C | 133lb | OR - | draw 10 | jockey W. J. Lee | trainer Henry de Bromhead (14d 4/40) | headgear t | last run 28 days | form 92 | MARKET 35.8% | 09:00 median 2.25 | Matchbook 2.36
    DATA: model 8.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 9 Oct Dundalk Flat 7f Standard 9/14; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 76
    DATA for: Best recent form figure 76, 26 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- My Mate Kennedy (hrs_63810831) | 2yo G | 133lb | OR - | draw 6 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 2/21) | headgear - | last run - days | form - | MARKET 14.7% | 09:00 median 4.50 | Matchbook 7.40
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Thumama Glory (hrs_17391320667) | 2yo G | 133lb | OR 81 | draw 9 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 4/21) | headgear - | last run 35 days | form 0275 | MARKET 10.6% | 09:00 median 7.50 | Matchbook 8.00
    DATA: model 25.4% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 18 Sep Dundalk Flat 6f Standard 2/12; 9 Oct Dundalk Flat 7f Standard 7/14; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/11 fig 63
    DATA for: Best recent form figure 63, 14 lb above field average
- Lougeh (hrs_17396660827) | 2yo C | 133lb | OR - | draw 11 | jockey Gavin Ryan | trainer Donnacha Aidan O'Brien (14d 0/1) | headgear - | last run - days | form - | MARKET 10.1% | 09:00 median 8.00 | Matchbook 8.60
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Aztec Chief (hrs_17393759201) | 2yo C | 133lb | OR - | draw 3 | jockey Jack Kearney | trainer John Joseph Murphy (14d 0/1) | headgear - | last run 55 days | form 6 | MARKET 6.9% | 09:00 median 12.00 | Matchbook 12.50
    DATA: model 8.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 15 Oct Curragh (IRE) Flat 6f Soft 6/12 fig 61
    DATA for: Best recent form figure 61, 12 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Cosmonaut (hrs_17393659073) | 2yo G | 133lb | OR - | draw 2 | jockey Colin Keane | trainer John Joseph Murphy (14d 0/1) | headgear - | last run 53 days | form 9 | MARKET 5.6% | 09:00 median 15.00 | Matchbook 15.50
    DATA: model 2.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Oct Leopardstown (IRE) Flat 7f Good 9/12 fig 59
    DATA for: Best recent form figure 59, 10 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Catuai (hrs_65973341) | 2yo G | 133lb | OR - | draw 13 | jockey Adam Grant(7) | trainer Diego Dias (14d 0/2) | headgear - | last run 63 days | form 89 | MARKET 4.7% | 09:00 median 15.00 | Matchbook 22.00
    DATA: model 8.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Sep Fairyhouse Flat 6f Good 8/10; 7 Oct Navan Flat 5.8f Yielding 9/21
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Homesick (hrs_17395563591) | 2yo G | 133lb | OR - | draw 15 | jockey Rory Mulligan(5) | trainer Andrew Kinirons (14d 1/1) | headgear - | last run - days | form - | MARKET 2.3% | 09:00 median 34.00 | Matchbook 42.00
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Playful Gesture (hrs_17396166445) | 2yo F | 128lb | OR - | draw 5 | jockey Luke McAteer | trainer Anthony Mullins (14d 0/2) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 29.00 | Matchbook 85.00
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Swietenia (hrs_17396168531) | 2yo F | 128lb | OR - | draw 1 | jockey  | trainer Robson De Aguiar (14d 1/8) | headgear - | last run 12 days | form 8 | MARKET 2.0% | 09:00 median 26.00 | Matchbook 85.00
    DATA: model 6.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 8/14 fig 44
    DATA against: Best recent form figure 44, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Irishamerican (hrs_17392069541) | 2yo G | 133lb | OR - | draw 14 | jockey Declan McDonogh | trainer Joseph Patrick O'Brien (14d 2/21) | headgear h | last run 14 days | form 7 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 85.00
    DATA: model 7.7% | style Unknown | runs in data 1 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 7/14 fig 51
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Knightlight (hrs_17393033273) | 2yo F | 128lb | OR - | draw 12 | jockey Robbie Colgan | trainer Henry de Bromhead (14d 4/40) | headgear - | last run 33 days | form 70 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 150.00
    DATA: model 1.5% | style Held up (led 8% of runs) | runs in data 2 | last 3: 2 Oct Dundalk Flat 8f Standard 7/7; 6 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/12 fig 43
    DATA against: Best recent form figure 43, 6 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Solar Palace (hrs_17395792008) | 2yo F | 128lb | OR - | draw 8 | jockey Seamie Heffernan | trainer Joseph Patrick O'Brien (14d 2/21) | headgear - | last run 12 days | form 90 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 160.00
    DATA: model 5.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 9/14 fig 38; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 11/14 fig 41
    DATA against: Best recent form figure 41, 8 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Se Per Caso (hrs_17395962017) | 2yo C | 133lb | OR - | draw 4 | jockey Chris Hayes | trainer Joseph Patrick O'Brien (14d 2/21) | headgear - | last run 5 days | form 00 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 370.00
    DATA: model 5.1% | style Unknown | runs in data 2 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 30; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 13/14 fig 40
    DATA against: Best recent form figure 40, 10 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Sea The Sol (hrs_17395963060) | 2yo G | 133lb | OR - | draw 7 | jockey Leigh Roche | trainer Paul W Flynn (14d 0/4) | headgear - | last run 14 days | form 0 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 450.00
    DATA: model 3.5% | style Unknown | runs in data 1 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 14/14 fig 17
    DATA against: Best recent form figure 17, 32 lb below field average; Last-run finishing speed -2.8% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 6:45 Dundalk (AW) | race_id rac_32306966744 | Book Online At DundalkStadium.com Handicap
Flat |  | 7f | going Standard | AW | 17 runners | rating band 0-60 | age 3yo+
DATA pace: Lone leader - Sayonara is the only habitual front-runner and may be allowed an easy lead.
- Leannespour (hrs_56559216) | 3yo F | 122lb | OR 40 | draw 5 | jockey Nathan Crosse | trainer Edward Lynam (14d 0/3) | headgear - | last run 42 days | form 048574 | MARKET 13.9% | 09:00 median 5.00 | Matchbook 5.40 | CHECK (skip line 4.75)
    comment: Winless in her last six, Leannespour was a fourth last time out but had otherwise finished seventh, fifth, eighth and fourth before that, and she returns after 42 days.
    DATA: model 5.9% | style Held up (led 5% of runs) | runs in data 6 | last 3: 18 Sep Dundalk Flat 8f Standard 5/14; 25 Sep Dundalk Flat 8f Standard 7/14; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 4/13 fig 39
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 39, 11 lb below field average; Official rating 40, 11 lb below field average
- Pallatine Hills (hrs_44721957) | 4yo G | 141lb | OR 59 | draw 16 | jockey Siobhan Rutledge | trainer Eddie & Patrick Harty (14d 0/3) | headgear b | last run 21 days | form 050032 | MARKET 13.4% | 09:00 median 4.50 | Matchbook 6.80
    comment: Pallatine Hills arrives in decent heart after a second last time out and a third two starts back, and he has run over today's trip and going, but he is still yet to win in his last six outings. Carrying 141 lb from draw 16, he looks a fair sort without much margin for error.
    DATA: model 10.7% | style Prominent (led 38% of runs) | runs in data 8 | last 3: 20 Oct Curragh (IRE) Flat 8f Yielding 14/23 fig 50; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 60; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 60
    DATA for: Best recent form figure 60, 10 lb above field average; Official rating 59, 8 lb above field average; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Hooves Your Daddy (hrs_53328366) | 3yo F | 135lb | OR 53 | draw 9 | jockey Camillus Byrne(7) | trainer Jarlath P Fahey (14d 0/1) | headgear - | last run 33 days | form 360045 | MARKET 10.5% | 09:00 median 6.00 | Matchbook 8.20
    comment: Hooves Your Daddy was fifth last time out and fourth two starts back, and she has run over today's trip and going, but she's yet to win in her last six and returns after 33 days.
    DATA: model 10.2% | style Held up (led 5% of runs) | runs in data 7 | last 3: 7 Oct Navan Flat 5.8f Yielding 11/22; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 60; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 50
    DATA for: Best recent form figure 60, 10 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped)
- Akashaa (hrs_44232720) | 4yo F | 122lb | OR 40 | draw 4 | jockey Nicola Burns(5) | trainer Miss Natalia Lupini (14d 0/9) | headgear - | last run 21 days | form 683093 | MARKET 10.4% | 09:00 median 6.50 | Matchbook 8.20
    comment: Akashaa is hard to fancy, winless in her last six and out of the places in four of those, though a third last time out and a fresh 21-day gap offer some encouragement.
    DATA: model 2.8% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 29 Sep Cork Flat 6f Soft 14/19; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 9/14 fig 34; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 41
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 41, 9 lb below field average; Official rating 40, 11 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Liamo (hrs_36809577) | 5yo G | 123lb | OR 41 | draw 11 | jockey Jimmy Dalton(7) | trainer Brendan Maurice Walsh (14d 0/4) | headgear tp | last run 14 days | form 620564 | MARKET 7.2% | 09:00 median 10.50 | Matchbook 10.50
    comment: In his favour, he has run over today's trip and going before, is fresh enough after 14 days, and a second five starts back shows he can bounce back.
    DATA: model 4.4% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 47; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 37; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/14 fig 43
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Carries 10 lb less than average
    DATA against: Official rating 41, 10 lb below field average
- Ocean Echo (hrs_63875329) | 3yo G | 137lb | OR 55 | draw 13 | jockey  | trainer Mark Fahey (14d 0/7) | headgear tp | last run 7 days | form 600549 | MARKET 6.4% | 09:00 median 11.00 | Matchbook 13.50
    comment: Ocean Echo is winless in his last six and was ninth last time out just seven days ago, though a fourth two starts back shows he can be competitive, and he has run over today's trip and going.
    DATA: model 9.1% | style Midfield (led 8% of runs) | runs in data 12 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 56; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/8 fig 57; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 9/14 fig 57
    DATA for: Best recent form figure 57, 7 lb above field average
- Four Blondes (hrs_36387379) | 5yo M | 138lb | OR 56 | draw 15 | jockey  | trainer Ross O'Sullivan (14d 1/14) | headgear - | last run 21 days | form 569036 | MARKET 6.2% | 09:00 median 9.00 | Matchbook 16.50
    comment: She is yet to win in her last six, but 21 days since her last run and a 56 official mark look fair.
    DATA: model 11.0% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 7 Oct Navan Flat 5.8f Yielding 10/22; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 60; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 53
    DATA for: Best recent form figure 60, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 56, 5 lb above field average
    DATA against: Carries 5 lb more than average
- Alex Belardo (hrs_36035937) | 5yo G | 139lb | OR 57 | draw 7 | jockey Jack Kearney | trainer John McConnell (14d 1/21) | headgear v | last run 58 days | form 210670 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 15.00
    comment: Alex Belardo has been unplaced last time out, with a seventh two starts back and a sixth three starts back, though he did win five starts back and has run over today's trip and going.
    DATA: model 7.5% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 8 Sep Galway Flat 7f Soft 6/11; 28 Sep Down Royal Flat 7.1f Good To Yielding 7/14; 12 Oct Roscommon Flat 7.5f Soft 10/14
    DATA for: Official rating 57, 6 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 6 lb more than average
- Hastily (hrs_24686312) | 7yo M | 128lb | OR 46 | draw 14 | jockey Killian Leonard | trainer Tom McGuinness (14d 0/2) | headgear p | last run 21 days | form 096591 | MARKET 4.9% | 09:00 median 12.00 | Matchbook 19.50
    comment: Last-time winner but the previous four runs were a ninth, a fifth, a sixth and another ninth, so she is hard to fancy.
    DATA: model 4.7% | style Midfield (led 5% of runs) | runs in data 11 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 5/9 fig 44; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 9/13 fig 33; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 51
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
- Prince Andorra (hrs_62360865) | 3yo G | 130lb | OR 48 | draw 8 | jockey Alan Casey(7) | trainer Ms Claire O'Connell (14d 0/10) | headgear t | last run 12 days | form 050004 | MARKET 4.3% | 09:00 median 15.00 | Matchbook 20.00
    DATA: model 4.4% | style Held up (led 3% of runs) | runs in data 10 | last 3: 15 Oct Curragh (IRE) Flat 5f Soft 11/17 fig 47; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/14 fig 45; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 4/11 fig 49
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Willofthepeople (hrs_53539549) | 3yo G | 142lb | OR 60 | draw 12 | jockey Leigh Roche | trainer Paul W Flynn (14d 0/4) | headgear - | last run 36 days | form 408-56 | MARKET 3.4% | 09:00 median 17.00 | Matchbook 32.00
    comment: Winless in his last five, Willofthepeople has at least finished fourth, fifth and sixth in three of his last five, and he has run over today's trip and on this going before.
    DATA: model 8.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 25 Aug Bellewstown Flat 7.9f Good To Yielding 5/15; 25 Sep Dundalk Flat 6f Standard 6/14; 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 10/13
    DATA for: Official rating 60, 9 lb above field average
    DATA against: Last-run finishing speed -5.7% vs that field (faded); Carries 9 lb more than average
- Sayonara (hrs_59246964) | 3yo G | 127lb | OR 45 | draw 6 | jockey Orla Tynan(7) | trainer A. Slattery (14d 0/6) | headgear t | last run 14 days | form 300078 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 27.00
    comment: Sayonara has run over today's trip and going and is back after a fortnight, but he's winless in his last six, with an eighth last time out and a seventh two starts back, and a third six starts back is his best recent finish.
    DATA: model 3.0% | style Leader (led 57% of runs) | runs in data 13 | last 3: 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 14/14 fig 36; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 7/14 fig 46; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 8/14 fig 42
    DATA for: Carries 6 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 46, 4 lb below field average; Official rating 45, 6 lb below field average; Poor recent finishing positions
- Macadam's Rock (hrs_22689352) | 8yo G | 131lb | OR 49 | draw 17 | jockey James Ryan | trainer Miss Hilary McLoughlin (14d 1/3) | headgear - | last run 42 days | form 00-069 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 25.00
    comment: Winless in his last five, Macadam's Rock was ninth last time out and a sixth two starts back, though he has run over today's trip and going before after 42 days off.
    DATA: model 4.0% | style Held up (led 5% of runs) | runs in data 3 | last 3: 28 Jan Dundalk Flat 7f Standard 12/14; 10 Apr Dundalk Flat 7f Standard 6/12; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 9/14 fig 44
    DATA against: Best recent form figure 44, 6 lb below field average; Poor recent finishing positions; Aged 8, older than most of this field
- Aughlish (hrs_62101641) | 3yo F | 133lb | OR 51 | draw 1 | jockey Adam Browne-Souza(7) | trainer Ms Claire O'Connell (14d 0/10) | headgear - | last run 7 days | form 700067 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 34.00
    comment: Aughlish is winless in her last six, with a seventh last time out and a sixth two starts back, though she's back quickly after seven days and has run over today's trip and going.
    DATA: model 1.9% | style Held up (led 8% of runs) | runs in data 11 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 13/14 fig 46; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/8 fig 54; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 7/14 fig 52
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions
- Elly Bay (hrs_53602199) | 3yo F | 141lb | OR 59 | draw 2 | jockey R. P. Cleary | trainer Rory Anthony Devine (14d 0/1) | headgear - | last run 79 days | form 652900 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 44.00
    comment: The risk is a 79-day absence and a winless run, with unplaced efforts in her last two outings.
    DATA: model 6.0% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 1 Jul Fairyhouse Flat 7f Good 9/18; 11 Jul Navan Flat 5.8f Good 11/15; 21 Sep Fairyhouse Flat 7f Good 13/18
    DATA for: Official rating 59, 8 lb above field average; Last-run finishing speed +2.5% vs that field (finished strongly)
    DATA against: Poor recent finishing positions; Carries 8 lb more than average
- Call The Cavalry (hrs_59862418) | 3yo G | 137lb | OR 55 | draw 10 | jockey Robbie Colgan | trainer Chris Timmons (14d 0/1) | headgear - | last run 47 days | form 256000 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 70.00
    comment: The risk is a poor recent run, unplaced in each of his last three starts and 47 days off.
    DATA: model 2.6% | style Held up (led 4% of runs) | runs in data 6 | last 3: 15 Aug Dundalk Flat 7f Standard 10/14; 29 Aug Curragh Flat 6f Yielding 15/19; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 12/14 fig 49
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions
- All Hail (hrs_53081217) | 3yo G | 130lb | OR 48 | draw 3 | jockey  | trainer John McConnell (14d 1/21) | headgear p (1st time) | last run 12 days | form 804007 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 85.00
    comment: All Hail is winless in his last six, with a seventh last time out and a fourth four starts back his best recent efforts, though he has run over today's trip and going and is back quickly after 12 days.
    DATA: model 3.4% | style Held up (led 4% of runs) | runs in data 10 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 12/13 fig 46; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 10/14 fig 40; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 7/13 fig 44
    DATA for: First-time headgear
    DATA against: Best recent form figure 46, 4 lb below field average; Poor recent finishing positions
