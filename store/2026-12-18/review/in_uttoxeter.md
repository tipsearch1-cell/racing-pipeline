# Card review packet: Uttoxeter, 2026-12-18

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
{"meeting": "uttoxeter", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:35 Uttoxeter | race_id rac_32307941055 | QuinnBet Daily Free Bet Mares' Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m6f45y | going Soft | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Lone leader - Rainbow Tara is the only habitual front-runner and may be allowed an easy lead.
- Largy Force (hrs_29816430) | 8yo M | 154lb | OR 122 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 6/36) | headgear - | last run 29 days | form 212-12 | MARKET 43.3% | 09:00 median 2.00 | Matchbook 2.18
    DATA: model 43.9% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 28 Mar Uttoxeter Chase 24f Good To Soft 2/10; 14 May Perth Chase 23.8f Good To Soft 1/6; 19 Nov Warwick Hurdle 19f Soft 2/10 fig 109
    DATA for: Best recent form figure 109, 6 lb above field average; Last-run finishing speed +7.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Rainbow Tara (hrs_51897545) | 6yo M | 161lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/93) | headgear - | last run 22 days | form /25-91 | MARKET 25.4% | 09:00 median 3.25 | Matchbook 3.85
    DATA: model 9.6% | style Leader (led 54% of runs) | runs in data 3 | last 3: 3 Mar Newcastle NH Flat 16.9f Good To Soft 5/7; 1 Nov Worcester Hurdle 16f Good To Soft 9/16 fig 88; 26 Nov Lingfield Hurdle 19.5f Good 1/9 fig 112
    DATA for: Best recent form figure 112, 9 lb above field average; Last-run finishing speed +6.4% vs that field (finished strongly); Pace: may get an uncontested lead
- Malina Road (hrs_49577815) | 6yo M | 154lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 7/31) | headgear - | last run 34 days | form /113-4 | MARKET 18.6% | 09:00 median 4.50 | Matchbook 5.20
    DATA: model 17.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 16 Jan Market Rasen NH Flat 16.6f Good To Soft 1/9; 28 Feb Newbury NH Flat 16.3f Good To Soft 3/8; 14 Nov Uttoxeter Hurdle 20f Good 4/7 fig 101
    DATA for: Trainer 23% wins (7/31), last 14 days; Good recent finishing positions
- Millady (hrs_59862516) | 4yo F | 154lb | OR 102 | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 1/5) | headgear - | last run 34 days | form 0535-3 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 22.00
    DATA: model 4.7% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 25 Mar Hereford Hurdle 19.7f Good 3/10; 15 Apr Haydock Hurdle 21.2f Good 5/8; 14 Nov Uttoxeter Hurdle 20f Good 3/7 fig 106
    DATA for: Trainer 20% wins (1/5), last 14 days; Good recent finishing positions
- Espiritu Park (hrs_17395103628) | 5yo M | 154lb | OR - | draw 0 | jockey Lorcan Murtagh | trainer Harry Ryall (14d 1/2) | headgear - | last run 40 days | form P1-3 | MARKET 3.9% | 09:00 median 19.00 | Matchbook 30.00
    DATA: model 8.1% | style Unknown | runs in data 1 | last 3: 8 Nov Ffos Las Hurdle 20f Soft 3/9 fig 94
    DATA for: Last-run finishing speed +3.2% vs that field (finished strongly)
    DATA against: Best recent form figure 94, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Amber Dancer (hrs_17396040242) | 5yo M | 154lb | OR - | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/7) | headgear t | last run 22 days | form 2-3 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 4.3% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 26 Nov Lingfield Hurdle 19.5f Good 3/9 fig 96
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Best recent form figure 96, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Marvetta (hrs_62326425) | 5yo M | 154lb | OR - | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 3/27) | headgear - | last run 22 days | form 8-5 | MARKET 1.4% | 09:00 median 34.00 | Matchbook 200.00
    DATA: model 8.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 14 Mar Uttoxeter NH Flat 15.8f Soft 8/12; 26 Nov Lingfield Hurdle 19.5f Good 5/9
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Boombox Baby (hrs_38203179) | 7yo M | 154lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 2/18) | headgear - | last run 8 days | form 419/0 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 400.00
    DATA: model 2.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 10 Dec Warwick Hurdle 16f Good To Soft 13/16
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Madmoiselle Moss (hrs_57439214) | 6yo M | 154lb | OR - | draw 0 | jockey Oscar Palmer(5) | trainer Tracey Leeson (14d 0/0) | headgear h | last run 212 days | form 987-8 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 1.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Apr Fontwell Hurdle 21.7f Good 7/7; 20 May Warwick Hurdle 19f Good 8/8
    DATA against: Last-run finishing speed -9.6% vs that field (faded); Returns from a 212-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 12:05 Uttoxeter | race_id rac_32307942992 | Go Greener Energy Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f168y | going Soft | Turf | 14 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Sea The Day (hrs_57653547) | 5yo G | 161lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/93) | headgear - | last run 28 days | form 17-3 | MARKET 47.9% | 09:00 median 1.73 | Matchbook 1.88
    DATA: model 5.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Nov Chepstow Hurdle 16f Soft 3/14 fig 113
    DATA for: Best recent form figure 113, 9 lb above field average; Last-run finishing speed +11.7% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Red One (hrs_63840070) | 5yo G | 161lb | OR - | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 5/26) | headgear h (1st time) | last run 218 days | form 2 | MARKET 13.7% | 09:00 median 5.50 | Matchbook 7.00
    DATA: model 16.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 14 May Fontwell NH Flat 17.7f Good 2/12
    DATA for: Last-run finishing speed +8.6% vs that field (finished strongly); First-time headgear
    DATA against: Returns from a 218-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Big Win (hrs_54525520) | 4yo G | 161lb | OR - | draw 0 | jockey Sean Bowen | trainer James Owen (14d 7/36) | headgear p | last run 25 days | form 2 | MARKET 12.8% | 09:00 median 6.00 | Matchbook 7.60
    DATA: model 14.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 27 Jun Newcastle Flat 12.4f Standard To Slow 4/12; 12 Oct Yarmouth Flat 14.1f Good To Soft 2/11; 23 Nov Huntingdon Hurdle 16f Good 2/8 fig 113
    DATA for: Best recent form figure 113, 9 lb above field average; Good recent finishing positions
