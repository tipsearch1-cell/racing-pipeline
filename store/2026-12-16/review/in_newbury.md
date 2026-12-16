# Card review packet: Newbury, 2026-12-16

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
{"meeting": "newbury", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:00 Newbury | race_id rac_32307685371 | Darts Boost Now Live At BetVictor Juvenile Hurdle Race (GBB Race)
Hurdle | Class 3 | 2m0f69y | going Good | Turf | 8 runners | rating band - | age 3yo
DATA pace: Lone leader - Accelereight is the only habitual front-runner and may be allowed an easy lead.
- Mature (hrs_55177052) | 3yo G | 154lb | OR - | draw 0 | jockey Sean Bowen | trainer James Owen (14d 6/40) | headgear - | last run 13 days | form 2 | MARKET 47.2% | 09:00 median 1.80 | Matchbook 1.99
    comment: The one concern is the 154 lb he must carry, while he remains yet to win in his recent form.
    DATA: model 8.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 3 Dec Market Rasen Hurdle 16.5f Good To Soft 2/11 fig 105
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Spyce (hrs_54875436) | 3yo G | 154lb | OR - | draw 0 | jockey Harry Cobden | trainer Alan King (14d 0/19) | headgear h (1st time) | last run 68 days | form - | MARKET 32.5% | 09:00 median 2.63 | Matchbook 2.90
    comment: Spyce is an unexposed gelding with no recorded form to go on, so there's plenty of scope for improvement. He returns after 68 days off and carries 154 lb.
    DATA: model 10.7% | style Held up (led 8% of runs) | runs in data 5 | last 3: 20 Jun Ascot Flat 10f Good To Firm 9/16; 10 Sep Doncaster Flat 10.2f Good To Soft 6/11; 9 Oct Newmarket Flat 12f Good 4/10
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); First-time headgear
    DATA against: Trainer 0 wins from 19 runs, last 14 days; First run over hurdles in our data
- Pass The Buck (hrs_58065532) | 3yo G | 154lb | OR 113 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/15) | headgear t (1st time) | last run 31 days | form 3252 | MARKET 12.2% | 09:00 median 6.00 | Matchbook 8.60
    comment: Pass The Buck makes plenty of appeal on profile, finishing second last time out and also a second three starts back, with a third four starts back, while he has run over today's trip and going. A 31-day break is no concern, though he is yet to win in his last four starts and carries 154 lb.
    DATA: model 21.4% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 10 Oct Chepstow Hurdle 16.1f Good To Soft 2/11; 30 Oct Wetherby Hurdle 16f Good 5/8 fig 101; 15 Nov Fontwell Hurdle 17.5f Soft 2/10 fig 91
    DATA for: Trainer 20% wins (3/15), last 14 days; Good recent finishing positions; First-time headgear
- Grand Pier (hrs_55091904) | 3yo G | 154lb | OR - | draw 0 | jockey James Bowen | trainer Warren Greatrex (14d 3/13) | headgear - | last run 104 days | form - | MARKET 2.4% | 09:00 median 34.00 | Matchbook 48.00
    comment: Grand Pier is unexposed with no recorded form to go on, so he is open to improvement, and a 104-day break since his last run adds to the unknowns. He carries 154 lb, and he is yet to win.
    DATA: model 15.0% | style Unknown | runs in data 5 | last 3: 17 Jun Ffos Las Flat 10f Soft 2/5; 27 Aug Ffos Las Flat 10f Good 1/9; 3 Sep Southwell Flat 12.1f Standard 7/7
    DATA for: Trainer 23% wins (3/13), last 14 days; Good recent finishing positions
    DATA against: Last-run finishing speed -4.2% vs that field (faded); Returns from a 104-day break; First run over hurdles in our data
- Nalca Mome (hrs_17396441797) | 3yo G | 154lb | OR - | draw 0 | jockey Harry Bannister | trainer Richard Bandey (14d 0/3) | headgear - | last run 185 days | form 33 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 80.00
    comment: Nalca Mome has finished third in both recent starts, so he's yet to win but remains unexposed, and he returns after 185 days off carrying 154 lb, with scope for improvement on this limited evidence.
    DATA: model 10.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 185-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Glenna (hrs_55764401) | 3yo F | 147lb | OR - | draw 0 | jockey Dylan Johnston | trainer Tom Ward (14d 0/2) | headgear - | last run 21 days | form - | MARKET 1.7% | 09:00 median 41.00 | Matchbook 80.00
    comment: Glenna is unexposed and open to improvement, with no recorded form to go on, so she's a blank page on the formbook. She comes here fresh enough after 21 days off and carries 147 lb.
    DATA: model 12.9% | style Prominent (led 8% of runs) | runs in data 10 | last 3: 14 Oct Kempton (AW) Flat 11f Standard / Slow 2/9 fig 70; 4 Nov Nottingham Flat 10f Soft 2/9 fig 70; 25 Nov Kempton (AW) Flat 11f Standard / Slow 6/11 fig 65
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data
- Accelereight (hrs_55061972) | 3yo G | 154lb | OR - | draw 0 | jockey Harry Reed | trainer Harry Derham (14d 3/15) | headgear - | last run 8 days | form 5 | MARKET 1.3% | 09:00 median 67.00 | Matchbook 130.00
    comment: Unexposed gelding who finished fifth last time out just eight days ago, so he should be fit, and he is yet to win in that one recent start. Lightly raced, he looks open to improvement, though he carries a hefty 154 lb.
    DATA: model 17.5% | style Leader (led 43% of runs) | runs in data 4 | last 3: 8 May Ballinrobe Flat 9.6f Good To Yielding 2/13; 1 Jun Gowran Park Flat 9.5f Yielding 5/14; 8 Dec Fontwell Hurdle 17.5f Good To Soft 5/6
    DATA for: Trainer 20% wins (3/15), last 14 days; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -4.0% vs that field (faded)
