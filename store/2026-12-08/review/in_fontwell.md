# Card review packet: Fontwell, 2026-12-08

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
{"meeting": "fontwell", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:45 Fontwell | race_id rac_32306891201 | KSR Lighting, The Ultimate Lighting Solutions Conditional Jockeys' Handicap Steeple Chase (Fontwell Chase Series Qualifier) (GBB Race)
Chase | Class 4 | 2m3f104y | going Good To Soft | Turf | 7 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - It's Easy is the only habitual front-runner and may be allowed an easy lead.
- Just Call Me Buzz (hrs_59895675) | 5yo G | 162lb | OR 103 | draw 0 | jockey Toby McCain-Mitchell | trainer Ben Clarke (14d 1/8) | headgear - | last run 23 days | form 53-243 | MARKET 24.9% | 09:00 median 3.50 | Matchbook 3.85 | CHECK (skip line 3.32)
    comment: Just Call Me Buzz is winless in his last five, though a third last time out and a second three starts back show he is consistent, and he has run on today's going.
    DATA: model 19.9% | style Midfield (led 8% of runs) | runs in data 5 | last 3: 22 May Worcester Hurdle 16f Good 2/9; 11 Jun Worcester Hurdle 16f Good 4/8; 15 Nov Fontwell Chase 21.5f Soft 3/9 fig 101
    DATA for: Good recent finishing positions
- Koenigsstern (hrs_21994840) | 9yo G | 160lb | OR 101 | draw 0 | jockey Benjamin Macey | trainer Nick Gifford (14d 2/4) | headgear - | last run 32 days | form 5F22-2 | MARKET 22.9% | 09:00 median 3.75 | Matchbook 4.20
    comment: The one risk is that he's yet to win, and 160 lb is a hefty burden to carry.
    DATA: model 16.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 23 Feb Plumpton Chase 19.8f Soft 2/5; 27 Mar Fontwell Chase 19.5f Good To Soft 2/8; 6 Nov Fontwell Chase 19.5f Good To Soft 2/6 fig 99
    DATA for: Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Aged 9, older than most of this field
- Kalif d'Airy (hrs_38792537) | 6yo G | 168lb | OR 109 | draw 0 | jockey Cian Murphy(10) | trainer Jamie Moore & Josh Moore (14d 7/30) | headgear tp | last run 30 days | form /144-6 | MARKET 17.6% | 09:00 median 5.00 | Matchbook 5.50
    comment: Kalif d'Airy has run over today's trip and going before, and he showed he can win when successful four starts back, with a fourth and another fourth since.
    DATA: model 14.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 1 Jan Windsor Chase 20.2f Good 4/7; 8 Nov Sandown Hurdle 20f Good To Soft 6/8
    DATA for: Official rating 109, 7 lb above field average; Trainer 23% wins (7/30), last 14 days
    DATA against: Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Romany King (hrs_47621028) | 7yo G | 157lb | OR 98 | draw 0 | jockey Daire McConville(3) | trainer Charlie Longsdon (14d 5/10) | headgear h | last run 291 days | form /0403- | MARKET 10.4% | 09:00 median 8.50 | Matchbook 9.40
    comment: Romany King returns from 291 days off, a big ask for a gelding who is winless in his last four, though a third last time out and prior experience over today's trip and going count in his favour.
    DATA: model 13.4% | style Unknown | runs in data 1 | last 3: 20 Feb Warwick Hurdle 19f Soft 3/6
    DATA for: Trainer 50% wins (5/10), last 14 days
    DATA against: Returns from a 291-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Maccarellu (hrs_41814017) | 6yo G | 160lb | OR 101 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/21) | headgear - | last run 23 days | form /366-6 | MARKET 9.5% | 09:00 median 9.00 | Matchbook 10.50
    comment: Maccarellu has run over today's trip and going, and a third four starts back sits behind three sixths, though he returns fresh after 23 days.
    DATA: model 8.5% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 4 Apr Carlisle Hurdle 19.3f Good 6/10; 15 Nov Fontwell Hurdle 17.5f Good To Soft 6/8
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Killarney (hrs_17394598816) | 6yo G | 153lb | OR 94 | draw 0 | jockey Fern O'Brien | trainer Chris Gordon (14d 4/18) | headgear - | last run 11 days | form 25-77 | MARKET 9.2% | 09:00 median 9.00 | Matchbook 11.00
    comment: Killarney is yet to win in his last four starts, though a second four runs back is the best of that form, and he has since finished fifth and then two sevenths. Back quickly after 11 days, he is lightly raced and open to improvement, carrying 153 lb off an official mark of 94.
    DATA: model 7.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 29 Oct Stratford Hurdle 16.5f Good To Soft 5/10; 15 Nov Fontwell Hurdle 17.5f Soft 7/13; 27 Nov Newbury Hurdle 16.5f Good To Soft 7/12
    DATA for: Trainer 22% wins (4/18), last 14 days; Carries 8 lb less than average
    DATA against: Official rating 94, 8 lb below field average; First run over fences in our data
