# Card review packet: Lingfield (AW), 2026-12-14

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
{"meeting": "lingfield_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:12 Lingfield (AW) | race_id rac_32307571088 | AWC Finals Day At Newcastle 26th March Nursery Handicap Stakes
Flat | Class 4 | 6f1y | going Standard | AW | 6 runners | rating band 0-85 | age 2yo
DATA pace: Strong pace - 3 habitual front-runners (Uomo Valeroso, Beauty Box, Harry's Pop). A contested lead should set things up for horses coming from behind.
- Fully Stocked (hrs_65916823) | 2yo G | 135lb | OR 83 | draw 2 | jockey Sean Dylan Bowen | trainer Jennie Candlish (14d 9/35) | headgear - | last run 16 days | form 243211 | MARKET 33.9% | 09:00 median 2.62 | Matchbook 2.92
    comment: Fully Stocked arrives a two-time winner in his last six starts, successful last time out and two starts back, and only 16 days since his last run, so he should be fit.
    DATA: model 44.9% | style Held up (led 8% of runs) | runs in data 6 | last 3: 3 Oct Southwell Flat 7.1f Standard 2/10; 17 Oct Southwell (AW) Flat 6f Standard 1/11 fig 73; 28 Nov Southwell (AW) Flat 6f Standard 1/9 fig 80
    DATA for: Best recent form figure 80, 8 lb above field average; Official rating 83, 6 lb above field average; Trainer 26% wins (9/35), last 14 days; Has won at this trip or further; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 6 lb more than average
- Uomo Valeroso (hrs_17389284731) | 2yo C | 133lb | OR 81 | draw 3 | jockey Harry Davies | trainer Clive Cox (14d 1/7) | headgear - | last run 20 days | form 41 | MARKET 28.7% | 09:00 median 3.00 | Matchbook 3.50
    comment: Fourth two starts back doesn't help the case.
    DATA: model 16.3% | style Leader (led 38% of runs) | runs in data 2 | last 3: 14 Oct Kempton (AW) Flat 6f Standard / Slow 4/8 fig 58; 24 Nov Lingfield (AW) Flat 6f Standard 1/10 fig 61
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 61, 11 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Queen of Christmas (hrs_65287243) | 2yo F | 123lb | OR 71 | draw 4 | jockey Clifford Lee | trainer K. R. Burke (14d 1/6) | headgear - | last run 21 days | form 542 | MARKET 14.6% | 09:00 median 6.00 | Matchbook 6.80
    comment: Runner-up last time out, after a fourth two starts back and a fifth three starts back, Queen of Christmas arrives fresh enough after 21 days and has run over today's trip and going before.
    DATA: model 9.3% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 3 Jun Nottingham Flat 5f Good 5/10; 24 Jun Carlisle Flat 5f Good To Firm 4/4; 23 Nov Wolverhampton (AW) Flat 6f Standard 2/12 fig 76
    DATA for: Best recent form figure 76, 4 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Carries 6 lb less than average
    DATA against: Official rating 71, 6 lb below field average
- Harry's Pop (hrs_64324610) | 2yo G | 128lb | OR 76 | draw 1 | jockey Sean Levey | trainer Dylan Cunha (14d 2/14) | headgear - | last run 18 days | form 115324 | MARKET 12.7% | 09:00 median 7.50 | Matchbook 7.60
    comment: Harry's Pop has twice won in his last six starts and was a second two starts back, then a fourth last time out, 18 days ago, so he arrives fit and consistent, having run over today's trip and going. The main risk is that he's been unable to add to those wins in his last four outings.
    DATA: model 14.0% | style Leader (led 29% of runs) | runs in data 11 | last 3: 9 Oct Kempton Flat 6f Standard To Slow 3/10; 16 Nov Wolverhampton (AW) Flat 6f Standard 2/9 fig 76; 26 Nov Chelmsford (AW) Flat 6f Standard 4/7 fig 73
    DATA for: Best recent form figure 76, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Beauty Box (hrs_63650433) | 2yo F | 132lb | OR 80 | draw 5 | jockey Hector Crouch | trainer James Tate (14d 0/5) | headgear h | last run 81 days | form 421810 | MARKET 6.8% | 09:00 median 13.00 | Matchbook 14.50
    comment: The risk is an 81-day break and an unplaced run last time out, with 132 lb to carry from draw 5.
    DATA: model 6.6% | style Leader (led 38% of runs) | runs in data 6 | last 3: 25 Jun Newmarket Flat 6f Good To Firm 8/8; 5 Aug Yarmouth Flat 5.2f Good To Firm 1/5; 24 Sep Newmarket Flat 5f Good 11/11
    DATA for: Has won at this trip or further
    DATA against: Pace: likely to be taken on for the lead
- Quai Louis (hrs_17391927693) | 2yo C | 122lb | OR 70 | draw 6 | jockey Ashley Lewis(3) | trainer Ed Walker (14d 0/11) | headgear - | last run 42 days | form 6520 | MARKET 3.4% | 09:00 median 26.00 | Matchbook 32.00
    comment: Quai Louis is hard to fancy, unplaced last time out 42 days ago and winless in his last four, with a sixth four starts back and a fifth three back.
    DATA: model 8.9% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 30 Sep Kempton Flat 6f Standard To Slow 5/10; 15 Oct Brighton Flat 7f Good 2/12 fig 66; 2 Nov Chelmsford (AW) Flat 6f Standard 11/12 fig 50
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 66, 6 lb below field average; Official rating 70, 7 lb below field average; Trainer 0 wins from 11 runs, last 14 days

## 11:42 Lingfield (AW) | race_id rac_32307567214 | ARC All Weather Bonus Fillies' Novice Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m1y | going Standard | AW | 7 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- So This Is Love (hrs_17394744836) | 2yo F | 128lb | OR - | draw 2 | jockey Billy Loughnane | trainer Charlie Appleby (14d 1/4) | headgear p | last run 17 days | form 63 | MARKET 40.2% | 09:00 median 2.20 | Matchbook 2.34
    DATA: model 27.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 31 Oct Newmarket Flat 7f Good To Soft 6/11 fig 66; 27 Nov Southwell (AW) Flat 8f Standard 3/11 fig 55
    DATA for: Best recent form figure 66, 18 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Southover Gardens (hrs_17396119510) | 2yo F | 128lb | OR - | draw 1 | jockey Robert Havlin | trainer John & Thady Gosden (14d 2/11) | headgear - | last run - days | form - | MARKET 27.4% | 09:00 median 3.00 | Matchbook 3.65
    DATA: model 12.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- El Nawal (hrs_17396905932) | 2yo F | 128lb | OR - | draw 4 | jockey Clifford Lee | trainer Owen Burrows (14d 1/10) | headgear - | last run - days | form - | MARKET 12.8% | 09:00 median 6.50 | Matchbook 7.80
    DATA: model 12.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Lady Bb (hrs_17394557096) | 2yo F | 128lb | OR - | draw 7 | jockey Cieren Fallon | trainer William Haggas (14d 5/13) | headgear - | last run 17 days | form 74 | MARKET 8.9% | 09:00 median 10.00 | Matchbook 10.50
    DATA: model 15.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 28 Oct Nottingham Flat 8.5f Soft 7/9 fig 28; 27 Nov Southwell (AW) Flat 8f Standard 4/11 fig 52
    DATA for: Best recent form figure 52, 4 lb above field average; Trainer 38% wins (5/13), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Rose Deer (hrs_17395702310) | 2yo F | 128lb | OR - | draw 5 | jockey Hector Crouch | trainer James Tate (14d 0/5) | headgear - | last run 24 days | form 7 | MARKET 8.3% | 09:00 median 10.00 | Matchbook 12.50
    DATA: model 16.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Nov Wolverhampton (AW) Flat 8.5f Standard 7/11 fig 48
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Choir of Angels (hrs_17394300518) | 2yo F | 128lb | OR - | draw 3 | jockey Lewis Edmunds | trainer James Tate (14d 0/5) | headgear - | last run 17 days | form 06 | MARKET 1.6% | 09:00 median 53.00 | Matchbook 65.00
    DATA: model 7.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 4 Nov Kempton (AW) Flat 8f Standard / Slow 10/13 fig 36; 27 Nov Southwell (AW) Flat 8f Standard 6/9 fig 41
    DATA against: Best recent form figure 41, 7 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Jumeirah Pearl (hrs_66527440) | 2yo F | 128lb | OR - | draw 6 | jockey Paddy Bradley | trainer Ismail Mohammed & Jose Santos (14d 1/5) | headgear - | last run 17 days | form 08 | MARKET 0.8% | 09:00 median 126.00 | Matchbook 210.00
    DATA: model 9.5% | style Unknown | runs in data 2 | last 3: 7 Oct Kempton Flat 7f Standard To Slow 12/12; 27 Nov Southwell (AW) Flat 8f Standard 8/9 fig 33
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 33, 15 lb below field average; Last-run finishing speed -2.6% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on

## 12:12 Lingfield (AW) | race_id rac_32307569151 | All-Weather Championships Nursery Handicap Stakes
Flat | Class 5 | 1m1y | going Standard | AW | 7 runners | rating band 0-75 | age 2yo
DATA pace: Lone leader - Capricious Star is the only habitual front-runner and may be allowed an easy lead.
- Cloak of Power (hrs_17390683394) | 2yo F | 129lb | OR 69 | draw 5 | jockey Billy Loughnane | trainer George Boughey (14d 2/22) | headgear - | last run 40 days | form 34 | MARKET 34.9% | 09:00 median 2.50 | Matchbook 2.76
    comment: The one risk is a 40-day layoff, and she is yet to win in her last two starts.
    DATA: model 18.9% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 20 Oct Yarmouth Flat 8f Soft 3/5 fig 71; 4 Nov Kempton (AW) Flat 8f Standard / Slow 4/13 fig 67
    DATA for: Best recent form figure 71, 5 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Afif (hrs_17393175121) | 2yo C | 129lb | OR 69 | draw 7 | jockey Robert Havlin | trainer John & Thady Gosden (14d 2/11) | headgear - | last run 28 days | form 464 | MARKET 24.4% | 09:00 median 3.50 | Matchbook 4.00
    comment: He has run over today's trip and going and is fit after 28 days, but 129 lb from stall seven is a lot to ask.
    DATA: model 11.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 3 Oct Newmarket Flat 7f Good To Firm 4/4; 30 Oct Newmarket Flat 7f Good To Soft 6/12 fig 50; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 4/9 fig 46
    DATA against: Best recent form figure 50, 16 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights)
- Capricious Star (hrs_63811412) | 2yo F | 135lb | OR 75 | draw 4 | jockey Clifford Lee | trainer K. R. Burke (14d 1/6) | headgear p (1st time) | last run 21 days | form 332 | MARKET 14.0% | 09:00 median 6.00 | Matchbook 7.20
    comment: Capricious Star is yet to win in her last three starts but has been consistent, finishing second last time out, then a third two starts back, and a third three starts back, and she returns fresh after 21 days having run over today's trip and going. The risk is that she hasn't yet found the finishing kick to get her head in front, and she carries 135 lb.
    DATA: model 34.3% | style Leader (led 38% of runs) | runs in data 3 | last 3: 16 Oct Redcar Flat 7f Good 3/7 fig 63; 6 Nov Newcastle (AW) Flat 7f Standard 3/10 fig 63; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 2/5 fig 71
    DATA for: Best recent form figure 71, 5 lb above field average; Good recent finishing positions; First-time headgear; Pace: may get an uncontested lead
- Somers Isles (hrs_7000002254) | 2yo F | 131lb | OR 71 | draw 6 | jockey Callum Hutchinson | trainer Andrew Balding (14d 9/34) | headgear - | last run 26 days | form 23375 | MARKET 12.4% | 09:00 median 7.50 | Matchbook 7.60
    comment: Somers Isles has hit the frame three times in her last five, a third three starts back, a third four starts back and a second five starts back, and she has run over today's trip, returning fresh after 26 days with a yard in form (9/34).
    DATA: model 13.1% | style Unknown | runs in data 5 | last 3: 19 Sep Chester Flat 7f Heavy 3/11; 21 Oct Kempton (AW) Flat 7f Standard / Slow 7/14 fig 70; 18 Nov Kempton (AW) Flat 8f Standard / Slow 5/11 fig 68
    DATA for: Trainer 26% wins (9/34), last 14 days
- Global Success (hrs_63741895) | 2yo F | 127lb | OR 67 | draw 3 | jockey David Egan | trainer J. S. Moore (14d 0/8) | headgear b | last run 26 days | form 534923 | MARKET 9.6% | 09:00 median 9.00 | Matchbook 10.50
    comment: Global Success arrives in solid order, third last time out and a second two starts back, with that 26-day break looking fine.
    DATA: model 13.6% | style Midfield (led 5% of runs) | runs in data 12 | last 3: 3 Oct Redcar Flat 6f Good 9/13; 19 Oct Wolverhampton (AW) Flat 7f Standard 2/12 fig 68; 18 Nov Kempton (AW) Flat 8f Standard / Slow 3/11 fig 69
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Melchizedek (hrs_17391067218) | 2yo C | 135lb | OR 75 | draw 1 | jockey Paddy Bradley | trainer Pat Phelan (14d 0/2) | headgear - | last run 67 days | form 005 | MARKET 3.0% | 09:00 median 29.00 | Matchbook 40.00
    comment: Melchizedek is winless in his last three, finishing a fifth last time out after two unplaced runs, and the 67-day break adds to the doubts.
    DATA: model 3.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 20 Aug Leopardstown Flat 7f Good To Yielding 13/14; 21 Sep Listowel Flat 8f Yielding 11/11; 8 Oct Thurles Flat 8.3f Good To Yielding 5/14
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
- Zirconic (hrs_17391114153) | 2yo F | 128lb | OR 68 | draw 2 | jockey Kieren Fox | trainer Michael Attwater (14d 0/8) | headgear - | last run 45 days | form 54892 | MARKET 1.8% | 09:00 median 51.00 | Matchbook 60.00
    comment: Zirconic was second last time out after a ninth and an eighth in the two runs before, and she has run over today's trip and going, though she is yet to win in her last five starts and returns after 45 days off.
    DATA: model 5.4% | style Held up (led 4% of runs) | runs in data 5 | last 3: 26 Sep Haydock Flat 8f Heavy 8/9; 14 Oct Kempton (AW) Flat 7f Standard / Slow 9/10 fig 55; 30 Oct Newcastle (AW) Flat 8f Standard 2/5 fig 67
    DATA against: Trainer 0 wins from 8 runs, last 14 days

## 12:42 Lingfield (AW) | race_id rac_32307573025 | Midnite Built Different Handicap Stakes
Flat | Class 6 | 5f6y | going Standard | AW | 10 runners | rating band 0-55 | age 3yo+
DATA pace: Even - Two likely leaders (Stash The Cash, Battle Point). A fair, even gallop is most likely.
- Bridget's Baby (hrs_53777136) | 3yo F | 132lb | OR 52 | draw 1 | jockey Billy Loughnane | trainer Tony Carroll (14d 3/49) | headgear - | last run 12 days | form 721633 | MARKET 26.7% | 09:00 median 3.00 | Matchbook 3.75 | CHECK (skip line 2.85)
    comment: Bridget's Baby arrives fit after 12 days off, having finished third last time out and third two starts back, and she has run over today's distance and going before.
    DATA: model 14.0% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 26 Aug Wolverhampton Flat 5.1f Standard 6/6; 26 Oct Southwell (AW) Flat 5f Standard 3/9 fig 59; 2 Dec Southwell (AW) Flat 5f Standard 3/8 fig 49
    DATA for: Best recent form figure 59, 6 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Alafdhal (hrs_24102288) | 8yo G | 127lb | OR 47 | draw 8 | jockey David Egan | trainer Phil McEntee (14d 0/5) | headgear v | last run 6 days | form 656735 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.20
    comment: Alafdhal is yet to win in his last six starts, though a third two starts back and a fifth last time out show he's been running respectably, and he's back quickly after six days with experience of today's trip and going.
    DATA: model 12.6% | style Held up (led 4% of runs) | runs in data 10 | last 3: 17 Aug Wolverhampton Flat 5.1f Standard 7/9; 30 Nov Wolverhampton (AW) Flat 5f Standard 3/10 fig 47; 8 Dec Wolverhampton (AW) Flat 6f Standard 5/10 fig 41
    DATA against: Best recent form figure 47, 6 lb below field average
- Unico (hrs_35337001) | 5yo M | 131lb | OR 51 | draw 5 | jockey Harry Davies | trainer Chris Gordon (14d 4/14) | headgear p | last run 46 days | form -89830 | MARKET 12.8% | 09:00 median 7.00 | Matchbook 7.20
    comment: Yet to win in her last five starts, she also carries 131 lb from stall five, which is the main risk.
    DATA: model 16.6% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 14 Sep Windsor Flat 5.1f Good To Soft 8/12; 15 Oct Brighton Flat 6f Good 3/9 fig 55; 29 Oct Bath Flat 5.5f Soft 12/16 fig 39
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Trainer 29% wins (4/14), last 14 days
- Kiss Don't Tell (hrs_55700764) | 3yo F | 135lb | OR 55 | draw 6 | jockey Edward Greatrex | trainer Nick Littmoden (14d 0/2) | headgear - | last run 2 days | form 086420 | MARKET 11.8% | 09:00 median 7.00 | Matchbook 8.20
    comment: Kiss Don't Tell is yet to win in her last six, but a second two starts back shows her ability, and she has run over today's trip and going before.
    DATA: model 20.9% | style Held up (led 3% of runs) | runs in data 7 | last 3: 23 Nov Wolverhampton (AW) Flat 5f Standard 4/10 fig 50; 30 Nov Wolverhampton (AW) Flat 5f Standard 2/10 fig 55; 12 Dec Wolverhampton (AW) Flat 5f Standard 10/11 fig 42
    DATA for: Official rating 55, 7 lb above field average
    DATA against: Carries 6 lb more than average
- Stash The Cash (hrs_36023372) | 5yo G | 129lb | OR 49 | draw 3 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 2/18) | headgear tb | last run 21 days | form 662830 | MARKET 9.3% | 09:00 median 8.50 | Matchbook 11.00
    DATA: model 7.2% | style Leader (led 23% of runs) | runs in data 7 | last 3: 26 Oct Southwell (AW) Flat 5f Standard 8/10 fig 42; 3 Nov Wolverhampton (AW) Flat 5f Standard 3/9 fig 51; 23 Nov Wolverhampton (AW) Flat 5f Standard 10/10 fig 31
