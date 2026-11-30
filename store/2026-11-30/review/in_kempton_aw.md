# Card review packet: Kempton (AW), 2026-11-30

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
{"meeting": "kempton_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 2:12 Kempton (AW) | race_id rac_32305992433 | Try Unibet's New Racing Bet Builder Handicap Stakes
Flat | Class 6 | 7f | going Standard To Slow | AW | 13 runners | rating band 0-55 | age 3yo
DATA pace: Lone leader - Dusk Damsel is the only habitual front-runner and may be allowed an easy lead.
- Based (hrs_56844060) | 3yo G | 134lb | OR 54 | draw 1 | jockey Neil Callan | trainer William Knight (14d 0/1) | headgear - | last run 46 days | form 340742 | MARKET 26.6% | 09:00 median 3.00 | Matchbook 3.50 | CHECK (skip line 2.85)
    comment: He is yet to win in his last six starts and returns after 46 days off, but he sits on an official mark of 54 from draw 1.
    DATA: model 21.4% | style Held up (led 8% of runs) | runs in data 10 | last 3: 18 Sep Wolverhampton Flat 7.2f Standard 7/10; 21 Sep Wolverhampton Flat 7.2f Standard 4/9; 15 Oct Southwell (AW) Flat 7f Standard 2/11 fig 61
    DATA for: Best recent form figure 61, 17 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Official rating 54, 5 lb above field average; Last-run finishing speed +4.1% vs that field (finished strongly); Has won at this trip or further
- Superstorm (hrs_52451777) | 3yo G | 131lb | OR 51 | draw 9 | jockey Marco Ghiani | trainer Hayley Burton (14d 0/5) | headgear tb (1st time) | last run 27 days | form 412469 | MARKET 15.6% | 09:00 median 5.00 | Matchbook 6.00
    comment: Superstorm won five starts back and was a second the run after, while 27 days off suggests he's fresh, and he has run over today's trip and going before.
    DATA: model 7.5% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 2 Sep Kempton Flat 7f Standard To Slow 4/6; 28 Sep Brighton Flat 7f Good To Firm 6/10; 3 Nov Wolverhampton (AW) Flat 7f Standard 9/10 fig 40
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Best recent form figure 40, 4 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Telling Time (hrs_49142121) | 3yo G | 127lb | OR 47 | draw 7 | jockey Billy Loughnane | trainer Tony Carroll (14d 2/35) | headgear - | last run 181 days | form 827074 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 6.40
    DATA: model 6.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 26 Apr Nottingham Flat 6.1f Good 11/15; 26 May Leicester Flat 7f Good To Firm 7/9; 2 Jun Wolverhampton Flat 7.2f Standard 4/10
    DATA against: Returns from a 181-day break
- It's A Mugs Game (hrs_56406721) | 3yo G | 126lb | OR 46 | draw 5 | jockey Josephine Gordon | trainer Joe Tickle (14d 1/12) | headgear p | last run 6 days | form 687776 | MARKET 10.0% | 09:00 median 8.50 | Matchbook 9.00
    comment: Winless in his last six, with finishes of sixth, seventh, seventh, seventh, eighth and sixth, so he's hard to fancy, though he's back quickly after six days and has run over today's trip.
    DATA: model 10.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 13 Sep Bath Flat 5f Good To Soft 7/13; 27 Oct Wolverhampton (AW) Flat 6f Standard 7/12 fig 41; 24 Nov Lingfield (AW) Flat 7f Standard 6/13 fig 43
    DATA against: Poor recent finishing positions
- Leia Antilles (hrs_54090855) | 3yo F | 126lb | OR 45 | draw 12 | jockey Nicola Currie | trainer Henry Candy (14d 0/1) | headgear - | last run 35 days | form 456726 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 16.00
    DATA: model 7.6% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 21 Sep Ffos Las Flat 8f Soft 7/9; 5 Oct Kempton Flat 7f Standard To Slow 2/10; 26 Oct Southwell (AW) Flat 7f Standard 6/11 fig 42
- Amazing Anita (hrs_49143521) | 3yo F | 131lb | OR 51 | draw 8 | jockey Alfie Redman(7) | trainer Max Comley (14d 2/8) | headgear tv | last run 28 days | form 592479 | MARKET 6.0% | 09:00 median 11.00 | Matchbook 19.00
    comment: The risk is a poor recent run of ninth last time out, plus 131 lb from stall eight.
    DATA: model 7.8% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 2 Jun Wolverhampton Flat 7.2f Standard 4/9; 22 Jun Windsor Flat 8.1f Good To Firm 7/10; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 9/12 fig 41
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights)
- Northern Tempest (hrs_52055080) | 3yo G | 130lb | OR 50 | draw 11 | jockey Kieren Fox | trainer Tony Carroll (14d 2/35) | headgear - | last run 88 days | form 346556 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 18.50
    comment: The risk is form of a sixth last time out, a fifth two starts back and 88 days off, leaving him yet to win in recent starts.
    DATA: model 10.2% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 6 Jul Ripon Flat 6f Good 5/9; 19 Aug Carlisle Flat 5.8f Soft 5/8; 3 Sep Newcastle Flat 6f Standard 6/7
- Aplaceinthesun (hrs_55454168) | 3yo F | 126lb | OR 46 | draw 2 | jockey David Egan | trainer Ollie Sangster (14d 1/16) | headgear - | last run 91 days | form 8-7400 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 19.00
    comment: Winless in her last five and unplaced in her last two, Aplaceinthesun returns after 91 days off with a fourth three starts back her best recent effort, so she is hard to fancy.
    DATA: model 3.9% | style Held up (led 5% of runs) | runs in data 4 | last 3: 28 Jul Ffos Las Flat 6f Good 4/9; 11 Aug Lingfield Flat 7f Standard 10/10; 31 Aug Chepstow Flat 7.1f Good To Soft 10/11
    DATA against: Returns from a 91-day break
- Savvi Row (hrs_59246887) | 3yo G | 126lb | OR 45 | draw 10 | jockey Lewis Edmunds | trainer Rod Millman (14d 0/4) | headgear - | last run 35 days | form 750058 | MARKET 2.7% | 09:00 median 27.50 | Matchbook 38.00
    comment: He has run over today's trip and going, and a mark of 45 is low, but 126 lb from draw 10 looks a tall order.
    DATA: model 2.4% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 27 Sep Ffos Las Flat 6f Soft 10/11; 12 Oct Kempton Flat 6f Standard To Slow 5/7; 26 Oct Southwell (AW) Flat 7f Standard 8/11 fig 39
    DATA against: Best recent form figure 39, 5 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Dusk Damsel (hrs_61750122) | 3yo F | 130lb | OR 50 | draw 3 | jockey Finley Marsh | trainer J. S. Moore (14d 0/12) | headgear p | last run 32 days | form 942680 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 50.00
    DATA: model 5.0% | style Leader (led 54% of runs) | runs in data 12 | last 3: 15 Sep Wolverhampton Flat 6.1f Standard 6/12; 17 Oct Southwell (AW) Flat 6f Standard 8/12 fig 46; 29 Oct Bath Flat 5.5f Soft 16/16 fig 25
    DATA for: Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Last-run finishing speed -4.5% vs that field (faded); Poor recent finishing positions
