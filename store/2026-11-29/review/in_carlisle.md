# Card review packet: Carlisle, 2026-11-29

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
{"meeting": "carlisle", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:10 Carlisle | race_id rac_32305920764 | Army Benevolent Fund Supporting Elderly Care 'Chasing Excellence' Novices' Steeple Chase (GBB Race)
Chase | Class 3 | 1m7f207y | going Good To Soft | Turf | 3 runners | rating band - | age 4yo+
DATA pace: Lone leader - Sinnatra is the only habitual front-runner and may be allowed an easy lead.
- Act of Innocence (hrs_40225010) | 6yo G | 158lb | OR 149 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/25) | headgear - | last run 263 days | form /1212- | MARKET 52.1% | 09:00 median 1.80 | Matchbook 1.88
    DATA: model 37.9% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 5 Feb Huntingdon Hurdle 19.6f Soft 1/6; 11 Mar Cheltenham Hurdle 21f Good 2/21
    DATA for: Official rating 149, 5 lb above field average; Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 263-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Sinnatra (hrs_47098443) | 6yo G | 164lb | OR 151 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/112) | headgear h | last run 46 days | form 3152-1 | MARKET 34.5% | 09:00 median 2.63 | Matchbook 2.92
    DATA: model 35.5% | style Leader (led 57% of runs) | runs in data 6 | last 3: 13 Mar Cheltenham Hurdle 16.8f Good To Soft 5/23; 10 Apr Aintree Hurdle 16.5f Good To Soft 2/6; 14 Oct Ffos Las Chase 16f Soft 1/5 fig 146
    DATA for: Official rating 151, 7 lb above field average; Trainer 25% wins (28/112), last 14 days; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Upon Tweed (hrs_49850437) | 6yo G | 158lb | OR 132 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/12) | headgear - | last run 363 days | form 1/11- | MARKET 13.4% | 09:00 median 6.50 | Matchbook 7.60
    DATA: model 26.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Official rating 132, 12 lb below field average; Returns from a 363-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 12:40 Carlisle | race_id rac_32305924638 | Army Benevolent Fund Supporting Mental Health Handicap Hurdle Race (Challenger Two Mile Hurdle Series Qualifier)
Hurdle | Class 3 | 2m1f | going Good To Soft | Turf | 3 runners | rating band 0-135 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Harry Lowes (hrs_49974281) | 5yo G | 168lb | OR 128 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/112) | headgear h (1st time) | last run 14 days | form 3512-0 | MARKET 55.7% | 09:00 median 1.67 | Matchbook 1.76
    comment: Harry Lowes won three starts back and was a second two runs ago, so his recent form is solid, and he's fit after just 14 days off.
    DATA: model 45.7% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 25 Feb Bangor-on-Dee Hurdle 16.7f Soft 1/5; 10 Apr Aintree Hurdle 16.5f Good To Soft 3/21; 15 Nov Cheltenham Hurdle 16.5f Good 12/17
    DATA for: Official rating 128, 8 lb above field average; Trainer 25% wins (28/112), last 14 days; Has won at this trip or further; Good recent finishing positions; First-time headgear
    DATA against: Carries 8 lb more than average
- Mr McLoughlan (hrs_50433229) | 6yo G | 163lb | OR 123 | draw 0 | jockey Brian Hughes | trainer Adrian Keatley (14d 1/8) | headgear h | last run 58 days | form 736-61 | MARKET 36.9% | 09:00 median 2.50 | Matchbook 2.68
    comment: The main risk is the 58-day layoff, plus 163 lb on his back.
    DATA: model 31.7% | style Held up (led 5% of runs) | runs in data 6 | last 3: 4 Apr Haydock Hurdle 15.7f Good 6/11; 9 May Haydock Hurdle 15.7f Good To Soft 6/16; 2 Oct Hexham Hurdle 16.2f Good 1/7
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Trust Me Nate (hrs_28295183) | 8yo G | 148lb | OR 108 | draw 0 | jockey Conor O'Farrell | trainer John Dawson (14d 1/1) | headgear - | last run 658 days | form P2P11/ | MARKET 7.5% | 09:00 median 11.00 | Matchbook 14.50
    DATA: model 22.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 108, 12 lb below field average; Returns from a 658-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:10 Carlisle | race_id rac_32305916890 | Army Benevolent Fund British EBF 'National Hunt' Novices' Hurdle Race (Qualifier) (GBB Race)
