# Card review packet: Wolverhampton (AW), 2026-12-14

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
{"meeting": "wolverhampton_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 4:30 Wolverhampton (AW) | race_id rac_32307551718 | AWC Finals Day At Newcastle 26th March Fillies' Handicap Stakes
Flat | Class 5 | 7f36y | going Standard | AW | 6 runners | rating band 0-75 | age 3yo+
DATA pace: Lone leader - Handle With Care is the only habitual front-runner and may be allowed an easy lead.
- Enola Grey (hrs_30123646) | 6yo M | 127lb | OR 66 | draw 1 | jockey Kaiya Fraser | trainer Gemma Tutty (14d 2/11) | headgear - | last run 2 days | form 603442 | MARKET 33.6% | 09:00 median 2.75 | Matchbook 2.78
    DATA: model 22.8% | style Held up (led 3% of runs) | runs in data 13 | last 3: 5 Nov Southwell (AW) Flat 7f Standard 4/10 fig 67; 24 Nov Wolverhampton (AW) Flat 7f Standard 4/10 fig 64; 12 Dec Newcastle (AW) Flat 8f Standard 2/9 fig 70
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Best recent form figure 70, 6 lb below field average
- Eazy On The Eye (hrs_45314892) | 4yo F | 134lb | OR 73 | draw 3 | jockey George Wood | trainer Heather Main (14d 0/3) | headgear - | last run 22 days | form 227126 | MARKET 30.1% | 09:00 median 2.94 | Matchbook 3.20
    DATA: model 31.1% | style Prominent (led 29% of runs) | runs in data 12 | last 3: 27 Sep Epsom Downs Flat 7f Good 1/10; 22 Oct Newmarket Flat 7f Soft 2/12 fig 89; 22 Nov Lingfield (AW) Flat 8f Standard 6/9 fig 67
    DATA for: Best recent form figure 89, 13 lb above field average; Recent figures 16 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Handle With Care (hrs_43002505) | 4yo F | 135lb | OR 74 | draw 5 | jockey Marco Ghiani | trainer Marco Botti (14d 4/16) | headgear b (1st time) | last run 22 days | form 471369 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 7.20
    comment: The main risk is a ninth last time out, and she carries 135 lb from stall five.
    DATA: model 15.9% | style Leader (led 43% of runs) | runs in data 7 | last 3: 22 Sep Southwell Flat 7.1f Standard 3/12; 2 Nov Chelmsford (AW) Flat 7f Standard 6/8 fig 71; 22 Nov Lingfield (AW) Flat 7f Standard 9/11 fig 66
    DATA for: Trainer 25% wins (4/16), last 14 days; Has won at this trip or further; First-time headgear; Pace: may get an uncontested lead
    DATA against: Best recent form figure 71, 5 lb below field average; Last-run finishing speed -2.2% vs that field (faded)
- Moostar (hrs_41305061) | 4yo F | 127lb | OR 66 | draw 6 | jockey Oliver Hoodless(7) | trainer James Owen (14d 7/41) | headgear tv | last run 13 days | form 917245 | MARKET 8.4% | 09:00 median 11.00 | Matchbook 11.50
    comment: On the plus side, she is back quickly after 13 days and has run over today's trip and going before.
    DATA: model 11.1% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 2 Nov Chelmsford (AW) Flat 7f Standard 2/8 fig 70; 19 Nov Lingfield (AW) Flat 6f Standard 4/5 fig 59; 1 Dec Kempton (AW) Flat 8f Standard / Slow 5/6 fig 56
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Best recent form figure 70, 6 lb below field average
- Moonlight Mirage (hrs_55794963) | 3yo F | 135lb | OR 74 | draw 4 | jockey Laura Pearson | trainer David Loughnane (14d 4/13) | headgear - | last run 14 days | form 63-854 | MARKET 6.8% | 09:00 median 10.50 | Matchbook 18.00
    comment: Fourth last time out and only 14 days ago, so Moonlight Mirage is fit, and she has run over today's trip and going before, with a third four starts back the best of her recent efforts.
    DATA: model 15.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 15 Apr Southwell Flat 6.1f Standard 8/8; 19 Nov Lingfield (AW) Flat 6f Standard 5/5 fig 65; 30 Nov Wolverhampton (AW) Flat 6f Standard 4/10 fig 80
    DATA for: Best recent form figure 80, 4 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Trainer 31% wins (4/13), last 14 days; Last-run finishing speed +3.5% vs that field (finished strongly)
- Ziggy's Queen (hrs_35730002) | 5yo M | 125lb | OR 64 | draw 2 | jockey Ethan Tindall(5) | trainer Richard & Peter Fahey (14d 3/14) | headgear ht | last run 119 days | form 985659 | MARKET 6.8% | 09:00 median 13.00 | Matchbook 14.50
    comment: Ziggy's Queen is winless in her last six, finishing ninth last time out and no better than a fifth in that spell, and a 119-day absence does little to help.
    DATA: model 3.6% | style Held up (led 4% of runs) | runs in data 11 | last 3: 8 Jul Catterick Flat 7f Good To Firm 6/6; 24 Jul Thirsk Flat 6f Good To Firm 5/8; 17 Aug Wolverhampton Flat 7.2f Standard 9/10
    DATA for: Trainer 21% wins (3/14), last 14 days; Has won at this trip or further; Carries 6 lb less than average
    DATA against: Official rating 64, 6 lb below field average; Returns from a 119-day break

## 5:00 Wolverhampton (AW) | race_id rac_32307908126 | All Weather Championships EBF Restricted Maiden Stakes (For Horses In Bands C And D) (Div I) (GBB Race)
Flat | Class 4 | 7f36y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Lone leader - Mr Rocco is the only habitual front-runner and may be allowed an easy lead.
- Mr Rocco (hrs_17394504946) | 2yo C | 130lb | OR 74 | draw 1 | jockey Daniel Muscutt | trainer James Horton (14d 0/3) | headgear - | last run 14 days | form 42 | MARKET 46.9% | 09:00 median 1.83 | Matchbook 1.92
    DATA: model 32.5% | style Leader (led 38% of runs) | runs in data 2 | last 3: 3 Nov Wolverhampton (AW) Flat 7f Standard 4/11 fig 41; 30 Nov Kempton (AW) Flat 8f Standard / Slow 2/9 fig 53
    DATA for: Best recent form figure 53, 6 lb above field average; Official rating 74, 7 lb above field average; Pace: may get an uncontested lead
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Macau (hrs_62169996) | 2yo G | 133lb | OR 70 | draw 5 | jockey Luke Morris | trainer Archie Watson (14d 2/8) | headgear - | last run 145 days | form 373 | MARKET 26.2% | 09:00 median 3.13 | Matchbook 3.55
    DATA: model 18.9% | style Unknown | runs in data 3 | last 3: 16 Jun Wolverhampton Flat 6.1f Standard 3/10; 9 Jul Newbury Flat 6f Good To Firm 7/18; 22 Jul Catterick Flat 7f Good To Firm 3/10
    DATA for: Trainer 25% wins (2/8), last 14 days; Good recent finishing positions
    DATA against: Returns from a 145-day break
- Terroir (hrs_17394799072) | 2yo G | 130lb | OR - | draw 8 | jockey Marco Ghiani | trainer Jack Jones (14d 2/6) | headgear - | last run 42 days | form 9 | MARKET 6.5% | 09:00 median 11.00 | Matchbook 17.00
    DATA: model 4.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 2 Nov Chelmsford (AW) Flat 6f Standard 9/12 fig 52
    DATA for: Best recent form figure 52, 4 lb above field average; Trainer 33% wins (2/6), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Fizzler (hrs_62169688) | 2yo G | 130lb | OR - | draw 4 | jockey Jack Callan | trainer Brian Toomey (14d 0/4) | headgear - | last run - days | form - | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.00
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Curious Minx (hrs_62169765) | 2yo F | 125lb | OR 57 | draw 7 | jockey Joe Leavy | trainer Richard Hannon (14d 4/20) | headgear - | last run 13 days | form 744592 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 20.00
    DATA: model 9.1% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 15 Oct Brighton Flat 7f Good 5/12 fig 54; 5 Nov Southwell (AW) Flat 6f Standard 9/13 fig 44; 1 Dec Kempton (AW) Flat 7f Standard / Slow 2/7 fig 43
    DATA for: Best recent form figure 54, 6 lb above field average; Trainer 20% wins (4/20), last 14 days
    DATA against: Official rating 57, 10 lb below field average
- Alanka (hrs_17395028532) | 2yo F | 128lb | OR - | draw 6 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 3/14) | headgear - | last run 39 days | form 7 | MARKET 4.2% | 09:00 median 13.00 | Matchbook 38.00
    DATA: model 7.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Nov Southwell (AW) Flat 6f Standard 7/11 fig 48
    DATA for: Trainer 21% wins (3/14), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Issy's Gift (hrs_64555414) | 2yo C | 133lb | OR - | draw 9 | jockey George Bass | trainer Jack Channon (14d 1/5) | headgear - | last run 14 days | form 96 | MARKET 3.2% | 09:00 median 21.00 | Matchbook 44.00
    DATA: model 8.2% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 21 May Chepstow Flat 6.1f Good To Soft 9/12; 30 Nov Wolverhampton (AW) Flat 6f Standard 6/9 fig 41
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 41, 6 lb below field average; Last-run finishing speed -2.8% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Alfanaar (hrs_17396896545) | 2yo F | 128lb | OR - | draw 2 | jockey George Wood | trainer John Butler (14d 1/17) | headgear - | last run - days | form - | MARKET 1.8% | 09:00 median 34.00 | Matchbook 95.00
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Heavenly (hrs_17395450947) | 2yo F | 128lb | OR - | draw 3 | jockey William Cox | trainer J. S. Moore (14d 0/8) | headgear - | last run 14 days | form 09 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 580.00
    DATA: model 5.0% | style Held up (led 8% of runs) | runs in data 2 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 10/11 fig 19; 30 Nov Wolverhampton (AW) Flat 6f Standard 9/9 fig 37
    DATA against: Best recent form figure 37, 10 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on

