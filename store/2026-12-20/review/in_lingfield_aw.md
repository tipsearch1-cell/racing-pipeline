# Card review packet: Lingfield (AW), 2026-12-20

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
{"meeting": "lingfield_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:33 Lingfield (AW) | race_id rac_32308460171 | Midnite: Built For 2026 Not 2006 Handicap Stakes (Div I)
Flat | Class 6 | 6f1y | going Standard | AW | 8 runners | rating band 0-55 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Shaws Phoenix (hrs_34473579) | 5yo M | 130lb | OR 47 | draw 2 | jockey Billy Loughnane | trainer Tony Carroll (14d 5/61) | headgear - | last run 18 days | form -90733 | MARKET 38.3% | 09:00 median 2.25 | Matchbook 2.50
    comment: Shaws Phoenix arrives in better nick, with a third last time out and another third two starts back, and she has run over today's trip and going before.
    DATA: model 14.8% | style Held up (led 4% of runs) | runs in data 5 | last 3: 2 Jul Yarmouth Flat 8f Good To Firm 7/7; 28 Oct Kempton (AW) Flat 6f Standard / Slow 3/11 fig 48; 2 Dec Southwell (AW) Flat 7f Standard 3/11 fig 54
    DATA for: Best recent form figure 54, 8 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Twilight Madness (hrs_22440453) | 8yo H | 134lb | OR 51 | draw 6 | jockey William Carver | trainer Simon Hodgson (14d 0/7) | headgear - | last run 13 days | form 066778 | MARKET 16.8% | 09:00 median 5.00 | Matchbook 5.80
    DATA: model 13.6% | style Prominent (led 4% of runs) | runs in data 14 | last 3: 22 Oct Southwell (AW) Flat 5f Standard 7/11 fig 52; 20 Nov Wolverhampton (AW) Flat 6f Standard 7/13 fig 52; 7 Dec Lingfield (AW) Flat 6f Standard 8/11 fig 45
    DATA for: Best recent form figure 52, 6 lb above field average
    DATA against: Poor recent finishing positions
- Sir Rodneyredblood (hrs_18809490) | 9yo G | 134lb | OR 51 | draw 4 | jockey Marco Ghiani | trainer J. R. Jenkins (14d 0/6) | headgear p | last run 13 days | form 820993 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 6.80
    comment: The risk is a patchy record, with a pair of ninth-place finishes in his last three outings and yet to win in recent starts.
    DATA: model 15.0% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 20 Nov Wolverhampton (AW) Flat 6f Standard 9/13 fig 46; 26 Nov Chelmsford (AW) Flat 6f Standard 9/11 fig 42; 7 Dec Lingfield (AW) Flat 6f Standard 3/11 fig 52
    DATA for: Best recent form figure 52, 6 lb above field average; Has won at this trip or further
- De Songbird (hrs_63650111) | 3yo F | 128lb | OR 43 | draw 1 | jockey Rhys Clutterbuck | trainer Jamie Moore & Josh Moore (14d 3/26) | headgear - | last run 96 days | form 077007 | MARKET 10.8% | 09:00 median 8.00 | Matchbook 9.00
    comment: The concern is a poor recent record, with a seventh last time out and winless in her last six, plus 96 days off.
    DATA: model 5.3% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 22 Aug Curragh Flat 6f Good 26/27; 5 Sep Navan Flat 10f Good 15/21; 15 Sep Punchestown Flat 9.1f Good 7/13
    DATA against: Poor recent finishing positions; Returns from a 96-day break
- Nordic Glory (hrs_24386250) | 7yo G | 135lb | OR 52 | draw 3 | jockey William Carson | trainer Michael Attwater (14d 0/17) | headgear - | last run 13 days | form 455004 | MARKET 8.4% | 09:00 median 10.00 | Matchbook 12.00
    DATA: model 14.9% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 8 Oct Bath Flat 5f Good 10/14; 20 Nov Wolverhampton (AW) Flat 6f Standard 10/13 fig 40; 7 Dec Lingfield (AW) Flat 6f Standard 4/11 fig 51
    DATA for: Best recent form figure 51, 5 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 17 runs, last 14 days
- Apple's Angel (hrs_44721887) | 4yo F | 131lb | OR 48 | draw 5 | jockey Donagh Murphy(5) | trainer Jim Boyle (14d 1/13) | headgear - | last run 6 days | form 846526 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 18.00
    comment: Apple's Angel is yet to win in her last six starts, and a sixth last time out, six days ago, offers little encouragement, though a second two starts back shows she can go close.
    DATA: model 21.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 6 Aug Brighton Flat 7f Good To Firm 5/8; 25 Aug Lingfield Flat 5f Standard 2/9; 14 Dec Lingfield (AW) Flat 5f Standard 6/10 fig 42
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Porfin (hrs_21672875) | 8yo G | 128lb | OR 44 | draw 8 | jockey Grace McEntee | trainer Phil McEntee (14d 0/5) | headgear p | last run 12 days | form 545577 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    comment: Porfin is winless in his last six, with a seventh last time out, a seventh two starts back and a fifth three starts back, though he is fresh from a run 12 days ago and has run over today's trip and going.
    DATA: model 9.0% | style Prominent (led 4% of runs) | runs in data 15 | last 3: 13 Aug Lingfield Flat 6f Standard 5/8; 26 Nov Chelmsford (AW) Flat 6f Standard 7/12 fig 41; 8 Dec Wolverhampton (AW) Flat 6f Standard 7/9 fig 32
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 41, 5 lb below field average
- Bishop's Glory (hrs_29802045) | 6yo G | 128lb | OR 43 | draw 7 | jockey Taryn Langley(5) | trainer Joey Ramsden (14d 0/4) | headgear v | last run 55 days | form 770579 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 50.00
    comment: Bishop's Glory is winless in his last six, finishing ninth last time out and no better than a fifth three starts back, and he returns after 55 days off.
    DATA: model 5.7% | style Held up (led 3% of runs) | runs in data 11 | last 3: 7 Jul Wolverhampton Flat 5.1f Standard 5/7; 6 Oct Southwell Flat 5f Standard 7/11; 26 Oct Southwell (AW) Flat 5f Standard 9/10 fig 29
    DATA against: Best recent form figure 29, 17 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace

## 12:03 Lingfield (AW) | race_id rac_32308113448 | Midnite: Built For 2026 Not 2006 Handicap Stakes (Div II)
Flat | Class 6 | 6f1y | going Standard | AW | 9 runners | rating band 0-55 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Dr Ali (hrs_40942020) | 4yo G | 129lb | OR 46 | draw 4 | jockey Marco Ghiani | trainer J. R. Jenkins (14d 0/6) | headgear v | last run 57 days | form 657258 | MARKET 28.3% | 09:00 median 3.00 | Matchbook 3.35 | CHECK (skip line 2.85)
    comment: Dr Ali was eighth last time out after a fifth two starts back, and he is yet to win in his last six, though a second three starts back shows he can go close. He has run over today's trip and going, but 57 days off and 129 lb hold him back from drawing clear.
    DATA: model 11.0% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 8 Aug Lingfield Flat 6f Standard 2/10; 5 Oct Wolverhampton Flat 6.1f Standard 5/11; 24 Oct Southwell (AW) Flat 6f Standard 8/11 fig 36
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 36, 4 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights)
- Telling Time (hrs_49142121) | 3yo G | 128lb | OR 45 | draw 1 | jockey Billy Loughnane | trainer Tony Carroll (14d 5/61) | headgear - | last run 20 days | form 270747 | MARKET 18.5% | 09:00 median 4.50 | Matchbook 5.20
    comment: Telling Time is winless in his last six, with a seventh last time out and a fourth two starts back, though he has run over today's trip and going and returns after 20 days off.
    DATA: model 9.8% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 26 May Leicester Flat 7f Good To Firm 7/9; 2 Jun Wolverhampton Flat 7.2f Standard 4/10; 30 Nov Kempton (AW) Flat 7f Standard / Slow 7/13 fig 44
    DATA for: Best recent form figure 44, 4 lb above field average
