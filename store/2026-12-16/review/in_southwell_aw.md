# Card review packet: Southwell (AW), 2026-12-16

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


## 1:27 Southwell (AW) | race_id rac_32307727985 | All-Weather Championships Nursery Handicap Stakes
Flat | Class 6 | 4f214y | going Standard | AW | 13 runners | rating band 0-65 | age 2yo
DATA pace: Lone leader - Mystic Unicorn is the only habitual front-runner and may be allowed an easy lead.
- North Coates (hrs_17390793952) | 2yo G | 117lb | OR 47 | draw 4 | jockey Joanna Mason | trainer Michael & David Easterby (14d 1/13) | headgear - | last run 27 days | form 567523 | MARKET 17.9% | 09:00 median 4.50 | Matchbook 5.10 | CHECK (skip line 4.27)
    comment: North Coates is winless in his last six, though a third last time out and a second two starts back show he is in better heart, and he has run over today's trip and going.
    DATA: model 6.2% | style Held up (led 5% of runs) | runs in data 6 | last 3: 28 Sep Hamilton Flat 6f Soft 5/7; 30 Sep Musselburgh Flat 5f Good To Soft 2/6; 19 Nov Newcastle (AW) Flat 6f Standard 3/12 fig 52
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 9 lb less than average
    DATA against: Official rating 47, 7 lb below field average; Course: hold-up horses have won 0.6× their fair share at 5f here
- Quiet Soul (hrs_64135092) | 2yo F | 129lb | OR 59 | draw 5 | jockey Jason Hart | trainer Michael Herrington (14d 0/3) | headgear p (1st time) | last run 41 days | form 385467 | MARKET 13.1% | 09:00 median 6.00 | Matchbook 7.40
    comment: The risk is form that has tailed off, with a seventh last time out and no win in her last six starts.
    DATA: model 10.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 31 Aug Southwell Flat 5f Standard 4/10; 15 Oct Southwell (AW) Flat 5f Standard 6/12 fig 60; 5 Nov Southwell (AW) Flat 6f Standard 7/13 fig 56
    DATA for: Best recent form figure 60, 7 lb above field average; First-time headgear
- Kalahari Flame (hrs_64168041) | 2yo F | 128lb | OR 58 | draw 9 | jockey Andrew Mullen | trainer Ben Haslam (14d 0/5) | headgear - | last run 25 days | form 932 | MARKET 10.4% | 09:00 median 7.00 | Matchbook 9.80
    comment: Kalahari Flame comes in off a second last time out and a third two starts back, after a ninth three starts back, and she has run over today's trip and going before.
    DATA: model 6.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 16 May Thirsk Flat 5f Good 9/10; 27 Oct Catterick Flat 5f Soft 3/9 fig 52; 21 Nov Newcastle (AW) Flat 5f Standard 2/6 fig 55
    DATA for: Good recent finishing positions
- Silent Sadhu (hrs_66005093) | 2yo G | 135lb | OR 65 | draw 13 | jockey Clifford Lee | trainer J. R. Jenkins (14d 1/6) | headgear - | last run 60 days | form 6845 | MARKET 9.8% | 09:00 median 8.00 | Matchbook 9.60
    comment: Silent Sadhu has run over today's trip and going before, and a fifth last time out and a fourth two starts back are better than his earlier efforts, and he returns after a 60-day break.
    DATA: model 9.5% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 25 Jul Ascot Flat 6f Good To Firm 8/9; 22 Aug Newmarket Flat 6f Good 4/6; 17 Oct Southwell (AW) Flat 5f Standard 5/12 fig 62
    DATA for: Best recent form figure 62, 9 lb above field average; Official rating 65, 11 lb above field average
    DATA against: Carries 9 lb more than average
- Lion of Persia (hrs_63810810) | 2yo G | 128lb | OR 58 | draw 12 | jockey Edward Greatrex | trainer Robert Cowell (14d 0/5) | headgear p (1st time) | last run 61 days | form 8426 | MARKET 8.7% | 09:00 median 8.50 | Matchbook 11.50
    comment: Lion of Persia is winless in his last four, though a second two starts back shows he can be competitive, and he has run over today's trip.
    DATA: model 10.8% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 4 Jul Nottingham Flat 5f Good To Firm 4/5; 15 Jul Catterick Flat 5f Good To Firm 2/10; 16 Oct Redcar Flat 5f Good 6/9 fig 54
    DATA for: First-time headgear
- C'Est Lui (hrs_64135001) | 2yo G | 123lb | OR 53 | draw 10 | jockey Luke Morris | trainer Dylan Cunha (14d 1/12) | headgear b (1st time) | last run 16 days | form 475344 | MARKET 7.1% | 09:00 median 11.00 | Matchbook 13.50
    DATA: model 8.9% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 15 Oct Southwell (AW) Flat 5f Standard 3/12 fig 57; 24 Nov Lingfield (AW) Flat 5f Standard 4/10 fig 52; 30 Nov Wolverhampton (AW) Flat 5f Standard 4/10 fig 56
    DATA for: Best recent form figure 57, 4 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); First-time headgear
- Muve On (hrs_17392199916) | 2yo G | 130lb | OR 60 | draw 1 | jockey Duran Fentiman | trainer Tim Easterby (14d 0/7) | headgear - | last run 50 days | form 5337 | MARKET 7.0% | 09:00 median 11.00 | Matchbook 14.50
    comment: Muve On arrives winless in his last four, though two thirds in that spell show he can get involved, and he has run over today's trip; a seventh last time out and 50 days off hold him back, while 130 lb from stall one is a neutral fact.
    DATA: model 15.5% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 22 Sep Beverley Flat 5f Good 3/13; 8 Oct Ayr Flat 6f Heavy 3/7; 27 Oct Catterick Flat 5f Soft 7/9 fig 51
    DATA for: Official rating 60, 6 lb above field average; Good recent finishing positions
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights)
- Mystic Unicorn (hrs_17390110787) | 2yo F | 130lb | OR 54 | draw 8 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 3/18) | headgear t | last run 4 days | form 955001 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 15.50
    comment: Fresh from a win last time out, just four days ago, Mystic Unicorn has run over today's trip and going, but she was unplaced in the two runs before that and carries 130 lb from stall eight.
    DATA: model 4.5% | style Prominent (led 54% of runs) | runs in data 6 | last 3: 22 Sep Southwell Flat 7.1f Standard 10/10; 23 Oct Wolverhampton (AW) Flat 6f Standard 13/13 fig 28; 12 Dec Newcastle (AW) Flat 6f Standard 1/8 fig 59
    DATA for: Best recent form figure 59, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
- Past Passion (hrs_60821201) | 2yo F | 129lb | OR 59 | draw 11 | jockey Harry Davies | trainer Jonathan Portman (14d 1/9) | headgear - | last run 22 days | form 043467 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 17.00
    comment: The risk is her recent slide, a sixth then a seventh last time out, with 129 lb to carry from stall 11.
    DATA: model 15.1% | style Prominent (led 29% of runs) | runs in data 10 | last 3: 29 Sep Bath Flat 5.7f Good To Firm 4/11; 2 Nov Wolverhampton (AW) Flat 5f Standard 6/11 fig 55; 24 Nov Lingfield (AW) Flat 5f Standard 7/10 fig 55
- Dadawada (hrs_66234973) | 2yo F | 123lb | OR 53 | draw 3 | jockey Olivia Tubb(5) | trainer Christopher Kellett (14d 0/1) | headgear - | last run 44 days | form 460781 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 16.50
    comment: She has run over today's trip and going, and carries 123 lb from draw 3.
    DATA: model 4.7% | style Held up (led 4% of runs) | runs in data 7 | last 3: 28 Sep Hamilton Flat 6f Soft 7/7; 16 Oct Redcar Flat 5f Good 8/9 fig 38; 2 Nov Wolverhampton (AW) Flat 5f Standard 1/11 fig 54
    DATA for: Has won at this trip or further
    DATA against: Course: hold-up horses have won 0.6× their fair share at 5f here
- Debutante (hrs_66586072) | 2yo F | 129lb | OR 59 | draw 2 | jockey Ashley Lewis(3) | trainer Ed Walker (14d 0/13) | headgear t | last run 25 days | form 435 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 29.00
    comment: Winless in her last three, Debutante was a fifth last time out after a third two starts back, and her 25-day break is fine, but carrying 129 lb off an official 59 makes her hard to fancy.
    DATA: model 4.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 25 Jul Salisbury Flat 6f Good To Firm 4/4; 4 Nov Nottingham Flat 5f Soft 3/4 fig 46; 21 Nov Newcastle (AW) Flat 5f Standard 5/6 fig 35
    DATA against: Best recent form figure 46, 7 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Trainer 0 wins from 13 runs, last 14 days
