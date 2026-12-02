# Card review packet: Southwell (AW), 2026-12-02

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


## 1:25 Southwell (AW) | race_id rac_32306244243 | Midnite Ain't Your Grandad's Bookie Apprentice Handicap Stakes
Flat | Class 5 | 4f215y | going Standard | AW | 8 runners | rating band 0-70 | age 3yo+
DATA pace: Lone leader - Our Planet is the only habitual front-runner and may be allowed an easy lead.
- Our Planet (hrs_45662183) | 4yo G | 132lb | OR 58 | draw 2 | jockey Christian Howarth | trainer James Owen (14d 6/47) | headgear t | last run 9 days | form 607811 | MARKET 48.5% | 09:00 median 1.83 | Matchbook 1.97
    DATA: model 15.2% | style Leader (led 54% of runs) | runs in data 8 | last 3: 27 Oct Wolverhampton (AW) Flat 5f Standard 8/9 fig 48; 20 Nov Wolverhampton (AW) Flat 6f Standard 1/13 fig 60; 23 Nov Wolverhampton (AW) Flat 5f Standard 1/10 fig 66
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead; Course: front-runners have won 1.3× their fair share at 5f here
    DATA against: Official rating 58, 6 lb below field average
- Cayman Tai (hrs_39191495) | 4yo G | 138lb | OR 69 | draw 6 | jockey Ben Pollard(7) | trainer Richard Hannon (14d 3/24) | headgear - | last run 40 days | form 848315 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 6.00
    comment: Cayman Tai counts a win two starts back and a third three starts back among his last six runs, and he has run over today's trip and on this going before.
    DATA: model 18.6% | style Midfield (led 4% of runs) | runs in data 21 | last 3: 24 Sep Southwell Flat 5f Standard 3/7; 6 Oct Brighton Flat 5.3f Good To Firm 1/9; 23 Oct Wolverhampton (AW) Flat 6f Standard 5/7 fig 62
    DATA for: Official rating 69, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- Albegone (hrs_24183901) | 8yo G | 132lb | OR 63 | draw 4 | jockey Jake Dickson(3) | trainer Tim Easterby (14d 3/15) | headgear p | last run 28 days | form 912422 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 13.50
    comment: Albegone has finished second in two of his last three outings, and a fourth three starts back keeps him consistent, though he has only one win in his last six and hasn't gone one better lately.
    DATA: model 13.3% | style Midfield (led 4% of runs) | runs in data 22 | last 3: 12 Oct Musselburgh Flat 5f Good To Soft 4/14; 22 Oct Newmarket Flat 5f Soft 2/7 fig 63; 4 Nov Musselburgh Flat 5f Soft 2/11 fig 65
    DATA for: Trainer 20% wins (3/15), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Numero Vingt (hrs_56278257) | 3yo G | 138lb | OR 69 | draw 3 | jockey Taryn Langley | trainer Robert Edwards (14d 1/1) | headgear - | last run 15 days | form 160799 | MARKET 6.6% | 09:00 median 12.00 | Matchbook 16.00
    comment: The risk is clear, though: he has finished ninth in his last two outings.
    DATA: model 5.3% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 1 May Newcastle Flat 6f Standard 7/8; 13 Jun Leicester Flat 6f Good 9/9; 17 Nov Southwell (AW) Flat 6f Standard 9/13 fig 66
    DATA for: Official rating 69, 5 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions
- Let's Go Hugo (hrs_29748740) | 6yo G | 131lb | OR 62 | draw 1 | jockey Tom Kiely-Marshall | trainer Ollie Pears (14d 0/1) | headgear p | last run 67 days | form 411212 | MARKET 6.2% | 09:00 median 12.00 | Matchbook 18.50
    comment: He has run over today's trip and going before, and he'll carry 131 lb from stall one.
    DATA: model 19.5% | style Prominent (led 5% of runs) | runs in data 12 | last 3: 2 Sep Newcastle Flat 5f Standard 2/9; 10 Sep Lingfield Flat 5f Standard 1/8; 26 Sep Southwell Flat 5f Standard 2/9
    DATA for: Has won at this trip or further; Good recent finishing positions
- Duskaura (hrs_52862740) | 3yo F | 138lb | OR 69 | draw 7 | jockey Charlie Tucker(5) | trainer Tony Carroll (14d 3/49) | headgear - | last run 42 days | form 718652 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 19.00
    comment: The main risk is a 42-day break, plus a fifth and a sixth in the two runs before that, and 138 lb to carry.
    DATA: model 11.1% | style Held up (led 8% of runs) | runs in data 10 | last 3: 28 Aug Sandown Flat 5f Good 6/9; 6 Oct Brighton Flat 5.3f Good To Firm 5/9; 21 Oct Kempton (AW) Flat 6f Standard / Slow 2/11 fig 68
    DATA for: Official rating 69, 5 lb above field average; Has won at this trip or further
    DATA against: Course: hold-up horses have won 0.6× their fair share at 5f here
- Hover On The Wind (hrs_30907968) | 6yo G | 138lb | OR 69 | draw 8 | jockey Alex Jary | trainer Paul Midgley (14d 0/3) | headgear - | last run 78 days | form 117777 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 19.50
    DATA: model 9.0% | style Midfield (led 5% of runs) | runs in data 12 | last 3: 14 Aug Thirsk Flat 5f Good 7/9; 22 Aug Redcar Flat 6f Good 7/11; 15 Sep Redcar Flat 6f Good 7/14
    DATA for: Official rating 69, 5 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions
- Bridget's Baby (hrs_53777136) | 3yo F | 122lb | OR 53 | draw 5 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 3/49) | headgear - | last run 37 days | form -72163 | MARKET 4.5% | 09:00 median 19.00 | Matchbook 22.00
    comment: Last seen finishing third, and a winner three starts back, but a sixth two starts back and a seventh five runs ago show inconsistency.
    DATA: model 8.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 18 Jun Lingfield Flat 5f Good 1/4; 26 Aug Wolverhampton Flat 5.1f Standard 6/6; 26 Oct Southwell (AW) Flat 5f Standard 3/9 fig 59
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average
    DATA against: Best recent form figure 59, 5 lb below field average; Official rating 53, 11 lb below field average

## 1:55 Southwell (AW) | race_id rac_32306246180 | Make The Move To Midnite Handicap Stakes
Flat | Class 5 | 1m6f21y | going Standard | AW | 9 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Sycamore Gap (hrs_38648876) | 6yo G | 134lb | OR 64 | draw 8 | jockey Oliver Stammers | trainer Grant Tuer (14d 0/8) | headgear - | last run 25 days | form 589131 | MARKET 22.2% | 09:00 median 3.75 | Matchbook 4.50 | CHECK (skip line 3.56)
    comment: Sycamore Gap won last time out and a winner three starts back too, with a third two starts back, so his recent form reads well, and 25 days since his last run is no concern.
    DATA: model 20.5% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 22 Oct Southwell (AW) Flat 14f Standard 1/12 fig 60; 29 Oct Southwell (AW) Flat 14f Standard 3/12 fig 55; 7 Nov Southwell (AW) Flat 16.5f Standard 1/10 fig 62
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Cameclose (hrs_56338548) | 3yo G | 118lb | OR 52 | draw 2 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 3/49) | headgear - | last run 25 days | form 992691 | MARKET 13.8% | 09:00 median 6.50 | Matchbook 6.60
    comment: He has run over today's trip and going before, and an official mark of 52 offers some hope.
    DATA: model 5.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 12 Aug Gowran Park Flat 9.5f Good To Firm 6/16; 27 Aug Navan Flat 14f Good 9/18; 7 Nov Southwell (AW) Flat 12f Standard 1/10 fig 52
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 52, 10 lb below field average; Official rating 52, 11 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Fram Castle (hrs_38089177) | 5yo G | 132lb | OR 62 | draw 3 | jockey John Egan | trainer Michael Wigham (14d 0/5) | headgear v | last run 25 days | form 1V2412 | MARKET 13.7% | 09:00 median 6.50 | Matchbook 6.80
    comment: Carrying 132 lb off 25 days' rest, he leaves plenty to prove.
    DATA: model 14.6% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 22 Oct Southwell (AW) Flat 14f Standard 4/12 fig 55; 29 Oct Southwell (AW) Flat 14f Standard 1/12 fig 59; 7 Nov Southwell (AW) Flat 16.5f Standard 2/10 fig 61
    DATA for: Has won at this trip or further; Good recent finishing positions
