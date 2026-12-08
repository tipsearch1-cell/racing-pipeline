# Card review packet: Wolverhampton (AW), 2026-12-08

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


## 4:30 Wolverhampton (AW) | race_id rac_32307296034 | Midnite Built Different Handicap Stakes (Div I)
Flat | Class 6 | 6f20y | going Standard | AW | 10 runners | rating band 0-60 | age 3yo+
DATA pace: Even - Two likely leaders (A Lott of Kane, Act of Violence). A fair, even gallop is most likely.
- A Lott of Kane (hrs_56406784) | 3yo G | 135lb | OR 60 | draw 2 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/4) | headgear - | last run 50 days | form 511412 | MARKET 25.6% | 09:00 median 3.25 | Matchbook 3.70 | CHECK (skip line 3.09)
    comment: A Lott of Kane arrives in cracking recent form, second last time out and a winner two starts back, with three wins in his last six, and he has run over today's trip and going.
    DATA: model 29.1% | style Leader (led 54% of runs) | runs in data 11 | last 3: 10 Sep Lingfield Flat 5f Standard 4/8; 5 Oct Wolverhampton Flat 6.1f Standard 1/11; 19 Oct Wolverhampton (AW) Flat 6f Standard 2/13 fig 59
    DATA for: Best recent form figure 59, 7 lb above field average; Official rating 60, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- The Caribbean (hrs_35025592) | 5yo G | 134lb | OR 59 | draw 3 | jockey Robert Havlin | trainer Thomas Faulkner (14d 0/5) | headgear tb | last run 7 days | form 784725 | MARKET 23.4% | 09:00 median 3.50 | Matchbook 4.10
    comment: He is yet to win in his last six, but he is the pick from draw 3.
    DATA: model 19.3% | style Held up (led 3% of runs) | runs in data 8 | last 3: 27 Oct Wolverhampton (AW) Flat 7f Standard 7/11 fig 55; 19 Nov Lingfield (AW) Flat 7f Standard 2/13 fig 59; 1 Dec Wolverhampton (AW) Flat 7f Standard 5/9 fig 55
    DATA for: Best recent form figure 59, 7 lb above field average; Official rating 59, 6 lb above field average
    DATA against: Carries 6 lb more than average; Course: hold-up horses have won 0.7× their fair share at 6f here
- Cosmic Clarets (hrs_49144067) | 3yo G | 134lb | OR 59 | draw 6 | jockey Kieran O'Neill | trainer Scott Dixon (14d 3/23) | headgear v | last run 5 days | form 662573 | MARKET 18.7% | 09:00 median 4.50 | Matchbook 5.00
    comment: The risk is that he's yet to win in his last six starts, and 134 lb is a stiff burden.
    DATA: model 10.2% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 13 Oct Wolverhampton Flat 7.2f Standard 5/6; 26 Oct Southwell (AW) Flat 6f Standard 7/8 fig 23; 3 Dec Southwell (AW) Flat 6f Standard 3/13 fig 60
    DATA for: Best recent form figure 60, 8 lb above field average; Official rating 59, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Act of Violence (hrs_36454222) | 5yo G | 133lb | OR 58 | draw 10 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 3/42) | headgear tp (1st time) | last run 14 days | form 324609 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 12.00
    comment: The risk is a slide to a ninth last time out, though he's back quickly after 14 days.
    DATA: model 14.2% | style Leader (led 29% of runs) | runs in data 9 | last 3: 1 Oct Nottingham Flat 6.1f Good 6/15; 29 Oct Bath Flat 5f Soft 13/15 fig 52; 24 Nov Wolverhampton (AW) Flat 6f Standard 9/13 fig 49
    DATA for: Official rating 58, 6 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 5 lb more than average
- Sweet Desire (hrs_55484576) | 4yo F | 129lb | OR 54 | draw 1 | jockey Charles Bishop | trainer Steph Hollinshead (14d 0/3) | headgear - | last run 18 days | form 486002 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 12.00
    comment: Sweet Desire bounced back with a second last time out after 18 days off, but she is winless in her last six and was unplaced in the two runs before that, so she is hard to fancy.
    DATA: model 6.7% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 8 Oct Bath Flat 5f Good 12/14; 27 Oct Catterick Flat 6f Soft 10/10 fig 11; 20 Nov Wolverhampton (AW) Flat 6f Standard 2/13 fig 57
    DATA for: Best recent form figure 57, 5 lb above field average
- Candy Warhol (hrs_25745853) | 7yo G | 124lb | OR 49 | draw 4 | jockey Christian Howarth(3) | trainer Scott Dixon (14d 3/23) | headgear tp | last run 12 days | form 526007 | MARKET 5.9% | 09:00 median 15.00 | Matchbook 16.50
    comment: Candy Warhol is without a win in his last six, with a seventh last time out after a second five starts back, though he returns quickly after 12 days and has run over today's trip and going.
    DATA: model 2.6% | style Midfield (led 4% of runs) | runs in data 19 | last 3: 19 Oct Wolverhampton (AW) Flat 6f Standard 12/13 fig 39; 2 Nov Chelmsford (AW) Flat 7f Standard 10/13 fig 30; 26 Nov Chelmsford (AW) Flat 6f Standard 7/11 fig 40
    DATA against: Best recent form figure 40, 12 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions
- So Grateful (hrs_22082333) | 8yo G | 122lb | OR 47 | draw 5 | jockey Finlay Bassett(7) | trainer Michael & David Easterby (14d 2/11) | headgear - | last run 69 days | form 222847 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 25.00
    comment: Winless in his last six, So Grateful signed off with a seventh last time out, though he was second three times in that spell, and he has run over today's trip and going.
    DATA: model 6.1% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 24 Aug Musselburgh Flat 5f Good 8/10; 12 Sep Musselburgh Flat 5f Good 4/11; 30 Sep Catterick Flat 5f Good 7/7
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 47, 6 lb below field average; Aged 8, older than most of this field
- Porfin (hrs_21672875) | 8yo G | 121lb | OR 45 | draw 9 | jockey Connor Planas | trainer Phil McEntee (14d 0/5) | headgear p | last run 12 days | form 454557 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 50.00
    comment: He has run over today's trip and going and is back after just 12 days, but that is about all he has going for him.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 28 Jun Wolverhampton Flat 6.1f Standard 5/12; 13 Aug Lingfield Flat 6f Standard 5/8; 26 Nov Chelmsford (AW) Flat 6f Standard 7/12 fig 41
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 41, 11 lb below field average; Official rating 45, 8 lb below field average; Aged 8, older than most of this field
- Red Walls (hrs_21986076) | 8yo G | 121lb | OR 42 | draw 7 | jockey Ben Ffrench Davis(5) | trainer Lisa Williamson (14d 0/0) | headgear - | last run 71 days | form 8-3806 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 80.00
    comment: Red Walls is hard to fancy, yet to win in his last five and beaten into sixth last time, 71 days ago, with a third four starts back his only brighter note.
    DATA: model 2.1% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 7 Jul Wolverhampton Flat 6.1f Standard 8/10; 10 Aug Ayr Flat 6f Good To Soft 12/13; 28 Sep Wolverhampton Flat 7.2f Standard 6/11
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 42, 10 lb below field average; Poor recent finishing positions; Aged 8, older than most of this field
- Double Eagle (hrs_55091883) | 3yo G | 127lb | OR 52 | draw 8 | jockey John Egan | trainer Michael Wigham (14d 0/5) | headgear t | last run 12 days | form -99688 | MARKET 1.8% | 09:00 median 51.00 | Matchbook 65.00
    comment: The big risk is a form line of eighth, eighth, sixth, ninth and ninth, leaving him yet to win.
    DATA: model 4.1% | style Held up (led 4% of runs) | runs in data 5 | last 3: 17 Oct Southwell (AW) Flat 7f Standard 6/9 fig 50; 5 Nov Southwell (AW) Flat 6f Standard 8/9 fig 42; 26 Nov Chelmsford (AW) Flat 6f Standard 8/8 fig 32
    DATA against: Poor recent finishing positions; Course: hold-up horses have won 0.7× their fair share at 6f here

