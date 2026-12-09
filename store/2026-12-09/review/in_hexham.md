# Card review packet: Hexham, 2026-12-09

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
{"meeting": "hexham", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:01 Hexham | race_id rac_32306982240 | Seasons Greetings From Hexham Bookmakers Mares' Novices' Hurdle Race (Herring Queen Series Qualifier) (GBB Race)
Hurdle | Class 4 | 2m48y | going Good | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Popton Point (hrs_59025540) | 5yo M | 154lb | OR - | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 9/24) | headgear - | last run 15 days | form 112-3 | MARKET 36.2% | 09:00 median 2.38 | Matchbook 2.50
    DATA: model 8.8% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 7 Feb Warwick NH Flat 16f Heavy 1/8; 7 Mar Ayr NH Flat 16f Soft 2/3; 24 Nov Southwell Hurdle 16f Good 3/12 fig 100
    DATA for: Best recent form figure 100, 5 lb above field average; Trainer 38% wins (9/24), last 14 days; Has won at this trip or further; Good recent finishing positions
- Lady Walk On Bye (hrs_62170885) | 5yo M | 154lb | OR - | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/15) | headgear - | last run 281 days | form 1- | MARKET 27.9% | 09:00 median 2.88 | Matchbook 3.45
    DATA: model 21.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 3 Mar Newcastle NH Flat 16.9f Good To Soft 1/7
    DATA for: Last-run finishing speed +4.9% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 281-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Myfriendcooper (hrs_40352508) | 6yo M | 154lb | OR - | draw 0 | jockey Brian Hughes | trainer Lucinda Hughes (14d 0/1) | headgear t | last run 259 days | form 1/41- | MARKET 16.1% | 09:00 median 5.00 | Matchbook 6.00
    DATA: model 11.4% | style Held up (led 8% of runs) | runs in data 2 | last 3: 29 Jan Ayr NH Flat 16f Soft 4/7; 25 Mar Hexham NH Flat 16.2f Soft 1/8
    DATA for: Last-run finishing speed +9.1% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 259-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Crazy Nancy (hrs_17396670214) | 7yo M | 154lb | OR - | draw 0 | jockey Mr Dara McGill(5) | trainer Gerald Stephen Quinn (14d 0/0) | headgear - | last run 25 days | form /2P-11 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 26.00
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Doubleosue (hrs_60343325) | 5yo M | 154lb | OR - | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 4/41) | headgear - | last run 242 days | form 14- | MARKET 4.3% | 09:00 median 17.00 | Matchbook 26.00
    DATA: model 16.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 11 Apr Newcastle NH Flat 16.9f Good 4/10
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Returns from a 242-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Little Ruby (hrs_61046685) | 5yo M | 154lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 1/15) | headgear - | last run 14 days | form 04-3 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 25.00
    DATA: model 2.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Feb Southwell NH Flat 15.8f Soft 10/11; 25 Mar Hexham NH Flat 16.2f Soft 4/8; 25 Nov Wetherby NH Flat 16f Good 3/9 fig 97
    DATA against: First run over hurdles in our data
- Malinas Party (hrs_17395263207) | 5yo M | 154lb | OR - | draw 0 | jockey Craig Nichol | trainer Stuart Coltherd (14d 0/8) | headgear - | last run 28 days | form 25-3 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 38.00
    DATA: model 5.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 11 Nov Ayr Hurdle 16f Good 3/10 fig 88
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Best recent form figure 88, 7 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Afraidso (hrs_17395165165) | 5yo M | 154lb | OR - | draw 0 | jockey Patrick Wadge | trainer Sandy Thomson (14d 0/10) | headgear - | wind surgery | last run 30 days | form 4 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 100.00
    DATA: model 8.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 9 Nov Carlisle NH Flat 17f Good To Soft 4/11 fig 95
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Lonely Dancer (hrs_17396217552) | 8yo M | 154lb | OR - | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/5) | headgear - | last run 598 days | form 3P311/ | MARKET 1.3% | 09:00 median 51.00 | Matchbook 130.00
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 598-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Penny Rocket (hrs_64522976) | 4yo F | 154lb | OR - | draw 0 | jockey Callum Bewley | trainer Joel Parkinson & Sue Smith (14d 2/14) | headgear - | last run 212 days | form 7 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 160.00
    DATA: model 8.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 May Southwell NH Flat 15.8f Good 7/10
    DATA against: Returns from a 212-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Martha's Cottage (hrs_59645502) | 5yo M | 154lb | OR - | draw 0 | jockey Peter Kavanagh | trainer Joel Parkinson & Sue Smith (14d 2/14) | headgear h (1st time) | last run 219 days | form 09-8 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 3.1% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 14 Mar Uttoxeter NH Flat 15.8f Soft 9/12; 4 May Warwick Hurdle 16f Good 8/13
    DATA for: First-time headgear
    DATA against: Returns from a 219-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 12:31 Hexham | race_id rac_32306984177 | Paxtons Now Stocking Stihl Equipment Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f28y | going Good | Turf | 12 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Eazy Breezy, Lost Frequencies). A fair, even gallop is most likely.
