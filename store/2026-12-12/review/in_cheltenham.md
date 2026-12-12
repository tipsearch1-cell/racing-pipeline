# Card review packet: Cheltenham, 2026-12-12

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
{"meeting": "cheltenham", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:05 Cheltenham | race_id rac_32307363829 | JCB Triumph Trial Juvenile Hurdle Race (Novices' Championship Hurdle Series Qualifier) (GBB Race)
Hurdle | Class 2 | 2m0f87y | going Good | Turf | 5 runners | rating band - | age 3yo
DATA pace: Lone leader - Royal Bones is the only habitual front-runner and may be allowed an easy lead.
- Television (hrs_62645485) | 3yo C | 154lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/85) | headgear - | last run 220 days | form 6D-D | MARKET 52.2% | 09:00 median 1.81 | Matchbook 1.84
    DATA: model 11.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 25% wins (21/85), last 14 days
    DATA against: Returns from a 220-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Don Dandy (hrs_63971166) | 3yo G | 161lb | OR 126 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 8/56) | headgear t (1st time) | wind surgery | last run 28 days | form 421-23 | MARKET 31.7% | 09:00 median 2.88 | Matchbook 3.10
    DATA: model 48.5% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 25 Oct Market Rasen Hurdle 16.5f Good To Soft 2/7 fig 102; 14 Nov Cheltenham Hurdle 16.5f Good 3/8 fig 108
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly); Good recent finishing positions; First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- Pantile's Gift (hrs_50435119) | 3yo G | 154lb | OR 110 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 3/17) | headgear - | last run 19 days | form 33 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 18.50
    DATA: model 15.3% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 21 Apr Yarmouth Flat 10.1f Good To Firm 8/9; 5 Nov Plumpton Hurdle 16f Good 3/4 fig 88; 23 Nov Kempton Hurdle 16f Good 3/10 fig 106
    DATA for: Good recent finishing positions
- Tokyo Tower (hrs_66160752) | 3yo G | 154lb | OR - | draw 0 | jockey Jack Tudor | trainer Oliver Greenall & Josh Guerriero (14d 0/20) | headgear t | last run 63 days | form 7 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 21.00
    DATA: model 13.4% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 26 Jun Curragh Flat 10f Good 6/11; 19 Jul Curragh Flat 12f Good To Firm 1/6; 10 Oct Chepstow Hurdle 16.1f Good To Soft 7/11
    DATA against: Trainer 0 wins from 20 runs, last 14 days; Last-run finishing speed -6.0% vs that field (faded)
- Royal Bones (hrs_65005367) | 3yo G | 154lb | OR - | draw 0 | jockey Harry Cobden | trainer Neil Mulholland (14d 3/37) | headgear - | last run 61 days | form - | MARKET 5.2% | 09:00 median 15.00 | Matchbook 23.00
    DATA: model 11.4% | style Leader (led 29% of runs) | runs in data 5 | last 3: 5 Sep Navan Flat 10f Good 3/21; 21 Sep Listowel Flat 9f Yielding 12/13; 12 Oct Roscommon Flat 10.4f Soft 2/5
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: First run over hurdles in our data

## 12:40 Cheltenham | race_id rac_32307365766 | Michael Eakins Senior Novices' Limited Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 3m1f0y | going Good | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Strong pace - 4 habitual front-runners (Quebecois, Tormund Giantsbane, Bill Joyce, Etna Bianco). A contested lead should set things up for horses coming from behind.
- Tormund Giantsbane (hrs_40647334) | 6yo G | 160lb | OR 135 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/85) | headgear - | last run 25 days | form 1412-3 | MARKET 26.3% | 09:00 median 3.50 | Matchbook 3.70 | CHECK (skip line 3.32)
    comment: The main risk is the 160 lb he carries, a hefty burden.
    DATA: model 16.0% | style Prominent (led 54% of runs) | runs in data 3 | last 3: 27 Feb Doncaster Hurdle 24.4f Good To Soft 1/4; 22 Apr Perth Hurdle 23.9f Good 2/4; 17 Nov Carlisle Chase 20f Good 3/6 fig 117
    DATA for: Trainer 25% wins (21/85), last 14 days; Good recent finishing positions
    DATA against: Best recent form figure 117, 8 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 3 of its last 3 runs
- Quebecois (hrs_34457262) | 7yo G | 164lb | OR 139 | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 2/19) | headgear t | last run 28 days | form 23P-25 | MARKET 20.2% | 09:00 median 4.33 | Matchbook 4.90
    comment: Quebecois has been in the frame in three of his last five, including a second two starts back, and has run over today's trip and on this going before.
    DATA: model 17.1% | style Leader (led 54% of runs) | runs in data 6 | last 3: 18 Apr Ayr Chase 31.8f Heavy PU/16; 17 Oct Newton Abbot Chase 21f Good 2/4 fig 124; 14 Nov Cheltenham Chase 20f Good 5/10 fig 136
    DATA for: Best recent form figure 136, 11 lb above field average; Official rating 139, 9 lb above field average
    DATA against: Carries 9 lb more than average; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Champagne Chic (hrs_48700505) | 6yo G | 152lb | OR 127 | draw 0 | jockey Ben Jones | trainer Jeremy Scott (14d 0/10) | headgear p | last run 20 days | form 100-82 | MARKET 16.8% | 09:00 median 5.50 | Matchbook 5.70
    comment: The risk is a burden of 152 lb, plus an eighth two starts back that shows his form can dip.
    DATA: model 11.2% | style Prominent (led 38% of runs) | runs in data 6 | last 3: 30 Apr Punchestown Hurdle 23.5f Yielding 22/24; 24 Oct Cheltenham Hurdle 24f Good 8/19 fig 122; 22 Nov Exeter Chase 24f Good 2/5 fig 125
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 10 runs, last 14 days
- Bill Joyce (hrs_34361572) | 7yo G | 157lb | OR 132 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 3/35) | headgear - | last run 29 days | form /PP-33 | MARKET 11.5% | 09:00 median 7.50 | Matchbook 8.80
    comment: Bill Joyce arrives in better heart, third last time out and another third two starts back after two pulled-up efforts, and he has run over today's trip and going before.
    DATA: model 8.8% | style Leader (led 38% of runs) | runs in data 3 | last 3: 8 Mar Warwick Hurdle 26f Good To Soft PU/7; 21 Oct Worcester Chase 20f Good To Soft 3/6 fig 114; 13 Nov Cheltenham Chase 25f Good 3/5 fig 131
    DATA for: Best recent form figure 131, 6 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Pulled up in 1 of its last 3 jumps runs; Pace: likely to be taken on for the lead
