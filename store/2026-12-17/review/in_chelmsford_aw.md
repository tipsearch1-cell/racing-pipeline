# Card review packet: Chelmsford (AW), 2026-12-17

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


## 5:00 Chelmsford (AW) | race_id rac_32307799654 | All-Weather Championships Nursery Handicap Stakes
Flat | Class 5 | 0m5f0y | going Standard | AW | 4 runners | rating band 0-75 | age 2yo
DATA pace: Lone leader - Urumita is the only habitual front-runner and may be allowed an easy lead.
- Urumita (hrs_17391345699) | 2yo F | 135lb | OR 75 | draw 3 | jockey Sean Levey | trainer Richard Hannon (14d 3/17) | headgear - | last run 10 days | form 452132 | MARKET 43.3% | 09:00 median 2.10 | Matchbook 2.28
    comment: Urumita arrives in cracking nick, second last time out, a third two starts back, and a winner three starts back, and she's fresh from a run just 10 days ago.
    DATA: model 43.5% | style Leader (led 54% of runs) | runs in data 6 | last 3: 8 Oct Bath Flat 5f Good 1/7; 17 Nov Southwell (AW) Flat 5f Standard 3/5 fig 71; 7 Dec Lingfield (AW) Flat 5f Standard 2/7 fig 73
    DATA for: Best recent form figure 73, 4 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Terry O (hrs_63809487) | 2yo G | 130lb | OR 70 | draw 4 | jockey Tom Eaves | trainer Jim & Suzi Best (14d 0/7) | headgear - | last run 17 days | form 45321 | MARKET 22.3% | 09:00 median 4.00 | Matchbook 4.40
    comment: Terry O arrives fresh from a win last time out, following a second two starts back and a third three starts back, and he has run over today's trip and on this going before. Seventeen days since his last run suits, but carrying 130 lb he looks vulnerable.
    DATA: model 22.1% | style Unknown | runs in data 5 | last 3: 29 May Brighton Flat 6f Good To Firm 3/5; 2 Nov Chelmsford (AW) Flat 6f Standard 2/12 fig 67; 30 Nov Wolverhampton (AW) Flat 6f Standard 1/9 fig 55
    DATA for: Has won at this trip or further; Good recent finishing positions
- Quantum Swift (hrs_63422723) | 2yo F | 130lb | OR 70 | draw 2 | jockey Clifford Lee | trainer Richard Hannon (14d 3/17) | headgear - | last run 155 days | form 25413 | MARKET 18.0% | 09:00 median 5.00 | Matchbook 5.50
    comment: The main risk is a 155-day absence, so fitness is a question.
    DATA: model 17.8% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 9 May Leicester Flat 5f Good To Firm 4/10; 8 Jul Chepstow Flat 6.1f Good To Firm 1/7; 15 Jul Lingfield Flat 6f Good To Firm 3/5
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 155-day break
- Naval Cop (hrs_62169464) | 2yo F | 127lb | OR 67 | draw 1 | jockey Marco Ghiani | trainer Dylan Cunha (14d 1/14) | headgear - | last run 10 days | form 137016 | MARKET 16.4% | 09:00 median 5.50 | Matchbook 6.20
    comment: Naval Cop is a dangerous filly, a winner two starts back and six starts back, and she's fit after just 10 days off, having run over today's trip and going before.
    DATA: model 16.7% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 15 Oct Southwell (AW) Flat 5f Standard 10/12 fig 48; 24 Nov Lingfield (AW) Flat 5f Standard 1/10 fig 66; 7 Dec Lingfield (AW) Flat 5f Standard 6/7 fig 58
    DATA for: Has won at this trip or further

