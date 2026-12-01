# Card review packet: Kempton (AW), 2026-12-01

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
{"meeting": "kempton_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 2:09 Kempton (AW) | race_id rac_32306097031 | Unibet Interactive Novice Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m2f219y | going Standard / Slow | AW | 6 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 2 of 6 runners.
- Jebayli (hrs_17394307819) | 2yo C | 133lb | OR - | draw 2 | jockey Kieran Shoemark | trainer Simon Crisford (14d 5/12) | headgear - | last run 38 days | form 3 | MARKET 53.3% | 09:00 median 1.62 | Matchbook 1.87
    DATA: model 30.3% | style Unknown | runs in data 1 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 3/10 fig 63
    DATA for: Best recent form figure 63, 14 lb above field average; Trainer 42% wins (5/12), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- King Ida (hrs_17393238744) | 2yo C | 133lb | OR - | draw 4 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/28) | headgear - | last run 47 days | form 6 | MARKET 23.1% | 09:00 median 4.00 | Matchbook 4.10
    DATA: model 14.1% | style Unknown | runs in data 1 | last 3: 15 Oct Southwell (AW) Flat 8f Standard 6/9 fig 60
    DATA for: Best recent form figure 60, 11 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Quebec City (hrs_17396311422) | 2yo C | 133lb | OR - | draw 6 | jockey Rowan Scott | trainer Charlie Johnston (14d 0/14) | headgear - | last run - days | form - | MARKET 12.2% | 09:00 median 7.50 | Matchbook 8.00
    DATA: model 14.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Buxted Flyer (hrs_17393051004) | 2yo C | 133lb | OR - | draw 1 | jockey Jason Watson | trainer Andrew Balding (14d 4/42) | headgear - | last run 33 days | form 7 | MARKET 7.0% | 09:00 median 13.00 | Matchbook 14.50
    DATA: model 17.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Bath Flat 8f Soft 7/12 fig 53
    DATA for: Best recent form figure 53, 4 lb above field average; Last-run finishing speed +4.8% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Staverton (hrs_17395120316) | 2yo C | 133lb | OR - | draw 5 | jockey Rob Hornby | trainer Jonathan Portman (14d 1/11) | headgear - | last run - days | form - | MARKET 2.7% | 09:00 median 29.00 | Matchbook 70.00
    DATA: model 14.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Joseph Banks (hrs_17394503903) | 2yo G | 133lb | OR - | draw 3 | jockey Edward Greatrex | trainer Ed Dunlop (14d 0/5) | headgear - | last run 35 days | form 0 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 140.00
    DATA: model 10.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 12/12 fig 19
    DATA against: Best recent form figure 19, 30 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 2:44 Kempton (AW) | race_id rac_32306098968 | Unibet Supports Safer Gambling Novice Stakes (GBB Race)
Flat | Class 4 | 6f | going Standard / Slow | AW | 8 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 3 of 8 runners.
- Saxon Crest (hrs_17393975102) | 2yo G | 133lb | OR - | draw 5 | jockey George Bass | trainer Jack Channon (14d 0/12) | headgear - | last run 13 days | form 02 | MARKET 29.5% | 09:00 median 3.00 | Matchbook 3.15 | CHECK (skip line 2.85)
    DATA: model 11.9% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 30 Oct Newmarket Flat 7f Good To Soft 10/10 fig 22; 18 Nov Kempton (AW) Flat 6f Standard / Slow 2/11 fig 64
    DATA for: Best recent form figure 64, 7 lb above field average
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Tribe (hrs_62168281) | 2yo G | 133lb | OR - | draw 1 | jockey Billy Loughnane | trainer George Boughey (14d 6/30) | headgear - | last run - days | form - | MARKET 19.9% | 09:00 median 4.33 | Matchbook 4.70
    DATA: model 11.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (6/30), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- King's Flight (hrs_17395542731) | 2yo G | 133lb | OR - | draw 6 | jockey Finley Marsh | trainer Richard Hughes (14d 1/12) | headgear - | last run 13 days | form 5 | MARKET 16.4% | 09:00 median 5.50 | Matchbook 5.50
    DATA: model 23.2% | style Unknown | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 5/12 fig 49
    DATA against: Best recent form figure 49, 8 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Spirit of Glory (hrs_65414538) | 2yo F | 128lb | OR - | draw 8 | jockey Joe Leavy | trainer Richard Hannon (14d 3/22) | headgear - | last run - days | form - | MARKET 9.5% | 09:00 median 7.00 | Matchbook 13.00
    DATA: model 11.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Desert Phantom (hrs_65036041) | 2yo C | 133lb | OR - | draw 7 | jockey Marco Ghiani | trainer Ismail Mohammed & Jose Santos (14d 1/3) | headgear p (1st time) | last run 182 days | form 6 | MARKET 9.5% | 09:00 median 9.50 | Matchbook 10.00
    DATA: model 8.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Jun Pontefract Flat 6f Good 6/7
    DATA for: First-time headgear
    DATA against: Returns from a 182-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Storm Eclipse (hrs_17393328442) | 2yo C | 133lb | OR - | draw 3 | jockey Kieran Shoemark | trainer Jamie Moore & Josh Moore (14d 6/34) | headgear - | last run 32 days | form 6 | MARKET 8.7% | 09:00 median 9.00 | Matchbook 11.50
    DATA: model 11.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Oct Newmarket Flat 6f Good To Soft 6/7 fig 57
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Scribble (hrs_17390588481) | 2yo C | 133lb | OR - | draw 4 | jockey Callum Hutchinson | trainer Andrew Balding (14d 4/42) | headgear - | last run - days | form - | MARKET 4.9% | 09:00 median 19.00 | Matchbook 19.00
    DATA: model 11.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Goldsmith Avenue (hrs_17392782953) | 2yo F | 128lb | OR - | draw 2 | jockey Stevie Donohoe | trainer Ollie Sangster (14d 1/19) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 41.00 | Matchbook 110.00
    DATA: model 11.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 3:19 Kempton (AW) | race_id rac_32306100905 | Unibet 3 Uniboosts A Day/EBF Restricted Novice Stakes (For Horses In Bands B, C And D) (Div I) (GBB Race)