- Go To War (hrs_29523109) | 8yo G | 155lb | OR 130 | draw 0 | jockey Paul O'Brien | trainer Nicky Henderson (14d 5/26) | headgear - | last run 35 days | form P173-1 | MARKET 9.2% | 09:00 median 9.00 | Matchbook 11.50
    comment: Go To War arrives a last-time-out winner, with a third two starts back and another win four starts back, and he has run over today's trip and going.
    DATA: model 20.5% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 14 Feb Haydock Hurdle 24.3f Good To Soft 7/13; 24 Apr Perth Hurdle 26.6f Good 3/12; 7 Nov Uttoxeter Chase 24f Good 1/5 fig 121
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 121, 4 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Etna Bianco (hrs_412693484) | 6yo G | 151lb | OR 126 | draw 0 | jockey Harry Cobden | trainer Joe Tizzard (14d 4/26) | headgear t | last run 22 days | form 1542-1 | MARKET 8.0% | 09:00 median 11.00 | Matchbook 12.50
    comment: Etna Bianco arrives in fine heart, a winner last time out and second two starts back, and he has run on today's going, but he carries 151 lb off a mark of 126.
    DATA: model 14.9% | style Leader (led 38% of runs) | runs in data 3 | last 3: 14 Feb Ascot Hurdle 19.3f Good To Soft 4/6; 14 Mar Kempton Hurdle 21f Good 2/5; 20 Nov Ascot Chase 21f Good 1/1 fig 125
    DATA for: Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Call Me Legend (hrs_40646984) | 6yo G | 147lb | OR 122 | draw 0 | jockey Jack Stenhouse(7) | trainer Philip Hobbs & Johnson White (14d 3/22) | headgear p | last run 27 days | form 222-32 | MARKET 8.0% | 09:00 median 11.00 | Matchbook 12.50
    comment: Call Me Legend has been placed in all five recent runs, including a second last time out, yet he is winless in that spell and has often come up just short.
    DATA: model 11.4% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 4 Apr Newton Abbot Hurdle 26.5f Good 2/7; 22 Oct Ffos Las Chase 24f Soft 3/7 fig 116; 15 Nov Fontwell Chase 27.5f Soft 2/11 fig 120
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 120, 5 lb below field average; Official rating 122, 8 lb below field average

## 1:15 Cheltenham | race_id rac_32307367703 | Quintessentially Mares' Handicap Steeple Chase (Challenger Mares' Steeple Chase Series Qualifier) (GBB Race)
Chase | Class 3 | 2m4f44y | going Good | Turf | 13 runners | rating band 0-125 | age 4yo+
DATA pace: Strong pace - 4 habitual front-runners (Mighty Fleur, Whermyrosemarygoes, Bobbi's Beauty, Ballyhiho). A contested lead should set things up for horses coming from behind.
- Whermyrosemarygoes (hrs_17389398418) | 5yo M | 157lb | OR 114 | draw 0 | jockey Harry Cobden | trainer Faye Bramley (14d 0/7) | headgear p | last run 29 days | form 2-3122 | MARKET 16.2% | 09:00 median 5.00 | Matchbook 6.00 | CHECK (skip line 4.75)
    comment: Placed in all five recent runs, including a second last time out and a win three starts back, Whermyrosemarygoes has run on today's going before and returns after 29 days.
    DATA: model 11.4% | style Leader (led 54% of runs) | runs in data 3 | last 3: 24 Jul Uttoxeter Hurdle 15.8f Good 1/13; 29 Aug Cartmel Hurdle 17.2f Good 2/9; 13 Nov Cheltenham Hurdle 16.5f Good 2/16 fig 112
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: First run over fences in our data; Pace: likely to be taken on for the lead
- Party Vibes (hrs_34571411) | 8yo M | 168lb | OR 125 | draw 0 | jockey Sam Twiston-Davies | trainer Henry Daly (14d 1/15) | headgear - | last run 23 days | form P51-51 | MARKET 13.5% | 09:00 median 6.00 | Matchbook 7.20
    comment: Party Vibes won last time out and a win three starts back adds to a solid recent record, and she returns fresh after 23 days having run over today's trip and going before.
    DATA: model 13.4% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 6 Apr Hereford Chase 20.9f Good 1/4; 2 May Uttoxeter Chase 24f Good 5/6; 19 Nov Warwick Hurdle 21f Soft 1/9 fig 119
    DATA for: Best recent form figure 119, 7 lb above field average; Official rating 125, 13 lb above field average; Last-run finishing speed +3.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 12 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Kalista Love (hrs_40352487) | 6yo M | 154lb | OR 111 | draw 0 | jockey Caoilin Quinn | trainer Tom Symonds (14d 2/11) | headgear p (1st time) | last run 33 days | form 5316-3 | MARKET 11.0% | 09:00 median 7.50 | Matchbook 8.80
    comment: She has run over today's trip and is fresh after 33 days off, yet that is thin support.
    DATA: model 8.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 13 Feb Fakenham Chase 21.2f Soft 1/4; 20 Mar Newbury Chase 22.4f Good To Soft 6/11; 9 Nov Stratford Chase 21f Good To Soft 3/6 fig 107
    DATA for: Has won at this trip or further; Good recent finishing positions; First-time headgear; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 107, 5 lb below field average
- Shakeyatailfeather (hrs_34845902) | 7yo M | 164lb | OR 121 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/85) | headgear - | last run 21 days | form 77-3U5 | MARKET 9.9% | 09:00 median 8.00 | Matchbook 10.00
    comment: The main risk is that she's yet to win and carries 164 lb.
    DATA: model 4.3% | style Held up (led 5% of runs) | runs in data 6 | last 3: 31 Oct Ascot Chase 17f Good 3/11 fig 122; 15 Nov Cheltenham Chase 16f Good UR/9; 21 Nov Ascot Chase 17f Good To Firm 5/7 fig 112
    DATA for: Best recent form figure 122, 10 lb above field average; Official rating 121, 9 lb above field average; Trainer 25% wins (21/85), last 14 days; Pace: a contested lead should suit its hold-up style
    DATA against: Last-run finishing speed -2.9% vs that field (faded); Carries 8 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Mighty Fleur (hrs_40959219) | 6yo M | 167lb | OR 124 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 0/15) | headgear p | last run 31 days | form -11113 | MARKET 9.7% | 09:00 median 8.50 | Matchbook 10.00
    comment: Mighty Fleur arrives with four wins in her last five starts, a third last time out, and a winner two starts back, three starts back, four starts back and five starts back, and she has run over today's trip and going before. Fitness looks fine after 31 days off, though 167 lb is a hefty burden.
    DATA: model 16.2% | style Leader (led 43% of runs) | runs in data 7 | last 3: 13 Jun Uttoxeter Chase 20f Good 1/6; 12 Oct Worcester Chase 20f Good To Soft 1/7; 11 Nov Bangor-on-Dee Chase 17.5f Good 3/8 fig 130
    DATA for: Best recent form figure 130, 18 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 124, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Carries 11 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: likely to be taken on for the lead
