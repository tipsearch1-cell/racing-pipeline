# Card review packet: Southwell, 2026-12-01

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


## 12:10 Southwell | race_id rac_32306124149 | Southwell Racecourse New Years Day Racing Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m4f88y | going Good To Soft | Turf | 8 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - Buckna is the only habitual front-runner and may be allowed an easy lead.
- Ballymackie (hrs_29522535) | 8yo G | 161lb | OR 115 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/49) | headgear t | last run 294 days | form 54/11- | MARKET 37.7% | 09:00 median 2.25 | Matchbook 2.58
    comment: Ballymackie won last time out and two starts back, and has run over today's trip and going, but a 294-day absence and 161 lb are big asks.
    DATA: model 29.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 10 Feb Ayr Chase 20.5f Soft 1/4
    DATA for: Trainer 22% wins (11/49), last 14 days; Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 294-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Jus de Citron (hrs_40095972) | 7yo G | 161lb | OR 115 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 2/27) | headgear t | last run 289 days | form 3/733- | MARKET 13.5% | 09:00 median 6.50 | Matchbook 7.00
    comment: Jus de Citron finished third last time out, and a third two starts back, so he has been consistent in recent runs, though he is yet to win in that spell and returns after 289 days off.
    DATA: model 13.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 15 Jan Newcastle Chase 20.1f Good To Soft 3/7; 15 Feb Musselburgh Chase 23.6f Soft 3/7
    DATA for: Good recent finishing positions
    DATA against: Returns from a 289-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Irandando Has (hrs_32075365) | 7yo G | 166lb | OR 120 | draw 0 | jockey Toby Wynne | trainer Sam Allwood (14d 1/6) | headgear - | last run 30 days | form 121P-9 | MARKET 13.2% | 09:00 median 6.00 | Matchbook 7.80
    comment: Irandando Has won twice in his last five starts, including a victory three starts back, and he has run over today's trip, so a bold showing is on the cards off 166 lb. The risk is his last two outings, a ninth last time and a pulled up before that.
    DATA: model 7.7% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 14 Mar Newcastle Hurdle 16.9f Good To Soft 1/9; 15 Apr Haydock Hurdle 21.2f Good PU/11; 1 Nov Worcester Chase 20f Good To Soft 9/13 fig 111
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Last-run finishing speed -2.3% vs that field (faded); Pulled up in 1 of its last 4 jumps runs
- Nice One Eric (hrs_57942031) | 5yo G | 156lb | OR 110 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 8/43) | headgear p (1st time) | last run 26 days | form 871P-P | MARKET 12.0% | 09:00 median 7.00 | Matchbook 8.40
    comment: Nice One Eric is hard to fancy after back-to-back pull-ups, though he did win three starts back and has run on today's going before.
    DATA: model 11.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 2 Mar Southwell Hurdle 15.8f Soft 1/9; 17 Apr Ayr Hurdle 20.5f Soft PU/9; 5 Nov Newcastle Chase 20f Good PU/5
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Official rating 110, 6 lb below field average; Pulled up in 2 of its last 4 jumps runs
- Guchen (hrs_41442016) | 6yo G | 166lb | OR 120 | draw 0 | jockey Aamilah Aswat(7) | trainer Kim Bailey & Mat Nicholls (14d 6/18) | headgear t | last run 53 days | form 4116-8 | MARKET 10.8% | 09:00 median 8.00 | Matchbook 9.00
    comment: The risk is a sixth two starts back then an eighth last time out, with 53 days off to shake off.
    DATA: model 14.7% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 27 Feb Newbury Hurdle 20.5f Good To Soft 1/13; 17 Apr Ayr Hurdle 20.5f Soft 6/9; 9 Oct Chepstow Hurdle 19.5f Good To Soft 8/15
    DATA for: Trainer 33% wins (6/18), last 14 days; Has won at this trip or further
    DATA against: First run over fences in our data
- Buckna (hrs_40095643) | 6yo G | 164lb | OR 118 | draw 0 | jockey Caoilin Quinn | trainer Warren Greatrex (14d 6/26) | headgear - | last run 210 days | form 1P53-7 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 15.50
    DATA: model 11.9% | style Leader (led 29% of runs) | runs in data 4 | last 3: 26 Feb Wetherby Chase 24.2f Soft 5/6; 11 Apr Chepstow Chase 23.6f Good To Soft 3/8; 5 May Ffos Las Chase 23.8f Good 7/9
    DATA for: Trainer 23% wins (6/26), last 14 days; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -8.2% vs that field (faded); Returns from a 210-day break; Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- William Cody (hrs_24758636) | 9yo G | 161lb | OR 115 | draw 0 | jockey Jack Andrews | trainer Pam Sly (14d 0/3) | headgear p | last run 31 days | form 322-47 | MARKET 4.5% | 09:00 median 19.00 | Matchbook 22.00
    comment: William Cody was a seventh last time out after a fourth two starts back, but he has been winless in his last five, with a second three starts back and another second four starts back among them.
    DATA: model 8.5% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 17 Mar Wetherby Chase 19.4f Good To Soft 2/7; 7 May Huntingdon Chase 19.9f Good 4/5; 31 Oct Wetherby Chase 19.5f Good 7/8 fig 102
    DATA against: Best recent form figure 102, 6 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights)
