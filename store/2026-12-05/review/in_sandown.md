# Card review packet: Sandown, 2026-12-05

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
{"meeting": "sandown", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:00 Sandown | race_id rac_32306658761 | Betfair Exchange Claremont Novices' Hurdle Race (Listed Race) (GBB Race)
Hurdle | Class 1 | 1m7f216y | going Soft | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Lone leader - Cowboy Casanova is the only habitual front-runner and may be allowed an easy lead.
- St James's Finest (hrs_58534931) | 5yo G | 154lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/92) | headgear - | last run 31 days | form 41-1 | MARKET 43.7% | 09:00 median 2.10 | Matchbook 2.22
    DATA: model 9.4% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 18 Jan Windsor NH Flat 16f Soft 1/6; 4 Nov Chepstow Hurdle 16f Good To Soft 1/13 fig 116
    DATA for: Trainer 30% wins (28/92), last 14 days; Last-run finishing speed +9.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Planters Punch (hrs_58316237) | 4yo G | 154lb | OR 130 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/21) | headgear - | last run 43 days | form 111-2 | MARKET 22.9% | 09:00 median 4.00 | Matchbook 4.20
    DATA: model 21.6% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 31 Mar Bangor-on-Dee Hurdle 16.7f Good 1/7; 11 Apr Chepstow Hurdle 16.1f Good To Soft 1/7; 23 Oct Cheltenham Hurdle 16.5f Good To Soft 2/10 fig 125
    DATA for: Best recent form figure 125, 8 lb above field average; Official rating 130, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
- Midnight Jukebox (hrs_50622684) | 5yo G | 154lb | OR - | draw 0 | jockey Jonathan Burke | trainer Fergal O'Brien (14d 2/32) | headgear - | last run 33 days | form 1/1-1 | MARKET 14.6% | 09:00 median 6.00 | Matchbook 6.80
    DATA: model 13.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 18 Feb Southwell NH Flat 15.8f Soft 1/11; 2 Nov Southwell Hurdle 16f Good 1/14 fig 113
    DATA for: Last-run finishing speed +5.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 113, 4 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Too Soon (hrs_43796438) | 4yo G | 154lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 8/36) | headgear - | last run 28 days | form /- | MARKET 9.1% | 09:00 median 9.00 | Matchbook 12.00
    DATA: model 4.6% | style Held up (led 4% of runs) | runs in data 7 | last 3: 29 Aug Goodwood Flat 12f Soft 1/9; 12 Sep Chester Flat 12.3f Soft 6/6; 7 Nov Doncaster Flat 12f Good To Soft 2/23 fig 109
    DATA for: Trainer 22% wins (8/36), last 14 days; Good recent finishing positions
    DATA against: First run over hurdles in our data
- Red Metal (hrs_59862495) | 4yo G | 154lb | OR 127 | draw 0 | jockey Paul O'Brien | trainer Henrietta C Knight (14d 0/8) | headgear - | last run 37 days | form 1P2-11 | MARKET 6.0% | 09:00 median 15.00 | Matchbook 16.00
    DATA: model 22.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 9 Mar Stratford NH Flat 16.3f Soft 2/7; 5 Oct Stratford Hurdle 16.3f Good To Firm 1/6; 29 Oct Stratford Hurdle 16.5f Good To Soft 1/10 fig 131
    DATA for: Best recent form figure 131, 14 lb above field average; Last-run finishing speed +6.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Cowboy Casanova (hrs_57878191) | 5yo G | 154lb | OR 118 | draw 0 | jockey Gavin Sheehan | trainer Mickey Bowen (14d 1/11) | headgear - | last run 27 days | form 233-21 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 46.00
    DATA: model 24.0% | style Prominent (led 54% of runs) | runs in data 5 | last 3: 30 Apr Punchestown NH Flat 16.4f Yielding 3/10; 7 Oct Worcester Hurdle 16f Good 2/12; 8 Nov Sandown Hurdle 16f Good 1/7 fig 105
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 105, 12 lb below field average; Official rating 118, 7 lb below field average
- Not Without Danger (hrs_51273299) | 5yo G | 154lb | OR - | draw 0 | jockey Robert Dunne | trainer Samuel Drinkwater (14d 0/3) | headgear - | last run 27 days | form 2/85-1 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 95.00
    DATA: model 5.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 7 Feb Newbury NH Flat 16.3f Heavy 5/10; 8 Nov Ffos Las Hurdle 16f Soft 1/11 fig 112
    DATA for: Last-run finishing speed +5.1% vs that field (finished strongly); Has won at this trip or further
    DATA against: Best recent form figure 112, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 12:35 Sandown | race_id rac_32306660698 | Betfair Supports Racing With Pride Mares' Handicap Hurdle Race (Challenger Mares' Hurdle Series Qualifier)
