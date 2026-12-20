# Card review packet: Fakenham, 2026-12-20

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
{"meeting": "fakenham", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:15 Fakenham | race_id rac_32308099889 | Sky Bet Build A Bet Handicap Hurdle Race
Hurdle | Class 4 | 2m0f3y | going Good | Turf | 6 runners | rating band 0-110 | age 3yo+
DATA pace: Lone leader - Gordon Grey is the only habitual front-runner and may be allowed an easy lead.
- Sense of Reason (hrs_40899593) | 5yo G | 167lb | OR 109 | draw 0 | jockey Tom Cannon | trainer Charlie Fellowes (14d 1/9) | headgear - | last run 34 days | form 472-P1 | MARKET 27.4% | 09:00 median 3.25 | Matchbook 3.55 | CHECK (skip line 3.09)
    comment: The risk is consistency, with a pulled up two starts back.
    DATA: model 31.1% | style Prominent (led 38% of runs) | runs in data 6 | last 3: 11 May Southwell Hurdle 15.8f Good PU/7; 20 Oct Yarmouth Flat 10f Soft 7/15 fig 55; 16 Nov Plumpton Hurdle 16f Good To Soft 1/8 fig 109
    DATA for: Best recent form figure 109, 4 lb above field average; Last-run finishing speed +3.9% vs that field (finished strongly); Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 4 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Gordon Grey (hrs_32443579) | 6yo G | 161lb | OR 103 | draw 0 | jockey Sean Bowen | trainer James Owen (14d 6/40) | headgear t | last run 11 days | form 2/1-21 | MARKET 25.0% | 09:00 median 3.50 | Matchbook 3.95
    comment: Gordon Grey arrives in cracking form, a winner last time out, a second two starts back, and a winner three starts back, and he's fresh from an 11-day turnaround, having run over today's trip and going before.
    DATA: model 14.4% | style Leader (led 63% of runs) | runs in data 7 | last 3: 27 Sep Epsom Downs Flat 12f Good 10/13; 23 Nov Kempton Hurdle 16f Good 2/9 fig 100; 9 Dec Leicester Hurdle 15.5f Good 1/4 fig 98
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Best recent form figure 100, 5 lb below field average
- Hello Sweety (hrs_43826860) | 5yo M | 168lb | OR 110 | draw 0 | jockey Charlie Hammond | trainer Stuart Edmunds (14d 0/8) | headgear t | last run 19 days | form 1231P3 | MARKET 13.9% | 09:00 median 6.50 | Matchbook 7.00
    DATA: model 20.6% | style Held up (led 8% of runs) | runs in data 10 | last 3: 17 Oct Stratford Hurdle 16.5f Good PU/6; 26 Oct Hereford Hurdle 16f Good To Firm 3/6 fig 106; 1 Dec Kempton (AW) Flat 16f Standard / Slow 8/12 fig 37
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Alibey (hrs_52772237) | 4yo F | 170lb | OR 112 | draw 0 | jockey Tabitha Worsley | trainer Dylan Cunha (14d 1/20) | headgear h | last run 16 days | form -221P1 | MARKET 12.8% | 09:00 median 7.00 | Matchbook 7.60
    comment: Alibey arrives fresh from a win last time out, 16 days ago, and she was also a winner three starts back, with a second four and five starts back; she has run over today's trip and going before.
    DATA: model 15.6% | style Prominent (led 38% of runs) | runs in data 11 | last 3: 11 Sep Chester Flat 15.9f Good To Soft 6/12; 29 Sep Sedgefield Hurdle 16.8f Good PU/7; 4 Dec Uttoxeter Hurdle 16f Good To Soft 1/13 fig 115
    DATA for: Best recent form figure 115, 10 lb above field average; Official rating 112, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Takeit Easy (hrs_18160520) | 11yo G | 154lb | OR 96 | draw 0 | jockey Paul O'Brien | trainer Pam Sly (14d 0/0) | headgear - | last run 29 days | form 24-676 | MARKET 11.5% | 09:00 median 7.50 | Matchbook 8.80
    comment: The risk is a sequence of sixth, seventh and sixth finishes, so he is yet to show he can get back to his second five starts back.
    DATA: model 7.4% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 17 Oct Market Rasen Hurdle 16.5f Good 6/6; 28 Oct Huntingdon Hurdle 16f Good 7/8; 21 Nov Huntingdon Hurdle 16f Good 6/11 fig 94
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 94, 11 lb below field average; Official rating 96, 10 lb below field average; Poor recent finishing positions; Aged 11, older than most of this field
- Caelan (hrs_36696331) | 5yo G | 163lb | OR 105 | draw 0 | jockey James Bowen | trainer Sarah Humphrey (14d 0/3) | headgear t | last run 11 days | form 4U3353 | MARKET 9.4% | 09:00 median 9.00 | Matchbook 11.00
    comment: Caelan arrives fit after just 11 days, having finished third last time out, and he's been in the frame in three of his last six, with a third four starts back too. He has run over today's trip and going, though he's yet to win and that winless run is the main risk.
    DATA: model 10.9% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 28 Oct Huntingdon Hurdle 16f Good 3/8 fig 105; 21 Nov Huntingdon Hurdle 16f Good 5/11 fig 101; 9 Dec Leicester Hurdle 15.5f Good 3/4 fig 101
    DATA for: Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs

## 12:45 Fakenham | race_id rac_32308101826 | Sky Bet For The Fans Mares' Novices' Handicap Hurdle Race
Hurdle | Class 5 | 2m0f3y | going Good | Turf | 8 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Mc'flo is the only habitual front-runner and may be allowed an easy lead.
- Amberelli (hrs_41228950) | 6yo M | 157lb | OR 85 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 1/15) | headgear p | last run 43 days | form 6/4-81 | MARKET 23.7% | 09:00 median 3.25 | Matchbook 3.50 | CHECK (skip line 3.09)
    comment: Amberelli won last time out and has run over today's trip and going, though she was eighth two starts back and sixth four back, and a 43-day break plus 157 lb off an official mark of 85 leaves her work to do.
    DATA: model 35.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 11 Oct Chepstow Hurdle 19.5f Good To Soft 8/13; 7 Nov Uttoxeter Hurdle 20f Good 1/9 fig 83
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 83, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Zaraquelle (hrs_44721733) | 4yo F | 161lb | OR 89 | draw 0 | jockey Sean Bowen | trainer James Owen (14d 6/40) | headgear tp (1st time) | last run 17 days | form -24523 | MARKET 23.5% | 09:00 median 3.25 | Matchbook 3.55
    comment: The one concern is she's yet to win in her last five, and 161 lb is a hefty burden.
    DATA: model 9.2% | style Held up (led 3% of runs) | runs in data 8 | last 3: 10 Nov Lingfield Hurdle 16f Good 5/9 fig 81; 23 Nov Huntingdon Hurdle 20.5f Good 2/8 fig 87; 3 Dec Leicester Hurdle 20.5f Soft (g/s Places (straight) Good, G/f Places (r)) 3/7 fig 86
    DATA for: Good recent finishing positions; First-time headgear
