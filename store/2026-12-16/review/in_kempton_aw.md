# Card review packet: Kempton (AW), 2026-12-16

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


## 4:15 Kempton (AW) | race_id rac_32307712489 | Set Your Limits With Unibet Handicap Stakes
Flat | Class 6 | 6f | going Standard To Slow | AW | 12 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Dashing Donkey (hrs_39940719) | 5yo G | 135lb | OR 60 | draw 10 | jockey Billy Loughnane | trainer William Stone (14d 0/2) | headgear - | last run 20 days | form 049331 | MARKET 27.9% | 09:00 median 3.00 | Matchbook 3.15 | CHECK (skip line 2.85)
    comment: Fresh from a win last time out and a third two starts back, the gelding returns after 20 days having run over today's trip and going before.
    DATA: model 16.5% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 18 Aug Lingfield Flat 6f Standard 3/9; 20 Oct Yarmouth Flat 6f Soft 3/9 fig 56; 26 Nov Chelmsford (AW) Flat 6f Standard 1/11 fig 64
    DATA for: Best recent form figure 64, 13 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Lazzar (hrs_44816562) | 4yo G | 133lb | OR 58 | draw 3 | jockey Joe Leavy | trainer Charlie Wallis (14d 0/4) | headgear - | last run 24 days | form 645456 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 6.80
    comment: The risk is a winless run, with a sixth last time out and no finish better than fourth in his last six.
    DATA: model 10.0% | style Midfield (led 3% of runs) | runs in data 18 | last 3: 3 Oct Southwell Flat 6.1f Standard 4/13; 28 Oct Kempton (AW) Flat 6f Standard / Slow 5/11 fig 60; 22 Nov Lingfield (AW) Flat 5f Standard 6/10 fig 55
    DATA for: Best recent form figure 60, 9 lb above field average; Has won at this trip or further
- The Coffee Pod (hrs_36515787) | 5yo G | 135lb | OR 60 | draw 8 | jockey Lewis Edmunds | trainer William Muir & Chris Grassick (14d 1/6) | headgear - | last run 42 days | form 875328 | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.00
    comment: The Coffee Pod finished eighth last time out after a second two starts back, and he has run over today's trip and going before.
    DATA: model 15.3% | style Unknown | runs in data 6 | last 3: 4 Aug Ffos Las Flat 6f Good 3/7; 12 Aug Ffos Las Flat 5f Good 2/8; 4 Nov Kempton (AW) Flat 6f Standard / Slow 8/11 fig 55
    DATA for: Good recent finishing positions
- Ararat (hrs_31966298) | 6yo G | 130lb | OR 55 | draw 1 | jockey Robert Havlin | trainer Rachel Cook & John Bridger (14d 0/5) | headgear p | last run 7 days | form 666709 | MARKET 12.4% | 09:00 median 5.00 | Matchbook 9.80
    comment: Ararat is yet to win in his last six starts, finishing ninth last time out and no better than a sixth in that run, though he has run over today's trip and going and turns out quickly after seven days.
    DATA: model 6.3% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 5 Oct Kempton Flat 7f Standard To Slow 7/13; 19 Nov Lingfield (AW) Flat 7f Standard 10/13 fig 46; 9 Dec Kempton (AW) Flat 7f Standard / Slow 9/11 fig 44
    DATA against: Best recent form figure 46, 5 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Two And Two (hrs_59609830) | 3yo F | 135lb | OR 60 | draw 9 | jockey Marco Ghiani | trainer Simon Hodgson (14d 0/5) | headgear - | last run 7 days | form 748618 | MARKET 10.2% | 09:00 median 8.00 | Matchbook 9.20
    comment: On the plus side, she did win two starts back, has run over today's trip and is back quickly after seven days.
    DATA: model 13.8% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 19 Nov Lingfield (AW) Flat 7f Standard 6/13 fig 54; 24 Nov Lingfield (AW) Flat 7f Standard 1/11 fig 57; 9 Dec Lingfield (AW) Flat 7f Standard 8/12 fig 54
    DATA for: Best recent form figure 57, 6 lb above field average; Has won at this trip or further
- Victory Sound (hrs_39961719) | 4yo G | 132lb | OR 57 | draw 7 | jockey Ben Ffrench Davis(5) | trainer Mark Usher (14d 0/13) | headgear hp | last run 11 days | form 326165 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 13.50
    comment: Beaten in his last two, a fifth last time out and a sixth before that, Victory Sound has to bounce back quickly after just 11 days off, though he has run over today's trip and going and won three starts back.
    DATA: model 8.5% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 25 Nov Newcastle (AW) Flat 7f Standard 1/12 fig 59; 2 Dec Newcastle (AW) Flat 7f Standard 6/10 fig 48; 5 Dec Newcastle (AW) Flat 7f Standard 5/8 fig 54
    DATA for: Best recent form figure 59, 8 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 13 runs, last 14 days
- Master Dandy (hrs_29917888) | 6yo G | 127lb | OR 52 | draw 2 | jockey Millie Wonnacott(5) | trainer Daisy Hitchins (14d 2/3) | headgear tp | last run 39 days | form 035640 | MARKET 3.7% | 09:00 median 21.00 | Matchbook 26.00
    comment: Master Dandy has been well beaten last time out and is winless in his last six, though a third five starts back shows he can hit the frame, and he has run over today's trip and going.
    DATA: model 3.3% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 1 Sep Wolverhampton Flat 5.1f Standard 6/8; 14 Sep Kempton Flat 6f Standard To Slow 4/12; 7 Nov Southwell (AW) Flat 6f Standard 11/11 fig 41
    DATA against: Best recent form figure 41, 10 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Balon d'Or (hrs_34932730) | 5yo G | 133lb | OR 58 | draw 12 | jockey Paddy Bradley | trainer Simon Dow (14d 0/8) | headgear p | last run 7 days | form 159045 | MARKET 3.6% | 09:00 median 17.00 | Matchbook 36.00
    comment: The risk is a lone win in his last six, six starts back.
    DATA: model 4.7% | style Held up (led 3% of runs) | runs in data 11 | last 3: 15 Oct Brighton Flat 7f Good 12/13 fig 13; 28 Oct Kempton (AW) Flat 6f Standard / Slow 4/11 fig 59; 9 Dec Lingfield (AW) Flat 5f Standard 5/8 fig 50
    DATA for: Best recent form figure 59, 8 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Havana Halo (hrs_43508346) | 4yo F | 124lb | OR 49 | draw 11 | jockey David Egan | trainer Dominic Ffrench Davis (14d 0/2) | headgear tp | last run 15 days | form 278088 | MARKET 3.4% | 09:00 median 23.00 | Matchbook 30.00
    comment: Havana Halo is winless in her last six, with three eighths and a seventh in her last five outings, so she is hard to fancy.
    DATA: model 1.8% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 19 Oct Bath Flat 8f Good To Soft 11/14 fig 37; 3 Nov Wolverhampton (AW) Flat 7f Standard 8/10 fig 45; 1 Dec Wolverhampton (AW) Flat 7f Standard 8/9 fig 40
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 45, 6 lb below field average; Official rating 49, 8 lb below field average; Last-run finishing speed -2.8% vs that field (faded); Poor recent finishing positions
- Manhattan Mirage (hrs_35445725) | 5yo G | 129lb | OR 54 | draw 5 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/3) | headgear h | last run 56 days | form 6-7759 | MARKET 3.3% | 09:00 median 23.00 | Matchbook 30.00
    comment: The risk is a ninth last time out and 56 days off, while carrying 129 lb from stall five.
    DATA: model 3.1% | style Held up (led 3% of runs) | runs in data 4 | last 3: 4 Aug Ffos Las Flat 7.4f Good 7/8; 21 Sep Ffos Las Flat 6f Soft 5/7; 21 Oct Kempton (AW) Flat 7f Standard / Slow 9/10 fig 43
    DATA against: Best recent form figure 43, 8 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Jackabi (hrs_55666009) | 3yo G | 135lb | OR 60 | draw 6 | jockey Alfie Redman(7) | trainer Max Comley (14d 0/18) | headgear h | last run 7 days | form 149080 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 120.00
    comment: Jackabi has been in the wars lately, unplaced last time out and no better than an eighth two starts back, though he did win six starts back and has run over today's trip.
    DATA: model 6.4% | style Prominent (led 38% of runs) | runs in data 8 | last 3: 14 Sep Kempton Flat 8f Standard To Slow 10/10; 2 Dec Newcastle (AW) Flat 8f Standard 8/10 fig 54; 9 Dec Kempton (AW) Flat 6f Standard / Slow 11/11 fig 48
    DATA for: Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 18 runs, last 14 days; Poor recent finishing positions
