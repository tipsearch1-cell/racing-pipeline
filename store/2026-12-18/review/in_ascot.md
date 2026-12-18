# Card review packet: Ascot, 2026-12-18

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
{"meeting": "ascot", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:45 Ascot | race_id rac_32307973984 | Howden Conditional Jockeys' Handicap Hurdle Race
Hurdle | Class 3 | 2m5f146y | going Good | Turf | 14 runners | rating band 0-130 | age 4yo+
DATA pace: Even - Two likely leaders (Idaho Fire, Amatchmadeinheaven). A fair, even gallop is most likely.
- Zarakerjack (hrs_49821576) | 4yo G | 155lb | OR 111 | draw 0 | jockey Freddie Mitchell | trainer Jamie Moore & Josh Moore (14d 4/22) | headgear - | last run 18 days | form 3P-131 | MARKET 23.4% | 09:00 median 3.50 | Matchbook 4.00 | CHECK (skip line 3.32)
    comment: Winner last time out and three starts back, with a third in between, Zarakerjack arrives fit after 18 days and has run over today's trip and going.
    DATA: model 6.0% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 5 Nov Newbury Hurdle 16.5f Good To Soft 1/16 fig 103; 14 Nov Windsor Hurdle 16f Good 3/10 fig 103; 30 Nov Plumpton Hurdle 20.5f Good To Soft 1/9 fig 103
    DATA for: Last-run finishing speed +5.1% vs that field (finished strongly); Good recent finishing positions; Carries 5 lb less than average
    DATA against: Best recent form figure 103, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 111, 5 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Burano Murano (hrs_47192117) | 4yo G | 153lb | OR 109 | draw 0 | jockey Murray Dodd(3) | trainer Venetia Williams (14d 3/19) | headgear - | last run 12 days | form 711-2 | MARKET 11.7% | 09:00 median 6.50 | Matchbook 8.40
    comment: Burano Murano arrives in fine heart, second last time out and a winner two and three starts back, and he's fresh enough after 12 days with experience of today's going.
    DATA: model 8.9% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 19 Feb Huntingdon Hurdle 15.8f Heavy 1/9; 26 Feb Ludlow Hurdle 15.8f Good To Soft 1/7; 6 Dec Huntingdon Hurdle 16f Good 2/5 fig 114
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 109, 7 lb below field average
- Amatchmadeinheaven (hrs_50622397) | 5yo G | 154lb | OR 110 | draw 0 | jockey Amber Jackson-Fennell(8) | trainer Nigel & Willy Twiston-Davies (14d 5/23) | headgear - | wind surgery | last run 40 days | form 14-4P2 | MARKET 10.9% | 09:00 median 7.50 | Matchbook 8.40
    comment: Runner-up last time out and a winner five starts back, but he was pulled up two starts back and had two fourth-place efforts before that.
    DATA: model 6.6% | style Leader (led 72% of runs) | runs in data 5 | last 3: 3 Jun Warwick Hurdle 19f Good 4/5; 10 Oct Chepstow Hurdle 23.6f Good To Soft PU/17; 8 Nov Sandown Hurdle 20f Good To Soft 2/8 fig 105
    DATA for: Trainer 22% wins (5/23), last 14 days; Carries 6 lb less than average
    DATA against: Best recent form figure 105, 6 lb below field average; Official rating 110, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Grenadier Jed (hrs_38339770) | 6yo G | 164lb | OR 120 | draw 0 | jockey Daniel Sansom | trainer Seamus Mullins (14d 1/7) | headgear - | last run 300 days | form /1F23- | MARKET 10.0% | 09:00 median 7.00 | Matchbook 10.50
    comment: Grenadier Jed returned to form with a third last time out and a second two starts back, having won four starts back, but he has been off for 300 days and has run over today's trip before.
    DATA: model 11.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 27 Jan Chepstow Hurdle 19.5f Soft 2/10; 21 Feb Kempton Hurdle 21f Good To Soft 3/9
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 300-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Moab (hrs_32808923) | 6yo G | 154lb | OR 110 | draw 0 | jockey Charlie Bell(10) | trainer Henrietta C Knight (14d 1/8) | headgear - | last run 18 days | form 3-1322 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 9.40
    comment: Moab arrives in solid form, second last time out and again two starts back, with a win four starts back, and he has run over today's trip and going after 18 days off.
    DATA: model 9.6% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 15 Oct Fontwell Hurdle 19f Good To Soft 3/5 fig 108; 8 Nov Sandown Hurdle 20f Good 2/6 fig 110; 30 Nov Plumpton Hurdle 20.5f Good To Soft 2/9 fig 107
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 110, 6 lb below field average
- Idaho Fire (hrs_51618854) | 5yo G | 162lb | OR 118 | draw 0 | jockey Toby McCain-Mitchell | trainer James Owen (14d 7/36) | headgear p (1st time) | last run 25 days | form -31163 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 13.50
    comment: He has run on today's going and returns after 25 days.
    DATA: model 11.4% | style Leader (led 43% of runs) | runs in data 7 | last 3: 26 Jul Uttoxeter Hurdle 23.3f Good 1/9; 24 Oct Cheltenham Hurdle 24f Good 6/19 fig 115; 23 Nov Kempton Hurdle 24.5f Good 3/5 fig 111
    DATA for: Has won at this trip or further; Good recent finishing positions; First-time headgear
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Valadon (hrs_37702210) | 6yo G | 159lb | OR 115 | draw 0 | jockey Ciaran O'Shea(3) | trainer Harry Fry (14d 2/7) | headgear tp (1st time) | wind surgery | last run 41 days | form 4132-P | MARKET 5.7% | 09:00 median 12.00 | Matchbook 19.50
    comment: Valadon was pulled up last time out, but he was second two starts back and third three starts back, with a win four starts back, and he has run over today's trip and going before.
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 23 Mar Wincanton Hurdle 19.8f Good 3/8; 24 Apr Fontwell Hurdle 21.7f Good 2/6; 7 Nov Uttoxeter Chase 20f Good PU/7
    DATA for: Trainer 29% wins (2/7), last 14 days; First-time headgear
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Gooloogong (hrs_32554151) | 6yo G | 164lb | OR 120 | draw 0 | jockey Calum Hogan | trainer George Baker (14d 1/8) | headgear - | last run 69 days | form 1/100- | MARKET 5.5% | 09:00 median 15.00 | Matchbook 17.50
    comment: The main risk is a 69-day absence, with two unplaced runs since those wins and 164 lb to carry.
    DATA: model 7.5% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 29 Aug Goodwood Flat 14f Soft 1/9; 19 Sep Newmarket Flat 18f Good 5/6; 10 Oct Newmarket Flat 18f Good 9/29
- St Faz (hrs_32290839) | 6yo G | 164lb | OR 120 | draw 0 | jockey Oakley Brown(3) | trainer Adrian Keatley (14d 1/4) | headgear tb (1st time) | last run 36 days | form 746-P3 | MARKET 5.4% | 09:00 median 15.00 | Matchbook 18.00
    comment: St Faz was third last time out, but he was pulled up two starts back and is yet to win in his last five, so consistency is the issue.
    DATA: model 4.2% | style Prominent (led 23% of runs) | runs in data 11 | last 3: 27 Jun Newcastle Flat 16.3f Standard To Slow 9/20; 18 Jul Market Rasen Chase 21.4f Good PU/13; 12 Nov Market Rasen Hurdle 16.5f Good To Soft 3/7 fig 118
    DATA for: Best recent form figure 118, 7 lb above field average; First-time headgear
    DATA against: Race comments mention jumping mistakes in 3 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Ballykinlar (hrs_37890566) | 7yo G | 163lb | OR 119 | draw 0 | jockey Shane Fenelon | trainer Mickey Bowen (14d 1/17) | headgear t | last run 35 days | form 0-337F | MARKET 2.9% | 09:00 median 23.00 | Matchbook 42.00
    comment: The one concern is a fall last time out, plus 163 lb to carry.
    DATA: model 5.2% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 10 Oct Hexham Chase 20.1f Good 3/4; 24 Oct Cheltenham Chase 20f Good 7/9; 13 Nov Southwell Chase 26f Good F/5
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Tiger Orchid (hrs_20496182) | 11yo G | 160lb | OR 116 | draw 0 | jockey Jack Stenhouse(3) | trainer Stuart Edmunds (14d 0/5) | headgear b | last run 41 days | form 315633 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    comment: Tiger Orchid arrives with back-to-back thirds and a win five starts back, and he has run over today's trip and going, but 41 days off and 160 lb in the saddle temper the case.
    DATA: model 7.0% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 22 Jul Worcester Chase 23f Good 6/9; 25 Sep Worcester Hurdle 23f Good 3/9; 7 Nov Uttoxeter Hurdle 23.5f Good 3/9 fig 115
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Aged 11, older than most of this field
- Loup de Maulde (hrs_26274374) | 9yo G | 162lb | OR 118 | draw 0 | jockey Troy Walsh(7) | trainer Robbie Llewellyn (14d 2/4) | headgear t | last run 209 days | form 7432-7 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 46.00
    comment: Back after 209 days off, Loup de Maulde was seventh last time out, though a second two starts back and a third three starts back show he can get involved, and he has run on today's going.
    DATA: model 8.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 1 Apr Wincanton Chase 25.1f Good 3/5; 24 Apr Chepstow Chase 26.2f Good 2/6; 23 May Cartmel Chase 25.5f Good 7/8
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Returns from a 209-day break
- Insurrection (hrs_33275046) | 9yo G | 168lb | OR 124 | draw 0 | jockey Nathan Andrews(10) | trainer Nick Scholfield (14d 1/6) | headgear tp | last run 20 days | form 803-70 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 50.00
    comment: Insurrection is yet to win in his last five starts, but a third three starts back shows he can get involved, and he returns fresh after 20 days with experience of today's trip and going.
    DATA: model 5.3% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 16 Apr Hereford Chase 20.9f Good 3/5; 7 Nov Aintree Chase 20f Good To Soft 7/11; 28 Nov Newbury Hurdle 20.5f Good To Soft 10/17
    DATA for: Official rating 124, 8 lb above field average
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Carries 8 lb more than average
- Tonaghneave Well (hrs_41191346) | 6yo G | 163lb | OR 119 | draw 0 | jockey Isabelle Ryder | trainer Jim & Suzi Best (14d 1/8) | headgear - | last run 32 days | form 93P60P | MARKET 0.6% | 09:00 median 81.00 | Matchbook 440.00
    comment: The risk is obvious: he has pulled up in two of his last four outings.
    DATA: model 1.2% | style Held up (led 4% of runs) | runs in data 7 | last 3: 21 Oct Fontwell Hurdle 19f Soft 6/7; 2 Nov Plumpton Hurdle 20.5f Good 12/12; 16 Nov Plumpton Hurdle 20.5f Good To Soft PU/10
    DATA against: Poor recent finishing positions; Pulled up in 2 of its last 5 jumps runs

## 1:15 Ascot | race_id rac_32307975921 | Howden Maiden Hurdle Race (GBB Race)
Hurdle | Class 3 | 2m5f146y | going Good | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Leader Allen (hrs_51491860) | 5yo G | 158lb | OR 124 | draw 0 | jockey Mr P. W. Mullins | trainer W. P. Mullins (14d 9/40) | headgear - | last run 20 days | form 152/22 | MARKET 41.7% | 09:00 median 2.20 | Matchbook 2.28
    DATA: model 36.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 1 Aug Galway Hurdle 16.8f Good To Yielding 2/19; 28 Nov Newcastle Hurdle 17f Good 2/10 fig 112
    DATA for: Best recent form figure 112, 4 lb above field average; Official rating 124, 7 lb above field average; Trainer 22% wins (9/40), last 14 days; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Jet Bay (hrs_17393455688) | 5yo G | 158lb | OR - | draw 0 | jockey James Bowen | trainer Mickey Bowen (14d 1/17) | headgear - | last run 28 days | form 1-32 | MARKET 20.1% | 09:00 median 4.33 | Matchbook 5.00
    DATA: model 14.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 22 Oct Ffos Las NH Flat 16f Soft 3/6 fig 101; 20 Nov Ascot Hurdle 19.5f Good 2/7 fig 111
    DATA for: Last-run finishing speed +4.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Vedivici (hrs_17395089026) | 4yo G | 158lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 4/17) | headgear - | last run 27 days | form 2-2 | MARKET 19.9% | 09:00 median 4.50 | Matchbook 4.90
    DATA: model 6.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Nov Ascot Hurdle 21.5f Good To Firm 2/6 fig 113
    DATA for: Best recent form figure 113, 5 lb above field average; Trainer 24% wins (4/17), last 14 days; Last-run finishing speed +3.4% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Not So Woolly (hrs_40859462) | 7yo G | 158lb | OR 113 | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 3/27) | headgear - | last run 13 days | form 25/3-2 | MARKET 13.1% | 09:00 median 7.00 | Matchbook 7.20
    DATA: model 13.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Dec Chepstow Hurdle 23.5f Good 2/8 fig 107
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Casper Charlie (hrs_64294993) | 5yo G | 158lb | OR 114 | draw 0 | jockey Daniel Sansom(3) | trainer Seamus Mullins (14d 1/7) | headgear - | last run 33 days | form 0-F22 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 38.00
    DATA: model 16.9% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 6 Jul Roscommon Hurdle 20.6f Good F/13; 4 Aug Roscommon Hurdle 20.2f Yielding To Soft 2/16; 15 Nov Fontwell Hurdle 17.5f Soft 2/13 fig 96
    DATA against: Best recent form figure 96, 12 lb below field average; Fell or unseated in 1 of its last 3 jumps runs