Flat | Class 4 | 7f | going Standard / Slow | AW | 8 runners | rating band - | age 2yo
DATA pace: Lone leader - Crown of Ivy is the only habitual front-runner and may be allowed an easy lead.
- Crown of Ivy (hrs_64073079) | 2yo C | 137lb | OR - | draw 8 | jockey Kieran Shoemark | trainer T. J. Kent (14d 0/8) | headgear - | last run 213 days | form 1 | MARKET 49.4% | 09:00 median 1.80 | Matchbook 1.84
    DATA: model 32.9% | style Leader (led 57% of runs) | runs in data 1 | last 3: 2 May Doncaster Flat 6f Good To Firm 1/6
    DATA for: Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Returns from a 213-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Old Compton (hrs_17394427764) | 2yo C | 127lb | OR - | draw 6 | jockey Cieren Fallon | trainer William Haggas (14d 5/31) | headgear - | last run 8 days | form 34 | MARKET 29.2% | 09:00 median 3.00 | Matchbook 3.15
    DATA: model 28.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 30 Oct Newmarket Flat 7f Good To Soft 3/10 fig 54; 23 Nov Newcastle (AW) Flat 7f Standard 4/11 fig 52
    DATA for: Best recent form figure 54, 12 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Manssoor (hrs_17395543774) | 2yo C | 130lb | OR - | draw 5 | jockey David Egan | trainer John Butler (14d 4/19) | headgear - | last run 13 days | form 6 | MARKET 10.9% | 09:00 median 7.00 | Matchbook 10.00
    DATA: model 12.0% | style Unknown | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 6/11 fig 52
    DATA for: Best recent form figure 52, 10 lb above field average; Trainer 21% wins (4/19), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Prince Billy (hrs_17394843921) | 2yo G | 127lb | OR - | draw 7 | jockey Charles Bishop | trainer Eve Johnson Houghton (14d 1/5) | headgear - | last run 28 days | form 8 | MARKET 4.2% | 09:00 median 13.00 | Matchbook 40.00
    DATA: model 8.6% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 3 Nov Wolverhampton (AW) Flat 7f Standard 8/11 fig 32
    DATA for: Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Best recent form figure 32, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Ice River (hrs_17396317680) | 2yo G | 124lb | OR - | draw 4 | jockey George Wood | trainer James Horton (14d 0/9) | headgear - | last run - days | form - | MARKET 3.5% | 09:00 median 17.00 | Matchbook 46.00
    DATA: model 7.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Sax Symbol (hrs_17392243722) | 2yo F | 125lb | OR - | draw 3 | jockey Rowan Scott | trainer Charlie Johnston (14d 0/14) | headgear - | last run 46 days | form 67 | MARKET 1.5% | 09:00 median 34.00 | Matchbook 190.00
    DATA: model 2.7% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 28 Sep Wolverhampton Flat 7.2f Standard 6/7; 16 Oct Redcar Flat 7f Good 7/7
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- At My Expense (hrs_17393585020) | 2yo G | 124lb | OR - | draw 1 | jockey William Cox | trainer Roger Teal (14d 0/13) | headgear - | last run 13 days | form 80 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 240.00
    DATA: model 4.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 11 Oct Goodwood Flat 6f Good To Soft 8/8; 18 Nov Kempton (AW) Flat 6f Standard / Slow 10/12 fig 29
    DATA against: Best recent form figure 29, 13 lb below field average; Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Planet Bluebird (hrs_17390641674) | 2yo G | 127lb | OR - | draw 2 | jockey Rob Hornby | trainer Mark Usher (14d 2/11) | headgear - | last run 101 days | form 0 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 330.00
    DATA: model 2.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Aug Lingfield Flat 7f Standard 11/12
    DATA against: Returns from a 101-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 3:54 Kempton (AW) | race_id rac_32306581281 | Unibet 3 Uniboosts A Day/EBF Restricted Novice Stakes (For Horses In Bands B, C And D) (Div II) (GBB Race)
Flat | Class 4 | 7f | going Standard / Slow | AW | 8 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Shellyandback (hrs_7000002093) | 2yo C | 130lb | OR - | draw 6 | jockey Joe Leavy | trainer Roger Teal (14d 0/13) | headgear - | last run 50 days | form 2 | MARKET 51.2% | 09:00 median 1.73 | Matchbook 1.78
    DATA: model 27.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 12 Oct Kempton Flat 7f Standard To Slow 2/11
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Raise And Shine (hrs_17394120079) | 2yo C | 133lb | OR - | draw 8 | jockey Sean Levey | trainer David Menuisier (14d 0/7) | headgear - | last run 40 days | form 5 | MARKET 23.2% | 09:00 median 3.75 | Matchbook 4.00
    DATA: model 11.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Oct Newmarket Flat 8f Soft 5/9 fig 45
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Good Bye Girl (hrs_17395550032) | 2yo F | 128lb | OR - | draw 7 | jockey Billy Loughnane | trainer George Boughey (14d 6/30) | headgear - | last run 8 days | form 5 | MARKET 10.8% | 09:00 median 6.00 | Matchbook 12.00
    DATA: model 16.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 23 Nov Newcastle (AW) Flat 7f Standard 5/11 fig 48
    DATA for: Trainer 20% wins (6/30), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Sheephavenbay (hrs_65642500) | 2yo C | 130lb | OR - | draw 1 | jockey George Wood | trainer James Horton (14d 0/9) | headgear - | last run 26 days | form 76 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 17.00
    DATA: model 6.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 Jun Leicester Flat 7f Good 7/8; 5 Nov Chelmsford (AW) Flat 7.5f Standard 6/12 fig 48
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Glimmer (hrs_17394159713) | 2yo G | 130lb | OR - | draw 4 | jockey Marco Ghiani | trainer Emma Lavelle (14d 4/24) | headgear - | last run 36 days | form 4 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 25.00
    DATA: model 7.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 26 Oct Leicester Flat 6f Soft 4/7 fig 32
    DATA against: Best recent form figure 32, 13 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Curious Minx (hrs_62169765) | 2yo F | 122lb | OR 55 | draw 2 | jockey Rob Hornby | trainer Richard Hannon (14d 3/22) | headgear - | last run 26 days | form 74459 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 55.00
    DATA: model 17.4% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 6 Oct Brighton Flat 8f Good To Firm 4/9; 15 Oct Brighton Flat 7f Good 5/12 fig 54; 5 Nov Southwell (AW) Flat 6f Standard 9/13 fig 44
    DATA for: Best recent form figure 54, 9 lb above field average
