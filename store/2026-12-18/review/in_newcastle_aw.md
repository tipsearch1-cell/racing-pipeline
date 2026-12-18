# Card review packet: Newcastle (AW), 2026-12-18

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


## 3:20 Newcastle (AW) | race_id rac_32307910063 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 6 | 1m2f42y | going Standard | AW | 12 runners | rating band 0-65 | age 3yo+
DATA pace: Lone leader - Rory's Gold is the only habitual front-runner and may be allowed an easy lead.
- Saahir (hrs_55978580) | 4yo G | 136lb | OR 61 | draw 10 | jockey Tom Eaves | trainer Gihan Arnolda (14d 0/1) | headgear b | last run 14 days | form 650021 | MARKET 21.8% | 09:00 median 3.50 | Matchbook 4.40 | CHECK (skip line 3.32)
    comment: Carrying 136 lb from stall ten, he looks hard to fancy despite being fresh from a run 14 days ago.
    DATA: model 11.8% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 26 Oct Redcar Flat 10f Heavy 11/14; 5 Nov Chelmsford (AW) Flat 10f Standard 2/14 fig 64; 4 Dec Newcastle (AW) Flat 10f Standard 1/14 fig 57
    DATA for: Best recent form figure 64, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
- Rory's Gold (hrs_47065046) | 4yo G | 139lb | OR 64 | draw 8 | jockey Amie Waugh(3) | trainer Simon Waugh (14d 0/1) | headgear - | last run 25 days | form 310234 | MARKET 18.4% | 09:00 median 4.50 | Matchbook 4.90
    comment: Rory's Gold arrives in solid recent form, with a fourth last time out, a third two starts back and a second three starts back, and he has run over today's trip and going before. Fit after 25 days off, he looks a sound pick, though he carries 139 lb from draw 8.
    DATA: model 12.5% | style Leader (led 54% of runs) | runs in data 12 | last 3: 30 Oct Newcastle (AW) Flat 10f Standard 2/14 fig 64; 21 Nov Newcastle (AW) Flat 12.5f Standard 3/9 fig 61; 23 Nov Newcastle (AW) Flat 10f Standard 4/11 fig 63
    DATA for: Best recent form figure 64, 4 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Light Speed (hrs_31451378) | 6yo G | 139lb | OR 64 | draw 4 | jockey Joanna Mason | trainer Ruth Carr (14d 0/11) | headgear - | last run 21 days | form 4-6050 | MARKET 12.8% | 09:00 median 6.00 | Matchbook 7.40
    comment: The risk is a recent run of finishes no better than fourth.
    DATA: model 5.6% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 15 Oct Southwell (AW) Flat 8f Standard 10/11 fig 53; 29 Oct Southwell (AW) Flat 11f Standard 5/10 fig 61; 27 Nov Southwell (AW) Flat 12f Standard 10/13 fig 51
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Last-run finishing speed -3.0% vs that field (faded)
- Gallant Pioneer (hrs_66160934) | 3yo G | 133lb | OR 60 | draw 1 | jockey Kieren Fox | trainer Charlie Pike (14d 0/9) | headgear - | last run 18 days | form 56572 | MARKET 10.0% | 09:00 median 8.50 | Matchbook 9.20
    comment: Gallant Pioneer bounced back with a second last time out, 18 days ago, and has run over today's trip and going before, but he is winless in his last five starts and finished no better than fifth in the four runs prior to that.
    DATA: model 8.7% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 17 Aug Lingfield Flat 8f Standard 5/10; 29 Sep Bath Flat 10.2f Good To Firm 7/10; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 2/11 fig 68
    DATA for: Best recent form figure 68, 8 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Bumaan (hrs_62326460) | 3yo G | 134lb | OR 61 | draw 11 | jockey Dale Swift | trainer Brian Ellison (14d 1/8) | headgear - | wind surgery | last run 59 days | form 692241 | MARKET 9.2% | 09:00 median 9.00 | Matchbook 10.00
    comment: He has run over today's trip and going before.
    DATA: model 9.5% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 16 Jul Chepstow Flat 10f Good To Firm 2/4; 31 Jul Bath Flat 14f Firm 4/4; 20 Oct Yarmouth Flat 10f Soft 1/15 fig 59
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Lone Piper (hrs_40514670) | 5yo G | 139lb | OR 64 | draw 5 | jockey Paul Mulrennan | trainer Phillip Makin (14d 0/6) | headgear p | last run 14 days | form 7-8795 | MARKET 6.9% | 09:00 median 11.00 | Matchbook 14.00
    comment: Lone Piper bounced back to a fifth last time out after a run of seventh, eighth, seventh and ninth finishes, and he has run over today's trip and going, but he is yet to win in his last five starts.
    DATA: model 8.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 30 Oct Newcastle (AW) Flat 8f Standard 7/10 fig 61; 23 Nov Newcastle (AW) Flat 10f Standard 9/11 fig 49; 4 Dec Newcastle (AW) Flat 10f Standard 5/14 fig 62
- Darkwing (hrs_54644730) | 3yo F | 138lb | OR 65 | draw 13 | jockey Robert Havlin | trainer David O'Meara (14d 1/13) | headgear h | last run 14 days | form 55-55 | MARKET 5.3% | 09:00 median 13.00 | Matchbook 21.00
    comment: Consistent but short of winning class, Darkwing has finished fifth in each of her last four starts and returns after 14 days, with experience of today's going; carrying 138 lb from draw 13, she remains yet to win in that spell.
    DATA: model 8.1% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 26 Oct Southwell (AW) Flat 6f Standard 5/10 fig 44; 4 Dec Newcastle (AW) Flat 8f Standard 5/6 fig 56
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- Tee Aitch Aye (hrs_51373721) | 5yo G | 140lb | OR 65 | draw 12 | jockey Andrew Mullen | trainer Iain Jardine (14d 3/13) | headgear p | last run 21 days | form 321450 | MARKET 3.7% | 09:00 median 23.00 | Matchbook 27.00
    DATA: model 7.5% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 12 Oct Musselburgh Flat 8.9f Good To Soft 5/8; 20 Oct Newcastle (AW) Flat 8f Standard 10/12 fig 58; 27 Nov Musselburgh Hurdle 15.5f Soft 5/7 fig 74
    DATA for: Trainer 23% wins (3/13), last 14 days
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- Casement Park (hrs_17391997574) | 3yo G | 131lb | OR 58 | draw 3 | jockey Jason Hart | trainer Simon West (14d 0/1) | headgear - | last run 29 days | form 049 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 29.00
    comment: On the plus side, he has run on today's going and returns after 29 days, but 131 lb from stall 3 is a lot to ask.
    DATA: model 1.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 9 Sep Carlisle Flat 11.2f Good 11/12; 29 Oct Southwell (AW) Flat 8f Standard 4/8 fig 46; 19 Nov Newcastle (AW) Flat 7f Standard 9/11 fig 49
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 49, 11 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Naturalia (hrs_35881223) | 5yo M | 130lb | OR 55 | draw 2 | jockey Shay Farmer(5) | trainer Donald Whillans (14d 0/9) | headgear - | last run 14 days | form 844349 | MARKET 3.1% | 09:00 median 29.00 | Matchbook 30.00
    DATA: model 7.3% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 23 Oct Doncaster Flat 10f Heavy 3/18 fig 64; 4 Nov Musselburgh Flat 12.5f Soft 4/11 fig 64; 4 Dec Newcastle (AW) Flat 10f Standard 9/14 fig 50
    DATA for: Best recent form figure 64, 4 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Has won at this trip or further; Carries 6 lb less than average
    DATA against: Official rating 55, 7 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Arth's Gold (hrs_39961075) | 4yo G | 140lb | OR 65 | draw 6 | jockey Aiden Brookes | trainer Micky Hammond & Becky Smith (14d 2/16) | headgear - | last run 174 days | form 201360 | MARKET 3.0% | 09:00 median 17.00 | Matchbook 65.00
    DATA: model 6.3% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 21 May Southwell Flat 11.1f Standard 3/8; 29 May Wolverhampton Flat 12.2f Standard 6/12; 27 Jun Newcastle Flat 12.4f Standard To Slow 10/12
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -2.7% vs that field (faded); Returns from a 174-day break
- Jaminoz (hrs_30487170) | 7yo G | 138lb | OR 63 | draw 7 | jockey Lexie Clarkson(7) | trainer Lucinda Russell & Michael Scudamore (14d 3/47) | headgear tb | last run 25 days | form 4-4518 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 50.00
    comment: Jaminoz was beaten into eighth last time out, which is hard to overlook, though he is a winner two starts back and has run over today's trip and going before.
    DATA: model 13.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 17 May Hamilton Flat 11.1f Good 5/10; 9 Jun Carlisle Flat 11.2f Good To Soft 1/10; 23 Nov Newcastle (AW) Flat 10f Standard 8/11 fig 50
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 50, 10 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Aged 7, older than most of this field

