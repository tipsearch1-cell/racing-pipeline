# Card review packet: Wincanton, 2026-12-13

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
{"meeting": "wincanton", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:48 Wincanton | race_id rac_32307464553 | High Sheriff Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m3f179y | going Good To Firm | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Premiere Ligne, Posh Chick). A fair, even gallop is most likely.
- Handmedownastar (hrs_50188775) | 6yo G | 166lb | OR 115 | draw 0 | jockey Nathan Andrews(10) | trainer Nick Scholfield (14d 0/7) | headgear p | last run 22 days | form 151P83 | MARKET 33.5% | 09:00 median 2.63 | Matchbook 2.84
    DATA: model 28.1% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 9 Oct Chepstow Hurdle 19.5f Good To Soft PU/11; 31 Oct Ascot Hurdle 19.5f Good To Firm 8/9; 21 Nov Ascot Hurdle 21.5f Good To Firm 3/6 fig 111
    DATA for: Official rating 115, 20 lb above field average; Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Skeeter Rock (hrs_17396836051) | 5yo G | 154lb | OR - | draw 0 | jockey Isabelle Ryder(5) | trainer Jamie Snowden (14d 4/19) | headgear t (1st time) | wind surgery | last run 238 days | form /2312- | MARKET 24.2% | 09:00 median 3.62 | Matchbook 3.95
    DATA: model 8.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (4/19), last 14 days; First-time headgear
    DATA against: Returns from a 238-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Premiere Ligne (hrs_29944656) | 7yo G | 154lb | OR 111 | draw 0 | jockey Jonathan Burke | trainer Hughie Morrison (14d 1/10) | headgear t | last run 23 days | form 44 | MARKET 22.4% | 09:00 median 3.50 | Matchbook 4.70
    DATA: model 24.9% | style Leader (led 63% of runs) | runs in data 9 | last 3: 10 Oct Newmarket Flat 18f Good 25/29; 28 Oct Huntingdon Hurdle 19.5f Good 4/6 fig 106; 20 Nov Ascot Hurdle 15.5f Good 4/5
    DATA for: Official rating 111, 16 lb above field average
    DATA against: Last-run finishing speed -2.9% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 2 runs
- Posh Chick (hrs_50188306) | 5yo M | 147lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Anthony Honeyball (14d 4/15) | headgear - | last run 38 days | form P21-73 | MARKET 14.1% | 09:00 median 6.00 | Matchbook 7.20
    DATA: model 8.4% | style Leader (led 54% of runs) | runs in data 4 | last 3: 19 Apr Plumpton NH Flat 17.8f Good 1/7; 29 Oct Stratford Hurdle 22f Good To Soft 7/9; 5 Nov Plumpton Hurdle 20.5f Good 3/3
    DATA for: Trainer 27% wins (4/15), last 14 days; Good recent finishing positions
    DATA against: Last-run finishing speed -7.6% vs that field (faded)
- It's Life (hrs_412692931) | 4yo F | 147lb | OR 86 | draw 0 | jockey Robbie David(5) | trainer Kathy Turner (14d 1/5) | headgear - | last run 12 days | form 34564- | MARKET 5.4% | 09:00 median 16.75 | Matchbook 17.50
    DATA: model 15.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 24 Aug Brighton Flat 9.9f Good To Firm 5/7; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 11/12 fig 42; 1 Dec Kempton (AW) Flat 16f Standard / Slow 5/12 fig 52
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Official rating 86, 9 lb below field average; First run over hurdles in our data
- Arctic Blue (hrs_34003557) | 8yo M | 147lb | OR 68 | draw 0 | jockey Paul O'Brien | trainer Helen Nelmes (14d 0/0) | headgear ht (1st time) | wind surgery | last run 579 days | form 7PP/7- | MARKET 0.5% | 09:00 median 151.00 | Matchbook 240.00
    DATA: model 14.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Official rating 68, 27 lb below field average; Returns from a 579-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:18 Wincanton | race_id rac_32307466490 | Chiropractic Heigh Pain, Neigh Gain Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f50y | going Good To Firm | Turf | 13 runners | rating band - | age 4yo+
