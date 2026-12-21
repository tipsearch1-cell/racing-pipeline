# Card review packet: Wolverhampton (AW), 2026-12-21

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


## 4:30 Wolverhampton (AW) | race_id rac_32308218046 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 6 | 1m4f51y | going Standard | AW | 12 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Caraway (hrs_55516027) | 3yo F | 136lb | OR 65 | draw 6 | jockey Cieren Fallon | trainer William Haggas (14d 2/8) | headgear - | last run 26 days | form 251225 | MARKET 21.9% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    comment: Returning after 26 days, she carries 136 lb, which is the one question.
    DATA: model 15.0% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 23 Oct Wolverhampton (AW) Flat 12f Standard 2/5 fig 70; 3 Nov Wolverhampton (AW) Flat 12f Standard 2/7 fig 62; 25 Nov Kempton (AW) Flat 11f Standard / Slow 5/11 fig 64
    DATA for: Best recent form figure 70, 11 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Trainer 25% wins (2/8), last 14 days; Has won at this trip or further; Good recent finishing positions
- Cavalry Call (hrs_34471794) | 5yo G | 130lb | OR 55 | draw 4 | jockey Paddy Bradley | trainer Patrick Morris (14d 3/15) | headgear - | last run 6 days | form 083212 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 6.60
    DATA: model 10.9% | style Prominent (led 29% of runs) | runs in data 12 | last 3: 26 Nov Chelmsford (AW) Flat 13.5f Standard 2/13 fig 48; 8 Dec Southwell (AW) Flat 11f Standard 1/12 fig 58; 15 Dec Wolverhampton (AW) Flat 12f Standard 2/10 fig 48
    DATA for: Trainer 20% wins (3/15), last 14 days; Good recent finishing positions
    DATA against: Official rating 55, 6 lb below field average
- Pulsar Star (hrs_55454140) | 4yo G | 138lb | OR 63 | draw 12 | jockey Marco Ghiani | trainer Thomas Faulkner (14d 0/4) | headgear v (1st time) | last run 9 days | form 685682 | MARKET 13.0% | 09:00 median 6.00 | Matchbook 7.40
    DATA: model 9.8% | style Midfield (led 29% of runs) | runs in data 10 | last 3: 27 Oct Wolverhampton (AW) Flat 12f Standard 6/10 fig 62; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 8/12 fig 58; 12 Dec Wolverhampton (AW) Flat 9.5f Standard 2/8 fig 61
    DATA for: First-time headgear
- Saxophonic (hrs_55947675) | 3yo G | 132lb | OR 61 | draw 1 | jockey Rowan Scott | trainer David Simcock (14d 2/11) | headgear - | last run 7 days | form 131412 | MARKET 13.0% | 09:00 median 6.00 | Matchbook 7.40
    comment: Saxophonic arrives in cracking form, second last time out and a winner two starts back, with three wins in his last six, and he has run over today's trip and going.
    DATA: model 12.1% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 16 Nov Wolverhampton (AW) Flat 12f Standard 4/11 fig 55; 27 Nov Southwell (AW) Flat 16.5f Standard 1/13 fig 62; 14 Dec Wolverhampton (AW) Flat 12f Standard 2/4 fig 58
    DATA for: Has won at this trip or further; Good recent finishing positions
- Harlington (hrs_37932363) | 5yo G | 140lb | OR 65 | draw 5 | jockey Jack Doughty | trainer Charlie Clover (14d 0/6) | headgear - | last run 12 days | form 385204 | MARKET 10.5% | 09:00 median 7.50 | Matchbook 9.00
    comment: The one concern is that he is yet to win in his last six starts, and 140 lb is a hefty burden.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 9 Oct Kempton Flat 12f Standard To Slow 2/7; 18 Nov Kempton (AW) Flat 12f Standard / Slow 12/13 fig 54; 9 Dec Kempton (AW) Flat 12f Standard / Slow 4/8 fig 61
    DATA against: Carries 6 lb more than average
- Heart Sign (hrs_56007987) | 3yo G | 131lb | OR 60 | draw 7 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 5/54) | headgear - | last run 35 days | form 376153 | MARKET 6.8% | 09:00 median 11.00 | Matchbook 15.00
    DATA: model 7.4% | style Held up (led 4% of runs) | runs in data 10 | last 3: 29 Aug Chepstow Flat 12f Good To Soft 1/8; 26 Oct Kempton (AW) Flat 11f Standard / Slow 5/10 fig 59; 16 Nov Wolverhampton (AW) Flat 12f Standard 3/11 fig 55
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Raider (hrs_17392137336) | 3yo F | 132lb | OR 61 | draw 2 | jockey Billy Loughnane | trainer George Boughey (14d 4/22) | headgear p | last run 11 days | form 58832 | MARKET 5.9% | 09:00 median 12.00 | Matchbook 18.50
    comment: Raider arrives sharp, 11 days after a second last time out and a third two starts back, though she is yet to win in her last five and has run over today's going before.
    DATA: model 6.9% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 19 Nov Lingfield (AW) Flat 8f Standard 8/9 fig 35; 3 Dec Chelmsford (AW) Flat 10f Standard 3/6 fig 64; 10 Dec Chelmsford (AW) Flat 14f Standard 2/6 fig 60
    DATA for: Best recent form figure 64, 5 lb above field average; Last-run finishing speed +2.9% vs that field (finished strongly); Good recent finishing positions
- Concert Party (hrs_39961733) | 4yo F | 129lb | OR 54 | draw 10 | jockey David Egan | trainer Hugo Palmer (14d 1/13) | headgear t | last run 18 days | form 950903 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.00
    comment: Winless in her last six, Concert Party is hard to fancy, though a third last time out, 18 days ago, is a more encouraging sign and she has run over today's trip and going before.
    DATA: model 3.1% | style Prominent (led 3% of runs) | runs in data 10 | last 3: 18 Aug Roscommon Flat 10.4f Good To Yielding 9/10; 2 Sep Navan Flat 8.1f Good 15/16; 3 Dec Southwell (AW) Flat 8f Standard 3/10 fig 52
    DATA against: Best recent form figure 52, 7 lb below field average; Official rating 54, 7 lb below field average
- Jack Andrea (hrs_42226240) | 4yo G | 138lb | OR 63 | draw 11 | jockey David Probert | trainer Des Donovan (14d 1/4) | headgear p | last run 20 days | form 211313 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 22.00
    comment: Jack Andrea arrives in fine heart, third last time out and a winner two starts back, with three wins in his last six and fresh after 20 days; he has run over today's trip and going before.
    DATA: model 17.4% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 28 Apr Southwell Flat 12.1f Standard 3/10; 13 Jun Leicester Flat 11.8f Good 1/9; 1 Dec Kempton (AW) Flat 11f Standard / Slow 3/13 fig 66
    DATA for: Best recent form figure 66, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
