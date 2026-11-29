# Card review packet: Ffos Las, 2026-11-29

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
{"meeting": "ffos_las", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:20 Ffos Las | race_id rac_32306356589 | 3As Leisure 'National Hunt' Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f | going Good To Soft | Turf | 14 runners | rating band - | age 4yo+
DATA pace: Unclear - Running styles known for only 6 of 14 runners.
- Moises Has A Boat (hrs_63000287) | 4yo G | 162lb | OR - | draw 0 | jockey Paul O'Brien | trainer Nicky Henderson (14d 3/25) | headgear - | last run 251 days | form 1- | MARKET 33.6% | 09:00 median 2.38 | Matchbook -
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 251-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Largy Belter (hrs_39996551) | 6yo G | 156lb | OR - | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 28/112) | headgear ht | last run 267 days | form 53211- | MARKET 19.3% | 09:00 median 3.75 | Matchbook -
    DATA: model 13.0% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 8 Jan Ffos Las Chase 19.4f Heavy 2/4; 12 Feb Leicester Chase 15.9f Heavy 1/4; 7 Mar Hereford Chase 16f Good 1/4
    DATA for: Trainer 25% wins (28/112), last 14 days; Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 267-day break; First run over hurdles in our data
- Matiwo (hrs_57622187) | 4yo G | 155lb | OR 115 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 3/7) | headgear - | last run 37 days | form 148-20 | MARKET 16.7% | 09:00 median 4.50 | Matchbook -
    DATA: model 13.3% | style Leader (led 57% of runs) | runs in data 4 | last 3: 21 Feb Kempton Hurdle 16f Good To Soft 4/12; 28 Sep Newton Abbot Hurdle 16.8f Good 2/6; 23 Oct Cheltenham Hurdle 16.5f Good To Soft 10/10 fig 107
    DATA for: Trainer 43% wins (3/7), last 14 days
- Magellan d'Irlande (hrs_17394790728) | 4yo G | 155lb | OR - | draw 0 | jockey Sean Bowen | trainer Warren Greatrex (14d 4/21) | headgear - | last run 27 days | form 2-3 | MARKET 8.2% | 09:00 median 9.00 | Matchbook -
    DATA: model 11.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Nov Southwell NH Flat 16f Good 3/12 fig 110
    DATA for: Best recent form figure 110, 4 lb above field average; Last-run finishing speed +7.3% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Old Clayesmorian (hrs_58715272) | 5yo G | 156lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 8/42) | headgear - | last run 26 days | form 140-U | MARKET 5.1% | 09:00 median 15.00 | Matchbook -
    DATA: model 7.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 18 Jan Windsor NH Flat 16f Soft 4/6; 5 Mar Haydock NH Flat 15.7f Good To Soft 10/10; 3 Nov Warwick Hurdle 19f Good UR/6
    DATA against: Fell or unseated in 1 of its last 1 jumps runs
- Sittin Ona Fortune (hrs_17394501817) | 5yo G | 156lb | OR - | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 3/16) | headgear - | last run 33 days | form 3/U1-5 | MARKET 3.8% | 09:00 median 21.00 | Matchbook -
    DATA: model 8.2% | style Unknown | runs in data 1 | last 3: 27 Oct Bangor-on-Dee Hurdle 16.5f Good 5/11 fig 101
    DATA against: Best recent form figure 101, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Claim The Throne (hrs_39826857) | 6yo G | 156lb | OR - | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 10/31) | headgear - | last run 392 days | form 561/P- | MARKET 3.4% | 09:00 median 25.00 | Matchbook -
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 32% wins (10/31), last 14 days
    DATA against: Returns from a 392-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Shout For A Jury (hrs_17396045457) | 4yo G | 155lb | OR - | draw 0 | jockey Richie McLernon | trainer Jonjo & A.J. O'Neill (14d 4/36) | headgear - | last run - days | form - | MARKET 2.4% | 09:00 median 34.00 | Matchbook -
    DATA: model 5.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- The Fate of Ovilia (hrs_17395973490) | 5yo G | 156lb | OR - | draw 0 | jockey James Murray(10) | trainer Mickey Bowen (14d 1/14) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 51.00 | Matchbook -
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Megatak (hrs_17396182090) | 6yo G | 156lb | OR - | draw 0 | jockey Kevin Brogan | trainer Toby Lawes (14d 0/2) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 81.00 | Matchbook -
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Its A Vibe (hrs_17392704728) | 4yo F | 148lb | OR - | draw 0 | jockey Joe Anderson(3) | trainer Grace Harris (14d 0/11) | headgear - | last run 66 days | form P-4 | MARKET 1.3% | 09:00 median 101.00 | Matchbook -
    DATA: model 1.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 24 Sep Listowel Hurdle 16f Good 4/14
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Vice Admiral (hrs_49974484) | 7yo G | 156lb | OR - | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/7) | headgear - | last run 555 days | form F/P- | MARKET 1.2% | 09:00 median 201.00 | Matchbook -
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 555-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- He's A Terror (hrs_17394500774) | 4yo G | 155lb | OR - | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 28/112) | headgear - | last run 33 days | form 0 | MARKET 1.0% | 09:00 median 151.00 | Matchbook -
    DATA: model 2.6% | style Unknown | runs in data 1 | last 3: 27 Oct Bangor-on-Dee Hurdle 16.5f Good 10/11
    DATA for: Trainer 25% wins (28/112), last 14 days
    DATA against: Last-run finishing speed -4.5% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Hive Runner (hrs_17393499494) | 4yo G | 155lb | OR - | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 2/10) | headgear - | last run 21 days | form 1-35 | MARKET 0.9% | 09:00 median 101.00 | Matchbook -
    DATA: model 8.8% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 3/10; 8 Nov Sandown Hurdle 16f Good 5/7
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on