## 3:55 Newcastle (AW) | race_id rac_32307921685 | AW Trials Day - Lingfield 2nd Jan 2027 Handicap Stakes
Flat | Class 5 | 7f14y | going Standard | AW | 6 runners | rating band 0-75 | age 3yo
DATA pace: Lone leader - Keogie is the only habitual front-runner and may be allowed an easy lead.
- Keogie (hrs_62583087) | 3yo G | 135lb | OR 74 | draw 4 | jockey David Nolan | trainer Geoffrey Harker (14d 1/3) | headgear h | last run 14 days | form 862452 | MARKET 24.9% | 09:00 median 3.50 | Matchbook 3.65 | CHECK (skip line 3.32)
    comment: The risk is he's yet to win in his last six starts, with a fifth and fourth before that.
    DATA: model 29.5% | style Prominent (led 43% of runs) | runs in data 9 | last 3: 21 Sep Listowel Flat 8f Yielding 4/14; 30 Oct Newcastle (AW) Flat 7f Standard 5/9 fig 63; 4 Dec Newcastle (AW) Flat 8f Standard 2/6 fig 70
- Aqua Bear (hrs_55030073) | 3yo G | 133lb | OR 72 | draw 1 | jockey Edward Greatrex | trainer Ian Williams (14d 2/15) | headgear p (1st time) | last run 23 days | form 030008 | MARKET 24.2% | 09:00 median 3.50 | Matchbook 3.95
    DATA: model 6.4% | style Unknown | runs in data 7 | last 3: 30 Jul Goodwood Flat 8f Good To Firm 17/19; 10 Oct York Flat 7.9f Soft 19/20; 25 Nov Newcastle (AW) Flat 8f Standard 8/9 fig 64
    DATA for: First-time headgear
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Arishka's Dream (hrs_58196719) | 3yo G | 133lb | OR 72 | draw 6 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 6/29) | headgear - | last run 7 days | form 288722 | MARKET 20.0% | 09:00 median 4.50 | Matchbook 4.60
    comment: Runner-up last time out and again two starts back, Arishka's Dream is in good heart, and he is back quickly after seven days off with experience of both today's trip and the going.
    DATA: model 24.7% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 18 Aug Wolverhampton Flat 6.1f Standard 7/8; 2 Oct Wolverhampton Flat 6.1f Standard 2/10; 11 Dec Southwell (AW) Flat 6f Standard 2/4 fig 72
    DATA for: Best recent form figure 72, 6 lb above field average; Trainer 21% wins (6/29), last 14 days; Good recent finishing positions
- Lady Vega (hrs_52267964) | 3yo F | 129lb | OR 68 | draw 5 | jockey Joanna Mason | trainer Gemma Tutty (14d 1/7) | headgear - | last run 16 days | form 47105 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 5.90
    comment: Lady Vega was a fifth last time out, unplaced the run before, and her only win in the last five came three starts back, so recent form is patchy.
    DATA: model 17.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 23 Sep Redcar Flat 7f Good 1/8; 22 Oct Newmarket Flat 8f Soft 10/15 fig 61; 2 Dec Newcastle (AW) Flat 7f Standard 5/8 fig 65
    DATA for: Has won at this trip or further
- Janora (hrs_17391090164) | 3yo F | 132lb | OR 71 | draw 2 | jockey Dale Swift | trainer Brian Ellison (14d 1/8) | headgear t | last run 29 days | form 64303 | MARKET 7.7% | 09:00 median 11.00 | Matchbook 13.00
    comment: Janora is winless in her last five, though a third last time out and another third three starts back show she can get involved, and she has run over today's trip and going.
    DATA: model 12.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 25 Sep Newcastle Flat 6f Standard 3/5; 24 Oct Southwell (AW) Flat 7f Standard 11/14 fig 59; 19 Nov Newcastle (AW) Flat 7f Standard 3/11 fig 60
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 60, 6 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Kilfrush Desert (hrs_51866318) | 3yo F | 125lb | OR 64 | draw 3 | jockey Tom Eaves | trainer Kevin Ryan (14d 0/1) | headgear - | last run 78 days | form -22885 | MARKET 7.3% | 09:00 median 13.00 | Matchbook 13.50
    comment: The risk is a 78-day absence after a fifth last time and two eighths before that.
    DATA: model 8.6% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 12 Aug Beverley Flat 5f Good To Firm 8/10; 2 Sep Hamilton Flat 6f Soft 8/9; 1 Oct Newcastle Flat 7.1f Standard 5/10
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 64, 6 lb below field average

## 4:30 Newcastle (AW) | race_id rac_32307913937 | All-Weather Championship Is Back Nursery Handicap Stakes
Flat | Class 5 | 1m5y | going Standard | AW | 6 runners | rating band 0-75 | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Kings Medal (hrs_17394079402) | 2yo C | 132lb | OR 72 | draw 5 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/13) | headgear - | last run 32 days | form 43 | MARKET 36.5% | 09:00 median 2.38 | Matchbook 2.70
    comment: Winless in his last two, Kings Medal was third last time out and a fourth two starts back, and he returns after 32 days having run over today's trip and going before.
    DATA: model 18.0% | style Unknown | runs in data 2 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 4/10 fig 61; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 3/9 fig 53
    DATA for: Trainer 31% wins (4/13), last 14 days
    DATA against: Best recent form figure 61, 10 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- Odegaard (hrs_65380567) | 2yo G | 134lb | OR 74 | draw 6 | jockey Aiden Brookes | trainer Micky Hammond & Becky Smith (14d 2/16) | headgear - | last run 20 days | form 545521 | MARKET 19.9% | 09:00 median 4.50 | Matchbook 4.90
    comment: Odegaard won last time out and was second two starts back, a fine run of form, and he returns just 20 days later having run over today's trip and going before.
    DATA: model 16.8% | style Held up (led 4% of runs) | runs in data 6 | last 3: 19 Oct Wolverhampton (AW) Flat 7f Standard 5/12 fig 66; 6 Nov Newcastle (AW) Flat 7f Standard 2/11 fig 70; 28 Nov Southwell (AW) Flat 7f Standard 1/12 fig 79
    DATA for: Best recent form figure 79, 8 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Eagle Storm (hrs_17389956423) | 2yo F | 131lb | OR 71 | draw 3 | jockey Jason Hart | trainer Jennie Candlish (14d 5/25) | headgear - | last run 11 days | form 361112 | MARKET 17.2% | 09:00 median 5.00 | Matchbook 5.80
    comment: Eagle Storm arrives in cracking form, a second last time out after winning three starts back, four starts back and two starts back, and she is fresh enough at 11 days since her last run. She has run over today's trip and going before, but the main risk is carrying 131 lb from draw 3.
    DATA: model 19.5% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 21 Nov Newcastle (AW) Flat 8f Standard 1/9 fig 67; 5 Dec Newcastle (AW) Flat 7f Standard 1/14 fig 69; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 2/13 fig 70
    DATA for: Trainer 20% wins (5/25), last 14 days; Has won at this trip or further; Good recent finishing positions
- Kaito (hrs_65101897) | 2yo G | 134lb | OR 74 | draw 4 | jockey Jack Callan | trainer George Boughey (14d 4/21) | headgear - | last run 16 days | form 476112 | MARKET 15.4% | 09:00 median 6.00 | Matchbook 6.20
    comment: Kaito arrives in cracking nick, second last time out after back-to-back wins, and at just 16 days since his last run he should be fit; he has run over today's trip and going before. The risk is 134 lb, a hefty burden for an official mark of 74.
    DATA: model 31.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 19 Oct Bath Flat 8f Good To Soft 1/13 fig 75; 29 Oct Bath Flat 8f Soft 1/7 fig 74; 2 Dec Southwell (AW) Flat 8f Standard 2/6 fig 72
    DATA for: Best recent form figure 75, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