- Open To Offers (hrs_58033724) | 3yo G | 154lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Warren Greatrex (14d 3/13) | headgear h (1st time) | last run 51 days | form - | MARKET 0.9% | 09:00 median 67.00 | Matchbook 280.00
    comment: Open To Offers is unexposed, with no recorded form to go on, so any improvement is untapped. He returns after 51 days off and carries 154 lb, which gives little to work with but plenty of scope.
    DATA: model 4.4% | style Held up (led 8% of runs) | runs in data 4 | last 3: 9 Sep Kempton Flat 8f Standard To Slow 9/11; 30 Sep Kempton Flat 8f Standard To Slow 10/11; 26 Oct Kempton (AW) Flat 11f Standard / Slow 10/10 fig 34
    DATA for: Trainer 23% wins (3/13), last 14 days; First-time headgear
    DATA against: Poor recent finishing positions; First run over hurdles in our data

## 12:30 Newbury | race_id rac_32307687308 | Try The BetVictor Win Boost Wheel Maiden Hurdle Race (Novices' Championship Hurdle Series Qualifier) (GBB Race)
Hurdle | Class 4 | 2m0f69y | going Good | Turf | 20 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Windbeneathmywings (hrs_42880796) | 6yo G | 158lb | OR - | draw 0 | jockey Jack Tudor | trainer David Pipe (14d 1/14) | headgear - | last run 726 days | form 1211/ | MARKET 23.1% | 09:00 median 3.50 | Matchbook 3.95 | CHECK (skip line 3.32)
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 726-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Friendly Glance (hrs_62101592) | 4yo G | 158lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 0/19) | headgear - | last run 27 days | form 1-2 | MARKET 16.8% | 09:00 median 5.00 | Matchbook 5.40
    DATA: model 8.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 28 Feb Doncaster NH Flat 16.6f Soft 1/8; 19 Nov Warwick Hurdle 16f Soft 2/15 fig 119
    DATA for: Best recent form figure 119, 11 lb above field average; Last-run finishing speed +5.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 19 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Merlin Allen (hrs_58534784) | 4yo G | 158lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 0/10) | headgear - | wind surgery | last run 41 days | form 133-3 | MARKET 13.2% | 09:00 median 6.00 | Matchbook 7.00
    DATA: model 7.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 21 Feb Kempton NH Flat 16f Good To Soft 3/13; 11 Apr Aintree NH Flat 16.9f Good To Soft 3/20; 5 Nov Newbury Hurdle 16.5f Good To Soft 3/9 fig 112
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Tally Ho Back (hrs_58099447) | 5yo G | 158lb | OR - | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Nigel & Willy Twiston-Davies (14d 6/31) | headgear - | last run 19 days | form 4260-U | MARKET 11.1% | 09:00 median 7.00 | Matchbook 8.60
    DATA: model 1.7% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 18 Jan Windsor NH Flat 16f Soft 6/6; 11 Mar Cheltenham NH Flat 16.4f Good 10/21; 27 Nov Newbury Hurdle 16.5f Good To Soft UR/11
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 1 jumps runs
- Red One (hrs_63840070) | 5yo G | 158lb | OR - | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 4/25) | headgear h (1st time) | last run 216 days | form 2 | MARKET 9.8% | 09:00 median 8.00 | Matchbook 9.60
    DATA: model 10.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 14 May Fontwell NH Flat 17.7f Good 2/12
    DATA for: Last-run finishing speed +8.6% vs that field (finished strongly); First-time headgear
    DATA against: Returns from a 216-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Ma Wang des Bois (hrs_58565521) | 5yo G | 158lb | OR - | draw 0 | jockey Harry Cobden | trainer Emma Lavelle (14d 0/15) | headgear - | last run 32 days | form 25-1 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 12.00
    DATA: model 7.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 21 Feb Kempton NH Flat 16f Good To Soft 5/13; 14 Nov Uttoxeter NH Flat 16f Good 1/12 fig 122
    DATA for: Best recent form figure 122, 14 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Percy de Courcy (hrs_17395013930) | 5yo G | 158lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/93) | headgear - | last run 41 days | form 1-4 | MARKET 6.1% | 09:00 median 11.00 | Matchbook 18.50
    DATA: model 8.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newbury Hurdle 19f Good To Soft 4/10 fig 103
    DATA for: Trainer 23% wins (21/93), last 14 days
    DATA against: Best recent form figure 103, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Realco (hrs_40205508) | 6yo G | 158lb | OR - | draw 0 | jockey Freddie Mitchell(3) | trainer Jamie Moore & Josh Moore (14d 7/26) | headgear - | last run 676 days | form 3112/ | MARKET 5.4% | 09:00 median 13.00 | Matchbook 19.50
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 27% wins (7/26), last 14 days
    DATA against: Returns from a 676-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Somniare (hrs_17394683299) | 4yo G | 158lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 3/17) | headgear - | wind surgery | last run 44 days | form 6 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 170.00
    DATA: model 5.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 2 Nov Southwell NH Flat 16f Good 6/12 fig 104
    DATA for: Last-run finishing speed +3.2% vs that field (finished strongly)
    DATA against: Best recent form figure 104, 4 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Wyrley Birch (hrs_52021340) | 6yo G | 158lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Alan King (14d 0/19) | headgear - | last run 34 days | form 6-4 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 5.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 8 Mar Warwick NH Flat 16f Good To Soft 6/10; 12 Nov Market Rasen Hurdle 16.5f Good To Soft 4/10
    DATA against: Trainer 0 wins from 19 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Hercules Honour (hrs_63618709) | 5yo G | 158lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 2/32) | headgear t | wind surgery | last run 244 days | form 7- | MARKET 0.7% | 09:00 median 101.00 | Matchbook 190.00
    DATA: model 4.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 16 Apr Hereford NH Flat 16.2f Good 7/11
    DATA against: Returns from a 244-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Crystal Connemara (hrs_59710819) | 4yo F | 151lb | OR - | draw 0 | jockey David Bass | trainer Max Comley (14d 0/18) | headgear - | last run 11 days | form 32-466 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 360.00
    DATA: model 2.2% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 16 Oct Uttoxeter NH Flat 16f Good 4/7 fig 101; 14 Nov Uttoxeter Hurdle 20f Good 6/7 fig 95; 5 Dec Chepstow Hurdle 19.5f Good 6/8
    DATA against: Best recent form figure 101, 7 lb below field average; Trainer 0 wins from 18 runs, last 14 days; Last-run finishing speed -2.7% vs that field (faded)
