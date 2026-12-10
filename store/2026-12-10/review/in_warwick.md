# Card review packet: Warwick, 2026-12-10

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
{"meeting": "warwick", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:55 Warwick | race_id rac_32307509104 | Smoke Vent Services Ltd Mares' Maiden Hurdle Race (Div I) (GBB Race)
Hurdle | Class 4 | 2m | going Good To Soft | Turf | 18 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Millstatt Abbey, Hey Stella). A fair, even gallop is most likely.
- Millstatt Abbey (hrs_51558150) | 5yo M | 159lb | OR - | draw 0 | jockey Jonathan Burke | trainer Harry Fry (14d 0/11) | headgear - | last run 278 days | form 2/12- | MARKET 38.8% | 09:00 median 2.10 | Matchbook 2.30
    DATA: model 11.0% | style Leader (led 57% of runs) | runs in data 1 | last 3: 7 Mar Sandown NH Flat 16f Soft 2/10
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Returns from a 278-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Sheezer Dancer (hrs_51897559) | 5yo M | 159lb | OR 112 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/94) | headgear - | last run 64 days | form /683-2 | MARKET 20.9% | 09:00 median 3.75 | Matchbook 4.40
    DATA: model 22.5% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 2 Feb Kempton Hurdle 16f Good To Soft 3/16; 7 Oct Worcester Hurdle 16f Good 2/12
    DATA for: Trainer 26% wins (24/94), last 14 days; Last-run finishing speed +6.3% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Seven Stars (hrs_50841945) | 5yo M | 159lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 0/14) | headgear - | last run 30 days | form /316-2 | MARKET 16.2% | 09:00 median 4.50 | Matchbook 6.00
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 7 Mar Hereford NH Flat 16.2f Good 1/14; 9 Apr Aintree NH Flat 16.9f Good To Soft 6/20; 10 Nov Huntingdon Hurdle 16f Good 2/7 fig 101
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Numero Ventotto (hrs_63171619) | 4yo F | 159lb | OR - | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/26) | headgear - | last run 240 days | form 1- | MARKET 8.4% | 09:00 median 8.75 | Matchbook 11.50
    DATA: model 14.3% | style Unknown | runs in data 1 | last 3: 14 Apr Market Rasen NH Flat 16.6f Good 1/8
    DATA for: Last-run finishing speed +5.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 240-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Crystalate (hrs_60722529) | 4yo F | 159lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 9/51) | headgear - | last run 27 days | form 4-223 | MARKET 6.0% | 09:00 median 12.00 | Matchbook 17.00
    DATA: model 10.7% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 11 May Southwell NH Flat 15.8f Good 2/10; 7 Oct Worcester NH Flat 16f Good 2/10; 13 Nov Southwell Hurdle 16f Good 3/7 fig 100
    DATA for: Good recent finishing positions
- Blue's Secret Gem (hrs_61842081) | 5yo M | 159lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Lucy Wadham (14d 1/3) | headgear - | last run 204 days | form 43-75 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 85.00
    DATA: model 1.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 6 Apr Fakenham NH Flat 16f Good 3/5; 4 May Fakenham Hurdle 20f Good 7/7; 20 May Warwick Hurdle 19f Good 5/8
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Returns from a 204-day break
- Jota's Gold (hrs_61110917) | 5yo M | 159lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/31) | headgear - | last run 15 days | form 8-74 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 150.00
    DATA: model 2.4% | style Held up (led 4% of runs) | runs in data 3 | last 3: 7 Feb Warwick NH Flat 16f Heavy 8/8; 31 Oct Ascot NH Flat 15.5f Good To Firm 7/9 fig 76; 25 Nov Wetherby Hurdle 16f Good 4/8 fig 91
    DATA against: Best recent form figure 91, 6 lb below field average
- Hey Stella (hrs_7000000203) | 3yo F | 144lb | OR - | draw 0 | jockey Harry Kimber | trainer Faye Bramley (14d 0/11) | headgear - | last run 13 days | form 7 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 210.00
    DATA: model 2.5% | style Leader (led 38% of runs) | runs in data 5 | last 3: 8 Sep Galway Flat 12f Soft 2/17; 20 Oct Curragh (IRE) Flat 12f Yielding 4/7 fig 59; 27 Nov Newbury Hurdle 16.5f Good To Soft 7/7
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Last-run finishing speed -6.9% vs that field (faded)
- Wait For This (hrs_59710854) | 4yo F | 159lb | OR - | draw 0 | jockey Ben Jones | trainer Emma Lavelle (14d 2/17) | headgear - | last run 278 days | form 576- | MARKET 0.9% | 09:00 median 81.00 | Matchbook 170.00
    DATA: model 5.9% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 15 Jan Ludlow NH Flat 15.8f Good To Soft 7/11; 7 Mar Hereford NH Flat 16.2f Good 6/14
    DATA for: Last-run finishing speed +6.3% vs that field (finished strongly)
    DATA against: Returns from a 278-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Island Jetaway (hrs_62393905) | 4yo F | 159lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Billy Aprahamian (14d 0/0) | headgear - | last run 15 days | form 1-28 | MARKET 0.8% | 09:00 median 95.50 | Matchbook 180.00
    DATA: model 5.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 15 May Aintree NH Flat 16.9f Good 2/14; 25 Nov Wetherby Hurdle 16f Good 8/8
    DATA against: Last-run finishing speed -6.1% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Sightforsoreeyes (hrs_17395221487) | 5yo M | 159lb | OR - | draw 0 | jockey Liam Harrison | trainer Tom George (14d 0/3) | headgear - | last run - days | form - | MARKET 0.7% | 09:00 median 81.00 | Matchbook 270.00
    DATA: model 3.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Gaelic Heather (hrs_50402611) | 5yo M | 159lb | OR - | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/18) | headgear - | last run 17 days | form 2/4-99 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 290.00
    DATA: model 1.3% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 13 Apr Hexham NH Flat 16.2f Good 4/7; 5 Nov Newbury Hurdle 16.5f Good To Soft 9/10; 23 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 9/12
    DATA against: Trainer 0 wins from 18 runs, last 14 days
- Lady Kameko (hrs_43197721) | 4yo F | 159lb | OR - | draw 0 | jockey Jack Quinlan | trainer Simon Pearce (14d 0/3) | headgear - | last run 45 days | form - | MARKET 0.6% | 09:00 median 101.00 | Matchbook 310.00
    DATA: model 3.4% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 28 Jan Kempton Flat 8f Standard To Fast 8/9; 28 Mar Southwell Flat 11.1f Standard 8/10; 26 Oct Leicester Flat 10f Soft 13/16
    DATA against: Poor recent finishing positions; First run over hurdles in our data
- Roxy Rocks (hrs_62876331) | 5yo M | 159lb | OR - | draw 0 | jockey David Noonan | trainer Chris Honour (14d 0/5) | headgear - | last run 21 days | form 43-69 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 400.00
    DATA: model 2.3% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 17 Apr Exeter NH Flat 16.7f Good 3/5; 11 Oct Chepstow NH Flat 16.1f Good To Soft 6/6; 19 Nov Warwick Hurdle 16f Soft 9/15
    DATA against: Last-run finishing speed -2.1% vs that field (faded)
