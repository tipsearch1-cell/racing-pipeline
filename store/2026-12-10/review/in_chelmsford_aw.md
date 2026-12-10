# Card review packet: Chelmsford (AW), 2026-12-10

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
{"meeting": "chelmsford_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 4:30 Chelmsford (AW) | race_id rac_32307086838 | Midnite A Next Generation Betting App Amateur Jockeys' Handicap Stakes
Flat | Class 5 | 1m6f0y | going Standard | AW | 6 runners | rating band 0-75 | age 3yo+
DATA pace: Lone leader - Golden Garden is the only habitual front-runner and may be allowed an easy lead.
- Raider (hrs_17392137336) | 3yo F | 152lb | OR 63 | draw 6 | jockey Mr Jack Loughnane(5) | trainer George Boughey (14d 2/24) | headgear p (1st time) | last run 7 days | form 5883 | MARKET 25.4% | 09:00 median 3.50 | Matchbook 3.85 | CHECK (skip line 3.32)
    comment: Raider showed a bit last time with a third, but she was beaten in eighth twice and a fifth before that, and she is yet to win in her last four starts.
    DATA: model 24.5% | style Held up (led 4% of runs) | runs in data 4 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 8/10 fig 46; 19 Nov Lingfield (AW) Flat 8f Standard 8/9 fig 35; 3 Dec Chelmsford (AW) Flat 10f Standard 3/6 fig 64
    DATA for: Best recent form figure 64, 4 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly); First-time headgear
- Ocean Heights (hrs_24311434) | 9yo G | 149lb | OR 56 | draw 2 | jockey Mr Jack Pipe(7) | trainer David Pipe (14d 1/19) | headgear tp | last run 13 days | form -77447 | MARKET 22.2% | 09:00 median 4.00 | Matchbook 4.40
    comment: Fit after 13 days off, Ocean Heights has run over today's trip and on this going, and his pair of fourths two and three starts back are the best of his recent efforts.
    DATA: model 18.2% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 19 Oct Bath Flat 17f Good To Soft 4/11 fig 53; 10 Nov Huntingdon Hurdle 20.5f Good 2/5 fig 92; 27 Nov Southwell (AW) Flat 12f Standard 7/13 fig 55
    DATA against: Best recent form figure 55, 5 lb below field average; Aged 9, older than most of this field
- Golden Garden (hrs_46233852) | 4yo G | 156lb | OR 63 | draw 5 | jockey Miss Jacintha Hynes(7) | trainer Warren Greatrex (14d 3/15) | headgear tp | last run 58 days | form 4-4674 | MARKET 18.6% | 09:00 median 4.50 | Matchbook 5.50
    comment: The main risk is that he's winless in his last five and returns after 58 days off.
    DATA: model 11.6% | style Leader (led 38% of runs) | runs in data 7 | last 3: 5 Aug Kempton Flat 16f Standard To Slow 4/8; 20 Sep Plumpton Hurdle 20.5f Good 5/6; 13 Oct Southwell Hurdle 20.4f Good PU/11
    DATA for: Trainer 20% wins (3/15), last 14 days; Pace: may get an uncontested lead
    DATA against: Carries 6 lb more than average
- Flamingo Rose (hrs_22634024) | 9yo M | 150lb | OR 57 | draw 4 | jockey Mr Morgan Tidman(7) | trainer Michael Wigham (14d 0/6) | headgear tp (1st time) | last run 13 days | form 8-5386 | MARKET 16.0% | 09:00 median 5.50 | Matchbook 6.00
    comment: Flamingo Rose has run over today's trip and on this going, and she's back quickly after just 13 days, with a third three starts back the best of her recent efforts.
    DATA: model 19.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 19 Oct Bath Flat 17f Good To Soft 3/11 fig 60; 28 Oct Nottingham Flat 10f Soft 8/15 fig 52; 27 Nov Southwell (AW) Flat 12f Standard 6/13 fig 57
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); First-time headgear
    DATA against: Aged 9, older than most of this field
- Glitter Code (hrs_41813933) | 4yo G | 150lb | OR 57 | draw 3 | jockey Miss Nell Biker(5) | trainer William Knight (14d 0/2) | headgear p | last run 17 days | form 761404 | MARKET 11.9% | 09:00 median 7.50 | Matchbook 8.20
    comment: The risk is the 150 lb he carries, with an official mark of 57 giving him little leeway.
    DATA: model 18.9% | style Held up (led 8% of runs) | runs in data 8 | last 3: 17 Sep Southwell Flat 11.1f Standard 4/9; 26 Oct Leicester Flat 12f Soft 13/13; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 4/12 fig 60
- Nelson Gate (hrs_45474793) | 4yo G | 146lb | OR 53 | draw 1 | jockey Miss Isobel Piercy(7) | trainer Jamie Moore & Josh Moore (14d 7/31) | headgear p | last run 24 days | form 276-50 | MARKET 5.9% | 09:00 median 16.50 | Matchbook 16.00
    comment: Nelson Gate is winless in his last five and has finished unplaced, fifth, sixth and seventh in his last four, so it's hard to fancy him, with only a second five starts back to lean on.
    DATA: model 7.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 29 Jun Kempton Flat 16f Standard To Slow 5/7; 26 Oct Leicester Flat 12f Soft 10/13; 16 Nov Plumpton Hurdle 20.5f Good To Soft 9/12
    DATA for: Trainer 23% wins (7/31), last 14 days
    DATA against: Official rating 53, 5 lb below field average; Last-run finishing speed -8.9% vs that field (faded)

