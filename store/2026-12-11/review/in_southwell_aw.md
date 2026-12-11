# Card review packet: Southwell (AW), 2026-12-11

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
{"meeting": "southwell_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 5:00 Southwell (AW) | race_id rac_32307235987 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 6 | 0m4f214y | going Standard | AW | 12 runners | rating band 0-60 | age 4yo+
DATA pace: Even - Two likely leaders (Until Dawn, Crypto Quest). A fair, even gallop is most likely.
- Harry Mole (hrs_53181527) | 4yo G | 128lb | OR 53 | draw 11 | jockey Clifford Lee | trainer Steph Hollinshead (14d 0/4) | headgear p (1st time) | last run 57 days | form 233434 | MARKET 15.4% | 09:00 median 5.50 | Matchbook 5.90 | CHECK (skip line 5.22)
    comment: Harry Mole has been consistent without a win, finishing fourth last time out, with a third two starts back and a second six starts back, and he has run over today's trip and going before.
    DATA: model 9.7% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 27 Aug Carlisle Flat 5f Good 4/11; 15 Sep Wolverhampton Flat 5.1f Standard 3/9; 15 Oct Brighton Flat 5.5f Good 4/9 fig 48
    DATA for: First-time headgear
    DATA against: Best recent form figure 48, 9 lb below field average
- Popular Dream (hrs_33205193) | 6yo G | 135lb | OR 60 | draw 4 | jockey Joanna Mason | trainer Derek Shaw (14d 1/6) | headgear - | last run 8 days | form 945157 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 6.80
    comment: The risk is a seventh last time out, and a fifth before that, so he needs to rediscover that winning form.
    DATA: model 13.4% | style Midfield (led 5% of runs) | runs in data 13 | last 3: 6 Oct Southwell Flat 5f Standard 1/11; 22 Oct Southwell (AW) Flat 5f Standard 5/11 fig 62; 3 Dec Southwell (AW) Flat 5f Standard 7/12 fig 51
    DATA for: Best recent form figure 62, 5 lb above field average; Official rating 60, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Teardrops (hrs_39962335) | 4yo G | 133lb | OR 53 | draw 8 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 3/55) | headgear b | last run 9 days | form 000331 | MARKET 11.0% | 09:00 median 7.00 | Matchbook 9.00
    comment: Teardrops won last time out and was third in two runs before that, and he's back quickly after nine days, having run over today's trip and going before.
    DATA: model 12.8% | style Prominent (led 4% of runs) | runs in data 14 | last 3: 7 Nov Southwell (AW) Flat 6f Standard 3/11 fig 50; 23 Nov Newcastle (AW) Flat 6f Standard 3/13 fig 54; 2 Dec Newcastle (AW) Flat 6f Standard 1/14 fig 59
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Solid Bond (hrs_40786172) | 4yo F | 128lb | OR 53 | draw 3 | jockey Cieren Fallon | trainer Tony Carroll (14d 3/55) | headgear - | last run 4 days | form 077485 | MARKET 10.6% | 09:00 median 8.00 | Matchbook 8.80
    comment: Solid Bond is yet to win in her last six starts, finishing fifth last time out, and her best recent effort is a fourth three starts back.
    DATA: model 7.8% | style Held up (led 3% of runs) | runs in data 11 | last 3: 20 Nov Wolverhampton (AW) Flat 6f Standard 4/13 fig 53; 26 Nov Chelmsford (AW) Flat 6f Standard 8/11 fig 43; 7 Dec Lingfield (AW) Flat 6f Standard 5/11 fig 51
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 53, 4 lb below field average; Course: hold-up horses have won 0.6× their fair share at 5f here
- One For Harvey (hrs_43002491) | 4yo F | 134lb | OR 59 | draw 9 | jockey Sean Levey | trainer Clare Hobson (14d 0/2) | headgear - | last run 19 days | form -54135 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 9.40
    comment: The main risk is a fifth last time out, plus 134 lb from stall nine.
    DATA: model 17.1% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 17 Sep Southwell Flat 5f Standard 1/12; 22 Oct Southwell (AW) Flat 5f Standard 3/11 fig 62; 22 Nov Lingfield (AW) Flat 5f Standard 5/10 fig 55
    DATA for: Best recent form figure 62, 5 lb above field average; Official rating 59, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
- Until Dawn (hrs_42451892) | 4yo F | 130lb | OR 55 | draw 10 | jockey Tom Eaves | trainer Alan Brown (14d 0/6) | headgear - | last run 7 days | form 736778 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 9.80
    comment: Until Dawn is yet to win in her last six starts, with an eighth last time out and a third five starts back her only finish in the first three, though she has run over today's trip and going and is back quickly after seven days.
    DATA: model 7.8% | style Leader (led 57% of runs) | runs in data 6 | last 3: 27 May Beverley Flat 5f Good To Firm 7/9; 25 Nov Newcastle (AW) Flat 5f Standard 7/14 fig 53; 4 Dec Newcastle (AW) Flat 5f Standard 8/14 fig 57
    DATA for: Course: front-runners have won 1.3× their fair share at 5f here
    DATA against: Poor recent finishing positions
- Winter Crown (hrs_30151303) | 6yo G | 131lb | OR 56 | draw 2 | jockey Billy Garritty | trainer Liam Bailey (14d 0/9) | headgear p | last run 35 days | form 867537 | MARKET 9.1% | 09:00 median 8.50 | Matchbook 11.00
    comment: Winter Crown is winless in his last six, though a third two starts back shows he can get involved, and he has run over today's trip and going.
    DATA: model 5.7% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 27 Oct Catterick Flat 6f Soft 5/10 fig 56; 30 Oct Newcastle (AW) Flat 6f Standard 3/11 fig 57; 6 Nov Newcastle (AW) Flat 6f Standard 7/14 fig 56
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Starsong (hrs_25938808) | 7yo M | 131lb | OR 56 | draw 12 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 6/27) | headgear p | last run 15 days | form 552041 | MARKET 7.6% | 09:00 median 9.00 | Matchbook 15.00
    comment: Starsong won last time out and ran just 15 days ago, so she arrives fresh and in form, with a fourth two starts back before that.
    DATA: model 10.6% | style Prominent (led 8% of runs) | runs in data 11 | last 3: 16 Aug Southwell Flat 6.1f Standard 10/14; 2 Sep Bath Flat 5.7f Good 4/8; 26 Nov Chelmsford (AW) Flat 6f Standard 1/12 fig 68
    DATA for: Best recent form figure 68, 11 lb above field average; Recent figures 12 lb above its current mark (looks well handicapped); Trainer 22% wins (6/27), last 14 days; Has won at this trip or further
    DATA against: Aged 7, older than most of this field
