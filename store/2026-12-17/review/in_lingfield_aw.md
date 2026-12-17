# Card review packet: Lingfield (AW), 2026-12-17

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


## 11:10 Lingfield (AW) | race_id rac_32307828709 | Midnite A Next Generation Betting App "Hands And Heels" Apprentice Handicap Stakes (Part Of The Racing Excellence Initiative)
Flat | Class 6 | 1m4f1y | going Standard | AW | 8 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Eighty Eight (hrs_25825541) | 7yo G | 135lb | OR 57 | draw 8 | jockey Finlay Bassett(5) | trainer James Owen (14d 6/36) | headgear - | last run 8 days | form 392132 | MARKET 46.5% | 09:00 median 1.91 | Matchbook 2.02
    comment: Eighty Eight arrives in cracking recent form, second last time out, a third two starts back, and a winner three starts back, and he's fresh from a quick eight-day turnaround with experience of today's trip and going.
    DATA: model 20.2% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 5 Nov Chelmsford (AW) Flat 10f Standard 1/13 fig 62; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 3/12 fig 63; 9 Dec Lingfield (AW) Flat 12f Standard 2/13 fig 66
    DATA for: Best recent form figure 66, 5 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Last-run finishing speed +4.1% vs that field (finished strongly); Good recent finishing positions
- Deep Sleep (hrs_55484569) | 3yo G | 138lb | OR 64 | draw 2 | jockey Oliver Hoodless(3) | trainer James Owen (14d 6/36) | headgear - | last run 3 days | form 853113 | MARKET 17.7% | 09:00 median 4.50 | Matchbook 5.70
    comment: Deep Sleep arrives in good heart, a third last time out, and a winner two starts back and again three starts back, and he has run over today's trip and going before.
    DATA: model 22.1% | style Prominent (led 29% of runs) | runs in data 11 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 1/12 fig 62; 27 Nov Southwell (AW) Flat 12f Standard 1/13 fig 70; 14 Dec Wolverhampton (AW) Flat 12f Standard 3/4 fig 56
    DATA for: Best recent form figure 70, 9 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 64, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
- Market House (hrs_33096490) | 6yo G | 141lb | OR 63 | draw 1 | jockey Ben Pollard(3) | trainer James Owen (14d 6/36) | headgear tp | last run 15 days | form 364353 | MARKET 14.9% | 09:00 median 5.50 | Matchbook 6.60
    comment: The risk is that he's yet to win in his last six starts and carries 141 lb.
    DATA: model 15.3% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 3 Nov Lingfield Hurdle 19.5f Good 3/9 fig 100; 16 Nov Plumpton Hurdle 20.5f Good To Soft 3/12 fig 95; 2 Dec Southwell (AW) Flat 14f Standard 3/9 fig 61
    DATA for: Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Raintown (hrs_32371423) | 6yo G | 142lb | OR 64 | draw 7 | jockey Isobelle Chalmers | trainer J. S. Moore (14d 1/8) | headgear p | last run 10 days | form 123775 | MARKET 10.5% | 09:00 median 8.00 | Matchbook 9.40
    comment: Raintown has run over today's trip and going before and is fit after just ten days off, with a win and a runner-up finish earlier in his last six starts.
    DATA: model 11.0% | style Held up (led 3% of runs) | runs in data 13 | last 3: 18 Sep Newbury Flat 10f Good 7/8; 21 Nov Lingfield (AW) Flat 12f Standard 7/12 fig 62; 7 Dec Lingfield (AW) Flat 12f Standard 5/7 fig 58
    DATA for: Official rating 64, 5 lb above field average
    DATA against: Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Aiteall (hrs_66655393) | 3yo G | 128lb | OR 54 | draw 6 | jockey Hope Regan(3) | trainer Andy Irvine (14d 0/7) | headgear tp | last run 62 days | form 008234 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 25.00
    comment: Aiteall is hard to fancy, yet to win in his last six and fourth last time out after a third and a second, with 62 days off since that run.
    DATA: model 15.2% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 28 Sep Down Royal Flat 11f Good To Yielding 2/14; 9 Oct Dundalk Flat 10.7f Standard 3/14; 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 4/13 fig 71
    DATA for: Best recent form figure 71, 10 lb above field average; Recent figures 17 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 8 lb less than average
- Pure Theory (hrs_43507429) | 4yo F | 123lb | OR 45 | draw 4 | jockey Joe Bradnam | trainer Stephanie Cassidy (14d 0/2) | headgear p | last run 8 days | form 567274 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 34.00
    comment: She has run over today's trip and going, and a fourth last time out only eight days ago hints she's fit.
    DATA: model 6.5% | style Midfield (led 29% of runs) | runs in data 13 | last 3: 10 Sep Lingfield Flat 12f Standard 2/9; 17 Nov Southwell (AW) Flat 12f Standard 7/9 fig 34; 9 Dec Lingfield (AW) Flat 12f Standard 4/13 fig 46
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly); Carries 13 lb less than average
    DATA against: Best recent form figure 46, 15 lb below field average; Official rating 45, 14 lb below field average
- Blue Universe (hrs_31996104) | 6yo G | 141lb | OR 63 | draw 5 | jockey James Glennon(5) | trainer Michael Attwater (14d 0/15) | headgear - | wind surgery | last run 148 days | form 40/2-8 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    comment: The main risk is a 148-day absence, plus an eighth last time out and 141 lb to carry.
    DATA: model 7.1% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 5 Feb Huntingdon Hurdle 19.6f Soft 2/6; 24 Apr Fontwell Hurdle 19.1f Good F/12; 22 Jul Worcester Hurdle 20f Good PU/13
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Carries 5 lb more than average; Returns from a 148-day break
- Kashel Spring (hrs_52087168) | 4yo F | 138lb | OR 60 | draw 3 | jockey Poppy Scott | trainer Gary Brown (14d 0/2) | headgear - | last run 16 days | form 567080 | MARKET 0.5% | 09:00 median 101.00 | Matchbook 380.00
    comment: The main risk is a winless sequence in her last six, with 138 lb to carry.
    DATA: model 2.7% | style Held up (led 3% of runs) | runs in data 9 | last 3: 8 Sep Galway Flat 12f Soft 14/15; 14 Oct Kempton (AW) Flat 11f Standard / Slow 8/9 fig 51; 1 Dec Kempton (AW) Flat 11f Standard / Slow 12/13 fig 40
    DATA against: Best recent form figure 51, 10 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 11:40 Lingfield (AW) | race_id rac_32308177369 | ARC All Weather Bonus Is Back EBF "Confined" Restricted Novice Stakes (For Horses In Bands B, C And D With No More Than Three Runs) (Div I) (GBB/GBBPlus Race)
