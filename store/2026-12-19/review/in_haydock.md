# Card review packet: Haydock, 2026-12-19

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
{"meeting": "haydock", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:40 Haydock | race_id rac_32308041779 | Betway Bet £10 Get £40 Conditional Jockeys' Handicap Hurdle Race (Go North Cab On Target Series Qualifier)
Hurdle | Class 4 | 2m2f191y | going Soft | Turf | 9 runners | rating band 0-120 | age 3yo+
DATA pace: Lone leader - St Michael's Well is the only habitual front-runner and may be allowed an easy lead.
- Double Oban (hrs_34542627) | 6yo G | 168lb | OR 118 | draw 0 | jockey Troy Walsh(10) | trainer Olly Murphy (14d 6/39) | headgear p | last run 36 days | form 15-528 | MARKET 21.5% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    comment: The main risk is an eighth last time out, with 168 lb to carry after 36 days off.
    DATA: model 13.7% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 14 May Perth Hurdle 16.2f Good To Soft 5/6; 15 Oct Perth Hurdle 16f Soft 2/9 fig 121; 13 Nov Cheltenham Hurdle 21f Good 8/18 fig 116
    DATA for: Best recent form figure 121, 12 lb above field average; Official rating 118, 7 lb above field average
    DATA against: Carries 7 lb more than average
- El Gavilan (hrs_47773922) | 5yo G | 158lb | OR 108 | draw 0 | jockey Billy Marshall(10) | trainer Dan Skelton (14d 18/87) | headgear - | last run 9 days | form 5P-556 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 5.90
    comment: El Gavilan has run over today's trip and going and is back quickly after nine days, but he's finished fifth, fifth and sixth in three of his last four outings and is yet to win in that spell, while 158 lb is a stiff burden off 108.
    DATA: model 6.6% | style Midfield (led 23% of runs) | runs in data 9 | last 3: 22 Oct Ffos Las Hurdle 24f Soft 5/8 fig 104; 25 Nov Wetherby Hurdle 19.5f Good 5/9 fig 110; 10 Dec Newcastle Hurdle 20.5f Good 6/8 fig 100
    DATA for: Trainer 21% wins (18/87), last 14 days; Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs
- St Michael's Well (hrs_17394719804) | 6yo G | 163lb | OR 113 | draw 0 | jockey Oscar Palmer(3) | trainer Joel Parkinson & Sue Smith (14d 1/12) | headgear - | wind surgery | last run 32 days | form 661-42 | MARKET 12.5% | 09:00 median 6.50 | Matchbook 8.00
    DATA: model 9.5% | style Leader (led 38% of runs) | runs in data 2 | last 3: 31 Oct Wetherby Hurdle 16f Good 4/6 fig 102; 17 Nov Carlisle Hurdle 17f Soft 2/9 fig 110
    DATA for: Pace: may get an uncontested lead
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Bertie's Ballet (hrs_28903588) | 8yo G | 161lb | OR 111 | draw 0 | jockey Charlie Maggs | trainer Dianne Sayer (14d 0/3) | headgear - | last run 24 days | form 408-48 | MARKET 12.4% | 09:00 median 7.00 | Matchbook 7.60
    DATA: model 14.1% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 17 Apr Ayr Hurdle 16f Soft 8/15; 22 Oct Carlisle Hurdle 17f Good 4/7 fig 109; 25 Nov Wetherby Hurdle 19.5f Good 8/9
    DATA against: Last-run finishing speed -5.1% vs that field (faded)
- Kaskad Noe (hrs_53052398) | 5yo G | 164lb | OR 114 | draw 0 | jockey Ned Fox | trainer Venetia Williams (14d 3/20) | headgear - | last run 413 days | form /3361- | MARKET 11.8% | 09:00 median 7.50 | Matchbook 8.00
    comment: Won last time out, having finished third four starts back and a sixth two starts back, so this unexposed gelding looks open to further improvement, though he returns after a 413-day break and carries 164 lb.
    DATA: model 10.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 413-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Azahara Palace (hrs_35107583) | 6yo M | 161lb | OR 111 | draw 0 | jockey Oakley Brown(3) | trainer Adrian Keatley (14d 1/2) | headgear t | last run 24 days | form 527U-3 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 9.60
    comment: The risk is the 161 lb she carries, with a recent unseat two starts back also a blemish.
    DATA: model 11.3% | style Held up (led 3% of runs) | runs in data 6 | last 3: 17 May Hamilton Flat 9.2f Good 6/8; 17 Sep Ayr Flat 13.1f Soft 9/11; 25 Nov Wetherby Hurdle 19.5f Good 3/8 fig 111
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Fell or unseated in 1 of its last 4 jumps runs
- Mandarb (hrs_38338895) | 5yo G | 159lb | OR 109 | draw 0 | jockey Alice Stevens | trainer Micky Hammond & Becky Smith (14d 2/16) | headgear h | last run 24 days | form /712-5 | MARKET 9.0% | 09:00 median 9.50 | Matchbook 11.00
    comment: He has run over today's trip and going, and 24 days since his last run is fine.
    DATA: model 12.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 27 Mar Wetherby Hurdle 21.3f Good 2/16; 25 Nov Wetherby Hurdle 19.5f Good 5/8 fig 96
    DATA against: Best recent form figure 96, 14 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -2.4% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- Girl Friday (hrs_53147990) | 5yo M | 164lb | OR 114 | draw 0 | jockey Tom Midgley | trainer Michael & David Easterby (14d 1/15) | headgear - | last run 248 days | form 117- | MARKET 5.0% | 09:00 median 15.00 | Matchbook 22.00
    comment: Girl Friday won two starts back and again three starts back before a seventh last time out, but she returns after 248 days off and has only run over today's trip before, while 164 lb is a hefty burden.
    DATA: model 11.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 17 Mar Wetherby Hurdle 19.7f Good To Soft 1/6; 15 Apr Haydock Hurdle 21.2f Good 7/8
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -9.5% vs that field (faded); Returns from a 248-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Charlie's Glance (hrs_24028760) | 10yo G | 155lb | OR 105 | draw 0 | jockey Dillon Butler(10) | trainer Andrew Martin (14d 0/2) | headgear - | last run 876 days | form 47201/ | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    comment: The main risk is a huge 876-day absence, and he carries 155 lb.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 105, 6 lb below field average; Returns from a 876-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 10, older than most of this field

## 12:15 Haydock | race_id rac_32308043716 | Betway Free Bet Club 'Chasing Excellence' Beginners' Steeple Chase (GBB Race)
Chase | Class 3 | 2m3f203y | going Soft | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Lone leader - Mossy Fen Road is the only habitual front-runner and may be allowed an easy lead.
- Ubatuba (hrs_48289759) | 6yo G | 159lb | OR 136 | draw 0 | jockey Ben Sutton(5) | trainer Olly Murphy (14d 6/39) | headgear - | last run 20 days | form 1127-U | MARKET 38.5% | 09:00 median 2.38 | Matchbook 2.48
    comment: Back-to-back winners four and five starts back, then a second three starts back, give Ubatuba a strong recent profile, and he has run over today's trip and going before.
    DATA: model 9.5% | style Held up (led 4% of runs) | runs in data 4 | last 3: 14 Feb Haydock Hurdle 24.3f Good To Soft 2/9; 13 Mar Cheltenham Hurdle 24f Good To Soft 7/22; 29 Nov Ffos Las Chase 21.5f Good To Soft UR/9
    DATA for: Official rating 136, 8 lb above field average; Has won at this trip or further
    DATA against: Fell or unseated in 1 of its last 4 jumps runs
- Mossy Fen Road (hrs_39959409) | 6yo G | 159lb | OR 134 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/18) | headgear - | last run 21 days | form /112-6 | MARKET 23.7% | 09:00 median 3.75 | Matchbook 4.10
    comment: Top weight of 159 lb off 134 is a big ask, though he has run on today's going and is fit after 21 days.
    DATA: model 20.3% | style Leader (led 57% of runs) | runs in data 2 | last 3: 1 Feb Musselburgh Hurdle 15.6f Good To Soft 2/4; 28 Nov Newbury Hurdle 16.5f Good To Soft 6/8
    DATA for: Official rating 134, 6 lb above field average; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -6.9% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Gentleman Toboot (hrs_40095853) | 6yo G | 159lb | OR 127 | draw 0 | jockey Jack Tudor | trainer David Pipe (14d 1/14) | headgear t | wind surgery | last run 21 days | form 1137-9 | MARKET 11.2% | 09:00 median 7.50 | Matchbook 9.00
    DATA: model 11.7% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 7 Mar Sandown Hurdle 19.8f Soft 7/17; 28 Nov Newbury Hurdle 20.5f Good To Soft 9/17
    DATA against: Last-run finishing speed -4.7% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Authodidacte (hrs_34975549) | 6yo M | 152lb | OR 125 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 3/20) | headgear - | last run 252 days | form 1/14- | MARKET 10.3% | 09:00 median 9.00 | Matchbook 9.20
    comment: The one concern is a 252-day absence, which leaves fitness the main question.
    DATA: model 11.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Apr Chepstow Hurdle 16.1f Good To Soft 4/9
    DATA against: Returns from a 252-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Gee Force Flyer (hrs_47837139) | 6yo G | 159lb | OR 125 | draw 0 | jockey Kevin Brogan | trainer Olly Murphy (14d 6/39) | headgear - | last run 20 days | form 2231-4 | MARKET 9.2% | 09:00 median 9.00 | Matchbook 11.50
    DATA: model 31.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 7 Mar Sandown Hurdle 19.8f Soft 3/17; 22 Apr Perth Hurdle 20.2f Good 1/8; 29 Nov Ffos Las Chase 21.5f Good To Soft 4/9 fig 117
    DATA for: Has won at this trip or further; Good recent finishing positions