Hurdle | Class 4 | 2m3f61y | going Good To Soft | Turf | 8 runners | rating band - | age 4-6yo
DATA pace: Lone leader - Farfromaway is the only habitual front-runner and may be allowed an easy lead.
- Keops des Bordes (hrs_40095811) | 6yo G | 160lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/112) | headgear - | last run 28 days | form 12/4-1 | MARKET 49.0% | 09:00 median 1.80 | Matchbook 1.84
    DATA: model 34.9% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 18 Apr Ayr NH Flat 16f Heavy 4/9; 1 Nov Carlisle Hurdle 20f Good To Soft 1/8 fig 110
    DATA for: Best recent form figure 110, 4 lb above field average; Trainer 25% wins (28/112), last 14 days; Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Farfromaway (hrs_17394126337) | 5yo G | 160lb | OR - | draw 0 | jockey Danny McMenamin | trainer Joel Parkinson & Sue Smith (14d 0/16) | headgear - | last run 16 days | form 211-51 | MARKET 27.7% | 09:00 median 2.94 | Matchbook 3.55
    DATA: model 28.4% | style Leader (led 38% of runs) | runs in data 2 | last 3: 22 Oct Carlisle Hurdle 17f Good 5/13 fig 106; 13 Nov Sedgefield Hurdle 21f Good 1/3 fig 109
    DATA for: Last-run finishing speed +6.9% vs that field (finished strongly); Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Dream On Mick (hrs_58565388) | 5yo G | 160lb | OR - | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/15) | headgear - | last run 214 days | form P11P- | MARKET 17.9% | 09:00 median 4.00 | Matchbook 6.00
    DATA: model 8.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 4 Apr Carlisle Hurdle 19.3f Good 1/10; 29 Apr Punchestown Hurdle 23.9f Yielding PU/14
    DATA for: Has won at this trip or further
    DATA against: Returns from a 214-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Don't Tell Dougie (hrs_62516566) | 4yo G | 153lb | OR - | draw 0 | jockey Conor O'Farrell | trainer John Dawson (14d 1/1) | headgear - | last run 28 days | form 45-5 | MARKET 2.2% | 09:00 median 32.50 | Matchbook 60.00
    DATA: model 4.7% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 13 Mar Doncaster NH Flat 16.6f Good To Soft 4/6; 2 Apr Kelso NH Flat 16.2f Good 5/6; 1 Nov Carlisle Hurdle 20f Good To Soft 5/8 fig 98
    DATA against: Best recent form figure 98, 8 lb below field average
- Jet To London (hrs_17395003500) | 5yo G | 154lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/13) | headgear - | last run 23 days | form /541-6 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    DATA: model 11.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 6 Nov Hexham Hurdle 20f Good 6/9
    DATA against: Last-run finishing speed -2.0% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Mr Trip (hrs_17396184176) | 4yo G | 153lb | OR - | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 0/20) | headgear - | last run - days | form - | MARKET 0.9% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 6.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Starlet du Brizais (hrs_17393405624) | 4yo F | 146lb | OR - | draw 0 | jockey Brian Hughes | trainer Philip Kirby (14d 2/15) | headgear - | last run 23 days | form 4-3747 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 290.00
    DATA: model 2.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 7 Oct Sedgefield NH Flat 16.8f Good 7/7; 30 Oct Wetherby Hurdle 19.5f Good 4/5; 6 Nov Hexham Hurdle 20f Good 7/9
    DATA against: Last-run finishing speed -7.2% vs that field (faded)
