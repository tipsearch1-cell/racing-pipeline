# Card review packet: Market Rasen, 2026-12-03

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
{"meeting": "market_rasen", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:48 Market Rasen | race_id rac_32306385644 | Think Thoroughbred, Think Ireland Conditional Jockeys' Handicap Hurdle Race
Hurdle | Class 4 | 2m0f125y | going Good To Soft | Turf | 6 runners | rating band 0-110 | age 3yo+
DATA pace: Even - Two likely leaders (Lightning Flash, Tiny Riot). A fair, even gallop is most likely.
- Final Surprise (hrs_51557975) | 5yo G | 164lb | OR 106 | draw 0 | jockey Tom Broughton | trainer Alastair Ralph (14d 0/9) | headgear - | last run 20 days | form 5-1347 | MARKET 34.3% | 09:00 median 2.63 | Matchbook -
    comment: The risk is a seventh last time out, and he carries 164 lb.
    DATA: model 14.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 16 May Uttoxeter Hurdle 19.9f Good 3/8; 28 Oct Huntingdon Hurdle 16f Good 4/8 fig 107; 13 Nov Cheltenham Hurdle 16.5f Good 7/16 fig 106
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Ballygeary (hrs_29522605) | 9yo G | 164lb | OR 106 | draw 0 | jockey Joshua Thompson | trainer Mike Sowersby (14d 0/8) | headgear t | last run 21 days | form 355122 | MARKET 25.1% | 09:00 median 3.50 | Matchbook -
    comment: Ballygeary arrives in cracking form, a second last time out, another second two starts back and a winner three starts back, and he has run over today's trip and on this going before. The risk is the 164 lb he carries, a hefty burden to shoulder.
    DATA: model 25.6% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 8 Oct Market Rasen Hurdle 16.6f Good 1/6; 17 Oct Market Rasen Hurdle 16.5f Good 2/6 fig 107; 12 Nov Market Rasen Hurdle 16.5f Good To Soft 2/7 fig 104
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Aged 9, older than most of this field
- Lightning Flash (hrs_37686894) | 6yo G | 168lb | OR 110 | draw 0 | jockey Amber Jackson-Fennell(8) | trainer Nigel & Willy Twiston-Davies (14d 2/22) | headgear - | last run 21 days | form 3-3416 | MARKET 20.5% | 09:00 median 4.50 | Matchbook -
    comment: He has run over today's trip and going, and a 21-day break looks fine, but a sixth last time out and 168 lb are the concerns.
    DATA: model 20.3% | style Leader (led 38% of runs) | runs in data 5 | last 3: 28 Sep Newton Abbot Hurdle 16.8f Good 4/5; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 1/6 fig 110; 12 Nov Hereford Hurdle 21.5f Good To Firm 6/7 fig 101
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -2.5% vs that field (faded); Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Freddy Robinson (hrs_25082330) | 7yo G | 170lb | OR 112 | draw 0 | jockey Oakley Brown | trainer Brian Ellison (14d 0/9) | headgear - | last run 34 days | form 86/1-5 | MARKET 11.3% | 09:00 median 7.50 | Matchbook -
    comment: Freddy Robinson won two starts back and was fifth last time out, and he returns after 34 days having run over today's trip and going before.
    DATA: model 14.0% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 24 Sep Southwell Flat 11.1f Standard 4/7; 23 Oct Wolverhampton (AW) Flat 9.5f Standard 6/10 fig 47; 30 Oct Newcastle (AW) Flat 10f Standard 6/14 fig 55
    DATA for: Official rating 112, 6 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Carries 9 lb more than average
- Berkshire Smudge (hrs_39960200) | 4yo G | 153lb | OR 95 | draw 0 | jockey Jamie Brace | trainer Rebecca Curtis (14d 1/16) | headgear - | last run 35 days | form 465-85 | MARKET 5.8% | 09:00 median 15.00 | Matchbook -
    comment: Berkshire Smudge is winless in his last five, finishing fifth last time out, with an eighth and a fifth before that, so he is hard to fancy off 153 lb.
    DATA: model 11.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 12 Apr Ffos Las Hurdle 15.8f Good To Soft 5/12; 5 May Ffos Las Hurdle 15.8f Good 8/12; 29 Oct Ffos Las Hurdle 16f Heavy 5/7
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 95, 11 lb below field average; Last-run finishing speed -5.4% vs that field (faded)
- Tiny Riot (hrs_57103466) | 3yo G | 148lb | OR 105 | draw 0 | jockey Murray Dodd | trainer Max Young (14d 0/2) | headgear - | last run 19 days | form 122P | MARKET 3.0% | 09:00 median 26.00 | Matchbook -
    comment: Tiny Riot was pulled up last time out, which is hard to overlook, though he was second two starts back, another second three starts back, and a winner four starts back.
    DATA: model 14.0% | style Leader (led 63% of runs) | runs in data 7 | last 3: 12 Jul Stratford Hurdle 16.3f Good To Firm 2/4; 22 Jul Lingfield Flat 16.3f Good To Firm 5/7; 14 Nov Cheltenham Hurdle 16.5f Good PU/8
    DATA for: Has won at this trip or further; Carries 13 lb less than average
    DATA against: Pulled up in 1 of its last 4 jumps runs

## 12:23 Market Rasen | race_id rac_32306387581 | Visit Irish Bloodstock Sales With ITM Juvenile Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m0f125y | going Good To Soft | Turf | 11 runners | rating band - | age 3yo
DATA pace: Lone leader - Changing Lanes is the only habitual front-runner and may be allowed an easy lead.
- Mature (hrs_55177052) | 3yo G | 154lb | OR - | draw 0 | jockey Jonathan Burke | trainer James Owen (14d 7/47) | headgear - | last run 83 days | form - | MARKET 24.9% | 09:00 median 3.25 | Matchbook - | CHECK (skip line 3.09)
    comment: Mature is unexposed with no recorded form to go on, so he's open to improvement. He returns after 83 days off and carries 154 lb, and his debut-style profile makes him one to learn about rather than rely on.
    DATA: model 6.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Changing Lanes (hrs_63875364) | 3yo G | 154lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/21) | headgear - | last run 30 days | form 3 | MARKET 23.1% | 09:00 median 3.50 | Matchbook -
    comment: Changing Lanes finished third last time out, 30 days ago, and has run over today's trip, so he arrives fresh enough and in decent order.
    DATA: model 23.4% | style Leader (led 54% of runs) | runs in data 4 | last 3: 18 May Roscommon Flat 10.3f Yielding To Soft 2/13; 18 Jun Leopardstown Flat 13f Good To Firm 4/10; 3 Nov Warwick Hurdle 16f Good 3/7 fig 100
    DATA for: Trainer 24% wins (5/21), last 14 days; Good recent finishing positions; Pace: may get an uncontested lead
