# Card review packet: Wolverhampton (AW), 2026-12-12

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
{"meeting": "wolverhampton_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 2:18 Wolverhampton (AW) | race_id rac_32307420002 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 6 | 5f21y | going Standard | AW | 11 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - Forever Noah is the only habitual front-runner and may be allowed an easy lead.
- Uncle Sam (hrs_412652982) | 4yo G | 135lb | OR 55 | draw 3 | jockey Callum Hutchinson | trainer Ray Craggs (14d 0/1) | headgear p | last run 10 days | form 632312 | MARKET 33.8% | 09:00 median 2.50 | Matchbook 2.72
    comment: Uncle Sam arrives in cracking nick, a second last time out and a winner two starts back, with 10 days since that run and experience over today's trip and going. The risk is 135 lb from draw 3, as he has just one win in his last six.
    DATA: model 22.5% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 24 Oct Southwell (AW) Flat 6f Standard 3/11 fig 57; 21 Nov Newcastle (AW) Flat 5f Standard 1/14 fig 58; 2 Dec Newcastle (AW) Flat 6f Standard 2/14 fig 58
    DATA for: Best recent form figure 58, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- Kiss Don't Tell (hrs_55700764) | 3yo F | 135lb | OR 55 | draw 7 | jockey Edward Greatrex | trainer Nick Littmoden (14d 0/2) | headgear - | last run 12 days | form 808642 | MARKET 13.4% | 09:00 median 5.50 | Matchbook 8.00
    comment: The risk is that she remains winless in her last six, with a fourth two starts back her next best finish.
    DATA: model 12.0% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 27 Oct Wolverhampton (AW) Flat 5f Standard 6/9 fig 49; 23 Nov Wolverhampton (AW) Flat 5f Standard 4/10 fig 50; 30 Nov Wolverhampton (AW) Flat 5f Standard 2/10 fig 55
    DATA for: Best recent form figure 55, 5 lb above field average
- Gustav Graves (hrs_24698562) | 8yo G | 133lb | OR 53 | draw 4 | jockey Jack Doughty | trainer Derek Shaw (14d 1/7) | headgear - | last run 12 days | form 368535 | MARKET 11.7% | 09:00 median 7.50 | Matchbook 7.80
    comment: Fit after just 12 days, Gustav Graves has run over today's trip and on this going, and filled a third two starts back.
    DATA: model 9.2% | style Held up (led 8% of runs) | runs in data 13 | last 3: 27 Oct Wolverhampton (AW) Flat 5f Standard 5/9 fig 51; 23 Nov Wolverhampton (AW) Flat 5f Standard 3/10 fig 53; 30 Nov Wolverhampton (AW) Flat 5f Standard 5/10 fig 51
    DATA against: Aged 8, older than most of this field
- Outer Edge (hrs_36108660) | 5yo G | 128lb | OR 48 | draw 8 | jockey Gina Mangan | trainer Christopher Mason (14d 0/2) | headgear p | last run 90 days | form -54534 | MARKET 8.9% | 09:00 median 9.00 | Matchbook 11.50
    comment: Outer Edge has been consistent without a win, finishing fourth last time out and third two starts back, and he has run over today's trip and going before.
    DATA: model 6.5% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 16 Jul Chepstow Flat 6.1f Good To Firm 5/7; 27 Aug Ffos Las Flat 6f Good 3/6; 13 Sep Bath Flat 5f Good To Soft 4/13
    DATA against: Returns from a 90-day break
- Khabib (hrs_22111509) | 8yo G | 129lb | OR 49 | draw 6 | jockey Ryan Kavanagh(3) | trainer Ray Craggs (14d 0/1) | headgear p | last run 21 days | form 974369 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 15.50
    comment: Khabib was beaten into ninth last time out after a sixth two starts back, and he is winless in his last six, though a third three starts back shows he can reach the frame.
    DATA: model 9.4% | style Held up (led 3% of runs) | runs in data 8 | last 3: 25 Sep Newcastle Flat 5f Standard 3/8; 6 Oct Southwell Flat 5f Standard 6/11; 21 Nov Newcastle (AW) Flat 5f Standard 9/14 fig 39
    DATA against: Best recent form figure 39, 11 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Aged 8, older than most of this field
- Fancy Dancer (hrs_41090854) | 4yo F | 131lb | OR 51 | draw 1 | jockey Luke Morris | trainer Hayley Burton (14d 2/4) | headgear b | last run 19 days | form 229325 | MARKET 5.8% | 09:00 median 15.00 | Matchbook 16.50
    comment: Fancy Dancer is winless in her last six, though three seconds and a third show she gets close, and she has run over today's trip and going.
    DATA: model 10.6% | style Prominent (led 5% of runs) | runs in data 12 | last 3: 26 Oct Southwell (AW) Flat 5f Standard 3/10 fig 53; 3 Nov Wolverhampton (AW) Flat 5f Standard 2/9 fig 52; 23 Nov Wolverhampton (AW) Flat 5f Standard 5/10 fig 48
    DATA for: Good recent finishing positions
- Queensmaite (hrs_51491559) | 4yo F | 131lb | OR 51 | draw 10 | jockey Lewis Edmunds | trainer Roy Bowring (14d 0/1) | headgear b | last run 10 days | form -89020 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 16.00
    comment: Queensmaite is winless in her last five, with an unplaced effort last time out and a ninth and eighth further back, so she is hard to fancy.
    DATA: model 9.0% | style Held up (led 8% of runs) | runs in data 5 | last 3: 1 Aug Doncaster Flat 7f Good To Firm 11/11; 21 Nov Newcastle (AW) Flat 5f Standard 2/14 fig 58; 2 Dec Newcastle (AW) Flat 6f Standard 11/14 fig 41
    DATA for: Best recent form figure 58, 8 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped)
- Forever Noah (hrs_34470968) | 5yo G | 134lb | OR 54 | draw 5 | jockey Sean Levey | trainer Joey Ramsden (14d 0/5) | headgear - | last run 16 days | form 282609 | MARKET 4.8% | 09:00 median 18.00 | Matchbook 19.50
    comment: Forever Noah was beaten into ninth last time out, though he was second four starts back and again six starts back, and has run over today's trip and going.
    DATA: model 2.4% | style Leader (led 54% of runs) | runs in data 14 | last 3: 8 Jun Pontefract Flat 5f Good 6/7; 27 Oct Wolverhampton (AW) Flat 7f Standard 11/11 fig 29; 26 Nov Chelmsford (AW) Flat 6f Standard 9/12 fig 37
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Best recent form figure 37, 13 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Bold Return (hrs_53743361) | 3yo F | 132lb | OR 52 | draw 9 | jockey Charles Bishop | trainer Steph Hollinshead (14d 0/5) | headgear - | last run 19 days | form 2-4002 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 36.00
    comment: The risk is that she's yet to win in her last five starts and carries 132 lb from draw nine.
    DATA: model 4.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 26 Apr Nottingham Flat 6.1f Good 14/15; 27 Oct Wolverhampton (AW) Flat 6f Standard 11/12 fig 36; 23 Nov Wolverhampton (AW) Flat 5f Standard 2/10 fig 53