- Mr Darling (hrs_64294881) | 2yo G | 116lb | OR 46 | draw 7 | jockey Cam Hardie | trainer Bryan & Beth Smart (14d 0/7) | headgear - | last run 161 days | form 0666 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 38.00
    DATA: model 1.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 12 May Beverley Flat 5f Good To Firm 6/6; 20 Jun Redcar Flat 6f Good 6/9; 8 Jul Catterick Flat 5f Good To Firm 6/9
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 46, 8 lb below field average; Poor recent finishing positions; Returns from a 161-day break; Course: hold-up horses have won 0.6× their fair share at 5f here
- Lucky Larry (hrs_65380539) | 2yo G | 115lb | OR 35 | draw 6 | jockey Kieran O'Neill | trainer Dylan Cunha (14d 1/12) | headgear b (1st time) | last run 6 days | form 090080 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 90.00
    comment: Lucky Larry is winless in his last six, unplaced last time out and an eighth two starts back, so he is hard to fancy off 115 lb from stall six.
    DATA: model 2.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 7 Nov Southwell (AW) Flat 6f Standard 11/13 fig 31; 24 Nov Lingfield (AW) Flat 5f Standard 8/10 fig 25; 10 Dec Chelmsford (AW) Flat 6f Standard 10/11 fig 3
    DATA for: Carries 11 lb less than average; First-time headgear
    DATA against: Best recent form figure 31, 22 lb below field average; Official rating 35, 19 lb below field average; Last-run finishing speed -3.2% vs that field (faded); Poor recent finishing positions

## 2:00 Southwell (AW) | race_id rac_32307729922 | Midnite:Built For 2026 Not 2006 Handicap Stakes
Flat | Class 5 | 4f214y | going Standard | AW | 7 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Teardrops (hrs_39962335) | 4yo G | 126lb | OR 56 | draw 7 | jockey Harry Vigors(5) | trainer Tony Carroll (14d 4/48) | headgear b | last run 5 days | form 003311 | MARKET 38.1% | 09:00 median 2.38 | Matchbook 2.48
    DATA: model 20.7% | style Prominent (led 3% of runs) | runs in data 15 | last 3: 23 Nov Newcastle (AW) Flat 6f Standard 3/13 fig 54; 2 Dec Newcastle (AW) Flat 6f Standard 1/14 fig 59; 11 Dec Southwell (AW) Flat 5f Standard 1/12 fig 69
    DATA for: Recent figures 13 lb above its current mark (looks well handicapped); Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Official rating 56, 7 lb below field average
- Dc Cogent (hrs_46913300) | 4yo G | 125lb | OR 60 | draw 1 | jockey Oisin McSweeney | trainer Bryan & Beth Smart (14d 0/7) | headgear - | last run 21 days | form 373292 | MARKET 20.2% | 09:00 median 4.33 | Matchbook 4.80
    comment: Runner-up last time out and a third four starts back show Dc Cogent is capable of going close, and he has run over today's trip and going, yet he is winless in his last six and a ninth two starts back shows his inconsistency.
    DATA: model 11.7% | style Prominent (led 3% of runs) | runs in data 13 | last 3: 15 Sep Redcar Flat 5f Good 2/13; 1 Oct Newcastle Flat 5f Standard 9/9; 25 Nov Newcastle (AW) Flat 5f Standard 2/14 fig 65
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
- Fletcher's Flight (hrs_36921388) | 6yo G | 130lb | OR 65 | draw 6 | jockey Clifford Lee | trainer Charlie Wallis (14d 0/4) | headgear tp | last run 41 days | form 740321 | MARKET 11.8% | 09:00 median 7.00 | Matchbook 8.80
    comment: Fletcher's Flight arrives a last-time-out winner, with a second and a third before that, and he has run over today's trip and going before.
    DATA: model 29.7% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 3 Oct Southwell Flat 5f Standard 3/10; 22 Oct Southwell (AW) Flat 5f Standard 2/11 fig 60; 5 Nov Southwell (AW) Flat 5f Standard 1/13 fig 74
    DATA for: Best recent form figure 74, 8 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Mattice (hrs_24686389) | 7yo G | 135lb | OR 70 | draw 5 | jockey Joanna Mason | trainer Ruth Carr (14d 0/14) | headgear - | last run 13 days | form 3115-0 | MARKET 10.5% | 09:00 median 8.00 | Matchbook 9.60
    comment: The main risk is a flat recent run, unplaced last time and a fifth two starts back, so he must bounce back carrying 135 lb from stall five.
    DATA: model 14.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 3 Dec Southwell (AW) Flat 5f Standard 10/12 fig 60
    DATA for: Official rating 70, 7 lb above field average
    DATA against: Best recent form figure 60, 6 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Trainer 0 wins from 14 runs, last 14 days; Carries 6 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on; Aged 7, older than most of this field
- Herakles (hrs_32568480) | 6yo G | 129lb | OR 64 | draw 3 | jockey Jason Hart | trainer Paul Midgley (14d 0/3) | headgear - | wind surgery | last run 23 days | form 214008 | MARKET 7.9% | 09:00 median 11.00 | Matchbook 13.00
    comment: The risk is a faded recent run, with an eighth last time out and nothing better since.
    DATA: model 6.0% | style Held up (led 5% of runs) | runs in data 8 | last 3: 20 Oct Newcastle (AW) Flat 5f Standard 13/13 fig 52; 6 Nov Newcastle (AW) Flat 5f Standard 12/14 fig 50; 23 Nov Newcastle (AW) Flat 5f Standard 8/13 fig 58
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 58, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.6× their fair share at 5f here
- Sir Alfie (hrs_52897201) | 3yo G | 134lb | OR 69 | draw 2 | jockey Kieren Fox | trainer Charlie Pike (14d 0/8) | headgear t | last run 88 days | form 089469 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 15.50
    comment: The 88-day break is the one query.
    DATA: model 6.4% | style Held up (led 8% of runs) | runs in data 8 | last 3: 25 Jul Lingfield Flat 6f Good To Firm 4/5; 15 Aug Lingfield Flat 6f Standard 6/8; 19 Sep Newmarket Flat 6f Good 9/9
    DATA for: Official rating 69, 6 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.6× their fair share at 5f here
- Fordham Flyer (hrs_56094843) | 3yo G | 123lb | OR 58 | draw 4 | jockey Cam Hardie | trainer Philip Kirby (14d 1/13) | headgear - | last run 23 days | form -99607 | MARKET 4.9% | 09:00 median 19.00 | Matchbook 20.00
    comment: He has run over today's trip and going before and is fit enough after 23 days off, but that is about all he has going for him.
    DATA: model 10.8% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 16 Oct Haydock Flat 5f Heavy 6/14 fig 68; 26 Oct Redcar Flat 6f Heavy 12/14 fig 34; 23 Nov Newcastle (AW) Flat 5f Standard 7/13 fig 54
    DATA for: Recent figures 10 lb above its current mark (looks well handicapped); Carries 6 lb less than average
    DATA against: Official rating 58, 5 lb below field average; Poor recent finishing positions

## 2:35 Southwell (AW) | race_id rac_32307731859 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 5 | 1m4f14y | going Standard | AW | 11 runners | rating band 0-75 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Sigliosa (hrs_53116294) | 4yo G | 133lb | OR 73 | draw 6 | jockey Hector Crouch | trainer Dan Horsford (14d 1/2) | headgear - | last run 55 days | form 3-6343 | MARKET 25.9% | 09:00 median 3.25 | Matchbook 3.55 | CHECK (skip line 3.09)
    comment: Sigliosa arrives consistent, with a third last time out, a fourth two starts back and another third three starts back, and he has run over today's trip and going before.
    DATA: model 14.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 12 Sep Chester Flat 12.3f Soft 3/11; 7 Oct Nottingham Flat 10.2f Good To Soft 4/10; 22 Oct Southwell (AW) Flat 11f Standard 3/11 fig 71
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Good recent finishing positions
- Dance Time (hrs_32401810) | 6yo M | 131lb | OR 71 | draw 9 | jockey Laura Pearson | trainer David Loughnane (14d 3/13) | headgear - | last run 23 days | form 3V2342 | MARKET 13.6% | 09:00 median 6.00 | Matchbook 7.00
    comment: Dance Time is yet to win in her last six starts but arrives in solid shape, a second last time out after a fourth two starts back, 23 days since that run.
    DATA: model 14.5% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 18 Aug Wolverhampton Flat 14f Standard 3/9; 4 Sep Haydock Flat 14f Heavy 4/8; 23 Nov Wolverhampton (AW) Flat 12f Standard 2/11 fig 74
    DATA for: Best recent form figure 74, 4 lb above field average; Trainer 23% wins (3/13), last 14 days; Good recent finishing positions