- Coolagh Magic (hrs_13961500) | 10yo G | 131lb | OR 48 | draw 6 | jockey William Carson | trainer Anthony Carson (14d 0/2) | headgear - | last run 6 days | form 416467 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 6.80
    comment: Coolagh Magic is a fit gelding, back within six days, and has run over today's trip and going before, with a win five starts back and a fourth three starts back; his last two finishes, a seventh and a sixth, are the one blemish.
    DATA: model 13.9% | style Held up (led 4% of runs) | runs in data 12 | last 3: 2 Sep Bath Flat 5f Good 4/8; 26 Nov Chelmsford (AW) Flat 6f Standard 6/12 fig 53; 14 Dec Lingfield (AW) Flat 5f Standard 7/10 fig 41
    DATA for: Best recent form figure 53, 13 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Aged 10, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Em Jay Kay (hrs_28608041) | 7yo G | 132lb | OR 49 | draw 3 | jockey Grace McEntee | trainer Phil McEntee (14d 0/5) | headgear p | last run 62 days | form 804430 | MARKET 11.3% | 09:00 median 7.50 | Matchbook 8.60
    DATA: model 11.6% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 15 Sep Wolverhampton Flat 6.1f Standard 4/12; 12 Oct Yarmouth Flat 5.2f Good To Soft 3/7; 19 Oct Wolverhampton (AW) Flat 6f Standard 11/13 fig 39
    DATA for: Has won at this trip or further
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights)
- Fancy Dancer (hrs_41090854) | 4yo F | 135lb | OR 52 | draw 9 | jockey Luke Morris | trainer Hayley Burton (14d 0/7) | headgear b | last run 8 days | form 293252 | MARKET 9.2% | 09:00 median 9.00 | Matchbook 11.00
    comment: Fancy Dancer arrives in good heart after a second last time out, just eight days ago, and has been placed in four of her last six, with experience of both today's trip and the going. She is yet to win in that spell, though, and that is the main risk, with 135 lb to carry from stall nine.
    DATA: model 26.0% | style Prominent (led 4% of runs) | runs in data 13 | last 3: 3 Nov Wolverhampton (AW) Flat 5f Standard 2/9 fig 52; 23 Nov Wolverhampton (AW) Flat 5f Standard 5/10 fig 48; 12 Dec Wolverhampton (AW) Flat 5f Standard 2/11 fig 51
    DATA for: Best recent form figure 52, 12 lb above field average; Official rating 52, 6 lb above field average; Good recent finishing positions
- Conquest of Power (hrs_30231957) | 6yo G | 128lb | OR 44 | draw 5 | jockey Matthew Lloyd Slater(7) | trainer Mark Usher (14d 0/11) | headgear v | last run 15 days | form 384467 | MARKET 9.1% | 09:00 median 9.00 | Matchbook 11.00
    comment: Conquest of Power is winless in his last six, finishing seventh last time out and sixth before that, so he is hard to fancy at 128 lb from stall five. On the plus side, he is back quickly after 15 days and has run over today's trip and going before.
    DATA: model 9.8% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 7 Jul Wolverhampton Flat 6.1f Standard 4/9; 13 Jul Lingfield Flat 8f Standard 6/9; 5 Dec Newcastle (AW) Flat 7f Standard 7/8 fig 28
    DATA against: Best recent form figure 28, 12 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days; Last-run finishing speed -2.7% vs that field (faded)
- Manhattan Chute (hrs_42615895) | 4yo G | 134lb | OR 51 | draw 2 | jockey Finley Marsh | trainer Jim & Suzi Best (14d 1/10) | headgear - | last run 72 days | form 091290 | MARKET 4.0% | 09:00 median 21.00 | Matchbook 26.00
    comment: The risk is a 72-day absence, with two modest efforts since that good spell.
    DATA: model 9.3% | style Held up (led 3% of runs) | runs in data 13 | last 3: 7 Aug Brighton Flat 6f Good To Firm 2/7; 17 Aug Windsor Flat 6.1f Good To Firm 9/12; 9 Oct Kempton Flat 7f Standard To Slow 11/11
    DATA for: Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Petes Diamond (hrs_58316356) | 3yo G | 128lb | OR 42 | draw 8 | jockey George Wood | trainer Joey Ramsden (14d 0/4) | headgear v | last run 55 days | form 070605 | MARKET 4.0% | 09:00 median 21.00 | Matchbook 26.00
    comment: Petes Diamond is winless in his last six, with a fifth last time out his best finish in that run, and he returns after 55 days off, so he is hard to fancy.
    DATA: model 5.4% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 2 Jun Wolverhampton Flat 7.2f Standard 6/10; 1 Jul Thirsk Flat 6f Good To Firm 17/18; 26 Oct Southwell (AW) Flat 5f Standard 5/9 fig 37
- Bluesy Moon (hrs_40669111) | 4yo F | 128lb | OR 40 | draw 7 | jockey Kieren Fox | trainer Michael Attwater (14d 0/17) | headgear - | last run 3 days | form 0-9708 | MARKET 1.4% | 09:00 median 67.00 | Matchbook 75.00
    comment: She has run over today's trip and going before, but 128 lb from stall seven offers little encouragement.
    DATA: model 3.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 25 Aug Lingfield Flat 5f Standard 7/9; 13 Sep Bath Flat 5f Good To Soft 12/13; 17 Dec Lingfield (AW) Flat 6f Standard 8/10 fig 31
    DATA against: Best recent form figure 31, 9 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 40, 6 lb below field average; Trainer 0 wins from 17 runs, last 14 days; Poor recent finishing positions

## 12:33 Lingfield (AW) | race_id rac_32308115385 | AWC Finals Day At Newcastle 26th March EBF Restricted Novice Stakes (For Horses In Bands B, C And D) (GBB Race)
Flat | Class 5 | 6f1y | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Lone leader - Major Looktwice is the only habitual front-runner and may be allowed an easy lead.
- Kodi Morse (hrs_17394846007) | 2yo C | 137lb | OR 77 | draw 8 | jockey Marco Ghiani | trainer Ismail Mohammed & Jose Santos (14d 0/4) | headgear h | last run 27 days | form 31 | MARKET 34.6% | 09:00 median 2.38 | Matchbook 2.72
    DATA: model 32.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 3 Nov Wolverhampton (AW) Flat 5f Standard 3/8 fig 71; 23 Nov Wolverhampton (AW) Flat 6f Standard 1/12 fig 81
    DATA for: Best recent form figure 81, 25 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Heart of Glass (hrs_60821705) | 2yo G | 124lb | OR - | draw 7 | jockey George Wood | trainer Richard Spencer (14d 2/3) | headgear h | last run 29 days | form 03 | MARKET 25.6% | 09:00 median 3.25 | Matchbook 3.75
    DATA: model 6.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 17 Oct Southwell (AW) Flat 5f Standard 10/12 fig 27; 21 Nov Lingfield (AW) Flat 5f Standard 3/10 fig 61
    DATA for: Best recent form figure 61, 5 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Goldtrader (hrs_63810999) | 2yo G | 130lb | OR 74 | draw 4 | jockey Ashley Lewis(3) | trainer Ed Walker (14d 0/14) | headgear - | last run 8 days | form 9723 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 6.20
    DATA: model 17.2% | style Held up (led 4% of runs) | runs in data 4 | last 3: 29 Aug Windsor Flat 6.1f Soft 7/9; 21 Nov Lingfield (AW) Flat 5f Standard 2/10 fig 63; 12 Dec Wolverhampton (AW) Flat 5f Standard 3/7 fig 61
    DATA for: Best recent form figure 63, 7 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Maktoo (hrs_17390780393) | 2yo C | 127lb | OR - | draw 2 | jockey Jason Watson | trainer Charles Hills (14d 2/4) | headgear - | last run 20 days | form 03 | MARKET 10.7% | 09:00 median 7.50 | Matchbook 9.00
    DATA: model 4.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 15 Aug Newbury Flat 7f Good To Firm 12/13; 30 Nov Wolverhampton (AW) Flat 6f Standard 3/9 fig 56
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Saxon Crest (hrs_17393975102) | 2yo G | 130lb | OR 75 | draw 1 | jockey George Bass | trainer Jack Channon (14d 1/7) | headgear p (1st time) | last run 19 days | form 026 | MARKET 8.1% | 09:00 median 9.50 | Matchbook 12.50
    DATA: model 10.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 30 Oct Newmarket Flat 7f Good To Soft 10/10 fig 22; 18 Nov Kempton (AW) Flat 6f Standard / Slow 2/11 fig 64; 1 Dec Kempton (AW) Flat 6f Standard / Slow 6/8 fig 53
    DATA for: Best recent form figure 64, 8 lb above field average; First-time headgear
