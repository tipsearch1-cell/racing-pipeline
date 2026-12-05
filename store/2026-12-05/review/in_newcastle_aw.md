# Card review packet: Newcastle (AW), 2026-12-05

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
{"meeting": "newcastle_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 3:20 Newcastle (AW) | race_id rac_32306643265 | Midnite Ain't Your Grandad's Bookie Handicap Stakes (GBBPlus Race)
Flat | Class 3 | 1m2f42y | going Standard | AW | 11 runners | rating band 0-90 | age 3yo+
DATA pace: Lone leader - Canvas is the only habitual front-runner and may be allowed an easy lead.
- Bragbor (hrs_48789097) | 5yo G | 139lb | OR 89 | draw 5 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 0/14) | headgear - | last run 29 days | form -77071 | MARKET 30.8% | 09:00 median 2.75 | Matchbook 2.98
    comment: The main risk is a patchy record before that win, with a seventh, an unplaced run and two more sevenths earlier.
    DATA: model 9.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 5 Jun Epsom Downs Flat 8.5f Good To Soft 18/18; 11 Jul York Flat 7.9f Good To Firm 7/13; 6 Nov Newcastle (AW) Flat 10f Standard 1/14 fig 85
    DATA for: Best recent form figure 85, 6 lb above field average; Official rating 89, 6 lb above field average; Last-run finishing speed +3.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Carries 7 lb more than average
- Roi de Coeur (hrs_64102276) | 3yo G | 134lb | OR 86 | draw 6 | jockey Marco Ghiani | trainer Marco Botti (14d 3/15) | headgear - | last run 39 days | form 125211 | MARKET 17.9% | 09:00 median 4.50 | Matchbook 5.30
    comment: Roi de Coeur arrives in cracking form, a winner last time out and two starts back, with three wins in his last six starts, and he has run over today's trip and going.
    DATA: model 19.6% | style Midfield (led 29% of runs) | runs in data 9 | last 3: 31 Aug Southwell Flat 8.1f Standard 2/9; 17 Sep Southwell Flat 8.1f Standard 1/5; 27 Oct Wolverhampton (AW) Flat 9.5f Standard 1/8 fig 83
    DATA for: Best recent form figure 83, 4 lb above field average; Trainer 20% wins (3/15), last 14 days; Has won at this trip or further; Good recent finishing positions
- Canvas (hrs_42005474) | 4yo G | 138lb | OR 88 | draw 8 | jockey Kieran O'Neill | trainer Scott Dixon (14d 3/30) | headgear p | last run 10 days | form 221612 | MARKET 13.0% | 09:00 median 6.50 | Matchbook 7.20
    comment: Canvas arrives in cracking recent form, a second last time out and a winner two starts back, with two wins in his last six, and he's fresh from a run just 10 days ago.
    DATA: model 22.4% | style Leader (led 29% of runs) | runs in data 10 | last 3: 10 Oct York Flat 7.9f Soft 6/20; 23 Oct Wolverhampton (AW) Flat 9.5f Standard 1/12 fig 84; 25 Nov Newcastle (AW) Flat 8f Standard 2/12 fig 90
    DATA for: Best recent form figure 90, 11 lb above field average; Official rating 88, 5 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Carries 6 lb more than average
- Stoneacre Donny (hrs_54965456) | 3yo G | 138lb | OR 90 | draw 10 | jockey Duran Fentiman | trainer Tim Easterby (14d 2/13) | headgear - | last run 16 days | form 291527 | MARKET 12.5% | 09:00 median 6.50 | Matchbook 7.80
    comment: Stoneacre Donny has a winner four starts back and a second two starts back, and he's fit after 16 days off, having run over today's trip and going before.
    DATA: model 12.9% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 10 Sep Doncaster Flat 10.2f Good To Soft 5/11; 6 Nov Newcastle (AW) Flat 10f Standard 2/14 fig 90; 19 Nov Newcastle (AW) Flat 10f Standard 7/8 fig 78
    DATA for: Best recent form figure 90, 11 lb above field average; Official rating 90, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Humble Spark (hrs_28532693) | 6yo G | 124lb | OR 74 | draw 11 | jockey Joanna Mason | trainer Jim Goldie (14d 0/20) | headgear p | last run 14 days | form 659471 | MARKET 8.5% | 09:00 median 9.00 | Matchbook 12.00
    comment: Humble Spark won last time out, but that sits among a patchy run of a seventh, a fourth, a ninth, a fifth and a sixth before it, and his yard is 0/20 in the last 14 days.
    DATA: model 3.2% | style Held up (led 5% of runs) | runs in data 17 | last 3: 30 Sep Musselburgh Flat 8.9f Good To Soft 4/6; 6 Nov Newcastle (AW) Flat 10f Standard 7/14 fig 68; 21 Nov Newcastle (AW) Flat 12.5f Standard 1/9 fig 69
    DATA for: Has won at this trip or further; Carries 8 lb less than average
    DATA against: Best recent form figure 69, 10 lb below field average; Official rating 74, 9 lb below field average; Trainer 0 wins from 20 runs, last 14 days
- Kilcrea Rock (hrs_44721943) | 4yo G | 139lb | OR 89 | draw 3 | jockey Jason Hart | trainer Jennie Candlish (14d 8/24) | headgear - | last run 71 days | form 251616 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 19.00
    comment: Kilcrea Rock won two starts back and four starts back, and he has run over today's trip and going before, while the yard is in cracking form at 8/24 over the last 14 days.
    DATA: model 7.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 23 Jul Leopardstown Flat 9f Good 6/8; 18 Sep Dundalk Flat 12f Standard 1/10; 25 Sep Dundalk Flat 10.7f Standard 6/7
    DATA for: Official rating 89, 6 lb above field average; Trainer 33% wins (8/24), last 14 days; Has won at this trip or further
    DATA against: Carries 7 lb more than average
- Rajapour (hrs_31518613) | 6yo G | 135lb | OR 85 | draw 9 | jockey Mark Winn | trainer David O'Meara (14d 3/15) | headgear tp | last run 29 days | form 720925 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 26.00
    comment: Rajapour is yet to win in his last six, though a fifth last time out and a second two starts back show he is competitive, and he has run over today's trip and going.
    DATA: model 5.5% | style Held up (led 3% of runs) | runs in data 22 | last 3: 16 Oct Haydock Flat 8f Heavy 9/10; 26 Oct Redcar Flat 8f Heavy 2/10 fig 89; 6 Nov Newcastle (AW) Flat 10f Standard 5/14 fig 81
    DATA for: Best recent form figure 89, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 20% wins (3/15), last 14 days; Last-run finishing speed +3.0% vs that field (finished strongly)
- Rochfortbridge (hrs_53743452) | 3yo G | 138lb | OR 90 | draw 7 | jockey M. P. Sheehy | trainer Adrian Keatley (14d 2/8) | headgear - | last run 158 days | form 524-99 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 46.00
    DATA: model 2.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 28 Mar Kempton Flat 8f Standard To Slow 9/9; 30 Jun Musselburgh Flat 8.9f Good 9/9
    DATA for: Official rating 90, 7 lb above field average; Trainer 25% wins (2/8), last 14 days
    DATA against: Last-run finishing speed -6.2% vs that field (faded); Carries 6 lb more than average; Returns from a 158-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Eddaari (hrs_56778358) | 3yo G | 129lb | OR 81 | draw 4 | jockey Rhys Elliott(5) | trainer Gary Hanmer (14d 0/8) | headgear - | last run 16 days | form 32-186 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 55.00
    comment: Eddaari arrives fit after 16 days, has run over today's trip and going, and won three starts back, but he's been beaten in his last two, a sixth last time out and an eighth before that.
    DATA: model 8.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 13 Apr Newcastle Flat 8f Standard 1/8; 16 May Newmarket Flat 10f Good 8/8; 19 Nov Newcastle (AW) Flat 10f Standard 6/8 fig 70
    DATA against: Best recent form figure 70, 9 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days