- Bedtime Bob (hrs_17396523151) | 5yo G | 158lb | OR - | draw 0 | jockey Shane Fenelon(5) | trainer Mickey Bowen (14d 1/17) | headgear - | last run 69 days | form 2P-1 | MARKET 1.9% | 09:00 median 29.00 | Matchbook 120.00
    DATA: model 8.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Seven Airs (hrs_62549200) | 4yo G | 158lb | OR - | draw 0 | jockey Adam Wedge | trainer Joe Hill (14d 0/1) | headgear - | last run 28 days | form 64-57 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 400.00
    DATA: model 3.4% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 28 Mar Uttoxeter NH Flat 15.8f Good To Soft 4/7; 31 Oct Ascot Hurdle 15.5f Good To Firm 5/5; 20 Nov Ascot Hurdle 19.5f Good 7/7
    DATA against: Last-run finishing speed -2.8% vs that field (faded)

## 1:45 Ascot | race_id rac_32307977858 | Howden Novices' Limited Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m0f172y | going Good | Turf | 4 runners | rating band - | age 4yo+
DATA pace: Lone leader - Fountains Blenhein is the only habitual front-runner and may be allowed an easy lead.
- Cinquenta (hrs_46295844) | 6yo G | 163lb | OR 130 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/19) | headgear - | last run 25 days | form 161-U1 | MARKET 32.2% | 09:00 median 2.88 | Matchbook 3.15
    comment: Cinquenta arrives in cracking nick, having won last time out and boasting three wins in his last five starts, with a fresh 25-day break behind him and experience of today's trip and going. The main risk is a weight of 163 lb, which asks plenty of him.
    DATA: model 28.1% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 12 Apr Ffos Las Hurdle 15.8f Good To Soft 1/12; 7 Nov Uttoxeter Chase 16f Good UR/4; 23 Nov Kempton Chase 18f Good 1/3 fig 122
    DATA for: Trainer 26% wins (5/19), last 14 days; Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Fell or unseated in 1 of its last 5 jumps runs