- Longshanks Luke (hrs_7000000392) | 2yo G | 135lb | OR 75 | draw 2 | jockey Paul Mulrennan | trainer Patrick Neville (14d 0/3) | headgear - | last run 20 days | form 84417 | MARKET 7.8% | 09:00 median 11.00 | Matchbook 13.50
    comment: The main risk is a seventh last time out, so he needs to bounce back from that flat effort.
    DATA: model 9.7% | style Held up (led 5% of runs) | runs in data 5 | last 3: 11 Aug Hamilton Flat 6f Good 4/6; 19 Oct Pontefract Flat 6f Soft 1/6 fig 74; 28 Nov Southwell (AW) Flat 6f Standard 7/9 fig 67
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Rubyroo (hrs_17390420558) | 2yo F | 123lb | OR 63 | draw 1 | jockey Clifford Lee | trainer Hugo Palmer (14d 1/7) | headgear p | last run 27 days | form 37523 | MARKET 3.3% | 09:00 median 29.00 | Matchbook 30.00
    comment: Rubyroo is yet to win in her last five starts, though a third last time out and a second two starts back show she is in the frame, and she has run over today's trip and going.
    DATA: model 4.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 28 Sep Wolverhampton Flat 7.2f Standard 5/7; 6 Nov Newcastle (AW) Flat 8f Standard 2/5 fig 59; 21 Nov Newcastle (AW) Flat 8f Standard 3/9 fig 67
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 67, 4 lb below field average; Official rating 63, 8 lb below field average

## 5:00 Newcastle (AW) | race_id rac_32307915874 | AWC Season 14 Has Begun EBF Fillies' Restricted Novice Stakes (For Horses In Bands B, C And D) (GBB/GBBPlus Race)
Flat | Class 4 | 1m5y | going Standard | AW | 6 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- My Amanah (hrs_17395553161) | 2yo F | 135lb | OR - | draw 6 | jockey Jack Callan | trainer George Boughey (14d 4/21) | headgear - | last run 28 days | form 1 | MARKET 33.2% | 09:00 median 2.50 | Matchbook 3.00
    DATA: model 34.6% | style Unknown | runs in data 1 | last 3: 20 Nov Wolverhampton (AW) Flat 8.5f Standard 1/11 fig 56
    DATA for: Best recent form figure 56, 11 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Edith The Fair (hrs_17395547946) | 2yo F | 128lb | OR - | draw 4 | jockey Ashley Lewis(3) | trainer Ed Walker (14d 0/15) | headgear - | last run 28 days | form 5 | MARKET 23.7% | 09:00 median 3.75 | Matchbook 4.00
    DATA: model 18.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Nov Wolverhampton (AW) Flat 8.5f Standard 5/11 fig 51
    DATA for: Best recent form figure 51, 6 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Valley Rising (hrs_17395639730) | 2yo F | 122lb | OR - | draw 2 | jockey Jason Hart | trainer Owen Burrows (14d 1/11) | headgear h (1st time) | last run 29 days | form 5 | MARKET 17.3% | 09:00 median 5.00 | Matchbook 5.60
    DATA: model 15.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 19 Nov Lingfield (AW) Flat 7f Standard 5/9 fig 49
    DATA for: Best recent form figure 49, 4 lb above field average; First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Vessel (hrs_17397069683) | 2yo F | 128lb | OR - | draw 3 | jockey Robert Havlin | trainer Marco Botti (14d 4/18) | headgear - | last run - days | form - | MARKET 12.8% | 09:00 median 7.00 | Matchbook 7.60
    DATA: model 12.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (4/18), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Estella Havisham (hrs_17390347548) | 2yo F | 128lb | OR - | draw 5 | jockey Clifford Lee | trainer K. R. Burke (14d 3/9) | headgear - | last run 133 days | form 7 | MARKET 10.6% | 09:00 median 8.50 | Matchbook 9.20
    DATA: model 8.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 7 Aug Thirsk Flat 5f Good 7/11
    DATA for: Trainer 33% wins (3/9), last 14 days
    DATA against: Returns from a 133-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Zorya (hrs_17392424161) | 2yo F | 122lb | OR - | draw 1 | jockey Joanna Mason | trainer Marco Botti (14d 4/18) | headgear - | last run 11 days | form 8 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 10.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 7 Dec Lingfield (AW) Flat 8f Standard 8/10 fig 24
    DATA for: Trainer 22% wins (4/18), last 14 days
    DATA against: Best recent form figure 24, 21 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 5:30 Newcastle (AW) | race_id rac_32307912000 | Make The Move To Midnite Handicap Stakes
Flat | Class 5 | 6f | going Standard | AW | 7 runners | rating band 0-75 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Prosperitas (hrs_43508451) | 4yo G | 135lb | OR 75 | draw 6 | jockey Paddy Bradley | trainer Linda Perratt (14d 2/7) | headgear p | last run 16 days | form 449042 | MARKET 22.9% | 09:00 median 3.75 | Matchbook 4.30 | CHECK (skip line 3.56)
    comment: Prosperitas comes here in good heart after a second last time out just 16 days ago, and he has run over today's trip and on this going before.
    DATA: model 21.1% | style Held up (led 3% of runs) | runs in data 7 | last 3: 31 Oct Newmarket Flat 7f Good To Soft 11/16 fig 64; 19 Nov Newcastle (AW) Flat 7f Standard 4/14 fig 81; 2 Dec Newcastle (AW) Flat 6f Standard 2/11 fig 77
    DATA for: Best recent form figure 81, 10 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 75, 6 lb above field average; Trainer 29% wins (2/7), last 14 days
    DATA against: Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Generous Rascal (hrs_54494279) | 3yo G | 128lb | OR 68 | draw 7 | jockey Robert Havlin | trainer Dylan Cunha (14d 0/15) | headgear - | last run 18 days | form 750271 | MARKET 20.8% | 09:00 median 4.00 | Matchbook 4.90
    comment: Generous Rascal won last time out just 18 days ago, and he has run over today's trip and on this going before, so he arrives fresh and in form.
    DATA: model 18.6% | style Held up (led 4% of runs) | runs in data 11 | last 3: 23 Sep Kempton Flat 6f Standard To Slow 2/11; 28 Oct Kempton (AW) Flat 7f Standard / Slow 7/13 fig 59; 30 Nov Kempton (AW) Flat 6f Standard / Slow 1/10 fig 76
    DATA for: Best recent form figure 76, 5 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Mythical Phoenix (hrs_35446243) | 6yo G | 133lb | OR 73 | draw 2 | jockey Tom Kiely-Marshall(3) | trainer Julie Camacho (14d 2/10) | headgear h | last run 13 days | form 658621 | MARKET 17.8% | 09:00 median 5.00 | Matchbook 5.40
    comment: Fresh from a win last time out and a second two starts back, he's in good heart after just 13 days, and he has run over today's trip and going before.
    DATA: model 23.8% | style Held up (led 4% of runs) | runs in data 7 | last 3: 23 Oct Doncaster Flat 6f Heavy 6/11 fig 65; 23 Nov Newcastle (AW) Flat 6f Standard 2/10 fig 71; 5 Dec Newcastle (AW) Flat 6f Standard 1/9 fig 69
    DATA for: Trainer 20% wins (2/10), last 14 days; Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Harry's Halo (hrs_30980789) | 6yo G | 131lb | OR 71 | draw 4 | jockey Jason Hart | trainer Kevin & Lauren Frost (14d 0/11) | headgear t | last run 16 days | form 219585 | MARKET 12.8% | 09:00 median 7.00 | Matchbook 7.40
    comment: The risk is a fifth last time out, with a ninth and an eighth also in his last four runs.
    DATA: model 12.9% | style Held up (led 3% of runs) | runs in data 8 | last 3: 31 Oct Newmarket Flat 6f Good To Soft 5/10 fig 68; 25 Nov Newcastle (AW) Flat 6f Standard 8/11 fig 73; 2 Dec Newcastle (AW) Flat 6f Standard 5/11 fig 69
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Lumenbourg (hrs_37807098) | 5yo G | 121lb | OR 61 | draw 1 | jockey Rhys Elliott(5) | trainer Katie Scott (14d 0/2) | headgear v | last run 16 days | form 523033 | MARKET 11.2% | 09:00 median 8.00 | Matchbook 8.60
    comment: He has run over today's trip and going and is fit after 16 days, though that leaves him hard to fancy from stall one.
    DATA: model 8.9% | style Prominent (led 23% of runs) | runs in data 11 | last 3: 26 Oct Redcar Flat 6f Heavy 10/14 fig 48; 23 Nov Newcastle (AW) Flat 6f Standard 3/10 fig 63; 2 Dec Newcastle (AW) Flat 6f Standard 3/11 fig 63
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 63, 8 lb below field average; Official rating 61, 8 lb below field average
- Big Cyril (hrs_41597045) | 4yo G | 127lb | OR 67 | draw 5 | jockey Tom Eaves | trainer Roger Fell (14d 0/0) | headgear - | last run 31 days | form 6-0907 | MARKET 10.1% | 09:00 median 9.00 | Matchbook 9.20
    comment: The risk is a form line showing nothing better than a sixth five starts back.
    DATA: model 5.7% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 16 Sep Beverley Flat 5f Good 9/12; 9 Oct York Flat 7f Good To Soft 19/20; 17 Nov Southwell (AW) Flat 6f Standard 7/13 fig 66
    DATA against: Best recent form figure 66, 5 lb below field average; Poor recent finishing positions