- Auradue (hrs_64257935) | 4yo F | 130lb | OR 50 | draw 11 | jockey Jack Dace(5) | trainer Roy Bowring (14d 0/1) | headgear p (1st time) | last run 21 days | form 647818 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 34.00
    comment: Beaten into eighth last time out and a seventh and eighth in two of her other recent runs, Auradue is hard to fancy, though she did win two starts back and has run over today's trip and going.
    DATA: model 7.7% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 15 Oct Southwell (AW) Flat 7f Standard 8/11 fig 34; 26 Oct Southwell (AW) Flat 5f Standard 1/9 fig 55; 21 Nov Newcastle (AW) Flat 5f Standard 8/14 fig 40
    DATA for: Best recent form figure 55, 5 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; First-time headgear
- Black Cab (hrs_49821674) | 5yo G | 130lb | OR 50 | draw 2 | jockey Tom Eaves | trainer Alison Hamilton (14d 0/2) | headgear - | last run 12 days | form 231587 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 36.00
    comment: Black Cab arrives quickly after 12 days off, but he has finished seventh and eighth in his last two, so the form has cooled since a win four starts back.
    DATA: model 6.4% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 25 Jul Newcastle Flat 5f Standard To Slow 5/10; 2 Oct Wolverhampton Flat 5.1f Standard 8/11; 30 Nov Wolverhampton (AW) Flat 5f Standard 7/10 fig 43
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 43, 7 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)

## 2:53 Wolverhampton (AW) | race_id rac_32307421939 | All-Weather Championship Is Back EBF Novice Stakes (GBB Race)
Flat | Class 4 | 5f21y | going Standard | AW | 7 runners | rating band - | age 2yo
DATA pace: Even - Two likely leaders (Miss Deeds, Spirit of Glory). A fair, even gallop is most likely.
- Miss Deeds (hrs_17394051241) | 2yo F | 133lb | OR 80 | draw 6 | jockey Harry Davies | trainer William Haggas (14d 5/13) | headgear - | last run 25 days | form 12 | MARKET 48.7% | 09:00 median 1.83 | Matchbook 1.96
    DATA: model 53.5% | style Leader (led 57% of runs) | runs in data 2 | last 3: 26 Oct Leicester Flat 6f Soft 1/6 fig 95; 17 Nov Southwell (AW) Flat 6f Standard 2/6 fig 77
    DATA for: Best recent form figure 95, 38 lb above field average; Trainer 38% wins (5/13), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Goldtrader (hrs_63810999) | 2yo G | 131lb | OR 75 | draw 5 | jockey Ashley Lewis(3) | trainer Ed Walker (14d 1/13) | headgear h | last run 21 days | form 972 | MARKET 20.6% | 09:00 median 4.33 | Matchbook 4.70
    DATA: model 5.0% | style Held up (led 5% of runs) | runs in data 3 | last 3: 23 May Salisbury Flat 5f Good 9/9; 29 Aug Windsor Flat 6.1f Soft 7/9; 21 Nov Lingfield (AW) Flat 5f Standard 2/10 fig 63
    DATA for: Best recent form figure 63, 6 lb above field average; Last-run finishing speed +3.2% vs that field (finished strongly)
- Spirit of Glory (hrs_65414538) | 2yo F | 126lb | OR - | draw 1 | jockey Sean Levey | trainer Richard Hannon (14d 2/16) | headgear - | last run 11 days | form 5 | MARKET 18.5% | 09:00 median 4.33 | Matchbook 5.60
    DATA: model 8.8% | style Leader (led 57% of runs) | runs in data 1 | last 3: 1 Dec Kempton (AW) Flat 6f Standard / Slow 5/8 fig 50
    DATA against: Best recent form figure 50, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Romantic Pursuit (hrs_63650468) | 2yo F | 126lb | OR - | draw 2 | jockey Callum Shepherd | trainer George Scott (14d 0/2) | headgear - | last run 21 days | form 5 | MARKET 10.2% | 09:00 median 8.90 | Matchbook 9.60
    DATA: model 10.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 5f Standard 5/10 fig 51
    DATA against: Best recent form figure 51, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Dubai Jimmy (hrs_17395521871) | 2yo G | 131lb | OR - | draw 7 | jockey Christian Howarth(3) | trainer James Owen (14d 6/40) | headgear - | last run 9 days | form 64 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 8.4% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 17 Nov Southwell (AW) Flat 6f Standard 6/6 fig 45; 3 Dec Southwell (AW) Flat 5f Standard 4/7 fig 54
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Namrood (hrs_17396313508) | 2yo C | 131lb | OR - | draw 4 | jockey Stevie Donohoe | trainer Ollie Sangster (14d 3/16) | headgear - | last run 10 days | form 8 | MARKET 0.6% | 09:00 median 126.00 | Matchbook 240.00
    DATA: model 7.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Dec Southwell (AW) Flat 6f Standard 8/9
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Pull And Prey (hrs_17395454076) | 2yo F | 126lb | OR - | draw 3 | jockey Lewis Edmunds | trainer Lemos De Souza (14d 0/7) | headgear h (1st time) | last run 9 days | form 09 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 320.00
    DATA: model 6.2% | style Unknown | runs in data 2 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 11/12 fig 27; 3 Dec Chelmsford (AW) Flat 6f Standard 9/9
    DATA for: First-time headgear
    DATA against: Best recent form figure 27, 30 lb below field average; Last-run finishing speed -10.1% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on

## 3:28 Wolverhampton (AW) | race_id rac_32307423876 | Midnite It's Actually Pretty Good Handicap Stakes (Div I)
Flat | Class 6 | 1m1f104y | going Standard | AW | 8 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Oxford Circus (hrs_46078032) | 4yo G | 137lb | OR 61 | draw 4 | jockey Tom Eaves | trainer James Owen (14d 6/40) | headgear v | last run 21 days | form 945113 | MARKET 27.3% | 09:00 median 3.00 | Matchbook 3.60 | CHECK (skip line 2.85)
    DATA: model 44.8% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 31 Oct Southwell (AW) Flat 8f Standard 1/12 fig 54; 6 Nov Newcastle (AW) Flat 8f Standard 1/14 fig 55; 21 Nov Newcastle (AW) Flat 7f Standard 3/13 fig 67
    DATA for: Best recent form figure 67, 13 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