- Just Her Type (hrs_41596800) | 6yo M | 159lb | OR 116 | draw 0 | jockey Tom Broughton(3) | trainer Max Comley (14d 0/13) | headgear t | last run 41 days | form 3123-4 | MARKET 9.3% | 09:00 median 9.00 | Matchbook 10.50
    comment: Fourth last time out after a third two starts back, a second three starts back and a win four starts back, Just Her Type has been consistent, and she has run over today's trip and going before.
    DATA: model 6.7% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 13 Jan Ayr Hurdle 20.5f Heavy 2/5; 17 Feb Market Rasen Hurdle 20.6f Soft 3/12; 1 Nov Worcester Chase 16.5f Good To Soft 4/10 fig 113
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 13 runs, last 14 days
- Epinephrine (hrs_37563071) | 6yo M | 152lb | OR 109 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 3/22) | headgear - | last run 14 days | form 2425-2 | MARKET 8.7% | 09:00 median 9.50 | Matchbook 11.00
    comment: Epinephrine has been second in three of her last five, including last time out, and returns after 14 days having run over today's trip and going before; yet to win in that spell, though, and 152 lb is a hefty burden off an official 109.
    DATA: model 5.1% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 21 Mar Bangor-on-Dee Chase 17.4f Good 2/5; 14 Apr Market Rasen Chase 21.4f Good 5/7; 28 Nov Bangor-on-Dee Chase 20.5f Good To Soft 2/7 fig 103
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 103, 9 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Kosasiempre (hrs_34320384) | 8yo M | 153lb | OR 110 | draw 0 | jockey Harry Reed | trainer Stuart Edmunds (14d 1/9) | headgear p | last run 43 days | form 431-25 | MARKET 6.9% | 09:00 median 12.00 | Matchbook 14.00
    comment: Kosasiempre has been consistent, with a second two starts back and a win three starts back, but she was only fifth last time out and returns after 43 days off.
    DATA: model 9.9% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 20 Mar Newbury Hurdle 24.3f Good To Soft 1/14; 10 Oct Chepstow Hurdle 19.5f Good To Soft 2/9; 30 Oct Uttoxeter Hurdle 20f Good 5/15 fig 109
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: First run over fences in our data
- Lady Tadita (hrs_46914119) | 5yo M | 160lb | OR 117 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/18) | headgear p (1st time) | last run 28 days | form 126-32 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 19.50
    comment: Lady Tadita arrives in cracking nick, second last time out and third two starts back, with a win five starts back and just 28 days since her last run.
    DATA: model 5.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 5 Feb Huntingdon Hurdle 19.6f Soft 6/6; 16 Oct Uttoxeter Chase 16f Good 3/3 fig 109; 14 Nov Uttoxeter Chase 16f Good 2/4 fig 115
    DATA for: Trainer 28% wins (5/18), last 14 days; Good recent finishing positions; First-time headgear
