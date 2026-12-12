# Card review packet: Doncaster, 2026-12-12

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
{"meeting": "doncaster", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:50 Doncaster | race_id rac_32307375451 | bet365 Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m3f88y | going Good | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Lone leader - Hang Out is the only habitual front-runner and may be allowed an easy lead.
- Jet Bay (hrs_17393455688) | 5yo G | 154lb | OR - | draw 0 | jockey James Bowen | trainer Mickey Bowen (14d 0/15) | headgear - | last run 22 days | form 1-32 | MARKET 47.3% | 09:00 median 1.83 | Matchbook 1.93
    DATA: model 15.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 22 Oct Ffos Las NH Flat 16f Soft 3/6 fig 101; 20 Nov Ascot Hurdle 19.5f Good 2/7 fig 111
    DATA for: Best recent form figure 111, 8 lb above field average; Last-run finishing speed +4.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- The Perfect Poet (hrs_62101529) | 5yo G | 161lb | OR - | draw 0 | jockey Callum Pritchard | trainer Ben Pauling (14d 3/20) | headgear - | last run 39 days | form 10-1 | MARKET 23.6% | 09:00 median 3.50 | Matchbook 4.00
    DATA: model 23.2% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 14 Mar Fontwell NH Flat 17.7f Soft 1/5; 11 Apr Aintree NH Flat 16.9f Good To Soft 16/20; 3 Nov Lingfield Hurdle 16f Good 1/11 fig 112
    DATA for: Best recent form figure 112, 9 lb above field average; Last-run finishing speed +3.9% vs that field (finished strongly); Good recent finishing positions
- Hang Out (hrs_17394658267) | 5yo G | 161lb | OR - | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 3/25) | headgear - | last run 31 days | form 1-1 | MARKET 11.8% | 09:00 median 6.50 | Matchbook 8.80
    DATA: model 11.1% | style Leader (led 57% of runs) | runs in data 1 | last 3: 11 Nov Bangor-on-Dee Hurdle 16.5f Good 1/7 fig 119
    DATA for: Best recent form figure 119, 16 lb above field average; Last-run finishing speed +3.4% vs that field (finished strongly); Pace: may get an uncontested lead
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Neptunes Staircase (hrs_37276232) | 6yo G | 154lb | OR - | draw 0 | jockey Brian Hughes | trainer Adrian Keatley (14d 2/6) | headgear t | last run 59 days | form - | MARKET 11.3% | 09:00 median 6.50 | Matchbook 9.20
    DATA: model 11.4% | style Held up (led 3% of runs) | runs in data 4 | last 3: 31 Aug Roscommon Flat 12.1f Good To Yielding 13/15; 28 Sep Down Royal Flat 12.9f Good To Yielding 5/14; 14 Oct Nottingham Flat 16f Good To Soft 5/10 fig 70
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: First run over hurdles in our data
- Killygowan (hrs_52055262) | 5yo G | 154lb | OR - | draw 0 | jockey Jonathan Burke | trainer Mel Rowley (14d 0/5) | headgear - | last run 22 days | form 25 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 46.00
    DATA: model 11.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 May Perth NH Flat 16.2f Good To Soft 2/8; 20 Nov Chepstow NH Flat 16f Soft 5/10 fig 100
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Doagh (hrs_17395447818) | 5yo G | 154lb | OR - | draw 0 | jockey Charlie Todd | trainer Mickey Bowen (14d 0/15) | headgear - | last run 11 days | form 15 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 220.00
    DATA: model 3.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Dec Sedgefield Hurdle 20f Good 5/5 fig 94
    DATA against: Best recent form figure 94, 9 lb below field average; Trainer 0 wins from 15 runs, last 14 days; Last-run finishing speed -3.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Sammy Baloo (hrs_17396507506) | 6yo G | 154lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Tim Easterby (14d 1/11) | headgear - | last run - days | form - | MARKET 0.6% | 09:00 median 101.00 | Matchbook 310.00
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Zains Hope (hrs_62615091) | 5yo G | 154lb | OR - | draw 0 | jockey Tom Midgley(3) | trainer Nick Kent (14d 0/1) | headgear - | last run 30 days | form 5-6 | MARKET 0.6% | 09:00 median 126.00 | Matchbook 360.00
    DATA: model 4.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 17 Mar Wetherby NH Flat 16f Good To Soft 5/9; 12 Nov Market Rasen Hurdle 20.5f Good To Soft 6/9 fig 94
    DATA against: Best recent form figure 94, 9 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Nymphaea (hrs_46384135) | 4yo F | 147lb | OR - | draw 0 | jockey William Shanahan(5) | trainer Jennie Candlish (14d 9/32) | headgear p | last run 10 days | form 08 | MARKET 0.6% | 09:00 median 151.00 | Matchbook 180.00
    DATA: model 4.3% | style Midfield (led 4% of runs) | runs in data 17 | last 3: 24 Oct Southwell (AW) Flat 12f Standard 11/14; 21 Nov Huntingdon Hurdle 16f Good 13/13; 2 Dec Catterick Hurdle 15.5f Good 8/8
    DATA for: Trainer 28% wins (9/32), last 14 days
    DATA against: Poor recent finishing positions