- Kohana Girl (hrs_36986257) | 5yo M | 126lb | OR 51 | draw 5 | jockey Marco Ghiani | trainer J. R. Jenkins (14d 1/3) | headgear p | last run 34 days | form 5-5333 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 18.00
    comment: She has run over today's trip and going, but 126 lb from stall five is a lot to ask after 34 days off.
    DATA: model 5.8% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 6 Oct Southwell Flat 5f Standard 3/11; 20 Oct Yarmouth Flat 5f Soft 3/6 fig 42; 7 Nov Southwell (AW) Flat 5f Standard 3/9 fig 48
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 48, 9 lb below field average
- Express Train (hrs_49012838) | 4yo G | 129lb | OR 54 | draw 1 | jockey Robert Havlin | trainer Richard Phillips (14d 0/6) | headgear - | last run 19 days | form 075458 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 22.00
    comment: The main risk is a fading profile, with an eighth last time out.
    DATA: model 4.7% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 1 Sep Wolverhampton Flat 6.1f Standard 4/11; 26 Oct Kempton (AW) Flat 6f Standard / Slow 5/12 fig 62; 22 Nov Lingfield (AW) Flat 5f Standard 8/10 fig 48
    DATA for: Best recent form figure 62, 5 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped)
- Crypto Quest (hrs_24456215) | 7yo G | 127lb | OR 52 | draw 6 | jockey Kieran O'Neill | trainer Scott Dixon (14d 4/20) | headgear - | last run 11 days | form 720409 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 50.00
    comment: Crypto Quest is hard to fancy, having finished ninth last time out and yet to win in his last six starts, with just a second five starts back to shout about.
    DATA: model 4.0% | style Leader (led 38% of runs) | runs in data 8 | last 3: 22 Oct Southwell (AW) Flat 5f Standard 4/11 fig 55; 25 Nov Newcastle (AW) Flat 5f Standard 14/14 fig 20; 30 Nov Wolverhampton (AW) Flat 5f Standard 9/10 fig 39
    DATA for: Trainer 20% wins (4/20), last 14 days; Course: front-runners have won 1.3× their fair share at 5f here
    DATA against: Aged 7, older than most of this field
- Surprise Again (hrs_43951026) | 4yo G | 121lb | OR 42 | draw 7 | jockey Ethan Tindall(5) | trainer J. R. Jenkins (14d 1/3) | headgear t | last run 131 days | form 007-87 | MARKET 1.0% | 09:00 median 51.00 | Matchbook 240.00
    comment: Winless in his last five, with a seventh last time out and a string of unplaced efforts behind it, this gelding is hard to fancy after a 131-day absence.
    DATA: model 0.7% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 3 Jun Nottingham Flat 6.1f Good 8/9; 2 Aug Yarmouth Flat 5.2f Good To Firm 7/7
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 42, 12 lb below field average; Returns from a 131-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 5:30 Southwell (AW) | race_id rac_32307237924 | Midnite Its Actually Pretty Good Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 1m4f15y | going Standard | AW | 6 runners | rating band 0-85 | age 3yo+
DATA pace: Lone leader - One Horse Town is the only habitual front-runner and may be allowed an easy lead.
- Nolton Cross (hrs_27535627) | 7yo G | 142lb | OR 82 | draw 3 | jockey Hector Crouch | trainer Hugo Palmer (14d 1/11) | headgear p | last run 10 days | form 255351 | MARKET 32.3% | 09:00 median 2.75 | Matchbook 3.00
    DATA: model 24.8% | style Prominent (led 29% of runs) | runs in data 13 | last 3: 2 Oct Wolverhampton Flat 12.2f Standard 3/5; 5 Nov Southwell (AW) Flat 12f Standard 5/9 fig 80; 1 Dec Wolverhampton (AW) Flat 12f Standard 1/6 fig 90
    DATA for: Best recent form figure 90, 15 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Wonder (hrs_36665125) | 5yo G | 136lb | OR 80 | draw 5 | jockey Taryn Langley(5) | trainer James Fanshawe (14d 0/6) | headgear p | last run 17 days | form 223564 | MARKET 20.5% | 09:00 median 4.50 | Matchbook 4.60
    DATA: model 13.6% | style Prominent (led 8% of runs) | runs in data 8 | last 3: 16 Aug Southwell Flat 12.1f Standard 5/12; 14 Oct Kempton (AW) Flat 11f Standard / Slow 6/13 fig 81; 24 Nov Wolverhampton (AW) Flat 14f Standard 4/9 fig 75
    DATA for: Best recent form figure 81, 6 lb above field average; Has won at this trip or further
- Charging Thunder (hrs_24676169) | 8yo G | 140lb | OR 84 | draw 6 | jockey Christian Howarth(3) | trainer James Owen (14d 5/38) | headgear p | last run 4 days | form 432126 | MARKET 17.9% | 09:00 median 4.50 | Matchbook 5.80
    comment: The risk is a sixth last time out and a quick turnaround after only four days, carrying 140 lb.
    DATA: model 31.8% | style Held up (led 4% of runs) | runs in data 15 | last 3: 2 Nov Chelmsford (AW) Flat 13.5f Standard 1/6 fig 77; 5 Nov Chelmsford (AW) Flat 16f Standard 2/6 fig 81; 7 Dec Wolverhampton (AW) Flat 16.5f Standard 6/10 fig 79
    DATA for: Best recent form figure 81, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- One Horse Town (hrs_46944660) | 4yo G | 133lb | OR 77 | draw 4 | jockey Pierre-Louis Jamin | trainer Harry Derham (14d 4/25) | headgear - | last run 13 days | form 3316-2 | MARKET 13.9% | 09:00 median 6.50 | Matchbook 7.20
    comment: He has run over today's trip and going and is fresh enough after 13 days, but 133 lb looks a lot to carry.
    DATA: model 12.9% | style Leader (led 38% of runs) | runs in data 7 | last 3: 1 Oct Salisbury Flat 14.2f Soft 2/10; 24 Oct Cheltenham Hurdle 16.5f Good To Soft 3/7 fig 120; 28 Nov Newbury Hurdle 20.5f Good To Soft PU/17
    DATA for: Pace: may get an uncontested lead
