# Card review packet: Wolverhampton (AW), 2026-12-01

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


## 4:15 Wolverhampton (AW) | race_id rac_32306137708 | AWC Season 14 Has Begun Apprentice Handicap Stakes
Flat | Class 6 | 1m142y | going Standard | AW | 12 runners | rating band 0-65 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Typeface (hrs_50590337) | 4yo G | 131lb | OR 56 | draw 5 | jockey Ryan Kavanagh | trainer Ian Williams (14d 3/37) | headgear tp | last run 39 days | form 334321 | MARKET 19.0% | 09:00 median 3.50 | Matchbook 5.70 | CHECK (skip line 3.32)
    comment: Typeface arrives a last-time-out winner, with a second and three thirds in his other recent runs, and he has run over today's trip and going.
    DATA: model 14.0% | style Held up (led 5% of runs) | runs in data 8 | last 3: 19 Sep Newcastle Flat 10.2f Standard 3/11; 2 Oct Newcastle Flat 10.2f Standard 2/9; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 1/11 fig 55
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Sant Alessio (hrs_37563883) | 5yo G | 137lb | OR 62 | draw 3 | jockey Jack Callan | trainer Joe Tickle (14d 1/11) | headgear - | last run 7 days | form 484464 | MARKET 18.2% | 09:00 median 4.50 | Matchbook 4.90
    comment: Sant Alessio is a consistent type, fourth last time out and a fourth again four starts back, and he is back quickly after seven days, having run over today's trip and going before.
    DATA: model 12.4% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 4/10 fig 64; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 6/12 fig 60; 24 Nov Lingfield (AW) Flat 8f Standard 4/12 fig 62
    DATA for: Best recent form figure 64, 8 lb above field average; Official rating 62, 7 lb above field average
    DATA against: Carries 6 lb more than average
- Ernie's Valentine (hrs_24065391) | 7yo G | 137lb | OR 62 | draw 11 | jockey Alexandra Egan(5) | trainer Ross Burdon (14d 1/6) | headgear - | last run 39 days | form 474234 | MARKET 17.5% | 09:00 median 4.50 | Matchbook 5.40
    comment: Ernie's Valentine arrives in solid recent form, fourth last time out, a third two starts back, and a second three starts back, and he has run over today's trip and going before.
    DATA: model 17.2% | style Held up (led 3% of runs) | runs in data 11 | last 3: 17 Sep Southwell Flat 8.1f Standard 2/12; 8 Oct Southwell Flat 8.1f Standard 3/12; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 4/11 fig 62
    DATA for: Best recent form figure 62, 6 lb above field average; Official rating 62, 7 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Captain Parma (hrs_50339828) | 4yo G | 140lb | OR 65 | draw 12 | jockey Ashley Lewis | trainer James Owen (14d 5/44) | headgear - | last run 15 days | form 005909 | MARKET 11.8% | 09:00 median 7.00 | Matchbook 7.60
    comment: Captain Parma is without a win in his last six starts, with a ninth last time out, but he's fresh enough after 15 days and has run over today's trip and going before.
    DATA: model 7.3% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 2 Oct Wolverhampton Flat 7.2f Standard 9/9; 24 Oct Southwell (AW) Flat 7f Standard 10/14 fig 61; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 9/12 fig 60
    DATA for: Best recent form figure 61, 5 lb above field average; Official rating 65, 10 lb above field average
    DATA against: Poor recent finishing positions; Carries 9 lb more than average
- Bajan Bandit (hrs_30192414) | 6yo G | 140lb | OR 65 | draw 6 | jockey Hope Regan(7) | trainer Patrick Morris (14d 1/17) | headgear v | last run 26 days | form 013212 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.20
    comment: Bajan Bandit arrives in cracking form, second last time out and a winner two starts back, with a third four starts back in the mix too, and he has run over today's trip and going before.
    DATA: model 21.0% | style Held up (led 3% of runs) | runs in data 19 | last 3: 20 Oct Newcastle (AW) Flat 8f Standard 2/12 fig 62; 27 Oct Wolverhampton (AW) Flat 8.5f Standard 1/10 fig 65; 5 Nov Chelmsford (AW) Flat 7.5f Standard 2/11 fig 60
    DATA for: Best recent form figure 65, 9 lb above field average; Official rating 65, 10 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- San Juanito (hrs_47162094) | 4yo G | 137lb | OR 62 | draw 4 | jockey Alfie Redman(5) | trainer Mike Murphy (14d 0/5) | headgear p | last run 11 days | form 088210 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 11.50
    comment: San Juanito won two starts back and was second three starts back, but he was unplaced last time out and has only that one win in his last six, so consistency is a question.
    DATA: model 11.6% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 2/11 fig 58; 7 Nov Southwell (AW) Flat 8f Standard 1/11 fig 62; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 10/12 fig 52
    DATA for: Best recent form figure 62, 6 lb above field average; Official rating 62, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Port Erin (hrs_32472741) | 6yo G | 137lb | OR 62 | draw 9 | jockey Darragh O'Sullivan(5) | trainer Tony Carroll (14d 3/45) | headgear - | last run 27 days | form 857486 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 13.00
    comment: The risk is a form line reading sixth last time out and winless in his last six, with nothing better than a fourth three starts back.
    DATA: model 6.1% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 13 Sep Bath Flat 8f Good To Soft 4/10; 9 Oct Kempton Flat 8f Standard To Slow 8/10; 4 Nov Kempton (AW) Flat 8f Standard / Slow 6/13 fig 69
    DATA for: Best recent form figure 69, 13 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Official rating 62, 7 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Carries 6 lb more than average
- The Ormer Gatherer (hrs_25286387) | 7yo G | 122lb | OR 47 | draw 8 | jockey Laura Coughlan | trainer Henrietta C Knight (14d 1/12) | headgear - | last run 38 days | form 71-733 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 44.00
    comment: In his favour, he has run over today's trip and going before, and a win four starts back shows he can do it.
    DATA: model 3.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 12 Sep Bath Flat 8f Good 7/11; 27 Sep Ffos Las Flat 10f Soft 3/5; 24 Oct Southwell (AW) Flat 12f Standard 3/14 fig 41
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 41, 15 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 47, 8 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- My Boy Jack (hrs_25386998) | 7yo G | 121lb | OR 44 | draw 10 | jockey Olivia Haines(5) | trainer Kevin & Lauren Frost (14d 0/11) | headgear - | last run 29 days | form 403466 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 95.00
    comment: He has run over today's trip and going, and a third four starts back shows he can pick up a cheque.
    DATA: model 3.2% | style Held up (led 3% of runs) | runs in data 13 | last 3: 13 Sep Bath Flat 5.7f Good To Soft 4/17; 7 Oct Nottingham Flat 6.1f Good To Soft 6/14; 2 Nov Wolverhampton (AW) Flat 6f Standard 6/10 fig 37
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 37, 19 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 44, 11 lb below field average; Trainer 0 wins from 11 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Upepo (hrs_30865807) | 6yo G | 128lb | OR 53 | draw 7 | jockey Molly Gunn(5) | trainer Tony Carroll (14d 3/45) | headgear - | last run 10 days | form 497609 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 170.00
    comment: Upepo has been out of the frame lately, a ninth last time out, 10 days ago, and winless in his last six, though he has run over today's trip and going before.
    DATA: model 1.6% | style Held up (led 4% of runs) | runs in data 8 | last 3: 19 May Lingfield Flat 11.6f Good 6/8; 7 Nov Southwell (AW) Flat 8f Standard 11/11 fig 38; 21 Nov Lingfield (AW) Flat 8f Standard 9/11 fig 45
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly)
    DATA against: Best recent form figure 45, 11 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Blazing Gaden (hrs_59430056) | 5yo G | 121lb | OR 35 | draw 2 | jockey Alice Bond(5) | trainer D. J. Jeffreys (14d 0/5) | headgear - | last run 77 days | form 940 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 200.00
    comment: Blazing Gaden is winless in his last three, unplaced last time out after a fourth two starts back and a ninth three starts back, and he returns after 77 days off.
    DATA: model 0.2% | style Held up (led 3% of runs) | runs in data 9 | last 3: 16 Aug Southwell Flat 6.1f Standard 9/10; 1 Sep Lingfield Flat 6f Standard 4/4; 15 Sep Wolverhampton Flat 6.1f Standard 11/12
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 35, 20 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Belltony (hrs_61171831) | 4yo G | 121lb | OR 43 | draw 1 | jockey Olivia Tubb(3) | trainer Richard Price (14d 0/1) | headgear - | last run 63 days | form 465598 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 280.00
    comment: Belltony is winless in his last six, with an eighth last time out and a ninth before that, and he returns after 63 days off.
    DATA: model 1.4% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 30 Jun Ffos Las Flat 7.4f Good 5/8; 21 Sep Ffos Las Flat 8f Soft 9/9; 29 Sep Wolverhampton Flat 8.6f Standard 8/8
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 43, 12 lb below field average

