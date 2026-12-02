# Card review packet: Newcastle (AW), 2026-12-02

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


## 3:18 Newcastle (AW) | race_id rac_32306228747 | Midnite A Next Generation Betting App Novice Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m4f98y | going Standard | AW | 8 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Don't Hurry Love (hrs_55634285) | 3yo F | 132lb | OR - | draw 2 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/25) | headgear - | last run 15 days | form 6-1 | MARKET 42.3% | 09:00 median 2.00 | Matchbook 2.18
    DATA: model 22.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Nov Southwell (AW) Flat 12f Standard 1/9 fig 72
    DATA for: Best recent form figure 72, 11 lb above field average; Last-run finishing speed +4.7% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Danseuse (hrs_64812951) | 3yo F | 125lb | OR - | draw 1 | jockey Harry Davies | trainer Simon Crisford (14d 6/14) | headgear - | last run 15 days | form 32 | MARKET 38.4% | 09:00 median 2.20 | Matchbook 2.40
    DATA: model 28.7% | style Unknown | runs in data 2 | last 3: 19 May Newcastle Flat 12.4f Standard 3/6; 17 Nov Southwell (AW) Flat 12f Standard 2/9 fig 75
    DATA for: Best recent form figure 75, 14 lb above field average; Trainer 43% wins (6/14), last 14 days; Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- The Resdev Tyke (hrs_48499318) | 5yo G | 134lb | OR - | draw 5 | jockey Joanna Mason | trainer Michael & David Easterby (14d 1/13) | headgear - | last run 28 days | form 22 | MARKET 13.0% | 09:00 median 5.50 | Matchbook 8.40
    DATA: model 22.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 28 Feb Doncaster Hurdle 16.6f Soft 2/7; 26 Oct Redcar Flat 10f Heavy 2/10 fig 56; 4 Nov Nottingham Flat 14f Soft 2/10 fig 77
    DATA for: Best recent form figure 77, 16 lb above field average; Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
- Fridaysman (hrs_57471085) | 4yo G | 134lb | OR - | draw 4 | jockey Kevin Stott | trainer Philip Kirby (14d 2/18) | headgear - | last run 256 days | form - | MARKET 2.4% | 09:00 median 26.00 | Matchbook 60.00
    DATA: model 13.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Mar Kelso NH Flat 16.2f Good To Soft 4/8
    DATA against: Returns from a 256-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Last Man Standing (hrs_51124843) | 6yo G | 134lb | OR - | draw 6 | jockey Aiden Brookes | trainer Philip Kirby (14d 2/18) | headgear - | wind surgery | last run 242 days | form - | MARKET 1.5% | 09:00 median 41.00 | Matchbook 110.00
    DATA: model 2.2% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 15 Jan Newcastle NH Flat 16.9f Good To Soft 15/15; 20 Mar Musselburgh Hurdle 17.4f Good To Soft 10/10; 4 Apr Carlisle Hurdle 19.3f Good PU/10
    DATA against: Poor recent finishing positions; Returns from a 242-day break
- Little Mayhem (hrs_59025533) | 5yo M | 129lb | OR - | draw 3 | jockey Barry McHugh | trainer David Thompson (14d 0/5) | headgear - | last run 26 days | form 5 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 250.00
    DATA: model 2.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 11 May Southwell NH Flat 15.8f Good 8/10; 24 May Kelso NH Flat 16.2f Good 6/6; 6 Nov Newcastle (AW) Flat 10f Standard 5/7 fig 40
    DATA against: Best recent form figure 40, 21 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Lilac Dandy (hrs_55148590) | 3yo F | 125lb | OR 44 | draw 7 | jockey Tom Eaves | trainer Alan Brown (14d 0/6) | headgear - | last run 26 days | form 087-84 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 240.00
    DATA: model 4.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 23 Sep Redcar Flat 7f Good 8/8; 6 Nov Newcastle (AW) Flat 10f Standard 4/7 fig 40
    DATA against: Best recent form figure 40, 21 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Rocky River (hrs_61649259) | 3yo G | 130lb | OR - | draw 9 | jockey Billy Garritty | trainer Liam Bailey (14d 0/3) | headgear - | last run 230 days | form 95 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 270.00
    DATA: model 2.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 15 Feb Newcastle Flat 8f Standard 9/9; 16 Apr Ripon Flat 10.9f Good To Soft 5/7
    DATA against: Returns from a 230-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 3:50 Newcastle (AW) | race_id rac_32306230684 | AW Trials Day - Lingfield 2nd Jan 2027 Handicap Stakes
Flat | Class 6 | 7f14y | going Standard | AW | 9 runners | rating band 0-60 | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Liquid Cooled (hrs_58469243) | 3yo G | 129lb | OR 54 | draw 3 | jockey Andrew Mullen | trainer Ben Haslam (14d 1/8) | headgear - | last run 13 days | form 563071 | MARKET 29.1% | 09:00 median 2.63 | Matchbook 3.55
    comment: Won last time out and only 13 days ago, so he arrives fit, and he has run over today's trip and going, but a seventh and an unplaced run before that make him hard to fancy.
    DATA: model 8.7% | style Held up (led 4% of runs) | runs in data 9 | last 3: 20 Oct Newcastle (AW) Flat 5f Standard 10/10 fig 33; 30 Oct Newcastle (AW) Flat 6f Standard 7/9 fig 43; 19 Nov Newcastle (AW) Flat 7f Standard 1/13 fig 59
    DATA for: Best recent form figure 59, 5 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Power Strike (hrs_62101676) | 3yo G | 134lb | OR 59 | draw 2 | jockey Ryan Sexton | trainer Julie Camacho (14d 1/16) | headgear p (1st time) | last run 11 days | form 607777 | MARKET 17.5% | 09:00 median 5.00 | Matchbook 5.30
    DATA: model 15.7% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 31 Aug Southwell Flat 8.1f Standard 7/10; 19 Oct Southwell (AW) Flat 8f Standard 7/14 fig 59; 21 Nov Newcastle (AW) Flat 8f Standard 7/13 fig 56
    DATA for: Best recent form figure 59, 5 lb above field average; First-time headgear
    DATA against: Poor recent finishing positions
- Archangel Josepi (hrs_56559181) | 3yo G | 130lb | OR 55 | draw 4 | jockey Faye McManoman | trainer Katie Scott (14d 0/8) | headgear - | last run 13 days | form 275265 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.20
    comment: The risk is that he is yet to win and was only fifth last time out.
    DATA: model 24.6% | style Midfield (led 8% of runs) | runs in data 9 | last 3: 31 Oct Southwell (AW) Flat 8f Standard 2/12 fig 59; 6 Nov Newcastle (AW) Flat 8f Standard 6/14 fig 50; 19 Nov Newcastle (AW) Flat 7f Standard 5/13 fig 58
    DATA for: Best recent form figure 59, 5 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Whatever Bruce (hrs_65678291) | 3yo G | 135lb | OR 60 | draw 7 | jockey Joanna Mason | trainer Gemma Tutty (14d 2/8) | headgear - | last run 15 days | form 66504 | MARKET 12.6% | 09:00 median 7.10 | Matchbook 7.40
    comment: Fourth last time out and only 15 days ago suggests he's in decent shape, and he has run over today's trip and going, but he's winless in his last five and was a sixth four and five starts back.
    DATA: model 4.5% | style Held up (led 4% of runs) | runs in data 5 | last 3: 25 Sep Newcastle Flat 6f Standard 5/5; 14 Oct Nottingham Flat 8.5f Good To Soft 10/10 fig 44; 17 Nov Southwell (AW) Flat 7f Standard 4/11 fig 57
    DATA for: Official rating 60, 5 lb above field average; Trainer 25% wins (2/8), last 14 days
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Ice Show (hrs_63810131) | 3yo F | 133lb | OR 58 | draw 8 | jockey Mark Winn | trainer David O'Meara (14d 2/12) | headgear h | last run 51 days | form 560310 | MARKET 10.6% | 09:00 median 8.45 | Matchbook 8.80
    comment: The risk is a 51-day absence after an unplaced run last time out, with 133 lb to carry from stall 8.
    DATA: model 23.7% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 8 Aug Redcar Flat 8f Good To Firm 3/8; 2 Oct Newcastle Flat 7.1f Standard 1/12; 12 Oct Newcastle Flat 8f Standard 12/13
    DATA for: Has won at this trip or further; Good recent finishing positions