- Dresscode (hrs_17396316637) | 2yo G | 130lb | OR - | draw 3 | jockey Callum Hutchinson | trainer Patrick Chamings (14d 1/5) | headgear - | last run - days | form - | MARKET 1.4% | 09:00 median 51.00 | Matchbook 90.00
    DATA: model 8.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Montgomery Bell (hrs_17389814575) | 2yo G | 127lb | OR 53 | draw 5 | jockey Cieren Fallon | trainer Heather Main (14d 0/5) | headgear - | last run 62 days | form 640 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 5.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 30 Jul Wolverhampton Flat 6.1f Standard 6/10; 29 Aug Chepstow Flat 7.1f Good To Soft 4/5; 30 Sep Kempton Flat 8f Standard To Slow 10/10

## 4:30 Kempton (AW) | race_id rac_32306102842 | Try Unibet's New Racing Bet Builder Nursery Handicap Stakes
Flat | Class 4 | 7f | going Standard / Slow | AW | 6 runners | rating band 0-85 | age 2yo
DATA pace: Even - Two likely leaders (Valdoro, My A'Ali Baba). A fair, even gallop is most likely.
- Valdoro (hrs_64487948) | 2yo C | 134lb | OR 78 | draw 3 | jockey George Wood | trainer Dylan Cunha (14d 3/18) | headgear - | last run 43 days | form 63491 | MARKET 24.4% | 09:00 median 3.75 | Matchbook 3.85 | CHECK (skip line 3.56)
    DATA: model 21.2% | style Leader (led 38% of runs) | runs in data 5 | last 3: 11 Sep Sandown Flat 5f Good To Soft 4/7; 24 Sep Newmarket Flat 5f Good 9/11; 19 Oct Southwell (AW) Flat 6f Standard 1/13 fig 79
    DATA for: Best recent form figure 79, 6 lb above field average
- Lord Ragnar (hrs_64168013) | 2yo C | 135lb | OR 79 | draw 1 | jockey Rhys Clutterbuck | trainer Ed Dunlop (14d 0/5) | headgear - | last run 15 days | form 242731 | MARKET 19.5% | 09:00 median 4.50 | Matchbook 5.00
    comment: The risk is the 135 lb, a hefty burden to carry.
    DATA: model 16.8% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 13 Sep Curragh Flat 6.3f Yielding 7/15; 28 Oct Kempton (AW) Flat 6f Standard / Slow 3/7 fig 71; 16 Nov Wolverhampton (AW) Flat 6f Standard 1/9 fig 78
    DATA for: Best recent form figure 78, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
- Sayidah Iffraaj (hrs_17392141508) | 2yo F | 132lb | OR 76 | draw 5 | jockey Billy Loughnane | trainer George Boughey (14d 6/30) | headgear - | last run 11 days | form 51 | MARKET 17.7% | 09:00 median 4.33 | Matchbook 6.20
    comment: Sayidah Iffraaj won last time out, a fifth two starts back before that, and she is fresh back after 11 days with experience of today's trip.
    DATA: model 22.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 17 Sep Southwell Flat 7.1f Standard 5/9; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 1/10 fig 61
    DATA for: Trainer 20% wins (6/30), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 61, 12 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- Magi Melchior (hrs_60821761) | 2yo C | 130lb | OR 74 | draw 6 | jockey Sean Levey | trainer Richard Hannon (14d 3/22) | headgear - | last run 74 days | form 44035 | MARKET 14.6% | 09:00 median 6.50 | Matchbook 6.40
    comment: Winless in his last five and fifth last time out, Magi Melchior is hard to fancy after a 74-day break, though a third two starts back and previous experience over today's trip give him some credit.
    DATA: model 12.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 1 Aug Goodwood Flat 7f Good To Firm 11/13; 26 Aug Newbury Flat 7f Good To Firm 3/14; 18 Sep Newbury Flat 7f Good 5/11
- Grey Tamam (hrs_66305680) | 2yo F | 129lb | OR 73 | draw 4 | jockey Kieran Shoemark | trainer James Tate (14d 0/9) | headgear - | last run 43 days | form 3826 | MARKET 12.2% | 09:00 median 7.00 | Matchbook 8.40
    DATA: model 18.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 23 Jul Sandown Flat 7f Good To Firm 8/8; 14 Sep Kempton Flat 6f Standard To Slow 2/8; 19 Oct Southwell (AW) Flat 6f Standard 6/13 fig 72
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- My A'Ali Baba (hrs_64877281) | 2yo G | 133lb | OR 77 | draw 2 | jockey Charles Bishop | trainer David Evans (14d 0/14) | headgear - | last run 31 days | form 305942 | MARKET 11.7% | 09:00 median 8.00 | Matchbook 8.20
    comment: My A'Ali Baba comes here in solid shape after a second last time out, and he has run over today's trip, while a 31-day break should have him fresh.
    DATA: model 9.7% | style Leader (led 57% of runs) | runs in data 8 | last 3: 20 Aug York Flat 7f Good To Soft 9/18; 14 Oct Kempton (AW) Flat 8f Standard / Slow 4/7 fig 72; 31 Oct Southwell (AW) Flat 8f Standard 2/7 fig 75
    DATA against: Trainer 0 wins from 14 runs, last 14 days

## 5:00 Kempton (AW) | race_id rac_32306104779 | Try Unibet's New Smartview Racecards Handicap Stakes
Flat | Class 5 | 7f | going Standard / Slow | AW | 10 runners | rating band 0-70 | age 3yo+
DATA pace: Even - Two likely leaders (Rory's Royale, Dion Baker). A fair, even gallop is most likely.
- Split Elevens (hrs_21713517) | 8yo G | 136lb | OR 67 | draw 6 | jockey Billy Loughnane | trainer John Butler (14d 4/19) | headgear - | last run 6 days | form 222231 | MARKET 34.4% | 09:00 median 2.50 | Matchbook 2.70
    comment: Fresh from a win last time out, and a third two starts back, Split Elevens is consistent, having finished in the first three in all six recent runs, and he has run over today's trip and going. The risk is a quick return after just six days, plus 136 lb from draw 6.
    DATA: model 18.4% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 28 Oct Kempton (AW) Flat 7f Standard / Slow 2/13 fig 70; 16 Nov Wolverhampton (AW) Flat 7f Standard 3/11 fig 72; 25 Nov Kempton (AW) Flat 7f Standard / Slow 1/13 fig 76
    DATA for: Best recent form figure 76, 13 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Trainer 21% wins (4/19), last 14 days; Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Kimbara (hrs_49141813) | 3yo G | 134lb | OR 69 | draw 4 | jockey George Wood | trainer Richard Spencer (14d 0/2) | headgear - | last run 40 days | form 230376 | MARKET 25.1% | 09:00 median 3.25 | Matchbook 3.80
    comment: The risk is a sixth and a seventh in his last two outings after 40 days off.
    DATA: model 10.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 15 Aug Lingfield Flat 6f Standard 3/8; 12 Oct Yarmouth Flat 6f Good To Soft 7/13; 22 Oct Newmarket Flat 6f Soft 6/12 fig 68
    DATA for: Best recent form figure 68, 5 lb above field average
- Rory's Royale (hrs_57686923) | 4yo G | 135lb | OR 70 | draw 8 | jockey Sean Levey | trainer Simon Hodgson (14d 1/5) | headgear b | last run 42 days | form -46231 | MARKET 10.8% | 09:00 median 7.00 | Matchbook 9.40
    comment: Rory's Royale arrives a last-time-out winner, with a third and a second in the two runs before that, and he has run over today's trip and on this going before.
    DATA: model 22.2% | style Leader (led 23% of runs) | runs in data 5 | last 3: 7 Sep Windsor Flat 6.1f Good 2/13; 12 Oct Kempton Flat 6f Standard To Slow 3/10; 20 Oct Yarmouth Flat 6f Soft 1/8 fig 71
    DATA for: Best recent form figure 71, 8 lb above field average; Trainer 20% wins (1/5), last 14 days; Good recent finishing positions
- Because We Can (hrs_54494447) | 3yo G | 136lb | OR 65 | draw 10 | jockey Lewis Edmunds | trainer Michael Keady (14d 1/5) | headgear b | last run 8 days | form 159531 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 9.60
    comment: Fresh from a win last time out just eight days ago, he also scored six starts back, though a ninth and a fifth in between show his consistency can wobble.
    DATA: model 15.9% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 24 Sep Southwell Flat 7.1f Standard 5/9; 7 Oct Kempton Flat 7f Standard To Slow 3/14; 23 Nov Wolverhampton (AW) Flat 7f Standard 1/11 fig 67
    DATA for: Best recent form figure 67, 4 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Good recent finishing positions
- West Byfleet (hrs_63809431) | 3yo G | 130lb | OR 65 | draw 5 | jockey Rob Hornby | trainer Jack Channon (14d 0/12) | headgear t | last run 15 days | form 245608 | MARKET 6.5% | 09:00 median 12.00 | Matchbook 15.50
    comment: West Byfleet has been fading through his recent form, from a second six starts back to an eighth last time out, and he is yet to win in that spell, though he has run over today's trip and is back quickly after 15 days.
    DATA: model 2.9% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 1 Oct Nottingham Flat 8.3f Good 6/9; 26 Oct Leicester Flat 8f Soft 10/10; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 8/12 fig 60
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Poor recent finishing positions
- Dion Baker (hrs_27206634) | 7yo G | 133lb | OR 68 | draw 7 | jockey Darragh Keenan | trainer Michael Wigham (14d 0/4) | headgear - | last run 10 days | form 829485 | MARKET 4.2% | 09:00 median 21.00 | Matchbook 23.00
    comment: Fit after just ten days, Dion Baker was fifth last time out and a second five starts back is the best of his recent efforts, though he is winless in his last six and was eighth two starts ago.
    DATA: model 8.7% | style Leader (led 79% of runs) | runs in data 17 | last 3: 1 Sep Brighton Flat 7f Good 4/6; 28 Sep Brighton Flat 8f Good To Firm 8/10; 21 Nov Lingfield (AW) Flat 8f Standard 5/11 fig 68
    DATA for: Best recent form figure 68, 5 lb above field average; Has won at this trip or further
- Lerwick (hrs_31550428) | 6yo G | 132lb | OR 67 | draw 9 | jockey Jonny Peate | trainer Mark Loughnane (14d 1/21) | headgear /bes | last run 14 days | form 717754 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    comment: The main risk is a yard out of form at 1/21 in the last fortnight, with only one win in his last six.
    DATA: model 7.2% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 18 Sep Wolverhampton Flat 7.2f Standard 7/12; 17 Oct Southwell (AW) Flat 7f Standard 5/9 fig 65; 17 Nov Southwell (AW) Flat 7f Standard 4/9 fig 63
    DATA for: Has won at this trip or further
- London Is Blue (hrs_49141001) | 3yo G | 133lb | OR 68 | draw 1 | jockey Finley Marsh | trainer Richard Hughes (14d 1/12) | headgear h (1st time) | last run 29 days | form 420256 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 50.00
    comment: London Is Blue is winless in his last six and was only sixth last time out, which makes him hard to fancy, though a second three starts back and another five starts back show he can get involved.
    DATA: model 6.7% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 15 Aug Lingfield Flat 5f Standard 2/4; 1 Sep Brighton Flat 5.3f Good 5/6; 2 Nov Chelmsford (AW) Flat 5f Standard 6/7 fig 58
    DATA for: First-time headgear
    DATA against: Best recent form figure 58, 5 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights)
- Back At One (hrs_65068941) | 3yo G | 123lb | OR 58 | draw 2 | jockey Rhys Clutterbuck | trainer Jamie Moore & Josh Moore (14d 6/34) | headgear - | last run 12 days | form 765540 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 55.00
    comment: Winless in his last six, Back At One was unplaced last time out and has finished no better than a fourth two starts back, so he is hard to fancy.
    DATA: model 5.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 27 Jul Southwell Flat 8.1f Standard 5/13; 28 Sep Wolverhampton Flat 9.5f Standard 4/11; 19 Nov Lingfield (AW) Flat 7f Standard 11/13 fig 48
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 48, 15 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Official rating 58, 8 lb below field average
- Receipt (hrs_58412144) | 4yo G | 127lb | OR 62 | draw 3 | jockey Callum Hutchinson | trainer Tom Ellis (14d 0/13) | headgear h | last run 15 days | form 098000 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 100.00
    comment: Receipt is winless in his last six, unplaced in each of his last three and with an eighth and a ninth before that, so he is hard to fancy.
    DATA: model 2.2% | style Held up (led 8% of runs) | runs in data 10 | last 3: 21 Oct Kempton (AW) Flat 6f Standard / Slow 12/12 fig 39; 4 Nov Kempton (AW) Flat 6f Standard / Slow 10/11 fig 49; 16 Nov Wolverhampton (AW) Flat 7f Standard 10/11 fig 27
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 49, 14 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Trainer 0 wins from 13 runs, last 14 days; Last-run finishing speed -7.7% vs that field (faded); Poor recent finishing positions

## 5:30 Kempton (AW) | race_id rac_32306106716 | Unibet's New VAR Goal Guarantee Fillies' Handicap Stakes (London Mile Series Qualifier)
Flat | Class 4 | 1m | going Standard / Slow | AW | 6 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Um Wadi (hrs_41503805) | 5yo M | 138lb | OR 76 | draw 5 | jockey Billy Loughnane | trainer George Boughey (14d 6/30) | headgear t | last run 7 days | form 387012 | MARKET 43.9% | 09:00 median 2.00 | Matchbook 2.24
    comment: Um Wadi arrives in cracking nick, a second last time out following a win two starts back, and she's back quickly after only seven days.
    DATA: model 24.4% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 26 Jun Curragh Flat 7f Good 16/17; 3 Nov Wolverhampton (AW) Flat 8.5f Standard 1/6 fig 73; 24 Nov Wolverhampton (AW) Flat 7f Standard 2/10 fig 76
    DATA for: Best recent form figure 76, 6 lb above field average; Official rating 76, 5 lb above field average; Trainer 20% wins (6/30), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Maria da Silva (hrs_49141575) | 3yo F | 135lb | OR 74 | draw 2 | jockey Jason Watson | trainer Andrew Balding (14d 4/42) | headgear - | last run 9 days | form 144512 | MARKET 26.9% | 09:00 median 3.50 | Matchbook 3.50
    comment: Second last time out and a winner two starts back, Maria da Silva is sharply in form after just nine days off, and she has run over today's trip and going before. The risk is her 135 lb, a hefty burden to carry from stall two.
    DATA: model 34.0% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 12 Oct Newcastle Flat 8f Standard 5/11; 28 Oct Kempton (AW) Flat 8f Standard / Slow 1/9 fig 73; 22 Nov Lingfield (AW) Flat 8f Standard 2/9 fig 73
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Goomah (hrs_55700806) | 3yo F | 128lb | OR 67 | draw 3 | jockey David Egan | trainer John Butler (14d 4/19) | headgear - | last run 34 days | form 308335 | MARKET 11.2% | 09:00 median 7.00 | Matchbook 9.80
    DATA: model 14.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 23 Sep Kempton Flat 8f Standard To Slow 3/10; 12 Oct Newcastle Flat 8f Standard 3/11; 28 Oct Kempton (AW) Flat 8f Standard / Slow 5/9 fig 64
    DATA for: Trainer 21% wins (4/19), last 14 days; Good recent finishing positions
    DATA against: Best recent form figure 64, 6 lb below field average
- Callisto Dream (hrs_44975511) | 4yo F | 137lb | OR 75 | draw 1 | jockey Kieran Shoemark | trainer Edward Bethell (14d 1/13) | headgear p (1st time) | last run 27 days | form 7-1807 | MARKET 7.6% | 09:00 median 12.00 | Matchbook 13.00
    comment: The main risk is a poor recent run, with a seventh last time out and an eighth three starts back.
    DATA: model 9.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 6 Sep York Flat 7.9f Good To Soft 8/19; 28 Sep Hamilton Flat 8.3f Soft 13/13; 4 Nov Nottingham Flat 8.5f Soft 7/14 fig 72
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Poor recent finishing positions
- Medway Queen (hrs_53294409) | 4yo F | 129lb | OR 67 | draw 4 | jockey Lewis Edmunds | trainer William Muir & Chris Grassick (14d 0/9) | headgear - | last run 34 days | form 2-2356 | MARKET 6.9% | 09:00 median 13.00 | Matchbook 15.00
    comment: Medway Queen is yet to win in her last five starts but has been placed in three of them, including a second four and five starts back, and she has run over today's trip and going.
    DATA: model 11.6% | style Held up (led 3% of runs) | runs in data 4 | last 3: 7 Oct Nottingham Flat 10.2f Good To Soft 3/13; 22 Oct Southwell (AW) Flat 8f Standard 5/10 fig 63; 28 Oct Kempton (AW) Flat 8f Standard / Slow 6/9 fig 63
    DATA against: Best recent form figure 63, 7 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Moostar (hrs_41305061) | 4yo F | 129lb | OR 67 | draw 6 | jockey Jack Doughty | trainer James Owen (14d 5/44) | headgear t | last run 12 days | form 891724 | MARKET 3.5% | 09:00 median 26.00 | Matchbook 29.00
    comment: She has run over today's trip, but 129 lb from draw 6 is a hefty burden.
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 13 | last 3: 16 Oct Redcar Flat 7f Good 7/18 fig 68; 2 Nov Chelmsford (AW) Flat 7f Standard 2/8 fig 70; 19 Nov Lingfield (AW) Flat 6f Standard 4/5 fig 59
    DATA against: Pace: steady gallop likely, hard to come from off the pace

## 6:00 Kempton (AW) | race_id rac_32306108653 | Try Unibet's Superboosts Handicap Stakes (London Middle Distance Series Qualifier)
Flat | Class 6 | 1m2f219y | going Standard / Slow | AW | 14 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Somkiyr (hrs_58380301) | 5yo G | 134lb | OR 62 | draw 7 | jockey Cieren Fallon | trainer Andy Irvine (14d 0/4) | headgear b (1st time) | last run 10 days | form 88D604 | MARKET 16.1% | 09:00 median 5.50 | Matchbook 5.30 | CHECK (skip line 5.22)
    DATA: model 5.0% | style Held up (led 4% of runs) | runs in data 10 | last 3: 14 Jun Salisbury Flat 9.9f Good 6/10; 4 Nov Nottingham Flat 8.5f Soft 13/15; 21 Nov Lingfield (AW) Flat 12f Standard 4/12 fig 62
    DATA for: First-time headgear
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Crimson Rambler (hrs_55916203) | 3yo G | 130lb | OR 61 | draw 10 | jockey Kieran Shoemark | trainer Matt Crawley (14d 0/3) | headgear - | last run 27 days | form 255365 | MARKET 15.2% | 09:00 median 5.50 | Matchbook 5.80
    comment: Crimson Rambler has been consistent without a win, finishing fifth last time out and a third three starts back, and he has run over today's trip and going before.
    DATA: model 9.0% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 1 Oct Nottingham Flat 10.2f Good 3/14; 20 Oct Yarmouth Flat 10f Soft 6/15 fig 61; 4 Nov Nottingham Flat 8.5f Soft 5/15 fig 54
    DATA for: Last-run finishing speed +5.8% vs that field (finished strongly)
- Darn Hot Dame (hrs_59246866) | 3yo F | 130lb | OR 61 | draw 1 | jockey Sean Levey | trainer Tom Ward (14d 0/5) | headgear - | last run 141 days | form 535143 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 6.00
    comment: Darn Hot Dame was third last time out, and a winner three starts back, but she returns after 141 days off and carries 130 lb from stall one, which makes her hard to fancy.
    DATA: model 8.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 23 May Windsor Flat 11.4f Good To Firm 1/14; 19 Jun Goodwood Flat 12f Good 4/8; 13 Jul Windsor Flat 10f Good To Firm 3/5
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 141-day break; Pace: steady gallop likely, hard to come from off the pace
- Jack Andrea (hrs_42226240) | 4yo G | 135lb | OR 63 | draw 4 | jockey Rob Hornby | trainer Des Donovan (14d 1/5) | headgear - | last run 171 days | form 121131 | MARKET 10.3% | 09:00 median 6.00 | Matchbook 11.50
    comment: Jack Andrea has won four of his last six, including last time out, but that came 171 days ago and he now carries 135 lb off an official mark of 63.
    DATA: model 16.2% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 5 Apr Southwell Flat 12.1f Standard 1/10; 28 Apr Southwell Flat 12.1f Standard 3/10; 13 Jun Leicester Flat 11.8f Good 1/9
    DATA for: Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +4.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 171-day break
- Kurios Lady (hrs_58005640) | 4yo F | 135lb | OR 63 | draw 11 | jockey George Wood | trainer Michael Madgwick (14d 0/0) | headgear p (1st time) | last run 17 days | form 556368 | MARKET 7.1% | 09:00 median 10.00 | Matchbook 14.50
    comment: Kurios Lady is winless in her last six, with an eighth last time out following a sixth, though a third three starts back shows she can get involved.
    DATA: model 5.4% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 23 Sep Kempton Flat 11f Standard To Slow 6/14; 4 Nov Kempton (AW) Flat 12f Standard / Slow 8/14 fig 61; 14 Nov Windsor Hurdle 16f Good 12/14
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions
- Albus Anne (hrs_25664877) | 7yo M | 137lb | OR 65 | draw 13 | jockey Charlie Tucker(7) | trainer Jimmy Fox (14d 0/0) | headgear h | last run 33 days | form 466316 | MARKET 5.9% | 09:00 median 11.00 | Matchbook 20.00
    comment: Albus Anne won two starts back and was third three starts back, and she has run over today's trip and going before, so this 33-day break looks well timed.
    DATA: model 17.8% | style Held up (led 5% of runs) | runs in data 6 | last 3: 1 Oct Salisbury Flat 9.9f Soft 3/12; 8 Oct Bath Flat 10.2f Good 1/9; 29 Oct Bath Flat 10f Soft 6/12 fig 64
    DATA for: Good recent finishing positions
    DATA against: Aged 7, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Just Queen High (hrs_53602290) | 4yo F | 135lb | OR 63 | draw 14 | jockey Billy Loughnane | trainer Ian Williams (14d 3/37) | headgear p | last run 6 days | form 970289 | MARKET 5.6% | 09:00 median 13.00 | Matchbook 17.50
    comment: Just Queen High is yet to win in her last six starts, with a ninth last time out and an eighth before that, though a second three starts back shows she has ability. She has run over today's trip and going, but turning out again after six days and carrying 135 lb from draw 14 makes this a tall order.
    DATA: model 13.9% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 29 Oct Bath Flat 8f Soft 2/14 fig 74; 4 Nov Nottingham Flat 8.5f Soft 8/15 fig 44; 25 Nov Kempton (AW) Flat 11f Standard / Slow 9/11 fig 50
    DATA for: Best recent form figure 74, 14 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped)
    DATA against: Last-run finishing speed -3.0% vs that field (faded)