## 5:30 Chelmsford (AW) | race_id rac_32307801591 | AWC Finals Day At Newcastle 26th March EBF "Confined" Novice Stakes (For Horses Which Have Not Run More Than Three Times) (GBB Race)
Flat | Class 3 | 1m0f0y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Shiyam (hrs_64938048) | 2yo C | 130lb | OR - | draw 6 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/12) | headgear - | last run 203 days | form 2 | MARKET 51.2% | 09:00 median 1.67 | Matchbook 1.82
    DATA: model 14.4% | style Unknown | runs in data 1 | last 3: 28 May Yarmouth Flat 7f Good To Firm 2/5
    DATA for: Trainer 33% wins (4/12), last 14 days; Last-run finishing speed +2.0% vs that field (finished strongly)
    DATA against: Returns from a 203-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Berkshire Dream (hrs_17392038251) | 2yo C | 134lb | OR 77 | draw 5 | jockey Jason Watson | trainer Andrew Balding (14d 8/34) | headgear t | last run 42 days | form 81 | MARKET 18.8% | 09:00 median 4.33 | Matchbook 5.10
    DATA: model 19.4% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 10 Sep Lingfield Flat 6f Standard 8/10; 5 Nov Chelmsford (AW) Flat 7.5f Standard 1/12 fig 60
    DATA for: Best recent form figure 60, 13 lb above field average; Trainer 24% wins (8/34), last 14 days; Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Frankenstyne (hrs_17395808696) | 2yo G | 130lb | OR - | draw 4 | jockey George Bass | trainer Jack Channon (14d 0/4) | headgear - | last run 25 days | form 7 | MARKET 13.0% | 09:00 median 6.00 | Matchbook 8.00
    DATA: model 10.8% | style Unknown | runs in data 1 | last 3: 22 Nov Lingfield (AW) Flat 8f Standard 7/11 fig 49
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Third Chapter (hrs_17395649117) | 2yo C | 130lb | OR - | draw 3 | jockey Hector Crouch | trainer William Haggas (14d 4/11) | headgear - | last run 28 days | form 5 | MARKET 6.5% | 09:00 median 12.00 | Matchbook 15.50
    DATA: model 9.8% | style Unknown | runs in data 1 | last 3: 19 Nov Newcastle (AW) Flat 7f Standard 5/7 fig 40
    DATA for: Trainer 36% wins (4/11), last 14 days
    DATA against: Best recent form figure 40, 7 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Synchronistic (hrs_17396215466) | 2yo G | 130lb | OR - | draw 8 | jockey Sean Levey | trainer Richard Hannon (14d 3/17) | headgear - | last run 17 days | form 6 | MARKET 5.8% | 09:00 median 12.00 | Matchbook 20.00
    DATA: model 14.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 6/14 fig 53
    DATA for: Best recent form figure 53, 6 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Savingprivateparry (hrs_17390694867) | 2yo C | 130lb | OR - | draw 9 | jockey Jack Doughty | trainer Peter Chapple-Hyam (14d 0/0) | headgear - | last run 91 days | form 57 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 100.00
    DATA: model 6.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 Aug Newmarket Flat 7f Good To Firm 5/11; 17 Sep Yarmouth Flat 9.1f Good 7/9
    DATA against: Returns from a 91-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Simply George (hrs_17395458248) | 2yo C | 130lb | OR - | draw 1 | jockey Marco Ghiani | trainer Marco Botti (14d 4/14) | headgear - | last run 14 days | form 97 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 85.00
    DATA: model 7.5% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 16 Nov Wolverhampton (AW) Flat 8.5f Standard 9/9 fig 43; 3 Dec Southwell (AW) Flat 8f Standard 7/11 fig 40
    DATA for: Trainer 29% wins (4/14), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Haunting (hrs_17396213380) | 2yo C | 130lb | OR - | draw 7 | jockey David Egan | trainer Richard Hughes (14d 3/7) | headgear - | last run 17 days | form 0 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 230.00
    DATA: model 8.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 11/14 fig 35
    DATA for: Trainer 43% wins (3/7), last 14 days
    DATA against: Best recent form figure 35, 12 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Global Twilight (hrs_17395548989) | 2yo G | 130lb | OR - | draw 2 | jockey Paddy Bradley | trainer Charlie Fellowes (14d 1/4) | headgear - | last run 22 days | form 07 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 240.00
    DATA: model 8.8% | style Held up (led 8% of runs) | runs in data 2 | last 3: 18 Nov Kempton (AW) Flat 8f Standard / Slow 12/14 fig 43; 25 Nov Newcastle (AW) Flat 8f Standard 7/12 fig 46
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 6:00 Chelmsford (AW) | race_id rac_32307803528 | AWC Season 14 Restricted Novice Stakes (For Horses In Bands B, C And D) (GBB Race)
Flat | Class 4 | 0m7f0y | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Even - Two likely leaders (Solar Major, Son of Vega). A fair, even gallop is most likely.
- Ezz Al Leith (hrs_17396122639) | 2yo G | 137lb | OR - | draw 2 | jockey Clifford Lee | trainer K. R. Burke (14d 2/8) | headgear - | last run 20 days | form 1 | MARKET 54.6% | 09:00 median 1.50 | Matchbook 1.57
    DATA: model 22.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 27 Nov Southwell (AW) Flat 7f Standard 1/9 fig 69
    DATA for: Best recent form figure 69, 16 lb above field average; Trainer 25% wins (2/8), last 14 days; Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Solar Major (hrs_17390465407) | 2yo G | 134lb | OR - | draw 10 | jockey Lewis Edmunds | trainer Roger Teal (14d 2/12) | headgear b | last run 91 days | form 1 | MARKET 16.5% | 09:00 median 4.50 | Matchbook 5.90
    DATA: model 17.3% | style Leader (led 57% of runs) | runs in data 1 | last 3: 17 Sep Southwell Flat 7.1f Standard 1/11
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 91-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Milky Way Kid (hrs_17397018576) | 2yo C | 127lb | OR - | draw 7 | jockey Marco Ghiani | trainer Marco Botti (14d 4/14) | headgear - | last run - days | form - | MARKET 14.9% | 09:00 median 5.00 | Matchbook 6.60
    DATA: model 7.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 29% wins (4/14), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Good Bye Girl (hrs_17395550032) | 2yo F | 125lb | OR - | draw 1 | jockey Jack Callan | trainer George Boughey (14d 2/16) | headgear - | last run 24 days | form 5 | MARKET 3.3% | 09:00 median 19.00 | Matchbook 42.00
    DATA: model 11.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 23 Nov Newcastle (AW) Flat 7f Standard 5/11 fig 48
    DATA against: Best recent form figure 48, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Son of Vega (hrs_17393191809) | 2yo C | 130lb | OR - | draw 5 | jockey Hector Crouch | trainer David Simcock (14d 1/12) | headgear h | last run 23 days | form 66 | MARKET 3.1% | 09:00 median 21.00 | Matchbook 38.00
    DATA: model 8.5% | style Leader (led 57% of runs) | runs in data 2 | last 3: 3 Oct Southwell Flat 7.1f Standard 6/10; 24 Nov Wolverhampton (AW) Flat 8.5f Standard 6/9 fig 56
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Voyager One (hrs_17391088078) | 2yo F | 122lb | OR - | draw 9 | jockey David Egan | trainer Michael Bell (14d 0/3) | headgear - | last run 103 days | form 54 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 44.00
    DATA: model 5.6% | style Unknown | runs in data 2 | last 3: 20 Aug Newmarket Flat 8f Good To Firm 5/6; 5 Sep Thirsk Flat 6f Good To Soft 4/13
    DATA against: Returns from a 103-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Chedi (hrs_17389279516) | 2yo C | 130lb | OR - | draw 6 | jockey Paddy Bradley | trainer Charlie Fellowes (14d 1/4) | headgear - | last run - days | form - | MARKET 2.4% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 7.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- True Knight (hrs_17394122165) | 2yo G | 130lb | OR - | draw 4 | jockey Edward Greatrex | trainer Ed Dunlop (14d 2/5) | headgear - | last run 23 days | form 78 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 4.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 22 Oct Newmarket Flat 8f Soft 7/9 fig 33; 24 Nov Wolverhampton (AW) Flat 8.5f Standard 8/8 fig 40
    DATA for: Trainer 40% wins (2/5), last 14 days
    DATA against: Best recent form figure 40, 13 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Sir Digsby (hrs_17397019619) | 2yo G | 124lb | OR - | draw 8 | jockey Oliver Carmichael(5) | trainer Stephanie Cassidy (14d 0/2) | headgear - | last run - days | form - | MARKET 0.9% | 09:00 median 81.00 | Matchbook 230.00
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Rosewood Boy (hrs_17396639967) | 2yo G | 124lb | OR - | draw 3 | jockey Kieran O'Neill | trainer Christine Dunnett (14d 0/1) | headgear - | last run 9 days | form 7 | MARKET 0.6% | 09:00 median 126.00 | Matchbook 360.00
    DATA: model 6.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Dec Southwell (AW) Flat 8f Standard 7/7
    DATA against: Last-run finishing speed -10.9% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 6:30 Chelmsford (AW) | race_id rac_32307805465 | Chelmsford Now Included In ARC £1M Bonus Handicap Stakes