## 5:00 Wolverhampton (AW) | race_id rac_32306918319 | Midnite Built Different Handicap Stakes (Div II)
Flat | Class 6 | 6f20y | going Standard | AW | 10 runners | rating band 0-60 | age 3yo+
DATA pace: Even - Two likely leaders (Midnight Call, Punchbowl Flyer). A fair, even gallop is most likely.
- Midnight Call (hrs_36527981) | 5yo M | 135lb | OR 60 | draw 8 | jockey Charles Bishop | trainer Tony Carroll (14d 3/42) | headgear - | last run 17 days | form 102759 | MARKET 18.4% | 09:00 median 4.50 | Matchbook 5.20 | CHECK (skip line 4.27)
    comment: Fit after 17 days off, Midnight Call has run over today's trip and on this going, and a second four starts back shows she can get involved, though a ninth last time out is the blot.
    DATA: model 17.8% | style Leader (led 54% of runs) | runs in data 14 | last 3: 21 Sep Wolverhampton Flat 6.1f Standard 7/10; 8 Oct Bath Flat 5f Good 5/14; 21 Nov Lingfield (AW) Flat 6f Standard 9/10 fig 53
    DATA for: Official rating 60, 9 lb above field average; Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 8 lb more than average
- Alafdhal (hrs_24102288) | 8yo G | 122lb | OR 47 | draw 10 | jockey Callum Shepherd | trainer Phil McEntee (14d 0/5) | headgear v | last run 8 days | form 765673 | MARKET 16.3% | 09:00 median 5.00 | Matchbook 6.00
    comment: Alafdhal returned to form with a third last time out, just eight days ago, after a run of sixth and seventh finishes, and he has run over today's trip and going.
    DATA: model 14.6% | style Held up (led 5% of runs) | runs in data 9 | last 3: 5 Aug Yarmouth Flat 6f Good To Firm 6/7; 17 Aug Wolverhampton Flat 5.1f Standard 7/9; 30 Nov Wolverhampton (AW) Flat 5f Standard 3/10 fig 47
    DATA for: Carries 5 lb less than average
    DATA against: Course: hold-up horses have won 0.7× their fair share at 6f here
- Punchbowl Flyer (hrs_19138861) | 9yo G | 132lb | OR 57 | draw 1 | jockey Alexandra Egan(5) | trainer John O'Shea (14d 1/4) | headgear b | last run 15 days | form 674500 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 5.80
    comment: Punchbowl Flyer is winless in his last six, unplaced twice most recently after a fifth three starts back, though he's fresh enough off 15 days and has run over today's trip and going.
    DATA: model 8.5% | style Leader (led 29% of runs) | runs in data 18 | last 3: 28 Sep Hamilton Flat 6f Soft 5/6; 29 Oct Bath Flat 5.5f Soft 11/12 fig 33; 23 Nov Wolverhampton (AW) Flat 7f Standard 11/11 fig 37
    DATA for: Official rating 57, 6 lb above field average; Has won at this trip or further
    DATA against: Best recent form figure 37, 12 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights); Aged 9, older than most of this field
- Luna Beaux (hrs_51273173) | 3yo F | 127lb | OR 52 | draw 5 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/6) | headgear - | last run 35 days | form 944546 | MARKET 13.5% | 09:00 median 5.50 | Matchbook 8.00
    comment: The risk is she's yet to win, and a sixth last time out after 35 days off needs bettering.
    DATA: model 8.8% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 27 Jun Chepstow Flat 6.1f Good To Firm 5/6; 8 Jul Chepstow Flat 7.1f Good To Firm 4/6; 3 Nov Wolverhampton (AW) Flat 7f Standard 6/10 fig 45
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 45, 4 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Mr Tony (hrs_50433537) | 3yo G | 134lb | OR 59 | draw 4 | jockey Molly Gunn(5) | trainer Tony Carroll (14d 3/42) | headgear - | last run 15 days | form -14707 | MARKET 9.1% | 09:00 median 9.50 | Matchbook 10.50
    comment: Mr Tony has run over today's trip and on this going, and he returns just 15 days after a seventh last time out, with a win five starts back still the high point.
    DATA: model 18.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 14 Oct Nottingham Flat 8.5f Good To Soft 7/10 fig 55; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 10/11 fig 33; 23 Nov Wolverhampton (AW) Flat 7f Standard 7/11 fig 53
    DATA for: Best recent form figure 55, 6 lb above field average; Official rating 59, 8 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 7 lb more than average
- Mister Moet (hrs_52117359) | 3yo G | 122lb | OR 47 | draw 2 | jockey Kieran O'Neill | trainer Scott Dixon (14d 3/23) | headgear b | last run 14 days | form 900477 | MARKET 7.9% | 09:00 median 11.00 | Matchbook 12.00
    comment: Mister Moet is hard to fancy, having finished seventh last time out, and another seventh two starts back, and he is winless in his last six.
    DATA: model 6.5% | style Prominent (led 3% of runs) | runs in data 20 | last 3: 26 Oct Southwell (AW) Flat 5f Standard 4/10 fig 51; 3 Nov Wolverhampton (AW) Flat 5f Standard 7/9 fig 39; 24 Nov Wolverhampton (AW) Flat 6f Standard 7/13 fig 41
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Carries 5 lb less than average
- Savannah Smiles (hrs_30967839) | 6yo M | 133lb | OR 58 | draw 6 | jockey Joe Leavy | trainer Grace Harris (14d 0/8) | headgear p | last run 40 days | form 954604 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 13.50
    DATA: model 12.2% | style Held up (led 5% of runs) | runs in data 13 | last 3: 8 Oct Bath Flat 5f Good 6/14; 19 Oct Wolverhampton (AW) Flat 6f Standard 10/13 fig 50; 29 Oct Bath Flat 5f Soft 4/15 fig 62
    DATA for: Best recent form figure 62, 13 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 58, 7 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 6 lb more than average; Course: hold-up horses have won 0.7× their fair share at 6f here
- Nad Alshiba Snow (hrs_412694835) | 4yo F | 121lb | OR 43 | draw 3 | jockey Jack Dace(5) | trainer Mike Murphy (14d 0/6) | headgear t | last run 62 days | form 055459 | MARKET 5.4% | 09:00 median 16.00 | Matchbook 18.50
    comment: Winless in her last six, Nad Alshiba Snow was beaten into ninth last time and returns after 62 days, so she is hard to fancy.
    DATA: model 5.3% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 26 Aug Wolverhampton Flat 5.1f Standard 4/6; 24 Sep Pontefract Flat 5f Good 5/8; 7 Oct Nottingham Flat 6.1f Good To Soft 9/14
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 43, 8 lb below field average
- In Denial (hrs_59246880) | 3yo F | 125lb | OR 50 | draw 7 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 2/22) | headgear - | last run 42 days | form 463057 | MARKET 4.6% | 09:00 median 19.00 | Matchbook 21.00
    comment: In Denial has been beaten in each of her last six starts, with a seventh last time out and a third four starts back her best finish, though she has run over today's trip and going before.
    DATA: model 5.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 26 May Lingfield Flat 6f Good 10/13; 29 Jun Ffos Las Flat 6f Good 5/6; 27 Oct Wolverhampton (AW) Flat 5f Standard 7/9 fig 45
    DATA against: Best recent form figure 45, 4 lb below field average
- Independent Angel (hrs_53269286) | 3yo F | 121lb | OR 41 | draw 9 | jockey Ben Ffrench Davis(5) | trainer Lisa Williamson (14d 0/0) | headgear h | last run 70 days | form 047098 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 90.00
    comment: Independent Angel is winless in her last six, beaten into eighth last time and ninth the start before, and she returns after 70 days off, so she is hard to fancy.
    DATA: model 2.3% | style Held up (led 5% of runs) | runs in data 7 | last 3: 21 Aug Ffos Las Flat 7.4f Good 10/12; 22 Sep Southwell Flat 6.1f Standard 9/12; 29 Sep Wolverhampton Flat 7.2f Standard 8/10
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 41, 10 lb below field average; Poor recent finishing positions; Course: hold-up horses have won 0.7× their fair share at 6f here

## 5:30 Wolverhampton (AW) | race_id rac_32306920256 | AW Trials Day - Lingfield 2nd Jan 2027 EBF Fillies' Restricted Novice Stakes (For Horses In Bands C And D) (GBB Race)
Flat | Class 5 | 6f20y | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Clarice Starling (hrs_63811419) | 2yo F | 125lb | OR - | draw 4 | jockey George Wood | trainer Richard Spencer (14d 1/2) | headgear - | last run 19 days | form 62 | MARKET 38.0% | 09:00 median 2.25 | Matchbook 2.42
    DATA: model 18.4% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 13 Oct Leicester Flat 6f Good To Soft 6/11; 19 Nov Lingfield (AW) Flat 7f Standard 2/9 fig 59
    DATA for: Best recent form figure 59, 17 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- On The Queue Tee (hrs_64621501) | 2yo F | 128lb | OR 69 | draw 2 | jockey Robert Havlin | trainer J. S. Moore (14d 0/11) | headgear - | last run 7 days | form 052225 | MARKET 33.2% | 09:00 median 2.62 | Matchbook 2.72
    DATA: model 39.0% | style Midfield (led 29% of runs) | runs in data 8 | last 3: 5 Oct Wolverhampton Flat 6.1f Standard 2/8; 13 Oct Leicester Flat 6f Good To Soft 2/11; 1 Dec Wolverhampton (AW) Flat 7f Standard 5/8 fig 53
    DATA for: Best recent form figure 53, 11 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days
