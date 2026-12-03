# Card review packet: Southwell (AW), 2026-12-03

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


## 4:30 Southwell (AW) | race_id rac_32306399203 | Midnite Built Different Handicap Stakes
Flat | Class 5 | 4f214y | going Standard | AW | 12 runners | rating band 0-75 | age 3yo+
DATA pace: Even - Two likely leaders (Tees Spirit, Castan). A fair, even gallop is most likely.
- South Shore (hrs_35321048) | 5yo G | 133lb | OR 73 | draw 8 | jockey Kieran Shoemark | trainer Robert Cowell (14d 1/8) | headgear - | last run 14 days | form 212957 | MARKET 16.3% | 09:00 median 5.00 | Matchbook 5.50 | CHECK (skip line 4.75)
    comment: South Shore has been out of sorts lately, a seventh last time out, a fifth two starts back and a ninth three starts back, though he did win five starts back and has run over today's trip and going.
    DATA: model 11.6% | style Prominent (led 3% of runs) | runs in data 14 | last 3: 16 Oct Haydock Flat 5f Heavy 9/14 fig 70; 7 Nov Southwell (AW) Flat 5f Standard 5/14 fig 75; 19 Nov Newcastle (AW) Flat 5f Standard 7/14 fig 68
    DATA for: Best recent form figure 75, 5 lb above field average; Has won at this trip or further
- Castan (hrs_29918210) | 6yo G | 132lb | OR 72 | draw 3 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/10) | headgear p | last run 16 days | form 638921 | MARKET 15.3% | 09:00 median 5.00 | Matchbook 6.20
    comment: Castan arrives fresh from a win last time out, with a second two starts back, and a run just 16 days ago keeps him fit. He has run over today's trip and on this going before, though carrying 132 lb from stall three is a small reservation.
    DATA: model 11.8% | style Leader (led 29% of runs) | runs in data 13 | last 3: 19 Sep Newcastle Flat 5f Standard 9/10; 16 Oct Redcar Flat 5f Good 2/10 fig 74; 17 Nov Southwell (AW) Flat 5f Standard 1/13 fig 74
    DATA for: Best recent form figure 74, 4 lb above field average; Has won at this trip or further; Good recent finishing positions; Course: front-runners have won 1.3× their fair share at 5f here
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Jax Edge (hrs_30850463) | 6yo M | 135lb | OR 75 | draw 1 | jockey Gina Mangan | trainer Christopher Mason (14d 0/2) | headgear - | last run 16 days | form 823672 | MARKET 12.2% | 09:00 median 7.00 | Matchbook 7.20
    DATA: model 7.8% | style Prominent (led 29% of runs) | runs in data 11 | last 3: 29 Sep Bath Flat 5f Good To Firm 6/12; 19 Oct Wolverhampton (AW) Flat 6f Standard 7/12 fig 72; 17 Nov Southwell (AW) Flat 5f Standard 2/13 fig 77
    DATA for: Best recent form figure 77, 7 lb above field average; Has won at this trip or further
- Blinky (hrs_41152986) | 4yo G | 135lb | OR 75 | draw 12 | jockey Cam Hardie | trainer Antony Brittain (14d 1/14) | headgear p | last run 14 days | form 004406 | MARKET 10.7% | 09:00 median 7.00 | Matchbook 9.00
    comment: The risk is a winless run in his last six, with a sixth last time out.
    DATA: model 8.9% | style Held up (led 4% of runs) | runs in data 7 | last 3: 5 Jul Southwell Flat 5f Standard 4/9; 31 Jul Wolverhampton Flat 6.1f Standard 10/10; 19 Nov Newcastle (AW) Flat 5f Standard 6/14 fig 73
    DATA against: Course: hold-up horses have won 0.6× their fair share at 5f here
- Tees Spirit (hrs_22372525) | 8yo G | 132lb | OR 72 | draw 4 | jockey Jack Garritty | trainer Adrian Nicholls (14d 0/1) | headgear - | last run 14 days | form 0-9003 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 10.00
    comment: Tees Spirit bounced back with a third last time out just 14 days ago, and he has run over today's trip and going before, but he is winless in his last five and was unplaced in three of the four runs before that.
    DATA: model 3.6% | style Leader (led 38% of runs) | runs in data 4 | last 3: 3 Oct Redcar Flat 5f Good 13/13; 7 Nov Southwell (AW) Flat 5f Standard 10/14 fig 62; 19 Nov Newcastle (AW) Flat 5f Standard 3/14 fig 72
    DATA for: Course: front-runners have won 1.3× their fair share at 5f here
- Got The Booty (hrs_56219429) | 3yo F | 130lb | OR 70 | draw 7 | jockey Joe Leavy | trainer Clive Cox (14d 2/7) | headgear p | last run 14 days | form 395224 | MARKET 7.3% | 09:00 median 10.00 | Matchbook 14.00
    comment: Got The Booty is yet to win in her last six, though a fourth last time out, after a second two starts back and another second three starts back, shows she's rarely far away.
    DATA: model 16.4% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 24 Sep Southwell Flat 5f Standard 2/7; 19 Oct Wolverhampton (AW) Flat 5f Standard 2/6 fig 66; 19 Nov Lingfield (AW) Flat 5f Standard 4/7 fig 65
    DATA for: Trainer 29% wins (2/7), last 14 days; Good recent finishing positions
    DATA against: Best recent form figure 66, 4 lb below field average
- Court Drive (hrs_40514313) | 5yo M | 133lb | OR 73 | draw 2 | jockey Clifford Lee | trainer Gay Kelleway (14d 0/7) | headgear v | last run 26 days | form 121168 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 14.00
    comment: Court Drive won three of her last six, but she has slipped to a sixth and then an eighth last time out, so the sharpness looks to have dipped.
    DATA: model 7.5% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 8 Oct Bath Flat 5.7f Good 1/10; 20 Oct Yarmouth Flat 5f Soft 6/8 fig 65; 7 Nov Southwell (AW) Flat 5f Standard 8/14 fig 68
    DATA for: Has won at this trip or further
- Popular Dream (hrs_33205193) | 6yo G | 120lb | OR 60 | draw 6 | jockey Joanna Mason | trainer Derek Shaw (14d 1/3) | headgear - | last run 42 days | form 894515 | MARKET 5.6% | 09:00 median 13.00 | Matchbook 18.50
    comment: Popular Dream was a fifth last time out, and a winner two starts back, but he has finished no better than fifth in four of his other five recent runs and returns after 42 days.
    DATA: model 8.1% | style Prominent (led 8% of runs) | runs in data 12 | last 3: 3 Oct Southwell Flat 5f Standard 5/10; 6 Oct Southwell Flat 5f Standard 1/11; 22 Oct Southwell (AW) Flat 5f Standard 5/11 fig 62
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Best recent form figure 62, 8 lb below field average; Official rating 60, 11 lb below field average
- Opal Storm (hrs_35895818) | 6yo M | 124lb | OR 64 | draw 5 | jockey Faye McManoman | trainer Brian Rothwell (14d 0/0) | headgear tp | last run 16 days | form 157184 | MARKET 5.3% | 09:00 median 12.00 | Matchbook 22.00
    comment: On the plus side, she has run over today's trip and going and is fit enough after 16 days.
    DATA: model 5.4% | style Held up (led 8% of runs) | runs in data 16 | last 3: 10 Oct Southwell Flat 5f Standard 1/7; 20 Oct Newcastle (AW) Flat 5f Standard 8/13 fig 58; 17 Nov Southwell (AW) Flat 5f Standard 4/13 fig 63
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 63, 7 lb below field average; Official rating 64, 7 lb below field average; Course: hold-up horses have won 0.6× their fair share at 5f here
- Alondra (hrs_39191166) | 4yo F | 134lb | OR 74 | draw 9 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/27) | headgear - | last run 40 days | form 584107 | MARKET 4.7% | 09:00 median 15.00 | Matchbook 23.00
    comment: The main risk is a modest recent run, a seventh last time out followed by an unplaced effort, with 40 days off and a yard struggling at 1/27.
    DATA: model 5.9% | style Held up (led 4% of runs) | runs in data 13 | last 3: 3 Jul Doncaster Flat 5f Good To Firm 1/8; 29 Sep Bath Flat 5f Good To Firm 12/12; 24 Oct Southwell (AW) Flat 5f Standard 7/12 fig 70
    DATA for: Has won at this trip or further
    DATA against: Course: hold-up horses have won 0.6× their fair share at 5f here