- It's Easy (hrs_24467954) | 8yo M | 164lb | OR 105 | draw 0 | jockey Osian Radford(10) | trainer Mrs C. Williams (14d 1/27) | headgear - | last run 10 days | form 7P-23P | MARKET 5.5% | 09:00 median 15.00 | Matchbook 19.00
    comment: Back in quickly after being pulled up 10 days ago, she had been in the frame with a second three starts back and a third two starts back, and she has run over today's trip and going before. The main risk is a yard struggling at 1/27, plus a burden of 164 lb.
    DATA: model 19.6% | style Leader (led 54% of runs) | runs in data 5 | last 3: 21 Oct Fontwell Hurdle 19f Soft 2/6 fig 105; 29 Oct Ffos Las Hurdle 20f Heavy 3/6 fig 94; 28 Nov Bangor-on-Dee Chase 20.5f Good To Soft PU/7
    DATA for: Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs

## 1:15 Fontwell | race_id rac_32306893138 | Mercedes-Benz Of Chichester Juvenile Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m1f162y | going Good To Soft | Turf | 6 runners | rating band - | age 3yo
DATA pace: Lone leader - Accelereight is the only habitual front-runner and may be allowed an easy lead.
- Adix (hrs_64460340) | 3yo G | 161lb | OR - | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 4/18) | headgear - | last run 190 days | form 831 | MARKET 30.0% | 09:00 median 3.00 | Matchbook 3.25 | CHECK (skip line 2.85)
    comment: Adix won last time out, with a third two starts back and an eighth three starts before that, so he looks unexposed and open to improvement, though he returns after a 190-day break and carries 161 lb.
    DATA: model 15.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (4/18), last 14 days
    DATA against: Returns from a 190-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Yo Soy (hrs_17396440754) | 3yo G | 154lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 7/33) | headgear - | last run 176 days | form - | MARKET 27.9% | 09:00 median 3.25 | Matchbook 3.45
    comment: Yo Soy is effectively unexposed, with no recorded form to go on, and he returns after 176 days off while carrying 154 lb. Lightly raced and open to improvement, he is one to learn about rather than judge.
    DATA: model 14.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (7/33), last 14 days
    DATA against: Returns from a 176-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Electrical (hrs_54337423) | 3yo G | 154lb | OR - | draw 0 | jockey Jonathan Burke | trainer Brian Toomey (14d 0/2) | headgear - | last run 24 days | form 6 | MARKET 22.5% | 09:00 median 4.00 | Matchbook 4.30
    comment: Electrical returns after 24 days, a sensible gap, having finished sixth last time out, and he is yet to win in recent form.
    DATA: model 19.2% | style Midfield (led 29% of runs) | runs in data 8 | last 3: 5 Oct Wolverhampton Flat 12.2f Standard 8/11; 28 Oct Nottingham Flat 10f Soft 1/15 fig 72; 14 Nov Cheltenham Hurdle 16.5f Good 6/8 fig 94
    DATA against: Last-run finishing speed -3.6% vs that field (faded)
- Accelereight (hrs_55061972) | 3yo G | 154lb | OR - | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/26) | headgear - | last run 190 days | form - | MARKET 10.1% | 09:00 median 9.00 | Matchbook 9.60
    comment: Accelereight is effectively unexposed, with no recorded form to go on, so he's one to take on trust and could well have more to offer. He returns after 190 days off and carries 154 lb.
    DATA: model 27.5% | style Leader (led 54% of runs) | runs in data 3 | last 3: 30 Mar Navan Flat 10f Heavy 6/13; 8 May Ballinrobe Flat 9.6f Good To Yielding 2/13; 1 Jun Gowran Park Flat 9.5f Yielding 5/14
    DATA for: Pace: may get an uncontested lead
    DATA against: Returns from a 190-day break; First run over hurdles in our data
