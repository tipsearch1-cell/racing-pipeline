# Card review packet: Exeter, 2026-12-04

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
{"meeting": "exeter", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:20 Exeter | race_id rac_32306496053 | Jodie Standing's Point-To-Point Recruits Pony Racing Authority Graduates Handicap Hurdle Race (For Conditional Jockeys And Amateur Riders That Have Ridden In Pra Pony Races)
Hurdle | Class 5 | 2m7f25y | going Good | Turf | 7 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Locked Down Lad (hrs_40332523) | 6yo G | 159lb | OR 81 | draw 0 | jockey Harry Atkins | trainer Joe Tickle (14d 1/9) | headgear - | last run 12 days | form P-6431 | MARKET 29.5% | 09:00 median 2.88 | Matchbook 3.35
    comment: Locked Down Lad won last time out and a third two starts back shows an upturn, while a quick 12-day turnaround keeps him fresh and he has run over today's trip and going.
    DATA: model 22.5% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 16 Jul Worcester Hurdle 20f Good 4/7; 1 Nov Worcester Hurdle 23f Good To Soft 3/9 fig 78; 22 Nov Exeter Hurdle 21.5f Good 1/8 fig 84
    DATA for: Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Lydeard Girl (hrs_48953128) | 5yo M | 165lb | OR 94 | draw 0 | jockey Mr Joshua Newman | trainer Kayley Woollacott (14d 1/5) | headgear - | last run 22 days | form 42U2-5 | MARKET 19.7% | 09:00 median 4.50 | Matchbook 4.80
    DATA: model 12.6% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 18 Mar Hereford Hurdle 19.7f Good UR/8; 1 Apr Wincanton Hurdle 24.7f Good 2/7; 12 Nov Hereford Hurdle 21.5f Good To Firm 5/7 fig 87
    DATA for: Best recent form figure 87, 5 lb above field average; Official rating 94, 11 lb above field average; Trainer 20% wins (1/5), last 14 days
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Last-run finishing speed -2.4% vs that field (faded); Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Hardy Buck (hrs_28824754) | 8yo G | 150lb | OR 79 | draw 0 | jockey Fern O'Brien | trainer Max Comley (14d 0/4) | headgear tv | last run 14 days | form -62331 | MARKET 19.0% | 09:00 median 4.50 | Matchbook 5.20
    comment: Hardy Buck won last time out and was third in two runs before that, so the form looks solid, and he is fresh from a 14-day break and has run over today's trip and going.
    DATA: model 18.0% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 26 Sep Market Rasen Chase 23.9f Good 3/7; 21 Oct Fontwell Chase 26f Soft 3/8; 20 Nov Catterick Chase 25f Good 1/8 fig 76
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Best recent form figure 76, 6 lb below field average
- Charlies Jetaway (hrs_52709097) | 5yo G | 149lb | OR 78 | draw 0 | jockey Will Featherstone | trainer Syd Hosie (14d 2/7) | headgear - | last run 281 days | form 6803P- | MARKET 16.3% | 09:00 median 5.50 | Matchbook 5.80
    comment: Charlies Jetaway is hard to fancy after being pulled up last time out and returning from 281 days off, while he is winless in his last five starts.
    DATA: model 11.3% | style Midfield (led 29% of runs) | runs in data 3 | last 3: 17 Jan Taunton Hurdle 19f Good To Soft 10/13; 14 Feb Wincanton Hurdle 21.4f Heavy 3/7; 26 Feb Taunton Chase 21.7f Good To Soft PU/7
    DATA for: Trainer 29% wins (2/7), last 14 days; Carries 6 lb less than average
    DATA against: Returns from a 281-day break; Pulled up in 1 of its last 3 jumps runs
- Bredon Hill Dart (hrs_38499293) | 7yo G | 158lb | OR 87 | draw 0 | jockey Megan Bevan | trainer Susan Gardner (14d 0/2) | headgear p | last run 234 days | form 143PP- | MARKET 8.0% | 09:00 median 11.00 | Matchbook 12.00
    comment: Bredon Hill Dart has run over today's trip and was a winner five starts back, then a fourth four starts back and a third three starts back, so there's a solid base to work from at 158 lb off 87. The risk is two pulled-up runs since and 234 days off.
    DATA: model 20.6% | style Held up (led 4% of runs) | runs in data 7 | last 3: 17 Mar Exeter Hurdle 23.1f Good To Soft 3/17; 26 Mar Chepstow Hurdle 23.6f Good To Soft PU/15; 14 Apr Newton Abbot Hurdle 21.6f Good PU/9
    DATA against: Returns from a 234-day break; Pulled up in 2 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Hillsin (hrs_27565944) | 8yo G | 162lb | OR 91 | draw 0 | jockey James Turner | trainer Alan Jones (14d 0/2) | headgear - | last run 104 days | form 0P-P79 | MARKET 5.9% | 09:00 median 15.00 | Matchbook 17.00
    comment: Carrying 162 lb after 104 days off is the one reservation.
    DATA: model 9.7% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 6 May Fontwell Hurdle 21.7f Good PU/9; 4 Jun Uttoxeter Hurdle 19.9f Good 7/7; 22 Aug Newton Abbot Hurdle 18.5f Good To Firm 9/10
    DATA for: Official rating 91, 8 lb above field average
    DATA against: Poor recent finishing positions; Carries 7 lb more than average; Returns from a 104-day break; Pulled up in 2 of its last 4 jumps runs
- Always Force It (hrs_33975270) | 7yo G | 142lb | OR 69 | draw 0 | jockey Luke Scott | trainer Harriet Brown (14d 0/0) | headgear h | last run 19 days | form 7325/6 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 80.00
    comment: The risk is a sixth and a fifth in his last two outings, while he remains winless.
    DATA: model 5.3% | style Unknown | runs in data 1 | last 3: 15 Nov Fontwell Hurdle 21.5f Soft 6/8
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 69, 14 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 12:50 Exeter | race_id rac_32306497990 | weatherbysshop.co.uk British Stallion Studs EBF 'National Hunt' Novices' Hurdle Race (Qualifier) (GBB Race)
Hurdle | Class 4 | 2m0f161y | going Good | Turf | 15 runners | rating band - | age 4-6yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Running Happy (hrs_63323568) | 4yo G | 154lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Seamus Mullins (14d 1/5) | headgear - | last run 40 days | form 1-23 | MARKET 42.3% | 09:00 median 1.91 | Matchbook 2.18
    DATA: model 14.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 4 Apr Huntingdon NH Flat 15.8f Good 1/8; 9 May Haydock NH Flat 15.7f Good To Soft 2/9; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 3/11 fig 107
    DATA for: Trainer 20% wins (1/5), last 14 days; Good recent finishing positions
- Baddy Wood (hrs_17395063994) | 4yo G | 154lb | OR - | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 2/13) | headgear - | last run 28 days | form 3 | MARKET 20.5% | 09:00 median 3.75 | Matchbook 4.70
    DATA: model 6.2% | style Unknown | runs in data 1 | last 3: 6 Nov Fontwell Hurdle 17.5f Good 3/10 fig 104
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Valiant Soldier (hrs_60250120) | 5yo G | 154lb | OR 113 | draw 0 | jockey Harry Cobden | trainer Joe Tizzard (14d 5/25) | headgear - | last run 16 days | form 554-33 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 5.70
    DATA: model 19.9% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 26 Mar Chepstow NH Flat 16.1f Good To Soft 4/10; 29 Oct Ffos Las Hurdle 16f Heavy 3/9 fig 111; 18 Nov Ffos Las Hurdle 20f Good To Soft 3/12 fig 108
    DATA for: Best recent form figure 111, 5 lb above field average; Trainer 20% wins (5/25), last 14 days; Good recent finishing positions