- Outback Legend (hrs_63422758) | 3yo G | 129lb | OR 77 | draw 2 | jockey Cieren Fallon | trainer Jamie Insole (14d 0/2) | headgear p (1st time) | last run 44 days | form 63140 | MARKET 13.4% | 09:00 median 7.00 | Matchbook 7.00
    comment: In his favour, he won three starts back, has run over today's trip and carries 129 lb off an official 77.
    DATA: model 9.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 21 May Haydock Flat 11.6f Soft 1/9; 19 Jun Newmarket Flat 12f Good 4/6; 28 Oct Nottingham Flat 14f Soft 10/13 fig 62
    DATA for: Has won at this trip or further; Carries 8 lb less than average; First-time headgear
    DATA against: Best recent form figure 62, 13 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights)
- Skipper (hrs_36234506) | 5yo G | 139lb | OR 83 | draw 1 | jockey Kieran O'Neill | trainer Barry Brennan (14d 1/6) | headgear - | last run 24 days | form 109668 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 60.00
    DATA: model 7.7% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 16 Aug Southwell Flat 7.1f Standard 6/13; 3 Sep Salisbury Flat 8f Good To Soft 6/11; 17 Nov Southwell (AW) Flat 12f Standard 8/11 fig 60
    DATA against: Best recent form figure 60, 15 lb below field average; Recent figures 23 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 6:00 Southwell (AW) | race_id rac_32307239861 | Make The Move To Midnite Maiden Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m3f24y | going Standard | AW | 7 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Super Crown (hrs_58316293) | 3yo C | 133lb | OR - | draw 5 | jockey Cieren Fallon | trainer William Haggas (14d 4/14) | headgear - | wind surgery | last run 83 days | form 45 | MARKET 43.5% | 09:00 median 2.00 | Matchbook 2.22
    DATA: model 15.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 28 Mar Doncaster Flat 10.2f Good To Soft 4/9; 19 Sep Newmarket Flat 10f Good 5/10
    DATA for: Trainer 29% wins (4/14), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sergei Breeze (hrs_56219394) | 3yo G | 133lb | OR 73 | draw 2 | jockey Charlie Tucker(7) | trainer Kathy Turner (14d 1/4) | headgear - | last run 17 days | form 432532 | MARKET 42.8% | 09:00 median 2.10 | Matchbook 2.20
    DATA: model 36.2% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 1 Oct Salisbury Flat 9.9f Soft 5/11; 29 Oct Bath Flat 10f Soft 3/12 fig 77; 24 Nov Lingfield (AW) Flat 12f Standard 2/7 fig 64
    DATA for: Good recent finishing positions
- Camesawconkered (hrs_62457192) | 3yo G | 133lb | OR - | draw 8 | jockey Jonny Peate | trainer Jane Chapple-Hyam (14d 0/4) | headgear - | wind surgery | last run - days | form - | MARKET 5.2% | 09:00 median 15.00 | Matchbook 25.00
    DATA: model 10.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Arjwan (hrs_53476059) | 4yo G | 136lb | OR - | draw 6 | jockey Paddy Bradley | trainer Mark Loughnane (14d 3/20) | headgear - | last run 531 days | form 83- | MARKET 2.7% | 09:00 median 29.00 | Matchbook 50.00
    DATA: model 10.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 531-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Marchmont (hrs_17390826285) | 3yo G | 133lb | OR - | draw 1 | jockey Kaiya Fraser | trainer Harry Eustace (14d 0/4) | headgear - | last run 116 days | form 9 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 3.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Aug Lingfield Flat 8f Standard 9/10
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Returns from a 116-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Reset (hrs_17396780772) | 5yo G | 136lb | OR - | draw 7 | jockey Lewis Edmunds | trainer Edward Smyth-Osbourne (14d 0/4) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 41.00 | Matchbook 65.00
    DATA: model 10.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Corcordium (hrs_17395797223) | 3yo G | 133lb | OR - | draw 4 | jockey Dylan Hogan | trainer Louise Allan (14d 0/1) | headgear - | last run 20 days | form - | MARKET 1.5% | 09:00 median 51.00 | Matchbook 130.00
    DATA: model 12.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Nov Huntingdon NH Flat 16f Good 8/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 6:30 Southwell (AW) | race_id rac_32307241798 | All-Weather Championship Is Back Handicap Stakes
Flat | Class 6 | 1m0f14y | going Standard | AW | 14 runners | rating band 0-60 | age 4yo+
DATA pace: Lone leader - Nakatomi is the only habitual front-runner and may be allowed an easy lead.
- Spent All Me Money (hrs_51308348) | 4yo G | 130lb | OR 55 | draw 10 | jockey Hector Crouch | trainer Hugo Palmer (14d 1/11) | headgear p | last run 7 days | form 000302 | MARKET 28.2% | 09:00 median 2.88 | Matchbook 3.20
    comment: Second last time out and only seven days ago, so he arrives fresh from a promising effort, and he has run over today's trip and going before.
    DATA: model 9.0% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 7 Aug Gowran Park Flat 7f Good 3/12; 9 Sep Cork Flat 7f Good 11/22; 4 Dec Newcastle (AW) Flat 8f Standard 2/13 fig 60
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
- Keats House (hrs_43508556) | 4yo G | 138lb | OR 58 | draw 8 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/11) | headgear - | last run 8 days | form 542231 | MARKET 13.2% | 09:00 median 5.50 | Matchbook 7.40
    comment: Winner last time out and a third two starts back, Keats House is in cracking form and returns just eight days later, having run over today's trip and going before.
    DATA: model 13.2% | style Held up (led 4% of runs) | runs in data 10 | last 3: 8 Oct Ayr Flat 8f Heavy 2/13; 7 Nov Southwell (AW) Flat 8f Standard 3/11 fig 57; 3 Dec Southwell (AW) Flat 8f Standard 1/9 fig 65
    DATA for: Best recent form figure 65, 8 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Mythical Isle (hrs_45095134) | 4yo G | 132lb | OR 52 | draw 7 | jockey Rhys Elliott(5) | trainer Patrick Morris (14d 5/15) | headgear - | last run 8 days | form 623212 | MARKET 12.5% | 09:00 median 6.00 | Matchbook 7.80
    DATA: model 11.0% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 31 Oct Southwell (AW) Flat 8f Standard 2/14 fig 58; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 1/12 fig 55; 3 Dec Southwell (AW) Flat 8f Standard 2/10 fig 52
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Trainer 33% wins (5/15), last 14 days; Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Mr Fustic (hrs_25443551) | 8yo G | 133lb | OR 58 | draw 6 | jockey Marco Ghiani | trainer Andi Brown (14d 0/1) | headgear tp | last run 14 days | form 450422 | MARKET 9.5% | 09:00 median 8.00 | Matchbook 10.00
    comment: Mr Fustic arrives in decent heart after a second last time out and another second two starts back, fresh from a 14-day break, and he has run over today's trip and going.
    DATA: model 10.8% | style Held up (led 4% of runs) | runs in data 8 | last 3: 15 Sep Wolverhampton Flat 8.6f Standard 4/12; 30 Sep Kempton Flat 8f Standard To Slow 2/11; 27 Nov Southwell (AW) Flat 8f Standard 2/13 fig 58
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Montpellier Green (hrs_39960333) | 4yo G | 123lb | OR 48 | draw 5 | jockey Edward Greatrex | trainer Ian Williams (14d 2/19) | headgear p | last run 18 days | form 0-8565 | MARKET 8.4% | 09:00 median 9.50 | Matchbook 11.00
    comment: On the plus side, he's fresh enough after 18 days and has run over today's trip and going.
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 4 | last 3: 2 Oct Wolverhampton Flat 6.1f Standard 5/10; 6 Nov Newcastle (AW) Flat 6f Standard 6/14 fig 49; 23 Nov Wolverhampton (AW) Flat 7f Standard 5/11 fig 47
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 49, 8 lb below field average; Official rating 48, 7 lb below field average
- Teggy Lasso (hrs_44939573) | 4yo G | 127lb | OR 52 | draw 4 | jockey Jason Watson | trainer Michael Appleby (14d 6/27) | headgear ht | last run 11 days | form 344555 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 16.50
    comment: Teggy Lasso is yet to win in his last six, though three straight fifth-place finishes show he's consistent, and he's fresh from a run 11 days ago having been over today's trip and going before.
    DATA: model 5.6% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 7 Nov Southwell (AW) Flat 7f Standard 5/12 fig 53; 24 Nov Lingfield (AW) Flat 7f Standard 5/11 fig 47; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 5/12 fig 49
    DATA for: Trainer 22% wins (6/27), last 14 days