- Just Golden (hrs_47250952) | 6yo G | 159lb | OR 123 | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 18/87) | headgear t | last run 20 days | form 210-2F | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.50
    comment: Just Golden has run well in two of his last three completed starts, a second two starts back and a win four back, and he has run over today's trip and going before, so he's a solid threat; the main risk is that he fell last time out and carries 159 lb.
    DATA: model 15.3% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 14 Mar Uttoxeter Hurdle 23.3f Soft 12/17; 27 Oct Bangor-on-Dee Chase 20.5f Good To Soft 2/13 fig 122; 29 Nov Carlisle Chase 24.5f Good To Soft F/10
    DATA for: Trainer 21% wins (18/87), last 14 days
    DATA against: Official rating 123, 5 lb below field average; Fell or unseated in 1 of its last 5 jumps runs

## 12:50 Haydock | race_id rac_32308045653 | Read Paul Townend's Betway Blog Handicap Hurdle Race (Challenger Two Mile Hurdle Series Qualifier)
Hurdle | Class 3 | 1m7f144y | going Soft | Turf | 9 runners | rating band 0-130 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Japetus (hrs_49850451) | 5yo G | 162lb | OR 124 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 4/14) | headgear - | last run 336 days | form 1/114- | MARKET 28.7% | 09:00 median 3.00 | Matchbook 3.40 | CHECK (skip line 2.85)
    comment: Japetus won three on the spin before a fourth last time out, and he has run over today's trip and going, but a 336-day absence and 162 lb on his back make this a stiff ask on his return.
    DATA: model 10.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 17 Jan Haydock Hurdle 15.7f Good To Soft 4/6
    DATA for: Trainer 29% wins (4/14), last 14 days
    DATA against: Returns from a 336-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Our Boy Stan (hrs_48499283) | 5yo G | 156lb | OR 118 | draw 0 | jockey Callum Pritchard | trainer Ben Pauling (14d 5/19) | headgear - | wind surgery | last run 21 days | form /166-4 | MARKET 17.9% | 09:00 median 5.00 | Matchbook 5.30
    DATA: model 8.4% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 18 Apr Ayr Hurdle 21.4f Heavy 6/8; 28 Nov Newbury Hurdle 16.5f Good To Soft 4/8 fig 110
    DATA for: Trainer 26% wins (5/19), last 14 days
    DATA against: Best recent form figure 110, 9 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- Manuelito (hrs_31518466) | 6yo G | 168lb | OR 130 | draw 0 | jockey Jack Stenhouse(7) | trainer Philip Hobbs & Johnson White (14d 4/13) | headgear - | last run 25 days | form /1F-42 | MARKET 15.7% | 09:00 median 5.50 | Matchbook 6.20
    comment: Manuelito arrives in good heart after a second last time out, and he has run over today's trip and on this going before, with 25 days since that outing.
    DATA: model 16.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 6 Nov Aintree Hurdle 17f Good To Soft 4/7 fig 127; 24 Nov Southwell Hurdle 16f Good 2/8 fig 134
    DATA for: Best recent form figure 134, 15 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 130, 10 lb above field average; Trainer 31% wins (4/13), last 14 days
    DATA against: Carries 10 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- Virtual Rock (hrs_27343379) | 7yo G | 165lb | OR 127 | draw 0 | jockey Jack Tudor | trainer Des Donovan (14d 0/3) | headgear t | last run 24 days | form 8112V1 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 7.00
    DATA: model 9.0% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 14 Oct Wetherby Hurdle 19.5f Good To Firm 2/5 fig 113; 21 Nov Huntingdon Hurdle 16f Good 1/11 fig 128; 25 Nov Kempton (AW) Flat 12f Standard / Slow 6/8 fig 99
    DATA for: Best recent form figure 128, 9 lb above field average; Official rating 127, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- The Cistercian (hrs_53081168) | 6yo G | 160lb | OR 122 | draw 0 | jockey Charlie Hammond | trainer Stuart Edmunds (14d 0/7) | headgear - | wind surgery | last run 25 days | form U3U2-5 | MARKET 11.9% | 09:00 median 7.50 | Matchbook 8.00
    comment: The risk is a heavy 160 lb and a fifth last time, with two unseated rides in the last five.
    DATA: model 18.7% | style Held up (led 3% of runs) | runs in data 5 | last 3: 5 Mar Haydock Hurdle 18.9f Good To Soft UR/13; 25 Mar Hexham Hurdle 16.2f Soft 2/9; 24 Nov Southwell Hurdle 16f Good 5/8 fig 114
    DATA against: Best recent form figure 114, 5 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Fell or unseated in 2 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Go Dante (hrs_24078936) | 10yo G | 168lb | OR 130 | draw 0 | jockey Troy Walsh(7) | trainer Olly Murphy (14d 6/39) | headgear t | last run 239 days | form 10P75- | MARKET 3.6% | 09:00 median 23.00 | Matchbook 28.00
    comment: The main risk is a 239-day absence, with a fifth last time out and a seventh two starts back showing he's short of recent sharpness under 168 lb.
    DATA: model 14.4% | style Held up (led 8% of runs) | runs in data 4 | last 3: 7 Feb Newbury Hurdle 16.3f Heavy PU/15; 7 Mar Sandown Hurdle 16f Soft 7/18; 24 Apr Perth Hurdle 20.2f Good 5/7
    DATA for: Official rating 130, 10 lb above field average
    DATA against: Carries 10 lb more than average; Returns from a 239-day break; Pulled up in 1 of its last 4 jumps runs; Aged 10, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Saligo Bay (hrs_22399853) | 8yo G | 149lb | OR 111 | draw 0 | jockey Jonathan England | trainer Sam England (14d 3/11) | headgear - | last run 25 days | form -8PP68 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 29.00
    comment: Winless in his last five, Saligo Bay has finished eighth last time out and a sixth two starts back, with two pulled-up efforts before that, though he has run over today's trip and going and returns after 25 days.
    DATA: model 8.6% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 26 Sep Market Rasen Hurdle 16.6f Good PU/12; 18 Oct Sedgefield Hurdle 17f Good 6/9 fig 109; 24 Nov Southwell Hurdle 16f Good 8/8
    DATA for: Trainer 27% wins (3/11), last 14 days; Carries 9 lb less than average
    DATA against: Best recent form figure 109, 10 lb below field average; Official rating 111, 9 lb below field average; Poor recent finishing positions; Pulled up in 2 of its last 5 jumps runs