DATA pace: Lone leader - Lilly Lux is the only habitual front-runner and may be allowed an easy lead.
- Graceful Glance (hrs_58196656) | 4yo F | 151lb | OR 101 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 0/9) | headgear - | last run 48 days | form 228-2 | MARKET 40.2% | 09:00 median 2.00 | Matchbook 2.32
    DATA: model 30.4% | style Held up (led 8% of runs) | runs in data 2 | last 3: 15 Jan Ludlow NH Flat 15.8f Good To Soft 8/11; 26 Oct Hereford Hurdle 16f Good To Firm 2/12 fig 104
    DATA for: Best recent form figure 104, 5 lb above field average; Last-run finishing speed +4.1% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- The Green Mile (hrs_45126095) | 4yo G | 158lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 3/35) | headgear h | last run 13 days | form 4 | MARKET 28.6% | 09:00 median 2.88 | Matchbook 3.20
    DATA: model 6.8% | style Held up (led 5% of runs) | runs in data 7 | last 3: 12 Aug Kempton Flat 12f Standard To Slow 7/12; 22 Sep Southwell Flat 12.1f Standard 10/10; 30 Nov Plumpton Hurdle 16f Good To Soft 4/9 fig 110
    DATA for: Best recent form figure 110, 11 lb above field average; Last-run finishing speed +3.7% vs that field (finished strongly)
- Lilly Lux (hrs_39719008) | 5yo M | 151lb | OR - | draw 0 | jockey Jonathan Burke | trainer George Baker (14d 0/9) | headgear - | last run 45 days | form - | MARKET 13.2% | 09:00 median 6.00 | Matchbook 7.40
    DATA: model 18.2% | style Leader (led 57% of runs) | runs in data 8 | last 3: 18 Sep Wolverhampton Flat 9.5f Standard 1/7; 10 Oct Southwell Flat 12.1f Standard 3/11; 29 Oct Southwell (AW) Flat 11f Standard 5/7 fig 66
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 9 runs, last 14 days; First run over hurdles in our data
- Unflappable (hrs_64590498) | 4yo F | 151lb | OR - | draw 0 | jockey David Noonan | trainer Ben Clarke (14d 1/10) | headgear - | last run 9 days | form 33289 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 27.00
    DATA: model 3.7% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 13 Oct Hereford NH Flat 16.2f Good To Firm 2/4; 14 Nov Windsor Hurdle 16f Good 8/14; 4 Dec Exeter Hurdle 16.5f Good 9/14 fig 96
- Royal Approval (hrs_36528219) | 5yo G | 158lb | OR 107 | draw 0 | jockey Callum Pritchard | trainer Joe Tickle (14d 0/8) | headgear - | last run 20 days | form 65-PF | MARKET 3.2% | 09:00 median 29.00 | Matchbook 30.00
    DATA: model 8.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 7 Jul Tramore Flat 12f Good 6/6; 29 Oct Bath Flat 10f Soft 10/12 fig 61; 23 Nov Kempton Hurdle 16f Good F/9
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Fell or unseated in 1 of its last 2 jumps runs; Pulled up in 1 of its last 2 jumps runs
- Crock's Bottom (hrs_63171661) | 5yo M | 151lb | OR - | draw 0 | jockey Lorcan Williams | trainer Joe Tizzard (14d 4/28) | headgear - | last run 27 days | form 7-4 | MARKET 3.1% | 09:00 median 19.00 | Matchbook 42.00
    DATA: model 6.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 1 Apr Wincanton NH Flat 15.2f Good 7/8; 16 Nov Plumpton Hurdle 20.5f Good To Soft 4/6 fig 86
    DATA against: Best recent form figure 86, 13 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Island Getaway (hrs_63202769) | 4yo G | 158lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Warren Greatrex (14d 2/14) | headgear h | last run 16 days | form 5-280 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 60.00
    DATA: model 3.3% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 7 May Huntingdon NH Flat 15.8f Good 2/3; 15 Nov Cheltenham Hurdle 16.5f Good 8/11; 27 Nov Newbury Hurdle 16.5f Good To Soft 11/12
    DATA against: Last-run finishing speed -4.1% vs that field (faded)