## 4:45 Wolverhampton (AW) | race_id rac_32306139645 | AWC Trials Day - Lingfield 2nd Jan 2027 Nursery Handicap Stakes
Flat | Class 6 | 6f20y | going Standard | AW | 12 runners | rating band 0-65 | age 2yo
DATA pace: Lone leader - Bearly Blue is the only habitual front-runner and may be allowed an easy lead.
- Pride's Queen (hrs_64968029) | 2yo F | 127lb | OR 57 | draw 9 | jockey Hector Crouch | trainer Marco Botti (14d 3/15) | headgear - | last run 7 days | form 805325 | MARKET 19.8% | 09:00 median 4.00 | Matchbook 4.70 | CHECK (skip line 3.80)
    comment: Fifth last time out after a second two starts back and a third three starts back, Pride's Queen is consistent but yet to win in her last six, and she turns out again just seven days later.
    DATA: model 20.3% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 19 Oct Wolverhampton (AW) Flat 7f Standard 3/12 fig 57; 5 Nov Southwell (AW) Flat 6f Standard 2/13 fig 64; 24 Nov Lingfield (AW) Flat 6f Standard 5/11 fig 53
    DATA for: Best recent form figure 64, 10 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Trainer 20% wins (3/15), last 14 days; Good recent finishing positions
- Sue's Last Chance (hrs_64621620) | 2yo G | 135lb | OR 65 | draw 12 | jockey Warren Fentiman(3) | trainer Richard & Peter Fahey (14d 0/11) | headgear p | last run 15 days | form 800354 | MARKET 15.0% | 09:00 median 5.50 | Matchbook 5.90
    comment: Yet to win in his last six, that lack of a breakthrough is the main risk from stall 12.
    DATA: model 12.3% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 5 Oct Wolverhampton Flat 5.1f Standard 3/10; 28 Oct Nottingham Flat 5f Soft 5/7 fig 59; 16 Nov Wolverhampton (AW) Flat 6f Standard 4/9 fig 63
    DATA for: Best recent form figure 63, 9 lb above field average; Official rating 65, 7 lb above field average
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 7 lb more than average
- Beechwood Glory (hrs_66005100) | 2yo C | 131lb | OR 61 | draw 6 | jockey Luke Morris | trainer John Butler (14d 4/19) | headgear p (1st time) | last run 11 days | form 323359 | MARKET 14.9% | 09:00 median 5.50 | Matchbook 6.00
    comment: Beechwood Glory arrives yet to win in his last six, but he has been placed in four of them, including a second five starts back and a third three starts back, and he has run over today's trip and going.
    DATA: model 13.2% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 21 Sep Ffos Las Flat 6f Soft 3/5; 2 Nov Chelmsford (AW) Flat 6f Standard 5/9 fig 60; 20 Nov Wolverhampton (AW) Flat 7f Standard 9/11 fig 55
    DATA for: Best recent form figure 60, 6 lb above field average; Trainer 21% wins (4/19), last 14 days; First-time headgear
- Uncle Zello (hrs_17390769963) | 2yo C | 132lb | OR 62 | draw 10 | jockey Rose Dawes(3) | trainer Jack Channon (14d 0/12) | headgear p (1st time) | last run 87 days | form 038 | MARKET 11.4% | 09:00 median 7.00 | Matchbook 8.20
    comment: Uncle Zello is hard to fancy: eighth last time out, a gap of 87 days since that run and yet to win in his last three starts, though a third two starts back shows he has some ability.
    DATA: model 7.1% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 19 Aug Kempton Flat 7f Standard To Slow 11/12; 26 Aug Newbury Flat 6.5f Good To Firm 3/8; 5 Sep Thirsk Flat 6f Good To Soft 8/13
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Ten of Clubs (hrs_65710876) | 2yo G | 125lb | OR 55 | draw 13 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/22) | headgear p | last run 26 days | form 803083 | MARKET 9.9% | 09:00 median 8.50 | Matchbook 9.00
    comment: Ten of Clubs showed a bit last time with a third, and he has run over today's trip and going, but he's yet to win in his last six starts and the yard is cold at 1/22 in the last fortnight.
    DATA: model 3.3% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 27 Aug Lingfield Flat 8f Standard 11/11; 19 Oct Wolverhampton (AW) Flat 7f Standard 8/12 fig 48; 5 Nov Chelmsford (AW) Flat 7f Standard 3/11 fig 63
    DATA for: Best recent form figure 63, 9 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped)
- Ventura Power (hrs_64968001) | 2yo G | 129lb | OR 59 | draw 1 | jockey Jack Callan | trainer George Boughey (14d 6/30) | headgear - | last run 7 days | form 964006 | MARKET 8.0% | 09:00 median 9.00 | Matchbook 13.00
    comment: Ventura Power is yet to win in his last six starts, with a sixth last time out, and he's back quickly after seven days, though he has run over today's trip and going before.
    DATA: model 7.4% | style Held up (led 4% of runs) | runs in data 8 | last 3: 19 Oct Wolverhampton (AW) Flat 7f Standard 10/12 fig 45; 5 Nov Southwell (AW) Flat 6f Standard 10/13 fig 47; 24 Nov Lingfield (AW) Flat 5f Standard 6/10 fig 53
    DATA for: Trainer 20% wins (6/30), last 14 days
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Course: hold-up horses have won 0.7× their fair share at 6f here
- Ricky's Rocket (hrs_60821565) | 2yo G | 125lb | OR 55 | draw 8 | jockey Gina Mangan | trainer Dr Richard Newland (14d 2/17) | headgear p (1st time) | last run 1 days | form 85892 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 13.50
    comment: Winless in his last five, Ricky's Rocket is hard to fancy, though a second last time out is a clear positive and he has run over today's trip and going.
    DATA: model 7.5% | style Held up (led 3% of runs) | runs in data 5 | last 3: 17 Oct Southwell (AW) Flat 5f Standard 8/12 fig 50; 2 Nov Wolverhampton (AW) Flat 5f Standard 9/11 fig 45; 30 Nov Wolverhampton (AW) Flat 5f Standard 2/10 fig 58
    DATA for: Best recent form figure 58, 4 lb above field average; First-time headgear
    DATA against: Course: hold-up horses have won 0.7× their fair share at 6f here