Hurdle | Class 3 | 2m3f178y | going Soft | Turf | 12 runners | rating band 0-125 | age 3yo+
DATA pace: Even - Two likely leaders (Kingston Queen, Della Casa Lunga). A fair, even gallop is most likely.
- Ballymoreen (hrs_48259407) | 6yo M | 154lb | OR 111 | draw 0 | jockey Ben Jones | trainer Emma Lavelle (14d 4/17) | headgear - | last run 32 days | form 642-11 | MARKET 23.9% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    DATA: model 23.6% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 6 Apr Hereford Hurdle 19.7f Good 2/11; 15 Oct Fontwell Hurdle 21.5f Good To Soft 1/6 fig 94; 3 Nov Warwick Hurdle 21f Good 1/10 fig 107
    DATA for: Best recent form figure 107, 4 lb above field average; Trainer 24% wins (4/17), last 14 days; Last-run finishing speed +3.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Connells Cross (hrs_52742088) | 5yo M | 152lb | OR 109 | draw 0 | jockey Ciaran Gethings | trainer Kim Bailey & Mat Nicholls (14d 4/13) | headgear t | last run 30 days | form 211-33 | MARKET 16.5% | 09:00 median 5.00 | Matchbook 5.40
    comment: Connells Cross arrives in solid form, a third last time out and another third two starts back, with a winner three starts back and a win four starts back, and she has run over today's trip.
    DATA: model 8.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 1 Apr Sedgefield NH Flat 16.8f Good 1/7; 11 Oct Chepstow Hurdle 19.5f Good To Soft 3/7; 5 Nov Newbury Hurdle 16.5f Good To Soft 3/10 fig 106
    DATA for: Trainer 31% wins (4/13), last 14 days; Good recent finishing positions
- Kingston Queen (hrs_39827046) | 6yo M | 170lb | OR 127 | draw 0 | jockey Conor O'Farrell | trainer David Pipe (14d 1/23) | headgear - | last run 244 days | form 13189- | MARKET 15.0% | 09:00 median 5.50 | Matchbook 6.20
    comment: Kingston Queen won twice in her last five starts, a first three starts back and another five back, and has run over today's trip, though a 244-day break and two modest runs since are the reservation.
    DATA: model 12.3% | style Leader (led 29% of runs) | runs in data 3 | last 3: 7 Feb Warwick Hurdle 19f Heavy 1/9; 12 Mar Cheltenham Hurdle 16.8f Good 8/22; 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 9/11
    DATA for: Official rating 127, 14 lb above field average
    DATA against: Last-run finishing speed -6.9% vs that field (faded); Carries 14 lb more than average; Returns from a 244-day break
- Queen's Theatre (hrs_46547186) | 5yo M | 154lb | OR 111 | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 4/21) | headgear - | last run 27 days | form 3/11-6 | MARKET 11.0% | 09:00 median 7.50 | Matchbook 8.60
    comment: Queen's Theatre won two starts back and three starts back, but she was a sixth last time out 27 days ago, and she has run over today's trip.
    DATA: model 5.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 8 Nov Sandown Hurdle 20f Good To Soft 6/8 fig 106
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lady Magic (hrs_59460933) | 5yo M | 152lb | OR 109 | draw 0 | jockey Gavin Sheehan | trainer Tom Symonds (14d 0/6) | headgear - | last run 27 days | form 5153-3 | MARKET 8.6% | 09:00 median 9.00 | Matchbook 11.50
    comment: Lady Magic arrives consistent, a third last time out and another third two starts back, with a win four starts back, and she's fresh enough after 27 days off.
    DATA: model 9.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 5 Mar Wincanton Hurdle 15.2f Good To Soft 5/13; 26 Mar Warwick Hurdle 16f Good 3/6; 8 Nov Sandown Hurdle 16f Good To Soft 3/7 fig 106
    DATA for: Good recent finishing positions
- Fresh As A Daisy (hrs_33774727) | 7yo M | 153lb | OR 110 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/21) | headgear - | last run 227 days | form 132P5- | MARKET 6.3% | 09:00 median 11.00 | Matchbook 17.50
    comment: Fifth last time out and a winner five starts back, Fresh As A Daisy has shown ability, but she was pulled up two starts back and returns after 227 days off. She has run over today's trip and carries 153 lb off an official 110.
    DATA: model 8.0% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 21 Mar Newbury Hurdle 20.5f Good To Soft PU/15; 22 Apr Perth Hurdle 20.2f Good 5/7
    DATA against: Returns from a 227-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Miss Carbo (hrs_59399599) | 4yo F | 150lb | OR 107 | draw 0 | jockey Bradley Harris(3) | trainer Neil Mulholland (14d 1/21) | headgear h | last run 25 days | form 615-42 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 20.00
    comment: Miss Carbo bounced back with a second last time out after a fourth and a fifth, but she is a single winner in her last five and carries 150 lb, while a yard running 1/21 does not help.
    DATA: model 6.0% | style Held up (led 3% of runs) | runs in data 6 | last 3: 2 Apr Kelso Hurdle 20.9f Good 5/8; 10 Oct Chepstow Hurdle 19.5f Good To Soft 4/9; 10 Nov Lingfield Hurdle 19.5f Good 2/5 fig 103
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Carries 6 lb less than average
    DATA against: Official rating 107, 6 lb below field average
- Honky Tonk Highway (hrs_37701363) | 7yo M | 165lb | OR 122 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/92) | headgear p (1st time) | last run 45 days | form 2/P7-7 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 24.00
    comment: Honky Tonk Highway was pulled up three starts back and has since finished seventh twice, though a second four starts back shows her better side, and she has run over today's trip.
    DATA: model 3.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Oct Fontwell Hurdle 19f Soft 7/7
    DATA for: Official rating 122, 9 lb above field average; Trainer 30% wins (28/92), last 14 days; First-time headgear
    DATA against: Last-run finishing speed -10.0% vs that field (faded); Carries 9 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Pismo Beach (hrs_39959591) | 6yo M | 156lb | OR 113 | draw 0 | jockey Murray Dodd(5) | trainer Stuart Edmunds (14d 3/13) | headgear - | wind surgery | last run 21 days | form 43P2-4 | MARKET 3.9% | 09:00 median 20.00 | Matchbook 26.00
    comment: The main risk is 156 lb, a hefty burden, and she remains winless in her last five.
    DATA: model 8.1% | style Held up (led 8% of runs) | runs in data 3 | last 3: 4 Feb Ludlow Hurdle 21.2f Soft PU/10; 21 Mar Newbury Hurdle 20.5f Good To Soft 2/15; 14 Nov Uttoxeter Chase 16f Good 4/4 fig 101
    DATA for: Trainer 23% wins (3/13), last 14 days
    DATA against: Recent figures 12 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 3 jumps runs
