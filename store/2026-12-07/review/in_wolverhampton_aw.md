# Card review packet: Wolverhampton (AW), 2026-12-07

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


## 5:00 Wolverhampton (AW) | race_id rac_32306802099 | AWC £1M Bonus Nursery Handicap Stakes
Flat | Class 6 | 1m0f142y | going Standard | AW | 13 runners | rating band 0-65 | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Eagle Storm (hrs_17389956423) | 2yo F | 141lb | OR 65 | draw 7 | jockey Harry Vigors(5) | trainer Jennie Candlish (14d 9/24) | headgear - | last run 2 days | form 836111 | MARKET 39.9% | 09:00 median 2.00 | Matchbook 2.20
    comment: Eagle Storm arrives on a four-timer-chasing streak, winning last time out, two starts back and three starts back, and she has run over today's trip and going before, with a yard in cracking form (9 from 24). The one concern is a quick turnaround, just two days since her last run, while carrying 141 lb from stall seven.
    DATA: model 24.8% | style Held up (led 3% of runs) | runs in data 6 | last 3: 6 Nov Newcastle (AW) Flat 7f Standard 1/11 fig 61; 21 Nov Newcastle (AW) Flat 8f Standard 1/9 fig 67; 5 Dec Newcastle (AW) Flat 7f Standard 1/14 fig 69
    DATA for: Best recent form figure 69, 12 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 65, 7 lb above field average; Trainer 38% wins (9/24), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 12 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Sovereigns High (hrs_65870126) | 2yo C | 135lb | OR 65 | draw 10 | jockey Rhys Clutterbuck | trainer Ralph Beckett (14d 2/11) | headgear - | last run 47 days | form 838676 | MARKET 13.4% | 09:00 median 6.00 | Matchbook 6.60
    comment: The main risk is a 47-day layoff, while he also carries 135 lb from stall 10.
    DATA: model 8.5% | style Held up (led 5% of runs) | runs in data 7 | last 3: 19 Sep Chester Flat 7f Heavy 6/11; 30 Sep Musselburgh Flat 7.1f Good To Soft 7/8; 21 Oct Kempton (AW) Flat 7f Standard / Slow 6/14 fig 63
    DATA for: Best recent form figure 63, 6 lb above field average; Official rating 65, 7 lb above field average
    DATA against: Poor recent finishing positions; Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Lopefernza (hrs_65710869) | 2yo G | 131lb | OR 61 | draw 1 | jockey Jack Doughty | trainer David Loughnane (14d 4/13) | headgear t | last run 12 days | form 667551 | MARKET 11.3% | 09:00 median 6.50 | Matchbook 8.60
    comment: Fresh from a win last time out just 12 days ago, Lopefernza comes here in form, though that followed a string of fifth, fifth, seventh and sixth-placed runs. He has run over today's trip and going, and carries 131 lb from stall 1.
    DATA: model 15.3% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 24 Sep Southwell Flat 7.1f Standard 5/12; 29 Oct Southwell (AW) Flat 7f Standard 5/13 fig 55; 25 Nov Kempton (AW) Flat 8f Standard / Slow 1/14 fig 61
    DATA for: Best recent form figure 61, 4 lb above field average; Trainer 31% wins (4/13), last 14 days; Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further
- Arkenforce (hrs_17393457774) | 2yo C | 132lb | OR 62 | draw 4 | jockey Kevin Stott | trainer Michael Appleby (14d 6/26) | headgear - | last run 12 days | form 805 | MARKET 8.3% | 09:00 median 9.00 | Matchbook 11.50
    comment: Arkenforce is winless in his last three, though a fifth last time out, just 12 days ago, suggests he's holding his form, and he has run over today's trip and going.
    DATA: model 10.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 8 Oct Bath Flat 8f Good 8/13; 27 Oct Wolverhampton (AW) Flat 8.5f Standard 11/12 fig 30; 25 Nov Newcastle (AW) Flat 8f Standard 5/12 fig 49
    DATA for: Trainer 23% wins (6/26), last 14 days
    DATA against: Best recent form figure 49, 8 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Wild Mary's Rose (hrs_17393849942) | 2yo F | 130lb | OR 60 | draw 3 | jockey Rowan Scott | trainer Gemma Tutty (14d 3/14) | headgear - | last run 33 days | form 44 | MARKET 6.8% | 09:00 median 11.00 | Matchbook 14.00
    comment: Fourth last time out, and a fourth two starts back, so Wild Mary's Rose is consistent but yet to win in her last two outings, and she has run over today's trip before.
    DATA: model 10.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 16 Oct Redcar Flat 8f Good 4/10 fig 64; 4 Nov Musselburgh Flat 7f Good To Soft 4/8 fig 54
    DATA for: Best recent form figure 64, 7 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 21% wins (3/14), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Storm Force Ten (hrs_17390466450) | 2yo G | 134lb | OR 64 | draw 6 | jockey William Carver | trainer Jamie Osborne (14d 0/4) | headgear b | last run 19 days | form 035557 | MARKET 4.1% | 09:00 median 17.00 | Matchbook 26.00
    comment: The risk is a seventh last time out and 134 lb from stall 6, with him yet to win in his last six.
    DATA: model 9.9% | style Held up (led 4% of runs) | runs in data 6 | last 3: 17 Sep Southwell Flat 7.1f Standard 5/11; 15 Oct Brighton Flat 6f Good 5/6 fig 41; 18 Nov Kempton (AW) Flat 8f Standard / Slow 7/11 fig 59
    DATA for: Official rating 64, 6 lb above field average
    DATA against: Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Passerine (hrs_63422716) | 2yo F | 133lb | OR 63 | draw 5 | jockey Joe Leavy | trainer Richard Hannon (14d 3/18) | headgear - | last run 39 days | form 452430 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 30.00
    comment: Passerine is consistent without being flashy, with a third two starts back and a second four starts back among her last six outings, and she has run on today's going before.
    DATA: model 11.7% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 6 Oct Leicester Flat 6f Good To Firm 4/13; 15 Oct Brighton Flat 6f Good 3/6 fig 67; 29 Oct Southwell (AW) Flat 7f Standard 10/13 fig 58
    DATA for: Best recent form figure 67, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Aminaty (hrs_63811307) | 2yo F | 122lb | OR 52 | draw 12 | jockey Jason Watson | trainer Andrew Balding (14d 3/30) | headgear - | last run 110 days | form 0780 | MARKET 3.0% | 09:00 median 21.00 | Matchbook 38.00
    comment: Aminaty is hard to fancy, winless in her last four and beaten out of the places each time, including an eighth and a seventh in her last three, and she returns after 110 days off.
    DATA: model 2.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 9 Jul Epsom Downs Flat 7f Good To Firm 7/8; 30 Jul Epsom Downs Flat 7f Good To Firm 8/9; 19 Aug Kempton Flat 7f Standard To Slow 11/13
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 52, 6 lb below field average; Last-run finishing speed -3.6% vs that field (faded); Poor recent finishing positions; Returns from a 110-day break
- Cinq Coins (hrs_17390311043) | 2yo G | 132lb | OR 62 | draw 8 | jockey Cieren Fallon | trainer Roger Teal (14d 1/9) | headgear - | last run 15 days | form 578 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 40.00
    comment: Cinq Coins is winless in his last three, finishing eighth last time out, a seventh two starts back and a fifth three starts back, so the trend is the wrong way. He has run over today's trip and going and is fresh enough after 15 days, but 132 lb from stall eight is a lot to ask off 62.
    DATA: model 1.8% | style Held up (led 5% of runs) | runs in data 3 | last 3: 6 Aug Brighton Flat 7f Good To Firm 5/5; 23 Sep Kempton Flat 8f Standard To Slow 7/9; 22 Nov Lingfield (AW) Flat 8f Standard 8/10 fig 41
    DATA against: Best recent form figure 41, 16 lb below field average; Recent figures 21 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Stansfield Dream (hrs_17393703922) | 2yo F | 123lb | OR 53 | draw 9 | jockey David Egan | trainer Harry Eustace (14d 0/2) | headgear p (1st time) | last run 18 days | form 006 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 65.00
    comment: Stansfield Dream is winless in her last three, finishing sixth last time out and unplaced in the two runs before, so she is hard to fancy.
    DATA: model 1.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 15 Oct Brighton Flat 7f Good 12/12 fig 28; 2 Nov Chelmsford (AW) Flat 7f Standard 10/12; 19 Nov Lingfield (AW) Flat 7f Standard 6/8 fig 36
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Best recent form figure 36, 21 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Official rating 53, 5 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Hey Dude (hrs_64555400) | 2yo G | 125lb | OR 55 | draw 11 | jockey Paddy Bradley | trainer Mark Loughnane (14d 2/21) | headgear p (1st time) | last run 137 days | form 009 | MARKET 1.8% | 09:00 median 29.00 | Matchbook 100.00
    comment: Hey Dude returns after 137 days off, having finished ninth last time out and unplaced in the two runs before, so he is yet to win in recent starts.
    DATA: model 0.8% | style Held up (led 5% of runs) | runs in data 3 | last 3: 29 Jun Windsor Flat 6.1f Good To Firm 11/11; 14 Jul Wolverhampton Flat 7.2f Standard 12/12; 23 Jul Doncaster Flat 7f Good To Firm 9/9
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Returns from a 137-day break; Pace: steady gallop likely, hard to come from off the pace
- Alice Rocks (hrs_65035985) | 2yo F | 115lb | OR 45 | draw 2 | jockey Isobelle Chalmers(7) | trainer George Baker (14d 0/8) | headgear - | last run 153 days | form 596 | MARKET 1.5% | 09:00 median 34.00 | Matchbook 120.00
    comment: Winless in her last three, with a sixth last time out, a ninth two starts back and a fifth three starts back, Alice Rocks returns after 153 days off and is hard to fancy.
    DATA: model 0.6% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 27 May Kempton Flat 6f Standard To Slow 5/5; 23 Jun Newbury Flat 6f Good To Firm 9/10; 7 Jul Brighton Flat 7f Good To Firm 6/6
    DATA for: Carries 14 lb less than average
    DATA against: Official rating 45, 13 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Returns from a 153-day break