- Profitability (hrs_64938020) | 2yo F | 125lb | OR 55 | draw 5 | jockey Tom Eaves | trainer Craig Lidster (14d 0/4) | headgear - | last run 35 days | form 56304 | MARKET 4.9% | 09:00 median 13.00 | Matchbook 23.00
    comment: Profitability was a fourth last time out and a third three starts back, yet she is winless in her last five and returns after 35 days.
    DATA: model 7.8% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 11 Aug Hamilton Flat 6f Good 3/6; 2 Sep Newcastle Flat 6f Standard 10/11; 27 Oct Catterick Flat 6f Soft 4/7 fig 53
- Bearly Blue (hrs_64847041) | 2yo F | 132lb | OR 62 | draw 4 | jockey Donagh Murphy(5) | trainer Richard Hughes (14d 1/12) | headgear b (1st time) | last run 13 days | form 725470 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 46.00
    comment: The risk is a winless run in her last six, with a seventh two starts back and an unplaced effort last time out.
    DATA: model 5.6% | style Leader (led 29% of runs) | runs in data 6 | last 3: 11 Sep Chester Flat 6.1f Good To Soft 4/9; 2 Nov Chelmsford (AW) Flat 6f Standard 7/9 fig 59; 18 Nov Kempton (AW) Flat 8f Standard / Slow 11/11 fig 47
    DATA for: Best recent form figure 59, 5 lb above field average; First-time headgear; Pace: may get an uncontested lead
- Carrow Road (hrs_65036020) | 2yo C | 125lb | OR 55 | draw 7 | jockey Joey Haynes | trainer Chelsea Banham (14d 0/3) | headgear - | last run 29 days | form 690600 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 46.00
    comment: Carrow Road is winless in his last six, unplaced last time out and twice more in that spell, with a sixth three starts back his best recent effort.
    DATA: model 2.7% | style Held up (led 4% of runs) | runs in data 6 | last 3: 10 Sep Lingfield Flat 6f Standard 6/10; 19 Oct Wolverhampton (AW) Flat 7f Standard 12/12 fig 39; 2 Nov Wolverhampton (AW) Flat 5f Standard 10/11 fig 44
    DATA against: Best recent form figure 44, 10 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Poor recent finishing positions; Course: hold-up horses have won 0.7× their fair share at 6f here
- Adelaides Turn (hrs_17391091207) | 2yo F | 124lb | OR 54 | draw 11 | jockey Clifford Lee | trainer Robert Cowell (14d 1/10) | headgear - | last run 26 days | form 7460 | MARKET 2.1% | 09:00 median 26.00 | Matchbook 85.00
    comment: Adelaides Turn is winless in her last four, with an unplaced effort last time out, a sixth two starts back and a fourth three starts back, so she is hard to fancy.
    DATA: model 3.6% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 13 Sep Bath Flat 5f Good To Soft 4/7; 13 Oct Leicester Flat 6f Good To Soft 6/12; 5 Nov Southwell (AW) Flat 6f Standard 13/13 fig 24
    DATA against: Best recent form figure 24, 30 lb below field average; Recent figures 30 lb below its current mark (looks high in the weights)
- Havana Grey Star (hrs_64488095) | 2yo F | 131lb | OR 61 | draw 2 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 1/21) | headgear - | last run 7 days | form 458470 | MARKET 1.8% | 09:00 median 29.00 | Matchbook 90.00
    comment: Winless in her last six, with a fourth three starts back her best finish and an unplaced effort last time, Havana Grey Star has run over today's trip and going and is back quickly after seven days.
    DATA: model 9.3% | style Held up (led 8% of runs) | runs in data 6 | last 3: 2 Jul Nottingham Flat 6.1f Good To Firm 4/8; 2 Nov Wolverhampton (AW) Flat 5f Standard 7/11 fig 53; 24 Nov Lingfield (AW) Flat 6f Standard 10/11 fig 46
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Course: hold-up horses have won 0.7× their fair share at 6f here

## 5:15 Wolverhampton (AW) | race_id rac_32306141582 | AWC Trials Day At Newcastle - 13th Feb Fillies' Novice Stakes (GBB Race)
Flat | Class 4 | 1m142y | going Standard | AW | 7 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Always Sunny (hrs_17393086466) | 3yo F | 128lb | OR - | draw 1 | jockey Harry Davies | trainer Simon Crisford (14d 5/12) | headgear - | last run 60 days | form 2 | MARKET 61.7% | 09:00 median 1.44 | Matchbook 1.51
    DATA: model 23.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Oct Newcastle Flat 8f Standard 2/6
    DATA for: Trainer 42% wins (5/12), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Velvet Vega (hrs_64072435) | 3yo F | 128lb | OR 82 | draw 4 | jockey Kevin Stott | trainer David Loughnane (14d 3/14) | headgear t (1st time) | last run 159 days | form 233 | MARKET 13.1% | 09:00 median 6.00 | Matchbook 8.00
    DATA: model 31.4% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 1 May Newmarket Flat 10f Good To Firm 2/7; 10 Jun Kempton Flat 11f Standard To Slow 3/8; 25 Jun Nottingham Flat 10.2f Good To Firm 3/3
    DATA for: Trainer 21% wins (3/14), last 14 days; Good recent finishing positions; First-time headgear
    DATA against: Last-run finishing speed -2.5% vs that field (faded); Returns from a 159-day break
- Zupa Trupa (hrs_59059294) | 3yo F | 128lb | OR - | draw 7 | jockey Kaiya Fraser | trainer Stuart Williams (14d 0/10) | headgear - | last run 95 days | form 4-3 | MARKET 12.5% | 09:00 median 6.50 | Matchbook 8.20
    DATA: model 10.9% | style Unknown | runs in data 1 | last 3: 28 Aug Ffos Las Flat 8f Good To Soft 3/5
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Returns from a 95-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Stay In Your Lane (hrs_17394423592) | 3yo F | 128lb | OR - | draw 2 | jockey Jack Callan | trainer T. J. Kent (14d 0/8) | headgear - | last run 34 days | form 4 | MARKET 9.2% | 09:00 median 9.00 | Matchbook 11.50
    DATA: model 16.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Oct Kempton (AW) Flat 7f Standard / Slow 4/8 fig 53
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Madam Zaza (hrs_17396318723) | 3yo F | 128lb | OR - | draw 3 | jockey Ashley Lewis(3) | trainer Edward Smyth-Osbourne (14d 0/2) | headgear - | last run - days | form - | MARKET 2.3% | 09:00 median 34.00 | Matchbook 60.00
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Galileo's Gift (hrs_17394631149) | 3yo F | 128lb | OR - | draw 6 | jockey P. J. McDonald | trainer John Mackie (14d 0/7) | headgear - | last run 33 days | form 8 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 220.00
    DATA: model 4.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Southwell (AW) Flat 8f Standard 8/8 fig 12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Magic Metallurgy (hrs_17394540408) | 4yo F | 130lb | OR - | draw 5 | jockey Kieren Fox | trainer Tony Carroll (14d 3/45) | headgear - | last run 27 days | form - | MARKET 0.5% | 09:00 median 201.00 | Matchbook 190.00
    DATA: model 3.7% | style Unknown | runs in data 1 | last 3: 4 Nov Chepstow NH Flat 16f Good To Soft 13/13
    DATA against: Last-run finishing speed -23.1% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 5:45 Wolverhampton (AW) | race_id rac_32306143519 | All-Weather Championship Is Back Novice Stakes (GBB Race)
