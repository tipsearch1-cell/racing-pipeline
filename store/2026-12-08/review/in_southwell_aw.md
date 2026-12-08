# Card review packet: Southwell (AW), 2026-12-08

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


## 1:25 Southwell (AW) | race_id rac_32306902823 | All-Weather Championship Is Back Amateur Jockeys' Handicap Stakes
Flat | Class 6 | 7f14y | going Standard | AW | 14 runners | rating band 0-55 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mehmar (hrs_30208255) | 6yo G | 159lb | OR 52 | draw 9 | jockey Miss Amy Collier | trainer Jack Jones (14d 1/4) | headgear - | last run 6 days | form 402231 | MARKET 44.1% | 09:00 median 1.83 | Matchbook 2.02
    comment: Mehmar is in cracking heart, a winner last time out, with a third and two seconds in the three runs before that, and he's back quickly after six days, having run over today's trip and going.
    DATA: model 14.9% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 24 Nov Wolverhampton (AW) Flat 6f Standard 2/13 fig 60; 26 Nov Chelmsford (AW) Flat 6f Standard 3/11 fig 54; 2 Dec Southwell (AW) Flat 7f Standard 1/11 fig 57
    DATA for: Best recent form figure 60, 11 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Last-run finishing speed +3.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Tam Lin (hrs_44786490) | 4yo G | 153lb | OR 51 | draw 7 | jockey Mr Jack Loughnane(7) | trainer Michael Appleby (14d 8/26) | headgear - | last run 12 days | form 388453 | MARKET 13.5% | 09:00 median 5.00 | Matchbook 7.60
    comment: Tam Lin was third last time out just 12 days ago, so he arrives fit, and he has run over today's trip and going before.
    DATA: model 8.5% | style Midfield (led 23% of runs) | runs in data 9 | last 3: 7 Nov Southwell (AW) Flat 6f Standard 4/11 fig 50; 24 Nov Lingfield (AW) Flat 7f Standard 5/13 fig 50; 26 Nov Chelmsford (AW) Flat 7f Standard 3/12 fig 62
    DATA for: Best recent form figure 62, 13 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Trainer 31% wins (8/26), last 14 days
- Front Gunner (hrs_37505237) | 5yo G | 156lb | OR 54 | draw 13 | jockey Mr Shay Halton(5) | trainer Ivan Furtado (14d 1/12) | headgear - | last run 17 days | form 276676 | MARKET 9.1% | 09:00 median 9.00 | Matchbook 9.80
    DATA: model 7.4% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 2 May Thirsk Flat 8f Good To Firm 6/9; 19 Jun Redcar Flat 7f Good 7/14; 21 Nov Newcastle (AW) Flat 7f Standard 6/13 fig 53
    DATA against: Poor recent finishing positions
- The Ormer Gatherer (hrs_25286387) | 7yo G | 149lb | OR 47 | draw 4 | jockey Miss Jenny Caras(7) | trainer Henrietta C Knight (14d 0/10) | headgear - | last run 7 days | form 1-7333 | MARKET 7.3% | 09:00 median 10.00 | Matchbook 13.50
    comment: On the plus side, he's back quickly after seven days, has run over today's trip and going, and runs off 47.
    DATA: model 6.4% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 27 Sep Ffos Las Flat 10f Soft 3/5; 24 Oct Southwell (AW) Flat 12f Standard 3/14 fig 41; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 3/12 fig 51
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Al Suil Eile (hrs_15876840) | 10yo G | 150lb | OR 48 | draw 10 | jockey Miss Stephanie Dorey(5) | trainer Derek Shaw (14d 1/4) | headgear p | last run 5 days | form 645056 | MARKET 5.8% | 09:00 median 12.00 | Matchbook 17.50
    comment: Al Suil Eile is winless in his last six, though he's been fairly consistent with a sixth last time out and a fifth two starts back, and he has run over today's trip and going. Quick back out after five days and carrying 150 lb from stall 10, he looks a mid-pack type.
    DATA: model 4.4% | style Held up (led 3% of runs) | runs in data 6 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 11/13 fig 37; 29 Oct Southwell (AW) Flat 7f Standard 5/12 fig 59; 3 Dec Southwell (AW) Flat 8f Standard 6/10 fig 43
    DATA for: Best recent form figure 59, 10 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped)
    DATA against: Aged 10, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Taskheer (hrs_24162873) | 8yo G | 150lb | OR 48 | draw 6 | jockey Mr Hezekiah March(7) | trainer Jamie Moore & Josh Moore (14d 7/30) | headgear tb | last run 87 days | form 349833 | MARKET 3.4% | 09:00 median 17.00 | Matchbook 40.00
    comment: An 87-day break and 150 lb from stall six don't help.
    DATA: model 7.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 16 Jun Wolverhampton Flat 8.6f Standard 8/10; 27 Aug Lingfield Flat 10f Standard 3/13; 12 Sep Lingfield Flat 8f Standard 3/8
    DATA for: Trainer 23% wins (7/30), last 14 days; Good recent finishing positions
- Drish Samphire (hrs_43859984) | 4yo F | 155lb | OR 53 | draw 8 | jockey Mr Eireann Cagney | trainer Lawrence Mullaney (14d 0/4) | headgear - | last run 31 days | form 661917 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 34.00
    comment: Drish Samphire is a filly who won two starts back and four starts back, though she was only seventh last time out, 31 days ago.
    DATA: model 7.1% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 22 Aug Redcar Flat 6f Good 9/16; 7 Oct Nottingham Flat 6.1f Good To Soft 1/14; 7 Nov Southwell (AW) Flat 6f Standard 7/11 fig 46
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- The New Bay Pearl (hrs_47655293) | 4yo F | 151lb | OR 49 | draw 5 | jockey Miss Sienna Punter(7) | trainer Simon Whitaker (14d 0/3) | headgear - | last run 13 days | form 435503 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 40.00
    comment: The New Bay Pearl showed up well when third last time out just 13 days ago, and she has run over today's trip and going before, though she is winless in her last six.
    DATA: model 4.6% | style Prominent (led 3% of runs) | runs in data 10 | last 3: 17 Oct Southwell (AW) Flat 8f Standard 5/11 fig 51; 6 Nov Newcastle (AW) Flat 8f Standard 14/14 fig 36; 25 Nov Newcastle (AW) Flat 7f Standard 3/10 fig 48
- Scheffler (hrs_62908503) | 3yo G | 154lb | OR 52 | draw 11 | jockey Mr Jack Lander(5) | trainer Adrian Nicholls (14d 1/2) | headgear v (1st time) | last run 6 days | form 473037 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    comment: Scheffler has been thereabouts without finishing off, with a third two starts back and another third four starts back, but he was only seventh last time out just six days ago. He has run over today's trip and going, yet he's winless in his last six and carries 154 lb from stall 11.
    DATA: model 6.4% | style Prominent (led 3% of runs) | runs in data 10 | last 3: 8 Oct Ayr Flat 8f Heavy 13/13; 19 Nov Newcastle (AW) Flat 7f Standard 3/13 fig 57; 2 Dec Newcastle (AW) Flat 7f Standard 7/8 fig 35
    DATA for: Best recent form figure 57, 8 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); First-time headgear