- Faithful Dream (hrs_52451735) | 3yo C | 130lb | OR 55 | draw 4 | jockey Charles Bishop | trainer Joe Ponting (14d 0/1) | headgear b (1st time) | last run 9 days | form 535390 | MARKET 1.0% | 09:00 median 51.00 | Matchbook 220.00
    comment: Winless in his last six, Faithful Dream was unplaced last time and a ninth two starts back, so he is hard to fancy, though he was third three starts back and has run over today's trip and going.
    DATA: model 10.3% | style Midfield (led 23% of runs) | runs in data 10 | last 3: 18 Apr Nottingham Flat 5f Good 3/17; 26 Apr Nottingham Flat 6.1f Good 9/15; 7 Dec Lingfield (AW) Flat 6f Standard 11/11 fig 30
    DATA for: First-time headgear
    DATA against: Best recent form figure 30, 21 lb below field average; Recent figures 25 lb below its current mark (looks high in the weights)

## 4:45 Kempton (AW) | race_id rac_32307714426 | Unibet/EBF Fillies' Novice Stakes (GBB Race)
Flat | Class 4 | 6f | going Standard To Slow | AW | 10 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Drink Free (hrs_17396178961) | 2yo F | 128lb | OR - | draw 2 | jockey Jason Watson | trainer Andrew Balding (14d 8/33) | headgear - | last run 16 days | form 2 | MARKET 47.6% | 09:00 median 1.83 | Matchbook 1.88
    DATA: model 16.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 7f Standard / Slow 2/14 fig 69
    DATA for: Best recent form figure 69, 15 lb above field average; Trainer 24% wins (8/33), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lucky For Baileys (hrs_17395451990) | 2yo F | 128lb | OR - | draw 3 | jockey Callum Shepherd | trainer Charlie Johnston (14d 3/13) | headgear - | last run 21 days | form 2 | MARKET 16.0% | 09:00 median 5.00 | Matchbook 6.00
    DATA: model 14.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 25 Nov Newcastle (AW) Flat 6f Standard 2/8 fig 76
    DATA for: Best recent form figure 76, 22 lb above field average; Trainer 23% wins (3/13), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Bint Shaqwar (hrs_17393261690) | 2yo F | 128lb | OR - | draw 9 | jockey Billy Loughnane | trainer Richard Hughes (14d 3/5) | headgear - | last run - days | form - | MARKET 12.2% | 09:00 median 7.00 | Matchbook 7.60
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 60% wins (3/5), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Zo Zaal (hrs_17395873362) | 2yo F | 128lb | OR - | draw 8 | jockey Sean Levey | trainer Richard Hannon (14d 3/16) | headgear - | last run 16 days | form 3 | MARKET 9.6% | 09:00 median 8.00 | Matchbook 11.00
    DATA: model 14.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 7f Standard / Slow 3/14 fig 62
    DATA for: Best recent form figure 62, 8 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Rhythm Runner (hrs_17395026446) | 2yo F | 128lb | OR - | draw 1 | jockey David Egan | trainer Ollie Sangster (14d 3/14) | headgear - | last run 22 days | form 5 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 18.50
    DATA: model 9.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Nov Lingfield (AW) Flat 6f Standard 5/10 fig 40
    DATA for: Trainer 21% wins (3/14), last 14 days
    DATA against: Best recent form figure 40, 14 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Coconut Stall (hrs_17389221108) | 2yo F | 128lb | OR - | draw 7 | jockey Jack Doughty | trainer Dr Richard Newland (14d 1/12) | headgear - | last run 145 days | form 5 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 42.00
    DATA: model 6.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Jul Sandown Flat 5f Good To Firm 5/8
    DATA against: Returns from a 145-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Perfect Supernova (hrs_17396000608) | 2yo F | 128lb | OR - | draw 5 | jockey Paddy Bradley | trainer Charlie Fellowes (14d 2/4) | headgear - | last run 21 days | form 6 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 6.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Nov Newcastle (AW) Flat 6f Standard 6/8 fig 67
    DATA for: Best recent form figure 67, 13 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Swipe Left (hrs_17396998759) | 2yo F | 128lb | OR - | draw 4 | jockey Joe Leavy | trainer Roger Teal (14d 2/10) | headgear - | last run - days | form - | MARKET 1.9% | 09:00 median 34.00 | Matchbook 100.00
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Letter To Hermione (hrs_17389384859) | 2yo F | 128lb | OR - | draw 10 | jockey George Downing | trainer Ed Walker (14d 0/13) | headgear - | last run 30 days | form 65 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 220.00
    DATA: model 13.4% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 23 Sep Kempton Flat 6f Standard To Slow 6/11; 16 Nov Wolverhampton (AW) Flat 6f Standard 5/13 fig 55
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Last-run finishing speed -2.8% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Deja Vu Diva (hrs_64590757) | 2yo F | 128lb | OR 31 | draw 6 | jockey Marco Ghiani | trainer Clare Hobson (14d 1/3) | headgear p | last run 21 days | form 8968 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 240.00
    DATA: model 3.1% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 4 Jun Lingfield Flat 6f Standard 9/10; 15 Jul Lingfield Flat 6f Good To Firm 6/7; 25 Nov Kempton (AW) Flat 7f Standard / Slow 8/10 fig 12
    DATA against: Best recent form figure 12, 42 lb below field average; Last-run finishing speed -4.4% vs that field (faded); Poor recent finishing positions