- That Darn Cantor (hrs_57941982) | 3yo G | 136lb | OR 70 | draw 1 | jockey Rowan Scott | trainer Ed Dunlop (14d 1/7) | headgear - | last run 30 days | form 434214 | MARKET 11.9% | 09:00 median 7.00 | Matchbook 8.40
    comment: That Darn Cantor has been consistent, finishing fourth last time out, a winner two starts back, and a second three starts back, and he has run over today's trip and on this going before.
    DATA: model 19.2% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 25 Sep Newcastle Flat 12.4f Standard 2/12; 12 Oct Kempton Flat 12f Standard To Slow 1/6; 2 Nov Wolverhampton (AW) Flat 14f Standard 4/9 fig 71
    DATA for: Best recent form figure 71, 9 lb above field average; Official rating 70, 7 lb above field average; Last-run finishing speed +3.5% vs that field (finished strongly); Good recent finishing positions
- Off Spin (hrs_44199232) | 4yo G | 133lb | OR 63 | draw 5 | jockey Billy Loughnane | trainer Gay Kelleway (14d 0/6) | headgear t | last run 11 days | form 251513 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.80
    comment: Off Spin booked a third last time out, and a winner two starts back, so this fit gelding (back after 11 days) is in good heart, and he has run over today's trip and going before.
    DATA: model 9.0% | style Held up (led 3% of runs) | runs in data 14 | last 3: 8 Oct Ayr Flat 13.1f Heavy 5/5; 4 Nov Musselburgh Flat 12.5f Soft 1/10 fig 66; 21 Nov Lingfield (AW) Flat 12f Standard 3/12 fig 64
    DATA for: Best recent form figure 66, 4 lb above field average; Last-run finishing speed +2.9% vs that field (finished strongly); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Market House (hrs_33096490) | 6yo G | 133lb | OR 63 | draw 4 | jockey Luke Morris | trainer James Owen (14d 6/47) | headgear tp | last run 16 days | form 236435 | MARKET 10.5% | 09:00 median 6.00 | Matchbook 13.00
    comment: Market House arrives fresh enough after 16 days, having run over today's trip and on this going, and he's been consistent with a third two starts back and a second six starts back.
    DATA: model 9.6% | style Held up (led 4% of runs) | runs in data 14 | last 3: 19 Oct Plumpton Hurdle 20.5f Good 4/7 fig 94; 3 Nov Lingfield Hurdle 19.5f Good 3/9 fig 100; 16 Nov Plumpton Hurdle 20.5f Good To Soft 3/12 fig 95
    DATA for: Last-run finishing speed +4.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Pseudonym (hrs_65549918) | 3yo F | 127lb | OR 61 | draw 6 | jockey Daniel Muscutt | trainer Ollie Sangster (14d 1/20) | headgear - | last run 28 days | form 9676 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.00
    comment: A 28-day break and a yard cold at 1/20 in the last fortnight keep the enthusiasm in check at 127 lb.
    DATA: model 7.0% | style Held up (led 4% of runs) | runs in data 4 | last 3: 29 Aug Goodwood Flat 9.9f Soft 6/8; 3 Oct Southwell Flat 7.1f Standard 7/11; 4 Nov Kempton (AW) Flat 12f Standard / Slow 6/14 fig 60
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Belle of Kt (hrs_57654338) | 5yo M | 134lb | OR 64 | draw 9 | jockey Millie Wonnacott(5) | trainer J. S. Moore (14d 0/12) | headgear - | last run 27 days | form 113084 | MARKET 5.5% | 09:00 median 17.00 | Matchbook 16.50
    comment: Belle of Kt arrives off a fourth last time out, with a pair of wins five and six starts back, but she has been unplaced or beaten in her last three, so the form has cooled. She has run over today's trip and going, and 134 lb looks a fair burden off 64.
    DATA: model 3.6% | style Held up (led 4% of runs) | runs in data 17 | last 3: 13 Sep Bath Flat 14f Good To Soft 10/12; 29 Sep Bath Flat 13.1f Good To Firm 8/13; 5 Nov Chelmsford (AW) Flat 16f Standard 4/6 fig 61
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- King Kernow (hrs_43002533) | 4yo G | 135lb | OR 65 | draw 7 | jockey Finley Marsh | trainer J. S. Moore (14d 0/12) | headgear p | last run 14 days | form /222-8 | MARKET 4.8% | 09:00 median 19.00 | Matchbook 19.00
    comment: King Kernow went second in three straight starts before an eighth last time out, and he's back quickly after 14 days with experience of today's trip and going.
    DATA: model 11.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 12f Standard / Slow 8/13 fig 60
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on

## 2:30 Southwell (AW) | race_id rac_32306248117 | All-Weather Championship Is Back Handicap Stakes
Flat | Class 5 | 1m14y | going Standard | AW | 14 runners | rating band 0-70 | age 3yo+
DATA pace: Even - Two likely leaders (Danehill Star, Station Bar). A fair, even gallop is most likely.
- Poppeye (hrs_63323736) | 4yo G | 135lb | OR 67 | draw 14 | jockey Oliver Stammers | trainer Grant Tuer (14d 0/8) | headgear - | last run 43 days | form 474251 | MARKET 20.8% | 09:00 median 4.00 | Matchbook 4.20 | CHECK (skip line 3.80)
    comment: Won last time out and has a second three starts back, so this gelding arrives in form, and he has run over today's trip and on this going before.
    DATA: model 13.0% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 20 Jun Redcar Flat 8f Good 2/12; 22 Aug Redcar Flat 10f Good 5/9; 20 Oct Newcastle (AW) Flat 8f Standard 1/12 fig 67
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Mini Mac (hrs_45193456) | 4yo G | 136lb | OR 68 | draw 4 | jockey Marco Ghiani | trainer James Owen (14d 6/47) | headgear b | last run 29 days | form 204111 | MARKET 19.5% | 09:00 median 3.75 | Matchbook 5.00
    comment: Mini Mac arrives in cracking heart, having won last time out and two starts back, plus a third win three starts back, and he has run over today's trip and going.
    DATA: model 24.1% | style Held up (led 4% of runs) | runs in data 11 | last 3: 27 Oct Wolverhampton (AW) Flat 7f Standard 1/9 fig 52; 29 Oct Southwell (AW) Flat 7f Standard 1/13 fig 57; 3 Nov Wolverhampton (AW) Flat 7f Standard 1/10 fig 54
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 57, 8 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Hitched (hrs_32780041) | 6yo G | 141lb | OR 68 | draw 12 | jockey Luke Morris | trainer David Simcock (14d 3/15) | headgear h | last run 9 days | form 668841 | MARKET 13.4% | 09:00 median 5.50 | Matchbook 7.20
    comment: Hitched won last time out just nine days ago, so he arrives fit and in form, and he has run over today's trip and on the going before. A fourth two starts back backs that up, though earlier runs were modest, and he carries 141 lb from draw 12.
    DATA: model 9.9% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 5 Nov Chelmsford (AW) Flat 7.5f Standard 8/11 fig 64; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 4/11 fig 67; 23 Nov Wolverhampton (AW) Flat 8.5f Standard 1/10 fig 75
    DATA for: Best recent form figure 75, 10 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Trainer 20% wins (3/15), last 14 days; Has won at this trip or further
    DATA against: Carries 7 lb more than average
- Danehill Star (hrs_36454103) | 5yo G | 138lb | OR 70 | draw 5 | jockey Billy Loughnane | trainer Tony Carroll (14d 3/49) | headgear b | last run 16 days | form 511324 | MARKET 10.7% | 09:00 median 7.50 | Matchbook 8.60
    comment: Fit after 16 days off, Danehill Star was fourth last time out, with a second two starts back and a third three starts back, and he has run over today's trip and going before.
    DATA: model 10.4% | style Leader (led 43% of runs) | runs in data 18 | last 3: 28 Sep Brighton Flat 8f Good To Firm 3/10; 20 Oct Newcastle (AW) Flat 8f Standard 2/12 fig 70; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 4/12 fig 66
    DATA for: Best recent form figure 70, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