- Golden Phase (hrs_30123366) | 6yo M | 136lb | OR 61 | draw 9 | jockey George Bass | trainer Denis Coakley (14d 0/3) | headgear - | last run 26 days | form 0-6403 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 42.00
    comment: Third last time out, Golden Phase has run over today's trip and going and is fresh enough after 26 days, but she's yet to win in her last five starts and carries 136 lb off an official 61, which tempers the appeal.
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 4 | last 3: 28 Aug Sandown Flat 9.9f Good 4/8; 23 Sep Kempton Flat 11f Standard To Slow 14/14; 25 Nov Kempton (AW) Flat 11f Standard / Slow 3/11 fig 61
    DATA for: Last-run finishing speed +3.2% vs that field (finished strongly)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Vincenzo Bellini (hrs_65939013) | 3yo G | 134lb | OR 63 | draw 8 | jockey Oisin Orr | trainer Mark Loughnane (14d 2/20) | headgear b (1st time) | last run 56 days | form 5679 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 160.00
    comment: Vincenzo Bellini is hard to fancy, winless in his last four with a ninth last time out, a seventh two starts back and a sixth three starts back, and he returns after 56 days carrying 134 lb.
    DATA: model 1.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 4 Aug Ffos Las Flat 8f Good 6/8; 19 Aug Kempton Flat 7f Standard To Slow 7/9; 26 Oct Southwell (AW) Flat 8f Standard 9/9 fig 45
    DATA for: First-time headgear
    DATA against: Best recent form figure 45, 14 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Katalyst (hrs_54027176) | 3yo F | 128lb | OR 57 | draw 3 | jockey Ryan Kavanagh(3) | trainer William Muir & Chris Grassick (14d 1/9) | headgear b | last run 12 days | form 177008 | MARKET 1.0% | 09:00 median 51.00 | Matchbook 240.00
    comment: Katalyst is hard to fancy, having finished eighth last time out and unplaced in her two runs before that, with her only win coming six starts back.
    DATA: model 3.0% | style Midfield (led 5% of runs) | runs in data 14 | last 3: 4 Nov Kempton (AW) Flat 12f Standard / Slow 12/14 fig 30; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 11/11 fig 19; 9 Dec Lingfield (AW) Flat 12f Standard 8/13 fig 45
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 45, 14 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 5:00 Wolverhampton (AW) | race_id rac_32308219983 | Midnite Ain't Your Grandad's Bookie Handicap Stakes
Flat | Class 5 | 1m142y | going Standard | AW | 8 runners | rating band 0-70 | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mooncoin (hrs_62360858) | 3yo F | 125lb | OR 59 | draw 7 | jockey Cieren Fallon | trainer Jack Jones (14d 1/9) | headgear - | last run 7 days | form 909323 | MARKET 25.1% | 09:00 median 3.50 | Matchbook 3.80 | CHECK (skip line 3.32)
    DATA: model 14.6% | style Held up (led 4% of runs) | runs in data 6 | last 3: 21 Nov Lingfield (AW) Flat 8f Standard 3/11 fig 60; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 2/12 fig 60; 14 Dec Lingfield (AW) Flat 8f Standard 3/12 fig 59
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 60, 7 lb below field average; Official rating 59, 8 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Palliser (hrs_17391035928) | 3yo G | 132lb | OR 66 | draw 8 | jockey Luke Morris | trainer Archie Watson (14d 2/6) | headgear p | last run 9 days | form 402221 | MARKET 18.0% | 09:00 median 4.50 | Matchbook 5.50
    comment: Palliser won last time out and was second in three of the starts before that, so he arrives in cracking heart, back quickly after nine days and with experience of today's trip and going.
    DATA: model 27.5% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 2/10 fig 60; 4 Nov Kempton (AW) Flat 8f Standard / Slow 2/13 fig 74; 12 Dec Wolverhampton (AW) Flat 8.5f Standard 1/9 fig 67
    DATA for: Best recent form figure 74, 7 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Trainer 33% wins (2/6), last 14 days; Has won at this trip or further; Good recent finishing positions
- Goomah (hrs_55700806) | 3yo F | 133lb | OR 67 | draw 4 | jockey David Egan | trainer John Butler (14d 3/23) | headgear h (1st time) | last run 20 days | form 083353 | MARKET 15.4% | 09:00 median 5.50 | Matchbook 6.40
    comment: Goomah arrives in solid shape, third last time out and 20 days fresh, with three thirds in her last five runs and experience of today's trip and going, but she is yet to win in her last six starts and 133 lb is a hefty burden.
    DATA: model 14.8% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 12 Oct Newcastle Flat 8f Standard 3/11; 28 Oct Kempton (AW) Flat 8f Standard / Slow 5/9 fig 64; 1 Dec Kempton (AW) Flat 8f Standard / Slow 3/6 fig 66
    DATA for: Good recent finishing positions; First-time headgear
- Decem Starr (hrs_50433467) | 3yo G | 133lb | OR 67 | draw 2 | jockey Joanna Mason | trainer Michael Appleby (14d 5/34) | headgear - | last run 23 days | form 082077 | MARKET 13.5% | 09:00 median 6.00 | Matchbook 7.60
    comment: The risk is a poor recent run, with back-to-back seventh-place finishes and no win in his last six.
    DATA: model 6.4% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 27 Oct Catterick Flat 7f Soft 10/15 fig 59; 7 Nov Doncaster Flat 7f Good To Soft 7/12 fig 59; 28 Nov Southwell (AW) Flat 7f Standard 7/10 fig 61
    DATA against: Best recent form figure 61, 6 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Jamie Sommers (hrs_54027211) | 3yo F | 134lb | OR 68 | draw 5 | jockey Laura Pearson | trainer David Loughnane (14d 4/14) | headgear - | last run 13 days | form 030321 | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.40
    comment: Jamie Sommers arrives in cracking nick, a winner last time out, then a second two starts back, and a third three starts back, with just 13 days since that success. She has run over today's trip and going before, though 134 lb is a notable burden from draw 5.
    DATA: model 17.6% | style Prominent (led 23% of runs) | runs in data 11 | last 3: 2 Nov Wolverhampton (AW) Flat 8.5f Standard 3/8 fig 60; 23 Nov Wolverhampton (AW) Flat 7f Standard 2/11 fig 64; 8 Dec Wolverhampton (AW) Flat 7f Standard 1/10 fig 69
    DATA for: Trainer 29% wins (4/14), last 14 days; Last-run finishing speed +3.5% vs that field (finished strongly); Good recent finishing positions
- Galileo Island (hrs_52831044) | 3yo G | 135lb | OR 69 | draw 1 | jockey Sean Levey | trainer Tom Ward (14d 0/3) | headgear - | last run 28 days | form 839002 | MARKET 8.8% | 09:00 median 10.00 | Matchbook 11.00
    DATA: model 4.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 5 Oct Yarmouth Flat 8f Good To Firm 11/11; 29 Oct Southwell (AW) Flat 8f Standard 13/13 fig 47; 23 Nov Wolverhampton (AW) Flat 8.5f Standard 2/10 fig 71
    DATA for: Best recent form figure 71, 4 lb above field average
