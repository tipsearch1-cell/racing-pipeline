# Card review packet: Catterick, 2026-12-17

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
{"meeting": "catterick", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:04 Catterick | race_id rac_32307786095 | AJA Amateur Jockeys' Handicap Hurdle Race (Go North Brindisi Breeze Series Qualifier)
Hurdle | Class 5 | 3m1f71y | going Good | Turf | 10 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Lights Are Green is the only habitual front-runner and may be allowed an easy lead.
- Lipati (hrs_17394663482) | 4yo G | 168lb | OR 96 | draw 0 | jockey Mr Thomas Easterby(5) | trainer Tim Easterby (14d 0/7) | headgear - | last run 12 days | form 3-444 | MARKET 18.6% | 09:00 median 4.50 | Matchbook 5.20 | CHECK (skip line 4.27)
    comment: Lipati is consistent, finishing fourth last time out, fourth two starts back, fourth three starts back and third four starts back, and he is fit after just 12 days off.
    DATA: model 7.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 6 Nov Hexham Hurdle 20f Good 4/9; 20 Nov Catterick Hurdle 19.5f Good 4/6 fig 94; 5 Dec Wetherby Hurdle 16f Good 4/8 fig 96
    DATA for: Best recent form figure 96, 18 lb above field average; Official rating 96, 12 lb above field average
    DATA against: Carries 12 lb more than average
- Copper Beach (hrs_28220220) | 9yo G | 166lb | OR 93 | draw 0 | jockey Craig Thornton(7) | trainer Joel Parkinson & Sue Smith (14d 1/12) | headgear p (1st time) | last run 165 days | form 2/1259 | MARKET 17.4% | 09:00 median 5.00 | Matchbook 5.30
    comment: The risk is a ninth last time out and 165 days off, which raises fitness questions under 166 lb.
    DATA: model 24.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 23 May Bangor-on-Dee Hurdle 19.6f Good 2/9; 9 Jun Southwell Hurdle 24.3f Good 5/12; 5 Jul Market Rasen Hurdle 23.1f Good 9/12
    DATA for: Official rating 93, 10 lb above field average; First-time headgear
    DATA against: Carries 10 lb more than average; Returns from a 165-day break
- Rebel Intentions (hrs_27846609) | 9yo G | 151lb | OR 78 | draw 0 | jockey Miss Ellie Callwood(5) | trainer Annabelle Sowray (14d 0/0) | headgear tp | last run 15 days | form 2P65-6 | MARKET 13.6% | 09:00 median 6.00 | Matchbook 7.20
    comment: Rebel Intentions is winless in his last five, with a sixth last time out, a fifth two starts back and a sixth three starts back, though he's fresh enough after 15 days and has run over today's trip and going.
    DATA: model 6.5% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 24 Feb Catterick Hurdle 25.3f Good To Soft 6/9; 27 Mar Wetherby Hurdle 24.1f Good 5/15; 2 Dec Catterick Hurdle 25.5f Good 6/6 fig 75
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 78, 6 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Dartmouth Star (hrs_51244347) | 5yo M | 143lb | OR 70 | draw 0 | jockey Mr Paddy Barlow(3) | trainer Mark Walford (14d 3/16) | headgear - | last run 40 days | form 96P-57 | MARKET 10.4% | 09:00 median 8.50 | Matchbook 9.00
    comment: Winless in her last five, Dartmouth Star was seventh last time out, with a fifth two starts back her best effort in that run, and she was pulled up three starts back. Carrying 143 lb off 70 after 40 days off, she is hard to fancy, though she has run on today's going before.
    DATA: model 2.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 20 Oct Hexham Hurdle 20f Good 5/5; 7 Nov Kelso Hurdle 21f Good 7/11 fig 61
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 61, 17 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 70, 14 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Cave Article (hrs_35148960) | 7yo G | 153lb | OR 80 | draw 0 | jockey Mr J. J. Murphy-Knight(7) | trainer Christian Williams (14d 3/15) | headgear t (1st time) | last run 220 days | form 4635-P | MARKET 8.4% | 09:00 median 9.00 | Matchbook 13.00
    comment: Pulled up last time out and absent for 220 days, Cave Article is hard to fancy, though he has run over today's trip and going before and a third three starts back shows he can pick up a cheque. Winless in his last five and carrying 153 lb, he looks up against it.
    DATA: model 8.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 9 Apr Taunton Chase 23f Good 5/7; 11 May Southwell Chase 24.3f Good PU/7
    DATA for: Trainer 20% wins (3/15), last 14 days; First-time headgear
    DATA against: Returns from a 220-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over hurdles in our data
- Simiyann (hrs_35176043) | 6yo G | 152lb | OR 79 | draw 0 | jockey Miss Heidi Palin | trainer Mike Sowersby (14d 0/1) | headgear t | last run 34 days | form 80-383 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 14.00
    comment: Winless in his last five, Simiyann was third last time out and a third three starts back, but an eighth-place effort in between shows his inconsistency.
    DATA: model 10.7% | style Held up (led 5% of runs) | runs in data 12 | last 3: 17 Oct Market Rasen Hurdle 23f Good 3/8 fig 79; 1 Nov Huntingdon Hurdle 25f Good 8/8 fig 73; 13 Nov Sedgefield Hurdle 27f Good 3/5 fig 76
    DATA for: Good recent finishing positions
- Bodygroove (hrs_32500069) | 6yo G | 158lb | OR 85 | draw 0 | jockey Miss Natasha Cookson(7) | trainer Micky Hammond & Becky Smith (14d 2/16) | headgear p | last run 20 days | form P69-06 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.50
    comment: The risk is a winless run in his last five starts, and he carries 158 lb.
    DATA: model 13.9% | style Held up (led 4% of runs) | runs in data 6 | last 3: 5 Oct Pontefract Flat 18f Good 3/6; 27 Oct Newcastle Hurdle 17f Good 6/10 fig 76; 27 Nov Southwell (AW) Flat 16.5f Standard 9/13 fig 34
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights)
- Lights Are Green (hrs_27451935) | 9yo G | 149lb | OR 76 | draw 0 | jockey Miss Ella Holland(7) | trainer George Bewley (14d 0/8) | headgear v | last run 44 days | form 3P45P4 | MARKET 6.1% | 09:00 median 12.00 | Matchbook 18.00
    comment: The risk is a winless recent record that includes two pulled-up runs, plus 44 days off.
    DATA: model 7.7% | style Leader (led 54% of runs) | runs in data 6 | last 3: 2 Oct Hexham Chase 24.2f Good 5/7; 20 Oct Hexham Chase 24f Good PU/8; 3 Nov Sedgefield Chase 26.5f Good 4/4
    DATA for: Carries 7 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 76, 8 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -5.7% vs that field (faded); Pulled up in 2 of its last 5 jumps runs; First run over hurdles in our data
