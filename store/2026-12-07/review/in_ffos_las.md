# Card review packet: Ffos Las, 2026-12-07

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
{"meeting": "ffos_las", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:25 Ffos Las | race_id rac_32307210806 | Diplomat Hotel Llanelli Novices' Hurdle Race (Div I) (GBB Race)
Hurdle | Class 4 | 1m7f182y | going Good To Soft | Turf | 12 runners | rating band - | age 4yo+
DATA pace: Lone leader - Blinded By Grace is the only habitual front-runner and may be allowed an easy lead.
- Kaiser Ball (hrs_49609105) | 6yo G | 154lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/105) | headgear ht (1st time) | wind surgery | last run 344 days | form 1/3- | MARKET 53.9% | 09:00 median 1.53 | Matchbook -
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 27% wins (28/105), last 14 days; First-time headgear
    DATA against: Returns from a 344-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- The Flaggy Shore (hrs_52495646) | 5yo M | 154lb | OR 117 | draw 0 | jockey Sam Twiston-Davies | trainer Ben Clarke (14d 0/6) | headgear - | last run 32 days | form 126-12 | MARKET 22.0% | 09:00 median 3.50 | Matchbook -
    DATA: model 20.0% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 7 Mar Sandown NH Flat 16f Soft 6/10; 20 May Ffos Las Hurdle 15.8f Good To Soft 1/5; 5 Nov Newbury Hurdle 16.5f Good To Soft 2/10 fig 111
    DATA for: Best recent form figure 111, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
- That'll Be Oxo (hrs_59216311) | 5yo G | 154lb | OR - | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 3/13) | headgear - | last run 329 days | form 31- | MARKET 7.8% | 09:00 median 8.50 | Matchbook -
    DATA: model 15.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 12 Jan Hereford NH Flat 16.2f Soft 1/10
    DATA for: Trainer 23% wins (3/13), last 14 days; Last-run finishing speed +6.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 329-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Headofthevalley (hrs_48112232) | 6yo G | 161lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/22) | headgear - | last run 39 days | form 3/1 | MARKET 6.3% | 09:00 median 11.00 | Matchbook -
    DATA: model 17.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 29 Oct Ffos Las Hurdle 16f Heavy 1/9 fig 115
    DATA for: Best recent form figure 115, 11 lb above field average; Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Youcancountonme (hrs_17394935705) | 4yo G | 154lb | OR - | draw 0 | jockey Harry Cobden | trainer Anthony Honeyball (14d 4/22) | headgear - | last run 32 days | form 2-6 | MARKET 3.8% | 09:00 median 19.00 | Matchbook -
    DATA: model 4.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newbury Hurdle 16.5f Good To Soft 6/9 fig 109
    DATA for: Best recent form figure 109, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Blinded By Grace (hrs_55091939) | 5yo G | 154lb | OR - | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 1/16) | headgear - | last run 19 days | form 3-166 | MARKET 1.5% | 09:00 median 34.00 | Matchbook -
    DATA: model 9.7% | style Leader (led 54% of runs) | runs in data 3 | last 3: 24 May Uttoxeter NH Flat 15.8f Good 1/5; 12 Jun Newton Abbot NH Flat 16.8f Good 6/6; 18 Nov Ffos Las Hurdle 16f Good To Soft 6/9 fig 95
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Best recent form figure 95, 9 lb below field average
- Irishcoffee (hrs_17394926318) | 5yo G | 154lb | OR - | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/8) | headgear - | last run 33 days | form 9 | MARKET 1.3% | 09:00 median 61.00 | Matchbook -
    DATA: model 4.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft 9/14 fig 94
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Best recent form figure 94, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Mighty Rhythm (hrs_63809522) | 4yo G | 154lb | OR - | draw 0 | jockey Ned Fox(3) | trainer Tom Symonds (14d 2/10) | headgear - | last run 29 days | form 9-56 | MARKET 0.9% | 09:00 median 59.00 | Matchbook -
    DATA: model 3.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Apr Bangor-on-Dee NH Flat 16.7f Good 9/11; 22 Oct Ffos Las NH Flat 16f Soft 5/6 fig 95; 8 Nov Ffos Las Hurdle 16f Soft 6/11 fig 98
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Best recent form figure 98, 6 lb below field average
- Ramblingamblinman (hrs_58534917) | 5yo G | 154lb | OR - | draw 0 | jockey Bryan Carver | trainer Chris Honour (14d 0/4) | headgear - | last run 33 days | form 4-7 | MARKET 0.9% | 09:00 median 59.00 | Matchbook -
    DATA: model 4.9% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 21 Feb Chepstow NH Flat 16.1f Soft 4/8; 4 Nov Chepstow NH Flat 16f Good To Soft 7/13
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Moonlight Ballet (hrs_63323617) | 4yo F | 147lb | OR - | draw 0 | jockey Sean Houlihan | trainer Susan Gardner (14d 1/3) | headgear - | last run 51 days | form 47 | MARKET 0.7% | 09:00 median 81.00 | Matchbook -
    DATA: model 3.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 May Newton Abbot NH Flat 16.8f Good 4/10; 17 Oct Newton Abbot NH Flat 17f Good 7/7
    DATA against: Last-run finishing speed -14.9% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Megatothemax (hrs_64938097) | 4yo F | 147lb | OR - | draw 0 | jockey Lee Edwards | trainer Bernard Llewellyn & Robert Williams (14d 0/1) | headgear h | last run 88 days | form 364 | MARKET 0.6% | 09:00 median 100.50 | Matchbook -
    DATA: model 7.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 3 Jun Newton Abbot NH Flat 16.8f Good To Soft 3/8; 28 Aug Sedgefield NH Flat 16.8f Good 6/9; 10 Sep Worcester NH Flat 16f Good 4/8
    DATA against: First run over hurdles in our data
- Blazing Force (hrs_17395679364) | 7yo G | 154lb | OR - | draw 0 | jockey Ben Godfrey | trainer Nigel Hawke (14d 0/5) | headgear - | last run 17 days | form 6/7 | MARKET 0.3% | 09:00 median 151.00 | Matchbook -
    DATA: model 3.7% | style Unknown | runs in data 1 | last 3: 20 Nov Chepstow Hurdle 16f Soft 7/13
    DATA against: Last-run finishing speed -2.1% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 12:55 Ffos Las | race_id rac_32306817595 | Diplomat Hotel Llanelli Novices' Hurdle Race (Div II) (GBB Race)