Flat | Class 4 | 0m7f0y | going Standard | AW | 8 runners | rating band 0-80 | age 3yo+
DATA pace: Lone leader - Bell Shot is the only habitual front-runner and may be allowed an easy lead.
- El Presidente (hrs_65451645) | 3yo G | 136lb | OR 81 | draw 2 | jockey Rhys Clutterbuck | trainer Jamie Moore & Josh Moore (14d 6/28) | headgear - | last run 14 days | form 421 | MARKET 22.9% | 09:00 median 3.50 | Matchbook 4.30 | CHECK (skip line 3.32)
    comment: El Presidente won last time out and was second two starts back, so the form reads well and he is fresh enough after 14 days, having run over today's trip and going.
    DATA: model 36.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 8 Jun Windsor Flat 8.1f Good To Soft 4/11; 9 Oct Kempton Flat 8f Standard To Slow 2/10; 3 Dec Southwell (AW) Flat 7f Standard 1/6 fig 65
    DATA for: Trainer 21% wins (6/28), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 65, 6 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights)
- Reciprocated (hrs_52054254) | 3yo G | 131lb | OR 76 | draw 3 | jockey Hector Crouch | trainer David Loughnane (14d 2/13) | headgear - | last run 16 days | form 065255 | MARKET 22.8% | 09:00 median 3.75 | Matchbook 4.10
    comment: The risk is that he's yet to win in his last six starts, finishing fifth in each of his last two.
    DATA: model 11.0% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 2 Nov Wolverhampton (AW) Flat 7f Standard 2/7 fig 73; 23 Nov Wolverhampton (AW) Flat 7f Standard 5/10 fig 73; 1 Dec Wolverhampton (AW) Flat 7f Standard 5/11 fig 74
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
- Commander of Life (hrs_35625674) | 5yo G | 132lb | OR 77 | draw 1 | jockey Edward Greatrex | trainer Jessica Macey (14d 0/4) | headgear - | last run 14 days | form 218032 | MARKET 19.6% | 09:00 median 4.50 | Matchbook 4.80
    comment: Commander of Life arrives fit after a second last time out just 14 days ago, backed by a third two starts back, and he has run over today's trip and going before.
    DATA: model 7.2% | style Prominent (led 5% of runs) | runs in data 16 | last 3: 9 Oct Newmarket Flat 7f Good To Soft 10/11; 2 Nov Wolverhampton (AW) Flat 7f Standard 3/7 fig 72; 3 Dec Chelmsford (AW) Flat 7f Standard 2/10 fig 77
    DATA for: Best recent form figure 77, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
- Enricher (hrs_53689713) | 3yo G | 131lb | OR 76 | draw 7 | jockey Lewis Edmunds | trainer William Muir & Chris Grassick (14d 1/8) | headgear p | last run 16 days | form 996173 | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.40
    comment: Enricher was third last time out, and a winner three starts back, but a seventh two starts back and a pair of ninths before that show his consistency is lacking.
    DATA: model 13.2% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 2 Nov Wolverhampton (AW) Flat 7f Standard 1/7 fig 72; 18 Nov Kempton (AW) Flat 7f Standard / Slow 7/12 fig 71; 1 Dec Wolverhampton (AW) Flat 7f Standard 3/11 fig 75
    DATA for: Best recent form figure 75, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -2.1% vs that field (faded)
- Bell Shot (hrs_25263273) | 7yo G | 133lb | OR 78 | draw 4 | jockey Robert Havlin | trainer Michael Appleby (14d 5/26) | headgear v | last run 14 days | form 202709 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.00
    comment: Bell Shot has twice finished second in his last six starts, a second four starts back and another six starts back, though he is yet to win and was ninth last time out, just 14 days ago.
    DATA: model 5.7% | style Leader (led 57% of runs) | runs in data 14 | last 3: 5 Oct Pontefract Flat 6f Good 7/10; 18 Nov Kempton (AW) Flat 7f Standard / Slow 11/12 fig 67; 3 Dec Chelmsford (AW) Flat 7f Standard 9/10 fig 67
    DATA for: Pace: may get an uncontested lead
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Last-run finishing speed -2.8% vs that field (faded); Poor recent finishing positions; Aged 7, older than most of this field
- Metaverse (hrs_35554687) | 6yo G | 134lb | OR 79 | draw 5 | jockey Sean Levey | trainer David Menuisier (14d 0/1) | headgear h | last run 104 days | form 2-6370 | MARKET 6.1% | 09:00 median 13.50 | Matchbook 16.50
    comment: Metaverse is yet to win in his last five starts but showed ability with a second five starts back and a third three starts back, and he has run over today's trip and going before.
    DATA: model 5.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 20 Feb Southwell Flat 7.1f Standard 3/12; 20 Mar Wolverhampton Flat 7.2f Standard 7/10; 4 Sep Kempton Flat 7f Standard To Slow 13/13
    DATA against: Returns from a 104-day break