Flat | Class 4 | 1m1y | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Lone leader - Marquis de Sade is the only habitual front-runner and may be allowed an easy lead.
- Quavo (hrs_17396005823) | 2yo C | 133lb | OR - | draw 5 | jockey Billy Loughnane | trainer George Boughey (14d 2/16) | headgear - | last run 22 days | form 4 | MARKET 31.1% | 09:00 median 2.75 | Matchbook 2.88
    DATA: model 14.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Nov Newcastle (AW) Flat 8f Standard 4/12 fig 55
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Clear Code (hrs_60819150) | 2yo G | 133lb | OR - | draw 8 | jockey Callum Hutchinson | trainer Andrew Balding (14d 8/34) | headgear - | last run 21 days | form 3 | MARKET 22.3% | 09:00 median 3.75 | Matchbook 4.10
    DATA: model 12.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 26 Nov Chelmsford (AW) Flat 7f Standard 3/6 fig 66
    DATA for: Best recent form figure 66, 11 lb above field average; Trainer 24% wins (8/34), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- The Great Karoo (hrs_17395559419) | 2yo G | 130lb | OR - | draw 1 | jockey Kaiya Fraser | trainer James Fanshawe (14d 2/8) | headgear - | last run 23 days | form 4 | MARKET 20.1% | 09:00 median 4.33 | Matchbook 4.40
    DATA: model 12.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Nov Wolverhampton (AW) Flat 8.5f Standard 4/9 fig 61
    DATA for: Best recent form figure 61, 6 lb above field average; Trainer 25% wins (2/8), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Green Currency (hrs_17397020662) | 2yo C | 130lb | OR - | draw 11 | jockey Daniel Muscutt | trainer Owen Burrows (14d 1/10) | headgear - | last run - days | form - | MARKET 8.7% | 09:00 median 9.50 | Matchbook 11.00
    DATA: model 8.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sunday In The Park (hrs_17396211294) | 2yo G | 130lb | OR - | draw 4 | jockey Cieren Fallon | trainer George Boughey (14d 2/16) | headgear - | last run - days | form - | MARKET 4.6% | 09:00 median 15.00 | Matchbook 25.00
    DATA: model 8.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Fashion Wiz (hrs_17396643096) | 2yo C | 133lb | OR - | draw 2 | jockey Laura Pearson | trainer Kevin Philippart de Foy (14d 0/4) | headgear - | last run - days | form - | MARKET 3.8% | 09:00 median 19.00 | Matchbook 30.00
    DATA: model 8.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Marquis de Sade (hrs_62169709) | 2yo C | 127lb | OR - | draw 3 | jockey Callum Shepherd | trainer Charlie Clover (14d 0/4) | headgear - | last run 9 days | form 6 | MARKET 2.8% | 09:00 median 31.00 | Matchbook 36.00
    DATA: model 10.0% | style Leader (led 57% of runs) | runs in data 1 | last 3: 8 Dec Southwell (AW) Flat 8f Standard 6/8 fig 42
    DATA for: Pace: may get an uncontested lead
    DATA against: Best recent form figure 42, 13 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Imperial Envoy (hrs_17397022748) | 2yo C | 133lb | OR - | draw 9 | jockey Jonny Peate | trainer James Fanshawe (14d 2/8) | headgear - | last run - days | form - | MARKET 2.7% | 09:00 median 26.00 | Matchbook 48.00
    DATA: model 8.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Minzaal Euthenia (hrs_17396584688) | 2yo F | 128lb | OR - | draw 7 | jockey Finley Marsh | trainer Richard Hughes (14d 3/7) | headgear - | last run - days | form - | MARKET 2.6% | 09:00 median 26.00 | Matchbook 48.00
    DATA: model 8.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 43% wins (3/7), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Blue Odyssey (hrs_17393970930) | 2yo G | 133lb | OR - | draw 10 | jockey Charles Bishop | trainer Denis Coakley (14d 0/0) | headgear - | last run 59 days | form 6 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 180.00
    DATA: model 8.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 19 Oct Bath Flat 8f Good To Soft 6/10 fig 52
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 12:10 Lingfield (AW) | race_id rac_32307830646 | ARC All Weather Bonus Is Back EBF "Confined" Restricted Novice Stakes (For Horses In Bands B, C And D With No More Than Three Runs) (Div II) (GBB/GBBPlus Race)
Flat | Class 4 | 1m1y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Carry You Home (hrs_17396208165) | 2yo G | 127lb | OR - | draw 9 | jockey William Carver | trainer Jamie Osborne (14d 0/7) | headgear - | last run 9 days | form 52 | MARKET 37.8% | 09:00 median 2.25 | Matchbook 2.46
    DATA: model 20.4% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 5/9 fig 41; 8 Dec Southwell (AW) Flat 8f Standard 2/7 fig 51
    DATA for: Best recent form figure 51, 14 lb above field average; Last-run finishing speed +4.7% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- St Peter's Cross (hrs_17394165971) | 2yo C | 127lb | OR - | draw 3 | jockey Jack Dace(5) | trainer Luke Dace (14d 0/1) | headgear h | last run 26 days | form 03 | MARKET 22.1% | 09:00 median 3.75 | Matchbook 4.30
    DATA: model 6.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 26 Oct Kempton (AW) Flat 7f Standard / Slow 10/10 fig 38; 21 Nov Lingfield (AW) Flat 7f Standard 3/12 fig 41
    DATA for: Best recent form figure 41, 4 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- St Jude of Galilee (hrs_17394181616) | 2yo C | 130lb | OR - | draw 7 | jockey Harry Davies | trainer Hughie Morrison (14d 0/9) | headgear t | last run 17 days | form 84 | MARKET 16.2% | 09:00 median 5.00 | Matchbook 6.00
    DATA: model 15.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 8/12 fig 41; 30 Nov Kempton (AW) Flat 8f Standard / Slow 4/9 fig 45
    DATA for: Best recent form figure 45, 8 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Bet You Can't (hrs_17395546903) | 2yo F | 125lb | OR - | draw 5 | jockey Billy Loughnane | trainer George Boughey (14d 2/16) | headgear t | last run 10 days | form 64 | MARKET 10.4% | 09:00 median 8.00 | Matchbook 9.40
    DATA: model 17.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 25 Nov Kempton (AW) Flat 7f Standard / Slow 6/10 fig 37; 7 Dec Lingfield (AW) Flat 8f Standard 4/10 fig 39
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Cantabria (hrs_17389267000) | 2yo F | 125lb | OR - | draw 10 | jockey Georgia Dobie | trainer Clive Cox (14d 0/6) | headgear h (1st time) | last run - days | form - | MARKET 4.8% | 09:00 median 17.00 | Matchbook 22.00
    DATA: model 8.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Parisian (hrs_17396906975) | 2yo F | 128lb | OR - | draw 6 | jockey George Wood | trainer James Horton (14d 1/3) | headgear t (1st time) | last run - days | form - | MARKET 3.7% | 09:00 median 19.00 | Matchbook 34.00
    DATA: model 8.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Il Suolo (hrs_17397021705) | 2yo C | 133lb | OR - | draw 1 | jockey Joe Leavy | trainer David Menuisier (14d 0/1) | headgear - | last run - days | form - | MARKET 2.4% | 09:00 median 29.00 | Matchbook 55.00
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Victory Max (hrs_17394844964) | 2yo G | 133lb | OR - | draw 2 | jockey Kaiya Fraser | trainer Harry Eustace (14d 0/5) | headgear - | last run 25 days | form 9 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 7.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Nov Lingfield (AW) Flat 8f Standard 9/10 fig 26
    DATA against: Best recent form figure 26, 11 lb below field average; Last-run finishing speed -3.8% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Watchem (hrs_17395561505) | 2yo C | 130lb | OR - | draw 8 | jockey Jonny Peate | trainer James Fanshawe (14d 2/8) | headgear - | last run 17 days | form 8 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 160.00
    DATA: model 7.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 8/9 fig 18
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Best recent form figure 18, 19 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 12:40 Lingfield (AW) | race_id rac_32307832583 | All-Weather Championship Nursery Handicap Stakes
Flat | Class 5 | 7f2y | going Standard | AW | 7 runners | rating band 0-75 | age 2yo
DATA pace: Lone leader - Huwa Baree is the only habitual front-runner and may be allowed an easy lead.
- Palms Oasis (hrs_17392761050) | 2yo C | 133lb | OR 73 | draw 6 | jockey Ross Coakley | trainer Roger Varian (14d 2/9) | headgear - | last run 9 days | form 42142 | MARKET 43.0% | 09:00 median 2.00 | Matchbook 2.18
    comment: Fresh from a second last time out just nine days ago, Palms Oasis has been in the frame in three of his last five, including a win three starts back, and he has run over today's trip and going before.
    DATA: model 22.6% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 7 Nov Southwell (AW) Flat 6f Standard 1/13 fig 69; 28 Nov Southwell (AW) Flat 6f Standard 4/9 fig 71; 8 Dec Wolverhampton (AW) Flat 7f Standard 2/12 fig 83
    DATA for: Best recent form figure 83, 17 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Trainer 22% wins (2/9), last 14 days; Good recent finishing positions