- My Boy Ronnie (hrs_65916816) | 2yo G | 130lb | OR - | draw 10 | jockey Luke Morris | trainer Simon Pearce (14d 0/6) | headgear - | last run 11 days | form 64 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 38.00
    DATA: model 8.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Nov Lingfield (AW) Flat 6f Standard 6/10 fig 45; 9 Dec Lingfield (AW) Flat 7f Standard 4/10 fig 53
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Major Looktwice (hrs_17389674813) | 2yo C | 130lb | OR 70 | draw 6 | jockey Kieren Fox | trainer Michael Attwater (14d 0/17) | headgear - | last run 97 days | form 346 | MARKET 1.5% | 09:00 median 34.00 | Matchbook 150.00
    DATA: model 6.5% | style Leader (led 29% of runs) | runs in data 3 | last 3: 10 Aug Windsor Flat 6.1f Good To Firm 3/5; 24 Aug Brighton Flat 6f Good To Firm 4/5; 14 Sep Windsor Flat 5.1f Good To Soft 6/10
    DATA for: Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 17 runs, last 14 days; Returns from a 97-day break
- Empowered (hrs_17393468204) | 2yo F | 119lb | OR - | draw 9 | jockey Kieran O'Neill | trainer Dylan Cunha (14d 1/20) | headgear - | last run - days | form - | MARKET 0.8% | 09:00 median 101.00 | Matchbook 190.00
    DATA: model 5.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Enalia (hrs_17393699750) | 2yo F | 122lb | OR - | draw 3 | jockey Sean Dylan Bowen | trainer Adam Kirby (14d 3/18) | headgear - | last run 32 days | form 80 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 280.00
    DATA: model 2.3% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 13 Oct Leicester Flat 6f Good To Soft 8/11; 18 Nov Kempton (AW) Flat 6f Standard / Slow 12/12 fig 23
    DATA against: Best recent form figure 23, 33 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Go For It (hrs_17393788405) | 2yo G | 124lb | OR - | draw 5 | jockey David Egan | trainer J. S. Moore (14d 1/11) | headgear - | last run 17 days | form 75 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 260.00
    DATA: model 6.2% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 7/12 fig 36; 3 Dec Southwell (AW) Flat 5f Standard 5/7 fig 50
    DATA against: Best recent form figure 50, 6 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 1:03 Lingfield (AW) | race_id rac_32308117322 | AWC Season 14 EBF Novice Stakes (GBB Race)
Flat | Class 3 | 7f1y | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Force of Light (hrs_7000002009) | 2yo C | 137lb | OR - | draw 6 | jockey Billy Loughnane | trainer Charlie Appleby (14d 1/6) | headgear - | wind surgery | last run 24 days | form 51 | MARKET 62.8% | 09:00 median 1.40 | Matchbook 1.41
    DATA: model 16.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 17 Jul Newbury Flat 7f Good To Firm 5/12; 26 Nov Chelmsford (AW) Flat 7f Standard 1/6 fig 77
    DATA for: Best recent form figure 77, 26 lb above field average; Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here
- Wellington Square (hrs_17393024929) | 2yo C | 130lb | OR - | draw 7 | jockey Hector Crouch | trainer Ralph Beckett (14d 1/10) | headgear - | last run 19 days | form 73 | MARKET 14.7% | 09:00 median 5.00 | Matchbook 7.00
    DATA: model 18.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 23 Oct Doncaster Flat 8f Heavy 7/10 fig 66; 1 Dec Wolverhampton (AW) Flat 7f Standard 3/8 fig 67
    DATA for: Best recent form figure 67, 16 lb above field average; Last-run finishing speed +3.6% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here
- Georges (hrs_17396123682) | 2yo C | 130lb | OR - | draw 10 | jockey Callum Rodriguez | trainer Owen Burrows (14d 1/14) | headgear - | last run 23 days | form 3 | MARKET 10.7% | 09:00 median 7.00 | Matchbook 9.40
    DATA: model 15.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 27 Nov Southwell (AW) Flat 7f Standard 3/9 fig 61
    DATA for: Best recent form figure 61, 10 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Leo Cee (hrs_17392373054) | 2yo G | 130lb | OR - | draw 4 | jockey Luke Morris | trainer Phil McEntee (14d 0/5) | headgear - | last run 94 days | form 3 | MARKET 4.3% | 09:00 median 12.00 | Matchbook 42.00
    DATA: model 11.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 17 Sep Southwell Flat 7.1f Standard 3/9
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Returns from a 94-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Bedford Benny Boy (hrs_17391731609) | 2yo C | 130lb | OR - | draw 9 | jockey Sean Levey | trainer David Menuisier (14d 0/3) | headgear - | last run 29 days | form 74 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 46.00
    DATA: model 5.3% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 3 Sep Haydock Flat 8f Soft 7/9; 21 Nov Lingfield (AW) Flat 7f Standard 4/12 fig 55
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Albion Beauty (hrs_17394077316) | 2yo C | 130lb | OR - | draw 2 | jockey Kieran Shoemark | trainer David Menuisier (14d 0/3) | headgear - | last run 11 days | form 07 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 140.00
    DATA: model 6.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 14/14 fig 15; 9 Dec Kempton (AW) Flat 8f Standard / Slow 7/10 fig 37
    DATA against: Best recent form figure 37, 14 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Sashimono (hrs_17393022843) | 2yo C | 130lb | OR - | draw 8 | jockey David Egan | trainer Alan King (14d 1/21) | headgear - | last run 55 days | form 67 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 210.00
    DATA: model 4.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 30 Sep Kempton Flat 8f Standard To Slow 6/10; 26 Oct Kempton (AW) Flat 7f Standard / Slow 7/9 fig 38
    DATA against: Best recent form figure 38, 13 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here
- Dad Dancer (hrs_17397269939) | 2yo G | 130lb | OR - | draw 1 | jockey Paddy Bradley | trainer Jim Boyle (14d 1/13) | headgear - | last run - days | form - | MARKET 1.1% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- East Mouse (hrs_17396203993) | 2yo F | 125lb | OR - | draw 5 | jockey Rose Dawes(3) | trainer Jack Channon (14d 1/7) | headgear - | last run 20 days | form 8 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 9.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 7f Standard / Slow 8/14 fig 45
    DATA against: Best recent form figure 45, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Goldsmith Avenue (hrs_17392782953) | 2yo F | 125lb | OR - | draw 3 | jockey Sean Dylan Bowen | trainer Ollie Sangster (14d 4/20) | headgear - | last run 13 days | form 89 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 540.00
    DATA: model 5.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 1 Dec Kempton (AW) Flat 6f Standard / Slow 8/8 fig 8; 7 Dec Wolverhampton (AW) Flat 7f Standard 9/10 fig 31
    DATA for: Trainer 20% wins (4/20), last 14 days
    DATA against: Best recent form figure 31, 20 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here

