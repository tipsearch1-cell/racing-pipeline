# Card review packet: Wolverhampton (AW), 2026-12-19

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


## 1:39 Wolverhampton (AW) | race_id rac_32308084393 | AWC Finals Day - Newcastle 26th March Nursery Handicap Stakes
Flat | Class 6 | 1m1f104y | going Standard | AW | 10 runners | rating band 0-65 | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Arkenforce (hrs_17393457774) | 2yo C | 137lb | OR 67 | draw 7 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 7/33) | headgear - | last run 12 days | form 8051 | MARKET 31.8% | 09:00 median 2.63 | Matchbook 2.94
    DATA: model 28.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 11/12 fig 30; 25 Nov Newcastle (AW) Flat 8f Standard 5/12 fig 49; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 1/13 fig 69
    DATA for: Best recent form figure 69, 23 lb above field average; Official rating 67, 12 lb above field average; Trainer 21% wins (7/33), last 14 days
    DATA against: Carries 12 lb more than average
- Pressured (hrs_17390692781) | 2yo G | 129lb | OR 59 | draw 8 | jockey Billy Loughnane | trainer Ed Dunlop (14d 3/6) | headgear - | last run 100 days | form 988 | MARKET 20.3% | 09:00 median 4.00 | Matchbook 4.80
    comment: The risk is plain: he is winless in his last three, with an eighth, an eighth and a ninth, and returns after 100 days off.
    DATA: model 7.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 14 Aug Newmarket Flat 7f Good To Firm 9/11; 30 Aug Yarmouth Flat 7f Good To Soft 8/10; 10 Sep Epsom Downs Flat 7f Good To Soft 8/10
    DATA for: Trainer 50% wins (3/6), last 14 days
    DATA against: Last-run finishing speed -2.7% vs that field (faded); Poor recent finishing positions; Returns from a 100-day break; Pace: steady gallop likely, hard to come from off the pace
- Dashing Digger (hrs_64780548) | 2yo G | 124lb | OR 54 | draw 1 | jockey Finley Marsh | trainer William Stone (14d 1/3) | headgear p (1st time) | last run 27 days | form 669 | MARKET 10.1% | 09:00 median 8.50 | Matchbook 9.40
    comment: Dashing Digger is winless in his last three, finishing ninth last time out after a sixth two starts back and another sixth three back, though he has run on today's going before and returns after 27 days.
    DATA: model 8.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 18 May Lingfield Flat 7f Good 6/6; 22 Oct Newmarket Flat 8f Soft 6/9 fig 31; 22 Nov Lingfield (AW) Flat 8f Standard 9/11 fig 36
    DATA for: First-time headgear
    DATA against: Best recent form figure 36, 10 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Sir Marryat (hrs_17393023886) | 2yo C | 128lb | OR 58 | draw 10 | jockey David Egan | trainer Brian Meehan (14d 0/3) | headgear - | last run 28 days | form 906 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 9.20
    comment: Sir Marryat is winless in his last three, finishing sixth last time out after an unplaced effort and a ninth, so he is hard to fancy at a 28-day break.
    DATA: model 8.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Oct Salisbury Flat 8f Soft 9/12; 19 Oct Southwell (AW) Flat 7f Standard 13/14 fig 31; 21 Nov Lingfield (AW) Flat 7f Standard 6/12 fig 40
    DATA against: Best recent form figure 40, 6 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Storm Force Ten (hrs_17390466450) | 2yo G | 132lb | OR 62 | draw 6 | jockey William Carver | trainer Jamie Osborne (14d 1/8) | headgear b | last run 12 days | form 355576 | MARKET 8.4% | 09:00 median 9.50 | Matchbook 12.00
    comment: Fit after 12 days off, he is winless in his last six, though, with a sixth last time out being the one reservation.
    DATA: model 14.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 15 Oct Brighton Flat 6f Good 5/6 fig 41; 18 Nov Kempton (AW) Flat 8f Standard / Slow 7/11 fig 59; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 6/13 fig 60
    DATA for: Best recent form figure 60, 14 lb above field average; Official rating 62, 7 lb above field average
    DATA against: Carries 7 lb more than average
- Wadacre Gabriel (hrs_17391446870) | 2yo C | 128lb | OR 58 | draw 5 | jockey Hector Crouch | trainer Charlie Johnston (14d 4/18) | headgear - | last run 14 days | form 764 | MARKET 8.4% | 09:00 median 10.00 | Matchbook 11.50
    comment: Wadacre Gabriel is winless in his last three, though a fourth last time out, after a sixth two starts back, hints at improvement, and he's fresh from a 14-day break and has run on today's going. Carrying 128 lb from draw 5, he looks a solid midfield sort rather than a standout.
    DATA: model 10.0% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 5 Sep Newcastle Flat 7.1f Standard 7/7; 19 Nov Newcastle (AW) Flat 7f Standard 6/7 fig 44; 5 Dec Newcastle (AW) Flat 7f Standard 4/6 fig 42
    DATA for: Trainer 22% wins (4/18), last 14 days
    DATA against: Recent figures 14 lb below its current mark (looks high in the weights); Last-run finishing speed -2.1% vs that field (faded)
- Miss Faithfull (hrs_17391722222) | 2yo F | 124lb | OR 54 | draw 9 | jockey Paddy Bradley | trainer Charlie Fellowes (14d 1/7) | headgear hb | last run 24 days | form 5900 | MARKET 4.3% | 09:00 median 21.00 | Matchbook 21.00
    comment: Her recent unplaced runs are the main risk, and she carries 124 lb from draw nine.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 26 Sep Haydock Flat 8f Heavy 9/9; 31 Oct Newmarket Flat 7f Good To Soft 10/11 fig 49; 25 Nov Kempton (AW) Flat 8f Standard / Slow 12/14 fig 44
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Divine Concerto (hrs_65414531) | 2yo F | 115lb | OR 43 | draw 2 | jockey Connor Planas | trainer Dylan Cunha (14d 1/16) | headgear - | last run 9 days | form 98846 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 60.00
    comment: Divine Concerto is winless in her last five, though a sixth last time out and a fourth two starts back hint at modest improvement, and she is fresh enough after nine days with experience of today's going. An official mark of 43 is low, but she has been beaten in all five recent runs, which tempers any optimism.
    DATA: model 9.7% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 16 Sep Beverley Flat 7.3f Good 8/8; 29 Oct Bath Flat 8f Soft 4/7 fig 36; 10 Dec Chelmsford (AW) Flat 7f Standard 6/6 fig 26
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 36, 10 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 43, 12 lb below field average; Last-run finishing speed -2.3% vs that field (faded)
- Nil Satis Supreme (hrs_17391388462) | 2yo G | 122lb | OR 52 | draw 4 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 1/18) | headgear - | last run 24 days | form 8070 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 60.00
    comment: Nil Satis Supreme is winless in his last four, with an unplaced effort last time out and a seventh two starts back, so he is hard to fancy.
    DATA: model 5.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 12 Oct Kempton Flat 7f Standard To Slow 10/11; 27 Oct Wolverhampton (AW) Flat 8.5f Standard 7/12 fig 39; 25 Nov Kempton (AW) Flat 8f Standard / Slow 10/14 fig 44
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Alice Rocks (hrs_65035985) | 2yo F | 115lb | OR 43 | draw 3 | jockey Isobelle Chalmers(7) | trainer George Baker (14d 1/8) | headgear - | last run 12 days | form 5960 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 60.00
    comment: On the plus side, she is back quickly after 12 days and has run over today's trip and going before.
    DATA: model 2.7% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 23 Jun Newbury Flat 6f Good To Firm 9/10; 7 Jul Brighton Flat 7f Good To Firm 6/6; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 11/13 fig 35
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 35, 11 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 43, 12 lb below field average; Poor recent finishing positions