- Kanishka (hrs_50435098) | 3yo G | 126lb | OR 71 | draw 6 | jockey Paddy Bradley | trainer Adam Kirby (14d 3/18) | headgear - | last run 54 days | form 360009 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 18.00
    comment: Kanishka is winless in his last six, with a third six starts back and a sixth five back the best of a lean recent run that ended with a ninth last time out, and he returns after 54 days off.
    DATA: model 2.2% | style Held up (led 5% of runs) | runs in data 9 | last 3: 15 Aug Newbury Flat 5.2f Good To Firm 11/12; 6 Sep York Flat 5.4f Good To Soft 18/21; 24 Oct Southwell (AW) Flat 5f Standard 9/12 fig 63
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 63, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 71, 6 lb below field average; Poor recent finishing positions
- Missmisfortune (hrs_17391594976) | 4yo F | 134lb | OR 79 | draw 8 | jockey Kieren Fox | trainer Charlie Pike (14d 0/9) | headgear h | last run 14 days | form 35415 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 22.00
    comment: Fifth last time out and a winner two starts back, Missmisfortune has shown some ability, but she has finished fifth in two of her last five runs and carries 134 lb off a mark of 79.
    DATA: model 19.4% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 13 Oct Wolverhampton Flat 7.2f Standard 4/9; 5 Nov Chelmsford (AW) Flat 7f Standard 1/5 fig 62; 3 Dec Chelmsford (AW) Flat 7f Standard 5/10 fig 74
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days

## 7:00 Chelmsford (AW) | race_id rac_32307807402 | ARC All Weather Bonus Handicap Stakes
Flat | Class 5 | 0m6f0y | going Standard | AW | 6 runners | rating band 0-70 | age 3yo
DATA pace: Lone leader - Burdett Estate is the only habitual front-runner and may be allowed an easy lead.
- Head For Freedom (hrs_52710343) | 3yo G | 134lb | OR 62 | draw 2 | jockey Joanna Mason | trainer Michael Appleby (14d 5/26) | headgear - | last run 6 days | form 882211 | MARKET 54.5% | 09:00 median 1.62 | Matchbook 1.73
    comment: Head For Freedom arrives in cracking form, a winner last time out and again two starts back, with seconds before that, and he has run over today's trip and going. Quick 6-day turnaround is the one risk, plus 134 lb from stall 2.
    DATA: model 35.7% | style Held up (led 3% of runs) | runs in data 10 | last 3: 26 Oct Redcar Flat 7f Heavy 2/12 fig 63; 3 Dec Southwell (AW) Flat 6f Standard 1/13 fig 64; 11 Dec Southwell (AW) Flat 6f Standard 1/4 fig 65
    DATA for: Best recent form figure 65, 5 lb above field average; Last-run finishing speed +3.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Stellar Vision (hrs_58251522) | 3yo G | 135lb | OR 69 | draw 5 | jockey Marco Ghiani | trainer Stuart Williams (14d 1/11) | headgear ht | last run 14 days | form 006807 | MARKET 30.1% | 09:00 median 3.00 | Matchbook 3.10
    DATA: model 15.9% | style Held up (led 5% of runs) | runs in data 8 | last 3: 16 Sep Yarmouth Flat 6f Good To Soft 8/12; 31 Oct Newmarket Flat 7f Good To Soft 10/16 fig 60; 3 Dec Chelmsford (AW) Flat 7f Standard 7/10 fig 64
    DATA for: Best recent form figure 64, 4 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions
- Numero Vingt (hrs_56278257) | 3yo G | 133lb | OR 67 | draw 4 | jockey Taryn Langley(5) | trainer Robert Edwards (14d 0/0) | headgear b (1st time) | last run 15 days | form 607994 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 18.50
    comment: Numero Vingt showed his best form last time with a fourth, and he returns just 15 days later, fresh enough, with experience over today's trip and going.
    DATA: model 13.1% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 13 Jun Leicester Flat 6f Good 9/9; 17 Nov Southwell (AW) Flat 6f Standard 9/13 fig 66; 2 Dec Southwell (AW) Flat 5f Standard 4/8 fig 62
    DATA for: Best recent form figure 66, 6 lb above field average; Has won at this trip or further; First-time headgear
- Carefree Dream (hrs_53476024) | 3yo F | 131lb | OR 65 | draw 1 | jockey David Egan | trainer J. S. Moore (14d 1/8) | headgear p | last run 48 days | form 640366 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 23.00
    comment: The main risk is that she is yet to win in her last six outings and has finished sixth in her last two, after 48 days off.
    DATA: model 21.6% | style Held up (led 4% of runs) | runs in data 11 | last 3: 8 Oct Bath Flat 5.7f Good 3/10; 19 Oct Bath Flat 5f Good To Soft 6/8 fig 60; 30 Oct Newmarket Flat 5f Good To Soft 6/13 fig 60