- Native Honey (hrs_412694709) | 4yo G | 130lb | OR 70 | draw 3 | jockey Paul Mulrennan | trainer Jim Goldie (14d 0/8) | headgear p (1st time) | last run 20 days | form 556819 | MARKET 4.4% | 09:00 median 19.00 | Matchbook 23.00
    comment: Native Honey was a ninth last time out and has otherwise finished fifth, fifth, sixth and eighth around a win two starts back, so he is hard to fancy at 130 lb off an official mark of 70.
    DATA: model 9.1% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 21 Sep Hamilton Flat 6f Soft 8/8; 17 Oct Southwell (AW) Flat 7f Standard 1/9 fig 68; 28 Nov Southwell (AW) Flat 7f Standard 9/10 fig 60
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days

## 6:00 Newcastle (AW) | race_id rac_32307917811 | AWC Finals Day At Newcastle 26th March Handicap Stakes
Flat | Class 4 | 1m5y | going Standard | AW | 12 runners | rating band 0-85 | age 3yo+
DATA pace: Lone leader - Circle of Trust is the only habitual front-runner and may be allowed an easy lead.
- Frankies Dream (hrs_42226156) | 4yo G | 136lb | OR 83 | draw 9 | jockey Jason Hart | trainer Jennie Candlish (14d 5/25) | headgear h | last run 6 days | form 420113 | MARKET 28.5% | 09:00 median 2.88 | Matchbook 3.20
    comment: Frankies Dream arrives in cracking nick, a third last time out and a winner two starts back, and a winner three starts back, with only six days since his last run and previous experience over today's trip and going. The risk is the 136 lb he carries from draw nine.
    DATA: model 15.7% | style Held up (led 5% of runs) | runs in data 14 | last 3: 19 Nov Newcastle (AW) Flat 7f Standard 1/14 fig 89; 2 Dec Newcastle (AW) Flat 7f Standard 1/13 fig 86; 12 Dec Newcastle (AW) Flat 7f Standard 3/5 fig 79
    DATA for: Best recent form figure 89, 12 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Trainer 20% wins (5/25), last 14 days; Good recent finishing positions
- Moving Shadow (hrs_55882449) | 3yo G | 134lb | OR 82 | draw 2 | jockey Clifford Lee | trainer K. R. Burke (14d 3/9) | headgear - | last run 31 days | form 17-329 | MARKET 17.5% | 09:00 median 4.50 | Matchbook 5.40
    DATA: model 9.1% | style Held up (led 5% of runs) | runs in data 3 | last 3: 29 Jul Leicester Flat 7f Good To Firm 3/4; 22 Sep Southwell Flat 8.1f Standard 2/9; 17 Nov Southwell (AW) Flat 8f Standard 9/13 fig 74
    DATA for: Trainer 33% wins (3/9), last 14 days; Good recent finishing positions
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights)
- Cavallo Pazzo (hrs_30469544) | 7yo G | 126lb | OR 73 | draw 12 | jockey Shane Gray | trainer Daragh Bourke (14d 1/7) | headgear tv | last run 10 days | form 811615 | MARKET 9.3% | 09:00 median 8.00 | Matchbook 11.00
    comment: He has run over today's trip and going, is fit after ten days, and runs from stall 12.
    DATA: model 8.3% | style Held up (led 3% of runs) | runs in data 6 | last 3: 4 Nov Musselburgh Flat 8f Soft 6/10 fig 62; 2 Dec Newcastle (AW) Flat 7f Standard 1/8 fig 69; 8 Dec Southwell (AW) Flat 8f Standard 5/10 fig 62
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 69, 8 lb below field average; Official rating 73, 6 lb below field average
- Anthropologist (hrs_40433974) | 4yo G | 138lb | OR 85 | draw 1 | jockey Dylan Hogan | trainer Michael Herrington (14d 0/8) | headgear p | last run 31 days | form 284113 | MARKET 9.1% | 09:00 median 8.00 | Matchbook 11.50
    comment: Third last time out, and a winner two and three starts back, Anthropologist arrives in solid form and has run over today's trip and going before.
    DATA: model 22.9% | style Held up (led 3% of runs) | runs in data 16 | last 3: 24 Oct Southwell (AW) Flat 7f Standard 1/14 fig 86; 29 Oct Southwell (AW) Flat 8f Standard 1/13 fig 73; 17 Nov Southwell (AW) Flat 8f Standard 3/13 fig 91
    DATA for: Best recent form figure 91, 14 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 85, 6 lb above field average; Last-run finishing speed +4.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 6 lb more than average
- Nepal (hrs_47869164) | 4yo G | 139lb | OR 86 | draw 8 | jockey David Nolan | trainer Ivan Furtado (14d 2/18) | headgear b | last run 23 days | form 104019 | MARKET 6.7% | 09:00 median 12.00 | Matchbook 14.50
    comment: Nepal is a two-time winner in his last six starts, including two starts back, and returns just 23 days after a ninth last time out, having run over today's trip and going before.
    DATA: model 5.6% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 9 Sep Redcar Flat 10f Good 10/11; 16 Oct Newcastle (AW) Flat 8f Standard 1/9 fig 87; 25 Nov Newcastle (AW) Flat 8f Standard 9/12 fig 73
    DATA for: Best recent form figure 87, 10 lb above field average; Official rating 86, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average
- Benacre (hrs_30357768) | 6yo G | 130lb | OR 77 | draw 3 | jockey Oliver Stammers | trainer Charlie Johnston (14d 4/18) | headgear v | last run 16 days | form 545916 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 16.50
    comment: Benacre was beaten into sixth last time out after a win two starts back, and he has finished fifth or worse in four of his last six, which makes him hard to fancy.
    DATA: model 4.7% | style Midfield (led 29% of runs) | runs in data 15 | last 3: 5 Sep Newcastle Flat 7.1f Standard 9/9; 5 Nov Southwell (AW) Flat 8f Standard 1/12 fig 77; 2 Dec Southwell (AW) Flat 8f Standard 6/10 fig 73
    DATA for: Trainer 22% wins (4/18), last 14 days; Has won at this trip or further
    DATA against: Last-run finishing speed -2.1% vs that field (faded)
- Circle of Trust (hrs_50435931) | 3yo G | 119lb | OR 67 | draw 5 | jockey Joanna Mason | trainer Patrick Neville (14d 0/3) | headgear - | last run 80 days | form 092109 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 19.00
    comment: Circle of Trust was beaten in ninth last time out and unplaced the run before, and that 80-day layoff does him no favours, though he has run over today's trip and won three starts back.
    DATA: model 2.6% | style Leader (led 57% of runs) | runs in data 6 | last 3: 20 Jun Ayr Flat 7.2f Soft 1/8; 8 Aug Ayr Flat 7.2f Good 10/12; 29 Sep Ayr Flat 7.2f Heavy 9/10
    DATA for: Carries 13 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 67, 12 lb below field average