- Abdulhamid (hrs_55545469) | 3yo G | 154lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/46) | headgear - | last run 137 days | form - | MARKET 17.7% | 09:00 median 4.50 | Matchbook -
    comment: Abdulhamid is unexposed with no recorded form to lean on, so he remains open to improvement. He returns after 137 days off and shoulders 154 lb, a notable burden for one so lightly raced.
    DATA: model 6.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 24% wins (11/46), last 14 days
    DATA against: Returns from a 137-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Dastan (hrs_58412018) | 3yo G | 154lb | OR - | draw 0 | jockey Tom Bellamy | trainer Alan King (14d 2/20) | headgear - | last run 165 days | form - | MARKET 13.3% | 09:00 median 5.50 | Matchbook -
    comment: Dastan is a lightly raced, unexposed gelding with no recorded form to go on, so there should be plenty of scope for improvement. He returns after 165 days off and carries 154 lb.
    DATA: model 6.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 165-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lion In Zion (hrs_17395390453) | 3yo G | 154lb | OR 119 | draw 0 | jockey Jack Tudor | trainer David Pipe (14d 1/23) | headgear - | last run 18 days | form 93-F | MARKET 7.2% | 09:00 median 11.00 | Matchbook -
    comment: Lightly raced and unexposed, Lion In Zion fell last time out, 18 days ago, but was third two starts back, so he looks open to improvement while still yet to win. He carries 154 lb off 119, though the yard's 1/23 in the last 14 days is a concern.
    DATA: model 7.0% | style Unknown | runs in data 1 | last 3: 15 Nov Fontwell Hurdle 17.5f Soft F/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Electric Gambler (hrs_65938537) | 3yo G | 154lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 5/38) | headgear t | last run 38 days | form - | MARKET 7.2% | 09:00 median 12.50 | Matchbook -
    comment: Electric Gambler is unexposed, with no recorded form to go on, so he could have more to offer. He returns after 38 days off and carries 154 lb.
    DATA: model 15.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 9 Sep Kempton Flat 8f Standard To Slow 10/11; 5 Oct Wolverhampton Flat 12.2f Standard 6/11; 26 Oct Kempton (AW) Flat 16f Standard / Slow 1/12 fig 58
    DATA against: First run over hurdles in our data
- La Kosmos (hrs_59460947) | 3yo F | 147lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Alan King (14d 2/20) | headgear - | last run 59 days | form - | MARKET 1.9% | 09:00 median 41.00 | Matchbook -
    comment: Unexposed and open to improvement, La Kosmos has no recorded form to lean on, yet she returns after 59 days off and shoulders 147 lb. Lightly raced, she has plenty to prove but also scope to progress.
    DATA: model 13.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 30 Jul Wolverhampton Flat 12.2f Standard 8/12; 29 Aug Windsor Flat 11.4f Soft 3/13; 5 Oct Wolverhampton Flat 12.2f Standard 2/11
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data
- Trio Magic (hrs_63908929) | 3yo G | 154lb | OR - | draw 0 | jockey Danny McMenamin | trainer Micky Hammond & Becky Smith (14d 1/14) | headgear - | last run 228 days | form P- | MARKET 1.5% | 09:00 median 51.00 | Matchbook -
    comment: Lightly raced and unexposed, Trio Magic was pulled up last time out and returns after 228 days off, so there's scope for improvement from a gelding yet to win in his recent form. He carries 154 lb.
    DATA: model 6.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 228-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Berkshire Schmokin (hrs_50434251) | 3yo G | 154lb | OR - | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/16) | headgear - | last run 202 days | form - | MARKET 1.2% | 09:00 median 67.00 | Matchbook -
    comment: Berkshire Schmokin is unexposed with no recorded form to go on, and he returns after 202 days off. He carries 154 lb, and with so little on his record there could well be improvement to come.
    DATA: model 6.8% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 26 Mar Chelmsford Flat 10f Standard 5/6; 24 Apr Doncaster Flat 10.2f Good To Firm 8/9; 15 May Newbury Flat 10f Good 14/14
    DATA against: Last-run finishing speed -6.3% vs that field (faded); Returns from a 202-day break; First run over hurdles in our data
- Captain Bruce (hrs_52710350) | 3yo G | 154lb | OR - | draw 0 | jockey Oscar Palmer(7) | trainer Andrew Crook (14d 0/4) | headgear - | last run 30 days | form 66 | MARKET 1.1% | 09:00 median 101.00 | Matchbook -
    comment: The main risk is the 154 lb he carries, with him yet to win in his last two starts.
    DATA: model 2.5% | style Held up (led 5% of runs) | runs in data 9 | last 3: 22 Sep Beverley Flat 9.9f Good 8/12; 14 Oct Wetherby Hurdle 16f Good To Firm 6/7 fig 63; 3 Nov Sedgefield Hurdle 17f Good 6/8 fig 73
    DATA against: Poor recent finishing positions
