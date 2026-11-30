# Card review packet: Wolverhampton (AW), 2026-11-30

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


## 4:30 Wolverhampton (AW) | race_id rac_32306019551 | All-Weather Championship Is Back Nursery Handicap Stakes
Flat | Class 6 | 5f21y | going Standard | AW | 10 runners | rating band 0-65 | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Cavan Lady (hrs_65414517) | 2yo F | 135lb | OR 65 | draw 7 | jockey Conor Whiteley(5) | trainer Stephen Hanlon (14d 0/8) | headgear - | last run 28 days | form 344313 | MARKET 21.5% | 09:00 median 3.25 | Matchbook 4.90 | CHECK (skip line 3.09)
    comment: Cavan Lady is a consistent sort, third last time out, a winner two starts back, and she has run over today's trip and going before after a 28-day break.
    DATA: model 27.8% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 7 Sep Wolverhampton Flat 5.1f Standard 3/11; 16 Oct Redcar Flat 5f Good 1/9 fig 64; 2 Nov Wolverhampton (AW) Flat 5f Standard 3/11 fig 67
    DATA for: Best recent form figure 67, 14 lb above field average; Official rating 65, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 7 lb more than average
- Cosmocrat (hrs_17390345462) | 2yo C | 133lb | OR 63 | draw 3 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/19) | headgear - | last run 28 days | form 6258 | MARKET 20.2% | 09:00 median 4.00 | Matchbook 4.60
    comment: Cosmocrat is winless in his last four, with an eighth last time out following a fifth two starts back, though a second three starts back shows he can go close, and he has run over today's trip and going before. Fitness is fine after 28 days off, but 133 lb from draw 3 leaves little in hand.
    DATA: model 10.3% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 2 Oct Wolverhampton Flat 5.1f Standard 2/9; 13 Oct Wolverhampton Flat 6.1f Standard 5/8; 2 Nov Chelmsford (AW) Flat 6f Standard 8/12 fig 56
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Last-run finishing speed -2.1% vs that field (faded)
- C'Est Lui (hrs_64135001) | 2yo G | 125lb | OR 55 | draw 2 | jockey Luke Morris | trainer Dylan Cunha (14d 2/16) | headgear - | last run 6 days | form 747534 | MARKET 20.1% | 09:00 median 4.33 | Matchbook 4.50
    comment: C'Est Lui is a consistent type, finishing fourth last time out and a third two starts back, and he's back quickly after only six days, having run over today's trip and going before.
    DATA: model 17.7% | style Midfield (led 8% of runs) | runs in data 7 | last 3: 21 Sep Wolverhampton Flat 5.1f Standard 5/9; 15 Oct Southwell (AW) Flat 5f Standard 3/12 fig 57; 24 Nov Lingfield (AW) Flat 5f Standard 4/10 fig 52
- Time And Effort (hrs_64812916) | 2yo F | 127lb | OR 57 | draw 1 | jockey Rhys Elliott(5) | trainer Patrick Morris (14d 0/14) | headgear - | last run 9 days | form 288463 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 10.00
    comment: Third last time out just nine days ago and experience of today's trip and going give her something to work with.
    DATA: model 10.7% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 21 Sep Wolverhampton Flat 5.1f Standard 4/9; 23 Oct Wolverhampton (AW) Flat 6f Standard 6/13 fig 57; 21 Nov Newcastle (AW) Flat 5f Standard 3/6 fig 49
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Red Tail (hrs_62170150) | 2yo G | 135lb | OR 65 | draw 6 | jockey Tom Eaves | trainer David Evans (14d 0/10) | headgear - | last run 49 days | form 20557 | MARKET 8.5% | 09:00 median 10.00 | Matchbook 10.50
    DATA: model 13.3% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 31 Aug Epsom Downs Flat 7f Good To Soft 5/8; 19 Sep Chester Flat 7f Heavy 5/11; 12 Oct Kempton Flat 7f Standard To Slow 7/11
    DATA for: Official rating 65, 7 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 7 lb more than average
- Crystal Kraken (hrs_64135015) | 2yo F | 127lb | OR 57 | draw 8 | jockey Edward Greatrex | trainer Dylan Cunha (14d 2/16) | headgear - | last run 11 days | form 230057 | MARKET 4.8% | 09:00 median 18.75 | Matchbook 18.50
    comment: Crystal Kraken is winless in her last six but ran to a third and a second five and six starts back, and she's back quickly after 11 days with experience of today's trip and going.
    DATA: model 4.8% | style Held up (led 4% of runs) | runs in data 11 | last 3: 21 Sep Leicester Flat 6f Good 14/14; 5 Oct Yarmouth Flat 7f Good To Firm 5/8; 19 Nov Newcastle (AW) Flat 6f Standard 7/12 fig 54
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Ricky's Rocket (hrs_60821565) | 2yo G | 125lb | OR 55 | draw 4 | jockey Gina Mangan | trainer Dr Richard Newland (14d 2/14) | headgear p (1st time) | last run 28 days | form 8589 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 22.00
    comment: Ricky's Rocket is hard to fancy, having finished ninth last time out, an eighth two starts back and an eighth four starts back, and he is winless in his last four.
    DATA: model 3.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 7 May Southwell Flat 5f Standard 5/6; 17 Oct Southwell (AW) Flat 5f Standard 8/12 fig 50; 2 Nov Wolverhampton (AW) Flat 5f Standard 9/11 fig 45
    DATA for: First-time headgear
- Black Cuillin (hrs_63811454) | 2yo F | 123lb | OR 53 | draw 10 | jockey Harry Vigors(5) | trainer Rebecca Menzies (14d 0/23) | headgear - | last run 114 days | form 4448 | MARKET 3.7% | 09:00 median 23.50 | Matchbook 26.00
    comment: Black Cuillin is winless in her last four, with an eighth last time out following three fourths, and a 114-day absence plus a yard 0/23 over the last 14 days make her hard to fancy.
    DATA: model 5.5% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 8 Jun Pontefract Flat 6f Good 4/11; 7 Jul Pontefract Flat 6f Good 4/8; 8 Aug Ayr Flat 6f Good 8/9
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 53, 5 lb below field average; Trainer 0 wins from 23 runs, last 14 days; Last-run finishing speed -3.8% vs that field (faded); Returns from a 114-day break
- Glamorous Wild (hrs_17391093293) | 2yo F | 128lb | OR 58 | draw 9 | jockey Jonny Peate | trainer Mark Loughnane (14d 1/22) | headgear - | last run 27 days | form 647 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 30.00
    comment: Glamorous Wild is winless in her last three, finishing a seventh last time out, a fourth two starts back and a sixth three starts back, though she has run over today's trip and on this going before.
    DATA: model 2.7% | style Unknown | runs in data 3 | last 3: 20 Aug Lingfield Flat 5f Standard 6/8; 7 Sep Wolverhampton Flat 5.1f Standard 4/7; 3 Nov Wolverhampton (AW) Flat 5f Standard 7/8 fig 44
    DATA against: Best recent form figure 44, 10 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Last-run finishing speed -2.3% vs that field (faded)
- Justice Time (hrs_65161446) | 2yo F | 124lb | OR 54 | draw 5 | jockey Joanna Mason | trainer Brian Ellison (14d 1/10) | headgear - | last run 46 days | form 75059 | MARKET 3.4% | 09:00 median 28.50 | Matchbook 28.00
    comment: Off 54 with 124 lb from stall five, a 46-day break leaves fitness a question.
    DATA: model 3.9% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 16 Sep Beverley Flat 5f Good 10/13; 28 Sep Hamilton Flat 5f Soft 5/6; 15 Oct Southwell (AW) Flat 5f Standard 9/12 fig 43
    DATA against: Best recent form figure 43, 10 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)

## 5:00 Wolverhampton (AW) | race_id rac_32306021488 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 6 | 5f21y | going Standard | AW | 11 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - Just Dreaming is the only habitual front-runner and may be allowed an easy lead.
- Gustav Graves (hrs_24698562) | 8yo G | 135lb | OR 55 | draw 6 | jockey Jack Doughty | trainer Derek Shaw (14d 0/1) | headgear - | last run 7 days | form 236853 | MARKET 17.0% | 09:00 median 5.00 | Matchbook 5.60 | CHECK (skip line 4.75)
    comment: The risk is that he is yet to win in his last six starts.
    DATA: model 8.4% | style Held up (led 8% of runs) | runs in data 12 | last 3: 6 Apr Wolverhampton Flat 6.1f Standard 8/9; 27 Oct Wolverhampton (AW) Flat 5f Standard 5/9 fig 51; 23 Nov Wolverhampton (AW) Flat 5f Standard 3/10 fig 53
    DATA for: Best recent form figure 53, 4 lb above field average
    DATA against: Aged 8, older than most of this field