## 5:00 Chelmsford (AW) | race_id rac_32307088775 | All-Weather Championship Is Back Nursery Handicap Stakes
Flat | Class 6 | 0m6f0y | going Standard | AW | 12 runners | rating band 0-65 | age 2yo
DATA pace: Strong pace - 3 habitual front-runners (Black Cuillin, Pride's Queen, Steamy Wonder). A contested lead should set things up for horses coming from behind.
- Seathegulls (hrs_60819514) | 2yo G | 134lb | OR 64 | draw 3 | jockey Billy Loughnane | trainer Jamie Moore & Josh Moore (14d 7/31) | headgear tp | last run 16 days | form 745063 | MARKET 23.8% | 09:00 median 3.50 | Matchbook 3.85 | CHECK (skip line 3.32)
    comment: Seathegulls steps up in confidence after a third last time out just 16 days ago, and he has run over today's trip and going before.
    DATA: model 17.0% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 18 Jul Newbury Flat 5.2f Good To Firm 10/24; 1 Aug Lingfield Flat 6f Good To Firm 6/7; 24 Nov Lingfield (AW) Flat 6f Standard 3/11 fig 65
    DATA for: Best recent form figure 65, 12 lb above field average; Official rating 64, 11 lb above field average; Trainer 23% wins (7/31), last 14 days
    DATA against: Carries 9 lb more than average
- Black Cuillin (hrs_63811454) | 2yo F | 129lb | OR 53 | draw 8 | jockey Harry Vigors(5) | trainer Rebecca Menzies (14d 2/29) | headgear - | last run 10 days | form 44481 | MARKET 21.8% | 09:00 median 3.75 | Matchbook 4.20
    DATA: model 12.5% | style Leader (led 43% of runs) | runs in data 5 | last 3: 7 Jul Pontefract Flat 6f Good 4/8; 8 Aug Ayr Flat 6f Good 8/9; 30 Nov Wolverhampton (AW) Flat 5f Standard 1/10 fig 72
    DATA for: Best recent form figure 72, 19 lb above field average; Recent figures 19 lb above its current mark (looks well handicapped)
    DATA against: Pace: likely to be taken on for the lead
- Lilywhite Hart (hrs_65938600) | 2yo F | 135lb | OR 65 | draw 7 | jockey John Egan | trainer Dean Ivory (14d 0/2) | headgear p | last run 16 days | form 563632 | MARKET 15.7% | 09:00 median 5.00 | Matchbook 6.20
    comment: Lilywhite Hart is in good heart after a second last time out and a third two starts back, fresh enough off 16 days, and she has run over today's trip and going before.
    DATA: model 21.5% | style Midfield (led 8% of runs) | runs in data 8 | last 3: 9 Oct Kempton Flat 6f Standard To Slow 6/8; 29 Oct Southwell (AW) Flat 7f Standard 3/13 fig 64; 24 Nov Lingfield (AW) Flat 6f Standard 2/11 fig 70
    DATA for: Best recent form figure 70, 17 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 65, 12 lb above field average; Good recent finishing positions
    DATA against: Carries 10 lb more than average
- Hemustbeanangel (hrs_66198888) | 2yo G | 130lb | OR 60 | draw 4 | jockey Joe Leavy | trainer Roger Teal (14d 2/11) | headgear - | last run 16 days | form 933667 | MARKET 9.9% | 09:00 median 8.00 | Matchbook 9.80
    comment: Hemustbeanangel is yet to win in his last six, with a seventh last time out, a sixth two starts back and a third four starts back, though he's fresh enough after 16 days and has run over today's trip and going.
    DATA: model 8.3% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 8 Sep Leicester Flat 7f Good To Soft 6/10; 29 Sep Bath Flat 5.7f Good To Firm 6/11; 24 Nov Lingfield (AW) Flat 6f Standard 7/11 fig 56
    DATA for: Official rating 60, 7 lb above field average
    DATA against: Poor recent finishing positions; Carries 5 lb more than average
- Pride's Queen (hrs_64968029) | 2yo F | 126lb | OR 56 | draw 11 | jockey Hector Crouch | trainer Marco Botti (14d 6/13) | headgear p (1st time) | last run 9 days | form 053252 | MARKET 8.7% | 09:00 median 9.00 | Matchbook 11.50
    comment: Second last time out and only nine days ago, Pride's Queen is in good heart, and she has run over today's trip and on this going before.
    DATA: model 14.4% | style Leader (led 29% of runs) | runs in data 7 | last 3: 5 Nov Southwell (AW) Flat 6f Standard 2/13 fig 64; 24 Nov Lingfield (AW) Flat 6f Standard 5/11 fig 53; 1 Dec Wolverhampton (AW) Flat 6f Standard 2/10 fig 56
    DATA for: Best recent form figure 64, 11 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Trainer 46% wins (6/13), last 14 days; Good recent finishing positions; First-time headgear
    DATA against: Pace: likely to be taken on for the lead
- Get On That Baby (hrs_17391532396) | 2yo F | 126lb | OR 56 | draw 5 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/10) | headgear - | last run 35 days | form 445 | MARKET 7.1% | 09:00 median 10.50 | Matchbook 14.50
    comment: Fifth last time out, after a fourth two starts back and another fourth three starts back, she is consistent without a win, and she has run over today's trip and going before.
    DATA: model 12.0% | style Held up (led 8% of runs) | runs in data 3 | last 3: 30 Aug Beverley Flat 5f Heavy 4/13; 22 Sep Beverley Flat 5f Good 4/13; 5 Nov Southwell (AW) Flat 6f Standard 5/13 fig 61
    DATA for: Best recent form figure 61, 8 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Trainer 20% wins (2/10), last 14 days; Pace: a contested lead should suit its hold-up style
- Dancingonthestars (hrs_60819346) | 2yo G | 115lb | OR 39 | draw 13 | jockey Connor Planas | trainer Dylan Cunha (14d 3/15) | headgear - | last run 16 days | form 9075 | MARKET 3.4% | 09:00 median 23.00 | Matchbook 30.00
    comment: Winless in his last four, Dancingonthestars was fifth last time out after a seventh two starts back, and he has run over today's trip and going before.
    DATA: model 1.2% | style Held up (led 5% of runs) | runs in data 4 | last 3: 25 Sep Newmarket Flat 7f Good 14/14; 11 Oct Goodwood Flat 6f Good To Soft 7/8; 24 Nov Lingfield (AW) Flat 5f Standard 5/10 fig 30
    DATA for: Trainer 20% wins (3/15), last 14 days; Carries 10 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 30, 23 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 39, 14 lb below field average
- Sovereign Dawn (hrs_65225293) | 2yo G | 126lb | OR 56 | draw 9 | jockey Charles Bishop | trainer Adam Kirby (14d 2/15) | headgear - | last run 103 days | form 0378 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 34.00
    comment: Sovereign Dawn was eighth last time out and seventh the run before, though a third three starts back shows he can reach the frame, and he has run over today's trip.
    DATA: model 2.6% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 2 Jul Yarmouth Flat 6f Good To Firm 3/4; 2 Aug Yarmouth Flat 7f Good To Firm 7/9; 29 Aug Windsor Flat 6.1f Soft 8/11
    DATA against: Returns from a 103-day break
- Adelaides Turn (hrs_17391091207) | 2yo F | 124lb | OR 54 | draw 1 | jockey Marco Ghiani | trainer Robert Cowell (14d 0/8) | headgear - | last run 35 days | form 7460 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 48.00
    comment: Winless in her last four, Adelaides Turn was unplaced last time out and a sixth two starts back, though she has run over today's trip and going before after 35 days off.
    DATA: model 4.9% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 13 Sep Bath Flat 5f Good To Soft 4/7; 13 Oct Leicester Flat 6f Good To Soft 6/12; 5 Nov Southwell (AW) Flat 6f Standard 13/13 fig 24
    DATA against: Best recent form figure 24, 29 lb below field average; Recent figures 30 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days
- Steamy Wonder (hrs_64555547) | 2yo F | 121lb | OR 51 | draw 10 | jockey Luke Morris | trainer Dylan Cunha (14d 3/15) | headgear - | last run 93 days | form 7378 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 100.00
    comment: Steamy Wonder is winless in her last four, beaten into eighth last time out after a seventh two starts back, and she returns from 93 days off.
    DATA: model 3.1% | style Leader (led 54% of runs) | runs in data 4 | last 3: 4 Aug Lingfield Flat 7f Standard 3/10; 17 Aug Wolverhampton Flat 7.2f Standard 7/8; 8 Sep Catterick Flat 6f Good To Soft 8/8
    DATA for: Trainer 20% wins (3/15), last 14 days
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Returns from a 93-day break; Pace: likely to be taken on for the lead
- Lucky Larry (hrs_65380539) | 2yo G | 115lb | OR 35 | draw 6 | jockey Kieran O'Neill | trainer Dylan Cunha (14d 3/15) | headgear - | last run 16 days | form 09008 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 110.00
    DATA: model 0.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 13 Aug Lingfield Flat 7f Standard 11/11; 7 Nov Southwell (AW) Flat 6f Standard 11/13 fig 31; 24 Nov Lingfield (AW) Flat 5f Standard 8/10 fig 25
    DATA for: Trainer 20% wins (3/15), last 14 days; Carries 10 lb less than average
    DATA against: Best recent form figure 31, 22 lb below field average; Official rating 35, 18 lb below field average; Poor recent finishing positions
