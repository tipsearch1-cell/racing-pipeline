# Card review packet: Uttoxeter, 2026-12-04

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


## 12:00 Uttoxeter | race_id rac_32306536730 | Happy Retirement Paul Kirby Conditional Jockeys' Handicap Hurdle Race
Hurdle | Class 4 | 2m7f70y | going Good | Turf | 10 runners | rating band 0-110 | age 3yo+
DATA pace: Even - Two likely leaders (Katie's Melody, Sweet Magic). A fair, even gallop is most likely.
- Blue Marvel (hrs_54304810) | 5yo M | 165lb | OR 107 | draw 0 | jockey Murray Dodd | trainer Stuart Edmunds (14d 2/15) | headgear - | last run 32 days | form 4734-1 | MARKET 25.7% | 09:00 median 3.25 | Matchbook 3.80 | CHECK (skip line 3.09)
    comment: The main risk is the 165 lb she carries, a hefty burden off an official mark of 107.
    DATA: model 18.0% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 19 Feb Huntingdon Hurdle 20.7f Heavy 3/9; 28 Mar Uttoxeter Hurdle 19.9f Good To Soft 4/7; 2 Nov Southwell Hurdle 24.5f Good 1/8 fig 102
    DATA for: Best recent form figure 102, 6 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 4 runs
- Windsor Blue (hrs_51678963) | 5yo M | 163lb | OR 105 | draw 0 | jockey Elliott England(5) | trainer Henry Daly (14d 2/13) | headgear - | last run 22 days | form 4152-4 | MARKET 22.5% | 09:00 median 3.75 | Matchbook 4.30
    comment: Windsor Blue was second two starts back and fourth last time out, with a win four starts back, and she has run over today's trip and returns after 22 days.
    DATA: model 9.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 19 Mar Ludlow Hurdle 21.2f Good 5/8; 22 Apr Ludlow Hurdle 23.8f Good 2/6; 12 Nov Hereford Hurdle 21.5f Good To Firm 4/7 fig 103
    DATA for: Best recent form figure 103, 7 lb above field average
- Mister Barclay (hrs_29593144) | 8yo G | 156lb | OR 98 | draw 0 | jockey Ned Fox | trainer Tom Symonds (14d 0/5) | headgear p | last run 26 days | form 6/1-P5 | MARKET 12.6% | 09:00 median 6.50 | Matchbook 7.80
    comment: Mister Barclay is hard to fancy after a fifth last time out and a pulled up two starts back, with his one win coming three starts back.
    DATA: model 8.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 6 May Newton Abbot Hurdle 26.5f Good PU/8; 8 Nov Ffos Las Hurdle 24f Soft 5/11 fig 93
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 98, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Katie's Melody (hrs_50666812) | 6yo M | 159lb | OR 101 | draw 0 | jockey Calum Hogan(3) | trainer Harry Derham (14d 3/29) | headgear p | last run 33 days | form 342-P5 | MARKET 8.9% | 09:00 median 10.00 | Matchbook 10.50
    comment: Katie's Melody has been consistent bar a pulled up two starts back, with a second three starts back and a fifth last time out, and she has run over today's trip and going before.
    DATA: model 10.0% | style Leader (led 72% of runs) | runs in data 5 | last 3: 11 Apr Chepstow Hurdle 23.6f Good To Soft 2/6; 19 May Hexham Chase 24.2f Good PU/6; 1 Nov Worcester Hurdle 23f Good To Soft 5/9 fig 91
    DATA against: Best recent form figure 91, 5 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Last-run finishing speed -2.0% vs that field (faded); Pulled up in 1 of its last 5 jumps runs
- Rumi Rock (hrs_49578137) | 5yo G | 160lb | OR 102 | draw 0 | jockey Shane Fenelon | trainer Gary Hanmer (14d 0/9) | headgear - | last run 20 days | form -06036 | MARKET 7.4% | 09:00 median 12.00 | Matchbook 12.50
    comment: On the plus side, he was third two starts back, has run over today's trip and returns after a fairly fresh 20 days.
    DATA: model 10.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 29 Jul Galway Hurdle 22f Good 13/20; 10 Aug Ballinrobe Hurdle 22.5f Good 3/14; 14 Nov Uttoxeter Hurdle 20f Good 6/8 fig 91
    DATA against: Best recent form figure 91, 5 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 4 runs
- Jonny Setaside (hrs_59430049) | 5yo G | 163lb | OR 105 | draw 0 | jockey Finn Lambert | trainer Tom Ellis (14d 0/15) | headgear - | last run 246 days | form 747- | MARKET 6.9% | 09:00 median 12.00 | Matchbook 14.50
    comment: Jonny Setaside is winless in his last three, finishing seventh last time out, a fourth two starts back and a seventh three starts back, and a 246-day absence makes him hard to fancy.
    DATA: model 6.4% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 18 Feb Southwell Hurdle 20.4f Soft 7/13; 15 Mar Chepstow Hurdle 23.6f Soft 4/7; 2 Apr Chepstow Hurdle 23.6f Good To Soft 7/7
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Last-run finishing speed -6.6% vs that field (faded); Returns from a 246-day break
- Vicki Vale (hrs_27566168) | 9yo M | 166lb | OR 108 | draw 0 | jockey Beau Morgan | trainer Deborah Cole (14d 0/0) | headgear t | last run 58 days | form P4/4-5 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 16.00
    comment: Vicki Vale has been consistent lately, with a fifth last time out and a fourth two starts back, and she has run on today's going before.
    DATA: model 7.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 Apr Fakenham Hurdle 20f Good 4/7; 7 Oct Worcester Hurdle 20f Good 5/10
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Annie Express (hrs_29735636) | 8yo M | 159lb | OR 101 | draw 0 | jockey Ellis Collier | trainer Robbie Llewellyn (14d 0/4) | headgear - | last run 30 days | form 414-3F | MARKET 4.0% | 09:00 median 19.00 | Matchbook 27.00
    comment: Fell last time out, but Annie Express was a third two starts back and a winner four starts back, and she has run over today's trip and going before.
    DATA: model 8.5% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 22 Apr Ludlow Chase 23.8f Good 4/7; 12 Oct Worcester Chase 20f Good To Soft 3/7; 4 Nov Chepstow Chase 23.5f Good F/5
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Sweet Magic (hrs_29409450) | 8yo M | 154lb | OR 96 | draw 0 | jockey Tom Broughton | trainer Alastair Ralph (14d 1/10) | headgear - | last run 265 days | form 4742P- | MARKET 3.2% | 09:00 median 26.00 | Matchbook 30.00
    comment: Sweet Magic was pulled up last time out and has been off 265 days since, though a second two starts back shows she can still run well, and she has run over today's trip and going. Carrying 154 lb off 96, she is yet to win in her last five, so the layoff is the worry.
    DATA: model 9.0% | style Leader (led 29% of runs) | runs in data 3 | last 3: 2 Feb Southwell Hurdle 24.3f Good To Soft 4/7; 20 Feb Warwick Hurdle 26f Soft 2/6; 14 Mar Fontwell Hurdle 25.8f Soft PU/6
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 96, 7 lb below field average; Returns from a 265-day break; Pulled up in 1 of its last 3 jumps runs
- What A Glance (hrs_21212107) | 11yo G | 168lb | OR 110 | draw 0 | jockey Joe Anderson | trainer Tom Britten (14d 0/1) | headgear p | last run 19 days | form 2P-22P | MARKET 2.5% | 09:00 median 34.00 | Matchbook 42.00
    DATA: model 13.1% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 13 Mar Cheltenham Chase 26.3f Good To Soft PU/23; 1 May Warwick Chase 25.5f Good 2/4; 15 Nov Fontwell Chase 27.5f Soft PU/11
    DATA for: Official rating 110, 7 lb above field average
    DATA against: Carries 7 lb more than average; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 2 of its last 4 jumps runs; First run over hurdles in our data; Aged 11, older than most of this field

## 12:30 Uttoxeter | race_id rac_32306538667 | Happy 70th Birthday To Nigel Titterton Of The Voice Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f168y | going Good | Turf | 14 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Got To Be Real (hrs_17394529978) | 4yo G | 161lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/50) | headgear - | last run 24 days | form 1-1 | MARKET 32.9% | 09:00 median 2.50 | Matchbook 2.76
    DATA: model 8.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 10 Nov Lingfield (AW) NH Flat 16f Standard / Slow 1/4 fig 107
    DATA for: Best recent form figure 107, 7 lb above field average; Trainer 24% wins (12/50), last 14 days; Last-run finishing speed +6.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Octo Gane (hrs_39431707) | 6yo G | 161lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 6/37) | headgear - | wind surgery | last run 29 days | form 4/6-2 | MARKET 30.6% | 09:00 median 2.63 | Matchbook 3.00
    DATA: model 8.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 Apr Fairyhouse NH Flat 16f Yielding To Soft 6/12; 5 Nov Newbury Hurdle 16.5f Good To Soft 2/9 fig 112
    DATA for: Best recent form figure 112, 12 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sudu (hrs_46384114) | 4yo G | 161lb | OR - | draw 0 | jockey Freddie Gordon | trainer Nicky Henderson (14d 4/22) | headgear - | last run 58 days | form /- | MARKET 12.1% | 09:00 median 6.50 | Matchbook 7.80
    DATA: model 12.4% | style Unknown | runs in data 3 | last 3: 7 Aug Thirsk Flat 12f Good 6/6; 5 Sep Kempton Flat 12f Standard To Slow 9/11; 7 Oct Nottingham Flat 10.2f Good To Soft 1/13
    DATA against: First run over hurdles in our data