- Scheffler (hrs_62908503) | 3yo G | 127lb | OR 52 | draw 6 | jockey Tom Eaves | trainer Adrian Nicholls (14d 0/2) | headgear b | last run 13 days | form 047303 | MARKET 8.5% | 09:00 median 10.50 | Matchbook 11.00
    comment: The main risk is that he is yet to win in his last six starts.
    DATA: model 6.4% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 2 Sep Hamilton Flat 8.3f Soft 3/10; 8 Oct Ayr Flat 8f Heavy 13/13; 19 Nov Newcastle (AW) Flat 7f Standard 3/13 fig 57
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
- Crown Inn To Win (hrs_57909579) | 3yo G | 130lb | OR 55 | draw 5 | jockey Barry McHugh | trainer Ivan Furtado (14d 0/15) | headgear - | last run 44 days | form 213750 | MARKET 4.0% | 09:00 median 21.00 | Matchbook 26.00
    DATA: model 7.7% | style Held up (led 8% of runs) | runs in data 9 | last 3: 30 Jul Wolverhampton Flat 12.2f Standard 7/12; 28 Sep Hamilton Flat 12.1f Soft 5/10; 19 Oct Southwell (AW) Flat 8f Standard 11/14 fig 41
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 41, 13 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Trainer 0 wins from 15 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Shush A Minute (hrs_54644793) | 3yo F | 121lb | OR 44 | draw 9 | jockey Rhys Elliott(5) | trainer John Ryan (14d 0/1) | headgear - | last run 30 days | form 65-959 | MARKET 2.3% | 09:00 median 41.00 | Matchbook 46.00
    DATA: model 4.1% | style Held up (led 5% of runs) | runs in data 3 | last 3: 27 Sep Ffos Las Flat 6f Soft 9/11; 17 Oct Southwell (AW) Flat 6f Standard 5/12 fig 44; 2 Nov Chelmsford (AW) Flat 7f Standard 9/13 fig 31
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 44, 10 lb below field average; Official rating 44, 11 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Elemma (hrs_52054961) | 3yo F | 132lb | OR 57 | draw 1 | jockey Billy Garritty | trainer Richard & Peter Fahey (14d 0/12) | headgear - | wind surgery | last run 116 days | form 45700 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 50.00
    comment: Elemma is winless in her last five, unplaced in her last two and best of the lot a fourth five starts back, and she returns after 116 days off, which makes her hard to fancy.
    DATA: model 4.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 30 May Chester Flat 7f Good 7/11; 25 Jun Newcastle Flat 7.1f Standard To Slow 13/13; 8 Aug Ayr Flat 6f Good 13/13
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Last-run finishing speed -5.4% vs that field (faded); Poor recent finishing positions; Returns from a 116-day break

## 4:20 Newcastle (AW) | race_id rac_32306232621 | Midnite A Next Generation Betting App Maiden Stakes (GBB Race)
Flat | Class 4 | 1m5y | going Standard | AW | 7 runners | rating band - | age 3yo+
DATA pace: Lone leader - Battlefield Boy is the only habitual front-runner and may be allowed an easy lead.
- Keble Forever (hrs_65774947) | 4yo C | 134lb | OR - | draw 5 | jockey Robert Havlin | trainer John & Thady Gosden (14d 4/25) | headgear - | last run 167 days | form 6 | MARKET 42.3% | 09:00 median 2.10 | Matchbook 2.18
    DATA: model 28.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 18 Jun Southwell Flat 8.1f Standard 6/13
    DATA for: Last-run finishing speed +3.8% vs that field (finished strongly)
    DATA against: Returns from a 167-day break; Lightly raced: 1 run in our data, so the model has little to go on
- National History (hrs_55545735) | 3yo G | 133lb | OR 87 | draw 1 | jockey Kevin Stott | trainer Ismail Mohammed & Jose Santos (14d 1/3) | headgear v (1st time) | last run 306 days | form 523-2 | MARKET 18.7% | 09:00 median 4.50 | Matchbook 5.20
    DATA: model 16.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 306-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Battlefield Boy (hrs_17392043466) | 3yo G | 133lb | OR - | draw 3 | jockey Kieran Shoemark | trainer Dylan Cunha (14d 3/20) | headgear - | last run 64 days | form 34 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 5.90
    DATA: model 26.3% | style Leader (led 38% of runs) | runs in data 2 | last 3: 10 Sep Lingfield Flat 8f Standard 3/8; 29 Sep Wolverhampton Flat 7.2f Standard 4/10
    DATA for: Pace: may get an uncontested lead
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Provencal (hrs_17396177918) | 3yo F | 128lb | OR - | draw 7 | jockey Cieren Fallon | trainer William Haggas (14d 4/29) | headgear - | last run - days | form - | MARKET 14.0% | 09:00 median 6.00 | Matchbook 7.20
    DATA: model 9.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Ruthless Ambition (hrs_56961779) | 3yo G | 133lb | OR - | draw 4 | jockey Callum Rodriguez | trainer David Simcock (14d 3/15) | headgear - | last run 30 days | form 6 | MARKET 7.5% | 09:00 median 12.00 | Matchbook 13.00
    DATA: model 11.9% | style Unknown | runs in data 1 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 6/10 fig 52
    DATA for: Trainer 20% wins (3/15), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Full of Magic (hrs_17394659310) | 3yo F | 128lb | OR - | draw 2 | jockey Shane Gray | trainer Daragh Bourke (14d 0/3) | headgear - | last run 33 days | form 8 | MARKET 1.0% | 09:00 median 101.00 | Matchbook 160.00
    DATA: model 4.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 8/9 fig 25
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Burrows Silver (hrs_65005241) | 3yo F | 128lb | OR - | draw 6 | jockey Andrew Mullen | trainer Rebecca Menzies (14d 1/20) | headgear - | last run 167 days | form 00 | MARKET 0.7% | 09:00 median 126.00 | Matchbook 240.00
    DATA: model 2.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 5 Jun Thirsk Flat 7f Good 10/10; 18 Jun Southwell Flat 8.1f Standard 12/13
    DATA against: Last-run finishing speed -7.0% vs that field (faded); Returns from a 167-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 4:50 Newcastle (AW) | race_id rac_32306234558 | All-Weather Championship Is Back Handicap Stakes
Flat | Class 3 | 7f14y | going Standard | AW | 13 runners | rating band 0-90 | age 3yo+
DATA pace: Even - Two likely leaders (Lord Capulet, Pol Roger). A fair, even gallop is most likely.
- Frankies Dream (hrs_42226156) | 4yo G | 125lb | OR 80 | draw 11 | jockey Jack Callan | trainer Jennie Candlish (14d 8/23) | headgear h | last run 13 days | form 884201 | MARKET 19.3% | 09:00 median 4.33 | Matchbook 4.60 | CHECK (skip line 4.11)
    comment: Frankies Dream won last time out just 13 days ago and has run over today's trip and going, though he was unplaced two starts back and has finished eighth twice earlier in this spell.
    DATA: model 12.7% | style Held up (led 5% of runs) | runs in data 12 | last 3: 25 Sep Newcastle Flat 7.1f Standard 2/11; 10 Oct York Flat 7.9f Soft 12/20; 19 Nov Newcastle (AW) Flat 7f Standard 1/14 fig 89
    DATA for: Best recent form figure 89, 10 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Trainer 35% wins (8/23), last 14 days; Last-run finishing speed +4.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Khaleejy (hrs_47192166) | 5yo G | 132lb | OR 87 | draw 1 | jockey Kevin Stott | trainer Ismail Mohammed & Jose Santos (14d 1/3) | headgear t (1st time) | last run 34 days | form 1423 | MARKET 16.4% | 09:00 median 4.50 | Matchbook 6.00
    comment: A 34-day break is the one reservation, though 132 lb from stall one is manageable.
    DATA: model 16.9% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 27 May Kempton Flat 7f Standard To Slow 4/10; 2 Jul Kempton Flat 7f Standard To Slow 2/8; 29 Oct Southwell (AW) Flat 7f Standard 3/14 fig 89
    DATA for: Best recent form figure 89, 10 lb above field average; Has won at this trip or further; Good recent finishing positions; First-time headgear