- Wild Act (hrs_54494363) | 3yo G | 135lb | OR 55 | draw 6 | jockey John Egan | trainer Dean Ivory (14d 0/1) | headgear h | last run 25 days | form 3-8080 | MARKET 2.5% | 09:00 median 34.00 | Matchbook 40.00
    comment: Wild Act is winless in his last five, with unplaced efforts last time out and three starts back, an eighth two starts back, and a third five runs ago the best of it. He has run over today's trip and is fresh after 25 days, but 135 lb from draw 6 asks plenty.
    DATA: model 7.4% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 4 May Windsor Flat 5.1f Good To Firm 10/10; 26 Oct Kempton (AW) Flat 6f Standard / Slow 8/12 fig 42; 5 Nov Southwell (AW) Flat 5f Standard 12/13 fig 31
    DATA for: Official rating 55, 6 lb above field average
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -2.4% vs that field (faded); Poor recent finishing positions; Carries 6 lb more than average
- Anorah Unleashed (hrs_52452134) | 3yo F | 130lb | OR 50 | draw 13 | jockey Molly Gunn(5) | trainer Tony Carroll (14d 2/35) | headgear - | last run 96 days | form 384450 | MARKET 2.0% | 09:00 median 29.00 | Matchbook 65.00
    comment: Winless in her last six, Anorah Unleashed has been solid without delivering, with a fourth three starts back and another four starts back, though she was unplaced last time and returns after 96 days off.
    DATA: model 6.1% | style Held up (led 3% of runs) | runs in data 6 | last 3: 15 Jun Carlisle Flat 6.9f Good 4/10; 3 Jul Chepstow Flat 8.1f Good To Firm 5/7; 26 Aug Wolverhampton Flat 8.6f Standard 12/12
    DATA against: Returns from a 96-day break
- Miss Ayala (hrs_52641477) | 3yo F | 126lb | OR 45 | draw 4 | jockey Alicia Perkins(7) | trainer Mark Usher (14d 2/9) | headgear - | last run 210 days | form 5-5666 | MARKET 1.8% | 09:00 median 34.00 | Matchbook 70.00
    comment: Miss Ayala has finished fifth or sixth in each of her last five starts, and she has run over today's trip and going before, but a 210-day absence and no win in that spell temper the appeal.
    DATA: model 4.3% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 19 Jan Wolverhampton Flat 7.2f Standard 6/10; 2 Feb Wolverhampton Flat 7.2f Standard 6/9; 4 May Bath Flat 5.7f Good 6/10
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Poor recent finishing positions; Returns from a 210-day break

## 2:42 Kempton (AW) | race_id rac_32305994370 | Set Your Limits With Unibet EBF Fillies' Novice Stakes (GBB Race)
Flat | Class 3 | 7f | going Standard To Slow | AW | 14 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 6 of 14 runners.
- Usaylah (hrs_17393410839) | 2yo F | 128lb | OR - | draw 9 | jockey Oisin Murphy | trainer John & Thady Gosden (14d 4/26) | headgear - | last run 54 days | form 3 | MARKET 38.4% | 09:00 median 2.20 | Matchbook 2.32
    DATA: model 24.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 7 Oct Kempton Flat 7f Standard To Slow 3/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Perpetually (hrs_17393409796) | 2yo F | 128lb | OR - | draw 1 | jockey Lewis Edmunds | trainer Harry Charlton (14d 0/6) | headgear - | last run 54 days | form 0 | MARKET 12.5% | 09:00 median 6.50 | Matchbook 7.40
    DATA: model 10.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 7 Oct Kempton Flat 7f Standard To Slow 11/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- La Felicita (hrs_17395698138) | 2yo F | 128lb | OR - | draw 5 | jockey Billy Loughnane | trainer George Boughey (14d 7/28) | headgear - | last run - days | form - | MARKET 10.7% | 09:00 median 8.00 | Matchbook 8.20
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (7/28), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Persian Touch (hrs_17396205036) | 2yo F | 128lb | OR - | draw 4 | jockey Kieran Shoemark | trainer Ed Walker (14d 2/27) | headgear - | last run - days | form - | MARKET 8.7% | 09:00 median 9.50 | Matchbook 10.50
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Drink Free (hrs_17396178961) | 2yo F | 128lb | OR - | draw 13 | jockey Shane Foley | trainer Andrew Balding (14d 4/38) | headgear - | last run - days | form - | MARKET 7.8% | 09:00 median 11.00 | Matchbook 11.50
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Fortis Fortuna (hrs_17394188917) | 2yo F | 128lb | OR - | draw 7 | jockey Cieren Fallon | trainer William Haggas (14d 4/30) | headgear - | last run 38 days | form 8 | MARKET 6.3% | 09:00 median 12.00 | Matchbook 16.00
    DATA: model 5.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Oct Doncaster Flat 7f Heavy 8/8 fig 42
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Zo Zaal (hrs_17395873362) | 2yo F | 128lb | OR - | draw 11 | jockey Sean Levey | trainer Richard Hannon (14d 3/20) | headgear - | last run - days | form - | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Starlight Music (hrs_17396206079) | 2yo F | 128lb | OR - | draw 6 | jockey Sean Dylan Bowen | trainer Ollie Sangster (14d 1/16) | headgear - | last run - days | form - | MARKET 2.8% | 09:00 median 21.00 | Matchbook 50.00
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Dalanijujo Clan (hrs_17394187874) | 2yo F | 128lb | OR - | draw 8 | jockey George Bass | trainer Jack Channon (14d 0/9) | headgear - | last run - days | form - | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- East Mouse (hrs_17396203993) | 2yo F | 128lb | OR - | draw 3 | jockey Finley Marsh | trainer Jack Channon (14d 0/9) | headgear - | last run - days | form - | MARKET 2.4% | 09:00 median 26.00 | Matchbook 65.00
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Verve (hrs_17395929684) | 2yo F | 128lb | OR - | draw 14 | jockey George Downing | trainer Ed Walker (14d 2/27) | headgear - | last run - days | form - | MARKET 2.2% | 09:00 median 26.00 | Matchbook 80.00
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Marzad (hrs_17390307914) | 2yo F | 128lb | OR - | draw 12 | jockey Kieren Fox | trainer Rod Millman (14d 0/4) | headgear - | last run 104 days | form 37 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 190.00
    DATA: model 2.1% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 6 Aug Chepstow Flat 5.1f Good To Firm 3/4; 18 Aug Chepstow Flat 5.1f Good To Firm 7/8
    DATA against: Returns from a 104-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Coulin Rouge (hrs_17394898157) | 2yo F | 128lb | OR - | draw 2 | jockey Charles Bishop | trainer George Baker (14d 1/6) | headgear - | last run 26 days | form 0 | MARKET 0.9% | 09:00 median 101.00 | Matchbook 160.00
    DATA: model 2.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Nov Kempton (AW) Flat 8f Standard / Slow 11/12 fig 36
    DATA against: Last-run finishing speed -3.9% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Wise Times (hrs_17393258561) | 2yo F | 128lb | OR - | draw 10 | jockey Tyler Heard | trainer Daniel Steele (14d 0/1) | headgear - | last run 26 days | form 59 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 260.00
    DATA: model 8.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 10 Oct Southwell Flat 7.1f Standard 5/9; 4 Nov Kempton (AW) Flat 8f Standard / Slow 9/13 fig 39
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on