- Outer Edge (hrs_36108660) | 5yo G | 128lb | OR 48 | draw 9 | jockey Gina Mangan | trainer Christopher Mason (14d 0/3) | headgear p | last run 78 days | form -54534 | MARKET 15.8% | 09:00 median 5.50 | Matchbook 5.90
    comment: Outer Edge is consistent without being a winner, finishing fourth last time out and third two starts back, yet he is winless in his last five and returns after 78 days off.
    DATA: model 13.0% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 16 Jul Chepstow Flat 6.1f Good To Firm 5/7; 27 Aug Ffos Las Flat 6f Good 3/6; 13 Sep Bath Flat 5f Good To Soft 4/13
- Kiss Don't Tell (hrs_55700764) | 3yo F | 134lb | OR 54 | draw 5 | jockey Edward Greatrex | trainer Nick Littmoden (14d 0/2) | headgear - | last run 7 days | form -80864 | MARKET 15.8% | 09:00 median 5.50 | Matchbook 5.90
    comment: The risk is a winless run, with nothing better than that fourth in her last five starts.
    DATA: model 14.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 4 Sep Down Royal Flat 5f Good 8/12; 27 Oct Wolverhampton (AW) Flat 5f Standard 6/9 fig 49; 23 Nov Wolverhampton (AW) Flat 5f Standard 4/10 fig 50
- Basholo (hrs_25746112) | 7yo M | 133lb | OR 53 | draw 1 | jockey Zak Wheatley | trainer Tony Culhane & Stella Barclay (14d 1/3) | headgear - | last run 42 days | form 840660 | MARKET 11.2% | 09:00 median 7.50 | Matchbook 8.80
    comment: Winless in her last six, Basholo was unplaced last time out and has been sixth twice since a fourth five starts back, though she has run over today's trip and going before.
    DATA: model 4.8% | style Held up (led 5% of runs) | runs in data 8 | last 3: 27 Apr Wolverhampton Flat 5.1f Standard 6/9; 15 Sep Wolverhampton Flat 5.1f Standard 6/9; 19 Oct Wolverhampton (AW) Flat 5f Standard 10/11 fig 40
    DATA against: Best recent form figure 40, 9 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Kipp Kelly (hrs_39128726) | 5yo G | 128lb | OR 48 | draw 4 | jockey Joanna Mason | trainer Derek Shaw (14d 0/1) | headgear - | last run 27 days | form 832565 | MARKET 9.5% | 09:00 median 9.00 | Matchbook 10.00
    comment: Kipp Kelly is winless in his last six, with a fifth last time out and a sixth before that, so he is hard to fancy, though a second four starts back and a third five back show he can get close.
    DATA: model 6.9% | style Held up (led 4% of runs) | runs in data 10 | last 3: 24 Mar Wolverhampton Flat 5.1f Standard 5/9; 26 Oct Southwell (AW) Flat 5f Standard 6/9 fig 40; 3 Nov Wolverhampton (AW) Flat 5f Standard 5/9 fig 46
    DATA for: Has won at this trip or further
- Alafdhal (hrs_24102288) | 8yo G | 127lb | OR 47 | draw 3 | jockey Callum Shepherd | trainer Phil McEntee (14d 0/3) | headgear v | last run 105 days | form 076567 | MARKET 7.3% | 09:00 median 12.00 | Matchbook 13.00
    comment: Alafdhal has been beaten in each of his last six starts, finishing seventh last time out and a sixth four starts back, though he has run over today's trip and going and sits on a lowly mark of 47. A 105-day absence and a 127 lb burden from draw 3 temper the appeal.
    DATA: model 4.7% | style Held up (led 5% of runs) | runs in data 8 | last 3: 17 Jul Newmarket Flat 7f Good To Firm 5/6; 5 Aug Yarmouth Flat 6f Good To Firm 6/7; 17 Aug Wolverhampton Flat 5.1f Standard 7/9
    DATA against: Returns from a 105-day break; Aged 8, older than most of this field
- Black Cab (hrs_49821674) | 5yo G | 132lb | OR 52 | draw 7 | jockey Luke Morris | trainer Alison Hamilton (14d 0/0) | headgear - | last run 59 days | form -23158 | MARKET 6.3% | 09:00 median 11.00 | Matchbook 18.50
    DATA: model 17.6% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 5 May Wolverhampton Flat 5.1f Standard 1/8; 25 Jul Newcastle Flat 5f Standard To Slow 5/10; 2 Oct Wolverhampton Flat 5.1f Standard 8/11
    DATA for: Has won at this trip or further
- Crypto Quest (hrs_24456215) | 7yo G | 133lb | OR 53 | draw 8 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/19) | headgear - | last run 5 days | form 672040 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 17.50
    comment: Crypto Quest is winless in his last six, with an unplaced effort last time out and just a second four starts back to show, so he is hard to fancy.
    DATA: model 9.1% | style Prominent (led 8% of runs) | runs in data 7 | last 3: 16 Oct Newcastle (AW) Flat 5f Standard 10/10 fig 33; 22 Oct Southwell (AW) Flat 5f Standard 4/11 fig 55; 25 Nov Newcastle (AW) Flat 5f Standard 14/14 fig 20
    DATA for: Best recent form figure 55, 6 lb above field average
- Powernap (hrs_53960263) | 3yo F | 132lb | OR 52 | draw 11 | jockey Jake Dickson(5) | trainer Jessica Bedi (14d 0/9) | headgear t | last run 5 days | form 185498 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 21.00
    comment: Powernap has run over today's trip and on this going, and she's only five days since her last run, so fitness is no concern, though her recent finishes (an eighth last time out, a ninth before) are a worry. A winner six starts back, she runs off an official 52 and gets the nod on her overall profile.
    DATA: model 11.2% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 1 Oct Newcastle Flat 5f Standard 4/9; 16 Oct Newcastle (AW) Flat 5f Standard 9/10 fig 39; 25 Nov Newcastle (AW) Flat 5f Standard 8/14 fig 48
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Just Dreaming (hrs_49143164) | 3yo F | 133lb | OR 53 | draw 2 | jockey Clifford Lee | trainer John Gallagher (14d 0/1) | headgear ht (1st time) | last run 75 days | form -75249 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 25.00
    comment: Just Dreaming is hard to fancy after a ninth last time out and a 75-day absence, and she is yet to win in her last five starts. On the plus side, she has run over today's trip and going, and a second three starts back shows some ability off 133 lb.
    DATA: model 6.6% | style Leader (led 57% of runs) | runs in data 5 | last 3: 12 Aug Salisbury Flat 6f Good To Firm 2/7; 24 Aug Windsor Flat 6.1f Good To Firm 4/5; 16 Sep Sandown Flat 5f Good 9/10
    DATA for: First-time headgear; Pace: may get an uncontested lead
- Neptune Legend (hrs_24907848) | 7yo G | 135lb | OR 55 | draw 10 | jockey Stevie Donohoe | trainer Tony Carroll (14d 2/35) | headgear - | last run 11 days | form 005900 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 42.00
    comment: The main risk is a recent run of unplaced finishes, topped by only a fifth four starts back.
    DATA: model 3.2% | style Held up (led 5% of runs) | runs in data 17 | last 3: 13 Oct Wolverhampton Flat 6.1f Standard 9/12; 29 Oct Bath Flat 5f Soft 12/15 fig 51; 19 Nov Lingfield (AW) Flat 7f Standard 12/13 fig 42
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions

## 5:30 Wolverhampton (AW) | race_id rac_32306492179 | Midnite: Built For 2026 Not 2006 EBF Restricted Novice Stakes (For Horses In Bands C And D) (Div I) (GBB Race)
Flat | Class 5 | 6f20y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 3 of 9 runners.
- Terry O (hrs_63809487) | 2yo G | 130lb | OR 70 | draw 1 | jockey Luke Morris | trainer Jim & Suzi Best (14d 0/3) | headgear - | last run 28 days | form 4532 | MARKET 27.5% | 09:00 median 2.88 | Matchbook 3.40
    DATA: model 37.1% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 18 May Windsor Flat 6.1f Good 5/12; 29 May Brighton Flat 6f Good To Firm 3/5; 2 Nov Chelmsford (AW) Flat 6f Standard 2/12 fig 67
    DATA for: Best recent form figure 67, 23 lb above field average; Good recent finishing positions
- Maktoo (hrs_17390780393) | 2yo C | 133lb | OR - | draw 7 | jockey Jason Watson | trainer Charles Hills (14d 0/4) | headgear - | last run 107 days | form 0 | MARKET 26.7% | 09:00 median 3.00 | Matchbook 3.45
    DATA: model 4.1% | style Unknown | runs in data 1 | last 3: 15 Aug Newbury Flat 7f Good To Firm 12/13
    DATA against: Last-run finishing speed -5.4% vs that field (faded); Returns from a 107-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Seasail (hrs_64621515) | 2yo G | 130lb | OR - | draw 8 | jockey Clifford Lee | trainer Marcus Tregoning (14d 2/5) | headgear - | last run 50 days | form 4 | MARKET 18.1% | 09:00 median 4.50 | Matchbook 5.10
    DATA: model 10.3% | style Unknown | runs in data 1 | last 3: 11 Oct Goodwood Flat 6f Good To Soft 4/8
    DATA for: Trainer 40% wins (2/5), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Issy's Gift (hrs_64555414) | 2yo C | 133lb | OR - | draw 4 | jockey Rose Dawes(3) | trainer Jack Channon (14d 0/9) | headgear - | last run 193 days | form 9 | MARKET 17.6% | 09:00 median 4.50 | Matchbook 5.20
    DATA: model 10.9% | style Unknown | runs in data 1 | last 3: 21 May Chepstow Flat 6.1f Good To Soft 9/12
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 193-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Amorance (hrs_17392203045) | 2yo F | 128lb | OR - | draw 2 | jockey Tom Eaves | trainer James Horton (14d 0/9) | headgear - | last run - days | form - | MARKET 3.5% | 09:00 median 21.00 | Matchbook 36.00
    DATA: model 6.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Mischievous Angel (hrs_17394743793) | 2yo F | 128lb | OR - | draw 3 | jockey Callum Shepherd | trainer Philip McBride (14d 0/1) | headgear - | last run 30 days | form 0 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 50.00
    DATA: model 2.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 31 Oct Newmarket Flat 7f Good To Soft 11/11
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lady Skipworth (hrs_60821012) | 2yo F | 128lb | OR - | draw 5 | jockey Gina Mangan | trainer Dr Richard Newland (14d 2/14) | headgear - | last run 7 days | form 07 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 80.00
    DATA: model 16.8% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 16 May Thirsk Flat 5f Good 11/12; 23 Nov Wolverhampton (AW) Flat 6f Standard 7/12 fig 49
    DATA for: Best recent form figure 49, 5 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Heavenly (hrs_17395450947) | 2yo F | 128lb | OR - | draw 6 | jockey William Cox | trainer J. S. Moore (14d 0/12) | headgear - | last run 12 days | form 0 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 200.00
    DATA: model 7.5% | style Unknown | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 10/11 fig 19
    DATA against: Best recent form figure 19, 25 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Queen Bee For You (hrs_17393462989) | 2yo F | 125lb | OR - | draw 9 | jockey Duran Fentiman | trainer Tony Culhane & Stella Barclay (14d 1/3) | headgear - | last run 24 days | form 79 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 240.00
    DATA: model 3.7% | style Unknown | runs in data 2 | last 3: 8 Oct Ayr Flat 6f Heavy 7/7; 6 Nov Newcastle (AW) Flat 7f Standard 9/10 fig 42
    DATA against: Last-run finishing speed -2.1% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on

## 6:00 Wolverhampton (AW) | race_id rac_32306023425 | Midnite: Built For 2026 Not 2006 EBF Restricted Novice Stakes (For Horses In Bands C And D) (Div II) (GBB Race)
Flat | Class 5 | 6f20y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Platinum Force (hrs_65710841) | 2yo G | 133lb | OR - | draw 7 | jockey Callum Shepherd | trainer Michael Bell (14d 1/4) | headgear - | last run 12 days | form 82 | MARKET 61.0% | 09:00 median 1.36 | Matchbook 1.45
    DATA: model 15.6% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 24 Jun Carlisle Flat 6.9f Good To Firm 8/11; 18 Nov Kempton (AW) Flat 6f Standard / Slow 2/12 fig 58
    DATA for: Best recent form figure 58, 27 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Donna Rumma (hrs_63650398) | 2yo F | 128lb | OR 67 | draw 3 | jockey Joe Leavy | trainer Richard Hannon (14d 3/20) | headgear - | last run 210 days | form 224 | MARKET 27.2% | 09:00 median 2.50 | Matchbook 3.95
    DATA: model 60.4% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 15 Apr Beverley Flat 5f Good To Soft 2/11; 26 Apr Musselburgh Flat 5f Good 2/8; 4 May Beverley Flat 5f Good To Soft 4/5
    DATA for: Good recent finishing positions
    DATA against: Returns from a 210-day break
- Miss Roxie Hart (hrs_17395545860) | 2yo F | 128lb | OR - | draw 6 | jockey Megan Smith(7) | trainer George Boughey (14d 7/28) | headgear - | last run 12 days | form 8 | MARKET 5.0% | 09:00 median 10.00 | Matchbook 38.00
    DATA: model 6.3% | style Unknown | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 8/11 fig 32
    DATA for: Trainer 25% wins (7/28), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- The Rusty Roleex (hrs_17392415817) | 2yo C | 130lb | OR - | draw 2 | jockey Edward Greatrex | trainer J. S. Moore (14d 0/12) | headgear - | last run 48 days | form 07 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 2.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 18 Sep Newbury Flat 6f Good 13/15; 13 Oct Wolverhampton Flat 6.1f Standard 7/8
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Don't Tempt Harry (hrs_17394626977) | 2yo G | 133lb | OR - | draw 9 | jockey George Wood | trainer Adrian Wintle (14d 0/5) | headgear - | last run 12 days | form 09 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 140.00
    DATA: model 4.1% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 29 Oct Bath Flat 8f Soft 11/12 fig 18; 18 Nov Kempton (AW) Flat 6f Standard / Slow 9/12 fig 32
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Sassaturra (hrs_17394798029) | 2yo F | 125lb | OR - | draw 1 | jockey William Cox | trainer J. S. Moore (14d 0/12) | headgear - | last run 11 days | form 08 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 150.00
    DATA: model 2.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 2 Nov Chelmsford (AW) Flat 6f Standard 12/12 fig 27; 19 Nov Lingfield (AW) Flat 7f Standard 8/8 fig 30
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Last-run finishing speed -2.3% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Milkin It (hrs_17395453033) | 2yo F | 125lb | OR - | draw 8 | jockey Finlay Bassett(7) | trainer John Mackie (14d 0/6) | headgear - | last run 14 days | form 0 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 240.00
    DATA: model 4.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 16 Nov Wolverhampton (AW) Flat 6f Standard 13/13 fig 42
    DATA for: Best recent form figure 42, 11 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Banter Inn Court (hrs_64488025) | 2yo G | 130lb | OR 35 | draw 5 | jockey Gina Mangan | trainer Dr Richard Newland (14d 2/14) | headgear - | last run 44 days | form 900 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 3 | last 3: 9 May Leicester Flat 5f Good To Firm 9/10; 23 Jul Southwell Flat 6.1f Standard 11/12; 17 Oct Southwell (AW) Flat 5f Standard 11/12 fig 21
    DATA against: Best recent form figure 21, 10 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Massa Go Go (hrs_17393701836) | 2yo F | 128lb | OR - | draw 4 | jockey William Carson | trainer John O'Shea (14d 1/3) | headgear - | last run 27 days | form 09 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 300.00
    DATA: model 2.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 Oct Leicester Flat 6f Good To Soft 12/12; 3 Nov Wolverhampton (AW) Flat 7f Standard 9/11 fig 0
    DATA against: Best recent form figure 0, 31 lb below field average; Last-run finishing speed -5.7% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here