- Jujubella (hrs_37701216) | 5yo M | 121lb | OR 69 | draw 2 | jockey Lexie Clarkson(7) | trainer Lucinda Russell & Michael Scudamore (14d 2/22) | headgear p | last run 50 days | form 230215 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 65.00
    comment: Jujubella was beaten into fifth last time out and has been off for 50 days, though she won two starts back and has run over today's trip and going.
    DATA: model 6.4% | style Held up (led 4% of runs) | runs in data 10 | last 3: 5 Sep Newcastle Flat 12.4f Standard 2/6; 1 Oct Newcastle Flat 12.4f Standard 1/11; 16 Oct Newcastle (AW) Flat 12.5f Standard 5/12 fig 66
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 11 lb less than average
    DATA against: Best recent form figure 66, 13 lb below field average; Official rating 69, 14 lb below field average
- Izzari (hrs_42520926) | 5yo G | 122lb | OR 72 | draw 1 | jockey Andrew Mullen | trainer Iain Jardine (14d 0/11) | headgear - | last run 10 days | form 141870 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 160.00
    comment: Beaten in his last three, finishing unplaced last time out, a seventh two starts back and an eighth three starts back, Izzari is hard to fancy, though he did win four starts back and six starts back.
    DATA: model 2.2% | style Held up (led 4% of runs) | runs in data 14 | last 3: 22 Oct Southwell (AW) Flat 8f Standard 8/11 fig 66; 4 Nov Musselburgh Flat 8f Soft 7/10 fig 65; 25 Nov Newcastle (AW) Flat 10f Standard 12/12 fig 62
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 66, 13 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 72, 11 lb below field average; Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions

## 3:50 Newcastle (AW) | race_id rac_32306651013 | AWC Season 14 Has Begun Novice Stakes (GBB Race)
Flat | Class 3 | 1m5y | going Standard | AW | 5 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- El Ra'ady (hrs_17395634515) | 3yo G | 130lb | OR - | draw 5 | jockey Cieren Fallon | trainer William Haggas (14d 4/26) | headgear - | last run 16 days | form 6 | MARKET 39.5% | 09:00 median 2.25 | Matchbook 2.40
    DATA: model 23.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 19 Nov Newcastle (AW) Flat 7f Standard 6/11 fig 58
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Ezenli (hrs_17394289045) | 4yo G | 138lb | OR - | draw 1 | jockey Luke Morris | trainer Archie Watson (14d 0/5) | headgear - | last run 16 days | form 1 | MARKET 28.9% | 09:00 median 2.88 | Matchbook 3.50
    DATA: model 20.8% | style Held up (led 5% of runs) | runs in data 3 | last 3: 25 Oct Market Rasen NH Flat 16.5f Good To Soft 4/4; 10 Nov Lingfield (AW) NH Flat 16f Standard / Slow 3/4 fig 92; 19 Nov Newcastle (AW) Flat 7f Standard 1/11 fig 64
    DATA for: Best recent form figure 64, 4 lb above field average; Last-run finishing speed +5.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Zeriya (hrs_63203476) | 3yo F | 125lb | OR 69 | draw 4 | jockey Shane Foley | trainer Andrew Balding (14d 3/33) | headgear - | last run 16 days | form 583 | MARKET 23.7% | 09:00 median 3.75 | Matchbook 4.10
    DATA: model 23.8% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 2 Apr Southwell Flat 8.1f Standard 5/5; 18 May Windsor Flat 8.1f Good 8/10; 19 Nov Lingfield (AW) Flat 8f Standard 3/9 fig 57
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly)
- Gods Watching (hrs_17392470053) | 3yo C | 130lb | OR - | draw 3 | jockey David Egan | trainer John Butler (14d 3/16) | headgear - | last run - days | form - | MARKET 6.3% | 09:00 median 12.00 | Matchbook 18.50
    DATA: model 15.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Midyan (hrs_63237440) | 3yo G | 130lb | OR - | draw 2 | jockey Oisin Orr | trainer Simon Waugh (14d 0/1) | headgear - | last run 251 days | form 8 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 80.00
    DATA: model 15.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 251-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 4:20 Newcastle (AW) | race_id rac_32306645202 | All-Weather Championship Is Back Nursery Handicap Stakes
Flat | Class 6 | 7f14y | going Standard | AW | 14 runners | rating band 0-65 | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Eagle Storm (hrs_17389956423) | 2yo F | 135lb | OR 65 | draw 9 | jockey Jason Hart | trainer Jennie Candlish (14d 8/24) | headgear - | last run 14 days | form 83611 | MARKET 27.5% | 09:00 median 3.00 | Matchbook 3.10 | CHECK (skip line 2.85)
    comment: Eagle Storm arrives on a two-race winning streak, fresh from a win 14 days ago, and has run over today's trip and going before, with her trainer in form too.
    DATA: model 15.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 8 Oct Southwell Flat 6.1f Standard 6/11; 6 Nov Newcastle (AW) Flat 7f Standard 1/11 fig 61; 21 Nov Newcastle (AW) Flat 8f Standard 1/9 fig 67
    DATA for: Best recent form figure 67, 8 lb above field average; Official rating 65, 6 lb above field average; Trainer 33% wins (8/24), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Harry Who (hrs_66272290) | 2yo C | 128lb | OR 58 | draw 13 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 0/14) | headgear - | last run 79 days | form 444 | MARKET 14.8% | 09:00 median 5.00 | Matchbook 6.20
    comment: The risk is that he is yet to win and returns after 79 days off.
    DATA: model 11.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Jul Thirsk Flat 6f Good To Firm 4/10; 31 Aug Ripon Flat 6f Soft 4/8; 17 Sep Southwell Flat 6.1f Standard 4/12
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Orfilia (hrs_17391206980) | 2yo F | 130lb | OR 60 | draw 8 | jockey Cieren Fallon | trainer David O'Meara (14d 3/15) | headgear - | last run 15 days | form 4845 | MARKET 10.6% | 09:00 median 6.50 | Matchbook 9.40
    comment: Orfilia has finished fifth last time out, and a fourth two starts back, so she is consistent without yet winning, and a 15-day turnaround keeps her fit.
    DATA: model 10.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 9 Sep Carlisle Flat 5.8f Good 8/13; 22 Sep Southwell Flat 7.1f Standard 4/10; 20 Nov Wolverhampton (AW) Flat 7f Standard 5/11 fig 57
    DATA for: Trainer 20% wins (3/15), last 14 days
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Northern Exposure (hrs_17390640631) | 2yo C | 135lb | OR 65 | draw 5 | jockey Clifford Lee | trainer Patrick Owens (14d 0/0) | headgear - | last run 40 days | form 8832 | MARKET 9.9% | 09:00 median 8.00 | Matchbook 9.00
    comment: Northern Exposure comes into this in his best form, second last time out and third the run before, and he has experience over today's trip and going.
    DATA: model 8.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 22 Sep Southwell Flat 8.1f Standard 8/9; 17 Oct Catterick Flat 7f Good 3/7 fig 57; 26 Oct Leicester Flat 7f Soft 2/12 fig 82
    DATA for: Best recent form figure 82, 23 lb above field average; Recent figures 17 lb above its current mark (looks well handicapped); Official rating 65, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Texting (hrs_65938649) | 2yo F | 131lb | OR 61 | draw 7 | jockey Luke Morris | trainer Ivan Furtado (14d 0/13) | headgear - | last run 29 days | form 66734 | MARKET 8.1% | 09:00 median 9.00 | Matchbook 12.00
    comment: Texting arrives fairly fit after 29 days, having finished fourth last time out and a third two starts back, though she is winless in her last five and has two sixths in that run.
    DATA: model 16.4% | style Held up (led 3% of runs) | runs in data 5 | last 3: 5 Sep Thirsk Flat 6f Good To Soft 7/13; 20 Oct Newcastle (AW) Flat 8f Standard 3/9 fig 65; 6 Nov Newcastle (AW) Flat 7f Standard 4/11 fig 61
    DATA for: Best recent form figure 65, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Dodgem (hrs_17389386945) | 2yo C | 131lb | OR 61 | draw 14 | jockey Ryan Sexton | trainer Julie Camacho (14d 2/19) | headgear p (1st time) | last run 54 days | form 543 | MARKET 5.6% | 09:00 median 13.00 | Matchbook 17.50
    comment: Dodgem has been creeping forward with a third last time, a fourth two starts back and a fifth three starts back, yet he is still winless in his last three and returns after 54 days off.
    DATA: model 4.5% | style Unknown | runs in data 3 | last 3: 24 Jul Thirsk Flat 6f Good To Firm 5/7; 5 Sep Newcastle Flat 7.1f Standard 4/7; 12 Oct Musselburgh Flat 7.1f Good To Soft 3/4
    DATA for: First-time headgear