- Regal Thunder (hrs_52236436) | 5yo G | 154lb | OR - | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/16) | headgear - | last run 15 days | form 33-655 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 340.00
    DATA: model 6.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 27 Oct Newcastle NH Flat 17f Good 6/9 fig 92; 5 Nov Newcastle Hurdle 20.5f Good 5/8; 27 Nov Doncaster Hurdle 21f Good 5/5
    DATA against: Best recent form figure 92, 11 lb below field average; Last-run finishing speed -2.0% vs that field (faded)

## 12:21 Doncaster | race_id rac_32307377388 | bet365 Novices' Limited Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m0f78y | going Good | Turf | 5 runners | rating band 0-130 | age 4yo+
DATA pace: Lone leader - Spadestep is the only habitual front-runner and may be allowed an easy lead.
- Gaelic Rover (hrs_49578116) | 5yo G | 164lb | OR 125 | draw 0 | jockey Brian Hughes | trainer Ruth Jefferson (14d 0/2) | headgear - | last run 17 days | form 21F3-1 | MARKET 39.1% | 09:00 median 2.25 | Matchbook 2.56
    comment: Gaelic Rover heads here in cracking nick, a winner last time out and again four starts back, with a third two starts back in between, and he returns after just 17 days.
    DATA: model 30.0% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 28 Feb Kelso Hurdle 18.1f Good To Soft F/10; 21 Mar Kelso Hurdle 20.9f Good To Soft 3/7; 25 Nov Wetherby Chase 15f Good 1/6 fig 122
    DATA for: Best recent form figure 122, 6 lb above field average; Official rating 125, 6 lb above field average; Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 6 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Clap of Thunder (hrs_37686873) | 6yo G | 159lb | OR 120 | draw 0 | jockey Jamie Brace(5) | trainer Nigel & Willy Twiston-Davies (14d 5/29) | headgear - | last run 26 days | form /43-41 | MARKET 20.0% | 09:00 median 4.50 | Matchbook 4.90
    comment: Clap of Thunder won last time out and has run over today's trip and going, while a fourth two starts back and a third before that show he's been running consistently; fresh enough after 26 days, he's a strong threat, though carrying 159 lb is the main risk.
    DATA: model 22.3% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 28 Oct Huntingdon Chase 20f Good 4/9 fig 112; 16 Nov Plumpton Chase 17f Good 1/6 fig 120
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Crest of Stars (hrs_47685050) | 5yo G | 153lb | OR 114 | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 4/15) | headgear t | last run 26 days | form 31-322 | MARKET 14.8% | 09:00 median 6.00 | Matchbook 6.80
    comment: Crest of Stars arrives in cracking nick, runner-up last time out and again two starts back, with a win four starts back, and he has run over today's trip and going before.
    DATA: model 14.3% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 20 May Warwick Hurdle 21f Good 3/7; 5 Nov Plumpton Chase 17f Good 2/3 fig 107; 16 Nov Plumpton Chase 17f Good 2/6 fig 116
    DATA for: Trainer 27% wins (4/15), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Official rating 114, 5 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Cheesy Icon (hrs_48020014) | 6yo G | 161lb | OR 122 | draw 0 | jockey Robert Dunne | trainer Mel Rowley (14d 0/5) | headgear - | last run 35 days | form 523-21 | MARKET 14.4% | 09:00 median 6.50 | Matchbook 6.60
    comment: Cheesy Icon arrives a last-time-out winner, with a second, a third and another second before that, and he has run over today's trip and on this going before.
    DATA: model 16.5% | style Unknown | runs in data 2 | last 3: 13 Oct Southwell Chase 15.8f Good 2/4; 7 Nov Uttoxeter Chase 16f Good 1/4 fig 117
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Spadestep (hrs_40647082) | 7yo G | 153lb | OR 114 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 3/37) | headgear t | wind surgery | last run 28 days | form 2225-4 | MARKET 11.7% | 09:00 median 7.50 | Matchbook 8.60
    comment: Spadestep is winless in his last five, with a fourth last time out and a fifth before that, so he has drifted from the three seconds earlier in the run.
    DATA: model 16.9% | style Leader (led 54% of runs) | runs in data 4 | last 3: 21 Feb Newcastle Chase 16.3f Good To Soft 2/6; 22 Mar Carlisle Chase 15.9f Good To Soft 5/12; 14 Nov Wetherby Chase 15f Good 4/4 fig 107
    DATA for: Carries 5 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 107, 9 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 114, 5 lb below field average