- Wrist Art (hrs_23119642) | 9yo G | 150lb | OR 48 | draw 2 | jockey Mr Alexander Woodford(7) | trainer James Owen (14d 4/38) | headgear tv | last run 18 days | form 185258 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 75.00
    comment: Beaten into eighth last time out and a fifth two starts back, Wrist Art is hard to fancy, though he did finish second three starts back and has run over today's trip and going.
    DATA: model 6.1% | style Held up (led 5% of runs) | runs in data 24 | last 3: 28 Sep Wolverhampton Flat 9.5f Standard 2/10; 26 Oct Leicester Flat 12f Soft 5/13 fig 38; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 8/13 fig 44
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 44, 5 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Amaysmont (hrs_19601526) | 9yo G | 154lb | OR 52 | draw 3 | jockey Miss Lauren Frost(5) | trainer Kevin & Lauren Frost (14d 0/12) | headgear t | last run 12 days | form 382490 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 60.00
    comment: The risk is a recent slide, with an unplaced effort last time out and a ninth two starts back, and he is yet to win in his last six outings.
    DATA: model 3.0% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 7 Jul Wolverhampton Flat 6.1f Standard 4/10; 3 Nov Wolverhampton (AW) Flat 7f Standard 9/11 fig 42; 26 Nov Chelmsford (AW) Flat 7f Standard 10/12 fig 36
    DATA against: Best recent form figure 42, 7 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Trainer 0 wins from 12 runs, last 14 days
- Homer Stokes (hrs_25121250) | 8yo G | 153lb | OR 51 | draw 12 | jockey Miss Alice Keighley | trainer David & Nicola Barron (14d 0/1) | headgear - | last run 6 days | form 822130 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 65.00
    comment: Homer Stokes has been consistent, with a win three starts back and a third two starts back, but he was unplaced last time out and returns after just six days.
    DATA: model 15.3% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 4 Mar Southwell Flat 8.1f Standard 1/7; 10 Mar Southwell Flat 7.1f Standard 3/12; 2 Dec Southwell (AW) Flat 7f Standard 10/11 fig 23
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 23, 26 lb below field average; Recent figures 28 lb below its current mark (looks high in the weights)
- Gwen's Girl (hrs_56590989) | 3yo F | 152lb | OR 50 | draw 14 | jockey Mr Thomas Easterby(3) | trainer Mark Walford (14d 1/19) | headgear - | last run 35 days | form -76658 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 100.00
    comment: Carrying 152 lb from stall 14 and a 35-day break keep the outlook modest.
    DATA: model 3.4% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 9 Sep Redcar Flat 7f Good 5/15; 14 Oct Nottingham Flat 8.5f Good To Soft 8/10 fig 41; 3 Nov Sedgefield Hurdle 17f Good 5/8 fig 75
    DATA against: Best recent form figure 41, 8 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Vitalline (hrs_22149918) | 8yo G | 151lb | OR 49 | draw 1 | jockey Mr Louis Burke(7) | trainer Keiran Burke (14d 0/3) | headgear tv | last run 69 days | form 992628 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    comment: Vitalline is winless in his last six, beaten into eighth last time out and now returning from a 69-day break, so rustiness is hard to ignore. He has run over today's trip and going, and a second two starts back shows some ability, but 151 lb from stall one is a tall order.
    DATA: model 4.9% | style Midfield (led 3% of runs) | runs in data 18 | last 3: 10 Sep Lingfield Flat 7f Standard 6/10; 18 Sep Wolverhampton Flat 7.2f Standard 2/8; 30 Sep Kempton Flat 6f Standard To Slow 8/11
    DATA for: Has won at this trip or further

## 1:55 Southwell (AW) | race_id rac_32306904760 | Midnite Ain't Your Grandad's Bookie Handicap Stakes
Flat | Class 5 | 4f214y | going Standard | AW | 8 runners | rating band 0-70 | age 3yo+
DATA pace: Even - Two likely leaders (Managing Director, Truly Glamorous). A fair, even gallop is most likely.
- Cayman Tai (hrs_39191495) | 4yo G | 134lb | OR 69 | draw 1 | jockey Ben Pollard(7) | trainer Richard Hannon (14d 3/21) | headgear - | last run 6 days | form 483151 | MARKET 39.0% | 09:00 median 2.25 | Matchbook 2.42
    comment: Cayman Tai won last time out and was a winner three starts back, and his quick six-day turnaround suggests he's in good heart; he has run over today's trip and on the going before.
    DATA: model 20.7% | style Midfield (led 4% of runs) | runs in data 22 | last 3: 6 Oct Brighton Flat 5.3f Good To Firm 1/9; 23 Oct Wolverhampton (AW) Flat 6f Standard 5/7 fig 62; 2 Dec Southwell (AW) Flat 5f Standard 1/8 fig 77
    DATA for: Best recent form figure 77, 8 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Managing Director (hrs_42452165) | 4yo G | 135lb | OR 70 | draw 3 | jockey P. J. McDonald | trainer Geoff Oldroyd (14d 0/1) | headgear v (1st time) | last run 21 days | form 532046 | MARKET 23.2% | 09:00 median 3.75 | Matchbook 4.10
    comment: The risk is a sixth last time out and no win in recent starts, so he needs to bounce back after 21 days off.
    DATA: model 20.9% | style Leader (led 54% of runs) | runs in data 6 | last 3: 6 Sep York Flat 5.4f Good To Soft 11/21; 22 Sep Southwell Flat 5f Standard 4/7; 17 Nov Southwell (AW) Flat 5f Standard 6/13 fig 67
    DATA for: First-time headgear; Course: front-runners have won 1.3× their fair share at 5f here
- Truly Glamorous (hrs_53476045) | 3yo G | 135lb | OR 70 | draw 4 | jockey Gina Mangan | trainer Christopher Mason (14d 0/1) | headgear - | last run 14 days | form 411035 | MARKET 11.2% | 09:00 median 7.50 | Matchbook 8.80
    comment: Twice a winner in his last six starts, including four and five starts back, Truly Glamorous was a third two starts back and a fifth last time out, and he returns after just 14 days having run over today's trip and going before.
    DATA: model 11.4% | style Leader (led 57% of runs) | runs in data 6 | last 3: 30 Jul Goodwood Flat 5f Good To Firm 14/18; 3 Sep Lingfield Flat 5f Standard 3/5; 24 Nov Wolverhampton (AW) Flat 5f Standard 5/9 fig 73
    DATA for: Has won at this trip or further; Course: front-runners have won 1.3× their fair share at 5f here
- Solar Invincible (hrs_55882330) | 3yo G | 133lb | OR 68 | draw 8 | jockey Billy Loughnane | trainer Roger Teal (14d 1/8) | headgear p | last run 19 days | form 422032 | MARKET 9.6% | 09:00 median 8.50 | Matchbook 10.50
    comment: Solar Invincible has been second last time out, and has a third two starts back, but he is winless in his last six and hasn't been able to get past the line first.
    DATA: model 6.5% | style Midfield (led 8% of runs) | runs in data 10 | last 3: 13 Aug Windsor Flat 6.1f Good To Firm 11/11; 22 Oct Newmarket Flat 5f Soft 3/7 fig 68; 19 Nov Lingfield (AW) Flat 5f Standard 2/7 fig 65
    DATA for: Has won at this trip or further; Good recent finishing positions