- Mc'flo (hrs_52021319) | 5yo M | 148lb | OR 76 | draw 0 | jockey Lewis Saunders(5) | trainer Anthony Carson (14d 0/2) | headgear - | last run 7 days | form 584234 | MARKET 17.1% | 09:00 median 4.50 | Matchbook 4.90
    comment: Mc'flo is winless in her last six, though a fourth last time out, a third two starts back and a second three starts back show she is competitive.
    DATA: model 7.5% | style Leader (led 63% of runs) | runs in data 15 | last 3: 1 Nov Huntingdon Hurdle 16f Good 2/5 fig 86; 3 Dec Leicester Hurdle 15.5f Soft (g/s Places (straight) Good, G/f Places (r)) 3/4 fig 71; 13 Dec Southwell Hurdle 16f Good To Soft 4/12 fig 76
    DATA for: Recent figures 10 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 9 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 76, 9 lb below field average
- Lets Go Mo (hrs_58196677) | 4yo F | 155lb | OR 83 | draw 0 | jockey Tom Cannon | trainer Lucy Wadham (14d 0/6) | headgear b (1st time) | last run 27 days | form 654-2P | MARKET 13.5% | 09:00 median 5.50 | Matchbook 6.20
    comment: The main risk is that she was pulled up last time out, and 155 lb is a big burden.
    DATA: model 18.5% | style Held up (led 4% of runs) | runs in data 5 | last 3: 15 Mar Market Rasen Hurdle 16.6f Good To Soft 4/6; 3 Nov Lingfield Hurdle 16f Good 2/9 fig 88; 23 Nov Huntingdon Hurdle 20.5f Good PU/8
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); First-time headgear
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Crystal Jet (hrs_58196649) | 4yo F | 163lb | OR 91 | draw 0 | jockey Isabelle Ryder(5) | trainer Toby Bulgin (14d 0/0) | headgear v | last run 24 days | form 331-44 | MARKET 12.3% | 09:00 median 6.50 | Matchbook 6.60
    comment: Crystal Jet has been consistent, with a win three starts back and a pair of fourths since, and she has run over today's trip and on this going before.
    DATA: model 10.4% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 26 Sep Southwell Flat 11.1f Standard 11/13; 29 Oct Southwell (AW) Flat 14f Standard 12/12; 26 Nov Chelmsford (AW) Flat 13.5f Standard 9/13 fig 43
    DATA for: Official rating 91, 6 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 6 lb more than average