- Yellow Mission (hrs_60819409) | 2yo C | 132lb | OR 66 | draw 4 | jockey Billy Loughnane | trainer Richard Hughes (14d 3/7) | headgear - | last run 7 days | form 5541 | MARKET 23.8% | 09:00 median 3.50 | Matchbook 4.10
    comment: Yellow Mission won last time out and has run over today's trip and going, but that came only seven days ago, and he was fifth in two of the three runs before it.
    DATA: model 15.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 3 Nov Wolverhampton (AW) Flat 7f Standard 5/11 fig 40; 24 Nov Lingfield (AW) Flat 6f Standard 4/10 fig 46; 10 Dec Chelmsford (AW) Flat 7f Standard 1/6 fig 56
    DATA for: Trainer 43% wins (3/7), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 56, 10 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Course: hold-up horses have won 0.7× their fair share at 7f here
- Tredegar Square (hrs_17390467493) | 2yo G | 135lb | OR 75 | draw 7 | jockey Daniel Muscutt | trainer James Fanshawe (14d 2/8) | headgear - | last run 29 days | form 155 | MARKET 8.8% | 09:00 median 9.50 | Matchbook 11.50
    comment: Tredegar Square won three starts back and has been fifth in each of his last two, returning fresh after 29 days and having run over today's trip before.
    DATA: model 24.8% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 10 Aug Kempton Flat 7f Standard To Slow 1/12; 12 Oct Kempton Flat 7f Standard To Slow 5/11; 18 Nov Kempton (AW) Flat 6f Standard / Slow 5/11 fig 59
    DATA for: Official rating 75, 5 lb above field average; Trainer 25% wins (2/8), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 59, 7 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights)
- Huwa Baree (hrs_17390462278) | 2yo C | 134lb | OR 74 | draw 1 | jockey Callum Shepherd | trainer Charlie Johnston (14d 4/16) | headgear - | last run 66 days | form 144 | MARKET 7.7% | 09:00 median 10.00 | Matchbook 14.00
    comment: Huwa Baree booked a win three starts back and has been fourth in each of his last two, so he arrives in solid shape, and he has run over today's trip and going before. The one concern is a 66-day absence, and he carries 134 lb from stall one.
    DATA: model 19.5% | style Leader (led 72% of runs) | runs in data 3 | last 3: 13 Aug Lingfield Flat 7f Standard 1/11; 4 Sep Kempton Flat 8f Standard To Slow 4/12; 12 Oct Kempton Flat 7f Standard To Slow 4/11
    DATA for: Trainer 25% wins (4/16), last 14 days; Has won at this trip or further; Pace: may get an uncontested lead
- Sioux Moon (hrs_17389756167) | 2yo F | 125lb | OR 65 | draw 2 | jockey Kieran Shoemark | trainer Charlie Fellowes (14d 1/4) | headgear - | last run 21 days | form 352555 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.00
    DATA: model 6.3% | style Held up (led 4% of runs) | runs in data 6 | last 3: 21 Sep Leicester Flat 6f Good 5/14; 19 Oct Southwell (AW) Flat 6f Standard 5/13 fig 68; 26 Nov Chelmsford (AW) Flat 6f Standard 5/7 fig 62
    DATA for: Carries 6 lb less than average
    DATA against: Course: hold-up horses have won 0.7× their fair share at 7f here
- Potters Margot (hrs_65322341) | 2yo F | 127lb | OR 67 | draw 3 | jockey Luke Morris | trainer Matt Crawley (14d 0/2) | headgear - | last run 42 days | form 5615 | MARKET 5.9% | 09:00 median 15.00 | Matchbook 15.00
    comment: Potters Margot arrives fit enough after 42 days off, a fifth last time out, and a winner two starts back, having run over today's trip and going before.
    DATA: model 7.1% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 18 Jul Newmarket Flat 7f Good To Firm 6/10; 4 Aug Lingfield Flat 7f Standard 1/9; 5 Nov Chelmsford (AW) Flat 7f Standard 5/11 fig 75
    DATA for: Best recent form figure 75, 9 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Last-run finishing speed +3.5% vs that field (finished strongly); Has won at this trip or further
- Friendly Force (hrs_17389573642) | 2yo F | 129lb | OR 69 | draw 5 | jockey Rowan Scott | trainer Kevin Philippart de Foy (14d 0/4) | headgear - | last run 57 days | form 055 | MARKET 4.3% | 09:00 median 20.00 | Matchbook 24.00
    comment: Winless in her last three, Friendly Force was fifth last time out and fifth the run before, and she returns after 57 days off.
    DATA: model 4.6% | style Held up (led 8% of runs) | runs in data 3 | last 3: 12 Aug Kempton Flat 7f Standard To Slow 10/12; 26 Sep Newmarket Flat 7f Good To Firm 5/10; 21 Oct Kempton (AW) Flat 7f Standard / Slow 5/8 fig 53
    DATA against: Best recent form figure 53, 13 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Course: hold-up horses have won 0.7× their fair share at 7f here

## 1:10 Lingfield (AW) | race_id rac_32307834520 | AWC Finals Day At Newcastle 26th March EBF Novice Stakes (GBB Race)
Flat | Class 4 | 5f6y | going Standard | AW | 6 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 2 of 6 runners.
- Raw Speed (hrs_17396520022) | 2yo G | 133lb | OR - | draw 1 | jockey Billy Loughnane | trainer George Boughey (14d 2/16) | headgear - | last run - days | form - | MARKET 43.1% | 09:00 median 2.00 | Matchbook 2.22
    DATA: model 12.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- The Honey Thief (hrs_62168267) | 2yo G | 133lb | OR - | draw 2 | jockey Luke Morris | trainer Archie Watson (14d 2/8) | headgear - | last run 8 days | form 64 | MARKET 16.6% | 09:00 median 5.50 | Matchbook 5.60
    DATA: model 19.5% | style Unknown | runs in data 1 | last 3: 9 Dec Lingfield (AW) Flat 6f Standard 4/10 fig 54
    DATA for: Best recent form figure 54, 16 lb above field average; Trainer 25% wins (2/8), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Crimson Blaze (hrs_63357497) | 2yo F | 128lb | OR 63 | draw 5 | jockey Daniel Muscutt | trainer Richard Hughes (14d 3/7) | headgear - | last run 26 days | form 864326 | MARKET 14.4% | 09:00 median 6.00 | Matchbook 6.60
    DATA: model 30.3% | style Prominent (led 38% of runs) | runs in data 8 | last 3: 13 Sep Bath Flat 5f Good To Soft 3/7; 1 Oct Nottingham Flat 5f Good 2/4; 21 Nov Lingfield (AW) Flat 5f Standard 6/10 fig 49
    DATA for: Best recent form figure 49, 11 lb above field average; Trainer 43% wins (3/7), last 14 days; Good recent finishing positions
    DATA against: Last-run finishing speed -2.5% vs that field (faded)
- Time To Try (hrs_17397024834) | 2yo F | 128lb | OR - | draw 4 | jockey Kieran Shoemark | trainer James Tate (14d 0/8) | headgear - | last run - days | form - | MARKET 14.1% | 09:00 median 6.50 | Matchbook 6.60
    DATA: model 12.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Cuban Cloud (hrs_66399508) | 2yo F | 128lb | OR - | draw 3 | jockey Joe Leavy | trainer Richard Hannon (14d 3/17) | headgear - | last run - days | form - | MARKET 10.4% | 09:00 median 8.00 | Matchbook 9.60
    DATA: model 12.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Namrood (hrs_17396313508) | 2yo C | 133lb | OR - | draw 6 | jockey Stevie Donohoe | trainer Ollie Sangster (14d 3/17) | headgear - | last run 5 days | form 87 | MARKET 1.4% | 09:00 median 81.00 | Matchbook 100.00
    DATA: model 13.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 2 Dec Southwell (AW) Flat 6f Standard 8/9; 12 Dec Wolverhampton (AW) Flat 5f Standard 7/7 fig 10
    DATA against: Best recent form figure 10, 28 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 1:40 Lingfield (AW) | race_id rac_32307836457 | Make The Move To Midnite Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 1m7f170y | going Standard | AW | 8 runners | rating band 0-80 | age 3yo+
DATA pace: Lone leader - Gaelic Approach is the only habitual front-runner and may be allowed an easy lead.
- Digger One (hrs_46265527) | 5yo G | 138lb | OR 77 | draw 5 | jockey Josephine Gordon | trainer Keiran Burke (14d 0/3) | headgear - | last run 91 days | form 948111 | MARKET 24.1% | 09:00 median 3.50 | Matchbook 3.95 | CHECK (skip line 3.32)
    DATA: model 23.3% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 21 Aug Salisbury Flat 14.2f Good 1/6; 4 Sep Kempton Flat 16f Standard To Slow 1/8; 17 Sep Pontefract Flat 17.1f Good 1/6
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 91-day break
- Mr Freedom (hrs_25286429) | 7yo G | 135lb | OR 74 | draw 8 | jockey Charles Bishop | trainer Sheena West (14d 0/4) | headgear p | last run 29 days | form 544232 | MARKET 18.3% | 09:00 median 4.50 | Matchbook 5.30
    comment: Mr Freedom is consistent, finishing second last time out, third two starts back and second three starts back, and he has run over today's trip and going before.
    DATA: model 17.7% | style Held up (led 4% of runs) | runs in data 9 | last 3: 11 Oct Goodwood Flat 16f Good To Soft 2/12; 5 Nov Chelmsford (AW) Flat 16f Standard 3/6 fig 74; 18 Nov Kempton (AW) Flat 16f Standard / Slow 2/7 fig 70
    DATA for: Best recent form figure 74, 4 lb above field average; Good recent finishing positions
- Rogue Empire (hrs_46077346) | 4yo G | 133lb | OR 72 | draw 9 | jockey Owen Lewis(5) | trainer Roger Teal (14d 2/12) | headgear - | last run 67 days | form 119343 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 6.40
    comment: Rogue Empire arrives with a third last time out, a fourth two starts back and a third three starts back, and has run over today's trip and going, but 67 days off and 133 lb temper the appeal.
    DATA: model 12.8% | style Held up (led 5% of runs) | runs in data 8 | last 3: 4 Sep Kempton Flat 16f Standard To Slow 3/8; 19 Sep Newmarket Flat 18f Good 4/6; 11 Oct Goodwood Flat 16f Good To Soft 3/12
    DATA for: Has won at this trip or further; Good recent finishing positions
- Viyanni (hrs_41596905) | 5yo G | 132lb | OR 71 | draw 6 | jockey Kieran Shoemark | trainer Harry Derham (14d 2/17) | headgear t | last run 77 days | form 7651/7 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.20
    comment: Viyanni was seventh last time out and returns from a 77-day break, and his only win in the last five came two starts back, followed by a fifth, sixth and seventh before that.
    DATA: model 10.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Oct Salisbury Flat 14.2f Soft 7/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Division Day (hrs_53808902) | 4yo G | 132lb | OR 71 | draw 7 | jockey Luke Morris | trainer Lydia Richards (14d 0/0) | headgear v (1st time) | last run 23 days | form 151313 | MARKET 12.6% | 09:00 median 7.40 | Matchbook 6.80
    comment: Division Day has won three of his last six and was third last time out, 23 days ago, so the form is hardly poor, and he has run over today's trip and going.
    DATA: model 10.8% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 4 Sep Kempton Flat 16f Standard To Slow 3/8; 11 Oct Goodwood Flat 16f Good To Soft 1/12; 24 Nov Lingfield (AW) Flat 16f Standard 3/7 fig 66
    DATA for: Has won at this trip or further; Good recent finishing positions; First-time headgear; Course: prominent racers have won 1.3× their fair share at 16f here
- Brosna Town (hrs_37110850) | 5yo G | 137lb | OR 76 | draw 3 | jockey Darragh O'Sullivan(7) | trainer Jessica Bedi (14d 1/8) | headgear tp | last run 16 days | form 36-002 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 14.50
    comment: Brosna Town comes here in good heart after a second last time out just 16 days ago, and he has run over today's trip and going before.
    DATA: model 10.9% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 18 Oct Sedgefield Hurdle 17f Good 5/9 fig 102; 2 Nov Chelmsford (AW) Flat 13.5f Standard 2/6 fig 71; 1 Dec Sedgefield Hurdle 17f Good 3/4 fig 100
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions; Course: prominent racers have won 1.3× their fair share at 16f here
- Gaelic Approach (hrs_52709685) | 3yo G | 130lb | OR 74 | draw 1 | jockey Callum Shepherd | trainer Charlie Johnston (14d 4/16) | headgear v (1st time) | last run 146 days | form 213064 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 22.00
    comment: Gaelic Approach was fourth last time out and sixth two starts back, with a win five starts back the high point of his last six runs.
    DATA: model 5.5% | style Leader (led 83% of runs) | runs in data 8 | last 3: 24 Jun Carlisle Flat 11.2f Good To Firm 10/10; 11 Jul Chester Flat 14.4f Good 6/6; 24 Jul Thirsk Flat 14f Good To Firm 4/5
    DATA for: Trainer 25% wins (4/16), last 14 days; First-time headgear; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -2.2% vs that field (faded); Returns from a 146-day break
- Youthful King (hrs_26299189) | 7yo G | 131lb | OR 70 | draw 2 | jockey Jack Dace(5) | trainer Luke Dace (14d 0/1) | headgear h | last run 23 days | form 440766 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 22.00
    comment: The risk is a winless run, with sixth, sixth and seventh in his last three starts.
    DATA: model 8.2% | style Held up (led 4% of runs) | runs in data 9 | last 3: 28 Oct Kempton (AW) Flat 12f Standard / Slow 7/10 fig 67; 18 Nov Kempton (AW) Flat 12f Standard / Slow 6/13 fig 68; 24 Nov Lingfield (AW) Flat 16f Standard 6/7 fig 64
    DATA against: Poor recent finishing positions

## 2:10 Lingfield (AW) | race_id rac_32307838394 | AWC Season 14 Handicap Stakes
Flat | Class 5 | 7f2y | going Standard | AW | 5 runners | rating band 0-70 | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Dark Mandate (hrs_53294423) | 3yo G | 128lb | OR 62 | draw 4 | jockey Callum Hutchinson | trainer Eve Johnson Houghton (14d 0/7) | headgear - | last run 24 days | form 421244 | MARKET 32.2% | 09:00 median 2.88 | Matchbook 2.94
    comment: Dark Mandate has been consistent, finishing fourth last time out and fourth two starts back, with a win four starts back, and he has run over today's trip and going before.
    DATA: model 25.8% | style Held up (led 8% of runs) | runs in data 6 | last 3: 21 Oct Kempton (AW) Flat 7f Standard / Slow 2/10 fig 62; 2 Nov Chelmsford (AW) Flat 7f Standard 4/13 fig 69; 23 Nov Wolverhampton (AW) Flat 7f Standard 4/11 fig 63
    DATA for: Best recent form figure 69, 5 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here
- Credit Forgedd It (hrs_49143612) | 3yo G | 127lb | OR 61 | draw 3 | jockey Cieren Fallon | trainer Tony Carroll (14d 5/51) | headgear - | last run 5 days | form 302315 | MARKET 29.5% | 09:00 median 3.00 | Matchbook 3.35
    DATA: model 23.7% | style Held up (led 3% of runs) | runs in data 13 | last 3: 21 Oct Kempton (AW) Flat 7f Standard / Slow 3/10 fig 59; 19 Nov Lingfield (AW) Flat 7f Standard 1/13 fig 61; 12 Dec Wolverhampton (AW) Flat 8.5f Standard 5/9 fig 57
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 7f here
- Musical Soldier (hrs_53269237) | 3yo G | 134lb | OR 68 | draw 5 | jockey Billy Loughnane | trainer Ollie Sangster (14d 3/17) | headgear tp | last run 7 days | form 112286 | MARKET 28.2% | 09:00 median 3.00 | Matchbook 3.60
    comment: Musical Soldier won twice and was runner-up twice in the three-to-six-starts-back window, and he has run over today's trip and going before, so a quick seven-day turnaround keeps him fit. The risk is a sixth last time and an eighth the run before, which suggest the sharpness has faded.
    DATA: model 26.7% | style Prominent (led 23% of runs) | runs in data 16 | last 3: 9 Sep Kempton Flat 7f Standard To Slow 2/14; 21 Nov Lingfield (AW) Flat 8f Standard 8/11 fig 58; 10 Dec Chelmsford (AW) Flat 7.5f Standard 6/14 fig 68
    DATA for: Best recent form figure 68, 4 lb above field average; Has won at this trip or further
- Up The Agenda (hrs_53960291) | 3yo G | 135lb | OR 69 | draw 6 | jockey Luke Morris | trainer Laura Mongan (14d 0/2) | headgear - | last run 71 days | form 786495 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 17.00
    comment: He is winless in his last six and has been off for 71 days, but he runs from stall six off 135 lb.
    DATA: model 14.7% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 18 Aug Wolverhampton Flat 6.1f Standard 4/8; 2 Sep Newcastle Flat 7.1f Standard 9/12; 7 Oct Kempton Flat 6f Standard To Slow 5/11
- London Is Blue (hrs_49141001) | 3yo G | 132lb | OR 66 | draw 1 | jockey Finley Marsh | trainer Richard Hughes (14d 3/7) | headgear - | last run 16 days | form 202568 | MARKET 3.9% | 09:00 median 23.00 | Matchbook 26.00
    comment: London Is Blue has been placed twice in his last six, finishing second four starts back and second six starts back, and returns just 16 days after an eighth last time out, having run over today's trip and going before.
    DATA: model 9.1% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 1 Sep Brighton Flat 5.3f Good 5/6; 2 Nov Chelmsford (AW) Flat 5f Standard 6/7 fig 58; 1 Dec Kempton (AW) Flat 7f Standard / Slow 8/10 fig 56
    DATA for: Trainer 43% wins (3/7), last 14 days
    DATA against: Best recent form figure 58, 6 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights)

## 2:40 Lingfield (AW) | race_id rac_32307840331 | Midnite Ain't Your Grandad's Bookie Handicap Stakes
Flat | Class 4 | 6f1y | going Standard | AW | 7 runners | rating band 0-85 | age 3yo+
DATA pace: Lone leader - Tenbob Tommy is the only habitual front-runner and may be allowed an easy lead.
- Veil of Clouds (hrs_65225195) | 3yo F | 135lb | OR 84 | draw 6 | jockey Harry Davies | trainer Simon Crisford (14d 3/12) | headgear t | last run 103 days | form 525311 | MARKET 31.1% | 09:00 median 2.75 | Matchbook 3.10
    comment: The one concern is a 103-day break, though she carries 135 lb from draw 6.
    DATA: model 32.8% | style Prominent (led 38% of runs) | runs in data 6 | last 3: 17 Jul Wolverhampton Flat 6.1f Standard 3/12; 17 Aug Lingfield Flat 6f Standard 1/5; 5 Sep Kempton Flat 6f Standard To Slow 1/11
    DATA for: Official rating 84, 6 lb above field average; Trainer 25% wins (3/12), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Returns from a 103-day break
- Seven Questions (hrs_35336917) | 5yo G | 129lb | OR 78 | draw 2 | jockey Jack Dace(5) | trainer Robert Cowell (14d 0/4) | headgear - | last run 8 days | form 487542 | MARKET 19.6% | 09:00 median 4.50 | Matchbook 4.80
    DATA: model 19.4% | style Prominent (led 23% of runs) | runs in data 13 | last 3: 21 Nov Lingfield (AW) Flat 6f Standard 5/11 fig 75; 7 Dec Wolverhampton (AW) Flat 6f Standard 4/9 fig 72; 9 Dec Lingfield (AW) Flat 6f Standard 2/9 fig 80
    DATA for: Best recent form figure 80, 6 lb above field average
- Atticum (hrs_56525413) | 3yo C | 133lb | OR 82 | draw 1 | jockey Billy Loughnane | trainer Robert Cowell (14d 0/4) | headgear - | last run 19 days | form 553342 | MARKET 18.8% | 09:00 median 4.50 | Matchbook 5.20
    comment: Atticum comes here in sound form, second last time out and in the frame in three of his last four, with a fresh 19 days since that run and experience of today's trip and going.
    DATA: model 21.2% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 29 Jul Sandown Flat 5f Good To Firm 3/6; 3 Oct Ascot Flat 5f Good To Firm 4/12; 28 Nov Southwell (AW) Flat 5f Standard 2/7 fig 78
    DATA for: Best recent form figure 78, 4 lb above field average; Good recent finishing positions
- Romeo Montague (hrs_49142688) | 3yo G | 126lb | OR 75 | draw 5 | jockey George Wood | trainer Richard Spencer (14d 2/2) | headgear t (1st time) | wind surgery | last run 105 days | form 317-53 | MARKET 8.4% | 09:00 median 10.00 | Matchbook 12.00
    comment: Third last time out, he has run over today's trip and going, but a 105-day absence and a fifth and a seventh in the two runs before that temper the appeal.
    DATA: model 6.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 5 Feb Southwell Flat 6.1f Standard 5/5; 3 Sep Lingfield Flat 6f Standard 3/7
    DATA for: First-time headgear
    DATA against: Returns from a 105-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Combustion (hrs_37505181) | 5yo G | 127lb | OR 76 | draw 3 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/5) | headgear - | last run 173 days | form 111209 | MARKET 7.5% | 09:00 median 12.00 | Matchbook 12.50
    comment: Combustion won three in a row before a second, then was unplaced and finished a ninth last time out, and he now returns after 173 days off.
    DATA: model 4.2% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 26 Mar Chelmsford Flat 6f Standard 2/9; 1 May Ascot Flat 5f Good To Firm 17/17; 27 Jun Windsor Flat 6.1f Good To Firm 9/10
    DATA for: Has won at this trip or further
    DATA against: Returns from a 173-day break
- Tenbob Tommy (hrs_47313693) | 5yo G | 127lb | OR 76 | draw 7 | jockey Charles Bishop | trainer Sheena West (14d 0/4) | headgear - | last run 8 days | form 132765 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 13.50
    comment: Tenbob Tommy has slipped to a fifth last time out, with a sixth and a seventh before that, so the trend is downhill despite a win six starts back.
    DATA: model 10.8% | style Leader (led 57% of runs) | runs in data 7 | last 3: 11 Sep Salisbury Flat 6f Soft 7/8; 23 Sep Goodwood Flat 6f Good 6/15; 9 Dec Lingfield (AW) Flat 6f Standard 5/9 fig 68
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Best recent form figure 68, 6 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights)
- Star Chorus (hrs_45887737) | 4yo G | 129lb | OR 78 | draw 4 | jockey Callum Shepherd | trainer Mike Murphy (14d 2/5) | headgear - | last run 17 days | form 401009 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.50
    comment: The risk is a ninth last time out and three unplaced runs in his last five.
    DATA: model 5.7% | style Midfield (led 8% of runs) | runs in data 17 | last 3: 31 Oct Newmarket Flat 6f Good To Soft 10/10 fig 63; 21 Nov Lingfield (AW) Flat 6f Standard 11/11 fig 64; 30 Nov Kempton (AW) Flat 6f Standard / Slow 9/11 fig 70
    DATA for: Trainer 40% wins (2/5), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 70, 4 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 3:10 Lingfield (AW) | race_id rac_32307842268 | Midnite Built Different Handicap Stakes
Flat | Class 6 | 6f1y | going Standard | AW | 10 runners | rating band 0-55 | age 3yo+
DATA pace: Even - Two likely leaders (Roman Spring, Barnsnape Boy). A fair, even gallop is most likely.
- Roman Spring (hrs_31069234) | 6yo G | 135lb | OR 54 | draw 3 | jockey Billy Loughnane | trainer Rachel Cook & John Bridger (14d 0/6) | headgear t | last run 10 days | form 161572 | MARKET 21.9% | 09:00 median 3.75 | Matchbook 4.40 | CHECK (skip line 3.56)
    comment: Roman Spring arrives in good heart, second last time out just ten days ago and a winner four and six starts back, with experience of both today's trip and the going. Carrying 135 lb from stall three, the main risk is an inconsistent run of form in between, with a seventh two starts back.
    DATA: model 15.8% | style Prominent (led 43% of runs) | runs in data 17 | last 3: 29 Oct Bath Flat 5.5f Soft 5/16 fig 57; 19 Nov Lingfield (AW) Flat 5f Standard 7/7 fig 35; 7 Dec Lingfield (AW) Flat 6f Standard 2/11 fig 59
    DATA for: Best recent form figure 59, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 54, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Stock Market (hrs_52897138) | 3yo G | 141lb | OR 54 | draw 9 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 5/51) | headgear b | last run 10 days | form 302541 | MARKET 18.2% | 09:00 median 4.50 | Matchbook 5.40
    comment: Fresh from a win last time out just ten days ago, Stock Market has also run over today's trip and on this going, and he's a fourth and a fifth in the two runs before that.
    DATA: model 23.8% | style Held up (led 4% of runs) | runs in data 13 | last 3: 15 Oct Brighton Flat 6f Good 5/9 fig 49; 2 Dec Newcastle (AW) Flat 6f Standard 4/14 fig 51; 7 Dec Lingfield (AW) Flat 6f Standard 1/11 fig 62
    DATA for: Best recent form figure 62, 9 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Official rating 54, 7 lb above field average; Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 12 lb more than average