- My Kiwi Girl (hrs_40352473) | 7yo M | 152lb | OR 109 | draw 0 | jockey Kevin Brogan | trainer N. W. Alexander (14d 3/19) | headgear t | last run 42 days | form 1/P5-2 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 23.00
    comment: Second last time out, and a winner four starts back, My Kiwi Girl has the form to sit in this mix, and she has run over today's trip.
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 31 Oct Ayr Chase 20.5f Good To Soft 2/10 fig 109
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Belle Montrose (hrs_34665610) | 7yo M | 142lb | OR 97 | draw 0 | jockey Ben Jones | trainer Samuel Drinkwater (14d 0/5) | headgear tp | last run 52 days | form 1223-2 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 48.00
    comment: Belle Montrose has finished second last time out, third two starts back, a second three starts back and another second four starts back, but only one win in her last five, and that came five starts back.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 13 Mar Fakenham Chase 21.2f Good To Soft 2/4; 6 Apr Hereford Chase 20.9f Good 3/4; 21 Oct Fontwell Chase 18f Soft 2/5 fig 93
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 14 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 93, 19 lb below field average; Official rating 97, 15 lb below field average
- Bobbi's Beauty (hrs_32682566) | 8yo M | 153lb | OR 110 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 0/12) | headgear p | last run 26 days | form 51-318 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 55.00
    comment: Bobbi's Beauty was well beaten last time out, an eighth, and that makes her hard to fancy, though she won two starts back and four starts back and has run over today's trip and going before.
    DATA: model 5.0% | style Leader (led 79% of runs) | runs in data 7 | last 3: 16 Oct Uttoxeter Chase 16f Good 3/5 fig 110; 9 Nov Stratford Chase 21f Good To Soft 1/6 fig 105; 16 Nov Plumpton Hurdle 16f Good To Soft 8/8
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Last-run finishing speed -6.1% vs that field (faded); Pace: likely to be taken on for the lead
- Ballyhiho (hrs_40095790) | 6yo M | 142lb | OR 95 | draw 0 | jockey Jack Tudor | trainer D. J. Jeffreys (14d 0/4) | headgear t | last run 61 days | form 345-17 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 80.00
    comment: Ballyhiho was seventh last time out and has been off for 61 days, though she did score two starts back and has run over today's trip and going before.
    DATA: model 5.4% | style Prominent (led 43% of runs) | runs in data 4 | last 3: 28 Mar Stratford Chase 19.4f Good 5/5; 25 May Huntingdon Chase 19.9f Good To Firm 1/4; 12 Oct Worcester Chase 16.5f Good To Soft 7/9
    DATA for: Has won at this trip or further; Carries 14 lb less than average
    DATA against: Official rating 95, 17 lb below field average

## 1:50 Cheltenham | race_id rac_32306290731 | Ceres Estates December Gold Cup Handicap Steeple Chase (Premier Handicap) (GBB race)
Chase | Class 1 | 2m4f44y | going Good | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Lone leader - Twinjets is the only habitual front-runner and may be allowed an easy lead.
- Meetmebythesea (hrs_40494041) | 6yo G | 168lb | OR 157 | draw 0 | jockey Harry Cobden | trainer Ben Pauling (14d 3/20) | headgear - | last run 28 days | form 1161-1 | MARKET 42.6% | 09:00 median 2.10 | Matchbook 2.24
    comment: Meetmebythesea has won four of his last five starts, including last time out and two starts back, and has run over today's trip and going before. A 28-day break is no concern, but 168 lb is the big risk on an official mark of 157.
    DATA: model 14.4% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 7 Feb Newbury Chase 16.4f Heavy 6/6; 12 Mar Cheltenham Chase 20.6f Good 1/18; 14 Nov Cheltenham Chase 20f Good 1/10 fig 152
    DATA for: Best recent form figure 152, 13 lb above field average; Official rating 157, 14 lb above field average; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 14 lb more than average
- Madara (hrs_29495998) | 7yo G | 163lb | OR 152 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/85) | headgear p | last run 41 days | form 5213-3 | MARKET 14.1% | 09:00 median 6.00 | Matchbook 7.20
    comment: Madara bids to build on back-to-back thirds, having won three starts back and finished second four starts back, and he has run over today's trip and on this going before.
    DATA: model 16.2% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 10 Mar Cheltenham Chase 20.2f Good To Soft 1/23; 10 Apr Aintree Chase 21.1f Good To Soft 3/27; 1 Nov Carlisle Hurdle 20f Good To Soft 3/10 fig 147
    DATA for: Best recent form figure 147, 8 lb above field average; Official rating 152, 9 lb above field average; Trainer 25% wins (21/85), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 9 lb more than average