- Success Story (hrs_61078661) | 4yo G | 161lb | OR - | draw 0 | jockey Adam Wedge | trainer Clive Boultbee-Brooks (14d 0/2) | headgear - | last run 304 days | form 2- | MARKET 8.6% | 09:00 median 9.50 | Matchbook 10.50
    DATA: model 14.2% | style Unknown | runs in data 1 | last 3: 3 Feb Carlisle NH Flat 17f Good To Soft 2/7
    DATA for: Last-run finishing speed +4.2% vs that field (finished strongly)
    DATA against: Returns from a 304-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Majisco (hrs_17396198778) | 4yo G | 161lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 4/32) | headgear - | last run 286 days | form 7/2- | MARKET 6.2% | 09:00 median 12.00 | Matchbook 16.50
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 286-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rio Blue (hrs_17395539602) | 4yo G | 161lb | OR - | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 29/96) | headgear ht (1st time) | last run 16 days | form 5 | MARKET 1.6% | 09:00 median 29.00 | Matchbook 160.00
    DATA: model 4.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 18 Nov Hexham NH Flat 16f Good To Soft 5/7 fig 101
    DATA for: Trainer 30% wins (29/96), last 14 days; First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Ebarayna (hrs_17389399461) | 4yo F | 154lb | OR - | draw 0 | jockey Lee Edwards | trainer Henry Oliver (14d 0/6) | headgear - | last run 27 days | form 289 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 100.00
    DATA: model 6.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 24 Jul Uttoxeter NH Flat 15.8f Good 2/12; 4 Sep Worcester NH Flat 16f Good 8/9; 7 Nov Uttoxeter NH Flat 16f Good 9/14 fig 100
    DATA against: First run over hurdles in our data