- Priapos (hrs_42452536) | 4yo G | 133lb | OR 80 | draw 7 | jockey Paul Mulrennan | trainer Phillip Makin (14d 0/6) | headgear - | last run 10 days | form 565209 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 22.00
    comment: Priapos is yet to win in his last six starts, though a second three starts back shows he can go close, and he's had only ten days since a ninth last time out.
    DATA: model 7.0% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 16 Oct Newcastle (AW) Flat 8f Standard 2/5 fig 84; 17 Nov Southwell (AW) Flat 8f Standard 10/13 fig 68; 8 Dec Southwell (AW) Flat 8f Standard 9/10 fig 70
    DATA for: Best recent form figure 84, 7 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Midnight Lion (hrs_31395399) | 6yo G | 138lb | OR 85 | draw 6 | jockey Lauren Young(5) | trainer Jim Goldie (14d 0/8) | headgear - | last run 16 days | form 1-1500 | MARKET 4.6% | 09:00 median 13.00 | Matchbook 36.00
    comment: Midnight Lion won four and five starts back but has been unplaced in his last two, a drop-off that tempers the appeal, though he has run over today's trip and on the going and returns after 16 days.
    DATA: model 4.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 20 Feb Southwell Flat 8.1f Standard 5/12; 3 Apr Newcastle Flat 10.2f Standard 12/14; 2 Dec Newcastle (AW) Flat 7f Standard 13/13 fig 59
    DATA for: Official rating 85, 6 lb above field average; Has won at this trip or further
    DATA against: Best recent form figure 59, 18 lb below field average; Recent figures 26 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days; Carries 6 lb more than average
- Tolstoy (hrs_24948525) | 7yo G | 125lb | OR 72 | draw 10 | jockey Dale Swift | trainer Brian Ellison (14d 1/8) | headgear h | last run 16 days | form 173337 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 24.00
    comment: Tolstoy was beaten into seventh last time out, but he's been placed in three of the starts before that, a third two starts back, a third three starts back and another third four starts back.
    DATA: model 5.6% | style Held up (led 4% of runs) | runs in data 11 | last 3: 24 Oct Doncaster Flat 7f Heavy 3/12 fig 81; 4 Nov Musselburgh Flat 8f Soft 3/10 fig 77; 2 Dec Southwell (AW) Flat 8f Standard 7/10 fig 64
    DATA for: Best recent form figure 81, 4 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 72, 7 lb below field average
- Walsingham (hrs_30941141) | 6yo G | 140lb | OR 87 | draw 11 | jockey Tom Eaves | trainer Ray Craggs (14d 1/2) | headgear - | last run 60 days | form 578318 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 48.00
    DATA: model 8.8% | style Held up (led 4% of runs) | runs in data 11 | last 3: 17 Sep Pontefract Flat 8f Good 3/10; 30 Sep Musselburgh Flat 8.9f Good To Soft 1/6; 19 Oct Pontefract Flat 10f Heavy 8/9 fig 64
    DATA for: Official rating 87, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 64, 13 lb below field average; Recent figures 23 lb below its current mark (looks high in the weights); Last-run finishing speed -2.9% vs that field (faded); Carries 8 lb more than average
- Hilltop (hrs_39488323) | 5yo M | 125lb | OR 72 | draw 4 | jockey Andrew Mullen | trainer Iain Jardine (14d 3/13) | headgear - | last run 29 days | form 434277 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 60.00
    comment: Winless in her last six, Hilltop has finished seventh in each of her last two runs, which makes her hard to fancy, though a second three starts back shows she can get closer.
    DATA: model 5.6% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 2 Oct Wolverhampton Flat 7.2f Standard 2/9; 23 Oct Wolverhampton (AW) Flat 7f Standard 7/11 fig 69; 19 Nov Newcastle (AW) Flat 7f Standard 7/14 fig 66
    DATA for: Trainer 23% wins (3/13), last 14 days; Carries 7 lb less than average
    DATA against: Best recent form figure 69, 8 lb below field average; Official rating 72, 7 lb below field average

## 6:30 Newcastle (AW) | race_id rac_32307919748 | All-Weather Championship Season 14 Has Begun Handicap Stakes (Div I)
Flat | Class 6 | 1m5y | going Standard | AW | 12 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Barleybrown (hrs_30567817) | 6yo G | 131lb | OR 56 | draw 12 | jockey Joanna Mason | trainer Ruth Carr (14d 0/11) | headgear b | last run 25 days | form 224421 | MARKET 23.6% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    comment: Barleybrown arrives a winner last time out, with a second two starts back and never out of the first four in his last six, and he has run over today's trip and going before.
    DATA: model 23.5% | style Held up (led 3% of runs) | runs in data 13 | last 3: 17 Oct Southwell (AW) Flat 8f Standard 4/11 fig 51; 6 Nov Newcastle (AW) Flat 8f Standard 2/14 fig 54; 23 Nov Newcastle (AW) Flat 8f Standard 1/14 fig 65
    DATA for: Best recent form figure 65, 15 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Kinross Claret (hrs_42326529) | 4yo G | 130lb | OR 55 | draw 2 | jockey Lexie Clarkson(7) | trainer Lucinda Russell & Michael Scudamore (14d 3/47) | headgear - | last run 14 days | form 3-7091 | MARKET 19.1% | 09:00 median 4.33 | Matchbook 4.80
    comment: Kinross Claret won last time out just 14 days ago and has run over today's trip and going, but a ninth two starts back and a patchy record before that make him hard to trust.
    DATA: model 10.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 23 Oct Doncaster Flat 10f Heavy 14/18; 4 Nov Musselburgh Flat 12.5f Soft 9/11 fig 30; 4 Dec Newcastle (AW) Flat 8f Standard 1/12 fig 56
    DATA for: Best recent form figure 56, 6 lb above field average; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Chesneys Charm (hrs_42226226) | 4yo G | 135lb | OR 60 | draw 5 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 2/18) | headgear - | last run 15 days | form 345426 | MARKET 14.8% | 09:00 median 5.50 | Matchbook 6.40
    comment: Chesneys Charm has been consistent without a win, finishing second two starts back and third six starts back, and he has run over today's trip and going.
    DATA: model 13.3% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 20 Oct Newcastle (AW) Flat 8f Standard 4/12 fig 62; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 2/12 fig 61; 3 Dec Southwell (AW) Flat 11f Standard 6/10 fig 54
    DATA for: Best recent form figure 62, 12 lb above field average; Official rating 60, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Just Typical (hrs_40225906) | 5yo G | 132lb | OR 57 | draw 3 | jockey Edward Greatrex | trainer Ian Williams (14d 2/15) | headgear p | last run 56 days | form 344837 | MARKET 11.8% | 09:00 median 7.00 | Matchbook 7.80
    comment: Just Typical is yet to win in his last six, though a third two starts back and a third six starts back show he can hit the frame, and he has run over today's trip and going.
    DATA: model 14.0% | style Held up (led 8% of runs) | runs in data 9 | last 3: 15 Sep Redcar Flat 8f Good 8/13; 1 Oct Newcastle Flat 8f Standard 3/8; 23 Oct Wolverhampton (AW) Flat 9.5f Standard 7/10 fig 49
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- King Chaos (hrs_44264423) | 5yo G | 134lb | OR 59 | draw 11 | jockey Paddy Bradley | trainer Rebecca Menzies (14d 1/21) | headgear p | last run 21 days | form 780049 | MARKET 11.0% | 09:00 median 7.00 | Matchbook 8.80
    comment: King Chaos is without a win in his last six, with a ninth last time out and a fourth two starts back, but he has run over today's trip and going and comes here 21 days fresh.
    DATA: model 8.4% | style Held up (led 4% of runs) | runs in data 7 | last 3: 29 Oct Southwell (AW) Flat 11f Standard 10/10 fig 52; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 4/12 fig 60; 27 Nov Southwell (AW) Flat 12f Standard 9/13 fig 50
    DATA for: Best recent form figure 60, 10 lb above field average; Official rating 59, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Far Ahead (hrs_40919424) | 4yo G | 121lb | OR 46 | draw 1 | jockey Warren Fentiman(3) | trainer Richard & Peter Fahey (14d 4/14) | headgear - | last run 14 days | form 222780 | MARKET 6.6% | 09:00 median 10.00 | Matchbook 17.00
    comment: Far Ahead is hard to fancy, unplaced last time and a seventh and eighth in the two runs before, though he is yet to win despite three seconds earlier in this spell. He has run over today's trip and going, and returns after 14 days from stall one.
    DATA: model 4.0% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 31 Oct Southwell (AW) Flat 8f Standard 7/12 fig 44; 22 Nov Lingfield (AW) Flat 10f Standard 8/12 fig 42; 4 Dec Newcastle (AW) Flat 10f Standard 10/14 fig 39
    DATA for: Trainer 29% wins (4/14), last 14 days; Carries 8 lb less than average
    DATA against: Best recent form figure 44, 6 lb below field average; Official rating 46, 8 lb below field average; Poor recent finishing positions