- Forbidden Cargo (hrs_17395067123) | 5yo G | 154lb | OR - | draw 0 | jockey Tom Midgley(3) | trainer Mark Walford (14d 2/13) | headgear - | last run 23 days | form P | MARKET 0.4% | 09:00 median 201.00 | Matchbook 390.00
    DATA: model 3.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 6 Nov Hexham Hurdle 20f Good PU/9
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 1:40 Carlisle | race_id rac_32305918827 | Army Benevolent Fund Supporting Independent Living Conditional Jockeys' Handicap Hurdle Race (Go North Cab On Target Series Qualifier)
Hurdle | Class 4 | 2m3f61y | going Good To Soft | Turf | 10 runners | rating band 0-110 | age 4yo+
DATA pace: Even - Two likely leaders (Bel Amigo, Punxsutawney Phil). A fair, even gallop is most likely.
- Like Minded (hrs_58535295) | 5yo G | 168lb | OR 110 | draw 0 | jockey Jack Power | trainer Lucinda Russell & Michael Scudamore (14d 2/29) | headgear t | wind surgery | last run 281 days | form 432- | MARKET 20.2% | 09:00 median 4.00 | Matchbook 5.00 | CHECK (skip line 3.80)
    comment: The main risk is a 281-day layoff, and he also carries 168 lb off an official mark of 110.
    DATA: model 22.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 2 Jan Ayr Hurdle 16f Soft 3/13; 21 Feb Newcastle Hurdle 16.9f Good To Soft 2/12
    DATA for: Official rating 110, 7 lb above field average; Last-run finishing speed +5.9% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 7 lb more than average; Returns from a 281-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Aire Spray (hrs_38131387) | 6yo G | 165lb | OR 107 | draw 0 | jockey Oscar Palmer(6) | trainer Joel Parkinson & Sue Smith (14d 0/16) | headgear p | last run 24 days | form 215-14 | MARKET 16.8% | 09:00 median 5.00 | Matchbook 5.70
    comment: He has run over today's trip and returns after 24 days, yet 165 lb on an official mark of 107 is a hefty burden to fancy him with.
    DATA: model 12.6% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 15 Mar Market Rasen Hurdle 23.1f Good To Soft 5/6; 27 Oct Bangor-on-Dee Hurdle 23f Good 1/9 fig 105; 5 Nov Newcastle Hurdle 24f Good 4/8 fig 99
    DATA for: Best recent form figure 105, 5 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 4 runs
- Lady Phoebe (hrs_37193296) | 5yo M | 149lb | OR 91 | draw 0 | jockey Joshua Thompson | trainer Adam Nicol (14d 1/7) | headgear - | last run 23 days | form 44-814 | MARKET 14.4% | 09:00 median 6.00 | Matchbook 6.60
    comment: Lady Phoebe was fourth last time out, and a winner two starts back, but she has finished fourth in two of her other recent runs and eighth three starts back, and carrying 149 lb leaves plenty to prove.
    DATA: model 14.2% | style Prominent (led 4% of runs) | runs in data 11 | last 3: 30 Sep Catterick Flat 15.9f Good 3/9; 22 Oct Carlisle Hurdle 20f Good 1/13 fig 90; 6 Nov Hexham Hurdle 23.5f Good 4/10 fig 88
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average
    DATA against: Best recent form figure 90, 10 lb below field average; Official rating 91, 12 lb below field average
- Bel Amigo (hrs_34470744) | 7yo G | 166lb | OR 108 | draw 0 | jockey Dominic Hislop(8) | trainer N. W. Alexander (14d 0/11) | headgear t | last run 38 days | form 25F-65 | MARKET 13.4% | 09:00 median 6.50 | Matchbook 7.00
    comment: The main risk is a 166 lb burden after 38 days off and no win in recent form.
    DATA: model 9.2% | style Leader (led 79% of runs) | runs in data 4 | last 3: 1 Feb Musselburgh Hurdle 23.8f Good To Soft F/13; 23 Sep Perth Hurdle 20.2f Good 6/12; 22 Oct Carlisle Hurdle 17f Good 5/7 fig 103
    DATA for: Official rating 108, 5 lb above field average
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 5 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Summergrounds (hrs_24638698) | 10yo G | 165lb | OR 107 | draw 0 | jockey Ella McGarry(10) | trainer Nicky Richards (14d 2/12) | headgear - | last run 36 days | form -34332 | MARKET 12.2% | 09:00 median 7.00 | Matchbook 8.00
    comment: Summergrounds is consistent, finishing second last time out, then a third two starts back and another third three starts back, yet he is winless in his last five.
    DATA: model 14.8% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 15 Aug Perth Hurdle 20.2f Good 3/9; 23 Sep Perth Hurdle 20.2f Good 3/12; 24 Oct Kelso Hurdle 22.5f Good 2/9 fig 105
    DATA for: Best recent form figure 105, 5 lb above field average; Good recent finishing positions
    DATA against: Aged 10, older than most of this field