- Supreme Force (hrs_17395264250) | 5yo G | 158lb | OR - | draw 0 | jockey Brian Hughes | trainer Charlie Longsdon (14d 5/10) | headgear - | last run 27 days | form 115-12 | MARKET 26.6% | 09:00 median 3.00 | Matchbook 3.55 | CHECK (skip line 2.85)
    DATA: model 6.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 12 Nov Market Rasen Hurdle 20.5f Good To Soft 2/9 fig 108
    DATA for: Best recent form figure 108, 6 lb above field average; Trainer 50% wins (5/10), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Eazy Breezy (hrs_17393193895) | 5yo G | 158lb | OR - | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 4/41) | headgear - | last run 46 days | form 31-2 | MARKET 26.4% | 09:00 median 3.00 | Matchbook 3.55
    DATA: model 18.6% | style Leader (led 57% of runs) | runs in data 1 | last 3: 24 Oct Kelso Hurdle 16f Good 2/6 fig 107
    DATA for: Best recent form figure 107, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lost Frequencies (hrs_39148137) | 7yo G | 158lb | OR 115 | draw 0 | jockey Richie McLernon | trainer Sam England (14d 4/12) | headgear - | last run 242 days | form 2/364- | MARKET 22.6% | 09:00 median 3.50 | Matchbook 4.20
    DATA: model 26.7% | style Leader (led 57% of runs) | runs in data 1 | last 3: 11 Apr Newcastle Hurdle 20.3f Good 4/6
    DATA for: Trainer 33% wins (4/12), last 14 days
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Returns from a 242-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Aughafatten (hrs_34665288) | 8yo G | 158lb | OR - | draw 0 | jockey Mr Dara McGill(5) | trainer Gerald Stephen Quinn (14d 0/0) | headgear - | last run 514 days | form 111/2- | MARKET 10.3% | 09:00 median 7.50 | Matchbook 9.40
    DATA: model 6.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 514-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- Get On Son (hrs_60090191) | 5yo G | 158lb | OR 108 | draw 0 | jockey Peter Kavanagh | trainer Joel Parkinson & Sue Smith (14d 2/14) | headgear p | last run 19 days | form 0-6P3 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 18.00
    DATA: model 8.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 10 Oct Hexham Hurdle 16.2f Good 6/9; 13 Nov Sedgefield Hurdle 17f Good PU/7; 20 Nov Catterick Hurdle 19.5f Good 3/6 fig 107
    DATA for: Best recent form figure 107, 5 lb above field average
    DATA against: Pulled up in 1 of its last 3 jumps runs
- You Some Soldier (hrs_17396671257) | 5yo G | 158lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Rebecca Menzies (14d 2/26) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 41.00 | Matchbook 55.00
    DATA: model 6.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Secret Jet Away (hrs_17391759770) | 4yo G | 158lb | OR - | draw 0 | jockey Craig Nichol | trainer Martin Keighley (14d 0/6) | headgear - | last run 65 days | form 44 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 8.5% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 4 Sep Worcester NH Flat 16f Good 4/9; 5 Oct Stratford NH Flat 16.3f Good To Firm 4/8
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Dempseys Diamond (hrs_17395066080) | 6yo G | 158lb | OR - | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/5) | headgear - | last run 33 days | form 124P-P | MARKET 1.2% | 09:00 median 101.00 | Matchbook 110.00
    DATA: model 4.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 6 Nov Hexham Hurdle 20f Good PU/9
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Orderly (hrs_17394730234) | 4yo G | 158lb | OR - | draw 0 | jockey Danny McMenamin | trainer Ann Hamilton (14d 0/2) | headgear - | last run 38 days | form P-17 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 120.00
    DATA: model 4.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Nov Carlisle NH Flat 17f Good To Soft 7/7 fig 92
    DATA against: Best recent form figure 92, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Mr Trip (hrs_17396184176) | 4yo G | 158lb | OR - | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 2/26) | headgear - | last run 10 days | form 5 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 240.00
    DATA: model 4.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Nov Carlisle Hurdle 19.5f Good To Soft 5/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Teescomponents Gal (hrs_63810103) | 5yo M | 151lb | OR - | draw 0 | jockey Joe Williamson | trainer Gillian Boanas (14d 0/2) | headgear - | last run 22 days | form 6-9P | MARKET 0.8% | 09:00 median 201.00 | Matchbook 160.00
    DATA: model 2.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 20 Apr Kelso NH Flat 16.2f Good 6/6; 6 May Kelso NH Flat 16.2f Good 9/10; 17 Nov Carlisle Hurdle 17f Soft PU/9
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 1 jumps runs
- Ebchester (hrs_64968071) | 5yo G | 158lb | OR - | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 0/6) | headgear - | last run 21 days | form 4456 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 4.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 13 Jun Hexham NH Flat 16.2f Good 4/8; 2 Oct Hexham Hurdle 16.2f Good 5/6; 18 Nov Hexham Hurdle 16f Good To Soft 6/9 fig 94
    DATA against: Best recent form figure 94, 8 lb below field average

## 1:01 Hexham | race_id rac_32306986114 | Personal & Home Care Handicap Hurdle Race (Go North Cab On Target Series Qualifier)
Hurdle | Class 5 | 2m4f28y | going Good | Turf | 7 runners | rating band 0-105 | age 3yo+
DATA pace: Even - Two likely leaders (De Deli Counter, Poetry Man). A fair, even gallop is most likely.
- Ratemenow (hrs_50402429) | 5yo G | 163lb | OR 100 | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 0/6) | headgear t | wind surgery | last run 21 days | form 562-21 | MARKET 25.5% | 09:00 median 3.25 | Matchbook 3.90 | CHECK (skip line 3.09)
    comment: Ratemenow arrives fresh from a win last time out, backed by a second two starts back and another second three starts back, and he has run over today's trip and going before.
    DATA: model 28.5% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 14 Mar Newcastle Hurdle 20.3f Good To Soft 2/15; 8 Oct Market Rasen Hurdle 20.6f Good 2/5; 18 Nov Hexham Hurdle 20f Good To Soft 1/9 fig 100
    DATA for: Best recent form figure 100, 7 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Takeyoutotheisland (hrs_58596699) | 6yo G | 148lb | OR 85 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 3/21) | headgear - | last run 21 days | form 977-22 | MARKET 21.1% | 09:00 median 4.33 | Matchbook 4.40
    comment: Takeyoutotheisland is winless in recent starts but arrives in better heart, a second last time out and another second two starts back, after 21 days off.
    DATA: model 9.6% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 4 Apr Carlisle Hurdle 19.3f Good 7/9; 13 May Perth Hurdle 20.2f Good To Soft 2/9; 18 Nov Hexham Hurdle 20f Good To Soft 2/10 fig 84
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly); Good recent finishing positions; Carries 13 lb less than average
    DATA against: Best recent form figure 84, 9 lb below field average; Official rating 85, 13 lb below field average