## 3:12 Kempton (AW) | race_id rac_32305996307 | Unibet Interactive "Confined" Restricted Maiden Stakes (For Horses In Bands B, C And D) (No More Than Two Previous Runs) (Div I) (GBB/GBBPlus Race)
Flat | Class 3 | 1m | going Standard To Slow | AW | 9 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 3 of 9 runners.
- Ivory Seraph (hrs_17394549795) | 2yo C | 133lb | OR - | draw 5 | jockey Marco Ghiani | trainer Marco Botti (14d 1/13) | headgear - | last run 12 days | form 3 | MARKET 51.6% | 09:00 median 1.67 | Matchbook 1.76
    DATA: model 19.4% | style Unknown | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 8f Standard / Slow 3/14 fig 71
    DATA for: Best recent form figure 71, 22 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Imperial Soldier (hrs_17394912759) | 2yo C | 133lb | OR - | draw 6 | jockey Oisin Murphy | trainer Andrew Balding (14d 4/38) | headgear - | last run 26 days | form 6 | MARKET 17.4% | 09:00 median 4.75 | Matchbook 5.30
    DATA: model 7.0% | style Unknown | runs in data 1 | last 3: 4 Nov Kempton (AW) Flat 8f Standard / Slow 6/13 fig 55
    DATA for: Best recent form figure 55, 6 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Mr Rocco (hrs_17394504946) | 2yo C | 127lb | OR - | draw 4 | jockey Hector Crouch | trainer James Horton (14d 0/9) | headgear - | last run 27 days | form 4 | MARKET 14.4% | 09:00 median 5.50 | Matchbook 6.80
    DATA: model 17.5% | style Leader (led 57% of runs) | runs in data 1 | last 3: 3 Nov Wolverhampton (AW) Flat 7f Standard 4/11 fig 41
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Best recent form figure 41, 8 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Watchem (hrs_17395561505) | 2yo C | 130lb | OR - | draw 9 | jockey Daniel Muscutt | trainer James Fanshawe (14d 0/15) | headgear - | last run - days | form - | MARKET 6.0% | 09:00 median 12.50 | Matchbook 18.00
    DATA: model 9.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- St Jude of Galilee (hrs_17394181616) | 2yo C | 130lb | OR - | draw 7 | jockey Callum Rodriguez | trainer Hughie Morrison (14d 0/7) | headgear t (1st time) | last run 34 days | form 8 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 44.00
    DATA: model 11.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 8/12 fig 41
    DATA for: First-time headgear
    DATA against: Best recent form figure 41, 8 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- The Sergeon (hrs_17390786651) | 2yo C | 130lb | OR - | draw 1 | jockey Charles Bishop | trainer Barry Brennan (14d 0/4) | headgear - | last run 49 days | form 54 | MARKET 3.2% | 09:00 median 22.00 | Matchbook 40.00
    DATA: model 11.2% | style Unknown | runs in data 2 | last 3: 24 Aug Windsor Flat 8.1f Good To Firm 5/10; 12 Oct Kempton Flat 7f Standard To Slow 4/11
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Carry You Home (hrs_17396208165) | 2yo G | 127lb | OR - | draw 3 | jockey William Carver | trainer Jamie Osborne (14d 0/6) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 41.00 | Matchbook 90.00
    DATA: model 9.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Black Magician (hrs_17396207122) | 2yo F | 125lb | OR - | draw 8 | jockey Lewis Edmunds | trainer Lemos De Souza (14d 1/6) | headgear - | last run - days | form - | MARKET 1.4% | 09:00 median 51.00 | Matchbook 100.00
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Jeffs On A Mission (hrs_17394174315) | 2yo C | 130lb | OR - | draw 2 | jockey Finley Marsh | trainer Edward Smyth-Osbourne (14d 0/1) | headgear - | last run 25 days | form 0 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 120.00
    DATA: model 6.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Nov Chelmsford (AW) Flat 7.5f Standard 10/12 fig 38
    DATA against: Best recent form figure 38, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 3:42 Kempton (AW) | race_id rac_32306490242 | Unibet Interactive "Confined" Restricted Maiden Stakes (For Horses In Bands B, C And D) (No More Than Two Previous Runs) (Div II) (GBB/GBBPlus Race)
Flat | Class 3 | 1m | going Standard To Slow | AW | 9 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 3 of 9 runners.
- Zeuster (hrs_17394183702) | 2yo C | 130lb | OR - | draw 7 | jockey Hector Crouch | trainer Hughie Morrison (14d 0/7) | headgear - | last run 34 days | form 2 | MARKET 46.0% | 09:00 median 1.83 | Matchbook 1.99
    DATA: model 48.2% | style Unknown | runs in data 1 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 2/12 fig 50
    DATA for: Best recent form figure 50, 7 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- No Nay Forever (hrs_17395555247) | 2yo C | 133lb | OR - | draw 9 | jockey Oisin Murphy | trainer Andrew Balding (14d 4/38) | headgear - | last run - days | form - | MARKET 25.4% | 09:00 median 3.25 | Matchbook 3.70
    DATA: model 6.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Perfect Pairs (hrs_17395557333) | 2yo C | 127lb | OR - | draw 3 | jockey P. J. McDonald | trainer Andrew Balding (14d 4/38) | headgear - | last run - days | form - | MARKET 14.7% | 09:00 median 5.50 | Matchbook 6.60
    DATA: model 6.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Final Impact (hrs_17395987049) | 2yo F | 125lb | OR - | draw 2 | jockey Charles Bishop | trainer Eve Johnson Houghton (14d 2/4) | headgear - | last run - days | form - | MARKET 4.6% | 09:00 median 17.00 | Matchbook 23.00
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Southbound Again (hrs_17395822255) | 2yo G | 130lb | OR - | draw 1 | jockey Rhys Clutterbuck | trainer Jamie Moore & Josh Moore (14d 4/28) | headgear - | last run - days | form - | MARKET 3.4% | 09:00 median 20.00 | Matchbook 42.00
    DATA: model 6.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Rock Show (hrs_17391764985) | 2yo C | 127lb | OR - | draw 8 | jockey Rob Hornby | trainer Jonathan Portman (14d 1/11) | headgear - | last run 87 days | form 9 | MARKET 2.8% | 09:00 median 29.00 | Matchbook 42.00
    DATA: model 7.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Sep Kempton Flat 8f Standard To Slow 9/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Onesmallstepforman (hrs_17394628020) | 2yo G | 130lb | OR - | draw 6 | jockey Paddy Bradley | trainer Jim Boyle (14d 0/8) | headgear - | last run 9 days | form 8 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 110.00
    DATA: model 12.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 7f Standard 8/12 fig 38
    DATA against: Best recent form figure 38, 5 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Cracksdown (hrs_17394115907) | 2yo C | 133lb | OR - | draw 4 | jockey Kieran Shoemark | trainer Ian Williams (14d 3/34) | headgear - | last run 26 days | form 0 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 150.00
    DATA: model 2.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Nov Kempton (AW) Flat 8f Standard / Slow 13/13 fig 40
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Perfect Echo (hrs_17394629063) | 2yo F | 122lb | OR - | draw 5 | jockey Jack Dace(5) | trainer Zoe Hawkins (14d 1/3) | headgear - | last run 32 days | form 0 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 380.00
    DATA: model 3.2% | style Unknown | runs in data 1 | last 3: 29 Oct Bath Flat 8f Soft 10/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 4:15 Kempton (AW) | race_id rac_32305998244 | Bet £20 Get £20 With Unibet EBF Novice Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m | going Standard To Slow | AW | 14 runners | rating band - | age 2yo