- Gypsy Beat (hrs_55851369) | 3yo G | 154lb | OR - | draw 0 | jockey Ben Jones | trainer Philip Hobbs & Johnson White (14d 3/22) | headgear - | last run 190 days | form 7P | MARKET 8.4% | 09:00 median 10.00 | Matchbook 12.00
    comment: Lightly raced and unexposed, Gypsy Beat was pulled up last time out and a seventh two starts back, so he's yet to win in recent form. He returns after 190 days off carrying 154 lb, with scope for improvement on this limited evidence.
    DATA: model 14.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 190-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Kiss For An Angel (hrs_54242657) | 3yo G | 154lb | OR - | draw 0 | jockey Marc Goldstein | trainer Simon Hodgson (14d 0/3) | headgear t (1st time) | last run 15 days | form 9 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 140.00
    comment: Lightly raced and unexposed, Kiss For An Angel was beaten into ninth on his latest outing just 15 days ago, so he's yet to win in recent form. He carries 154 lb and, with so little on his card, may well have more to offer.
    DATA: model 8.6% | style Held up (led 8% of runs) | runs in data 5 | last 3: 21 Jun Pontefract Flat 8f Good 7/7; 19 Oct Southwell (AW) Flat 8f Standard 13/14 fig 36; 23 Nov Kempton Hurdle 16f Good 9/10
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions

## 1:45 Fontwell | race_id rac_32306895075 | Blue Bell Inn Stewards Racing Club Mares' Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m3f29y | going Good To Soft | Turf | 12 runners | rating band - | age 4yo+
DATA pace: Lone leader - Storm Cracker is the only habitual front-runner and may be allowed an easy lead.
- Rosie Mahler (hrs_40553856) | 6yo M | 154lb | OR 110 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/26) | headgear - | last run 40 days | form 2-2 | MARKET 50.1% | 09:00 median 1.67 | Matchbook 1.82
    DATA: model 24.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Stratford Hurdle 22f Good To Soft 2/9 fig 107
    DATA for: Best recent form figure 107, 8 lb above field average; Last-run finishing speed +7.2% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Bansha Blue (hrs_17396524194) | 5yo M | 154lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 7/33) | headgear - | last run 303 days | form U1- | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (7/33), last 14 days
    DATA against: Returns from a 303-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Yeld To Call (hrs_48082692) | 5yo M | 154lb | OR 99 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 1/6) | headgear t | last run 31 days | form P5-256 | MARKET 15.1% | 09:00 median 4.50 | Matchbook 7.40
    DATA: model 24.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 18 Sep Newton Abbot Hurdle 16.8f Good 2/7; 7 Oct Worcester Hurdle 16f Good 5/12; 7 Nov Uttoxeter Hurdle 20f Good 6/9 fig 92
    DATA against: Best recent form figure 92, 7 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Storm Cracker (hrs_59710875) | 4yo F | 154lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Clarke (14d 1/8) | headgear - | last run 41 days | form 92-3 | MARKET 7.1% | 09:00 median 11.00 | Matchbook 14.00
    DATA: model 10.1% | style Leader (led 72% of runs) | runs in data 2 | last 3: 22 Feb Hereford NH Flat 16.2f Soft 2/10; 28 Oct Newton Abbot NH Flat 17f Good To Soft 3/7 fig 97
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Gowitdflow (hrs_51558059) | 5yo M | 154lb | OR - | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 4/23) | headgear - | last run 370 days | form 1/7- | MARKET 5.9% | 09:00 median 12.00 | Matchbook 18.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 370-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Blue Eyed Girl (hrs_412653108) | 6yo M | 154lb | OR - | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 4/18) | headgear - | last run 756 days | form 0416/ | MARKET 1.8% | 09:00 median 41.00 | Matchbook 65.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (4/18), last 14 days
    DATA against: Returns from a 756-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lisbane (hrs_17396633709) | 5yo M | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Richard Rowe (14d 0/1) | headgear - | last run 304 days | form 1- | MARKET 1.3% | 09:00 median 51.00 | Matchbook 130.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 304-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Sky Blue Ribbon (hrs_57470049) | 5yo M | 154lb | OR - | draw 0 | jockey Jack Tudor | trainer Neil Mulholland (14d 2/33) | headgear - | last run 54 days | form 2P-453 | MARKET 1.0% | 09:00 median 76.00 | Matchbook 120.00
    DATA: model 2.4% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 24 May Fontwell NH Flat 17.7f Good 4/6; 24 Sep Perth Hurdle 20.2f Good 5/5; 15 Oct Fontwell Hurdle 17.5f Good To Soft 3/6 fig 101