- Sam's Hope (hrs_28535885) | 6yo M | 133lb | OR 73 | draw 10 | jockey Cieren Fallon | trainer Martin Dunne (14d 1/6) | headgear t | last run 154 days | form 592796 | MARKET 4.7% | 09:00 median 15.00 | Matchbook 22.00
    comment: Sam's Hope is hard to fancy, having finished sixth last time out and winless in her last six, with a ninth and a seventh before that, and she returns after 154 days off. She has run over today's trip and going, and a second four starts back is the best of her recent form.
    DATA: model 3.8% | style Held up (led 3% of runs) | runs in data 8 | last 3: 30 Mar Wolverhampton Flat 5.1f Standard 7/8; 1 May Ascot Flat 5f Good To Firm 9/17; 2 Jul Nottingham Flat 5f Good To Firm 6/6
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions; Returns from a 154-day break; Course: hold-up horses have won 0.6× their fair share at 5f here
- Mattice (hrs_24686389) | 7yo G | 132lb | OR 72 | draw 11 | jockey Jason Hart | trainer Ruth Carr (14d 3/17) | headgear - | last run 402 days | form 33115- | MARKET 2.9% | 09:00 median 21.00 | Matchbook 44.00
    comment: Mattice won two starts back and three starts back, but was only fifth last time out and returns after 402 days off, so fitness is the big question.
    DATA: model 9.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 402-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 5:00 Southwell (AW) | race_id rac_32306401140 | All-Weather Championship Is Back Maiden Stakes (GBB Race)
Flat | Class 4 | 4f214y | going Standard | AW | 7 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Apricot (hrs_17394897114) | 2yo F | 128lb | OR - | draw 5 | jockey Clifford Lee | trainer T. J. Kent (14d 0/9) | headgear - | last run 29 days | form 2 | MARKET 34.7% | 09:00 median 2.63 | Matchbook 2.74
    DATA: model 8.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Nov Nottingham Flat 5f Soft 2/4 fig 52
    DATA against: Best recent form figure 52, 4 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.6× their fair share at 5f here
- Iris Olivia (hrs_63809620) | 2yo F | 128lb | OR 74 | draw 3 | jockey Rowan Scott | trainer Charlie Clover (14d 1/4) | headgear v | last run 12 days | form 723444 | MARKET 24.0% | 09:00 median 3.75 | Matchbook 3.90
    DATA: model 22.6% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 24 Sep Pontefract Flat 6f Good 4/8; 14 Oct Kempton (AW) Flat 7f Standard / Slow 4/10 fig 71; 21 Nov Lingfield (AW) Flat 5f Standard 4/10 fig 55
    DATA for: Best recent form figure 71, 15 lb above field average
- Casting Coach (hrs_17392696384) | 2yo F | 128lb | OR 71 | draw 2 | jockey Callum Rodriguez | trainer Ollie Sangster (14d 1/23) | headgear - | last run 10 days | form 3444 | MARKET 20.9% | 09:00 median 4.00 | Matchbook 4.80
    DATA: model 16.4% | style Held up (led 5% of runs) | runs in data 4 | last 3: 8 Oct Bath Flat 5f Good 4/7; 3 Nov Wolverhampton (AW) Flat 5f Standard 4/8 fig 66; 23 Nov Wolverhampton (AW) Flat 6f Standard 4/12 fig 69
    DATA for: Best recent form figure 69, 13 lb above field average
    DATA against: Pace: steady gallop likely, hard to come from off the pace; Course: hold-up horses have won 0.6× their fair share at 5f here
- Better Yet (hrs_65973439) | 2yo F | 128lb | OR 77 | draw 4 | jockey Tom Eaves | trainer Stephen Hanlon (14d 0/10) | headgear t (1st time) | last run 57 days | form 337 | MARKET 13.3% | 09:00 median 6.00 | Matchbook 7.80
    DATA: model 33.3% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 14 Aug Cork Flat 5f Good 3/16; 27 Aug Navan Flat 5f Good 3/8; 7 Oct Navan Flat 5.8f Yielding 7/21
    DATA for: Good recent finishing positions; First-time headgear
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Midnight Empress (hrs_17390803339) | 2yo F | 128lb | OR - | draw 1 | jockey Joanna Mason | trainer Kevin & Lauren Frost (14d 0/13) | headgear - | last run 30 days | form 95 | MARKET 3.6% | 09:00 median 23.00 | Matchbook 30.00
    DATA: model 3.9% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 17 Oct Southwell (AW) Flat 6f Standard 9/11 fig 49; 3 Nov Wolverhampton (AW) Flat 5f Standard 5/8 fig 63
    DATA for: Best recent form figure 63, 7 lb above field average
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Go For It (hrs_17393788405) | 2yo G | 133lb | OR - | draw 7 | jockey Seamus Cronin(3) | trainer J. S. Moore (14d 0/13) | headgear - | last run 15 days | form 7 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 75.00
    DATA: model 9.8% | style Unknown | runs in data 1 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 7/12 fig 36
    DATA against: Best recent form figure 36, 20 lb below field average; Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Dubai Jimmy (hrs_17395521871) | 2yo C | 133lb | OR - | draw 6 | jockey Christian Howarth(3) | trainer James Owen (14d 7/47) | headgear - | last run 16 days | form 6 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 95.00
    DATA: model 5.1% | style Unknown | runs in data 1 | last 3: 17 Nov Southwell (AW) Flat 6f Standard 6/6 fig 45
    DATA against: Best recent form figure 45, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 5:30 Southwell (AW) | race_id rac_32306403077 | Midnite Ain't Your Grandad's Bookie Handicap Stakes
Flat | Class 5 | 1m3f23y | going Standard | AW | 10 runners | rating band 0-70 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Brave Leader (hrs_57255660) | 3yo G | 133lb | OR 66 | draw 3 | jockey Cieren Fallon | trainer James Owen (14d 7/47) | headgear p | last run 12 days | form 469312 | MARKET 37.4% | 09:00 median 2.25 | Matchbook 2.42
    comment: Brave Leader arrives in good heart, second last time out and a winner two starts back, with just 12 days since that run and experience of today's trip and going.
    DATA: model 26.3% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 8 Sep Goodwood Flat 9.9f Soft 3/10; 26 Oct Kempton (AW) Flat 11f Standard / Slow 1/10 fig 65; 21 Nov Lingfield (AW) Flat 12f Standard 2/12 fig 66
    DATA for: Best recent form figure 66, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