## 12:50 Ffos Las | race_id rac_32306358526 | Barry Murphy Racing Mares' Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f182y | going Good To Soft | Turf | 16 runners | rating band - | age 4yo+
DATA pace: Lone leader - Pure Ocean is the only habitual front-runner and may be allowed an easy lead.
- Merry Wood (hrs_60250057) | 4yo F | 161lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/42) | headgear - | last run 30 days | form S11-1 | MARKET 41.5% | 09:00 median 1.80 | Matchbook -
    DATA: model 21.7% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 18 Mar Huntingdon NH Flat 15.8f Good 1/14; 30 Oct Uttoxeter Hurdle 16f Good 1/13 fig 111
    DATA for: Best recent form figure 111, 16 lb above field average; Trainer 26% wins (11/42), last 14 days; Last-run finishing speed +6.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Fern Gully (hrs_59645481) | 6yo M | 161lb | OR - | draw 0 | jockey Adam Wedge | trainer Emma Lavelle (14d 3/22) | headgear - | last run 259 days | form 31- | MARKET 22.0% | 09:00 median 3.25 | Matchbook -
    DATA: model 19.1% | style Unknown | runs in data 1 | last 3: 15 Mar Chepstow Hurdle 19.5f Soft 1/10
    DATA for: Last-run finishing speed +12.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 259-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Mourne Maid (hrs_17395014973) | 4yo F | 154lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 8/42) | headgear t (1st time) | last run 239 days | form 2- | MARKET 12.1% | 09:00 median 5.50 | Matchbook -
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 239-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Red Wine Supernova (hrs_50667099) | 5yo M | 154lb | OR - | draw 0 | jockey Jack Tudor | trainer David Pipe (14d 3/21) | headgear - | last run 317 days | form F/15- | MARKET 6.4% | 09:00 median 13.00 | Matchbook -
    DATA: model 4.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 16 Jan Market Rasen NH Flat 16.6f Good To Soft 5/9
    DATA against: Last-run finishing speed -2.0% vs that field (faded); Returns from a 317-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Pure Ocean (hrs_58843960) | 5yo M | 154lb | OR - | draw 0 | jockey Jack Quinlan | trainer Richard Bandey (14d 0/3) | headgear - | last run 256 days | form 522- | MARKET 5.9% | 09:00 median 11.00 | Matchbook -
    DATA: model 9.7% | style Leader (led 57% of runs) | runs in data 2 | last 3: 27 Jan Newcastle NH Flat 16.3f Soft 2/8; 18 Mar Huntingdon Hurdle 19.6f Good 2/6
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Returns from a 256-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Crimson Ocean (hrs_58534994) | 5yo M | 154lb | OR - | draw 0 | jockey Philip Armson(3) | trainer Dan Horsford (14d 2/2) | headgear - | last run 30 days | form 43-5 | MARKET 3.1% | 09:00 median 23.00 | Matchbook -
    DATA: model 5.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 10 Mar Sedgefield NH Flat 16.8f Good 3/4; 30 Oct Uttoxeter Hurdle 16f Good 5/13 fig 92
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Fancy Hill (hrs_51341612) | 5yo M | 154lb | OR - | draw 0 | jockey Richie McLernon | trainer Neil Mulholland (14d 1/14) | headgear - | last run 581 days | form 2/ | MARKET 1.6% | 09:00 median 51.00 | Matchbook -
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 581-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Knight Crossing (hrs_62549284) | 5yo M | 154lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Warren Greatrex (14d 4/21) | headgear - | last run 30 days | form 3-20 | MARKET 1.6% | 09:00 median 51.00 | Matchbook -
    DATA: model 6.8% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 14 Mar Uttoxeter NH Flat 15.8f Soft 3/12; 6 May Fontwell NH Flat 17.7f Good 2/9; 30 Oct Uttoxeter Hurdle 16f Good 10/13
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -3.3% vs that field (faded)
- Full of Charm (hrs_46449802) | 6yo M | 154lb | OR - | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/7) | headgear - | last run 591 days | form 99/ | MARKET 1.3% | 09:00 median 151.00 | Matchbook -
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 591-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Purple Fountain (hrs_17394327636) | 4yo F | 154lb | OR - | draw 0 | jockey David Noonan | trainer Christian Williams (14d 0/15) | headgear - | last run 25 days | form 27 | MARKET 1.1% | 09:00 median 81.00 | Matchbook -
    DATA: model 1.3% | style Unknown | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft 7/14 fig 91
    DATA for: Last-run finishing speed +3.9% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Faith's Song (hrs_48853945) | 5yo M | 154lb | OR - | draw 0 | jockey Ben Poste | trainer Tom Symonds (14d 0/5) | headgear - | last run 267 days | form 69- | MARKET 0.8% | 09:00 median 201.00 | Matchbook -
    DATA: model 3.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 Jan Hereford NH Flat 16.2f Soft 6/10; 7 Mar Hereford NH Flat 16.2f Good 9/14
    DATA against: Returns from a 267-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Megatothemax (hrs_64938097) | 4yo F | 154lb | OR - | draw 0 | jockey Lee Edwards | trainer Bernard Llewellyn & Robert Williams (14d 0/2) | headgear h | last run 80 days | form 364 | MARKET 0.7% | 09:00 median 101.00 | Matchbook -
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 3 Jun Newton Abbot NH Flat 16.8f Good To Soft 3/8; 28 Aug Sedgefield NH Flat 16.8f Good 6/9; 10 Sep Worcester NH Flat 16f Good 4/8
    DATA against: First run over hurdles in our data
- For Her Glory (hrs_64522962) | 4yo F | 154lb | OR - | draw 0 | jockey Liam Harrison | trainer David Brace (14d 0/1) | headgear h | last run 10 days | form 1340 | MARKET 0.7% | 09:00 median 201.00 | Matchbook -
    DATA: model 5.7% | style Held up (led 8% of runs) | runs in data 4 | last 3: 2 Jun Southwell NH Flat 15.8f Good 3/6; 3 Jul Newton Abbot Hurdle 16.8f Good 4/8; 19 Nov Warwick Hurdle 16f Soft 15/15
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -6.5% vs that field (faded)
- Nuala Rocket (hrs_63323596) | 4yo F | 154lb | OR - | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 1/24) | headgear - | last run 39 days | form B-6 | MARKET 0.5% | 09:00 median 200.00 | Matchbook -
    DATA: model 1.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 4 Apr Newton Abbot NH Flat 16.8f Good BD/12; 21 Oct Worcester Hurdle 16f Good To Soft 6/10 fig 84
    DATA against: Best recent form figure 84, 10 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- I'llhaveabitofthat (hrs_58099349) | 5yo M | 154lb | OR - | draw 0 | jockey Bryan Carver | trainer Chris Honour (14d 0/4) | headgear - | last run 257 days | form 776- | MARKET 0.4% | 09:00 median 201.00 | Matchbook -
    DATA: model 1.3% | style Unknown | runs in data 1 | last 3: 17 Mar Exeter NH Flat 16.7f Good To Soft 6/10
    DATA against: Returns from a 257-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Lizziemouth (hrs_17392040337) | 4yo F | 154lb | OR - | draw 0 | jockey James Best | trainer Sarah-Jayne Davies (14d 0/7) | headgear - | last run 55 days | form 7 | MARKET 0.2% | 09:00 median 201.00 | Matchbook -
    DATA: model 0.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Oct Stratford NH Flat 16.3f Good To Firm 7/8
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 1:20 Ffos Las | race_id rac_32306360463 | Paned At 3As Novices' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m3f83y | going Good To Soft | Turf | 11 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Bresiliant is the only habitual front-runner and may be allowed an easy lead.
- Up To Trix (hrs_51831948) | 6yo G | 168lb | OR 110 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/42) | headgear - | last run 28 days | form 4322-3 | MARKET 27.6% | 09:00 median 3.00 | Matchbook - | CHECK (skip line 2.85)
    comment: Up To Trix is consistent, finishing third last time out, with a second two starts back and another second three starts back, and he returns fresh after 28 days with a yard in form. He has run over today's trip, though he is yet to win in his last five and carries 168 lb.
    DATA: model 13.2% | style Held up (led 4% of runs) | runs in data 4 | last 3: 20 Feb Warwick Hurdle 19f Soft 2/6; 16 Mar Ffos Las Hurdle 20f Soft 2/8; 1 Nov Worcester Chase 20f Good To Soft 3/15 fig 110
    DATA for: Best recent form figure 110, 10 lb above field average; Official rating 110, 7 lb above field average; Trainer 26% wins (11/42), last 14 days; Last-run finishing speed +5.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 8 lb more than average
