# Card review packet: Bangor-on-Dee, 2026-12-11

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
{"meeting": "bangor_on_dee", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:20 Bangor-on-Dee | race_id rac_32307251483 | Atlantic Partners And Hyperloop Recruitment 'Hands And Heels' Handicap Hurdle Race(conditional & Amateur Jockeys') (Part Of The Racing Excellence Series)
Hurdle | Class 5 | 2m3f123y | going Good To Soft | Turf | 10 runners | rating band 0-105 | age 3yo+
DATA pace: Lone leader - Soldier In Mayo is the only habitual front-runner and may be allowed an easy lead.
- Thesoldiersminit (hrs_57439228) | 5yo G | 152lb | OR 87 | draw 0 | jockey Troy Walsh(3) | trainer Sam Allwood (14d 0/5) | headgear - | last run 14 days | form 35-423 | MARKET 26.9% | 09:00 median 3.25 | Matchbook 3.50 | CHECK (skip line 3.09)
    comment: Winless in his last five, Thesoldiersminit has been placed without getting his head in front in that spell, finishing third last time out and second two starts back, and he has run over today's trip.
    DATA: model 12.7% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 7 Oct Worcester Hurdle 16f Good 4/10; 27 Oct Newcastle Hurdle 17f Good 2/10 fig 90; 27 Nov Doncaster Hurdle 19.5f Good 3/8 fig 89
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Good recent finishing positions; Carries 11 lb less than average
    DATA against: Best recent form figure 90, 6 lb below field average; Official rating 87, 11 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Soldier In Mayo (hrs_45855355) | 6yo G | 162lb | OR 97 | draw 0 | jockey Harry Brown | trainer Donald McCain (14d 2/26) | headgear - | last run 28 days | form 1-242F | MARKET 23.5% | 09:00 median 3.50 | Matchbook 4.20
    comment: Soldier In Mayo fell last time out, but before that he was second two starts back and a fourth three starts back, and he has run over today's trip.
    DATA: model 11.7% | style Leader (led 29% of runs) | runs in data 4 | last 3: 2 Oct Hexham Chase 20.1f Good 4/5; 30 Oct Uttoxeter Chase 20f Good 2/11 fig 99; 13 Nov Sedgefield Chase 19.5f Good F/5
    DATA for: Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs; First run over hurdles in our data
- Kadjar des Mottes (hrs_41052900) | 6yo G | 165lb | OR 100 | draw 0 | jockey Cian Murphy(3) | trainer Donald McCain (14d 2/26) | headgear - | last run 32 days | form 2U6-P5 | MARKET 17.0% | 09:00 median 5.00 | Matchbook 5.70
    comment: Kadjar des Mottes arrives fresh after 32 days off, a fifth last time out, and has run over today's trip, while a second five starts back shows he has ability.
    DATA: model 9.2% | style Held up (led 4% of runs) | runs in data 5 | last 3: 4 Apr Haydock Hurdle 24.3f Good 6/8; 23 May Bangor-on-Dee Chase 20.3f Good PU/7; 9 Nov Carlisle Hurdle 17f Good To Soft 5/14 fig 95
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Diamond White (hrs_50667057) | 5yo M | 167lb | OR 102 | draw 0 | jockey Richard Upton(3) | trainer Jonjo & A.J. O'Neill (14d 4/34) | headgear tp (1st time) | last run 32 days | form 722619 | MARKET 7.7% | 09:00 median 12.00 | Matchbook 12.00
    comment: Diamond White won two starts back and was twice second before that, so she has the ability, and 32 days off should have her fresh, with 167 lb a hefty burden; she has run over today's trip, but a ninth last time out is the concern.
    DATA: model 16.1% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 23 Aug Worcester Hurdle 20f Good 6/13; 21 Oct Fontwell Hurdle 19f Soft 1/6 fig 102; 9 Nov Carlisle Hurdle 19.5f Good To Soft 9/10
    DATA for: Best recent form figure 102, 6 lb above field average; Has won at this trip or further; First-time headgear
- Paul Collins (hrs_40095678) | 6yo G | 168lb | OR 103 | draw 0 | jockey Megan Bevan | trainer Gary Hanmer (14d 0/10) | headgear p | last run 71 days | form P30673 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 16.50
    comment: Paul Collins showed a return to form with a third last time out, and he is yet to win in his last six starts, but he has run over today's trip and carries 168 lb off 103.
    DATA: model 10.7% | style Held up (led 3% of runs) | runs in data 7 | last 3: 21 Aug Kilbeggan Hurdle 18.9f Good To Yielding 6/15; 7 Sep Galway Hurdle 16.7f Yielding 7/20; 1 Oct Clonmel Hurdle 22.8f Good 3/15
    DATA for: Official rating 103, 5 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 5 lb more than average
- Blazing Duke (hrs_51766253) | 5yo G | 168lb | OR 103 | draw 0 | jockey Dominic Lewis(3) | trainer Oliver Greenall & Josh Guerriero (14d 1/24) | headgear t (1st time) | last run 17 days | form 57U3-9 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 20.00
    comment: The main risk is a trainer cold at 1/24 in the last fortnight, plus a ninth last time out.
    DATA: model 11.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 17 Mar Wexford Hurdle 16f Soft UR/14; 31 Mar Limerick Hurdle 16f Soft 3/12; 24 Nov Southwell Hurdle 20.5f Good 9/15
    DATA for: Official rating 103, 5 lb above field average; First-time headgear
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 3 of its last 3 runs; Fell or unseated in 1 of its last 3 jumps runs
- Jacksbar (hrs_38466190) | 7yo M | 156lb | OR 91 | draw 0 | jockey Billy Marshall(3) | trainer Dan Skelton (14d 22/92) | headgear h | last run 37 days | form P122/P | MARKET 4.4% | 09:00 median 19.00 | Matchbook 24.00
    comment: Pulled up last time out after a fourth-start-back win and two seconds in between, so Jacksbar's form has a sharp edge to it, but she's hard to fancy carrying 156 lb after 37 days off.
    DATA: model 4.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft PU/16
    DATA for: Trainer 24% wins (22/92), last 14 days; Carries 7 lb less than average
    DATA against: Official rating 91, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Tails of Gold (hrs_57909621) | 4yo G | 163lb | OR 98 | draw 0 | jockey Mr J. J. Murphy-Knight(3) | trainer Christian Williams (14d 3/20) | headgear - | last run 264 days | form 56U5- | MARKET 3.8% | 09:00 median 21.00 | Matchbook 28.00
    comment: Tails of Gold is winless in his last four, with a fifth last time out, an unseated two starts back and a sixth three runs ago, and he returns after 264 days off.
    DATA: model 5.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Mar Exeter Hurdle 16.7f Good 5/9
    DATA against: Returns from a 264-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Hellfire Princess (hrs_28707063) | 9yo M | 168lb | OR 103 | draw 0 | jockey James Murray(3) | trainer Kerry Lee (14d 0/1) | headgear p | last run 43 days | form 1641-P | MARKET 3.6% | 09:00 median 23.00 | Matchbook 29.00
    comment: Hellfire Princess won two starts back and five starts back, and she has run over today's trip, but she was pulled up last time out and returns after 43 days off.
    DATA: model 11.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 16 Feb Carlisle Hurdle 25f Good To Soft 4/9; 16 Mar Ffos Las Hurdle 20f Soft 1/6; 29 Oct Ffos Las Hurdle 20f Heavy PU/6
    DATA for: Official rating 103, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average; Pulled up in 1 of its last 4 jumps runs; Aged 9, older than most of this field
- Built By Rossies (hrs_412712104) | 7yo M | 160lb | OR 95 | draw 0 | jockey Miss Jemima Stewart(5) | trainer Olly Murphy (14d 8/51) | headgear - | last run 7 days | form /43-7P | MARKET 1.7% | 09:00 median 46.00 | Matchbook 65.00
    comment: Built By Rossies was pulled up last time out and is back quickly after seven days, but she is winless in her last four and a third three starts back is her best finish in that spell.
    DATA: model 7.2% | style Unknown | runs in data 2 | last 3: 8 Nov Ffos Las Hurdle 20f Soft 7/8; 4 Dec Uttoxeter Hurdle 20f Good To Soft PU/9
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs

## 11:50 Bangor-on-Dee | race_id rac_32307617576 | Alfa Aggregates Products Golden Spurs Novices' Hurdle Race (Div I) (GBB Race)
Hurdle | Class 4 | 2m145y | going Good To Soft | Turf | 12 runners | rating band - | age 4yo+
DATA pace: Lone leader - Rices Pool is the only habitual front-runner and may be allowed an easy lead.
- Rices Pool (hrs_50221304) | 5yo G | 154lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 1/25) | headgear - | wind surgery | last run 39 days | form 218-2 | MARKET 49.0% | 09:00 median 1.67 | Matchbook 1.81
    DATA: model 15.7% | style Leader (led 38% of runs) | runs in data 3 | last 3: 26 Feb Taunton NH Flat 16.5f Good To Soft 1/12; 11 Apr Aintree NH Flat 16.9f Good To Soft 8/20; 2 Nov Southwell Hurdle 16f Good 2/14 fig 111
    DATA for: Best recent form figure 111, 5 lb above field average; Last-run finishing speed +4.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Turbocharged (hrs_58196558) | 5yo G | 161lb | OR - | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 22/92) | headgear - | last run 24 days | form 31-1 | MARKET 35.6% | 09:00 median 2.20 | Matchbook 2.58
    DATA: model 24.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 5 Mar Haydock NH Flat 15.7f Good To Soft 1/10; 17 Nov Carlisle Hurdle 17f Soft 1/9 fig 116
    DATA for: Best recent form figure 116, 10 lb above field average; Trainer 24% wins (22/92), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Matudi La Colmine (hrs_17395478065) | 4yo G | 154lb | OR - | draw 0 | jockey Kielan Woods | trainer Donald McCain (14d 2/26) | headgear - | last run 236 days | form 35- | MARKET 6.1% | 09:00 median 9.50 | Matchbook 22.00
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 236-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Ercall Fox (hrs_58843967) | 5yo G | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Kerry Lee (14d 0/1) | headgear t (1st time) | last run 315 days | form 5F- | MARKET 2.4% | 09:00 median 23.00 | Matchbook 65.00
    DATA: model 3.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 30 Jan Ffos Las Hurdle 20f Heavy F/8
    DATA for: First-time headgear
    DATA against: Returns from a 315-day break; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Gift From Derrick (hrs_17393841598) | 4yo G | 154lb | OR - | draw 0 | jockey Richie McLernon | trainer Jonjo & A.J. O'Neill (14d 4/34) | headgear - | last run 56 days | form 6 | MARKET 1.4% | 09:00 median 34.00 | Matchbook 250.00
    DATA: model 9.3% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 16 Oct Uttoxeter Hurdle 16f Good 6/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Pluto Star (hrs_61750150) | 4yo G | 154lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Gary Hanmer (14d 0/10) | headgear - | last run 21 days | form 80-5 | MARKET 1.3% | 09:00 median 61.00 | Matchbook 130.00
    DATA: model 3.4% | style Held up (led 4% of runs) | runs in data 3 | last 3: 18 Feb Southwell NH Flat 15.8f Soft 8/11; 18 Apr Bangor-on-Dee NH Flat 16.7f Good 10/11; 20 Nov Catterick NH Flat 15.5f Good 5/7 fig 92
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Best recent form figure 92, 14 lb below field average; Trainer 0 wins from 10 runs, last 14 days; First run over hurdles in our data
- Lord des Fresnes (hrs_17395919254) | 5yo G | 154lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 1/24) | headgear - | last run 18 days | form 44-7 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 130.00
    DATA: model 4.5% | style Unknown | runs in data 1 | last 3: 23 Nov Bangor-on-Dee Hurdle 19.5f Good To Soft 7/14
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Debrave Soldier (hrs_17394921103) | 5yo G | 154lb | OR - | draw 0 | jockey H. J. Horgan(5) | trainer Olly Murphy (14d 8/51) | headgear - | last run 21 days | form 2-59 | MARKET 0.8% | 09:00 median 126.00 | Matchbook 160.00
    DATA: model 13.2% | style Held up (led 8% of runs) | runs in data 2 | last 3: 8 Nov Ffos Las Hurdle 20f Soft 5/9; 20 Nov Chepstow Hurdle 16f Soft 9/14
    DATA against: Last-run finishing speed -4.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Vale of Tears (hrs_52055920) | 5yo M | 147lb | OR - | draw 0 | jockey Adam Wedge | trainer Christian Williams (14d 3/20) | headgear - | last run 18 days | form 4/6-0 | MARKET 0.7% | 09:00 median 67.00 | Matchbook 390.00
    DATA: model 2.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 25 Feb Bangor-on-Dee Hurdle 16.7f Soft 6/10; 23 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 10/12
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Artemis Moon (hrs_17396033984) | 5yo M | 147lb | OR - | draw 0 | jockey Charlie Maggs | trainer Tom Gretton (14d 0/6) | headgear - | last run - days | form - | MARKET 0.6% | 09:00 median 81.00 | Matchbook 340.00
    DATA: model 5.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mahbury (hrs_17395939071) | 7yo G | 154lb | OR - | draw 0 | jockey Ben Poste | trainer Max Young (14d 0/3) | headgear t (1st time) | last run 13 days | form P2/6 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 300.00
    DATA: model 3.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 6/8
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Jersey Tex (hrs_61910660) | 4yo G | 154lb | OR 55 | draw 0 | jockey Ciaran Gethings | trainer Matt Sheppard (14d 0/1) | headgear p (1st time) | last run 16 days | form 8P-775 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 8.2% | style Held up (led 5% of runs) | runs in data 5 | last 3: 29 Oct Stratford Hurdle 16.5f Good To Soft 7/10; 12 Nov Hereford Hurdle 16f Good To Firm 7/12; 25 Nov Hereford Hurdle 19.5f Good 5/6
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs

## 12:25 Bangor-on-Dee | race_id rac_32307253420 | Alfa Aggregates Products Golden Spurs Novices' Hurdle Race (Div II) (GBB Race)
Hurdle | Class 4 | 2m145y | going Good To Soft | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Lone leader - Petit Galet is the only habitual front-runner and may be allowed an easy lead.
- Oatsoeasy (hrs_17394107563) | 5yo G | 154lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 1/25) | headgear - | last run 50 days | form F/2 | MARKET 50.9% | 09:00 median 1.67 | Matchbook 1.75
    DATA: model 20.5% | style Unknown | runs in data 1 | last 3: 22 Oct Ffos Las Hurdle 16f Soft 2/10 fig 115
    DATA for: Best recent form figure 115, 8 lb above field average; Last-run finishing speed +7.8% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Eastern Fire (hrs_58412179) | 5yo G | 161lb | OR - | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 22/92) | headgear t | last run 32 days | form 21-F1 | MARKET 32.3% | 09:00 median 2.38 | Matchbook 3.00
    DATA: model 36.5% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 18 Jan Fakenham NH Flat 16f Good To Soft 1/4; 15 Oct Perth Hurdle 20f Soft F/8; 9 Nov Stratford Hurdle 16.5f Good To Soft 1/12 fig 116
    DATA for: Best recent form figure 116, 10 lb above field average; Trainer 24% wins (22/92), last 14 days; Has won at this trip or further
    DATA against: Fell or unseated in 1 of its last 2 jumps runs