- Maestro Del Mar (hrs_48498996) | 4yo G | 133lb | OR 73 | draw 8 | jockey Dylan Hogan | trainer Ismail Mohammed & Jose Santos (14d 0/3) | headgear p | last run 28 days | form 324325 | MARKET 13.5% | 09:00 median 6.00 | Matchbook 7.00
    comment: Consistent type who has finished second, third, fourth, second and third in the five runs before a fifth last time out, and he has run over today's trip and going before, off a 28-day break.
    DATA: model 16.5% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 27 Sep Epsom Downs Flat 10.1f Good 3/6; 2 Nov Chelmsford (AW) Flat 10f Standard 2/8 fig 75; 18 Nov Kempton (AW) Flat 12f Standard / Slow 5/13 fig 71
    DATA for: Best recent form figure 75, 5 lb above field average; Good recent finishing positions
- Bint Al Daar (hrs_31550491) | 6yo M | 123lb | OR 63 | draw 10 | jockey Joanna Mason | trainer Kevin & Lauren Frost (14d 0/11) | headgear v | last run 19 days | form 048744 | MARKET 9.7% | 09:00 median 9.00 | Matchbook 9.60
    comment: Bint Al Daar has finished fourth in her last two starts, and she has run over today's trip and going before, but she is yet to win in her last six and is carrying 123 lb.
    DATA: model 4.2% | style Held up (led 3% of runs) | runs in data 13 | last 3: 22 Oct Southwell (AW) Flat 11f Standard 7/11 fig 61; 3 Nov Wolverhampton (AW) Flat 12f Standard 4/7 fig 58; 27 Nov Southwell (AW) Flat 12f Standard 4/13 fig 69
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Last-run finishing speed +3.3% vs that field (finished strongly); Carries 7 lb less than average
    DATA against: Official rating 63, 7 lb below field average; Trainer 0 wins from 11 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Celestias Comet (hrs_45855299) | 4yo F | 130lb | OR 70 | draw 3 | jockey Jonny Peate | trainer James Fanshawe (14d 1/6) | headgear h | last run 25 days | form 517294 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 12.00
    comment: The risk is consistency, with a ninth two starts back among a patchy recent record.
    DATA: model 12.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 1 Oct Nottingham Flat 10.2f Good 2/14; 22 Oct Southwell (AW) Flat 11f Standard 9/11 fig 64; 21 Nov Lingfield (AW) Flat 10f Standard 4/12 fig 66
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly)
- Something Splendid (hrs_44015888) | 4yo G | 133lb | OR 73 | draw 11 | jockey George Wood | trainer Ross Burdon (14d 0/2) | headgear - | last run 55 days | form -97168 | MARKET 8.1% | 09:00 median 11.00 | Matchbook 11.00
    comment: Something Splendid won three starts back but has since finished a sixth, then an eighth last time out, and returns after 55 days off.
    DATA: model 13.1% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 30 Aug Yarmouth Flat 10.1f Good To Soft 1/8; 11 Sep Doncaster Flat 10.2f Good 6/17; 22 Oct Newmarket Flat 10f Soft 8/9 fig 63
    DATA against: Best recent form figure 63, 7 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights)
- Appier (hrs_25427731) | 7yo G | 135lb | OR 75 | draw 7 | jockey Harry Davies | trainer Tony Carroll (14d 4/48) | headgear - | last run 15 days | form 134603 | MARKET 7.4% | 09:00 median 11.00 | Matchbook 13.00
    comment: The risk is a patchy middle spell, with a sixth and an unplaced run in the three starts before that, and 135 lb to carry.
    DATA: model 2.6% | style Held up (led 5% of runs) | runs in data 12 | last 3: 19 Sep Newmarket Flat 18f Good 6/6; 10 Oct Newmarket Flat 18f Good 27/29; 1 Dec Wolverhampton (AW) Flat 12f Standard 3/6 fig 76
    DATA for: Best recent form figure 76, 6 lb above field average; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Star Time (hrs_42261212) | 5yo G | 133lb | OR 73 | draw 1 | jockey Luke Morris | trainer Alan King (14d 0/19) | headgear h (1st time) | last run 49 days | form 583618 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 14.00
    comment: Star Time was beaten into eighth last time out and has been off for 49 days, which makes him hard to fancy, though he did win two starts back and has run over today's trip and going.
    DATA: model 12.9% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 4 Sep Haydock Flat 11.6f Heavy 6/12; 9 Oct Kempton Flat 12f Standard To Slow 1/7; 28 Oct Kempton (AW) Flat 12f Standard / Slow 8/10 fig 65
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Best recent form figure 65, 5 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Trainer 0 wins from 19 runs, last 14 days
- Narragansett (hrs_41228936) | 5yo G | 128lb | OR 68 | draw 4 | jockey Taylor Fisher | trainer Neil Mulholland (14d 5/35) | headgear h | last run 84 days | form 17/0-5 | MARKET 3.2% | 09:00 median 23.00 | Matchbook 34.00
    DATA: model 3.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 23 Sep Kempton Flat 11f Standard To Slow 5/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Thankyou Baroness (hrs_45378403) | 5yo M | 121lb | OR 61 | draw 5 | jockey Alice Bond(5) | trainer Mrs Ilka Gansera-Leveque (14d 0/1) | headgear t (1st time) | last run 65 days | form -06838 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 80.00
    comment: Thankyou Baroness is hard to fancy, beaten in eighth last time out and off for 65 days since, winless in her last five, with a third two starts back her only bright spot.
    DATA: model 2.5% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 10 Sep Epsom Downs Flat 10.1f Good To Soft 8/9; 3 Oct Southwell Flat 14.1f Standard 3/5; 12 Oct Kempton Flat 16f Standard To Slow 8/9
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Official rating 61, 9 lb below field average
- Fitzroy Gardens (hrs_44450553) | 4yo F | 133lb | OR 73 | draw 2 | jockey Aiden Brookes | trainer Micky Hammond & Becky Smith (14d 2/17) | headgear b | last run 254 days | form 9/641- | MARKET 1.5% | 09:00 median 34.00 | Matchbook 120.00
    comment: Fitzroy Gardens won last time out and has run over today's trip and going, but that came after a fourth two starts back, a sixth and a ninth, and she returns from 254 days off carrying 133 lb.
    DATA: model 3.6% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 4 Mar Catterick Hurdle 15.7f Good 3/8; 6 Apr Fakenham Hurdle 16f Good 5/6
    DATA against: Last-run finishing speed -2.6% vs that field (faded); Returns from a 254-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 3:10 Southwell (AW) | race_id rac_32307733796 | Midnite Built Different Handicap Stakes
Flat | Class 6 | 1m3f23y | going Standard | AW | 13 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - Lednikov is the only habitual front-runner and may be allowed an easy lead.
- Lohengrin (hrs_36515612) | 6yo G | 129lb | OR 49 | draw 2 | jockey Oisin Orr | trainer Hugo Palmer (14d 1/10) | headgear tp | last run 92 days | form 087320 | MARKET 16.5% | 09:00 median 5.00 | Matchbook 5.60 | CHECK (skip line 4.75)
    comment: Lohengrin is yet to win in his last six, though a second two starts back and a third three starts back show he can get involved, and he has run over today's trip and going. Against that, he was unplaced last time and returns after 92 days off, carrying 129 lb from draw 2.
    DATA: model 8.0% | style Midfield (led 23% of runs) | runs in data 12 | last 3: 27 Aug Navan Flat 8.1f Good 3/13; 10 Sep Laytown Flat 7f Standard 2/10; 15 Sep Punchestown Flat 9.1f Good 11/14
    DATA for: Good recent finishing positions
    DATA against: Returns from a 92-day break
- Tales Old As Time (hrs_55700848) | 3yo G | 132lb | OR 55 | draw 11 | jockey Ashley Lewis(3) | trainer Edward Smyth-Osbourne (14d 1/5) | headgear - | last run 42 days | form 0-7454 | MARKET 14.9% | 09:00 median 5.50 | Matchbook 6.00
    comment: Fourth last time out and a fifth two starts back suggest he's in the right ballpark, though he's yet to win in his last five and returns after 42 days off.
    DATA: model 11.4% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 27 Aug Ffos Las Flat 10f Good 4/9; 9 Oct Kempton Flat 12f Standard To Slow 5/7; 4 Nov Kempton (AW) Flat 12f Standard / Slow 4/14 fig 56
    DATA for: Best recent form figure 56, 5 lb above field average; Trainer 20% wins (1/5), last 14 days
- Habari (hrs_46077934) | 4yo G | 132lb | OR 52 | draw 10 | jockey Jason Hart | trainer Daragh Bourke (14d 0/6) | headgear - | last run 50 days | form 07-870 | MARKET 12.1% | 09:00 median 6.50 | Matchbook 7.80
    comment: Habari is winless in his last five, finishing seventh two starts back and eighth three starts back, and he returns after 50 days off.
    DATA: model 5.9% | style Held up (led 4% of runs) | runs in data 3 | last 3: 23 Apr Beverley Flat 8.5f Good To Firm 8/9; 16 Oct Newcastle (AW) Flat 12.5f Standard 7/12 fig 49; 27 Oct Catterick Flat 16f Soft 12/12
    DATA against: Poor recent finishing positions