## 2:09 Wolverhampton (AW) | race_id rac_32308086330 | AWC Season 14 Has Begun EBF Maiden Fillies' Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m1f104y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 3 of 9 runners.
- Enchanted Lily (hrs_17397266810) | 2yo F | 128lb | OR - | draw 9 | jockey Billy Loughnane | trainer Charlie Appleby (14d 1/4) | headgear - | last run - days | form - | MARKET 48.2% | 09:00 median 1.80 | Matchbook 1.86
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Spring of Zubayda (hrs_17397267853) | 2yo F | 128lb | OR - | draw 4 | jockey Connor Planas | trainer Charlie Appleby (14d 1/4) | headgear - | last run - days | form - | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.60
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Diablesa (hrs_17395695009) | 2yo F | 128lb | OR - | draw 5 | jockey Hector Crouch | trainer Charlie Johnston (14d 4/18) | headgear - | last run 7 days | form 8D | MARKET 11.1% | 09:00 median 8.00 | Matchbook 8.20
    DATA: model 17.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 20 Nov Wolverhampton (AW) Flat 8.5f Standard 8/11 fig 44; 12 Dec Newcastle (AW) Flat 8f Standard 3/8 fig 48
    DATA for: Trainer 22% wins (4/18), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Alizette (hrs_17397264724) | 2yo F | 128lb | OR - | draw 3 | jockey Jason Watson | trainer Andrew Balding (14d 8/36) | headgear - | last run - days | form - | MARKET 8.7% | 09:00 median 10.00 | Matchbook 11.00
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (8/36), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Dancing In Shadows (hrs_17397265767) | 2yo F | 128lb | OR - | draw 8 | jockey Callum Rodriguez | trainer Owen Burrows (14d 1/13) | headgear - | last run - days | form - | MARKET 7.5% | 09:00 median 9.50 | Matchbook 15.00
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Fredegund (hrs_17396113252) | 2yo F | 128lb | OR - | draw 6 | jockey Cieren Fallon | trainer John & Thady Gosden (14d 4/15) | headgear - | last run 22 days | form 8 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 20.00
    DATA: model 10.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 27 Nov Southwell (AW) Flat 8f Standard 8/11 fig 43
    DATA for: Trainer 27% wins (4/15), last 14 days
    DATA against: Best recent form figure 43, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Mimas (hrs_17396114295) | 2yo F | 128lb | OR - | draw 7 | jockey Callum Hutchinson | trainer Andrew Balding (14d 8/36) | headgear - | last run - days | form - | MARKET 3.5% | 09:00 median 23.00 | Matchbook 34.00
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (8/36), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Stringalong (hrs_17394905458) | 2yo F | 128lb | OR - | draw 2 | jockey William Carver | trainer Andrew Balding (14d 8/36) | headgear - | last run - days | form - | MARKET 2.8% | 09:00 median 23.00 | Matchbook 60.00
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (8/36), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- You're Sensational (hrs_17392192615) | 2yo F | 128lb | OR 66 | draw 1 | jockey Tyler Heard | trainer John & Thady Gosden (14d 4/15) | headgear p | last run 11 days | form 56390 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 65.00
    DATA: model 16.6% | style Prominent (led 54% of runs) | runs in data 5 | last 3: 4 Nov Kempton (AW) Flat 8f Standard / Slow 3/12 fig 59; 18 Nov Kempton (AW) Flat 8f Standard / Slow 9/11 fig 55; 8 Dec Wolverhampton (AW) Flat 7f Standard 11/12 fig 55
    DATA for: Best recent form figure 59, 9 lb above field average; Trainer 27% wins (4/15), last 14 days

## 2:47 Wolverhampton (AW) | race_id rac_32308088267 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 4 | 6f20y | going Standard | AW | 8 runners | rating band 0-80 | age 3yo+
DATA pace: Even - Two likely leaders (Zoulu Chief, Twilight Fun). A fair, even gallop is most likely.
- Zoulu Chief (hrs_35270389) | 5yo G | 133lb | OR 78 | draw 1 | jockey Cieren Fallon | trainer Heather Main (14d 0/4) | headgear p (1st time) | last run 78 days | form 099890 | MARKET 22.6% | 09:00 median 4.00 | Matchbook 4.10 | CHECK (skip line 3.80)
    comment: The risk is a poor run of form, with no placed finish in his last six and 78 days off.
    DATA: model 5.5% | style Leader (led 29% of runs) | runs in data 7 | last 3: 29 Aug Sandown Flat 5f Good To Soft 8/8; 5 Sep Ascot Flat 5f Good To Firm 9/12; 2 Oct Ascot Flat 7f Good To Firm 18/18
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -4.1% vs that field (faded); Poor recent finishing positions
- Methgal (hrs_39962125) | 4yo G | 133lb | OR 78 | draw 5 | jockey Kieran Shoemark | trainer Dylan Cunha (14d 1/16) | headgear t | last run 17 days | form 123231 | MARKET 21.3% | 09:00 median 4.00 | Matchbook 4.50
    comment: Methgal arrives in cracking form, a winner last time out and a second five starts back among a consistent run, fresh enough after 17 days and with experience of today's trip and going.
    DATA: model 22.4% | style Prominent (led 4% of runs) | runs in data 19 | last 3: 23 Oct Wolverhampton (AW) Flat 6f Standard 2/7 fig 69; 17 Nov Southwell (AW) Flat 6f Standard 3/13 fig 74; 2 Dec Newcastle (AW) Flat 6f Standard 1/11 fig 80
    DATA for: Has won at this trip or further; Good recent finishing positions
- Night Storm (hrs_43287825) | 4yo G | 137lb | OR 82 | draw 6 | jockey Hector Crouch | trainer James Tate (14d 0/9) | headgear - | last run 56 days | form 1-3460 | MARKET 16.4% | 09:00 median 5.50 | Matchbook 5.60
    comment: The risk is a 56-day absence after finishing unplaced last time.
    DATA: model 20.5% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 20 Jun Redcar Flat 5f Good 4/9; 14 Jul Wolverhampton Flat 6.1f Standard 6/10; 24 Oct Southwell (AW) Flat 5f Standard 10/12 fig 76
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days
- Moving Force (hrs_39960340) | 4yo G | 133lb | OR 78 | draw 2 | jockey Billy Loughnane | trainer Mark Loughnane (14d 1/18) | headgear p (1st time) | last run 22 days | form 233653 | MARKET 13.0% | 09:00 median 7.00 | Matchbook 7.20
    DATA: model 10.6% | style Held up (led 4% of runs) | runs in data 10 | last 3: 22 Oct Southwell (AW) Flat 6f Standard 6/10 fig 76; 3 Nov Wolverhampton (AW) Flat 6f Standard 5/12 fig 77; 27 Nov Southwell (AW) Flat 6f Standard 3/6 fig 80
    DATA for: First-time headgear
    DATA against: Course: hold-up horses have won 0.7× their fair share at 6f here
- Ay Up Duck (hrs_49142842) | 3yo G | 131lb | OR 76 | draw 3 | jockey Jason Watson | trainer Michael Appleby (14d 7/33) | headgear h (1st time) | last run 58 days | form 871064 | MARKET 10.3% | 09:00 median 8.00 | Matchbook 9.80
    comment: Ay Up Duck was fourth last time out, but he is winless since a success four starts back and has finished sixth, then unplaced, in between, with a 58-day break to overcome.
    DATA: model 10.0% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 1 Aug Goodwood Flat 7f Good To Firm 12/13; 13 Sep Doncaster Flat 6f Good 6/16; 22 Oct Southwell (AW) Flat 6f Standard 4/9 fig 75
    DATA for: Trainer 21% wins (7/33), last 14 days; Has won at this trip or further; First-time headgear