- City of London (hrs_45982272) | 5yo G | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Kerry Lee (14d 0/1) | headgear - | last run 735 days | form 23/ | MARKET 6.6% | 09:00 median 9.50 | Matchbook 19.00
    DATA: model 5.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 735-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Julienas (hrs_17396782858) | 7yo G | 154lb | OR - | draw 0 | jockey Murray Dodd(5) | trainer Venetia Williams (14d 2/24) | headgear - | last run - days | form - | MARKET 4.2% | 09:00 median 17.00 | Matchbook 29.00
    DATA: model 5.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Hive Runner (hrs_17393499494) | 4yo G | 154lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Tom Lacey (14d 2/9) | headgear - | last run 12 days | form 1-35F | MARKET 1.9% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 10.3% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 3/10; 8 Nov Sandown Hurdle 16f Good 5/7; 29 Nov Ffos Las Hurdle 20f Good To Soft F/14
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Fell or unseated in 1 of its last 3 jumps runs
- Emral Bridge (hrs_63171570) | 4yo G | 154lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 1/24) | headgear - | last run 13 days | form 5-76 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 120.00
    DATA: model 4.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 18 Apr Bangor-on-Dee NH Flat 16.7f Good 5/11; 27 Oct Bangor-on-Dee Hurdle 16.5f Good 7/11 fig 102; 28 Nov Bangor-on-Dee Hurdle 19.5f Good To Soft 6/10
    DATA against: Best recent form figure 102, 4 lb below field average; Last-run finishing speed -3.2% vs that field (faded)
- Anniespatient (hrs_64967903) | 4yo F | 147lb | OR - | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 0/4) | headgear - | last run 34 days | form 40 | MARKET 1.0% | 09:00 median 81.00 | Matchbook 190.00
    DATA: model 7.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 23 May Bangor-on-Dee NH Flat 16.7f Good 4/9; 7 Nov Uttoxeter NH Flat 16f Good 12/14
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- She Can Run (hrs_63104776) | 4yo F | 147lb | OR - | draw 0 | jockey Jack Andrews | trainer Sam Allwood (14d 0/5) | headgear - | last run 56 days | form 6-5 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 360.00
    DATA: model 2.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 31 Mar Bangor-on-Dee Hurdle 16.7f Good 6/7; 16 Oct Uttoxeter Hurdle 16f Good 5/10
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Ja Klipdrift (hrs_64522990) | 5yo G | 154lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Tom Gretton (14d 0/6) | headgear - | last run 195 days | form P | MARKET 0.4% | 09:00 median 151.00 | Matchbook 980.00
    DATA: model 1.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 May Stratford Hurdle 18.7f Good To Firm PU/6
    DATA against: Returns from a 195-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Petit Galet (hrs_48853756) | 5yo G | 154lb | OR - | draw 0 | jockey James Best | trainer Richard Mitford-Slade (14d 0/0) | headgear ht | last run 23 days | form 0/P8 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 370.00
    DATA: model 2.1% | style Leader (led 57% of runs) | runs in data 2 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft PU/14; 18 Nov Ffos Las Hurdle 16f Good To Soft 8/9 fig 93
    DATA for: Pace: may get an uncontested lead
    DATA against: Best recent form figure 93, 14 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Our Rarest Hour (hrs_17395616784) | 4yo G | 154lb | OR - | draw 0 | jockey Lee Edwards | trainer Claire Dyson (14d 0/2) | headgear - | last run 14 days | form 5306 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 980.00
    DATA: model 3.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 19 Nov Warwick Hurdle 16f Soft 14/15; 27 Nov Newbury Hurdle 16.5f Good To Soft 6/11
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on