- Chinese Whispers (hrs_62326481) | 5yo G | 161lb | OR - | draw 0 | jockey Liam Harrison | trainer Emma Lavelle (14d 2/18) | headgear - | last run 46 days | form 3-2 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 12.6% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 8 Mar Warwick NH Flat 16f Good To Soft 3/10; 2 Nov Southwell NH Flat 16f Good 2/12 fig 106
    DATA for: Last-run finishing speed +6.6% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Keeptheflagflying (hrs_17395399840) | 4yo G | 161lb | OR - | draw 0 | jockey Harry Cobden | trainer Ben Pauling (14d 4/17) | headgear - | last run 22 days | form 3-3 | MARKET 6.4% | 09:00 median 12.00 | Matchbook 15.00
    DATA: model 4.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 26 Nov Market Rasen Hurdle 16.5f Good To Soft 3/8 fig 111
    DATA for: Best recent form figure 111, 7 lb above field average; Trainer 24% wins (4/17), last 14 days; Last-run finishing speed +3.0% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Dream On Max (hrs_17395794094) | 4yo G | 161lb | OR - | draw 0 | jockey Stan Sheppard | trainer Henry Daly (14d 1/11) | headgear - | last run 27 days | form 24 | MARKET 2.7% | 09:00 median 23.00 | Matchbook 48.00
    DATA: model 4.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Nov Huntingdon Hurdle 16f Good 4/13 fig 93
    DATA against: Best recent form figure 93, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Montevallo (hrs_17395280938) | 5yo G | 161lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 2/18) | headgear t (1st time) | last run 20 days | form 42-3 | MARKET 2.5% | 09:00 median 23.00 | Matchbook 48.00
    DATA: model 4.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 28 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 3/8 fig 97
    DATA for: Last-run finishing speed +5.4% vs that field (finished strongly); First-time headgear
    DATA against: Best recent form figure 97, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- My Dad Don (hrs_17397071769) | 4yo G | 161lb | OR - | draw 0 | jockey David Bass | trainer Kim Bailey & Mat Nicholls (14d 1/13) | headgear - | last run - days | form - | MARKET 1.8% | 09:00 median 34.00 | Matchbook 80.00
    DATA: model 7.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Justoneglance (hrs_17395676235) | 5yo G | 161lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 7/31) | headgear - | last run 11 days | form F4 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 100.00
    DATA: model 3.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 20 Nov Chepstow Hurdle 16f Soft F/13; 7 Dec Ffos Las Hurdle 16f Good To Soft 4/12 fig 93
    DATA for: Trainer 23% wins (7/31), last 14 days; Last-run finishing speed +3.2% vs that field (finished strongly)
    DATA against: Best recent form figure 93, 11 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Gettothebar (hrs_17394925275) | 4yo G | 161lb | OR - | draw 0 | jockey Ian Power | trainer Dan Skelton (14d 18/93) | headgear - | last run 24 days | form 04 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 420.00
    DATA: model 2.8% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft 10/14; 24 Nov Southwell Hurdle 16f Good 4/12 fig 103
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Vivere A Colori (hrs_17390807511) | 3yo F | 142lb | OR - | draw 0 | jockey Luke Scott(3) | trainer Jennie Candlish (14d 5/25) | headgear - | last run 91 days | form - | MARKET 0.6% | 09:00 median 101.00 | Matchbook 420.00
    DATA: model 2.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 2 Sep Navan Flat 10f Good 16/21; 18 Sep Dundalk Flat 10.7f Standard 5/11
    DATA for: Trainer 20% wins (5/25), last 14 days; Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Returns from a 91-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Chinook Run (hrs_17397070726) | 5yo G | 161lb | OR - | draw 0 | jockey Charlie Maggs | trainer David Dennis (14d 0/2) | headgear - | last run 33 days | form F34 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 470.00
    DATA: model 7.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Monkey Puzzler (hrs_17396850653) | 4yo F | 154lb | OR - | draw 0 | jockey Toby Wynne | trainer Sam Allwood (14d 2/3) | headgear - | last run - days | form - | MARKET 0.5% | 09:00 median 126.00 | Matchbook 390.00
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Queens Max (hrs_17397072812) | 5yo G | 161lb | OR - | draw 0 | jockey Lee Edwards | trainer Claire Dyson (14d 0/5) | headgear - | last run - days | form - | MARKET 0.5% | 09:00 median 151.00 | Matchbook 390.00
    DATA: model 7.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 12:35 Uttoxeter | race_id rac_32308285841 | Doncaster Mansion House Mares' Hurdle Race (Listed Race) (GBB Race)
Hurdle | Class 1 | 2m7f70y | going Soft | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Lone leader - Paggane is the only habitual front-runner and may be allowed an easy lead.
- Supreme Malinas (hrs_39827081) | 6yo M | 156lb | OR 132 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/93) | headgear - | last run 27 days | form /115-2 | MARKET 49.1% | 09:00 median 1.80 | Matchbook 1.97
    comment: Supreme Malinas bounces in off a second last time out, with a fifth before that and back-to-back wins three and four starts back, and she has run over today's trip and going before.
    DATA: model 15.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 7 Feb Warwick Hurdle 19f Heavy 5/9; 21 Nov Haydock Hurdle 24.5f Good 2/9 fig 130
    DATA for: Last-run finishing speed +5.3% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Jackie Hobbs (hrs_40352494) | 6yo M | 154lb | OR 130 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 2/18) | headgear p (1st time) | last run 25 days | form 4156-3 | MARKET 13.7% | 09:00 median 6.50 | Matchbook 7.00
    comment: Jackie Hobbs booked a third last time out, 25 days ago, and has a win four starts back on her CV, while she has run on today's going before.
    DATA: model 13.4% | style Held up (led 4% of runs) | runs in data 4 | last 3: 12 Mar Cheltenham Hurdle 16.8f Good 5/22; 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 6/11; 23 Nov Kempton Hurdle 21f Good 3/5 fig 131
    DATA for: First-time headgear
- Park Princess (hrs_37631853) | 6yo M | 156lb | OR 135 | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 1/16) | headgear t | last run 41 days | form 71P2-3 | MARKET 11.6% | 09:00 median 8.00 | Matchbook 8.20
    comment: Park Princess arrives in good heart, third last time out and a second two starts back, with a win four starts back, and she has run over today's trip and going before. Carrying 156 lb off 135 after 41 days off is the main risk.
    DATA: model 17.0% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 13 Mar Cheltenham Hurdle 24f Good To Soft PU/22; 18 Apr Bangor-on-Dee Hurdle 23.1f Good 2/5; 7 Nov Aintree Hurdle 24.5f Good To Soft 3/14 fig 132
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Lavida Adiva (hrs_35417116) | 7yo M | 158lb | OR 136 | draw 0 | jockey Brian Hughes | trainer Ruth Jefferson (14d 1/5) | headgear - | last run 21 days | form 327-27 | MARKET 8.7% | 09:00 median 10.00 | Matchbook 11.50
    comment: Lavida Adiva is yet to win in her last five starts but has been thereabouts, finishing second two starts back and again four starts back, and she's fresh enough after 21 days. She has run over today's trip and going, though a seventh last time out is the one reservation.
    DATA: model 9.9% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 11 Apr Aintree Hurdle 24.7f Good To Soft 7/11; 31 Oct Wetherby Hurdle 24f Good 2/3 fig 142; 27 Nov Newbury Hurdle 24.5f Good To Soft 7/8
    DATA for: Best recent form figure 142, 10 lb above field average; Trainer 20% wins (1/5), last 14 days
    DATA against: Last-run finishing speed -2.0% vs that field (faded)
- Game Colours (hrs_34361670) | 8yo M | 154lb | OR 126 | draw 0 | jockey Sean Bowen | trainer Ben Clarke (14d 1/11) | headgear - | last run 43 days | form 2101-4 | MARKET 7.4% | 09:00 median 12.00 | Matchbook 13.50
    comment: She has run over today's trip and going, but 154 lb is a big burden.
    DATA: model 12.7% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 7 Mar Sandown Hurdle 16f Soft 12/18; 18 Apr Ayr Hurdle 24.3f Heavy 1/9; 5 Nov Newbury Hurdle 24.5f Good To Soft 4/16 fig 125
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 125, 7 lb below field average; Official rating 126, 6 lb below field average
- Paggane (hrs_30486407) | 7yo M | 154lb | OR 139 | draw 0 | jockey Harry Cobden | trainer Faye Bramley (14d 0/10) | headgear - | last run 47 days | form 1135-3 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 15.00
    comment: The main risk is a 47-day layoff under 154 lb.
    DATA: model 15.3% | style Leader (led 38% of runs) | runs in data 3 | last 3: 5 Feb Huntingdon Chase 19.9f Soft 5/6; 23 Sep Goodwood Flat 14f Good 1/8; 1 Nov Carlisle Chase 20f Good 3/4 fig 133
    DATA for: Official rating 139, 7 lb above field average; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 10 runs, last 14 days; First run over hurdles in our data
- Molto Bene (hrs_38231319) | 7yo M | 154lb | OR 125 | draw 0 | jockey Lilly Pinchin | trainer Charlie Longsdon (14d 4/13) | headgear tp | last run 41 days | form 2222-4 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 38.00
    comment: Without a win in her last five, Molto Bene has finished second four times in that spell before a fourth last time out, and a 41-day break plus 154 lb makes her hard to fancy.
    DATA: model 15.7% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 6 Mar Leicester Chase 20.1f Good To Soft 2/5; 14 Apr Market Rasen Chase 21.4f Good 2/7; 7 Nov Uttoxeter Chase 24f Good 4/5
    DATA for: Trainer 31% wins (4/13), last 14 days; Good recent finishing positions
    DATA against: Official rating 125, 7 lb below field average; First run over hurdles in our data