- Independent Roze (hrs_65678298) | 2yo F | 119lb | OR 49 | draw 12 | jockey Pierre-Louis Jamin | trainer Lisa Williamson (14d 0/2) | headgear - | last run 82 days | form 5595 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 200.00
    comment: Independent Roze is winless in her last four, finishing fifth last time out, then a ninth, and two more fifths, and she returns after 82 days off.
    DATA: model 1.6% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 2 Aug Chester Flat 6.1f Good 5/5; 9 Aug Chepstow Flat 6.1f Good To Firm 9/9; 19 Sep Chester Flat 6.1f Heavy 5/8
    DATA for: Carries 6 lb less than average

## 5:30 Chelmsford (AW) | race_id rac_32307090712 | Chelmsford Now Included In ARC £1M Bonus Classified Claiming Stakes
Flat | Class 6 | 0m7f0y | going Standard | AW | 4 runners | rating band 0-60 | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Alfey Moon (hrs_64877274) | 2yo G | 125lb | OR 60 | draw 1 | jockey Billy Loughnane | trainer David Evans (14d 1/18) | headgear h (1st time) | last run 20 days | form 04478 | MARKET 51.4% | 09:00 median 1.73 | Matchbook 1.88
    comment: Alfey Moon is winless in his last five and was eighth last time, but he has twice finished fourth in recent starts, has run over today's trip and going, and returns fresh after 20 days.
    DATA: model 49.8% | style Held up (led 5% of runs) | runs in data 5 | last 3: 13 Jun Leicester Flat 7f Good 4/9; 6 Oct Leicester Flat 6f Good To Firm 7/13; 20 Nov Wolverhampton (AW) Flat 7f Standard 8/11 fig 54
    DATA for: Best recent form figure 54, 5 lb above field average; First-time headgear
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- One Nine Seven (hrs_17394119036) | 2yo F | 133lb | OR 57 | draw 2 | jockey Rowan Scott | trainer Lemos De Souza (14d 0/6) | headgear - | last run 21 days | form 974 | MARKET 20.2% | 09:00 median 4.50 | Matchbook 4.70
    comment: One Nine Seven showed a bit more when fourth last time out, 21 days ago, and she has run over today's trip and going before, while her 133 lb burden is no small ask. The main risk is that she is yet to score in her last three starts, with a seventh and a ninth before that.
    DATA: model 13.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Oct Newmarket Flat 8f Soft 9/9 fig 14; 5 Nov Chelmsford (AW) Flat 7.5f Standard 7/12 fig 38; 19 Nov Lingfield (AW) Flat 7f Standard 4/8 fig 39
    DATA against: Best recent form figure 39, 10 lb below field average
- Hoosier (hrs_64167950) | 2yo F | 129lb | OR 57 | draw 3 | jockey Luke Morris | trainer Marco Botti (14d 6/13) | headgear - | last run 15 days | form 544600 | MARKET 14.8% | 09:00 median 6.00 | Matchbook 6.80
    comment: The risk is clear: she was unplaced in her last two starts and carries 129 lb.
    DATA: model 29.2% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 19 Oct Wolverhampton (AW) Flat 7f Standard 6/10 fig 59; 29 Oct Southwell (AW) Flat 7f Standard 13/13 fig 34; 25 Nov Kempton (AW) Flat 8f Standard / Slow 11/14 fig 48
    DATA for: Best recent form figure 59, 10 lb above field average; Trainer 46% wins (6/13), last 14 days
    DATA against: Poor recent finishing positions
- Turbo Shandy (hrs_65642437) | 2yo F | 129lb | OR 50 | draw 4 | jockey Marco Ghiani | trainer Ivan Furtado (14d 2/12) | headgear - | last run 21 days | form 9470 | MARKET 13.6% | 09:00 median 6.50 | Matchbook 7.60
    comment: Turbo Shandy has run over today's trip and going and is fresh enough after 21 days off, with a fourth three starts back showing her best recent form.
    DATA: model 7.8% | style Held up (led 4% of runs) | runs in data 4 | last 3: 22 Jun Musselburgh Flat 7.1f Good 4/5; 6 Jul Ripon Flat 6f Good 7/11; 19 Nov Newcastle (AW) Flat 6f Standard 10/12 fig 45
    DATA against: Best recent form figure 45, 4 lb below field average; Official rating 50, 6 lb below field average; Pace: steady gallop likely, hard to come from off the pace

## 6:00 Chelmsford (AW) | race_id rac_32307092649 | ARC All Weather Bonus Is Back Irish EBF Future Stayers' Novice Stakes (Sire And Dam Restricted Race) (GBB Race)
Flat | Class 3 | 0m7f0y | going Standard | AW | 6 runners | rating band - | age 2yo
DATA pace: Lone leader - Vallejo is the only habitual front-runner and may be allowed an easy lead.
- Vallejo (hrs_17394182659) | 2yo C | 136lb | OR - | draw 1 | jockey Callum Hutchinson | trainer Andrew Balding (14d 6/36) | headgear - | last run 19 days | form 91 | MARKET 51.4% | 09:00 median 1.73 | Matchbook 1.85
    DATA: model 13.7% | style Leader (led 57% of runs) | runs in data 2 | last 3: 23 Oct Doncaster Flat 8f Heavy 9/10 fig 45; 21 Nov Lingfield (AW) Flat 7f Standard 1/12 fig 66
    DATA for: Best recent form figure 66, 18 lb above field average; Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Yellow Mission (hrs_60819409) | 2yo C | 130lb | OR 66 | draw 3 | jockey Billy Loughnane | trainer Richard Hughes (14d 2/9) | headgear - | last run 16 days | form 554 | MARKET 19.1% | 09:00 median 4.50 | Matchbook 5.20
    DATA: model 39.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 21 Jul Salisbury Flat 6f Good To Firm 5/5; 3 Nov Wolverhampton (AW) Flat 7f Standard 5/11 fig 40; 24 Nov Lingfield (AW) Flat 6f Standard 4/10 fig 46
    DATA for: Trainer 22% wins (2/9), last 14 days