- Burdett Estate (hrs_52388546) | 3yo G | 135lb | OR 69 | draw 6 | jockey Jack Callan | trainer Brian Toomey (14d 0/4) | headgear p (1st time) | last run 23 days | form 379009 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 44.00
    comment: Burdett Estate is hard to fancy, having finished ninth last time out and unplaced in his two starts before that, with just a third six starts back to show in his last six. He has run over today's trip and going and is fit enough after 23 days, but 135 lb from draw 6 looks a stiff ask.
    DATA: model 11.5% | style Leader (led 38% of runs) | runs in data 6 | last 3: 21 Sep Leicester Flat 8.2f Good 12/13; 29 Oct Bath Flat 5.5f Soft 12/12 fig 44; 24 Nov Wolverhampton (AW) Flat 5f Standard 9/9 fig 26
    DATA for: First-time headgear; Pace: may get an uncontested lead
    DATA against: Best recent form figure 44, 16 lb below field average; Recent figures 25 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Cosmic Bond (hrs_66463362) | 3yo G | 119lb | OR 53 | draw 3 | jockey Faye McManoman | trainer Derek Shaw (14d 0/5) | headgear - | last run 123 days | form 688 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 75.00
    DATA: model 2.2% | style Unknown | runs in data 3 | last 3: 7 Jul Wolverhampton Flat 7.2f Standard 6/9; 23 Jul Southwell Flat 7.1f Standard 8/13; 16 Aug Southwell Flat 6.1f Standard 8/10
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 53, 11 lb below field average; Poor recent finishing positions; Returns from a 123-day break

## 7:30 Chelmsford (AW) | race_id rac_32307809339 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 5 | 0m6f0y | going Standard | AW | 7 runners | rating band 0-75 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Red Hat Eagle (hrs_32613483) | 6yo G | 134lb | OR 68 | draw 6 | jockey Jason Watson | trainer Michael Appleby (14d 5/26) | headgear tp | last run 7 days | form 523212 | MARKET 29.1% | 09:00 median 3.00 | Matchbook 3.30 | CHECK (skip line 2.85)
    comment: Red Hat Eagle is bang in form, second last time out and a winner two starts back, and he's back quickly after just seven days, having run over today's trip and going before.
    DATA: model 26.0% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 28 Nov Southwell (AW) Flat 7f Standard 2/12 fig 67; 7 Dec Wolverhampton (AW) Flat 7f Standard 1/11 fig 71; 10 Dec Chelmsford (AW) Flat 7.5f Standard 2/14 fig 74
    DATA for: Best recent form figure 74, 5 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Royal Accord (hrs_40669167) | 4yo G | 131lb | OR 70 | draw 1 | jockey Marco Ghiani | trainer Peter Chapple-Hyam (14d 0/0) | headgear - | last run 57 days | form 097310 | MARKET 15.2% | 09:00 median 6.00 | Matchbook 5.90
    comment: Royal Accord was unplaced last time out after a win two starts back, and that 57-day break is a concern, though he has run over today's trip and going before.
    DATA: model 15.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 26 Aug Wolverhampton Flat 6.1f Standard 3/8; 1 Oct Nottingham Flat 6.1f Good 1/15; 21 Oct Kempton (AW) Flat 6f Standard / Slow 10/12 fig 55
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 55, 14 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights)
- Dark Side Thunder (hrs_29052989) | 7yo G | 127lb | OR 66 | draw 5 | jockey Lewis Edmunds | trainer Jessica Macey (14d 0/4) | headgear v | last run 42 days | form 382091 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 6.60
    DATA: model 10.3% | style Held up (led 4% of runs) | runs in data 11 | last 3: 16 Sep Yarmouth Flat 6f Good To Soft 10/12; 12 Oct Yarmouth Flat 6f Good To Soft 9/13; 5 Nov Chelmsford (AW) Flat 6f Standard 1/10 fig 67
    DATA for: Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Merrimack (hrs_35714406) | 5yo G | 132lb | OR 71 | draw 4 | jockey Chloe Lyons(7) | trainer Stuart Williams (14d 1/11) | headgear t | last run 14 days | form 144672 | MARKET 14.9% | 09:00 median 6.00 | Matchbook 6.40
    comment: Merrimack ran second last time out and is only 14 days fresh, though a seventh and a sixth before that show his consistency has wobbled.
    DATA: model 8.9% | style Prominent (led 29% of runs) | runs in data 16 | last 3: 11 Sep Sandown Flat 5f Good To Soft 6/9; 5 Oct Kempton Flat 6f Standard To Slow 7/9; 3 Dec Chelmsford (AW) Flat 6f Standard 2/6 fig 74
    DATA for: Best recent form figure 74, 5 lb above field average
- Flag Carrier (hrs_36386875) | 5yo G | 126lb | OR 65 | draw 7 | jockey Jack Callan | trainer Brian Toomey (14d 0/4) | headgear b | last run 7 days | form -61063 | MARKET 14.8% | 09:00 median 6.00 | Matchbook 6.60
    comment: He is back quickly after seven days, but a third last time out and previous experience over today's trip and going give some encouragement.
    DATA: model 9.3% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 13 Sep Bath Flat 8f Good To Soft 10/10; 30 Oct Newmarket Flat 9f Good To Soft 6/14 fig 59; 10 Dec Chelmsford (AW) Flat 7.5f Standard 3/14 fig 70
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; Carries 5 lb less than average
- Alondra (hrs_39191166) | 4yo F | 135lb | OR 74 | draw 3 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/20) | headgear - | last run 9 days | form 4107D7 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 13.50
    comment: A seventh last time out is the one reservation, but she looks sharp from stall three.
    DATA: model 19.3% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 24 Oct Southwell (AW) Flat 5f Standard 7/12 fig 70; 3 Dec Southwell (AW) Flat 5f Standard 3/12 fig 74; 8 Dec Wolverhampton (AW) Flat 5f Standard 7/10 fig 68
    DATA for: Best recent form figure 74, 5 lb above field average; Trainer 25% wins (5/20), last 14 days