- Lovers Leap (hrs_56338282) | 3yo F | 133lb | OR 67 | draw 3 | jockey David Probert | trainer Jane Chapple-Hyam (14d 0/4) | headgear p | last run 74 days | form 163238 | MARKET 4.1% | 09:00 median 21.00 | Matchbook 25.00
    comment: Lovers Leap bids to bounce back from an eighth last time out, having finished third two starts back, a second three starts before that and a third a run earlier, and she has run over today's trip and going before.
    DATA: model 8.8% | style Unknown | runs in data 7 | last 3: 15 Aug Newmarket Flat 8f Good To Firm 2/5; 12 Sep Lingfield Flat 8f Standard 3/4; 8 Oct Southwell Flat 8.1f Standard 8/9
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -6.5% vs that field (faded)
- Rogue Exile (hrs_7000000399) | 3yo G | 135lb | OR 69 | draw 6 | jockey Paddy Bradley | trainer Roger Teal (14d 2/14) | headgear - | last run 12 days | form 21776 | MARKET 3.6% | 09:00 median 26.00 | Matchbook 27.00
    comment: On the plus side, he won four starts back, has run on today's going and is fresh from a 12-day break.
    DATA: model 5.7% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 18 Aug Chepstow Flat 7.1f Good To Firm 7/7; 15 Sep Wolverhampton Flat 7.2f Standard 7/7; 9 Dec Lingfield (AW) Flat 10f Standard 6/12 fig 67
    DATA against: Poor recent finishing positions

## 5:30 Wolverhampton (AW) | race_id rac_32308221920 | All Weather Championship Nursery Handicap Stakes
Flat | Class 6 | 5f21y | going Standard | AW | 7 runners | rating band 0-65 | age 2yo
DATA pace: Strong pace - 3 habitual front-runners (Black Cuillin, Calef, Mystic Unicorn). A contested lead should set things up for horses coming from behind.
- Black Cuillin (hrs_63811454) | 2yo F | 135lb | OR 65 | draw 7 | jockey Warren Fentiman(3) | trainer David Thompson (14d 0/5) | headgear - | last run 11 days | form 444812 | MARKET 33.4% | 09:00 median 2.63 | Matchbook 2.88
    comment: Carrying 135 lb from draw 7 is the one reservation, but her recent form is solid.
    DATA: model 21.3% | style Leader (led 63% of runs) | runs in data 6 | last 3: 8 Aug Ayr Flat 6f Good 8/9; 30 Nov Wolverhampton (AW) Flat 5f Standard 1/10 fig 72; 10 Dec Chelmsford (AW) Flat 6f Standard 2/11 fig 64
    DATA for: Best recent form figure 72, 16 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Official rating 65, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Pace: likely to be taken on for the lead
- Cosmocrat (hrs_17390345462) | 2yo C | 132lb | OR 62 | draw 3 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/26) | headgear - | last run 21 days | form 62583 | MARKET 19.3% | 09:00 median 4.50 | Matchbook 5.00
    comment: The risk is that he's yet to win in his last five starts, and a eighth two starts back shows his form can be patchy.
    DATA: model 12.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 13 Oct Wolverhampton Flat 6.1f Standard 5/8; 2 Nov Chelmsford (AW) Flat 6f Standard 8/12 fig 56; 30 Nov Wolverhampton (AW) Flat 5f Standard 3/10 fig 65
    DATA for: Best recent form figure 65, 9 lb above field average; Official rating 62, 5 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly)
- Calef (hrs_64780492) | 2yo F | 134lb | OR 64 | draw 6 | jockey Billy Loughnane | trainer David O'Meara (14d 1/14) | headgear v | last run 49 days | form U64362 | MARKET 16.3% | 09:00 median 5.50 | Matchbook 5.80
    DATA: model 23.6% | style Leader (led 57% of runs) | runs in data 11 | last 3: 21 Sep Wolverhampton Flat 5.1f Standard 3/9; 30 Sep Musselburgh Flat 5f Good To Soft 6/6; 2 Nov Wolverhampton (AW) Flat 5f Standard 2/11 fig 66
    DATA for: Best recent form figure 66, 10 lb above field average; Official rating 64, 7 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Pace: likely to be taken on for the lead
- Donna Rumma (hrs_63650398) | 2yo F | 135lb | OR 65 | draw 2 | jockey Sean Levey | trainer Richard Hannon (14d 3/20) | headgear - | last run 21 days | form 2244 | MARKET 11.0% | 09:00 median 8.00 | Matchbook 8.80
    comment: Donna Rumma has been consistent, with a fourth last time out, another fourth two starts back and a pair of seconds before that, and she has run over today's trip and going.
    DATA: model 25.6% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 26 Apr Musselburgh Flat 5f Good 2/8; 4 May Beverley Flat 5f Good To Soft 4/5; 30 Nov Wolverhampton (AW) Flat 6f Standard 4/9 fig 42
    DATA for: Official rating 65, 8 lb above field average
    DATA against: Best recent form figure 42, 14 lb below field average; Recent figures 23 lb below its current mark (looks high in the weights); Carries 7 lb more than average
- Mystic Unicorn (hrs_17390110787) | 2yo F | 125lb | OR 55 | draw 5 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 3/18) | headgear t | last run 5 days | form 550017 | MARKET 9.2% | 09:00 median 9.50 | Matchbook 10.50
    DATA: model 12.5% | style Prominent (led 54% of runs) | runs in data 7 | last 3: 23 Oct Wolverhampton (AW) Flat 6f Standard 13/13 fig 28; 12 Dec Newcastle (AW) Flat 6f Standard 1/8 fig 59; 16 Dec Southwell (AW) Flat 5f Standard 7/13 fig 48
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Dancingonthestars (hrs_60819346) | 2yo G | 115lb | OR 39 | draw 4 | jockey Isobelle Chalmers(7) | trainer Dylan Cunha (14d 1/21) | headgear - | last run 11 days | form 90758 | MARKET 9.1% | 09:00 median 9.00 | Matchbook 11.50
    comment: Dancingonthestars is winless in his last five, finishing eighth last time out and never closer than a fifth two starts back, while a yard going 1/21 lately adds to the doubts.
    DATA: model 3.5% | style Midfield (led 8% of runs) | runs in data 5 | last 3: 11 Oct Goodwood Flat 6f Good To Soft 7/8; 24 Nov Lingfield (AW) Flat 5f Standard 5/10 fig 30; 10 Dec Chelmsford (AW) Flat 6f Standard 8/11 fig 30
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 30, 26 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 39, 18 lb below field average
- Independent Roze (hrs_65678298) | 2yo F | 119lb | OR 49 | draw 1 | jockey Jack Doughty | trainer Lisa Williamson (14d 0/2) | headgear - | last run 93 days | form 5595 | MARKET 1.7% | 09:00 median 51.00 | Matchbook 65.00
    comment: Independent Roze is hard to fancy, winless in her last four with a fifth last time out, a ninth two starts back, and a 93-day absence to overcome.
    DATA: model 1.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 2 Aug Chester Flat 6.1f Good 5/5; 9 Aug Chepstow Flat 6.1f Good To Firm 9/9; 19 Sep Chester Flat 6.1f Heavy 5/8
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 49, 8 lb below field average; Returns from a 93-day break