## 5:15 Kempton (AW) | race_id rac_32307716363 | Try Unibet's New Racing Bet Builder Fillies' Novice Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m3f219y | going Standard To Slow | AW | 5 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Danseuse (hrs_64812951) | 3yo F | 128lb | OR 79 | draw 5 | jockey Billy Loughnane | trainer Simon Crisford (14d 2/10) | headgear - | last run 14 days | form 322 | MARKET 36.4% | 09:00 median 2.50 | Matchbook 2.60
    DATA: model 31.9% | style Unknown | runs in data 3 | last 3: 19 May Newcastle Flat 12.4f Standard 3/6; 17 Nov Southwell (AW) Flat 12f Standard 2/9 fig 75; 2 Dec Newcastle (AW) Flat 12.5f Standard 2/8 fig 78
    DATA for: Best recent form figure 78, 15 lb above field average; Trainer 20% wins (2/10), last 14 days; Good recent finishing positions
- Wosta (hrs_64325583) | 3yo F | 128lb | OR - | draw 4 | jockey Robert Havlin | trainer John & Thady Gosden (14d 2/11) | headgear - | last run 44 days | form 22 | MARKET 32.2% | 09:00 median 2.75 | Matchbook 3.00
    DATA: model 23.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 Oct Kempton Flat 8f Standard To Slow 2/8; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 2/10 fig 58
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 58, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 12f here
- Maldives (hrs_54463619) | 3yo F | 128lb | OR 79 | draw 3 | jockey Rowan Scott | trainer Kevin Philippart de Foy (14d 0/3) | headgear p (1st time) | last run 51 days | form 26043 | MARKET 20.0% | 09:00 median 4.33 | Matchbook 4.90
    DATA: model 24.8% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 18 Jun Ascot Flat 12f Good To Firm 11/12; 1 Oct Salisbury Flat 9.9f Soft 4/12; 26 Oct Kempton (AW) Flat 12f Standard / Slow 3/9 fig 58
    DATA for: First-time headgear
    DATA against: Best recent form figure 58, 5 lb below field average
- Sister Cecilia (hrs_61975396) | 4yo F | 132lb | OR 71 | draw 1 | jockey David Egan | trainer Hughie Morrison (14d 0/9) | headgear - | last run 16 days | form 343 | MARKET 8.6% | 09:00 median 11.00 | Matchbook 11.00
    DATA: model 9.4% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 7 Sep Windsor Flat 10f Good 3/7; 21 Sep Leicester Flat 10f Good 4/7; 30 Nov Kempton (AW) Flat 11f Standard / Slow 3/6 fig 67
    DATA for: Best recent form figure 67, 4 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Zupa Trupa (hrs_59059294) | 3yo F | 128lb | OR 70 | draw 2 | jockey Marco Ghiani | trainer Stuart Williams (14d 2/10) | headgear p (1st time) | last run 15 days | form 4-33 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 48.00
    DATA: model 10.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 28 Aug Ffos Las Flat 8f Good To Soft 3/5; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 3/7 fig 53
    DATA for: Trainer 20% wins (2/10), last 14 days; Good recent finishing positions; First-time headgear
    DATA against: Best recent form figure 53, 10 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 12f here

## 5:45 Kempton (AW) | race_id rac_32307718300 | Tom Farrell Memorial Handicap Stakes (London Middle Distance Qualifier) (GBBPlus Race)
Flat | Class 4 | 1m2f219y | going Standard To Slow | AW | 7 runners | rating band 0-80 | age 3yo+
DATA pace: Lone leader - Champion Lawman is the only habitual front-runner and may be allowed an easy lead.
- Dust Cover (hrs_51557709) | 4yo G | 135lb | OR 75 | draw 1 | jockey Josephine Gordon | trainer Ross Burdon (14d 0/2) | headgear - | last run 28 days | form 254551 | MARKET 27.0% | 09:00 median 3.25 | Matchbook 3.60 | CHECK (skip line 3.09)
    comment: Fresh from a win last time out 28 days ago, Dust Cover has run over today's trip and going before, though a run of fifths before that shows he can be inconsistent.
    DATA: model 15.0% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 12 Aug Kempton Flat 12f Standard To Slow 5/12; 10 Oct Southwell Flat 14.1f Standard 5/7; 18 Nov Kempton (AW) Flat 12f Standard / Slow 1/13 fig 78
    DATA for: Has won at this trip or further
- Arbaawy (hrs_55454063) | 3yo C | 133lb | OR 76 | draw 7 | jockey David Egan | trainer John Butler (14d 0/17) | headgear p | last run 21 days | form 362252 | MARKET 22.9% | 09:00 median 3.75 | Matchbook 4.30
    comment: The risk is that he remains winless in that spell, with three seconds not yet turned into a success from 133 lb.
    DATA: model 17.8% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 22 Oct Newmarket Flat 10f Soft 2/9 fig 81; 4 Nov Nottingham Flat 10f Soft 5/9 fig 74; 25 Nov Newcastle (AW) Flat 10f Standard 2/12 fig 74
    DATA for: Best recent form figure 81, 5 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Trainer 0 wins from 17 runs, last 14 days
- Champion Lawman (hrs_52236177) | 3yo C | 126lb | OR 69 | draw 5 | jockey Billy Loughnane | trainer Charlie Johnston (14d 3/13) | headgear p | last run 7 days | form 4541 | MARKET 18.7% | 09:00 median 4.50 | Matchbook 5.40
    comment: Champion Lawman won last time out and has run over today's trip, but he is back within a week, and a fourth, a fifth and another fourth before that show a modest level.
    DATA: model 15.2% | style Prominent (led 43% of runs) | runs in data 4 | last 3: 26 May Redcar Flat 10f Good To Firm 5/6; 24 Nov Lingfield (AW) Flat 12f Standard 4/7 fig 65; 9 Dec Kempton (AW) Flat 12f Standard / Slow 1/8 fig 69
    DATA for: Trainer 23% wins (3/13), last 14 days; Has won at this trip or further; Carries 10 lb less than average
    DATA against: Best recent form figure 69, 7 lb below field average; Official rating 69, 8 lb below field average
- Forest Gate (hrs_41596786) | 5yo G | 140lb | OR 80 | draw 4 | jockey Callum Shepherd | trainer James Owen (14d 6/40) | headgear - | last run 418 days | form /8037- | MARKET 16.9% | 09:00 median 5.50 | Matchbook 5.60
    comment: Forest Gate was third two starts back before a seventh last time out, and he has run over today's trip and going before, so conditions look familiar.
    DATA: model 15.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 418-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Kokoluna (hrs_58196453) | 3yo F | 134lb | OR 77 | draw 3 | jockey Charles Bishop | trainer Eve Johnson Houghton (14d 0/4) | headgear - | last run 20 days | form 421715 | MARKET 9.9% | 09:00 median 9.00 | Matchbook 10.00
    comment: Kokoluna won two starts back and four starts back, but she was only fifth last time out and a seventh before that, so the form is patchy.
    DATA: model 12.0% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 7 Oct Nottingham Flat 10.2f Good To Soft 7/10; 2 Nov Chelmsford (AW) Flat 10f Standard 1/8 fig 77; 26 Nov Chelmsford (AW) Flat 10f Standard 5/10 fig 76