- De Deli Counter (hrs_53147948) | 5yo G | 167lb | OR 104 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 1/15) | headgear p | last run 21 days | form 1-6611 | MARKET 19.1% | 09:00 median 4.50 | Matchbook 5.10
    comment: Won last time out and two starts back, this gelding arrives in cracking nick with three wins in his last five, fresh enough after 21 days and with experience of today's trip and going. The main risk is his 167 lb burden, a hefty weight to carry.
    DATA: model 18.6% | style Leader (led 79% of runs) | runs in data 9 | last 3: 18 Oct Sedgefield Hurdle 20f Good 6/8 fig 90; 6 Nov Hexham Hurdle 23.5f Good 1/10 fig 98; 18 Nov Hexham Hurdle 20f Good To Soft 1/10 fig 102
    DATA for: Best recent form figure 102, 9 lb above field average; Official rating 104, 6 lb above field average; Last-run finishing speed +3.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Pike Road (hrs_39431574) | 7yo G | 165lb | OR 102 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 0/6) | headgear p | last run 40 days | form 277850 | MARKET 14.9% | 09:00 median 5.50 | Matchbook 6.80
    DATA: model 6.9% | style Held up (led 4% of runs) | runs in data 9 | last 3: 15 Sep Uttoxeter Hurdle 23.3f Good 8/8; 4 Oct Uttoxeter Hurdle 23.3f Good 5/5; 30 Oct Uttoxeter Hurdle 20f Good 13/15
    DATA against: Last-run finishing speed -3.3% vs that field (faded)
- Poetry Man (hrs_34759935) | 8yo G | 152lb | OR 89 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/5) | headgear hp | last run 32 days | form -P3576 | MARKET 7.4% | 09:00 median 12.00 | Matchbook 13.50
    comment: Poetry Man is hard to fancy, having finished sixth last time out and seventh before that, and he is winless in his last five starts, with a pulled up five starts back. He has run over today's trip and going, but 152 lb is a big burden on an official mark of 89.
    DATA: model 8.7% | style Leader (led 79% of runs) | runs in data 8 | last 3: 27 May Cartmel Hurdle 25.4f Good 5/10; 28 Jun Cartmel Hurdle 22.1f Good 7/10; 7 Nov Kelso Hurdle 21f Good 6/11 fig 87
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 87, 6 lb below field average; Official rating 89, 9 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Big Storm Brewing (hrs_39940754) | 7yo G | 168lb | OR 105 | draw 0 | jockey Harry Reed | trainer Tristan Davidson (14d 0/2) | headgear - | last run 249 days | form 20114- | MARKET 6.2% | 09:00 median 13.00 | Matchbook 17.00
    comment: Big Storm Brewing arrives with two wins in his last five starts, a first two and three starts back, then a fourth last time out, and he has run over today's trip and going before. The main risk is a 249-day absence, with 168 lb to carry.
    DATA: model 21.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 3 Mar Newcastle Hurdle 20.3f Good To Soft 1/12; 20 Mar Musselburgh Hurdle 23.8f Good To Soft 1/6; 4 Apr Haydock Hurdle 24.3f Good 4/8
    DATA for: Official rating 105, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Returns from a 249-day break
- Pimmsoclock (hrs_63551215) | 5yo G | 166lb | OR 103 | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 1/8) | headgear - | last run 240 days | form 17- | MARKET 5.8% | 09:00 median 15.00 | Matchbook 16.50
    comment: Lightly raced and unexposed, Pimmsoclock showed a win two starts back, though he was only seventh last time out and returns after 240 days off. Carrying 166 lb off an official mark of 103, he may have more to offer, but the long absence is a question.
    DATA: model 6.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 13 Apr Hexham Hurdle 16.2f Good 7/11
    DATA against: Returns from a 240-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 1:31 Hexham | race_id rac_32306988051 | Ursa Major Racing - Home Of The Battenburg Silks Handicap Steeple Chase (Go North Monet's Garden Series Qualifier) (GBB Race)
Chase | Class 4 | 2m4f15y | going Good | Turf | 11 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Parish Quiz is the only habitual front-runner and may be allowed an easy lead.
- Drop Kick (hrs_50188397) | 5yo G | 155lb | OR 96 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 1/15) | headgear - | last run 21 days | form 238-42 | MARKET 23.8% | 09:00 median 3.50 | Matchbook 3.95 | CHECK (skip line 3.32)
    DATA: model 12.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 25 Mar Hexham Hurdle 20.1f Soft 8/14; 22 Oct Carlisle Hurdle 20f Good 4/13 fig 88; 18 Nov Hexham Chase 20f Good To Soft 2/12 fig 98
    DATA for: Last-run finishing speed +3.6% vs that field (finished strongly)
- Party In The Park (hrs_52495709) | 5yo G | 156lb | OR 97 | draw 0 | jockey Danny McMenamin | trainer Ann Hamilton (14d 0/2) | headgear t | wind surgery | last run 34 days | form 576-62 | MARKET 23.7% | 09:00 median 3.50 | Matchbook 4.00
    comment: Second last time out, he's been well held in the runs before that, finishing sixth, sixth, seventh and fifth, so he's yet to win in recent starts.
    DATA: model 8.0% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 13 Apr Hexham Hurdle 20.1f Good 6/10; 7 Oct Sedgefield Hurdle 21.2f Good 6/7; 5 Nov Newcastle Chase 20f Good 2/9 fig 96