- Karios (hrs_56494739) | 3yo G | 154lb | OR - | draw 0 | jockey Jack Quinlan | trainer Matt Crawley (14d 0/3) | headgear h | last run 12 days | form 60 | MARKET 0.8% | 09:00 median 151.00 | Matchbook -
    comment: Lightly raced and unexposed, Karios returns quickly after a sixth two starts back and an unplaced effort last time out, just 12 days ago. He is yet to win in his last two starts, so there could be improvement to come from this 154 lb burden.
    DATA: model 4.5% | style Held up (led 8% of runs) | runs in data 3 | last 3: 28 Apr Yarmouth Flat 10.1f Good 1/10; 3 Nov Warwick Hurdle 16f Good 6/7; 21 Nov Huntingdon Hurdle 16f Good 10/13

## 12:58 Market Rasen | race_id rac_32306389518 | ITM Mares' Handicap Hurdle Race
Hurdle | Class 5 | 2m7f16y | going Good To Soft | Turf | 12 runners | rating band 0-100 | age 4yo+
DATA pace: Strong pace - 5 habitual front-runners (Diamond Grace, Innisfree Lass, It's Maisy, Briery Butterfly, Millena Agent). A contested lead should set things up for horses coming from behind.
- Fireball Frenzy (hrs_40919984) | 6yo M | 167lb | OR 97 | draw 0 | jockey Charlie Hammond | trainer Stuart Edmunds (14d 2/14) | headgear p | last run 21 days | form 1P2/52 | MARKET 15.2% | 09:00 median 5.00 | Matchbook - | CHECK (skip line 4.75)
    DATA: model 7.2% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 22 Oct Ffos Las Hurdle 20f Soft 5/8 fig 93; 12 Nov Market Rasen Hurdle 23f Good To Soft 2/8 fig 95
    DATA for: Best recent form figure 95, 8 lb above field average; Official rating 97, 6 lb above field average
    DATA against: Carries 6 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Briery Butterfly (hrs_39020926) | 7yo M | 164lb | OR 94 | draw 0 | jockey Sam Twiston-Davies | trainer Henry Daly (14d 2/11) | headgear - | last run 21 days | form 23F-43 | MARKET 14.6% | 09:00 median 5.50 | Matchbook -
    comment: Briery Butterfly arrives in decent shape, third last time out and fourth the start before, with a second five starts back, and she has run over today's trip and going. Yet winless in her last five and carrying 164 lb, she may find the weight a stiff ask.
    DATA: model 9.6% | style Leader (led 43% of runs) | runs in data 5 | last 3: 1 Apr Southwell Hurdle 24.3f Good F/7; 10 May Ludlow Hurdle 23.8f Good 4/8; 12 Nov Market Rasen Hurdle 23f Good To Soft 3/8 fig 92
    DATA for: Best recent form figure 92, 5 lb above field average
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Mild Magic (hrs_48853959) | 6yo M | 159lb | OR 89 | draw 0 | jockey Jack Tudor | trainer Neil Mulholland (14d 0/17) | headgear - | last run 27 days | form 432-12 | MARKET 13.7% | 09:00 median 5.50 | Matchbook -
    comment: Mild Magic has been bang in the frame lately, second last time out, a winner two starts back, and a second three starts back, but she carries 159 lb off an official mark of 89.
    DATA: model 13.4% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 6 Apr Plumpton Hurdle 25f Good 2/6; 19 Oct Plumpton Hurdle 25f Good 1/5 fig 80; 6 Nov Fontwell Hurdle 26f Good 2/4 fig 82
    DATA for: Last-run finishing speed +6.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 82, 5 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Trainer 0 wins from 17 runs, last 14 days
- Stylia (hrs_41190093) | 6yo M | 154lb | OR 84 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/46) | headgear p | last run 21 days | form 43/2-2 | MARKET 13.1% | 09:00 median 6.00 | Matchbook -
    comment: Stylia is winless in her last four, though she has been second twice running, with a third and a fourth before that, and she has run over today's trip and going.
    DATA: model 4.3% | style Unknown | runs in data 1 | last 3: 12 Nov Market Rasen Hurdle 20.5f Good To Soft 2/6 fig 81
    DATA for: Trainer 24% wins (11/46), last 14 days; Carries 7 lb less than average
    DATA against: Best recent form figure 81, 6 lb below field average; Official rating 84, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Diamond Grace (hrs_51434425) | 5yo M | 168lb | OR 98 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 5/38) | headgear - | last run 21 days | form 5-3251 | MARKET 12.2% | 09:00 median 6.50 | Matchbook -
    comment: Diamond Grace arrives in fine heart, a winner last time out just 21 days ago, and she has run over today's trip and on this going before.
    DATA: model 20.9% | style Leader (led 43% of runs) | runs in data 5 | last 3: 15 Jul Uttoxeter Hurdle 19.9f Good 2/8; 25 Aug Stratford Hurdle 18.7f Good To Firm 5/8; 12 Nov Market Rasen Hurdle 23f Good To Soft 1/8 fig 95
    DATA for: Best recent form figure 95, 8 lb above field average; Official rating 98, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Pace: likely to be taken on for the lead
- Tantivy Vavoom (hrs_51558129) | 6yo M | 163lb | OR 93 | draw 0 | jockey Danny McMenamin | trainer Ruth Jefferson (14d 1/5) | headgear - | last run 234 days | form P764P- | MARKET 9.5% | 09:00 median 8.00 | Matchbook -
    comment: Pulled up last time out and a long 234 days off, Tantivy Vavoom has been winless in her last five, though a fourth two starts back shows she can still make the frame of a race.
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 15 Jan Newcastle Hurdle 20.3f Good To Soft 6/16; 3 Mar Newcastle Hurdle 20.3f Good To Soft 4/12; 13 Apr Hexham Hurdle 20.1f Good PU/9
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Returns from a 234-day break; Pulled up in 1 of its last 3 jumps runs
- It's Maisy (hrs_30726213) | 8yo M | 165lb | OR 95 | draw 0 | jockey Oscar Palmer(7) | trainer Joel Parkinson & Sue Smith (14d 2/16) | headgear - | last run 21 days | form 431-85 | MARKET 6.4% | 09:00 median 11.00 | Matchbook -
    comment: It's Maisy has a win in her last five starts, a winner three starts back, and she has run over today's trip and on this going before, returning fresh after 21 days. The risk is a fifth last time out and an eighth before that, while carrying 165 lb.
    DATA: model 11.5% | style Prominent (led 43% of runs) | runs in data 7 | last 3: 11 Apr Newcastle Hurdle 23.7f Good 1/4; 2 May Hexham Hurdle 23.3f Good 8/15; 12 Nov Market Rasen Hurdle 23f Good To Soft 5/8 fig 90
    DATA for: Has won at this trip or further