- Coilltedudeisback (hrs_7000000273) | 3yo G | 124lb | OR 50 | draw 5 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 2/15) | headgear - | last run 12 days | form 0301 | MARKET 24.1% | 09:00 median 3.75 | Matchbook 3.85
    comment: He has run over today's trip and going, which is some help, but this is hard to fancy.
    DATA: model 2.3% | style Unknown | runs in data 4 | last 3: 22 Jul Lingfield Flat 6f Good To Firm 3/3; 15 Sep Wolverhampton Flat 6.1f Standard 10/12; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 1/11 fig 48
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 48, 6 lb below field average; Official rating 50, 7 lb below field average
- Pulsar Star (hrs_55454140) | 4yo G | 139lb | OR 63 | draw 1 | jockey Finley Marsh | trainer Thomas Faulkner (14d 0/3) | headgear - | last run 22 days | form 668568 | MARKET 20.2% | 09:00 median 4.33 | Matchbook 4.60
    comment: The main risk is a form line of sixth, eighth and a string of midfield finishes, leaving him winless in his last six starts.
    DATA: model 14.6% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 5 Oct Wolverhampton Flat 9.5f Standard 5/10; 27 Oct Wolverhampton (AW) Flat 12f Standard 6/10 fig 62; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 8/12 fig 58
    DATA for: Best recent form figure 62, 8 lb above field average; Official rating 63, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Squiffy (hrs_59116806) | 4yo F | 129lb | OR 53 | draw 8 | jockey Jason Watson | trainer Heather Main (14d 0/4) | headgear p (1st time) | last run 12 days | form -40657 | MARKET 9.6% | 09:00 median 9.00 | Matchbook 9.80
    comment: Squiffy has been well beaten lately, a seventh last time out, a fifth two starts back, and is yet to win in her last five, though she is fresh enough after 12 days and has run over today's trip and going.
    DATA: model 11.3% | style Held up (led 4% of runs) | runs in data 5 | last 3: 30 Sep Kempton Flat 8f Standard To Slow 6/11; 19 Oct Bath Flat 8f Good To Soft 5/14 fig 58; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 7/12 fig 51
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); First-time headgear
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Naples (hrs_53602150) | 4yo G | 140lb | OR 64 | draw 2 | jockey Jack Doughty | trainer Steph Hollinshead (14d 0/5) | headgear v (1st time) | last run 38 days | form 530007 | MARKET 6.9% | 09:00 median 12.00 | Matchbook 15.00
    comment: Naples is without a win in his last six, but a third five starts back shows he can get involved, and he has run over today's trip.
    DATA: model 7.4% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 16 Aug Southwell Flat 12.1f Standard 12/12; 23 Oct Doncaster Flat 10f Heavy 15/18; 4 Nov Nottingham Flat 10f Soft 7/9
    DATA for: Official rating 64, 7 lb above field average; First-time headgear
    DATA against: Poor recent finishing positions; Carries 7 lb more than average
- Mc'ted (hrs_24676218) | 8yo G | 138lb | OR 62 | draw 7 | jockey Alice Bond(5) | trainer Martin Dunne (14d 1/5) | headgear p | last run 22 days | form 144600 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 19.50
    comment: The risk is that he's been unplaced in his last two outings, and he carries 138 lb from stall seven.
    DATA: model 5.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 11 Apr Yarmouth Flat 10.1f Good 11/13; 22 Oct Southwell (AW) Flat 8f Standard 10/11 fig 52; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 12/12 fig 37
    DATA for: Official rating 62, 5 lb above field average; Trainer 20% wins (1/5), last 14 days
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Last-run finishing speed -4.8% vs that field (faded); Poor recent finishing positions; Carries 5 lb more than average; Aged 8, older than most of this field
- All About George (hrs_49974022) | 4yo G | 121lb | OR 44 | draw 3 | jockey Josephine Gordon | trainer Keiran Burke (14d 0/3) | headgear b (1st time) | last run 58 days | form 543876 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 30.00
    comment: All About George has finished sixth, seventh and eighth in his last three starts and is winless in recent runs, so he is hard to fancy after 58 days off.
    DATA: model 4.9% | style Held up (led 5% of runs) | runs in data 7 | last 3: 14 Aug Epsom Downs Flat 10.1f Good To Firm 8/10; 1 Sep Brighton Flat 9.9f Good 7/10; 15 Oct Brighton Flat 10f Good 6/9 fig 37
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Carries 12 lb less than average; First-time headgear
    DATA against: Best recent form figure 37, 17 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 44, 13 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Nibras Rainbow (hrs_28535703) | 6yo G | 134lb | OR 58 | draw 6 | jockey William Carson | trainer Nikki Evans (14d 0/4) | headgear v | last run 53 days | form 332000 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 40.00
    comment: The risk is a 53-day break after three unplaced runs, and he is yet to score in recent form.
    DATA: model 9.2% | style Prominent (led 3% of runs) | runs in data 16 | last 3: 15 Oct Curragh (IRE) Flat 9f Yielding To Soft 11/19 fig 55; 18 Oct Leopardstown (IRE) Flat 10f Good 15/15; 20 Oct Curragh (IRE) Flat 8f Yielding 11/23 fig 57
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions

## 4:00 Wolverhampton (AW) | race_id rac_32307681497 | Midnite It's Actually Pretty Good Handicap Stakes (Div II)
Flat | Class 6 | 1m1f104y | going Standard | AW | 8 runners | rating band 0-65 | age 3yo+
DATA pace: Lone leader - Outrace is the only habitual front-runner and may be allowed an easy lead.
- Under The Sun (hrs_35767599) | 5yo G | 136lb | OR 60 | draw 7 | jockey Luke Morris | trainer James Owen (14d 6/40) | headgear t | last run 9 days | form 435552 | MARKET 34.7% | 09:00 median 2.50 | Matchbook 2.62
    comment: Under The Sun arrives in good heart after a second last time out and just nine days ago, and he has run over today's trip and going before.
    DATA: model 21.8% | style Held up (led 4% of runs) | runs in data 9 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 5/9 fig 56; 27 Nov Southwell (AW) Flat 8f Standard 5/13 fig 58; 3 Dec Southwell (AW) Flat 8f Standard 2/9 fig 64
    DATA for: Best recent form figure 64, 7 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further