- Speed Basilica (hrs_63840014) | 2yo C | 130lb | OR - | draw 2 | jockey Jack Callan | trainer Charlie Johnston (14d 3/12) | headgear - | last run - days | form - | MARKET 15.4% | 09:00 median 5.50 | Matchbook 6.40
    DATA: model 10.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (3/12), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Idealise (hrs_17394173272) | 2yo C | 130lb | OR - | draw 4 | jockey Jason Watson | trainer Andrew Balding (14d 6/36) | headgear p (1st time) | last run 21 days | form 64 | MARKET 10.4% | 09:00 median 9.00 | Matchbook 9.00
    DATA: model 22.6% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 26 Oct Kempton (AW) Flat 7f Standard / Slow 6/10 fig 45; 19 Nov Newcastle (AW) Flat 7f Standard 4/7 fig 45
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Storm Bolt (hrs_17396646225) | 2yo C | 130lb | OR - | draw 6 | jockey William Carver | trainer Jamie Osborne (14d 0/8) | headgear t (1st time) | last run - days | form - | MARKET 2.5% | 09:00 median 34.00 | Matchbook 50.00
    DATA: model 10.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Divine Concerto (hrs_65414531) | 2yo F | 125lb | OR 43 | draw 5 | jockey Connor Planas | trainer Dylan Cunha (14d 3/15) | headgear - | last run 42 days | form 9884 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 190.00
    DATA: model 3.8% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 5 Aug Yarmouth Flat 6f Good To Firm 8/10; 16 Sep Beverley Flat 7.3f Good 8/8; 29 Oct Bath Flat 8f Soft 4/7 fig 36
    DATA for: Trainer 20% wins (3/15), last 14 days
    DATA against: Best recent form figure 36, 12 lb below field average

## 6:30 Chelmsford (AW) | race_id rac_32307094586 | ARC £1M Bonus Restricted Novice Stakes (For Horses In Bands C And D) (GBB/GBBPlus Race)
Flat | Class 4 | 1m2f0y | going Standard | AW | 11 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 5 of 11 runners.
- Queens Bandit (hrs_64555659) | 2yo F | 125lb | OR 68 | draw 1 | jockey Billy Loughnane | trainer Charlie Clover (14d 0/4) | headgear b (1st time) | last run 35 days | form 3262 | MARKET 25.7% | 09:00 median 3.00 | Matchbook 3.75 | CHECK (skip line 2.85)
    DATA: model 26.9% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 6 Oct Brighton Flat 8f Good To Firm 2/9; 17 Oct Catterick Flat 7f Good 6/7 fig 21; 5 Nov Chelmsford (AW) Flat 10f Standard 2/9 fig 70
    DATA for: Best recent form figure 70, 24 lb above field average; Good recent finishing positions; First-time headgear
- Dubaian Knight (hrs_17396727579) | 2yo C | 133lb | OR - | draw 9 | jockey Daniel Muscutt | trainer Owen Burrows (14d 0/11) | headgear - | last run - days | form - | MARKET 14.8% | 09:00 median 5.60 | Matchbook 6.40
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Pride's King (hrs_17396729665) | 2yo G | 133lb | OR - | draw 6 | jockey Marco Ghiani | trainer Marco Botti (14d 6/13) | headgear p (1st time) | last run - days | form - | MARKET 14.5% | 09:00 median 5.50 | Matchbook 6.60
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 46% wins (6/13), last 14 days; First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- The Joy of Sax (hrs_17396730708) | 2yo C | 130lb | OR - | draw 2 | jockey Rowan Scott | trainer Charlie Johnston (14d 3/12) | headgear - | last run - days | form - | MARKET 12.3% | 09:00 median 6.50 | Matchbook 7.40
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (3/12), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Perfect Pairs (hrs_17395557333) | 2yo C | 130lb | OR - | draw 11 | jockey Callum Hutchinson | trainer Andrew Balding (14d 6/36) | headgear - | last run 10 days | form 4 | MARKET 11.2% | 09:00 median 7.00 | Matchbook 8.60
    DATA: model 13.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 4/7 fig 35
    DATA against: Best recent form figure 35, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Civilon (hrs_17394623848) | 2yo C | 133lb | OR - | draw 4 | jockey Hector Crouch | trainer Hughie Morrison (14d 1/8) | headgear - | last run 22 days | form 30 | MARKET 10.6% | 09:00 median 7.50 | Matchbook 9.00
    DATA: model 6.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 29 Oct Bath Flat 8f Soft 3/12 fig 62; 18 Nov Kempton (AW) Flat 8f Standard / Slow 14/14 fig 36
    DATA for: Best recent form figure 62, 16 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Mac's Pride (hrs_17396728622) | 2yo G | 133lb | OR - | draw 10 | jockey Finley Marsh | trainer Richard Hughes (14d 2/9) | headgear - | last run - days | form - | MARKET 6.2% | 09:00 median 13.00 | Matchbook 16.50
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- What A Go I've Had (hrs_17393327399) | 2yo G | 130lb | OR - | draw 3 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 6/23) | headgear - | last run 44 days | form 60 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 65.00
    DATA: model 7.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 8 Oct Bath Flat 8f Good 6/13; 27 Oct Wolverhampton (AW) Flat 8.5f Standard 10/12 fig 31
    DATA for: Trainer 26% wins (6/23), last 14 days
    DATA against: Best recent form figure 31, 15 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Ice River (hrs_17396317680) | 2yo G | 130lb | OR - | draw 7 | jockey George Wood | trainer James Horton (14d 0/5) | headgear - | last run 9 days | form 5 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 140.00
    DATA: model 11.8% | style Unknown | runs in data 1 | last 3: 1 Dec Kempton (AW) Flat 7f Standard / Slow 5/8 fig 46
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Joseph Banks (hrs_17394503903) | 2yo G | 133lb | OR - | draw 5 | jockey Luke Morris | trainer Ed Dunlop (14d 4/8) | headgear - | last run 9 days | form 05 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 8.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 12/12 fig 19; 1 Dec Kempton (AW) Flat 11f Standard / Slow 5/6 fig 30
    DATA for: Trainer 50% wins (4/8), last 14 days
    DATA against: Best recent form figure 30, 16 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Time To Spare (hrs_17393461946) | 2yo G | 133lb | OR - | draw 8 | jockey Harry Davies | trainer Jonathan Portman (14d 0/6) | headgear - | last run 63 days | form 0 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 1.8% | style Unknown | runs in data 1 | last 3: 8 Oct Bath Flat 8f Good 13/13
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 7:00 Chelmsford (AW) | race_id rac_32307096523 | Make The Move To Midnite Handicap Stakes
Flat | Class 5 | 1m2f0y | going Standard | AW | 11 runners | rating band 0-70 | age 3yo+
DATA pace: Lone leader - Forca Timao is the only habitual front-runner and may be allowed an easy lead.
- Exotic Baby (hrs_56219436) | 3yo G | 133lb | OR 67 | draw 10 | jockey Billy Loughnane | trainer Ian Williams (14d 1/20) | headgear - | last run 20 days | form 709351 | MARKET 23.7% | 09:00 median 3.50 | Matchbook 3.95 | CHECK (skip line 3.32)
    comment: Exotic Baby arrives a winner last time out, and he has run over today's trip and going before, so the 20-day gap looks well judged.
    DATA: model 13.8% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 1 Oct Newcastle Flat 8f Standard 3/10; 29 Oct Southwell (AW) Flat 8f Standard 5/13 fig 60; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 1/12 fig 67
    DATA for: Has won at this trip or further; Good recent finishing positions
- Super Hit (hrs_36529045) | 5yo G | 132lb | OR 64 | draw 2 | jockey Kieran O'Neill | trainer James Owen (14d 6/40) | headgear t | last run 14 days | form 523373 | MARKET 18.3% | 09:00 median 4.50 | Matchbook 5.20
    comment: Super Hit is yet to win in his last six, though he was third last time out, a seventh two starts back, and a third three starts back, and he has run over today's trip and going.
    DATA: model 14.2% | style Midfield (led 4% of runs) | runs in data 19 | last 3: 15 Oct Southwell (AW) Flat 11f Standard 3/7 fig 62; 4 Nov Kempton (AW) Flat 12f Standard / Slow 7/14 fig 61; 26 Nov Chelmsford (AW) Flat 10f Standard 3/10 fig 64
    DATA for: Has won at this trip or further; Good recent finishing positions