- Metallic (hrs_17390409085) | 3yo G | 127lb | OR 50 | draw 14 | jockey Dylan Hogan | trainer Ollie Sangster (14d 3/14) | headgear p | last run 9 days | form 800007 | MARKET 11.1% | 09:00 median 7.00 | Matchbook 8.60
    comment: Metallic is winless in his last six, with a seventh last time out and unplaced efforts in the four runs before that, so he is hard to fancy. He has run over today's trip and going and is back quickly after nine days, but 127 lb from stall 14 is a big ask on a mark of 50.
    DATA: model 7.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 7 Oct Navan Flat 5.8f Yielding 10/13; 15 Oct Curragh (IRE) Flat 9f Yielding To Soft 12/19 fig 44; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 7/12 fig 45
    DATA for: Trainer 21% wins (3/14), last 14 days
    DATA against: Best recent form figure 45, 6 lb below field average; Poor recent finishing positions
- Cameclose (hrs_56338548) | 3yo G | 129lb | OR 52 | draw 4 | jockey Harry Davies | trainer Tony Carroll (14d 4/48) | headgear - | last run 14 days | form 926919 | MARKET 8.0% | 09:00 median 9.50 | Matchbook 12.50
    comment: Cameclose has been patchy, a ninth last time out, and a winner two starts back, though he has also finished ninth twice more in his last six.
    DATA: model 8.8% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 27 Aug Navan Flat 14f Good 9/18; 7 Nov Southwell (AW) Flat 12f Standard 1/10 fig 52; 2 Dec Southwell (AW) Flat 14f Standard 9/9 fig 27
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -5.4% vs that field (faded)
- Pangbourne (hrs_60310726) | 3yo F | 132lb | OR 55 | draw 5 | jockey Owen Lewis(5) | trainer Roger Teal (14d 2/10) | headgear - | last run 69 days | form 5533D5 | MARKET 5.6% | 09:00 median 13.00 | Matchbook 18.50
    comment: The main risk is a 69-day layoff, plus she is yet to win in her last six and carries 132 lb from stall five.
    DATA: model 7.0% | style Held up (led 8% of runs) | runs in data 12 | last 3: 16 Sep Sandown Flat 9.9f Good 3/11; 29 Sep Bath Flat 10.2f Good To Firm 10/10; 8 Oct Bath Flat 10.2f Good 5/9
    DATA for: Trainer 20% wins (2/10), last 14 days
- Rogue Sea (hrs_35039361) | 6yo G | 135lb | OR 55 | draw 9 | jockey Taylor Fisher | trainer John & Rhys Flint (14d 0/2) | headgear - | last run 15 days | form 7-8076 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 17.00
    comment: Rogue Sea is winless in his last five and was sixth last time out, 15 days ago, but he has run over today's trip and on this going before.
    DATA: model 9.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 29 Oct Bath Flat 8f Soft 10/14 fig 46; 16 Nov Wolverhampton (AW) Flat 12f Standard 7/11 fig 54; 1 Dec Kempton (AW) Flat 11f Standard / Slow 6/13 fig 55
    DATA for: Best recent form figure 55, 4 lb above field average
    DATA against: Poor recent finishing positions; Carries 5 lb more than average
- Freddy Robinson (hrs_25082330) | 7yo G | 135lb | OR 55 | draw 6 | jockey Faye McManoman | trainer Brian Ellison (14d 1/10) | headgear - | last run 13 days | form 224466 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 18.50
    comment: Freddy Robinson has been consistent, with seconds five and six starts back and a fourth three starts back, and he has run over today's trip and going before after just 13 days off.
    DATA: model 8.3% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 23 Oct Wolverhampton (AW) Flat 9.5f Standard 6/10 fig 47; 30 Oct Newcastle (AW) Flat 10f Standard 6/14 fig 55; 3 Dec Market Rasen Hurdle 16.5f Good To Soft 3/6 fig 107
    DATA for: Best recent form figure 55, 4 lb above field average
    DATA against: Carries 5 lb more than average
- Suitcase Smith (hrs_53960207) | 4yo G | 126lb | OR 46 | draw 13 | jockey Gina Mangan | trainer John Berry (14d 0/1) | headgear - | last run 41 days | form 796475 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 21.00
    comment: Winless in his last six, Suitcase Smith has finished fifth, seventh, fourth, sixth, ninth and seventh, so he is hard to fancy, and he has been off 41 days. On the plus side, he has run over today's trip and going before, and a fourth three starts back is his best recent effort.
    DATA: model 5.8% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 15 Jul Yarmouth Flat 11.5f Good To Firm 4/7; 11 Aug Lingfield Flat 12f Standard 7/11; 5 Nov Chelmsford (AW) Flat 10f Standard 5/13 fig 50
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Official rating 46, 5 lb below field average
- Lednikov (hrs_28707154) | 8yo G | 127lb | OR 47 | draw 3 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 2/20) | headgear b | last run 53 days | form 743574 | MARKET 4.4% | 09:00 median 19.00 | Matchbook 21.00
    comment: Lednikov is winless in his last six, with a fourth last time out the best of a modest bunch bar a third four starts back, and a 53-day break adds doubt.
    DATA: model 5.0% | style Prominent (led 43% of runs) | runs in data 15 | last 3: 31 Aug Southwell Flat 14.1f Standard 5/6; 28 Sep Wolverhampton Flat 14f Standard 7/10; 24 Oct Southwell (AW) Flat 12f Standard 4/14 fig 42
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 42, 9 lb below field average; Aged 8, older than most of this field
- Venturing (hrs_54149893) | 3yo G | 128lb | OR 51 | draw 8 | jockey William Carson | trainer Tony Carroll (14d 4/48) | headgear t | last run 9 days | form 874036 | MARKET 4.3% | 09:00 median 15.00 | Matchbook 27.00
    DATA: model 9.7% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 10/10 fig 34; 24 Nov Lingfield (AW) Flat 10f Standard 3/14 fig 55; 7 Dec Wolverhampton (AW) Flat 12f Standard 6/10 fig 50
    DATA for: Best recent form figure 55, 4 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Neddies Boy (hrs_28637623) | 8yo G | 126lb | OR 46 | draw 7 | jockey Shane Gray | trainer Daragh Bourke (14d 0/6) | headgear t | last run 19 days | form -86277 | MARKET 4.0% | 09:00 median 17.00 | Matchbook 28.00
    comment: Neddies Boy has finished seventh in each of his last two outings and is winless in his last five, so he is hard to fancy, though a second three starts back shows he can run better.
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 30 Sep Catterick Flat 15.9f Good 2/9; 4 Nov Musselburgh Flat 16f Soft 7/11 fig 33; 27 Nov Southwell (AW) Flat 16.5f Standard 7/13 fig 41
    DATA against: Best recent form figure 41, 10 lb below field average; Official rating 46, 5 lb below field average; Aged 8, older than most of this field
- Six Blue (hrs_51523864) | 6yo M | 131lb | OR 51 | draw 1 | jockey Seamus Cronin(3) | trainer Richard Phillips (14d 0/7) | headgear - | last run 16 days | form 508642 | MARKET 3.9% | 09:00 median 19.00 | Matchbook 27.00
    comment: Six Blue comes here in her best form, a second last time out just 16 days ago, and she has run over today's trip and going before.
    DATA: model 7.0% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 18 Sep Wolverhampton Flat 12.2f Standard 6/7; 26 Oct Leicester Flat 10f Soft 4/16 fig 56; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 2/12 fig 52
    DATA for: Best recent form figure 56, 5 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped)

## 3:40 Southwell (AW) | race_id rac_32307735733 | AWC Finals Day At Newcastle 26th March Handicap Stakes
Flat | Class 5 | 1m13y | going Standard | AW | 8 runners | rating band 0-70 | age 4yo+
DATA pace: Lone leader - Danehill Star is the only habitual front-runner and may be allowed an easy lead.
- Asian Journey (hrs_54525618) | 5yo G | 130lb | OR 65 | draw 5 | jockey Rhys Elliott(5) | trainer Sam England (14d 4/12) | headgear t | last run 4 days | form 857111 | MARKET 39.0% | 09:00 median 2.25 | Matchbook 2.40
    comment: Asian Journey arrives seeking a four-timer, having won last time out, two starts back and three starts back, and he's back quickly after just four days. He has run over today's trip and on the going before, though 130 lb is a notable burden from draw 5.
    DATA: model 22.0% | style Held up (led 3% of runs) | runs in data 18 | last 3: 21 Nov Newcastle (AW) Flat 8f Standard 1/13 fig 59; 5 Dec Newcastle (AW) Flat 7f Standard 1/8 fig 65; 12 Dec Newcastle (AW) Flat 8f Standard 1/9 fig 76
    DATA for: Best recent form figure 76, 11 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Trainer 33% wins (4/12), last 14 days; Has won at this trip or further; Good recent finishing positions