- Urban Road (hrs_28221466) | 7yo G | 138lb | OR 62 | draw 4 | jockey Tom Eaves | trainer Alan Brown (14d 0/8) | headgear b | last run 15 days | form 097773 | MARKET 21.8% | 09:00 median 4.00 | Matchbook 4.20
    comment: Urban Road bounced back with a third last time out, just 15 days ago, and has run over today's trip and on this going before.
    DATA: model 15.2% | style Held up (led 3% of runs) | runs in data 16 | last 3: 30 Oct Newcastle (AW) Flat 10f Standard 7/14 fig 58; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 7/12 fig 58; 27 Nov Southwell (AW) Flat 12f Standard 3/13 fig 68
    DATA for: Best recent form figure 68, 11 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 62, 6 lb above field average; Last-run finishing speed +3.2% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 7 lb more than average
- Blue Hill (hrs_50435315) | 3yo F | 132lb | OR 58 | draw 8 | jockey Charles Bishop | trainer Adam Kirby (14d 2/15) | headgear b | last run 10 days | form 557343 | MARKET 15.4% | 09:00 median 5.00 | Matchbook 6.80
    comment: Blue Hill has hit the frame twice in her last three, including a third last time out just 10 days ago, and she has run over today's trip and going before.
    DATA: model 22.3% | style Held up (led 3% of runs) | runs in data 8 | last 3: 28 Oct Kempton (AW) Flat 8f Standard / Slow 3/10 fig 67; 25 Nov Kempton (AW) Flat 8f Standard / Slow 4/12 fig 56; 2 Dec Newcastle (AW) Flat 8f Standard 3/10 fig 57
    DATA for: Best recent form figure 67, 10 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Good recent finishing positions
- Magic Runner (hrs_46078081) | 4yo F | 123lb | OR 47 | draw 1 | jockey James Sullivan | trainer Ruth Carr (14d 1/15) | headgear - | last run 8 days | form 689343 | MARKET 10.9% | 09:00 median 7.50 | Matchbook 9.00
    comment: Magic Runner is yet to win in her last six, but a third last time out, a fourth two starts back and another third three starts back show she's in good heart, and she returns just eight days later. Having run over this trip and going helps, though carrying 123 lb from stall one leaves her more midfield than menacing.
    DATA: model 13.4% | style Held up (led 4% of runs) | runs in data 15 | last 3: 19 Oct Southwell (AW) Flat 11f Standard 3/9 fig 50; 3 Nov Wolverhampton (AW) Flat 12f Standard 4/11 fig 50; 4 Dec Newcastle (AW) Flat 10f Standard 3/14 fig 45
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 50, 7 lb below field average; Official rating 47, 9 lb below field average
- Made All (hrs_37027032) | 5yo G | 139lb | OR 63 | draw 6 | jockey Jonny Peate | trainer Sam England (14d 3/10) | headgear t | last run 22 days | form 336590 | MARKET 7.9% | 09:00 median 10.00 | Matchbook 13.00
    comment: The risk is a drift in form, with an unplaced effort last time and a ninth two starts back, carrying 139 lb from stall six.
    DATA: model 10.9% | style Held up (led 5% of runs) | runs in data 16 | last 3: 17 Oct Stratford Hurdle 16.5f Good 3/7 fig 93; 27 Oct Wolverhampton (AW) Flat 12f Standard 9/10 fig 56; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 11/12 fig 51
    DATA for: Official rating 63, 7 lb above field average; Trainer 30% wins (3/10), last 14 days; Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 8 lb more than average
- Outrace (hrs_28535171) | 6yo G | 121lb | OR 44 | draw 5 | jockey Harry Davies | trainer Richard Hannon (14d 2/16) | headgear p | last run 67 days | form 0-0434 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.00
    comment: Outrace is winless in his last five and returns after 67 days off, which makes him hard to fancy, though a fourth last time out and a third two starts back show he can sit close.
    DATA: model 8.7% | style Leader (led 54% of runs) | runs in data 4 | last 3: 25 Jul Salisbury Flat 8f Good To Firm 4/6; 7 Aug Brighton Flat 9.9f Good To Firm 3/6; 6 Oct Brighton Flat 8f Good To Firm 4/10
    DATA for: Carries 10 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 44, 12 lb below field average
- Port Noir (hrs_18323963) | 9yo M | 124lb | OR 48 | draw 2 | jockey Rose Dawes(3) | trainer Robert Stephens (14d 0/4) | headgear t | last run 22 days | form 708007 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 110.00
    comment: Port Noir is winless in her last six, with a seventh last time out and nothing better than a seventh in that run, so she is hard to fancy.
    DATA: model 3.0% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 29 Sep Wolverhampton Flat 9.5f Standard 12/13; 23 Oct Wolverhampton (AW) Flat 9.5f Standard 10/10 fig 38; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 7/13 fig 47
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 47, 10 lb below field average; Official rating 48, 8 lb below field average; Poor recent finishing positions; Aged 9, older than most of this field
- Vincenzo Bellini (hrs_65939013) | 3yo G | 137lb | OR 63 | draw 3 | jockey Paddy Bradley | trainer Mark Loughnane (14d 3/21) | headgear p (1st time) | last run 47 days | form 5679 | MARKET 1.3% | 09:00 median 67.00 | Matchbook 140.00
    DATA: model 4.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 4 Aug Ffos Las Flat 8f Good 6/8; 19 Aug Kempton Flat 7f Standard To Slow 7/9; 26 Oct Southwell (AW) Flat 8f Standard 9/9 fig 45
    DATA for: Official rating 63, 7 lb above field average; First-time headgear
    DATA against: Best recent form figure 45, 12 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average

## 4:30 Wolverhampton (AW) | race_id rac_32307425813 | Midnite Built Different Handicap Stakes
Flat | Class 4 | 1m1f104y | going Standard | AW | 6 runners | rating band 0-85 | age 3yo+
DATA pace: Lone leader - Colonnade is the only habitual front-runner and may be allowed an easy lead.
- The Sweet Escape (hrs_50875146) | 4yo G | 133lb | OR 80 | draw 4 | jockey Laura Pearson | trainer David Loughnane (14d 3/13) | headgear t | last run 11 days | form 210511 | MARKET 22.0% | 09:00 median 4.00 | Matchbook 4.30 | CHECK (skip line 3.80)
    comment: The Sweet Escape arrives in cracking form, a winner last time out and again two starts back, with three wins in his last six, and he's fresh enough after just 11 days; he has run over today's trip and going before.
    DATA: model 19.7% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 9 Oct Newmarket Flat 7f Good To Soft 5/11; 16 Nov Wolverhampton (AW) Flat 9.5f Standard 1/12 fig 77; 1 Dec Wolverhampton (AW) Flat 9.5f Standard 1/7 fig 81
    DATA for: Best recent form figure 81, 7 lb above field average; Trainer 23% wins (3/13), last 14 days; Has won at this trip or further; Good recent finishing positions