## 5:30 Wolverhampton (AW) | race_id rac_32307553655 | All Weather Championships EBF Restricted Maiden Stakes (For Horses In Bands C And D) (Div II) (GBB Race)
Flat | Class 4 | 7f36y | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Lone leader - Grinanbearit is the only habitual front-runner and may be allowed an easy lead.
- Grinanbearit (hrs_17392818415) | 2yo F | 128lb | OR 75 | draw 2 | jockey George Downing | trainer Ed Walker (14d 0/11) | headgear - | last run 19 days | form 322 | MARKET 35.3% | 09:00 median 2.38 | Matchbook 2.68
    DATA: model 40.7% | style Prominent (led 54% of runs) | runs in data 3 | last 3: 25 Sep Haydock Flat 7f Soft 3/10; 21 Oct Newmarket Flat 7f Good To Soft 2/8 fig 56; 25 Nov Newcastle (AW) Flat 8f Standard 2/12 fig 51
    DATA for: Best recent form figure 56, 8 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days
- Eversabi (hrs_17394895028) | 2yo G | 130lb | OR - | draw 7 | jockey George Wood | trainer Jack Jones (14d 2/6) | headgear - | last run 40 days | form 2 | MARKET 29.3% | 09:00 median 2.88 | Matchbook 3.20
    DATA: model 19.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Nov Musselburgh Flat 7f Good To Soft 2/8 fig 68
    DATA for: Best recent form figure 68, 20 lb above field average; Trainer 33% wins (2/6), last 14 days; Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Star Run (hrs_17395638687) | 2yo F | 125lb | OR - | draw 1 | jockey P. J. McDonald | trainer Andrew Balding (14d 9/34) | headgear - | last run 25 days | form 2 | MARKET 21.4% | 09:00 median 4.00 | Matchbook 4.40
    DATA: model 14.7% | style Unknown | runs in data 1 | last 3: 19 Nov Lingfield (AW) Flat 7f Standard 2/8 fig 41
    DATA for: Trainer 26% wins (9/34), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Best recent form figure 41, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Puzzle Head (hrs_17396897588) | 2yo G | 130lb | OR - | draw 3 | jockey Callum Shepherd | trainer James Owen (14d 7/41) | headgear - | last run - days | form - | MARKET 9.7% | 09:00 median 7.50 | Matchbook 11.50
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Rock Show (hrs_17391764985) | 2yo C | 130lb | OR - | draw 4 | jockey Olivia Tubb(5) | trainer Jonathan Portman (14d 1/8) | headgear - | last run 14 days | form 93 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 120.00
    DATA: model 4.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 4 Sep Kempton Flat 8f Standard To Slow 9/12; 30 Nov Kempton (AW) Flat 8f Standard / Slow 3/7 fig 39
    DATA against: Best recent form figure 39, 9 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Prince Billy (hrs_17394843921) | 2yo G | 133lb | OR - | draw 5 | jockey Charles Bishop | trainer Eve Johnson Houghton (14d 0/6) | headgear h (1st time) | last run 13 days | form 87 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 110.00
    DATA: model 4.3% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 3 Nov Wolverhampton (AW) Flat 7f Standard 8/11 fig 32; 1 Dec Kempton (AW) Flat 7f Standard / Slow 7/8 fig 36
    DATA for: First-time headgear
    DATA against: Best recent form figure 36, 12 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Tizeye (hrs_17392417903) | 2yo F | 128lb | OR - | draw 8 | jockey William Cox | trainer J. S. Moore (14d 0/8) | headgear - | last run - days | form - | MARKET 1.1% | 09:00 median 69.00 | Matchbook 200.00
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Big Richard (hrs_17393647600) | 2yo G | 133lb | OR - | draw 6 | jockey Jonny Peate | trainer Ivan Furtado (14d 2/15) | headgear - | last run 63 days | form 9 | MARKET 0.9% | 09:00 median 151.00 | Matchbook 130.00
    DATA: model 2.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 12 Oct Newcastle Flat 6f Standard 9/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 6:00 Wolverhampton (AW) | race_id rac_32307555592 | Midnite Built Different Maiden Stakes (GBB Race)
