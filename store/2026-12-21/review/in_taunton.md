# Card review packet: Taunton, 2026-12-21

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
{"meeting": "taunton", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:30 Taunton | race_id rac_32308206424 | RoR Horses For Courses Black Corton Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m0f104y | going Good | Turf | 12 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Indulto Rouge (hrs_52495324) | 5yo G | 158lb | OR - | draw 0 | jockey Jack Tudor | trainer David Pipe (14d 2/17) | headgear t | wind surgery | last run 23 days | form /305-4 | MARKET 28.3% | 09:00 median 3.00 | Matchbook 3.20 | CHECK (skip line 2.85)
    DATA: model 18.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 24 Mar Southwell NH Flat 15.8f Good 5/7; 28 Nov Newbury Hurdle 20.5f Good To Soft 4/13
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sittin Ona Fortune (hrs_17394501817) | 5yo G | 158lb | OR - | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 4/14) | headgear - | last run 22 days | form /U1-57 | MARKET 20.9% | 09:00 median 4.00 | Matchbook 4.40
    DATA: model 11.3% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 27 Oct Bangor-on-Dee Hurdle 16.5f Good 5/11 fig 101; 29 Nov Ffos Las Hurdle 20f Good To Soft 7/14
    DATA for: Best recent form figure 101, 5 lb above field average; Trainer 29% wins (4/14), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Artaban (hrs_62876338) | 5yo G | 158lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 2/19) | headgear - | wind surgery | last run 32 days | form 3-0 | MARKET 17.6% | 09:00 median 4.50 | Matchbook 5.60
    DATA: model 15.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 24 Mar Taunton NH Flat 16.5f Good 3/6; 19 Nov Warwick Hurdle 16f Soft 11/15
    DATA against: Last-run finishing speed -2.8% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Saint Canary Rock (hrs_63323603) | 4yo F | 151lb | OR - | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/6) | headgear - | last run 17 days | form 5-6U5 | MARKET 15.3% | 09:00 median 5.00 | Matchbook 6.60
    DATA: model 5.6% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 10 Oct Chepstow NH Flat 16.1f Good To Soft 6/8; 15 Nov Fontwell Hurdle 17.5f Soft UR/13; 4 Dec Exeter Hurdle 16.5f Good 5/14 fig 105
    DATA for: Best recent form figure 105, 9 lb above field average
    DATA against: Fell or unseated in 1 of its last 2 jumps runs
- Mighty Zeus (hrs_62615070) | 5yo G | 158lb | OR - | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 0/7) | headgear - | last run 279 days | form 8- | MARKET 10.1% | 09:00 median 8.50 | Matchbook 9.20
    DATA: model 8.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 17 Mar Exeter NH Flat 16.7f Good To Soft 8/10
    DATA against: Returns from a 279-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Criminal (hrs_51735943) | 4yo G | 158lb | OR - | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 4/24) | headgear ht | last run 8 days | form 55 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 48.00
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 11 | last 3: 5 Oct Wolverhampton Flat 9.5f Standard 11/11; 25 Nov Hereford Hurdle 16f Good 5/10; 13 Dec Wincanton Hurdle 15f Good To Firm 5/13 fig 99
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Savvy Stellar (hrs_45950667) | 4yo G | 158lb | OR - | draw 0 | jockey Ben Godfrey | trainer Nigel Hawke (14d 2/8) | headgear - | last run 36 days | form 8 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 75.00
    DATA: model 5.9% | style Unknown | runs in data 1 | last 3: 15 Nov Fontwell Hurdle 17.5f Soft 8/13
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- West End Jeff (hrs_17395912996) | 5yo G | 158lb | OR - | draw 0 | jockey Shane Quinlan(3) | trainer Ben Lund (14d 0/0) | headgear h (1st time) | last run 57 days | form P5-85 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 260.00
    DATA: model 8.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Massimass (hrs_60310768) | 5yo G | 158lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/31) | headgear - | last run 303 days | form 7- | MARKET 0.9% | 09:00 median 67.00 | Matchbook 280.00
    DATA: model 4.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Feb Chepstow NH Flat 16.1f Soft 7/8
    DATA against: Trainer 0 wins from 31 runs, last 14 days; Last-run finishing speed -8.5% vs that field (faded); Returns from a 303-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Thunderous Sea (hrs_61750164) | 5yo G | 158lb | OR - | draw 0 | jockey David Noonan | trainer Nigel Hawke (14d 2/8) | headgear t | last run 11 days | form 86-86 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 170.00
    DATA: model 5.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 9 Apr Taunton NH Flat 16.5f Good 6/7; 3 Nov Lingfield NH Flat 16f Standard / Slow 8/8 fig 99; 10 Dec Taunton Hurdle 16.5f Good To Firm 6/7
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Last-run finishing speed -3.8% vs that field (faded); Poor recent finishing positions
- George's Maze (hrs_17395917168) | 6yo G | 158lb | OR - | draw 0 | jockey Ellis Collier(5) | trainer Christian Williams (14d 4/9) | headgear - | last run 14 days | form 00 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 280.00
    DATA: model 5.2% | style Held up (led 8% of runs) | runs in data 2 | last 3: 23 Nov Bangor-on-Dee Hurdle 19.5f Good To Soft 11/14; 7 Dec Ffos Las Hurdle 20f Good To Soft 13/16
    DATA for: Trainer 44% wins (4/9), last 14 days
    DATA against: Last-run finishing speed -5.0% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Dave's Sister (hrs_17395936985) | 7yo M | 151lb | OR - | draw 0 | jockey Daire McConville(7) | trainer D. J. Jeffreys (14d 0/6) | headgear - | last run 27 days | form 2F-328 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 260.00
    DATA: model 5.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Nov Southwell Hurdle 16f Good 8/12 fig 75
    DATA against: Best recent form figure 75, 21 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 1:00 Taunton | race_id rac_32308208361 | BoyleSports New Years Meeting 30 December Handicap Hurdle Race