## 6:00 Wolverhampton (AW) | race_id rac_32308223857 | AW Trials Day - Lingfield 2nd January Novice Stakes (GBB Race)
Flat | Class 4 | 5f21y | going Standard | AW | 6 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Sprinting Speed (hrs_55061937) | 3yo G | 133lb | OR 51 | draw 3 | jockey Lewis Edmunds | trainer Jennie Candlish (14d 4/25) | headgear tv | last run 18 days | form 887045 | MARKET 33.0% | 09:00 median 2.63 | Matchbook 2.94
    DATA: model 15.3% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 17 Sep Southwell Flat 6.1f Standard 13/13; 16 Oct Newcastle (AW) Flat 7f Standard 4/8 fig 52; 3 Dec Southwell (AW) Flat 6f Standard 5/13 fig 51
    DATA for: Best recent form figure 52, 10 lb above field average
- Secret Harvest (hrs_50435728) | 3yo F | 128lb | OR 65 | draw 2 | jockey Cieren Fallon | trainer Conrad Allen (14d 0/5) | headgear - | last run 140 days | form 263 | MARKET 29.0% | 09:00 median 3.00 | Matchbook 3.40
    DATA: model 37.4% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 25 May Leicester Flat 6f Good To Firm 2/10; 13 Jun Bath Flat 5.7f Good 6/11; 3 Aug Ripon Flat 6f Good 3/6
    DATA for: Official rating 65, 10 lb above field average; Good recent finishing positions
    DATA against: Returns from a 140-day break
- Atomik (hrs_17390798124) | 3yo F | 128lb | OR - | draw 1 | jockey Clifford Lee | trainer Joey Ramsden (14d 0/6) | headgear t | wind surgery | last run 109 days | form 73 | MARKET 21.0% | 09:00 median 4.33 | Matchbook 4.50
    DATA: model 7.7% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 16 Aug Southwell Flat 6.1f Standard 7/10; 3 Sep Southwell Flat 5f Standard 3/6
    DATA against: Returns from a 109-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Blue Deveron (hrs_61171824) | 3yo G | 133lb | OR 65 | draw 6 | jockey Joanna Mason | trainer Derek Shaw (14d 0/8) | headgear - | last run 13 days | form 233358 | MARKET 11.0% | 09:00 median 8.00 | Matchbook 9.20
    DATA: model 27.3% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 23 Apr Southwell Flat 5f Standard 3/5; 4 May Windsor Flat 5.1f Good To Firm 5/10; 8 Dec Southwell (AW) Flat 5f Standard 8/8 fig 49
    DATA for: Best recent form figure 49, 7 lb above field average; Official rating 65, 10 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Shego (hrs_66399543) | 3yo F | 128lb | OR - | draw 5 | jockey Oliver Stammers | trainer Grant Tuer (14d 0/5) | headgear - | last run 170 days | form 9 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 19.00
    DATA: model 5.6% | style Unknown | runs in data 1 | last 3: 4 Jul Nottingham Flat 5f Good To Firm 9/9
    DATA against: Last-run finishing speed -5.0% vs that field (faded); Returns from a 170-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Independent Angel (hrs_53269286) | 3yo F | 128lb | OR 41 | draw 4 | jockey Ben Ffrench Davis(5) | trainer Lisa Williamson (14d 0/2) | headgear b (1st time) | last run 13 days | form 470980 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 180.00
    DATA: model 6.7% | style Held up (led 5% of runs) | runs in data 8 | last 3: 22 Sep Southwell Flat 6.1f Standard 9/12; 29 Sep Wolverhampton Flat 7.2f Standard 8/10; 8 Dec Wolverhampton (AW) Flat 6f Standard 10/10 fig 25
    DATA for: First-time headgear
    DATA against: Best recent form figure 25, 17 lb below field average; Official rating 41, 14 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 6:30 Wolverhampton (AW) | race_id rac_32308225794 | AWC Finals Day - Newcastle 26th March Maiden Stakes (GBB Race)
Flat | Class 4 | 6f20y | going Standard | AW | 11 runners | rating band - | age 2yo
DATA pace: Lone leader - King Gamrah is the only habitual front-runner and may be allowed an easy lead.
- Desert Phantom (hrs_65036041) | 2yo C | 133lb | OR - | draw 5 | jockey Marco Ghiani | trainer Ismail Mohammed & Jose Santos (14d 1/5) | headgear p | last run 20 days | form 63 | MARKET 33.8% | 09:00 median 2.50 | Matchbook 2.66
    DATA: model 11.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 2 Jun Pontefract Flat 6f Good 6/7; 1 Dec Kempton (AW) Flat 6f Standard / Slow 3/8 fig 58
    DATA for: Best recent form figure 58, 16 lb above field average; Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- La Bassette (hrs_65225230) | 2yo F | 128lb | OR - | draw 3 | jockey Billy Loughnane | trainer Clive Cox (14d 0/8) | headgear - | wind surgery | last run 125 days | form 04 | MARKET 30.5% | 09:00 median 2.75 | Matchbook 2.94
    DATA: model 6.2% | style Held up (led 8% of runs) | runs in data 2 | last 3: 30 Jul Goodwood Flat 7f Good To Firm 10/13; 18 Aug Chepstow Flat 7.1f Good To Firm 4/5
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Returns from a 125-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Course: hold-up horses have won 0.7× their fair share at 6f here
- King Gamrah (hrs_17393011370) | 2yo G | 133lb | OR - | draw 1 | jockey Clifford Lee | trainer James Tate (14d 0/9) | headgear - | last run 30 days | form 76 | MARKET 11.7% | 09:00 median 7.00 | Matchbook 8.20
    DATA: model 13.0% | style Leader (led 38% of runs) | runs in data 2 | last 3: 26 Oct Kempton (AW) Flat 7f Standard / Slow 7/10 fig 44; 21 Nov Lingfield (AW) Flat 7f Standard 6/12 fig 44
    DATA for: Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Capitalised (hrs_17389286817) | 2yo G | 133lb | OR - | draw 2 | jockey Rowan Scott | trainer David Loughnane (14d 4/14) | headgear - | last run - days | form - | MARKET 8.0% | 09:00 median 10.00 | Matchbook 13.00
    DATA: model 7.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 29% wins (4/14), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sinex (hrs_17393641342) | 2yo C | 133lb | OR - | draw 9 | jockey David Egan | trainer John Butler (14d 3/23) | headgear - | last run 65 days | form 7 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 13.00
    DATA: model 11.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Oct Southwell (AW) Flat 6f Standard 7/11 fig 59
    DATA for: Best recent form figure 59, 17 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Course: hold-up horses have won 0.7× their fair share at 6f here