## 6:30 Wolverhampton (AW) | race_id rac_32306025362 | AWC Finals Day At Newcastle 26th March Fillies' Handicap Stakes
Flat | Class 5 | 6f20y | going Standard | AW | 10 runners | rating band 0-75 | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Addarella, Overbudget, Slot). A contested lead should set things up for horses coming from behind.
- Izzy Fast (hrs_57439270) | 4yo F | 133lb | OR 73 | draw 3 | jockey Kevin Stott | trainer Philip McBride (14d 0/1) | headgear - | last run 30 days | form 972515 | MARKET 29.1% | 09:00 median 3.00 | Matchbook 3.10 | CHECK (skip line 2.85)
    comment: Izzy Fast has a winner two starts back and a second four starts back in her recent form, and she has run over today's trip and on this going before.
    DATA: model 13.8% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 15 Jul Yarmouth Flat 7f Good To Firm 5/6; 12 Oct Yarmouth Flat 6f Good To Soft 1/13; 31 Oct Newmarket Flat 6f Good To Soft 5/10 fig 75
    DATA for: Best recent form figure 75, 10 lb above field average; Has won at this trip or further
- Dream Vega (hrs_64072302) | 3yo F | 135lb | OR 75 | draw 9 | jockey Ashley Lewis(3) | trainer Ed Walker (14d 2/27) | headgear - | last run 30 days | form 42170 | MARKET 13.9% | 09:00 median 6.00 | Matchbook 6.80
    comment: Dream Vega has slipped since winning three starts back, finishing a seventh two runs ago and unplaced last time out, which makes her hard to fancy off 135 lb from draw 9.
    DATA: model 12.9% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 11 Jul Chester Flat 7f Good 1/7; 11 Sep Sandown Flat 7f Good To Soft 7/7; 31 Oct Newmarket Flat 7f Good To Soft 13/16 fig 62
    DATA for: Has won at this trip or further
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights)
- Slot (hrs_56127722) | 3yo F | 125lb | OR 65 | draw 7 | jockey Cam Hardie | trainer Antony Brittain (14d 2/18) | headgear - | last run 13 days | form 442275 | MARKET 12.4% | 09:00 median 6.50 | Matchbook 8.00
    comment: Slot is yet to win in her last six starts, though two seconds three and four starts back show she can get involved, and she has run over today's trip and going before.
    DATA: model 11.0% | style Leader (led 23% of runs) | runs in data 7 | last 3: 17 Jul Nottingham Flat 6.1f Good To Firm 2/7; 24 Jul York Flat 5.4f Good To Firm 7/12; 17 Nov Southwell (AW) Flat 6f Standard 5/13 fig 66
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 65, 6 lb below field average; Pace: likely to be taken on for the lead
- Overbudget (hrs_50434517) | 3yo F | 125lb | OR 65 | draw 1 | jockey Jude Maher(7) | trainer Michael Appleby (14d 2/26) | headgear p | last run 4 days | form 981133 | MARKET 10.2% | 09:00 median 8.00 | Matchbook 9.60
    comment: Overbudget arrives in decent heart, a third last time out, another third two starts back and a winner three starts back, and she has run over today's trip and going.
    DATA: model 12.8% | style Leader (led 38% of runs) | runs in data 11 | last 3: 6 Oct Southwell Flat 6.1f Standard 1/10; 26 Oct Southwell (AW) Flat 6f Standard 3/8 fig 69; 26 Nov Chelmsford (AW) Flat 7f Standard 3/6 fig 61
    DATA for: Best recent form figure 69, 4 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 65, 6 lb below field average; Pace: likely to be taken on for the lead
- Bami (hrs_57686916) | 3yo F | 135lb | OR 75 | draw 2 | jockey William Carson | trainer Tony Carroll (14d 2/35) | headgear - | last run 69 days | form 14-129 | MARKET 8.4% | 09:00 median 9.00 | Matchbook 12.50
    comment: The risk is a ninth last time out and a 69-day absence.
    DATA: model 16.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 23 Jun Newbury Flat 7f Good To Firm 1/12; 21 Aug Newmarket Flat 7f Good To Firm 2/7; 22 Sep Southwell Flat 7.1f Standard 9/12
    DATA for: Has won at this trip or further; Good recent finishing positions
- Bear Rock (hrs_41877598) | 5yo M | 129lb | OR 69 | draw 5 | jockey Faye McManoman | trainer Michael Mullineaux (14d 0/0) | headgear - | last run 26 days | form 2-1046 | MARKET 6.8% | 09:00 median 13.00 | Matchbook 13.50
    comment: Bear Rock was sixth last time out and a fourth two starts back, so the recent trend is the wrong way, and her win came four starts back.
    DATA: model 5.2% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 27 Feb Lingfield Flat 7f Standard 10/11; 11 Mar Newcastle Flat 7.1f Standard 4/5; 4 Nov Nottingham Flat 5f Soft 6/10 fig 60
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Best recent form figure 60, 5 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Fair Y Isle (hrs_58316370) | 3yo F | 130lb | OR 70 | draw 8 | jockey Joe Leavy | trainer James Evans (14d 0/2) | headgear - | last run 25 days | form 3-1288 | MARKET 6.8% | 09:00 median 10.00 | Matchbook 17.00
    comment: Fair Y Isle arrives on the back of two eighths, though she won four starts back and was a second three starts back, and she has run over today's trip and going before. Carrying 130 lb from draw 8 after 25 days off, she needs a rebound to make an impact.
    DATA: model 9.1% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 26 Mar Southwell Flat 6.1f Standard 2/7; 8 May Ascot Flat 6f Good 8/19; 5 Nov Southwell (AW) Flat 6f Standard 8/9 fig 57
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 57, 8 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights)
- Addarella (hrs_43418081) | 4yo F | 130lb | OR 70 | draw 6 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/19) | headgear - | last run 178 days | form 287458 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 21.00
    comment: Addarella is winless in her last six, with an eighth last time out and a second six starts back the best of it, and she returns after 178 days off.
    DATA: model 3.4% | style Prominent (led 43% of runs) | runs in data 8 | last 3: 15 Apr Southwell Flat 6.1f Standard 4/8; 29 Apr Bath Flat 5.7f Firm 5/6; 5 Jun Goodwood Flat 6f Good To Soft 8/10
    DATA for: Has won at this trip or further
    DATA against: Returns from a 178-day break
- Woolisle (hrs_54059663) | 3yo F | 131lb | OR 71 | draw 10 | jockey George Wood | trainer Heather Main (14d 0/3) | headgear - | last run 35 days | form 1-2487 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 23.00
    comment: The risk is her form since, a fourth three starts back followed by an eighth and a seventh last time out, after 35 days off.
    DATA: model 7.6% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 8 Jun Windsor Flat 6.1f Good To Soft 4/10; 16 Oct Haydock Flat 5f Heavy 8/14 fig 63; 26 Oct Leicester Flat 5f Soft 7/7 fig 41
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights)
- Moonlight Mirage (hrs_55794963) | 3yo F | 135lb | OR 75 | draw 4 | jockey Laura Pearson | trainer David Loughnane (14d 3/13) | headgear - | last run 11 days | form 663-85 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 42.00
    comment: The risk is that she is winless in her last five starts, carrying 135 lb from draw 4.
    DATA: model 7.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 15 Apr Southwell Flat 6.1f Standard 8/8; 19 Nov Lingfield (AW) Flat 6f Standard 5/5 fig 65
    DATA for: Trainer 23% wins (3/13), last 14 days; Pace: a contested lead should suit its hold-up style
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on; Course: hold-up horses have won 0.7× their fair share at 6f here