## 1:33 Lingfield (AW) | race_id rac_32308119259 | ARC All Weather Bonus Handicap Stakes
Flat | Class 6 | 7f1y | going Standard | AW | 14 runners | rating band 0-55 | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Mount Mogan, Henriette Ronner, Rainbow Sign). A contested lead should set things up for horses coming from behind.
- Poke The Bear (hrs_43827000) | 4yo G | 135lb | OR 54 | draw 13 | jockey Marco Ghiani | trainer Hayley Burton (14d 0/7) | headgear t | last run 6 days | form 745439 | MARKET 24.8% | 09:00 median 3.25 | Matchbook 3.65 | CHECK (skip line 3.09)
    comment: Poke The Bear is winless in his last six, though a third two starts back and a run of fourth-to-fifth finishes show consistency, and he has run over today's trip and going. Last-day ninth and a quick six-day turnaround temper enthusiasm, while 135 lb from stall 13 is a notable burden.
    DATA: model 13.5% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 5 Nov Chelmsford (AW) Flat 10f Standard 4/14 fig 59; 22 Nov Lingfield (AW) Flat 10f Standard 3/12 fig 52; 14 Dec Lingfield (AW) Flat 10f Standard 9/14 fig 49
    DATA for: Best recent form figure 59, 10 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
- Dandy Khan (hrs_41661438) | 4yo F | 135lb | OR 54 | draw 8 | jockey Billy Loughnane | trainer Jim Boyle (14d 1/13) | headgear p | last run 6 days | form 336944 | MARKET 24.7% | 09:00 median 3.25 | Matchbook 3.70
    comment: Dandy Khan is a consistent sort, fourth last time out and a fourth two starts back, and she has run over today's trip and going before.
    DATA: model 10.1% | style Held up (led 3% of runs) | runs in data 18 | last 3: 10 Sep Epsom Downs Flat 8.5f Good To Soft 9/9; 24 Nov Lingfield (AW) Flat 7f Standard 4/13 fig 53; 14 Dec Lingfield (AW) Flat 8f Standard 4/11 fig 51
    DATA for: Best recent form figure 53, 4 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Course: hold-up horses have won 0.7× their fair share at 7f here
- Fulford Cross (hrs_50036427) | 4yo G | 129lb | OR 48 | draw 5 | jockey Callum Shepherd | trainer David Simcock (14d 1/13) | headgear - | last run 19 days | form 555852 | MARKET 11.8% | 09:00 median 6.00 | Matchbook 8.80
    comment: Fulford Cross arrives on his best recent effort after a second last time out, fresh enough at 19 days, and has run over today's trip and going, but he is winless in his last six and was a fifth in four of the five runs before that. Carrying 129 lb from stall five off a mark of 48, he looks to have plenty to prove.
    DATA: model 8.5% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 10 Sep Lingfield Flat 7f Standard 8/10; 13 Oct Wolverhampton Flat 7.2f Standard 5/9; 1 Dec Wolverhampton (AW) Flat 7f Standard 2/9 fig 46
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly)
- Homme de Fer (hrs_36779932) | 5yo G | 131lb | OR 50 | draw 14 | jockey William Carson | trainer Tony Carroll (14d 5/61) | headgear t | last run 18 days | form 554494 | MARKET 8.9% | 09:00 median 9.50 | Matchbook 10.00
    comment: Homme de Fer is consistent without cracking it, finishing fourth last time out and a fourth four starts back, and he has run over today's trip and going, but he is winless in his last six and was ninth two starts back.
    DATA: model 8.4% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 13 Oct Wolverhampton Flat 7.2f Standard 4/9; 29 Oct Southwell (AW) Flat 7f Standard 9/12 fig 23; 2 Dec Southwell (AW) Flat 7f Standard 4/11 fig 50
- Henriette Ronner (hrs_49142877) | 3yo F | 131lb | OR 50 | draw 3 | jockey Cieren Fallon | trainer Charlie Clover (14d 0/5) | headgear b | last run 27 days | form 098527 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 15.00
    comment: The risk is a winless record in her last six, including a seventh last time out.
    DATA: model 6.5% | style Leader (led 38% of runs) | runs in data 11 | last 3: 23 Jul Southwell Flat 5f Standard 5/7; 30 Jul Nottingham Flat 6.1f Good To Firm 2/7; 23 Nov Newcastle (AW) Flat 6f Standard 7/13 fig 46
    DATA against: Pace: likely to be taken on for the lead
- Charlatan (hrs_31982790) | 6yo G | 134lb | OR 53 | draw 6 | jockey Taryn Langley(5) | trainer David Simcock (14d 1/13) | headgear - | last run 165 days | form 725452 | MARKET 4.7% | 09:00 median 15.00 | Matchbook 23.00
    comment: Charlatan was second last time out and has finished second twice in his last six, though he's yet to win and returns after 165 days off.
    DATA: model 6.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 11 Mar Southwell Flat 7.1f Standard 4/9; 28 May Yarmouth Flat 8f Good To Firm 5/9; 8 Jul Yarmouth Flat 8f Good To Firm 2/6
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Pace: a contested lead should suit its hold-up style
    DATA against: Returns from a 165-day break; Course: hold-up horses have won 0.7× their fair share at 7f here
- Vitalline (hrs_22149918) | 8yo G | 129lb | OR 48 | draw 10 | jockey Josephine Gordon | trainer Keiran Burke (14d 0/4) | headgear tv | last run 12 days | form 926284 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 22.00
    DATA: model 7.0% | style Held up (led 3% of runs) | runs in data 19 | last 3: 18 Sep Wolverhampton Flat 7.2f Standard 2/8; 30 Sep Kempton Flat 6f Standard To Slow 8/11; 8 Dec Southwell (AW) Flat 7f Standard 4/14 fig 50
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Course: hold-up horses have won 0.7× their fair share at 7f here
- Ararat (hrs_31966298) | 6yo G | 134lb | OR 53 | draw 1 | jockey Joe Leavy | trainer Rachel Cook & John Bridger (14d 0/7) | headgear p | last run 4 days | form 667096 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 24.00
    comment: The risk is a winless run, with nothing better than sixth in his last six starts.
    DATA: model 7.6% | style Midfield (led 3% of runs) | runs in data 17 | last 3: 19 Nov Lingfield (AW) Flat 7f Standard 10/13 fig 46; 9 Dec Kempton (AW) Flat 7f Standard / Slow 9/11 fig 44; 16 Dec Kempton (AW) Flat 6f Standard / Slow 6/11 fig 50
    DATA against: Poor recent finishing positions
- Real Gold (hrs_56406735) | 3yo F | 129lb | OR 48 | draw 7 | jockey Kieran O'Neill | trainer Rachel Cook & John Bridger (14d 0/7) | headgear b | last run 11 days | form 684710 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 48.00
    comment: Real Gold was unplaced last time out and has only one win in her last six, a victory two starts back, amid a run of sixth, eighth, fourth and seventh finishes.
    DATA: model 5.6% | style Prominent (led 4% of runs) | runs in data 13 | last 3: 6 Oct Brighton Flat 6f Good To Firm 7/9; 24 Nov Lingfield (AW) Flat 7f Standard 1/13 fig 47; 9 Dec Lingfield (AW) Flat 7f Standard 11/12 fig 41
    DATA for: Has won at this trip or further