Hurdle | Class 4 | 2m3f1y | going Good | Turf | 10 runners | rating band 0-120 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Cornish Storm, Western Cross, Knock Off Soxs). A contested lead should set things up for horses coming from behind.
- Nobody Told Me (hrs_31259193) | 6yo G | 161lb | OR 113 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 15/82) | headgear - | last run 10 days | form 111111 | MARKET 22.9% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    comment: Six wins in his last six starts, the latest just ten days ago, and he has run over today's trip and going before, so the form is hard to knock.
    DATA: model 10.5% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 6 Dec Huntingdon Hurdle 20.5f Good 1/6 fig 88; 9 Dec Leicester Hurdle 20.5f Good 1/5 fig 90; 11 Dec Doncaster Hurdle 16.5f Good 1/5 fig 88
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 90, 14 lb below field average; Recent figures 23 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs
- Cornish Storm (hrs_27154008) | 7yo G | 167lb | OR 119 | draw 0 | jockey Jay Tidball(5) | trainer Zoe Hawkins (14d 0/1) | headgear p | last run 25 days | form 1155-1 | MARKET 14.6% | 09:00 median 6.00 | Matchbook 6.40
    comment: Cornish Storm has won three of his last five starts, including last time out, and has run over today's trip and going before, so he arrives fit after 25 days.
    DATA: model 10.5% | style Leader (led 43% of runs) | runs in data 4 | last 3: 20 Mar Newbury Hurdle 16.3f Good To Soft 5/7; 11 Apr Chepstow Hurdle 16.1f Good To Soft 5/9; 26 Nov Taunton Hurdle 19f Good To Firm 1/7 fig 117
    DATA for: Best recent form figure 117, 13 lb above field average; Official rating 119, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Pace: likely to be taken on for the lead
- Knock Off Soxs (hrs_52495198) | 5yo G | 159lb | OR 111 | draw 0 | jockey Jack Tudor | trainer Kayley Woollacott (14d 2/6) | headgear - | last run 247 days | form 12344- | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.60
    comment: The main risk is a 247-day layoff, with 159 lb to carry.
    DATA: model 11.8% | style Leader (led 29% of runs) | runs in data 3 | last 3: 6 Mar Exeter Hurdle 16.7f Good To Soft 3/10; 24 Mar Taunton Hurdle 19f Good 4/7; 18 Apr Bangor-on-Dee Hurdle 16.7f Good 4/13
    DATA for: Trainer 33% wins (2/6), last 14 days; Last-run finishing speed +4.6% vs that field (finished strongly)
    DATA against: Returns from a 247-day break; Pace: likely to be taken on for the lead
- Western Cross (hrs_57718724) | 5yo G | 160lb | OR 112 | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 4/14) | headgear h | last run 36 days | form 441-44 | MARKET 10.2% | 09:00 median 8.50 | Matchbook 9.40
    comment: Western Cross has finished fourth in four of his last five starts, with a win three starts back, and he has run on today's going before, though 36 days off and 160 lb on his back temper enthusiasm.
    DATA: model 12.6% | style Leader (led 29% of runs) | runs in data 6 | last 3: 7 Apr Exeter Hurdle 16.7f Good 1/5; 28 Oct Newton Abbot Hurdle 17f Good To Soft 4/8 fig 112; 15 Nov Fontwell Hurdle 17.5f Good To Soft 4/8
    DATA for: Best recent form figure 112, 8 lb above field average; Trainer 29% wins (4/14), last 14 days
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: likely to be taken on for the lead
- Dirty Den (hrs_37702336) | 6yo G | 160lb | OR 112 | draw 0 | jockey Callum Pritchard | trainer Syd Hosie (14d 0/8) | headgear tp | wind surgery | last run 28 days | form 1763-3 | MARKET 10.1% | 09:00 median 8.50 | Matchbook 9.60
    comment: Dirty Den arrives fresh off back-to-back thirds, and he has run over today's trip and going, but his last win was five starts back and he shoulders 160 lb.
    DATA: model 11.1% | style Held up (led 5% of runs) | runs in data 5 | last 3: 27 Mar Wetherby Hurdle 21.3f Good 6/16; 22 Apr Taunton Hurdle 19f Good 3/9; 23 Nov Huntingdon Hurdle 19.5f Good 3/10 fig 111
    DATA for: Best recent form figure 111, 7 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Sioux Falls (hrs_41378428) | 6yo G | 144lb | OR 96 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/31) | headgear - | last run 54 days | form 437-75 | MARKET 8.4% | 09:00 median 10.00 | Matchbook 11.50
    comment: Sioux Falls is winless in his last five, with a fifth last time out and two sevenths before that, and he returns after 54 days with a yard 0/31 lately. He has run over today's trip and going, and a third four starts back is a glimmer, but 144 lb makes it hard.
    DATA: model 6.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 16 Mar Ffos Las Hurdle 20f Soft 7/8; 9 Oct Chepstow Hurdle 16.1f Good To Soft 7/15; 28 Oct Newton Abbot Hurdle 17f Good To Soft 5/8 fig 92
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 92, 12 lb below field average; Official rating 96, 16 lb below field average; Trainer 0 wins from 31 runs, last 14 days
- Raffles Hermes (hrs_35767746) | 6yo G | 154lb | OR 106 | draw 0 | jockey Bryan Carver | trainer Seamus Mullins (14d 1/9) | headgear - | last run 251 days | form 74232- | MARKET 6.9% | 09:00 median 13.00 | Matchbook 14.00
    comment: Raffles Hermes was second last time out, with a third and a second before that, yet he's winless in his last five and returns after 251 days off. He has run over today's trip and going, but 154 lb and a long absence temper the case.
    DATA: model 8.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 14 Feb Wincanton Chase 15.7f Heavy 2/7; 14 Mar Fontwell Chase 17.8f Soft 3/4; 14 Apr Newton Abbot Chase 16.3f Good 2/3
    DATA for: Good recent finishing positions; Carries 6 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 106, 6 lb below field average; Returns from a 251-day break; Race comments mention jumping mistakes in 2 of its last 4 runs; First run over hurdles in our data