- Agnes Hathaway (hrs_64168048) | 2yo F | 123lb | OR 53 | draw 13 | jockey Clifford Lee | trainer Joseph Parr (14d 0/3) | headgear - | last run 146 days | form 87966 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 75.00
    comment: Agnes Hathaway is winless in her last five, though back-to-back sixths show a slight upturn, and she has run on today's going before.
    DATA: model 2.5% | style Held up (led 4% of runs) | runs in data 5 | last 3: 11 Jun Nottingham Flat 5f Soft 9/9; 2 Jul Kempton Flat 7f Standard To Slow 6/8; 14 Jul Leicester Flat 7f Good To Firm 6/10
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 53, 5 lb below field average; Poor recent finishing positions; Returns from a 146-day break; Pace: steady gallop likely, hard to come from off the pace

## 5:30 Wolverhampton (AW) | race_id rac_32306804036 | AW Trials Day - Lingfield 2nd January 2027 Fillies' Novice Stakes (GBB Race)
Flat | Class 4 | 0m7f36y | going Standard | AW | 7 runners | rating band - | age 3yo+
DATA pace: Lone leader - Rajiba is the only habitual front-runner and may be allowed an easy lead.
- Rajiba (hrs_58534875) | 3yo F | 128lb | OR 73 | draw 3 | jockey David Egan | trainer Richard Hughes (14d 0/8) | headgear - | last run 18 days | form -23642 | MARKET 42.1% | 09:00 median 2.10 | Matchbook 2.24
    DATA: model 29.4% | style Leader (led 38% of runs) | runs in data 5 | last 3: 17 Jul Newbury Flat 8f Good To Firm 6/10; 31 Jul Wolverhampton Flat 7.2f Standard 4/10; 19 Nov Lingfield (AW) Flat 6f Standard 2/5 fig 69
    DATA for: Best recent form figure 69, 12 lb above field average; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Wedding (hrs_54463640) | 3yo F | 128lb | OR 70 | draw 4 | jockey Kieran Shoemark | trainer Aidan O'Brien (14d 0/0) | headgear - | last run 204 days | form 567 | MARKET 27.0% | 09:00 median 3.25 | Matchbook 3.55
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 8 Apr Gowran Park Flat 7.8f Soft 5/7; 10 May Leopardstown Flat 10f Good 6/10; 17 May Naas Flat 8f Good 7/8
    DATA against: Returns from a 204-day break
- Hasita (hrs_53116427) | 3yo F | 128lb | OR 72 | draw 1 | jockey Megan Smith(7) | trainer George Boughey (14d 2/21) | headgear - | last run 97 days | form 334543 | MARKET 18.2% | 09:00 median 4.50 | Matchbook 5.70
    DATA: model 18.2% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 11 Jul Navan Flat 5.8f Good 5/13; 7 Aug Gowran Park Flat 7f Good 4/7; 1 Sep Gowran Park Flat 7f Yielding 3/14
    DATA against: Returns from a 97-day break
- Selhurst (hrs_17396581559) | 3yo F | 128lb | OR - | draw 6 | jockey Jason Watson | trainer Andrew Balding (14d 3/30) | headgear - | last run - days | form - | MARKET 6.2% | 09:00 median 12.00 | Matchbook 18.50
    DATA: model 10.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Du Val (hrs_17395931770) | 3yo F | 128lb | OR - | draw 7 | jockey Laura Pearson | trainer David Loughnane (14d 4/13) | headgear - | last run 13 days | form 4 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 36.00
    DATA: model 17.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Nov Wolverhampton (AW) Flat 6f Standard 4/10 fig 61
    DATA for: Best recent form figure 61, 4 lb above field average; Trainer 31% wins (4/13), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Acclamique (hrs_17394100262) | 3yo F | 128lb | OR - | draw 5 | jockey Cieren Fallon | trainer William Haggas (14d 5/23) | headgear tb (1st time) | last run 12 days | form 65 | MARKET 1.7% | 09:00 median 51.00 | Matchbook 60.00
    DATA: model 7.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 22 Oct Southwell (AW) Flat 6f Standard 6/8 fig 38; 25 Nov Kempton (AW) Flat 7f Standard / Slow 5/7 fig 40
    DATA for: Trainer 22% wins (5/23), last 14 days; First-time headgear
    DATA against: Best recent form figure 40, 17 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Our Elaine (hrs_17396580516) | 3yo F | 128lb | OR - | draw 2 | jockey Ben Ffrench Davis(5) | trainer Dominic Ffrench Davis (14d 0/1) | headgear - | last run - days | form - | MARKET 1.6% | 09:00 median 51.00 | Matchbook 85.00
    DATA: model 10.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 6:00 Wolverhampton (AW) | race_id rac_32306805973 | All Weather Championship "Confined" Maiden Fillies' Stakes (For Fillies Which Have Run No More Than Three Times) (GBB Race)