- Boombox Baby (hrs_38203179) | 7yo M | 159lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 3/25) | headgear - | last run 770 days | form 419/ | MARKET 0.6% | 09:00 median 101.00 | Matchbook 290.00
    DATA: model 3.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 770-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- La Fille Friday (hrs_65190643) | 5yo M | 159lb | OR - | draw 0 | jockey Freddie Mitchell(3) | trainer Tom Gretton (14d 0/5) | headgear - | last run - days | form - | MARKET 0.6% | 09:00 median 101.00 | Matchbook 340.00
    DATA: model 3.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Crescendo Lady (hrs_63357336) | 4yo F | 159lb | OR - | draw 0 | jockey Kevin Brogan | trainer Laura Horsfall (14d 0/4) | headgear t | last run 31 days | form 5-P9 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 610.00
    DATA: model 0.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 6 Apr Fakenham NH Flat 16f Good 5/5; 22 Oct Ffos Las Hurdle 20f Soft PU/8; 9 Nov Stratford Hurdle 16.5f Good To Soft 9/12
    DATA against: Pulled up in 1 of its last 2 jumps runs
- Bonnie Lazarevic (hrs_63875413) | 4yo F | 159lb | OR - | draw 0 | jockey Finn Lambert(3) | trainer Sheila Lewis (14d 0/2) | headgear - | last run 28 days | form 7P0 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 0.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 23 May Bangor-on-Dee NH Flat 16.7f Good 7/9; 26 Oct Hereford Hurdle 16f Good To Firm PU/12; 12 Nov Hereford Hurdle 16f Good To Firm 11/12
    DATA against: Last-run finishing speed -2.0% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 2 jumps runs

## 12:25 Warwick | race_id rac_32307127515 | Smoke Vent Services Ltd Mares' Maiden Hurdle Race (Div II) (GBB Race)
Hurdle | Class 4 | 2m | going Good To Soft | Turf | 17 runners | rating band - | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Burds of A Feather, Jem's Lilly, Rose of Knocknamoe). A contested lead should set things up for horses coming from behind.
- Jem's Lilly (hrs_48886278) | 6yo M | 159lb | OR 109 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 4/27) | headgear h | last run 26 days | form /342-2 | MARKET 42.8% | 09:00 median 1.83 | Matchbook 2.12
    DATA: model 27.6% | style Leader (led 57% of runs) | runs in data 2 | last 3: 2 Feb Kempton Hurdle 16f Good To Soft 2/16; 14 Nov Windsor Hurdle 16f Good 2/14 fig 103
    DATA for: Best recent form figure 103, 10 lb above field average; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Burds of A Feather (hrs_50667274) | 5yo M | 159lb | OR - | draw 0 | jockey Freddie Mitchell(3) | trainer Max Comley (14d 0/12) | headgear t | wind surgery | last run 245 days | form /R110- | MARKET 32.7% | 09:00 median 2.44 | Matchbook 2.74
    DATA: model 9.3% | style Leader (led 57% of runs) | runs in data 2 | last 3: 20 Feb Warwick NH Flat 16f Soft 1/8; 9 Apr Aintree NH Flat 16.9f Good To Soft 12/20
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Last-run finishing speed -2.3% vs that field (faded); Returns from a 245-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: likely to be taken on for the lead
- Lady Coco (hrs_64967896) | 4yo F | 159lb | OR - | draw 0 | jockey David Bass | trainer Henry Daly (14d 2/14) | headgear - | last run 26 days | form 15 | MARKET 6.1% | 09:00 median 12.00 | Matchbook 16.00
    DATA: model 11.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 23 May Bangor-on-Dee NH Flat 16.7f Good 1/9; 14 Nov Uttoxeter NH Flat 16f Good 5/12 fig 113
    DATA for: Best recent form figure 113, 20 lb above field average; Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Fiercestone (hrs_17395624085) | 5yo M | 159lb | OR - | draw 0 | jockey Harry Cobden | trainer Emma Lavelle (14d 2/17) | headgear - | last run 21 days | form 2-16 | MARKET 5.1% | 09:00 median 12.00 | Matchbook 23.00
    DATA: model 3.2% | style Unknown | runs in data 1 | last 3: 19 Nov Warwick NH Flat 16f Soft 6/16 fig 94
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Golden Sanjida (hrs_60722543) | 4yo F | 159lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 9/51) | headgear - | last run 21 days | form 02-680 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 65.00
    DATA: model 2.3% | style Held up (led 3% of runs) | runs in data 6 | last 3: 30 Oct Uttoxeter Hurdle 16f Good 6/13 fig 92; 8 Nov Ffos Las Hurdle 16f Soft 8/11 fig 84; 19 Nov Warwick Hurdle 16f Soft 13/15
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Poor recent finishing positions
- Made For Mary (hrs_17395300755) | 4yo F | 159lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/31) | headgear - | last run 26 days | form 3 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 60.00
    DATA: model 3.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Uttoxeter Hurdle 16f Good 3/7 fig 82
    DATA against: Best recent form figure 82, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Martini Majesty (hrs_61110903) | 4yo F | 159lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 0/14) | headgear - | last run 35 days | form 10-8 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 80.00
    DATA: model 2.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 14 Feb Ascot NH Flat 15.7f Good To Soft 1/9; 9 Apr Aintree NH Flat 16.9f Good To Soft 17/20; 5 Nov Newbury Hurdle 16.5f Good To Soft 8/10
    DATA for: Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Pepper Fizz (hrs_53743515) | 3yo F | 144lb | OR - | draw 0 | jockey Lorcan Murtagh | trainer Georgina Nicholls (14d 0/8) | headgear t (1st time) | wind surgery | last run 68 days | form 6 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 5.5% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 29 Aug Chepstow Flat 10f Good To Soft 3/6; 13 Sep Bath Flat 10.2f Good To Soft 4/12; 3 Oct Fontwell Hurdle 17.7f Good 6/8
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Queens Glance (hrs_65549960) | 4yo F | 159lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Mark Rimell (14d 0/2) | headgear - | last run 97 days | form 475 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 220.00
    DATA: model 4.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 11 Jun Worcester NH Flat 16f Good 4/14; 30 Jun Stratford NH Flat 16.3f Good To Firm 7/7; 4 Sep Worcester NH Flat 16f Good 5/9
    DATA against: Returns from a 97-day break; First run over hurdles in our data
- Sparkling Water (hrs_51124234) | 5yo M | 159lb | OR - | draw 0 | jockey David Noonan | trainer Joe Tickle (14d 0/6) | headgear h | last run 23 days | form /42-19 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 220.00
    DATA: model 10.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 24 Jul Uttoxeter NH Flat 15.8f Good 1/12; 19 Aug Worcester Hurdle 16f Good 9/14; 17 Nov Southwell (AW) Flat 12f Standard 9/9
    DATA for: Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Last-run finishing speed -5.8% vs that field (faded)
- Pixie Dust (hrs_58315985) | 5yo M | 159lb | OR - | draw 0 | jockey Kielan Woods | trainer D. J. Jeffreys (14d 0/4) | headgear - | last run 21 days | form 352-0 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 260.00
    DATA: model 1.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 19 Nov Warwick Hurdle 16f Soft 14/14
    DATA against: Last-run finishing speed -5.9% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Donwell Abbey (hrs_62202112) | 4yo F | 159lb | OR - | draw 0 | jockey Jonathan Burke | trainer Hughie Morrison (14d 1/8) | headgear - | last run 232 days | form 00- | MARKET 0.8% | 09:00 median 81.00 | Matchbook 320.00
    DATA: model 3.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 18 Mar Huntingdon NH Flat 15.8f Good 12/14; 22 Apr Ludlow NH Flat 15.8f Good 12/14
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Returns from a 232-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Iconic Elsa (hrs_17393554773) | 4yo F | 159lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 5/30) | headgear - | last run 26 days | form 46 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 330.00
    DATA: model 7.9% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 10 Oct Chepstow NH Flat 16.1f Good To Soft 4/8; 14 Nov Windsor Hurdle 16f Good 6/14 fig 84
    DATA against: Best recent form figure 84, 8 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Soizick (hrs_47531582) | 6yo M | 159lb | OR - | draw 0 | jockey Richie McLernon | trainer Henry Oliver (14d 0/7) | headgear - | last run 15 days | form 5/9 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 230.00
    DATA: model 2.1% | style Unknown | runs in data 1 | last 3: 25 Nov Hereford Hurdle 16f Good 9/10
    DATA against: Last-run finishing speed -6.2% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Handfulofpromises (hrs_39431469) | 7yo M | 159lb | OR - | draw 0 | jockey Ben Poste | trainer Sheila Lewis (14d 0/2) | headgear - | last run 22 days | form 22/69 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 400.00
    DATA: model 1.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 22 Oct Ffos Las Hurdle 20f Soft 6/8 fig 92; 18 Nov Ffos Las Hurdle 20f Good To Soft 9/12
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Aged 7, older than most of this field
- She's A Driver (hrs_62326383) | 4yo F | 159lb | OR - | draw 0 | jockey James Turner(5) | trainer David Bridgwater (14d 0/0) | headgear - | last run 14 days | form 6-P6 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 310.00
    DATA: model 2.2% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 9 Mar Plumpton NH Flat 17.8f Good To Soft 6/7; 14 Nov Windsor Hurdle 16f Good PU/14; 26 Nov Taunton Hurdle 16.5f Good To Firm 6/6
    DATA against: Last-run finishing speed -7.6% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 2 jumps runs