- Walkadina (hrs_38002573) | 7yo M | 163lb | OR 115 | draw 0 | jockey David Noonan | trainer David Pipe (14d 2/17) | headgear - | last run 367 days | form 4/529- | MARKET 6.3% | 09:00 median 13.00 | Matchbook 16.00
    comment: The big risk is a 367-day absence, with 163 lb to carry.
    DATA: model 9.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 367-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Innamorato (hrs_45534944) | 4yo G | 159lb | OR 111 | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 2/19) | headgear p | wind surgery | last run 250 days | form 84137- | MARKET 5.5% | 09:00 median 15.00 | Matchbook 18.50
    comment: In his favour, he has run over today's trip and won three starts back, with a third the run after.
    DATA: model 9.3% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 12 Feb Taunton Hurdle 19f Heavy 1/8; 27 Feb Newbury Hurdle 16.3f Good To Soft 3/9; 15 Apr Haydock Hurdle 15.7f Good 7/7
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -5.4% vs that field (faded); Returns from a 250-day break
- Jaramillo (hrs_22871975) | 8yo G | 168lb | OR 120 | draw 0 | jockey Richard Upton(10) | trainer Warren Greatrex (14d 3/19) | headgear p | last run 35 days | form 6-831P | MARKET 2.2% | 09:00 median 34.00 | Matchbook 55.00
    DATA: model 10.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 5 Sep Stratford Hurdle 22f Good 3/8; 13 Oct Hereford Hurdle 19.7f Good To Firm 1/8; 16 Nov Plumpton Hurdle 20.5f Good To Soft PU/10
    DATA for: Official rating 120, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Pulled up in 1 of its last 4 jumps runs

## 1:30 Taunton | race_id rac_32308210298 | Racing TV Mares' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m7f3y | going Good | Turf | 5 runners | rating band 0-120 | age 5yo+
DATA pace: Strong pace - 3 habitual front-runners (Easy Love, Kilworth, Princess Keri). A contested lead should set things up for horses coming from behind.
- Realta Liath (hrs_35335769) | 7yo M | 168lb | OR 117 | draw 0 | jockey James Bowen | trainer Warren Greatrex (14d 3/19) | headgear - | last run 30 days | form 3422-1 | MARKET 30.0% | 09:00 median 3.00 | Matchbook 3.20 | CHECK (skip line 2.85)
    comment: Realta Liath won last time out and was second two starts back and again three starts back, so she arrives in cracking form after 30 days off.
    DATA: model 41.4% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 9 Mar Stratford Chase 22.6f Soft 2/6; 23 Apr Warwick Chase 25.5f Good 2/6; 21 Nov Huntingdon Chase 23.5f Good 1/6 fig 114
    DATA for: Best recent form figure 114, 11 lb above field average; Official rating 117, 11 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 11 lb more than average
- Easy Love (hrs_41052599) | 6yo M | 165lb | OR 114 | draw 0 | jockey Sam Twiston-Davies | trainer Anthony Honeyball (14d 1/19) | headgear - | last run 30 days | form 16P7-7 | MARKET 24.8% | 09:00 median 3.45 | Matchbook 4.00
    comment: Easy Love won five starts back and has run over today's trip and going, while carrying 165 lb after 30 days off is a stiff ask.
    DATA: model 21.7% | style Leader (led 63% of runs) | runs in data 5 | last 3: 28 Feb Doncaster Hurdle 24.4f Soft PU/8; 6 Apr Plumpton Hurdle 20.5f Good 7/12; 21 Nov Ascot Hurdle 24.5f Good To Firm 7/8 fig 108
    DATA for: Best recent form figure 108, 5 lb above field average; Official rating 114, 8 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Last-run finishing speed -2.6% vs that field (faded); Poor recent finishing positions; Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs; First run over fences in our data; Pace: likely to be taken on for the lead