- Colors of Freedom (hrs_32371402) | 6yo M | 126lb | OR 45 | draw 10 | jockey Cieren Fallon | trainer Tony Carroll (14d 3/49) | headgear - | last run 196 days | form 343475 | MARKET 8.8% | 09:00 median 9.00 | Matchbook 12.00
    DATA: model 6.5% | style Prominent (led 29% of runs) | runs in data 14 | last 3: 2 Apr Southwell Flat 5f Standard 4/13; 5 May Wolverhampton Flat 5.1f Standard 7/8; 1 Jun Wolverhampton Flat 5.1f Standard 5/11
    DATA against: Returns from a 196-day break
- Vannessa (hrs_58133558) | 3yo F | 126lb | OR 45 | draw 2 | jockey Callum Hutchinson | trainer Patrick Chamings (14d 1/4) | headgear t | last run 39 days | form 7-665 | MARKET 7.1% | 09:00 median 12.00 | Matchbook 13.50
    comment: Vannessa is winless in her last four, finishing fifth last time out, then a sixth two starts back, a sixth three starts back and a seventh four back, so she is hard to fancy.
    DATA: model 3.7% | style Held up (led 8% of runs) | runs in data 3 | last 3: 2 Oct Wolverhampton Flat 6.1f Standard 6/7; 12 Oct Kempton Flat 6f Standard To Slow 6/7; 5 Nov Southwell (AW) Flat 5f Standard 5/13 fig 51
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped)
- Coolagh Magic (hrs_13961500) | 10yo G | 128lb | OR 48 | draw 7 | jockey William Carson | trainer Anthony Carson (14d 0/2) | headgear - | last run 18 days | form 641646 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 17.00
    comment: Coolagh Magic has run over today's trip and going and is fresh enough after 18 days, but he has finished sixth last time out and managed just one win, four starts back, in his last six.
    DATA: model 6.0% | style Held up (led 4% of runs) | runs in data 11 | last 3: 22 Aug Lingfield Flat 5f Standard 6/8; 2 Sep Bath Flat 5f Good 4/8; 26 Nov Chelmsford (AW) Flat 6f Standard 6/12 fig 53
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Aged 10, older than most of this field
- Apple's Angel (hrs_44721887) | 4yo F | 128lb | OR 48 | draw 4 | jockey Donagh Murphy(5) | trainer Jim Boyle (14d 1/8) | headgear - | last run 111 days | form 984652 | MARKET 3.0% | 09:00 median 29.00 | Matchbook 32.00
    comment: Apple's Angel was second last time out, but she is winless in her last six and a 111-day layoff is a worry, while carrying 128 lb from stall four doesn't help.
    DATA: model 7.2% | style Held up (led 3% of runs) | runs in data 6 | last 3: 7 Jul Brighton Flat 6f Good To Firm 6/11; 6 Aug Brighton Flat 7f Good To Firm 5/8; 25 Aug Lingfield Flat 5f Standard 2/9
    DATA against: Returns from a 111-day break