- Opal Storm (hrs_35895818) | 6yo M | 129lb | OR 64 | draw 2 | jockey Faye McManoman | trainer Brian Rothwell (14d 0/2) | headgear tp | last run 5 days | form 571849 | MARKET 6.5% | 09:00 median 11.00 | Matchbook 18.00
    comment: Opal Storm was beaten into ninth last time out and has finished eighth and fourth since a win four starts back, so she is hard to fancy, especially off a quick five-day turnaround.
    DATA: model 11.2% | style Held up (led 8% of runs) | runs in data 17 | last 3: 20 Oct Newcastle (AW) Flat 5f Standard 8/13 fig 58; 17 Nov Southwell (AW) Flat 5f Standard 4/13 fig 63; 3 Dec Southwell (AW) Flat 5f Standard 9/12 fig 53
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 63, 6 lb below field average; Course: hold-up horses have won 0.6× their fair share at 5f here
- Noelies Dream (hrs_52452078) | 3yo G | 132lb | OR 67 | draw 7 | jockey Kieran Shoemark | trainer Dylan Cunha (14d 3/16) | headgear tb | last run 15 days | form 5-0520 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 18.00
    comment: Noelies Dream is winless in his last five, though a second two starts back shows he can go close, and he's back after 15 days having run over today's trip and going before.
    DATA: model 10.7% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 14 Sep Windsor Flat 6.1f Good To Soft 5/13; 6 Nov Newcastle (AW) Flat 6f Standard 2/14 fig 69; 23 Nov Newcastle (AW) Flat 6f Standard 10/10 fig 33
    DATA against: Last-run finishing speed -6.0% vs that field (faded)
- Komorkis (hrs_39962055) | 4yo F | 129lb | OR 64 | draw 6 | jockey Sean Kirrane | trainer Lawrence Mullaney (14d 0/4) | headgear - | last run 183 days | form 0-4642 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 48.00
    comment: Winless in her last five and off a 183-day break, Komorkis is hard to fancy, though a second last time out and prior experience over today's trip and going count for something.
    DATA: model 7.8% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 9 May Nottingham Flat 5f Good To Firm 6/9; 29 May Carlisle Flat 5f Good 4/10; 8 Jun Pontefract Flat 5f Good 2/7
    DATA against: Returns from a 183-day break
- Blue Deveron (hrs_61171824) | 3yo G | 132lb | OR 67 | draw 5 | jockey Joanna Mason | trainer Derek Shaw (14d 1/4) | headgear - | last run 218 days | form 23335 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 50.00
    comment: The risk is a 218-day absence, carrying 132 lb from stall five.
    DATA: model 10.8% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 26 Mar Chelmsford Flat 6f Standard 3/11; 23 Apr Southwell Flat 5f Standard 3/5; 4 May Windsor Flat 5.1f Good To Firm 5/10
    DATA for: Good recent finishing positions
    DATA against: Returns from a 218-day break

## 2:30 Southwell (AW) | race_id rac_32306906697 | Make The Move To Midnite Handicap Stakes
Flat | Class 6 | 1m3f23y | going Standard | AW | 13 runners | rating band 0-55 | age 4yo+
DATA pace: Even - Two likely leaders (Electric Bass, Millbuie). A fair, even gallop is most likely.
- Cavalry Call (hrs_34471794) | 5yo G | 130lb | OR 49 | draw 5 | jockey Billy Loughnane | trainer Patrick Morris (14d 3/15) | headgear - | last run 12 days | form 000832 | MARKET 19.9% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    comment: Cavalry Call arrives in rising form after a second last time out and a third two starts back, just 12 days ago, and he has run over today's trip and going before.
    DATA: model 6.0% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 17 Sep Southwell Flat 11.1f Standard 8/9; 5 Nov Chelmsford (AW) Flat 10f Standard 3/13 fig 53; 26 Nov Chelmsford (AW) Flat 13.5f Standard 2/13 fig 48
    DATA for: Best recent form figure 53, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 20% wins (3/15), last 14 days; Good recent finishing positions
- Masego (hrs_43228136) | 4yo G | 133lb | OR 52 | draw 6 | jockey Cieren Fallon | trainer Tony Carroll (14d 3/42) | headgear - | last run 12 days | form 323225 | MARKET 18.6% | 09:00 median 4.00 | Matchbook 5.10
    comment: Masego is winless in his last six, though he was second in three of them and third in two more, and he's fresh from a fifth just 12 days ago.
    DATA: model 14.8% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 24 Oct Southwell (AW) Flat 12f Standard 2/14 fig 55; 7 Nov Southwell (AW) Flat 12f Standard 2/10 fig 54; 26 Nov Chelmsford (AW) Flat 13.5f Standard 5/13 fig 50
    DATA for: Best recent form figure 55, 10 lb above field average; Has won at this trip or further; Good recent finishing positions
- Moon Over The Sea (hrs_26692701) | 7yo G | 139lb | OR 54 | draw 9 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 3/42) | headgear - | last run 8 days | form 112241 | MARKET 14.1% | 09:00 median 5.90 | Matchbook 6.40
    comment: Winner last time out and three times in his last six starts, Moon Over The Sea is in cracking form and turns out quickly after eight days, having run over today's trip and going.
    DATA: model 20.0% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 25 May Leicester Flat 11.8f Good To Firm 2/7; 1 Jun Windsor Flat 11.4f Good To Firm 4/10; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 1/12 fig 58
    DATA for: Best recent form figure 58, 13 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Electric Bass (hrs_47869066) | 4yo G | 132lb | OR 51 | draw 10 | jockey Kieran Shoemark | trainer Roger Teal (14d 1/8) | headgear h | last run 16 days | form 253475 | MARKET 11.3% | 09:00 median 7.00 | Matchbook 8.20
    comment: Electric Bass is yet to win in his last six, though a fifth last time out, 16 days ago, follows a seventh two starts back and a third four starts back, and he has run over today's trip and going.
    DATA: model 10.3% | style Leader (led 57% of runs) | runs in data 7 | last 3: 2 Sep Bath Flat 8f Good 4/11; 14 Sep Windsor Flat 11.4f Good To Soft 7/11; 22 Nov Lingfield (AW) Flat 10f Standard 5/12 fig 48
- Little Tiger (hrs_31421656) | 6yo G | 130lb | OR 49 | draw 13 | jockey Hector Crouch | trainer William Stone (14d 1/2) | headgear p | last run 16 days | form 462074 | MARKET 8.2% | 09:00 median 9.00 | Matchbook 12.00
    comment: Winless in his last six, Little Tiger is hard to fancy, though a fourth last time out, just 16 days ago, and a second four starts back show he can show up; he has run over today's trip and going, but 130 lb from draw 13 is a tall order.
    DATA: model 7.7% | style Held up (led 4% of runs) | runs in data 6 | last 3: 13 Oct Leicester Flat 10f Good To Soft 10/13; 26 Oct Leicester Flat 10f Soft 7/16 fig 45; 22 Nov Lingfield (AW) Flat 10f Standard 4/12 fig 46