- Kilworth (hrs_49578186) | 6yo M | 163lb | OR 112 | draw 0 | jockey Liam Harrison | trainer Emma Lavelle (14d 3/18) | headgear - | last run 30 days | form P13-42 | MARKET 20.4% | 09:00 median 4.34 | Matchbook 4.70
    comment: Kilworth arrives in solid form, second last time out, then a fourth, a third and a win four starts back, and she has run over today's trip and going before.
    DATA: model 17.3% | style Leader (led 54% of runs) | runs in data 6 | last 3: 24 Apr Chepstow Hurdle 23.6f Good 3/4; 17 Oct Stratford Chase 22.5f Good 4/4 fig 101; 21 Nov Huntingdon Chase 23.5f Good 2/6 fig 111
    DATA for: Best recent form figure 111, 8 lb above field average; Official rating 112, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- I Am The Moon (hrs_40820402) | 7yo M | 142lb | OR 91 | draw 0 | jockey Amber Jackson-Fennell(7) | trainer Nigel & Willy Twiston-Davies (14d 4/20) | headgear p | last run 23 days | form 4-2483 | MARKET 14.7% | 09:00 median 6.00 | Matchbook 6.60
    comment: Third last time out and second four starts back, she has made the first four in four of her last five, has run over today's trip and going, and returns fresh after 23 days off. The main risk is that she is yet to win in her last five, and 142 lb is a stiff burden.
    DATA: model 10.0% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 4 Jun Uttoxeter Chase 24f Good 4/4; 1 Jul Worcester Chase 23f Good 8/11; 28 Nov Doncaster Chase 26f Good To Soft 3/5 fig 88
    DATA for: Trainer 20% wins (4/20), last 14 days; Carries 15 lb less than average
    DATA against: Best recent form figure 88, 15 lb below field average; Official rating 91, 15 lb below field average; Last-run finishing speed -3.2% vs that field (faded)
- Princess Keri (hrs_40095797) | 6yo M | 149lb | OR 98 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/31) | headgear - | last run 38 days | form 12P-P3 | MARKET 10.1% | 09:00 median 8.50 | Matchbook 10.00
    comment: Princess Keri ran well to finish third last time out, but two pulled-up efforts before that and a trainer 0/31 over the last 14 days make her hard to fancy.
    DATA: model 9.6% | style Leader (led 54% of runs) | runs in data 6 | last 3: 18 Apr Ayr Hurdle 24.3f Heavy PU/9; 12 Oct Worcester Chase 20f Good To Soft PU/7; 13 Nov Southwell Chase 24.5f Good 3/5 fig 95
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 95, 8 lb below field average; Official rating 98, 8 lb below field average; Trainer 0 wins from 31 runs, last 14 days; Pulled up in 2 of its last 5 jumps runs; Pace: likely to be taken on for the lead

## 2:00 Taunton | race_id rac_32308212235 | Mavis Brownson Memorial Handicap Hurdle Race
Hurdle | Class 5 | 2m0f104y | going Good | Turf | 13 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Talap is the only habitual front-runner and may be allowed an easy lead.
- River Glance (hrs_50187837) | 5yo G | 143lb | OR 74 | draw 0 | jockey Lilly Pinchin | trainer Emma-Jane Bishop (14d 0/3) | headgear ht | last run 24 days | form 705-32 | MARKET 32.1% | 09:00 median 2.63 | Matchbook 2.80
    comment: River Glance heads here in good heart, second last time out and third two starts back, and he has run over today's trip and on this going, but he remains winless in his last five starts.
    DATA: model 15.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 28 Mar Stratford Hurdle 16.3f Good 5/11; 29 Oct Stratford Hurdle 18.5f Good To Soft 3/11 fig 71; 27 Nov Doncaster Hurdle 16.5f Good 2/9 fig 71
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 71, 4 lb below field average; Official rating 74, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Mach Ten (hrs_34471843) | 5yo G | 154lb | OR 85 | draw 0 | jockey Bryan Carver | trainer Syd Hosie (14d 0/8) | headgear t | last run 18 days | form 88P9-1 | MARKET 17.2% | 09:00 median 4.50 | Matchbook 5.70
    comment: The risk is a patchy record, with a ninth two starts back and a pulled up before that, plus 154 lb.
    DATA: model 8.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 3 Dec Wincanton Hurdle 15f Good To Firm 1/6 fig 85
    DATA for: Best recent form figure 85, 10 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Arbitration (hrs_42647864) | 4yo G | 168lb | OR 99 | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 4/32) | headgear t | wind surgery | last run 29 days | form 2256F | MARKET 10.2% | 09:00 median 7.50 | Matchbook 9.60
    comment: Arbitration has been in the frame twice in his last five, with a second four starts back and another second five starts back, and he has experience of today's trip and going after 29 days off.
    DATA: model 7.2% | style Held up (led 4% of runs) | runs in data 5 | last 3: 22 Sep Fontwell Hurdle 17.7f Good 5/5; 17 Oct Newton Abbot Hurdle 17f Good 6/7 fig 93; 22 Nov Exeter Hurdle 16.5f Good F/6
    DATA for: Best recent form figure 93, 18 lb above field average; Official rating 99, 17 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 16 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Giddyupadingdong (hrs_37489753) | 6yo G | 144lb | OR 75 | draw 0 | jockey Jack Tudor | trainer Neil Mulholland (14d 7/26) | headgear p (1st time) | last run 18 days | form -53675 | MARKET 8.3% | 09:00 median 9.00 | Matchbook 12.00
    comment: Giddyupadingdong is yet to win in his last five starts, though a fifth last time out, 18 days ago, and a third four starts back show some consistency, and he has run over today's trip and going. The trainer's form is a plus, but 144 lb and a run of finishes no better than fifth since that third hold him back.
    DATA: model 3.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 15 Jul Uttoxeter Hurdle 15.8f Good 6/12; 16 Nov Plumpton Hurdle 16f Good To Soft 7/8; 3 Dec Wincanton Hurdle 15f Good To Firm 5/6 fig 70
    DATA for: Trainer 27% wins (7/26), last 14 days; Carries 8 lb less than average; First-time headgear
    DATA against: Best recent form figure 70, 5 lb below field average; Official rating 75, 7 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Viva Vincente (hrs_59059280) | 5yo G | 154lb | OR 85 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/31) | headgear p (1st time) | last run 18 days | form 050-85 | MARKET 8.0% | 09:00 median 9.00 | Matchbook 13.00
    comment: Fifth last time out, 18 days ago, and a fifth four starts back too, but Viva Vincente is winless in his last five and has run over today's trip before.
    DATA: model 11.0% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 25 Feb Wincanton Hurdle 15.2f Good To Soft 15/18; 4 Nov Chepstow Hurdle 19.5f Good To Soft 8/16; 3 Dec Leicester Hurdle 20.5f Soft (g/s Places (straight) Good, G/f Places (r)) 5/7 fig 81
    DATA for: Best recent form figure 81, 6 lb above field average; First-time headgear
    DATA against: Trainer 0 wins from 31 runs, last 14 days
