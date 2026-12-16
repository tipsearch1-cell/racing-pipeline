# Card review packet: Ayr, 2026-12-16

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
{"meeting": "ayr", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:15 Ayr | race_id rac_32307743481 | Racing TV EBF Junior 'National Hunt' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m0f0y | going Soft | Turf | 5 runners | rating band - | age 3yo
DATA pace: Unclear - Running styles known for only 1 of 5 runners.
- Nathan du Chenet (hrs_17395010801) | 3yo G | 154lb | OR - | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear - | last run 41 days | form 1 | MARKET 53.6% | 09:00 median 1.73 | Matchbook 1.79
    DATA: model 34.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newcastle NH Flat 17f Good 1/9 fig 101
    DATA for: Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Navy Seals (hrs_17395273637) | 3yo G | 154lb | OR - | draw 0 | jockey Toby Wynne | trainer Oliver Greenall & Josh Guerriero (14d 1/19) | headgear - | last run - days | form - | MARKET 15.9% | 09:00 median 5.50 | Matchbook 6.40
    comment: Navy Seals is an unexposed debutant with no recorded form to go on, so he's open to any amount of improvement. He carries 154 lb, and with nothing yet to judge him on, this first outing is all about learning.
    DATA: model 18.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Noble Max (hrs_17395011844) | 3yo G | 154lb | OR - | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear - | last run 41 days | form 4 | MARKET 12.8% | 09:00 median 7.00 | Matchbook 7.80
    comment: The main risk is that he's yet to win in recent form and that burden is considerable.
    DATA: model 21.8% | style Unknown | runs in data 1 | last 3: 5 Nov Newcastle NH Flat 17f Good 4/9 fig 93
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Nouvelle Histoire (hrs_17396111166) | 3yo F | 147lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Ruth Jefferson (14d 0/2) | headgear - | last run - days | form - | MARKET 9.0% | 09:00 median 10.00 | Matchbook 11.50
    comment: Nouvelle Histoire is unexposed on her debut with no previous form to go on, so she is open to any amount of improvement. She carries 147 lb and is yet to show what she can do.
    DATA: model 17.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Agafay (hrs_17395269465) | 3yo G | 154lb | OR - | draw 0 | jockey Danny McMenamin | trainer Warren Greatrex (14d 3/13) | headgear - | last run 35 days | form 7 | MARKET 8.7% | 09:00 median 10.00 | Matchbook 11.50
    comment: Agafay is unexposed after just one recent outing, a seventh last time out 35 days ago, so he's yet to win and there should be improvement to come. He carries 154 lb here, and the limited form leaves plenty to learn.
    DATA: model 8.2% | style Unknown | runs in data 1 | last 3: 11 Nov Bangor-on-Dee Hurdle 16.5f Good 7/7
    DATA for: Trainer 23% wins (3/13), last 14 days
    DATA against: Last-run finishing speed -4.0% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 12:45 Ayr | race_id rac_32307745418 | Racing TV Profits Returned To Racing EBF 'National Hunt' Novices' Hurdle Race (Qualifier) (GBB Race)
Hurdle | Class 4 | 2m0f0y | going Soft | Turf | 11 runners | rating band - | age 4-6yo
DATA pace: Even - Two likely leaders (Watery Borren, Mortgage Man). A fair, even gallop is most likely.
- Watery Borren (hrs_17393558945) | 5yo G | 160lb | OR 121 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear t | last run 40 days | form 1-13 | MARKET 46.2% | 09:00 median 1.73 | Matchbook 2.00
    DATA: model 31.8% | style Leader (led 72% of runs) | runs in data 2 | last 3: 22 Oct Carlisle Hurdle 17f Good 1/13 fig 126; 6 Nov Aintree Hurdle 17f Good To Soft 3/4 fig 106
    DATA for: Best recent form figure 126, 21 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Stroke Play (hrs_59710784) | 4yo F | 147lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Ruth Jefferson (14d 0/2) | headgear - | last run 364 days | form 1- | MARKET 24.0% | 09:00 median 3.25 | Matchbook 3.90
    DATA: model 6.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 364-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Fiyero (hrs_17396719235) | 5yo G | 154lb | OR - | draw 0 | jockey Ryan Mania | trainer Sandy Thomson (14d 0/12) | headgear - | last run 570 days | form 61- | MARKET 12.3% | 09:00 median 6.50 | Matchbook 7.80
    DATA: model 7.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Returns from a 570-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- El Gangster (hrs_59150623) | 5yo G | 154lb | OR - | draw 0 | jockey Danny McMenamin | trainer Donald Whillans (14d 0/7) | headgear - | last run 270 days | form 355- | MARKET 7.1% | 09:00 median 11.00 | Matchbook 13.50
    DATA: model 10.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 29 Jan Ayr NH Flat 16f Soft 5/7; 21 Mar Kelso NH Flat 16.2f Good To Soft 5/8
    DATA against: Returns from a 270-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Kingsman Mail (hrs_52056543) | 6yo G | 154lb | OR - | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 2/19) | headgear - | last run 28 days | form 2330-4 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 21.00
    DATA: model 9.4% | style Held up (led 3% of runs) | runs in data 4 | last 3: 23 Feb Ayr NH Flat 16f Soft 3/4; 2 Apr Kelso Hurdle 16.2f Good 10/10; 18 Nov Hexham Hurdle 16f Good To Soft 4/9 fig 97
    DATA against: Best recent form figure 97, 8 lb below field average
- Kapoutchino (hrs_17394720847) | 6yo G | 154lb | OR - | draw 0 | jockey Brian Hughes | trainer N. W. Alexander (14d 2/19) | headgear h (1st time) | last run 29 days | form 2-P | MARKET 1.6% | 09:00 median 41.00 | Matchbook 75.00
    DATA: model 3.8% | style Unknown | runs in data 1 | last 3: 17 Nov Carlisle Hurdle 17f Soft PU/10
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Ocean Den (hrs_17396992501) | 5yo G | 154lb | OR - | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/9) | headgear - | last run 227 days | form 543- | MARKET 1.3% | 09:00 median 51.00 | Matchbook 100.00
    DATA: model 7.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 227-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Borders Eagle (hrs_52056536) | 5yo G | 154lb | OR - | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 0/10) | headgear - | last run 580 days | form 5/4- | MARKET 0.8% | 09:00 median 81.00 | Matchbook 260.00
    DATA: model 7.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Returns from a 580-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Mortgage Man (hrs_64360905) | 4yo G | 154lb | OR - | draw 0 | jockey Callum Bewley | trainer Ewan Whillans (14d 0/10) | headgear - | last run 28 days | form 46 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 10.7% | style Leader (led 38% of runs) | runs in data 2 | last 3: 6 May Kelso NH Flat 16.2f Good 4/10; 18 Nov Hexham NH Flat 16f Good To Soft 6/7 fig 92
    DATA against: Best recent form figure 92, 13 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -4.3% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Saint Cunning (hrs_64590680) | 5yo G | 154lb | OR - | draw 0 | jockey Ben Smith(5) | trainer R. Mike Smith (14d 0/8) | headgear - | last run 35 days | form 556 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 370.00
    DATA: model 2.8% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 14 May Perth NH Flat 16.2f Good To Soft 5/8; 7 Jun Perth Hurdle 20.2f Good 5/7; 11 Nov Ayr Hurdle 16f Good 6/10
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Brand New Man (hrs_17396103865) | 4yo G | 154lb | OR - | draw 0 | jockey Jack Power(5) | trainer Jean McGregor (14d 0/2) | headgear - | last run 19 days | form 7-66 | MARKET 0.3% | 09:00 median 126.00 | Matchbook 1000.00
    DATA: model 4.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 27 Nov Musselburgh Hurdle 15.5f Soft 6/7
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 1:17 Ayr | race_id rac_32307747355 | Betting Oracle Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m4f110y | going Soft | Turf | 10 runners | rating band 0-110 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Lance Les Des (hrs_38884657) | 7yo G | 168lb | OR 110 | draw 0 | jockey Sean Quinlan | trainer N. W. Alexander (14d 2/19) | headgear - | last run 243 days | form 33212- | MARKET 19.9% | 09:00 median 4.33 | Matchbook 4.70 | CHECK (skip line 4.11)
    comment: Lance Les Des arrives in cracking form, runner-up last time out, a winner two starts back, and placed in each of his last five outings, with experience of today's going too. The one risk is a 243-day absence, plus 168 lb on his back.
    DATA: model 22.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 13 Feb Kelso Hurdle 16.2f Heavy 2/9; 6 Mar Ayr Hurdle 16f Soft 1/12; 17 Apr Ayr Hurdle 16f Soft 2/15
    DATA for: Official rating 110, 10 lb above field average; Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 10 lb more than average; Returns from a 243-day break; First run over fences in our data
- Buzz Iceclear (hrs_45855404) | 6yo G | 166lb | OR 108 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 3/19) | headgear - | last run 50 days | form 1386-6 | MARKET 19.1% | 09:00 median 4.33 | Matchbook 5.00
    comment: Buzz Iceclear has slipped from a win five starts back to a third four runs ago and sixth in each of his last two, and he returns after 50 days off.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 29 Jan Ayr Hurdle 24.3f Soft 8/13; 17 Mar Wetherby Hurdle 24.1f Good To Soft 6/10; 27 Oct Bangor-on-Dee Hurdle 23f Good 6/9 fig 97
    DATA for: Best recent form figure 97, 8 lb above field average; Official rating 108, 8 lb above field average
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Last-run finishing speed -3.8% vs that field (faded); Poor recent finishing positions; Carries 8 lb more than average; First run over fences in our data
- Society Soldier (hrs_40786410) | 6yo M | 166lb | OR 108 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear t | wind surgery | last run 53 days | form /313-U | MARKET 15.6% | 09:00 median 5.50 | Matchbook 6.00
    comment: The main risk is the unseated last time out, plus a 53-day break and 166 lb on her back.
    DATA: model 14.7% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 6 Mar Ayr Hurdle 20.5f Soft 1/5; 17 Apr Ayr Hurdle 24.3f Soft 3/15; 24 Oct Kelso Chase 23.5f Good UR/5
    DATA for: Official rating 108, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Kelvin Forlonge (hrs_45982230) | 6yo G | 164lb | OR 106 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear - | last run 337 days | form /5513- | MARKET 8.7% | 09:00 median 9.50 | Matchbook 11.00
    comment: The main risk is a 337-day absence, with 164 lb to carry as well.
    DATA: model 17.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 13 Jan Ayr Hurdle 24.3f Heavy 3/10
    DATA for: Official rating 106, 6 lb above field average; Last-run finishing speed +3.5% vs that field (finished strongly)
    DATA against: Carries 6 lb more than average; Returns from a 337-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Minella Mission (hrs_39699310) | 7yo G | 155lb | OR 97 | draw 0 | jockey Danny McMenamin | trainer D. J. Jeffreys (14d 0/5) | headgear - | last run 277 days | form 1/727- | MARKET 8.2% | 09:00 median 9.50 | Matchbook 12.50
    comment: Minella Mission is hard to fancy after a seventh last time out and a long 277 days off, though he has run on this going before and was second two starts back, a fair effort. Carrying 155 lb, he looks up against it.
    DATA: model 3.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Jan Cheltenham Hurdle 20.3f Good 7/7; 20 Feb Ffos Las Hurdle 15.8f Heavy 2/5; 14 Mar Fontwell Hurdle 17.7f Soft 7/11
    DATA against: Returns from a 277-day break; First run over fences in our data
- Super Gino (hrs_21652799) | 9yo G | 168lb | OR 110 | draw 0 | jockey Kielan Woods | trainer Ruth Jefferson (14d 0/2) | headgear - | last run 1180 days | form 41F3F/ | MARKET 7.3% | 09:00 median 12.00 | Matchbook 13.00
    comment: Lightly raced and unexposed, Super Gino fell last time out and three starts back, but he was third two starts ago and won four starts back. He returns after 1180 days off and carries 168 lb, so there could be more to come.
    DATA: model 8.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 110, 10 lb above field average
    DATA against: Carries 10 lb more than average; Returns from a 1180-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Jirko (hrs_38884650) | 7yo G | 142lb | OR 83 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 2/19) | headgear p | last run 39 days | form 3U-FU5 | MARKET 6.8% | 09:00 median 13.00 | Matchbook 13.50
    comment: Jirko is hard to fancy, having unseated, fallen and unseated again in three of his last four outings before a fifth last time out, and he is winless in recent starts. In his favour, he has run over today's trip and going, and a third five starts back shows a better side.
    DATA: model 5.8% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 13 May Perth Chase 23.8f Good To Soft F/8; 31 Oct Ayr Chase 24f Good To Soft UR/11; 7 Nov Kelso Chase 23.5f Good 5/5 fig 73
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 73, 16 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Official rating 83, 17 lb below field average; Race comments mention jumping mistakes in 5 of its last 5 runs; Fell or unseated in 3 of its last 5 jumps runs
- Nights In Venice (hrs_24277253) | 10yo G | 147lb | OR 89 | draw 0 | jockey Craig Nichol | trainer Donald Whillans (14d 0/7) | headgear t | last run 46 days | form 4212-9 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.00
    comment: Beaten into ninth last time out after a promising run of a second two starts back and a win three starts back, Nights In Venice has had 46 days off and carries 147 lb, which is a hard sell.
    DATA: model 10.6% | style Held up (led 3% of runs) | runs in data 5 | last 3: 6 Mar Ayr Chase 24.1f Soft 1/6; 2 Apr Kelso Chase 21.6f Good 2/10; 31 Oct Ayr Chase 24f Good To Soft 9/11
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average
    DATA against: Official rating 89, 11 lb below field average; Aged 10, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Carcaci Castle (hrs_25026316) | 10yo G | 156lb | OR 98 | draw 0 | jockey Ryan Mania | trainer Sandy Thomson (14d 0/12) | headgear v (1st time) | last run 19 days | form 72P-53 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 17.00
    comment: Carcaci Castle arrives fit after a third last time out, just 19 days ago, and he has run over today's trip and going before.
    DATA: model 5.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 29 Jan Ayr Chase 16.5f Soft PU/11; 6 Nov Hexham Chase 15.5f Good 5/7 fig 97; 27 Nov Musselburgh Chase 20.5f Good To Soft 3/6 fig 93
    DATA for: Best recent form figure 97, 8 lb above field average; First-time headgear
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Pulled up in 1 of its last 3 jumps runs; Aged 10, older than most of this field
- Wherearethejudges (hrs_51618595) | 6yo G | 153lb | OR 95 | draw 0 | jockey Callum Bewley | trainer Daragh Bourke (14d 0/6) | headgear p (1st time) | last run 84 days | form /58P-P | MARKET 1.7% | 09:00 median 34.00 | Matchbook 130.00
    comment: Pulled up in each of his last two starts after an eighth three starts back and a fifth four starts back, Wherearethejudges is winless in recent runs and returns after 84 days off.
    DATA: model 2.6% | style Held up (led 4% of runs) | runs in data 3 | last 3: 2 Jan Ayr Hurdle 20.5f Soft 8/11; 16 Feb Carlisle Hurdle 19.3f Good To Soft PU/10; 23 Sep Perth Chase 20.1f Good PU/9
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Official rating 95, 5 lb below field average; Poor recent finishing positions; Pulled up in 2 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 1:48 Ayr | race_id rac_32307749292 | RMG Proudly Supports Teenage Cancer Trust EBF Mares' 'National Hunt' Novices' Hurdle Race (EBF Mares' NH Novices' Hurdle Series Qualifier) (GBB Race)
Hurdle | Class 4 | 2m5f91y | going Soft | Turf | 4 runners | rating band - | age 4yo+
DATA pace: Lone leader - Galatrona is the only habitual front-runner and may be allowed an easy lead.
- Galatrona (hrs_60787685) | 5yo M | 161lb | OR - | draw 0 | jockey Brian Hughes | trainer Charlie Longsdon (14d 5/14) | headgear - | last run 29 days | form 211-1 | MARKET 86.1% | 09:00 median 1.07 | Matchbook 1.11
    DATA: model 56.0% | style Leader (led 38% of runs) | runs in data 2 | last 3: 16 Mar Ffos Las NH Flat 15.8f Soft 1/5; 17 Nov Carlisle Hurdle 20f Good To Soft 1/14 fig 118
    DATA for: Trainer 36% wins (5/14), last 14 days; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Loveatfirstglance (hrs_47985651) | 6yo M | 154lb | OR - | draw 0 | jockey Jamie Hamilton | trainer Ruth Jefferson (14d 0/2) | headgear - | last run 585 days | form 34/2- | MARKET 8.3% | 09:00 median 10.00 | Matchbook 13.50
    DATA: model 14.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 585-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Miss Mac (hrs_48953156) | 6yo M | 154lb | OR - | draw 0 | jockey Sean Quinlan | trainer Iain Jardine (14d 2/12) | headgear p | last run 611 days | form 753/ | MARKET 4.1% | 09:00 median 17.00 | Matchbook 38.00
    DATA: model 14.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 611-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Boston Queen (hrs_53539668) | 5yo M | 154lb | OR 75 | draw 0 | jockey Conor Rabbitt(3) | trainer William Young Jnr (14d 0/1) | headgear - | last run 35 days | form -BP6P5 | MARKET 1.5% | 09:00 median 41.00 | Matchbook 110.00
    DATA: model 14.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 24 Sep Perth Hurdle 16.2f Good 6/9; 4 Oct Kelso Hurdle 20.9f Good To Firm PU/8; 11 Nov Ayr Hurdle 19.5f Good 5/10 fig 74
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly)
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 2 of its last 5 jumps runs

## 2:23 Ayr | race_id rac_32307751229 | One Place. Every Race. Head To racingtv.com Handicap Hurdle Race
Hurdle | Class 4 | 2m5f91y | going Soft | Turf | 14 runners | rating band 0-120 | age 3yo+
DATA pace: Lone leader - Allfor is the only habitual front-runner and may be allowed an easy lead.
- Captain Butler (hrs_32780083) | 8yo G | 168lb | OR 119 | draw 0 | jockey Danny McMenamin | trainer Ruth Jefferson (14d 0/2) | headgear - | last run 243 days | form 6454P- | MARKET 19.5% | 09:00 median 4.00 | Matchbook 4.80 | CHECK (skip line 3.80)
    comment: Fitted by a long 243-day break and pulled up last time out, Captain Butler is yet to win in his last five, but a fourth two starts back and a fifth before that show he is competitive, and he has run over today's trip and going.
    DATA: model 13.7% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 17 Jan Haydock Hurdle 15.7f Good To Soft 5/8; 21 Mar Kelso Hurdle 20.9f Good To Soft 4/14; 17 Apr Ayr Hurdle 21.4f Soft PU/11
    DATA for: Official rating 119, 15 lb above field average
    DATA against: Carries 15 lb more than average; Returns from a 243-day break; Pulled up in 1 of its last 4 jumps runs
- Allfor (hrs_51341493) | 5yo G | 156lb | OR 107 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear - | wind surgery | last run 35 days | form /624-5 | MARKET 15.6% | 09:00 median 5.00 | Matchbook 6.00
    comment: Allfor is winless in his last four, though a second three starts back sits alongside a fourth two runs ago and a fifth last time out, and he has run over today's trip and going before.
    DATA: model 6.9% | style Leader (led 29% of runs) | runs in data 4 | last 3: 6 Mar Ayr Hurdle 16f Soft 2/12; 18 Apr Ayr Hurdle 21.4f Heavy 4/8; 11 Nov Ayr Hurdle 20.5f Good 5/9 fig 103
    DATA for: Pace: may get an uncontested lead
- The Jeweller's Pet (hrs_35243264) | 7yo G | 145lb | OR 96 | draw 0 | jockey Joe Williamson | trainer Ian Duncan (14d 0/4) | headgear v (1st time) | last run 35 days | form 432-84 | MARKET 12.1% | 09:00 median 6.50 | Matchbook 7.80
    comment: Winless in his last five, The Jeweller's Pet was fourth last time out after an eighth two starts back, and 35 days off the track is a slight concern, as is 145 lb off 96.
    DATA: model 5.7% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 23 Feb Ayr Hurdle 20.5f Soft 2/11; 20 Oct Hexham Hurdle 20f Good 8/9 fig 90; 11 Nov Ayr Hurdle 20.5f Good 4/9 fig 92
    DATA for: Carries 8 lb less than average; First-time headgear
    DATA against: Best recent form figure 92, 10 lb below field average; Official rating 96, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Fox's Fancy (hrs_33478865) | 8yo M | 162lb | OR 113 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear - | last run 39 days | form 451P-8 | MARKET 10.9% | 09:00 median 7.00 | Matchbook 8.80
    comment: Fox's Fancy has a win three starts back, but she was eighth last time out and pulled up the run before, so the form is patchy.
    DATA: model 9.2% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 7 Mar Ayr Hurdle 21.4f Soft 1/4; 18 Apr Ayr Hurdle 24.3f Heavy PU/9; 7 Nov Kelso Hurdle 21f Good 8/11 fig 110
    DATA for: Best recent form figure 110, 8 lb above field average; Official rating 113, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average; Pulled up in 1 of its last 4 jumps runs
- Heart Over Head (hrs_39392073) | 7yo G | 159lb | OR 110 | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 6/33) | headgear t | last run 33 days | form 108-70 | MARKET 8.5% | 09:00 median 9.00 | Matchbook 11.50
    comment: Heart Over Head has run over today's trip and going and won five starts back, but he's been unplaced last time out and a seventh and eighth before that, so the form has tailed off.
    DATA: model 5.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 17 Mar Wetherby Hurdle 24.1f Good To Soft 8/10; 28 Oct Newton Abbot Hurdle 21.5f Good To Soft 7/7; 13 Nov Cheltenham Hurdle 21f Good 17/18
    DATA for: Official rating 110, 6 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -3.8% vs that field (faded); Poor recent finishing positions; Carries 6 lb more than average
- Coylton King (hrs_48644561) | 6yo G | 142lb | OR 91 | draw 0 | jockey Charlie Maggs | trainer Ian Duncan (14d 0/4) | headgear - | last run 238 days | form F6U29- | MARKET 6.0% | 09:00 median 13.00 | Matchbook 16.50
    comment: Coylton King has been off for 238 days and was only ninth last time out, though he was second two starts back and has run on today's going before.
    DATA: model 7.9% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 10 Feb Ayr Hurdle 24.3f Soft UR/9; 7 Mar Ayr Hurdle 24.3f Soft 2/6; 22 Apr Perth Hurdle 23.9f Good 9/10
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 91, 13 lb below field average; Last-run finishing speed -8.4% vs that field (faded); Returns from a 238-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 2 of its last 5 jumps runs
- Whathaveyou (hrs_40996900) | 7yo G | 157lb | OR 108 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 2/19) | headgear t | last run 309 days | form 4/753- | MARKET 4.9% | 09:00 median 15.00 | Matchbook 21.00
    comment: Whathaveyou signed off with a third last time out, but that came 309 days ago, and he is yet to win in his last four starts, with a fifth and a seventh before it.
    DATA: model 6.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 2 Jan Ayr Hurdle 16f Soft 5/13; 10 Feb Ayr Hurdle 20.5f Soft 3/9
    DATA against: Returns from a 309-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Hay Meadow (hrs_39827214) | 6yo M | 167lb | OR 118 | draw 0 | jockey Gregor Walkingshaw(7) | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear t | last run 367 days | form /4615- | MARKET 4.7% | 09:00 median 15.00 | Matchbook 22.00
    comment: The main risk is a 367-day absence, and she carries 167 lb off an official mark of 118.
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 118, 14 lb above field average
    DATA against: Carries 14 lb more than average; Returns from a 367-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- So Many Roads (hrs_28248696) | 9yo G | 144lb | OR 95 | draw 0 | jockey Jamie Hamilton | trainer Donald Whillans (14d 0/7) | headgear t | last run 266 days | form 73154- | MARKET 4.6% | 09:00 median 17.00 | Matchbook 22.00
    comment: He returns after 266 days off, which is a big ask, and a fourth last time out followed a fifth, so the form has cooled since a win three starts back.
    DATA: model 11.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Jan Ayr Hurdle 20.5f Soft 1/19; 10 Feb Ayr Hurdle 20.5f Soft 5/9; 25 Mar Hexham Hurdle 20.1f Soft 4/14
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Official rating 95, 9 lb below field average; Returns from a 266-day break
- Coconut Splash (hrs_18240516) | 11yo G | 154lb | OR 105 | draw 0 | jockey Mr Kit Alexander(5) | trainer N. W. Alexander (14d 2/19) | headgear v | last run 270 days | form 66826- | MARKET 4.0% | 09:00 median 19.00 | Matchbook 25.00
    DATA: model 8.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 29 Jan Ayr Hurdle 20.5f Soft 8/11; 6 Mar Ayr Hurdle 20.5f Soft 2/10; 21 Mar Kelso Hurdle 20.9f Good To Soft 6/14
    DATA against: Returns from a 270-day break; Aged 11, older than most of this field
- Kingston Bridge (hrs_32751110) | 8yo G | 150lb | OR 101 | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 0/10) | headgear p (1st time) | last run 37 days | form 9608/9 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 38.00
    comment: The risk is form that reads poorly: winless in his last five, including a ninth last time out and an eighth before that.
    DATA: model 4.2% | style Unknown | runs in data 1 | last 3: 9 Nov Carlisle Hurdle 17f Good To Soft 9/14
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- El Jefe (hrs_19768658) | 9yo G | 148lb | OR 99 | draw 0 | jockey Conor Rabbitt(3) | trainer Andrew Hamilton (14d 0/1) | headgear ht | last run 84 days | form 3464-P | MARKET 2.6% | 09:00 median 29.00 | Matchbook 38.00
    comment: El Jefe was pulled up last time out and has been off for 84 days, with a fourth two starts back his best recent effort since a third five starts back.
    DATA: model 5.6% | style Held up (led 3% of runs) | runs in data 6 | last 3: 23 Feb Ayr Hurdle 20.5f Soft 6/11; 7 Mar Ayr Hurdle 16f Soft 4/7; 23 Sep Perth Hurdle 16.2f Good PU/10
    DATA for: Carries 5 lb less than average
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Rock On Max (hrs_51341353) | 5yo G | 142lb | OR 88 | draw 0 | jockey Toby Wynne | trainer R. Mike Smith (14d 0/8) | headgear - | last run 348 days | form 4/667- | MARKET 2.2% | 09:00 median 34.00 | Matchbook 46.00
    comment: Rock On Max is hard to fancy, winless in his last four with a seventh last time out, a sixth two starts back and another sixth three starts back, and he returns after 348 days off.
    DATA: model 1.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 2 Jan Ayr Hurdle 20.5f Soft 7/11
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 88, 16 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Returns from a 348-day break; Lightly raced: 1 run in our data, so the model has little to go on
- City Derby (hrs_20664966) | 10yo G | 151lb | OR 102 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/9) | headgear p | last run 478 days | form /0P52- | MARKET 1.5% | 09:00 median 34.00 | Matchbook 130.00
    comment: City Derby was second last time out, with a fifth two starts back, but he's yet to win in his last four and comes back after 478 days off.
    DATA: model 5.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 478-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 2:58 Ayr | race_id rac_32307753166 | Racing TV Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m0f110y | going Soft | Turf | 7 runners | rating band 0-120 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (From The Clouds, Netywell, Platin Moon). A contested lead should set things up for horses coming from behind.
- Platin Moon (hrs_48323296) | 5yo G | 151lb | OR 103 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 2/19) | headgear - | last run 46 days | form 131P-3 | MARKET 29.9% | 09:00 median 3.00 | Matchbook 3.20 | CHECK (skip line 2.85)
    comment: Against that, he was third last time out, was a winner three starts back, and has run over today's trip and going.
    DATA: model 15.9% | style Leader (led 63% of runs) | runs in data 5 | last 3: 6 Mar Ayr Hurdle 16f Soft 1/7; 23 Apr Perth Hurdle 20.2f Good PU/8; 31 Oct Ayr Chase 16.5f Good To Soft 3/5 fig 100
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Official rating 103, 11 lb below field average; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Soft Risk (hrs_24568775) | 10yo G | 169lb | OR 121 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 3/14) | headgear - | last run 303 days | form 221/7- | MARKET 20.3% | 09:00 median 4.33 | Matchbook 4.80
    DATA: model 14.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 16 Feb Carlisle Chase 15.9f Good To Soft 7/7
    DATA for: Official rating 121, 7 lb above field average; Trainer 21% wins (3/14), last 14 days; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 7 lb more than average; Returns from a 303-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Westoftignes (hrs_54494734) | 7yo G | 159lb | OR 111 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 2/44) | headgear - | last run 71 days | form 421-07 | MARKET 17.3% | 09:00 median 5.00 | Matchbook 5.60
    comment: Westoftignes was only seventh last time out and unplaced the run before, so the win three starts back looks a while ago, and a 71-day break plus a yard going 2 from 44 make him hard to fancy at 159 lb. In his favour, he has run over today's trip and going before.
    DATA: model 10.7% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 17 Mar Wexford Hurdle 16f Soft 1/10; 27 Jul Galway Hurdle 16.6f Good 13/20; 6 Oct Galway Chase 18.2f Yielding To Soft 7/8
    DATA for: Has won at this trip or further
- Netywell (hrs_24028746) | 9yo G | 162lb | OR 114 | draw 0 | jockey Patrick Wadge | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear - | last run 284 days | form 8F843- | MARKET 10.0% | 09:00 median 9.00 | Matchbook 9.60
    comment: The risk is a 284-day absence, and he carries 162 lb.
    DATA: model 24.1% | style Leader (led 38% of runs) | runs in data 2 | last 3: 29 Jan Ayr Chase 16.5f Soft 4/11; 7 Mar Ayr Chase 16.5f Soft 3/5
    DATA against: Returns from a 284-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- From The Clouds (hrs_28903798) | 9yo G | 164lb | OR 116 | draw 0 | jockey Jack Power(5) | trainer Lucinda Russell & Michael Scudamore (14d 3/39) | headgear t | wind surgery | last run 53 days | form /246-3 | MARKET 8.6% | 09:00 median 10.00 | Matchbook 11.50
    comment: The main risk is a 53-day absence, with 164 lb on his back.
    DATA: model 14.2% | style Leader (led 54% of runs) | runs in data 3 | last 3: 13 Jan Ayr Chase 16.5f Heavy 4/5; 10 Feb Ayr Chase 16.5f Soft 6/6; 24 Oct Kelso Chase 17f Good 3/4 fig 106
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Pace: likely to be taken on for the lead
- Ninna Collina (hrs_47161331) | 5yo M | 167lb | OR 119 | draw 0 | jockey Sean Quinlan | trainer Jedd O'Keeffe (14d 0/4) | headgear - | last run 21 days | form /111-F | MARKET 7.8% | 09:00 median 11.00 | Matchbook 13.00
    comment: The main risk is that fall, plus 167 lb on her back.
    DATA: model 7.9% | style Unknown | runs in data 1 | last 3: 25 Nov Wetherby Chase 15f Good F/6
    DATA for: Official rating 119, 5 lb above field average
    DATA against: Carries 5 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Shillanavogy (hrs_28903756) | 8yo G | 162lb | OR 114 | draw 0 | jockey Craig Nichol | trainer Warren Greatrex (14d 3/13) | headgear - | last run 530 days | form 32/11- | MARKET 6.2% | 09:00 median 13.00 | Matchbook 17.50
    comment: Shillanavogy arrives in cracking form, a winner last time out and again two starts back, and he has run over today's trip and going, but a 530-day absence and a 162 lb burden temper the enthusiasm for a midfield-rated gelding.
    DATA: model 13.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 23% wins (3/13), last 14 days
    DATA against: Returns from a 530-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 3:32 Ayr | race_id rac_32307755103 | Racing TV Is The Home Of Live Racing Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 4 | 2m0f0y | going Soft | Turf | 8 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 0 of 8 runners.
- Contain Yourself (hrs_17394679127) | 4yo G | 163lb | OR - | draw 0 | jockey Brian Hughes | trainer Charlie Longsdon (14d 5/14) | headgear - | last run 45 days | form 2-1 | MARKET 39.8% | 09:00 median 2.10 | Matchbook 2.36
    DATA: model 17.1% | style Unknown | runs in data 1 | last 3: 1 Nov Carlisle NH Flat 17f Good To Soft 1/7 fig 114
    DATA for: Trainer 36% wins (5/14), last 14 days; Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Dennehys Cross (hrs_17396444926) | 5yo G | 156lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 6/33) | headgear - | last run 262 days | form 1- | MARKET 21.2% | 09:00 median 4.00 | Matchbook 4.40
    comment: Dennehys Cross won last time out, his only recent run, but he returns after 262 days off and carries 156 lb. He's lightly raced and open to improvement, though that long absence raises fitness questions.
    DATA: model 11.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 262-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Ardamine Park (hrs_17396993544) | 4yo G | 156lb | OR - | draw 0 | jockey Mr Oran McGill(5) | trainer Noel C. Kelly (14d 0/7) | headgear - | last run 248 days | form P3- | MARKET 14.0% | 09:00 median 6.00 | Matchbook 6.80
    comment: Lightly raced and unexposed, Ardamine Park was third last time out after being pulled up two starts back, and there should be more to come from the gelding. He returns after 248 days off, which is a long break, and carries 156 lb.
    DATA: model 11.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 248-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Baz And Stokes (hrs_17396219638) | 5yo G | 156lb | OR - | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 0/9) | headgear - | last run 269 days | form P1- | MARKET 6.7% | 09:00 median 12.00 | Matchbook 15.00
    comment: Won last time out after being pulled up two starts back, but Baz And Stokes returns from 269 days off, so fitness is the question. Lightly raced and unexposed, the gelding could have more to offer, though he carries 156 lb.
    DATA: model 11.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 269-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Double Barrel (hrs_17396220681) | 4yo G | 156lb | OR - | draw 0 | jockey Craig Nichol | trainer Donald Whillans (14d 0/7) | headgear - | last run - days | form - | MARKET 6.2% | 09:00 median 15.00 | Matchbook 15.00
    comment: Unexposed and open to improvement, Double Barrel has no recorded form to go on, so this is a debut for the gelding. He carries 156 lb, and he is one to learn about rather than lean on.
    DATA: model 11.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sea Loch (hrs_17396222767) | 4yo G | 156lb | OR - | draw 0 | jockey Mr Kit Alexander(5) | trainer N. W. Alexander (14d 2/19) | headgear - | last run - days | form - | MARKET 5.2% | 09:00 median 17.00 | Matchbook 18.00
    comment: Unraced and open to improvement, Sea Loch is a blank canvas on debut, so there's no form to lean on. The gelding is unexposed and carries 156 lb, with plenty to learn on his first outing.
    DATA: model 11.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Youre A Wizard (hrs_17396224853) | 4yo G | 156lb | OR - | draw 0 | jockey Conor O'Farrell | trainer John Dawson (14d 0/3) | headgear - | last run - days | form - | MARKET 5.0% | 09:00 median 17.00 | Matchbook 19.50
    comment: Youre A Wizard is unexposed with no recorded form to lean on, so this is a debut or near-debut assignment where any improvement is untapped. He carries 156 lb, and he has to prove himself on the day.
    DATA: model 11.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mark (hrs_17396188348) | 4yo G | 156lb | OR - | draw 0 | jockey Bruce Lynn | trainer Eloise Quayle (14d 0/1) | headgear - | last run - days | form - | MARKET 1.9% | 09:00 median 34.00 | Matchbook 100.00
    comment: Mark is an unexposed debutant with no recorded form to go on, so he is open to improvement and the unknown is the main angle. He carries 156 lb, and he is yet to show what he can do.
    DATA: model 11.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