- Highfield Comrade (hrs_52677240) | 4yo G | 130lb | OR 49 | draw 3 | jockey Jason Hart | trainer John & Sean Quinn (14d 0/11) | headgear - | last run 63 days | form 133305 | MARKET 7.0% | 09:00 median 10.00 | Matchbook 15.00
    comment: Highfield Comrade has hit the frame in four of his last six, including a win six starts back, but he was only fifth last time and returns after 63 days off.
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 28 Mar Southwell Flat 11.1f Standard 3/10; 15 Apr Beverley Flat 12.1f Good To Soft 12/12; 6 Oct Southwell Flat 11.1f Standard 5/9
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 11 runs, last 14 days
- Mazza (hrs_52205342) | 5yo G | 134lb | OR 53 | draw 8 | jockey Paul Mulrennan | trainer Chris Grant (14d 1/8) | headgear - | wind surgery | last run 197 days | form 958-5 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 20.00
    comment: The main risk is a 197-day absence and a record of being yet to win in his last four starts.
    DATA: model 5.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 25 May Redcar Flat 10f Good To Firm 5/12
    DATA against: Returns from a 197-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Educate (hrs_38338531) | 5yo G | 135lb | OR 54 | draw 4 | jockey Aiden Brookes | trainer Micky Hammond & Becky Smith (14d 2/20) | headgear tp | last run 137 days | form 656335 | MARKET 4.2% | 09:00 median 17.00 | Matchbook 25.00
    comment: The risk is a 137-day absence, and he is yet to win in that sequence while carrying 135 lb.
    DATA: model 5.7% | style Held up (led 5% of runs) | runs in data 9 | last 3: 20 Jun Redcar Flat 14f Good 3/7; 14 Jul Wolverhampton Flat 12.2f Standard 3/10; 24 Jul Thirsk Flat 12f Good To Firm 5/5
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Returns from a 137-day break
- Charencey (hrs_36515605) | 6yo G | 128lb | OR 47 | draw 14 | jockey Edward Greatrex | trainer Ian Williams (14d 1/26) | headgear tp | last run 16 days | form 223350 | MARKET 4.2% | 09:00 median 21.00 | Matchbook 20.00
    comment: The risk is a yard out of form, just 1/26 in the last fortnight, after an unplaced effort last time.
    DATA: model 6.6% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 21 Aug Ffos Las Flat 10f Good 3/10; 8 Sep Leicester Flat 10f Good To Soft 5/9; 22 Nov Lingfield (AW) Flat 10f Standard 10/12 fig 41
    DATA against: Best recent form figure 41, 4 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Lawmans Blis (hrs_22814953) | 8yo G | 133lb | OR 52 | draw 2 | jockey Joanna Mason | trainer Jessica Macey (14d 0/3) | headgear - | last run 78 days | form 146137 | MARKET 3.5% | 09:00 median 19.00 | Matchbook 34.00
    comment: Lawmans Blis has won twice in his last six starts, a winner three starts back and another six starts back, and has run over today's trip and going, but a seventh last time out and a 78-day absence temper the appeal.
    DATA: model 8.2% | style Held up (led 8% of runs) | runs in data 12 | last 3: 26 Aug Wolverhampton Flat 12.2f Standard 1/11; 3 Sep Newcastle Flat 12.4f Standard 3/9; 21 Sep Wolverhampton Flat 12.2f Standard 7/9
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Millbuie (hrs_37164239) | 5yo G | 128lb | OR 47 | draw 1 | jockey William Pyle | trainer Ewan Whillans (14d 1/14) | headgear tb | last run 38 days | form 236270 | MARKET 1.8% | 09:00 median 29.00 | Matchbook 95.00
    comment: Millbuie is hard to fancy, unplaced last time and a seventh two starts back, yet he was second three starts back and has run over today's trip and going before.
    DATA: model 2.4% | style Leader (led 29% of runs) | runs in data 15 | last 3: 21 Sep Hamilton Flat 8.3f Soft 2/7; 2 Oct Newcastle Flat 10.2f Standard 7/10; 31 Oct Southwell (AW) Flat 8f Standard 11/14 fig 33
    DATA against: Best recent form figure 33, 12 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights)
- Tiberio Force (hrs_29931608) | 7yo G | 131lb | OR 50 | draw 7 | jockey Barry McHugh | trainer Simon Whitaker (14d 0/3) | headgear v | last run 4 days | form 913700 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 95.00
    comment: Tiberio Force has failed to place in his last two starts, though he did win five starts back and finished third four starts back, and he has run over today's trip and going.
    DATA: model 2.9% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 2 Oct Newcastle Flat 10.2f Standard 7/9; 16 Oct Redcar Flat 10f Good 10/14 fig 41; 4 Dec Newcastle (AW) Flat 10f Standard 12/14 fig 41
    DATA against: Best recent form figure 41, 4 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Fighting Poet (hrs_27664728) | 8yo G | 129lb | OR 48 | draw 11 | jockey Callum Hutchinson | trainer Richard Phillips (14d 0/5) | headgear b | last run 45 days | form 892377 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 160.00
    comment: Fighting Poet is hard to fancy, having finished seventh in each of his last two and sitting winless in his last six, with a 45-day break to overcome.
    DATA: model 4.1% | style Prominent (led 5% of runs) | runs in data 9 | last 3: 18 Aug Lingfield Flat 12f Standard 3/10; 26 Aug Wolverhampton Flat 12.2f Standard 7/11; 24 Oct Southwell (AW) Flat 12f Standard 7/14 fig 30
    DATA against: Best recent form figure 30, 15 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Aged 8, older than most of this field

## 3:05 Southwell (AW) | race_id rac_32306908634 | AWC Finals Day At Newcastle 26th March Handicap Stakes
Flat | Class 4 | 1m13y | going Standard | AW | 10 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Talis Evolvere (hrs_29229081) | 6yo G | 134lb | OR 76 | draw 10 | jockey Sean Levey | trainer Richard Hannon (14d 3/21) | headgear - | last run 34 days | form 650320 | MARKET 22.1% | 09:00 median 3.75 | Matchbook 4.20 | CHECK (skip line 3.56)
    comment: The risk is that he is winless in his last six and unplaced last time, with 134 lb to carry from stall 10.
    DATA: model 8.9% | style Midfield (led 3% of runs) | runs in data 16 | last 3: 22 Sep Southwell Flat 8.1f Standard 3/11; 19 Oct Bath Flat 8f Good To Soft 2/9 fig 76; 4 Nov Nottingham Flat 8.5f Soft 13/14 fig 63
    DATA for: Has won at this trip or further; Good recent finishing positions
- Cavallo Pazzo (hrs_30469544) | 7yo G | 130lb | OR 68 | draw 3 | jockey Shane Gray | trainer Daragh Bourke (14d 1/7) | headgear tv | last run 6 days | form -81161 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.00
    comment: He has run over today's trip and going, and carries 130 lb from stall three.
    DATA: model 12.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 1/10 fig 72; 4 Nov Musselburgh Flat 8f Soft 6/10 fig 62; 2 Dec Newcastle (AW) Flat 7f Standard 1/8 fig 69
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Official rating 68, 6 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- The Anthony Gover (hrs_62615126) | 3yo G | 129lb | OR 72 | draw 8 | jockey Billy Loughnane | trainer Dr Richard Newland (14d 1/11) | headgear b | last run 7 days | form 132314 | MARKET 12.3% | 09:00 median 7.00 | Matchbook 7.60
    comment: The Anthony Gover has a solid recent record, a fourth last time out, a winner two starts back, and a win six starts back as well, and he has run over today's trip and going.
    DATA: model 12.2% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 3/9 fig 67; 21 Nov Lingfield (AW) Flat 8f Standard 1/11 fig 75; 1 Dec Wolverhampton (AW) Flat 9.5f Standard 4/7 fig 72
    DATA for: Has won at this trip or further; Good recent finishing positions