- Panhandle Slim (hrs_35243355) | 7yo G | 167lb | OR 109 | draw 0 | jockey Harry Brown(8) | trainer Donald McCain (14d 2/33) | headgear - | last run 735 days | form 13277/ | MARKET 8.2% | 09:00 median 11.00 | Matchbook 11.50
    comment: The big risk is a 735-day absence, with two sevenths in his last two outings.
    DATA: model 8.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 109, 6 lb above field average
    DATA against: Carries 6 lb more than average; Returns from a 735-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Tigga Time (hrs_35136871) | 7yo G | 158lb | OR 100 | draw 0 | jockey Benjamin Macey | trainer Rebecca Menzies (14d 0/20) | headgear - | last run 235 days | form 51797- | MARKET 7.4% | 09:00 median 12.00 | Matchbook 13.00
    comment: Tigga Time won four starts back but has since finished seventh, ninth and seventh, and he returns after 235 days off, with a stable that is 0/20 in the last 14 days.
    DATA: model 6.4% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 27 Feb Doncaster Hurdle 19.4f Good To Soft 9/12; 8 Apr Fontwell Hurdle 19.1f Good To Soft 7/8
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Last-run finishing speed -9.3% vs that field (faded); Returns from a 235-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Punxsutawney Phil (hrs_23706921) | 9yo G | 165lb | OR 107 | draw 0 | jockey Tom Midgley | trainer Mark Walford (14d 2/13) | headgear p | last run 23 days | form 42/P75 | MARKET 5.1% | 09:00 median 13.00 | Matchbook 24.00
    comment: Fit after 23 days off, Punxsutawney Phil has run over today's trip and was fifth last time out, with a second four starts back the pick of his recent form.
    DATA: model 6.7% | style Leader (led 23% of runs) | runs in data 5 | last 3: 10 Oct Chepstow Hurdle 23.6f Good To Soft PU/17; 24 Oct Kelso Hurdle 22.5f Good 7/9 fig 106; 6 Nov Hexham Hurdle 20f Good 5/9 fig 107
    DATA for: Best recent form figure 107, 7 lb above field average
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Jolyjump (hrs_38188808) | 7yo G | 150lb | OR 92 | draw 0 | jockey Ben Smith(3) | trainer R. Mike Smith (14d 0/2) | headgear p | last run 29 days | form /48-97 | MARKET 1.7% | 09:00 median 51.00 | Matchbook 70.00
    comment: Jolyjump is winless in his last four, finishing seventh last time out, a ninth two starts back and an eighth three starts back, so he is hard to fancy under 150 lb.
    DATA: model 2.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 24 Sep Perth Hurdle 20.2f Good 9/12; 31 Oct Ayr Hurdle 16f Good To Soft 7/9 fig 89
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 89, 11 lb below field average; Official rating 92, 11 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Nitty Gritty (hrs_39941167) | 6yo G | 154lb | OR 96 | draw 0 | jockey Conor Rabbitt | trainer Kevin Hunter (14d 0/0) | headgear - | last run 20 days | form P-2U7P | MARKET 0.7% | 09:00 median 126.00 | Matchbook 170.00
    comment: Nitty Gritty has been patchy lately, pulled up last time out and a seventh two starts back, though a second four starts back shows ability, and he has run over today's trip.
    DATA: model 3.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 16 May Uttoxeter Hurdle 19.9f Good UR/12; 28 May Market Rasen Hurdle 20.6f Good 7/7; 9 Nov Carlisle Hurdle 17f Good To Soft PU/14
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 96, 7 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 2 of its last 5 jumps runs

