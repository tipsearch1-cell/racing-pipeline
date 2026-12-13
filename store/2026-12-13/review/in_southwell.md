# Card review packet: Southwell, 2026-12-13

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
{"meeting": "southwell", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:55 Southwell | race_id rac_32307449057 | Merry Christmas From Southwell Racecourse Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m4f88y | going Good To Soft | Turf | 6 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - It's A Breeze is the only habitual front-runner and may be allowed an easy lead.
- Zamek (hrs_51766519) | 6yo G | 167lb | OR 115 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 9/50) | headgear - | wind surgery | last run 287 days | form /243P- | MARKET 29.8% | 09:00 median 3.00 | Matchbook 3.25 | CHECK (skip line 2.85)
    comment: Zamek ran well earlier in his form, with a second four starts back, a fourth three starts back and a third two starts back, and he has run on today's going before. The big risk is a 287-day absence and a pulled-up effort last time out, with 167 lb to carry.
    DATA: model 34.6% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 19 Jan Lingfield Hurdle 16f Soft 3/18; 1 Mar Huntingdon Hurdle 15.8f Good To Soft PU/7
    DATA against: Returns from a 287-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over fences in our data
- Park Annonciade (hrs_34003032) | 8yo G | 168lb | OR 116 | draw 0 | jockey Tom Cannon | trainer Sarah Humphrey (14d 0/5) | headgear t | last run 42 days | form 12-243 | MARKET 24.1% | 09:00 median 3.75 | Matchbook 4.00
    comment: Park Annonciade is a consistent sort, third last time out and a second three starts back, with a win five starts back, and he has run over today's trip and going before. The main risk is the 168 lb he carries after 42 days off.
    DATA: model 19.9% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 16 May Bangor-on-Dee Chase 17.4f Good 2/6; 12 Oct Worcester Chase 16.5f Good To Soft 4/6; 1 Nov Huntingdon Chase 16.5f Good 3/8 fig 120
    DATA for: Best recent form figure 120, 7 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 116, 6 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 6 lb more than average
- It's A Breeze (hrs_37974853) | 7yo G | 160lb | OR 108 | draw 0 | jockey Jay Tidball(5) | trainer Paul Nicholls (14d 3/23) | headgear t | last run 21 days | form 11232U | MARKET 17.1% | 09:00 median 5.00 | Matchbook 5.90
    comment: In his favour, he was second and third in the two runs before that, and has run over today's trip and going.
    DATA: model 14.7% | style Prominent (led 43% of runs) | runs in data 13 | last 3: 18 Sep Newton Abbot Chase 21f Good 3/3; 28 Oct Newton Abbot Chase 21f Good To Soft 2/6 fig 105; 22 Nov Exeter Chase 19f Good UR/8
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 105, 8 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Thelasthighking (hrs_24228722) | 10yo G | 164lb | OR 112 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Nigel & Willy Twiston-Davies (14d 6/33) | headgear t | last run 61 days | form 46/4-3 | MARKET 12.9% | 09:00 median 7.00 | Matchbook 7.60
    comment: The risk is that he is yet to win in his last four starts and returns after 61 days off.
    DATA: model 16.2% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 23 Mar Kempton Chase 18f Good 4/6; 13 Oct Southwell Chase 20.4f Good 3/4
    DATA against: Last-run finishing speed -6.3% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- The Folkes Tiara (hrs_27566056) | 10yo G | 165lb | OR 113 | draw 0 | jockey Troy Walsh(7) | trainer David Brace (14d 0/3) | headgear - | last run 8 days | form 707-56 | MARKET 8.9% | 09:00 median 10.00 | Matchbook 11.00
    comment: Fit after just eight days off, The Folkes Tiara has run over today's trip and going, and a sixth last time out followed a fifth two starts back, so he needs to step up on that despite being winless in recent starts.
    DATA: model 8.9% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 2 May Punchestown Chase 24.4f Yielding 7/15; 9 Nov Stratford Chase 22.5f Good To Soft 5/8 fig 115; 5 Dec Chepstow Chase 19.5f Good To Soft 6/9 fig 106
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly)
- Hill In Brazil (hrs_49174237) | 6yo M | 149lb | OR 97 | draw 0 | jockey Harry Atkins(5) | trainer Dr Richard Newland (14d 1/14) | headgear - | last run 22 days | form 0/13-P | MARKET 7.1% | 09:00 median 11.50 | Matchbook 15.00
    comment: Pulled up last time out, Hill In Brazil is hard to fancy after just 22 days, though she was third two starts back and a winner three starts back, and she has run on today's going.
    DATA: model 5.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Huntingdon Chase 23.5f Good PU/6
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 97, 13 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 12:25 Southwell | race_id rac_32307450994 | Festive Fixtures At Southwell Racecourse Mares' Handicap Steeple Chase
Chase | Class 5 | 3m0f60y | going Good To Soft | Turf | 6 runners | rating band 0-105 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Seasmoke (hrs_29523333) | 8yo M | 155lb | OR 87 | draw 0 | jockey Gavin Sheehan | trainer Billy Aprahamian (14d 1/6) | headgear tp | last run 31 days | form 3333-6 | MARKET 31.7% | 09:00 median 2.75 | Matchbook 3.10
    comment: Seasmoke is consistent, finishing third in four of her last five starts before a sixth last time out, and she has run over today's trip and going before after 31 days off. Yet to win in that spell, and a weight of 155 lb is the main risk.
    DATA: model 13.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 22 Mar Exeter Chase 24.2f Good 3/5; 11 Apr Newcastle Hurdle 23.7f Good 3/4; 12 Nov Market Rasen Hurdle 23f Good To Soft 6/8 fig 77
    DATA for: Good recent finishing positions
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs
- Gata Ban (hrs_29621935) | 9yo M | 165lb | OR 97 | draw 0 | jockey Richie McLernon | trainer Neil Mulholland (14d 3/35) | headgear p | last run 30 days | form 211431 | MARKET 31.0% | 09:00 median 2.88 | Matchbook 3.10
    comment: Gata Ban arrives in fine heart, a winner last time out, and a third two starts back, with three wins in her last six outings and a fresh 30-day break. She has run over today's trip and going before, though 165 lb is a notable burden.
    DATA: model 40.0% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 23 Aug Worcester Chase 23f Good 4/8; 6 Sep Fontwell Chase 26f Good 3/6; 13 Nov Southwell Chase 24.5f Good 1/5 fig 93
    DATA for: Best recent form figure 93, 12 lb above field average; Official rating 97, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 12 lb more than average
- Ballygelly (hrs_32568557) | 8yo M | 142lb | OR 72 | draw 0 | jockey Lilly Pinchin | trainer Emma-Jane Bishop (14d 1/2) | headgear ht | last run 244 days | form P/U53- | MARKET 20.0% | 09:00 median 4.50 | Matchbook 4.80
    comment: Ballygelly is hard to fancy after 244 days off and a recent record of a pulled up and an unseated before a fifth and a third last time out, yet to win in that spell.
    DATA: model 8.2% | style Held up (led 8% of runs) | runs in data 2 | last 3: 16 Mar Plumpton Chase 25.7f Good To Soft 5/7; 13 Apr Fakenham Chase 24.2f Good 3/5
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 72, 13 lb below field average; Returns from a 244-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Voleur de Terres (hrs_34961668) | 8yo M | 146lb | OR 78 | draw 0 | jockey Lee Edwards | trainer Claire Dyson (14d 0/3) | headgear - | last run 296 days | form P6411- | MARKET 11.5% | 09:00 median 7.00 | Matchbook 9.20
    comment: Won her last two starts, but that was 296 days ago, and she steps back up carrying 146 lb off an official mark of 78.
    DATA: model 17.9% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 22 Jan Huntingdon Chase 23.6f Soft 4/8; 12 Feb Leicester Chase 20.1f Heavy 1/6; 20 Feb Warwick Chase 24f Soft 1/6
    DATA for: Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 78, 7 lb below field average; Returns from a 296-day break
- Walkingtheline (hrs_40591943) | 6yo M | 144lb | OR 76 | draw 0 | jockey Toby Wynne | trainer Steph Cameron (14d 0/2) | headgear ht | last run 30 days | form -12P55 | MARKET 3.3% | 09:00 median 26.00 | Matchbook 30.00
    comment: The risk is her recent form, with two fifths in her last two starts and a pulled up before that.
    DATA: model 2.4% | style Held up (led 4% of runs) | runs in data 3 | last 3: 1 Jul Worcester Hurdle 16f Good PU/11; 16 Jul Worcester Hurdle 23f Good 5/5; 13 Nov Southwell Chase 24.5f Good 5/5 fig 72
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 72, 9 lb below field average; Official rating 76, 9 lb below field average; Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Miss Kassiopi (hrs_38130631) | 7yo M | 168lb | OR 100 | draw 0 | jockey Ben Poste | trainer Max Young (14d 0/3) | headgear - | last run 48 days | form -721P6 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 50.00
    comment: The risk is a sixth last time out and a pulled up two starts back, plus 48 days off and 168 lb.
    DATA: model 18.5% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 3 Jul Newton Abbot Hurdle 21.6f Good 1/6; 12 Jul Stratford Hurdle 18.7f Good To Firm PU/8; 26 Oct Hereford Hurdle 19.5f Good To Firm 6/12
    DATA for: Official rating 100, 15 lb above field average
    DATA against: Last-run finishing speed -3.6% vs that field (faded); Carries 15 lb more than average; Pulled up in 1 of its last 5 jumps runs; First run over fences in our data

## 12:55 Southwell | race_id rac_32307452931 | Conference And Events At Southwell Racecourse Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f182y | going Good To Soft | Turf | 14 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- County Prospect (hrs_17396409464) | 4yo G | 158lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 4/19) | headgear - | last run 308 days | form 1- | MARKET 59.3% | 09:00 median 1.40 | Matchbook 1.49
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (4/19), last 14 days
    DATA against: Returns from a 308-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Pride Hill (hrs_59742109) | 5yo G | 158lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 9/50) | headgear - | last run 42 days | form 4-3 | MARKET 24.2% | 09:00 median 3.00 | Matchbook 4.10
    DATA: model 14.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 8 Mar Warwick NH Flat 16f Good To Soft 4/10; 1 Nov Worcester Hurdle 16f Good To Soft 3/16 fig 112
    DATA for: Best recent form figure 112, 9 lb above field average; Last-run finishing speed +4.7% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Mirage d'Alene (hrs_17395341432) | 4yo G | 158lb | OR - | draw 0 | jockey James Bowen | trainer Warren Greatrex (14d 2/14) | headgear - | last run 30 days | form 1-3 | MARKET 4.6% | 09:00 median 13.00 | Matchbook 27.00
    DATA: model 5.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 13 Nov Southwell NH Flat 16f Good 3/7 fig 104
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Micky Haller (hrs_17394063757) | 4yo G | 158lb | OR - | draw 0 | jockey Kielan Woods | trainer Dan Skelton (14d 20/91) | headgear - | last run 17 days | form 1-5 | MARKET 2.8% | 09:00 median 20.00 | Matchbook 55.00
    DATA: model 5.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 26 Nov Market Rasen NH Flat 16.5f Good To Soft 5/9 fig 101
    DATA for: Trainer 22% wins (20/91), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Mamucka (hrs_17396848567) | 4yo G | 158lb | OR - | draw 0 | jockey Troy Walsh(10) | trainer Olly Murphy (14d 9/50) | headgear - | last run - days | form - | MARKET 2.3% | 09:00 median 21.00 | Matchbook 90.00
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Admiral Bonzo (hrs_17396327067) | 4yo G | 158lb | OR - | draw 0 | jockey Robert Dunne | trainer Dan Skelton (14d 20/91) | headgear - | last run 12 days | form 5-45 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 85.00
    DATA: model 5.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Dec Southwell Hurdle 16f Good To Soft 5/13 fig 100
    DATA for: Trainer 22% wins (20/91), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Kasgani (hrs_44540734) | 4yo G | 158lb | OR - | draw 0 | jockey Oakley Brown(5) | trainer Declan Carroll (14d 1/6) | headgear - | last run 22 days | form 6 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 190.00
    DATA: model 14.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 7 Oct Nottingham Flat 10.2f Good To Soft 7/13; 27 Oct Catterick Flat 12f Soft 2/10 fig 68; 21 Nov Huntingdon Hurdle 16f Good 6/13
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Rio Blue (hrs_17395539602) | 4yo G | 158lb | OR - | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 20/91) | headgear ht | last run 9 days | form 58 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 280.00
    DATA: model 5.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 18 Nov Hexham NH Flat 16f Good To Soft 5/7 fig 101; 4 Dec Uttoxeter Hurdle 16f Good To Soft 8/14 fig 93
    DATA for: Trainer 22% wins (20/91), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Shimla (hrs_17396849610) | 4yo F | 151lb | OR - | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/19) | headgear - | last run - days | form - | MARKET 0.7% | 09:00 median 76.00 | Matchbook 280.00
    DATA: model 7.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 19 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Order Driven (hrs_62235768) | 4yo G | 158lb | OR - | draw 0 | jockey Richie McLernon | trainer Sam England (14d 4/12) | headgear - | last run 25 days | form 672-9 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 280.00
    DATA: model 8.4% | style Held up (led 4% of runs) | runs in data 4 | last 3: 26 Mar Warwick NH Flat 16f Good 7/11; 9 Apr Taunton NH Flat 16.5f Good 2/7; 18 Nov Hexham Hurdle 16f Good To Soft 9/9
    DATA for: Trainer 33% wins (4/12), last 14 days
    DATA against: Last-run finishing speed -3.6% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Dressforsuccess (hrs_17394068972) | 4yo G | 158lb | OR - | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 20/91) | headgear - | last run 19 days | form 50 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 5.8% | style Unknown | runs in data 2 | last 3: 21 Oct Worcester NH Flat 16f Good To Soft 5/6 fig 100; 24 Nov Southwell Hurdle 16f Good 11/12
    DATA for: Trainer 22% wins (20/91), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Dernier Set (hrs_64388702) | 4yo G | 158lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 3/19) | headgear - | last run 28 days | form 640 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 4.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 May Fontwell NH Flat 17.7f Good 6/12; 29 Oct Stratford Hurdle 16.5f Good To Soft 4/9; 15 Nov Cheltenham Hurdle 16.5f Good 10/11
- From The Shadows (hrs_17395795137) | 5yo G | 158lb | OR - | draw 0 | jockey Kevin Brogan | trainer Jonathan Barlow (14d 0/1) | headgear - | last run 22 days | form 4PP-9 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 440.00
    DATA: model 4.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 21 Nov Huntingdon Hurdle 16f Good 9/13
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lady Tara (hrs_17395938028) | 7yo M | 151lb | OR - | draw 0 | jockey David Bass | trainer Richard Phillips (14d 0/7) | headgear - | last run 19 days | form 9 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 480.00
    DATA: model 3.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Nov Southwell Hurdle 16f Good 9/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Aged 7, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 1:25 Southwell | race_id rac_32307454868 | New Years Family Race Day Mares' Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f88y | going Good To Soft | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Ms des Fois, Sapphos Word). A fair, even gallop is most likely.
- Sapphos Word (hrs_50667085) | 5yo M | 158lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 4/19) | headgear t | wind surgery | last run 53 days | form 1/22-2 | MARKET 54.6% | 09:00 median 1.53 | Matchbook 1.70
    DATA: model 18.2% | style Leader (led 57% of runs) | runs in data 1 | last 3: 21 Oct Worcester Hurdle 16f Good To Soft 2/10 fig 103
    DATA for: Best recent form figure 103, 9 lb above field average; Trainer 21% wins (4/19), last 14 days; Last-run finishing speed +5.9% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Blue Skies Ahead (hrs_44975063) | 6yo M | 158lb | OR - | draw 0 | jockey Sean Bowen | trainer David Killahena & Graeme McPherson (14d 0/9) | headgear t | last run 203 days | form /51-26 | MARKET 12.6% | 09:00 median 6.50 | Matchbook 7.60
    DATA: model 12.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 13 Apr Hexham NH Flat 16.2f Good 1/7; 2 May Hexham Hurdle 16.2f Good 2/8; 24 May Uttoxeter Hurdle 19.9f Good 6/7
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -7.0% vs that field (faded); Returns from a 203-day break
- Music Maker (hrs_17394325550) | 4yo F | 158lb | OR - | draw 0 | jockey Bryan Carver | trainer Alex Hales (14d 1/11) | headgear - | last run 41 days | form 1-5 | MARKET 9.3% | 09:00 median 8.50 | Matchbook 10.50
    DATA: model 8.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Nov Southwell NH Flat 16f Good 5/12 fig 101
    DATA for: Best recent form figure 101, 7 lb above field average; Last-run finishing speed +4.7% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Milly Ocean (hrs_62645513) | 4yo F | 158lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 6/34) | headgear - | last run 44 days | form 41-39 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 15.00
    DATA: model 10.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 22 Apr Ludlow NH Flat 15.8f Good 1/14; 10 Oct Chepstow NH Flat 16.1f Good To Soft 3/8; 30 Oct Uttoxeter Hurdle 16f Good 9/13
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -2.4% vs that field (faded)
- Golden Bouquet (hrs_64522969) | 4yo F | 158lb | OR - | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 5/24) | headgear - | last run 24 days | form 45 | MARKET 5.9% | 09:00 median 12.00 | Matchbook 18.50
    DATA: model 15.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 11 May Southwell NH Flat 15.8f Good 4/10; 19 Nov Warwick Hurdle 19f Soft 5/10
    DATA for: Trainer 21% wins (5/24), last 14 days
    DATA against: Last-run finishing speed -4.3% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- It Takes Two (hrs_62645534) | 4yo F | 158lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 0/17) | headgear - | last run 30 days | form 5-24 | MARKET 5.4% | 09:00 median 13.00 | Matchbook 21.00
    DATA: model 12.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Mar Huntingdon NH Flat 15.8f Good 5/14; 11 May Southwell NH Flat 15.8f Good 2/10; 13 Nov Southwell Hurdle 16f Good 4/7 fig 94
    DATA against: Trainer 0 wins from 17 runs, last 14 days
- Ms des Fois (hrs_60722522) | 4yo F | 158lb | OR - | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 4/15) | headgear t (1st time) | last run 274 days | form 54- | MARKET 2.5% | 09:00 median 29.00 | Matchbook 48.00
    DATA: model 9.1% | style Leader (led 38% of runs) | runs in data 2 | last 3: 14 Feb Ascot NH Flat 15.7f Good To Soft 5/9; 14 Mar Fontwell NH Flat 17.7f Soft 4/5
    DATA for: Trainer 27% wins (4/15), last 14 days; First-time headgear
    DATA against: Returns from a 274-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- The Dancing Blue (hrs_60343318) | 5yo M | 158lb | OR - | draw 0 | jockey Lilly Pinchin | trainer Emma-Jane Bishop (14d 1/2) | headgear h | last run 35 days | form 2-7 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 130.00
    DATA: model 3.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Nov Ffos Las NH Flat 16f Soft 7/9 fig 83
    DATA against: Best recent form figure 83, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Astroscope (hrs_50065568) | 6yo M | 158lb | OR - | draw 0 | jockey Cian Murphy(7) | trainer Hayley Burton (14d 2/5) | headgear tp (1st time) | last run 661 days | form P/ | MARKET 0.7% | 09:00 median 101.00 | Matchbook 280.00
    DATA: model 7.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 40% wins (2/5), last 14 days; First-time headgear
    DATA against: Returns from a 661-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Aunt Gallie (hrs_63171633) | 5yo M | 158lb | OR - | draw 0 | jockey Nick Slatter(3) | trainer David Killahena & Graeme McPherson (14d 0/9) | headgear - | last run 15 days | form 8-76 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 340.00
    DATA: model 2.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 1 Apr Southwell NH Flat 15.8f Good 8/10; 28 Oct Huntingdon NH Flat 16f Good 7/9 fig 87; 28 Nov Doncaster Hurdle 19.5f Good To Soft 6/7
    DATA against: Best recent form figure 87, 7 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -2.3% vs that field (faded); Poor recent finishing positions

## 1:59 Southwell | race_id rac_32307456805 | Book The Bistro In Sherwoods Restaurant Handicap Hurdle Race
Hurdle | Class 5 | 1m7f182y | going Good To Soft | Turf | 12 runners | rating band 0-100 | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Mayday Games, Battle of Omdurman, Mc'flo). A contested lead should set things up for horses coming from behind.
- Mayday Games (hrs_39334232) | 7yo G | 163lb | OR 95 | draw 0 | jockey Kielan Woods | trainer Shaun Lycett (14d 0/2) | headgear - | last run 57 days | form -17314 | MARKET 24.9% | 09:00 median 3.25 | Matchbook 3.65 | CHECK (skip line 3.09)
    comment: Mayday Games was fourth last time out, with a winner two starts back and another five starts back, so the recent form has a bit of substance, and he has run over today's trip.
    DATA: model 25.9% | style Leader (led 79% of runs) | runs in data 5 | last 3: 20 Aug Stratford Hurdle 16.3f Good To Firm 3/11; 5 Sep Stratford Hurdle 16.3f Good 1/9; 17 Oct Stratford Hurdle 16.5f Good 4/7 fig 91
    DATA for: Official rating 95, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Pace: likely to be taken on for the lead
- Battle of Omdurman (hrs_37052330) | 5yo G | 155lb | OR 87 | draw 0 | jockey Sean Bowen | trainer Deborah Cole (14d 2/2) | headgear t | last run 40 days | form 3365-9 | MARKET 16.6% | 09:00 median 5.00 | Matchbook 5.40
    comment: Beaten into ninth last time out after a fifth and a sixth before that, Battle of Omdurman is yet to win in his last five starts, though he has a pair of thirds further back and has run over today's trip and going.
    DATA: model 7.6% | style Leader (led 57% of runs) | runs in data 1 | last 3: 3 Nov Warwick Hurdle 16f Good 9/11 fig 70
    DATA against: Best recent form figure 70, 18 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Last-run finishing speed -3.7% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Hijo de La Luna (hrs_34774964) | 6yo G | 154lb | OR 86 | draw 0 | jockey Jack Quinlan | trainer Simon West (14d 0/1) | headgear v | last run 16 days | form 5-4343 | MARKET 14.5% | 09:00 median 5.50 | Matchbook 6.40
    comment: Hijo de La Luna has been consistent, finishing third last time out, a fourth two starts back and a third three starts back, and he is fresh from a 16-day break having run over today's trip.
    DATA: model 6.1% | style Held up (led 4% of runs) | runs in data 15 | last 3: 16 Sep Kelso Hurdle 18.1f Good To Firm 3/8; 29 Sep Sedgefield Hurdle 19.9f Good 4/8; 27 Nov Doncaster Hurdle 16.5f Good 3/9 fig 85
    DATA for: Good recent finishing positions; Pace: a contested lead should suit its hold-up style
- Alba Crus (hrs_51766547) | 5yo G | 164lb | OR 96 | draw 0 | jockey James Bowen | trainer Warren Greatrex (14d 2/14) | headgear h (1st time) | wind surgery | last run 32 days | form 34-9UP | MARKET 7.0% | 09:00 median 11.00 | Matchbook 14.00
    comment: He's winless in recent starts and pulled up last time, but 32 days off and a 110 rating against an official 96 point to a bounce-back.
    DATA: model 10.9% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 5 May Ffos Las Hurdle 20f Good 9/10; 22 May Worcester Chase 16.5f Good UR/5; 11 Nov Warwick Chase 16f Good PU/6
    DATA for: Official rating 96, 7 lb above field average; First-time headgear
    DATA against: Poor recent finishing positions; Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Mc'flo (hrs_52021319) | 5yo M | 144lb | OR 76 | draw 0 | jockey Lewis Saunders(5) | trainer Anthony Carson (14d 0/1) | headgear - | last run 10 days | form P58423 | MARKET 6.4% | 09:00 median 12.00 | Matchbook 15.50
    comment: Mc'flo is winless in her last six, though she arrives in decent heart with a third last time out and a second two starts back, only ten days after her latest run.
    DATA: model 8.2% | style Leader (led 63% of runs) | runs in data 14 | last 3: 19 Oct Plumpton Hurdle 16f Good 4/6 fig 56; 1 Nov Huntingdon Hurdle 16f Good 2/5 fig 86; 3 Dec Leicester Hurdle 15.5f Soft (g/s Places (straight) Good, G/f Places (r)) 3/4 fig 71
    DATA for: Recent figures 10 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 13 lb less than average
    DATA against: Official rating 76, 13 lb below field average; Pace: likely to be taken on for the lead
- Castle Quarter (hrs_15233358) | 10yo G | 148lb | OR 80 | draw 0 | jockey Richie McLernon | trainer Neil Mulholland (14d 3/35) | headgear v | last run 33 days | form 530238 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 16.00
    comment: Winless in his last six and beaten into eighth last time out, Castle Quarter is hard to fancy, though a third two starts back and a second three starts back show he can get involved, and he has run over today's trip and going.
    DATA: model 11.9% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 25 Sep Worcester Hurdle 16f Good 2/9; 15 Oct Fontwell Hurdle 17.5f Good To Soft 3/9 fig 82; 10 Nov Lingfield Hurdle 16f Good 8/9
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 82, 6 lb below field average; Official rating 80, 9 lb below field average; Last-run finishing speed -6.7% vs that field (faded); Aged 10, older than most of this field
- One More Chrome (hrs_42452039) | 4yo G | 167lb | OR 99 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 20/91) | headgear - | last run 25 days | form 070 | MARKET 5.9% | 09:00 median 9.00 | Matchbook 27.00
    comment: One More Chrome is winless in his last three, unplaced last time out and a seventh two starts back, though he has run over today's trip and returns after 25 days off.
    DATA: model 3.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 7 Oct Worcester Hurdle 16f Good 10/12; 22 Oct Ffos Las Hurdle 16f Soft 7/11 fig 97; 18 Nov Ffos Las Hurdle 20f Good To Soft 11/12
    DATA for: Best recent form figure 97, 9 lb above field average; Official rating 99, 10 lb above field average; Trainer 22% wins (20/91), last 14 days
    DATA against: Poor recent finishing positions; Carries 10 lb more than average
- Diamond Egg (hrs_28294462) | 8yo G | 158lb | OR 90 | draw 0 | jockey Kevin Brogan | trainer Neil Mulholland (14d 3/35) | headgear ht | last run 71 days | form 60P2/5 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 16.50
    comment: The main risk is 158 lb on his back after 71 days off.
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 3 Oct Fontwell Hurdle 17.7f Good 5/8
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Golden Wings (hrs_58315971) | 5yo M | 168lb | OR 100 | draw 0 | jockey Joe Anderson(3) | trainer Grace Harris (14d 1/7) | headgear - | last run 23 days | form -07086 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 24.00
    comment: Golden Wings has been well beaten in recent starts, with a sixth last time out and a seventh four runs back, but she has run over today's trip and returns after 23 days.
    DATA: model 5.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 28 Aug Down Royal Hurdle 17.4f Good 11/14; 1 Oct Clonmel Hurdle 19.7f Good 8/11; 20 Nov Chepstow Hurdle 16f Soft 6/10 fig 96
    DATA for: Best recent form figure 96, 8 lb above field average; Official rating 100, 11 lb above field average
    DATA against: Poor recent finishing positions; Carries 11 lb more than average
- Troy Story (hrs_43637076) | 4yo G | 158lb | OR 90 | draw 0 | jockey Lee Edwards | trainer Dave Roberts (14d 0/1) | headgear ht | wind surgery | last run 19 days | form 0558 | MARKET 3.1% | 09:00 median 21.00 | Matchbook 42.00
    comment: Troy Story is winless in his last four, finishing eighth last time out, with a fifth two starts back and another fifth three starts back, and he carries 158 lb off an official mark of 90.
    DATA: model 2.7% | style Held up (led 3% of runs) | runs in data 6 | last 3: 4 Oct Uttoxeter Hurdle 15.8f Good 5/8; 17 Oct Market Rasen Hurdle 16.5f Good 5/8 fig 92; 24 Nov Southwell Hurdle 16f Good 8/14 fig 76
    DATA for: Best recent form figure 92, 4 lb above field average; Pace: a contested lead should suit its hold-up style
- Avatar Jet (hrs_36387323) | 5yo G | 166lb | OR 98 | draw 0 | jockey Oakley Brown(5) | trainer Declan Carroll (14d 1/6) | headgear - | last run 19 days | form P45 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 36.00
    DATA: model 6.3% | style Held up (led 4% of runs) | runs in data 13 | last 3: 7 Nov Uttoxeter Hurdle 16f Good PU/13; 14 Nov Uttoxeter Hurdle 16f Good 4/7 fig 84; 24 Nov Southwell Hurdle 16f Good 5/12 fig 91
    DATA for: Official rating 98, 9 lb above field average; Pace: a contested lead should suit its hold-up style
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Bargain Hunter (hrs_49974505) | 5yo G | 142lb | OR 70 | draw 0 | jockey Nick Slatter(3) | trainer D. J. Jeffreys (14d 0/4) | headgear - | last run 29 days | form 890-P0 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 44.00
    DATA: model 6.0% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 18 Mar Huntingdon Hurdle 15.8f Good 11/12; 19 Jun Market Rasen Hurdle 20.6f Good PU/10; 14 Nov Uttoxeter Hurdle 16f Good 10/12
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 70, 19 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs

## 2:34 Southwell | race_id rac_32307458742 | Southwell Racecourse Hospitality And Sponsorship Novices' Limited Handicap Hurdle Race
Hurdle | Class 5 | 3m0f60y | going Good To Soft | Turf | 7 runners | rating band 0-95 | age 3yo+
DATA pace: Lone leader - I Love You Sivola is the only habitual front-runner and may be allowed an easy lead.
- I Love You Sivola (hrs_29647457) | 8yo G | 166lb | OR 89 | draw 0 | jockey David Bass | trainer Max Comley (14d 0/19) | headgear p | last run 37 days | form -1D411 | MARKET 38.0% | 09:00 median 2.38 | Matchbook 2.52
    DATA: model 50.5% | style Leader (led 43% of runs) | runs in data 8 | last 3: 1 Nov Worcester Hurdle 23f Good To Soft 4/9 fig 74; 3 Nov Warwick Chase 25.5f Good 1/3 fig 80; 6 Nov Fontwell Hurdle 26f Good 1/4 fig 79
    DATA for: Best recent form figure 80, 7 lb above field average; Official rating 89, 11 lb above field average; Last-run finishing speed +6.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Trainer 0 wins from 19 runs, last 14 days; Carries 11 lb more than average
- Ballela Blaze (hrs_34373787) | 8yo G | 161lb | OR 84 | draw 0 | jockey Jack Quinlan | trainer Thomas Gallagher (14d 0/0) | headgear - | last run 156 days | form 322/27 | MARKET 19.7% | 09:00 median 4.50 | Matchbook 4.90
    comment: The risk is a 156-day absence after a seventh last time out, with 161 lb to carry.
    DATA: model 16.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 11 May Southwell Hurdle 20.4f Good 3/10; 10 Jul Worcester Hurdle 23f Good 7/9
    DATA for: Official rating 84, 6 lb above field average
    DATA against: Carries 6 lb more than average; Returns from a 156-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Smart Bucks (hrs_46850839) | 6yo G | 146lb | OR 69 | draw 0 | jockey Miss Natasha Cookson(7) | trainer Philip Kirby (14d 2/14) | headgear p | last run 18 days | form 2674-8 | MARKET 18.9% | 09:00 median 4.50 | Matchbook 5.30
    comment: Without a win in his last five starts, Smart Bucks was eighth last time out and has finished no better than a fourth in his last four, so he is hard to fancy.
    DATA: model 11.2% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 24 Feb Catterick Hurdle 25.3f Good To Soft 7/9; 19 Mar Sedgefield Hurdle 27f Good 4/7; 25 Nov Wetherby Hurdle 24f Good 8/12 fig 64
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 64, 9 lb below field average; Official rating 69, 9 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Moorhead (hrs_62393898) | 4yo G | 162lb | OR 86 | draw 0 | jockey Tom Midgley(3) | trainer Mark Walford (14d 2/16) | headgear - | last run 34 days | form 23-890 | MARKET 16.5% | 09:00 median 5.50 | Matchbook 5.80
    comment: Moorhead was second five starts back and a third four starts back before three poor runs, and he's been off 34 days to freshen up.
    DATA: model 5.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 22 Oct Carlisle Hurdle 17f Good 8/13; 2 Nov Southwell Hurdle 16f Good 9/14; 9 Nov Carlisle Hurdle 17f Good To Soft 13/14
    DATA for: Official rating 86, 8 lb above field average
    DATA against: Poor recent finishing positions; Carries 7 lb more than average
- Eyeeye (hrs_30455124) | 6yo G | 158lb | OR 81 | draw 0 | jockey Mr Henry Bailey(7) | trainer Clare Ellam (14d 0/1) | headgear - | last run 12 days | form 847975 | MARKET 4.5% | 09:00 median 19.00 | Matchbook 23.00
    comment: Eyeeye has run over today's trip and going and is fit after a 12-day break, with a fifth last time out his best finish since a fourth five starts back, though he is yet to win in his last six starts.
    DATA: model 5.9% | style Midfield (led 5% of runs) | runs in data 12 | last 3: 24 Nov Southwell Hurdle 24.5f Good 9/9 fig 76; 27 Nov Doncaster Hurdle 19.5f Good 7/8 fig 71; 1 Dec Southwell Hurdle 20.5f Good To Soft 5/9 fig 73
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Dusky Spyglass (hrs_34252820) | 8yo M | 146lb | OR 69 | draw 0 | jockey Tom Broughton(3) | trainer Mike Murphy (14d 2/7) | headgear htp (1st time) | last run 37 days | form 4P-5PP | MARKET 1.2% | 09:00 median 51.00 | Matchbook 150.00
    comment: A fifth three starts back shows she can run a race.
    DATA: model 3.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 9 Sep Sedgefield Hurdle 19.9f Good 5/7; 13 Oct Southwell Hurdle 20.4f Good PU/11; 6 Nov Fontwell Hurdle 17.5f Good PU/10
    DATA for: Trainer 29% wins (2/7), last 14 days; Carries 9 lb less than average; First-time headgear
    DATA against: Official rating 69, 9 lb below field average; Pulled up in 3 of its last 4 jumps runs
- As Good As Can Be (hrs_39699002) | 6yo G | 145lb | OR 65 | draw 0 | jockey Lee Edwards | trainer Claire Dyson (14d 0/3) | headgear - | last run 365 days | form P8/PP- | MARKET 1.2% | 09:00 median 51.00 | Matchbook 130.00
    comment: Unexposed and open to improvement, this gelding has had a year off since last seen, pulling up last time out and again two starts back, with an eighth three starts back his best finish. He is yet to win in recent starts and carries 145 lb.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 65, 13 lb below field average; Returns from a 365-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 3:09 Southwell | race_id rac_32307460679 | Golf And Gallop At Southwell Golf Club Conditional Jockeys' Handicap Hurdle Race
Hurdle | Class 4 | 2m4f88y | going Good To Soft | Turf | 11 runners | rating band 0-110 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- The Boss Bear (hrs_51735887) | 6yo G | 165lb | OR 107 | draw 0 | jockey Toby McCain-Mitchell | trainer James Owen (14d 7/44) | headgear - | last run 19 days | form P88-43 | MARKET 35.5% | 09:00 median 2.25 | Matchbook 2.70
    comment: Third last time out and a fourth two starts back show The Boss Bear is heading the right way, and he has run over today's trip and going, but he is still winless in his last five and shoulders 165 lb off an official mark of 107.
    DATA: model 15.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 6 Apr Plumpton Hurdle 20.5f Good 8/12; 2 Nov Plumpton Hurdle 20.5f Good 4/7 fig 106; 24 Nov Southwell Hurdle 20.5f Good 3/15 fig 105
    DATA for: Best recent form figure 106, 4 lb above field average
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Mulinas (hrs_37890601) | 7yo G | 165lb | OR 107 | draw 0 | jockey Jay Tidball | trainer Paul Nicholls (14d 3/23) | headgear - | last run 23 days | form /P63-4 | MARKET 19.4% | 09:00 median 4.33 | Matchbook 4.90
    comment: Mulinas has been creeping forward, with a fourth last time out and a third two starts back, and he has run over today's trip and going before after 23 days off.
    DATA: model 3.6% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 17 Feb Newbury Hurdle 16.3f Soft 6/11; 27 Feb Newbury Hurdle 20.5f Good To Soft 3/6; 20 Nov Chepstow Hurdle 19.5f Soft 4/11 fig 106
    DATA for: Best recent form figure 106, 4 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Eustace Grenier (hrs_58686873) | 5yo G | 166lb | OR 108 | draw 0 | jockey Lewis Saunders(3) | trainer Olly Murphy (14d 9/50) | headgear - | last run 44 days | form 43-450 | MARKET 11.3% | 09:00 median 7.50 | Matchbook 8.40
    comment: Eustace Grenier has been consistent without a win, finishing a fourth five starts back, a third four starts back, a fourth three starts back and a fifth two starts back, though he was unplaced last time out after 44 days off.
    DATA: model 11.2% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 22 May Worcester Hurdle 16f Good 4/10; 7 Oct Worcester Hurdle 16f Good 5/12; 30 Oct Uttoxeter Hurdle 20f Good 10/15 fig 97
    DATA against: Best recent form figure 97, 5 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Glance of Glory (hrs_51988937) | 6yo G | 164lb | OR 106 | draw 0 | jockey Beau Morgan | trainer Martin Keighley (14d 0/14) | headgear p | last run 47 days | form F8-31F | MARKET 10.4% | 09:00 median 8.00 | Matchbook 9.20
    DATA: model 15.3% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 15 Sep Uttoxeter Hurdle 19.9f Good 3/12; 3 Oct Fontwell Hurdle 21.7f Good 1/4; 27 Oct Bangor-on-Dee Hurdle 23f Good F/9
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Fell or unseated in 2 of its last 5 jumps runs
- Eton Mes (hrs_40394375) | 5yo G | 169lb | OR 111 | draw 0 | jockey Ellis Collier | trainer David Pipe (14d 1/14) | headgear tp | last run 30 days | form 135-20 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 15.50
    comment: Eton Mes has a solid profile, with a second two starts back and a win five starts back, and he has run over today's trip and going before after 30 days off. The main risk is an unplaced run last time out, while top weight of 169 lb adds to the task.
    DATA: model 10.3% | style Held up (led 3% of runs) | runs in data 7 | last 3: 17 Mar Exeter Hurdle 21.6f Good To Soft 5/11; 28 Oct Newton Abbot Hurdle 17f Good To Soft 2/8 fig 113; 13 Nov Cheltenham Hurdle 21f Good 16/18 fig 103
    DATA for: Best recent form figure 113, 11 lb above field average; Official rating 111, 6 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -2.4% vs that field (faded); Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Loulou Madrik (hrs_50433061) | 5yo G | 160lb | OR 102 | draw 0 | jockey Tom Midgley | trainer Mark Walford (14d 2/16) | headgear t | last run 23 days | form 52-754 | MARKET 5.6% | 09:00 median 15.00 | Matchbook 17.50
    DATA: model 10.3% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 10 Oct Hexham Chase 24.2f Good 7/9; 27 Oct Newcastle Chase 20f Good 5/6 fig 96; 20 Nov Catterick Hurdle 25.5f Good 4/8 fig 99
- Getaway With You (hrs_29552600) | 8yo G | 147lb | OR 89 | draw 0 | jockey Nick Slatter | trainer David Killahena & Graeme McPherson (14d 0/9) | headgear tp | last run 29 days | form -77724 | MARKET 3.9% | 09:00 median 20.00 | Matchbook 27.00
    comment: Winless in his last five, with three sevenths in that spell, Getaway With You is hard to fancy, though a fourth last time out and a second two starts back show some bite, and he has run over today's trip and going.
    DATA: model 6.9% | style Prominent (led 5% of runs) | runs in data 12 | last 3: 7 Oct Worcester Hurdle 20f Good 7/10; 21 Oct Worcester Hurdle 20f Good To Soft 2/8 fig 91; 14 Nov Uttoxeter Hurdle 20f Good 4/8 fig 88
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 91, 11 lb below field average; Official rating 89, 16 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Easy To Follow (hrs_33479005) | 8yo M | 164lb | OR 106 | draw 0 | jockey Hugh Horgan(3) | trainer Olly Murphy (14d 9/50) | headgear - | last run 24 days | form 24P-25 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 40.00
    comment: Two seconds in her last five, the latest a runner-up effort two starts back, and she has run over today's trip and on this going before, returning after 24 days. Fifth last time and yet to win in that spell is the risk, plus 164 lb on her back.
    DATA: model 8.0% | style Held up (led 8% of runs) | runs in data 3 | last 3: 22 Jan Huntingdon Chase 23.6f Soft PU/4; 14 May Perth Hurdle 20.2f Good To Soft 2/5; 19 Nov Warwick Hurdle 21f Soft 5/9
    DATA against: Last-run finishing speed -2.8% vs that field (faded); Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Full Monty (hrs_36387015) | 8yo G | 162lb | OR 104 | draw 0 | jockey Tom Broughton | trainer Fergal O'Brien (14d 6/34) | headgear t | last run 555 days | form 74/2F- | MARKET 2.3% | 09:00 median 29.00 | Matchbook 55.00
    comment: Full Monty fell last time out and returns after 555 days off, which makes him hard to fancy, though he has run over today's trip and was second the start before that fall.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 555-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Carrigane (hrs_61276621) | 6yo G | 166lb | OR 108 | draw 0 | jockey Finn Lambert | trainer Tom Ellis (14d 0/19) | headgear - | last run 29 days | form 3-2486 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 100.00
    comment: Carrigane is winless in his last five and has slipped to a sixth last time out, and an eighth two starts back, so he is hard to fancy; he does carry 166 lb off 108. On the plus side, he has run over today's trip and going, and a second and a third sit further back in the form.
    DATA: model 7.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 15 Jun Kilbeggan Chase 20f Good 4/12; 4 Aug Roscommon Hurdle 20.2f Yielding To Soft 8/16; 14 Nov Uttoxeter Hurdle 16f Good 6/7
    DATA against: Trainer 0 wins from 19 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 3 runs; Pace: steady gallop likely, hard to come from off the pace
- Greatness Awaits (hrs_25795413) | 7yo G | 168lb | OR 110 | draw 0 | jockey Calum Hogan | trainer Sarah Humphrey (14d 0/5) | headgear tb | last run 7 days | form 5740-6 | MARKET 0.8% | 09:00 median 66.00 | Matchbook 240.00
    comment: Quick back-up after a sixth seven days ago, Greatness Awaits has run over today's trip and on this going before, and he's fit and ready.
    DATA: model 3.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 6 Dec Huntingdon Hurdle 20.5f Good 6/6
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