- Lancashire (hrs_47098884) | 5yo G | 158lb | OR - | draw 0 | jockey Lorcan Murtagh | trainer Georgina Nicholls (14d 0/10) | headgear - | last run 539 days | form - | MARKET 0.5% | 09:00 median 151.00 | Matchbook 360.00
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Returns from a 539-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Red Wine Supernova (hrs_50667099) | 5yo M | 151lb | OR - | draw 0 | jockey David Noonan | trainer David Pipe (14d 1/14) | headgear - | last run 17 days | form F/15-8 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 370.00
    DATA: model 3.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 16 Jan Market Rasen NH Flat 16.6f Good To Soft 5/9; 29 Nov Ffos Las Hurdle 16f Good To Soft 8/15
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Brodie's Boy (hrs_37658999) | 5yo G | 158lb | OR - | draw 0 | jockey Isabelle Ryder(5) | trainer Barry Brennan (14d 1/5) | headgear - | last run 15 days | form - | MARKET 0.5% | 09:00 median 151.00 | Matchbook 390.00
    DATA: model 3.4% | style Held up (led 3% of runs) | runs in data 12 | last 3: 13 Oct Wolverhampton Flat 12.2f Standard 7/11; 3 Nov Wolverhampton (AW) Flat 12f Standard 9/11 fig 45; 1 Dec Kempton (AW) Flat 16f Standard / Slow 6/12 fig 47
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Poor recent finishing positions; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- College Road (hrs_63618289) | 5yo G | 158lb | OR - | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/18) | headgear - | last run 10 days | form 1-00 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 440.00
    DATA: model 5.1% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 15 May Aintree NH Flat 16.9f Good 10/14; 6 Dec Huntingdon Hurdle 16f Good 13/15
    DATA against: Trainer 0 wins from 18 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Blackswan d'Oroux (hrs_60250113) | 5yo G | 158lb | OR - | draw 0 | jockey Lorcan Williams | trainer Dan Skelton (14d 21/93) | headgear - | last run 18 days | form 8-58 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 500.00
    DATA: model 3.7% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 9 Jan Exeter NH Flat 16.7f Good To Soft 8/11; 9 Nov Stratford Hurdle 16.5f Good To Soft 5/12 fig 97; 28 Nov Bangor-on-Dee Hurdle 19.5f Good To Soft 8/10
    DATA for: Trainer 23% wins (21/93), last 14 days
    DATA against: Best recent form figure 97, 11 lb below field average; Last-run finishing speed -6.3% vs that field (faded)