- Battle Point (hrs_27279063) | 7yo G | 126lb | OR 43 | draw 9 | jockey Kieren Fox | trainer Michael Attwater (14d 0/8) | headgear - | last run 111 days | form 577546 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 65.00
    comment: Winless in his last six, Battle Point has finished sixth last time out, a fourth two starts back, and nothing better than fifth otherwise, and he returns after 111 days off.
    DATA: model 5.3% | style Leader (led 23% of runs) | runs in data 10 | last 3: 31 Jul Bath Flat 5.7f Firm 5/9; 17 Aug Wolverhampton Flat 5.1f Standard 4/9; 25 Aug Lingfield Flat 5f Standard 6/9
    DATA against: Official rating 43, 5 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Returns from a 111-day break

## 1:12 Lingfield (AW) | race_id rac_32307580773 | Make The Move To Midnite Handicap Stakes (GBBPlus Race)
Flat | Class 2 | 1m2f | going Standard | AW | 6 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Port of London (hrs_54998209) | 4yo G | 138lb | OR 92 | draw 4 | jockey Billy Loughnane | trainer John & Thady Gosden (14d 2/11) | headgear p | last run 61 days | form 71-952 | MARKET 37.7% | 09:00 median 2.38 | Matchbook 2.56
    DATA: model 20.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 6 Aug Southwell Flat 11.1f Standard 9/12; 12 Sep Doncaster Flat 10.2f Good 5/12; 14 Oct Nottingham Flat 10f Good To Soft 2/11 fig 92
    DATA for: Best recent form figure 92, 8 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly)