- Criminal (hrs_51735943) | 4yo G | 158lb | OR - | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 6/34) | headgear ht (1st time) | last run 18 days | form 5 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 50.00
    DATA: model 8.5% | style Held up (led 8% of runs) | runs in data 10 | last 3: 14 Jun Salisbury Flat 9.9f Good 2/10; 5 Oct Wolverhampton Flat 9.5f Standard 11/11; 25 Nov Hereford Hurdle 16f Good 5/10
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -4.6% vs that field (faded)
- Posh Dude (hrs_17394595687) | 6yo G | 158lb | OR - | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 4/15) | headgear - | last run 9 days | form 12F/P0 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 180.00
    DATA: model 6.0% | style Unknown | runs in data 2 | last 3: 29 Oct Stratford Hurdle 16.5f Good To Soft PU/10; 4 Dec Exeter Hurdle 16.5f Good 13/14
    DATA for: Trainer 27% wins (4/15), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Just Jaffa (hrs_17394931533) | 7yo G | 158lb | OR - | draw 0 | jockey Megan Bevan(7) | trainer Kathy Turner (14d 1/5) | headgear h (1st time) | last run 39 days | form P | MARKET 0.9% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 1.6% | style Unknown | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 16f Good To Soft PU/13
    DATA for: Trainer 20% wins (1/5), last 14 days; First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs; Aged 7, older than most of this field
- Sienna Earth (hrs_48259162) | 6yo M | 151lb | OR - | draw 0 | jockey Ben Godfrey | trainer Anthony Honeyball (14d 4/15) | headgear - | last run 9 days | form U4/P0 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 2.7% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 15 Nov Fontwell Hurdle 17.5f Soft PU/13; 4 Dec Exeter Hurdle 16.5f Good 12/14
    DATA for: Trainer 27% wins (4/15), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Jubilee Jack (hrs_58844037) | 4yo G | 158lb | OR - | draw 0 | jockey Isabelle Ryder(5) | trainer Harriet Dickin (14d 1/8) | headgear - | last run 57 days | form 006-08 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 300.00
    DATA: model 1.6% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 14 Apr Newton Abbot NH Flat 16.8f Good 6/8; 9 Oct Chepstow Hurdle 16.1f Good To Soft 10/10; 17 Oct Newton Abbot Hurdle 17f Good 8/8
    DATA against: Last-run finishing speed -7.3% vs that field (faded); Poor recent finishing positions
- Mister Forb (hrs_64938111) | 4yo G | 158lb | OR - | draw 0 | jockey James Best | trainer Harriet Dickin (14d 1/8) | headgear h | last run 52 days | form 0P | MARKET 0.3% | 09:00 median 201.00 | Matchbook 420.00
    DATA: model 2.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 22 May Worcester NH Flat 16f Good 10/10; 22 Oct Ffos Las Hurdle 16f Soft PU/11
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 1:51 Wincanton | race_id rac_32307470364 | Thatchers Gold Handicap Hurdle Race
Hurdle | Class 4 | 2m3f179y | going Good To Firm | Turf | 7 runners | rating band 0-110 | age 3yo+
DATA pace: Lone leader - Kilnew Supreme is the only habitual front-runner and may be allowed an easy lead.
- Kilnew Supreme (hrs_51558087) | 5yo G | 166lb | OR 108 | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 3/23) | headgear t | last run 22 days | form 222-22 | MARKET 37.7% | 09:00 median 2.38 | Matchbook 2.50
    comment: Kilnew Supreme has finished second in each of his last five starts, so he's consistent, and he's fresh enough after 22 days off.
    DATA: model 13.7% | style Leader (led 38% of runs) | runs in data 4 | last 3: 22 Apr Taunton Hurdle 19f Good 2/7; 28 Sep Newton Abbot Hurdle 21.6f Good 2/4; 21 Nov Ascot Hurdle 24.5f Good To Firm 2/7 fig 107
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Good recent finishing positions; Pace: may get an uncontested lead
- Ellerton (hrs_34788572) | 6yo G | 169lb | OR 104 | draw 0 | jockey Lorcan Williams | trainer Joe Tizzard (14d 4/28) | headgear t | last run 3 days | form P12331 | MARKET 25.4% | 09:00 median 3.50 | Matchbook 3.75
    comment: Ellerton is in cracking form, winning last time out and finishing a third two starts back, with a second four starts back, and he has run over today's trip and going before. The main risk is the quick turnaround, just three days since his last run, with 169 lb to carry.
    DATA: model 15.5% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 28 Sep Newton Abbot Hurdle 21.6f Good 3/4; 3 Dec Wincanton Hurdle 20f Good To Firm 3/4 fig 103; 10 Dec Taunton Hurdle 19f Good To Firm 1/7 fig 110
    DATA for: Best recent form figure 110, 6 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Snatch A Glance (hrs_51124871) | 6yo G | 167lb | OR 109 | draw 0 | jockey Fern O'Brien(5) | trainer Fergal O'Brien (14d 6/34) | headgear - | last run 10 days | form -34304 | MARKET 10.8% | 09:00 median 8.00 | Matchbook 9.20
    comment: Fourth last time out and only ten days ago, Snatch A Glance has been consistent with a third five starts back and another three starts back, and he has run over today's trip and going before.
    DATA: model 10.4% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 12 Jul Stratford Hurdle 18.7f Good To Firm 3/5; 13 Nov Cheltenham Hurdle 21f Good 10/18 fig 106; 3 Dec Wincanton Hurdle 20f Good To Firm 4/4 fig 101
    DATA for: Official rating 109, 5 lb above field average
    DATA against: Last-run finishing speed -3.1% vs that field (faded)