- Watch The King (hrs_62678098) | 3yo G | 134lb | OR 83 | draw 3 | jockey Edward Greatrex | trainer Ian Williams (14d 2/20) | headgear - | last run 40 days | form 44551 | MARKET 21.9% | 09:00 median 4.00 | Matchbook 4.40
    comment: Last-time winner who has run over today's trip and going, but he was only fourth or fifth in the four runs before that, and a 40-day absence plus 134 lb off an official 83 is a lot to ask.
    DATA: model 24.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 1/10 fig 65
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 65, 9 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on
- Zryan (hrs_35812490) | 5yo G | 135lb | OR 82 | draw 2 | jockey Conor Whiteley(5) | trainer David O'Meara (14d 2/17) | headgear - | last run 11 days | form 609002 | MARKET 20.0% | 09:00 median 4.50 | Matchbook 4.80
    comment: Zryan bounces in off a second last time out just 11 days ago, so he's fit and fresh, and he has run over today's trip and going before.
    DATA: model 12.2% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 15 May York Flat 10.3f Good 11/15; 17 Nov Southwell (AW) Flat 8f Standard 11/13 fig 66; 1 Dec Wolverhampton (AW) Flat 9.5f Standard 2/7 fig 83
    DATA for: Best recent form figure 83, 9 lb above field average; Has won at this trip or further
- Colonnade (hrs_66655568) | 3yo G | 131lb | OR 80 | draw 1 | jockey Harry Davies | trainer Simon Crisford (14d 1/9) | headgear t | last run 16 days | form 353291 | MARKET 16.8% | 09:00 median 5.00 | Matchbook 6.00
    comment: Colonnade comes here a winner last time out just 16 days ago, and he has run over today's trip and on this going before, with a second three starts back among a consistent recent book.
    DATA: model 14.3% | style Prominent (led 43% of runs) | runs in data 6 | last 3: 12 Sep Bath Flat 10.2f Good 2/5; 5 Oct Yarmouth Flat 8f Good To Firm 9/11; 26 Nov Chelmsford (AW) Flat 10f Standard 1/10 fig 78
    DATA for: Has won at this trip or further; Good recent finishing positions
- Merci Monsieur (hrs_56007959) | 3yo G | 130lb | OR 79 | draw 5 | jockey Callum Hutchinson | trainer Andrew Balding (14d 6/36) | headgear - | last run 20 days | form 35-17 | MARKET 15.8% | 09:00 median 5.50 | Matchbook 6.20
    comment: Beaten into seventh last time out, Merci Monsieur is hard to fancy after that step back, though he won two starts back and has run over today's trip and going before.
    DATA: model 22.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 26 Oct Redcar Flat 10f Heavy 1/10 fig 60; 22 Nov Lingfield (AW) Flat 10f Standard 7/8 fig 70
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 70, 4 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Last-run finishing speed -2.0% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Morcar (hrs_29227163) | 6yo G | 130lb | OR 77 | draw 6 | jockey Sean Levey | trainer Richard Hannon (14d 2/16) | headgear b | last run 17 days | form 612629 | MARKET 3.5% | 09:00 median 26.00 | Matchbook 30.00
    comment: Morcar has finished second twice in his last four outings, and a win five starts back shows he can deliver, while he has run over today's trip and going and returns after a fresh 17 days.
    DATA: model 6.9% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 23 Jul Sandown Flat 9.9f Good To Firm 6/6; 24 Aug Windsor Flat 11.4f Good To Firm 2/7; 25 Nov Newcastle (AW) Flat 10f Standard 9/12 fig 68
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 68, 6 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)

## 5:00 Wolverhampton (AW) | race_id rac_32307427750 | AWC Finals Day At Newcastle 26th March Maiden Fillies' Stakes (GBB Race)
Flat | Class 3 | 1m1f104y | going Standard | AW | 3 runners | rating band - | age 3yo+
DATA pace: Lone leader - Velvet Vega is the only habitual front-runner and may be allowed an easy lead.
- Velvet Vega (hrs_64072435) | 3yo F | 128lb | OR 80 | draw 2 | jockey Laura Pearson | trainer David Loughnane (14d 3/13) | headgear - | last run 11 days | form 2332 | MARKET 88.9% | 09:00 median 1.07 | Matchbook 1.07
    DATA: model 80.2% | style Prominent (led 43% of runs) | runs in data 4 | last 3: 10 Jun Kempton Flat 11f Standard To Slow 3/8; 25 Jun Nottingham Flat 10.2f Good To Firm 3/3; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 2/7 fig 62
    DATA for: Best recent form figure 62, 23 lb above field average; Trainer 23% wins (3/13), last 14 days; Good recent finishing positions
- Tutts Clump (hrs_17392035122) | 3yo F | 128lb | OR - | draw 1 | jockey Oliver Carmichael(5) | trainer Eve Johnson Houghton (14d 0/7) | headgear - | last run 12 days | form 66 | MARKET 8.6% | 09:00 median 8.00 | Matchbook 18.00
    DATA: model 12.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Sep Leicester Flat 10f Good 6/7; 30 Nov Kempton (AW) Flat 11f Standard / Slow 6/6 fig 42
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Magic Metallurgy (hrs_17394540408) | 4yo F | 130lb | OR - | draw 4 | jockey Jack Doughty | trainer Tony Carroll (14d 4/57) | headgear - | last run 11 days | form 7 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 75.00
    DATA: model 7.8% | style Held up (led 8% of runs) | runs in data 2 | last 3: 4 Nov Chepstow NH Flat 16f Good To Soft 13/13; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 7/7 fig 14
    DATA against: Best recent form figure 14, 25 lb below field average; Last-run finishing speed -4.4% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on

## 5:30 Wolverhampton (AW) | race_id rac_32307429687 | AWC Season 14 Has Begun Handicap Stakes
Flat | Class 6 | 7f36y | going Standard | AW | 10 runners | rating band 0-65 | age 4yo+
DATA pace: Lone leader - Beauzon is the only habitual front-runner and may be allowed an easy lead.
- Intervention (hrs_20260646) | 9yo G | 137lb | OR 67 | draw 7 | jockey Ashley Lewis(3) | trainer Michael Appleby (14d 7/28) | headgear h | last run 3 days | form 012713 | MARKET 33.8% | 09:00 median 2.63 | Matchbook 2.64
    DATA: model 15.1% | style Prominent (led 4% of runs) | runs in data 22 | last 3: 16 Nov Wolverhampton (AW) Flat 7f Standard 7/11 fig 68; 3 Dec Chelmsford (AW) Flat 6f Standard 1/6 fig 70; 9 Dec Lingfield (AW) Flat 6f Standard 3/9 fig 64
    DATA for: Best recent form figure 70, 10 lb above field average; Official rating 67, 6 lb above field average; Trainer 25% wins (7/28), last 14 days; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Aged 9, older than most of this field