- Native Chief (hrs_7000000245) | 2yo C | 133lb | OR - | draw 8 | jockey Sean Levey | trainer John Butler (14d 3/23) | headgear h (1st time) | wind surgery | last run 116 days | form 86 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 3.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 5 Aug Kempton Flat 7f Standard To Slow 8/8; 27 Aug Ffos Las Flat 6f Good 6/6
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -6.0% vs that field (faded); Returns from a 116-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Backstage Pass (hrs_17389253441) | 2yo G | 133lb | OR - | draw 7 | jockey David Probert | trainer Edward Bethell (14d 0/7) | headgear b | last run 9 days | form 46 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 100.00
    DATA: model 13.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 2 Dec Southwell (AW) Flat 6f Standard 4/9 fig 48; 12 Dec Newcastle (AW) Flat 6f Standard 6/6 fig 36
    DATA for: Best recent form figure 48, 6 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Babybojangles (hrs_17396669171) | 2yo C | 133lb | OR - | draw 10 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 3/18) | headgear h | last run 12 days | form 9 | MARKET 1.2% | 09:00 median 81.00 | Matchbook 95.00
    DATA: model 8.5% | style Unknown | runs in data 1 | last 3: 9 Dec Lingfield (AW) Flat 6f Standard 9/10 fig 29
    DATA against: Best recent form figure 29, 13 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Milkin It (hrs_17395453033) | 2yo F | 128lb | OR - | draw 6 | jockey Lewis Edmunds | trainer John Mackie (14d 3/10) | headgear - | last run 21 days | form 05 | MARKET 1.0% | 09:00 median 81.00 | Matchbook 210.00
    DATA: model 9.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 16 Nov Wolverhampton (AW) Flat 6f Standard 13/13 fig 42; 30 Nov Wolverhampton (AW) Flat 6f Standard 5/9 fig 31
    DATA for: Trainer 30% wins (3/10), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Course: hold-up horses have won 0.7× their fair share at 6f here
- Don't Tempt Harry (hrs_17394626977) | 2yo G | 133lb | OR - | draw 11 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/8) | headgear - | last run 21 days | form 098 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 190.00
    DATA: model 8.1% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 29 Oct Bath Flat 8f Soft 11/12 fig 18; 18 Nov Kempton (AW) Flat 6f Standard / Slow 9/12 fig 32; 30 Nov Wolverhampton (AW) Flat 6f Standard 8/9 fig 35
    DATA against: Best recent form figure 35, 7 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions
- Monee Talks (hrs_17395821212) | 2yo G | 133lb | OR - | draw 4 | jockey William Carson | trainer Tony Carroll (14d 5/54) | headgear - | last run 30 days | form 0 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 220.00
    DATA: model 7.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 7f Standard 12/12 fig 24
    DATA against: Best recent form figure 24, 18 lb below field average; Last-run finishing speed -4.5% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 7:00 Wolverhampton (AW) | race_id rac_32308227731 | Make The Move To Midnite Handicap Stakes
Flat | Class 5 | 6f20y | going Standard | AW | 9 runners | rating band 0-70 | age 4yo+
DATA pace: Even - Two likely leaders (Our Planet, King of War). A fair, even gallop is most likely.
- Freddie's Star (hrs_56370664) | 4yo G | 139lb | OR 67 | draw 2 | jockey Marco Ghiani | trainer Roger Teal (14d 2/14) | headgear p | last run 7 days | form 475151 | MARKET 46.0% | 09:00 median 1.91 | Matchbook 1.95
    comment: The main risk is the quick turnaround after seven days, with 139 lb to carry from stall two.
    DATA: model 25.1% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 4 Nov Kempton (AW) Flat 6f Standard / Slow 1/11 fig 69; 26 Nov Chelmsford (AW) Flat 6f Standard 5/8 fig 64; 14 Dec Wolverhampton (AW) Flat 6f Standard 1/8 fig 75
    DATA for: Best recent form figure 75, 10 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Azure Zain (hrs_52418205) | 4yo G | 135lb | OR 68 | draw 3 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 4/15) | headgear - | last run 7 days | form 637752 | MARKET 19.1% | 09:00 median 4.33 | Matchbook 4.60
    comment: Yet to win in his last six, that is the one reservation, but he looks well treated off 68.
    DATA: model 15.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 27 Oct Catterick Flat 6f Soft 7/8 fig 58; 23 Nov Newcastle (AW) Flat 6f Standard 5/8 fig 65; 14 Dec Wolverhampton (AW) Flat 6f Standard 2/8 fig 69
    DATA for: Trainer 27% wins (4/15), last 14 days; Has won at this trip or further
- Jenever (hrs_29802066) | 7yo G | 134lb | OR 67 | draw 6 | jockey Lewis Edmunds | trainer Jessica Macey (14d 1/6) | headgear v | last run 45 days | form 429639 | MARKET 9.9% | 09:00 median 8.50 | Matchbook 9.80
    comment: The main risk is a ninth last time out and a 45-day break, so he must bounce back from that.
    DATA: model 13.9% | style Prominent (led 5% of runs) | runs in data 13 | last 3: 3 Oct Southwell Flat 6.1f Standard 6/13; 19 Oct Southwell (AW) Flat 6f Standard 3/10 fig 71; 6 Nov Newcastle (AW) Flat 5f Standard 9/14 fig 61
    DATA for: Best recent form figure 71, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Aged 7, older than most of this field
- Invincible Speed (hrs_35149212) | 5yo G | 132lb | OR 65 | draw 9 | jockey Billy Loughnane | trainer Mark Loughnane (14d 2/20) | headgear - | last run 12 days | form 254568 | MARKET 8.8% | 09:00 median 8.50 | Matchbook 12.00
    comment: The risk is a form line that has slipped to a sixth and then an eighth, and he is yet to win in his last six starts.
    DATA: model 10.2% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 4 Nov Kempton (AW) Flat 6f Standard / Slow 5/11 fig 68; 17 Nov Southwell (AW) Flat 6f Standard 6/13 fig 67; 9 Dec Kempton (AW) Flat 6f Standard / Slow 8/11 fig 57
    DATA for: Has won at this trip or further