- Trade War (hrs_48112190) | 6yo G | 146lb | OR 108 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/34) | headgear h (1st time) | wind surgery | last run 323 days | form 4/484- | MARKET 2.3% | 09:00 median 29.00 | Matchbook 55.00
    comment: In his favour, he has run over today's trip and going, and a fourth three starts back shows he can be competitive.
    DATA: model 5.3% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 8 Jan Ffos Las Hurdle 20f Heavy 8/12; 30 Jan Ffos Las Hurdle 15.8f Heavy 4/8
    DATA for: Carries 12 lb less than average; First-time headgear
    DATA against: Official rating 108, 12 lb below field average; Trainer 0 wins from 34 runs, last 14 days; Returns from a 323-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Doyen Star (hrs_29522668) | 8yo G | 151lb | OR 113 | draw 0 | jockey Brian Hughes | trainer Mrs C. Williams (14d 0/34) | headgear - | last run 319 days | form 5P/74- | MARKET 2.1% | 09:00 median 41.00 | Matchbook 48.00
    comment: Winless in his last four, Doyen Star was a fourth last time out after being pulled up and beaten in the three runs before that, and returns after 319 days off with a yard 0/34 over the last fortnight. He has run over today's trip and going, but carrying 151 lb it is hard to fancy him.
    DATA: model 9.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 3 Feb Taunton Hurdle 16.5f Heavy 4/7
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 113, 7 lb below field average; Trainer 0 wins from 34 runs, last 14 days; Returns from a 319-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 1:25 Haydock | race_id rac_32308047590 | Betway Best Odds Guaranteed Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m0f67y | going Soft | Turf | 5 runners | rating band 0-130 | age 4yo+
DATA pace: Even - Two likely leaders (Escapeandevade, Falco des Pins). A fair, even gallop is most likely.
- Crest of Stars (hrs_47685050) | 5yo G | 153lb | OR 114 | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 1/18) | headgear t | last run 33 days | form 31-322 | MARKET 28.4% | 09:00 median 3.25 | Matchbook 3.45 | CHECK (skip line 3.09)
    comment: Crest of Stars arrives in cracking nick, second last time out and second again two starts back, with a win four starts back, and he has run over today's trip and going before. The risk is a 33-day absence, though 153 lb is a fair weight.
    DATA: model 24.1% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 20 May Warwick Hurdle 21f Good 3/7; 5 Nov Plumpton Chase 17f Good 2/3 fig 107; 16 Nov Plumpton Chase 17f Good 2/6 fig 116
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Billytherealbigred (hrs_37476579) | 6yo G | 168lb | OR 129 | draw 0 | jockey Toby Wynne | trainer Oliver Greenall & Josh Guerriero (14d 2/19) | headgear - | last run 8 days | form 1127/F | MARKET 26.0% | 09:00 median 3.50 | Matchbook 3.80
    comment: Billytherealbigred won twice in a row four and five starts back before a second three starts back, and he has run over today's trip and going before; back quickly after eight days, he looks a serious threat, though the fall last time out and top weight of 168 lb are the concern.
    DATA: model 11.3% | style Unknown | runs in data 1 | last 3: 11 Dec Bangor-on-Dee Chase 17.5f Soft F/11
    DATA for: Official rating 129, 11 lb above field average
    DATA against: Carries 10 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Escapeandevade (hrs_23433641) | 10yo G | 167lb | OR 128 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/18) | headgear p | last run 21 days | form P20-34 | MARKET 22.8% | 09:00 median 4.00 | Matchbook 4.30
    DATA: model 22.8% | style Leader (led 79% of runs) | runs in data 6 | last 3: 30 Apr Punchestown Chase 16.3f Yielding 12/20; 22 Oct Ffos Las Chase 16f Soft 3/6 fig 130; 28 Nov Newbury Chase 16.5f Good 4/11 fig 121
    DATA for: Best recent form figure 130, 15 lb above field average; Official rating 128, 10 lb above field average
    DATA against: Carries 9 lb more than average; Pulled up in 1 of its last 5 jumps runs; Aged 10, older than most of this field