- Rainbow Sign (hrs_22488011) | 8yo G | 130lb | OR 49 | draw 11 | jockey Tyler Heard | trainer Mark Pattinson (14d 0/3) | headgear t | last run 66 days | form 273431 | MARKET 2.1% | 09:00 median 26.00 | Matchbook 80.00
    DATA: model 11.9% | style Leader (led 43% of runs) | runs in data 10 | last 3: 1 Sep Brighton Flat 8f Good 4/9; 6 Oct Brighton Flat 8f Good To Firm 3/10; 15 Oct Brighton Flat 7f Good 1/13 fig 52
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Mount Mogan (hrs_20530153) | 9yo G | 135lb | OR 54 | draw 4 | jockey Luke Morris | trainer Laura Mongan (14d 0/3) | headgear p | last run 26 days | form -51470 | MARKET 1.8% | 09:00 median 34.00 | Matchbook 75.00
    comment: Mount Mogan has run over today's trip and going and won four starts back, but he has been unplaced last time out, a seventh two starts back, and a fourth three starts back since.
    DATA: model 5.5% | style Leader (led 23% of runs) | runs in data 5 | last 3: 30 Jul Epsom Downs Flat 6f Good To Firm 4/7; 12 Sep Lingfield Flat 8f Standard 7/8; 24 Nov Lingfield (AW) Flat 7f Standard 11/11 fig 42
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 42, 7 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Pace: likely to be taken on for the lead
- Mighty Ruler (hrs_42005460) | 4yo G | 133lb | OR 52 | draw 2 | jockey Kieren Fox | trainer Michael Attwater (14d 0/17) | headgear p | last run 101 days | form 73F547 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 65.00
    comment: The main risk is fitness: he's been off 101 days and was seventh last time out.
    DATA: model 4.1% | style Held up (led 4% of runs) | runs in data 11 | last 3: 7 Jul Brighton Flat 7f Good To Firm 5/7; 1 Aug Lingfield Flat 7f Good To Firm 4/7; 10 Sep Lingfield Flat 7f Standard 7/11
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Trainer 0 wins from 17 runs, last 14 days; Returns from a 101-day break; Course: hold-up horses have won 0.7× their fair share at 7f here
- Nubough (hrs_13020455) | 10yo G | 129lb | OR 48 | draw 9 | jockey David Egan | trainer Mark Pattinson (14d 0/3) | headgear tv | last run 24 days | form 605779 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 100.00
    comment: Nubough is winless in his last six, with a ninth last time out and sevenths two and three starts back, so he is hard to fancy at 129 lb from draw nine. On the plus side, he has run over today's trip and going, and a 24-day break is no concern.
    DATA: model 3.5% | style Midfield (led 8% of runs) | runs in data 7 | last 3: 20 Aug Lingfield Flat 8f Standard 7/11; 18 Sep Wolverhampton Flat 7.2f Standard 7/8; 26 Nov Chelmsford (AW) Flat 7f Standard 9/12 fig 39
    DATA against: Best recent form figure 39, 10 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions; Aged 10, older than most of this field
- Harry Don't Bite (hrs_60395139) | 5yo G | 126lb | OR 45 | draw 12 | jockey Rose Dawes(3) | trainer Camilla Poulton (14d 0/0) | headgear - | last run 193 days | form 799670 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 290.00
    comment: Winless in his last six, with finishes of seventh, sixth, ninth, ninth and seventh before an unplaced latest run, and now back after 193 days off, so he is hard to fancy.
    DATA: model 1.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 25 Feb Lingfield Flat 7f Standard 6/7; 25 Mar Kempton Flat 8f Standard To Slow 7/9; 10 Jun Yarmouth Flat 8f Soft 10/10
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 45, 5 lb below field average; Last-run finishing speed -5.8% vs that field (faded); Poor recent finishing positions; Returns from a 193-day break

## 2:03 Lingfield (AW) | race_id rac_32308121196 | All-Weather Championship Handicap Stakes
Flat | Class 5 | 7f1y | going Standard | AW | 8 runners | rating band 0-75 | age 3yo+
DATA pace: Lone leader - This Farh is the only habitual front-runner and may be allowed an easy lead.
- On The Inlet (hrs_53240824) | 3yo G | 137lb | OR 77 | draw 1 | jockey Cieren Fallon | trainer James Owen (14d 6/40) | headgear - | last run 9 days | form 330401 | MARKET 39.5% | 09:00 median 2.25 | Matchbook 2.38
    comment: On The Inlet arrives in good heart, a winner last time out just nine days ago, and he has run over today's trip and going before. Carrying 137 lb from stall one, the main risk is a quick turnaround after that win, with unplaced runs two and four starts back.
    DATA: model 18.5% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 28 Sep Brighton Flat 8f Good To Firm 4/10; 5 Oct Pontefract Flat 8f Good 11/13; 11 Dec Southwell (AW) Flat 7f Standard 1/11 fig 75
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further
- Giorgio M (hrs_37276246) | 5yo G | 135lb | OR 75 | draw 5 | jockey Billy Loughnane | trainer Mark Loughnane (14d 2/22) | headgear tp | last run 27 days | form 779112 | MARKET 16.4% | 09:00 median 5.00 | Matchbook 6.20
    comment: Giorgio M arrives in fine fettle, second last time out and a winner two starts back, with another win three starts back, and he has run over today's trip and going before.
    DATA: model 21.0% | style Midfield (led 29% of runs) | runs in data 12 | last 3: 16 Nov Wolverhampton (AW) Flat 7f Standard 1/11 fig 72; 21 Nov Lingfield (AW) Flat 6f Standard 1/10 fig 67; 23 Nov Wolverhampton (AW) Flat 7f Standard 2/11 fig 66
    DATA for: Has won at this trip or further; Good recent finishing positions
- Port Road (hrs_40819541) | 5yo G | 132lb | OR 72 | draw 8 | jockey Paddy Bradley | trainer Simon Dow (14d 0/9) | headgear - | last run 17 days | form 463583 | MARKET 13.4% | 09:00 median 6.50 | Matchbook 7.20
    comment: The risk is a winless record in his last six starts, with an eighth two starts back.
    DATA: model 6.0% | style Held up (led 5% of runs) | runs in data 11 | last 3: 14 Oct Kempton (AW) Flat 8f Standard / Slow 5/10 fig 74; 26 Oct Kempton (AW) Flat 7f Standard / Slow 8/12 fig 69; 3 Dec Chelmsford (AW) Flat 7f Standard 3/10 fig 72
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Course: hold-up horses have won 0.7× their fair share at 7f here
- Mister Mojito (hrs_35257866) | 5yo G | 135lb | OR 75 | draw 6 | jockey Jack Callan | trainer T. J. Kent (14d 1/2) | headgear t | last run 28 days | form 621315 | MARKET 13.3% | 09:00 median 6.50 | Matchbook 7.20
    comment: The risk is a fifth last time out, and he returns after 28 days carrying 135 lb from stall six.
    DATA: model 17.2% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 15 Aug Newmarket Flat 7f Good To Firm 3/6; 4 Nov Kempton (AW) Flat 7f Standard / Slow 1/11 fig 79; 22 Nov Lingfield (AW) Flat 7f Standard 5/11 fig 70
    DATA for: Best recent form figure 79, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Arantes Nascimento (hrs_36588559) | 5yo G | 133lb | OR 73 | draw 7 | jockey James Glennon(7) | trainer Michael Attwater (14d 0/17) | headgear - | last run 28 days | form 266572 | MARKET 7.1% | 09:00 median 12.00 | Matchbook 14.50
    comment: Yet to win in his last six, but that is the only quibble.
    DATA: model 12.2% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 7 Oct Kempton Flat 7f Standard To Slow 5/8; 22 Oct Newmarket Flat 7f Soft 7/12 fig 69; 22 Nov Lingfield (AW) Flat 7f Standard 2/11 fig 69
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 17 runs, last 14 days
- This Farh (hrs_43508444) | 4yo G | 135lb | OR 75 | draw 3 | jockey Jude Maher(7) | trainer David Loughnane (14d 4/17) | headgear p | last run 13 days | form 566619 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 21.00
    comment: This Farh was beaten into ninth last time out and has finished sixth in three of his other recent runs, so he is hard to fancy, though he did win two starts back and has run over today's trip and going before.
    DATA: model 11.6% | style Leader (led 79% of runs) | runs in data 13 | last 3: 5 Nov Chelmsford (AW) Flat 7.5f Standard 6/11 fig 69; 22 Nov Lingfield (AW) Flat 7f Standard 1/11 fig 71; 7 Dec Wolverhampton (AW) Flat 7f Standard 9/11 fig 66
    DATA for: Trainer 24% wins (4/17), last 14 days; Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -2.2% vs that field (faded)