- Hitched (hrs_32780041) | 6yo G | 131lb | OR 73 | draw 4 | jockey Kieran Shoemark | trainer David Simcock (14d 1/16) | headgear h | last run 6 days | form 688414 | MARKET 11.8% | 09:00 median 7.00 | Matchbook 8.20
    comment: Fourth last time out and a winner two starts back, Hitched is in decent heart and back quickly after six days, having run over today's trip and going before.
    DATA: model 14.2% | style Held up (led 3% of runs) | runs in data 14 | last 3: 20 Nov Wolverhampton (AW) Flat 8.5f Standard 4/11 fig 67; 23 Nov Wolverhampton (AW) Flat 8.5f Standard 1/10 fig 75; 2 Dec Southwell (AW) Flat 8f Standard 4/12 fig 68
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Stanage (hrs_40996823) | 5yo G | 134lb | OR 76 | draw 5 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/11) | headgear - | last run 31 days | form 073153 | MARKET 10.8% | 09:00 median 6.50 | Matchbook 10.50
    comment: Stanage arrives in solid nick after a third last time out, and a winner three starts back, with experience of both today's trip and the going.
    DATA: model 17.1% | style Held up (led 3% of runs) | runs in data 7 | last 3: 8 Oct Ayr Flat 7.2f Heavy 1/10; 24 Oct Doncaster Flat 7f Heavy 5/12 fig 78; 7 Nov Doncaster Flat 7f Good To Soft 3/12 fig 77
    DATA for: Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Stardancer (hrs_46602836) | 4yo G | 134lb | OR 76 | draw 9 | jockey Hector Crouch | trainer Clive Cox (14d 1/6) | headgear t | wind surgery | last run 101 days | form 7-6148 | MARKET 10.4% | 09:00 median 8.00 | Matchbook 9.20
    comment: Stardancer won three starts back and was fourth two runs ago, but he was eighth last time out and returns after 101 days off.
    DATA: model 6.3% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 27 Jun Chepstow Flat 8.1f Good To Firm 1/7; 12 Aug Kempton Flat 8f Standard To Slow 4/10; 29 Aug Windsor Flat 8.1f Soft 8/8
    DATA for: Has won at this trip or further
    DATA against: Returns from a 101-day break
- Suddenly I See (hrs_50435133) | 3yo G | 133lb | OR 76 | draw 2 | jockey Jason Hart | trainer Charlie Johnston (14d 1/14) | headgear - | last run 152 days | form -16044 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 13.00
    comment: Fourth on each of his last two starts shows he's still competitive, and he has run over today's trip, but a 152-day absence raises fitness doubts and he's winless since a victory five starts back.
    DATA: model 3.6% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 28 May Sandown Flat 8f Good 12/12; 27 Jun Lingfield Flat 9f Good To Firm 4/5; 9 Jul Doncaster Flat 10.2f Good To Firm 4/8
    DATA for: Has won at this trip or further
    DATA against: Returns from a 152-day break
- Chalk Mountain (hrs_31631355) | 6yo G | 137lb | OR 79 | draw 1 | jockey Alfie Redman(7) | trainer Zoe Hawkins (14d 1/4) | headgear t | last run 7 days | form 348624 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 14.50
    DATA: model 15.6% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 2 Nov Wolverhampton (AW) Flat 7f Standard 6/9 fig 71; 18 Nov Kempton (AW) Flat 7f Standard / Slow 2/12 fig 83; 1 Dec Wolverhampton (AW) Flat 7f Standard 4/11 fig 76
    DATA for: Best recent form figure 83, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Priapos (hrs_42452536) | 4yo G | 138lb | OR 80 | draw 7 | jockey Rob Hornby | trainer Phillip Makin (14d 1/4) | headgear - | last run 21 days | form 056520 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 28.00
    comment: Priapos has run over today's trip and on this going, and his second two starts back shows he can get involved, while 21 days since his last run suggests he's fresh.
    DATA: model 6.7% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 30 Sep Musselburgh Flat 8.9f Good To Soft 5/6; 16 Oct Newcastle (AW) Flat 8f Standard 2/5 fig 84; 17 Nov Southwell (AW) Flat 8f Standard 10/13 fig 68
    DATA for: Best recent form figure 84, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 80, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Swift Salian (hrs_33875639) | 5yo G | 125lb | OR 67 | draw 6 | jockey William Pyle | trainer David & Nicola Barron (14d 0/1) | headgear - | last run 42 days | form 084500 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 75.00
    comment: Swift Salian is winless in his last six, unplaced twice since a fifth three starts back, and returns after 42 days off, so he is hard to fancy.
    DATA: model 3.2% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 29 Sep Ayr Flat 8f Heavy 5/8; 5 Oct Pontefract Flat 8f Good 13/13; 27 Oct Catterick Flat 7f Soft 11/15 fig 55
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 55, 20 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 67, 7 lb below field average

## 3:40 Southwell (AW) | race_id rac_32307292160 | AWC Season 14 Has Begun EBF Restricted Novice Stakes (For Horses In Bands C And D) (Div I) (GBB/GBBPlus Race)
Flat | Class 4 | 1m13y | going Standard | AW | 7 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Good Magic Moment (hrs_17393469247) | 2yo F | 133lb | OR - | draw 5 | jockey Cam Hardie | trainer Richard & Peter Fahey (14d 0/12) | headgear - | last run 46 days | form 1 | MARKET 58.5% | 09:00 median 1.50 | Matchbook 1.62
    DATA: model 32.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 1/9 fig 62
    DATA for: Best recent form figure 62, 18 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Carry You Home (hrs_17396208165) | 2yo G | 128lb | OR - | draw 4 | jockey William Carver | trainer Jamie Osborne (14d 0/5) | headgear - | last run 8 days | form 5 | MARKET 20.5% | 09:00 median 4.33 | Matchbook 4.60
    DATA: model 17.9% | style Unknown | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 5/9 fig 41
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Totality (hrs_17396641010) | 2yo G | 128lb | OR - | draw 2 | jockey Clifford Lee | trainer Mark Rimell (14d 0/0) | headgear - | last run - days | form - | MARKET 7.8% | 09:00 median 11.50 | Matchbook 12.50
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Southbound Again (hrs_17395822255) | 2yo G | 131lb | OR - | draw 3 | jockey Rhys Clutterbuck | trainer Jamie Moore & Josh Moore (14d 7/30) | headgear - | last run 8 days | form 5 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 27.00
    DATA: model 14.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 8f Standard / Slow 5/7 fig 35
    DATA for: Trainer 23% wins (7/30), last 14 days
    DATA against: Best recent form figure 35, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sarfraj (hrs_17394630106) | 2yo C | 128lb | OR - | draw 7 | jockey Rob Hornby | trainer Jonathan Portman (14d 0/5) | headgear - | last run 14 days | form 87 | MARKET 4.7% | 09:00 median 19.50 | Matchbook 21.00
    DATA: model 6.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 29 Oct Bath Flat 8f Soft 8/10 fig 40; 24 Nov Wolverhampton (AW) Flat 8.5f Standard 7/8 fig 41
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- White Rose Warrior (hrs_60820018) | 2yo G | 128lb | OR - | draw 8 | jockey Pierre-Louis Jamin | trainer Craig Lidster (14d 0/4) | headgear - | last run 13 days | form 50 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 80.00
    DATA: model 9.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 5/12 fig 42; 25 Nov Newcastle (AW) Flat 8f Standard 10/12 fig 35
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Rosewood Boy (hrs_17396639967) | 2yo G | 128lb | OR - | draw 6 | jockey Tyler Heard | trainer Christine Dunnett (14d 0/0) | headgear - | last run - days | form - | MARKET 1.8% | 09:00 median 34.00 | Matchbook 100.00
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 4:15 Southwell (AW) | race_id rac_32306910571 | AWC Season 14 Has Begun EBF Restricted Novice Stakes (For Horses In Bands C And D) (Div II) (GBB/GBBPlus Race)
Flat | Class 4 | 1m13y | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 3 of 8 runners.
- Askara (hrs_17395030618) | 2yo C | 133lb | OR - | draw 1 | jockey Kieran Shoemark | trainer Ed Walker (14d 2/23) | headgear - | last run 20 days | form 6 | MARKET 36.9% | 09:00 median 2.38 | Matchbook 2.44
    DATA: model 21.5% | style Unknown | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 8f Standard / Slow 6/14 fig 55
    DATA for: Best recent form figure 55, 14 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Ebury Street (hrs_17396636838) | 2yo F | 128lb | OR - | draw 5 | jockey Callum Hutchinson | trainer Andrew Balding (14d 2/33) | headgear - | last run - days | form - | MARKET 22.3% | 09:00 median 3.50 | Matchbook 4.50
    DATA: model 10.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Pintatthepike (hrs_17394896071) | 2yo C | 133lb | OR - | draw 8 | jockey Kevin Stott | trainer David O'Meara (14d 2/15) | headgear - | last run - days | form - | MARKET 15.7% | 09:00 median 5.50 | Matchbook 6.00
    DATA: model 10.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Fawaz (hrs_17396637881) | 2yo C | 130lb | OR - | draw 7 | jockey Billy Loughnane | trainer John Butler (14d 3/16) | headgear - | last run - days | form - | MARKET 11.0% | 09:00 median 7.50 | Matchbook 8.80
    DATA: model 10.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Marquis de Sade (hrs_62169709) | 2yo C | 130lb | OR - | draw 4 | jockey Cieren Fallon | trainer Charlie Clover (14d 0/3) | headgear - | last run - days | form - | MARKET 8.5% | 09:00 median 9.00 | Matchbook 12.50
    DATA: model 10.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Another Festival (hrs_17393187637) | 2yo F | 125lb | OR - | draw 3 | jockey William Pyle | trainer Craig Lidster (14d 0/4) | headgear - | last run 15 days | form 78 | MARKET 2.3% | 09:00 median 51.00 | Matchbook 50.00
    DATA: model 11.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 Nov Newcastle (AW) Flat 7f Standard 7/10 fig 45; 23 Nov Newcastle (AW) Flat 7f Standard 8/11 fig 31
    DATA for: Best recent form figure 45, 4 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Jr's Dream (hrs_7000002632) | 2yo G | 133lb | OR - | draw 6 | jockey Ryan Sexton | trainer Julie Camacho (14d 3/17) | headgear - | last run 13 days | form 9 | MARKET 1.8% | 09:00 median 67.00 | Matchbook 65.00
    DATA: model 13.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 25 Nov Newcastle (AW) Flat 8f Standard 9/12 fig 39
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Annayalla (hrs_17395874405) | 2yo F | 125lb | OR - | draw 2 | jockey Cam Hardie | trainer Ollie Pears (14d 0/3) | headgear - | last run 15 days | form 9 | MARKET 1.5% | 09:00 median 67.00 | Matchbook 90.00
    DATA: model 11.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Nov Newcastle (AW) Flat 7f Standard 9/11 fig 24
    DATA against: Best recent form figure 24, 17 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 4:45 Southwell (AW) | race_id rac_32306912508 | AWC Season 14 Has Begun EBF Novice Stakes (GBB Race)
Flat | Class 3 | 7f14y | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 1 of 8 runners.
- Yatteem (hrs_17396648311) | 2yo C | 133lb | OR - | draw 6 | jockey Callum Rodriguez | trainer Owen Burrows (14d 0/6) | headgear - | last run - days | form - | MARKET 31.1% | 09:00 median 2.75 | Matchbook 2.94
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Wadi Gg (hrs_17396647268) | 2yo C | 133lb | OR - | draw 2 | jockey Kieran Shoemark | trainer Marco Botti (14d 4/13) | headgear - | last run - days | form - | MARKET 22.1% | 09:00 median 3.75 | Matchbook 4.30
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (4/13), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Zabeel Express (hrs_17392779824) | 2yo C | 133lb | OR - | draw 7 | jockey Clifford Lee | trainer James Tate (14d 0/5) | headgear - | last run 64 days | form 6 | MARKET 20.7% | 09:00 median 4.00 | Matchbook 4.60
    DATA: model 15.3% | style Unknown | runs in data 1 | last 3: 5 Oct Kempton Flat 8f Standard To Slow 6/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Listening In (hrs_17396644139) | 2yo C | 133lb | OR - | draw 1 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 3/8) | headgear - | last run - days | form - | MARKET 11.1% | 09:00 median 7.00 | Matchbook 9.20
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 38% wins (3/8), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- River Kelvin (hrs_17389307677) | 2yo C | 133lb | OR - | draw 3 | jockey Hector Crouch | trainer Hugo Palmer (14d 1/9) | headgear - | last run - days | form - | MARKET 10.2% | 09:00 median 8.50 | Matchbook 9.00
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Granite Force (hrs_17389961638) | 2yo C | 133lb | OR - | draw 5 | jockey Jason Watson | trainer Michael Appleby (14d 8/26) | headgear - | last run 15 days | form 0 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 48.00
    DATA: model 13.3% | style Unknown | runs in data 1 | last 3: 23 Nov Newcastle (AW) Flat 7f Standard 10/11 fig 28
    DATA for: Trainer 31% wins (8/26), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Paddy Cool (hrs_17393639256) | 2yo C | 133lb | OR - | draw 8 | jockey William Carson | trainer Tony Carroll (14d 3/42) | headgear - | last run 17 days | form 0 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 11.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Nov Lingfield (AW) Flat 7f Standard 12/12 fig 32
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Young Eric (hrs_17396322895) | 2yo G | 133lb | OR - | draw 4 | jockey Robbie Downey | trainer David Evans (14d 0/13) | headgear - | last run 7 days | form 7 | MARKET 1.0% | 09:00 median 81.00 | Matchbook 200.00
    DATA: model 18.5% | style Unknown | runs in data 1 | last 3: 1 Dec Wolverhampton (AW) Flat 7f Standard 7/8
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Last-run finishing speed -5.3% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 5:15 Southwell (AW) | race_id rac_32306914445 | AW Trials Day - Lingfield 2nd Jan 2027 Nursery Handicap Stakes
Flat | Class 5 | 6f16y | going Standard | AW | 8 runners | rating band 0-75 | age 2yo
DATA pace: Even - Two likely leaders (Enamored, Jolly Good Fellows). A fair, even gallop is most likely.
- Bacha (hrs_65974594) | 2yo C | 131lb | OR 71 | draw 7 | jockey Billy Loughnane | trainer George Boughey (14d 2/22) | headgear - | last run 10 days | form 53320 | MARKET 31.6% | 09:00 median 2.75 | Matchbook 2.98
    comment: Bacha is yet to win in his last five starts but has been consistent, with a second two starts back and a third three starts back, and he has run over today's trip and going.
    DATA: model 15.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 2 Sep Hamilton Flat 5f Soft 3/7; 19 Nov Lingfield (AW) Flat 7f Standard 2/8 fig 68; 28 Nov Southwell (AW) Flat 7f Standard 10/12 fig 54
    DATA for: Good recent finishing positions
- Wedyan (hrs_17392758964) | 2yo F | 135lb | OR 75 | draw 8 | jockey Clifford Lee | trainer James Tate (14d 0/5) | headgear - | last run 36 days | form 212 | MARKET 24.3% | 09:00 median 3.50 | Matchbook 3.95
    DATA: model 33.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 24 Sep Pontefract Flat 6f Good 2/8; 13 Oct Leicester Flat 6f Good To Soft 1/11; 2 Nov Chelmsford (AW) Flat 7f Standard 2/12 fig 64
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights)
- True Charm (hrs_64968008) | 2yo G | 130lb | OR 70 | draw 2 | jockey Sean Levey | trainer Lemos De Souza (14d 0/5) | headgear ht | last run 14 days | form 205801 | MARKET 23.7% | 09:00 median 3.75 | Matchbook 3.95
    comment: In his favour, he's fit after 14 days and has run over today's trip and going.
    DATA: model 9.0% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 28 Aug Sandown Flat 5f Good 8/8; 30 Sep Kempton Flat 7f Standard To Slow 10/13; 24 Nov Lingfield (AW) Flat 6f Standard 1/11 fig 73
    DATA for: Best recent form figure 73, 8 lb above field average; Has won at this trip or further
- Enamored (hrs_65775003) | 2yo F | 132lb | OR 72 | draw 1 | jockey Cieren Fallon | trainer Ed Dunlop (14d 3/7) | headgear h | last run 36 days | form 35102 | MARKET 10.1% | 09:00 median 7.50 | Matchbook 11.00
    comment: Enamored arrives off a second last time out and a win three starts back, and she has run over today's trip and going, though an unplaced effort two starts back and 36 days off leave a question over sharpness.
    DATA: model 8.8% | style Leader (led 57% of runs) | runs in data 5 | last 3: 7 Aug Brighton Flat 6f Good To Firm 1/5; 21 Sep Leicester Flat 6f Good 10/14; 2 Nov Chelmsford (AW) Flat 6f Standard 2/9 fig 73
    DATA for: Best recent form figure 73, 8 lb above field average; Trainer 43% wins (3/7), last 14 days; Last-run finishing speed +3.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Tango Hotel (hrs_63650356) | 2yo F | 130lb | OR 70 | draw 6 | jockey Callum Rodriguez | trainer Tony Culhane & Stella Barclay (14d 0/4) | headgear - | last run 53 days | form 512257 | MARKET 3.4% | 09:00 median 24.50 | Matchbook 32.00
    comment: The risk is a seventh last time out and a 53-day absence, with 130 lb to carry from stall 6.
    DATA: model 5.4% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 17 Jul Hamilton Flat 6f Good To Firm 2/5; 27 Aug Ffos Las Flat 6f Good 5/7; 16 Oct Haydock Flat 7f Heavy 7/9 fig 54
    DATA against: Best recent form figure 54, 11 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights)
- Cloud Summit (hrs_65322432) | 2yo G | 129lb | OR 69 | draw 3 | jockey Grace McEntee | trainer George Boughey (14d 2/22) | headgear - | last run 10 days | form 46669 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 42.00
    comment: The main risk is form that has tailed off to a ninth last time out.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 31 Jul Newmarket Flat 6f Good To Firm 6/7; 19 Nov Lingfield (AW) Flat 7f Standard 6/8 fig 68; 28 Nov Southwell (AW) Flat 6f Standard 9/9 fig 56
    DATA against: Poor recent finishing positions
- Green Star (hrs_62168113) | 2yo G | 135lb | OR 75 | draw 4 | jockey Robbie Downey | trainer David Evans (14d 0/13) | headgear - | last run 10 days | form 2468 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 44.00
    comment: The risk is a fading trend, with finishes of fourth, sixth and eighth since, and he's yet to win in his last four.
    DATA: model 13.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 12 Sep Chester Flat 7f Soft 2/8; 3 Oct Redcar Flat 7f Good 4/7
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Jolly Good Fellows (hrs_63357448) | 2yo F | 127lb | OR 67 | draw 5 | jockey Jack Doughty | trainer Dr Richard Newland (14d 1/11) | headgear - | last run 15 days | form 33176 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 85.00
    comment: Jolly Good Fellows has slipped to a sixth last time out and a seventh the start before, so the recent trend is the wrong way, though she is a winner three starts back and has run over today's trip and going.
    DATA: model 7.2% | style Leader (led 57% of runs) | runs in data 5 | last 3: 4 May Bath Flat 5f Good 1/10; 12 May Bath Flat 5f Firm 7/7; 23 Nov Newcastle (AW) Flat 5f Standard 6/7 fig 56
    DATA against: Best recent form figure 56, 9 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)

## 5:45 Southwell (AW) | race_id rac_32306916382 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 6 | 6f16y | going Standard | AW | 13 runners | rating band 0-65 | age 3yo+
DATA pace: Even - Two likely leaders (Holbache, Blackjack). A fair, even gallop is most likely.
- Big Apple Jack (hrs_51619134) | 4yo G | 134lb | OR 64 | draw 11 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/11) | headgear b | last run 43 days | form 421431 | MARKET 14.0% | 09:00 median 5.00 | Matchbook 7.00 | CHECK (skip line 4.75)
    comment: Big Apple Jack heads here fresh from a win last time out, and he has won twice in his last six starts, a first four starts back too, while he has run over today's trip and going before.
    DATA: model 16.5% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 26 Sep Ripon Flat 6f Good 4/11; 8 Oct Ayr Flat 7.2f Heavy 3/10; 26 Oct Redcar Flat 6f Heavy 1/14 fig 81
    DATA for: Best recent form figure 81, 20 lb above field average; Recent figures 17 lb above its current mark (looks well handicapped); Official rating 64, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Staniel Cay (hrs_53994080) | 3yo G | 130lb | OR 60 | draw 12 | jockey Kieren Fox | trainer Charlie Pike (14d 0/10) | headgear - | last run 8 days | form 345662 | MARKET 13.2% | 09:00 median 6.00 | Matchbook 7.00
    comment: The risk is a winless run in his last six starts, with 130 lb from stall 12 to carry.
    DATA: model 9.7% | style Held up (led 5% of runs) | runs in data 9 | last 3: 17 Sep Southwell Flat 6.1f Standard 6/13; 20 Oct Newcastle (AW) Flat 5f Standard 6/13 fig 56; 30 Nov Kempton (AW) Flat 6f Standard / Slow 2/10 fig 69
    DATA for: Best recent form figure 69, 8 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Night Mission (hrs_54494468) | 3yo G | 135lb | OR 65 | draw 4 | jockey Kevin Stott | trainer Michael Appleby (14d 8/26) | headgear - | last run 104 days | form -59748 | MARKET 13.2% | 09:00 median 6.00 | Matchbook 6.80
    comment: The main risk is a 104-day absence, so fitness is a question.
    DATA: model 6.1% | style Held up (led 5% of runs) | runs in data 5 | last 3: 29 May Wolverhampton Flat 7.2f Standard 7/11; 17 Jul Nottingham Flat 6.1f Good To Firm 4/7; 26 Aug Wolverhampton Flat 6.1f Standard 8/8
    DATA for: Official rating 65, 8 lb above field average; Trainer 31% wins (8/26), last 14 days
    DATA against: Carries 7 lb more than average; Returns from a 104-day break
- Rye (hrs_46078060) | 4yo F | 132lb | OR 62 | draw 9 | jockey Billy Loughnane | trainer Tony Carroll (14d 3/42) | headgear p | last run 14 days | form 261422 | MARKET 12.2% | 09:00 median 6.00 | Matchbook 7.80
    comment: Runner-up last time out and again two starts back, Rye is in solid form after just 14 days off, and she has run over today's trip and going before.
    DATA: model 9.7% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 29 Sep Wolverhampton Flat 6.1f Standard 4/11; 20 Oct Newcastle (AW) Flat 6f Standard 2/12 fig 62; 24 Nov Wolverhampton (AW) Flat 5f Standard 2/9 fig 67
    DATA for: Best recent form figure 67, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 62, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
- Simba's Pride (hrs_51800448) | 3yo G | 132lb | OR 62 | draw 7 | jockey Sean Kirrane | trainer Michael Dods (14d 1/11) | headgear h | last run 15 days | form 403233 | MARKET 11.9% | 09:00 median 6.00 | Matchbook 8.20
    comment: Placed in each of his last three outings, a third last time out, another third two starts back and a second three starts back, Simba's Pride is back after just 15 days and has run over today's trip and going. The one concern is that he remains yet to win in his last six starts.
    DATA: model 12.5% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 20 Oct Newcastle (AW) Flat 5f Standard 2/13 fig 62; 6 Nov Newcastle (AW) Flat 5f Standard 3/14 fig 66; 23 Nov Newcastle (AW) Flat 5f Standard 3/13 fig 60
    DATA for: Best recent form figure 66, 5 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 62, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
- Blackjack (hrs_27794781) | 9yo G | 129lb | OR 59 | draw 6 | jockey Hector Crouch | trainer Alan Brown (14d 0/9) | headgear b | last run 11 days | form 039215 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 10.50
    comment: Blackjack steps up from a fifth last time out, 11 days ago, having won two starts back and finished second three starts back, and he has run over today's trip and going before.
    DATA: model 11.0% | style Leader (led 43% of runs) | runs in data 13 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 2/13 fig 59; 7 Nov Southwell (AW) Flat 6f Standard 1/11 fig 56; 27 Nov Southwell (AW) Flat 6f Standard 5/6 fig 66
    DATA for: Best recent form figure 66, 5 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -2.3% vs that field (faded); Aged 9, older than most of this field
- Mayo County (hrs_38719548) | 5yo M | 127lb | OR 57 | draw 5 | jockey Ryan Sexton | trainer Julie Camacho (14d 3/17) | headgear - | last run 33 days | form 403388 | MARKET 7.3% | 09:00 median 9.00 | Matchbook 14.50
    comment: Mayo County has been beaten in her last two, finishing eighth both times, though a third three starts back and another four starts back show she can get closer.
    DATA: model 4.4% | style Prominent (led 4% of runs) | runs in data 12 | last 3: 2 Oct Newcastle Flat 6f Standard 3/10; 20 Oct Newcastle (AW) Flat 6f Standard 8/12 fig 53; 5 Nov Southwell (AW) Flat 7f Standard 8/10 fig 44
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 53, 8 lb below field average
- Iconic Times (hrs_45314871) | 4yo G | 134lb | OR 64 | draw 1 | jockey Rob Hornby | trainer Charlie Wallis (14d 0/2) | headgear - | last run 48 days | form 090114 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 19.50
    comment: Iconic Times was a fourth last time out, and a winner two starts back and three starts back, so the form is solid, and he has run over today's trip and going before.
    DATA: model 15.4% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 30 Jul Wolverhampton Flat 7.2f Standard 1/12; 4 Aug Catterick Flat 7f Good To Firm 1/7; 21 Oct Kempton (AW) Flat 7f Standard / Slow 4/10 fig 63
    DATA for: Official rating 64, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Lorr's Girl (hrs_38073889) | 5yo M | 116lb | OR 32 | draw 13 | jockey Aiden Brookes | trainer Hugo Palmer (14d 1/9) | headgear h (1st time) | last run 116 days | form 8-0099 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 24.00
    comment: Winless in her last five, Lorr's Girl was ninth last time out and ninth again two starts back, and she returns after 116 days off, so she is hard to fancy.
    DATA: model 1.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 10 Jun Limerick Flat 7f Yielding 11/14; 22 Jul Naas Flat 8f Good 9/18; 14 Aug Cork Flat 8f Good 9/17
    DATA for: Carries 12 lb less than average; First-time headgear
    DATA against: Official rating 32, 25 lb below field average; Poor recent finishing positions; Returns from a 116-day break
- Holbache (hrs_21684012) | 8yo G | 135lb | OR 65 | draw 3 | jockey Tom Kiely-Marshall(3) | trainer Julie Camacho (14d 3/17) | headgear p | last run 32 days | form 158978 | MARKET 3.9% | 09:00 median 19.00 | Matchbook 27.00
    comment: Holbache has run over today's trip and going, but he's been well beaten lately, with an eighth last time out, a seventh and a ninth before that, and his sole win came six starts back.
    DATA: model 4.3% | style Leader (led 57% of runs) | runs in data 7 | last 3: 30 Aug Beverley Flat 5f Heavy 9/12; 2 Oct Wolverhampton Flat 6.1f Standard 7/10; 6 Nov Newcastle (AW) Flat 5f Standard 8/14 fig 60
    DATA for: Official rating 65, 8 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 7 lb more than average
- Alshimali (hrs_37407776) | 5yo G | 126lb | OR 56 | draw 8 | jockey William Carson | trainer Tony Carroll (14d 3/42) | headgear h | last run 87 days | form 362-45 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 36.00
    comment: Winless in his last five and a fifth last time out, Alshimali is hard to fancy returning from 87 days off, though a second three starts back and a third five starts back show he can get involved, and he has run over today's trip and going.
    DATA: model 4.5% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 26 Aug Wolverhampton Flat 6.1f Standard 4/8; 12 Sep Bath Flat 5.7f Good 5/8
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Saeculamation (hrs_52831023) | 3yo G | 116lb | OR 45 | draw 2 | jockey Tyler Heard | trainer John Mackie (14d 0/10) | headgear p | last run 12 days | form 683255 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 70.00
    comment: Winless in his last six, Saeculamation was fifth on his last two outings and has not finished as close as since a second three starts back, so he is hard to fancy at 116 lb from draw 2.
    DATA: model 3.8% | style Held up (led 3% of runs) | runs in data 13 | last 3: 17 Aug Lingfield Flat 5f Standard 2/6; 29 Sep Wolverhampton Flat 6.1f Standard 5/11; 26 Nov Chelmsford (AW) Flat 6f Standard 5/12 fig 50
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 12 lb less than average
    DATA against: Best recent form figure 50, 11 lb below field average; Official rating 45, 12 lb below field average; Trainer 0 wins from 10 runs, last 14 days
- Kilfrush Blue (hrs_55484653) | 3yo G | 120lb | OR 50 | draw 10 | jockey James Sullivan | trainer Ruth Carr (14d 2/18) | headgear - | last run 15 days | form 8-950 | MARKET 2.0% | 09:00 median 36.00 | Matchbook 65.00
    comment: Kilfrush Blue is winless in his last four, finishing unplaced last time, then a fifth, a ninth and an eighth, so he is hard to fancy.
    DATA: model 0.9% | style Held up (led 4% of runs) | runs in data 3 | last 3: 16 May Doncaster Flat 6f Good To Soft 9/10; 17 Jun Ripon Flat 6f Good 5/5; 23 Nov Newcastle (AW) Flat 6f Standard 13/13 fig 32
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 32, 29 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Official rating 50, 7 lb below field average; Last-run finishing speed -2.8% vs that field (faded)