- Edith Pelham (hrs_49578263) | 6yo M | 154lb | OR 111 | draw 0 | jockey Jack Quinlan | trainer Fergal O'Brien (14d 2/32) | headgear t (1st time) | last run 39 days | form 3618-9 | MARKET 2.1% | 09:00 median 41.00 | Matchbook 48.00
    comment: Edith Pelham is hard to fancy after a ninth last time out and an eighth two starts back, though she did win three starts back and has run over today's trip.
    DATA: model 6.2% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 2 Mar Southwell Hurdle 20.4f Soft 1/6; 21 Mar Newbury Hurdle 20.5f Good To Soft 8/15; 27 Oct Bangor-on-Dee Hurdle 19.5f Good 9/10
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Last-run finishing speed -6.6% vs that field (faded)
- Tunisya (hrs_60089806) | 4yo F | 147lb | OR 104 | draw 0 | jockey Harry Cobden | trainer Faye Bramley (14d 0/12) | headgear - | last run 21 days | form 140-70 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 55.00
    comment: Tunisya has been out of the frame in her last three runs, a seventh two starts back and unplaced last time, with her only win five starts back now a distant memory.
    DATA: model 1.3% | style Held up (led 8% of runs) | runs in data 4 | last 3: 18 Apr Bangor-on-Dee Hurdle 16.7f Good 10/13; 24 Oct Cheltenham Hurdle 16.5f Good To Soft 7/7; 14 Nov Windsor Hurdle 16f Good 10/10 fig 91
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 91, 12 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Official rating 104, 9 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Poor recent finishing positions
- Della Casa Lunga (hrs_30110591) | 8yo M | 170lb | OR 127 | draw 0 | jockey Miss Clara Brewitt(7) | trainer Clive Boultbee-Brooks (14d 1/4) | headgear tp | last run 226 days | form 3423P- | MARKET 1.1% | 09:00 median 51.00 | Matchbook 160.00
    comment: The risk is a 226-day absence, with a pulled-up effort last time out and 170 lb to carry.
    DATA: model 7.9% | style Leader (led 38% of runs) | runs in data 3 | last 3: 3 Feb Carlisle Chase 20.9f Good To Soft 2/4; 20 Feb Exeter Chase 24.2f Heavy 3/3; 23 Apr Perth Chase 23.8f Good PU/7
    DATA for: Official rating 127, 14 lb above field average
    DATA against: Carries 14 lb more than average; Returns from a 226-day break; Pulled up in 1 of its last 3 jumps runs; First run over hurdles in our data

## 1:10 Sandown | race_id rac_32306662635 | Pertemps Network Handicap Hurdle Race (Pertemps Hurdle Series Qualifier) (GBB Race)
Hurdle | Class 2 | 2m7f103y | going Soft | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Port Station (hrs_51557639) | 6yo G | 142lb | OR 117 | draw 0 | jockey Jonathan Burke | trainer James Owen (14d 5/45) | headgear - | last run 27 days | form 3232-1 | MARKET 21.6% | 09:00 median 3.75 | Matchbook 4.60 | CHECK (skip line 3.56)
    DATA: model 13.1% | style Held up (led 5% of runs) | runs in data 3 | last 3: 15 Jan Newcastle Hurdle 20.3f Good To Soft 3/16; 11 Apr Newcastle Hurdle 20.3f Good 2/6; 8 Nov Sandown Hurdle 20f Good To Soft 1/8 fig 111
    DATA for: Good recent finishing positions; Carries 10 lb less than average
    DATA against: Best recent form figure 111, 11 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 117, 13 lb below field average; Race comments mention jumping mistakes in 2 of its last 3 runs; Pace: steady gallop likely, hard to come from off the pace
- Our Guide (hrs_58099846) | 5yo G | 147lb | OR 125 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 8/23) | headgear - | last run 28 days | form -11236 | MARKET 19.8% | 09:00 median 4.33 | Matchbook 4.80
    DATA: model 11.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 10 Jul Worcester Hurdle 20f Good 2/6; 10 Oct Chepstow Hurdle 19.5f Good To Soft 3/17; 7 Nov Aintree Hurdle 24.5f Good To Soft 6/14 fig 122
    DATA for: Trainer 35% wins (8/23), last 14 days; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 125, 5 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Lud'or (hrs_35767767) | 6yo G | 168lb | OR 146 | draw 0 | jockey Caoilin Quinn | trainer Tom Symonds (14d 0/6) | headgear - | last run 294 days | form /1331- | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.60
    comment: Lud'or won last time out and again four starts back, with a third on each of the two runs between, so he arrives in cracking form and has run over today's trip. The one concern is a 294-day absence, and he carries 168 lb off 146.
    DATA: model 24.0% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 18 Jan Windsor Hurdle 24f Soft 3/15; 14 Feb Haydock Hurdle 24.3f Good To Soft 1/5
    DATA for: Official rating 146, 16 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 16 lb more than average; Returns from a 294-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- A Perfect Day (hrs_41190009) | 6yo G | 144lb | OR 122 | draw 0 | jockey Bryan Carver | trainer Ben Clarke (14d 0/3) | headgear p (1st time) | last run 34 days | form 3523-5 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.80
    comment: A Perfect Day was a fifth last time out after a third two starts back, and he has been in the frame without a win in his last five, though the 34-day break and 144 lb are against him.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 14 Mar Uttoxeter Hurdle 19.9f Soft 2/14; 17 Apr Ayr Hurdle 21.4f Soft 3/11; 1 Nov Worcester Chase 23f Good To Soft 5/7
    DATA for: Good recent finishing positions; Carries 8 lb less than average; First-time headgear
    DATA against: Official rating 122, 8 lb below field average; Last-run finishing speed -4.9% vs that field (faded)