Flat | Class 4 | 6f20y | going Standard | AW | 9 runners | rating band - | age 3yo+
DATA pace: Lone leader - Nando Tornado is the only habitual front-runner and may be allowed an easy lead.
- Gombey Rhythm (hrs_17395932813) | 3yo F | 128lb | OR - | draw 4 | jockey Callum Rodriguez | trainer George Scott (14d 0/3) | headgear - | last run 20 days | form 2 | MARKET 34.1% | 09:00 median 2.50 | Matchbook 2.74
    DATA: model 15.2% | style Unknown | runs in data 1 | last 3: 24 Nov Wolverhampton (AW) Flat 6f Standard 2/10 fig 68
    DATA for: Best recent form figure 68, 15 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Astronette (hrs_17391275818) | 3yo F | 128lb | OR - | draw 9 | jockey Pierre-Louis Jamin | trainer Tom Dascombe (14d 0/3) | headgear - | last run 53 days | form 42 | MARKET 28.0% | 09:00 median 2.88 | Matchbook 3.50
    DATA: model 13.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 14 Sep Kempton Flat 6f Standard To Slow 4/8; 22 Oct Southwell (AW) Flat 6f Standard 2/8 fig 60
    DATA for: Best recent form figure 60, 7 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Butterfly Beach (hrs_53539528) | 3yo F | 128lb | OR 62 | draw 3 | jockey Harry Vigors(5) | trainer Ollie Sangster (14d 3/16) | headgear - | last run 24 days | form 33-423 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.40
    DATA: model 16.8% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 13 May Yarmouth Flat 6f Soft 4/4; 7 Nov Southwell (AW) Flat 5f Standard 2/9 fig 54; 20 Nov Wolverhampton (AW) Flat 5f Standard 3/5 fig 54
    DATA for: Official rating 62, 7 lb above field average; Good recent finishing positions
- Nando Tornado (hrs_17394422549) | 3yo G | 133lb | OR 65 | draw 2 | jockey William Pyle | trainer David & Nicola Barron (14d 0/4) | headgear - | last run 20 days | form 663 | MARKET 7.8% | 09:00 median 11.00 | Matchbook 12.50
    DATA: model 28.6% | style Leader (led 29% of runs) | runs in data 3 | last 3: 26 Oct Southwell (AW) Flat 6f Standard 6/10 fig 48; 7 Nov Southwell (AW) Flat 5f Standard 6/9 fig 46; 24 Nov Wolverhampton (AW) Flat 6f Standard 3/10 fig 72
    DATA for: Best recent form figure 72, 19 lb above field average; Official rating 65, 10 lb above field average; Pace: may get an uncontested lead
- Sing Hallelujah (hrs_17392598342) | 3yo F | 128lb | OR - | draw 8 | jockey Oliver Stammers | trainer Grant Tuer (14d 1/7) | headgear - | last run 65 days | form 68 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.00
    DATA: model 7.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 21 Sep Fairyhouse Flat 7f Good 6/17; 10 Oct Naas Flat 7f Soft 8/11
    DATA against: Last-run finishing speed -3.8% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Easton Arrow (hrs_63809564) | 3yo F | 128lb | OR - | draw 7 | jockey Callum Shepherd | trainer Charles Hills (14d 2/4) | headgear h (1st time) | last run - days | form - | MARKET 4.8% | 09:00 median 17.00 | Matchbook 22.00
    DATA: model 6.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Valor's Call (hrs_17394426721) | 3yo G | 133lb | OR - | draw 1 | jockey George Wood | trainer George Scott (14d 0/3) | headgear - | last run 37 days | form 87 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 29.00
    DATA: model 5.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 26 Oct Southwell (AW) Flat 6f Standard 8/10 fig 30; 7 Nov Southwell (AW) Flat 5f Standard 7/9 fig 41
    DATA against: Best recent form figure 41, 12 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Course: hold-up horses have won 0.7× their fair share at 6f here