- Rum Point (hrs_17391811920) | 2yo G | 122lb | OR 52 | draw 4 | jockey Zak Wheatley | trainer Declan Carroll (14d 1/6) | headgear - | last run 30 days | form 0796 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 19.00
    comment: He has run over today's trip and going, and the 30-day break is no concern.
    DATA: model 3.0% | style Held up (led 4% of runs) | runs in data 4 | last 3: 15 Sep Redcar Flat 5f Good 7/8; 22 Sep Beverley Flat 5f Good 9/13; 5 Nov Southwell (AW) Flat 6f Standard 6/13 fig 51
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 51, 8 lb below field average; Official rating 52, 7 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Espresso Breeze (hrs_17392238507) | 2yo C | 133lb | OR 63 | draw 3 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/12) | headgear - | last run 16 days | form 7959 | MARKET 3.7% | 09:00 median 21.00 | Matchbook 27.00
    comment: Espresso Breeze is winless in his last four, with a ninth last time out and a fifth two starts back, though he's fresh enough after 16 days and has run over today's trip and going before.
    DATA: model 3.4% | style Held up (led 4% of runs) | runs in data 4 | last 3: 2 Oct Newcastle Flat 6f Standard 9/12; 17 Oct Southwell (AW) Flat 6f Standard 5/11 fig 58; 19 Nov Newcastle (AW) Flat 6f Standard 9/12 fig 59
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Hello You Ten (hrs_66655519) | 2yo G | 130lb | OR 60 | draw 10 | jockey Kieran O'Neill | trainer Scott Dixon (14d 3/30) | headgear t | last run 12 days | form 038274 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 27.00
    comment: Fourth last time out just 12 days ago keeps him fresh, and he has run over today's trip and going before, but he is winless in his last six and was seventh two starts back.
    DATA: model 8.1% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 8 Oct Southwell Flat 8.1f Standard 2/11; 19 Oct Wolverhampton (AW) Flat 7f Standard 7/12 fig 61; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 4/5 fig 52
- Mollisha (hrs_17389051099) | 2yo F | 130lb | OR 60 | draw 12 | jockey Alistair Rawlinson | trainer Brian Ellison (14d 0/12) | headgear p | last run 16 days | form 347704 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 42.00
    comment: The risk is she's yet to win in her last six starts, with a seventh and a seventh before that.
    DATA: model 6.3% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 22 Oct Southwell (AW) Flat 6f Standard 7/8 fig 60; 2 Nov Wolverhampton (AW) Flat 5f Standard 11/11 fig 52; 19 Nov Newcastle (AW) Flat 6f Standard 4/12 fig 65
    DATA for: Best recent form figure 65, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Shabby (hrs_17392898726) | 2yo F | 133lb | OR 63 | draw 11 | jockey Callum Shepherd | trainer Michael Bell (14d 1/2) | headgear h (1st time) | last run 14 days | form 760 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 46.00
    comment: Shabby is hard to fancy, unplaced last time out and with a sixth two starts back and a seventh three starts back, so she is winless in her last three.
    DATA: model 3.2% | style Held up (led 8% of runs) | runs in data 3 | last 3: 26 Sep Haydock Flat 8f Heavy 7/9; 28 Oct Nottingham Flat 8.5f Soft 6/9 fig 42; 21 Nov Lingfield (AW) Flat 7f Standard 11/12 fig 22
    DATA for: First-time headgear
    DATA against: Best recent form figure 42, 17 lb below field average; Recent figures 21 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Halcon (hrs_65322390) | 2yo F | 125lb | OR 55 | draw 1 | jockey Sean Kirrane | trainer Tim Easterby (14d 2/13) | headgear b | last run 16 days | form 368085 | MARKET 2.8% | 09:00 median 19.00 | Matchbook 65.00
    comment: The main risk is that she's yet to win in her last six starts, with a third six starts back her best finish.
    DATA: model 3.6% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 9 Sep Carlisle Flat 5.8f Good 10/13; 6 Nov Newcastle (AW) Flat 7f Standard 8/11 fig 53; 19 Nov Newcastle (AW) Flat 6f Standard 5/12 fig 59
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
- Aurora Valkyrie (hrs_64779722) | 2yo F | 122lb | OR 52 | draw 6 | jockey Rhys Elliott(5) | trainer Phillip Makin (14d 1/4) | headgear - | last run 14 days | form 537406 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 90.00
    comment: Winless in her last six, Aurora Valkyrie was sixth last time out and has finished no better than a third five starts back, so she is hard to fancy.
    DATA: model 3.0% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 27 Aug Carlisle Flat 7.8f Good 4/5; 2 Oct Newcastle Flat 7.1f Standard 10/10; 21 Nov Newcastle (AW) Flat 8f Standard 6/9 fig 44
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 44, 15 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 52, 7 lb below field average
- Kaiulani Spirit (hrs_65484762) | 2yo G | 120lb | OR 50 | draw 2 | jockey Duran Fentiman | trainer Tim Easterby (14d 2/13) | headgear p | last run 64 days | form 675997 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 130.00
    comment: Kaiulani Spirit has been beaten in each of his last six starts, finishing seventh last time out and no better than a fifth four starts back, though he has run over today's trip and going before.
    DATA: model 2.4% | style Held up (led 3% of runs) | runs in data 6 | last 3: 13 Aug Beverley Flat 5f Good To Firm 9/10; 2 Sep Newcastle Flat 6f Standard 9/11; 2 Oct Newcastle Flat 7.1f Standard 7/10
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 50, 9 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 4:50 Newcastle (AW) | race_id rac_32306647139 | AWC Finals Day At Newcastle 26th March EBF Maiden Stakes (GBB Race)
Flat | Class 3 | 7f14y | going Standard | AW | 6 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Anzanda (hrs_17392899769) | 2yo C | 133lb | OR - | draw 5 | jockey Clifford Lee | trainer K. R. Burke (14d 2/10) | headgear - | last run - days | form - | MARKET 30.5% | 09:00 median 3.00 | Matchbook 3.00 | CHECK (skip line 2.85)
    DATA: model 14.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- On A Boat That Day (hrs_17389295161) | 2yo C | 133lb | OR - | draw 1 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/8) | headgear - | last run 16 days | form 3 | MARKET 24.5% | 09:00 median 3.50 | Matchbook 3.90
    DATA: model 26.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 19 Nov Newcastle (AW) Flat 7f Standard 3/7 fig 50
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Zollmans (hrs_17396522108) | 2yo C | 133lb | OR - | draw 4 | jockey Ashley Lewis(3) | trainer Ed Walker (14d 3/22) | headgear - | last run - days | form - | MARKET 20.5% | 09:00 median 4.33 | Matchbook 5.00
    DATA: model 14.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Quite Simple (hrs_17394308862) | 2yo C | 133lb | OR - | draw 6 | jockey Sean Kirrane | trainer Michael Dods (14d 2/11) | headgear - | last run 28 days | form 55 | MARKET 16.1% | 09:00 median 5.50 | Matchbook 5.80
    DATA: model 21.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 5/10 fig 67; 7 Nov Southwell (AW) Flat 8f Standard 5/14 fig 62
    DATA for: Best recent form figure 67, 13 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Seethingsastheyare (hrs_17396521065) | 2yo C | 133lb | OR - | draw 3 | jockey Kaiya Fraser | trainer Rebecca Menzies (14d 2/20) | headgear - | last run - days | form - | MARKET 6.1% | 09:00 median 15.00 | Matchbook 16.00
    DATA: model 14.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Wadacre Gabriel (hrs_17391446870) | 2yo C | 133lb | OR - | draw 2 | jockey Jason Hart | trainer Charlie Johnston (14d 0/14) | headgear - | last run 16 days | form 76 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 8.6% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 5 Sep Newcastle Flat 7.1f Standard 7/7; 19 Nov Newcastle (AW) Flat 7f Standard 6/7 fig 44
    DATA against: Best recent form figure 44, 10 lb below field average; Trainer 0 wins from 14 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on