- Twilight Fun (hrs_31835181) | 6yo G | 132lb | OR 77 | draw 4 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/7) | headgear b | last run 19 days | form 482640 | MARKET 9.1% | 09:00 median 9.00 | Matchbook 11.00
    comment: Twilight Fun is yet to win in his last six starts, though a second four starts back shows he can go close, and he has run over today's trip and going.
    DATA: model 7.0% | style Leader (led 54% of runs) | runs in data 11 | last 3: 15 Sep Yarmouth Flat 5.2f Good To Soft 6/6; 3 Nov Wolverhampton (AW) Flat 6f Standard 4/12 fig 76; 30 Nov Kempton (AW) Flat 6f Standard / Slow 11/11 fig 59
    DATA for: Has won at this trip or further
- Logi Bear (hrs_49142107) | 3yo G | 130lb | OR 75 | draw 7 | jockey Luke Morris | trainer John Butler (14d 2/21) | headgear p | last run 10 days | form 217916 | MARKET 3.9% | 09:00 median 17.00 | Matchbook 34.00
    comment: Logi Bear won two starts back and five starts back, but he was only sixth last time out and ninth and seventh in between, so the form is patchy.
    DATA: model 17.0% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 12 Oct Newcastle Flat 6f Standard 9/11; 5 Nov Southwell (AW) Flat 6f Standard 1/9 fig 78; 9 Dec Lingfield (AW) Flat 6f Standard 6/9 fig 67
    DATA for: Has won at this trip or further
- Betsen (hrs_35040019) | 5yo G | 132lb | OR 77 | draw 8 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 5/59) | headgear - | last run 17 days | form 398049 | MARKET 3.3% | 09:00 median 23.00 | Matchbook 36.00
    DATA: model 7.0% | style Held up (led 4% of runs) | runs in data 16 | last 3: 16 Nov Wolverhampton (AW) Flat 5f Standard 11/11 fig 70; 27 Nov Southwell (AW) Flat 6f Standard 4/6 fig 74; 2 Dec Southwell (AW) Flat 6f Standard 9/9 fig 68
    DATA against: Course: hold-up horses have won 0.7× their fair share at 6f here

## 3:19 Wolverhampton (AW) | race_id rac_32308090204 | Midnite, A Next Generation Betting App Handicap Stakes
Flat | Class 5 | 5f21y | going Standard | AW | 8 runners | rating band 0-75 | age 3yo+
DATA pace: Even - Two likely leaders (Sheik Yerbouti, Beauzon). A fair, even gallop is most likely.
- South Shore (hrs_35321048) | 5yo G | 134lb | OR 74 | draw 2 | jockey Marco Ghiani | trainer Robert Cowell (14d 0/8) | headgear - | last run 16 days | form 129572 | MARKET 31.0% | 09:00 median 2.75 | Matchbook 3.15
    comment: South Shore bounces back from a seventh and a ninth in the form book with a second last time out just 16 days ago, and he has run over today's trip and going before.
    DATA: model 18.3% | style Prominent (led 3% of runs) | runs in data 15 | last 3: 7 Nov Southwell (AW) Flat 5f Standard 5/14 fig 75; 19 Nov Newcastle (AW) Flat 5f Standard 7/14 fig 68; 3 Dec Southwell (AW) Flat 5f Standard 2/12 fig 78
    DATA for: Best recent form figure 78, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- El Bufalo (hrs_38089191) | 5yo G | 133lb | OR 73 | draw 4 | jockey Finley Marsh | trainer Thomas Faulkner (14d 0/4) | headgear tp | last run 12 days | form 629359 | MARKET 16.1% | 09:00 median 5.50 | Matchbook 5.90
    comment: The risk is a ninth last time out, and he is yet to win in that spell.
    DATA: model 11.3% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 29 Jun Ffos Las Flat 5f Good 3/5; 16 Nov Wolverhampton (AW) Flat 5f Standard 5/11 fig 72; 7 Dec Wolverhampton (AW) Flat 6f Standard 9/9 fig 64
    DATA for: Has won at this trip or further
- Jax Edge (hrs_30850463) | 6yo M | 135lb | OR 75 | draw 6 | jockey Charlie Tucker(7) | trainer Christopher Mason (14d 0/2) | headgear - | last run 16 days | form 236724 | MARKET 11.8% | 09:00 median 7.50 | Matchbook 8.00
    comment: She is yet to win in her last six, which is the one reservation, but she looks well placed from stall six.
    DATA: model 19.5% | style Prominent (led 23% of runs) | runs in data 12 | last 3: 19 Oct Wolverhampton (AW) Flat 6f Standard 7/12 fig 72; 17 Nov Southwell (AW) Flat 5f Standard 2/13 fig 77; 3 Dec Southwell (AW) Flat 5f Standard 4/12 fig 74
    DATA for: Best recent form figure 77, 8 lb above field average; Official rating 75, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average
- Sam's Hope (hrs_28535885) | 6yo M | 132lb | OR 72 | draw 1 | jockey Cieren Fallon | trainer Martin Dunne (14d 1/5) | headgear t | last run 16 days | form 927965 | MARKET 11.3% | 09:00 median 7.00 | Matchbook 9.40
    comment: Sam's Hope is winless in her last six, with finishes of fifth last time out and a second five starts back the only real highlights among some modest efforts.
    DATA: model 8.8% | style Held up (led 4% of runs) | runs in data 9 | last 3: 1 May Ascot Flat 5f Good To Firm 9/17; 2 Jul Nottingham Flat 5f Good To Firm 6/6; 3 Dec Southwell (AW) Flat 5f Standard 5/12 fig 68
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
- Alondra (hrs_39191166) | 4yo F | 133lb | OR 73 | draw 3 | jockey Christian Howarth(3) | trainer Scott Dixon (14d 5/21) | headgear - | last run 2 days | form 107D77 | MARKET 10.8% | 09:00 median 8.50 | Matchbook 8.60
    DATA: model 13.9% | style Prominent (led 4% of runs) | runs in data 16 | last 3: 3 Dec Southwell (AW) Flat 5f Standard 3/12 fig 74; 8 Dec Wolverhampton (AW) Flat 5f Standard 7/10 fig 68; 17 Dec Chelmsford (AW) Flat 6f Standard 7/7 fig 56
    DATA for: Best recent form figure 74, 5 lb above field average; Trainer 24% wins (5/21), last 14 days; Has won at this trip or further
    DATA against: Last-run finishing speed -2.2% vs that field (faded)
- Sheik Yerbouti (hrs_61521614) | 5yo G | 125lb | OR 65 | draw 7 | jockey David Egan | trainer Grace Harris (14d 1/8) | headgear - | last run 10 days | form 751041 | MARKET 10.0% | 09:00 median 8.50 | Matchbook 9.80
    comment: Sheik Yerbouti arrives in good heart, a winner last time out just ten days ago and again four starts back, and he has run over today's trip and going.
    DATA: model 13.3% | style Prominent (led 54% of runs) | runs in data 9 | last 3: 19 Oct Wolverhampton (AW) Flat 5f Standard 11/11 fig 36; 22 Nov Lingfield (AW) Flat 5f Standard 4/10 fig 60; 9 Dec Lingfield (AW) Flat 5f Standard 1/8 fig 61
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 61, 8 lb below field average
- Prince of Pillo (hrs_30765133) | 6yo G | 126lb | OR 66 | draw 8 | jockey Warren Fentiman(3) | trainer Richard & Peter Fahey (14d 4/13) | headgear - | last run 14 days | form 009248 | MARKET 6.5% | 09:00 median 13.50 | Matchbook 15.50
    DATA: model 9.8% | style Held up (led 5% of runs) | runs in data 9 | last 3: 19 Oct Southwell (AW) Flat 6f Standard 2/10 fig 71; 5 Nov Southwell (AW) Flat 6f Standard 4/9 fig 69; 5 Dec Newcastle (AW) Flat 6f Standard 8/9 fig 54
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Trainer 31% wins (4/13), last 14 days
- Beauzon (hrs_24506272) | 7yo G | 121lb | OR 61 | draw 5 | jockey William Cox | trainer Ian Williams (14d 2/18) | headgear - | last run 7 days | form 006008 | MARKET 2.5% | 09:00 median 23.00 | Matchbook 70.00
    comment: On the plus side, he's back quickly after seven days and has run over today's trip and going.
    DATA: model 5.1% | style Leader (led 63% of runs) | runs in data 21 | last 3: 28 Oct Kempton (AW) Flat 7f Standard / Slow 11/13 fig 51; 23 Nov Wolverhampton (AW) Flat 7f Standard 10/11 fig 49; 12 Dec Wolverhampton (AW) Flat 7f Standard 8/10 fig 53
    DATA for: Has won at this trip or further; Carries 9 lb less than average
    DATA against: Best recent form figure 53, 16 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 61, 9 lb below field average; Poor recent finishing positions