- Caragio (hrs_32061239) | 6yo G | 129lb | OR 84 | draw 13 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 1/10) | headgear /es | last run 14 days | form 331121 | MARKET 12.3% | 09:00 median 6.50 | Matchbook 7.40
    comment: Caragio arrives in cracking nick, a winner last time out, a second two starts back, and a winner three and four starts back, with just 14 days since that win and experience of today's trip and going.
    DATA: model 16.4% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 21 Oct Kempton (AW) Flat 6f Standard / Slow 1/12 fig 82; 31 Oct Newmarket Flat 6f Good To Soft 2/10 fig 84; 18 Nov Kempton (AW) Flat 7f Standard / Slow 1/12 fig 87
    DATA for: Best recent form figure 87, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- The Angel King (hrs_51649472) | 4yo G | 135lb | OR 90 | draw 8 | jockey Edward Greatrex | trainer Ian Williams (14d 3/41) | headgear - | last run 61 days | form 602026 | MARKET 11.6% | 09:00 median 6.00 | Matchbook 9.00
    comment: The risk is a 61-day break after a sixth last time out, with 135 lb to carry from stall eight.
    DATA: model 9.2% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 20 Aug York Flat 7.9f Good To Soft 11/14; 11 Sep Sandown Flat 7f Good To Soft 2/6; 2 Oct Ascot Flat 8f Good To Firm 6/9
    DATA for: Official rating 90, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Superposition (hrs_36515780) | 5yo G | 136lb | OR 91 | draw 5 | jockey Robert Havlin | trainer Ed Dunlop (14d 1/7) | headgear - | last run 126 days | form 091349 | MARKET 10.2% | 09:00 median 7.50 | Matchbook 9.80
    comment: The risk is a ninth last time out and 126 days off, with 136 lb to carry from stall five.
    DATA: model 9.8% | style Unknown | runs in data 7 | last 3: 25 Jun Newmarket Flat 7f Good To Firm 3/9; 10 Jul Ascot Flat 6f Good To Firm 4/11; 29 Jul Goodwood Flat 7f Good To Firm 9/20
    DATA for: Official rating 91, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Returns from a 126-day break
- Lord Capulet (hrs_45701782) | 4yo G | 125lb | OR 80 | draw 9 | jockey Harry Vigors(5) | trainer Kevin Ryan (14d 0/5) | headgear - | last run 68 days | form 123601 | MARKET 9.1% | 09:00 median 9.00 | Matchbook 9.80
    comment: Lord Capulet won last time out and has two wins in his last six starts, but a 68-day layoff and a patchy run between those wins temper that.
    DATA: model 5.4% | style Leader (led 57% of runs) | runs in data 12 | last 3: 9 Jul Doncaster Flat 7f Good To Firm 6/10; 19 Aug Carlisle Flat 6.9f Soft 10/10; 25 Sep Newcastle Flat 7.1f Standard 1/11
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Has won at this trip or further
- Beale Street (hrs_37475389) | 5yo G | 126lb | OR 81 | draw 6 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/8) | headgear - | last run 13 days | form 102174 | MARKET 7.9% | 09:00 median 9.00 | Matchbook 13.00
    comment: Beale Street is hard to fancy after a fourth last time out and a seventh two starts back, though he did win three starts back and has run over today's trip and going before.
    DATA: model 6.5% | style Held up (led 8% of runs) | runs in data 10 | last 3: 26 Jun Doncaster Flat 7f Good To Firm 1/7; 24 Oct Doncaster Flat 7f Heavy 7/13 fig 71; 19 Nov Newcastle (AW) Flat 6f Standard 4/14 fig 85
    DATA for: Best recent form figure 85, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- New Vega (hrs_54644737) | 3yo F | 133lb | OR 88 | draw 10 | jockey Harry Davies | trainer Simon Crisford (14d 6/14) | headgear - | last run 93 days | form 214-56 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 24.00
    comment: She has slipped from a win four starts back to a fifth two starts back and a sixth last time out, and the 93-day break raises fitness questions, though she has run over today's trip.
    DATA: model 3.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 18 Jul Newbury Flat 7f Good To Firm 5/6; 31 Aug Epsom Downs Flat 7f Good To Soft 6/8
    DATA for: Trainer 43% wins (6/14), last 14 days
    DATA against: Returns from a 93-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Society Kiss (hrs_52615122) | 3yo F | 129lb | OR 84 | draw 7 | jockey Lewis Edmunds | trainer John Mackie (14d 0/9) | headgear p | last run 14 days | form 200319 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 42.00
    comment: Society Kiss was a ninth last time out, though she won two starts back and was third three starts before that, and she's fresh enough after 14 days.
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 7 | last 3: 1 Oct Newcastle Flat 6f Standard 3/9; 2 Nov Chelmsford (AW) Flat 7f Standard 1/8 fig 86; 18 Nov Kempton (AW) Flat 7f Standard / Slow 9/12 fig 71
    DATA for: Best recent form figure 86, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Grand Traverse (hrs_34666044) | 6yo G | 130lb | OR 85 | draw 12 | jockey Shane Gray | trainer Geoffrey Harker (14d 1/2) | headgear b (1st time) | last run 25 days | form 5-6500 | MARKET 2.1% | 09:00 median 41.00 | Matchbook 44.00
    DATA: model 2.5% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 5 Mar Newcastle Flat 7.1f Standard 5/8; 29 Oct Southwell (AW) Flat 7f Standard 14/14 fig 61; 7 Nov Doncaster Flat 6f Good To Soft 22/22
    DATA for: First-time headgear
    DATA against: Best recent form figure 61, 18 lb below field average; Recent figures 24 lb below its current mark (looks high in the weights)
- Midnight Lion (hrs_31395399) | 6yo G | 132lb | OR 87 | draw 2 | jockey Lauren Young(5) | trainer Jim Goldie (14d 1/19) | headgear - | last run 243 days | form 61-150 | MARKET 2.0% | 09:00 median 26.00 | Matchbook 85.00
    comment: Midnight Lion won three and four starts back but has tailed off since, a fifth two starts back then unplaced last time, and he returns after 243 days off.
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Jan Newcastle Flat 10.2f Standard 1/6; 20 Feb Southwell Flat 8.1f Standard 5/12; 3 Apr Newcastle Flat 10.2f Standard 12/14
    DATA for: Has won at this trip or further
    DATA against: Returns from a 243-day break
- County Carlow (hrs_62779157) | 3yo G | 122lb | OR 77 | draw 4 | jockey Andrew Mullen | trainer Ben Haslam (14d 1/8) | headgear - | last run 28 days | form 127070 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 65.00
    comment: County Carlow has been well beaten lately, unplaced last time out and a seventh two starts back, so he is hard to fancy, though a win six starts back and a second five starts back show he has ability.
    DATA: model 1.7% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 28 Aug Thirsk Flat 6f Good 18/18; 19 Sep Chester Flat 7f Heavy 7/8; 4 Nov Musselburgh Flat 7f Soft 11/12 fig 62
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 62, 17 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Official rating 77, 7 lb below field average; Last-run finishing speed -2.1% vs that field (faded); Poor recent finishing positions
- Pol Roger (hrs_31148579) | 6yo G | 122lb | OR 77 | draw 3 | jockey Rhys Elliott(5) | trainer Michael Dods (14d 2/11) | headgear - | last run 13 days | form 104908 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 95.00
    comment: Pol Roger has been well beaten of late, an eighth last time out following a ninth three starts back, and his only win came six starts back, so he is hard to fancy.
    DATA: model 1.8% | style Leader (led 72% of runs) | runs in data 12 | last 3: 27 Oct Catterick Flat 12f Soft 9/10; 7 Nov Doncaster Flat 7f Good To Soft 10/12 fig 59; 19 Nov Newcastle (AW) Flat 7f Standard 8/14 fig 71
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 71, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 77, 7 lb below field average; Poor recent finishing positions