- Mr Zee (hrs_21686553) | 9yo G | 148lb | OR 79 | draw 0 | jockey Harry Reed | trainer Michael Blake (14d 0/2) | headgear p | last run 28 days | form 7412-9 | MARKET 7.7% | 09:00 median 10.00 | Matchbook 12.50
    comment: Mr Zee was beaten into ninth last time out, which makes him hard to fancy after 28 days off, though he did score three starts back and was second two starts back.
    DATA: model 16.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 15 Jan Wincanton Hurdle 15.2f Heavy 1/13; 1 Feb Market Rasen Hurdle 16.6f Soft 2/8; 23 Nov Huntingdon Hurdle 16f Good 9/11 fig 71
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 71, 4 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Aged 9, older than most of this field
- Saucats (hrs_40312321) | 5yo G | 153lb | OR 84 | draw 0 | jockey Callum Pritchard | trainer Syd Hosie (14d 0/8) | headgear tp | last run 8 days | form 371406 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 23.00
    comment: Saucats was sixth last time out, just eight days ago, and has been a winner four starts back, but a fourth and an unplaced run since show he's struggled to build on it.
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 18 | last 3: 6 Oct Huntingdon Hurdle 19.6f Good 4/7; 23 Nov Huntingdon Hurdle 16f Good 11/11; 13 Dec Wincanton Hurdle 15f Good To Firm 6/7 fig 70
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 70, 5 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days
- Savant du Mesnil (hrs_40553730) | 6yo G | 161lb | OR 92 | draw 0 | jockey Mr Joshua Newman(5) | trainer Kayley Woollacott (14d 2/6) | headgear tp | last run 28 days | form PP1-7P | MARKET 3.1% | 09:00 median 23.00 | Matchbook 36.00
    comment: The risk is obvious: he was pulled up last time and in two of his last five.
    DATA: model 4.7% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 21 Oct Worcester Hurdle 16f Good To Soft 7/7; 23 Nov Kempton Hurdle 16f Good PU/9
    DATA for: Official rating 92, 10 lb above field average; Trainer 33% wins (2/6), last 14 days
    DATA against: Carries 9 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Freddie Fleetfoot (hrs_29212582) | 8yo G | 142lb | OR 69 | draw 0 | jockey Megan Bevan(7) | trainer Carroll Gray (14d 0/2) | headgear - | last run 11 days | form 2-P7P6 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 38.00
    comment: Winless in his last five, Freddie Fleetfoot has two pulled-up efforts in that spell and was only sixth last time out, so he is hard to fancy at 142 lb. On the plus side, he ran just 11 days ago, has run over today's trip and going, and was second five starts back.
    DATA: model 3.4% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 3 Oct Fontwell Hurdle 19.1f Good 7/9; 26 Nov Taunton Hurdle 19f Good To Firm PU/10; 10 Dec Taunton Hurdle 16.5f Good To Firm 6/8 fig 62
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 62, 13 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 69, 13 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 4 jumps runs
- Knowstone (hrs_58931243) | 4yo F | 145lb | OR 76 | draw 0 | jockey David Noonan | trainer Nigel Hawke (14d 2/8) | headgear - | last run 17 days | form 55-77 | MARKET 1.8% | 09:00 median 34.00 | Matchbook 80.00
    comment: Knowstone has finished fifth, fifth, seventh and seventh in her last four, so she is winless in that spell, though she has run over today's trip and going and is back after 17 days.
    DATA: model 2.2% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 21 Oct Worcester Hurdle 16f Good To Soft 7/10; 4 Dec Uttoxeter Hurdle 20f Good To Soft 7/9
    DATA for: Trainer 25% wins (2/8), last 14 days; Carries 7 lb less than average
    DATA against: Official rating 76, 6 lb below field average; Last-run finishing speed -6.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Talap (hrs_19709403) | 9yo G | 142lb | OR 72 | draw 0 | jockey Jack Stenhouse(7) | trainer Gordon Edwards (14d 0/2) | headgear p | last run 11 days | form P025-P | MARKET 1.6% | 09:00 median 41.00 | Matchbook 80.00
    comment: Talap is hard to fancy, pulled up last time out and again five starts back, and winless in his last five, though a second three starts back and a fifth two starts back show some ability.
    DATA: model 9.0% | style Leader (led 23% of runs) | runs in data 4 | last 3: 12 Feb Taunton Hurdle 19f Heavy 2/10; 26 Feb Taunton Hurdle 19f Good To Soft 5/9; 10 Dec Taunton Hurdle 24f Good To Firm PU/10
    DATA for: Carries 10 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 72, 10 lb below field average; Pulled up in 1 of its last 4 jumps runs; Aged 9, older than most of this field