## 3:55 Wolverhampton (AW) | race_id rac_32308092141 | Midnite Built Different Handicap Stakes
Flat | Class 2 | 5f21y | going Standard | AW | 8 runners | rating band 0-105 | age 3yo+
DATA pace: Even - Two likely leaders (Clearpoint, Law of Average). A fair, even gallop is most likely.
- Partisan Hero (hrs_32499964) | 6yo G | 135lb | OR 103 | draw 5 | jockey Billy Loughnane | trainer David Loughnane (14d 3/15) | headgear p | last run 22 days | form 327003 | MARKET 28.9% | 09:00 median 3.00 | Matchbook 3.35 | CHECK (skip line 2.85)
    DATA: model 10.9% | style Prominent (led 8% of runs) | runs in data 9 | last 3: 21 Aug York Flat 5f Good To Soft 15/18; 13 Sep Curragh Flat 5f Yielding 12/17; 27 Nov Southwell (AW) Flat 6f Standard 3/8 fig 105
    DATA for: Best recent form figure 105, 17 lb above field average; Official rating 103, 10 lb above field average; Trainer 20% wins (3/15), last 14 days; Has won at this trip or further
    DATA against: Carries 10 lb more than average
- Sandal's Song (hrs_52831198) | 3yo G | 132lb | OR 100 | draw 7 | jockey Pierre-Louis Jamin | trainer K. R. Burke (14d 5/11) | headgear - | last run 183 days | form 13-622 | MARKET 23.4% | 09:00 median 3.50 | Matchbook 4.30
    DATA: model 23.9% | style Unknown | runs in data 1 | last 3: 19 Jun Ascot Flat 5f Good To Firm 2/27
    DATA for: Official rating 100, 7 lb above field average; Trainer 45% wins (5/11), last 14 days
    DATA against: Carries 7 lb more than average; Returns from a 183-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Atomic Force (hrs_24358166) | 7yo G | 124lb | OR 92 | draw 6 | jockey Kieran Shoemark | trainer Edward Bethell (14d 0/5) | headgear - | last run 33 days | form 103209 | MARKET 10.7% | 09:00 median 8.00 | Matchbook 9.20
    DATA: model 7.6% | style Held up (led 5% of runs) | runs in data 8 | last 3: 13 Jun Chester Flat 5.1f Good To Soft 2/10; 12 Sep Doncaster Flat 5.7f Good 15/21; 16 Nov Wolverhampton (AW) Flat 5f Standard 9/11 fig 84
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 84, 4 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights)
- Tan Rapido (hrs_35459018) | 5yo G | 116lb | OR 83 | draw 2 | jockey Luke Morris | trainer Charlie Fellowes (14d 1/7) | headgear - | last run 16 days | form 812371 | MARKET 10.7% | 09:00 median 8.50 | Matchbook 8.80
    comment: Tan Rapido won last time out, 16 days ago, and has run over today's trip and going, but a seventh two starts back and an eighth six starts back show his inconsistency.
    DATA: model 9.4% | style Held up (led 5% of runs) | runs in data 8 | last 3: 16 Nov Wolverhampton (AW) Flat 5f Standard 3/11 fig 79; 21 Nov Lingfield (AW) Flat 6f Standard 7/11 fig 74; 3 Dec Chelmsford (AW) Flat 5f Standard 1/5 fig 78
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 79, 9 lb below field average; Official rating 83, 10 lb below field average
- Tatterstall (hrs_29227961) | 6yo G | 123lb | OR 91 | draw 1 | jockey David Egan | trainer Michael Dods (14d 0/4) | headgear p | last run 14 days | form 250195 | MARKET 7.9% | 09:00 median 11.50 | Matchbook 12.00
    comment: Tatterstall was a fifth last time out, 14 days ago, after a ninth and a win three starts back, so his form is patchy, though he has run over today's trip and going.
    DATA: model 11.9% | style Prominent (led 38% of runs) | runs in data 7 | last 3: 12 Sep Lingfield Flat 5f Standard 1/10; 30 Oct Newcastle (AW) Flat 5f Standard 9/12 fig 83; 5 Dec Newcastle (AW) Flat 5f Standard 5/9 fig 89
    DATA for: Has won at this trip or further
- Law of Average (hrs_36555484) | 5yo G | 124lb | OR 92 | draw 8 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/7) | headgear - | last run 33 days | form 131431 | MARKET 7.9% | 09:00 median 10.00 | Matchbook 14.00
    comment: Won last time out and has three wins in his last six starts, with a third and a fourth in between, and he has run over today's trip and going before.
    DATA: model 17.7% | style Leader (led 54% of runs) | runs in data 7 | last 3: 17 Jul Hamilton Flat 5f Good To Firm 4/5; 12 Sep Lingfield Flat 5f Standard 3/10; 16 Nov Wolverhampton (AW) Flat 5f Standard 1/11 fig 89
    DATA for: Has won at this trip or further; Good recent finishing positions
- Clearpoint (hrs_28535647) | 6yo G | 131lb | OR 99 | draw 4 | jockey Alistair Rawlinson | trainer Simon Hodgson (14d 0/6) | headgear - | last run 194 days | form 2-2255 | MARKET 6.7% | 09:00 median 13.00 | Matchbook 14.50
    comment: Clearpoint arrives yet to win in his last five, but three seconds in that spell show he can go close, and he has run over today's trip and going before.
    DATA: model 13.6% | style Leader (led 57% of runs) | runs in data 4 | last 3: 21 Mar Southwell Flat 5f Standard 2/12; 1 May Goodwood Flat 5f Good 5/11; 8 Jun Windsor Flat 5.1f Good To Soft 5/6
    DATA for: Official rating 99, 6 lb above field average
    DATA against: Last-run finishing speed -2.7% vs that field (faded); Carries 6 lb more than average; Returns from a 194-day break
- Forager (hrs_412693386) | 4yo F | 116lb | OR 82 | draw 3 | jockey Tyler Heard | trainer Simon Pearce (14d 0/5) | headgear - | last run 11 days | form 741464 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 27.00
    comment: Forager has been fourth in two of her last three outings, and she is a winner four starts back, but she has not won since and is back after just 11 days.
    DATA: model 5.0% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 6 Oct Leicester Flat 5f Good To Firm 4/11; 30 Oct Newcastle (AW) Flat 5f Standard 6/12 fig 84; 8 Dec Wolverhampton (AW) Flat 5f Standard 4/10 fig 81
    DATA for: Has won at this trip or further; Carries 9 lb less than average
    DATA against: Best recent form figure 84, 4 lb below field average; Official rating 82, 11 lb below field average