- Fear The Dark (hrs_17393334700) | 2yo F | 128lb | OR - | draw 6 | jockey Andrew Mullen | trainer Ben Haslam (14d 0/9) | headgear - | last run 48 days | form 55 | MARKET 6.4% | 09:00 median 11.00 | Matchbook 17.50
    DATA: model 11.6% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 12 Oct Kempton Flat 8f Standard To Slow 5/10; 21 Oct Newmarket Flat 7f Good To Soft 5/8 fig 44
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Aintnostoppinusnow (hrs_63811384) | 2yo F | 128lb | OR - | draw 5 | jockey Laura Pearson | trainer David Loughnane (14d 4/14) | headgear - | last run - days | form - | MARKET 5.6% | 09:00 median 15.00 | Matchbook 18.50
    DATA: model 8.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 29% wins (4/14), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Gizzakiss (hrs_17396634752) | 2yo F | 125lb | OR - | draw 8 | jockey Shay Farmer(5) | trainer John Butler (14d 3/16) | headgear - | last run - days | form - | MARKET 5.3% | 09:00 median 15.00 | Matchbook 20.00
    DATA: model 7.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Clueisinthetitle (hrs_62169751) | 2yo F | 128lb | OR - | draw 1 | jockey Joe Leavy | trainer Richard Hannon (14d 3/21) | headgear - | last run 169 days | form 93 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 20.00
    DATA: model 4.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 6 Jun Chepstow Flat 5.1f Soft 9/9; 22 Jun Brighton Flat 5.3f Good To Firm 3/5
    DATA against: Last-run finishing speed -2.4% vs that field (faded); Returns from a 169-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Obsidian Bay (hrs_17395556290) | 2yo F | 125lb | OR - | draw 3 | jockey Lewis Edmunds | trainer Jennie Candlish (14d 9/20) | headgear - | last run 17 days | form 5 | MARKET 3.6% | 09:00 median 26.00 | Matchbook 29.00
    DATA: model 8.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Newcastle (AW) Flat 6f Standard 5/6 fig 23
    DATA for: Trainer 45% wins (9/20), last 14 days
    DATA against: Best recent form figure 23, 19 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Faster Love (hrs_17392146723) | 2yo F | 128lb | OR - | draw 7 | jockey Jack Dace(5) | trainer Gay Kelleway (14d 0/5) | headgear - | last run 17 days | form 70 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 44.00
    DATA: model 2.8% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 8 Oct Bath Flat 5f Good 7/7; 21 Nov Lingfield (AW) Flat 5f Standard 10/10 fig 30
    DATA against: Best recent form figure 30, 12 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on

## 6:00 Wolverhampton (AW) | race_id rac_32306922193 | Make The Move To Midnite Nursery Handicap Stakes
Flat | Class 4 | 5f21y | going Standard | AW | 6 runners | rating band 0-85 | age 2yo
DATA pace: Lone leader - Jaijai is the only habitual front-runner and may be allowed an easy lead.
- Cornichon (hrs_17392412688) | 2yo C | 126lb | OR 76 | draw 2 | jockey Kaiya Fraser | trainer Roger Varian (14d 3/8) | headgear - | last run 17 days | form 421 | MARKET 39.1% | 09:00 median 2.25 | Matchbook 2.48
    DATA: model 30.6% | style Held up (led 4% of runs) | runs in data 3 | last 3: 18 Sep Newbury Flat 6f Good 4/15; 11 Oct Goodwood Flat 6f Good To Soft 2/8; 21 Nov Newcastle (AW) Flat 5f Standard 1/6 fig 70
    DATA for: Trainer 38% wins (3/8), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 70, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 76, 6 lb below field average
- Divine Whisper (hrs_64847062) | 2yo F | 137lb | OR 87 | draw 6 | jockey Jack Callan | trainer George Boughey (14d 2/22) | headgear - | last run 20 days | form 21392 | MARKET 17.1% | 09:00 median 5.00 | Matchbook 5.90
    comment: Divine Whisper arrives fresh from a second last time out, 20 days ago, and has a winner four starts back in her recent form, plus she has run over today's trip. The main risk is a ninth two starts back, while 137 lb from draw 6 is a stiff ask.
    DATA: model 23.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 29 Jul Goodwood Flat 5f Good To Firm 3/9; 10 Oct York Flat 6f Soft 9/10; 18 Nov Kempton (AW) Flat 6f Standard / Slow 2/5 fig 84
    DATA for: Best recent form figure 84, 6 lb above field average; Official rating 87, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Jaijai (hrs_62169079) | 2yo G | 130lb | OR 80 | draw 3 | jockey Joe Leavy | trainer Richard Hannon (14d 3/21) | headgear - | last run 75 days | form 212048 | MARKET 16.2% | 09:00 median 5.50 | Matchbook 5.90
    comment: The risk is a 75-day absence and an eighth last time out, so he may need to bounce back.
    DATA: model 7.9% | style Leader (led 57% of runs) | runs in data 7 | last 3: 31 Jul Goodwood Flat 6f Good To Firm 16/18; 7 Aug Haydock Flat 5f Good 4/5; 24 Sep Newmarket Flat 5f Good 8/11
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
- Bill The Bull (hrs_63034020) | 2yo C | 132lb | OR 82 | draw 1 | jockey Robert Havlin | trainer Adam Kirby (14d 2/15) | headgear t | last run 31 days | form 096148 | MARKET 10.6% | 09:00 median 8.50 | Matchbook 9.00
    comment: Bill The Bull has shown he can win, a victor three starts back, and a fourth two starts back suggests that form wasn't a fluke, while he has run over today's trip and going before.
    DATA: model 10.2% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 1 Oct Newcastle Flat 5f Standard 1/6; 24 Oct Southwell (AW) Flat 5f Standard 4/4 fig 74; 7 Nov Doncaster Flat 6f Good To Soft 8/8 fig 49
    DATA for: Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights)
- Undercover Affair (hrs_64073086) | 2yo G | 132lb | OR 82 | draw 4 | jockey Tom Eaves | trainer David Evans (14d 0/13) | headgear - | last run 21 days | form 857012 | MARKET 9.6% | 09:00 median 9.00 | Matchbook 10.50
    comment: Undercover Affair arrives in cracking nick, second last time out and a winner two starts back, with 21 days since that run and experience of today's trip and going.
    DATA: model 13.2% | style Held up (led 5% of runs) | runs in data 15 | last 3: 1 Oct Nottingham Flat 6.1f Good 10/10; 24 Oct Southwell (AW) Flat 5f Standard 1/4 fig 75; 17 Nov Southwell (AW) Flat 5f Standard 2/5 fig 82
    DATA for: Best recent form figure 82, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 13 runs, last 14 days
- Anchiano (hrs_64556184) | 2yo G | 132lb | OR 82 | draw 5 | jockey George Wood | trainer Jennie Candlish (14d 9/20) | headgear ht | last run 94 days | form 5137 | MARKET 7.4% | 09:00 median 12.00 | Matchbook 13.50
    comment: On the plus side, he was a winner three starts back, has run over today's trip, and his trainer is in cracking form.
    DATA: model 14.4% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 15 Jul Yarmouth Flat 5.2f Good To Firm 1/6; 23 Jul Yarmouth Flat 5.2f Good To Firm 3/4; 5 Sep Thirsk Flat 5f Good To Soft 7/9
    DATA for: Trainer 45% wins (9/20), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 94-day break