Flat | Class 3 | 7f36y | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 3 of 8 runners.
- Bronze Cascade (hrs_17395642859) | 2yo C | 133lb | OR - | draw 5 | jockey Clifford Lee | trainer K. R. Burke (14d 1/13) | headgear - | last run 12 days | form 2 | MARKET 35.7% | 09:00 median 2.50 | Matchbook 2.56
    DATA: model 18.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 19 Nov Newcastle (AW) Flat 7f Standard 2/7 fig 59
    DATA for: Last-run finishing speed +3.4% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Wellington Square (hrs_17393024929) | 2yo C | 133lb | OR - | draw 3 | jockey Hector Crouch | trainer Ralph Beckett (14d 4/15) | headgear - | last run 39 days | form 7 | MARKET 24.5% | 09:00 median 3.50 | Matchbook 3.80
    DATA: model 8.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Oct Doncaster Flat 8f Heavy 7/10 fig 66
    DATA for: Trainer 27% wins (4/15), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Mozdhir (hrs_17396046500) | 2yo C | 133lb | OR - | draw 4 | jockey Oisin Orr | trainer Edward Bethell (14d 1/13) | headgear - | last run - days | form - | MARKET 18.5% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 10.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- On The Queue Tee (hrs_64621501) | 2yo F | 128lb | OR 69 | draw 7 | jockey Jack Callan | trainer J. S. Moore (14d 0/16) | headgear - | last run 49 days | form 405222 | MARKET 10.4% | 09:00 median 7.50 | Matchbook 9.80
    DATA: model 19.6% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 13 Sep Bath Flat 5f Good To Soft 2/7; 5 Oct Wolverhampton Flat 6.1f Standard 2/8; 13 Oct Leicester Flat 6f Good To Soft 2/11
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 16 runs, last 14 days
- Bexley (hrs_17396319766) | 2yo G | 133lb | OR - | draw 2 | jockey Daniel Muscutt | trainer James Fanshawe (14d 0/16) | headgear - | last run - days | form - | MARKET 6.0% | 09:00 median 13.00 | Matchbook 18.00
    DATA: model 10.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Max In Action (hrs_17396320809) | 2yo C | 133lb | OR - | draw 6 | jockey William Carver | trainer Jamie Osborne (14d 0/6) | headgear - | last run - days | form - | MARKET 2.8% | 09:00 median 23.00 | Matchbook 60.00
    DATA: model 10.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Young Eric (hrs_17396322895) | 2yo G | 133lb | OR - | draw 1 | jockey Tom Eaves | trainer David Evans (14d 0/14) | headgear - | last run - days | form - | MARKET 1.4% | 09:00 median 51.00 | Matchbook 150.00
    DATA: model 10.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Mega Puzzle (hrs_17396321852) | 2yo F | 128lb | OR - | draw 8 | jockey Kieran O'Neill | trainer Nikki Evans (14d 0/4) | headgear - | last run - days | form - | MARKET 0.7% | 09:00 median 101.00 | Matchbook 310.00
    DATA: model 10.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 6:15 Wolverhampton (AW) | race_id rac_32306583218 | AWC Finals Day At Newcastle 26th March Handicap Stakes (Div I)
Flat | Class 6 | 7f36y | going Standard | AW | 9 runners | rating band 0-60 | age 4yo+
DATA pace: Lone leader - Maury is the only habitual front-runner and may be allowed an easy lead.
- Diligent Henry (hrs_36207647) | 5yo G | 121lb | OR 45 | draw 4 | jockey Oliver Carmichael(5) | trainer Gemma Tutty (14d 1/6) | headgear b | last run 6 days | form 056712 | MARKET 35.5% | 09:00 median 2.50 | Matchbook 2.60
    comment: Diligent Henry arrives in decent heart after a second last time out and a win two starts back, only six days ago, and he has run over today's trip and going.
    DATA: model 12.7% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 7/13 fig 41; 24 Nov Wolverhampton (AW) Flat 6f Standard 1/13 fig 58; 25 Nov Newcastle (AW) Flat 7f Standard 2/10 fig 51
    DATA for: Best recent form figure 58, 8 lb above field average; Recent figures 13 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 45, 8 lb below field average
- Lessay (hrs_36062047) | 5yo G | 134lb | OR 59 | draw 3 | jockey Paddy Bradley | trainer Patrick Morris (14d 1/17) | headgear p | last run 7 days | form 148563 | MARKET 21.3% | 09:00 median 3.75 | Matchbook 4.60
    comment: The risk is a modest recent record, with a single win six starts back and nothing better than a third since.
    DATA: model 19.0% | style Held up (led 4% of runs) | runs in data 17 | last 3: 16 Nov Wolverhampton (AW) Flat 7f Standard 5/11 fig 63; 23 Nov Wolverhampton (AW) Flat 7f Standard 6/11 fig 56; 24 Nov Lingfield (AW) Flat 7f Standard 3/11 fig 58
    DATA for: Best recent form figure 63, 13 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 59, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Way To Dubai (hrs_31022481) | 7yo G | 135lb | OR 60 | draw 2 | jockey Kevin Stott | trainer Michael Appleby (14d 2/26) | headgear - | last run 7 days | form 043755 | MARKET 18.0% | 09:00 median 5.00 | Matchbook 5.10
    comment: Way To Dubai is yet to win in his last six, but he's consistent, finishing fifth twice running and a third four starts back, and he's back quickly after seven days with experience of today's trip and going.
    DATA: model 14.1% | style Midfield (led 4% of runs) | runs in data 18 | last 3: 23 Oct Wolverhampton (AW) Flat 6f Standard 7/7 fig 48; 21 Nov Lingfield (AW) Flat 6f Standard 5/10 fig 58; 24 Nov Lingfield (AW) Flat 8f Standard 5/12 fig 60
    DATA for: Best recent form figure 60, 10 lb above field average; Official rating 60, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average
- Maury (hrs_51123674) | 4yo G | 122lb | OR 47 | draw 6 | jockey Georgia Dobie | trainer Craig Benton (14d 0/2) | headgear - | last run 35 days | form 797253 | MARKET 8.3% | 09:00 median 10.00 | Matchbook 12.00
    comment: Maury is winless in his last six and has finished seventh or worse in three of them, so he is hard to fancy, though a third last time out and a second three starts back show some signs of life.
    DATA: model 9.2% | style Leader (led 72% of runs) | runs in data 10 | last 3: 5 Oct Kempton Flat 7f Standard To Slow 2/13; 15 Oct Southwell (AW) Flat 7f Standard 5/13 fig 45; 27 Oct Wolverhampton (AW) Flat 7f Standard 3/9 fig 45
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 45, 5 lb below field average; Official rating 47, 6 lb below field average
- Redhot Whisper (hrs_36428175) | 5yo G | 131lb | OR 56 | draw 9 | jockey Taryn Langley(5) | trainer Adrian Wintle (14d 0/10) | headgear h | last run 43 days | form 332179 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 19.00
    comment: The main risk is a seventh and a ninth in his last two outings, plus 43 days off.
    DATA: model 17.8% | style Held up (led 4% of runs) | runs in data 8 | last 3: 9 Aug Chepstow Flat 8.1f Good To Firm 1/12; 31 Aug Chepstow Flat 8.1f Good To Soft 7/16; 19 Oct Bath Flat 8f Good To Soft 9/14 fig 52
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Clasina (hrs_36035930) | 5yo M | 133lb | OR 58 | draw 7 | jockey Gina Mangan | trainer John Berry (14d 0/3) | headgear - | last run 32 days | form -09018 | MARKET 4.0% | 09:00 median 21.00 | Matchbook 26.00
    comment: Clasina was an eighth last time out after a win two starts back, and she has run over today's trip and going before, but 32 days off and a 133 lb burden give her plenty to do from draw 7.
    DATA: model 13.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 21 Sep Leicester Flat 7f Good 10/14; 16 Oct Newcastle (AW) Flat 7f Standard 1/8 fig 56; 30 Oct Newcastle (AW) Flat 7f Standard 8/11 fig 46
    DATA for: Best recent form figure 56, 6 lb above field average; Official rating 58, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average