## 12:57 Doncaster | race_id rac_32307379325 | bet365 Pennine Handicap Steeple Chase (GBB Race)
Chase | Class 2 | 2m7f214y | going Good | Turf | 7 runners | rating band 0-150 | age 4yo+
DATA pace: Even - Two likely leaders (Cadell, Docpickedme). A fair, even gallop is most likely.
- Jasmin de Grugy (hrs_34361614) | 7yo G | 150lb | OR 129 | draw 0 | jockey Richie McLernon | trainer Anthony Honeyball (14d 4/15) | headgear tp | last run 36 days | form 4F1P-0 | MARKET 23.2% | 09:00 median 3.75 | Matchbook 4.20 | CHECK (skip line 3.56)
    comment: Hard to fancy after an unplaced run last time and a pulled up two starts back, with a fall four starts back adding to the worry, and he carries 150 lb.
    DATA: model 17.1% | style Held up (led 3% of runs) | runs in data 4 | last 3: 28 Feb Doncaster Chase 26f Soft 1/8; 2 May Punchestown Chase 31.3f Yielding PU/19; 6 Nov Aintree Chase 25f Good To Soft 11/12 fig 123
    DATA for: Trainer 27% wins (4/15), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 123, 7 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Last-run finishing speed -2.9% vs that field (faded); Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Docpickedme (hrs_21327649) | 10yo G | 150lb | OR 129 | draw 0 | jockey Charlie Maggs | trainer Richard Hobson (14d 0/4) | headgear tp | last run 14 days | form 141-01 | MARKET 20.6% | 09:00 median 4.33 | Matchbook 4.60
    comment: Docpickedme arrives in cracking form, a winner last time out and three wins in his last five starts, with a fresh 14-day gap and experience of today's trip and going.
    DATA: model 10.1% | style Leader (led 23% of runs) | runs in data 4 | last 3: 28 Feb Doncaster Hurdle 24.4f Soft 1/5; 5 Nov Newbury Hurdle 24.5f Good To Soft 12/16; 28 Nov Doncaster Hurdle 24.5f Good 1/3 fig 120
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 120, 10 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Alien Storm (hrs_28875294) | 8yo G | 158lb | OR 137 | draw 0 | jockey Jonathan Burke | trainer Charlie Longsdon (14d 6/16) | headgear - | last run 40 days | form 3-2F91 | MARKET 17.2% | 09:00 median 5.00 | Matchbook 5.70
    comment: The main risk is 158 lb off an official mark of 137 after 40 days off.
    DATA: model 17.0% | style Held up (led 3% of runs) | runs in data 6 | last 3: 28 Jun Uttoxeter Chase 24f Good F/13; 11 Oct Chepstow Hurdle 23.6f Good To Soft 9/10; 2 Nov Plumpton Chase 25.5f Good 1/6 fig 133
    DATA for: Trainer 38% wins (6/16), last 14 days; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Dartmoor Pirate (hrs_33774643) | 7yo G | 147lb | OR 126 | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 4/15) | headgear tp (1st time) | last run 36 days | form 11UP-P | MARKET 15.4% | 09:00 median 5.50 | Matchbook 6.60
    comment: Dartmoor Pirate is hard to fancy after being pulled up last time out and again two starts back, with an unseated rider three starts back, so the recent signs are poor.
    DATA: model 11.8% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 28 Feb Doncaster Chase 26f Soft UR/8; 2 May Punchestown Chase 24.5f Yielding PU/21; 6 Nov Aintree Chase 25f Good To Soft PU/12
    DATA for: Trainer 27% wins (4/15), last 14 days; Has won at this trip or further; Carries 8 lb less than average; First-time headgear
    DATA against: Official rating 126, 8 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 2 of its last 4 jumps runs
- Cadell (hrs_34845825) | 8yo G | 157lb | OR 136 | draw 0 | jockey Jack Power(5) | trainer Lucinda Russell & Michael Scudamore (14d 3/37) | headgear v | last run 35 days | form PPP3-1 | MARKET 8.7% | 09:00 median 9.50 | Matchbook 12.00
    comment: The risk is a patchy record, with three pulled-up efforts before that and 157 lb to carry after 35 days off.
    DATA: model 21.4% | style Leader (led 79% of runs) | runs in data 4 | last 3: 21 Mar Kelso Chase 26.2f Good To Soft PU/6; 20 Apr Kelso Chase 23.4f Good 3/6; 7 Nov Kelso Chase 23.5f Good 1/4 fig 133
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 2 of its last 4 jumps runs
- Hang In There (hrs_14995512) | 12yo G | 168lb | OR 147 | draw 0 | jockey Danny McMenamin | trainer Emma Lavelle (14d 1/15) | headgear - | last run 23 days | form 4-4P02 | MARKET 8.1% | 09:00 median 11.00 | Matchbook 12.00
    comment: Hang In There arrives in good heart after a second last time out, just 23 days ago, and has run over today's trip and on this going before.
    DATA: model 10.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 28 Jun Uttoxeter Chase 24f Good PU/13; 24 Oct Cheltenham Hurdle 24f Good 15/19; 19 Nov Warwick Chase 24f Soft 2/8 fig 147
    DATA for: Best recent form figure 147, 17 lb above field average; Official rating 147, 13 lb above field average; Last-run finishing speed +5.8% vs that field (finished strongly)
    DATA against: Carries 13 lb more than average; Pulled up in 1 of its last 5 jumps runs; Aged 12, older than most of this field
- King's Threshold (hrs_28294658) | 9yo G | 152lb | OR 131 | draw 0 | jockey Charlie Todd | trainer Emma Lavelle (14d 1/15) | headgear tv | last run 14 days | form 10-42P | MARKET 6.9% | 09:00 median 13.00 | Matchbook 14.00
    comment: The main risk is that he was pulled up last time out, and he carries 152 lb.
    DATA: model 12.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 2 May Uttoxeter Chase 24f Good 4/6; 7 Nov Uttoxeter Chase 24f Good 2/5 fig 126; 28 Nov Newbury Chase 22.5f Good PU/17
    DATA against: Best recent form figure 126, 4 lb below field average; Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs

## 1:30 Doncaster | race_id rac_32307381262 | bet365 Doncaster Mansion House Mares' Hurdle Race (Listed Race) (GBB Race)
Hurdle | Class 1 | 3m0f84y | going Good | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Lone leader - Paggane is the only habitual front-runner and may be allowed an easy lead.
- Lavida Adiva (hrs_35417116) | 7yo M | 158lb | OR 136 | draw 0 | jockey Brian Hughes | trainer Ruth Jefferson (14d 0/2) | headgear - | last run 15 days | form 327-27 | MARKET 24.1% | 09:00 median 3.75 | Matchbook 4.00 | CHECK (skip line 3.56)
    comment: Fit after 15 days off, Lavida Adiva has been placed in three of her last five, including a second two starts back, and she has run over today's trip and going before.
    DATA: model 10.5% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 11 Apr Aintree Hurdle 24.7f Good To Soft 7/11; 31 Oct Wetherby Hurdle 24f Good 2/3 fig 142; 27 Nov Newbury Hurdle 24.5f Good To Soft 7/8
    DATA for: Best recent form figure 142, 13 lb above field average; Official rating 136, 6 lb above field average
    DATA against: Last-run finishing speed -2.0% vs that field (faded)
- Park Princess (hrs_37631853) | 6yo M | 156lb | OR 135 | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 4/15) | headgear t | last run 35 days | form 71P2-3 | MARKET 23.1% | 09:00 median 3.88 | Matchbook 4.20
    comment: Park Princess arrives in good heart, third last time out and a second two starts back, with a win four starts back, and she has run over today's trip and on the going before. Carrying 156 lb off 135 after 35 days off, the weight looks the main risk.
    DATA: model 18.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 13 Mar Cheltenham Hurdle 24f Good To Soft PU/22; 18 Apr Bangor-on-Dee Hurdle 23.1f Good 2/5; 7 Nov Aintree Hurdle 24.5f Good To Soft 3/14 fig 132
    DATA for: Official rating 135, 5 lb above field average; Trainer 27% wins (4/15), last 14 days; Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Jackie Hobbs (hrs_40352494) | 6yo M | 154lb | OR 130 | draw 0 | jockey Jonathan Burke | trainer Harry Derham (14d 3/17) | headgear p (1st time) | last run 19 days | form 4156-3 | MARKET 19.4% | 09:00 median 4.50 | Matchbook 5.10
    comment: Jackie Hobbs arrives fresh from a third last time out, just 19 days ago, and has a winner four starts back in her recent form, plus experience of today's going. The risk is her 154 lb burden, with a sixth and a fifth in the two runs before that third.
    DATA: model 14.2% | style Held up (led 4% of runs) | runs in data 4 | last 3: 12 Mar Cheltenham Hurdle 16.8f Good 5/22; 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 6/11; 23 Nov Kempton Hurdle 21f Good 3/5 fig 131
    DATA for: First-time headgear
- Paggane (hrs_30486407) | 7yo M | 154lb | OR 139 | draw 0 | jockey Danny McMenamin | trainer Faye Bramley (14d 0/7) | headgear - | last run 41 days | form 1135-3 | MARKET 12.5% | 09:00 median 7.00 | Matchbook 8.00
    comment: The risk is a weight of 154 lb after 41 days off.
    DATA: model 16.2% | style Leader (led 38% of runs) | runs in data 3 | last 3: 5 Feb Huntingdon Chase 19.9f Soft 5/6; 23 Sep Goodwood Flat 14f Good 1/8; 1 Nov Carlisle Chase 20f Good 3/4 fig 133
    DATA for: Official rating 139, 9 lb above field average; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: First run over hurdles in our data
- Game Colours (hrs_34361670) | 8yo M | 154lb | OR 126 | draw 0 | jockey Kielan Woods | trainer Ben Clarke (14d 1/10) | headgear - | last run 37 days | form 2101-4 | MARKET 11.6% | 09:00 median 7.50 | Matchbook 8.60
    comment: Game Colours has been in decent form, with two wins in her last five starts and a fourth last time out, and she has run over today's trip and going.
    DATA: model 13.5% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 7 Mar Sandown Hurdle 16f Soft 12/18; 18 Apr Ayr Hurdle 24.3f Heavy 1/9; 5 Nov Newbury Hurdle 24.5f Good To Soft 4/16 fig 125
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 125, 4 lb below field average
- Molto Bene (hrs_38231319) | 7yo M | 154lb | OR 125 | draw 0 | jockey Lilly Pinchin | trainer Charlie Longsdon (14d 6/16) | headgear tp | last run 35 days | form 2222-4 | MARKET 6.0% | 09:00 median 15.00 | Matchbook 16.50
    comment: Molto Bene has finished second in four of her last five starts, the latest a fourth last time out, so she is consistent but yet to win in that spell.
    DATA: model 16.7% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 6 Mar Leicester Chase 20.1f Good To Soft 2/5; 14 Apr Market Rasen Chase 21.4f Good 2/7; 7 Nov Uttoxeter Chase 24f Good 4/5
    DATA for: Trainer 38% wins (6/16), last 14 days; Good recent finishing positions
    DATA against: Official rating 125, 5 lb below field average; First run over hurdles in our data