- Trojan Truth (hrs_29945027) | 7yo G | 161lb | OR - | draw 0 | jockey David Bass | trainer Ed de Giles (14d 0/3) | headgear - | last run 9 days | form 63 | MARKET 1.4% | 09:00 median 34.00 | Matchbook 200.00
    DATA: model 4.0% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 28 Sep Wolverhampton Flat 14f Standard 6/10; 1 Nov Huntingdon Hurdle 16f Good 6/10 fig 86; 25 Nov Hereford Hurdle 16f Good 3/10
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Best recent form figure 86, 14 lb below field average; Aged 7, older than most of this field
- Silverhill Freya (hrs_17394795943) | 4yo F | 154lb | OR - | draw 0 | jockey Cameron Iles(5) | trainer Tom Lacey (14d 1/8) | headgear - | last run 32 days | form P5-4 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 110.00
    DATA: model 4.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 2 Nov Plumpton Hurdle 20.5f Good 4/7 fig 95
    DATA against: Best recent form figure 95, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Another Ghia (hrs_61242083) | 5yo G | 161lb | OR - | draw 0 | jockey Kielan Woods | trainer Alex Hales (14d 1/11) | headgear - | last run 302 days | form 6- | MARKET 1.0% | 09:00 median 67.00 | Matchbook 160.00
    DATA: model 4.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Feb Huntingdon NH Flat 15.8f Soft 6/8
    DATA against: Returns from a 302-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Menasha (hrs_17395109886) | 4yo G | 161lb | OR - | draw 0 | jockey Oscar Palmer(5) | trainer Henry Oliver (14d 0/6) | headgear - | last run 20 days | form 2-0 | MARKET 0.9% | 09:00 median 101.00 | Matchbook 110.00
    DATA: model 3.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Uttoxeter NH Flat 16f Good 11/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Bands of Courage (hrs_17395412356) | 5yo G | 161lb | OR - | draw 0 | jockey Conor Rabbitt(3) | trainer John Norton (14d 0/0) | headgear t | last run 20 days | form 4-P8 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 190.00
    DATA: model 4.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 14 Nov Uttoxeter NH Flat 16f Good 8/12 fig 102
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Elmsford (hrs_17393840555) | 4yo G | 161lb | OR - | draw 0 | jockey Beau Morgan(5) | trainer Ben Pauling (14d 6/37) | headgear h | last run 15 days | form 9-340 | MARKET 0.6% | 09:00 median 81.00 | Matchbook 400.00
    DATA: model 9.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 16 Oct Uttoxeter Hurdle 16f Good 4/10; 19 Nov Warwick Hurdle 16f Soft 10/15
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Join The Kew (hrs_17394789685) | 4yo G | 161lb | OR - | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/5) | headgear - | last run 32 days | form FF2-0 | MARKET 0.5% | 09:00 median 101.00 | Matchbook 810.00
    DATA: model 9.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Nov Southwell NH Flat 16f Good 10/12
    DATA against: Last-run finishing speed -5.5% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 1:00 Uttoxeter | race_id rac_32306540604 | QuinnBet Daily Free Bet 'Chasing Excellence' Beginners' Steeple Chase (GBB Race)
Chase | Class 3 | 2m4f0y | going Good | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Kalkbrenner, Vol Royale). A fair, even gallop is most likely.
- Kalkbrenner (hrs_47837195) | 6yo G | 159lb | OR 134 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 6/37) | headgear - | last run 17 days | form /126-2 | MARKET 45.2% | 09:00 median 1.91 | Matchbook 2.10
    comment: Kalkbrenner arrives in sound form, runner-up last time out and a winner four starts back, and he's fresh enough after 17 days, having run over today's trip and going before. The risk is the 159 lb he carries, with a sixth two starts back showing he can have an off day.
    DATA: model 8.2% | style Leader (led 57% of runs) | runs in data 1 | last 3: 17 Nov Carlisle Chase 20f Good 2/6 fig 123
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Scorpio Rising (hrs_48731599) | 6yo G | 159lb | OR 134 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/50) | headgear - | last run 44 days | form 1117-6 | MARKET 17.9% | 09:00 median 4.50 | Matchbook 5.80
    comment: Scorpio Rising won three of his last five starts, taking the first three of that run, and has run over today's trip and on this going before. The risk is that he's been well beaten since, a seventh two starts back then a sixth last time, and he now carries 159 lb after 44 days off.
    DATA: model 11.4% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 7 Mar Sandown Hurdle 19.8f Soft 1/17; 11 Apr Aintree Hurdle 20f Good To Soft 7/12; 21 Oct Worcester Chase 20f Good To Soft 6/6
    DATA for: Trainer 24% wins (12/50), last 14 days; Has won at this trip or further
    DATA against: Last-run finishing speed -17.9% vs that field (faded)
- George's Lad (hrs_40786459) | 6yo G | 159lb | OR 137 | draw 0 | jockey Adam Wedge | trainer Emma Lavelle (14d 4/17) | headgear - | last run 36 days | form 251-34 | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.40
    comment: George's Lad arrives with solid recent form, a fourth last time out, a third two starts back and a winner three starts back, and he has run over today's trip and on this going before. The risk is the 159 lb he carries off an official mark of 137, with 36 days since his last run.
    DATA: model 9.4% | style Held up (led 4% of runs) | runs in data 3 | last 3: 15 Apr Haydock Hurdle 21.2f Good 1/11; 14 Oct Ffos Las Chase 19.5f Soft 3/4; 29 Oct Stratford Chase 19.5f Good To Soft 4/10 fig 132
    DATA for: Best recent form figure 132, 8 lb above field average; Official rating 137, 7 lb above field average; Trainer 24% wins (4/17), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- Kilnesare Flight (hrs_46697266) | 6yo G | 159lb | OR 121 | draw 0 | jockey Brian Hughes | trainer Donald McCain (14d 3/36) | headgear - | wind surgery | last run 291 days | form 2/212- | MARKET 7.5% | 09:00 median 11.00 | Matchbook 14.00
    comment: Kilnesare Flight has finished second, first, second, second in his last four starts, which reads well, but he returns after 291 days off and carries 159 lb.
    DATA: model 17.0% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 13 Jan Ayr Hurdle 16f Heavy 1/10; 16 Feb Carlisle Hurdle 17f Good To Soft 2/10
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Official rating 121, 9 lb below field average; Returns from a 291-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Vol Royale (hrs_40647313) | 6yo G | 159lb | OR 128 | draw 0 | jockey Jack Tudor | trainer Kayley Woollacott (14d 1/5) | headgear - | last run 37 days | form 1171-2 | MARKET 7.1% | 09:00 median 11.00 | Matchbook 15.00
    comment: Vol Royale arrives in cracking nick with three wins in his last five starts, followed by a second last time out, and he has run over today's trip and on this going.
    DATA: model 13.7% | style Leader (led 63% of runs) | runs in data 4 | last 3: 21 Feb Chepstow Hurdle 16.1f Soft 7/9; 18 Mar Hereford Hurdle 19.7f Good 1/6; 28 Oct Newton Abbot Hurdle 21.5f Good To Soft 2/7 fig 129
    DATA for: Best recent form figure 129, 5 lb above field average; Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +4.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: First run over fences in our data
