# Card review packet: Sandown, 2026-12-04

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


## 12:40 Sandown | race_id rac_32306525108 | Daily Tips On Betting.Betfair 'Introductory' Juvenile Hurdle Race (GBB Race)
Hurdle | Class 2 | 1m7f216y | going Soft (g/s Places (chase), Good, H Places (hurdle), Soft) | Turf | 7 runners | rating band - | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mix Match (hrs_17394660353) | 3yo G | 161lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/20) | headgear t (1st time) | last run 163 days | form 1 | MARKET 50.1% | 09:00 median 1.80 | Matchbook 1.91
    comment: Mix Match won last time out in his only recent start, so he's unexposed and open to improvement, though he returns after 163 days off and carries 161 lb. A yard in good form, with six winners from 20 lately, adds interest.
    DATA: model 12.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 30% wins (6/20), last 14 days; First-time headgear
    DATA against: Returns from a 163-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Heroics (hrs_57535947) | 3yo G | 156lb | OR - | draw 0 | jockey Tom Bellamy | trainer Alan King (14d 2/22) | headgear - | last run 37 days | form - | MARKET 30.0% | 09:00 median 2.88 | Matchbook 3.30
    comment: Heroics is unexposed, with no recorded form to go on, so he is open to improvement. He returns after 37 days off and carries 156 lb, which is a notable weight to shoulder.
    DATA: model 30.1% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 18 Aug Wolverhampton Flat 14f Standard 1/9; 17 Sep Yarmouth Flat 14.1f Good 2/10; 28 Oct Nottingham Flat 14f Soft 4/13 fig 79
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: First run over hurdles in our data
- Westender (hrs_49143843) | 3yo G | 156lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 7/32) | headgear - | last run 39 days | form - | MARKET 9.1% | 09:00 median 9.50 | Matchbook 11.00
    comment: Westender is unexposed and open to improvement, with no recorded form to go on, so he's one to take on trust. He returns after 39 days off and carries 156 lb.
    DATA: model 10.9% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 5 Aug Kempton Flat 11f Standard To Slow 7/12; 19 Aug Kempton Flat 12f Standard To Slow 8/12; 26 Oct Leicester Flat 10f Soft 2/16 fig 64
    DATA for: Trainer 22% wins (7/32), last 14 days
    DATA against: First run over hurdles in our data
- Valpovo (hrs_53572309) | 3yo G | 156lb | OR - | draw 0 | jockey Robert Dunne | trainer Ian Williams (14d 1/37) | headgear - | last run 55 days | form 4 | MARKET 4.2% | 09:00 median 21.00 | Matchbook 24.00
    comment: The main risk is a 55-day break combined with a stable struggling at 1/37 in the last 14 days.
    DATA: model 8.6% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 12 Jun Chester Flat 10.3f Soft 9/9; 4 Jul Sandown Flat 9.9f Good To Firm 8/8; 10 Oct Chepstow Hurdle 16.1f Good To Soft 4/11
- Wedonttellthetruth (hrs_59367280) | 3yo G | 156lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Fergal O'Brien (14d 3/28) | headgear - | last run 31 days | form 4 | MARKET 3.7% | 09:00 median 24.00 | Matchbook 26.00
    comment: Carrying 156 lb is his only real question.
    DATA: model 18.1% | style Held up (led 3% of runs) | runs in data 8 | last 3: 18 Sep Wolverhampton Flat 16.5f Standard 3/6; 8 Oct Southwell Flat 14.1f Standard 4/12; 3 Nov Warwick Hurdle 16f Good 4/7 fig 92
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Next Guilian (hrs_65451638) | 3yo G | 156lb | OR - | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/6) | headgear - | last run 84 days | form - | MARKET 1.6% | 09:00 median 41.00 | Matchbook 100.00
    comment: Next Guilian is unexposed with no recorded form to go on, and he returns after 84 days off carrying 156 lb.
    DATA: model 14.0% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 13 Jul Windsor Flat 8.1f Good To Firm 5/11; 12 Aug Ffos Las Flat 8f Good 4/5; 11 Sep Salisbury Flat 9.9f Soft 4/10
    DATA against: First run over hurdles in our data