- Heather Honey (hrs_39020919) | 7yo M | 154lb | OR 119 | draw 0 | jockey Peter Kavanagh | trainer Joel Parkinson & Sue Smith (14d 3/17) | headgear - | last run 35 days | form 315-58 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 34.00
    comment: Heather Honey has slipped to an eighth last time out after back-to-back fifths, and she is hard to fancy after 35 days off, though she has run over today's trip and going before and won four starts back.
    DATA: model 10.8% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 4 Apr Haydock Hurdle 24.3f Good 5/9; 10 Oct Hexham Hurdle 23.3f Good 5/6; 7 Nov Aintree Hurdle 24.5f Good To Soft 8/14 fig 113
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 113, 16 lb below field average; Official rating 119, 11 lb below field average

## 2:05 Doncaster | race_id rac_32307383199 | bet365 Handicap Hurdle Race (GBB Race)
Hurdle | Class 2 | 2m0f128y | going Good | Turf | 8 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (The Kemble Brewery, Ooh Betty). A fair, even gallop is most likely.
- Leaumec de Mee (hrs_50841959) | 5yo G | 155lb | OR 129 | draw 0 | jockey Kielan Woods | trainer Dan Skelton (14d 21/85) | headgear - | last run 14 days | form 145-11 | MARKET 22.6% | 09:00 median 4.00 | Matchbook 4.20 | CHECK (skip line 3.80)
    comment: Fit after 14 days off, he has run over this trip and on this going.
    DATA: model 18.8% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 27 Feb Doncaster Hurdle 16.6f Good To Soft 5/8; 21 Oct Worcester Hurdle 16f Good To Soft 1/7 fig 116; 28 Nov Doncaster Hurdle 16.5f Good To Soft 1/5 fig 126
    DATA for: Trainer 25% wins (21/85), last 14 days; Last-run finishing speed +3.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 3 of its last 4 runs
- Indian River (hrs_55273113) | 4yo G | 160lb | OR 134 | draw 0 | jockey Brian Hughes | trainer Adrian Keatley (14d 2/6) | headgear - | last run 49 days | form 103-72 | MARKET 19.4% | 09:00 median 4.50 | Matchbook 5.00
    comment: The risk is a 49-day absence, with 160 lb to carry on an official mark of 134.
    DATA: model 14.2% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 9 Apr Aintree Hurdle 16.9f Good To Soft 3/10; 26 Sep Market Rasen Hurdle 16.6f Good 7/12; 24 Oct Cheltenham Hurdle 16.5f Good To Soft 2/7 fig 121
    DATA for: Trainer 33% wins (2/6), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 121, 6 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs
- Virtual Rock (hrs_27343379) | 7yo G | 153lb | OR 127 | draw 0 | jockey James Bowen | trainer Des Donovan (14d 0/4) | headgear t | last run 17 days | form 8112V1 | MARKET 16.5% | 09:00 median 5.50 | Matchbook 5.80
    comment: Virtual Rock won last time out, 17 days ago, and has won three of his last six, including a win four and five starts back, while he has also run over today's trip and going.
    DATA: model 7.0% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 14 Oct Wetherby Hurdle 19.5f Good To Firm 2/5 fig 113; 21 Nov Huntingdon Hurdle 16f Good 1/11 fig 128; 25 Nov Kempton (AW) Flat 12f Standard / Slow 6/8 fig 99
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Official rating 127, 5 lb below field average
- Race To Base (hrs_41052480) | 6yo G | 147lb | OR 121 | draw 0 | jockey Danny McMenamin | trainer Nick Scholfield (14d 0/6) | headgear tp | last run 27 days | form 4P2-37 | MARKET 12.5% | 09:00 median 7.00 | Matchbook 7.80
    comment: Race To Base was only seventh last time out and is yet to win in his last five starts, though a third and a second two and three runs back show he can get involved, and he has run over today's trip and going before.
    DATA: model 10.3% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 25 Apr Sandown Hurdle 16f Good 2/15; 31 Oct Wetherby Hurdle 16f Good 3/4 fig 121; 15 Nov Cheltenham Hurdle 16.5f Good 7/17
    DATA for: Good recent finishing positions; Carries 11 lb less than average
    DATA against: Best recent form figure 121, 6 lb below field average; Official rating 121, 11 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Williethebuilder (hrs_34166643) | 7yo G | 167lb | OR 141 | draw 0 | jockey Harry Atkins(5) | trainer Christian Williams (14d 3/23) | headgear - | last run 22 days | form 07-162 | MARKET 12.1% | 09:00 median 7.50 | Matchbook 8.00
    comment: Williethebuilder comes here in good heart after a second last time out, and he has run over today's trip and going before, with a win three starts back in his last five.
    DATA: model 19.5% | style Held up (led 3% of runs) | runs in data 7 | last 3: 18 Oct Sedgefield Hurdle 17f Good 1/9 fig 140; 31 Oct Ascot Hurdle 15.5f Good To Firm 6/16 fig 142; 20 Nov Ascot Hurdle 15.5f Good 2/8 fig 147
    DATA for: Best recent form figure 147, 20 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 141, 9 lb above field average; Last-run finishing speed +4.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 9 lb more than average