## 1:00 Bangor-on-Dee | race_id rac_32307255357 | Neo Business Finance Handicap Steeple Chase
Chase | Class 5 | 2m4f72y | going Good To Soft | Turf | 10 runners | rating band 0-105 | age 4yo+
DATA pace: Even - Two likely leaders (Fay Ce Que Voudras, Clonakilty). A fair, even gallop is most likely.
- Babatunde (hrs_40095937) | 7yo G | 156lb | OR 94 | draw 0 | jockey Sean Houlihan | trainer Richard Mitford-Slade (14d 0/0) | headgear - | last run 45 days | form 4352/4 | MARKET 27.7% | 09:00 median 3.00 | Matchbook 3.50 | CHECK (skip line 2.85)
    comment: Babatunde is winless in his last five and was only fourth last time out, a 45-day break leaving fitness a question, while carrying 156 lb makes him hard to fancy. In his favour, he has been in the frame with a second two starts back and has run on today's going before.
    DATA: model 9.4% | style Unknown | runs in data 1 | last 3: 27 Oct Bangor-on-Dee Chase 24f Good To Soft 4/13 fig 93
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly); Carries 6 lb less than average
    DATA against: Official rating 94, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Anariza (hrs_40332565) | 6yo M | 166lb | OR 104 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/21) | headgear - | last run 16 days | form 593-64 | MARKET 15.4% | 09:00 median 5.50 | Matchbook 6.20
    DATA: model 10.2% | style Held up (led 4% of runs) | runs in data 6 | last 3: 19 Apr Stratford Hurdle 16.3f Good 3/10; 3 Nov Lingfield Chase 16f Good 6/8 fig 104; 25 Nov Wetherby Chase 15f Good 4/6 fig 90
    DATA for: Best recent form figure 104, 7 lb above field average
    DATA against: Trainer 0 wins from 21 runs, last 14 days
- Jukebox King (hrs_48644533) | 6yo G | 167lb | OR 105 | draw 0 | jockey Ciaran Gethings | trainer Kim Bailey & Mat Nicholls (14d 2/16) | headgear t | last run 21 days | form 442-04 | MARKET 14.1% | 09:00 median 6.00 | Matchbook 6.80
    comment: Jukebox King is a consistent sort, finishing fourth last time out and a second three starts back, and he has run over today's trip after a fresh 21-day break. Yet to win in his last five starts, though, and 167 lb is the main risk.
    DATA: model 15.9% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 1 Apr Wincanton Hurdle 21.4f Good 2/8; 1 Nov Worcester Chase 20f Good To Soft 12/15; 20 Nov Chepstow Chase 23.5f Good 4/11
    DATA for: Official rating 105, 6 lb above field average
    DATA against: Last-run finishing speed -2.7% vs that field (faded); Carries 6 lb more than average
- Fay Ce Que Voudras (hrs_22689072) | 10yo M | 161lb | OR 99 | draw 0 | jockey Tom Cannon | trainer Kerry Lee (14d 0/1) | headgear - | last run 26 days | form F111-1 | MARKET 10.4% | 09:00 median 7.50 | Matchbook 9.80
    comment: Four wins in her last five starts, the latest last time out, is a cracking run, and she has been seen 26 days ago over today's trip and going before.
    DATA: model 20.2% | style Leader (led 54% of runs) | runs in data 6 | last 3: 24 Feb Leicester Chase 20.1f Soft 1/3; 6 Mar Leicester Chase 22.7f Good To Soft 1/6; 15 Nov Fontwell Chase 21.5f Soft 1/9 fig 96
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Aged 10, older than most of this field
- Blue Sky Dreaming (hrs_50401673) | 5yo G | 158lb | OR 96 | draw 0 | jockey Kielan Woods | trainer Alan King (14d 0/14) | headgear - | last run 14 days | form 4P4-87 | MARKET 10.0% | 09:00 median 8.00 | Matchbook 10.00
    comment: Beaten in his last two, a seventh last time out and an eighth two starts back, Blue Sky Dreaming is winless in his last five, though he's back after just 14 days and has run on today's going.
    DATA: model 7.8% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 23 Feb Plumpton Hurdle 15.9f Soft 4/7; 3 Nov Warwick Hurdle 16f Good 8/11 fig 93; 27 Nov Doncaster Hurdle 16.5f Good 7/9 fig 94
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Pulled up in 1 of its last 4 jumps runs; First run over fences in our data
- Maccarellu (hrs_41814017) | 6yo G | 163lb | OR 101 | draw 0 | jockey Murray Dodd(5) | trainer Venetia Williams (14d 2/24) | headgear - | last run 26 days | form /366-6 | MARKET 6.9% | 09:00 median 12.00 | Matchbook 14.50
    comment: Maccarellu has finished sixth in each of his last three outings, after a third four starts back, so he is yet to win in that spell.
    DATA: model 6.0% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 4 Apr Carlisle Hurdle 19.3f Good 6/10; 15 Nov Fontwell Hurdle 17.5f Good To Soft 6/8
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- El Rayo (hrs_39259990) | 6yo G | 160lb | OR 98 | draw 0 | jockey James Bowen | trainer Billy Aprahamian (14d 1/3) | headgear - | last run 609 days | form 73P53/ | MARKET 6.8% | 09:00 median 12.00 | Matchbook 14.50
    comment: El Rayo was third last time out and a third four starts back, but he is winless in his last five and returns after 609 days off, which is a big question mark. He has run over today's trip and carries 160 lb off an official mark of 98.
    DATA: model 7.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 609-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Dj Pete (hrs_29748964) | 8yo G | 162lb | OR 100 | draw 0 | jockey James Best | trainer Sarah-Jayne Davies (14d 0/6) | headgear p | last run 221 days | form 151P-3 | MARKET 3.7% | 09:00 median 23.00 | Matchbook 26.00
    comment: In his favour, he was third last time out, and a winner three starts back, and he has run over today's trip and going.
    DATA: model 10.1% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 21 Mar Bangor-on-Dee Chase 17.4f Good 1/5; 11 Apr Chepstow Chase 16.1f Good To Soft PU/6; 4 May Warwick Chase 20f Good 3/8
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Returns from a 221-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Fortified Fortune (hrs_34571236) | 7yo G | 165lb | OR 103 | draw 0 | jockey Adam Wedge | trainer Christian Williams (14d 3/20) | headgear - | last run 761 days | form 2P217/ | MARKET 3.4% | 09:00 median 26.00 | Matchbook 30.00
    comment: The one big risk is a 761-day absence, plus a seventh last time out and 165 lb to carry.
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 761-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Clonakilty (hrs_24494561) | 9yo G | 157lb | OR 95 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/11) | headgear tp | last run 202 days | form 0P74-9 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 75.00
    comment: He is winless in recent starts and has been off for 202 days, but he runs from an official mark of 95.
    DATA: model 4.1% | style Prominent (led 43% of runs) | runs in data 4 | last 3: 17 Mar Wetherby Chase 19.4f Good To Soft 7/7; 10 Apr Sedgefield Chase 21.1f Good 4/7; 23 May Cartmel Chase 21.2f Good 9/12
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Last-run finishing speed -8.9% vs that field (faded); Returns from a 202-day break; Pulled up in 1 of its last 4 jumps runs

