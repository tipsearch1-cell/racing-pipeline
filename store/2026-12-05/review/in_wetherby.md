# Card review packet: Wetherby, 2026-12-05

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
{"meeting": "wetherby", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:18 Wetherby | race_id rac_32306670383 | racingtv.com Novices' Hurdle Race (Go North Night Nurse Series Qualifier) (GBB Race)
Hurdle | Class 4 | 2m0f0y | going Good | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Northern Olympian, Pfingstberg). A fair, even gallop is most likely.
- Northern Olympian (hrs_412712006) | 5yo G | 161lb | OR - | draw 0 | jockey Harry Atkins(5) | trainer Dan Skelton (14d 28/92) | headgear - | last run 23 days | form 31 | MARKET 63.4% | 09:00 median 1.40 | Matchbook 1.46
    DATA: model 21.7% | style Leader (led 57% of runs) | runs in data 2 | last 3: 7 Oct Worcester Hurdle 16f Good 3/12; 12 Nov Market Rasen Hurdle 16.5f Good To Soft 1/10 fig 112
    DATA for: Best recent form figure 112, 14 lb above field average; Trainer 30% wins (28/92), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Jessmarvel (hrs_58534777) | 4yo G | 161lb | OR - | draw 0 | jockey Gregor Walkingshaw(7) | trainer Lucinda Russell & Michael Scudamore (14d 2/22) | headgear - | last run 42 days | form 53-1 | MARKET 15.4% | 09:00 median 4.50 | Matchbook 7.60
    DATA: model 29.8% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 17 Feb Market Rasen NH Flat 16.6f Soft 3/5; 24 Oct Kelso Hurdle 16f Good 1/6 fig 102
    DATA for: Best recent form figure 102, 4 lb above field average; Last-run finishing speed +3.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Static Charm (hrs_58900352) | 5yo G | 154lb | OR - | draw 0 | jockey Joshua Thompson(5) | trainer Micky Hammond & Becky Smith (14d 1/16) | headgear - | last run 21 days | form 3430-2 | MARKET 14.8% | 09:00 median 5.50 | Matchbook 6.80
    DATA: model 10.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 17 Mar Wetherby NH Flat 16f Good To Soft 3/9; 18 Apr Bangor-on-Dee Hurdle 16.7f Good 12/13; 14 Nov Wetherby Hurdle 16f Good 2/4 fig 100
    DATA for: Last-run finishing speed +6.4% vs that field (finished strongly); Good recent finishing positions
- Chillingham (hrs_29496495) | 7yo G | 154lb | OR - | draw 0 | jockey Alice Stevens(3) | trainer Micky Hammond & Becky Smith (14d 1/16) | headgear - | last run 133 days | form 65- | MARKET 2.4% | 09:00 median 26.00 | Matchbook 65.00
    DATA: model 7.3% | style Held up (led 8% of runs) | runs in data 4 | last 3: 15 May York Flat 10.3f Good 15/15; 13 Jun York Flat 11.9f Good 9/9; 25 Jul York Flat 11.9f Good To Firm 9/10
    DATA against: Last-run finishing speed -6.7% vs that field (faded); Poor recent finishing positions; Returns from a 133-day break
- Silver Salver (hrs_63618261) | 4yo G | 154lb | OR - | draw 0 | jockey Danny McMenamin | trainer Joel Parkinson & Sue Smith (14d 2/16) | headgear - | last run 23 days | form 2-845 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 7.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 15 May Aintree NH Flat 16.9f Good 8/14; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 4/11 fig 93; 12 Nov Market Rasen Hurdle 16.5f Good To Soft 5/10
    DATA against: Best recent form figure 93, 5 lb below field average
- Lipati (hrs_17394663482) | 4yo G | 154lb | OR - | draw 0 | jockey Sean Quinlan | trainer Tim Easterby (14d 2/13) | headgear - | last run 15 days | form 3-44 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 150.00
    DATA: model 12.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 6 Nov Hexham Hurdle 20f Good 4/9; 20 Nov Catterick Hurdle 19.5f Good 4/6 fig 94
    DATA against: Best recent form figure 94, 4 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Pfingstberg (hrs_33303921) | 6yo G | 154lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 0/18) | headgear t | last run 7 days | form 6 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 300.00
    DATA: model 8.4% | style Leader (led 57% of runs) | runs in data 3 | last 3: 30 Aug Beverley Flat 16.1f Heavy 5/7; 5 Oct Pontefract Flat 18f Good 6/6; 28 Nov Doncaster Hurdle 16.5f Good 6/6 fig 87
    DATA against: Best recent form figure 87, 11 lb below field average; Trainer 0 wins from 18 runs, last 14 days; Last-run finishing speed -2.6% vs that field (faded)