- Wonderful Eagle (hrs_30967356) | 7yo G | 150lb | OR 128 | draw 0 | jockey Ciaran Gethings | trainer Philip Hobbs & Johnson White (14d 3/19) | headgear p | last run 645 days | form 81331/ | MARKET 10.8% | 09:00 median 8.00 | Matchbook 8.80
    comment: Wonderful Eagle won last time out and has two wins in his last five starts, but that came 645 days ago, and such a long absence makes him hard to fancy.
    DATA: model 7.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 645-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Doughmore Bay (hrs_32780111) | 8yo G | 160lb | OR 138 | draw 0 | jockey Ben Jones | trainer Emma Lavelle (14d 4/17) | headgear - | last run 266 days | form 3P261- | MARKET 7.2% | 09:00 median 11.50 | Matchbook 13.50
    comment: Doughmore Bay won last time out and was a second three starts back, so he arrives in good heart and has run over today's trip, while 160 lb is a hefty burden.
    DATA: model 13.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Jan Windsor Hurdle 24f Soft 2/15; 14 Feb Haydock Hurdle 24.3f Good To Soft 6/13; 14 Mar Uttoxeter Hurdle 23.3f Soft 1/17
    DATA for: Official rating 138, 8 lb above field average; Trainer 24% wins (4/17), last 14 days; Last-run finishing speed +5.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 8 lb more than average; Returns from a 266-day break
- Riskaway (hrs_40646942) | 6yo G | 156lb | OR 134 | draw 0 | jockey Harry Cobden | trainer Gordon Elliott (14d 10/68) | headgear - | last run 13 days | form 404-05 | MARKET 7.1% | 09:00 median 12.00 | Matchbook 13.50
    comment: Riskaway was a fifth last time out just 13 days ago, and he has been winless in his last five, with a fourth five starts back his best recent effort; he has run over today's trip but carries 156 lb off 134, which looks a stiff ask.
    DATA: model 9.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 29 Apr Punchestown Hurdle 19.3f Yielding 4/10; 8 Nov Naas (IRE) Hurdle 20f Good To Yielding 11/20 fig 125; 22 Nov Punchestown (IRE) Hurdle 24f Good To Yielding 5/13 fig 128
    DATA for: Best recent form figure 128, 6 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs
- Supremely West (hrs_29117284) | 8yo G | 166lb | OR 144 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/92) | headgear - | last run 8 days | form 614-P6 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 23.00
    comment: Supremely West showed he can win when successful four starts back, and he's back quickly after just eight days, with a yard firing at 30% over the last fortnight.
    DATA: model 5.8% | style Held up (led 5% of runs) | runs in data 4 | last 3: 11 Apr Aintree Hurdle 24.7f Good To Soft 4/22; 1 Nov Carlisle Hurdle 20f Good To Soft PU/10; 27 Nov Newbury Hurdle 24.5f Good To Soft 6/8 fig 138
    DATA for: Best recent form figure 138, 16 lb above field average; Official rating 144, 14 lb above field average; Trainer 30% wins (28/92), last 14 days; Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 14 lb more than average; Pulled up in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Lord Snootie (hrs_30208542) | 9yo G | 143lb | OR 121 | draw 0 | jockey Adam Wedge | trainer Christian Williams (14d 0/18) | headgear - | last run 28 days | form 23-820 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 38.00
    DATA: model 5.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 9 May Haydock Hurdle 24.3f Good To Soft 8/15; 25 May Cartmel Hurdle 25.4f Good 2/9; 7 Nov Aintree Hurdle 24.5f Good To Soft 10/14 fig 112
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 112, 10 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 121, 9 lb below field average; Trainer 0 wins from 18 runs, last 14 days
- Might I (hrs_23198756) | 10yo G | 149lb | OR 127 | draw 0 | jockey Nico de Boinville | trainer Faye Bramley (14d 0/12) | headgear t | last run 301 days | form 40/75- | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    comment: He has run over today's trip, but 301 days off and 149 lb are the big questions.
    DATA: model 4.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 7 Feb Newbury Hurdle 24.3f Heavy 5/9
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Last-run finishing speed -9.8% vs that field (faded); Returns from a 301-day break; Lightly raced: 1 run in our data, so the model has little to go on; Aged 10, older than most of this field