- Phoenix Moon (hrs_33790281) | 5yo M | 124lb | OR 64 | draw 4 | jockey George Bass | trainer Denis Coakley (14d 0/1) | headgear - | last run 29 days | form 886124 | MARKET 3.3% | 09:00 median 26.00 | Matchbook 32.00
    comment: Carrying 124 lb from stall four, she looks to have plenty to find.
    DATA: model 7.8% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 2 Oct Wolverhampton Flat 6.1f Standard 1/10; 4 Nov Kempton (AW) Flat 6f Standard / Slow 2/7 fig 67; 21 Nov Lingfield (AW) Flat 6f Standard 4/10 fig 63
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 67, 4 lb below field average; Official rating 64, 9 lb below field average
- Uniting (hrs_50590351) | 4yo G | 132lb | OR 72 | draw 2 | jockey Jack Dace(5) | trainer Luke Dace (14d 0/3) | headgear hp | last run 20 days | form 932000 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 70.00
    comment: Uniting is yet to win in his last six, with three unplaced runs since a second four starts back and a third five starts back, but he has run over today's trip and going and is fresh enough after 20 days off.
    DATA: model 5.7% | style Held up (led 5% of runs) | runs in data 7 | last 3: 26 Oct Kempton (AW) Flat 8f Standard / Slow 12/13 fig 58; 18 Nov Kempton (AW) Flat 7f Standard / Slow 10/12 fig 63; 30 Nov Kempton (AW) Flat 8f Standard / Slow 10/11 fig 62
    DATA against: Best recent form figure 63, 8 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions; Course: hold-up horses have won 0.7× their fair share at 7f here

## 2:33 Lingfield (AW) | race_id rac_32308123133 | AWC Trials Day - Lingfield 2nd Jan 2027 Handicap Stakes
Flat | Class 6 | 1m1y | going Standard | AW | 6 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- San Juanito (hrs_47162094) | 4yo G | 138lb | OR 67 | draw 5 | jockey Callum Shepherd | trainer Mike Murphy (14d 2/6) | headgear p | last run 8 days | form 821021 | MARKET 31.7% | 09:00 median 2.88 | Matchbook 3.00
    comment: San Juanito arrives in cracking nick, a winner last time out and a second two starts back, with two wins in his last six and just eight days since that success.
    DATA: model 27.3% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 20 Nov Wolverhampton (AW) Flat 9.5f Standard 10/12 fig 52; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 2/12 fig 66; 12 Dec Wolverhampton (AW) Flat 8.5f Standard 1/7 fig 73
    DATA for: Best recent form figure 73, 8 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Trainer 33% wins (2/6), last 14 days; Has won at this trip or further; Good recent finishing positions
- Cixi (hrs_57102829) | 3yo F | 135lb | OR 65 | draw 3 | jockey Hector Crouch | trainer Jim Boyle (14d 1/13) | headgear - | last run 10 days | form 763571 | MARKET 27.2% | 09:00 median 3.25 | Matchbook 3.55
    comment: The risk is a patchy record before that win, with a seventh and a fifth in the three runs prior, and 135 lb to carry from stall three.
    DATA: model 23.6% | style Held up (led 3% of runs) | runs in data 9 | last 3: 7 Oct Kempton Flat 7f Standard To Slow 5/14; 22 Nov Lingfield (AW) Flat 8f Standard 7/9 fig 56; 10 Dec Chelmsford (AW) Flat 7.5f Standard 1/14 fig 70
    DATA for: Best recent form figure 70, 5 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Under The Sun (hrs_35767599) | 5yo G | 130lb | OR 59 | draw 4 | jockey Luke Morris | trainer James Owen (14d 6/40) | headgear tv | last run 8 days | form 355526 | MARKET 18.1% | 09:00 median 5.00 | Matchbook 5.30
    comment: Winless in his last six, Under The Sun was sixth last time out and has finished fifth three times in that spell, so he is hard to fancy, though a second two starts back and a third six starts back show some ability. He has run over today's trip and going and is back quickly after eight days.
    DATA: model 14.6% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 27 Nov Southwell (AW) Flat 8f Standard 5/13 fig 58; 3 Dec Southwell (AW) Flat 8f Standard 2/9 fig 64; 12 Dec Wolverhampton (AW) Flat 9.5f Standard 6/7 fig 52
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
- Yehudi (hrs_41662271) | 4yo G | 134lb | OR 63 | draw 1 | jockey Billy Loughnane | trainer Mark Loughnane (14d 2/22) | headgear tv | last run 8 days | form 131644 | MARKET 16.9% | 09:00 median 5.00 | Matchbook 6.00
    comment: Yehudi has won two of his last six, including a win four starts back, and he's fresh from a fourth last time out just eight days ago, with experience of today's trip and going.
    DATA: model 17.8% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 16 Nov Wolverhampton (AW) Flat 8.5f Standard 6/12 fig 60; 23 Nov Wolverhampton (AW) Flat 7f Standard 4/11 fig 62; 12 Dec Wolverhampton (AW) Flat 8.5f Standard 4/7 fig 60
    DATA for: Has won at this trip or further
- Zipwire (hrs_53504283) | 3yo G | 131lb | OR 61 | draw 2 | jockey Seamus Cronin(3) | trainer J. S. Moore (14d 1/11) | headgear p | last run 8 days | form 654367 | MARKET 5.3% | 09:00 median 17.00 | Matchbook 18.00
    comment: The main risk is a winless recent spell, ending with a seventh last time out and a sixth before that.
    DATA: model 13.6% | style Held up (led 3% of runs) | runs in data 11 | last 3: 7 Sep Wolverhampton Flat 9.5f Standard 6/11; 26 Oct Hereford Hurdle 16f Good To Firm 5/8; 12 Dec Wolverhampton (AW) Flat 8.5f Standard 7/9 fig 56
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 56, 9 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Dancing Terror (hrs_46384086) | 4yo G | 131lb | OR 60 | draw 6 | jockey William Carson | trainer Stephanie Cassidy (14d 0/4) | headgear - | last run 138 days | form 2-0060 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 160.00
    comment: Dancing Terror is hard to fancy, unplaced in three of his last five and a sixth two starts back, now returning after 138 days off.
    DATA: model 3.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 8 Apr Kempton Flat 7f Standard To Slow 12/12; 28 Apr Yarmouth Flat 7f Good 6/6; 4 Aug Lingfield Flat 7f Standard 11/11
    DATA against: Last-run finishing speed -8.0% vs that field (faded); Poor recent finishing positions; Returns from a 138-day break