## 4:30 Wolverhampton (AW) | race_id rac_32308094078 | AW Trials Day - Lingfield 2nd January Handicap Stakes
Flat | Class 4 | 7f36y | going Standard | AW | 8 runners | rating band 0-85 | age 3yo+
DATA pace: Even - Two likely leaders (Lexington Jet, Sergeant Pep). A fair, even gallop is most likely.
- Khaleejy (hrs_47192166) | 5yo G | 136lb | OR 86 | draw 5 | jockey Marco Ghiani | trainer Ismail Mohammed & Jose Santos (14d 0/3) | headgear tp (1st time) | last run 17 days | form 14233 | MARKET 27.1% | 09:00 median 3.25 | Matchbook 3.50 | CHECK (skip line 3.09)
    comment: Khaleejy is a consistent sort, third last time out, another third two starts back and a second three starts back, and he returns fresh enough after 17 days having run over today's trip and going before.
    DATA: model 21.1% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 2 Jul Kempton Flat 7f Standard To Slow 2/8; 29 Oct Southwell (AW) Flat 7f Standard 3/14 fig 89; 2 Dec Newcastle (AW) Flat 7f Standard 3/13 fig 88
    DATA for: Best recent form figure 89, 6 lb above field average; Has won at this trip or further; Good recent finishing positions; First-time headgear
- Drifts Away (hrs_37027039) | 5yo G | 133lb | OR 83 | draw 6 | jockey Kieran Shoemark | trainer T. J. Kent (14d 0/1) | headgear b | last run 26 days | form 119262 | MARKET 19.8% | 09:00 median 4.33 | Matchbook 4.90
    comment: He has run over today's trip and going, which helps, though 133 lb from stall six looks a tall order.
    DATA: model 16.8% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 5 Oct Yarmouth Flat 8f Good To Firm 2/11; 26 Oct Kempton (AW) Flat 8f Standard / Slow 6/13 fig 81; 23 Nov Wolverhampton (AW) Flat 7f Standard 2/10 fig 86
    DATA for: Has won at this trip or further; Good recent finishing positions
- Ghisa (hrs_56811405) | 3yo F | 133lb | OR 83 | draw 4 | jockey Paddy Bradley | trainer Charlie Fellowes (14d 1/7) | headgear h | last run 25 days | form 331421 | MARKET 16.0% | 09:00 median 5.50 | Matchbook 6.00
    comment: Ghisa arrives in cracking form, a winner last time out, a second two starts back, and a winner four starts back, and she has run over today's trip and going before.
    DATA: model 18.1% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 19 Oct Pontefract Flat 6f Heavy 4/10 fig 79; 7 Nov Doncaster Flat 7f Good To Soft 2/12 fig 81; 24 Nov Wolverhampton (AW) Flat 7f Standard 1/10 fig 80
    DATA for: Has won at this trip or further; Good recent finishing positions
- Rogue Messiah (hrs_55392750) | 3yo G | 135lb | OR 85 | draw 2 | jockey Luke Morris | trainer James Owen (14d 6/39) | headgear p | last run 29 days | form 198273 | MARKET 9.1% | 09:00 median 10.00 | Matchbook 10.50
    comment: Rogue Messiah comes here on the up after a third last time out, and a second three starts back shows he can still run well.
    DATA: model 12.6% | style Midfield (led 8% of runs) | runs in data 7 | last 3: 23 Sep Kempton Flat 7f Standard To Slow 2/13; 26 Oct Kempton (AW) Flat 7f Standard / Slow 7/12 fig 84; 20 Nov Wolverhampton (AW) Flat 7f Standard 3/9 fig 81
    DATA for: Good recent finishing positions
- Warm Spell (hrs_35149429) | 5yo G | 130lb | OR 80 | draw 3 | jockey Billy Loughnane | trainer Mark Loughnane (14d 1/18) | headgear - | last run 18 days | form 33-806 | MARKET 8.9% | 09:00 median 9.50 | Matchbook 11.00
    comment: The risk is a sixth last time out and no win in his last five starts, with 130 lb to carry.
    DATA: model 3.3% | style Unknown | runs in data 3 | last 3: 18 Apr Thirsk Flat 7f Good 8/12; 9 May Haydock Flat 7f Good To Soft 10/10; 1 Dec Wolverhampton (AW) Flat 7f Standard 6/11 fig 77
    DATA against: Best recent form figure 77, 6 lb below field average; Poor recent finishing positions
- Sergeant Pep (hrs_29917965) | 6yo G | 129lb | OR 79 | draw 8 | jockey David Egan | trainer Clive Cox (14d 0/8) | headgear - | last run 18 days | form 323232 | MARKET 8.4% | 09:00 median 10.00 | Matchbook 12.00
    comment: Sergeant Pep has finished second last time out, third two starts back and second three starts back, a consistent record, and he has run over today's trip and going before, returning after 18 days. The one concern is that he is yet to win in his last six, and he carries 129 lb from draw 8.
    DATA: model 12.6% | style Leader (led 54% of runs) | runs in data 7 | last 3: 11 Sep Salisbury Flat 6f Soft 2/8; 2 Nov Wolverhampton (AW) Flat 7f Standard 3/9 fig 78; 1 Dec Wolverhampton (AW) Flat 7f Standard 2/11 fig 78
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 78, 5 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Lexington Jet (hrs_40919102) | 4yo G | 134lb | OR 84 | draw 7 | jockey Hector Crouch | trainer David Loughnane (14d 3/15) | headgear b | last run 16 days | form 609701 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 13.00
    comment: Lexington Jet is a recent winner, scoring last time out just 16 days ago, and has run over today's trip and going, but that sits among a sixth, unplaced, ninth and seventh in his prior runs.
    DATA: model 5.1% | style Leader (led 29% of runs) | runs in data 12 | last 3: 25 Jul Chester Flat 10.3f Good 7/7; 4 Sep Kempton Flat 7f Standard To Slow 12/13; 3 Dec Chelmsford (AW) Flat 7f Standard 1/10 fig 84
    DATA for: Trainer 20% wins (3/15), last 14 days; Has won at this trip or further
- Dapper Guest (hrs_41814759) | 4yo G | 135lb | OR 85 | draw 1 | jockey Connor Planas | trainer George Margarson (14d 0/1) | headgear v | last run 12 days | form 100463 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 48.00
    DATA: model 10.4% | style Held up (led 4% of runs) | runs in data 15 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 4/14 fig 88; 3 Dec Chelmsford (AW) Flat 7f Standard 6/10 fig 81; 7 Dec Lingfield (AW) Flat 7f Standard 3/5 fig 78
    DATA for: Best recent form figure 88, 5 lb above field average; Has won at this trip or further