- On The Bayou (hrs_40786473) | 6yo G | 168lb | OR 110 | draw 0 | jockey Bryan Carver | trainer Harry Fry (14d 2/7) | headgear p (1st time) | last run 39 days | form /525-3 | MARKET 18.5% | 09:00 median 4.50 | Matchbook -
    comment: On The Bayou arrives off a third last time out, with a second three starts back, and has run over today's trip before.
    DATA: model 15.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 6 Mar Exeter Hurdle 16.7f Good To Soft 5/16; 21 Oct Fontwell Hurdle 19f Soft 3/11 fig 107
    DATA for: Best recent form figure 107, 7 lb above field average; Official rating 110, 7 lb above field average; Trainer 29% wins (2/7), last 14 days; Last-run finishing speed +4.3% vs that field (finished strongly); First-time headgear
    DATA against: Carries 8 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs; First run over fences in our data
- Five Bar Gate (hrs_41072801) | 6yo G | 166lb | OR 108 | draw 0 | jockey Richie McLernon | trainer Neil Mulholland (14d 1/14) | headgear t | last run 28 days | form 1522-6 | MARKET 13.6% | 09:00 median 6.00 | Matchbook -
    comment: The risk is a sixth last time out, and 166 lb is a hefty burden.
    DATA: model 8.9% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 12 Feb Taunton Hurdle 19f Heavy 2/8; 9 Mar Plumpton Hurdle 20.5f Good To Soft 2/5; 1 Nov Worcester Chase 20f Good To Soft 6/15 fig 104
    DATA for: Official rating 108, 5 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Kingston Gent (hrs_41072885) | 6yo G | 152lb | OR 94 | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 3/16) | headgear - | last run 30 days | form 9963-4 | MARKET 9.6% | 09:00 median 8.50 | Matchbook -
    DATA: model 8.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 30 Oct Uttoxeter Chase 20f Good 4/11 fig 85
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 85, 15 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 94, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Klic Boum (hrs_39901120) | 6yo G | 154lb | OR 96 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/24) | headgear - | last run 24 days | form 325-22 | MARKET 9.5% | 09:00 median 8.50 | Matchbook -
    comment: Klic Boum has been placed in four of his last five, including seconds last time out and two starts back, yet he's winless in that spell and has often found one too good. A struggling yard (1/24) and 154 lb make him hard to fancy, though he has run over today's trip.
    DATA: model 7.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 13 Feb Chepstow Hurdle 23.6f Soft 5/10; 28 Oct Newton Abbot Chase 16.5f Good To Soft 2/5 fig 94; 5 Nov Plumpton Chase 20f Good 2/4 fig 95
    DATA for: Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 95, 5 lb below field average; Official rating 96, 7 lb below field average
- Jukebox Fury (hrs_37890055) | 7yo G | 165lb | OR 107 | draw 0 | jockey Freddie Gordon | trainer Nicky Henderson (14d 3/25) | headgear - | last run 219 days | form 11/40- | MARKET 7.0% | 09:00 median 12.00 | Matchbook -
    comment: Jukebox Fury won twice in his last four starts, including a win four starts back and another three starts back, and has run over today's trip, but he was unplaced last time out and returns after 219 days off.
    DATA: model 7.6% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 16 Mar Ffos Las Hurdle 20f Soft 4/8; 24 Apr Perth Hurdle 26.6f Good 11/12
    DATA against: Last-run finishing speed -4.9% vs that field (faded); Returns from a 219-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Apollon Forlonge (hrs_58596748) | 4yo G | 160lb | OR 111 | draw 0 | jockey Caoilin Quinn | trainer Warren Greatrex (14d 4/21) | headgear - | last run 20 days | form 3122-P | MARKET 4.7% | 09:00 median 17.00 | Matchbook -
    comment: Apollon Forlonge made the frame in four of his last five, a second two starts back and another second three starts back, with a win four starts back, and he returns after 20 days.
    DATA: model 10.8% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 14 Jan Newbury Hurdle 16.3f Good To Soft 2/8; 22 Feb Hereford Hurdle 16.2f Soft 2/7; 9 Nov Stratford Chase 19.5f Good To Soft PU/6
    DATA for: Official rating 111, 8 lb above field average
    DATA against: Race comments mention jumping mistakes in 3 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Noble Blue (hrs_29012711) | 8yo G | 166lb | OR 108 | draw 0 | jockey Ben Godfrey | trainer Kayley Woollacott (14d 1/5) | headgear - | last run 191 days | form 22U1-6 | MARKET 2.7% | 09:00 median 29.00 | Matchbook -
    DATA: model 11.3% | style Held up (led 5% of runs) | runs in data 5 | last 3: 9 Apr Taunton Hurdle 23.9f Good UR/5; 22 Apr Taunton Hurdle 23.9f Good 1/7; 22 May Worcester Hurdle 23f Good 6/11
    DATA for: Official rating 108, 5 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Carries 6 lb more than average; Returns from a 191-day break; Fell or unseated in 1 of its last 5 jumps runs; First run over fences in our data
- Bresiliant (hrs_29226050) | 9yo G | 166lb | OR 108 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 0/15) | headgear - | last run 291 days | form 5/543- | MARKET 2.6% | 09:00 median 34.00 | Matchbook -
    comment: Bresiliant was third last time out, with a fourth two starts back, and has been consistent without a win in his last four, but he returns after 291 days off and has run over today's trip.
    DATA: model 2.5% | style Leader (led 57% of runs) | runs in data 2 | last 3: 20 Jan Leicester Hurdle 20.5f Heavy 4/8; 11 Feb Hereford Hurdle 25.5f Heavy 3/3
    DATA for: Official rating 108, 5 lb above field average; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Last-run finishing speed -5.0% vs that field (faded); Carries 6 lb more than average; Returns from a 291-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data; Aged 9, older than most of this field
- Manhattan Valley (hrs_39568319) | 6yo G | 144lb | OR 86 | draw 0 | jockey Mr J. J. Murphy-Knight(7) | trainer Christian Williams (14d 0/15) | headgear - | last run 11 days | form 8P8-39 | MARKET 2.4% | 09:00 median 34.00 | Matchbook -
    comment: Manhattan Valley is winless in his last five, with a ninth last time out and a pulled up four starts back, so he is hard to fancy off 144 lb. He has run over today's trip and was a third two starts back, while only 11 days since his last run keeps him fit.
    DATA: model 6.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 12 Apr Ffos Las Chase 19.4f Good To Soft 8/11; 6 Jun Hexham Chase 20.1f Good 3/9; 18 Nov Ffos Las Chase 24f Good To Soft 9/15
    DATA for: Carries 16 lb less than average
    DATA against: Official rating 86, 17 lb below field average; Trainer 0 wins from 15 runs, last 14 days; Pulled up in 1 of its last 4 jumps runs
- Can U Feel It (hrs_51123877) | 5yo G | 152lb | OR 94 | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 0/15) | headgear ht | last run 173 days | form 705-37 | MARKET 1.7% | 09:00 median 41.00 | Matchbook -
    comment: Winless in his last five and absent 173 days after a seventh last time out, Can U Feel It is hard to fancy, though a third two starts back and prior experience over today's trip offer some hope off 152 lb.
    DATA: model 7.4% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 19 Apr Stratford Hurdle 18.7f Good 5/13; 4 May Fakenham Hurdle 20f Good 3/8; 9 Jun Southwell Hurdle 24.3f Good 7/12
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 94, 9 lb below field average; Trainer 0 wins from 15 runs, last 14 days; Last-run finishing speed -9.1% vs that field (faded); Returns from a 173-day break; First run over fences in our data

## 1:50 Ffos Las | race_id rac_32306362400 | 3As Wales Largest Motorhome Dealer 'Chasing Excellence' Beginners' Steeple Chase (GBB Race)
Chase | Class 3 | 2m5f110y | going Good To Soft | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Dalston Lad, Lon Chaney). A fair, even gallop is most likely.
- Dalston Lad (hrs_40920145) | 6yo G | 159lb | OR 135 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 28/112) | headgear - | last run 28 days | form 1119-3 | MARKET 20.5% | 09:00 median 4.00 | Matchbook - | CHECK (skip line 3.80)
    comment: Dalston Lad won three in a row before a ninth two starts back, and he bounced back with a third last time out; he has run over today's trip, and 28 days since his last run suits.
    DATA: model 10.2% | style Leader (led 63% of runs) | runs in data 4 | last 3: 14 Feb Haydock Hurdle 24.3f Good To Soft 1/9; 10 Apr Aintree Hurdle 24.7f Good To Soft 9/12; 1 Nov Worcester Chase 23f Good To Soft 3/7 fig 126
    DATA for: Trainer 25% wins (28/112), last 14 days; Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Gee Force Flyer (hrs_47837139) | 6yo G | 159lb | OR 125 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/42) | headgear - | last run 221 days | form 32231- | MARKET 18.5% | 09:00 median 4.50 | Matchbook -
    comment: Gee Force Flyer won last time out and has hit the frame in each of his last five starts, but 221 days off is a long absence and he has run over today's trip only in the sense of experience.
    DATA: model 19.1% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 1 Feb Market Rasen Hurdle 20.6f Soft 2/7; 7 Mar Sandown Hurdle 19.8f Soft 3/17; 22 Apr Perth Hurdle 20.2f Good 1/8
    DATA for: Trainer 26% wins (11/42), last 14 days; Last-run finishing speed +2.9% vs that field (finished strongly); Good recent finishing positions
    DATA against: Official rating 125, 6 lb below field average; Returns from a 221-day break; First run over fences in our data
- Ubatuba (hrs_48289759) | 6yo G | 159lb | OR - | draw 0 | jockey Ben Sutton(5) | trainer Olly Murphy (14d 11/42) | headgear - | last run 261 days | form /1127- | MARKET 17.5% | 09:00 median 5.00 | Matchbook -
    comment: Ubatuba won two starts in a row before a second and a seventh last time out, and he has run over today's trip, with a yard in cracking nick at 11 from 42 in the last fortnight.
    DATA: model 5.1% | style Held up (led 5% of runs) | runs in data 3 | last 3: 20 Jan Leicester Hurdle 20.5f Heavy 1/8; 14 Feb Haydock Hurdle 24.3f Good To Soft 2/9; 13 Mar Cheltenham Hurdle 24f Good To Soft 7/22
    DATA for: Trainer 26% wins (11/42), last 14 days; Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 261-day break; First run over fences in our data
- Kicour La (hrs_49974463) | 6yo G | 159lb | OR 128 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 8/42) | headgear t | wind surgery | last run 261 days | form /114P- | MARKET 11.6% | 09:00 median 7.50 | Matchbook -
    comment: Kicour La won twice in his last four starts, taking a first three and four starts back, before a fourth two starts ago and a pulled-up effort last time, and he has run over today's trip. The big risk is a 261-day absence, and he carries 159 lb off 128.
    DATA: model 7.0% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 24 Jan Doncaster Hurdle 24.4f Soft 4/12; 13 Mar Cheltenham Hurdle 24f Good To Soft PU/22
    DATA against: Returns from a 261-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over fences in our data
- Guard Duty (hrs_33081734) | 9yo G | 159lb | OR 141 | draw 0 | jockey Adam Wedge | trainer Emma Lavelle (14d 3/22) | headgear h | last run 263 days | form /2310- | MARKET 11.2% | 09:00 median 6.00 | Matchbook -
    comment: Guard Duty won two starts back and was third three starts back, then second four starts back, so the form reads solidly, and he has run over today's trip before.
    DATA: model 12.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 1 Jan Windsor Hurdle 20f Good 3/12; 23 Jan Doncaster Hurdle 19.4f Soft 1/4; 11 Mar Cheltenham Hurdle 21f Good 14/24
    DATA for: Official rating 141, 10 lb above field average; Good recent finishing positions
    DATA against: Returns from a 263-day break; Race comments mention jumping mistakes in 3 of its last 3 runs; First run over fences in our data; Aged 9, older than most of this field