- Golspie (hrs_35123662) | 6yo G | 136lb | OR 66 | draw 6 | jockey Dylan Hogan | trainer Patrick Morris (14d 1/18) | headgear p | last run 10 days | form 314212 | MARKET 17.5% | 09:00 median 5.00 | Matchbook 5.20
    comment: Golspie arrives in cracking form, runner-up last time out, a winner two starts back, and fresh from a quick 10-day turnaround, having already run over today's trip and going.
    DATA: model 26.8% | style Midfield (led 3% of runs) | runs in data 21 | last 3: 22 Oct Southwell (AW) Flat 11f Standard 2/11 fig 60; 30 Oct Newcastle (AW) Flat 10f Standard 1/14 fig 65; 23 Nov Newcastle (AW) Flat 10f Standard 2/11 fig 67
    DATA for: Best recent form figure 67, 13 lb above field average; Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Tortured Soul (hrs_36738604) | 6yo G | 135lb | OR 65 | draw 7 | jockey Clifford Lee | trainer Tony Carroll (14d 3/56) | headgear - | last run 12 days | form 409794 | MARKET 13.9% | 09:00 median 6.00 | Matchbook 6.80
    comment: The risk is a yard cold at 3/56, and he is yet to score in his last six.
    DATA: model 3.8% | style Midfield (led 5% of runs) | runs in data 14 | last 3: 5 Oct Wolverhampton Flat 9.5f Standard 7/10; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 9/9 fig 49; 21 Nov Lingfield (AW) Flat 12f Standard 4/12 fig 65
    DATA for: Best recent form figure 65, 11 lb above field average; Has won at this trip or further
- Pappa Louis (hrs_41304746) | 4yo G | 137lb | OR 67 | draw 9 | jockey Rob Hornby | trainer Mark Loughnane (14d 2/25) | headgear - | last run 15 days | form 222-49 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 14.50
    comment: Pappa Louis was runner-up in three of his last five starts, including a second five starts back, and a fourth two starts back, and has run over today's trip and going, so last-time-out ninth looks forgivable after 15 days off.
    DATA: model 8.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 29 Oct Southwell (AW) Flat 11f Standard 4/10 fig 63; 18 Nov Kempton (AW) Flat 12f Standard / Slow 9/13 fig 62
    DATA for: Best recent form figure 63, 9 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Ganodin (hrs_62296780) | 3yo G | 137lb | OR 70 | draw 10 | jockey Edward Greatrex | trainer Ian Williams (14d 2/40) | headgear - | last run 42 days | form 131909 | MARKET 6.5% | 09:00 median 12.50 | Matchbook 15.50
    comment: Ganodin has finished ninth, unplaced and ninth in his last three outings after a win four starts back, and this gelding returns from 42 days off with a yard going 2/40 lately.
    DATA: model 2.7% | style Unknown | runs in data 3 | last 3: 12 Sep Chester Flat 7.6f Soft 9/9; 10 Oct York Flat 7.9f Soft 18/20; 22 Oct Newmarket Flat 10f Soft 9/9 fig 31
    DATA for: Official rating 70, 7 lb above field average
    DATA against: Best recent form figure 31, 23 lb below field average; Recent figures 39 lb below its current mark (looks high in the weights); Last-run finishing speed -6.3% vs that field (faded); Poor recent finishing positions
- Chesneys Charm (hrs_42226226) | 4yo G | 131lb | OR 61 | draw 1 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 0/12) | headgear - | last run 13 days | form 734542 | MARKET 6.1% | 09:00 median 11.00 | Matchbook 19.50
    comment: Chesneys Charm arrives fit after 13 days, with a second last time out and a third five starts back, and has run over today's trip and going before.
    DATA: model 10.7% | style Held up (led 4% of runs) | runs in data 11 | last 3: 15 Oct Southwell (AW) Flat 11f Standard 5/7 fig 56; 20 Oct Newcastle (AW) Flat 8f Standard 4/12 fig 62; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 2/12 fig 61
    DATA for: Best recent form figure 62, 8 lb above field average
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Bondi (hrs_43637069) | 4yo G | 136lb | OR 66 | draw 5 | jockey Zak Wheatley | trainer Declan Carroll (14d 0/4) | headgear - | last run 54 days | form 86-787 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 21.00
    comment: Bondi is winless in his last five, finishing seventh last time out, with a string of sixth-to-eighth placings behind that, and he returns after 54 days off.
    DATA: model 5.8% | style Held up (led 5% of runs) | runs in data 3 | last 3: 16 Aug Southwell Flat 12.1f Standard 7/12; 26 Sep Southwell Flat 12.1f Standard 8/8; 10 Oct Southwell Flat 12.1f Standard 7/11
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Letmeseethecolts (hrs_35796691) | 5yo M | 126lb | OR 56 | draw 2 | jockey Shay Farmer(5) | trainer Brian Ellison (14d 0/9) | headgear p | last run 30 days | form 215-77 | MARKET 3.3% | 09:00 median 23.00 | Matchbook 34.00
    comment: Letmeseethecolts has finished seventh in each of her last two outings, and a fifth three starts back leaves her on a slide since that win four starts back.
    DATA: model 3.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 25 Aug Stratford Hurdle 18.7f Good To Firm 3/8; 4 Oct Uttoxeter Hurdle 23.3f Good 4/4; 3 Nov Sedgefield Hurdle 20f Good 3/5 fig 83
    DATA for: Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 56, 7 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Last-run finishing speed -2.9% vs that field (faded)
- Meet Me In Meraki (hrs_36386861) | 5yo G | 136lb | OR 66 | draw 8 | jockey Tom Eaves | trainer David Evans (14d 0/14) | headgear - | last run 55 days | form 252117 | MARKET 2.9% | 09:00 median 19.00 | Matchbook 55.00
    DATA: model 11.5% | style Unknown | runs in data 12 | last 3: 11 Sep Chester Flat 10.3f Good To Soft 1/11; 24 Sep Southwell Flat 11.1f Standard 1/7; 9 Oct Kempton Flat 12f Standard To Slow 7/7
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 14 runs, last 14 days
- Paraone (hrs_17390220302) | 3yo F | 118lb | OR 44 | draw 4 | jockey Kieran O'Neill | trainer Heather Main (14d 0/6) | headgear - | last run 45 days | form 9759 | MARKET 1.0% | 09:00 median 51.00 | Matchbook 200.00
    comment: Paraone is hard to fancy, having finished ninth last time out and a fifth two starts back, and she is winless in her last four after a 45-day break.
    DATA: model 0.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 14 Sep Windsor Flat 11.4f Good To Soft 7/7; 27 Sep Epsom Downs Flat 10.1f Good 5/6; 19 Oct Bath Flat 17f Good To Soft 9/11 fig 27
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 27, 27 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Official rating 44, 19 lb below field average; Pace: steady gallop likely, hard to come from off the pace