Flat | Class 3 | 0m7f36y | going Standard | AW | 10 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Angelcatcher (hrs_17395449904) | 2yo F | 128lb | OR - | draw 4 | jockey Clifford Lee | trainer K. R. Burke (14d 2/7) | headgear - | last run 14 days | form 3 | MARKET 26.5% | 09:00 median 3.00 | Matchbook 3.55 | CHECK (skip line 2.85)
    DATA: model 15.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Nov Newcastle (AW) Flat 7f Standard 3/9 fig 72
    DATA for: Best recent form figure 72, 17 lb above field average; Trainer 29% wins (2/7), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Ambience (hrs_63811132) | 2yo F | 128lb | OR 78 | draw 8 | jockey Rowan Scott | trainer Kevin Philippart de Foy (14d 0/6) | headgear t | last run 41 days | form 623 | MARKET 20.8% | 09:00 median 4.00 | Matchbook 4.40
    DATA: model 18.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 16 May Newmarket Flat 6f Good 6/7; 28 Sep Wolverhampton Flat 7.2f Standard 2/7; 27 Oct Wolverhampton (AW) Flat 7f Standard 3/6 fig 68
    DATA for: Best recent form figure 68, 13 lb above field average; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Astral Mist (hrs_17394742750) | 2yo F | 128lb | OR - | draw 7 | jockey Cieren Fallon | trainer William Haggas (14d 5/23) | headgear - | last run 37 days | form 8 | MARKET 14.7% | 09:00 median 5.50 | Matchbook 6.40
    DATA: model 4.5% | style Unknown | runs in data 1 | last 3: 31 Oct Newmarket Flat 7f Good To Soft 8/11 fig 58
    DATA for: Trainer 22% wins (5/23), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Taaeqaa (hrs_17396586774) | 2yo F | 128lb | OR - | draw 1 | jockey Callum Shepherd | trainer Simon Crisford (14d 5/13) | headgear t (1st time) | last run - days | form - | MARKET 9.3% | 09:00 median 8.00 | Matchbook 11.50
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 38% wins (5/13), last 14 days; First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Girl From Havana (hrs_64556198) | 2yo F | 128lb | OR - | draw 5 | jockey Jack Doughty | trainer Dr Richard Newland (14d 1/11) | headgear - | last run 14 days | form 5 | MARKET 9.2% | 09:00 median 9.00 | Matchbook 10.00
    DATA: model 12.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Nov Wolverhampton (AW) Flat 6f Standard 5/12 fig 69
    DATA for: Best recent form figure 69, 14 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Never In Question (hrs_17396585731) | 2yo F | 128lb | OR - | draw 6 | jockey Kieran Shoemark | trainer Ed Walker (14d 2/23) | headgear - | last run - days | form - | MARKET 7.0% | 09:00 median 12.00 | Matchbook 13.50
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Spell Catcher (hrs_17393093767) | 2yo F | 128lb | OR - | draw 9 | jockey Joe Leavy | trainer Richard Hannon (14d 3/18) | headgear - | last run 61 days | form 4 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 16.50
    DATA: model 8.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 7 Oct Nottingham Flat 6.1f Good 4/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Saffron Bay (hrs_17390421601) | 2yo F | 128lb | OR - | draw 10 | jockey Jason Watson | trainer Charles Hills (14d 0/4) | headgear - | last run 100 days | form 35 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 21.00
    DATA: model 10.7% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 8 Aug Lingfield Flat 8f Standard 3/6; 29 Aug Beverley Flat 7.3f Soft 5/13
    DATA against: Returns from a 100-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Harpers Wonder (hrs_17396583645) | 2yo F | 128lb | OR - | draw 3 | jockey Shay Farmer(5) | trainer Mark Usher (14d 2/14) | headgear p (1st time) | last run - days | form - | MARKET 1.4% | 09:00 median 67.00 | Matchbook 95.00
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Goldsmith Avenue (hrs_17392782953) | 2yo F | 128lb | OR - | draw 2 | jockey Stevie Donohoe | trainer Ollie Sangster (14d 1/15) | headgear - | last run 6 days | form 8 | MARKET 0.9% | 09:00 median 101.00 | Matchbook 220.00
    DATA: model 6.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Dec Kempton (AW) Flat 6f Standard / Slow 8/8 fig 8
    DATA against: Best recent form figure 8, 47 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 6:30 Wolverhampton (AW) | race_id rac_32306807910 | Season 14 Finals Day - Newcastle 26th March 2027 Handicap Stakes
Flat | Class 5 | 0m7f36y | going Standard | AW | 12 runners | rating band 0-75 | age 4yo+
DATA pace: Lone leader - This Farh is the only habitual front-runner and may be allowed an easy lead.
- Red Hat Eagle (hrs_32613483) | 6yo G | 128lb | OR 68 | draw 9 | jockey Kevin Stott | trainer Michael Appleby (14d 6/26) | headgear ht | last run 9 days | form 235232 | MARKET 19.5% | 09:00 median 4.00 | Matchbook 4.80 | CHECK (skip line 3.80)
    comment: Red Hat Eagle arrives in cracking order, second last time out and just nine days ago, with three seconds and two thirds in his last six, and he has run over today's trip and going before.
    DATA: model 12.6% | style Prominent (led 5% of runs) | runs in data 13 | last 3: 24 Oct Southwell (AW) Flat 7f Standard 2/14 fig 80; 17 Nov Southwell (AW) Flat 7f Standard 3/11 fig 66; 28 Nov Southwell (AW) Flat 7f Standard 2/12 fig 67
    DATA for: Best recent form figure 80, 11 lb above field average; Recent figures 12 lb above its current mark (looks well handicapped); Trainer 23% wins (6/26), last 14 days; Good recent finishing positions
- Mythical Composer (hrs_39962615) | 4yo G | 135lb | OR 75 | draw 3 | jockey P. J. McDonald | trainer Clive Cox (14d 2/6) | headgear b (1st time) | last run 33 days | form 400033 | MARKET 18.4% | 09:00 median 4.50 | Matchbook 4.80
    comment: Mythical Composer arrives in better heart, having finished third last time out and a third two starts back, and he has run over today's trip and going before.
    DATA: model 17.2% | style Held up (led 3% of runs) | runs in data 6 | last 3: 4 Sep Kempton Flat 7f Standard To Slow 10/13; 1 Oct Salisbury Flat 6f Soft 3/14; 4 Nov Kempton (AW) Flat 7f Standard / Slow 3/11 fig 79
    DATA for: Best recent form figure 79, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 33% wins (2/6), last 14 days; Last-run finishing speed +2.0% vs that field (finished strongly); Good recent finishing positions; First-time headgear
- Queue Dos (hrs_42261198) | 4yo F | 133lb | OR 73 | draw 7 | jockey David Egan | trainer J. S. Moore (14d 0/12) | headgear b | last run 13 days | form 855523 | MARKET 11.7% | 09:00 median 6.50 | Matchbook 8.20
    comment: Queue Dos arrives in good heart after a third last time out and a second two starts back, only 13 days ago, and she has run over today's trip and going before.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 4 Nov Kempton (AW) Flat 6f Standard / Slow 5/7 fig 62; 16 Nov Wolverhampton (AW) Flat 7f Standard 2/11 fig 77; 24 Nov Wolverhampton (AW) Flat 7f Standard 3/10 fig 69
    DATA for: Best recent form figure 77, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Giorgio M (hrs_37276246) | 5yo G | 135lb | OR 75 | draw 12 | jockey Clifford Lee | trainer Mark Loughnane (14d 2/21) | headgear tp | last run 14 days | form 779112 | MARKET 9.2% | 09:00 median 8.50 | Matchbook 10.50
    comment: Giorgio M arrives in fine fettle, second last time out after back-to-back wins, and he's fresh from a 14-day break, having run over today's trip and going before.
    DATA: model 16.0% | style Midfield (led 29% of runs) | runs in data 12 | last 3: 16 Nov Wolverhampton (AW) Flat 7f Standard 1/11 fig 72; 21 Nov Lingfield (AW) Flat 6f Standard 1/10 fig 67; 23 Nov Wolverhampton (AW) Flat 7f Standard 2/11 fig 66
    DATA for: Has won at this trip or further; Good recent finishing positions