Hurdle | Class 4 | 1m7f182y | going Good To Soft | Turf | 12 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Presley (hrs_59025337) | 5yo G | 161lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/105) | headgear - | last run 32 days | form 32-1 | MARKET 59.4% | 09:00 median 1.40 | Matchbook -
    DATA: model 36.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 8 Mar Warwick NH Flat 16f Good To Soft 2/10; 5 Nov Newbury Hurdle 16.5f Good To Soft 1/9 fig 114
    DATA for: Best recent form figure 114, 14 lb above field average; Trainer 27% wins (28/105), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- The Punter (hrs_60343262) | 4yo G | 154lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Clive Boultbee-Brooks (14d 1/5) | headgear - | last run 288 days | form 1- | MARKET 20.1% | 09:00 median 3.75 | Matchbook -
    DATA: model 17.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Feb Hereford Hurdle 16.2f Soft 1/7
    DATA for: Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +4.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 288-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Fast Society (hrs_35150024) | 5yo G | 154lb | OR - | draw 0 | jockey Sean Bowen | trainer Rebecca Curtis (14d 1/15) | headgear - | wind surgery | last run 658 days | form /- | MARKET 6.5% | 09:00 median 9.00 | Matchbook -
    DATA: model 5.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 658-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Justoneglance (hrs_17395676235) | 5yo G | 154lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 4/38) | headgear - | last run 17 days | form F | MARKET 3.1% | 09:00 median 23.00 | Matchbook -
    DATA: model 2.5% | style Unknown | runs in data 1 | last 3: 20 Nov Chepstow Hurdle 16f Soft F/13
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs
- Yet Another Secret (hrs_51186037) | 5yo G | 154lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/32) | headgear - | last run - days | form - | MARKET 2.6% | 09:00 median 26.00 | Matchbook -
    DATA: model 5.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Miravis (hrs_17394102348) | 4yo G | 154lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/22) | headgear - | last run 39 days | form 2 | MARKET 2.4% | 09:00 median 23.00 | Matchbook -
    DATA: model 8.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Ffos Las NH Flat 16f Heavy 2/6 fig 100
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Right Royal Rascal (hrs_63680470) | 4yo G | 154lb | OR - | draw 0 | jockey Callum Pritchard | trainer Tom Symonds (14d 2/10) | headgear - | last run 29 days | form 6-95 | MARKET 2.2% | 09:00 median 34.00 | Matchbook -
    DATA: model 4.4% | style Held up (led 5% of runs) | runs in data 3 | last 3: 16 Apr Hereford NH Flat 16.2f Good 6/11; 22 Oct Ffos Las Hurdle 16f Soft 9/11 fig 93; 8 Nov Ffos Las Hurdle 16f Soft 5/11 fig 103
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Don't Rein Me In (hrs_57909628) | 4yo G | 154lb | OR - | draw 0 | jockey Bryan Carver | trainer Chris Honour (14d 0/4) | headgear - | last run 93 days | form 2047-5 | MARKET 1.1% | 09:00 median 81.00 | Matchbook -
    DATA: model 6.0% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 22 Feb Hereford NH Flat 16.2f Soft 4/10; 22 Mar Exeter Hurdle 16.7f Good 7/9; 5 Sep Stratford Hurdle 16.3f Good 5/6
    DATA against: Returns from a 93-day break
- Nuptown Girl (hrs_42073892) | 4yo F | 147lb | OR - | draw 0 | jockey Lee Edwards | trainer Bernard Llewellyn & Robert Williams (14d 0/1) | headgear p | last run 19 days | form P4 | MARKET 0.8% | 09:00 median 81.00 | Matchbook -
    DATA: model 5.6% | style Held up (led 4% of runs) | runs in data 13 | last 3: 2 Aug Yarmouth Flat 10.1f Good To Firm 1/5; 26 Oct Hereford Hurdle 16f Good To Firm PU/12; 18 Nov Ffos Las Hurdle 16f Good To Soft 4/9 fig 95
    DATA against: Best recent form figure 95, 4 lb below field average; Race comments mention jumping mistakes in 2 of its last 2 runs; Pulled up in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Mac J (hrs_61340699) | 5yo G | 154lb | OR - | draw 0 | jockey Jay Tidball(5) | trainer David Rees (14d 0/0) | headgear - | last run 19 days | form 74-4 | MARKET 0.8% | 09:00 median 101.00 | Matchbook -
    DATA: model 4.5% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 5 Feb Huntingdon NH Flat 15.8f Soft 7/8; 25 Mar Hereford NH Flat 16.2f Good 4/9; 18 Nov Ffos Las Hurdle 16f Good To Soft 4/7 fig 86
    DATA against: Best recent form figure 86, 14 lb below field average
- Mysteriosa (hrs_61975389) | 4yo F | 147lb | OR - | draw 0 | jockey Charlie Price | trainer Katy Price (14d 0/1) | headgear t | last run 14 days | form 0P-68 | MARKET 0.5% | 09:00 median 201.00 | Matchbook -
    DATA: model 2.3% | style Held up (led 4% of runs) | runs in data 4 | last 3: 7 Apr Exeter NH Flat 16.7f Good PU/6; 26 Oct Hereford Hurdle 16f Good To Firm 6/12; 23 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 8/12
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- El Dorado (hrs_60561186) | 4yo G | 154lb | OR - | draw 0 | jockey Conor Ring | trainer Sheila Lewis (14d 0/2) | headgear - | last run 19 days | form 0-07 | MARKET 0.5% | 09:00 median 201.00 | Matchbook -
    DATA: model 1.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Apr Chepstow NH Flat 16.1f Good To Soft 10/11; 1 Nov Worcester Hurdle 16f Good To Soft 15/16; 18 Nov Ffos Las Hurdle 16f Good To Soft 7/9 fig 99
    DATA against: Poor recent finishing positions