## 3:03 Lingfield (AW) | race_id rac_32308125070 | Midnite Built Different Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 1m2f | going Standard | AW | 7 runners | rating band 0-85 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Duke's Command (hrs_36738786) | 5yo G | 138lb | OR 85 | draw 3 | jockey Billy Loughnane | trainer David O'Meara (14d 1/14) | headgear - | last run 6 days | form 836524 | MARKET 27.3% | 09:00 median 3.25 | Matchbook 3.50 | CHECK (skip line 3.09)
    comment: The risk is that he's yet to win in his last six starts, so he must prove he can finish the job from stall three off 138 lb.
    DATA: model 24.0% | style Held up (led 5% of runs) | runs in data 11 | last 3: 19 Oct Southwell (AW) Flat 8f Standard 5/11 fig 86; 22 Nov Lingfield (AW) Flat 10f Standard 2/8 fig 81; 14 Dec Lingfield (AW) Flat 10f Standard 4/6 fig 78
    DATA for: Best recent form figure 86, 8 lb above field average
    DATA against: Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Crossbar (hrs_52055038) | 3yo G | 134lb | OR 83 | draw 6 | jockey Hector Crouch | trainer Clive Cox (14d 0/9) | headgear - | last run 20 days | form 13523 | MARKET 25.4% | 09:00 median 3.50 | Matchbook 3.75
    comment: Crossbar arrives in solid nick, third last time out and second the run before, and he's fresh enough after 20 days off.
    DATA: model 24.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 23 Sep Kempton Flat 7f Standard To Slow 5/13; 26 Oct Kempton (AW) Flat 8f Standard / Slow 2/13 fig 83; 30 Nov Kempton (AW) Flat 8f Standard / Slow 3/11 fig 81
    DATA for: Best recent form figure 83, 5 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- King's Code (hrs_31069213) | 6yo G | 140lb | OR 87 | draw 4 | jockey Kieran Shoemark | trainer David Evans (14d 1/12) | headgear v | last run 25 days | form 888739 | MARKET 18.3% | 09:00 median 4.50 | Matchbook 5.50
    comment: Winless in his last six and beaten when ninth last time, King's Code does have a third two starts back, and he has run over today's trip and going before.
    DATA: model 10.9% | style Prominent (led 23% of runs) | runs in data 15 | last 3: 19 Sep Newbury Flat 10f Good To Firm 7/11; 6 Oct Leicester Flat 11.8f Good To Firm 3/5; 25 Nov Kempton (AW) Flat 11f Standard / Slow 9/14 fig 82
    DATA for: Official rating 87, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average
- Caledonian (hrs_43228864) | 4yo G | 126lb | OR 73 | draw 5 | jockey Callum Shepherd | trainer David Simcock (14d 1/13) | headgear - | last run 11 days | form 551361 | MARKET 10.1% | 09:00 median 9.00 | Matchbook 9.40
    comment: Caledonian won last time out, 11 days ago, and has run over today's trip and going, but a sixth two starts back and a fifth six starts back show inconsistency.
    DATA: model 12.2% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 22 Nov Lingfield (AW) Flat 10f Standard 3/8 fig 67; 26 Nov Chelmsford (AW) Flat 10f Standard 6/10 fig 66; 9 Dec Lingfield (AW) Flat 10f Standard 1/12 fig 73
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 73, 5 lb below field average; Official rating 73, 8 lb below field average
- Fallacious Promise (hrs_58133565) | 3yo G | 129lb | OR 78 | draw 2 | jockey Luke Morris | trainer John Butler (14d 2/23) | headgear - | last run 29 days | form 211681 | MARKET 10.1% | 09:00 median 8.00 | Matchbook 10.50
    comment: Fallacious Promise won last time out and has won three of his last six, with a second six starts back, so the form is hardly poor, and he has run over today's trip and going.
    DATA: model 9.5% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 4 Sep Kempton Flat 8f Standard To Slow 6/7; 26 Oct Kempton (AW) Flat 8f Standard / Slow 8/13 fig 73; 21 Nov Lingfield (AW) Flat 10f Standard 1/12 fig 74
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 74, 4 lb below field average
- Rogue Encore (hrs_36234499) | 5yo G | 130lb | OR 77 | draw 7 | jockey Edward Greatrex | trainer Ian Williams (14d 2/24) | headgear - | last run 65 days | form 509065 | MARKET 5.4% | 09:00 median 17.00 | Matchbook 17.50
    comment: The risk is a poor recent book, with a fifth last time out and a 65-day absence, yet he's winless in his last six.
    DATA: model 8.6% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 3 Apr Newcastle Flat 8f Standard 14/14; 25 Jul Newcastle Flat 8f Standard To Slow 6/14; 16 Oct Newcastle (AW) Flat 8f Standard 5/9 fig 74
    DATA against: Best recent form figure 74, 4 lb below field average
- Bintaziza (hrs_63742140) | 3yo F | 134lb | OR 83 | draw 1 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/11) | headgear - | last run 47 days | form 114035 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 36.00
    comment: The main risk is a 47-day absence after a fifth last time out, while she carries 134 lb from stall one.
    DATA: model 10.0% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 19 Jun Ascot Flat 8f Good To Firm 19/30; 2 Oct Wolverhampton Flat 8.6f Standard 3/4; 3 Nov Wolverhampton (AW) Flat 8.5f Standard 5/6 fig 76
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)

## 3:33 Lingfield (AW) | race_id rac_32308127007 | Make The Move To Midnite Handicap Stakes
Flat | Class 6 | 1m2f | going Standard | AW | 14 runners | rating band 0-65 | age 3yo+
DATA pace: Lone leader - Bobacious is the only habitual front-runner and may be allowed an easy lead.
- Oppenheimer (hrs_54842515) | 3yo G | 136lb | OR 63 | draw 12 | jockey Marco Ghiani | trainer James Owen (14d 6/40) | headgear - | last run 17 days | form 031144 | MARKET 29.5% | 09:00 median 2.75 | Matchbook 3.00
    comment: Oppenheimer won three and four starts back before two fourths since, and he's fit enough after 17 days, having run over today's trip and going before.
    DATA: model 11.0% | style Prominent (led 8% of runs) | runs in data 10 | last 3: 3 Nov Wolverhampton (AW) Flat 7f Standard 1/11 fig 58; 21 Nov Newcastle (AW) Flat 8f Standard 4/13 fig 60; 3 Dec Chelmsford (AW) Flat 10f Standard 4/5 fig 52
    DATA for: Best recent form figure 60, 6 lb above field average
- Somkiyr (hrs_58380301) | 5yo G | 139lb | OR 64 | draw 11 | jockey Rhys Clutterbuck | trainer Andy Irvine (14d 0/8) | headgear b | last run 19 days | form 886042 | MARKET 10.2% | 09:00 median 7.00 | Matchbook 9.80
    comment: Somkiyr arrives in his best form for a while after a second last time out, just 19 days ago, and has run over today's trip and going before.
    DATA: model 10.4% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 4 Nov Nottingham Flat 8.5f Soft 13/15; 21 Nov Lingfield (AW) Flat 12f Standard 4/12 fig 62; 1 Dec Kempton (AW) Flat 11f Standard / Slow 2/13 fig 67
    DATA for: Best recent form figure 67, 13 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Crimson Rambler (hrs_55916203) | 3yo G | 134lb | OR 61 | draw 10 | jockey Callum Shepherd | trainer Matt Crawley (14d 0/1) | headgear b | last run 46 days | form 255365 | MARKET 8.0% | 09:00 median 10.00 | Matchbook 11.50
    comment: Crimson Rambler has been consistent without a win, finishing fifth last time out, and a third three starts back is his best recent effort bar a second six starts back. He has run over today's trip and going, but 46 days off and 134 lb from stall 10 leave him a mid-pack proposition.
    DATA: model 10.6% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 1 Oct Nottingham Flat 10.2f Good 3/14; 20 Oct Yarmouth Flat 10f Soft 6/15 fig 61; 4 Nov Nottingham Flat 8.5f Soft 5/15 fig 54
    DATA for: Best recent form figure 61, 7 lb above field average; Last-run finishing speed +5.8% vs that field (finished strongly)