- War Hawk (hrs_46046042) | 4yo G | 137lb | OR 91 | draw 2 | jockey Harry Davies | trainer Simon Crisford (14d 1/10) | headgear t | last run 19 days | form 655611 | MARKET 33.0% | 09:00 median 2.75 | Matchbook 2.88
    comment: War Hawk arrives in cracking nick, a winner last time out and again two starts back, and just 19 days since his last run, with experience over today's trip and going. The risk is the 137 lb he carries, with his earlier form a step down from his recent wins.
    DATA: model 37.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 30 Aug Goodwood Flat 9.9f Soft 6/10; 14 Oct Kempton (AW) Flat 11f Standard / Slow 1/13 fig 88; 25 Nov Kempton (AW) Flat 11f Standard / Slow 1/14 fig 89
    DATA for: Best recent form figure 89, 5 lb above field average; Last-run finishing speed +3.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Duke's Command (hrs_36738786) | 5yo G | 131lb | OR 85 | draw 1 | jockey Cieren Fallon | trainer David O'Meara (14d 2/20) | headgear - | last run 22 days | form 083652 | MARKET 11.5% | 09:00 median 7.00 | Matchbook 9.20
    comment: The risk is that he is yet to win in his last six starts, with a fifth and a sixth among the other recent efforts.
    DATA: model 15.7% | style Held up (led 4% of runs) | runs in data 10 | last 3: 7 Oct Nottingham Flat 8.3f Good To Soft 6/9; 19 Oct Southwell (AW) Flat 8f Standard 5/11 fig 86; 22 Nov Lingfield (AW) Flat 10f Standard 2/8 fig 81
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Crack On Boys (hrs_47621553) | 4yo G | 126lb | OR 80 | draw 5 | jockey David Egan | trainer Tom Clover (14d 0/1) | headgear - | last run 22 days | form 6-8984 | MARKET 11.0% | 09:00 median 7.50 | Matchbook 9.40
    comment: Winless in his last five, Crack On Boys is hard to fancy, having finished eighth, ninth and eighth before a fourth last time out, 22 days ago.
    DATA: model 7.6% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 20 Feb Southwell Flat 8.1f Standard 9/12; 12 Oct Kempton Flat 8f Standard To Slow 8/14; 22 Nov Lingfield (AW) Flat 10f Standard 4/8 fig 76
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 76, 8 lb below field average; Official rating 80, 8 lb below field average
- Sunset On Leros (hrs_53960221) | 3yo G | 132lb | OR 88 | draw 6 | jockey Hector Crouch | trainer Marco Botti (14d 4/16) | headgear t (1st time) | last run 44 days | form -83080 | MARKET 4.3% | 09:00 median 21.00 | Matchbook 23.00
    comment: Winless in his last five, Sunset On Leros was unplaced last time and eighth two starts back, with a third four runs ago his only top-three finish, so he is hard to fancy after 44 days off.
    DATA: model 5.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 20 Jun Ascot Flat 10f Good To Firm 12/16; 11 Jul Newmarket Flat 8f Good To Firm 8/8; 31 Oct Newmarket Flat 8f Good To Soft 10/14 fig 75
    DATA for: Trainer 25% wins (4/16), last 14 days; First-time headgear
    DATA against: Best recent form figure 75, 9 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Teumessias Fox (hrs_27889631) | 7yo G | 137lb | OR 91 | draw 3 | jockey John Egan | trainer Michael Wigham (14d 0/6) | headgear - | last run 55 days | form 35P096 | MARKET 2.5% | 09:00 median 41.00 | Matchbook 40.00
    DATA: model 13.8% | style Held up (led 8% of runs) | runs in data 7 | last 3: 21 Aug Hamilton Flat 12.1f Good To Soft 10/13; 6 Sep York Flat 10.3f Good To Soft 9/15; 20 Oct Newcastle (AW) Flat 12.5f Standard 6/9 fig 85
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Aged 7, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 1:42 Lingfield (AW) | race_id rac_32307574962 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 6 | 1m2f | going Standard | AW | 14 runners | rating band 0-55 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Blue Samuna (hrs_56065989) | 3yo F | 131lb | OR 52 | draw 9 | jockey Cieren Fallon | trainer James Owen (14d 7/41) | headgear - | last run 11 days | form 704562 | MARKET 17.0% | 09:00 median 4.50 | Matchbook 5.40 | CHECK (skip line 4.27)
    comment: Blue Samuna comes here in useful nick, second last time out just 11 days ago and with experience of today's trip and going, yet she is winless in her last six and was only sixth and fifth in the two runs before that.
    DATA: model 11.7% | style Held up (led 5% of runs) | runs in data 9 | last 3: 31 Oct Southwell (AW) Flat 8f Standard 5/14 fig 54; 7 Nov Southwell (AW) Flat 7f Standard 6/12 fig 50; 3 Dec Chelmsford (AW) Flat 10f Standard 2/6 fig 58
    DATA for: Best recent form figure 58, 6 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Last-run finishing speed +3.9% vs that field (finished strongly)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Poke The Bear (hrs_43827000) | 4yo G | 135lb | OR 54 | draw 11 | jockey Tyler Heard | trainer Hayley Burton (14d 1/5) | headgear t | last run 22 days | form 074543 | MARKET 16.2% | 09:00 median 4.50 | Matchbook 5.90
    comment: Poke The Bear heads into this on an upward curve, a third last time out following a fourth two starts back, and he returns fresh after 22 days having run over today's trip and going before.
    DATA: model 10.3% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 26 Jun Newmarket Flat 8f Good To Firm 5/7; 5 Nov Chelmsford (AW) Flat 10f Standard 4/14 fig 59; 22 Nov Lingfield (AW) Flat 10f Standard 3/12 fig 52
    DATA for: Best recent form figure 59, 7 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly)
- Coilltedudeisback (hrs_7000000273) | 3yo G | 129lb | OR 50 | draw 14 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 2/18) | headgear - | last run 2 days | form 03015 | MARKET 15.8% | 09:00 median 5.00 | Matchbook 5.70
    comment: He carries 129 lb from draw 14.
    DATA: model 9.7% | style Unknown | runs in data 5 | last 3: 15 Sep Wolverhampton Flat 6.1f Standard 10/12; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 1/11 fig 48; 12 Dec Wolverhampton (AW) Flat 9.5f Standard 5/8 fig 45
    DATA for: Has won at this trip or further
- Thundering Breeze (hrs_36302637) | 5yo M | 130lb | OR 49 | draw 5 | jockey Billy Loughnane | trainer Jamie Moore & Josh Moore (14d 5/26) | headgear - | last run 60 days | form 274631 | MARKET 9.3% | 09:00 median 8.00 | Matchbook 10.00
    comment: Won last time out and was third two starts back, so she arrives in good heart, and she has run over today's trip and going before.
    DATA: model 9.4% | style Unknown | runs in data 6 | last 3: 7 Aug Brighton Flat 9.9f Good To Firm 6/6; 1 Sep Brighton Flat 9.9f Good 3/10; 15 Oct Brighton Flat 10f Good 1/11 fig 52
    DATA for: Last-run finishing speed +4.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Uzincso (hrs_19261746) | 10yo G | 134lb | OR 53 | draw 3 | jockey David Egan | trainer John Butler (14d 1/17) | headgear p | last run 22 days | form 346892 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 13.50
    comment: Uzincso bounced back with a second last time out, 22 days ago, and has run over today's trip and on this going before.
    DATA: model 7.0% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 23 Sep Kempton Flat 11f Standard To Slow 8/14; 26 Oct Kempton (AW) Flat 11f Standard / Slow 9/10 fig 32; 22 Nov Lingfield (AW) Flat 10f Standard 2/12 fig 51
    DATA against: Aged 10, older than most of this field
- Shielas Well (hrs_42163240) | 4yo F | 129lb | OR 48 | draw 6 | jockey Edward Greatrex | trainer Ian Williams (14d 2/22) | headgear p | last run 14 days | form 330063 | MARKET 6.7% | 09:00 median 10.00 | Matchbook 16.00
    comment: Shielas Well was third last time out and fresh enough after 14 days, having run over today's trip and going before, but she is winless in her last six and was only sixth two starts back.
    DATA: model 6.1% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 20 Nov Wolverhampton (AW) Flat 8.5f Standard 10/13 fig 31; 22 Nov Lingfield (AW) Flat 10f Standard 6/12 fig 45; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 3/12 fig 49
    DATA for: Last-run finishing speed +3.2% vs that field (finished strongly)
- Herstmonceux (hrs_65484783) | 3yo G | 129lb | OR 50 | draw 7 | jockey Lewis Edmunds | trainer William Muir & Chris Grassick (14d 1/6) | headgear b (1st time) | last run 20 days | form 5376 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 17.00
    comment: Winless in his last four, Herstmonceux was sixth last time out and seventh the run before, so the trend is the wrong way, and carrying 129 lb from draw 7 makes him hard to fancy.
    DATA: model 7.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 21 Aug Salisbury Flat 9.9f Good 3/5; 28 Sep Wolverhampton Flat 8.6f Standard 7/11; 24 Nov Lingfield (AW) Flat 10f Standard 6/14 fig 51
    DATA for: First-time headgear