## 1:05 Uttoxeter | race_id rac_32307944929 | Hinton Design & Build Up To Christmas Handicap Hurdle Race
Hurdle | Class 4 | 2m7f70y | going Soft | Turf | 15 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Circuit Breaker is the only habitual front-runner and may be allowed an easy lead.
- I Heard A Rumour (hrs_60492404) | 5yo M | 160lb | OR 102 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/93) | headgear - | last run 23 days | form 74-611 | MARKET 27.0% | 09:00 median 3.00 | Matchbook 3.35 | CHECK (skip line 2.85)
    DATA: model 17.1% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 7 Oct Worcester Hurdle 16f Good 6/10; 4 Nov Chepstow Hurdle 19.5f Good To Soft 1/16 fig 95; 25 Nov Wetherby Hurdle 24f Good 1/12 fig 97
    DATA for: Last-run finishing speed +4.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 97, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Presenting Milan (hrs_44264472) | 6yo G | 164lb | OR 106 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Robert Hawker (14d 0/1) | headgear - | last run 24 days | form 2/1-32 | MARKET 23.0% | 09:00 median 3.50 | Matchbook 3.95
    DATA: model 11.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 21 Oct Worcester Hurdle 20f Good To Soft 3/8 fig 105; 24 Nov Southwell Hurdle 20.5f Good 2/15 fig 103
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Dylans Moon (hrs_62170871) | 6yo G | 170lb | OR 112 | draw 0 | jockey Mr Zac Baker(3) | trainer Tom Ellis (14d 1/14) | headgear - | last run 25 days | form 3F-4 | MARKET 8.2% | 09:00 median 9.00 | Matchbook 12.00
    comment: Dylans Moon is winless in his last three, with a fourth last time out following a fall and a third three starts back, and he has run on today's going before.
    DATA: model 4.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 Mar Uttoxeter Hurdle 19.9f Soft 3/9; 21 Apr Ffos Las Hurdle 20f Good F/12; 23 Nov Bangor-on-Dee Hurdle 19.5f Good To Soft 4/14 fig 92
    DATA for: Official rating 112, 9 lb above field average; Last-run finishing speed +4.1% vs that field (finished strongly)
    DATA against: Best recent form figure 92, 10 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights); Carries 8 lb more than average; Fell or unseated in 1 of its last 3 jumps runs
- Staff Sergeant Len (hrs_38580605) | 6yo G | 157lb | OR 99 | draw 0 | jockey Bradley Harris(3) | trainer Neil Mulholland (14d 4/34) | headgear p | last run 273 days | form 63UP3- | MARKET 7.8% | 09:00 median 10.00 | Matchbook 12.00
    comment: Winless in his last five and off a 273-day break, Staff Sergeant Len is hard to fancy, with a pulled up and an unseated in that run. A third last time out and prior experience over today's trip and going count in his favour, but 157 lb is a big burden.
    DATA: model 5.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 15 Jan Ludlow Chase 23.8f Good To Soft PU/9; 20 Mar Newbury Hurdle 24.3f Good To Soft 3/14
    DATA for: Last-run finishing speed +6.7% vs that field (finished strongly)
    DATA against: Returns from a 273-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Getaway Theatre (hrs_34571516) | 8yo M | 165lb | OR 107 | draw 0 | jockey Charlie Hammond | trainer Stuart Edmunds (14d 0/5) | headgear tp | last run 40 days | form 2357-3 | MARKET 7.5% | 09:00 median 10.00 | Matchbook 13.00
    comment: Third last time out and a second five starts back show Getaway Theatre has ability, and she has run over today's trip and going, but she is yet to win in her last five and returns after 40 days off carrying 165 lb.
    DATA: model 7.3% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 26 Jan Plumpton Hurdle 25f Soft 5/5; 28 Mar Uttoxeter Hurdle 23.3f Good To Soft 7/11; 8 Nov Ffos Las Hurdle 24f Soft 3/11 fig 107
    DATA for: Best recent form figure 107, 4 lb above field average
- Longmoor (hrs_62779458) | 4yo G | 167lb | OR 110 | draw 0 | jockey Harry Cobden | trainer Joe Tizzard (14d 3/27) | headgear - | last run 22 days | form 34-61 | MARKET 7.2% | 09:00 median 10.00 | Matchbook 14.50
    comment: Longmoor arrives a winner last time out, a sixth two starts back and a fourth three starts back, and he has run on today's going before after a fresh 22-day break.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 11 Apr Chepstow Hurdle 16.1f Good To Soft 4/7; 21 Oct Worcester Hurdle 16f Good To Soft 6/7; 26 Nov Lingfield Hurdle 19.5f Good 1/7 fig 108
    DATA for: Best recent form figure 108, 6 lb above field average; Official rating 110, 7 lb above field average; Last-run finishing speed +3.4% vs that field (finished strongly)
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs
- Jaytee (hrs_17837393) | 11yo G | 166lb | OR 108 | draw 0 | jockey Brian Hughes | trainer Ian Williams (14d 2/15) | headgear v | last run 17 days | form 03-672 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 16.50
    comment: The one concern is a hefty 166 lb on his back, with a seventh and a sixth in the two runs before that.
    DATA: model 3.8% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 4 Sep Worcester Hurdle 20f Good 6/8; 10 Oct Chepstow Hurdle 23.6f Good To Soft 8/17; 1 Dec Southwell Hurdle 24.5f Good To Soft 2/8 fig 105
    DATA for: Last-run finishing speed +6.2% vs that field (finished strongly)
    DATA against: Aged 11, older than most of this field
- Fanny Moon (hrs_50965607) | 6yo G | 162lb | OR 104 | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 1/5) | headgear - | last run 241 days | form 67471- | MARKET 3.4% | 09:00 median 21.00 | Matchbook 32.00
    DATA: model 8.0% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 4 Feb Ludlow Hurdle 15.8f Soft 4/11; 21 Mar Bangor-on-Dee Hurdle 19.6f Good 7/10; 21 Apr Ffos Las Hurdle 23.9f Good 1/12
    DATA for: Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +3.2% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 241-day break
- Circuit Breaker (hrs_32210255) | 6yo G | 161lb | OR 103 | draw 0 | jockey Benjamin Macey(5) | trainer Jonjo & A.J. O'Neill (14d 2/33) | headgear p | last run 39 days | form 58/6-8 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 50.00
    comment: The risk is his form, as he is winless in his last four and carries 161 lb.
    DATA: model 9.1% | style Leader (led 43% of runs) | runs in data 9 | last 3: 18 Aug Lingfield Flat 15.8f Standard 4/7; 25 Sep Haydock Flat 14f Soft 3/10; 9 Nov Carlisle Hurdle 17f Good To Soft 8/14
    DATA for: Pace: may get an uncontested lead
- Our Dylan (hrs_24555482) | 10yo G | 169lb | OR 111 | draw 0 | jockey Rex Dingle | trainer Kayley Woollacott (14d 2/6) | headgear - | last run 34 days | form 1913-9 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 60.00
    comment: Two wins in his last five starts, a first three starts back and another five back, but he was a ninth last time out after 34 days off, and he carries 169 lb.
    DATA: model 10.0% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 23 Mar Wincanton Hurdle 24.7f Good 1/10; 18 Apr Bangor-on-Dee Hurdle 23.1f Good 3/9; 14 Nov Windsor Hurdle 24f Good 9/12 fig 101
    DATA for: Official rating 111, 8 lb above field average; Trainer 33% wins (2/6), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Carries 7 lb more than average
- Iron Heart (hrs_20183793) | 9yo G | 165lb | OR 107 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 1/17) | headgear t | last run 564 days | form 53/13- | MARKET 1.8% | 09:00 median 34.00 | Matchbook 100.00
    comment: Iron Heart finished third last time out, and a winner two starts back, with a third and a fifth before that, and he has run over today's trip and going.
    DATA: model 5.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 564-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Panhandle Slim (hrs_35243355) | 7yo G | 163lb | OR 105 | draw 0 | jockey Kielan Woods | trainer Donald McCain (14d 1/16) | headgear p (1st time) | last run 19 days | form 3277/P | MARKET 1.6% | 09:00 median 34.00 | Matchbook 90.00
    comment: The risk is plain: he was pulled up last time out, with a seventh two starts back and another seventh three starts back before that.
    DATA: model 2.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Nov Carlisle Hurdle 19.5f Good To Soft PU/9
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Dillarchie (hrs_24141607) | 9yo M | 149lb | OR 91 | draw 0 | jockey Sean Quinlan | trainer Joanne Foster (14d 0/1) | headgear tp | last run 42 days | form 11-4P0 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 170.00
    comment: Unplaced last time out and pulled up two starts back, Dillarchie is hard to fancy after a 42-day break, though she did win four and five starts back and has run over today's trip and going before.
    DATA: model 4.0% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 2 May Hexham Hurdle 23.3f Good 4/15; 19 May Hexham Hurdle 23.3f Good PU/11; 6 Nov Hexham Hurdle 23.5f Good 10/10
    DATA for: Has won at this trip or further; Carries 13 lb less than average
    DATA against: Official rating 91, 12 lb below field average; Last-run finishing speed -9.3% vs that field (faded); Pulled up in 1 of its last 5 jumps runs
