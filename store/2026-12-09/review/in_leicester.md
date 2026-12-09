# Card review packet: Leicester, 2026-12-09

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
{"meeting": "leicester", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:42 Leicester | race_id rac_32307009358 | Mark Richards 65th Birthday Celebration Conditional Jockeys' Training Series Handicap Hurdle Race (Part Of The Racing Excellence Series)
Hurdle | Class 5 | 1m7f113y | going Good (good To Soft (hs)) | Turf | 4 runners | rating band 0-105 | age 3yo+
DATA pace: Lone leader - Gordon Grey is the only habitual front-runner and may be allowed an easy lead.
- Gordon Grey (hrs_32443579) | 6yo G | 159lb | OR 100 | draw 0 | jockey Amber Jackson-Fennell(3) | trainer James Owen (14d 4/39) | headgear t | last run 16 days | form U2/1-2 | MARKET 35.0% | 09:00 median 2.63 | Matchbook 2.76
    DATA: model 19.1% | style Leader (led 63% of runs) | runs in data 6 | last 3: 10 Sep Epsom Downs Flat 12f Good To Soft 4/6; 27 Sep Epsom Downs Flat 12f Good 10/13; 23 Nov Kempton Hurdle 16f Good 2/9 fig 100
    DATA for: Pace: may get an uncontested lead
- Berry Edge (hrs_22626219) | 8yo G | 156lb | OR 97 | draw 0 | jockey Billy Marshall(5) | trainer Dan Skelton (14d 24/96) | headgear t | last run 36 days | form 13-214 | MARKET 26.1% | 09:00 median 3.50 | Matchbook 3.75
    comment: Berry Edge arrives with two wins in his last five starts, a winner two starts back and a third four starts back among a consistent run, and he has run over today's trip. The risk is a 156 lb burden off an official mark of 97, after a fourth last time out and 36 days off.
    DATA: model 35.3% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 10 Sep Worcester Hurdle 20f Good 2/10; 4 Oct Uttoxeter Hurdle 15.8f Good 1/11; 3 Nov Warwick Hurdle 16f Good 4/11 fig 93
    DATA for: Trainer 25% wins (24/96), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 93, 8 lb below field average
- Caelan (hrs_36696331) | 5yo G | 164lb | OR 105 | draw 0 | jockey Aamilah Aswat(3) | trainer Sarah Humphrey (14d 0/4) | headgear t | last run 18 days | form -4U335 | MARKET 22.8% | 09:00 median 3.75 | Matchbook 4.50
    comment: Caelan arrives fit after 18 days, with a fifth last time out, a third two starts back and another third three starts back, and he has run over today's trip.
    DATA: model 24.7% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 17 Oct Market Rasen Hurdle 16.5f Good 3/6 fig 109; 28 Oct Huntingdon Hurdle 16f Good 3/8 fig 105; 21 Nov Huntingdon Hurdle 16f Good 5/11 fig 101
    DATA for: Best recent form figure 109, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Mariole (hrs_58132900) | 4yo G | 162lb | OR 103 | draw 0 | jockey Jack Stenhouse(3) | trainer Nicky Henderson (14d 3/26) | headgear - | last run 28 days | form 361-5P | MARKET 16.1% | 09:00 median 5.50 | Matchbook 6.20
    comment: Mariole won three starts back and has run over today's trip, while 28 days since a pulled-up last time out gives him a fair break to reset.
    DATA: model 20.9% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 24 Apr Chepstow Hurdle 16.1f Good 1/14; 21 Oct Worcester Hurdle 20f Good To Soft 5/8 fig 103; 11 Nov Warwick Hurdle 19f Good PU/5
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs

## 1:12 Leicester | race_id rac_32307011295 | Weatherbys nhstallions.co.uk Maiden Hurdle Race (GBB Race)
Hurdle | Class 3 | 1m7f113y | going Good (good To Soft (hs)) | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Teeshan (hrs_34665232) | 7yo G | 158lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/96) | headgear - | last run 30 days | form 110/4 | MARKET 60.1% | 09:00 median 1.50 | Matchbook 1.59
    DATA: model 39.8% | style Unknown | runs in data 1 | last 3: 9 Nov Carlisle Hurdle 17f Good To Soft 4/14 fig 112
    DATA for: Trainer 25% wins (24/96), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Theory of Tides (hrs_41263663) | 5yo G | 158lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/31) | headgear - | last run 81 days | form /- | MARKET 14.1% | 09:00 median 6.00 | Matchbook 7.00
    DATA: model 10.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 4 Jul Sandown Flat 9.9f Good To Firm 2/9; 24 Jul Ascot Flat 12f Good To Firm 9/9; 19 Sep Newbury Flat 10f Good To Firm 11/11
    DATA against: First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Milord d'Anjou (hrs_17394132595) | 4yo G | 158lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 2/25) | headgear - | last run 46 days | form 63-7 | MARKET 13.6% | 09:00 median 6.50 | Matchbook 7.20
    DATA: model 13.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Oct Cheltenham NH Flat 16.5f Good To Soft 7/10 fig 98
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Let's Love (hrs_46816217) | 5yo G | 158lb | OR - | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/21) | headgear h (1st time) | last run 295 days | form 3/5- | MARKET 8.7% | 09:00 median 9.50 | Matchbook 12.00
    DATA: model 18.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Feb Newbury Hurdle 16.3f Soft 5/11
    DATA for: First-time headgear
    DATA against: Returns from a 295-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Faro Island (hrs_44540720) | 4yo G | 158lb | OR - | draw 0 | jockey Luke Scott(3) | trainer Dr Richard Newland (14d 2/12) | headgear p | last run 52 days | form /- | MARKET 1.9% | 09:00 median 41.00 | Matchbook 70.00
    DATA: model 9.3% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 8 Sep Galway Flat 12f Soft 7/15; 28 Sep Down Royal Flat 12.9f Good To Yielding 11/14; 18 Oct Leopardstown (IRE) Flat 10f Good 13/15 fig 45
    DATA against: Poor recent finishing positions; First run over hurdles in our data