- Rebel Legend (hrs_62326453) | 3yo G | 156lb | OR - | draw 0 | jockey Tom Cannon | trainer Jamie Moore & Josh Moore (14d 7/32) | headgear b | last run 19 days | form P | MARKET 1.4% | 09:00 median 51.00 | Matchbook 100.00
    comment: Lightly raced and unexposed, Rebel Legend was pulled up last time out, so there's little to go on, though he's back quickly after 19 days. He carries 156 lb and remains open to improvement, yet to win in his only recent start.
    DATA: model 6.4% | style Held up (led 8% of runs) | runs in data 2 | last 3: 28 Mar Doncaster Flat 10.2f Good To Soft 9/9; 15 Nov Fontwell Hurdle 17.5f Soft PU/10
    DATA for: Trainer 22% wins (7/32), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 1:10 Sandown | race_id rac_32306527045 | Best Odds On The Betfair Exchange Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 1m7f99y | going Good To Soft (g/s Places (chase), Good, H Places (hurdle), Soft) | Turf | 9 runners | rating band 0-125 | age 4yo+
DATA pace: Lone leader - Smoke Trail is the only habitual front-runner and may be allowed an easy lead.
- Smoke Trail (hrs_51558066) | 5yo G | 165lb | OR 122 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 1/22) | headgear - | last run 41 days | form 3341-2 | MARKET 21.6% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    comment: Smoke Trail has been consistent, second last time out and a winner two starts back, and he has run over today's trip, but a 41-day break and a stable cold at 1/22 temper the appeal.
    DATA: model 18.5% | style Leader (led 63% of runs) | runs in data 4 | last 3: 28 Feb Newbury Hurdle 16.3f Good To Soft 4/6; 20 Apr Kelso Hurdle 18.1f Good 1/9; 24 Oct Kelso Chase 17f Good 2/4 fig 121
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Rula Bula (hrs_37633204) | 7yo M | 168lb | OR 125 | draw 0 | jockey Richie McLernon | trainer Jonjo & A.J. O'Neill (14d 5/30) | headgear - | last run 26 days | form 75-2U1 | MARKET 16.6% | 09:00 median 5.00 | Matchbook 6.00
    comment: Rula Bula won last time out and ran only 26 days ago, so she arrives fresh and in form, and she has run over today's trip before. The risk is the unseated rider two starts back, plus a hefty 168 lb to carry.
    DATA: model 18.7% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 16 Oct Uttoxeter Chase 16f Good 2/5 fig 126; 4 Nov Chepstow Chase 16f Good UR/4; 8 Nov Ffos Las Chase 16f Good 1/4 fig 126
    DATA for: Best recent form figure 126, 6 lb above field average; Official rating 125, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Piper Park (hrs_34073361) | 7yo M | 167lb | OR 124 | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 1/8) | headgear ht | last run 23 days | form 6/26-4 | MARKET 13.3% | 09:00 median 6.50 | Matchbook 7.20
    comment: Piper Park makes plenty of appeal on profile: fourth last time out, a second three starts back, and fresh enough after 23 days off, while she has run over today's trip.
    DATA: model 3.7% | style Unknown | runs in data 3 | last 3: 5 Feb Huntingdon Chase 19.9f Soft 2/6; 13 Mar Cheltenham Chase 20.6f Good To Soft 6/8; 11 Nov Bangor-on-Dee Chase 17.5f Good 4/8 fig 121