- Apieceovfortune (hrs_47377526) | 6yo M | 158lb | OR 88 | draw 0 | jockey Jack Andrews | trainer Pam Sly (14d 0/4) | headgear - | last run 293 days | form 01613- | MARKET 4.7% | 09:00 median 17.00 | Matchbook -
    comment: Apieceovfortune showed up well with a third last time out, and she has won twice in her last five starts, though that run came 293 days ago, so fitness is the question.
    DATA: model 10.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 18 Jan Fakenham Hurdle 23.4f Good To Soft 1/4; 13 Feb Fakenham Hurdle 23.4f Soft 3/5
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 293-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Warrioress (hrs_50622369) | 6yo M | 155lb | OR 85 | draw 0 | jockey Jonathan Burke | trainer Alex Hales (14d 1/10) | headgear - | wind surgery | last run 32 days | form /P95-8 | MARKET 4.1% | 09:00 median 19.00 | Matchbook -
    comment: Warrioress has been out of the frame lately, with an eighth last time out, a fifth two starts back and a ninth before that, and she's winless in her last four.
    DATA: model 4.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Feb Ludlow Hurdle 21.2f Soft 9/12; 19 Feb Huntingdon Hurdle 20.7f Heavy 5/9; 1 Nov Worcester Hurdle 23f Good To Soft 8/9
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 85, 6 lb below field average; Last-run finishing speed -5.2% vs that field (faded)
- Millena Agent (hrs_50188250) | 6yo M | 156lb | OR 86 | draw 0 | jockey Jamie Hamilton | trainer Mr Mark Walford (14d 1/16) | headgear - | last run 138 days | form 2-3733 | MARKET 3.0% | 09:00 median 26.00 | Matchbook -
    comment: Without a win in her last five, Millena Agent has been placed third three times, including last time out, but she returns after 138 days off and carries 156 lb.
    DATA: model 3.5% | style Leader (led 63% of runs) | runs in data 4 | last 3: 21 Jun Hexham Hurdle 20.1f Good 7/10; 28 Jun Cartmel Hurdle 17.2f Good 3/9; 18 Jul Market Rasen Chase 23.9f Good 3/7
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 138-day break; Pace: likely to be taken on for the lead
- Khaleesi Queen (hrs_58535267) | 6yo M | 154lb | OR 84 | draw 0 | jockey Alice Stevens(3) | trainer Micky Hammond & Becky Smith (14d 1/14) | headgear h | last run 15 days | form 9955-5 | MARKET 1.8% | 09:00 median 41.00 | Matchbook -
    comment: Khaleesi Queen is winless in her last five, with three fifths latest but a pair of ninths before that, and she carries 154 lb off an official mark of 84.
    DATA: model 2.0% | style Held up (led 5% of runs) | runs in data 5 | last 3: 3 Mar Newcastle Hurdle 20.3f Good To Soft 5/12; 17 Mar Wetherby Hurdle 19.7f Good To Soft 5/6; 18 Nov Hexham Hurdle 20f Good To Soft 5/9 fig 74
    DATA for: Carries 7 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 74, 13 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Official rating 84, 7 lb below field average; Last-run finishing speed -2.1% vs that field (faded)
- Innisfree Lass (hrs_30589244) | 8yo M | 166lb | OR 96 | draw 0 | jockey Tom Bellamy | trainer Joey Ramsden (14d 0/8) | headgear t | last run 9 days | form 315-P6 | MARKET 1.7% | 09:00 median 41.00 | Matchbook -
    comment: Quick back-up after nine days and a mare who has run over today's trip and on this going, with a win four starts back and a third five starts back, and she carries 166 lb today.
    DATA: model 6.3% | style Leader (led 54% of runs) | runs in data 6 | last 3: 14 Mar Fontwell Hurdle 25.8f Soft 5/6; 26 Jun Bangor-on-Dee Hurdle 23.1f Good PU/8; 24 Nov Southwell Hurdle 24.5f Good 6/9 fig 90
    DATA for: Official rating 96, 5 lb above field average; Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days; Carries 5 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead

## 1:33 Market Rasen | race_id rac_32306391455 | Laver Leisure Sunshine All Round Handicap Hurdle Race
Hurdle | Class 5 | 2m4f139y | going Good To Soft | Turf | 8 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Dartmouth Rose is the only habitual front-runner and may be allowed an easy lead.
- Lone Star (hrs_28592487) | 9yo M | 154lb | OR 85 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 3/20) | headgear tp | last run 6 days | form 746471 | MARKET 28.9% | 09:00 median 3.00 | Matchbook - | CHECK (skip line 2.85)
    comment: Won last time out and turned out again just six days later, but that came after a run of mid-to-low finishes, including a seventh two starts back and a fourth three starts back.
    DATA: model 19.8% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 4 Oct Kelso Hurdle 20.9f Good To Firm 4/8; 7 Nov Kelso Hurdle 21f Good 7/11 fig 82; 27 Nov Musselburgh Hurdle 20f Soft 1/8 fig 92
    DATA for: Best recent form figure 92, 6 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Aged 9, older than most of this field