- A Pai de Nom (hrs_46108132) | 6yo G | 159lb | OR 132 | draw 0 | jockey Kielan Woods | trainer Dan Skelton (14d 29/96) | headgear - | last run 17 days | form 1312-6 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.00
    comment: A sixth last time out is the one blemish, but the yard is in cracking form.
    DATA: model 22.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 7 Feb Newbury Hurdle 24.3f Heavy 1/9; 14 Mar Uttoxeter Hurdle 23.3f Soft 2/17; 17 Nov Carlisle Chase 20f Good 6/6
    DATA for: Trainer 30% wins (29/96), last 14 days; Has won at this trip or further; Good recent finishing positions
- Fishery Lane (hrs_34598095) | 7yo G | 159lb | OR 131 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 29/96) | headgear p (1st time) | wind surgery | last run 16 days | form 24F2-3 | MARKET 3.3% | 09:00 median 23.00 | Matchbook 36.00
    comment: Fishery Lane has been involved at the finish lately, a third last time out and a second two starts back, and he has run over today's trip and going, but he is yet to win in that spell.
    DATA: model 7.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 29 Mar Downpatrick Chase 28.5f Yielding To Soft F/15; 2 May Punchestown Chase 31.3f Yielding 2/19; 18 Nov Hexham Chase 24f Good To Soft 3/4 fig 112
    DATA for: Trainer 30% wins (29/96), last 14 days; First-time headgear
    DATA against: Best recent form figure 112, 12 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Kloth of Utopia (hrs_40312384) | 6yo G | 159lb | OR 124 | draw 0 | jockey Liam Harrison | trainer Tom George (14d 1/3) | headgear h (1st time) | last run 257 days | form F46PP- | MARKET 1.3% | 09:00 median 51.00 | Matchbook 110.00
    comment: Kloth of Utopia is hard to fancy: he was pulled up in each of his last two outings, is winless in his last five starts and returns after 257 days off.
    DATA: model 11.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Official rating 124, 6 lb below field average; Returns from a 257-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:30 Uttoxeter | race_id rac_32306542541 | Signs 2000 Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 3m0f10y | going Good | Turf | 9 runners | rating band 0-120 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Warriors Destiny (hrs_40095902) | 6yo G | 167lb | OR 119 | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 3/28) | headgear - | last run 20 days | form 4310-2 | MARKET 19.2% | 09:00 median 4.50 | Matchbook 4.90 | CHECK (skip line 4.27)
    comment: Warriors Destiny was second last time out and returns after 20 days, having won three starts back, while he has run over today's trip and going before.
    DATA: model 12.4% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 24 Jan Uttoxeter Hurdle 19.9f Soft 1/8; 14 Mar Uttoxeter Hurdle 19.9f Soft 11/14; 14 Nov Uttoxeter Chase 24f Good 2/7 fig 117
    DATA for: Good recent finishing positions
- Bo Cruz (hrs_40096028) | 7yo G | 160lb | OR 112 | draw 0 | jockey Brian Hughes | trainer Donald McCain (14d 3/36) | headgear - | last run 25 days | form 3112-2 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 6.60
    comment: Bo Cruz arrives in cracking form, runner-up on his last two starts after back-to-back wins, and he has run over today's trip and going.
    DATA: model 14.4% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 26 Feb Wetherby Chase 24.2f Soft 1/8; 21 Mar Bangor-on-Dee Chase 24.1f Good 2/5; 9 Nov Carlisle Hurdle 19.5f Good To Soft 2/10 fig 107
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 107, 8 lb below field average
- New Order (hrs_33479026) | 8yo G | 168lb | OR 120 | draw 0 | jockey David Bass | trainer Charlie Longsdon (14d 4/12) | headgear t | wind surgery | last run 41 days | form 3236-3 | MARKET 14.8% | 09:00 median 5.50 | Matchbook 6.60
    DATA: model 11.5% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 28 Feb Doncaster Chase 26f Soft 3/8; 26 Mar Warwick Chase 24f Good 6/8; 24 Oct Kelso Chase 26f Good 3/4 fig 115
    DATA for: Official rating 120, 5 lb above field average; Trainer 33% wins (4/12), last 14 days; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Camulus (hrs_27237770) | 9yo G | 160lb | OR 112 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/18) | headgear - | last run 237 days | form 11/1P- | MARKET 12.5% | 09:00 median 6.50 | Matchbook 8.00
    comment: Camulus won three on the spin before being pulled up last time out, and he returns after 237 days off, which makes him hard to fancy.
    DATA: model 12.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 14 Feb Wincanton Chase 25.1f Heavy 1/6; 11 Apr Chepstow Chase 23.6f Good To Soft PU/8
    DATA for: Has won at this trip or further
    DATA against: Returns from a 237-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Westerninthepark (hrs_33774545) | 8yo G | 168lb | OR 120 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/50) | headgear - | wind surgery | last run 225 days | form 7PU4P- | MARKET 11.3% | 09:00 median 7.50 | Matchbook 8.40
    DATA: model 10.9% | style Unknown | runs in data 4 | last 3: 16 Feb Carlisle Chase 24.5f Good To Soft UR/7; 1 Mar Huntingdon Chase 19.9f Good To Soft 4/6; 23 Apr Perth Chase 20.1f Good PU/7
    DATA for: Official rating 120, 5 lb above field average; Trainer 24% wins (12/50), last 14 days
    DATA against: Carries 5 lb more than average; Returns from a 225-day break; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 2 of its last 4 jumps runs
- Idalko Bihoue (hrs_29116927) | 8yo G | 168lb | OR 120 | draw 0 | jockey Craig Nichol | trainer Nigel & Willy Twiston-Davies (14d 3/24) | headgear - | last run 33 days | form 5858/4 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.60
    comment: Idalko Bihoue showed a little more when fourth last time out, and he has run on today's going before, while his 168 lb burden is a notable angle.
    DATA: model 12.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Nov Worcester Chase 20f Good To Soft 4/13 fig 119
    DATA for: Best recent form figure 119, 4 lb above field average; Official rating 120, 5 lb above field average
    DATA against: Carries 5 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Support Act (hrs_29621837) | 8yo G | 152lb | OR 104 | draw 0 | jockey Kevin Brogan | trainer Toby Lawes (14d 0/5) | headgear t (1st time) | last run 402 days | form 04P/6- | MARKET 7.2% | 09:00 median 12.00 | Matchbook 13.00
    comment: The main risk is a 402-day absence, with a sixth last time out and a pulled up two starts back hardly screaming sharpness.
    DATA: model 7.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 11 lb less than average; First-time headgear
    DATA against: Official rating 104, 11 lb below field average; Returns from a 402-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Jacks Parrot (hrs_35015645) | 7yo G | 166lb | OR 118 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 4/32) | headgear tp | last run 203 days | form 3243-5 | MARKET 7.1% | 09:00 median 12.00 | Matchbook 13.50
    comment: Yet to win in his last five, Jacks Parrot has been consistent, finishing a third two starts back and a second four starts back before a fifth last time out, and he has run over today's trip and going.
    DATA: model 11.9% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 25 Feb Bangor-on-Dee Chase 29.6f Soft 4/11; 4 Apr Haydock Chase 25.6f Good 3/11; 15 May Aintree Chase 25f Good 5/7
    DATA against: Last-run finishing speed -7.2% vs that field (faded); Returns from a 203-day break