- Groundsman (hrs_42326543) | 4yo G | 125lb | OR 50 | draw 5 | jockey Clifford Lee | trainer Mark Loughnane (14d 1/21) | headgear - | last run 28 days | form -85890 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 34.00
    comment: Groundsman is winless in his last five, with a ninth two starts back and an eighth three starts back, though he has run over today's trip and going before and returns after 28 days.
    DATA: model 4.3% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 8 Jul Catterick Flat 7f Good To Firm 8/9; 1 Aug Doncaster Flat 7f Good To Firm 9/10; 3 Nov Wolverhampton (AW) Flat 7f Standard 11/11 fig 37
    DATA against: Best recent form figure 37, 13 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -3.6% vs that field (faded); Poor recent finishing positions
- Lhebayeb (hrs_22487976) | 8yo M | 121lb | OR 46 | draw 1 | jockey Rose Dawes(3) | trainer Richard Price (14d 0/1) | headgear - | last run 8 days | form 944430 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 70.00
    comment: Lhebayeb is winless in her last six, with a run of fourths and a third two starts back, but she was unplaced last time and is quickly back after eight days.
    DATA: model 7.1% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 29 Sep Wolverhampton Flat 8.6f Standard 4/8; 13 Oct Wolverhampton Flat 7.2f Standard 3/9; 23 Nov Wolverhampton (AW) Flat 7f Standard 11/11 fig 31
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 31, 19 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Official rating 46, 7 lb below field average; Aged 8, older than most of this field
- Court of Session (hrs_26662202) | 7yo G | 127lb | OR 52 | draw 8 | jockey Daniel Muscutt | trainer Phil McEntee (14d 0/4) | headgear v | last run 64 days | form 186899 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 70.00
    comment: The main risk is a 64-day absence after a run of modest finishes since a win six starts back.
    DATA: model 2.6% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 18 Aug Lingfield Flat 6f Standard 8/8; 1 Sep Wolverhampton Flat 7.2f Standard 9/9; 28 Sep Wolverhampton Flat 7.2f Standard 9/11
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions

## 6:45 Wolverhampton (AW) | race_id rac_32306145456 | AWC Finals Day At Newcastle 26th March Handicap Stakes (Div II)
Flat | Class 6 | 7f36y | going Standard | AW | 10 runners | rating band 0-60 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Midnight's Dream (hrs_36207563) | 5yo G | 135lb | OR 60 | draw 7 | jockey Clifford Lee | trainer Joseph Parr (14d 0/3) | headgear p | last run 35 days | form 535112 | MARKET 20.8% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    comment: Midnight's Dream bids to build on a second last time out, and he won two starts back and again three starts back, so he arrives in cracking form with two wins in his last six.
    DATA: model 32.3% | style Midfield (led 3% of runs) | runs in data 16 | last 3: 13 Oct Wolverhampton Flat 7.2f Standard 1/9; 15 Oct Southwell (AW) Flat 7f Standard 1/13 fig 68; 27 Oct Wolverhampton (AW) Flat 7f Standard 2/11 fig 61
    DATA for: Best recent form figure 68, 12 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Official rating 60, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- The Caribbean (hrs_35025592) | 5yo G | 134lb | OR 59 | draw 1 | jockey Tom Eaves | trainer Thomas Faulkner (14d 0/7) | headgear b | last run 12 days | form 078472 | MARKET 13.9% | 09:00 median 5.50 | Matchbook 7.80
    comment: The risk is that he's yet to win in his last six starts, with finishes of seventh, fourth and eighth before that.
    DATA: model 16.2% | style Held up (led 3% of runs) | runs in data 7 | last 3: 13 Oct Wolverhampton Flat 6.1f Standard 4/12; 27 Oct Wolverhampton (AW) Flat 7f Standard 7/11 fig 55; 19 Nov Lingfield (AW) Flat 7f Standard 2/13 fig 59
    DATA for: Official rating 59, 6 lb above field average
    DATA against: Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Mister Sky Blue (hrs_43605611) | 4yo G | 121lb | OR 45 | draw 4 | jockey Laura Coughlan(3) | trainer Gemma Tutty (14d 1/6) | headgear - | last run 6 days | form 444443 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.00
    comment: Mister Sky Blue was third last time out and has finished fourth in each of the five runs before that, so he is consistent but yet to win in his last six. He has run over today's trip and going, and is back quickly after six days, though 121 lb from draw 4 leaves little margin.
    DATA: model 6.5% | style Prominent (led 5% of runs) | runs in data 13 | last 3: 30 Sep Catterick Flat 6f Good 4/10; 29 Oct Southwell (AW) Flat 7f Standard 4/12 fig 58; 25 Nov Newcastle (AW) Flat 7f Standard 3/12 fig 46
    DATA for: Recent figures 13 lb above its current mark (looks well handicapped); Carries 7 lb less than average
    DATA against: Official rating 45, 8 lb below field average
- Sanditon (hrs_45855138) | 4yo G | 125lb | OR 50 | draw 8 | jockey Jack Callan | trainer Charlie Johnston (14d 0/14) | headgear p | last run 7 days | form 752792 | MARKET 11.9% | 09:00 median 6.50 | Matchbook 8.40
    comment: Sanditon is winless in his last six, though a second last time out and another second four starts back show he can get involved, and he's back quickly after seven days.
    DATA: model 4.3% | style Midfield (led 4% of runs) | runs in data 21 | last 3: 13 Oct Wolverhampton Flat 7.2f Standard 7/9; 29 Oct Southwell (AW) Flat 7f Standard 9/13 fig 46; 24 Nov Lingfield (AW) Flat 7f Standard 2/11 fig 48
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 48, 8 lb below field average; Trainer 0 wins from 14 runs, last 14 days
- Fulford Cross (hrs_50036427) | 4yo G | 122lb | OR 47 | draw 2 | jockey Callum Shepherd | trainer David Simcock (14d 3/13) | headgear - | last run 49 days | form 555585 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 9.40
    comment: Fulford Cross is hard to fancy, winless in his last six with a string of fifths and an eighth, and he returns after 49 days off.
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 27 Aug Southwell Flat 7.1f Standard 5/10; 10 Sep Lingfield Flat 7f Standard 8/10; 13 Oct Wolverhampton Flat 7.2f Standard 5/9
    DATA for: Trainer 23% wins (3/13), last 14 days; Carries 6 lb less than average
    DATA against: Official rating 47, 6 lb below field average