## 5:00 Wolverhampton (AW) | race_id rac_32308096015 | Make The Move To Midnite Handicap Stakes
Flat | Class 6 | 1m1f104y | going Standard | AW | 13 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Blue Hill (hrs_50435315) | 3yo F | 137lb | OR 57 | draw 8 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 2/17) | headgear b | last run 5 days | form 734351 | MARKET 19.3% | 09:00 median 4.33 | Matchbook 4.50 | CHECK (skip line 4.11)
    comment: Blue Hill arrives a winner last time out, just five days ago, and she has run over today's trip and on this going before, with a third five starts back her best other finish recently. The risk is a quick turnaround, carrying 137 lb from stall eight.
    DATA: model 13.0% | style Held up (led 4% of runs) | runs in data 10 | last 3: 2 Dec Newcastle (AW) Flat 8f Standard 3/10 fig 57; 12 Dec Wolverhampton (AW) Flat 9.5f Standard 5/7 fig 51; 14 Dec Lingfield (AW) Flat 8f Standard 1/12 fig 63
    DATA for: Best recent form figure 63, 10 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Last-run finishing speed +4.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Perfect Judgement (hrs_36234625) | 5yo G | 130lb | OR 54 | draw 5 | jockey Hector Crouch | trainer Hugo Palmer (14d 1/9) | headgear p | last run 15 days | form 502588 | MARKET 14.0% | 09:00 median 5.50 | Matchbook 6.80
    comment: The main risk is back-to-back eighth-placed finishes, and he is yet to win in his last six.
    DATA: model 7.0% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 2 Sep Navan Flat 8.1f Good 5/16; 18 Sep Dundalk Flat 8f Standard 8/14; 4 Dec Newcastle (AW) Flat 8f Standard 8/12 fig 47
    DATA against: Best recent form figure 47, 6 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Shielas Well (hrs_42163240) | 4yo F | 124lb | OR 48 | draw 4 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 2/18) | headgear p | last run 5 days | form 300632 | MARKET 10.2% | 09:00 median 8.00 | Matchbook 8.80
    comment: Yet to win in her last six starts, Shielas Well is hard to fancy, but she was second last time out, a third two starts back, and has run over today's trip and going before.
    DATA: model 8.4% | style Midfield (led 23% of runs) | runs in data 10 | last 3: 22 Nov Lingfield (AW) Flat 10f Standard 6/12 fig 45; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 3/12 fig 49; 14 Dec Lingfield (AW) Flat 10f Standard 2/14 fig 47
    DATA for: Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 48, 7 lb below field average
- Manton Road (hrs_42943936) | 4yo G | 132lb | OR 56 | draw 3 | jockey Kieren Fox | trainer Richard Phillips (14d 0/12) | headgear - | last run 27 days | form 154331 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 8.20
    comment: Manton Road arrives a last-time-out winner, with a third two starts back and another three starts back, and he has run over today's trip and going before.
    DATA: model 11.6% | style Held up (led 4% of runs) | runs in data 13 | last 3: 15 Sep Wolverhampton Flat 8.6f Standard 3/12; 29 Sep Wolverhampton Flat 9.5f Standard 3/13; 22 Nov Lingfield (AW) Flat 10f Standard 1/12 fig 53
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- New Bay Star (hrs_56746368) | 3yo G | 131lb | OR 57 | draw 11 | jockey Jason Watson | trainer Michael Appleby (14d 7/33) | headgear p | last run 12 days | form 607755 | MARKET 9.3% | 09:00 median 7.00 | Matchbook 12.50
    DATA: model 4.9% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 26 Oct Southwell (AW) Flat 8f Standard 7/9 fig 52; 7 Nov Southwell (AW) Flat 16.5f Standard 5/10 fig 57; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 5/12 fig 56
    DATA for: Best recent form figure 57, 4 lb above field average; Trainer 21% wins (7/33), last 14 days
- Typeface (hrs_50590337) | 4yo G | 131lb | OR 55 | draw 9 | jockey Billy Loughnane | trainer Ian Williams (14d 2/18) | headgear tp | last run 16 days | form 432108 | MARKET 8.5% | 09:00 median 9.00 | Matchbook 11.50
    comment: Typeface was beaten into eighth last time and unplaced the run before, so the recent trend is poor, though he did win three starts back and has run over today's trip and going.
    DATA: model 5.3% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 1/11 fig 55; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 12/12 fig 27; 3 Dec Southwell (AW) Flat 8f Standard 8/9 fig 45
- Magic Runner (hrs_46078081) | 4yo F | 124lb | OR 48 | draw 1 | jockey Luke Morris | trainer Ruth Carr (14d 0/14) | headgear - | last run 7 days | form 893432 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 12.00
    comment: Magic Runner is yet to win in her last six starts, though a second last time out and a third two starts back show she's in decent heart after just seven days off.
    DATA: model 8.2% | style Held up (led 5% of runs) | runs in data 16 | last 3: 3 Nov Wolverhampton (AW) Flat 12f Standard 4/11 fig 50; 4 Dec Newcastle (AW) Flat 10f Standard 3/14 fig 45; 12 Dec Wolverhampton (AW) Flat 9.5f Standard 2/7 fig 43
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 48, 7 lb below field average; Trainer 0 wins from 14 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Beauty Generation (hrs_33789553) | 5yo G | 135lb | OR 59 | draw 6 | jockey Josephine Gordon | trainer Ross Burdon (14d 0/5) | headgear p | last run 22 days | form 513220 | MARKET 5.4% | 09:00 median 15.00 | Matchbook 17.50
    comment: Beauty Generation was beaten last time out but has twice finished second and once third in the three runs before that, and he's back after 22 days having run over today's trip and going before.
    DATA: model 9.5% | style Midfield (led 29% of runs) | runs in data 10 | last 3: 11 Aug Nottingham Flat 10.2f Good To Firm 2/8; 2 Oct Newcastle Flat 8f Standard 2/6; 27 Nov Southwell (AW) Flat 8f Standard 10/13 fig 51
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights)
- Aurelune (hrs_61012630) | 3yo F | 131lb | OR 57 | draw 7 | jockey Warren Fentiman(3) | trainer Richard & Peter Fahey (14d 4/13) | headgear p | last run 24 days | form 673226 | MARKET 5.1% | 09:00 median 12.00 | Matchbook 27.00
    comment: Aurelune was beaten into sixth last time out after a second, a second and a third in the three runs before, and she is yet to win in her last six.
    DATA: model 9.2% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 2 Sep Hamilton Flat 8.3f Soft 2/10; 19 Oct Southwell (AW) Flat 8f Standard 2/14 fig 60; 25 Nov Kempton (AW) Flat 8f Standard / Slow 6/12 fig 54
    DATA for: Best recent form figure 60, 7 lb above field average; Trainer 31% wins (4/13), last 14 days; Good recent finishing positions
- Silent Affair (hrs_43984024) | 4yo F | 135lb | OR 59 | draw 2 | jockey David Egan | trainer John Butler (14d 2/21) | headgear - | last run 503 days | form 42746- | MARKET 5.0% | 09:00 median 17.00 | Matchbook 17.50
    comment: Winless in her last five, Silent Affair was sixth last time out, with a second four starts back her best finish, and she returns after 503 days off.
    DATA: model 8.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 503-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Charencey (hrs_36515605) | 6yo G | 123lb | OR 47 | draw 10 | jockey Joe Leavy | trainer Ian Williams (14d 2/18) | headgear tv | last run 27 days | form 223350 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 42.00
    comment: Charencey has been in the frame in four of his last six, including a third three starts back, but he was unplaced last time and remains winless in that spell.
    DATA: model 4.7% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 21 Aug Ffos Las Flat 10f Good 3/10; 8 Sep Leicester Flat 10f Good To Soft 5/9; 22 Nov Lingfield (AW) Flat 10f Standard 10/12 fig 41
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 41, 12 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 47, 8 lb below field average
- Sunshine And Roses (hrs_53420367) | 3yo F | 130lb | OR 56 | draw 13 | jockey Finley Marsh | trainer John Mackie (14d 2/9) | headgear - | last run 12 days | form 026006 | MARKET 1.9% | 09:00 median 29.00 | Matchbook 85.00
    comment: Winless in her last six, Sunshine And Roses was sixth last time out, 12 days ago, and has been unplaced in two of her other starts since a second five starts back, so she is hard to fancy.
    DATA: model 4.8% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 19 Oct Southwell (AW) Flat 8f Standard 10/14 fig 49; 27 Nov Southwell (AW) Flat 8f Standard 13/13 fig 31; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 6/12 fig 53
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Poor recent finishing positions
- Sixfiveseven (hrs_37701629) | 6yo G | 134lb | OR 58 | draw 12 | jockey Seamus Cronin(3) | trainer Barry Brennan (14d 1/6) | headgear tb | last run 18 days | form 964760 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 70.00
    comment: The main risk is a poor run of form, with nothing better than a fourth in his last six.
    DATA: model 4.5% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 14 Jun Salisbury Flat 9.9f Good 7/10; 4 Nov Nottingham Flat 8.5f Soft 6/15 fig 55; 1 Dec Kempton (AW) Flat 11f Standard / Slow 11/13 fig 53
    DATA against: Poor recent finishing positions