- Fountains Blenhein (hrs_48258917) | 7yo G | 164lb | OR 131 | draw 0 | jockey Sam Twiston-Davies | trainer Anthony Honeyball (14d 1/16) | headgear - | last run 14 days | form P225-1 | MARKET 29.6% | 09:00 median 3.25 | Matchbook 3.25
    DATA: model 33.0% | style Leader (led 63% of runs) | runs in data 6 | last 3: 23 Mar Kempton Hurdle 21f Good 2/5; 19 Apr Plumpton Hurdle 25f Good 5/10; 4 Dec Exeter Chase 17.5f Good 1/3 fig 125
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 5 jumps runs
- The Gray Ghost (hrs_41171844) | 7yo G | 157lb | OR 124 | draw 0 | jockey Charlie Price | trainer Robbie Llewellyn (14d 2/4) | headgear t | last run 33 days | form 44-214 | MARKET 24.7% | 09:00 median 3.75 | Matchbook 4.00
    comment: The Gray Ghost has been consistent, a fourth last time out following a win two starts back and a second three starts back, and he has run over today's trip and going before.
    DATA: model 18.1% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 4 Oct Uttoxeter Chase 16f Good 2/3; 31 Oct Ascot Chase 19f Good 1/5 fig 121; 15 Nov Cheltenham Chase 20f Good 4/8 fig 120
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs
- Cheesy Icon (hrs_48020014) | 6yo G | 155lb | OR 122 | draw 0 | jockey Robert Dunne | trainer Mel Rowley (14d 1/5) | headgear - | last run 41 days | form 523-21 | MARKET 13.5% | 09:00 median 7.00 | Matchbook 7.20
    comment: Cheesy Icon won last time out and has been placed in three of his last four runs before that, a consistent profile, and he has run over today's trip and going before.
    DATA: model 20.7% | style Unknown | runs in data 2 | last 3: 13 Oct Southwell Chase 15.8f Good 2/4; 7 Nov Uttoxeter Chase 16f Good 1/4 fig 117
    DATA for: Trainer 20% wins (1/5), last 14 days; Good recent finishing positions
    DATA against: Best recent form figure 117, 4 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 2:20 Ascot | race_id rac_32307979795 | Howden Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m5f13y | going Good | Turf | 10 runners | rating band 0-130 | age 4yo+