- Lou des Bordes (hrs_60090198) | 5yo G | 154lb | OR - | draw 0 | jockey Tom Midgley(3) | trainer Nick Kent (14d 0/8) | headgear - | last run 28 days | form 007-8 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 370.00
    DATA: model 2.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Mar Huntingdon NH Flat 15.8f Good To Soft 10/12; 1 Apr Southwell Hurdle 15.8f Good 7/7; 7 Nov Uttoxeter Hurdle 16f Good 8/13
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions

## 12:50 Wetherby | race_id rac_32306672320 | Happy 18th Birthday Alex Cliffe Handicap Steeple Chase
Chase | Class 5 | 2m3f85y | going Good | Turf | 7 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Pescatorius is the only habitual front-runner and may be allowed an easy lead.
- Athair Mor (hrs_34194293) | 7yo G | 168lb | OR 93 | draw 0 | jockey Sean Quinlan | trainer Ewan Whillans (14d 1/11) | headgear tp (1st time) | wind surgery | last run 56 days | form 2222-3 | MARKET 24.9% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    comment: Athair Mor arrives consistent, with a third last time out and four seconds before that, and he has run over today's trip and going before.
    DATA: model 22.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 9 Feb Catterick Chase 19.2f Soft 2/7; 10 Oct Hexham Chase 15.6f Good 3/7
    DATA for: Official rating 93, 11 lb above field average; Good recent finishing positions; First-time headgear
    DATA against: Carries 10 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Empty Nest (hrs_34470730) | 8yo G | 166lb | OR 91 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 0/18) | headgear t | last run 30 days | form 653-23 | MARKET 24.0% | 09:00 median 3.75 | Matchbook 3.95
    comment: Empty Nest arrives in sound form, third last time out and a second two starts back, and he has run over today's trip and on this going before.
    DATA: model 19.6% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 11 Apr Newcastle Chase 20.1f Good 3/5; 27 Oct Newcastle Chase 20f Good 2/6 fig 93; 5 Nov Newcastle Chase 20f Good 3/9 fig 91
    DATA for: Best recent form figure 93, 9 lb above field average; Official rating 91, 9 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 18 runs, last 14 days; Carries 8 lb more than average
- Cave Hill (hrs_34221117) | 7yo G | 149lb | OR 74 | draw 0 | jockey Callum Bewley | trainer Ian Duncan (14d 0/0) | headgear tp | last run 35 days | form 939-42 | MARKET 16.4% | 09:00 median 5.00 | Matchbook 6.20
    comment: Cave Hill was second last time out, but he is winless in his last five and twice finished ninth in that spell, so consistency is the issue.
    DATA: model 13.8% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 31 Mar Newcastle Chase 20.1f Good To Soft 9/10; 2 May Hexham Chase 20.1f Good 4/13; 31 Oct Ayr Chase 24f Good To Soft 2/11 fig 72
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 72, 12 lb below field average; Official rating 74, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Misteroddsocks (hrs_40625242) | 6yo G | 154lb | OR 79 | draw 0 | jockey Danny McMenamin | trainer Ben Case (14d 1/7) | headgear tp | wind surgery | last run 185 days | form 631-34 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 6.20
    comment: Misteroddsocks arrives in solid form, a fourth last time out, a third two starts back and a winner three starts back, and he has run over today's trip and going before. The main risk is a 185-day absence, with 154 lb to carry off a mark of 79.
    DATA: model 15.2% | style Held up (led 4% of runs) | runs in data 4 | last 3: 8 Apr Fontwell Chase 19.5f Good To Soft 1/7; 14 May Fontwell Chase 19.5f Good 3/7; 3 Jun Warwick Chase 24f Good 4/6
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -5.7% vs that field (faded); Returns from a 185-day break
- Pescatorius (hrs_34991033) | 7yo G | 165lb | OR 90 | draw 0 | jockey Brian Hughes | trainer Rob Summers (14d 0/1) | headgear tp | last run 37 days | form 5-3212 | MARKET 13.3% | 09:00 median 6.50 | Matchbook 7.40
    comment: Pescatorius arrives in cracking form, second last time out and a winner two starts back, and he has run over today's trip and going before. The main risk is a 37-day break, while 165 lb is a stiff burden off a mark of 90.
    DATA: model 19.9% | style Leader (led 43% of runs) | runs in data 7 | last 3: 25 Aug Stratford Chase 20.9f Good To Firm 2/8; 5 Oct Stratford Chase 19.4f Good To Firm 1/4; 29 Oct Stratford Chase 22.5f Good To Soft 2/6 fig 86
    DATA for: Official rating 90, 8 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Carries 7 lb more than average