- What A Glance (hrs_21212107) | 11yo G | 164lb | OR 106 | draw 0 | jockey Joe Anderson(3) | trainer Tom Britten (14d 0/3) | headgear - | last run 14 days | form P-22P7 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 150.00
    comment: Back within a fortnight, What A Glance has run over today's trip and going before, and he showed his best with a second three starts back, then another second four starts back.
    DATA: model 3.5% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 1 May Warwick Chase 25.5f Good 2/4; 15 Nov Fontwell Chase 27.5f Soft PU/11; 4 Dec Uttoxeter Hurdle 23.5f Good To Soft 7/10 fig 105
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 2 of its last 5 jumps runs; Aged 11, older than most of this field
- Kingston Kid (hrs_24372803) | 9yo G | 142lb | OR 77 | draw 0 | jockey Tabitha Worsley | trainer Georgie Howell (14d 0/0) | headgear tb | last run 250 days | form P/755- | MARKET 0.5% | 09:00 median 126.00 | Matchbook 390.00
    comment: Kingston Kid is hard to fancy: he's winless in his last four, with a fifth last time out, another fifth two starts back, and a seventh before a pulled up, and he returns after 250 days off.
    DATA: model 2.3% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 26 Feb Ludlow Hurdle 21.2f Good To Soft 7/8; 2 Apr Chepstow Hurdle 23.6f Good To Soft 5/9; 12 Apr Ffos Las Hurdle 23.9f Good To Soft 5/14
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Carries 20 lb less than average
    DATA against: Official rating 77, 26 lb below field average; Returns from a 250-day break

## 1:35 Uttoxeter | race_id rac_32307946866 | SFD Group Brown Gold Handicap Hurdle Race
Hurdle | Class 5 | 2m3f207y | going Soft | Turf | 13 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Tarbuck is the only habitual front-runner and may be allowed an easy lead.
- Best Trump (hrs_49974407) | 5yo G | 158lb | OR 93 | draw 0 | jockey Harry Cobden | trainer Jonjo & A.J. O'Neill (14d 2/33) | headgear - | last run 28 days | form /05-48 | MARKET 19.4% | 09:00 median 4.00 | Matchbook 5.00 | CHECK (skip line 3.80)
    comment: Best Trump is winless in his last four, with an eighth last time out, a fourth two starts back and a fifth three starts back, so he is hard to fancy off 158 lb.
    DATA: model 9.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 23 Mar Wincanton Hurdle 15.2f Good 5/12; 4 Nov Chepstow Hurdle 16f Good To Soft 4/12 fig 92; 20 Nov Chepstow Hurdle 16f Soft 8/10 fig 83
- Monsieur Jaco (hrs_47837349) | 6yo G | 165lb | OR 100 | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 4/34) | headgear h | last run 325 days | form 18865- | MARKET 16.0% | 09:00 median 5.00 | Matchbook 5.90
    DATA: model 12.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 27 Jan Chepstow Hurdle 19.5f Soft 5/10
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly)
    DATA against: Returns from a 325-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Skibidirizz (hrs_17393567289) | 4yo G | 160lb | OR 95 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/93) | headgear - | last run 30 days | form 667 | MARKET 14.1% | 09:00 median 5.50 | Matchbook 7.00
    comment: He has run over today's trip and going and returns after 30 days, but 160 lb is a hefty burden off 95.
    DATA: model 1.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 11 Oct Chepstow Hurdle 16.1f Good To Soft 6/6; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 6/11; 18 Nov Ffos Las Hurdle 20f Good To Soft 7/12 fig 96
    DATA for: Best recent form figure 96, 5 lb above field average
    DATA against: Poor recent finishing positions
- Saxon Cross (hrs_41053061) | 6yo G | 161lb | OR 96 | draw 0 | jockey Charlie Hammond | trainer Stuart Edmunds (14d 0/5) | headgear p | wind surgery | last run 153 days | form 05-460 | MARKET 10.8% | 09:00 median 7.50 | Matchbook 8.60
    comment: The risk is a 153-day absence after two modest runs, while he carries 161 lb.
    DATA: model 11.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 2 May Uttoxeter Hurdle 15.8f Good 4/7; 4 Jun Uttoxeter Hurdle 19.9f Good 6/7; 18 Jul Market Rasen Hurdle 20.6f Good 10/12
    DATA against: Returns from a 153-day break
- Play Pretend (hrs_36387001) | 5yo G | 161lb | OR 96 | draw 0 | jockey Lee Edwards | trainer Dave Roberts (14d 0/2) | headgear - | last run 17 days | form 5-8334 | MARKET 9.7% | 09:00 median 8.00 | Matchbook 10.00
    comment: Play Pretend arrives fit after 17 days, having been placed twice recently, a third two starts back and another third three starts back, before a fourth last time out. He has run over today's trip and going, but he is yet to win in his last five starts and carries 161 lb.
    DATA: model 14.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 11 Jun Worcester Hurdle 16f Good 3/10; 10 Jul Worcester Hurdle 20f Good 3/6; 1 Dec Southwell Hurdle 20.5f Good To Soft 4/9 fig 92
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Taymount (hrs_412694086) | 6yo G | 163lb | OR 98 | draw 0 | jockey Sean Bowen | trainer Billy Aprahamian (14d 1/10) | headgear - | last run 422 days | form 86/24- | MARKET 7.5% | 09:00 median 9.50 | Matchbook 14.50
    comment: The big risk is fitness, as he returns after 422 days off and carries 163 lb.
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 422-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rumi Rock (hrs_49578137) | 5yo G | 164lb | OR 99 | draw 0 | jockey Danny McMenamin | trainer Gary Hanmer (14d 1/6) | headgear - | last run 14 days | form 06036P | MARKET 6.8% | 09:00 median 12.00 | Matchbook 14.00
    comment: Rumi Rock was pulled up last time out and is winless in his last six starts, with a sixth two starts back his best recent effort bar a third three starts back, so he is hard to fancy.
    DATA: model 5.1% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 10 Aug Ballinrobe Hurdle 22.5f Good 3/14; 14 Nov Uttoxeter Hurdle 20f Good 6/8 fig 91; 4 Dec Uttoxeter Hurdle 23.5f Good To Soft PU/10
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Present Fair (hrs_24141334) | 9yo G | 159lb | OR 94 | draw 0 | jockey Harry Brown(7) | trainer Donald McCain (14d 1/16) | headgear t | last run 101 days | form 105-77 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 28.00
    comment: Present Fair has run over today's trip and going, and he won five starts back, but he has finished seventh in each of his last two and returns after 101 days off.
    DATA: model 5.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 20 Jul Cartmel Hurdle 22.1f Good 7/9; 8 Sep Bangor-on-Dee Hurdle 23.1f Good 7/8
    DATA against: Returns from a 101-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Aged 9, older than most of this field