- Power of The Sea (hrs_17396983114) | 7yo G | 158lb | OR - | draw 0 | jockey Charlie Price | trainer Robbie Llewellyn (14d 2/4) | headgear - | last run 954 days | form P51/ | MARKET 0.4% | 09:00 median 151.00 | Matchbook 400.00
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 954-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Beau Merle (hrs_63171675) | 5yo G | 158lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Faye Bramley (14d 0/10) | headgear - | last run 26 days | form 4-7 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 520.00
    DATA: model 4.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 1 Apr Wincanton NH Flat 15.2f Good 4/8; 20 Nov Chepstow Hurdle 16f Soft 7/14
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -3.3% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Jim Santiago Bowie (hrs_62006637) | 5yo G | 158lb | OR - | draw 0 | jockey Harry Bannister | trainer Dominic Ffrench Davis (14d 0/2) | headgear - | last run 27 days | form 79-8 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 480.00
    DATA: model 1.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 26 Feb Taunton NH Flat 16.5f Good To Soft 7/12; 16 Apr Hereford NH Flat 16.2f Good 9/11; 19 Nov Warwick Hurdle 16f Soft 8/14
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 1:00 Newbury | race_id rac_32307689245 | GHE Solar & OVO Thames West 'Chasing Excellence' Beginners' Steeple Chase (GBB Race)
Chase | Class 3 | 2m7f91y | going Good | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Lone leader - Reckless Spending is the only habitual front-runner and may be allowed an easy lead.
- Reckless Spending (hrs_46013737) | 6yo G | 159lb | OR 134 | draw 0 | jockey James Bowen | trainer Nicky Henderson (14d 4/25) | headgear - | last run 23 days | form 7171-2 | MARKET 37.7% | 09:00 median 2.38 | Matchbook 2.58
    comment: He has run over today's trip and going before.
    DATA: model 27.8% | style Leader (led 43% of runs) | runs in data 4 | last 3: 14 Feb Haydock Hurdle 24.3f Good To Soft 7/9; 18 Apr Bangor-on-Dee Hurdle 23.1f Good 1/5; 23 Nov Huntingdon Chase 23.5f Good 2/5 fig 117
    DATA for: Official rating 134, 8 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs
- Klimt Madrik (hrs_39431784) | 6yo G | 159lb | OR 135 | draw 0 | jockey Kevin Brogan | trainer Toby Lawes (14d 0/3) | headgear - | last run 40 days | form 128-22 | MARKET 36.3% | 09:00 median 2.50 | Matchbook 2.66
    comment: Klimt Madrik arrives in cracking nick, second last time out and second two starts back, with a win five starts back in the book, and he has run on today's going before.
    DATA: model 21.1% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 11 Mar Cheltenham Hurdle 21f Good 8/21; 21 Oct Worcester Chase 20f Good To Soft 2/6 fig 121; 6 Nov Aintree Chase 25f Good To Soft 2/3 fig 124
    DATA for: Best recent form figure 124, 6 lb above field average; Official rating 135, 9 lb above field average; Good recent finishing positions
- Lieutenant Mayne (hrs_34373724) | 7yo G | 159lb | OR 131 | draw 0 | jockey Sean Bowen | trainer Jamie Snowden (14d 7/20) | headgear - | last run 567 days | form 651/1- | MARKET 15.5% | 09:00 median 5.50 | Matchbook 6.60
    comment: Lieutenant Mayne has won his last two starts and has run over today's trip and going, while his yard is in cracking form at 7 from 20 in the last 14 days. The big risk is a 567-day absence, and 159 lb is a hefty burden to carry off a mark of 131.
    DATA: model 13.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 131, 5 lb above field average; Trainer 35% wins (7/20), last 14 days
    DATA against: Returns from a 567-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Yellow Car (hrs_40473559) | 8yo G | 159lb | OR 139 | draw 0 | jockey Nick Slatter(3) | trainer David Killahena & Graeme McPherson (14d 0/10) | headgear - | last run 642 days | form 15314/ | MARKET 6.8% | 09:00 median 13.00 | Matchbook 14.50
    comment: Yellow Car has two wins in his last five starts, including a victory two starts back, and was fourth last time out, while he has run over today's trip and on this going before.
    DATA: model 14.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 139, 13 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Returns from a 642-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Escort'kheops (hrs_40920411) | 6yo G | 159lb | OR 110 | draw 0 | jockey Bryan Carver | trainer Laura Horsfall (14d 0/5) | headgear - | last run 23 days | form 212-34 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 38.00
    comment: Escort'kheops has been progressively slipping, from a win four starts back to a third, then a fourth last time out, and he carries 159 lb off an official mark of 110 after 23 days off.
    DATA: model 18.0% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 31 Mar Bangor-on-Dee Hurdle 23.1f Good 2/8; 27 Oct Bangor-on-Dee Chase 20.5f Good To Soft 3/13 fig 112; 23 Nov Bangor-on-Dee Chase 24f Good To Soft 4/12 fig 105
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 112, 6 lb below field average; Official rating 110, 16 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Way Out (hrs_27794067) | 9yo G | 159lb | OR 105 | draw 0 | jockey James Best | trainer Syd Hosie (14d 2/11) | headgear p (1st time) | last run 30 days | form 050/P7 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 280.00
    comment: The main risk is a form line reading seventh last time and pulled up two starts back.
    DATA: model 5.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 9 Oct Chepstow Hurdle 19.5f Good To Soft PU/15; 16 Nov Plumpton Hurdle 20.5f Good To Soft 7/10
    DATA for: First-time headgear
    DATA against: Official rating 105, 21 lb below field average; Last-run finishing speed -3.6% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over fences in our data