- Lounge Lizard (hrs_24217004) | 9yo G | 163lb | OR 117 | draw 0 | jockey Tom Cannon | trainer Sarah Humphrey (14d 0/1) | headgear tb | last run 22 days | form 5F-786 | MARKET 1.8% | 09:00 median 48.00 | Matchbook 60.00
    DATA: model 3.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 23 May Bangor-on-Dee Chase 24.1f Good 7/7; 29 Oct Stratford Chase 19.5f Good To Soft 8/10; 9 Nov Stratford Chase 22.5f Good To Soft 6/8 fig 111
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs

## 12:40 Southwell | race_id rac_32306126086 | Celebrate At Southwell Racecourse Handicap Steeple Chase
Chase | Class 5 | 1m7f182y | going Good To Soft | Turf | 8 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Ballywood is the only habitual front-runner and may be allowed an easy lead.
- Gambie Tiep (hrs_28400099) | 10yo G | 153lb | OR 83 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/49) | headgear - | last run 37 days | form 543P/5 | MARKET 23.3% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    comment: The main risk is that he is winless in recent starts and carries 153 lb after a fifth last time out.
    DATA: model 13.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 25 Oct Market Rasen Chase 19f Good To Soft 5/5 fig 76
    DATA for: Trainer 22% wins (11/49), last 14 days
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on
- Livy's Lad (hrs_412694072) | 6yo G | 153lb | OR 83 | draw 0 | jockey Rex Dingle | trainer Nick Gifford (14d 2/6) | headgear - | wind surgery | last run 258 days | form 7/135- | MARKET 23.2% | 09:00 median 3.80 | Matchbook 4.10
    comment: Livy's Lad has a win and a third in his last four starts, but he was only fifth last time out and returns after 258 days off, which raises fitness doubts. He has run over today's trip, and 153 lb is a hefty burden for an 83-rated gelding.
    DATA: model 19.5% | style Unknown | runs in data 1 | last 3: 18 Mar Huntingdon Chase 16.5f Good 5/6
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Last-run finishing speed -3.7% vs that field (faded); Returns from a 258-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Tropical Talent (hrs_26740679) | 7yo G | 151lb | OR 81 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 5/28) | headgear tb | last run 20 days | form 52-232 | MARKET 19.1% | 09:00 median 4.50 | Matchbook 5.00
    comment: Winless in his last five, Tropical Talent has been a regular bridesmaid, second last time out and again three starts back, with a third in between, which is encouraging, but he is yet to cross the line first.
    DATA: model 9.8% | style Held up (led 3% of runs) | runs in data 5 | last 3: 4 Oct Uttoxeter Chase 16f Good 3/9; 3 Nov Wolverhampton (AW) Flat 12f Standard 8/11 fig 44; 11 Nov Warwick Chase 16f Good 2/6 fig 78
    DATA for: Good recent finishing positions
- Orbys River (hrs_32568592) | 8yo M | 152lb | OR 82 | draw 0 | jockey Toby Wynne | trainer Sam Allwood (14d 1/6) | headgear - | last run 7 days | form 2715/7 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 6.80
    comment: Orbys River is hard to fancy after finishing seventh last time out and a fifth two starts back, and she is quick back after only seven days. In her favour, she has run over today's trip and going, and was a winner three starts back, though 152 lb is a big burden.
    DATA: model 8.6% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 24 Nov Southwell Hurdle 16f Good 7/14 fig 69
    DATA against: Best recent form figure 69, 5 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on
- Quinta Brigada (hrs_50402345) | 5yo G | 156lb | OR 86 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 1/26) | headgear - | last run 251 days | form 58841- | MARKET 6.5% | 09:00 median 11.00 | Matchbook 17.50
    DATA: model 13.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 2 Feb Southwell Hurdle 15.8f Good To Soft 8/10; 20 Feb Ffos Las Chase 16f Heavy 4/5; 25 Mar Hereford Chase 16f Good 1/6
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 251-day break
- We Got Your Back (hrs_34361642) | 8yo G | 156lb | OR 86 | draw 0 | jockey Harry Reed | trainer L J Morgan (14d 0/1) | headgear h | last run 206 days | form 45U8-P | MARKET 5.9% | 09:00 median 15.00 | Matchbook 16.50
    comment: Pulled up last time out after 206 days off, he's yet to score in recent starts, but a fourth five starts back and experience of today's trip and going keep him in the picture at 156 lb off 86; the layoff and recent form are the worry.
    DATA: model 12.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 15 Mar Market Rasen Chase 17.2f Good To Soft UR/7; 24 Mar Southwell Hurdle 20.4f Good 8/12; 9 May Hexham Chase 15.6f Good To Soft PU/9
    DATA against: Poor recent finishing positions; Returns from a 206-day break; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Getaway Jewel (hrs_20456415) | 12yo G | 146lb | OR 76 | draw 0 | jockey Alice Stevens(3) | trainer Micky Hammond & Becky Smith (14d 2/15) | headgear - | last run 28 days | form 221447 | MARKET 4.0% | 09:00 median 19.00 | Matchbook 28.00
    comment: Getaway Jewel was seventh last time out and has finished a fourth, then another fourth, since his win four starts back, so the trend is soft.
    DATA: model 14.3% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 31 Aug Cartmel Chase 17.3f Good To Soft 4/6; 9 Sep Sedgefield Chase 16.4f Good 4/8; 3 Nov Sedgefield Chase 16.5f Good 7/8
    DATA for: Has won at this trip or further; Carries 5 lb less than average
    DATA against: Official rating 76, 5 lb below field average; Last-run finishing speed -7.0% vs that field (faded); Aged 12, older than most of this field