- The Cookstown Cafu (hrs_25637815) | 7yo G | 134lb | OR 59 | draw 10 | jockey Shane Gray | trainer Fionn McSharry (14d 0/0) | headgear - | last run 49 days | form 6-1708 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 17.50
    DATA: model 6.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 2 Jun Pontefract Flat 10f Good 7/8; 26 Sep Southwell Flat 8.1f Standard 14/14; 30 Oct Newcastle (AW) Flat 7f Standard 8/10 fig 42
    DATA for: Official rating 59, 5 lb above field average; Has won at this trip or further
    DATA against: Best recent form figure 42, 8 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Suntino Lady (hrs_17390426816) | 3yo F | 130lb | OR 56 | draw 8 | jockey William Pyle | trainer David & Nicola Barron (14d 0/4) | headgear - | last run 78 days | form 4567 | MARKET 2.3% | 09:00 median 30.00 | Matchbook 55.00
    comment: Suntino Lady has run over today's trip and going, but she has slipped from a fourth four starts back to a seventh last time out and returns after 78 days off.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 20 Aug Newcastle Flat 7.1f Standard 5/9; 9 Sep Redcar Flat 8f Good 6/9; 1 Oct Newcastle Flat 8f Standard 7/10
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Savernake (hrs_17392475268) | 3yo G | 134lb | OR 60 | draw 6 | jockey Cam Hardie | trainer Antony Brittain (14d 0/6) | headgear hp | last run 15 days | form 4606 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 100.00
    comment: Savernake is winless in his last four, with a sixth last time out and another sixth three starts back, but he's fresh enough after 15 days and has run over today's trip and going.
    DATA: model 7.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 6/9 fig 46; 19 Nov Newcastle (AW) Flat 7f Standard 10/11 fig 47; 3 Dec Southwell (AW) Flat 7f Standard 6/6 fig 47
    DATA for: Official rating 60, 6 lb above field average
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Wheres The Crumpet (hrs_28399903) | 8yo M | 121lb | OR 40 | draw 9 | jockey Aiden Brookes | trainer David Thompson (14d 0/2) | headgear - | last run 14 days | form 098859 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 160.00
    comment: Winless in her last six, Wheres The Crumpet was ninth last time out and has finished no better than a fifth, three starts back being an eighth, so she is hard to fancy.
    DATA: model 3.0% | style Held up (led 3% of runs) | runs in data 10 | last 3: 25 Jul Newcastle Flat 8f Standard To Slow 8/12; 31 Aug Ripon Flat 9.8f Soft 5/10; 4 Dec Newcastle (AW) Flat 8f Standard 9/12 fig 32
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 32, 18 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 40, 14 lb below field average; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Kilfrush Blue (hrs_55484653) | 3yo G | 124lb | OR 50 | draw 7 | jockey James Sullivan | trainer Ruth Carr (14d 0/11) | headgear - | last run 10 days | form 8-9500 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 150.00
    comment: Kilfrush Blue is winless in his last five, with unplaced efforts latest and a fifth three starts back his best finish, so he is hard to fancy. He has run on today's going and is fresh from a ten-day break, but a 124 lb burden from draw 7 offers little encouragement.
    DATA: model 4.6% | style Held up (led 3% of runs) | runs in data 4 | last 3: 17 Jun Ripon Flat 6f Good 5/5; 23 Nov Newcastle (AW) Flat 6f Standard 13/13 fig 32; 8 Dec Southwell (AW) Flat 6f Standard 12/13 fig 33
    DATA against: Best recent form figure 33, 17 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Lilac Dandy (hrs_55148590) | 3yo F | 120lb | OR 45 | draw 4 | jockey Rhys Elliott(5) | trainer Alan Brown (14d 0/6) | headgear - | last run 16 days | form 87-847 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 240.00
    comment: Lilac Dandy is hard to fancy, having finished seventh last time out, and she is winless in her last five with a fourth two starts back her best effort.
    DATA: model 1.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 23 Sep Redcar Flat 7f Good 8/8; 6 Nov Newcastle (AW) Flat 10f Standard 4/7 fig 40; 2 Dec Newcastle (AW) Flat 12.5f Standard 7/8 fig 55
    DATA for: Best recent form figure 55, 5 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Carries 9 lb less than average
    DATA against: Official rating 45, 9 lb below field average; Pace: steady gallop likely, hard to come from off the pace

## 7:00 Newcastle (AW) | race_id rac_32308283904 | All-Weather Championship Season 14 Has Begun Handicap Stakes (Div II)
Flat | Class 6 | 1m5y | going Standard | AW | 11 runners | rating band 0-60 | age 3yo+
DATA pace: Lone leader - Pallas Lord is the only habitual front-runner and may be allowed an easy lead.
- Concert Boy (hrs_29917818) | 6yo G | 131lb | OR 55 | draw 5 | jockey Jason Hart | trainer Katie Scott (14d 0/2) | headgear v | last run 14 days | form 641520 | MARKET 18.5% | 09:00 median 4.33 | Matchbook 5.10 | CHECK (skip line 4.11)
    comment: The risk is an unplaced run last time out while carrying 131 lb from stall five.
    DATA: model 9.9% | style Held up (led 3% of runs) | runs in data 19 | last 3: 21 Nov Newcastle (AW) Flat 8f Standard 5/13 fig 52; 23 Nov Newcastle (AW) Flat 8f Standard 2/14 fig 65; 4 Dec Newcastle (AW) Flat 8f Standard 10/12 fig 45
    DATA for: Best recent form figure 65, 13 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped)
- Dragonflame (hrs_43287741) | 4yo G | 134lb | OR 58 | draw 10 | jockey Paddy Bradley | trainer Rebecca Menzies (14d 1/21) | headgear v | last run 14 days | form 906071 | MARKET 18.3% | 09:00 median 4.50 | Matchbook 4.90
    comment: Dragonflame won last time out just 14 days ago, so he arrives fresh from a victory, and he has run over today's trip and going before.
    DATA: model 11.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 17 Oct Catterick Flat 14f Good 10/10 fig 45; 21 Nov Newcastle (AW) Flat 12.5f Standard 7/9 fig 48; 4 Dec Newcastle (AW) Flat 8f Standard 1/13 fig 60
    DATA for: Best recent form figure 60, 8 lb above field average; Has won at this trip or further
- Pallas Lord (hrs_24651375) | 8yo G | 122lb | OR 46 | draw 7 | jockey Clifford Lee | trainer Donald Whillans (14d 0/9) | headgear tp (1st time) | last run 14 days | form 000057 | MARKET 14.5% | 09:00 median 5.90 | Matchbook 6.20
    comment: Pallas Lord is winless in his last six, a seventh last time out and a fifth two starts back, though he has run over today's trip and going before and is fresh enough after 14 days.
    DATA: model 5.3% | style Leader (led 43% of runs) | runs in data 17 | last 3: 6 Nov Newcastle (AW) Flat 8f Standard 11/14 fig 43; 23 Nov Newcastle (AW) Flat 8f Standard 5/14 fig 57; 4 Dec Newcastle (AW) Flat 8f Standard 7/13 fig 46
    DATA for: Best recent form figure 57, 5 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Carries 8 lb less than average; First-time headgear; Pace: may get an uncontested lead
    DATA against: Official rating 46, 7 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Aged 8, older than most of this field
