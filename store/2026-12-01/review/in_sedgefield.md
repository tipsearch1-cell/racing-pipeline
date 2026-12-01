# Card review packet: Sedgefield, 2026-12-01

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
{"meeting": "sedgefield", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:30 Sedgefield | race_id rac_32306112527 | Roxyfet Sports Lounge For Private Hire Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m3f188y | going Good | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Lone leader - Elated is the only habitual front-runner and may be allowed an easy lead.
- Carthusian (hrs_52526187) | 4yo G | 158lb | OR - | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 4/17) | headgear h | last run 18 days | form 2 | MARKET 63.4% | 09:00 median 1.44 | Matchbook 1.49
    DATA: model 51.4% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 27 Sep Ffos Las Flat 16f Soft 1/5; 11 Oct Goodwood Flat 16f Good To Soft 6/12; 13 Nov Sedgefield Hurdle 17f Good 2/7 fig 120
    DATA for: Trainer 24% wins (4/17), last 14 days; Good recent finishing positions
- Elated (hrs_58843974) | 5yo M | 151lb | OR 98 | draw 0 | jockey Charlie Price | trainer Robbie Llewellyn (14d 0/4) | headgear t (1st time) | last run 19 days | form 32F222 | MARKET 17.7% | 09:00 median 5.00 | Matchbook 5.50
    DATA: model 21.4% | style Leader (led 29% of runs) | runs in data 9 | last 3: 4 Sep Worcester Hurdle 16f Good 2/9; 26 Sep Market Rasen Hurdle 16.6f Good 2/9; 12 Nov Hereford Hurdle 25.5f Good To Firm 2/5 fig 91
    DATA for: Good recent finishing positions; First-time headgear; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -2.2% vs that field (faded); Fell or unseated in 1 of its last 5 jumps runs
- Doagh (hrs_17395447818) | 5yo G | 158lb | OR - | draw 0 | jockey Brian Hughes | trainer Mickey Bowen (14d 1/15) | headgear - | last run 59 days | form 1 | MARKET 14.6% | 09:00 median 5.50 | Matchbook 7.40
    DATA: model 12.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Yashin (hrs_26408648) | 7yo G | 158lb | OR - | draw 0 | jockey Conor Rabbitt(3) | trainer Jessica Bedi (14d 0/10) | headgear t | last run 17 days | form 3 | MARKET 3.6% | 09:00 median 17.00 | Matchbook 44.00
    DATA: model 8.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 16 Jun Ascot Flat 14.2f Good To Firm 14/16; 27 Jul Galway Flat 16.8f Good 20/20; 14 Nov Wetherby Hurdle 16f Good 3/4
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -6.4% vs that field (faded)
- Mhordart (hrs_59491810) | 5yo G | 158lb | OR - | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 0/3) | headgear - | last run 26 days | form 678-77 | MARKET 0.8% | 09:00 median 126.00 | Matchbook 150.00
    DATA: model 5.8% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 14 Mar Newcastle NH Flat 16.9f Good To Soft 8/12; 10 Oct Hexham Hurdle 16.2f Good 7/9; 5 Nov Newcastle Hurdle 20.5f Good 7/8
    DATA against: Poor recent finishing positions