- Dissident (hrs_44512832) | 4yo G | 163lb | OR 94 | draw 0 | jockey Cian Murphy(7) | trainer Helen Nelmes (14d 0/2) | headgear - | last run 151 days | form 31567- | MARKET 1.6% | 09:00 median 41.00 | Matchbook 75.00
    comment: Dissident has dropped away to a seventh last time out, but he won four starts back and was third five starts back, and he has run over today's trip and going before.
    DATA: model 11.0% | style Midfield (led 23% of runs) | runs in data 9 | last 3: 10 Jun Yarmouth Flat 14.1f Soft 7/9; 1 Jul Epsom Downs Flat 12f Good 4/10; 23 Jul Southwell Flat 12.1f Standard 7/9
    DATA for: Official rating 94, 12 lb above field average
    DATA against: Carries 11 lb more than average; Returns from a 151-day break
- Tipu Sultan (hrs_57654597) | 4yo G | 153lb | OR 84 | draw 0 | jockey Richie McLernon | trainer Richenda Ford (14d 0/1) | headgear - | last run 63 days | form P4-286 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 100.00
    comment: Without a win in his last five, Tipu Sultan was sixth last time out and returns from a 63-day break, and a second three starts back is the only real highlight.
    DATA: model 3.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 3 Oct Fontwell Hurdle 17.7f Good 8/11; 19 Oct Plumpton Hurdle 20.5f Good 6/7 fig 74
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Last-run finishing speed -4.8% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs

## 2:30 Taunton | race_id rac_32308214172 | Christmas Jumper Handicap Steeple Chase
Chase | Class 5 | 3m2f57y | going Good | Turf | 9 runners | rating band 0-105 | age 5yo+
DATA pace: Strong pace - 4 habitual front-runners (Catwalk Girl, Anytrixwilldo, Check The Score, Edgewell). A contested lead should set things up for horses coming from behind.
- Bertie Wooster (hrs_27451879) | 8yo G | 158lb | OR 95 | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 4/32) | headgear t | last run 29 days | form 244-P4 | MARKET 20.2% | 09:00 median 4.33 | Matchbook 4.60 | CHECK (skip line 4.11)
    comment: Bertie Wooster arrives fresh from a fourth last time out, 29 days ago, with a second five starts back showing his best, and he has run over today's trip and going before. Yet to win in his last five, he carries 158 lb, which is the main risk.
    DATA: model 15.9% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 6 Mar Exeter Chase 19.2f Good To Soft 4/11; 17 Oct Newton Abbot Chase 26f Good PU/5; 22 Nov Exeter Hurdle 21.5f Good 4/8 fig 99
    DATA for: Best recent form figure 99, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 95, 6 lb above field average
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Bells of Ufford (hrs_41171725) | 6yo G | 149lb | OR 86 | draw 0 | jockey David Noonan | trainer Mitchell Hunt & Tim Vaughan (14d 0/7) | headgear tp | last run 27 days | form -25424 | MARKET 18.5% | 09:00 median 4.50 | Matchbook 5.20
    comment: Bells of Ufford is consistent, with a fourth last time out and a second two starts back, though he's yet to win in his last five. He has run on today's going and returns after 27 days, but 149 lb is a hefty burden for an 86-rated gelding.
    DATA: model 12.1% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 25 Aug Stratford Hurdle 22f Good To Firm 4/8; 14 Oct Ffos Las Chase 23.8f Good To Soft 2/10; 24 Nov Southwell Chase 24.5f Good 4/9 fig 81
    DATA against: Best recent form figure 81, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Check The Score (hrs_32682671) | 8yo G | 159lb | OR 96 | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 4/24) | headgear p | last run 37 days | form /25-64 | MARKET 17.4% | 09:00 median 4.50 | Matchbook 5.90
    comment: The risk is 159 lb, plus he is yet to win in his last four starts.
    DATA: model 15.4% | style Leader (led 43% of runs) | runs in data 4 | last 3: 15 Mar Chepstow Chase 23.6f Soft 5/11; 1 Nov Huntingdon Hurdle 25f Good 6/8 fig 88; 14 Nov Wetherby Chase 24f Good 4/4 fig 93
    DATA for: Best recent form figure 93, 4 lb above field average; Official rating 96, 7 lb above field average
    DATA against: Carries 6 lb more than average; Pace: likely to be taken on for the lead