DATA pace: Even - Two likely leaders (Star of Affinity, Time To Bite). A fair, even gallop is most likely.
- Dig Deep (hrs_50906142) | 5yo G | 168lb | OR 130 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 4/17) | headgear - | last run 25 days | form 2651-1 | MARKET 19.6% | 09:00 median 4.33 | Matchbook 4.90 | CHECK (skip line 4.11)
    comment: Dig Deep arrives in cracking nick, a winner last time out and again two starts back, and he has run over today's trip after a 25-day break.
    DATA: model 13.1% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 23 Jan Doncaster Hurdle 19.4f Soft 5/13; 14 Mar Uttoxeter Hurdle 19.9f Soft 1/9; 23 Nov Bangor-on-Dee Chase 20.5f Good To Soft 1/11 fig 124
    DATA for: Best recent form figure 124, 5 lb above field average; Official rating 130, 7 lb above field average; Trainer 24% wins (4/17), last 14 days; Last-run finishing speed +4.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs
- Piping Rock (hrs_52055759) | 5yo G | 156lb | OR 118 | draw 0 | jockey Adam Wedge | trainer Emma Lavelle (14d 2/18) | headgear - | last run 34 days | form 3333-1 | MARKET 19.6% | 09:00 median 4.50 | Matchbook 4.70
    comment: Piping Rock won last time out and was third in each of the four runs before that, so he is consistent, and he has run over today's trip and going.
    DATA: model 14.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 9 Mar Plumpton Hurdle 20.5f Good To Soft 3/5; 24 Apr Chepstow Hurdle 19.5f Good 3/8; 14 Nov Windsor Chase 20f Good 1/5 fig 115
    DATA for: Good recent finishing positions
