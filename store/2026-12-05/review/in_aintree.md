# Card review packet: Aintree, 2026-12-05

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
{"meeting": "aintree", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:50 Aintree | race_id rac_32306633580 | Congratulations Joe, William Hill's BSMOTY Winner Novices' Hurdle Race (Novices' Championship Hurdle Series Qualifier) (GBB Race)
Hurdle | Class 3 | 2m0f209y | going  | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Irish Goodbye (hrs_56559461) | 4yo G | 154lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 3/25) | headgear - | last run 259 days | form 13- | MARKET 48.0% | 09:00 median 1.91 | Matchbook 2.00
    DATA: model 14.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 3 Feb Carlisle NH Flat 17f Good To Soft 1/7; 21 Mar Newbury NH Flat 16.3f Good To Soft 3/20
    DATA for: Last-run finishing speed +5.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 259-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Black Eddy (hrs_57653540) | 5yo G | 160lb | OR 119 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 1/11) | headgear - | last run 28 days | form 105-12 | MARKET 27.6% | 09:00 median 3.25 | Matchbook 3.55
    DATA: model 30.4% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 5 Apr Market Rasen NH Flat 16.6f Good 5/6; 25 Sep Worcester Hurdle 20f Good 1/9; 7 Nov Aintree Hurdle 20f Good To Soft 2/2 fig 115
    DATA for: Best recent form figure 115, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
- Oykel Bridge (hrs_59491845) | 5yo G | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 2/21) | headgear - | last run 26 days | form 338-2 | MARKET 12.2% | 09:00 median 7.00 | Matchbook 8.40
    DATA: model 22.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 5 Mar Haydock NH Flat 15.7f Good To Soft 3/10; 16 Apr Hereford NH Flat 16.2f Good 8/11; 9 Nov Stratford Hurdle 16.5f Good To Soft 2/12 fig 112
    DATA for: Best recent form figure 112, 4 lb above field average; Good recent finishing positions
- Spot The Ball (hrs_17396517936) | 4yo G | 154lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/29) | headgear - | last run 259 days | form 7- | MARKET 6.7% | 09:00 median 12.00 | Matchbook 16.00
    DATA: model 12.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 259-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Without Cause (hrs_17394837663) | 4yo G | 154lb | OR - | draw 0 | jockey Callum Pritchard | trainer Ben Pauling (14d 5/35) | headgear - | last run 29 days | form 2-5 | MARKET 4.3% | 09:00 median 21.00 | Matchbook 24.00
    DATA: model 13.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 6 Nov Fontwell Hurdle 17.5f Good 5/10
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Britway Belle (hrs_51341570) | 5yo M | 147lb | OR - | draw 0 | jockey David Noonan | trainer Henry Oliver (14d 0/7) | headgear - | wind surgery | last run 21 days | form 733-55 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 140.00
    DATA: model 6.6% | style Held up (led 3% of runs) | runs in data 5 | last 3: 22 Apr Ludlow NH Flat 15.8f Good 3/14; 24 May Uttoxeter Hurdle 19.9f Good 5/7; 14 Nov Uttoxeter Hurdle 20f Good 5/7 fig 96
    DATA against: Best recent form figure 96, 12 lb below field average; Pace: steady gallop likely, hard to come from off the pace

## 12:25 Aintree | race_id rac_32306635517 | Play Lucky Stable With William Hill Novices' Handicap Hurdle Race (GBB Race)
Hurdle | Class 4 | 3m0f149y | going  | Turf | 9 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Locker Boum is the only habitual front-runner and may be allowed an easy lead.
- Mooserwirt (hrs_49973938) | 6yo G | 152lb | OR 94 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 4/31) | headgear t | last run 21 days | form 0743-1 | MARKET 23.4% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    comment: A 21-day break keeps him fresh, yet the weight makes him hard to fancy.
    DATA: model 17.8% | style Held up (led 5% of runs) | runs in data 3 | last 3: 21 Feb Newcastle Hurdle 20.3f Good To Soft 4/15; 21 Mar Bangor-on-Dee Hurdle 23.1f Good 3/10; 14 Nov Uttoxeter Hurdle 20f Good 1/8 fig 94
    DATA for: Good recent finishing positions; Carries 10 lb less than average
    DATA against: Best recent form figure 94, 7 lb below field average; Official rating 94, 10 lb below field average
- Simonsberg (hrs_17393502623) | 5yo G | 166lb | OR 108 | draw 0 | jockey Sean Bowen | trainer Christian Williams (14d 0/18) | headgear - | last run 39 days | form /32-32 | MARKET 21.6% | 09:00 median 4.00 | Matchbook 4.50
    comment: Simonsberg has been a model of consistency, finishing second last time out, third two starts back, second three starts back and third four starts back, and he has run over today's trip before.
    DATA: model 7.6% | style Unknown | runs in data 2 | last 3: 9 Oct Chepstow Hurdle 23.6f Good To Soft 3/7; 27 Oct Bangor-on-Dee Hurdle 16.5f Good 2/11 fig 111
    DATA for: Best recent form figure 111, 10 lb above field average; Last-run finishing speed +3.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 18 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Pigeon Forge (hrs_52236667) | 5yo M | 165lb | OR 107 | draw 0 | jockey Liam Harrison | trainer Emma Lavelle (14d 4/17) | headgear - | last run 28 days | form 552-12 | MARKET 16.9% | 09:00 median 5.00 | Matchbook 5.80
    comment: Still, she was second last time out and a winner two starts back, and she's fresh enough after 28 days off.
    DATA: model 11.4% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 5 Apr Plumpton Hurdle 20.5f Good 2/5; 24 May Uttoxeter Hurdle 19.9f Good 1/7; 7 Nov Uttoxeter Hurdle 23.5f Good 2/9 fig 106
    DATA for: Best recent form figure 106, 5 lb above field average; Trainer 24% wins (4/17), last 14 days; Good recent finishing positions
- Locker Boum (hrs_51558213) | 5yo G | 170lb | OR 112 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 3/25) | headgear - | last run 26 days | form /14-13 | MARKET 13.1% | 09:00 median 6.00 | Matchbook 8.00
    comment: Locker Boum arrives in cracking nick, third last time out, and a winner two starts back, with two wins in his last four, and he has run over today's trip before.
    DATA: model 18.2% | style Leader (led 54% of runs) | runs in data 3 | last 3: 5 Mar Haydock NH Flat 15.7f Good To Soft 4/10; 9 Oct Chepstow Hurdle 23.6f Good To Soft 1/7; 9 Nov Stratford Hurdle 22f Good To Soft 3/6 fig 105
    DATA for: Best recent form figure 105, 4 lb above field average; Official rating 112, 8 lb above field average; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 8 lb more than average
- Blofeld (hrs_46265359) | 7yo G | 164lb | OR 106 | draw 0 | jockey Richie McLernon | trainer Rebecca Menzies (14d 2/20) | headgear - | last run 18 days | form 1/35-3 | MARKET 11.9% | 09:00 median 7.00 | Matchbook 8.40
    comment: Blofeld arrives in solid recent form, third last time out and a winner four starts back, and he's fresh enough after 18 days off, so he looks a strong threat.
    DATA: model 11.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 2 Jan Ayr Hurdle 20.5f Soft 5/11; 17 Nov Carlisle Hurdle 20f Good To Soft 3/14 fig 106
    DATA for: Best recent form figure 106, 5 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Daaris (hrs_30314704) | 7yo G | 150lb | OR 92 | draw 0 | jockey David Noonan | trainer Kevin & Lauren Frost (14d 0/14) | headgear b | last run 14 days | form /83624 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 26.00
    comment: Daaris is winless in his last five, though a fourth last time out and a second two starts back show he's competing, and he has run over today's trip.
    DATA: model 7.5% | style Held up (led 3% of runs) | runs in data 9 | last 3: 1 Oct Southwell Hurdle 24.3f Good 6/8; 17 Oct Market Rasen Hurdle 23f Good 2/8 fig 90; 21 Nov Huntingdon Hurdle 25f Good 4/11 fig 91
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 91, 10 lb below field average; Official rating 92, 12 lb below field average; Trainer 0 wins from 14 runs, last 14 days
- Doctor Midas (hrs_40805576) | 6yo G | 161lb | OR 103 | draw 0 | jockey Charlie Bell(10) | trainer Henrietta C Knight (14d 0/8) | headgear t | last run 10 days | form 283-UP | MARKET 3.8% | 09:00 median 23.00 | Matchbook 26.00
    comment: Doctor Midas has had a rough couple of outings, pulled up last time out and unseated the run before, but a third three starts back and a second five runs ago show he can still pick up a cheque.
    DATA: model 4.9% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 25 Feb Wincanton Chase 25.1f Good To Soft 3/5; 14 Nov Windsor Chase 22f Good UR/6; 25 Nov Hereford Chase 25f Good PU/5
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs; First run over hurdles in our data
- Lawtan (hrs_62549277) | 5yo G | 167lb | OR 109 | draw 0 | jockey James Best | trainer Richard Hobson (14d 1/4) | headgear t | last run 266 days | form 6F15- | MARKET 3.5% | 09:00 median 23.00 | Matchbook 30.00
    comment: The main risk is a 266-day absence, so fitness is the question carrying 167 lb.
    DATA: model 5.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Mar Uttoxeter Hurdle 19.9f Soft 5/9
    DATA for: Official rating 109, 5 lb above field average; Last-run finishing speed +2.5% vs that field (finished strongly)
    DATA against: Carries 5 lb more than average; Returns from a 266-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Corsican Caper (hrs_31698016) | 6yo G | 159lb | OR 101 | draw 0 | jockey Lee Edwards | trainer Kevin & Lauren Frost (14d 0/14) | headgear - | last run 21 days | form 34-318 | MARKET 1.8% | 09:00 median 51.00 | Matchbook 60.00
    comment: Corsican Caper won two starts back and was third on two other recent outings, but he was eighth last time out, and he carries 159 lb off an official mark of 101.
    DATA: model 16.3% | style Held up (led 3% of runs) | runs in data 11 | last 3: 1 Oct Nottingham Flat 17.9f Good 1/10; 27 Oct Catterick Flat 16f Soft 9/12; 14 Nov Windsor Hurdle 24f Good 8/12 fig 92
    DATA against: Best recent form figure 92, 9 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Trainer 0 wins from 14 runs, last 14 days

## 12:55 Aintree | race_id rac_32304619100 | William Hill Half A Mill Becher Handicap Steeple Chase (Premier Handicap) (GBB Race)
Chase | Class 1 | 3m1f188y | going  | Turf | 11 runners | rating band - | age 6yo+
DATA pace: Lone leader - Bill Baxter is the only habitual front-runner and may be allowed an easy lead.
- Montregard (hrs_34100794) | 7yo G | 146lb | OR 142 | draw 0 | jockey Richie McLernon | trainer Tom Lacey (14d 2/11) | headgear v | last run 29 days | form P213-1 | MARKET 22.6% | 09:00 median 3.75 | Matchbook 4.30 | CHECK (skip line 3.56)
    DATA: model 21.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 14 Feb Ascot Chase 23.8f Good To Soft 1/11; 2 May Punchestown Chase 24.5f Yielding 3/21; 6 Nov Aintree Chase 25f Good To Soft 1/12 fig 137
    DATA for: Best recent form figure 137, 10 lb above field average; Last-run finishing speed +3.6% vs that field (finished strongly); Good recent finishing positions
- Off The Jury (hrs_35054747) | 7yo G | 142lb | OR 135 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 1/11) | headgear - | last run 29 days | form P2-111 | MARKET 22.1% | 09:00 median 4.00 | Matchbook 4.30
    comment: Carrying 142 lb off an official 135 after 29 days off looks a stiff ask.
    DATA: model 15.5% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 27 May Cartmel Chase 21.2f Good 1/3; 17 Jun Worcester Chase 20f Good 1/3; 6 Nov Aintree Chase 25f Good To Soft 1/5 fig 128
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly); Good recent finishing positions; Carries 7 lb less than average
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Official rating 135, 9 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Imperial Saint (hrs_34253310) | 8yo G | 145lb | OR 141 | draw 0 | jockey Callum Pritchard | trainer Philip Hobbs & Johnson White (14d 3/19) | headgear t (1st time) | last run 28 days | form 6180-5 | MARKET 15.3% | 09:00 median 5.50 | Matchbook 6.40
    comment: Imperial Saint was a fifth last time out and has run over today's trip, but he's won just once in his last five, a victory four starts back, with an eighth and an unplaced effort since.
    DATA: model 7.4% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 10 Mar Cheltenham Chase 25f Good To Soft 8/22; 11 Apr Aintree Chase 34.3f Good To Soft 13/34; 7 Nov Aintree Chase 20f Good To Soft 5/11 fig 130
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 4 runs
- Beauport (hrs_21378644) | 10yo G | 157lb | OR 153 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 3/25) | headgear t | last run 238 days | form /4P4U- | MARKET 7.2% | 09:00 median 11.00 | Matchbook 14.50
    comment: The main risk is a 238-day absence after unseating last time, with 157 lb to carry.
    DATA: model 5.3% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 14 Feb Haydock Hurdle 24.3f Good To Soft 4/5; 11 Apr Aintree Chase 34.3f Good To Soft UR/34
    DATA for: Official rating 153, 9 lb above field average
    DATA against: Carries 8 lb more than average; Returns from a 238-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs
- Spillane's Tower (hrs_29538677) | 8yo G | 168lb | OR 164 | draw 0 | jockey Jonjo O'Neill Jr. | trainer James Joseph Mangan (14d 0/0) | headgear - | last run 240 days | form /931P- | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.00
    DATA: model 12.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 24 Jan Cheltenham Chase 25.3f Soft 1/4; 9 Apr Aintree Chase 25f Good To Soft PU/5
    DATA for: Official rating 164, 20 lb above field average
    DATA against: Carries 19 lb more than average; Returns from a 240-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs; Pulled up in 1 of its last 2 jumps runs
- Cruz Control (hrs_27250986) | 9yo G | 142lb | OR 133 | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 2/11) | headgear tp | wind surgery | last run 52 days | form 6P5-5P | MARKET 6.3% | 09:00 median 13.00 | Matchbook 16.00
    DATA: model 6.5% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 11 Apr Aintree Chase 25f Good To Soft 5/13; 23 May Bangor-on-Dee Chase 24.1f Good 5/7; 14 Oct Ffos Las Chase 24f Soft PU/6
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 133, 11 lb below field average; Pulled up in 1 of its last 3 jumps runs
- Stellar Story (hrs_29012662) | 9yo G | 160lb | OR 156 | draw 0 | jockey Danny Gilligan | trainer Gordon Elliott (14d 10/68) | headgear tb | last run 238 days | form /383F- | MARKET 6.2% | 09:00 median 13.00 | Matchbook 16.50
    comment: The risk is a 238-day absence, plus a fall last time out and 160 lb on his back.
    DATA: model 8.2% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 21 Feb Fairyhouse Chase 26f Heavy 3/9; 11 Apr Aintree Chase 34.3f Good To Soft F/34
    DATA for: Official rating 156, 12 lb above field average
    DATA against: Carries 11 lb more than average; Returns from a 238-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs
- Bill Baxter (hrs_21395472) | 10yo G | 142lb | OR 132 | draw 0 | jockey Tom Cannon | trainer Warren Greatrex (14d 3/25) | headgear - | last run 30 days | form 52P5-0 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 21.00
    comment: Bill Baxter has been unplaced last time out and pulled up three starts back, though a second four starts back shows some ability, and he has run over today's trip.
    DATA: model 5.5% | style Prominent (led 43% of runs) | runs in data 5 | last 3: 10 Apr Aintree Chase 21.1f Good To Soft PU/27; 2 May Punchestown Chase 24.5f Yielding 5/21; 5 Nov Newbury Hurdle 24.5f Good To Soft 11/16 fig 115
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 115, 12 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Official rating 132, 12 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Nassalam (hrs_22747557) | 9yo G | 144lb | OR 140 | draw 0 | jockey Miss Gina Andrews | trainer Tom Ellis (14d 0/17) | headgear - | last run 236 days | form /PPP1- | MARKET 4.2% | 09:00 median 19.00 | Matchbook 25.00
    DATA: model 9.2% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 31 Jan Sandown Chase 24.2f Soft PU/6; 13 Apr Hexham Chase 24.2f Good 1/7
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 17 runs, last 14 days; Returns from a 236-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Ain't That A Shame (hrs_17274068) | 12yo G | 145lb | OR 141 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/17) | headgear - | last run 217 days | form 16/F3- | MARKET 2.8% | 09:00 median 26.00 | Matchbook 42.00
    comment: The main risk is a 217-day absence, so fitness is the question.
    DATA: model 4.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 28 Feb Kelso Chase 23.4f Good To Soft F/4; 2 May Punchestown Chase 31.3f Yielding 3/19
    DATA against: Trainer 0 wins from 17 runs, last 14 days; Returns from a 217-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs; Aged 12, older than most of this field
- In Love (hrs_29379595) | 8yo G | 147lb | OR 143 | draw 0 | jockey Craig Nichol | trainer Jedd O'Keeffe (14d 0/1) | headgear b | last run 49 days | form 46-59U | MARKET 1.5% | 09:00 median 51.00 | Matchbook 75.00
    comment: In Love is hard to fancy, having unseated last time out and finished no better than a fourth in his last five starts, with a ninth two starts back among them. He is yet to win in that spell, and 147 lb off 143 looks a stiff ask, though 49 days off gives him a fresh edge.
    DATA: model 4.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Apr Aintree Chase 25f Good To Soft 6/13
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 1:30 Aintree | race_id rac_32306637454 | William Hill Best Odds Guaranteed Novices' Limited Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m3f200y | going  | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Lone leader - Red Dirt Road is the only habitual front-runner and may be allowed an easy lead.
- Wandering Ego (hrs_40352459) | 6yo G | 158lb | OR 129 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/54) | headgear - | last run 24 days | form 219-41 | MARKET 25.9% | 09:00 median 3.50 | Matchbook 3.75 | CHECK (skip line 3.32)
    comment: Wandering Ego won last time out and has two wins in his last five starts, but a ninth three starts back shows the inconsistency, and he carries 158 lb off an official 129.
    DATA: model 15.6% | style Held up (led 5% of runs) | runs in data 5 | last 3: 10 Apr Aintree Hurdle 16.5f Good To Soft 10/21; 14 Oct Ffos Las Chase 16f Soft 4/5 fig 115; 11 Nov Bangor-on-Dee Chase 20.5f Good 1/5 fig 123
    DATA for: Trainer 22% wins (12/54), last 14 days; Last-run finishing speed +5.5% vs that field (finished strongly); Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Pourquoi Pas Papa (hrs_58535015) | 4yo G | 152lb | OR 131 | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 6/29) | headgear p (1st time) | last run 20 days | form 243-22 | MARKET 25.8% | 09:00 median 3.50 | Matchbook 3.80
    comment: Pourquoi Pas Papa is consistently in the frame, with a second last time out, another second two starts back and a third three starts back, and he returns fresh after 20 days, having run over today's trip. The one concern is that he's yet to win in his last five starts, and he carries 152 lb.
    DATA: model 18.3% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 10 Apr Aintree Hurdle 16.5f Good To Soft 4/21; 14 Oct Ffos Las Chase 16f Soft 2/5 fig 127; 15 Nov Cheltenham Chase 20f Good 2/8 fig 128
    DATA for: Trainer 21% wins (6/29), last 14 days; Good recent finishing positions; Carries 7 lb less than average; First-time headgear
- Captain Hugo (hrs_46450236) | 6yo G | 162lb | OR 133 | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 3/19) | headgear - | last run 20 days | form F12-66 | MARKET 16.4% | 09:00 median 5.50 | Matchbook 6.00
    comment: The main risk is two sixth-place finishes in his latest outings.
    DATA: model 21.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 18 Apr Ayr Hurdle 16f Heavy 2/8; 9 Oct Chepstow Hurdle 16.1f Good To Soft 6/17; 15 Nov Cheltenham Hurdle 16.5f Good 6/17 fig 118
    DATA against: Best recent form figure 118, 8 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Fell or unseated in 1 of its last 5 jumps runs; First run over fences in our data
- Onewaywest (hrs_35335734) | 7yo G | 164lb | OR 135 | draw 0 | jockey Elliott England(7) | trainer Ben Pauling (14d 5/35) | headgear - | last run 34 days | form F20P-1 | MARKET 12.8% | 09:00 median 7.00 | Matchbook 7.80
    comment: Onewaywest arrives a last-time-out winner after 34 days off, and he has run over today's trip before, while a second four starts back shows his better side.
    DATA: model 16.0% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 12 Mar Cheltenham Hurdle 24f Good 14/24; 30 Apr Punchestown Hurdle 23.5f Yielding PU/24; 1 Nov Worcester Chase 20f Good To Soft 1/13 fig 136
    DATA for: Best recent form figure 136, 10 lb above field average; Last-run finishing speed +5.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Royal Rambler (hrs_47588079) | 6yo G | 158lb | OR 129 | draw 0 | jockey Stan Sheppard | trainer Emma Lavelle (14d 4/17) | headgear - | wind surgery | last run 321 days | form /5620- | MARKET 10.1% | 09:00 median 9.00 | Matchbook 9.80
    comment: Royal Rambler is hard to fancy after 321 days off and an unplaced effort last time, though a second two starts back shows he can get involved.
    DATA: model 15.9% | style Unknown | runs in data 1 | last 3: 18 Jan Windsor Hurdle 24f Soft 11/15
    DATA for: Trainer 24% wins (4/17), last 14 days
    DATA against: Last-run finishing speed -5.1% vs that field (faded); Returns from a 321-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Red Dirt Road (hrs_27997361) | 9yo G | 158lb | OR 129 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/29) | headgear - | last run 234 days | form /P407- | MARKET 9.0% | 09:00 median 10.00 | Matchbook 11.00
    comment: The main risk is a 234-day absence, plus 158 lb and a seventh last time out.
    DATA: model 13.2% | style Leader (led 43% of runs) | runs in data 4 | last 3: 14 Feb Haydock Hurdle 24.3f Good To Soft 4/13; 12 Mar Cheltenham Hurdle 24f Good 19/24; 15 Apr Haydock Hurdle 24.3f Good 7/10
    DATA for: Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -5.1% vs that field (faded); Returns from a 234-day break; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs; First run over fences in our data; Aged 9, older than most of this field

## 2:05 Aintree | race_id rac_32306639391 | William Hill Wirral Juvenile Hurdle Race (Listed Race) (GBB Race)
Hurdle | Class 1 | 2m0f209y | going  | Turf | 5 runners | rating band - | age 3yo
DATA pace: Lone leader - Silver State is the only habitual front-runner and may be allowed an easy lead.
- Silver State (hrs_53081413) | 3yo G | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 2/21) | headgear - | last run 20 days | form 1 | MARKET 36.7% | 09:00 median 2.50 | Matchbook 2.68
    DATA: model 9.1% | style Leader (led 38% of runs) | runs in data 12 | last 3: 12 Jun Chester Flat 10.3f Soft 2/9; 31 Jul Goodwood Flat 11.2f Good To Firm 12/13; 15 Nov Fontwell Hurdle 17.5f Soft 1/10 fig 104
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Magnetude (hrs_57103410) | 3yo G | 154lb | OR 122 | draw 0 | jockey Sam Twiston-Davies | trainer James Owen (14d 5/45) | headgear t (1st time) | last run 21 days | form 14 | MARKET 27.1% | 09:00 median 3.25 | Matchbook 3.75
    comment: The main risk is the 154 lb burden against an official mark of 122.
    DATA: model 32.4% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 24 Sep Newmarket Flat 16f Good 10/10; 14 Oct Wetherby Hurdle 16f Good To Firm 1/7 fig 94; 14 Nov Cheltenham Hurdle 16.5f Good 4/8 fig 105
    DATA for: Official rating 122, 7 lb above field average; First-time headgear
- Nils Holgerson (hrs_17396442840) | 3yo G | 154lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/54) | headgear - | last run - days | form - | MARKET 23.5% | 09:00 median 4.00 | Matchbook 4.10
    comment: Unraced and making his debut, Nils Holgerson is an unknown quantity with nothing on the board to judge him by, so he's open to improvement. He carries 154 lb, and he's one to learn from before judging.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (12/54), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Royal Sapphire (hrs_60527838) | 3yo G | 154lb | OR 112 | draw 0 | jockey I. J. Power | trainer Jennie Candlish (14d 8/24) | headgear - | last run 52 days | form 113 | MARKET 6.4% | 09:00 median 15.00 | Matchbook 15.00
    comment: Royal Sapphire arrives in cracking form, a third last time out after back-to-back wins, and he has run over today's trip, with a yard firing at 33% adding weight to the case. The one concern is a 52-day layoff, while 154 lb is a stiff burden.
    DATA: model 28.2% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 22 Sep Fontwell Hurdle 17.7f Good 1/6; 3 Oct Fontwell Hurdle 17.7f Good 1/8; 14 Oct Wetherby Hurdle 16f Good To Firm 3/7 fig 100
    DATA for: Trainer 33% wins (8/24), last 14 days; Has won at this trip or further; Good recent finishing positions
- Poetry of Time (hrs_50434748) | 3yo G | 154lb | OR 112 | draw 0 | jockey James Best | trainer Syd Hosie (14d 2/7) | headgear - | last run 15 days | form 31 | MARKET 6.3% | 09:00 median 15.00 | Matchbook 16.00
    comment: Poetry of Time arrives a last-time-out winner, a third two starts back, and he's fresh from a run just 15 days ago, with experience over today's trip.
    DATA: model 21.1% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 6 Jun Chepstow Flat 7.1f Soft 1/7; 26 Oct Hereford Hurdle 16f Good To Firm 3/9 fig 91; 20 Nov Catterick Hurdle 15.5f Good 1/10 fig 106
    DATA for: Trainer 29% wins (2/7), last 14 days; Last-run finishing speed +5.3% vs that field (finished strongly); Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 2 runs

## 2:40 Aintree | race_id rac_32304621037 | William Hill Grand Sefton Handicap Steeple Chase (GBB Race)
Chase | Class 2 | 2m5f19y | going  | Turf | 13 runners | rating band - | age 6yo+
DATA pace: Lone leader - Classic Maestro is the only habitual front-runner and may be allowed an easy lead.
- Queensbury Boy (hrs_34166783) | 7yo G | 149lb | OR 131 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 1/11) | headgear tp | last run 35 days | form -12814 | MARKET 18.1% | 09:00 median 4.33 | Matchbook 5.50 | CHECK (skip line 4.11)
    comment: Queensbury Boy arrives with two wins in his last five, including a victory two starts back, and was a fourth last time out, while he has run over today's trip.
    DATA: model 7.6% | style Held up (led 4% of runs) | runs in data 7 | last 3: 28 Jun Uttoxeter Chase 24f Good 8/13; 18 Jul Market Rasen Chase 21.4f Good 1/13; 31 Oct Ascot Chase 24f Good 4/10 fig 134
    DATA for: Best recent form figure 134, 6 lb above field average; Last-run finishing speed +4.1% vs that field (finished strongly); Has won at this trip or further
- Noble Park (hrs_38203263) | 7yo G | 148lb | OR 130 | draw 0 | jockey Sam Twiston-Davies | trainer Nicky Henderson (14d 3/21) | headgear - | last run 218 days | form 1631P- | MARKET 13.4% | 09:00 median 6.50 | Matchbook 6.80
    comment: On the plus side, he won two starts back and five starts back, and has run over today's trip.
    DATA: model 8.8% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 24 Jan Doncaster Chase 24f Soft 3/6; 28 Feb Newbury Chase 19.9f Good To Soft 1/8; 1 May Punchestown Chase 20.2f Yielding PU/22
    DATA against: Returns from a 218-day break; Pulled up in 1 of its last 3 jumps runs
- Mahons Glory (hrs_21526708) | 10yo G | 160lb | OR 142 | draw 0 | jockey Lee Edwards | trainer Dylan Cunha (14d 4/21) | headgear - | last run 22 days | form 64-142 | MARKET 10.3% | 09:00 median 7.50 | Matchbook 9.60
    comment: Mahons Glory arrives in decent heart after a second last time out, and a winner three starts back, with 22 days since that run and experience of today's trip.
    DATA: model 6.6% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 19 Jun Market Rasen Chase 21.4f Good 1/6; 18 Jul Market Rasen Chase 21.4f Good 4/13; 13 Nov Cheltenham Chase 20f Good 2/8 fig 141
    DATA for: Best recent form figure 141, 13 lb above field average; Official rating 142, 10 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 10 lb more than average
- Boombawn (hrs_24855271) | 9yo G | 158lb | OR 140 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 28/92) | headgear - | last run 28 days | form 098-6P | MARKET 9.2% | 09:00 median 9.00 | Matchbook 10.50
    comment: The risk is a poor recent run: pulled up last time, and he's yet to score in his last five starts while carrying 158 lb.
    DATA: model 7.1% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 10 Apr Aintree Chase 21.1f Good To Soft 8/27; 10 Oct Chepstow Hurdle 19.5f Good To Soft 6/17; 7 Nov Aintree Chase 20f Good To Soft PU/11
    DATA for: Official rating 140, 8 lb above field average; Trainer 30% wins (28/92), last 14 days
    DATA against: Poor recent finishing positions; Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Soldante (hrs_29409443) | 8yo G | 142lb | OR 124 | draw 0 | jockey Danny Gilligan | trainer Ciaran Murphy (14d 0/9) | headgear - | last run 35 days | form 313512 | MARKET 8.7% | 09:00 median 9.50 | Matchbook 11.00
    comment: Soldante has solid recent form, a second last time out and a winner two starts back, but he's hard to fancy with a 35-day break behind him.
    DATA: model 9.9% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 2 Aug Galway Chase 22.5f Good 5/18; 4 Sep Kilbeggan Chase 20.4f Good To Yielding 1/13; 31 Oct Ayr Chase 16.5f Good To Soft 2/5 fig 124
    DATA for: Good recent finishing positions; Carries 8 lb less than average
    DATA against: Official rating 124, 8 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Classic Maestro (hrs_29523081) | 8yo G | 148lb | OR 130 | draw 0 | jockey Luke Scott(3) | trainer Jennie Candlish (14d 8/24) | headgear p | last run 20 days | form 2P31-3 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 12.50
    comment: Classic Maestro arrives in solid recent form, third last time out and a winner two starts back, and a 20-day break suits; he has run over today's trip before.
    DATA: model 7.1% | style Leader (led 43% of runs) | runs in data 6 | last 3: 7 Mar Ayr Chase 20.5f Soft 3/6; 23 Apr Perth Chase 20.1f Good 1/7; 15 Nov Cheltenham Chase 16f Good 3/9 fig 127
    DATA for: Trainer 33% wins (8/24), last 14 days; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Johnnywho (hrs_27040503) | 9yo G | 168lb | OR 150 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/29) | headgear tp | last run 238 days | form 53514- | MARKET 7.7% | 09:00 median 10.00 | Matchbook 13.00
    comment: The main risk is a 238-day absence, with 168 lb to carry too.
    DATA: model 12.4% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 17 Jan Haydock Chase 25.6f Good To Soft 5/6; 10 Mar Cheltenham Chase 25f Good To Soft 1/22; 11 Apr Aintree Chase 34.3f Good To Soft 4/34
    DATA for: Official rating 150, 18 lb above field average; Last-run finishing speed +7.9% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 18 lb more than average; Returns from a 238-day break
- Gaboriot (hrs_22625680) | 10yo G | 146lb | OR 128 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 4/31) | headgear tv | last run 240 days | form 2PF35- | MARKET 7.0% | 09:00 median 9.50 | Matchbook 16.50
    comment: Gaboriot showed some promise with a third two starts back and a fifth last time out, and he has run over today's trip, but he is winless in his last five and returns after 240 days off. Carrying 146 lb off a mark of 128, he looks a midfield sort.
    DATA: model 7.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Mar Catterick Chase 25.2f Good F/7; 19 Mar Ludlow Chase 20.1f Good 3/9; 9 Apr Aintree Chase 21.1f Good To Soft 5/24
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Returns from a 240-day break; Fell or unseated in 1 of its last 3 jumps runs
- Southoftheborder (hrs_30016217) | 8yo G | 148lb | OR 130 | draw 0 | jockey Tom Cannon | trainer Henrietta C Knight (14d 0/8) | headgear t | last run 28 days | form 12-126 | MARKET 5.6% | 09:00 median 15.00 | Matchbook 16.50
    comment: Southoftheborder was sixth last time out, and that is hard to ignore after a month off, but he did win three starts back and five starts back, and he has run over today's trip.
    DATA: model 8.7% | style Held up (led 3% of runs) | runs in data 7 | last 3: 15 May Aintree Chase 19.9f Good 1/9; 14 Oct Ffos Las Chase 19.5f Soft 2/8 fig 123; 7 Nov Aintree Chase 20f Good To Soft 6/11
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 123, 5 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days
- Bleu d'Enfer (hrs_29523060) | 8yo G | 142lb | OR 123 | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 4/37) | headgear tp | last run 14 days | form 462153 | MARKET 4.3% | 09:00 median 19.00 | Matchbook 22.00
    comment: He was third last time out only 14 days ago and has run over today's trip, but 142 lb is a stiff burden.
    DATA: model 7.2% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 16 Oct Uttoxeter Chase 16f Good 1/5 fig 128; 7 Nov Aintree Chase 16f Good To Soft 5/10 fig 118; 21 Nov Haydock Chase 16.5f Good 3/7 fig 121
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 8 lb less than average
    DATA against: Official rating 123, 9 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Hercule du Seuil (hrs_28190960) | 9yo G | 153lb | OR 135 | draw 0 | jockey Richie McLernon | trainer Neil Mulholland (14d 1/21) | headgear t | last run 28 days | form 450-5P | MARKET 3.2% | 09:00 median 23.00 | Matchbook 34.00
    comment: Yet to win in his last five, Hercule du Seuil was pulled up last time out, but he has run over today's trip and finished a fifth two starts back, a fifth four starts back and a fourth five starts back.
    DATA: model 5.8% | style Held up (led 8% of runs) | runs in data 6 | last 3: 9 Apr Aintree Chase 15.8f Good To Soft 12/15; 6 May Newton Abbot Chase 21f Good 5/7; 7 Nov Aintree Chase 20f Good To Soft PU/11
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Moon D'Orange (hrs_32568753) | 8yo G | 142lb | OR 123 | draw 0 | jockey David Noonan | trainer Christian Williams (14d 0/18) | headgear v | last run 7 days | form 7-0740 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 46.00
    comment: Moon D'Orange is winless in his last five, with a fourth two starts back his best finish, and he's turning out again just seven days after an unplaced effort.
    DATA: model 5.6% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 25 Sep Worcester Hurdle 23f Good 7/9; 24 Oct Cheltenham Chase 25f Good To Soft 4/9 fig 118; 28 Nov Newbury Chase 22.5f Good 12/17
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 118, 10 lb below field average; Official rating 123, 9 lb below field average; Trainer 0 wins from 18 runs, last 14 days; Last-run finishing speed -4.7% vs that field (faded)
- Fugitif (hrs_20900908) | 11yo G | 150lb | OR 132 | draw 0 | jockey James Best | trainer Richard Hobson (14d 1/4) | headgear tp | last run 234 days | form 542U5- | MARKET 1.9% | 09:00 median 41.00 | Matchbook 50.00
    comment: The main risk is a 234-day layoff, plus a fifth last time out and an unseated two runs back.
    DATA: model 5.5% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 7 Feb Warwick Chase 20f Heavy 2/7; 4 Apr Haydock Chase 19.9f Good UR/17; 15 Apr Haydock Chase 19.9f Good 5/11
    DATA against: Returns from a 234-day break; Race comments mention jumping mistakes in 3 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs; Aged 11, older than most of this field

## 3:15 Aintree | race_id rac_32306641328 | William Hill Extra Places Every Day Handicap Hurdle Race
Hurdle | Class 3 | 2m0f209y | going  | Turf | 9 runners | rating band 0-140 | age 3yo+
DATA pace: Even - Two likely leaders (Bucephalus, Ip Up). A fair, even gallop is most likely.
- Lirion (hrs_50401729) | 5yo G | 142lb | OR 106 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 12/54) | headgear - | last run 27 days | form 2/24-4 | MARKET 20.7% | 09:00 median 4.00 | Matchbook 4.80 | CHECK (skip line 3.80)
    comment: In his favour, he has run over today's trip and was second three starts back, though he carries 142 lb.
    DATA: model 10.8% | style Held up (led 8% of runs) | runs in data 3 | last 3: 23 Feb Ayr NH Flat 16f Soft 2/4; 17 Apr Ayr Hurdle 16f Soft 4/8; 8 Nov Ffos Las Hurdle 16f Soft 4/11 fig 102
    DATA for: Trainer 22% wins (12/54), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly); Carries 10 lb less than average
    DATA against: Best recent form figure 102, 16 lb below field average; Official rating 106, 12 lb below field average