## 1:35 Newbury | race_id rac_32307691182 | Amber River Life Landscape EBF 'National Hunt' Novices' Hurdle Race (Qualifier) (GBB Race)
Hurdle | Class 3 | 2m4f118y | going Good | Turf | 8 runners | rating band - | age 4-6yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Moulins Rouge (hrs_58033395) | 4yo G | 164lb | OR 130 | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 4/25) | headgear - | last run 214 days | form 62-1 | MARKET 47.4% | 09:00 median 1.83 | Matchbook 1.97
    DATA: model 20.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 214-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Eastern Rock (hrs_52495303) | 5yo G | 160lb | OR 116 | draw 0 | jockey Ben Jones | trainer Emma Lavelle (14d 0/15) | headgear - | last run 34 days | form P12-41 | MARKET 22.0% | 09:00 median 3.75 | Matchbook 4.40
    DATA: model 28.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 17 Mar Exeter NH Flat 16.7f Good To Soft 2/10; 21 Oct Fontwell Hurdle 19f Soft 4/11 fig 106; 12 Nov Market Rasen Hurdle 20.5f Good To Soft 1/9 fig 111
    DATA for: Best recent form figure 111, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- The Walk (hrs_58282980) | 5yo G | 160lb | OR - | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 3/28) | headgear - | last run 25 days | form 10-1U | MARKET 19.0% | 09:00 median 4.35 | Matchbook 5.10
    DATA: model 13.3% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 22 Oct Ffos Las Hurdle 16f Soft 1/10 fig 117; 21 Nov Ascot Hurdle 21.5f Good To Firm UR/6
    DATA for: Best recent form figure 117, 11 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs
- Supreme Ryder (hrs_17396986243) | 4yo G | 154lb | OR - | draw 0 | jockey James Bowen | trainer Nicky Henderson (14d 4/25) | headgear - | last run - days | form - | MARKET 4.6% | 09:00 median 17.00 | Matchbook 21.00
    DATA: model 8.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Francisco Alvares (hrs_17394316163) | 4yo G | 154lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/93) | headgear - | last run 19 days | form 45 | MARKET 3.3% | 09:00 median 23.00 | Matchbook 32.00
    DATA: model 5.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 Nov Southwell NH Flat 16f Good 4/7 fig 101; 27 Nov Newbury Hurdle 16.5f Good To Soft 5/12 fig 98
    DATA for: Trainer 23% wins (21/93), last 14 days
    DATA against: Best recent form figure 101, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Stars Aligning (hrs_62549214) | 4yo G | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 0/19) | headgear h | last run 20 days | form 2-5 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 50.00
    DATA: model 11.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 14 Mar Kempton NH Flat 16f Good 2/10; 26 Nov Market Rasen Hurdle 16.5f Good To Soft 5/8 fig 106
    DATA against: Trainer 0 wins from 19 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Ballyboy Prince (hrs_17394537279) | 4yo G | 154lb | OR - | draw 0 | jockey Robert Dunne | trainer Dan Skelton (14d 21/93) | headgear - | last run 22 days | form UU-66 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 160.00
    DATA: model 6.9% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 3 Nov Lingfield Hurdle 16f Good 6/11 fig 101; 24 Nov Southwell Hurdle 16f Good 6/12 fig 101
    DATA for: Trainer 23% wins (21/93), last 14 days
    DATA against: Best recent form figure 101, 5 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Clonagoose (hrs_17394732320) | 5yo G | 154lb | OR - | draw 0 | jockey Bryan Carver | trainer Dean Summersby (14d 0/3) | headgear - | last run 12 days | form 111708 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 240.00
    DATA: model 5.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Nov Worcester Hurdle 16f Good To Soft 7/16 fig 102; 20 Nov Chepstow Hurdle 16f Soft 11/14; 4 Dec Exeter Hurdle 16.5f Good 8/14 fig 99
    DATA against: Best recent form figure 102, 4 lb below field average; Poor recent finishing positions