- The Childe of Hale (hrs_42226324) | 4yo G | 127lb | OR 67 | draw 5 | jockey Joe Leavy | trainer Ivan Furtado (14d 0/13) | headgear p | last run 18 days | form 051290 | MARKET 8.2% | 09:00 median 9.00 | Matchbook 12.00
    comment: The main risk is two modest efforts since, unplaced last time out and a ninth two starts back.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 14 Sep Thirsk Flat 7f Good 2/12; 9 Oct York Flat 7f Good To Soft 9/20; 19 Nov Newcastle (AW) Flat 7f Standard 12/14 fig 50
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 50, 19 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Trainer 0 wins from 13 runs, last 14 days; Last-run finishing speed -3.1% vs that field (faded)
- This Farh (hrs_43508444) | 4yo G | 135lb | OR 75 | draw 4 | jockey Jude Maher(7) | trainer David Loughnane (14d 4/13) | headgear p | last run 15 days | form 456661 | MARKET 7.1% | 09:00 median 10.00 | Matchbook 15.00
    comment: This Farh won last time out just 15 days ago, but that came after three straight sixths, so he's still to prove he can back it up.
    DATA: model 8.6% | style Leader (led 54% of runs) | runs in data 12 | last 3: 2 Oct Wolverhampton Flat 7.2f Standard 6/9; 5 Nov Chelmsford (AW) Flat 7.5f Standard 6/11 fig 69; 22 Nov Lingfield (AW) Flat 7f Standard 1/11 fig 71
    DATA for: Trainer 31% wins (4/13), last 14 days; Has won at this trip or further; Pace: may get an uncontested lead
- Follow Your Heart (hrs_22616804) | 8yo G | 133lb | OR 73 | draw 6 | jockey Kieran Shoemark | trainer Mark Loughnane (14d 2/21) | headgear t | last run 14 days | form 400758 | MARKET 6.3% | 09:00 median 12.00 | Matchbook 15.50
    comment: Follow Your Heart has run over today's trip and going and is back quickly after 14 days, but he is winless in his last six, finishing eighth last time out, with a fifth two starts back his best effort since a fourth six starts back.
    DATA: model 4.1% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 14 Jul Ffos Las Flat 7.4f Good 7/9; 2 Nov Wolverhampton (AW) Flat 7f Standard 5/9 fig 71; 23 Nov Wolverhampton (AW) Flat 7f Standard 8/10 fig 61
- Bold Suitor (hrs_41130138) | 9yo G | 133lb | OR 73 | draw 1 | jockey Georgia Dobie | trainer Craig Benton (14d 0/4) | headgear - | last run 42 days | form 661429 | MARKET 6.2% | 09:00 median 12.00 | Matchbook 15.50
    comment: In his favour, he has run over today's trip and going, and he won four starts back.
    DATA: model 6.8% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 2 Oct Wolverhampton Flat 7.2f Standard 4/9; 14 Oct Kempton (AW) Flat 8f Standard / Slow 2/9 fig 76; 26 Oct Kempton (AW) Flat 8f Standard / Slow 9/13 fig 62
    DATA for: Best recent form figure 76, 7 lb above field average; Has won at this trip or further
    DATA against: Aged 9, older than most of this field
- Francesi (hrs_26975004) | 7yo G | 130lb | OR 70 | draw 8 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 3/38) | headgear - | last run 15 days | form 737438 | MARKET 4.8% | 09:00 median 13.00 | Matchbook 24.00
    comment: Winless in his last six, Francesi was eighth last time out and has only managed a third two starts back and another five starts back, so he is hard to fancy.
    DATA: model 6.4% | style Prominent (led 4% of runs) | runs in data 13 | last 3: 19 Sep Newmarket Flat 9f Good 4/14; 13 Oct Leicester Flat 8.2f Good To Soft 3/9; 22 Nov Lingfield (AW) Flat 10f Standard 8/8 fig 61
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 61, 8 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- City Cyclone (hrs_31919636) | 6yo G | 134lb | OR 74 | draw 2 | jockey William Carson | trainer Tony Carroll (14d 3/38) | headgear - | last run 14 days | form 118509 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 20.00
    comment: City Cyclone won five and six starts back but has tailed off since, with a ninth last time out, and he has run over today's trip and going before.
    DATA: model 1.8% | style Held up (led 3% of runs) | runs in data 7 | last 3: 9 Apr Wolverhampton Flat 6.1f Standard 5/6; 26 Oct Kempton (AW) Flat 7f Standard / Slow 12/12 fig 32; 23 Nov Wolverhampton (AW) Flat 7f Standard 9/10 fig 59
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 59, 10 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights)
- Tea Sea (hrs_32290923) | 6yo G | 128lb | OR 68 | draw 10 | jockey Jack Doughty | trainer Tony Carroll (14d 3/38) | headgear b | last run 168 days | form 10-584 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 44.00
    comment: Tea Sea has been beaten in his last four, though a fourth last time out is his best of that run, and he returns after 168 days off.
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 6 May Kempton Flat 7f Standard To Slow 5/14; 9 Jun Brighton Flat 8f Good 8/12; 22 Jun Brighton Flat 7f Good To Firm 4/5
    DATA against: Returns from a 168-day break
- Mumayaz (hrs_24907519) | 7yo G | 128lb | OR 68 | draw 11 | jockey Stevie Donohoe | trainer Tony Carroll (14d 3/38) | headgear - | last run 21 days | form 675108 | MARKET 1.3% | 09:00 median 41.00 | Matchbook 160.00
    comment: Mumayaz has been well beaten of late, an eighth last time out and unplaced the run before, with a win three starts back the lone bright spot in his last six. He has run over today's trip and going and is back after 21 days, but carrying 128 lb from stall 11, he is hard to fancy.
    DATA: model 4.3% | style Held up (led 3% of runs) | runs in data 18 | last 3: 21 Sep Leicester Flat 6f Good 1/12; 29 Oct Bath Flat 5.5f Soft 10/12 fig 48; 16 Nov Wolverhampton (AW) Flat 7f Standard 8/11 fig 59
    DATA against: Best recent form figure 59, 10 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)

## 7:00 Wolverhampton (AW) | race_id rac_32306809847 | Midnite It's Actually Pretty Good Handicap Stakes (GBBPlus Race)
Flat | Class 2 | 2m0f120y | going Standard | AW | 10 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Affettuoso (hrs_58033535) | 3yo G | 128lb | OR 84 | draw 8 | jockey Kevin Stott | trainer David O'Meara (14d 2/14) | headgear - | last run 7 days | form 2-5151 | MARKET 33.7% | 09:00 median 2.50 | Matchbook 2.74
    comment: Carrying 128 lb off an official mark of 84, he's hard to fancy.
    DATA: model 14.4% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 12 Sep Lingfield Flat 12f Standard 1/5; 6 Oct Southwell Flat 12.1f Standard 5/6; 30 Nov Wolverhampton (AW) Flat 16.5f Standard 1/5 fig 87
    DATA for: Last-run finishing speed +5.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 84, 8 lb below field average