## 1:25 Ffos Las | race_id rac_32306819532 | Turf Services EBF 'National Hunt' Maiden Hurdle Race (Qualifier) (GBB Race)
Hurdle | Class 4 | 2m4f | going Good To Soft | Turf | 16 runners | rating band - | age 4-6yo
DATA pace: Lone leader - Just For Dad is the only habitual front-runner and may be allowed an easy lead.
- Minella Premier (hrs_41190142) | 6yo G | 158lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/32) | headgear t | last run 265 days | form 1/11- | MARKET 45.1% | 09:00 median 1.77 | Matchbook -
    DATA: model 14.6% | style Unknown | runs in data 2 | last 3: 22 Feb Fontwell NH Flat 17.7f Heavy 1/4; 17 Mar Wetherby NH Flat 16f Good To Soft 1/9
    DATA for: Last-run finishing speed +5.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 265-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Ink Black Heart (hrs_48953177) | 5yo G | 158lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/105) | headgear - | wind surgery | last run 29 days | form 4/23-3 | MARKET 11.1% | 09:00 median 6.50 | Matchbook -
    DATA: model 10.8% | style Unknown | runs in data 2 | last 3: 17 Mar Exeter NH Flat 16.7f Good To Soft 3/10; 8 Nov Ffos Las Hurdle 16f Soft 3/11 fig 106
    DATA for: Best recent form figure 106, 10 lb above field average; Trainer 27% wins (28/105), last 14 days; Last-run finishing speed +2.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Seanchai (hrs_17396176875) | 4yo G | 158lb | OR - | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 3/10) | headgear - | last run 282 days | form 1- | MARKET 8.0% | 09:00 median 9.00 | Matchbook -
    DATA: model 5.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 30% wins (3/10), last 14 days
    DATA against: Returns from a 282-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Just For Dad (hrs_59150630) | 5yo G | 158lb | OR - | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/8) | headgear - | last run 260 days | form 83- | MARKET 7.1% | 09:00 median 11.00 | Matchbook -
    DATA: model 6.7% | style Leader (led 57% of runs) | runs in data 1 | last 3: 22 Mar Carlisle NH Flat 17f Good To Soft 3/4
    DATA for: Pace: may get an uncontested lead
    DATA against: Returns from a 260-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Salvador Lord (hrs_17395106757) | 6yo G | 158lb | OR - | draw 0 | jockey Sean Bowen | trainer Rebecca Curtis (14d 1/15) | headgear - | last run 589 days | form 1/ | MARKET 5.7% | 09:00 median 12.00 | Matchbook -
    DATA: model 5.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 589-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Karaka de Thaix (hrs_17394927361) | 6yo G | 158lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 7/30) | headgear - | last run 29 days | form 1/4 | MARKET 4.5% | 09:00 median 13.00 | Matchbook -
    DATA: model 9.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 8 Nov Ffos Las Hurdle 20f Soft 4/9 fig 88
    DATA for: Trainer 23% wins (7/30), last 14 days
    DATA against: Best recent form figure 88, 8 lb below field average; Last-run finishing speed -2.5% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Feel No Fear (hrs_17394613418) | 5yo G | 158lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Kim Bailey & Mat Nicholls (14d 3/13) | headgear - | last run 39 days | form 2/5 | MARKET 4.1% | 09:00 median 19.00 | Matchbook -
    DATA: model 8.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Ffos Las Hurdle 20f Heavy 5/11 fig 102
    DATA for: Best recent form figure 102, 6 lb above field average; Trainer 23% wins (3/13), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Kappa des Mottes (hrs_44975098) | 5yo G | 158lb | OR - | draw 0 | jockey Ned Fox(3) | trainer Tom Symonds (14d 2/10) | headgear - | last run 29 days | form 52-3 | MARKET 3.8% | 09:00 median 19.00 | Matchbook -
    DATA: model 5.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 18 Feb Southwell NH Flat 15.8f Soft 5/11; 16 Apr Hereford NH Flat 16.2f Good 2/11; 8 Nov Ffos Las NH Flat 16f Soft 3/9 fig 104
    DATA for: Best recent form figure 104, 8 lb above field average; Trainer 20% wins (2/10), last 14 days; Good recent finishing positions
    DATA against: First run over hurdles in our data
- Lil Fortune (hrs_59461010) | 5yo G | 158lb | OR 117 | draw 0 | jockey Lorcan Murtagh | trainer Georgina Nicholls (14d 2/9) | headgear - | last run 267 days | form 22- | MARKET 3.4% | 09:00 median 19.00 | Matchbook -
    DATA: model 9.8% | style Held up (led 8% of runs) | runs in data 2 | last 3: 5 Feb Lingfield Hurdle 19.5f Heavy 2/6; 15 Mar Chepstow Hurdle 23.6f Soft 2/7
    DATA for: Trainer 22% wins (2/9), last 14 days; Good recent finishing positions
    DATA against: Returns from a 267-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Mybluesuedeshoes (hrs_17395541688) | 5yo G | 158lb | OR - | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 3/13) | headgear - | last run 17 days | form P1-6 | MARKET 2.6% | 09:00 median 23.00 | Matchbook -
    DATA: model 3.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Nov Chepstow Hurdle 19.5f Soft 6/12 fig 94
    DATA for: Trainer 23% wins (3/13), last 14 days
    DATA against: Last-run finishing speed -2.1% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Litaque (hrs_52709069) | 5yo G | 158lb | OR - | draw 0 | jockey Ben Jones | trainer Mickey Bowen (14d 1/16) | headgear - | last run 29 days | form F-1329 | MARKET 1.4% | 09:00 median 67.00 | Matchbook -
    DATA: model 5.7% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 6 Jun Worcester NH Flat 16f Good 3/9; 5 Jul Market Rasen NH Flat 16.6f Good 2/11; 8 Nov Ffos Las NH Flat 16f Soft 9/9
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data
- Sirgreg (hrs_58099433) | 5yo G | 158lb | OR - | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 3/21) | headgear - | last run 40 days | form 3-4 | MARKET 1.4% | 09:00 median 81.00 | Matchbook -
    DATA: model 2.3% | style Unknown | runs in data 1 | last 3: 28 Oct Newton Abbot Hurdle 21.5f Good To Soft 4/4
    DATA against: Last-run finishing speed -5.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Honest John (hrs_17396572172) | 4yo G | 158lb | OR - | draw 0 | jockey Kielan Woods | trainer Christian Williams (14d 2/19) | headgear - | last run - days | form - | MARKET 0.8% | 09:00 median 67.00 | Matchbook -
    DATA: model 5.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- The Fate of Ovilia (hrs_17395973490) | 5yo G | 158lb | OR - | draw 0 | jockey James Murray(10) | trainer Mickey Bowen (14d 1/16) | headgear - | last run 8 days | form P | MARKET 0.5% | 09:00 median 175.50 | Matchbook -
    DATA: model 2.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Nov Ffos Las Hurdle 20f Good To Soft PU/14
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- George's Maze (hrs_17395917168) | 6yo G | 158lb | OR - | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 2/19) | headgear - | last run 14 days | form 0 | MARKET 0.3% | 09:00 median 151.00 | Matchbook -
    DATA: model 2.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 23 Nov Bangor-on-Dee Hurdle 19.5f Good To Soft 11/14
    DATA against: Last-run finishing speed -5.1% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Madethempay (hrs_17393572504) | 5yo M | 151lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Laura Horsfall (14d 0/3) | headgear ht | last run 24 days | form 35 | MARKET 0.2% | 09:00 median 201.00 | Matchbook -
    DATA: model 2.1% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 13 Oct Southwell NH Flat 15.8f Good 3/4; 13 Nov Southwell NH Flat 16f Good 5/7 fig 79
    DATA against: Best recent form figure 79, 16 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data

## 1:55 Ffos Las | race_id rac_32306821469 | Adept GRP Cabinets Mares' Handicap Steeple Chase (Challenger Mares' Chase Series Qualifier) (GBB Race)
Chase | Class 4 | 2m7f177y | going Good To Soft | Turf | 9 runners | rating band 0-120 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Twistthenightaway (hrs_46449753) | 6yo M | 159lb | OR 111 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/105) | headgear - | last run 41 days | form 611P-6 | MARKET 18.6% | 09:00 median 4.33 | Matchbook - | CHECK (skip line 4.11)
    comment: Twistthenightaway won two starts in a row three and four runs back, but she was pulled up two starts ago and was only sixth last time out after 41 days off.
    DATA: model 20.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 25 Feb Bangor-on-Dee Hurdle 23.1f Soft 1/5; 18 Apr Ayr Hurdle 24.3f Heavy PU/9; 27 Oct Bangor-on-Dee Chase 24f Good To Soft 6/13 fig 105
    DATA for: Trainer 27% wins (28/105), last 14 days
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Harmony Heights (hrs_38203347) | 7yo M | 159lb | OR 111 | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 4/38) | headgear - | last run 28 days | form 3251-2 | MARKET 13.8% | 09:00 median 5.50 | Matchbook -
    comment: Harmony Heights was second last time out and a winner two starts back, a solid profile for a mare who has run over today's trip and going before after 28 days off. The main risk is her 159 lb burden, which is a hefty weight to carry.
    DATA: model 10.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 17 Feb Newbury Hurdle 24.3f Soft 5/5; 11 Apr Chepstow Hurdle 23.6f Good To Soft 1/6; 9 Nov Carlisle Chase 20f Good 2/7 fig 108
    DATA for: Has won at this trip or further; Good recent finishing positions