- Au Plaisir (hrs_52297833) | 5yo G | 156lb | OR 91 | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 1/21) | headgear t | wind surgery | last run 258 days | form 00555- | MARKET 3.2% | 09:00 median 23.00 | Matchbook 34.00
    comment: Au Plaisir was fifth last time out, and a fifth two and three starts back, but he is yet to win in his last five and returns after 258 days off.
    DATA: model 5.3% | style Held up (led 5% of runs) | runs in data 4 | last 3: 13 Feb Kelso Hurdle 16.2f Heavy 5/11; 21 Feb Newcastle Hurdle 16.9f Good To Soft 5/12; 4 Apr Carlisle Hurdle 19.3f Good 5/8
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 91, 5 lb below field average; Last-run finishing speed -3.4% vs that field (faded); Returns from a 258-day break
- Dinofromberlais (hrs_40647005) | 6yo G | 165lb | OR 100 | draw 0 | jockey Miss Molly Armytage(7) | trainer Richard Phillips (14d 0/10) | headgear - | last run 355 days | form 1/32P- | MARKET 3.0% | 09:00 median 26.00 | Matchbook 34.00
    comment: Dinofromberlais has a solid profile, with a win four starts back, then a second and a third before being pulled up last time out, and he has run on today's going before.
    DATA: model 6.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Returns from a 355-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Fine Thing (hrs_51831717) | 5yo M | 165lb | OR 100 | draw 0 | jockey Jack Quinlan | trainer Sam England (14d 5/11) | headgear - | last run 23 days | form 143066 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    comment: Fine Thing has finished sixth in her last two outings, a slide from a third four starts back and a win six starts back, though 23 days off suits fitness and she has run over today's trip.
    DATA: model 4.2% | style Midfield (led 29% of runs) | runs in data 8 | last 3: 30 Oct Uttoxeter Hurdle 20f Good 14/15; 14 Nov Wetherby Hurdle 21.5f Good 6/6; 25 Nov Wetherby Hurdle 19.5f Good 6/9 fig 86
    DATA for: Trainer 45% wins (5/11), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 86, 5 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Fashionelle (hrs_33729864) | 7yo M | 162lb | OR 97 | draw 0 | jockey William Shanahan(5) | trainer Tony Forbes (14d 0/1) | headgear p | last run 21 days | form 61285/ | MARKET 1.8% | 09:00 median 34.00 | Matchbook 80.00
    comment: In her favour, she won four starts back, was second three starts back, and has run over today's trip and going.
    DATA: model 10.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 15 Apr Southwell Flat 14.1f Standard 6/8; 28 Apr Southwell Flat 16.5f Standard 8/11; 27 Nov Southwell (AW) Flat 16.5f Standard 8/13 fig 44
    DATA against: Poor recent finishing positions; First run over hurdles in our data
- Tarbuck (hrs_35335720) | 8yo G | 160lb | OR 95 | draw 0 | jockey David Noonan | trainer Claire Dyson (14d 0/5) | headgear - | last run 328 days | form 4/95P- | MARKET 1.6% | 09:00 median 51.00 | Matchbook 65.00
    comment: Tarbuck is winless in his last four, pulled up last time out after a fifth two starts back, and he returns from a 328-day absence, so fitness is the big question.
    DATA: model 7.2% | style Leader (led 57% of runs) | runs in data 1 | last 3: 24 Jan Uttoxeter Hurdle 19.9f Soft PU/7
    DATA for: Pace: may get an uncontested lead
    DATA against: Returns from a 328-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 2:07 Uttoxeter | race_id rac_32307948803 | Carol And Tracey Time To Take It Easy Novices' Handicap Steeple Chase
Chase | Class 5 | 3m10y | going Soft | Turf | 15 runners | rating band 0-100 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Eaststone Buck's (hrs_50187830) | 5yo G | 148lb | OR 78 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 3/19) | headgear - | last run 20 days | form 6920-2 | MARKET 17.7% | 09:00 median 4.33 | Matchbook 5.40 | CHECK (skip line 4.11)
    comment: Runner-up last time out and a second three starts back, but he is yet to win in his last five and had a ninth and a sixth before that; he has run over today's trip and going, and 20 days since his last run is no issue.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 9 Mar Stratford Hurdle 22f Soft 2/9; 21 Apr Ffos Las Hurdle 23.9f Good 10/12; 28 Nov Bangor-on-Dee Hurdle 23f Good To Soft 2/7 fig 75
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Good recent finishing positions; Carries 10 lb less than average
    DATA against: Best recent form figure 75, 10 lb below field average; Official rating 78, 10 lb below field average; First run over fences in our data
- Streamsforth Lad (hrs_34666135) | 8yo G | 167lb | OR 97 | draw 0 | jockey Sean Bowen | trainer Gary Hanmer (14d 1/6) | headgear tp | last run 15 days | form F223-3 | MARKET 14.4% | 09:00 median 5.50 | Matchbook 6.40
    comment: Streamsforth Lad arrives in solid nick, third last time out, another third two starts back and a second three starts back, and he has run over today's trip and going before after just 15 days off. Yet he is winless in his last five and carries 167 lb, which looks a big ask.
    DATA: model 19.3% | style Held up (led 3% of runs) | runs in data 6 | last 3: 13 Apr Hexham Chase 24.2f Good 2/14; 18 Apr Bangor-on-Dee Chase 24.1f Good 3/14; 3 Dec Market Rasen Chase 24f Good To Soft 3/11 fig 95
    DATA for: Best recent form figure 95, 10 lb above field average; Official rating 97, 9 lb above field average; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Miami Steve (hrs_39109588) | 7yo G | 166lb | OR 96 | draw 0 | jockey Kielan Woods | trainer Donald McCain (14d 1/16) | headgear p (1st time) | last run 22 days | form 4548/2 | MARKET 9.9% | 09:00 median 8.00 | Matchbook 9.40
    comment: The risk is 166 lb on his back, and he is yet to win in his last five starts.
    DATA: model 5.7% | style Unknown | runs in data 1 | last 3: 26 Nov Market Rasen Chase 19f Good To Soft 2/9 fig 94
    DATA for: Best recent form figure 94, 9 lb above field average; Official rating 96, 8 lb above field average; First-time headgear
    DATA against: Carries 8 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Walkinthepresent (hrs_51341451) | 6yo G | 155lb | OR 85 | draw 0 | jockey Dylan Johnston | trainer Neil Mulholland (14d 4/34) | headgear p | last run 35 days | form 314-P6 | MARKET 9.4% | 09:00 median 8.00 | Matchbook 10.50
    comment: Sixth last time out after being pulled up the start before, Walkinthepresent has been patchy since winning four starts back, and he has run over today's trip.
    DATA: model 6.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 1 Apr Wincanton Hurdle 24.7f Good 4/7; 21 Oct Fontwell Chase 26f Soft PU/8; 13 Nov Southwell Chase 20.5f Good 6/9 fig 82
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Honey Jack (hrs_37889656) | 7yo G | 159lb | OR 89 | draw 0 | jockey Harry Cobden | trainer Joe Tizzard (14d 3/27) | headgear t | wind surgery | last run 22 days | form 4153/3 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 12.00
    comment: Honey Jack has finished third in each of his last two starts, and a winner four starts back, while 22 days off suggests he's fresh enough; he has run over today's trip and going.
    DATA: model 4.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 26 Nov Lingfield Chase 20f Good 3/6 fig 83
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on
- Ker d'Oudairies (hrs_53052363) | 6yo G | 145lb | OR 75 | draw 0 | jockey Danny McMenamin | trainer Christian Williams (14d 5/18) | headgear - | last run 52 days | form 5P9-5P | MARKET 7.0% | 09:00 median 11.00 | Matchbook 13.50
    comment: Ker d'Oudairies is hard to fancy, pulled up last time out and winless in his last five, with a ninth three starts back and another pulled up before that.
    DATA: model 4.6% | style Held up (led 3% of runs) | runs in data 4 | last 3: 18 Feb Southwell Hurdle 20.4f Soft 9/11; 11 Oct Chepstow Hurdle 19.5f Good To Soft 5/13; 27 Oct Bangor-on-Dee Chase 17.5f Good To Soft PU/9
    DATA for: Trainer 28% wins (5/18), last 14 days; Carries 13 lb less than average
    DATA against: Official rating 75, 13 lb below field average; Pulled up in 2 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Out of It (hrs_58283120) | 5yo G | 150lb | OR 80 | draw 0 | jockey Paul O'Brien | trainer Billy Aprahamian (14d 1/10) | headgear - | last run 258 days | form 9574- | MARKET 5.9% | 09:00 median 12.00 | Matchbook 17.00
    comment: Out of It is winless in his last four, finishing a fourth last time out, a seventh two starts back, a fifth three starts back and a ninth four starts back, and he returns after 258 days off.
    DATA: model 3.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 19 Feb Huntingdon Hurdle 15.8f Heavy 7/9; 4 Apr Huntingdon Hurdle 20.7f Good 4/7
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Carries 8 lb less than average
    DATA against: Official rating 80, 8 lb below field average; Returns from a 258-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data; Pace: steady gallop likely, hard to come from off the pace
