# Card review packet: Dundalk (AW), 2026-12-11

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
{"meeting": "dundalk_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 5:15 Dundalk (AW) | race_id rac_32307350270 | Irish Stallion Farms EBF Race
Flat |  | 0m5f0y | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Controlla (hrs_64781059) | 2yo F | 131lb | OR 96 | draw 4 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 1/7) | headgear - | last run 70 days | form 205612 | MARKET 52.1% | 09:00 median 1.62 | Matchbook 1.71
    comment: A 70-day break is the only small question as she carries 131 lb from stall 4.
    DATA: model 28.0% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 13 Sep Curragh Flat 7f Yielding 6/6; 26 Sep Curragh Flat 6f Yielding 1/13; 2 Oct Dundalk Flat 5f Standard 2/13
    DATA for: Official rating 96, 10 lb above field average; Has won at this trip or further; Good recent finishing positions
- I Ready (hrs_64846859) | 2yo G | 136lb | OR 85 | draw 2 | jockey Nina Doherty(10) | trainer Paul W Flynn (14d 0/5) | headgear p | last run 28 days | form 142033 | MARKET 16.6% | 09:00 median 4.50 | Matchbook 6.00
    comment: I Ready arrives in solid recent form, third last time out and third again two starts back, and he has run over today's trip and going before after 28 days off. The risk is that he has not won since six starts back and carries 136 lb from stall two.
    DATA: model 11.9% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 5 Sep Navan Flat 5.8f Good 10/10; 10 Oct Naas Flat 5.9f Soft 3/7; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/11 fig 72
    DATA for: Best recent form figure 72, 13 lb above field average; Has won at this trip or further; Good recent finishing positions
- Matriarchal (hrs_63323295) | 2yo F | 131lb | OR 84 | draw 6 | jockey Chris Hayes | trainer Josh Halley (14d 0/2) | headgear h | last run 21 days | form 157062 | MARKET 12.3% | 09:00 median 6.00 | Matchbook 9.00
    comment: The main risk is a patchy record otherwise, with just one win in her last six starts, and she carries 131 lb.
    DATA: model 12.4% | style Midfield (led 29% of runs) | runs in data 8 | last 3: 2 Oct Dundalk Flat 5f Standard 11/13; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/11 fig 57; 20 Nov Dundalk (AW) (IRE) Flat 5f Standard 2/9 fig 87
    DATA for: Best recent form figure 87, 28 lb above field average; Has won at this trip or further
- Sapphire Sun (hrs_17391290420) | 2yo F | 131lb | OR 78 | draw 5 | jockey Rory Mulligan(5) | trainer J. P. Murtagh (14d 2/5) | headgear - | last run 9 days | form 60481 | MARKET 7.2% | 09:00 median 10.00 | Matchbook 14.50
    comment: The main risk is her weight of 131 lb, with her form before that win patchy.
    DATA: model 15.7% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 4/13 fig 46; 20 Nov Dundalk (AW) (IRE) Flat 5f Standard 8/9 fig 58; 2 Dec Dundalk (AW) (IRE) Flat 5f Standard 1/12 fig 57
    DATA for: Trainer 40% wins (2/5), last 14 days; Has won at this trip or further
    DATA against: Official rating 78, 8 lb below field average
- Lira Na Realta (hrs_17396348970) | 2yo G | 131lb | OR - | draw 1 | jockey Reese Holohan(5) | trainer Daniel James Murphy (14d 0/6) | headgear t (1st time) | last run 9 days | form 9 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 22.00
    comment: Hard to fancy after a ninth last time out, and he is yet to win in recent form, though a quick return after nine days and prior experience over today's trip and going are small positives.
    DATA: model 9.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 2 Dec Dundalk (AW) (IRE) Flat 5f Standard 9/12 fig 47
    DATA for: First-time headgear
    DATA against: Best recent form figure 47, 12 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Spotswood (hrs_17394704159) | 2yo C | 131lb | OR - | draw 7 | jockey R. P. Cleary | trainer Keith Henry Clarke (14d 0/1) | headgear - | last run 42 days | form 6 | MARKET 4.0% | 09:00 median 19.00 | Matchbook 25.00
    comment: Spotswood returns after 42 days having finished sixth last time out, and he has run over today's trip and on this going before, which is a plus.
    DATA: model 9.3% | style Unknown | runs in data 1 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 6/13 fig 50
    DATA against: Best recent form figure 50, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Bright Eyed Bear (hrs_17396830836) | 2yo F | 126lb | OR - | draw 8 | jockey Declan McDonogh | trainer Diego Dias (14d 0/2) | headgear - | last run - days | form - | MARKET 2.0% | 09:00 median 29.00 | Matchbook 85.00
    comment: Bright Eyed Bear is an unraced filly with no form to assess, so she's wholly unexposed and open to improvement on debut. She carries 126 lb from stall eight, and the first run should show plenty.
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Castledown (hrs_17396160187) | 2yo F | 126lb | OR - | draw 3 | jockey Adam Caffrey | trainer Daniel James Murphy (14d 0/6) | headgear - | last run 14 days | form 0 | MARKET 1.2% | 09:00 median 81.00 | Matchbook 95.00
    comment: In her favour, she has run over today's trip and going before, and she goes from draw 3 with 126 lb.
    DATA: model 6.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 12/14 fig 41
    DATA against: Best recent form figure 41, 18 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 5:45 Dundalk (AW) | race_id rac_32307352207 | BAR 1 Betting Festive Season Handicap
Flat |  | 0m6f0y | going Standard | AW | 15 runners | rating band - | age 3yo+
DATA pace: Lone leader - Genesis is the only habitual front-runner and may be allowed an easy lead.
- Firewalker (hrs_57315881) | 3yo G | 142lb | OR 92 | draw 6 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 1/7) | headgear - | last run 16 days | form 402114 | MARKET 24.1% | 09:00 median 3.00 | Matchbook 3.55 | CHECK (skip line 2.85)
    comment: Firewalker arrives fit after 16 days, a winner two and three starts back before a fourth last time out, and he has run over today's distance and going before.
    DATA: model 20.2% | style Prominent (led 8% of runs) | runs in data 7 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 6f Standard 1/9 fig 81; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 1/10 fig 91; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 4/13 fig 93
    DATA for: Best recent form figure 93, 15 lb above field average; Official rating 92, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 12 lb more than average
- Genesis (hrs_38465560) | 5yo G | 133lb | OR 83 | draw 8 | jockey Colin Keane | trainer Michael Mulvany (14d 0/6) | headgear t | last run 16 days | form 362301 | MARKET 13.0% | 09:00 median 6.00 | Matchbook 5.90
    comment: Genesis won last time out and is fresh from a 16-day break, with experience of today's trip and going, but he was unplaced two starts back and his 133 lb is a notable burden off an official 83.
    DATA: model 9.8% | style Leader (led 83% of runs) | runs in data 11 | last 3: 22 Aug Curragh Flat 6f Good 3/10; 13 Sep Curragh Flat 6f Yielding 21/24; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 1/13 fig 85
    DATA for: Best recent form figure 85, 7 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- City House (hrs_35895608) | 5yo G | 132lb | OR 82 | draw 5 | jockey Camillus Byrne(7) | trainer Adrian McGuinness (14d 3/15) | headgear tv | last run 21 days | form 586125 | MARKET 9.0% | 09:00 median 8.50 | Matchbook 8.60
    comment: City House was fifth last time out, and a second two starts back, with a win three starts back, so the recent form has a positive streak, though he is just one from six in his last six.
    DATA: model 9.4% | style Held up (led 8% of runs) | runs in data 17 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 6f Standard 1/8 fig 81; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 2/10 fig 84; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/12 fig 77
    DATA for: Best recent form figure 84, 6 lb above field average; Trainer 20% wins (3/15), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Chicago Call (hrs_52677394) | 3yo G | 132lb | OR 82 | draw 7 | jockey Ben Coen | trainer J. P. Murtagh (14d 2/5) | headgear p | last run 16 days | form 780447 | MARKET 8.3% | 09:00 median 9.00 | Matchbook 9.80
    comment: The risk is obvious: he is yet to win in his last six starts and carries 132 lb.
    DATA: model 7.5% | style Held up (led 5% of runs) | runs in data 8 | last 3: 2 Oct Dundalk Flat 5f Standard 4/8; 30 Oct Dundalk (AW) (IRE) Flat 6f Standard 4/8 fig 82; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 7/13 fig 82
    DATA for: Best recent form figure 82, 4 lb above field average; Trainer 40% wins (2/5), last 14 days