## 2:10 Carlisle | race_id rac_32305922701 | Army Benevolent Fund Supporting Education Employability Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 3m110y | going Good To Soft | Turf | 10 runners | rating band 0-125 | age 4yo+
DATA pace: Strong pace - 4 habitual front-runners (Hudson de Grugy, Hello Judge, Big John Wayne, Hawthorn Street). A contested lead should set things up for horses coming from behind.
- Just Golden (hrs_47250952) | 6yo G | 166lb | OR 123 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/112) | headgear t | last run 33 days | form 3210-2 | MARKET 33.4% | 09:00 median 2.63 | Matchbook 2.72
    comment: Just Golden was second last time out and has a win three starts back in a solid recent sequence, though he was unplaced two runs ago and returns after 33 days off.
    DATA: model 13.9% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 7 Feb Warwick Hurdle 19f Heavy 1/7; 14 Mar Uttoxeter Hurdle 23.3f Soft 12/17; 27 Oct Bangor-on-Dee Chase 20.5f Good To Soft 2/13 fig 122
    DATA for: Best recent form figure 122, 8 lb above field average; Official rating 123, 5 lb above field average; Trainer 25% wins (28/112), last 14 days; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Big John Wayne (hrs_33275004) | 8yo G | 163lb | OR 120 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 2/29) | headgear - | last run 225 days | form /5312- | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.20
    comment: The main risk is a 225-day layoff, plus 163 lb to carry.
    DATA: model 15.8% | style Leader (led 54% of runs) | runs in data 4 | last 3: 23 Feb Ayr Chase 20.5f Soft 3/7; 25 Mar Hexham Chase 20.1f Soft 1/5; 18 Apr Ayr Chase 24.1f Heavy 2/11
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 225-day break; Pace: likely to be taken on for the lead
- Hawthorn Street (hrs_35148932) | 7yo G | 156lb | OR 113 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/36) | headgear - | last run 226 days | form /414P- | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.40
    comment: Hawthorn Street was pulled up last time out and returns after 226 days off, which makes him hard to fancy, though he did win three starts back and has run over today's trip.
    DATA: model 11.0% | style Leader (led 23% of runs) | runs in data 4 | last 3: 9 Feb Catterick Hurdle 25.3f Soft 1/7; 17 Mar Wetherby Hurdle 24.1f Good To Soft 4/10; 17 Apr Ayr Hurdle 24.3f Soft PU/15
    DATA for: Has won at this trip or further
    DATA against: Returns from a 226-day break; Pulled up in 1 of its last 4 jumps runs; First run over fences in our data; Pace: likely to be taken on for the lead
- Sunset Hill (hrs_40647103) | 7yo M | 150lb | OR 107 | draw 0 | jockey Nathan Moscrop | trainer Susan Corbett (14d 1/11) | headgear - | last run 23 days | form 4-2364 | MARKET 9.4% | 09:00 median 9.20 | Matchbook 10.00
    comment: Winless in her last five, Sunset Hill was fourth last time out after a sixth two starts back, and she has run over today's trip, but carrying 150 lb she looks tough to fancy.
    DATA: model 7.2% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 19 May Hexham Hurdle 20.1f Good 3/10; 13 Jun Hexham Hurdle 20.1f Good 6/8; 6 Nov Hexham Hurdle 20f Good 4/9 fig 112
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +2.3% vs that field (finished strongly); Carries 11 lb less than average
    DATA against: Official rating 107, 11 lb below field average
- Hello Judge (hrs_22625512) | 10yo G | 165lb | OR 122 | draw 0 | jockey Danny McMenamin | trainer Ann Hamilton (14d 0/3) | headgear t | last run 20 days | form 1P4-21 | MARKET 8.9% | 09:00 median 8.50 | Matchbook 11.00
    comment: Hello Judge arrives fresh from a win last time out, with a second two starts back and 20 days since that success, but he carries 165 lb off an official mark of 122.
    DATA: model 13.4% | style Leader (led 43% of runs) | runs in data 6 | last 3: 11 Apr Newcastle Chase 20.1f Good 4/5; 22 Oct Carlisle Chase 20f Good 2/4 fig 119; 9 Nov Carlisle Chase 20f Good 1/3 fig 119
    DATA for: Best recent form figure 119, 6 lb above field average; Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Hudson de Grugy (hrs_21687253) | 9yo G | 168lb | OR 125 | draw 0 | jockey Gavin Sheehan | trainer Sam England (14d 7/28) | headgear v | last run 252 days | form 10216- | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.50
    DATA: model 14.8% | style Leader (led 43% of runs) | runs in data 4 | last 3: 16 Feb Carlisle Chase 24.5f Good To Soft 2/7; 8 Mar Carlisle Chase 24.5f Good To Soft 1/7; 22 Mar Carlisle Chase 24.5f Good To Soft 6/12
    DATA for: Official rating 125, 7 lb above field average; Trainer 25% wins (7/28), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Returns from a 252-day break; Pace: likely to be taken on for the lead