- Bomb Squad (hrs_21673918) | 8yo G | 133lb | OR 58 | draw 3 | jockey P. J. McDonald | trainer John Mackie (14d 0/7) | headgear p | last run 12 days | form 136677 | MARKET 9.5% | 09:00 median 9.00 | Matchbook 9.60
    comment: The risk is a form line of two sevenths last time out and two starts back, with his win six starts back.
    DATA: model 7.1% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 21 Sep Wolverhampton Flat 6.1f Standard 6/10; 30 Oct Newcastle (AW) Flat 7f Standard 7/11 fig 54; 19 Nov Lingfield (AW) Flat 7f Standard 7/13 fig 55
    DATA for: Official rating 58, 5 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions
- Twitch (hrs_27902476) | 9yo G | 131lb | OR 56 | draw 9 | jockey Georgia Dobie | trainer Craig Benton (14d 0/2) | headgear b | last run 7 days | form 421618 | MARKET 8.9% | 09:00 median 10.00 | Matchbook 10.00
    comment: Twitch won two starts back and four starts back, yet he was eighth last time out and has only seven days to recover, which tempers the upbeat pattern.
    DATA: model 13.7% | style Prominent (led 3% of runs) | runs in data 11 | last 3: 5 Oct Kempton Flat 7f Standard To Slow 6/13; 27 Oct Wolverhampton (AW) Flat 7f Standard 1/11 fig 56; 24 Nov Lingfield (AW) Flat 7f Standard 8/11 fig 48
    DATA for: Has won at this trip or further
    DATA against: Aged 9, older than most of this field
- Cooramook (hrs_44721740) | 4yo F | 133lb | OR 58 | draw 10 | jockey Daniel Muscutt | trainer Mark Loughnane (14d 1/21) | headgear v (1st time) | last run 12 days | form 622049 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 17.00
    comment: The risk is a disappointing ninth last time out, with the yard also short of form at 1/21 in the last 14 days.
    DATA: model 6.7% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 30 Jul Wolverhampton Flat 7.2f Standard 10/12; 27 Oct Wolverhampton (AW) Flat 7f Standard 4/9 fig 56; 19 Nov Lingfield (AW) Flat 7f Standard 9/13 fig 50
    DATA for: Official rating 58, 5 lb above field average; First-time headgear
- Conquest of Power (hrs_30231957) | 6yo G | 121lb | OR 45 | draw 5 | jockey Rhys Elliott(5) | trainer Mark Usher (14d 2/11) | headgear - | last run 141 days | form 938446 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 27.00
    comment: Winless in his last six, Conquest of Power was sixth last time out and a fourth two starts back, and a 141-day break leaves fitness a question.
    DATA: model 3.8% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 3 May Salisbury Flat 6f Good To Firm 4/7; 7 Jul Wolverhampton Flat 6.1f Standard 4/9; 13 Jul Lingfield Flat 8f Standard 6/9
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 45, 8 lb below field average; Returns from a 141-day break
- Havana Halo (hrs_43508346) | 4yo F | 127lb | OR 52 | draw 6 | jockey Hector Crouch | trainer Dominic Ffrench Davis (14d 0/1) | headgear - | last run 28 days | form 627808 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 44.00
    comment: Havana Halo has been out of the first six in her last four starts, with an eighth last time out, though a second five starts back shows she has more ability than that. She has run over today's trip and going, but she is winless in recent starts and has 127 lb from stall 6.
    DATA: model 3.4% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 6 Oct Brighton Flat 7f Good To Firm 8/10; 19 Oct Bath Flat 8f Good To Soft 11/14 fig 37; 3 Nov Wolverhampton (AW) Flat 7f Standard 8/10 fig 45
    DATA against: Best recent form figure 45, 11 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 7:15 Wolverhampton (AW) | race_id rac_32306147393 | ARC £1M Bonus Handicap Stakes
Flat | Class 4 | 7f36y | going Standard | AW | 11 runners | rating band 0-80 | age 3yo+
DATA pace: Lone leader - Sergeant Pep is the only habitual front-runner and may be allowed an easy lead.
- Chalk Mountain (hrs_31631355) | 6yo G | 134lb | OR 79 | draw 4 | jockey Alfie Redman(7) | trainer Zoe Hawkins (14d 1/4) | headgear t | last run 13 days | form 634862 | MARKET 16.6% | 09:00 median 5.00 | Matchbook 5.40 | CHECK (skip line 4.75)
    comment: Chalk Mountain arrives fresh from a second last time out just 13 days ago and has run over today's trip and going, but he is yet to win in his last six starts, with a sixth and an eighth in that run.
    DATA: model 12.2% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 14 Oct Kempton (AW) Flat 7f Standard / Slow 8/12 fig 75; 2 Nov Wolverhampton (AW) Flat 7f Standard 6/9 fig 71; 18 Nov Kempton (AW) Flat 7f Standard / Slow 2/12 fig 83
    DATA for: Best recent form figure 83, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Dragon Leader (hrs_34472886) | 5yo G | 136lb | OR 81 | draw 2 | jockey Georgia Dobie | trainer Clive Cox (14d 1/6) | headgear - | last run 206 days | form 0-6352 | MARKET 15.7% | 09:00 median 4.50 | Matchbook 6.80
    comment: Runner-up last time out and a fifth and a third before that, Dragon Leader is consistent without yet being a winner, and he has run over today's trip and going before.
    DATA: model 13.6% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 20 Mar Wolverhampton Flat 7.2f Standard 3/10; 16 Apr Newmarket Flat 7f Good 5/18; 9 May Lingfield Flat 7.6f Good To Firm 2/8
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 206-day break
- Tonal (hrs_34525995) | 6yo G | 135lb | OR 80 | draw 8 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 3/37) | headgear p | last run 11 days | form 501023 | MARKET 14.0% | 09:00 median 6.00 | Matchbook 6.60
    comment: Tonal showed solid recent form with a third last time out and a second the run before, and he's fresh enough after 11 days with experience of today's trip and going.
    DATA: model 9.6% | style Held up (led 4% of runs) | runs in data 9 | last 3: 13 Sep Bath Flat 8f Good To Soft 10/10; 2 Nov Wolverhampton (AW) Flat 7f Standard 2/9 fig 80; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 3/11 fig 79
    DATA for: Best recent form figure 80, 6 lb above field average; Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Reciprocated (hrs_52054254) | 3yo G | 132lb | OR 77 | draw 1 | jockey Kevin Stott | trainer David Loughnane (14d 3/14) | headgear t | last run 8 days | form 006525 | MARKET 14.0% | 09:00 median 6.00 | Matchbook 6.40
    comment: Reciprocated is yet to win in his last six, though a second two starts back and a fifth last time out show he's competitive, and he's back quickly after eight days.
    DATA: model 13.9% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 19 Oct Wolverhampton (AW) Flat 7f Standard 5/12 fig 78; 2 Nov Wolverhampton (AW) Flat 7f Standard 2/7 fig 73; 23 Nov Wolverhampton (AW) Flat 7f Standard 5/10 fig 73
    DATA for: Best recent form figure 78, 4 lb above field average; Trainer 21% wins (3/14), last 14 days
- Sergeant Pep (hrs_29917965) | 6yo G | 134lb | OR 79 | draw 11 | jockey Hector Crouch | trainer Clive Cox (14d 1/6) | headgear - | last run 29 days | form 232323 | MARKET 13.3% | 09:00 median 6.00 | Matchbook 7.20
    comment: Sergeant Pep has been placed in all six recent runs, finishing third last time out, with a second two starts back, and has run over today's trip and going before.
    DATA: model 16.6% | style Leader (led 38% of runs) | runs in data 6 | last 3: 29 Aug Windsor Flat 6.1f Soft 3/9; 11 Sep Salisbury Flat 6f Soft 2/8; 2 Nov Wolverhampton (AW) Flat 7f Standard 3/9 fig 78
    DATA for: Best recent form figure 78, 4 lb above field average; Good recent finishing positions; Pace: may get an uncontested lead