## 5:20 Newcastle (AW) | race_id rac_32306649076 | Make The Move To Midnite Handicap Stakes
Flat | Class 3 | 5f | going Standard | AW | 9 runners | rating band 0-95 | age 3yo+
DATA pace: Even - Two likely leaders (Marching Mac, Ancient State). A fair, even gallop is most likely.
- Starmade (hrs_56494697) | 3yo G | 129lb | OR 86 | draw 3 | jockey David Egan | trainer Ed Dunlop (14d 2/8) | headgear p (1st time) | last run 16 days | form 150832 | MARKET 24.1% | 09:00 median 3.50 | Matchbook 3.85 | CHECK (skip line 3.32)
    DATA: model 18.5% | style Held up (led 3% of runs) | runs in data 7 | last 3: 28 Aug Thirsk Flat 6f Good 8/18; 3 Nov Wolverhampton (AW) Flat 6f Standard 3/12 fig 87; 19 Nov Newcastle (AW) Flat 6f Standard 2/14 fig 90
    DATA for: Best recent form figure 90, 11 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 25% wins (2/8), last 14 days; Has won at this trip or further; Good recent finishing positions; First-time headgear
- Ancient State (hrs_48414100) | 4yo G | 129lb | OR 86 | draw 2 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 1/15) | headgear tb (1st time) | last run 7 days | form 145263 | MARKET 19.2% | 09:00 median 4.50 | Matchbook 4.70
    DATA: model 13.4% | style Leader (led 38% of runs) | runs in data 15 | last 3: 24 Oct Doncaster Flat 5f Heavy 2/10 fig 87; 7 Nov Doncaster Flat 6f Good To Soft 6/22 fig 91; 28 Nov Southwell (AW) Flat 5f Standard 3/6 fig 88
    DATA for: Best recent form figure 91, 12 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; First-time headgear
- Kinetic Force (hrs_41938694) | 4yo G | 127lb | OR 84 | draw 1 | jockey Joanna Mason | trainer Ruth Carr (14d 3/20) | headgear - | last run 16 days | form 732431 | MARKET 14.7% | 09:00 median 5.50 | Matchbook 6.80
    comment: Kinetic Force won last time out and has been in the first four in five of his last six, with a fresh 16 days since that win, and he has run over today's trip and going.
    DATA: model 11.2% | style Held up (led 3% of runs) | runs in data 11 | last 3: 20 Oct Yarmouth Flat 5f Soft 4/8 fig 72; 7 Nov Southwell (AW) Flat 5f Standard 3/14 fig 83; 19 Nov Newcastle (AW) Flat 5f Standard 1/14 fig 85
    DATA for: Best recent form figure 85, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
- Another Abbot (hrs_39961614) | 4yo G | 131lb | OR 88 | draw 7 | jockey Cieren Fallon | trainer William Haggas (14d 4/26) | headgear - | last run 11 days | form 718206 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.60
    comment: Another Abbot was sixth last time out, 11 days ago, and has a second three starts back and a win five starts back to point to, but he's been inconsistent since.
    DATA: model 8.6% | style Midfield (led 8% of runs) | runs in data 9 | last 3: 17 Sep Yarmouth Flat 6f Good 2/9; 2 Oct Ascot Flat 6f Good To Firm 16/18; 24 Nov Wolverhampton (AW) Flat 6f Standard 6/9 fig 81
    DATA for: Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- Tatterstall (hrs_29227961) | 6yo G | 135lb | OR 92 | draw 6 | jockey Jason Hart | trainer Michael Dods (14d 2/11) | headgear p | last run 36 days | form 325019 | MARKET 9.8% | 09:00 median 8.00 | Matchbook 10.50
    comment: The main risk is a ninth last time out, plus 36 days off and 135 lb to carry.
    DATA: model 10.8% | style Midfield (led 8% of runs) | runs in data 6 | last 3: 28 Jul Goodwood Flat 5f Good 18/23; 12 Sep Lingfield Flat 5f Standard 1/10; 30 Oct Newcastle (AW) Flat 5f Standard 9/12 fig 83
    DATA for: Best recent form figure 83, 4 lb above field average; Has won at this trip or further
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights)
- The Caltonian (hrs_34991005) | 7yo G | 132lb | OR 89 | draw 5 | jockey Kieran O'Neill | trainer Linda Perratt (14d 1/5) | headgear - | last run 79 days | form 505430 | MARKET 7.4% | 09:00 median 11.00 | Matchbook 14.00
    comment: The Caltonian is winless in his last six, unplaced last time out after a third two starts back, and he returns from 79 days off carrying 132 lb from stall five.
    DATA: model 11.6% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 7 Aug Newmarket Flat 6f Good To Firm 4/10; 22 Aug Redcar Flat 6f Good 3/11; 17 Sep Ayr Flat 5f Soft 16/20
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Aged 7, older than most of this field
- Marching Mac (hrs_39372361) | 5yo G | 134lb | OR 91 | draw 9 | jockey Grace McEntee | trainer Phil McEntee (14d 0/5) | headgear tp | last run 3 days | form 581146 | MARKET 6.7% | 09:00 median 13.00 | Matchbook 14.00
    comment: Two wins in his last six, including a first three starts back, but he has tailed off since with a fourth two starts back and a sixth last time out, and he's back in just three days.
    DATA: model 19.6% | style Leader (led 38% of runs) | runs in data 12 | last 3: 27 Oct Catterick Flat 6f Soft 1/8 fig 91; 30 Oct Newmarket Flat 5f Good To Soft 4/13 fig 77; 2 Dec Southwell (AW) Flat 6f Standard 6/9 fig 82
    DATA for: Best recent form figure 91, 12 lb above field average; Has won at this trip or further