- Alpine Girl (hrs_30469600) | 6yo M | 134lb | OR 73 | draw 2 | jockey Ryan Sexton | trainer Julie Camacho (14d 3/12) | headgear h | last run 167 days | form -96177 | MARKET 3.3% | 09:00 median 21.00 | Matchbook 36.00
    comment: The risk is a 167-day absence and back-to-back seventh-place finishes, with 134 lb to carry from stall two.
    DATA: model 10.7% | style Held up (led 4% of runs) | runs in data 5 | last 3: 29 Apr Pontefract Flat 5f Good 1/8; 17 May Ripon Flat 6f Good 7/9; 3 Jul Doncaster Flat 5f Good To Firm 7/8
    DATA for: Trainer 25% wins (3/12), last 14 days
    DATA against: Returns from a 167-day break; Pace: steady gallop likely, hard to come from off the pace

## 8:00 Chelmsford (AW) | race_id rac_32307811276 | Make The Move To Midnite Handicap Stakes
Flat | Class 6 | 0m5f0y | going Standard | AW | 10 runners | rating band 0-65 | age 3yo+
DATA pace: Even - Two likely leaders (Mick's Spirit, Poetic Jack). A fair, even gallop is most likely.
- Rebel Path (hrs_26116608) | 7yo G | 134lb | OR 64 | draw 6 | jockey Olivia Haines(7) | trainer Stuart Williams (14d 1/11) | headgear v | last run 21 days | form 818532 | MARKET 32.5% | 09:00 median 2.63 | Matchbook 2.74
    comment: Rebel Path arrives in solid recent form, second last time out and third two starts back, and he has run over today's trip and on this going, with 21 days since his last outing.
    DATA: model 22.7% | style Prominent (led 4% of runs) | runs in data 12 | last 3: 6 Oct Leicester Flat 6f Good To Firm 5/7; 2 Nov Chelmsford (AW) Flat 5f Standard 3/7 fig 62; 26 Nov Chelmsford (AW) Flat 6f Standard 2/8 fig 64
    DATA for: Best recent form figure 64, 20 lb above field average; Official rating 64, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Shalaa Asker (hrs_22241317) | 8yo G | 134lb | OR 64 | draw 2 | jockey David Egan | trainer Charlie Wallis (14d 0/6) | headgear tp | last run 28 days | form 661423 | MARKET 29.2% | 09:00 median 2.75 | Matchbook 3.25
    comment: Shalaa Asker arrives in good heart, third last time out and a second two starts back, with a win four starts back, and he has run over today's trip and going before.
    DATA: model 14.4% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 28 Jun Wolverhampton Flat 5.1f Standard 4/5; 2 Nov Chelmsford (AW) Flat 5f Standard 2/7 fig 64; 19 Nov Lingfield (AW) Flat 5f Standard 3/7 fig 62
    DATA for: Best recent form figure 64, 20 lb above field average; Official rating 64, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Albert Cee (hrs_31369247) | 6yo G | 132lb | OR 62 | draw 7 | jockey Alistair Rawlinson | trainer P. Charalambous & J. Clutterbuck (14d 0/1) | headgear tp | last run 59 days | form 246190 | MARKET 8.6% | 09:00 median 10.00 | Matchbook 10.50
    comment: The risk is a poor recent return, unplaced last time and a ninth two starts back, plus 59 days off.
    DATA: model 12.6% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 21 May Southwell Flat 6.1f Standard 1/11; 10 Jun Yarmouth Flat 6f Soft 9/9; 19 Oct Southwell (AW) Flat 6f Standard 10/10 fig 32
    DATA for: Official rating 62, 6 lb above field average; Has won at this trip or further
    DATA against: Best recent form figure 32, 12 lb below field average; Recent figures 30 lb below its current mark (looks high in the weights); Last-run finishing speed -5.2% vs that field (faded); Carries 5 lb more than average
- Level Up (hrs_25810869) | 7yo G | 135lb | OR 65 | draw 8 | jockey Tom Eaves | trainer David Evans (14d 1/9) | headgear - | last run 8 days | form 863867 | MARKET 8.0% | 09:00 median 9.00 | Matchbook 13.50
    DATA: model 12.2% | style Prominent (led 5% of runs) | runs in data 22 | last 3: 28 Oct Nottingham Flat 5f Soft 8/9 fig 44; 19 Nov Lingfield (AW) Flat 5f Standard 6/7 fig 59; 9 Dec Lingfield (AW) Flat 5f Standard 7/8 fig 56
    DATA for: Best recent form figure 59, 15 lb above field average; Official rating 65, 9 lb above field average; Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 8 lb more than average
- Mick's Spirit (hrs_22034474) | 8yo G | 134lb | OR 64 | draw 10 | jockey Sean Levey | trainer Conrad Allen (14d 0/5) | headgear t | last run 10 days | form 464665 | MARKET 6.7% | 09:00 median 12.00 | Matchbook 14.50
    comment: Mick's Spirit is yet to win in his last six, finishing fifth last time out and no better than fourth in that spell, though he's fresh from a run ten days ago and has run over today's trip and going.
    DATA: model 14.0% | style Prominent (led 43% of runs) | runs in data 11 | last 3: 6 Jul Lingfield Flat 5f Standard 6/9; 27 Aug Lingfield Flat 5f Standard 6/6; 7 Dec Lingfield (AW) Flat 5f Standard 5/5 fig 42
    DATA for: Official rating 64, 8 lb above field average; Has won at this trip or further
    DATA against: Recent figures 22 lb below its current mark (looks high in the weights); Last-run finishing speed -2.6% vs that field (faded); Carries 7 lb more than average
- Keskon (hrs_53960256) | 3yo G | 116lb | OR 44 | draw 1 | jockey Oliver Carmichael(5) | trainer P. Charalambous & J. Clutterbuck (14d 0/1) | headgear p | last run 15 days | form 09-780 | MARKET 4.7% | 09:00 median 15.00 | Matchbook 23.00
    comment: He has run over today's trip and going and is back after 15 days, but nothing in the form says he is ready to improve.
    DATA: model 6.3% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 13 Mar Dundalk Flat 6f Standard 7/12; 23 Apr Dundalk Flat 8f Standard 8/10; 2 Dec Southwell (AW) Flat 7f Standard 11/11 fig 12
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 12, 32 lb below field average; Recent figures 32 lb below its current mark (looks high in the weights); Official rating 44, 12 lb below field average; Last-run finishing speed -5.9% vs that field (faded); Poor recent finishing positions
- Man On A Mission (hrs_24456208) | 7yo G | 126lb | OR 56 | draw 3 | jockey Lewis Edmunds | trainer P. Charalambous & J. Clutterbuck (14d 0/1) | headgear p | last run 210 days | form 742197 | MARKET 3.5% | 09:00 median 23.00 | Matchbook 28.00
    comment: Man On A Mission returns after 210 days off, having finished a seventh last time out and a ninth before that, though he was a winner three starts back, and he has run over today's trip and going.
    DATA: model 7.1% | style Held up (led 4% of runs) | runs in data 12 | last 3: 28 Apr Southwell Flat 5f Standard 1/8; 6 May Kempton Flat 6f Standard To Slow 9/11; 21 May Southwell Flat 5f Standard 7/10
    DATA for: Has won at this trip or further
    DATA against: Returns from a 210-day break
- Buraback (hrs_25121453) | 7yo G | 124lb | OR 54 | draw 9 | jockey Faye McManoman | trainer Derek Shaw (14d 0/5) | headgear - | last run 268 days | form 452276 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 38.00
    comment: Buraback was second twice three and four starts back, but he is winless in his last six and was only sixth last time out, then seventh before that.
    DATA: model 7.8% | style Held up (led 5% of runs) | runs in data 7 | last 3: 7 Mar Chelmsford Flat 5f Standard 2/8; 20 Mar Wolverhampton Flat 5.1f Standard 7/9; 24 Mar Wolverhampton Flat 5.1f Standard 6/9
    DATA against: Returns from a 268-day break
- Poetic Jack (hrs_32733512) | 6yo G | 116lb | OR 42 | draw 4 | jockey Kieran O'Neill | trainer Robert Cowell (14d 0/4) | headgear - | last run 21 days | form 866608 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 42.00
    comment: Poetic Jack is hard to fancy, winless in his last six with an eighth last time out and nothing better than a sixth in that spell, though at 21 days since his last run he should be fit. He has run over today's trip and going before, and a 42 official mark gives him a lowly weight of 116 lb from stall four.
    DATA: model 2.0% | style Leader (led 57% of runs) | runs in data 10 | last 3: 31 Jul Wolverhampton Flat 5.1f Standard 6/6; 6 Oct Southwell Flat 5f Standard 11/11; 26 Nov Chelmsford (AW) Flat 6f Standard 8/12 fig 34
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 34, 10 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 42, 14 lb below field average; Poor recent finishing positions
- Global Effort (hrs_29577100) | 6yo G | 116lb | OR 43 | draw 5 | jockey Connor Planas | trainer Phil McEntee (14d 0/4) | headgear v | last run 107 days | form 369888 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 140.00
    comment: Global Effort is hard to fancy, having finished eighth in each of his last three outings and returning after 107 days off, yet he is winless in recent starts. He has run over today's trip and going, and a third six starts back is his best finish lately.
    DATA: model 0.9% | style Held up (led 3% of runs) | runs in data 7 | last 3: 16 Mar Wolverhampton Flat 5.1f Standard 8/8; 13 Aug Lingfield Flat 6f Standard 8/8; 1 Sep Wolverhampton Flat 5.1f Standard 8/8
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 43, 13 lb below field average; Last-run finishing speed -2.7% vs that field (faded); Poor recent finishing positions; Returns from a 107-day break

## 8:30 Chelmsford (AW) | race_id rac_32307813213 | Midnite It's Actually Pretty Good Handicap Stakes
Flat | Class 5 | 1m2f0y | going Standard | AW | 10 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Exotic Baby (hrs_56219436) | 3yo G | 139lb | OR 67 | draw 1 | jockey Edward Greatrex | trainer Ian Williams (14d 2/15) | headgear - | last run 7 days | form 093511 | MARKET 33.9% | 09:00 median 2.50 | Matchbook 2.68
    comment: Exotic Baby arrives on a two-race winning streak, successful last time out and again two starts back, and he's back quickly after seven days, having run over today's trip and going before. Top weight of 139 lb from stall one is the main risk.
    DATA: model 20.8% | style Held up (led 3% of runs) | runs in data 11 | last 3: 29 Oct Southwell (AW) Flat 8f Standard 5/13 fig 60; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 1/12 fig 67; 10 Dec Chelmsford (AW) Flat 10f Standard 1/11 fig 75
    DATA for: Best recent form figure 75, 7 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Train In Vain (hrs_17392002789) | 3yo G | 133lb | OR 67 | draw 9 | jockey Hector Crouch | trainer Marco Botti (14d 4/14) | headgear - | last run 7 days | form 56592 | MARKET 25.8% | 09:00 median 3.25 | Matchbook 3.50
    comment: He carries 133 lb from draw 9.
    DATA: model 4.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 19 Oct Southwell (AW) Flat 11f Standard 5/5 fig 58; 4 Nov Nottingham Flat 14f Soft 9/10 fig 45; 10 Dec Chelmsford (AW) Flat 10f Standard 2/11 fig 73
    DATA for: Best recent form figure 73, 5 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Trainer 29% wins (4/14), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly)