## 1:35 Bangor-on-Dee | race_id rac_32307259231 | Virgin Bet A Good Bet Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 3m30y | going Good To Soft | Turf | 8 runners | rating band 0-130 | age 4yo+
DATA pace: Lone leader - Phantomofthepoints is the only habitual front-runner and may be allowed an easy lead.
- Major Fortune (hrs_29156792) | 8yo G | 169lb | OR 124 | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 22/92) | headgear b | last run 6 days | form 21-331 | MARKET 28.6% | 09:00 median 3.00 | Matchbook 3.45 | CHECK (skip line 2.85)
    comment: Major Fortune won last time out, and a quick six-day turnaround keeps him fit, with two wins and two thirds in his last five starts. He has run over today's trip and going before, though 169 lb is a hefty burden to carry.
    DATA: model 23.3% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 15 Oct Perth Chase 24f Soft 3/6 fig 121; 9 Nov Stratford Chase 22.5f Good To Soft 3/8 fig 120; 5 Dec Wetherby Chase 24f Good 1/5 fig 128
    DATA for: Best recent form figure 128, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 24% wins (22/92), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Quay Item (hrs_41052228) | 6yo G | 161lb | OR 123 | draw 0 | jockey James Bowen | trainer Nicky Henderson (14d 4/26) | headgear - | last run 21 days | form /312-3 | MARKET 23.2% | 09:00 median 3.75 | Matchbook 4.20
    comment: Quay Item arrives in solid form, a third last time out, a second two starts back and a winner three starts back, and he has run over today's trip and going before after a 21-day break.
    DATA: model 19.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 26 Jan Plumpton Hurdle 20.5f Soft 1/8; 27 Feb Doncaster Hurdle 24.4f Good To Soft 2/4; 20 Nov Chepstow Chase 19.5f Good 3/11 fig 120
    DATA for: Last-run finishing speed +3.4% vs that field (finished strongly); Good recent finishing positions
- Jupiter Allen (hrs_32472671) | 7yo G | 159lb | OR 121 | draw 0 | jockey Lorcan Williams | trainer Chester Williams (14d 2/7) | headgear p | last run 30 days | form 31P-03 | MARKET 11.9% | 09:00 median 7.50 | Matchbook 8.20
    comment: Third last time out, and a winner four starts back, Jupiter Allen has run over today's trip and going, but he was pulled up three starts back and carries 159 lb after 30 days off.
    DATA: model 8.8% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 14 Mar Uttoxeter Chase 34f Soft PU/16; 10 Oct Chepstow Hurdle 23.6f Good To Soft 12/17; 11 Nov Bangor-on-Dee Chase 24f Good 3/5 fig 117
    DATA for: Trainer 29% wins (2/7), last 14 days; Has won at this trip or further
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Big City Roller (hrs_33177277) | 8yo G | 166lb | OR 128 | draw 0 | jockey Lilly Pinchin | trainer Charlie Longsdon (14d 6/14) | headgear p | last run 270 days | form /5161- | MARKET 10.4% | 09:00 median 8.50 | Matchbook 9.40
    comment: Big City Roller won last time out and was also a winner three starts back, so two wins in his last four starts make him a strong threat, and he has run over today's trip and going before. The main risk is a 270-day absence, with 166 lb to carry.
    DATA: model 15.1% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 5 Feb Lingfield Chase 20f Heavy 1/4; 27 Feb Newbury Hurdle 24.3f Good To Soft 6/9; 16 Mar Ffos Las Chase 23.8f Soft 1/8
    DATA for: Official rating 128, 6 lb above field average; Trainer 43% wins (6/14), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 270-day break
- Bucksy des Epeires (hrs_29312871) | 7yo G | 158lb | OR 120 | draw 0 | jockey Murray Dodd(5) | trainer Venetia Williams (14d 2/24) | headgear - | last run 43 days | form 4U1P-7 | MARKET 9.7% | 09:00 median 9.00 | Matchbook 10.00
    comment: The risk is a patchy record, with a seventh last time out and a pulled up before that, plus 158 lb to carry.
    DATA: model 10.9% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 18 Feb Ludlow Chase 23.8f Soft 1/7; 7 Mar Sandown Chase 24.2f Soft PU/8; 29 Oct Stratford Chase 19.5f Good To Soft 7/10
    DATA for: Has won at this trip or further
    DATA against: Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Aboutdamntime (hrs_35150283) | 7yo G | 154lb | OR 116 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 1/24) | headgear tp | last run 34 days | form P12-P3 | MARKET 7.2% | 09:00 median 12.00 | Matchbook 13.50
    comment: Aboutdamntime ran third last time out, but he was pulled up two starts back and again five starts back, and his trainer is out of form at 1/24 over the last 14 days.
    DATA: model 8.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 21 Mar Kelso Chase 26.2f Good To Soft 2/6; 15 May Aintree Chase 25f Good PU/7; 7 Nov Uttoxeter Chase 24f Good 3/5
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Official rating 116, 6 lb below field average; Pulled up in 2 of its last 5 jumps runs
- Phantomofthepoints (hrs_35054789) | 8yo G | 169lb | OR 131 | draw 0 | jockey Dylan Johnston | trainer David Pipe (14d 1/17) | headgear tp | last run 20 days | form 415P-8 | MARKET 4.8% | 09:00 median 19.00 | Matchbook 20.00
    comment: Phantomofthepoints has run over today's trip and going and won four starts back, while a fresh 20-day gap suits after an eighth last time out.
    DATA: model 8.5% | style Leader (led 54% of runs) | runs in data 5 | last 3: 22 Feb Fontwell Hurdle 19.1f Heavy 5/5; 17 Apr Ayr Hurdle 21.4f Soft PU/11; 21 Nov Haydock Hurdle 24.5f Good 8/9 fig 123
    DATA for: Best recent form figure 123, 4 lb above field average; Official rating 131, 9 lb above field average; Pace: may get an uncontested lead
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Last-run finishing speed -3.5% vs that field (faded); Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs; First run over fences in our data
- In The Trenches (hrs_29227114) | 6yo G | 153lb | OR 115 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 10/32) | headgear t | last run 9 days | form 47122U | MARKET 4.2% | 09:00 median 21.00 | Matchbook 24.00
    comment: Back-to-back seconds before that, a win four starts back, experience of today's trip and going, and a trainer at 31% in the last 14 days are in his favour.
    DATA: model 5.3% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 14 Oct Wetherby Chase 19.4f Good To Firm 2/2; 13 Nov Sedgefield Hurdle 21f Good 2/3 fig 106; 2 Dec Catterick Chase 25f Good UR/4
    DATA for: Trainer 31% wins (10/32), last 14 days; Has won at this trip or further; Carries 8 lb less than average
    DATA against: Best recent form figure 106, 13 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 115, 7 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs

## 2:10 Bangor-on-Dee | race_id rac_32307257294 | Virgin Bet Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m1f77y | going Good To Soft | Turf | 11 runners | rating band 0-130 | age 4yo+
DATA pace: Strong pace - 4 habitual front-runners (Excelero, He's Bresilian, Tales of Bravery, Halftheworldaway). A contested lead should set things up for horses coming from behind.
- Kap Ouest (hrs_37807133) | 7yo G | 164lb | OR 125 | draw 0 | jockey Bryan Carver | trainer Harry Fry (14d 1/11) | headgear h | last run 280 days | form 59/21- | MARKET 18.1% | 09:00 median 4.50 | Matchbook 5.50 | CHECK (skip line 4.27)
    comment: Kap Ouest won last time out and was second two starts back, but he returns after 280 days off and carries 164 lb.
    DATA: model 11.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 23 Jan Doncaster Chase 19.1f Soft 2/4; 6 Mar Exeter Chase 17.5f Good To Soft 1/4
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Returns from a 280-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- He's Bresilian (hrs_39547718) | 6yo G | 163lb | OR 124 | draw 0 | jockey Sean Quinlan | trainer Jedd O'Keeffe (14d 0/2) | headgear - | last run 41 days | form 1213-1 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 5.90
    comment: He's Bresilian arrives in cracking form, a winner last time out and three wins in his last five starts, with experience over today's trip and going.
    DATA: model 14.2% | style Leader (led 63% of runs) | runs in data 4 | last 3: 16 Feb Carlisle Hurdle 17f Soft 1/14; 25 Mar Hexham Hurdle 16.2f Soft 3/9; 31 Oct Ayr Chase 16.5f Good To Soft 1/5 fig 123
    DATA for: Best recent form figure 123, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Billytherealbigred (hrs_37476579) | 6yo G | 168lb | OR 129 | draw 0 | jockey Kielan Woods | trainer Oliver Greenall & Josh Guerriero (14d 1/24) | headgear - | last run 650 days | form F1127/ | MARKET 12.8% | 09:00 median 6.50 | Matchbook 7.60
    comment: The main risk is a 650-day absence, with the yard out of form at 1/24.
    DATA: model 8.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 129, 8 lb above field average
    DATA against: Carries 8 lb more than average; Returns from a 650-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Sweeper System (hrs_47345284) | 6yo G | 152lb | OR 113 | draw 0 | jockey Toby Wynne | trainer Sam Allwood (14d 0/5) | headgear - | last run 18 days | form 13-511 | MARKET 11.7% | 09:00 median 7.00 | Matchbook 8.60
    DATA: model 5.1% | style Held up (led 4% of runs) | runs in data 6 | last 3: 16 Oct Uttoxeter Chase 16f Good 5/5 fig 88; 1 Nov Worcester Chase 16.5f Good To Soft 1/10 fig 105; 23 Nov Huntingdon Chase 16.5f Good 1/7 fig 115
    DATA for: Good recent finishing positions; Carries 8 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 113, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Halftheworldaway (hrs_51558171) | 5yo M | 151lb | OR 112 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 1/24) | headgear - | last run 41 days | form 3211-8 | MARKET 11.5% | 09:00 median 7.00 | Matchbook 8.80
    comment: Hard to fancy after an eighth last time out, and 41 days off the track, with a stable managing just 1 winner from 24 lately and 151 lb to carry. In her favour, she won two and three starts back and has run over today's trip and going.
    DATA: model 11.1% | style Prominent (led 43% of runs) | runs in data 4 | last 3: 25 Feb Bangor-on-Dee Hurdle 16.7f Soft 1/10; 31 Mar Bangor-on-Dee Hurdle 16.7f Good 1/7; 31 Oct Ayr Chase 20.5f Good To Soft 8/10 fig 101
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 101, 15 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 112, 9 lb below field average
- Excelero (hrs_37905770) | 6yo G | 167lb | OR 128 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 1/9) | headgear - | last run 50 days | form 1444-1 | MARKET 9.9% | 09:00 median 8.50 | Matchbook 10.00
    comment: Won last time out and has two wins in his last five starts, with a fourth two starts back among the other runs; he has run over today's trip and going before.
    DATA: model 10.5% | style Leader (led 72% of runs) | runs in data 3 | last 3: 23 Jan Warwick Chase 16.2f Good To Soft 4/5; 6 Mar Exeter Chase 17.5f Good To Soft 4/4; 22 Oct Ffos Las Chase 16f Soft 1/6 fig 127
    DATA for: Best recent form figure 127, 11 lb above field average; Official rating 128, 7 lb above field average
    DATA against: Carries 7 lb more than average; Pace: likely to be taken on for the lead
- Tales of Bravery (hrs_49577857) | 6yo G | 160lb | OR 121 | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 22/92) | headgear t | last run 41 days | form 6312-4 | MARKET 8.5% | 09:00 median 10.00 | Matchbook 11.50
    comment: Tales of Bravery has a fourth last time out, a second two starts back and a winner three starts back, and he has run over today's trip and going before.
    DATA: model 13.0% | style Leader (led 54% of runs) | runs in data 3 | last 3: 24 Jan Uttoxeter Hurdle 15.8f Soft 1/14; 26 Feb Ludlow Hurdle 15.8f Good To Soft 2/7; 31 Oct Ayr Chase 16.5f Good To Soft 4/5 fig 118
    DATA for: Trainer 24% wins (22/92), last 14 days; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Cossack Chach (hrs_28014091) | 6yo G | 155lb | OR 116 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 3/41) | headgear tp | last run 34 days | form /P-346 | MARKET 3.9% | 09:00 median 23.00 | Matchbook 25.00
    comment: Cossack Chach is winless in his last four, though a sixth last time out followed a fourth two starts back and a third three starts back, and he has run over today's trip and going before.
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 21 Jun Hexham Chase 15.6f Good 3/7; 15 Oct Perth Chase 20f Soft 4/7 fig 109; 7 Nov Aintree Chase 16f Good To Soft 6/10 fig 106
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 109, 7 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 116, 5 lb below field average
- Royal Mer (hrs_31965255) | 8yo G | 158lb | OR 119 | draw 0 | jockey Dylan Johnston | trainer David Pipe (14d 1/17) | headgear tp | last run 13 days | form 2311-3 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 30.00
    comment: Royal Mer has been in cracking form, a third last time out, and a winner two starts back and again three starts back, and he has run over today's trip and going.
    DATA: model 11.1% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 14 Feb Wincanton Chase 15.7f Heavy 1/7; 5 Mar Wincanton Chase 20.2f Good To Soft 1/5; 28 Nov Bangor-on-Dee Chase 17.5f Soft 3/9 fig 114
    DATA for: Has won at this trip or further; Good recent finishing positions