- Way of Stars (hrs_44450217) | 4yo G | 153lb | OR 119 | draw 0 | jockey Jack Tudor | trainer David Pipe (14d 1/23) | headgear t | last run 22 days | form 210-23 | MARKET 18.8% | 09:00 median 4.50 | Matchbook 5.20
    comment: Way of Stars arrives in solid form, third last time out and second two starts back, with a win four starts back, and he has run over today's trip. Off 153 lb after 22 days, he's a clear threat, though the stable's cold run (1 from 23) is the main concern.
    DATA: model 9.2% | style Held up (led 4% of runs) | runs in data 5 | last 3: 25 Apr Sandown Hurdle 16f Good 12/15; 10 Oct Chepstow Hurdle 16.1f Good To Soft 2/12; 13 Nov Cheltenham Hurdle 16.5f Good 3/16 fig 118
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Misterdoc (hrs_58033402) | 4yo G | 158lb | OR 124 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 28/92) | headgear - | last run 21 days | form 411-25 | MARKET 13.6% | 09:00 median 6.00 | Matchbook 7.40
    comment: Twice a winner in his last five starts, including a second two starts back, Misterdoc has plenty going for him, and he has run over today's trip with a yard in 30% form. The risk is a fifth last time out, and he carries 158 lb.
    DATA: model 19.4% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 24 Apr Perth Hurdle 16.2f Good 1/8; 17 Oct Newton Abbot Hurdle 17f Good 2/7 fig 125; 14 Nov Windsor Hurdle 16f Good 5/10 fig 123
    DATA for: Best recent form figure 125, 7 lb above field average; Official rating 124, 6 lb above field average; Trainer 30% wins (28/92), last 14 days; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Secret Vino (hrs_43507604) | 6yo G | 152lb | OR 118 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/17) | headgear - | last run 29 days | form 311-51 | MARKET 13.5% | 09:00 median 6.50 | Matchbook 7.00
    DATA: model 11.4% | style Held up (led 4% of runs) | runs in data 5 | last 3: 13 Mar Fakenham Hurdle 20f Good To Soft 1/4; 4 May Fakenham Hurdle 20f Good 5/12; 6 Nov Aintree Hurdle 17f Good To Soft 1/10 fig 118
    DATA for: Last-run finishing speed +3.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 17 runs, last 14 days
- Star of Guiting (hrs_46265492) | 5yo G | 150lb | OR 116 | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 1/11) | headgear - | last run 29 days | form 58-765 | MARKET 9.7% | 09:00 median 9.00 | Matchbook 9.80
    comment: Star of Guiting is winless in his last five, finishing fifth last time out and never closer than that, though he has run over today's trip and returns fresh after 29 days.
    DATA: model 8.6% | style Held up (led 3% of runs) | runs in data 8 | last 3: 9 May Haydock Hurdle 15.7f Good To Soft 7/16; 15 Oct Perth Hurdle 16f Soft 6/9 fig 108; 6 Nov Aintree Hurdle 17f Good To Soft 5/7 fig 113
    DATA against: Best recent form figure 113, 5 lb below field average
- Fouroneohfever (hrs_37836708) | 5yo G | 151lb | OR 117 | draw 0 | jockey Callum Pritchard | trainer Ben Pauling (14d 5/35) | headgear - | last run 45 days | form 2414-4 | MARKET 8.5% | 09:00 median 10.00 | Matchbook 12.00
    comment: Fouroneohfever has been consistent, with a fourth last time out, another fourth two starts back and a winner three starts back, and he has run over today's trip.
    DATA: model 11.9% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 19 Mar Ludlow Hurdle 15.8f Good 1/5; 23 Apr Perth Hurdle 16.2f Good 4/12; 21 Oct Fontwell Hurdle 19f Soft 4/7 fig 109
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Best recent form figure 109, 9 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights)
- Bucephalus (hrs_20067334) | 9yo G | 168lb | OR 134 | draw 0 | jockey Harriet Tucker(7) | trainer Neil Mulholland (14d 1/21) | headgear tp | last run 29 days | form P13-03 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.00
    comment: Bucephalus arrives on a solid recent profile, third last time out, and a winner four starts back, having also finished third three starts back, and he has run over today's trip.
    DATA: model 9.2% | style Leader (led 63% of runs) | runs in data 5 | last 3: 4 Apr Haydock Hurdle 15.7f Good 3/11; 9 May Haydock Hurdle 15.7f Good To Soft 14/16; 6 Nov Aintree Hurdle 17f Good To Soft 3/7 fig 135
    DATA for: Best recent form figure 135, 17 lb above field average; Official rating 134, 16 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 16 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Stream of Stars (hrs_13524994) | 11yo G | 156lb | OR 122 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 3/25) | headgear - | last run 19 days | form 26-358 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 17.00
    comment: The main risk is a modest eighth last time out under 156 lb.
    DATA: model 11.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 11 Oct Chepstow Hurdle 16.1f Good To Soft 3/8; 2 Nov Plumpton Hurdle 20.5f Good 5/12 fig 127; 16 Nov Plumpton Hurdle 20.5f Good To Soft 8/10
    DATA for: Best recent form figure 127, 9 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped)
    DATA against: Last-run finishing speed -7.5% vs that field (faded); Aged 11, older than most of this field
- Ip Up (hrs_30138017) | 8yo M | 142lb | OR 108 | draw 0 | jockey Danny Gilligan | trainer Jedd O'Keeffe (14d 0/1) | headgear h | last run 143 days | form 25-415 | MARKET 2.5% | 09:00 median 34.00 | Matchbook 44.00
    comment: Ip Up was fifth last time out and has been off for 143 days, which makes her hard to fancy, though she was a winner two starts back and has run over today's trip.
    DATA: model 8.2% | style Prominent (led 43% of runs) | runs in data 5 | last 3: 24 May Kelso Hurdle 16.2f Good 4/8; 12 Jun Market Rasen Hurdle 16.6f Good 1/4; 15 Jul Uttoxeter Hurdle 15.8f Good 5/6
    DATA for: Has won at this trip or further; Carries 10 lb less than average
    DATA against: Official rating 108, 10 lb below field average; Last-run finishing speed -4.2% vs that field (faded); Returns from a 143-day break