- Two Steps Twice (hrs_17395031661) | 3yo F | 128lb | OR - | draw 5 | jockey Kaiya Fraser | trainer Charlie Fellowes (14d 1/3) | headgear - | last run 20 days | form 36 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    DATA: model 6.1% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 5 Nov Chelmsford (AW) Flat 7f Standard 3/5 fig 44; 24 Nov Wolverhampton (AW) Flat 6f Standard 6/10 fig 54
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Spruces Due (hrs_53572624) | 4yo F | 128lb | OR 39 | draw 6 | jockey Faye McManoman | trainer Michael Mullineaux (14d 0/0) | headgear - | last run 61 days | form 4-0489 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 420.00
    DATA: model 1.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 1 Aug Doncaster Flat 6f Good To Firm 4/4; 21 Sep Wolverhampton Flat 7.2f Standard 8/9; 14 Oct Nottingham Flat 5f Good To Soft 9/9 fig 24
    DATA against: Best recent form figure 24, 29 lb below field average; Official rating 39, 16 lb below field average

## 6:30 Wolverhampton (AW) | race_id rac_32307557529 | Midnite Ain't Your Grandad's Bookie Handicap Stakes
Flat | Class 5 | 6f20y | going Standard | AW | 8 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Freddie's Star (hrs_56370664) | 4yo G | 130lb | OR 67 | draw 3 | jockey Marco Ghiani | trainer Roger Teal (14d 2/11) | headgear p | last run 18 days | form 547515 | MARKET 29.2% | 09:00 median 3.00 | Matchbook 3.25 | CHECK (skip line 2.85)
    DATA: model 31.9% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 22 Oct Newmarket Flat 7f Soft 5/12 fig 67; 4 Nov Kempton (AW) Flat 6f Standard / Slow 1/11 fig 69; 26 Nov Chelmsford (AW) Flat 6f Standard 5/8 fig 64
    DATA for: Best recent form figure 69, 8 lb above field average; Has won at this trip or further
- Azure Zain (hrs_52418205) | 4yo G | 131lb | OR 68 | draw 4 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 3/14) | headgear - | last run 21 days | form 663775 | MARKET 27.7% | 09:00 median 2.88 | Matchbook 3.65
    comment: He is yet to win in his last six starts, though, and that winless run is the main risk.
    DATA: model 10.0% | style Held up (led 4% of runs) | runs in data 8 | last 3: 21 Sep Hamilton Flat 6f Soft 7/8; 27 Oct Catterick Flat 6f Soft 7/8 fig 58; 23 Nov Newcastle (AW) Flat 6f Standard 5/8 fig 65
    DATA for: Best recent form figure 65, 4 lb above field average; Trainer 21% wins (3/14), last 14 days; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Aberama Gold (hrs_18518801) | 9yo G | 133lb | OR 70 | draw 7 | jockey Mark Winn | trainer David O'Meara (14d 2/20) | headgear v | last run 12 days | form 024504 | MARKET 16.4% | 09:00 median 5.50 | Matchbook 5.60
    comment: Fourth last time out just 12 days ago, so he arrives fit, and he has run over today's trip and on this going before.
    DATA: model 13.4% | style Prominent (led 3% of runs) | runs in data 20 | last 3: 27 Oct Catterick Flat 6f Soft 5/8 fig 70; 17 Nov Southwell (AW) Flat 6f Standard 10/13 fig 65; 2 Dec Newcastle (AW) Flat 6f Standard 4/11 fig 72
    DATA for: Best recent form figure 72, 11 lb above field average; Has won at this trip or further
    DATA against: Aged 9, older than most of this field
- Landlordtothestars (hrs_31565590) | 6yo G | 131lb | OR 68 | draw 5 | jockey Joe Leavy | trainer James Evans (14d 0/3) | headgear b | last run 52 days | form 259714 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 10.00
    comment: Fourth last time out and a winner two starts back, but he has finished seventh, ninth and fifth before that and returns after 52 days off.
    DATA: model 15.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 17 Mar Wolverhampton Flat 7.2f Standard 7/9; 21 Jul Wolverhampton Flat 6.1f Standard 1/11; 23 Oct Wolverhampton (AW) Flat 6f Standard 4/7 fig 62
    DATA for: Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- King of Chaos (hrs_53081448) | 3yo G | 131lb | OR 68 | draw 8 | jockey Luke Morris | trainer Dylan Cunha (14d 2/14) | headgear - | last run 11 days | form 709075 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.50
    comment: Fit after just 11 days, King of Chaos has run over today's trip and on this going, and his fifth last time out was his best finish in a winless recent spell.
    DATA: model 6.1% | style Held up (led 4% of runs) | runs in data 19 | last 3: 7 Oct Kempton Flat 6f Standard To Slow 11/11; 2 Nov Wolverhampton (AW) Flat 7f Standard 7/9 fig 63; 3 Dec Chelmsford (AW) Flat 6f Standard 5/6 fig 51
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -3.3% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.7× their fair share at 6f here
- Addarella (hrs_43418081) | 4yo F | 131lb | OR 68 | draw 1 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/20) | headgear - | last run 14 days | form 874580 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 24.00
    comment: Addarella is winless in her last six, finishing unplaced last time out and eighth two starts back, so she is hard to fancy off 131 lb.
    DATA: model 5.9% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 29 Apr Bath Flat 5.7f Firm 5/6; 5 Jun Goodwood Flat 6f Good To Soft 8/10; 30 Nov Wolverhampton (AW) Flat 6f Standard 10/10 fig 32
    DATA for: Trainer 25% wins (5/20), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 32, 29 lb below field average; Recent figures 36 lb below its current mark (looks high in the weights); Last-run finishing speed -7.0% vs that field (faded)