- Le Tiep's Sacre (hrs_46450180) | 5yo G | 156lb | OR 118 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 4/22) | headgear - | last run 279 days | form 331/5- | MARKET 12.6% | 09:00 median 7.00 | Matchbook 7.60
    DATA: model 7.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 14 Mar Kempton Hurdle 21f Good 5/13
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Returns from a 279-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Calimystic (hrs_40899782) | 7yo G | 165lb | OR 127 | draw 0 | jockey James Bowen | trainer Nicky Henderson (14d 5/26) | headgear - | last run 217 days | form P/11-4 | MARKET 11.0% | 09:00 median 7.50 | Matchbook 9.00
    comment: The one concern is a 217-day absence, which leaves fitness the main question.
    DATA: model 11.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 7 Mar Sandown Chase 24.2f Soft 1/8; 15 May Aintree Chase 25f Good 4/7
    DATA for: Has won at this trip or further
    DATA against: Returns from a 217-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Star of Affinity (hrs_34991026) | 7yo G | 161lb | OR 123 | draw 0 | jockey Freddie Gingell | trainer Joe Tizzard (14d 3/27) | headgear t | last run 28 days | form 214-11 | MARKET 10.9% | 09:00 median 8.00 | Matchbook 8.80
    comment: Star of Affinity arrives in cracking form, a winner last time out and again two starts back, with three wins in his last five, and he has run over today's trip and going before.
    DATA: model 13.2% | style Leader (led 29% of runs) | runs in data 4 | last 3: 9 Mar Stratford Chase 22.6f Soft 4/6; 28 Oct Newton Abbot Chase 21f Good To Soft 1/6 fig 114; 20 Nov Ascot Chase 24f Good 1/9 fig 120
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 4 runs
- Excello (hrs_32075428) | 7yo G | 163lb | OR 125 | draw 0 | jockey Jonathan Burke | trainer Anthony Honeyball (14d 1/16) | headgear t (1st time) | last run 190 days | form 0F90-P | MARKET 9.3% | 09:00 median 8.50 | Matchbook 11.50
    comment: The main risk is a 190-day absence combined with 163 lb on his back.
    DATA: model 7.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 12 Mar Cheltenham Chase 26.3f Good 9/23; 10 Apr Aintree Chase 21.1f Good To Soft 11/27; 11 Jun Worcester Chase 23f Good PU/8
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Returns from a 190-day break; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Dexperts Opinion (hrs_41190030) | 6yo G | 154lb | OR 116 | draw 0 | jockey Brendan Powell | trainer Mickey Bowen (14d 1/17) | headgear p | last run 27 days | form -12123 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.00
    comment: Dexperts Opinion arrives in cracking form, third last time out, a second two starts back and a winner three starts back, and he has run on today's going before.
    DATA: model 11.4% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 4 Sep Worcester Chase 23f Good 1/6; 18 Oct Sedgefield Chase 29f Good 2/7 fig 113; 21 Nov Haydock Chase 25.5f Good 3/6 fig 113
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 113, 6 lb below field average; Official rating 116, 7 lb below field average
- Golan Loop (hrs_41190128) | 6yo G | 160lb | OR 122 | draw 0 | jockey Harry Bannister | trainer Warren Greatrex (14d 3/18) | headgear p | wind surgery | last run 35 days | form 1P34-1 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 18.00
    comment: Golan Loop won last time out and has a third and a fourth in the two runs before that, with a win five starts back, so the form reads well and he has run over today's trip and going.
    DATA: model 9.3% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 7 Mar Hereford Chase 25.2f Good 3/4; 1 Apr Wincanton Chase 25.1f Good 4/5; 13 Nov Southwell Chase 26f Good 1/5 fig 115
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 4 jumps runs
- Time To Bite (hrs_18572358) | 11yo G | 159lb | OR 121 | draw 0 | jockey Bryan Carver | trainer Chris Honour (14d 1/8) | headgear b | last run 14 days | form 022352 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 48.00
    DATA: model 5.3% | style Leader (led 63% of runs) | runs in data 10 | last 3: 11 Oct Chepstow Hurdle 23.6f Good To Soft 3/10; 13 Nov Cheltenham Chase 20f Good 5/8 fig 114; 4 Dec Exeter Chase 19f Good 2/3 fig 119
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 11, older than most of this field
- Ballycamus (hrs_24494169) | 9yo G | 165lb | OR 127 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 5/23) | headgear p | last run 27 days | form 145-1P | MARKET 1.8% | 09:00 median 41.00 | Matchbook 75.00
    comment: Ballycamus won twice in his last five starts, including a victory two starts back, and he has run over today's trip and going before.
    DATA: model 7.3% | style Held up (led 5% of runs) | runs in data 4 | last 3: 21 Mar Newbury Chase 23.4f Good To Soft 5/7; 14 Oct Ffos Las Chase 24f Soft 1/6 fig 125; 21 Nov Ascot Chase 29.5f Good To Firm PU/8
    DATA for: Best recent form figure 125, 6 lb above field average; Trainer 22% wins (5/23), last 14 days; Has won at this trip or further
    DATA against: Pulled up in 1 of its last 4 jumps runs

## 2:55 Ascot | race_id rac_32307981732 | Give The Gift Of Ascot Membership Handicap Hurdle Race
Hurdle | Class 4 | 1m7f157y | going Good | Turf | 16 runners | rating band 0-120 | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Governors Rock, Jaminska, Prairie Diamond). A contested lead should set things up for horses coming from behind.
- The Hardest Geezer (hrs_37889761) | 7yo G | 168lb | OR 120 | draw 0 | jockey Jack Stenhouse(7) | trainer Philip Hobbs & Johnson White (14d 3/16) | headgear - | last run 33 days | form 44F-2S | MARKET 17.8% | 09:00 median 4.33 | Matchbook 5.10 | CHECK (skip line 4.11)
    comment: The Hardest Geezer showed his hand with a second two starts back and has run over today's trip and going, while 33 days off since slipping up should have him fresh.
    DATA: model 8.2% | style Unknown | runs in data 4 | last 3: 7 Feb Newbury Hurdle 16.3f Heavy F/15; 23 Oct Cheltenham Hurdle 16.5f Good To Soft 2/11 fig 121; 15 Nov Cheltenham Hurdle 16.5f Good SU/17
    DATA for: Best recent form figure 121, 13 lb above field average; Official rating 120, 9 lb above field average
    DATA against: Carries 9 lb more than average; Fell or unseated in 2 of its last 4 jumps runs
- Governors Rock (hrs_54304502) | 5yo G | 168lb | OR 120 | draw 0 | jockey James Bowen | trainer Warren Greatrex (14d 3/18) | headgear h | last run 36 days | form 00-191 | MARKET 15.5% | 09:00 median 4.50 | Matchbook 6.40
    DATA: model 6.6% | style Leader (led 72% of runs) | runs in data 5 | last 3: 4 Oct Uttoxeter Hurdle 15.8f Good 1/8; 23 Oct Cheltenham Hurdle 16.5f Good To Soft 9/10 fig 113; 12 Nov Hereford Hurdle 16f Good To Firm 1/12 fig 111
    DATA for: Best recent form figure 113, 5 lb above field average; Official rating 120, 9 lb above field average; Last-run finishing speed +4.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 9 lb more than average; Pace: likely to be taken on for the lead