- Ballywood (hrs_11969685) | 12yo G | 144lb | OR 74 | draw 0 | jockey Tabitha Worsley | trainer Georgie Howell (14d 0/2) | headgear tb | last run 28 days | form 323-57 | MARKET 3.7% | 09:00 median 19.00 | Matchbook 32.00
    DATA: model 8.2% | style Leader (led 79% of runs) | runs in data 6 | last 3: 25 Mar Hereford Chase 16f Good 3/6; 14 May Fontwell Chase 17.8f Good 5/8; 3 Nov Lingfield Chase 20f Good 7/7
    DATA for: Carries 7 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 74, 7 lb below field average; Last-run finishing speed -5.3% vs that field (faded); Aged 12, older than most of this field

## 1:10 Southwell | race_id rac_32306128023 | MHA Baker Tilly Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 3m0f60y | going Good To Soft | Turf | 5 runners | rating band 0-115 | age 4yo+
DATA pace: Lone leader - Hell Hound is the only habitual front-runner and may be allowed an easy lead.
- Moyganny Phil (hrs_41378400) | 6yo G | 155lb | OR 101 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/49) | headgear - | last run 24 days | form 31-U33 | MARKET 36.7% | 09:00 median 2.50 | Matchbook 2.62
    comment: Moyganny Phil has been in the frame lately, third last time out and another third two starts back, with a win four starts back, but he unseated three starts back and has to shoulder 155 lb off a mark of 101.
    DATA: model 20.1% | style Held up (led 5% of runs) | runs in data 6 | last 3: 14 May Perth Hurdle 20.2f Good To Soft UR/5; 15 Oct Perth Chase 20f Soft 3/8 fig 100; 7 Nov Uttoxeter Chase 20f Good 3/7 fig 95
    DATA for: Trainer 22% wins (11/49), last 14 days; Carries 6 lb less than average
    DATA against: Official rating 101, 6 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Hell Hound (hrs_34571600) | 7yo G | 162lb | OR 108 | draw 0 | jockey Jonathan Burke | trainer Neil Mulholland (14d 0/17) | headgear t | wind surgery | last run 195 days | form 4/P1-2 | MARKET 25.8% | 09:00 median 3.50 | Matchbook 3.80
    comment: The risk is a 195-day absence, plus 162 lb on his back.
    DATA: model 22.3% | style Leader (led 29% of runs) | runs in data 3 | last 3: 12 Feb Taunton Chase 23f Heavy PU/10; 1 Apr Southwell Chase 24.3f Good 1/5; 20 May Ffos Las Chase 23.8f Good To Soft 2/4
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 17 runs, last 14 days; Returns from a 195-day break; Pulled up in 1 of its last 3 jumps runs
- Rosie Baloo (hrs_53359649) | 6yo M | 161lb | OR 107 | draw 0 | jockey Mr Thomas Easterby(7) | trainer Tim Easterby (14d 2/14) | headgear - | last run 26 days | form 2154-3 | MARKET 19.3% | 09:00 median 4.33 | Matchbook 5.50
    DATA: model 18.5% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 17 Feb Market Rasen Hurdle 20.6f Soft 5/12; 15 Mar Market Rasen Hurdle 23.1f Good To Soft 4/6; 5 Nov Newcastle Chase 20f Good 3/5 fig 103
- Latenightrumble (hrs_33774482) | 9yo G | 168lb | OR 114 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/13) | headgear tb | last run 224 days | form 88441- | MARKET 11.9% | 09:00 median 7.50 | Matchbook 8.40
    comment: Latenightrumble comes here a winner last time out, and he has run over today's trip and on this going before, with a fourth two starts back and another fourth three runs ago in the book.
    DATA: model 28.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 13 Feb Chepstow Chase 23.6f Soft 4/11; 8 Mar Carlisle Chase 24.5f Good To Soft 4/7; 21 Apr Ffos Las Chase 19.4f Good 1/7
    DATA for: Official rating 114, 7 lb above field average; Last-run finishing speed +4.4% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Carries 7 lb more than average; Returns from a 224-day break
- Swift Jet (hrs_35430759) | 8yo G | 159lb | OR 105 | draw 0 | jockey Tom Bellamy | trainer Richard Phillips (14d 2/6) | headgear p | last run 256 days | form 3FF1P- | MARKET 6.3% | 09:00 median 15.00 | Matchbook 14.50
    comment: The main risk is a 256-day absence after he pulled up last time out, with 159 lb to carry.
    DATA: model 10.8% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 23 Jan Doncaster Chase 24f Soft F/4; 27 Feb Doncaster Hurdle 24.4f Good To Soft 1/7; 20 Mar Newbury Hurdle 24.3f Good To Soft PU/14
    DATA for: Trainer 33% wins (2/6), last 14 days; Has won at this trip or further
    DATA against: Returns from a 256-day break; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs

## 1:40 Southwell | race_id rac_32306129960 | Book The Bistro In Seasons Restaurant National Hunt Flat Race (Conditional And Amateur Jockeys' Race) (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 1m7f182y | going Good To Soft | Turf | 9 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 2 of 9 runners.
- Idaho Road (hrs_17393571461) | 5yo G | 156lb | OR - | draw 0 | jockey Fern O'Brien(5) | trainer Fergal O'Brien (14d 4/31) | headgear - | last run 233 days | form 2- | MARKET 19.3% | 09:00 median 4.33 | Matchbook 4.90 | CHECK (skip line 4.11)
    comment: Unexposed gelding who finished second on his latest outing, yet to win in that sole recent start, and he returns after 233 days off carrying 156 lb. Lightly raced, he looks open to improvement, though the long absence leaves fitness a question.
    DATA: model 11.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 233-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Achille de Maine (hrs_17395921340) | 4yo G | 156lb | OR - | draw 0 | jockey Harry Atkins(5) | trainer Dan Skelton (14d 28/111) | headgear - | last run - days | form - | MARKET 19.1% | 09:00 median 4.33 | Matchbook 5.00
    comment: Unexposed and open to improvement, Achille de Maine arrives with no recorded form to his name, so there is little to go on beyond a burden of 156 lb. He is one to learn about here rather than judge.
    DATA: model 11.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (28/111), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Home Preserves (hrs_17394072101) | 4yo G | 156lb | OR - | draw 0 | jockey Lewis Saunders(5) | trainer Olly Murphy (14d 11/49) | headgear - | last run 219 days | form PU- | MARKET 19.0% | 09:00 median 4.50 | Matchbook 4.90
    comment: Home Preserves is lightly raced and unexposed, having unseated last time and been pulled up two starts back, so he has plenty to prove and could well improve; he returns after 219 days off and is yet to win in his last two starts, carrying 156 lb.
    DATA: model 11.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (11/49), last 14 days
    DATA against: Returns from a 219-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Miretix du Moulin (hrs_17395413399) | 4yo G | 156lb | OR - | draw 0 | jockey Mr Hugo Hunt(7) | trainer Richard Hobson (14d 1/4) | headgear - | last run 17 days | form 3 | MARKET 14.3% | 09:00 median 6.00 | Matchbook 6.60
    comment: Third last time out just 17 days ago, Miretix du Moulin is fresh and sharp, and he has run over today's trip and on this going before.
    DATA: model 8.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 14 Nov Uttoxeter NH Flat 16f Good 3/12 fig 110
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Custodium (hrs_17396305164) | 4yo G | 156lb | OR - | draw 0 | jockey Richard Upton(10) | trainer Warren Greatrex (14d 6/26) | headgear - | last run 261 days | form 1- | MARKET 9.9% | 09:00 median 8.50 | Matchbook 10.00
    comment: Custodium won last time out in his only recent start, so he looks unexposed and open to improvement, though he returns after 261 days off and carries 156 lb, which is a notable weight for a lightly raced gelding.
    DATA: model 11.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 23% wins (6/26), last 14 days
    DATA against: Returns from a 261-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Pats A Million (hrs_17396326024) | 4yo F | 149lb | OR - | draw 0 | jockey Cian Murphy(10) | trainer Jamie Moore & Josh Moore (14d 6/34) | headgear - | last run - days | form - | MARKET 6.5% | 09:00 median 12.00 | Matchbook 15.50
    comment: Pats A Million is a debutant with no recorded form, so she is totally unexposed and open to improvement. She carries 149 lb, and her first outing should reveal plenty about what she can do.
    DATA: model 10.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Gaoithe (hrs_17395019145) | 4yo G | 156lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Seamus Mullins (14d 0/3) | headgear - | last run 23 days | form 3 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 19.00
    DATA: model 11.6% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 8 Nov Sandown NH Flat 16f Good To Soft 3/6 fig 106
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Poster Lady (hrs_17393844727) | 4yo F | 149lb | OR - | draw 0 | jockey James Murray(10) | trainer Mickey Bowen (14d 1/15) | headgear - | last run 192 days | form 2 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 27.00
    comment: Unexposed filly who was second last time out in her only recent start, so she remains open to improvement, though she returns after 192 days off; she carries 149 lb.
    DATA: model 10.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 192-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Coast Path (hrs_17396323938) | 5yo G | 156lb | OR - | draw 0 | jockey Chad Bament(5) | trainer Harry Ryall (14d 0/2) | headgear t (1st time) | last run 23 days | form 1 | MARKET 3.0% | 09:00 median 29.00 | Matchbook 34.00
    comment: Unexposed gelding who won last time out, his only recent start, and returns after 23 days. He carries 156 lb, and with so little form to go on there could well be more improvement to come.
    DATA: model 11.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 2:15 Southwell | race_id rac_32306131897 | Dance Through The Decades Christmas Parties Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f182y | going Good To Soft | Turf | 13 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (In The Post, Maskarvel). A fair, even gallop is most likely.