- Stung By Tariffs (hrs_52710427) | 5yo G | 168lb | OR 99 | draw 0 | jockey Stan Sheppard | trainer Henry Daly (14d 2/11) | headgear - | last run 29 days | form 463P-3 | MARKET 25.3% | 09:00 median 3.50 | Matchbook -
    comment: Stung By Tariffs comes here in decent heart after a third last time out, and a fresh 29 days since that run suits. He has run on today's going before and, though yet to win in his last five starts, he looks the pick on overall profile despite a hefty 168 lb.
    DATA: model 20.6% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 2 Feb Southwell Hurdle 15.8f Good To Soft 3/10; 5 Mar Haydock Hurdle 21.2f Good To Soft PU/9; 4 Nov Chepstow Hurdle 19.5f Good To Soft 3/16 fig 99
    DATA for: Best recent form figure 99, 13 lb above field average; Official rating 99, 11 lb above field average; Last-run finishing speed +5.2% vs that field (finished strongly)
    DATA against: Carries 12 lb more than average; Pulled up in 1 of its last 3 jumps runs
- Chief Sunday (hrs_40075693) | 6yo G | 156lb | OR 87 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 2/22) | headgear p | last run 49 days | form 6P9-78 | MARKET 21.2% | 09:00 median 3.75 | Matchbook -
    comment: The risk is a 49-day absence under 156 lb.
    DATA: model 12.0% | style Held up (led 4% of runs) | runs in data 7 | last 3: 19 Apr Stratford Hurdle 18.7f Good 9/13; 20 May Warwick Hurdle 16f Good 7/7; 15 Oct Fontwell Hurdle 17.5f Good To Soft 8/9
    DATA against: Last-run finishing speed -3.3% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Mr Maximillian (hrs_62235782) | 5yo G | 165lb | OR 96 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/46) | headgear t | last run 35 days | form 64-66 | MARKET 12.5% | 09:00 median 7.00 | Matchbook -
    comment: Mr Maximillian has been consistent without a win, finishing sixth last time out, sixth two starts back and a fourth three starts back, and he has run on today's going before.
    DATA: model 10.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 24 Apr Perth Hurdle 16.2f Good 4/8; 7 Oct Worcester Hurdle 16f Good 6/12; 29 Oct Stratford Hurdle 16.5f Good To Soft 6/10
    DATA for: Official rating 96, 8 lb above field average; Trainer 24% wins (11/46), last 14 days
    DATA against: Carries 8 lb more than average
- Dartmouth Rose (hrs_412694870) | 6yo M | 165lb | OR 96 | draw 0 | jockey Jack Quinlan | trainer Matt Crawley (14d 0/3) | headgear p | last run 31 days | form 411-14 | MARKET 5.5% | 09:00 median 15.00 | Matchbook -
    DATA: model 26.7% | style Leader (led 54% of runs) | runs in data 5 | last 3: 13 Apr Fakenham Hurdle 23.4f Good 1/4; 4 May Fakenham Hurdle 23.4f Good 1/6; 2 Nov Southwell Hurdle 24.5f Good 4/8 fig 88
    DATA for: Official rating 96, 8 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Last-run finishing speed -2.6% vs that field (faded); Carries 8 lb more than average
- Mio Amico (hrs_53960228) | 4yo G | 155lb | OR 86 | draw 0 | jockey Nathan Moscrop | trainer Michael Keady (14d 1/6) | headgear h | last run 32 days | form 897 | MARKET 3.4% | 09:00 median 26.00 | Matchbook -
    comment: Mio Amico is hard to fancy, having finished seventh, ninth and eighth in his last three starts and still yet to win in that spell.
    DATA: model 3.4% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 17 Oct Market Rasen Hurdle 16.5f Good 8/8; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 9/11; 1 Nov Huntingdon Hurdle 16f Good 7/10 fig 78
    DATA against: Best recent form figure 78, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Last-run finishing speed -2.1% vs that field (faded); Poor recent finishing positions
- Ifyouhaveaplan (hrs_63357049) | 5yo G | 147lb | OR 78 | draw 0 | jockey Murray Dodd(5) | trainer Louise Allan (14d 0/2) | headgear p (1st time) | last run 12 days | form 56875P | MARKET 2.2% | 09:00 median 36.00 | Matchbook -
    comment: The big risk is form, though: he pulled up last time and is winless in his last six.
    DATA: model 4.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 15 Sep Uttoxeter Hurdle 19.9f Good 7/9; 1 Oct Southwell Hurdle 20.4f Good 5/5; 21 Nov Huntingdon Hurdle 25f Good PU/11
    DATA for: Carries 10 lb less than average; First-time headgear
    DATA against: Official rating 78, 10 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Lynxman (hrs_54242650) | 3yo G | 142lb | OR 77 | draw 0 | jockey Charlie Maggs | trainer Mike Sowersby (14d 0/8) | headgear p (1st time) | last run 30 days | form 5458 | MARKET 1.0% | 09:00 median 81.00 | Matchbook -
    DATA: model 3.3% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 26 Sep Market Rasen Hurdle 16.6f Good 4/7; 14 Oct Wetherby Hurdle 16f Good To Firm 5/7 fig 73; 3 Nov Sedgefield Hurdle 20f Good 8/11 fig 63
    DATA for: Carries 14 lb less than average; First-time headgear
    DATA against: Best recent form figure 73, 13 lb below field average; Official rating 77, 11 lb below field average; Trainer 0 wins from 8 runs, last 14 days