- Bennyworth (hrs_60752734) | 3yo G | 128lb | OR 49 | draw 13 | jockey Hector Crouch | trainer Jim Boyle (14d 1/8) | headgear b | last run 7 days | form 486029 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 18.00
    comment: Bennyworth is hard to fancy, beaten into ninth last time out and winless in his last six, with a second two starts back the only real bright spot in a patchy run.
    DATA: model 7.1% | style Prominent (led 4% of runs) | runs in data 15 | last 3: 5 Nov Chelmsford (AW) Flat 10f Standard 11/14 fig 22; 24 Nov Lingfield (AW) Flat 10f Standard 2/14 fig 53; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 9/12 fig 42
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
- Muy Muy Loco (hrs_41305026) | 4yo G | 130lb | OR 49 | draw 2 | jockey Paddy Bradley | trainer Simon Dow (14d 0/7) | headgear h | last run 22 days | form 054899 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 18.50
    comment: Muy Muy Loco is winless in his last six, with a ninth last time out and another ninth before that, though he has run over today's trip and going and returns after 22 days.
    DATA: model 4.9% | style Held up (led 4% of runs) | runs in data 10 | last 3: 15 Oct Brighton Flat 10f Good 8/9; 5 Nov Chelmsford (AW) Flat 10f Standard 9/14 fig 48; 22 Nov Lingfield (AW) Flat 10f Standard 9/12 fig 43
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Celtic Spirit (hrs_57686895) | 4yo G | 131lb | OR 50 | draw 1 | jockey Robert Havlin | trainer Karen Jewell (14d 0/1) | headgear p | last run 39 days | form 277223 | MARKET 4.4% | 09:00 median 15.00 | Matchbook 26.00
    comment: Celtic Spirit arrives having finished third last time out, and a second two starts back, so he has been getting close, yet he remains winless in his last six and carries 131 lb from stall one after 39 days off.
    DATA: model 11.7% | style Midfield (led 8% of runs) | runs in data 9 | last 3: 6 Oct Brighton Flat 8f Good To Firm 2/10; 15 Oct Brighton Flat 10f Good 2/9 fig 51; 5 Nov Chelmsford (AW) Flat 10f Standard 3/14 fig 57
    DATA for: Best recent form figure 57, 5 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Good recent finishing positions
- Infantry Officer (hrs_40919452) | 4yo G | 131lb | OR 50 | draw 4 | jockey William Carson | trainer Tony Carroll (14d 3/49) | headgear h | last run 21 days | form 796-80 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 30.00
    comment: Infantry Officer is winless in his last five, finishing eighth two starts back and sixth three starts back before going unplaced last time, though he has run over today's trip and going and returns after 21 days.
    DATA: model 2.6% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 7 Nov Southwell (AW) Flat 7f Standard 8/12 fig 47; 23 Nov Newcastle (AW) Flat 8f Standard 13/14 fig 31
    DATA against: Best recent form figure 47, 5 lb below field average; Last-run finishing speed -3.7% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Maith Mar Or (hrs_55304221) | 4yo F | 134lb | OR 53 | draw 12 | jockey Jason Watson | trainer John Berry (14d 0/1) | headgear - | last run 24 days | form 4-3565 | MARKET 2.1% | 09:00 median 41.00 | Matchbook 46.00
    DATA: model 2.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 23 Jul Yarmouth Flat 11.5f Good To Firm 5/5; 6 Aug Newmarket Flat 12f Good To Firm 6/6; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 5/13 fig 53
- Invigorated (hrs_51308369) | 4yo F | 131lb | OR 50 | draw 8 | jockey Rhys Clutterbuck | trainer Pat Phelan (14d 0/2) | headgear - | last run 490 days | form 07000- | MARKET 1.1% | 09:00 median 51.00 | Matchbook 190.00
    comment: Invigorated is hard to fancy: she has been unplaced in her last three outings, was seventh four starts back and returns after 490 days off.
    DATA: model 6.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 490-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Gatlinburg (hrs_56338660) | 3yo G | 129lb | OR 50 | draw 10 | jockey Kieren Fox | trainer Michael Attwater (14d 0/8) | headgear p | last run 18 days | form 405970 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 180.00
    comment: The risk is a winless recent spell, with unplaced last time out and a ninth three starts back.
    DATA: model 3.9% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 13 Oct Leicester Flat 10f Good To Soft 9/13; 28 Oct Kempton (AW) Flat 8f Standard / Slow 7/10 fig 49; 26 Nov Chelmsford (AW) Flat 13.5f Standard 12/13
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions

## 2:12 Lingfield (AW) | race_id rac_32307576899 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 6 | 6f1y | going Standard | AW | 12 runners | rating band 0-65 | age 3yo+
DATA pace: Lone leader - Alashos is the only habitual front-runner and may be allowed an easy lead.
- Pedros Dream (hrs_59186190) | 3yo G | 132lb | OR 62 | draw 7 | jockey Billy Loughnane | trainer Tony Carroll (14d 3/49) | headgear - | last run 14 days | form -52233 | MARKET 24.8% | 09:00 median 3.25 | Matchbook 3.70 | CHECK (skip line 3.09)
    comment: Pedros Dream arrives in solid form, third last time out and third again two starts back, with seconds before that, and he's fit after 14 days off, having run over today's trip and going. The risk is he's yet to win in his last five and carries 132 lb.
    DATA: model 30.5% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 8 Oct Bath Flat 5f Good 2/14; 29 Oct Bath Flat 5.5f Soft 3/12 fig 66; 30 Nov Kempton (AW) Flat 6f Standard / Slow 3/10 fig 70
    DATA for: Best recent form figure 70, 17 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Official rating 62, 5 lb above field average; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Staniel Cay (hrs_53994080) | 3yo G | 131lb | OR 61 | draw 8 | jockey Kieren Fox | trainer Charlie Pike (14d 0/7) | headgear - | last run 6 days | form 456623 | MARKET 20.7% | 09:00 median 4.00 | Matchbook 4.30
    comment: He has run over today's trip and on the going, though he's yet to win in his last six starts.
    DATA: model 19.6% | style Held up (led 5% of runs) | runs in data 10 | last 3: 20 Oct Newcastle (AW) Flat 5f Standard 6/13 fig 56; 30 Nov Kempton (AW) Flat 6f Standard / Slow 2/10 fig 69; 8 Dec Southwell (AW) Flat 6f Standard 3/13 fig 59
    DATA for: Best recent form figure 69, 16 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Last-run finishing speed +2.2% vs that field (finished strongly); Good recent finishing positions
- Herculeus (hrs_45346098) | 4yo G | 135lb | OR 65 | draw 9 | jockey Edward Greatrex | trainer William Muir & Chris Grassick (14d 1/6) | headgear b | last run 23 days | form 060802 | MARKET 18.3% | 09:00 median 4.33 | Matchbook 5.10
    comment: The risk is a winless record in his last six starts, with only that second to lift a run of unplaced efforts.
    DATA: model 12.1% | style Held up (led 5% of runs) | runs in data 8 | last 3: 24 Sep Southwell Flat 7.1f Standard 8/9; 28 Oct Kempton (AW) Flat 7f Standard / Slow 10/13 fig 57; 21 Nov Lingfield (AW) Flat 6f Standard 2/10 fig 64
    DATA for: Best recent form figure 64, 11 lb above field average; Official rating 65, 8 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Carries 8 lb more than average
- Watermelon Sugar (hrs_23566858) | 7yo G | 128lb | OR 58 | draw 11 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/4) | headgear - | last run 146 days | form 210089 | MARKET 13.1% | 09:00 median 4.33 | Matchbook 10.50
    comment: Watermelon Sugar is hard to fancy, having finished a ninth last time out and an eighth two starts back before a 146-day break, but he did win five starts back, and he has run over today's distance and going before.
    DATA: model 3.2% | style Held up (led 3% of runs) | runs in data 6 | last 3: 21 May Southwell Flat 6.1f Standard 11/11; 1 Jun Wolverhampton Flat 6.1f Standard 8/12; 21 Jul Wolverhampton Flat 6.1f Standard 9/11
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions; Returns from a 146-day break
- Alashos (hrs_41662264) | 4yo G | 126lb | OR 56 | draw 12 | jockey Harry Davies | trainer Chris Gordon (14d 4/14) | headgear p | last run 93 days | form 814792 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 14.50
    comment: Alashos bounced back with a second last time out, and he has run over today's trip and going, but a ninth and a seventh before that show inconsistency, and 93 days off is a long break.
    DATA: model 5.4% | style Leader (led 38% of runs) | runs in data 9 | last 3: 22 Jun Windsor Flat 6.1f Good To Firm 7/11; 18 Aug Lingfield Flat 6f Standard 9/9; 12 Sep Lingfield Flat 6f Standard 2/10
    DATA for: Trainer 29% wins (4/14), last 14 days; Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Returns from a 93-day break