## 1:00 Sedgefield | race_id rac_32306114464 | Mowden Park RFC Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m0f178y | going Good | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Midday Rendezvous (hrs_62549242) | 6yo G | 158lb | OR - | draw 0 | jockey I. J. Power | trainer Jennie Candlish (14d 4/17) | headgear - | last run 225 days | form 11- | MARKET 46.0% | 09:00 median 1.91 | Matchbook 2.10
    DATA: model 26.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 14 Mar Newcastle NH Flat 16.9f Good To Soft 1/12; 20 Apr Kelso NH Flat 16.2f Good 1/6
    DATA for: Trainer 24% wins (4/17), last 14 days; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 225-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Brosna Town (hrs_37110850) | 5yo G | 158lb | OR 104 | draw 0 | jockey Brian Hughes | trainer Jessica Bedi (14d 0/10) | headgear tp | last run 29 days | form -25525 | MARKET 42.6% | 09:00 median 2.10 | Matchbook 2.24
    DATA: model 27.5% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 4 Oct Kelso Hurdle 16.2f Good To Firm 2/3; 18 Oct Sedgefield Hurdle 17f Good 5/9 fig 102; 2 Nov Chelmsford (AW) Flat 13.5f Standard 2/6 fig 71
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Race comments mention jumping mistakes in 3 of its last 5 runs
- Pedro The Poet (hrs_58347534) | 5yo G | 158lb | OR - | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/10) | headgear - | last run 14 days | form 60-7 | MARKET 7.2% | 09:00 median 10.00 | Matchbook 16.00
    DATA: model 22.2% | style Held up (led 3% of runs) | runs in data 10 | last 3: 23 Sep Redcar Flat 7f Good 2/12; 16 Oct Redcar Flat 10f Good 3/14 fig 70; 17 Nov Carlisle Hurdle 17f Soft 7/9
    DATA for: Trainer 20% wins (2/10), last 14 days; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Wicklow Way (hrs_52205307) | 4yo G | 158lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/16) | headgear - | last run 32 days | form - | MARKET 3.1% | 09:00 median 26.00 | Matchbook 38.00
    DATA: model 20.1% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 31 Jul Newcastle Flat 10.2f Standard To Slow 1/10; 8 Aug Ayr Flat 10f Good 4/12; 30 Oct Newcastle (AW) Flat 10f Standard 4/14 fig 54
    DATA against: First run over hurdles in our data
- Marlena's Prince (hrs_17390766834) | 4yo G | 158lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Micky Hammond & Becky Smith (14d 2/15) | headgear - | last run 62 days | form - | MARKET 1.1% | 09:00 median 81.00 | Matchbook 130.00
    DATA: model 4.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 17 Sep Pontefract Flat 10f Good 10/11; 30 Sep Catterick Flat 15.9f Good 9/9
    DATA against: Last-run finishing speed -11.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data

## 1:30 Sedgefield | race_id rac_32306116401 | Winning Connections Conference Hire Novices' Handicap Steeple Chase (Go North Forgive 'N Forget Series Qualifier)
Chase | Class 5 | 2m5f28y | going Good | Turf | 8 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (Double Indemnity, Kaviar Wood). A fair, even gallop is most likely.
- Alidam (hrs_52741367) | 5yo G | 168lb | OR 96 | draw 0 | jockey William Shanahan(5) | trainer Jennie Candlish (14d 4/17) | headgear ht | last run 18 days | form 039-02 | MARKET 24.8% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    comment: Alidam showed his best form last time out, a second, and returns after just 18 days, so he should be fit; he has run on today's going before and is yet to win in his last five, though a third four starts back shows he can hit the frame.
    DATA: model 7.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 19 Feb Sedgefield Hurdle 19.9f Soft 9/12; 7 Jun Perth Hurdle 16.2f Good 11/12; 13 Nov Sedgefield Chase 19.5f Good 2/5 fig 90
    DATA for: Best recent form figure 90, 7 lb above field average; Official rating 96, 9 lb above field average; Trainer 24% wins (4/17), last 14 days; Last-run finishing speed +2.8% vs that field (finished strongly)
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 9 lb more than average
- Brave Move (hrs_38131359) | 7yo G | 152lb | OR 80 | draw 0 | jockey Brian Hughes | trainer Rebecca Menzies (14d 1/22) | headgear v (1st time) | last run 18 days | form -8PP33 | MARKET 20.9% | 09:00 median 4.00 | Matchbook 4.70
    comment: Brave Move steps up from two thirds on the bounce, a third last time out and another two starts back, and he has run on today's going, but he is winless in recent starts with two pulled-up efforts behind that and a yard just 1/22 lately. Carrying 152 lb off 80, he looks a midfield type.
    DATA: model 12.5% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 22 Oct Carlisle Hurdle 20f Good PU/13; 3 Nov Sedgefield Hurdle 20f Good 3/11 fig 82; 13 Nov Sedgefield Chase 19.5f Good 3/5 fig 75
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Carries 7 lb less than average; First-time headgear
    DATA against: Official rating 80, 7 lb below field average; Pulled up in 2 of its last 5 jumps runs
- Diaduit Buachaill (hrs_58099321) | 5yo G | 168lb | OR 96 | draw 0 | jockey Mr D McGill(5) | trainer Gary McGill (14d 0/2) | headgear - | last run 39 days | form 6084-5 | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.60
    comment: The risk is that he is yet to win in his last five starts and shoulders 168 lb.
    DATA: model 21.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 17 Mar Down Royal Hurdle 20.4f Good To Yielding 8/18; 12 Apr Down Royal Hurdle 24f Good 4/19; 23 Oct Sligo (IRE) Hurdle 20.5f Yielding To Soft 5/12 fig 90
    DATA for: Best recent form figure 90, 7 lb above field average; Official rating 96, 9 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 9 lb more than average; First run over fences in our data