- Edmond Halley (hrs_41189694) | 4yo G | 135lb | OR 65 | draw 9 | jockey Jason Watson | trainer Edward Bethell (14d 2/6) | headgear hp | last run 25 days | form 533116 | MARKET 13.4% | 09:00 median 6.00 | Matchbook 7.60
    comment: Edmond Halley won two starts back and three starts back before a sixth last time out, and the gelding has run over today's trip and going, returning fresh after 25 days.
    DATA: model 25.9% | style Prominent (led 5% of runs) | runs in data 12 | last 3: 24 Oct Southwell (AW) Flat 6f Standard 1/11 fig 66; 29 Oct Southwell (AW) Flat 7f Standard 1/12 fig 71; 17 Nov Southwell (AW) Flat 7f Standard 6/9 fig 54
    DATA for: Best recent form figure 71, 11 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Trainer 33% wins (2/6), last 14 days; Has won at this trip or further; Good recent finishing positions
- Bad Habits (hrs_45791935) | 4yo G | 135lb | OR 65 | draw 6 | jockey James Sullivan | trainer Ruth Carr (14d 1/15) | headgear b | last run 10 days | form 136011 | MARKET 12.9% | 09:00 median 7.00 | Matchbook 7.40
    comment: Bad Habits arrives in cracking nick, a winner last time out and again two starts back, and he's turned out just 10 days after his last run, having also run over today's trip and going.
    DATA: model 15.6% | style Held up (led 5% of runs) | runs in data 16 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 10/13 fig 45; 26 Nov Chelmsford (AW) Flat 7f Standard 1/12 fig 70; 2 Dec Southwell (AW) Flat 7f Standard 1/11 fig 67
    DATA for: Best recent form figure 70, 10 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Tactical Plan (hrs_40899642) | 4yo G | 128lb | OR 58 | draw 3 | jockey Alice Bond(5) | trainer Martin Dunne (14d 1/5) | headgear - | last run 3 days | form 085444 | MARKET 11.3% | 09:00 median 7.90 | Matchbook 8.00
    comment: Tactical Plan has finished fourth in each of his last three starts and is back after just three days, so he's consistent but yet to win in his last six.
    DATA: model 9.8% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 5 Nov Chelmsford (AW) Flat 6f Standard 4/10 fig 57; 30 Nov Kempton (AW) Flat 6f Standard / Slow 4/10 fig 62; 9 Dec Kempton (AW) Flat 7f Standard / Slow 4/11 fig 56
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days
- Cooramook (hrs_44721740) | 4yo F | 130lb | OR 60 | draw 4 | jockey Paddy Bradley | trainer Mark Loughnane (14d 3/21) | headgear v | last run 11 days | form 220491 | MARKET 6.7% | 09:00 median 12.00 | Matchbook 15.00
    DATA: model 8.5% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 27 Oct Wolverhampton (AW) Flat 7f Standard 4/9 fig 56; 19 Nov Lingfield (AW) Flat 7f Standard 9/13 fig 50; 1 Dec Wolverhampton (AW) Flat 7f Standard 1/9 fig 57
    DATA for: Has won at this trip or further
- Bomb Squad (hrs_21673918) | 8yo G | 127lb | OR 57 | draw 5 | jockey Finley Marsh | trainer John Mackie (14d 0/9) | headgear p | last run 11 days | form 366774 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 16.00
    comment: Bomb Squad is winless in his last six, with a pair of sevenths and a pair of sixths in that run, so he is hard to fancy, though a fourth last time out and a third six starts back show some sparks. He has run over today's trip and going, and is fit after 11 days off.
    DATA: model 5.4% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 7/11 fig 54; 19 Nov Lingfield (AW) Flat 7f Standard 7/13 fig 55; 1 Dec Wolverhampton (AW) Flat 7f Standard 4/9 fig 54
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 55, 5 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Wish This (hrs_41191255) | 4yo G | 131lb | OR 61 | draw 10 | jockey Tom Eaves | trainer Alan Brown (14d 0/8) | headgear b | last run 7 days | form 266303 | MARKET 5.8% | 09:00 median 12.00 | Matchbook 21.00
    DATA: model 10.1% | style Prominent (led 4% of runs) | runs in data 11 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 3/10 fig 66; 21 Nov Newcastle (AW) Flat 6f Standard 10/13 fig 46; 5 Dec Newcastle (AW) Flat 7f Standard 3/8 fig 61
    DATA for: Best recent form figure 66, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Kit Gabriel (hrs_25082309) | 7yo G | 133lb | OR 63 | draw 1 | jockey Tyler Heard | trainer Simon Pearce (14d 0/4) | headgear - | last run 21 days | form 206040 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 18.50
    comment: Kit Gabriel is winless in his last six, but he has run over today's trip and going, and a second six starts back shows he has ability.
    DATA: model 3.3% | style Held up (led 4% of runs) | runs in data 12 | last 3: 31 Jul Wolverhampton Flat 7.2f Standard 10/10; 18 Sep Wolverhampton Flat 7.2f Standard 4/12; 21 Nov Newcastle (AW) Flat 7f Standard 13/13 fig 41
    DATA against: Best recent form figure 41, 19 lb below field average; Recent figures 22 lb below its current mark (looks high in the weights)
- Lady Delila (hrs_32401635) | 6yo M | 116lb | OR 46 | draw 8 | jockey Finlay Bassett(7) | trainer Patrick Morris (14d 5/15) | headgear p | last run 8 days | form 481503 | MARKET 3.0% | 09:00 median 21.00 | Matchbook 48.00
    comment: Lady Delila was third last time out, eight days ago, and has run over today's trip and going, but she is a winner just once four starts back in her last six.
    DATA: model 4.0% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 27 Oct Wolverhampton (AW) Flat 7f Standard 5/11 fig 43; 24 Nov Lingfield (AW) Flat 7f Standard 12/13 fig 34; 4 Dec Newcastle (AW) Flat 8f Standard 3/12 fig 49
    DATA for: Trainer 33% wins (5/15), last 14 days; Has won at this trip or further; Carries 14 lb less than average
    DATA against: Best recent form figure 49, 11 lb below field average; Official rating 46, 14 lb below field average