- Solarize (hrs_43287748) | 4yo C | 136lb | OR 93 | draw 1 | jockey Callum Shepherd | trainer Charlie Johnston (14d 0/14) | headgear - | last run 12 days | form -21147 | MARKET 19.5% | 09:00 median 4.33 | Matchbook 4.80
    comment: The main risk is a seventh last time out, so he needs to bounce back from that.
    DATA: model 14.9% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 6 Oct Leicester Flat 11.8f Good To Firm 1/5; 7 Nov Doncaster Flat 12f Good To Soft 4/23 fig 98; 25 Nov Kempton (AW) Flat 11f Standard / Slow 7/14 fig 89
    DATA for: Best recent form figure 98, 11 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Manxman (hrs_32910150) | 6yo G | 140lb | OR 97 | draw 5 | jockey Robert Havlin | trainer Simon Crisford (14d 5/13) | headgear v | last run 58 days | form 03-510 | MARKET 10.4% | 09:00 median 7.50 | Matchbook 9.80
    comment: Manxman won two starts back but was unplaced last time out, and he returns after 58 days off with a likely need of a run.
    DATA: model 16.4% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 19 Aug York Flat 16.3f Good 5/16; 8 Sep Goodwood Flat 16f Soft 1/4; 10 Oct Newmarket Flat 18f Good 17/29
    DATA for: Official rating 97, 5 lb above field average; Trainer 38% wins (5/13), last 14 days; Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Littlecote (hrs_57316364) | 3yo F | 134lb | OR 96 | draw 9 | jockey Jason Watson | trainer Andrew Balding (14d 3/30) | headgear - | last run 18 days | form 221329 | MARKET 8.8% | 09:00 median 9.00 | Matchbook 11.00
    comment: Littlecote was only ninth last time out but has a good record before it, a second two starts back and a winner four starts back, and she has run on today's going.
    DATA: model 4.8% | style Held up (led 4% of runs) | runs in data 7 | last 3: 18 Sep Newbury Flat 12f Good 3/8; 8 Oct Bath Flat 14f Good 2/12; 19 Nov Lingfield (AW) Flat 13f Standard 9/12 fig 82
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 82, 5 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Atherstone Warrior (hrs_40312930) | 4yo G | 138lb | OR 95 | draw 3 | jockey Callum Rodriguez | trainer Mark Hoad (14d 0/1) | headgear - | last run 30 days | form 113-20 | MARKET 5.9% | 09:00 median 13.00 | Matchbook 17.00
    comment: The risk is an unplaced run last time out, though he returns fresh after 30 days off.
    DATA: model 14.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 29 Mar Doncaster Flat 10.2f Good To Soft 2/12; 7 Nov Doncaster Flat 12f Good To Soft 11/23 fig 93
    DATA for: Best recent form figure 93, 6 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Tactician (hrs_41305124) | 5yo G | 140lb | OR 97 | draw 6 | jockey Charlie Tucker(7) | trainer Andrew Balding (14d 3/30) | headgear b (1st time) | last run 58 days | form 166/30 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 18.50
    comment: The main risk is a 58-day absence, with an unplaced run last time out.
    DATA: model 8.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 22 Aug Chester Flat 14.4f Good To Soft 3/8; 10 Oct Newmarket Flat 18f Good 24/29
    DATA for: Official rating 97, 5 lb above field average; First-time headgear
    DATA against: Carries 6 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Spartan Army (hrs_27068776) | 7yo G | 131lb | OR 88 | draw 10 | jockey David Egan | trainer Alan King (14d 2/19) | headgear - | last run 58 days | form 1357/9 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 17.50
    comment: Spartan Army has slid since winning five starts back, finishing a third, a fifth, a seventh and then a ninth last time, and he returns after 58 days off carrying 131 lb.
    DATA: model 3.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 10 Oct York Flat 13.9f Good To Soft 9/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Charging Thunder (hrs_24676169) | 8yo G | 127lb | OR 84 | draw 2 | jockey Christian Howarth(3) | trainer James Owen (14d 4/38) | headgear p | last run 32 days | form 043212 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 20.00
    comment: Charging Thunder arrives in good heart with a second last time out, and a winner two starts back, after 32 days off, and he has run over today's trip and going.
    DATA: model 9.3% | style Held up (led 4% of runs) | runs in data 14 | last 3: 26 Oct Southwell (AW) Flat 16.5f Standard 2/6 fig 73; 2 Nov Chelmsford (AW) Flat 13.5f Standard 1/6 fig 77; 5 Nov Chelmsford (AW) Flat 16f Standard 2/6 fig 81
    DATA for: Good recent finishing positions; Carries 7 lb less than average
    DATA against: Best recent form figure 81, 6 lb below field average; Official rating 84, 8 lb below field average; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Deira Mile (hrs_36515178) | 5yo G | 140lb | OR 97 | draw 4 | jockey P. J. McDonald | trainer Jessica Bedi (14d 0/11) | headgear - | last run 9 days | form -67855 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 46.00
    comment: Fit from a run just nine days ago, Deira Mile has run over today's trip and going before, and a fifth last time out, with another fifth two starts back, hints at a gelding on the up.
    DATA: model 11.9% | style Held up (led 4% of runs) | runs in data 5 | last 3: 7 Nov Doncaster Flat 12f Good To Soft 8/23 fig 104; 19 Nov Newcastle (AW) Flat 10f Standard 5/8 fig 94; 28 Nov Southwell (AW) Flat 12f Standard 5/6 fig 89
    DATA for: Best recent form figure 104, 17 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Official rating 97, 5 lb above field average
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Sax Appeal (hrs_33360012) | 6yo G | 129lb | OR 86 | draw 7 | jockey Kieran Shoemark | trainer Tom Britten (14d 0/3) | headgear p (1st time) | last run 47 days | form 334100 | MARKET 2.6% | 09:00 median 34.00 | Matchbook 40.00
    comment: Sax Appeal has been unplaced in his last two starts since winning three starts back, and a 47-day break does little to help his case.
    DATA: model 2.3% | style Prominent (led 23% of runs) | runs in data 15 | last 3: 26 Sep Ripon Flat 16f Good 1/5; 10 Oct Newmarket Flat 18f Good 28/29; 21 Oct Kempton (AW) Flat 16f Standard / Slow 11/14 fig 67
    DATA for: Has won at this trip or further; Carries 5 lb less than average; First-time headgear
    DATA against: Best recent form figure 67, 20 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights); Official rating 86, 6 lb below field average

## 7:30 Wolverhampton (AW) | race_id rac_32306811784 | Midnite Built Different Handicap Stakes
Flat | Class 3 | 0m6f20y | going Standard | AW | 9 runners | rating band 0-95 | age 3yo+
DATA pace: Even - Two likely leaders (Desert Falcon, Makerstoun). A fair, even gallop is most likely.
- Makerstoun (hrs_63618772) | 3yo C | 127lb | OR 83 | draw 5 | jockey David Egan | trainer Jane Chapple-Hyam (14d 0/2) | headgear - | wind surgery | last run 194 days | form 622 | MARKET 22.9% | 09:00 median 3.50 | Matchbook 4.30 | CHECK (skip line 3.32)
    comment: Makerstoun was second last time out and second again two starts back, yet he is still yet to win in his last three, and a 194-day absence makes him hard to fancy.
    DATA: model 13.4% | style Leader (led 29% of runs) | runs in data 3 | last 3: 14 Apr Newmarket Flat 7f Good 6/8; 30 Apr Kempton Flat 7f Standard To Slow 2/14; 27 May Kempton Flat 7f Standard To Slow 2/10
    DATA for: Good recent finishing positions
    DATA against: Returns from a 194-day break