- Chloe's Courage (hrs_43730729) | 4yo F | 168lb | OR 96 | draw 0 | jockey Richie McLernon | trainer John Ryan (14d 0/3) | headgear - | last run 25 days | form 3433 | MARKET 5.1% | 09:00 median 12.00 | Matchbook 20.00
    comment: Chloe's Courage is consistent, finishing third last time out, third two starts back, a fourth three starts back and a third four starts back, and she has run over today's trip and going before.
    DATA: model 10.7% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 2 Nov Chelmsford (AW) Flat 7f Standard 6/13 fig 51; 10 Nov Huntingdon Hurdle 16f Good 3/7 fig 98; 25 Nov Hereford Hurdle 16f Good 3/11 fig 97
    DATA for: Best recent form figure 98, 10 lb above field average; Official rating 96, 11 lb above field average; Good recent finishing positions
    DATA against: Carries 11 lb more than average
- Lilycala (hrs_63809676) | 5yo M | 150lb | OR 78 | draw 0 | jockey Benjamin Macey(5) | trainer Tom Gretton (14d 0/5) | headgear t | last run 22 days | form 0-47 | MARKET 3.1% | 09:00 median 19.00 | Matchbook 40.00
    comment: Lightly raced and yet to win, Lilycala was seventh last time out after a fourth two starts back, so she looks unexposed and open to improvement, and she returns just 22 days later carrying 150 lb off an official mark of 78.
    DATA: model 2.9% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 19 Apr Stratford Hurdle 16.3f Good 11/13; 16 May Bangor-on-Dee Hurdle 16.7f Good 4/11; 28 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 7/8
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 78, 7 lb below field average; Last-run finishing speed -7.8% vs that field (faded)
- Assured (hrs_41090861) | 5yo M | 154lb | OR 82 | draw 0 | jockey Lee Edwards | trainer Tom Gretton (14d 0/5) | headgear - | last run 17 days | form 603 | MARKET 1.8% | 09:00 median 34.00 | Matchbook 70.00
    comment: She has run over today's trip and going, but 154 lb off 82 is a big ask.
    DATA: model 5.3% | style Held up (led 4% of runs) | runs in data 9 | last 3: 10 Nov Huntingdon Hurdle 16f Good 6/7 fig 84; 21 Nov Huntingdon Hurdle 16f Good 12/13; 3 Dec Leicester Hurdle 15.5f Soft (g/s Places (straight) Good, G/f Places (r)) 3/3 fig 74