## 5:30 Wolverhampton (AW) | race_id rac_32308097952 | ARC £1M Bonus Handicap Stakes (Div I)
Flat | Class 6 | 7f36y | going Standard | AW | 10 runners | rating band 0-52 | age 3yo+
DATA pace: Lone leader - Aspire To Glory is the only habitual front-runner and may be allowed an easy lead.
- Aspire To Glory (hrs_35336273) | 5yo G | 132lb | OR 49 | draw 2 | jockey Marco Ghiani | trainer Dylan Cunha (14d 1/16) | headgear tb | last run 53 days | form 591694 | MARKET 19.1% | 09:00 median 4.50 | Matchbook 4.80 | CHECK (skip line 4.27)
    comment: Fourth last time out and a winner four starts back, but Aspire To Glory is otherwise patchy, with a ninth two starts back and a sixth before that.
    DATA: model 9.4% | style Leader (led 38% of runs) | runs in data 11 | last 3: 13 Oct Wolverhampton Flat 7.2f Standard 6/9; 19 Oct Southwell (AW) Flat 7f Standard 9/9 fig 25; 27 Oct Wolverhampton (AW) Flat 7f Standard 4/11 fig 51
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
- Northern Tempest (hrs_52055080) | 3yo G | 131lb | OR 48 | draw 6 | jockey Billy Loughnane | trainer Tony Carroll (14d 5/59) | headgear - | last run 19 days | form 465565 | MARKET 16.3% | 09:00 median 5.50 | Matchbook 5.60
    comment: Northern Tempest is consistent, finishing fifth last time out and no worse than sixth in his last six, and he's back after just 19 days having run over today's trip and going before.
    DATA: model 12.9% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 19 Aug Carlisle Flat 5.8f Soft 5/8; 3 Sep Newcastle Flat 6f Standard 6/7; 30 Nov Kempton (AW) Flat 7f Standard / Slow 5/13 fig 50
- Forever Twenty (hrs_61521663) | 3yo F | 130lb | OR 47 | draw 1 | jockey Luke Morris | trainer Ivan Furtado (14d 2/19) | headgear t | last run 30 days | form 394632 | MARKET 12.3% | 09:00 median 7.50 | Matchbook 7.20
    comment: She is yet to win in her last six starts, though, and 130 lb is a notable burden.
    DATA: model 12.7% | style Midfield (led 8% of runs) | runs in data 13 | last 3: 16 Sep Beverley Flat 8.5f Good 6/10; 2 Oct Newcastle Flat 7.1f Standard 3/12; 19 Nov Newcastle (AW) Flat 7f Standard 2/13 fig 52
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
- Mickey Mongoose (hrs_30151296) | 6yo G | 130lb | OR 47 | draw 10 | jockey Duran Fentiman | trainer Olly Williams (14d 0/2) | headgear b | last run 8 days | form 644632 | MARKET 12.1% | 09:00 median 7.00 | Matchbook 8.00
    comment: Mickey Mongoose is in decent nick after a second last time out and a third two starts back, and he has run over today's trip and going, but he's yet to win in his last six and must shoulder 130 lb from draw 10 just eight days after his last run.
    DATA: model 15.7% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 25 Nov Newcastle (AW) Flat 7f Standard 6/10 fig 37; 2 Dec Southwell (AW) Flat 7f Standard 3/11 fig 46; 11 Dec Southwell (AW) Flat 7f Standard 2/10 fig 52
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 6, older than most of this field
- Joud (hrs_59059259) | 3yo F | 134lb | OR 51 | draw 9 | jockey Kieran Shoemark | trainer Edward Bethell (14d 0/5) | headgear p (1st time) | last run 24 days | form 452630 | MARKET 10.3% | 09:00 median 8.50 | Matchbook 9.00
    comment: Joud has been consistent without being rewarded, with a second four starts back and a third two starts back, and she has run over today's trip and going before.
    DATA: model 14.4% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 15 Oct Southwell (AW) Flat 8f Standard 6/14 fig 53; 31 Oct Southwell (AW) Flat 8f Standard 3/12 fig 53; 25 Nov Newcastle (AW) Flat 7f Standard 11/12 fig 36
    DATA for: Best recent form figure 53, 4 lb above field average; First-time headgear
- Mister Moet (hrs_52117359) | 3yo G | 133lb | OR 50 | draw 7 | jockey Christian Howarth(3) | trainer Scott Dixon (14d 5/21) | headgear b | last run 4 days | form 047715 | MARKET 9.2% | 09:00 median 9.50 | Matchbook 10.00
    DATA: model 16.8% | style Prominent (led 3% of runs) | runs in data 22 | last 3: 24 Nov Wolverhampton (AW) Flat 6f Standard 7/13 fig 41; 8 Dec Wolverhampton (AW) Flat 6f Standard 1/10 fig 52; 15 Dec Wolverhampton (AW) Flat 6f Standard 5/10 fig 46
    DATA for: Trainer 24% wins (5/21), last 14 days
- Power Cut (hrs_57941926) | 3yo G | 129lb | OR 44 | draw 3 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/7) | headgear - | last run 114 days | form -56873 | MARKET 8.8% | 09:00 median 7.50 | Matchbook 14.50
    comment: Winless in his last five and absent 114 days, Power Cut is hard to fancy, with finishes of seventh, eighth, sixth and fifth before a third last time out.
    DATA: model 4.2% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 7 Jul Wolverhampton Flat 6.1f Standard 8/9; 18 Aug Lingfield Flat 7f Standard 7/10; 27 Aug Lingfield Flat 7f Standard 3/11
    DATA against: Returns from a 114-day break
- Ballsgrove Boy (hrs_41346361) | 4yo G | 135lb | OR 52 | draw 8 | jockey Jack Doughty | trainer Stuart Williams (14d 2/15) | headgear t (1st time) | last run 109 days | form 770-77 | MARKET 6.8% | 09:00 median 11.00 | Matchbook 16.00
    comment: The big risk is a poor profile, with four sevenths in his last five and 109 days off.
    DATA: model 7.8% | style Unknown | runs in data 2 | last 3: 23 Jul Yarmouth Flat 6f Good To Firm 7/7; 1 Sep Wolverhampton Flat 5.1f Standard 7/8
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -2.6% vs that field (faded); Returns from a 109-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Byerley Lady (hrs_17392551407) | 4yo F | 129lb | OR 44 | draw 5 | jockey David Egan | trainer Ian Williams (14d 2/18) | headgear - | last run 25 days | form 779 | MARKET 3.3% | 09:00 median 19.00 | Matchbook 48.00
    comment: Byerley Lady is hard to fancy, beaten in all three recent runs with a ninth last time out, and a seventh two starts back, and a seventh three starts back.
    DATA: model 3.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 29 Sep Wolverhampton Flat 7.2f Standard 7/10; 22 Oct Southwell (AW) Flat 6f Standard 7/8 fig 28; 24 Nov Wolverhampton (AW) Flat 6f Standard 9/10 fig 47
    DATA against: Poor recent finishing positions
- Baggie Boy (hrs_59895794) | 3yo G | 130lb | OR 47 | draw 4 | jockey Joe Leavy | trainer Grace Harris (14d 1/8) | headgear - | last run 25 days | form 680050 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 95.00
    DATA: model 2.5% | style Held up (led 8% of runs) | runs in data 6 | last 3: 21 Sep Wolverhampton Flat 7.2f Standard 10/10; 28 Oct Kempton (AW) Flat 8f Standard / Slow 5/6 fig 34; 24 Nov Lingfield (AW) Flat 10f Standard 14/14
    DATA against: Best recent form figure 34, 15 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights)