- Knacker Trapper (hrs_33478809) | 8yo G | 159lb | OR 87 | draw 0 | jockey Oscar Palmer(7) | trainer Andrew Crook (14d 0/3) | headgear - | last run 18 days | form 2-9261 | MARKET 12.8% | 09:00 median 7.00 | Matchbook 7.40
    comment: Fresh from a win last time out 18 days ago, Knacker Trapper has run over today's trip and going, though a sixth two starts back and a ninth four starts back show his form can wobble, and 159 lb is a hefty burden.
    DATA: model 17.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 24 May Kelso Hurdle 20.9f Good 2/12; 12 Jun Market Rasen Hurdle 20.6f Good 6/7; 13 Nov Sedgefield Chase 19.5f Good 1/5 fig 81
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Kaviar Wood (hrs_40786081) | 6yo G | 153lb | OR 81 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/26) | headgear - | last run 32 days | form 424F-P | MARKET 9.2% | 09:00 median 9.00 | Matchbook 11.00
    comment: Kaviar Wood is hard to fancy after pulling up last time out and a fall two starts back, leaving him winless in his last five, with a yard managing just 1 from 26 lately.
    DATA: model 7.7% | style Prominent (led 54% of runs) | runs in data 3 | last 3: 25 Jan Sedgefield Hurdle 19.9f Good To Soft 4/6; 11 Feb Hereford Chase 25.2f Heavy F/5; 30 Oct Uttoxeter Chase 20f Good PU/11
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 81, 6 lb below field average; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs
- Double Indemnity (hrs_57470154) | 6yo G | 168lb | OR 96 | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 2/31) | headgear t | wind surgery | last run 50 days | form 62P-45 | MARKET 7.7% | 09:00 median 11.00 | Matchbook 13.00
    comment: The main risk is a 50-day absence after a fifth last time out.
    DATA: model 12.7% | style Leader (led 29% of runs) | runs in data 4 | last 3: 21 Mar Bangor-on-Dee Hurdle 19.6f Good PU/10; 23 May Bangor-on-Dee Hurdle 16.7f Good 4/8; 12 Oct Worcester Chase 16.5f Good To Soft 5/9
    DATA for: Official rating 96, 9 lb above field average
    DATA against: Carries 9 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Ms Cindy Kate (hrs_55148625) | 5yo M | 155lb | OR 83 | draw 0 | jockey Callum Bewley | trainer Nicky Richards (14d 2/10) | headgear - | last run 35 days | form 844-P5 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 20.00
    DATA: model 11.8% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 22 Mar Carlisle Hurdle 17f Good To Soft 4/9; 9 May Hexham Hurdle 16.2f Good To Soft PU/9; 27 Oct Newcastle Hurdle 17f Good 5/10 fig 75
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Best recent form figure 75, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 4 jumps runs; First run over fences in our data
- Bahtiyar (hrs_31835195) | 8yo G | 150lb | OR 78 | draw 0 | jockey Ben Poste | trainer Max Young (14d 0/1) | headgear tp | last run 28 days | form 634523 | MARKET 4.5% | 09:00 median 19.00 | Matchbook 25.00
    comment: Bahtiyar is yet to win in his last six starts, though a third last time out and a second two starts back show he is competitive, and he has run over today's trip and going.
    DATA: model 9.0% | style Held up (led 4% of runs) | runs in data 11 | last 3: 5 Oct Stratford Chase 22.6f Good To Firm 5/9; 17 Oct Stratford Chase 22.5f Good 2/7 fig 78; 3 Nov Warwick Chase 25.5f Good 3/3 fig 74
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 78, 5 lb below field average; Official rating 78, 9 lb below field average