- Rose of Knocknamoe (hrs_52897040) | 6yo M | 159lb | OR - | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 3/32) | headgear - | last run 30 days | form 267-F7 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 280.00
    DATA: model 1.7% | style Prominent (led 54% of runs) | runs in data 4 | last 3: 22 Apr Ludlow NH Flat 15.8f Good 7/14; 21 Oct Worcester Hurdle 16f Good To Soft F/9; 10 Nov Huntingdon Hurdle 16f Good 7/7 fig 80
    DATA against: Best recent form figure 80, 12 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 2 jumps runs

## 12:55 Warwick | race_id rac_32307129452 | Meister's Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m5f5y | going Good To Soft | Turf | 15 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Little Patience (hrs_17394674955) | 5yo G | 158lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/94) | headgear - | last run 32 days | form 1-1 | MARKET 45.9% | 09:00 median 1.80 | Matchbook 1.98
    DATA: model 24.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Nov Ffos Las NH Flat 16f Soft 1/9 fig 112
    DATA for: Trainer 26% wins (24/94), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Baron du Brizais (hrs_58745533) | 5yo G | 158lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 2/22) | headgear - | last run 23 days | form 12-2 | MARKET 22.4% | 09:00 median 3.50 | Matchbook 4.20
    DATA: model 16.7% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 28 Mar Uttoxeter NH Flat 15.8f Good To Soft 2/7; 17 Nov Carlisle Hurdle 20f Good To Soft 2/14 fig 108
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Musical Chairs (hrs_17395669977) | 4yo G | 158lb | OR - | draw 0 | jockey Harry Cobden | trainer Nicky Henderson (14d 3/26) | headgear - | last run 256 days | form 4- | MARKET 12.6% | 09:00 median 6.00 | Matchbook 7.80
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 256-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Longlands (hrs_63809501) | 4yo G | 158lb | OR - | draw 0 | jockey James Bowen | trainer Nicky Henderson (14d 3/26) | headgear - | last run 236 days | form 6- | MARKET 6.5% | 09:00 median 11.00 | Matchbook 16.50
    DATA: model 13.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 18 Apr Bangor-on-Dee NH Flat 16.7f Good 6/11
    DATA against: Returns from a 236-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Navy Boy (hrs_62361229) | 4yo G | 158lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Billy Aprahamian (14d 0/0) | headgear - | last run 39 days | form 5-5 | MARKET 3.9% | 09:00 median 19.00 | Matchbook 26.00
    DATA: model 3.4% | style Unknown | runs in data 2 | last 3: 11 Mar Huntingdon NH Flat 15.8f Good 5/9; 1 Nov Worcester Hurdle 16f Good To Soft 5/16 fig 115
    DATA for: Best recent form figure 115, 5 lb above field average; Last-run finishing speed +3.0% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Jack The Master (hrs_63323575) | 4yo G | 158lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Henry Daly (14d 2/14) | headgear - | last run 28 days | form 4-3 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 48.00
    DATA: model 6.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 4 Apr Huntingdon NH Flat 15.8f Good 4/8; 12 Nov Market Rasen Hurdle 20.5f Good To Soft 3/9 fig 106
    DATA against: Best recent form figure 106, 4 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Orchard County (hrs_17393046832) | 4yo G | 158lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 5/30) | headgear - | wind surgery | last run 29 days | form F-02 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 80.00
    DATA: model 7.2% | style Unknown | runs in data 2 | last 3: 10 Oct Chepstow Hurdle 19.5f Good To Soft 11/13; 11 Nov Warwick Hurdle 21f Good 2/3 fig 109
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Talktotherocks (hrs_17395265293) | 5yo G | 158lb | OR - | draw 0 | jockey Lorcan Murtagh | trainer Harry Ryall (14d 0/1) | headgear - | last run 264 days | form 33- | MARKET 0.8% | 09:00 median 81.00 | Matchbook 300.00
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 264-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Itsyourcall (hrs_17395104671) | 5yo G | 158lb | OR - | draw 0 | jockey Jonathan Burke | trainer Robert Stephens (14d 0/4) | headgear t (1st time) | wind surgery | last run 32 days | form 1-P | MARKET 0.7% | 09:00 median 101.00 | Matchbook 270.00
    DATA: model 2.9% | style Unknown | runs in data 1 | last 3: 8 Nov Ffos Las Hurdle 20f Soft PU/9
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Clemcos Revenge (hrs_52021389) | 7yo M | 151lb | OR - | draw 0 | jockey David Noonan | trainer Joe Tickle (14d 0/6) | headgear - | last run 598 days | form 5/ | MARKET 0.7% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 598-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Gone Away Madam (hrs_35416710) | 8yo M | 151lb | OR - | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/9) | headgear - | last run 971 days | form 1487/ | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 971-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 8, older than most of this field
- The Bardman (hrs_17395342475) | 4yo G | 158lb | OR - | draw 0 | jockey David Bass | trainer Charlie Longsdon (14d 6/12) | headgear - | last run 27 days | form 6 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 2.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 13 Nov Southwell NH Flat 16f Good 6/7
    DATA for: Trainer 50% wins (6/12), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Soldier In Defence (hrs_61078654) | 4yo G | 158lb | OR - | draw 0 | jockey James Best | trainer Syd Hosie (14d 2/6) | headgear - | last run 263 days | form 909- | MARKET 0.5% | 09:00 median 101.00 | Matchbook 220.00
    DATA: model 2.0% | style Held up (led 5% of runs) | runs in data 3 | last 3: 2 Feb Kempton NH Flat 16f Good To Soft 9/14; 22 Feb Hereford NH Flat 16.2f Soft 10/10; 22 Mar Exeter Hurdle 16.7f Good 9/9
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Last-run finishing speed -5.3% vs that field (faded); Poor recent finishing positions; Returns from a 263-day break; Pace: steady gallop likely, hard to come from off the pace
- Barascaria Ten (hrs_58963352) | 5yo G | 158lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/31) | headgear t (1st time) | last run 36 days | form 6-40 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 460.00
    DATA: model 2.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 21 Feb Chepstow NH Flat 16.1f Soft 6/8; 9 May Warwick NH Flat 16f Good 4/5; 4 Nov Chepstow Hurdle 19.5f Good To Soft 13/14
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -21.1% vs that field (faded)
- Georgie Simmons (hrs_17394673912) | 6yo G | 158lb | OR - | draw 0 | jockey Lee Edwards | trainer Simon Edwards (14d 0/1) | headgear - | last run 12 days | form 6/57 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 240.00
    DATA: model 0.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 3 Nov Warwick Hurdle 19f Good 5/6; 28 Nov Bangor-on-Dee Hurdle 19.5f Good To Soft 7/10
    DATA against: Last-run finishing speed -5.2% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 1:25 Warwick | race_id rac_32307131389 | Royal Ascot 2027 On Sale At eventmasters.co.uk Novices' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m54y | going Good To Soft | Turf | 8 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - Ionian is the only habitual front-runner and may be allowed an easy lead.