## 1:45 Sandown | race_id rac_32306664572 | Betfair Henry VIII Novices' Steeple Chase (Grade 1) (GBB Race)
Chase | Class 1 | 1m7f99y | going Good To Soft | Turf | 4 runners | rating band - | age 4yo+
DATA pace: Lone leader - Newtown Rambler is the only habitual front-runner and may be allowed an easy lead.
- Kabral du Mathan (hrs_37974846) | 6yo G | 161lb | OR 156 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/92) | headgear t | last run 51 days | form /114-1 | MARKET 49.7% | 09:00 median 1.83 | Matchbook 2.02
    DATA: model 31.0% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 1 Jan Cheltenham Hurdle 20.3f Good 1/6; 12 Mar Cheltenham Hurdle 24f Good 4/10; 15 Oct Perth Chase 16f Soft 1/4 fig 145
    DATA for: Best recent form figure 145, 8 lb above field average; Official rating 156, 10 lb above field average; Trainer 30% wins (28/92), last 14 days; Has won at this trip or further; Good recent finishing positions
- Cristal d'Estruval (hrs_49578039) | 5yo G | 161lb | OR 149 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/31) | headgear - | last run 26 days | form 1/11-1 | MARKET 35.6% | 09:00 median 2.63 | Matchbook 2.76
    DATA: model 30.2% | style Unknown | runs in data 1 | last 3: 9 Nov Carlisle Chase 16f Good 1/3 fig 132
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 132, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Hurricane Pat (hrs_40494083) | 6yo G | 161lb | OR 143 | draw 0 | jockey Jonathan Burke | trainer Jamie Moore & Josh Moore (14d 8/36) | headgear - | last run 247 days | form 11291- | MARKET 12.8% | 09:00 median 7.50 | Matchbook 7.80
    DATA: model 25.5% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 17 Jan Haydock Hurdle 15.7f Good To Soft 2/6; 11 Mar Cheltenham Hurdle 21f Good 9/21; 2 Apr Chepstow Hurdle 16.1f Good To Soft 1/11
    DATA for: Trainer 22% wins (8/36), last 14 days; Last-run finishing speed +4.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 247-day break; First run over fences in our data
- Newtown Rambler (hrs_41052543) | 7yo G | 161lb | OR 137 | draw 0 | jockey Oakley Brown | trainer Adrian Keatley (14d 2/8) | headgear tp | last run 21 days | form 111P1F | MARKET 1.9% | 09:00 median 51.00 | Matchbook 55.00
    DATA: model 13.3% | style Prominent (led 43% of runs) | runs in data 9 | last 3: 18 Jul Market Rasen Hurdle 16.6f Good PU/13; 24 Oct Kelso Chase 17f Good 1/4 fig 134; 14 Nov Cheltenham Chase 16f Good F/5
    DATA for: Trainer 25% wins (2/8), last 14 days; Has won at this trip or further
    DATA against: Official rating 137, 9 lb below field average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs

## 2:20 Sandown | race_id rac_32305318357 | Betfair Tingle Creek Steeple Chase (Grade 1) (GBB Race)
Chase | Class 1 | 1m7f99y | going Good To Soft | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Jonbon, Mighty Bandit). A fair, even gallop is most likely.
- Il Etait Temps (hrs_28550879) | 8yo G | 164lb | OR 174 | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 16/60) | headgear t | last run 221 days | form 11F11- | MARKET 66.0% | 09:00 median 1.40 | Matchbook 1.48
    DATA: model 28.2% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 17 Jan Ascot Chase 16.8f Soft F/4; 11 Mar Cheltenham Chase 15.9f Good 1/10; 28 Apr Punchestown Chase 16.4f Yielding 1/5
    DATA for: Official rating 174, 14 lb above field average; Trainer 27% wins (16/60), last 14 days; Last-run finishing speed +6.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 221-day break; Fell or unseated in 1 of its last 3 jumps runs
- Jonbon (hrs_22856064) | 10yo G | 164lb | OR 165 | draw 0 | jockey Harry Cobden | trainer Nicky Henderson (14d 3/21) | headgear p | last run 22 days | form 2112-1 | MARKET 20.6% | 09:00 median 4.50 | Matchbook 5.00
    comment: Jonbon arrives in cracking form, having won last time out and boasting three wins in his last five starts, with a second five starts back among the rest. He has run over today's trip and is fresh after 22 days, though top weight of 164 lb is the main risk.
    DATA: model 29.1% | style Leader (led 54% of runs) | runs in data 4 | last 3: 14 Feb Ascot Chase 21.1f Good To Soft 1/6; 12 Mar Cheltenham Chase 20.6f Good 2/7; 13 Nov Cheltenham Chase 16f Good 1/3 fig 160
    DATA for: Best recent form figure 160, 5 lb above field average; Official rating 165, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