- Lux Aeterna (hrs_52054429) | 3yo G | 134lb | OR 65 | draw 8 | jockey Robert Havlin | trainer Lydia Richards (14d 0/1) | headgear - | last run 91 days | form -16076 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 18.50
    comment: Lux Aeterna has finished sixth and seventh in his last two outings and hasn't won since a victory five starts back, while a 91-day absence raises fitness questions.
    DATA: model 3.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 23 May Windsor Flat 8.1f Good To Firm 10/10; 6 Jul Wolverhampton Flat 8.6f Standard 7/12; 1 Sep Wolverhampton Flat 9.5f Standard 6/6
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Poor recent finishing positions; Returns from a 91-day break
- Rogue Sea (hrs_35039361) | 6yo G | 130lb | OR 58 | draw 3 | jockey Charles Bishop | trainer John & Rhys Flint (14d 0/2) | headgear - | last run 15 days | form 57-807 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 18.50
    comment: Rogue Sea has been beaten in each of his last five starts, finishing seventh last time out and with a fifth five starts back his best effort, though he has run over today's trip and returns after just 15 days.
    DATA: model 2.0% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 8 Oct Bath Flat 10.2f Good 8/8; 29 Oct Bath Flat 8f Soft 10/14 fig 46; 16 Nov Wolverhampton (AW) Flat 12f Standard 7/11 fig 54
    DATA against: Best recent form figure 54, 6 lb below field average; Poor recent finishing positions