- Letterston Lady (hrs_29313053) | 8yo M | 170lb | OR 122 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 1/16) | headgear - | last run 16 days | form 11-273 | MARKET 13.6% | 09:00 median 6.00 | Matchbook -
    comment: Letterston Lady brings strong recent form, a third last time out and a winner four and five starts back, and she has run over today's trip and going before after a fresh 16 days off. The risk is the 170 lb she carries, with a seventh two starts back showing she can have an off day.
    DATA: model 13.6% | style Held up (led 4% of runs) | runs in data 3 | last 3: 24 Sep Perth Hurdle 23.9f Good 2/11; 5 Nov Newcastle Hurdle 24f Good 7/8 fig 115; 21 Nov Ascot Hurdle 24.5f Good To Firm 3/8 fig 120
    DATA for: Best recent form figure 120, 12 lb above field average; Official rating 122, 14 lb above field average; Good recent finishing positions
    DATA against: Carries 14 lb more than average; First run over fences in our data; Pace: steady gallop likely, hard to come from off the pace
- Followango (hrs_34571530) | 8yo M | 154lb | OR 106 | draw 0 | jockey Miss Eleanor Williams(7) | trainer Mrs C. Williams (14d 1/22) | headgear - | last run 29 days | form 6144-2 | MARKET 12.5% | 09:00 median 6.50 | Matchbook -
    comment: Followango arrives in solid form, a second last time out following a fourth two starts back and a fourth three starts back, and she has run over today's trip and going before. Against that, the yard is cold at 1/22 recently and she carries 154 lb off 106.
    DATA: model 11.4% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 14 Feb Wincanton Chase 15.7f Heavy 4/5; 1 Mar Ffos Las Chase 19.4f Heavy 4/6; 8 Nov Ffos Las Hurdle 24f Soft 2/11 fig 105
    DATA for: Has won at this trip or further
- Love Me (hrs_40669020) | 6yo M | 148lb | OR 100 | draw 0 | jockey Gavin Sheehan | trainer Jo Davis (14d 0/1) | headgear t | last run 46 days | form 3P53-2 | MARKET 12.1% | 09:00 median 7.00 | Matchbook -
    comment: Love Me is winless in her last five, though a second last time out and a third two starts back show she's rarely far away; she has run over today's trip and going.
    DATA: model 10.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 21 Mar Bangor-on-Dee Hurdle 19.6f Good 5/10; 11 Apr Chepstow Hurdle 23.6f Good To Soft 3/6; 22 Oct Ffos Las Chase 19.5f Soft 2/9 fig 103
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 103, 4 lb below field average; Official rating 100, 8 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Slim Marvel (hrs_34166895) | 8yo M | 153lb | OR 105 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/15) | headgear - | wind surgery | last run 29 days | form 5274-2 | MARKET 12.0% | 09:00 median 7.00 | Matchbook -
    comment: Slim Marvel is winless in her last five, though she was second last time out and has also finished second four starts back, so she's rarely out of it.
    DATA: model 8.9% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 31 Mar Bangor-on-Dee Hurdle 23.1f Good 7/8; 24 Apr Chepstow Hurdle 23.6f Good 4/4; 8 Nov Ffos Las Chase 24f Good 2/6 fig 104
- Presenting Doy (hrs_37790382) | 7yo M | 153lb | OR 105 | draw 0 | jockey Harry Cobden | trainer Emma Lavelle (14d 4/19) | headgear - | wind surgery | last run 18 days | form /P95-4 | MARKET 8.7% | 09:00 median 9.50 | Matchbook -
    comment: The risk is a winless recent run, with a fifth and a ninth before that, and 153 lb to carry.
    DATA: model 11.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 17 Feb Market Rasen Hurdle 20.6f Soft 9/12; 11 Apr Chepstow Hurdle 23.6f Good To Soft 5/6; 19 Nov Warwick Chase 20f Soft 4/7
    DATA for: Trainer 21% wins (4/19), last 14 days
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Juracique (hrs_35389186) | 7yo M | 147lb | OR 99 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/19) | headgear - | last run 381 days | form 478/8- | MARKET 5.7% | 09:00 median 15.00 | Matchbook -
    comment: Unexposed mare who returns after 381 days off, having finished eighth, eighth, seventh and fourth in her last four, so she's yet to win in that spell and open to improvement. She carries 147 lb off an official mark of 99.
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 99, 9 lb below field average; Returns from a 381-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Minniemum (hrs_27593685) | 9yo M | 159lb | OR 111 | draw 0 | jockey Sam Twiston-Davies | trainer Henry Daly (14d 1/15) | headgear - | last run 30 days | form PP45-5 | MARKET 2.9% | 09:00 median 23.00 | Matchbook -
    comment: Minniemum has finished fifth in each of her last two starts and a fourth three runs back, so she is running consistently, and she has run over today's trip and on the going.
    DATA: model 5.4% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 23 Mar Wincanton Chase 25.1f Good 4/4; 23 Apr Warwick Chase 25.5f Good 5/6; 7 Nov Uttoxeter Chase 24f Good 5/5
    DATA against: Pulled up in 1 of its last 4 jumps runs