- Enricher (hrs_53689713) | 3yo G | 132lb | OR 77 | draw 10 | jockey Clifford Lee | trainer William Muir & Chris Grassick (14d 0/9) | headgear p | last run 13 days | form 099617 | MARKET 9.5% | 09:00 median 8.50 | Matchbook 10.00
    comment: Beaten into seventh last time out, he won two starts back, and he's back quickly after 13 days, having run over today's trip and going before.
    DATA: model 9.6% | style Held up (led 4% of runs) | runs in data 6 | last 3: 14 Oct Kempton (AW) Flat 7f Standard / Slow 6/12 fig 73; 2 Nov Wolverhampton (AW) Flat 7f Standard 1/7 fig 72; 18 Nov Kempton (AW) Flat 7f Standard / Slow 7/12 fig 71
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Packetofbiscuits (hrs_39960368) | 4yo G | 124lb | OR 69 | draw 7 | jockey Tyler Heard | trainer John Mackie (14d 0/7) | headgear b | last run 14 days | form 260752 | MARKET 6.6% | 09:00 median 11.00 | Matchbook 15.50
    DATA: model 5.6% | style Midfield (led 3% of runs) | runs in data 17 | last 3: 24 Oct Southwell (AW) Flat 7f Standard 7/14 fig 65; 5 Nov Southwell (AW) Flat 8f Standard 5/12 fig 60; 17 Nov Southwell (AW) Flat 7f Standard 2/11 fig 72
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Official rating 69, 7 lb below field average
- Viking Glory (hrs_55763918) | 3yo G | 123lb | OR 68 | draw 6 | jockey Lloyd Applegate(7) | trainer Dr Richard Newland (14d 2/17) | headgear tp | last run 9 days | form 174714 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 34.00
    comment: In his favour, he was fourth last time out just nine days ago and has run over today's trip and going.
    DATA: model 8.1% | style Prominent (led 8% of runs) | runs in data 11 | last 3: 28 Sep Brighton Flat 7f Good To Firm 7/10; 21 Oct Kempton (AW) Flat 7f Standard / Slow 1/10 fig 67; 22 Nov Lingfield (AW) Flat 7f Standard 4/11 fig 64
    DATA for: Has won at this trip or further; Carries 8 lb less than average
    DATA against: Best recent form figure 67, 7 lb below field average; Official rating 68, 8 lb below field average
- Warm Spell (hrs_35149429) | 5yo G | 136lb | OR 81 | draw 5 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 1/21) | headgear - | last run 206 days | form 933-80 | MARKET 2.6% | 09:00 median 23.00 | Matchbook 50.00
    comment: The main risk is a 206-day absence, with a yard cold at one success from 21 lately.
    DATA: model 4.6% | style Unknown | runs in data 2 | last 3: 18 Apr Thirsk Flat 7f Good 8/12; 9 May Haydock Flat 7f Good To Soft 10/10
    DATA against: Last-run finishing speed -6.7% vs that field (faded); Returns from a 206-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Mighty Vega (hrs_51273138) | 3yo G | 125lb | OR 70 | draw 9 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/22) | headgear tp | last run 9 days | form 307500 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 48.00
    comment: Mighty Vega is winless in his last six, with unplaced efforts in his last two outings, and the yard's 1/22 record is a concern.
    DATA: model 3.5% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 22 Oct Southwell (AW) Flat 6f Standard 5/9 fig 69; 5 Nov Chelmsford (AW) Flat 7.5f Standard 11/11 fig 54; 22 Nov Lingfield (AW) Flat 7f Standard 10/11 fig 60
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 69, 5 lb below field average; Official rating 70, 6 lb below field average
- One Smack Mac (hrs_412692826) | 4yo G | 135lb | OR 80 | draw 3 | jockey William Carver | trainer Jamie Osborne (14d 0/6) | headgear - | last run 14 days | form 090000 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 55.00
    comment: The main risk is a winless recent run, carrying 135 lb from stall three.
    DATA: model 2.8% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 3 Sep Salisbury Flat 8f Good To Soft 11/11; 13 Oct Leicester Flat 7f Good To Soft 15/17; 17 Nov Southwell (AW) Flat 8f Standard 12/13 fig 64
    DATA against: Best recent form figure 64, 10 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Last-run finishing speed -5.2% vs that field (faded); Poor recent finishing positions

## 7:45 Wolverhampton (AW) | race_id rac_32306149330 | Make The Move To Midnite Handicap Stakes
Flat | Class 4 | 1m1f104y | going Standard | AW | 7 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Sea Founder (hrs_43131634) | 4yo G | 136lb | OR 76 | draw 8 | jockey Hector Crouch | trainer Richard Hughes (14d 1/12) | headgear - | last run 26 days | form 626093 | MARKET 22.8% | 09:00 median 3.75 | Matchbook 4.30 | CHECK (skip line 3.56)
    comment: The risk is that he's yet to win in his last six starts and a ninth two starts back shows his inconsistency.
    DATA: model 5.9% | style Held up (led 3% of runs) | runs in data 13 | last 3: 30 Sep Kempton Flat 8f Standard To Slow 13/13; 19 Oct Bath Flat 8f Good To Soft 9/9 fig 53; 5 Nov Chelmsford (AW) Flat 7.5f Standard 3/11 fig 74
    DATA for: Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- The Sweet Escape (hrs_50875146) | 4yo G | 138lb | OR 78 | draw 4 | jockey Laura Pearson | trainer David Loughnane (14d 3/14) | headgear t | last run 15 days | form 121051 | MARKET 20.0% | 09:00 median 4.33 | Matchbook 4.80
    DATA: model 12.8% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 5 Sep Haydock Flat 8f Soft 10/12; 9 Oct Newmarket Flat 7f Good To Soft 5/11; 16 Nov Wolverhampton (AW) Flat 9.5f Standard 1/12 fig 77
    DATA for: Trainer 21% wins (3/14), last 14 days; Last-run finishing speed +4.0% vs that field (finished strongly); Has won at this trip or further
- Great Blasket (hrs_30865961) | 6yo G | 136lb | OR 76 | draw 7 | jockey Oliver Hoodless(7) | trainer James Owen (14d 5/44) | headgear v | last run 11 days | form 332342 | MARKET 13.1% | 09:00 median 7.00 | Matchbook 7.20
    comment: Great Blasket is a consistent sort, finishing second last time out, 11 days ago, and in the first four in all six recent runs, and he has run over today's trip and going before. Yet to win in that spell, he carries 136 lb from stall seven, which is the main risk.
    DATA: model 16.4% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 7 Oct Nottingham Flat 10.2f Good To Soft 3/10; 22 Oct Newmarket Flat 10f Soft 4/9 fig 76; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 2/11 fig 76
    DATA for: Good recent finishing positions