- Train In Vain (hrs_17392002789) | 3yo G | 133lb | OR 67 | draw 6 | jockey Marco Ghiani | trainer Marco Botti (14d 6/13) | headgear - | last run 36 days | form 5659 | MARKET 12.8% | 09:00 median 6.00 | Matchbook 7.80
    comment: Train In Vain is winless in his last four, finishing a ninth last time out after a fifth, a sixth and another fifth, so he is hard to fancy.
    DATA: model 2.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 26 Sep Southwell Flat 11.1f Standard 6/13; 19 Oct Southwell (AW) Flat 11f Standard 5/5 fig 58; 4 Nov Nottingham Flat 14f Soft 9/10 fig 45
    DATA for: Trainer 46% wins (6/13), last 14 days
    DATA against: Best recent form figure 58, 6 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Last-run finishing speed -3.9% vs that field (faded)
- American State (hrs_50339779) | 4yo G | 135lb | OR 67 | draw 3 | jockey Jack Callan | trainer Ivan Furtado (14d 2/12) | headgear - | last run 61 days | form 642445 | MARKET 11.0% | 09:00 median 7.50 | Matchbook 8.60
    comment: American State is consistent, with a second four starts back and three fourths in his last six, and he has run over today's trip and going before.
    DATA: model 13.2% | style Prominent (led 23% of runs) | runs in data 11 | last 3: 3 Sep Southwell Flat 8.1f Standard 4/9; 21 Sep Wolverhampton Flat 8.6f Standard 4/10; 10 Oct Southwell Flat 12.1f Standard 5/11
- R P McMurphy (hrs_52329578) | 4yo G | 138lb | OR 70 | draw 4 | jockey Jason Watson | trainer Michael Appleby (14d 6/23) | headgear p | last run 24 days | form 412810 | MARKET 8.5% | 09:00 median 10.00 | Matchbook 11.00
    comment: Two wins in his last six starts, including a winner two starts back, but he was unplaced last time out, and he has run over today's trip and going before.
    DATA: model 15.5% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 10 Oct Southwell Flat 8.1f Standard 8/12; 23 Oct Wolverhampton (AW) Flat 9.5f Standard 1/10 fig 69; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 12/12 fig 56
    DATA for: Best recent form figure 69, 5 lb above field average; Official rating 70, 5 lb above field average; Trainer 26% wins (6/23), last 14 days; Has won at this trip or further
    DATA against: Last-run finishing speed -2.2% vs that field (faded); Carries 6 lb more than average
- Solanna (hrs_25412338) | 7yo G | 138lb | OR 70 | draw 1 | jockey Luke Morris | trainer John Butler (14d 1/15) | headgear - | last run 41 days | form 216532 | MARKET 8.3% | 09:00 median 9.75 | Matchbook 11.50
    comment: Solanna arrives in solid form, a second last time out and a third two starts back, with a win five starts back in the book, and he has run over today's trip and on this going before.
    DATA: model 14.7% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 30 Aug Yarmouth Flat 10.1f Good To Soft 5/8; 25 Sep Haydock Flat 10.2f Soft 3/7; 30 Oct Newmarket Flat 9f Good To Soft 2/14 fig 76
    DATA for: Best recent form figure 76, 12 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 70, 5 lb above field average; Last-run finishing speed +3.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Aged 7, older than most of this field
- Now U Have It (hrs_46265422) | 4yo F | 124lb | OR 56 | draw 7 | jockey Cieren Fallon | trainer Jack Jones (14d 2/4) | headgear - | last run 46 days | form 80/6- | MARKET 6.1% | 09:00 median 13.00 | Matchbook 16.00
    comment: Winless in her last three, Now U Have It was sixth last time out after an unplaced run and an eighth, and she returns after 46 days off, so she is hard to fancy.
    DATA: model 5.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 56, 9 lb below field average; Lightly raced: 0 runs in our data, so the model has little to go on
- Hexagonal (hrs_56961548) | 5yo G | 130lb | OR 62 | draw 5 | jockey Finley Marsh | trainer Jim & Suzi Best (14d 1/7) | headgear - | last run 43 days | form 071979 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 23.00
    comment: The risk is plain, though: he's finished ninth, seventh and ninth in his last three outings and returns after 43 days off.
    DATA: model 3.3% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 4 Sep Down Royal Flat 10.7f Good 9/14; 14 Oct Kempton (AW) Flat 8f Standard / Slow 7/9 fig 60; 28 Oct Kempton (AW) Flat 7f Standard / Slow 9/13 fig 55
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Show Biz Kid (hrs_34472991) | 5yo G | 136lb | OR 68 | draw 11 | jockey Dylan Hogan | trainer Julia & Shelley Birkett (14d 0/1) | headgear b | last run 38 days | form 153536 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    comment: Show Biz Kid has been consistent without winning lately, with a third two starts back and another third four starts back, though he was sixth last time out 38 days ago. He has run over today's trip and going, but 136 lb from draw 11 and a win six starts back leave him with plenty to prove.
    DATA: model 9.2% | style Held up (led 8% of runs) | runs in data 8 | last 3: 30 Jul Epsom Downs Flat 10.1f Good To Firm 5/6; 28 Aug Goodwood Flat 9.1f Good To Firm 3/7; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 6/9 fig 64
    DATA for: Has won at this trip or further
- Forca Timao (hrs_29918063) | 6yo G | 126lb | OR 58 | draw 8 | jockey Kieren Fox | trainer Mark Pattinson (14d 0/1) | headgear h | last run 64 days | form 445388 | MARKET 2.7% | 09:00 median 34.00 | Matchbook 36.00
    comment: Forca Timao has been winless in his last six, with back-to-back eighth-place finishes most recently, though a third three starts back shows he has a bit of ability.
    DATA: model 5.9% | style Leader (led 29% of runs) | runs in data 8 | last 3: 17 Aug Lingfield Flat 10f Standard 3/8; 8 Sep Leicester Flat 10f Good To Soft 8/9; 7 Oct Kempton Flat 8f Standard To Slow 8/13
    DATA for: Carries 6 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 58, 7 lb below field average
- La Mariposa (hrs_59246852) | 3yo F | 128lb | OR 62 | draw 9 | jockey George Wood | trainer P. Charalambous & J. Clutterbuck (14d 0/2) | headgear p | last run 8 days | form 582470 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 240.00
    comment: On the plus side, she has run on today's going, was a second four starts back, and is only eight days off her last run.
    DATA: model 2.8% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 31 Jul Newmarket Flat 10f Good To Firm 4/4; 22 Aug Newmarket Flat 8f Good 7/7; 2 Dec Southwell (AW) Flat 8f Standard 10/12 fig 51
    DATA against: Best recent form figure 51, 13 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)