- Petit Tonnerre (hrs_26692575) | 8yo G | 161lb | OR 122 | draw 0 | jockey Richie McLernon | trainer Jonjo & A.J. O'Neill (14d 4/34) | headgear p | last run 34 days | form 6570-P | MARKET 2.8% | 09:00 median 29.00 | Matchbook 36.00
    comment: Petit Tonnerre has been out of sorts lately, pulled up last time out and without a win in his last five starts, but a 34-day break should help, and he has run over today's trip and going before.
    DATA: model 6.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 9 Apr Aintree Chase 15.8f Good To Soft 7/15; 30 Apr Punchestown Chase 16.3f Yielding 13/20; 7 Nov Aintree Chase 16f Good To Soft PU/10
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Gunsight Ridge (hrs_18715319) | 11yo G | 165lb | OR 126 | draw 0 | jockey Charlie Maggs | trainer Mike Sowersby (14d 0/3) | headgear t | last run 27 days | form 76-304 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 65.00
    DATA: model 4.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 24 May Uttoxeter Chase 20f Good 3/6; 18 Jul Market Rasen Chase 21.4f Good 10/13; 14 Nov Wetherby Chase 19.5f Good 4/5 fig 120
    DATA for: Best recent form figure 120, 4 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 3 of its last 5 runs; Aged 11, older than most of this field

## 2:45 Bangor-on-Dee | race_id rac_32307261168 | AT Green Electrical Contractors Handicap Hurdle Race
Hurdle | Class 4 | 2m145y | going Good To Soft | Turf | 10 runners | rating band 0-120 | age 3yo+
DATA pace: Even - Two likely leaders (Static, Ito Ditto). A fair, even gallop is most likely.
- Static (hrs_41263607) | 5yo G | 170lb | OR 122 | draw 0 | jockey Harry Brown(7) | trainer Donald McCain (14d 2/26) | headgear h | last run 30 days | form 10-523 | MARKET 18.7% | 09:00 median 4.50 | Matchbook 5.10 | CHECK (skip line 4.27)
    comment: Static arrives in sound recent form, third last time out and second two starts back, and he has run over today's trip.
    DATA: model 8.5% | style Leader (led 54% of runs) | runs in data 7 | last 3: 15 May Aintree Hurdle 20f Good 5/10; 16 Oct Uttoxeter Hurdle 20f Good 2/6 fig 126; 11 Nov Bangor-on-Dee Hurdle 19.5f Good 3/4 fig 117
    DATA for: Best recent form figure 126, 14 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 122, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Lancelot Allen (hrs_47952989) | 5yo G | 166lb | OR 118 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 1/9) | headgear - | last run 297 days | form 10/1- | MARKET 17.0% | 09:00 median 5.00 | Matchbook 5.40
    comment: The main risk is a 297-day absence, with 166 lb to carry.
    DATA: model 17.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 17 Feb Newbury Hurdle 16.3f Soft 1/11
    DATA for: Last-run finishing speed +6.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 297-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Eddie My Eagle (hrs_51800259) | 6yo G | 163lb | OR 115 | draw 0 | jockey Ben Jones | trainer Dan Horsford (14d 2/5) | headgear h | last run 261 days | form 42116- | MARKET 16.5% | 09:00 median 5.00 | Matchbook 5.80
    comment: Hard to fancy after 261 days off, with a sixth last time out and 163 lb to carry, though he has won twice in his last five starts, a winner two starts back, and again three starts back, and has run over today's trip.
    DATA: model 12.0% | style Held up (led 8% of runs) | runs in data 3 | last 3: 26 Jan Plumpton Hurdle 15.9f Soft 1/8; 28 Feb Newbury Hurdle 16.3f Good To Soft 1/6; 25 Mar Hexham Hurdle 16.2f Soft 6/9
    DATA for: Trainer 40% wins (2/5), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 261-day break
- Rossbridge (hrs_34859769) | 7yo G | 154lb | OR 106 | draw 0 | jockey Kielan Woods | trainer Donald McCain (14d 2/26) | headgear - | last run 32 days | form /551-3 | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.20
    comment: He has run over today's trip and had 32 days off, but 154 lb is a big ask.
    DATA: model 8.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 9 Nov Carlisle Hurdle 17f Good To Soft 3/14 fig 107
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 107, 4 lb below field average; Official rating 106, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Hurlyburly (hrs_51800427) | 5yo G | 154lb | OR 106 | draw 0 | jockey Sean Quinlan | trainer Jedd O'Keeffe (14d 0/2) | headgear - | last run 24 days | form 4623-3 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 9.60
    comment: Yet to win in his last five starts, Hurlyburly is hard to fancy, though he has been placed in three of his last four, finishing third last time out, a third two starts back and a second three starts back.
    DATA: model 7.8% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 5 Mar Haydock NH Flat 15.7f Good To Soft 2/10; 13 Apr Hexham Hurdle 16.2f Good 3/11; 17 Nov Carlisle Hurdle 17f Soft 3/10 fig 102
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 102, 10 lb below field average; Official rating 106, 9 lb below field average
- Moutarde (hrs_36824116) | 5yo G | 161lb | OR 113 | draw 0 | jockey Dylan Johnston | trainer Syd Hosie (14d 2/7) | headgear t | wind surgery | last run 29 days | form 8P52-1 | MARKET 8.7% | 09:00 median 9.00 | Matchbook 12.00
    comment: Moutarde won last time out and was second two starts back, a rise in form that suits a fresh 29-day break, and he has run over today's trip.
    DATA: model 10.3% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 9 Mar Taunton Hurdle 16.5f Good 5/10; 23 Mar Wincanton Hurdle 15.2f Good 2/5; 12 Nov Market Rasen Hurdle 16.5f Good To Soft 1/7 fig 111
    DATA for: Trainer 29% wins (2/7), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Le Yacht (hrs_48245799) | 5yo G | 166lb | OR 118 | draw 0 | jockey Richie McLernon | trainer Clive Boultbee-Brooks (14d 1/7) | headgear - | last run 272 days | form 51626- | MARKET 5.0% | 09:00 median 15.00 | Matchbook 21.00
    comment: The big risk is fitness, as he was sixth last time out and returns after 272 days off, carrying 166 lb.
    DATA: model 13.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 7 Feb Warwick Hurdle 16f Heavy 2/8; 14 Mar Uttoxeter Hurdle 19.9f Soft 6/14
    DATA against: Returns from a 272-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Sauvignon (hrs_412711565) | 5yo G | 168lb | OR 120 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 22/92) | headgear - | wind surgery | last run 621 days | form 21P4P/ | MARKET 3.7% | 09:00 median 21.00 | Matchbook 27.00
    comment: Unexposed and open to improvement, Sauvignon showed a win four starts back and a second five starts back, but he was pulled up last time out after a fourth two starts back, and returns from a 621-day absence carrying 168 lb.
    DATA: model 8.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 24% wins (22/92), last 14 days
    DATA against: Returns from a 621-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Ito Ditto (hrs_32304111) | 8yo G | 168lb | OR 120 | draw 0 | jockey James Best | trainer Nicky Martin (14d 0/0) | headgear - | last run 293 days | form P5/91- | MARKET 2.8% | 09:00 median 29.00 | Matchbook 36.00
    comment: The main risk is a 293-day absence, and 168 lb is a hefty weight to carry on return.
    DATA: model 8.4% | style Leader (led 57% of runs) | runs in data 1 | last 3: 21 Feb Chepstow Hurdle 16.1f Soft 1/9
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 293-day break; Lightly raced: 1 run in our data, so the model has little to go on; Aged 8, older than most of this field
- Tradecraft (hrs_35513520) | 7yo G | 162lb | OR 114 | draw 0 | jockey Callum Bewley | trainer James Moffatt (14d 3/5) | headgear - | last run 243 days | form P/9P3- | MARKET 2.4% | 09:00 median 34.00 | Matchbook 46.00
    comment: Tradecraft showed signs of life with a third last time out, but he has a pulled up and a ninth in the runs before that and returns after 243 days off, so fitness is a question.
    DATA: model 4.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 12 Apr Ffos Las Hurdle 20f Good To Soft 3/10
    DATA for: Trainer 60% wins (3/5), last 14 days; Last-run finishing speed +3.6% vs that field (finished strongly)
    DATA against: Returns from a 243-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 3:20 Bangor-on-Dee | race_id rac_32307263105 | Xenon Workplace "Junior" National Hunt Flat Race (GBB Race)