## 6:30 Wolverhampton (AW) | race_id rac_32306924130 | All-Weather Championship Is Back Nursery Handicap Stakes
Flat | Class 5 | 7f36y | going Standard | AW | 12 runners | rating band 0-75 | age 2yo
DATA pace: Even - Two likely leaders (Artemis Star, You're Sensational). A fair, even gallop is most likely.
- Palms Oasis (hrs_17392761050) | 2yo C | 135lb | OR 73 | draw 9 | jockey Ross Coakley | trainer Roger Varian (14d 3/8) | headgear - | last run 10 days | form 4214 | MARKET 21.3% | 09:00 median 3.50 | Matchbook 4.60 | CHECK (skip line 3.32)
    DATA: model 22.9% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 17 Oct Southwell (AW) Flat 6f Standard 2/11 fig 70; 7 Nov Southwell (AW) Flat 6f Standard 1/13 fig 69; 28 Nov Southwell (AW) Flat 6f Standard 4/9 fig 71
    DATA for: Best recent form figure 71, 6 lb above field average; Trainer 38% wins (3/8), last 14 days; Good recent finishing positions
- Printing Money (hrs_63810859) | 2yo G | 132lb | OR 70 | draw 6 | jockey Andrew Mullen | trainer Dylan Cunha (14d 3/16) | headgear - | last run 18 days | form 391431 | MARKET 21.0% | 09:00 median 4.00 | Matchbook 4.30
    comment: Printing Money arrives in cracking nick, a winner last time out and again four starts back, with only 18 days since that success and experience of both today's trip and the going. The risk is the 132 lb burden, which is a notable weight to carry from draw six.
    DATA: model 11.8% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 19 Oct Wolverhampton (AW) Flat 7f Standard 4/12 fig 64; 6 Nov Newcastle (AW) Flat 7f Standard 3/11 fig 66; 20 Nov Wolverhampton (AW) Flat 7f Standard 1/11 fig 66
    DATA for: Has won at this trip or further; Good recent finishing positions
- Artemis Star (hrs_64555589) | 2yo C | 133lb | OR 71 | draw 5 | jockey Lewis Edmunds | trainer William Muir & Chris Grassick (14d 0/5) | headgear h | last run 50 days | form 53279 | MARKET 15.6% | 09:00 median 5.00 | Matchbook 6.20
    comment: The risk is a 50-day absence and a winless recent record.
    DATA: model 8.7% | style Leader (led 72% of runs) | runs in data 5 | last 3: 31 Aug Epsom Downs Flat 7f Good To Soft 2/8; 3 Oct Newmarket Flat 7f Good To Firm 7/15; 19 Oct Bath Flat 8f Good To Soft 9/13 fig 61
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Last-run finishing speed -2.0% vs that field (faded)
- Javelot (hrs_17389962681) | 2yo C | 133lb | OR 71 | draw 3 | jockey Luke Catton(3) | trainer Marco Botti (14d 4/13) | headgear - | last run 84 days | form 415 | MARKET 11.6% | 09:00 median 7.00 | Matchbook 8.20
    comment: Javelot was a winner two starts back but only fifth last time out, and he now returns after 84 days off, which makes him hard to fancy.
    DATA: model 12.5% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 2 Aug Yarmouth Flat 7f Good To Firm 4/9; 18 Aug Wolverhampton Flat 7.2f Standard 1/12; 15 Sep Yarmouth Flat 7f Good To Soft 5/8
    DATA for: Trainer 31% wins (4/13), last 14 days; Has won at this trip or further
- Diamond Blue Point (hrs_64555449) | 2yo F | 133lb | OR 71 | draw 10 | jockey Jack Callan | trainer George Boughey (14d 2/22) | headgear - | last run 22 days | form 33 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 12.00
    comment: Third last time out and a third two starts back, Diamond Blue Point is yet to win in her last two starts but has run over today's trip and going, and returns after 22 days.
    DATA: model 11.2% | style Held up (led 8% of runs) | runs in data 2 | last 3: 22 Oct Southwell (AW) Flat 6f Standard 3/8 fig 72; 16 Nov Wolverhampton (AW) Flat 6f Standard 3/13 fig 66
    DATA for: Best recent form figure 72, 7 lb above field average; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- First Mate (hrs_62169954) | 2yo G | 133lb | OR 71 | draw 12 | jockey Charles Bishop | trainer Eve Johnson Houghton (14d 1/7) | headgear - | last run 118 days | form 774 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 13.00
    comment: First Mate shaped better when fourth last time out, though he's winless in his last three starts, with a seventh two starts back and another three starts back.
    DATA: model 3.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 18 Jul Newbury Flat 6f Good To Firm 7/10; 4 Aug Ffos Las Flat 7.4f Good 7/7; 12 Aug Salisbury Flat 6f Good To Firm 4/8
    DATA against: Returns from a 118-day break
- Chief Minister (hrs_60819143) | 2yo G | 129lb | OR 67 | draw 8 | jockey Oliver Carmichael(5) | trainer Eve Johnson Houghton (14d 1/7) | headgear - | last run 41 days | form 958294 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 21.00
    comment: Chief Minister was fourth last time out and has a second three starts back, but he's winless in his last six and has finished ninth twice in that spell.
    DATA: model 5.2% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 21 Sep Ffos Las Flat 6f Soft 2/5; 19 Oct Bath Flat 5f Good To Soft 9/9 fig 52; 28 Oct Nottingham Flat 5f Soft 4/7 fig 65
- You're Sensational (hrs_17392192615) | 2yo F | 131lb | OR 69 | draw 7 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/17) | headgear p | last run 20 days | form 5639 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 24.00
    comment: You're Sensational is winless in her last four, finishing ninth last time out, and has only a third two starts back to show for recent efforts.
    DATA: model 4.9% | style Leader (led 72% of runs) | runs in data 4 | last 3: 14 Oct Kempton (AW) Flat 7f Standard / Slow 6/10 fig 67; 4 Nov Kempton (AW) Flat 8f Standard / Slow 3/12 fig 59; 18 Nov Kempton (AW) Flat 8f Standard / Slow 9/11 fig 55
    DATA for: Trainer 24% wins (4/17), last 14 days
- Laylaty (hrs_65710883) | 2yo F | 135lb | OR 73 | draw 2 | jockey Kieran O'Neill | trainer Grace Harris (14d 0/8) | headgear - | last run 60 days | form 43127 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 50.00
    DATA: model 11.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 1 Aug Lingfield Flat 6f Good To Firm 1/7; 27 Aug Ffos Las Flat 6f Good 2/7; 9 Oct Kempton Flat 6f Standard To Slow 7/10
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Jeepers Fortune (hrs_62168120) | 2yo G | 131lb | OR 69 | draw 11 | jockey Tom Eaves | trainer David Evans (14d 0/13) | headgear - | last run 45 days | form 676 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 65.00
    comment: Winless in his last three, finishing sixth last time out, a seventh two starts back and a sixth three starts back, Jeepers Fortune is hard to fancy after 45 days off.
    DATA: model 2.7% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 2 Sep Kempton Flat 7f Standard To Slow 6/10; 25 Sep Newmarket Flat 7f Good 7/14
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Marhaba Ya Tayib (hrs_17391387419) | 2yo C | 132lb | OR 70 | draw 1 | jockey Paddy Bradley | trainer Adam Kirby (14d 2/15) | headgear h | last run 12 days | form 4107 | MARKET 1.3% | 09:00 median 67.00 | Matchbook 85.00
    comment: Marhaba Ya Tayib was seventh last time out and unplaced the run before, so the form has tailed off since a win three starts back.
    DATA: model 4.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 30 Sep Kempton Flat 6f Standard To Slow 1/10; 5 Nov Chelmsford (AW) Flat 7f Standard 10/11 fig 39; 26 Nov Chelmsford (AW) Flat 6f Standard 7/7 fig 51
    DATA against: Best recent form figure 51, 14 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights)
- Wild Terrain (hrs_64487962) | 2yo G | 130lb | OR 68 | draw 4 | jockey Joe Leavy | trainer Nikki Evans (14d 0/5) | headgear p (1st time) | last run 97 days | form 100077 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 130.00
    comment: Wild Terrain has been below par lately, with a seventh last time out, another seventh two starts back and a winner six starts back, and he returns after 97 days off.
    DATA: model 1.5% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 31 Jul Goodwood Flat 6f Good To Firm 15/18; 27 Aug Ffos Las Flat 6f Good 7/7; 2 Sep Hamilton Flat 6f Soft 7/8
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Returns from a 97-day break

## 7:00 Wolverhampton (AW) | race_id rac_32306926067 | AWC Season 14 Has Begun Handicap Stakes
Flat | Class 5 | 7f36y | going Standard | AW | 12 runners | rating band 0-70 | age 3yo
DATA pace: Lone leader - Distillation is the only habitual front-runner and may be allowed an easy lead.
- Ridger (hrs_65549820) | 3yo G | 128lb | OR 63 | draw 11 | jockey Harry Vigors(5) | trainer Ollie Sangster (14d 2/15) | headgear t | last run 15 days | form 311223 | MARKET 24.6% | 09:00 median 3.25 | Matchbook 3.70 | CHECK (skip line 3.09)
    DATA: model 20.6% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 27 Oct Wolverhampton (AW) Flat 7f Standard 2/9 fig 57; 7 Nov Southwell (AW) Flat 7f Standard 2/12 fig 66; 23 Nov Wolverhampton (AW) Flat 7f Standard 3/11 fig 64
    DATA for: Best recent form figure 66, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