- Sixfiveseven (hrs_37701629) | 6yo G | 134lb | OR 62 | draw 5 | jockey Nicola Currie | trainer Barry Brennan (14d 0/4) | headgear tp | wind surgery | last run 27 days | form /96476 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 19.00
    DATA: model 7.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 4 Jun Ffos Las Flat 8f Good To Soft 4/11; 14 Jun Salisbury Flat 9.9f Good 7/10; 4 Nov Nottingham Flat 8.5f Soft 6/15 fig 55
    DATA for: Last-run finishing speed +3.8% vs that field (finished strongly)
    DATA against: Best recent form figure 55, 5 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Musical Accord (hrs_63741993) | 3yo F | 132lb | OR 63 | draw 2 | jockey Rhys Clutterbuck | trainer Ralph Beckett (14d 4/15) | headgear p (1st time) | last run 64 days | form 76670 | MARKET 4.4% | 09:00 median 19.00 | Matchbook 21.00
    comment: Musical Accord is hard to fancy, winless in her last five and finishing no better than sixth in that spell, with an unplaced effort last time out 64 days ago.
    DATA: model 4.6% | style Held up (led 5% of runs) | runs in data 5 | last 3: 4 Jun Lingfield Flat 10f Standard 6/13; 29 Aug Beverley Flat 9.9f Soft 7/8; 28 Sep Wolverhampton Flat 9.5f Standard 10/11
    DATA for: Trainer 27% wins (4/15), last 14 days; First-time headgear
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Paniolo Creek (hrs_65974489) | 5yo H | 131lb | OR 59 | draw 12 | jockey Josephine Gordon | trainer Keiran Burke (14d 0/2) | headgear - | last run 57 days | form 755 | MARKET 3.3% | 09:00 median 19.00 | Matchbook 40.00
    comment: Paniolo Creek is winless in his last three, finishing fifth last time out, a fifth two starts back and a seventh three starts back, and returns after 57 days off.
    DATA: model 1.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 30 Jun Salisbury Flat 9.9f Good To Firm 7/7; 27 Aug Lingfield Flat 8f Standard 5/7; 5 Oct Kempton Flat 12f Standard To Slow 5/7