## 7:30 Chelmsford (AW) | race_id rac_32307098460 | AWC Finals Day At Newcastle 26th March Novice Stakes (GBB Race)
Flat | Class 4 | 0m7f162y | going Standard | AW | 9 runners | rating band - | age 3yo+
DATA pace: Lone leader - Lean d'Aislingean is the only habitual front-runner and may be allowed an easy lead.
- All You Can Be (hrs_60752727) | 3yo G | 133lb | OR 76 | draw 8 | jockey Hector Crouch | trainer Charles Hills (14d 1/5) | headgear - | last run 41 days | form 634 | MARKET 34.3% | 09:00 median 2.38 | Matchbook 2.80
    DATA: model 20.9% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 17 Jan Lingfield Flat 7f Standard 6/7; 3 Oct Southwell Flat 7.1f Standard 3/11; 30 Oct Newcastle (AW) Flat 7f Standard 4/9 fig 67
    DATA for: Best recent form figure 67, 14 lb above field average; Trainer 20% wins (1/5), last 14 days
- Big Money (hrs_59025379) | 3yo G | 133lb | OR 76 | draw 3 | jockey Billy Loughnane | trainer Michael Appleby (14d 6/23) | headgear - | last run 21 days | form 4-222 | MARKET 29.2% | 09:00 median 2.88 | Matchbook 3.25
    DATA: model 39.8% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 3 Oct Southwell Flat 7.1f Standard 2/11; 26 Oct Southwell (AW) Flat 6f Standard 2/10 fig 57; 19 Nov Newcastle (AW) Flat 7f Standard 2/11 fig 65
    DATA for: Best recent form figure 65, 12 lb above field average; Trainer 26% wins (6/23), last 14 days; Good recent finishing positions
- Nada Two (hrs_55947633) | 3yo F | 128lb | OR 77 | draw 7 | jockey Clifford Lee | trainer James Tate (14d 0/7) | headgear - | last run 18 days | form 22-5 | MARKET 18.8% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 14.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Nov Lingfield (AW) Flat 10f Standard 5/10 fig 59
    DATA for: Best recent form figure 59, 6 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lean d'Aislingean (hrs_64488088) | 3yo C | 133lb | OR 75 | draw 1 | jockey Kieren Fox | trainer Charlie Pike (14d 0/9) | headgear - | last run 15 days | form 932002 | MARKET 13.1% | 09:00 median 6.00 | Matchbook 7.80
    DATA: model 5.3% | style Leader (led 57% of runs) | runs in data 6 | last 3: 30 Jul Goodwood Flat 9.9f Good To Firm 13/14; 10 Oct York Flat 10.3f Good To Soft 12/19; 25 Nov Kempton (AW) Flat 7f Standard / Slow 2/7 fig 63
    DATA for: Best recent form figure 63, 10 lb above field average; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Allthemcs (hrs_17395996436) | 3yo G | 133lb | OR - | draw 9 | jockey Dylan Hogan | trainer John Butler (14d 1/15) | headgear - | last run - days | form - | MARKET 1.8% | 09:00 median 41.00 | Matchbook 95.00
    DATA: model 4.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Micro Flame (hrs_17395998522) | 3yo G | 133lb | OR - | draw 4 | jockey Luke Morris | trainer John Butler (14d 1/15) | headgear h (1st time) | last run 12 days | form 8 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 3.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Nov Southwell (AW) Flat 8f Standard 8/8
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Annie Sioux (hrs_7000000042) | 3yo F | 128lb | OR - | draw 6 | jockey Cieren Fallon | trainer Henrietta C Knight (14d 0/9) | headgear - | last run 7 days | form 74 | MARKET 0.9% | 09:00 median 91.00 | Matchbook 250.00
    DATA: model 5.4% | style Unknown | runs in data 2 | last 3: 12 Aug Salisbury Flat 6f Good To Firm 7/7; 3 Dec Southwell (AW) Flat 7f Standard 4/6 fig 47
    DATA against: Best recent form figure 47, 6 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Crack O'Nine (hrs_17394440280) | 3yo G | 133lb | OR - | draw 5 | jockey William Carson | trainer Michael Attwater (14d 0/7) | headgear - | last run 15 days | form 94 | MARKET 0.6% | 09:00 median 126.00 | Matchbook 290.00
    DATA: model 1.5% | style Unknown | runs in data 2 | last 3: 26 Oct Kempton (AW) Flat 7f Standard / Slow 9/9 fig 33; 25 Nov Kempton (AW) Flat 7f Standard / Slow 4/7 fig 45
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Best recent form figure 45, 8 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Quipster (hrs_17395635558) | 3yo G | 133lb | OR - | draw 2 | jockey Kieran O'Neill | trainer Lemos De Souza (14d 0/6) | headgear - | last run 12 days | form 97 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 370.00
    DATA: model 3.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 19 Nov Lingfield (AW) Flat 8f Standard 9/9; 28 Nov Southwell (AW) Flat 8f Standard 7/8 fig 28
    DATA against: Best recent form figure 28, 25 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 8:00 Chelmsford (AW) | race_id rac_32307100397 | AWC Season 14 Has Begun Handicap Stakes
Flat | Class 2 | 0m7f162y | going Standard | AW | 8 runners | rating band 0-105 | age 3yo+
DATA pace: Lone leader - Elan d'Or is the only habitual front-runner and may be allowed an easy lead.
- Asuka (hrs_42912506) | 4yo G | 138lb | OR 105 | draw 2 | jockey Billy Loughnane | trainer George Boughey (14d 2/24) | headgear - | last run 20 days | form 113411 | MARKET 29.3% | 09:00 median 3.00 | Matchbook 3.25 | CHECK (skip line 2.85)
    comment: Asuka arrives in cracking form, a winner last time out and again two starts back, with four wins in his last six starts and just 20 days since his last run.
    DATA: model 38.5% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 13 Sep Doncaster Flat 6.5f Good 4/13; 29 Oct Southwell (AW) Flat 7f Standard 1/14 fig 98; 20 Nov Wolverhampton (AW) Flat 7f Standard 1/9 fig 102
    DATA for: Best recent form figure 102, 11 lb above field average; Official rating 105, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 12 lb more than average
- Hard Endeavor (hrs_51866360) | 4yo C | 129lb | OR 96 | draw 3 | jockey Daniel Muscutt | trainer Jane Chapple-Hyam (14d 0/3) | headgear - | last run 22 days | form 042508 | MARKET 18.8% | 09:00 median 4.33 | Matchbook 5.40
    comment: Hard Endeavor was eighth last time out and is winless in his last six, though a second four starts back shows he can go close, and he has run over today's trip.
    DATA: model 10.8% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 4 Sep Ascot Flat 8f Good 5/13; 26 Sep Newmarket Flat 9f Good To Firm 11/27; 18 Nov Kempton (AW) Flat 8f Standard / Slow 8/14 fig 92
- Cosi Bello (hrs_47868632) | 4yo G | 130lb | OR 97 | draw 6 | jockey Paddy Bradley | trainer Charlie Fellowes (14d 1/3) | headgear - | last run 36 days | form -10652 | MARKET 17.6% | 09:00 median 5.00 | Matchbook 5.50
    comment: The risk is a 36-day break, plus a fifth and a sixth in the two runs before that, with 130 lb to carry from stall 6.
    DATA: model 19.5% | style Held up (led 5% of runs) | runs in data 5 | last 3: 11 Jul York Flat 7.9f Good To Firm 6/13; 8 Aug Haydock Flat 8f Good 5/13; 4 Nov Kempton (AW) Flat 7f Standard / Slow 2/9 fig 100
    DATA for: Best recent form figure 100, 9 lb above field average; Has won at this trip or further