## 1:15 Fakenham | race_id rac_32308103763 | Sky Bet Mares' Handicap Steeple Chase (Queen Boudicca Mares' Chase Qualifier) (GBB Race)
Chase | Class 4 | 2m5f44y | going Good | Turf | 4 runners | rating band 0-110 | age 4yo+
DATA pace: Even - Two likely leaders (Gotthereintheend, Ever Ready). A fair, even gallop is most likely.
- Lisnamurrican (hrs_41052613) | 6yo M | 168lb | OR 109 | draw 0 | jockey James Bowen | trainer Nicky Henderson (14d 5/21) | headgear - | last run 240 days | form 1/252- | MARKET 45.5% | 09:00 median 2.00 | Matchbook 2.18
    comment: The one big risk is a 240-day absence, which leaves fitness an open question.
    DATA: model 47.0% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 23 Jan Warwick Hurdle 19f Good To Soft 5/16; 24 Apr Fontwell Hurdle 21.7f Good 2/7
    DATA for: Official rating 109, 7 lb above field average; Trainer 24% wins (5/21), last 14 days; Last-run finishing speed +4.1% vs that field (finished strongly)
    DATA against: Carries 7 lb more than average; Returns from a 240-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Ever Ready (hrs_34814542) | 7yo M | 146lb | OR 87 | draw 0 | jockey Paul O'Brien | trainer Pam Sly (14d 0/0) | headgear - | last run 24 days | form 467-43 | MARKET 23.2% | 09:00 median 4.00 | Matchbook 4.10
    comment: Ever Ready arrives on an upward note, third last time out and fourth two starts back, and she has run over today's trip and going before after a fresh 24-day break. She remains without a win in her last five starts, though, and she carries 146 lb off a mark of 87.
    DATA: model 14.7% | style Leader (led 29% of runs) | runs in data 7 | last 3: 14 Apr Market Rasen Hurdle 18.6f Good 7/9; 1 Nov Huntingdon Hurdle 20.5f Good 4/7 fig 80; 26 Nov Market Rasen Chase 19f Good To Soft 3/9 fig 85
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 87, 15 lb below field average
- Best Women (hrs_29785455) | 7yo M | 166lb | OR 107 | draw 0 | jockey Bryan Carver | trainer Alex Hales (14d 0/8) | headgear t | last run 41 days | form 82-125 | MARKET 16.6% | 09:00 median 5.50 | Matchbook 5.90
    comment: Best Women sets the standard, having won three starts back and finished second two starts back, with a fifth last time out the most recent blemish.
    DATA: model 16.5% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 4 May Fakenham Chase 21.2f Good 1/5; 12 Oct Worcester Chase 20f Good To Soft 2/7; 9 Nov Stratford Chase 21f Good To Soft 5/6
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Gotthereintheend (hrs_35039382) | 7yo M | 165lb | OR 106 | draw 0 | jockey Charlie Price | trainer Robbie Llewellyn (14d 1/5) | headgear tp (1st time) | last run 230 days | form 1914-4 | MARKET 14.7% | 09:00 median 6.00 | Matchbook 7.00
    comment: Gotthereintheend has two wins in her last five starts, a fourth last time out, and a fourth two starts back, and she has run over today's trip and going before.
    DATA: model 21.9% | style Leader (led 63% of runs) | runs in data 4 | last 3: 13 Mar Fakenham Chase 21.2f Good To Soft 1/4; 28 Mar Stratford Chase 19.4f Good 4/5; 4 May Fakenham Chase 21.2f Good 4/5
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; First-time headgear
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Returns from a 230-day break