## 2:25 Ffos Las | race_id rac_32306823406 | 3As Leisure Novices' Limited Handicap Hurdle Race
Hurdle | Class 5 | 2m4f | going Good To Soft | Turf | 15 runners | rating band 0-95 | age 4yo+
DATA pace: Lone leader - Neeps And Tatties is the only habitual front-runner and may be allowed an easy lead.
- For Old Times Sake (hrs_49974274) | 5yo G | 153lb | OR 82 | draw 0 | jockey Harry Cobden | trainer Neil Mulholland (14d 2/33) | headgear - | last run 19 days | form 69P-62 | MARKET 31.9% | 09:00 median 2.25 | Matchbook -
    comment: Runner-up last time out just 19 days ago, For Old Times Sake has run over today's trip and going, though he is yet to win in his last five starts and was a sixth two starts back.
    DATA: model 10.5% | style Held up (led 3% of runs) | runs in data 7 | last 3: 6 Apr Hereford Hurdle 16.2f Good PU/10; 15 Oct Fontwell Hurdle 17.5f Good To Soft 6/9 fig 71; 18 Nov Ffos Las Hurdle 20f Good To Soft 2/11 fig 81
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Brisky Dancer (hrs_44975371) | 5yo G | 152lb | OR 81 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/8) | headgear tp (1st time) | last run 46 days | form 65-7 | MARKET 9.9% | 09:00 median 7.00 | Matchbook -
    comment: Lightly raced and yet to win, Brisky Dancer was seventh last time out after a fifth two starts back, so he looks unexposed and open to improvement. He returns after 46 days off, carrying 152 lb off an official mark of 81.
    DATA: model 5.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 3 Feb Taunton Hurdle 19f Heavy 5/7; 22 Oct Ffos Las Hurdle 16f Soft 7/10
    DATA for: Carries 5 lb less than average; First-time headgear
    DATA against: Official rating 81, 5 lb below field average; Last-run finishing speed -3.2% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Gili Island (hrs_61456122) | 4yo G | 152lb | OR 81 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/105) | headgear - | last run 20 days | form 49-40P | MARKET 9.4% | 09:00 median 7.00 | Matchbook -
    comment: Gili Island has been fourth twice in his last five, and his 20-day break since pulling up should leave him fresh. He has run on today's going, carries 152 lb off 81, and is helped by a yard going well at 27% over 14 days, though the main risk is that last-time-out pull-up.
    DATA: model 3.0% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 11 Oct Chepstow Hurdle 16.1f Good To Soft 4/6; 1 Nov Worcester Hurdle 16f Good To Soft 14/16; 17 Nov Carlisle Hurdle 20f Good To Soft PU/14
    DATA for: Trainer 27% wins (28/105), last 14 days; Carries 5 lb less than average
    DATA against: Official rating 81, 5 lb below field average; Pulled up in 1 of its last 3 jumps runs
- Neeps And Tatties (hrs_42226317) | 7yo M | 158lb | OR 87 | draw 0 | jockey Jonathan Burke | trainer Richard Phillips (14d 0/4) | headgear h | last run 19 days | form 4724-1 | MARKET 9.3% | 09:00 median 7.75 | Matchbook -
    DATA: model 14.8% | style Leader (led 38% of runs) | runs in data 6 | last 3: 16 Mar Ffos Las Hurdle 20f Soft 2/6; 21 Apr Ffos Las Hurdle 20f Good 4/7; 18 Nov Ffos Las Hurdle 20f Good To Soft 1/11 fig 85
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Agent Argylle (hrs_46483017) | 6yo G | 159lb | OR 88 | draw 0 | jockey Tom Bellamy | trainer Richard Phillips (14d 0/4) | headgear - | last run 33 days | form 8757-4 | MARKET 9.2% | 09:00 median 7.50 | Matchbook -
    comment: Fourth last time out is his best finish in a winless recent spell, and he has run over today's trip and going before, but a seventh two starts back and a 159 lb burden leave him with plenty to do.
    DATA: model 4.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 27 Feb Newbury Hurdle 20.5f Good To Soft 5/6; 20 Mar Newbury Hurdle 20.5f Good To Soft 7/8; 4 Nov Chepstow Hurdle 19.5f Good To Soft 4/16 fig 83
    DATA for: Last-run finishing speed +3.9% vs that field (finished strongly)
- Riseandcall (hrs_17394615504) | 5yo G | 151lb | OR 80 | draw 0 | jockey David Noonan | trainer Ben Clarke (14d 0/6) | headgear - | last run 17 days | form 32-055 | MARKET 4.9% | 09:00 median 13.00 | Matchbook -
    comment: Unexposed and open to improvement, Riseandcall has finished fifth in each of his last two starts after a second and a third earlier in that run, and he returns just 17 days after his latest outing. He's yet to win in recent form and carries 151 lb.
    DATA: model 3.3% | style Held up (led 5% of runs) | runs in data 3 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft 11/14; 15 Nov Fontwell Hurdle 17.5f Soft 5/13; 20 Nov Chepstow Hurdle 16f Soft 5/13
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 80, 6 lb below field average
- Out of Focus (hrs_33303879) | 8yo G | 159lb | OR 88 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/22) | headgear p | last run 29 days | form 4262-4 | MARKET 4.1% | 09:00 median 15.00 | Matchbook -
    comment: Out of Focus has been consistent without a win, finishing fourth last time out and second two starts back, and he has run over today's trip before, but he carries 159 lb off a mark of 88 and his yard is out of form at one from 22.
    DATA: model 9.9% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 8 Jan Ffos Las Hurdle 15.8f Heavy 6/8; 27 Jan Chepstow Hurdle 19.5f Soft 2/10; 8 Nov Ffos Las Hurdle 20f Soft 4/8 fig 82
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Aged 8, older than most of this field
- Three Zambezi's (hrs_39699065) | 6yo G | 153lb | OR 82 | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 2/19) | headgear - | last run 251 days | form /0P41- | MARKET 3.9% | 09:00 median 12.00 | Matchbook -
    DATA: model 18.6% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 11 Feb Hereford Chase 20.9f Heavy 4/10; 31 Mar Bangor-on-Dee Chase 24.1f Good 1/10
    DATA for: Last-run finishing speed +4.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 251-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Aye Over Tee (hrs_17394124251) | 4yo G | 160lb | OR 89 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/32) | headgear p (1st time) | last run 20 days | form 046 | MARKET 3.5% | 09:00 median 17.00 | Matchbook -
    comment: Lightly raced and yet to win in his last three starts, Aye Over Tee was a sixth last time out and a fourth two starts back, so he looks unexposed with scope to improve. Back after 20 days, he carries 160 lb off an official mark of 89.
    DATA: model 2.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Oct Carlisle Hurdle 17f Good 10/13; 4 Nov Chepstow Hurdle 16f Good To Soft 4/13; 17 Nov Carlisle Hurdle 17f Soft 6/10
    DATA for: First-time headgear