- Haas Boy (hrs_24493847) | 9yo G | 163lb | OR 120 | draw 0 | jockey Lorcan Williams | trainer Chester Williams (14d 0/2) | headgear tp | last run 34 days | form 611-27 | MARKET 11.7% | 09:00 median 7.00 | Matchbook 8.60
    comment: In his favour, he's won twice in his last five starts, three and four runs back, and was second two starts back, and has run over today's trip.
    DATA: model 13.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 29 Mar Ascot Chase 16.8f Good 1/5; 11 Oct Chepstow Hurdle 16.1f Good To Soft 2/8; 31 Oct Ascot Chase 17f Good 7/11 fig 114
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 114, 6 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Joker de Mai (hrs_32458629) | 7yo G | 162lb | OR 119 | draw 0 | jockey Sam Twiston-Davies | trainer Clive Boultbee-Brooks (14d 0/2) | headgear p (1st time) | last run 43 days | form 4330-5 | MARKET 9.0% | 09:00 median 10.00 | Matchbook 10.50
    comment: The risk is a 43-day absence and 162 lb, after a fifth last time out.
    DATA: model 8.1% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 20 Feb Warwick Chase 20f Soft 3/5; 9 Apr Aintree Chase 21.1f Good To Soft 13/24; 22 Oct Ffos Las Chase 16f Soft 5/6 fig 113
    DATA for: First-time headgear
    DATA against: Best recent form figure 113, 7 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Kotmask (hrs_27766480) | 8yo G | 170lb | OR 127 | draw 0 | jockey Cian Murphy(10) | trainer Jamie Moore & Josh Moore (14d 7/32) | headgear - | last run 242 days | form 2F234- | MARKET 8.9% | 09:00 median 10.00 | Matchbook 9.80
    comment: Kotmask has been in the frame in three of his last five, finishing a fourth last time out, a third two starts back and a second three starts back, and he has run over today's trip.
    DATA: model 10.8% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 27 Feb Newbury Chase 16.4f Good To Soft 2/4; 21 Mar Newbury Chase 16.4f Good To Soft 3/5; 6 Apr Plumpton Chase 17f Good 4/5
    DATA for: Official rating 127, 8 lb above field average; Trainer 22% wins (7/32), last 14 days; Good recent finishing positions
    DATA against: Carries 8 lb more than average; Returns from a 242-day break; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Rumoursareflying (hrs_32982838) | 8yo G | 164lb | OR 121 | draw 0 | jockey Paul O'Brien | trainer Pam Sly (14d 0/6) | headgear - | last run 33 days | form 1414-2 | MARKET 7.1% | 09:00 median 12.00 | Matchbook 14.00
    comment: Rumoursareflying showed solid recent form, second last time out and a winner three starts back, and he has run over today's trip, but a 33-day break and 164 lb on his back are a concern.
    DATA: model 10.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 19 Mar Ludlow Chase 16f Good 1/4; 4 Apr Huntingdon Chase 16.5f Good 4/6; 1 Nov Huntingdon Chase 16.5f Good 2/8 fig 124
    DATA for: Best recent form figure 124, 4 lb above field average; Last-run finishing speed +4.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Hypotenus (hrs_26525415) | 7yo G | 149lb | OR 106 | draw 0 | jockey Callum Pritchard | trainer Joe Tickle (14d 1/9) | headgear - | last run 145 days | form 33-343 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 15.00
    comment: Hypotenus is consistent but yet to win in his last five, finishing third last time out, fourth two starts back, then third on his other three outings, and he returns after 145 days off.
    DATA: model 8.7% | style Unknown | runs in data 8 | last 3: 13 May Perth Chase 16f Good To Soft 3/7; 7 Jun Perth Chase 16f Good 4/5; 12 Jul Perth Chase 16f Good 3/6
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 13 lb less than average
    DATA against: Official rating 106, 13 lb below field average; Returns from a 145-day break
- Jack Sparrow Grey (hrs_37988048) | 7yo G | 151lb | OR 108 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 7/32) | headgear - | last run 542 days | form 1/111- | MARKET 5.3% | 09:00 median 15.00 | Matchbook 20.00
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (7/32), last 14 days; Carries 11 lb less than average
    DATA against: Official rating 108, 11 lb below field average; Returns from a 542-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:40 Sandown | race_id rac_32306528982 | Betfair Winter Novices' Hurdle Race (Grade 2) (GBB Race)