- Military Saint (hrs_52055521) | 6yo G | 160lb | OR 85 | draw 0 | jockey Charlie Todd | trainer David Dennis (14d 0/3) | headgear - | last run 14 days | form P1-P67 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 29.00
    comment: Lightly raced and unexposed, Military Saint won four starts back but has since been seventh last time out and sixth two starts before that, so he's yet to build on that success. Back after 14 days, he could have more to offer carrying 160 lb.
    DATA: model 4.2% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 5 Jul Market Rasen Hurdle 20.6f Good PU/7; 22 Jul Worcester Hurdle 16f Good 6/9; 21 Nov Huntingdon Hurdle 16f Good 7/13
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs; First run over fences in our data
- Chateau du Lys (hrs_42041636) | 7yo G | 142lb | OR 63 | draw 0 | jockey Joshua Thompson(5) | trainer Tom Gretton (14d 0/6) | headgear tp | last run 169 days | form P2-53P | MARKET 1.9% | 09:00 median 41.00 | Matchbook 60.00
    comment: Chateau du Lys was pulled up last time out and returns after 169 days off, which makes him hard to fancy, though a third two starts back and a second four starts back show some ability.
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 4 | last 3: 19 May Huntingdon Chase 19.9f Good To Firm 5/5; 31 May Fakenham Chase 16.3f Good 3/4; 19 Jun Market Rasen Chase 19.2f Good PU/6
    DATA for: Carries 16 lb less than average
    DATA against: Official rating 63, 19 lb below field average; Returns from a 169-day break; Pulled up in 1 of its last 4 jumps runs

## 1:25 Wetherby | race_id rac_32306674257 | Join Racing TV This Christmas Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 3m0f45y | going Good | Turf | 5 runners | rating band 0-130 | age 4yo+
DATA pace: Lone leader - If Not For Dylan is the only habitual front-runner and may be allowed an easy lead.
- Uncle Bert (hrs_30058140) | 9yo G | 170lb | OR 132 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Nigel & Willy Twiston-Davies (14d 3/25) | headgear - | last run 42 days | form 1F77-6 | MARKET 32.2% | 09:00 median 2.88 | Matchbook 2.94
    comment: Sixth last time out and carrying 170 lb after 42 days off are reservations, but the profile still stands out.
    DATA: model 25.4% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 24 Jan Cheltenham Chase 20.6f Soft 7/11; 11 Apr Aintree Chase 25f Good To Soft 7/13; 24 Oct Cheltenham Chase 25f Good To Soft 6/9
    DATA for: Official rating 132, 10 lb above field average
    DATA against: Poor recent finishing positions; Carries 10 lb more than average; Race comments mention jumping mistakes in 3 of its last 3 runs
- Samuel Spade (hrs_26509700) | 7yo G | 161lb | OR 123 | draw 0 | jockey Beau Morgan(5) | trainer Ben Pauling (14d 5/35) | headgear - | last run 34 days | form 4152U2 | MARKET 25.5% | 09:00 median 3.25 | Matchbook 4.10
    DATA: model 23.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 15 Jul Uttoxeter Chase 24f Good 2/4; 20 Aug Stratford Chase 22.6f Good To Firm UR/3; 1 Nov Huntingdon Chase 23.5f Good 2/4 fig 121
    DATA for: Best recent form figure 121, 4 lb above field average
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Major Fortune (hrs_29156792) | 8yo G | 162lb | OR 124 | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 28/92) | headgear b (1st time) | last run 26 days | form 221-33 | MARKET 18.3% | 09:00 median 5.00 | Matchbook 5.30
    comment: Major Fortune has finished in the first three in all five recent runs, with a third last time out, a third two starts back and a win three starts back, and he has run over today's trip and going. The main risk is his 162 lb, a hefty burden to carry.
    DATA: model 28.7% | style Held up (led 3% of runs) | runs in data 6 | last 3: 4 Apr Haydock Chase 25.6f Good 1/11; 15 Oct Perth Chase 24f Soft 3/6 fig 121; 9 Nov Stratford Chase 22.5f Good To Soft 3/8 fig 120
    DATA for: Best recent form figure 121, 4 lb above field average; Trainer 30% wins (28/92), last 14 days; Has won at this trip or further; Good recent finishing positions; First-time headgear