## 1:45 Fakenham | race_id rac_32308105700 | Sky Bet Price Boosts Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f1y | going Good | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Lone leader - Scotto is the only habitual front-runner and may be allowed an easy lead.
- Galashiels (hrs_29721398) | 7yo G | 158lb | OR 113 | draw 0 | jockey James Bowen | trainer Nicky Henderson (14d 5/21) | headgear - | last run 306 days | form 532- | MARKET 42.8% | 09:00 median 2.10 | Matchbook 2.30
    DATA: model 39.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 29 Jan Wincanton Hurdle 15.2f Heavy 3/17; 17 Feb Newbury Hurdle 16.3f Soft 2/11
    DATA for: Trainer 24% wins (5/21), last 14 days; Last-run finishing speed +5.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 306-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Scotto (hrs_64779799) | 5yo G | 158lb | OR 115 | draw 0 | jockey Sean Bowen | trainer James Owen (14d 6/40) | headgear t | last run 20 days | form 1133 | MARKET 40.9% | 09:00 median 2.20 | Matchbook 2.40
    DATA: model 41.6% | style Leader (led 23% of runs) | runs in data 4 | last 3: 19 Jun Market Rasen NH Flat 16.6f Good 1/6; 28 Oct Huntingdon Hurdle 19.5f Good 3/6 fig 110; 30 Nov Plumpton Hurdle 20.5f Good To Soft 3/10 fig 109
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
- Glenhead (hrs_17397079070) | 5yo G | 158lb | OR - | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 1/15) | headgear - | last run 64 days | form 3F2 | MARKET 10.9% | 09:00 median 8.50 | Matchbook 9.00
    DATA: model 10.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Potters Angeltiers (hrs_58686866) | 5yo M | 151lb | OR - | draw 0 | jockey Jack Quinlan | trainer Matt Crawley (14d 0/1) | headgear - | last run 14 days | form 736-55 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 22.00
    DATA: model 5.5% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 16 Jan Market Rasen NH Flat 16.6f Good To Soft 6/9; 10 Nov Huntingdon Hurdle 16f Good 5/7 fig 91; 6 Dec Huntingdon Hurdle 20.5f Good 5/9 fig 97
- Imperial Sea (hrs_17394793857) | 5yo G | 158lb | OR - | draw 0 | jockey Robert Dunne | trainer Charles & Adam Pogson (14d 0/1) | headgear - | last run 26 days | form 5-00 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 260.00
    DATA: model 3.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 2 Nov Southwell Hurdle 16f Good 11/14; 24 Nov Southwell Hurdle 16f Good 10/12
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on

## 2:15 Fakenham | race_id rac_32308107637 | Happy Christmas From Sky Bet Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 3m5f24y | going Good | Turf | 6 runners | rating band 0-110 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Enjoy d'Allen, Brother Boris, Jukebox d'Eddy). A contested lead should set things up for horses coming from behind.
- Jukebox d'Eddy (hrs_32683350) | 7yo G | 149lb | OR 89 | draw 0 | jockey Sean Bowen | trainer Tom Gretton (14d 0/5) | headgear tv | last run 24 days | form 1312-4 | MARKET 27.7% | 09:00 median 3.25 | Matchbook 3.50 | CHECK (skip line 3.09)
    comment: Jukebox d'Eddy brings solid recent form, a fourth last time out, a second two starts back and wins three and five starts back, and he has run on today's going.
    DATA: model 26.4% | style Leader (led 72% of runs) | runs in data 4 | last 3: 11 Mar Huntingdon Chase 23.6f Good 1/6; 6 Apr Hereford Chase 25.2f Good 2/5; 26 Nov Market Rasen Chase 24f Good To Soft 4/10 fig 82
    DATA for: Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 82, 12 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 89, 8 lb below field average; Pace: likely to be taken on for the lead