- Kayce Dutton (hrs_29622474) | 8yo G | 154lb | OR 106 | draw 0 | jockey Charlie Todd | trainer Charles & Adam Pogson (14d 0/3) | headgear - | last run 194 days | form 1P52-P | MARKET 1.6% | 09:00 median 41.00 | Matchbook 80.00
    comment: Kayce Dutton was pulled up last time out and has been off for 194 days, which makes him hard to fancy, though a second two starts back and a win five starts back show some ability.
    DATA: model 6.0% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 2 Mar Southwell Chase 24.3f Soft 5/6; 1 Apr Southwell Chase 20.4f Good 2/6; 24 May Uttoxeter Chase 24f Good PU/7
    DATA for: Has won at this trip or further; Carries 9 lb less than average
    DATA against: Official rating 106, 9 lb below field average; Returns from a 194-day break; Pulled up in 2 of its last 5 jumps runs

## 2:03 Uttoxeter | race_id rac_32306544478 | Pektron Mares' Handicap Hurdle Race
Hurdle | Class 5 | 1m7f168y | going Good | Turf | 13 runners | rating band 0-105 | age 3yo+
DATA pace: Lone leader - Alibey is the only habitual front-runner and may be allowed an easy lead.
- Gaelic Saint (hrs_48644673) | 5yo M | 165lb | OR 102 | draw 0 | jockey Ned Fox(3) | trainer Tom Symonds (14d 0/5) | headgear h | last run 22 days | form 467-45 | MARKET 19.4% | 09:00 median 4.33 | Matchbook 4.70 | CHECK (skip line 4.11)
    comment: Gaelic Saint is yet to win in her last five, but a fifth last time out and a fourth two starts back show she is not far off, and she's fresh enough after 22 days.
    DATA: model 11.5% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 21 Mar Newbury Hurdle 20.5f Good To Soft 7/15; 21 Oct Worcester Hurdle 16f Good To Soft 4/7 fig 99; 12 Nov Hereford Hurdle 16f Good To Firm 5/9 fig 102
    DATA for: Best recent form figure 102, 8 lb above field average; Official rating 102, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Madame La Papillon (hrs_40205557) | 6yo M | 167lb | OR 104 | draw 0 | jockey Alice Stevens(3) | trainer Micky Hammond & Becky Smith (14d 1/14) | headgear - | last run 25 days | form 2263-P | MARKET 16.3% | 09:00 median 5.00 | Matchbook 5.70
    comment: Madame La Papillon has run over today's trip and on this going, and she was second twice and third in her last five outings before a pulled-up effort last time, which is the main risk.
    DATA: model 12.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 22 Feb Hereford Hurdle 16.2f Soft 6/13; 21 Mar Kelso Hurdle 16.2f Good To Soft 3/15; 9 Nov Carlisle Hurdle 17f Good To Soft PU/14
    DATA for: Official rating 104, 8 lb above field average
    DATA against: Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Dancing Dame (hrs_36123108) | 7yo M | 167lb | OR 104 | draw 0 | jockey Sean Bowen | trainer James Owen (14d 6/51) | headgear h | last run 24 days | form 6-2514 | MARKET 11.1% | 09:00 median 6.50 | Matchbook 9.40
    comment: Dancing Dame was a fourth last time out, and a winner two starts back, with 24 days since that run and experience over today's trip and going.
    DATA: model 15.7% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 12 Jun Newton Abbot Hurdle 16.8f Good 5/9; 6 Oct Huntingdon Hurdle 19.6f Good 1/5; 10 Nov Huntingdon Hurdle 16f Good 4/7 fig 101
    DATA for: Best recent form figure 101, 7 lb above field average; Official rating 104, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average