- Oxford Circus (hrs_46078032) | 4yo G | 131lb | OR 61 | draw 2 | jockey Tom Eaves | trainer James Owen (14d 6/40) | headgear v | last run 4 days | form 451131 | MARKET 21.9% | 09:00 median 3.75 | Matchbook 4.50
    DATA: model 16.8% | style Midfield (led 4% of runs) | runs in data 17 | last 3: 6 Nov Newcastle (AW) Flat 8f Standard 1/14 fig 55; 21 Nov Newcastle (AW) Flat 7f Standard 3/13 fig 67; 12 Dec Wolverhampton (AW) Flat 9.5f Standard 1/8 fig 62
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Danehill Star (hrs_36454103) | 5yo G | 135lb | OR 70 | draw 1 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 4/48) | headgear b | last run 1 days | form 132423 | MARKET 12.6% | 09:00 median 7.00 | Matchbook 7.60
    comment: Danehill Star has been consistent, finishing third last time out, a second two starts back and a winner six starts back, and he has run over today's trip and going.
    DATA: model 19.3% | style Leader (led 63% of runs) | runs in data 20 | last 3: 16 Nov Wolverhampton (AW) Flat 8.5f Standard 4/12 fig 66; 2 Dec Southwell (AW) Flat 8f Standard 2/12 fig 72; 15 Dec Wolverhampton (AW) Flat 8.5f Standard 3/7 fig 65
    DATA for: Best recent form figure 72, 7 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Captain Parma (hrs_50339828) | 4yo G | 128lb | OR 63 | draw 8 | jockey Cieren Fallon | trainer James Owen (14d 6/40) | headgear - | last run 15 days | form 059096 | MARKET 12.4% | 09:00 median 7.00 | Matchbook 7.80
    comment: The risk is clear: he is yet to win in his last six starts, with a ninth two starts back.
    DATA: model 6.3% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 24 Oct Southwell (AW) Flat 7f Standard 10/14 fig 61; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 9/12 fig 60; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 6/12 fig 59
    DATA against: Best recent form figure 61, 4 lb below field average; Poor recent finishing positions
- Yaajooz (hrs_34472004) | 5yo G | 132lb | OR 67 | draw 3 | jockey Clifford Lee | trainer Michael & David Easterby (14d 1/13) | headgear - | last run 18 days | form 368169 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 12.50
    comment: The risk is a ninth last time out, though he's back after just 18 days from draw 3.
    DATA: model 18.8% | style Held up (led 4% of runs) | runs in data 9 | last 3: 20 Oct Newcastle (AW) Flat 7f Standard 1/14 fig 71; 30 Oct Newcastle (AW) Flat 7f Standard 6/11 fig 63; 28 Nov Southwell (AW) Flat 7f Standard 9/12 fig 61
    DATA for: Best recent form figure 71, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Patricia R (hrs_53476101) | 4yo F | 135lb | OR 70 | draw 4 | jockey Ryan Sexton | trainer Julie Camacho (14d 3/11) | headgear - | last run 18 days | form 10-786 | MARKET 2.6% | 09:00 median 34.00 | Matchbook 42.00
    DATA: model 7.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 22 Sep Southwell Flat 7.1f Standard 7/12; 17 Oct Southwell (AW) Flat 8f Standard 8/8 fig 59; 28 Nov Southwell (AW) Flat 7f Standard 6/12 fig 66
    DATA for: Trainer 27% wins (3/11), last 14 days
    DATA against: Poor recent finishing positions
- Bowood (hrs_36329006) | 6yo G | 132lb | OR 67 | draw 7 | jockey Laura Pearson | trainer Lawrence Mullaney (14d 0/3) | headgear - | last run 14 days | form 07000R | MARKET 1.7% | 09:00 median 41.00 | Matchbook 75.00
    comment: Bowood refused last time out and has been unplaced in most of his recent runs, with a seventh five starts back his best finish, so he's yet to win in his last six starts.
    DATA: model 2.7% | style Held up (led 5% of runs) | runs in data 11 | last 3: 10 Oct Southwell Flat 8.1f Standard 12/12; 7 Nov Doncaster Flat 7f Good To Soft 10/12 fig 49; 2 Dec Newcastle (AW) Flat 7f Standard RR/10
    DATA against: Best recent form figure 49, 16 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Boubyan (hrs_43667057) | 4yo G | 126lb | OR 61 | draw 6 | jockey Luke Morris | trainer Lawrence Mullaney (14d 0/3) | headgear p | last run 14 days | form 551684 | MARKET 1.7% | 09:00 median 51.00 | Matchbook 65.00
    comment: Boubyan was beaten in four of his last five outings after a win four starts back, though a fourth last time out and a quick 14-day turnaround offer some encouragement.
    DATA: model 6.5% | style Midfield (led 4% of runs) | runs in data 17 | last 3: 20 Oct Newcastle (AW) Flat 8f Standard 6/12 fig 54; 21 Nov Newcastle (AW) Flat 8f Standard 8/13 fig 56; 2 Dec Newcastle (AW) Flat 7f Standard 4/8 fig 59
    DATA for: Has won at this trip or further; Carries 5 lb less than average
    DATA against: Best recent form figure 59, 6 lb below field average

## 4:10 Southwell (AW) | race_id rac_32307737670 | AWC Season 14 Maiden Stakes (GBB Race)
Flat | Class 3 | 7f14y | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- El Mutamaken (hrs_17395819126) | 2yo G | 133lb | OR - | draw 5 | jockey Clifford Lee | trainer Owen Burrows (14d 1/11) | headgear - | last run 25 days | form 7 | MARKET 32.2% | 09:00 median 2.63 | Matchbook 2.88
    DATA: model 11.2% | style Unknown | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 7f Standard 7/12 fig 43
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Two of A Kind (hrs_17395812868) | 2yo C | 133lb | OR - | draw 7 | jockey Harry Vigors(5) | trainer Ollie Sangster (14d 3/14) | headgear - | last run 24 days | form 2 | MARKET 23.7% | 09:00 median 3.50 | Matchbook 4.00
    DATA: model 21.1% | style Unknown | runs in data 1 | last 3: 22 Nov Lingfield (AW) Flat 8f Standard 2/10 fig 51
    DATA for: Best recent form figure 51, 9 lb above field average; Trainer 21% wins (3/14), last 14 days; Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- State of War (hrs_64712956) | 2yo C | 133lb | OR - | draw 6 | jockey Hector Crouch | trainer Andrew Balding (14d 8/33) | headgear - | last run 215 days | form 0 | MARKET 16.8% | 09:00 median 4.50 | Matchbook 6.20
    DATA: model 3.5% | style Unknown | runs in data 1 | last 3: 15 May Newbury Flat 6f Good 10/10
    DATA for: Trainer 24% wins (8/33), last 14 days
    DATA against: Last-run finishing speed -2.1% vs that field (faded); Returns from a 215-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Aziz Malak (hrs_17395818083) | 2yo G | 133lb | OR - | draw 10 | jockey Harry Davies | trainer Simon Crisford (14d 2/10) | headgear - | last run 25 days | form 4 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 6.00
    DATA: model 16.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 7f Standard 4/12 fig 45
    DATA for: Trainer 20% wins (2/10), last 14 days; Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Medvedev (hrs_17394670783) | 2yo C | 133lb | OR - | draw 4 | jockey Cieren Fallon | trainer William Haggas (14d 4/12) | headgear - | last run 24 days | form 88 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 16.50
    DATA: model 8.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 30 Oct Newmarket Flat 7f Good To Soft 8/12 fig 44; 22 Nov Lingfield (AW) Flat 8f Standard 8/11 fig 43
    DATA for: Trainer 33% wins (4/12), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Sea The Difference (hrs_17396999802) | 2yo C | 133lb | OR - | draw 1 | jockey Jason Hart | trainer William Muir & Chris Grassick (14d 1/6) | headgear - | last run - days | form - | MARKET 1.8% | 09:00 median 41.00 | Matchbook 75.00
    DATA: model 7.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Blame It On Russ (hrs_17391719093) | 2yo C | 133lb | OR - | draw 9 | jockey Kieren Fox | trainer Charlie Pike (14d 0/8) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 41.00 | Matchbook 95.00
    DATA: model 7.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Maiden's Bower (hrs_17395824341) | 2yo G | 133lb | OR - | draw 2 | jockey Shane Gray | trainer Phillip Makin (14d 0/5) | headgear h | last run 25 days | form 6 | MARKET 0.8% | 09:00 median 151.00 | Matchbook 110.00
    DATA: model 5.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Newcastle (AW) Flat 6f Standard 6/6 fig 17
    DATA against: Best recent form figure 17, 25 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Granite Force (hrs_17389961638) | 2yo C | 133lb | OR - | draw 3 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 5/27) | headgear - | last run 8 days | form 05 | MARKET 0.6% | 09:00 median 151.00 | Matchbook 290.00
    DATA: model 10.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 23 Nov Newcastle (AW) Flat 7f Standard 10/11 fig 28; 8 Dec Southwell (AW) Flat 7f Standard 5/8 fig 41
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Maggie's Faith (hrs_17395871276) | 2yo G | 133lb | OR - | draw 8 | jockey Dougie Costello | trainer Steph Hollinshead (14d 0/7) | headgear - | last run 23 days | form 9 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 550.00
    DATA: model 8.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Nov Wolverhampton (AW) Flat 6f Standard 9/12 fig 53
    DATA for: Best recent form figure 53, 11 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 4:40 Southwell (AW) | race_id rac_32308020472 | AW Trials Day At Newcastle 13th Feb Handicap Stakes (Div I)