- Yorgunnabeplucky (hrs_39959423) | 6yo G | 146lb | OR 83 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/31) | headgear p | last run 33 days | form 34P-2P | MARKET 11.6% | 09:00 median 7.50 | Matchbook 8.20
    comment: Yorgunnabeplucky is hard to fancy after pulling up last time out, with another pulled up three starts back, and his trainer is 0/31 in the last 14 days. He has run on today's going and was second two starts back, but he carries 146 lb and is winless in his last five.
    DATA: model 8.6% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 13 Mar Fakenham Chase 24.2f Good To Soft PU/3; 19 Oct Plumpton Chase 20f Good 2/4 fig 79; 18 Nov Ffos Las Hurdle 20f Good To Soft PU/11
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 79, 10 lb below field average; Official rating 83, 6 lb below field average; Trainer 0 wins from 31 runs, last 14 days; Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 2 of its last 4 jumps runs
- Catwalk Girl (hrs_49757855) | 6yo M | 168lb | OR 105 | draw 0 | jockey Mr James King(3) | trainer Max Comley (14d 0/21) | headgear - | last run 15 days | form F-1366 | MARKET 9.3% | 09:00 median 9.50 | Matchbook 10.00
    DATA: model 9.0% | style Leader (led 38% of runs) | runs in data 8 | last 3: 12 May Hereford Hurdle 25.5f Good To Firm 3/5; 12 Nov Market Rasen Chase 24f Good To Soft 6/6; 6 Dec Huntingdon Chase 23.5f Good 6/10 fig 101
    DATA for: Best recent form figure 101, 12 lb above field average; Official rating 105, 16 lb above field average
    DATA against: Trainer 0 wins from 21 runs, last 14 days; Carries 15 lb more than average; Fell or unseated in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Anytrixwilldo (hrs_34003578) | 8yo G | 160lb | OR 97 | draw 0 | jockey Richie McLernon | trainer Jonjo & A.J. O'Neill (14d 0/31) | headgear b | last run 31 days | form -66316 | MARKET 8.7% | 09:00 median 10.00 | Matchbook 11.00
    comment: Won two starts back and was third the run before, so Anytrixwilldo has the profile of a real threat, and he has run over today's trip and going before off a 31-day break; the main risk is a yard going 0/31, with a sixth last time out.
    DATA: model 17.0% | style Leader (led 43% of runs) | runs in data 8 | last 3: 17 Oct Newton Abbot Chase 26f Good 3/5 fig 92; 28 Oct Huntingdon Chase 23.5f Good 1/6 fig 95; 20 Nov Catterick Chase 25f Good 6/8 fig 86
    DATA for: Best recent form figure 95, 6 lb above field average; Official rating 97, 8 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 31 runs, last 14 days; Last-run finishing speed -5.8% vs that field (faded); Carries 7 lb more than average; Pace: likely to be taken on for the lead
- Edgewell (hrs_34003025) | 8yo G | 151lb | OR 88 | draw 0 | jockey Harry Reed | trainer Nick Scholfield (14d 1/9) | headgear b | last run 26 days | form 1163P3 | MARKET 7.1% | 09:00 median 13.00 | Matchbook 13.00
    DATA: model 11.5% | style Leader (led 63% of runs) | runs in data 15 | last 3: 28 Aug Fontwell Chase 21.6f Good 3/7; 6 Sep Fontwell Chase 26f Good PU/6; 25 Nov Hereford Chase 25f Good 3/5
    DATA against: Last-run finishing speed -5.3% vs that field (faded); Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Walkingtheline (hrs_40591943) | 6yo M | 142lb | OR 76 | draw 0 | jockey Lewis Saunders(5) | trainer Steph Cameron (14d 0/1) | headgear ht | last run 8 days | form 12P553 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 19.50
    comment: Walkingtheline bounces back from a pulled up four starts back with a third last time out, and she is fresh enough after just eight days, having run over today's going before. Carrying 142 lb off an official 76, she has only one win in her last six, so consistency is the question.
    DATA: model 5.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 16 Jul Worcester Hurdle 23f Good 5/5; 13 Nov Southwell Chase 24.5f Good 5/5 fig 72; 13 Dec Southwell Chase 24.5f Good To Soft 3/6 fig 74
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Carries 11 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 74, 15 lb below field average; Official rating 76, 13 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Deadly Missile (hrs_24592799) | 9yo G | 142lb | OR 72 | draw 0 | jockey Ben Poste | trainer Rosemary Gasson (14d 0/2) | headgear p | last run 25 days | form 413-5P | MARKET 2.3% | 09:00 median 34.00 | Matchbook 50.00
    comment: Pulled up last time out and only a fifth two starts back, so Deadly Missile is hard to fancy on recent evidence, though he did win four starts back and has run over today's trip and going.
    DATA: model 5.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 26 Sep Market Rasen Chase 23.9f Good 5/7; 26 Nov Market Rasen Chase 24f Good To Soft PU/10
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 72, 17 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs

## 3:00 Taunton | race_id rac_32308216109 | Savanna Stevens Conditional Jockeys' Handicap Hurdle Race
Hurdle | Class 5 | 2m7f198y | going Good | Turf | 7 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Barafundle Bay is the only habitual front-runner and may be allowed an easy lead.
- Dublinofficecallin (hrs_52896921) | 5yo G | 170lb | OR 94 | draw 0 | jockey Benjamin Macey | trainer Kerry Lee (14d 1/8) | headgear - | last run 8 days | form -70311 | MARKET 26.9% | 09:00 median 3.25 | Matchbook 3.60 | CHECK (skip line 3.09)
    comment: Winner last time out and two starts back, Dublinofficecallin arrives in cracking nick after just eight days, and he has run over today's trip and going before. The main risk is the hefty 170 lb on his back.
    DATA: model 16.1% | style Held up (led 3% of runs) | runs in data 10 | last 3: 12 Nov Hereford Hurdle 21.5f Good To Firm 3/7 fig 86; 26 Nov Taunton Hurdle 24f Good To Firm 1/8 fig 87; 13 Dec Wincanton Hurdle 24.5f Good To Firm 1/5 fig 92
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Colonial Empire (hrs_24541391) | 9yo G | 166lb | OR 97 | draw 0 | jockey Jay Tidball | trainer Mitchell Hunt & Tim Vaughan (14d 0/7) | headgear b (1st time) | last run 8 days | form 22P-P2 | MARKET 16.1% | 09:00 median 5.50 | Matchbook 6.00
    comment: Colonial Empire is a gelding in solid recent form, second last time out just eight days ago and also second five starts back, and he has run over today's trip and going before.
    DATA: model 12.4% | style Held up (led 3% of runs) | runs in data 4 | last 3: 26 Mar Chepstow Hurdle 23.6f Good To Soft PU/15; 8 Nov Ffos Las Hurdle 24f Soft PU/11; 13 Dec Wincanton Hurdle 24.5f Good To Firm 2/5 fig 94
    DATA for: Best recent form figure 94, 6 lb above field average; Official rating 97, 6 lb above field average; First-time headgear
    DATA against: Pulled up in 2 of its last 4 jumps runs; Aged 9, older than most of this field
- Barafundle Bay (hrs_37275357) | 5yo M | 160lb | OR 91 | draw 0 | jockey Ellis Collier(3) | trainer Christian Williams (14d 4/9) | headgear - | last run 11 days | form 804111 | MARKET 15.2% | 09:00 median 5.50 | Matchbook 6.60
    comment: Barafundle Bay arrives in cracking form, having won last time out and two and three starts back, and she's fresh from a run just 11 days ago, having run on today's going before.
    DATA: model 14.6% | style Leader (led 54% of runs) | runs in data 7 | last 3: 13 Oct Hereford Hurdle 19.7f Good To Firm 1/7; 14 Nov Windsor Hurdle 20f Good 1/11 fig 84; 10 Dec Taunton Hurdle 19f Good To Firm 1/7 fig 89
    DATA for: Trainer 44% wins (4/9), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Dalcassian Girl (hrs_49578200) | 6yo M | 144lb | OR 75 | draw 0 | jockey Jack Stenhouse(3) | trainer Chris Honour (14d 1/7) | headgear - | last run 11 days | form 2-4P24 | MARKET 14.3% | 09:00 median 6.00 | Matchbook 6.80
    comment: Dalcassian Girl is yet to win in her last five, though a fourth last time out, a second two starts back and a quick 11-day turnaround show she's in decent heart, and she has run over today's trip and going.
    DATA: model 6.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 14 Nov Windsor Hurdle 20f Good PU/11; 26 Nov Taunton Hurdle 24f Good To Firm 2/8 fig 73; 10 Dec Taunton Hurdle 24f Good To Firm 4/10
    DATA for: Carries 17 lb less than average
    DATA against: Best recent form figure 73, 16 lb below field average; Official rating 75, 16 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Annie Express (hrs_29735636) | 8yo M | 168lb | OR 99 | draw 0 | jockey Elliott England(5) | trainer Robbie Llewellyn (14d 0/5) | headgear - | last run 17 days | form 14-3F4 | MARKET 12.6% | 09:00 median 7.00 | Matchbook 7.80
    comment: Annie Express arrives fresh from a fourth last time out just 17 days ago, with a third three starts back and a win five starts back, and she has run over today's trip and going before.
    DATA: model 27.3% | style Held up (led 5% of runs) | runs in data 9 | last 3: 12 Oct Worcester Chase 20f Good To Soft 3/7; 4 Nov Chepstow Chase 23.5f Good F/5; 4 Dec Uttoxeter Hurdle 23.5f Good To Soft 4/10 fig 97
    DATA for: Best recent form figure 97, 8 lb above field average; Official rating 99, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Hawa Jumeirah (hrs_36328985) | 5yo G | 154lb | OR 85 | draw 0 | jockey Cian Murphy(7) | trainer Helen Nelmes (14d 0/2) | headgear t | last run 36 days | form 336433 | MARKET 8.8% | 09:00 median 10.00 | Matchbook 11.00
    comment: He has run on today's going before, which helps.
    DATA: model 8.9% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 22 Sep Fontwell Hurdle 17.7f Good 4/9; 15 Oct Fontwell Hurdle 19f Good To Soft 3/7 fig 86; 15 Nov Fontwell Hurdle 21.5f Soft 3/8 fig 79
    DATA for: Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 85, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Elusiveness (hrs_37686852) | 7yo M | 166lb | OR 97 | draw 0 | jockey Chad Bament | trainer Jeremy Scott (14d 0/6) | headgear tb | last run 399 days | form 11/64- | MARKET 6.1% | 09:00 median 13.00 | Matchbook 17.00
    comment: Elusiveness won twice in a row three and four starts back, and she has run over today's trip and on this going, so she makes a real threat at 166 lb off an official mark of 97. The one concern is a 399-day absence, with a sixth and a fourth in her last two outings.
    DATA: model 14.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 97, 6 lb above field average
    DATA against: Returns from a 399-day break; Lightly raced: 0 runs in our data, so the model has little to go on