- Matoury (hrs_32278442) | 7yo G | 160lb | OR 87 | draw 0 | jockey Mr Sean O'Connor(3) | trainer Mike Sowersby (14d 0/1) | headgear t | last run 22 days | form 11777U | MARKET 5.9% | 09:00 median 13.00 | Matchbook 18.00
    comment: Matoury won twice five and six starts back, but he has managed three sevenths since and unseated last time out, 22 days ago.
    DATA: model 8.7% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 26 Sep Market Rasen Hurdle 23.1f Good 7/10; 1 Nov Huntingdon Hurdle 25f Good 7/8 fig 83; 25 Nov Wetherby Hurdle 24f Good UR/12
    DATA for: Best recent form figure 83, 5 lb above field average
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs
- Dillarchie (hrs_24141607) | 9yo M | 164lb | OR 91 | draw 0 | jockey Mr Felix Foster(7) | trainer Joanne Foster (14d 0/0) | headgear tp | last run 41 days | form 11-4P0 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 18.50
    comment: Dillarchie won twice in her last five starts, taking a win four starts back and another five starts back, but she was pulled up two starts back and unplaced last time out.
    DATA: model 10.1% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 2 May Hexham Hurdle 23.3f Good 4/15; 19 May Hexham Hurdle 23.3f Good PU/11; 6 Nov Hexham Hurdle 23.5f Good 10/10
    DATA for: Official rating 91, 8 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -9.3% vs that field (faded); Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs

## 12:34 Catterick | race_id rac_32307788032 | Download The Raceday Ready App Now Juvenile Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f156y | going Good | Turf | 8 runners | rating band - | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Central Command (hrs_58380294) | 3yo G | 161lb | OR - | draw 0 | jockey Brian Hughes | trainer Jamie Snowden (14d 6/20) | headgear - | last run 42 days | form 1 | MARKET 61.3% | 09:00 median 1.40 | Matchbook 1.47
    DATA: model 20.9% | style Unknown | runs in data 6 | last 3: 20 Jun Doncaster Flat 11.9f Good To Firm 1/5; 1 Jul Epsom Downs Flat 12f Good 6/10; 5 Nov Plumpton Hurdle 16f Good 1/4 fig 102
    DATA for: Best recent form figure 102, 10 lb above field average; Trainer 30% wins (6/20), last 14 days; Last-run finishing speed +4.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Minella Buoy (hrs_54432399) | 3yo G | 161lb | OR 114 | draw 0 | jockey Danny McMenamin | trainer Gary Hanmer (14d 0/6) | headgear - | last run 53 days | form 22231 | MARKET 26.9% | 09:00 median 2.75 | Matchbook 3.80
    comment: Minella Buoy won last time out and has finished in the first three in all five recent runs, including three seconds, and he has run over today's trip and going before. The risk is a 53-day break, plus 161 lb on his back.
    DATA: model 44.5% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 31 Aug Roscommon Flat 12.1f Good To Yielding 10/16; 20 Sep Listowel Hurdle 16f Good 3/11; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 1/7 fig 95
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Cosmic Girl (hrs_64590533) | 3yo F | 147lb | OR - | draw 0 | jockey Ciaran Gethings | trainer James Owen (14d 6/36) | headgear h | last run 63 days | form - | MARKET 6.7% | 09:00 median 9.00 | Matchbook 21.00
    comment: Cosmic Girl is unexposed and open to improvement, with no recorded form to go on, and she returns after 63 days off while carrying 147 lb. Plenty to prove, but lightly raced types like this can progress.
    DATA: model 11.9% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 9 Sep Kempton Flat 7f Standard To Slow 5/7; 27 Sep Ffos Las Flat 8f Soft 3/9; 15 Oct Brighton Flat 10f Good 4/9 fig 54
    DATA against: First run over hurdles in our data
- Ellens Bay (hrs_58165184) | 3yo F | 147lb | OR - | draw 0 | jockey Derek Fox | trainer Patrick Neville (14d 0/2) | headgear t (1st time) | last run 80 days | form - | MARKET 2.0% | 09:00 median 34.00 | Matchbook 70.00
    comment: Ellens Bay is effectively unexposed, with no recorded form to go on, so any improvement is there to be found. She returns after 80 days off and carries 147 lb.
    DATA: model 7.3% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 5 Aug Sligo Flat 13.3f Yielding 3/10; 31 Aug Roscommon Flat 12.1f Good To Yielding 16/16; 28 Sep Down Royal Flat 11f Good To Yielding 9/14
    DATA for: First-time headgear
    DATA against: First run over hurdles in our data
- Gemical (hrs_53504108) | 3yo F | 147lb | OR - | draw 0 | jockey Joe Williamson | trainer Rebecca Menzies (14d 2/19) | headgear - | last run 43 days | form - | MARKET 1.1% | 09:00 median 81.00 | Matchbook 160.00
    comment: Gemical looks unexposed and open to improvement, with no recorded form to lean on. She returns after 43 days off and shoulders 147 lb, so there is plenty still to learn about her.
    DATA: model 5.1% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 20 Aug Newcastle Flat 12.4f Standard 9/12; 17 Oct Catterick Flat 14f Good 6/10 fig 44; 4 Nov Musselburgh Flat 12.5f Soft 7/10 fig 25
    DATA against: Poor recent finishing positions; First run over hurdles in our data
- Al Khawaaneej (hrs_58316300) | 3yo C | 154lb | OR - | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 2/15) | headgear h (1st time) | last run 27 days | form 47 | MARKET 0.9% | 09:00 median 91.00 | Matchbook 160.00
    comment: The risk is a seventh last time out and still being without a win in his last two starts.
    DATA: model 4.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 29 Sep Sedgefield Hurdle 16.8f Good 4/7; 20 Nov Catterick Hurdle 15.5f Good 7/10
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -4.1% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Clova Royale (hrs_63809655) | 3yo G | 154lb | OR - | draw 0 | jockey Charlie Maggs | trainer Peter Niven (14d 0/3) | headgear - | last run 94 days | form - | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    comment: Unexposed gelding with no recorded form to go on, so there's likely improvement to come, and he returns after 94 days off. He carries 154 lb, and the lack of a recent run is the key question.
    DATA: model 4.4% | style Held up (led 5% of runs) | runs in data 7 | last 3: 22 Jul Catterick Flat 12.1f Good To Firm 7/7; 2 Sep Newcastle Flat 10.2f Standard 10/12; 14 Sep Thirsk Flat 12f Good 10/12
    DATA against: Last-run finishing speed -2.4% vs that field (faded); Poor recent finishing positions; Returns from a 94-day break; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Al Qatem (hrs_57718696) | 3yo G | 154lb | OR - | draw 0 | jockey Sean Quinlan | trainer Barry Murtagh (14d 0/1) | headgear - | last run 20 days | form 75 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    comment: The risk is a weight of 154 lb for a gelding yet to win in his last two starts, having finished a seventh two starts back.
    DATA: model 1.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 30 Jun Salisbury Flat 9.9f Good To Firm 6/7; 3 Nov Sedgefield Hurdle 17f Good 7/8 fig 79; 27 Nov Musselburgh Hurdle 15.5f Good To Soft 5/7
    DATA against: Best recent form figure 79, 13 lb below field average

## 1:04 Catterick | race_id rac_32307789969 | Every Race Live On Racing TV Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m3f66y | going Good | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Lone leader - Hang Out is the only habitual front-runner and may be allowed an easy lead.
- Fortis Et Liber (hrs_52709083) | 5yo G | 161lb | OR 116 | draw 0 | jockey Harry Atkins(5) | trainer Dan Skelton (14d 19/95) | headgear - | last run 8 days | form R27212 | MARKET 36.7% | 09:00 median 2.50 | Matchbook 2.62
    DATA: model 32.0% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 26 Nov Taunton Hurdle 16.5f Good To Firm 2/6 fig 104; 3 Dec Leicester Hurdle 15.5f Soft (g/s Places (straight) Good, G/f Places (r)) 1/3 fig 102; 9 Dec Leicester Hurdle 20.5f Good 2/7 fig 108
    DATA for: Best recent form figure 108, 5 lb above field average; Trainer 20% wins (19/95), last 14 days; Good recent finishing positions
- Hang Out (hrs_17394658267) | 5yo G | 161lb | OR - | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 2/15) | headgear - | last run 36 days | form 1-1 | MARKET 34.2% | 09:00 median 2.63 | Matchbook 2.84
    DATA: model 19.6% | style Leader (led 57% of runs) | runs in data 1 | last 3: 11 Nov Bangor-on-Dee Hurdle 16.5f Good 1/7 fig 119
    DATA for: Best recent form figure 119, 16 lb above field average; Last-run finishing speed +3.4% vs that field (finished strongly); Pace: may get an uncontested lead
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Loki (hrs_53420353) | 4yo G | 154lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 1/20) | headgear t | last run 19 days | form 2 | MARKET 26.5% | 09:00 median 3.25 | Matchbook 3.80
    DATA: model 35.6% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 16 Oct Haydock Flat 14f Heavy 2/5 fig 76; 4 Nov Nottingham Flat 16f Soft 4/13 fig 71; 28 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 2/8 fig 103
    DATA for: Last-run finishing speed +5.1% vs that field (finished strongly); Good recent finishing positions
- Sound Janet (hrs_48082559) | 4yo F | 147lb | OR - | draw 0 | jockey Nathan Moscrop | trainer Annabelle Sowray (14d 0/0) | headgear - | last run 156 days | form /- | MARKET 1.4% | 09:00 median 81.00 | Matchbook 95.00
    DATA: model 6.5% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 1 May Newcastle Flat 10.2f Standard 12/12; 17 Jun Hamilton Flat 8.3f Good 6/6; 14 Jul Wolverhampton Flat 12.2f Standard 9/9
    DATA against: Last-run finishing speed -4.3% vs that field (faded); Poor recent finishing positions; Returns from a 156-day break; First run over hurdles in our data
- Stevies Dream (hrs_17395983920) | 4yo F | 147lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 3/16) | headgear - | last run 22 days | form 9 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 250.00
    DATA: model 6.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Nov Wetherby NH Flat 16f Good 9/9 fig 81
    DATA against: Best recent form figure 81, 22 lb below field average; Last-run finishing speed -4.5% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 1:34 Catterick | race_id rac_32307791906 | Support The Injured Jockeys Fund Novices' Handicap Steeple Chase (Go North Forgive 'N Forget Series Qualifier)
Chase | Class 5 | 2m3f51y | going Good | Turf | 7 runners | rating band 0-100 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Rule Me In (hrs_37701517) | 7yo G | 161lb | OR 93 | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 3/15) | headgear p | last run 40 days | form 7-4213 | MARKET 26.0% | 09:00 median 3.50 | Matchbook 3.60 | CHECK (skip line 3.32)
    comment: Rule Me In arrives in solid nick, third last time out and a winner two starts back, with a second three starts back, and he has run over today's trip and going before. The main risk is a 40-day absence, while carrying 161 lb off 93.
    DATA: model 37.0% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 18 Sep Newton Abbot Chase 21f Good 2/6; 27 Oct Newcastle Chase 20f Good 1/6 fig 91; 7 Nov Kelso Chase 23.5f Good 3/5 fig 92
    DATA for: Trainer 20% wins (3/15), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs
- Golly Gosh (hrs_51988888) | 5yo G | 158lb | OR 90 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/16) | headgear tp (1st time) | last run 31 days | form 722112 | MARKET 23.1% | 09:00 median 3.75 | Matchbook 4.20
    comment: Golly Gosh arrives in cracking form, second last time out and a winner two starts back, with another win three starts back, and he has run over today's trip and going.
    DATA: model 10.4% | style Midfield (led 29% of runs) | runs in data 10 | last 3: 19 Oct Plumpton Chase 20f Good 1/4 fig 74; 13 Nov Southwell Chase 20.5f Good 1/9 fig 83; 16 Nov Plumpton Hurdle 25f Good To Soft 2/7 fig 84
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; First-time headgear
    DATA against: Best recent form figure 84, 4 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 16 runs, last 14 days
- Brave Move (hrs_38131359) | 7yo G | 148lb | OR 80 | draw 0 | jockey Charlie Maggs | trainer Rebecca Menzies (14d 2/19) | headgear v | last run 16 days | form 8PP332 | MARKET 19.1% | 09:00 median 4.50 | Matchbook 5.10
    comment: Without a win in his last six, Brave Move is hard to fancy, though a second last time out and a third two starts back show he's in useful nick after 16 days off, and he has run over today's trip and going.
    DATA: model 7.3% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 3 Nov Sedgefield Hurdle 20f Good 3/11 fig 82; 13 Nov Sedgefield Chase 19.5f Good 3/5 fig 75; 1 Dec Sedgefield Chase 21f Good 2/7 fig 79
    DATA for: Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 82, 6 lb below field average; Official rating 80, 8 lb below field average; Pulled up in 2 of its last 5 jumps runs
- Walk In The Valley (hrs_34746264) | 7yo G | 168lb | OR 100 | draw 0 | jockey Danny McMenamin | trainer Joel Parkinson & Sue Smith (14d 1/12) | headgear h (1st time) | last run 34 days | form /2-413 | MARKET 18.5% | 09:00 median 4.50 | Matchbook 5.40
    comment: The main risk is the 168 lb he carries off an official mark of 100.
    DATA: model 26.0% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 8 Oct Market Rasen Chase 19.2f Good 4/6; 25 Oct Market Rasen Chase 19f Good To Soft 1/5 fig 95; 13 Nov Sedgefield Chase 21f Good 3/3 fig 92
    DATA for: Best recent form figure 95, 7 lb above field average; Official rating 100, 12 lb above field average; Has won at this trip or further; Good recent finishing positions; First-time headgear
    DATA against: Last-run finishing speed -2.1% vs that field (faded); Carries 12 lb more than average
- Assorda (hrs_35767480) | 6yo M | 147lb | OR 79 | draw 0 | jockey Callum Bewley | trainer John Wainwright (14d 0/1) | headgear ht (1st time) | wind surgery | last run 150 days | form 6-5668 | MARKET 5.0% | 09:00 median 19.00 | Matchbook 19.00
    DATA: model 5.5% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 28 May Market Rasen Hurdle 16.6f Good 6/7; 19 Jun Market Rasen Hurdle 16.6f Good 6/8; 20 Jul Cartmel Hurdle 17.2f Good 8/8
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Official rating 79, 9 lb below field average; Last-run finishing speed -5.7% vs that field (faded); Poor recent finishing positions; Returns from a 150-day break; First run over fences in our data
- Tigga Time (hrs_35136871) | 7yo G | 166lb | OR 98 | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 2/19) | headgear - | last run 18 days | form 1797-P | MARKET 4.8% | 09:00 median 17.00 | Matchbook 22.00
    comment: Tigga Time won five starts back and has run over today's trip and going, while carrying 166 lb off an official mark of 98 makes him a classy sort here.
    DATA: model 11.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 27 Feb Doncaster Hurdle 19.4f Good To Soft 9/12; 8 Apr Fontwell Hurdle 19.1f Good To Soft 7/8; 29 Nov Carlisle Hurdle 19.5f Good To Soft PU/9
    DATA for: Official rating 98, 10 lb above field average
    DATA against: Poor recent finishing positions; Carries 10 lb more than average; Pulled up in 1 of its last 3 jumps runs; First run over fences in our data; Pace: steady gallop likely, hard to come from off the pace
- Big Jon (hrs_58596692) | 6yo G | 145lb | OR 77 | draw 0 | jockey Jamie Hamilton | trainer Rebecca Menzies (14d 2/19) | headgear h | last run 10 days | form 7007-0 | MARKET 3.4% | 09:00 median 19.00 | Matchbook 38.00
    comment: Big Jon is yet to win in his last five starts, with a seventh two starts back and a seventh five starts back the best of a modest run, though he is fresh from a run ten days ago.
    DATA: model 2.1% | style Held up (led 3% of runs) | runs in data 4 | last 3: 13 Feb Kelso Hurdle 16.2f Heavy 10/11; 8 Mar Carlisle Hurdle 17f Good To Soft 7/10; 7 Dec Musselburgh Hurdle 20f Good To Soft 10/12
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 77, 11 lb below field average; Poor recent finishing positions; First run over fences in our data; Pace: steady gallop likely, hard to come from off the pace

## 2:04 Catterick | race_id rac_32307793843 | racingtv.com Mares' Handicap Hurdle Race
Hurdle | Class 5 | 2m3f66y | going Good | Turf | 8 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Poets Pearl (hrs_17392897683) | 4yo F | 147lb | OR 79 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 2/17) | headgear t (1st time) | last run 44 days | form 4-5576 | MARKET 25.0% | 09:00 median 3.50 | Matchbook 3.75 | CHECK (skip line 3.32)
    comment: Poets Pearl is winless in her last five, finishing sixth last time out and no better than a fourth five starts back, so she is hard to fancy after 44 days off.
    DATA: model 4.3% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 5/10; 21 Oct Worcester Hurdle 16f Good To Soft 7/9; 3 Nov Lingfield Hurdle 16f Good 6/9 fig 71
    DATA for: Carries 12 lb less than average; First-time headgear
    DATA against: Best recent form figure 71, 13 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 79, 12 lb below field average
- Milady du Breuil (hrs_58196607) | 4yo F | 157lb | OR 89 | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 3/15) | headgear - | last run 23 days | form 454F-4 | MARKET 19.5% | 09:00 median 4.33 | Matchbook 5.10
    comment: Consistent sort who has finished fourth last time out and fourth five starts back, with a fifth four starts back, and she returns fresh after 23 days, having run on today's going before.
    DATA: model 16.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 9 Mar Taunton Hurdle 16.5f Good 4/8; 12 Apr Ffos Las Hurdle 20f Good To Soft F/12; 24 Nov Southwell Hurdle 16f Good 4/14 fig 91
    DATA for: Best recent form figure 91, 7 lb above field average; Trainer 20% wins (3/15), last 14 days
    DATA against: Fell or unseated in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Lone Star (hrs_28592487) | 9yo M | 163lb | OR 95 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 0/13) | headgear tp | last run 14 days | form 464711 | MARKET 16.9% | 09:00 median 4.50 | Matchbook 6.40
    comment: Lone Star arrives in cracking nick, a winner last time out and again two starts back, and she's fresh enough after 14 days, having run over today's trip and going before.
    DATA: model 13.1% | style Prominent (led 4% of runs) | runs in data 12 | last 3: 7 Nov Kelso Hurdle 21f Good 7/11 fig 82; 27 Nov Musselburgh Hurdle 20f Soft 1/8 fig 92; 3 Dec Market Rasen Hurdle 20.5f Good To Soft 1/8 fig 89
    DATA for: Best recent form figure 92, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Aged 9, older than most of this field
- Riviera Walk (hrs_40553849) | 6yo M | 168lb | OR 100 | draw 0 | jockey Brian Hughes | trainer Jonjo & A.J. O'Neill (14d 2/31) | headgear - | last run 35 days | form 1P-UP6 | MARKET 16.0% | 09:00 median 5.50 | Matchbook 5.90
    comment: Riviera Walk's form is patchy, but she won five starts back and was sixth last time out after 35 days off, and she has run over today's trip and going before.
    DATA: model 14.0% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 6 May Newton Abbot Hurdle 16.8f Good UR/8; 27 Oct Bangor-on-Dee Chase 17.5f Good To Soft PU/9; 12 Nov Market Rasen Chase 21.5f Good To Soft 6/7 fig 92
    DATA for: Best recent form figure 92, 8 lb above field average; Official rating 100, 9 lb above field average
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 2 of its last 5 jumps runs
- Kenny's Jewel (hrs_57654534) | 4yo F | 165lb | OR 97 | draw 0 | jockey Lee Edwards | trainer Dylan Cunha (14d 1/14) | headgear tp | last run 20 days | form -06155 | MARKET 10.5% | 09:00 median 8.50 | Matchbook 9.00
    comment: Kenny's Jewel was fifth last time out, and fifth again two starts back, after a win three starts back, so she is consistent without quite getting her head in front lately.
    DATA: model 18.6% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 14 Aug Tramore Hurdle 21f Good 1/15; 1 Nov Huntingdon Hurdle 20.5f Good 5/7 fig 89; 27 Nov Doncaster Hurdle 16.5f Good 5/9 fig 95
    DATA for: Best recent form figure 95, 11 lb above field average; Official rating 97, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Eremenko (hrs_50936039) | 5yo M | 164lb | OR 96 | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 2/15) | headgear ht | last run 34 days | form P-4F53 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 16.00
    comment: The main risk is that she is yet to win in her last five starts and carries a hefty 164 lb.
    DATA: model 13.4% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 8 Sep Bangor-on-Dee Hurdle 16.7f Good F/6; 9 Oct Chepstow Hurdle 16.1f Good To Soft 5/8; 13 Nov Sedgefield Hurdle 21f Good 3/4 fig 91
    DATA for: Best recent form figure 91, 7 lb above field average; Has won at this trip or further
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- No No Fizz (hrs_34542557) | 8yo M | 167lb | OR 99 | draw 0 | jockey Tom Broughton(3) | trainer Fergal O'Brien (14d 7/34) | headgear p | last run 31 days | form 1P-5PP | MARKET 3.6% | 09:00 median 23.00 | Matchbook 29.00
    DATA: model 10.4% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 7 May Huntingdon Hurdle 19.6f Good 5/5; 7 Nov Uttoxeter Hurdle 20f Good PU/9; 16 Nov Plumpton Hurdle 20.5f Good To Soft PU/12
    DATA for: Official rating 99, 8 lb above field average; Trainer 21% wins (7/34), last 14 days; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Pulled up in 3 of its last 5 jumps runs
- Avandra (hrs_40393444) | 6yo M | 143lb | OR 75 | draw 0 | jockey Mr Felix Foster(7) | trainer Joanne Foster (14d 0/0) | headgear b | last run 28 days | form 340700 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 55.00
    comment: Avandra has been unplaced in two of her last three runs and is winless in her last six, with a third six starts back her best recent finish.
    DATA: model 10.0% | style Held up (led 8% of runs) | runs in data 12 | last 3: 28 Sep Roscommon Hurdle 15.6f Good To Yielding 7/16; 7 Nov Gowran Park (IRE) Hurdle 20f Good To Yielding 11/14; 19 Nov Thurles (IRE) Hurdle 16f Good 10/17 fig 53
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 53, 31 lb below field average; Recent figures 22 lb below its current mark (looks high in the weights); Official rating 75, 16 lb below field average; Last-run finishing speed -2.8% vs that field (faded); Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace

## 2:34 Catterick | race_id rac_32307795780 | Christmas At Catterick Handicap Steeple Chase (Go North One Man Series Qualifier)
Chase | Class 5 | 1m7f145y | going Good | Turf | 5 runners | rating band 0-105 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Hans Lippershey (hrs_51735894) | 5yo G | 168lb | OR 104 | draw 0 | jockey Ciaran Gethings | trainer Ben Case (14d 1/7) | headgear - | last run 22 days | form 024-61 | MARKET 36.6% | 09:00 median 2.50 | Matchbook 2.62
    DATA: model 25.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 14 Apr Market Rasen Hurdle 18.6f Good 4/9; 1 Nov Worcester Chase 16.5f Good To Soft 6/10 fig 93; 25 Nov Hereford Chase 16f Good 1/6 fig 102
    DATA for: Best recent form figure 102, 11 lb above field average; Official rating 104, 12 lb above field average; Has won at this trip or further
    DATA against: Carries 12 lb more than average
- Mr Lincoln (hrs_30941071) | 6yo G | 165lb | OR 101 | draw 0 | jockey Sean Quinlan | trainer Iain Jardine (14d 2/13) | headgear p | last run 30 days | form 34271U | MARKET 23.6% | 09:00 median 3.75 | Matchbook 4.30
    comment: The one risk is that he unseated last time out, and he carries 165 lb after 30 days off.
    DATA: model 23.4% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 29 Aug Cartmel Hurdle 17.2f Good 7/11; 10 Oct Hexham Chase 15.6f Good 1/7; 17 Nov Carlisle Chase 16f Good To Soft UR/6
    DATA for: Official rating 101, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Clean Getaway (hrs_24758650) | 9yo G | 149lb | OR 85 | draw 0 | jockey Miss Natasha Cookson(7) | trainer Philip Kirby (14d 0/13) | headgear p | last run 16 days | form 531524 | MARKET 20.0% | 09:00 median 4.50 | Matchbook 4.90
    comment: Fit after just 16 days, Clean Getaway was a second two starts back and a winner four starts back, and he has run over today's trip and going before.
    DATA: model 20.1% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 18 Oct Sedgefield Hurdle 20f Good 5/8 fig 75; 3 Nov Sedgefield Chase 16.5f Good 2/8 fig 87; 1 Dec Sedgefield Hurdle 17f Good 4/8 fig 80
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 87, 4 lb below field average; Official rating 85, 7 lb below field average; Trainer 0 wins from 13 runs, last 14 days
- Prospect House (hrs_29880011) | 8yo G | 156lb | OR 92 | draw 0 | jockey Charlie Maggs | trainer Peter Niven (14d 0/3) | headgear v | last run 44 days | form 433155 | MARKET 14.6% | 09:00 median 6.00 | Matchbook 6.80
    comment: The main risk is back-to-back fifths and a 44-day absence, with 156 lb to carry.
    DATA: model 20.0% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 4 Oct Uttoxeter Chase 16f Good 1/9; 10 Oct Hexham Chase 15.6f Good 5/7; 3 Nov Sedgefield Chase 16.5f Good 5/8 fig 84
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 84, 7 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights)
- Getaway Jewel (hrs_20456415) | 12yo G | 142lb | OR 76 | draw 0 | jockey Danny McMenamin | trainer Micky Hammond & Becky Smith (14d 2/16) | headgear - | last run 44 days | form 221447 | MARKET 5.3% | 09:00 median 17.00 | Matchbook 18.50
    comment: Beaten into seventh last time out and a fourth on each of the two runs before, Getaway Jewel has been drifting since his win four starts back, and a 44-day break does little to help.
    DATA: model 11.2% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 31 Aug Cartmel Chase 17.3f Good To Soft 4/6; 9 Sep Sedgefield Chase 16.4f Good 4/8; 3 Nov Sedgefield Chase 16.5f Good 7/8
    DATA for: Has won at this trip or further; Carries 14 lb less than average
    DATA against: Official rating 76, 16 lb below field average; Last-run finishing speed -7.0% vs that field (faded); Aged 12, older than most of this field