## 2:00 Sedgefield | race_id rac_32306118338 | Sedgefield Racecourse For Outdoor Events Handicap Steeple Chase
Chase | Class 5 | 3m2f59y | going Good | Turf | 6 runners | rating band 0-100 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- C'Mon So (hrs_49577955) | 5yo G | 153lb | OR 85 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/25) | headgear - | last run 25 days | form 643412 | MARKET 28.8% | 09:00 median 3.00 | Matchbook 3.45 | CHECK (skip line 2.85)
    comment: C'Mon So arrives in cracking nick, second last time out and a winner two starts back, and he has run on today's going before after a 25-day break. The one concern is his 153 lb burden, which looks a stiff ask off an official mark of 85.
    DATA: model 32.2% | style Held up (led 3% of runs) | runs in data 10 | last 3: 23 Sep Perth Hurdle 23.9f Good 4/12; 20 Oct Hexham Chase 24f Good 1/8 fig 78; 6 Nov Hexham Chase 24f Good 2/7 fig 83
    DATA for: Best recent form figure 83, 6 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Always Busy (hrs_32030768) | 8yo G | 168lb | OR 100 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 4/17) | headgear t (1st time) | last run 144 days | form 23-F65 | MARKET 27.7% | 09:00 median 3.25 | Matchbook 3.45
    comment: Yet to win in his last five, Always Busy still shows a second and a third in that spell, and he has run over today's distance and going before.
    DATA: model 23.8% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 4 May Fakenham Chase 29.1f Good F/10; 6 Jun Hexham Chase 24.2f Good 6/9; 10 Jul Worcester Chase 23f Good 5/5
    DATA for: Official rating 100, 15 lb above field average; Trainer 24% wins (4/17), last 14 days; First-time headgear
    DATA against: Last-run finishing speed -5.8% vs that field (faded); Carries 14 lb more than average; Returns from a 144-day break; Fell or unseated in 1 of its last 5 jumps runs
- Wings of Arion (hrs_61171838) | 6yo G | 146lb | OR 78 | draw 0 | jockey Brian Hughes | trainer Mickey Bowen (14d 1/15) | headgear - | last run 275 days | form 608- | MARKET 21.9% | 09:00 median 4.00 | Matchbook 4.50
    comment: Lightly raced and yet to win, Wings of Arion returns after 275 days off with an eighth last time out, unplaced two starts back and a sixth three starts back. Carrying 146 lb off an official mark of 78, he remains unexposed and open to improvement.
    DATA: model 2.4% | style Held up (led 4% of runs) | runs in data 3 | last 3: 30 Jan Ffos Las Hurdle 20f Heavy 6/8; 13 Feb Chepstow Hurdle 16.1f Soft 11/14; 1 Mar Ffos Las Hurdle 20f Heavy 8/9
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 78, 7 lb below field average; Last-run finishing speed -8.6% vs that field (faded); Poor recent finishing positions; Returns from a 275-day break; First run over fences in our data; Pace: steady gallop likely, hard to come from off the pace
- Flashy Boy (hrs_27889204) | 9yo G | 158lb | OR 90 | draw 0 | jockey Charlie Price | trainer Robbie Llewellyn (14d 0/4) | headgear tp | last run 45 days | form 312314 | MARKET 11.8% | 09:00 median 7.50 | Matchbook 8.20
    DATA: model 23.2% | style Held up (led 4% of runs) | runs in data 8 | last 3: 22 Sep Fontwell Chase 26f Good 3/4; 7 Oct Sedgefield Chase 26.3f Good 1/3; 17 Oct Newton Abbot Chase 26f Good 4/5 fig 79
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Last-run finishing speed -4.7% vs that field (faded); Race comments mention jumping mistakes in 3 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Caballo Diablo (hrs_21395052) | 10yo G | 142lb | OR 69 | draw 0 | jockey David Noonan | trainer Jonathan Barlow (14d 0/1) | headgear - | last run 18 days | form 3/57-5 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 20.00
    comment: Caballo Diablo is winless in his last four, finishing fifth last time out and seventh two starts back, so he is hard to fancy, though a third four starts back shows he can pick up a cheque.
    DATA: model 6.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 13 Nov Southwell Chase 20.5f Good 5/9 fig 63
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 63, 14 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 69, 16 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Walkinthewoods (hrs_24819662) | 9yo G | 157lb | OR 89 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/26) | headgear - | last run 15 days | form 6FR-4U | MARKET 4.8% | 09:00 median 17.00 | Matchbook 24.00
    comment: The main risk is jumping, with an unseated last time out, a fourth two starts back, and a refused and a fell before that.
    DATA: model 12.0% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 6 Apr Hereford Chase 25.2f Good REF/5; 25 Oct Market Rasen Chase 19f Good To Soft 4/5 fig 83; 16 Nov Plumpton Chase 25.5f Good UR/5
    DATA for: Best recent form figure 83, 6 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 2 of its last 5 jumps runs