- White Storm (hrs_62169870) | 3yo G | 134lb | OR 65 | draw 6 | jockey Jack Doughty | trainer Clare Hobson (14d 0/6) | headgear - | last run 80 days | form 25679 | MARKET 1.4% | 09:00 median 67.00 | Matchbook 70.00
    comment: White Storm has been going the wrong way since a second five starts back, with a ninth last time out and an 80-day break to overcome, though he has run over today's trip and going before.
    DATA: model 3.1% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 14 Jul Leicester Flat 10f Good To Firm 6/6; 18 Aug Wolverhampton Flat 14f Standard 7/9; 12 Sep Lingfield Flat 12f Standard 9/9
    DATA against: Last-run finishing speed -10.4% vs that field (faded); Poor recent finishing positions
- Kashel Spring (hrs_52087168) | 4yo F | 135lb | OR 63 | draw 9 | jockey William Cox | trainer Gary Brown (14d 0/3) | headgear - | last run 48 days | form -56708 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 160.00
    comment: Kashel Spring has been beaten in each of her last five starts, finishing eighth last time out, and she has run over today's trip before.
    DATA: model 2.6% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 18 Aug Roscommon Flat 10.4f Good To Yielding 7/10; 8 Sep Galway Flat 12f Soft 14/15; 14 Oct Kempton (AW) Flat 11f Standard / Slow 8/9 fig 51
    DATA against: Best recent form figure 51, 9 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 6:30 Kempton (AW) | race_id rac_32306110590 | Try Unibet's New Improved Acca Boosts Handicap Stakes (London Stayers' Series Qualifier)