- Emailandy (hrs_34238225) | 8yo G | 157lb | OR 97 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 1/15) | headgear p | last run 32 days | form 31P434 | MARKET 19.5% | 09:00 median 4.50 | Matchbook 5.10
    comment: Emailandy has been mostly consistent lately, a fourth last time out, a third two starts back, and a winner five starts back, and he has run on today's going before after a 32-day break.
    DATA: model 12.1% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 16 Oct Uttoxeter Chase 24f Good 4/8 fig 100; 4 Nov Chepstow Chase 23.5f Good 3/5; 18 Nov Ffos Las Chase 24f Good To Soft 4/15 fig 93
    DATA for: Best recent form figure 100, 6 lb above field average
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Illogical Logic (hrs_32982299) | 8yo G | 152lb | OR 92 | draw 0 | jockey James Best | trainer David Thompson (14d 0/5) | headgear p | last run 18 days | form 114451 | MARKET 19.5% | 09:00 median 4.33 | Matchbook 5.30
    comment: Illogical Logic won last time out and has three wins in his last six starts, with a fifth and two fourths in between, and he is fresh from an 18-day break.
    DATA: model 13.4% | style Prominent (led 5% of runs) | runs in data 13 | last 3: 5 Nov Newcastle Chase 20f Good 4/9 fig 82; 20 Nov Catterick Chase 25f Good 5/8 fig 79; 2 Dec Catterick Chase 25f Good 1/4 fig 83
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 83, 11 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 92, 5 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Brother Boris (hrs_39392066) | 7yo G | 154lb | OR 94 | draw 0 | jockey Tom Cannon | trainer Lucy Wadham (14d 0/6) | headgear p | last run 24 days | form 311P-P | MARKET 18.2% | 09:00 median 5.00 | Matchbook 5.30
    comment: Brother Boris won twice in his last five starts, a win three starts back and another four starts back, and he has run over today's trip and going before; two pulled-up efforts since are the obvious risk, though he returns after 24 days off at 154 lb.
    DATA: model 17.7% | style Leader (led 38% of runs) | runs in data 5 | last 3: 13 Mar Fakenham Chase 24.2f Good To Soft 1/3; 6 Apr Fakenham Chase 24.2f Good PU/4; 26 Nov Market Rasen Chase 24f Good To Soft PU/10
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 2 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Enjoy d'Allen (hrs_17371039) | 12yo G | 168lb | OR 108 | draw 0 | jockey Miss Lily Jones(7) | trainer Neil King (14d 0/5) | headgear - | last run 16 days | form 2-6345 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 10.00
    comment: Enjoy d'Allen arrives fresh from a run 16 days ago, having finished fifth last time out, with a fourth and a third in the two runs before, and he has run over today's trip and going before.
    DATA: model 15.8% | style Leader (led 54% of runs) | runs in data 10 | last 3: 28 Oct Newton Abbot Chase 21f Good To Soft 3/6 fig 110; 5 Nov Plumpton Chase 25.5f Good 4/4 fig 101; 4 Dec Exeter Chase 30.5f Good 5/5 fig 97
    DATA for: Best recent form figure 110, 16 lb above field average; Official rating 108, 11 lb above field average
    DATA against: Carries 11 lb more than average; Aged 12, older than most of this field; Pace: likely to be taken on for the lead
- Kayce Dutton (hrs_29622474) | 8yo G | 164lb | OR 104 | draw 0 | jockey Robert Dunne | trainer Charles & Adam Pogson (14d 0/1) | headgear p | last run 16 days | form P52-PP | MARKET 5.2% | 09:00 median 17.00 | Matchbook 19.50
    comment: Kayce Dutton bounced back from a fifth with a second three starts back, and he returns just 16 days after his latest run with experience of today's going. Carrying 164 lb off 104 is the main risk, given he was pulled up last time out and two starts back.
    DATA: model 14.6% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 1 Apr Southwell Chase 20.4f Good 2/6; 24 May Uttoxeter Chase 24f Good PU/7; 4 Dec Uttoxeter Chase 24f Good To Soft PU/9
    DATA for: Official rating 104, 7 lb above field average
    DATA against: Carries 7 lb more than average; Pulled up in 3 of its last 5 jumps runs