- Elvetham (hrs_43797187) | 4yo G | 132lb | OR 62 | draw 10 | jockey Robert Havlin | trainer Conrad Allen (14d 0/4) | headgear b | last run 23 days | form 016958 | MARKET 5.4% | 09:00 median 14.00 | Matchbook 18.00
    comment: Elvetham was last seen 23 days ago and has finished eighth, fifth, ninth and sixth in his last four, though he did win five starts back and has run over today's trip and going.
    DATA: model 6.7% | style Held up (led 3% of runs) | runs in data 18 | last 3: 21 Oct Kempton (AW) Flat 6f Standard / Slow 9/12 fig 57; 2 Nov Chelmsford (AW) Flat 5f Standard 5/7 fig 58; 21 Nov Lingfield (AW) Flat 6f Standard 8/10 fig 54
    DATA for: Best recent form figure 58, 5 lb above field average; Official rating 62, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average
- Southbank (hrs_35149359) | 5yo G | 117lb | OR 47 | draw 1 | jockey Sean Dylan Bowen | trainer Chris Gordon (14d 4/14) | headgear p | last run 49 days | form 623007 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 38.00
    comment: Southbank has finished seventh last time out and is without a win in his last six starts, with a gap of 49 days since that run adding to the doubts.
    DATA: model 2.9% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 13 Sep Bath Flat 5.7f Good To Soft 13/17; 30 Sep Kempton Flat 6f Standard To Slow 10/11; 26 Oct Kempton (AW) Flat 6f Standard / Slow 7/12 fig 42
    DATA for: Trainer 29% wins (4/14), last 14 days; Carries 10 lb less than average
    DATA against: Best recent form figure 42, 11 lb below field average; Official rating 47, 10 lb below field average; Poor recent finishing positions
- Sedgemoor (hrs_34471864) | 5yo G | 116lb | OR 46 | draw 2 | jockey Connor Planas | trainer John Ryan (14d 0/3) | headgear b | last run 12 days | form 309690 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    comment: Sedgemoor is hard to fancy, unplaced last time and a ninth and a sixth in the two runs before that, with a third six starts back his only top-three finish in recent form.
    DATA: model 2.4% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 17 Jul Newmarket Flat 7f Good To Firm 6/6; 20 Oct Newcastle (AW) Flat 6f Standard 9/12 fig 40; 2 Dec Newcastle (AW) Flat 6f Standard 14/14 fig 31
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Best recent form figure 40, 13 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 46, 11 lb below field average; Poor recent finishing positions
- Royal Jet (hrs_31069367) | 6yo G | 129lb | OR 59 | draw 5 | jockey William Carson | trainer Tony Carroll (14d 3/49) | headgear - | last run 14 days | form 179098 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 55.00
    comment: Royal Jet has been out of sorts lately, finishing eighth last time out and a ninth two starts back, with his one win coming six starts back.
    DATA: model 5.5% | style Held up (led 4% of runs) | runs in data 12 | last 3: 4 Nov Kempton (AW) Flat 8f Standard / Slow 12/13 fig 25; 16 Nov Wolverhampton (AW) Flat 7f Standard 9/11 fig 53; 30 Nov Kempton (AW) Flat 6f Standard / Slow 8/10 fig 48
    DATA for: Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Barnsnape Boy (hrs_37702378) | 5yo G | 116lb | OR 44 | draw 4 | jockey Tyler Heard | trainer Jim Boyle (14d 1/8) | headgear p | last run 20 days | form 487387 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 50.00
    comment: A third three starts back is the best of it, and he has run over today's trip and going before, 20 days since his last outing.
    DATA: model 3.6% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 6 Oct Brighton Flat 7f Good To Firm 3/10; 29 Oct Bath Flat 5.5f Soft 8/16 fig 42; 24 Nov Lingfield (AW) Flat 7f Standard 7/11 fig 39
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Best recent form figure 42, 11 lb below field average; Official rating 44, 13 lb below field average
- Dawn Romance (hrs_52897208) | 3yo F | 133lb | OR 63 | draw 6 | jockey David Egan | trainer John Butler (14d 1/17) | headgear - | last run 11 days | form 607066 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 100.00
    comment: Dawn Romance is yet to win in her last six, with a sixth last time out and a sixth two starts back, but she has run over today's trip and going and returns quickly after 11 days.
    DATA: model 5.5% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 9 Sep Cork Flat 6f Good 20/22; 4 Nov Kempton (AW) Flat 6f Standard / Slow 6/7 fig 51; 3 Dec Chelmsford (AW) Flat 6f Standard 6/6 fig 43
    DATA for: Official rating 63, 6 lb above field average
    DATA against: Recent figures 12 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average
- Nezeeh (hrs_36664488) | 5yo G | 127lb | OR 57 | draw 3 | jockey Finley Marsh | trainer Jim & Suzi Best (14d 0/6) | headgear - | last run 49 days | form 809690 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 140.00
    comment: Nezeeh is winless in his last six, with a ninth and a sixth among his recent finishes, but he has run over today's trip and going and returns after 49 days off.
    DATA: model 2.6% | style Held up (led 3% of runs) | runs in data 10 | last 3: 23 Sep Kempton Flat 6f Standard To Slow 6/11; 14 Oct Kempton (AW) Flat 8f Standard / Slow 9/10 fig 43; 26 Oct Kempton (AW) Flat 6f Standard / Slow 11/12 fig 32
    DATA against: Best recent form figure 43, 10 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 2:42 Lingfield (AW) | race_id rac_32307578836 | AWC Season 14 Handicap Stakes (Div I)
Flat | Class 6 | 1m1y | going Standard | AW | 12 runners | rating band 0-60 | age 3yo+
DATA pace: Even - Two likely leaders (Burford Beauty, Denby's Dream). A fair, even gallop is most likely.
- Mooncoin (hrs_62360858) | 3yo F | 131lb | OR 57 | draw 12 | jockey Cieren Fallon | trainer Jack Jones (14d 2/6) | headgear - | last run 7 days | form 90932 | MARKET 37.9% | 09:00 median 2.20 | Matchbook 2.42
    comment: Mooncoin arrives in fair shape after a second last time out and a third two starts back, quick to reappear just seven days on, and she has run over today's trip and going before.
    DATA: model 15.4% | style Held up (led 4% of runs) | runs in data 5 | last 3: 2 Oct Dundalk Flat 7f Standard 9/13; 21 Nov Lingfield (AW) Flat 8f Standard 3/11 fig 60; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 2/12 fig 60
    DATA for: Best recent form figure 60, 9 lb above field average; Trainer 33% wins (2/6), last 14 days; Good recent finishing positions
- Blue Hill (hrs_50435315) | 3yo F | 132lb | OR 58 | draw 4 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 2/18) | headgear b | last run 2 days | form 573435 | MARKET 12.0% | 09:00 median 6.50 | Matchbook 8.00
    comment: Blue Hill has been thereabouts, with a third two starts back and another third four starts back, and she has run over today's trip and on this going before.
    DATA: model 13.5% | style Held up (led 4% of runs) | runs in data 9 | last 3: 25 Nov Kempton (AW) Flat 8f Standard / Slow 4/12 fig 56; 2 Dec Newcastle (AW) Flat 8f Standard 3/10 fig 57; 12 Dec Wolverhampton (AW) Flat 9.5f Standard 5/7 fig 51
    DATA for: Best recent form figure 57, 6 lb above field average