## 7:00 Wolverhampton (AW) | race_id rac_32306027299 | Make The Move To Midnite Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 2m120y | going Standard | AW | 6 runners | rating band 0-85 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Hello Friend (hrs_64460235) | 3yo F | 132lb | OR 80 | draw 5 | jockey Clifford Lee | trainer K. R. Burke (14d 1/13) | headgear - | last run 26 days | form 242522 | MARKET 35.9% | 09:00 median 2.50 | Matchbook 2.58
    comment: Hello Friend has finished second in three of her last four starts, including last time out, and returns after 26 days having run over today's trip and going before. Yet to win in her last six, she is the clear risk, and carries 132 lb.
    DATA: model 16.5% | style Held up (led 4% of runs) | runs in data 7 | last 3: 18 Sep Newbury Flat 12f Good 5/8; 7 Oct Nottingham Flat 14f Good To Soft 2/7; 4 Nov Nottingham Flat 16f Soft 2/13 fig 80
    DATA for: Last-run finishing speed +9.6% vs that field (finished strongly); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Affettuoso (hrs_58033535) | 3yo G | 136lb | OR 84 | draw 4 | jockey Kevin Stott | trainer David O'Meara (14d 1/14) | headgear - | last run 55 days | form 52-515 | MARKET 20.6% | 09:00 median 4.00 | Matchbook 4.90
    comment: Affettuoso was a fifth last time out and has been off for 55 days, which makes him hard to fancy, though he has won once in his last five and has run on today's going before.
    DATA: model 26.4% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 9 Jun Carlisle Flat 9f Good To Soft 5/12; 12 Sep Lingfield Flat 12f Standard 1/5; 6 Oct Southwell Flat 12.1f Standard 5/6
- Without Compromise (hrs_47807319) | 5yo G | 138lb | OR 80 | draw 6 | jockey Cam Hardie | trainer Antony Brittain (14d 2/18) | headgear tp | last run 13 days | form 267411 | MARKET 18.4% | 09:00 median 4.50 | Matchbook 5.40
    comment: Without Compromise arrives in cracking nick, a winner last time out and again two starts back, and he's fresh from a 13-day turnaround with experience of today's going.
    DATA: model 14.7% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 6 Oct Southwell Flat 12.1f Standard 4/6; 5 Nov Southwell (AW) Flat 12f Standard 1/9 fig 81; 17 Nov Southwell (AW) Flat 12f Standard 1/11 fig 90
    DATA for: Best recent form figure 90, 11 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Last-run finishing speed +5.5% vs that field (finished strongly); Good recent finishing positions
- Gemmari (hrs_45475591) | 4yo G | 129lb | OR 71 | draw 2 | jockey Joe Leavy | trainer Richard Hannon (14d 3/20) | headgear - | last run 28 days | form 750823 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.40
    comment: He has run over today's trip and going, and 28 days since his last run is no concern.
    DATA: model 7.6% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 18 Sep Newbury Flat 10f Good 8/8; 7 Oct Kempton Flat 16f Standard To Slow 2/9; 2 Nov Chelmsford (AW) Flat 13.5f Standard 3/6 fig 66
    DATA for: Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 66, 13 lb below field average; Official rating 71, 9 lb below field average
- Highwind (hrs_33375090) | 6yo G | 141lb | OR 83 | draw 1 | jockey Luke Morris | trainer Katie Scott (14d 0/7) | headgear p | last run 51 days | form -64530 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.50
    DATA: model 16.0% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 31 Jul Goodwood Flat 20.6f Good To Firm 5/15; 16 Sep Clonmel Flat 16.8f Yielding 3/11; 10 Oct Newmarket Flat 18f Good 26/29
    DATA against: Last-run finishing speed -4.4% vs that field (faded)
- Beauld As Brass (hrs_31117828) | 6yo G | 141lb | OR 83 | draw 3 | jockey Callum Shepherd | trainer George Baker (14d 1/6) | headgear t | last run 462 days | form 30186- | MARKET 5.5% | 09:00 median 15.00 | Matchbook 18.50
    comment: The big risk is a 462-day absence, with a sixth and an eighth in his last two runs.
    DATA: model 18.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 462-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 7:30 Wolverhampton (AW) | race_id rac_32306029236 | AWC Season 14 Has Begun Handicap Stakes
Flat | Class 6 | 1m142y | going Standard | AW | 13 runners | rating band 0-55 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Teggy Lasso (hrs_44939573) | 4yo G | 133lb | OR 53 | draw 2 | jockey Jason Watson | trainer Michael Appleby (14d 2/26) | headgear ht (1st time) | last run 6 days | form 534455 | MARKET 17.9% | 09:00 median 4.00 | Matchbook 5.40 | CHECK (skip line 3.80)
    comment: Teggy Lasso has finished fifth in his last two outings, and a third five starts back is his best recent finish, so he is yet to win in recent form.
    DATA: model 14.4% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 20 Apr Newcastle Flat 8f Standard 4/14; 7 Nov Southwell (AW) Flat 7f Standard 5/12 fig 53; 24 Nov Lingfield (AW) Flat 7f Standard 5/11 fig 47
    DATA for: First-time headgear
- Beaming Light (hrs_37489732) | 6yo G | 131lb | OR 51 | draw 7 | jockey Jack Doughty | trainer David Loughnane (14d 3/13) | headgear - | last run 95 days | form 560473 | MARKET 12.8% | 09:00 median 6.50 | Matchbook 6.80
    comment: Beaming Light showed signs of life with a third last time out, and he has run over today's trip and going, but he is yet to win in his last six starts and returns after 95 days off.
    DATA: model 5.8% | style Held up (led 3% of runs) | runs in data 11 | last 3: 14 Jul Wolverhampton Flat 7.2f Standard 4/9; 30 Jul Wolverhampton Flat 7.2f Standard 7/12; 27 Aug Southwell Flat 7.1f Standard 3/10
    DATA for: Trainer 23% wins (3/13), last 14 days; Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Returns from a 95-day break; Pace: steady gallop likely, hard to come from off the pace
- Borderline Madness (hrs_44384508) | 4yo F | 135lb | OR 55 | draw 9 | jockey Shane Gray | trainer William Stone (14d 1/4) | headgear p | last run 10 days | form 106552 | MARKET 11.6% | 09:00 median 6.00 | Matchbook 8.80
    comment: Borderline Madness bounces in off a second last time out and only ten days' rest, though that came after a fifth, a fifth and a sixth before it, and her lone win was six starts back.
    DATA: model 14.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 12 Sep Lingfield Flat 8f Standard 5/8; 10 Oct Southwell Flat 8.1f Standard 5/12; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 2/13 fig 60
    DATA for: Best recent form figure 60, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Mythical Isle (hrs_45095134) | 4yo G | 132lb | OR 52 | draw 10 | jockey Rhys Elliott(5) | trainer Patrick Morris (14d 0/14) | headgear - | last run 30 days | form 756232 | MARKET 9.7% | 09:00 median 8.00 | Matchbook 9.60
    comment: Mythical Isle arrives in decent heart, a second last time out and a third two starts back, and he has run over today's trip and going before, though he is winless in his last six and returns after 30 days off.
    DATA: model 8.4% | style Held up (led 3% of runs) | runs in data 12 | last 3: 29 Sep Wolverhampton Flat 8.6f Standard 2/8; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 3/11 fig 50; 31 Oct Southwell (AW) Flat 8f Standard 2/14 fig 58
    DATA for: Best recent form figure 58, 4 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- King David (hrs_36207430) | 5yo G | 131lb | OR 51 | draw 11 | jockey Clifford Lee | trainer Gay Kelleway (14d 0/5) | headgear - | last run 10 days | form 225034 | MARKET 9.2% | 09:00 median 8.50 | Matchbook 9.80
    comment: King David arrives fit after a run 10 days ago, a fourth last time out, and a third two starts back, and he has run over today's distance and going before.
    DATA: model 8.7% | style Held up (led 4% of runs) | runs in data 16 | last 3: 6 Oct Brighton Flat 7f Good To Firm 10/10; 3 Nov Wolverhampton (AW) Flat 7f Standard 3/10 fig 50; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 4/13 fig 51
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Cloch Nua (hrs_26649840) | 7yo G | 133lb | OR 53 | draw 5 | jockey Zak Wheatley | trainer Tony Culhane & Stella Barclay (14d 1/3) | headgear - | last run 24 days | form 636634 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 13.00
    comment: Cloch Nua is consistent without being able to land a blow, finishing fourth last time out and third two starts back, and he has run over today's trip and going before.
    DATA: model 7.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 15 Sep Wolverhampton Flat 8.6f Standard 6/12; 17 Oct Southwell (AW) Flat 8f Standard 3/11 fig 54; 6 Nov Newcastle (AW) Flat 8f Standard 4/14 fig 52
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Aged 7, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Merapi (hrs_53960305) | 4yo F | 134lb | OR 54 | draw 6 | jockey Luke Morris | trainer Michael Keady (14d 1/4) | headgear v | last run 8 days | form 226487 | MARKET 6.8% | 09:00 median 10.00 | Matchbook 15.50
    comment: Merapi has been quick back out after eight days and has run over today's trip and going before, with a pair of seconds five and six starts back.
    DATA: model 11.1% | style Held up (led 8% of runs) | runs in data 9 | last 3: 8 Sep Leicester Flat 10f Good To Soft 4/9; 12 Oct Yarmouth Flat 8f Good To Soft 8/12; 22 Nov Lingfield (AW) Flat 10f Standard 7/12 fig 49
    DATA against: Best recent form figure 49, 5 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Cy Twombly (hrs_45887639) | 4yo G | 131lb | OR 51 | draw 3 | jockey Callum Hutchinson | trainer John Mackie (14d 0/6) | headgear b | last run 30 days | form 988373 | MARKET 6.2% | 09:00 median 12.50 | Matchbook 14.50
    comment: Cy Twombly is winless in his last six, though a third last time out and another third three starts back show some sparks, and he has run over today's trip and going.
    DATA: model 5.6% | style Held up (led 3% of runs) | runs in data 12 | last 3: 29 Sep Wolverhampton Flat 8.6f Standard 3/8; 10 Oct Southwell Flat 8.1f Standard 7/12; 31 Oct Southwell (AW) Flat 8f Standard 3/14 fig 56
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Mooretown Lad (hrs_37367946) | 6yo G | 130lb | OR 50 | draw 8 | jockey George Wood | trainer Adrian Wintle (14d 0/5) | headgear - | last run 42 days | form 727502 | MARKET 5.3% | 09:00 median 11.00 | Matchbook 24.00
    comment: Mooretown Lad was second last time out but is yet to win in his last six starts, with a seventh and an unplaced run in the mix, and 42 days off makes him hard to fancy.
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 28 Jul Ffos Las Flat 8f Good 5/7; 12 Sep Bath Flat 8f Good 10/14; 19 Oct Bath Flat 8f Good To Soft 2/14 fig 57
    DATA for: Recent figures 7 lb above its current mark (looks well handicapped); Last-run finishing speed +4.0% vs that field (finished strongly)