- Sea Coral (hrs_45007480) | 4yo F | 151lb | OR - | draw 0 | jockey William Shanahan(5) | trainer Jennie Candlish (14d 9/24) | headgear - | last run 60 days | form 49 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 8.9% | style Held up (led 4% of runs) | runs in data 8 | last 3: 20 Aug Leopardstown Flat 13f Good To Yielding 8/11; 20 Sep Listowel Hurdle 20f Good 4/4; 10 Oct Fairyhouse Hurdle 16f Good 9/12
    DATA for: Trainer 38% wins (9/24), last 14 days
    DATA against: Last-run finishing speed -3.6% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace

## 1:42 Leicester | race_id rac_32307013232 | Tim Gautrey Memorial Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f110y | going Good (good To Soft (hs)) | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Taranis Dubh (hrs_53147920) | 5yo G | 166lb | OR 122 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/52) | headgear t | last run 40 days | form 13-211 | MARKET 39.3% | 09:00 median 2.25 | Matchbook 2.42
    DATA: model 51.2% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 9 May Warwick Hurdle 16f Good 2/8; 7 Oct Worcester Hurdle 16f Good 1/12; 30 Oct Uttoxeter Hurdle 20f Good 1/4 fig 109
    DATA for: Best recent form figure 109, 6 lb above field average; Trainer 21% wins (11/52), last 14 days; Has won at this trip or further; Good recent finishing positions
- Fortis Et Liber (hrs_52709083) | 5yo G | 161lb | OR 113 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/96) | headgear - | last run 6 days | form 2R2721 | MARKET 27.6% | 09:00 median 3.00 | Matchbook 3.65
    DATA: model 16.6% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 7/17; 26 Nov Taunton Hurdle 16.5f Good To Firm 2/6 fig 104; 3 Dec Leicester Hurdle 15.5f Soft (g/s Places (straight) Good, G/f Places (r)) 1/3 fig 102
    DATA for: Trainer 25% wins (24/96), last 14 days; Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Nate of Spades (hrs_64388688) | 4yo G | 161lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Charlie Longsdon (14d 5/10) | headgear - | last run 40 days | form 11 | MARKET 27.1% | 09:00 median 3.25 | Matchbook 3.55
    DATA: model 17.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 9 May Warwick NH Flat 16f Good 1/5; 30 Oct Wetherby Hurdle 19.5f Good 1/5 fig 117
    DATA for: Best recent form figure 117, 14 lb above field average; Trainer 50% wins (5/10), last 14 days; Last-run finishing speed +5.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Karamel Biscuits (hrs_17395540645) | 6yo G | 154lb | OR - | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/21) | headgear - | last run 21 days | form 8 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 36.00
    DATA: model 4.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 18 Nov Ffos Las Hurdle 20f Good To Soft 8/12 fig 93
    DATA against: Best recent form figure 93, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Master Potter (hrs_17393194938) | 5yo G | 154lb | OR - | draw 0 | jockey Miss Lily Bradstock(7) | trainer Sara Bradstock (14d 0/1) | headgear b | last run 53 days | form P524-4 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 55.00
    DATA: model 4.0% | style Unknown | runs in data 1 | last 3: 17 Oct Stratford Hurdle 22f Good 4/7 fig 91
    DATA against: Best recent form figure 91, 12 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Storm Dudley (hrs_63809494) | 4yo G | 154lb | OR - | draw 0 | jockey Rex Dingle | trainer David Weston (14d 0/0) | headgear - | last run 16 days | form 833 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 3.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 6 Jun Worcester NH Flat 16f Good 8/9; 10 Nov Lingfield Hurdle 19.5f Good 3/5; 23 Nov Kempton Hurdle 16f Good 3/3
    DATA for: Good recent finishing positions