- Burford Beauty (hrs_54525485) | 4yo F | 132lb | OR 57 | draw 7 | jockey Billy Loughnane | trainer Charlie Clover (14d 0/5) | headgear t | last run 11 days | form 081384 | MARKET 11.8% | 09:00 median 6.75 | Matchbook 8.20
    comment: Fourth last time out and quick back after 11 days, Burford Beauty has run over today's trip and on this going, but an eighth two starts back and just one win in her last six leave her inconsistent, and 132 lb from stall seven is no gift.
    DATA: model 14.9% | style Leader (led 38% of runs) | runs in data 8 | last 3: 19 Oct Southwell (AW) Flat 7f Standard 3/9 fig 58; 7 Nov Southwell (AW) Flat 8f Standard 8/11 fig 48; 3 Dec Southwell (AW) Flat 8f Standard 4/10 fig 54
    DATA for: Best recent form figure 58, 7 lb above field average
- Roccobear (hrs_57590183) | 3yo G | 130lb | OR 56 | draw 3 | jockey Clifford Lee | trainer J. R. Jenkins (14d 1/5) | headgear b (1st time) | last run 19 days | form 635435 | MARKET 8.0% | 09:00 median 9.50 | Matchbook 12.50
    DATA: model 11.2% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 29 Sep Wolverhampton Flat 7.2f Standard 4/10; 28 Oct Kempton (AW) Flat 8f Standard / Slow 3/6 fig 61; 25 Nov Kempton (AW) Flat 8f Standard / Slow 5/12 fig 54
    DATA for: Best recent form figure 61, 10 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days; First-time headgear
- Majd Al Kazem (hrs_53572638) | 3yo G | 134lb | OR 60 | draw 6 | jockey David Egan | trainer Hilal Kobeissi (14d 0/0) | headgear t (1st time) | last run 53 days | form 8-8700 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 13.00
    comment: Majd Al Kazem is winless in his last five, with unplaced efforts last time out and two starts back and a seventh and two eighths before that, and he returns after 53 days off.
    DATA: model 7.6% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 28 Sep Wolverhampton Flat 9.5f Standard 7/11; 13 Oct Wolverhampton Flat 12.2f Standard 10/11; 22 Oct Newmarket Flat 8f Soft 11/13 fig 39
    DATA for: First-time headgear
    DATA against: Best recent form figure 39, 12 lb below field average; Recent figures 21 lb below its current mark (looks high in the weights); Last-run finishing speed -3.9% vs that field (faded); Poor recent finishing positions
- My Boy Harry (hrs_45568460) | 4yo G | 133lb | OR 58 | draw 1 | jockey Tyler Heard | trainer Hayley Burton (14d 1/5) | headgear b | last run 5 days | form 344945 | MARKET 6.5% | 09:00 median 12.00 | Matchbook 13.50
    comment: Fifth last time out and only five days ago, so he's fit, and he's finished fourth in three of his last six, with a third six starts back; he has run over today's trip and going, but he's yet to win in that spell.
    DATA: model 9.5% | style Held up (led 3% of runs) | runs in data 18 | last 3: 20 Oct Yarmouth Flat 6f Soft 9/9 fig 32; 19 Nov Lingfield (AW) Flat 7f Standard 4/13 fig 58; 9 Dec Kempton (AW) Flat 7f Standard / Slow 5/11 fig 54
    DATA for: Best recent form figure 58, 7 lb above field average; Trainer 20% wins (1/5), last 14 days
- Denby's Dream (hrs_54998244) | 3yo F | 129lb | OR 55 | draw 9 | jockey Kieren Fox | trainer Charlie Pike (14d 0/7) | headgear h | last run 20 days | form 166608 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 18.50
    comment: Denby's Dream is hard to fancy after an eighth last time out and an unplaced run before that, preceded by sixth, sixth, sixth, with her one win six starts back now a distant memory.
    DATA: model 5.4% | style Leader (led 57% of runs) | runs in data 13 | last 3: 13 Sep Bath Flat 8f Good To Soft 6/10; 29 Sep Bath Flat 8f Good To Firm 11/12; 24 Nov Lingfield (AW) Flat 7f Standard 8/13 fig 50
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Viviana (hrs_63840028) | 3yo F | 133lb | OR 59 | draw 11 | jockey Sean Dylan Bowen | trainer Charlie Johnston (14d 3/16) | headgear - | last run 12 days | form 276294 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 23.00
    DATA: model 11.0% | style Prominent (led 4% of runs) | runs in data 11 | last 3: 15 Sep Redcar Flat 8f Good 2/13; 30 Oct Newcastle (AW) Flat 7f Standard 9/11 fig 49; 2 Dec Newcastle (AW) Flat 8f Standard 4/10 fig 55
    DATA for: Best recent form figure 55, 4 lb above field average
- So Chic (hrs_30589216) | 6yo M | 121lb | OR 46 | draw 10 | jockey Oliver Carmichael(5) | trainer Stephanie Cassidy (14d 0/1) | headgear - | last run 20 days | form 620870 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 48.00
    comment: So Chic is hard to fancy, winless in her last six and unplaced last time out after a seventh and an eighth, with a second five starts back her only glimpse of form.
    DATA: model 1.6% | style Held up (led 4% of runs) | runs in data 9 | last 3: 13 Oct Wolverhampton Flat 7.2f Standard 8/9; 3 Nov Wolverhampton (AW) Flat 7f Standard 7/11 fig 39; 24 Nov Lingfield (AW) Flat 7f Standard 11/13 fig 35
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 39, 12 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 46, 9 lb below field average; Poor recent finishing positions
- Parole Board (hrs_55948249) | 3yo F | 120lb | OR 43 | draw 5 | jockey John Egan | trainer Pat Phelan (14d 0/2) | headgear - | last run 20 days | form 58-780 | MARKET 2.0% | 09:00 median 21.00 | Matchbook 190.00
    comment: On the plus side, she has run over today's trip and going, and returns after 20 days from draw 5.
    DATA: model 2.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 21 Jan Lingfield Flat 8f Standard 7/8; 14 Apr Lingfield Flat 8f Standard 8/12; 24 Nov Lingfield (AW) Flat 10f Standard 12/14 fig 26
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 26, 25 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Official rating 43, 12 lb below field average; Poor recent finishing positions
- The Organiser (hrs_24846486) | 7yo G | 127lb | OR 52 | draw 2 | jockey Edward Greatrex | trainer Mark Pattinson (14d 0/2) | headgear t | last run 18 days | form 535740 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 110.00
    comment: The Organiser is hard to fancy, unplaced last time and winless in his last six, with a fifth, a seventh and a fourth the best of the recent efforts bar a third five starts back.
    DATA: model 5.6% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 6 Oct Brighton Flat 7f Good To Firm 7/10; 15 Oct Brighton Flat 7f Good 4/13 fig 56; 26 Nov Chelmsford (AW) Flat 7f Standard 12/12 fig 13
    DATA for: Best recent form figure 56, 5 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Aged 7, older than most of this field
- Lady McC (hrs_50965047) | 4yo F | 135lb | OR 60 | draw 8 | jockey Callum Hutchinson | trainer Daniel Steele (14d 0/0) | headgear - | wind surgery | last run 97 days | form 580-80 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 240.00
    comment: The main risk is a 97-day absence, with 135 lb to carry from stall 8.
    DATA: model 2.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 30 Apr Lingfield Flat 10f Standard 8/9; 8 Sep Goodwood Flat 9.9f Soft 10/10
    DATA against: Last-run finishing speed -9.4% vs that field (faded); Carries 5 lb more than average; Returns from a 97-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 3:12 Lingfield (AW) | race_id rac_32307906189 | AWC Season 14 Handicap Stakes (Div II)
Flat | Class 6 | 1m1y | going Standard | AW | 11 runners | rating band 0-60 | age 3yo+
DATA pace: Even - Two likely leaders (Union Island, Rokuni). A fair, even gallop is most likely.
- Cephalus (hrs_25637906) | 7yo G | 135lb | OR 60 | draw 2 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/4) | headgear b | last run 137 days | form 908900 | MARKET 21.2% | 09:00 median 3.50 | Matchbook 4.80 | CHECK (skip line 3.32)
    comment: The risk is clear: he is winless in his last six, with a 137-day absence to overcome.
    DATA: model 4.5% | style Held up (led 3% of runs) | runs in data 7 | last 3: 20 May Kempton Flat 8f Standard To Slow 9/12; 7 Jul Wolverhampton Flat 8.6f Standard 10/12; 30 Jul Wolverhampton Flat 8.6f Standard 11/11
    DATA for: Official rating 60, 6 lb above field average
    DATA against: Poor recent finishing positions; Carries 5 lb more than average; Returns from a 137-day break; Aged 7, older than most of this field