Flat | Class 6 | 7f14y | going Standard | AW | 12 runners | rating band 0-65 | age 3yo+
DATA pace: Even - Two likely leaders (Shaw Park, Boy Named Sioux). A fair, even gallop is most likely.
- Ridger (hrs_65549820) | 3yo G | 134lb | OR 63 | draw 10 | jockey Hector Crouch | trainer Ollie Sangster (14d 3/14) | headgear t | last run 8 days | form 112232 | MARKET 30.7% | 09:00 median 2.75 | Matchbook 2.94
    comment: Ridger arrives in cracking form, second last time out, with a third and two more seconds since winning twice, and he's fit after eight days off.
    DATA: model 18.2% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 7 Nov Southwell (AW) Flat 7f Standard 2/12 fig 66; 23 Nov Wolverhampton (AW) Flat 7f Standard 3/11 fig 64; 8 Dec Wolverhampton (AW) Flat 7f Standard 2/10 fig 67
    DATA for: Best recent form figure 67, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 21% wins (3/14), last 14 days; Last-run finishing speed +3.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Shaw Park (hrs_33165104) | 7yo G | 136lb | OR 61 | draw 2 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/21) | headgear p | last run 5 days | form 234891 | MARKET 15.8% | 09:00 median 5.00 | Matchbook 5.90
    comment: The risk is a quick turnaround under 136 lb after a ninth and an eighth in the two runs before that win.
    DATA: model 10.8% | style Leader (led 23% of runs) | runs in data 14 | last 3: 2 Nov Chelmsford (AW) Flat 7f Standard 8/13 fig 57; 2 Dec Southwell (AW) Flat 8f Standard 9/12 fig 53; 11 Dec Southwell (AW) Flat 7f Standard 1/10 fig 71
    DATA for: Best recent form figure 71, 10 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Trainer 24% wins (5/21), last 14 days; Has won at this trip or further
    DATA against: Carries 5 lb more than average
- Diligent Henry (hrs_36207647) | 5yo G | 124lb | OR 53 | draw 9 | jockey Oliver Carmichael(5) | trainer Gemma Tutty (14d 1/6) | headgear b | last run 14 days | form 671212 | MARKET 10.7% | 09:00 median 7.50 | Matchbook 8.80
    comment: Carrying 124 lb from draw 9, he looks short of the class to trouble the principals.
    DATA: model 9.0% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 25 Nov Newcastle (AW) Flat 7f Standard 2/10 fig 51; 1 Dec Wolverhampton (AW) Flat 7f Standard 1/9 fig 49; 2 Dec Southwell (AW) Flat 7f Standard 2/11 fig 55
    DATA for: Last-run finishing speed +5.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 55, 6 lb below field average; Official rating 53, 6 lb below field average
- Boy Named Sioux (hrs_52117331) | 3yo G | 129lb | OR 58 | draw 6 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 4/15) | headgear - | last run 19 days | form 087939 | MARKET 8.6% | 09:00 median 9.00 | Matchbook 11.50
    comment: Beaten in a ninth last time out and winless in his last six, with just a third two starts back to show, Boy Named Sioux is hard to fancy off 129 lb from stall six.
    DATA: model 6.1% | style Leader (led 57% of runs) | runs in data 9 | last 3: 16 Oct Redcar Flat 10f Good 9/14 fig 54; 27 Oct Wolverhampton (AW) Flat 8.5f Standard 3/10 fig 60; 27 Nov Southwell (AW) Flat 8f Standard 9/13 fig 53
    DATA for: Trainer 27% wins (4/15), last 14 days
- Roaring Ralph (hrs_29227254) | 6yo G | 135lb | OR 64 | draw 11 | jockey Rhys Elliott(5) | trainer Michael Dods (14d 0/6) | headgear v | last run 14 days | form 003973 | MARKET 7.0% | 09:00 median 11.00 | Matchbook 13.50
    comment: The risk is consistency, with a seventh and a ninth in the two runs before that.
    DATA: model 8.0% | style Prominent (led 29% of runs) | runs in data 18 | last 3: 30 Oct Newcastle (AW) Flat 6f Standard 9/11 fig 58; 21 Nov Newcastle (AW) Flat 6f Standard 7/13 fig 58; 2 Dec Newcastle (AW) Flat 7f Standard 3/10 fig 63
    DATA for: Official rating 64, 5 lb above field average; Has won at this trip or further
- Red Dahlia (hrs_17391580374) | 3yo F | 134lb | OR 63 | draw 7 | jockey Luke Morris | trainer Lawrence Mullaney (14d 0/3) | headgear - | last run 14 days | form 77452 | MARKET 7.0% | 09:00 median 10.00 | Matchbook 16.00
    comment: The risk is that she is yet to win in her last five starts and carries 134 lb from draw 7.
    DATA: model 13.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 10 Oct Naas Flat 7f Soft 4/11; 21 Nov Newcastle (AW) Flat 6f Standard 5/13 fig 57; 2 Dec Newcastle (AW) Flat 8f Standard 2/10 fig 63
- Master of Entropy (hrs_57160131) | 3yo G | 135lb | OR 64 | draw 3 | jockey Jason Hart | trainer John & Sean Quinn (14d 0/7) | headgear - | last run 14 days | form 466626 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 19.50
    comment: Fit after a 14-day break, Master of Entropy has run over today's trip and on this going, and a second two starts back is the pick of a recent run that includes a sixth last time out.
    DATA: model 8.4% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 1 Sep Wolverhampton Flat 8.6f Standard 6/6; 21 Nov Newcastle (AW) Flat 7f Standard 2/13 fig 72; 2 Dec Newcastle (AW) Flat 8f Standard 6/10 fig 57
    DATA for: Best recent form figure 72, 11 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Official rating 64, 5 lb above field average
- Fools Rush In (hrs_20977691) | 8yo G | 130lb | OR 59 | draw 12 | jockey James Sullivan | trainer Ruth Carr (14d 0/14) | headgear tv | last run 13 days | form 230943 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 20.00
    comment: Third last time out and fit after 13 days, he has hit the frame in three of his last six, but he is winless in that spell and a ninth three starts back shows his inconsistency.
    DATA: model 7.4% | style Held up (led 5% of runs) | runs in data 14 | last 3: 7 Nov Southwell (AW) Flat 7f Standard 9/12 fig 52; 27 Nov Southwell (AW) Flat 8f Standard 4/13 fig 59; 3 Dec Southwell (AW) Flat 8f Standard 3/9 fig 62
    DATA for: Last-run finishing speed +3.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Aged 8, older than most of this field
- Dream Illusion (hrs_42615916) | 4yo F | 133lb | OR 62 | draw 4 | jockey Dylan Hogan | trainer Michael Herrington (14d 0/3) | headgear - | last run 71 days | form 482998 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 20.00
    comment: Dream Illusion has been below par lately, with an eighth last time out and a ninth in each of the two runs before, though a second four starts back shows some ability. She has run over today's trip and going, but is yet to win in her last six and returns after 71 days off.
    DATA: model 5.8% | style Held up (led 3% of runs) | runs in data 18 | last 3: 4 Sep Haydock Flat 7f Heavy 9/10; 17 Sep Southwell Flat 8.1f Standard 9/12; 6 Oct Southwell Flat 7.1f Standard 8/10
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Infinity Blue (hrs_36386868) | 5yo G | 131lb | OR 60 | draw 8 | jockey Tom Kiely-Marshall(3) | trainer Julie Camacho (14d 3/11) | headgear h | last run 12 days | form 07-479 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 42.00
    DATA: model 8.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 13 Aug Beverley Flat 5f Good To Firm 4/10; 5 Nov Southwell (AW) Flat 6f Standard 7/9 fig 63; 4 Dec Newcastle (AW) Flat 6f Standard 9/13 fig 53
    DATA for: Trainer 27% wins (3/11), last 14 days
- Dark Brunette (hrs_17390021089) | 3yo F | 131lb | OR 60 | draw 1 | jockey George Wood | trainer Jane Chapple-Hyam (14d 0/5) | headgear - | last run 91 days | form -20396 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 70.00
    comment: Sixth last time out after a ninth, she has a third three starts back and a second five starts back to lean on, and she has run over today's trip and going, but a 91-day absence and a winless recent spell temper things from stall 1.
    DATA: model 3.6% | style Unknown | runs in data 3 | last 3: 17 Aug Lingfield Flat 6f Standard 3/5; 3 Sep Lingfield Flat 7f Standard 9/10; 16 Sep Yarmouth Flat 6f Good To Soft 6/12
    DATA against: Returns from a 91-day break