- Wild Wescht (hrs_17395223573) | 6yo G | 154lb | OR - | draw 0 | jockey Freddie Gingell | trainer Joe Tizzard (14d 5/25) | headgear - | last run 24 days | form 44/2 | MARKET 6.4% | 09:00 median 11.00 | Matchbook 17.00
    DATA: model 4.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 10 Nov Lingfield Hurdle 19.5f Good 2/5 fig 105
    DATA for: Trainer 20% wins (5/25), last 14 days; Last-run finishing speed +6.1% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Guste's Dance (hrs_58843995) | 4yo F | 147lb | OR - | draw 0 | jockey Harry Reed | trainer Chester Williams (14d 0/2) | headgear - | last run 244 days | form 33- | MARKET 3.8% | 09:00 median 19.00 | Matchbook 27.00
    DATA: model 12.5% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 25 Feb Wincanton NH Flat 15.2f Good To Soft 3/14; 4 Apr Newton Abbot NH Flat 16.8f Good 3/12
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 244-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Rosie's Honour (hrs_63171626) | 5yo M | 147lb | OR - | draw 0 | jockey Jack Stenhouse(7) | trainer Philip Hobbs & Johnson White (14d 2/13) | headgear - | last run 29 days | form 3-7 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 42.00
    DATA: model 3.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 1 Apr Southwell NH Flat 15.8f Good 3/10; 5 Nov Newbury Hurdle 16.5f Good To Soft 7/10
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Unflappable (hrs_64590498) | 4yo F | 147lb | OR - | draw 0 | jockey David Noonan | trainer Ben Clarke (14d 0/1) | headgear - | last run 20 days | form 3328 | MARKET 1.7% | 09:00 median 29.00 | Matchbook 130.00
    DATA: model 9.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 12 Jun Newton Abbot NH Flat 16.8f Good 3/6; 13 Oct Hereford NH Flat 16.2f Good To Firm 2/4; 14 Nov Windsor Hurdle 16f Good 8/14
    DATA for: Good recent finishing positions