## 5:20 Newcastle (AW) | race_id rac_32306236495 | AWC Season 14 Has Begun Handicap Stakes
Flat | Class 6 | 1m5y | going Standard | AW | 10 runners | rating band 0-65 | age 3yo
DATA pace: Lone leader - Amber Hamur is the only habitual front-runner and may be allowed an easy lead.
- Master of Entropy (hrs_57160131) | 3yo G | 135lb | OR 65 | draw 5 | jockey Callum Rodriguez | trainer John & Sean Quinn (14d 0/10) | headgear - | last run 11 days | form 646662 | MARKET 30.2% | 09:00 median 2.63 | Matchbook 3.15
    comment: Master of Entropy steps up from a second last time out, just 11 days ago, and has run over today's trip and going before.
    DATA: model 10.3% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 26 Jul Pontefract Flat 8f Good To Firm 6/7; 1 Sep Wolverhampton Flat 8.6f Standard 6/6; 21 Nov Newcastle (AW) Flat 7f Standard 2/13 fig 72
    DATA for: Best recent form figure 72, 14 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Blue Hill (hrs_50435315) | 3yo F | 127lb | OR 57 | draw 11 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 1/10) | headgear b (1st time) | last run 7 days | form 455734 | MARKET 18.0% | 09:00 median 4.50 | Matchbook 5.30
    comment: Blue Hill was fourth last time out and a third two starts back, yet she is winless in her last six and returns just seven days later, though she has run over today's trip and going before.
    DATA: model 13.5% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 14 Oct Nottingham Flat 8.5f Good To Soft 7/8 fig 45; 28 Oct Kempton (AW) Flat 8f Standard / Slow 3/10 fig 67; 25 Nov Kempton (AW) Flat 8f Standard / Slow 4/12 fig 56
    DATA for: Best recent form figure 67, 9 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Last-run finishing speed +2.7% vs that field (finished strongly); First-time headgear
- Viviana (hrs_63840028) | 3yo F | 130lb | OR 60 | draw 10 | jockey Cieren Fallon | trainer Charlie Johnston (14d 0/17) | headgear - | last run 33 days | form 427629 | MARKET 10.0% | 09:00 median 8.00 | Matchbook 9.80
    DATA: model 7.3% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 2 Sep Kempton Flat 7f Standard To Slow 6/6; 15 Sep Redcar Flat 8f Good 2/13; 30 Oct Newcastle (AW) Flat 7f Standard 9/11 fig 49
    DATA against: Best recent form figure 49, 9 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Trainer 0 wins from 17 runs, last 14 days
- Red Dahlia (hrs_17391580374) | 3yo F | 132lb | OR 62 | draw 3 | jockey Kevin Stott | trainer Lawrence Mullaney (14d 0/2) | headgear - | last run 11 days | form 7745 | MARKET 7.7% | 09:00 median 11.00 | Matchbook 12.50
    comment: The risk is that she is yet to win in her last four and carries 132 lb from draw 3.
    DATA: model 15.7% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 21 Sep Fairyhouse Flat 7f Good 7/17; 10 Oct Naas Flat 7f Soft 4/11; 21 Nov Newcastle (AW) Flat 6f Standard 5/13 fig 57
- Amber Hamur (hrs_55545798) | 3yo F | 134lb | OR 64 | draw 6 | jockey Oisin Orr | trainer Edward Bethell (14d 1/15) | headgear - | last run 51 days | form 211358 | MARKET 7.4% | 09:00 median 11.00 | Matchbook 13.00
    comment: Amber Hamur won two starts running four and five runs back, and was a third three starts back, but she has since faded to a fifth and then an eighth last time out. She has run over today's trip and going, though 51 days off and 134 lb from stall six make this tougher.
    DATA: model 14.8% | style Leader (led 38% of runs) | runs in data 8 | last 3: 25 Aug Musselburgh Flat 8.9f Good 3/8; 22 Sep Beverley Flat 8.5f Good 5/10; 12 Oct Newcastle Flat 8f Standard 8/11
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
- Paroda Diva (hrs_51491426) | 3yo F | 132lb | OR 62 | draw 9 | jockey Shane Gray | trainer Patrick Neville (14d 0/1) | headgear p | last run 79 days | form 612687 | MARKET 7.3% | 09:00 median 11.50 | Matchbook 13.00
    comment: The main risk is a slide to seventh last time out and an eighth two starts back, after 79 days off.
    DATA: model 11.8% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 10 Aug Ayr Flat 8f Good To Soft 6/10; 1 Sep Ripon Flat 8f Soft 8/13; 14 Sep Thirsk Flat 6f Good 7/11
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- Jackabi (hrs_55666009) | 3yo G | 135lb | OR 65 | draw 8 | jockey Alfie Redman(7) | trainer Max Comley (14d 1/5) | headgear t | wind surgery | last run 79 days | form 051490 | MARKET 5.8% | 09:00 median 12.00 | Matchbook 20.00
    comment: Jackabi has run over today's trip and on this going, and he won four starts back, but he's been unplaced last time out and a ninth two starts back since, and a 79-day break raises fitness questions.
    DATA: model 6.1% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 6 Aug Chepstow Flat 7.1f Good To Firm 4/7; 31 Aug Southwell Flat 8.1f Standard 9/9; 14 Sep Kempton Flat 8f Standard To Slow 10/10
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Last-run finishing speed -6.5% vs that field (faded)
- Henry Halflight (hrs_61242069) | 3yo G | 132lb | OR 62 | draw 1 | jockey Billy Garritty | trainer Liam Bailey (14d 0/3) | headgear p | last run 11 days | form 180605 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 19.00
    comment: Henry Halflight is hard to fancy, having finished fifth last time out and been beaten in all five runs since his win six starts back. On the plus side, he has run over today's trip and going before and is back after just 11 days.
    DATA: model 6.3% | style Midfield (led 29% of runs) | runs in data 8 | last 3: 1 Oct Newcastle Flat 7.1f Standard 6/10; 20 Oct Newcastle (AW) Flat 8f Standard 12/12 fig 32; 21 Nov Newcastle (AW) Flat 7f Standard 5/13 fig 64
    DATA for: Best recent form figure 64, 6 lb above field average
- Trumph (hrs_57718066) | 3yo F | 134lb | OR 64 | draw 7 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 0/15) | headgear - | last run 47 days | form -06005 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 19.00
    comment: Winless in her last five, Trumph was only fifth last time out and has been unplaced in three of the other four, so she is hard to fancy after 47 days off.
    DATA: model 8.2% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 27 Aug Navan Flat 8.1f Good 11/12; 9 Sep Cork Flat 8f Good 16/18; 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 5/14 fig 62
    DATA for: Best recent form figure 62, 4 lb above field average
    DATA against: Trainer 0 wins from 15 runs, last 14 days
- Mali Star (hrs_51619183) | 3yo G | 121lb | OR 51 | draw 2 | jockey Joanna Mason | trainer Ruth Carr (14d 3/15) | headgear - | last run 32 days | form 6-3380 | MARKET 3.3% | 09:00 median 26.00 | Matchbook 29.00
    comment: Winless in his last five and unplaced last time out, Mali Star followed an eighth with that effort, so he is hard to fancy, though two thirds three and four starts back show he can bang in a decent run.
    DATA: model 5.9% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 4 May Bath Flat 8f Good 3/8; 5 Jun Bath Flat 10.2f Good 8/13; 31 Oct Southwell (AW) Flat 8f Standard 13/14 fig 33
    DATA for: Trainer 20% wins (3/15), last 14 days; Carries 10 lb less than average
    DATA against: Best recent form figure 33, 25 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Official rating 51, 10 lb below field average

## 5:50 Newcastle (AW) | race_id rac_32306238432 | AWC Season 14 Has Begun Handicap Stakes (Div I)
Flat | Class 5 | 7f14y | going Standard | AW | 10 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Victory Sound (hrs_39961719) | 4yo G | 116lb | OR 51 | draw 8 | jockey Ethan Tindall(5) | trainer Mark Usher (14d 2/11) | headgear - | last run 7 days | form 153261 | MARKET 31.7% | 09:00 median 2.63 | Matchbook 2.94
    comment: He has run over today's trip and going, and carries 116 lb from draw 8.
    DATA: model 9.5% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 2/10 fig 56; 21 Nov Lingfield (AW) Flat 8f Standard 6/11 fig 49; 25 Nov Newcastle (AW) Flat 7f Standard 1/12 fig 59
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 14 lb less than average
    DATA against: Best recent form figure 59, 5 lb below field average; Official rating 51, 14 lb below field average