- Big Alex Walmsley (hrs_46697784) | 4yo G | 132lb | OR 52 | draw 12 | jockey Darragh Keenan | trainer Mrs Ilka Gansera-Leveque (14d 0/0) | headgear tp (1st time) | last run 53 days | form 335440 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 19.00
    comment: Big Alex Walmsley has been consistent without a win, with a third six starts back and a third five starts back, then two fourths, and he has run over today's trip and going.
    DATA: model 5.6% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 30 Aug Yarmouth Flat 8f Good To Soft 4/5; 26 Sep Southwell Flat 8.1f Standard 4/14; 8 Oct Southwell Flat 8.1f Standard 11/12
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -4.7% vs that field (faded)
- Mbappe (hrs_35596540) | 5yo G | 131lb | OR 51 | draw 1 | jockey Jonny Peate | trainer Mark Loughnane (14d 1/22) | headgear - | last run 54 days | form 765704 | MARKET 4.5% | 09:00 median 13.00 | Matchbook 27.00
    comment: Mbappe is winless in his last six, with a fourth last time out the best of a run of sevenths, a fifth and a sixth, and he returns after 54 days with the yard out of form at 1/22.
    DATA: model 4.9% | style Midfield (led 8% of runs) | runs in data 9 | last 3: 2 Sep Bath Flat 8f Good 7/11; 14 Sep Kempton Flat 8f Standard To Slow 10/10; 7 Oct Kempton Flat 8f Standard To Slow 4/13
    DATA for: Has won at this trip or further
- Knightmare (hrs_42846727) | 4yo G | 130lb | OR 50 | draw 4 | jockey Alexandra McDonnell(7) | trainer David Evans (14d 0/10) | headgear b | last run 37 days | form 125558 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 40.00
    comment: The risk is form that has tailed off, with an eighth last time out after three fifths.
    DATA: model 4.1% | style Midfield (led 3% of runs) | runs in data 20 | last 3: 14 Sep Kempton Flat 8f Standard To Slow 5/10; 29 Sep Wolverhampton Flat 8.6f Standard 5/8; 24 Oct Southwell (AW) Flat 8f Standard 8/13 fig 46
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 46, 8 lb below field average; Trainer 0 wins from 10 runs, last 14 days
- Rogue Officer (hrs_39960746) | 4yo G | 130lb | OR 50 | draw 13 | jockey Cam Hardie | trainer Antony Brittain (14d 2/18) | headgear h | last run 60 days | form 006258 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 90.00
    comment: A second three starts back and experience of today's trip and going are the positives, though 130 lb from stall 13 is a tall order.
    DATA: model 4.9% | style Held up (led 4% of runs) | runs in data 7 | last 3: 26 Aug Wolverhampton Flat 8.6f Standard 2/12; 15 Sep Wolverhampton Flat 8.6f Standard 5/12; 1 Oct Newcastle Flat 8f Standard 8/8
    DATA against: Pace: steady gallop likely, hard to come from off the pace

## 8:00 Wolverhampton (AW) | race_id rac_32306031173 | Midnite Built Different Handicap Stakes
Flat | Class 6 | 1m1f104y | going Standard | AW | 12 runners | rating band 0-60 | age 3yo
DATA pace: Lone leader - Carwyn is the only habitual front-runner and may be allowed an easy lead.
- Gallant Pioneer (hrs_66160934) | 3yo G | 135lb | OR 60 | draw 6 | jockey Joe Leavy | trainer Charlie Pike (14d 0/7) | headgear - | last run 62 days | form 5657 | MARKET 19.1% | 09:00 median 4.33 | Matchbook 4.50 | CHECK (skip line 4.11)
    DATA: model 11.1% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 23 Jul Southwell Flat 7.1f Standard 6/12; 17 Aug Lingfield Flat 8f Standard 5/10; 29 Sep Bath Flat 10.2f Good To Firm 7/10
    DATA for: Official rating 60, 11 lb above field average
    DATA against: Carries 9 lb more than average
- Clarissa Eclipse (hrs_62516580) | 3yo F | 128lb | OR 53 | draw 3 | jockey Luke Morris | trainer David Simcock (14d 3/12) | headgear - | last run 28 days | form 4604 | MARKET 17.2% | 09:00 median 4.33 | Matchbook 5.40
    comment: Clarissa Eclipse was a fourth last time out after 28 days off, and she has run over today's trip and going, but she is winless in her last four and was only sixth three starts back. Carrying 128 lb from stall 3, she looks a midfield type.
    DATA: model 6.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 22 May Bath Flat 10.2f Good To Firm 6/7; 15 Jun Windsor Flat 10f Good To Firm 13/13; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 4/12 fig 53
    DATA for: Best recent form figure 53, 9 lb above field average; Trainer 25% wins (3/12), last 14 days
- Ragaire (hrs_63810292) | 3yo G | 122lb | OR 47 | draw 10 | jockey Harry Vigors(5) | trainer Ollie Sangster (14d 1/16) | headgear p (1st time) | last run 46 days | form 009082 | MARKET 16.4% | 09:00 median 4.50 | Matchbook 5.90
    comment: That latest effort and previous experience on today's going count for something, but 46 days off and 122 lb from stall 10 leave plenty to prove.
    DATA: model 7.4% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 13 Aug Windsor Flat 6.1f Good To Firm 11/11; 25 Aug Lingfield Flat 7f Standard 8/8; 15 Oct Southwell (AW) Flat 8f Standard 2/14 fig 48
    DATA for: Best recent form figure 48, 4 lb above field average; Last-run finishing speed +3.6% vs that field (finished strongly); First-time headgear
- Musashi (hrs_57718038) | 3yo G | 135lb | OR 60 | draw 2 | jockey Tom Eaves | trainer David Evans (14d 0/10) | headgear v | last run 25 days | form 220590 | MARKET 11.6% | 09:00 median 6.00 | Matchbook 8.80
    comment: Musashi bounced between seconds five and six starts back and has run over today's going, while 25 days off suggests he's fresh.
    DATA: model 9.3% | style Held up (led 3% of runs) | runs in data 6 | last 3: 3 Sep Salisbury Flat 8f Good To Soft 5/8; 14 Sep Kempton Flat 8f Standard To Slow 9/10; 5 Nov Chelmsford (AW) Flat 7.5f Standard 10/11 fig 46
    DATA for: Official rating 60, 11 lb above field average
    DATA against: Recent figures 14 lb below its current mark (looks high in the weights); Trainer 0 wins from 10 runs, last 14 days; Carries 9 lb more than average