- Modern Style (hrs_52021396) | 4yo G | 160lb | OR 102 | draw 0 | jockey James Best | trainer Nigel Hawke (14d 0/7) | headgear p | last run 21 days | form 1-2301 | MARKET 8.6% | 09:00 median 9.50 | Matchbook 12.50
    comment: Modern Style won last time out and has two wins in his last five starts, with a fresh 21-day gap, but he carries 160 lb off an official mark of 102 and has run over today's trip.
    DATA: model 13.1% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 3 Jun Warwick Hurdle 19f Good 3/5; 18 Jul Market Rasen Hurdle 20.6f Good 11/12; 22 Nov Exeter Hurdle 16.5f Good 1/6 fig 101
    DATA for: Good recent finishing positions
- Taritino (hrs_29918658) | 6yo G | 156lb | OR 98 | draw 0 | jockey Callum Pritchard | trainer Joe Tickle (14d 0/8) | headgear - | last run 17 days | form 21-634 | MARKET 7.1% | 09:00 median 11.00 | Matchbook 15.50
    comment: Taritino has finished fourth, third and sixth in his last three runs, a drift from the win four starts back, and he carries 156 lb, which makes life tough.
    DATA: model 10.6% | style Prominent (led 8% of runs) | runs in data 17 | last 3: 27 Sep Epsom Downs Flat 12f Good 8/13; 12 Nov Hereford Hurdle 16f Good To Firm 3/9 fig 99; 26 Nov Taunton Hurdle 19f Good To Firm 4/7 fig 94
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 99, 5 lb below field average; Official rating 98, 6 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Romany Brown (hrs_40786291) | 6yo G | 160lb | OR 102 | draw 0 | jockey Jonathan Burke | trainer Ben Case (14d 1/7) | headgear t | last run 21 days | form -44536 | MARKET 5.8% | 09:00 median 15.00 | Matchbook 17.50
    comment: Romany Brown has been consistent without a win, with a third two starts back and a fifth before that following two fourth-place finishes, though he slipped to sixth last time out, 21 days ago.
    DATA: model 15.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 23 Aug Worcester Hurdle 20f Good 5/8; 30 Oct Wetherby Hurdle 21.5f Good 3/11 fig 102; 22 Nov Exeter Hurdle 21.5f Good 6/8 fig 92
- Oakley's Way (hrs_38339763) | 6yo G | 163lb | OR 105 | draw 0 | jockey Caoilin Quinn | trainer Syd Hosie (14d 2/9) | headgear t | last run 238 days | form 36224- | MARKET 4.7% | 09:00 median 17.00 | Matchbook 26.00
    comment: Fourth last time out, after a second two starts back and another second three starts back, Oakley's Way has been running consistently well and has run over today's trip and going.
    DATA: model 21.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 9 Mar Plumpton Hurdle 20.5f Good To Soft 2/6; 30 Mar Ludlow Hurdle 21.2f Good 2/6; 19 Apr Plumpton Hurdle 20.5f Good 4/5
    DATA for: Trainer 22% wins (2/9), last 14 days; Good recent finishing positions
    DATA against: Last-run finishing speed -2.9% vs that field (faded); Returns from a 238-day break