- Falco des Pins (hrs_37381309) | 6yo G | 142lb | OR 100 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 3/20) | headgear - | last run 26 days | form 112-46 | MARKET 17.9% | 09:00 median 5.00 | Matchbook 5.60
    comment: In his favour, he has run over today's trip and going before, and he is fit after 26 days off.
    DATA: model 18.9% | style Prominent (led 54% of runs) | runs in data 6 | last 3: 14 Mar Fontwell Chase 17.8f Soft 2/4; 27 Oct Bangor-on-Dee Chase 17.5f Good To Soft 4/9 fig 100; 23 Nov Bangor-on-Dee Chase 17.5f Good To Soft 6/8
    DATA for: Has won at this trip or further; Carries 16 lb less than average
    DATA against: Best recent form figure 100, 15 lb below field average; Official rating 100, 18 lb below field average
- Out of Office (hrs_28824810) | 8yo G | 160lb | OR 121 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/34) | headgear h | last run 327 days | form F2/34- | MARKET 4.9% | 09:00 median 19.00 | Matchbook 20.00
    DATA: model 22.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 26 Jan Hereford Hurdle 16.2f Soft 4/6
    DATA against: Trainer 0 wins from 34 runs, last 14 days; Last-run finishing speed -2.3% vs that field (faded); Returns from a 327-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 2:00 Haydock | race_id rac_32308049527 | Betway Mares' Novices' Hurdle (Listed Race) (Registered As The Abram Hurdle) (GBB Race)