- Quaviste (hrs_46108153) | 6yo G | 158lb | OR 112 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/111) | headgear - | last run 25 days | form U254-6 | MARKET 36.3% | 09:00 median 2.38 | Matchbook 2.46
    DATA: model 21.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 10 Jan Kempton Hurdle 16f Good 5/8; 28 Feb Kelso Hurdle 16.2f Good To Soft 4/17; 6 Nov Aintree Hurdle 17f Good To Soft 6/10 fig 109
    DATA for: Best recent form figure 109, 9 lb above field average; Trainer 25% wins (28/111), last 14 days
- Loveable Reprobate (hrs_59150637) | 5yo G | 158lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/22) | headgear - | last run 284 days | form 15- | MARKET 18.5% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 7.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Feb Exeter NH Flat 16.7f Heavy 5/6
    DATA for: Trainer 27% wins (6/22), last 14 days; Last-run finishing speed +3.0% vs that field (finished strongly)
    DATA against: Returns from a 284-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Garrincha (hrs_58412102) | 4yo G | 158lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 5/37) | headgear - | last run 166 days | form 2- | MARKET 14.1% | 09:00 median 6.00 | Matchbook 6.60
    DATA: model 7.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 1 Jan Cheltenham NH Flat 16.8f Good 2/16; 18 Jun Lingfield Flat 11.6f Good 3/7
    DATA for: Good recent finishing positions
    DATA against: Returns from a 166-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Maskarvel (hrs_51434320) | 5yo G | 158lb | OR 107 | draw 0 | jockey Jonathan Burke | trainer Alastair Ralph (14d 0/9) | headgear - | last run 168 days | form 52-232 | MARKET 13.9% | 09:00 median 6.00 | Matchbook 6.80
    DATA: model 27.4% | style Leader (led 54% of runs) | runs in data 4 | last 3: 15 May Aintree Hurdle 16.9f Good 2/6; 30 May Stratford Hurdle 18.7f Good To Firm 3/6; 16 Jun Stratford Hurdle 18.7f Good 2/10
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 168-day break
- Toca Poca (hrs_17396200864) | 4yo G | 158lb | OR - | draw 0 | jockey Charlie Hammond | trainer Stuart Edmunds (14d 2/13) | headgear - | last run 219 days | form 2- | MARKET 6.3% | 09:00 median 11.00 | Matchbook 19.00
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 219-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- De Inovator (hrs_17394067929) | 4yo G | 158lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/49) | headgear - | last run 34 days | form 25 | MARKET 4.5% | 09:00 median 12.00 | Matchbook 36.00
    DATA: model 5.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Oct Newton Abbot NH Flat 17f Good To Soft 5/7 fig 99
    DATA for: Trainer 22% wins (11/49), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Admiral Bonzo (hrs_17396327067) | 4yo G | 158lb | OR - | draw 0 | jockey Robert Dunne | trainer Dan Skelton (14d 28/111) | headgear - | last run 30 days | form 5-4 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 80.00
    DATA: model 4.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (28/111), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- In The Post (hrs_55454119) | 4yo G | 158lb | OR - | draw 0 | jockey Lee Edwards | trainer Dylan Cunha (14d 3/18) | headgear - | last run 9 days | form - | MARKET 1.2% | 09:00 median 51.00 | Matchbook 130.00
    DATA: model 9.4% | style Prominent (led 43% of runs) | runs in data 7 | last 3: 31 May Nottingham Flat 14f Good 3/7; 4 Nov Kempton (AW) Flat 12f Standard / Slow 3/14 fig 60; 22 Nov Lingfield (AW) Flat 16f Standard 6/8 fig 51
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data
- Lucky Bailly (hrs_59216318) | 5yo G | 158lb | OR - | draw 0 | jockey James Best | trainer Martin Keighley (14d 0/8) | headgear - | last run 33 days | form 7P-3P | MARKET 0.9% | 09:00 median 67.00 | Matchbook 170.00
    DATA: model 3.4% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 26 Feb Taunton NH Flat 16.5f Good To Soft PU/12; 7 Oct Worcester NH Flat 16f Good 3/10; 29 Oct Ffos Las Hurdle 20f Heavy PU/11
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pulled up in 1 of its last 1 jumps runs
- Common People (hrs_17394612375) | 5yo G | 158lb | OR - | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 0/20) | headgear - | last run 33 days | form P/2-1P | MARKET 0.8% | 09:00 median 81.00 | Matchbook 210.00
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Ffos Las Hurdle 20f Heavy PU/11
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Ocean View (hrs_17394794900) | 4yo G | 158lb | OR - | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/13) | headgear - | last run 17 days | form 2-1P5 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 270.00
    DATA: model 2.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 2 Nov Southwell Hurdle 16f Good PU/14; 14 Nov Uttoxeter Hurdle 16f Good 5/7
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- All Good To Go (hrs_60527761) | 5yo G | 158lb | OR - | draw 0 | jockey Kielan Woods | trainer Alex Hales (14d 1/9) | headgear h | last run 12 days | form 4-80 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 420.00
    DATA: model 2.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 18 Jan Fakenham NH Flat 16f Good To Soft 4/4; 28 Oct Huntingdon NH Flat 16f Good 8/9 fig 92; 19 Nov Warwick Hurdle 16f Soft 12/15
    DATA against: Best recent form figure 92, 8 lb below field average