Hurdle | Class 1 | 2m3f178y | going Soft (g/s Places (chase), Good, H Places (hurdle), Soft) | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Lone leader - Tread Carefully is the only habitual front-runner and may be allowed an easy lead.
- Vango Can Go (hrs_50666875) | 5yo G | 156lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 29/96) | headgear - | last run 37 days | form /138-1 | MARKET 31.7% | 09:00 median 2.75 | Matchbook 3.10
    DATA: model 6.6% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 11 Mar Cheltenham NH Flat 16.4f Good 8/21; 28 Oct Newton Abbot Hurdle 21.5f Good To Soft 1/4 fig 115
    DATA for: Trainer 30% wins (29/96), last 14 days; Last-run finishing speed +6.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- West Hill Verde (hrs_39528776) | 6yo G | 159lb | OR 137 | draw 0 | jockey Callum Pritchard | trainer Seamus Mullins (14d 1/5) | headgear - | last run 56 days | form 3233-1 | MARKET 25.7% | 09:00 median 3.50 | Matchbook 3.65
    DATA: model 15.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 28 Feb Kelso Hurdle 18.1f Good To Soft 3/10; 18 Apr Ayr Hurdle 21.4f Heavy 3/8; 9 Oct Chepstow Hurdle 19.5f Good To Soft 1/11
    DATA for: Official rating 137, 10 lb above field average; Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +6.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- New Rules (hrs_58963037) | 5yo G | 156lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 5/29) | headgear - | last run 30 days | form 1-1 | MARKET 18.8% | 09:00 median 4.50 | Matchbook 5.40
    DATA: model 11.4% | style Unknown | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft 1/14 fig 110
    DATA for: Last-run finishing speed +7.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Smokehouse (hrs_50666917) | 5yo G | 156lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/20) | headgear - | last run 28 days | form 1/2-1 | MARKET 11.9% | 09:00 median 7.50 | Matchbook 8.20
    DATA: model 15.4% | style Held up (led 8% of runs) | runs in data 2 | last 3: 18 Feb Southwell NH Flat 15.8f Soft 2/11; 6 Nov Fontwell Hurdle 17.5f Good 1/10 fig 108
    DATA for: Trainer 30% wins (6/20), last 14 days; Last-run finishing speed +7.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 108, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Nimba (hrs_49974260) | 5yo G | 156lb | OR 123 | draw 0 | jockey Paul O'Brien | trainer Mickey Bowen (14d 1/13) | headgear - | last run 26 days | form 112-31 | MARKET 4.7% | 09:00 median 19.00 | Matchbook 21.00
    DATA: model 20.7% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 14 Mar Fontwell NH Flat 17.7f Soft 2/5; 10 Oct Chepstow Hurdle 19.5f Good To Soft 3/13; 8 Nov Sandown Hurdle 20f Good To Soft 1/3 fig 121
    DATA for: Best recent form figure 121, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- Tread Carefully (hrs_50401750) | 5yo G | 156lb | OR 120 | draw 0 | jockey Toby McCain-Mitchell | trainer Nigel & Willy Twiston-Davies (14d 3/24) | headgear - | last run 44 days | form 52U2-1 | MARKET 4.7% | 09:00 median 19.00 | Matchbook 21.00
    DATA: model 20.4% | style Leader (led 83% of runs) | runs in data 4 | last 3: 2 Mar Southwell Hurdle 15.8f Soft UR/9; 5 Apr Market Rasen Hurdle 20.6f Good 2/5; 21 Oct Fontwell Hurdle 19f Soft 1/11 fig 120
    DATA for: Best recent form figure 120, 7 lb above field average; Last-run finishing speed +8.1% vs that field (finished strongly); Pace: may get an uncontested lead
    DATA against: Official rating 120, 7 lb below field average; Fell or unseated in 1 of its last 4 jumps runs
- Petersham Place (hrs_17393782147) | 6yo G | 156lb | OR - | draw 0 | jockey Robert Dunne | trainer Olly Murphy (14d 12/50) | headgear - | last run 50 days | form 1-1 | MARKET 2.5% | 09:00 median 34.00 | Matchbook 42.00
    DATA: model 10.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 15 Oct Perth Hurdle 20f Soft 1/8 fig 104
    DATA for: Trainer 24% wins (12/50), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 104, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 2:15 Sandown | race_id rac_32306530919 | Betfair Esher Novices' Steeple Chase (Grade 2) (GBB Race)
Chase | Class 1 | 3m0f42y | going Good To Soft (g/s Places (chase), Good, H Places (hurdle), Soft) | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Johnny's Jury (hrs_48447378) | 6yo G | 158lb | OR 147 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/20) | headgear - | last run 33 days | form 1113-1 | MARKET 42.0% | 09:00 median 2.25 | Matchbook 2.30
    DATA: model 33.7% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 13 Mar Cheltenham Hurdle 24f Good To Soft 1/22; 10 Apr Aintree Hurdle 24.7f Good To Soft 3/12; 1 Nov Worcester Chase 23f Good To Soft 1/7 fig 127
    DATA for: Official rating 147, 5 lb above field average; Trainer 30% wins (6/20), last 14 days; Last-run finishing speed +5.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 127, 6 lb below field average