DATA pace: Lone leader - Strike Force Max is the only habitual front-runner and may be allowed an easy lead.
- Age of Reason (hrs_17394168057) | 2yo C | 133lb | OR - | draw 8 | jockey Billy Loughnane | trainer Charlie Appleby (14d 5/12) | headgear - | last run 38 days | form 3 | MARKET 51.2% | 09:00 median 1.57 | Matchbook 1.75
    DATA: model 18.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Oct Doncaster Flat 8f Heavy 3/10 fig 84
    DATA for: Best recent form figure 84, 32 lb above field average; Trainer 42% wins (5/12), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Abrouq (hrs_17395115101) | 2yo C | 133lb | OR - | draw 5 | jockey Oisin Murphy | trainer Andrew Balding (14d 4/38) | headgear - | last run 23 days | form 7 | MARKET 11.7% | 09:00 median 6.50 | Matchbook 7.80
    DATA: model 8.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 7 Nov Southwell (AW) Flat 8f Standard 7/14 fig 57
    DATA for: Best recent form figure 57, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Spirit of Gold (hrs_17396214423) | 2yo C | 133lb | OR - | draw 9 | jockey Callum Rodriguez | trainer Owen Burrows (14d 2/8) | headgear - | last run - days | form - | MARKET 10.7% | 09:00 median 8.00 | Matchbook 8.20
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Strike Force Max (hrs_17393057262) | 2yo C | 133lb | OR - | draw 1 | jockey Charles Bishop | trainer Brian Meehan (14d 1/3) | headgear - | last run 40 days | form 62 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 18.00
    DATA: model 8.8% | style Leader (led 57% of runs) | runs in data 2 | last 3: 1 Oct Salisbury Flat 7f Soft 6/12; 21 Oct Kempton (AW) Flat 8f Standard / Slow 2/5 fig 59
    DATA for: Best recent form figure 59, 7 lb above field average; Pace: may get an uncontested lead
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Ever Since (hrs_17395457205) | 2yo G | 133lb | OR - | draw 14 | jockey Shane Foley | trainer John & Thady Gosden (14d 4/26) | headgear - | last run 14 days | form 5 | MARKET 4.2% | 09:00 median 17.00 | Matchbook 26.00
    DATA: model 8.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 16 Nov Wolverhampton (AW) Flat 8.5f Standard 5/9 fig 50
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Sultan of Swat (hrs_17395934899) | 2yo C | 133lb | OR - | draw 4 | jockey P. J. McDonald | trainer Andrew Balding (14d 4/38) | headgear - | last run - days | form - | MARKET 3.4% | 09:00 median 24.50 | Matchbook 30.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Highland Knight (hrs_17394056456) | 2yo C | 133lb | OR - | draw 2 | jockey David Egan | trainer Tom Clover (14d 0/5) | headgear - | last run - days | form - | MARKET 3.0% | 09:00 median 26.00 | Matchbook 38.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- To A Skylark (hrs_17395935942) | 2yo C | 133lb | OR - | draw 6 | jockey Kieran Shoemark | trainer Ed Walker (14d 2/27) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 41.00 | Matchbook 50.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Haunting (hrs_17396213380) | 2yo C | 133lb | OR - | draw 7 | jockey Finley Marsh | trainer Richard Hughes (14d 1/11) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Synchronistic (hrs_17396215466) | 2yo G | 133lb | OR - | draw 3 | jockey Sean Levey | trainer Richard Hannon (14d 3/20) | headgear - | last run - days | form - | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Albion Beauty (hrs_17394077316) | 2yo C | 133lb | OR - | draw 12 | jockey Robert Havlin | trainer David Menuisier (14d 0/6) | headgear - | last run - days | form - | MARKET 1.4% | 09:00 median 51.00 | Matchbook 90.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Berkshire Tango (hrs_17395116144) | 2yo C | 133lb | OR - | draw 10 | jockey Rob Hornby | trainer Andrew Balding (14d 4/38) | headgear - | last run 23 days | form 0 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 95.00
    DATA: model 4.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 7 Nov Southwell (AW) Flat 8f Standard 11/14 fig 44
    DATA against: Best recent form figure 44, 8 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Champagne Poetry (hrs_17394306776) | 2yo C | 133lb | OR - | draw 13 | jockey Jack Callan | trainer George Boughey (14d 7/28) | headgear - | last run 37 days | form 6 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 180.00
    DATA: model 8.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 6/10 fig 43
    DATA for: Trainer 25% wins (7/28), last 14 days
    DATA against: Best recent form figure 43, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Michaeleen (hrs_17394915888) | 2yo G | 133lb | OR - | draw 11 | jockey Cieren Fallon | trainer Jonjo & A.J. O'Neill (14d 5/39) | headgear - | last run 23 days | form 0 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 230.00
    DATA: model 2.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 7 Nov Southwell (AW) Flat 8f Standard 13/14 fig 24
    DATA against: Best recent form figure 24, 28 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 4:45 Kempton (AW) | race_id rac_32306000181 | Unibet's New VAR Goal Guarantee Handicap Stakes (London Mile Series Qualifier)