- Tap Tap Shamie (hrs_41052235) | 6yo G | 168lb | OR 120 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 9/51) | headgear h | last run 32 days | form 22-142 | MARKET 18.0% | 09:00 median 5.00 | Matchbook 5.30 | CHECK (skip line 4.75)
    comment: Tap Tap Shamie has been in the frame in four of his last five starts, including a second last time out and a win three starts back, and he has run over today's trip and going before.
    DATA: model 26.1% | style Midfield (led 8% of runs) | runs in data 5 | last 3: 9 May Hexham Hurdle 16.2f Good To Soft 1/6; 15 Oct Perth Hurdle 16f Soft 4/9 fig 120; 8 Nov Ffos Las Hurdle 16f Soft 2/11 fig 117
    DATA for: Best recent form figure 120, 10 lb above field average; Official rating 120, 6 lb above field average; Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 8 lb more than average; First run over fences in our data
- Minella Marathon (hrs_51341388) | 5yo G | 166lb | OR 118 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/94) | headgear - | wind surgery | last run 56 days | form /176-2 | MARKET 17.9% | 09:00 median 4.50 | Matchbook 5.80
    comment: Minella Marathon was second last time out and has a win four starts back, so he arrives in a solid vein and has run on today's going before, with a trainer firing at 26% over the last fortnight. The main risk is a 56-day absence, and he carries 166 lb.
    DATA: model 10.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 17 Jan Ascot Hurdle 21.7f Soft 6/8; 15 Oct Perth Chase 20f Soft 2/8 fig 116
    DATA for: Best recent form figure 116, 6 lb above field average; Trainer 26% wins (24/94), last 14 days
    DATA against: Carries 6 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Ionian (hrs_51558199) | 5yo G | 161lb | OR 113 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/26) | headgear - | wind surgery | last run 24 days | form 2437-3 | MARKET 16.9% | 09:00 median 5.00 | Matchbook 5.90
    comment: Ionian was third last time out and has been in the frame in three of his last five, yet he is winless in that spell, and a seventh two starts back shows his consistency can wobble.
    DATA: model 10.0% | style Leader (led 72% of runs) | runs in data 5 | last 3: 8 Mar Warwick Hurdle 16f Good To Soft 3/10; 30 Apr Punchestown Hurdle 16.4f Yielding 7/11; 16 Nov Plumpton Chase 17f Good 3/6 fig 114
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
- Soldier's Leap (hrs_41346634) | 6yo G | 157lb | OR 109 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/18) | headgear t | wind surgery | last run 29 days | form 5522-2 | MARKET 15.3% | 09:00 median 6.00 | Matchbook 6.20
    comment: Soldier's Leap is yet to win in his last five starts, though three straight seconds, the latest last time out 29 days ago, show he is consistent.
    DATA: model 14.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 28 Mar Stratford Hurdle 18.7f Good 2/9; 23 Apr Perth Hurdle 20.2f Good 2/9; 11 Nov Warwick Chase 16f Good 2/4 fig 108
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 18 runs, last 14 days
- Legal Weapon (hrs_47098821) | 6yo G | 158lb | OR 110 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 2/22) | headgear p (1st time) | last run 26 days | form 440-F3 | MARKET 11.3% | 09:00 median 7.50 | Matchbook 9.00
    comment: The main risk is 158 lb, a hefty burden for a gelding yet to win in his last five.
    DATA: model 6.4% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 25 Apr Sandown Hurdle 16f Good 13/15; 28 Oct Huntingdon Chase 20f Good F/9; 14 Nov Windsor Chase 20f Good 3/5 fig 108
    DATA for: First-time headgear
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Modus Operendi (hrs_17389106378) | 4yo G | 157lb | OR 115 | draw 0 | jockey James Bowen | trainer Deborah Cole (14d 1/1) | headgear ht | last run 50 days | form F2-212 | MARKET 10.2% | 09:00 median 8.50 | Matchbook 9.80
    comment: Modus Operendi arrives in fine heart, second last time out and a winner two starts back, with a runner-up effort three and four starts back too, and he has run over today's trip and going.
    DATA: model 11.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Oct Worcester Chase 16.5f Good To Soft 2/9 fig 111
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Across Earth (hrs_37446871) | 5yo G | 165lb | OR 117 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 7/31) | headgear - | last run 186 days | form 12326- | MARKET 7.0% | 09:00 median 13.00 | Matchbook 14.00
    comment: Across Earth was second and third in two of his three starts before a sixth last time out, and he has run over today's trip and going before.
    DATA: model 12.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 15 Apr Haydock Hurdle 15.7f Good 2/7; 25 Apr Sandown Hurdle 19.8f Good 6/10; 7 Jun Goodwood Flat 16f Soft 3/6
    DATA for: Trainer 23% wins (7/31), last 14 days; Good recent finishing positions
    DATA against: Returns from a 186-day break; First run over fences in our data
- Word For Word (hrs_54178488) | 4yo G | 149lb | OR 107 | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 3/25) | headgear ht | wind surgery | last run 34 days | form 15-9 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 30.00
    comment: Word For Word is hard to fancy after a ninth last time out and a fifth two starts back, with his win now three starts back, and he has been off 34 days.
    DATA: model 9.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 28 Feb Kelso Hurdle 16.2f Good To Soft 1/7; 2 Apr Kelso Hurdle 16.2f Good 5/10; 6 Nov Aintree Hurdle 17f Good To Soft 9/10 fig 95
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Best recent form figure 95, 15 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 107, 7 lb below field average; Last-run finishing speed -2.3% vs that field (faded); First run over fences in our data

## 1:55 Warwick | race_id rac_32307133326 | eventmasters.co.uk Lady Godiva Mares' Novices' Steeple Chase (Listed Race) (GBB Race)
Chase | Class 1 | 2m4f | going Good To Soft | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Lau And Shaz, Mighty Fleur, Onefournine). A contested lead should set things up for horses coming from behind.
- Miss Wood (hrs_41324717) | 5yo M | 154lb | OR 133 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/22) | headgear t (1st time) | wind surgery | last run 198 days | form 438-63 | MARKET 23.7% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    DATA: model 11.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 133, 7 lb above field average; Trainer 23% wins (5/22), last 14 days; First-time headgear
    DATA against: Returns from a 198-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Onefournine (hrs_40493908) | 6yo M | 154lb | OR 126 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/31) | headgear - | last run 29 days | form 201-12 | MARKET 19.5% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 21.5% | style Leader (led 23% of runs) | runs in data 5 | last 3: 14 Apr Newton Abbot Hurdle 21.6f Good 1/10; 10 Oct Chepstow Hurdle 19.5f Good To Soft 1/9; 11 Nov Bangor-on-Dee Chase 17.5f Good 2/8 fig 132
    DATA for: Best recent form figure 132, 6 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Dream Shadow (hrs_35243502) | 7yo M | 154lb | OR 127 | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 3/32) | headgear p (1st time) | last run 31 days | form 421-32 | MARKET 18.4% | 09:00 median 4.75 | Matchbook 5.40
    DATA: model 9.7% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 15 Apr Haydock Hurdle 21.2f Good 1/8; 15 Oct Perth Chase 16f Soft 3/4; 9 Nov Stratford Chase 21f Good To Soft 2/6 fig 123
    DATA for: Has won at this trip or further; Good recent finishing positions; First-time headgear