- Well This Won't Do (hrs_52236100) | 5yo M | 154lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Andy Irvine (14d 0/3) | headgear - | last run 63 days | form 1PP-93 | MARKET 1.0% | 09:00 median 81.00 | Matchbook 130.00
    DATA: model 4.7% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 15 May Aintree NH Flat 16.9f Good 9/14; 6 Oct Huntingdon Hurdle 19.6f Good 3/5
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Winding Lake (hrs_17394838706) | 5yo M | 154lb | OR - | draw 0 | jockey James Best | trainer Harriet Dickin (14d 1/3) | headgear t (1st time) | last run 16 days | form 31-244 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 290.00
    DATA: model 1.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 3 Nov Warwick Hurdle 19f Good 4/6; 22 Nov Exeter Hurdle 23f Good 4/5
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Safari (hrs_61842060) | 6yo M | 154lb | OR - | draw 0 | jockey Tabitha Worsley | trainer Nick Gifford (14d 2/4) | headgear - | last run 19 days | form 4-8 | MARKET 0.6% | 09:00 median 126.00 | Matchbook 290.00
    DATA: model 9.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 20 Feb Warwick NH Flat 16f Soft 4/8; 19 Nov Warwick Hurdle 19f Soft 8/10
    DATA against: Last-run finishing speed -13.7% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Days of Joy (hrs_17393184508) | 4yo F | 154lb | OR - | draw 0 | jockey Richie McLernon | trainer Neil Mulholland (14d 2/33) | headgear - | last run 11 days | form 43-P7 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 400.00
    DATA: model 3.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 3 Oct Fontwell Hurdle 17.7f Good PU/11; 27 Nov Newbury Hurdle 16.5f Good To Soft 7/11
    DATA against: Last-run finishing speed -4.6% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs

## 2:17 Fontwell | race_id rac_32306897012 | Last Drop Of Red - A Racing Thriller Handicap Hurdle Race
Hurdle | Class 5 | 2m5f164y | going Good To Soft | Turf | 8 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Lightonthewing is the only habitual front-runner and may be allowed an easy lead.
- Hillwalk (hrs_40647250) | 6yo G | 165lb | OR 95 | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 2/33) | headgear - | last run 241 days | form /3472- | MARKET 42.0% | 09:00 median 2.00 | Matchbook 2.22
    comment: The risk is a 241-day absence, with 165 lb to carry.
    DATA: model 22.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 2 Feb Kempton Hurdle 21f Good To Soft 7/15; 11 Apr Chepstow Hurdle 19.5f Good To Soft 2/13
    DATA for: Official rating 95, 6 lb above field average; Last-run finishing speed +6.0% vs that field (finished strongly)
    DATA against: Carries 6 lb more than average; Returns from a 241-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- County Champs (hrs_39978197) | 7yo G | 161lb | OR 91 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 4/18) | headgear p | last run 23 days | form -PF22U | MARKET 24.3% | 09:00 median 3.50 | Matchbook 3.80
    comment: County Champs has twice finished second in his last five, a pair of seconds two and three starts back, but he unseated last time out and is winless in that spell. He has run over today's trip and going, yet 161 lb and a patchy jumping record temper the appeal.
    DATA: model 17.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 3 Oct Fontwell Hurdle 19.1f Good 2/9; 21 Oct Fontwell Hurdle 21.5f Soft 2/7 fig 91; 15 Nov Fontwell Hurdle 21.5f Soft UR/8
    DATA for: Best recent form figure 91, 8 lb above field average; Trainer 22% wins (4/18), last 14 days
    DATA against: Fell or unseated in 2 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Shengai Enki (hrs_34153553) | 7yo G | 160lb | OR 90 | draw 0 | jockey Isabelle Ryder(5) | trainer Barry Brennan (14d 0/4) | headgear b (1st time) | last run 12 days | form 5-P856 | MARKET 10.3% | 09:00 median 7.50 | Matchbook 10.00
    comment: Carrying 160 lb off an official 90 is his one reservation.
    DATA: model 11.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 11 Oct Chepstow Hurdle 23.6f Good To Soft 8/12; 26 Oct Hereford Hurdle 25.5f Good To Firm 5/8 fig 87; 26 Nov Lingfield Hurdle 23f Good 6/7 fig 83
    DATA for: First-time headgear
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Mutley Crew (hrs_42163247) | 10yo M | 160lb | OR 90 | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/10) | headgear - | last run 32 days | form 121F-6 | MARKET 7.6% | 09:00 median 10.00 | Matchbook 14.00
    comment: Mutley Crew was only sixth last time out and fell two starts back, so she is hard to fancy, though she won three starts back and five starts back, has run over today's trip and going, and has had 32 days to recover.
    DATA: model 12.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 29 Jan Wincanton Chase 20.2f Heavy 1/7; 14 Feb Wincanton Chase 20.2f Heavy F/7; 6 Nov Fontwell Chase 19.5f Good To Soft 6/6
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -6.4% vs that field (faded); Fell or unseated in 1 of its last 3 jumps runs; First run over hurdles in our data
- Lightonthewing (hrs_20550033) | 11yo G | 161lb | OR 91 | draw 0 | jockey Ciaran O'Shea(7) | trainer Susan Gardner (14d 1/5) | headgear - | last run 238 days | form U215P- | MARKET 6.2% | 09:00 median 12.00 | Matchbook 18.50
    comment: Pulled up last time out and absent for 238 days, Lightonthewing is hard to fancy, with a fifth two starts back following a win three starts back.
    DATA: model 16.4% | style Leader (led 23% of runs) | runs in data 5 | last 3: 6 Mar Exeter Chase 24.2f Good To Soft 1/9; 26 Mar Chepstow Chase 30.6f Good To Soft 5/9; 14 Apr Newton Abbot Hurdle 26.5f Good PU/6
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Returns from a 238-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- No Rematch (hrs_13787592) | 12yo G | 149lb | OR 79 | draw 0 | jockey Miss Imogen Mathias(7) | trainer Samuel Drinkwater (14d 0/4) | headgear t | last run 197 days | form 8473-9 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 21.00
    comment: In his favour, he has run over today's trip and going, and a third two starts back is his best recent effort.
    DATA: model 9.9% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 26 Mar Chepstow Hurdle 23.6f Good To Soft 7/15; 22 Apr Perth Hurdle 23.9f Good 3/10; 25 May Cartmel Hurdle 22.1f Good 9/10
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 79, 10 lb below field average; Last-run finishing speed -3.1% vs that field (faded); Returns from a 197-day break; Aged 12, older than most of this field
- Walkinthecotswolds (hrs_35081298) | 7yo M | 157lb | OR 87 | draw 0 | jockey James Best | trainer Harriet Dickin (14d 1/3) | headgear - | wind surgery | last run 199 days | form PP7P-P | MARKET 3.1% | 09:00 median 26.00 | Matchbook 38.00
    comment: The main risk is 199 days off after four pulled-up efforts in her last five starts, under 157 lb.
    DATA: model 6.8% | style Unknown | runs in data 3 | last 3: 20 Jan Leicester Hurdle 20.5f Heavy 7/11; 24 Feb Leicester Chase 20.1f Soft PU/5; 23 May Cartmel Chase 21.2f Good PU/12
    DATA against: Poor recent finishing positions; Returns from a 199-day break; Pulled up in 2 of its last 3 jumps runs
- Brave Jen (hrs_32653530) | 8yo M | 156lb | OR 86 | draw 0 | jockey Tom Cannon | trainer Cynthia Woods (14d 0/0) | headgear tp | last run 35 days | form 5/5-98 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 85.00
    comment: Brave Jen is winless in her last four, finishing eighth last time out, with a ninth two starts back, though she has run over today's trip and going before.
    DATA: model 3.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 15 Oct Fontwell Hurdle 17.5f Good To Soft 9/9; 3 Nov Lingfield Hurdle 19.5f Good 8/9 fig 72
    DATA against: Best recent form figure 72, 11 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Last-run finishing speed -4.6% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on