- Parole Officer (hrs_49141393) | 3yo G | 122lb | OR 47 | draw 12 | jockey Joanna Mason | trainer Ewan Whillans (14d 1/11) | headgear tp | last run 26 days | form 065057 | MARKET 8.6% | 09:00 median 9.50 | Matchbook 10.50
    comment: Parole Officer is yet to win in his last six, finishing seventh last time out and a fifth two starts back, though he has run over today's trip and going and comes here fit after 26 days off.
    DATA: model 11.0% | style Held up (led 3% of runs) | runs in data 8 | last 3: 19 Sep Newcastle Flat 10.2f Standard 10/11; 26 Oct Redcar Flat 10f Heavy 5/14 fig 40; 4 Nov Musselburgh Flat 12.5f Soft 7/11 fig 35
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- Carwyn (hrs_54149872) | 3yo G | 124lb | OR 49 | draw 9 | jockey Donagh Murphy(5) | trainer Patrick Morris (14d 0/14) | headgear p | last run 9 days | form 907060 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 12.50
    comment: He has run over today's trip and on this going, though he's yet to win in his last six starts.
    DATA: model 9.2% | style Prominent (led 43% of runs) | runs in data 8 | last 3: 25 Sep Newcastle Flat 10.2f Standard 12/14; 2 Nov Wolverhampton (AW) Flat 8.5f Standard 6/8 fig 47; 21 Nov Newcastle (AW) Flat 8f Standard 12/13 fig 39
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Poor recent finishing positions
- Fenay Bridge (hrs_61943399) | 3yo F | 121lb | OR 46 | draw 8 | jockey Kieran O'Neill | trainer Ivan Furtado (14d 0/14) | headgear - | last run 63 days | form 74083 | MARKET 5.8% | 09:00 median 11.00 | Matchbook 19.00
    comment: Fenay Bridge is winless in her last five and a long way back in the pecking order, though a third last time out is her best recent effort, and she has run over today's trip and going.
    DATA: model 7.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 26 Mar Chelmsford Flat 6f Standard 10/11; 7 Sep Wolverhampton Flat 8.6f Standard 8/12; 28 Sep Wolverhampton Flat 8.6f Standard 3/12
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Marveling (hrs_56127715) | 3yo F | 122lb | OR 47 | draw 1 | jockey Alexandra Egan(5) | trainer James Evans (14d 0/2) | headgear p (1st time) | last run 62 days | form 645677 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 21.00
    comment: A 62-day break and a winless run hold her back from drawing in stall 1 with much confidence.
    DATA: model 10.4% | style Held up (led 5% of runs) | runs in data 6 | last 3: 12 Jun Goodwood Flat 9.9f Soft 6/7; 7 Sep Wolverhampton Flat 8.6f Standard 7/12; 29 Sep Wolverhampton Flat 9.5f Standard 7/13
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions
- Ten Sixty Six (hrs_55392834) | 3yo F | 123lb | OR 48 | draw 5 | jockey Mark Winn | trainer David O'Meara (14d 1/14) | headgear - | last run 35 days | form 652499 | MARKET 3.5% | 09:00 median 19.00 | Matchbook 32.00
    comment: Ten Sixty Six has run over today's trip and going, and a second four starts back shows she can go close, but she's finished ninth in her last two outings and is yet to win in her last six.
    DATA: model 12.8% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 19 Sep Newcastle Flat 12.4f Standard 4/11; 2 Oct Wolverhampton Flat 12.2f Standard 9/10; 26 Oct Redcar Flat 10f Heavy 9/14 fig 21
    DATA against: Best recent form figure 21, 23 lb below field average; Recent figures 27 lb below its current mark (looks high in the weights)
- Katalyst (hrs_54027176) | 3yo F | 133lb | OR 58 | draw 7 | jockey Ryan Kavanagh(3) | trainer William Muir & Chris Grassick (14d 0/8) | headgear b | last run 26 days | form 791770 | MARKET 2.7% | 09:00 median 23.00 | Matchbook 44.00
    comment: The risk is a fade in form, as she was unplaced last time out and a seventh two starts back, while carrying 133 lb from draw 7.
    DATA: model 11.9% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 5 Oct Kempton Flat 11f Standard To Slow 7/9; 26 Oct Kempton (AW) Flat 11f Standard / Slow 7/10 fig 51; 4 Nov Kempton (AW) Flat 12f Standard / Slow 12/14 fig 30
    DATA for: Best recent form figure 51, 7 lb above field average; Official rating 58, 9 lb above field average; Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -3.5% vs that field (faded); Poor recent finishing positions; Carries 7 lb more than average
- Coilltedudeisback (hrs_7000000273) | 3yo G | 121lb | OR 37 | draw 11 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 1/12) | headgear - | last run 76 days | form 030 | MARKET 2.4% | 09:00 median 23.00 | Matchbook 60.00
    comment: Coilltedudeisback is hard to fancy, unplaced last time out 76 days ago and winless in his last three, with a third two starts back his only bright spot.
    DATA: model 1.4% | style Unknown | runs in data 3 | last 3: 14 Jul Wolverhampton Flat 6.1f Standard 10/10; 22 Jul Lingfield Flat 6f Good To Firm 3/3; 15 Sep Wolverhampton Flat 6.1f Standard 10/12
    DATA against: Official rating 37, 12 lb below field average
- Miss Gold (hrs_55700883) | 3yo F | 121lb | OR 37 | draw 4 | jockey Olivia Haines(7) | trainer David Flood (14d 0/4) | headgear t | last run 56 days | form 099889 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 240.00
    comment: Miss Gold has finished ninth last time out, and a ninth five starts back, so she is winless in her last six and hard to fancy after a 56-day break.
    DATA: model 1.9% | style Midfield (led 8% of runs) | runs in data 6 | last 3: 12 Aug Ffos Las Flat 5f Good 8/8; 27 Sep Ffos Las Flat 6f Soft 8/11; 5 Oct Kempton Flat 7f Standard To Slow 9/10
    DATA against: Official rating 37, 12 lb below field average; Poor recent finishing positions

## 8:30 Wolverhampton (AW) | race_id rac_32306033110 | Midnite Aint Your Grandads Bookie Handicap Stakes
Flat | Class 6 | 1m1f104y | going Standard | AW | 13 runners | rating band 0-55 | age 4yo+
DATA pace: Even - Two likely leaders (Louie The Legend, Shielas Well). A fair, even gallop is most likely.
- Montpellier Green (hrs_39960333) | 4yo G | 129lb | OR 49 | draw 10 | jockey Edward Greatrex | trainer Ian Williams (14d 3/34) | headgear p | last run 7 days | form 0-8565 | MARKET 29.9% | 09:00 median 2.50 | Matchbook 3.05
    comment: Montpellier Green is winless in his last five, with a fifth last time out, a sixth, a fifth and an eighth before that, though he has run over today's going and is back quickly after seven days.
    DATA: model 17.1% | style Held up (led 5% of runs) | runs in data 4 | last 3: 2 Oct Wolverhampton Flat 6.1f Standard 5/10; 6 Nov Newcastle (AW) Flat 6f Standard 6/14 fig 49; 23 Nov Wolverhampton (AW) Flat 7f Standard 5/11 fig 47
    DATA for: Best recent form figure 49, 5 lb above field average
- Arlecchino's Rex (hrs_41565062) | 4yo G | 130lb | OR 50 | draw 5 | jockey Jason Watson | trainer Mark Usher (14d 2/9) | headgear h | last run 27 days | form 771375 | MARKET 14.6% | 09:00 median 5.50 | Matchbook 5.90
    comment: Arlecchino's Rex was fifth last time out and has finished seventh in three of his last six, so he is hard to fancy, though he did win four starts back and has run over today's trip and going.
    DATA: model 7.5% | style Midfield (led 23% of runs) | runs in data 15 | last 3: 21 Sep Wolverhampton Flat 12.2f Standard 3/9; 2 Oct Wolverhampton Flat 12.2f Standard 7/10; 3 Nov Wolverhampton (AW) Flat 12f Standard 5/11 fig 52
    DATA for: Best recent form figure 52, 8 lb above field average; Trainer 22% wins (2/9), last 14 days; Last-run finishing speed +3.2% vs that field (finished strongly); Has won at this trip or further