Flat | Class 6 | 1m7f218y | going Standard / Slow | AW | 12 runners | rating band 0-60 | age 3yo+
DATA pace: Even - Two likely leaders (Calshot Spit, Sueshine). A fair, even gallop is most likely.
- Chilli King (hrs_63323694) | 3yo G | 134lb | OR 60 | draw 7 | jockey Charles Bishop | trainer Emma Lavelle (14d 4/24) | headgear v (1st time) | last run 9 days | form 76054 | MARKET 23.2% | 09:00 median 3.50 | Matchbook 3.95 | CHECK (skip line 3.32)
    comment: Chilli King arrives fresh from a fourth last time out just nine days ago, with a fifth two starts back showing a gradual upward trend, and he has run over today's trip. Yet to win in his last five, he carries 134 lb off 60, which is the main risk.
    DATA: model 17.7% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 26 Sep Southwell Flat 11.1f Standard 10/13; 22 Oct Southwell (AW) Flat 14f Standard 5/12 fig 59; 22 Nov Lingfield (AW) Flat 16f Standard 4/8 fig 59
    DATA for: Best recent form figure 59, 7 lb above field average; Official rating 60, 10 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly); First-time headgear
- Winston's Oath (hrs_59367259) | 4yo G | 124lb | OR 39 | draw 2 | jockey Cieren Fallon | trainer James Owen (14d 5/44) | headgear - | last run 25 days | form 4467 | MARKET 21.1% | 09:00 median 3.50 | Matchbook 4.80
    comment: On the plus side, he's only 25 days since his last run and sits on a lowly official mark of 39.
    DATA: model 11.1% | style Prominent (led 23% of runs) | runs in data 15 | last 3: 3 Oct Fontwell Hurdle 19.1f Good 1/9; 13 Oct Southwell Hurdle 20.4f Good 3/11; 6 Nov Fontwell Hurdle 17.5f Good 3/10 fig 86
    DATA for: Good recent finishing positions; Carries 5 lb less than average
    DATA against: Official rating 39, 10 lb below field average
- Calshot Spit (hrs_37446850) | 6yo G | 138lb | OR 59 | draw 4 | jockey George Bass | trainer Sheena West (14d 0/3) | headgear - | last run 9 days | form 18/922 | MARKET 19.0% | 09:00 median 4.50 | Matchbook 4.70
    comment: Calshot Spit comes here in good heart, a runner-up last time out and again two starts back, and he's back quickly after just nine days, having run over today's trip before.
    DATA: model 31.5% | style Prominent (led 54% of runs) | runs in data 7 | last 3: 8 Oct Bath Flat 17.1f Good 2/12; 3 Nov Lingfield Hurdle 19.5f Good 4/9 fig 101; 22 Nov Lingfield (AW) Flat 16f Standard 2/8 fig 62
    DATA for: Best recent form figure 62, 10 lb above field average; Official rating 59, 10 lb above field average; Good recent finishing positions
    DATA against: Carries 9 lb more than average