- Moonstone Boy (hrs_34471850) | 5yo G | 132lb | OR 67 | draw 5 | jockey Lewis Edmunds | trainer Jennie Candlish (14d 8/23) | headgear v | last run 9 days | form 784654 | MARKET 14.1% | 09:00 median 5.50 | Matchbook 7.20
    comment: Moonstone Boy is yet to win in his last six, but he's been consistent enough, a fourth last time out only nine days ago, and he has run over today's trip and going before.
    DATA: model 17.7% | style Held up (led 3% of runs) | runs in data 8 | last 3: 19 Sep Chester Flat 6.1f Heavy 6/10; 16 Oct Haydock Flat 5f Heavy 5/14 fig 75; 23 Nov Newcastle (AW) Flat 6f Standard 4/10 fig 68
    DATA for: Best recent form figure 75, 11 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Trainer 35% wins (8/23), last 14 days
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Flowstate (hrs_42326613) | 5yo G | 133lb | OR 68 | draw 10 | jockey Mark Winn | trainer David O'Meara (14d 2/12) | headgear v | last run 15 days | form 415660 | MARKET 11.3% | 09:00 median 7.80 | Matchbook 8.20
    comment: The risk is a poor run of late, with unplaced last time out and a sixth, then another sixth before that.
    DATA: model 9.2% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 25 Sep Newcastle Flat 7.1f Standard 6/11; 12 Oct Newcastle Flat 7.1f Standard 6/13; 17 Nov Southwell (AW) Flat 7f Standard 10/11 fig 56
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 56, 8 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Last-run finishing speed -2.6% vs that field (faded); Poor recent finishing positions
- Sea Legend (hrs_30837681) | 6yo G | 134lb | OR 69 | draw 4 | jockey Lauren Young(5) | trainer Jim Goldie (14d 1/19) | headgear h | last run 43 days | form 183185 | MARKET 10.0% | 09:00 median 8.00 | Matchbook 9.80
    comment: The risk is a modest fifth last time out and a 43-day break.
    DATA: model 11.7% | style Held up (led 4% of runs) | runs in data 8 | last 3: 27 Mar Newcastle Flat 8f Standard 1/9; 20 Apr Redcar Flat 8f Good To Firm 8/9; 20 Oct Newcastle (AW) Flat 8f Standard 5/12 fig 68
    DATA for: Best recent form figure 68, 4 lb above field average; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Roaring Ralph (hrs_29227254) | 6yo G | 129lb | OR 64 | draw 7 | jockey Rhys Elliott(5) | trainer Michael Dods (14d 2/11) | headgear p | last run 11 days | form 500397 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 9.40
    comment: Fit after 11 days, Roaring Ralph has run over today's trip and on this going, and his third three starts back is the pick of a recent run that includes a seventh last time out.
    DATA: model 6.9% | style Midfield (led 29% of runs) | runs in data 17 | last 3: 12 Oct Newcastle Flat 6f Standard 3/11; 30 Oct Newcastle (AW) Flat 6f Standard 9/11 fig 58; 21 Nov Newcastle (AW) Flat 6f Standard 7/13 fig 58
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 58, 6 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- South Kensington (hrs_35512687) | 5yo M | 127lb | OR 62 | draw 3 | jockey Shay Farmer(5) | trainer Adam Kirby (14d 1/10) | headgear t | last run 28 days | form 720154 | MARKET 7.7% | 09:00 median 11.00 | Matchbook 12.50
    comment: South Kensington arrives in fair order after 28 days off, a fourth last time out and a win three starts back, and she has run over today's trip and on this going.
    DATA: model 13.6% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 6 Oct Brighton Flat 8f Good To Firm 1/10; 15 Oct Brighton Flat 8f Good 5/14 fig 54; 4 Nov Kempton (AW) Flat 8f Standard / Slow 4/13 fig 73
    DATA for: Best recent form figure 73, 9 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Last-run finishing speed +3.6% vs that field (finished strongly); Has won at this trip or further
- Bowood (hrs_36329006) | 6yo G | 132lb | OR 67 | draw 2 | jockey Kevin Stott | trainer Lawrence Mullaney (14d 0/2) | headgear /es | last run 25 days | form 307000 | MARKET 6.0% | 09:00 median 15.00 | Matchbook 15.00
    DATA: model 3.5% | style Held up (led 4% of runs) | runs in data 10 | last 3: 15 Sep Redcar Flat 8f Good 12/13; 10 Oct Southwell Flat 8.1f Standard 12/12; 7 Nov Doncaster Flat 7f Good To Soft 10/12 fig 49
    DATA against: Best recent form figure 49, 15 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Spartan Fighter (hrs_18518192) | 9yo G | 131lb | OR 66 | draw 6 | jockey Cam Hardie | trainer Antony Brittain (14d 1/16) | headgear v | last run 51 days | form 197120 | MARKET 3.7% | 09:00 median 23.00 | Matchbook 29.00
    comment: Spartan Fighter was unplaced last time out and is back after 51 days off, which makes him hard to fancy, though a second two starts back and a win three starts back show he has some ability.
    DATA: model 11.8% | style Midfield (led 29% of runs) | runs in data 10 | last 3: 5 Sep Newcastle Flat 7.1f Standard 1/8; 2 Oct Newcastle Flat 7.1f Standard 2/13; 12 Oct Newcastle Flat 7.1f Standard 11/13
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 9, older than most of this field
- The Gay Blade (hrs_26356659) | 7yo G | 128lb | OR 63 | draw 1 | jockey Andrew Mullen | trainer Iain Jardine (14d 0/15) | headgear - | last run 11 days | form 874570 | MARKET 3.1% | 09:00 median 23.00 | Matchbook 42.00
    comment: Winless in his last six, The Gay Blade was unplaced last time and has finished no better than a fourth four starts back, so he is hard to fancy.
    DATA: model 6.6% | style Prominent (led 4% of runs) | runs in data 19 | last 3: 27 Oct Catterick Flat 7f Soft 5/15 fig 71; 4 Nov Musselburgh Flat 7f Soft 7/12 fig 59; 21 Nov Newcastle (AW) Flat 7f Standard 11/13 fig 48
    DATA for: Best recent form figure 71, 7 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Trainer 0 wins from 15 runs, last 14 days
- Ecclefechan (hrs_53390295) | 3yo G | 135lb | OR 70 | draw 9 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/24) | headgear p | last run 9 days | form 179059 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 40.00
    comment: Ecclefechan has run over today's trip and on this going and is back quickly after nine days, but he's finished ninth last time out and a fifth two starts back, with his only win six starts back.
    DATA: model 9.6% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 5 Oct Yarmouth Flat 8f Good To Firm 10/11; 20 Oct Yarmouth Flat 7f Soft 5/9 fig 65; 23 Nov Wolverhampton (AW) Flat 8.5f Standard 9/10 fig 55
    DATA for: Official rating 70, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average

## 6:20 Newcastle (AW) | race_id rac_32306616147 | AWC Season 14 Has Begun Handicap Stakes (Div II)
Flat | Class 5 | 7f14y | going Standard | AW | 9 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Cavallo Pazzo (hrs_30469544) | 7yo G | 133lb | OR 68 | draw 9 | jockey Shane Gray | trainer Daragh Bourke (14d 0/3) | headgear tv | last run 28 days | form 6-8116 | MARKET 19.4% | 09:00 median 4.33 | Matchbook 4.80 | CHECK (skip line 4.11)
    comment: The one concern is a sixth last time out, and he carries 133 lb after 28 days off.
    DATA: model 20.3% | style Held up (led 4% of runs) | runs in data 4 | last 3: 16 Oct Newcastle (AW) Flat 7f Standard 1/9 fig 65; 30 Oct Newcastle (AW) Flat 7f Standard 1/10 fig 72; 4 Nov Musselburgh Flat 8f Soft 6/10 fig 62
    DATA for: Best recent form figure 72, 8 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 7, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Tough Enough (hrs_29918035) | 6yo G | 128lb | OR 63 | draw 2 | jockey Ethan Tindall(5) | trainer Antony Brittain (14d 1/16) | headgear - | last run 11 days | form 640761 | MARKET 18.9% | 09:00 median 4.00 | Matchbook 5.40
    comment: The risk is a patchy record before that win, with a sixth and a seventh in the two runs prior.
    DATA: model 7.7% | style Midfield (led 8% of runs) | runs in data 9 | last 3: 16 Aug Southwell Flat 6.1f Standard 7/14; 5 Nov Southwell (AW) Flat 6f Standard 6/9 fig 55; 21 Nov Newcastle (AW) Flat 7f Standard 1/13 fig 69
    DATA for: Best recent form figure 69, 5 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further