- Moonrise Monarch (hrs_17394933619) | 4yo G | 154lb | OR - | draw 0 | jockey Dylan Johnston | trainer Philip Hobbs & Johnson White (14d 2/13) | headgear - | last run 30 days | form 6 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    DATA: model 5.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 16f Good To Soft 6/13
    DATA against: Last-run finishing speed -3.3% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Sienna Earth (hrs_48259162) | 6yo M | 147lb | OR - | draw 0 | jockey Ben Godfrey | trainer Anthony Honeyball (14d 3/20) | headgear - | last run 19 days | form U4/P | MARKET 1.1% | 09:00 median 51.00 | Matchbook 230.00
    DATA: model 2.3% | style Unknown | runs in data 1 | last 3: 15 Nov Fontwell Hurdle 17.5f Soft PU/13
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Posh Dude (hrs_17394595687) | 6yo G | 154lb | OR - | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 3/20) | headgear - | last run 36 days | form U12F/P | MARKET 1.1% | 09:00 median 51.00 | Matchbook 170.00
    DATA: model 3.4% | style Unknown | runs in data 1 | last 3: 29 Oct Stratford Hurdle 16.5f Good To Soft PU/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Saint Canary Rock (hrs_63323603) | 4yo F | 147lb | OR - | draw 0 | jockey Rex Dingle | trainer Jeremy Scott (14d 0/6) | headgear - | last run 19 days | form 5-6U | MARKET 1.0% | 09:00 median 67.00 | Matchbook 240.00
    DATA: model 3.9% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 4 Apr Newton Abbot NH Flat 16.8f Good 5/12; 10 Oct Chepstow NH Flat 16.1f Good To Soft 6/8; 15 Nov Fontwell Hurdle 17.5f Soft UR/13
    DATA against: Fell or unseated in 1 of its last 1 jumps runs
- Clonagoose (hrs_17394732320) | 5yo G | 154lb | OR - | draw 0 | jockey Bryan Carver | trainer Dean Summersby (14d 0/0) | headgear - | last run 14 days | form -11170 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 180.00
    DATA: model 4.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 1 Nov Worcester Hurdle 16f Good To Soft 7/16 fig 102; 20 Nov Chepstow Hurdle 16f Soft 11/14
    DATA against: Last-run finishing speed -8.1% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Don de La Frontera (hrs_62393940) | 5yo G | 154lb | OR - | draw 0 | jockey Miss Lily Jones(7) | trainer Neil King (14d 0/5) | headgear h | last run 8 days | form 78-798 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 260.00
    DATA: model 2.1% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 5 Jul Market Rasen NH Flat 16.6f Good 7/11; 24 Jul Uttoxeter Hurdle 15.8f Good 9/13; 26 Nov Lingfield Hurdle 16f Good 8/8
    DATA against: Last-run finishing speed -7.5% vs that field (faded); Poor recent finishing positions