- No Drama This End (hrs_39808531) | 6yo G | 158lb | OR 140 | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 5/29) | headgear - | last run 27 days | form 11P1-4 | MARKET 32.0% | 09:00 median 2.88 | Matchbook 3.10
    DATA: model 15.0% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 11 Mar Cheltenham Hurdle 21f Good PU/21; 22 Apr Perth Hurdle 23.9f Good 1/4; 7 Nov Aintree Chase 20f Good To Soft 4/4 fig 136
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Chart Topper (hrs_35175931) | 7yo G | 158lb | OR 145 | draw 0 | jockey Mr P. W. Mullins | trainer W. P. Mullins (14d 19/72) | headgear - | last run 40 days | form F03-51 | MARKET 11.4% | 09:00 median 8.00 | Matchbook 8.80
    DATA: model 27.0% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 11 Apr Aintree Hurdle 24.7f Good To Soft 3/22; 6 Oct Galway Chase 18.2f Yielding To Soft 5/8; 25 Oct Galway (IRE) Chase 22.5f Soft To Heavy 1/6 fig 128
    DATA for: Trainer 26% wins (19/72), last 14 days; Good recent finishing positions
    DATA against: Best recent form figure 128, 5 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Captain Teague (hrs_28824467) | 8yo G | 158lb | OR 142 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 29/96) | headgear - | last run 51 days | form /P6P-1 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 9.80
    DATA: model 14.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 14 Feb Ascot Hurdle 19.3f Good To Soft 6/15; 10 Apr Aintree Hurdle 20f Good To Soft PU/22; 14 Oct Ffos Las Chase 19.5f Soft 1/4 fig 141
    DATA for: Best recent form figure 141, 8 lb above field average; Trainer 30% wins (29/96), last 14 days
    DATA against: Pulled up in 2 of its last 4 jumps runs
- Intosomethinggood (hrs_46759076) | 5yo G | 158lb | OR 135 | draw 0 | jockey Toby McCain-Mitchell | trainer Nigel & Willy Twiston-Davies (14d 3/24) | headgear - | last run 21 days | form P1-132 | MARKET 3.6% | 09:00 median 26.00 | Matchbook 28.00
    DATA: model 10.0% | style Held up (led 5% of runs) | runs in data 5 | last 3: 18 Sep Newton Abbot Chase 21f Good 1/3; 6 Nov Aintree Chase 25f Good To Soft 3/3 fig 127; 13 Nov Cheltenham Chase 25f Good 2/5 fig 131
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Official rating 135, 7 lb below field average; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 2:50 Sandown | race_id rac_32306532856 | Bet At Your Best With Betfair Handicap Steeple Chase (Challenger Staying Chase Series Qualifier) (GBB Race)
Chase | Class 3 | 3m0f42y | going Good To Soft (g/s Places (chase), Good, H Places (hurdle), Soft) | Turf | 9 runners | rating band 0-135 | age 4yo+
DATA pace: Lone leader - Welcom To Cartries is the only habitual front-runner and may be allowed an easy lead.
- Top Guy (hrs_412693680) | 6yo G | 155lb | OR 114 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 29/96) | headgear - | last run 11 days | form 16-351 | MARKET 29.4% | 09:00 median 3.00 | Matchbook 3.20 | CHECK (skip line 2.85)
    comment: He has run over today's trip and the yard is flying, but 155 lb is a hefty burden to carry.
    DATA: model 7.9% | style Held up (led 5% of runs) | runs in data 8 | last 3: 12 Oct Worcester Chase 23f Good To Soft 3/5; 27 Oct Bangor-on-Dee Chase 20.5f Good To Soft 5/13 fig 101; 23 Nov Bangor-on-Dee Chase 24f Good To Soft 1/12 fig 118
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Trainer 30% wins (29/96), last 14 days; Last-run finishing speed +6.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 114, 12 lb below field average
- Jarrive de Mee (hrs_38203221) | 7yo G | 168lb | OR 134 | draw 0 | jockey Mr P. W. Mullins | trainer W. P. Mullins (14d 19/72) | headgear - | last run 42 days | form 4/6-64 | MARKET 15.7% | 09:00 median 5.50 | Matchbook 6.00
    DATA: model 13.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 24 Sep Listowel Chase 22f Good 6/11; 23 Oct Cheltenham Chase 16f Good To Soft 4/5 fig 113
    DATA for: Official rating 134, 8 lb above field average; Trainer 26% wins (19/72), last 14 days
    DATA against: Best recent form figure 113, 6 lb below field average; Recent figures 21 lb below its current mark (looks high in the weights); Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Kikijo (hrs_45982279) | 6yo G | 161lb | OR 127 | draw 0 | jockey Callum Pritchard | trainer Philip Hobbs & Johnson White (14d 2/13) | headgear - | last run 27 days | form 1100-0 | MARKET 14.6% | 09:00 median 6.00 | Matchbook 6.40
    comment: Kikijo won four and five starts back but has been unplaced in his last three outings, and he returns after 27 days carrying 161 lb off an official mark of 127.
    DATA: model 9.4% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 12 Mar Cheltenham Hurdle 24f Good 18/24; 11 Apr Aintree Hurdle 24.7f Good To Soft 15/22; 7 Nov Aintree Hurdle 24.5f Good To Soft 14/14
    DATA against: Poor recent finishing positions; First run over fences in our data