- Getawhisky (hrs_45887688) | 6yo M | 157lb | OR 128 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/94) | headgear p | last run 29 days | form 145-21 | MARKET 16.1% | 09:00 median 5.50 | Matchbook 6.00
    DATA: model 17.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 21 Mar Newbury Hurdle 20.5f Good To Soft 5/15; 16 Oct Uttoxeter Chase 16f Good 2/3 fig 120; 11 Nov Bangor-on-Dee Chase 17.5f Good 1/8 fig 132
    DATA for: Best recent form figure 132, 6 lb above field average; Trainer 26% wins (24/94), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly); Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Sunset Marquesa (hrs_37659034) | 7yo M | 154lb | OR 126 | draw 0 | jockey Harry Cobden | trainer Joe Tizzard (14d 4/21) | headgear t | last run 29 days | form 43F2-6 | MARKET 10.3% | 09:00 median 8.50 | Matchbook 9.60
    DATA: model 9.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 12 Mar Cheltenham Hurdle 20.3f Good F/7; 21 Mar Kelso Hurdle 24.5f Good To Soft 2/9; 11 Nov Bangor-on-Dee Chase 17.5f Good 6/8 fig 120
    DATA against: Best recent form figure 120, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Mighty Fleur (hrs_40959219) | 6yo M | 154lb | OR 124 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 1/20) | headgear p | last run 29 days | form -11113 | MARKET 9.3% | 09:00 median 9.00 | Matchbook 11.00
    DATA: model 20.3% | style Leader (led 43% of runs) | runs in data 7 | last 3: 13 Jun Uttoxeter Chase 20f Good 1/6; 12 Oct Worcester Chase 20f Good To Soft 1/7; 11 Nov Bangor-on-Dee Chase 17.5f Good 3/8 fig 130
    DATA for: Best recent form figure 130, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: likely to be taken on for the lead
- Lau And Shaz (hrs_40553835) | 6yo M | 154lb | OR 119 | draw 0 | jockey Ben Jones | trainer Kayley Woollacott (14d 0/6) | headgear - | last run 26 days | form 1F13-3 | MARKET 2.6% | 09:00 median 34.00 | Matchbook 38.00
    DATA: model 10.0% | style Leader (led 83% of runs) | runs in data 4 | last 3: 11 Feb Hereford Hurdle 16.2f Heavy 1/13; 9 Apr Taunton Hurdle 16.5f Good 3/7; 14 Nov Uttoxeter Chase 16f Good 3/4 fig 117
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 117, 9 lb below field average; Official rating 119, 7 lb below field average; Fell or unseated in 1 of its last 4 jumps runs; Pace: likely to be taken on for the lead

## 2:25 Warwick | race_id rac_32307135263 | Larkshill Engineering Ltd Handicap Hurdle Race
Hurdle | Class 4 | 2m5f5y | going Good To Soft | Turf | 14 runners | rating band 0-120 | age 3yo+
DATA pace: Lone leader - Sir Hobnob is the only habitual front-runner and may be allowed an easy lead.
- Leo Wood (hrs_51800091) | 5yo G | 161lb | OR 113 | draw 0 | jockey Ciaran Gethings | trainer Kim Bailey & Mat Nicholls (14d 2/14) | headgear - | last run 277 days | form 3/44- | MARKET 23.1% | 09:00 median 3.50 | Matchbook 3.95 | CHECK (skip line 3.32)
    comment: Leo Wood has been consistent, with a fourth last time out, another fourth two starts back and a third three starts back, though he is yet to win in that run and returns after 277 days off.
    DATA: model 8.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 18 Feb Ludlow Hurdle 15.8f Soft 4/12; 8 Mar Warwick Hurdle 16f Good To Soft 4/10
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Returns from a 277-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Blue Run (hrs_59116792) | 6yo G | 167lb | OR 119 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/26) | headgear - | last run 295 days | form 71- | MARKET 15.6% | 09:00 median 5.00 | Matchbook 6.00
    comment: He has run over today's trip and going, yet a long absence makes him hard to fancy.
    DATA: model 14.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 18 Feb Southwell Hurdle 20.4f Soft 1/13
    DATA for: Official rating 119, 7 lb above field average; Last-run finishing speed +5.1% vs that field (finished strongly)
    DATA against: Carries 7 lb more than average; Returns from a 295-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Karma Police (hrs_39431630) | 6yo G | 156lb | OR 108 | draw 0 | jockey Ben Sutton(5) | trainer Olly Murphy (14d 9/51) | headgear - | last run 264 days | form 36324- | MARKET 11.0% | 09:00 median 7.00 | Matchbook 8.80
    comment: Fourth last time out, with a second two starts back and a third three starts back, he has been in the frame without a win in his last five, and he has run over today's trip and going.
    DATA: model 10.8% | style Held up (led 4% of runs) | runs in data 4 | last 3: 30 Jan Ffos Las Hurdle 20f Heavy 3/8; 27 Feb Newbury Hurdle 20.5f Good To Soft 2/13; 21 Mar Bangor-on-Dee Hurdle 23.1f Good 4/6
    DATA for: Good recent finishing positions
    DATA against: Returns from a 264-day break; Race comments mention jumping mistakes in 2 of its last 4 runs
- Firestream (hrs_24568803) | 9yo G | 167lb | OR 119 | draw 0 | jockey Gavin Sheehan | trainer Chester Williams (14d 1/4) | headgear - | last run 12 days | form P56-67 | MARKET 10.1% | 09:00 median 8.00 | Matchbook 9.20
    comment: Fit after just 12 days off, Firestream has run over today's trip and on this going, and he has completed in each of his last four starts since being pulled up five back, finishing fifth, sixth, sixth and seventh.
    DATA: model 7.2% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 15 Apr Haydock Hurdle 24.3f Good 6/10; 5 Nov Newbury Hurdle 24.5f Good To Soft 6/16 fig 120; 28 Nov Newbury Hurdle 20.5f Good To Soft 7/17 fig 108
    DATA for: Best recent form figure 120, 11 lb above field average; Official rating 119, 7 lb above field average
    DATA against: Poor recent finishing positions; Carries 7 lb more than average; Pulled up in 1 of its last 5 jumps runs; Aged 9, older than most of this field
- Lovely Gino (hrs_50590127) | 5yo G | 163lb | OR 115 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 2/22) | headgear - | last run 27 days | form 2FFP-9 | MARKET 9.3% | 09:00 median 8.50 | Matchbook 10.00
    comment: Lovely Gino is winless in his last five, with a ninth last time out following a pulled up and two falls, though a second five starts back shows he has ability, and he has run over today's trip.
    DATA: model 8.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 29 Mar Ascot Hurdle 21.7f Good PU/9; 13 Nov Cheltenham Hurdle 21f Good 9/18 fig 112
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Sir Hobnob (hrs_49389193) | 5yo G | 163lb | OR 115 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Nigel & Willy Twiston-Davies (14d 5/30) | headgear - | last run 41 days | form 5261-6 | MARKET 8.5% | 09:00 median 9.50 | Matchbook 11.00
    comment: The risk is a sixth last time out and a 41-day break, with 163 lb to carry.
    DATA: model 9.2% | style Leader (led 38% of runs) | runs in data 3 | last 3: 14 Jan Newbury Hurdle 16.3f Good To Soft 6/11; 18 Feb Ludlow Hurdle 15.8f Soft 1/8; 30 Oct Uttoxeter Hurdle 20f Good 6/15 fig 113
    DATA for: Best recent form figure 113, 4 lb above field average; Pace: may get an uncontested lead