- Torneo (hrs_35123795) | 6yo G | 145lb | OR 134 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/18) | headgear - | last run 28 days | form 461-13 | MARKET 10.3% | 09:00 median 8.50 | Matchbook 9.60
    DATA: model 10.1% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 24 Apr Chepstow Chase 16.1f Good 1/3; 14 Oct Ffos Las Chase 19.5f Soft 1/8 fig 129; 14 Nov Cheltenham Chase 20f Good 3/10 fig 132
    DATA for: Trainer 28% wins (5/18), last 14 days; Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 132, 7 lb below field average; Official rating 134, 9 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Sony Bill (hrs_40668607) | 5yo G | 142lb | OR 128 | draw 0 | jockey Sean Bowen | trainer Faye Bramley (14d 0/7) | headgear tp | last run 27 days | form 3P5051 | MARKET 7.9% | 09:00 median 11.00 | Matchbook 12.50
    comment: Sony Bill won last time out, and a fresh 27 days since that run suits, though that was his only success in his last six starts, with a fifth two starts back and a pulled up five starts back.
    DATA: model 4.2% | style Midfield (led 5% of runs) | runs in data 12 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 14/17; 24 Oct Cheltenham Chase 20f Good 5/9 fig 119; 15 Nov Cheltenham Chase 20f Good 1/8 fig 124
    DATA for: Has won at this trip or further; Carries 12 lb less than average
    DATA against: Best recent form figure 124, 15 lb below field average; Official rating 128, 15 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Matata (hrs_28824495) | 8yo G | 165lb | OR 154 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 5/29) | headgear - | last run 28 days | form 55PF-4 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 16.00
    comment: The risk is that he is winless in his last five, with a fall and a pulled up in that spell, and he carries 165 lb.
    DATA: model 4.7% | style Midfield (led 8% of runs) | runs in data 6 | last 3: 10 Apr Aintree Chase 21.1f Good To Soft PU/27; 18 Apr Ayr Chase 16.5f Heavy F/7; 14 Nov Cheltenham Chase 20f Good 4/10 fig 150
    DATA for: Best recent form figure 150, 11 lb above field average; Official rating 154, 11 lb above field average; Has won at this trip or further
    DATA against: Carries 11 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Vincenzo (hrs_32597838) | 8yo G | 152lb | OR 141 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/11) | headgear t | last run 287 days | form /2215- | MARKET 5.1% | 09:00 median 17.00 | Matchbook 19.50
    comment: Vincenzo won two starts back and was second before that, but he was only fifth last time out and returns after 287 days off, so fitness is a question.
    DATA: model 13.3% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 17 Jan Ascot Chase 21.1f Soft 1/9; 28 Feb Newbury Chase 19.9f Good To Soft 5/11
    DATA for: Has won at this trip or further
    DATA against: Returns from a 287-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- U Cant Be Serious (hrs_34789755) | 7yo G | 142lb | OR 129 | draw 0 | jockey Ben Jones | trainer Joe Tizzard (14d 4/26) | headgear tp | wind surgery | last run 27 days | form 1972-6 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 26.00
    comment: Sixth last time out, and only a second two starts back sits between a sixth and a seventh, so the recent form is patchy for a gelding who last won five starts back.
    DATA: model 5.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 7 Feb Newbury Chase 23.4f Heavy 7/10; 9 Mar Taunton Chase 23f Good 2/5; 15 Nov Cheltenham Chase 27.5f Good 6/8 fig 117
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 117, 22 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 129, 14 lb below field average
- Martator (hrs_21493766) | 9yo G | 157lb | OR 146 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 3/22) | headgear p | last run 21 days | form 9U1-23 | MARKET 3.5% | 09:00 median 23.00 | Matchbook 30.00
    comment: Martator arrives in good heart, third last time out, a second two starts back, and a winner three starts back, with 21 days since his last run and experience of today's trip and going.
    DATA: model 9.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 11 Mar Cheltenham Chase 15.9f Good 1/20; 31 Oct Ascot Chase 17f Good 2/11 fig 145; 21 Nov Ascot Chase 17f Good To Firm 3/7 fig 147
    DATA for: Best recent form figure 147, 8 lb above field average; Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 4 jumps runs
- Twinjets (hrs_28220458) | 9yo G | 166lb | OR 155 | draw 0 | jockey Jay Tidball(5) | trainer Paul Nicholls (14d 2/19) | headgear - | last run 15 days | form P21-P1 | MARKET 3.5% | 09:00 median 23.00 | Matchbook 32.00
    comment: Twinjets won last time out, and a win three starts back adds to a decent recent record, while a quick 15-day turnaround keeps him fit and he has run over today's trip and going before.
    DATA: model 12.0% | style Leader (led 79% of runs) | runs in data 6 | last 3: 17 Apr Ayr Chase 20.5f Soft 1/9; 31 Oct Wetherby Chase 24f Good PU/6; 27 Nov Newbury Chase 20f Good 1/5 fig 156
    DATA for: Best recent form figure 156, 17 lb above field average; Official rating 155, 12 lb above field average; Last-run finishing speed +3.2% vs that field (finished strongly); Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Carries 12 lb more than average; Pulled up in 2 of its last 5 jumps runs
- Issam (hrs_24675952) | 8yo G | 151lb | OR 140 | draw 0 | jockey Caoilin Quinn | trainer Tom Symonds (14d 2/11) | headgear tp | last run 44 days | form 3616-5 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 65.00
    comment: Fifth last time out and sixth the run before, Issam is a gelding in modest recent form, though he did win three starts back and has run over today's trip and going.
    DATA: model 8.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 2 Feb Kempton Chase 20.5f Good To Soft 1/7; 28 Feb Newbury Chase 19.9f Good To Soft 6/11; 29 Oct Stratford Chase 19.5f Good To Soft 5/10 fig 127
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 127, 12 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights)
- Thecompanysergeant (hrs_24592659) | 9yo G | 146lb | OR 135 | draw 0 | jockey Shane Fenelon(5) | trainer Mickey Bowen (14d 0/15) | headgear - | last run 22 days | form 218475 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 160.00
    comment: Thecompanysergeant has been beaten in his last four, finishing a fifth last time out and a seventh the run before, so he is hard to fancy at 146 lb off a mark of 135. He has run over today's trip and going and won five starts back, which is the main positive.
    DATA: model 2.1% | style Held up (led 3% of runs) | runs in data 7 | last 3: 14 Aug Tramore Chase 21.8f Good 4/5; 7 Sep Galway Hurdle 21.6f Yielding 7/8; 20 Nov Ascot Chase 21f Good 5/6
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 135, 8 lb below field average; Trainer 0 wins from 15 runs, last 14 days; Last-run finishing speed -3.6% vs that field (faded)