## 2:10 Newbury | race_id rac_32307693119 | BetVictor Favourite Things Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m0f92y | going Good | Turf | 5 runners | rating band 0-140 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Javert Allen (hrs_32808734) | 7yo G | 158lb | OR 130 | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 0/10) | headgear - | last run 39 days | form 2350-1 | MARKET 38.9% | 09:00 median 2.25 | Matchbook 2.60
    comment: Won last time out and has finished in the first three in three of his last five, so Javert Allen arrives in good heart, and he has run over today's trip and going before.
    DATA: model 30.8% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 21 Feb Kempton Chase 20.5f Good To Soft 5/9; 9 Apr Aintree Chase 15.8f Good To Soft 10/15; 7 Nov Aintree Chase 16f Good To Soft 1/10 fig 130
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- David's Well (hrs_34073179) | 7yo G | 163lb | OR 135 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 4/19) | headgear - | last run 368 days | form 11/11- | MARKET 29.2% | 09:00 median 3.25 | Matchbook 3.25
    comment: Four wins in his last four starts, including last time out, makes David's Well a serious threat, and he has run over today's trip. The one big risk is a 368-day absence, and he also carries 163 lb off an official mark of 135.
    DATA: model 16.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (4/19), last 14 days
    DATA against: Returns from a 368-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Stencil (hrs_41325242) | 5yo G | 162lb | OR 134 | draw 0 | jockey Harry Cobden | trainer Tom George (14d 0/5) | headgear h | last run 18 days | form 10P-6B | MARKET 11.9% | 09:00 median 7.50 | Matchbook 8.40
    comment: Stencil makes plenty of appeal, a winner five starts back who was brought down last time out through no fault of his own, and he's fresh after 18 days and has run over today's trip and going.
    DATA: model 13.3% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 9 Apr Aintree Chase 15.8f Good To Soft PU/15; 6 Nov Aintree Chase 16f Good To Soft 6/6 fig 124; 28 Nov Newbury Chase 16.5f Good BD/11
    DATA for: Has won at this trip or further
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Tour Ovalie (hrs_31965738) | 7yo M | 146lb | OR 118 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/29) | headgear - | last run 31 days | form 0-8315 | MARKET 11.1% | 09:00 median 8.00 | Matchbook 9.00
    comment: Tour Ovalie was fifth last time out, 31 days ago, and her trainer is 0/29 in the last 14 days, which makes her hard to fancy under 146 lb. In her favour, she was a winner two starts back and has run over this trip and going before.
    DATA: model 18.5% | style Held up (led 3% of runs) | runs in data 7 | last 3: 12 Oct Worcester Chase 16.5f Good To Soft 3/6; 4 Nov Chepstow Chase 16f Good 1/4 fig 114; 15 Nov Cheltenham Chase 16f Good 5/9 fig 110
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 14 lb less than average
    DATA against: Best recent form figure 114, 12 lb below field average; Official rating 118, 14 lb below field average; Trainer 0 wins from 29 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Teddy Blue (hrs_24638887) | 8yo G | 169lb | OR 141 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/15) | headgear t | last run 19 days | form 1P3-8F | MARKET 8.9% | 09:00 median 10.00 | Matchbook 11.50
    comment: Teddy Blue has a win five starts back and a third three starts back, and he has run over today's trip and on this going before.
    DATA: model 20.6% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 25 Apr Sandown Chase 22.7f Good 3/5; 31 Oct Ascot Chase 17f Good 8/11 fig 138; 27 Nov Newbury Chase 20f Good F/5
    DATA for: Best recent form figure 138, 12 lb above field average; Official rating 141, 9 lb above field average; Trainer 20% wins (3/15), last 14 days; Has won at this trip or further
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs

## 2:45 Newbury | race_id rac_32307695056 | BetVictor Wishes You A Merry Christmas Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m3f187y | going Good | Turf | 10 runners | rating band 0-125 | age 4yo+
DATA pace: Even - Two likely leaders (Chuggy, Soldierofthestorm). A fair, even gallop is most likely.
- Chuggy (hrs_40473482) | 6yo G | 166lb | OR 122 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/93) | headgear - | last run 18 days | form 125-47 | MARKET 24.8% | 09:00 median 3.50 | Matchbook 3.85 | CHECK (skip line 3.32)
    comment: The risk is a seventh last time out and a hefty 166 lb to carry.
    DATA: model 5.5% | style Leader (led 38% of runs) | runs in data 3 | last 3: 14 Mar Kempton Chase 18f Good 5/6; 11 Nov Bangor-on-Dee Chase 20.5f Good 4/5 fig 118; 28 Nov Newbury Chase 22.5f Good 7/17 fig 116
    DATA for: Best recent form figure 118, 7 lb above field average; Trainer 23% wins (21/93), last 14 days
- Captain Bellamy (hrs_35150290) | 7yo G | 168lb | OR 124 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 4/19) | headgear - | last run 271 days | form /5262- | MARKET 17.2% | 09:00 median 5.00 | Matchbook 5.70
    comment: Captain Bellamy was second last time out and also finished a second three starts back, yet he is winless in his last four and returns after 271 days off; he has run over today's trip and going, but 168 lb is a hefty burden for a midfield-rated runner.
    DATA: model 14.1% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 7 Feb Newbury Chase 23.4f Heavy 6/10; 20 Mar Newbury Chase 22.4f Good To Soft 2/5
    DATA for: Official rating 124, 5 lb above field average; Trainer 21% wins (4/19), last 14 days; Last-run finishing speed +3.8% vs that field (finished strongly)
    DATA against: Carries 5 lb more than average; Returns from a 271-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Nice One Eric (hrs_57942031) | 5yo G | 154lb | OR 110 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 3/17) | headgear p | last run 15 days | form 71P-P2 | MARKET 17.2% | 09:00 median 5.00 | Matchbook 5.60
    comment: Nice One Eric was second last time out 15 days ago, and he has run over today's trip and going, but two pulled-up efforts before that and a seventh five starts back make him hard to trust.
    DATA: model 10.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 17 Apr Ayr Hurdle 20.5f Soft PU/9; 5 Nov Newcastle Chase 20f Good PU/5; 1 Dec Southwell Chase 20.5f Good To Soft 2/8 fig 111
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Official rating 110, 9 lb below field average; Pulled up in 2 of its last 5 jumps runs
- Duffry Trixs (hrs_35054775) | 7yo G | 168lb | OR 124 | draw 0 | jockey Harry Bannister | trainer Richard Bandey (14d 0/3) | headgear - | last run 39 days | form 062-D1 | MARKET 13.4% | 09:00 median 6.50 | Matchbook 7.20
    DATA: model 21.5% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 8 Apr Fontwell Hurdle 19.1f Good To Soft 2/8; 11 May Southwell Hurdle 20.4f Good 1/10; 7 Nov Uttoxeter Chase 20f Good 1/7 fig 115
    DATA for: Best recent form figure 115, 4 lb above field average; Official rating 124, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Carries 5 lb more than average