- Jamaican Storm (hrs_46265471) | 4yo G | 131lb | OR 66 | draw 4 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/8) | headgear - | last run 33 days | form 361232 | MARKET 15.6% | 09:00 median 5.00 | Matchbook 6.60
    comment: Jamaican Storm arrives in fine heart, second last time out and a third two starts back, with a win four starts back, and he has run over today's trip and going before.
    DATA: model 15.1% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 5 Sep Newcastle Flat 7.1f Standard 2/8; 2 Oct Newcastle Flat 8f Standard 3/6; 30 Oct Newcastle (AW) Flat 7f Standard 2/11 fig 67
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Criminal Shore (hrs_46233817) | 4yo G | 132lb | OR 67 | draw 1 | jockey Mark Winn | trainer David O'Meara (14d 2/12) | headgear v | last run 16 days | form 357033 | MARKET 13.6% | 09:00 median 6.00 | Matchbook 7.20
    DATA: model 10.5% | style Midfield (led 23% of runs) | runs in data 17 | last 3: 12 Oct Newcastle Flat 7.1f Standard 10/13; 30 Oct Newcastle (AW) Flat 8f Standard 3/10 fig 63; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 3/12 fig 64
    DATA for: Has won at this trip or further; Good recent finishing positions
- Lady Vega (hrs_52267964) | 3yo F | 135lb | OR 70 | draw 3 | jockey Joanna Mason | trainer Gemma Tutty (14d 2/8) | headgear - | last run 41 days | form 4710 | MARKET 9.3% | 09:00 median 10.00 | Matchbook 9.60
    comment: Lady Vega won two starts back but was unplaced last time out, 41 days ago, and she has a seventh and a fourth earlier in that run.
    DATA: model 13.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 14 Jun Doncaster Flat 7f Good 7/12; 23 Sep Redcar Flat 7f Good 1/8; 22 Oct Newmarket Flat 8f Soft 10/15 fig 61
    DATA for: Trainer 25% wins (2/8), last 14 days; Has won at this trip or further
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Hassaniya (hrs_56843640) | 3yo G | 133lb | OR 68 | draw 5 | jockey Andrew Mullen | trainer Iain Jardine (14d 0/15) | headgear - | last run 51 days | form 330204 | MARKET 7.8% | 09:00 median 11.00 | Matchbook 12.00
    comment: Hassaniya has been consistent, with a fourth last time out, a second three starts back and a pair of thirds before that, and he has run over today's trip. Without a win in his last six and 51 days since his last run, rustiness is the main risk from stall five.
    DATA: model 11.3% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 15 Sep Punchestown Flat 8.1f Good 2/14; 19 Sep Gowran Park Flat 9.5f Yielding To Soft 11/14; 12 Oct Roscommon Flat 7.5f Soft 4/11
    DATA against: Trainer 0 wins from 15 runs, last 14 days
- Boubyan (hrs_43667057) | 4yo G | 127lb | OR 62 | draw 8 | jockey Kevin Stott | trainer Lawrence Mullaney (14d 0/2) | headgear p | last run 11 days | form 355168 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.00
    comment: Back quickly after 11 days, he carries 127 lb from stall 8.
    DATA: model 10.4% | style Held up (led 5% of runs) | runs in data 16 | last 3: 12 Oct Newcastle Flat 8f Standard 1/13; 20 Oct Newcastle (AW) Flat 8f Standard 6/12 fig 54; 21 Nov Newcastle (AW) Flat 8f Standard 8/13 fig 56
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 56, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Jkr Cobbler (hrs_25637822) | 7yo G | 127lb | OR 62 | draw 6 | jockey Cara Tuke(7) | trainer Iain Jardine (14d 0/15) | headgear - | last run 11 days | form 499194 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 18.00
    comment: Jkr Cobbler was a fourth last time out, 11 days ago, but he was a ninth two starts back and has finished ninth in two of his other last six runs, so he is hard to fancy.
    DATA: model 8.0% | style Held up (led 3% of runs) | runs in data 14 | last 3: 12 Oct Musselburgh Flat 7.1f Good To Soft 1/11; 4 Nov Musselburgh Flat 7f Soft 9/12 fig 53; 21 Nov Newcastle (AW) Flat 7f Standard 4/13 fig 64
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Aged 7, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Coolree (hrs_30469901) | 7yo G | 131lb | OR 66 | draw 7 | jockey Oisin Orr | trainer Sam England (14d 6/22) | headgear t | last run 15 days | form 731605 | MARKET 3.9% | 09:00 median 23.00 | Matchbook 25.00
    comment: Fifth last time out and a winner four starts back, Coolree has run over today's trip and on this going and returns after 15 days, but he's been beaten in his last three outings bar that fifth, and 131 lb from stall seven asks plenty of a midfield sort.
    DATA: model 3.1% | style Midfield (led 29% of runs) | runs in data 15 | last 3: 16 Oct Newcastle (AW) Flat 8f Standard 6/9 fig 61; 4 Nov Nottingham Flat 8.5f Soft 14/14 fig 42; 17 Nov Southwell (AW) Flat 7f Standard 5/11 fig 61
    DATA for: Trainer 27% wins (6/22), last 14 days; Has won at this trip or further
    DATA against: Aged 7, older than most of this field

## 6:50 Newcastle (AW) | race_id rac_32306240369 | Midnite Ain't Your Grandad's Bookie Handicap Stakes
Flat | Class 5 | 6f | going Standard | AW | 11 runners | rating band 0-75 | age 3yo+
DATA pace: Even - Two likely leaders (Methgal, Veydari). A fair, even gallop is most likely.
- Prosperitas (hrs_43508451) | 4yo G | 135lb | OR 75 | draw 2 | jockey Callum Rodriguez | trainer T. J. Kent (14d 0/9) | headgear p | last run 13 days | form 044904 | MARKET 25.2% | 09:00 median 3.25 | Matchbook 3.75 | CHECK (skip line 3.09)
    DATA: model 8.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 24 Oct Doncaster Flat 7f Heavy 9/12 fig 40; 31 Oct Newmarket Flat 7f Good To Soft 11/16 fig 64; 19 Nov Newcastle (AW) Flat 7f Standard 4/14 fig 81
    DATA for: Best recent form figure 81, 16 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 75, 7 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Carries 7 lb more than average
- Methgal (hrs_39962125) | 4yo G | 131lb | OR 71 | draw 6 | jockey Kieran Shoemark | trainer Dylan Cunha (14d 3/20) | headgear t | last run 15 days | form 212323 | MARKET 17.6% | 09:00 median 4.50 | Matchbook 5.60
    comment: Methgal arrives in cracking form, third last time out, second two starts back and a winner five starts back, and has run over today's trip and going on a fresh 15-day turnaround.
    DATA: model 17.6% | style Leader (led 29% of runs) | runs in data 18 | last 3: 12 Oct Yarmouth Flat 6f Good To Soft 3/13; 23 Oct Wolverhampton (AW) Flat 6f Standard 2/7 fig 69; 17 Nov Southwell (AW) Flat 6f Standard 3/13 fig 74
    DATA for: Best recent form figure 74, 9 lb above field average; Has won at this trip or further; Good recent finishing positions; Course: front-runners have won 1.3× their fair share at 6f here
- Brave Traveller (hrs_56844011) | 3yo G | 127lb | OR 67 | draw 11 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/8) | headgear - | last run 9 days | form 732552 | MARKET 10.9% | 09:00 median 8.00 | Matchbook 8.40
    comment: Runner-up last time out and only nine days ago, Brave Traveller looks fit and has run over today's trip and going, but he's yet to win in his last six starts, with two fifths in between.
    DATA: model 9.9% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 8 Aug Redcar Flat 6f Good To Firm 5/7; 30 Oct Newcastle (AW) Flat 6f Standard 5/9 fig 64; 23 Nov Newcastle (AW) Flat 6f Standard 2/8 fig 67
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Aberama Gold (hrs_18518801) | 9yo G | 132lb | OR 72 | draw 10 | jockey Mark Winn | trainer David O'Meara (14d 2/12) | headgear v | last run 15 days | form 202450 | MARKET 9.0% | 09:00 median 9.00 | Matchbook 10.50
    comment: Aberama Gold has twice finished second in his last six outings, a fourth three starts back among them, and he's fresh from a 15-day break, with experience of today's trip and going.
    DATA: model 9.1% | style Prominent (led 3% of runs) | runs in data 19 | last 3: 23 Oct Doncaster Flat 6f Heavy 4/12 fig 78; 27 Oct Catterick Flat 6f Soft 5/8 fig 70; 17 Nov Southwell (AW) Flat 6f Standard 10/13 fig 65
    DATA for: Best recent form figure 78, 13 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Aged 9, older than most of this field