- Zryan (hrs_35812490) | 5yo G | 142lb | OR 82 | draw 1 | jockey Conor Whiteley(5) | trainer David O'Meara (14d 2/11) | headgear - | last run 14 days | form 260900 | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.60
    comment: Winless in his last six, with a second six starts back his best finish, but he runs off an official 82 from stall 1.
    DATA: model 6.8% | style Held up (led 5% of runs) | runs in data 8 | last 3: 2 May Newmarket Flat 8f Good To Firm 9/13; 15 May York Flat 10.3f Good 11/15; 17 Nov Southwell (AW) Flat 8f Standard 11/13 fig 66
    DATA for: Official rating 82, 6 lb above field average; Has won at this trip or further
    DATA against: Best recent form figure 66, 7 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Last-run finishing speed -3.4% vs that field (faded); Poor recent finishing positions; Carries 7 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Silent City (hrs_53476080) | 4yo F | 137lb | OR 77 | draw 5 | jockey Sean Dylan Bowen | trainer Roger Varian (14d 5/10) | headgear - | last run 14 days | form -36588 | MARKET 12.6% | 09:00 median 7.00 | Matchbook 7.60
    comment: The risk is a poor recent book, with eighth in her last two starts and yet to win in that spell.
    DATA: model 14.3% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 30 Sep Kempton Flat 8f Standard To Slow 5/13; 22 Oct Newmarket Flat 8f Soft 8/15 fig 73; 17 Nov Southwell (AW) Flat 8f Standard 8/13 fig 71
    DATA for: Trainer 50% wins (5/10), last 14 days
- The Anthony Gover (hrs_62615126) | 3yo G | 130lb | OR 72 | draw 3 | jockey Gina Mangan | trainer Dr Richard Newland (14d 2/17) | headgear b | last run 10 days | form 113231 | MARKET 12.2% | 09:00 median 6.50 | Matchbook 8.80
    comment: He has run over today's trip and going and is fit after ten days, but 130 lb from draw 3 looks a tall order.
    DATA: model 30.3% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 19 Oct Wolverhampton (AW) Flat 9.5f Standard 2/10 fig 64; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 3/9 fig 67; 21 Nov Lingfield (AW) Flat 8f Standard 1/11 fig 75
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
- Variety Act (hrs_59025505) | 3yo G | 129lb | OR 71 | draw 2 | jockey Rhys Elliott(5) | trainer Gary Hanmer (14d 1/6) | headgear p | last run 46 days | form -34413 | MARKET 6.4% | 09:00 median 15.00 | Matchbook 15.00
    comment: Third last time out and a winner two starts back, but Variety Act is a gelding with just one win in his last five and a 46-day absence to overcome, while carrying 129 lb from stall two.
    DATA: model 13.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 1 Sep Wolverhampton Flat 9.5f Standard 4/6; 28 Sep Wolverhampton Flat 9.5f Standard 1/11; 16 Oct Newcastle (AW) Flat 10f Standard 3/11 fig 71
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 71, 5 lb below field average

## 8:15 Wolverhampton (AW) | race_id rac_32306151267 | Midnite A Next Generation Betting App Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 1m4f51y | going Standard | AW | 7 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Nolton Cross (hrs_27535627) | 7yo G | 142lb | OR 82 | draw 4 | jockey Hector Crouch | trainer Hugo Palmer (14d 0/6) | headgear p | last run 26 days | form 525535 | MARKET 30.6% | 09:00 median 3.00 | Matchbook 3.05 | CHECK (skip line 2.85)
    comment: Nolton Cross has been consistent without a win, with a third two starts back and a second five starts back, and he has run over today's trip and going before.
    DATA: model 16.9% | style Midfield (led 5% of runs) | runs in data 12 | last 3: 22 Sep Southwell Flat 12.1f Standard 5/10; 2 Oct Wolverhampton Flat 12.2f Standard 3/5; 5 Nov Southwell (AW) Flat 12f Standard 5/9 fig 80
    DATA for: Best recent form figure 80, 9 lb above field average; Official rating 82, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Moment of Light (hrs_55454189) | 3yo G | 137lb | OR 81 | draw 7 | jockey Luke Morris | trainer James Owen (14d 5/44) | headgear - | wind surgery | last run 28 days | form 6-1149 | MARKET 24.5% | 09:00 median 3.75 | Matchbook 3.80
    comment: Moment of Light won two of his last five, a winner three starts back and again four starts back, and has run over today's trip, so he rates a real threat on 137 lb. The risk is a ninth last time out, though 28 days off may help freshen him.
    DATA: model 43.5% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 7 Sep Newton Abbot Hurdle 16.8f Good 1/7; 26 Sep Market Rasen Hurdle 16.6f Good 2/7; 3 Nov Sedgefield Hurdle 17f Good 3/8 fig 95
    DATA for: Good recent finishing positions
- Sibling Rivelry (hrs_50282155) | 4yo F | 133lb | OR 73 | draw 6 | jockey Callum Shepherd | trainer David Simcock (14d 3/13) | headgear - | last run 89 days | form 734221 | MARKET 17.0% | 09:00 median 5.00 | Matchbook 5.90
    comment: She has run over today's trip and going, which is a plus.
    DATA: model 16.7% | style Held up (led 4% of runs) | runs in data 7 | last 3: 31 Jul Newmarket Flat 12f Good To Firm 2/4; 20 Aug Newmarket Flat 12f Good To Firm 2/5; 3 Sep Lingfield Flat 12f Standard 1/6
    DATA for: Trainer 23% wins (3/13), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Serious Look (hrs_31117814) | 6yo G | 130lb | OR 70 | draw 1 | jockey Tom Eaves | trainer Thomas Faulkner (14d 0/7) | headgear - | last run 29 days | form 155872 | MARKET 7.8% | 09:00 median 9.00 | Matchbook 15.50
    comment: Last time out he was a second, but that sits among a seventh, an eighth and two fifths before it, with his only win six starts back, so consistency is a worry.
    DATA: model 6.4% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 17 Aug Wolverhampton Flat 12.2f Standard 8/10; 11 Sep Doncaster Flat 8f Good 7/13; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 2/9 fig 69
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 70, 6 lb below field average
- Caramay (hrs_33744060) | 6yo M | 133lb | OR 73 | draw 2 | jockey Rhys Elliott(5) | trainer William Muir & Chris Grassick (14d 0/9) | headgear p | last run 174 days | form 333354 | MARKET 7.7% | 09:00 median 10.00 | Matchbook 14.50
    DATA: model 5.6% | style Held up (led 5% of runs) | runs in data 9 | last 3: 4 May Kempton Flat 12f Standard To Slow 3/7; 22 May Goodwood Flat 12f Good 5/9; 10 Jun Kempton Flat 12f Standard To Slow 4/9
    DATA for: Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 174-day break; Pace: steady gallop likely, hard to come from off the pace
- Appier (hrs_25427731) | 7yo G | 136lb | OR 76 | draw 5 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 3/45) | headgear - | last run 52 days | form 613460 | MARKET 7.7% | 09:00 median 12.00 | Matchbook 12.50
    comment: The risk is a 52-day absence, plus an unplaced run last time out and a sixth two starts back.
    DATA: model 3.9% | style Held up (led 4% of runs) | runs in data 11 | last 3: 29 Aug Goodwood Flat 14f Soft 4/9; 19 Sep Newmarket Flat 18f Good 6/6; 10 Oct Newmarket Flat 18f Good 27/29
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Lyric (hrs_35554610) | 5yo G | 140lb | OR 80 | draw 3 | jockey Clifford Lee | trainer Ian Williams (14d 3/37) | headgear - | last run 48 days | form 07/0-0 | MARKET 4.7% | 09:00 median 19.00 | Matchbook 21.00
    comment: The risk is that form.
    DATA: model 7.0% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 20 Mar Musselburgh Hurdle 17.4f Good To Soft 8/10; 3 Jun Warwick Hurdle 16f Good 6/7; 14 Oct Kempton (AW) Flat 11f Standard / Slow 12/13 fig 63
    DATA against: Best recent form figure 63, 8 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Poor recent finishing positions