- Bear Rock (hrs_41877598) | 5yo M | 130lb | OR 67 | draw 2 | jockey Faye McManoman | trainer Michael Mullineaux (14d 0/0) | headgear - | last run 14 days | form -10466 | MARKET 4.2% | 09:00 median 21.00 | Matchbook 24.00
    comment: Bear Rock is a mare who has run over today's trip and on the going, and she's back quickly after 14 days, but back-to-back sixths and a lone win five starts back suggest she's short of a leading chance.
    DATA: model 7.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 11 Mar Newcastle Flat 7.1f Standard 4/5; 4 Nov Nottingham Flat 5f Soft 6/10 fig 60; 30 Nov Wolverhampton (AW) Flat 6f Standard 6/10 fig 62
    DATA for: Has won at this trip or further
- Here I Bow (hrs_52708880) | 3yo F | 133lb | OR 70 | draw 6 | jockey Jack Doughty | trainer Martin Keighley (14d 1/15) | headgear tp | last run 49 days | form 708585 | MARKET 1.6% | 09:00 median 53.00 | Matchbook 75.00
    comment: The risk is a winless run in her last six outings, plus 49 days off.
    DATA: model 9.4% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 31 Aug Epsom Downs Flat 8.5f Good To Soft 8/8; 15 Sep Wolverhampton Flat 7.2f Standard 5/7; 26 Oct Hereford Hurdle 16f Good To Firm 6/9
    DATA against: Last-run finishing speed -5.7% vs that field (faded)

## 7:00 Wolverhampton (AW) | race_id rac_32307559466 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 6 | 5f21y | going Standard | AW | 8 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Macanudo (hrs_35767543) | 5yo G | 131lb | OR 61 | draw 1 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 2/22) | headgear b | last run 18 days | form 113233 | MARKET 23.1% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    comment: Macanudo arrives in cracking form, third last time out and third two starts back, with a second and two wins in his last six starts, and he has run over today's trip and going.
    DATA: model 17.7% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 27 Oct Wolverhampton (AW) Flat 5f Standard 2/9 fig 60; 5 Nov Southwell (AW) Flat 5f Standard 3/13 fig 67; 26 Nov Chelmsford (AW) Flat 6f Standard 3/8 fig 61
    DATA for: Best recent form figure 67, 11 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Rye (hrs_46078060) | 4yo F | 132lb | OR 62 | draw 6 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 3/49) | headgear p | last run 6 days | form 614227 | MARKET 18.9% | 09:00 median 4.50 | Matchbook 5.00
    comment: Rye arrives quick off a run six days ago, having finished second and second before that latest seventh, and she has run over today's trip and going before; a winner five starts back, her main risk is carrying 132 lb from stall 6 after that flat latest effort.
    DATA: model 22.1% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 20 Oct Newcastle (AW) Flat 6f Standard 2/12 fig 62; 24 Nov Wolverhampton (AW) Flat 5f Standard 2/9 fig 67; 8 Dec Southwell (AW) Flat 6f Standard 7/13 fig 56
    DATA for: Best recent form figure 67, 11 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Showtime Mahomes (hrs_24593625) | 7yo G | 130lb | OR 60 | draw 7 | jockey Oliver Stammers | trainer Grant Tuer (14d 1/7) | headgear - | last run 10 days | form 204434 | MARKET 17.0% | 09:00 median 5.00 | Matchbook 5.60
    comment: Fit after just ten days off, Showtime Mahomes has been running consistently, finishing fourth last time out and third two starts back, and he has run over today's trip and going before.
    DATA: model 18.8% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 21 Nov Newcastle (AW) Flat 6f Standard 4/13 fig 57; 24 Nov Wolverhampton (AW) Flat 5f Standard 3/9 fig 65; 4 Dec Newcastle (AW) Flat 5f Standard 4/14 fig 67
    DATA for: Best recent form figure 67, 11 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Has won at this trip or further
- Kipp Kelly (hrs_39128726) | 5yo G | 121lb | OR 51 | draw 3 | jockey Joanna Mason | trainer Derek Shaw (14d 0/6) | headgear - | last run 14 days | form 325651 | MARKET 12.3% | 09:00 median 6.50 | Matchbook 8.20
    comment: Kipp Kelly won last time out 14 days ago, but that came after a fifth, a sixth and another fifth before it, so he is hard to fancy.
    DATA: model 6.0% | style Held up (led 5% of runs) | runs in data 11 | last 3: 26 Oct Southwell (AW) Flat 5f Standard 6/9 fig 40; 3 Nov Wolverhampton (AW) Flat 5f Standard 5/9 fig 46; 30 Nov Wolverhampton (AW) Flat 5f Standard 1/10 fig 51
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 51, 5 lb below field average; Official rating 51, 7 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Far Too Fizzy (hrs_52054849) | 3yo G | 135lb | OR 65 | draw 8 | jockey Laura Pearson | trainer David Loughnane (14d 4/13) | headgear - | last run 39 days | form 354719 | MARKET 10.2% | 09:00 median 8.50 | Matchbook 9.60
    DATA: model 11.8% | style Held up (led 4% of runs) | runs in data 14 | last 3: 2 Oct Wolverhampton Flat 6.1f Standard 7/10; 13 Oct Wolverhampton Flat 6.1f Standard 1/12; 5 Nov Chelmsford (AW) Flat 6f Standard 9/10 fig 50
    DATA for: Official rating 65, 7 lb above field average; Trainer 31% wins (4/13), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 50, 6 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Carries 7 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Brave Empire (hrs_35149072) | 5yo G | 123lb | OR 53 | draw 4 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 2/15) | headgear h | last run 146 days | form 905470 | MARKET 8.6% | 09:00 median 9.75 | Matchbook 11.50
    comment: The risk is a 146-day absence, plus an unplaced run last time out.
    DATA: model 3.5% | style Held up (led 3% of runs) | runs in data 10 | last 3: 6 Jun Doncaster Flat 6f Good To Firm 4/16; 7 Jul Pontefract Flat 5f Good 7/7; 21 Jul Wolverhampton Flat 6.1f Standard 10/11
    DATA against: Returns from a 146-day break; Pace: steady gallop likely, hard to come from off the pace
- Let's Go Hugo (hrs_29748740) | 6yo G | 132lb | OR 62 | draw 5 | jockey Tom Kiely-Marshall(3) | trainer Ollie Pears (14d 0/4) | headgear p | last run 12 days | form 112128 | MARKET 6.2% | 09:00 median 12.00 | Matchbook 18.00
    comment: Three wins in his last six starts and a second two starts back give him a solid profile, and he's back quickly after 12 days, but an eighth last time out raises a question.
    DATA: model 13.5% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 10 Sep Lingfield Flat 5f Standard 1/8; 26 Sep Southwell Flat 5f Standard 2/9; 2 Dec Southwell (AW) Flat 5f Standard 8/8 fig 43
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 43, 13 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights)
- Powernap (hrs_53960263) | 3yo F | 119lb | OR 49 | draw 2 | jockey Kieran O'Neill | trainer Jessica Bedi (14d 1/8) | headgear t | last run 9 days | form 549803 | MARKET 3.8% | 09:00 median 21.00 | Matchbook 29.00
    comment: Winless in her last six, Powernap was third last time out only nine days ago, but before that came an unplaced run, an eighth and a ninth, so the form is patchy.
    DATA: model 6.7% | style Prominent (led 23% of runs) | runs in data 12 | last 3: 25 Nov Newcastle (AW) Flat 5f Standard 8/14 fig 48; 30 Nov Wolverhampton (AW) Flat 5f Standard 10/10 fig 36; 5 Dec Newcastle (AW) Flat 5f Standard 3/10 fig 49
    DATA for: Has won at this trip or further; Carries 9 lb less than average
    DATA against: Best recent form figure 49, 7 lb below field average; Official rating 49, 9 lb below field average

## 7:30 Wolverhampton (AW) | race_id rac_32307561403 | AWC Season 14 Fillies' Handicap Stakes
Flat | Class 4 | 1m142y | going Standard | AW | 5 runners | rating band 0-85 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Um Wadi (hrs_41503805) | 5yo M | 134lb | OR 79 | draw 2 | jockey Jack Callan | trainer George Boughey (14d 2/22) | headgear t | last run 13 days | form 870121 | MARKET 39.0% | 09:00 median 2.20 | Matchbook 2.54
    comment: Won last time out and again three starts back, with a second in between, so Um Wadi arrives in cracking form after just 13 days off, and she has run over today's trip and going.
    DATA: model 37.8% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 3 Nov Wolverhampton (AW) Flat 8.5f Standard 1/6 fig 73; 24 Nov Wolverhampton (AW) Flat 7f Standard 2/10 fig 76; 1 Dec Kempton (AW) Flat 8f Standard / Slow 1/6 fig 77
    DATA for: Has won at this trip or further; Good recent finishing positions
- Samra Green (hrs_55516034) | 3yo F | 134lb | OR 81 | draw 3 | jockey Pierre-Louis Jamin | trainer K. R. Burke (14d 1/6) | headgear p (1st time) | last run 19 days | form 7-2055 | MARKET 20.1% | 09:00 median 4.50 | Matchbook 4.90
    comment: Fit after 19 days off, Samra Green has run over today's trip and on this going, and a second four starts back shows her ability, though she has finished fifth in her last two.
    DATA: model 16.9% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 13 Sep Doncaster Flat 7f Good 14/14; 12 Oct Musselburgh Flat 7.1f Good To Soft 5/7; 25 Nov Newcastle (AW) Flat 8f Standard 5/12 fig 82
    DATA for: First-time headgear
- New Vega (hrs_54644737) | 3yo F | 139lb | OR 86 | draw 4 | jockey Callum Shepherd | trainer Simon Crisford (14d 1/10) | headgear - | last run 12 days | form 14-565 | MARKET 18.4% | 09:00 median 5.00 | Matchbook 5.30
    comment: New Vega has a recent win on her record, a victor five starts back, and she's fit after just 12 days off, with experience on today's going.
    DATA: model 18.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Jul Newbury Flat 7f Good To Firm 5/6; 31 Aug Epsom Downs Flat 7f Good To Soft 6/8; 2 Dec Newcastle (AW) Flat 7f Standard 5/13 fig 88
    DATA for: Best recent form figure 88, 8 lb above field average; Official rating 86, 8 lb above field average
    DATA against: Carries 7 lb more than average