## 3:04 Catterick | race_id rac_32307797717 | Racing Again 28th December Open National Hunt Flat Race (Category 2 Elimination) (GBB Race)
NH Flat | Class 5 | 1m7f156y | going Good | Turf | 7 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 3 of 7 runners.
- Melodys Encore (hrs_17393404581) | 4yo F | 149lb | OR - | draw 0 | jockey Harry Atkins(5) | trainer Dan Skelton (14d 19/95) | headgear - | last run 65 days | form 2 | MARKET 36.3% | 09:00 median 2.38 | Matchbook 2.64
    DATA: model 19.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 13 Oct Southwell NH Flat 15.8f Good 2/4
    DATA for: Trainer 20% wins (19/95), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Knowonelikesus (hrs_17395020188) | 4yo G | 156lb | OR - | draw 0 | jockey Harry Reed | trainer Nick Scholfield (14d 0/6) | headgear - | last run 27 days | form 4 | MARKET 23.0% | 09:00 median 3.75 | Matchbook 4.20
    DATA: model 10.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Nov Ascot NH Flat 15.5f Good 4/6 fig 106
    DATA for: Best recent form figure 106, 7 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Twilight Veil (hrs_17396720278) | 5yo G | 156lb | OR - | draw 0 | jockey Harry Brown(7) | trainer Donald McCain (14d 2/15) | headgear - | last run 585 days | form P/2- | MARKET 19.6% | 09:00 median 4.50 | Matchbook 4.90
    comment: Lightly raced and unexposed, Twilight Veil was second last time out after being pulled up two starts back, so he may have more to offer. He returns after 585 days off and carries 156 lb, yet to win in his last two starts.
    DATA: model 16.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 585-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- A Deeper Love (hrs_17397013361) | 4yo G | 156lb | OR - | draw 0 | jockey Brian Hughes | trainer Phillip Makin (14d 0/6) | headgear - | last run - days | form - | MARKET 11.8% | 09:00 median 7.50 | Matchbook 8.20
    comment: A Deeper Love is unexposed and open to improvement, a gelding with no recorded form who makes his debut here. He carries 156 lb, so there is little to go on beyond the unknown, and he is one to learn from.
    DATA: model 16.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Unbroken Spirit (hrs_17394791771) | 4yo G | 156lb | OR - | draw 0 | jockey Luke Scott(3) | trainer Dr Richard Newland (14d 1/13) | headgear t | last run 22 days | form 4 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 26.00
    comment: The one concern is the 156 lb he must carry, and he is yet to win in recent form.
    DATA: model 9.6% | style Unknown | runs in data 1 | last 3: 25 Nov Hereford NH Flat 16f Good 4/5 fig 96
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Kiki K (hrs_62908482) | 4yo F | 149lb | OR - | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 0/13) | headgear - | last run 15 days | form 34 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 42.00
    comment: Kiki K arrives fit after 15 days, a fourth last time out and a third two starts back, and she has run over today's trip and going before.
    DATA: model 10.2% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 11 Nov Ayr NH Flat 16f Good 3/6 fig 84; 2 Dec Catterick NH Flat 15.5f Good 4/5 fig 96
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Comfort Star (hrs_17397014404) | 4yo G | 156lb | OR - | draw 0 | jockey Joshua Thompson(5) | trainer David Thompson (14d 0/5) | headgear h (1st time) | last run - days | form - | MARKET 1.9% | 09:00 median 51.00 | Matchbook 60.00
    comment: Unexposed and open to improvement, Comfort Star has no recorded form to lean on, so this debut is a pure step into the unknown for the gelding, who shoulders 156 lb.
    DATA: model 16.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