- Rikki Tiki Tavi (hrs_49144130) | 3yo G | 124lb | OR 81 | draw 4 | jockey Shane Gray | trainer Kevin Ryan (14d 0/6) | headgear - | last run 43 days | form 0-0010 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 29.00
    comment: A 43-day break and 124 lb from draw 4 give him plenty to prove.
    DATA: model 3.6% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 27 Jun York Flat 6f Good 12/14; 27 Aug Carlisle Flat 5.8f Good 1/7; 23 Oct Doncaster Flat 6f Heavy 12/12 fig 31
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 31, 48 lb below field average; Recent figures 50 lb below its current mark (looks high in the weights); Official rating 81, 6 lb below field average
- Gaeli (hrs_57845151) | 5yo G | 133lb | OR 90 | draw 8 | jockey Cam Hardie | trainer Philip Kirby (14d 3/23) | headgear p | last run 68 days | form 656005 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 38.00
    comment: The concern is a winless run, with nothing better than a fifth in his last six outings and 68 days off.
    DATA: model 2.7% | style Midfield (led 8% of runs) | runs in data 7 | last 3: 26 Jun Newcastle Flat 5f Standard To Slow 14/14; 8 Aug Ascot Flat 5f Good To Firm 10/10; 28 Sep Hamilton Flat 5f Soft 5/9
    DATA for: Has won at this trip or further

## 5:50 Newcastle (AW) | race_id rac_32306652950 | Midnite It's Actually Pretty Good Handicap Stakes
Flat | Class 5 | 6f | going Standard | AW | 10 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Jimmy Knocker (hrs_39678716) | 5yo G | 133lb | OR 68 | draw 8 | jockey Luke Morris | trainer Andi Brown (14d 0/1) | headgear t | last run 14 days | form 527821 | MARKET 16.8% | 09:00 median 4.50 | Matchbook 5.90 | CHECK (skip line 4.27)
    comment: Fresh from a win last time out and a second two starts back, Jimmy Knocker is in good heart after 14 days, and he has run over today's trip and going before.
    DATA: model 12.5% | style Held up (led 3% of runs) | runs in data 8 | last 3: 7 Sep Windsor Flat 6.1f Good 8/13; 12 Oct Kempton Flat 6f Standard To Slow 2/10; 21 Nov Newcastle (AW) Flat 6f Standard 1/13 fig 68
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Go Victor (hrs_51800455) | 3yo G | 135lb | OR 70 | draw 3 | jockey Billy Garritty | trainer Tony Culhane & Stella Barclay (14d 1/5) | headgear p | last run 12 days | form 301121 | MARKET 14.1% | 09:00 median 6.00 | Matchbook 6.60
    comment: Form is hard to argue with, as Go Victor won last time out, 12 days ago, and has three wins in his last six starts, with a second in between, and he has run over today's trip and going.
    DATA: model 16.9% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 5 Oct Pontefract Flat 5f Good 1/12; 6 Nov Newcastle (AW) Flat 5f Standard 2/14 fig 70; 23 Nov Newcastle (AW) Flat 6f Standard 1/8 fig 67
    DATA for: Best recent form figure 70, 4 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Good recent finishing positions
- Woolridge (hrs_54712217) | 4yo G | 123lb | OR 58 | draw 4 | jockey Kieran O'Neill | trainer Scott Dixon (14d 3/30) | headgear p | last run 1 days | form 813041 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 6.80
    comment: Hard to fancy, though 123 lb from stall four is no obvious burden.
    DATA: model 7.7% | style Prominent (led 29% of runs) | runs in data 13 | last 3: 5 Nov Chelmsford (AW) Flat 6f Standard 10/10 fig 42; 25 Nov Newcastle (AW) Flat 5f Standard 4/14 fig 61; 4 Dec Newcastle (AW) Flat 6f Standard 1/13 fig 64
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Carries 9 lb less than average
    DATA against: Official rating 58, 9 lb below field average
- Secret Guest (hrs_30765147) | 6yo G | 133lb | OR 68 | draw 2 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/12) | headgear p | last run 29 days | form 004845 | MARKET 11.5% | 09:00 median 7.50 | Matchbook 8.00
    comment: Yet to win in his last six starts, though, so the main risk is that he still needs to prove he can finish the job from 133 lb.
    DATA: model 8.9% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 1 Sep Ripon Flat 6f Soft 8/10; 12 Oct Newcastle Flat 6f Standard 4/12; 6 Nov Newcastle (AW) Flat 5f Standard 5/14 fig 70
    DATA for: Best recent form figure 70, 4 lb above field average
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Wise Crack (hrs_54337472) | 3yo G | 132lb | OR 67 | draw 11 | jockey James Sullivan | trainer Ruth Carr (14d 3/20) | headgear v | last run 12 days | form 533316 | MARKET 11.3% | 09:00 median 7.50 | Matchbook 8.20
    comment: Wise Crack was a sixth last time out, 12 days ago, but he won two starts back and was third in each of the three runs before that, and he has run over today's trip and going.
    DATA: model 11.8% | style Held up (led 3% of runs) | runs in data 13 | last 3: 26 Oct Redcar Flat 6f Heavy 3/14 fig 75; 6 Nov Newcastle (AW) Flat 6f Standard 1/14 fig 69; 23 Nov Newcastle (AW) Flat 6f Standard 6/10 fig 67
    DATA for: Best recent form figure 75, 9 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Mythical Phoenix (hrs_35446243) | 6yo G | 135lb | OR 70 | draw 5 | jockey Tom Kiely-Marshall(3) | trainer Julie Camacho (14d 2/19) | headgear h | last run 12 days | form 065862 | MARKET 9.6% | 09:00 median 8.50 | Matchbook 9.80
    comment: Mythical Phoenix bounces in off a second last time out, just 12 days ago, and has run over today's trip and going, but he is winless in his last six and was well beaten in the three runs before that.
    DATA: model 9.0% | style Held up (led 5% of runs) | runs in data 6 | last 3: 22 Sep Beverley Flat 7.3f Good 8/10; 23 Oct Doncaster Flat 6f Heavy 6/11 fig 65; 23 Nov Newcastle (AW) Flat 6f Standard 2/10 fig 71
    DATA for: Best recent form figure 71, 5 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Storm Esme (hrs_52054758) | 3yo F | 135lb | OR 70 | draw 6 | jockey Sean Kirrane | trainer Tim Easterby (14d 2/13) | headgear p | last run 12 days | form 841821 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 12.00
    comment: Storm Esme arrives in cracking nick, a winner last time out, a second two starts back, and a winner four starts back, and she has run over today's trip and going.
    DATA: model 14.3% | style Held up (led 3% of runs) | runs in data 10 | last 3: 6 Oct Southwell Flat 6.1f Standard 8/10; 30 Oct Newcastle (AW) Flat 6f Standard 2/9 fig 65; 23 Nov Newcastle (AW) Flat 6f Standard 1/10 fig 70
    DATA for: Best recent form figure 70, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Prince of Pillo (hrs_30765133) | 6yo G | 133lb | OR 68 | draw 1 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 0/14) | headgear - | last run 30 days | form 800924 | MARKET 8.0% | 09:00 median 10.00 | Matchbook 12.00
    DATA: model 10.7% | style Held up (led 5% of runs) | runs in data 8 | last 3: 8 Oct Southwell Flat 7.1f Standard 9/12; 19 Oct Southwell (AW) Flat 6f Standard 2/10 fig 71; 5 Nov Southwell (AW) Flat 6f Standard 4/9 fig 69
    DATA for: Best recent form figure 71, 5 lb above field average
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Raatea (hrs_19681459) | 9yo G | 132lb | OR 67 | draw 10 | jockey Cam Hardie | trainer Julie Camacho (14d 2/19) | headgear hp | last run 12 days | form 504007 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 19.50
    comment: The risk is a 7th last time out and a 132 lb burden from stall 10.
    DATA: model 2.3% | style Prominent (led 8% of runs) | runs in data 8 | last 3: 13 Sep Doncaster Flat 6f Good 11/16; 7 Nov Doncaster Flat 7f Good To Soft 12/12 fig 34; 23 Nov Newcastle (AW) Flat 6f Standard 7/8 fig 57
    DATA against: Best recent form figure 57, 9 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Poor recent finishing positions; Aged 9, older than most of this field