- Music And Song (hrs_61874526) | 3yo F | 116lb | OR 38 | draw 5 | jockey Ethan Tindall(5) | trainer David Flood (14d 0/2) | headgear - | last run 62 days | form 966600 | MARKET 0.7% | 09:00 median 67.00 | Matchbook 320.00
    comment: She has run over today's trip and going before, and her official 38 is low, but that is the only real positive.
    DATA: model 0.9% | style Held up (led 8% of runs) | runs in data 14 | last 3: 27 Sep Ffos Las Flat 6f Soft 6/11; 28 Sep Wolverhampton Flat 7.2f Standard 11/11; 15 Oct Brighton Flat 7f Good 10/13 fig 31
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Carries 15 lb less than average
    DATA against: Best recent form figure 31, 30 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 38, 21 lb below field average; Poor recent finishing positions

## 5:10 Southwell (AW) | race_id rac_32307739607 | AW Trials Day At Newcastle 13th Feb Handicap Stakes (Div II)
Flat | Class 6 | 7f14y | going Standard | AW | 12 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Qazaq (hrs_37316097) | 5yo G | 132lb | OR 62 | draw 8 | jockey Dylan Hogan | trainer Michael Herrington (14d 0/3) | headgear - | last run 163 days | form 645305 | MARKET 20.4% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    comment: The main risk is a 163-day absence, so fitness is the question carrying 132 lb from stall eight.
    DATA: model 6.8% | style Held up (led 3% of runs) | runs in data 13 | last 3: 22 Jun Musselburgh Flat 7.1f Good 3/9; 3 Jul Beverley Flat 7.4f Good To Firm 11/11; 6 Jul Ayr Flat 7.2f Good 5/11
    DATA against: Returns from a 163-day break; Pace: steady gallop likely, hard to come from off the pace
- Newsreader (hrs_35714399) | 5yo G | 134lb | OR 64 | draw 4 | jockey Harry Vigors(5) | trainer Tony Carroll (14d 4/48) | headgear - | last run 30 days | form 645526 | MARKET 17.3% | 09:00 median 4.50 | Matchbook 5.40
    comment: Newsreader is yet to win in his last six starts, but a second two starts back shows he can go close, and he has run over today's trip and going before.
    DATA: model 19.8% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 26 Sep Southwell Flat 7.1f Standard 5/12; 20 Oct Newcastle (AW) Flat 7f Standard 2/14 fig 68; 16 Nov Wolverhampton (AW) Flat 7f Standard 6/11 fig 68
    DATA for: Best recent form figure 68, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 64, 6 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Carries 5 lb more than average
- Wilde And Dandy (hrs_30425899) | 6yo G | 127lb | OR 57 | draw 1 | jockey Jason Hart | trainer Ivan Furtado (14d 2/20) | headgear - | last run 13 days | form -93724 | MARKET 13.4% | 09:00 median 6.00 | Matchbook 6.80
    comment: Fourth last time out and a second two starts back suggest Wilde And Dandy is in decent heart, and he's fresh from a 13-day break with experience of today's trip and going.
    DATA: model 11.6% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 18 Jul Doncaster Flat 7f Good To Firm 7/8; 1 Aug Doncaster Flat 7f Good To Firm 2/10; 3 Dec Southwell (AW) Flat 8f Standard 4/9 fig 56
- King of York (hrs_24665193) | 7yo G | 133lb | OR 63 | draw 10 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/21) | headgear b | last run 5 days | form 896713 | MARKET 12.5% | 09:00 median 6.00 | Matchbook 7.80
    comment: King of York bounced back from a poor run of form with a win two starts back and a third last time out, but he's raced only five days ago and the earlier eighth, ninth and sixth finishes make him hard to fancy.
    DATA: model 15.1% | style Held up (led 3% of runs) | runs in data 13 | last 3: 17 Oct Southwell (AW) Flat 7f Standard 7/9 fig 54; 3 Dec Southwell (AW) Flat 8f Standard 1/10 fig 60; 11 Dec Southwell (AW) Flat 8f Standard 3/12 fig 61
    DATA for: Trainer 24% wins (5/21), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Beauty Choice (hrs_19208154) | 9yo G | 135lb | OR 65 | draw 11 | jockey Joanna Mason | trainer Michael & David Easterby (14d 1/13) | headgear - | last run 18 days | form 009184 | MARKET 8.4% | 09:00 median 9.00 | Matchbook 11.50
    comment: The risk is a patchy record, with an eighth and a ninth in his last six runs.
    DATA: model 8.6% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 26 Oct Redcar Flat 6f Heavy 1/14 fig 77; 7 Nov Doncaster Flat 7f Good To Soft 8/12 fig 63; 28 Nov Southwell (AW) Flat 7f Standard 4/10 fig 61
    DATA for: Best recent form figure 77, 18 lb above field average; Recent figures 12 lb above its current mark (looks well handicapped); Official rating 65, 7 lb above field average
    DATA against: Carries 6 lb more than average; Aged 9, older than most of this field
- Real Jack (hrs_52054555) | 3yo G | 128lb | OR 58 | draw 2 | jockey Sean Kirrane | trainer Michael Dods (14d 0/6) | headgear - | last run 27 days | form 772428 | MARKET 7.1% | 09:00 median 10.00 | Matchbook 14.50
    comment: Real Jack was eighth last time out but was second two starts back and a second again four starts back, and he is yet to win in his last six.
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 14 Sep Thirsk Flat 7f Good 4/10; 12 Oct Musselburgh Flat 7.1f Good To Soft 2/11; 19 Nov Newcastle (AW) Flat 7f Standard 8/13 fig 54
    DATA against: Best recent form figure 54, 5 lb below field average
- Santiago Boy (hrs_63618744) | 3yo G | 134lb | OR 64 | draw 6 | jockey Cieren Fallon | trainer Stephen Hanlon (14d 0/4) | headgear p (1st time) | last run 53 days | form 224779 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 15.50
    comment: Santiago Boy has had a quiet spell, with a ninth last time out and a seventh two starts back, but he was second five and six starts back and has run over today's trip and going.
    DATA: model 8.0% | style Held up (led 3% of runs) | runs in data 10 | last 3: 18 Sep Wolverhampton Flat 6.1f Standard 7/10; 9 Oct Kempton Flat 7f Standard To Slow 7/11; 24 Oct Southwell (AW) Flat 7f Standard 9/14 fig 59
    DATA for: Official rating 64, 6 lb above field average; First-time headgear
    DATA against: Poor recent finishing positions; Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Whatever Bruce (hrs_65678291) | 3yo G | 130lb | OR 60 | draw 5 | jockey Conor Whiteley(5) | trainer Gemma Tutty (14d 1/6) | headgear - | last run 14 days | form 665042 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 18.00
    comment: Whatever Bruce is winless in his last six starts, though a second last time out, 14 days ago, is a respectable return to form, and he has run over today's trip and going.
    DATA: model 8.7% | style Held up (led 5% of runs) | runs in data 6 | last 3: 14 Oct Nottingham Flat 8.5f Good To Soft 10/10 fig 44; 17 Nov Southwell (AW) Flat 7f Standard 4/11 fig 57; 2 Dec Newcastle (AW) Flat 7f Standard 2/8 fig 58
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Electric Avenue (hrs_35796656) | 6yo M | 131lb | OR 61 | draw 3 | jockey James Sullivan | trainer Ruth Carr (14d 0/14) | headgear - | last run 18 days | form 689067 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 20.00
    comment: Electric Avenue is winless in her last six, with a seventh last time out and a sixth two starts back, though she's fresh enough after 18 days and has run over today's trip and going.
    DATA: model 5.2% | style Held up (led 3% of runs) | runs in data 7 | last 3: 28 Mar Doncaster Flat 10.2f Good To Soft 15/15; 29 Apr Southwell Flat 8.1f Standard 6/9; 28 Nov Southwell (AW) Flat 7f Standard 7/12 fig 56
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Mollstar (hrs_57590533) | 3yo F | 129lb | OR 59 | draw 7 | jockey Ashley Lewis(3) | trainer Ed Walker (14d 0/13) | headgear - | last run 21 days | form 7-2968 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 36.00
    comment: Mollstar has run over today's trip and going and returns after 21 days, but she's been beaten in her last three, finishing eighth last time out, with a second four starts back her only top-three finish. Winless in her last five and carrying 129 lb from draw 7, she looks a midfield sort at best.
    DATA: model 4.9% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 11 Sep Salisbury Flat 6f Soft 9/12; 22 Oct Newmarket Flat 7f Soft 6/12 fig 60; 25 Nov Kempton (AW) Flat 7f Standard / Slow 8/13 fig 53
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Poor recent finishing positions
- My Boy Jack (hrs_25386998) | 7yo G | 116lb | OR 43 | draw 12 | jockey Alice Bond(5) | trainer Kevin & Lauren Frost (14d 0/11) | headgear b | last run 15 days | form 034669 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 170.00
    comment: My Boy Jack is winless in his last six, with a ninth last time out following two sixths, and he looks tough to fancy on that slide.
    DATA: model 2.1% | style Held up (led 3% of runs) | runs in data 14 | last 3: 7 Oct Nottingham Flat 6.1f Good To Soft 6/14; 2 Nov Wolverhampton (AW) Flat 6f Standard 6/10 fig 37; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 9/12 fig 36
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 37, 22 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 43, 15 lb below field average; Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Spear Fir (hrs_26975123) | 7yo M | 116lb | OR 44 | draw 9 | jockey Cam Hardie | trainer Simon Whitaker (14d 0/4) | headgear - | last run 65 days | form 8770/0 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    comment: Winless in her last five, Spear Fir was unplaced last time out and has finished no better than a seventh, three starts back, in that spell, so she is hard to fancy after 65 days off. On the plus side, she has run over today's trip and going before, and she runs off a lowly official mark of 44 from draw 9.
    DATA: model 1.4% | style Unknown | runs in data 1 | last 3: 12 Oct Newcastle Flat 6f Standard 10/12
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 44, 14 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 5:40 Southwell (AW) | race_id rac_32307741544 | Midnite It's Actually Pretty Good Handicap Stakes
Flat | Class 4 | 6f16y | going Standard | AW | 10 runners | rating band 0-85 | age 3yo+
DATA pace: Lone leader - Mr Juggles is the only habitual front-runner and may be allowed an easy lead.
- Kodi Lion (hrs_35336448) | 5yo G | 137lb | OR 87 | draw 4 | jockey Cieren Fallon | trainer Michael Appleby (14d 5/27) | headgear - | last run 39 days | form 915570 | MARKET 20.6% | 09:00 median 4.20 | Matchbook 4.50 | CHECK (skip line 3.99)
    comment: Kodi Lion has run over today's trip and on this going, and his last win came five starts back, though he was unplaced last time out after 39 days off.
    DATA: model 10.0% | style Held up (led 8% of runs) | runs in data 7 | last 3: 13 Oct Leicester Flat 7f Good To Soft 5/17; 23 Oct Doncaster Flat 6f Soft 7/15 fig 87; 7 Nov Doncaster Flat 6f Good To Soft 19/22 fig 72
    DATA for: Official rating 87, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Buzz Box (hrs_36416485) | 5yo G | 132lb | OR 82 | draw 2 | jockey Jason Hart | trainer Michael Herrington (14d 0/3) | headgear - | wind surgery | last run 19 days | form -49701 | MARKET 18.5% | 09:00 median 4.35 | Matchbook 5.40
    comment: Buzz Box won last time out after 19 days off and has run over today's trip and going, but a ninth and a seventh in his previous runs show his consistency is a concern.
    DATA: model 11.0% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 30 Jul Wolverhampton Flat 6.1f Standard 7/11; 20 Aug Newcastle Flat 5f Standard 10/13; 27 Nov Southwell (AW) Flat 6f Standard 1/6 fig 88
    DATA for: Best recent form figure 88, 5 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further