- The Kemble Brewery (hrs_34789832) | 7yo G | 168lb | OR 142 | draw 0 | jockey Jonathan Burke | trainer Kim Bailey & Mat Nicholls (14d 2/18) | headgear tp | last run 27 days | form F21-10 | MARKET 8.7% | 09:00 median 9.50 | Matchbook 11.50
    comment: The main risk is that he was unplaced last time out and carries 168 lb.
    DATA: model 15.5% | style Leader (led 72% of runs) | runs in data 4 | last 3: 24 Apr Chepstow Hurdle 16.1f Good 1/5; 24 May Kelso Hurdle 16.2f Good 1/4; 15 Nov Cheltenham Hurdle 16.5f Good 13/17
    DATA for: Official rating 142, 10 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 10 lb more than average
- Ooh Betty (hrs_29917475) | 8yo M | 155lb | OR 129 | draw 0 | jockey Isabelle Ryder(5) | trainer Ben Clarke (14d 1/10) | headgear - | last run 22 days | form 193-37 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 19.00
    comment: Ooh Betty has been thereabouts, with a third two starts back and another third three starts back, but she was only seventh last time out and has one win in her last five.
    DATA: model 7.1% | style Leader (led 83% of runs) | runs in data 5 | last 3: 18 Apr Ayr Hurdle 16f Heavy 3/8; 31 Oct Wetherby Hurdle 16f Good 3/4 fig 130; 20 Nov Ascot Hurdle 15.5f Good 7/8 fig 114
    DATA for: Good recent finishing positions
- Jubilee Alpha (hrs_39109567) | 7yo M | 161lb | OR 135 | draw 0 | jockey Richie McLernon | trainer Faye Bramley (14d 0/7) | headgear - | last run 31 days | form 522P-7 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 38.00
    comment: The risk is a seventh last time out and a pulled up before it, with 161 lb to carry.
    DATA: model 7.6% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 7 Feb Warwick Hurdle 21f Heavy 2/4; 13 Mar Cheltenham Hurdle 16.8f Good To Soft PU/23; 11 Nov Bangor-on-Dee Chase 17.5f Good 7/8 fig 118
    DATA against: Best recent form figure 118, 9 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 4 jumps runs

## 2:40 Doncaster | race_id rac_32307385136 | Bet Boost At bet365 Handicap Steeple Chase (Go North Red Rum Series Qualifier) (GBB Race)
Chase | Class 4 | 3m2f1y | going Good | Turf | 9 runners | rating band 0-120 | age 4yo+
DATA pace: Even - Two likely leaders (Kilworth, Jeteye). A fair, even gallop is most likely.
- Jeteye (hrs_32780258) | 9yo G | 159lb | OR 111 | draw 0 | jockey Rebecca Hitchen(7) | trainer Sam England (14d 3/10) | headgear tb | last run 7 days | form 511111 | MARKET 22.6% | 09:00 median 4.00 | Matchbook 4.10 | CHECK (skip line 3.80)
    comment: Five wins in his last six starts, including last time out seven days ago, and he has run over today's trip and going, but he carries 159 lb off an official mark of 111.
    DATA: model 11.6% | style Leader (led 23% of runs) | runs in data 14 | last 3: 20 Nov Catterick Hurdle 25.5f Good 1/8 fig 101; 25 Nov Wetherby Chase 24f Good 1/10 fig 104; 5 Dec Wetherby Chase 24f Good 1/5 fig 105
    DATA for: Trainer 30% wins (3/10), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Golan Loop (hrs_41190128) | 6yo G | 170lb | OR 122 | draw 0 | jockey James Bowen | trainer Warren Greatrex (14d 4/16) | headgear p | wind surgery | last run 29 days | form 1P34-1 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 6.00
    comment: Golan Loop won last time out and has two wins in his last five starts, a fourth two starts back and a third three starts back, and he has run over today's trip and going before after 29 days off.
    DATA: model 20.1% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 7 Mar Hereford Chase 25.2f Good 3/4; 1 Apr Wincanton Chase 25.1f Good 4/5; 13 Nov Southwell Chase 26f Good 1/5 fig 115
    DATA for: Best recent form figure 115, 6 lb above field average; Official rating 122, 8 lb above field average; Trainer 25% wins (4/16), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 8 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Jupiter des Bordes (hrs_46384233) | 7yo G | 154lb | OR 106 | draw 0 | jockey Brian Hughes | trainer Richard Hobson (14d 0/4) | headgear tv | wind surgery | last run 31 days | form 559-74 | MARKET 11.4% | 09:00 median 8.00 | Matchbook 8.40
    comment: Fourth last time out, 31 days ago, is his best finish in a winless recent run, and he has run on today's going before.
    DATA: model 7.6% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 4 Apr Haydock Chase 25.6f Good 9/11; 23 Oct Cheltenham Chase 25f Good To Soft 7/11; 11 Nov Warwick Chase 24f Good 4/4 fig 100
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 100, 9 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 106, 8 lb below field average
- Finn Lough (hrs_34457276) | 7yo G | 159lb | OR 111 | draw 0 | jockey Charlie Maggs | trainer Oliver Greenall & Josh Guerriero (14d 0/20) | headgear tp | last run 22 days | form 72F-81 | MARKET 11.0% | 09:00 median 7.50 | Matchbook 9.00
    comment: Finn Lough won last time out 22 days ago and has run over today's trip and going, but a patchy book of an eighth two starts back and a fall three starts back, plus a stable 0/20 in the last 14 days, temper the appeal under 159 lb.
    DATA: model 10.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 14 Mar Newcastle Chase 23.4f Good To Soft F/4; 27 Oct Bangor-on-Dee Chase 24f Good To Soft 8/13 fig 101; 20 Nov Catterick Chase 25f Good 1/4 fig 106
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- My Gift To You (hrs_28891597) | 8yo G | 167lb | OR 119 | draw 0 | jockey Jonathan Burke | trainer James Owen (14d 6/40) | headgear tv | last run 21 days | form -15363 | MARKET 10.1% | 09:00 median 9.00 | Matchbook 9.60
    comment: Third last time out and a winner five starts back, My Gift To You has run over today's trip and going and returns fresh after 21 days.
    DATA: model 10.3% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 28 Jun Uttoxeter Hurdle 23.3f Good 3/10; 23 Oct Cheltenham Chase 25f Good To Soft 6/11 fig 113; 21 Nov Ascot Chase 29.5f Good To Firm 3/8 fig 118
    DATA for: Best recent form figure 118, 9 lb above field average; Official rating 119, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Kilworth (hrs_49578186) | 6yo M | 160lb | OR 112 | draw 0 | jockey Charlie Todd | trainer Emma Lavelle (14d 1/15) | headgear - | last run 21 days | form P13-42 | MARKET 9.5% | 09:00 median 7.50 | Matchbook 12.50
    comment: Kilworth was second last time out, a fourth two starts back and a third before that, so the form is solid, but she has not won since a victory four starts back.
    DATA: model 10.1% | style Leader (led 54% of runs) | runs in data 6 | last 3: 24 Apr Chepstow Hurdle 23.6f Good 3/4; 17 Oct Stratford Chase 22.5f Good 4/4 fig 101; 21 Nov Huntingdon Chase 23.5f Good 2/6 fig 111
    DATA for: Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Mumford's Magic (hrs_33165153) | 8yo G | 167lb | OR 119 | draw 0 | jockey Harry Atkins(5) | trainer Dan Skelton (14d 21/85) | headgear p | last run 14 days | form 7-612F | MARKET 8.7% | 09:00 median 9.50 | Matchbook 12.00
    comment: The main risk is the fall last time, though he does carry 167 lb off a mark of 119.
    DATA: model 13.4% | style Held up (led 5% of runs) | runs in data 6 | last 3: 13 Oct Southwell Chase 25.8f Good 1/3; 24 Oct Kelso Chase 26f Good 2/4 fig 111; 28 Nov Doncaster Chase 26f Good To Soft F/5
    DATA for: Official rating 119, 5 lb above field average; Trainer 25% wins (21/85), last 14 days; Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Carries 5 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Sleedagh (hrs_40493992) | 6yo G | 163lb | OR 115 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 3/37) | headgear - | last run 46 days | form 339-51 | MARKET 8.3% | 09:00 median 10.00 | Matchbook 12.00
    comment: Sleedagh won last time out, but a fifth and a ninth before that show inconsistency, and he returns after 46 days carrying 163 lb.
    DATA: model 11.5% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 24 Apr Perth Hurdle 26.6f Good 9/12; 24 Sep Perth Chase 20.1f Good 5/5; 27 Oct Newcastle Chase 23.5f Good 1/4 fig 111