- Collective Power (hrs_21714882) | 8yo G | 125lb | OR 75 | draw 4 | jockey Patrick McGettigan(5) | trainer Edward Lynam (14d 0/3) | headgear - | last run 7 days | form 382533 | MARKET 8.0% | 09:00 median 9.00 | Matchbook 11.00
    comment: Collective Power has been in the frame lately, third last time out and another third two starts back, and he's back quickly after seven days, having run over today's trip and going before.
    DATA: model 7.4% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/9 fig 74; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 3/13 fig 78; 4 Dec Dundalk (AW) (IRE) Flat 5f Standard 3/11 fig 77
    DATA for: Good recent finishing positions; Carries 5 lb less than average
    DATA against: Aged 8, older than most of this field
- Caffu Zafeen (hrs_41876688) | 5yo G | 132lb | OR 82 | draw 3 | jockey Nina Doherty(10) | trainer Paul W Flynn (14d 0/5) | headgear - | last run 16 days | form 111136 | MARKET 7.2% | 09:00 median 10.00 | Matchbook 12.50
    comment: Caffu Zafeen won four on the spin before a third and then a sixth last time out, and that fade is the worry, with 132 lb to carry from stall three.
    DATA: model 9.1% | style Prominent (led 8% of runs) | runs in data 12 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 1/9 fig 75; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/10 fig 80; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 6/13 fig 80
    DATA for: Has won at this trip or further; Good recent finishing positions
- Fox In Flight (hrs_57255079) | 3yo G | 124lb | OR 74 | draw 11 | jockey Robbie Colgan | trainer David Marnane (14d 0/5) | headgear t | last run 37 days | form 959002 | MARKET 5.6% | 09:00 median 12.00 | Matchbook 16.50
    comment: He has run over today's trip and going, and returns after 37 days from draw 11.
    DATA: model 2.6% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 15 Aug Dundalk Flat 6f Standard 11/12; 9 Sep Cork Flat 6f Good 12/22; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 2/9 fig 72
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Carries 6 lb less than average
    DATA against: Best recent form figure 72, 6 lb below field average; Official rating 74, 6 lb below field average
- Bishopton (hrs_43826930) | 4yo G | 129lb | OR 79 | draw 14 | jockey Chris Hayes | trainer Miss Natalia Lupini (14d 1/9) | headgear - | last run 16 days | form 565055 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 18.00
    comment: Bishopton has finished fifth in three of his last four starts, including last time out 16 days ago, and he has run over today's trip and going before.
    DATA: model 3.8% | style Held up (led 5% of runs) | runs in data 8 | last 3: 9 Oct Dundalk Flat 8f Standard 13/13; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 83; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 77
    DATA for: Best recent form figure 83, 5 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Clonmacash (hrs_35513198) | 5yo G | 123lb | OR 73 | draw 10 | jockey Rory Mulligan(5) | trainer Adrian McGuinness (14d 3/15) | headgear v | last run 7 days | form 751666 | MARKET 4.5% | 09:00 median 15.00 | Matchbook 20.00
    comment: Clonmacash has finished sixth in each of his last three outings, and he was a winner four starts back, so he has ability but has not been winning of late.
    DATA: model 3.9% | style Prominent (led 3% of runs) | runs in data 20 | last 3: 21 Sep Fairyhouse Flat 6f Good 6/17; 30 Sep Bellewstown Flat 5f Soft To Heavy 6/6; 4 Dec Dundalk (AW) (IRE) Flat 5f Standard 6/11 fig 70
    DATA for: Trainer 20% wins (3/15), last 14 days; Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 70, 8 lb below field average; Official rating 73, 7 lb below field average; Poor recent finishing positions
- All The Girls (hrs_56843829) | 3yo F | 128lb | OR 78 | draw 9 | jockey James Ryan | trainer T G McCourt (14d 0/7) | headgear tp | last run 28 days | form 254725 | MARKET 3.7% | 09:00 median 22.00 | Matchbook 19.50
    comment: She has run over today's trip and going, and a second two starts back, plus 28 days' rest, is the best of it, though 128 lb from stall nine is no help.
    DATA: model 6.5% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 20 Oct Curragh (IRE) Flat 6f Yielding 7/17 fig 68; 30 Oct Dundalk (AW) (IRE) Flat 6f Standard 2/8 fig 78; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/10 fig 72
- The Highway Rat (hrs_23324903) | 8yo G | 134lb | OR 84 | draw 2 | jockey Reese Holohan(5) | trainer A Oliver (14d 1/3) | headgear b | last run 16 days | form 053000 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 25.00
    comment: Without a win in his last six, The Highway Rat has been unplaced in his last three, but he showed up with a third four starts back and returns fresh after 16 days, having run over today's trip and going.
    DATA: model 4.7% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 15 Oct Curragh (IRE) Flat 6f Soft 10/13 fig 78; 1 Nov Curragh (IRE) Flat 5f Yielding To Soft 10/13 fig 78; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 11/13 fig 74
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Aged 8, older than most of this field
- Kullazain (hrs_44481318) | 4yo G | 131lb | OR 81 | draw 15 | jockey Julian Pietropaolo(5) | trainer Denis Gerard Hogan (14d 2/18) | headgear - | last run 21 days | form -37680 | MARKET 2.2% | 09:00 median 38.00 | Matchbook 32.00
    comment: Kullazain is yet to win in his last five, with an unplaced effort last time out and a third five starts back his best finish, though he returns after 21 days and has run over today's trip and going.
    DATA: model 4.4% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 6 Apr Wolverhampton Flat 7.2f Standard 6/6; 19 Oct Wolverhampton (AW) Flat 6f Standard 8/12 fig 82; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/12 fig 62
    DATA for: Best recent form figure 82, 4 lb above field average
    DATA against: Last-run finishing speed -4.2% vs that field (faded); Poor recent finishing positions
- Frescobaldi (hrs_51766603) | 3yo G | 122lb | OR 72 | draw 1 | jockey  | trainer Daniel James Murphy (14d 0/6) | headgear - | last run 7 days | form 005988 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 46.00
    comment: Frescobaldi is hard to fancy, having finished eighth last time out, eighth two starts back and ninth three starts back, and he is winless in his last six.
    DATA: model 3.5% | style Held up (led 8% of runs) | runs in data 9 | last 3: 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 9/10 fig 68; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 8/13 fig 71; 4 Dec Dundalk (AW) (IRE) Flat 5f Standard 8/11 fig 61
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 71, 7 lb below field average; Official rating 72, 8 lb below field average; Poor recent finishing positions
- Cuban Grey (hrs_28533918) | 6yo G | 119lb | OR 66 | draw 13 | jockey  | trainer Patrick J McKenna (14d 0/1) | headgear p | last run 7 days | form 880857 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 48.00
    comment: Cuban Grey is winless in his last six, finishing seventh last time out, and a run of eighth-placed efforts makes him hard to fancy, though he is back quickly after seven days. He has run over today's trip and going before, and carries 119 lb from draw 13.
    DATA: model 3.2% | style Prominent (led 4% of runs) | runs in data 19 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 5f Standard 8/13 fig 66; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 5/13 fig 70; 4 Dec Dundalk (AW) (IRE) Flat 5f Standard 7/11 fig 60
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Carries 11 lb less than average
    DATA against: Best recent form figure 70, 8 lb below field average; Official rating 66, 14 lb below field average