- A Merry Walk (hrs_58565311) | 6yo G | 154lb | OR - | draw 0 | jockey William Shanahan(5) | trainer Jennie Candlish (14d 9/24) | headgear t (1st time) | last run 22 days | form 4FU-P | MARKET 0.4% | 09:00 median 201.00 | Matchbook 550.00
    DATA: model 3.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Nov Carlisle Hurdle 20f Good To Soft PU/14
    DATA for: Trainer 38% wins (9/24), last 14 days; First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 2:15 Leicester | race_id rac_32307015169 | Weatherbys & Birdie Calendars Handicap Hurdle Race
Hurdle | Class 5 | 2m4f110y | going Good (good To Soft (hs)) | Turf | 5 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Nobody Told Me (hrs_31259193) | 6yo G | 165lb | OR 87 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/96) | headgear - | last run 3 days | form 3-1111 | MARKET 67.6% | 09:00 median 1.36 | Matchbook 1.42
    comment: The risk is a quick return just three days after his last run, with 165 lb to carry.
    DATA: model 23.3% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 27 Nov Doncaster Hurdle 16.5f Good 1/9 fig 75; 3 Dec Leicester Hurdle 15.5f Soft (g/s Places (straight) Good, G/f Places (r)) 1/4 fig 82; 6 Dec Huntingdon Hurdle 20.5f Good 1/6 fig 88
    DATA for: Trainer 25% wins (24/96), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Elusive Pb (hrs_59186288) | 5yo G | 168lb | OR 97 | draw 0 | jockey Sean Bowen | trainer Nick Scholfield (14d 0/8) | headgear t | last run 41 days | form 3353-6 | MARKET 12.4% | 09:00 median 7.00 | Matchbook 8.40
    comment: A sixth last time out and 41 days off are the small reservations, but he is yet to win in that spell and a 107 rating against an official 97 sets him apart.
    DATA: model 34.7% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 17 Mar Exeter Hurdle 16.7f Good To Soft 5/14; 6 Apr Hereford Hurdle 19.7f Good 3/11; 29 Oct Ffos Las Hurdle 16f Heavy 6/9 fig 100
    DATA for: Best recent form figure 100, 10 lb above field average; Official rating 97, 11 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 10 lb more than average
- Walk The Plank (hrs_41410593) | 6yo G | 143lb | OR 72 | draw 0 | jockey Dylan Johnston | trainer Clare Hobson (14d 0/2) | headgear p | last run 18 days | form 458324 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 13.50
    comment: He has run over today's trip and is fresh enough after 18 days, and carries 143 lb.
    DATA: model 10.1% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 2 Nov Southwell Chase 16f Good 3/5 fig 66; 10 Nov Huntingdon Chase 20f Good 2/6 fig 77; 21 Nov Huntingdon Chase 20f Good 4/9 fig 66
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 15 lb less than average
    DATA against: Best recent form figure 77, 12 lb below field average; Official rating 72, 14 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs; First run over hurdles in our data