- Blenkinsop (hrs_27551125) | 9yo G | 156lb | OR 122 | draw 0 | jockey Sam Twiston-Davies | trainer Henry Daly (14d 2/13) | headgear - | last run 23 days | form /516-4 | MARKET 11.0% | 09:00 median 7.00 | Matchbook 9.60
    comment: Blenkinsop was a fourth last time out, 23 days ago, and a winner three starts back, though a sixth followed in between, and he has run over today's trip.
    DATA: model 5.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Nov Bangor-on-Dee Chase 24f Good 4/5
    DATA against: Last-run finishing speed -4.9% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Welcom To Cartries (hrs_33274892) | 8yo G | 166lb | OR 132 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/20) | headgear t | last run 256 days | form /61P3- | MARKET 10.5% | 09:00 median 8.00 | Matchbook 9.20
    comment: The one concern is a 256-day absence, with 166 lb to carry.
    DATA: model 13.5% | style Leader (led 57% of runs) | runs in data 2 | last 3: 17 Jan Ascot Chase 23.8f Soft PU/11; 23 Mar Kempton Chase 24f Good 3/5
    DATA for: Official rating 132, 6 lb above field average; Trainer 30% wins (6/20), last 14 days; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -4.5% vs that field (faded); Carries 5 lb more than average; Returns from a 256-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Ile de Jersey (hrs_27251007) | 8yo M | 163lb | OR 129 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 4/22) | headgear - | last run 32 days | form 216P-2 | MARKET 7.0% | 09:00 median 11.00 | Matchbook 15.50
    comment: Ile de Jersey bounces back from a pulled up with a second last time out, and she has a win four starts back in her recent form, plus she has run over today's trip and is fresh after 32 days off. A weight of 163 lb is the one reservation.
    DATA: model 15.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Nov Plumpton Chase 25.5f Good 2/6 fig 127
    DATA for: Best recent form figure 127, 8 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Invincible Nao (hrs_29379469) | 8yo G | 156lb | OR 122 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 7/32) | headgear - | last run 19 days | form 4364-P | MARKET 5.9% | 09:00 median 15.00 | Matchbook 16.00
    comment: Pulled up last time out after a fourth and a sixth in the two runs before, Invincible Nao is winless in his last five and hard to fancy off 156 lb, though he has run over today's trip and is back quickly after 19 days.
    DATA: model 11.1% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 14 Feb Ascot Chase 23.8f Good To Soft 6/11; 7 Mar Sandown Chase 24.2f Soft 4/8; 15 Nov Fontwell Chase 27.5f Soft PU/11
    DATA for: Trainer 22% wins (7/32), last 14 days
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Deafening Silence (hrs_24495177) | 9yo G | 167lb | OR 133 | draw 0 | jockey Richie McLernon | trainer Jonjo & A.J. O'Neill (14d 5/30) | headgear - | last run 265 days | form /234P- | MARKET 3.7% | 09:00 median 21.00 | Matchbook 29.00
    comment: Deafening Silence was a second, a third and a fourth in his three runs before being pulled up last time, and he has since had 265 days off, so fitness is the question.
    DATA: model 14.9% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 14 Feb Haydock Chase 28.4f Good To Soft 4/11; 14 Mar Uttoxeter Chase 34f Soft PU/16
    DATA for: Official rating 133, 7 lb above field average
    DATA against: Carries 6 lb more than average; Returns from a 265-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Dreaming Blue (hrs_19877732) | 9yo G | 155lb | OR 121 | draw 0 | jockey Tom Bellamy | trainer Anthony Honeyball (14d 3/20) | headgear t | last run 580 days | form 1425P/ | MARKET 2.1% | 09:00 median 41.00 | Matchbook 48.00
    comment: Dreaming Blue was pulled up last time out and returns after 580 days off, a big hurdle for a gelding carrying 155 lb.
    DATA: model 8.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 121, 5 lb below field average; Returns from a 580-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 3:25 Sandown | race_id rac_32306534793 | Betfair Exchange 'Four Years Old' Handicap Hurdle Race