- Senor Campanaro (hrs_55634292) | 3yo G | 135lb | OR 62 | draw 9 | jockey Luke Morris | trainer David Killahena & Graeme McPherson (14d 0/8) | headgear - | last run 16 days | form -08296 | MARKET 6.9% | 09:00 median 11.00 | Matchbook 14.00
    DATA: model 6.3% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 17 Jun Ffos Las Flat 7.4f Soft 2/7; 7 Oct Kempton Flat 7f Standard To Slow 9/14; 4 Dec Newcastle (AW) Flat 10f Standard 6/14 fig 59
    DATA for: Best recent form figure 59, 5 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Don Pablo Colina (hrs_58843421) | 3yo G | 134lb | OR 61 | draw 8 | jockey Kieran Shoemark | trainer George Baker (14d 1/9) | headgear - | last run 35 days | form 56834 | MARKET 6.8% | 09:00 median 11.00 | Matchbook 13.50
    comment: Fourth last time out and a third two starts back show Don Pablo Colina is in decent nick, and he has run over today's trip and going, but he is winless in his last five and carries 134 lb after 35 days off.
    DATA: model 5.4% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 9 Jul Epsom Downs Flat 10.1f Good To Firm 3/7; 22 Jul Lingfield Flat 10f Good To Firm 4/4; 15 Nov Fontwell Hurdle 17.5f Soft PU/10
- Golden Circet (hrs_35650167) | 6yo G | 137lb | OR 62 | draw 5 | jockey Finley Marsh | trainer Jim & Suzi Best (14d 1/10) | headgear - | last run 51 days | form 568850 | MARKET 6.7% | 09:00 median 12.00 | Matchbook 14.00
    comment: The risk is a form line of fifth, eighth, eighth and unplaced last time, plus 51 days off.
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 13 | last 3: 23 Sep Kempton Flat 11f Standard To Slow 8/8; 5 Oct Kempton Flat 12f Standard To Slow 5/10; 30 Oct Newmarket Flat 9f Good To Soft 12/14 fig 42
    DATA against: Best recent form figure 42, 12 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights)
- Platinum Prince (hrs_20077435) | 9yo G | 136lb | OR 61 | draw 6 | jockey Jason Watson | trainer Jamie Moore & Josh Moore (14d 3/26) | headgear b | last run 59 days | form 545247 | MARKET 6.5% | 09:00 median 11.00 | Matchbook 16.00
    DATA: model 15.2% | style Held up (led 5% of runs) | runs in data 7 | last 3: 8 Sep Goodwood Flat 9.9f Soft 2/10; 15 Oct Brighton Flat 8f Good 4/14 fig 68; 22 Oct Newmarket Flat 8f Soft 7/13 fig 66
    DATA for: Best recent form figure 68, 14 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Last-run finishing speed +2.5% vs that field (finished strongly)
    DATA against: Aged 9, older than most of this field
- Star of Dubai (hrs_47192159) | 4yo F | 138lb | OR 63 | draw 14 | jockey Billy Loughnane | trainer Denis Coakley (14d 0/1) | headgear - | last run 25 days | form 6-9500 | MARKET 5.4% | 09:00 median 13.00 | Matchbook 19.00
    comment: Winless in her last five, Star of Dubai was unplaced last time out and again two starts back, though a fifth three starts back shows she can get closer, and she has run over today's trip and going before.
    DATA: model 4.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 27 Jul Windsor Flat 8.1f Good To Firm 5/8; 28 Aug Goodwood Flat 9.9f Good To Firm 12/12; 25 Nov Kempton (AW) Flat 11f Standard / Slow 10/11 fig 50
    DATA against: Best recent form figure 50, 4 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights)
- Freda (hrs_55454112) | 4yo F | 140lb | OR 65 | draw 7 | jockey Paddy Bradley | trainer Pat Phelan (14d 0/6) | headgear - | last run 72 days | form 615459 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 18.00
    comment: The main risk is a 72-day absence and a disappointing latest effort.
    DATA: model 9.6% | style Midfield (led 8% of runs) | runs in data 8 | last 3: 9 Sep Kempton Flat 8f Standard To Slow 4/13; 23 Sep Kempton Flat 8f Standard To Slow 5/10; 9 Oct Kempton Flat 8f Standard To Slow 9/10
    DATA for: Official rating 65, 5 lb above field average
    DATA against: Carries 6 lb more than average
- John Harrison (hrs_57316462) | 3yo G | 133lb | OR 60 | draw 2 | jockey Sean Levey | trainer Alan King (14d 1/21) | headgear v (1st time) | last run 27 days | form 433399 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 20.00
    comment: John Harrison has finished ninth in each of his last two runs, which is hard to ignore, and his yard is cold at 1/21 over the last fortnight. In his favour, he has run over today's trip and going, and was third three starts back, with 27 days since his last outing.
    DATA: model 7.6% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 21 Sep Wolverhampton Flat 9.5f Standard 9/11; 20 Oct Yarmouth Flat 10f Soft 9/15 fig 57; 23 Nov Kempton Hurdle 16f Good 8/10
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions
- Adores (hrs_58843442) | 3yo F | 126lb | OR 53 | draw 4 | jockey Cieren Fallon | trainer Roger Teal (14d 2/14) | headgear - | last run 195 days | form 70-495 | MARKET 4.8% | 09:00 median 13.00 | Matchbook 25.00
    comment: Winless in her last five and off a 195-day break, Adores is hard to fancy, with a fourth three starts back the best of recent efforts and a ninth two starts back.
    DATA: model 4.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 Apr Lingfield Flat 8f Standard 4/12; 23 May Windsor Flat 11.4f Good To Firm 9/14; 8 Jun Leicester Flat 10f Good 5/7
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 53, 7 lb below field average; Returns from a 195-day break
- Bobacious (hrs_37686880) | 6yo G | 137lb | OR 62 | draw 13 | jockey Ashley Lewis(3) | trainer Mark Hoad (14d 0/2) | headgear - | last run 46 days | form 651769 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 46.00
    comment: Bobacious has a win four starts back but has since finished a seventh, a sixth, then a ninth last time out, and returns after 46 days.
    DATA: model 4.9% | style Leader (led 72% of runs) | runs in data 8 | last 3: 24 Aug Brighton Flat 9.9f Good To Firm 7/7; 10 Sep Epsom Downs Flat 10.1f Good To Soft 6/9; 4 Nov Kempton (AW) Flat 8f Standard / Slow 9/13 fig 45
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Best recent form figure 45, 9 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Last-run finishing speed -2.7% vs that field (faded); Poor recent finishing positions
- Wind Summer (hrs_56961807) | 3yo G | 131lb | OR 58 | draw 3 | jockey Jack Dace(5) | trainer Luke Dace (14d 0/3) | headgear - | last run 11 days | form 140007 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 90.00
    comment: Wind Summer is hard to fancy, having finished seventh last time out and unplaced in the three runs before that, with his only win six starts back.
    DATA: model 4.2% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 4 Nov Kempton (AW) Flat 7f Standard / Slow 11/11 fig 28; 21 Nov Lingfield (AW) Flat 8f Standard 10/11 fig 51; 9 Dec Lingfield (AW) Flat 10f Standard 7/12 fig 55
    DATA against: Poor recent finishing positions
- Phidias Ovation (hrs_57654121) | 4yo G | 121lb | OR 44 | draw 1 | jockey David Egan | trainer David Flood (14d 0/5) | headgear t | last run 18 days | form 070007 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 120.00
    comment: Phidias Ovation is winless in his last six, finishing seventh last time out and unplaced in the other recent runs bar a seventh five starts back, so he is hard to fancy.
    DATA: model 0.8% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 18 Aug Roscommon Flat 10.4f Good To Yielding 10/10; 27 Aug Navan Flat 14f Good 22/22; 2 Dec Southwell (AW) Flat 7f Standard 7/11 fig 32
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 32, 22 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 44, 16 lb below field average; Poor recent finishing positions
