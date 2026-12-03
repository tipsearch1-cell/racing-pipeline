# Card review packet: Chelmsford (AW), 2026-12-03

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
{"meeting": "chelmsford_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 4:45 Chelmsford (AW) | race_id rac_32306370148 | Midnite A Next Generation Betting App Apprentice Handicap Stakes
Flat | Class 5 | 0m6f0y | going Standard | AW | 6 runners | rating band 0-75 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Intervention (hrs_20260646) | 9yo G | 128lb | OR 65 | draw 2 | jockey Ashley Lewis | trainer Michael Appleby (14d 4/27) | headgear p | last run 17 days | form 030127 | MARKET 37.7% | 09:00 median 2.41 | Matchbook 2.46
    comment: Intervention can bounce back from a seventh last time out, having finished second two starts back and won three starts back, and he has run over today's trip and going. Seventeen days since his last run is fine; the risk is that flop.
    DATA: model 32.2% | style Midfield (led 4% of runs) | runs in data 20 | last 3: 23 Oct Wolverhampton (AW) Flat 6f Standard 1/7 fig 61; 2 Nov Chelmsford (AW) Flat 7f Standard 2/13 fig 73; 16 Nov Wolverhampton (AW) Flat 7f Standard 7/11 fig 68
    DATA for: Best recent form figure 73, 8 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Official rating 65, 5 lb below field average; Aged 9, older than most of this field
- Come On Over (hrs_53294451) | 3yo G | 138lb | OR 75 | draw 5 | jockey Conor Whiteley(3) | trainer David O'Meara (14d 3/12) | headgear v | last run 14 days | form 222268 | MARKET 27.1% | 09:00 median 3.25 | Matchbook 3.50
    comment: Come On Over is yet to win in recent form but has finished second in four of his last six starts, and he has run over today's trip and going before.
    DATA: model 27.3% | style Prominent (led 29% of runs) | runs in data 15 | last 3: 26 Sep Southwell Flat 6.1f Standard 2/13; 22 Oct Southwell (AW) Flat 6f Standard 6/9 fig 73; 19 Nov Newcastle (AW) Flat 5f Standard 8/14 fig 70
    DATA for: Best recent form figure 73, 8 lb above field average; Trainer 25% wins (3/12), last 14 days; Has won at this trip or further
- Merrimack (hrs_35714406) | 5yo G | 134lb | OR 71 | draw 1 | jockey Chloe Lyons(7) | trainer Stuart Williams (14d 0/11) | headgear t | last run 59 days | form 314467 | MARKET 15.2% | 09:00 median 6.00 | Matchbook 6.20
    comment: Merrimack has slipped to a seventh last time out and a sixth before that, and after 59 days off he's hard to fancy under 134 lb from stall one. On the plus side, he has run over today's trip and going, and was a winner five starts back.
    DATA: model 11.8% | style Prominent (led 29% of runs) | runs in data 15 | last 3: 24 Aug Brighton Flat 5.3f Good To Firm 4/6; 11 Sep Sandown Flat 5f Good To Soft 6/9; 5 Oct Kempton Flat 6f Standard To Slow 7/9
    DATA against: Trainer 0 wins from 11 runs, last 14 days
- King of Chaos (hrs_53081448) | 3yo G | 134lb | OR 71 | draw 6 | jockey Jake J. Slawson(7) | trainer Dylan Cunha (14d 4/21) | headgear - | last run 31 days | form 170907 | MARKET 7.2% | 09:00 median 10.00 | Matchbook 16.50
    comment: The risk is form, though: he's finished seventh, unplaced, ninth, unplaced and seventh since a win six starts back.
    DATA: model 8.9% | style Held up (led 4% of runs) | runs in data 18 | last 3: 16 Sep Yarmouth Flat 6f Good To Soft 9/12; 7 Oct Kempton Flat 6f Standard To Slow 11/11; 2 Nov Wolverhampton (AW) Flat 7f Standard 7/9 fig 63
    DATA for: Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Sapphire Steps (hrs_52709531) | 3yo F | 136lb | OR 73 | draw 4 | jockey Ryan Kavanagh | trainer David Evans (14d 0/14) | headgear - | last run 57 days | form 584069 | MARKET 6.9% | 09:00 median 13.00 | Matchbook 13.50
    DATA: model 9.9% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 10 Jul Ascot Flat 6f Good To Firm 11/11; 4 Sep Ascot Flat 7f Good 6/8; 7 Oct Nottingham Flat 10.2f Good To Soft 9/10
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Poor recent finishing positions
- Dawn Romance (hrs_52897208) | 3yo F | 130lb | OR 67 | draw 3 | jockey Jack Callan | trainer John Butler (14d 5/20) | headgear - | last run 29 days | form -60706 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 18.00
    comment: Winless in her last five, with a sixth last time out, a seventh three starts back and an unplaced run in between, Dawn Romance is hard to fancy at 130 lb from draw 3.
    DATA: model 10.0% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 9 Jul Leopardstown Flat 7.2f Good 7/10; 9 Sep Cork Flat 6f Good 20/22; 4 Nov Kempton (AW) Flat 6f Standard / Slow 6/7 fig 51
    DATA for: Trainer 25% wins (5/20), last 14 days
    DATA against: Best recent form figure 51, 14 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 5:15 Chelmsford (AW) | race_id rac_32306372085 | All-Weather Championship Is Back EBF "Confined" Fillies' Restricted Novice Stakes (Horses In Bands B, C And D With No More Than Three Runs) (GBB Race)
Flat | Class 4 | 0m6f0y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Hell of An Angel (hrs_17394796986) | 2yo F | 122lb | OR - | draw 2 | jockey Marco Ghiani | trainer T. J. Kent (14d 0/9) | headgear - | last run 31 days | form 3 | MARKET 37.6% | 09:00 median 2.25 | Matchbook 2.46
    DATA: model 12.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Nov Chelmsford (AW) Flat 6f Standard 3/12 fig 61
    DATA for: Best recent form figure 61, 12 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Celestial Fire (hrs_65005213) | 2yo F | 135lb | OR 74 | draw 3 | jockey Luke Morris | trainer Archie Watson (14d 0/3) | headgear - | last run 28 days | form 31 | MARKET 27.2% | 09:00 median 3.25 | Matchbook 3.30
    DATA: model 37.5% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 25 May Redcar Flat 5f Good To Firm 3/7; 5 Nov Southwell (AW) Flat 6f Standard 1/11 fig 61
    DATA for: Best recent form figure 61, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Moulton Queen (hrs_17394436108) | 2yo F | 128lb | OR - | draw 4 | jockey David Egan | trainer Tom Clover (14d 0/5) | headgear - | last run 28 days | form 5 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 6.00
    DATA: model 14.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Nov Southwell (AW) Flat 6f Standard 5/11 fig 53
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Langdale Lass (hrs_7000000364) | 2yo F | 122lb | OR - | draw 5 | jockey Callum Shepherd | trainer David Simcock (14d 3/16) | headgear - | last run 121 days | form 26 | MARKET 6.0% | 09:00 median 11.00 | Matchbook 20.00
    DATA: model 9.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 15 Jul Lingfield Flat 6f Good To Firm 2/7; 4 Aug Lingfield Flat 7f Standard 6/10
    DATA against: Returns from a 121-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Annie Hall (hrs_17394741707) | 2yo F | 128lb | OR - | draw 9 | jockey Hector Crouch | trainer Oliver Cole (14d 0/7) | headgear - | last run 8 days | form 68 | MARKET 4.6% | 09:00 median 15.00 | Matchbook 27.00
    DATA: model 6.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 7 Nov Southwell (AW) Flat 6f Standard 6/13 fig 47; 25 Nov Kempton (AW) Flat 7f Standard / Slow 8/9 fig 52
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Ruby Punch (hrs_17395455119) | 2yo F | 128lb | OR - | draw 7 | jockey Jason Watson | trainer Andrew Balding (14d 5/32) | headgear - | last run 17 days | form 0 | MARKET 3.9% | 09:00 median 17.00 | Matchbook 32.00
    DATA: model 5.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 16 Nov Wolverhampton (AW) Flat 6f Standard 12/13 fig 45
    DATA against: Best recent form figure 45, 4 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Candy Is Dandy (hrs_17394048112) | 2yo F | 122lb | OR - | draw 1 | jockey William Carson | trainer Lemos De Souza (14d 1/4) | headgear - | last run 28 days | form 76 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 60.00
    DATA: model 2.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Oct Newmarket Flat 7f Good To Soft 7/8 fig 0; 5 Nov Southwell (AW) Flat 6f Standard 6/11 fig 46
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Mehara (hrs_17396403206) | 2yo F | 125lb | OR - | draw 8 | jockey Jack Callan | trainer Joseph Parr (14d 0/4) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 6.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Pull And Prey (hrs_17395454076) | 2yo F | 125lb | OR - | draw 6 | jockey Warren Fentiman(3) | trainer Lemos De Souza (14d 1/4) | headgear - | last run 15 days | form 0 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 210.00
    DATA: model 5.3% | style Unknown | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 11/12 fig 27
    DATA against: Best recent form figure 27, 22 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 5:45 Chelmsford (AW) | race_id rac_32306374022 | AW Trials Day - Lingfield 2nd Jan 2027 Nursery Handicap Stakes
Flat | Class 6 | 0m7f0y | going Standard | AW | 11 runners | rating band 0-65 | age 2yo
DATA pace: Lone leader - Angel Ang is the only habitual front-runner and may be allowed an easy lead.
- Zambezi Shark (hrs_65610356) | 2yo C | 133lb | OR 63 | draw 10 | jockey Marco Ghiani | trainer Stuart Williams (14d 0/11) | headgear - | last run 13 days | form 50802 | MARKET 29.1% | 09:00 median 2.88 | Matchbook 3.15
    comment: Yet to win in his last five starts, though, and 133 lb from stall 10 is the main risk.
    DATA: model 7.6% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 27 Jul Southwell Flat 7.1f Standard 8/12; 21 Oct Newmarket Flat 7f Soft 11/13 fig 55; 20 Nov Wolverhampton (AW) Flat 7f Standard 2/11 fig 60
    DATA for: Best recent form figure 60, 4 lb above field average; Official rating 63, 6 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 6 lb more than average
- Casablanca Dream (hrs_7000002121) | 2yo F | 129lb | OR 59 | draw 11 | jockey David Egan | trainer Marco Botti (14d 3/13) | headgear - | last run 8 days | form 655332 | MARKET 15.5% | 09:00 median 5.50 | Matchbook 5.90
    comment: Casablanca Dream arrives in good heart, second last time out and third in the two runs before, and she has run over today's trip and going before, back quickly after eight days.
    DATA: model 32.6% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 17 Sep Yarmouth Flat 8f Good 3/10; 8 Oct Southwell Flat 8.1f Standard 3/12; 25 Nov Kempton (AW) Flat 8f Standard / Slow 2/14 fig 62
    DATA for: Best recent form figure 62, 6 lb above field average; Trainer 23% wins (3/13), last 14 days; Good recent finishing positions
- Solar Mission (hrs_17391389505) | 2yo G | 127lb | OR 57 | draw 5 | jockey William Cox | trainer Georgina Nicholls (14d 2/6) | headgear - | last run 7 days | form 08602 | MARKET 15.4% | 09:00 median 5.00 | Matchbook 6.40
    comment: Solar Mission bounced back with a second last time out after a string of modest finishes, and he's quick back after seven days with experience of today's trip and going, but he's yet to win in his last five starts and carries 127 lb from draw 5.
    DATA: model 8.4% | style Held up (led 4% of runs) | runs in data 5 | last 3: 21 Sep Wolverhampton Flat 7.2f Standard 6/11; 8 Oct Southwell Flat 8.1f Standard 10/12; 26 Nov Chelmsford (AW) Flat 6f Standard 2/7 fig 59
    DATA for: Trainer 33% wins (2/6), last 14 days
- Invincible Isaac (hrs_63034083) | 2yo G | 135lb | OR 65 | draw 6 | jockey Warren Fentiman(3) | trainer Lemos De Souza (14d 1/4) | headgear v | last run 31 days | form 561343 | MARKET 13.4% | 09:00 median 6.00 | Matchbook 7.20
    comment: Invincible Isaac arrives in solid shape, third last time out, a fourth two starts back, and a winner four starts back, having run over today's trip and going before.
    DATA: model 18.0% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 17 Aug Wolverhampton Flat 6.1f Standard 3/8; 9 Oct Kempton Flat 6f Standard To Slow 4/10; 2 Nov Chelmsford (AW) Flat 6f Standard 3/9 fig 65
    DATA for: Best recent form figure 65, 10 lb above field average; Official rating 65, 8 lb above field average; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Nascent Star (hrs_65549932) | 2yo G | 134lb | OR 64 | draw 9 | jockey Jack Callan | trainer Hugo Palmer (14d 1/8) | headgear p | last run 27 days | form 294360 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.00
    comment: The main risk is that he has been unplaced last time out and remains winless in his last six.
    DATA: model 14.9% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 30 Sep Kempton Flat 7f Standard To Slow 3/13; 19 Oct Bath Flat 8f Good To Soft 6/13 fig 65; 6 Nov Newcastle (AW) Flat 7f Standard 11/11 fig 43
    DATA for: Best recent form figure 65, 10 lb above field average; Official rating 64, 7 lb above field average
    DATA against: Last-run finishing speed -4.7% vs that field (faded); Carries 7 lb more than average
- Blue Vixen (hrs_17390451848) | 2yo F | 125lb | OR 55 | draw 1 | jockey Luke Morris | trainer Alan King (14d 2/20) | headgear h | last run 52 days | form 787 | MARKET 4.3% | 09:00 median 19.00 | Matchbook 23.00
    comment: Blue Vixen is winless in her last three, finishing seventh, eighth and seventh, and a 52-day break does little to ease concerns.
    DATA: model 4.0% | style Held up (led 8% of runs) | runs in data 3 | last 3: 10 Aug Kempton Flat 7f Standard To Slow 7/12; 8 Sep Leicester Flat 7f Good To Soft 8/8; 12 Oct Kempton Flat 8f Standard To Slow 7/10
    DATA against: Poor recent finishing positions
- One In A Millz (hrs_64590554) | 2yo G | 118lb | OR 48 | draw 4 | jockey Jack Doughty | trainer Dr Richard Newland (14d 2/19) | headgear p (1st time) | last run 152 days | form 073 | MARKET 3.7% | 09:00 median 24.00 | Matchbook 26.00
    comment: Third last time out, One In A Millz has some encouragement, and he has run over today's trip, but he is yet to win in recent starts and returns after 152 days off.
    DATA: model 1.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 23 May Windsor Flat 6.1f Good To Firm 12/12; 11 Jun Nottingham Flat 5f Soft 7/9; 4 Jul Nottingham Flat 5f Good To Firm 3/5
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Official rating 48, 9 lb below field average; Returns from a 152-day break
- There Goes My Hero (hrs_66432219) | 2yo G | 119lb | OR 49 | draw 3 | jockey Josephine Gordon | trainer Keiran Burke (14d 0/3) | headgear - | last run 71 days | form 076 | MARKET 3.6% | 09:00 median 15.00 | Matchbook 44.00
    comment: Winless in his last three, There Goes My Hero was sixth last time out, and a seventh two starts back, and returns after 71 days off.
    DATA: model 1.0% | style Held up (led 8% of runs) | runs in data 3 | last 3: 6 Jul Lingfield Flat 7f Standard 10/10; 3 Sep Salisbury Flat 8f Good To Soft 7/7; 23 Sep Kempton Flat 8f Standard To Slow 6/9
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 49, 8 lb below field average; Poor recent finishing positions
- Angel Ang (hrs_65710848) | 2yo G | 134lb | OR 64 | draw 2 | jockey Ryan Kavanagh(3) | trainer David Evans (14d 0/14) | headgear - | last run 17 days | form 104588 | MARKET 3.3% | 09:00 median 26.00 | Matchbook 30.00
    DATA: model 6.4% | style Prominent (led 43% of runs) | runs in data 6 | last 3: 17 Aug Wolverhampton Flat 6.1f Standard 5/8; 19 Oct Bath Flat 5f Good To Soft 8/9 fig 56; 16 Nov Wolverhampton (AW) Flat 6f Standard 8/9 fig 53
    DATA for: Official rating 64, 7 lb above field average
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Trainer 0 wins from 14 runs, last 14 days; Carries 7 lb more than average
- Pirates Paradise (hrs_17389867768) | 2yo G | 125lb | OR 55 | draw 8 | jockey Callum Shepherd | trainer George Scott (14d 0/3) | headgear b | last run 35 days | form 5777 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 36.00
    comment: Pirates Paradise has finished seventh in each of his last three, and a fifth four starts back, so he is winless in recent starts despite having run over today's trip and going.
    DATA: model 3.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 22 Aug Lingfield Flat 7f Standard 7/12; 10 Sep Lingfield Flat 6f Standard 7/10; 29 Oct Bath Flat 8f Soft 7/7 fig 38
    DATA against: Best recent form figure 38, 18 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Last-run finishing speed -2.9% vs that field (faded); Poor recent finishing positions
- Reviens Demain (hrs_17390111830) | 2yo F | 119lb | OR 49 | draw 7 | jockey Olivia Tubb(5) | trainer Jonathan Portman (14d 1/10) | headgear - | last run 49 days | form 879 | MARKET 2.1% | 09:00 median 31.50 | Matchbook 60.00
    comment: Reviens Demain is winless in her last three, finishing ninth last time out, a seventh two starts back and an eighth three runs ago, and she returns after 49 days off.
    DATA: model 2.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Aug Lingfield Flat 7f Standard 8/9; 21 Sep Wolverhampton Flat 7.2f Standard 7/11; 15 Oct Brighton Flat 7f Good 9/12 fig 39
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 39, 16 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Official rating 49, 8 lb below field average; Poor recent finishing positions

## 6:15 Chelmsford (AW) | race_id rac_32306375959 | British Stallion Studs EBF Fillies' Novice Stakes (GBB Race)
Flat | Class 2 | 1m0f0y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Noble Light (hrs_17394902329) | 2yo F | 128lb | OR - | draw 3 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/21) | headgear - | last run 13 days | form 62 | MARKET 39.3% | 09:00 median 2.10 | Matchbook 2.50
    DATA: model 18.8% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 4 Nov Kempton (AW) Flat 8f Standard / Slow 6/13 fig 59; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 2/11 fig 56
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- La Conquista (hrs_17394191003) | 2yo F | 128lb | OR - | draw 9 | jockey Hector Crouch | trainer Ralph Beckett (14d 3/12) | headgear - | last run 33 days | form 4 | MARKET 30.7% | 09:00 median 2.88 | Matchbook 3.00
    DATA: model 25.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 31 Oct Newmarket Flat 7f Good To Soft 4/11 fig 67
    DATA for: Best recent form figure 67, 9 lb above field average; Trainer 25% wins (3/12), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Almanueva (hrs_17394017865) | 2yo F | 128lb | OR - | draw 8 | jockey Jason Watson | trainer Andrew Balding (14d 5/32) | headgear - | last run 29 days | form 5 | MARKET 11.0% | 09:00 median 7.50 | Matchbook 9.00
    DATA: model 9.7% | style Unknown | runs in data 1 | last 3: 4 Nov Kempton (AW) Flat 8f Standard / Slow 5/13 fig 64
    DATA for: Best recent form figure 64, 6 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lydia Touchett (hrs_17396404249) | 2yo F | 128lb | OR - | draw 4 | jockey Callum Shepherd | trainer Simon Crisford (14d 5/15) | headgear - | last run - days | form - | MARKET 5.4% | 09:00 median 15.00 | Matchbook 19.00
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 33% wins (5/15), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Selvage (hrs_17391990273) | 2yo F | 128lb | OR - | draw 7 | jockey Lewis Edmunds | trainer Harry Charlton (14d 0/8) | headgear - | last run 64 days | form 8 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 22.00
    DATA: model 9.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 30 Sep Kempton Flat 8f Standard To Slow 8/11
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Heather Way (hrs_17394556053) | 2yo F | 128lb | OR - | draw 5 | jockey Harry Davies | trainer William Haggas (14d 4/25) | headgear - | last run 33 days | form 9 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 26.00
    DATA: model 5.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 31 Oct Newmarket Flat 7f Good To Soft 9/11 fig 53
    DATA against: Best recent form figure 53, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sea of Harmony (hrs_17396405292) | 2yo F | 128lb | OR - | draw 1 | jockey Marco Ghiani | trainer Ismail Mohammed & Jose Santos (14d 2/5) | headgear - | last run - days | form - | MARKET 2.4% | 09:00 median 41.00 | Matchbook 44.00
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 40% wins (2/5), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Banner Babe (hrs_17392255195) | 2yo F | 128lb | OR - | draw 6 | jockey Jack Callan | trainer George Boughey (14d 6/26) | headgear - | last run 10 days | form 8 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 75.00
    DATA: model 9.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Nov Newcastle (AW) Flat 7f Standard 8/9 fig 64
    DATA for: Best recent form figure 64, 6 lb above field average; Trainer 23% wins (6/26), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Velora (hrs_17393494279) | 2yo F | 128lb | OR - | draw 2 | jockey Luke Morris | trainer Sir Mark Prescott Bt (14d 0/4) | headgear - | last run 13 days | form 79 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 260.00
    DATA: model 4.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 13 Oct Leicester Flat 8.2f Good To Soft 7/7; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 9/11 fig 43
    DATA against: Best recent form figure 43, 15 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 6:45 Chelmsford (AW) | race_id rac_32306377896 | Midnite Built Different Handicap Stakes
