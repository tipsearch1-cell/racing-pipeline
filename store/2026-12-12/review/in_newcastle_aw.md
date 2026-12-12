# Card review packet: Newcastle (AW), 2026-12-12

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


## 3:10 Newcastle (AW) | race_id rac_32307402569 | Make The Move To Midnite Handicap Stakes
Flat | Class 5 | 1m2f42y | going Standard | AW | 14 runners | rating band 0-75 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Humble Spark (hrs_28532693) | 6yo G | 138lb | OR 75 | draw 14 | jockey Lauren Young(5) | trainer Jim Goldie (14d 0/11) | headgear p | last run 7 days | form 594713 | MARKET 21.0% | 09:00 median 3.75 | Matchbook 4.30 | CHECK (skip line 3.56)
    comment: Humble Spark was third last time out, and a winner two starts back, so he arrives in decent nick, though only seven days after that run and with a patchy record before it.
    DATA: model 12.8% | style Held up (led 4% of runs) | runs in data 18 | last 3: 6 Nov Newcastle (AW) Flat 10f Standard 7/14 fig 68; 21 Nov Newcastle (AW) Flat 12.5f Standard 1/9 fig 69; 5 Dec Newcastle (AW) Flat 10f Standard 3/11 fig 71
    DATA for: Best recent form figure 71, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Sea The Light (hrs_52205321) | 4yo G | 137lb | OR 74 | draw 5 | jockey Robert Havlin | trainer John Butler (14d 1/17) | headgear p | last run 26 days | form -70713 | MARKET 14.7% | 09:00 median 5.00 | Matchbook 6.60
    comment: Third last time out and a winner two starts back, Sea The Light arrives fresh enough after 26 days and has run over today's trip and going before.
    DATA: model 10.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 6 Jul Wolverhampton Flat 9.5f Standard 7/10; 19 Oct Wolverhampton (AW) Flat 9.5f Standard 1/10 fig 67; 16 Nov Wolverhampton (AW) Flat 9.5f Standard 3/12 fig 72
    DATA for: Best recent form figure 72, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
- Mr Moonshine (hrs_53743431) | 3yo G | 131lb | OR 70 | draw 11 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 1/10) | headgear v (1st time) | last run 21 days | form 104622 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 6.00
    DATA: model 12.2% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 16 Oct Newcastle (AW) Flat 12.5f Standard 6/12 fig 64; 29 Oct Southwell (AW) Flat 11f Standard 2/10 fig 65; 21 Nov Newcastle (AW) Flat 12.5f Standard 2/9 fig 71
    DATA for: Best recent form figure 71, 6 lb above field average; Has won at this trip or further; Good recent finishing positions; First-time headgear
- Golspie (hrs_35123662) | 6yo G | 133lb | OR 70 | draw 3 | jockey Dylan Hogan | trainer Patrick Morris (14d 5/15) | headgear p | last run 9 days | form 142121 | MARKET 10.1% | 09:00 median 7.00 | Matchbook 9.80
    DATA: model 13.0% | style Midfield (led 3% of runs) | runs in data 22 | last 3: 30 Oct Newcastle (AW) Flat 10f Standard 1/14 fig 65; 23 Nov Newcastle (AW) Flat 10f Standard 2/11 fig 67; 3 Dec Southwell (AW) Flat 11f Standard 1/10 fig 68
    DATA for: Trainer 33% wins (5/15), last 14 days; Has won at this trip or further; Good recent finishing positions
- Haveyoumissedme (hrs_22354612) | 8yo G | 135lb | OR 72 | draw 12 | jockey Andrew Mullen | trainer Iain Jardine (14d 2/9) | headgear - | last run 8 days | form 324827 | MARKET 8.6% | 09:00 median 9.25 | Matchbook 11.00
    comment: Haveyoumissedme has been in the frame in three of his last six, including a second two starts back, and he's back quickly after eight days, having run over today's trip and going before. Yet to win in that spell, he's the main risk, with a seventh last time out and 135 lb from stall 12 to carry.
    DATA: model 5.4% | style Held up (led 4% of runs) | runs in data 10 | last 3: 12 Sep Chester Flat 12.3f Soft 8/11; 10 Oct York Flat 13.9f Good To Soft 2/12; 4 Dec Newcastle (AW) Flat 16.5f Standard 7/10 fig 67
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Triple Force (hrs_37316762) | 5yo G | 135lb | OR 72 | draw 8 | jockey P. J. McDonald | trainer Craig Lidster (14d 0/4) | headgear v | last run 17 days | form 043427 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 14.50
    comment: Triple Force has been in the frame often enough lately, with a second two starts back and a third four starts back, but he was only seventh last time out and is yet to win in his last six.
    DATA: model 11.8% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 27 Jun Chester Flat 12.3f Good 4/8; 19 Sep Newmarket Flat 9f Good 2/14; 25 Nov Newcastle (AW) Flat 10f Standard 7/12 fig 65
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- Geo (hrs_42520975) | 4yo F | 131lb | OR 68 | draw 10 | jockey Paul Mulrennan | trainer Jim Goldie (14d 0/11) | headgear - | last run 17 days | form 461305 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 20.00
    comment: The risk is a fifth last time out and an unplaced run before that, so her recent form has cooled.
    DATA: model 5.4% | style Prominent (led 5% of runs) | runs in data 16 | last 3: 28 Sep Hamilton Flat 8.3f Soft 3/13; 23 Oct Doncaster Flat 10f Heavy 17/18; 25 Nov Newcastle (AW) Flat 10f Standard 5/12 fig 64
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 11 runs, last 14 days
- Project Geofin (hrs_35431466) | 5yo G | 130lb | OR 67 | draw 2 | jockey Warren Fentiman(3) | trainer Geoff Oldroyd (14d 0/1) | headgear - | last run 19 days | form 038005 | MARKET 4.8% | 09:00 median 15.00 | Matchbook 21.00
    comment: Project Geofin was fifth last time out just 19 days ago and has run over today's trip and going, but he is winless in his last six and was a third five starts back, his only top-three finish in that spell.
    DATA: model 4.6% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 10 Oct York Flat 10.3f Good To Soft 13/19; 30 Oct Newcastle (AW) Flat 8f Standard 10/10 fig 59; 23 Nov Newcastle (AW) Flat 10f Standard 5/11 fig 65
- Pleasant Man (hrs_22381583) | 8yo G | 136lb | OR 73 | draw 6 | jockey Taryn Langley(5) | trainer Joey Ramsden (14d 0/5) | headgear p | last run 21 days | form 138518 | MARKET 4.8% | 09:00 median 15.00 | Matchbook 21.00
    comment: The risk is an eighth last time out, and 136 lb is a stiff burden.
    DATA: model 6.5% | style Prominent (led 23% of runs) | runs in data 17 | last 3: 25 Sep Haydock Flat 10.2f Soft 5/7; 1 Oct Nottingham Flat 10.2f Good 1/14; 21 Nov Lingfield (AW) Flat 10f Standard 8/12 fig 67
    DATA for: Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Aged 8, older than most of this field