- Age of Baroque (hrs_37208045) | 5yo G | 134lb | OR 59 | draw 14 | jockey Lewis Edmunds | trainer Jessica Macey (14d 0/5) | headgear t | last run 34 days | form 240023 | MARKET 4.1% | 09:00 median 19.00 | Matchbook 25.00
    comment: Age of Baroque arrives with a third last time out and a second two starts back, and he has run over today's trip and on this going before.
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 2 Oct Newcastle Flat 7.1f Standard 10/13; 19 Oct Southwell (AW) Flat 7f Standard 2/9 fig 65; 7 Nov Southwell (AW) Flat 7f Standard 3/12 fig 61
    DATA for: Best recent form figure 65, 8 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
- King of York (hrs_24665193) | 7yo G | 139lb | OR 60 | draw 1 | jockey Kieran O'Neill | trainer Scott Dixon (14d 4/20) | headgear b | last run 8 days | form 089671 | MARKET 3.7% | 09:00 median 17.00 | Matchbook 34.00
    comment: Fresh from a win last time out just eight days ago, King of York has run over today's trip and going, but a seventh, sixth, ninth and eighth in the four runs before that temper the enthusiasm.
    DATA: model 7.9% | style Held up (led 3% of runs) | runs in data 12 | last 3: 8 Oct Southwell Flat 8.1f Standard 6/12; 17 Oct Southwell (AW) Flat 7f Standard 7/9 fig 54; 3 Dec Southwell (AW) Flat 8f Standard 1/10 fig 60
    DATA for: Official rating 60, 5 lb above field average; Trainer 20% wins (4/20), last 14 days; Has won at this trip or further
    DATA against: Carries 8 lb more than average
- Rua Mor (hrs_56843682) | 4yo G | 135lb | OR 60 | draw 12 | jockey Jonny Peate | trainer Sam England (14d 4/11) | headgear - | last run 21 days | form 583805 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 26.00
    comment: The risk is that he is yet to win in his last six starts, carrying 135 lb from stall 12.
    DATA: model 4.0% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 12 Oct Newcastle Flat 8f Standard 8/13; 26 Oct Redcar Flat 7f Heavy 12/12 fig 33; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 5/12 fig 58
    DATA for: Official rating 60, 5 lb above field average; Trainer 36% wins (4/11), last 14 days
- We've Got This (hrs_40919739) | 4yo F | 133lb | OR 58 | draw 13 | jockey Jason Hart | trainer Ivan Furtado (14d 2/14) | headgear t | last run 53 days | form 735925 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 30.00
    DATA: model 8.8% | style Prominent (led 8% of runs) | runs in data 8 | last 3: 9 Sep Redcar Flat 8f Good 9/19; 2 Oct Newcastle Flat 10.2f Standard 2/10; 19 Oct Southwell (AW) Flat 11f Standard 5/9 fig 49
    DATA against: Best recent form figure 49, 8 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Big Alex Walmsley (hrs_46697784) | 4yo G | 127lb | OR 52 | draw 3 | jockey George Wood | trainer Mrs Ilka Gansera-Leveque (14d 0/0) | headgear tp (1st time) | last run 64 days | form 335440 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 32.00
    comment: Big Alex Walmsley has been consistent without a win, with a third six starts back and fourth places two and three starts back, but he was unplaced last time and returns after 64 days off.
    DATA: model 3.6% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 30 Aug Yarmouth Flat 8f Good To Soft 4/5; 26 Sep Southwell Flat 8.1f Standard 4/14; 8 Oct Southwell Flat 8.1f Standard 11/12
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -4.7% vs that field (faded)
- Sovereign Class (hrs_48818924) | 4yo F | 122lb | OR 47 | draw 11 | jockey Laura Pearson | trainer Grant Tuer (14d 1/5) | headgear - | last run 7 days | form 006265 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 44.00
    comment: Winless in her last six, Sovereign Class was only fifth last time and sixth the run before, which makes her hard to fancy, though a second three starts back shows she can go close.
    DATA: model 6.4% | style Held up (led 3% of runs) | runs in data 8 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 2/12 fig 62; 25 Nov Newcastle (AW) Flat 7f Standard 6/12 fig 45; 4 Dec Newcastle (AW) Flat 8f Standard 5/12 fig 48
    DATA for: Best recent form figure 62, 5 lb above field average; Recent figures 15 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days; Carries 9 lb less than average
    DATA against: Official rating 47, 8 lb below field average