- Distillation (hrs_58033661) | 3yo G | 130lb | OR 65 | draw 10 | jockey Rose Dawes(3) | trainer Mark Usher (14d 2/14) | headgear - | last run 12 days | form 621247 | MARKET 15.4% | 09:00 median 5.00 | Matchbook 6.00
    comment: Fit after just 12 days, Distillation has run over today's trip and going, and a win four starts back plus a second three starts back show his ability, but a seventh last time out and a fourth before that suggest he's drifting.
    DATA: model 7.1% | style Leader (led 54% of runs) | runs in data 11 | last 3: 29 Sep Wolverhampton Flat 7.2f Standard 2/10; 2 Nov Wolverhampton (AW) Flat 7f Standard 4/7 fig 62; 26 Nov Chelmsford (AW) Flat 6f Standard 7/8 fig 56
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
- Jamie Sommers (hrs_54027211) | 3yo F | 129lb | OR 64 | draw 1 | jockey Laura Pearson | trainer David Loughnane (14d 4/14) | headgear - | last run 15 days | form 403032 | MARKET 14.2% | 09:00 median 5.50 | Matchbook 6.60
    comment: Jamie Sommers was second last time out and third two starts back, a consistent filly who has run over today's trip and going and returns after 15 days, but she is yet to win in her last six starts.
    DATA: model 6.3% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 19 Jun Newmarket Flat 8f Good 10/10; 2 Nov Wolverhampton (AW) Flat 8.5f Standard 3/8 fig 60; 23 Nov Wolverhampton (AW) Flat 7f Standard 2/11 fig 64
    DATA for: Best recent form figure 64, 5 lb above field average; Trainer 29% wins (4/14), last 14 days; Good recent finishing positions
- Kinnalargy (hrs_52772300) | 3yo G | 135lb | OR 70 | draw 8 | jockey Mark Winn | trainer David O'Meara (14d 2/15) | headgear t | last run 21 days | form 740549 | MARKET 11.2% | 09:00 median 7.00 | Matchbook 8.60
    comment: A ninth last time out is the one blemish, though he was fourth two starts back.
    DATA: model 10.1% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 12 Oct Newcastle Flat 6f Standard 5/12; 26 Oct Southwell (AW) Flat 6f Standard 4/8 fig 76; 17 Nov Southwell (AW) Flat 5f Standard 9/13 fig 64
    DATA for: Best recent form figure 76, 17 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped)
- Mo Anam Chara (hrs_56843850) | 3yo F | 135lb | OR 70 | draw 4 | jockey Andrew Mullen | trainer Geoffrey Harker (14d 1/5) | headgear - | last run 10 days | form 121536 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 9.40
    comment: The one concern is a sixth last time out, so she must bounce back from that.
    DATA: model 12.9% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 30 Sep Catterick Flat 7f Good 5/9; 26 Oct Southwell (AW) Flat 8f Standard 3/9 fig 73; 28 Nov Southwell (AW) Flat 7f Standard 6/10 fig 65
    DATA for: Best recent form figure 73, 14 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
- Comprador (hrs_59025372) | 3yo G | 128lb | OR 63 | draw 12 | jockey Ethan Tindall(5) | trainer Antony Brittain (14d 0/16) | headgear tv | last run 21 days | form 530602 | MARKET 6.2% | 09:00 median 12.00 | Matchbook 17.00
    comment: Comprador arrives in good heart after a second last time out, just 21 days ago, and has run over today's trip and on this going before.
    DATA: model 5.6% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 8 Aug Haydock Flat 7f Good 6/8; 5 Sep Newcastle Flat 6f Standard 14/14; 17 Nov Southwell (AW) Flat 7f Standard 2/9 fig 64
    DATA for: Best recent form figure 64, 5 lb above field average
    DATA against: Trainer 0 wins from 16 runs, last 14 days
- Try Storm Cat (hrs_52830925) | 3yo G | 128lb | OR 63 | draw 9 | jockey Lewis Edmunds | trainer Jessica Macey (14d 0/3) | headgear p | last run 39 days | form 080406 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 19.00
    comment: Carrying 128 lb from draw 9 after 39 days off, he looks a midfield type.
    DATA: model 4.2% | style Unknown | runs in data 8 | last 3: 12 Jun Chester Flat 6.1f Soft 4/8; 13 Oct Leicester Flat 6f Good To Soft 12/18; 30 Oct Newcastle (AW) Flat 6f Standard 6/9 fig 59
- Uncle Nader (hrs_57845452) | 3yo G | 126lb | OR 61 | draw 6 | jockey Robert Havlin | trainer Thomas Faulkner (14d 0/5) | headgear - | last run 297 days | form 082-16 | MARKET 4.1% | 09:00 median 16.00 | Matchbook 29.00
    comment: In his favour, he won two starts back, was second three starts back, and has run over today's trip and going.
    DATA: model 7.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 21 Jan Lingfield Flat 8f Standard 1/8; 14 Feb Lingfield Flat 8f Standard 6/7
    DATA for: Has won at this trip or further
    DATA against: Returns from a 297-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Hallandale Beach (hrs_52054191) | 3yo G | 135lb | OR 70 | draw 2 | jockey Kieran O'Neill | trainer Scott Dixon (14d 3/23) | headgear t | last run 13 days | form 533130 | MARKET 2.8% | 09:00 median 29.00 | Matchbook 38.00
    comment: Hallandale Beach arrives fit after 13 days, with a win three starts back and a third two starts back, and he has run over today's trip and going before.
    DATA: model 12.8% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 27 Jun Chepstow Flat 6.1f Good To Firm 1/6; 6 Aug Chepstow Flat 6.1f Good To Firm 3/4; 25 Nov Newcastle (AW) Flat 6f Standard 10/11 fig 37
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 37, 22 lb below field average; Recent figures 33 lb below its current mark (looks high in the weights)
- Flyta (hrs_58843911) | 3yo F | 133lb | OR 68 | draw 3 | jockey Jonny Peate | trainer Mark Loughnane (14d 2/22) | headgear tp (1st time) | last run 85 days | form 021286 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 50.00
    comment: Flyta has tailed off, a sixth last time out and an eighth two starts back after a win four starts back, and she returns from 85 days off carrying 133 lb from stall three.
    DATA: model 6.6% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 28 Jul Ffos Las Flat 7.4f Good 2/4; 8 Aug Haydock Flat 7f Good 8/8; 14 Sep Kempton Flat 8f Standard To Slow 6/10
    DATA for: Has won at this trip or further; First-time headgear
- Skewsby (hrs_60125877) | 3yo G | 131lb | OR 66 | draw 7 | jockey Finlay Bassett(7) | trainer Michael & David Easterby (14d 2/11) | headgear v | last run 13 days | form 732689 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    comment: Skewsby is hard to fancy, beaten in his last three outings with a ninth last time out and an eighth two starts back, and he is winless in his last six.
    DATA: model 2.8% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 3 Oct Southwell Flat 7.1f Standard 6/11; 7 Nov Doncaster Flat 7f Good To Soft 8/12 fig 58; 25 Nov Newcastle (AW) Flat 8f Standard 9/9 fig 54
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Piscean Star (hrs_52641463) | 3yo G | 128lb | OR 63 | draw 5 | jockey Christian Howarth(3) | trainer Scott Dixon (14d 3/23) | headgear b | last run 45 days | form 465600 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 65.00
    comment: The risk is that he has been unplaced in his last two and returns after 45 days off.
    DATA: model 3.6% | style Held up (led 3% of runs) | runs in data 6 | last 3: 15 Sep Yarmouth Flat 7f Good To Soft 6/9; 5 Oct Kempton Flat 8f Standard To Slow 10/10; 24 Oct Southwell (AW) Flat 7f Standard 14/14 fig 32
    DATA against: Best recent form figure 32, 27 lb below field average; Recent figures 31 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 7:30 Wolverhampton (AW) | race_id rac_32306928004 | AWC Finals Day At Newcastle 26th March Handicap Stakes
Flat | Class 5 | 1m142y | going Standard | AW | 12 runners | rating band 0-75 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Ernie's Valentine (hrs_24065391) | 7yo G | 128lb | OR 62 | draw 2 | jockey Alexandra Egan(5) | trainer Ross Burdon (14d 1/4) | headgear - | last run 7 days | form 742341 | MARKET 16.4% | 09:00 median 4.50 | Matchbook 5.90 | CHECK (skip line 4.27)
    comment: He has run over today's trip and going, and carries 128 lb from draw 2.
    DATA: model 13.1% | style Held up (led 3% of runs) | runs in data 12 | last 3: 8 Oct Southwell Flat 8.1f Standard 3/12; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 4/11 fig 62; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 1/12 fig 66
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Official rating 62, 8 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- The Hare Rail (hrs_42103726) | 4yo G | 138lb | OR 72 | draw 8 | jockey Joe Leavy | trainer Roger Teal (14d 1/8) | headgear h | last run 33 days | form 293124 | MARKET 12.5% | 09:00 median 6.00 | Matchbook 7.80
    comment: A fourth last time out follows a second two starts back and a winner three starts back, so The Hare Rail's recent form is solid, and he has run over today's trip and going.
    DATA: model 16.3% | style Prominent (led 8% of runs) | runs in data 9 | last 3: 21 Sep Wolverhampton Flat 8.6f Standard 1/10; 9 Oct Kempton Flat 8f Standard To Slow 2/10; 5 Nov Chelmsford (AW) Flat 7.5f Standard 4/11 fig 70
    DATA for: Has won at this trip or further; Good recent finishing positions