Flat | Class 4 | 1m | going Standard To Slow | AW | 11 runners | rating band 0-85 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Crossbar (hrs_52055038) | 3yo G | 136lb | OR 83 | draw 1 | jockey Hector Crouch | trainer Clive Cox (14d 1/6) | headgear - | last run 35 days | form 1352 | MARKET 25.2% | 09:00 median 3.25 | Matchbook 3.80 | CHECK (skip line 3.09)
    comment: Crossbar bids to build on a second last time out, with a third and a win in his last four starts, and he has run over today's trip and on this going before. The main risk is a 35-day break, and he carries 136 lb from stall one.
    DATA: model 17.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 15 Jun Wetherby Flat 7f Good To Firm 3/11; 23 Sep Kempton Flat 7f Standard To Slow 5/13; 26 Oct Kempton (AW) Flat 8f Standard / Slow 2/13 fig 83
    DATA for: Best recent form figure 83, 7 lb above field average; Good recent finishing positions
- Advancing (hrs_49821590) | 4yo G | 142lb | OR 87 | draw 4 | jockey Oisin Murphy | trainer Marco Botti (14d 1/13) | headgear p | last run 173 days | form 410060 | MARKET 19.9% | 09:00 median 4.33 | Matchbook 4.70
    comment: Advancing has run over today's trip and on this going, and he won five starts back, though he has been unplaced in three of his last four outings.
    DATA: model 5.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 2 May Newmarket Flat 8f Good To Firm 11/13; 25 May Windsor Flat 8.1f Good To Firm 6/10; 10 Jun Yarmouth Flat 8f Soft 10/11
    DATA for: Official rating 87, 7 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Poor recent finishing positions; Carries 8 lb more than average; Returns from a 173-day break
- Tilted Kilt (hrs_42163282) | 4yo G | 138lb | OR 83 | draw 5 | jockey Cieren Fallon | trainer William Knight (14d 0/1) | headgear p | last run 114 days | form -17080 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.00
    comment: Tilted Kilt won five starts back but has been unplaced, eighth, unplaced and seventh since, and returns after 114 days off.
    DATA: model 3.7% | style Unknown | runs in data 5 | last 3: 13 Jun Sandown Flat 8f Good 12/12; 10 Jul York Flat 7f Good To Firm 8/17; 8 Aug Haydock Flat 8f Good 13/13
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -10.7% vs that field (faded); Poor recent finishing positions; Returns from a 114-day break
- Havana Touch (hrs_35938462) | 5yo G | 134lb | OR 79 | draw 3 | jockey David Egan | trainer John Butler (14d 4/17) | headgear - | last run 25 days | form 612811 | MARKET 12.9% | 09:00 median 6.00 | Matchbook 8.00
    DATA: model 15.0% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 17 Sep Ayr Flat 8f Soft 8/12; 9 Oct Kempton Flat 8f Standard To Slow 1/10; 5 Nov Chelmsford (AW) Flat 7.5f Standard 1/11 fig 77
    DATA for: Trainer 24% wins (4/17), last 14 days; Has won at this trip or further; Good recent finishing positions
- Dhahabi (hrs_22033340) | 8yo G | 135lb | OR 80 | draw 9 | jockey Billy Loughnane | trainer Ian Williams (14d 3/34) | headgear t | last run 26 days | form 000042 | MARKET 5.8% | 09:00 median 11.50 | Matchbook 21.00
    comment: Dhahabi comes here in his best form, a second last time out and a fourth two starts back, after 26 days off, and he has run over today's trip before.
    DATA: model 7.2% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 6 Sep York Flat 10.3f Good To Soft 11/15; 7 Oct Nottingham Flat 8.3f Good To Soft 4/9; 4 Nov Nottingham Flat 8.5f Soft 2/14 fig 84
    DATA for: Best recent form figure 84, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Aged 8, older than most of this field
- Adamlyi (hrs_57160194) | 3yo G | 137lb | OR 84 | draw 2 | jockey Charles Bishop | trainer David Evans (14d 0/10) | headgear - | last run 47 days | form 5-251 | MARKET 5.6% | 09:00 median 16.50 | Matchbook 16.00
    DATA: model 26.6% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 30 Apr Yarmouth Flat 8f Good To Firm 2/9; 19 May Nottingham Flat 8.3f Good To Soft 5/11; 14 Oct Nottingham Flat 8.3f Good To Soft 1/14
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Silca Bay (hrs_42715897) | 4yo G | 133lb | OR 78 | draw 6 | jockey Oliver Carmichael(5) | trainer Eve Johnson Houghton (14d 2/4) | headgear p | last run 66 days | form 141575 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 17.50
    comment: Silca Bay won twice in his last six starts, though the latest runs read fifth, seventh and fifth, and he returns after 66 days off.
    DATA: model 4.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 5 Aug Brighton Flat 8f Good To Firm 5/9; 30 Aug Goodwood Flat 8f Soft 7/7; 25 Sep Newmarket Flat 9f Good 5/10
    DATA for: Has won at this trip or further
- Metal Merchant (hrs_29227870) | 6yo G | 131lb | OR 76 | draw 7 | jockey Sean Levey | trainer John Butler (14d 4/17) | headgear - | last run 47 days | form 049977 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 18.50
    comment: The risk is form figures of seventh, seventh and two ninths, plus 47 days off, leaving him winless in his last six.
    DATA: model 3.8% | style Held up (led 4% of runs) | runs in data 8 | last 3: 5 Sep Haydock Flat 8f Soft 9/12; 23 Sep Kempton Flat 7f Standard To Slow 7/13; 14 Oct Kempton (AW) Flat 11f Standard / Slow 7/13 fig 74
    DATA for: Trainer 24% wins (4/17), last 14 days
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Thunderhoof (hrs_62101732) | 3yo G | 130lb | OR 77 | draw 10 | jockey Pierre-Louis Jamin | trainer Harry Eustace (14d 0/10) | headgear - | last run 212 days | form 3432 | MARKET 4.3% | 09:00 median 21.00 | Matchbook 23.00
    comment: Thunderhoof was second last time out and third two starts back, but he is yet to win in his last four and returns after 212 days off.
    DATA: model 5.7% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 27 Mar Lingfield Flat 7f Standard 4/7; 11 Apr Yarmouth Flat 8f Good 3/11; 2 May Doncaster Flat 8f Good To Firm 2/9
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Returns from a 212-day break
- Gincident (hrs_29229312) | 6yo G | 134lb | OR 79 | draw 11 | jockey Christian Howarth(3) | trainer James Owen (14d 5/41) | headgear ht | wind surgery | last run 463 days | form 21976- | MARKET 1.6% | 09:00 median 32.50 | Matchbook 130.00
    comment: Gincident has run over today's trip and going, and won four starts back, but he has finished sixth, seventh and ninth since and returns after 463 days off.
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 463-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Uniting (hrs_50590351) | 4yo G | 129lb | OR 74 | draw 8 | jockey Jack Dace(5) | trainer Luke Dace (14d 0/8) | headgear h | last run 12 days | form 793200 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 160.00
    comment: Uniting is winless in his last six and unplaced in his last two, so he is hard to fancy, though a second three starts back and a third four back show some ability.
    DATA: model 2.9% | style Held up (led 8% of runs) | runs in data 6 | last 3: 7 Apr Southwell Flat 8.1f Standard 2/13; 26 Oct Kempton (AW) Flat 8f Standard / Slow 12/13 fig 58; 18 Nov Kempton (AW) Flat 7f Standard / Slow 10/12 fig 63
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 63, 13 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 74, 6 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace

## 5:15 Kempton (AW) | race_id rac_32306002118 | Unibet More Extra Place Races Maiden Fillies' Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m2f219y | going Standard To Slow | AW | 6 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Maneuver (hrs_55764443) | 3yo F | 128lb | OR - | draw 5 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/26) | headgear - | last run 8 days | form 23-U2 | MARKET 42.5% | 09:00 median 2.10 | Matchbook 2.26
    DATA: model 23.9% | style Unknown | runs in data 2 | last 3: 2 Oct Newcastle Flat 8f Standard UR/6; 22 Nov Lingfield (AW) Flat 10f Standard 2/10 fig 67
    DATA for: Best recent form figure 67, 8 lb above field average; Last-run finishing speed +3.5% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Tempestra (hrs_63551264) | 3yo F | 128lb | OR - | draw 3 | jockey Cieren Fallon | trainer William Haggas (14d 4/30) | headgear - | last run 35 days | form 03 | MARKET 35.7% | 09:00 median 2.50 | Matchbook 2.70
    DATA: model 25.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 17 Apr Newbury Flat 10f Good 10/14; 26 Oct Southwell (AW) Flat 11f Standard 3/6 fig 67
    DATA for: Best recent form figure 67, 8 lb above field average; Last-run finishing speed +5.6% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Bintnaseefa (hrs_63742119) | 3yo F | 128lb | OR - | draw 6 | jockey Lewis Edmunds | trainer Harry Charlton (14d 0/6) | headgear - | last run 35 days | form 04 | MARKET 12.1% | 09:00 median 7.50 | Matchbook 8.00
    DATA: model 13.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 17 Apr Newbury Flat 10f Good 13/14; 26 Oct Kempton (AW) Flat 12f Standard / Slow 4/9 fig 57
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Sister Cecilia (hrs_61975396) | 4yo F | 132lb | OR - | draw 2 | jockey Oisin Murphy | trainer Hughie Morrison (14d 0/7) | headgear - | last run 70 days | form 34 | MARKET 6.4% | 09:00 median 12.00 | Matchbook 17.50
    DATA: model 16.2% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 25 Feb Wincanton NH Flat 15.2f Good To Soft 8/14; 7 Sep Windsor Flat 10f Good 3/7; 21 Sep Leicester Flat 10f Good 4/7
- Abbey Bartlet (hrs_17394801158) | 3yo F | 128lb | OR - | draw 1 | jockey David Egan | trainer T. J. Kent (14d 0/7) | headgear - | last run 28 days | form 7 | MARKET 2.1% | 09:00 median 41.00 | Matchbook 50.00
    DATA: model 10.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 7/10 fig 47
    DATA against: Best recent form figure 47, 12 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Tutts Clump (hrs_17392035122) | 3yo F | 128lb | OR - | draw 4 | jockey Charles Bishop | trainer Eve Johnson Houghton (14d 2/4) | headgear - | last run 70 days | form 6 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 140.00
    DATA: model 10.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Sep Leicester Flat 10f Good 6/7
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 5:45 Kempton (AW) | race_id rac_32306004055 | Try Unibet's New Smartview Racecards Handicap Stakes
Flat | Class 4 | 6f | going Standard To Slow | AW | 12 runners | rating band 0-80 | age 3yo+
DATA pace: Lone leader - Twilight Fun is the only habitual front-runner and may be allowed an easy lead.
- Kiniro (hrs_412693239) | 4yo G | 135lb | OR 80 | draw 4 | jockey Oisin Murphy | trainer Dan Horsford (14d 2/3) | headgear - | last run 27 days | form 379126 | MARKET 24.3% | 09:00 median 3.50 | Matchbook 3.70 | CHECK (skip line 3.32)
    comment: The risk is a sixth last time out, so he must bounce back from carrying 135 lb out of stall 4.
    DATA: model 19.5% | style Held up (led 3% of runs) | runs in data 10 | last 3: 7 Oct Kempton Flat 6f Standard To Slow 1/11; 22 Oct Southwell (AW) Flat 6f Standard 2/10 fig 78; 3 Nov Wolverhampton (AW) Flat 6f Standard 6/12 fig 73
    DATA for: Best recent form figure 78, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
- Serenity Dream (hrs_35828289) | 5yo G | 129lb | OR 74 | draw 1 | jockey Billy Loughnane | trainer Tony Carroll (14d 2/35) | headgear p | last run 40 days | form 211237 | MARKET 12.1% | 09:00 median 7.00 | Matchbook 7.60
    comment: Serenity Dream won twice in his last six starts, but he was seventh last time out after a third two starts back, and he returns after 40 days off.
    DATA: model 11.7% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 1 Sep Brighton Flat 7f Good 2/6; 23 Sep Goodwood Flat 6f Good 3/15; 21 Oct Kempton (AW) Flat 6f Standard / Slow 7/12 fig 69
    DATA for: Has won at this trip or further; Good recent finishing positions
- Marlborough Place (hrs_53390183) | 4yo G | 130lb | OR 75 | draw 2 | jockey Taryn Langley(5) | trainer Adrian Wintle (14d 0/5) | headgear - | last run 40 days | form -45902 | MARKET 11.8% | 09:00 median 6.50 | Matchbook 8.40
    comment: Marlborough Place bounced back with a second last time out, but he is winless in his last five starts and was unplaced or worse in two of the three runs before that.
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 26 Aug Newbury Flat 8f Good To Firm 9/12; 11 Sep Chester Flat 7f Good To Soft 12/12; 21 Oct Kempton (AW) Flat 6f Standard / Slow 2/12 fig 79
    DATA for: Best recent form figure 79, 7 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Shihoku (hrs_36207388) | 5yo G | 129lb | OR 74 | draw 7 | jockey Christian Howarth(3) | trainer James Owen (14d 5/41) | headgear tp | last run 12 days | form -47084 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 9.80
    comment: Shihoku was a fourth last time out just 12 days ago, so he arrives fit, and he has run over today's trip and going before.
    DATA: model 4.5% | style Held up (led 8% of runs) | runs in data 5 | last 3: 11 Apr Yarmouth Flat 10.1f Good 13/13; 18 Jun Yarmouth Flat 8f Good To Firm 8/9; 18 Nov Kempton (AW) Flat 7f Standard / Slow 4/12 fig 78
    DATA for: Best recent form figure 78, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Amazonian Dream (hrs_24065412) | 7yo G | 128lb | OR 73 | draw 6 | jockey Lewis Edmunds | trainer Rod Millman (14d 0/4) | headgear p | last run 13 days | form 745782 | MARKET 9.2% | 09:00 median 7.00 | Matchbook 13.00
    comment: Amazonian Dream bounced back with a second last time out, just 13 days ago, and has run over today's trip and going, but he's yet to win in his last six starts and was only eighth and seventh before that.
    DATA: model 5.9% | style Held up (led 4% of runs) | runs in data 16 | last 3: 5 Oct Kempton Flat 6f Standard To Slow 7/10; 4 Nov Kempton (AW) Flat 7f Standard / Slow 8/11 fig 71; 17 Nov Southwell (AW) Flat 6f Standard 2/13 fig 80
    DATA for: Best recent form figure 80, 8 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further