- Lucky Luna (hrs_50435042) | 3yo F | 136lb | OR 70 | draw 6 | jockey Sean Levey | trainer Richard Hannon (14d 3/17) | headgear - | last run 22 days | form 625982 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.00
    DATA: model 11.8% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 5 Oct Kempton Flat 11f Standard To Slow 9/9; 4 Nov Nottingham Flat 10f Soft 8/9 fig 60; 25 Nov Kempton (AW) Flat 11f Standard / Slow 2/11 fig 70
- Solanna (hrs_25412338) | 7yo G | 138lb | OR 70 | draw 4 | jockey David Egan | trainer John Butler (14d 1/20) | headgear p | last run 7 days | form 165327 | MARKET 11.3% | 09:00 median 7.20 | Matchbook 8.60
    comment: Solanna was second two starts back and third the run before, but he was only seventh last time out, and he returns after just seven days under 138 lb from stall four. He has run over today's trip and going, though the yard's 1/20 form is a concern.
    DATA: model 18.0% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 25 Sep Haydock Flat 10.2f Soft 3/7; 30 Oct Newmarket Flat 9f Good To Soft 2/14 fig 76; 10 Dec Chelmsford (AW) Flat 10f Standard 7/11 fig 64
    DATA for: Best recent form figure 76, 8 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Look Back Smiling (hrs_30245845) | 6yo G | 135lb | OR 67 | draw 7 | jockey Alexandra Egan(5) | trainer Paddy Butler (14d 0/0) | headgear p | last run 17 days | form 763613 | MARKET 3.5% | 09:00 median 19.00 | Matchbook 40.00
    comment: Look Back Smiling bids to build on a third last time out, and a winner two starts back, and he returns just 17 days later with experience of today's trip and going.
    DATA: model 18.2% | style Held up (led 4% of runs) | runs in data 10 | last 3: 29 Oct Bath Flat 8f Soft 1/14 fig 78; 4 Nov Nottingham Flat 8.5f Soft 3/15 fig 67; 30 Nov Plumpton Hurdle 16f Good To Soft 8/9
    DATA for: Best recent form figure 78, 10 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Last-run finishing speed -5.1% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Romance Spirit (hrs_57718710) | 3yo F | 136lb | OR 70 | draw 3 | jockey Marco Ghiani | trainer Marco Botti (14d 4/14) | headgear - | last run 31 days | form 2420 | MARKET 3.2% | 09:00 median 19.00 | Matchbook 40.00
    comment: Romance Spirit was unplaced last time out and is winless in her last four, though she was second two starts back and again four starts back, and she has run over today's trip and going.
    DATA: model 9.2% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 25 Apr Ripon Flat 9.8f Good 4/5; 5 May Wolverhampton Flat 8.6f Standard 2/6; 16 Nov Wolverhampton (AW) Flat 9.5f Standard 11/12
    DATA for: Trainer 29% wins (4/14), last 14 days
    DATA against: Last-run finishing speed -4.0% vs that field (faded)