- Dambuster (hrs_37207926) | 5yo G | 140lb | OR 80 | draw 2 | jockey Tom Queally | trainer Jamie Moore & Josh Moore (14d 7/26) | headgear - | last run 23 days | form 666U6/ | MARKET 2.4% | 09:00 median 34.00 | Matchbook 48.00
    comment: The main risk is a patchy record: an unseated two starts back and no finish better than sixth.
    DATA: model 10.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Nov Kempton Hurdle 16f Good BD/9
    DATA for: Trainer 27% wins (7/26), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- God of Fire (hrs_31996209) | 6yo G | 142lb | OR 82 | draw 6 | jockey Jason Watson | trainer Jonjo & A.J. O'Neill (14d 2/32) | headgear - | last run 21 days | form 11209/ | MARKET 2.2% | 09:00 median 34.00 | Matchbook 50.00
    comment: God of Fire arrives with back-to-back wins four and five starts back, then a second three starts back, and has run over today's trip and on this going before.
    DATA: model 13.9% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 5 Oct Stratford Hurdle 18.7f Good To Firm 5/6; 26 Oct Hereford Hurdle 19.5f Good To Firm 3/12 fig 99; 25 Nov Hereford Hurdle 19.5f Good 11/11 fig 84
    DATA for: Official rating 82, 5 lb above field average
    DATA against: Last-run finishing speed -3.6% vs that field (faded); Carries 6 lb more than average

## 6:15 Kempton (AW) | race_id rac_32307720237 | Unibet Wild Flower Stakes (Listed Race)
Flat | Class 1 | 1m3f219y | going Standard To Slow | AW | 5 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Lion's Pride (hrs_34962193) | 6yo G | 134lb | OR 110 | draw 3 | jockey Robert Havlin | trainer John & Thady Gosden (14d 2/11) | headgear - | last run 21 days | form -64643 | MARKET 55.7% | 09:00 median 1.62 | Matchbook 1.73
    comment: Third last time out and only 21 days ago, Lion's Pride arrives fit and in rising form, with a fourth two starts back, and he has run over today's trip and going before.
    DATA: model 26.7% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 1 May Newmarket Flat 12f Good To Firm 6/6; 23 Sep Goodwood Flat 9.9f Good 4/5; 25 Nov Kempton (AW) Flat 12f Standard / Slow 3/8 fig 110
    DATA for: Best recent form figure 110, 16 lb above field average; Official rating 110, 12 lb above field average
- Royal Playwright (hrs_41629609) | 4yo C | 134lb | OR 106 | draw 2 | jockey Jason Watson | trainer Andrew Balding (14d 8/33) | headgear - | last run 21 days | form 3-5225 | MARKET 36.6% | 09:00 median 2.50 | Matchbook 2.62
    comment: The risk is that he is yet to win in his last five starts, having finished fifth last time out.
    DATA: model 34.9% | style Held up (led 5% of runs) | runs in data 4 | last 3: 3 Oct Ascot Flat 12f Good To Firm 2/5; 30 Oct Newmarket Flat 12f Good To Soft 2/6 fig 114; 25 Nov Kempton (AW) Flat 12f Standard / Slow 5/8 fig 106
    DATA for: Best recent form figure 114, 20 lb above field average; Official rating 106, 8 lb above field average; Trainer 24% wins (8/33), last 14 days; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 12f here
- Steamroller (hrs_64488109) | 3yo G | 130lb | OR 85 | draw 5 | jockey David Egan | trainer Brian Meehan (14d 0/1) | headgear - | last run 21 days | form 641 | MARKET 4.3% | 09:00 median 19.00 | Matchbook 28.00
    comment: Steamroller won last time out, a fourth two starts back and a sixth three starts back, and he returns fresh enough after 21 days.
    DATA: model 7.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 15 May Newbury Flat 10f Good 6/9; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 4/10 fig 58
    DATA against: Best recent form figure 58, 36 lb below field average; Official rating 85, 13 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Deira Mile (hrs_36515178) | 5yo G | 134lb | OR 97 | draw 4 | jockey Joe Leavy | trainer Jessica Bedi (14d 1/7) | headgear - | last run 9 days | form 678554 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 50.00
    comment: The risk is he's yet to win in his last six, and carrying 134 lb leaves little room for error.
    DATA: model 20.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 19 Nov Newcastle (AW) Flat 10f Standard 5/8 fig 94; 28 Nov Southwell (AW) Flat 12f Standard 5/6 fig 89; 7 Dec Wolverhampton (AW) Flat 16.5f Standard 4/10 fig 92
    DATA against: Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 12f here
- Yashin (hrs_26408648) | 7yo G | 134lb | OR 92 | draw 6 | jockey Sean Levey | trainer Jessica Bedi (14d 1/7) | headgear t | last run 15 days | form 06-000 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 180.00
    comment: The risk is a poor spell, though: he's winless in recent starts, with a sixth four starts back his best finish.
    DATA: model 10.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 27 Jul Galway Flat 16.8f Good 20/20; 14 Nov Wetherby Hurdle 16f Good 3/4; 1 Dec Sedgefield Hurdle 20f Good 3/5 fig 103
    DATA for: Good recent finishing positions
    DATA against: Official rating 92, 6 lb below field average

## 6:45 Kempton (AW) | race_id rac_32308018535 | Unibet's New VAR Goal Guarantee Handicap Stakes (London Mile Series Qualifier) (Div I)
Flat | Class 4 | 1m | going Standard To Slow | AW | 11 runners | rating band 0-85 | age 3yo+
DATA pace: Lone leader - Mister Bluebird is the only habitual front-runner and may be allowed an easy lead.
- Tex (hrs_44785916) | 5yo G | 138lb | OR 85 | draw 1 | jockey Billy Loughnane | trainer George Baker (14d 0/7) | headgear tp | last run 29 days | form 921831 | MARKET 34.8% | 09:00 median 2.38 | Matchbook 2.70
    comment: Won last time out and again four starts back, with a third two starts back, so Tex arrives in good heart after 29 days off and has run over today's trip and going. Carrying 138 lb from stall one, the main risk is an 8th and a 9th in his last six outings showing he can be inconsistent.
    DATA: model 24.0% | style Held up (led 5% of runs) | runs in data 10 | last 3: 2 Oct Ascot Flat 7f Good To Firm 8/18; 31 Oct Newmarket Flat 7f Good To Soft 3/16 fig 87; 17 Nov Southwell (AW) Flat 8f Standard 1/13 fig 90
    DATA for: Best recent form figure 90, 14 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 85, 7 lb above field average; Last-run finishing speed +4.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Tremolo (hrs_45759490) | 4yo G | 140lb | OR 87 | draw 8 | jockey Lewis Edmunds | trainer Harry Charlton (14d 1/1) | headgear - | last run 26 days | form 113-66 | MARKET 23.1% | 09:00 median 3.50 | Matchbook 4.10
    comment: The risk is two sixths since, while 140 lb from draw 8 is a stiff task off 87.
    DATA: model 20.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 27 Jun Newcastle Flat 7.1f Standard To Slow 6/14; 20 Nov Wolverhampton (AW) Flat 7f Standard 6/9 fig 80
    DATA for: Official rating 87, 9 lb above field average
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 9 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Cogitate (hrs_36022721) | 5yo G | 131lb | OR 78 | draw 6 | jockey Callum Hutchinson | trainer Eve Johnson Houghton (14d 0/4) | headgear - | last run 14 days | form 544455 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 5.90
    comment: He is yet to win in his last six, though, and carries 131 lb from draw 6.
    DATA: model 8.4% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 27 Sep Epsom Downs Flat 10.1f Good 4/5; 4 Nov Nottingham Flat 8.5f Soft 5/14 fig 81; 2 Dec Southwell (AW) Flat 8f Standard 5/10 fig 76
    DATA for: Best recent form figure 81, 5 lb above field average