- Harry's Halo (hrs_30980789) | 6yo G | 133lb | OR 73 | draw 9 | jockey Joanna Mason | trainer Kevin & Lauren Frost (14d 0/12) | headgear t | last run 7 days | form 321958 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 12.00
    comment: The risk is a quick return seven days after an eighth last time out, with a fifth and a ninth before that.
    DATA: model 8.5% | style Held up (led 3% of runs) | runs in data 7 | last 3: 16 Oct Haydock Flat 5f Heavy 9/14 fig 60; 31 Oct Newmarket Flat 6f Good To Soft 5/10 fig 68; 25 Nov Newcastle (AW) Flat 6f Standard 8/11 fig 73
    DATA for: Best recent form figure 73, 8 lb above field average; Official rating 73, 5 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Carries 5 lb more than average
- Veydari (hrs_41782741) | 4yo G | 129lb | OR 69 | draw 8 | jockey Ryan Sexton | trainer Julie Camacho (14d 1/16) | headgear - | last run 37 days | form 7-2343 | MARKET 7.8% | 09:00 median 11.00 | Matchbook 12.00
    comment: The main risk is that he remains without a win in his last five starts, and 129 lb is no small burden.
    DATA: model 10.8% | style Leader (led 38% of runs) | runs in data 4 | last 3: 21 Sep Hamilton Flat 5f Soft 3/6; 5 Oct Pontefract Flat 6f Good 4/12; 26 Oct Leicester Flat 5f Soft 3/7 fig 70
    DATA for: Best recent form figure 70, 5 lb above field average; Good recent finishing positions; Course: front-runners have won 1.3× their fair share at 6f here
- Pit Boss (hrs_40725888) | 4yo G | 117lb | OR 57 | draw 5 | jockey Andrew Mullen | trainer Liam Bailey (14d 0/3) | headgear tb | last run 26 days | form 908364 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 15.00
    comment: Pit Boss is yet to win in his last six starts, though a fourth last time out, after a sixth two starts back, hints at a slight upturn.
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 16 | last 3: 20 Oct Newcastle (AW) Flat 6f Standard 3/12 fig 58; 30 Oct Newcastle (AW) Flat 7f Standard 6/10 fig 59; 6 Nov Newcastle (AW) Flat 6f Standard 4/14 fig 60
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Best recent form figure 60, 5 lb below field average; Official rating 57, 11 lb below field average
- Lumenbourg (hrs_37807098) | 5yo G | 122lb | OR 62 | draw 4 | jockey Rhys Elliott(5) | trainer Katie Scott (14d 0/8) | headgear v | last run 9 days | form 652303 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 19.00
    comment: He has run over today's trip and going before, and he races from stall four off 122 lb.
    DATA: model 8.5% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 28 Sep Hamilton Flat 6f Soft 3/6; 26 Oct Redcar Flat 6f Heavy 10/14 fig 48; 23 Nov Newcastle (AW) Flat 6f Standard 3/10 fig 63
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 62, 6 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Tactical Blitz (hrs_50434160) | 3yo G | 129lb | OR 69 | draw 3 | jockey Billy Garritty | trainer Liam Bailey (14d 0/3) | headgear b | last run 26 days | form 878615 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 26.00
    comment: Tactical Blitz bounced back from a run of finishes between sixth and eighth to win two starts back, then a fifth last time out keeps him in the picture, and he has run over today's trip and going.
    DATA: model 9.4% | style Held up (led 3% of runs) | runs in data 12 | last 3: 20 Oct Newcastle (AW) Flat 7f Standard 6/14 fig 62; 30 Oct Newcastle (AW) Flat 6f Standard 1/9 fig 65; 6 Nov Newcastle (AW) Flat 6f Standard 5/14 fig 63
    DATA for: Has won at this trip or further
- Pal Joey (hrs_52772307) | 4yo G | 119lb | OR 59 | draw 7 | jockey Lauren Young(5) | trainer Jim Goldie (14d 1/19) | headgear - | last run 26 days | form 059880 | MARKET 3.7% | 09:00 median 23.00 | Matchbook 25.00
    comment: Pal Joey is hard to fancy, yet to win in his last six starts and beaten in eighth place twice, then a ninth, in that spell.
    DATA: model 2.9% | style Held up (led 4% of runs) | runs in data 9 | last 3: 25 Jul Newcastle Flat 8f Standard To Slow 8/12; 10 Aug Ayr Flat 7.2f Good To Soft 8/12; 6 Nov Newcastle (AW) Flat 6f Standard 14/14 fig 30
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 30, 35 lb below field average; Recent figures 29 lb below its current mark (looks high in the weights); Official rating 59, 9 lb below field average; Last-run finishing speed -2.4% vs that field (faded); Poor recent finishing positions
- Judgment Call (hrs_24065300) | 8yo G | 132lb | OR 72 | draw 1 | jockey Alfie Redman(7) | trainer Linda Perratt (14d 1/6) | headgear - | last run 15 days | form 827160 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 60.00
    comment: Judgment Call has run over today's trip and going and is fit after 15 days, but he was unplaced last time out, and a sixth two starts back follows a winner three starts back.
    DATA: model 9.9% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 10 Mar Southwell Flat 6.1f Standard 1/11; 12 Mar Newcastle Flat 6f Standard 6/10; 17 Nov Southwell (AW) Flat 6f Standard 12/13 fig 53
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 53, 12 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights); Last-run finishing speed -3.5% vs that field (faded)

## 7:20 Newcastle (AW) | race_id rac_32306242306 | Make The Move To Midnite Handicap Stakes
Flat | Class 6 | 6f | going Standard | AW | 14 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - Uncle Sam is the only habitual front-runner and may be allowed an easy lead.
- Uncle Sam (hrs_412652982) | 4yo G | 133lb | OR 53 | draw 8 | jockey Callum Rodriguez | trainer Ray Craggs (14d 1/2) | headgear p | last run 11 days | form 263231 | MARKET 22.2% | 09:00 median 3.25 | Matchbook 4.30 | CHECK (skip line 3.09)
    comment: Won last time out and has finished in the first three in five of his last six, with a third two starts back, so he arrives fresh after 11 days and has run over today's trip and going before.
    DATA: model 13.4% | style Leader (led 23% of runs) | runs in data 6 | last 3: 25 Sep Newcastle Flat 6f Standard 2/12; 24 Oct Southwell (AW) Flat 6f Standard 3/11 fig 57; 21 Nov Newcastle (AW) Flat 5f Standard 1/14 fig 58
    DATA for: Best recent form figure 58, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions; Pace: may get an uncontested lead; Course: front-runners have won 1.3× their fair share at 6f here
- Lord Abama (hrs_27166524) | 7yo G | 136lb | OR 52 | draw 2 | jockey Jack Callan | trainer Michael Dods (14d 2/11) | headgear b | last run 9 days | form 734131 | MARKET 13.7% | 09:00 median 5.50 | Matchbook 6.80
    comment: Lord Abama arrives in cracking nick, a winner last time out, a third two starts back, and a winner three starts back, with just nine days since that last run and experience of both today's trip and going.
    DATA: model 12.2% | style Prominent (led 29% of runs) | runs in data 13 | last 3: 20 Oct Newcastle (AW) Flat 6f Standard 1/12 fig 51; 6 Nov Newcastle (AW) Flat 6f Standard 3/14 fig 55; 23 Nov Newcastle (AW) Flat 6f Standard 1/13 fig 58
    DATA for: Best recent form figure 58, 6 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 7, older than most of this field
- Spun To Gold (hrs_36836982) | 5yo G | 130lb | OR 50 | draw 9 | jockey Lauren Young(5) | trainer Jim Goldie (14d 1/19) | headgear - | last run 9 days | form 356034 | MARKET 13.2% | 09:00 median 6.00 | Matchbook 6.60
    comment: Spun To Gold is yet to win in his last six starts, though a fourth last time out and a third two starts back show he's competitive, and he's back quickly after nine days, with experience of today's trip and going.
    DATA: model 8.2% | style Held up (led 4% of runs) | runs in data 9 | last 3: 6 Nov Newcastle (AW) Flat 6f Standard 10/14 fig 48; 21 Nov Newcastle (AW) Flat 5f Standard 3/14 fig 56; 23 Nov Newcastle (AW) Flat 6f Standard 4/10 fig 51
    DATA for: Best recent form figure 56, 4 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Last-run finishing speed +2.6% vs that field (finished strongly)