- At Mangan Bridge (hrs_47621056) | 8yo G | 155lb | OR 107 | draw 0 | jockey Sean Bowen | trainer Stuart Edmunds (14d 1/8) | headgear t | last run 16 days | form 511-05 | MARKET 6.1% | 09:00 median 12.00 | Matchbook 16.50
    comment: At Mangan Bridge was fifth last time out and unplaced the run before, a drop-off after back-to-back wins, which makes him hard to fancy off 155 lb.
    DATA: model 5.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 30 Oct Uttoxeter Hurdle 20f Good 12/15; 24 Nov Southwell Hurdle 20.5f Good 5/15 fig 99
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 99, 10 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 107, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Mostly Sunny (hrs_29736420) | 7yo G | 161lb | OR 113 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/94) | headgear p | last run 44 days | form 434-08 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 38.00
    comment: Mostly Sunny has run over today's trip and on the going before, and a third and two fourths in his last five starts show he's competitive, while the yard is flying at 26% over the last fortnight.
    DATA: model 3.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 9 Oct Chepstow Hurdle 19.5f Good To Soft 13/15; 27 Oct Bangor-on-Dee Hurdle 23f Good 8/9
    DATA for: Trainer 26% wins (24/94), last 14 days
    DATA against: Last-run finishing speed -4.6% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Super Saint (hrs_34788887) | 7yo G | 150lb | OR 102 | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 7/31) | headgear p | last run 617 days | form P9314/ | MARKET 2.9% | 09:00 median 23.00 | Matchbook 42.00
    comment: Fourth last time out, and a winner two starts back, but Super Saint returns after 617 days off and carries 150 lb, which makes him hard to fancy.
    DATA: model 4.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 23% wins (7/31), last 14 days; Carries 10 lb less than average
    DATA against: Official rating 102, 10 lb below field average; Returns from a 617-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Fresh Speculation (hrs_35335741) | 8yo G | 168lb | OR 120 | draw 0 | jockey David Bass | trainer Henry Daly (14d 2/14) | headgear - | last run 293 days | form /6112- | MARKET 2.7% | 09:00 median 26.00 | Matchbook 42.00
    comment: Fresh Speculation arrives in cracking recent form, a second last time out and a winner two and three starts back, and has run over today's trip and going, but 293 days off and 168 lb on his back temper the enthusiasm for a midfield-rated sort.
    DATA: model 11.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 8 Jan Ffos Las Hurdle 20f Heavy 1/10; 20 Feb Ffos Las Hurdle 20f Heavy 2/6
    DATA for: Official rating 120, 8 lb above field average; Good recent finishing positions
    DATA against: Carries 8 lb more than average; Returns from a 293-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Sign Again (hrs_41052431) | 6yo G | 161lb | OR 113 | draw 0 | jockey Jonathan Burke | trainer Charlie Longsdon (14d 6/12) | headgear tp | last run 20 days | form 63U-P4 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 48.00
    comment: Fourth last time out and fresh enough after 20 days, Sign Again has run over today's trip and going, but he's winless in his last five and was pulled up and unseated in the two runs before that. Carrying 161 lb off 113 is a stiff ask.
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 27 Feb Doncaster Chase 19.1f Good To Soft UR/4; 27 Oct Bangor-on-Dee Chase 20.5f Good To Soft PU/13; 20 Nov Catterick Chase 19f Good 4/6 fig 99
    DATA for: Trainer 50% wins (6/12), last 14 days
    DATA against: Best recent form figure 99, 10 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs; First run over hurdles in our data
- Hot Goddess (hrs_39507860) | 6yo M | 154lb | OR 106 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 0/8) | headgear - | last run 44 days | form /352-8 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 55.00
    comment: Winless in her last four, Hot Goddess was eighth last time out after a second two starts back, and a 44-day break leaves her short of obvious fitness pointers.
    DATA: model 5.8% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 8 Jan Ffos Las Hurdle 20f Heavy 5/10; 31 Jan Sandown Hurdle 19.8f Soft 2/5; 27 Oct Bangor-on-Dee Hurdle 19.5f Good 8/10
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 106, 6 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -6.6% vs that field (faded)
- Golden Maverick (hrs_30567810) | 6yo G | 162lb | OR 114 | draw 0 | jockey David Noonan | trainer Mitchell Hunt & Tim Vaughan (14d 0/5) | headgear v | last run 61 days | form F/5-26 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 4.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 24 Jul Uttoxeter Hurdle 19.9f Good 2/10; 10 Oct Chepstow Hurdle 23.6f Good To Soft 7/17
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Theabsolutegov'nor (hrs_51434376) | 5yo G | 153lb | OR 105 | draw 0 | jockey Lee Edwards | trainer Sarah-Jayne Davies (14d 0/4) | headgear - | last run 249 days | form 8088- | MARKET 1.1% | 09:00 median 51.00 | Matchbook 190.00
    comment: Theabsolutegov'nor is hard to fancy: he finished eighth last time out, eighth two starts back and eighth four starts back, is winless in his last four, and returns after 249 days off.
    DATA: model 2.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Mar Navan Hurdle 16f Soft To Heavy 8/23; 5 Apr Fairyhouse Hurdle 16.5f Yielding To Soft 8/25
    DATA for: Last-run finishing speed +6.9% vs that field (finished strongly); Carries 7 lb less than average
    DATA against: Official rating 105, 7 lb below field average; Returns from a 249-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 2:55 Warwick | race_id rac_32307137200 | Chase Away The Chill With Alpha Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 3m | going Good To Soft | Turf | 14 runners | rating band 0-110 | age 4yo+
DATA pace: Even - Two likely leaders (The Grey Man, Onehundredneighty). A fair, even gallop is most likely.
- Gustoso (hrs_35388990) | 7yo G | 156lb | OR 98 | draw 0 | jockey Sam Twiston-Davies | trainer Henry Daly (14d 2/14) | headgear v (1st time) | last run 22 days | form 2/6-73 | MARKET 14.1% | 09:00 median 5.50 | Matchbook 6.80 | CHECK (skip line 5.22)
    comment: The risk is the 156 lb burden, and he's yet to win in his last four starts.
    DATA: model 5.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 Oct Wetherby Hurdle 24f Good To Firm 7/8; 18 Nov Ffos Las Chase 24f Good To Soft 3/15 fig 95
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- Onehundredneighty (hrs_41814171) | 6yo G | 156lb | OR 98 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 2/22) | headgear - | last run 15 days | form -42124 | MARKET 13.3% | 09:00 median 6.00 | Matchbook 7.00
    comment: Onehundredneighty has been in the frame lately, with a fourth last time out, a second two starts back and a win three starts back, and he is fresh enough after 15 days.
    DATA: model 13.7% | style Leader (led 29% of runs) | runs in data 7 | last 3: 25 Sep Worcester Chase 16.5f Good 1/9; 12 Oct Worcester Chase 20f Good 2/9; 25 Nov Hereford Chase 16f Good 4/6 fig 92
    DATA for: Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs
- Chemoulin (hrs_59150651) | 6yo G | 164lb | OR 106 | draw 0 | jockey Jonathan Burke | trainer Charlie Longsdon (14d 6/12) | headgear t | last run 28 days | form 5414-5 | MARKET 13.3% | 09:00 median 6.00 | Matchbook 7.00
    DATA: model 10.8% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 5 Mar Haydock Hurdle 21.2f Good To Soft 1/8; 31 Mar Newcastle Hurdle 22f Good To Soft 4/8; 12 Nov Market Rasen Chase 24f Good To Soft 5/6 fig 99
    DATA for: Best recent form figure 99, 5 lb above field average; Official rating 106, 7 lb above field average; Trainer 50% wins (6/12), last 14 days
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 7 lb more than average
- Girls Best Friend (hrs_34253639) | 7yo G | 154lb | OR 96 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/23) | headgear - | last run 250 days | form 1252F- | MARKET 10.2% | 09:00 median 8.50 | Matchbook 8.80
    comment: Girls Best Friend fell last time out and returns from a long 250-day absence, but he was second two starts back and a winner five starts back, and he has run over today's trip and going.
    DATA: model 7.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 30 Jan Ffos Las Chase 23.8f Heavy 5/7; 17 Mar Exeter Chase 24.2f Good To Soft 2/11; 4 Apr Carlisle Chase 24.5f Good F/7
    DATA against: Returns from a 250-day break; Fell or unseated in 1 of its last 3 jumps runs
- Vanderflier (hrs_41052144) | 6yo G | 164lb | OR 106 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/31) | headgear b (1st time) | last run 20 days | form /554-5 | MARKET 8.1% | 09:00 median 9.00 | Matchbook 13.00
    comment: Vanderflier has finished fifth, fourth, fifth, fifth in his last four starts, so he is yet to win in that run, though he is consistent and fresh enough after 20 days off.
    DATA: model 5.9% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 15 Mar Chepstow Hurdle 23.6f Soft 5/7; 23 Apr Warwick Hurdle 19f Good 4/10; 20 Nov Chepstow Chase 23.5f Good 5/11
    DATA for: Official rating 106, 7 lb above field average; First-time headgear
    DATA against: Carries 7 lb more than average
- Thruthelookinglass (hrs_27846560) | 9yo G | 166lb | OR 108 | draw 0 | jockey David Bass | trainer Kim Bailey & Mat Nicholls (14d 2/14) | headgear - | last run 294 days | form /3423- | MARKET 7.8% | 09:00 median 9.50 | Matchbook 13.50
    comment: Thruthelookinglass has been in the frame in three of his last four starts, third last time out and second two starts back, and has run over today's trip and going before.
    DATA: model 10.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 19 Jan Lingfield Chase 23.5f Soft 2/8; 19 Feb Huntingdon Chase 23.6f Heavy 3/5
    DATA for: Official rating 108, 9 lb above field average; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Returns from a 294-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Le Soleil Reve (hrs_48112162) | 5yo G | 163lb | OR 105 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 1/8) | headgear - | last run 39 days | form 220-68 | MARKET 7.0% | 09:00 median 11.00 | Matchbook 14.50
    comment: The risk is a sixth and an eighth in his last two runs, and 163 lb after 39 days off.
    DATA: model 4.0% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 25 Feb Wincanton Hurdle 19.8f Good To Soft 10/15; 7 Oct Worcester Chase 20f Good 6/6; 1 Nov Worcester Chase 20f Good To Soft 8/15 fig 100
    DATA for: Best recent form figure 100, 6 lb above field average; Official rating 105, 6 lb above field average
    DATA against: Poor recent finishing positions; Carries 6 lb more than average
- Saint Bath (hrs_37081303) | 7yo G | 168lb | OR 110 | draw 0 | jockey Harry Kimber | trainer Chester Williams (14d 1/4) | headgear - | last run 274 days | form 88271- | MARKET 6.6% | 09:00 median 13.00 | Matchbook 11.50
    comment: Unexposed and returning from 274 days off, Saint Bath won last time out, with a seventh two starts back and a second three starts back before that, so there may be more to come. He carries 168 lb, with the long absence the obvious question.
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 110, 11 lb above field average
    DATA against: Carries 11 lb more than average; Returns from a 274-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Yes And Yes (hrs_28400260) | 9yo G | 146lb | OR 88 | draw 0 | jockey Lee Edwards | trainer Belinda Clarke (14d 0/0) | headgear - | last run 57 days | form 51-1P4 | MARKET 4.7% | 09:00 median 16.00 | Matchbook 21.00
    comment: Fourth last time out, but he was pulled up two starts back and has been off 57 days, which makes him hard to fancy at 146 lb.
    DATA: model 5.2% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 20 May Warwick Chase 25.5f Good 1/7; 20 Aug Stratford Chase 27.5f Good To Firm PU/6; 14 Oct Ffos Las Chase 28f Soft 4/7 fig 83
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Best recent form figure 83, 11 lb below field average; Official rating 88, 11 lb below field average; Pulled up in 1 of its last 5 jumps runs
- The Magus (hrs_47868989) | 6yo G | 155lb | OR 97 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 0/30) | headgear - | last run 37 days | form 62F-P2 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 22.00
    comment: The Magus bounced back with a second last time out after a pulled up and a fall, and he has run over today's trip and going, but he is yet to win in his last five starts and his yard is 0/30 over the last 14 days.
    DATA: model 4.4% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 12 Apr Ffos Las Chase 23.8f Good To Soft F/7; 14 Oct Ffos Las Chase 23.8f Good To Soft PU/10; 3 Nov Warwick Chase 25.5f Good 2/3 fig 94
    DATA against: Trainer 0 wins from 30 runs, last 14 days; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Jongleur d'Etoiles (hrs_35416801) | 7yo G | 165lb | OR 107 | draw 0 | jockey Harry Cobden | trainer Neil Mulholland (14d 3/40) | headgear tp | last run 20 days | form P2-818 | MARKET 4.2% | 09:00 median 17.00 | Matchbook 24.00
    comment: Last seen finishing eighth, he won two starts back and was second four runs ago, but the form is patchy with a pulled up in the mix.
    DATA: model 11.5% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 6 Jun Worcester Chase 23f Good 8/11; 24 Jul Uttoxeter Chase 24f Good 1/14; 20 Nov Chepstow Chase 23.5f Good 8/11
    DATA for: Official rating 107, 8 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -4.7% vs that field (faded); Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- The Grey Man (hrs_35389004) | 7yo G | 162lb | OR 104 | draw 0 | jockey James Best | trainer Harriet Dickin (14d 1/6) | headgear - | last run 49 days | form P11P-4 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 28.00
    comment: The Grey Man was a fourth last time out, and he has won twice in his last five starts, though two pulled-up efforts in that spell and a 49-day break temper the case.
    DATA: model 7.0% | style Leader (led 23% of runs) | runs in data 7 | last 3: 17 Mar Wetherby Chase 24.2f Good To Soft 1/4; 15 Apr Haydock Chase 28.4f Good PU/11; 22 Oct Ffos Las Chase 19.5f Soft 4/9 fig 97
    DATA for: Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- John W Creasy (hrs_29523158) | 8yo G | 142lb | OR 82 | draw 0 | jockey David Noonan | trainer Chris Honour (14d 0/5) | headgear - | last run 204 days | form 5PP5-F | MARKET 1.4% | 09:00 median 51.00 | Matchbook 95.00
    comment: John W Creasy is winless in his last five, having fallen last time out after a fifth two starts back, and he returns from 204 days off, so he is hard to fancy.
    DATA: model 3.5% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 24 Feb Leicester Chase 22.7f Soft PU/7; 21 Apr Ffos Las Chase 23.8f Good 5/9; 20 May Warwick Chase 25.5f Good F/7
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 82, 17 lb below field average; Returns from a 204-day break; Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 2 of its last 4 jumps runs
- Nine Nine Nine (hrs_24115364) | 9yo G | 142lb | OR 82 | draw 0 | jockey Tabitha Worsley | trainer Sarah-Jayne Davies (14d 0/4) | headgear p | last run 254 days | form 72426- | MARKET 1.1% | 09:00 median 51.00 | Matchbook 140.00
    comment: Winless in his last five, Nine Nine Nine was only sixth last time out after a second two starts back, and he returns from 254 days off under 142 lb.
    DATA: model 4.4% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 24 Feb Leicester Chase 22.7f Soft 4/7; 14 Mar Uttoxeter Chase 20f Soft 2/5; 31 Mar Bangor-on-Dee Chase 24.1f Good 6/10
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 82, 17 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Returns from a 254-day break