- Blackwater Lilly (hrs_42912520) | 6yo M | 151lb | OR 88 | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/5) | headgear p | last run 24 days | form 635633 | MARKET 10.5% | 09:00 median 7.50 | Matchbook 9.20
    comment: Blackwater Lilly arrives with back-to-back thirds and has run over today's trip and going, but she is yet to win in her last six starts and carries 151 lb off an official mark of 88.
    DATA: model 9.3% | style Held up (led 3% of runs) | runs in data 17 | last 3: 28 Oct Huntingdon Hurdle 16f Good 6/8 fig 79; 1 Nov Huntingdon Hurdle 16f Good 3/5 fig 90; 10 Nov Huntingdon Hurdle 16f Good 3/6 fig 86
    DATA for: Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 90, 4 lb below field average; Official rating 88, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Georgia's Charm (hrs_41090931) | 6yo M | 147lb | OR 84 | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 3/28) | headgear - | last run 56 days | form 54-55F | MARKET 10.3% | 09:00 median 7.00 | Matchbook 9.80
    comment: Georgia's Charm is yet to win in her last five, with a fell last time out following three fifths and a fourth, so she is hard to fancy at 147 lb after 56 days off.
    DATA: model 4.3% | style Held up (led 8% of runs) | runs in data 6 | last 3: 13 May Newton Abbot Hurdle 18.5f Good 5/7; 28 May Worcester Hurdle 20f Good 5/9; 9 Oct Chepstow Hurdle 16.1f Good To Soft F/8
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 84, 12 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Little Venice (hrs_39040687) | 5yo M | 154lb | OR 91 | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 1/20) | headgear ht | last run 239 days | form 23713- | MARKET 8.1% | 09:00 median 9.00 | Matchbook 12.50
    comment: Third last time out and a winner two starts back, but this mare has been off for 239 days, her trainer is 1 from 20 lately, and she carries 154 lb off 91.
    DATA: model 10.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 25 Feb Wincanton Hurdle 15.2f Good To Soft 1/7; 9 Apr Taunton Hurdle 16.5f Good 3/8
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Good recent finishing positions; Carries 5 lb less than average
    DATA against: Official rating 91, 5 lb below field average; Returns from a 239-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Ample Warning (hrs_40820388) | 6yo M | 153lb | OR 90 | draw 0 | jockey Ciaran Gethings | trainer Alastair Ralph (14d 1/10) | headgear - | last run 35 days | form /478-7 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 16.50
    comment: Ample Warning is hard to fancy, having finished seventh, eighth and seventh in her last three outings and yet to win in her last four starts, and she returns after 35 days carrying 153 lb.
    DATA: model 2.9% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 8 Mar Warwick Hurdle 16f Good To Soft 7/11; 6 Apr Hereford Hurdle 19.7f Good 8/11; 30 Oct Uttoxeter Hurdle 16f Good 7/10 fig 82
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 82, 12 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 90, 6 lb below field average; Poor recent finishing positions
- Colegram (hrs_41052592) | 6yo M | 167lb | OR 104 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 29/96) | headgear - | last run 17 days | form -3180P | MARKET 4.9% | 09:00 median 13.00 | Matchbook 24.00
    comment: The main risk is a poor recent run, having been pulled up last time out and unplaced the start before.
    DATA: model 3.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 24 Jul Uttoxeter Hurdle 23.3f Good 8/16; 5 Nov Newbury Hurdle 16.5f Good To Soft 13/16 fig 93; 17 Nov Carlisle Hurdle 17f Soft PU/16
    DATA for: Official rating 104, 8 lb above field average; Trainer 30% wins (29/96), last 14 days; Has won at this trip or further
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Ma Belle Artiste (hrs_30866003) | 6yo M | 155lb | OR 92 | draw 0 | jockey Brian Hughes | trainer Robert Bevis (14d 0/0) | headgear - | last run 30 days | form 5625/ | MARKET 3.2% | 09:00 median 23.00 | Matchbook 32.00
    comment: Ma Belle Artiste was only fifth last time out, though she was second two starts back, and she has run over today's trip after 30 days off; she remains winless in her last four, and 155 lb is a hefty burden off 92.
    DATA: model 2.2% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 4 May Kempton Flat 12f Standard To Slow 7/7; 4 Nov Nottingham Flat 16f Soft 12/13
    DATA against: Last-run finishing speed -10.8% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Shirleynightingale (hrs_63171346) | 4yo F | 153lb | OR 90 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/15) | headgear - | last run 56 days | form 84-P | MARKET 2.9% | 09:00 median 26.00 | Matchbook 36.00
    comment: Shirleynightingale is hard to fancy after pulling up last time out, with a fourth two starts back and an eighth three starts back, and she is yet to win in her last three starts.
    DATA: model 2.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 31 Mar Limerick Hurdle 16f Soft 8/11; 19 Apr Tramore Hurdle 16f Yielding 4/12; 9 Oct Chepstow Hurdle 16.1f Good To Soft PU/10
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 90, 6 lb below field average; Trainer 0 wins from 15 runs, last 14 days; Pulled up in 1 of its last 3 jumps runs
- Madame de Labrunie (hrs_51024295) | 4yo F | 162lb | OR 99 | draw 0 | jockey Tom Broughton(3) | trainer Fergal O'Brien (14d 3/28) | headgear t | last run 241 days | form 93644- | MARKET 2.6% | 09:00 median 26.00 | Matchbook 44.00
    comment: Fourth in her last two starts, she's consistent without quite getting there, and she's yet to win in recent form, while a 241-day layoff raises fitness questions.
    DATA: model 12.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 4 Feb Ludlow Hurdle 15.8f Soft 6/8; 25 Mar Hereford Hurdle 16.2f Good 4/7; 7 Apr Exeter Hurdle 18.5f Good 4/8
    DATA against: Returns from a 241-day break
- Dolly Drama (hrs_52641428) | 5yo M | 158lb | OR 95 | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 3/36) | headgear - | last run 23 days | form 344-06 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 50.00
    comment: Dolly Drama has run over today's trip and going, and is 23 days since her last outing, with a sixth last time and unplaced two starts back, after a third and two fourths before that.
    DATA: model 6.3% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 4 Apr Haydock Hurdle 15.7f Good 4/7; 30 Oct Uttoxeter Hurdle 16f Good 12/13; 11 Nov Bangor-on-Dee Hurdle 16.5f Good 6/7 fig 96
- Alibey (hrs_52772237) | 4yo F | 168lb | OR 105 | draw 0 | jockey Tabitha Worsley | trainer Dylan Cunha (14d 3/20) | headgear h | last run 66 days | form 2-221P | MARKET 2.4% | 09:00 median 29.00 | Matchbook 44.00
    comment: Alibey won two starts back and has finished second in three of her last five, but she was pulled up last time out and returns after 66 days off.
    DATA: model 7.4% | style Leader (led 54% of runs) | runs in data 10 | last 3: 31 May Fakenham Hurdle 16f Good 1/5; 11 Sep Chester Flat 15.9f Good To Soft 6/12; 29 Sep Sedgefield Hurdle 16.8f Good PU/7
    DATA for: Official rating 105, 9 lb above field average; Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Carries 9 lb more than average; Pulled up in 1 of its last 5 jumps runs