- Star Chorus (hrs_45887737) | 4yo G | 134lb | OR 79 | draw 3 | jockey Rob Hornby | trainer Mike Murphy (14d 0/4) | headgear - | last run 9 days | form 040100 | MARKET 8.8% | 09:00 median 9.00 | Matchbook 10.50
    DATA: model 7.3% | style Unknown | runs in data 16 | last 3: 5 Oct Kempton Flat 6f Standard To Slow 1/10; 31 Oct Newmarket Flat 6f Good To Soft 10/10 fig 63; 21 Nov Lingfield (AW) Flat 6f Standard 11/11 fig 64
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 64, 8 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights)
- Distant Rumble (hrs_41189456) | 4yo G | 129lb | OR 74 | draw 12 | jockey Marco Ghiani | trainer Roger Teal (14d 0/11) | headgear - | last run 39 days | form 779135 | MARKET 5.4% | 09:00 median 13.00 | Matchbook 21.00
    comment: Fifth last time out, with a third two starts back and a win three starts back, suggests Distant Rumble is in decent shape, and he has run over today's trip and going before.
    DATA: model 11.2% | style Midfield (led 8% of runs) | runs in data 12 | last 3: 14 Sep Windsor Flat 6.1f Good To Soft 1/13; 29 Sep Bath Flat 5.7f Good To Firm 3/10; 22 Oct Newmarket Flat 6f Soft 5/12 fig 73
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days
- Back To Me (hrs_56843773) | 3yo G | 131lb | OR 76 | draw 9 | jockey Charles Bishop | trainer Patrick Chamings (14d 0/4) | headgear p (1st time) | last run 30 days | form 620097 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 22.00
    comment: The risk is that he has finished seventh and ninth in his last two outings, with a second five starts back his best recent finish.
    DATA: model 4.9% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 22 Aug Newmarket Flat 6f Good 10/13; 9 Oct Newmarket Flat 7f Good To Soft 9/11; 31 Oct Newmarket Flat 6f Good To Soft 7/10 fig 71
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Poor recent finishing positions
- Twilight Fun (hrs_31835181) | 6yo G | 134lb | OR 79 | draw 11 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/2) | headgear p | last run 27 days | form 648264 | MARKET 4.4% | 09:00 median 19.00 | Matchbook 22.00
    comment: He has run over today's trip and returns after 27 days, but 134 lb from stall 11 is a lot to ask.
    DATA: model 9.4% | style Leader (led 72% of runs) | runs in data 10 | last 3: 14 Jul Wolverhampton Flat 6.1f Standard 2/10; 15 Sep Yarmouth Flat 5.2f Good To Soft 6/6; 3 Nov Wolverhampton (AW) Flat 6f Standard 4/12 fig 76
    DATA for: Best recent form figure 76, 4 lb above field average; Has won at this trip or further; Pace: may get an uncontested lead
- Em Four (hrs_46913349) | 4yo G | 131lb | OR 76 | draw 8 | jockey William Carver | trainer Jamie Osborne (14d 0/6) | headgear - | last run 39 days | form 515053 | MARKET 3.6% | 09:00 median 19.00 | Matchbook 30.00
    comment: Em Four was third last time out, but he has just one win in his last six starts, a victory five starts back, and otherwise finished fifth or worse.
    DATA: model 6.0% | style Unknown | runs in data 20 | last 3: 23 Sep Goodwood Flat 6f Good 14/15; 5 Oct Kempton Flat 6f Standard To Slow 5/10; 22 Oct Southwell (AW) Flat 6f Standard 3/10 fig 74
    DATA for: Has won at this trip or further
- From The Hip (hrs_54059670) | 3yo C | 130lb | OR 75 | draw 5 | jockey Tyler Heard | trainer Mark Usher (14d 2/9) | headgear - | last run 30 days | form 318209 | MARKET 3.4% | 09:00 median 26.00 | Matchbook 29.00
    comment: From The Hip was beaten into ninth last time and unplaced the run before, so the recent trend is poor, though he did finish second three starts back and has run over today's trip and going.
    DATA: model 6.6% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 5 Oct Kempton Flat 6f Standard To Slow 2/10; 11 Oct Goodwood Flat 6f Good To Soft 10/13; 31 Oct Newmarket Flat 6f Good To Soft 9/10 fig 56
    DATA for: Trainer 22% wins (2/9), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 56, 16 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights)
- Tyger Bay (hrs_20016500) | 9yo G | 132lb | OR 77 | draw 10 | jockey Sean Levey | trainer Conrad Allen (14d 0/4) | headgear tb | last run 44 days | form 258148 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 36.00
    comment: Tyger Bay won three starts back and was a fourth two outings ago, and he has run over today's trip and on this going before, so the 44-day break may sharpen him up.
    DATA: model 7.8% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 16 Sep Yarmouth Flat 6f Good To Soft 1/12; 5 Oct Kempton Flat 6f Standard To Slow 4/9; 17 Oct Catterick Flat 6f Good 8/10 fig 65
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 65, 7 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Aged 9, older than most of this field

## 6:15 Kempton (AW) | race_id rac_32306005992 | Try Unibet's New Improved Acca Boosts Handicap Stakes
Flat | Class 6 | 6f | going Standard To Slow | AW | 10 runners | rating band 0-65 | age 3yo+
DATA pace: Lone leader - Early Release is the only habitual front-runner and may be allowed an easy lead.
- Pedros Dream (hrs_59186190) | 3yo G | 132lb | OR 62 | draw 2 | jockey Billy Loughnane | trainer Tony Carroll (14d 2/35) | headgear - | last run 32 days | form 9-5223 | MARKET 26.2% | 09:00 median 3.25 | Matchbook 3.50 | CHECK (skip line 3.09)
    comment: Pedros Dream is winless in his last five, though a third last time out and seconds two and three starts back show he's close, and he has run over today's trip and going.
    DATA: model 22.8% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 14 Sep Windsor Flat 5.1f Good To Soft 2/12; 8 Oct Bath Flat 5f Good 2/14; 29 Oct Bath Flat 5.5f Soft 3/12 fig 66
    DATA for: Best recent form figure 66, 4 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +2.6% vs that field (finished strongly); Good recent finishing positions