- C'Est Different (hrs_46484263) | 6yo G | 159lb | OR 131 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/2) | headgear - | last run 262 days | form 1/110- | MARKET 10.2% | 09:00 median 8.50 | Matchbook -
    DATA: model 14.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 Jan Newbury Hurdle 24.3f Good To Soft 1/17; 12 Mar Cheltenham Hurdle 24f Good 15/24
    DATA for: Has won at this trip or further
    DATA against: Returns from a 262-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Lon Chaney (hrs_40095867) | 6yo G | 159lb | OR 130 | draw 0 | jockey Jack Tudor | trainer Olly Murphy (14d 11/42) | headgear - | last run 258 days | form 52191- | MARKET 5.7% | 09:00 median 15.00 | Matchbook -
    DATA: model 11.7% | style Leader (led 57% of runs) | runs in data 2 | last 3: 14 Feb Haydock Hurdle 24.3f Good To Soft 9/9; 16 Mar Ffos Las Hurdle 20f Soft 1/4
    DATA for: Trainer 26% wins (11/42), last 14 days; Last-run finishing speed +7.8% vs that field (finished strongly)
    DATA against: Returns from a 258-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Harbour Island (hrs_48414058) | 7yo G | 159lb | OR 130 | draw 0 | jockey Kevin Brogan | trainer Olly Murphy (14d 11/42) | headgear - | last run 28 days | form 7110-P | MARKET 2.4% | 09:00 median 34.00 | Matchbook -
    comment: Trainer's form (11/42 in the last 14 days) is a plus, but 159 lb off 130 is a big ask.
    DATA: model 7.1% | style Held up (led 8% of runs) | runs in data 4 | last 3: 20 Feb Ffos Las Hurdle 20f Heavy 1/4; 10 Apr Aintree Hurdle 24.7f Good To Soft 10/12; 1 Nov Worcester Chase 23f Good To Soft PU/7
    DATA for: Trainer 26% wins (11/42), last 14 days
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Woodland Park (hrs_39808069) | 7yo G | 159lb | OR 125 | draw 0 | jockey Robert Dunne | trainer Olly Murphy (14d 11/42) | headgear - | last run 226 days | form 3322P- | MARKET 2.4% | 09:00 median 34.00 | Matchbook -
    comment: Pulled up last time out and returns from a 226-day absence, but he was second two starts back, a second three starts back and a third before that, and he has run over today's trip.
    DATA: model 13.3% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 26 Feb Wetherby Hurdle 24.1f Soft 2/10; 17 Apr Ayr Hurdle 24.3f Soft PU/15
    DATA for: Trainer 26% wins (11/42), last 14 days
    DATA against: Official rating 125, 6 lb below field average; Returns from a 226-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over fences in our data

## 2:20 Ffos Las | race_id rac_32306364337 | 3As Over 30 Years In Business Novices' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m | going Good To Soft | Turf | 8 runners | rating band 0-120 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Desertmore News, Loustic du Chatel, Catch On Me). A contested lead should set things up for horses coming from behind.
- Desertmore News (hrs_52709321) | 6yo G | 170lb | OR 122 | draw 0 | jockey Jonathan Burke | trainer Tom Ellis (14d 0/13) | headgear - | last run 22 days | form 010-32 | MARKET 20.6% | 09:00 median 4.00 | Matchbook - | CHECK (skip line 3.80)
    comment: He has run over today's trip, though 170 lb is a hefty burden on an official mark of 122.
    DATA: model 8.9% | style Leader (led 54% of runs) | runs in data 6 | last 3: 25 Apr Sandown Hurdle 16f Good 10/15; 14 Oct Ffos Las Chase 16f Soft 3/5 fig 120; 7 Nov Uttoxeter Chase 16f Good 2/4 fig 119
    DATA for: Best recent form figure 120, 12 lb above field average; Official rating 122, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Carries 8 lb more than average; Pace: likely to be taken on for the lead
- Sea Warrior (hrs_41346319) | 7yo G | 162lb | OR 114 | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 10/31) | headgear t | last run 23 days | form 079-11 | MARKET 18.0% | 09:00 median 4.50 | Matchbook -
    comment: Back-to-back wins and a trainer in form (10/31 in the last 14 days) are real positives, and he has run over today's trip.
    DATA: model 14.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 23 Mar Wincanton Hurdle 19.8f Good 9/12; 21 Oct Fontwell Chase 18f Soft 1/5 fig 102; 6 Nov Fontwell Chase 19.5f Good To Soft 1/6 fig 109
    DATA for: Trainer 32% wins (10/31), last 14 days; Last-run finishing speed +5.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Looping d'Arc (hrs_58412172) | 5yo G | 165lb | OR 117 | draw 0 | jockey Sean Bowen | trainer Warren Greatrex (14d 4/21) | headgear - | last run 265 days | form 21R26- | MARKET 16.5% | 09:00 median 5.00 | Matchbook -
    comment: Looping d'Arc won four starts back and was second five starts back and again two starts back, though he refused three runs ago and was only sixth last time.
    DATA: model 12.3% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 12 Jan Hereford Hurdle 16.2f Soft RO/14; 26 Jan Plumpton Hurdle 15.9f Soft 2/8; 9 Mar Stratford Hurdle 16.3f Soft 6/11
    DATA against: Returns from a 265-day break; Fell or unseated in 1 of its last 3 jumps runs; First run over fences in our data
- Marlacoo (hrs_39996565) | 6yo G | 164lb | OR 116 | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 2/10) | headgear t | last run 24 days | form 639-51 | MARKET 15.3% | 09:00 median 5.50 | Matchbook -
    comment: Fresh from a win last time out, a first after a fifth two starts back, and 24 days since that run, Marlacoo has run over today's trip.
    DATA: model 15.0% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 2 Apr Chepstow Hurdle 19.5f Good To Soft 9/12; 9 Oct Chepstow Hurdle 19.5f Good To Soft 5/15; 5 Nov Plumpton Chase 20f Good 1/4 fig 115
    DATA for: Best recent form figure 115, 7 lb above field average; Trainer 20% wins (2/10), last 14 days; Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further
- Loustic du Chatel (hrs_58282987) | 5yo G | 162lb | OR 114 | draw 0 | jockey Tom Bellamy | trainer Henrietta C Knight (14d 1/10) | headgear - | last run 30 days | form 7261-0 | MARKET 10.5% | 09:00 median 8.50 | Matchbook -
    comment: The main risk is his 162 lb burden after an unplaced effort last time out.
    DATA: model 13.4% | style Prominent (led 54% of runs) | runs in data 4 | last 3: 25 Feb Wincanton Hurdle 15.2f Good To Soft 6/18; 23 Mar Kempton Hurdle 16f Good 1/10; 30 Oct Uttoxeter Hurdle 20f Good 11/15 fig 96
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 96, 12 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Last-run finishing speed -2.8% vs that field (faded); First run over fences in our data
- Catch On Me (hrs_45314990) | 6yo G | 162lb | OR 114 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 0/15) | headgear - | last run 260 days | form /3321- | MARKET 9.3% | 09:00 median 9.00 | Matchbook -
    comment: Won last time out and was second and third in the runs before, a solid recent profile, though he returns after 260 days off and carries 162 lb.
    DATA: model 21.5% | style Leader (led 57% of runs) | runs in data 2 | last 3: 26 Jan Plumpton Hurdle 20.5f Soft 2/8; 14 Mar Fontwell Hurdle 17.7f Soft 1/11
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Returns from a 260-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data; Pace: likely to be taken on for the lead
- Prophesea (hrs_35232085) | 7yo G | 165lb | OR 117 | draw 0 | jockey Callum Pritchard | trainer Ian Chanin (14d 0/3) | headgear - | last run 646 days | form 83131/ | MARKET 5.8% | 09:00 median 15.00 | Matchbook -
    comment: Prophesea won last time out and was third two starts back, a winner three starts back too, so he arrives in rude form and has run over today's trip. The one big risk is a 646-day absence, plus 165 lb to carry off 117.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 646-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- In Limbo (hrs_29622061) | 8yo G | 150lb | OR 102 | draw 0 | jockey Bryan Carver | trainer Chris Honour (14d 0/4) | headgear - | last run 9 days | form 351/74 | MARKET 4.0% | 09:00 median 23.00 | Matchbook -
    comment: In Limbo was only fourth last time out and seventh the run before, so his one win in the last five, three starts back, looks a while ago.
    DATA: model 4.6% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 28 Oct Newton Abbot Hurdle 17f Good To Soft 7/8 fig 100; 20 Nov Chepstow Hurdle 16f Soft 4/10 fig 100
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 100, 8 lb below field average; Official rating 102, 12 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data

## 2:55 Ffos Las | race_id rac_32306366274 | 3As Leisure Service And Repairs Novices' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m7f177y | going Good To Soft | Turf | 12 runners | rating band 0-120 | age 4yo+
DATA pace: Even - Two likely leaders (Mountain Mike, Star of Honour). A fair, even gallop is most likely.
- Doctor Kildare (hrs_38792544) | 6yo G | 169lb | OR 121 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/2) | headgear tp | last run 31 days | form 1134-1 | MARKET 21.7% | 09:00 median 3.75 | Matchbook - | CHECK (skip line 3.56)
    comment: Winner last time out, and a victor five starts back too, Doctor Kildare has three wins in his last five starts and has run over today's trip, though a 31-day break and a hefty 169 lb sit against him.
    DATA: model 15.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Ffos Las Chase 25.5f Good 1/5 fig 117
    DATA for: Best recent form figure 117, 7 lb above field average; Official rating 121, 8 lb above field average; Last-run finishing speed +5.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 8 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Inishcorker (hrs_40494034) | 6yo G | 168lb | OR 120 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/13) | headgear - | last run 38 days | form 3222-5 | MARKET 15.5% | 09:00 median 5.00 | Matchbook -
    comment: Inishcorker has been in the frame in four of his last five, including three seconds in a row before a fifth last time out, and he has run over today's trip.
    DATA: model 11.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 1 Mar Ffos Las Hurdle 20f Heavy 2/9; 28 Mar Uttoxeter Hurdle 23.3f Good To Soft 2/6; 22 Oct Ffos Las Chase 24f Soft 5/7 fig 113
    DATA for: Official rating 120, 7 lb above field average; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 7 lb more than average
- Dixie Mafia (hrs_38884629) | 7yo G | 161lb | OR 113 | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 0/15) | headgear t | last run 23 days | form 2551-4 | MARKET 10.9% | 09:00 median 7.00 | Matchbook -
    comment: Dixie Mafia was fourth last time out, having won two starts back, but he is a fifth three starts back and another fifth four starts back, and he carries 161 lb off an official 113.
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Jan Gowran Park Hurdle 23.5f Heavy 5/15; 24 Apr Perth Chase 23.8f Good 1/5; 6 Nov Aintree Chase 25f Good To Soft 4/5 fig 107
    DATA for: Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 15 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 3 runs
- Soldier For Glory (hrs_50188509) | 6yo G | 153lb | OR 105 | draw 0 | jockey Sean Bowen | trainer Rebecca Curtis (14d 1/13) | headgear - | last run 33 days | form U/33-9 | MARKET 10.2% | 09:00 median 7.50 | Matchbook -
    comment: Soldier For Glory is winless in his last four and was beaten into ninth last time out, which makes him hard to fancy, though a third two starts back and another third three starts back show some ability.
    DATA: model 4.9% | style Unknown | runs in data 3 | last 3: 20 Feb Ffos Las Hurdle 20f Heavy 3/4; 16 Mar Ffos Las Hurdle 20f Soft 3/4; 27 Oct Bangor-on-Dee Chase 24f Good To Soft 9/13 fig 98
    DATA for: Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 98, 12 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 105, 8 lb below field average
- Mountain Mike (hrs_35243348) | 7yo G | 164lb | OR 116 | draw 0 | jockey Luke Scott(3) | trainer Dr Richard Newland (14d 2/13) | headgear - | last run 220 days | form /32F4- | MARKET 7.4% | 09:00 median 11.00 | Matchbook -
    comment: Mountain Mike was a fourth last time out and has a second and third in the book before a fall, but he's yet to win in his last four starts and returns after 220 days off.
    DATA: model 9.4% | style Prominent (led 54% of runs) | runs in data 4 | last 3: 7 Mar Hereford Chase 25.2f Good 2/4; 1 Apr Sedgefield Chase 26.3f Good F/5; 23 Apr Perth Chase 23.8f Good 4/7
    DATA against: Returns from a 220-day break; Fell or unseated in 1 of its last 4 jumps runs
- Star of Honour (hrs_39959605) | 6yo M | 155lb | OR 107 | draw 0 | jockey Sam Twiston-Davies | trainer Henry Daly (14d 4/16) | headgear - | last run 285 days | form /6921- | MARKET 7.4% | 09:00 median 9.50 | Matchbook -
    comment: Winner last time out and a second two starts back, but Star of Honour returns after 285 days off and carries 155 lb, a big ask on her return.
    DATA: model 7.6% | style Leader (led 57% of runs) | runs in data 2 | last 3: 26 Jan Hereford Hurdle 21.7f Soft 2/3; 17 Feb Newbury Hurdle 24.3f Soft 1/5
    DATA for: Trainer 25% wins (4/16), last 14 days; Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 107, 6 lb below field average; Returns from a 285-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Kayf Dancer (hrs_33660928) | 8yo G | 165lb | OR 117 | draw 0 | jockey Shane Fenelon(5) | trainer Mickey Bowen (14d 1/14) | headgear - | last run 2 days | form -62423 | MARKET 5.9% | 09:00 median 12.00 | Matchbook -
    comment: The main risk is a quick turnaround of just two days, plus 165 lb, and he is still yet to win in his last five.
    DATA: model 4.9% | style Held up (led 3% of runs) | runs in data 7 | last 3: 25 Sep Worcester Chase 23f Good 4/4; 22 Oct Ffos Las Chase 24f Soft 2/7 fig 116; 27 Nov Doncaster Chase 24f Good 3/3
    DATA for: Best recent form figure 116, 6 lb above field average; Good recent finishing positions
    DATA against: Last-run finishing speed -3.7% vs that field (faded); Race comments mention jumping mistakes in 3 of its last 5 runs
- Akimos (hrs_48447266) | 6yo G | 161lb | OR 113 | draw 0 | jockey Paul O'Brien | trainer Nicky Henderson (14d 3/25) | headgear - | last run 267 days | form /25P5- | MARKET 5.5% | 09:00 median 13.00 | Matchbook -
    DATA: model 6.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 17 Jan Haydock Hurdle 21.2f Good To Soft PU/17; 7 Mar Sandown Chase 20.1f Soft 5/5
    DATA against: Last-run finishing speed -7.7% vs that field (faded); Returns from a 267-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Arctic Conditions (hrs_40096217) | 6yo G | 157lb | OR 109 | draw 0 | jockey Adam Wedge | trainer Clive Boultbee-Brooks (14d 0/2) | headgear t | last run 273 days | form /7341- | MARKET 5.3% | 09:00 median 15.00 | Matchbook -
    DATA: model 11.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Mar Ffos Las Chase 19.4f Heavy 1/6
    DATA for: Last-run finishing speed +6.4% vs that field (finished strongly)
    DATA against: Returns from a 273-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Block Rockin Beats (hrs_38666502) | 7yo G | 163lb | OR 115 | draw 0 | jockey Ben Jones | trainer Oliver Signy (14d 0/1) | headgear t | wind surgery | last run 227 days | form 41982- | MARKET 5.3% | 09:00 median 13.00 | Matchbook -
    comment: Block Rockin Beats shaped well when second last time out, and he has run over today's trip, but a 227-day absence and a pair of modest efforts before that temper enthusiasm, while 163 lb is a hefty burden.
    DATA: model 8.3% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 14 Jan Newbury Hurdle 24.3f Good To Soft 9/17; 26 Feb Wetherby Hurdle 24.1f Soft 8/10; 16 Apr Hereford Hurdle 25.5f Good 2/5
    DATA against: Returns from a 227-day break; First run over fences in our data
- Ramo (hrs_29648311) | 9yo G | 163lb | OR 115 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 0/15) | headgear - | last run 239 days | form /9325- | MARKET 3.6% | 09:00 median 23.00 | Matchbook -
    comment: The main risk is a 239-day absence, with 163 lb to carry as well.
    DATA: model 8.3% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 1 Feb Market Rasen Hurdle 23.1f Soft 3/7; 20 Feb Ffos Las Hurdle 23.9f Heavy 2/7; 4 Apr Carlisle Hurdle 25f Good 5/10
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Returns from a 239-day break; First run over fences in our data
- Lord Roco (hrs_24040072) | 10yo G | 156lb | OR 108 | draw 0 | jockey Callum Pritchard | trainer Barry Murphy (14d 0/4) | headgear - | last run 6 days | form P23U/B | MARKET 1.2% | 09:00 median 81.00 | Matchbook -
    comment: Quick back-out after being brought down six days ago, Lord Roco showed his ability with a third three starts back and a second four starts back, and he has run over today's trip.
    DATA: model 2.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Nov Bangor-on-Dee Chase 20.5f Good To Soft BD/11
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 108, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs; Aged 10, older than most of this field

## 3:30 Ffos Las | race_id rac_32306368211 | 3As Wales Largest Caravan Dealer Handicap Hurdle Race
Hurdle | Class 5 | 2m4f | going Good To Soft | Turf | 13 runners | rating band 0-105 | age 3yo+
DATA pace: Lone leader - No Boundaries is the only habitual front-runner and may be allowed an easy lead.
- Sheezer Diva (hrs_57758442) | 6yo M | 167lb | OR 103 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 28/112) | headgear - | last run 51 days | form 365-2 | MARKET 17.2% | 09:00 median 4.00 | Matchbook - | CHECK (skip line 3.80)
    comment: Sheezer Diva was second last time out, and a third four starts back shows she can get involved, but she is winless in her last four and returns after 51 days off.
    DATA: model 13.7% | style Unknown | runs in data 1 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 2/8
    DATA for: Trainer 25% wins (28/112), last 14 days; Last-run finishing speed +6.9% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Montrachet Fin (hrs_51957108) | 5yo G | 154lb | OR 90 | draw 0 | jockey Bryan Carver | trainer Harry Fry (14d 2/7) | headgear t | wind surgery | last run 277 days | form 7679- | MARKET 14.8% | 09:00 median 5.50 | Matchbook -
    comment: Montrachet Fin is hard to fancy: he is winless in his last four, finishing ninth last time out and no better than a sixth three starts back, and he returns after 277 days off.
    DATA: model 3.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 15 Jan Wincanton Hurdle 15.2f Heavy 7/12; 25 Feb Wincanton Hurdle 15.2f Good To Soft 9/18
    DATA for: Trainer 29% wins (2/7), last 14 days; Carries 9 lb less than average
    DATA against: Official rating 90, 9 lb below field average; Returns from a 277-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- No Boundaries (hrs_57909670) | 4yo G | 164lb | OR 101 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 3/7) | headgear t (1st time) | last run 11 days | form 424-43 | MARKET 12.5% | 09:00 median 6.00 | Matchbook -
    comment: No Boundaries has been in the frame consistently, with a third last time out and a second four starts back, and he is fresh from a run 11 days ago.
    DATA: model 7.2% | style Leader (led 54% of runs) | runs in data 3 | last 3: 22 Feb Hereford Hurdle 16.2f Soft 4/7; 21 Oct Worcester Hurdle 20f Good To Soft 4/10 fig 97; 18 Nov Ffos Las Hurdle 20f Good To Soft 3/11 fig 100
    DATA for: Trainer 43% wins (3/7), last 14 days; First-time headgear; Pace: may get an uncontested lead
- Boyles Hill (hrs_37701412) | 7yo G | 166lb | OR 102 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/24) | headgear - | last run 31 days | form 794-42 | MARKET 11.5% | 09:00 median 6.00 | Matchbook -
    comment: Boyles Hill bounced back with a second last time out after a pair of fourths, and he has run over today's trip before, so the form is on an upward curve.
    DATA: model 9.9% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 20 Feb Ffos Las Hurdle 20f Heavy 4/6; 17 Oct Newton Abbot Hurdle 17f Good 4/7 fig 98; 29 Oct Ffos Las Hurdle 16f Heavy 2/7 fig 95
    DATA for: Last-run finishing speed +5.3% vs that field (finished strongly)
- Inion Tiogair (hrs_28999845) | 9yo M | 165lb | OR 101 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 2/26) | headgear - | last run 39 days | form 1311-3 | MARKET 11.0% | 09:00 median 7.00 | Matchbook -
    comment: Inion Tiogair arrives with three wins in her last five starts, though she was only third last time out, so the form is far from bad, but she carries 165 lb off an official mark of 101 after 39 days off.
    DATA: model 13.4% | style Held up (led 3% of runs) | runs in data 6 | last 3: 26 Mar Chepstow Hurdle 19.5f Good To Soft 1/10; 11 Apr Chepstow Hurdle 19.5f Good To Soft 1/13; 21 Oct Fontwell Hurdle 19f Soft 3/6 fig 93
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 93, 5 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Aged 9, older than most of this field
- October Hill (hrs_48289626) | 6yo M | 165lb | OR 101 | draw 0 | jockey Rian Corcoran(5) | trainer David Pipe (14d 3/21) | headgear tp | last run 22 days | form B25624 | MARKET 7.1% | 09:00 median 11.00 | Matchbook -
    comment: October Hill is winless in her last six but has been consistent, with a fourth last time out and a second two starts back, and she has run over today's trip.
    DATA: model 10.5% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 15 Sep Uttoxeter Hurdle 19.9f Good 6/12; 7 Oct Worcester Hurdle 20f Good 2/10; 7 Nov Uttoxeter Hurdle 20f Good 4/9 fig 101
    DATA for: Has won at this trip or further
- Superkap (hrs_51619106) | 4yo G | 165lb | OR 102 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 0/15) | headgear - | last run 267 days | form 4/225- | MARKET 7.1% | 09:00 median 10.00 | Matchbook -
    comment: Superkap arrives with a solid recent book, runner-up twice in his last four starts before a fifth last time out, yet he's still winless in that spell.
    DATA: model 10.1% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 11 Feb Hereford Hurdle 16.2f Heavy 2/13; 7 Mar Sandown Hurdle 16f Soft 5/6
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Returns from a 267-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Akrramm (hrs_43637020) | 4yo G | 162lb | OR 99 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 1/14) | headgear - | last run 31 days | form P55 | MARKET 5.4% | 09:00 median 15.00 | Matchbook -
    comment: The risk is that he's yet to win in recent starts and carries 162 lb, having been pulled up three starts back.
    DATA: model 2.3% | style Held up (led 8% of runs) | runs in data 3 | last 3: 20 Sep Plumpton Hurdle 20.5f Good PU/6; 4 Oct Uttoxeter Hurdle 15.8f Good 5/7; 29 Oct Ffos Las Hurdle 16f Heavy 5/9 fig 106
    DATA for: Best recent form figure 106, 8 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Last-run finishing speed +3.4% vs that field (finished strongly)
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Red Rubio (hrs_51557905) | 5yo G | 168lb | OR 104 | draw 0 | jockey Miss Clara Brewitt(7) | trainer Clive Boultbee-Brooks (14d 0/2) | headgear - | last run 20 days | form 443-2P | MARKET 4.1% | 09:00 median 19.00 | Matchbook -
    comment: Red Rubio is yet to win in his last five, but a second two starts back and a third three starts back show he's in the frame often, and he has run over today's trip.
    DATA: model 12.3% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 16 Apr Hereford Hurdle 16.2f Good 3/9; 20 May Ffos Las Hurdle 20f Good To Soft 2/5; 9 Nov Stratford Hurdle 18.5f Good To Soft PU/7
    DATA against: Carries 5 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Top Coeur (hrs_50036364) | 5yo G | 156lb | OR 92 | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 0/15) | headgear - | last run 29 days | form 865967 | MARKET 3.7% | 09:00 median 23.00 | Matchbook -
    comment: Top Coeur has been beaten in all six recent starts, finishing seventh last time out, though he has run over today's trip and returns after 29 days off.
    DATA: model 3.9% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 9 Oct Chepstow Hurdle 19.5f Good To Soft 9/15; 17 Oct Newton Abbot Hurdle 21.5f Good 6/6 fig 89; 31 Oct Ascot Hurdle 19.5f Good To Firm 7/9 fig 77
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 89, 9 lb below field average; Official rating 92, 7 lb below field average; Trainer 0 wins from 15 runs, last 14 days; Last-run finishing speed -3.5% vs that field (faded); Poor recent finishing positions
- Are You Joking (hrs_51124304) | 5yo G | 163lb | OR 99 | draw 0 | jockey Richie McLernon | trainer Charlie Longsdon (14d 3/14) | headgear - | last run 25 days | form /064-P | MARKET 2.5% | 09:00 median 29.00 | Matchbook -
    comment: Are You Joking was pulled up last time out and is winless in his last four, with a fourth two starts back his best recent effort, so he is hard to fancy.
    DATA: model 4.7% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 14 Mar Uttoxeter Hurdle 19.9f Soft 6/9; 2 Apr Chepstow Hurdle 16.1f Good To Soft 4/11; 4 Nov Chepstow Hurdle 19.5f Good To Soft PU/16
    DATA for: Trainer 21% wins (3/14), last 14 days
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Nels Son (hrs_42880712) | 7yo G | 163lb | OR 99 | draw 0 | jockey Bradley Harris(3) | trainer Neil Mulholland (14d 1/14) | headgear h | last run 440 days | form 30/0- | MARKET 1.9% | 09:00 median 34.00 | Matchbook -
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 440-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Clondaw Fame (hrs_24769738) | 9yo G | 160lb | OR 96 | draw 0 | jockey Callum Pritchard | trainer Barry Murphy (14d 0/4) | headgear - | last run 11 days | form P/25-P | MARKET 1.2% | 09:00 median 67.00 | Matchbook -
    comment: The risk is obvious: he has been pulled up in two of his last four, and 160 lb is a big burden.
    DATA: model 2.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 18 Nov Ffos Las Hurdle 16f Good To Soft PU/7
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs; Aged 9, older than most of this field