Flat | Class 4 | 0m5f0y | going Standard | AW | 5 runners | rating band 0-85 | age 3yo+
DATA pace: Lone leader - Startling is the only habitual front-runner and may be allowed an easy lead.
- Baldomero (hrs_22897546) | 8yo G | 131lb | OR 80 | draw 1 | jockey Conor Whiteley(5) | trainer Michael Appleby (14d 4/27) | headgear v | last run 5 days | form 442562 | MARKET 31.6% | 09:00 median 2.88 | Matchbook 2.98
    comment: The risk is that he is yet to win in his last six, with a sixth and a fifth in that spell.
    DATA: model 21.6% | style Prominent (led 3% of runs) | runs in data 15 | last 3: 17 Oct Catterick Flat 6f Good 5/10 fig 83; 21 Nov Lingfield (AW) Flat 6f Standard 6/11 fig 75; 28 Nov Southwell (AW) Flat 5f Standard 2/6 fig 83
    DATA against: Aged 8, older than most of this field
- Elara May (hrs_52742165) | 3yo F | 134lb | OR 83 | draw 4 | jockey Hector Crouch | trainer Philip McBride (14d 0/4) | headgear - | last run 68 days | form -84233 | MARKET 23.8% | 09:00 median 3.75 | Matchbook 4.00
    comment: Elara May has been placed in three of her last four, a third last time out, another third two starts back and a second three starts back, and she has run over today's trip and going before. Yet to win in her last five, the 68-day break is the main risk.
    DATA: model 21.3% | style Held up (led 4% of runs) | runs in data 5 | last 3: 30 Aug Yarmouth Flat 5.2f Good To Soft 2/4; 5 Sep Haydock Flat 5f Soft 3/9; 26 Sep Haydock Flat 5f Heavy 3/10
    DATA for: Good recent finishing positions
- Tan Rapido (hrs_35459018) | 5yo G | 132lb | OR 81 | draw 2 | jockey Paddy Bradley | trainer Charlie Fellowes (14d 2/10) | headgear - | last run 12 days | form 881237 | MARKET 21.4% | 09:00 median 3.75 | Matchbook 4.90
    comment: Tan Rapido makes appeal with a third two starts back and a second three starts back, a winner four runs ago, and he's fit after 12 days, having run over today's trip and going before. The main risk is a seventh last time out, and he carries 132 lb from draw 2.
    DATA: model 22.2% | style Held up (led 4% of runs) | runs in data 7 | last 3: 3 Nov Wolverhampton (AW) Flat 6f Standard 2/12 fig 82; 16 Nov Wolverhampton (AW) Flat 5f Standard 3/11 fig 79; 21 Nov Lingfield (AW) Flat 6f Standard 7/11 fig 74
    DATA for: Trainer 20% wins (2/10), last 14 days; Has won at this trip or further; Good recent finishing positions
- Michaela's Boy (hrs_29608880) | 6yo G | 135lb | OR 84 | draw 3 | jockey Luke Morris | trainer Robert Cowell (14d 1/8) | headgear p | last run 34 days | form 184523 | MARKET 12.1% | 09:00 median 7.50 | Matchbook 8.00
    comment: Third last time out and a second two starts back, Michaela's Boy arrives in sound recent form after 34 days off, and he has run over today's trip and going before.
    DATA: model 16.1% | style Midfield (led 5% of runs) | runs in data 11 | last 3: 12 Sep Lingfield Flat 5f Standard 5/10; 26 Sep Southwell Flat 5f Standard 2/9; 30 Oct Newcastle (AW) Flat 5f Standard 3/12 fig 92
    DATA for: Best recent form figure 92, 7 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Startling (hrs_41014057) | 4yo F | 129lb | OR 78 | draw 6 | jockey Jason Watson | trainer John Wainwright (14d 1/3) | headgear b | last run 14 days | form 110813 | MARKET 11.1% | 09:00 median 8.00 | Matchbook 8.80
    comment: Startling has three wins in her last six starts, including a winner two starts back before a third last time out, so the form reads better than the numbers suggest.
    DATA: model 18.7% | style Leader (led 54% of runs) | runs in data 13 | last 3: 19 Oct Pontefract Flat 5f Heavy 8/9 fig 52; 2 Nov Chelmsford (AW) Flat 5f Standard 1/7 fig 82; 19 Nov Lingfield (AW) Flat 6f Standard 3/5 fig 73
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead

## 7:15 Chelmsford (AW) | race_id rac_32306379833 | AWC Season 14 Has Begun Handicap Stakes
Flat | Class 4 | 0m7f0y | going Standard | AW | 10 runners | rating band 0-85 | age 3yo+
DATA pace: Even - Two likely leaders (Tina's Indian, Lexington Jet). A fair, even gallop is most likely.
- Dapper Guest (hrs_41814759) | 4yo G | 137lb | OR 87 | draw 3 | jockey David Egan | trainer George Margarson (14d 0/2) | headgear p | last run 35 days | form 311004 | MARKET 19.8% | 09:00 median 4.00 | Matchbook 4.80 | CHECK (skip line 3.80)
    comment: Dapper Guest won two of his last six, taking successive runs four and five starts back, and was a fourth last time out; he has run over today's trip and going before.
    DATA: model 10.2% | style Held up (led 4% of runs) | runs in data 13 | last 3: 26 Sep Newmarket Flat 7f Good To Firm 11/12; 13 Oct Leicester Flat 7f Good To Soft 14/17; 29 Oct Southwell (AW) Flat 7f Standard 4/14 fig 88
    DATA for: Best recent form figure 88, 20 lb above field average; Official rating 87, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average
- Stellar Vision (hrs_58251522) | 3yo G | 121lb | OR 71 | draw 4 | jockey Marco Ghiani | trainer Stuart Williams (14d 0/11) | headgear ht | last run 33 days | form 300680 | MARKET 15.0% | 09:00 median 5.70 | Matchbook 6.00
    comment: Winless in his last six, Stellar Vision was unplaced last time out and has had 33 days off since, with a sixth three starts back his best finish since a third six starts back.
    DATA: model 6.3% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 14 Aug Epsom Downs Flat 6f Good To Firm 6/8; 16 Sep Yarmouth Flat 6f Good To Soft 8/12; 31 Oct Newmarket Flat 7f Good To Soft 10/16 fig 60
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 60, 8 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 71, 7 lb below field average; Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions
- Lexington Jet (hrs_40919102) | 4yo G | 130lb | OR 80 | draw 5 | jockey Hector Crouch | trainer David Loughnane (14d 4/16) | headgear b | last run 90 days | form 160970 | MARKET 12.8% | 09:00 median 6.50 | Matchbook 7.40
    comment: Lexington Jet has run over today's trip and going, but he's been well beaten in his last few outings, with a seventh two starts back and a ninth three starts back, and returns after 90 days off.
    DATA: model 3.7% | style Leader (led 29% of runs) | runs in data 11 | last 3: 11 Jul Chester Flat 7.6f Good 9/9; 25 Jul Chester Flat 10.3f Good 7/7; 4 Sep Kempton Flat 7f Standard To Slow 12/13
    DATA for: Trainer 25% wins (4/16), last 14 days; Has won at this trip or further
    DATA against: Poor recent finishing positions; Returns from a 90-day break
- Commander of Life (hrs_35625674) | 5yo G | 127lb | OR 77 | draw 2 | jockey Lewis Edmunds | trainer Jessica Macey (14d 0/0) | headgear - | last run 31 days | form 421803 | MARKET 12.2% | 09:00 median 7.00 | Matchbook 7.40
    comment: The main risk is patchy form, with an eighth three starts back in the mix.
    DATA: model 8.8% | style Prominent (led 5% of runs) | runs in data 15 | last 3: 7 Sep Wolverhampton Flat 8.6f Standard 8/12; 9 Oct Newmarket Flat 7f Good To Soft 10/11; 2 Nov Wolverhampton (AW) Flat 7f Standard 3/7 fig 72
    DATA for: Best recent form figure 72, 4 lb above field average; Has won at this trip or further
- Tina's Indian (hrs_40745978) | 5yo G | 135lb | OR 85 | draw 7 | jockey Neil Callan | trainer Brian Toomey (14d 0/2) | headgear b (1st time) | last run 26 days | form 043040 | MARKET 12.0% | 09:00 median 7.00 | Matchbook 7.80
    DATA: model 16.0% | style Prominent (led 54% of runs) | runs in data 7 | last 3: 16 Aug Southwell Flat 7.1f Standard 13/13; 16 Oct Haydock Flat 8f Heavy 4/10 fig 71; 7 Nov Doncaster Flat 6f Good To Soft 10/22 fig 86
    DATA for: Best recent form figure 86, 18 lb above field average; Official rating 85, 7 lb above field average; First-time headgear
    DATA against: Carries 7 lb more than average
- Missmisfortune (hrs_17391594976) | 4yo F | 130lb | OR 80 | draw 1 | jockey Kieren Fox | trainer Charlie Pike (14d 0/9) | headgear h | last run 28 days | form 3541 | MARKET 11.6% | 09:00 median 5.50 | Matchbook 10.50
    comment: Won last time out and has run over today's trip and going, but she's a fourth two starts back and a fifth three starts back behind that, and 130 lb off an official 80 looks a big ask.
    DATA: model 22.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 29 Sep Wolverhampton Flat 7.2f Standard 5/10; 13 Oct Wolverhampton Flat 7.2f Standard 4/9; 5 Nov Chelmsford (AW) Flat 7f Standard 1/5 fig 62
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 62, 6 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days
- Bell Shot (hrs_25263273) | 7yo G | 130lb | OR 80 | draw 6 | jockey Robert Havlin | trainer Michael Appleby (14d 4/27) | headgear p | last run 15 days | form 420270 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 14.00
    comment: The risk is an unplaced latest run and a seventh before it.
    DATA: model 14.8% | style Unknown | runs in data 13 | last 3: 24 Sep Pontefract Flat 6f Good 2/14; 5 Oct Pontefract Flat 6f Good 7/10; 18 Nov Kempton (AW) Flat 7f Standard / Slow 11/12 fig 67
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights)
- Port Road (hrs_40819541) | 5yo G | 122lb | OR 72 | draw 13 | jockey Harry Davies | trainer Simon Dow (14d 0/5) | headgear - | last run 38 days | form 046358 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 15.00
    comment: Port Road is winless in his last six, though a third three starts back and a fifth two starts back show he can run into the frame, and he has run over today's trip and going.
    DATA: model 8.4% | style Held up (led 4% of runs) | runs in data 10 | last 3: 4 Sep Kempton Flat 7f Standard To Slow 3/13; 14 Oct Kempton (AW) Flat 8f Standard / Slow 5/10 fig 74; 26 Oct Kempton (AW) Flat 7f Standard / Slow 8/12 fig 69
    DATA for: Best recent form figure 74, 6 lb above field average; Has won at this trip or further; Carries 6 lb less than average
    DATA against: Official rating 72, 6 lb below field average
- Daring Legend (hrs_35149114) | 5yo G | 123lb | OR 73 | draw 11 | jockey Tyler Heard | trainer Mark Pattinson (14d 0/4) | headgear t | last run 34 days | form 050270 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 80.00
    comment: Daring Legend is winless in his last six, with an unplaced run last time out and a seventh two starts back, so he is hard to fancy; a second three starts back is the pick of it, and he has run over today's trip and going.
    DATA: model 6.3% | style Held up (led 8% of runs) | runs in data 8 | last 3: 22 Aug Lingfield Flat 8f Standard 2/6; 10 Sep Epsom Downs Flat 7f Good To Soft 7/9; 30 Oct Newmarket Flat 8f Good To Soft 13/15 fig 60
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 60, 8 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Official rating 73, 5 lb below field average
- Rock Iguana (hrs_51619169) | 4yo G | 125lb | OR 75 | draw 8 | jockey Finley Marsh | trainer Jim & Suzi Best (14d 1/6) | headgear - | last run 42 days | form 668809 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 95.00
    comment: Rock Iguana is hard to fancy, having finished ninth last time out and without a win in his last six starts, with no finish better than a sixth.
    DATA: model 3.3% | style Held up (led 3% of runs) | runs in data 7 | last 3: 23 Sep Kempton Flat 7f Standard To Slow 8/13; 5 Oct Kempton Flat 6f Standard To Slow 10/10; 22 Oct Southwell (AW) Flat 6f Standard 9/9 fig 42
    DATA against: Best recent form figure 42, 26 lb below field average; Recent figures 33 lb below its current mark (looks high in the weights); Last-run finishing speed -2.3% vs that field (faded); Poor recent finishing positions

## 7:45 Chelmsford (AW) | race_id rac_32306381770 | AWC Finals Day At Newcastle 26th March Fillies' Handicap Stakes
Flat | Class 5 | 1m2f0y | going Standard | AW | 6 runners | rating band 0-75 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Bear Right (hrs_55273057) | 3yo F | 135lb | OR 66 | draw 4 | jockey Marco Ghiani | trainer Hayley Burton (14d 1/4) | headgear p | last run 46 days | form 332447 | MARKET 35.5% | 09:00 median 2.63 | Matchbook 2.64
    comment: Bear Right has been a consistent performer, finishing third, third and second before two fourths, and she has run on today's going before.
    DATA: model 36.4% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 20 Aug Leopardstown Flat 7f Good To Yielding 4/14; 2 Oct Dundalk Flat 7f Standard 4/13; 18 Oct Leopardstown (IRE) Flat 7f Good 7/14 fig 63
    DATA for: Best recent form figure 63, 9 lb above field average; Official rating 66, 6 lb above field average
    DATA against: Carries 5 lb more than average
- Blue Samuna (hrs_56065989) | 3yo F | 119lb | OR 50 | draw 2 | jockey Luke Morris | trainer James Owen (14d 7/47) | headgear - | last run 26 days | form 870456 | MARKET 24.7% | 09:00 median 3.73 | Matchbook 3.80
    comment: Blue Samuna is winless in her last six, and a fourth three starts back, a fifth two starts back and a sixth last time out show her form tailing off, though she has run on today's going before.
    DATA: model 12.7% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 4/13 fig 53; 31 Oct Southwell (AW) Flat 8f Standard 5/14 fig 54; 7 Nov Southwell (AW) Flat 7f Standard 6/12 fig 50
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Carries 11 lb less than average
    DATA against: Official rating 50, 10 lb below field average
- Raider (hrs_17392137336) | 3yo F | 132lb | OR 63 | draw 3 | jockey Jack Callan | trainer George Boughey (14d 6/26) | headgear - | last run 14 days | form 588 | MARKET 15.9% | 09:00 median 4.50 | Matchbook 7.40
    comment: Raider has finished eighth in each of her last two outings, with a fifth three starts back, so she is winless in recent form and hard to fancy.
    DATA: model 11.1% | style Held up (led 5% of runs) | runs in data 3 | last 3: 21 Sep Leicester Flat 10f Good 5/7; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 8/10 fig 46; 19 Nov Lingfield (AW) Flat 8f Standard 8/9 fig 35
    DATA for: Trainer 23% wins (6/26), last 14 days
    DATA against: Best recent form figure 46, 8 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Pipily (hrs_53539402) | 3yo F | 131lb | OR 62 | draw 6 | jockey Oliver Carmichael(5) | trainer T. J. Kent (14d 0/9) | headgear b (1st time) | last run 10 days | form 243568 | MARKET 10.7% | 09:00 median 8.00 | Matchbook 9.40
    comment: The risk is her recent slide, with a sixth then an eighth last time out, and she's yet to win in her last six starts.
    DATA: model 23.7% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 28 Sep Wolverhampton Flat 9.5f Standard 5/11; 13 Oct Wolverhampton Flat 12.2f Standard 6/11; 23 Nov Wolverhampton (AW) Flat 8.5f Standard 8/10 fig 49
    DATA for: First-time headgear
    DATA against: Best recent form figure 49, 5 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days
- Malika (hrs_58033605) | 3yo F | 128lb | OR 59 | draw 1 | jockey David Egan | trainer Jessica Bedi (14d 0/11) | headgear t | last run 27 days | form 4-5783 | MARKET 7.3% | 09:00 median 12.00 | Matchbook 14.00
    comment: Malika steps up from a third last time out, and at 27 days since her last run she should be fresh, having already run over today's trip and on this going.
    DATA: model 10.4% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 1 Jun Wolverhampton Flat 8.6f Standard 7/11; 19 Jun Newmarket Flat 8f Good 8/10; 6 Nov Newcastle (AW) Flat 10f Standard 3/7 fig 53
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days
- Liberate (hrs_43892485) | 4yo F | 134lb | OR 63 | draw 5 | jockey Finley Marsh | trainer Jim & Suzi Best (14d 1/6) | headgear - | last run 12 days | form 597870 | MARKET 5.9% | 09:00 median 15.00 | Matchbook 17.00
    comment: The risk is plain: she is winless in her last six, with nothing better than a fifth.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 19 | last 3: 22 Oct Southwell (AW) Flat 8f Standard 8/10 fig 59; 2 Nov Chelmsford (AW) Flat 10f Standard 7/8 fig 51; 21 Nov Lingfield (AW) Flat 12f Standard 12/12 fig 32
    DATA for: Best recent form figure 59, 5 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -7.2% vs that field (faded); Poor recent finishing positions

## 8:15 Chelmsford (AW) | race_id rac_32306383707 | Make The Move To Midnite Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 1m2f0y | going Standard | AW | 5 runners | rating band 0-85 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Assail (hrs_37774590) | 6yo G | 132lb | OR 80 | draw 4 | jockey Luke Morris | trainer David Simcock (14d 3/16) | headgear - | last run 50 days | form 643285 | MARKET 26.5% | 09:00 median 3.25 | Matchbook 3.70 | CHECK (skip line 3.09)
    comment: Assail, who has run over today's trip and on this going, bumped into a fifth last time out but showed more in a second three starts back, and a third four starts back.
    DATA: model 25.1% | style Held up (led 3% of runs) | runs in data 6 | last 3: 23 Jul Sandown Flat 9.9f Good To Firm 2/6; 22 Sep Southwell Flat 12.1f Standard 8/10; 14 Oct Kempton (AW) Flat 11f Standard / Slow 5/13 fig 80
    DATA for: Best recent form figure 80, 6 lb above field average
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Oppenheimer (hrs_54842515) | 3yo G | 116lb | OR 63 | draw 2 | jockey Tyler Heard | trainer James Owen (14d 7/47) | headgear - | last run 12 days | form 003114 | MARKET 20.0% | 09:00 median 4.33 | Matchbook 4.90
    comment: Oppenheimer was a fourth last time out, 12 days ago, after back-to-back wins two and three starts back, and he has run on today's going before.
    DATA: model 30.2% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 31 Oct Southwell (AW) Flat 8f Standard 1/14 fig 66; 3 Nov Wolverhampton (AW) Flat 7f Standard 1/11 fig 58; 21 Nov Newcastle (AW) Flat 8f Standard 4/13 fig 60
    DATA for: Good recent finishing positions; Carries 13 lb less than average
    DATA against: Best recent form figure 66, 8 lb below field average; Official rating 63, 14 lb below field average
- Parlando (hrs_26961459) | 7yo G | 137lb | OR 85 | draw 1 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 2/40) | headgear p | last run 58 days | form 881435 | MARKET 19.5% | 09:00 median 4.50 | Matchbook 5.00
    comment: The main risk is a stable struggling at 2/40 over the last 14 days, with 58 days since his last run.
    DATA: model 21.0% | style Held up (led 3% of runs) | runs in data 11 | last 3: 13 Aug Windsor Flat 10f Good To Firm 4/8; 18 Sep Newbury Flat 10f Good 3/8; 6 Oct Leicester Flat 11.8f Good To Firm 5/5
    DATA for: Official rating 85, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Royal Bodyguard (hrs_50434349) | 3yo G | 121lb | OR 71 | draw 3 | jockey Callum Shepherd | trainer Michael Bell (14d 2/4) | headgear - | last run 12 days | form 642105 | MARKET 19.4% | 09:00 median 4.50 | Matchbook 5.10
    comment: The risk is a fifth last time out and an unplaced run since that success, leaving his form patchy.
    DATA: model 15.2% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 22 Aug Newmarket Flat 8f Good 1/7; 10 Sep Epsom Downs Flat 8.5f Good To Soft 10/10; 21 Nov Lingfield (AW) Flat 10f Standard 5/12 fig 68
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 68, 6 lb below field average; Official rating 71, 6 lb below field average
- Wyld Bill (hrs_40514663) | 5yo G | 139lb | OR 87 | draw 5 | jockey Laura Pearson | trainer Gihan Arnolda (14d 0/7) | headgear b | last run 11 days | form 135006 | MARKET 14.6% | 09:00 median 6.00 | Matchbook 6.60
    comment: Wyld Bill is fresh from a run 11 days ago and has run over today's trip and going, with a win six starts back and a third five starts back showing he can go well.
    DATA: model 8.6% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 10 Oct York Flat 10.3f Soft 18/18; 4 Nov Nottingham Flat 8.5f Soft 10/14 fig 71; 22 Nov Lingfield (AW) Flat 10f Standard 6/8 fig 80
    DATA for: Best recent form figure 80, 6 lb above field average; Official rating 87, 10 lb above field average; Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 10 lb more than average