## 6:00 Wolverhampton (AW) | race_id rac_32308365258 | ARC £1M Bonus Handicap Stakes (Div II)
Flat | Class 6 | 7f36y | going Standard | AW | 10 runners | rating band 0-52 | age 3yo+
DATA pace: Lone leader - Ardaddy is the only habitual front-runner and may be allowed an easy lead.
- Ardaddy (hrs_41189645) | 4yo G | 131lb | OR 48 | draw 7 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 7/33) | headgear - | last run 7 days | form 730625 | MARKET 27.6% | 09:00 median 3.25 | Matchbook 3.35 | CHECK (skip line 3.09)
    comment: Ardaddy is yet to win in his last six, though a second two starts back and a fifth last time out show he's competitive, and he has run over today's trip and going.
    DATA: model 14.6% | style Leader (led 23% of runs) | runs in data 14 | last 3: 21 Nov Newcastle (AW) Flat 5f Standard 6/14 fig 48; 2 Dec Southwell (AW) Flat 7f Standard 2/11 fig 50; 12 Dec Newcastle (AW) Flat 8f Standard 5/9 fig 47
    DATA for: Best recent form figure 50, 5 lb above field average; Trainer 21% wins (7/33), last 14 days; Pace: may get an uncontested lead
- Age of Time (hrs_36664558) | 5yo G | 132lb | OR 49 | draw 10 | jockey Billy Loughnane | trainer Tony Carroll (14d 5/59) | headgear p | last run 29 days | form 985609 | MARKET 20.9% | 09:00 median 4.33 | Matchbook 4.50
    comment: The risk is obvious: he is winless in his last six, finishing ninth last time out.
    DATA: model 8.1% | style Prominent (led 38% of runs) | runs in data 13 | last 3: 24 Oct Southwell (AW) Flat 6f Standard 6/11 fig 49; 31 Oct Southwell (AW) Flat 8f Standard 10/12 fig 38; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 9/13 fig 42
    DATA for: Best recent form figure 49, 4 lb above field average
    DATA against: Poor recent finishing positions
- Cuban Fiesta (hrs_35554673) | 5yo G | 132lb | OR 49 | draw 1 | jockey Laura Pearson | trainer Gihan Arnolda (14d 0/3) | headgear t | last run 46 days | form 271364 | MARKET 13.8% | 09:00 median 6.50 | Matchbook 6.80
    comment: Cuban Fiesta has mixed form but a fourth last time out, a third three starts back and a winner four starts back show he can hit the target, and he has run over today's trip and going.
    DATA: model 13.8% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 21 Sep Wolverhampton Flat 7.2f Standard 3/10; 13 Oct Wolverhampton Flat 7.2f Standard 6/9; 3 Nov Wolverhampton (AW) Flat 7f Standard 4/10 fig 47
    DATA for: Has won at this trip or further
- Saeculamation (hrs_52831023) | 3yo G | 129lb | OR 45 | draw 5 | jockey Tyler Heard | trainer John Mackie (14d 2/9) | headgear p | last run 11 days | form 832554 | MARKET 8.8% | 09:00 median 10.00 | Matchbook 11.00
    comment: Winless in his last six, Saeculamation was fourth last time out, 11 days ago, and has been beaten in the main since a second four starts back, so he is hard to fancy.
    DATA: model 9.4% | style Held up (led 4% of runs) | runs in data 14 | last 3: 29 Sep Wolverhampton Flat 6.1f Standard 5/11; 26 Nov Chelmsford (AW) Flat 6f Standard 5/12 fig 50; 8 Dec Southwell (AW) Flat 6f Standard 4/13 fig 43
    DATA for: Best recent form figure 50, 5 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Trainer 22% wins (2/9), last 14 days
- Candy Warhol (hrs_25745853) | 7yo G | 130lb | OR 47 | draw 9 | jockey Christian Howarth(3) | trainer Scott Dixon (14d 5/21) | headgear tp | last run 4 days | form 600756 | MARKET 8.8% | 09:00 median 10.00 | Matchbook 10.50
    comment: Candy Warhol is yet to win in his last six, though a sixth last time out and a fifth two starts back show he's competitive at this level, and he has run over today's trip and going. Back in just four days and carrying 130 lb from stall nine, he's a mid-division type.
    DATA: model 9.6% | style Midfield (led 4% of runs) | runs in data 21 | last 3: 26 Nov Chelmsford (AW) Flat 6f Standard 7/11 fig 40; 8 Dec Wolverhampton (AW) Flat 6f Standard 5/9 fig 40; 15 Dec Wolverhampton (AW) Flat 7f Standard 6/11 fig 47
    DATA for: Trainer 24% wins (5/21), last 14 days
- Penny's Spirit (hrs_47313784) | 5yo M | 135lb | OR 52 | draw 2 | jockey Poppy Scott(7) | trainer Gary Brown (14d 0/3) | headgear - | last run 29 days | form 5930-5 | MARKET 7.9% | 09:00 median 11.00 | Matchbook 12.50
    DATA: model 19.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Nov Wolverhampton (AW) Flat 6f Standard 5/13 fig 51
    DATA for: Best recent form figure 51, 6 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Seapearl (hrs_57286824) | 3yo F | 133lb | OR 50 | draw 4 | jockey Luke Morris | trainer Oliver Cole (14d 1/2) | headgear t (1st time) | last run 52 days | form 69699 | MARKET 3.7% | 09:00 median 17.00 | Matchbook 36.00
    comment: Seapearl is hard to fancy, having finished ninth last time out, and a ninth two starts back, with no better than a sixth in her last five and a 52-day absence to overcome.
    DATA: model 7.8% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 7 Feb Lingfield Flat 7f Standard 6/9; 7 Apr Southwell Flat 7.1f Standard 9/9; 28 Oct Kempton (AW) Flat 8f Standard / Slow 9/10 fig 26
    DATA for: First-time headgear
    DATA against: Best recent form figure 26, 19 lb below field average; Recent figures 24 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Vaunted (hrs_23567614) | 7yo M | 130lb | OR 47 | draw 3 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/6) | headgear - | last run 416 days | form 35856- | MARKET 3.5% | 09:00 median 13.00 | Matchbook 80.00
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 416-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Alice's Influence (hrs_55030108) | 3yo F | 130lb | OR 47 | draw 6 | jockey Alexandra McDonnell(7) | trainer David Evans (14d 1/11) | headgear v | last run 46 days | form 345478 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 36.00
    comment: Alice's Influence is winless in her last six, with an eighth last time out and a seventh before that, though she has run over today's trip and on this going and was third six starts back.
    DATA: model 5.8% | style Midfield (led 29% of runs) | runs in data 11 | last 3: 28 Aug Ffos Las Flat 8f Good To Soft 4/8; 9 Oct Kempton Flat 8f Standard To Slow 7/13; 3 Nov Wolverhampton (AW) Flat 7f Standard 8/11 fig 37
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 37, 8 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights)
- Audere (hrs_53148634) | 3yo F | 129lb | OR 42 | draw 8 | jockey William Carver | trainer Dean Ivory (14d 0/2) | headgear - | last run 88 days | form 86-460 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 90.00
    comment: Audere is hard to fancy, winless in her last five with an unplaced run last time out, a sixth two starts back and an 88-day break to overcome.
    DATA: model 3.2% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 30 Jul Nottingham Flat 6.1f Good To Firm 4/7; 27 Aug Lingfield Flat 7f Standard 6/11; 22 Sep Southwell Flat 6.1f Standard 11/12
    DATA against: Official rating 42, 6 lb below field average; Last-run finishing speed -2.6% vs that field (faded)