- Signcastle City (hrs_29227275) | 6yo G | 136lb | OR 68 | draw 11 | jockey Ben Pollard(7) | trainer Richard Hannon (14d 3/24) | headgear - | last run 27 days | form 434453 | MARKET 8.8% | 09:00 median 9.00 | Matchbook 11.00
    comment: Signcastle City is consistent, finishing third last time out and a fourth four starts back, and he has run over today's trip and going before.
    DATA: model 9.1% | style Held up (led 5% of runs) | runs in data 17 | last 3: 2 Oct Ascot Flat 7f Good To Firm 4/18; 19 Oct Bath Flat 8f Good To Soft 5/9 fig 67; 5 Nov Southwell (AW) Flat 8f Standard 3/12 fig 67
- Midsummer Storm (hrs_55484660) | 3yo G | 136lb | OR 69 | draw 13 | jockey Alistair Rawlinson | trainer Kevin & Lauren Frost (14d 0/12) | headgear - | last run 27 days | form 346742 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 17.50
    comment: Midsummer Storm arrives in decent heart after a second last time out, and he has run over today's trip and going before, but he is winless in his last six and a fourth two starts back is the best of the rest.
    DATA: model 5.8% | style Held up (led 4% of runs) | runs in data 7 | last 3: 1 Aug Hamilton Flat 8.3f Good 7/10; 17 Oct Southwell (AW) Flat 7f Standard 4/9 fig 71; 5 Nov Southwell (AW) Flat 8f Standard 2/12 fig 69
    DATA for: Best recent form figure 71, 6 lb above field average
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Mount King (hrs_30330090) | 6yo G | 131lb | OR 63 | draw 10 | jockey Sean Kirrane | trainer Tim Easterby (14d 3/15) | headgear tb | last run 11 days | form 659233 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 19.00
    comment: Mount King arrives fresh from an 11-day break with a third last time out, a third two starts back and a second three starts back, and he has run over today's trip and going.
    DATA: model 5.2% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 5 Oct Pontefract Flat 8f Good 2/13; 29 Oct Southwell (AW) Flat 8f Standard 3/13 fig 62; 21 Nov Newcastle (AW) Flat 8f Standard 3/13 fig 61
    DATA for: Trainer 20% wins (3/15), last 14 days; Has won at this trip or further; Good recent finishing positions
- Station Bar (hrs_55764464) | 3yo G | 127lb | OR 60 | draw 8 | jockey Charles Bishop | trainer Eve Johnson Houghton (14d 1/6) | headgear - | last run 56 days | form 154648 | MARKET 4.6% | 09:00 median 15.00 | Matchbook 23.00
    comment: Station Bar is hard to fancy after an eighth last time out and a 56-day break, with just one win in his last six starts, a first-placed finish six starts back.
    DATA: model 2.7% | style Leader (led 38% of runs) | runs in data 9 | last 3: 1 Sep Brighton Flat 7f Good 6/6; 15 Sep Wolverhampton Flat 7.2f Standard 4/7; 7 Oct Kempton Flat 7f Standard To Slow 8/14
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Official rating 60, 6 lb below field average
- Shaw Park (hrs_33165104) | 7yo G | 131lb | OR 63 | draw 6 | jockey Christian Howarth(3) | trainer Scott Dixon (14d 1/24) | headgear p | last run 30 days | form 532348 | MARKET 3.9% | 09:00 median 19.00 | Matchbook 26.00
    DATA: model 6.4% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 17 Oct Southwell (AW) Flat 7f Standard 3/9 fig 64; 24 Oct Southwell (AW) Flat 7f Standard 4/14 fig 66; 2 Nov Chelmsford (AW) Flat 7f Standard 8/13 fig 57
    DATA against: Aged 7, older than most of this field
- Reader (hrs_49143703) | 3yo F | 136lb | OR 69 | draw 2 | jockey John Egan | trainer Adam Kirby (14d 1/10) | headgear p | last run 48 days | form -33452 | MARKET 2.5% | 09:00 median 21.00 | Matchbook 70.00
    comment: Reader arrives off a second last time out and has finished in the first three in three of her last five, yet she's winless in that spell and has a 48-day break to account for.
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 1 Sep Lingfield Flat 7f Standard 4/6; 14 Sep Thirsk Flat 8f Good 5/9; 15 Oct Brighton Flat 8f Good 2/14 fig 75
    DATA for: Best recent form figure 75, 10 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Last-run finishing speed +2.7% vs that field (finished strongly)
- Greatbritishdream (hrs_56188881) | 4yo G | 136lb | OR 68 | draw 1 | jockey Kieren Fox | trainer Charlie Pike (14d 0/8) | headgear - | last run 240 days | form 049-9 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 55.00
    comment: Greatbritishdream was a ninth last time out and again two starts back, with a fourth three starts back his best recent effort, and he returns after 240 days off.
    DATA: model 1.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 6 Apr Kempton Flat 8f Standard To Slow 9/9
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -3.1% vs that field (faded); Returns from a 240-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Supreme Lillia (hrs_58931201) | 3yo F | 124lb | OR 57 | draw 3 | jockey Rowan Scott | trainer Gemma Tutty (14d 2/8) | headgear - | last run 33 days | form 3-6587 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 95.00
    comment: Supreme Lillia is winless in her last five, with a seventh last time out and an eighth before that, so she is hard to fancy.
    DATA: model 1.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 10 Apr Thirsk Flat 8f Good 5/6; 12 Oct Newcastle Flat 6f Standard 8/11; 30 Oct Newcastle (AW) Flat 7f Standard 7/10 fig 51
    DATA for: Trainer 25% wins (2/8), last 14 days; Carries 10 lb less than average
    DATA against: Best recent form figure 51, 14 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 57, 9 lb below field average
- Banner Beauty (hrs_45824485) | 4yo F | 134lb | OR 66 | draw 9 | jockey William Carson | trainer Tony Carroll (14d 3/49) | headgear - | last run 12 days | form 96-000 | MARKET 1.0% | 09:00 median 51.00 | Matchbook 170.00
    comment: The risk is a poor recent record, with nothing better than a sixth four starts back.
    DATA: model 2.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 26 Jun Curragh Flat 8f Good 18/20; 8 Aug Wexford Hurdle 16.9f Good PU/11; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 10/11 fig 53
    DATA against: Best recent form figure 53, 12 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Poor recent finishing positions
- La Mariposa (hrs_59246852) | 3yo F | 129lb | OR 62 | draw 7 | jockey Finley Marsh | trainer P. Charalambous & J. Clutterbuck (14d 0/0) | headgear p (1st time) | last run 102 days | form 58247 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 210.00
    comment: La Mariposa is winless in her last five and was only seventh last time out, returning after 102 days off, which makes her hard to fancy. In her favour, she has run over today's trip and was second three starts back, though 129 lb is a hefty burden.
    DATA: model 1.1% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 17 Jul Newmarket Flat 8f Good To Firm 2/6; 31 Jul Newmarket Flat 10f Good To Firm 4/4; 22 Aug Newmarket Flat 8f Good 7/7
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -14.6% vs that field (faded); Returns from a 102-day break

## 3:00 Southwell (AW) | race_id rac_32306250054 | AWC Finals Day At Newcastle 26th March Handicap Stakes
Flat | Class 4 | 1m14y | going Standard | AW | 10 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Toastmaster (hrs_50434762) | 3yo G | 136lb | OR 79 | draw 2 | jockey Billy Loughnane | trainer Michael Herrington (14d 2/2) | headgear - | last run 37 days | form 315391 | MARKET 27.3% | 09:00 median 3.25 | Matchbook 3.35 | CHECK (skip line 3.09)
    comment: Toastmaster won last time out and has two wins in his last six starts, with a third six starts back too, though a ninth two starts back shows his inconsistency.
    DATA: model 18.5% | style Held up (led 3% of runs) | runs in data 10 | last 3: 25 Jul York Flat 7f Good To Firm 3/12; 15 Sep Yarmouth Flat 7f Good To Soft 9/9; 26 Oct Southwell (AW) Flat 8f Standard 1/9 fig 84
    DATA for: Best recent form figure 84, 7 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +5.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Cogitate (hrs_36022721) | 5yo G | 137lb | OR 79 | draw 8 | jockey Charles Bishop | trainer Eve Johnson Houghton (14d 1/6) | headgear - | last run 28 days | form 354445 | MARKET 16.1% | 09:00 median 5.50 | Matchbook 5.70
    comment: The main risk is that he is yet to win in his last six starts.
    DATA: model 9.9% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 12 Aug Kempton Flat 7f Standard To Slow 4/11; 27 Sep Epsom Downs Flat 10.1f Good 4/5; 4 Nov Nottingham Flat 8.5f Soft 5/14 fig 81
    DATA for: Best recent form figure 81, 4 lb above field average