## 2:52 Fontwell | race_id rac_32306898949 | KSR Lighting Novices' Handicap Steeple Chase
Chase | Class 5 | 2m5f135y | going Good To Soft | Turf | 7 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Atlantic Power is the only habitual front-runner and may be allowed an easy lead.
- Hello Fortune (hrs_47620944) | 6yo G | 165lb | OR 93 | draw 0 | jockey Tom Cannon | trainer Nick Gifford (14d 2/4) | headgear - | last run 35 days | form 2940-5 | MARKET 25.9% | 09:00 median 3.25 | Matchbook 3.80 | CHECK (skip line 3.09)
    DATA: model 11.8% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 5 Feb Lingfield Hurdle 16f Heavy 4/10; 25 Feb Wincanton Hurdle 19.8f Good To Soft 12/15; 3 Nov Lingfield Chase 20f Good 5/7 fig 80
    DATA for: Official rating 93, 6 lb above field average
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -3.2% vs that field (faded); Carries 6 lb more than average
- My Own Lovely Lee (hrs_49757841) | 6yo G | 168lb | OR 96 | draw 0 | jockey Ben Jones | trainer Philip Hobbs & Johnson White (14d 3/22) | headgear b | last run 32 days | form 754-P3 | MARKET 19.9% | 09:00 median 4.33 | Matchbook 4.90
    comment: Third last time out and fresh after 32 days, My Own Lovely Lee has run over today's trip and going before, and his 102 rating tops this field of seven; he is yet to win in recent starts, though, and 168 lb is a hefty burden.
    DATA: model 11.5% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 14 Apr Newton Abbot Hurdle 26.5f Good 4/6; 14 Oct Ffos Las Chase 23.8f Good To Soft PU/10; 6 Nov Fontwell Chase 26f Good To Soft 3/6 fig 93
    DATA for: Best recent form figure 93, 11 lb above field average; Official rating 96, 9 lb above field average
    DATA against: Carries 9 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Good For You (hrs_47313791) | 5yo G | 158lb | OR 86 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 1/6) | headgear - | last run 55 days | form 6P6-75 | MARKET 15.7% | 09:00 median 5.50 | Matchbook 6.20
    comment: The risk is a winless recent run and 55 days off.
    DATA: model 9.9% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 16 Apr Hereford Hurdle 16.2f Good 6/13; 25 Sep Worcester Chase 16.5f Good 7/9; 14 Oct Ffos Las Chase 23.8f Good To Soft 5/10
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Storming Nelson (hrs_34571383) | 7yo G | 158lb | OR 86 | draw 0 | jockey Lucy Gardner | trainer Susan Gardner (14d 1/5) | headgear - | last run 266 days | form 52355- | MARKET 14.4% | 09:00 median 6.00 | Matchbook 6.80
    comment: Storming Nelson has been consistent, with a second and a third among his last five and two fifths most recently, and he has run over today's trip and going before.
    DATA: model 15.2% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 20 Feb Ffos Las Chase 16f Heavy 3/5; 6 Mar Exeter Chase 19.2f Good To Soft 5/11; 17 Mar Exeter Chase 24.2f Good To Soft 5/11
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Last-run finishing speed -7.6% vs that field (faded); Returns from a 266-day break
- Tom Taggle (hrs_39040337) | 6yo G | 155lb | OR 83 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/27) | headgear - | last run 36 days | form 374-33 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 9.80
    comment: Winless in his last five, Tom Taggle has been placed in three of them, including a third last time out, but he carries 155 lb after 36 days off and a yard managing just 1/27 lately.
    DATA: model 12.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 26 Mar Chepstow Chase 23.6f Good To Soft 4/10; 12 Oct Worcester Chase 20f Good 3/9; 2 Nov Plumpton Chase 25.5f Good 3/4 fig 74
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 74, 8 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Last-run finishing speed -2.1% vs that field (faded)
- My Boy Christy (hrs_48052375) | 6yo G | 160lb | OR 88 | draw 0 | jockey Richie McLernon | trainer Barry Brennan (14d 0/4) | headgear - | last run 203 days | form 572-23 | MARKET 7.5% | 09:00 median 12.00 | Matchbook 13.00
    comment: My Boy Christy arrives with a third last time out, plus a second two starts back and another second three starts back, yet he is winless in his last five and returns after 203 days off. He has run on today's going, but 160 lb is a hefty burden.
    DATA: model 26.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 13 Apr Hexham Hurdle 20.1f Good 2/9; 2 May Hexham Hurdle 23.3f Good 2/15; 19 May Hexham Hurdle 23.3f Good 3/11
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 203-day break; First run over fences in our data
- Atlantic Power (hrs_39568431) | 6yo G | 149lb | OR 77 | draw 0 | jockey Harry Kimber | trainer Richenda Ford (14d 0/0) | headgear - | last run 240 days | form 721PP- | MARKET 6.8% | 09:00 median 13.00 | Matchbook 14.00
    comment: Pulled up in his last two starts and absent for 240 days, Atlantic Power is hard to fancy, though he did win three starts back and has run over today's trip and going before.
    DATA: model 13.0% | style Leader (led 57% of runs) | runs in data 3 | last 3: 5 Feb Lingfield Hurdle 23f Heavy 1/5; 22 Feb Fontwell Hurdle 21.7f Heavy PU/7; 12 Apr Ffos Las Hurdle 23.9f Good To Soft PU/14
    DATA for: Has won at this trip or further; Carries 10 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 77, 10 lb below field average; Returns from a 240-day break; Pulled up in 2 of its last 3 jumps runs; First run over fences in our data