Hurdle | Class 1 | 2m2f191y | going Soft | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Switch From Diesel (hrs_36908144) | 7yo M | 154lb | OR 129 | draw 0 | jockey Conor Stone-Walsh | trainer Ross O'Sullivan (14d 3/15) | headgear - | last run 20 days | form -11224 | MARKET 38.7% | 09:00 median 2.38 | Matchbook 2.54
    DATA: model 22.0% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 3 Oct Gowran Park Hurdle 16.3f Good To Yielding 2/6; 30 Oct Down Royal (IRE) Hurdle 17f Good To Yielding 2/7 fig 129; 29 Nov Fairyhouse (IRE) Hurdle 16f Yielding 4/6 fig 116
    DATA for: Best recent form figure 129, 18 lb above field average; Trainer 20% wins (3/15), last 14 days; Good recent finishing positions
- Lune Brillante (hrs_56559398) | 5yo M | 154lb | OR 127 | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 18/87) | headgear - | last run 40 days | form 160-11 | MARKET 26.6% | 09:00 median 3.50 | Matchbook 3.65
    DATA: model 30.7% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 7 Mar Sandown NH Flat 16f Soft 10/10; 21 Oct Worcester Hurdle 16f Good To Soft 1/10 fig 104; 9 Nov Stratford Hurdle 22f Good To Soft 1/6 fig 115
    DATA for: Best recent form figure 115, 4 lb above field average; Trainer 21% wins (18/87), last 14 days; Has won at this trip or further; Good recent finishing positions