## 6:00 Southwell (AW) | race_id rac_32306405014 | AWC Finals Day At Newcastle 26th March EBF Novice Stakes (GBB/GBBPlus Race)
Flat | Class 3 | 1m13y | going Standard | AW | 11 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 5 of 11 runners.
- Jaweell (hrs_17394914845) | 2yo C | 133lb | OR - | draw 6 | jockey Callum Rodriguez | trainer Owen Burrows (14d 2/8) | headgear - | last run - days | form - | MARKET 30.0% | 09:00 median 2.88 | Matchbook 2.98
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Balmain (hrs_17396212337) | 2yo C | 133lb | OR - | draw 8 | jockey Connor Planas | trainer Charlie Appleby (14d 6/12) | headgear - | last run - days | form - | MARKET 28.4% | 09:00 median 2.88 | Matchbook 3.30
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 50% wins (6/12), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Seddeeg (hrs_17394429850) | 2yo C | 133lb | OR - | draw 11 | jockey Oisin Orr | trainer Edward Bethell (14d 1/15) | headgear - | last run 26 days | form 6 | MARKET 17.3% | 09:00 median 4.50 | Matchbook 5.60
    DATA: model 23.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 7 Nov Southwell (AW) Flat 8f Standard 6/14 fig 60
    DATA for: Best recent form figure 60, 21 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- El Meqdam (hrs_17396410507) | 2yo C | 133lb | OR - | draw 10 | jockey Clifford Lee | trainer Owen Burrows (14d 2/8) | headgear - | last run - days | form - | MARKET 11.3% | 09:00 median 7.50 | Matchbook 8.00
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Noble Mariner (hrs_17394179530) | 2yo C | 133lb | OR - | draw 1 | jockey Cieren Fallon | trainer William Haggas (14d 4/25) | headgear - | last run - days | form - | MARKET 5.7% | 09:00 median 12.00 | Matchbook 20.00
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Consortium (hrs_17394624891) | 2yo C | 133lb | OR - | draw 5 | jockey Rob Hornby | trainer Andrew Balding (14d 5/32) | headgear p (1st time) | last run 35 days | form 9 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 32.00
    DATA: model 12.6% | style Unknown | runs in data 1 | last 3: 29 Oct Bath Flat 8f Soft 9/10 fig 29
    DATA for: First-time headgear
    DATA against: Best recent form figure 29, 10 lb below field average; Last-run finishing speed -6.3% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Simply George (hrs_17395458248) | 2yo C | 133lb | OR - | draw 4 | jockey Kieran Shoemark | trainer Marco Botti (14d 3/13) | headgear - | last run 17 days | form 9 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 80.00
    DATA: model 7.5% | style Unknown | runs in data 1 | last 3: 16 Nov Wolverhampton (AW) Flat 8.5f Standard 9/9 fig 43
    DATA for: Best recent form figure 43, 4 lb above field average; Trainer 23% wins (3/13), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Steel Nation (hrs_17394310948) | 2yo C | 133lb | OR - | draw 2 | jockey Megan Smith(7) | trainer George Boughey (14d 6/26) | headgear - | last run 17 days | form 87 | MARKET 0.8% | 09:00 median 91.00 | Matchbook 290.00
    DATA: model 10.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 8/10 fig 44; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 7/9 fig 38
    DATA for: Best recent form figure 44, 5 lb above field average; Trainer 23% wins (6/26), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Saxon Law (hrs_17394309905) | 2yo C | 133lb | OR - | draw 3 | jockey Mark Winn | trainer David O'Meara (14d 3/12) | headgear - | last run 8 days | form 00 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 280.00
    DATA: model 9.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 24 Oct Southwell (AW) Flat 8f Standard 10/10 fig 37; 25 Nov Newcastle (AW) Flat 8f Standard 12/12 fig 36
    DATA for: Trainer 25% wins (3/12), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Penselwood (hrs_17392682825) | 2yo G | 133lb | OR - | draw 7 | jockey Rhys Clutterbuck | trainer Sir Mark Prescott Bt (14d 0/4) | headgear - | last run 17 days | form 798 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 280.00
    DATA: model 4.1% | style Held up (led 4% of runs) | runs in data 3 | last 3: 3 Oct Southwell Flat 7.1f Standard 7/10; 12 Oct Kempton Flat 7f Standard To Slow 9/11; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 8/9 fig 34
    DATA against: Best recent form figure 34, 5 lb below field average; Last-run finishing speed -2.1% vs that field (faded); Poor recent finishing positions
- Port Eleonora (hrs_17391597062) | 2yo F | 128lb | OR - | draw 9 | jockey George Wood | trainer Jennie Candlish (14d 9/26) | headgear - | last run 17 days | form 09 | MARKET 0.5% | 09:00 median 138.50 | Matchbook 460.00
    DATA: model 3.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 Oct Southwell Flat 7.1f Standard 13/13; 16 Nov Wolverhampton (AW) Flat 8.5f Standard 9/9 fig 25
    DATA for: Trainer 35% wins (9/26), last 14 days
    DATA against: Best recent form figure 25, 14 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 6:30 Southwell (AW) | race_id rac_32306771107 | AWC Season 14 Has Begun Handicap Stakes (Div I)
Flat | Class 6 | 1m13y | going Standard | AW | 10 runners | rating band 0-60 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Mythical Isle (hrs_45095134) | 4yo G | 132lb | OR 52 | draw 2 | jockey Rhys Elliott(5) | trainer Patrick Morris (14d 1/18) | headgear - | last run 3 days | form 562321 | MARKET 28.1% | 09:00 median 3.00 | Matchbook 3.40 | CHECK (skip line 2.85)
    comment: He has run over today's trip and going, and carries 132 lb from draw two.
    DATA: model 17.0% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 3/11 fig 50; 31 Oct Southwell (AW) Flat 8f Standard 2/14 fig 58; 30 Nov Wolverhampton (AW) Flat 8.5f Standard 1/12 fig 55
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Titainium (hrs_41130194) | 5yo G | 135lb | OR 60 | draw 8 | jockey Oliver Stammers | trainer Grant Tuer (14d 0/7) | headgear - | last run 12 days | form 769429 | MARKET 19.4% | 09:00 median 4.50 | Matchbook 4.60
    comment: The risk is a ninth last time out, and he's yet to win in his last six starts.
    DATA: model 23.2% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 20 Oct Newcastle (AW) Flat 8f Standard 4/12 fig 58; 7 Nov Southwell (AW) Flat 8f Standard 2/11 fig 62; 21 Nov Newcastle (AW) Flat 8f Standard 9/13 fig 53
    DATA for: Best recent form figure 62, 6 lb above field average
- Imola (hrs_36779883) | 5yo M | 134lb | OR 59 | draw 1 | jockey Callum Rodriguez | trainer Joey Ramsden (14d 0/8) | headgear v | last run 10 days | form 004762 | MARKET 15.3% | 09:00 median 5.50 | Matchbook 6.20
    comment: The risk is a winless record in her last six, with a sixth and a seventh before that improved run.
    DATA: model 12.7% | style Held up (led 3% of runs) | runs in data 15 | last 3: 22 Oct Southwell (AW) Flat 8f Standard 7/10 fig 53; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 6/12 fig 57; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 2/12 fig 68
    DATA for: Best recent form figure 68, 12 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Concert Party (hrs_39961733) | 4yo F | 130lb | OR 55 | draw 7 | jockey Clifford Lee | trainer Hugo Palmer (14d 1/8) | headgear t | last run 92 days | form -95090 | MARKET 10.1% | 09:00 median 7.50 | Matchbook 11.00
    comment: Winless in her last five, Concert Party was unplaced last time out and a ninth two starts back, and returns after 92 days off.
    DATA: model 2.7% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 5 Aug Sligo Flat 10.5f Yielding 13/14; 18 Aug Roscommon Flat 10.4f Good To Yielding 9/10; 2 Sep Navan Flat 8.1f Good 15/16
    DATA against: Poor recent finishing positions; Returns from a 92-day break
- Burford Beauty (hrs_54525485) | 4yo F | 133lb | OR 58 | draw 9 | jockey Cieren Fallon | trainer Charlie Clover (14d 1/4) | headgear t | last run 26 days | form 308138 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 14.00
    comment: Burford Beauty was a winner three starts back and a third two starts back, but she was eighth last time out, and she returns after 26 days having run over today's trip and going before.
    DATA: model 20.4% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 6 Oct Brighton Flat 7f Good To Firm 1/10; 19 Oct Southwell (AW) Flat 7f Standard 3/9 fig 58; 7 Nov Southwell (AW) Flat 8f Standard 8/11 fig 48
    DATA for: Good recent finishing positions