- Izzari (hrs_42520926) | 5yo G | 133lb | OR 70 | draw 4 | jockey Cara Tuke(7) | trainer Iain Jardine (14d 2/9) | headgear - | last run 7 days | form 418708 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 32.00
    comment: Eighth last time out and only a winner five starts back, Izzari has been in the doldrums since, though he's back quickly after seven days and has run over today's trip and going before.
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 4 Nov Musselburgh Flat 8f Soft 7/10 fig 65; 25 Nov Newcastle (AW) Flat 10f Standard 12/12 fig 62; 5 Dec Newcastle (AW) Flat 10f Standard 8/11 fig 63
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Poor recent finishing positions
- Farasi Lane (hrs_21857024) | 8yo G | 137lb | OR 74 | draw 1 | jockey Aiden Brookes | trainer Micky Hammond & Becky Smith (14d 1/14) | headgear v | last run 26 days | form 153867 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 44.00
    comment: Farasi Lane has run over today's trip and on the going, and he returns after 26 days off with a third four starts back and a winner six starts back in his form.
    DATA: model 2.6% | style Held up (led 3% of runs) | runs in data 15 | last 3: 16 Aug Pontefract Flat 10f Good To Firm 8/8; 9 Sep Redcar Flat 10f Good 6/11; 16 Nov Wolverhampton (AW) Flat 9.5f Standard 7/12 fig 72
    DATA for: Best recent form figure 72, 7 lb above field average
    DATA against: Poor recent finishing positions; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Seventy (hrs_39960424) | 4yo G | 133lb | OR 70 | draw 9 | jockey Shane Gray | trainer Sam England (14d 3/10) | headgear - | last run 19 days | form 312120 | MARKET 2.7% | 09:00 median 21.00 | Matchbook 55.00
    comment: He has run over today's trip and going, but carries 133 lb off an official 70.
    DATA: model 7.4% | style Held up (led 3% of runs) | runs in data 9 | last 3: 15 Jun Windsor Flat 11.4f Good To Firm 1/7; 26 Jun Newmarket Flat 12f Good To Firm 2/4; 23 Nov Wolverhampton (AW) Flat 12f Standard 10/11 fig 40
    DATA for: Trainer 30% wins (3/10), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 40, 25 lb below field average; Recent figures 30 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- High Point (hrs_35149184) | 5yo G | 131lb | OR 68 | draw 7 | jockey Greg Fairley | trainer Iain Jardine (14d 2/9) | headgear - | last run 17 days | form 068900 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 160.00
    comment: High Point is winless in his last six, unplaced last time out and again two starts back, with a ninth three starts back and a sixth five starts back the best of a lean recent run.
    DATA: model 1.2% | style Held up (led 3% of runs) | runs in data 12 | last 3: 20 Oct Newcastle (AW) Flat 12.5f Standard 9/9 fig 61; 6 Nov Newcastle (AW) Flat 10f Standard 14/14 fig 51; 25 Nov Newcastle (AW) Flat 10f Standard 10/12 fig 60
    DATA for: Trainer 22% wins (2/9), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 61, 4 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Savile Row (hrs_54178404) | 3yo G | 135lb | OR 74 | draw 13 | jockey Cam Hardie | trainer Antony Brittain (14d 0/13) | headgear tv | last run 100 days | form 243-38 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 240.00
    comment: Savile Row showed solid consistency before an eighth last time out, with a third two starts back, another third three starts back and a second five starts back, though he is winless in his last five and returns after 100 days off. He has run on today's going and carries 135 lb from draw 13.
    DATA: model 2.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 16 Aug Southwell Flat 8.1f Standard 3/9; 3 Sep Southwell Flat 8.1f Standard 8/9
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Last-run finishing speed -2.4% vs that field (faded); Returns from a 100-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 3:45 Newcastle (AW) | race_id rac_32307404506 | AW Trials Day - Lingfield 2nd Jan 2027 Novice Stakes (GBB Race)
Flat | Class 4 | 0m6f0y | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Virtuous Star (hrs_64812930) | 2yo C | 137lb | OR - | draw 8 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 1/10) | headgear - | last run 196 days | form 1 | MARKET 47.1% | 09:00 median 1.80 | Matchbook 1.85
    DATA: model 17.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 30 May Chester Flat 6.1f Good 1/11
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 196-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Tribe (hrs_62168281) | 2yo G | 130lb | OR - | draw 3 | jockey Jack Callan | trainer George Boughey (14d 2/23) | headgear - | last run 11 days | form 2 | MARKET 22.2% | 09:00 median 3.50 | Matchbook 4.20
    DATA: model 17.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 1 Dec Kempton (AW) Flat 6f Standard / Slow 2/8 fig 63
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Achromat (hrs_17396837094) | 2yo C | 130lb | OR - | draw 1 | jockey Andrew Mullen | trainer Archie Watson (14d 1/6) | headgear - | last run - days | form - | MARKET 18.1% | 09:00 median 4.00 | Matchbook 5.80
    DATA: model 9.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Hot Moonstone (hrs_17393848899) | 2yo C | 130lb | OR 70 | draw 4 | jockey George Wood | trainer Jennie Candlish (14d 9/32) | headgear - | last run 23 days | form 42 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 29.00
    DATA: model 19.2% | style Held up (led 8% of runs) | runs in data 2 | last 3: 7 Nov Doncaster Flat 6f Good To Soft 4/6 fig 57; 19 Nov Newcastle (AW) Flat 7f Standard 2/7 fig 51
    DATA for: Trainer 28% wins (9/32), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- The Resdev Pumpkin (hrs_17396001651) | 2yo F | 125lb | OR - | draw 2 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/13) | headgear - | last run 17 days | form 5 | MARKET 3.4% | 09:00 median 17.00 | Matchbook 48.00
    DATA: model 9.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Nov Newcastle (AW) Flat 6f Standard 5/8 fig 69
    DATA for: Best recent form figure 69, 9 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Cant Bear The Heat (hrs_17395069209) | 2yo F | 125lb | OR - | draw 6 | jockey Rhys Elliott(5) | trainer Michael Dods (14d 0/9) | headgear - | last run 19 days | form 55 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 75.00
    DATA: model 6.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 6 Nov Newcastle (AW) Flat 7f Standard 5/10 fig 54; 23 Nov Newcastle (AW) Flat 7f Standard 5/9 fig 69
    DATA for: Best recent form figure 69, 9 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Steel At Heart (hrs_17393472376) | 2yo G | 130lb | OR - | draw 5 | jockey Jason Hart | trainer John & Sean Quinn (14d 0/9) | headgear - | last run 21 days | form 54 | MARKET 1.6% | 09:00 median 43.50 | Matchbook 120.00
    DATA: model 5.6% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 7 Nov Doncaster Flat 6f Good To Soft 5/6 fig 53; 21 Nov Newcastle (AW) Flat 5f Standard 4/6 fig 51
    DATA against: Best recent form figure 53, 7 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Backstage Pass (hrs_17389253441) | 2yo G | 130lb | OR - | draw 7 | jockey Cian Horgan(5) | trainer Edward Bethell (14d 2/6) | headgear b | last run 10 days | form 4 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 200.00
    DATA: model 15.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 2 Dec Southwell (AW) Flat 6f Standard 4/9 fig 48
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Best recent form figure 48, 12 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 4:15 Newcastle (AW) | race_id rac_32307406443 | ARC £1M Bonus Classified Selling Stakes
Flat | Class 6 | 0m6f0y | going Standard | AW | 8 runners | rating band 0-60 | age 2yo
DATA pace: Lone leader - Mystic Unicorn is the only habitual front-runner and may be allowed an easy lead.
- Mollisha (hrs_17389051099) | 2yo F | 128lb | OR 58 | draw 6 | jockey Alistair Rawlinson | trainer Brian Ellison (14d 1/10) | headgear p | last run 7 days | form 477040 | MARKET 21.4% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    comment: The risk is a winless run, with a fourth two starts back her best recent finish.
    DATA: model 19.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 2 Nov Wolverhampton (AW) Flat 5f Standard 11/11 fig 52; 19 Nov Newcastle (AW) Flat 6f Standard 4/12 fig 65; 5 Dec Newcastle (AW) Flat 7f Standard 10/14 fig 47
    DATA for: Best recent form figure 65, 16 lb above field average; Official rating 58, 5 lb above field average
- Marralyn (hrs_63741923) | 2yo F | 128lb | OR 54 | draw 8 | jockey Sean Dylan Bowen | trainer Ollie Sangster (14d 3/16) | headgear p (1st time) | last run 17 days | form 837765 | MARKET 18.4% | 09:00 median 5.00 | Matchbook 5.00
    DATA: model 20.9% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 7 Sep Windsor Flat 6.1f Good 7/14; 5 Oct Yarmouth Flat 7f Good To Firm 6/8; 25 Nov Kempton (AW) Flat 8f Standard / Slow 5/14 fig 55
    DATA for: Best recent form figure 55, 6 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly); First-time headgear
- Time And Effort (hrs_64812916) | 2yo F | 128lb | OR 55 | draw 9 | jockey Rhys Elliott(5) | trainer Patrick Morris (14d 5/15) | headgear - | last run 12 days | form 884635 | MARKET 17.4% | 09:00 median 4.50 | Matchbook 6.00
    comment: Fit after just 12 days off, Time And Effort has a third two starts back and a fifth last time out, and she has run over today's trip and going before.
    DATA: model 17.6% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 23 Oct Wolverhampton (AW) Flat 6f Standard 6/13 fig 57; 21 Nov Newcastle (AW) Flat 5f Standard 3/6 fig 49; 30 Nov Wolverhampton (AW) Flat 5f Standard 5/10 fig 58
    DATA for: Best recent form figure 58, 9 lb above field average; Trainer 33% wins (5/15), last 14 days
- Peacock's Way (hrs_7000002219) | 2yo F | 128lb | OR 49 | draw 1 | jockey Jason Hart | trainer Jennie Candlish (14d 9/32) | headgear p (1st time) | last run 26 days | form 699 | MARKET 14.7% | 09:00 median 6.00 | Matchbook 6.40
    comment: Peacock's Way is hard to fancy, having finished ninth last time out, ninth two starts back and a sixth three starts back, so she is yet to win in that spell. She has run over today's trip and going, and a yard in good form (9 from 32 lately) helps, but 128 lb from stall 1 is a lot to ask.
    DATA: model 4.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 27 Jul Ripon Flat 6f Good To Firm 6/7; 8 Oct Southwell Flat 6.1f Standard 9/11; 16 Nov Wolverhampton (AW) Flat 6f Standard 9/13 fig 45
    DATA for: Trainer 28% wins (9/32), last 14 days; First-time headgear
    DATA against: Poor recent finishing positions
- Suenicora Star (hrs_17389469342) | 2yo F | 128lb | OR 52 | draw 2 | jockey Harry Russell | trainer Brian Ellison (14d 1/10) | headgear - | last run 104 days | form 057 | MARKET 10.1% | 09:00 median 8.25 | Matchbook 9.80
    comment: The main risk is a 104-day absence after a seventh last time out, a fifth two starts back and no win in her last three.
    DATA: model 8.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 25 Jul Newcastle Flat 6f Standard To Slow 12/14; 1 Aug Thirsk Flat 5f Good 5/8; 30 Aug Beverley Flat 5f Heavy 7/13
    DATA against: Returns from a 104-day break
- Mystic Unicorn (hrs_17390110787) | 2yo F | 128lb | OR 54 | draw 7 | jockey Oisin Orr | trainer Adam Kirby (14d 2/15) | headgear t (1st time) | last run 50 days | form 95500 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 12.50
    comment: Mystic Unicorn is winless in her last five, unplaced in her last two and a fifth twice before that, and she returns after 50 days off.
    DATA: model 9.4% | style Leader (led 54% of runs) | runs in data 5 | last 3: 30 Aug Yarmouth Flat 7f Good To Soft 5/10; 22 Sep Southwell Flat 7.1f Standard 10/10; 23 Oct Wolverhampton (AW) Flat 6f Standard 13/13 fig 28
    DATA for: First-time headgear; Pace: may get an uncontested lead; Course: front-runners have won 1.3× their fair share at 6f here
    DATA against: Best recent form figure 28, 21 lb below field average
- Aurora Valkyrie (hrs_64779722) | 2yo F | 128lb | OR 49 | draw 5 | jockey Rowan Scott | trainer Phillip Makin (14d 0/4) | headgear p (1st time) | last run 7 days | form 374060 | MARKET 5.8% | 09:00 median 15.00 | Matchbook 17.50
    comment: She has run over today's trip and going and is back quickly after seven days, but 128 lb from stall five is no help.
    DATA: model 9.7% | style Midfield (led 29% of runs) | runs in data 8 | last 3: 2 Oct Newcastle Flat 7.1f Standard 10/10; 21 Nov Newcastle (AW) Flat 8f Standard 6/9 fig 44; 5 Dec Newcastle (AW) Flat 7f Standard 12/14 fig 35
    DATA for: First-time headgear
    DATA against: Best recent form figure 44, 5 lb below field average; Poor recent finishing positions
- Justice Time (hrs_65161446) | 2yo F | 128lb | OR 51 | draw 4 | jockey George Wood | trainer Brian Ellison (14d 1/10) | headgear p (1st time) | last run 12 days | form 750597 | MARKET 4.0% | 09:00 median 21.00 | Matchbook 28.00
    comment: Justice Time is winless in her last six, with a seventh last time out and a ninth two starts back, though she's fit after 12 days and has run over today's trip and going.
    DATA: model 9.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 28 Sep Hamilton Flat 5f Soft 5/6; 15 Oct Southwell (AW) Flat 5f Standard 9/12 fig 43; 30 Nov Wolverhampton (AW) Flat 5f Standard 7/10 fig 47
    DATA for: First-time headgear

## 4:45 Newcastle (AW) | race_id rac_32307408380 | All-Weather Championship Is Back EBF Novice Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m0f5y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Rey de Vega (hrs_17391009853) | 2yo C | 133lb | OR - | draw 5 | jockey Jack Callan | trainer George Boughey (14d 2/23) | headgear - | last run 20 days | form 2 | MARKET 37.6% | 09:00 median 2.25 | Matchbook 2.50
    DATA: model 22.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Nov Lingfield (AW) Flat 8f Standard 2/11 fig 61
    DATA for: Best recent form figure 61, 13 lb above field average; Last-run finishing speed +3.6% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Al Lazzaz (hrs_17395807653) | 2yo C | 133lb | OR - | draw 7 | jockey Joe Leavy | trainer Richard Hannon (14d 2/16) | headgear - | last run 21 days | form 9 | MARKET 22.1% | 09:00 median 3.75 | Matchbook 4.30
    DATA: model 9.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 7f Standard 9/12 fig 42
    DATA against: Best recent form figure 42, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Ordnance (hrs_17395811825) | 2yo G | 133lb | OR - | draw 8 | jockey P. J. McDonald | trainer Andrew Balding (14d 6/36) | headgear - | last run 20 days | form 5 | MARKET 14.6% | 09:00 median 5.50 | Matchbook 6.80
    DATA: model 14.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Nov Lingfield (AW) Flat 8f Standard 5/11 fig 57
    DATA for: Best recent form figure 57, 9 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sede Vacante (hrs_17395645988) | 2yo C | 133lb | OR - | draw 6 | jockey Clifford Lee | trainer K. R. Burke (14d 1/6) | headgear - | last run 23 days | form 5 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 10.00
    DATA: model 10.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 19 Nov Newcastle (AW) Flat 7f Standard 5/7 fig 46
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Jazlaan (hrs_17396838137) | 2yo C | 133lb | OR - | draw 1 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/9) | headgear - | last run - days | form - | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.50
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Harewood (hrs_17395875448) | 2yo C | 133lb | OR - | draw 2 | jockey Oisin Orr | trainer Edward Bethell (14d 2/6) | headgear - | last run - days | form - | MARKET 5.7% | 09:00 median 15.25 | Matchbook 17.50
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Diablesa (hrs_17395695009) | 2yo F | 128lb | OR - | draw 4 | jockey Jason Hart | trainer Charlie Johnston (14d 3/14) | headgear - | last run 22 days | form 8 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 9.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Nov Wolverhampton (AW) Flat 8.5f Standard 8/11 fig 44
    DATA for: Trainer 21% wins (3/14), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Baysline (hrs_62169156) | 2yo C | 133lb | OR - | draw 3 | jockey Paul Mulrennan | trainer Hugo Palmer (14d 2/11) | headgear - | last run 15 days | form 65 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 120.00
    DATA: model 10.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Helvellyn (hrs_17396003737) | 2yo C | 133lb | OR - | draw 9 | jockey Rowan Scott | trainer Charlie Johnston (14d 3/14) | headgear - | last run 17 days | form 0 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 95.00
    DATA: model 7.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Nov Newcastle (AW) Flat 8f Standard 11/12 fig 37
    DATA for: Trainer 21% wins (3/14), last 14 days
    DATA against: Best recent form figure 37, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 5:15 Newcastle (AW) | race_id rac_32307410317 | AWC Finals Day At Newcastle 26th March Handicap Stakes
Flat | Class 5 | 0m7f14y | going Standard | AW | 10 runners | rating band 0-70 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Moonstone Boy (hrs_34471850) | 5yo G | 132lb | OR 67 | draw 7 | jockey Jason Hart | trainer Jennie Candlish (14d 9/32) | headgear v | last run 10 days | form 846543 | MARKET 19.3% | 09:00 median 4.50 | Matchbook 4.90 | CHECK (skip line 4.27)
    comment: Moonstone Boy brings a third last time out, only ten days ago, and has run over today's trip and going before.
    DATA: model 12.8% | style Held up (led 4% of runs) | runs in data 9 | last 3: 16 Oct Haydock Flat 5f Heavy 5/14 fig 75; 23 Nov Newcastle (AW) Flat 6f Standard 4/10 fig 68; 2 Dec Newcastle (AW) Flat 7f Standard 3/10 fig 66
    DATA for: Best recent form figure 75, 9 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Trainer 28% wins (9/32), last 14 days
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Jamaican Storm (hrs_46265471) | 4yo G | 131lb | OR 66 | draw 3 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/9) | headgear - | last run 10 days | form 612322 | MARKET 16.4% | 09:00 median 5.00 | Matchbook 5.90
    comment: Jamaican Storm has finished second last time out, and second two starts back, plus a third three starts back, so he's knocking on the door and fit after ten days off, having run over today's trip and going.
    DATA: model 15.5% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 2 Oct Newcastle Flat 8f Standard 3/6; 30 Oct Newcastle (AW) Flat 7f Standard 2/11 fig 67; 2 Dec Newcastle (AW) Flat 7f Standard 2/8 fig 64
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Flowstate (hrs_42326613) | 5yo G | 138lb | OR 73 | draw 10 | jockey Mark Winn | trainer David O'Meara (14d 2/17) | headgear v | last run 10 days | form 156601 | MARKET 13.3% | 09:00 median 6.50 | Matchbook 7.00
    comment: The risk is a modest recent record, with a sixth, a sixth and an unplaced run before that win.
    DATA: model 14.1% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 12 Oct Newcastle Flat 7.1f Standard 6/13; 17 Nov Southwell (AW) Flat 7f Standard 10/11 fig 56; 2 Dec Newcastle (AW) Flat 7f Standard 1/10 fig 71
    DATA for: Best recent form figure 71, 5 lb above field average; Official rating 73, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average
- Tough Enough (hrs_29918035) | 6yo G | 128lb | OR 63 | draw 1 | jockey Ethan Tindall(5) | trainer Antony Brittain (14d 0/13) | headgear - | last run 10 days | form 407613 | MARKET 12.3% | 09:00 median 7.00 | Matchbook 7.80
    comment: Tough Enough arrives fit after a third last time out, ten days ago, and a winner two starts back, while he has run over today's trip and going.
    DATA: model 10.0% | style Midfield (led 8% of runs) | runs in data 10 | last 3: 5 Nov Southwell (AW) Flat 6f Standard 6/9 fig 55; 21 Nov Newcastle (AW) Flat 7f Standard 1/13 fig 69; 2 Dec Newcastle (AW) Flat 7f Standard 3/8 fig 60
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 13 runs, last 14 days
- Lessay (hrs_36062047) | 5yo G | 130lb | OR 65 | draw 8 | jockey Hope Regan(7) | trainer Patrick Morris (14d 5/15) | headgear p | last run 7 days | form 856321 | MARKET 11.5% | 09:00 median 7.00 | Matchbook 8.60
    comment: Won last time out and a second two starts back, so the form is rising, and he has run over today's trip and going, but he is back quickly after seven days and shoulders 130 lb from stall eight.
    DATA: model 13.8% | style Held up (led 5% of runs) | runs in data 19 | last 3: 24 Nov Lingfield (AW) Flat 7f Standard 3/11 fig 58; 1 Dec Wolverhampton (AW) Flat 7f Standard 2/9 fig 60; 5 Dec Newcastle (AW) Flat 7f Standard 1/8 fig 64
    DATA for: Trainer 33% wins (5/15), last 14 days; Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Criminal Shore (hrs_46233817) | 4yo G | 131lb | OR 66 | draw 9 | jockey David Nolan | trainer David O'Meara (14d 2/17) | headgear v | last run 10 days | form 570336 | MARKET 10.1% | 09:00 median 8.00 | Matchbook 10.00
    comment: Criminal Shore bounces back quickly after a sixth last time out ten days ago, having been third two starts back and third again three starts back, though he's winless in his last six. He has run over today's trip and going, but 131 lb from stall 9 looks a stiff ask.
    DATA: model 9.6% | style Midfield (led 23% of runs) | runs in data 18 | last 3: 30 Oct Newcastle (AW) Flat 8f Standard 3/10 fig 63; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 3/12 fig 64; 2 Dec Newcastle (AW) Flat 7f Standard 6/8 fig 58
    DATA for: Has won at this trip or further; Good recent finishing positions
- Sea Legend (hrs_30837681) | 6yo G | 133lb | OR 68 | draw 2 | jockey Lauren Young(5) | trainer Jim Goldie (14d 0/11) | headgear - | last run 10 days | form 831855 | MARKET 6.7% | 09:00 median 11.00 | Matchbook 16.50
    comment: The risk is two fifths and an eighth in his last three outings.
    DATA: model 7.4% | style Held up (led 4% of runs) | runs in data 9 | last 3: 20 Apr Redcar Flat 8f Good To Firm 8/9; 20 Oct Newcastle (AW) Flat 8f Standard 5/12 fig 68; 2 Dec Newcastle (AW) Flat 7f Standard 5/10 fig 67
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- The Gay Blade (hrs_26356659) | 7yo G | 130lb | OR 65 | draw 5 | jockey Cara Tuke(7) | trainer Iain Jardine (14d 2/9) | headgear - | last run 10 days | form 745702 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 21.00
    comment: Yet to win in his last six, The Gay Blade is hard to fancy, with a run of fourth, fifth and two sevenths before an unplaced effort, though a second last time out, 10 days ago, and prior experience of today's trip and going offer some hope.
    DATA: model 7.5% | style Prominent (led 23% of runs) | runs in data 20 | last 3: 4 Nov Musselburgh Flat 7f Soft 7/12 fig 59; 21 Nov Newcastle (AW) Flat 7f Standard 11/13 fig 48; 2 Dec Newcastle (AW) Flat 7f Standard 2/10 fig 64
    DATA for: Trainer 22% wins (2/9), last 14 days; Has won at this trip or further
- Jkr Cobbler (hrs_25637822) | 7yo G | 127lb | OR 62 | draw 6 | jockey Andrew Mullen | trainer Iain Jardine (14d 2/9) | headgear - | last run 21 days | form 499194 | MARKET 3.8% | 09:00 median 23.00 | Matchbook 26.00
    comment: Jkr Cobbler was fourth last time out, 21 days ago, but he has finished ninth in three of his last six, with a win three starts back the lone bright spot in that run.
    DATA: model 6.4% | style Held up (led 3% of runs) | runs in data 14 | last 3: 12 Oct Musselburgh Flat 7.1f Good To Soft 1/11; 4 Nov Musselburgh Flat 7f Soft 9/12 fig 53; 21 Nov Newcastle (AW) Flat 7f Standard 4/13 fig 64
    DATA for: Trainer 22% wins (2/9), last 14 days; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Jersey Maverick (hrs_39960781) | 4yo G | 131lb | OR 66 | draw 4 | jockey Aiden Brookes | trainer Ben Haslam (14d 0/9) | headgear p | last run 19 days | form 234508 | MARKET 1.8% | 09:00 median 51.00 | Matchbook 55.00
    comment: The risk is a form trend that has slipped, with an eighth last time out and no win in his last six starts.
    DATA: model 3.1% | style Prominent (led 8% of runs) | runs in data 9 | last 3: 9 Sep Kempton Flat 7f Standard To Slow 5/14; 8 Oct Southwell Flat 7.1f Standard 12/12; 23 Nov Newcastle (AW) Flat 6f Standard 8/10 fig 54
    DATA against: Best recent form figure 54, 12 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -2.1% vs that field (faded)

## 5:45 Newcastle (AW) | race_id rac_32307412254 | AWC Season 14 Has Begun Handicap Stakes
Flat | Class 2 | 0m7f14y | going Standard | AW | 5 runners | rating band 0-105 | age 3yo+
DATA pace: Lone leader - Sword is the only habitual front-runner and may be allowed an easy lead.
- Frankies Dream (hrs_42226156) | 4yo G | 120lb | OR 83 | draw 4 | jockey Jack Callan | trainer Jennie Candlish (14d 9/32) | headgear h | last run 10 days | form 842011 | MARKET 37.8% | 09:00 median 2.38 | Matchbook 2.56
    comment: Frankies Dream arrives in cracking nick, a winner last time out and again two starts back, just ten days after his latest run, and he has run over today's trip and going before.
    DATA: model 20.0% | style Held up (led 4% of runs) | runs in data 13 | last 3: 10 Oct York Flat 7.9f Soft 12/20; 19 Nov Newcastle (AW) Flat 7f Standard 1/14 fig 89; 2 Dec Newcastle (AW) Flat 7f Standard 1/13 fig 86
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Trainer 28% wins (9/32), last 14 days; Has won at this trip or further; Good recent finishing positions
- Advertised (hrs_53116378) | 3yo G | 135lb | OR 98 | draw 2 | jockey P. J. McDonald | trainer Grant Tuer (14d 1/6) | headgear - | last run 35 days | form 269210 | MARKET 25.4% | 09:00 median 3.50 | Matchbook 3.85
    comment: Advertised bounced back from a ninth four starts back to win two starts back, and a second three starts back shows he can go close, though he was unplaced last time and has had 35 days off.
    DATA: model 27.9% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 10 Oct York Flat 6f Good To Soft 2/21; 23 Oct Doncaster Flat 6f Soft 1/15 fig 102; 7 Nov Doncaster Flat 6f Good To Soft 18/20 fig 71
    DATA for: Best recent form figure 102, 11 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 98, 10 lb above field average; Good recent finishing positions
    DATA against: Carries 10 lb more than average
- The Angel King (hrs_51649472) | 4yo G | 126lb | OR 89 | draw 1 | jockey Joanna Mason | trainer Ian Williams (14d 2/20) | headgear - | last run 10 days | form 020264 | MARKET 17.8% | 09:00 median 5.00 | Matchbook 5.50
    comment: The Angel King is fit after a run 10 days ago, with a fourth last time out and a second three starts back, and he has run over today's trip and on this going.
    DATA: model 22.3% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 11 Sep Sandown Flat 7f Good To Soft 2/6; 2 Oct Ascot Flat 8f Good To Firm 6/9; 2 Dec Newcastle (AW) Flat 7f Standard 4/13 fig 91
- Sword (hrs_36499883) | 5yo G | 125lb | OR 88 | draw 5 | jockey Olivia Haines(7) | trainer Stuart Williams (14d 2/11) | headgear t | last run 10 days | form 827155 | MARKET 9.8% | 09:00 median 9.50 | Matchbook 9.80
    comment: The risk is back-to-back fifths, which suggest he needs to rediscover that winning spark off 125 lb.
    DATA: model 21.2% | style Leader (led 38% of runs) | runs in data 10 | last 3: 26 Sep Newmarket Flat 7f Good To Firm 1/12; 20 Nov Wolverhampton (AW) Flat 7f Standard 5/9 fig 81; 2 Dec Southwell (AW) Flat 6f Standard 5/9 fig 82
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Best recent form figure 82, 9 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Allegrino (hrs_58316342) | 3yo F | 117lb | OR 80 | draw 3 | jockey Nicola Currie | trainer Andrew Balding (14d 6/36) | headgear - | last run 92 days | form 231211 | MARKET 9.2% | 09:00 median 10.00 | Matchbook 10.50
    comment: Allegrino arrives in cracking form, a winner last time out and another two starts back, with a third win four starts back, and she has run over today's trip and going.
    DATA: model 8.6% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 1 Aug Lingfield Flat 7.6f Good To Firm 2/3; 21 Aug Newmarket Flat 7f Good To Firm 1/7; 11 Sep Sandown Flat 7f Good To Soft 1/7
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Official rating 80, 8 lb below field average; Returns from a 92-day break

## 6:15 Newcastle (AW) | race_id rac_32307414191 | Midnite Built Different Handicap Stakes
Flat | Class 5 | 0m5f0y | going Standard | AW | 10 runners | rating band 0-70 | age 3yo+
DATA pace: Lone leader - Go Victor is the only habitual front-runner and may be allowed an easy lead.
- Lion's House (hrs_36207598) | 5yo G | 130lb | OR 65 | draw 8 | jockey Kaiya Fraser | trainer Linda Perratt (14d 1/5) | headgear - | last run 7 days | form 260452 | MARKET 16.7% | 09:00 median 5.00 | Matchbook 5.60 | CHECK (skip line 4.75)
    comment: Lion's House was second last time out and is back quickly after seven days, with experience of today's trip and going, but he is yet to win in his last six starts and carries 130 lb from stall 8, so he looks more of a place player than a winner.
    DATA: model 10.0% | style Midfield (led 4% of runs) | runs in data 18 | last 3: 6 Nov Newcastle (AW) Flat 5f Standard 4/14 fig 69; 17 Nov Southwell (AW) Flat 5f Standard 5/13 fig 64; 5 Dec Newcastle (AW) Flat 5f Standard 2/10 fig 66
    DATA for: Best recent form figure 69, 5 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +2.0% vs that field (finished strongly); Has won at this trip or further
- Go Victor (hrs_51800455) | 3yo G | 137lb | OR 72 | draw 3 | jockey Billy Garritty | trainer Tony Culhane & Stella Barclay (14d 0/5) | headgear p | last run 7 days | form 011212 | MARKET 16.6% | 09:00 median 5.00 | Matchbook 5.60
    DATA: model 19.5% | style Leader (led 43% of runs) | runs in data 11 | last 3: 6 Nov Newcastle (AW) Flat 5f Standard 2/14 fig 70; 23 Nov Newcastle (AW) Flat 6f Standard 1/8 fig 67; 5 Dec Newcastle (AW) Flat 6f Standard 2/9 fig 69
    DATA for: Best recent form figure 70, 6 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Bonnie's Boy (hrs_43385293) | 4yo G | 135lb | OR 70 | draw 9 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 1/10) | headgear - | last run 25 days | form 043528 | MARKET 15.8% | 09:00 median 5.00 | Matchbook 6.00
    comment: The risk is a eighth last time out, leaving him yet to win in his last six starts, off 135 lb from stall nine.
    DATA: model 11.0% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 6 Sep York Flat 5.4f Good To Soft 5/21; 19 Sep Newcastle Flat 5f Standard 2/10; 17 Nov Southwell (AW) Flat 5f Standard 8/13 fig 66
- Justmyluck (hrs_55634124) | 3yo G | 131lb | OR 66 | draw 7 | jockey William Pyle | trainer Linda Perratt (14d 1/5) | headgear h | last run 7 days | form 970411 | MARKET 15.1% | 09:00 median 5.60 | Matchbook 6.20
    comment: Back in just seven days, he looks a tough sell on that evidence.
    DATA: model 13.9% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 4 Nov Musselburgh Flat 5f Soft 4/11 fig 61; 23 Nov Newcastle (AW) Flat 5f Standard 1/13 fig 60; 5 Dec Newcastle (AW) Flat 5f Standard 1/10 fig 66
    DATA for: Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Cayman Tai (hrs_39191495) | 4yo G | 147lb | OR 77 | draw 10 | jockey Ben Pollard(7) | trainer Richard Hannon (14d 2/16) | headgear - | last run 4 days | form 831511 | MARKET 11.8% | 09:00 median 6.50 | Matchbook 8.40
    comment: Cayman Tai arrives in cracking nick, having won last time out and two starts back, and he's taken three of his last six; he's run over today's trip and going, and a quick four-day turnaround suggests he's fit.
    DATA: model 18.9% | style Midfield (led 5% of runs) | runs in data 23 | last 3: 23 Oct Wolverhampton (AW) Flat 6f Standard 5/7 fig 62; 2 Dec Southwell (AW) Flat 5f Standard 1/8 fig 77; 8 Dec Southwell (AW) Flat 5f Standard 1/8 fig 70
    DATA for: Best recent form figure 77, 13 lb above field average; Official rating 77, 10 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 14 lb more than average
- Slot (hrs_56127722) | 3yo F | 130lb | OR 65 | draw 6 | jockey Cam Hardie | trainer Antony Brittain (14d 0/13) | headgear - | last run 12 days | form 422753 | MARKET 9.4% | 09:00 median 9.00 | Matchbook 9.80
    DATA: model 7.0% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 24 Jul York Flat 5.4f Good To Firm 7/12; 17 Nov Southwell (AW) Flat 6f Standard 5/13 fig 66; 30 Nov Wolverhampton (AW) Flat 6f Standard 3/10 fig 71
    DATA for: Best recent form figure 71, 7 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 13 runs, last 14 days
- Sugar Baby (hrs_23848041) | 8yo G | 132lb | OR 67 | draw 2 | jockey Oisin McSweeney | trainer Peter Niven (14d 0/2) | headgear - | last run 19 days | form 509164 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 22.00
    comment: Sugar Baby comes in fairly fit after 19 days off, a fourth last time out, and a winner three starts back, with experience of today's trip and going.
    DATA: model 7.4% | style Prominent (led 23% of runs) | runs in data 12 | last 3: 30 Oct Newcastle (AW) Flat 6f Standard 1/11 fig 68; 6 Nov Newcastle (AW) Flat 6f Standard 6/14 fig 65; 23 Nov Newcastle (AW) Flat 6f Standard 4/8 fig 66
    DATA for: Best recent form figure 68, 4 lb above field average; Has won at this trip or further
    DATA against: Aged 8, older than most of this field
- Wen Moon (hrs_30765098) | 6yo G | 132lb | OR 67 | draw 4 | jockey Andrew Mullen | trainer Iain Jardine (14d 2/9) | headgear b (1st time) | last run 38 days | form 033730 | MARKET 3.9% | 09:00 median 23.00 | Matchbook 25.00
    comment: The risk is that he's winless in recent starts, was unplaced last time out and returns after 38 days off carrying 132 lb.
    DATA: model 5.7% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 8 Sep Catterick Flat 5f Good To Soft 7/9; 30 Sep Musselburgh Flat 5f Good To Soft 3/12; 4 Nov Musselburgh Flat 5f Soft 11/11 fig 52
    DATA for: Trainer 22% wins (2/9), last 14 days; First-time headgear
    DATA against: Best recent form figure 52, 12 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Last-run finishing speed -3.0% vs that field (faded)
- Hover On The Wind (hrs_30907968) | 6yo G | 132lb | OR 67 | draw 5 | jockey David Nolan | trainer Paul Midgley (14d 0/3) | headgear - | last run 10 days | form 177776 | MARKET 3.8% | 09:00 median 20.00 | Matchbook 28.00
    comment: Sixth last time out and four sevenths before that, he's been consistent without threatening since a win six starts back, though he's fresh enough after ten days and has run over today's trip and going.
    DATA: model 3.3% | style Prominent (led 5% of runs) | runs in data 13 | last 3: 22 Aug Redcar Flat 6f Good 7/11; 15 Sep Redcar Flat 6f Good 7/14; 2 Dec Southwell (AW) Flat 5f Standard 6/8 fig 59
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 59, 5 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Pal Joey (hrs_52772307) | 4yo G | 122lb | OR 57 | draw 1 | jockey Lauren Young(5) | trainer Jim Goldie (14d 0/11) | headgear p (1st time) | last run 10 days | form 598800 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 50.00
    comment: Pal Joey is hard to fancy, winless in his last six with an eighth and a ninth among his recent finishes and unplaced in his last two, and he is back after just ten days.
    DATA: model 3.2% | style Held up (led 4% of runs) | runs in data 10 | last 3: 10 Aug Ayr Flat 7.2f Good To Soft 8/12; 6 Nov Newcastle (AW) Flat 6f Standard 14/14 fig 30; 2 Dec Newcastle (AW) Flat 6f Standard 10/11 fig 38
    DATA for: Has won at this trip or further; Carries 11 lb less than average; First-time headgear
    DATA against: Best recent form figure 38, 26 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights); Official rating 57, 10 lb below field average; Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions

## 6:45 Newcastle (AW) | race_id rac_32307416128 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 4 | 0m6f0y | going Standard | AW | 9 runners | rating band 0-85 | age 3yo+
DATA pace: Lone leader - Saffron Dandy is the only habitual front-runner and may be allowed an easy lead.
- Diligent Resdev (hrs_37701622) | 5yo G | 127lb | OR 77 | draw 7 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/13) | headgear v | last run 17 days | form 696062 | MARKET 21.1% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    comment: Second last time out and rested 17 days, he arrives in better nick, though he's yet to win in his last six and a string of sixth-place finishes before that holds him back.
    DATA: model 12.3% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 9 Oct York Flat 7f Good To Soft 11/20; 15 Oct Southwell (AW) Flat 8f Standard 6/11 fig 71; 25 Nov Newcastle (AW) Flat 6f Standard 2/11 fig 83
    DATA for: Best recent form figure 83, 4 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped)
- Zain Primus (hrs_55665967) | 3yo C | 133lb | OR 83 | draw 6 | jockey Robert Havlin | trainer John Butler (14d 1/17) | headgear - | last run 23 days | form 110907 | MARKET 16.5% | 09:00 median 5.00 | Matchbook 5.80
    comment: Zain Primus won twice in his last six starts, five and six starts back, but has since tailed off with a seventh last time out, 23 days ago.
    DATA: model 8.1% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 26 Sep Haydock Flat 6f Heavy 9/11; 16 Oct Haydock Flat 5f Heavy 14/14; 19 Nov Newcastle (AW) Flat 6f Standard 7/14 fig 82
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Beale Street (hrs_37475389) | 5yo G | 130lb | OR 80 | draw 8 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/9) | headgear - | last run 10 days | form 021747 | MARKET 16.3% | 09:00 median 5.00 | Matchbook 5.70
    comment: Beale Street has finished seventh, a fourth and a seventh in his last three runs, so the form is trending the wrong way, and he's back quickly after ten days off.
    DATA: model 15.8% | style Held up (led 5% of runs) | runs in data 11 | last 3: 24 Oct Doncaster Flat 7f Heavy 7/13 fig 71; 19 Nov Newcastle (AW) Flat 6f Standard 4/14 fig 85; 2 Dec Newcastle (AW) Flat 7f Standard 7/13 fig 80
    DATA for: Best recent form figure 85, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Grand Traverse (hrs_34666044) | 6yo G | 133lb | OR 83 | draw 2 | jockey Shane Gray | trainer Geoffrey Harker (14d 1/5) | headgear b | last run 10 days | form -65006 | MARKET 13.1% | 09:00 median 6.80 | Matchbook 6.80
    comment: The risk is a form line reading sixth last time out and winless in his last five starts.
    DATA: model 6.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 14/14 fig 61; 7 Nov Doncaster Flat 6f Good To Soft 22/22; 2 Dec Newcastle (AW) Flat 7f Standard 6/13 fig 84
    DATA for: Best recent form figure 84, 5 lb above field average; Trainer 20% wins (1/5), last 14 days
    DATA against: Poor recent finishing positions
- Juan Les Pins (hrs_19797358) | 9yo G | 130lb | OR 80 | draw 10 | jockey Jason Hart | trainer Michael Appleby (14d 7/28) | headgear - | last run 17 days | form 063171 | MARKET 10.8% | 09:00 median 7.50 | Matchbook 9.20
    comment: The main risk is the 130 lb he carries from draw 10, off an official mark of 80.
    DATA: model 16.0% | style Midfield (led 8% of runs) | runs in data 17 | last 3: 12 Oct Newcastle Flat 6f Standard 1/12; 30 Oct Newcastle (AW) Flat 5f Standard 7/12 fig 75; 25 Nov Newcastle (AW) Flat 6f Standard 1/11 fig 85
    DATA for: Best recent form figure 85, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Trainer 25% wins (7/28), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 9, older than most of this field
- Wicket Keeper (hrs_40919130) | 4yo G | 130lb | OR 80 | draw 1 | jockey Ethan Tindall(5) | trainer Antony Brittain (14d 0/13) | headgear - | last run 23 days | form 460040 | MARKET 7.3% | 09:00 median 12.00 | Matchbook 12.50
    comment: The risk is a winless record in his last six starts, with just a fourth two starts back as his best finish.
    DATA: model 8.1% | style Unknown | runs in data 6 | last 3: 19 Sep Ayr Flat 6f Heavy 23/23; 15 Oct Southwell (AW) Flat 6f Standard 4/9 fig 82; 19 Nov Newcastle (AW) Flat 6f Standard 10/14 fig 75
    DATA against: Trainer 0 wins from 13 runs, last 14 days
- Yes I'm Mali (hrs_39961831) | 4yo G | 135lb | OR 85 | draw 4 | jockey Mark Winn | trainer David O'Meara (14d 2/17) | headgear - | last run 23 days | form 210420 | MARKET 7.1% | 09:00 median 11.00 | Matchbook 13.50
    comment: Yes I'm Mali counts a second two starts back and a fourth three starts back among his recent efforts, and he returns fresh after 23 days with experience of today's trip and going.
    DATA: model 21.0% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 26 Sep Ripon Flat 6f Good 4/12; 22 Oct Newmarket Flat 6f Soft 2/12 fig 85; 19 Nov Newcastle (AW) Flat 6f Standard 13/14 fig 68
    DATA for: Best recent form figure 85, 6 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -2.1% vs that field (faded)
- Hunky Dory (hrs_43951005) | 4yo G | 131lb | OR 81 | draw 5 | jockey Tom Kiely-Marshall(3) | trainer Linda Perratt (14d 1/5) | headgear p | last run 23 days | form 610638 | MARKET 6.5% | 09:00 median 12.00 | Matchbook 15.50
    comment: Beaten into eighth last time out, Hunky Dory has a third two starts back and a win five starts back to lean on, and he has run over today's trip and going before.
    DATA: model 8.1% | style Prominent (led 29% of runs) | runs in data 12 | last 3: 15 Oct Southwell (AW) Flat 6f Standard 6/9 fig 77; 4 Nov Musselburgh Flat 7f Soft 3/12 fig 81; 19 Nov Newcastle (AW) Flat 6f Standard 8/14 fig 78
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
- Saffron Dandy (hrs_51897629) | 3yo F | 127lb | OR 77 | draw 9 | jockey Joe Leavy | trainer Richard Hannon (14d 2/16) | headgear - | last run 17 days | form 861500 | MARKET 1.3% | 09:00 median 67.00 | Matchbook 150.00
    comment: Saffron Dandy has been unplaced in her last two starts, and her only win in her last six came four starts back, so she is hard to fancy.
    DATA: model 4.3% | style Prominent (led 43% of runs) | runs in data 10 | last 3: 3 Jul Doncaster Flat 5f Good To Firm 5/8; 19 Oct Wolverhampton (AW) Flat 6f Standard 12/12 fig 43; 25 Nov Newcastle (AW) Flat 6f Standard 11/11 fig 35
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 43, 36 lb below field average; Recent figures 34 lb below its current mark (looks high in the weights)

## 7:15 Newcastle (AW) | race_id rac_32307418065 | AWC Finals Day At Newcastle "Hands And Heels" Apprentice Handicap Stakes (Part Of The Racing Excellence Series)
Flat | Class 5 | 1m0f5y | going Standard | AW | 9 runners | rating band 0-70 | age 3yo+
DATA pace: Lone leader - Ardaddy is the only habitual front-runner and may be allowed an easy lead.
- Signcastle City (hrs_29227275) | 6yo G | 137lb | OR 67 | draw 9 | jockey Ben Pollard(3) | trainer Richard Hannon (14d 2/16) | headgear - | last run 10 days | form 344535 | MARKET 21.5% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    comment: Signcastle City is consistent, finishing in the first five in each of his last six starts including a third two starts back, and he returns after just ten days with experience of today's trip and going.
    DATA: model 16.4% | style Held up (led 4% of runs) | runs in data 18 | last 3: 19 Oct Bath Flat 8f Good To Soft 5/9 fig 67; 5 Nov Southwell (AW) Flat 8f Standard 3/12 fig 67; 2 Dec Southwell (AW) Flat 8f Standard 5/12 fig 66
- Asian Journey (hrs_54525618) | 5yo G | 135lb | OR 65 | draw 4 | jockey Joe Bradnam | trainer Sam England (14d 3/10) | headgear t | last run 7 days | form 385711 | MARKET 16.3% | 09:00 median 5.00 | Matchbook 5.90
    comment: Asian Journey arrives in cracking nick, a winner last time out and again two starts back, and he has run over today's trip and going, but he's back within seven days and carries 135 lb from draw 4.
    DATA: model 16.8% | style Midfield (led 3% of runs) | runs in data 17 | last 3: 7 Nov Southwell (AW) Flat 8f Standard 7/11 fig 52; 21 Nov Newcastle (AW) Flat 8f Standard 1/13 fig 59; 5 Dec Newcastle (AW) Flat 7f Standard 1/8 fig 65
    DATA for: Trainer 30% wins (3/10), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Enola Grey (hrs_30123646) | 6yo M | 136lb | OR 66 | draw 2 | jockey Oliver Hoodless(3) | trainer Gemma Tutty (14d 2/10) | headgear - | last run 18 days | form 060344 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 6.60
    comment: Enola Grey arrives in decent order, a fourth last time out, another fourth two starts back and a third three starts back, with 18 days since her last run and experience of today's trip and going.
    DATA: model 10.1% | style Held up (led 3% of runs) | runs in data 12 | last 3: 23 Oct Wolverhampton (AW) Flat 7f Standard 3/11 fig 65; 5 Nov Southwell (AW) Flat 7f Standard 4/10 fig 67; 24 Nov Wolverhampton (AW) Flat 7f Standard 4/10 fig 64
    DATA for: Trainer 20% wins (2/10), last 14 days
- Be Frank (hrs_29918420) | 6yo G | 140lb | OR 70 | draw 6 | jockey James Glennon(5) | trainer Ian Williams (14d 2/20) | headgear p | last run 43 days | form 645042 | MARKET 12.3% | 09:00 median 6.75 | Matchbook 8.00
    DATA: model 13.1% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 26 Sep Southwell Flat 7.1f Standard 10/12; 14 Oct Kempton (AW) Flat 8f Standard / Slow 4/10 fig 68; 30 Oct Newmarket Flat 8f Good To Soft 2/15 fig 78
    DATA for: Best recent form figure 78, 14 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Official rating 70, 8 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Carries 7 lb more than average
- Tasever (hrs_30765105) | 6yo G | 127lb | OR 57 | draw 1 | jockey Hope Regan(3) | trainer Patrick Morris (14d 5/15) | headgear p | last run 7 days | form 407772 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.60
    comment: Tasever is winless in his last six, with three sevenths in a row before a second last time out, and he's back quickly after seven days.
    DATA: model 8.3% | style Prominent (led 4% of runs) | runs in data 16 | last 3: 21 Nov Newcastle (AW) Flat 7f Standard 7/13 fig 54; 27 Nov Southwell (AW) Flat 8f Standard 7/13 fig 55; 5 Dec Newcastle (AW) Flat 7f Standard 2/8 fig 57
    DATA for: Trainer 33% wins (5/15), last 14 days; Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 57, 7 lb below field average; Official rating 57, 5 lb below field average
- Archangel Josepi (hrs_56559181) | 3yo G | 124lb | OR 55 | draw 8 | jockey Cara Tuke | trainer Katie Scott (14d 0/7) | headgear b (1st time) | last run 10 days | form 752653 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 16.00
    comment: Winless in his last six, Archangel Josepi was third last time out only ten days ago and has run over today's trip and going, but a string of fifth, sixth and seventh finishes makes him hard to fancy.
    DATA: model 8.6% | style Held up (led 5% of runs) | runs in data 10 | last 3: 6 Nov Newcastle (AW) Flat 8f Standard 6/14 fig 50; 19 Nov Newcastle (AW) Flat 7f Standard 5/13 fig 58; 2 Dec Newcastle (AW) Flat 7f Standard 3/8 fig 53
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Best recent form figure 58, 6 lb below field average; Official rating 55, 7 lb below field average
- Sanafi Zabeel (hrs_40165818) | 5yo G | 138lb | OR 68 | draw 5 | jockey Isobelle Chalmers | trainer Jim Goldie (14d 0/11) | headgear - | last run 86 days | form 345130 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 15.50
    comment: Sanafi Zabeel was a third two starts back and a winner three starts back, but he was unplaced last time out and returns after 86 days off.
    DATA: model 10.8% | style Midfield (led 23% of runs) | runs in data 11 | last 3: 11 Aug Hamilton Flat 8.3f Good 1/9; 27 Aug Carlisle Flat 9f Good 3/8; 17 Sep Ayr Flat 8f Soft 12/12
    DATA for: Official rating 68, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Last-run finishing speed -3.3% vs that field (faded); Carries 5 lb more than average
- Supreme Dancer (hrs_51800546) | 3yo G | 135lb | OR 66 | draw 7 | jockey Molly Keegan-Price(3) | trainer Richard & Peter Fahey (14d 1/10) | headgear - | last run 38 days | form 282121 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 16.50
    comment: Supreme Dancer arrives in cracking form, a winner last time out, a second two starts back, and a winner three starts back, and he has run over today's trip and going before. The risk is a 38-day break, with 135 lb to carry from stall seven.
    DATA: model 11.4% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 19 Aug Carlisle Flat 6.9f Soft 1/9; 13 Oct Wolverhampton Flat 7.2f Standard 2/6; 4 Nov Nottingham Flat 8.5f Soft 1/15 fig 71
    DATA for: Best recent form figure 71, 7 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +7.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Ardaddy (hrs_41189645) | 4yo G | 121lb | OR 48 | draw 3 | jockey Jude Maher(5) | trainer Michael Appleby (14d 7/28) | headgear - | last run 10 days | form 573062 | MARKET 4.7% | 09:00 median 19.00 | Matchbook 21.00
    comment: Carrying 121 lb from stall three, he looks hard to fancy.
    DATA: model 4.6% | style Leader (led 29% of runs) | runs in data 13 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 13/13 fig 20; 21 Nov Newcastle (AW) Flat 5f Standard 6/14 fig 48; 2 Dec Southwell (AW) Flat 7f Standard 2/11 fig 50
    DATA for: Trainer 25% wins (7/28), last 14 days; Carries 12 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 50, 14 lb below field average; Official rating 48, 14 lb below field average