- Finisk Wings (hrs_17393890619) | 6yo G | 154lb | OR - | draw 0 | jockey Ben Poste | trainer Jimmy Frost (14d 0/0) | headgear - | last run 635 days | form FPF/ | MARKET 0.6% | 09:00 median 101.00 | Matchbook 320.00
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 635-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Back To Bratton (hrs_17395674149) | 4yo G | 154lb | OR - | draw 0 | jockey Harry Kimber | trainer Dean Summersby (14d 0/0) | headgear t (1st time) | last run 14 days | form P3-P | MARKET 0.3% | 09:00 median 201.00 | Matchbook 510.00
    DATA: model 2.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 20 Nov Chepstow Hurdle 19.5f Soft PU/12
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 1:20 Exeter | race_id rac_32306499927 | Weatherbys nhstallions.co.uk 'Chasing Excellence' Beginners' Steeple Chase (GBB Race)
Chase | Class 3 | 2m1f109y | going Good | Turf | 3 runners | rating band - | age 4yo+
DATA pace: Lone leader - Fountains Blenhein is the only habitual front-runner and may be allowed an easy lead.
- Top Jimmy (hrs_47033098) | 6yo G | 159lb | OR 124 | draw 0 | jockey Jamie Brace(5) | trainer Nigel & Willy Twiston-Davies (14d 3/24) | headgear - | wind surgery | last run 27 days | form 32F0-3 | MARKET 44.1% | 09:00 median 2.10 | Matchbook 2.24
    comment: Top Jimmy comes here fresh from a third last time out, and with a second and another third in his last five he has been placed three times in that spell.
    DATA: model 27.5% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 7 Mar Sandown Hurdle 16f Soft F/18; 10 Apr Aintree Hurdle 20f Good To Soft 10/22; 7 Nov Uttoxeter Chase 16f Good 3/4 fig 118
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs
- Fountains Blenhein (hrs_48258917) | 7yo G | 159lb | OR 128 | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 3/20) | headgear - | last run 229 days | form 1P225- | MARKET 32.5% | 09:00 median 2.88 | Matchbook 3.00
    comment: Fountains Blenhein arrives with a second three starts back and another second two starts back, plus a win five starts back, and he has run over today's trip and going before. The main risk is a 229-day absence, with 159 lb to carry as well.
    DATA: model 48.7% | style Leader (led 43% of runs) | runs in data 5 | last 3: 26 Feb Taunton Hurdle 19f Good To Soft 2/7; 23 Mar Kempton Hurdle 21f Good 2/5; 19 Apr Plumpton Hurdle 25f Good 5/10
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Returns from a 229-day break; Pulled up in 1 of its last 5 jumps runs; First run over fences in our data
- Star Walking (hrs_34859685) | 7yo M | 152lb | OR 124 | draw 0 | jockey Jonathan Burke | trainer Harry Fry (14d 1/10) | headgear t | wind surgery | last run 224 days | form /21P2- | MARKET 23.5% | 09:00 median 3.75 | Matchbook 4.40
    comment: Star Walking arrives off a second last time out, with a win three starts back and another second four runs ago, and she has run on today's going before. The risk is a 224-day absence, and 152 lb is a stiff burden.
    DATA: model 23.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Mar Kelso Hurdle 24.5f Good To Soft PU/9; 24 Apr Chepstow Hurdle 23.6f Good 2/4
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly)
    DATA against: Returns from a 224-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over fences in our data

## 1:50 Exeter | race_id rac_32306501864 | Weatherbys Racing Bank Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m3f48y | going Good | Turf | 3 runners | rating band 0-135 | age 4yo+
DATA pace: Even - Two likely leaders (Time To Bite, Gyenyame). A fair, even gallop is most likely.
- Aguellid (hrs_45314556) | 5yo G | 162lb | OR 124 | draw 0 | jockey Harry Cobden | trainer Philip Hobbs & Johnson White (14d 2/13) | headgear h | last run 219 days | form 32212- | MARKET 49.8% | 09:00 median 1.83 | Matchbook 2.02
    comment: The main risk is a 219-day layoff, plus 162 lb on his back.
    DATA: model 58.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 29 Jan Wincanton Hurdle 15.2f Heavy 2/17; 25 Feb Wincanton Hurdle 15.2f Good To Soft 1/18; 29 Apr Punchestown Hurdle 19.3f Yielding 2/24
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 219-day break; First run over fences in our data
- Gyenyame (hrs_22641969) | 8yo G | 157lb | OR 119 | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 5/25) | headgear b | last run 51 days | form 2422-2 | MARKET 31.6% | 09:00 median 3.00 | Matchbook 3.10
    comment: The main risk is a 51-day layoff, plus 157 lb on his back and a bid to end a winless run.
    DATA: model 25.4% | style Leader (led 57% of runs) | runs in data 3 | last 3: 5 Mar Wincanton Chase 25.1f Good To Soft 2/8; 24 Mar Taunton Chase 23f Good 2/6; 14 Oct Ffos Las Chase 24f Soft 2/6 fig 119
    DATA for: Trainer 20% wins (5/25), last 14 days; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- Time To Bite (hrs_18572358) | 11yo G | 159lb | OR 121 | draw 0 | jockey Bryan Carver | trainer Chris Honour (14d 0/3) | headgear b | last run 21 days | form 302235 | MARKET 18.6% | 09:00 median 5.00 | Matchbook 5.30
    comment: Time To Bite arrives fresh from a 21-day break with a consistent profile, having finished third two starts back and second three and four runs ago, and he has run over today's trip and going before. A fifth last time out is the one blemish, while 159 lb is a hefty burden.
    DATA: model 16.0% | style Leader (led 63% of runs) | runs in data 9 | last 3: 5 Sep Stratford Hurdle 22f Good 2/8; 11 Oct Chepstow Hurdle 23.6f Good To Soft 3/10; 13 Nov Cheltenham Chase 20f Good 5/8 fig 114
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Last-run finishing speed -3.0% vs that field (faded)