- Two Tempting (hrs_28098266) | 7yo G | 127lb | OR 94 | draw 4 | jockey Harry Davies | trainer Jonathan Portman (14d 0/6) | headgear - | last run 22 days | form 304054 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.40
    comment: The risk is he's yet to win in his last six starts.
    DATA: model 5.4% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 5 Sep Kempton Flat 8f Standard To Slow 10/14; 23 Sep Goodwood Flat 8f Good 5/7; 18 Nov Kempton (AW) Flat 8f Standard / Slow 4/14 fig 95
    DATA for: Best recent form figure 95, 4 lb above field average
- Advancing (hrs_49821590) | 4yo G | 125lb | OR 87 | draw 7 | jockey Hector Crouch | trainer Marco Botti (14d 6/13) | headgear p | last run 10 days | form 100601 | MARKET 10.4% | 09:00 median 9.00 | Matchbook 9.00
    comment: Won last time out just ten days ago, so he arrives fresh from success, though he was unplaced in two of the three runs before that and has only won twice in his last six.
    DATA: model 9.3% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 25 May Windsor Flat 8.1f Good To Firm 6/10; 10 Jun Yarmouth Flat 8f Soft 10/11; 30 Nov Kempton (AW) Flat 8f Standard / Slow 1/11 fig 92
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Trainer 46% wins (6/13), last 14 days; Has won at this trip or further
    DATA against: Official rating 87, 6 lb below field average
- Elan d'Or (hrs_54712287) | 3yo C | 120lb | OR 88 | draw 1 | jockey Marco Ghiani | trainer Stuart Williams (14d 1/10) | headgear - | last run 71 days | form 033511 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 15.50
    comment: Elan d'Or arrives a two-time winner, successful last time out and again two starts back, and he has run over today's trip and going before, but a 71-day absence is a worry.
    DATA: model 7.8% | style Leader (led 29% of runs) | runs in data 7 | last 3: 19 Aug Kempton Flat 8f Standard To Slow 5/9; 4 Sep Kempton Flat 8f Standard To Slow 1/7; 30 Sep Kempton Flat 8f Standard To Slow 1/13
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average; Pace: may get an uncontested lead
- Fantastic Fox (hrs_22828953) | 8yo G | 119lb | OR 85 | draw 8 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/10) | headgear - | last run 15 days | form 0-0146 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 38.00
    comment: In his favour, he's fresh enough after 15 days and has run over today's trip and going.
    DATA: model 6.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 25 Jul Newcastle Flat 8f Standard To Slow 1/12; 12 Oct Kempton Flat 8f Standard To Slow 4/14; 25 Nov Newcastle (AW) Flat 8f Standard 6/12 fig 82
    DATA for: Trainer 20% wins (2/10), last 14 days; Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 82, 9 lb below field average; Official rating 85, 8 lb below field average; Aged 8, older than most of this field
- Tarkhan (hrs_35039599) | 7yo G | 123lb | OR 90 | draw 5 | jockey William Cox | trainer Jamie Osborne (14d 0/8) | headgear - | last run 22 days | form 200-00 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 200.00
    comment: The risk is form that has tailed off, with four unplaced runs since a second five starts back.
    DATA: model 1.9% | style Unknown | runs in data 2 | last 3: 28 Mar Doncaster Flat 8f Good To Soft 18/21; 18 Nov Kempton (AW) Flat 8f Standard / Slow 14/14 fig 73
    DATA against: Best recent form figure 73, 18 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on

## 8:30 Chelmsford (AW) | race_id rac_32307102334 | AW Trials Day - Lingfield 2nd Jan 2027 Handicap Stakes
Flat | Class 5 | 0m7f162y | going Standard | AW | 14 runners | rating band 0-70 | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Musical Soldier, Token Gesture, Shades of May). A contested lead should set things up for horses coming from behind.
- Red Hat Eagle (hrs_32613483) | 6yo G | 141lb | OR 68 | draw 2 | jockey Jason Watson | trainer Michael Appleby (14d 6/23) | headgear ht | last run 3 days | form 352321 | MARKET 32.6% | 09:00 median 2.50 | Matchbook 2.70
    comment: Red Hat Eagle won last time out and has finished in the first three in five of his last six, while having run over today's trip and going before, with a 26% trainer in form. Only three days since that win is the one concern, as he's turned out quickly under 141 lb.
    DATA: model 15.5% | style Prominent (led 5% of runs) | runs in data 14 | last 3: 17 Nov Southwell (AW) Flat 7f Standard 3/11 fig 66; 28 Nov Southwell (AW) Flat 7f Standard 2/12 fig 67; 7 Dec Wolverhampton (AW) Flat 7f Standard 1/11 fig 71
    DATA for: Best recent form figure 71, 8 lb above field average; Trainer 26% wins (6/23), last 14 days; Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Because We Can (hrs_54494447) | 3yo G | 134lb | OR 67 | draw 13 | jockey Lewis Edmunds | trainer Michael Keady (14d 0/4) | headgear b | last run 9 days | form 595313 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.00
    DATA: model 14.9% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 7 Oct Kempton Flat 7f Standard To Slow 3/14; 23 Nov Wolverhampton (AW) Flat 7f Standard 1/11 fig 67; 1 Dec Kempton (AW) Flat 7f Standard / Slow 3/10 fig 71
    DATA for: Best recent form figure 71, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Madame de Sevigne (hrs_36864919) | 5yo M | 138lb | OR 70 | draw 11 | jockey Darragh O'Sullivan(7) | trainer Des Donovan (14d 0/2) | headgear t | last run 18 days | form 879044 | MARKET 9.3% | 09:00 median 7.50 | Matchbook 12.00
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 25 Jul York Flat 7.9f Good To Firm 14/15; 22 Aug Lingfield Flat 8f Standard 4/6; 22 Nov Lingfield (AW) Flat 8f Standard 4/9 fig 67
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly)
- Rey de La Batalla (hrs_35625009) | 5yo G | 134lb | OR 66 | draw 9 | jockey Paddy Bradley | trainer Simon Dow (14d 0/6) | headgear - | last run 16 days | form 590942 | MARKET 7.7% | 09:00 median 10.00 | Matchbook 12.50
    comment: Rey de La Batalla steps up from a second last time out, a fourth two starts back, and he has run over today's trip and going, yet he is winless in his last six and a pair of ninths show the inconsistency.
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 9 Oct Kempton Flat 7f Standard To Slow 9/11; 28 Oct Kempton (AW) Flat 7f Standard / Slow 4/13 fig 64; 24 Nov Lingfield (AW) Flat 8f Standard 2/12 fig 67
- Cixi (hrs_57102829) | 3yo F | 129lb | OR 62 | draw 1 | jockey Hector Crouch | trainer Jim Boyle (14d 0/4) | headgear - | last run 18 days | form 076357 | MARKET 7.0% | 09:00 median 10.00 | Matchbook 16.00
    comment: Cixi is hard to fancy, winless in her last six and coming off a seventh last time out, with a fifth two starts back her best recent effort bar a third three starts back.
    DATA: model 4.4% | style Held up (led 4% of runs) | runs in data 8 | last 3: 28 Sep Brighton Flat 7f Good To Firm 3/10; 7 Oct Kempton Flat 7f Standard To Slow 5/14; 22 Nov Lingfield (AW) Flat 8f Standard 7/9 fig 56
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 56, 7 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Flag Carrier (hrs_36386875) | 5yo G | 133lb | OR 65 | draw 10 | jockey Neil Callan | trainer Brian Toomey (14d 0/3) | headgear b | last run 41 days | form 6-6106 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 14.50
    comment: Flag Carrier was sixth last time out and has been unplaced since a win three starts back, though he has run over today's trip and going before.
    DATA: model 4.8% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 3 Aug Windsor Flat 8.1f Good To Firm 1/7; 13 Sep Bath Flat 8f Good To Soft 10/10; 30 Oct Newmarket Flat 9f Good To Soft 6/14 fig 59
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 59, 4 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Shades of May (hrs_46295683) | 6yo G | 131lb | OR 63 | draw 3 | jockey Alicia Perkins(7) | trainer Mark Usher (14d 0/14) | headgear - | last run 38 days | form 834131 | MARKET 5.6% | 09:00 median 13.00 | Matchbook 18.00
    comment: Won last time out and has a winner three starts back, with a third in between, so the form reads well, though he's had 38 days off and has run over today's trip and going.
    DATA: model 9.1% | style Leader (led 38% of runs) | runs in data 11 | last 3: 27 Aug Southwell Flat 7.1f Standard 1/10; 24 Sep Southwell Flat 7.1f Standard 3/9; 2 Nov Chelmsford (AW) Flat 7f Standard 1/13 fig 70
    DATA for: Best recent form figure 70, 7 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Last-run finishing speed +6.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Pace: likely to be taken on for the lead