## 2:08 Market Rasen | race_id rac_32306393392 | Irish Thoroughbred Marketing Handicap Steeple Chase
Chase | Class 5 | 2m7f191y | going Good To Soft | Turf | 11 runners | rating band 0-105 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Moor End (hrs_39488309) | 7yo G | 162lb | OR 96 | draw 0 | jockey Lilly Pinchin | trainer Emma-Jane Bishop (14d 1/2) | headgear t | last run 35 days | form 22U1-3 | MARKET 18.8% | 09:00 median 4.50 | Matchbook - | CHECK (skip line 4.27)
    comment: Moor End arrives in solid nick, third last time out and a winner two starts back, and he has run over today's trip and going before, though 35 days off and 162 lb on his back temper enthusiasm.
    DATA: model 11.8% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 14 Mar Uttoxeter Chase 20f Soft UR/5; 26 Mar Chepstow Chase 23.6f Good To Soft 1/10; 29 Oct Stratford Chase 22.5f Good To Soft 3/6 fig 90
    DATA for: Best recent form figure 90, 8 lb above field average; Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 4 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Enjoy Your Life (hrs_21378427) | 9yo G | 168lb | OR 102 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/18) | headgear - | last run 587 days | form 2P326/ | MARKET 16.7% | 09:00 median 4.50 | Matchbook -
    comment: Enjoy Your Life has been to the frame in three of his last five, with a second two starts back, a third three starts back and a second five starts back, and has run over today's trip and going before.
    DATA: model 7.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 102, 10 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 587-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Washington Parks (hrs_46483087) | 7yo G | 167lb | OR 101 | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 7/20) | headgear p (1st time) | last run 226 days | form 400/0- | MARKET 16.0% | 09:00 median 5.00 | Matchbook -
    DATA: model 7.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Apr Ffos Las Hurdle 23.9f Good 12/12
    DATA for: Official rating 101, 9 lb above field average; Trainer 35% wins (7/20), last 14 days; First-time headgear
    DATA against: Last-run finishing speed -4.9% vs that field (faded); Carries 8 lb more than average; Returns from a 226-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Streamsforth Lad (hrs_34666135) | 8yo G | 165lb | OR 99 | draw 0 | jockey Sean Bowen | trainer Gary Hanmer (14d 1/10) | headgear tp | last run 229 days | form UF223- | MARKET 13.9% | 09:00 median 6.00 | Matchbook -
    DATA: model 23.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 31 Mar Bangor-on-Dee Chase 24.1f Good 2/10; 13 Apr Hexham Chase 24.2f Good 2/14; 18 Apr Bangor-on-Dee Chase 24.1f Good 3/14
    DATA for: Official rating 99, 7 lb above field average; Last-run finishing speed +4.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 6 lb more than average; Returns from a 229-day break; Fell or unseated in 2 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- La Higuera (hrs_35243285) | 7yo G | 168lb | OR 102 | draw 0 | jockey Kevin Brogan | trainer Toby Lawes (14d 0/4) | headgear p | last run 25 days | form 3115-4 | MARKET 12.4% | 09:00 median 6.50 | Matchbook -
    comment: La Higuera has won two of his last five, taking victory three and four starts back, and he has run over today's trip and going before. Fourth last time out after 25 days off is respectable, but 168 lb is a hefty burden and the main risk.
    DATA: model 13.4% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 2 Feb Southwell Hurdle 24.3f Good To Soft 1/7; 1 Mar Ffos Las Hurdle 23.9f Heavy 5/7; 8 Nov Ffos Las Hurdle 24f Soft 4/11 fig 97
    DATA for: Best recent form figure 97, 15 lb above field average; Official rating 102, 10 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average; First run over fences in our data
- Boys of Wexford (hrs_24769822) | 9yo G | 147lb | OR 81 | draw 0 | jockey David Noonan | trainer Henry Oliver (14d 0/4) | headgear v | last run 21 days | form 41-P53 | MARKET 7.2% | 09:00 median 11.00 | Matchbook -
    comment: Boys of Wexford was third last time out, but he was pulled up three starts back and a fifth two starts back shows inconsistency, with his only win in his last five coming four starts ago.
    DATA: model 6.6% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 6 May Fontwell Chase 26f Good PU/11; 28 Oct Huntingdon Chase 23.5f Good 5/6 fig 74; 12 Nov Market Rasen Chase 21.5f Good To Soft 3/7 fig 78
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 78, 4 lb below field average; Official rating 81, 11 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Mixedwave (hrs_24228890) | 9yo G | 160lb | OR 94 | draw 0 | jockey Jack Andrews | trainer Pam Sly (14d 0/4) | headgear - | last run 251 days | form 74233- | MARKET 7.1% | 09:00 median 11.00 | Matchbook -
    comment: Mixedwave was third last time out, and a third two starts back, but he is yet to win in his last five starts and returns after 251 days off, which tempers things.
    DATA: model 13.8% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 18 Feb Southwell Chase 24.3f Soft 2/7; 11 Mar Huntingdon Chase 23.6f Good 3/6; 27 Mar Wetherby Chase 24.2f Good 3/9
    DATA for: Good recent finishing positions
    DATA against: Returns from a 251-day break
- The Kings Soldier (hrs_53116224) | 5yo G | 142lb | OR 68 | draw 0 | jockey Conor Rabbitt(3) | trainer Peter Winks (14d 0/0) | headgear - | last run 37 days | form 335553 | MARKET 3.6% | 09:00 median 21.00 | Matchbook -
    comment: Winless in his last six, The Kings Soldier is hard to fancy, though a third last time out, after three fifths and thirds either side, shows he's consistent, and he has run over today's trip.
    DATA: model 4.6% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 20 Aug Stratford Chase 27.5f Good To Firm 5/6; 6 Sep Fontwell Chase 26f Good 5/6; 27 Oct Newcastle Chase 23.5f Good 3/4 fig 64
    DATA for: Carries 17 lb less than average
    DATA against: Best recent form figure 64, 18 lb below field average; Official rating 68, 24 lb below field average
- Colonel Jack (hrs_59367266) | 5yo G | 166lb | OR 100 | draw 0 | jockey Jamie Hamilton | trainer Mr Mark Walford (14d 1/16) | headgear tp (1st time) | last run 15 days | form PP4-PP | MARKET 2.2% | 09:00 median 34.00 | Matchbook -
    comment: Colonel Jack has been pulled up in four of his last five outings, with a fourth three starts back the only completed effort, so he is winless and hard to trust.
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 25 Mar Hexham Hurdle 20.1f Soft 4/13; 6 Nov Hexham Hurdle 20f Good PU/9; 18 Nov Hexham Chase 20f Good To Soft PU/12
    DATA for: Official rating 100, 8 lb above field average; First-time headgear
    DATA against: Carries 7 lb more than average; Pulled up in 3 of its last 4 jumps runs
- Pawpaw (hrs_19902526) | 9yo G | 146lb | OR 80 | draw 0 | jockey Caoilin Quinn | trainer D. J. Jeffreys (14d 0/4) | headgear tp | last run 27 days | form 51/P66 | MARKET 1.4% | 09:00 median 51.00 | Matchbook -
    comment: Pawpaw has finished a sixth in each of his last two starts and was pulled up three starts back, so it is hard to fancy him, though he did score four starts back and has run over today's trip and going.
    DATA: model 2.8% | style Held up (led 8% of runs) | runs in data 3 | last 3: 28 Aug Fontwell Chase 21.6f Good PU/7; 12 Oct Worcester Chase 23f Good 6/9; 6 Nov Fontwell Chase 26f Good To Soft 6/6
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 80, 12 lb below field average; Last-run finishing speed -7.3% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Doonbeg Don (hrs_33165132) | 8yo G | 158lb | OR 92 | draw 0 | jockey Richie McLernon | trainer Barry Murphy (14d 0/6) | headgear p | last run 18 days | form 27/PPP | MARKET 0.8% | 09:00 median 67.00 | Matchbook -
    comment: Doonbeg Don has been pulled up in each of his last three outings, which is the worry, though a second five starts back shows he has a bit of ability, and he has run over today's trip.
    DATA: model 2.0% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 22 Oct Ffos Las Chase 19.5f Soft PU/9; 29 Oct Ffos Las Hurdle 20f Heavy PU/6; 15 Nov Fontwell Chase 21.5f Soft PU/9
    DATA against: Poor recent finishing positions; Pulled up in 3 of its last 3 jumps runs

## 2:43 Market Rasen | race_id rac_32306395329 | It Pays To Buy Irish Handicap Steeple Chase
Chase | Class 5 | 2m3f34y | going Good To Soft | Turf | 11 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (Mersey Street, Slievehill). A fair, even gallop is most likely.
- Ostrava du Berlais (hrs_26740252) | 8yo M | 162lb | OR 94 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/18) | headgear - | wind surgery | last run 256 days | form 3P854- | MARKET 19.8% | 09:00 median 4.00 | Matchbook - | CHECK (skip line 3.80)
    comment: The main risk is a 256-day absence, with 162 lb to carry on an official mark of 94.
    DATA: model 6.4% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 16 Jan Windsor Chase 20.2f Soft 8/9; 23 Feb Plumpton Chase 19.8f Soft 5/5; 22 Mar Exeter Chase 24.2f Good 4/5
    DATA against: Returns from a 256-day break
- A Great Excuse (hrs_40494013) | 6yo G | 168lb | OR 100 | draw 0 | jockey Jamie Brace(5) | trainer Nigel & Willy Twiston-Davies (14d 2/22) | headgear t | wind surgery | last run 30 days | form 1F33-3 | MARKET 19.1% | 09:00 median 4.50 | Matchbook -
    DATA: model 13.7% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 9 Feb Catterick Chase 19.2f Soft 3/7; 5 Mar Wincanton Chase 15.7f Good To Soft 3/4; 3 Nov Lingfield Chase 20f Good 3/7 fig 101
    DATA for: Best recent form figure 101, 8 lb above field average; Official rating 100, 7 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 7 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Noble Recall (hrs_39315136) | 7yo G | 156lb | OR 88 | draw 0 | jockey Gavin Sheehan | trainer Anthony Day (14d 0/0) | headgear - | last run 21 days | form P13121 | MARKET 15.9% | 09:00 median 5.00 | Matchbook -
    comment: Noble Recall won last time out and is three from six in recent starts, with a second two starts back, so the form is hard to knock, and he has run over today's trip and going.
    DATA: model 21.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 12 Oct Worcester Chase 20f Good 1/9; 25 Oct Market Rasen Chase 19f Good To Soft 2/5 fig 80; 12 Nov Market Rasen Chase 21.5f Good To Soft 1/7 fig 82
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 82, 11 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Mymilkman (hrs_47621063) | 6yo G | 161lb | OR 93 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 3/17) | headgear - | last run 269 days | form /6PP4- | MARKET 8.5% | 09:00 median 9.50 | Matchbook -
    comment: Mymilkman signed off with a fourth last time out, but he was pulled up in the two runs before that and has been off for 269 days, so fitness is a question.
    DATA: model 3.2% | style Held up (led 8% of runs) | runs in data 2 | last 3: 17 Feb Newbury Hurdle 20.5f Soft PU/6; 9 Mar Plumpton Hurdle 20.5f Good To Soft 4/5
    DATA against: Last-run finishing speed -3.7% vs that field (faded); Returns from a 269-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over fences in our data
- Mersey Street (hrs_29226127) | 8yo G | 162lb | OR 94 | draw 0 | jockey Richie McLernon | trainer Jonjo & A.J. O'Neill (14d 5/38) | headgear p | last run 30 days | form 27-162 | MARKET 8.4% | 09:00 median 10.00 | Matchbook -
    comment: Runner-up last time out and a winner three starts back, Mersey Street has run over today's trip and going, though a sixth and a seventh in the last five show his consistency wobbles.
    DATA: model 11.5% | style Leader (led 63% of runs) | runs in data 7 | last 3: 6 May Fontwell Chase 19.5f Good 1/8; 17 Oct Stratford Chase 22.5f Good 6/7; 3 Nov Lingfield Chase 20f Good 2/7 fig 95
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Get In Order (hrs_51831794) | 6yo G | 161lb | OR 93 | draw 0 | jockey David Noonan | trainer Henry Oliver (14d 0/4) | headgear - | last run 20 days | form 400-73 | MARKET 6.3% | 09:00 median 13.00 | Matchbook -
    comment: Third last time out and just 20 days ago, Get In Order arrives fresh and in decent order, having run over today's trip and going before.
    DATA: model 8.0% | style Held up (led 4% of runs) | runs in data 4 | last 3: 1 Apr Wincanton Hurdle 19.8f Good 11/11; 21 Oct Worcester Hurdle 20f Good To Soft 7/8 fig 81; 13 Nov Southwell Chase 20.5f Good 3/9 fig 92
- Woodview Lad (hrs_51800392) | 5yo G | 163lb | OR 95 | draw 0 | jockey Kevin Brogan | trainer Gary Hanmer (14d 1/10) | headgear - | last run 20 days | form 983-P2 | MARKET 6.2% | 09:00 median 13.00 | Matchbook -
    comment: Woodview Lad bounced back with a second last time out, just 20 days ago, after a pulled up and a third in the two runs before that.
    DATA: model 9.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 13 Apr Hexham Hurdle 20.1f Good 3/10; 2 Nov Southwell Hurdle 20.5f Good PU/11; 13 Nov Southwell Chase 20.5f Good 2/9 fig 95
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Not Now Tayto (hrs_38305519) | 8yo G | 143lb | OR 75 | draw 0 | jockey Oscar Palmer(5) | trainer Joel Parkinson & Sue Smith (14d 2/16) | headgear t | last run 901 days | form 53P27/ | MARKET 5.8% | 09:00 median 15.00 | Matchbook -
    comment: Winless in his last five and returning after 901 days off, Not Now Tayto was seventh last time out, though a second two starts back and a third four starts back show he has been in the frame before.
    DATA: model 5.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 18 lb less than average
    DATA against: Official rating 75, 18 lb below field average; Returns from a 901-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Manowest (hrs_35243383) | 8yo G | 168lb | OR 100 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/46) | headgear p | last run 146 days | form 63-P3P | MARKET 5.3% | 09:00 median 15.00 | Matchbook -
    DATA: model 9.8% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 13 May Perth Hurdle 26.6f Good To Soft PU/11; 9 Jun Southwell Chase 20.4f Good 3/4; 10 Jul Worcester Chase 20f Good PU/6
    DATA for: Official rating 100, 7 lb above field average; Trainer 24% wins (11/46), last 14 days
    DATA against: Carries 7 lb more than average; Returns from a 146-day break; Pulled up in 2 of its last 4 jumps runs
- Henrysbrotherjack (hrs_39239851) | 7yo G | 168lb | OR 100 | draw 0 | jockey Jack Tudor | trainer Olly Murphy (14d 11/46) | headgear - | last run 22 days | form 11/9-4 | MARKET 3.0% | 09:00 median 29.00 | Matchbook -
    comment: Henrysbrotherjack arrives fit enough after 22 days, having won three and four starts back before a ninth and then a fourth last time, and he has run over today's trip and going.
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Nov Warwick Hurdle 19f Good 4/5
    DATA for: Official rating 100, 7 lb above field average; Trainer 24% wins (11/46), last 14 days
    DATA against: Last-run finishing speed -5.5% vs that field (faded); Carries 7 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Slievehill (hrs_28903826) | 9yo G | 156lb | OR 88 | draw 0 | jockey Tom Bellamy | trainer D. J. Jeffreys (14d 0/4) | headgear - | last run 30 days | form 50P-30 | MARKET 1.5% | 09:00 median 51.00 | Matchbook -
    comment: Slievehill is winless in his last five and was unplaced last time out, with a pulled up three starts back underlining the inconsistency, so he is hard to fancy.
    DATA: model 6.5% | style Leader (led 54% of runs) | runs in data 3 | last 3: 22 Jan Wetherby Hurdle 24.1f Soft PU/7; 8 Oct Market Rasen Hurdle 20.6f Good 3/5; 3 Nov Sedgefield Hurdle 20f Good 10/11
    DATA against: Last-run finishing speed -8.5% vs that field (faded); Pulled up in 1 of its last 3 jumps runs; First run over fences in our data

## 3:16 Market Rasen | race_id rac_32306397266 | Experience Irish Racing With ITM Open Maiden National Hunt Flat Race (Category 3 Elimination) (GBB Race)
NH Flat | Class 4 | 2m0f125y | going Good To Soft | Turf | 6 runners | rating band - | age 3-5yo
DATA pace: Unclear - Running styles known for only 2 of 6 runners.
- Lou Prince (hrs_17394532064) | 4yo G | 158lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/46) | headgear - | last run 34 days | form 1-3 | MARKET 48.1% | 09:00 median 1.80 | Matchbook -
    DATA: model 36.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Oct Uttoxeter NH Flat 16f Good 3/8 fig 112
    DATA for: Best recent form figure 112, 8 lb above field average; Trainer 24% wins (11/46), last 14 days; Last-run finishing speed +9.0% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- L'Alpagueur (hrs_17395420700) | 4yo G | 158lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 2/22) | headgear - | last run 61 days | form 1 | MARKET 20.9% | 09:00 median 4.33 | Matchbook -
    DATA: model 15.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Cask of Pimlico (hrs_17394295303) | 4yo G | 158lb | OR - | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 7/20) | headgear t | wind surgery | last run 40 days | form 6 | MARKET 15.9% | 09:00 median 5.50 | Matchbook -
    DATA: model 9.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 24 Oct Cheltenham NH Flat 16.5f Good To Soft 6/10 fig 99
    DATA for: Trainer 35% wins (7/20), last 14 days
    DATA against: Best recent form figure 99, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Diamond Reef (hrs_17390824199) | 3yo G | 143lb | OR - | draw 0 | jockey Nico de Boinville | trainer David Menuisier (14d 0/7) | headgear - | last run - days | form - | MARKET 9.2% | 09:00 median 10.00 | Matchbook -
    DATA: model 12.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Midnight Jury (hrs_17394123208) | 4yo G | 158lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 5/38) | headgear - | last run 42 days | form 4 | MARKET 3.9% | 09:00 median 21.00 | Matchbook -
    DATA: model 12.9% | style Unknown | runs in data 1 | last 3: 22 Oct Carlisle NH Flat 17f Good 4/5 fig 100
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Alfiecalum Carlads (hrs_17396407378) | 3yo G | 143lb | OR - | draw 0 | jockey Megan Bevan(7) | trainer Kathy Turner (14d 0/4) | headgear - | last run - days | form - | MARKET 2.0% | 09:00 median 51.00 | Matchbook -
    DATA: model 12.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