- Lord Chamberlain (hrs_39392031) | 5yo G | 160lb | OR 112 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Ryan Hatch (14d 1/3) | headgear t | last run 48 days | form 13-533 | MARKET 11.6% | 09:00 median 6.50 | Matchbook 8.00
    comment: Consistent type who has finished third in two of his last three, including last time out, and has run over today's trip and going, but he's been placed without winning since a victory five starts back, and 48 days off plus 160 lb temper enthusiasm.
    DATA: model 6.7% | style Held up (led 5% of runs) | runs in data 8 | last 3: 28 May Market Rasen Hurdle 20.6f Good 5/7; 1 Jul Worcester Chase 16.5f Good 3/10; 31 Oct Ascot Hurdle 19.5f Good To Firm 3/9 fig 111
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
- Kapitein Kool (hrs_47685022) | 5yo G | 164lb | OR 116 | draw 0 | jockey Daniel Sansom(3) | trainer Seamus Mullins (14d 1/7) | headgear - | last run 34 days | form 70-334 | MARKET 10.1% | 09:00 median 8.00 | Matchbook 8.80
    comment: The main risk is 164 lb, a hefty burden for a gelding yet to win in his last five.
    DATA: model 11.0% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 9 Oct Chepstow Hurdle 19.5f Good To Soft 3/15; 23 Oct Cheltenham Hurdle 16.5f Good To Soft 3/11 fig 117; 14 Nov Windsor Hurdle 16f Good 4/10 fig 118
    DATA for: Best recent form figure 118, 10 lb above field average; Has won at this trip or further; Good recent finishing positions; Course: midfield runners have won 1.4× their fair share at 16f here
- Jaminska (hrs_32882276) | 7yo M | 160lb | OR 112 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 0/11) | headgear - | last run 40 days | form 76-622 | MARKET 6.6% | 09:00 median 11.00 | Matchbook 14.50
    comment: Jaminska arrives with back-to-back seconds, though she is yet to win in her last five starts and a 40-day break raises a fitness question.
    DATA: model 9.6% | style Leader (led 63% of runs) | runs in data 5 | last 3: 4 May Warwick Hurdle 16f Good 6/8; 9 Oct Chepstow Hurdle 16.1f Good To Soft 2/15; 8 Nov Sandown Hurdle 16f Good To Soft 2/7 fig 110
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Pace: likely to be taken on for the lead
- Moves Like Mason (hrs_46913545) | 6yo G | 149lb | OR 101 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 4/17) | headgear - | last run 34 days | form 774-27 | MARKET 6.4% | 09:00 median 11.00 | Matchbook 15.50
    comment: Winless in his last five, Moves Like Mason was only seventh last time out and has finished seventh in three of those outings, though a second two starts back shows some ability.
    DATA: model 5.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 4 Apr Huntingdon Hurdle 15.8f Good 4/8; 30 Oct Uttoxeter Hurdle 16f Good 2/10 fig 104; 14 Nov Windsor Hurdle 16f Good 7/10 fig 94
    DATA for: Trainer 24% wins (4/17), last 14 days; Carries 10 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 104, 4 lb below field average; Official rating 101, 10 lb below field average
- Goodwin Face (hrs_38188801) | 6yo G | 160lb | OR 112 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 5/20) | headgear - | last run 87 days | form 2-1192 | MARKET 6.2% | 09:00 median 12.00 | Matchbook 15.00
    DATA: model 7.8% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 26 Jun Cartmel Hurdle 17.2f Good 1/9; 28 Jun Cartmel Hurdle 17.2f Good 9/9; 22 Sep Fontwell Hurdle 17.7f Good 2/5
    DATA for: Trainer 25% wins (5/20), last 14 days; Last-run finishing speed +3.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Course: midfield runners have won 1.4× their fair share at 16f here
- Soul Limbo (hrs_40899754) | 6yo G | 155lb | OR 107 | draw 0 | jockey Bryan Carver | trainer Harry Fry (14d 2/7) | headgear p (1st time) | last run 46 days | form F713-2 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 19.00
    comment: Soul Limbo arrives in good heart, second last time out, a third two starts back and a winner three starts back, and he has run over today's trip and going before.
    DATA: model 5.8% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 26 Sep Haydock Flat 14f Heavy 7/9; 2 Nov Plumpton Hurdle 16f Good 2/6 fig 107
    DATA for: Trainer 29% wins (2/7), last 14 days; First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Course: prominent racers have won 0.7× their fair share at 16f here