- Benacre (hrs_30357768) | 6yo G | 137lb | OR 79 | draw 3 | jockey Oliver Stammers | trainer Charlie Johnston (14d 0/17) | headgear v | last run 27 days | form 054591 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 6.20
    comment: Won last time out, which is a boost, but that came after a ninth two starts back and a string of mid-pack finishes, so consistency is a question. He has run over today's trip and going, and 27 days' rest suits; 137 lb from stall three is a fair test off 79.
    DATA: model 11.3% | style Prominent (led 23% of runs) | runs in data 14 | last 3: 20 Jul Ayr Flat 8f Good To Firm 5/9; 5 Sep Newcastle Flat 7.1f Standard 9/9; 5 Nov Southwell (AW) Flat 8f Standard 1/12 fig 77
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 17 runs, last 14 days
- Tolstoy (hrs_24948525) | 7yo G | 131lb | OR 73 | draw 4 | jockey Rowan Scott | trainer Brian Ellison (14d 0/11) | headgear h | last run 28 days | form 017333 | MARKET 9.0% | 09:00 median 10.00 | Matchbook 10.00
    comment: Tolstoy arrives in consistent form, third last time out, third two starts back and third three starts back, and he has run over today's trip and on this going before.
    DATA: model 14.5% | style Held up (led 4% of runs) | runs in data 10 | last 3: 9 Oct York Flat 7f Good To Soft 3/20; 24 Oct Doncaster Flat 7f Heavy 3/12 fig 81; 4 Nov Musselburgh Flat 8f Soft 3/10 fig 77
    DATA for: Best recent form figure 81, 4 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Hale End (hrs_29987811) | 6yo G | 137lb | OR 79 | draw 6 | jockey Sean Kirrane | trainer Michael Dods (14d 2/11) | headgear p | last run 15 days | form 427034 | MARKET 6.7% | 09:00 median 13.00 | Matchbook 14.00
    comment: Hale End is a fit gelding, fourth last time out and third two starts back, just 15 days ago, and he has run over today's trip and going before.
    DATA: model 10.6% | style Held up (led 3% of runs) | runs in data 14 | last 3: 10 Oct York Flat 7.9f Soft 11/20; 26 Oct Redcar Flat 8f Heavy 3/10 fig 84; 17 Nov Southwell (AW) Flat 8f Standard 4/13 fig 82
    DATA for: Best recent form figure 84, 7 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Last-run finishing speed +4.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Studious (hrs_41130082) | 4yo G | 132lb | OR 74 | draw 1 | jockey Rob Hornby | trainer Mark Loughnane (14d 2/25) | headgear - | last run 37 days | form 315007 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 16.50
    comment: Studious was seventh last time out and unplaced in the two runs before that, though he won five starts back and returns after 37 days, having run over today's trip and going before.
    DATA: model 2.6% | style Unknown | runs in data 9 | last 3: 7 Sep Wolverhampton Flat 8.6f Standard 11/12; 30 Sep Kempton Flat 8f Standard To Slow 10/13; 26 Oct Kempton (AW) Flat 8f Standard / Slow 7/13 fig 73
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Kitaro Kich (hrs_32061260) | 6yo G | 131lb | OR 73 | draw 9 | jockey Callum Shepherd | trainer George Baker (14d 0/7) | headgear t | last run 28 days | form 478734 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.50
    comment: Kitaro Kich is winless in his last six, though a fourth last time out and a third two starts back show some recent improvement after a run of sevenths and eighths. He has run over today's trip and going, but carrying 131 lb from stall nine, he's hard to fancy.
    DATA: model 12.3% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 30 Sep Kempton Flat 8f Standard To Slow 7/13; 14 Oct Kempton (AW) Flat 8f Standard / Slow 3/9 fig 75; 4 Nov Kempton (AW) Flat 7f Standard / Slow 4/11 fig 76
- Mwafaq (hrs_45475640) | 4yo G | 129lb | OR 71 | draw 10 | jockey Warren Fentiman(3) | trainer Richard & Peter Fahey (14d 0/12) | headgear p | last run 33 days | form 125794 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 20.00
    comment: Mwafaq was fourth last time out but has finished a ninth, a seventh and a fifth in the three runs before that, and his last win came six starts back.
    DATA: model 7.3% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 3 Sep Newcastle Flat 10.2f Standard 7/9; 5 Oct Pontefract Flat 8f Good 9/13; 30 Oct Newcastle (AW) Flat 8f Standard 4/10 fig 67
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 67, 10 lb below field average; Trainer 0 wins from 12 runs, last 14 days
- Foothold (hrs_49143885) | 3yo G | 128lb | OR 71 | draw 7 | jockey William Carson | trainer Adam Kirby (14d 1/10) | headgear h | last run 203 days | form 225451 | MARKET 4.2% | 09:00 median 13.00 | Matchbook 42.00
    comment: Foothold won last time out, but that came 203 days ago, and he was only fifth and fourth in the runs before it.
    DATA: model 7.9% | style Held up (led 4% of runs) | runs in data 6 | last 3: 17 Apr Bath Flat 8f Good To Soft 4/11; 1 May Goodwood Flat 9.9f Good 5/7; 13 May Bath Flat 8f Firm 1/5
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further; Carries 5 lb less than average
    DATA against: Returns from a 203-day break; Pace: steady gallop likely, hard to come from off the pace
- Oratorical (hrs_54613713) | 3yo G | 136lb | OR 79 | draw 11 | jockey Laura Pearson | trainer David Loughnane (14d 4/17) | headgear - | last run 34 days | form 1-8608 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 36.00
    comment: Carrying 136 lb from stall 11 after 34 days off, he needs a clear step up.
    DATA: model 5.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 7 May Chester Flat 12.3f Good 6/8; 30 Aug Beverley Flat 9.9f Heavy 10/10; 29 Oct Bath Flat 10f Soft 8/12 fig 67
    DATA for: Trainer 24% wins (4/17), last 14 days
    DATA against: Best recent form figure 67, 10 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Last-run finishing speed -2.3% vs that field (faded); Poor recent finishing positions

## 3:30 Southwell (AW) | race_id rac_32306251991 | AWC Season 14 Has Begun Nursery Handicap Stakes
Flat | Class 5 | 1m14y | going Standard | AW | 7 runners | rating band 0-75 | age 2yo
DATA pace: Lone leader - Kigali is the only habitual front-runner and may be allowed an easy lead.
- Kaito (hrs_65101897) | 2yo G | 133lb | OR 73 | draw 7 | jockey Billy Loughnane | trainer George Boughey (14d 7/30) | headgear - | last run 34 days | form 747611 | MARKET 33.2% | 09:00 median 2.63 | Matchbook 2.86
    comment: Kaito arrives a course-free two-time winner, having won last time out and again two starts back, and he has run over today's trip and going before. The main risk is a 34-day break, with 133 lb to carry from draw 7.
    DATA: model 24.8% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 8 Oct Southwell Flat 8.1f Standard 6/12; 19 Oct Bath Flat 8f Good To Soft 1/13 fig 75; 29 Oct Bath Flat 8f Soft 1/7 fig 74
    DATA for: Trainer 23% wins (7/30), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Mino (hrs_66432233) | 2yo G | 131lb | OR 71 | draw 2 | jockey Marco Ghiani | trainer Marco Botti (14d 3/14) | headgear t (1st time) | last run 98 days | form 6520 | MARKET 14.8% | 09:00 median 6.10 | Matchbook 6.40
    comment: The main risk is a 98-day break, with his latest outing unplaced and him yet to win in recent starts.
    DATA: model 6.5% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 23 Jul Doncaster Flat 7f Good To Firm 5/9; 14 Aug Yarmouth Flat 7f Good To Firm 2/6; 26 Aug Newbury Flat 7f Good To Firm 12/14
    DATA for: Trainer 21% wins (3/14), last 14 days; First-time headgear
    DATA against: Returns from a 98-day break