- Valenciaga (hrs_55882407) | 5yo G | 166lb | OR 95 | draw 0 | jockey Callum Pritchard | trainer Sheila Lewis (14d 0/2) | headgear t | last run 25 days | form 279-54 | MARKET 2.9% | 09:00 median 41.00 | Matchbook -
    comment: Valenciaga was a fourth last time out, only 25 days ago, and was a second five starts back before a seventh and a ninth, so he is fresh enough and capable of better.
    DATA: model 3.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 26 Oct Hereford Hurdle 19.5f Good To Firm 5/6; 12 Nov Hereford Hurdle 16f Good To Firm 4/12
    DATA for: Official rating 95, 9 lb above field average
    DATA against: Carries 9 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- Lady Showtime (hrs_40591971) | 7yo M | 151lb | OR 80 | draw 0 | jockey James Best | trainer Nigel Hawke (14d 0/5) | headgear p (1st time) | last run 14 days | form 3478/6 | MARKET 2.9% | 09:00 median 51.00 | Matchbook -
    comment: Lady Showtime has been winless in her last five, with a third five starts back her best finish, but she's fresh from a run 14 days ago and has run over today's trip.
    DATA: model 2.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 23 Nov Huntingdon Hurdle 20.5f Good 6/8
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Official rating 80, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Tobi Kanobee (hrs_46484305) | 7yo G | 157lb | OR 86 | draw 0 | jockey Ben Godfrey | trainer Claire Hitch (14d 0/0) | headgear - | last run 39 days | form 6503-P | MARKET 2.8% | 09:00 median 51.00 | Matchbook -
    DATA: model 6.6% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 23 Mar Wincanton Hurdle 19.8f Good 11/12; 14 Apr Newton Abbot Hurdle 21.6f Good 3/9; 29 Oct Stratford Hurdle 18.5f Good To Soft PU/11
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Nancefordshore (hrs_51341647) | 5yo G | 164lb | OR 93 | draw 0 | jockey Joe Anderson(3) | trainer Grace Harris (14d 0/7) | headgear - | last run 11 days | form 66F-67 | MARKET 1.9% | 09:00 median 34.00 | Matchbook -
    comment: Nancefordshore is winless in his last five, with a seventh last time out, a sixth two starts back and a fall three starts back, so he is hard to fancy. Carrying 164 lb off 93 is a big ask, though he has run over today's trip and is back quickly after 11 days.
    DATA: model 6.4% | style Held up (led 4% of runs) | runs in data 5 | last 3: 26 Mar Chepstow Hurdle 19.5f Good To Soft F/10; 8 Nov Ffos Las Hurdle 20f Soft 6/8 fig 83; 26 Nov Lingfield Hurdle 23f Good 7/7
    DATA for: Official rating 93, 7 lb above field average
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Last-run finishing speed -9.6% vs that field (faded); Poor recent finishing positions; Carries 7 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Myfavourite Friend (hrs_54842487) | 6yo G | 165lb | OR 94 | draw 0 | jockey Calum Hogan(5) | trainer Laura Horsfall (14d 0/3) | headgear - | last run 28 days | form 750-7 | MARKET 1.7% | 09:00 median 51.00 | Matchbook -
    comment: Myfavourite Friend is winless in his last four, finishing seventh last time out and seventh again four starts back, so he is hard to fancy.
    DATA: model 3.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 9 Nov Stratford Hurdle 16.5f Good To Soft 7/12 fig 87
    DATA for: Best recent form figure 87, 4 lb above field average; Official rating 94, 8 lb above field average
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 8 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Bath Taverness (hrs_58993235) | 5yo M | 156lb | OR 85 | draw 0 | jockey Lee Edwards | trainer David Evans (14d 0/12) | headgear - | last run 28 days | form -1UP58 | MARKET 1.5% | 09:00 median 41.00 | Matchbook -
    comment: The risk is a patchy recent record, with an eighth last time out and a pulled up and an unseated before that, plus 156 lb to carry.
    DATA: model 5.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 11 Oct Chepstow Hurdle 19.5f Good To Soft PU/7; 26 Oct Hereford Hurdle 16f Good To Firm 5/12 fig 80; 9 Nov Stratford Hurdle 16.5f Good To Soft 8/12
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs

## 2:55 Ffos Las | race_id rac_32306825343 | Barry Murphy Racing Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 3m1f60y | going Good To Soft | Turf | 14 runners | rating band 0-120 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Hillcrest, House of Habsburg, Nambiti). A contested lead should set things up for horses coming from behind.
- Patriotik (hrs_35335790) | 7yo G | 160lb | OR 112 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/22) | headgear - | last run 17 days | form 65P-52 | MARKET 16.6% | 09:00 median 4.50 | Matchbook - | CHECK (skip line 4.27)
    DATA: model 6.5% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 17 Apr Ayr Hurdle 24.3f Soft PU/15; 29 Oct Ffos Las Chase 19.5f Good 5/6 fig 102; 20 Nov Chepstow Chase 23.5f Good 2/11 fig 104
    DATA for: Last-run finishing speed +8.3% vs that field (finished strongly)
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 5 jumps runs
- Solar System (hrs_34789727) | 7yo G | 161lb | OR 113 | draw 0 | jockey Harry Cobden | trainer Philip Hobbs & Johnson White (14d 3/21) | headgear p | last run 15 days | form 5036-3 | MARKET 15.9% | 09:00 median 5.00 | Matchbook -
    comment: The main risk is that he is yet to win in his last five starts and shoulders 161 lb.
    DATA: model 7.8% | style Held up (led 3% of runs) | runs in data 5 | last 3: 2 Mar Southwell Chase 24.3f Soft 3/6; 4 Apr Haydock Chase 25.6f Good 6/11; 22 Nov Exeter Chase 24f Good 3/5 fig 111
    DATA for: Best recent form figure 111, 6 lb above field average; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
- House of Habsburg (hrs_39699296) | 6yo G | 168lb | OR 120 | draw 0 | jockey Jack Tudor | trainer Christian Williams (14d 2/19) | headgear - | last run 274 days | form 52111- | MARKET 13.7% | 09:00 median 5.00 | Matchbook -
    comment: House of Habsburg arrives on a hat-trick of wins, but 274 days off is a major concern, and he carries 168 lb off an official mark of 120.
    DATA: model 18.8% | style Leader (led 38% of runs) | runs in data 2 | last 3: 23 Jan Warwick Chase 25.5f Good To Soft 1/8; 8 Mar Warwick Chase 29.2f Good To Soft 1/8
    DATA for: Official rating 120, 11 lb above field average; Last-run finishing speed +9.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 11 lb more than average; Returns from a 274-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Fairye Forth (hrs_40352613) | 7yo G | 163lb | OR 115 | draw 0 | jockey Sean Bowen | trainer Rebecca Curtis (14d 1/15) | headgear - | last run 39 days | form /32-15 | MARKET 11.1% | 09:00 median 7.00 | Matchbook -
    comment: Fairye Forth has solid recent form, a fifth last time out following a win two starts back and a second three starts back, and he has run on today's going.
    DATA: model 11.1% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 21 Apr Ffos Las Hurdle 20f Good 2/12; 5 May Ffos Las Hurdle 20f Good 1/5; 29 Oct Ffos Las Chase 25.5f Good 5/5
    DATA for: Official rating 115, 6 lb above field average; Good recent finishing positions
    DATA against: Last-run finishing speed -9.6% vs that field (faded); Carries 6 lb more than average
- Jaccours (hrs_38017469) | 7yo G | 159lb | OR 111 | draw 0 | jockey Charlie Price | trainer Robbie Llewellyn (14d 1/4) | headgear p (1st time) | last run 16 days | form 1P6-2P | MARKET 8.0% | 09:00 median 10.00 | Matchbook -
    comment: Jaccours was pulled up last time out, but a second two starts back and a win five starts back show he can go well, and he has run on today's going before.
    DATA: model 6.8% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 21 Apr Ffos Las Chase 19.4f Good 6/7; 14 Oct Ffos Las Chase 28f Soft 2/7 fig 110; 21 Nov Haydock Chase 25.5f Good PU/6
    DATA for: Best recent form figure 110, 5 lb above field average; First-time headgear
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Nambiti (hrs_24468045) | 8yo G | 156lb | OR 108 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/19) | headgear - | last run 285 days | form 2/4P4- | MARKET 7.0% | 09:00 median 10.00 | Matchbook -
    comment: Nambiti is yet to win in his last four, though a fourth last time out and a second four starts back show some ability, and he has run over today's trip and going.
    DATA: model 3.1% | style Leader (led 38% of runs) | runs in data 2 | last 3: 23 Jan Warwick Chase 25.5f Good To Soft PU/8; 25 Feb Wincanton Chase 25.1f Good To Soft 4/5
    DATA against: Returns from a 285-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Pace: likely to be taken on for the lead