## 2:26 Wincanton | race_id rac_32307472301 | South West Tyres Bruton Cup Handicap Hurdle Race (Challenger Two Mile Hurdle Series Qualifier)
Hurdle | Class 4 | 1m7f50y | going Good To Firm | Turf | 7 runners | rating band 0-115 | age 3yo+
DATA pace: Lone leader - Son of Hypnos is the only habitual front-runner and may be allowed an easy lead.
- Secret Sniper (hrs_46265506) | 5yo G | 160lb | OR 107 | draw 0 | jockey Jonathan Burke | trainer Hughie Morrison (14d 1/10) | headgear - | last run 10 days | form 229-52 | MARKET 32.8% | 09:00 median 2.75 | Matchbook 2.90
    comment: Fit after just ten days off, Secret Sniper was second last time out and has been runner-up in two of his other recent starts, while he has also run over today's trip and on this going.
    DATA: model 18.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 25 Apr Sandown Hurdle 16f Good 9/15; 31 Oct Ascot Hurdle 19.5f Good To Firm 5/9 fig 104; 3 Dec Wincanton Hurdle 15f Good To Firm 2/4 fig 106
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Courageous Strike (hrs_35337575) | 5yo G | 166lb | OR 113 | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 3/23) | headgear h | wind surgery | last run 17 days | form 5236-3 | MARKET 21.2% | 09:00 median 3.75 | Matchbook 5.00
    comment: Courageous Strike arrives in decent heart after a third last time out, and a second four starts back underlines his consistency, having run over today's trip and going before off a 17-day break. Carrying 166 lb is the main risk, though he's yet to win in his last five.
    DATA: model 15.6% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 10 Jan Kempton Hurdle 16f Good 3/8; 3 Feb Taunton Hurdle 16.5f Heavy 6/7; 26 Nov Taunton Hurdle 19f Good To Firm 3/7 fig 112
    DATA for: Best recent form figure 112, 4 lb above field average; Official rating 113, 7 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Poet Laureate (hrs_46913398) | 6yo G | 169lb | OR 116 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 5/18) | headgear p (1st time) | last run 65 days | form 19P5-0 | MARKET 18.2% | 09:00 median 5.00 | Matchbook 5.20
    comment: The risk is a poor recent run, unplaced last time out after a 65-day break.
    DATA: model 14.0% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 7 Feb Newbury Hurdle 16.3f Heavy PU/15; 23 Mar Kempton Hurdle 16f Good 5/8; 9 Oct Chepstow Hurdle 19.5f Good To Soft 10/15
    DATA for: Official rating 116, 10 lb above field average; Trainer 28% wins (5/18), last 14 days; First-time headgear
    DATA against: Carries 9 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Non Stop (hrs_26369833) | 7yo G | 164lb | OR 111 | draw 0 | jockey Lorcan Williams | trainer Joe Tizzard (14d 4/28) | headgear t | last run 38 days | form 1733-5 | MARKET 16.1% | 09:00 median 5.50 | Matchbook 6.00
    comment: Non Stop was a fifth last time out but a third two starts back and another third three starts back, so he has been in the mix, and he has run over today's trip.
    DATA: model 15.4% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 9 Feb Plumpton Chase 17f Soft 3/5; 9 Mar Stratford Chase 17f Soft 3/8; 5 Nov Newbury Hurdle 16.5f Good To Soft 5/16 fig 112
    DATA for: Best recent form figure 112, 4 lb above field average; Good recent finishing positions
- Knight Templar (hrs_36302546) | 5yo G | 166lb | OR 113 | draw 0 | jockey Sean Houlihan | trainer Robert Stephens (14d 0/5) | headgear p | last run 37 days | form 551-13 | MARKET 8.0% | 09:00 median 10.00 | Matchbook 13.00
    DATA: model 16.8% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 30 Aug Goodwood Flat 16f Soft 8/9; 9 Oct Chepstow Hurdle 16.1f Good To Soft 1/15; 6 Nov Aintree Hurdle 17f Good To Soft 3/10 fig 112
    DATA for: Best recent form figure 112, 4 lb above field average; Official rating 113, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Son of Hypnos (hrs_21687946) | 9yo G | 152lb | OR 99 | draw 0 | jockey Jack Stenhouse(7) | trainer Ryan Chapman (14d 0/0) | headgear - | last run 21 days | form 741643 | MARKET 2.6% | 09:00 median 34.00 | Matchbook 40.00
    comment: He has run over today's trip and going, but 152 lb is a big burden.
    DATA: model 10.5% | style Leader (led 54% of runs) | runs in data 9 | last 3: 18 Sep Newton Abbot Hurdle 16.8f Good 6/11; 13 Oct Hereford Hurdle 19.7f Good To Firm 4/8; 22 Nov Exeter Hurdle 18.5f Good 3/5 fig 98
    DATA for: Has won at this trip or further; Carries 8 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 98, 10 lb below field average; Official rating 99, 7 lb below field average; Aged 9, older than most of this field