- Thankuappreciate (hrs_30865681) | 6yo G | 135lb | OR 67 | draw 8 | jockey William Carson | trainer Tony Carroll (14d 3/56) | headgear - | last run 18 days | form 134576 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 21.00
    comment: Thankuappreciate's recent form has tailed off, with a sixth last time out and a win six starts back, but he has run over today's trip and going and returns after 18 days.
    DATA: model 4.9% | style Held up (led 4% of runs) | runs in data 7 | last 3: 11 Apr Southwell Flat 6.1f Standard 5/8; 14 Sep Windsor Flat 6.1f Good To Soft 7/13; 22 Nov Lingfield (AW) Flat 7f Standard 6/11 fig 63
    DATA for: Pace: a contested lead should suit its hold-up style
- Musical Soldier (hrs_53269237) | 3yo G | 135lb | OR 68 | draw 7 | jockey Sean Dylan Bowen | trainer Ollie Sangster (14d 2/15) | headgear tp | last run 19 days | form 111228 | MARKET 3.5% | 09:00 median 19.00 | Matchbook 32.00
    comment: Three wins in his last six starts, including a hat-trick from four to six starts back, is a strong profile, though he was eighth last time out and has run over today's trip and going before.
    DATA: model 9.2% | style Leader (led 23% of runs) | runs in data 15 | last 3: 1 Sep Lingfield Flat 8f Standard 2/5; 9 Sep Kempton Flat 7f Standard To Slow 2/14; 21 Nov Lingfield (AW) Flat 8f Standard 8/11 fig 58
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 58, 5 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Pace: likely to be taken on for the lead
- Didaar (hrs_34471276) | 5yo G | 131lb | OR 63 | draw 5 | jockey Laura Pearson | trainer Gihan Arnolda (14d 2/5) | headgear - | last run 19 days | form 135667 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 29.00
    comment: Didaar is hard to fancy, having finished seventh last time out, with a sixth two starts back and another sixth three starts back, all after a win six starts back.
    DATA: model 4.2% | style Held up (led 4% of runs) | runs in data 8 | last 3: 1 Oct Nottingham Flat 10.2f Good 6/14; 5 Nov Southwell (AW) Flat 8f Standard 6/12 fig 59; 21 Nov Lingfield (AW) Flat 8f Standard 7/11 fig 57
    DATA for: Trainer 40% wins (2/5), last 14 days; Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 59, 4 lb below field average; Poor recent finishing positions
- H Key Lails (hrs_31069556) | 6yo G | 137lb | OR 69 | draw 14 | jockey Seamus Cronin(3) | trainer Michael Attwater (14d 0/7) | headgear p | last run 18 days | form 177477 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 38.00
    comment: H Key Lails has finished seventh in four of his last five runs, though a fourth three starts back offers some respite, and he is back after 18 days having run over today's trip and going before.
    DATA: model 4.7% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 6 Aug Sandown Flat 8f Good To Firm 4/6; 31 Aug Epsom Downs Flat 8.5f Good To Soft 7/8; 22 Nov Lingfield (AW) Flat 7f Standard 7/11 fig 65
    DATA for: Has won at this trip or further
- Token Gesture (hrs_42815010) | 4yo G | 131lb | OR 63 | draw 4 | jockey Rose Dawes(3) | trainer Mark Usher (14d 0/14) | headgear p | last run 15 days | form U-7169 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    comment: Token Gesture was a ninth last time out and a sixth the start before, so the recent form is thin, though he did win three starts back and has run over today's trip and going.
    DATA: model 7.8% | style Leader (led 29% of runs) | runs in data 4 | last 3: 19 Jan Kempton Flat 8f Standard To Slow 1/8; 11 Feb Kempton Flat 7f Standard To Slow 6/9; 25 Nov Kempton (AW) Flat 7f Standard / Slow 9/13 fig 55
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 55, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Trainer 0 wins from 14 runs, last 14 days; Last-run finishing speed -2.7% vs that field (faded); Pace: likely to be taken on for the lead
- Tofino (hrs_42615972) | 4yo F | 129lb | OR 61 | draw 12 | jockey Finley Marsh | trainer Jim & Suzi Best (14d 1/7) | headgear - | last run 105 days | form 520686 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    comment: Tofino is yet to win in her last six, with a sixth last time out and a second five starts back her best recent finish, and 105 days off is a concern.
    DATA: model 4.2% | style Held up (led 8% of runs) | runs in data 7 | last 3: 14 Jul Killarney Flat 8.1f Good 6/14; 16 Aug Curragh Flat 8f Good 8/13; 27 Aug Navan Flat 8.1f Good 6/13
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Poor recent finishing positions; Returns from a 105-day break
- Spy Kingdom (hrs_50965026) | 4yo G | 137lb | OR 69 | draw 6 | jockey Charles Bishop | trainer Adam Kirby (14d 2/15) | headgear - | last run 12 days | form 50P000 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 120.00
    comment: The risk is obvious, though: he's winless in his last six, unplaced in his last three outings.
    DATA: model 1.6% | style Held up (led 5% of runs) | runs in data 4 | last 3: 14 Oct Kempton (AW) Flat 7f Standard / Slow 11/12 fig 57; 24 Oct Doncaster Flat 7f Heavy 13/13; 28 Nov Southwell (AW) Flat 7f Standard 12/12 fig 59
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 59, 4 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Poor recent finishing positions