- Dawn Flame (hrs_55916231) | 3yo G | 135lb | OR 60 | draw 6 | jockey Andrew Mullen | trainer Jack Morland (14d 0/0) | headgear - | last run 101 days | form 353466 | MARKET 13.7% | 09:00 median 6.00 | Matchbook 6.80
    DATA: model 12.9% | style Prominent (led 23% of runs) | runs in data 13 | last 3: 14 Aug Cork Flat 8f Good 4/17; 30 Aug Cork Flat 8f Yielding 6/16; 8 Sep Galway Flat 8.4f Soft 6/14
    DATA for: Official rating 60, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average; Returns from a 101-day break
- Berkshire Phantom (hrs_30614059) | 6yo G | 135lb | OR 59 | draw 3 | jockey Shane Gray | trainer Fionn McSharry (14d 0/0) | headgear - | last run 249 days | form 6346-2 | MARKET 9.8% | 09:00 median 8.00 | Matchbook 9.60
    comment: Berkshire Phantom was second last time out and has a third and a fourth in his last five, yet he's winless in that spell and returns after 249 days off.
    DATA: model 25.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 13 Apr Newcastle Flat 8f Standard 2/11
    DATA for: Official rating 59, 6 lb above field average
    DATA against: Carries 5 lb more than average; Returns from a 249-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Nakatomi (hrs_43796501) | 4yo G | 123lb | OR 47 | draw 9 | jockey Rhys Elliott(5) | trainer Alan Brown (14d 0/6) | headgear b | last run 7 days | form 6328P4 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 11.00
    comment: He has run over today's trip and going and is back quickly after seven days, while a second four runs back is his best recent finish.
    DATA: model 5.6% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 6 Jun Musselburgh Flat 8f Good 8/11; 29 Jun Pontefract Flat 8f Good PU/9; 11 Dec Southwell (AW) Flat 8f Standard 4/12 fig 48
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 48, 4 lb below field average; Official rating 47, 6 lb below field average
- Ana Emaraaty (hrs_31725148) | 6yo G | 127lb | OR 51 | draw 2 | jockey Lauren Young(5) | trainer Jim Goldie (14d 0/8) | headgear p | last run 13 days | form 459048 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 17.00
    comment: Ana Emaraaty has been without a win in his recent outings, with an eighth last time out and a fourth two starts back, though he is winless in his last six.
    DATA: model 6.5% | style Held up (led 3% of runs) | runs in data 9 | last 3: 6 Nov Newcastle (AW) Flat 8f Standard 10/14 fig 47; 23 Nov Newcastle (AW) Flat 8f Standard 4/14 fig 61; 5 Dec Newcastle (AW) Flat 7f Standard 8/8 fig 38
    DATA for: Best recent form figure 61, 9 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Folkene (hrs_51766743) | 4yo F | 135lb | OR 59 | draw 11 | jockey Tom Eaves | trainer Roger Fell (14d 0/0) | headgear p (1st time) | last run 31 days | form 748808 | MARKET 3.7% | 09:00 median 23.00 | Matchbook 27.00
    comment: The concern is form, as she is winless in her last six and finished eighth last time, in a run of three eighths in four starts.
    DATA: model 8.6% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 6 Oct Leicester Flat 7f Good To Firm 8/10; 16 Oct Redcar Flat 7f Good 17/18 fig 22; 17 Nov Southwell (AW) Flat 7f Standard 8/11 fig 49
    DATA for: Official rating 59, 6 lb above field average; First-time headgear
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Last-run finishing speed -2.1% vs that field (faded); Poor recent finishing positions; Carries 5 lb more than average
- April Diamond (hrs_63586348) | 5yo M | 130lb | OR 54 | draw 8 | jockey Barry McHugh | trainer David Thompson (14d 0/2) | headgear - | last run 16 days | form 206178 | MARKET 3.1% | 09:00 median 19.00 | Matchbook 50.00
    comment: April Diamond has finished eighth and then seventh in her last two outings, so the recent trend is the wrong way, and carrying 130 lb from stall eight does little to help. In her favour, she won three starts back, has run over today's trip and going, and is fit after 16 days off.
    DATA: model 8.9% | style Held up (led 5% of runs) | runs in data 9 | last 3: 19 Aug Carlisle Flat 6.9f Soft 1/10; 21 Sep Hamilton Flat 8.3f Soft 7/7; 2 Dec Newcastle (AW) Flat 6f Standard 8/14 fig 48
    DATA against: Best recent form figure 48, 4 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Bosom Pals (hrs_54178523) | 3yo F | 132lb | OR 57 | draw 1 | jockey William Pyle | trainer David & Nicola Barron (14d 0/4) | headgear - | last run 99 days | form 0-4009 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 38.00
    comment: Bosom Pals returns after 99 days off, ninth last time out and winless in her last five, with a fourth four starts back her best recent effort.
    DATA: model 3.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 13 Jun Bath Flat 8f Good 13/14; 27 Jul Southwell Flat 8.1f Standard 11/13; 10 Sep Lingfield Flat 10f Standard 9/10
    DATA against: Poor recent finishing positions; Returns from a 99-day break
- Billyjoegold (hrs_62779318) | 4yo G | 121lb | OR 42 | draw 4 | jockey James Sullivan | trainer Ruth Carr (14d 0/11) | headgear - | last run 23 days | form 097009 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 85.00
    comment: Billyjoegold is hard to fancy, having finished ninth last time out and remaining winless in his last six starts, with no finish better than a seventh four starts back.
    DATA: model 1.3% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 2 Jun Newcastle Flat 8f Standard 13/13; 16 Jun Beverley Flat 7.4f Good 13/14; 25 Nov Newcastle (AW) Flat 7f Standard 9/12 fig 28
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 28, 24 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Official rating 42, 11 lb below field average; Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions

## 7:30 Newcastle (AW) | race_id rac_32307923622 | Midnite It's Actually Pretty Good Handicap Stakes
Flat | Class 4 | 5f | going Standard | AW | 13 runners | rating band 0-80 | age 3yo+
DATA pace: Even - Two likely leaders (Tees Spirit, Ashen). A fair, even gallop is most likely.
- Sports Coach (hrs_37659006) | 5yo G | 127lb | OR 72 | draw 13 | jockey Ethan Tindall(5) | trainer Antony Brittain (14d 0/6) | headgear - | last run 10 days | form 240073 | MARKET 19.4% | 09:00 median 4.00 | Matchbook 4.70 | CHECK (skip line 3.80)
    comment: Third last time out and only ten days ago, Sports Coach is fresh and has run over today's trip and going, but he's yet to win in his last six starts and a seventh two starts back shows his inconsistency.
    DATA: model 6.7% | style Midfield (led 5% of runs) | runs in data 15 | last 3: 3 Oct Redcar Flat 5f Good 11/13; 16 Oct Newcastle (AW) Flat 5f Standard 7/11 fig 69; 8 Dec Wolverhampton (AW) Flat 5f Standard 3/10 fig 71
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 71, 5 lb below field average
- Venture Capital (hrs_36179283) | 5yo G | 128lb | OR 73 | draw 3 | jockey Shane Gray | trainer Kevin Ryan (14d 0/1) | headgear v | last run 23 days | form 945883 | MARKET 12.8% | 09:00 median 6.50 | Matchbook 6.80
    comment: Venture Capital finished third last time out and has run over today's trip and going, but he is without a win in his last six starts, with an eighth two starts back, and another eighth three starts back.
    DATA: model 4.9% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 16 Oct Newcastle (AW) Flat 5f Standard 8/11 fig 69; 31 Oct Newmarket Flat 6f Good To Soft 8/10 fig 62; 25 Nov Newcastle (AW) Flat 6f Standard 3/11 fig 79
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped)
- Paddy's Day (hrs_29227226) | 6yo G | 133lb | OR 78 | draw 4 | jockey Alex Jary(3) | trainer Nigel Tinkler (14d 0/0) | headgear t | last run 14 days | form 663544 | MARKET 9.5% | 09:00 median 8.50 | Matchbook 9.60
    comment: Yet to win in his last six, that lack of a breakthrough is the main risk.
    DATA: model 9.7% | style Prominent (led 5% of runs) | runs in data 15 | last 3: 30 Oct Newcastle (AW) Flat 5f Standard 5/12 fig 83; 19 Nov Newcastle (AW) Flat 5f Standard 4/14 fig 79; 4 Dec Newcastle (AW) Flat 5f Standard 4/10 fig 74
    DATA for: Best recent form figure 83, 7 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped)