- Hillcrest (hrs_23407076) | 11yo G | 169lb | OR 121 | draw 0 | jockey Sam Twiston-Davies | trainer Henry Daly (14d 1/15) | headgear v | last run 274 days | form /3P23- | MARKET 5.4% | 09:00 median 13.00 | Matchbook -
    comment: Hillcrest is yet to win in his last four, but a third last time out and a second two starts back show he is in good heart, and he has run over today's trip and going before.
    DATA: model 8.5% | style Leader (led 38% of runs) | runs in data 2 | last 3: 24 Jan Uttoxeter Chase 26.1f Soft 2/8; 8 Mar Carlisle Chase 24.5f Good To Soft 3/5
    DATA for: Official rating 121, 12 lb above field average; Good recent finishing positions
    DATA against: Carries 12 lb more than average; Returns from a 274-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Aged 11, older than most of this field; Pace: likely to be taken on for the lead
- Express Surprise (hrs_34361446) | 7yo G | 158lb | OR 110 | draw 0 | jockey Lorcan Williams | trainer Clive Boultbee-Brooks (14d 1/5) | headgear t | last run 24 days | form 141P-P | MARKET 5.3% | 09:00 median 13.00 | Matchbook -
    comment: Express Surprise won three starts back and five starts back, but he has been pulled up in his last two outings, which raises doubts after 24 days off.
    DATA: model 6.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 15 Mar Chepstow Chase 23.6f Soft 1/11; 24 Apr Perth Chase 30.6f Good PU/11; 13 Nov Southwell Chase 26f Good PU/5
    DATA for: Trainer 20% wins (1/5), last 14 days; Pace: a contested lead should suit its hold-up style
    DATA against: Pulled up in 2 of its last 4 jumps runs
- The Big Reveal (hrs_30016371) | 8yo G | 142lb | OR 94 | draw 0 | jockey Joe Anderson(3) | trainer Grace Harris (14d 0/7) | headgear p | last run 267 days | form 24F1P- | MARKET 4.7% | 09:00 median 15.00 | Matchbook -
    comment: Pulled up last time out and absent 267 days since, and a faller three starts back, so The Big Reveal is hard to fancy, though he did win two starts back and has run over today's trip and going.
    DATA: model 6.4% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 27 Jan Chepstow Chase 23.6f Soft F/16; 13 Feb Chepstow Chase 23.6f Soft 1/11; 15 Mar Chepstow Chase 23.6f Soft PU/11
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 94, 15 lb below field average; Returns from a 267-day break; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs
- Jolie Baie (hrs_33302598) | 7yo M | 146lb | OR 98 | draw 0 | jockey Gavin Sheehan | trainer Jo Davis (14d 0/1) | headgear t | wind surgery | last run 268 days | form 63051- | MARKET 4.3% | 09:00 median 17.00 | Matchbook -
    comment: Jolie Baie won last time out and has run over today's trip and going, but 268 days off and 146 lb on an official mark of 98 make her hard to fancy.
    DATA: model 6.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 Jan Newbury Hurdle 24.3f Good To Soft 14/17; 5 Feb Huntingdon Hurdle 25f Soft 5/6; 14 Mar Fontwell Hurdle 25.8f Soft 1/6
    DATA for: Has won at this trip or further; Carries 11 lb less than average
    DATA against: Official rating 98, 11 lb below field average; Returns from a 268-day break; First run over fences in our data
- Karuma Grey (hrs_29116955) | 8yo G | 148lb | OR 100 | draw 0 | jockey Callum Pritchard | trainer Barry Murphy (14d 0/7) | headgear - | wind surgery | last run 54 days | form F5P-P5 | MARKET 3.3% | 09:00 median 21.00 | Matchbook -
    comment: The risk is a patchy record, with two pulled-up runs and a fall in his last five, and 54 days off.
    DATA: model 3.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 25 Mar Hexham Chase 31.9f Soft PU/11; 5 May Ffos Las Chase 23.8f Good PU/9; 14 Oct Ffos Las Chase 28f Soft 5/7
    DATA for: Carries 9 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 100, 9 lb below field average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 2 of its last 5 jumps runs
- Esperti (hrs_25427703) | 9yo G | 152lb | OR 104 | draw 0 | jockey Jay Tidball(5) | trainer David Rees (14d 0/0) | headgear - | last run 17 days | form 11-237 | MARKET 2.6% | 09:00 median 26.00 | Matchbook -
    comment: Last time out's seventh follows a third and a second, and the pair of wins four and five starts back look a while ago now.
    DATA: model 6.5% | style Held up (led 5% of runs) | runs in data 8 | last 3: 4 May Fakenham Chase 29.1f Good 2/10; 30 May Stratford Chase 27.5f Good To Firm 3/5; 20 Nov Chepstow Chase 23.5f Good 7/11
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Last-run finishing speed -3.6% vs that field (faded)
- Well Dick (hrs_28220563) | 9yo G | 160lb | OR 112 | draw 0 | jockey David Noonan | trainer David Pipe (14d 1/24) | headgear - | wind surgery | last run 591 days | form PP1PP/ | MARKET 1.4% | 09:00 median 51.00 | Matchbook -
    comment: Well Dick has pulled up in four of his last five starts, though he did win three starts back, and he has run on today's going before. A 591-day absence and a cold yard (1/24 in the last 14 days) hold him back, while 160 lb is a stiff burden off 112.
    DATA: model 5.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 591-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lord Roco (hrs_24040072) | 10yo G | 155lb | OR 107 | draw 0 | jockey James Best | trainer Barry Murphy (14d 0/7) | headgear p | last run 8 days | form 23U/B9 | MARKET 0.7% | 09:00 median 91.00 | Matchbook -
    comment: Lord Roco is yet to win in his last five starts and was only ninth last time out, after being brought down and unseating in the two runs before, though a third and a second sit further back. He has run on today's going and is back quickly after eight days, but 155 lb is a hefty burden.
    DATA: model 3.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 23 Nov Bangor-on-Dee Chase 20.5f Good To Soft BD/11; 29 Nov Ffos Las Chase 24f Good To Soft 9/11 fig 96
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 96, 9 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs

## 3:25 Ffos Las | race_id rac_32306827280 | Golwg Gwendraeth Open National Hunt Flat Race (GBB Race)
NH Flat | Class 5 | 1m7f182y | going Good To Soft | Turf | 15 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 3 of 15 runners.
- Road To Destiny (hrs_17395692923) | 4yo G | 154lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 7/30) | headgear - | last run 253 days | form 2- | MARKET 18.3% | 09:00 median 4.00 | Matchbook - | CHECK (skip line 3.80)
    comment: Road To Destiny filled the runner-up spot on his only recent start, but he returns after 253 days off and carries 154 lb. He's lightly raced and unexposed, so there could be improvement in him, though he is yet to win.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 23% wins (7/30), last 14 days
    DATA against: Returns from a 253-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Nothinlikehim (hrs_17396037113) | 4yo G | 154lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 28/105) | headgear - | last run 281 days | form 3- | MARKET 12.2% | 09:00 median 5.50 | Matchbook -
    comment: Nothinlikehim showed some promise when third on his only recent start, but he returns after 281 days off and carries 154 lb. That limited form marks him as unexposed and open to improvement, with a yard in good nick (28 from 105 in the last 14 days).
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 27% wins (28/105), last 14 days
    DATA against: Returns from a 281-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Freetobe (hrs_17394296346) | 4yo G | 154lb | OR - | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 4/38) | headgear - | last run 44 days | form 2-4 | MARKET 11.0% | 09:00 median 7.00 | Matchbook -
    comment: The main risk is a 44-day absence, with 154 lb to carry and yet to win in his last two starts.
    DATA: model 6.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 24 Oct Cheltenham NH Flat 16.5f Good To Soft 4/10 fig 104
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- West of The River (hrs_17394792814) | 4yo G | 161lb | OR - | draw 0 | jockey Nick Slatter(3) | trainer David Killahena & Graeme McPherson (14d 0/12) | headgear - | last run 35 days | form 1 | MARKET 10.4% | 09:00 median 6.50 | Matchbook -
    DATA: model 16.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Nov Southwell NH Flat 16f Good 1/12 fig 109
    DATA for: Best recent form figure 109, 5 lb above field average; Last-run finishing speed +8.1% vs that field (finished strongly); Has won at this trip or further
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Top Magneto (hrs_17395672063) | 4yo G | 154lb | OR - | draw 0 | jockey Sean Bowen | trainer Rebecca Curtis (14d 1/15) | headgear - | last run - days | form - | MARKET 9.7% | 09:00 median 7.50 | Matchbook -
    comment: Top Magneto is unexposed with no recorded form to go on, so this gelding is open to improvement on debut. He carries 154 lb, and with nothing yet shown, any step forward would be a bonus.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Forever Sam (hrs_17395684579) | 4yo G | 154lb | OR - | draw 0 | jockey Freddie Gingell | trainer Paul Nicholls (14d 7/30) | headgear - | last run - days | form - | MARKET 8.6% | 09:00 median 8.50 | Matchbook -
    comment: Forever Sam is unexposed with no recorded form to go on, so he arrives with plenty to prove and scope to improve.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 23% wins (7/30), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Fazard Rocket (hrs_17396573215) | 4yo G | 154lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/32) | headgear t (1st time) | last run - days | form - | MARKET 7.2% | 09:00 median 9.50 | Matchbook -
    comment: He carries 154 lb on debut, and with no form to lean on, he's a horse to learn about.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Richmond Park (hrs_17396578430) | 5yo G | 154lb | OR - | draw 0 | jockey Jonathan Burke | trainer Ian Chanin (14d 1/5) | headgear - | last run 253 days | form FF- | MARKET 6.2% | 09:00 median 11.00 | Matchbook -
    comment: Richmond Park is lightly raced and unexposed, having fallen last time out and again two starts back, so there's little form to judge and plenty of scope for improvement. He's yet to win in recent form and returns after 253 days off, carrying 154 lb.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Returns from a 253-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Barton Pass (hrs_17394786556) | 4yo G | 154lb | OR - | draw 0 | jockey Paul O'Brien | trainer Charlie Longsdon (14d 5/10) | headgear - | last run 33 days | form 5 | MARKET 5.2% | 09:00 median 16.25 | Matchbook -
    comment: The main risk is that he is yet to win in his recent form.
    DATA: model 8.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow NH Flat 16f Good To Soft 5/13 fig 99
    DATA for: Trainer 50% wins (5/10), last 14 days; Last-run finishing speed +8.2% vs that field (finished strongly)
    DATA against: Best recent form figure 99, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Mustered Chords (hrs_17396528366) | 4yo G | 154lb | OR - | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/10) | headgear - | last run - days | form - | MARKET 3.2% | 09:00 median 24.50 | Matchbook -
    comment: Mustered Chords is an unraced gelding with no form to go on, so he's a pure unknown and open to improvement. He carries 154 lb on debut, and with nothing on the board, he's best judged on how he shows on the day.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Petasus (hrs_17396577387) | 5yo G | 154lb | OR - | draw 0 | jockey Harry Cobden | trainer Neil Mulholland (14d 2/33) | headgear - | last run - days | form - | MARKET 2.7% | 09:00 median 23.00 | Matchbook -
    comment: Petasus is unexposed on his debut, with no form to go on, so there's plenty of scope for improvement as he steps out for the first time. He carries 154 lb.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Just Another Month (hrs_17396575301) | 5yo G | 154lb | OR - | draw 0 | jockey Tabitha Worsley | trainer Georgie Howell (14d 1/3) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 91.00 | Matchbook -
    comment: Just Another Month is unexposed, with no recorded form to lean on, so this looks a clean-slate debut for the gelding. He carries 154 lb, and there should be plenty of scope for improvement.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Magna Moon (hrs_17396448055) | 4yo G | 154lb | OR - | draw 0 | jockey David Noonan | trainer Nigel Hawke (14d 0/5) | headgear h (1st time) | last run - days | form - | MARKET 1.4% | 09:00 median 81.00 | Matchbook -
    comment: Unraced and with no form to go on, Magna Moon makes his debut carrying 154 lb, so he's an unknown quantity. He is entirely unexposed and open to improvement, though he has nothing yet to show on the track.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Forever Looking (hrs_17396574258) | 4yo G | 154lb | OR - | draw 0 | jockey Sean Houlihan | trainer Susan Gardner (14d 1/3) | headgear - | last run - days | form - | MARKET 1.3% | 09:00 median 67.00 | Matchbook -
    comment: Forever Looking is unraced and makes his debut, so he's totally unexposed and open to improvement with nothing on the board to judge him by yet. He carries 154 lb, and the first run should reveal plenty.
    DATA: model 6.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Memphis Bel (hrs_17394101305) | 4yo G | 154lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/22) | headgear - | last run 39 days | form U | MARKET 1.2% | 09:00 median 68.50 | Matchbook -
    comment: Lightly raced and unexposed, Memphis Bel unseated last time out 39 days ago and is yet to show what he can do, so there's scope for improvement. He carries 154 lb, though the yard is quiet at 1/22 in the last fortnight.
    DATA: model 2.6% | style Unknown | runs in data 1 | last 3: 29 Oct Ffos Las NH Flat 16f Heavy UR/6
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