## 2:38 Uttoxeter | race_id rac_32306546415 | Support The Injured Jockeys Fund Novices' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m4f189y | going Good | Turf | 10 runners | rating band 0-115 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mossy Fen Coolio (hrs_49757750) | 6yo G | 168lb | OR 115 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 5/30) | headgear - | last run 33 days | form /424-2 | MARKET 31.3% | 09:00 median 2.75 | Matchbook 3.10
    comment: He has run over today's trip and going, though he is yet to win and carries 168 lb.
    DATA: model 15.1% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 21 Mar Bangor-on-Dee Hurdle 19.6f Good 2/10; 12 Apr Ffos Las Hurdle 20f Good To Soft 4/10; 1 Nov Worcester Chase 20f Good To Soft 2/15 fig 115
    DATA for: Official rating 115, 6 lb above field average; Last-run finishing speed +5.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Kelijoe (hrs_49757225) | 6yo G | 158lb | OR 105 | draw 0 | jockey Charlie Hammond | trainer Stuart Edmunds (14d 2/15) | headgear - | last run 44 days | form 14U-23 | MARKET 22.0% | 09:00 median 4.00 | Matchbook 4.30
    comment: Kelijoe arrives with a third last time out and a second the run before, but he's a win five starts back in an otherwise patchy book, with an unseated three starts back, and 158 lb is a hefty burden after 44 days off.
    DATA: model 13.1% | style Unknown | runs in data 4 | last 3: 14 Mar Uttoxeter Chase 20f Soft UR/5; 7 Oct Worcester Chase 20f Good 2/6; 21 Oct Worcester Chase 16.5f Good To Soft 3/9 fig 101
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Mombasa (hrs_30709959) | 7yo G | 165lb | OR 112 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/18) | headgear - | last run 265 days | form 4/433- | MARKET 15.4% | 09:00 median 5.50 | Matchbook 6.40
    comment: The one concern is a 265-day absence, which raises doubts about fitness under 165 lb.
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 15 Jan Wincanton Chase 25.1f Heavy 4/8; 12 Feb Leicester Chase 20.1f Heavy 3/5; 14 Mar Uttoxeter Chase 24f Soft 3/6
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Returns from a 265-day break
- Matthias (hrs_38073994) | 7yo G | 156lb | OR 103 | draw 0 | jockey Adam Wedge | trainer Anthony Honeyball (14d 3/20) | headgear - | last run 247 days | form /3556- | MARKET 7.4% | 09:00 median 12.00 | Matchbook 13.00
    comment: Matthias is yet to win in his last four starts, with a third four starts back the pick of that form and a sixth last time out, and he returns after 247 days off.
    DATA: model 6.7% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 5 Feb Lingfield Hurdle 19.5f Heavy 5/6; 25 Feb Wincanton Hurdle 15.2f Good To Soft 5/18; 1 Apr Wincanton Hurdle 21.4f Good 6/8
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 103, 6 lb below field average; Last-run finishing speed -7.3% vs that field (faded); Returns from a 247-day break; First run over fences in our data
- Pertemps (hrs_47377484) | 6yo G | 166lb | OR 113 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/50) | headgear t (1st time) | last run 289 days | form /623P- | MARKET 7.2% | 09:00 median 11.00 | Matchbook 14.50
    comment: Pertemps was pulled up last time out after a third two starts back and a second three starts back, and he returns from 289 days off, which is a big question mark.
    DATA: model 12.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 22 Jan Huntingdon Hurdle 15.8f Soft 3/16; 18 Feb Southwell Hurdle 20.4f Soft PU/13
    DATA for: Trainer 24% wins (12/50), last 14 days; First-time headgear
    DATA against: Returns from a 289-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over fences in our data
- Havefunontherun (hrs_50401757) | 6yo G | 160lb | OR 107 | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 3/28) | headgear tp | last run 174 days | form 427-57 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 16.50
    DATA: model 7.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 11 May Southwell Hurdle 20.4f Good 6/10; 13 Jun Uttoxeter Hurdle 23.3f Good 7/10
    DATA against: Last-run finishing speed -2.4% vs that field (faded); Returns from a 174-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Hawaii du Mestivel (hrs_27566014) | 9yo G | 157lb | OR 104 | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 1/20) | headgear tp | last run 240 days | form 1/PP2- | MARKET 4.0% | 09:00 median 19.00 | Matchbook 28.00
    comment: Hawaii du Mestivel was second last time out, but that came 240 days ago, he was pulled up in the two runs before it, and his trainer is 1 from 20 lately.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Feb Kempton Chase 24f Good To Soft PU/10; 14 Mar Uttoxeter Chase 20f Soft PU/5; 8 Apr Fontwell Chase 21.6f Good To Soft 2/4
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly)
    DATA against: Returns from a 240-day break; Pulled up in 2 of its last 3 jumps runs; Aged 9, older than most of this field
- Plains Drifter (hrs_46697273) | 6yo G | 167lb | OR 114 | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 3/28) | headgear - | last run 14 days | form 2321-8 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 40.00
    comment: Plains Drifter bounced back from a second and third before that with a win two starts back, and he has run over today's trip and going before, so he rates a serious threat off 167 lb. The risk is an eighth last time out, though he returns after just 14 days.
    DATA: model 17.7% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 15 Mar Market Rasen Hurdle 20.6f Good To Soft 2/8; 14 Apr Market Rasen Hurdle 20.6f Good 1/6; 20 Nov Chepstow Chase 19.5f Good 8/11
    DATA for: Official rating 114, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -5.5% vs that field (faded); Carries 6 lb more than average
- Highbury Hill (hrs_46547207) | 5yo M | 150lb | OR 97 | draw 0 | jockey James Best | trainer Nigel Hawke (14d 1/8) | headgear - | last run 30 days | form 7153-0 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 50.00
    comment: In her favour, she has run over today's trip and going and was third two starts back.
    DATA: model 9.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 27 Feb Doncaster Hurdle 24.4f Good To Soft 5/7; 13 Apr Hexham Hurdle 20.1f Good 3/9; 4 Nov Chepstow Hurdle 19.5f Good To Soft 11/16
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 97, 12 lb below field average; Last-run finishing speed -10.2% vs that field (faded); First run over fences in our data
- Sweating Bullets (hrs_35150402) | 7yo G | 168lb | OR 115 | draw 0 | jockey Mr James King(3) | trainer Tom George (14d 1/3) | headgear t | last run 33 days | form 44/3-8 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 85.00
    comment: Unexposed and open to improvement, Sweating Bullets is yet to win in his last four starts but was third two starts back and fourth in the two runs before that, though he finished eighth last time out. He returns after 33 days off and carries 168 lb off an official mark of 115.
    DATA: model 4.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Nov Worcester Chase 16.5f Good To Soft 8/10
    DATA for: Official rating 115, 6 lb above field average
    DATA against: Last-run finishing speed -5.9% vs that field (faded); Carries 6 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on