- Hello Sweety (hrs_43826860) | 5yo M | 131lb | OR 52 | draw 12 | jockey Millie Wonnacott(5) | trainer Stuart Edmunds (14d 2/13) | headgear t | last run 36 days | form 80/7-6 | MARKET 11.5% | 09:00 median 7.00 | Matchbook 8.40
    comment: Hello Sweety is winless in her last four, though a sixth last time out, after a seventh two starts back, hints at a slight upward trend, and she has run on today's going before.
    DATA: model 8.8% | style Held up (led 8% of runs) | runs in data 9 | last 3: 8 Sep Bangor-on-Dee Hurdle 16.7f Good 1/6; 17 Oct Stratford Hurdle 16.5f Good PU/6; 26 Oct Hereford Hurdle 16f Good To Firm 3/6 fig 106
- Sneaky Blinder (hrs_37164218) | 5yo G | 133lb | OR 54 | draw 10 | jockey William Carson | trainer Robert Stephens (14d 0/5) | headgear p | last run 50 days | form 573274 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.50
    comment: Fourth last time out and a second three starts back show Sneaky Blinder can run into the frame, and he has run over today's trip and going, but he is yet to win in his last six and returns after 50 days off. Carrying 133 lb off 54, he looks a midfield sort.
    DATA: model 4.0% | style Held up (led 4% of runs) | runs in data 10 | last 3: 18 Aug Chepstow Flat 12f Good To Firm 2/2; 27 Aug Ffos Las Flat 16f Good 7/7; 12 Oct Kempton Flat 16f Standard To Slow 4/9
    DATA for: Has won at this trip or further
- Zooks (hrs_34915160) | 6yo M | 125lb | OR 46 | draw 1 | jockey Billy Loughnane | trainer Ian Williams (14d 3/37) | headgear - | last run 193 days | form 785376 | MARKET 5.4% | 09:00 median 13.00 | Matchbook 21.00
    comment: Zooks is winless in her recent runs, with a sixth last time out and a third three starts back her best finish, and she returns after 193 days off.
    DATA: model 3.5% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 13 Mar Southwell Flat 14.1f Standard 3/10; 7 May Southwell Flat 16.5f Standard 7/9; 22 May Bath Flat 14f Good To Firm 6/10
    DATA against: Returns from a 193-day break
- Mostly Mozart (hrs_41782433) | 5yo G | 125lb | OR 46 | draw 9 | jockey William Cox | trainer Tom Britten (14d 0/0) | headgear v (1st time) | last run 344 days | form 69792- | MARKET 4.8% | 09:00 median 13.00 | Matchbook 29.00
    comment: Mostly Mozart is hard to fancy after a 344-day absence, with a ninth, a seventh and another ninth in the three runs before a second last time out, and he is yet to win in his last five starts.
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 344-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- It's Life (hrs_412692931) | 4yo F | 134lb | OR 55 | draw 5 | jockey Charlie Tucker(7) | trainer Kathy Turner (14d 0/2) | headgear - | last run 29 days | form 9-1250 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 40.00
    comment: It's Life bounced back from a ninth with a win four starts back and a second three starts back, but she has since tailed off to a fifth, then unplaced last time, and 134 lb is a big weight for an official mark of 55.
    DATA: model 8.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 5 Aug Brighton Flat 9.9f Good To Firm 2/6; 24 Aug Brighton Flat 9.9f Good To Firm 5/7; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 11/12 fig 42
    DATA for: Official rating 55, 6 lb above field average
    DATA against: Best recent form figure 42, 10 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights)
- Brodie's Boy (hrs_37658999) | 5yo G | 131lb | OR 52 | draw 11 | jockey Nicola Currie | trainer Barry Brennan (14d 0/4) | headgear - | last run 28 days | form 847779 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 42.00
    comment: The risk is obvious, though: he has finished no better than a fourth five starts back and was a ninth last time out.
    DATA: model 4.7% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 24 Jul Chepstow Flat 10f Good To Firm 7/9; 13 Oct Wolverhampton Flat 12.2f Standard 7/11; 3 Nov Wolverhampton (AW) Flat 12f Standard 9/11 fig 45
    DATA against: Best recent form figure 45, 7 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Girls Night Out (hrs_45095204) | 4yo F | 133lb | OR 54 | draw 8 | jockey Robert Havlin | trainer Lydia Richards (14d 0/1) | headgear - | last run 50 days | form 4635-7 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 50.00
    comment: The risk is a seventh last time out and a 50-day absence, with 133 lb to carry.
    DATA: model 4.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 12 Oct Kempton Flat 16f Standard To Slow 7/9
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Sunset In Paris (hrs_22450239) | 8yo G | 124lb | OR 41 | draw 6 | jockey Ben Ffrench Davis(5) | trainer J. R. Jenkins (14d 1/9) | headgear - | last run 96 days | form 994560 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 140.00
    comment: Sunset In Paris is winless in his last six, with an unplaced effort last time out and a ninth five starts back, and a 96-day absence adds to the doubts.
    DATA: model 1.0% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 26 Jun Yarmouth Flat 10.1f Good To Firm 5/7; 8 Jul Yarmouth Flat 10.1f Good To Firm 6/7; 27 Aug Lingfield Flat 10f Standard 11/13
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 41, 8 lb below field average; Last-run finishing speed -3.6% vs that field (faded); Returns from a 96-day break; Aged 8, older than most of this field
- Sueshine (hrs_55484548) | 3yo F | 119lb | OR 36 | draw 3 | jockey Josephine Gordon | trainer Kathy Turner (14d 0/2) | headgear b | wind surgery | last run 49 days | form 77-60 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 280.00
    comment: Sueshine is hard to fancy: she was unplaced last time out and has finished a sixth, then a seventh, then another seventh before that, so she is winless in her last four starts.
    DATA: model 0.6% | style Leader (led 38% of runs) | runs in data 2 | last 3: 18 Aug Wolverhampton Flat 9.5f Standard 6/6; 13 Oct Wolverhampton Flat 12.2f Standard 11/11
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 36, 14 lb below field average; Last-run finishing speed -6.9% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