- Just In A Bit (hrs_35136927) | 8yo G | 160lb | OR 90 | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 1/5) | headgear - | last run 46 days | form /333-P | MARKET 5.6% | 09:00 median 13.00 | Matchbook 18.00
    comment: Yet to win in his last four, Just In A Bit was third on each of the three starts before being pulled up last time out, and he returns after 46 days having run over today's trip and going before. Carrying 160 lb off 90, he looks a midfield sort.
    DATA: model 8.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 24 Feb Leicester Chase 22.7f Soft 3/7; 26 Mar Chepstow Chase 23.6f Good To Soft 3/10; 2 Nov Southwell Chase 24.5f Good PU/8
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Locquirec (hrs_53052391) | 5yo G | 168lb | OR 98 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 2/18) | headgear tp | last run 20 days | form 6F6-64 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 18.50
    comment: The risk is that he is yet to win in his last five starts and carries 168 lb off an official mark of 98.
    DATA: model 5.3% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 18 Apr Bangor-on-Dee Hurdle 19.6f Good 6/7; 27 Oct Bangor-on-Dee Chase 17.5f Good To Soft 6/9 fig 96; 28 Nov Bangor-on-Dee Chase 17.5f Soft 4/9 fig 93
    DATA for: Best recent form figure 96, 11 lb above field average; Official rating 98, 10 lb above field average
    DATA against: Carries 10 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Smile Back (hrs_41378610) | 6yo M | 168lb | OR 98 | draw 0 | jockey Sean Quinlan | trainer Richard Phillips (14d 0/10) | headgear - | last run 24 days | form 2634-P | MARKET 4.5% | 09:00 median 17.00 | Matchbook 22.00
    comment: The main risk is a pulled-up effort last time out, plus 168 lb on her back.
    DATA: model 8.3% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 16 Feb Carlisle Hurdle 25f Good To Soft 3/9; 21 Apr Ffos Las Hurdle 23.9f Good 4/12; 24 Nov Southwell Hurdle 20.5f Good PU/15
    DATA for: Official rating 98, 10 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 10 lb more than average; Pulled up in 1 of its last 4 jumps runs; First run over fences in our data
- Nedzor (hrs_34652408) | 7yo G | 150lb | OR 80 | draw 0 | jockey Lee Edwards | trainer Henry Oliver (14d 0/4) | headgear - | last run 297 days | form 226PP- | MARKET 3.8% | 09:00 median 17.00 | Matchbook 30.00
    comment: Nedzor has been pulled up in his last two starts and returns after 297 days off, though a second four starts back and another five starts back show he can get involved, and he has run over today's trip.
    DATA: model 5.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 8 Jan Ffos Las Hurdle 21.9f Heavy 6/10; 3 Feb Taunton Chase 18.2f Heavy PU/8; 24 Feb Leicester Chase 20.1f Soft PU/5
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 80, 8 lb below field average; Poor recent finishing positions; Returns from a 297-day break; Pulled up in 2 of its last 3 jumps runs
- Daly Boy (hrs_47837118) | 6yo G | 167lb | OR 97 | draw 0 | jockey Charlie Maggs | trainer Oliver Greenall & Josh Guerriero (14d 2/18) | headgear tb (1st time) | last run 23 days | form P55-0P | MARKET 3.0% | 09:00 median 26.00 | Matchbook 34.00
    comment: Daly Boy's recent form is patchy, pulled up last time out and a fifth three starts back, yet he has run over today's trip and going before, and a 23-day break should leave him fresh.
    DATA: model 6.3% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 31 Mar Bangor-on-Dee Hurdle 23.1f Good 5/8; 27 Oct Bangor-on-Dee Chase 24f Good To Soft 10/13; 25 Nov Wetherby Chase 24f Good PU/10
    DATA for: Official rating 97, 9 lb above field average; First-time headgear
    DATA against: Carries 9 lb more than average; Pulled up in 2 of its last 5 jumps runs
- Twp Stori (hrs_32996390) | 8yo G | 149lb | OR 79 | draw 0 | jockey Sam Burton(7) | trainer Samuel Drinkwater (14d 1/7) | headgear p | last run 24 days | form 6-3327 | MARKET 2.8% | 09:00 median 23.00 | Matchbook 44.00
    comment: Twp Stori is hard to fancy after a seventh last time out, and he is winless in his last five, though a second two starts back and a third three starts back show he can get involved.
    DATA: model 4.7% | style Held up (led 5% of runs) | runs in data 5 | last 3: 13 Jun Uttoxeter Chase 24f Good 3/10; 2 Jul Perth Chase 23.8f Good 2/7; 24 Nov Southwell Hurdle 24.5f Good 7/9 fig 73
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 73, 12 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 79, 9 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Play On Court (hrs_58099405) | 5yo G | 156lb | OR 86 | draw 0 | jockey James Best | trainer Harriet Dickin (14d 1/8) | headgear p (1st time) | last run 38 days | form 46-777 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 95.00
    comment: Play On Court is hard to fancy, having finished seventh in each of his last three starts, with a fourth five starts back his best recent effort, and he is yet to win in that sequence. He has run on today's going and gets 38 days since his last run, but 156 lb is a big burden.
    DATA: model 4.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 5 May Ffos Las Hurdle 20f Good 7/10; 7 Oct Worcester Hurdle 16f Good 7/10; 10 Nov Lingfield Hurdle 16f Good 7/9
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -6.5% vs that field (faded); Poor recent finishing positions; First run over fences in our data; Pace: steady gallop likely, hard to come from off the pace
- Woodythewoodpecker (hrs_412694877) | 6yo G | 164lb | OR 94 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 0/36) | headgear - | last run 30 days | form 223-PP | MARKET 1.4% | 09:00 median 41.00 | Matchbook 95.00
    comment: Woodythewoodpecker was placed in a second and a third before back-to-back pull-ups, so he arrives yet to win in his last five starts and with a yard 0 from 36 over the past fortnight.
    DATA: model 6.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 6 Apr Hereford Hurdle 25.5f Good 3/7; 28 Oct Newton Abbot Chase 26f Good To Soft PU/5; 18 Nov Ffos Las Chase 24f Good To Soft PU/15
    DATA for: Official rating 94, 6 lb above field average
    DATA against: Trainer 0 wins from 36 runs, last 14 days; Carries 6 lb more than average; Pulled up in 2 of its last 4 jumps runs

## 2:42 Uttoxeter | race_id rac_32307950740 | APB Group Novices' Limited Handicap Hurdle Race
Hurdle | Class 5 | 1m7f168y | going Soft | Turf | 13 runners | rating band 0-95 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Kimai (hrs_17394618633) | 5yo M | 163lb | OR 92 | draw 0 | jockey Harry Skelton | trainer Tom Ellis (14d 1/14) | headgear - | last run 28 days | form 3/1-44 | MARKET 32.8% | 09:00 median 2.50 | Matchbook 2.66
    comment: Kimai arrives solid on form, a fourth last time out and another fourth two starts back, with a win three starts back and a third four starts back, fresh after 28 days and having run over today's trip.
    DATA: model 13.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 29 Oct Ffos Las Hurdle 16f Heavy 4/9 fig 104; 20 Nov Chepstow Hurdle 19.5f Soft 4/12 fig 96
    DATA for: Best recent form figure 104, 14 lb above field average; Recent figures 12 lb above its current mark (looks well handicapped); Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Chico Magnifica (hrs_54398386) | 4yo G | 166lb | OR 95 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 6/36) | headgear - | last run 25 days | form 9-2312 | MARKET 27.1% | 09:00 median 2.88 | Matchbook 3.55
    comment: Chico Magnifica is in cracking recent form, second last time out, a winner two starts back, and a third three starts back, and he returns after 25 days with experience of today's trip. Top weight of 166 lb is the one reservation.
    DATA: model 24.1% | style Midfield (led 8% of runs) | runs in data 8 | last 3: 4 Oct Uttoxeter Hurdle 15.8f Good 3/11; 30 Oct Uttoxeter Hurdle 16f Good 1/10 fig 97; 23 Nov Huntingdon Hurdle 16f Good 2/11 fig 98
    DATA for: Best recent form figure 98, 8 lb above field average; Official rating 95, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Prince Phil (hrs_59491796) | 5yo G | 160lb | OR 89 | draw 0 | jockey Jack Quinlan | trainer Sam England (14d 5/11) | headgear h | last run 34 days | form 5P07-2 | MARKET 15.0% | 09:00 median 5.00 | Matchbook 6.60
    comment: Prince Phil was second last time out after a seventh two starts back, and he has had 34 days to recover, but he is yet to win in his last five starts.
    DATA: model 1.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 13 Apr Hexham Hurdle 16.2f Good 10/11; 22 Apr Perth Hurdle 20.2f Good 7/8; 14 Nov Uttoxeter Hurdle 16f Good 2/12 fig 94
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Trainer 45% wins (5/11), last 14 days
    DATA against: Pulled up in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Arcon (hrs_36837360) | 6yo G | 158lb | OR 87 | draw 0 | jockey Mr Jamie Neild(5) | trainer Jennie Candlish (14d 5/25) | headgear v | last run 34 days | form -66764 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 16.00
    comment: Arcon is winless in his last five, finishing sixth, sixth, seventh, sixth before a fourth last time out, so he is hard to fancy off 158 lb and an official mark of 87.
    DATA: model 6.4% | style Held up (led 3% of runs) | runs in data 5 | last 3: 22 Jul Worcester Hurdle 16f Good 7/9; 4 Oct Uttoxeter Hurdle 15.8f Good 6/11; 14 Nov Uttoxeter Hurdle 16f Good 4/12 fig 80
    DATA for: Trainer 20% wins (5/25), last 14 days
    DATA against: Best recent form figure 80, 10 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Whatsgoingonmarvin (hrs_45759504) | 4yo G | 163lb | OR 92 | draw 0 | jockey Brian Hughes | trainer Mickey Bowen (14d 1/17) | headgear p | last run 32 days | form 66-538 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 24.00
    comment: Winless in his last five, Whatsgoingonmarvin was eighth last time out after a third two starts back, and he has run over today's trip, but he has finished no better than that third.
    DATA: model 10.1% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 7 Oct Sedgefield Hurdle 21.2f Good 5/7; 29 Oct Ffos Las Hurdle 16f Heavy 3/7; 16 Nov Plumpton Hurdle 20.5f Good To Soft 8/12
    DATA against: Last-run finishing speed -11.1% vs that field (faded)