- St Pancras (hrs_40514320) | 5yo G | 169lb | OR 121 | draw 0 | jockey Cian Murphy(10) | trainer Jamie Moore & Josh Moore (14d 4/22) | headgear - | last run 40 days | form 1216/6 | MARKET 4.5% | 09:00 median 13.00 | Matchbook 29.00
    comment: The risk is two sixths on his last two outings after a 40-day break, with 169 lb to carry.
    DATA: model 4.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 8 Nov Sandown Hurdle 16f Good To Soft 6/7
    DATA for: Official rating 121, 10 lb above field average; Course: midfield runners have won 1.4× their fair share at 16f here
    DATA against: Carries 10 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Prince Vinny (hrs_58412116) | 4yo G | 161lb | OR 113 | draw 0 | jockey Adam Wedge | trainer Emma Lavelle (14d 2/18) | headgear - | last run 29 days | form 686-25 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 34.00
    comment: Prince Vinny was fifth last time out and a second two starts back, though he is winless in his last five and has run to just a sixth, an eighth and another sixth beyond that.
    DATA: model 4.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 22 Mar Exeter Hurdle 16.7f Good 6/9; 5 Oct Stratford Hurdle 16.3f Good To Firm 2/6; 19 Nov Warwick Hurdle 16f Soft 5/15 fig 102
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 102, 6 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Prairie Diamond (hrs_34153350) | 7yo G | 157lb | OR 109 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 1/13) | headgear tv | last run 32 days | form -P23U1 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 30.00
    comment: Won last time out, 32 days ago, and has run over today's trip and going, but the form is patchy, with an unseated and a pulled up in his last five starts.
    DATA: model 12.6% | style Leader (led 38% of runs) | runs in data 8 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 3/15; 26 Oct Hereford Hurdle 19.5f Good To Firm UR/12; 16 Nov Plumpton Hurdle 20.5f Good To Soft 1/12 fig 104
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 104, 4 lb below field average; Race comments mention jumping mistakes in 4 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Masked Mistress (hrs_47773817) | 5yo M | 151lb | OR 103 | draw 0 | jockey Sam Twiston-Davies | trainer Jim & Suzi Best (14d 1/8) | headgear - | last run 18 days | form 1034-3 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 42.00
    comment: Masked Mistress was third last time out, and a fourth two starts back and a third three starts back keep her ticking over.
    DATA: model 0.8% | style Held up (led 4% of runs) | runs in data 4 | last 3: 12 Feb Lingfield Flat 10f Standard 4/4; 20 Feb Southwell Flat 12.1f Standard 11/13; 30 Nov Plumpton Hurdle 16f Good To Soft 3/9 fig 102
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Carries 8 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 102, 6 lb below field average; Official rating 103, 8 lb below field average
- Jaycee Reidy (hrs_17393185551) | 5yo G | 151lb | OR 103 | draw 0 | jockey Caoilin Quinn | trainer Chris Gordon (14d 5/20) | headgear - | last run 21 days | form /1-544 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 42.00
    comment: Jaycee Reidy has finished fourth, fourth and fifth since a win four starts back, so he's been in the frame hunting rather than landing a blow, and he carries 151 lb off 103.
    DATA: model 5.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 3 Oct Fontwell Hurdle 17.7f Good 5/11; 3 Nov Lingfield Hurdle 16f Good 4/11 fig 100; 27 Nov Newbury Hurdle 16.5f Good To Soft 4/11
    DATA for: Trainer 25% wins (5/20), last 14 days; Carries 8 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 100, 8 lb below field average; Official rating 103, 8 lb below field average
- Imaginarium (hrs_32180393) | 7yo G | 168lb | OR 120 | draw 0 | jockey Robert Dunne | trainer Olly Murphy (14d 6/36) | headgear t | last run 318 days | form P1/82- | MARKET 2.0% | 09:00 median 34.00 | Matchbook 50.00
    comment: The main risk is a long 318-day absence, with 168 lb to carry.
    DATA: model 5.4% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 3 Jan Sandown Hurdle 16f Good 8/8; 3 Feb Taunton Hurdle 16.5f Heavy 2/7
    DATA for: Official rating 120, 9 lb above field average; Last-run finishing speed +5.1% vs that field (finished strongly); Course: midfield runners have won 1.4× their fair share at 16f here
    DATA against: Carries 9 lb more than average; Returns from a 318-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- He's A Latchico (hrs_22598401) | 8yo G | 157lb | OR 109 | draw 0 | jockey Tom Queally | trainer Jamie Moore & Josh Moore (14d 4/22) | headgear - | last run 24 days | form U3-587 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 60.00
    DATA: model 3.3% | style Held up (led 3% of runs) | runs in data 7 | last 3: 21 Oct Fontwell Hurdle 19f Soft 5/7; 6 Nov Fontwell Hurdle 19f Good 8/8; 24 Nov Southwell Hurdle 16f Good 7/8
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Reteti (hrs_30850470) | 6yo G | 149lb | OR 101 | draw 0 | jockey Marc Goldstein | trainer Sheena West (14d 1/6) | headgear h | last run 18 days | form 13344R | MARKET 1.2% | 09:00 median 67.00 | Matchbook 75.00
    comment: Reteti is hard to fancy after refusing last time out, and he has not won since a victory six starts back, though a fourth, another fourth and two thirds since show he can get involved.
    DATA: model 2.7% | style Held up (led 5% of runs) | runs in data 11 | last 3: 3 Nov Lingfield Chase 16f Good 4/8 fig 104; 16 Nov Plumpton Chase 17f Good 4/6 fig 102; 30 Nov Plumpton Chase 17f Good To Soft RR/6
    DATA for: Has won at this trip or further; Carries 10 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 104, 4 lb below field average; Official rating 101, 10 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs

## 3:30 Ascot | race_id rac_32307983669 | Scudamore Open National Hunt Flat Race (Listed Race) (GBB Race)
NH Flat | Class 1 | 1m7f157y | going Good | Turf | 10 runners | rating band - | age 4-5yo
DATA pace: Even - Two likely leaders (Canty's Cove, Helios Forlonge). A fair, even gallop is most likely.
- Ballycrystal Boy (hrs_17394066886) | 4yo G | 156lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/19) | headgear - | last run 55 days | form 1-1 | MARKET 37.1% | 09:00 median 2.38 | Matchbook 2.50
    comment: The main risk is 55 days since his last run, plus 156 lb on his back.
    DATA: model 18.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 24 Oct Cheltenham NH Flat 16.5f Good To Soft 1/10 fig 113
    DATA for: Trainer 26% wins (5/19), last 14 days; Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Course: prominent racers have won 0.7× their fair share at 16f here
- Don't Panic (hrs_17394940920) | 4yo G | 156lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 3/26) | headgear - | last run 44 days | form 1 | MARKET 18.1% | 09:00 median 4.50 | Matchbook 5.50
    comment: The main risk is the 156 lb he carries, which is a stiff burden to shoulder.
    DATA: model 17.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow NH Flat 16f Good To Soft 1/13 fig 112
    DATA for: Last-run finishing speed +16.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Course: prominent racers have won 0.7× their fair share at 16f here
- Power Steering (hrs_65069039) | 4yo G | 156lb | OR - | draw 0 | jockey Jonathan Burke | trainer Harry Fry (14d 2/7) | headgear - | last run 28 days | form 21 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.40
    DATA: model 10.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 26 May Ballinrobe NH Flat 16.1f Good 2/9; 20 Nov Ascot NH Flat 15.5f Good 1/6 fig 111
    DATA for: Trainer 29% wins (2/7), last 14 days; Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Course: prominent racers have won 0.7× their fair share at 16f here
- Helios Forlonge (hrs_17394110692) | 4yo G | 156lb | OR - | draw 0 | jockey James Bowen | trainer Olly Murphy (14d 6/36) | headgear - | last run 35 days | form 2-1 | MARKET 8.7% | 09:00 median 10.00 | Matchbook 11.00
    comment: Won last time out and second the start before, Helios Forlonge arrives fresh after 35 days with experience of today's trip and going.
    DATA: model 7.0% | style Leader (led 57% of runs) | runs in data 1 | last 3: 13 Nov Southwell NH Flat 16f Good 1/7 fig 114
    DATA for: Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Orderly Watch (hrs_17395021231) | 4yo G | 156lb | OR - | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 5/20) | headgear - | last run 228 days | form 2 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 13.00
    comment: Unexposed gelding who finished second on his only recent start, though he returns after 228 days off and may need the run. He carries 156 lb, and with so little form to go on, he could still have improvement in him.
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (5/20), last 14 days
    DATA against: Returns from a 228-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Still Game (hrs_17393776932) | 4yo G | 156lb | OR - | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 18/93) | headgear - | last run 64 days | form 1 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 24.00
    comment: Still Game won last time out and has run over today's trip, but he returns after 64 days carrying 156 lb, a hefty burden to shoulder off a break.
    DATA: model 10.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 15 Oct Perth NH Flat 16f Soft 1/4 fig 106
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 106, 4 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Colombe d'Or (hrs_17394734406) | 4yo G | 156lb | OR - | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 3/27) | headgear - | last run 48 days | form 3 | MARKET 3.3% | 09:00 median 23.00 | Matchbook 36.00
    comment: He has run over today's trip, but 48 days off and 156 lb are a lot to ask.
    DATA: model 9.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 31 Oct Ascot NH Flat 15.5f Good To Firm 3/9 fig 107
    DATA for: Last-run finishing speed +4.7% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- One For Snowy (hrs_59895668) | 5yo G | 156lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Adrian Wintle (14d 0/5) | headgear h | last run 40 days | form 712-1 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 36.00
    comment: One For Snowy arrives in cracking form, a winner last time out, a second two starts back and another win three starts back, and he has run over today's trip.
    DATA: model 11.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 1 Mar Huntingdon NH Flat 15.8f Good To Soft 2/12; 8 Nov Sandown NH Flat 16f Good To Soft 1/6 fig 112
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Dennis's Honor (hrs_64488046) | 4yo G | 156lb | OR - | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 1/14) | headgear - | last run 28 days | form 223 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 36.00
    comment: Third last time out, with a second two starts back and another second three starts back, Dennis's Honor is consistent but yet to win in his last three, and he has run over today's trip and going.
    DATA: model 3.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 9 May Warwick NH Flat 16f Good 2/5; 24 Oct Cheltenham NH Flat 16.5f Good To Soft 2/10 fig 109; 20 Nov Ascot NH Flat 15.5f Good 3/6 fig 105
    DATA for: Good recent finishing positions
- Canty's Cove (hrs_49974421) | 5yo G | 156lb | OR - | draw 0 | jockey Ben Godfrey | trainer Kayley Woollacott (14d 2/6) | headgear - | last run 334 days | form 2P/15- | MARKET 1.5% | 09:00 median 51.00 | Matchbook 75.00
    comment: The big risk is a 334-day absence, and 156 lb is a hefty burden to carry.
    DATA: model 4.9% | style Leader (led 57% of runs) | runs in data 1 | last 3: 18 Jan Windsor NH Flat 16f Soft 5/6
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Returns from a 334-day break; Lightly raced: 1 run in our data, so the model has little to go on