- Changeofmind (hrs_30765112) | 6yo G | 131lb | OR 76 | draw 12 | jockey David Nolan | trainer Declan Carroll (14d 0/3) | headgear v (1st time) | last run 14 days | form 075492 | MARKET 9.5% | 09:00 median 8.50 | Matchbook 9.60
    comment: Changeofmind is yet to win in his last six starts, but he showed a pickup when second last time out, just 14 days ago, and has run over today's trip and going.
    DATA: model 8.8% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 7 Nov Southwell (AW) Flat 5f Standard 4/14 fig 78; 19 Nov Newcastle (AW) Flat 5f Standard 9/14 fig 70; 4 Dec Newcastle (AW) Flat 5f Standard 2/10 fig 75
    DATA for: Has won at this trip or further; First-time headgear
- Sea Cookie (hrs_54337437) | 3yo G | 135lb | OR 80 | draw 8 | jockey James Sullivan | trainer Ruth Carr (14d 0/11) | headgear - | last run 14 days | form 102033 | MARKET 8.2% | 09:00 median 9.50 | Matchbook 11.50
    comment: Sea Cookie arrives in good heart, third last time out and third again two starts back, just 14 days after his latest run, and he has run over today's trip and going before.
    DATA: model 8.0% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 22 Aug Newmarket Flat 6f Good 11/13; 15 Sep Yarmouth Flat 5.2f Good To Soft 3/6; 4 Dec Newcastle (AW) Flat 5f Standard 3/10 fig 79
    DATA for: Official rating 80, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 5 lb more than average
- Juan Les Pins (hrs_19797358) | 9yo G | 135lb | OR 80 | draw 2 | jockey Ashley Lewis(3) | trainer Michael Appleby (14d 6/29) | headgear - | last run 6 days | form 631717 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 11.00
    comment: He has run over today's trip and on the going, though last time's seventh is a small reservation.
    DATA: model 11.5% | style Prominent (led 5% of runs) | runs in data 18 | last 3: 30 Oct Newcastle (AW) Flat 5f Standard 7/12 fig 75; 25 Nov Newcastle (AW) Flat 6f Standard 1/11 fig 85; 12 Dec Newcastle (AW) Flat 6f Standard 7/9 fig 71
    DATA for: Best recent form figure 85, 9 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 80, 5 lb above field average; Trainer 21% wins (6/29), last 14 days; Has won at this trip or further
    DATA against: Carries 5 lb more than average; Aged 9, older than most of this field
- Tees Spirit (hrs_22372525) | 8yo G | 133lb | OR 78 | draw 9 | jockey Jack Garritty | trainer Adrian Nicholls (14d 0/1) | headgear - | last run 15 days | form -90031 | MARKET 6.5% | 09:00 median 11.00 | Matchbook 15.50
    comment: Fresh from a win last time out and a third two starts back, Tees Spirit is in good heart after 15 days, and he has run over today's trip and going before.
    DATA: model 12.4% | style Leader (led 54% of runs) | runs in data 5 | last 3: 7 Nov Southwell (AW) Flat 5f Standard 10/14 fig 62; 19 Nov Newcastle (AW) Flat 5f Standard 3/14 fig 72; 3 Dec Southwell (AW) Flat 5f Standard 1/12 fig 78
    DATA for: Has won at this trip or further; Good recent finishing positions
- Fierce (hrs_31055570) | 6yo G | 120lb | OR 65 | draw 7 | jockey Edward Greatrex | trainer Paul Midgley (14d 0/4) | headgear - | wind surgery | last run 74 days | form 236266 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 16.00
    comment: He has run over this trip and on this going, though, and was second three starts back.
    DATA: model 4.3% | style Held up (led 5% of runs) | runs in data 7 | last 3: 6 Aug Southwell Flat 6.1f Standard 2/9; 16 Sep Beverley Flat 5f Good 6/12; 5 Oct Pontefract Flat 6f Good 6/12
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 65, 10 lb below field average
- Beaumadier (hrs_29748383) | 6yo G | 131lb | OR 76 | draw 11 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 1/17) | headgear - | last run 11 days | form 810412 | MARKET 5.8% | 09:00 median 11.00 | Matchbook 20.00
    comment: Beaumadier arrives in decent heart, second last time out and a winner two starts back, just 11 days ago, and he has run over today's trip and going.
    DATA: model 9.8% | style Midfield (led 23% of runs) | runs in data 19 | last 3: 24 Nov Wolverhampton (AW) Flat 5f Standard 4/9 fig 78; 4 Dec Newcastle (AW) Flat 5f Standard 1/10 fig 75; 7 Dec Lingfield (AW) Flat 5f Standard 2/5 fig 73
    DATA for: Has won at this trip or further; Good recent finishing positions
- Leading Times (hrs_57041586) | 4yo G | 136lb | OR 81 | draw 10 | jockey Paddy Bradley | trainer Rebecca Menzies (14d 1/21) | headgear - | last run 20 days | form 2-1617 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.00
    comment: Leading Times won two starts back and four starts back, but he was only seventh last time out, and the yard's 1/21 recent run is a worry.
    DATA: model 8.0% | style Held up (led 4% of runs) | runs in data 4 | last 3: 16 Oct Newcastle (AW) Flat 5f Standard 6/11 fig 77; 7 Nov Southwell (AW) Flat 5f Standard 1/14 fig 83; 28 Nov Southwell (AW) Flat 5f Standard 7/7 fig 71
    DATA for: Best recent form figure 83, 7 lb above field average; Official rating 81, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Ashen (hrs_39060749) | 4yo G | 122lb | OR 67 | draw 6 | jockey Lauren Young(5) | trainer Jim Goldie (14d 0/8) | headgear p | last run 44 days | form 523343 | MARKET 5.6% | 09:00 median 12.00 | Matchbook 19.00
    comment: Ashen is consistent but yet to win in his last six, with thirds in three of them including last time out, and a 44-day break to overcome.
    DATA: model 7.0% | style Leader (led 38% of runs) | runs in data 15 | last 3: 8 Oct Ayr Flat 7.2f Heavy 3/10; 20 Oct Newcastle (AW) Flat 5f Standard 4/13 fig 63; 4 Nov Musselburgh Flat 7f Soft 3/12 fig 68
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 68, 8 lb below field average; Official rating 67, 8 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Our Absent Friends (hrs_20977796) | 8yo G | 124lb | OR 69 | draw 5 | jockey Jason Hart | trainer Tristan Davidson (14d 0/2) | headgear - | last run 14 days | form 392000 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 100.00
    DATA: model 2.4% | style Prominent (led 23% of runs) | runs in data 21 | last 3: 16 Oct Haydock Flat 5f Heavy 14/14 fig 17; 19 Nov Newcastle (AW) Flat 5f Standard 11/14 fig 60; 4 Dec Newcastle (AW) Flat 5f Standard 10/10 fig 57
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 60, 16 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 69, 6 lb below field average; Poor recent finishing positions
- Jack The Bachelor (hrs_52897194) | 3yo G | 135lb | OR 80 | draw 1 | jockey Cam Hardie | trainer Antony Brittain (14d 0/6) | headgear h | last run 20 days | form 603-45 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 180.00
    comment: Fit after 20 days off, Jack The Bachelor has run over today's trip and going, though his finishing line has slipped from a third to a fourth to a fifth.
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 23 Jan Southwell Flat 5f Standard 4/7; 28 Nov Southwell (AW) Flat 5f Standard 5/6 fig 68
    DATA for: Official rating 80, 5 lb above field average
    DATA against: Best recent form figure 68, 8 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Carries 5 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