- Warrior Mode (hrs_50809738) | 4yo G | 136lb | OR 83 | draw 10 | jockey Marco Ghiani | trainer Stuart Williams (14d 2/10) | headgear tp (1st time) | last run 54 days | form -31870 | MARKET 12.1% | 09:00 median 7.00 | Matchbook 7.60
    comment: The risk is a quiet recent spell, with a seventh and an eighth before an unplaced run last time, and 54 days off.
    DATA: model 13.2% | style Held up (led 4% of runs) | runs in data 5 | last 3: 5 Sep Kempton Flat 8f Standard To Slow 8/14; 5 Oct Yarmouth Flat 10.1f Good To Firm 7/9; 23 Oct Wolverhampton (AW) Flat 9.5f Standard 10/12 fig 77
    DATA for: Trainer 20% wins (2/10), last 14 days; Has won at this trip or further; First-time headgear
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Zoffandia (hrs_41379541) | 5yo G | 130lb | OR 77 | draw 9 | jockey Josephine Gordon | trainer Keiran Burke (14d 0/3) | headgear tv | last run 77 days | form 572700 | MARKET 3.5% | 09:00 median 23.00 | Matchbook 29.00
    comment: Zoffandia is yet to win in his last six, with a second four starts back his best effort and unplaced runs in his last two, though he has run over today's trip and going before.
    DATA: model 2.2% | style Held up (led 5% of runs) | runs in data 7 | last 3: 12 Jun Goodwood Flat 8f Soft 7/8; 3 Sep Salisbury Flat 8f Good To Soft 10/11; 30 Sep Kempton Flat 8f Standard To Slow 12/13
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Rhythm N Rock (hrs_22914752) | 8yo G | 119lb | OR 66 | draw 11 | jockey David Egan | trainer John Butler (14d 0/17) | headgear - | last run 21 days | form 157656 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 38.00
    comment: Rhythm N Rock has finished sixth, fifth, sixth, seventh and fifth in his last five outings, with a win six starts back the only bright spot, so he is hard to fancy.
    DATA: model 6.3% | style Held up (led 5% of runs) | runs in data 8 | last 3: 22 Oct Newmarket Flat 8f Soft 6/13 fig 73; 4 Nov Kempton (AW) Flat 7f Standard / Slow 5/11 fig 69; 25 Nov Kempton (AW) Flat 7f Standard / Slow 6/13 fig 62
    DATA for: Recent figures 7 lb above its current mark (looks well handicapped); Has won at this trip or further; Carries 12 lb less than average
    DATA against: Official rating 66, 12 lb below field average; Trainer 0 wins from 17 runs, last 14 days; Aged 8, older than most of this field
- Mister Bluebird (hrs_22111432) | 8yo G | 131lb | OR 78 | draw 2 | jockey Jason Watson | trainer Heather Main (14d 0/4) | headgear - | last run 46 days | form 207305 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 46.00
    comment: Mister Bluebird was fifth last time out and has a third three starts back, though he is winless in his last six and returns after 46 days off.
    DATA: model 8.5% | style Leader (led 29% of runs) | runs in data 8 | last 3: 8 Sep Goodwood Flat 6f Soft 3/7; 23 Sep Goodwood Flat 6f Good 11/15; 31 Oct Newmarket Flat 7f Good To Soft 5/16 fig 84
    DATA for: Best recent form figure 84, 8 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Pace: may get an uncontested lead
    DATA against: Aged 8, older than most of this field
- Dr Strangelove (hrs_46602808) | 4yo G | 132lb | OR 79 | draw 3 | jockey Joey Haynes | trainer Ronald Harris (14d 0/1) | headgear - | last run 58 days | form 225077 | MARKET 1.8% | 09:00 median 51.00 | Matchbook 60.00
    comment: Two seconds five and six starts back are the best of his recent form, but he has since faded to a seventh last time out and another seventh two starts back, and he returns after 58 days off.
    DATA: model 5.0% | style Held up (led 5% of runs) | runs in data 8 | last 3: 4 Sep Kempton Flat 7f Standard To Slow 11/13; 27 Sep Epsom Downs Flat 8.5f Good 7/8; 19 Oct Bath Flat 8f Good To Soft 7/9 fig 72
    DATA against: Best recent form figure 72, 4 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Wild Nature (hrs_43637034) | 4yo G | 133lb | OR 80 | draw 4 | jockey James Glennon(7) | trainer Michael Attwater (14d 0/14) | headgear - | last run 51 days | form -30060 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 100.00
    comment: Without a win in his last five starts, Wild Nature has been unplaced in three of them, though a third five starts back shows he can contribute, and he has run over today's trip and going.
    DATA: model 6.1% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 10 Jul York Flat 7f Good To Firm 11/17; 12 Aug Kempton Flat 7f Standard To Slow 6/11; 26 Oct Kempton (AW) Flat 7f Standard / Slow 11/12 fig 62
    DATA against: Best recent form figure 62, 14 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Trainer 0 wins from 14 runs, last 14 days; Poor recent finishing positions
- One Smack Mac (hrs_412692826) | 4yo G | 128lb | OR 75 | draw 7 | jockey William Carver | trainer Jamie Osborne (14d 0/6) | headgear - | last run 15 days | form 900000 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 190.00
    comment: One Smack Mac is hard to fancy, unplaced in each of his last five outings and a ninth six starts back, so he is yet to win in recent form.
    DATA: model 4.3% | style Prominent (led 8% of runs) | runs in data 7 | last 3: 13 Oct Leicester Flat 7f Good To Soft 15/17; 17 Nov Southwell (AW) Flat 8f Standard 12/13 fig 64; 1 Dec Wolverhampton (AW) Flat 7f Standard 10/11 fig 67
    DATA against: Best recent form figure 67, 9 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Military Air (hrs_46233565) | 4yo G | 127lb | OR 74 | draw 5 | jockey Charles Bishop | trainer Michael Blake (14d 0/2) | headgear h | last run 41 days | form -60587 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 130.00
    comment: Military Air is winless in his last five, finishing a seventh last time out and an eighth two starts back, and he returns after 41 days off.
    DATA: model 1.4% | style Held up (led 8% of runs) | runs in data 6 | last 3: 3 Jul Doncaster Flat 10.2f Good To Firm 8/8; 18 Sep Newbury Flat 10f Good 7/8; 5 Nov Newbury Hurdle 16.5f Good To Soft 9/9
    DATA against: Poor recent finishing positions