- Beauzon (hrs_24506272) | 7yo G | 133lb | OR 63 | draw 2 | jockey Charles Bishop | trainer Ian Williams (14d 2/20) | headgear - | last run 19 days | form 000600 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 190.00
    comment: Beauzon is hard to fancy, unplaced in five of his last six starts including last time out, with a sixth three starts back his best finish.
    DATA: model 2.4% | style Prominent (led 54% of runs) | runs in data 20 | last 3: 17 Oct Southwell (AW) Flat 7f Standard 6/9 fig 59; 28 Oct Kempton (AW) Flat 7f Standard / Slow 11/13 fig 51; 23 Nov Wolverhampton (AW) Flat 7f Standard 10/11 fig 49
    DATA against: Poor recent finishing positions

## 6:00 Wolverhampton (AW) | race_id rac_32307431624 | AW Trials Day - Lingfield 2nd Jan 2027 Handicap Stakes
Flat | Class 6 | 1m142y | going Standard | AW | 7 runners | rating band 0-65 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Bajan Bandit (hrs_30192414) | 6yo G | 135lb | OR 64 | draw 6 | jockey Alexandra Egan(5) | trainer Patrick Morris (14d 5/15) | headgear v | last run 11 days | form 132124 | MARKET 23.4% | 09:00 median 3.75 | Matchbook 3.95 | CHECK (skip line 3.56)
    comment: Bajan Bandit has been in the frame in five of his last six, including a second two starts back and a winner three starts back, and he's fit after 11 days off with experience of today's trip and going. The main risk is a fourth last time out, and 135 lb is a notable burden.
    DATA: model 20.7% | style Midfield (led 3% of runs) | runs in data 20 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 1/10 fig 65; 5 Nov Chelmsford (AW) Flat 7.5f Standard 2/11 fig 60; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 4/12 fig 65
    DATA for: Best recent form figure 65, 7 lb above field average; Trainer 33% wins (5/15), last 14 days; Has won at this trip or further; Good recent finishing positions
- El Fox (hrs_42846776) | 4yo F | 133lb | OR 62 | draw 3 | jockey Luke Morris | trainer Marco Botti (14d 6/16) | headgear - | last run 15 days | form -43111 | MARKET 22.3% | 09:00 median 3.75 | Matchbook 4.30
    comment: El Fox arrives on a hat-trick, a winner last time out, two starts back and three starts back, fresh after 15 days and with experience of today's trip and going.
    DATA: model 30.9% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 10 Oct Southwell Flat 8.1f Standard 1/12; 17 Oct Southwell (AW) Flat 8f Standard 1/11 fig 59; 27 Nov Southwell (AW) Flat 8f Standard 1/13 fig 62
    DATA for: Trainer 38% wins (6/16), last 14 days; Has won at this trip or further; Good recent finishing positions
- San Juanito (hrs_47162094) | 4yo G | 134lb | OR 63 | draw 1 | jockey Callum Shepherd | trainer Mike Murphy (14d 1/6) | headgear p | last run 11 days | form 882102 | MARKET 21.9% | 09:00 median 3.75 | Matchbook 4.40
    comment: San Juanito bounced back to form with a second last time out, and he's a winner three starts back, with only 11 days since that run keeping him fresh and fit; he has run over today's trip and on this going.
    DATA: model 15.5% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 7 Nov Southwell (AW) Flat 8f Standard 1/11 fig 62; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 10/12 fig 52; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 2/12 fig 66
    DATA for: Best recent form figure 66, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- Yehudi (hrs_41662271) | 4yo G | 135lb | OR 64 | draw 4 | jockey Paddy Bradley | trainer Mark Loughnane (14d 3/21) | headgear t/bes | last run 19 days | form 613164 | MARKET 18.1% | 09:00 median 4.90 | Matchbook 5.10
    comment: The risk is a sixth two starts back, with 135 lb from stall four to carry.
    DATA: model 17.3% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 1/10 fig 62; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 6/12 fig 60; 23 Nov Wolverhampton (AW) Flat 7f Standard 4/11 fig 62
    DATA for: Has won at this trip or further
- Ziggy's Condor (hrs_35336882) | 5yo G | 134lb | OR 63 | draw 5 | jockey Charles Bishop | trainer Adam Kirby (14d 2/15) | headgear - | last run 25 days | form 260089 | MARKET 8.6% | 09:00 median 8.75 | Matchbook 12.50
    comment: Ziggy's Condor has been out of sorts lately, with a ninth last time out and a second six starts back the best of his recent efforts, but he has run on today's going and returns after 25 days.
    DATA: model 4.5% | style Prominent (led 5% of runs) | runs in data 17 | last 3: 13 Oct Leicester Flat 6f Good To Soft 18/18; 28 Oct Kempton (AW) Flat 7f Standard / Slow 8/13 fig 60; 17 Nov Southwell (AW) Flat 7f Standard 9/11 fig 52
    DATA against: Poor recent finishing positions
- Prince Ali (hrs_20977810) | 8yo G | 128lb | OR 57 | draw 2 | jockey Zoe Lewis(7) | trainer Thomas Faulkner (14d 0/3) | headgear p | last run 76 days | form 612914 | MARKET 4.1% | 09:00 median 19.00 | Matchbook 26.00
    comment: Prince Ali showed some promise with a fourth last time out and a win two starts back, but 76 days off is a concern, and carrying 128 lb he is hard to fancy.
    DATA: model 8.4% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 11 Aug Lingfield Flat 7f Standard 9/10; 31 Aug Chepstow Flat 7.1f Good To Soft 1/11; 27 Sep Ffos Las Flat 8f Soft 4/9
    DATA for: Has won at this trip or further
    DATA against: Aged 8, older than most of this field
- Tortola (hrs_43667351) | 4yo F | 118lb | OR 47 | draw 7 | jockey Gina Mangan | trainer Alastair Ralph (14d 2/8) | headgear - | last run 39 days | form 207840 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 95.00
    comment: Tortola is hard to fancy, yet to win in her last six starts and unplaced last time, with a fourth two starts back her best recent effort bar a second six runs ago.
    DATA: model 2.5% | style Held up (led 5% of runs) | runs in data 9 | last 3: 18 Sep Wolverhampton Flat 7.2f Standard 8/8; 21 Sep Wolverhampton Flat 7.2f Standard 4/10; 3 Nov Wolverhampton (AW) Flat 7f Standard 10/11 fig 34
    DATA for: Trainer 25% wins (2/8), last 14 days; Carries 13 lb less than average
    DATA against: Best recent form figure 34, 24 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Official rating 47, 13 lb below field average; Pace: steady gallop likely, hard to come from off the pace