## 2:35 Sedgefield | race_id rac_32306120275 | Fairlight Studios Cafe @ Sedgefield Racecourse Handicap Hurdle Race
Hurdle | Class 5 | 2m0f178y | going Good | Turf | 8 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Character Testing is the only habitual front-runner and may be allowed an easy lead.
- Langton Wold (hrs_25027233) | 7yo G | 158lb | OR 90 | draw 0 | jockey Brian Hughes | trainer Brian Ellison (14d 0/10) | headgear tp | last run 28 days | form 2/54U3 | MARKET 22.0% | 09:00 median 4.00 | Matchbook 4.30 | CHECK (skip line 3.80)
    comment: Third last time out and only 28 days since that run, Langton Wold arrives fit and in decent heart, having also finished a second five starts back.
    DATA: model 10.2% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 29 Sep Sedgefield Hurdle 16.8f Good 4/7; 10 Oct Hexham Chase 15.6f Good UR/7; 3 Nov Sedgefield Chase 16.5f Good 3/8 fig 89
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Fell or unseated in 1 of its last 4 jumps runs
- Clean Getaway (hrs_24758650) | 9yo G | 151lb | OR 83 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/17) | headgear v | last run 28 days | form 453152 | MARKET 18.1% | 09:00 median 4.50 | Matchbook 5.60
    comment: Runner-up last time out and a winner three starts back, but he's managed just one win in his last six and a fifth two starts back suggests he's inconsistent.
    DATA: model 13.4% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 7 Oct Sedgefield Hurdle 16.8f Good 1/10; 18 Oct Sedgefield Hurdle 20f Good 5/8 fig 75; 3 Nov Sedgefield Chase 16.5f Good 2/8 fig 87
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +3.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 87, 4 lb below field average; Official rating 83, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Expert Analysis (hrs_43796480) | 4yo G | 166lb | OR 98 | draw 0 | jockey Luke Scott(3) | trainer Jennie Candlish (14d 4/17) | headgear - | last run 43 days | form P32333 | MARKET 13.6% | 09:00 median 6.50 | Matchbook 6.80
    comment: Expert Analysis has been placed in five of his last six, including a third last time out and another third two starts back, and he has run over today's trip and going before.
    DATA: model 12.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 24 Sep Perth Hurdle 16.2f Good 3/9; 5 Oct Stratford Chase 19.4f Good To Firm 3/4; 19 Oct Plumpton Chase 20f Good 3/4 fig 93
    DATA for: Official rating 98, 8 lb above field average; Trainer 24% wins (4/17), last 14 days; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Character Testing (hrs_35336427) | 5yo G | 167lb | OR 99 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/16) | headgear tv | last run 18 days | form 244216 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.40
    comment: Fairly consistent in recent starts, with a win two starts back and a second three starts back, but he was only sixth last time out, and 167 lb is a big weight to carry.
    DATA: model 20.9% | style Leader (led 54% of runs) | runs in data 18 | last 3: 25 Oct Market Rasen Hurdle 16.5f Good To Soft 2/6 fig 94; 3 Nov Sedgefield Hurdle 17f Good 1/11 fig 99; 13 Nov Southwell Hurdle 16f Good 6/11 fig 76
    DATA for: Best recent form figure 99, 8 lb above field average; Official rating 99, 8 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Carries 8 lb more than average
- Zamond (hrs_21327733) | 10yo G | 167lb | OR 99 | draw 0 | jockey Harry Brown(7) | trainer Donald McCain (14d 2/31) | headgear - | last run 44 days | form 212324 | MARKET 12.0% | 09:00 median 7.50 | Matchbook 7.80
    comment: Zamond has finished in the first four in each of his last six starts, including a second two starts back and a win five starts back, and he has run over today's trip and going before.
    DATA: model 20.6% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 8 Sep Bangor-on-Dee Hurdle 19.6f Good 3/7; 29 Sep Sedgefield Hurdle 19.9f Good 2/8; 18 Oct Sedgefield Hurdle 20f Good 4/8 fig 96
    DATA for: Best recent form figure 96, 5 lb above field average; Official rating 99, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 8 lb more than average; Aged 10, older than most of this field