- Our Planet (hrs_45662183) | 4yo G | 134lb | OR 67 | draw 4 | jockey Cieren Fallon | trainer James Owen (14d 7/44) | headgear t | last run 18 days | form 781177 | MARKET 8.0% | 09:00 median 9.50 | Matchbook 13.00
    comment: Back after 18 days, he has run over today's trip and going before, and he carries 134 lb from draw 4.
    DATA: model 10.3% | style Prominent (led 43% of runs) | runs in data 10 | last 3: 23 Nov Wolverhampton (AW) Flat 5f Standard 1/10 fig 66; 2 Dec Southwell (AW) Flat 5f Standard 7/8 fig 47; 3 Dec Southwell (AW) Flat 6f Standard 7/8 fig 45
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -2.1% vs that field (faded)
- Magna (hrs_43385363) | 4yo F | 133lb | OR 66 | draw 7 | jockey William Carson | trainer Tony Carroll (14d 5/54) | headgear - | last run 32 days | form 374635 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 44.00
    comment: She has run over today's trip and going and is fresh after 32 days off, but 133 lb is no help.
    DATA: model 8.9% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 31 Aug Chepstow Flat 5.1f Good To Soft 6/7; 21 Oct Kempton (AW) Flat 6f Standard / Slow 3/11 fig 66; 19 Nov Lingfield (AW) Flat 5f Standard 5/7 fig 62
    DATA for: Has won at this trip or further
- Kento (hrs_35150171) | 5yo G | 125lb | OR 58 | draw 5 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 5/54) | headgear - | last run 119 days | form 233273 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 80.00
    comment: Kento has been consistent without cracking it, with a third last time out, though he is yet to win in his last six and returns after 119 days off.
    DATA: model 4.5% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 5 Aug Brighton Flat 5.3f Good To Firm 2/6; 23 Aug Brighton Flat 6f Good To Firm 7/16; 24 Aug Brighton Flat 5.3f Good To Firm 3/6
    DATA for: Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 58, 6 lb below field average; Returns from a 119-day break
- Iconic Times (hrs_45314871) | 4yo G | 130lb | OR 63 | draw 8 | jockey Joe Leavy | trainer Charlie Wallis (14d 0/7) | headgear - | last run 13 days | form 901140 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    comment: Iconic Times won three and four starts back, then managed a fourth two starts back before going unplaced last time, a mixed recent profile, though he is fresh enough after 13 days and has run over today's trip and going.
    DATA: model 8.5% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 4 Aug Catterick Flat 7f Good To Firm 1/7; 21 Oct Kempton (AW) Flat 7f Standard / Slow 4/10 fig 63; 8 Dec Southwell (AW) Flat 6f Standard 11/13 fig 55
    DATA for: Has won at this trip or further
- King of War (hrs_25443495) | 7yo G | 122lb | OR 55 | draw 1 | jockey Alexandra Egan(5) | trainer Michael Wigham (14d 0/5) | headgear tp | last run 16 days | form 840008 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 120.00
    comment: King of War is winless in his last six, with an eighth last time out and a fourth five starts back his best finish in that spell, so he is hard to fancy.
    DATA: model 3.1% | style Leader (led 83% of runs) | runs in data 11 | last 3: 15 Oct Brighton Flat 8f Good 12/14 fig 44; 19 Nov Lingfield (AW) Flat 7f Standard 13/13 fig 44; 5 Dec Newcastle (AW) Flat 7f Standard 8/8 fig 38
    DATA for: Has won at this trip or further; Carries 10 lb less than average
    DATA against: Best recent form figure 44, 21 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 55, 9 lb below field average; Last-run finishing speed -3.7% vs that field (faded); Poor recent finishing positions; Aged 7, older than most of this field

## 7:30 Wolverhampton (AW) | race_id rac_32308229668 | AWC Season 14 Fillies' Handicap Stakes
Flat | Class 5 | 1m142y | going Standard | AW | 6 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Enola Grey (hrs_30123646) | 6yo M | 137lb | OR 66 | draw 6 | jockey Kaiya Fraser | trainer Gemma Tutty (14d 1/11) | headgear - | last run 7 days | form 034421 | MARKET 32.6% | 09:00 median 2.63 | Matchbook 3.00
    comment: Fresh from a win last time out and a second two starts back, Enola Grey is in cracking form and has run over today's trip and going before, so she looms a real threat from stall six. The one worry is a quick seven-day turnaround, plus 137 lb to carry.
    DATA: model 22.3% | style Held up (led 3% of runs) | runs in data 14 | last 3: 24 Nov Wolverhampton (AW) Flat 7f Standard 4/10 fig 64; 12 Dec Newcastle (AW) Flat 8f Standard 2/9 fig 70; 14 Dec Wolverhampton (AW) Flat 7f Standard 1/6 fig 68
    DATA for: Best recent form figure 70, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Aged 6, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Madame de Sevigne (hrs_36864919) | 5yo M | 136lb | OR 70 | draw 4 | jockey David Probert | trainer Des Donovan (14d 1/4) | headgear - | last run 11 days | form 790444 | MARKET 22.2% | 09:00 median 4.00 | Matchbook 4.30
    DATA: model 14.6% | style Held up (led 4% of runs) | runs in data 10 | last 3: 22 Aug Lingfield Flat 8f Standard 4/6; 22 Nov Lingfield (AW) Flat 8f Standard 4/9 fig 67; 10 Dec Chelmsford (AW) Flat 7.5f Standard 4/14 fig 75
    DATA for: Best recent form figure 75, 12 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +3.5% vs that field (finished strongly)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Hasita (hrs_53116427) | 3yo F | 134lb | OR 70 | draw 5 | jockey Billy Loughnane | trainer George Boughey (14d 4/22) | headgear - | last run 14 days | form 345433 | MARKET 18.4% | 09:00 median 4.50 | Matchbook 5.40
    comment: The one concern is that she's yet to win in her last six, so she may again be found just short.
    DATA: model 26.2% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 7 Aug Gowran Park Flat 7f Good 4/7; 1 Sep Gowran Park Flat 7f Yielding 3/14; 7 Dec Wolverhampton (AW) Flat 7f Standard 3/7 fig 54
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 54, 8 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights)
- Educating Sheila (hrs_59059308) | 3yo F | 131lb | OR 67 | draw 2 | jockey David Egan | trainer Jane Chapple-Hyam (14d 0/4) | headgear - | last run 32 days | form 07-4 | MARKET 14.8% | 09:00 median 6.20 | Matchbook 6.20
    comment: In her favour, she has run over today's trip and going, and returns after 32 days from stall two.
    DATA: model 17.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 19 Nov Lingfield (AW) Flat 8f Standard 4/9 fig 48
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Best recent form figure 48, 14 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on
- Vishaka (hrs_54555550) | 3yo F | 130lb | OR 66 | draw 3 | jockey Luke Morris | trainer David Simcock (14d 2/11) | headgear - | last run 25 days | form 60-792 | MARKET 6.9% | 09:00 median 13.00 | Matchbook 14.50
    comment: The risk is a patchy record, with a ninth and a seventh in the two runs before that, and she is yet to win in her last five.
    DATA: model 9.2% | style Held up (led 8% of runs) | runs in data 3 | last 3: 8 Oct Bath Flat 5.7f Good 7/10; 21 Oct Kempton (AW) Flat 6f Standard / Slow 9/11 fig 63; 26 Nov Chelmsford (AW) Flat 7f Standard 2/6 fig 64
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Al Ghariya (hrs_63069720) | 3yo F | 132lb | OR 68 | draw 1 | jockey Conor Whiteley(5) | trainer Ian Williams (14d 2/25) | headgear - | last run 60 days | form 071064 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 19.50
    DATA: model 10.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 22 Oct Southwell (AW) Flat 8f Standard 4/10 fig 64
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 8:00 Wolverhampton (AW) | race_id rac_32308500848 | ARC £1M Bonus Handicap Stakes (Div I)
Flat | Class 6 | 1m142y | going Standard | AW | 9 runners | rating band 0-52 | age 3yo+
DATA pace: Lone leader - Sueshine is the only habitual front-runner and may be allowed an easy lead.
- Book of Life (hrs_31966137) | 6yo G | 135lb | OR 51 | draw 5 | jockey Paddy Bradley | trainer Patrick Morris (14d 3/15) | headgear p | last run 6 days | form 443342 | MARKET 39.4% | 09:00 median 2.10 | Matchbook 2.32
    comment: Book of Life comes here in solid heart, a second last time out just six days ago and no worse than fourth in his last six, with a third and another third in that run.
    DATA: model 23.5% | style Held up (led 3% of runs) | runs in data 21 | last 3: 20 Nov Wolverhampton (AW) Flat 8.5f Standard 3/13 fig 55; 4 Dec Newcastle (AW) Flat 8f Standard 4/13 fig 54; 15 Dec Wolverhampton (AW) Flat 8.5f Standard 2/12 fig 53
    DATA for: Best recent form figure 55, 7 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 20% wins (3/15), last 14 days; Good recent finishing positions