- Gidleigh Park (hrs_33547731) | 8yo G | 164lb | OR 155 | draw 0 | jockey Bryan Carver | trainer Harry Fry (14d 0/10) | headgear - | last run 239 days | form 2/2P5- | MARKET 6.3% | 09:00 median 13.00 | Matchbook 17.00
    comment: Gidleigh Park has twice finished second in his last four starts, a second three starts back and another four back, and he has run over today's trip before, while a 155 official rating suggests he is no back number. The risk is a 239-day absence, plus 164 lb and a fifth last time out.
    DATA: model 8.8% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 17 Jan Ascot Chase 16.8f Soft PU/4; 10 Apr Aintree Chase 19.9f Good To Soft 5/7
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Returns from a 239-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Mirabad (hrs_27398119) | 7yo G | 164lb | OR 154 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/92) | headgear t | last run 29 days | form 21U-23 | MARKET 3.0% | 09:00 median 29.00 | Matchbook 32.00
    comment: Against that, he has run over today's trip and the yard is in cracking form.
    DATA: model 15.4% | style Held up (led 4% of runs) | runs in data 7 | last 3: 25 Apr Sandown Chase 15.4f Good UR/6; 22 Oct Carlisle Hurdle 17f Good 2/8 fig 141; 6 Nov Aintree Chase 16f Good To Soft 3/6 fig 155
    DATA for: Trainer 30% wins (28/92), last 14 days; Has won at this trip or further
    DATA against: Official rating 154, 6 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Mighty Bandit (hrs_38202976) | 6yo G | 164lb | OR 152 | draw 0 | jockey Caoilin Quinn | trainer Warren Greatrex (14d 3/25) | headgear - | wind surgery | last run 22 days | form 1114-2 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 42.00
    comment: Mighty Bandit arrives in cracking recent form, a second last time out, a fourth two starts back, and wins three, four and five starts back, and he has run over today's trip.
    DATA: model 10.8% | style Leader (led 54% of runs) | runs in data 4 | last 3: 28 Feb Doncaster Chase 16.4f Soft 1/5; 11 Apr Aintree Chase 15.8f Good To Soft 4/8; 13 Nov Cheltenham Chase 16f Good 2/3 fig 151
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 151, 4 lb below field average; Official rating 152, 8 lb below field average
- Libberty Hunter (hrs_22906926) | 10yo G | 164lb | OR 159 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/17) | headgear - | last run 269 days | form /U432- | MARKET 1.3% | 09:00 median 67.00 | Matchbook 90.00
    comment: Libberty Hunter arrives with a second last time out and a third two starts back, yet to win in his last four, and he has run over today's trip; carrying 164 lb off 159 makes him a serious threat. The main risk is a 269-day absence.
    DATA: model 7.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 7 Feb Newbury Chase 16.4f Heavy 3/6; 11 Mar Cheltenham Chase 15.9f Good 2/10
    DATA for: Last-run finishing speed +4.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 269-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 3:00 Sandown | race_id rac_32306666509 | Betfair Backs Opinions Handicap Hurdle Race (GBB Race)
Hurdle | Class 2 | 1m7f216y | going Soft | Turf | 11 runners | rating band 0-150 | age 3yo+
DATA pace: Even - Two likely leaders (Nemean Lion, Macktoad). A fair, even gallop is most likely.
- Mustang du Breuil (hrs_58195466) | 4yo G | 147lb | OR 129 | draw 0 | jockey Harry Cobden | trainer Nicky Henderson (14d 3/21) | headgear - | last run 270 days | form 1138- | MARKET 20.9% | 09:00 median 4.10 | Matchbook 4.50 | CHECK (skip line 3.89)
    comment: Mustang du Breuil won two of his last four starts, including a winner four starts back and again three starts back, but was eighth last time out and returns after 270 days off.
    DATA: model 16.2% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 5 Feb Doncaster Hurdle 16.6f Soft 1/8; 21 Feb Kempton Hurdle 16f Good To Soft 3/12; 10 Mar Cheltenham Hurdle 16.4f Good To Soft 8/22
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 270-day break
- Macktoad (hrs_58535092) | 4yo G | 148lb | OR 130 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 8/36) | headgear - | last run 27 days | form 1450-1 | MARKET 19.7% | 09:00 median 4.33 | Matchbook 4.90
    comment: Macktoad won last time out and has two wins in his last five starts, with 27 days since that run, but he was unplaced two starts back, and he's had a fifth and a fourth in between.
    DATA: model 6.2% | style Prominent (led 54% of runs) | runs in data 3 | last 3: 14 Feb Haydock Hurdle 15.7f Good To Soft 5/7; 10 Mar Cheltenham Hurdle 16.4f Good To Soft 16/22; 8 Nov Sandown Hurdle 16f Good To Soft 1/7 fig 126
    DATA for: Trainer 22% wins (8/36), last 14 days; Has won at this trip or further
- Knickerbockerglory (hrs_23000348) | 10yo G | 150lb | OR 132 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/92) | headgear - | last run 20 days | form 2-507F | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.40
    comment: Knickerbockerglory is yet to win in his last five starts, but a second five starts back shows his ability, and he returns just 20 days after a fall with a yard in cracking form (28 from 92).
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 5 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 11/17; 1 Nov Carlisle Hurdle 20f Good To Soft 7/10 fig 128; 15 Nov Cheltenham Hurdle 16.5f Good F/17
    DATA for: Best recent form figure 128, 4 lb above field average; Trainer 30% wins (28/92), last 14 days
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Aged 10, older than most of this field
- Sherminator (hrs_46265555) | 5yo G | 142lb | OR 124 | draw 0 | jockey Bryan Carver | trainer Harry Fry (14d 0/10) | headgear t | last run 239 days | form /F110- | MARKET 9.7% | 09:00 median 8.75 | Matchbook 9.80
    comment: Sherminator won two starts back and again three starts back, but he was unplaced last time out and returns after 239 days off, which is a lot to ask under 142 lb.
    DATA: model 12.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Feb Ludlow Hurdle 15.8f Soft 1/11; 6 Mar Exeter Hurdle 16.7f Good To Soft 1/10; 10 Apr Aintree Hurdle 16.5f Good To Soft 13/21
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Official rating 124, 8 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Returns from a 239-day break
- Bibe Mus (hrs_46264911) | 4yo G | 143lb | OR 125 | draw 0 | jockey Jay Tidball(5) | trainer Paul Nicholls (14d 6/29) | headgear - | last run 232 days | form 2210P- | MARKET 8.5% | 09:00 median 10.00 | Matchbook 11.50
    comment: Bibe Mus won three starts back and was second in the two runs before that, but he was pulled up last time out and returns after 232 days off; he has run over today's trip and carries 143 lb off an official mark of 125, so he looks a midfield sort at best.
    DATA: model 6.2% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 7 Mar Sandown Hurdle 16f Soft 1/6; 10 Mar Cheltenham Hurdle 16.4f Good To Soft 11/22; 17 Apr Ayr Hurdle 16f Soft PU/15
    DATA for: Trainer 21% wins (6/29), last 14 days; Has won at this trip or further; Carries 7 lb less than average
    DATA against: Official rating 125, 7 lb below field average; Returns from a 232-day break; Pulled up in 1 of its last 4 jumps runs