- Famous Bridge (hrs_24141453) | 10yo G | 170lb | OR 127 | draw 0 | jockey Sean Quinlan | trainer Nicky Richards (14d 2/12) | headgear p | last run 225 days | form 7707P- | MARKET 5.4% | 09:00 median 15.00 | Matchbook 19.00
    DATA: model 5.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 11 Mar Cheltenham Chase 29.3f Good 7/14; 18 Apr Ayr Chase 31.8f Heavy PU/16
    DATA for: Official rating 127, 9 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 225-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Denemethy (hrs_32881513) | 8yo G | 165lb | OR 122 | draw 0 | jockey Jack Hogan | trainer Fergal O'Brien (14d 4/31) | headgear t | last run 43 days | form 2433-F | MARKET 5.1% | 09:00 median 15.00 | Matchbook 21.00
    comment: The risk is the fall last time out, plus 43 days off and 165 lb to carry.
    DATA: model 7.5% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 24 Feb Leicester Chase 15.9f Soft 3/4; 23 Mar Kempton Chase 18f Good 3/6; 17 Oct Market Rasen Chase 21.5f Good F/5
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Busty Boy (hrs_24922128) | 9yo G | 155lb | OR 112 | draw 0 | jockey Callum Bewley | trainer Daragh Bourke (14d 0/2) | headgear - | last run 23 days | form 332-45 | MARKET 4.0% | 09:00 median 21.00 | Matchbook 26.00
    comment: Busty Boy is winless in his last five, though he has been in the frame in three of them, including a second three starts back, and a fifth last time out suggests he is going the wrong way.
    DATA: model 7.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 24 Apr Perth Chase 30.6f Good 2/11; 14 May Perth Chase 23.8f Good To Soft 4/6; 6 Nov Hexham Chase 20f Good 5/6 fig 101
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 101, 12 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 112, 6 lb below field average; Last-run finishing speed -3.9% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 5 runs
- Wasdell Dundalk (hrs_18602626) | 11yo G | 148lb | OR 105 | draw 0 | jockey Peter Kavanagh | trainer Lisa Harrison (14d 0/4) | headgear - | wind surgery | last run 12 days | form 42P46P | MARKET 1.4% | 09:00 median 51.00 | Matchbook 120.00
    DATA: model 3.6% | style Held up (led 3% of runs) | runs in data 7 | last 3: 7 Sep Perth Chase 23.8f Good 4/4; 24 Sep Perth Chase 23.8f Good 6/9; 17 Nov Carlisle Hurdle 24.5f Soft PU/11
    DATA for: Carries 13 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 105, 13 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs

## 2:43 Carlisle | race_id rac_32305926575 | Army Benevolent Fund Supporting Families Handicap Steeple Chase
Chase | Class 5 | 3m2f19y | going Good To Soft | Turf | 10 runners | rating band 0-105 | age 4yo+
DATA pace: Lone leader - No Regrets is the only habitual front-runner and may be allowed an easy lead.
- Didntgotwenty (hrs_38305414) | 7yo G | 155lb | OR 92 | draw 0 | jockey Ryan Mania | trainer Martin Todhunter (14d 0/6) | headgear p | last run 29 days | form 521-21 | MARKET 21.8% | 09:00 median 4.00 | Matchbook 4.30 | CHECK (skip line 3.80)
    comment: Didntgotwenty arrives in cracking form, a winner last time out and again three starts back, with a second in between, so he's hardly short of credentials.
    DATA: model 16.7% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 15 Feb Musselburgh Chase 20.3f Soft 1/6; 23 Sep Perth Chase 20.1f Good 2/9; 31 Oct Ayr Chase 24f Good To Soft 1/11 fig 86
    DATA for: Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Steal The Moves (hrs_412694030) | 6yo G | 145lb | OR 82 | draw 0 | jockey Lilly Pinchin | trainer Emma-Jane Bishop (14d 0/1) | headgear p | last run 23 days | form 47P2-1 | MARKET 15.7% | 09:00 median 5.50 | Matchbook 6.00
    comment: Steal The Moves won last time out and was second two starts back, so the form is rising, but he carries 145 lb and has run over today's trip before.
    DATA: model 9.0% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 17 Jan Taunton Chase 23f Good To Soft PU/14; 20 Feb Ffos Las Chase 23.8f Heavy 2/7; 6 Nov Fontwell Chase 26f Good To Soft 1/6 fig 79
    DATA for: Last-run finishing speed +4.2% vs that field (finished strongly); Has won at this trip or further; Carries 13 lb less than average
    DATA against: Best recent form figure 79, 6 lb below field average; Official rating 82, 12 lb below field average; Pulled up in 1 of its last 3 jumps runs