## 2:25 Cheltenham | race_id rac_32307369640 | Read Meg Nicholls' Blog At betmgm.co.uk Handicap Steeple Chase (GBB Race)
Chase | Class 2 | 1m7f199y | going Good | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Lone leader - Sans Bruit is the only habitual front-runner and may be allowed an easy lead.
- We're Red And Blue (hrs_39808076) | 6yo G | 153lb | OR 133 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 3/35) | headgear - | last run 21 days | form 320-21 | MARKET 35.7% | 09:00 median 2.63 | Matchbook 2.74
    comment: Won last time out, with a second two starts back, and he returns fit after 21 days having run over today's trip and going before.
    DATA: model 22.8% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 28 Apr Punchestown Hurdle 16.6f Yielding 18/21; 1 Nov Carlisle Chase 21f Good 2/4 fig 122; 21 Nov Haydock Chase 16.5f Good 1/7 fig 130
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 130, 4 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Sans Bruit (hrs_24263722) | 8yo G | 155lb | OR 135 | draw 0 | jockey Jay Tidball(5) | trainer Paul Nicholls (14d 2/19) | headgear t | last run 21 days | form 435-22 | MARKET 28.1% | 09:00 median 3.25 | Matchbook 3.55
    comment: The main risk is that he is yet to win in recent form and carrying 155 lb makes that a tough ask.
    DATA: model 25.4% | style Leader (led 54% of runs) | runs in data 5 | last 3: 18 Apr Ayr Chase 16.5f Heavy 5/7; 7 Nov Aintree Chase 16f Good To Soft 2/10 fig 136; 21 Nov Ascot Chase 17f Good To Firm 2/7 fig 134
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
- Calico (hrs_18952458) | 10yo G | 168lb | OR 148 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/85) | headgear tp | last run 21 days | form 04-54F | MARKET 18.5% | 09:00 median 5.00 | Matchbook 5.40
    comment: Calico fell last time out, but he was fourth two starts back and has run over today's trip and going, returning after 21 days.
    DATA: model 21.8% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 16 May Bangor-on-Dee Chase 17.4f Good 5/7; 23 Oct Cheltenham Chase 16f Good To Soft 4/8 fig 148; 21 Nov Ascot Chase 17f Good To Firm F/7
    DATA for: Best recent form figure 148, 14 lb above field average; Official rating 148, 12 lb above field average; Trainer 25% wins (21/85), last 14 days
    DATA against: Carries 12 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Jet of Dreams (hrs_29012809) | 8yo G | 143lb | OR 123 | draw 0 | jockey Sean Bowen | trainer Warren Greatrex (14d 4/16) | headgear tp | last run 22 days | form F41171 | MARKET 10.8% | 09:00 median 8.00 | Matchbook 9.80
    comment: He has run over today's trip and going, but 143 lb off an official 123 is a big ask.
    DATA: model 17.6% | style Held up (led 3% of runs) | runs in data 7 | last 3: 7 Oct Sedgefield Chase 16.4f Good 1/4; 1 Nov Huntingdon Chase 16.5f Good 7/8 fig 103; 20 Nov Catterick Chase 19f Good 1/6 fig 123
    DATA for: Trainer 25% wins (4/16), last 14 days; Last-run finishing speed +4.8% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 13 lb less than average
    DATA against: Best recent form figure 123, 11 lb below field average; Official rating 123, 13 lb below field average
- Matterhorn (hrs_24675987) | 8yo G | 163lb | OR 143 | draw 0 | jockey Miss Heidi Palin(5) | trainer Dan Skelton (14d 21/85) | headgear - | last run 59 days | form 1P2P-7 | MARKET 6.9% | 09:00 median 13.00 | Matchbook 15.50
    comment: Matterhorn showed he has the class when winning five starts back and following with a second three starts back, and he has run over today's trip and going before. The risk is a patchy recent record, with a seventh last time out, two pulled-up efforts and 59 days off, while carrying 163 lb.
    DATA: model 12.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 6 Apr Plumpton Chase 17f Good 2/5; 25 Apr Sandown Chase 22.7f Good PU/5; 14 Oct Ffos Las Chase 19.5f Soft 7/8
    DATA for: Official rating 143, 7 lb above field average; Trainer 25% wins (21/85), last 14 days
    DATA against: Carries 7 lb more than average; Pulled up in 1 of its last 3 jumps runs

## 3:00 Cheltenham | race_id rac_32307371577 | Albert Bartlett Novices' Hurdle Race (Registered As The Bristol Novices' Hurdle Race) (Grade 2) (GBB Race)
Hurdle | Class 1 | 2m7f208y | going Good | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Lock Stock, Gentle Ocean). A fair, even gallop is most likely.
- Hitintheheadlines (hrs_49577976) | 5yo G | 154lb | OR 131 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/85) | headgear - | last run 29 days | form 353-12 | MARKET 35.6% | 09:00 median 2.63 | Matchbook 2.72
    DATA: model 9.8% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 6 Apr Plumpton NH Flat 17.8f Good 3/4; 10 Oct Chepstow Hurdle 19.5f Good To Soft 1/13; 13 Nov Cheltenham Hurdle 21f Good 2/8 fig 126
    DATA for: Best recent form figure 126, 10 lb above field average; Official rating 131, 6 lb above field average; Trainer 25% wins (21/85), last 14 days; Last-run finishing speed +2.3% vs that field (finished strongly); Good recent finishing positions
- Lock Stock (hrs_41072703) | 6yo G | 159lb | OR 132 | draw 0 | jockey Sean Bowen | trainer Stuart Edmunds (14d 1/9) | headgear - | last run 29 days | form 9-1131 | MARKET 20.9% | 09:00 median 4.50 | Matchbook 4.70
    DATA: model 20.8% | style Leader (led 54% of runs) | runs in data 4 | last 3: 25 Sep Worcester Hurdle 20f Good 1/15; 9 Oct Chepstow Hurdle 19.5f Good To Soft 3/11; 13 Nov Cheltenham Hurdle 21f Good 1/8 fig 126
    DATA for: Best recent form figure 126, 10 lb above field average; Official rating 132, 7 lb above field average; Good recent finishing positions