## 7:15 Kempton (AW) | race_id rac_32307722174 | Unibet's New VAR Goal Guarantee Handicap Stakes (London Mile Series Qualifier) (Div II)
Flat | Class 4 | 1m | going Standard To Slow | AW | 9 runners | rating band 0-85 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Comic Hero (hrs_52054387) | 3yo G | 132lb | OR 80 | draw 6 | jockey Callum Hutchinson | trainer Andrew Balding (14d 8/33) | headgear - | last run 28 days | form -15265 | MARKET 25.9% | 09:00 median 3.25 | Matchbook 3.70 | CHECK (skip line 3.09)
    comment: Comic Hero has run over today's trip and going and is fresh after 28 days off, but he has finished a fifth last time out and a sixth two starts back, with his lone win five starts back.
    DATA: model 15.9% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 1 May Newmarket Flat 8f Good To Firm 2/9; 13 Jun Chester Flat 7.6f Good To Soft 6/9; 18 Nov Kempton (AW) Flat 7f Standard / Slow 5/12 fig 82
    DATA for: Best recent form figure 82, 8 lb above field average; Trainer 24% wins (8/33), last 14 days
- Enacting (hrs_45314822) | 4yo G | 131lb | OR 78 | draw 2 | jockey Daniel Muscutt | trainer James Fanshawe (14d 1/6) | headgear h | last run 28 days | form 541/26 | MARKET 19.1% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 14.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 8 Oct Southwell Flat 7.1f Standard 2/12; 18 Nov Kempton (AW) Flat 7f Standard / Slow 6/12 fig 73
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sea Founder (hrs_43131634) | 4yo G | 129lb | OR 76 | draw 1 | jockey Billy Loughnane | trainer Richard Hughes (14d 3/5) | headgear - | last run 15 days | form 260933 | MARKET 18.8% | 09:00 median 4.33 | Matchbook 5.30
    comment: Sea Founder is winless in his last six, though he has finished third in each of his last two and returns after just 15 days, having run over today's trip and going before.
    DATA: model 7.8% | style Held up (led 3% of runs) | runs in data 14 | last 3: 19 Oct Bath Flat 8f Good To Soft 9/9 fig 53; 5 Nov Chelmsford (AW) Flat 7.5f Standard 3/11 fig 74; 1 Dec Wolverhampton (AW) Flat 9.5f Standard 3/7 fig 77
    DATA for: Trainer 60% wins (3/5), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Fantastic Fox (hrs_22828953) | 8yo G | 138lb | OR 85 | draw 3 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/9) | headgear - | last run 21 days | form 0-0146 | MARKET 10.2% | 09:00 median 8.50 | Matchbook 9.40
    DATA: model 19.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 25 Jul Newcastle Flat 8f Standard To Slow 1/12; 12 Oct Kempton Flat 8f Standard To Slow 4/14; 25 Nov Newcastle (AW) Flat 8f Standard 6/12 fig 82
    DATA for: Best recent form figure 82, 8 lb above field average; Official rating 85, 7 lb above field average; Trainer 22% wins (2/9), last 14 days; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Tilted Kilt (hrs_42163282) | 4yo G | 134lb | OR 81 | draw 7 | jockey Callum Shepherd | trainer William Knight (14d 2/3) | headgear h (1st time) | last run 16 days | form 170805 | MARKET 9.4% | 09:00 median 9.50 | Matchbook 10.00
    comment: The main risk is a form line showing just one win, six starts back, in his last six outings.
    DATA: model 9.3% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 10 Jul York Flat 7f Good To Firm 8/17; 8 Aug Haydock Flat 8f Good 13/13; 30 Nov Kempton (AW) Flat 8f Standard / Slow 5/11 fig 76
    DATA for: Has won at this trip or further; First-time headgear
- Metal Merchant (hrs_29227870) | 6yo G | 127lb | OR 74 | draw 5 | jockey Sean Levey | trainer John Butler (14d 0/17) | headgear - | last run 16 days | form 499777 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 13.00
    comment: The risk is plain: he is winless in recent starts and hasn't finished better than a fourth six starts back.
    DATA: model 5.4% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 23 Sep Kempton Flat 7f Standard To Slow 7/13; 14 Oct Kempton (AW) Flat 11f Standard / Slow 7/13 fig 74; 30 Nov Kempton (AW) Flat 8f Standard / Slow 7/11 fig 68
    DATA against: Trainer 0 wins from 17 runs, last 14 days; Poor recent finishing positions
- Havana Touch (hrs_35938462) | 5yo G | 132lb | OR 79 | draw 8 | jockey David Egan | trainer John Butler (14d 0/17) | headgear - | last run 16 days | form 128118 | MARKET 7.1% | 09:00 median 13.00 | Matchbook 13.00
    comment: Havana Touch won two starts back and three starts back, but he was eighth last time out, 16 days ago, and carries 132 lb from stall eight off an official 79.
    DATA: model 20.8% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 9 Oct Kempton Flat 8f Standard To Slow 1/10; 5 Nov Chelmsford (AW) Flat 7.5f Standard 1/11 fig 77; 30 Nov Kempton (AW) Flat 8f Standard / Slow 8/11 fig 69
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 17 runs, last 14 days
- Gincident (hrs_29229312) | 6yo G | 130lb | OR 77 | draw 9 | jockey Christian Howarth(3) | trainer James Owen (14d 6/40) | headgear ht | wind surgery | last run 16 days | form 1976-0 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 200.00
    comment: Gincident has run over today's trip and on this going, and a win five starts back stands out, but he's been beaten in the four runs since, a sixth, a seventh and a ninth before last time's unplaced effort.
    DATA: model 5.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 11/11
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Rock Iguana (hrs_51619169) | 4yo G | 126lb | OR 73 | draw 4 | jockey Finley Marsh | trainer Jim & Suzi Best (14d 0/8) | headgear - | last run 13 days | form 688090 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 240.00
    comment: Rock Iguana is hard to fancy, winless in his last six with finishes of eighth, eighth and ninth among them, and unplaced last time out.
    DATA: model 1.6% | style Held up (led 3% of runs) | runs in data 8 | last 3: 5 Oct Kempton Flat 6f Standard To Slow 10/10; 22 Oct Southwell (AW) Flat 6f Standard 9/9 fig 42; 3 Dec Chelmsford (AW) Flat 7f Standard 10/10 fig 54
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 54, 20 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights); Official rating 73, 5 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 7:45 Kempton (AW) | race_id rac_32307724111 | Try Unibet's New Smartview Racecards Handicap Stakes
Flat | Class 2 | 6f | going Standard To Slow | AW | 8 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Annaf (hrs_26767748) | 7yo H | 132lb | OR 102 | draw 2 | jockey Daniel Muscutt | trainer Michael Appleby (14d 5/27) | headgear - | last run 14 days | form 004091 | MARKET 30.8% | 09:00 median 2.75 | Matchbook 3.15
    comment: Annaf won last time out just 14 days ago, so he arrives fresh and in form, and he has run over today's trip and on the going before.
    DATA: model 23.2% | style Midfield (led 8% of runs) | runs in data 12 | last 3: 2 Oct Ascot Flat 6f Good To Firm 10/18; 10 Oct York Flat 6f Good To Soft 9/21; 2 Dec Southwell (AW) Flat 6f Standard 1/9 fig 100
    DATA for: Best recent form figure 100, 13 lb above field average; Official rating 102, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Aged 7, older than most of this field