- Mr Nugget (hrs_41325396) | 5yo G | 138lb | OR 72 | draw 6 | jockey Rowan Scott | trainer David Simcock (14d 1/16) | headgear - | last run 17 days | form 569523 | MARKET 11.5% | 09:00 median 7.00 | Matchbook 8.00
    comment: Mr Nugget is winless in his last six, though he arrives in better heart after a third last time out and a second two starts back, and he has run over today's trip and going.
    DATA: model 10.1% | style Held up (led 3% of runs) | runs in data 14 | last 3: 2 Nov Chelmsford (AW) Flat 10f Standard 5/8 fig 70; 16 Nov Wolverhampton (AW) Flat 9.5f Standard 2/12 fig 71; 21 Nov Lingfield (AW) Flat 10f Standard 3/12 fig 68
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Studious (hrs_41130082) | 4yo G | 140lb | OR 74 | draw 1 | jockey Paddy Bradley | trainer Mark Loughnane (14d 2/22) | headgear p | last run 6 days | form 150074 | MARKET 10.5% | 09:00 median 8.00 | Matchbook 8.60
    comment: Studious was beaten into fourth last time out just six days ago, so he is fit, and he has run over today's trip and on this going before.
    DATA: model 5.0% | style Held up (led 8% of runs) | runs in data 10 | last 3: 30 Sep Kempton Flat 8f Standard To Slow 10/13; 26 Oct Kempton (AW) Flat 8f Standard / Slow 7/13 fig 73; 2 Dec Southwell (AW) Flat 8f Standard 4/10 fig 73
    DATA for: Best recent form figure 73, 5 lb above field average; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Phone Tag (hrs_35445459) | 5yo G | 139lb | OR 73 | draw 4 | jockey Oliver Stammers | trainer Kevin & Lauren Frost (14d 0/12) | headgear - | last run 39 days | form 12-065 | MARKET 9.9% | 09:00 median 8.50 | Matchbook 8.80
    comment: Phone Tag arrives having won five starts back and finished second four starts back, with a fifth last time out, and he has run over today's trip and going before.
    DATA: model 7.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 16 May Newmarket Flat 8f Good 11/12; 5 Oct Pontefract Flat 8f Good 6/13; 30 Oct Newmarket Flat 8f Good To Soft 5/15 fig 73
    DATA for: Best recent form figure 73, 5 lb above field average
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Kitaro Kich (hrs_32061260) | 6yo G | 139lb | OR 73 | draw 7 | jockey Callum Shepherd | trainer George Baker (14d 0/8) | headgear t | last run 6 days | form 787348 | MARKET 9.0% | 09:00 median 9.00 | Matchbook 10.00
    comment: Kitaro Kich is back quickly after eighth last time out, though a third three starts back and a fourth two starts back show he can bridge the gap, and he has run over today's trip and going. Yet to win in his last six, he carries 139 lb from stall seven.
    DATA: model 17.3% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 14 Oct Kempton (AW) Flat 8f Standard / Slow 3/9 fig 75; 4 Nov Kempton (AW) Flat 7f Standard / Slow 4/11 fig 76; 2 Dec Southwell (AW) Flat 8f Standard 8/10 fig 63
    DATA for: Best recent form figure 76, 8 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- He's A Gentleman (hrs_24819557) | 7yo G | 134lb | OR 68 | draw 5 | jockey Harry Vigors(5) | trainer Hugo Palmer (14d 1/9) | headgear v | last run 15 days | form 277583 | MARKET 8.0% | 09:00 median 10.00 | Matchbook 11.50
    comment: He's A Gentleman bounced back with a third last time out just 15 days ago and has run over today's trip and going, but he's winless in his last six and a run of mid-field finishes before that holds him back.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 2 Oct Wolverhampton Flat 7.2f Standard 5/9; 2 Nov Wolverhampton (AW) Flat 7f Standard 8/9 fig 59; 23 Nov Wolverhampton (AW) Flat 8.5f Standard 3/10 fig 70
- Paladin (hrs_35651518) | 5yo G | 137lb | OR 71 | draw 11 | jockey Alistair Rawlinson | trainer Kevin & Lauren Frost (14d 0/12) | headgear - | last run 22 days | form 299008 | MARKET 7.7% | 09:00 median 10.00 | Matchbook 12.50
    DATA: model 3.8% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 19 Sep Newmarket Flat 7f Good 13/14; 19 Oct Southwell (AW) Flat 8f Standard 10/11 fig 60; 16 Nov Wolverhampton (AW) Flat 9.5f Standard 8/12 fig 66
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Has won at this trip or further
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Poor recent finishing positions
- Newfangled (hrs_35864437) | 5yo G | 133lb | OR 67 | draw 3 | jockey Harry Davies | trainer Jonathan Portman (14d 0/5) | headgear p | last run 17 days | form 643770 | MARKET 6.9% | 09:00 median 11.00 | Matchbook 14.00
    comment: The risk is a winless run in his last six, including two sevenths and an unplaced effort last time.
    DATA: model 4.3% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 28 Sep Brighton Flat 8f Good To Firm 7/10; 27 Oct Wolverhampton (AW) Flat 9.5f Standard 7/8 fig 57; 21 Nov Lingfield (AW) Flat 10f Standard 10/12 fig 62
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 62, 6 lb below field average; Poor recent finishing positions
- Cosmos Raj (hrs_23962127) | 8yo G | 140lb | OR 74 | draw 10 | jockey Mark Winn | trainer David O'Meara (14d 2/15) | headgear p | last run 22 days | form 418229 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 29.00
    comment: Cosmos Raj dropped to a ninth last time out after a second two starts back, and a second three starts back, and he has run over today's trip and going before.
    DATA: model 10.1% | style Held up (led 5% of runs) | runs in data 14 | last 3: 5 Oct Wolverhampton Flat 9.5f Standard 2/11; 30 Oct Newcastle (AW) Flat 8f Standard 2/10 fig 71; 16 Nov Wolverhampton (AW) Flat 9.5f Standard 9/12 fig 66
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Napolian (hrs_50433544) | 3yo G | 130lb | OR 66 | draw 13 | jockey George Wood | trainer Jennie Candlish (14d 9/20) | headgear - | last run 49 days | form 726558 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 46.00
    comment: Napolian is hard to fancy, having finished eighth last time out and a fifth two starts back, and he is yet to win in his last six outings, with a second five starts back the only real highlight.
    DATA: model 4.2% | style Held up (led 4% of runs) | runs in data 10 | last 3: 14 Sep Thirsk Flat 7f Good 5/10; 14 Oct Nottingham Flat 8.5f Good To Soft 5/8 fig 59; 20 Oct Newcastle (AW) Flat 8f Standard 8/12 fig 61
    DATA for: Trainer 45% wins (9/20), last 14 days; Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 61, 7 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Youarenotforgiven (hrs_23055879) | 8yo G | 140lb | OR 74 | draw 12 | jockey Charles Bishop | trainer Tony Carroll (14d 3/42) | headgear - | last run 18 days | form 110690 | MARKET 1.5% | 09:00 median 34.00 | Matchbook 120.00
    comment: Youarenotforgiven has slid since winning five and six starts back, with an unplaced run last time out, a ninth two starts back and a sixth three starts back, so he is hard to fancy.
    DATA: model 2.8% | style Held up (led 4% of runs) | runs in data 9 | last 3: 11 Jun Nottingham Flat 8.3f Soft 6/9; 9 Jul Newbury Flat 8f Good To Firm 9/12; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 11/11 fig 58
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 58, 10 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Last-run finishing speed -2.2% vs that field (faded); Poor recent finishing positions; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 8:00 Wolverhampton (AW) | race_id rac_32306929941 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 4 | 5f21y | going Standard | AW | 10 runners | rating band 0-85 | age 3yo+
DATA pace: Even - Two likely leaders (Rosenpur, Secret Mistral). A fair, even gallop is most likely.
- Sports Coach (hrs_37659006) | 5yo G | 122lb | OR 72 | draw 3 | jockey Ethan Tindall(5) | trainer Antony Brittain (14d 0/16) | headgear - | last run 53 days | form 224007 | MARKET 21.0% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    comment: The risk is a 53-day absence and a seventh last time out, with a fourth four starts back his best effort since those seconds.
    DATA: model 5.4% | style Midfield (led 5% of runs) | runs in data 14 | last 3: 6 Sep York Flat 5.4f Good To Soft 16/21; 3 Oct Redcar Flat 5f Good 11/13; 16 Oct Newcastle (AW) Flat 5f Standard 7/11 fig 69
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 69, 6 lb below field average; Official rating 72, 7 lb below field average; Trainer 0 wins from 16 runs, last 14 days; Poor recent finishing positions
- Sir Yoshi (hrs_40745957) | 4yo G | 136lb | OR 86 | draw 10 | jockey David Nolan | trainer Geoffrey Harker (14d 1/5) | headgear b | last run 10 days | form 483541 | MARKET 16.2% | 09:00 median 5.00 | Matchbook 6.00
    DATA: model 20.9% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 17 Oct Catterick Flat 5f Good 5/12 fig 87; 30 Oct Newcastle (AW) Flat 5f Standard 4/12 fig 88; 28 Nov Southwell (AW) Flat 5f Standard 1/7 fig 81
    DATA for: Best recent form figure 88, 13 lb above field average; Official rating 86, 7 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Carries 7 lb more than average