- Come On Eibhlin (hrs_53841102) | 3yo F | 130lb | OR 65 | draw 9 | jockey Andrew Mullen | trainer Ben Haslam (14d 0/10) | headgear - | last run 12 days | form 459308 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 95.00
    comment: Come On Eibhlin is winless in her last six, with an eighth last time out and a third three starts back, but she is quick back after 12 days and has run over today's trip and going.
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 11 Aug Nottingham Flat 6.1f Good To Firm 3/6; 7 Sep Windsor Flat 6.1f Good 11/13; 23 Nov Newcastle (AW) Flat 6f Standard 8/8 fig 44
    DATA against: Best recent form figure 44, 22 lb below field average; Recent figures 21 lb below its current mark (looks high in the weights); Trainer 0 wins from 10 runs, last 14 days

## 6:20 Newcastle (AW) | race_id rac_32306654887 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 6 | 5f | going Standard | AW | 10 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Lion's House (hrs_36207598) | 5yo G | 135lb | OR 65 | draw 10 | jockey Kaiya Fraser | trainer Linda Perratt (14d 1/5) | headgear - | last run 18 days | form 426045 | MARKET 23.6% | 09:00 median 3.50 | Matchbook 4.00 | CHECK (skip line 3.32)
    comment: Lion's House is yet to win in his last six, but a fifth last time out and a second five starts back show he keeps running respectably, and he has run over today's trip and going.
    DATA: model 19.3% | style Held up (led 4% of runs) | runs in data 17 | last 3: 17 Sep Ayr Flat 5f Soft 15/20; 6 Nov Newcastle (AW) Flat 5f Standard 4/14 fig 69; 17 Nov Southwell (AW) Flat 5f Standard 5/13 fig 64
    DATA for: Best recent form figure 69, 12 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 65, 8 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Justmyluck (hrs_55634124) | 3yo G | 132lb | OR 62 | draw 4 | jockey William Pyle | trainer Linda Perratt (14d 1/5) | headgear h | last run 12 days | form 997041 | MARKET 16.7% | 09:00 median 5.00 | Matchbook 5.50
    comment: Justmyluck won last time out just 12 days ago, which is a fitness plus, and he has run over today's trip and going before.
    DATA: model 12.2% | style Midfield (led 5% of runs) | runs in data 11 | last 3: 20 Oct Newcastle (AW) Flat 5f Standard 12/13 fig 50; 4 Nov Musselburgh Flat 5f Soft 4/11 fig 61; 23 Nov Newcastle (AW) Flat 5f Standard 1/13 fig 60
    DATA for: Official rating 62, 5 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Carries 5 lb more than average
- Frantic (hrs_58133544) | 3yo F | 135lb | OR 65 | draw 9 | jockey Ashley Lewis(3) | trainer Ed Walker (14d 3/22) | headgear b | last run 15 days | form 753062 | MARKET 15.5% | 09:00 median 5.50 | Matchbook 6.00
    comment: The main risk is that she is yet to win in her last six starts, with a sixth and a seventh also in that spell.
    DATA: model 16.4% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 12 Oct Yarmouth Flat 6f Good To Soft 10/13; 6 Nov Newcastle (AW) Flat 5f Standard 6/14 fig 66; 20 Nov Wolverhampton (AW) Flat 5f Standard 2/5 fig 57
    DATA for: Best recent form figure 66, 8 lb above field average; Official rating 65, 8 lb above field average
    DATA against: Carries 8 lb more than average
- King's Crown (hrs_29691396) | 6yo G | 133lb | OR 63 | draw 1 | jockey Rhys Elliott(5) | trainer Michael Dods (14d 2/11) | headgear tp | last run 10 days | form 050001 | MARKET 13.5% | 09:00 median 6.00 | Matchbook 7.20
    comment: The risk is that he was unplaced in his three runs before that success, so consistency is the question.
    DATA: model 15.8% | style Prominent (led 29% of runs) | runs in data 14 | last 3: 5 Oct Pontefract Flat 6f Good 11/12; 6 Nov Newcastle (AW) Flat 5f Standard 11/14 fig 50; 25 Nov Newcastle (AW) Flat 5f Standard 1/14 fig 68
    DATA for: Best recent form figure 68, 10 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 63, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Tommy McJohn (hrs_412692770) | 4yo G | 122lb | OR 52 | draw 8 | jockey M. P. Sheehy | trainer Adrian Keatley (14d 2/8) | headgear - | last run 162 days | form 8-3578 | MARKET 12.3% | 09:00 median 7.00 | Matchbook 7.60
    comment: Tommy McJohn returns after 162 days off, having finished eighth last time out and seventh two starts back, though a third four starts back shows some ability.
    DATA: model 6.7% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 5 May Ayr Flat 5f Good To Firm 5/9; 21 May Southwell Flat 6.1f Standard 7/11; 26 Jun Newcastle Flat 6f Standard To Slow 8/13
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Returns from a 162-day break
- Koffee And Kale (hrs_52615220) | 3yo G | 132lb | OR 62 | draw 7 | jockey Callum Shepherd | trainer Michael Bell (14d 1/2) | headgear v | last run 30 days | form 272238 | MARKET 8.2% | 09:00 median 9.00 | Matchbook 13.00
    comment: Koffee And Kale has been in the frame often, finishing second three starts back and third two runs ago, and he has run over today's trip and going before.
    DATA: model 16.4% | style Held up (led 4% of runs) | runs in data 14 | last 3: 12 Oct Yarmouth Flat 5.2f Good To Soft 2/7; 20 Oct Yarmouth Flat 6f Soft 3/8 fig 63; 5 Nov Chelmsford (AW) Flat 6f Standard 8/10 fig 52
    DATA for: Best recent form figure 63, 6 lb above field average; Official rating 62, 5 lb above field average; Good recent finishing positions
    DATA against: Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- The Tunguska Event (hrs_55665981) | 3yo G | 127lb | OR 57 | draw 5 | jockey Jason Hart | trainer John & Sean Quinn (14d 0/11) | headgear - | last run 12 days | form 364700 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 30.00
    comment: The Tunguska Event is winless in his last six, with two unplaced efforts most recently, though he's back quickly after 12 days and has run over today's trip and going before.
    DATA: model 5.0% | style Unknown | runs in data 11 | last 3: 5 Aug Pontefract Flat 5f Good To Firm 7/9; 6 Nov Newcastle (AW) Flat 6f Standard 13/14 fig 25; 23 Nov Newcastle (AW) Flat 5f Standard 11/13 fig 49
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 49, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions
- Bonito Cavalo (hrs_30850484) | 7yo G | 117lb | OR 47 | draw 3 | jockey Joanna Mason | trainer Jim Goldie (14d 0/20) | headgear - | last run 153 days | form 087908 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 29.00
    comment: Bonito Cavalo is hard to fancy: eighth last time out, with nothing better than a seventh four starts back, he is winless in his last six and returns after 153 days off. He has run over today's trip and going, but his trainer is 0/20 lately.
    DATA: model 1.5% | style Midfield (led 8% of runs) | runs in data 6 | last 3: 13 Apr Newcastle Flat 5f Standard 9/9; 30 Jun Musselburgh Flat 5f Good 10/10; 5 Jul Ayr Flat 7.2f Good 8/11
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 47, 10 lb below field average; Trainer 0 wins from 20 runs, last 14 days; Poor recent finishing positions; Returns from a 153-day break; Aged 7, older than most of this field
- Powernap (hrs_53960263) | 3yo F | 120lb | OR 50 | draw 6 | jockey Kieran O'Neill | trainer Jessica Bedi (14d 0/10) | headgear t | last run 5 days | form 854980 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 75.00
    comment: Powernap is winless in her last six, finishing unplaced last time and eighth and ninth in the two runs before, so she is hard to fancy.
    DATA: model 5.5% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 16 Oct Newcastle (AW) Flat 5f Standard 9/10 fig 39; 25 Nov Newcastle (AW) Flat 5f Standard 8/14 fig 48; 30 Nov Wolverhampton (AW) Flat 5f Standard 10/10 fig 36
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 48, 10 lb below field average; Official rating 50, 7 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions
- Dinamo (hrs_52862642) | 3yo F | 116lb | OR 45 | draw 2 | jockey Tom Kiely-Marshall(3) | trainer Tina Jackson (14d 0/0) | headgear - | last run 40 days | form 47-680 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 240.00
    comment: Winless in her last five, Dinamo was unplaced last time after a run of eighth, sixth and seventh finishes, and she returns from 40 days off.
    DATA: model 1.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Sep Beverley Flat 5f Good 6/6; 20 Oct Newcastle (AW) Flat 5f Standard 8/10 fig 36; 26 Oct Redcar Flat 6f Heavy 14/14 fig 1
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 36, 22 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 45, 12 lb below field average; Poor recent finishing positions