- Woodstock Octo (hrs_17394065843) | 6yo G | 157lb | OR - | draw 0 | jockey Ben Jones | trainer Kayley Woollacott (14d 0/6) | headgear - | last run 29 days | form 11-115 | MARKET 13.2% | 09:00 median 7.00 | Matchbook 7.40
    DATA: model 6.5% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 24 Oct Cheltenham Hurdle 24f Good 1/6 fig 104; 13 Nov Cheltenham Hurdle 21f Good 5/8 fig 122
    DATA for: Best recent form figure 122, 6 lb above field average; Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Lord Byron (hrs_44450623) | 4yo G | 153lb | OR 142 | draw 0 | jockey Harry Cobden | trainer Faye Bramley (14d 0/7) | headgear - | last run 49 days | form 542-65 | MARKET 12.3% | 09:00 median 7.50 | Matchbook 7.80
    DATA: model 13.8% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 9 Sep Carlisle Flat 11.2f Good 6/12; 9 Oct Chepstow Hurdle 19.5f Good To Soft 6/11; 24 Oct Cheltenham Hurdle 16.5f Good To Soft 5/7 fig 110
    DATA for: Official rating 142, 17 lb above field average
    DATA against: Best recent form figure 110, 6 lb below field average
- Gentle Ocean (hrs_17393045789) | 5yo G | 154lb | OR 119 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 5/29) | headgear - | last run 35 days | form 2-11 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 10.50
    DATA: model 23.4% | style Leader (led 72% of runs) | runs in data 2 | last 3: 4 Oct Uttoxeter Hurdle 23.3f Good 1/4; 7 Nov Kelso Hurdle 22.5f Good 1/4 fig 110
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 110, 6 lb below field average; Official rating 119, 6 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Finisk Pride (hrs_52495471) | 5yo G | 154lb | OR 117 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 3/37) | headgear - | last run 35 days | form 125-12 | MARKET 6.8% | 09:00 median 12.00 | Matchbook 16.50
    DATA: model 15.8% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 18 Apr Ayr NH Flat 16f Heavy 5/9; 10 Oct Hexham Hurdle 20.1f Good 1/3; 7 Nov Kelso Hurdle 22.5f Good 2/4 fig 109
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 109, 7 lb below field average; Official rating 117, 8 lb below field average
- Theybouncewell (hrs_17394424635) | 4yo F | 146lb | OR 110 | draw 0 | jockey Mr Harry O'Dwyer | trainer Tom George (14d 0/3) | headgear - | last run 16 days | form 21 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 100.00
    DATA: model 9.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 26 Oct Hereford Hurdle 19.5f Good To Firm 2/6 fig 106; 26 Nov Taunton Hurdle 16.5f Good To Firm 1/6 fig 108
    DATA for: Last-run finishing speed +4.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 108, 8 lb below field average; Official rating 110, 15 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 3:35 Cheltenham | race_id rac_32307373514 | Download The BetMGM App Mares' Handicap Hurdle Race (GBB Race)
Hurdle | Class 2 | 2m3f200y | going Good | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Highland Crystal, Manganese, Analiese). A contested lead should set things up for horses coming from behind.
- Highland Crystal (hrs_58596552) | 4yo F | 162lb | OR 138 | draw 0 | jockey Sean Bowen | trainer Gordon Elliott (14d 8/67) | headgear - | last run 274 days | form 1117- | MARKET 17.8% | 09:00 median 4.50 | Matchbook 5.60 | CHECK (skip line 4.27)
    comment: Highland Crystal won three of her last four starts, but she was only seventh last time out and returns after 274 days off, so fitness is the question.
    DATA: model 15.2% | style Leader (led 38% of runs) | runs in data 2 | last 3: 7 Feb Naas Hurdle 15.7f Soft To Heavy 1/5; 13 Mar Cheltenham Hurdle 16.8f Good To Soft 7/20
    DATA for: Official rating 138, 12 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Carries 12 lb more than average; Returns from a 274-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Charisma Cat (hrs_41845636) | 6yo M | 157lb | OR 133 | draw 0 | jockey Harry Cobden | trainer Alan King (14d 0/16) | headgear - | last run 31 days | form 1216-2 | MARKET 13.7% | 09:00 median 6.00 | Matchbook 7.20
    comment: Charisma Cat arrives in cracking nick, a second last time out, a winner three starts back, and a winner five starts back, and she has run over today's trip and going before. The main risk is the 157 lb she carries off an official mark of 133.
    DATA: model 8.4% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 21 Mar Newbury Hurdle 20.5f Good To Soft 1/15; 11 Apr Aintree Hurdle 20f Good To Soft 6/12; 11 Nov Bangor-on-Dee Hurdle 19.5f Good 2/4 fig 129
    DATA for: Best recent form figure 129, 9 lb above field average; Official rating 133, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 16 runs, last 14 days; Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Siog Geal (hrs_38666446) | 7yo M | 150lb | OR 126 | draw 0 | jockey Fern O'Brien(5) | trainer Fergal O'Brien (14d 5/32) | headgear - | last run 31 days | form 3252-5 | MARKET 12.7% | 09:00 median 7.00 | Matchbook 7.20
    comment: The risk is a fifth last time out and a hefty 150 lb, with her yet to win in that spell.
    DATA: model 10.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Feb Leopardstown Hurdle 18f Heavy 5/18; 15 Mar Chepstow Hurdle 19.5f Soft 2/9; 11 Nov Bangor-on-Dee Chase 17.5f Good 5/8 fig 120
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Hornica (hrs_47192173) | 6yo M | 142lb | OR 117 | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 3/20) | headgear h | wind surgery | last run 46 days | form 6231-2 | MARKET 11.7% | 09:00 median 7.50 | Matchbook 8.00
    comment: Hornica arrives in cracking form, second last time out, a winner two starts back and a third three starts back, and she has run over today's trip and going.
    DATA: model 10.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 18 Feb Ludlow Hurdle 15.8f Soft 3/12; 19 Apr Stratford Hurdle 16.3f Good 1/13; 27 Oct Bangor-on-Dee Hurdle 19.5f Good 2/10 fig 118
    DATA for: Last-run finishing speed +5.9% vs that field (finished strongly); Good recent finishing positions; Carries 8 lb less than average
    DATA against: Official rating 117, 9 lb below field average