- If Not For Dylan (hrs_21512232) | 11yo G | 151lb | OR 113 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/22) | headgear t | last run 24 days | form 173-55 | MARKET 14.7% | 09:00 median 6.00 | Matchbook 6.80
    comment: He has run over today's trip and going, and a third three starts back shows he can get involved.
    DATA: model 12.1% | style Leader (led 79% of runs) | runs in data 6 | last 3: 23 Apr Perth Chase 23.8f Good 3/7; 25 May Cartmel Chase 29.4f Good 5/5; 11 Nov Ayr Chase 24f Good 5/6 fig 110
    DATA for: Has won at this trip or further; Carries 9 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 110, 7 lb below field average; Official rating 113, 9 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Dubai Days (hrs_18055163) | 12yo G | 158lb | OR 120 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 1/10) | headgear ht | last run 26 days | form 165-53 | MARKET 9.3% | 09:00 median 10.00 | Matchbook 10.00
    comment: The risk is a hefty 158 lb, plus fifth-place finishes in his last two runs before that.
    DATA: model 10.2% | style Held up (led 4% of runs) | runs in data 5 | last 3: 17 Apr Ayr Chase 20.5f Soft 5/9; 15 Oct Perth Chase 24f Soft 5/6 fig 115; 9 Nov Carlisle Chase 20f Good 3/3 fig 116
    DATA against: Aged 12, older than most of this field

## 2:00 Wetherby | race_id rac_32306676194 | Boyle Sports Christmas Meeting Up Next Handicap Hurdle Race (Go North Sea Pigeon Series Qualifier)
Hurdle | Class 4 | 2m0f0y | going Good | Turf | 5 runners | rating band 0-110 | age 3yo+
DATA pace: Even - Two likely leaders (Max of Stars, Teofimo). A fair, even gallop is most likely.
- Teofimo (hrs_412693071) | 5yo G | 162lb | OR 107 | draw 0 | jockey Ryan Mania | trainer Adam Nicol (14d 1/5) | headgear t | last run 23 days | form 76-321 | MARKET 35.5% | 09:00 median 2.50 | Matchbook 2.82
    comment: Teofimo arrives in cracking nick, having won last time out, with a second and a third before that, and he has run over today's trip and going.
    DATA: model 25.2% | style Leader (led 38% of runs) | runs in data 4 | last 3: 31 Jul Musselburgh Flat 16f Good 6/6; 5 Nov Newcastle Hurdle 20.5f Good 2/8 fig 102; 12 Nov Market Rasen Hurdle 20.5f Good To Soft 1/6 fig 102
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Good recent finishing positions
- Ginger Mail (hrs_27237287) | 10yo G | 159lb | OR 104 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 1/10) | headgear p | wind surgery | last run 35 days | form P30P-5 | MARKET 21.8% | 09:00 median 4.33 | Matchbook 4.40
    comment: Ginger Mail is yet to win in his last five starts, but he was fifth last time out and has a third four starts back, and he has run over today's trip and on this going before.
    DATA: model 20.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 20 Mar Musselburgh Hurdle 17.4f Good To Soft 11/14; 17 Apr Ayr Hurdle 16f Soft PU/15; 31 Oct Ayr Hurdle 16f Good To Soft 5/9 fig 103
    DATA against: Pulled up in 2 of its last 5 jumps runs; Aged 10, older than most of this field
- Max of Stars (hrs_34124223) | 6yo M | 164lb | OR 109 | draw 0 | jockey Brian Hughes | trainer Ollie Pears (14d 0/3) | headgear - | last run 39 days | form 442P45 | MARKET 20.9% | 09:00 median 4.33 | Matchbook 4.70
    comment: Max of Stars has been consistent, with a fifth last time out and a fourth two starts back, and she has run over today's trip and going before.
    DATA: model 20.1% | style Leader (led 38% of runs) | runs in data 10 | last 3: 1 Oct Southwell Hurdle 15.8f Good PU/8; 18 Oct Sedgefield Hurdle 17f Good 4/9 fig 110; 27 Oct Newcastle Hurdle 17f Good 5/6 fig 98
    DATA for: Best recent form figure 110, 5 lb above field average
    DATA against: Last-run finishing speed -2.5% vs that field (faded); Pulled up in 1 of its last 5 jumps runs