- Ned Broy (hrs_58779063) | 5yo G | 160lb | OR 89 | draw 0 | jockey Sean Quinlan | trainer Iain Jardine (14d 3/13) | headgear b (1st time) | last run 44 days | form 068- | MARKET 3.3% | 09:00 median 21.00 | Matchbook 36.00
    comment: The risk is that he's yet to win in his last three, beaten into eighth last time, and he carries 160 lb after 44 days off.
    DATA: model 11.3% | style Held up (led 3% of runs) | runs in data 10 | last 3: 31 Jul Newcastle Flat 16.3f Standard To Slow 1/9; 12 Oct Musselburgh Flat 16f Good To Soft 3/8; 4 Nov Musselburgh Flat 16f Soft 8/11
    DATA for: Trainer 23% wins (3/13), last 14 days; Good recent finishing positions; First-time headgear
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Forcetoreckonwith (hrs_38305400) | 7yo M | 157lb | OR 86 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 2/18) | headgear t | last run 27 days | form 4-F44P | MARKET 2.1% | 09:00 median 34.00 | Matchbook 50.00
    comment: Pulled up last time out, but Forcetoreckonwith signed off with a fourth two starts back and another fourth three runs before that, and she has run over today's trip and going.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 25 Sep Worcester Chase 16.5f Good 4/9; 17 Oct Market Rasen Chase 19f Good 4/5 fig 79; 21 Nov Huntingdon Chase 20f Good PU/9
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 79, 11 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs; First run over hurdles in our data
- Billy Butcher (hrs_38073980) | 8yo G | 158lb | OR 87 | draw 0 | jockey Lee Edwards | trainer Dave Roberts (14d 0/2) | headgear - | last run 30 days | form 4/62F8 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 70.00
    comment: Billy Butcher is winless in his last five, with an eighth last time out following a fall, though a second three starts back shows he can go close; he has run over today's trip, but 158 lb is a hefty burden off 30 days' rest.
    DATA: model 6.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 7 Oct Worcester Hurdle 16f Good 2/10; 8 Nov Ffos Las Hurdle 20f Soft F/8; 18 Nov Ffos Las Hurdle 20f Good To Soft 8/11
    DATA against: Fell or unseated in 1 of its last 4 jumps runs; Aged 8, older than most of this field
- Shouldvebeenshav (hrs_52236093) | 5yo M | 150lb | OR 79 | draw 0 | jockey Jamie Brace(5) | trainer Robert Bevis (14d 0/0) | headgear h | last run 258 days | form 6074P- | MARKET 1.9% | 09:00 median 34.00 | Matchbook 70.00
    comment: Pulled up last time out and absent for 258 days, Shouldvebeenshav is hard to fancy, with a fourth two starts back the best of a winless recent run.
    DATA: model 4.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 25 Feb Bangor-on-Dee Hurdle 16.7f Soft 7/10; 8 Mar Carlisle Hurdle 17f Good To Soft 4/10; 4 Apr Carlisle Hurdle 19.3f Good PU/8
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 79, 8 lb below field average; Returns from a 258-day break; Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Quinta Brigada (hrs_50402345) | 5yo G | 155lb | OR 84 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 0/36) | headgear - | last run 17 days | form 8841-F | MARKET 1.7% | 09:00 median 34.00 | Matchbook 85.00
    comment: Quinta Brigada won two starts back and has run over today's trip and going, so a fall last time out looks the main blot, and he's back after 17 days.
    DATA: model 5.1% | style Held up (led 4% of runs) | runs in data 6 | last 3: 20 Feb Ffos Las Chase 16f Heavy 4/5; 25 Mar Hereford Chase 16f Good 1/6; 1 Dec Southwell Chase 16f Good To Soft F/7
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 36 runs, last 14 days; Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- L'Inoubliable (hrs_49389214) | 5yo M | 146lb | OR 75 | draw 0 | jockey Sean Houlihan | trainer Kevin Bishop (14d 0/0) | headgear - | last run 344 days | form 9/855- | MARKET 1.6% | 09:00 median 41.00 | Matchbook 75.00
    comment: L'Inoubliable is winless in her last four, finishing fifth last time out, a fifth two starts back, then an eighth and a ninth, and returns after 344 days off.
    DATA: model 4.6% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 8 Jan Taunton Hurdle 16.5f Good 5/7
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 75, 12 lb below field average; Returns from a 344-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Bobbigrey (hrs_412693421) | 6yo M | 155lb | OR 84 | draw 0 | jockey Sam Burton(7) | trainer Richard Armson (14d 0/0) | headgear - | last run 616 days | form 54073/ | MARKET 1.1% | 09:00 median 41.00 | Matchbook 230.00
    comment: Bobbigrey was third last time out but returns after 616 days off, and she is yet to win in her last five starts.
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 616-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Myfavourite Friend (hrs_54842487) | 6yo G | 165lb | OR 94 | draw 0 | jockey Benjamin Macey(5) | trainer Laura Horsfall (14d 0/6) | headgear - | last run 11 days | form 750-70 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 210.00
    comment: Winless in his last five, with a seventh two starts back and a fifth four starts back his best finishes, Myfavourite Friend is hard to fancy off 165 lb and an official mark of 94.
    DATA: model 2.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 9 Nov Stratford Hurdle 16.5f Good To Soft 7/12 fig 87; 7 Dec Ffos Las Hurdle 20f Good To Soft 11/14
    DATA for: Official rating 94, 7 lb above field average
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 3:15 Uttoxeter | race_id rac_32307952677 | QuinnBet Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m4f | going Soft | Turf | 13 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - De Kingpin is the only habitual front-runner and may be allowed an easy lead.
- Kartoon And Co (hrs_37476614) | 6yo G | 162lb | OR 114 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 18/93) | headgear t | last run 25 days | form 326/31 | MARKET 30.1% | 09:00 median 2.75 | Matchbook 3.05
    comment: Kartoon And Co won last time out and has been in the frame in most recent starts, but he returns 25 days later carrying 162 lb off a mark of 114.
    DATA: model 12.4% | style Held up (led 8% of runs) | runs in data 2 | last 3: 1 Nov Worcester Chase 16.5f Good To Soft 3/10 fig 107; 23 Nov Bangor-on-Dee Chase 17.5f Good To Soft 1/8 fig 113
    DATA for: Best recent form figure 113, 11 lb above field average; Last-run finishing speed +4.6% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Kap Boy (hrs_37520952) | 7yo G | 164lb | OR 116 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 6/36) | headgear - | wind surgery | last run 245 days | form 13395- | MARKET 17.6% | 09:00 median 4.50 | Matchbook 5.40
    DATA: model 12.4% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 18 Jan Windsor Hurdle 24f Soft 9/15; 17 Apr Ayr Hurdle 20.5f Soft 5/9
    DATA against: Last-run finishing speed -2.1% vs that field (faded); Returns from a 245-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- De Kingpin (hrs_34665197) | 7yo G | 158lb | OR 110 | draw 0 | jockey Callum Pritchard | trainer Ben Pauling (14d 4/17) | headgear p | last run 25 days | form P315-5 | MARKET 9.5% | 09:00 median 8.50 | Matchbook 9.80
    comment: De Kingpin has been consistent without winning lately, a fifth last time out and another fifth two starts back following a win three starts back, and he has run over today's trip and going.
    DATA: model 15.5% | style Leader (led 43% of runs) | runs in data 4 | last 3: 17 Feb Newbury Hurdle 20.5f Soft 1/12; 20 Mar Newbury Hurdle 24.3f Good To Soft 5/14; 23 Nov Bangor-on-Dee Chase 24f Good To Soft 5/12 fig 105
    DATA for: Trainer 24% wins (4/17), last 14 days; Has won at this trip or further; Pace: may get an uncontested lead