- Boombox (hrs_50433243) | 5yo M | 154lb | OR 117 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/18) | headgear - | last run 21 days | form 3-2213 | MARKET 18.1% | 09:00 median 5.00 | Matchbook 5.50
    DATA: model 15.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 21 Oct Worcester Hurdle 16f Good To Soft 2/9 fig 119; 14 Nov Uttoxeter Hurdle 20f Good 1/7 fig 109; 28 Nov Newbury Hurdle 16.5f Good To Soft 3/10 fig 111
    DATA for: Best recent form figure 119, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Official rating 117, 7 lb below field average
- Perfect Package (hrs_17395401926) | 5yo M | 154lb | OR - | draw 0 | jockey Callum Pritchard | trainer Ben Pauling (14d 5/19) | headgear - | last run 26 days | form 3/1 | MARKET 11.0% | 09:00 median 8.00 | Matchbook 9.40
    DATA: model 9.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 23 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 1/12 fig 108
    DATA for: Trainer 26% wins (5/19), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Highbourne Karisma (hrs_17394657224) | 5yo M | 154lb | OR - | draw 0 | jockey Ned Fox | trainer Tom Symonds (14d 1/6) | headgear t | last run 41 days | form 2 | MARKET 3.9% | 09:00 median 23.00 | Matchbook 26.00
    DATA: model 8.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Nov Sandown Hurdle 16f Good 2/7 fig 97
    DATA against: Best recent form figure 97, 14 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Mysti Meadow (hrs_59246943) | 5yo M | 154lb | OR - | draw 0 | jockey Brian Hughes | trainer Mel Rowley (14d 1/7) | headgear - | last run 26 days | form 54-4 | MARKET 1.7% | 09:00 median 51.00 | Matchbook 65.00
    DATA: model 13.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 22 Apr Ludlow NH Flat 15.8f Good 4/14; 23 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 4/12 fig 98
    DATA against: Best recent form figure 98, 13 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 2:38 Haydock | race_id rac_32308051464 | Betway Tommy Whittle Handicap Steeple Chase (GBB Race)
Chase | Class 2 | 3m1f125y | going Soft | Turf | 8 runners | rating band 0-145 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Chasingouttheblues (hrs_39431483) | 7yo G | 153lb | OR 130 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/16) | headgear p | last run 28 days | form 115-41 | MARKET 22.2% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    comment: Chasingouttheblues won last time out and has three wins in his last five starts, with a fourth and a fifth in between, and he has run over today's trip and going.
    DATA: model 24.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 18 Apr Ayr Chase 31.8f Heavy 5/16; 15 Oct Perth Chase 24f Soft 4/6 fig 118; 21 Nov Haydock Chase 25.5f Good 1/6 fig 125
    DATA for: Best recent form figure 125, 6 lb above field average; Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further
- Thomas Mor (hrs_27997151) | 9yo G | 170lb | OR 147 | draw 0 | jockey Jack Stenhouse(7) | trainer Philip Hobbs & Johnson White (14d 4/13) | headgear - | last run 283 days | form 0/128- | MARKET 19.1% | 09:00 median 4.50 | Matchbook 5.20
    comment: Thomas Mor won three starts back and was second two runs ago, form that stands out in this field, and he has run over today's trip and going before.
    DATA: model 10.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Mar Cheltenham Chase 25f Good 9/14
    DATA for: Official rating 147, 19 lb above field average; Trainer 31% wins (4/13), last 14 days
    DATA against: Carries 18 lb more than average; Returns from a 283-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Tanganyika (hrs_24568712) | 8yo G | 157lb | OR 134 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 3/20) | headgear - | wind surgery | last run 14 days | form /5PP-F | MARKET 17.3% | 09:00 median 4.50 | Matchbook 6.40
    comment: The big risk is his form, though: he fell last time, was pulled up in his two runs before that, and is yet to win in his last four.
    DATA: model 5.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 5 Dec Sandown Chase 28.5f Good To Soft F/9
    DATA for: Official rating 134, 6 lb above field average
    DATA against: Carries 5 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Jasmin de Grugy (hrs_34361614) | 7yo G | 152lb | OR 129 | draw 0 | jockey Richie McLernon | trainer Anthony Honeyball (14d 1/18) | headgear tp | last run 43 days | form 4F1P-0 | MARKET 10.2% | 09:00 median 9.00 | Matchbook 9.60
    comment: Jasmin de Grugy won three starts back but has been unplaced last time out and pulled up before that, so his form is patchy.
    DATA: model 15.9% | style Held up (led 3% of runs) | runs in data 4 | last 3: 28 Feb Doncaster Chase 26f Soft 1/8; 2 May Punchestown Chase 31.3f Yielding PU/19; 6 Nov Aintree Chase 25f Good To Soft 11/12 fig 123
    DATA for: Best recent form figure 123, 4 lb above field average; Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Last-run finishing speed -2.9% vs that field (faded); Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Jig's Forge (hrs_34788775) | 7yo G | 156lb | OR 133 | draw 0 | jockey Callum Pritchard | trainer Ben Pauling (14d 5/19) | headgear p (1st time) | last run 21 days | form /315-0 | MARKET 9.9% | 09:00 median 9.00 | Matchbook 9.80
    comment: The main risk is an unplaced effort last time out, plus 156 lb to carry.
    DATA: model 14.6% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 7 Feb Newbury Chase 23.4f Heavy 5/10; 28 Nov Newbury Hurdle 20.5f Good To Soft 14/17
    DATA for: Trainer 26% wins (5/19), last 14 days; First-time headgear
    DATA against: Last-run finishing speed -6.9% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Jacks Parrot (hrs_35015645) | 7yo G | 142lb | OR 116 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 2/19) | headgear tb | last run 15 days | form 243-55 | MARKET 8.6% | 09:00 median 11.00 | Matchbook 11.00
    comment: Winless in his last five and beaten into fifth on each of his last two outings, Jacks Parrot is hard to fancy, though a third and a second earlier in that run, plus experience of today's trip and going, keep him in the picture at 142 lb.
    DATA: model 12.9% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 4 Apr Haydock Chase 25.6f Good 3/11; 15 May Aintree Chase 25f Good 5/7; 4 Dec Uttoxeter Chase 24f Good To Soft 5/9 fig 111
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 111, 8 lb below field average; Official rating 116, 12 lb below field average
- Howaya Now (hrs_29326878) | 8yo G | 142lb | OR 116 | draw 0 | jockey Harry Bannister | trainer Richard Bandey (14d 1/5) | headgear - | last run 387 days | form 52/13- | MARKET 7.8% | 09:00 median 12.00 | Matchbook 12.50
    comment: Carrying 142 lb off 116 is a stiff ask.
    DATA: model 8.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days; Carries 10 lb less than average
    DATA against: Official rating 116, 12 lb below field average; Returns from a 387-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Fortunedefortunata (hrs_28838257) | 9yo G | 143lb | OR 120 | draw 0 | jockey Charlie Maggs | trainer Patrick Morris (14d 3/12) | headgear p | last run 28 days | form PF39-5 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 21.00
    DATA: model 7.0% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 15 Apr Haydock Chase 28.4f Good 3/11; 24 Apr Perth Chase 30.6f Good 9/11; 21 Nov Haydock Chase 25.5f Good 5/6 fig 116
    DATA for: Trainer 25% wins (3/12), last 14 days; Carries 9 lb less than average
    DATA against: Official rating 120, 8 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs

## 3:15 Haydock | race_id rac_32308053401 | Betway Merry Christmas Everyone Handicap Hurdle Race (Challenger Stayers' Hurdle Series Qualifier)
Hurdle | Class 3 | 3m0f58y | going Soft | Turf | 7 runners | rating band 0-130 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Western Monkey (hrs_38580591) | 7yo G | 162lb | OR 124 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/18) | headgear - | last run 22 days | form 11-75 | MARKET 27.5% | 09:00 median 3.25 | Matchbook 3.50 | CHECK (skip line 3.09)
    comment: Western Monkey won twice in his last four starts, a winner three and four starts back, but he has since finished a seventh then a fifth last time out, and he carries 162 lb off 124.
    DATA: model 10.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 5 Nov Newbury Hurdle 24.5f Good To Soft 7/16 fig 122; 27 Nov Newbury Hurdle 24.5f Good To Soft 5/13 fig 122
    DATA for: Best recent form figure 122, 5 lb above field average; Last-run finishing speed +5.9% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Serious Chat (hrs_41171837) | 7yo G | 167lb | OR 129 | draw 0 | jockey Harry Brown(7) | trainer Donald McCain (14d 1/19) | headgear p | last run 28 days | form 1-0325 | MARKET 16.6% | 09:00 median 5.50 | Matchbook 5.70
    comment: Serious Chat arrives in solid recent form, a second two starts back and a third three starts back around a fifth last time out, and he has run over today's trip and on the going.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 25 Sep Worcester Chase 23f Good 3/4; 31 Oct Ayr Hurdle 24.5f Good To Soft 2/7 fig 127; 21 Nov Haydock Hurdle 24.5f Good 5/9 fig 125
    DATA for: Best recent form figure 127, 10 lb above field average; Official rating 129, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -2.2% vs that field (faded); Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Blue Carpet (hrs_45759602) | 6yo G | 170lb | OR 132 | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 18/87) | headgear - | last run 23 days | form 1212-F | MARKET 15.8% | 09:00 median 5.00 | Matchbook 6.80
    comment: The one concern is that he fell last time out, 23 days ago.
    DATA: model 21.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 26 Feb Wetherby Hurdle 24.1f Soft 1/10; 4 Apr Haydock Hurdle 24.3f Good 2/9; 26 Nov Lingfield Chase 20f Good F/6
    DATA for: Official rating 132, 9 lb above field average; Trainer 21% wins (18/87), last 14 days; Has won at this trip or further
    DATA against: Carries 9 lb more than average; Fell or unseated in 1 of its last 3 jumps runs
- Libre de Choeur (hrs_39959381) | 6yo G | 154lb | OR 116 | draw 0 | jockey Richie McLernon | trainer Clive Boultbee-Brooks (14d 0/8) | headgear - | last run 58 days | form 2616-3 | MARKET 12.6% | 09:00 median 7.00 | Matchbook 7.80
    comment: Third last time out, and a winner three starts back, but Libre de Choeur is hard to fancy after 58 days off, having finished sixth two starts back.
    DATA: model 14.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 20 Feb Ffos Las Hurdle 23.9f Heavy 1/7; 28 Mar Uttoxeter Hurdle 23.3f Good To Soft 6/11; 22 Oct Ffos Las Hurdle 24f Soft 3/8 fig 113
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 116, 7 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Anglers Crag (hrs_20831608) | 11yo G | 160lb | OR 122 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 4/14) | headgear t | last run 301 days | form PP/11- | MARKET 12.2% | 09:00 median 7.00 | Matchbook 8.20
    comment: The one concern is a 301-day absence, plus 160 lb on his back.
    DATA: model 24.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Feb Newcastle Chase 33.3f Good To Soft 1/10
    DATA for: Trainer 29% wins (4/14), last 14 days; Last-run finishing speed +4.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 301-day break; Lightly raced: 1 run in our data, so the model has little to go on; Aged 11, older than most of this field
- Saint Palais (hrs_21387261) | 9yo G | 153lb | OR 115 | draw 0 | jockey Harry Bannister | trainer Richard Bandey (14d 1/5) | headgear p (1st time) | last run 58 days | form 5774-6 | MARKET 8.4% | 09:00 median 11.00 | Matchbook 11.50
    comment: The risk is a winless run in his last five, with a sixth last time out, a fourth two starts back and 58 days off.
    DATA: model 7.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 17 Feb Newbury Chase 23.4f Soft 7/8; 16 Mar Ffos Las Chase 23.8f Soft 4/8; 22 Oct Ffos Las Hurdle 24f Soft 6/8 fig 105
    DATA for: Trainer 20% wins (1/5), last 14 days; Carries 8 lb less than average; First-time headgear
    DATA against: Best recent form figure 105, 12 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Official rating 115, 8 lb below field average; Last-run finishing speed -2.9% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Limerick Star (hrs_40920299) | 6yo G | 160lb | OR 122 | draw 0 | jockey Callum Pritchard | trainer Philip Hobbs & Johnson White (14d 4/13) | headgear b (1st time) | last run 21 days | form 3431-P | MARKET 7.0% | 09:00 median 13.00 | Matchbook 14.00
    comment: His win two starts back and a third three starts back offer some hope, while 21 days since his last run is no concern, but 160 lb is a hefty burden.
    DATA: model 12.9% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 1 Mar Ffos Las Hurdle 20f Heavy 3/9; 28 Mar Uttoxeter Hurdle 23.3f Good To Soft 1/6; 28 Nov Bangor-on-Dee Chase 24f Soft PU/12
    DATA for: Trainer 31% wins (4/13), last 14 days; First-time headgear
    DATA against: Pulled up in 1 of its last 5 jumps runs