## 2:26 Exeter | race_id rac_32306503801 | Weatherbys & Birdie Calendars Handicap Hurdle Race
Hurdle | Class 5 | 2m2f111y | going Good | Turf | 10 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- The Padster (hrs_43385377) | 5yo G | 157lb | OR 82 | draw 0 | jockey Dylan Johnston | trainer Joe Tickle (14d 1/9) | headgear tp | last run 8 days | form 4-24P3 | MARKET 19.6% | 09:00 median 4.33 | Matchbook 4.80 | CHECK (skip line 4.11)
    comment: The Padster arrives fit after a third last time out just eight days ago, and he has run over today's trip and going, but he is winless in his last five and was pulled up two starts back.
    DATA: model 12.1% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 22 Jul Worcester Hurdle 20f Good 4/13; 4 Nov Chepstow Hurdle 19.5f Good To Soft PU/16; 26 Nov Taunton Hurdle 19f Good To Firm 3/10 fig 81
    DATA for: Best recent form figure 81, 5 lb above field average
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Action Replay (hrs_17391919349) | 4yo G | 155lb | OR 80 | draw 0 | jockey Harry Cobden | trainer Charlie Longsdon (14d 4/12) | headgear p (1st time) | last run 17 days | form -P5808 | MARKET 16.6% | 09:00 median 5.00 | Matchbook 5.80
    comment: Action Replay is hard to fancy, having finished eighth last time out and without a win in his last five starts, with a pulled up five starts back the low point.
    DATA: model 1.9% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 7 Oct Worcester Hurdle 16f Good 8/12; 25 Oct Market Rasen Hurdle 16.5f Good To Soft 11/11; 17 Nov Carlisle Hurdle 17f Soft 8/10 fig 66
    DATA for: Trainer 33% wins (4/12), last 14 days; First-time headgear
    DATA against: Best recent form figure 66, 10 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Morissette (hrs_45445372) | 6yo M | 168lb | OR 93 | draw 0 | jockey Bryan Carver | trainer Dean Summersby (14d 0/0) | headgear - | last run 20 days | form 3-4662 | MARKET 16.0% | 09:00 median 5.00 | Matchbook 6.20
    comment: Morissette ran a solid second last time out and returns after 20 days, though she is yet to win in her last five starts and a pair of sixths before that temper enthusiasm.
    DATA: model 5.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 6/10; 15 Oct Fontwell Hurdle 17.5f Good To Soft 6/6; 14 Nov Windsor Hurdle 20f Good 2/11 fig 94
    DATA for: Best recent form figure 94, 18 lb above field average; Official rating 93, 9 lb above field average
    DATA against: Carries 9 lb more than average
- Saccary (hrs_30725520) | 7yo G | 164lb | OR 89 | draw 0 | jockey David Noonan | trainer David Pipe (14d 1/23) | headgear - | last run 196 days | form 722-21 | MARKET 13.2% | 09:00 median 5.50 | Matchbook 8.40
    comment: Saccary won last time out and was second in each of the three runs before that, with experience of today's going, but a 196-day break, a yard going 1/23 lately and 164 lb on an official 89 temper the enthusiasm.
    DATA: model 31.4% | style Held up (led 8% of runs) | runs in data 4 | last 3: 28 Mar Uttoxeter Hurdle 15.8f Good To Soft 2/8; 2 May Uttoxeter Hurdle 15.8f Good 2/16; 22 May Worcester Hurdle 16f Good 1/6
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 196-day break; Race comments mention jumping mistakes in 2 of its last 4 runs; Pace: steady gallop likely, hard to come from off the pace
- Tracking Treasure (hrs_45855376) | 6yo G | 168lb | OR 93 | draw 0 | jockey Harry Reed | trainer Matt Sheppard (14d 0/1) | headgear t | last run 375 days | form /5641- | MARKET 8.4% | 09:00 median 10.00 | Matchbook 11.50
    comment: The main risk is a 375-day absence, plus 168 lb on his back.
    DATA: model 7.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 93, 9 lb above field average
    DATA against: Carries 9 lb more than average; Returns from a 375-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Border Gem (hrs_47475190) | 6yo M | 162lb | OR 87 | draw 0 | jockey Rex Dingle | trainer Jeremy Scott (14d 0/6) | headgear b (1st time) | last run 20 days | form 25-548 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 12.00
    comment: The risk is a last-time-out eighth and a weight of 162 lb, with her recent form still without a win.
    DATA: model 11.4% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 12 May Hereford Hurdle 25.5f Good To Firm 5/5; 21 Oct Fontwell Hurdle 19f Soft 4/6 fig 81; 14 Nov Windsor Hurdle 20f Good 8/11 fig 82
    DATA for: Best recent form figure 82, 6 lb above field average; First-time headgear