- Huffin An A Puffin (hrs_39901085) | 7yo G | 168lb | OR 120 | draw 0 | jockey Tom Cannon | trainer Lucy Wadham (14d 1/7) | headgear p | last run 25 days | form /1P8-4 | MARKET 7.8% | 09:00 median 9.50 | Matchbook 13.00
    comment: The risk is 168 lb against an official mark of 120, with an eighth and a pulled up in between.
    DATA: model 10.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 28 Feb Newbury Hurdle 20.5f Good To Soft PU/9; 15 Apr Haydock Hurdle 21.2f Good 8/11; 23 Nov Huntingdon Chase 23.5f Good 4/5
    DATA for: Official rating 120, 7 lb above field average
    DATA against: Carries 7 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Kamaxos (hrs_21666855) | 9yo G | 161lb | OR 113 | draw 0 | jockey David Bass | trainer Charlie Longsdon (14d 4/13) | headgear h | last run 33 days | form 1620-5 | MARKET 6.7% | 09:00 median 11.00 | Matchbook 15.50
    comment: The risk is a fifth last time out and just one win in his last five, while carrying 161 lb.
    DATA: model 7.0% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 24 Jan Uttoxeter Chase 20f Soft 2/8; 14 Feb Ascot Hurdle 19.3f Good To Soft 12/15; 15 Nov Fontwell Hurdle 17.5f Good To Soft 5/8
    DATA for: Trainer 31% wins (4/13), last 14 days
- Woodview Lad (hrs_51800392) | 5yo G | 142lb | OR 94 | draw 0 | jockey Danny McMenamin | trainer Gary Hanmer (14d 1/6) | headgear - | last run 15 days | form 83-P26 | MARKET 6.3% | 09:00 median 12.00 | Matchbook 16.00
    comment: Woodview Lad is winless in his last five, with a sixth last time out and a pulled up three starts back showing inconsistency, so he is hard to fancy at 142 lb.
    DATA: model 3.6% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 2 Nov Southwell Hurdle 20.5f Good PU/11; 13 Nov Southwell Chase 20.5f Good 2/9 fig 95; 3 Dec Market Rasen Chase 19f Good To Soft 6/10
    DATA for: Carries 19 lb less than average
    DATA against: Best recent form figure 95, 7 lb below field average; Official rating 94, 19 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Verdant Place (hrs_28999824) | 8yo G | 161lb | OR 113 | draw 0 | jockey Harry Cobden | trainer Jonjo & A.J. O'Neill (14d 2/33) | headgear - | last run 248 days | form P8856- | MARKET 5.1% | 09:00 median 15.00 | Matchbook 20.00
    comment: Sixth last time out, and a fifth two starts back, suggest Verdant Place is edging toward better form, and he has run over today's trip and going before. However, he is winless in his last five, has been off 248 days, and carries 161 lb.
    DATA: model 7.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 Jan Fairyhouse Hurdle 24f Yielding 8/9; 19 Mar Cork Hurdle 24.2f Yielding 5/10; 14 Apr Clonmel Hurdle 23f Yielding 6/15
    DATA against: Returns from a 248-day break; First run over fences in our data
- Luron d'Oudairies (hrs_53475996) | 5yo G | 164lb | OR 116 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 3/19) | headgear - | last run 20 days | form P4-64P | MARKET 4.5% | 09:00 median 17.00 | Matchbook 23.00
    comment: Lightly raced and unexposed, Luron d'Oudairies is yet to win in recent form, with a fourth two starts back and a fourth four starts back, though he was pulled up last time out, 20 days ago. Carrying 164 lb off 116, he may have more to offer.
    DATA: model 3.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 28 Nov Bangor-on-Dee Chase 17.5f Soft PU/9
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Bob Bob Ricard (hrs_29842561) | 8yo G | 167lb | OR 119 | draw 0 | jockey Kevin Brogan | trainer Olly Murphy (14d 6/36) | headgear - | last run 607 days | form 7P143/ | MARKET 4.1% | 09:00 median 17.00 | Matchbook 28.00
    DATA: model 6.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 119, 6 lb above field average
    DATA against: Carries 6 lb more than average; Returns from a 607-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lawtan (hrs_62549277) | 5yo G | 152lb | OR 104 | draw 0 | jockey Charlie Maggs | trainer Richard Hobson (14d 0/3) | headgear t | last run 13 days | form 6F15-9 | MARKET 4.0% | 09:00 median 19.00 | Matchbook 25.00
    comment: In his favour, he has run over today's trip, won three starts back and is back quickly after 13 days.
    DATA: model 3.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 Mar Uttoxeter Hurdle 19.9f Soft 5/9; 5 Dec Aintree Hurdle 24.5f Good 9/9 fig 96
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 96, 6 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 104, 9 lb below field average; Last-run finishing speed -5.2% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Seaview Rock (hrs_39431665) | 6yo G | 164lb | OR 116 | draw 0 | jockey Lee Edwards | trainer Charles & Adam Pogson (14d 0/0) | headgear - | last run 182 days | form 18-23P | MARKET 1.9% | 09:00 median 34.00 | Matchbook 70.00
    comment: Seaview Rock was pulled up last time out and has been off for 182 days, which makes him hard to fancy, though a third two starts back and a second three starts back show he can run well, and he has run over today's trip and going.
    DATA: model 9.6% | style Held up (led 4% of runs) | runs in data 5 | last 3: 11 May Southwell Chase 20.4f Good 2/5; 2 Jun Southwell Chase 15.8f Good 3/5; 19 Jun Market Rasen Chase 21.4f Good PU/6
    DATA against: Returns from a 182-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Genois (hrs_22906905) | 10yo G | 167lb | OR 119 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 2/33) | headgear - | last run 20 days | form -P4UPP | MARKET 1.5% | 09:00 median 51.00 | Matchbook 85.00
    comment: Carrying 167 lb after 20 days off, he has to prove he can finish.
    DATA: model 5.8% | style Held up (led 5% of runs) | runs in data 8 | last 3: 14 Oct Wetherby Chase 19.5f Good To Firm UR/4; 30 Oct Wetherby Chase 19.5f Good PU/6; 28 Nov Newcastle Chase 20f Soft PU/9
    DATA for: Official rating 119, 6 lb above field average
    DATA against: Poor recent finishing positions; Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 3 of its last 5 jumps runs; Aged 10, older than most of this field
- Whiskeywealth (hrs_21327705) | 10yo G | 160lb | OR 112 | draw 0 | jockey Kielan Woods | trainer Donald McCain (14d 1/16) | headgear p | last run 20 days | form 396-0P | MARKET 0.8% | 09:00 median 67.00 | Matchbook 180.00
    comment: The risk is form that has tailed off, having been pulled up last time out and yet to win in his last five.
    DATA: model 3.0% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 6 Nov Aintree Hurdle 17f Good To Soft 10/10; 28 Nov Bangor-on-Dee Chase 17.5f Soft PU/9
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Aged 10, older than most of this field