## 2:45 Fakenham | race_id rac_32308109574 | Sky Bet Extra Places Female Jockeys' Handicap Steeple Chase (Female Professional And Amateur Jockeys' Race) (GBB Race)
Chase | Class 3 | 2m5f44y | going Good | Turf | 5 runners | rating band 0-125 | age 4yo+
DATA pace: Lone leader - Onemorefortheroad is the only habitual front-runner and may be allowed an easy lead.
- The Folkes Tiara (hrs_27566056) | 10yo G | 174lb | OR 113 | draw 0 | jockey Miss Heidi Palin(5) | trainer David Brace (14d 1/1) | headgear - | last run 7 days | form 07-561 | MARKET 39.3% | 09:00 median 2.25 | Matchbook 2.54
    comment: The Folkes Tiara won last time out and is back quickly after just seven days, a fitness edge, while he has run over today's trip and on this going before.
    DATA: model 20.1% | style Midfield (led 8% of runs) | runs in data 5 | last 3: 9 Nov Stratford Chase 22.5f Good To Soft 5/8 fig 115; 5 Dec Chepstow Chase 19.5f Good To Soft 6/9 fig 106; 13 Dec Southwell Chase 20.5f Good To Soft 1/5 fig 115
    DATA for: Best recent form figure 115, 9 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 7 lb more than average
- One Last Glance (hrs_23425738) | 9yo G | 161lb | OR 107 | draw 0 | jockey Isabelle Ryder(5) | trainer Tom Gretton (14d 0/5) | headgear tp | last run 22 days | form 412-1P | MARKET 20.6% | 09:00 median 4.50 | Matchbook 4.70
    comment: In his favour, he won two starts back and four starts back, and has run over today's trip and going before.
    DATA: model 30.4% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 6 Mar Leicester Chase 22.7f Good To Soft 2/6; 29 Oct Stratford Chase 22.5f Good To Soft 1/6 fig 100; 28 Nov Bangor-on-Dee Chase 24f Soft PU/12
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 100, 6 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 5 jumps runs
- Onemorefortheroad (hrs_18324103) | 11yo G | 168lb | OR 114 | draw 0 | jockey Miss Lily Jones(7) | trainer Neil King (14d 0/5) | headgear - | wind surgery | last run 40 days | form P/2-65 | MARKET 18.3% | 09:00 median 5.00 | Matchbook 5.30
    comment: The risk is a winless recent spell, with a fifth last time and a sixth before that, and 168 lb to carry after 40 days off.
    DATA: model 13.9% | style Leader (led 38% of runs) | runs in data 2 | last 3: 29 Oct Stratford Chase 19.5f Good To Soft 6/10; 10 Nov Huntingdon Chase 23.5f Good 5/5 fig 107
    DATA for: Pace: may get an uncontested lead
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- William Cody (hrs_24758636) | 9yo G | 165lb | OR 111 | draw 0 | jockey Alice Stevens(3) | trainer Pam Sly (14d 0/0) | headgear b (1st time) | last run 19 days | form 22-477 | MARKET 11.6% | 09:00 median 7.50 | Matchbook 8.40
    comment: William Cody arrives fresh enough after 19 days, with a second and a fourth in the three runs before his latest pair of sevenths, and he has run over today's trip and going.
    DATA: model 15.0% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 7 May Huntingdon Chase 19.9f Good 4/5; 31 Oct Wetherby Chase 19.5f Good 7/8 fig 102; 1 Dec Southwell Chase 20.5f Good To Soft 7/8
    DATA for: First-time headgear
    DATA against: Best recent form figure 102, 4 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Last-run finishing speed -9.9% vs that field (faded)
- No But I Will (hrs_29829268) | 9yo G | 167lb | OR 113 | draw 0 | jockey Miss Jessica Milly Smith(7) | trainer Julian Smith (14d 0/1) | headgear v | last run 203 days | form 3146-3 | MARKET 10.3% | 09:00 median 8.50 | Matchbook 9.80
    comment: The main risk is a 203-day absence, with 167 lb to carry.
    DATA: model 20.7% | style Held up (led 4% of runs) | runs in data 3 | last 3: 17 Mar Wetherby Chase 19.4f Good To Soft 4/7; 14 Apr Market Rasen Chase 23.9f Good 6/6; 31 May Fakenham Chase 21.2f Good 3/5
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Returns from a 203-day break