- Eternity Rose (hrs_50401694) | 5yo G | 156lb | OR 101 | draw 0 | jockey Harry Reed | trainer David Brace (14d 0/1) | headgear - | last run 11 days | form 053-36 | MARKET 15.5% | 09:00 median 6.00 | Matchbook 6.20
    comment: Fit after just 11 days off, Eternity Rose has run over today's trip and going, and a third two starts back, plus another third three starts back, show he's capable here, though 156 lb is a hefty burden and the main risk.
    DATA: model 22.1% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 12 Apr Wincanton Hurdle 15.2f Good 3/7; 11 May Southwell Hurdle 20.4f Good 4/10; 24 Nov Southwell Hurdle 20.5f Good 6/15
    DATA against: Race comments mention jumping mistakes in 4 of its last 5 runs
- Turn And Finish (hrs_44232769) | 5yo G | 160lb | OR 105 | draw 0 | jockey Charlie Todd | trainer Steph Hollinshead (14d 0/4) | headgear - | last run 25 days | form 26-8PV | MARKET 6.4% | 09:00 median 15.00 | Matchbook 15.50
    comment: Fit enough after 25 days off, Turn And Finish has run over today's trip and on this going, and he showed his best with a second five starts back.
    DATA: model 12.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 20 Mar Wolverhampton Flat 12.2f Standard 8/10; 4 May Warwick Hurdle 16f Good 8/8; 24 May Uttoxeter Hurdle 15.8f Good PU/7
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 2 jumps runs

## 2:35 Wetherby | race_id rac_32306678131 | Book Boyle Sports Christmas Meeting Online Handicap Steeple Chase (Go North Red Rum Series Qualifier) (GBB Race)
Chase | Class 4 | 3m0f45y | going Good | Turf | 5 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Jeteye is the only habitual front-runner and may be allowed an easy lead.
- Jeteye (hrs_32780258) | 9yo G | 166lb | OR 108 | draw 0 | jockey Rebecca Hitchen(7) | trainer Sam England (14d 4/21) | headgear tb | last run 10 days | form 151111 | MARKET 28.3% | 09:00 median 3.25 | Matchbook 3.35 | CHECK (skip line 3.09)
    comment: Four wins in a row and five in his last six starts is hard to ignore, and he's fit after ten days off, having run over today's trip and going before.
    DATA: model 23.6% | style Leader (led 23% of runs) | runs in data 13 | last 3: 13 Nov Sedgefield Hurdle 27f Good 1/5 fig 100; 20 Nov Catterick Hurdle 25.5f Good 1/8 fig 101; 25 Nov Wetherby Chase 24f Good 1/10 fig 104
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Jehol de Thaix (hrs_42452186) | 7yo G | 166lb | OR 108 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/10) | headgear - | last run 229 days | form /6216- | MARKET 21.8% | 09:00 median 4.00 | Matchbook 4.50
    comment: The main risk is a 229-day absence, with a sixth last time out and 166 lb to carry.
    DATA: model 27.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 5 Mar Haydock Hurdle 21.2f Good To Soft 2/9; 31 Mar Newcastle Hurdle 22f Good To Soft 1/8; 20 Apr Kelso Hurdle 22.7f Good 6/11
    DATA for: Trainer 20% wins (2/10), last 14 days; Good recent finishing positions
    DATA against: Returns from a 229-day break; Race comments mention jumping mistakes in 3 of its last 3 runs; First run over fences in our data