- Warfleet (hrs_42326648) | 6yo G | 158lb | OR 83 | draw 0 | jockey Benjamin Macey(5) | trainer Jimmy Frost (14d 0/0) | headgear h | last run 77 days | form 96-319 | MARKET 6.7% | 09:00 median 13.00 | Matchbook 14.00
    comment: The risk is a ninth last time out and 77 days off, with 158 lb to carry.
    DATA: model 12.8% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 3 Jun Newton Abbot Hurdle 16.8f Good To Soft 3/12; 23 Jun Newton Abbot Hurdle 18.5f Good 1/10; 18 Sep Newton Abbot Hurdle 16.8f Good 9/11
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Prince Rhinegold (hrs_29691557) | 8yo G | 148lb | OR 73 | draw 0 | jockey Sean Houlihan | trainer Linda Blackford (14d 0/1) | headgear p | last run 31 days | form 294-5R | MARKET 5.5% | 09:00 median 15.00 | Matchbook 17.50
    comment: Refused last time out, which is the obvious worry, and he's winless in his last five with a ninth four starts back not helping, though a second five runs ago shows some ability.
    DATA: model 7.3% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 12 Apr Wincanton Hurdle 15.2f Good 4/8; 5 May Ffos Las Hurdle 15.8f Good 5/12; 3 Nov Warwick Hurdle 16f Good RO/11
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 73, 11 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Forest Hills (hrs_37027144) | 5yo G | 148lb | OR 73 | draw 0 | jockey Jack Stenhouse(7) | trainer Carroll Gray (14d 0/3) | headgear tp (1st time) | last run 8 days | form 765-07 | MARKET 3.3% | 09:00 median 26.00 | Matchbook 29.00
    comment: Forest Hills is winless in his last five, finishing seventh last time out, and a fifth three starts back is his best finish in that spell, so he is hard to fancy.
    DATA: model 1.7% | style Held up (led 4% of runs) | runs in data 8 | last 3: 8 Oct Bath Flat 17.1f Good UR/12; 4 Nov Chepstow Hurdle 19.5f Good To Soft 12/14; 26 Nov Taunton Hurdle 19f Good To Firm 7/10 fig 57
    DATA for: Carries 11 lb less than average; First-time headgear
    DATA against: Best recent form figure 57, 19 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Official rating 73, 11 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Kates Choice (hrs_41346550) | 6yo M | 165lb | OR 90 | draw 0 | jockey Ben Poste | trainer Nikki Evans (14d 0/4) | headgear t | last run 36 days | form -F139P | MARKET 2.5% | 09:00 median 34.00 | Matchbook 40.00
    comment: Kates Choice has run over today's trip and going before, and she showed her best with a win four starts back and a third three starts back. She's had 36 days to recover from a pulled-up last time, and her 89 rating keeps her firmly in the mix despite 165 lb.
    DATA: model 9.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 10 Jun Fontwell Hurdle 19.1f Good 3/10; 11 Oct Chepstow Hurdle 19.5f Good To Soft 9/13; 29 Oct Ffos Las Hurdle 16f Heavy PU/7
    DATA for: Official rating 90, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 3:01 Exeter | race_id rac_32306505738 | EXE containers.com Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 3m6f153y | going Good | Turf | 6 runners | rating band 0-110 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Dwight K Schrute, Enjoy d'Allen, Safe Destination). A contested lead should set things up for horses coming from behind.
- Safe Destination (hrs_28824544) | 8yo G | 164lb | OR 106 | draw 0 | jockey Jamie Brace(5) | trainer Nigel & Willy Twiston-Davies (14d 3/24) | headgear p | last run 20 days | form 6PP-32 | MARKET 21.9% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    comment: Safe Destination comes here in good heart, a second last time out and a third two starts back, with just 20 days since his last run and experience of today's going. The risk is two pulled-up efforts before that, plus 164 lb on his back, and he is yet to win in his last five.
    DATA: model 17.3% | style Leader (led 29% of runs) | runs in data 3 | last 3: 5 Mar Haydock Chase 28.4f Good To Soft PU/5; 16 Oct Uttoxeter Chase 24f Good 3/8 fig 107; 14 Nov Wetherby Chase 24f Good 2/4 fig 102
    DATA for: Best recent form figure 107, 13 lb above field average; Official rating 106, 7 lb above field average
    DATA against: Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs; Pace: likely to be taken on for the lead