- Mitbaahy (hrs_25443425) | 7yo G | 136lb | OR 106 | draw 4 | jockey Billy Loughnane | trainer Charles Hills (14d 2/4) | headgear t | last run 60 days | form 523920 | MARKET 26.8% | 09:00 median 3.25 | Matchbook 3.55
    comment: The risk is a 60-day absence after an unplaced last run.
    DATA: model 17.1% | style Held up (led 4% of runs) | runs in data 6 | last 3: 1 Aug Goodwood Flat 6f Good To Firm 3/27; 30 Sep Kempton Flat 6f Standard To Slow 2/6; 17 Oct Ascot Flat 6f Good 16/16 fig 85
    DATA for: Official rating 106, 12 lb above field average; Good recent finishing positions
    DATA against: Recent figures 21 lb below its current mark (looks high in the weights); Carries 12 lb more than average; Aged 7, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Dandana (hrs_54525541) | 3yo F | 123lb | OR 93 | draw 5 | jockey Callum Shepherd | trainer Simon Crisford (14d 2/10) | headgear t | last run 22 days | form -04241 | MARKET 10.9% | 09:00 median 8.40 | Matchbook 8.60
    comment: She has run over today's trip and going before, and carries 123 lb from stall five.
    DATA: model 24.7% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 12 Aug Salisbury Flat 6f Good To Firm 2/7; 12 Sep Lingfield Flat 5f Standard 4/10; 24 Nov Wolverhampton (AW) Flat 6f Standard 1/9 fig 92
    DATA for: Best recent form figure 92, 5 lb above field average; Trainer 20% wins (2/10), last 14 days; Has won at this trip or further; Good recent finishing positions
- Ferrous (hrs_29227072) | 6yo G | 132lb | OR 102 | draw 3 | jockey George Bass | trainer Jack Channon (14d 0/4) | headgear - | last run 102 days | form 656208 | MARKET 10.5% | 09:00 median 8.00 | Matchbook 9.40
    comment: The main risk is a 102-day absence after an eighth last time out, and he remains yet to win in his last six.
    DATA: model 12.4% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 17 Jul Hamilton Flat 6f Good To Firm 2/7; 1 Aug Goodwood Flat 6f Good To Firm 25/27; 5 Sep Ascot Flat 6f Good To Firm 8/13
    DATA for: Official rating 102, 8 lb above field average
    DATA against: Carries 8 lb more than average; Returns from a 102-day break
- Lakers (hrs_42846748) | 4yo G | 121lb | OR 91 | draw 6 | jockey David Egan | trainer Peter Crate (14d 0/0) | headgear - | last run 54 days | form 395390 | MARKET 8.9% | 09:00 median 9.50 | Matchbook 11.50
    comment: Lakers is winless in his last six, with a third three starts back and another third six starts back, but he was unplaced last time and returns after 54 days off.
    DATA: model 9.1% | style Held up (led 5% of runs) | runs in data 7 | last 3: 30 Aug Goodwood Flat 6f Soft 3/10; 13 Sep Doncaster Flat 6.5f Good 9/13; 23 Oct Doncaster Flat 6f Soft 13/15 fig 77
    DATA against: Best recent form figure 77, 10 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Berkshire Whisper (hrs_39960207) | 4yo G | 119lb | OR 89 | draw 1 | jockey Sean Dylan Bowen | trainer Andrew Balding (14d 8/33) | headgear p | last run 42 days | form 480079 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.50
    comment: The risk is form figures of ninth last time and winless in his last six, after 42 days off.
    DATA: model 4.3% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 13 Sep Doncaster Flat 6.5f Good 13/13; 14 Oct Kempton (AW) Flat 6f Standard / Slow 7/11 fig 88; 4 Nov Kempton (AW) Flat 7f Standard / Slow 9/9 fig 65
    DATA for: Trainer 24% wins (8/33), last 14 days; Carries 5 lb less than average
    DATA against: Official rating 89, 5 lb below field average; Last-run finishing speed -4.9% vs that field (faded); Poor recent finishing positions
- Veblen Good (hrs_45095211) | 4yo G | 116lb | OR 85 | draw 7 | jockey Olivia Haines(7) | trainer Stuart Williams (14d 2/10) | headgear t (1st time) | last run 72 days | form 440703 | MARKET 4.3% | 09:00 median 19.00 | Matchbook 23.00
    comment: Veblen Good filled third last time out, but he is yet to win in his last six starts and returns after 72 days off.
    DATA: model 5.9% | style Held up (led 5% of runs) | runs in data 10 | last 3: 4 Sep Ascot Flat 7f Good 7/8; 19 Sep Ayr Flat 6f Heavy 19/23; 5 Oct Pontefract Flat 6f Good 3/12
    DATA for: Trainer 20% wins (2/10), last 14 days; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Carries 8 lb less than average; First-time headgear
    DATA against: Official rating 85, 9 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Sea Baaeed (hrs_45568418) | 4yo G | 116lb | OR 84 | draw 8 | jockey Tyler Heard | trainer Ian Williams (14d 2/18) | headgear - | last run 26 days | form 342-69 | MARKET 1.3% | 09:00 median 41.00 | Matchbook 150.00
    comment: Beaten into ninth last time out and a sixth two starts back, he is yet to win in his last five runs, which makes him hard to fancy, though a second three starts back and a third five starts back show he can get involved.
    DATA: model 3.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 4 Nov Kempton (AW) Flat 7f Standard / Slow 6/9 fig 81; 20 Nov Wolverhampton (AW) Flat 7f Standard 9/9 fig 72
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 81, 6 lb below field average; Official rating 84, 10 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 8:15 Kempton (AW) | race_id rac_32307726048 | Bet £20 Get £20 With Unibet Handicap Stakes
Flat | Class 6 | 7f | going Standard To Slow | AW | 11 runners | rating band 0-60 | age 3yo+
DATA pace: Lone leader - Maury is the only habitual front-runner and may be allowed an easy lead.
- Middleton View (hrs_39960977) | 4yo G | 132lb | OR 57 | draw 10 | jockey Sean Levey | trainer Stuart Williams (14d 2/10) | headgear t | last run 7 days | form 589432 | MARKET 22.5% | 09:00 median 3.75 | Matchbook 3.95 | CHECK (skip line 3.56)
    comment: He has experience of today's trip and going, though he is yet to win in his last six starts.
    DATA: model 16.9% | style Midfield (led 29% of runs) | runs in data 11 | last 3: 20 Oct Yarmouth Flat 6f Soft 4/8 fig 59; 22 Oct Newmarket Flat 7f Soft 3/12 fig 70; 9 Dec Kempton (AW) Flat 7f Standard / Slow 2/11 fig 56
    DATA for: Best recent form figure 70, 14 lb above field average; Recent figures 13 lb above its current mark (looks well handicapped); Trainer 20% wins (2/10), last 14 days; Good recent finishing positions
- Superstorm (hrs_52451777) | 3yo G | 133lb | OR 58 | draw 5 | jockey Marco Ghiani | trainer Hayley Burton (14d 1/7) | headgear tb | last run 7 days | form 246917 | MARKET 18.8% | 09:00 median 4.33 | Matchbook 4.90
    comment: Superstorm has run over today's trip and going and won two starts back, but he was only seventh last time out and is back after just seven days, so consistency is the question.
    DATA: model 12.7% | style Held up (led 3% of runs) | runs in data 13 | last 3: 3 Nov Wolverhampton (AW) Flat 7f Standard 9/10 fig 40; 30 Nov Kempton (AW) Flat 7f Standard / Slow 1/13 fig 67; 9 Dec Kempton (AW) Flat 8f Standard / Slow 7/13 fig 42
    DATA for: Best recent form figure 67, 11 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Has won at this trip or further