- Rialannah (hrs_38270484) | 7yo M | 144lb | OR 120 | draw 0 | jockey Gavin Sheehan | trainer Lucy Wadham (14d 1/4) | headgear - | last run 34 days | form 1-1U41 | MARKET 10.0% | 09:00 median 8.50 | Matchbook 9.60
    comment: Rialannah arrives a last-time-out winner, with three wins in her last five starts and a fourth two starts back, and she has run over today's trip and going.
    DATA: model 6.8% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 24 May Uttoxeter Hurdle 19.9f Good UR/11; 17 Oct Market Rasen Hurdle 23f Good 4/5 fig 109; 8 Nov Sandown Hurdle 20f Good To Soft 1/8 fig 118
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Official rating 120, 6 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Analiese (hrs_48644680) | 5yo M | 144lb | OR 120 | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 0/5) | headgear - | last run 23 days | form 1214-3 | MARKET 9.1% | 09:00 median 9.50 | Matchbook 10.50
    comment: Analiese arrives fit after 23 days, third last time out, and a winner three starts back, with experience of today's trip and going in her favour.
    DATA: model 10.4% | style Leader (led 29% of runs) | runs in data 4 | last 3: 15 Mar Chepstow Hurdle 19.5f Soft 1/9; 15 Apr Haydock Hurdle 21.2f Good 4/11; 19 Nov Warwick Hurdle 21f Soft 3/9 fig 112
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 112, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 120, 6 lb below field average; Pace: likely to be taken on for the lead
- Take No Chances (hrs_29816451) | 8yo M | 168lb | OR 144 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 21/85) | headgear - | last run 19 days | form 42-032 | MARKET 8.5% | 09:00 median 9.75 | Matchbook 11.50
    comment: Take No Chances arrives fit after 19 days and in fine heart, second last time out and third two starts back, with experience of today's trip and going.
    DATA: model 9.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 10 Oct Chepstow Hurdle 19.5f Good To Soft 12/17; 31 Oct Wetherby Hurdle 24f Good 3/3 fig 142; 23 Nov Kempton Hurdle 21f Good 2/5 fig 132
    DATA for: Best recent form figure 142, 22 lb above field average; Official rating 144, 18 lb above field average; Trainer 25% wins (21/85), last 14 days; Good recent finishing positions
    DATA against: Carries 18 lb more than average
- Manganese (hrs_58745442) | 4yo F | 152lb | OR 128 | draw 0 | jockey David Bass | trainer Max Comley (14d 0/13) | headgear - | last run 275 days | form 11117- | MARKET 7.5% | 09:00 median 11.00 | Matchbook 13.00
    comment: The main risk is a 275-day absence, with 152 lb on her back too.
    DATA: model 8.5% | style Leader (led 57% of runs) | runs in data 2 | last 3: 24 Jan Doncaster Hurdle 16.6f Soft 1/5; 12 Mar Cheltenham Hurdle 16.8f Good 7/22
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Returns from a 275-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Railway Bell (hrs_37701335) | 7yo M | 145lb | OR 121 | draw 0 | jockey Tom Broughton(3) | trainer Fergal O'Brien (14d 5/32) | headgear t | last run 267 days | form /4122- | MARKET 5.2% | 09:00 median 13.00 | Matchbook 23.00
    comment: Railway Bell arrives in cracking form, a second last time out and another second two starts back, with a winner three starts back, and she has run over today's trip and going.
    DATA: model 12.5% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 15 Jan Ludlow Hurdle 15.8f Good To Soft 1/9; 17 Feb Market Rasen Hurdle 20.6f Soft 2/12; 20 Mar Musselburgh Hurdle 19.8f Good To Soft 2/7
    DATA for: Good recent finishing positions; Carries 5 lb less than average
    DATA against: Returns from a 267-day break
- Springs A Girl (hrs_37260321) | 7yo M | 142lb | OR 113 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 0/12) | headgear - | last run 43 days | form 825F-4 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 40.00
    comment: Winless in her last five and a faller two starts back, Springs A Girl is hard to fancy, though a fourth last time out and a second four starts back show some ability, and she has run over today's trip and going.
    DATA: model 5.1% | style Held up (led 4% of runs) | runs in data 4 | last 3: 15 Mar Chepstow Hurdle 19.5f Soft 5/9; 22 Apr Ludlow Hurdle 23.8f Good F/6; 30 Oct Uttoxeter Hurdle 20f Good 4/15 fig 115
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly); Carries 8 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 115, 5 lb below field average; Official rating 113, 13 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Fell or unseated in 1 of its last 4 jumps runs
- Queenie St Clair (hrs_29919057) | 6yo M | 146lb | OR 122 | draw 0 | jockey Harry Reed | trainer Nick Scholfield (14d 0/6) | headgear h | last run 34 days | form 516-05 | MARKET 1.2% | 09:00 median 46.00 | Matchbook 170.00
    comment: Queenie St Clair was fifth last time out, 34 days ago, and has a win four starts back, though she's since been a sixth three starts back and unplaced two starts back.
    DATA: model 3.2% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 27 Sep Ffos Las Flat 16f Soft 3/5; 9 Oct Chepstow Hurdle 16.1f Good To Soft 15/17; 8 Nov Sandown Hurdle 20f Good 5/6 fig 106
    DATA against: Best recent form figure 106, 14 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs
