# Card review packet: Lingfield (AW), 2026-12-07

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


## 11:07 Lingfield (AW) | race_id rac_32306786603 | Midnite Built Different Novice Stakes (GBB Race)
Flat | Class 4 | 6f1y | going Standard | AW | 5 runners | rating band - | age 3yo+
DATA pace: Lone leader - Perola is the only habitual front-runner and may be allowed an easy lead.
- Perola (hrs_49141806) | 3yo G | 130lb | OR 71 | draw 4 | jockey Finley Marsh | trainer Richard Hughes (14d 0/8) | headgear - | wind surgery | last run 189 days | form 24-235 | MARKET 47.3% | 09:00 median 1.91 | Matchbook 2.02
    DATA: model 25.2% | style Leader (led 38% of runs) | runs in data 3 | last 3: 16 Feb Wolverhampton Flat 6.1f Standard 2/5; 2 Mar Wolverhampton Flat 7.2f Standard 3/6; 1 Jun Lingfield Flat 7f Good 5/7
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Returns from a 189-day break
- Prosewriter (hrs_17394425678) | 3yo G | 137lb | OR 73 | draw 2 | jockey Luke Morris | trainer Archie Watson (14d 0/5) | headgear - | last run 13 days | form 17 | MARKET 33.7% | 09:00 median 2.63 | Matchbook 2.88
    DATA: model 49.4% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 26 Oct Southwell (AW) Flat 6f Standard 1/10 fig 58; 24 Nov Wolverhampton (AW) Flat 6f Standard 7/10 fig 70
    DATA for: Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Easton Arrow (hrs_63809564) | 3yo F | 125lb | OR - | draw 1 | jockey Rob Hornby | trainer Charles Hills (14d 0/4) | headgear h (1st time) | last run - days | form - | MARKET 10.8% | 09:00 median 8.00 | Matchbook 9.20
    DATA: model 11.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Albertilini (hrs_17391986101) | 3yo C | 130lb | OR - | draw 6 | jockey Taylor Fisher | trainer Charlie Pike (14d 0/10) | headgear - | last run - days | form - | MARKET 5.2% | 09:00 median 17.00 | Matchbook 19.50
    DATA: model 11.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Au Point (hrs_17390823156) | 3yo F | 125lb | OR - | draw 5 | jockey Hector Crouch | trainer Michael Bell (14d 1/4) | headgear - | last run 112 days | form 0 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 38.00
    DATA: model 2.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Aug Lingfield Flat 8f Standard 10/10
    DATA against: Last-run finishing speed -2.3% vs that field (faded); Returns from a 112-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 11:37 Lingfield (AW) | race_id rac_32306788540 | Midnite It's Actually Pretty Good Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 1m4f | going Standard | AW | 7 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Fahidi (hrs_55091897) | 3yo G | 136lb | OR 79 | draw 6 | jockey Callum Hutchinson | trainer Andrew Balding (14d 3/30) | headgear - | last run 20 days | form -40513 | MARKET 44.1% | 09:00 median 2.00 | Matchbook 2.18
    comment: Fahidi arrives in good heart, third last time out and a winner two starts back, with just 20 days since that run and experience of today's trip and going.
    DATA: model 39.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 5 Oct Kempton Flat 11f Standard To Slow 5/9; 27 Oct Wolverhampton (AW) Flat 12f Standard 1/10 fig 76; 17 Nov Southwell (AW) Flat 12f Standard 3/11 fig 90
    DATA for: Best recent form figure 90, 19 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Official rating 79, 6 lb above field average; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Great Bedwyn (hrs_29227086) | 6yo G | 140lb | OR 79 | draw 5 | jockey Sean Levey | trainer Richard Hannon (14d 3/18) | headgear - | last run 84 days | form 283375 | MARKET 18.2% | 09:00 median 5.00 | Matchbook 5.20
    comment: Great Bedwyn bumped into a fifth last time out and has mixed form before that, with a third three starts back, another third four back and a second six starts ago.
    DATA: model 17.1% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 15 Aug Newbury Flat 12f Good To Firm 3/5; 31 Aug Epsom Downs Flat 12f Good To Soft 7/14; 14 Sep Windsor Flat 11.4f Good To Soft 5/9
    DATA for: Official rating 79, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Charlie's Choice (hrs_34775195) | 6yo G | 132lb | OR 71 | draw 1 | jockey Taryn Langley(5) | trainer David Simcock (14d 2/13) | headgear - | last run 11 days | form 448747 | MARKET 11.7% | 09:00 median 6.50 | Matchbook 9.20
    DATA: model 10.3% | style Held up (led 3% of runs) | runs in data 16 | last 3: 27 Oct Wolverhampton (AW) Flat 12f Standard 7/10 fig 67; 23 Nov Wolverhampton (AW) Flat 12f Standard 4/11 fig 75; 26 Nov Chelmsford (AW) Flat 10f Standard 7/10 fig 66
    DATA for: Best recent form figure 75, 4 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Joseph (hrs_47250987) | 4yo G | 135lb | OR 74 | draw 2 | jockey Hector Crouch | trainer John Butler (14d 3/15) | headgear p | last run 32 days | form 443137 | MARKET 11.2% | 09:00 median 7.50 | Matchbook 9.00
    comment: Joseph has been consistent, with a win three starts back and a third two starts back, but he was a seventh last time out and returns after 32 days.
    DATA: model 16.2% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 2 Sep Kempton Flat 11f Standard To Slow 1/5; 23 Sep Kempton Flat 11f Standard To Slow 3/8; 5 Nov Southwell (AW) Flat 12f Standard 7/9 fig 63
    DATA for: Trainer 20% wins (3/15), last 14 days; Good recent finishing positions
    DATA against: Best recent form figure 63, 8 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Educator (hrs_26036332) | 7yo G | 135lb | OR 74 | draw 3 | jockey Marco Ghiani | trainer Henrietta C Knight (14d 0/9) | headgear b | last run 63 days | form 231179 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 16.50
    comment: Educator is hard to fancy after a ninth last time out and a seventh the start before, and he returns from 63 days off, though he won three and four starts back and has run over today's trip and going.
    DATA: model 5.6% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 4 Sep Kempton Flat 16f Standard To Slow 7/8; 17 Sep Yarmouth Flat 14.1f Good 9/10; 5 Oct Stratford Hurdle 18.7f Good To Firm 6/6
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -3.5% vs that field (faded); Poor recent finishing positions
- Raintown (hrs_32371423) | 6yo G | 125lb | OR 64 | draw 4 | jockey Luke Morris | trainer J. S. Moore (14d 0/12) | headgear p | last run 16 days | form 312377 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 22.00
    comment: Raintown has slipped to back-to-back seventh-place finishes after a third three starts back, which makes him hard to fancy, and he carries 125 lb off an official mark of 64.
    DATA: model 4.3% | style Held up (led 3% of runs) | runs in data 12 | last 3: 28 Aug Ffos Las Flat 11.9f Good To Soft 3/5; 18 Sep Newbury Flat 10f Good 7/8; 21 Nov Lingfield (AW) Flat 12f Standard 7/12 fig 62
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Best recent form figure 62, 9 lb below field average; Official rating 64, 9 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Thinthread (hrs_47621434) | 4yo G | 134lb | OR 73 | draw 7 | jockey Neil Callan | trainer George Baker (14d 0/8) | headgear - | last run 11 days | form 507490 | MARKET 3.8% | 09:00 median 23.00 | Matchbook 27.00
    comment: The risk is a winless run, with a fourth three starts back his best recent finish.
    DATA: model 7.3% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 23 Sep Kempton Flat 11f Standard To Slow 4/8; 28 Oct Kempton (AW) Flat 12f Standard / Slow 9/10 fig 64; 26 Nov Chelmsford (AW) Flat 10f Standard 10/10 fig 57
    DATA against: Best recent form figure 64, 7 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days

## 12:07 Lingfield (AW) | race_id rac_32307208869 | ARC AW Horse Of The Month Bonus EBF Restricted Maiden Fillies' Stakes (For Horses In Bands C And D) (Div I) (GBB/GBBPlus Race)
Flat | Class 4 | 1m1y | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mystic Shadow (hrs_17393459860) | 2yo F | 128lb | OR - | draw 7 | jockey Hector Crouch | trainer Ralph Beckett (14d 2/11) | headgear p (1st time) | last run 60 days | form 5 | MARKET 35.1% | 09:00 median 2.50 | Matchbook 2.56
    DATA: model 26.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Oct Bath Flat 8f Good 5/13
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Bet You Can't (hrs_17395546903) | 2yo F | 128lb | OR - | draw 5 | jockey Shane Foley | trainer George Boughey (14d 2/21) | headgear t (1st time) | last run 12 days | form 6 | MARKET 26.9% | 09:00 median 3.00 | Matchbook 3.60
    DATA: model 10.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Nov Kempton (AW) Flat 7f Standard / Slow 6/10 fig 37
    DATA for: First-time headgear
    DATA against: Best recent form figure 37, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Mark's Queen (hrs_17395990178) | 2yo F | 128lb | OR - | draw 9 | jockey Jack Callan | trainer Charlie Johnston (14d 0/14) | headgear - | last run - days | form - | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.40
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Farouche (hrs_17393325313) | 2yo F | 125lb | OR 60 | draw 1 | jockey Marco Ghiani | trainer Stuart Williams (14d 1/11) | headgear - | last run 18 days | form 644 | MARKET 8.5% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 12.7% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 6 Oct Brighton Flat 8f Good To Firm 6/9; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 4/9 fig 52; 19 Nov Lingfield (AW) Flat 7f Standard 4/9 fig 51
    DATA for: Best recent form figure 52, 10 lb above field average
- Zorya (hrs_17392424161) | 2yo F | 125lb | OR - | draw 3 | jockey Kieran O'Neill | trainer Marco Botti (14d 4/15) | headgear - | last run - days | form - | MARKET 6.5% | 09:00 median 13.00 | Matchbook 14.50
    DATA: model 7.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 27% wins (4/15), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mesolithic (hrs_17393702879) | 2yo F | 128lb | OR - | draw 2 | jockey Daniel Muscutt | trainer James Fanshawe (14d 0/7) | headgear - | last run 17 days | form 58 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 27.00
    DATA: model 10.4% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 21 Oct Kempton (AW) Flat 7f Standard / Slow 5/10 fig 58; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 8/10 fig 37
    DATA for: Best recent form figure 58, 16 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Princess Lydia (hrs_17396589903) | 2yo F | 125lb | OR - | draw 6 | jockey Rob Hornby | trainer Jonathan Portman (14d 0/7) | headgear - | last run - days | form - | MARKET 2.7% | 09:00 median 29.00 | Matchbook 44.00
    DATA: model 7.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Atina Superiore (hrs_17394186831) | 2yo F | 128lb | OR - | draw 10 | jockey Luke Morris | trainer Ed de Giles (14d 0/3) | headgear - | last run 12 days | form 7 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 46.00
    DATA: model 9.3% | style Unknown | runs in data 1 | last 3: 25 Nov Kempton (AW) Flat 7f Standard / Slow 7/10 fig 36
    DATA against: Best recent form figure 36, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Scarlett's Spell (hrs_17394053327) | 2yo F | 128lb | OR - | draw 8 | jockey Kaiya Fraser | trainer Ed Dunlop (14d 2/7) | headgear - | last run 35 days | form 88 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 70.00
    DATA: model 4.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 21 Oct Newmarket Flat 7f Good To Soft 8/8 fig 0; 2 Nov Chelmsford (AW) Flat 7f Standard 8/12 fig 30
    DATA for: Trainer 29% wins (2/7), last 14 days
    DATA against: Best recent form figure 30, 12 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Parisienne Love (hrs_17393326356) | 2yo F | 125lb | OR - | draw 4 | jockey Callum Hutchinson | trainer Hughie Morrison (14d 1/9) | headgear - | last run 45 days | form 88 | MARKET 1.0% | 09:00 median 81.00 | Matchbook 190.00
    DATA: model 4.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 Oct Brighton Flat 8f Good To Firm 8/9; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 8/9 fig 39
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 12:37 Lingfield (AW) | race_id rac_32306790477 | ARC AW Horse Of The Month Bonus EBF Restricted Maiden Fillies' Stakes (For Horses In Bands C And D) (Div II) (GBB/GBBPlus Race)
Flat | Class 4 | 1m1y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Jahami (hrs_17392372011) | 2yo F | 128lb | OR 72 | draw 8 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/7) | headgear - | last run 45 days | form 322 | MARKET 46.9% | 09:00 median 1.83 | Matchbook 1.93
    DATA: model 41.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 19 Sep Newcastle Flat 6f Standard 3/10; 6 Oct Southwell Flat 7.1f Standard 2/13; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 2/9 fig 62
    DATA for: Best recent form figure 62, 9 lb above field average; Trainer 29% wins (2/7), last 14 days; Good recent finishing positions
- Lady Perdita (hrs_17394049155) | 2yo F | 128lb | OR - | draw 7 | jockey Hector Crouch | trainer Charlie Johnston (14d 0/14) | headgear h | last run 45 days | form 3 | MARKET 18.8% | 09:00 median 3.75 | Matchbook 5.70
    DATA: model 14.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 3/9 fig 55
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Another Sky (hrs_17394046026) | 2yo F | 125lb | OR - | draw 3 | jockey Jack Callan | trainer Owen Burrows (14d 1/6) | headgear - | last run 47 days | form 4 | MARKET 16.0% | 09:00 median 5.00 | Matchbook 5.90
    DATA: model 10.6% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 21 Oct Kempton (AW) Flat 7f Standard / Slow 4/10 fig 58
    DATA for: Best recent form figure 58, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Garden Maze (hrs_17392419989) | 2yo F | 125lb | OR - | draw 2 | jockey Callum Hutchinson | trainer Andrew Balding (14d 3/30) | headgear - | last run 12 days | form 7 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 15.50
    DATA: model 6.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Nov Kempton (AW) Flat 7f Standard / Slow 7/9 fig 47
    DATA against: Best recent form figure 47, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Sacred Moment (hrs_17389262828) | 2yo F | 128lb | OR - | draw 4 | jockey Shane Foley | trainer Ed Walker (14d 2/23) | headgear - | last run 63 days | form 7 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 21.00
    DATA: model 4.0% | style Unknown | runs in data 1 | last 3: 5 Oct Wolverhampton Flat 6.1f Standard 7/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Tropiks (hrs_17396593032) | 2yo F | 128lb | OR - | draw 5 | jockey Charles Bishop | trainer Alan King (14d 2/19) | headgear - | last run - days | form - | MARKET 3.2% | 09:00 median 26.00 | Matchbook 34.00
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mary Carr (hrs_17396587817) | 2yo F | 125lb | OR - | draw 6 | jockey Kaiya Fraser | trainer Harry Eustace (14d 0/2) | headgear - | last run - days | form - | MARKET 2.6% | 09:00 median 34.00 | Matchbook 36.00
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Palanova (hrs_17396588860) | 2yo F | 125lb | OR - | draw 9 | jockey Kieran O'Neill | trainer Rachel Cook & John Bridger (14d 1/2) | headgear - | last run - days | form - | MARKET 0.7% | 09:00 median 101.00 | Matchbook 220.00
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Catalistic (hrs_17391883887) | 2yo F | 128lb | OR - | draw 1 | jockey George Wood | trainer Rod Millman (14d 0/4) | headgear - | last run 17 days | form 07 | MARKET 0.6% | 09:00 median 126.00 | Matchbook 320.00
    DATA: model 2.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 7 Sep Windsor Flat 6.1f Good 14/14; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 7/10 fig 45
    DATA against: Best recent form figure 45, 8 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 1:07 Lingfield (AW) | race_id rac_32306792414 | AWC Season 14 Nursery Handicap Stakes
Flat | Class 5 | 5f6y | going Standard | AW | 7 runners | rating band 0-75 | age 2yo
DATA pace: Strong pace - 3 habitual front-runners (Urumita, Birkacre Brow, Wopbopaloomop). A contested lead should set things up for horses coming from behind.
- Urumita (hrs_17391345699) | 2yo F | 135lb | OR 75 | draw 6 | jockey Sean Levey | trainer Richard Hannon (14d 3/18) | headgear - | last run 20 days | form 45213 | MARKET 27.2% | 09:00 median 3.25 | Matchbook 3.55 | CHECK (skip line 3.09)
    comment: Urumita arrives in solid order, third last time out and a winner two starts back, with a second three starts back, and she's fresh enough after 20 days off.
    DATA: model 25.0% | style Leader (led 54% of runs) | runs in data 5 | last 3: 29 Sep Wolverhampton Flat 6.1f Standard 2/7; 8 Oct Bath Flat 5f Good 1/7; 17 Nov Southwell (AW) Flat 5f Standard 3/5 fig 71
    DATA for: Official rating 75, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Pace: likely to be taken on for the lead
- Go Go Girl (hrs_17392055982) | 2yo F | 131lb | OR 71 | draw 7 | jockey Harry Davies | trainer Clive Cox (14d 2/6) | headgear - | last run 21 days | form 325 | MARKET 17.6% | 09:00 median 5.00 | Matchbook 5.40
    comment: Go Go Girl has been in the frame twice in her last three, a second two starts back and a third three starts back, and she returns fresh after 21 days with experience of today's trip and going.
    DATA: model 23.3% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 14 Sep Windsor Flat 5.1f Good To Soft 3/10; 8 Oct Bath Flat 5f Good 2/7; 16 Nov Wolverhampton (AW) Flat 6f Standard 5/9 fig 66
    DATA for: Trainer 33% wins (2/6), last 14 days; Good recent finishing positions
- Naval Cop (hrs_62169464) | 2yo F | 127lb | OR 67 | draw 5 | jockey Marco Ghiani | trainer Dylan Cunha (14d 4/19) | headgear - | last run 13 days | form 513701 | MARKET 16.0% | 09:00 median 5.50 | Matchbook 6.00
    comment: Naval Cop won last time out, 13 days ago, and has run over today's trip and going, but she was unplaced two starts back and a seventh three starts back, so the form is patchy.
    DATA: model 9.6% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 27 Sep Ffos Las Flat 5f Soft 7/8; 15 Oct Southwell (AW) Flat 5f Standard 10/12 fig 48; 24 Nov Lingfield (AW) Flat 5f Standard 1/10 fig 66
    DATA for: Trainer 21% wins (4/19), last 14 days; Has won at this trip or further
- Romeo Guest (hrs_63742049) | 2yo G | 129lb | OR 69 | draw 1 | jockey George Bass | trainer Jack Channon (14d 1/11) | headgear - | last run 21 days | form 5933 | MARKET 11.6% | 09:00 median 7.50 | Matchbook 8.40
    comment: Romeo Guest has finished third in each of his last two starts, a solid recent profile, and he's fresh enough after 21 days off, having run over today's trip and going before.
    DATA: model 13.2% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 15 Sep Wolverhampton Flat 6.1f Standard 9/10; 30 Sep Kempton Flat 6f Standard To Slow 3/10; 16 Nov Wolverhampton (AW) Flat 6f Standard 3/9 fig 67
    DATA for: Good recent finishing positions
- Birkacre Brow (hrs_65005199) | 2yo F | 131lb | OR 71 | draw 2 | jockey Hector Crouch | trainer James Tate (14d 0/6) | headgear - | last run 63 days | form 402172 | MARKET 10.9% | 09:00 median 8.00 | Matchbook 9.20
    comment: She has run over today's trip and going, and carries 131 lb from stall two.
    DATA: model 11.6% | style Leader (led 29% of runs) | runs in data 6 | last 3: 20 Aug Lingfield Flat 5f Standard 1/8; 12 Sep Bath Flat 5f Good 7/10; 5 Oct Wolverhampton Flat 5.1f Standard 2/10
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Halliwell Stream (hrs_64847307) | 2yo F | 127lb | OR 67 | draw 4 | jockey Daniel Muscutt | trainer Jane Chapple-Hyam (14d 0/2) | headgear - | last run 59 days | form 4457 | MARKET 8.6% | 09:00 median 9.00 | Matchbook 11.50
    comment: The main risk is a seventh last time out and 59 days off, so she may need the run.
    DATA: model 5.6% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 3 Jun Nottingham Flat 5f Good 4/10; 16 Sep Beverley Flat 5f Good 5/9; 9 Oct Kempton Flat 6f Standard To Slow 7/8
- Wopbopaloomop (hrs_60820375) | 2yo F | 126lb | OR 66 | draw 3 | jockey George Wood | trainer Richard Spencer (14d 0/1) | headgear t | last run 81 days | form 64618 | MARKET 8.0% | 09:00 median 11.00 | Matchbook 11.50
    comment: The one concern is an eighth last time out and an 81-day absence.
    DATA: model 11.7% | style Leader (led 57% of runs) | runs in data 5 | last 3: 16 May Doncaster Flat 5f Good To Soft 6/9; 7 Sep Windsor Flat 6.1f Good 1/14; 17 Sep Southwell Flat 6.1f Standard 8/12
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -2.8% vs that field (faded); Pace: likely to be taken on for the lead

## 1:37 Lingfield (AW) | race_id rac_32306794351 | All-Weather Championships Season XIV Winter Oaks Trial Fillies' Handicap Stakes (GBBPlus Race)
Flat | Class 2 | 1m2f | going Standard | AW | 7 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Dove Tale (hrs_58283078) | 3yo F | 120lb | OR 86 | draw 4 | jockey Tyler Heard | trainer John & Thady Gosden (14d 4/18) | headgear - | last run 38 days | form 9-3131 | MARKET 29.2% | 09:00 median 3.00 | Matchbook 3.30 | CHECK (skip line 2.85)
    comment: Dove Tale arrives in fine heart after winning last time out and again three starts back, with a third two starts back, and she has run over today's trip and going before.
    DATA: model 17.5% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 13 Aug Lingfield Flat 10f Standard 1/9; 8 Sep Leicester Flat 10f Good To Soft 3/7; 30 Oct Newmarket Flat 10f Good To Soft 1/6 fig 81
    DATA for: Trainer 22% wins (4/18), last 14 days; Last-run finishing speed +3.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- She Commands (hrs_55882379) | 3yo F | 125lb | OR 91 | draw 6 | jockey Hector Crouch | trainer Ralph Beckett (14d 2/11) | headgear - | last run 50 days | form -10196 | MARKET 27.2% | 09:00 median 3.00 | Matchbook 3.60
    comment: She Commands has won twice in her last five starts, a winner three starts back and again five starts back, and she has run over today's trip and going before.
    DATA: model 8.4% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 19 Jun Ascot Flat 8f Good To Firm 20/30; 11 Aug Lingfield Flat 10f Standard 1/9; 16 Sep Yarmouth Flat 10.1f Good To Soft 9/11
    DATA for: Has won at this trip or further
- Charmaine (hrs_36428035) | 5yo M | 121lb | OR 85 | draw 5 | jockey George Wood | trainer James Fanshawe (14d 0/7) | headgear t (1st time) | last run 54 days | form 444164 | MARKET 12.6% | 09:00 median 6.50 | Matchbook 8.00
    comment: The main risk is a 54-day absence after a sixth two starts back.
    DATA: model 9.8% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 2 Aug Chester Flat 12.3f Good 1/7; 10 Sep Epsom Downs Flat 12f Good To Soft 6/6; 14 Oct Kempton (AW) Flat 11f Standard / Slow 4/13 fig 90
    DATA for: Best recent form figure 90, 8 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; First-time headgear
- Black Chiffon (hrs_54933753) | 3yo F | 121lb | OR 87 | draw 1 | jockey Callum Hutchinson | trainer Andrew Balding (14d 3/30) | headgear - | last run 31 days | form 1-428 | MARKET 12.6% | 09:00 median 7.00 | Matchbook 7.60
    comment: The risk is an eighth last time out, though 31 days' rest helps.
    DATA: model 15.4% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 5 Aug Kempton Flat 8f Standard To Slow 4/13; 27 Aug Lingfield Flat 8f Standard 2/7; 6 Nov Newcastle (AW) Flat 10f Standard 8/14 fig 84
- Lady Dora Mae (hrs_53390225) | 3yo F | 127lb | OR 93 | draw 3 | jockey Jack Callan | trainer George Boughey (14d 2/21) | headgear - | last run 15 days | form 622960 | MARKET 8.5% | 09:00 median 10.00 | Matchbook 12.00
    comment: The risk is a recent drift, unplaced last time out and a ninth three starts back.
    DATA: model 11.8% | style Unknown | runs in data 12 | last 3: 31 Jul Goodwood Flat 9.9f Good To Firm 2/7; 21 Aug York Flat 10.3f Good To Soft 9/14; 3 Oct Newmarket Flat 10f Good To Firm 6/6
- Sibling Rivelry (hrs_50282155) | 4yo F | 114lb | OR 73 | draw 7 | jockey Luke Morris | trainer David Simcock (14d 2/13) | headgear - | last run 6 days | form 342212 | MARKET 7.0% | 09:00 median 11.00 | Matchbook 15.00
    comment: She has run over today's trip and going, which is a plus.
    DATA: model 10.1% | style Held up (led 4% of runs) | runs in data 8 | last 3: 20 Aug Newmarket Flat 12f Good To Firm 2/5; 3 Sep Lingfield Flat 12f Standard 1/6; 1 Dec Wolverhampton (AW) Flat 12f Standard 2/6 fig 73
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 10 lb less than average
    DATA against: Best recent form figure 73, 9 lb below field average; Official rating 73, 15 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Amada Mila (hrs_54149970) | 4yo F | 138lb | OR 102 | draw 2 | jockey Daniel Muscutt | trainer James Fanshawe (14d 0/7) | headgear t (1st time) | last run 227 days | form 206-02 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 38.00
    comment: Amada Mila was second last time out and also filled the runner-up spot five starts back, yet she is still winless in her last five and returns after 227 days off. Lightly raced and open to improvement, she carries 138 lb from stall two.
    DATA: model 27.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 102, 14 lb above field average; First-time headgear
    DATA against: Carries 14 lb more than average; Returns from a 227-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 2:07 Lingfield (AW) | race_id rac_32306796288 | ARC All Weather Bonus Handicap Stakes
Flat | Class 3 | 7f1y | going Standard | AW | 5 runners | rating band 0-90 | age 3yo+
DATA pace: Lone leader - The Watcher is the only habitual front-runner and may be allowed an easy lead.
- The Watcher (hrs_48447280) | 4yo G | 131lb | OR 86 | draw 5 | jockey Pierre-Louis Jamin | trainer K. R. Burke (14d 2/7) | headgear - | last run 14 days | form 1/19-3 | MARKET 46.1% | 09:00 median 1.91 | Matchbook 2.12
    comment: The one concern is a ninth two starts back, which keeps him from being fully trusted.
    DATA: model 20.1% | style Leader (led 57% of runs) | runs in data 1 | last 3: 23 Nov Wolverhampton (AW) Flat 7f Standard 3/10 fig 88
    DATA for: Best recent form figure 88, 13 lb above field average; Trainer 29% wins (2/7), last 14 days; Pace: may get an uncontested lead
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Aurora Majesty (hrs_50498224) | 4yo G | 137lb | OR 92 | draw 2 | jockey Luke Morris | trainer Archie Watson (14d 0/5) | headgear - | last run 73 days | form -07316 | MARKET 25.4% | 09:00 median 3.50 | Matchbook 3.80
    comment: Won two starts back and a third three starts back show Aurora Majesty can deliver, and the gelding has run over today's trip and on this going before.
    DATA: model 29.0% | style Unknown | runs in data 5 | last 3: 16 Aug Southwell Flat 7.1f Standard 3/13; 31 Aug Epsom Downs Flat 7f Good To Soft 1/8; 25 Sep Haydock Flat 7f Soft 6/11
    DATA for: Official rating 92, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Broadway Act (hrs_36499876) | 5yo G | 133lb | OR 88 | draw 1 | jockey Jonny Peate | trainer Oli Rix (14d 1/1) | headgear - | last run 245 days | form 2130/1 | MARKET 16.4% | 09:00 median 5.50 | Matchbook 5.90
    comment: Broadway Act arrives a last-time-out winner, with another success four starts back and a third three starts back, and he has run over today's trip before.
    DATA: model 40.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 6 Apr Kempton Flat 8f Standard To Slow 1/9
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 245-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Dapper Guest (hrs_41814759) | 4yo G | 132lb | OR 87 | draw 3 | jockey Jack Callan | trainer George Margarson (14d 0/3) | headgear v | last run 4 days | form 110046 | MARKET 9.9% | 09:00 median 8.50 | Matchbook 10.50
    comment: Sixth last time out and only a fourth the start before, Dapper Guest has not won since two victories five and six starts back, and he is back after just four days.
    DATA: model 8.4% | style Held up (led 4% of runs) | runs in data 14 | last 3: 13 Oct Leicester Flat 7f Good To Soft 14/17; 29 Oct Southwell (AW) Flat 7f Standard 4/14 fig 88; 3 Dec Chelmsford (AW) Flat 7f Standard 6/10 fig 81
    DATA for: Best recent form figure 88, 13 lb above field average; Has won at this trip or further
    DATA against: Course: hold-up horses have won 0.7× their fair share at 7f here
- One More (hrs_44570750) | 4yo G | 127lb | OR 82 | draw 6 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/2) | headgear - | last run 19 days | form 081500 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    comment: One More won four starts back and was fifth three runs ago, while 19 days since his last run suggests he's fit, and he has run over today's trip and going before.
    DATA: model 2.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 6 Apr Wolverhampton Flat 7.2f Standard 5/6; 12 Oct Kempton Flat 8f Standard To Slow 14/14; 18 Nov Kempton (AW) Flat 7f Standard / Slow 12/12 fig 48
    DATA for: Has won at this trip or further; Carries 5 lb less than average
    DATA against: Best recent form figure 48, 27 lb below field average; Recent figures 34 lb below its current mark (looks high in the weights); Official rating 82, 5 lb below field average

## 2:37 Lingfield (AW) | race_id rac_32306798225 | Make The Move To Midnite Handicap Stakes
Flat | Class 6 | 6f1y | going Standard | AW | 12 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - My Mate Mackley is the only habitual front-runner and may be allowed an easy lead.
- My Mate Mackley (hrs_58843904) | 3yo G | 134lb | OR 54 | draw 11 | jockey Charles Bishop | trainer Adam Kirby (14d 2/16) | headgear p | last run 4 days | form 411660 | MARKET 17.2% | 09:00 median 4.00 | Matchbook 6.00 | CHECK (skip line 3.80)
    comment: Two wins in his last six look decent, but My Mate Mackley has since tailed off, with an unplaced run last time and a sixth two starts back, and he returns just four days later.
    DATA: model 10.2% | style Leader (led 23% of runs) | runs in data 18 | last 3: 27 Oct Catterick Flat 6f Soft 6/10 fig 53; 20 Nov Wolverhampton (AW) Flat 6f Standard 6/13 fig 53; 3 Dec Southwell (AW) Flat 6f Standard 10/13 fig 43
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -3.3% vs that field (faded); Poor recent finishing positions
- Twilight Madness (hrs_22440453) | 8yo H | 133lb | OR 53 | draw 12 | jockey Alistair Rawlinson | trainer Simon Hodgson (14d 1/4) | headgear p | last run 17 days | form 806677 | MARKET 17.0% | 09:00 median 4.50 | Matchbook 5.50
    comment: Twilight Madness has finished seventh in each of his last two, and he is winless in his last six, so the form is steady but modest.
    DATA: model 8.1% | style Prominent (led 4% of runs) | runs in data 13 | last 3: 18 Aug Lingfield Flat 6f Standard 6/8; 22 Oct Southwell (AW) Flat 5f Standard 7/11 fig 52; 20 Nov Wolverhampton (AW) Flat 6f Standard 7/13 fig 52
    DATA against: Poor recent finishing positions
- Walking On Clouds (hrs_25156523) | 7yo G | 135lb | OR 55 | draw 2 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/2) | headgear p | last run 56 days | form 171769 | MARKET 9.6% | 09:00 median 8.00 | Matchbook 10.00
    DATA: model 5.0% | style Midfield (led 29% of runs) | runs in data 11 | last 3: 18 Aug Lingfield Flat 6f Standard 7/8; 12 Sep Lingfield Flat 6f Standard 6/10; 12 Oct Kempton Flat 6f Standard To Slow 9/10
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Solid Bond (hrs_40786172) | 4yo F | 133lb | OR 53 | draw 4 | jockey Harry Davies | trainer Tony Carroll (14d 3/38) | headgear - | last run 11 days | form 207748 | MARKET 9.5% | 09:00 median 8.50 | Matchbook 9.60
    comment: Solid Bond is winless in her last six, with an eighth last time out and a fourth two starts back, though she's fresh enough after 11 days and has run over today's trip and going.
    DATA: model 9.1% | style Held up (led 3% of runs) | runs in data 10 | last 3: 7 Nov Southwell (AW) Flat 7f Standard 7/12 fig 52; 20 Nov Wolverhampton (AW) Flat 6f Standard 4/13 fig 53; 26 Nov Chelmsford (AW) Flat 6f Standard 8/11 fig 43
- Stock Market (hrs_52897138) | 3yo G | 135lb | OR 55 | draw 7 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 3/38) | headgear b | last run 5 days | form 330254 | MARKET 9.0% | 09:00 median 9.00 | Matchbook 10.00
    comment: The one risk is that he's yet to win in his last six starts.
    DATA: model 20.0% | style Held up (led 5% of runs) | runs in data 12 | last 3: 6 Oct Brighton Flat 6f Good To Firm 2/9; 15 Oct Brighton Flat 6f Good 5/9 fig 49; 2 Dec Newcastle (AW) Flat 6f Standard 4/14 fig 51
- Lahina Bay (hrs_29761354) | 6yo M | 130lb | OR 50 | draw 6 | jockey Taylor Fisher | trainer Rachel Cook & John Bridger (14d 1/2) | headgear - | last run 13 days | form 228070 | MARKET 8.9% | 09:00 median 9.00 | Matchbook 10.00
    comment: Drawn six, she runs off an official 50.
    DATA: model 4.2% | style Prominent (led 23% of runs) | runs in data 13 | last 3: 8 Oct Bath Flat 5f Good 13/14; 29 Oct Bath Flat 5f Soft 7/15 fig 52; 24 Nov Lingfield (AW) Flat 7f Standard 10/11 fig 44
    DATA against: Poor recent finishing positions
- Roman Spring (hrs_31069234) | 6yo G | 134lb | OR 54 | draw 5 | jockey Kieran O'Neill | trainer Rachel Cook & John Bridger (14d 1/2) | headgear t | last run 18 days | form 116157 | MARKET 7.4% | 09:00 median 11.00 | Matchbook 12.50
    comment: Roman Spring has won three of his last six, but he's been beaten in his last two, finishing a fifth two starts back and a seventh last time out, 18 days ago.
    DATA: model 9.8% | style Prominent (led 23% of runs) | runs in data 16 | last 3: 15 Oct Brighton Flat 6f Good 1/9 fig 58; 29 Oct Bath Flat 5.5f Soft 5/16 fig 57; 19 Nov Lingfield (AW) Flat 5f Standard 7/7 fig 35
    DATA for: Best recent form figure 58, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Last-run finishing speed -2.5% vs that field (faded)
- Sir Rodneyredblood (hrs_18809490) | 9yo G | 132lb | OR 52 | draw 3 | jockey Marco Ghiani | trainer J. R. Jenkins (14d 2/7) | headgear p | last run 11 days | form 382099 | MARKET 6.9% | 09:00 median 11.00 | Matchbook 14.00
    comment: Sir Rodneyredblood is yet to win in his last six starts and has finished ninth in each of his last two, though a second four starts back shows he can contest these, and he has run over today's trip and going.
    DATA: model 5.7% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 14 Jul Leicester Flat 6f Good To Firm 10/11; 20 Nov Wolverhampton (AW) Flat 6f Standard 9/13 fig 46; 26 Nov Chelmsford (AW) Flat 6f Standard 9/11 fig 42
    DATA for: Trainer 29% wins (2/7), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 46, 4 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Aged 9, older than most of this field
- Aleppo Pepper (hrs_41189666) | 4yo F | 133lb | OR 53 | draw 10 | jockey Luke Morris | trainer John Ryan (14d 0/3) | headgear t | last run 32 days | form -35948 | MARKET 5.5% | 09:00 median 12.00 | Matchbook 20.00
    comment: The risk is her eighth last time out, and she carries 133 lb from stall 10.
    DATA: model 7.4% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 5 Oct Yarmouth Flat 6f Good To Firm 9/9; 20 Oct Newcastle (AW) Flat 5f Standard 4/10 fig 53; 5 Nov Southwell (AW) Flat 5f Standard 8/13 fig 49
- Nordic Glory (hrs_24386250) | 7yo G | 133lb | OR 53 | draw 1 | jockey Ryan Kavanagh(3) | trainer Michael Attwater (14d 0/5) | headgear - | last run 17 days | form 145500 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 19.00
    comment: Nordic Glory is hard to fancy, having finished unplaced in his last two starts and managed only a fifth three starts back since winning six runs ago. He has run over today's trip and going, and returns after 17 days, but carrying 133 lb from stall one he looks up against it.
    DATA: model 4.8% | style Held up (led 3% of runs) | runs in data 12 | last 3: 28 Sep Brighton Flat 6f Good To Firm 5/8; 8 Oct Bath Flat 5f Good 10/14; 20 Nov Wolverhampton (AW) Flat 6f Standard 10/13 fig 40
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 40, 10 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -2.8% vs that field (faded)
- Faithful Dream (hrs_52451735) | 3yo C | 135lb | OR 55 | draw 9 | jockey Rob Hornby | trainer Joe Ponting (14d 0/0) | headgear p | last run 225 days | form 253539 | MARKET 2.8% | 09:00 median 21.00 | Matchbook 48.00
    comment: Faithful Dream is yet to win in his last six, though a second six starts back and thirds two and four starts back show he's usually in the mix; a ninth last time and 225 days off are concerns, though he has run over today's trip and going.
    DATA: model 10.2% | style Midfield (led 29% of runs) | runs in data 9 | last 3: 7 Apr Southwell Flat 6.1f Standard 5/12; 18 Apr Nottingham Flat 5f Good 3/17; 26 Apr Nottingham Flat 6.1f Good 9/15
    DATA against: Returns from a 225-day break
- Wild Act (hrs_54494363) | 3yo G | 135lb | OR 55 | draw 8 | jockey John Egan | trainer Dean Ivory (14d 0/2) | headgear - | last run 7 days | form -80800 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 140.00
    comment: Winless in his last five, Wild Act has finished unplaced last time out and two starts back, with an eighth five starts back among the other efforts, so he is hard to fancy.
    DATA: model 5.5% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 26 Oct Kempton (AW) Flat 6f Standard / Slow 8/12 fig 42; 5 Nov Southwell (AW) Flat 5f Standard 12/13 fig 31; 30 Nov Kempton (AW) Flat 7f Standard / Slow 13/13 fig 16
    DATA against: Best recent form figure 42, 8 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 3:07 Lingfield (AW) | race_id rac_32306800162 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 5 | 5f6y | going Standard | AW | 5 runners | rating band 0-75 | age 3yo+
DATA pace: Even - Two likely leaders (Mick's Spirit, Recon Mission). A fair, even gallop is most likely.
- Beaumadier (hrs_29748383) | 6yo G | 138lb | OR 73 | draw 5 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 2/21) | headgear - | last run 3 days | form 581041 | MARKET 37.8% | 09:00 median 2.38 | Matchbook 2.54
    comment: Beaumadier arrives in cracking nick, a winner last time out and again four starts back, with two wins in his last six, and he has run over today's trip and going before. The main risk is a quick turnaround, just three days after that win, while carrying 138 lb.
    DATA: model 28.8% | style Midfield (led 29% of runs) | runs in data 18 | last 3: 17 Nov Southwell (AW) Flat 5f Standard 11/13 fig 61; 24 Nov Wolverhampton (AW) Flat 5f Standard 4/9 fig 78; 4 Dec Newcastle (AW) Flat 5f Standard 1/10 fig 75
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Carries 9 lb more than average
- Brave Nation (hrs_29889916) | 6yo G | 134lb | OR 74 | draw 3 | jockey Alistair Rawlinson | trainer Michael Attwater (14d 0/5) | headgear - | last run 30 days | form 431657 | MARKET 27.9% | 09:00 median 3.25 | Matchbook 3.45
    comment: Brave Nation has a win four starts back and a third five starts back, and though he's been well held in his last three, a 30-day break should help.
    DATA: model 17.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 28 Aug Goodwood Flat 5f Good To Firm 6/9; 29 Sep Bath Flat 5f Good To Firm 5/12; 7 Nov Southwell (AW) Flat 5f Standard 7/14 fig 71
    DATA for: Official rating 74, 6 lb above field average; Has won at this trip or further
- Diomed Spirit (hrs_30123499) | 6yo G | 135lb | OR 75 | draw 6 | jockey Charles Bishop | trainer Chris Gordon (14d 2/16) | headgear - | last run 62 days | form 621214 | MARKET 20.3% | 09:00 median 4.00 | Matchbook 5.20
    comment: Diomed Spirit arrives with a strong recent record, a winner two and four starts back and a fourth last time out, and he has run over today's trip and going before. The one concern is a 62-day absence, so fitness is the question.
    DATA: model 40.3% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 23 Aug Brighton Flat 6f Good To Firm 2/16; 1 Sep Brighton Flat 5.3f Good 1/6; 6 Oct Brighton Flat 5.3f Good To Firm 4/9
    DATA for: Official rating 75, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Mick's Spirit (hrs_22034474) | 8yo G | 124lb | OR 64 | draw 2 | jockey George Wood | trainer Conrad Allen (14d 0/3) | headgear tb | last run 102 days | form 146466 | MARKET 9.1% | 09:00 median 9.50 | Matchbook 11.00
    comment: The risk is a 102-day layoff after three straight finishes outside the top three, including two sixths.
    DATA: model 5.7% | style Leader (led 63% of runs) | runs in data 10 | last 3: 9 Jun Brighton Flat 5.3f Good 4/8; 6 Jul Lingfield Flat 5f Standard 6/9; 27 Aug Lingfield Flat 5f Standard 6/6
    DATA for: Has won at this trip or further; Carries 5 lb less than average
    DATA against: Returns from a 102-day break
- Recon Mission (hrs_13850760) | 10yo G | 116lb | OR 56 | draw 1 | jockey Luke Morris | trainer Tony Carroll (14d 3/38) | headgear - | last run 60 days | form 533160 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 21.00
    comment: Unplaced last time out and a sixth two starts back, Recon Mission has tailed off since winning three starts back, and a 60-day break raises fitness questions.
    DATA: model 7.6% | style Leader (led 38% of runs) | runs in data 8 | last 3: 2 Sep Bath Flat 5f Good 1/8; 13 Sep Bath Flat 5f Good To Soft 6/13; 8 Oct Bath Flat 5f Good 14/14
    DATA for: Has won at this trip or further; Carries 13 lb less than average
    DATA against: Official rating 56, 12 lb below field average; Last-run finishing speed -3.2% vs that field (faded); Aged 10, older than most of this field