- Ruby's Profit (hrs_39060497) | 4yo F | 129lb | OR 79 | draw 1 | jockey Harry Davies | trainer Jamie Insole (14d 0/0) | headgear v (1st time) | last run 54 days | form 648358 | MARKET 13.2% | 09:00 median 6.45 | Matchbook 7.40
    comment: She has run over today's trip and going, but a fifth-place finish and an eighth last time, plus 54 days off, are the concern.
    DATA: model 8.4% | style Prominent (led 38% of runs) | runs in data 8 | last 3: 14 Aug Epsom Downs Flat 6f Good To Firm 3/8; 28 Aug Goodwood Flat 5f Good To Firm 5/9; 15 Oct Southwell (AW) Flat 6f Standard 8/9 fig 64
    DATA for: First-time headgear
    DATA against: Best recent form figure 64, 11 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Last-run finishing speed -3.2% vs that field (faded)
- Alligator Alley (hrs_17762514) | 9yo G | 129lb | OR 79 | draw 4 | jockey Lewis Edmunds | trainer Ruth Carr (14d 2/18) | headgear - | last run 10 days | form 698006 | MARKET 12.2% | 09:00 median 7.00 | Matchbook 7.60
    comment: Alligator Alley is winless in his last six, with a sixth last time out just ten days ago, though he has run over today's trip and going before.
    DATA: model 7.8% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 30 Oct Newcastle (AW) Flat 5f Standard 10/12 fig 73; 16 Nov Wolverhampton (AW) Flat 5f Standard 10/11 fig 74; 28 Nov Southwell (AW) Flat 5f Standard 6/7 fig 73
    DATA against: Poor recent finishing positions; Aged 9, older than most of this field
- Alondra (hrs_39191166) | 4yo F | 124lb | OR 74 | draw 6 | jockey Kieran O'Neill | trainer Scott Dixon (14d 3/23) | headgear - | last run 5 days | form 84107D | MARKET 10.4% | 09:00 median 8.00 | Matchbook 9.00
    comment: Alondra is hard to fancy, having been disqualified last time out and finished a seventh two starts back, with her one win coming four starts back.
    DATA: model 5.5% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 29 Sep Bath Flat 5f Good To Firm 12/12; 24 Oct Southwell (AW) Flat 5f Standard 7/12 fig 70; 3 Dec Southwell (AW) Flat 5f Standard 3/12 fig 74
    DATA for: Has won at this trip or further; Carries 5 lb less than average
    DATA against: Official rating 74, 5 lb below field average
- Forager (hrs_412693386) | 4yo F | 133lb | OR 83 | draw 5 | jockey Paddy Bradley | trainer Simon Pearce (14d 0/0) | headgear - | last run 39 days | form 974146 | MARKET 8.4% | 09:00 median 10.00 | Matchbook 11.50
    comment: Forager brings a winner three starts back and a fourth two outings ago, and she has run over today's trip and going before, so she looks a solid threat from stall five off a 39-day break. The risk is a sixth last time out, with 133 lb on her back.
    DATA: model 15.8% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 29 Sep Bath Flat 5f Good To Firm 1/12; 6 Oct Leicester Flat 5f Good To Firm 4/11; 30 Oct Newcastle (AW) Flat 5f Standard 6/12 fig 84
    DATA for: Best recent form figure 84, 9 lb above field average; Has won at this trip or further
- Rosenpur (hrs_39192048) | 6yo G | 131lb | OR 81 | draw 9 | jockey George Wood | trainer Jennie Candlish (14d 9/20) | headgear h | last run 22 days | form 649168 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.50
    comment: Rosenpur has run over today's trip and going before and won three starts back, but he's finished eighth and sixth since and is a mid-pack type at best.
    DATA: model 11.6% | style Leader (led 29% of runs) | runs in data 10 | last 3: 8 Aug Redcar Flat 5f Good To Firm 1/5; 17 Oct Catterick Flat 6f Good 6/10 fig 80; 16 Nov Wolverhampton (AW) Flat 5f Standard 8/11 fig 73
    DATA for: Best recent form figure 80, 5 lb above field average; Trainer 45% wins (9/20), last 14 days; Has won at this trip or further
- Moe's Legacy (hrs_35796614) | 5yo M | 127lb | OR 77 | draw 7 | jockey Charles Bishop | trainer Ronald Harris (14d 0/0) | headgear v | last run 14 days | form 744181 | MARKET 5.3% | 09:00 median 13.00 | Matchbook 23.00
    DATA: model 12.5% | style Held up (led 5% of runs) | runs in data 13 | last 3: 29 Sep Bath Flat 5.7f Good To Firm 1/9; 8 Oct Bath Flat 5.7f Good 8/10; 24 Nov Wolverhampton (AW) Flat 5f Standard 1/9 fig 81
    DATA for: Best recent form figure 81, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Lipsink (hrs_20184745) | 9yo G | 133lb | OR 83 | draw 8 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 8/26) | headgear - | last run 35 days | form 202010 | MARKET 3.8% | 09:00 median 21.00 | Matchbook 28.00
    comment: Lipsink won two starts back and was runner-up four and six starts back, but he was unplaced last time out, 35 days ago.
    DATA: model 7.2% | style Held up (led 8% of runs) | runs in data 6 | last 3: 4 Sep Haydock Flat 5f Heavy 11/11; 30 Sep Musselburgh Flat 5f Good To Soft 1/12; 3 Nov Wolverhampton (AW) Flat 6f Standard 11/12 fig 67
    DATA for: Trainer 31% wins (8/26), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 67, 8 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Last-run finishing speed -3.2% vs that field (faded); Aged 9, older than most of this field
- Secret Mistral (hrs_29889930) | 6yo M | 126lb | OR 76 | draw 2 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 3/42) | headgear - | last run 31 days | form 348200 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 34.00
    comment: Winless in her last six, Secret Mistral has been unplaced in her last two outings after a second three starts back, which makes her hard to fancy off 126 lb from stall two.
    DATA: model 4.8% | style Prominent (led 43% of runs) | runs in data 8 | last 3: 19 Sep Chester Flat 5.1f Heavy 2/11; 16 Oct Haydock Flat 5f Heavy 13/14 fig 45; 7 Nov Southwell (AW) Flat 5f Standard 11/14 fig 65
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 65, 10 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)