## 6:30 Wolverhampton (AW) | race_id rac_32307433561 | ARC All Weather Bonus Is Back Handicap Stakes
Flat | Class 6 | 1m142y | going Standard | AW | 9 runners | rating band 0-65 | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Palliser (hrs_17391035928) | 3yo G | 134lb | OR 64 | draw 3 | jockey Luke Morris | trainer Archie Watson (14d 1/6) | headgear p | last run 38 days | form 640222 | MARKET 29.2% | 09:00 median 2.88 | Matchbook 3.25
    comment: A 38-day break and 134 lb are the question marks, though he is still without a win in recent form.
    DATA: model 24.6% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 13 Oct Wolverhampton Flat 8.6f Standard 2/10; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 2/10 fig 60; 4 Nov Kempton (AW) Flat 8f Standard / Slow 2/13 fig 74
    DATA for: Best recent form figure 74, 13 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Last-run finishing speed +3.9% vs that field (finished strongly); Good recent finishing positions
- Credit Forgedd It (hrs_49143612) | 3yo G | 131lb | OR 61 | draw 1 | jockey Jack Doughty | trainer Tony Carroll (14d 4/57) | headgear - | last run 23 days | form 230231 | MARKET 18.8% | 09:00 median 4.33 | Matchbook 5.10
    comment: Won last time out and has been in the first three in five of his last six, which is a solid platform, and he has run over today's trip and going before after 23 days off.
    DATA: model 22.3% | style Held up (led 3% of runs) | runs in data 12 | last 3: 7 Oct Kempton Flat 7f Standard To Slow 2/14; 21 Oct Kempton (AW) Flat 7f Standard / Slow 3/10 fig 59; 19 Nov Lingfield (AW) Flat 7f Standard 1/13 fig 61
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Aerial Silk (hrs_56437787) | 3yo G | 135lb | OR 65 | draw 5 | jockey Jonny Peate | trainer Oli Rix (14d 0/2) | headgear - | last run 82 days | form 34-784 | MARKET 13.6% | 09:00 median 5.50 | Matchbook 7.60
    comment: The risk is an 82-day absence, with him yet to win in his last five starts.
    DATA: model 9.6% | style Held up (led 8% of runs) | runs in data 3 | last 3: 9 May Haydock Flat 8f Good To Soft 7/10; 28 Jun Wolverhampton Flat 9.5f Standard 8/10; 21 Sep Ffos Las Flat 7.4f Soft 4/4
    DATA against: Last-run finishing speed -5.2% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Ubetterseethis (hrs_51800511) | 3yo G | 134lb | OR 64 | draw 8 | jockey Alexandra Egan(5) | trainer Ross Burdon (14d 1/2) | headgear - | last run 59 days | form 047083 | MARKET 12.6% | 09:00 median 7.00 | Matchbook 7.20
    comment: The risk is a 59-day break and a winless recent run, with 134 lb from draw 8 to carry.
    DATA: model 7.3% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 11 Sep Chester Flat 7f Good To Soft 11/12; 30 Sep Catterick Flat 7f Good 8/10; 14 Oct Nottingham Flat 8.5f Good To Soft 3/10 fig 65
    DATA for: Best recent form figure 65, 4 lb above field average
- Anton Mauve (hrs_54494265) | 3yo G | 134lb | OR 64 | draw 9 | jockey Paddy Bradley | trainer Kevin & Lauren Frost (14d 0/10) | headgear - | last run 25 days | form 901505 | MARKET 7.1% | 09:00 median 11.50 | Matchbook 14.00
    DATA: model 9.4% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 14 Oct Nottingham Flat 8.5f Good To Soft 5/10 fig 63; 29 Oct Southwell (AW) Flat 8f Standard 12/13 fig 52; 17 Nov Southwell (AW) Flat 7f Standard 5/9 fig 59
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Zipwire (hrs_53504283) | 3yo G | 133lb | OR 63 | draw 7 | jockey Seamus Cronin(3) | trainer J. S. Moore (14d 0/11) | headgear p | last run 47 days | form 565436 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 19.00
    comment: Zipwire has been consistent without a win, finishing sixth last time out and third two starts back, and he has run over today's trip and going before.
    DATA: model 8.8% | style Held up (led 3% of runs) | runs in data 10 | last 3: 21 Aug Salisbury Flat 8f Good 3/8; 7 Sep Wolverhampton Flat 9.5f Standard 6/11; 26 Oct Hereford Hurdle 16f Good To Firm 5/8
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Last-run finishing speed -3.7% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Amber Hamur (hrs_55545798) | 3yo F | 132lb | OR 62 | draw 4 | jockey Jason Watson | trainer Edward Bethell (14d 2/6) | headgear v (1st time) | last run 10 days | form 113585 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 20.00
    comment: In her favour, she's back quickly after 10 days and has run over today's trip and going.
    DATA: model 10.2% | style Prominent (led 38% of runs) | runs in data 9 | last 3: 22 Sep Beverley Flat 8.5f Good 5/10; 12 Oct Newcastle Flat 8f Standard 8/11; 2 Dec Newcastle (AW) Flat 8f Standard 5/10 fig 59
    DATA for: Trainer 33% wins (2/6), last 14 days; Has won at this trip or further; First-time headgear
- Q T Pie (hrs_54555515) | 3yo F | 127lb | OR 57 | draw 6 | jockey William Carson | trainer Tom Dascombe (14d 0/2) | headgear p | last run 17 days | form 958847 | MARKET 4.5% | 09:00 median 21.00 | Matchbook 19.50
    comment: Q T Pie is winless in her last six, with a seventh last time out, and finishes of eighth and ninth in that run make her hard to fancy.
    DATA: model 3.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 13 Oct Wolverhampton Flat 6.1f Standard 8/12; 28 Oct Kempton (AW) Flat 8f Standard / Slow 4/9 fig 57; 25 Nov Kempton (AW) Flat 8f Standard / Slow 7/12 fig 54
    DATA against: Best recent form figure 57, 4 lb below field average
- Akrivos (hrs_54712315) | 3yo G | 116lb | OR 45 | draw 2 | jockey Tyler Heard | trainer Ian Williams (14d 2/20) | headgear - | last run 18 days | form 444864 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 30.00
    comment: Winless in his last six, Akrivos has finished fourth in four of them, including last time out, but a sixth and an eighth in between show how hard he finds it to get involved.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 26 Mar Southwell Flat 7.1f Standard 8/12; 21 Apr Yarmouth Flat 8f Good To Firm 6/9; 24 Nov Lingfield (AW) Flat 10f Standard 4/14 fig 48
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 48, 13 lb below field average; Official rating 45, 16 lb below field average; Pace: steady gallop likely, hard to come from off the pace