- Lady Milton (hrs_55177654) | 3yo F | 129lb | OR 76 | draw 5 | jockey Olivia Tubb(5) | trainer Jonathan Portman (14d 1/8) | headgear - | last run 22 days | form 232301 | MARKET 17.1% | 09:00 median 5.45 | Matchbook 5.60
    comment: Lady Milton won last time out, 22 days ago, and has finished in the first three in five of her last six starts, with experience over today's trip and going. The main risk is carrying 129 lb from draw 5 after that success, with an unplaced run two starts back.
    DATA: model 23.1% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 29 Jul Sandown Flat 9.9f Good To Firm 3/10; 28 Aug Goodwood Flat 9.9f Good To Firm 11/12; 22 Nov Lingfield (AW) Flat 8f Standard 1/9 fig 71
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 71, 8 lb below field average
- Sahana (hrs_45855278) | 4yo F | 122lb | OR 67 | draw 1 | jockey Luke Morris | trainer David Simcock (14d 1/15) | headgear h | last run 110 days | form 5-2504 | MARKET 5.4% | 09:00 median 17.00 | Matchbook 18.00
    comment: Winless in her last five and off a 110-day break, Sahana is hard to fancy, though a fourth last time out and a second four starts back show some ability, and she has run over today's trip and going.
    DATA: model 3.8% | style Held up (led 4% of runs) | runs in data 4 | last 3: 26 Jun Yarmouth Flat 6f Good To Firm 5/5; 4 Aug Lingfield Flat 7f Standard 10/11; 26 Aug Kempton Flat 7f Standard To Slow 4/9
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 67, 11 lb below field average; Returns from a 110-day break; Pace: steady gallop likely, hard to come from off the pace

## 8:00 Wolverhampton (AW) | race_id rac_32307563340 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 5 | 1m4f51y | going Standard | AW | 4 runners | rating band 0-70 | age 3yo+
DATA pace: Lone leader - Barachiel is the only habitual front-runner and may be allowed an easy lead.
- Barachiel (hrs_49695086) | 5yo G | 140lb | OR 68 | draw 1 | jockey Luke Morris | trainer Robert Stephens (14d 0/6) | headgear - | last run 21 days | form 566215 | MARKET 33.6% | 09:00 median 2.75 | Matchbook 2.84
    comment: Barachiel won two starts back and was a second three starts back, and a fifth last time out after 21 days off hardly dents that; he has run over today's trip and going before.
    DATA: model 43.4% | style Prominent (led 54% of runs) | runs in data 8 | last 3: 27 Oct Wolverhampton (AW) Flat 12f Standard 2/10 fig 65; 3 Nov Wolverhampton (AW) Flat 12f Standard 1/7 fig 64; 23 Nov Wolverhampton (AW) Flat 12f Standard 5/11 fig 69
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Saxophonic (hrs_55947675) | 3yo G | 129lb | OR 61 | draw 4 | jockey Rowan Scott | trainer David Simcock (14d 1/15) | headgear - | last run 17 days | form 413141 | MARKET 32.3% | 09:00 median 2.63 | Matchbook 3.15
    comment: Saxophonic arrives in cracking form, a winner last time out, a fourth two starts back, then a winner three starts back, and he has run over today's trip and going before after 17 days off.
    DATA: model 21.7% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 3 Nov Wolverhampton (AW) Flat 12f Standard 1/11 fig 63; 16 Nov Wolverhampton (AW) Flat 12f Standard 4/11 fig 55; 27 Nov Southwell (AW) Flat 16.5f Standard 1/13 fig 62
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Best recent form figure 63, 4 lb below field average
- Deep Sleep (hrs_55484569) | 3yo G | 132lb | OR 64 | draw 3 | jockey Christian Howarth(3) | trainer James Owen (14d 7/41) | headgear - | last run 17 days | form 085311 | MARKET 28.1% | 09:00 median 3.25 | Matchbook 3.45
    comment: Deep Sleep arrives in cracking heart, a winner last time out and again two starts back, and he's fresh enough after 17 days; he has run over today's trip and going before.
    DATA: model 31.8% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 23 Oct Wolverhampton (AW) Flat 9.5f Standard 3/10 fig 59; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 1/12 fig 62; 27 Nov Southwell (AW) Flat 12f Standard 1/13 fig 70
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Double Indian (hrs_64036756) | 4yo C | 136lb | OR 64 | draw 2 | jockey Charles Bishop | trainer Ian Williams (14d 2/22) | headgear - | last run 118 days | form 9780 | MARKET 6.0% | 09:00 median 15.00 | Matchbook 16.50
    comment: The big risk is form of unplaced, eighth, seventh and ninth in his last four, plus 118 days off.
    DATA: model 3.1% | style Held up (led 3% of runs) | runs in data 5 | last 3: 7 Jul Tramore Flat 12f Good 7/10; 14 Jul Killarney Flat 14.2f Good 8/12; 18 Aug Roscommon Flat 12.2f Good To Yielding 13/16
    DATA against: Poor recent finishing positions; Returns from a 118-day break

## 8:30 Wolverhampton (AW) | race_id rac_32307565277 | Make The Move To Midnite Handicap Stakes
Flat | Class 5 | 2m120y | going Standard | AW | 9 runners | rating band 0-70 | age 3yo+
DATA pace: Lone leader - Percy Jones is the only habitual front-runner and may be allowed an easy lead.
- Free World (hrs_46881380) | 5yo G | 139lb | OR 66 | draw 8 | jockey Marco Ghiani | trainer Micky Hammond & Becky Smith (14d 2/17) | headgear t | last run 10 days | form 414823 | MARKET 19.8% | 09:00 median 4.50 | Matchbook 4.60 | CHECK (skip line 4.27)
    comment: Free World is in decent heart with a third last time out and a second the run before, and he's back quickly after ten days, though his only win in the last six came five starts back.
    DATA: model 19.8% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 11 Sep Chester Flat 15.9f Good To Soft 8/12; 5 Oct Pontefract Flat 18f Good 2/6; 4 Dec Newcastle (AW) Flat 16.5f Standard 3/10 fig 63
    DATA for: Good recent finishing positions
- Crackergee (hrs_46384100) | 4yo G | 140lb | OR 67 | draw 1 | jockey George Wood | trainer James Owen (14d 7/41) | headgear - | last run 77 days | form 441555 | MARKET 17.7% | 09:00 median 4.50 | Matchbook 5.60
    comment: The main risk is a 77-day absence, with 140 lb to carry.
    DATA: model 10.0% | style Held up (led 3% of runs) | runs in data 6 | last 3: 13 Jul Lingfield Flat 13f Standard 5/9; 28 Aug Ffos Las Flat 11.9f Good To Soft 5/5; 28 Sep Brighton Flat 11.9f Good To Firm 5/7
    DATA for: Official rating 67, 5 lb above field average
    DATA against: Carries 6 lb more than average