- Halpha Soleil (hrs_24616606) | 9yo G | 165lb | OR 106 | draw 0 | jockey Conor O'Farrell | trainer Micky Hammond & Becky Smith (14d 2/17) | headgear p | last run 21 days | form 35-221 | MARKET 10.8% | 09:00 median 7.50 | Matchbook 9.20
    comment: Halpha Soleil arrives in cracking nick, a winner last time out after two seconds before that, and he has run over today's trip and on this going. Carrying 165 lb off 106 is the main risk, though a 21-day break shouldn't blunt him.
    DATA: model 17.9% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 6 Jun Hexham Chase 20.1f Good 2/9; 5 Nov Newcastle Chase 20f Good 2/5 fig 96; 18 Nov Hexham Chase 20f Good To Soft 1/12 fig 105
    DATA for: Best recent form figure 105, 7 lb above field average; Official rating 106, 7 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Flash du Pistolet (hrs_28824551) | 8yo G | 157lb | OR 98 | draw 0 | jockey Derek Fox | trainer Stuart Coltherd (14d 0/8) | headgear tp | last run 12 days | form 72-542 | MARKET 10.3% | 09:00 median 8.00 | Matchbook 9.40
    comment: Flash du Pistolet arrives fresh from a second last time out, just 12 days ago, and has run over today's trip and going before, though he's yet to win in his last five and a fourth two starts back shows the consistency isn't flawless. Carrying 157 lb off 98, he looks a midfield sort.
    DATA: model 7.9% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 6 May Kelso Chase 17.1f Good 5/7; 6 Nov Hexham Chase 15.5f Good 4/7 fig 97; 27 Nov Musselburgh Chase 20.5f Good To Soft 2/6 fig 94
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Heeztheboy (hrs_33359991) | 9yo G | 168lb | OR 109 | draw 0 | jockey Brian Hughes | trainer Gary Hanmer (14d 0/9) | headgear - | last run 262 days | form 113P8- | MARKET 9.0% | 09:00 median 9.00 | Matchbook 11.00
    comment: Heeztheboy won twice in his last five starts, four and five starts back, with a third three starts back, but he was eighth last time out after being pulled up the run before.
    DATA: model 9.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 20 Jan Leicester Chase 22.7f Heavy 3/7; 24 Feb Catterick Chase 25.2f Good To Soft PU/6; 22 Mar Carlisle Chase 20f Good To Soft 8/13
    DATA for: Official rating 109, 10 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -2.9% vs that field (faded); Carries 10 lb more than average; Returns from a 262-day break; Pulled up in 1 of its last 3 jumps runs
- Celestial Fashion (hrs_28916811) | 8yo M | 167lb | OR 108 | draw 0 | jockey Callum Bewley | trainer Ian Duncan (14d 0/0) | headgear - | last run 38 days | form 1135-4 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 20.00
    comment: Celestial Fashion won twice in her last five starts, a winner four and five starts back, and was a third three starts back before finishing a fifth, then a fourth last time out. She has run over today's trip and going, but 38 days off and 167 lb are the main risks.
    DATA: model 3.9% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 8 Mar Carlisle Chase 20.9f Good To Soft 3/4; 24 Apr Perth Chase 23.8f Good 5/5; 1 Nov Carlisle Chase 20f Good 4/4 fig 113
    DATA for: Best recent form figure 113, 15 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 108, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Parish Quiz (hrs_39826829) | 6yo G | 157lb | OR 98 | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 2/26) | headgear - | last run 281 days | form 47P13- | MARKET 5.3% | 09:00 median 15.00 | Matchbook 19.00
    comment: Parish Quiz arrives with a third last time out, and a winner two starts back, which gives him solid recent credentials, but a 281-day absence is a concern and 157 lb is a hefty burden.
    DATA: model 11.6% | style Leader (led 54% of runs) | runs in data 3 | last 3: 2 Jan Ayr Hurdle 20.5f Soft PU/19; 27 Jan Newcastle Hurdle 23.7f Soft 1/9; 3 Mar Newcastle Hurdle 23.7f Good To Soft 3/9
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Returns from a 281-day break; Pulled up in 1 of its last 3 jumps runs; First run over fences in our data
- Chapel Green (hrs_28797293) | 9yo G | 164lb | OR 105 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 4/41) | headgear p | last run 199 days | form 57P-35 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 26.00
    DATA: model 9.1% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 25 Mar Hexham Chase 20.1f Soft PU/5; 6 May Kelso Chase 17.1f Good 3/7; 24 May Kelso Chase 21.6f Good 5/5
    DATA for: Official rating 105, 6 lb above field average
    DATA against: Last-run finishing speed -6.1% vs that field (faded); Carries 6 lb more than average; Returns from a 199-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Cowboy Cooper (hrs_27578929) | 10yo G | 146lb | OR 87 | draw 0 | jockey Craig Nichol | trainer Donald Whillans (14d 0/5) | headgear - | last run 21 days | form 1P46-7 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 29.00
    comment: Cowboy Cooper has finished seventh last time out, a sixth two starts back and a fourth three starts back, with a pulled up in between him and his win five starts ago, so the trend is the wrong way.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 3 Mar Newcastle Chase 23.4f Good To Soft 4/8; 2 Apr Kelso Chase 23.4f Good 6/8; 18 Nov Hexham Chase 20f Good To Soft 7/12 fig 78
    DATA for: Has won at this trip or further; Carries 12 lb less than average
    DATA against: Best recent form figure 78, 20 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 87, 12 lb below field average; Last-run finishing speed -2.4% vs that field (faded); Pulled up in 1 of its last 5 jumps runs
- Patrick's Wells (hrs_34253653) | 7yo G | 166lb | OR 107 | draw 0 | jockey Peter Kavanagh | trainer Joel Parkinson & Sue Smith (14d 2/14) | headgear p | last run 16 days | form /33-4P | MARKET 2.5% | 09:00 median 34.00 | Matchbook 38.00
    comment: Patrick's Wells showed solid form before being pulled up last time, with a fourth two starts back and a third three and four starts back, and he's fresh enough after 16 days.
    DATA: model 7.4% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 18 Apr Bangor-on-Dee Hurdle 23.1f Good 3/5; 1 Nov Carlisle Chase 21f Good 4/4; 23 Nov Bangor-on-Dee Chase 24f Good To Soft PU/12
    DATA for: Official rating 107, 8 lb above field average
    DATA against: Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Divas Doyen (hrs_23796381) | 9yo M | 142lb | OR 79 | draw 0 | jockey Isabelle Ryder(5) | trainer Sandy Forster (14d 0/1) | headgear p | last run 22 days | form 43-P34 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 70.00
    comment: Winless in her last five, Divas Doyen was a fourth last time out, 22 days ago, and a third two starts back, but a pulled up three runs ago and 142 lb make her hard to fancy.
    DATA: model 6.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 2 May Hexham Chase 20.1f Good PU/13; 13 Jun Hexham Chase 15.6f Good 3/6; 17 Nov Carlisle Chase 16f Good To Soft 4/6
    DATA for: Carries 16 lb less than average
    DATA against: Official rating 79, 20 lb below field average; Pulled up in 1 of its last 5 jumps runs