- Natural Ability (hrs_29212890) | 8yo G | 152lb | OR 84 | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 0/3) | headgear tv | last run 28 days | form 2-P716 | MARKET 9.6% | 09:00 median 9.50 | Matchbook 9.40
    comment: Sixth last time out and a winner two starts back, Natural Ability has shown he can score, but he was seventh and pulled up in the runs before that, and he carries 152 lb off 84.
    DATA: model 6.7% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 7 Oct Sedgefield Hurdle 16.8f Good 7/10; 18 Oct Sedgefield Hurdle 20f Good 1/8 fig 83; 3 Nov Sedgefield Chase 16.5f Good 6/8 fig 74
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 83, 8 lb below field average; Official rating 84, 6 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Lights Go Down (hrs_50401666) | 4yo G | 168lb | OR 100 | draw 0 | jockey Tom Midgley(3) | trainer Michael & David Easterby (14d 1/12) | headgear - | last run 257 days | form 23295- | MARKET 8.3% | 09:00 median 9.00 | Matchbook 13.00
    DATA: model 13.3% | style Unknown | runs in data 2 | last 3: 23 Feb Ayr Hurdle 20.5f Soft 9/11; 19 Mar Sedgefield Hurdle 16.8f Good 5/8
    DATA for: Official rating 100, 10 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 257-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Ribble River (hrs_37289532) | 5yo G | 142lb | OR 71 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 1/11) | headgear tp | last run 68 days | form 5-5668 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    comment: Ribble River is winless in his last five, finishing eighth last time out and no better than fifth in that spell, and he returns after 68 days off.
    DATA: model 3.0% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 18 Jul Cartmel Hurdle 17.2f Good 6/8; 3 Sep Haydock Flat 11.6f Soft 10/11; 24 Sep Perth Hurdle 16.2f Good 8/9
    DATA for: Carries 17 lb less than average
    DATA against: Official rating 71, 20 lb below field average; Last-run finishing speed -7.2% vs that field (faded); Poor recent finishing positions

## 3:10 Sedgefield | race_id rac_32306122212 | MW Civils And Groundworks Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m0f178y | going Good | Turf | 5 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 0 of 5 runners.
- Move The Line (hrs_17395976619) | 5yo G | 156lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Charles Byrnes (14d 0/6) | headgear - | last run - days | form - | MARKET 35.4% | 09:00 median 2.50 | Matchbook 2.76
    comment: Move The Line is unraced, so he arrives with no form to assess and plenty of scope to improve.
    DATA: model 20.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Matteo Nonantais (hrs_65974664) | 4yo G | 156lb | OR - | draw 0 | jockey Brian Hughes | trainer Donald McCain (14d 2/31) | headgear - | last run - days | form - | MARKET 26.5% | 09:00 median 3.50 | Matchbook 3.55
    comment: Matteo Nonantais is totally unexposed, with no recorded form to go on, so this debut is a step into the unknown. The gelding carries 156 lb and remains wide open to improvement.
    DATA: model 20.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mere Scutcheon (hrs_17396308293) | 4yo G | 156lb | OR - | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 4/17) | headgear - | last run - days | form - | MARKET 25.2% | 09:00 median 3.75 | Matchbook 3.80
    comment: He carries 156 lb, and how he takes to the task is the one question that matters.
    DATA: model 20.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 24% wins (4/17), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Dan Dared (hrs_17396306207) | 4yo G | 156lb | OR - | draw 0 | jockey Danny McMenamin | trainer Chris Grant (14d 0/3) | headgear - | last run - days | form - | MARKET 8.0% | 09:00 median 11.00 | Matchbook 13.00
    comment: Dan Dared is an unexposed debutant with no form to go on, so he remains open to improvement, and he carries 156 lb on his first look at a racecourse. Plenty to learn about him, but he arrives with a clean slate.
    DATA: model 20.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Danger House (hrs_17396307250) | 4yo G | 156lb | OR - | draw 0 | jockey Jamie Hamilton | trainer John Wainwright (14d 0/3) | headgear - | last run 211 days | form P-6 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 21.00
    comment: Lightly raced and yet to win, Danger House was sixth last time out and pulled up the start before, so he looks unexposed and open to improvement, though he returns after 211 days off and carries 156 lb.
    DATA: model 20.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 211-day break; Lightly raced: 0 runs in our data, so the model has little to go on