## 3:27 Fontwell | race_id rac_32306900886 | John And Maryanne Birch Memorial Handicap Hurdle Race
Hurdle | Class 5 | 2m1f162y | going Good To Soft | Turf | 12 runners | rating band 0-100 | age 3yo+
DATA pace: Even - Two likely leaders (This Sway, Tommy Dillion). A fair, even gallop is most likely.
- Chosen Hero (hrs_30016189) | 8yo M | 154lb | OR 85 | draw 0 | jockey Jonathan Burke | trainer James Owen (14d 4/38) | headgear - | last run 17 days | form PPP-15 | MARKET 17.6% | 09:00 median 4.50 | Matchbook 5.10 | CHECK (skip line 4.27)
    comment: Chosen Hero arrives fit after 17 days, having won two starts back before a fifth last time out, and she has run over today's trip and on this going.
    DATA: model 14.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 20 Apr Kelso Hurdle 18.1f Good PU/9; 3 Nov Lingfield Hurdle 16f Good 1/9 fig 86; 21 Nov Huntingdon Chase 20f Good 5/9
    DATA against: Pulled up in 3 of its last 5 jumps runs
- Kotari (hrs_30175705) | 7yo G | 156lb | OR 87 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 7/30) | headgear p | last run 22 days | form /34-44 | MARKET 12.9% | 09:00 median 6.00 | Matchbook 7.20
    comment: Kotari has been consistent without breaking through, finishing fourth last time out, fourth two starts back, fourth three starts back and third four starts back, and he has run on today's going before.
    DATA: model 17.8% | style Held up (led 3% of runs) | runs in data 9 | last 3: 11 Oct Goodwood Flat 16f Good To Soft 5/12; 26 Oct Leicester Flat 12f Soft 3/13 fig 63; 16 Nov Plumpton Hurdle 16f Good To Soft 4/8 fig 82
    DATA for: Trainer 23% wins (7/30), last 14 days
    DATA against: Best recent form figure 82, 7 lb below field average
- I'm Wide Awake (hrs_53328436) | 6yo G | 167lb | OR 98 | draw 0 | jockey Sean Houlihan | trainer Susan Gardner (14d 1/5) | headgear - | last run 256 days | form 23763- | MARKET 12.7% | 09:00 median 6.00 | Matchbook 7.40
    DATA: model 6.4% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 13 Feb Chepstow Hurdle 16.1f Soft 7/14; 17 Mar Exeter Hurdle 16.7f Good To Soft 6/14; 27 Mar Fontwell Hurdle 17.7f Good To Soft 3/8
    DATA for: Official rating 98, 11 lb above field average; Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +4.4% vs that field (finished strongly)
    DATA against: Carries 11 lb more than average; Returns from a 256-day break