- King of Charm (hrs_37275420) | 5yo G | 131lb | OR 56 | draw 10 | jockey Alice Bond(5) | trainer Martin Dunne (14d 1/6) | headgear - | last run 26 days | form 178099 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 19.50
    comment: King of Charm has been well beaten lately, a ninth last time out and another ninth two starts back, though he did win six starts back and has run over today's trip and going before.
    DATA: model 3.3% | style Held up (led 5% of runs) | runs in data 9 | last 3: 9 Oct Kempton Flat 8f Standard To Slow 10/10; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 9/10 fig 49; 7 Nov Southwell (AW) Flat 8f Standard 9/11 fig 47
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 49, 7 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Relevant Range (hrs_29816171) | 7yo G | 134lb | OR 59 | draw 6 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 0/12) | headgear - | last run 47 days | form 140959 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 20.00
    DATA: model 4.7% | style Midfield (led 8% of runs) | runs in data 19 | last 3: 5 Sep Newcastle Flat 8f Standard 9/9; 2 Oct Newcastle Flat 8f Standard 5/6; 17 Oct Southwell (AW) Flat 8f Standard 9/11 fig 50
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 50, 6 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Trainer 0 wins from 12 runs, last 14 days
- King of York (hrs_24665193) | 7yo G | 135lb | OR 60 | draw 5 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/27) | headgear b | last run 47 days | form 508967 | MARKET 4.2% | 09:00 median 17.00 | Matchbook 28.00
    comment: King of York is winless in his last six, with a seventh last time out and a sixth two starts back, but he has run over today's trip and on this going before.
    DATA: model 5.2% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 24 Sep Southwell Flat 7.1f Standard 9/9; 8 Oct Southwell Flat 8.1f Standard 6/12; 17 Oct Southwell (AW) Flat 7f Standard 7/9 fig 54
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Oscar's Sister (hrs_29228647) | 6yo M | 125lb | OR 50 | draw 3 | jockey Rob Hornby | trainer Julie Camacho (14d 1/16) | headgear h | last run 40 days | form -84866 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 40.00
    comment: Oscar's Sister is winless in her last five, finishing sixth on her last two outings and no better than a fourth four starts back, so she is hard to fancy after a 40-day break.
    DATA: model 5.1% | style Held up (led 5% of runs) | runs in data 5 | last 3: 20 Jun Redcar Flat 8f Good 8/12; 18 Jul Doncaster Flat 8f Good To Firm 6/11; 24 Oct Southwell (AW) Flat 8f Standard 6/13 fig 49
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 49, 7 lb below field average; Official rating 50, 6 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Al Suil Eile (hrs_15876840) | 10yo G | 123lb | OR 48 | draw 4 | jockey Taryn Langley(5) | trainer Derek Shaw (14d 1/3) | headgear p | last run 35 days | form -64505 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 44.00
    comment: Winless in his last five, Al Suil Eile was fifth last time out 35 days ago and has finished no better than a fourth in that spell, so he is hard to fancy.
    DATA: model 5.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 24 Sep Southwell Flat 8.1f Standard 5/13; 24 Oct Southwell (AW) Flat 8f Standard 11/13 fig 37; 29 Oct Southwell (AW) Flat 7f Standard 5/12 fig 59
    DATA for: Recent figures 11 lb above its current mark (looks well handicapped); Carries 8 lb less than average
    DATA against: Official rating 48, 8 lb below field average; Aged 10, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 7:00 Southwell (AW) | race_id rac_32306406951 | AWC Season 14 Has Begun Handicap Stakes (Div II)
Flat | Class 6 | 1m13y | going Standard | AW | 10 runners | rating band 0-60 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Under The Sun (hrs_35767599) | 5yo G | 134lb | OR 59 | draw 9 | jockey Kieran Shoemark | trainer James Owen (14d 7/47) | headgear t | last run 6 days | form 143555 | MARKET 26.9% | 09:00 median 3.00 | Matchbook 3.65 | CHECK (skip line 2.85)
    comment: Under The Sun has finished fifth in each of his last three starts, and a win six starts back is the best of his recent form, but he's back quickly after six days and has run over today's trip and going before.
    DATA: model 15.9% | style Held up (led 4% of runs) | runs in data 8 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 5/11 fig 58; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 5/9 fig 56; 27 Nov Southwell (AW) Flat 8f Standard 5/13 fig 58
    DATA for: Best recent form figure 58, 7 lb above field average; Last-run finishing speed +2.5% vs that field (finished strongly); Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Have You A Minute (hrs_32076037) | 6yo G | 125lb | OR 50 | draw 7 | jockey Clifford Lee | trainer Tom Tate (14d 0/1) | headgear - | last run 35 days | form -92349 | MARKET 12.0% | 09:00 median 7.00 | Matchbook 8.00
    comment: Winless in his last five and beaten into ninth last time out, Have You A Minute is hard to fancy, though a third and a fourth earlier in that run show he can get involved.
    DATA: model 6.9% | style Held up (led 4% of runs) | runs in data 5 | last 3: 15 Sep Wolverhampton Flat 9.5f Standard 3/12; 8 Oct Southwell Flat 8.1f Standard 4/12; 29 Oct Southwell (AW) Flat 8f Standard 9/13 fig 44
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 44, 7 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 50, 6 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Keats House (hrs_43508556) | 4yo G | 133lb | OR 58 | draw 1 | jockey Joanna Mason | trainer Michael & David Easterby (14d 2/13) | headgear b | last run 26 days | form 554223 | MARKET 11.3% | 09:00 median 7.50 | Matchbook 8.40
    comment: Keats House comes here in solid shape, third last time out after two seconds in the runs before, and he has run over today's trip and going.
    DATA: model 15.5% | style Midfield (led 29% of runs) | runs in data 9 | last 3: 17 Sep Ayr Flat 8f Soft 2/12; 8 Oct Ayr Flat 8f Heavy 2/13; 7 Nov Southwell (AW) Flat 8f Standard 3/11 fig 57
    DATA for: Best recent form figure 57, 6 lb above field average; Good recent finishing positions
- Fools Rush In (hrs_20977691) | 8yo G | 134lb | OR 59 | draw 3 | jockey James Sullivan | trainer Ruth Carr (14d 3/17) | headgear tv | last run 6 days | form 023094 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.80
    comment: The risk is that he's yet to win in recent form and carries 134 lb.
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 13 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 10/10 fig 45; 7 Nov Southwell (AW) Flat 7f Standard 9/12 fig 52; 27 Nov Southwell (AW) Flat 8f Standard 4/13 fig 59
    DATA for: Best recent form figure 59, 8 lb above field average; Last-run finishing speed +2.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Typeface (hrs_50590337) | 4yo G | 131lb | OR 56 | draw 4 | jockey Edward Greatrex | trainer Ian Williams (14d 2/40) | headgear tp | last run 2 days | form 343210 | MARKET 10.6% | 09:00 median 8.00 | Matchbook 9.00
    comment: Typeface was unplaced last time out just two days ago, having won two starts back, and a quick turnaround with a stable cold at 2/40 makes him hard to fancy.
    DATA: model 13.9% | style Held up (led 4% of runs) | runs in data 9 | last 3: 2 Oct Newcastle Flat 10.2f Standard 2/9; 23 Oct Wolverhampton (AW) Flat 8.5f Standard 1/11 fig 55; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 12/12 fig 27
    DATA for: Best recent form figure 55, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Soames Forsyte (hrs_29748929) | 7yo G | 132lb | OR 57 | draw 5 | jockey Dylan Hogan | trainer Michael Herrington (14d 3/4) | headgear b | last run 47 days | form 659736 | MARKET 9.4% | 09:00 median 9.00 | Matchbook 10.00
    comment: Soames Forsyte is yet to win in his last six starts, though a third two starts back shows some ability, and he has run over today's trip and going. Sixth last time out and 47 days off leave him with questions, while 132 lb from stall five is no gift.
    DATA: model 9.9% | style Held up (led 4% of runs) | runs in data 13 | last 3: 17 Sep Southwell Flat 8.1f Standard 7/12; 24 Sep Southwell Flat 8.1f Standard 3/13; 17 Oct Southwell (AW) Flat 8f Standard 6/11 fig 55
    DATA for: Best recent form figure 55, 4 lb above field average; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Wilde And Dandy (hrs_30425899) | 6yo G | 133lb | OR 58 | draw 6 | jockey Jason Hart | trainer Ivan Furtado (14d 0/12) | headgear - | last run 124 days | form 6-9372 | MARKET 7.9% | 09:00 median 10.00 | Matchbook 12.50
    comment: The main risk is a 124-day absence, so fitness is a question, and he is yet to win in his last five.
    DATA: model 11.2% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 2 Jul Yarmouth Flat 7f Good To Firm 3/9; 18 Jul Doncaster Flat 7f Good To Firm 7/8; 1 Aug Doncaster Flat 7f Good To Firm 2/10
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Returns from a 124-day break
- Oilisa (hrs_46667971) | 4yo F | 128lb | OR 53 | draw 8 | jockey Rhys Elliott(5) | trainer Mr Mark Walford (14d 1/16) | headgear - | last run 10 days | form -00526 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 19.50
    comment: On the plus side, she has run over today's trip and going and is back quickly after ten days, from draw 8.
    DATA: model 10.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 30 May Beverley Flat 8.5f Good To Firm 5/11; 9 Sep Redcar Flat 8f Good 2/19; 23 Nov Newcastle (AW) Flat 8f Standard 6/14 fig 47
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Symphony of Joy (hrs_55273141) | 4yo G | 135lb | OR 60 | draw 2 | jockey Joe Leavy | trainer Kevin & Lauren Frost (14d 0/13) | headgear t | last run 10 days | form 634389 | MARKET 3.9% | 09:00 median 19.00 | Matchbook 29.00
    comment: The main risk is a ninth last time out, with an eighth before it, so he needs to bounce back.
    DATA: model 8.7% | style Prominent (led 38% of runs) | runs in data 8 | last 3: 30 Aug Yarmouth Flat 8f Good To Soft 3/5; 27 Oct Wolverhampton (AW) Flat 8.5f Standard 8/10 fig 51; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 9/12 fig 48
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Trainer 0 wins from 13 runs, last 14 days
- Phidias Ovation (hrs_57654121) | 4yo G | 121lb | OR 45 | draw 10 | jockey Jack Dace(5) | trainer David Flood (14d 0/7) | headgear t (1st time) | last run 1 days | form 070007 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    comment: Carrying 121 lb from stall 10, he looks a midfield type.
    DATA: model 1.2% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 18 Aug Roscommon Flat 10.4f Good To Yielding 10/10; 27 Aug Navan Flat 14f Good 22/22; 2 Dec Southwell (AW) Flat 7f Standard 7/11 fig 32
    DATA for: Carries 10 lb less than average; First-time headgear
    DATA against: Best recent form figure 32, 19 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Official rating 45, 10 lb below field average; Poor recent finishing positions

## 7:30 Southwell (AW) | race_id rac_32306408888 | AW Trials Day - Lingfield 2nd Jan 2027 Novice Stakes (GBB Race)
Flat | Class 4 | 7f14y | going Standard | AW | 6 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Noozhaa (hrs_17391768114) | 3yo F | 133lb | OR - | draw 2 | jockey Robbie Downey | trainer Roger Varian (14d 3/8) | headgear p (1st time) | last run 62 days | form 21 | MARKET 59.2% | 09:00 median 1.57 | Matchbook 1.59
    DATA: model 30.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 9 Sep Kempton Flat 7f Standard To Slow 2/7; 2 Oct Newcastle Flat 8f Standard 1/6
    DATA for: Trainer 38% wins (3/8), last 14 days; Has won at this trip or further; Good recent finishing positions; First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- El Presidente (hrs_65451645) | 3yo G | 131lb | OR - | draw 6 | jockey Rhys Clutterbuck | trainer Jamie Moore & Josh Moore (14d 6/36) | headgear - | last run 55 days | form 42 | MARKET 30.7% | 09:00 median 2.88 | Matchbook 3.20
    DATA: model 30.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 8 Jun Windsor Flat 8.1f Good To Soft 4/11; 9 Oct Kempton Flat 8f Standard To Slow 2/10
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Ardangel (hrs_17392550364) | 3yo F | 126lb | OR - | draw 1 | jockey Kieran Shoemark | trainer Ed Walker (14d 3/27) | headgear - | last run 54 days | form 3 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 29.00
    DATA: model 12.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 10 Oct Southwell Flat 7.1f Standard 3/7
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Veronique (hrs_66368470) | 3yo F | 126lb | OR - | draw 3 | jockey Rob Hornby | trainer Andrew Balding (14d 5/32) | headgear - | last run 14 days | form 78 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 75.00
    DATA: model 8.4% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 11 Jul Chester Flat 7f Good 7/7; 19 Nov Newcastle (AW) Flat 7f Standard 8/11 fig 47
    DATA against: Last-run finishing speed -2.3% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Savernake (hrs_17392475268) | 3yo G | 131lb | OR 65 | draw 4 | jockey Cam Hardie | trainer Antony Brittain (14d 1/14) | headgear hp (1st time) | last run 14 days | form 460 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 140.00
    DATA: model 13.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 19 Sep Newcastle Flat 7.1f Standard 4/6; 30 Oct Newcastle (AW) Flat 7f Standard 6/9 fig 46; 19 Nov Newcastle (AW) Flat 7f Standard 10/11 fig 47
    DATA for: First-time headgear
- Annie Sioux (hrs_7000000042) | 3yo F | 126lb | OR - | draw 5 | jockey Cieren Fallon | trainer Henrietta C Knight (14d 1/13) | headgear - | last run 113 days | form 7 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    DATA: model 5.1% | style Unknown | runs in data 1 | last 3: 12 Aug Salisbury Flat 6f Good To Firm 7/7
    DATA against: Returns from a 113-day break; Lightly raced: 1 run in our data, so the model has little to go on

## 8:00 Southwell (AW) | race_id rac_32306410825 | Midnite:Built For 2026 Not 2006 Handicap Stakes
Flat | Class 6 | 6f16y | going Standard | AW | 14 runners | rating band 0-60 | age 3yo
DATA pace: Strong pace - 4 habitual front-runners (Orange Emperor, Cosmic Clarets, March of Time, My Mate Mackley). A contested lead should set things up for horses coming from behind.
- Orange Emperor (hrs_50433558) | 3yo G | 135lb | OR 60 | draw 12 | jockey Kieran Shoemark | trainer Marco Botti (14d 3/13) | headgear - | last run 9 days | form 523532 | MARKET 22.9% | 09:00 median 3.50 | Matchbook 3.85 | CHECK (skip line 3.32)
    comment: The one concern is that he is yet to win in his last six starts, and he carries 135 lb from stall 12.
    DATA: model 15.1% | style Leader (led 29% of runs) | runs in data 12 | last 3: 2 Nov Chelmsford (AW) Flat 7f Standard 5/13 fig 66; 19 Nov Lingfield (AW) Flat 7f Standard 3/13 fig 61; 24 Nov Lingfield (AW) Flat 7f Standard 2/13 fig 62
    DATA for: Best recent form figure 66, 14 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Trainer 23% wins (3/13), last 14 days; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Head For Freedom (hrs_52710343) | 3yo G | 132lb | OR 57 | draw 4 | jockey Joanna Mason | trainer Michael Appleby (14d 4/27) | headgear - | last run 38 days | form 458822 | MARKET 21.0% | 09:00 median 4.00 | Matchbook 4.10
    DATA: model 10.5% | style Held up (led 3% of runs) | runs in data 8 | last 3: 9 Sep Redcar Flat 7f Good 8/15; 8 Oct Ayr Flat 7.2f Heavy 2/10; 26 Oct Redcar Flat 7f Heavy 2/12 fig 63
    DATA for: Best recent form figure 63, 11 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions; Pace: a contested lead should suit its hold-up style
- My Mate Mackley (hrs_58843904) | 3yo G | 129lb | OR 54 | draw 7 | jockey Taryn Langley(5) | trainer Adam Kirby (14d 1/15) | headgear /es (1st time) | last run 13 days | form 441166 | MARKET 9.4% | 09:00 median 8.00 | Matchbook 10.00
    comment: He has run over today's trip and going and is fit after 13 days, though 129 lb is no help.
    DATA: model 8.7% | style Leader (led 23% of runs) | runs in data 17 | last 3: 6 Oct Brighton Flat 6f Good To Firm 1/9; 27 Oct Catterick Flat 6f Soft 6/10 fig 53; 20 Nov Wolverhampton (AW) Flat 6f Standard 6/13 fig 53
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Pace: likely to be taken on for the lead
- Sprinting Speed (hrs_55061937) | 3yo G | 128lb | OR 53 | draw 3 | jockey Jason Hart | trainer Jennie Candlish (14d 9/26) | headgear p | last run 48 days | form 588704 | MARKET 9.1% | 09:00 median 7.00 | Matchbook 13.00
    comment: Sprinting Speed was a fourth last time out and has run over today's trip and going, while the yard's 9/26 in the last 14 days points to a stable firing.
    DATA: model 4.0% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 1 Aug Doncaster Flat 7f Good To Firm 7/10; 17 Sep Southwell Flat 6.1f Standard 13/13; 16 Oct Newcastle (AW) Flat 7f Standard 4/8 fig 52
    DATA for: Trainer 35% wins (9/26), last 14 days
- Cool Doc Boy (hrs_58843449) | 3yo G | 133lb | OR 58 | draw 2 | jockey George Wood | trainer Joey Ramsden (14d 0/8) | headgear - | last run 31 days | form -69745 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 12.00
    comment: Cool Doc Boy is yet to win in his last five, though a fifth last time out and a fourth two starts back hint at a gradual upturn, and he has run over today's trip and going before.
    DATA: model 8.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 17 Sep Southwell Flat 6.1f Standard 7/13; 10 Oct Southwell Flat 6.1f Standard 4/8; 2 Nov Wolverhampton (AW) Flat 6f Standard 5/10 fig 56
    DATA for: Best recent form figure 56, 4 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Sunday River (hrs_49141869) | 3yo F | 135lb | OR 60 | draw 9 | jockey Shay Farmer(5) | trainer Brian Ellison (14d 0/9) | headgear p | last run 10 days | form 0-3305 | MARKET 7.1% | 09:00 median 11.00 | Matchbook 14.00
    comment: Sunday River is yet to win in her last five starts, though a third three starts back and another four starts back show she can get involved, and she's fit after just ten days off. A fifth last time and 135 lb from stall nine temper enthusiasm, even with experience of today's trip and going.
    DATA: model 10.6% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 16 Oct Newcastle (AW) Flat 5f Standard 3/6 fig 60; 26 Oct Redcar Flat 6f Heavy 13/14 fig 34; 23 Nov Newcastle (AW) Flat 5f Standard 5/13 fig 56
    DATA for: Best recent form figure 60, 8 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Cosmic Clarets (hrs_49144067) | 3yo G | 134lb | OR 59 | draw 1 | jockey Kieran O'Neill | trainer Scott Dixon (14d 1/27) | headgear v | last run 38 days | form 266257 | MARKET 5.9% | 09:00 median 11.00 | Matchbook 19.50
    comment: The main risk is a trainer cold at 1/27 in the last 14 days, and he is coming off a seventh last time out.
    DATA: model 5.6% | style Prominent (led 43% of runs) | runs in data 7 | last 3: 21 Sep Wolverhampton Flat 6.1f Standard 2/10; 13 Oct Wolverhampton Flat 7.2f Standard 5/6; 26 Oct Southwell (AW) Flat 6f Standard 7/8 fig 23
    DATA against: Best recent form figure 23, 29 lb below field average; Recent figures 36 lb below its current mark (looks high in the weights)
- Triple P (hrs_7000002303) | 3yo G | 130lb | OR 55 | draw 6 | jockey Duran Fentiman | trainer Tim Easterby (14d 2/15) | headgear b (1st time) | last run 10 days | form 432809 | MARKET 4.1% | 09:00 median 17.00 | Matchbook 25.00
    comment: Triple P is yet to win in his last six starts and has slipped to a ninth last time out, though a second four starts back and a third five starts back show he can get involved.
    DATA: model 4.9% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 26 Sep Ripon Flat 6f Good 8/11; 16 Oct Redcar Flat 7f Good 15/18 fig 31; 23 Nov Newcastle (AW) Flat 6f Standard 9/13 fig 46
    DATA for: First-time headgear
    DATA against: Best recent form figure 46, 6 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Poor recent finishing positions
- March of Time (hrs_65225314) | 3yo F | 133lb | OR 58 | draw 10 | jockey George Bass | trainer Jack Channon (14d 1/12) | headgear - | last run 26 days | form 452824 | MARKET 3.6% | 09:00 median 19.00 | Matchbook 34.00
    comment: In her favour, she has run over today's trip and going, and has two seconds in that spell, the latest a second two starts back.
    DATA: model 10.1% | style Leader (led 38% of runs) | runs in data 7 | last 3: 21 Sep Wolverhampton Flat 6.1f Standard 8/10; 20 Oct Yarmouth Flat 5f Soft 2/6 fig 47; 7 Nov Southwell (AW) Flat 5f Standard 4/9 fig 49
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Pace: likely to be taken on for the lead
- Jenny Jerome (hrs_54525527) | 3yo F | 133lb | OR 58 | draw 13 | jockey Alistair Rawlinson | trainer Simon Hodgson (14d 1/5) | headgear - | last run 35 days | form 854300 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 42.00
    comment: Jenny Jerome is winless in her last six, though a third three starts back and a fourth four starts back show she can reach the frame, and she has run over today's trip and going.
    DATA: model 6.7% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 14 Oct Nottingham Flat 5f Good To Soft 3/9 fig 62; 21 Oct Kempton (AW) Flat 6f Standard / Slow 10/11 fig 53; 29 Oct Bath Flat 5f Soft 10/15 fig 52
    DATA for: Best recent form figure 62, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days
- Arc La Shari (hrs_58745512) | 3yo F | 125lb | OR 50 | draw 8 | jockey Joe Leavy | trainer Ivan Furtado (14d 0/12) | headgear - | last run 47 days | form -07067 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 60.00
    comment: Winless in her last five, Arc La Shari was seventh last time out, 47 days ago, and a sixth two starts back is her best recent finish, so she is hard to fancy.
    DATA: model 3.2% | style Held up (led 5% of runs) | runs in data 5 | last 3: 24 Sep Southwell Flat 8.1f Standard 10/13; 5 Oct Kempton Flat 7f Standard To Slow 6/10; 17 Oct Southwell (AW) Flat 6f Standard 7/12 fig 48
    DATA for: Carries 7 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 50, 7 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Poor recent finishing positions
- Navona Grey (hrs_64590778) | 3yo F | 135lb | OR 60 | draw 5 | jockey Jack Dace(5) | trainer Gay Kelleway (14d 0/7) | headgear v (1st time) | last run 13 days | form 5475 | MARKET 2.0% | 09:00 median 26.00 | Matchbook 80.00
    comment: Navona Grey is winless in her last four, finishing fifth last time out, and she's had a quick turnaround after 13 days.
    DATA: model 4.9% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 13 Jun Bath Flat 5.7f Good 4/11; 31 Jul Wolverhampton Flat 7.2f Standard 7/10; 20 Nov Wolverhampton (AW) Flat 5f Standard 5/5 fig 41
    DATA for: First-time headgear
    DATA against: Best recent form figure 41, 11 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights)
- Lavender Bloom (hrs_64102339) | 3yo F | 133lb | OR 58 | draw 11 | jockey Clifford Lee | trainer Steph Hollinshead (14d 0/4) | headgear t (1st time) | last run 47 days | form 66829 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 75.00
    comment: Lavender Bloom was beaten into ninth last time out and returns from 47 days off, though she was second two starts back and has run over today's trip and going before; yet to win in her last five, she carries 133 lb from draw 11.
    DATA: model 6.2% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 13 Jun Bath Flat 5.7f Good 8/11; 1 Jul Bath Flat 5.7f Firm 2/5; 17 Oct Southwell (AW) Flat 6f Standard 9/12 fig 51
    DATA for: First-time headgear
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- Cosmic Bond (hrs_66463362) | 3yo G | 128lb | OR 53 | draw 14 | jockey Faye McManoman | trainer Derek Shaw (14d 1/3) | headgear - | last run 109 days | form 688 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 110.00
    comment: Cosmic Bond is winless in his last three, finishing eighth twice and a sixth three starts back, and returns after 109 days off, so he is hard to fancy.
    DATA: model 1.1% | style Unknown | runs in data 3 | last 3: 7 Jul Wolverhampton Flat 7.2f Standard 6/9; 23 Jul Southwell Flat 7.1f Standard 8/13; 16 Aug Southwell Flat 6.1f Standard 8/10
    DATA against: Poor recent finishing positions; Returns from a 109-day break

## 8:30 Southwell (AW) | race_id rac_32306412762 | Midnite Its Actually Pretty Good Handicap Stakes
Flat | Class 6 | 6f16y | going Standard | AW | 8 runners | rating band 0-65 | age 4yo+
DATA pace: Lone leader - Fantasy Obsessor is the only habitual front-runner and may be allowed an easy lead.
- Our Planet (hrs_45662183) | 4yo G | 134lb | OR 58 | draw 7 | jockey Cieren Fallon | trainer James Owen (14d 7/47) | headgear t | last run 1 days | form 078117 | MARKET 28.5% | 09:00 median 3.00 | Matchbook 3.40 | CHECK (skip line 2.85)
    DATA: model 18.8% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 20 Nov Wolverhampton (AW) Flat 6f Standard 1/13 fig 60; 23 Nov Wolverhampton (AW) Flat 5f Standard 1/10 fig 66; 2 Dec Southwell (AW) Flat 5f Standard 7/8 fig 47
    DATA for: Best recent form figure 66, 13 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
- Fantasy Obsessor (hrs_48112323) | 4yo F | 133lb | OR 62 | draw 4 | jockey Jason Hart | trainer Michael Appleby (14d 4/27) | headgear - | last run 7 days | form 752336 | MARKET 21.4% | 09:00 median 4.00 | Matchbook 4.40
    comment: Fantasy Obsessor is winless in her last six, though a third two and three starts back shows she can sniff the places, and she has run over today's trip and going. Beaten into sixth last time just seven days ago and carrying 133 lb from stall four, she looks a midfield sort.
    DATA: model 16.8% | style Leader (led 29% of runs) | runs in data 12 | last 3: 6 Oct Southwell Flat 6.1f Standard 3/10; 26 Oct Southwell (AW) Flat 6f Standard 3/10 fig 59; 26 Nov Chelmsford (AW) Flat 6f Standard 6/8 fig 52
    DATA for: Best recent form figure 59, 6 lb above field average; Good recent finishing positions; Pace: may get an uncontested lead
- Willolarupi (hrs_36123241) | 5yo G | 135lb | OR 64 | draw 2 | jockey Zak Wheatley | trainer Declan Carroll (14d 0/4) | headgear - | last run 41 days | form -45283 | MARKET 16.4% | 09:00 median 5.00 | Matchbook 5.90
    comment: The risk is 41 days off and 135 lb, with no win in his last five starts.
    DATA: model 14.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 17 Sep Southwell Flat 6.1f Standard 2/13; 10 Oct Southwell Flat 6.1f Standard 8/8; 23 Oct Wolverhampton (AW) Flat 6f Standard 3/7 fig 62
    DATA for: Best recent form figure 62, 9 lb above field average; Official rating 64, 5 lb above field average; Good recent finishing positions
- Jesse Luc (hrs_37178477) | 6yo G | 131lb | OR 60 | draw 9 | jockey Rob Hornby | trainer Mike Murphy (14d 0/6) | headgear tv | last run 54 days | form 367633 | MARKET 13.6% | 09:00 median 6.50 | Matchbook 7.20
    comment: Jesse Luc has finished third in his last two outings, and a third six starts back too, so he arrives in solid recent form despite being winless; he has run over today's trip and going before, though 54 days off is a slight query.
    DATA: model 17.3% | style Held up (led 8% of runs) | runs in data 10 | last 3: 31 Aug Southwell Flat 6.1f Standard 6/12; 17 Sep Southwell Flat 6.1f Standard 3/13; 10 Oct Southwell Flat 6.1f Standard 3/8
    DATA for: Good recent finishing positions
- HK Fourteen (hrs_42042126) | 6yo G | 134lb | OR 63 | draw 5 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 3/56) | headgear t (1st time) | last run 29 days | form 846500 | MARKET 8.7% | 09:00 median 10.00 | Matchbook 11.00
    comment: HK Fourteen is winless in his last six and unplaced on his last two outings, but he has run over today's trip and going before and returns after 29 days off.
    DATA: model 8.1% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 29 Sep Bath Flat 5.7f Good To Firm 5/9; 13 Oct Leicester Flat 6f Good To Soft 14/18; 4 Nov Kempton (AW) Flat 6f Standard / Slow 11/11 fig 34
    DATA for: First-time headgear
    DATA against: Best recent form figure 34, 19 lb below field average; Recent figures 29 lb below its current mark (looks high in the weights)
- Blue Force (hrs_35864409) | 5yo G | 134lb | OR 63 | draw 8 | jockey Cam Hardie | trainer Antony Brittain (14d 1/14) | headgear h | last run 12 days | form 144250 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 19.50
    comment: Quick back-up of 12 days since his last run keeps him fit, and this gelding has run over today's trip and on the going before, with a second three starts back showing he can get involved. The risk is an unplaced run last time out, and he carries 134 lb from draw 8.
    DATA: model 14.9% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 1 Oct Newcastle Flat 5f Standard 2/9; 19 Oct Wolverhampton (AW) Flat 5f Standard 5/11 fig 62; 21 Nov Newcastle (AW) Flat 6f Standard 12/13
    DATA for: Best recent form figure 62, 9 lb above field average; Has won at this trip or further
- Delagate This Lord (hrs_8454103) | 12yo G | 129lb | OR 58 | draw 6 | jockey Billy Garritty | trainer Stephen Hanlon (14d 0/10) | headgear - | last run 8 days | form 48-085 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 24.00
    comment: Winless in his last five, Delagate This Lord was fifth last time out, 8 days ago, and has finished no better than a fourth five starts back, so he is hard to fancy.
    DATA: model 6.9% | style Held up (led 4% of runs) | runs in data 3 | last 3: 26 Oct Redcar Flat 6f Heavy 13/14 fig 11; 6 Nov Newcastle (AW) Flat 6f Standard 8/14 fig 59; 25 Nov Newcastle (AW) Flat 5f Standard 5/14 fig 57
    DATA for: Best recent form figure 59, 6 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Aged 12, older than most of this field
- Harry Whodeanie (hrs_54933648) | 4yo G | 116lb | OR 41 | draw 1 | jockey Kieran O'Neill | trainer Mr Mark Walford (14d 1/16) | headgear h | last run 44 days | form 6830-9 | MARKET 1.9% | 09:00 median 29.00 | Matchbook 90.00
    comment: He has run over today's trip and going before, and a 44-day break gives him a fresh start from draw 1.
    DATA: model 3.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 20 Oct Newcastle (AW) Flat 5f Standard 9/10 fig 26
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 26, 27 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Official rating 41, 18 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