- Wheresdcueballgoin (hrs_17394736492) | 4yo G | 158lb | OR - | draw 0 | jockey Ellis Collier(5) | trainer Christian Williams (14d 0/20) | headgear - | last run 31 days | form 9 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 420.00
    DATA: model 2.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 31 Oct Ascot NH Flat 15.5f Good To Firm 9/9
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Last-run finishing speed -9.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 2:50 Southwell | race_id rac_32306133834 | Festive Fixtures At Southwell Racecourse Handicap Hurdle Race
Hurdle | Class 4 | 3m0f60y | going Good To Soft | Turf | 9 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - Looking As You Are is the only habitual front-runner and may be allowed an easy lead.
- Delta Blues Belle (hrs_412693456) | 6yo M | 155lb | OR 103 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/111) | headgear - | last run 41 days | form 9716-2 | MARKET 36.0% | 09:00 median 2.25 | Matchbook 2.74
    DATA: model 14.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 5 Feb Huntingdon Hurdle 25f Soft 1/6; 13 Feb Chepstow Hurdle 23.6f Soft 6/10; 21 Oct Worcester Hurdle 20f Good To Soft 2/10 fig 100
    DATA for: Trainer 25% wins (28/111), last 14 days; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 100, 7 lb below field average; Official rating 103, 8 lb below field average
- Mr Mackay (hrs_33110504) | 7yo G | 166lb | OR 114 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Nigel & Willy Twiston-Davies (14d 2/20) | headgear - | last run 35 days | form 2551/2 | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.40
    comment: Mr Mackay arrives in decent heart, second last time out and a winner two starts back, and he has run on today's going before.
    DATA: model 16.4% | style Unknown | runs in data 1 | last 3: 27 Oct Bangor-on-Dee Hurdle 23f Good 2/9 fig 113
    DATA for: Best recent form figure 113, 6 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Crystal Glance (hrs_39848599) | 6yo M | 165lb | OR 113 | draw 0 | jockey Ben Smith(5) | trainer Oliver Greenall & Josh Guerriero (14d 5/28) | headgear p | last run 35 days | form -1FP24 | MARKET 11.3% | 09:00 median 7.50 | Matchbook 8.60
    comment: Crystal Glance is hard to fancy, with a pulled up and a fell in her last five starts and her one win five starts back, though a second two starts back and a fourth last time out show she's back running with some purpose. She has run over this trip and on this going, but 165 lb is a big ask.
    DATA: model 15.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 24 Jul Uttoxeter Hurdle 19.9f Good PU/10; 15 Sep Uttoxeter Hurdle 23.3f Good 2/8; 27 Oct Bangor-on-Dee Hurdle 23f Good 4/9 fig 113
    DATA for: Best recent form figure 113, 6 lb above field average; Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Looking As You Are (hrs_34268878) | 7yo M | 163lb | OR 111 | draw 0 | jockey Kielan Woods | trainer Alex Hales (14d 1/9) | headgear - | last run 32 days | form 5201-8 | MARKET 8.5% | 09:00 median 10.00 | Matchbook 11.50
    comment: Eighth last time out after a win two starts back, Looking As You Are has run over today's trip and going and returns after 32 days off, but she carries 163 lb off an official mark of 111.
    DATA: model 13.9% | style Leader (led 23% of runs) | runs in data 5 | last 3: 17 Feb Market Rasen Hurdle 20.6f Soft 10/12; 28 Mar Uttoxeter Hurdle 19.9f Good To Soft 1/7; 30 Oct Uttoxeter Hurdle 20f Good 8/15 fig 100
    DATA for: Pace: may get an uncontested lead
    DATA against: Best recent form figure 100, 7 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- I Spy A Diva (hrs_24638789) | 9yo M | 164lb | OR 112 | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 6/18) | headgear p (1st time) | last run 12 days | form 843-5P | MARKET 8.2% | 09:00 median 10.00 | Matchbook 12.50
    DATA: model 8.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 1 Jan Windsor Hurdle 20f Good 3/8; 27 Oct Bangor-on-Dee Hurdle 19.5f Good 5/10 fig 108; 19 Nov Warwick Hurdle 21f Soft PU/9
    DATA for: Trainer 33% wins (6/18), last 14 days; First-time headgear
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Jaytee (hrs_17837393) | 11yo G | 157lb | OR 105 | draw 0 | jockey Sean Bowen | trainer Ian Williams (14d 3/37) | headgear v | last run 52 days | form 503-67 | MARKET 7.1% | 09:00 median 13.00 | Matchbook 13.00
    comment: The risk is a 52-day break after a seventh last time out, plus 157 lb to carry.
    DATA: model 5.0% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 4 Sep Worcester Hurdle 20f Good 6/8; 10 Oct Chepstow Hurdle 23.6f Good To Soft 8/17
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 105, 6 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Aged 11, older than most of this field
- Court Cian (hrs_29622411) | 8yo G | 168lb | OR 116 | draw 0 | jockey Charlie Hammond | trainer Stuart Edmunds (14d 2/13) | headgear - | last run 35 days | form 1312/7 | MARKET 6.8% | 09:00 median 13.00 | Matchbook 14.00
    comment: Court Cian has won twice in his last five starts, including a win three starts back, and was second two runs ago, while he has run on today's going before. The risk is a seventh last time out and a 35-day break, with 168 lb to carry.
    DATA: model 8.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 27 Oct Bangor-on-Dee Hurdle 23f Good 7/9 fig 103
    DATA against: Best recent form figure 103, 4 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -4.4% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- King Jon Oliver (hrs_51091054) | 6yo G | 164lb | OR 112 | draw 0 | jockey Robert Dunne | trainer Olly Murphy (14d 11/49) | headgear b (1st time) | last run 17 days | form 1P4P-P | MARKET 5.8% | 09:00 median 15.00 | Matchbook 16.00
    comment: King Jon Oliver has pulled up in two of his last three, though a fourth three starts back and a win five starts back show he can perform, and he has run on today's going.
    DATA: model 13.9% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 28 Mar Uttoxeter Hurdle 23.3f Good To Soft 4/11; 23 Apr Perth Hurdle 20.2f Good PU/8; 14 Nov Windsor Chase 20f Good PU/5
    DATA for: Trainer 22% wins (11/49), last 14 days; First-time headgear
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 3 of its last 5 jumps runs
- Dartan (hrs_21650580) | 9yo G | 166lb | OR 114 | draw 0 | jockey Tom Cannon | trainer Sarah Humphrey (14d 0/1) | headgear tv | last run 16 days | form 29-P3U | MARKET 1.2% | 09:00 median 51.00 | Matchbook 120.00
    DATA: model 4.2% | style Held up (led 4% of runs) | runs in data 4 | last 3: 7 Oct Worcester Chase 23f Good PU/6; 1 Nov Huntingdon Chase 23.5f Good 3/4 fig 114; 15 Nov Fontwell Chase 27.5f Soft UR/11
    DATA for: Best recent form figure 114, 7 lb above field average
    DATA against: Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs

## 3:25 Southwell | race_id rac_32306135771 | Christmas Jumper Day Sunday 13th December Handicap Hurdle Race
Hurdle | Class 5 | 2m4f88y | going Good To Soft | Turf | 10 runners | rating band 0-100 | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Calibos, Jukebox Joker, Don't Cheddar Tear). A contested lead should set things up for horses coming from behind.
- Mags Ocean (hrs_57758421) | 5yo G | 168lb | OR 99 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/111) | headgear h | last run 22 days | form 3-P83 | MARKET 30.4% | 09:00 median 2.88 | Matchbook 3.00
    comment: The main risk is a winless recent spell, with an eighth and a pulled up in between, while he carries 168 lb.
    DATA: model 5.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 7 Oct Worcester Hurdle 16f Good PU/12; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 8/11; 9 Nov Stratford Hurdle 16.5f Good To Soft 3/12 fig 100
    DATA for: Best recent form figure 100, 14 lb above field average; Official rating 99, 11 lb above field average; Trainer 25% wins (28/111), last 14 days; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 11 lb more than average; Pulled up in 1 of its last 3 jumps runs
- Pippin's Legend (hrs_58931152) | 4yo G | 168lb | OR 99 | draw 0 | jockey Lilly Pinchin | trainer Charlie Longsdon (14d 1/11) | headgear ht | last run 25 days | form 3P4-61 | MARKET 24.5% | 09:00 median 3.50 | Matchbook 3.80
    comment: A sixth two starts back and a pulled up four starts back temper things, while 168 lb is a hefty burden.
    DATA: model 20.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 31 Mar Bangor-on-Dee Hurdle 16.7f Good 4/7; 13 Oct Southwell Hurdle 20.4f Good 6/11; 6 Nov Fontwell Hurdle 17.5f Good 1/10 fig 101
    DATA for: Best recent form figure 101, 15 lb above field average; Official rating 99, 11 lb above field average; Last-run finishing speed +5.5% vs that field (finished strongly)
    DATA against: Carries 11 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Bluey Bay (hrs_51186807) | 6yo G | 157lb | OR 88 | draw 0 | jockey James Best | trainer Martin Keighley (14d 0/8) | headgear p (1st time) | last run 49 days | form 50P-45 | MARKET 13.1% | 09:00 median 6.00 | Matchbook 7.60
    comment: Bluey Bay is winless in his last five, though a fifth last time out and a fourth two starts back suggest he's edging towards form, and he has run over today's trip and going.
    DATA: model 11.2% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 15 Mar Chepstow Hurdle 23.6f Soft PU/7; 10 Sep Worcester Hurdle 16f Good 4/12; 13 Oct Southwell Hurdle 20.4f Good 5/11
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pulled up in 1 of its last 4 jumps runs
- Play Pretend (hrs_36387001) | 5yo G | 167lb | OR 98 | draw 0 | jockey Lee Edwards | trainer Dave Roberts (14d 0/2) | headgear - | last run 144 days | form 25-833 | MARKET 9.2% | 09:00 median 8.50 | Matchbook 11.00
    comment: The risk is a 144-day absence, so fitness is the question, along with 167 lb on his back.
    DATA: model 20.4% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 23 May Bangor-on-Dee Hurdle 19.6f Good 8/9; 11 Jun Worcester Hurdle 16f Good 3/10; 10 Jul Worcester Hurdle 20f Good 3/6
    DATA for: Official rating 98, 10 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 10 lb more than average; Returns from a 144-day break