## 6:50 Newcastle (AW) | race_id rac_32306656824 | AW Trials Day - Lingfield 2nd Jan 2027 Amateur Jockeys' Handicap Stakes (Div I)
Flat | Class 6 | 7f14y | going Standard | AW | 8 runners | rating band 0-65 | age 4yo+
DATA pace: Lone leader - Tomorrow Day is the only habitual front-runner and may be allowed an easy lead.
- Tomorrow Day (hrs_36137451) | 5yo G | 149lb | OR 58 | draw 6 | jockey Mr Fletcher Yarham | trainer Mark Usher (14d 2/12) | headgear tv | last run 3 days | form 213415 | MARKET 25.1% | 09:00 median 3.50 | Matchbook 3.70 | CHECK (skip line 3.32)
    comment: Tomorrow Day has won twice in his last six, including two starts back, and has run over today's trip and going, but he was only fifth last time out and is back just three days later under 149 lb from draw 6.
    DATA: model 21.3% | style Leader (led 43% of runs) | runs in data 7 | last 3: 23 Nov Newcastle (AW) Flat 6f Standard 4/13 fig 53; 25 Nov Newcastle (AW) Flat 7f Standard 1/10 fig 62; 2 Dec Southwell (AW) Flat 7f Standard 5/11 fig 49
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Pace: may get an uncontested lead
- Starliner (hrs_35729652) | 5yo G | 156lb | OR 65 | draw 5 | jockey Miss Amy Collier | trainer Linda Perratt (14d 1/5) | headgear p | last run 14 days | form 218852 | MARKET 21.9% | 09:00 median 4.00 | Matchbook 4.20
    comment: Starliner steps out just 14 days after a second last time out, and he has run over today's trip and on this going before, while a win five starts back shows he can get his head in front.
    DATA: model 17.0% | style Held up (led 3% of runs) | runs in data 22 | last 3: 20 Oct Newcastle (AW) Flat 8f Standard 8/12 fig 62; 30 Oct Newcastle (AW) Flat 7f Standard 5/10 fig 68; 21 Nov Newcastle (AW) Flat 8f Standard 2/13 fig 63
    DATA for: Best recent form figure 68, 8 lb above field average; Official rating 65, 7 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Carries 7 lb more than average
- Lessay (hrs_36062047) | 5yo G | 151lb | OR 60 | draw 3 | jockey Mr Jack Loughnane(7) | trainer Patrick Morris (14d 2/18) | headgear p | last run 4 days | form 485632 | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.60
    comment: Lessay arrives in cracking nick, second last time out and back just four days later, with a third two starts back to back it up, and he has run over today's trip and going before.
    DATA: model 18.8% | style Held up (led 4% of runs) | runs in data 18 | last 3: 23 Nov Wolverhampton (AW) Flat 7f Standard 6/11 fig 56; 24 Nov Lingfield (AW) Flat 7f Standard 3/11 fig 58; 1 Dec Wolverhampton (AW) Flat 7f Standard 2/9 fig 60
    DATA for: Has won at this trip or further; Good recent finishing positions
- Pit Boss (hrs_40725888) | 4yo G | 148lb | OR 57 | draw 1 | jockey Miss Pippa Brown(3) | trainer Liam Bailey (14d 0/10) | headgear tp | last run 3 days | form 083649 | MARKET 11.5% | 09:00 median 7.50 | Matchbook 8.20
    comment: Pit Boss is winless in his last six and was ninth last time out just three days ago, though he has a third four starts back and has run over today's trip and going.
    DATA: model 14.2% | style Held up (led 3% of runs) | runs in data 17 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 6/10 fig 59; 6 Nov Newcastle (AW) Flat 6f Standard 4/14 fig 60; 2 Dec Newcastle (AW) Flat 6f Standard 9/11 fig 48
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Ana Emaraaty (hrs_31725148) | 6yo G | 144lb | OR 53 | draw 7 | jockey Miss Kayleigh Williams(5) | trainer Jim Goldie (14d 0/20) | headgear b | last run 12 days | form 845904 | MARKET 8.4% | 09:00 median 10.00 | Matchbook 12.00
    comment: Hard to fancy, as Ana Emaraaty is yet to win in his last six, with a fourth last time out the best of a modest bunch and the yard 0/20 in the past fortnight.
    DATA: model 3.9% | style Held up (led 4% of runs) | runs in data 8 | last 3: 5 Mar Newcastle Flat 10.2f Standard 9/10; 6 Nov Newcastle (AW) Flat 8f Standard 10/14 fig 47; 23 Nov Newcastle (AW) Flat 8f Standard 4/14 fig 61
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Trainer 0 wins from 20 runs, last 14 days
- Profit Street (hrs_36738660) | 5yo G | 152lb | OR 61 | draw 2 | jockey Miss Stephanie Dorey(5) | trainer Joey Ramsden (14d 0/10) | headgear v | last run 12 days | form 357666 | MARKET 7.1% | 09:00 median 10.00 | Matchbook 16.50
    comment: The main risk is a winless run, with three sixths in a row last time out and either side of that.
    DATA: model 8.7% | style Held up (led 3% of runs) | runs in data 14 | last 3: 24 Sep Southwell Flat 7.1f Standard 6/9; 10 Oct Southwell Flat 6.1f Standard 6/9; 23 Nov Wolverhampton (AW) Flat 7f Standard 6/11 fig 59
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions
- Coulsty Exchange (hrs_60977231) | 4yo F | 138lb | OR 47 | draw 4 | jockey Mr Eireann Cagney | trainer Iain Jardine (14d 0/11) | headgear t | wind surgery | last run 10 days | form 366250 | MARKET 6.9% | 09:00 median 12.00 | Matchbook 15.00
    comment: Winless in her last six, Coulsty Exchange was unplaced last time out just ten days ago, and she has only a fifth two starts back and a second three starts back to cling to.
    DATA: model 8.6% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 16 Oct Newcastle (AW) Flat 7f Standard 2/9 fig 52; 29 Oct Southwell (AW) Flat 7f Standard 5/13 fig 48; 25 Nov Newcastle (AW) Flat 7f Standard 10/12 fig 32
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 11 lb less than average
    DATA against: Best recent form figure 52, 8 lb below field average; Official rating 47, 11 lb below field average; Trainer 0 wins from 11 runs, last 14 days