- Arlecchino's Moon (hrs_65974559) | 2yo C | 127lb | OR 67 | draw 4 | jockey Clifford Lee | trainer Mark Usher (14d 2/11) | headgear - | last run 14 days | form 895102 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.60
    comment: Arlecchino's Moon was second last time out, 14 days ago, and has run over today's trip and going, but he was unplaced two starts back and has only one win in his last six, so he's hard to fancy.
    DATA: model 6.8% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 8 Oct Southwell Flat 8.1f Standard 1/12; 31 Oct Newmarket Flat 9f Good To Soft 10/10 fig 40; 18 Nov Kempton (AW) Flat 8f Standard / Slow 2/11 fig 69
    DATA for: Has won at this trip or further; Good recent finishing positions
- Bella Lucia (hrs_64294944) | 2yo F | 131lb | OR 71 | draw 6 | jockey Conor Whiteley(5) | trainer Gemma Tutty (14d 2/8) | headgear - | last run 26 days | form 631261 | MARKET 13.0% | 09:00 median 6.50 | Matchbook 7.60
    DATA: model 13.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 30 Aug Beverley Flat 7.3f Heavy 2/9; 19 Oct Pontefract Flat 8f Soft 6/11 fig 59; 6 Nov Newcastle (AW) Flat 8f Standard 1/5 fig 69
    DATA for: Trainer 25% wins (2/8), last 14 days; Last-run finishing speed +3.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Boy Basilica (hrs_17393467161) | 2yo C | 135lb | OR 75 | draw 3 | jockey Finley Marsh | trainer Richard Hughes (14d 1/13) | headgear - | last run 13 days | form 613 | MARKET 10.8% | 09:00 median 8.50 | Matchbook 8.80
    comment: Boy Basilica was third last time out, and a winner two starts back, so he arrives fit after just 13 days and has run over today's trip and going before.
    DATA: model 29.0% | style Held up (led 8% of runs) | runs in data 3 | last 3: 12 Oct Kempton Flat 7f Standard To Slow 6/11; 27 Oct Wolverhampton (AW) Flat 8.5f Standard 1/12 fig 56; 19 Nov Lingfield (AW) Flat 7f Standard 3/8 fig 72
    DATA for: Has won at this trip or further; Good recent finishing positions
- Kigali (hrs_65610405) | 2yo G | 127lb | OR 67 | draw 8 | jockey Daniel Muscutt | trainer Ollie Sangster (14d 1/20) | headgear - | last run 27 days | form 799224 | MARKET 7.9% | 09:00 median 11.75 | Matchbook 12.00
    comment: Kigali arrives in decent shape, a fourth last time out after a second two starts back and another second three starts back, and he has run over today's trip and going before. A 27-day break is no concern, though the yard's 1/20 recent record is a reservation.
    DATA: model 9.8% | style Prominent (led 43% of runs) | runs in data 7 | last 3: 15 Sep Yarmouth Flat 7f Good To Soft 2/8; 5 Oct Pontefract Flat 6f Good 2/9; 5 Nov Chelmsford (AW) Flat 7f Standard 4/11 fig 75
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Last-run finishing speed +3.8% vs that field (finished strongly); Good recent finishing positions
- Princess Lottie (hrs_65774989) | 2yo F | 133lb | OR 73 | draw 1 | jockey Hector Crouch | trainer Philip McBride (14d 0/3) | headgear - | last run 32 days | form 54246 | MARKET 7.2% | 09:00 median 9.50 | Matchbook 17.50
    comment: Winless in her last five, Princess Lottie has been consistent without quite getting there, with a second three starts back her best effort, though she was sixth last time out after 32 days off.
    DATA: model 9.3% | style Held up (led 3% of runs) | runs in data 5 | last 3: 4 Sep Haydock Flat 8f Heavy 2/4; 1 Oct Nottingham Flat 8.3f Good 4/7; 31 Oct Newmarket Flat 9f Good To Soft 6/10 fig 73

## 4:00 Southwell (AW) | race_id rac_32306618084 | AW Trials Day - Lingfield 2nd Jan 2027 Handicap Stakes (Div I)
Flat | Class 6 | 7f15y | going Standard | AW | 12 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - Tomorrow Day is the only habitual front-runner and may be allowed an easy lead.
- Tomorrow Day (hrs_36137451) | 5yo G | 133lb | OR 53 | draw 6 | jockey Billy Loughnane | trainer Mark Usher (14d 2/11) | headgear tv | last run 7 days | form 221341 | MARKET 31.8% | 09:00 median 2.62 | Matchbook 2.76
    comment: Won last time out and has finished in the first four in each of his last six, so Tomorrow Day arrives in cracking nick, back within a week and having run over today's trip and going.
    DATA: model 19.0% | style Leader (led 43% of runs) | runs in data 6 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 3/11 fig 54; 23 Nov Newcastle (AW) Flat 6f Standard 4/13 fig 53; 25 Nov Newcastle (AW) Flat 7f Standard 1/10 fig 62
    DATA for: Best recent form figure 62, 15 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Diligent Henry (hrs_36207647) | 5yo G | 126lb | OR 45 | draw 8 | jockey Oliver Carmichael(5) | trainer Gemma Tutty (14d 2/8) | headgear b | last run 1 days | form 567121 | MARKET 27.0% | 09:00 median 3.00 | Matchbook 3.35
    comment: Diligent Henry arrives in fine heart, a winner last time out, a second two starts back and a winner three starts back, and he has run over today's trip and going before.
    DATA: model 13.5% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 24 Nov Wolverhampton (AW) Flat 6f Standard 1/13 fig 58; 25 Nov Newcastle (AW) Flat 7f Standard 2/10 fig 51; 1 Dec Wolverhampton (AW) Flat 7f Standard 1/9 fig 49
    DATA for: Best recent form figure 58, 11 lb above field average; Recent figures 13 lb above its current mark (looks well handicapped); Trainer 25% wins (2/8), last 14 days; Has won at this trip or further; Good recent finishing positions
- Travis (hrs_39848648) | 5yo G | 135lb | OR 55 | draw 11 | jockey Sean Kirrane | trainer Geoffrey Harker (14d 1/2) | headgear p | last run 25 days | form 300604 | MARKET 13.4% | 09:00 median 5.50 | Matchbook 7.40
    comment: Travis comes here fresh from a fourth last time out, 25 days ago, and has run over today's trip and going before.
    DATA: model 10.7% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 25 Sep Newcastle Flat 8f Standard 6/11; 16 Oct Redcar Flat 7f Good 13/18 fig 44; 7 Nov Southwell (AW) Flat 7f Standard 4/12 fig 57
    DATA for: Best recent form figure 57, 10 lb above field average; Official rating 55, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average
- Bad Habits (hrs_45791935) | 4yo G | 139lb | OR 54 | draw 1 | jockey James Sullivan | trainer Ruth Carr (14d 3/15) | headgear b | last run 6 days | form 913601 | MARKET 8.3% | 09:00 median 9.00 | Matchbook 12.00
    comment: Bad Habits won last time out just six days ago and also scored five starts back, so he arrives fresh and in form, having run over today's trip and going before.
    DATA: model 9.6% | style Held up (led 5% of runs) | runs in data 15 | last 3: 24 Sep Southwell Flat 7.1f Standard 6/9; 29 Oct Southwell (AW) Flat 7f Standard 10/13 fig 45; 26 Nov Chelmsford (AW) Flat 7f Standard 1/12 fig 70
    DATA for: Best recent form figure 70, 23 lb above field average; Recent figures 16 lb above its current mark (looks well handicapped); Official rating 54, 5 lb above field average; Trainer 20% wins (3/15), last 14 days; Has won at this trip or further
    DATA against: Carries 9 lb more than average
- Shaws Phoenix (hrs_34473579) | 5yo M | 128lb | OR 48 | draw 7 | jockey Molly Gunn(5) | trainer Tony Carroll (14d 3/49) | headgear - | last run 35 days | form 8-9073 | MARKET 3.8% | 09:00 median 13.00 | Matchbook 46.00
    comment: Shaws Phoenix bounced back with a third last time out after a seventh two starts back, and she has run over today's trip and going, but she is yet to win in her last five and returns after 35 days off.
    DATA: model 4.1% | style Held up (led 5% of runs) | runs in data 4 | last 3: 2 Jun Wolverhampton Flat 9.5f Standard 11/11; 2 Jul Yarmouth Flat 8f Good To Firm 7/7; 28 Oct Kempton (AW) Flat 6f Standard / Slow 3/11 fig 48
- Homer Stokes (hrs_25121250) | 8yo G | 131lb | OR 51 | draw 2 | jockey William Pyle | trainer David & Nicola Barron (14d 0/3) | headgear - | last run 267 days | form 982213 | MARKET 3.5% | 09:00 median 15.00 | Matchbook 44.00
    comment: Homer Stokes arrives with a third last time out, a winner two starts back and a pair of seconds before that, and he has run over today's trip and going, but 267 days off is a big gap and 131 lb from stall two is a notable burden.
    DATA: model 19.8% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 24 Feb Southwell Flat 7.1f Standard 2/8; 4 Mar Southwell Flat 8.1f Standard 1/7; 10 Mar Southwell Flat 7.1f Standard 3/12
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 267-day break; Aged 8, older than most of this field
- She's A Goldigger (hrs_51273369) | 4yo F | 126lb | OR 45 | draw 10 | jockey Rowan Scott | trainer Mark Walford (14d 1/15) | headgear p (1st time) | last run 7 days | form 307865 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 28.00
    comment: She's A Goldigger is hard to fancy, winless in her last six with a fifth last time out and a sixth, eighth and seventh before that, though she has run over today's trip and going and is back quickly after seven days.
    DATA: model 3.9% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 16 Sep Beverley Flat 8.5f Good 8/10; 29 Oct Southwell (AW) Flat 7f Standard 6/13 fig 43; 25 Nov Newcastle (AW) Flat 7f Standard 5/10 fig 42
    DATA for: First-time headgear
    DATA against: Best recent form figure 43, 4 lb below field average
- Esplanade (hrs_66655498) | 3yo F | 130lb | OR 50 | draw 9 | jockey Rob Hornby | trainer Charles Hills (14d 0/3) | headgear - | last run 37 days | form 06599 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 48.00
    comment: Esplanade has finished ninth in each of her last two starts and is yet to win in her last five, though she has run over today's trip and going before and returns after 37 days off.
    DATA: model 3.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 28 Aug Ffos Las Flat 8f Good To Soft 5/5; 15 Sep Wolverhampton Flat 8.6f Standard 9/12; 26 Oct Kempton (AW) Flat 6f Standard / Slow 9/12 fig 34
    DATA against: Best recent form figure 34, 13 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights)
- El Ghuwah (hrs_66399557) | 3yo G | 130lb | OR 50 | draw 13 | jockey Alex Jary(3) | trainer Joey Ramsden (14d 0/7) | headgear v (1st time) | last run 36 days | form 53409 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 65.00
    comment: El Ghuwah is winless in his last five and was beaten into ninth last time out, after an unplaced effort before that, so he is hard to fancy.
    DATA: model 7.2% | style Held up (led 4% of runs) | runs in data 5 | last 3: 16 Aug Southwell Flat 6.1f Standard 4/9; 17 Sep Southwell Flat 5f Standard 10/12; 27 Oct Wolverhampton (AW) Flat 6f Standard 9/12 fig 43
    DATA for: First-time headgear
    DATA against: Best recent form figure 43, 4 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Phidias Ovation (hrs_57654121) | 4yo G | 126lb | OR 45 | draw 5 | jockey Darragh Keenan | trainer David Flood (14d 0/6) | headgear t (1st time) | last run 97 days | form -07000 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 65.00
    comment: The risk is plain: he is winless in his last five and unplaced last time out, returning after 97 days off.
    DATA: model 0.8% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 12 Jun Fairyhouse Flat 12f Good 16/17; 18 Aug Roscommon Flat 10.4f Good To Yielding 10/10; 27 Aug Navan Flat 14f Good 22/22
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -11.3% vs that field (faded); Poor recent finishing positions; Returns from a 97-day break
- Mariselle (hrs_65774926) | 3yo F | 126lb | OR 43 | draw 12 | jockey Charles Bishop | trainer Adam Kirby (14d 1/10) | headgear - | last run 6 days | form 959776 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 120.00
    comment: Winless in her last six, Mariselle has finished sixth, seventh, seventh, ninth, fifth and ninth, and she's back quickly after six days off.
    DATA: model 4.3% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 15 Oct Southwell (AW) Flat 7f Standard 7/13 fig 41; 26 Oct Southwell (AW) Flat 7f Standard 7/11 fig 37; 26 Nov Chelmsford (AW) Flat 6f Standard 6/11 fig 34
    DATA against: Best recent form figure 41, 6 lb below field average; Official rating 43, 6 lb below field average; Poor recent finishing positions
- Thank The Lord (hrs_25312637) | 7yo G | 126lb | OR 46 | draw 4 | jockey Kieren Fox | trainer Stephen Hanlon (14d 0/9) | headgear p | last run 7 days | form 609090 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 190.00
    comment: He has at least run over today's trip and going before, and sits on a lowly mark of 46 from stall four.
    DATA: model 3.2% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 24 Apr Doncaster Flat 5f Good To Firm 14/14; 7 Aug Thirsk Flat 6f Good 9/9; 25 Nov Newcastle (AW) Flat 5f Standard 13/14 fig 17
    DATA against: Best recent form figure 17, 30 lb below field average; Recent figures 29 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days; Poor recent finishing positions

## 4:30 Southwell (AW) | race_id rac_32306253928 | AW Trials Day - Lingfield 2nd Jan 2027 Handicap Stakes (Div II)
Flat | Class 6 | 7f15y | going Standard | AW | 12 runners | rating band 0-55 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mehmar (hrs_30208255) | 6yo G | 130lb | OR 50 | draw 10 | jockey Hector Crouch | trainer Jack Jones (14d 0/7) | headgear - | last run 6 days | form 740223 | MARKET 27.3% | 09:00 median 3.00 | Matchbook 3.30 | CHECK (skip line 2.85)
    comment: Mehmar has been in the frame in each of his last three, a third last time out and a second two starts back, and he returns after just six days, so he should be race-fit. He has run over today's trip and going before, though he is yet to win in recent starts.
    DATA: model 18.1% | style Prominent (led 3% of runs) | runs in data 13 | last 3: 24 Oct Southwell (AW) Flat 6f Standard 2/11 fig 58; 24 Nov Wolverhampton (AW) Flat 6f Standard 2/13 fig 60; 26 Nov Chelmsford (AW) Flat 6f Standard 3/11 fig 54
    DATA for: Best recent form figure 60, 12 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Good recent finishing positions
- Little Roy (hrs_64072988) | 3yo G | 126lb | OR 44 | draw 11 | jockey Billy Loughnane | trainer Hugo Palmer (14d 1/7) | headgear - | last run 101 days | form 6093 | MARKET 26.3% | 09:00 median 3.25 | Matchbook 3.35
    comment: A third last time out is the one positive, and he has run over today's trip before.
    DATA: model 2.7% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 3 Jun Curragh Flat 6.3f Yielding 13/18; 14 Jun Cork Flat 5f Good 9/13; 23 Aug Naas Flat 5f Good 3/19
    DATA against: Returns from a 101-day break
- Mister Sky Blue (hrs_43605611) | 4yo G | 126lb | OR 45 | draw 9 | jockey Laura Coughlan(3) | trainer Gemma Tutty (14d 2/8) | headgear - | last run 1 days | form 444433 | MARKET 10.5% | 09:00 median 8.00 | Matchbook 8.60
    comment: Mister Sky Blue arrives consistent, with a third last time out and another third two starts back, and he has run over today's trip and on the going before.
    DATA: model 11.8% | style Prominent (led 4% of runs) | runs in data 14 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 4/12 fig 58; 25 Nov Newcastle (AW) Flat 7f Standard 3/12 fig 46; 1 Dec Wolverhampton (AW) Flat 7f Standard 3/9 fig 42
    DATA for: Best recent form figure 58, 10 lb above field average; Recent figures 13 lb above its current mark (looks well handicapped); Trainer 25% wins (2/8), last 14 days; Good recent finishing positions
- Searchingtheblues (hrs_42803859) | 4yo F | 135lb | OR 55 | draw 8 | jockey Rob Hornby | trainer Mark Usher (14d 2/11) | headgear p | last run 36 days | form 024960 | MARKET 6.6% | 09:00 median 11.00 | Matchbook 15.50
    comment: The main risk is a slide of late: unplaced last time out, then a sixth, two starts back, after 36 days off.
    DATA: model 9.5% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 23 Sep Kempton Flat 7f Standard To Slow 9/13; 6 Oct Leicester Flat 7f Good To Firm 6/10; 27 Oct Wolverhampton (AW) Flat 7f Standard 10/11 fig 43
    DATA for: Official rating 55, 6 lb above field average
    DATA against: Best recent form figure 43, 5 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average
- Ardaddy (hrs_41189645) | 4yo G | 128lb | OR 48 | draw 1 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 2/26) | headgear - | last run 11 days | form 657306 | MARKET 6.1% | 09:00 median 11.00 | Matchbook 18.50
    comment: Ardaddy is yet to win in his last six starts, though a third three starts back shows he can get involved, and he has run over today's trip and going before after a quick 11-day turnaround.
    DATA: model 9.2% | style Prominent (led 4% of runs) | runs in data 12 | last 3: 11 Apr Southwell Flat 7.1f Standard 3/9; 29 Oct Southwell (AW) Flat 7f Standard 13/13 fig 20; 21 Nov Newcastle (AW) Flat 5f Standard 6/14 fig 48
- Homme de Fer (hrs_36779932) | 5yo G | 131lb | OR 51 | draw 3 | jockey William Carson | trainer Tony Carroll (14d 3/49) | headgear t | last run 34 days | form 355449 | MARKET 4.8% | 09:00 median 13.00 | Matchbook 26.00
    comment: Winless in his last six, Homme de Fer was ninth last time out after a fourth two starts back and another fourth three starts back, though a third six starts back is the best of it. He has run over today's trip and going, but 34 days off and 131 lb from stall three leave him a midfield sort.
    DATA: model 11.6% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 3 Aug Windsor Flat 8.1f Good To Firm 4/7; 13 Oct Wolverhampton Flat 7.2f Standard 4/9; 29 Oct Southwell (AW) Flat 7f Standard 9/12 fig 23
    DATA against: Best recent form figure 23, 25 lb below field average; Recent figures 28 lb below its current mark (looks high in the weights)
- Blue Jay Way (hrs_31755773) | 6yo G | 128lb | OR 48 | draw 4 | jockey Sean Kirrane | trainer John David Riches (14d 0/1) | headgear - | last run 36 days | form 749742 | MARKET 4.1% | 09:00 median 13.00 | Matchbook 38.00
    comment: Blue Jay Way bounced back with a second last time out after a run of fourth, seventh and ninth finishes, and he has run over today's trip and going, but he is winless in his last six and returns after 36 days.
    DATA: model 9.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 22 Jun Catterick Flat 7f Good To Firm 7/8; 13 Oct Wolverhampton Flat 7.2f Standard 4/9; 27 Oct Catterick Flat 6f Soft 2/10 fig 59
    DATA for: Best recent form figure 59, 11 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped)
- Mickey Mongoose (hrs_30151296) | 6yo G | 126lb | OR 46 | draw 5 | jockey Duran Fentiman | trainer Olly Williams (14d 0/2) | headgear b | last run 7 days | form 006446 | MARKET 3.9% | 09:00 median 18.00 | Matchbook 27.00
    comment: Mickey Mongoose is winless in his last six, with a sixth last time out and a fourth two starts back, so he is hard to fancy, and a quick seven-day turnaround adds little.
    DATA: model 7.2% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 15 Oct Southwell (AW) Flat 7f Standard 4/11 fig 49; 29 Oct Southwell (AW) Flat 7f Standard 4/13 fig 48; 25 Nov Newcastle (AW) Flat 7f Standard 6/10 fig 37
    DATA for: Has won at this trip or further
- Brother Dave (hrs_35015533) | 6yo G | 126lb | OR 46 | draw 6 | jockey James Sullivan | trainer Ruth Carr (14d 3/15) | headgear - | last run 34 days | form 433698 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 28.00
    comment: Brother Dave is hard to fancy, having finished eighth last time out and a ninth before that, and he is winless in his last six starts.
    DATA: model 4.4% | style Held up (led 3% of runs) | runs in data 8 | last 3: 11 Apr Southwell Flat 7.1f Standard 6/9; 28 Apr Southwell Flat 7.1f Standard 9/12; 29 Oct Southwell (AW) Flat 7f Standard 8/12 fig 44
    DATA for: Trainer 20% wins (3/15), last 14 days; Has won at this trip or further
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Danrana (hrs_54965519) | 3yo F | 134lb | OR 54 | draw 12 | jockey Oisin McSweeney | trainer Fionn McSharry (14d 0/3) | headgear - | last run 13 days | form -05804 | MARKET 2.8% | 09:00 median 23.00 | Matchbook 44.00
    comment: The risk is that she is winless in her last five starts and carries 134 lb from draw 12.
    DATA: model 5.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 19 Aug Carlisle Flat 6.9f Soft 8/9; 24 Sep Southwell Flat 8.1f Standard 12/13; 19 Nov Newcastle (AW) Flat 7f Standard 4/13 fig 58
    DATA for: Best recent form figure 58, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 54, 5 lb above field average
- Keskon (hrs_53960256) | 3yo G | 126lb | OR 45 | draw 2 | jockey Finley Marsh | trainer P. Charalambous & J. Clutterbuck (14d 0/0) | headgear p (1st time) | last run 223 days | form 009-78 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 44.00
    comment: Keskon is hard to fancy: he's winless in his last five, finishing eighth last time out, a seventh two starts back and a ninth three starts back, and he returns after 223 days off.
    DATA: model 5.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 13 Mar Dundalk Flat 6f Standard 7/12; 23 Apr Dundalk Flat 8f Standard 8/10
    DATA for: First-time headgear
    DATA against: Returns from a 223-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Likeadyinwasp (hrs_63457086) | 3yo G | 135lb | OR 55 | draw 7 | jockey Zak Wheatley | trainer Declan Carroll (14d 0/5) | headgear - | last run 27 days | form 56640 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 80.00
    comment: Likeadyinwasp is winless in his last five, though a fourth two starts back and a pair of sixths show he's rarely far away, and he has run over today's trip and going before. Unplaced last time out and carrying 135 lb from stall seven, he looks more a midfield type than a threat.
    DATA: model 5.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 29 Apr Southwell Flat 6.1f Standard 6/9; 17 Jun Ripon Flat 6f Good 4/5; 5 Nov Southwell (AW) Flat 5f Standard 10/13 fig 37
    DATA for: Official rating 55, 6 lb above field average
    DATA against: Best recent form figure 37, 11 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Carries 6 lb more than average

## 5:00 Southwell (AW) | race_id rac_32306255865 | Midnite Its Actually Pretty Good EBF Maiden Stakes (GBB Race)
Flat | Class 4 | 6f17y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 4 of 9 runners.
- Public Affection (hrs_63810866) | 2yo C | 133lb | OR - | draw 8 | jockey Hector Crouch | trainer Oliver Cole (14d 0/6) | headgear - | last run 130 days | form 64 | MARKET 39.1% | 09:00 median 2.20 | Matchbook 2.26
    DATA: model 14.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 22 Jun Windsor Flat 6.1f Good To Firm 6/13; 25 Jul Ascot Flat 6f Good To Firm 4/9
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly)
    DATA against: Returns from a 130-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Red Caberneigh (hrs_17393342001) | 2yo C | 133lb | OR - | draw 3 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 2/26) | headgear - | last run 25 days | form 04 | MARKET 16.3% | 09:00 median 5.00 | Matchbook 5.70
    DATA: model 12.0% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 6 Oct Southwell Flat 7.1f Standard 10/13; 7 Nov Southwell (AW) Flat 6f Standard 4/13 fig 58
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Backstage Pass (hrs_17389253441) | 2yo G | 133lb | OR - | draw 7 | jockey P. J. McDonald | trainer Edward Bethell (14d 1/15) | headgear b (1st time) | last run - days | form - | MARKET 11.6% | 09:00 median 6.00 | Matchbook 9.40
    DATA: model 11.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Thai Ginger (hrs_63810908) | 2yo G | 133lb | OR - | draw 5 | jockey M. P. Sheehy | trainer Adrian Keatley (14d 2/8) | headgear - | last run 199 days | form 54 | MARKET 9.7% | 09:00 median 9.00 | Matchbook 9.20
    DATA: model 11.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 25 Apr Ripon Flat 6f Good 5/7; 17 May Hamilton Flat 6f Good 4/6
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Returns from a 199-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Namrood (hrs_17396313508) | 2yo C | 133lb | OR - | draw 2 | jockey Stevie Donohoe | trainer Ollie Sangster (14d 1/20) | headgear - | last run - days | form - | MARKET 8.3% | 09:00 median 10.00 | Matchbook 12.00
    DATA: model 11.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Alittleluck (hrs_17396355228) | 2yo C | 133lb | OR - | draw 1 | jockey David Nolan | trainer Declan Carroll (14d 0/5) | headgear - | last run - days | form - | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.50
    DATA: model 11.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Rogue Prince (hrs_17396356271) | 2yo G | 133lb | OR - | draw 9 | jockey Roisin Leech(7) | trainer John & Sean Quinn (14d 0/10) | headgear - | last run - days | form - | MARKET 4.3% | 09:00 median 17.00 | Matchbook 25.00
    DATA: model 11.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Windy Ridge (hrs_17396357314) | 2yo F | 128lb | OR - | draw 6 | jockey Harry Russell | trainer Ollie Pears (14d 0/1) | headgear - | last run - days | form - | MARKET 2.9% | 09:00 median 22.00 | Matchbook 55.00
    DATA: model 11.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Kissamee (hrs_17393700793) | 2yo F | 128lb | OR - | draw 4 | jockey Warren Fentiman(3) | trainer Richard & Peter Fahey (14d 0/12) | headgear - | last run 16 days | form 98 | MARKET 1.3% | 09:00 median 81.00 | Matchbook 110.00
    DATA: model 6.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 Oct Leicester Flat 6f Good To Soft 9/12; 16 Nov Wolverhampton (AW) Flat 6f Standard 8/13 fig 51
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on

## 5:30 Southwell (AW) | race_id rac_32306257802 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 2 | 6f17y | going Standard | AW | 9 runners | rating band 0-105 | age 3yo+
DATA pace: Lone leader - Sword is the only habitual front-runner and may be allowed an easy lead.
- So Darn Hot (hrs_41442072) | 4yo G | 132lb | OR 92 | draw 7 | jockey Rowan Scott | trainer Kevin Philippart de Foy (14d 2/10) | headgear - | last run 13 days | form 053001 | MARKET 25.8% | 09:00 median 3.25 | Matchbook 3.85 | CHECK (skip line 3.09)
    comment: So Darn Hot arrives fresh from a win last time out just 13 days ago, and he has run over today's trip and going before, though two unplaced runs before that temper the upbeat note.
    DATA: model 11.3% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 26 Sep Haydock Flat 6f Heavy 11/11; 7 Nov Doncaster Flat 6f Good To Soft 12/22 fig 84; 19 Nov Newcastle (AW) Flat 6f Standard 1/14 fig 95
    DATA for: Best recent form figure 95, 11 lb above field average; Trainer 20% wins (2/10), last 14 days; Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further
- Hammer The Hammer (hrs_43003359) | 4yo C | 133lb | OR 93 | draw 5 | jockey Oisin McSweeney | trainer Kevin Ryan (14d 0/5) | headgear p | last run 74 days | form -00000 | MARKET 23.6% | 09:00 median 3.75 | Matchbook 3.95
    comment: The main risk is that his recent runs give little evidence he can turn that edge into a result from stall five.
    DATA: model 6.0% | style Unknown | runs in data 5 | last 3: 1 Aug Goodwood Flat 6f Good To Firm 21/27; 22 Aug York Flat 6f Good To Soft 18/20; 19 Sep Ayr Flat 6f Heavy 14/24
    DATA against: Poor recent finishing positions
- Annaf (hrs_26767748) | 7yo H | 135lb | OR 95 | draw 9 | jockey Daniel Muscutt | trainer Michael Appleby (14d 2/26) | headgear - | last run 53 days | form 700409 | MARKET 19.2% | 09:00 median 4.50 | Matchbook 5.10
    DATA: model 14.1% | style Unknown | runs in data 11 | last 3: 12 Sep Doncaster Flat 5.7f Good 4/21; 2 Oct Ascot Flat 6f Good To Firm 10/18; 10 Oct York Flat 6f Good To Soft 9/21
- Sword (hrs_36499883) | 5yo G | 129lb | OR 89 | draw 4 | jockey Billy Loughnane | trainer Stuart Williams (14d 0/11) | headgear t | last run 12 days | form 582715 | MARKET 10.7% | 09:00 median 8.50 | Matchbook 8.80
    comment: He has run over today's trip and going before and is back quickly after 12 days, though 129 lb from stall four looks a lot.
    DATA: model 12.3% | style Leader (led 57% of runs) | runs in data 9 | last 3: 5 Sep Ascot Flat 6f Good To Firm 7/13; 26 Sep Newmarket Flat 7f Good To Firm 1/12; 20 Nov Wolverhampton (AW) Flat 7f Standard 5/9 fig 81
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days
- Badri (hrs_19645843) | 9yo G | 138lb | OR 98 | draw 8 | jockey Conor Whiteley(5) | trainer Michael Herrington (14d 2/2) | headgear - | last run 61 days | form 023020 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 18.50
    comment: The risk is a 61-day absence, with an unplaced effort last time out and 138 lb to carry from stall eight.
    DATA: model 11.4% | style Unknown | runs in data 16 | last 3: 12 Sep Doncaster Flat 5.7f Good 17/21; 22 Sep Beverley Flat 5f Good 2/6; 2 Oct Ascot Flat 6f Good To Firm 14/18
    DATA for: Official rating 98, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average; Aged 9, older than most of this field
- Fivethousandtoone (hrs_22250935) | 8yo G | 137lb | OR 97 | draw 3 | jockey P. J. McDonald | trainer Tim Easterby (14d 3/15) | headgear p | last run 88 days | form 206867 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 22.00
    comment: The risk is a weak recent run of finishes, last seen seventh, after 88 days off.
    DATA: model 10.0% | style Held up (led 5% of runs) | runs in data 9 | last 3: 27 Jun Newcastle Flat 6f Standard To Slow 8/14; 1 Aug Hamilton Flat 5f Good 6/11; 5 Sep Thirsk Flat 6f Good To Soft 7/9
    DATA for: Trainer 20% wins (3/15), last 14 days
    DATA against: Poor recent finishing positions
- Germanic (hrs_37342053) | 5yo G | 135lb | OR 95 | draw 1 | jockey Clifford Lee | trainer Julie Camacho (14d 1/16) | headgear - | last run 33 days | form 910030 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 25.00
    comment: Germanic was unplaced last time out but was third two starts back, and he has a win five starts back among six recent runs, having run over today's trip and going before.
    DATA: model 9.5% | style Held up (led 8% of runs) | runs in data 6 | last 3: 21 Aug Hamilton Flat 5f Good To Soft 11/11; 6 Oct Leicester Flat 5f Good To Firm 3/11; 30 Oct Newcastle (AW) Flat 5f Standard 11/12 fig 79
    DATA against: Best recent form figure 79, 5 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights)
- Marching Mac (hrs_39372361) | 5yo G | 131lb | OR 91 | draw 6 | jockey Grace McEntee | trainer Phil McEntee (14d 0/5) | headgear tp | last run 33 days | form 458114 | MARKET 3.2% | 09:00 median 18.00 | Matchbook 50.00
    comment: Marching Mac was fourth last time out, having won two starts back and three starts back, so the form reads well, but he is up to 131 lb off an official mark of 91 after 33 days off.
    DATA: model 20.3% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 20 Oct Yarmouth Flat 5f Soft 1/8 fig 82; 27 Oct Catterick Flat 6f Soft 1/8 fig 91; 30 Oct Newmarket Flat 5f Good To Soft 4/13 fig 77
    DATA for: Best recent form figure 91, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
- Betsen (hrs_35040019) | 5yo G | 120lb | OR 80 | draw 2 | jockey Jack Doughty | trainer Tony Carroll (14d 3/49) | headgear - | last run 5 days | form 539804 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 36.00
    comment: Winless in his last six, Betsen was fourth last time out but sits behind a string of unplaced runs, with a ninth and an eighth in that sequence, so he is hard to fancy.
    DATA: model 5.1% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 24 Oct Southwell (AW) Flat 5f Standard 8/12 fig 76; 16 Nov Wolverhampton (AW) Flat 5f Standard 11/11 fig 70; 27 Nov Southwell (AW) Flat 6f Standard 4/6 fig 74
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 76, 8 lb below field average; Official rating 80, 12 lb below field average