- Muskerry Rock (hrs_34253800) | 7yo G | 158lb | OR 110 | draw 0 | jockey James Murray(10) | trainer Mickey Bowen (14d 0/15) | headgear p | last run 21 days | form P34436 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 48.00
    comment: Muskerry Rock has been consistent without a win, finishing third two starts back and a fourth three starts back, though he was only sixth last time out 21 days ago.
    DATA: model 5.2% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 24 Oct Kelso Chase 26f Good 4/4; 13 Nov Southwell Hurdle 24.5f Good 3/6 fig 103; 21 Nov Ascot Hurdle 24.5f Good To Firm 6/7
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 103, 6 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Trainer 0 wins from 15 runs, last 14 days; Last-run finishing speed -5.9% vs that field (faded)

## 3:15 Doncaster | race_id rac_32307387073 | Position Payout At bet365 Handicap Hurdle Race (Go North Brindisi Breeze Series Qualifier)
Hurdle | Class 4 | 3m0f84y | going Good | Turf | 8 runners | rating band 0-115 | age 3yo+
DATA pace: Strong pace - 4 habitual front-runners (Ballynoe Boy, I've Got A Friend, Kintail, The Clonmel Kid). A contested lead should set things up for horses coming from behind.
- Freshers Week (hrs_51123947) | 5yo G | 170lb | OR 117 | draw 0 | jockey Jonathan Burke | trainer Charlie Longsdon (14d 6/16) | headgear p (1st time) | last run 37 days | form 33P-93 | MARKET 30.6% | 09:00 median 2.88 | Matchbook 3.05
    DATA: model 13.9% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 28 Apr Punchestown Hurdle 19.4f Yielding PU/24; 10 Oct Chepstow Hurdle 23.6f Good To Soft 10/17; 5 Nov Newcastle Hurdle 24f Good 3/8 fig 115
    DATA for: Best recent form figure 115, 7 lb above field average; Official rating 117, 6 lb above field average; Trainer 38% wins (6/16), last 14 days; First-time headgear
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Ballynoe Boy (hrs_48052480) | 6yo G | 169lb | OR 116 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 3/14) | headgear - | last run 31 days | form 741111 | MARKET 22.7% | 09:00 median 3.75 | Matchbook 4.30
    comment: Ballynoe Boy has won his last four starts, which is hard to ignore, and he has run on today's going before, though 31 days off and 169 lb on his back are the hurdles.
    DATA: model 13.3% | style Leader (led 57% of runs) | runs in data 6 | last 3: 4 Sep Bangor-on-Dee Hurdle 19.6f Good 1/11; 2 Oct Hexham Hurdle 20.1f Good 1/6; 11 Nov Ayr Hurdle 20.5f Good 1/9 fig 111
    DATA for: Official rating 116, 5 lb above field average; Trainer 21% wins (3/14), last 14 days; Last-run finishing speed +5.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: likely to be taken on for the lead