## 3:25 Warwick | race_id rac_32307139137 | Merry Christmas From All At Eventmasters National Hunt Flat Race (Conditional And Amateur Jockeys' Race) (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m | going Good To Soft | Turf | 15 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 3 of 15 runners.
- Iceman Harry (hrs_17394653052) | 4yo G | 156lb | OR - | draw 0 | jockey Mr Hugo Hunt(7) | trainer Harry Fry (14d 0/11) | headgear - | last run 41 days | form 2 | MARKET 20.4% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    DATA: model 8.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 30 Oct Uttoxeter NH Flat 16f Good 2/8 fig 120
    DATA for: Best recent form figure 120, 13 lb above field average; Last-run finishing speed +7.8% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Magimax (hrs_17394947178) | 4yo G | 156lb | OR - | draw 0 | jockey Cameron Johnstone-Baker(7) | trainer Emma Lavelle (14d 2/17) | headgear - | last run 36 days | form 2-3 | MARKET 15.5% | 09:00 median 5.00 | Matchbook 5.90
    comment: The main risk is that he is yet to win in that spell and has had 36 days off.
    DATA: model 12.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow NH Flat 16f Good To Soft 3/13 fig 100
    DATA for: Last-run finishing speed +9.5% vs that field (finished strongly)
    DATA against: Best recent form figure 100, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Highstool Jury (hrs_17395686665) | 4yo G | 156lb | OR - | draw 0 | jockey Harry Atkins(5) | trainer Dan Skelton (14d 24/94) | headgear - | last run - days | form - | MARKET 14.5% | 09:00 median 5.50 | Matchbook 6.40
    comment: Unexposed debutant with no form to go on, so he's open to improvement, and he carries 156 lb for a yard in cracking nick, with 24 of 94 runners successful in the last 14 days (26%).
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 26% wins (24/94), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Milford Road (hrs_17396740095) | 4yo G | 156lb | OR - | draw 0 | jockey Fern O'Brien(5) | trainer Fergal O'Brien (14d 3/32) | headgear - | last run 249 days | form 1- | MARKET 9.9% | 09:00 median 8.00 | Matchbook 9.00
    comment: Milford Road won last time out, his only recent start, but returns after 249 days off and carries 156 lb. He looks unexposed with scope to improve, though the lengthy break leaves fitness an open question.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 249-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Drumlee Jet (hrs_17396734880) | 4yo G | 156lb | OR - | draw 0 | jockey Freddie Keighley(5) | trainer Paul Nicholls (14d 7/31) | headgear - | last run 221 days | form 1- | MARKET 9.9% | 09:00 median 7.00 | Matchbook 11.00
    comment: Unexposed gelding who won his only recent start, though he returns after 221 days off, so fitness is the question. Carrying 156 lb, he looks open to improvement on the limited form shown.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 23% wins (7/31), last 14 days
    DATA against: Returns from a 221-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Dewk (hrs_17395974533) | 4yo C | 156lb | OR - | draw 0 | jockey Isabelle Ryder(5) | trainer Hughie Morrison (14d 1/8) | headgear - | last run - days | form - | MARKET 8.6% | 09:00 median 9.00 | Matchbook 11.00
    comment: Dewk is an unraced colt, so he arrives as a blank page and wholly unexposed, with plenty of scope for improvement. He carries 156 lb on debut, and there is no form to lean on beyond that.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Tir Chonaill Chief (hrs_17395924469) | 4yo G | 156lb | OR - | draw 0 | jockey Troy Walsh(10) | trainer Olly Murphy (14d 9/51) | headgear - | last run - days | form - | MARKET 6.5% | 09:00 median 12.00 | Matchbook 15.00
    comment: Tir Chonaill Chief is totally unexposed, with no recorded form to go on, so he arrives open to any amount of improvement. He carries 156 lb on what looks a blank canvas.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Hillsyde Hope (hrs_17396738009) | 4yo G | 156lb | OR - | draw 0 | jockey Murray Dodd(5) | trainer Toby Lawes (14d 0/5) | headgear - | last run 256 days | form 3- | MARKET 4.5% | 09:00 median 17.00 | Matchbook 23.00
    comment: Lightly raced and unexposed, Hillsyde Hope was third last time out but returns after 256 days off, so fitness is a question. He is yet to win in his recent form and carries 156 lb, leaving scope for improvement.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 256-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Whispering Waves (hrs_17395693966) | 4yo G | 156lb | OR - | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Alex Hales (14d 1/6) | headgear - | last run - days | form - | MARKET 2.5% | 09:00 median 30.00 | Matchbook 46.00
    comment: Whispering Waves is unraced, so this debut offers no form to go on, which makes him a completely unexposed gelding open to any amount of improvement. He carries 156 lb on his first outing.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Givemeyourword (hrs_17394680170) | 4yo F | 149lb | OR - | draw 0 | jockey Miss Gina Andrews | trainer Tom Ellis (14d 0/18) | headgear - | last run 41 days | form 2-4 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 50.00
    comment: The main risk is the 149 lb she carries after 41 days off.
    DATA: model 5.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 30 Oct Uttoxeter NH Flat 16f Good 4/8 fig 101
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Best recent form figure 101, 6 lb below field average; Trainer 0 wins from 18 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Yorgunnabestella (hrs_17396742181) | 5yo G | 156lb | OR - | draw 0 | jockey Beau Morgan(5) | trainer Robert Hawker (14d 0/0) | headgear t (1st time) | wind surgery | last run 361 days | form 4- | MARKET 1.8% | 09:00 median 51.00 | Matchbook 80.00
    comment: Fourth on his only recent start, Yorgunnabestella returns after 361 days off and is yet to win in that limited form, so he looks unexposed and open to improvement, though he carries a hefty 156 lb.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 361-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Mr Toffee (hrs_17396741138) | 4yo G | 156lb | OR - | draw 0 | jockey James Turner(5) | trainer Alex Hales (14d 1/6) | headgear - | last run - days | form - | MARKET 1.2% | 09:00 median 67.00 | Matchbook 150.00
    comment: Mr Toffee is unexposed with no recorded form to go on, so he arrives open to improvement on his debut.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- G'Day Yeats (hrs_17396736966) | 5yo G | 156lb | OR - | draw 0 | jockey Lewis Saunders(5) | trainer Claire Dyson (14d 0/1) | headgear - | last run - days | form - | MARKET 1.1% | 09:00 median 51.00 | Matchbook 190.00
    comment: G'Day Yeats is a debutant with no recorded form, so he is a completely unexposed sort who is open to improvement. He carries 156 lb on his first start, and there is little to go on beyond that.
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- It's Luna Sea (hrs_17393581891) | 4yo F | 149lb | OR - | draw 0 | jockey H. J. Horgan(5) | trainer Chris Honour (14d 0/5) | headgear - | last run 61 days | form 7 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 2.9% | style Unknown | runs in data 1 | last 3: 10 Oct Chepstow NH Flat 16.1f Good To Soft 7/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Frontara (hrs_17396735923) | 5yo M | 149lb | OR - | draw 0 | jockey Ned Fox(3) | trainer Claire Dyson (14d 0/1) | headgear - | last run - days | form - | MARKET 0.6% | 09:00 median 101.00 | Matchbook 310.00
    comment: Frontara is an unexposed mare with no recorded form, so this is a debut and she is open to any amount of improvement. She carries 149 lb, and the lack of a previous run leaves plenty to learn about her.
    DATA: model 5.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