- Wiltshire (hrs_30540783) | 6yo G | 144lb | OR 94 | draw 16 | jockey J M Sheridan | trainer Denis Gerard Hogan (14d 2/18) | headgear b (1st time) | last run 9 days | form 000000 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 70.00
    comment: Wiltshire is yet to win in his last six starts, all unplaced, but he's fresh from a run nine days ago and has been over today's trip and going before.
    DATA: model 3.9% | style Held up (led 4% of runs) | runs in data 10 | last 3: 2 Oct Ascot Flat 6f Good To Firm 15/18; 10 Oct York Flat 6f Good To Soft 21/21; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 64
    DATA for: Official rating 94, 14 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Best recent form figure 64, 14 lb below field average; Recent figures 30 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 14 lb more than average

## 6:15 Dundalk (AW) | race_id rac_32307354144 | Gift Vouchers Available Online Handicap
Flat |  | 0m6f0y | going Standard | AW | 17 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Poweracclaim (hrs_52087140) | 4yo G | 142lb | OR 60 | draw 3 | jockey Patrick McGettigan(5) | trainer J. P. Murtagh (14d 2/5) | headgear p (1st time) | last run 57 days | form 404360 | MARKET 15.8% | 09:00 median 5.00 | Matchbook 5.00 | CHECK (skip line 4.75)
    DATA: model 10.5% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 11 Jul Navan Flat 5.8f Good 3/15; 29 Aug Curragh Flat 6f Yielding 6/19; 15 Oct Curragh (IRE) Flat 7f Soft 15/20 fig 46
    DATA for: Official rating 60, 10 lb above field average; Trainer 40% wins (2/5), last 14 days; First-time headgear
    DATA against: Best recent form figure 46, 4 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Carries 10 lb more than average
- Hero Of The Hour (hrs_16763194) | 9yo G | 135lb | OR 53 | draw 9 | jockey J M Sheridan | trainer William Delahunty (14d 1/2) | headgear v | last run 9 days | form 540011 | MARKET 12.8% | 09:00 median 5.50 | Matchbook 6.80
    comment: Hero Of The Hour arrives in cracking nick, a winner last time out and again two starts back, and he has run over today's trip and going before.
    DATA: model 16.4% | style Midfield (led 23% of runs) | runs in data 9 | last 3: 1 Jul Fairyhouse Flat 6f Good 10/17; 25 Jul Gowran Park Flat 7f Good 1/14; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 1/14 fig 56
    DATA for: Best recent form figure 56, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 9, older than most of this field
- Sovereign Banter (hrs_42226079) | 4yo G | 132lb | OR 50 | draw 6 | jockey Jimmy Dalton(7) | trainer A. Slattery (14d 0/6) | headgear tb | last run 21 days | form 200024 | MARKET 9.9% | 09:00 median 7.50 | Matchbook 8.00
    comment: Sovereign Banter was fourth last time out, 21 days ago, and a second two starts back suggests he's close to a win, though he's yet to score in his last six starts.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 24 Jul Cork Flat 6f Good To Firm 11/19; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 2/14 fig 50; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 4/14 fig 54
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
- Dandyville (hrs_22138172) | 8yo G | 133lb | OR 51 | draw 1 | jockey Colin Keane | trainer Ms Claire O'Connell (14d 0/6) | headgear - | last run 14 days | form 800704 | MARKET 9.8% | 09:00 median 7.90 | Matchbook 8.60
    comment: Fourth last time out and fresh from a run 14 days ago, Dandyville has run over today's trip and going, but he is winless in his last six and was unplaced in three of the previous five.
    DATA: model 4.5% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 7/14 fig 54; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 11/13 fig 47; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 4/13 fig 54
- Blue Anthem (hrs_43951131) | 4yo G | 138lb | OR 56 | draw 15 | jockey Camillus Byrne(7) | trainer Adrian McGuinness (14d 3/15) | headgear tv | last run 14 days | form 258443 | MARKET 9.6% | 09:00 median 6.50 | Matchbook 10.00
    comment: Third last time out and only 14 days ago, Blue Anthem arrives fit and consistent, with a fourth two starts back and another three starts back, and he has run over today's trip and going. He is yet to win in recent starts, and carrying 138 lb from stall 15 is the main risk.
    DATA: model 8.8% | style Midfield (led 5% of runs) | runs in data 14 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 57; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 57; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/13 fig 60
    DATA for: Best recent form figure 60, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 56, 6 lb above field average; Trainer 20% wins (3/15), last 14 days
    DATA against: Carries 6 lb more than average
- The Cosy Corner (hrs_55700785) | 3yo F | 134lb | OR 52 | draw 5 | jockey Adam Grant(7) | trainer Patrick Magee (14d 0/3) | headgear p | last run 9 days | form 043615 | MARKET 9.2% | 09:00 median 7.00 | Matchbook 10.00
    comment: The Cosy Corner was only fifth last time out, nine days ago, and a win two starts back is the lone bright spot in a patchy sequence that also includes a sixth three starts back.
    DATA: model 10.0% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/14 fig 44; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 1/11 fig 53; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 5/14 fig 48
- Treasured Royal (hrs_55882253) | 3yo F | 134lb | OR 52 | draw 2 | jockey Jack Kearney | trainer Gavin Cromwell (14d 4/41) | headgear t | last run 9 days | form 005528 | MARKET 6.6% | 09:00 median 11.00 | Matchbook 13.50
    comment: Treasured Royal is yet to win in her last six, but a second two starts back sits amid steady efforts, and she has run over today's trip and going before.
    DATA: model 7.9% | style Prominent (led 5% of runs) | runs in data 15 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 5f Standard 5/13 fig 54; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 2/14 fig 59; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 8/14 fig 50
    DATA for: Best recent form figure 59, 8 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped)
- Inishmot Prince (hrs_27166538) | 8yo G | 134lb | OR 52 | draw 17 | jockey James Ryan | trainer T G McCourt (14d 0/7) | headgear v | last run 9 days | form 870033 | MARKET 6.2% | 09:00 median 11.00 | Matchbook 15.00
    comment: Inishmot Prince arrives in decent heart, third last time out and a third two starts back, just nine days after his latest run, and he has been over today's trip and going before.
    DATA: model 7.9% | style Held up (led 5% of runs) | runs in data 10 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 11/14 fig 46; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/14 fig 58; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 3/14 fig 57
    DATA for: Best recent form figure 58, 8 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Bullet Bourbon (hrs_53743270) | 3yo F | 137lb | OR 55 | draw 8 | jockey Reese Holohan(5) | trainer T G McCourt (14d 0/7) | headgear h | last run 102 days | form 706160 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 18.50
    DATA: model 6.2% | style Held up (led 3% of runs) | runs in data 8 | last 3: 12 Jul Dundalk Flat 7f Standard 1/11; 15 Aug Dundalk Flat 8f Standard 6/14; 31 Aug Roscommon Flat 7.4f Good To Yielding 11/14
    DATA for: Official rating 55, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average; Returns from a 102-day break; Pace: steady gallop likely, hard to come from off the pace
- Gordon Bennett (hrs_22689296) | 8yo G | 127lb | OR 45 | draw 13 | jockey Robbie Colgan | trainer Andrew Kinirons (14d 0/2) | headgear - | last run 83 days | form 9-0779 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 34.00
    comment: Gordon Bennett is winless in his last five, finishing ninth last time out and seventh two starts back, and he returns after 83 days off.
    DATA: model 4.0% | style Held up (led 5% of runs) | runs in data 4 | last 3: 23 Aug Naas Flat 5f Good 7/19; 31 Aug Roscommon Flat 7.4f Good To Yielding 7/14; 19 Sep Gowran Park Flat 8f Yielding To Soft 9/16
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Pick A Window (hrs_53743242) | 4yo G | 122lb | OR 38 | draw 11 | jockey  | trainer Seamus G O'Donnell (14d 0/0) | headgear - | last run 37 days | form 058005 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 40.00
    comment: Winless in his last six, Pick A Window was fifth last time out but has been unplaced in three of the other starts since, and 37 days off makes fitness a question.
    DATA: model 1.2% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 22 Jul Naas Flat 8f Good 17/18; 9 Sep Cork Flat 7f Good 22/22; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/13 fig 37
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 37, 14 lb below field average; Official rating 38, 12 lb below field average
- Whatswrongnow (hrs_39259913) | 5yo G | 124lb | OR 42 | draw 4 | jockey Jared Huggan(10) | trainer Batt Burke (14d 0/0) | headgear - | last run 42 days | form 239000 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 40.00
    comment: Whatswrongnow has been unplaced in each of his last three starts after a second and a third earlier in the sequence, and he returns from 42 days off.
    DATA: model 2.1% | style Prominent (led 4% of runs) | runs in data 18 | last 3: 30 Sep Bellewstown Flat 7.9f Soft To Heavy 12/14; 21 Oct Navan (IRE) Flat 6f Yielding 11/21 fig 42; 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 11/14 fig 35
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 42, 8 lb below field average; Official rating 42, 8 lb below field average; Poor recent finishing positions
- He Bangs The Drums (hrs_53148816) | 3yo G | 142lb | OR 60 | draw 14 | jockey Leigh Roche | trainer Miss Jennifer Anne Lynch (14d 0/0) | headgear t | last run 287 days | form 5-6277 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 44.00
    comment: A second three starts back and experience of today's trip and going are small positives, though he carries 142 lb from draw 14.
    DATA: model 5.5% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 27 Jan Wolverhampton Flat 6.1f Standard 2/9; 7 Feb Southwell Flat 5f Standard 7/7; 27 Feb Wolverhampton Flat 6.1f Standard 7/11
    DATA for: Official rating 60, 10 lb above field average
    DATA against: Carries 10 lb more than average; Returns from a 287-day break
- Platino Bianco (hrs_35499513) | 5yo M | 130lb | OR 48 | draw 16 | jockey R. P. Cleary | trainer Conor David Maxwell (14d 0/2) | headgear t | last run 9 days | form 560170 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 50.00
    comment: Platino Bianco won three starts back but has been unplaced last time out and a seventh two starts back since, so the form is patchy.
    DATA: model 5.5% | style Prominent (led 4% of runs) | runs in data 17 | last 3: 22 Sep Listowel Flat 7.1f Yielding 1/15; 30 Sep Bellewstown Flat 7.9f Soft To Heavy 7/14; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 11/14 fig 36
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 36, 14 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights)
- Star Allure (hrs_41346375) | 4yo F | 122lb | OR 40 | draw 7 | jockey Nina Doherty(10) | trainer Ms Claire O'Connell (14d 0/6) | headgear tb | last run 14 days | form 553947 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 80.00
    comment: She has run over this trip and on this going, and a third four starts back is her best finish, but 122 lb from draw 7 offers little encouragement.
    DATA: model 1.1% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 9/14 fig 32; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 4/8 fig 51; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 7/11 fig 36
    DATA for: Recent figures 11 lb above its current mark (looks well handicapped); Carries 10 lb less than average
    DATA against: Official rating 40, 10 lb below field average
- Plushy (hrs_54304614) | 3yo F | 135lb | OR 53 | draw 10 | jockey  | trainer Liam Casey (14d 0/1) | headgear p (1st time) | last run 51 days | form 699000 | MARKET 1.3% | 09:00 median 67.00 | Matchbook 75.00
    comment: The risk is a 51-day absence and a long unplaced run, so fitness is the question from stall 10.
    DATA: model 1.3% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 7 Jun Navan Flat 5f Good 19/21; 3 Jul Bellewstown Flat 5f Good 10/13; 21 Oct Navan (IRE) Flat 6f Yielding 20/21
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions
- Luminessa (hrs_59862453) | 3yo F | 122lb | OR 36 | draw 12 | jockey  | trainer Andrew Kinirons (14d 0/2) | headgear - | last run 128 days | form 457088 | MARKET 1.3% | 09:00 median 67.00 | Matchbook 70.00
    comment: Luminessa is winless in her last six, finishing eighth on her last two outings and unplaced before that, and she returns after 128 days off.
    DATA: model 1.4% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 12 Jun Fairyhouse Flat 6f Good 10/16; 3 Aug Naas Flat 5f Good 8/15; 5 Aug Sligo Flat 6f Yielding 8/12
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 36, 14 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Poor recent finishing positions; Returns from a 128-day break

## 6:45 Dundalk (AW) | race_id rac_32307356081 | Irish Stallion Farms EBF Median Auction Fillies Maiden
Flat |  | 0m7f0y | going Standard | AW | 14 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Who's Liby (hrs_17396170617) | 2yo F | 125lb | OR - | draw 2 | jockey Colin Keane | trainer G. M. Lyons (14d 1/3) | headgear - | last run 14 days | form 4 | MARKET 35.3% | 09:00 median 2.38 | Matchbook 2.40
    DATA: model 9.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 4/14 fig 49
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Shenata (hrs_66494022) | 2yo F | 125lb | OR 74 | draw 1 | jockey Rory Mulligan(5) | trainer J. P. Murtagh (14d 2/5) | headgear - | last run 28 days | form 6352 | MARKET 22.8% | 09:00 median 3.50 | Matchbook 4.00
    DATA: model 24.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 12 Aug Gowran Park Flat 7f Good To Firm 3/16; 8 Sep Galway Flat 7f Soft 5/12; 13 Nov Dundalk (AW) (IRE) Flat 8f Standard 2/6 fig 68
    DATA for: Best recent form figure 68, 19 lb above field average; Trainer 40% wins (2/5), last 14 days; Good recent finishing positions
- Thosegirlsdontplay (hrs_17396169574) | 2yo F | 125lb | OR - | draw 3 | jockey Declan McDonogh | trainer Joseph Patrick O'Brien (14d 4/23) | headgear - | last run 14 days | form 5 | MARKET 12.9% | 09:00 median 5.50 | Matchbook 7.80
    DATA: model 8.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/14 fig 53
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Jade Fox (hrs_17391968370) | 2yo F | 121lb | OR 70 | draw 5 | jockey Reese Holohan(5) | trainer Gavin Cromwell (14d 4/41) | headgear - | last run 30 days | form 035 | MARKET 8.4% | 09:00 median 9.00 | Matchbook 11.00
    DATA: model 4.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 17 Sep Naas Flat 7f Yielding 12/15; 15 Oct Curragh (IRE) Flat 6f Soft 3/12 fig 55; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 51
    DATA for: Best recent form figure 55, 6 lb above field average
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Secret Vega (hrs_17393543300) | 2yo F | 123lb | OR - | draw 6 | jockey Patrick McGettigan(5) | trainer J. P. Murtagh (14d 2/5) | headgear - | last run 63 days | form 8 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 20.00
    DATA: model 8.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 9 Oct Dundalk Flat 7f Standard 8/14
    DATA for: Trainer 40% wins (2/5), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Recanati (hrs_17396832922) | 2yo F | 125lb | OR - | draw 4 | jockey Chris Hayes | trainer Miss Natalia Lupini (14d 1/9) | headgear - | last run - days | form - | MARKET 3.6% | 09:00 median 21.00 | Matchbook 32.00
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Faymiss (hrs_17396161230) | 2yo F | 123lb | OR - | draw 9 | jockey Shay Wallace(7) | trainer Patrick Michael Verling (14d 0/0) | headgear - | last run 14 days | form 7 | MARKET 2.8% | 09:00 median 23.00 | Matchbook 48.00
    DATA: model 7.0% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 7/14 fig 50
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Mount Pinatubo (hrs_17390840887) | 2yo F | 129lb | OR - | draw 11 | jockey Conor Cusack(7) | trainer Jack Foley (14d 0/2) | headgear - | last run 49 days | form 40 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 5.8% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 15 Aug Dundalk Flat 6f Standard 4/14; 23 Oct Dundalk (AW) (IRE) Flat 8f Standard 12/14 fig 54
    DATA for: Best recent form figure 54, 5 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Amorcito (hrs_17391967327) | 2yo F | 123lb | OR - | draw 14 | jockey Nathan Crosse | trainer Gavin Cromwell (14d 4/41) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 34.00 | Matchbook 95.00
    DATA: model 4.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Court Date (hrs_17396831879) | 2yo F | 121lb | OR - | draw 12 | jockey Orla Tynan(7) | trainer A. Slattery (14d 0/6) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 41.00 | Matchbook 90.00
    DATA: model 4.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Liverpool Girl (hrs_17393542257) | 2yo F | 121lb | OR - | draw 8 | jockey R. P. Cleary | trainer Derek McCormack (14d 0/0) | headgear - | last run - days | form - | MARKET 1.3% | 09:00 median 41.00 | Matchbook 120.00
    DATA: model 4.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Guana Dynasty (hrs_17394339109) | 2yo F | 121lb | OR - | draw 13 | jockey Siobhan Rutledge | trainer Adrian McGuinness (14d 3/15) | headgear - | last run 44 days | form 9 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 150.00
    DATA: model 3.0% | style Unknown | runs in data 1 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 6f Standard 9/13 fig 35
    DATA for: Trainer 20% wins (3/15), last 14 days
    DATA against: Best recent form figure 35, 14 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Pop It Pebbles (hrs_17396167488) | 2yo F | 127lb | OR - | draw 10 | jockey Leigh Roche | trainer Paul W Flynn (14d 0/5) | headgear p (1st time) | last run 14 days | form 0 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 5.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 10/14 fig 42
    DATA for: First-time headgear
    DATA against: Best recent form figure 42, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Tumbling Tammy (hrs_17396658741) | 2yo F | 121lb | OR - | draw 7 | jockey Julian Pietropaolo(5) | trainer Patrick Magee (14d 0/3) | headgear - | last run 2 days | form 0 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 450.00
    DATA: model 4.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 9 Dec Dundalk (AW) (IRE) Flat 8f Standard 13/14 fig 39
    DATA against: Best recent form figure 39, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 7:15 Dundalk (AW) | race_id rac_32307358018 | Kilmardinney Inn Maiden
Flat |  | 0m7f0y | going Standard | AW | 13 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- El Rehaiby (hrs_57041544) | 4yo G | 134lb | OR 73 | draw 5 | jockey Ben Coen | trainer A. Slattery (14d 0/6) | headgear - | last run 21 days | form 52-4 | MARKET 48.0% | 09:00 median 1.73 | Matchbook 1.79
    DATA: model 34.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/12 fig 74
    DATA for: Best recent form figure 74, 28 lb above field average; Official rating 73, 19 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Brise Fraiche (hrs_17391028627) | 3yo F | 129lb | OR - | draw 9 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 4/23) | headgear - | last run 23 days | form 65 | MARKET 16.5% | 09:00 median 4.50 | Matchbook 5.90
    DATA: model 8.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 18 Aug Roscommon Flat 7.5f Good To Yielding 6/15; 18 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/12 fig 66
    DATA for: Best recent form figure 66, 20 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Transatlantico (hrs_17394892942) | 3yo G | 134lb | OR - | draw 4 | jockey Chris Hayes | trainer Miss Natalia Lupini (14d 1/9) | headgear - | last run 23 days | form 6 | MARKET 14.9% | 09:00 median 5.50 | Matchbook 6.00
    DATA: model 6.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 18 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/12 fig 66
    DATA for: Best recent form figure 66, 20 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Ravishing (hrs_55091841) | 3yo F | 129lb | OR - | draw 10 | jockey Colin Keane | trainer Denis Gerard Hogan (14d 2/18) | headgear t (1st time) | last run 60 days | form 3-4 | MARKET 6.1% | 09:00 median 8.50 | Matchbook 26.00
    DATA: model 11.1% | style Unknown | runs in data 1 | last 3: 12 Oct Kempton Flat 6f Standard To Slow 4/7
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Divine Blue (hrs_53116413) | 3yo F | 129lb | OR 62 | draw 12 | jockey Nathan Crosse | trainer John James Feane (14d 1/3) | headgear - | last run 413 days | form 0700- | MARKET 3.3% | 09:00 median 23.00 | Matchbook 28.00
    DATA: model 9.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 62, 8 lb above field average
    DATA against: Returns from a 413-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Bugsy Siegel (hrs_17394891899) | 3yo G | 134lb | OR - | draw 2 | jockey W. J. Lee | trainer Edward Lynam (14d 0/3) | headgear - | last run 7 days | form 88 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 38.00
    DATA: model 6.4% | style Unknown | runs in data 2 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 8/13 fig 48; 4 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 8/14 fig 46
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Tourin (hrs_65869482) | 3yo F | 129lb | OR 60 | draw 6 | jockey Seamie Heffernan | trainer J A Stack (14d 0/1) | headgear - | last run 23 days | form 3680 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 55.00
    DATA: model 10.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 1 Sep Gowran Park Flat 7f Yielding 6/14; 27 Sep Curragh Flat 6f Heavy 8/11; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 12/13 fig 40
    DATA for: Official rating 60, 6 lb above field average
    DATA against: Best recent form figure 40, 6 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Cleasai (hrs_17396833965) | 3yo C | 134lb | OR - | draw 13 | jockey Donagh O'Connor | trainer Richard John O'Brien (14d 0/0) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 41.00 | Matchbook 60.00
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Inishmot Duke (hrs_17396835008) | 3yo G | 134lb | OR - | draw 11 | jockey James Ryan | trainer T G McCourt (14d 0/7) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 41.00 | Matchbook 90.00
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Jackandthefox (hrs_32554165) | 7yo G | 134lb | OR 35 | draw 3 | jockey Leigh Roche | trainer Miss Jennifer Anne Lynch (14d 0/0) | headgear p | last run 37 days | form 455007 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 250.00
    DATA: model 2.3% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 5 Sep Navan Flat 5f Good 13/18; 7 Oct Navan Flat 5.8f Yielding 20/22; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 7/13 fig 31
    DATA against: Best recent form figure 31, 15 lb below field average; Official rating 35, 19 lb below field average; Poor recent finishing positions; Aged 7, older than most of this field
- Bell's Soldier (hrs_17394039768) | 3yo G | 134lb | OR - | draw 8 | jockey Adam Caffrey | trainer Michael Mulvany (14d 0/6) | headgear - | last run 51 days | form 9 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 1.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Oct Navan (IRE) Flat 5f Yielding 9/9 fig 19
    DATA against: Best recent form figure 19, 27 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Rock Of The Daw (hrs_17389462041) | 4yo G | 134lb | OR - | draw 7 | jockey Siobhan Rutledge | trainer John McConnell (14d 2/21) | headgear - | last run 136 days | form 0 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 1.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 28 Jul Galway Flat 7f Good 10/14
    DATA against: Returns from a 136-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Alandownunder (hrs_56624953) | 3yo F | 129lb | OR 38 | draw 1 | jockey Gavin Ryan | trainer Kieran P Cotter (14d 0/2) | headgear - | last run 56 days | form 099070 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 1.6% | style Held up (led 5% of runs) | runs in data 6 | last 3: 24 Jul Cork Flat 6f Good To Firm 19/19; 29 Sep Cork Flat 6f Soft 7/19; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 13/14 fig 27
    DATA against: Best recent form figure 27, 19 lb below field average; Official rating 38, 16 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 7:45 Dundalk (AW) | race_id rac_32307359955 | Ampion Electrical & Solar Apprentice Handicap
Flat |  | 1m0f0y | going Standard | AW | 17 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Spiritofthedawn (hrs_53602234) | 3yo F | 130lb | OR 48 | draw 10 | jockey Rory Mulligan | trainer F G Hand (14d 0/2) | headgear t | last run 7 days | form 027522 | MARKET 20.6% | 09:00 median 3.75 | Matchbook 3.75 | CHECK (skip line 3.56)
    comment: Spiritofthedawn arrives having been second last time out and a second two starts back, and she has run over today's trip and going, though she is yet to win in her last six.
    DATA: model 8.9% | style Prominent (led 8% of runs) | runs in data 7 | last 3: 1 Oct Bellewstown Flat 7.9f Soft To Heavy 5/9; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 2/14 fig 54; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 2/13 fig 57
    DATA for: Best recent form figure 57, 10 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Good recent finishing positions
- Polanco (hrs_54304369) | 3yo G | 137lb | OR 55 | draw 9 | jockey Julian Pietropaolo | trainer P F O'Donnell (14d 0/1) | headgear t | last run 7 days | form 034315 | MARKET 15.9% | 09:00 median 4.50 | Matchbook 5.50
    DATA: model 17.8% | style Prominent (led 8% of runs) | runs in data 9 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 56; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/14 fig 57; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 5/13 fig 61
    DATA for: Best recent form figure 61, 14 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 55, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Aghadrum Boy (hrs_66655253) | 3yo G | 127lb | OR 45 | draw 6 | jockey Conor Cusack(4) | trainer P J F Murphy (14d 0/3) | headgear p (1st time) | last run 7 days | form 800026 | MARKET 11.6% | 09:00 median 6.50 | Matchbook 7.20
    comment: Beaten into sixth last time out just a week ago, Aghadrum Boy was second two starts back but is winless in his last six, though he has run over today's trip and going before.
    DATA: model 4.1% | style Held up (led 5% of runs) | runs in data 7 | last 3: 8 Oct Thurles Flat 8.3f Yielding 11/14; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 2/14 fig 49; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 6/14 fig 44
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Carries 5 lb less than average; First-time headgear
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Steppinoncats (hrs_17390848188) | 3yo G | 128lb | OR 46 | draw 13 | jockey Kian McNally(7) | trainer Rory Anthony Devine (14d 0/3) | headgear - | last run 7 days | form 007053 | MARKET 11.3% | 09:00 median 5.50 | Matchbook 8.60
    comment: Steppinoncats was third last time out and has run over today's trip and going, but he is winless in his last six starts, with a fifth two starts back the only other finish in the first five.
    DATA: model 5.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 8 Oct Thurles Flat 8.3f Yielding 13/13; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 43; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 47
- Jasmine Affanalis (hrs_47985735) | 4yo F | 135lb | OR 52 | draw 7 | jockey Rebecca Parsons | trainer David Marnane (14d 0/5) | headgear - | last run 16 days | form 071043 | MARKET 10.9% | 09:00 median 6.50 | Matchbook 7.80
    comment: Third last time out and a fourth two starts back show she's in decent nick, and 16 days since her last run keeps her fresh, but she's won just once in her last six and carries 135 lb from draw 7.
    DATA: model 8.9% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 20 Oct Curragh (IRE) Flat 8f Yielding 12/23 fig 57; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/14 fig 55; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 54
    DATA for: Best recent form figure 57, 10 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
- Albion Power (hrs_39259878) | 5yo G | 141lb | OR 58 | draw 14 | jockey Dylan Kidd(7) | trainer Keith Henry Clarke (14d 0/1) | headgear - | last run 9 days | form 849000 | MARKET 3.8% | 09:00 median 21.00 | Matchbook 20.00
    comment: He is back quickly after nine days, has run over today's trip and going, and runs off an official mark of 58 from draw 14, but he is winless in his last six and unplaced in his last three.
    DATA: model 4.6% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 26 Jun Curragh Flat 8f Good 19/20; 9 Oct Dundalk Flat 7f Standard 10/14; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 10/14 fig 53
    DATA for: Best recent form figure 53, 6 lb above field average; Official rating 58, 9 lb above field average
    DATA against: Poor recent finishing positions; Carries 9 lb more than average
- Princess Chloe (hrs_60626790) | 3yo F | 141lb | OR 59 | draw 8 | jockey Nicola Burns | trainer John McConnell (14d 2/21) | headgear - | last run 7 days | form 553290 | MARKET 3.7% | 09:00 median 17.00 | Matchbook 25.00
    comment: Princess Chloe is yet to win in her last six, but a second three starts back and a third four starts back show she can pick up a cheque, and she's back quickly after seven days with experience of today's trip and going. Carrying 141 lb from stall eight is the main risk, with an unplaced run last time out to answer.
    DATA: model 13.0% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 8 Oct Thurles Flat 8.3f Yielding 2/14; 19 Oct Gowran Park (IRE) Flat 8.5f Soft 9/15 fig 53; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 10/13 fig 54
    DATA for: Best recent form figure 54, 7 lb above field average; Official rating 59, 10 lb above field average
    DATA against: Carries 9 lb more than average
- Sailor Batt (hrs_52054842) | 3yo G | 142lb | OR 60 | draw 12 | jockey Keithen Kennedy | trainer M P Fogarty (14d 0/0) | headgear - | last run 45 days | form 337745 | MARKET 3.2% | 09:00 median 21.00 | Matchbook 30.00
    comment: The risk is a 45-day break and no win in that spell.
    DATA: model 7.1% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 29 Sep Ayr Flat 7.2f Heavy 7/11; 13 Oct Wolverhampton Flat 8.6f Standard 4/10; 27 Oct Wolverhampton (AW) Flat 7f Standard 5/9 fig 49
    DATA for: Official rating 60, 11 lb above field average
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Carries 10 lb more than average
- Red Hugh O'Donnell (hrs_37014103) | 5yo G | 140lb | OR 57 | draw 11 | jockey Adam Lynch(7) | trainer Gillian Scott (14d 0/4) | headgear tb | last run 16 days | form 069650 | MARKET 3.1% | 09:00 median 21.00 | Matchbook 32.00
    DATA: model 5.9% | style Held up (led 5% of runs) | runs in data 11 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 6/12 fig 60; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/8 fig 62; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 11/14 fig 48
    DATA for: Best recent form figure 62, 15 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 57, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Sceitimini (hrs_54432406) | 3yo G | 127lb | OR 45 | draw 3 | jockey Jimmy Dalton(4) | trainer Rodger Sweeney (14d 0/1) | headgear p | last run 42 days | form 057030 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 30.00
    comment: Sceitimini is winless in his last six and unplaced last time out, 42 days ago, so he is hard to fancy; a third two starts back is the best of his form.
    DATA: model 3.2% | style Prominent (led 8% of runs) | runs in data 8 | last 3: 29 Sep Cork Flat 6f Soft 13/19; 19 Oct Gowran Park (IRE) Flat 8.5f Soft 3/15 fig 48; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 14/14 fig 18
    DATA for: Carries 5 lb less than average
- Pansy Poe (hrs_36696212) | 5yo M | 134lb | OR 51 | draw 4 | jockey Reese Holohan | trainer Mark Fahey (14d 0/10) | headgear - | last run 9 days | form 0-0200 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 55.00
    comment: Pansy Poe is winless in her last five, with a second three starts back her only blemish-free spot, and she's been unplaced in her last two; back in just nine days, she has run over today's trip and going before.
    DATA: model 6.3% | style Held up (led 4% of runs) | runs in data 4 | last 3: 29 Sep Cork Flat 6f Soft 2/19; 7 Oct Navan Flat 5.8f Yielding 17/22; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 10/14 fig 38
    DATA against: Best recent form figure 38, 9 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Trainer 0 wins from 10 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Exceeding (hrs_37821560) | 5yo G | 123lb | OR 37 | draw 5 | jockey  | trainer A. Slattery (14d 0/6) | headgear t | last run 35 days | form 201009 | MARKET 2.1% | 09:00 median 26.00 | Matchbook 70.00
    comment: Ninth last time out and unplaced in the two runs before that, though he's a winner four starts back and has run over today's trip and going, returning after 35 days.
    DATA: model 1.3% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 31 May Listowel Flat 7f Good 14/15; 10 Jun Limerick Flat 7f Yielding 11/13; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 9/14 fig 30
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 30, 17 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 37, 12 lb below field average; Poor recent finishing positions
- River Derwent (hrs_22939973) | 8yo G | 123lb | OR 37 | draw 16 | jockey  | trainer Thomas Coyle (14d 0/0) | headgear - | last run 16 days | form 040045 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 60.00
    comment: River Derwent is winless in his last six, with a fifth last time out and a fourth two starts back the best of a modest run, so he is hard to fancy.
    DATA: model 1.7% | style Held up (led 4% of runs) | runs in data 9 | last 3: 25 Sep Dundalk Flat 8f Standard 11/14; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/13 fig 39; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 34
    DATA for: Last-run finishing speed +7.6% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Best recent form figure 39, 8 lb below field average; Official rating 37, 12 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Enthusiastically (hrs_51800588) | 3yo F | 136lb | OR 54 | draw 17 | jockey Patrick McGettigan | trainer Jamie Heavey (14d 0/0) | headgear p | last run 162 days | form 44-400 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 55.00
    comment: Enthusiastically has been unplaced in her last two starts, though three fourths before that show she is competitive at this level, and she has run over today's trip and going.
    DATA: model 2.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 13 Mar Dundalk Flat 8f Standard 4/8; 3 Jun Curragh Flat 6.3f Yielding 18/18; 2 Jul Bellewstown Flat 8f Good 14/15
    DATA for: Official rating 54, 5 lb above field average
    DATA against: Last-run finishing speed -9.5% vs that field (faded); Returns from a 162-day break
- Spanish Princess (hrs_54842753) | 5yo M | 134lb | OR 51 | draw 1 | jockey Adam Browne-Souza(4) | trainer John McConnell (14d 2/21) | headgear p (1st time) | last run 7 days | form -60089 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 75.00
    comment: Spanish Princess is winless in her last five, with a ninth last time out and an eighth two starts back, though she has run over today's trip and going and is back quickly after seven days.
    DATA: model 6.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 19 Oct Gowran Park (IRE) Flat 8.5f Soft 11/16 fig 49; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 8/13 fig 46; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 9/14 fig 46
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions
- Manhattan Dandy (hrs_19510351) | 9yo G | 123lb | OR 35 | draw 15 | jockey  | trainer Thomas Coyle (14d 0/0) | headgear - | last run 16 days | form 740000 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 75.00
    comment: Manhattan Dandy has been unplaced in his last four starts and is yet to win in recent form, so he is hard to fancy off 123 lb from draw 15. On the plus side, he has run over today's trip and going and is back after just 16 days.
    DATA: model 1.5% | style Held up (led 3% of runs) | runs in data 11 | last 3: 12 Oct Roscommon Flat 7.5f Soft 10/13; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 22; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 10/14 fig 29
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 29, 18 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 35, 14 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Poor recent finishing positions; Aged 9, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Cosmic Force (hrs_42226884) | 4yo G | 123lb | OR 40 | draw 2 | jockey Shay Wallace(7) | trainer Keith Henry Clarke (14d 0/1) | headgear - | last run 16 days | form 635700 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 70.00
    comment: Cosmic Force is hard to fancy, unplaced in his last two outings and winless in his last six, with a third five starts back the only finish in the first three.
    DATA: model 1.5% | style Held up (led 3% of runs) | runs in data 7 | last 3: 26 May Dundalk Flat 8f Standard 7/10; 12 Jul Dundalk Flat 8f Standard 13/14; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 13/14 fig 26
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 26, 21 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Official rating 40, 9 lb below field average; Last-run finishing speed -2.0% vs that field (faded); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 8:15 Dundalk (AW) | race_id rac_32307361892 | Happy Christmas From All At Dundalk Stadium Handicap
Flat |  | 1m4f0y | going Standard | AW | 17 runners | rating band - | age 3yo+
DATA pace: Lone leader - A Pretty Penny is the only habitual front-runner and may be allowed an easy lead.
- Big Dispute (hrs_34678483) | 7yo G | 136lb | OR 66 | draw 17 | jockey W. J. Lee | trainer Kevin Thomas Coleman (14d 0/5) | headgear - | last run 16 days | form 69001 | MARKET 13.4% | 09:00 median 5.00 | Matchbook 6.20 | CHECK (skip line 4.75)
    DATA: model 2.0% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 7 Jul Tramore Flat 12f Good 10/10; 3 Aug Naas Flat 10.8f Good 11/11; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 1/11 fig 65
    DATA for: Has won at this trip or further
- Deed Pole (hrs_32709649) | 6yo G | 132lb | OR 62 | draw 5 | jockey Robyn Donaghue-Leahy(7) | trainer Terence O'Brien (14d 0/6) | headgear - | last run 22 days | form 2214-3 | MARKET 11.6% | 09:00 median 5.00 | Matchbook 8.40
    comment: Deed Pole has been in the frame often, third last time out, and a winner three starts back, and he has run over today's trip and going, but a fourth two starts back shows the dip.
    DATA: model 9.1% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 25 Apr Limerick Flat 11.9f Yielding 3/16; 16 May Wexford Hurdle 17f Good To Yielding 3/13; 19 Nov Thurles (IRE) Hurdle 16f Good 2/17 fig 102
    DATA for: Last-run finishing speed +4.8% vs that field (finished strongly); Good recent finishing positions
- African Affair (hrs_56843626) | 3yo G | 134lb | OR 68 | draw 1 | jockey Robbie Colgan | trainer Ms Sheila Lavery (14d 1/3) | headgear - | last run 52 days | form 0-0816 | MARKET 11.6% | 09:00 median 7.00 | Matchbook 7.00
    comment: African Affair was sixth last time out after a win two starts back, but he has been well beaten in the other recent runs and comes back after 52 days off.
    DATA: model 8.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 18 May Roscommon Flat 10.3f Yielding To Soft 8/13; 5 Sep Navan Flat 10f Good 1/21; 20 Oct Curragh (IRE) Flat 10f Yielding 6/24 fig 68
- Young Churchill (hrs_40260626) | 5yo G | 133lb | OR 63 | draw 3 | jockey Adam Grant(7) | trainer Richard John O'Brien (14d 0/0) | headgear - | last run 16 days | form 706314 | MARKET 9.7% | 09:00 median 6.50 | Matchbook 9.20
    comment: Fourth last time out and a winner two starts back, Young Churchill is in decent recent form and returns after 16 days, having run over today's trip and going before.
    DATA: model 8.0% | style Held up (led 4% of runs) | runs in data 10 | last 3: 13 Nov Dundalk (AW) (IRE) Flat 12f Standard 3/14 fig 59; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 1/14 fig 63; 25 Nov Dundalk (AW) (IRE) Flat 16f Standard 4/14 fig 54
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Robot Rock (hrs_53269181) | 4yo G | 127lb | OR 57 | draw 11 | jockey  | trainer A. J. Martin (14d 0/8) | headgear t | last run 2 days | form 806226 | MARKET 8.8% | 09:00 median 8.50 | Matchbook 8.60
    comment: Robot Rock is winless in his last six, with a sixth last time out just two days ago and a sixth four starts back, so he's hard to fancy under 127 lb. In his favour, he's run twice to finish second, two and three starts back, and has run over today's trip and going.
    DATA: model 7.1% | style Midfield (led 8% of runs) | runs in data 8 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 2/14 fig 55; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 2/13 fig 58; 9 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 6/12 fig 53
    DATA for: Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 58, 7 lb below field average; Official rating 57, 7 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Wandering Rocks (hrs_29906800) | 7yo G | 138lb | OR 68 | draw 15 | jockey Colin Keane | trainer William Durkan (14d 0/2) | headgear tv | last run 16 days | form 385564 | MARKET 7.6% | 09:00 median 8.00 | Matchbook 12.50
    DATA: model 6.3% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 9 Oct Dundalk Flat 12f Standard 5/7; 28 Oct Dundalk (AW) (IRE) Flat 12f Standard 6/13 fig 69; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 4/11 fig 66
    DATA for: Best recent form figure 69, 4 lb above field average
- Dancing Steve (hrs_412712174) | 5yo G | 132lb | OR 62 | draw 4 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 3/15) | headgear v | last run 21 days | form 106257 | MARKET 6.0% | 09:00 median 11.00 | Matchbook 14.50
    comment: Dancing Steve has run over today's trip and on this going, and a second three starts back shows some ability, but he comes here on the back of a seventh last time out and a fifth, so the form is drifting.
    DATA: model 8.4% | style Prominent (led 8% of runs) | runs in data 11 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 12f Standard 2/13 fig 66; 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/14 fig 60; 20 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 7/13 fig 57
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Trainer 20% wins (3/15), last 14 days; Has won at this trip or further
- Phlox (hrs_65745687) | 3yo F | 133lb | OR 67 | draw 9 | jockey Ben Coen | trainer J. P. Murtagh (14d 2/5) | headgear p (1st time) | last run 28 days | form 5644 | MARKET 5.2% | 09:00 median 13.00 | Matchbook 15.50
    comment: Phlox has finished fourth in her last two outings, a fourth last time out, and a fourth two starts back, and she has run over today's trip and going, but she is yet to win in her last four starts.
    DATA: model 7.3% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 13 Jul Killarney Flat 11.3f Good 6/9; 15 Aug Tramore Flat 12f Good To Yielding 4/6; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 4/10 fig 65
    DATA for: Trainer 40% wins (2/5), last 14 days; First-time headgear
- Palmezzano (hrs_46697357) | 4yo G | 142lb | OR 72 | draw 7 | jockey Mel Sheridan(7) | trainer Denis Gerard Hogan (14d 2/18) | headgear b | last run 2 days | form 461902 | MARKET 5.2% | 09:00 median 12.00 | Matchbook 17.50
    comment: The risk is the quick turnaround under 142 lb after an unplaced run and a ninth in the two starts before that.
    DATA: model 8.1% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 12f Standard 9/9 fig 57; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 10/11; 9 Dec Dundalk (AW) (IRE) Flat 12f Standard 2/8 fig 78
    DATA for: Best recent form figure 78, 13 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 72, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average
- A Pretty Penny (hrs_55764506) | 3yo F | 129lb | OR 63 | draw 10 | jockey Julian Pietropaolo(5) | trainer Mrs Deborah Cody (14d 0/0) | headgear - | last run 14 days | form 542184 | MARKET 4.0% | 09:00 median 17.00 | Matchbook 21.00
    comment: Fourth last time out and fresh enough after 14 days, she has run over today's trip and going and won three starts back, though an eighth two runs ago shows her consistency wobbles.
    DATA: model 7.1% | style Leader (led 43% of runs) | runs in data 9 | last 3: 15 Aug Tramore Flat 12f Good To Yielding 1/8; 16 Sep Clonmel Flat 9.8f Yielding 8/9; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 4/14 fig 61
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
- Limestone Red (hrs_35992551) | 6yo G | 132lb | OR 62 | draw 12 | jockey R. P. Cleary | trainer Tracey Collins (14d 0/1) | headgear p | last run 30 days | form 823573 | MARKET 3.9% | 09:00 median 17.00 | Matchbook 22.00
    comment: Winless in his last six, Limestone Red is hard to fancy, with a seventh and a fifth in the middle of that run, though he was third last time out and has run over today's trip and going before.
    DATA: model 5.9% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 4 Sep Down Royal Flat 12.9f Good 5/13; 28 Sep Down Royal Flat 11f Good To Yielding 7/14; 11 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 3/14 fig 64
- Walhaan (hrs_15441566) | 10yo G | 139lb | OR 69 | draw 13 | jockey Seamie Heffernan | trainer Ciaran Murphy (14d 0/6) | headgear - | last run 21 days | form 003064 | MARKET 3.2% | 09:00 median 19.00 | Matchbook 30.00
    comment: Walhaan comes here fresh enough after 21 days, a fourth last time out, and he has run over today's trip and on this going before.
    DATA: model 7.1% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 18 Oct Leopardstown (IRE) Flat 10f Good 10/15 fig 63; 11 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 6/14 fig 72; 20 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 4/13 fig 67
    DATA for: Best recent form figure 72, 7 lb above field average
    DATA against: Carries 6 lb more than average; Aged 10, older than most of this field
- Je Suis Celebre (hrs_60279975) | 4yo G | 131lb | OR 61 | draw 8 | jockey Gavin Ryan | trainer Eoin Christopher McCarthy (14d 0/6) | headgear - | last run 29 days | form 425808 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 44.00
    comment: Yet to win in his last six, Je Suis Celebre arrives off an eighth last time out and another eighth three starts back, though a second five starts back shows he can threaten.
    DATA: model 1.8% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 5 Oct Fairyhouse Hurdle 16f Good 7/11; 31 Oct Down Royal (IRE) Hurdle 17f Good 5/12; 12 Nov Thurles (IRE) Hurdle 16f Good 10/17 fig 91
- Raydamann (hrs_37316104) | 5yo G | 132lb | OR 62 | draw 2 | jockey Nina Doherty(10) | trainer Gordon Elliott (14d 11/80) | headgear p (1st time) | last run 153 days | form 60-600 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 44.00
    DATA: model 4.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 25 Apr Navan Flat 10.2f Good To Yielding 12/23; 9 Jun Sligo Hurdle 18f Yielding 1/10; 11 Jul Navan Flat 10.2f Good 10/11
    DATA for: First-time headgear
    DATA against: Returns from a 153-day break
- Cherry Hill Girl (hrs_54712357) | 3yo F | 137lb | OR 71 | draw 16 | jockey  | trainer A. Slattery (14d 0/6) | headgear t | last run 28 days | form 437005 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 44.00
    comment: Cherry Hill Girl is winless in her last six, but a fifth last time out and a third five starts back show she's still competitive, and she has run on today's going.
    DATA: model 4.2% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 11 Oct Naas Flat 10.7f Soft 10/11; 1 Nov Curragh (IRE) Flat 8f Yielding To Soft 15/21 fig 61; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/10 fig 64
    DATA for: Official rating 71, 7 lb above field average
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- Wolfpack (hrs_42944013) | 4yo G | 132lb | OR 62 | draw 14 | jockey J M Sheridan | trainer William Delahunty (14d 1/2) | headgear - | last run 157 days | form 09-495 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 90.00
    comment: Wolfpack was fifth last time out and has been winless in his last five, though a fourth three starts back shows he can get involved, and he has run over today's trip and going.
    DATA: model 2.2% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 26 May Dundalk Flat 8f Standard 4/10; 10 Jun Limerick Flat 12f Yielding 9/10; 7 Jul Tramore Flat 12f Good 5/6
    DATA against: Returns from a 157-day break
- Nita (hrs_52054079) | 6yo M | 124lb | OR 54 | draw 6 | jockey  | trainer G A Kingston (14d 0/2) | headgear p (1st time) | last run 7 days | form 30-000 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 70.00
    comment: Nita is hard to fancy, unplaced in her last four starts and winless in that spell, with a third five starts back her only bright spot. She is back quickly after seven days and has run over today's trip and going, but she carries 124 lb off an official mark of 54.
    DATA: model 3.1% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 7 Jun Navan Flat 13f Good 11/14; 21 Oct Navan (IRE) Flat 14f Yielding 10/23 fig 49; 4 Dec Newcastle (AW) Flat 10f Standard 13/14 fig 44
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Best recent form figure 49, 16 lb below field average; Official rating 54, 10 lb below field average; Poor recent finishing positions