- Saucats (hrs_40312321) | 5yo G | 142lb | OR 84 | draw 0 | jockey Caoilin Quinn | trainer Syd Hosie (14d 2/9) | headgear tp | last run 20 days | form 737140 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 110.00
    comment: Hard to fancy after an unplaced effort last time out, and he's only managed a fourth two starts back since a win three starts back.
    DATA: model 9.6% | style Prominent (led 4% of runs) | runs in data 17 | last 3: 28 Sep Newton Abbot Hurdle 16.8f Good 1/5; 6 Oct Huntingdon Hurdle 19.6f Good 4/7; 23 Nov Huntingdon Hurdle 16f Good 11/11
    DATA for: Trainer 22% wins (2/9), last 14 days; Has won at this trip or further; Carries 18 lb less than average
    DATA against: Official rating 84, 22 lb below field average

## 3:01 Wincanton | race_id rac_32307468427 | PricedUp Bet Mares' Handicap Hurdle Race
Hurdle | Class 4 | 3m0f150y | going Good To Firm | Turf | 4 runners | rating band 0-120 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- That Is Blue (hrs_60884852) | 5yo M | 156lb | OR 103 | draw 0 | jockey Charlie Bell(10) | trainer Henrietta C Knight (14d 0/10) | headgear - | last run 22 days | form 333-21 | MARKET 40.0% | 09:00 median 2.25 | Matchbook 2.46
    comment: That Is Blue arrives in cracking form, a winner last time out, then a second two starts back, and she has finished in the first three in all five recent runs, having run over today's trip and returning after 22 days. The main risk is the 156 lb she carries off an official mark of 103.
    DATA: model 26.7% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 24 Apr Fontwell Hurdle 21.7f Good 3/7; 15 Oct Fontwell Hurdle 21.5f Good To Soft 2/6 fig 96; 21 Nov Huntingdon Hurdle 25f Good 1/11 fig 99
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Official rating 103, 5 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 4 runs
- Lady Litigator (hrs_58196635) | 4yo F | 160lb | OR 108 | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 4/15) | headgear t | last run 15 days | form 62-321 | MARKET 34.7% | 09:00 median 2.50 | Matchbook 2.92
    comment: Lady Litigator won last time out, 15 days ago, and was second and third in the two runs before that, so she arrives fit and in form.
    DATA: model 28.3% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 27 May Newton Abbot Hurdle 16.8f Good 3/10; 5 Nov Plumpton Hurdle 20.5f Good 2/3 fig 97; 28 Nov Doncaster Hurdle 19.5f Good To Soft 1/7 fig 96
    DATA for: Trainer 27% wins (4/15), last 14 days; Last-run finishing speed +6.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 3 runs
- Clotilda (hrs_41052053) | 5yo M | 168lb | OR 115 | draw 0 | jockey Freddie Keighley(5) | trainer Paul Nicholls (14d 3/23) | headgear t | last run 243 days | form 22F32- | MARKET 15.6% | 09:00 median 6.00 | Matchbook 6.40
    comment: Clotilda has been consistently in the frame, finishing second last time out, third two starts back, and second five starts back, though she is yet to win in her last five.
    DATA: model 22.6% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 15 Jan Wincanton Chase 25.1f Heavy F/8; 26 Feb Taunton Chase 23f Good To Soft 3/8; 14 Apr Newton Abbot Chase 21f Good 2/4
    DATA for: Official rating 115, 7 lb above field average
    DATA against: Carries 7 lb more than average; Returns from a 243-day break; Fell or unseated in 1 of its last 3 jumps runs; First run over hurdles in our data
- Basilette (hrs_33110511) | 7yo M | 159lb | OR 106 | draw 0 | jockey Daniel Sansom(3) | trainer Seamus Mullins (14d 2/9) | headgear - | last run 33 days | form 41331P | MARKET 9.7% | 09:00 median 9.50 | Matchbook 10.00
    comment: Basilette won two starts back and again five starts back, with a third three starts back in between, so the form has real substance, though she was pulled up last time and returns after 33 days off. She has run on today's going and carries 159 lb, and that last-day flop is the one big risk.
    DATA: model 22.3% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 19 Oct Plumpton Hurdle 16f Good 3/5 fig 99; 5 Nov Plumpton Hurdle 16f Good 1/4 fig 101; 10 Nov Lingfield Hurdle 19.5f Good PU/5
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Pulled up in 1 of its last 5 jumps runs