- Squiffy (hrs_59116806) | 4yo F | 135lb | OR 55 | draw 4 | jockey Luke Morris | trainer Heather Main (14d 0/3) | headgear - | last run 42 days | form 1-4065 | MARKET 11.9% | 09:00 median 7.00 | Matchbook 7.00
    comment: The main risk is a drifting profile, a sixth two starts back then a fifth last time out, and 42 days off.
    DATA: model 8.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 14 Sep Windsor Flat 8.1f Good To Soft 11/12; 30 Sep Kempton Flat 8f Standard To Slow 6/11; 19 Oct Bath Flat 8f Good To Soft 5/14 fig 58
    DATA for: Best recent form figure 58, 14 lb above field average
- Louie The Legend (hrs_42554225) | 4yo G | 135lb | OR 55 | draw 7 | jockey Gina Mangan | trainer Shaun Lycett (14d 0/1) | headgear - | last run 138 days | form 20-099 | MARKET 7.3% | 09:00 median 10.00 | Matchbook 13.50
    comment: He is winless in recent starts and has been off 138 days, but his official 55 looks workable from draw 7.
    DATA: model 5.5% | style Leader (led 23% of runs) | runs in data 9 | last 3: 20 May Warwick Hurdle 16f Good 6/8; 15 Jun Chepstow Flat 10f Good 9/9; 15 Jul Uttoxeter Hurdle 15.8f Good 9/12
    DATA against: Last-run finishing speed -3.8% vs that field (faded); Poor recent finishing positions; Returns from a 138-day break
- Shielas Well (hrs_42163240) | 4yo F | 128lb | OR 48 | draw 13 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 3/34) | headgear p | last run 8 days | form 433006 | MARKET 6.3% | 09:00 median 12.00 | Matchbook 14.50
    comment: Shielas Well has been winless in her last six, though a third four starts back and another five back show she can hit the frame, and she has run over today's trip and going. Back quickly after eight days, she's sixth last time and carries 128 lb from stall 13.
    DATA: model 6.7% | style Leader (led 43% of runs) | runs in data 8 | last 3: 28 Oct Kempton (AW) Flat 6f Standard / Slow 10/11 fig 41; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 10/13 fig 31; 22 Nov Lingfield (AW) Flat 10f Standard 6/12 fig 45
    DATA against: Poor recent finishing positions
- Moon Over The Sea (hrs_26692701) | 7yo G | 134lb | OR 54 | draw 6 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 2/35) | headgear - | last run 182 days | form 311224 | MARKET 6.2% | 09:00 median 10.00 | Matchbook 18.00
    comment: Consistent in recent form with a fourth last time out, a second two starts back and another second three starts back, plus a pair of wins before that, and he has run over today's trip and going.
    DATA: model 11.3% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 13 May Bath Flat 11.6f Firm 2/6; 25 May Leicester Flat 11.8f Good To Firm 2/7; 1 Jun Windsor Flat 11.4f Good To Firm 4/10
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 182-day break
- Gert Lush (hrs_18762219) | 9yo M | 129lb | OR 49 | draw 11 | jockey Joe Leavy | trainer Roger Teal (14d 0/11) | headgear - | last run 78 days | form 283225 | MARKET 5.8% | 09:00 median 9.50 | Matchbook 23.00
    comment: Gert Lush is yet to win in her last six, but a fifth last time out follows a second two starts back and another second three starts back, so she is regularly in the money.
    DATA: model 13.2% | style Held up (led 4% of runs) | runs in data 7 | last 3: 4 Aug Lingfield Flat 9f Standard 2/6; 21 Aug Ffos Las Flat 10f Good 2/10; 13 Sep Bath Flat 10.2f Good To Soft 5/12
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Aged 9, older than most of this field
- City Escape (hrs_19035996) | 9yo M | 130lb | OR 50 | draw 8 | jockey Kieran O'Neill | trainer Nikki Evans (14d 0/3) | headgear /es | last run 35 days | form 561448 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 21.00
    comment: City Escape has been consistent in recent starts, with a win four starts back and a fourth two starts back, and she has run over today's trip and going before.
    DATA: model 4.7% | style Held up (led 3% of runs) | runs in data 9 | last 3: 29 Aug Chepstow Flat 10f Good To Soft 4/6; 21 Sep Ffos Las Flat 10f Soft 4/9; 26 Oct Leicester Flat 10f Soft 8/16 fig 42
    DATA for: Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Aged 9, older than most of this field
- Man Is King (hrs_26874862) | 7yo G | 134lb | OR 54 | draw 2 | jockey Olivia Haines(7) | trainer David Flood (14d 0/4) | headgear t | last run 23 days | form 154659 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 38.00
    comment: Man Is King was last seen finishing ninth, but he has a win six starts back and fifths and a fourth in between, and he has run over today's trip and going before.
    DATA: model 3.4% | style Unknown | runs in data 21 | last 3: 30 Jun Brighton Flat 9.9f Good To Firm 6/8; 15 Jul Bath Flat 11.6f Firm 5/8; 7 Nov Southwell (AW) Flat 12f Standard 9/10 fig 25
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 25, 19 lb below field average; Recent figures 29 lb below its current mark (looks high in the weights)
- Six Blue (hrs_51523864) | 6yo M | 130lb | OR 50 | draw 12 | jockey Callum Hutchinson | trainer Richard Phillips (14d 2/5) | headgear - | last run 35 days | form 550864 | MARKET 2.8% | 09:00 median 23.00 | Matchbook 42.00
    DATA: model 3.5% | style Held up (led 4% of runs) | runs in data 9 | last 3: 17 Aug Lingfield Flat 10f Standard 8/8; 18 Sep Wolverhampton Flat 12.2f Standard 6/7; 26 Oct Leicester Flat 10f Soft 4/16 fig 56
    DATA for: Best recent form figure 56, 12 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Trainer 40% wins (2/5), last 14 days
- Private Officer (hrs_37288860) | 5yo G | 129lb | OR 49 | draw 9 | jockey George Wood | trainer Adrian Wintle (14d 0/5) | headgear - | last run 70 days | form 9/0-28 | MARKET 2.7% | 09:00 median 23.00 | Matchbook 44.00
    comment: Private Officer is winless in his last four, finishing eighth last time out after a second two starts back, and he returns from 70 days off.
    DATA: model 6.9% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 28 Aug Ffos Las Flat 8f Good To Soft 2/8; 21 Sep Ffos Las Flat 8f Soft 8/9
    DATA against: Last-run finishing speed -3.7% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Celebrating Ethel (hrs_33660249) | 7yo M | 130lb | OR 50 | draw 3 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 2/35) | headgear p | last run 46 days | form 904120 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 55.00
    comment: Unplaced last time out after a second two starts back and a win three starts back, Celebrating Ethel has been in some form, but 46 days off and a 130 lb burden make her hard to fancy.
    DATA: model 7.1% | style Prominent (led 3% of runs) | runs in data 15 | last 3: 7 Aug Brighton Flat 9.9f Good To Firm 1/6; 29 Aug Chepstow Flat 10f Good To Soft 2/6; 15 Oct Brighton Flat 10f Good 10/11 fig 28
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 28, 16 lb below field average; Recent figures 22 lb below its current mark (looks high in the weights)
- Fozzy Osbourne (hrs_64967952) | 5yo G | 135lb | OR 55 | draw 1 | jockey Darragh Keenan | trainer Grace Harris (14d 0/11) | headgear p (1st time) | last run 12 days | form 956350 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 65.00
    comment: Fozzy Osbourne is winless in his last six, unplaced last time and a fifth two starts back, though a third three starts back is his best finish.
    DATA: model 4.8% | style Held up (led 3% of runs) | runs in data 7 | last 3: 24 Jul Chepstow Flat 10f Good To Firm 5/9; 9 Aug Chepstow Flat 8.1f Good To Firm 11/12; 18 Nov Ffos Las Hurdle 16f Good To Soft PU/9
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 11 runs, last 14 days