- Al Mootamarid (hrs_36062061) | 5yo G | 165lb | OR 94 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Ryan Hatch (14d 0/0) | headgear tp (1st time) | last run 42 days | form 337545 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 15.50
    comment: The risk is the 165 lb burden after 42 days off.
    DATA: model 24.1% | style Held up (led 3% of runs) | runs in data 7 | last 3: 25 Sep Worcester Hurdle 16f Good 5/9; 17 Oct Stratford Hurdle 18.5f Good 4/7 fig 93; 28 Oct Huntingdon Hurdle 16f Good 5/8 fig 89
    DATA for: Official rating 94, 8 lb above field average; First-time headgear
    DATA against: Carries 7 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Bossofthebus (hrs_34678490) | 7yo G | 149lb | OR 78 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/29) | headgear - | last run 292 days | form PPU85- | MARKET 4.7% | 09:00 median 19.00 | Matchbook 23.00
    comment: The main risk is a 292-day absence, with the yard in poor form at one success from 29 and the horse winless in his last five.
    DATA: model 7.7% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 20 Jan Leicester Hurdle 15.5f Heavy UR/10; 3 Feb Taunton Hurdle 19f Heavy 8/10; 20 Feb Ffos Las Hurdle 15.8f Heavy 5/6
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 78, 8 lb below field average; Last-run finishing speed -2.8% vs that field (faded); Returns from a 292-day break; Fell or unseated in 1 of its last 3 jumps runs