## 8:30 Wolverhampton (AW) | race_id rac_32306931878 | Midnite It's Actually Pretty Good Handicap Stakes
Flat | Class 6 | 1m4f51y | going Standard | AW | 12 runners | rating band 0-65 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- It's A Love Thing (hrs_23264549) | 8yo G | 131lb | OR 61 | draw 10 | jockey Jonny Peate | trainer Sam England (14d 5/16) | headgear - | last run 11 days | form 832412 | MARKET 17.7% | 09:00 median 4.50 | Matchbook 5.20 | CHECK (skip line 4.27)
    comment: It's A Love Thing arrives in cracking nick, second last time out just 11 days ago and a winner two starts back, and he has run over today's trip and going.
    DATA: model 11.6% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 23 Oct Wolverhampton (AW) Flat 9.5f Standard 4/10 fig 55; 16 Nov Wolverhampton (AW) Flat 12f Standard 1/11 fig 55; 27 Nov Southwell (AW) Flat 12f Standard 2/13 fig 63
    DATA for: Official rating 61, 5 lb above field average; Trainer 31% wins (5/16), last 14 days; Last-run finishing speed +2.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Currumbin (hrs_38999905) | 5yo G | 134lb | OR 64 | draw 12 | jockey Lewis Edmunds | trainer Michael Keady (14d 0/4) | headgear p | last run 56 days | form 622223 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 5.90
    DATA: model 21.3% | style Unknown | runs in data 8 | last 3: 29 Sep Wolverhampton Flat 12.2f Standard 2/6; 5 Oct Kempton Flat 12f Standard To Slow 2/10; 13 Oct Wolverhampton Flat 12.2f Standard 3/11
    DATA for: Official rating 64, 8 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Pulsar Star (hrs_55454140) | 4yo G | 133lb | OR 63 | draw 7 | jockey Finley Marsh | trainer Thomas Faulkner (14d 0/5) | headgear - | last run 18 days | form 668568 | MARKET 12.7% | 09:00 median 6.50 | Matchbook 7.00
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 5 Oct Wolverhampton Flat 9.5f Standard 5/10; 27 Oct Wolverhampton (AW) Flat 12f Standard 6/10 fig 62; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 8/12 fig 58
    DATA for: Official rating 63, 7 lb above field average
    DATA against: Carries 6 lb more than average
- The Dark Baron (hrs_42615769) | 4yo G | 135lb | OR 65 | draw 8 | jockey Charlie Tucker(7) | trainer Kathy Turner (14d 0/3) | headgear - | last run 18 days | form 441953 | MARKET 10.4% | 09:00 median 7.75 | Matchbook 8.80
    comment: The risk is a ninth and a fifth in the two runs before that third, so consistency is a question.
    DATA: model 7.8% | style Held up (led 4% of runs) | runs in data 12 | last 3: 5 Oct Wolverhampton Flat 9.5f Standard 9/11; 29 Oct Bath Flat 10f Soft 5/12 fig 63; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 3/12 fig 65
    DATA for: Best recent form figure 65, 5 lb above field average; Official rating 65, 9 lb above field average
    DATA against: Carries 8 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Off Spin (hrs_44199232) | 4yo G | 133lb | OR 63 | draw 6 | jockey Jack Dace(5) | trainer Gay Kelleway (14d 0/5) | headgear t | last run 6 days | form 515137 | MARKET 9.3% | 09:00 median 8.50 | Matchbook 10.50
    comment: Off Spin has won twice in his last six starts, a winner three starts back and again five starts back, with a third two starts back, but he was only seventh last time out and is back quickly after six days.
    DATA: model 12.3% | style Held up (led 4% of runs) | runs in data 15 | last 3: 4 Nov Musselburgh Flat 12.5f Soft 1/10 fig 66; 21 Nov Lingfield (AW) Flat 12f Standard 3/12 fig 64; 2 Dec Southwell (AW) Flat 14f Standard 7/9 fig 56
    DATA for: Best recent form figure 66, 6 lb above field average; Official rating 63, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Spec of Light (hrs_47162038) | 4yo G | 132lb | OR 62 | draw 2 | jockey Rose Dawes(3) | trainer Tony Forbes (14d 0/2) | headgear - | last run 11 days | form 843110 | MARKET 8.3% | 09:00 median 9.25 | Matchbook 11.50
    comment: Spec of Light won two starts back and again three starts back, but he was unplaced last time out, and he's back quickly after 11 days.
    DATA: model 17.4% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 6 Oct Southwell Flat 11.1f Standard 1/9; 19 Oct Southwell (AW) Flat 11f Standard 1/9 fig 63; 27 Nov Southwell (AW) Flat 12f Standard 12/13 fig 40
    DATA for: Official rating 62, 6 lb above field average; Good recent finishing positions
    DATA against: Last-run finishing speed -2.2% vs that field (faded); Carries 5 lb more than average
- Sea of Charm (hrs_22327886) | 8yo M | 128lb | OR 58 | draw 1 | jockey William Cox | trainer Georgina Nicholls (14d 2/10) | headgear p | last run 12 days | form 224721 | MARKET 6.9% | 09:00 median 8.25 | Matchbook 19.00
    comment: Fresh from a win last time out and back within 12 days, Sea of Charm has run over today's trip and going, though a seventh three starts back shows she can lapse.
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 2 Nov Wolverhampton (AW) Flat 14f Standard 7/9 fig 43; 16 Nov Wolverhampton (AW) Flat 12f Standard 2/11 fig 53; 26 Nov Chelmsford (AW) Flat 13.5f Standard 1/13 fig 57
    DATA for: Trainer 20% wins (2/10), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Someone's Wish (hrs_36192471) | 6yo G | 116lb | OR 45 | draw 3 | jockey Rhys Elliott(5) | trainer Patrick Morris (14d 3/15) | headgear p | last run 11 days | form 294645 | MARKET 5.4% | 09:00 median 15.00 | Matchbook 18.00
    comment: Winless in his last six, Someone's Wish has finished fifth, fourth, sixth, fourth and ninth since a second six starts back, which makes him hard to fancy.
    DATA: model 2.7% | style Held up (led 4% of runs) | runs in data 11 | last 3: 19 Oct Southwell (AW) Flat 11f Standard 6/9 fig 38; 7 Nov Southwell (AW) Flat 12f Standard 4/10 fig 46; 27 Nov Southwell (AW) Flat 16.5f Standard 5/13 fig 44
    DATA for: Trainer 20% wins (3/15), last 14 days; Last-run finishing speed +2.0% vs that field (finished strongly); Carries 11 lb less than average
    DATA against: Best recent form figure 46, 14 lb below field average; Official rating 45, 11 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Fiddlers Green (hrs_30344559) | 7yo G | 129lb | OR 59 | draw 11 | jockey Alexandra Egan(5) | trainer John O'Shea (14d 1/4) | headgear - | last run 244 days | form -28563 | MARKET 4.7% | 09:00 median 13.00 | Matchbook 26.00
    comment: Fiddlers Green showed up well when third last time out, and he has run over today's trip and going, but a 244-day absence raises fitness doubts and he is yet to win in his last five starts.
    DATA: model 8.0% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 3 Mar Wolverhampton Flat 14f Standard 5/8; 26 Mar Chelmsford Flat 13.3f Standard 6/8; 8 Apr Kempton Flat 12f Standard To Slow 3/12
    DATA against: Returns from a 244-day break
- Circle of Secrets (hrs_56746256) | 4yo G | 116lb | OR 41 | draw 9 | jockey Kieran O'Neill | trainer Fergal O'Brien (14d 4/37) | headgear tp (1st time) | last run 64 days | form 306 | MARKET 3.2% | 09:00 median 17.00 | Matchbook 46.00
    comment: Circle of Secrets is hard to fancy, having finished sixth last time out and unplaced the run before, and he returns after 64 days off. A third three starts back and a lowly official mark of 41 are the best he has going for him, though he is yet to win in that spell.
    DATA: model 0.4% | style Held up (led 3% of runs) | runs in data 5 | last 3: 21 Sep Ffos Las Flat 7.4f Soft 3/4; 28 Sep Wolverhampton Flat 8.6f Standard 10/11; 5 Oct Kempton Flat 12f Standard To Slow 6/7
    DATA for: Carries 11 lb less than average; First-time headgear
    DATA against: Official rating 41, 15 lb below field average; Last-run finishing speed -5.7% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Deferred Interest (hrs_53539507) | 5yo G | 116lb | OR 42 | draw 4 | jockey Laura Pearson | trainer Neil Mulholland (14d 2/33) | headgear p | last run 10 days | form 6-4409 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 30.00
    comment: Winless in his last five and beaten into ninth last time out, Deferred Interest is hard to fancy, though he has run over today's trip and going and is back quickly after ten days.
    DATA: model 1.7% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 13 Mar Southwell Flat 14.1f Standard 10/10; 5 Oct Kempton Flat 12f Standard To Slow 9/10; 28 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 3/8 fig 93
    DATA for: Last-run finishing speed +5.2% vs that field (finished strongly); Carries 11 lb less than average
    DATA against: Official rating 42, 14 lb below field average
- Late Claim (hrs_53633118) | 5yo M | 116lb | OR 45 | draw 5 | jockey Finlay Bassett(7) | trainer John Mackie (14d 0/10) | headgear tp | last run 71 days | form 437863 | MARKET 3.0% | 09:00 median 19.00 | Matchbook 48.00
    DATA: model 1.5% | style Held up (led 5% of runs) | runs in data 13 | last 3: 23 Jul Southwell Flat 12.1f Standard 8/9; 21 Sep Wolverhampton Flat 12.2f Standard 6/9; 28 Sep Wolverhampton Flat 14f Standard 3/10
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 45, 11 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