## 3:15 Fakenham | race_id rac_32308111511 | Sky Bet Handicap Hurdle Race
Hurdle | Class 5 | 2m7f95y | going Good | Turf | 5 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Breezethroughlife is the only habitual front-runner and may be allowed an easy lead.
- Breezethroughlife (hrs_51123751) | 5yo G | 168lb | OR 99 | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/5) | headgear t | last run 9 days | form -83442 | MARKET 26.2% | 09:00 median 3.50 | Matchbook 3.70 | CHECK (skip line 3.32)
    comment: Breezethroughlife arrives fit, 9 days after a second last time out, and he has run over today's trip and going before, with a fourth, a fourth and a third in the three runs prior to that.
    DATA: model 17.3% | style Leader (led 54% of runs) | runs in data 8 | last 3: 4 Jun Uttoxeter Hurdle 23.3f Good 4/7; 5 Nov Plumpton Chase 20f Good 4/4 fig 92; 11 Dec Doncaster Chase 24f Good 2/6 fig 99
    DATA for: Best recent form figure 99, 11 lb above field average; Official rating 99, 8 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly); Pace: may get an uncontested lead
    DATA against: Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Apieceovfortune (hrs_47377526) | 6yo M | 156lb | OR 87 | draw 0 | jockey Paul O'Brien | trainer Pam Sly (14d 0/0) | headgear - | last run 17 days | form 1613-5 | MARKET 24.6% | 09:00 median 3.75 | Matchbook 3.95
    comment: Apieceovfortune has won twice in her last five starts, a winner three starts back, and a third two starts back, and she returns just 17 days after a fifth last time out, having run over today's trip and going before.
    DATA: model 23.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Jan Fakenham Hurdle 23.4f Good To Soft 1/4; 13 Feb Fakenham Hurdle 23.4f Soft 3/5; 3 Dec Market Rasen Hurdle 23f Good To Soft 5/12 fig 78
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 78, 10 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Shengai Enki (hrs_34153553) | 7yo G | 164lb | OR 95 | draw 0 | jockey Isabelle Ryder(5) | trainer Barry Brennan (14d 1/7) | headgear b | last run 12 days | form -P8561 | MARKET 21.6% | 09:00 median 4.00 | Matchbook 4.70
    comment: The risk is the 164 lb on his back, with a sixth and a fifth in the two runs before that win.
    DATA: model 16.0% | style Held up (led 5% of runs) | runs in data 7 | last 3: 26 Oct Hereford Hurdle 25.5f Good To Firm 5/8 fig 87; 26 Nov Lingfield Hurdle 23f Good 6/7 fig 83; 8 Dec Fontwell Hurdle 21.5f Good To Soft 1/8 fig 92
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly)
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Gone In Sixty (hrs_30245698) | 9yo G | 150lb | OR 81 | draw 0 | jockey Bryan Carver | trainer Alex Hales (14d 0/8) | headgear - | last run 25 days | form 415524 | MARKET 16.9% | 09:00 median 5.50 | Matchbook 5.70
    comment: Gone In Sixty has finished fourth last time out, and a second two starts back is the pick of a run that otherwise reads fifth, fifth, with a win five starts back.
    DATA: model 21.5% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 17 Oct Stratford Chase 22.5f Good 5/7; 3 Nov Lingfield Hurdle 19.5f Good 2/9 fig 84; 25 Nov Hereford Hurdle 19.5f Good 4/11 fig 83
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 84, 4 lb below field average; Official rating 81, 10 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Aged 9, older than most of this field
- Dartmouth Rose (hrs_412694870) | 6yo M | 164lb | OR 95 | draw 0 | jockey Tom Cannon | trainer Matt Crawley (14d 0/1) | headgear p | last run 17 days | form 11-14P | MARKET 10.7% | 09:00 median 8.00 | Matchbook 9.80
    DATA: model 22.0% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 4 May Fakenham Hurdle 23.4f Good 1/6; 2 Nov Southwell Hurdle 24.5f Good 4/8 fig 88; 3 Dec Market Rasen Hurdle 20.5f Good To Soft PU/8
    DATA for: Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