## 2:06 Hexham | race_id rac_32306989988 | Tant Pis Handicap Steeple Chase (Go North One Man Series Qualifier)
Chase | Class 5 | 1m7f133y | going Good | Turf | 10 runners | rating band 0-100 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- King of Cong (hrs_38433437) | 8yo G | 146lb | OR 78 | draw 0 | jockey Brian Hughes | trainer Patrick Morris (14d 4/17) | headgear p | last run 21 days | form 0PP-P3 | MARKET 26.0% | 09:00 median 3.25 | Matchbook 3.65 | CHECK (skip line 3.09)
    comment: King of Cong bounced back with a third last time out, 21 days ago, after three pulled-up efforts before that, and he has run over today's trip and going.
    DATA: model 8.9% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 13 Apr Hexham Chase 24.2f Good PU/14; 16 May Uttoxeter Chase 20.9f Good PU/10; 18 Nov Hexham Chase 20f Good To Soft 3/12 fig 80
    DATA for: Trainer 24% wins (4/17), last 14 days; Last-run finishing speed +2.5% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Best recent form figure 80, 7 lb below field average; Official rating 78, 9 lb below field average; Pulled up in 3 of its last 4 jumps runs
- Diaduit Buachaill (hrs_58099321) | 5yo G | 164lb | OR 96 | draw 0 | jockey Mr Dara McGill(5) | trainer Gary McGill (14d 0/3) | headgear - | last run 47 days | form 6084-5 | MARKET 14.9% | 09:00 median 5.50 | Matchbook 6.60
    comment: Diaduit Buachaill is winless in his last five, though a fifth last time out and a fourth two starts back show he's hovering near the places, and he has run on today's going before.
    DATA: model 22.1% | style Held up (led 5% of runs) | runs in data 3 | last 3: 17 Mar Down Royal Hurdle 20.4f Good To Yielding 8/18; 12 Apr Down Royal Hurdle 24f Good 4/19; 23 Oct Sligo (IRE) Hurdle 20.5f Yielding To Soft 5/12 fig 90
    DATA for: Official rating 96, 9 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 9 lb more than average; First run over fences in our data; Pace: steady gallop likely, hard to come from off the pace
- Disco Annie (hrs_29409814) | 8yo M | 161lb | OR 93 | draw 0 | jockey Richie McLernon | trainer Sam England (14d 4/12) | headgear t | last run 30 days | form 530-67 | MARKET 14.8% | 09:00 median 5.50 | Matchbook 6.80
    comment: The risk is form that has tailed off, a seventh last time out and a sixth the run before, though she's had 30 days to freshen.
    DATA: model 10.4% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 20 Mar Musselburgh Hurdle 17.4f Good To Soft 14/14; 6 May Kelso Hurdle 20.9f Good 6/8; 9 Nov Carlisle Chase 20f Good 7/7 fig 88
    DATA for: Official rating 93, 6 lb above field average; Trainer 33% wins (4/12), last 14 days
    DATA against: Poor recent finishing positions; Carries 6 lb more than average
- Eastern Storm (hrs_41152923) | 6yo G | 142lb | OR 69 | draw 0 | jockey Callum Bewley | trainer James Walton (14d 0/0) | headgear - | wind surgery | last run 214 days | form 1111-P | MARKET 11.9% | 09:00 median 7.00 | Matchbook 8.20
    comment: Unexposed and open to improvement, Eastern Storm won four on the spin before being pulled up last time out, and he returns after 214 days off. He carries 142 lb off an official mark of 69, so the layoff is the question.
    DATA: model 9.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 9 May Hexham Chase 24.2f Good To Soft PU/9
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 69, 18 lb below field average; Returns from a 214-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Treaty Boy (hrs_32780251) | 9yo G | 168lb | OR 100 | draw 0 | jockey Sean Quinlan | trainer Stuart Coltherd (14d 0/8) | headgear t | last run 11 days | form -41F16 | MARKET 8.5% | 09:00 median 10.00 | Matchbook 11.50
    comment: Treaty Boy has won twice in his last five starts, including a victory two starts back, and he's fresh from a run just 11 days ago, having tackled today's trip and going before. The main risk is the top weight of 168 lb after a sixth last time out.
    DATA: model 17.6% | style Held up (led 4% of runs) | runs in data 8 | last 3: 3 Nov Sedgefield Chase 16.5f Good F/8; 5 Nov Newcastle Chase 20f Good 1/9 fig 96; 28 Nov Newcastle Chase 20f Soft 6/9
    DATA for: Best recent form figure 96, 9 lb above field average; Official rating 100, 13 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 13 lb more than average; Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Last Man d'Arcy (hrs_52055598) | 7yo G | 166lb | OR 98 | draw 0 | jockey I. J. Power | trainer Jennie Candlish (14d 9/24) | headgear t (1st time) | last run 26 days | form P886-4 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.50
    comment: He has run on today's going, but 166 lb is a burden.
    DATA: model 6.2% | style Unknown | runs in data 1 | last 3: 13 Nov Sedgefield Hurdle 27f Good 4/5 fig 91
    DATA for: Official rating 98, 11 lb above field average; Trainer 38% wins (9/24), last 14 days; First-time headgear
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 11 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Yapper Hill (hrs_35430710) | 7yo G | 146lb | OR 78 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/5) | headgear - | last run 21 days | form 7493-P | MARKET 5.6% | 09:00 median 15.00 | Matchbook 17.50
    comment: Pulled up last time out and winless in his last five, Yapper Hill is hard to fancy, with a ninth and a seventh in that run. He did finish third two starts back and has run over today's trip and going, but 146 lb is a lot to carry.
    DATA: model 7.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 25 Mar Hexham Hurdle 20.1f Soft 9/14; 4 Apr Carlisle Hurdle 19.3f Good 3/4; 18 Nov Hexham Chase 20f Good To Soft PU/12
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 78, 9 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Leech (hrs_38580598) | 7yo G | 146lb | OR 78 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 1/29) | headgear p | last run 21 days | form 936-47 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 19.00
    comment: Leech is winless in his last five, finishing seventh last time out, and he has not got closer than a third four starts back, so he is hard to fancy, especially with a yard going 1/29 lately.
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 12 Feb Leicester Chase 15.9f Heavy 6/8; 17 Oct Newton Abbot Chase 16.5f Good 4/5 fig 78; 18 Nov Ffos Las Chase 19.5f Good To Soft 7/9 fig 69
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 78, 9 lb below field average; Official rating 78, 9 lb below field average
- Got Grey (hrs_25867289) | 7yo G | 166lb | OR 98 | draw 0 | jockey Leah Noreci(7) | trainer James Moffatt (14d 2/3) | headgear tp | last run 33 days | form 354666 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 19.50
    comment: He's had 33 days off, and that break could help him bounce back.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 29 Aug Cartmel Hurdle 17.2f Good 6/11; 14 Oct Wetherby Hurdle 19.5f Good To Firm 6/7; 6 Nov Hexham Chase 15.5f Good 6/7 fig 87
    DATA for: Official rating 98, 11 lb above field average
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Last-run finishing speed -2.1% vs that field (faded); Poor recent finishing positions; Carries 11 lb more than average
- Chumlee (hrs_21100422) | 11yo G | 149lb | OR 81 | draw 0 | jockey Harry Reed | trainer Sandy Forster (14d 0/1) | headgear h | last run 204 days | form 443F-4 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 55.00
    comment: Chumlee was fourth last time out and a third three starts back, yet he is winless in his last five and returns after 204 days off, so fitness is a question.
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 2 | last 3: 29 Jan Ayr Chase 16.5f Soft F/11; 19 May Hexham Chase 15.6f Good 4/5
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 81, 6 lb below field average; Last-run finishing speed -3.3% vs that field (faded); Returns from a 204-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs; Aged 11, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 2:36 Hexham | race_id rac_32307346396 | See You All In March 2027 Handicap Hurdle Race (Div I)
Hurdle | Class 5 | 2m7f63y | going Good | Turf | 10 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- King Berry (hrs_44295426) | 5yo G | 164lb | OR 93 | draw 0 | jockey David Bass | trainer Max Comley (14d 0/11) | headgear tp | last run 22 days | form 872-51 | MARKET 25.8% | 09:00 median 3.25 | Matchbook 3.75 | CHECK (skip line 3.09)
    comment: The main risk is the 164 lb he carries against an official mark of 93.
    DATA: model 22.5% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 21 Apr Ffos Las Hurdle 20f Good 2/10; 21 Oct Worcester Hurdle 20f Good To Soft 5/10 fig 84; 17 Nov Carlisle Hurdle 24.5f Soft 1/11 fig 87
    DATA for: Official rating 93, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days; Carries 5 lb more than average
- The Brave Guy (hrs_40225178) | 6yo G | 165lb | OR 94 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 9/24) | headgear - | last run 15 days | form 79-562 | MARKET 23.0% | 09:00 median 3.75 | Matchbook 4.10
    comment: Second last time out after a run of sixth, fifth, ninth and seventh, The Brave Guy is yet to win in his last five starts, though he's fresh enough after 15 days and has run over today's trip and going.
    DATA: model 20.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 May Hexham Hurdle 16.2f Good 5/9; 13 Jun Uttoxeter Hurdle 19.9f Good 6/12; 24 Nov Southwell Hurdle 24.5f Good 2/9 fig 95
    DATA for: Best recent form figure 95, 10 lb above field average; Official rating 94, 6 lb above field average; Trainer 38% wins (9/24), last 14 days
    DATA against: Carries 6 lb more than average
- Fearless Dragon (hrs_49757603) | 5yo G | 166lb | OR 95 | draw 0 | jockey Brian Hughes | trainer Patrick Neville (14d 1/3) | headgear tp | last run 21 days | form 3UP-43 | MARKET 18.6% | 09:00 median 4.50 | Matchbook 5.20
    comment: Fearless Dragon is in better recent form, with a third last time out and a fourth two starts back, though he is winless in his last five and was pulled up three starts back.
    DATA: model 9.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 1 Apr Sedgefield Hurdle 19.9f Good PU/6; 15 Oct Perth Hurdle 20f Soft 4/8 fig 92; 18 Nov Hexham Hurdle 20f Good To Soft 3/10 fig 94
    DATA for: Best recent form figure 94, 9 lb above field average; Official rating 95, 7 lb above field average; Last-run finishing speed +3.5% vs that field (finished strongly)
    DATA against: Carries 7 lb more than average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Yorkshire Man Sam (hrs_32568389) | 8yo G | 153lb | OR 82 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 1/15) | headgear - | last run 279 days | form 3/504- | MARKET 11.5% | 09:00 median 7.50 | Matchbook 8.20
    comment: The risk is a 279-day absence, so fitness is the question for this winless-in-recent-form gelding.
    DATA: model 4.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 15 Jan Newcastle Hurdle 20.3f Good To Soft 11/16; 5 Mar Haydock Hurdle 21.2f Good To Soft 4/8
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 82, 6 lb below field average; Returns from a 279-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Secret Secret (hrs_18504409) | 10yo G | 163lb | OR 92 | draw 0 | jockey Danny McMenamin | trainer James Moffatt (14d 2/3) | headgear p | last run 39 days | form 535368 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 16.50
    comment: Secret Secret is winless in his last six, with an eighth last time out following a sixth two starts back, though he has twice finished third in that spell and has run over today's trip and going before.
    DATA: model 9.3% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 31 Aug Cartmel Hurdle 22.1f Good To Soft 3/8; 24 Sep Perth Hurdle 23.9f Good 6/9; 31 Oct Ayr Hurdle 24.5f Good To Soft 8/12 fig 86
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Raceview Road (hrs_34166573) | 8yo G | 157lb | OR 86 | draw 0 | jockey Jonathon Bewley | trainer George Bewley (14d 0/5) | headgear - | last run 22 days | form 647P-P | MARKET 5.0% | 09:00 median 17.00 | Matchbook 19.00
    comment: The big risk is form that has tailed off, with two pulled-up efforts in his last two outings, and 157 lb is a hefty burden.
    DATA: model 9.1% | style Held up (led 3% of runs) | runs in data 4 | last 3: 3 Feb Carlisle Chase 24.5f Good To Soft 7/14; 2 Apr Kelso Chase 23.4f Good PU/8; 17 Nov Carlisle Hurdle 24.5f Soft PU/11
    DATA against: Poor recent finishing positions; Pulled up in 2 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Pure Sirloin (hrs_28838222) | 8yo G | 161lb | OR 90 | draw 0 | jockey Harry Reed | trainer Sandy Forster (14d 0/1) | headgear v | last run 21 days | form 3673-7 | MARKET 4.4% | 09:00 median 19.00 | Matchbook 22.00
    DATA: model 11.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 29 Jan Ayr Hurdle 24.3f Soft 7/13; 25 Mar Hexham Hurdle 20.1f Soft 3/14; 18 Nov Hexham Hurdle 20f Good To Soft 7/10 fig 77
    DATA against: Best recent form figure 77, 8 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -2.6% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Shoeshine Boy (hrs_23274181) | 10yo G | 168lb | OR 97 | draw 0 | jockey Craig Nichol | trainer Donald Whillans (14d 0/5) | headgear t | last run 22 days | form 35-P0P | MARKET 3.8% | 09:00 median 21.00 | Matchbook 28.00
    comment: A third five starts back shows his ability, and he gets the nod on that profile.
    DATA: model 6.6% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 13 May Perth Hurdle 26.6f Good To Soft PU/11; 22 Oct Carlisle Hurdle 20f Good 12/13; 17 Nov Carlisle Hurdle 24.5f Soft PU/11
    DATA for: Official rating 97, 9 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 9 lb more than average; Pulled up in 2 of its last 5 jumps runs
- Credit Union (hrs_59491803) | 5yo G | 147lb | OR 76 | draw 0 | jockey Conor Rabbitt(3) | trainer Jessica Bedi (14d 1/12) | headgear - | last run 18 days | form -06657 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    comment: On the plus side, he has run on today's going and is fresh enough after 18 days, though 147 lb is a hefty burden.
    DATA: model 2.9% | style Held up (led 4% of runs) | runs in data 7 | last 3: 2 Oct Hexham Hurdle 16.2f Good 6/6; 3 Nov Sedgefield Hurdle 20f Good 5/11 fig 73; 21 Nov Huntingdon Hurdle 25f Good 7/11 fig 68
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 73, 12 lb below field average; Official rating 76, 12 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Solway Primrose (hrs_23119810) | 12yo M | 142lb | OR 71 | draw 0 | jockey Peter Kavanagh | trainer Lisa Harrison (14d 0/1) | headgear - | wind surgery | last run 21 days | form /PPP-8 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 230.00
    comment: Solway Primrose is winless in her last four, with an eighth last time out following three pulled-up efforts, so she is hard to fancy off 142 lb.
    DATA: model 3.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 18 Nov Hexham Hurdle 20f Good To Soft 8/10
    DATA for: Carries 17 lb less than average
    DATA against: Official rating 71, 17 lb below field average; Last-run finishing speed -4.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Aged 12, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 3:06 Hexham | race_id rac_32306991925 | See You All In March 2027 Handicap Hurdle Race (Div II)
Hurdle | Class 5 | 2m7f63y | going Good | Turf | 11 runners | rating band 0-100 | age 3yo+
DATA pace: Even - Two likely leaders (Guernesey, Goodoldbill). A fair, even gallop is most likely.
- Je Mr Dawson (hrs_50433208) | 7yo G | 166lb | OR 94 | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 3/11) | headgear - | last run 21 days | form 7655-3 | MARKET 28.1% | 09:00 median 3.00 | Matchbook 3.20 | CHECK (skip line 2.85)
    comment: Je Mr Dawson steps up on a third last time out, a fresh 21 days ago, but he is still winless in his last five starts, with a fifth and another fifth before that.
    DATA: model 10.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Jan Wetherby Hurdle 16f Soft 5/12; 4 Apr Carlisle Hurdle 19.3f Good 5/9; 18 Nov Hexham Hurdle 20f Good To Soft 3/9 fig 94
    DATA for: Best recent form figure 94, 14 lb above field average; Official rating 94, 8 lb above field average; Trainer 27% wins (3/11), last 14 days; Last-run finishing speed +3.1% vs that field (finished strongly)
    DATA against: Carries 8 lb more than average
- Alidam (hrs_52741367) | 5yo G | 168lb | OR 96 | draw 0 | jockey Mr Jamie Neild(5) | trainer Jennie Candlish (14d 9/24) | headgear ht | last run 8 days | form 39-021 | MARKET 20.3% | 09:00 median 4.00 | Matchbook 4.50
    comment: Won last time out and was second two starts back, and Alidam returns just eight days later with a yard in cracking form (9 from 24 in the last fortnight), having run on today's going before.
    DATA: model 7.9% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 7 Jun Perth Hurdle 16.2f Good 11/12; 13 Nov Sedgefield Chase 19.5f Good 2/5 fig 90; 1 Dec Sedgefield Chase 21f Good 1/7 fig 96
    DATA for: Best recent form figure 96, 16 lb above field average; Official rating 96, 10 lb above field average; Trainer 38% wins (9/24), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 10 lb more than average
- Masterminding (hrs_25427598) | 7yo G | 156lb | OR 84 | draw 0 | jockey Leah Noreci(7) | trainer James Moffatt (14d 2/3) | headgear - | last run 7 days | form 249361 | MARKET 18.5% | 09:00 median 4.50 | Matchbook 4.80
    comment: Fresh from a win last time out just seven days ago, he has run over today's trip and going, but a sixth two starts back and a ninth four starts back show his inconsistency.
    DATA: model 7.5% | style Held up (led 3% of runs) | runs in data 8 | last 3: 6 Nov Hexham Hurdle 23.5f Good 3/10 fig 83; 25 Nov Wetherby Hurdle 24f Good 6/12 fig 81; 2 Dec Catterick Hurdle 25.5f Good 1/6 fig 82
    DATA for: Has won at this trip or further; Good recent finishing positions
- Lewa House (hrs_23558521) | 10yo G | 142lb | OR 69 | draw 0 | jockey Dominic Hislop(7) | trainer Catch Bissett (14d 0/2) | headgear tv | last run 21 days | form 06P-84 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 16.00
    comment: Winless in his last five, Lewa House has a fourth last time out as his best recent effort, but an eighth and a pulled up before that make him hard to fancy.
    DATA: model 4.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 25 Mar Hexham Chase 24.2f Soft PU/10; 31 Oct Ayr Chase 24f Good To Soft 8/11; 18 Nov Hexham Hurdle 20f Good To Soft 4/10 fig 65
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 65, 16 lb below field average; Official rating 69, 17 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Maura Jeanne (hrs_24277225) | 9yo M | 162lb | OR 90 | draw 0 | jockey Sean Quinlan | trainer Ian Duncan (14d 0/0) | headgear tp | last run 39 days | form 526-59 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 17.00
    comment: The risk is a ninth last time out and a burden of 162 lb.
    DATA: model 9.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 22 Apr Perth Hurdle 23.9f Good 6/10; 13 May Perth Hurdle 26.6f Good To Soft 5/11; 31 Oct Ayr Hurdle 24.5f Good To Soft 9/12
- Coventry (hrs_16762907) | 9yo G | 158lb | OR 86 | draw 0 | jockey Peter Kavanagh | trainer Lisa Harrison (14d 0/1) | headgear - | last run 22 days | form 7-1715 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 21.00
    comment: Coventry has won twice in his last five, a winner two starts back and again four starts back, though he was only a fifth last time out and a seventh three starts back, so consistency is a question. He has run over today's trip and going and is fresh enough after 22 days, and he carries 158 lb, though an 86-rated gelding still has plenty to find.
    DATA: model 12.9% | style Held up (led 3% of runs) | runs in data 4 | last 3: 22 Oct Carlisle Hurdle 20f Good 7/13 fig 78; 31 Oct Ayr Hurdle 24.5f Good To Soft 1/12 fig 83; 17 Nov Carlisle Hurdle 24.5f Soft 5/11
    DATA for: Has won at this trip or further
- Goodoldbill (hrs_23836792) | 10yo G | 151lb | OR 79 | draw 0 | jockey Callum Bewley | trainer Jane Walton (14d 0/2) | headgear - | last run 243 days | form 7P111- | MARKET 3.9% | 09:00 median 17.00 | Matchbook 34.00
    DATA: model 14.4% | style Leader (led 63% of runs) | runs in data 4 | last 3: 19 Feb Sedgefield Chase 26.3f Soft 1/5; 14 Mar Newcastle Chase 23.4f Good To Soft 1/10; 10 Apr Sedgefield Chase 26.3f Good 1/3
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 79, 7 lb below field average; Returns from a 243-day break; Pulled up in 1 of its last 4 jumps runs; First run over hurdles in our data
- Better Be Definite (hrs_33080502) | 8yo G | 165lb | OR 93 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 3/21) | headgear - | last run 39 days | form 441P-0 | MARKET 3.8% | 09:00 median 21.00 | Matchbook 29.00
    comment: Unplaced last time and pulled up the run before, but he won three starts back and has run over today's trip and going, so the ability is there.
    DATA: model 10.4% | style Held up (led 3% of runs) | runs in data 4 | last 3: 10 Feb Ayr Hurdle 24.3f Soft 1/9; 3 Mar Newcastle Hurdle 23.7f Good To Soft PU/9; 31 Oct Ayr Hurdle 24.5f Good To Soft 12/12
    DATA for: Official rating 93, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Guernesey (hrs_20979392) | 10yo G | 166lb | OR 94 | draw 0 | jockey Joshua Thompson(5) | trainer Jackie Stephen (14d 1/6) | headgear p | last run 249 days | form 22454- | MARKET 3.8% | 09:00 median 21.00 | Matchbook 29.00
    comment: Guernesey arrives yet to win in his last five, but two seconds in that spell and a fourth last time out show he's consistently in the mix, and he has run over today's trip and going. The main risk is a 249-day absence, with 166 lb to carry.
    DATA: model 9.1% | style Leader (led 54% of runs) | runs in data 3 | last 3: 30 Jan Catterick Hurdle 25.3f Soft 4/8; 19 Feb Sedgefield Hurdle 27f Soft 5/7; 4 Apr Carlisle Hurdle 25f Good 4/10
    DATA for: Official rating 94, 8 lb above field average
    DATA against: Carries 8 lb more than average; Returns from a 249-day break
- Cuillin Ridge (hrs_47773803) | 6yo G | 164lb | OR 92 | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 0/6) | headgear b (1st time) | last run 53 days | form 421-5P | MARKET 2.9% | 09:00 median 29.00 | Matchbook 34.00
    comment: The main risk is a pulled-up effort last time and 53 days off, with 164 lb to carry.
    DATA: model 10.4% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 1 Mar Huntingdon Hurdle 25f Good To Soft 1/7; 6 Jun Hexham Hurdle 20.1f Good 5/10; 17 Oct Market Rasen Hurdle 23f Good PU/8
    DATA for: Official rating 92, 6 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Strathcatcha (hrs_52641449) | 6yo M | 143lb | OR 71 | draw 0 | jockey Danny McMenamin | trainer Gary Rutherford (14d 0/4) | headgear - | last run 26 days | form 7PP2-4 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 65.00
    comment: Winless in her last five, Strathcatcha was fourth last time out and second two starts back, but two pulled-up runs before that make her hard to trust.
    DATA: model 2.2% | style Held up (led 4% of runs) | runs in data 5 | last 3: 25 Mar Hexham Hurdle 20.1f Soft PU/13; 11 Apr Newcastle Hurdle 23.7f Good 2/4; 13 Nov Sedgefield Hurdle 21f Good 4/4 fig 62
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 62, 18 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 71, 15 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Pulled up in 2 of its last 5 jumps runs