## 3:36 Wincanton | race_id rac_32307462616 | PricedUp Now With Best Odds Guaranteed Handicap Hurdle Race
Hurdle | Class 5 | 3m0f150y | going Good To Firm | Turf | 5 runners | rating band 0-100 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Dublinofficecallin (hrs_52896921) | 5yo G | 165lb | OR 94 | draw 0 | jockey Conor O'Farrell | trainer Kerry Lee (14d 0/6) | headgear - | last run 17 days | form 1-7031 | MARKET 33.0% | 09:00 median 2.63 | Matchbook 2.98
    comment: The main risk is his 165 lb burden, which asks plenty off an official mark of 94.
    DATA: model 20.9% | style Held up (led 3% of runs) | runs in data 9 | last 3: 16 Jun Stratford Hurdle 16.3f Good 10/12; 12 Nov Hereford Hurdle 21.5f Good To Firm 3/7 fig 86; 26 Nov Taunton Hurdle 24f Good To Firm 1/8 fig 87
    DATA for: Best recent form figure 87, 7 lb above field average; Official rating 94, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- JPR Two (hrs_58535113) | 5yo G | 151lb | OR 80 | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 3/23) | headgear - | last run 23 days | form 86-38 | MARKET 29.4% | 09:00 median 3.00 | Matchbook 3.30
    DATA: model 16.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 4 Apr Newton Abbot Hurdle 18.5f Good 6/11; 28 Oct Newton Abbot Hurdle 21.5f Good To Soft 3/4; 20 Nov Chepstow Hurdle 19.5f Soft 8/12
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 80, 8 lb below field average; Last-run finishing speed -8.5% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Victory Shout (hrs_35767627) | 5yo G | 168lb | OR 97 | draw 0 | jockey Ciaran O'Shea(7) | trainer Syd Hosie (14d 2/9) | headgear - | last run 27 days | form 122-05 | MARKET 17.1% | 09:00 median 5.00 | Matchbook 5.80
    comment: Victory Shout arrives 27 days after a fifth last time out, with a second three starts back and another four starts back, plus a win five starts back, so he has a solid profile for this.
    DATA: model 25.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 12 Apr Wincanton Hurdle 15.2f Good 2/8; 9 Oct Chepstow Hurdle 16.1f Good To Soft 12/15; 16 Nov Plumpton Hurdle 16f Good To Soft 5/8 fig 90
    DATA for: Best recent form figure 90, 10 lb above field average; Official rating 97, 9 lb above field average; Trainer 22% wins (2/9), last 14 days
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 9 lb more than average
- Watchoutitscookie (hrs_29479247) | 8yo G | 142lb | OR 71 | draw 0 | jockey Isabelle Ryder(5) | trainer Nigel Hawke (14d 0/7) | headgear - | last run 33 days | form 0337P3 | MARKET 14.5% | 09:00 median 6.00 | Matchbook 6.80
    comment: Winless in his last six, Watchoutitscookie is hard to fancy, with a pulled up two starts back and a seventh three starts back blotting the book, though he was third last time out and has run over today's trip and going.
    DATA: model 9.8% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 5 Sep Stratford Chase 22.6f Good 7/10; 3 Oct Fontwell Chase 26f Good PU/4; 10 Nov Huntingdon Hurdle 20.5f Good 3/5 fig 64
    DATA for: Carries 17 lb less than average
    DATA against: Best recent form figure 64, 16 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 71, 17 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Colonial Empire (hrs_24541391) | 9yo G | 168lb | OR 97 | draw 0 | jockey David Noonan | trainer Mitchell Hunt & Tim Vaughan (14d 0/6) | headgear v | last run 35 days | form P22P-P | MARKET 6.0% | 09:00 median 15.00 | Matchbook 16.50
    DATA: model 27.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 30 Jan Catterick Hurdle 25.3f Soft 2/8; 26 Mar Chepstow Hurdle 23.6f Good To Soft PU/15; 8 Nov Ffos Las Hurdle 24f Soft PU/11
    DATA for: Official rating 97, 9 lb above field average
    DATA against: Carries 9 lb more than average; Pulled up in 2 of its last 3 jumps runs; Aged 9, older than most of this field