## 3:08 Uttoxeter | race_id rac_32306548352 | Moorland Contract Group Novices' Handicap Hurdle Race
Hurdle | Class 5 | 2m3f207y | going Good | Turf | 9 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Titanium Ring (hrs_58469229) | 5yo G | 168lb | OR 105 | draw 0 | jockey Ciaran Gethings | trainer Henry Daly (14d 2/13) | headgear - | last run 28 days | form 5624-3 | MARKET 30.1% | 09:00 median 2.88 | Matchbook 3.15
    comment: Titanium Ring has been in the frame in two of his last three, a third last time out and a second three starts back, and a 28-day break suggests he's fresh. He has run over today's trip and going before, though 168 lb is a hefty burden and he is still yet to win recently.
    DATA: model 23.3% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 21 Mar Bangor-on-Dee Hurdle 19.6f Good 2/10; 18 Apr Bangor-on-Dee Hurdle 19.6f Good 4/9; 6 Nov Hexham Hurdle 20f Good 3/9 fig 105
    DATA for: Best recent form figure 105, 8 lb above field average; Official rating 105, 9 lb above field average; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Savanna Storm (hrs_64360870) | 4yo G | 160lb | OR 97 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Tom Lacey (14d 1/8) | headgear - | last run 20 days | form 748741 | MARKET 21.0% | 09:00 median 4.00 | Matchbook 4.60
    comment: Savanna Storm won last time out, but that was his only success in his last six starts, with a string of fourths, sevenths and an eighth before it, so consistency is a worry.
    DATA: model 8.0% | style Held up (led 4% of runs) | runs in data 6 | last 3: 10 Sep Worcester Hurdle 16f Good 7/12; 28 Sep Newton Abbot Hurdle 16.8f Good 4/6; 14 Nov Uttoxeter Hurdle 16f Good 1/12 fig 102
    DATA for: Best recent form figure 102, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Supreme Shot (hrs_50401715) | 5yo G | 164lb | OR 101 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 4/32) | headgear - | last run 44 days | form 7632-1 | MARKET 17.6% | 09:00 median 5.00 | Matchbook 5.40
    comment: Supreme Shot arrives a last-time-out winner, with a second and a third before that, and he has run over today's trip and on this going before. The one concern is a 44-day absence, plus 164 lb on his back.
    DATA: model 16.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 21 Feb Newcastle Hurdle 16.9f Good To Soft 3/7; 18 Mar Huntingdon Hurdle 19.6f Good 2/6; 21 Oct Worcester Hurdle 20f Good To Soft 1/8 fig 101
    DATA for: Best recent form figure 101, 4 lb above field average; Official rating 101, 5 lb above field average; Last-run finishing speed +3.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Finjimk (hrs_63389242) | 4yo G | 145lb | OR 82 | draw 0 | jockey Kielan Woods | trainer Nick Scholfield (14d 0/12) | headgear - | last run 36 days | form 8800P2 | MARKET 11.3% | 09:00 median 7.50 | Matchbook 8.60
    comment: Finjimk bounced back with a second last time out, but he was pulled up two starts back and is winless in his last six, with a pair of eighths further back.
    DATA: model 5.3% | style Held up (led 4% of runs) | runs in data 7 | last 3: 26 Sep Market Rasen Hurdle 18.6f Good 11/11; 7 Oct Worcester Hurdle 16f Good PU/10; 29 Oct Stratford Hurdle 18.5f Good To Soft 2/11 fig 82
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 82, 14 lb below field average; Official rating 82, 14 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Built By Rossies (hrs_412712104) | 7yo M | 158lb | OR 95 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/50) | headgear - | last run 26 days | form 1/43-7 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 18.50
    comment: Built By Rossies has a winner four starts back and a third two runs ago, but she was a seventh last time out and carries 158 lb, a hefty burden.
    DATA: model 8.0% | style Unknown | runs in data 1 | last 3: 8 Nov Ffos Las Hurdle 20f Soft 7/8
    DATA for: Trainer 24% wins (12/50), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Tao Enki (hrs_40959842) | 6yo G | 164lb | OR 101 | draw 0 | jockey Tristan Durrell | trainer Alastair Ralph (14d 1/10) | headgear b (1st time) | last run 20 days | form 7-2637 | MARKET 5.4% | 09:00 median 15.00 | Matchbook 19.00
    DATA: model 14.1% | style Held up (led 3% of runs) | runs in data 6 | last 3: 30 May Stratford Hurdle 22f Good To Firm 6/10; 17 Oct Stratford Hurdle 22f Good 3/7 fig 103; 14 Nov Uttoxeter Hurdle 20f Good 7/8 fig 88
    DATA for: Best recent form figure 103, 6 lb above field average; Official rating 101, 5 lb above field average; First-time headgear
    DATA against: Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Espoir des Forges (hrs_38433262) | 8yo G | 161lb | OR 98 | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 2/8) | headgear - | last run 25 days | form 273P/8 | MARKET 3.7% | 09:00 median 23.00 | Matchbook 28.00
    DATA: model 8.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 9 Nov Carlisle Hurdle 19.5f Good To Soft 8/10 fig 86
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Best recent form figure 86, 10 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Miss Jocund (hrs_55545574) | 5yo M | 165lb | OR 102 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/15) | headgear - | last run 134 days | form 35-953 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 34.00
    comment: Third last time out, and a third five starts back too, so Miss Jocund has hit the frame without a win, though 134 days off is a concern.
    DATA: model 14.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 11 May Killarney Hurdle 22.5f Good To Yielding 9/16; 13 Jun Downpatrick Hurdle 18.8f Good 5/10; 23 Jul Wexford Hurdle 20f Good 3/11
    DATA for: Official rating 102, 6 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Carries 6 lb more than average; Returns from a 134-day break; Race comments mention jumping mistakes in 3 of its last 3 runs
- Knowstone (hrs_58931243) | 4yo F | 143lb | OR 80 | draw 0 | jockey James Best | trainer Nigel Hawke (14d 1/8) | headgear - | last run 44 days | form 55-7 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 65.00
    comment: Knowstone is winless in her last three, finishing a seventh last time out after two fifths, and a 44-day break does little to ease concerns.
    DATA: model 1.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Oct Worcester Hurdle 16f Good To Soft 7/10
    DATA for: Carries 16 lb less than average
    DATA against: Official rating 80, 16 lb below field average; Last-run finishing speed -3.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