- Suspected (hrs_53081525) | 6yo G | 163lb | OR 100 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 0/11) | headgear - | last run 36 days | form 861-3U | MARKET 13.0% | 09:00 median 6.50 | Matchbook 7.60
    comment: The main risk is that he unseated last time out and returns after 36 days carrying 163 lb.
    DATA: model 14.9% | style Held up (led 8% of runs) | runs in data 5 | last 3: 22 Apr Perth Hurdle 23.9f Good 1/10; 13 May Perth Hurdle 26.6f Good To Soft 3/11; 24 Oct Kelso Chase 23.5f Good UR/5
    DATA for: Official rating 100, 6 lb above field average
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Mr Griffiths (hrs_47898823) | 6yo G | 168lb | OR 105 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/36) | headgear b (1st time) | last run 189 days | form 11F5-5 | MARKET 12.0% | 09:00 median 7.00 | Matchbook 8.00
    comment: Mr Griffiths won twice four and five starts back, but he has since managed a fifth last time out, another fifth two starts back and a fall three starts back. A 189-day layoff and 168 lb are concerns, though he has run over today's trip.
    DATA: model 13.3% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 27 Feb Doncaster Hurdle 24.4f Good To Soft F/7; 23 Mar Wincanton Hurdle 24.7f Good 5/10; 24 May Uttoxeter Chase 24f Good 5/7
    DATA for: Official rating 105, 10 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Last-run finishing speed -4.1% vs that field (faded); Carries 10 lb more than average; Returns from a 189-day break; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Super Citizen (hrs_17664864) | 12yo G | 160lb | OR 97 | draw 0 | jockey Brian Hughes | trainer Lucinda Hughes (14d 0/1) | headgear p | last run 40 days | form 323-43 | MARKET 11.7% | 09:00 median 7.00 | Matchbook 8.40
    comment: Super Citizen has been consistent, finishing third last time out, a fourth two starts back, and a third three starts back, but he is winless in his last five and has run over today's trip before.
    DATA: model 9.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 4 Apr Carlisle Chase 24.5f Good 3/7; 2 Oct Hexham Chase 24.2f Good 4/7; 20 Oct Hexham Chase 24f Good 3/8 fig 98
    DATA for: Best recent form figure 98, 12 lb above field average; Good recent finishing positions
    DATA against: Aged 12, older than most of this field
- Ridin Solo (hrs_37488892) | 8yo G | 165lb | OR 102 | draw 0 | jockey Kielan Woods | trainer Donald McCain (14d 2/33) | headgear p | last run 48 days | form 33-253 | MARKET 10.2% | 09:00 median 8.50 | Matchbook 9.00
    comment: Ridin Solo is consistently in the frame, with a third last time out, a second three starts back and a third four and five runs ago, so he looks a strong threat on that profile. The one concern is a 48-day absence, and he remains yet to win in his last five starts.
    DATA: model 11.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 13 Jun Uttoxeter Chase 20f Good 2/6; 4 Sep Bangor-on-Dee Chase 24.1f Good 5/7; 12 Oct Worcester Chase 23f Good 3/9
    DATA for: Official rating 102, 8 lb above field average; Last-run finishing speed +4.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 7 lb more than average
- No Regrets (hrs_18311041) | 12yo G | 168lb | OR 105 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/12) | headgear - | last run 18 days | form -12346 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.00
    comment: The risk is a sixth last time out, while 168 lb is a hefty burden.
    DATA: model 7.7% | style Leader (led 29% of runs) | runs in data 6 | last 3: 7 Sep Perth Chase 23.8f Good 3/4; 10 Oct Hexham Chase 24.2f Good 4/9; 11 Nov Ayr Chase 24f Good 6/6 fig 101
    DATA for: Best recent form figure 101, 16 lb above field average; Official rating 105, 10 lb above field average; Pace: may get an uncontested lead
    DATA against: Carries 10 lb more than average; Aged 12, older than most of this field