- Assessment (hrs_27372471) | 7yo G | 135lb | OR 60 | draw 2 | jockey Darragh O'Sullivan(7) | trainer Des Donovan (14d 0/3) | headgear t | last run 16 days | form 209/00 | MARKET 1.0% | 09:00 median 51.00 | Matchbook 190.00
    DATA: model 4.5% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 16 Nov Wolverhampton (AW) Flat 7f Standard 11/11 fig 24; 25 Nov Kempton (AW) Flat 7f Standard / Slow 12/13 fig 43
    DATA for: Official rating 60, 5 lb above field average
    DATA against: Best recent form figure 43, 14 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- Nakatomi (hrs_43796501) | 4yo G | 122lb | OR 47 | draw 9 | jockey Rowan Scott | trainer Alan Brown (14d 0/6) | headgear b | last run 165 days | form 56328P | MARKET 1.0% | 09:00 median 51.00 | Matchbook 220.00
    comment: Nakatomi is hard to fancy after being pulled up last time out and returning from a 165-day break, with an eighth two starts back and no win in his last six outings.
    DATA: model 1.9% | style Leader (led 38% of runs) | runs in data 9 | last 3: 15 May Hamilton Flat 8.3f Good 2/8; 6 Jun Musselburgh Flat 8f Good 8/11; 29 Jun Pontefract Flat 8f Good PU/9
    DATA for: Carries 9 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 47, 8 lb below field average; Returns from a 165-day break

## 7:00 Southwell (AW) | race_id rac_32307243735 | AWC Finals Day At Newcastle 26th March EBF Fillies' Novice Stakes (GBB Race)
Flat | Class 3 | 0m7f15y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 4 of 9 runners.
- Ruby Sands (hrs_62169233) | 2yo F | 128lb | OR 77 | draw 2 | jockey Hector Crouch | trainer Ollie Sangster (14d 2/16) | headgear - | last run 18 days | form 33282 | MARKET 35.6% | 09:00 median 2.38 | Matchbook 2.64
    DATA: model 17.8% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 10 Oct Southwell Flat 7.1f Standard 2/9; 31 Oct Newmarket Flat 8f Good To Soft 8/11 fig 71; 23 Nov Newcastle (AW) Flat 7f Standard 2/9 fig 74
    DATA for: Best recent form figure 74, 14 lb above field average; Good recent finishing positions
- Lady Franklin (hrs_17396726536) | 2yo F | 128lb | OR - | draw 8 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 2/10) | headgear - | last run - days | form - | MARKET 27.8% | 09:00 median 3.00 | Matchbook 3.40
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Azayna (hrs_17396202950) | 2yo F | 128lb | OR - | draw 6 | jockey Callum Rodriguez | trainer Owen Burrows (14d 1/11) | headgear - | last run - days | form - | MARKET 16.9% | 09:00 median 5.00 | Matchbook 5.50
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Tootgarook (hrs_17395456162) | 2yo F | 128lb | OR - | draw 3 | jockey Harry Davies | trainer Simon Crisford (14d 1/9) | headgear - | last run 25 days | form 0 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 14.00
    DATA: model 9.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 16 Nov Wolverhampton (AW) Flat 6f Standard 10/13 fig 46
    DATA against: Best recent form figure 46, 14 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Florist (hrs_17396582602) | 2yo F | 128lb | OR - | draw 7 | jockey George Downing | trainer Ed Walker (14d 1/13) | headgear - | last run - days | form - | MARKET 4.0% | 09:00 median 17.00 | Matchbook 34.00
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Aloisi Star (hrs_17395448861) | 2yo F | 128lb | OR - | draw 5 | jockey Clifford Lee | trainer K. R. Burke (14d 1/7) | headgear - | last run 25 days | form 6 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 30.00
    DATA: model 16.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 16 Nov Wolverhampton (AW) Flat 6f Standard 6/13 fig 54
    DATA against: Best recent form figure 54, 6 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Banner Babe (hrs_17392255195) | 2yo F | 128lb | OR - | draw 1 | jockey Jack Callan | trainer George Boughey (14d 2/26) | headgear - | last run 8 days | form 86 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 65.00
    DATA: model 12.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 23 Nov Newcastle (AW) Flat 7f Standard 8/9 fig 64; 3 Dec Chelmsford (AW) Flat 8f Standard 6/9 fig 52
    DATA for: Best recent form figure 64, 4 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Saxy Lass (hrs_64621613) | 2yo F | 128lb | OR - | draw 9 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/11) | headgear - | last run 211 days | form 0 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 7.8% | style Unknown | runs in data 1 | last 3: 14 May York Flat 6f Good 12/15
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly)
    DATA against: Returns from a 211-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Monk Fryston (hrs_17396645182) | 2yo F | 128lb | OR - | draw 4 | jockey Tom Eaves | trainer Ivan Furtado (14d 2/14) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 51.00 | Matchbook 110.00
    DATA: model 9.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 7:30 Southwell (AW) | race_id rac_32307245672 | AWC Season 14 Has Begun Handicap Stakes
Flat | Class 4 | 0m7f15y | going Standard | AW | 11 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- On The Inlet (hrs_53240824) | 3yo G | 127lb | OR 72 | draw 5 | jockey Cieren Fallon | trainer James Owen (14d 5/38) | headgear - | last run 67 days | form 533040 | MARKET 25.1% | 09:00 median 3.25 | Matchbook 3.80 | CHECK (skip line 3.09)
    comment: On The Inlet has twice finished third in his last six starts and has run over today's trip and going, but he is winless in that spell, unplaced last time and returns after 67 days off.
    DATA: model 5.1% | style Midfield (led 8% of runs) | runs in data 9 | last 3: 11 Sep Doncaster Flat 10.2f Good 13/17; 28 Sep Brighton Flat 8f Good To Firm 4/10; 5 Oct Pontefract Flat 8f Good 11/13
    DATA for: Has won at this trip or further
- Seoul Force (hrs_52862537) | 3yo G | 133lb | OR 78 | draw 8 | jockey Rowan Scott | trainer Phillip Makin (14d 1/5) | headgear - | last run 13 days | form 541-61 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 6.80
    comment: Seoul Force arrives in good heart, a winner last time out and again three starts back, with just 13 days since his last run and experience of both today's trip and the going.
    DATA: model 17.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 23 May Curragh Flat 7f Good 6/13; 28 Nov Southwell (AW) Flat 7f Standard 1/10 fig 75
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Down To The Kid (hrs_25908813) | 7yo G | 137lb | OR 82 | draw 2 | jockey Jason Hart | trainer Michael Herrington (14d 2/4) | headgear - | last run 24 days | form 122600 | MARKET 10.6% | 09:00 median 7.50 | Matchbook 9.40
    comment: Down To The Kid has been unplaced in his last two outings after a sixth three starts back, though two seconds before that show his level, and he has run over today's trip and going.
    DATA: model 3.8% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 25 Apr Southwell Flat 7.1f Standard 6/9; 29 Oct Southwell (AW) Flat 7f Standard 12/14 fig 69; 17 Nov Southwell (AW) Flat 8f Standard 13/13 fig 62
    DATA for: Official rating 82, 6 lb above field average; Has won at this trip or further
    DATA against: Best recent form figure 69, 7 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -3.9% vs that field (faded); Poor recent finishing positions; Carries 6 lb more than average
- Pietro (hrs_41189743) | 4yo G | 134lb | OR 79 | draw 9 | jockey George Wood | trainer James Fanshawe (14d 0/6) | headgear p | last run 18 days | form 307334 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 9.60
    comment: He is yet to win in his last six, though, which is the one concern for a gelding carrying 134 lb from draw 9.
    DATA: model 19.5% | style Held up (led 4% of runs) | runs in data 7 | last 3: 13 Sep Doncaster Flat 6.5f Good 3/13; 20 Oct Yarmouth Flat 7f Soft 3/9 fig 77; 23 Nov Wolverhampton (AW) Flat 7f Standard 4/10 fig 78
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Feel The Need (hrs_30941645) | 6yo G | 132lb | OR 77 | draw 10 | jockey Sean Levey | trainer Michael Herrington (14d 2/4) | headgear - | last run 34 days | form 721629 | MARKET 9.4% | 09:00 median 9.00 | Matchbook 10.00
    comment: Feel The Need makes plenty of appeal, with a second two starts back and a win four starts back in his last six, and he has run over today's trip and going before. The main risk is a ninth last time out, after 34 days off, while carrying 132 lb from draw 10.
    DATA: model 11.1% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 9 Oct York Flat 7f Good To Soft 6/20; 24 Oct Doncaster Flat 7f Heavy 2/12 fig 86; 7 Nov Doncaster Flat 7f Good To Soft 9/12 fig 62
    DATA for: Best recent form figure 86, 10 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Has won at this trip or further
- Royal County Glory (hrs_55484499) | 3yo G | 133lb | OR 78 | draw 7 | jockey Hector Crouch | trainer Jack Jones (14d 2/4) | headgear - | last run 59 days | form 211911 | MARKET 9.1% | 09:00 median 8.50 | Matchbook 11.00
    comment: Four wins in his last six starts, including last time out, is a real positive, and he has run over today's trip and going.
    DATA: model 20.8% | style Held up (led 8% of runs) | runs in data 10 | last 3: 28 Sep Brighton Flat 7f Good To Firm 9/10; 7 Oct Kempton Flat 7f Standard To Slow 1/14; 13 Oct Wolverhampton Flat 7.2f Standard 1/6
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Cargin Bhui (hrs_37220113) | 5yo G | 126lb | OR 71 | draw 4 | jockey William Pyle | trainer David & Nicola Barron (14d 0/3) | headgear - | last run 37 days | form 550557 | MARKET 8.3% | 09:00 median 10.00 | Matchbook 11.50
    comment: Cargin Bhui has been consistent without a win, finishing a fifth three starts back and a seventh last time out, and he has run over today's trip and going before.
    DATA: model 4.9% | style Held up (led 4% of runs) | runs in data 12 | last 3: 5 Oct Pontefract Flat 6f Good 5/12; 24 Oct Doncaster Flat 7f Heavy 5/13 fig 81; 4 Nov Musselburgh Flat 7f Soft 7/12 fig 66
    DATA for: Best recent form figure 81, 5 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Shihoku (hrs_36207388) | 5yo G | 129lb | OR 74 | draw 6 | jockey Christian Howarth(3) | trainer James Owen (14d 5/38) | headgear tp | last run 11 days | form 470846 | MARKET 8.0% | 09:00 median 11.00 | Matchbook 11.50
    comment: Shihoku is winless in his last six, though he has finished fourth twice in that spell and is back quickly after 11 days, having run over today's trip and going before.
    DATA: model 6.9% | style Held up (led 5% of runs) | runs in data 6 | last 3: 18 Jun Yarmouth Flat 8f Good To Firm 8/9; 18 Nov Kempton (AW) Flat 7f Standard / Slow 4/12 fig 78; 30 Nov Kempton (AW) Flat 6f Standard / Slow 6/11 fig 69
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Eligible (hrs_14985145) | 10yo G | 131lb | OR 76 | draw 3 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/11) | headgear - | last run 167 days | form 688400 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 42.00
    comment: Eligible is hard to fancy, winless in his last six with a fourth three starts back his best finish, and he returns after 167 days off, having been unplaced in his last two.
    DATA: model 2.0% | style Held up (led 8% of runs) | runs in data 8 | last 3: 26 May Redcar Flat 8f Good To Firm 4/6; 12 Jun York Flat 7f Good 10/20; 27 Jun York Flat 7.9f Good 13/14
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Returns from a 167-day break; Pace: steady gallop likely, hard to come from off the pace
- Documenting (hrs_6307259) | 13yo G | 131lb | OR 76 | draw 11 | jockey Alistair Rawlinson | trainer Kevin & Lauren Frost (14d 0/9) | headgear - | last run 37 days | form 201082 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 48.00
    comment: Documenting was second last time out and has a win four starts back, and he has run over today's distance and going before.
    DATA: model 4.9% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 2 Oct Ascot Flat 7f Good To Firm 12/18; 19 Oct Wolverhampton (AW) Flat 7f Standard 8/12 fig 68; 4 Nov Kempton (AW) Flat 7f Standard / Slow 2/11 fig 80
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Aged 13, older than most of this field
- Regal Desire (hrs_64388723) | 3yo F | 125lb | OR 70 | draw 1 | jockey Jason Watson | trainer Brian Ellison (14d 0/9) | headgear p (1st time) | last run 42 days | form 22989 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 110.00
    comment: Regal Desire is hard to fancy after finishing ninth last time out, an eighth two starts back and a ninth three starts back, though she was second four and five starts back and has run over today's trip and going.
    DATA: model 3.2% | style Held up (led 5% of runs) | runs in data 5 | last 3: 5 Sep Newcastle Flat 7.1f Standard 9/9; 5 Oct Pontefract Flat 8f Good 8/13; 30 Oct Newcastle (AW) Flat 8f Standard 9/10 fig 62
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Best recent form figure 62, 14 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 70, 6 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 8:00 Southwell (AW) | race_id rac_32307247609 | AW Trials Day - Lingfield 2nd Jan 2027 Handicap Stakes
Flat | Class 5 | 0m6f16y | going Standard | AW | 4 runners | rating band 0-75 | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Head For Freedom (hrs_52710343) | 3yo G | 123lb | OR 57 | draw 3 | jockey Joanna Mason | trainer Michael Appleby (14d 6/27) | headgear - | last run 8 days | form 588221 | MARKET 43.3% | 09:00 median 2.10 | Matchbook 2.24
    comment: Head For Freedom arrives in cracking heart, a winner last time out, then a second two starts back and another second three starts back, and he's back quickly after only eight days.
    DATA: model 23.2% | style Held up (led 3% of runs) | runs in data 9 | last 3: 8 Oct Ayr Flat 7.2f Heavy 2/10; 26 Oct Redcar Flat 7f Heavy 2/12 fig 63; 3 Dec Southwell (AW) Flat 6f Standard 1/13 fig 64
    DATA for: Recent figures 7 lb above its current mark (looks well handicapped); Trainer 22% wins (6/27), last 14 days; Last-run finishing speed +3.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 64, 5 lb below field average; Official rating 57, 11 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Come On Over (hrs_53294451) | 3yo G | 135lb | OR 75 | draw 1 | jockey Conor Whiteley(5) | trainer David O'Meara (14d 2/16) | headgear b (1st time) | last run 8 days | form 222683 | MARKET 27.8% | 09:00 median 3.25 | Matchbook 3.50
    comment: Fit after just eight days off, Come On Over was third last time out and has finished second three times in his last six, while he has run over today's trip and on this going before.
    DATA: model 30.9% | style Prominent (led 29% of runs) | runs in data 16 | last 3: 22 Oct Southwell (AW) Flat 6f Standard 6/9 fig 73; 19 Nov Newcastle (AW) Flat 5f Standard 8/14 fig 70; 3 Dec Chelmsford (AW) Flat 6f Standard 3/6 fig 78
    DATA for: Best recent form figure 78, 9 lb above field average; Official rating 75, 7 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Carries 5 lb more than average
- Arishka's Dream (hrs_58196719) | 3yo G | 132lb | OR 72 | draw 2 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 6/27) | headgear - | last run 70 days | form 228872 | MARKET 18.1% | 09:00 median 5.00 | Matchbook 5.40
    comment: The main risk is a 70-day absence, and he is yet to win in recent starts while carrying 132 lb.
    DATA: model 16.9% | style Prominent (led 8% of runs) | runs in data 8 | last 3: 4 Jun Ffos Las Flat 5f Good To Soft 8/8; 18 Aug Wolverhampton Flat 6.1f Standard 7/8; 2 Oct Wolverhampton Flat 6.1f Standard 2/10
    DATA for: Trainer 22% wins (6/27), last 14 days; Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further
- Tactical Blitz (hrs_50434160) | 3yo G | 129lb | OR 69 | draw 4 | jockey Billy Garritty | trainer Liam Bailey (14d 0/9) | headgear b | last run 9 days | form 786156 | MARKET 10.8% | 09:00 median 8.50 | Matchbook 9.20
    comment: The risk is a burden of 129 lb after finishing fifth and sixth in his last two.
    DATA: model 28.9% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 30 Oct Newcastle (AW) Flat 6f Standard 1/9 fig 65; 6 Nov Newcastle (AW) Flat 6f Standard 5/14 fig 63; 2 Dec Newcastle (AW) Flat 6f Standard 6/11 fig 64
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 65, 4 lb below field average; Trainer 0 wins from 9 runs, last 14 days

## 8:30 Southwell (AW) | race_id rac_32307249546 | Southwell Racecourse Handicap Stakes
Flat | Class 6 | 0m7f14y | going Standard | AW | 11 runners | rating band 0-65 | age 3yo+
DATA pace: Even - Two likely leaders (Glorious Kitty, Girls Allowed). A fair, even gallop is most likely.
- Newsreader (hrs_35714399) | 5yo G | 134lb | OR 64 | draw 4 | jockey Marco Ghiani | trainer Tony Carroll (14d 3/55) | headgear - | last run 25 days | form 645526 | MARKET 29.6% | 09:00 median 2.75 | Matchbook 3.05
    comment: Newsreader has been consistent without a win, with a second two starts back the pick of his recent finishes, and he has run over today's trip and going before after a 25-day break.
    DATA: model 18.4% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 26 Sep Southwell Flat 7.1f Standard 5/12; 20 Oct Newcastle (AW) Flat 7f Standard 2/14 fig 68; 16 Nov Wolverhampton (AW) Flat 7f Standard 6/11 fig 68
    DATA for: Best recent form figure 68, 13 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 64, 8 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Carries 7 lb more than average
- North View (hrs_35864402) | 5yo G | 135lb | OR 65 | draw 3 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 3/55) | headgear b | last run 17 days | form 607853 | MARKET 15.4% | 09:00 median 5.50 | Matchbook 5.90
    comment: The main risk is a yard out of form, with just 3 from 55 in the last 14 days.
    DATA: model 5.4% | style Held up (led 3% of runs) | runs in data 16 | last 3: 19 Oct Southwell (AW) Flat 6f Standard 8/10 fig 53; 5 Nov Southwell (AW) Flat 6f Standard 5/9 fig 62; 24 Nov Lingfield (AW) Flat 8f Standard 3/12 fig 65
    DATA for: Best recent form figure 65, 10 lb above field average; Official rating 65, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average
- Shaw Park (hrs_33165104) | 7yo G | 133lb | OR 63 | draw 2 | jockey Kieran O'Neill | trainer Scott Dixon (14d 4/20) | headgear p | last run 9 days | form 323489 | MARKET 14.4% | 09:00 median 5.50 | Matchbook 6.60
    comment: The risk is his form tailing off, a ninth last time and an eighth two starts back.
    DATA: model 11.1% | style Prominent (led 3% of runs) | runs in data 13 | last 3: 24 Oct Southwell (AW) Flat 7f Standard 4/14 fig 66; 2 Nov Chelmsford (AW) Flat 7f Standard 8/13 fig 57; 2 Dec Southwell (AW) Flat 8f Standard 9/12 fig 53
    DATA for: Best recent form figure 66, 11 lb above field average; Official rating 63, 7 lb above field average; Trainer 20% wins (4/20), last 14 days
    DATA against: Carries 6 lb more than average
- Glorious Kitty (hrs_41305166) | 4yo F | 135lb | OR 65 | draw 9 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/11) | headgear - | last run 24 days | form 264867 | MARKET 11.3% | 09:00 median 7.00 | Matchbook 8.40
    comment: The risk is form, as she is winless in her last six and has finished seventh last time out.
    DATA: model 6.9% | style Leader (led 43% of runs) | runs in data 10 | last 3: 18 Sep Ayr Flat 8f Soft 8/11; 6 Oct Southwell Flat 7.1f Standard 6/10; 17 Nov Southwell (AW) Flat 7f Standard 7/9 fig 55
    DATA for: Official rating 65, 9 lb above field average; Has won at this trip or further
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 8 lb more than average
- Girls Allowed (hrs_55700939) | 3yo F | 132lb | OR 62 | draw 6 | jockey Dylan Hogan | trainer Julia & Shelley Birkett (14d 0/2) | headgear - | last run 18 days | form 290113 | MARKET 9.2% | 09:00 median 8.50 | Matchbook 10.50
    comment: Girls Allowed arrives in good heart, a third last time out, and a winner two starts back and again three starts back, and she has run over today's trip and going before.
    DATA: model 26.6% | style Leader (led 63% of runs) | runs in data 8 | last 3: 9 Oct Kempton Flat 8f Standard To Slow 1/13; 28 Oct Kempton (AW) Flat 8f Standard / Slow 1/10 fig 71; 23 Nov Wolverhampton (AW) Flat 7f Standard 3/11 fig 61
    DATA for: Best recent form figure 71, 16 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Official rating 62, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Mickey Mongoose (hrs_30151296) | 6yo G | 116lb | OR 45 | draw 13 | jockey Duran Fentiman | trainer Olly Williams (14d 0/2) | headgear b | last run 9 days | form 064463 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 16.50
    comment: Mickey Mongoose is winless in his last six, though a third last time out, just nine days ago, shows he is in some heart, and he has run over today's trip and going.
    DATA: model 5.8% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 4/13 fig 48; 25 Nov Newcastle (AW) Flat 7f Standard 6/10 fig 37; 2 Dec Southwell (AW) Flat 7f Standard 3/11 fig 46
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Best recent form figure 48, 7 lb below field average; Official rating 45, 11 lb below field average
- Rovinia (hrs_45921596) | 4yo F | 120lb | OR 50 | draw 10 | jockey Rhys Elliott(5) | trainer Roger Teal (14d 2/12) | headgear - | last run 15 days | form 353236 | MARKET 4.0% | 09:00 median 17.00 | Matchbook 30.00
    comment: Rovinia has hit the frame four times in her last six, including a second three starts back, and she's fresh after 15 days with experience of today's trip and going.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 3 Nov Wolverhampton (AW) Flat 7f Standard 2/10 fig 50; 24 Nov Lingfield (AW) Flat 7f Standard 3/13 fig 49; 26 Nov Chelmsford (AW) Flat 7f Standard 6/12 fig 49
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 50, 5 lb below field average; Official rating 50, 6 lb below field average
- Beatrice Briannie (hrs_17394098176) | 3yo F | 123lb | OR 53 | draw 12 | jockey Jason Watson | trainer Michael Appleby (14d 6/27) | headgear - | last run 13 days | form 544 | MARKET 3.2% | 09:00 median 21.00 | Matchbook 40.00
    comment: Beatrice Briannie is winless in her last three, finishing fourth last time out, a fourth two starts back and a fifth three starts back, so she is hard to fancy.
    DATA: model 5.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 22 Oct Southwell (AW) Flat 6f Standard 5/8 fig 45; 20 Nov Wolverhampton (AW) Flat 5f Standard 4/5 fig 41; 28 Nov Southwell (AW) Flat 8f Standard 4/8 fig 48
    DATA for: Trainer 22% wins (6/27), last 14 days
    DATA against: Best recent form figure 48, 7 lb below field average
- Brother Dave (hrs_35015533) | 6yo G | 116lb | OR 46 | draw 11 | jockey Cam Hardie | trainer Ruth Carr (14d 1/16) | headgear - | last run 9 days | form 336986 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 40.00
    comment: Brother Dave is hard to fancy, having finished sixth last time out, an eighth two starts back and a ninth three starts back, and he is winless in his last six.
    DATA: model 2.2% | style Held up (led 3% of runs) | runs in data 9 | last 3: 28 Apr Southwell Flat 7.1f Standard 9/12; 29 Oct Southwell (AW) Flat 7f Standard 8/12 fig 44; 2 Dec Southwell (AW) Flat 7f Standard 6/11 fig 42
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further; Carries 11 lb less than average
    DATA against: Best recent form figure 44, 11 lb below field average; Official rating 46, 10 lb below field average; Poor recent finishing positions
- Sweet Lord (hrs_51736041) | 3yo G | 132lb | OR 62 | draw 5 | jockey Taylor Fisher | trainer Billy Aprahamian (14d 1/3) | headgear t | wind surgery | last run 223 days | form 97745- | MARKET 2.4% | 09:00 median 26.00 | Matchbook 60.00
    comment: Fifth last time out and a fourth two starts back suggest Sweet Lord is edging in the right direction, and he has run over today's trip, but 223 days off the track and a winless recent run temper enthusiasm.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 62, 6 lb above field average
    DATA against: Carries 5 lb more than average; Returns from a 223-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- First Encounter (hrs_35714483) | 5yo G | 116lb | OR 42 | draw 8 | jockey Ethan Tindall(5) | trainer John Gallagher (14d 0/1) | headgear p | last run 17 days | form 540879 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    comment: First Encounter is hard to fancy, having finished ninth last time out, a seventh two starts back and an eighth three starts back, and he is winless in his last six.
    DATA: model 1.9% | style Prominent (led 23% of runs) | runs in data 13 | last 3: 5 Aug Brighton Flat 8f Good To Firm 8/9; 29 Sep Wolverhampton Flat 8.6f Standard 7/8; 24 Nov Lingfield (AW) Flat 7f Standard 9/11 fig 34
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Best recent form figure 34, 21 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 42, 14 lb below field average; Poor recent finishing positions