- King of Speed (hrs_23566361) | 7yo G | 134lb | OR 50 | draw 2 | jockey Billy Loughnane | trainer Mark Loughnane (14d 2/20) | headgear t | last run 6 days | form 538003 | MARKET 31.9% | 09:00 median 2.38 | Matchbook 3.00
    comment: The risk is that he is winless in his last six starts and carries 134 lb.
    DATA: model 8.9% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 6 Jul Wolverhampton Flat 8.6f Standard 12/13; 31 Oct Southwell (AW) Flat 8f Standard 12/14 fig 36; 15 Dec Wolverhampton (AW) Flat 8.5f Standard 3/12 fig 51
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly)
- Beaming Light (hrs_37489732) | 6yo G | 134lb | OR 50 | draw 7 | jockey Rowan Scott | trainer David Loughnane (14d 4/14) | headgear - | last run 21 days | form 604737 | MARKET 17.7% | 09:00 median 4.33 | Matchbook 5.40
    comment: The risk is a winless run in his last six, including a seventh last time out.
    DATA: model 21.7% | style Held up (led 4% of runs) | runs in data 12 | last 3: 30 Jul Wolverhampton Flat 7.2f Standard 7/12; 27 Aug Southwell Flat 7.1f Standard 3/10; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 7/12 fig 44
    DATA for: Trainer 29% wins (4/14), last 14 days
    DATA against: Best recent form figure 44, 4 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Celebrating Ethel (hrs_33660249) | 7yo M | 133lb | OR 49 | draw 9 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 5/54) | headgear p | last run 21 days | form 041204 | MARKET 3.2% | 09:00 median 21.00 | Matchbook 36.00
    comment: Celebrating Ethel was fourth last time out, 21 days ago, and has a second three starts back and a win four starts back, though she was unplaced two starts back.
    DATA: model 12.0% | style Prominent (led 3% of runs) | runs in data 16 | last 3: 29 Aug Chepstow Flat 10f Good To Soft 2/6; 15 Oct Brighton Flat 10f Good 10/11 fig 28; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 4/12 fig 50
    DATA for: Has won at this trip or further
- Dora Vita (hrs_57590477) | 3yo F | 127lb | OR 45 | draw 8 | jockey Callum Hutchinson | trainer Richard Phillips (14d 0/10) | headgear - | last run 54 days | form 053875 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 50.00
    comment: Winless in her last six, Dora Vita has finished fifth, seventh and eighth in her last three runs and returns after 54 days off, so she is hard to fancy.
    DATA: model 7.2% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 3 Aug Windsor Flat 10f Good To Firm 8/11; 18 Aug Lingfield Flat 7f Standard 7/12; 28 Oct Kempton (AW) Flat 8f Standard / Slow 5/10 fig 41
    DATA against: Best recent form figure 41, 7 lb below field average; Trainer 0 wins from 10 runs, last 14 days
- Anorah Unleashed (hrs_52452134) | 3yo F | 130lb | OR 48 | draw 4 | jockey William Carson | trainer Tony Carroll (14d 5/54) | headgear t | last run 21 days | form 844506 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 65.00
    DATA: model 10.9% | style Held up (led 4% of runs) | runs in data 7 | last 3: 3 Jul Chepstow Flat 8.1f Good To Firm 5/7; 26 Aug Wolverhampton Flat 8.6f Standard 12/12; 30 Nov Kempton (AW) Flat 7f Standard / Slow 6/13 fig 49
- Private Officer (hrs_37288860) | 5yo G | 131lb | OR 47 | draw 3 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/8) | headgear - | last run 21 days | form /0-280 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 140.00
    comment: Private Officer is winless in his last four, though a second three starts back shows he can go close, and he has run over today's trip and going. Unplaced last time out and an eighth two starts back hold him back, so he looks a midfield type from draw 3.
    DATA: model 12.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 28 Aug Ffos Las Flat 8f Good To Soft 2/8; 21 Sep Ffos Las Flat 8f Soft 8/9; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 12/12
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -4.4% vs that field (faded)
- Red Melody (hrs_17392205131) | 4yo F | 129lb | OR 40 | draw 1 | jockey Ben Ffrench Davis(5) | trainer Lisa Williamson (14d 0/2) | headgear - | last run 69 days | form 079 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 230.00
    comment: Red Melody is hard to fancy, having finished ninth last time out, with a seventh two starts back, and she's yet to win in her last three starts after 69 days off.
    DATA: model 1.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 15 Sep Wolverhampton Flat 6.1f Standard 12/12; 2 Oct Wolverhampton Flat 6.1f Standard 7/7; 13 Oct Wolverhampton Flat 7.2f Standard 9/9
    DATA against: Official rating 40, 6 lb below field average; Poor recent finishing positions