- Henry Tudor (hrs_53420332) | 4yo G | 127lb | OR 46 | draw 6 | jockey Luke Morris | trainer Mark Hoad (14d 0/1) | headgear - | last run 21 days | form 343363 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 6.20
    comment: The main risk is that he's yet to win in those six starts and may again find one too good.
    DATA: model 12.2% | style Prominent (led 4% of runs) | runs in data 13 | last 3: 12 Oct Kempton Flat 6f Standard To Slow 3/10; 28 Oct Kempton (AW) Flat 6f Standard / Slow 6/11 fig 42; 26 Nov Chelmsford (AW) Flat 6f Standard 3/12 fig 57
    DATA for: Best recent form figure 57, 4 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Barnsnape Boy (hrs_37702378) | 5yo G | 126lb | OR 44 | draw 10 | jockey Tyler Heard | trainer Jim Boyle (14d 1/12) | headgear p | last run 3 days | form 873874 | MARKET 15.0% | 09:00 median 5.50 | Matchbook 6.40
    comment: Barnsnape Boy is winless in his last six, with a fourth last time out the best of recent efforts bar a third four starts back, and he is back after only three days.
    DATA: model 10.2% | style Leader (led 23% of runs) | runs in data 11 | last 3: 29 Oct Bath Flat 5.5f Soft 8/16 fig 42; 24 Nov Lingfield (AW) Flat 7f Standard 7/11 fig 39; 14 Dec Lingfield (AW) Flat 6f Standard 4/12 fig 44
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 44, 9 lb below field average
- Bungle Bay (hrs_25040610) | 7yo G | 128lb | OR 47 | draw 4 | jockey Joe Leavy | trainer James Evans (14d 0/4) | headgear - | last run 44 days | form 224385 | MARKET 11.2% | 09:00 median 7.50 | Matchbook 8.40
    comment: Bungle Bay has been in the frame in three of his last six, with a second six starts back and a third three starts back, and he has run over today's trip and going.
    DATA: model 7.7% | style Prominent (led 29% of runs) | runs in data 10 | last 3: 21 Sep Wolverhampton Flat 7.2f Standard 3/9; 28 Sep Wolverhampton Flat 7.2f Standard 8/11; 3 Nov Wolverhampton (AW) Flat 7f Standard 5/10 fig 45
    DATA against: Best recent form figure 45, 8 lb below field average; Aged 7, older than most of this field
- Mintana (hrs_29761347) | 6yo M | 127lb | OR 46 | draw 5 | jockey Alfie Redman(7) | trainer James Evans (14d 0/4) | headgear p | last run 49 days | form 362953 | MARKET 7.3% | 09:00 median 12.00 | Matchbook 13.50
    comment: Mintana bounces in off a third last time out and has run over today's trip and going, but she's yet to win in her last six starts and returns after 49 days off.
    DATA: model 10.1% | style Prominent (led 4% of runs) | runs in data 12 | last 3: 28 Sep Wolverhampton Flat 7.2f Standard 9/11; 13 Oct Wolverhampton Flat 7.2f Standard 5/9; 29 Oct Bath Flat 5.5f Soft 3/16 fig 53
    DATA for: Recent figures 7 lb above its current mark (looks well handicapped); Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further
- Beach Partee (hrs_49141645) | 3yo G | 128lb | OR 47 | draw 2 | jockey Christian Howarth(3) | trainer Scott Dixon (14d 5/20) | headgear v | last run 15 days | form 304490 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 19.00
    comment: Beach Partee is yet to win in his last six, though a fourth three starts back and another fourth four starts back show he can get involved, and he has run over today's trip and going.
    DATA: model 5.5% | style Prominent (led 23% of runs) | runs in data 21 | last 3: 3 Nov Wolverhampton (AW) Flat 5f Standard 4/9 fig 49; 23 Nov Wolverhampton (AW) Flat 5f Standard 9/10 fig 35; 2 Dec Newcastle (AW) Flat 6f Standard 13/14 fig 38
    DATA for: Trainer 25% wins (5/20), last 14 days
- Canderelly (hrs_56746410) | 3yo F | 128lb | OR 47 | draw 8 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/5) | headgear - | last run 393 days | form 0800- | MARKET 3.0% | 09:00 median 26.00 | Matchbook 38.00
    comment: Canderelly is winless in her last four, unplaced last time out and an eighth three starts back, and she returns after 393 days off, so fitness is a real question.
    DATA: model 8.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 393-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Whazzimo (hrs_63618688) | 3yo F | 129lb | OR 48 | draw 7 | jockey George Wood | trainer Robert Cowell (14d 0/4) | headgear - | last run 52 days | form 59990 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 100.00
    comment: Winless in her last five, Whazzimo was unplaced last time out and a ninth three starts back is part of a modest run, though she has run over today's trip and going before.
    DATA: model 5.2% | style Held up (led 4% of runs) | runs in data 5 | last 3: 13 Jun Bath Flat 5.7f Good 9/11; 6 Jul Lingfield Flat 8f Standard 9/10; 26 Oct Southwell (AW) Flat 7f Standard 11/11
    DATA against: Last-run finishing speed -7.8% vs that field (faded); Poor recent finishing positions
- Bluesy Moon (hrs_40669111) | 4yo F | 126lb | OR 40 | draw 1 | jockey Gina Mangan | trainer Michael Attwater (14d 0/15) | headgear p | last run 95 days | form 90-970 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    comment: Winless in her last five, with a seventh two starts back and a ninth three starts back the best of it, Bluesy Moon returns after 95 days and is hard to fancy.
    DATA: model 1.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 30 Apr Lingfield Flat 6f Standard 9/10; 25 Aug Lingfield Flat 5f Standard 7/9; 13 Sep Bath Flat 5f Good To Soft 12/13
    DATA against: Official rating 40, 7 lb below field average; Trainer 0 wins from 15 runs, last 14 days; Poor recent finishing positions; Returns from a 95-day break