- Carrigmoorna Rowan (hrs_28824621) | 9yo G | 153lb | OR 95 | draw 0 | jockey Benjamin Macey(5) | trainer Samuel Drinkwater (14d 0/3) | headgear - | last run 13 days | form 52-246 | MARKET 21.7% | 09:00 median 4.00 | Matchbook 4.50
    comment: Carrigmoorna Rowan arrives fresh from a run just 13 days ago and has twice finished second in his last five, a second three starts back and another four starts back, while he has run on today's going before.
    DATA: model 16.2% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 6 Oct Huntingdon Chase 23.6f Good 2/5; 21 Oct Fontwell Chase 26f Soft 4/8; 21 Nov Huntingdon Hurdle 25f Good 6/11 fig 88
    DATA against: Best recent form figure 88, 6 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Daring Plan (hrs_29621977) | 8yo G | 150lb | OR 92 | draw 0 | jockey Lucy Gardner | trainer Susan Gardner (14d 0/2) | headgear p | last run 18 days | form -U1121 | MARKET 17.9% | 09:00 median 5.00 | Matchbook 5.40
    comment: Winner last time out, with a second and two further wins in his last five starts, and he has run on today's going, so the form is hard to knock.
    DATA: model 29.6% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 17 Oct Newton Abbot Chase 26f Good 1/5 fig 83; 21 Oct Fontwell Chase 26f Soft 2/8; 16 Nov Plumpton Chase 25.5f Good 1/5 fig 86
    DATA for: Last-run finishing speed +5.5% vs that field (finished strongly); Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 86, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 92, 7 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Dwight K Schrute (hrs_34456849) | 7yo G | 168lb | OR 110 | draw 0 | jockey Isabelle Ryder(5) | trainer Jamie Snowden (14d 6/20) | headgear p | last run 37 days | form 3225-5 | MARKET 17.9% | 09:00 median 5.00 | Matchbook 5.40
    comment: Dwight K Schrute has finished in the first three in three of his last five starts, including a second three and four starts back, and he has run over today's going before, while the yard is in form at 6/20 in the last 14 days. The risk is that he is yet to win in that spell, with two fifths latest and 168 lb to carry.
    DATA: model 18.2% | style Prominent (led 54% of runs) | runs in data 5 | last 3: 18 Mar Hereford Hurdle 25.5f Good 2/7; 18 Apr Bangor-on-Dee Hurdle 23.1f Good 5/9; 28 Oct Newton Abbot Chase 21f Good To Soft 5/6 fig 106
    DATA for: Best recent form figure 106, 12 lb above field average; Official rating 110, 11 lb above field average; Trainer 30% wins (6/20), last 14 days
    DATA against: Carries 10 lb more than average
- Valirann Gold (hrs_23643305) | 9yo G | 142lb | OR 79 | draw 0 | jockey Ben Godfrey | trainer Harriet Brown (14d 0/0) | headgear t | last run 19 days | form 42-554 | MARKET 12.8% | 09:00 median 7.00 | Matchbook 7.80
    comment: Winless in his last five, Valirann Gold has finished fourth last time out and a fifth two starts back, which makes him hard to fancy, though a second four starts back shows some ability.
    DATA: model 7.9% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 6 May Fontwell Chase 26f Good 5/11; 12 Oct Worcester Chase 23f Good 5/9; 15 Nov Fontwell Chase 21.5f Soft 4/9 fig 69
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 69, 25 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Official rating 79, 20 lb below field average
- Enjoy d'Allen (hrs_17371039) | 12yo G | 168lb | OR 110 | draw 0 | jockey Miss Lily Jones(7) | trainer Neil King (14d 0/5) | headgear p | last run 29 days | form 72-634 | MARKET 7.8% | 09:00 median 11.00 | Matchbook 13.00
    comment: Enjoy d'Allen arrives fairly fresh after 29 days, having been third two starts back and second four starts back, and he has run on today's going before.
    DATA: model 10.9% | style Leader (led 63% of runs) | runs in data 9 | last 3: 4 May Fakenham Chase 29.1f Good 6/10; 28 Oct Newton Abbot Chase 21f Good To Soft 3/6 fig 110; 5 Nov Plumpton Chase 25.5f Good 4/4 fig 101
    DATA for: Best recent form figure 110, 16 lb above field average; Official rating 110, 11 lb above field average
    DATA against: Last-run finishing speed -5.0% vs that field (faded); Carries 10 lb more than average; Aged 12, older than most of this field; Pace: likely to be taken on for the lead