- Sueshine (hrs_55484548) | 3yo F | 127lb | OR 35 | draw 6 | jockey Charlie Tucker(7) | trainer Kathy Turner (14d 1/5) | headgear b | wind surgery | last run 20 days | form 77-600 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    comment: Sueshine is yet to win in her last five starts, finishing unplaced twice most recently, with a seventh and a sixth before that, so she is hard to fancy.
    DATA: model 1.7% | style Leader (led 38% of runs) | runs in data 3 | last 3: 18 Aug Wolverhampton Flat 9.5f Standard 6/6; 13 Oct Wolverhampton Flat 12.2f Standard 11/11; 1 Dec Kempton (AW) Flat 16f Standard / Slow 12/12
    DATA for: Trainer 20% wins (1/5), last 14 days; Pace: may get an uncontested lead
    DATA against: Official rating 35, 11 lb below field average; Poor recent finishing positions

## 8:30 Wolverhampton (AW) | race_id rac_32308231605 | ARC £1M Bonus Handicap Stakes (Div II)
Flat | Class 6 | 1m142y | going Standard | AW | 8 runners | rating band 0-52 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Blue Samuna (hrs_56065989) | 3yo F | 135lb | OR 52 | draw 5 | jockey Cieren Fallon | trainer James Owen (14d 7/44) | headgear p (1st time) | last run 7 days | form 045622 | MARKET 27.2% | 09:00 median 3.00 | Matchbook 3.70 | CHECK (skip line 2.85)
    comment: Blue Samuna comes here in good heart, runner-up last time out and again two starts back, and she is back quickly after just seven days.
    DATA: model 23.1% | style Midfield (led 8% of runs) | runs in data 10 | last 3: 7 Nov Southwell (AW) Flat 7f Standard 6/12 fig 50; 3 Dec Chelmsford (AW) Flat 10f Standard 2/6 fig 58; 14 Dec Lingfield (AW) Flat 10f Standard 2/14 fig 51
    DATA for: Best recent form figure 58, 6 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions; First-time headgear
- Sorted (hrs_52709475) | 3yo G | 130lb | OR 47 | draw 4 | jockey Billy Loughnane | trainer Mark Loughnane (14d 2/20) | headgear - | last run 14 days | form 423494 | MARKET 18.0% | 09:00 median 5.00 | Matchbook 5.20
    comment: Sorted is winless in his last six, though a fourth last time out, a third four starts back and a second five starts back show he can get involved, and he has run over today's trip and going.
    DATA: model 8.0% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 16 Jun Wolverhampton Flat 8.6f Standard 4/10; 23 Jun Ffos Las Flat 8f Good 9/10; 7 Dec Wolverhampton (AW) Flat 8.5f Standard 4/12 fig 47
    DATA against: Best recent form figure 47, 6 lb below field average
- Cy Twombly (hrs_45887639) | 4yo G | 135lb | OR 50 | draw 3 | jockey Lewis Edmunds | trainer John Mackie (14d 3/10) | headgear b | last run 6 days | form 837365 | MARKET 14.4% | 09:00 median 6.00 | Matchbook 6.80
    comment: The risk is that he's yet to win in that spell and was only fifth last time out.
    DATA: model 17.7% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 31 Oct Southwell (AW) Flat 8f Standard 3/14 fig 56; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 6/12 fig 45; 15 Dec Wolverhampton (AW) Flat 8.5f Standard 5/12 fig 45
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Trainer 30% wins (3/10), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly)
- Montpellier Green (hrs_39960333) | 4yo G | 131lb | OR 46 | draw 2 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 2/25) | headgear v (1st time) | last run 10 days | form -85650 | MARKET 13.3% | 09:00 median 6.00 | Matchbook 7.60
    comment: Montpellier Green is yet to win in his last five, with a fifth two starts back and a fifth four starts back his best efforts, though he was unplaced last time out.
    DATA: model 11.8% | style Held up (led 4% of runs) | runs in data 5 | last 3: 6 Nov Newcastle (AW) Flat 6f Standard 6/14 fig 49; 23 Nov Wolverhampton (AW) Flat 7f Standard 5/11 fig 47; 11 Dec Southwell (AW) Flat 8f Standard 11/12 fig 35
    DATA for: First-time headgear
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Age of Time (hrs_36664558) | 5yo G | 134lb | OR 49 | draw 7 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 5/54) | headgear b | last run 2 days | form 856094 | MARKET 11.8% | 09:00 median 7.50 | Matchbook 8.00
    comment: The risk is a winless run in his last six, with a ninth two starts back showing how patchy he can be.
    DATA: model 11.1% | style Midfield (led 29% of runs) | runs in data 14 | last 3: 31 Oct Southwell (AW) Flat 8f Standard 10/12 fig 38; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 9/13 fig 42; 19 Dec Wolverhampton (AW) Flat 7f Standard 4/10 fig 54
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +3.1% vs that field (finished strongly)
- Mooretown Lad (hrs_37367946) | 6yo G | 134lb | OR 49 | draw 6 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/8) | headgear - | last run 12 days | form 750236 | MARKET 10.1% | 09:00 median 9.00 | Matchbook 9.40
    comment: Mooretown Lad was sixth last time out but had placed third two starts back and second three starts back, and he's fresh after 12 days with experience of today's trip and going.
    DATA: model 15.0% | style Held up (led 3% of runs) | runs in data 13 | last 3: 19 Oct Bath Flat 8f Good To Soft 2/14 fig 57; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 3/12 fig 47; 9 Dec Kempton (AW) Flat 8f Standard / Slow 6/13 fig 46
    DATA for: Best recent form figure 57, 4 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Ten Sixty Six (hrs_55392834) | 3yo F | 130lb | OR 47 | draw 1 | jockey Mark Winn | trainer David O'Meara (14d 1/14) | headgear p (1st time) | last run 17 days | form 524995 | MARKET 3.5% | 09:00 median 23.00 | Matchbook 30.00
    comment: Ten Sixty Six was fifth last time out just 17 days ago and has run over today's trip and going, but she's winless in her last six, with two ninths in that spell.
    DATA: model 7.7% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 2 Oct Wolverhampton Flat 12.2f Standard 9/10; 26 Oct Redcar Flat 10f Heavy 9/14 fig 21; 4 Dec Newcastle (AW) Flat 8f Standard 5/13 fig 47
    DATA for: First-time headgear
    DATA against: Best recent form figure 47, 6 lb below field average
- Miss Gold (hrs_55700883) | 3yo F | 128lb | OR 37 | draw 8 | jockey Shay Farmer(5) | trainer David Flood (14d 0/6) | headgear tp (1st time) | last run 6 days | form 988905 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 120.00
    comment: Miss Gold is winless in her last six, with finishes of eighth, eighth and ninth among them, though a fifth last time out is her best recent effort and she's back quickly after six days.
    DATA: model 5.5% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 5 Oct Kempton Flat 7f Standard To Slow 9/10; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 10/11 fig 21; 15 Dec Wolverhampton (AW) Flat 8.5f Standard 5/11 fig 52
    DATA for: Recent figures 15 lb above its current mark (looks well handicapped); First-time headgear
    DATA against: Official rating 37, 10 lb below field average