Hurdle | Class 3 | 1m7f216y | going Soft (g/s Places (chase), Good, H Places (hurdle), Soft) | Turf | 10 runners | rating band 0-125 | age 4yo
DATA pace: Lone leader - Military Cross is the only habitual front-runner and may be allowed an easy lead.
- Thewoodcorner (hrs_58132893) | 4yo G | 166lb | OR 118 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 4/22) | headgear - | last run 199 days | form 1231-P | MARKET 20.0% | 09:00 median 4.33 | Matchbook 4.70 | CHECK (skip line 4.11)
    comment: Thewoodcorner won two starts back and five starts back, with a second and a third in between, so the profile is a strong one, and he has run over today's trip. The big risk is a pulled-up effort last time out and a 199-day absence.
    DATA: model 16.0% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 21 Mar Newbury Hurdle 18.8f Good To Soft 3/9; 12 Apr Ffos Las Hurdle 20f Good To Soft 1/10; 19 May Hexham Hurdle 20.1f Good PU/10
    DATA for: Has won at this trip or further
    DATA against: Returns from a 199-day break; Pulled up in 1 of its last 5 jumps runs
- Sytadel (hrs_17391197593) | 4yo G | 166lb | OR 118 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 29/96) | headgear t | last run 43 days | form 232 | MARKET 18.9% | 09:00 median 4.50 | Matchbook 5.20
    comment: Sytadel arrives in cracking nick, having finished second last time out, third two starts back and second three starts back, while the yard is flying at 30% over the last fortnight and he has run over today's trip. The one concern is that he is yet to win in that sequence, and he carries 166 lb after 43 days off.
    DATA: model 11.2% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 10 Sep Worcester Hurdle 16f Good 2/12; 4 Oct Uttoxeter Hurdle 15.8f Good 3/7; 22 Oct Carlisle Hurdle 17f Good 2/7 fig 117
    DATA for: Trainer 30% wins (29/96), last 14 days; Good recent finishing positions
- Crooked Path (hrs_50875335) | 4yo G | 168lb | OR 120 | draw 0 | jockey Jay Tidball(5) | trainer James Owen (14d 6/51) | headgear - | last run 21 days | form 1-3134 | MARKET 16.8% | 09:00 median 5.00 | Matchbook 5.90
    comment: Crooked Path arrives in solid form, fourth last time out, a third two starts back, and a winner three starts back, with two wins in his last five, and he has run over today's trip after 21 days off.
    DATA: model 16.0% | style Midfield (led 5% of runs) | runs in data 12 | last 3: 15 Oct Fontwell Hurdle 19f Good To Soft 1/5 fig 118; 23 Oct Cheltenham Hurdle 20f Good To Soft 3/11 fig 117; 13 Nov Cheltenham Hurdle 16.5f Good 4/16 fig 120
    DATA for: Official rating 120, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Military Cross (hrs_56278222) | 4yo G | 156lb | OR 108 | draw 0 | jockey Richie McLernon | trainer Sam England (14d 5/22) | headgear t | last run 21 days | form 2221 | MARKET 12.4% | 09:00 median 7.00 | Matchbook 7.60
    comment: Fit after 21 days, he has run over today's trip, though 156 lb is a hefty burden.
    DATA: model 11.3% | style Leader (led 57% of runs) | runs in data 6 | last 3: 7 Oct Sedgefield Hurdle 16.8f Good 2/9; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 2/11 fig 115; 13 Nov Sedgefield Hurdle 17f Good 1/7 fig 120
    DATA for: Recent figures 12 lb above its current mark (looks well handicapped); Trainer 23% wins (5/22), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 108, 5 lb below field average