- Issar d'Airy (hrs_29509004) | 8yo G | 166lb | OR 122 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 7/26) | headgear p | last run 19 days | form 22/8-3 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 13.50
    DATA: model 5.9% | style Unknown | runs in data 1 | last 3: 27 Nov Newbury Chase 20f Good 3/5 fig 106
    DATA for: Trainer 27% wins (7/26), last 14 days
    DATA against: Best recent form figure 106, 5 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Last-run finishing speed -3.1% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Rath Gaul Hill (hrs_29816619) | 8yo G | 160lb | OR 116 | draw 0 | jockey Sean Bowen | trainer Samuel Drinkwater (14d 1/7) | headgear tp | last run 274 days | form 83P41- | MARKET 6.0% | 09:00 median 13.00 | Matchbook 18.50
    comment: The risk is a 274-day absence, with 160 lb to carry.
    DATA: model 11.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 31 Jan Sandown Chase 15.4f Soft PU/11; 27 Feb Newbury Chase 16.4f Good To Soft 4/4; 17 Mar Wetherby Chase 19.4f Good To Soft 1/7
    DATA for: Last-run finishing speed +4.6% vs that field (finished strongly)
    DATA against: Returns from a 274-day break; Pulled up in 1 of its last 3 jumps runs
- Soldierofthestorm (hrs_32653754) | 8yo G | 165lb | OR 121 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 2/32) | headgear - | last run 229 days | form 12140- | MARKET 5.8% | 09:00 median 15.00 | Matchbook 16.50
    comment: Soldierofthestorm won twice in his last five starts, a winner three starts back and five starts back, and has run over today's trip and going, but he was unplaced last time out and returns after 229 days off under 165 lb, which tempers enthusiasm for a midfield profile.
    DATA: model 8.0% | style Leader (led 38% of runs) | runs in data 4 | last 3: 7 Mar Sandown Chase 20.1f Soft 1/5; 14 Apr Newton Abbot Chase 21f Good 4/4; 1 May Punchestown Chase 20.2f Yielding 11/22
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -4.7% vs that field (faded); Returns from a 229-day break; Race comments mention jumping mistakes in 2 of its last 4 runs
- Fierce Warrior (hrs_34961402) | 7yo G | 166lb | OR 122 | draw 0 | jockey James Bowen | trainer Nicky Henderson (14d 4/25) | headgear p | wind surgery | last run 23 days | form 1P28-P | MARKET 3.6% | 09:00 median 23.00 | Matchbook 28.00
    DATA: model 10.9% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 22 Mar Carlisle Chase 24.5f Good To Soft 2/12; 15 Apr Haydock Chase 28.4f Good 8/11; 23 Nov Kempton Chase 24f Good PU/5
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Ukantango (hrs_24675203) | 9yo G | 155lb | OR 111 | draw 0 | jockey Robert Dunne | trainer Rob Summers (14d 0/2) | headgear t | last run 43 days | form 1-4942 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 65.00
    comment: Ukantango was second last time out, but he is a fourth two starts back and a ninth three starts back, with his only win five starts back, and he returns after 43 days carrying 155 lb.
    DATA: model 5.2% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 22 May Worcester Chase 20f Good 9/9; 15 Jul Uttoxeter Chase 20f Good 4/5; 3 Nov Warwick Chase 20f Good 2/4 fig 106
    DATA for: Last-run finishing speed +3.6% vs that field (finished strongly); Has won at this trip or further; Carries 8 lb less than average
    DATA against: Best recent form figure 106, 5 lb below field average; Official rating 111, 8 lb below field average
- Sherborne (hrs_21267617) | 10yo G | 161lb | OR 117 | draw 0 | jockey Freddie Gingell | trainer Joe Tizzard (14d 3/28) | headgear t | last run 36 days | form 114-54 | MARKET 2.1% | 09:00 median 41.00 | Matchbook 50.00
    comment: Sherborne has two wins in his last five starts, though he's finished a fourth last time out, a fifth two starts back and a fourth three starts back since then, and he returns after 36 days.
    DATA: model 7.5% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 16 Apr Hereford Chase 20.9f Good 4/5; 14 Oct Ffos Las Chase 24f Soft 5/8; 10 Nov Huntingdon Chase 23.5f Good 4/5 fig 109
    DATA for: Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights)