NH Flat | Class 4 | 2m145y | going Good To Soft | Turf | 11 runners | rating band - | age 3yo
DATA pace: Unclear - Running styles known for only 3 of 11 runners.
- Marcus Vitruvius (hrs_17396785987) | 3yo G | 156lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 0/14) | headgear - | last run - days | form - | MARKET 18.2% | 09:00 median 4.50 | Matchbook 5.10 | CHECK (skip line 4.27)
    comment: Marcus Vitruvius is a blank canvas on debut, so he is wholly unexposed with no form to judge and plenty of scope for improvement. He carries 156 lb, and he is yet to win, so he has everything to prove.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Sunshine Sheila (hrs_17395268422) | 3yo F | 156lb | OR - | draw 0 | jockey Harry Brown(7) | trainer Donald McCain (14d 2/26) | headgear - | last run 30 days | form 1 | MARKET 17.9% | 09:00 median 4.50 | Matchbook 5.30
    DATA: model 9.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 11 Nov Warwick NH Flat 16f Good 1/7 fig 107
    DATA for: Best recent form figure 107, 4 lb above field average; Last-run finishing speed +4.7% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Naxos Allen (hrs_17396787030) | 3yo G | 156lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 1/9) | headgear - | last run - days | form - | MARKET 16.4% | 09:00 median 5.00 | Matchbook 5.80
    comment: Naxos Allen is totally unexposed, with no recorded form to go on, so this gelding's debut is a step into the unknown. He carries 156 lb, and with so little known there should be plenty of room for improvement.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Folkham (hrs_17395404012) | 3yo G | 156lb | OR - | draw 0 | jockey Ben Jones | trainer Jonathan Portman (14d 0/8) | headgear - | last run 27 days | form 2 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 5.80
    comment: The risk is that he is yet to win in recent form and that top weight is a big burden.
    DATA: model 7.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Windsor NH Flat 16f Good 2/9 fig 105
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Come With Me Now (hrs_17395796180) | 3yo G | 156lb | OR - | draw 0 | jockey Bryan Carver | trainer Syd Hosie (14d 2/7) | headgear - | last run - days | form - | MARKET 8.7% | 09:00 median 9.00 | Matchbook 11.50
    comment: Unraced and unexposed, Come With Me Now makes his debut with no form to go on, so he is open to improvement. He carries 156 lb, and any market for him would rest on what he shows first time out.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 29% wins (2/7), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Cove Road (hrs_17396783901) | 3yo G | 156lb | OR - | draw 0 | jockey Kielan Woods | trainer Gary Hanmer (14d 0/10) | headgear - | last run - days | form - | MARKET 8.3% | 09:00 median 10.50 | Matchbook 11.50
    comment: Cove Road is unexposed and yet to run, so this debut offers no form to lean on, and he could well have improvement in him.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Pau Brasa (hrs_17396110123) | 3yo G | 156lb | OR - | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 0/4) | headgear - | last run - days | form - | MARKET 6.6% | 09:00 median 13.00 | Matchbook 14.50
    comment: Pau Brasa is unraced, so he is wholly unexposed and open to improvement on debut. He carries 156 lb, and with no form to go on there is plenty of scope for him to find progress.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Grandads Gift (hrs_17396784944) | 3yo G | 156lb | OR - | draw 0 | jockey Lilly Pinchin | trainer Emma-Jane Bishop (14d 2/2) | headgear h (1st time) | last run - days | form - | MARKET 2.8% | 09:00 median 34.00 | Matchbook 38.00
    comment: Grandads Gift is an unexposed debutant with no recorded form to go on, so he's open to any amount of improvement.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Night Dream (hrs_17396788073) | 3yo F | 149lb | OR - | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 3/20) | headgear h (1st time) | last run - days | form - | MARKET 2.5% | 09:00 median 29.00 | Matchbook 55.00
    comment: Unraced and so far unexposed, Night Dream makes her debut with no form to assess, leaving plenty of room for improvement.
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Noble Dab (hrs_17396789116) | 3yo G | 156lb | OR - | draw 0 | jockey Harry Kimber | trainer Sheila Lewis (14d 0/4) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 51.00 | Matchbook 110.00
    comment: Noble Dab is unexposed with no recorded form to go on, so this gelding's debut is a pure step into the unknown. He carries 156 lb and looks open to improvement, with nothing yet to say where his ceiling lies.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Lady Inca (hrs_17394607160) | 3yo F | 149lb | OR - | draw 0 | jockey Sean Houlihan | trainer Sheila Lewis (14d 0/4) | headgear - | last run 30 days | form 5 | MARKET 1.0% | 09:00 median 81.00 | Matchbook 200.00
    comment: The main risk is that she's only had the one recent run to judge her by.
    DATA: model 4.4% | style Leader (led 57% of runs) | runs in data 1 | last 3: 11 Nov Warwick NH Flat 16f Good 5/7 fig 96
    DATA against: Best recent form figure 96, 7 lb below field average; Last-run finishing speed -3.0% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