- Evening Blues (hrs_51766582) | 3yo G | 131lb | OR 81 | draw 8 | jockey Dylan Hogan | trainer Michael Herrington (14d 0/3) | headgear - | last run 43 days | form 720308 | MARKET 12.2% | 09:00 median 7.40 | Matchbook 7.40
    DATA: model 6.0% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 9 Aug Leicester Flat 6f Good To Firm 3/4; 13 Sep Doncaster Flat 6f Good 13/16; 3 Nov Wolverhampton (AW) Flat 6f Standard 8/12 fig 75
    DATA against: Best recent form figure 75, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Weffaag (hrs_56559188) | 3yo G | 129lb | OR 79 | draw 3 | jockey Hector Crouch | trainer Joey Ramsden (14d 0/7) | headgear - | last run 51 days | form -32104 | MARKET 12.1% | 09:00 median 7.00 | Matchbook 7.80
    comment: Weffaag was fourth last time out and is a winner three starts back, with a second and a third before that, while he has run over today's trip and going before.
    DATA: model 16.4% | style Held up (led 4% of runs) | runs in data 5 | last 3: 19 Sep Newcastle Flat 7.1f Standard 1/6; 10 Oct York Flat 7.9f Soft 10/20; 26 Oct Kempton (AW) Flat 7f Standard / Slow 4/12 fig 83
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Massimo Blue (hrs_47162024) | 4yo G | 126lb | OR 76 | draw 10 | jockey Luke Morris | trainer Dylan Cunha (14d 1/12) | headgear - | last run 21 days | form 146126 | MARKET 11.7% | 09:00 median 7.50 | Matchbook 8.00
    comment: Massimo Blue was sixth last time out after a second two starts back, and he has won twice in his last six, a winner three starts back among them.
    DATA: model 14.3% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 19 Oct Southwell (AW) Flat 6f Standard 1/10 fig 79; 30 Oct Newcastle (AW) Flat 6f Standard 2/11 fig 73; 25 Nov Newcastle (AW) Flat 6f Standard 6/11 fig 79
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 79, 4 lb below field average
- Persian Spirit (hrs_44786686) | 4yo F | 131lb | OR 81 | draw 6 | jockey Oisin Orr | trainer Edward Bethell (14d 2/6) | headgear - | last run 42 days | form 57-561 | MARKET 11.6% | 09:00 median 6.50 | Matchbook 9.40
    comment: Persian Spirit won last time out after a run of fifth, seventh and sixth finishes before that, so the form is on an upswing, and she has run over today's trip and going.
    DATA: model 12.9% | style Held up (led 8% of runs) | runs in data 3 | last 3: 5 Sep Newcastle Flat 6f Standard 5/7; 20 Sep Hamilton Flat 6f Heavy 6/8; 4 Nov Kempton (AW) Flat 6f Standard / Slow 1/7 fig 83
    DATA for: Trainer 33% wins (2/6), last 14 days; Has won at this trip or further
- Angel Gabriel (hrs_50433432) | 3yo G | 131lb | OR 81 | draw 5 | jockey Clifford Lee | trainer Michael Keady (14d 1/5) | headgear - | last run 25 days | form 341350 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 19.50
    comment: The main risk is that he was unplaced last time out and now carries 131 lb.
    DATA: model 10.5% | style Midfield (led 29% of runs) | runs in data 8 | last 3: 26 Sep Haydock Flat 6f Heavy 3/11; 23 Oct Doncaster Flat 6f Heavy 5/11 fig 84; 21 Nov Lingfield (AW) Flat 6f Standard 10/11 fig 70
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
- Mr Juggles (hrs_58900387) | 3yo C | 130lb | OR 80 | draw 1 | jockey Joanna Mason | trainer Michael Appleby (14d 5/27) | headgear - | last run 292 days | form 43-110 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 23.00
    comment: Mr Juggles won two starts back and three starts back, but he was unplaced last time out and returns after 292 days off, a long absence that makes him hard to fancy.
    DATA: model 8.7% | style Leader (led 29% of runs) | runs in data 3 | last 3: 22 Jan Southwell Flat 6.1f Standard 1/12; 5 Feb Southwell Flat 6.1f Standard 1/5; 27 Feb Lingfield Flat 6f Standard 12/12
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -4.8% vs that field (faded); Returns from a 292-day break
- Irish Nectar (hrs_34470982) | 5yo G | 130lb | OR 80 | draw 9 | jockey Tom Eaves | trainer Michael Herrington (14d 0/3) | headgear b | last run 39 days | form 341160 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 50.00
    comment: The risk is an unplaced run last time out, plus 39 days off and 130 lb from draw nine.
    DATA: model 7.6% | style Held up (led 5% of runs) | runs in data 14 | last 3: 16 Oct Haydock Flat 5f Heavy 1/14 fig 96; 22 Oct Newmarket Flat 5f Soft 6/7 fig 61; 7 Nov Doncaster Flat 7f Good To Soft 11/12 fig 45
    DATA for: Best recent form figure 96, 13 lb above field average; Recent figures 16 lb above its current mark (looks well handicapped); Has won at this trip or further
- Fenlander (hrs_36235073) | 5yo G | 128lb | OR 78 | draw 7 | jockey Warren Fentiman(3) | trainer Olly Williams (14d 0/1) | headgear - | last run 18 days | form 311095 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 80.00
    comment: Fenlander has slipped to a fifth last time out and a ninth two starts back, a long way from the back-to-back wins four and five starts back, so he is hard to fancy now.
    DATA: model 2.6% | style Prominent (led 23% of runs) | runs in data 17 | last 3: 30 Oct Newmarket Flat 5f Good To Soft 13/13 fig 51; 7 Nov Southwell (AW) Flat 5f Standard 9/14 fig 73; 28 Nov Southwell (AW) Flat 5f Standard 5/7 fig 72
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 73, 10 lb below field average