- Iamcelestialgift (hrs_51523927) | 8yo G | 144lb | OR 75 | draw 0 | jockey Nick Slatter(3) | trainer David Killahena & Graeme McPherson (14d 0/9) | headgear tp | wind surgery | last run 18 days | form -69695 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 14.00
    comment: Fifth last time out, 18 days ago, is his best finish in a run of mid-division efforts, and he has run on today's going before.
    DATA: model 5.4% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 19 Aug Worcester Hurdle 20f Good 6/9; 4 Sep Worcester Hurdle 23f Good 9/10; 13 Nov Southwell Hurdle 24.5f Good 5/6 fig 73
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 73, 13 lb below field average; Official rating 75, 13 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Jukebox Joker (hrs_412694884) | 6yo G | 153lb | OR 84 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 1/26) | headgear - | last run 210 days | form /128-3 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.00
    comment: Jukebox Joker is hard to fancy after 210 days off, with a trainer cold at one winner from 26 in the last fortnight, and he carries 153 lb. On the plus side, he was third last time out, a winner four starts back, and has run over today's trip and going.
    DATA: model 14.5% | style Leader (led 63% of runs) | runs in data 4 | last 3: 4 Feb Sedgefield Hurdle 19.9f Good To Soft 2/7; 26 Feb Ludlow Hurdle 21.2f Good To Soft 8/8; 5 May Ffos Las Hurdle 20f Good 3/10
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 210-day break; Pace: likely to be taken on for the lead
- Calibos (hrs_39059783) | 4yo G | 161lb | OR 92 | draw 0 | jockey Gavin Sheehan | trainer Jo Davis (14d 0/0) | headgear tp | last run 34 days | form 4-338 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 29.00
    comment: Calibos was third in two of his last four outings, a pair of thirds two and three starts back, and he has run on today's going before, so he looks a solid threat at 161 lb off 92. The one concern is an eighth last time out, 34 days ago, which he needs to bounce back from.
    DATA: model 14.0% | style Leader (led 38% of runs) | runs in data 4 | last 3: 8 May Market Rasen Hurdle 16.6f Good 3/10; 7 Oct Worcester Hurdle 16f Good 3/10; 28 Oct Huntingdon Hurdle 16f Good 8/9
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -10.7% vs that field (faded); Pace: likely to be taken on for the lead
- Mio Amico (hrs_53960228) | 4yo G | 155lb | OR 86 | draw 0 | jockey Nathan Moscrop | trainer Michael Keady (14d 1/5) | headgear h | last run 30 days | form 897 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 42.00
    comment: Mio Amico is hard to fancy, having finished seventh, ninth and eighth in his last three starts and yet to win in that spell, while carrying 155 lb off an official mark of 86.
    DATA: model 2.8% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 17 Oct Market Rasen Hurdle 16.5f Good 8/8; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 9/11; 1 Nov Huntingdon Hurdle 16f Good 7/10 fig 78
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 78, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Last-run finishing speed -2.1% vs that field (faded); Poor recent finishing positions
- Eyeeye (hrs_30455124) | 6yo G | 155lb | OR 86 | draw 0 | jockey Kielan Woods | trainer Clare Ellam (14d 0/2) | headgear - | last run 4 days | form 084797 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 50.00
    comment: Eyeeye is yet to win in his last six, with a seventh last time out and a fourth four starts back his best finish, though he has run over today's trip and going and is back quickly after four days.
    DATA: model 4.1% | style Held up (led 5% of runs) | runs in data 11 | last 3: 6 Nov Fontwell Hurdle 17.5f Good 7/10 fig 73; 24 Nov Southwell Hurdle 24.5f Good 9/9 fig 76; 27 Nov Doncaster Hurdle 19.5f Good 7/8 fig 71
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 76, 10 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Last-run finishing speed -3.1% vs that field (faded); Poor recent finishing positions
- Don't Cheddar Tear (hrs_39768666) | 7yo M | 142lb | OR 72 | draw 0 | jockey Tabitha Worsley | trainer Georgie Howell (14d 0/2) | headgear - | last run 267 days | form 0/96P- | MARKET 0.7% | 09:00 median 126.00 | Matchbook 260.00
    comment: Don't Cheddar Tear is hard to fancy: she was pulled up last time out, has finished no better than a sixth two starts back, and returns after 267 days off.
    DATA: model 2.2% | style Leader (led 57% of runs) | runs in data 3 | last 3: 27 Jan Chepstow Hurdle 16.1f Soft 9/10; 19 Feb Huntingdon Hurdle 20.7f Heavy 6/9; 9 Mar Stratford Hurdle 22f Soft PU/9
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 72, 16 lb below field average; Poor recent finishing positions; Returns from a 267-day break; Pulled up in 1 of its last 3 jumps runs; Pace: likely to be taken on for the lead