- Gallivanted (hrs_44721880) | 4yo G | 157lb | OR 109 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/29) | headgear t | last run 11 days | form 3-72V3 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 12.50
    comment: Gallivanted arrives fit after 11 days, having finished third last time out and second three starts back, yet he's winless in recent starts and has run over today's trip.
    DATA: model 11.0% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 10 Oct Chepstow Hurdle 16.1f Good To Soft 7/12; 28 Oct Huntingdon Hurdle 16f Good 2/8 fig 108; 23 Nov Kempton Hurdle 16f Good 3/9 fig 104
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 108, 8 lb below field average
- Cayman Dancer (hrs_50065575) | 4yo G | 166lb | OR 118 | draw 0 | jockey Freddie Mitchell(3) | trainer Jamie Moore & Josh Moore (14d 7/32) | headgear - | last run 24 days | form 26-41V | MARKET 7.1% | 09:00 median 12.00 | Matchbook 14.00
    comment: Cayman Dancer won two starts back and has run over today's trip, but a void last time out leaves the latest run uninformative and he's 24 days fresh.
    DATA: model 8.1% | style Held up (led 4% of runs) | runs in data 5 | last 3: 29 Mar Ascot Hurdle 15.7f Good 6/10; 19 Oct Plumpton Hurdle 16f Good 4/5 fig 104; 2 Nov Plumpton Hurdle 16f Good 1/6 fig 117
    DATA for: Trainer 22% wins (7/32), last 14 days; Last-run finishing speed +3.5% vs that field (finished strongly); Has won at this trip or further
- Turenne (hrs_50556506) | 4yo G | 165lb | OR 117 | draw 0 | jockey Tom Bellamy | trainer David Pipe (14d 1/23) | headgear ht | wind surgery | last run 272 days | form 52F34- | MARKET 5.2% | 09:00 median 17.00 | Matchbook 19.00
    comment: The main risk is a 272-day absence, with the yard also out of form at 1/23 in the last fortnight.
    DATA: model 11.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 30 Jan Ffos Las Hurdle 15.8f Heavy 3/8; 7 Mar Sandown Hurdle 16f Soft 4/6
    DATA against: Returns from a 272-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Mistral St Georges (hrs_61910646) | 4yo G | 152lb | OR 104 | draw 0 | jockey Lorcan Murtagh | trainer Georgina Nicholls (14d 2/6) | headgear - | last run 237 days | form FU2- | MARKET 5.2% | 09:00 median 17.00 | Matchbook 19.00
    comment: Mistral St Georges is hard to fancy after 237 days off and a recent record of a fall and an unseated rider before a second last time out, though he is yet to win in that spell.
    DATA: model 4.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 27 Feb Newbury Hurdle 16.3f Good To Soft F/9; 31 Mar Bangor-on-Dee Hurdle 16.7f Good UR/7; 11 Apr Chepstow Hurdle 16.1f Good To Soft 2/7
    DATA for: Trainer 33% wins (2/6), last 14 days; Last-run finishing speed +2.7% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Official rating 104, 9 lb below field average; Returns from a 237-day break; Fell or unseated in 2 of its last 3 jumps runs
- Love Sonnet (hrs_47869136) | 4yo F | 161lb | OR 113 | draw 0 | jockey Tom Cannon | trainer Mitchell Hunt & Tim Vaughan (14d 1/8) | headgear - | last run 55 days | form 2114-9 | MARKET 3.8% | 09:00 median 20.00 | Matchbook 30.00
    comment: Love Sonnet was beaten into ninth last time out and returns from a 55-day break, which makes her hard to fancy, though she won three and four starts back, and she has run over today's trip.
    DATA: model 4.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 14 Feb Haydock Hurdle 15.7f Good To Soft 4/7; 10 Oct Chepstow Hurdle 19.5f Good To Soft 9/9
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Love You Back (hrs_45256001) | 4yo G | 156lb | OR 108 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 7/32) | headgear - | last run 30 days | form 22FP- | MARKET 2.5% | 09:00 median 29.00 | Matchbook 46.00
    DATA: model 7.1% | style Held up (led 5% of runs) | runs in data 5 | last 3: 25 Apr Sandown Hurdle 16f Good PU/15; 28 Sep Brighton Flat 11.9f Good To Firm 2/7; 4 Nov Nottingham Flat 10f Soft 9/9
    DATA for: Trainer 22% wins (7/32), last 14 days; Carries 5 lb less than average
    DATA against: Official rating 108, 5 lb below field average; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs
