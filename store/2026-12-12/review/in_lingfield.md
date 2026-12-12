# Card review packet: Lingfield, 2026-12-12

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
{"meeting": "lingfield", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:40 Lingfield | race_id rac_32307389010 | Sky Sports Racing Virgin 512 Conditional Jockeys' Handicap Steeple Chase
Chase | Class 5 | 2m4f0y | going Good To Soft | Turf | 9 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Vendant is the only habitual front-runner and may be allowed an easy lead.
- Ronnies Reflection (hrs_38667237) | 8yo G | 153lb | OR 83 | draw 0 | jockey Toby McCain-Mitchell | trainer Ben Case (14d 1/6) | headgear t | last run 260 days | form P2235- | MARKET 32.7% | 09:00 median 2.63 | Matchbook 2.88
    comment: The main risk is a 260-day absence, and a weight of 153 lb adds to that.
    DATA: model 28.3% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 24 Feb Leicester Chase 22.7f Soft 2/7; 6 Mar Leicester Chase 22.7f Good To Soft 3/6; 27 Mar Fontwell Chase 21.6f Good To Soft 5/5
    DATA for: Good recent finishing positions
    DATA against: Last-run finishing speed -5.2% vs that field (faded); Returns from a 260-day break
- Elpologreg (hrs_33790855) | 7yo G | 142lb | OR 71 | draw 0 | jockey Benjamin Macey | trainer Seamus Mullins (14d 2/8) | headgear - | last run 27 days | form P/2-P5 | MARKET 18.7% | 09:00 median 4.50 | Matchbook 5.10
    comment: Elpologreg is hard to fancy, winless in his last four with a pulled up two starts back and another four starts back, though a fifth last time out and a second three starts back show some life. He has run over today's trip and going, and 142 lb looks a stiff ask.
    DATA: model 8.6% | style Unknown | runs in data 2 | last 3: 21 Oct Fontwell Chase 26f Soft PU/8; 15 Nov Fontwell Chase 21.5f Soft 5/9 fig 60
    DATA for: Trainer 25% wins (2/8), last 14 days; Carries 12 lb less than average
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Official rating 71, 12 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Lily Grace (hrs_33743962) | 8yo M | 142lb | OR 71 | draw 0 | jockey Murray Dodd(3) | trainer Venetia Williams (14d 3/22) | headgear - | last run 27 days | form 0550-5 | MARKET 13.9% | 09:00 median 6.00 | Matchbook 6.80
    comment: Lily Grace is hard to fancy, winless in her last five starts with a fifth last time out, an unplaced run two starts back, and a further fifth three starts back.
    DATA: model 8.6% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 9 Mar Stratford Hurdle 22f Soft 5/9; 12 Apr Ffos Las Hurdle 20f Good To Soft 10/12; 15 Nov Fontwell Hurdle 21.5f Soft 5/8
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 71, 12 lb below field average; First run over fences in our data
- King of Brazil (hrs_23906085) | 9yo G | 163lb | OR 93 | draw 0 | jockey Shane Quinlan | trainer Katy Price (14d 0/1) | headgear tb | last run 388 days | form 35/P5- | MARKET 12.0% | 09:00 median 7.00 | Matchbook 8.20
    comment: The one big risk is a 388-day layoff, with a fifth last time out and a pulled up two starts back.
    DATA: model 9.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 93, 10 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 388-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Vendant (hrs_29816059) | 8yo G | 151lb | OR 81 | draw 0 | jockey Freddie Mitchell | trainer Richard Rowe (14d 0/2) | headgear - | last run 27 days | form P/2F-7 | MARKET 10.4% | 09:00 median 8.50 | Matchbook 8.80
    DATA: model 16.8% | style Leader (led 38% of runs) | runs in data 3 | last 3: 27 Mar Fontwell Hurdle 21.7f Good To Soft 2/7; 8 Apr Fontwell Hurdle 25.8f Good To Soft F/4; 15 Nov Fontwell Hurdle 21.5f Soft 7/8
    DATA for: Pace: may get an uncontested lead
    DATA against: Fell or unseated in 1 of its last 3 jumps runs; First run over fences in our data
- Just Forty (hrs_50188033) | 5yo G | 168lb | OR 98 | draw 0 | jockey Cian Murphy(7) | trainer Michael Madgwick (14d 0/1) | headgear - | last run 58 days | form 25PP-P | MARKET 5.4% | 09:00 median 15.00 | Matchbook 19.00
    comment: Just Forty has been pulled up in his last three outings, and a second five starts back is his best finish in that spell, so he returns after 58 days off, yet to win in recent form, carrying 168 lb off an official mark of 98, and still looks unexposed.
    DATA: model 10.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 12 Jan Hereford Chase 20.9f Soft PU/11; 15 Oct Fontwell Hurdle 21.5f Good To Soft PU/6
    DATA for: Official rating 98, 15 lb above field average
    DATA against: Carries 14 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 2 of its last 2 jumps runs
- Fourtwofour (hrs_51865926) | 5yo G | 156lb | OR 86 | draw 0 | jockey Chad Bament | trainer Karen Jewell (14d 0/0) | headgear h (1st time) | last run 232 days | form 003PP- | MARKET 3.6% | 09:00 median 21.00 | Matchbook 30.00
    comment: Fourtwofour is yet to win in his last five starts and was pulled up in his last two, though a third three starts back shows a glimmer; he returns after 232 days off, carrying 156 lb, so he looks unexposed and open to improvement.
    DATA: model 5.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 24 Apr Fontwell Chase 19.5f Good PU/12
    DATA for: First-time headgear
    DATA against: Returns from a 232-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Sopran Thor (hrs_20308155) | 11yo G | 168lb | OR 98 | draw 0 | jockey Joe Anderson | trainer Louise Allan (14d 0/2) | headgear p | last run 26 days | form 4/3-P4 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 5.1% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 28 Oct Huntingdon Chase 20f Good PU/9; 16 Nov Plumpton Chase 25.5f Good 4/5
    DATA for: Official rating 98, 15 lb above field average
    DATA against: Last-run finishing speed -12.4% vs that field (faded); Carries 14 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Aged 11, older than most of this field
- Getaway Tothe Wood (hrs_28294665) | 11yo G | 142lb | OR 64 | draw 0 | jockey Cameron Johnstone-Baker(5) | trainer Sarah Robinson (14d 0/0) | headgear - | last run 741 days | form 0PB6P/ | MARKET 1.2% | 09:00 median 81.00 | Matchbook 130.00
    comment: Getaway Tothe Wood returns after 741 days off, having been pulled up last time out and a sixth two starts back, so he's unexposed and open to improvement at 142 lb, though he's yet to win in his recent form.
    DATA: model 6.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 64, 19 lb below field average; Returns from a 741-day break; Lightly raced: 0 runs in our data, so the model has little to go on; Aged 11, older than most of this field

## 12:12 Lingfield | race_id rac_32307390947 | Cancerbusters Den And Taz Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m0f0y | going Good To Soft | Turf | 17 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Lord Melbourne (hrs_37150911) | 6yo G | 160lb | OR - | draw 0 | jockey Stan Sheppard | trainer Ralph Beckett (14d 1/9) | headgear - | last run 35 days | form - | MARKET 34.5% | 09:00 median 2.25 | Matchbook 2.60
    DATA: model 8.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 29 Aug Goodwood Flat 12f Soft 4/9; 10 Oct York Flat 10.3f Soft 3/18; 7 Nov Doncaster Flat 12f Good To Soft 9/23 fig 97
    DATA against: First run over hurdles in our data
- Willow Tide (hrs_17394113821) | 5yo G | 160lb | OR - | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 5/32) | headgear - | last run 27 days | form F1-64 | MARKET 24.0% | 09:00 median 3.00 | Matchbook 4.10
    DATA: model 7.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 22 Oct Ffos Las NH Flat 16f Soft 6/6 fig 91; 15 Nov Cheltenham NH Flat 16.5f Good 4/10
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Tiger (hrs_50875055) | 4yo G | 160lb | OR - | draw 0 | jockey Tom Cannon | trainer Lucy Wadham (14d 1/4) | headgear - | last run 50 days | form - | MARKET 7.0% | 09:00 median 12.00 | Matchbook 12.50
    DATA: model 6.8% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 30 Aug Beverley Flat 9.9f Heavy 8/10; 27 Sep Epsom Downs Flat 12f Good 12/13; 23 Oct Wolverhampton (AW) Flat 9.5f Standard 2/12 fig 82
    DATA against: First run over hurdles in our data
- The Noble Butler (hrs_61750157) | 5yo G | 160lb | OR - | draw 0 | jockey Adam Wedge | trainer Emma Lavelle (14d 1/15) | headgear - | last run 40 days | form 4-5 | MARKET 6.6% | 09:00 median 10.00 | Matchbook 16.00
    DATA: model 7.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 26 Feb Taunton NH Flat 16.5f Good To Soft 4/12; 2 Nov Southwell Hurdle 16f Good 5/14 fig 88
    DATA against: Best recent form figure 88, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Pitch And Toss (hrs_50906303) | 5yo G | 160lb | OR - | draw 0 | jockey Lorcan Williams | trainer Dan Skelton (14d 21/85) | headgear - | last run 38 days | form 16-8 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 14.00
    DATA: model 9.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 2 Feb Kempton NH Flat 16f Good To Soft 6/14; 4 Nov Chepstow Hurdle 19.5f Good To Soft 8/14 fig 95
    DATA for: Trainer 25% wins (21/85), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Uncle Scrooge (hrs_17394064800) | 5yo G | 160lb | OR - | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 5/14) | headgear - | last run 16 days | form /P2-84 | MARKET 5.1% | 09:00 median 13.00 | Matchbook 20.00
    DATA: model 5.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 21 Oct Fontwell Hurdle 19f Soft 8/11; 26 Nov Lingfield Hurdle 16f Good 4/8 fig 90
    DATA for: Trainer 36% wins (5/14), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- Big John Ollie (hrs_57758435) | 5yo G | 160lb | OR - | draw 0 | jockey Jack Andrews | trainer Dan Skelton (14d 21/85) | headgear - | last run 24 days | form 32-06 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 34.00
    DATA: model 4.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 27 Jan Chepstow NH Flat 16.1f Soft 2/10; 1 Nov Worcester Hurdle 16f Good To Soft 11/16 fig 95; 18 Nov Ffos Las Hurdle 20f Good To Soft 6/12 fig 94
    DATA for: Trainer 25% wins (21/85), last 14 days
    DATA against: Race comments mention jumping mistakes in 2 of its last 2 runs
- Le Lempriere (hrs_63000483) | 4yo G | 160lb | OR - | draw 0 | jockey Craig Nichol | trainer Warren Greatrex (14d 4/16) | headgear - | last run 37 days | form 5 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 40.00
    DATA: model 7.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newbury NH Flat 16.5f Good To Soft 5/11 fig 103
    DATA for: Best recent form figure 103, 10 lb above field average; Trainer 25% wins (4/16), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Seeking Charles (hrs_43002568) | 5yo G | 160lb | OR - | draw 0 | jockey Mr Henry Main(7) | trainer Mark Usher (14d 0/16) | headgear - | last run 45 days | form 77- | MARKET 2.3% | 09:00 median 41.00 | Matchbook 40.00
    DATA: model 9.6% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 31 Aug Epsom Downs Flat 12f Good To Soft 1/14; 27 Sep Epsom Downs Flat 12f Good 7/13; 28 Oct Nottingham Flat 14f Soft 6/13 fig 71
    DATA against: Trainer 0 wins from 16 runs, last 14 days
- Push Push (hrs_17396044414) | 5yo M | 153lb | OR - | draw 0 | jockey David Noonan | trainer Chris Gordon (14d 5/14) | headgear - | last run 16 days | form 2P22-3 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 46.00
    DATA: model 3.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 26 Nov Lingfield Hurdle 16f Good 3/8 fig 84
    DATA for: Trainer 36% wins (5/14), last 14 days
    DATA against: Best recent form figure 84, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Carnival Day (hrs_37730301) | 5yo G | 160lb | OR - | draw 0 | jockey Sean Houlihan | trainer Jim Boyle (14d 1/5) | headgear - | last run 59 days | form - | MARKET 1.6% | 09:00 median 41.00 | Matchbook 80.00
    DATA: model 6.1% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 10 Sep Epsom Downs Flat 10.1f Good To Soft 1/9; 27 Sep Epsom Downs Flat 10.1f Good 2/5; 14 Oct Kempton (AW) Flat 11f Standard / Slow 9/13 fig 68
    DATA for: Trainer 20% wins (1/5), last 14 days; Good recent finishing positions
    DATA against: First run over hurdles in our data
- Jevon (hrs_17394594644) | 5yo G | 160lb | OR - | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 21/85) | headgear - | last run 24 days | form 5 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 110.00
    DATA: model 3.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 18 Nov Ffos Las Hurdle 16f Good To Soft 5/9 fig 98
    DATA for: Best recent form figure 98, 5 lb above field average; Trainer 25% wins (21/85), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Via Romano (hrs_59399620) | 5yo G | 160lb | OR - | draw 0 | jockey Beau Morgan(5) | trainer Tom George (14d 0/3) | headgear h (1st time) | last run 349 days | form 2P- | MARKET 0.8% | 09:00 median 101.00 | Matchbook 130.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 349-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Chocks Away (hrs_60977245) | 4yo G | 160lb | OR - | draw 0 | jockey Shane Fitzgerald | trainer Henrietta C Knight (14d 0/10) | headgear - | last run 27 days | form 735-34 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 220.00
    DATA: model 3.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 14 Apr Newton Abbot NH Flat 16.8f Good 5/8; 29 Oct Stratford Hurdle 16.5f Good To Soft 3/9 fig 97; 15 Nov Fontwell Hurdle 17.5f Soft 4/13
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Turpin (hrs_44015804) | 4yo G | 160lb | OR - | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Jim Boyle (14d 1/5) | headgear - | last run 67 days | form - | MARKET 0.7% | 09:00 median 67.00 | Matchbook 260.00
    DATA: model 5.8% | style Held up (led 4% of runs) | runs in data 10 | last 3: 1 Sep Brighton Flat 8f Good 3/9; 12 Sep Lingfield Flat 8f Standard 8/8; 6 Oct Brighton Flat 8f Good To Firm 7/10
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Requiem (hrs_45759511) | 4yo G | 160lb | OR - | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/13) | headgear - | last run 22 days | form 0 | MARKET 0.6% | 09:00 median 151.00 | Matchbook 320.00
    DATA: model 2.6% | style Unknown | runs in data 1 | last 3: 20 Nov Chepstow Hurdle 16f Soft 11/13
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Last-run finishing speed -8.4% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Look This Way (hrs_62326390) | 4yo F | 153lb | OR - | draw 0 | jockey Nico de Boinville | trainer Tom Ward (14d 1/1) | headgear - | last run 18 days | form 0-90 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 380.00
    DATA: model 1.0% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 18 Mar Huntingdon NH Flat 15.8f Good 11/14; 4 May Warwick Hurdle 16f Good 9/13; 24 Nov Southwell Hurdle 16f Good 10/12
    DATA against: Poor recent finishing positions

## 12:47 Lingfield | race_id rac_32307392884 | STAK Scaffold EBF 'National Hunt' Novices' Hurdle Race (Qualifier) (GBB Race)
Hurdle | Class 4 | 2m3f110y | going Good To Soft | Turf | 10 runners | rating band - | age 4-6yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Ferocimo (hrs_17393779018) | 4yo G | 160lb | OR 131 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Nigel & Willy Twiston-Davies (14d 5/29) | headgear - | last run 29 days | form 1-13 | MARKET 73.4% | 09:00 median 1.17 | Matchbook 1.19
    DATA: model 42.4% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 15 Oct Fontwell Hurdle 19f Good To Soft 1/7 fig 103; 13 Nov Cheltenham Hurdle 21f Good 3/8 fig 128
    DATA for: Best recent form figure 128, 18 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Cobbler's Lad (hrs_63357378) | 4yo G | 154lb | OR - | draw 0 | jockey Stan Sheppard | trainer Henry Daly (14d 1/15) | headgear - | last run 24 days | form 6-2 | MARKET 10.8% | 09:00 median 6.00 | Matchbook 11.00
    DATA: model 12.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 6 Apr Hereford NH Flat 16.2f Good 6/11; 18 Nov Ffos Las Hurdle 20f Good To Soft 2/12 fig 111
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Tyrrhenus (hrs_50154720) | 6yo G | 154lb | OR - | draw 0 | jockey Liam Harrison | trainer Dan Skelton (14d 21/85) | headgear - | last run 16 days | form 8/66 | MARKET 3.8% | 09:00 median 15.00 | Matchbook 44.00
    DATA: model 3.8% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 22 Oct Ffos Las Hurdle 16f Soft 6/10; 26 Nov Market Rasen Hurdle 16.5f Good To Soft 6/8 fig 101
    DATA for: Trainer 25% wins (21/85), last 14 days
    DATA against: Best recent form figure 101, 8 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Sam Smoke (hrs_17396851696) | 4yo F | 147lb | OR - | draw 0 | jockey Nico de Boinville | trainer Tom Ward (14d 1/1) | headgear - | last run 203 days | form F8-1 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 34.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 203-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Music Song (hrs_62101571) | 4yo G | 154lb | OR - | draw 0 | jockey Lorcan Williams | trainer Joe Tizzard (14d 4/26) | headgear - | last run 22 days | form 42-F | MARKET 2.1% | 09:00 median 34.00 | Matchbook 70.00
    DATA: model 9.7% | style Unknown | runs in data 3 | last 3: 28 Feb Doncaster NH Flat 16.6f Soft 4/8; 24 Mar Southwell NH Flat 15.8f Good 2/7; 20 Nov Chepstow Hurdle 19.5f Soft F/12
    DATA against: Fell or unseated in 1 of its last 1 jumps runs
- Carnelian Ocean (hrs_17396718192) | 4yo F | 147lb | OR - | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/13) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 41.00 | Matchbook 95.00
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Goliath Flight (hrs_62361215) | 4yo G | 154lb | OR - | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 21/85) | headgear - | last run 14 days | form 5-765 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 180.00
    DATA: model 2.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 7/10; 22 Oct Ffos Las Hurdle 16f Soft 6/11 fig 98; 28 Nov Bangor-on-Dee Hurdle 19.5f Good To Soft 5/10
    DATA for: Trainer 25% wins (21/85), last 14 days
    DATA against: Best recent form figure 98, 12 lb below field average; Last-run finishing speed -4.7% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Ashes And Arrows (hrs_52329228) | 5yo G | 154lb | OR - | draw 0 | jockey Jack Andrews | trainer Dan Skelton (14d 21/85) | headgear - | last run 15 days | form 5 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 190.00
    DATA: model 4.5% | style Unknown | runs in data 1 | last 3: 27 Nov Newbury Hurdle 16.5f Good To Soft 5/11
    DATA for: Trainer 25% wins (21/85), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Boise Bluebird (hrs_17396853782) | 5yo G | 154lb | OR - | draw 0 | jockey Freddie Mitchell(3) | trainer Richard Rowe (14d 0/2) | headgear - | last run 244 days | form 24P2- | MARKET 1.1% | 09:00 median 51.00 | Matchbook 180.00
    DATA: model 6.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 244-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- The Drunken Sailor (hrs_58844016) | 4yo G | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Chris Gordon (14d 5/14) | headgear - | last run 36 days | form 6U | MARKET 0.7% | 09:00 median 101.00 | Matchbook 160.00
    DATA: model 5.8% | style Held up (led 8% of runs) | runs in data 2 | last 3: 6 May Fontwell NH Flat 17.7f Good 6/9; 6 Nov Fontwell Hurdle 17.5f Good UR/10
    DATA for: Trainer 36% wins (5/14), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 1:22 Lingfield | race_id rac_32307394821 | Download The At The Races App Novices' Limited Handicap Hurdle Race
Hurdle | Class 5 | 2m3f110y | going Good To Soft | Turf | 15 runners | rating band 0-95 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Winston's Oath (hrs_59367259) | 4yo G | 157lb | OR 86 | draw 0 | jockey Amber Jackson-Fennell(7) | trainer James Owen (14d 6/40) | headgear - | last run 11 days | form 972133 | MARKET 25.8% | 09:00 median 3.00 | Matchbook 3.45 | CHECK (skip line 2.85)
    comment: Winston's Oath arrives in decent heart, third last time out and again two starts back, with a win three starts back, and he's fresh from a 11-day turnaround; he has run over today's trip and going before.
    DATA: model 33.3% | style Midfield (led 3% of runs) | runs in data 16 | last 3: 13 Oct Southwell Hurdle 20.4f Good 3/11; 6 Nov Fontwell Hurdle 17.5f Good 3/10 fig 86; 1 Dec Kempton (AW) Flat 16f Standard / Slow 1/12 fig 43
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Moon Monarch (hrs_412653178) | 6yo G | 152lb | OR 81 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 5/14) | headgear p (1st time) | last run 16 days | form 58/7-5 | MARKET 16.0% | 09:00 median 4.50 | Matchbook 6.00
    comment: Moon Monarch is winless in his last four, finishing fifth last time out, and a fifth four starts back, but he is fresh from a 16-day break and has run over today's trip and going before.
    DATA: model 5.1% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 19 Apr Plumpton Hurdle 15.9f Good 7/7; 26 Nov Lingfield Hurdle 19.5f Good 5/7 fig 75
    DATA for: Trainer 36% wins (5/14), last 14 days; First-time headgear
    DATA against: Best recent form figure 75, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- Ventara (hrs_34401864) | 8yo G | 159lb | OR 88 | draw 0 | jockey Lorcan Williams | trainer Joe Tizzard (14d 4/26) | headgear - | last run 16 days | form 26/9-4 | MARKET 13.3% | 09:00 median 6.00 | Matchbook 6.80
    comment: He has run over today's trip and going before, though he is winless in his last four and carries 159 lb.
    DATA: model 3.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 26 Nov Lingfield Hurdle 19.5f Good 4/7 fig 86
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Aged 8, older than most of this field
- Ol Parson (hrs_61276600) | 5yo G | 161lb | OR 90 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Jack Jones (14d 2/5) | headgear p | last run 36 days | form 496086 | MARKET 8.9% | 09:00 median 8.00 | Matchbook 11.50
    comment: Ol Parson has finished sixth last time out, and an eighth two starts back, so he arrives winless in his last six after a 36-day break.
    DATA: model 9.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 29 Jul Galway Hurdle 22f Good 14/20; 1 Oct Southwell Hurdle 24.3f Good 8/8; 6 Nov Hexham Hurdle 23.5f Good 6/10 fig 86
    DATA for: Official rating 90, 7 lb above field average; Trainer 40% wins (2/5), last 14 days
    DATA against: Poor recent finishing positions; Carries 6 lb more than average
- Mr Winter (hrs_58900331) | 5yo G | 159lb | OR 88 | draw 0 | jockey Bryan Carver | trainer Chris Honour (14d 0/10) | headgear - | last run 34 days | form 946-79 | MARKET 6.3% | 09:00 median 12.00 | Matchbook 14.50
    comment: Mr Winter is yet to win in his last five starts and comes here on the back of a ninth last time out, though a fourth four starts back shows he can be competitive, and he has run on today's going before.
    DATA: model 5.1% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 6 Mar Exeter Hurdle 16.7f Good To Soft 6/16; 29 Oct Ffos Las Hurdle 16f Heavy 7/9 fig 100; 8 Nov Ffos Las Hurdle 16f Soft 9/11 fig 84
    DATA for: Best recent form figure 100, 17 lb above field average; Recent figures 12 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -4.7% vs that field (faded); Poor recent finishing positions
- Josh Central (hrs_51124885) | 5yo G | 154lb | OR 83 | draw 0 | jockey Liam Harrison | trainer Tom George (14d 0/3) | headgear - | last run 28 days | form /706-8 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 14.50
    comment: Josh Central is winless in his last four, finishing eighth last time out and sixth two starts back, so he arrives off a 28-day break needing a sharper showing.
    DATA: model 1.3% | style Held up (led 4% of runs) | runs in data 3 | last 3: 20 Jan Leicester Hurdle 15.5f Heavy 10/12; 30 Mar Ludlow Hurdle 15.8f Good 6/8; 14 Nov Uttoxeter Hurdle 16f Good 8/12
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Lakeview Lass (hrs_59059273) | 5yo M | 146lb | OR 75 | draw 0 | jockey Chad Bament(5) | trainer Jeremy Scott (14d 0/10) | headgear p | last run 52 days | form 996-75 | MARKET 3.7% | 09:00 median 21.00 | Matchbook 26.00
    comment: Lakeview Lass is hard to fancy, winless in her last five with finishes of ninth, ninth, sixth and seventh before a fifth last time, and she returns after 52 days off carrying 146 lb.
    DATA: model 3.8% | style Held up (led 8% of runs) | runs in data 5 | last 3: 24 Apr Chepstow Hurdle 16.1f Good 6/14; 3 Oct Fontwell Hurdle 17.7f Good 7/11; 21 Oct Fontwell Hurdle 21.5f Soft 5/7 fig 67
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 67, 16 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 75, 8 lb below field average; Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -3.1% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Cast's Georgie (hrs_60527782) | 5yo M | 145lb | OR 73 | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/13) | headgear - | last run 293 days | form 776- | MARKET 3.3% | 09:00 median 21.00 | Matchbook 34.00
    comment: Unexposed and open to improvement, Cast's Georgie is yet to win in her last three starts, finishing sixth last time out, then a seventh two starts back and another seventh three runs ago. She returns after 293 days off and carries 145 lb.
    DATA: model 1.0% | style Held up (led 5% of runs) | runs in data 3 | last 3: 11 Jan Fontwell Hurdle 17.7f Soft 7/9; 3 Feb Taunton Hurdle 16.5f Heavy 7/7; 22 Feb Fontwell Hurdle 19.1f Heavy 6/6
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 73, 10 lb below field average; Trainer 0 wins from 13 runs, last 14 days; Last-run finishing speed -5.9% vs that field (faded); Poor recent finishing positions; Returns from a 293-day break; Pace: steady gallop likely, hard to come from off the pace
- Fravanco (hrs_31880800) | 7yo G | 157lb | OR 86 | draw 0 | jockey Marc Goldstein | trainer Michael Madgwick (14d 0/1) | headgear - | last run 185 days | form 5752-4 | MARKET 3.0% | 09:00 median 21.00 | Matchbook 44.00
    comment: The risk is a 185-day absence, and he carries 157 lb off an official mark of 86.
    DATA: model 8.1% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 8 Apr Kempton Flat 12f Standard To Slow 8/12; 24 Apr Fontwell Hurdle 25.8f Good 2/8; 10 Jun Fontwell Hurdle 25.8f Good 4/5
    DATA against: Returns from a 185-day break; Race comments mention jumping mistakes in 2 of its last 4 runs
- Roberta Bishop (hrs_58534987) | 6yo M | 150lb | OR 79 | draw 0 | jockey Shane Quinlan(3) | trainer Katy Price (14d 0/1) | headgear - | last run 272 days | form 39058- | MARKET 2.8% | 09:00 median 23.00 | Matchbook 40.00
    comment: Roberta Bishop is hard to fancy: she's winless in her last five, beaten into eighth last time out, and returns after 272 days off.
    DATA: model 2.7% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 23 Jan Warwick Hurdle 19f Good To Soft 10/16; 13 Feb Chepstow Hurdle 16.1f Soft 5/14; 15 Mar Chepstow Hurdle 19.5f Soft 8/10
    DATA for: Carries 5 lb less than average
    DATA against: Last-run finishing speed -5.8% vs that field (faded); Returns from a 272-day break
- Navarau (hrs_59491817) | 4yo G | 166lb | OR 95 | draw 0 | jockey David Noonan | trainer David Pipe (14d 1/14) | headgear - | last run 38 days | form 3-56 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 40.00
    comment: The main risk is that he is yet to win in his last three starts and carries 166 lb.
    DATA: model 6.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 22 Oct Ffos Las Hurdle 16f Soft 5/10; 4 Nov Chepstow Hurdle 16f Good To Soft 6/12
    DATA for: Official rating 95, 12 lb above field average
    DATA against: Carries 11 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Court One (hrs_40786606) | 6yo G | 145lb | OR 67 | draw 0 | jockey Tabitha Worsley | trainer Richard Rowe (14d 0/2) | headgear - | last run 269 days | form 2236P- | MARKET 2.5% | 09:00 median 29.00 | Matchbook 40.00
    comment: Court One was pulled up last time out and returns after 269 days off, a hard task for a winless gelding carrying 145 lb, though he has run over today's trip and going, and was placed in all three starts before that sixth.
    DATA: model 7.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 19 Jan Lingfield Hurdle 19.5f Soft 3/7; 23 Feb Plumpton Hurdle 25f Soft 6/9; 18 Mar Huntingdon Hurdle 25f Good PU/9
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 67, 16 lb below field average; Returns from a 269-day break; Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Mystical Mabel (hrs_53211662) | 4yo F | 157lb | OR 86 | draw 0 | jockey Freddie Mitchell(3) | trainer Jamie Moore & Josh Moore (14d 7/29) | headgear p (1st time) | last run 36 days | form 406-36 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 48.00
    comment: Winless in her last five and a sixth last time out, Mystical Mabel is hard to fancy, though a third two starts back shows she can get involved, and she has run over today's trip and going before.
    DATA: model 7.2% | style Held up (led 8% of runs) | runs in data 3 | last 3: 19 Apr Plumpton Hurdle 15.9f Good 6/10; 6 May Fontwell Hurdle 19.1f Good 3/7; 6 Nov Fontwell Hurdle 17.5f Good 6/10 fig 78
    DATA for: Trainer 24% wins (7/29), last 14 days; First-time headgear
    DATA against: Best recent form figure 78, 5 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Maximum Benefit (hrs_54059740) | 5yo G | 166lb | OR 95 | draw 0 | jockey Finn Lambert(3) | trainer Jo Davis (14d 0/3) | headgear tp | wind surgery | last run 66 days | form 0450-9 | MARKET 1.8% | 09:00 median 34.00 | Matchbook 70.00
    DATA: model 5.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 14 Mar Fontwell Hurdle 17.7f Soft 5/11; 8 Apr Fontwell Hurdle 19.1f Good To Soft 11/12; 7 Oct Worcester Hurdle 20f Good 9/10
    DATA for: Official rating 95, 12 lb above field average
    DATA against: Last-run finishing speed -8.5% vs that field (faded); Carries 11 lb more than average
- T R Five (hrs_60250099) | 5yo G | 151lb | OR 80 | draw 0 | jockey Stan Sheppard | trainer David Bridgwater (14d 0/1) | headgear - | last run 23 days | form 8P-89 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 90.00
    comment: Lightly raced and unexposed, T R Five is yet to show his hand, with a ninth last time out, an eighth two starts back and a pulled up three starts back leaving room for improvement. He returns after 23 days off, carrying 151 lb off an official mark of 80.
    DATA: model 1.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 7 Mar Hereford Hurdle 19.7f Good PU/12; 1 Nov Huntingdon Hurdle 16f Good 8/10; 19 Nov Warwick Hurdle 16f Soft 9/14
    DATA against: Last-run finishing speed -4.3% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs

## 1:57 Lingfield | race_id rac_32307396758 | Tenerife Weather Forum Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m4f0y | going Good To Soft | Turf | 8 runners | rating band 0-135 | age 4yo+
DATA pace: Lone leader - Swindon Village is the only habitual front-runner and may be allowed an easy lead.
- Swindon Village (hrs_39568298) | 6yo G | 168lb | OR 130 | draw 0 | jockey Lorcan Williams | trainer Charlie Longsdon (14d 6/16) | headgear - | last run 25 days | form 3100-4 | MARKET 23.4% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    comment: Swindon Village comes here fit after 25 days off, a fourth last time out, and a winner four starts back, while he has run over today's trip and on this going before. Carrying 168 lb off an official mark of 130 is the one reservation, but his profile is the most rounded.
    DATA: model 12.0% | style Leader (led 54% of runs) | runs in data 5 | last 3: 13 Mar Cheltenham Hurdle 24f Good To Soft 11/22; 10 Apr Aintree Hurdle 20f Good To Soft 18/22; 17 Nov Carlisle Chase 20f Good 4/6 fig 113
    DATA for: Best recent form figure 113, 5 lb above field average; Official rating 130, 11 lb above field average; Trainer 38% wins (6/16), last 14 days; Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Recent figures 17 lb below its current mark (looks high in the weights); Carries 11 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Modern Man (hrs_46233894) | 6yo G | 165lb | OR 127 | draw 0 | jockey Adam Wedge | trainer Emma Lavelle (14d 1/15) | headgear - | last run 371 days | form 31/31- | MARKET 18.7% | 09:00 median 4.50 | Matchbook 5.30
    comment: Modern Man won last time out and was a winner three starts back too, with a third two starts back, but he returns after 371 days off and carries 165 lb.
    DATA: model 11.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 127, 8 lb above field average
    DATA against: Carries 8 lb more than average; Returns from a 371-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Bobby's Nelson (hrs_34961878) | 7yo G | 167lb | OR 129 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 21/85) | headgear - | wind surgery | last run 24 days | form 2213-4 | MARKET 16.2% | 09:00 median 5.50 | Matchbook 5.90
    comment: Bobby's Nelson has finished in the first four in each of his last five starts, including a win three starts back and a third two starts back, and he has run over today's trip and going before. The risk is a big weight of 167 lb after a fourth last time out.
    DATA: model 24.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 8 Jan Ffos Las Hurdle 20f Heavy 1/12; 17 Feb Newbury Hurdle 20.5f Soft 3/6; 18 Nov Ffos Las Chase 16f Good To Soft 4/4 fig 115
    DATA for: Best recent form figure 115, 7 lb above field average; Official rating 129, 10 lb above field average; Trainer 25% wins (21/85), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 14 lb below its current mark (looks high in the weights); Carries 10 lb more than average
- Jeu d'Opale (hrs_49578704) | 8yo G | 148lb | OR 110 | draw 0 | jockey Murray Dodd(5) | trainer Venetia Williams (14d 3/22) | headgear - | last run 27 days | form 52F1-P | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.60
    comment: On the plus side, he won two starts back and has run over today's trip and going.
    DATA: model 8.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 20 Jan Leicester Chase 22.7f Heavy F/9; 14 Feb Wincanton Chase 20.2f Heavy 1/7; 15 Nov Fontwell Chase 27.5f Soft PU/11
    DATA for: Has won at this trip or further; Carries 9 lb less than average
    DATA against: Official rating 110, 9 lb below field average; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs
- Mon Champion (hrs_40165965) | 6yo G | 158lb | OR 120 | draw 0 | jockey Mr Lucas Murphy(7) | trainer Paul Nicholls (14d 2/19) | headgear p | last run 41 days | form F717-0 | MARKET 12.1% | 09:00 median 7.50 | Matchbook 7.80
    comment: The risk is a poor recent return, unplaced last time out and a seventh two starts back, after 41 days off.
    DATA: model 14.8% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 14 Mar Fontwell Chase 19.5f Soft 1/4; 27 Mar Fontwell Chase 19.5f Good To Soft 7/8; 1 Nov Worcester Chase 20f Good To Soft 10/13
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Fell or unseated in 1 of its last 5 jumps runs
- Icare Grandchamp (hrs_26988360) | 8yo G | 147lb | OR 109 | draw 0 | jockey Freddie Mitchell(3) | trainer Jamie Moore & Josh Moore (14d 7/29) | headgear - | last run 26 days | form 2132-6 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.50
    comment: He carries 147 lb, and he has run over today's trip and going and returns after 26 days.
    DATA: model 12.9% | style Held up (led 5% of runs) | runs in data 5 | last 3: 1 Mar Huntingdon Chase 19.9f Good To Soft 3/6; 4 Apr Huntingdon Chase 16.5f Good 2/6; 16 Nov Plumpton Chase 17f Good 6/6 fig 95
    DATA for: Trainer 24% wins (7/29), last 14 days; Good recent finishing positions; Carries 10 lb less than average
    DATA against: Best recent form figure 95, 13 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Official rating 109, 10 lb below field average; Last-run finishing speed -2.8% vs that field (faded)
- Classic Anthem (hrs_29409541) | 8yo G | 157lb | OR 119 | draw 0 | jockey Freddie Gordon | trainer Jim Boyle (14d 1/5) | headgear - | last run 595 days | form 92219/ | MARKET 5.4% | 09:00 median 15.00 | Matchbook 19.00
    comment: The risk is a 595-day absence and a ninth last time out, plus 157 lb.
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Returns from a 595-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Everyonesgame (hrs_27428821) | 9yo G | 148lb | OR 110 | draw 0 | jockey Tom Cannon | trainer Andy Irvine (14d 0/3) | headgear p (1st time) | last run 14 days | form 65-223 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 50.00
    comment: Everyonesgame arrives fit after 14 days, having been third last time out, with a second two starts back and another three starts back, yet he is winless in his last five and has run over today's trip and going before.
    DATA: model 5.9% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 26 May Plumpton Hurdle 20.5f Good 2/4; 2 Nov Plumpton Hurdle 20.5f Good 2/7 fig 110; 28 Nov Doncaster Hurdle 24.5f Good 3/3 fig 105
    DATA for: Good recent finishing positions; Carries 9 lb less than average; First-time headgear
    DATA against: Official rating 110, 9 lb below field average; First run over fences in our data

## 2:32 Lingfield | race_id rac_32307398695 | Elevation Scaffold Group Handicap Hurdle Race (Challenger Stayers Hurdle Series Qualifier)
Hurdle | Class 4 | 2m7f0y | going Good To Soft | Turf | 8 runners | rating band 0-120 | age 3yo+
DATA pace: Lone leader - Icaque de L'Isle is the only habitual front-runner and may be allowed an easy lead.
- Kildinan Prince (hrs_52495625) | 7yo G | 168lb | OR 119 | draw 0 | jockey Adam Wedge | trainer Emma Lavelle (14d 1/15) | headgear - | last run 28 days | form 221-5 | MARKET 46.7% | 09:00 median 1.83 | Matchbook 2.06
    DATA: model 31.1% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 14 Feb Ascot Hurdle 19.3f Good To Soft 2/6; 22 Mar Exeter Hurdle 21.6f Good 1/3; 14 Nov Windsor Hurdle 24f Good 5/12 fig 118
    DATA for: Best recent form figure 118, 7 lb above field average; Official rating 119, 9 lb above field average; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs
- Spike Jones (hrs_26459993) | 9yo G | 159lb | OR 110 | draw 0 | jockey Benjamin Macey(5) | trainer Samuel Drinkwater (14d 0/5) | headgear tp | last run 32 days | form F747-3 | MARKET 16.7% | 09:00 median 5.00 | Matchbook 5.90
    DATA: model 13.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 31 Jan Sandown Hurdle 23.5f Soft 4/11; 19 Feb Sedgefield Hurdle 27f Soft 7/7; 10 Nov Lingfield Hurdle 23f Good 3/5 fig 107
    DATA for: Last-run finishing speed +5.3% vs that field (finished strongly)
    DATA against: Best recent form figure 107, 4 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- No Tackle (hrs_29592997) | 9yo G | 155lb | OR 106 | draw 0 | jockey Liam Harrison | trainer Robbie Llewellyn (14d 2/5) | headgear p | last run 22 days | form 223-9U | MARKET 8.7% | 09:00 median 9.50 | Matchbook 12.00
    comment: No Tackle unseated last time out and was only ninth two starts back, but he was third three starts back and second before that, so the ability is there on a 22-day break.
    DATA: model 5.5% | style Midfield (led 8% of runs) | runs in data 5 | last 3: 21 Mar Bangor-on-Dee Chase 24.1f Good 3/5; 21 Oct Worcester Chase 16.5f Good To Soft 9/9; 20 Nov Chepstow Chase 23.5f Good UR/11
    DATA for: Trainer 40% wins (2/5), last 14 days
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; First run over hurdles in our data
- Icaque de L'Isle (hrs_30396177) | 8yo G | 151lb | OR 102 | draw 0 | jockey Jack Quinlan | trainer Richard Bandey (14d 0/3) | headgear - | last run 62 days | form 51P3-6 | MARKET 7.8% | 09:00 median 11.00 | Matchbook 12.50
    comment: Icaque de L'Isle was a sixth last time out after a third two starts back, and he has a winner four starts back in his last five, though a pulled up three starts back blots the page.
    DATA: model 9.0% | style Leader (led 38% of runs) | runs in data 4 | last 3: 20 Feb Exeter Chase 30.7f Heavy PU/8; 24 Mar Southwell Chase 25.8f Good 3/5; 11 Oct Chepstow Hurdle 23.6f Good To Soft 6/12
    DATA for: Has won at this trip or further; Carries 8 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 102, 8 lb below field average; Last-run finishing speed -3.2% vs that field (faded); Pulled up in 1 of its last 4 jumps runs
- Happy And Fine (hrs_25204760) | 9yo G | 166lb | OR 117 | draw 0 | jockey Bryan Carver | trainer Alex Hales (14d 1/10) | headgear b | last run 16 days | form PU4-U4 | MARKET 6.9% | 09:00 median 12.00 | Matchbook 14.50
    comment: He carries 166 lb off an official mark of 117, though he's yet to win in his last five and unseated twice.
    DATA: model 8.9% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 11 Apr Chepstow Chase 23.6f Good To Soft 4/8; 1 Nov Worcester Chase 20f Good To Soft UR/13; 26 Nov Market Rasen Hurdle 23f Good To Soft 4/9 fig 113
    DATA for: Official rating 117, 7 lb above field average
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 2 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- No Cure (hrs_51185974) | 5yo G | 161lb | OR 112 | draw 0 | jockey Tom Cannon | trainer Nick Gifford (14d 2/8) | headgear - | last run 302 days | form 0615- | MARKET 6.3% | 09:00 median 12.50 | Matchbook 16.50
    comment: No Cure returns after 302 days off, having been a fifth last time out, and he's hard to fancy carrying 161 lb off an official mark of 112.
    DATA: model 7.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 13 Feb Fakenham Hurdle 20f Soft 5/6
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Last-run finishing speed -4.4% vs that field (faded); Returns from a 302-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Gold In The Rivers (hrs_35625828) | 7yo G | 163lb | OR 114 | draw 0 | jockey David Noonan | trainer David Pipe (14d 1/14) | headgear p | wind surgery | last run 35 days | form 3P16-6 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 18.00
    comment: Gold In The Rivers won three starts back and has been a sixth in each of his last two, but he has run over today's trip and going before, and a weight of 163 lb is the main risk, with 35 days since his last run.
    DATA: model 12.8% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 1 Feb Market Rasen Hurdle 23.1f Soft 1/7; 20 Feb Ffos Las Hurdle 23.9f Heavy 6/7; 7 Nov Uttoxeter Hurdle 23.5f Good 6/9 fig 107
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 107, 4 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 4 jumps runs
- Girl of Gold (hrs_46547228) | 5yo M | 151lb | OR 102 | draw 0 | jockey Freddie Mitchell(3) | trainer Andy Irvine (14d 0/3) | headgear b (1st time) | last run 26 days | form 2231-P | MARKET 1.4% | 09:00 median 51.00 | Matchbook 95.00
    comment: Girl of Gold was pulled up last time out, a concerning blow after a win two starts back, and she is hard to fancy at 151 lb.
    DATA: model 12.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 17 Jan Lingfield Flat 15.8f Standard 4/9; 16 Nov Plumpton Hurdle 20.5f Good To Soft PU/12
    DATA for: Carries 8 lb less than average; First-time headgear
    DATA against: Official rating 102, 8 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 3:05 Lingfield | race_id rac_32307400632 | Free Tips On attheraces.com Handicap Steeple Chase
Chase | Class 5 | 2m0f0y | going Good To Soft | Turf | 11 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (Risk It All, My Rockstar). A fair, even gallop is most likely.
- Low Expectations (hrs_45346070) | 6yo G | 168lb | OR 100 | draw 0 | jockey Tom Cannon | trainer Nick Gifford (14d 2/8) | headgear - | wind surgery | last run 40 days | form 1487-3 | MARKET 22.4% | 09:00 median 3.75 | Matchbook 4.30 | CHECK (skip line 3.56)
    comment: Low Expectations arrives off a third last time out and has run over today's trip and going before, while a win five starts back shows he can deliver; the risk is a 40-day break and a hefty 168 lb, with a seventh and an eighth in between.
    DATA: model 9.8% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 22 Jan Huntingdon Hurdle 20.7f Soft 8/15; 29 Mar Ascot Hurdle 23.6f Good 7/8; 2 Nov Plumpton Hurdle 20.5f Good 3/7 fig 100
    DATA for: Best recent form figure 100, 10 lb above field average; Official rating 100, 8 lb above field average; Trainer 25% wins (2/8), last 14 days
    DATA against: Carries 9 lb more than average; First run over fences in our data
- Monark Wood (hrs_58099510) | 4yo G | 149lb | OR 87 | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/13) | headgear t | wind surgery | last run 17 days | form 274-52 | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.20
    comment: Yet to win in his last five starts, Monark Wood was second last time out and has run over today's trip, but a fifth and a fourth before that show he often falls short.
    DATA: model 10.8% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 1 Apr Sedgefield Hurdle 19.9f Good 4/6; 7 Oct Worcester Hurdle 16f Good 5/10; 25 Nov Hereford Chase 16f Good 2/6 fig 87
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Carries 10 lb less than average
    DATA against: Trainer 0 wins from 13 runs, last 14 days
- Risk It All (hrs_48414030) | 5yo G | 161lb | OR 93 | draw 0 | jockey Freddie Mitchell(3) | trainer Jamie Moore & Josh Moore (14d 7/29) | headgear - | last run 222 days | form 0223-4 | MARKET 13.2% | 09:00 median 6.70 | Matchbook 7.00
    comment: Risk It All showed solid recent form, fourth last time out, with a third two starts back and seconds three and four runs ago, yet he is still winless in that spell and returns after 222 days off.
    DATA: model 13.9% | style Prominent (led 43% of runs) | runs in data 5 | last 3: 16 Mar Plumpton Hurdle 15.9f Good To Soft 2/8; 6 Apr Plumpton Hurdle 15.9f Good 3/7; 4 May Fakenham Hurdle 20f Good 4/8
    DATA for: Trainer 24% wins (7/29), last 14 days; Good recent finishing positions
    DATA against: Returns from a 222-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; First run over fences in our data
- Thorgath (hrs_50339863) | 5yo G | 165lb | OR 97 | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 2/12) | headgear t | last run 245 days | form 80243- | MARKET 12.2% | 09:00 median 7.00 | Matchbook 7.80
    comment: Third last time out, with a fourth two starts back and a second three starts back, Thorgath arrives yet to win in his last five, and he has run over today's trip and going.
    DATA: model 19.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 24 Jan Uttoxeter Hurdle 19.9f Soft 2/7; 21 Feb Chepstow Hurdle 19.5f Soft 4/12; 11 Apr Chepstow Hurdle 19.5f Good To Soft 3/13
    DATA for: Official rating 97, 5 lb above field average; Last-run finishing speed +4.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 6 lb more than average; Returns from a 245-day break; First run over fences in our data
- Gili Island (hrs_61456122) | 4yo G | 143lb | OR 81 | draw 0 | jockey Tristan Durrell | trainer Dan Skelton (14d 21/85) | headgear - | last run 25 days | form 49-40P | MARKET 8.5% | 09:00 median 10.00 | Matchbook 11.00
    comment: Pulled up last time out, Gili Island is winless in his last five and has been unplaced since a fourth three starts back, though he has run over today's trip and going before.
    DATA: model 2.6% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 11 Oct Chepstow Hurdle 16.1f Good To Soft 4/6; 1 Nov Worcester Hurdle 16f Good To Soft 14/16; 17 Nov Carlisle Hurdle 20f Good To Soft PU/14
    DATA for: Trainer 25% wins (21/85), last 14 days; Carries 16 lb less than average
    DATA against: Official rating 81, 11 lb below field average; Pulled up in 1 of its last 3 jumps runs; First run over fences in our data
- Klassy Pearl (hrs_50666994) | 6yo M | 165lb | OR 97 | draw 0 | jockey Adam Wedge | trainer Clive Boultbee-Brooks (14d 1/8) | headgear - | last run 33 days | form 2286-4 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 13.50
    comment: Klassy Pearl heads a solid case on form, a fourth last time out after a second five starts back, and she has run over today's trip and going before.
    DATA: model 10.1% | style Held up (led 4% of runs) | runs in data 6 | last 3: 21 Mar Kelso Hurdle 16.2f Good To Soft 8/15; 19 Apr Stratford Hurdle 18.7f Good 6/13; 9 Nov Stratford Chase 19.5f Good To Soft 4/6 fig 87
    DATA for: Official rating 97, 5 lb above field average
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Carries 6 lb more than average
- Mavis Pike (hrs_33302654) | 7yo M | 163lb | OR 95 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Nigel & Willy Twiston-Davies (14d 5/29) | headgear - | last run 28 days | form FU-325 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.00
    comment: Mavis Pike has been in the frame with a second two starts back and a third three starts back before a fifth last time, and she has run over today's trip and going.
    DATA: model 7.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 6 Oct Huntingdon Chase 19.9f Good 3/4; 26 Oct Hereford Hurdle 16f Good To Firm 2/6 fig 101; 14 Nov Windsor Hurdle 20f Good 5/11 fig 92
    DATA for: Best recent form figure 101, 11 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
- Kourosh (hrs_38174255) | 6yo G | 166lb | OR 98 | draw 0 | jockey Bryan Carver | trainer Henry Oliver (14d 0/7) | headgear - | last run 14 days | form 324/32 | MARKET 6.7% | 09:00 median 13.00 | Matchbook 14.00
    comment: Kourosh arrives in fine fettle, second last time out, third two starts back and in the frame in four of his last five, with a quick 14-day turnaround and experience of today's trip and going.
    DATA: model 11.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 25 Oct Market Rasen Hurdle 16.5f Good To Soft 3/6 fig 95; 28 Nov Bangor-on-Dee Chase 17.5f Soft 2/9 fig 93
    DATA for: Best recent form figure 95, 5 lb above field average; Official rating 98, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- My Rockstar (hrs_22625449) | 10yo G | 148lb | OR 80 | draw 0 | jockey Ben Godfrey | trainer Helen Rees (14d 0/0) | headgear - | last run 244 days | form 5/451- | MARKET 4.1% | 09:00 median 17.00 | Matchbook 30.00
    comment: My Rockstar won last time out, but that came 244 days ago and he was a fifth and a fourth before it, so a long layoff makes him hard to fancy.
    DATA: model 10.9% | style Leader (led 29% of runs) | runs in data 3 | last 3: 25 Feb Wincanton Chase 20.2f Good To Soft 4/9; 1 Apr Wincanton Chase 20.2f Good 5/7; 12 Apr Wincanton Chase 15.7f Good 1/6
    DATA for: Last-run finishing speed +4.5% vs that field (finished strongly); Has won at this trip or further; Carries 11 lb less than average
    DATA against: Official rating 80, 12 lb below field average; Returns from a 244-day break; Aged 10, older than most of this field
- Birdman Bob (hrs_27315750) | 9yo G | 159lb | OR 91 | draw 0 | jockey James Best | trainer Andy Irvine (14d 0/3) | headgear p | last run 12 days | form P/12-P | MARKET 2.1% | 09:00 median 34.00 | Matchbook 50.00
    comment: Birdman Bob won three starts back and was a second two starts back, but he was pulled up last time out just 12 days ago, so he arrives with a question to answer.
    DATA: model 3.1% | style Unknown | runs in data 1 | last 3: 30 Nov Plumpton Chase 20f Good To Soft PU/7
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Fury Lad (hrs_35243278) | 7yo G | 158lb | OR 90 | draw 0 | jockey Tabitha Worsley | trainer Richard Rowe (14d 0/2) | headgear - | last run 16 days | form /PP4-6 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 140.00
    comment: Fury Lad is winless in his last four, finishing sixth last time out, a fourth two starts back, and pulled up in the two runs before that, so he is hard to fancy off 158 lb.
    DATA: model 1.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 Mar Kempton Hurdle 21f Good 4/5; 26 Nov Lingfield Hurdle 16f Good 6/8 fig 72
    DATA against: Best recent form figure 72, 18 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