- Expound (hrs_32277210) | 7yo G | 124lb | OR 56 | draw 2 | jockey Grace McEntee | trainer Phil McEntee (14d 0/4) | headgear h | last run 34 days | form 748078 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    comment: Expound has been well beaten lately, with an eighth last time out and a seventh two starts back, and he is winless in his last six, though he has run over today's trip and going before.
    DATA: model 4.1% | style Unknown | runs in data 11 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 14/14 fig 48; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 7/13 fig 55; 13 Nov Dundalk (AW) (IRE) Flat 12f Standard 8/14 fig 53
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 55, 13 lb below field average; Official rating 56, 11 lb below field average; Poor recent finishing positions
- City of Kings (hrs_31421628) | 6yo G | 135lb | OR 67 | draw 8 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 2/15) | headgear - | last run 71 days | form 6/0090 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 44.00
    comment: City of Kings is yet to win in his last five starts, with a ninth two starts back and a sixth five starts back the best of them, and he returns after 71 days off.
    DATA: model 2.4% | style Held up (led 8% of runs) | runs in data 4 | last 3: 27 Jul Southwell Flat 7.1f Standard 11/12; 12 Aug Kempton Flat 8f Standard To Slow 9/9; 7 Oct Nottingham Flat 10.2f Good To Soft 13/13
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Marhaba The Champ (hrs_26718496) | 7yo G | 138lb | OR 70 | draw 10 | jockey Clifford Lee | trainer Sophie Leech (14d 0/0) | headgear h | last run 29 days | form -09R00 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 48.00
    comment: Unplaced last time out and winless in his last five, with a refusal three starts back, yet he has run over today's trip and going and returns after 29 days.
    DATA: model 2.6% | style Held up (led 3% of runs) | runs in data 7 | last 3: 23 Jun Newton Abbot Hurdle 18.5f Good PU/10; 14 Oct Kempton (AW) Flat 11f Standard / Slow 13/13 fig 48; 18 Nov Kempton (AW) Flat 12f Standard / Slow 10/13 fig 66
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Meet Me In Meraki (hrs_36386861) | 5yo G | 133lb | OR 65 | draw 5 | jockey Tom Eaves | trainer David Evans (14d 1/9) | headgear - | last run 14 days | form 521178 | MARKET 2.0% | 09:00 median 29.00 | Matchbook 100.00
    comment: Meet Me In Meraki has tailed off with an eighth last time out and a seventh two starts back, which makes him hard to fancy, though he won three and four starts back and has run over today's trip and going.
    DATA: model 8.7% | style Held up (led 8% of runs) | runs in data 13 | last 3: 24 Sep Southwell Flat 11.1f Standard 1/7; 9 Oct Kempton Flat 12f Standard To Slow 7/7; 3 Dec Southwell (AW) Flat 11f Standard 8/10 fig 54
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 54, 14 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