- Just A Glance (hrs_40332495) | 6yo M | 142lb | OR 120 | draw 0 | jockey Ciaran Gethings | trainer Ian Chanin (14d 1/5) | headgear - | last run 27 days | form 113-22 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 14.00
    comment: She has run over today's trip and is fit after 27 days off, yet 142 lb looks a lot to carry.
    DATA: model 9.1% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 15 Apr Haydock Hurdle 21.2f Good 3/8; 21 Oct Fontwell Hurdle 19f Soft 2/7 fig 116; 8 Nov Sandown Hurdle 20f Good To Soft 2/8 fig 119
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 119, 4 lb below field average; Official rating 120, 12 lb below field average; Race comments mention jumping mistakes in 4 of its last 5 runs
- Double Measure (hrs_51186856) | 5yo G | 146lb | OR 128 | draw 0 | jockey Paul O'Brien | trainer Dan Skelton (14d 28/92) | headgear - | last run 287 days | form /241F- | MARKET 6.6% | 09:00 median 13.00 | Matchbook 15.00
    DATA: model 13.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 22 Jan Huntingdon Hurdle 15.8f Soft 1/16; 21 Feb Kempton Hurdle 16f Good To Soft F/12
    DATA for: Trainer 30% wins (28/92), last 14 days; Has won at this trip or further
    DATA against: Returns from a 287-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs
- Nemean Lion (hrs_19501314) | 9yo G | 168lb | OR 150 | draw 0 | jockey Conor O'Farrell | trainer Kerry Lee (14d 1/4) | headgear t | last run 315 days | form P/342- | MARKET 4.0% | 09:00 median 21.00 | Matchbook 25.00
    comment: The one reservation is a 315-day absence, and he carries 168 lb.
    DATA: model 7.9% | style Leader (led 38% of runs) | runs in data 2 | last 3: 16 Jan Windsor Hurdle 20f Soft 4/5; 24 Jan Cheltenham Hurdle 16.8f Soft 2/4
    DATA for: Official rating 150, 18 lb above field average
    DATA against: Carries 18 lb more than average; Returns from a 315-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Iberico Lord (hrs_32653544) | 8yo G | 160lb | OR 142 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/21) | headgear - | last run 20 days | form 9180-9 | MARKET 3.4% | 09:00 median 23.00 | Matchbook 32.00
    comment: The main risk is a poor recent run: ninth last time out, with 160 lb to carry.
    DATA: model 5.9% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 11 Mar Cheltenham Hurdle 21f Good 8/24; 2 May Punchestown Hurdle 20.5f Yielding 12/17; 15 Nov Cheltenham Hurdle 16.5f Good 9/17
    DATA for: Official rating 142, 10 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 10 lb more than average
- Give It To Me Oj (hrs_41305131) | 5yo G | 153lb | OR 135 | draw 0 | jockey Robert Dunne | trainer Jamie Moore & Josh Moore (14d 8/36) | headgear - | last run 14 days | form 1560-6 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 46.00
    DATA: model 10.8% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 22 May Goodwood Flat 16f Good 3/5; 6 Jun Epsom Downs Flat 12f Soft 6/13; 21 Nov Haydock Hurdle 19f Good 6/6 fig 121
    DATA for: Trainer 22% wins (8/36), last 14 days
    DATA against: Recent figures 14 lb below its current mark (looks high in the weights); Last-run finishing speed -3.6% vs that field (faded)
- Lady Vega Allen (hrs_48290655) | 5yo M | 156lb | OR 138 | draw 0 | jockey Miss Heidi Palin(5) | trainer Dan Skelton (14d 28/92) | headgear - | last run 631 days | form 1234/ | MARKET 2.0% | 09:00 median 34.00 | Matchbook 60.00
    comment: Lady Vega Allen has tailed off through her last four runs, from a win four starts back to a third, then a fourth last time out, and she returns after 631 days off while carrying 156 lb. She has run over today's trip and the yard is in form, but rust and the big weight hold her back.
    DATA: model 8.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 138, 6 lb above field average; Trainer 30% wins (28/92), last 14 days
    DATA against: Carries 6 lb more than average; Returns from a 631-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 3:33 Sandown | race_id rac_32306668446 | Betfair Exchange London National Handicap Steeple Chase (GBB Race)
Chase | Class 2 | 3m4f146y | going Good To Soft | Turf | 9 runners | rating band 0-145 | age 5yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Tanganyika (hrs_24568712) | 8yo G | 158lb | OR 134 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/19) | headgear - | wind surgery | last run 343 days | form 2/5PP- | MARKET 18.6% | 09:00 median 4.50 | Matchbook 5.40 | CHECK (skip line 4.27)
    comment: Tanganyika returns after 343 days off, having been pulled up in each of his last two outings, though a second and a fifth before those show some ability.
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 134, 5 lb above field average
    DATA against: Carries 5 lb more than average; Returns from a 343-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Kitty's Light (hrs_19983964) | 10yo G | 149lb | OR 125 | draw 0 | jockey Gavin Sheehan | trainer Christian Williams (14d 0/18) | headgear t | last run 28 days | form P85/53 | MARKET 17.4% | 09:00 median 5.00 | Matchbook 5.50
    comment: The risk is that he's yet to win and carries 149 lb.
    DATA: model 10.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 4 May Fakenham Chase 24.2f Good 5/7; 7 Nov Kelso Chase 23.5f Good 3/4 fig 124
    DATA against: Trainer 0 wins from 18 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- Broomfields Cave (hrs_27794137) | 9yo G | 146lb | OR 122 | draw 0 | jockey Bradley Harris(3) | trainer Neil Mulholland (14d 1/21) | headgear p | last run 24 days | form 1P13-2 | MARKET 16.8% | 09:00 median 5.00 | Matchbook 5.80
    comment: Carrying 146 lb for a yard going 1 from 21 recently, he has plenty to prove.
    DATA: model 18.5% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 1 Apr Wincanton Chase 25.1f Good 1/5; 24 Apr Chepstow Chase 26.2f Good 3/6; 11 Nov Bangor-on-Dee Chase 24f Good 2/5 fig 119
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 119, 6 lb below field average; Official rating 122, 7 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Rivers Corner (hrs_32709572) | 8yo G | 152lb | OR 128 | draw 0 | jockey Harry Cobden | trainer Joe Tizzard (14d 4/25) | headgear tb | wind surgery | last run 41 days | form 1P18-4 | MARKET 14.9% | 09:00 median 5.50 | Matchbook 6.80
    DATA: model 11.7% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 22 Mar Exeter Chase 30.7f Good 1/6; 6 Apr Plumpton Chase 28.5f Good 8/10; 25 Oct Market Rasen Chase 27.5f Good To Soft 4/4 fig 121
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 121, 4 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Marble Sands (hrs_22642018) | 10yo G | 168lb | OR 144 | draw 0 | jockey Nick Slatter(3) | trainer David Killahena & Graeme McPherson (14d 0/11) | headgear - | last run 29 days | form /12F-9 | MARKET 12.4% | 09:00 median 7.00 | Matchbook 7.80
    comment: The ninth last time and a fall before that are the reservation, while 168 lb is a hefty burden.
    DATA: model 15.3% | style Held up (led 8% of runs) | runs in data 3 | last 3: 11 Apr Aintree Chase 34.3f Good To Soft F/34; 19 Oct Pontefract Flat 18f Heavy 3/9 fig 76; 6 Nov Aintree Chase 25f Good To Soft 9/12 fig 139
    DATA for: Best recent form figure 139, 14 lb above field average; Official rating 144, 15 lb above field average
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 15 lb more than average; Fell or unseated in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Transmission (hrs_27697243) | 9yo G | 155lb | OR 131 | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 1/21) | headgear p | last run 35 days | form 137-50 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 13.00
    comment: Transmission has a win five starts back and a third four starts back, though he has since faded to a fifth, a seventh and an unplaced run last time, and has run over today's trip.
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 25 Apr Sandown Chase 28.7f Good 7/11; 17 Oct Market Rasen Hurdle 23f Good 5/5; 31 Oct Ascot Chase 24f Good 10/10
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -6.7% vs that field (faded)
- Neo King (hrs_32568697) | 8yo G | 142lb | OR 117 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/17) | headgear p | last run 42 days | form 613P-P | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.00
    comment: Neo King has been pulled up in his last two starts, which makes him hard to fancy after 42 days off, though he won four starts back and was a third three starts back.
    DATA: model 10.4% | style Held up (led 4% of runs) | runs in data 4 | last 3: 14 Feb Haydock Chase 28.4f Good To Soft 3/11; 14 Mar Uttoxeter Chase 34f Soft PU/16; 24 Oct Cheltenham Chase 25f Good To Soft PU/9
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Official rating 117, 12 lb below field average; Pulled up in 2 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Jachar (hrs_34623218) | 7yo G | 154lb | OR 130 | draw 0 | jockey Jonathan Burke | trainer Christian Williams (14d 0/18) | headgear - | last run 248 days | form 1P4P7- | MARKET 3.7% | 09:00 median 23.00 | Matchbook 26.00
    comment: Lightly raced and unexposed, Jachar won five starts back but has since managed a fourth three starts back, then a seventh last time out, with two pulled-up efforts in between. He returns after 248 days off, carrying 154 lb, and could still have improvement to come.
    DATA: model 9.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 18 runs, last 14 days; Returns from a 248-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Mars Harper (hrs_22198981) | 10yo G | 153lb | OR 129 | draw 0 | jockey Tabitha Worsley | trainer Sarah Humphrey (14d 0/2) | headgear tp | last run 41 days | form 06-264 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 75.00
    comment: The risk is that he is yet to win in his last five starts and carries 153 lb.
    DATA: model 6.9% | style Held up (led 3% of runs) | runs in data 4 | last 3: 4 May Fakenham Chase 24.2f Good 2/7; 23 May Bangor-on-Dee Chase 24.1f Good 6/7; 25 Oct Market Rasen Chase 21.5f Good To Soft 4/5 fig 123
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