- Alfa Kellenic (hrs_37890748) | 5yo M | 131lb | OR 87 | draw 4 | jockey Joe Leavy | trainer Ivan Furtado (14d 0/13) | headgear - | last run 13 days | form 36-074 | MARKET 18.3% | 09:00 median 4.50 | Matchbook 5.30
    DATA: model 9.8% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 10 Oct York Flat 6f Good To Soft 16/21; 29 Oct Southwell (AW) Flat 7f Standard 7/14 fig 86; 24 Nov Wolverhampton (AW) Flat 6f Standard 4/9 fig 88
    DATA for: Best recent form figure 88, 5 lb above field average
    DATA against: Trainer 0 wins from 13 runs, last 14 days
- Silent Strike (hrs_53994038) | 3yo G | 130lb | OR 86 | draw 6 | jockey Callum Rodriguez | trainer Andrew Balding (14d 3/30) | headgear t | last run 13 days | form 120035 | MARKET 15.6% | 09:00 median 5.50 | Matchbook 6.00
    comment: Silent Strike was fifth last time out just 13 days ago, after a third two starts back, so he's in regular work and has run over today's trip and going. A win six starts back is his only success in recent starts, though, and 130 lb from stall six looks a stiff ask.
    DATA: model 11.3% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 13 Jun York Flat 6f Good 22/22; 19 Oct Wolverhampton (AW) Flat 6f Standard 3/12 fig 91; 24 Nov Wolverhampton (AW) Flat 6f Standard 5/9 fig 86
    DATA for: Best recent form figure 91, 8 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
- Desert Falcon (hrs_32210332) | 6yo G | 135lb | OR 91 | draw 1 | jockey Ryan Sexton | trainer Julie Camacho (14d 3/18) | headgear p | last run 13 days | form 099603 | MARKET 14.7% | 09:00 median 6.00 | Matchbook 6.40
    comment: The risk is a record of nothing better than that third in his last six starts, so he remains yet to win.
    DATA: model 28.6% | style Leader (led 57% of runs) | runs in data 6 | last 3: 12 Sep Doncaster Flat 5.7f Good 6/21; 19 Sep Ayr Flat 6f Heavy 17/23; 24 Nov Wolverhampton (AW) Flat 6f Standard 3/9 fig 92
    DATA for: Best recent form figure 92, 9 lb above field average; Official rating 91, 8 lb above field average
    DATA against: Carries 8 lb more than average
- Knebworth (hrs_29227856) | 6yo G | 133lb | OR 89 | draw 2 | jockey Donagh Murphy(5) | trainer Richard Hughes (14d 0/8) | headgear - | last run 21 days | form 003406 | MARKET 9.3% | 09:00 median 9.00 | Matchbook 10.50
    comment: The risk is form, as he's winless in his last six and was sixth last time out.
    DATA: model 11.1% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 19 Oct Wolverhampton (AW) Flat 6f Standard 4/12 fig 94; 7 Nov Doncaster Flat 6f Good To Soft 14/22 fig 82; 16 Nov Wolverhampton (AW) Flat 5f Standard 6/11 fig 84
    DATA for: Best recent form figure 94, 11 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 89, 6 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 6 lb more than average
- Paris Babe (hrs_50556233) | 4yo F | 124lb | OR 80 | draw 7 | jockey Cieren Fallon | trainer James Owen (14d 4/38) | headgear p | last run 49 days | form 680580 | MARKET 6.5% | 09:00 median 12.00 | Matchbook 15.50
    comment: Paris Babe is yet to win in her last six starts, with a fifth three starts back the best of a modest recent run, and she returns after 49 days off.
    DATA: model 5.0% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 31 Jul Wolverhampton Flat 7.2f Standard 5/9; 26 Aug Kempton Flat 7f Standard To Slow 8/9; 19 Oct Wolverhampton (AW) Flat 7f Standard 10/12 fig 71
    DATA against: Best recent form figure 71, 12 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Seven Questions (hrs_35336917) | 5yo G | 122lb | OR 78 | draw 3 | jockey Clifford Lee | trainer Robert Cowell (14d 0/8) | headgear - | last run 16 days | form 004875 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 20.00
    comment: Seven Questions is winless in his last six, with a fifth last time out, a seventh and an eighth before that, so he is hard to fancy.
    DATA: model 6.8% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 6 Oct Leicester Flat 5f Good To Firm 8/11; 30 Oct Newmarket Flat 5f Good To Soft 7/13 fig 75; 21 Nov Lingfield (AW) Flat 6f Standard 5/11 fig 75
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 75, 8 lb below field average; Official rating 78, 5 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Jel Pepper (hrs_52709454) | 3yo G | 124lb | OR 80 | draw 8 | jockey Kieran Shoemark | trainer Stuart Williams (14d 1/11) | headgear - | last run 30 days | form 649000 | MARKET 4.0% | 09:00 median 21.00 | Matchbook 26.00
    comment: The concern is a winless run, with his last three outings unplaced.
    DATA: model 4.3% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 12 Sep Doncaster Flat 5.7f Good 19/21; 26 Sep Haydock Flat 5f Heavy 10/10; 7 Nov Doncaster Flat 7f Good To Soft 11/12
    DATA against: Poor recent finishing positions
- El Bufalo (hrs_38089191) | 5yo G | 119lb | OR 75 | draw 9 | jockey Zoe Lewis(7) | trainer Thomas Faulkner (14d 0/4) | headgear tp | last run 21 days | form 562935 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 30.00
    comment: El Bufalo is winless in his last six, with a fifth last time out and a ninth three starts back, so he is hard to fancy. On the plus side, he has run over today's trip and going, returns after 21 days, and a third two starts back shows some a spark.
    DATA: model 9.6% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 13 Jun York Flat 6f Good 9/21; 29 Jun Ffos Las Flat 5f Good 3/5; 16 Nov Wolverhampton (AW) Flat 5f Standard 5/11 fig 72
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 72, 11 lb below field average; Official rating 75, 8 lb below field average

## 8:00 Wolverhampton (AW) | race_id rac_32306813721 | AWC Season 14 Handicap Stakes
Flat | Class 6 | 1m0f142y | going Standard | AW | 12 runners | rating band 0-60 | age 3yo
DATA pace: Lone leader - Snaafy is the only habitual front-runner and may be allowed an easy lead.
- Mooncoin (hrs_62360858) | 3yo F | 132lb | OR 57 | draw 4 | jockey Cieren Fallon | trainer Jack Jones (14d 1/4) | headgear - | last run 16 days | form 9093 | MARKET 31.0% | 09:00 median 2.75 | Matchbook 2.86
    comment: Mooncoin showed improvement when third last time out just 16 days ago, and she has run over today's trip and going before, but she's yet to win in her last four starts, with a ninth and an unplaced effort before that.
    DATA: model 13.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 21 Sep Fairyhouse Flat 7f Good 10/17; 2 Oct Dundalk Flat 7f Standard 9/13; 21 Nov Lingfield (AW) Flat 8f Standard 3/11 fig 60
    DATA for: Best recent form figure 60, 9 lb above field average; Last-run finishing speed +3.2% vs that field (finished strongly)
- Metallic (hrs_17390409085) | 3yo G | 125lb | OR 50 | draw 11 | jockey Kieran Shoemark | trainer Ollie Sangster (14d 1/15) | headgear - | last run 53 days | form 80000 | MARKET 17.4% | 09:00 median 4.50 | Matchbook 5.40
    comment: Winless in his last five and unplaced in each of the last four, Metallic returns after 53 days off, which makes him hard to fancy.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 5 Sep Navan Flat 10f Good 16/21; 7 Oct Navan Flat 5.8f Yielding 10/13; 15 Oct Curragh (IRE) Flat 9f Yielding To Soft 12/19 fig 44
    DATA against: Best recent form figure 44, 7 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions
- New Bay Star (hrs_56746368) | 3yo G | 133lb | OR 58 | draw 9 | jockey Jason Watson | trainer Michael Appleby (14d 6/26) | headgear p | last run 30 days | form 060775 | MARKET 13.5% | 09:00 median 6.00 | Matchbook 6.80
    comment: Off an official mark of 58 with 133 lb from draw nine, he gets the nod on his 30-day break.
    DATA: model 10.1% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 1 Oct Nottingham Flat 10.2f Good 7/14; 26 Oct Southwell (AW) Flat 8f Standard 7/9 fig 52; 7 Nov Southwell (AW) Flat 16.5f Standard 5/10 fig 57
    DATA for: Best recent form figure 57, 6 lb above field average; Trainer 23% wins (6/26), last 14 days
- Karakula Dancer (hrs_49142709) | 3yo G | 135lb | OR 60 | draw 2 | jockey Alice Bond(5) | trainer Martin Dunne (14d 1/4) | headgear p | last run 12 days | form 334861 | MARKET 9.9% | 09:00 median 7.00 | Matchbook 10.50
    comment: The risk is a patchy spell before that win, with a sixth and an eighth in his previous three starts, and he carries 135 lb.
    DATA: model 14.9% | style Midfield (led 3% of runs) | runs in data 16 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 8/11 fig 51; 21 Nov Newcastle (AW) Flat 8f Standard 6/13 fig 52; 25 Nov Kempton (AW) Flat 8f Standard / Slow 1/12 fig 60
    DATA for: Best recent form figure 60, 9 lb above field average; Official rating 60, 6 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Snaafy (hrs_53602017) | 3yo G | 132lb | OR 57 | draw 1 | jockey Rowan Scott | trainer David Loughnane (14d 4/13) | headgear tp | last run 18 days | form 983308 | MARKET 8.2% | 09:00 median 9.00 | Matchbook 12.50
    comment: Snaafy was beaten into eighth last time out, though he was third three and four starts back, and he has run over today's trip and going before. Yet to win in his last six, he carries 132 lb from stall 1 and looks a midfield type.
    DATA: model 12.3% | style Leader (led 54% of runs) | runs in data 11 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 3/10 fig 57; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 10/12 fig 45; 19 Nov Lingfield (AW) Flat 7f Standard 8/13 fig 52
    DATA for: Best recent form figure 57, 6 lb above field average; Trainer 31% wins (4/13), last 14 days; Pace: may get an uncontested lead
- Bennyworth (hrs_60752734) | 3yo G | 124lb | OR 49 | draw 10 | jockey David Egan | trainer Jim Boyle (14d 0/4) | headgear b | last run 13 days | form 848602 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.00
    comment: Bennyworth is hard to fancy, yet to win in his last six starts and beaten in all five runs before a second last time out, though that run 13 days ago suggests he's in fair fettle.
    DATA: model 7.4% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 27 Oct Wolverhampton (AW) Flat 8.5f Standard 6/10 fig 44; 5 Nov Chelmsford (AW) Flat 10f Standard 11/14 fig 22; 24 Nov Lingfield (AW) Flat 10f Standard 2/14 fig 53
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Carries 5 lb less than average
    DATA against: Official rating 49, 5 lb below field average
- Lapidarist (hrs_54555396) | 3yo F | 122lb | OR 47 | draw 8 | jockey Shay Farmer(5) | trainer David Simcock (14d 2/13) | headgear - | last run 32 days | form 264278 | MARKET 3.1% | 09:00 median 21.00 | Matchbook 40.00
    comment: Lapidarist is winless in her last six and has finished eighth and seventh in her last two outings, which makes her hard to fancy, though she was second three starts back and has run over today's trip and going before.
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 1 Aug Lingfield Flat 10f Good To Firm 2/6; 21 Aug Ffos Las Flat 10f Good 7/10; 5 Nov Chelmsford (AW) Flat 10f Standard 8/14 fig 47
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 47, 7 lb below field average
- Sorted (hrs_52709475) | 3yo G | 123lb | OR 48 | draw 3 | jockey Paddy Bradley | trainer Mark Loughnane (14d 2/21) | headgear - | last run 167 days | form -42349 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 42.00
    comment: Winless in his last five and beaten into ninth last time out, Sorted returns after 167 days off, which makes him hard to fancy.
    DATA: model 5.8% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 24 Mar Wolverhampton Flat 8.6f Standard 3/8; 16 Jun Wolverhampton Flat 8.6f Standard 4/10; 23 Jun Ffos Las Flat 8f Good 9/10
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 48, 6 lb below field average; Last-run finishing speed -7.2% vs that field (faded); Returns from a 167-day break
- Battle Hymn (hrs_59710714) | 3yo G | 130lb | OR 55 | draw 7 | jockey Stevie Donohoe | trainer David Simcock (14d 2/13) | headgear - | last run 89 days | form 4030 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 50.00
    comment: The main risk is an 89-day absence, plus an unplaced effort last time out.
    DATA: model 4.6% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 11 May Windsor Flat 10f Good To Firm 13/13; 15 Jul Lingfield Flat 11.6f Good To Firm 3/4; 9 Sep Kempton Flat 11f Standard To Slow 10/12
- Aneirin's Sword (hrs_58843918) | 3yo G | 133lb | OR 58 | draw 13 | jockey Callum Shepherd | trainer Mike Murphy (14d 0/5) | headgear t | wind surgery | last run 30 days | form 548820 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 44.00
    DATA: model 8.4% | style Held up (led 5% of runs) | runs in data 13 | last 3: 13 Jun Bath Flat 8f Good 8/14; 30 Jun Brighton Flat 8f Good To Firm 2/5; 7 Nov Southwell (AW) Flat 8f Standard 10/11 fig 46
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 46, 5 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights)
- Sunshine And Roses (hrs_53420367) | 3yo F | 133lb | OR 58 | draw 6 | jockey P. J. McDonald | trainer John Mackie (14d 0/9) | headgear - | last run 10 days | form 202600 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 48.00
    comment: Winless in her last six, Sunshine And Roses was unplaced last time out and two starts back, though she was second four starts back, and she has run over today's trip and going.
    DATA: model 8.2% | style Prominent (led 8% of runs) | runs in data 10 | last 3: 23 Sep Kempton Flat 8f Standard To Slow 6/10; 19 Oct Southwell (AW) Flat 8f Standard 10/14 fig 49; 27 Nov Southwell (AW) Flat 8f Standard 13/13 fig 31
    DATA for: Has won at this trip or further
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -6.3% vs that field (faded); Poor recent finishing positions
- Thestral (hrs_58380252) | 3yo G | 127lb | OR 52 | draw 5 | jockey William Carson | trainer Tony Carroll (14d 3/38) | headgear - | last run 42 days | form 305979 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 90.00
    comment: The 42-day break and a sequence of modest finishes hold him back from the principals.
    DATA: model 4.5% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 27 Sep Ffos Las Flat 8f Soft 9/9; 13 Oct Wolverhampton Flat 8.6f Standard 7/10; 26 Oct Southwell (AW) Flat 7f Standard 9/11 fig 36
    DATA against: Best recent form figure 36, 15 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 8:30 Wolverhampton (AW) | race_id rac_32306815658 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 6 | 1m4f51y | going Standard | AW | 10 runners | rating band 0-60 | age 3yo