- Exactly Right (hrs_47869122) | 4yo G | 168lb | OR 99 | draw 0 | jockey Harriet Tucker(7) | trainer Neil Mulholland (14d 2/33) | headgear - | last run 29 days | form 4433-3 | MARKET 11.8% | 09:00 median 7.00 | Matchbook 7.40
    comment: Exactly Right is consistent, with a third last time out, a third two starts back and another third three starts back, yet he is winless in his last five and carries 168 lb off a mark of 99.
    DATA: model 5.2% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 1 Oct Salisbury Flat 9.9f Soft 11/11; 9 Nov Stratford Hurdle 18.5f Good To Soft 3/7 fig 99
    DATA for: Best recent form figure 99, 10 lb above field average; Official rating 99, 12 lb above field average
    DATA against: Carries 12 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Master Dunraven (hrs_34746460) | 6yo G | 148lb | OR 79 | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 2/33) | headgear p | last run 174 days | form 7036-7 | MARKET 9.9% | 09:00 median 7.50 | Matchbook 9.60
    comment: Master Dunraven is winless in his last five, with a seventh last time out and a long 174 days off since, so he is hard to fancy at 148 lb.
    DATA: model 10.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 26 Jan Plumpton Hurdle 15.9f Soft 3/7; 26 Feb Wetherby Hurdle 16f Soft 6/8; 17 Jun Worcester Hurdle 16f Good 7/8
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 79, 8 lb below field average; Returns from a 174-day break
- Clear Storm (hrs_37932335) | 5yo M | 163lb | OR 94 | draw 0 | jockey Jack Tudor | trainer Neil Mulholland (14d 2/33) | headgear tp | last run 368 days | form 3F213- | MARKET 7.5% | 09:00 median 9.25 | Matchbook 13.00
    comment: Clear Storm showed solid recent form with a third last time out, a winner two starts back, and a second three starts back, and she has run over today's trip and going.
    DATA: model 6.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 94, 7 lb above field average
    DATA against: Carries 7 lb more than average; Returns from a 368-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Flimsy Nosebag (hrs_39040302) | 6yo G | 161lb | OR 92 | draw 0 | jockey Tom Cannon | trainer Nick Gifford (14d 2/4) | headgear - | last run 576 days | form P93/4- | MARKET 7.2% | 09:00 median 11.00 | Matchbook 13.50
    comment: The big risk is fitness, as he returns after 576 days off and carries 161 lb.
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 576-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- This Sway (hrs_53328443) | 5yo G | 163lb | OR 94 | draw 0 | jockey Sean Clarke(7) | trainer Max Comley (14d 0/10) | headgear p | last run 26 days | form 43-22F | MARKET 6.8% | 09:00 median 12.00 | Matchbook 13.00
    comment: This Sway fell last time out, but before that he was a second two starts back, another second three starts back and a third four starts back, so he's yet to win without being far away. He has run over today's trip and going, though 163 lb off a mark of 94 is a hefty burden.
    DATA: model 11.5% | style Leader (led 23% of runs) | runs in data 8 | last 3: 5 May Ffos Las Hurdle 20f Good 2/10; 2 Jun Southwell Hurdle 20.4f Good 2/6; 12 Nov Market Rasen Hurdle 20.5f Good To Soft F/6
    DATA for: Official rating 94, 7 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 7 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Tommy Dillion (hrs_21453950) | 10yo G | 150lb | OR 81 | draw 0 | jockey Tabitha Worsley | trainer Richard Rowe (14d 0/1) | headgear - | last run 244 days | form 21431- | MARKET 5.1% | 09:00 median 15.00 | Matchbook 19.50
    comment: Won last time out and has two wins in his last five starts, but 244 days off is a big concern, and 150 lb is a hefty burden for an official mark of 81.
    DATA: model 8.7% | style Leader (led 63% of runs) | runs in data 4 | last 3: 22 Feb Fontwell Hurdle 21.7f Heavy 4/7; 27 Mar Fontwell Hurdle 17.7f Good To Soft 3/7; 8 Apr Fontwell Hurdle 17.7f Good To Soft 1/5
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 81, 6 lb below field average; Returns from a 244-day break; Aged 10, older than most of this field
- Pacman (hrs_58900443) | 5yo G | 147lb | OR 78 | draw 0 | jockey Harry Kimber | trainer Harriet Brown (14d 0/2) | headgear - | last run 331 days | form 609- | MARKET 4.5% | 09:00 median 19.00 | Matchbook 19.50
    comment: Lightly raced and yet to win, Pacman returns after 331 days off following a ninth last time out, an unplaced run two starts back and a sixth three starts back. He's unexposed, so there could be improvement, though he carries 147 lb off an official mark of 78.
    DATA: model 1.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Jan Fontwell Hurdle 19.1f Soft 9/12
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 78, 9 lb below field average; Returns from a 331-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Ironed Out (hrs_41782328) | 6yo M | 155lb | OR 86 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/27) | headgear - | last run 611 days | form 02177/ | MARKET 2.3% | 09:00 median 34.00 | Matchbook 46.00
    comment: Ironed Out is hard to fancy after a 611-day absence, with two sevenths in her last two outings and a stable going 1 from 27 lately, and she carries 155 lb off an official mark of 86. On the plus side, she won three starts back, finished second four starts back, and has run on today's going before.
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 611-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lake's Aventurine (hrs_40075588) | 7yo M | 145lb | OR 76 | draw 0 | jockey James Best | trainer Harriet Dickin (14d 1/3) | headgear - | last run 550 days | form 75/1P- | MARKET 1.6% | 09:00 median 41.00 | Matchbook 90.00
    comment: Pulled up last time out and absent for 550 days, she is hard to fancy, though she did win two starts back and has run on today's going before.
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 76, 11 lb below field average; Returns from a 550-day break; Lightly raced: 0 runs in our data, so the model has little to go on