## 2:45 Leicester | race_id rac_32307017106 | Weatherbys Racing Bank Mares' Handicap Hurdle Race
Hurdle | Class 5 | 1m7f113y | going Good (good To Soft (hs)) | Turf | 6 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Lady Boujee (hrs_58993228) | 5yo M | 168lb | OR 94 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/96) | headgear h | last run 16 days | form 65-686 | MARKET 34.6% | 09:00 median 2.50 | Matchbook 2.82
    DATA: model 17.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 18 Oct Sedgefield Hurdle 17f Good 6/8 fig 85; 3 Nov Lingfield Hurdle 16f Good 8/11 fig 85; 23 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 6/12 fig 90
    DATA for: Best recent form figure 90, 13 lb above field average; Official rating 94, 14 lb above field average; Trainer 25% wins (24/96), last 14 days
    DATA against: Poor recent finishing positions; Carries 13 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Getarose (hrs_57504293) | 5yo M | 157lb | OR 83 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/29) | headgear - | last run 44 days | form 43-135 | MARKET 26.9% | 09:00 median 3.25 | Matchbook 3.60
    comment: Getarose has a consistent profile, with a win three starts back and a third two starts back, and she has run over today's trip before. The risk is a 44-day absence combined with a cold yard, 1 from 29 in the last 14 days, and she carries 157 lb.
    DATA: model 44.7% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 20 Sep Plumpton Hurdle 15.9f Good 1/3; 9 Oct Chepstow Hurdle 16.1f Good To Soft 3/8; 26 Oct Hereford Hurdle 16f Good To Firm 5/6 fig 71
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 71, 6 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights)
- Ritaan (hrs_52418037) | 4yo F | 147lb | OR 73 | draw 0 | jockey Lorcan Murtagh | trainer Georgina Nicholls (14d 2/10) | headgear t | last run 14 days | form P97-48 | MARKET 15.2% | 09:00 median 6.00 | Matchbook 6.40
    comment: Ritaan has been quick to reappear, back after just 14 days, and has run over today's trip, with a fourth two starts back her best recent effort.
    DATA: model 7.1% | style Held up (led 4% of runs) | runs in data 6 | last 3: 22 Apr Taunton Hurdle 19f Good 7/10; 21 Oct Fontwell Hurdle 21.5f Soft 4/7 fig 72; 25 Nov Hereford Hurdle 16f Good 8/11 fig 72
    DATA for: Trainer 20% wins (2/10), last 14 days; Carries 8 lb less than average
    DATA against: Best recent form figure 72, 5 lb below field average; Official rating 73, 7 lb below field average; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Polkaface (hrs_37096262) | 6yo M | 165lb | OR 91 | draw 0 | jockey Ciaran Gethings | trainer Ben Case (14d 0/6) | headgear tp | last run 16 days | form /438-5 | MARKET 12.2% | 09:00 median 7.50 | Matchbook 7.80
    comment: Polkaface ran a fifth last time out, just 16 days ago, and has a third and a fourth in her last four starts, so she is consistent and fit.
    DATA: model 19.5% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 15 Mar Chepstow Hurdle 19.5f Soft 3/10; 12 Apr Ffos Las Hurdle 20f Good To Soft 8/12; 23 Nov Huntingdon Hurdle 20.5f Good 5/8 fig 83
    DATA for: Best recent form figure 83, 6 lb above field average; Official rating 91, 11 lb above field average
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Carries 10 lb more than average
- Footage Detectives (hrs_57504349) | 5yo M | 149lb | OR 75 | draw 0 | jockey Lee Edwards | trainer Henry Oliver (14d 0/6) | headgear - | last run 18 days | form 87-45P | MARKET 9.1% | 09:00 median 10.00 | Matchbook 10.50
    comment: Pulled up last time out and winless in her last five, Footage Detectives is hard to fancy, with a fifth two starts back her best recent effort.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 8 Oct Market Rasen Hurdle 20.6f Good 4/5; 2 Nov Southwell Hurdle 20.5f Good 5/11 fig 71; 21 Nov Huntingdon Hurdle 25f Good PU/11
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 71, 6 lb below field average; Official rating 75, 5 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Lady of The Isles (hrs_45865897) | 4yo F | 142lb | OR 65 | draw 0 | jockey James Best | trainer Sarah-Jayne Davies (14d 0/3) | headgear - | last run 14 days | form 678 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 70.00
    comment: Lightly raced and yet to win, Lady of The Isles has finished sixth, seventh, then eighth in her last three starts, so she remains unexposed with scope to improve. Back after 14 days, she carries 142 lb off an official mark of 65.
    DATA: model 3.3% | style Held up (led 3% of runs) | runs in data 7 | last 3: 5 Oct Stratford Hurdle 16.3f Good To Firm 6/6; 26 Oct Hereford Hurdle 16f Good To Firm 7/12; 25 Nov Hereford Hurdle 16f Good 8/10
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 65, 15 lb below field average; Last-run finishing speed -3.9% vs that field (faded); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 3:15 Leicester | race_id rac_32307019043 | The Weatherbys Stallion Book Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 1m7f113y | going Good (good To Soft (hs)) | Turf | 6 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 1 of 6 runners.
- Mon Missel (hrs_17393009284) | 4yo G | 156lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/21) | headgear - | last run 43 days | form 2-F32 | MARKET 33.0% | 09:00 median 2.75 | Matchbook 2.90
    comment: Mon Missel arrives in solid form, a second last time out and a third two starts back, though he is yet to win in his last four outings.
    DATA: model 18.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 5 Oct Stratford NH Flat 16.3f Good To Firm 3/8; 27 Oct Newcastle NH Flat 17f Good 2/9 fig 110
    DATA for: Trainer 24% wins (5/21), last 14 days; Last-run finishing speed +5.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Mojito Lido (hrs_61910639) | 4yo G | 163lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 24/96) | headgear - | last run 283 days | form 1- | MARKET 30.9% | 09:00 median 2.88 | Matchbook 3.10
    comment: The one concern is a 283-day absence, which raises doubts over fitness, especially carrying 163 lb.
    DATA: model 21.4% | style Unknown | runs in data 1 | last 3: 1 Mar Ffos Las NH Flat 15.8f Heavy 1/4
    DATA for: Trainer 25% wins (24/96), last 14 days; Last-run finishing speed +5.2% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 283-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Corales Beach (hrs_17396666042) | 4yo G | 156lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 11/52) | headgear - | last run - days | form - | MARKET 18.9% | 09:00 median 4.50 | Matchbook 5.30
    comment: Corales Beach is an unexposed debutant with no recorded form, so there's plenty of scope for improvement, and he shoulders 156 lb on his first look. He's one to learn from rather than judge.
    DATA: model 15.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (11/52), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Cesar d'Inor (hrs_17396304121) | 4yo G | 156lb | OR - | draw 0 | jockey Rex Dingle | trainer Warren Greatrex (14d 3/15) | headgear - | wind surgery | last run - days | form - | MARKET 11.4% | 09:00 median 7.50 | Matchbook 9.00
    comment: Cesar d'Inor is unexposed with no recorded form to go on, so he's one to treat as open to improvement on debut. He carries 156 lb, a notable burden for a newcomer to shoulder.
    DATA: model 15.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (3/15), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Wings of Mori (hrs_17395102585) | 4yo G | 156lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/29) | headgear - | last run - days | form - | MARKET 3.2% | 09:00 median 28.00 | Matchbook 34.00
    comment: Unraced and so far unexposed, Wings of Mori has no form to go on and could well improve for the experience, though he's under a considerable 156 lb. His yard has been quiet lately, with just one successful runner from 29 in the last fortnight.
    DATA: model 15.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Little Black Dress (hrs_17395627214) | 4yo F | 149lb | OR - | draw 0 | jockey Kielan Woods | trainer Alex Hales (14d 1/7) | headgear - | last run - days | form - | MARKET 2.6% | 09:00 median 29.00 | Matchbook 48.00
    comment: Little Black Dress is unraced, so she's a clean slate who arrives without a run to her name and is open to plenty of improvement. Carrying 149 lb on debut, she's an unexposed sort whose ability remains untested.
    DATA: model 14.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