- Shantou Show (hrs_27237651) | 10yo G | 159lb | OR 96 | draw 0 | jockey Ms E Dunseath(7) | trainer Noel C. Kelly (14d 0/4) | headgear tv | last run 29 days | form 3P5568 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 25.00
    comment: Shantou Show has been creeping the wrong way lately, a fifth, then a sixth, then an eighth last time out, and he is yet to win in his last six starts, though he has run over today's trip before.
    DATA: model 9.5% | style Held up (led 3% of runs) | runs in data 9 | last 3: 18 Sep Downpatrick Chase 23.5f Good 5/15; 9 Oct Downpatrick Chase 23.7f Good 6/14; 31 Oct Down Royal (IRE) Chase 24f Good 8/12 fig 83
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 5 jumps runs
- Croagh Patrick (hrs_22790782) | 11yo G | 142lb | OR 70 | draw 0 | jockey Sean Quinlan | trainer Gillian Boanas (14d 0/2) | headgear b | last run 23 days | form P5564U | MARKET 2.7% | 09:00 median 26.00 | Matchbook 42.00
    comment: Croagh Patrick is hard to fancy, unseated last time out and without a win in his last six starts, with a fourth two starts back his best recent finish.
    DATA: model 3.8% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 2 Oct Hexham Chase 24.2f Good 6/7; 20 Oct Hexham Chase 24f Good 4/8 fig 66; 6 Nov Hexham Chase 24f Good UR/7
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 66, 20 lb below field average; Official rating 70, 24 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Prince des Fichaux (hrs_29295336) | 9yo G | 159lb | OR 96 | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 1/10) | headgear tb | last run 12 days | form P45P/P | MARKET 1.9% | 09:00 median 41.00 | Matchbook 55.00
    DATA: model 3.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 17 Nov Carlisle Hurdle 24.5f Soft PU/11
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 3:18 Carlisle | race_id rac_32305928512 | Army Benevolent Fund Supporting Housing Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m1f0y | going Good To Soft | Turf | 6 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 1 of 6 runners.
- Impact In Line (hrs_17395666848) | 4yo G | 156lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/20) | headgear - | last run 224 days | form 2- | MARKET 32.2% | 09:00 median 2.75 | Matchbook 3.00
    comment: Unexposed gelding who was second on his latest outing, yet to win in that sole recent start, and he returns after 224 days off carrying 156 lb. With so little form to go on, there should be scope for improvement.
    DATA: model 16.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (5/20), last 14 days
    DATA against: Returns from a 224-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Grand Souverain (hrs_17396187305) | 4yo G | 156lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/112) | headgear - | last run 210 days | form 41- | MARKET 27.9% | 09:00 median 3.25 | Matchbook 3.30
    comment: Unexposed gelding who won last time out, with a fourth two starts back, but he returns after 210 days off and carries 156 lb. With so little form on the page, he could have more to offer.
    DATA: model 16.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (28/112), last 14 days
    DATA against: Returns from a 210-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rip It Up (hrs_62615077) | 4yo G | 156lb | OR - | draw 0 | jockey Brian Hughes | trainer John Dawson (14d 1/1) | headgear - | last run 33 days | form 4-3 | MARKET 21.9% | 09:00 median 4.00 | Matchbook 4.50
    comment: Rip It Up booked a third last time out, with a fourth two starts back, so he arrives consistent if yet to win in his last two, and he has run over today's trip.
    DATA: model 18.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 17 Mar Wetherby NH Flat 16f Good To Soft 4/9; 27 Oct Newcastle NH Flat 17f Good 3/9 fig 108
    DATA for: Last-run finishing speed +4.9% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Mont Charlet (hrs_17396189391) | 4yo G | 156lb | OR - | draw 0 | jockey Craig Nichol | trainer S. R. B. Crawford (14d 1/3) | headgear - | last run - days | form - | MARKET 9.6% | 09:00 median 9.00 | Matchbook 10.50
    comment: Mont Charlet is an unexposed debutant with no recorded form to go on, so he arrives open to improvement. He carries 156 lb, and little can be judged until he shows what he can do on the track.
    DATA: model 16.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Run Ronnie Run (hrs_17396190434) | 5yo G | 156lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer John Dawson (14d 1/1) | headgear - | last run - days | form - | MARKET 6.2% | 09:00 median 15.00 | Matchbook 16.00
    comment: Unraced and open to improvement, Run Ronnie Run is a debutant with no form to assess, so he is very much an unknown quantity. He carries 156 lb on this first outing, and there is plenty still to learn about him.
    DATA: model 16.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Finsbury Fields (hrs_17396186262) | 4yo G | 156lb | OR - | draw 0 | jockey Shane Fitzgerald | trainer Rebecca Menzies (14d 0/20) | headgear h (1st time) | last run - days | form - | MARKET 2.2% | 09:00 median 34.00 | Matchbook 70.00
    comment: Finsbury Fields is unexposed on debut with no form to assess, so he is open to improvement, though he carries 156 lb for a yard that is 0/20 over the last 14 days.
    DATA: model 16.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