- Generous Rascal (hrs_54494279) | 3yo G | 135lb | OR 65 | draw 1 | jockey Sean Levey | trainer Dylan Cunha (14d 2/16) | headgear - | last run 33 days | form 575027 | MARKET 21.2% | 09:00 median 4.00 | Matchbook 4.60
    comment: Generous Rascal returned from a second two starts back with a seventh last time out, but he has run over today's trip and going and arrives fresh after 33 days off.
    DATA: model 8.8% | style Held up (led 4% of runs) | runs in data 10 | last 3: 19 Aug Kempton Flat 7f Standard To Slow 10/10; 23 Sep Kempton Flat 6f Standard To Slow 2/11; 28 Oct Kempton (AW) Flat 7f Standard / Slow 7/13 fig 59
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Staniel Cay (hrs_53994080) | 3yo G | 130lb | OR 60 | draw 5 | jockey Kieren Fox | trainer Charlie Pike (14d 0/7) | headgear - | last run 41 days | form 134566 | MARKET 10.3% | 09:00 median 8.50 | Matchbook 9.20
    comment: The main risk is a 41-day break combined with 130 lb and a declining run of form.
    DATA: model 8.4% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 8 Sep Leicester Flat 5f Good To Soft 5/11; 17 Sep Southwell Flat 6.1f Standard 6/13; 20 Oct Newcastle (AW) Flat 5f Standard 6/13 fig 56
    DATA against: Best recent form figure 56, 6 lb below field average
- Macarone (hrs_35713769) | 5yo G | 135lb | OR 65 | draw 4 | jockey Ben Ffrench Davis(5) | trainer Grace Harris (14d 0/11) | headgear - | last run 9 days | form 111116 | MARKET 10.2% | 09:00 median 8.50 | Matchbook 8.80
    comment: Carrying 135 lb from stall four, he's hard to fancy.
    DATA: model 24.9% | style Midfield (led 3% of runs) | runs in data 17 | last 3: 19 Oct Wolverhampton (AW) Flat 6f Standard 1/13 fig 57; 2 Nov Wolverhampton (AW) Flat 6f Standard 1/10 fig 63; 21 Nov Lingfield (AW) Flat 6f Standard 6/10 fig 61
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days
- Tactical Plan (hrs_40899642) | 4yo G | 129lb | OR 59 | draw 8 | jockey Cieren Fallon | trainer Martin Dunne (14d 1/5) | headgear - | last run 25 days | form 440854 | MARKET 8.5% | 09:00 median 9.00 | Matchbook 12.50
    comment: The risk is that he's yet to win in his last six starts, with a fifth and an eighth also in that run.
    DATA: model 6.7% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 8 Oct Ayr Flat 7.2f Heavy 8/10; 20 Oct Yarmouth Flat 6f Soft 5/8 fig 58; 5 Nov Chelmsford (AW) Flat 6f Standard 4/10 fig 57
    DATA for: Trainer 20% wins (1/5), last 14 days
- Early Release (hrs_41269263) | 4yo G | 134lb | OR 64 | draw 12 | jockey Charles Bishop | trainer David Evans (14d 0/10) | headgear - | last run 26 days | form 156863 | MARKET 7.4% | 09:00 median 10.00 | Matchbook 15.00
    comment: Third last time out is a step up on a run of sixth, eighth and sixth before it, and he has run over today's trip and going, but 134 lb from stall 12 is a big ask.
    DATA: model 4.6% | style Leader (led 72% of runs) | runs in data 11 | last 3: 2 Oct Wolverhampton Flat 6.1f Standard 8/10; 23 Oct Wolverhampton (AW) Flat 6f Standard 6/7 fig 57; 4 Nov Kempton (AW) Flat 6f Standard / Slow 3/11 fig 67
    DATA for: Best recent form figure 67, 5 lb above field average; Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Preferred (hrs_60250176) | 3yo F | 130lb | OR 60 | draw 9 | jockey Hector Crouch | trainer James Tate (14d 0/8) | headgear p (1st time) | last run 25 days | form 345627 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 18.50
    comment: She has run over today's trip and is fit after 25 days, but 130 lb from stall 9 is a lot to carry.
    DATA: model 10.8% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 5 Oct Wolverhampton Flat 6.1f Standard 6/11; 26 Oct Kempton (AW) Flat 6f Standard / Slow 2/12 fig 71; 5 Nov Chelmsford (AW) Flat 6f Standard 7/10 fig 49
    DATA for: Best recent form figure 71, 9 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Gelato (hrs_53181380) | 3yo F | 134lb | OR 64 | draw 3 | jockey Taryn Langley(5) | trainer Adrian Wintle (14d 0/5) | headgear - | last run 32 days | form -61554 | MARKET 4.4% | 09:00 median 19.25 | Matchbook 24.00
    comment: Gelato arrives fit enough after 32 days, a fourth last time out and a winner four starts back, and she has run over today's trip. But two fifths before that and a hefty 134 lb leave her a midfield type, from stall three.
    DATA: model 6.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 4 Aug Ffos Las Flat 8f Good 5/5; 4 Sep Haydock Flat 7f Heavy 5/10; 29 Oct Bath Flat 5.5f Soft 4/12 fig 69
    DATA for: Best recent form figure 69, 7 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +3.0% vs that field (finished strongly); Has won at this trip or further
- Fresh Fade (hrs_52897187) | 3yo G | 130lb | OR 60 | draw 7 | jockey Alistair Rawlinson | trainer Michael Attwater (14d 1/12) | headgear - | last run 28 days | form 605607 | MARKET 4.3% | 09:00 median 19.00 | Matchbook 23.00
    comment: Fresh Fade is winless in his last six, finishing seventh last time out after a run of sixth, fifth and unplaced efforts, and he returns after 28 days.
    DATA: model 5.0% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 27 Sep Epsom Downs Flat 7f Good 6/10; 15 Oct Brighton Flat 8f Good 11/14 fig 51; 2 Nov Chelmsford (AW) Flat 7f Standard 7/13 fig 56
    DATA against: Best recent form figure 56, 6 lb below field average; Poor recent finishing positions
- Royal Jet (hrs_31069367) | 6yo G | 131lb | OR 61 | draw 6 | jockey Molly Gunn(5) | trainer Tony Carroll (14d 2/35) | headgear - | last run 14 days | form 617909 | MARKET 1.9% | 09:00 median 50.50 | Matchbook 55.00
    comment: Royal Jet has finished ninth, unplaced, ninth and seventh in his last four runs, so the win five starts back looks a distant memory, though he's fit after 14 days and has run over today's trip and going.
    DATA: model 1.9% | style Held up (led 4% of runs) | runs in data 11 | last 3: 17 Oct Southwell (AW) Flat 7f Standard 9/9 fig 28; 4 Nov Kempton (AW) Flat 8f Standard / Slow 12/13 fig 25; 16 Nov Wolverhampton (AW) Flat 7f Standard 9/11 fig 53
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 53, 9 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions; Aged 6, older than most of this field