## 3:36 Exeter | race_id rac_32306507675 | Thanks For Everything Dr Tim Tilsley Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m0f161y | going Good | Turf | 9 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 3 of 9 runners.
- Noble Viking (hrs_17393903135) | 4yo G | 156lb | OR - | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 2/13) | headgear - | last run 29 days | form 2 | MARKET 50.0% | 09:00 median 1.73 | Matchbook 1.84
    comment: Noble Viking was a second last time out, and that comes only 29 days ago, so he arrives fresh and fit.
    DATA: model 23.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newbury NH Flat 16.5f Good To Soft 2/11 fig 113
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Midnight Voyage (hrs_17395630343) | 4yo F | 149lb | OR - | draw 0 | jockey Harry Cobden | trainer Emma Lavelle (14d 4/17) | headgear - | last run - days | form - | MARKET 11.8% | 09:00 median 6.50 | Matchbook 9.00
    comment: Midnight Voyage is unexposed on debut with no recorded form to go on, so she's very much an unknown quantity, and she's yet to win. Carrying 149 lb, she's open to plenty of improvement as she begins her career.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 24% wins (4/17), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Ashford Breeze (hrs_17394109649) | 4yo G | 156lb | OR - | draw 0 | jockey Freddie Gingell | trainer Joe Tizzard (14d 5/25) | headgear - | last run 43 days | form 4 | MARKET 10.2% | 09:00 median 8.00 | Matchbook 9.40
    comment: The one concern is a 43-day break, with 156 lb on his back and yet to win in his last start.
    DATA: model 12.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Oct Ffos Las NH Flat 16f Soft 4/6 fig 100
    DATA for: Trainer 20% wins (5/25), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Tayant Blue (hrs_17395110929) | 4yo G | 156lb | OR - | draw 0 | jockey Jack Stenhouse(7) | trainer Ben Clarke (14d 0/1) | headgear - | last run 194 days | form 2-2 | MARKET 9.4% | 09:00 median 9.00 | Matchbook 10.50
    comment: Tayant Blue is unexposed and open to improvement, with a second last time out and another second two starts back, though he is yet to win in those runs. He returns after 194 days off and carries 156 lb.
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 194-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Wayward Jack (hrs_17396450141) | 4yo G | 156lb | OR - | draw 0 | jockey Rex Dingle | trainer Jeremy Scott (14d 0/6) | headgear - | last run - days | form - | MARKET 6.6% | 09:00 median 12.00 | Matchbook 15.50
    comment: Wayward Jack is unexposed on debut with no form to go on, so he's an unknown quantity who is open to improvement. He carries 156 lb.
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Buck N A Quarter (hrs_17396443883) | 4yo G | 156lb | OR - | draw 0 | jockey Jonathan Burke | trainer Ian Chanin (14d 0/4) | headgear - | last run 292 days | form 4- | MARKET 5.5% | 09:00 median 16.00 | Matchbook 17.00
    comment: Lightly raced and unexposed, he was fourth on his only recent start, though that came 292 days ago, so fitness is a question. He carries 156 lb and remains winless in recent form, with scope to improve.
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 292-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Iced Spirit (hrs_17393411882) | 4yo F | 149lb | OR - | draw 0 | jockey Taylor Fisher | trainer Charlie Pike (14d 0/10) | headgear - | last run - days | form - | MARKET 2.7% | 09:00 median 29.00 | Matchbook 44.00
    comment: Unraced and with no form to go on, Iced Spirit is a blank page on her debut, so she's wholly unexposed and open to improvement.
    DATA: model 9.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Magna Moon (hrs_17396448055) | 4yo G | 156lb | OR - | draw 0 | jockey David Noonan | trainer Nigel Hawke (14d 1/8) | headgear - | last run - days | form - | MARKET 2.3% | 09:00 median 34.00 | Matchbook 60.00
    comment: Unexposed debutant with no form to go on, so Magna Moon is open to any amount of improvement, and the gelding shoulders 156 lb on his first appearance.
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Yellow N Red (hrs_17394955522) | 4yo G | 156lb | OR - | draw 0 | jockey Harry Reed | trainer Michael Blake (14d 0/1) | headgear - | last run 30 days | form 0 | MARKET 1.5% | 09:00 median 34.00 | Matchbook 170.00
    comment: Yellow N Red is lightly raced and unexposed, with just one recent run to go on, when he was unplaced 30 days ago, so he remains open to improvement. He is yet to win in that limited form and carries 156 lb.
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow NH Flat 16f Good To Soft 12/13
    DATA against: Last-run finishing speed -19.7% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