- Slaney Opera (hrs_29816514) | 8yo G | 164lb | OR 106 | draw 0 | jockey James Murray(7) | trainer John Wainwright (14d 1/4) | headgear t | last run 10 days | form 231213 | MARKET 20.6% | 09:00 median 4.33 | Matchbook 4.80
    comment: Slaney Opera has been in the frame in all six recent runs, with a third last time out, a win two starts back and another four starts back, and he is fresh from a run just 10 days ago.
    DATA: model 16.2% | style Held up (led 3% of runs) | runs in data 14 | last 3: 31 Oct Wetherby Chase 24f Good 2/4 fig 99; 14 Nov Wetherby Chase 24f Good 1/4 fig 99; 25 Nov Wetherby Chase 24f Good 3/10 fig 104
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Moon Phases (hrs_37790172) | 7yo G | 168lb | OR 110 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/22) | headgear t (1st time) | last run 35 days | form 213P-4 | MARKET 15.3% | 09:00 median 6.00 | Matchbook 6.20
    comment: Moon Phases arrives fit enough after 35 days off, having finished a fourth last time out, and he's a winner four starts back, with a third three starts back too.
    DATA: model 20.6% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 13 Feb Kelso Chase 21.6f Heavy 3/6; 21 Mar Kelso Chase 21.6f Good To Soft PU/10; 31 Oct Ayr Chase 20.5f Good To Soft 4/10 fig 111
    DATA for: Best recent form figure 111, 5 lb above field average; First-time headgear
    DATA against: Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- The Big Breac (hrs_33479103) | 9yo G | 156lb | OR 98 | draw 0 | jockey Jack Power(5) | trainer Joel Parkinson & Sue Smith (14d 2/16) | headgear p (1st time) | wind surgery | last run 39 days | form 1345-0 | MARKET 14.0% | 09:00 median 6.00 | Matchbook 7.20
    comment: The Big Breac has regressed since winning five starts back, going third, fourth, fifth and then unplaced last time, and he is hard to fancy carrying 156 lb off a 39-day break.
    DATA: model 11.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 27 Jan Newcastle Chase 23.4f Soft 5/7; 27 Oct Bangor-on-Dee Chase 24f Good To Soft 12/13
    DATA for: Carries 8 lb less than average; First-time headgear
    DATA against: Official rating 98, 8 lb below field average; Last-run finishing speed -13.4% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs

## 3:10 Wetherby | race_id rac_32306680068 | Watch Racing TV In Stunning HD "Junior" National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m0f0y | going Good | Turf | 15 runners | rating band - | age 3yo
DATA pace: Unclear - Running styles known for only 2 of 15 runners.
- Waltzing Along (hrs_17396516893) | 3yo G | 156lb | OR - | draw 0 | jockey Brian Hughes | trainer Nigel & Willy Twiston-Davies (14d 3/25) | headgear - | last run - days | form - | MARKET 12.7% | 09:00 median 6.00 | Matchbook 7.00 | CHECK (skip line 5.70)
    comment: Unexposed debutant with no recorded form to go on, so he is open to any amount of improvement. He carries 156 lb, and the lack of a previous run means this is all about what he shows first time out.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Smokeandmirrors (hrs_17396514807) | 3yo G | 156lb | OR - | draw 0 | jockey Tom Broughton(3) | trainer Fergal O'Brien (14d 2/32) | headgear - | last run - days | form - | MARKET 12.2% | 09:00 median 5.00 | Matchbook 9.40
    comment: Smokeandmirrors is an unraced debutant, so there's no form to lean on, and he is wholly unexposed with scope to improve. He shoulders 156 lb on his first outing, which is a notable burden for a newcomer.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Hubris (hrs_17393893748) | 3yo G | 156lb | OR - | draw 0 | jockey Joe Williamson | trainer Sara Ender (14d 0/0) | headgear - | last run 30 days | form 33 | MARKET 12.1% | 09:00 median 6.50 | Matchbook 7.20
    DATA: model 6.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 17 Oct Market Rasen NH Flat 16.5f Good 3/6 fig 121; 5 Nov Newcastle NH Flat 17f Good 3/9 fig 100
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Flosdabos (hrs_17393892705) | 3yo G | 156lb | OR - | draw 0 | jockey Harry Atkins(5) | trainer Dr Richard Newland (14d 1/16) | headgear - | last run - days | form - | MARKET 10.5% | 09:00 median 8.00 | Matchbook 8.20
    comment: Flosdabos is an unexposed debutant with no recorded form to go on, so he's open to improvement from the outset. He carries 156 lb on his first appearance, and with nothing to judge him on, any step forward would be a bonus.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sorry Not Sorry (hrs_17396515850) | 3yo G | 156lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Michael & David Easterby (14d 3/12) | headgear - | last run - days | form - | MARKET 8.5% | 09:00 median 10.00 | Matchbook 10.00
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (3/12), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Hayati (hrs_61649231) | 3yo G | 156lb | OR - | draw 0 | jockey William Shanahan(5) | trainer Oliver Greenall & Josh Guerriero (14d 4/31) | headgear - | last run - days | form - | MARKET 6.1% | 09:00 median 13.00 | Matchbook 15.00
    comment: Hayati is an unraced gelding with no form to go on, so he is wholly unexposed and open to improvement.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- That Guy (hrs_17395012887) | 3yo G | 156lb | OR - | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 28/92) | headgear - | last run 30 days | form 6 | MARKET 6.0% | 09:00 median 11.00 | Matchbook 17.00
    comment: The one risk is a sixth last time out, which leaves him yet to win in his recent form, and he carries 156 lb.
    DATA: model 8.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newcastle NH Flat 17f Good 6/9 fig 96
    DATA for: Trainer 30% wins (28/92), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Unwrappit (hrs_17395803481) | 3yo G | 156lb | OR - | draw 0 | jockey Kevin Brogan | trainer Warren Greatrex (14d 3/25) | headgear - | wind surgery | last run - days | form - | MARKET 5.3% | 09:00 median 11.00 | Matchbook 22.00
    comment: Unwrappit is an unexposed type with no recorded form to go on, so this debut is a step into the unknown. He carries 156 lb, and with nothing yet shown there should be plenty of room for improvement.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Blackthorn (hrs_17396105951) | 3yo G | 156lb | OR - | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Oliver Greenall & Josh Guerriero (14d 4/31) | headgear - | last run - days | form - | MARKET 5.3% | 09:00 median 15.00 | Matchbook 17.50
    comment: Unraced and unexposed, Blackthorn makes his debut with no form to go on, so he's open to any amount of improvement.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Nord Langy (hrs_17396511678) | 3yo G | 156lb | OR - | draw 0 | jockey Danny McMenamin | trainer Tom Weston (14d 0/0) | headgear - | last run - days | form - | MARKET 5.3% | 09:00 median 17.00 | Matchbook 17.00
    comment: Nord Langy is unexposed with no recorded runs to lean on, so he arrives an unknown quantity with scope for improvement.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Hada Balinty (hrs_17396510635) | 3yo F | 149lb | OR - | draw 0 | jockey Patrick Wadge | trainer Sandy Thomson (14d 0/1) | headgear - | last run - days | form - | MARKET 4.7% | 09:00 median 17.00 | Matchbook 19.00
    comment: Hada Balinty is an unexposed filly with no recorded form, so she is open to plenty of improvement. She carries 149 lb on what looks a debut, and there is nothing yet to judge her on.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Vendor (hrs_17395804524) | 3yo G | 156lb | OR - | draw 0 | jockey Sean Quinlan | trainer Ian Williams (14d 1/37) | headgear - | last run - days | form - | MARKET 4.2% | 09:00 median 19.00 | Matchbook 22.00
    comment: Vendor is unexposed on debut with no form to assess, so any improvement is a matter of potential rather than proof, and he carries 156 lb. His yard is struggling at present, with just one success from 37 in the last fortnight.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Notforatenner (hrs_17396512721) | 3yo G | 156lb | OR - | draw 0 | jockey Harry Reed | trainer David Brace (14d 0/1) | headgear - | last run - days | form - | MARKET 2.7% | 09:00 median 34.00 | Matchbook 32.00
    comment: Notforatenner is an unexposed debutant with no recorded form to go on, so he is open to any amount of improvement. He carries 156 lb, a sizeable burden for a gelding yet to show his hand.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Destiny's Dream (hrs_17396508549) | 3yo G | 156lb | OR - | draw 0 | jockey Tom Midgley(3) | trainer Paul Midgley (14d 0/2) | headgear - | wind surgery | last run - days | form - | MARKET 2.2% | 09:00 median 29.00 | Matchbook 60.00
    comment: Unraced and making his debut, Destiny's Dream is a blank canvas with no form to assess, so he is unexposed and open to improvement. He carries 156 lb, and today's run should reveal plenty about his profile.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Proven Valour (hrs_17396513764) | 3yo G | 156lb | OR - | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 0/5) | headgear - | wind surgery | last run - days | form - | MARKET 2.2% | 09:00 median 41.00 | Matchbook 46.00
    comment: Proven Valour is unexposed on his debut, with no form to judge him on, so he is open to any amount of improvement. He carries 156 lb, and what he shows first time out will be the guide.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