- I've Got A Friend (hrs_17391213238) | 5yo G | 167lb | OR 114 | draw 0 | jockey Brian Hughes | trainer Gary Hanmer (14d 0/13) | headgear - | last run 22 days | form 2-1121 | MARKET 20.5% | 09:00 median 4.33 | Matchbook 4.70
    comment: Won last time out and has a win and a second in the two runs before that, so this gelding arrives in cracking form after 22 days off, and he has run on today's going before. The main risk is the 167 lb he must carry.
    DATA: model 28.3% | style Leader (led 63% of runs) | runs in data 4 | last 3: 10 Oct Hexham NH Flat 16.2f Good 1/6; 30 Oct Wetherby Hurdle 19.5f Good 2/5 fig 114; 20 Nov Catterick Hurdle 19.5f Good 1/6 fig 110
    DATA for: Best recent form figure 114, 6 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Pace: likely to be taken on for the lead
- Beau Quali (hrs_45950695) | 6yo G | 166lb | OR 113 | draw 0 | jockey Kielan Woods | trainer Christian Williams (14d 3/23) | headgear p | last run 19 days | form 1-5094 | MARKET 7.1% | 09:00 median 12.00 | Matchbook 14.50
    comment: The risk is a big 166 lb burden after a ninth two starts back, with his last win five starts ago.
    DATA: model 6.2% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 9 Oct Chepstow Hurdle 19.5f Good To Soft 14/15; 31 Oct Ascot Hurdle 19.5f Good To Firm 9/9; 23 Nov Huntingdon Hurdle 19.5f Good 4/10 fig 113
    DATA for: Best recent form figure 113, 5 lb above field average
- Tiger Orchid (hrs_20496182) | 11yo G | 169lb | OR 116 | draw 0 | jockey Callum Pritchard | trainer Stuart Edmunds (14d 1/9) | headgear b | last run 35 days | form 315633 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.50
    comment: Tiger Orchid has finished third in each of his last two outings, and he returns after 35 days with experience of today's trip and going.
    DATA: model 13.2% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 22 Jul Worcester Chase 23f Good 6/9; 25 Sep Worcester Hurdle 23f Good 3/9; 7 Nov Uttoxeter Hurdle 23.5f Good 3/9 fig 115
    DATA for: Best recent form figure 115, 7 lb above field average; Official rating 116, 5 lb above field average; Good recent finishing positions
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Aged 11, older than most of this field
- Kintail (hrs_34845356) | 7yo G | 157lb | OR 104 | draw 0 | jockey Robert Dunne | trainer Mel Rowley (14d 0/5) | headgear tb | wind surgery | last run 35 days | form 5P34-7 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 20.00
    comment: Kintail was a seventh last time out after a fourth two starts back and a third three starts back, so he's yet to win in his last five, though he has run over today's trip and going before.
    DATA: model 9.4% | style Leader (led 43% of runs) | runs in data 4 | last 3: 18 Mar Hereford Hurdle 25.5f Good 3/7; 18 Apr Bangor-on-Dee Hurdle 23.1f Good 4/9; 7 Nov Uttoxeter Hurdle 23.5f Good 7/9 fig 93
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 93, 15 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 104, 7 lb below field average; Pulled up in 1 of its last 4 jumps runs; Pace: likely to be taken on for the lead
- The Clonmel Kid (hrs_38203088) | 7yo G | 151lb | OR 98 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/16) | headgear p | last run 29 days | form 367424 | MARKET 4.8% | 09:00 median 15.00 | Matchbook 25.00
    comment: He has run over today's trip and going, and a second two starts back shows he can get close.
    DATA: model 5.9% | style Leader (led 43% of runs) | runs in data 9 | last 3: 15 Aug Market Rasen Chase 21.4f Good 4/6; 26 Sep Market Rasen Hurdle 23.1f Good 2/10; 13 Nov Southwell Hurdle 24.5f Good 4/6 fig 94
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 94, 14 lb below field average; Official rating 98, 13 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: likely to be taken on for the lead
- Iron Heart (hrs_20183793) | 9yo G | 160lb | OR 107 | draw 0 | jockey James Bowen | trainer Mickey Bowen (14d 0/15) | headgear t | last run 558 days | form 53/13- | MARKET 2.8% | 09:00 median 26.00 | Matchbook 50.00
    comment: Iron Heart was third last time out, with a win two starts back, but that last run came 558 days ago, and such a long absence is hard to overlook.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Returns from a 558-day break; Lightly raced: 0 runs in our data, so the model has little to go on