- Station Bar (hrs_55764464) | 3yo G | 133lb | OR 58 | draw 1 | jockey Charles Bishop | trainer Eve Johnson Houghton (14d 0/4) | headgear h (1st time) | last run 14 days | form 546488 | MARKET 13.0% | 09:00 median 6.50 | Matchbook 7.00
    comment: Station Bar is winless in his last six, with two eighth-place finishes most recently, though a fourth three starts back shows he can get closer, and he has run over today's trip and going before.
    DATA: model 6.9% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 15 Sep Wolverhampton Flat 7.2f Standard 4/7; 7 Oct Kempton Flat 7f Standard To Slow 8/14; 2 Dec Southwell (AW) Flat 8f Standard 8/12 fig 53
    DATA for: Has won at this trip or further; First-time headgear
- Chifa (hrs_25263357) | 9yo G | 135lb | OR 60 | draw 4 | jockey Jason Watson | trainer Ed de Giles (14d 0/3) | headgear - | last run 23 days | form 076907 | MARKET 11.3% | 09:00 median 7.00 | Matchbook 8.40
    comment: The risk is a winless run in his last six, with a seventh last time out and nothing better than a sixth four starts back.
    DATA: model 4.5% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 2 May Doncaster Flat 7f Good To Firm 9/10; 14 Jun Doncaster Flat 7f Good 10/12; 23 Nov Wolverhampton (AW) Flat 7f Standard 7/11 fig 57
    DATA for: Official rating 60, 6 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 6 lb more than average; Aged 9, older than most of this field
- Preferred (hrs_60250176) | 3yo F | 133lb | OR 58 | draw 8 | jockey Billy Loughnane | trainer James Tate (14d 0/7) | headgear - | last run 16 days | form 456275 | MARKET 9.3% | 09:00 median 8.50 | Matchbook 10.00
    comment: The risk is a winless run in her last six, including a fifth last time out, while she carries 133 lb from draw 8.
    DATA: model 14.5% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 26 Oct Kempton (AW) Flat 6f Standard / Slow 2/12 fig 71; 5 Nov Chelmsford (AW) Flat 6f Standard 7/10 fig 49; 30 Nov Kempton (AW) Flat 6f Standard / Slow 5/10 fig 60
    DATA for: Best recent form figure 71, 15 lb above field average; Recent figures 13 lb above its current mark (looks well handicapped)
- Tie Fighter (hrs_54712280) | 3yo G | 133lb | OR 58 | draw 7 | jockey Paddy Bradley | trainer Simon Dow (14d 0/8) | headgear - | last run 7 days | form 485635 | MARKET 8.2% | 09:00 median 9.00 | Matchbook 12.50
    comment: The main risk is inconsistent recent form, with a fifth last time out after a third two starts back.
    DATA: model 18.0% | style Held up (led 3% of runs) | runs in data 8 | last 3: 12 Sep Lingfield Flat 7f Standard 6/9; 26 Oct Kempton (AW) Flat 6f Standard / Slow 3/12 fig 68; 9 Dec Lingfield (AW) Flat 7f Standard 5/12 fig 55
    DATA for: Best recent form figure 68, 12 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Sanditon (hrs_45855138) | 4yo G | 125lb | OR 50 | draw 9 | jockey Callum Shepherd | trainer Charlie Johnston (14d 3/13) | headgear p | last run 15 days | form 527926 | MARKET 6.2% | 09:00 median 10.00 | Matchbook 21.00
    comment: Sanditon was sixth last time out, 15 days ago, and was second two starts back, though he is winless in his last six and has run over today's trip and going.
    DATA: model 5.9% | style Midfield (led 4% of runs) | runs in data 22 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 9/13 fig 46; 24 Nov Lingfield (AW) Flat 7f Standard 2/11 fig 48; 1 Dec Wolverhampton (AW) Flat 7f Standard 6/9 fig 46
    DATA for: Trainer 23% wins (3/13), last 14 days; Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further
    DATA against: Best recent form figure 48, 8 lb below field average
- Leia Antilles (hrs_54090855) | 3yo F | 121lb | OR 45 | draw 6 | jockey Joe Leavy | trainer Henry Candy (14d 0/0) | headgear - | last run 16 days | form 567264 | MARKET 4.4% | 09:00 median 19.00 | Matchbook 21.00
    comment: Winless in her last six, Leia Antilles was fourth last time out, 16 days ago, and has only a second three starts back to show among a string of also-rans.
    DATA: model 8.1% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 5 Oct Kempton Flat 7f Standard To Slow 2/10; 26 Oct Southwell (AW) Flat 7f Standard 6/11 fig 42; 30 Nov Kempton (AW) Flat 7f Standard / Slow 4/13 fig 48
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 48, 8 lb below field average; Official rating 45, 9 lb below field average
- Maury (hrs_51123674) | 4yo G | 122lb | OR 47 | draw 12 | jockey Georgia Dobie | trainer Craig Benton (14d 0/1) | headgear - | last run 15 days | form 972535 | MARKET 3.7% | 09:00 median 17.00 | Matchbook 34.00
    comment: Maury is yet to win in his last six starts, though a fifth last time out and a third two starts back show he is not hopeless, and he has run over today's trip and going.
    DATA: model 4.1% | style Leader (led 72% of runs) | runs in data 11 | last 3: 15 Oct Southwell (AW) Flat 7f Standard 5/13 fig 45; 27 Oct Wolverhampton (AW) Flat 7f Standard 3/9 fig 45; 1 Dec Wolverhampton (AW) Flat 7f Standard 5/9 fig 42
    DATA for: Has won at this trip or further; Carries 7 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 45, 11 lb below field average; Official rating 47, 7 lb below field average
- Sioux Warrior (hrs_35055993) | 5yo G | 130lb | OR 55 | draw 11 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/3) | headgear p | last run 94 days | form 233150 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 70.00
    comment: Sioux Warrior won three starts back and has a solid record of finishes before that, but he was unplaced last time out and returns after 94 days off.
    DATA: model 6.7% | style Unknown | runs in data 9 | last 3: 8 Jul Chepstow Flat 7.1f Good To Firm 1/5; 24 Jul Chepstow Flat 7.1f Good To Firm 5/7; 13 Sep Bath Flat 5.7f Good To Soft 10/17
    DATA for: Has won at this trip or further
    DATA against: Returns from a 94-day break
- Miss Raincloud (hrs_42520933) | 4yo F | 121lb | OR 44 | draw 2 | jockey Tyler Heard | trainer Alexandra Dunn (14d 0/0) | headgear h | last run 61 days | form 8-6077 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 240.00
    comment: Miss Raincloud is winless in her last five, finishing seventh on her last two starts, and returns after 61 days off, so she is hard to fancy.
    DATA: model 1.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 24 Jan Newcastle Flat 10.2f Standard 10/11; 29 Apr Musselburgh Flat 8.9f Good 7/7; 16 Oct Newcastle (AW) Flat 7f Standard 7/8 fig 31
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 31, 25 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Official rating 44, 10 lb below field average; Poor recent finishing positions