## 3:20 Newbury | race_id rac_32307696993 | OLBG Racing Syndicates Fillies' "Junior" National Hunt Flat Race (GBB Race)
NH Flat | Class 4 | 2m0f69y | going Good | Turf | 11 runners | rating band - | age 3yo
DATA pace: Unclear - Running styles known for only 5 of 11 runners.
- And So It Begins (hrs_17394599859) | 3yo F | 161lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Anthony Honeyball (14d 2/20) | headgear - | last run 48 days | form 1 | MARKET 19.9% | 09:00 median 4.00 | Matchbook 4.80 | CHECK (skip line 3.80)
    comment: The main risk is a 48-day layoff, which leaves fitness the one question.
    DATA: model 16.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Stratford NH Flat 16.5f Good To Soft 1/9 fig 108
    DATA for: Best recent form figure 108, 5 lb above field average; Last-run finishing speed +8.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Starfire Forlonge (hrs_17396989372) | 3yo F | 154lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Jamie Snowden (14d 7/20) | headgear - | wind surgery | last run - days | form - | MARKET 16.4% | 09:00 median 4.50 | Matchbook 6.20
    comment: Unraced and open to any amount of improvement, Starfire Forlonge makes her debut with no form to lean on, though she's in capable hands with a yard that has landed seven of its last 20 runners and carries 154 lb.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 35% wins (7/20), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Katies Turn (hrs_17395266336) | 3yo F | 154lb | OR - | draw 0 | jockey Aamilah Aswat(7) | trainer Kim Bailey & Mat Nicholls (14d 1/14) | headgear - | last run 35 days | form 2 | MARKET 16.0% | 09:00 median 5.00 | Matchbook 5.90
    comment: Katies Turn finished second last time out and has run over today's trip and going before, though she is yet to win in her last start.
    DATA: model 6.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 11 Nov Warwick NH Flat 16f Good 2/7 fig 113
    DATA for: Best recent form figure 113, 10 lb above field average; Last-run finishing speed +4.7% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Sarah's Surprise (hrs_17395915082) | 3yo F | 154lb | OR - | draw 0 | jockey Adam Wedge | trainer Nick Scholfield (14d 0/7) | headgear - | last run - days | form - | MARKET 8.3% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Jax Diva (hrs_17396988329) | 3yo F | 154lb | OR - | draw 0 | jockey Tom Cannon | trainer Lucy Wadham (14d 1/6) | headgear - | last run - days | form - | MARKET 8.2% | 09:00 median 11.00 | Matchbook 11.00
    comment: Jax Diva is an unraced debutante with no form to go on, so she's wholly unexposed and open to improvement. She carries 154 lb, and any promise will have to come from what she shows on the day.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Karalee's Legacy (hrs_17396174789) | 3yo F | 161lb | OR - | draw 0 | jockey Luke Scott(3) | trainer Dr Richard Newland (14d 1/12) | headgear - | last run 18 days | form 1 | MARKET 7.6% | 09:00 median 11.00 | Matchbook 12.50
    comment: The main risk is the hefty 161 lb she must carry.
    DATA: model 10.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 28 Nov Doncaster NH Flat 16.5f Good To Soft 1/8 fig 110
    DATA for: Best recent form figure 110, 7 lb above field average; Last-run finishing speed +4.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Amphibia (hrs_17396987286) | 3yo F | 154lb | OR - | draw 0 | jockey Harry Cobden | trainer Alan King (14d 0/19) | headgear - | last run - days | form - | MARKET 7.3% | 09:00 median 12.00 | Matchbook 12.50
    comment: Amphibia is an unraced filly with no form to assess, so she's a pure unknown and open to plenty of improvement. She carries 154 lb on debut, and with nothing to judge her on, she's an unexposed sort.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 19 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Teresa (hrs_17396990415) | 3yo F | 154lb | OR - | draw 0 | jockey Paul O'Brien | trainer Hughie Morrison (14d 0/9) | headgear - | last run - days | form - | MARKET 7.3% | 09:00 median 12.00 | Matchbook 12.50
    comment: Teresa is an unraced filly with no form to assess, so she arrives unexposed and open to plenty of improvement. She carries 154 lb on debut, and the lack of a previous run leaves her a blank canvas.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Fohlly (hrs_17395798266) | 3yo F | 154lb | OR - | draw 0 | jockey Kevin Brogan | trainer Toby Lawes (14d 0/3) | headgear - | last run 25 days | form 3 | MARKET 7.1% | 09:00 median 12.00 | Matchbook 13.00
    comment: Fohlly sits a solid third last time out just 25 days ago, a fresh enough turnaround, and has run over today's trip and going before.
    DATA: model 6.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Huntingdon NH Flat 16f Good 3/12 fig 94
    DATA against: Best recent form figure 94, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Star of Joy (hrs_17395267379) | 3yo F | 154lb | OR - | draw 0 | jockey Ben Jones | trainer Jonathan Portman (14d 1/9) | headgear - | last run 35 days | form 6 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 220.00
    comment: Star of Joy was only sixth last time out and is yet to win in her recent form, which makes her hard to fancy after 35 days off and carrying 154 lb.
    DATA: model 4.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Nov Warwick NH Flat 16f Good 6/7 fig 88
    DATA against: Best recent form figure 88, 15 lb below field average; Last-run finishing speed -2.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- The Bigbury Bullet (hrs_17395916125) | 3yo F | 154lb | OR - | draw 0 | jockey Ben Godfrey | trainer Nigel Hawke (14d 1/9) | headgear - | last run - days | form - | MARKET 1.0% | 09:00 median 81.00 | Matchbook 150.00
    comment: The Bigbury Bullet is unexposed with no recorded form to lean on, so this filly's debut is one to watch for signs of progress. She carries 154 lb, and there is plenty of room for improvement.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