- Bobby Joe Leg (hrs_12001164) | 12yo G | 153lb | OR 62 | draw 8 | jockey Miss Charli Parker(3) | trainer Ruth Carr (14d 3/20) | headgear b | last run 46 days | form 370600 | MARKET 6.2% | 09:00 median 15.00 | Matchbook 16.00
    DATA: model 7.5% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 27 Mar Newcastle Flat 7.1f Standard 6/11; 20 Apr Newcastle Flat 7.1f Standard 10/14; 20 Oct Newcastle (AW) Flat 7f Standard 10/14 fig 57
    DATA against: Poor recent finishing positions; Aged 12, older than most of this field

## 7:20 Newcastle (AW) | race_id rac_32306949311 | AW Trials Day - Lingfield 2nd Jan 2027 Amateur Jockeys' Handicap Stakes (Div II)
Flat | Class 6 | 7f14y | going Standard | AW | 8 runners | rating band 0-65 | age 4yo+
DATA pace: Lone leader - King of War is the only habitual front-runner and may be allowed an easy lead.
- Asian Journey (hrs_54525618) | 5yo G | 156lb | OR 62 | draw 3 | jockey Mr Eireann Cagney | trainer Sam England (14d 4/21) | headgear t | last run 14 days | form 238571 | MARKET 26.6% | 09:00 median 3.25 | Matchbook 3.30 | CHECK (skip line 3.09)
    comment: Won last time out and only 14 days ago, so he arrives fresh and in form, and has run over today's trip and going before.
    DATA: model 20.3% | style Midfield (led 3% of runs) | runs in data 16 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 5/10 fig 55; 7 Nov Southwell (AW) Flat 8f Standard 7/11 fig 52; 21 Nov Newcastle (AW) Flat 8f Standard 1/13 fig 59
    DATA for: Best recent form figure 59, 6 lb above field average; Official rating 62, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Victory Sound (hrs_39961719) | 4yo G | 152lb | OR 58 | draw 5 | jockey Mr Fletcher Yarham | trainer Mark Usher (14d 2/12) | headgear - | last run 3 days | form 532616 | MARKET 23.6% | 09:00 median 3.50 | Matchbook 3.95
    comment: Victory Sound won two starts back and was placed second and third before that, but he was only sixth last time out, just three days ago, so quick turnaround is a concern.
    DATA: model 19.2% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 21 Nov Lingfield (AW) Flat 8f Standard 6/11 fig 49; 25 Nov Newcastle (AW) Flat 7f Standard 1/12 fig 59; 2 Dec Newcastle (AW) Flat 7f Standard 6/10 fig 48
    DATA for: Best recent form figure 59, 6 lb above field average; Has won at this trip or further
- Wish This (hrs_41191255) | 4yo G | 155lb | OR 61 | draw 6 | jockey Mr Simon Walker | trainer Alan Brown (14d 0/8) | headgear v | last run 14 days | form 926630 | MARKET 15.7% | 09:00 median 5.50 | Matchbook 5.90
    comment: Wish This is yet to win in his last six, but a third two starts back and a second five starts back show he's capable, and he's fresh from a 14-day break having run over today's trip and going.
    DATA: model 12.9% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 20 Oct Newcastle (AW) Flat 6f Standard 6/12 fig 58; 30 Oct Newcastle (AW) Flat 7f Standard 3/10 fig 66; 21 Nov Newcastle (AW) Flat 6f Standard 10/13 fig 46
    DATA for: Best recent form figure 66, 13 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Tasever (hrs_30765105) | 6yo G | 151lb | OR 57 | draw 7 | jockey Mr Jack Loughnane(7) | trainer Patrick Morris (14d 2/18) | headgear p | last run 8 days | form 040777 | MARKET 15.0% | 09:00 median 6.00 | Matchbook 6.00
    comment: The risk is a form line of three straight sevenths, leaving him yet to win in his last six starts.
    DATA: model 14.0% | style Prominent (led 4% of runs) | runs in data 15 | last 3: 20 Oct Newcastle (AW) Flat 8f Standard 7/12 fig 58; 21 Nov Newcastle (AW) Flat 7f Standard 7/13 fig 54; 27 Nov Southwell (AW) Flat 8f Standard 7/13 fig 55
    DATA for: Best recent form figure 58, 5 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions
- South Kensington (hrs_35512687) | 5yo M | 156lb | OR 62 | draw 2 | jockey Mr Liam McGaffin(5) | trainer Adam Kirby (14d 1/15) | headgear t | last run 3 days | form 201548 | MARKET 8.5% | 09:00 median 10.00 | Matchbook 11.50
    comment: The risk is a busy schedule, as she's back after just three days following an eighth last time out.
    DATA: model 19.9% | style Prominent (led 3% of runs) | runs in data 13 | last 3: 15 Oct Brighton Flat 8f Good 5/14 fig 54; 4 Nov Kempton (AW) Flat 8f Standard / Slow 4/13 fig 73; 2 Dec Newcastle (AW) Flat 7f Standard 8/10 fig 45
    DATA for: Best recent form figure 73, 20 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Official rating 62, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- King of War (hrs_25443495) | 7yo G | 152lb | OR 58 | draw 8 | jockey Mr Morgan Tidman(7) | trainer Michael Wigham (14d 0/4) | headgear tp | last run 16 days | form 084000 | MARKET 3.8% | 09:00 median 21.00 | Matchbook 29.00
    comment: King of War is yet to win in his last six starts, with three unplaced runs since a fourth four starts back, though he's fresh enough after 16 days and has run over today's trip and going.
    DATA: model 5.8% | style Leader (led 79% of runs) | runs in data 10 | last 3: 23 Sep Redcar Flat 7f Good 11/12; 15 Oct Brighton Flat 8f Good 12/14 fig 44; 19 Nov Lingfield (AW) Flat 7f Standard 13/13 fig 44
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Best recent form figure 44, 9 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Last-run finishing speed -4.2% vs that field (faded); Poor recent finishing positions
- Conquest of Power (hrs_30231957) | 6yo G | 139lb | OR 45 | draw 4 | jockey Miss Jacintha Hynes(7) | trainer Mark Usher (14d 2/12) | headgear - | last run 145 days | form 938446 | MARKET 3.5% | 09:00 median 19.00 | Matchbook 34.00
    DATA: model 4.2% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 3 May Salisbury Flat 6f Good To Firm 4/7; 7 Jul Wolverhampton Flat 6.1f Standard 4/9; 13 Jul Lingfield Flat 8f Standard 6/9
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 45, 11 lb below field average; Returns from a 145-day break
- Abu Royal (hrs_31919552) | 6yo G | 141lb | OR 47 | draw 1 | jockey Miss E Tomlinson(7) | trainer L J Morgan (14d 0/2) | headgear v | last run 35 days | form 672470 | MARKET 3.4% | 09:00 median 23.00 | Matchbook 40.00
    comment: Abu Royal is winless in his last six, unplaced last time and a seventh two starts back, with a second four starts back the only real highlight.
    DATA: model 3.7% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 16 Sep Beverley Flat 8.5f Good 4/10; 12 Oct Yarmouth Flat 8f Good To Soft 7/12; 31 Oct Southwell (AW) Flat 8f Standard 14/14 fig 14
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 14, 39 lb below field average; Recent figures 33 lb below its current mark (looks high in the weights); Official rating 47, 9 lb below field average