DATA pace: Lone leader - Timely Salute is the only habitual front-runner and may be allowed an easy lead.
- Arouse (hrs_56811426) | 3yo G | 131lb | OR 56 | draw 5 | jockey Callum Shepherd | trainer David Simcock (14d 2/13) | headgear - | last run 45 days | form 46-653 | MARKET 21.3% | 09:00 median 3.75 | Matchbook 4.50 | CHECK (skip line 3.56)
    comment: Arouse was third last time out but is yet to win in his last five starts, with a fifth and two sixths before that, and he returns after 45 days off.
    DATA: model 10.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 10 Sep Lingfield Flat 8f Standard 6/8; 28 Sep Wolverhampton Flat 8.6f Standard 5/12; 23 Oct Wolverhampton (AW) Flat 12f Standard 3/5 fig 54
- Baron Wagstaff (hrs_62202126) | 3yo G | 131lb | OR 56 | draw 3 | jockey Robert Havlin | trainer Richard Phillips (14d 0/4) | headgear v (1st time) | last run 42 days | form 686024 | MARKET 16.8% | 09:00 median 5.00 | Matchbook 5.50
    comment: Baron Wagstaff arrives off a fourth last time out, with a second two starts back the pick of his recent form, and he has run over today's trip and going before. Yet he is winless in his last six, carries 131 lb and returns after 42 days off.
    DATA: model 10.9% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 30 Jul Wolverhampton Flat 12.2f Standard 10/12; 21 Sep Wolverhampton Flat 12.2f Standard 2/9; 26 Oct Kempton (AW) Flat 11f Standard / Slow 4/10 fig 57
    DATA for: First-time headgear
- Cosmic Man (hrs_55851432) | 3yo G | 133lb | OR 58 | draw 8 | jockey Kevin Stott | trainer Lawrence Mullaney (14d 0/3) | headgear p | last run 30 days | form 873383 | MARKET 16.6% | 09:00 median 5.00 | Matchbook 5.70
    comment: The risk is that he is winless in that spell and carries 133 lb off a mark of 58.
    DATA: model 12.2% | style Prominent (led 38% of runs) | runs in data 8 | last 3: 24 Sep Southwell Flat 11.1f Standard 3/7; 16 Oct Redcar Flat 10f Good 8/14 fig 54; 7 Nov Southwell (AW) Flat 12f Standard 3/10 fig 59
    DATA for: Good recent finishing positions
- Far Far Out (hrs_56811433) | 3yo G | 135lb | OR 60 | draw 1 | jockey William Carson | trainer Tony Carroll (14d 3/38) | headgear - | last run 13 days | form 004211 | MARKET 12.1% | 09:00 median 6.50 | Matchbook 8.20
    comment: Far Far Out arrives in cracking nick, having won last time out and two starts back, with a second three starts back, and he returns after just 13 days.
    DATA: model 22.5% | style Held up (led 3% of runs) | runs in data 9 | last 3: 28 Oct Kempton (AW) Flat 8f Standard / Slow 2/10 fig 63; 5 Nov Chelmsford (AW) Flat 10f Standard 1/14 fig 62; 24 Nov Lingfield (AW) Flat 10f Standard 1/14 fig 63
    DATA for: Best recent form figure 63, 8 lb above field average; Official rating 60, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Forever Perfect (hrs_56494725) | 3yo F | 129lb | OR 54 | draw 7 | jockey Kieran Shoemark | trainer Rebecca Menzies (14d 2/23) | headgear p | last run 34 days | form 009522 | MARKET 9.3% | 09:00 median 9.00 | Matchbook 10.00
    comment: Forever Perfect arrives in decent nick after back-to-back seconds, and she has run over today's trip and going before, but she is yet to win in her last six starts and carries 129 lb after 34 days off.
    DATA: model 11.5% | style Held up (led 3% of runs) | runs in data 12 | last 3: 21 Sep Wolverhampton Flat 12.2f Standard 5/9; 2 Oct Wolverhampton Flat 12.2f Standard 2/10; 3 Nov Wolverhampton (AW) Flat 12f Standard 2/11 fig 58
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +4.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Timely Salute (hrs_56873859) | 3yo G | 127lb | OR 52 | draw 6 | jockey Alfie Redman(7) | trainer Max Comley (14d 0/9) | headgear h | last run 38 days | form 0-8594 | MARKET 8.3% | 09:00 median 9.50 | Matchbook 12.00
    comment: The risk is that he's yet to win in his last five starts, and a 38-day break follows.
    DATA: model 9.7% | style Leader (led 57% of runs) | runs in data 8 | last 3: 7 Sep Newton Abbot Hurdle 16.8f Good 2/7; 26 Sep Market Rasen Hurdle 18.6f Good 1/11; 30 Oct Wetherby Hurdle 16f Good 7/8 fig 91
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -2.5% vs that field (faded)
- Venturing (hrs_54149893) | 3yo G | 126lb | OR 51 | draw 2 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 3/38) | headgear t | last run 13 days | form 487403 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 16.00
    comment: Venturing finished third last time out and has run on today's going, but he is yet to win in his last six starts and has a string of modest finishes behind that.
    DATA: model 5.3% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 21 Sep Wolverhampton Flat 9.5f Standard 4/11; 27 Oct Wolverhampton (AW) Flat 8.5f Standard 10/10 fig 34; 24 Nov Lingfield (AW) Flat 10f Standard 3/14 fig 55
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
- Amrum (hrs_63551187) | 3yo G | 134lb | OR 59 | draw 9 | jockey Harry Vigors(5) | trainer Ollie Sangster (14d 1/15) | headgear - | last run 83 days | form 961890 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 17.50
    comment: The risk is a poor recent run, with three straight finishes outside the places and 83 days off.
    DATA: model 7.3% | style Held up (led 3% of runs) | runs in data 8 | last 3: 24 Jun Naas Flat 10.9f Good 8/15; 26 Aug Kempton Flat 12f Standard To Slow 9/11; 15 Sep Wolverhampton Flat 9.5f Standard 12/12
    DATA against: Last-run finishing speed -2.0% vs that field (faded); Poor recent finishing positions
- Marveling (hrs_56127715) | 3yo F | 122lb | OR 47 | draw 10 | jockey Alexandra Egan(5) | trainer James Evans (14d 0/3) | headgear p | last run 7 days | form 456776 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 55.00
    comment: Marveling is winless in her last six, finishing sixth last time out and seventh in the two runs before, so she is hard to fancy at 122 lb.
    DATA: model 7.9% | style Held up (led 5% of runs) | runs in data 7 | last 3: 7 Sep Wolverhampton Flat 8.6f Standard 7/12; 29 Sep Wolverhampton Flat 9.5f Standard 7/13; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 6/11 fig 42
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 42, 13 lb below field average; Official rating 47, 7 lb below field average; Poor recent finishing positions
- Corduroy (hrs_56188930) | 3yo G | 125lb | OR 50 | draw 4 | jockey Jack Doughty | trainer Steph Hollinshead (14d 0/2) | headgear t | last run 42 days | form 436500 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 75.00
    comment: Corduroy is winless in his last six and unplaced in his last two, so he is hard to fancy after 42 days off, with a third five starts back his best finish of late.
    DATA: model 2.3% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 9 May Haydock Flat 11.6f Good To Soft 5/6; 13 Oct Leicester Flat 10f Good To Soft 12/13; 26 Oct Redcar Flat 10f Heavy 14/14
    DATA against: Last-run finishing speed -7.4% vs that field (faded)