- Dandy Khan (hrs_41661438) | 4yo F | 129lb | OR 54 | draw 1 | jockey Billy Loughnane | trainer Jim Boyle (14d 1/8) | headgear p | last run 20 days | form 633694 | MARKET 15.0% | 09:00 median 5.50 | Matchbook 6.20
    comment: Fourth last time out 20 days ago, and a third four and five starts back, but she's winless in her last six and a ninth two starts ago shows the inconsistency.
    DATA: model 5.4% | style Held up (led 4% of runs) | runs in data 17 | last 3: 28 Aug Sandown Flat 8f Good 6/7; 10 Sep Epsom Downs Flat 8.5f Good To Soft 9/9; 24 Nov Lingfield (AW) Flat 7f Standard 4/13 fig 53
- Way To Dubai (hrs_31022481) | 7yo G | 133lb | OR 58 | draw 8 | jockey Jason Watson | trainer Michael Appleby (14d 7/29) | headgear p | last run 13 days | form 437554 | MARKET 14.5% | 09:00 median 5.50 | Matchbook 6.60
    comment: Fit after just 13 days, Way To Dubai has run over today's trip and going before, and he's yet to win in his last six, though a fourth last time out keeps him in the picture.
    DATA: model 12.0% | style Prominent (led 3% of runs) | runs in data 19 | last 3: 21 Nov Lingfield (AW) Flat 6f Standard 5/10 fig 58; 24 Nov Lingfield (AW) Flat 8f Standard 5/12 fig 60; 1 Dec Wolverhampton (AW) Flat 7f Standard 4/9 fig 55
    DATA for: Trainer 24% wins (7/29), last 14 days; Has won at this trip or further
    DATA against: Aged 7, older than most of this field
- Upsomdowns (hrs_56406812) | 3yo C | 132lb | OR 58 | draw 9 | jockey Paddy Bradley | trainer Pat Phelan (14d 0/2) | headgear p | last run 19 days | form 804043 | MARKET 13.7% | 09:00 median 6.00 | Matchbook 6.80
    comment: The risk is that he is winless in his last six, with 132 lb to carry from draw 9.
    DATA: model 16.3% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 7 Oct Kempton Flat 7f Standard To Slow 10/14; 28 Oct Kempton (AW) Flat 8f Standard / Slow 4/10 fig 67; 25 Nov Kempton (AW) Flat 8f Standard / Slow 3/12 fig 58
    DATA for: Best recent form figure 67, 10 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped)
- Lili Marleen (hrs_46944569) | 4yo F | 132lb | OR 57 | draw 6 | jockey Hector Crouch | trainer Jack Jones (14d 2/6) | headgear b | last run 17 days | form 892180 | MARKET 12.2% | 09:00 median 7.00 | Matchbook 7.60
    comment: Lili Marleen won three starts back and was second the run before, but she was unplaced last time out and eighth two starts back.
    DATA: model 13.8% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 1/13 fig 59; 31 Oct Southwell (AW) Flat 8f Standard 8/14 fig 53; 27 Nov Southwell (AW) Flat 8f Standard 11/13 fig 48
    DATA for: Trainer 33% wins (2/6), last 14 days; Has won at this trip or further
- Union Island (hrs_36354087) | 5yo G | 132lb | OR 57 | draw 5 | jockey Sean Dylan Bowen | trainer Charlie Johnston (14d 3/16) | headgear p | last run 37 days | form 463074 | MARKET 8.3% | 09:00 median 9.50 | Matchbook 11.50
    DATA: model 5.2% | style Leader (led 57% of runs) | runs in data 16 | last 3: 8 Oct Southwell Flat 8.1f Standard 12/12; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 7/11 fig 55; 7 Nov Southwell (AW) Flat 8f Standard 4/11 fig 56
    DATA for: Has won at this trip or further
- Dalmally (hrs_41938638) | 4yo G | 134lb | OR 59 | draw 4 | jockey Edward Greatrex | trainer Mark Pattinson (14d 0/2) | headgear - | last run 56 days | form 863715 | MARKET 4.9% | 09:00 median 16.00 | Matchbook 20.00
    comment: Dalmally was a winner two starts back and a fifth last time out, and he has run over today's trip and going before, but 56 days off is a concern and his other recent runs read seventh, third, sixth and eighth.
    DATA: model 18.2% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 23 Jul Sandown Flat 8f Good To Firm 7/12; 24 Aug Brighton Flat 8f Good To Firm 1/9; 19 Oct Bath Flat 8f Good To Soft 5/14 fig 61
    DATA for: Best recent form figure 61, 4 lb above field average; Last-run finishing speed +3.2% vs that field (finished strongly); Has won at this trip or further
- Berning Hot (hrs_412693148) | 4yo F | 130lb | OR 55 | draw 7 | jockey William Carson | trainer Michael Attwater (14d 0/8) | headgear - | last run 25 days | form 512505 | MARKET 4.0% | 09:00 median 21.00 | Matchbook 24.00
    comment: Berning Hot was fifth last time out and unplaced two starts back, though she won five starts back and was second four starts back, and has run over today's trip and going.
    DATA: model 10.2% | style Held up (led 3% of runs) | runs in data 13 | last 3: 6 Oct Brighton Flat 7f Good To Firm 5/10; 15 Oct Brighton Flat 7f Good 13/13; 19 Nov Lingfield (AW) Flat 7f Standard 5/13 fig 54
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Ernie McCrew (hrs_64073128) | 3yo G | 127lb | OR 53 | draw 11 | jockey Seamus Cronin(3) | trainer J. S. Moore (14d 0/8) | headgear p | last run 66 days | form 263179 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 34.00
    comment: Ernie McCrew is hard to fancy after a ninth last time out and a seventh before that, and he returns from 66 days off.
    DATA: model 8.7% | style Prominent (led 3% of runs) | runs in data 13 | last 3: 12 Sep Lingfield Flat 8f Standard 1/9; 28 Sep Wolverhampton Flat 8.6f Standard 7/12; 9 Oct Kempton Flat 8f Standard To Slow 9/13
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -2.0% vs that field (faded)
- Tilsworth Max (hrs_40625249) | 6yo G | 123lb | OR 48 | draw 10 | jockey Clifford Lee | trainer J. R. Jenkins (14d 1/5) | headgear - | last run 20 days | form 672307 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 44.00
    comment: Tilsworth Max is hard to fancy, having finished seventh last time out and winless in his last six, though a third three starts back and a second four starts back show he can get involved.
    DATA: model 4.0% | style Prominent (led 23% of runs) | runs in data 12 | last 3: 28 Sep Wolverhampton Flat 7.2f Standard 3/11; 29 Oct Southwell (AW) Flat 7f Standard 12/13 fig 28; 24 Nov Lingfield (AW) Flat 7f Standard 7/13 fig 44
    DATA for: Trainer 20% wins (1/5), last 14 days; Carries 7 lb less than average
    DATA against: Best recent form figure 44, 13 lb below field average; Official rating 48, 6 lb below field average
- Rokuni (hrs_40918997) | 4yo G | 121lb | OR 40 | draw 3 | jockey Jack Dace(5) | trainer Charlie Wallis (14d 0/1) | headgear p | last run 106 days | form 096300 | MARKET 0.7% | 09:00 median 81.00 | Matchbook 240.00
    comment: Rokuni is winless in his last six and unplaced in his last two, with a third three starts back his only top-three finish; a 106-day layoff adds to the doubt.
    DATA: model 1.7% | style Leader (led 54% of runs) | runs in data 6 | last 3: 8 Jul Yarmouth Flat 8f Good To Firm 3/6; 26 Aug Wolverhampton Flat 8.6f Standard 10/12; 30 Aug Yarmouth Flat 7f Good To Soft 10/11
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 40, 14 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Returns from a 106-day break