- Teardrops (hrs_39962335) | 4yo G | 133lb | OR 53 | draw 3 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 3/49) | headgear b | last run 9 days | form 800033 | MARKET 9.2% | 09:00 median 8.90 | Matchbook 9.40
    comment: Teardrops arrives in fair heart after a third last time out, and another third two starts back, but he is winless in his last six and unplaced in three of those before that.
    DATA: model 5.2% | style Prominent (led 4% of runs) | runs in data 13 | last 3: 2 Oct Wolverhampton Flat 5.1f Standard 10/11; 7 Nov Southwell (AW) Flat 6f Standard 3/11 fig 50; 23 Nov Newcastle (AW) Flat 6f Standard 3/13 fig 54
    DATA for: Has won at this trip or further; Good recent finishing positions
- Reenie's Dream (hrs_51766792) | 4yo F | 133lb | OR 53 | draw 7 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/8) | headgear h | last run 9 days | form 884166 | MARKET 8.0% | 09:00 median 9.50 | Matchbook 11.50
    comment: Reenie's Dream is back quickly after nine days, with a win three starts back sandwiched by a pair of sixth-placed efforts since, and she has run over today's trip and going.
    DATA: model 12.4% | style Held up (led 8% of runs) | runs in data 9 | last 3: 25 Sep Newcastle Flat 6f Standard 1/12; 12 Oct Newcastle Flat 6f Standard 6/12; 23 Nov Newcastle (AW) Flat 6f Standard 6/13 fig 50
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Tickets (hrs_24065818) | 7yo G | 128lb | OR 48 | draw 11 | jockey Oisin Orr | trainer Patrick Neville (14d 0/1) | headgear t | last run 74 days | form 552426 | MARKET 7.9% | 09:00 median 9.50 | Matchbook 12.00
    comment: Tickets is yet to win in his last six, though a second two starts back and another second four starts back show he can get close, and he has run over today's trip and going.
    DATA: model 5.9% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 7 Aug Thirsk Flat 6f Good 4/9; 3 Sep Newcastle Flat 6f Standard 2/8; 19 Sep Newcastle Flat 6f Standard 6/10
    DATA for: Has won at this trip or further
    DATA against: Aged 7, older than most of this field
- Sedgemoor (hrs_34471864) | 5yo G | 129lb | OR 49 | draw 4 | jockey Ryan Sexton | trainer John Ryan (14d 0/1) | headgear b | last run 43 days | form 030969 | MARKET 5.7% | 09:00 median 10.00 | Matchbook 24.00
    comment: Sedgemoor is hard to fancy, having finished ninth last time out and ninth again three starts back, and he is winless in his last six with a third five starts back the only real bright spot.
    DATA: model 2.5% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 23 Jun Newbury Flat 7f Good To Firm 9/12; 17 Jul Newmarket Flat 7f Good To Firm 6/6; 20 Oct Newcastle (AW) Flat 6f Standard 9/12 fig 40
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 40, 12 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Queensmaite (hrs_51491559) | 4yo F | 132lb | OR 52 | draw 12 | jockey Lewis Edmunds | trainer Roy Bowring (14d 0/3) | headgear b | last run 11 days | form 7-8902 | MARKET 5.4% | 09:00 median 13.00 | Matchbook 19.50
    comment: Queensmaite is yet to win in her last five starts and the form before a second last time out reads seventh, eighth, ninth, then unplaced, which makes her hard to fancy.
    DATA: model 3.6% | style Held up (led 8% of runs) | runs in data 4 | last 3: 28 Apr Southwell Flat 6.1f Standard 9/10; 1 Aug Doncaster Flat 7f Good To Firm 11/11; 21 Nov Newcastle (AW) Flat 5f Standard 2/14 fig 58
    DATA for: Best recent form figure 58, 6 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped)
- Ottawa (hrs_46233789) | 4yo G | 134lb | OR 54 | draw 6 | jockey Billy Garritty | trainer Liam Bailey (14d 0/3) | headgear tp | last run 36 days | form 500453 | MARKET 4.4% | 09:00 median 19.00 | Matchbook 20.00
    DATA: model 6.3% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 8 Sep Catterick Flat 6f Good To Soft 4/9; 21 Sep Hamilton Flat 6f Soft 5/7; 27 Oct Catterick Flat 6f Soft 3/10 fig 53
- Stock Market (hrs_52897138) | 3yo G | 135lb | OR 55 | draw 1 | jockey Cieren Fallon | trainer Tony Carroll (14d 3/49) | headgear b | last run 48 days | form 533025 | MARKET 3.6% | 09:00 median 19.00 | Matchbook 29.00
    comment: Yet to win in his last six, Stock Market has still been in the frame in three of them, including a second two starts back, and has run over today's distance and going before.
    DATA: model 6.3% | style Midfield (led 29% of runs) | runs in data 11 | last 3: 7 Sep Windsor Flat 6.1f Good 12/13; 6 Oct Brighton Flat 6f Good To Firm 2/9; 15 Oct Brighton Flat 6f Good 5/9 fig 49
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Pivotal Terms (hrs_56127785) | 3yo F | 134lb | OR 54 | draw 13 | jockey Andrew Mullen | trainer Iain Jardine (14d 0/15) | headgear - | last run 11 days | form 047120 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 44.00
    comment: The risk is an unplaced run last time out, while carrying 134 lb from draw 13.
    DATA: model 10.5% | style Held up (led 4% of runs) | runs in data 14 | last 3: 17 Oct Southwell (AW) Flat 6f Standard 1/12 fig 55; 26 Oct Southwell (AW) Flat 5f Standard 2/9 fig 61; 21 Nov Newcastle (AW) Flat 5f Standard 13/14 fig 37
    DATA for: Best recent form figure 61, 9 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 15 runs, last 14 days
- Beach Partee (hrs_49141645) | 3yo G | 130lb | OR 50 | draw 5 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/24) | headgear v | last run 9 days | form 230449 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 75.00
    comment: Beach Partee was beaten into ninth last time out, nine days ago, but he has a fourth two starts back and another fourth three starts back, and has run over today's trip and going before.
    DATA: model 5.7% | style Prominent (led 23% of runs) | runs in data 20 | last 3: 26 Oct Southwell (AW) Flat 5f Standard 4/9 fig 53; 3 Nov Wolverhampton (AW) Flat 5f Standard 4/9 fig 49; 23 Nov Wolverhampton (AW) Flat 5f Standard 9/10 fig 35
- April Diamond (hrs_63586348) | 5yo M | 135lb | OR 55 | draw 10 | jockey Barry McHugh | trainer David Thompson (14d 0/5) | headgear - | last run 72 days | form 520617 | MARKET 1.5% | 09:00 median 34.00 | Matchbook 100.00
    comment: April Diamond was beaten into seventh last time and has been off for 72 days, which makes her hard to fancy, with a sixth three starts back adding to the inconsistency. In her favour, she won two starts back and has run over today's trip and going before, though 135 lb from stall 10 is a big ask.
    DATA: model 5.0% | style Held up (led 5% of runs) | runs in data 8 | last 3: 31 Jul Musselburgh Flat 7.1f Good 6/7; 19 Aug Carlisle Flat 6.9f Soft 1/10; 21 Sep Hamilton Flat 8.3f Soft 7/7
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -5.7% vs that field (faded)
- Penny Mountain (hrs_42195531) | 5yo M | 130lb | OR 50 | draw 14 | jockey Greg Fairley | trainer Gary Rutherford (14d 0/3) | headgear - | last run 9 days | form 335500 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 120.00
    comment: Fit after a nine-day turnaround and with experience of today's trip and going, Penny Mountain is without a win in her last six, and she has been unplaced in her last two outings.
    DATA: model 2.7% | style Held up (led 3% of runs) | runs in data 15 | last 3: 13 Jul Ayr Flat 7.2f Good To Firm 5/9; 6 Nov Newcastle (AW) Flat 6f Standard 13/14 fig 25; 23 Nov Newcastle (AW) Flat 8f Standard 12/14 fig 33
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 33, 19 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights)