- Fram Castle (hrs_38089177) | 5yo G | 135lb | OR 62 | draw 9 | jockey Alexandra Egan(5) | trainer Michael Wigham (14d 0/6) | headgear v | last run 12 days | form V24128 | MARKET 12.2% | 09:00 median 7.00 | Matchbook 7.80
    DATA: model 13.9% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 29 Oct Southwell (AW) Flat 14f Standard 1/12 fig 59; 7 Nov Southwell (AW) Flat 16.5f Standard 2/10 fig 61; 2 Dec Southwell (AW) Flat 14f Standard 8/9 fig 53
    DATA for: Good recent finishing positions
- Naval Command (hrs_45192602) | 4yo G | 139lb | OR 66 | draw 2 | jockey Kaiya Fraser | trainer Rebecca Menzies (14d 2/21) | headgear tp | last run 10 days | form 955846 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 9.80
    comment: Fit after just ten days off, Naval Command has run over today's trip and going before, and a fourth two starts back is his best recent finish.
    DATA: model 14.2% | style Held up (led 5% of runs) | runs in data 8 | last 3: 5 Nov Southwell (AW) Flat 12f Standard 8/9 fig 53; 21 Nov Newcastle (AW) Flat 12.5f Standard 4/9 fig 67; 4 Dec Newcastle (AW) Flat 16.5f Standard 6/10 fig 63
    DATA for: Best recent form figure 67, 6 lb above field average
- Fleurman (hrs_20663391) | 8yo G | 139lb | OR 66 | draw 7 | jockey Dylan Hogan | trainer Patrick Morris (14d 4/18) | headgear p | last run 10 days | form 513554 | MARKET 9.4% | 09:00 median 9.50 | Matchbook 10.00
    comment: Fleurman is fit after just ten days off and has run over today's trip and on this going, having won five starts back and finished a third four runs ago. The risk is a lack of recent wins, with a fourth last time out the best of his last three efforts, and 139 lb is a hefty burden.
    DATA: model 12.0% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 21 May Haydock Flat 16.2f Soft 5/6; 10 Jun Kempton Flat 16f Standard To Slow 5/8; 4 Dec Newcastle (AW) Flat 16.5f Standard 4/10 fig 63
    DATA for: Trainer 22% wins (4/18), last 14 days; Has won at this trip or further
- Percy Jones (hrs_26849354) | 7yo G | 138lb | OR 65 | draw 3 | jockey Luke Morris | trainer Mark Loughnane (14d 3/21) | headgear /bes | last run 20 days | form 233637 | MARKET 9.1% | 09:00 median 9.25 | Matchbook 10.50
    comment: The risk is a seventh last time out and still yet to win, carrying 138 lb.
    DATA: model 6.9% | style Leader (led 29% of runs) | runs in data 11 | last 3: 13 Oct Wolverhampton Flat 14f Standard 6/7; 2 Nov Wolverhampton (AW) Flat 14f Standard 3/9 fig 69; 24 Nov Lingfield (AW) Flat 16f Standard 7/7 fig 58
    DATA for: Best recent form figure 69, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Pace: may get an uncontested lead
- Storm On Jura (hrs_42452067) | 4yo F | 127lb | OR 54 | draw 4 | jockey Lauren Young(5) | trainer Jim Goldie (14d 0/15) | headgear - | last run 17 days | form 822153 | MARKET 8.4% | 09:00 median 8.50 | Matchbook 13.50
    comment: In her favour, she was third last time out just 17 days ago and has run over today's trip and going.
    DATA: model 9.9% | style Held up (led 5% of runs) | runs in data 13 | last 3: 12 Oct Musselburgh Flat 16f Good To Soft 1/8; 4 Nov Musselburgh Flat 16f Soft 5/11 fig 45; 27 Nov Southwell (AW) Flat 16.5f Standard 3/13 fig 56
    DATA for: Last-run finishing speed +5.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 56, 5 lb below field average; Official rating 54, 8 lb below field average; Trainer 0 wins from 15 runs, last 14 days
- Sun Lord (hrs_63586355) | 3yo G | 130lb | OR 62 | draw 5 | jockey Jack Garritty | trainer Mark Walford (14d 3/21) | headgear h (1st time) | last run 70 days | form 38787 | MARKET 7.7% | 09:00 median 11.00 | Matchbook 13.00
    comment: Sun Lord is hard to fancy, finishing seventh, eighth, seventh and eighth in his last four after a third five starts back, and he returns from 70 days off carrying 130 lb.
    DATA: model 7.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 9 Jun Carlisle Flat 9f Good To Soft 7/12; 27 Jul Southwell Flat 11.1f Standard 8/14; 5 Oct Wolverhampton Flat 12.2f Standard 7/11
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions
- Galahad Threepwood (hrs_21343007) | 9yo G | 122lb | OR 49 | draw 6 | jockey Greg Fairley | trainer Ewan Whillans (14d 0/11) | headgear p | last run 40 days | form 786222 | MARKET 6.1% | 09:00 median 12.00 | Matchbook 20.00
    comment: Galahad Threepwood has been second in each of his last three outings and has run over today's trip and going, yet he is still yet to win in his last six starts, and 40 days off the track adds some doubt.
    DATA: model 6.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 22 Sep Southwell Flat 16.5f Standard 2/9; 12 Oct Musselburgh Flat 16f Good To Soft 2/8; 4 Nov Musselburgh Flat 16f Soft 2/11 fig 51
    DATA for: Good recent finishing positions; Carries 12 lb less than average
    DATA against: Best recent form figure 51, 10 lb below field average; Official rating 49, 13 lb below field average; Trainer 0 wins from 11 runs, last 14 days; Aged 9, older than most of this field
