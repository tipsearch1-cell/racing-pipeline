# Card review packet: Chepstow, 2026-12-05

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
{"meeting": "chepstow", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:31 Chepstow | race_id rac_32306682005 | Coral 'Daily Rewards Shaker' Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m7f131y | going Good | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Genietoile (hrs_28903686) | 8yo G | 161lb | OR 115 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/14) | headgear - | wind surgery | last run 27 days | form 3F2F-1 | MARKET 23.3% | 09:00 median 3.50 | Matchbook 4.20 | CHECK (skip line 3.32)
    DATA: model 34.9% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 27 Jan Chepstow Chase 23.6f Soft 2/16; 16 Mar Ffos Las Chase 23.8f Soft F/8; 8 Nov Ffos Las Hurdle 20f Soft 1/9 fig 107
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Race comments mention jumping mistakes in 3 of its last 3 runs; Fell or unseated in 1 of its last 3 jumps runs; Aged 8, older than most of this field
- Double Ten (hrs_17394923189) | 5yo G | 154lb | OR - | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 4/13) | headgear h | last run 31 days | form R31-4 | MARKET 20.9% | 09:00 median 4.00 | Matchbook 4.60
    DATA: model 9.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft 4/14 fig 105
    DATA for: Trainer 31% wins (4/13), last 14 days; Last-run finishing speed +6.1% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Justalargewhisky (hrs_46634777) | 6yo G | 154lb | OR - | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 0/4) | headgear - | last run 37 days | form 3-3 | MARKET 18.8% | 09:00 median 4.50 | Matchbook 5.00
    DATA: model 13.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 27 Jan Chepstow NH Flat 16.1f Soft 3/10; 29 Oct Ffos Las Hurdle 20f Heavy 3/11 fig 109
    DATA for: Best recent form figure 109, 5 lb above field average; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Not So Woolly (hrs_40859462) | 7yo G | 154lb | OR 113 | draw 0 | jockey Lorcan Williams | trainer Joe Tizzard (14d 4/25) | headgear - | last run 377 days | form 325/3- | MARKET 14.0% | 09:00 median 6.00 | Matchbook 7.00
    DATA: model 14.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 377-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Exciting Ride (hrs_17395016016) | 5yo G | 154lb | OR - | draw 0 | jockey Freddie Gingell | trainer Paul Nicholls (14d 6/29) | headgear - | last run 15 days | form F42-5 | MARKET 13.2% | 09:00 median 6.00 | Matchbook 7.60
    DATA: model 4.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Nov Chepstow Hurdle 19.5f Soft 5/12 fig 100
    DATA for: Trainer 21% wins (6/29), last 14 days
    DATA against: Best recent form figure 100, 4 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Docket Man (hrs_17394922146) | 5yo G | 154lb | OR - | draw 0 | jockey Rex Dingle | trainer Kayley Woollacott (14d 1/7) | headgear - | last run 31 days | form 221-5 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 20.00
    DATA: model 8.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft 5/14 fig 99
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly)
    DATA against: Best recent form figure 99, 5 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Bedtime Bob (hrs_17396523151) | 5yo G | 154lb | OR - | draw 0 | jockey Shane Fenelon(5) | trainer Mickey Bowen (14d 1/11) | headgear - | last run 56 days | form 2P-1 | MARKET 3.3% | 09:00 median 26.00 | Matchbook 32.00
    DATA: model 7.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Boum Town Rosy (hrs_61750143) | 5yo M | 147lb | OR - | draw 0 | jockey Shane Quinlan(3) | trainer Venetia Williams (14d 2/19) | headgear - | last run 266 days | form 57- | MARKET 1.1% | 09:00 median 67.00 | Matchbook 120.00
    DATA: model 3.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Feb Chepstow NH Flat 16.1f Soft 5/8; 14 Mar Uttoxeter NH Flat 15.8f Soft 7/12
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Returns from a 266-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Miss Roc On Sal (hrs_61455716) | 4yo F | 146lb | OR - | draw 0 | jockey Ben Poste | trainer Tom Symonds (14d 0/6) | headgear - | last run 247 days | form 86- | MARKET 0.5% | 09:00 median 151.00 | Matchbook 240.00
    DATA: model 4.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 14 Feb Ascot NH Flat 15.7f Good To Soft 8/9; 2 Apr Chepstow NH Flat 16.1f Good To Soft 6/11
    DATA against: Returns from a 247-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace

## 12:06 Chepstow | race_id rac_32306683942 | DAGEM Power Novices' Limited Handicap Steeple Chase (For The See More Business Trophy) (GBB Race)
Chase | Class 3 | 2m7f136y | going Good To Soft | Turf | 8 runners | rating band 0-130 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Boultydoolin, Step Ahead, Sunshine Diamond). A contested lead should set things up for horses coming from behind.
- Diamond Ri (hrs_34789741) | 7yo G | 160lb | OR 126 | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 4/25) | headgear t | last run 44 days | form P0P9-1 | MARKET 24.4% | 09:00 median 3.50 | Matchbook 3.95 | CHECK (skip line 3.32)
    comment: The main risk is consistency, as his three runs before that win were a ninth, a pulled up and an unplaced effort.
    DATA: model 11.2% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 15 Jan Wincanton Hurdle 24.7f Heavy PU/10; 6 Mar Exeter Hurdle 16.7f Good To Soft 9/10; 22 Oct Ffos Las Chase 24f Soft 1/7 fig 119
    DATA for: Last-run finishing speed +7.7% vs that field (finished strongly); Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 3 jumps runs
- Boultydoolin (hrs_52055535) | 6yo G | 159lb | OR 125 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/14) | headgear - | last run 44 days | form /121-6 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 6.00
    comment: Boultydoolin was only sixth last time out after a win two starts back and a second three starts back, and a 44-day break plus 159 lb leaves him hard to fancy.
    DATA: model 17.6% | style Leader (led 38% of runs) | runs in data 3 | last 3: 17 Feb Newbury Hurdle 20.5f Soft 2/6; 15 Mar Chepstow Hurdle 23.6f Soft 1/7; 22 Oct Ffos Las Chase 24f Soft 6/7
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -4.8% vs that field (faded); Pace: likely to be taken on for the lead
- Below The Radar (hrs_34153413) | 8yo G | 158lb | OR 124 | draw 0 | jockey Freddie Gingell | trainer Paul Nicholls (14d 6/29) | headgear - | last run 29 days | form 2333-2 | MARKET 15.8% | 09:00 median 5.50 | Matchbook 6.00
    comment: Below The Radar is consistently in the frame, finishing second last time out and third two and three starts back, and he has run over today's trip. Fresh enough after 29 days, he is yet to win in his last five, which is the main risk off 158 lb.
    DATA: model 15.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 14 Mar Uttoxeter Hurdle 19.9f Soft 3/14; 15 Apr Haydock Hurdle 21.2f Good 3/11; 6 Nov Aintree Chase 25f Good To Soft 2/5 fig 120
    DATA for: Trainer 21% wins (6/29), last 14 days; Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions
- Step Ahead (hrs_41229748) | 6yo G | 155lb | OR 121 | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 4/13) | headgear t | last run 22 days | form 153-76 | MARKET 15.8% | 09:00 median 5.50 | Matchbook 6.00
    comment: Step Ahead won five starts back and was third three starts back, but he has slipped to a seventh and a sixth in his last two, which holds him back.
    DATA: model 11.3% | style Leader (led 38% of runs) | runs in data 5 | last 3: 23 Mar Kempton Hurdle 21f Good 3/5; 9 Oct Chepstow Hurdle 19.5f Good To Soft 7/15; 13 Nov Cheltenham Hurdle 21f Good 6/18 fig 120
    DATA for: Trainer 31% wins (4/13), last 14 days
    DATA against: First run over fences in our data; Pace: likely to be taken on for the lead
- Kilwaughter (hrs_40553611) | 6yo G | 164lb | OR 130 | draw 0 | jockey Jack Stenhouse(7) | trainer Philip Hobbs & Johnson White (14d 3/19) | headgear - | last run 30 days | form 214-18 | MARKET 11.8% | 09:00 median 7.00 | Matchbook 8.40
    comment: Kilwaughter has won two of his last five, taking it two starts back and four starts back, and he was second five starts back, so the 8th last time out looks the one blemish.
    DATA: model 17.9% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 15 Apr Haydock Hurdle 24.3f Good 4/10; 22 Oct Ffos Las Hurdle 24f Soft 1/8 fig 127; 5 Nov Newbury Hurdle 24.5f Good To Soft 8/16 fig 122
    DATA for: Best recent form figure 127, 10 lb above field average; Official rating 130, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average; First run over fences in our data
- Padre Arthur (hrs_52117373) | 5yo G | 151lb | OR 117 | draw 0 | jockey Freddie Gordon | trainer Nicky Henderson (14d 3/21) | headgear - | last run 26 days | form 6624-2 | MARKET 7.2% | 09:00 median 12.00 | Matchbook 13.50
    comment: Padre Arthur is winless in his last five, though he was second last time out and also a second three starts back, so he runs consistently without quite getting there.
    DATA: model 9.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Feb Kempton Hurdle 21f Good To Soft 2/15; 15 Apr Haydock Hurdle 21.2f Good 4/4; 9 Nov Stratford Hurdle 22f Good To Soft 2/6 fig 106
    DATA for: Good recent finishing positions; Carries 5 lb less than average
    DATA against: Best recent form figure 106, 12 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 117, 5 lb below field average; First run over fences in our data
- Sunshine Diamond (hrs_34361565) | 7yo G | 151lb | OR 117 | draw 0 | jockey Rex Dingle | trainer Neil Mulholland (14d 1/21) | headgear p | last run 26 days | form 242-24 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 19.00
    comment: Sunshine Diamond has been consistent, with a fourth last time out and seconds two and three starts back, but he is yet to win in his last five and has only run over today's trip before.
    DATA: model 14.2% | style Leader (led 54% of runs) | runs in data 4 | last 3: 19 Mar Ludlow Hurdle 21.2f Good 2/8; 12 Oct Worcester Chase 23f Good To Soft 2/5; 9 Nov Stratford Chase 22.5f Good To Soft 4/8 fig 113
    DATA for: Good recent finishing positions; Carries 5 lb less than average
    DATA against: Best recent form figure 113, 4 lb below field average; Official rating 117, 5 lb below field average; Pace: likely to be taken on for the lead
- Mahland (hrs_34845839) | 8yo G | 153lb | OR 119 | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 2/9) | headgear - | last run 39 days | form 781P/U | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    comment: The one concern is his last two outings, unseated last time and pulled up before that.
    DATA: model 3.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 27 Oct Bangor-on-Dee Chase 20.5f Good To Soft UR/13
    DATA for: Trainer 22% wins (2/9), last 14 days; Pace: a contested lead should suit its hold-up style
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs

## 12:40 Chepstow | race_id rac_32306951248 | DAGEM Power Novices' Hurdle Race (Div I) (GBB Race)
Hurdle | Class 4 | 2m3f100y | going Good | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Unclear - Running styles known for only 4 of 9 runners.
- Magnifaik (hrs_17396042328) | 4yo F | 149lb | OR - | draw 0 | jockey Freddie Gordon | trainer Nicky Henderson (14d 3/21) | headgear - | last run 243 days | form 1- | MARKET 41.6% | 09:00 median 2.00 | Matchbook 2.22
    DATA: model 7.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 243-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Clementshill Lad (hrs_17394920060) | 5yo G | 156lb | OR - | draw 0 | jockey Isabelle Ryder(5) | trainer Harriet Dickin (14d 0/3) | headgear - | last run 27 days | form 51-2 | MARKET 24.3% | 09:00 median 3.50 | Matchbook 3.80
    DATA: model 8.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Nov Sandown Hurdle 20f Good To Soft 2/3 fig 118
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Port Glen One (hrs_17393456731) | 5yo G | 163lb | OR - | draw 0 | jockey James Turner(5) | trainer Nigel & Willy Twiston-Davies (14d 3/25) | headgear - | last run 25 days | form 1-1F | MARKET 20.1% | 09:00 median 4.00 | Matchbook 4.70
    DATA: model 32.7% | style Leader (led 72% of runs) | runs in data 2 | last 3: 8 Oct Market Rasen Hurdle 20.6f Good 1/3; 10 Nov Lingfield Hurdle 19.5f Good F/5
    DATA for: Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs
- Detroit Bay (hrs_57909649) | 4yo F | 149lb | OR - | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/10) | headgear h | last run 21 days | form 4P0-85 | MARKET 6.0% | 09:00 median 12.00 | Matchbook 19.00
    DATA: model 4.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 25 Feb Wincanton NH Flat 15.2f Good To Soft 13/14; 9 Oct Chepstow Hurdle 16.1f Good To Soft 8/10; 14 Nov Windsor Hurdle 16f Good 5/14 fig 97
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 2 runs
- Tiger Tobin (hrs_34571579) | 7yo G | 156lb | OR - | draw 0 | jockey Dylan Johnston | trainer John & Rhys Flint (14d 0/2) | headgear - | wind surgery | last run 185 days | form 3/PP-3 | MARKET 3.5% | 09:00 median 17.00 | Matchbook 42.00
    DATA: model 22.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 3 Jun Newton Abbot Hurdle 21.6f Good To Soft 3/9
    DATA against: Last-run finishing speed -2.5% vs that field (faded); Returns from a 185-day break; Lightly raced: 1 run in our data, so the model has little to go on; Aged 7, older than most of this field
- Harythesunshineboy (hrs_17396525237) | 4yo G | 156lb | OR - | draw 0 | jockey Ciaran O'Shea(7) | trainer Polly Gundry (14d 0/0) | headgear - | last run 259 days | form 7- | MARKET 1.6% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 8.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 259-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Sky Charmer (hrs_17392478397) | 5yo G | 156lb | OR - | draw 0 | jockey Mr Sam Burton(7) | trainer Alexander Gibbons (14d 0/1) | headgear - | last run 78 days | form P-P9 | MARKET 1.0% | 09:00 median 81.00 | Matchbook 150.00
    DATA: model 4.5% | style Unknown | runs in data 1 | last 3: 18 Sep Downpatrick Hurdle 17.8f Good 9/15
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Maucourt d'Airy (hrs_62101550) | 4yo G | 156lb | OR - | draw 0 | jockey Ben Godfrey | trainer Ella Pickard (14d 0/2) | headgear - | wind surgery | last run 9 days | form 4-85 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 170.00
    DATA: model 6.3% | style Unknown | runs in data 3 | last 3: 1 Mar Ffos Las NH Flat 15.8f Heavy 4/4; 6 May Fontwell NH Flat 17.7f Good 8/9; 26 Nov Taunton Hurdle 16.5f Good To Firm 5/6
    DATA against: Last-run finishing speed -2.2% vs that field (faded)
- Rightwillbedone (hrs_17394319292) | 4yo G | 156lb | OR - | draw 0 | jockey Kielan Woods | trainer John O'Shea (14d 2/5) | headgear - | last run 30 days | form 0 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 190.00
    DATA: model 5.3% | style Unknown | runs in data 1 | last 3: 5 Nov Newbury NH Flat 16.5f Good To Soft 11/11
    DATA for: Trainer 40% wins (2/5), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 1:15 Chepstow | race_id rac_32306685879 | DAGEM Power Novices' Hurdle Race (Div II) (GBB Race)
Hurdle | Class 4 | 2m3f100y | going Good | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- My Boy Aaron (hrs_40205529) | 6yo G | 156lb | OR 110 | draw 0 | jockey Rex Dingle | trainer Robert Stephens (14d 0/5) | headgear - | last run 225 days | form 5332F- | MARKET 36.6% | 09:00 median 2.38 | Matchbook 2.54
    DATA: model 48.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 17 Mar Exeter Hurdle 16.7f Good To Soft 3/14; 12 Apr Ffos Las Hurdle 15.8f Good To Soft 2/12; 24 Apr Chepstow Hurdle 16.1f Good F/14
    DATA against: Returns from a 225-day break; Fell or unseated in 1 of its last 4 jumps runs
- Crystal Connemara (hrs_59710819) | 4yo F | 149lb | OR - | draw 0 | jockey David Bass | trainer Max Comley (14d 0/5) | headgear - | last run 21 days | form 32-46 | MARKET 18.1% | 09:00 median 4.50 | Matchbook 5.40
    DATA: model 8.5% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 4 Mar Catterick NH Flat 15.7f Good 2/8; 16 Oct Uttoxeter NH Flat 16f Good 4/7 fig 101; 14 Nov Uttoxeter Hurdle 20f Good 6/7 fig 95
- Topsham Tide (hrs_59335787) | 5yo M | 149lb | OR - | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/10) | headgear - | last run 15 days | form 02-78 | MARKET 14.5% | 09:00 median 6.00 | Matchbook 6.60
    DATA: model 9.0% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 2 Apr Chepstow NH Flat 16.1f Good To Soft 2/11; 4 Nov Chepstow Hurdle 16f Good To Soft 7/12; 20 Nov Chepstow Hurdle 16f Soft 8/13
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Last-run finishing speed -5.2% vs that field (faded)
- Our Rollo (hrs_52710434) | 5yo G | 156lb | OR - | draw 0 | jockey Lorcan Murtagh | trainer Georgina Nicholls (14d 2/7) | headgear - | last run 566 days | form 3- | MARKET 11.6% | 09:00 median 7.00 | Matchbook 8.60
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 29% wins (2/7), last 14 days
    DATA against: Returns from a 566-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Yawl (hrs_17395920297) | 5yo M | 149lb | OR - | draw 0 | jockey Ben Poste | trainer Tom Symonds (14d 0/6) | headgear - | last run - days | form - | MARKET 7.1% | 09:00 median 12.00 | Matchbook 15.00
    DATA: model 5.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- The Two Harrys (hrs_34961409) | 7yo G | 156lb | OR 105 | draw 0 | jockey Conor Ring | trainer Bernard Llewellyn & Robert Williams (14d 0/1) | headgear p (1st time) | last run 306 days | form 4/72P- | MARKET 6.9% | 09:00 median 11.00 | Matchbook 15.50
    DATA: model 13.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Feb Kempton Hurdle 21f Good To Soft PU/11
    DATA for: First-time headgear
    DATA against: Returns from a 306-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Delilah's Boy (hrs_17393900006) | 5yo G | 156lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Samuel Drinkwater (14d 0/3) | headgear - | last run 15 days | form 59U | MARKET 2.3% | 09:00 median 34.00 | Matchbook 60.00
    DATA: model 2.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 17 Oct Newton Abbot NH Flat 17f Good 5/7 fig 97; 5 Nov Newbury Hurdle 19f Good To Soft 9/10; 20 Nov Chepstow Hurdle 19.5f Soft UR/12
    DATA against: Fell or unseated in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Commander King (hrs_17395680407) | 7yo G | 156lb | OR - | draw 0 | jockey Troy Walsh(7) | trainer Gordon Treacy (14d 0/1) | headgear - | last run 15 days | form 1442-8 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 4.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Nov Chepstow Hurdle 16f Soft 8/14
    DATA against: Last-run finishing speed -2.7% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Soldier In Defence (hrs_61078654) | 4yo G | 156lb | OR - | draw 0 | jockey Dylan Johnston | trainer Syd Hosie (14d 2/7) | headgear - | last run 258 days | form 909- | MARKET 1.3% | 09:00 median 51.00 | Matchbook 140.00
    DATA: model 2.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 2 Feb Kempton NH Flat 16f Good To Soft 9/14; 22 Feb Hereford NH Flat 16.2f Soft 10/10; 22 Mar Exeter Hurdle 16.7f Good 9/9
    DATA for: Trainer 29% wins (2/7), last 14 days
    DATA against: Last-run finishing speed -5.3% vs that field (faded); Poor recent finishing positions; Returns from a 258-day break; Pace: steady gallop likely, hard to come from off the pace

## 1:50 Chepstow | race_id rac_32306687816 | Coral Welsh Grand National Trial Handicap Steeple Chase (GBB Race)
Chase | Class 2 | 2m7f136y | going Good To Soft | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Sixmilebridge, Blue Las, Bective Abbey). A contested lead should set things up for horses coming from behind.
- Newton Tornado (hrs_41378505) | 7yo G | 151lb | OR 133 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/14) | headgear - | wind surgery | last run 270 days | form F1P1P- | MARKET 25.5% | 09:00 median 3.50 | Matchbook 3.75 | CHECK (skip line 3.32)
    DATA: model 12.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 24 Jan Doncaster Chase 24f Soft 1/6; 10 Mar Cheltenham Chase 29.9f Good To Soft PU/17
    DATA for: Has won at this trip or further
    DATA against: Returns from a 270-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Sixmilebridge (hrs_34073382) | 7yo G | 168lb | OR 150 | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 2/32) | headgear t | last run 244 days | form /1117- | MARKET 22.9% | 09:00 median 3.75 | Matchbook 4.30
    DATA: model 14.6% | style Leader (led 72% of runs) | runs in data 2 | last 3: 31 Jan Sandown Chase 20.1f Soft 1/4; 5 Apr Fairyhouse Chase 20f Yielding To Soft 7/8
    DATA for: Official rating 150, 18 lb above field average
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Carries 18 lb more than average; Returns from a 244-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Henri The Second (hrs_27251574) | 9yo G | 148lb | OR 130 | draw 0 | jockey Freddie Gingell | trainer Paul Nicholls (14d 6/29) | headgear - | last run 34 days | form 212-P4 | MARKET 13.6% | 09:00 median 6.50 | Matchbook 7.20
    comment: Henri The Second booked a fourth last time out, having won four starts back and finished second five and three starts back, so the form is solid bar one pulled-up run.
    DATA: model 9.5% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 31 Jan Sandown Hurdle 23.5f Soft 1/11; 14 Feb Haydock Hurdle 24.3f Good To Soft 2/5; 1 Nov Worcester Chase 23f Good To Soft 4/7
    DATA for: Trainer 21% wins (6/29), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -3.5% vs that field (faded)
- Bective Abbey (hrs_33975004) | 8yo G | 143lb | OR 125 | draw 0 | jockey Lorcan Williams | trainer Nicky Henderson (14d 3/21) | headgear - | last run 273 days | form 26221- | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.40
    comment: Bective Abbey won last time out and was second in three of his last five, but 273 days off is a major concern, and he carries 143 lb.
    DATA: model 19.6% | style Leader (led 57% of runs) | runs in data 1 | last 3: 7 Mar Hereford Chase 25.2f Good 1/4
    DATA for: Last-run finishing speed +3.4% vs that field (finished strongly); Has won at this trip or further; Carries 7 lb less than average
    DATA against: Official rating 125, 7 lb below field average; Returns from a 273-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Blue Las (hrs_38667251) | 8yo M | 153lb | OR 135 | draw 0 | jockey Dylan Johnston | trainer Neil Mulholland (14d 1/21) | headgear - | last run 35 days | form U211-4 | MARKET 10.1% | 09:00 median 8.50 | Matchbook 10.00
    comment: Blue Las arrives with two wins in her last five starts, a winner two and three starts back, and was fourth last time out; she has run over today's trip too. The main risk is a stable struggling for form, with just one winner from 21 in the last fortnight.
    DATA: model 10.9% | style Leader (led 38% of runs) | runs in data 2 | last 3: 20 Feb Exeter Chase 24.2f Heavy 1/3; 31 Oct Ayr Hurdle 24.5f Good To Soft 4/7 fig 124
    DATA for: Has won at this trip or further
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Val Dancer (hrs_28517510) | 9yo G | 144lb | OR 126 | draw 0 | jockey Toby Wynne | trainer Mel Rowley (14d 2/9) | headgear p | wind surgery | last run 259 days | form 9344P- | MARKET 6.1% | 09:00 median 13.00 | Matchbook 17.50
    comment: The big risk is a 259-day absence after being pulled up last time out, with 144 lb to carry.
    DATA: model 9.4% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 19 Jan Lingfield Chase 28.8f Soft 4/14; 21 Feb Newcastle Chase 33.3f Good To Soft 4/10; 21 Mar Bangor-on-Dee Chase 24.1f Good PU/5
    DATA for: Trainer 22% wins (2/9), last 14 days; Carries 6 lb less than average
    DATA against: Official rating 126, 6 lb below field average; Returns from a 259-day break; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Jubilee Express (hrs_27951511) | 9yo G | 148lb | OR 130 | draw 0 | jockey Mr Harvey Barfoot-Saunt(7) | trainer Sam Thomas (14d 0/4) | headgear p | last run 288 days | form /01P2- | MARKET 5.5% | 09:00 median 15.00 | Matchbook 19.50
    comment: Jubilee Express was second last time out and a winner three starts back, but he pulled up two starts before that and returns after 288 days off.
    DATA: model 12.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Feb Exeter Chase 30.7f Heavy 2/8
    DATA against: Returns from a 288-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Kelce (hrs_29622012) | 8yo G | 143lb | OR 125 | draw 0 | jockey Rex Dingle | trainer Neil Mulholland (14d 1/21) | headgear p | last run 271 days | form 47214- | MARKET 3.1% | 09:00 median 26.00 | Matchbook 34.00
    comment: Kelce is hard to fancy after 271 days off, with his trainer cold at one winner from 21 in the last fortnight and carrying 143 lb. On the plus side, he was fourth last time out, a winner two starts back, and has run over today's trip.
    DATA: model 11.3% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 31 Jan Musselburgh Chase 23.6f Good To Soft 1/7; 9 Mar Taunton Chase 23f Good 4/5
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Official rating 125, 7 lb below field average; Returns from a 271-day break; Lightly raced: 2 runs in our data, so the model has little to go on

## 2:25 Chepstow | race_id rac_32306689753 | LSL Racing Handicap Hurdle Race (Challenger Stayers Hurdle Series Qualifier)
Hurdle | Class 3 | 2m7f131y | going Good | Turf | 7 runners | rating band 0-130 | age 4yo+
DATA pace: Even - Two likely leaders (Thank You Ma'am, Diamatiste). A fair, even gallop is most likely.
- Love of Neymore (hrs_29313060) | 8yo M | 162lb | OR 120 | draw 0 | jockey Charlie Price | trainer Robbie Llewellyn (14d 0/3) | headgear p | last run 14 days | form U42-52 | MARKET 29.1% | 09:00 median 3.00 | Matchbook 3.30 | CHECK (skip line 2.85)
    comment: The main risk is a lofty 162 lb, with her yet to win in her last five starts.
    DATA: model 16.5% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 18 Apr Ayr Hurdle 24.3f Heavy 3/9; 24 Oct Cheltenham Hurdle 24f Good 5/19 fig 114; 21 Nov Ascot Hurdle 24.5f Good To Firm 2/8 fig 118
    DATA for: Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Thank You Ma'am (hrs_34652590) | 7yo G | 165lb | OR 123 | draw 0 | jockey Lorcan Murtagh | trainer Georgina Nicholls (14d 2/7) | headgear tp | last run 21 days | form 2-4246 | MARKET 19.7% | 09:00 median 4.50 | Matchbook 4.90
    comment: Thank You Ma'am arrives fresh from a 21-day break, having been second three starts back and second five starts back, and he has run over today's trip.
    DATA: model 15.4% | style Leader (led 23% of runs) | runs in data 9 | last 3: 11 Oct Chepstow Hurdle 23.6f Good To Soft 2/10; 24 Oct Cheltenham Hurdle 24f Good 4/19 fig 123; 14 Nov Windsor Hurdle 24f Good 6/12 fig 120
    DATA for: Trainer 29% wins (2/7), last 14 days
- Imperial Merlin (hrs_29422442) | 9yo G | 165lb | OR 123 | draw 0 | jockey Kielan Woods | trainer John & Sean Quinn (14d 0/11) | headgear p | last run 30 days | form P1-432 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 7.00
    comment: Imperial Merlin arrives in solid form, second last time out and third two starts back, with a win four starts back, and he has run over today's trip.
    DATA: model 13.2% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 31 Aug Cartmel Hurdle 25.4f Good To Soft 4/7; 10 Oct Hexham Hurdle 23.3f Good 3/6; 5 Nov Newcastle Hurdle 24f Good 2/8 fig 121
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Idefix de Ciergues (hrs_29226099) | 8yo G | 160lb | OR 118 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/14) | headgear p | last run 44 days | form 4P1-74 | MARKET 12.5% | 09:00 median 7.00 | Matchbook 7.80
    comment: The main risk is carrying 160 lb after a 44-day break.
    DATA: model 11.0% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 28 Mar Uttoxeter Hurdle 23.3f Good To Soft 1/11; 8 May Market Rasen Hurdle 23.1f Good 7/8; 22 Oct Ffos Las Hurdle 24f Soft 4/8 fig 115
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 115, 4 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Diamatiste (hrs_38002643) | 7yo G | 161lb | OR 119 | draw 0 | jockey Dylan Johnston | trainer Kayley Woollacott (14d 1/7) | headgear - | last run 258 days | form 43223- | MARKET 10.2% | 09:00 median 8.50 | Matchbook 9.80
    comment: Diamatiste is yet to win in his last five starts but has been consistently in the frame, finishing third last time out, then a second two starts back, and he has run over today's trip.
    DATA: model 18.2% | style Leader (led 79% of runs) | runs in data 3 | last 3: 9 Jan Exeter Hurdle 23.1f Good To Soft 2/7; 14 Feb Ascot Hurdle 23.6f Good To Soft 2/18; 22 Mar Exeter Hurdle 23.1f Good 3/8
    DATA for: Good recent finishing positions
    DATA against: Returns from a 258-day break
- Tzarmix (hrs_32668503) | 8yo G | 159lb | OR 117 | draw 0 | jockey Lorcan Williams | trainer Alastair Ralph (14d 1/13) | headgear p | last run 21 days | form 224-10 | MARKET 7.9% | 09:00 median 11.00 | Matchbook 13.00
    comment: Tzarmix won two starts back and was runner-up in two of his previous three, but he was unplaced last time out, 21 days ago.
    DATA: model 9.8% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 22 Apr Ludlow Hurdle 23.8f Good 4/6; 10 Oct Chepstow Hurdle 23.6f Good To Soft 1/17; 14 Nov Windsor Hurdle 24f Good 11/12
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Double Click (hrs_29409562) | 8yo G | 156lb | OR 114 | draw 0 | jockey Isabelle Ryder(5) | trainer Jamie Snowden (14d 8/23) | headgear p | last run 214 days | form P431-3 | MARKET 6.5% | 09:00 median 13.00 | Matchbook 16.50
    comment: Third last time out, with a win two starts back, but Double Click returns after 214 days off and carries 156 lb, a lot to ask on his comeback.
    DATA: model 15.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 16 Mar Ffos Las Hurdle 20f Soft 3/8; 6 Apr Hereford Hurdle 25.5f Good 1/7; 5 May Hereford Hurdle 25.5f Good 3/5
    DATA for: Trainer 35% wins (8/23), last 14 days; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Official rating 114, 5 lb below field average; Returns from a 214-day break; Pulled up in 1 of its last 5 jumps runs

## 2:55 Chepstow | race_id rac_32306691690 | C&B Home Improvements Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 2m3f98y | going Good To Soft | Turf | 9 runners | rating band 0-125 | age 4yo+
DATA pace: Lone leader - Risk de Pluie is the only habitual front-runner and may be allowed an easy lead.
- Reinado (hrs_47620881) | 6yo G | 148lb | OR 105 | draw 0 | jockey Rex Dingle | trainer Neil Mulholland (14d 1/21) | headgear - | last run 45 days | form 6F11-5 | MARKET 24.5% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    comment: Reinado won two starts back and three starts back, but he was only fifth last time out and now returns after 45 days off, with a yard that is cold at 1/21.
    DATA: model 8.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Oct Worcester Chase 16.5f Good To Soft 5/9 fig 100
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly); Carries 11 lb less than average
    DATA against: Best recent form figure 100, 5 lb below field average; Official rating 105, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Just Over Land (hrs_32808727) | 7yo G | 164lb | OR 121 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 0/4) | headgear t | last run 37 days | form 1436-3 | MARKET 24.5% | 09:00 median 3.50 | Matchbook 3.95
    comment: Just Over Land booked a third last time out and was also third three starts back, with a win five starts back, so he arrives in solid recent form and has run over today's trip. The main risk is his 164 lb burden, plus 37 days since his last run.
    DATA: model 11.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 7 Mar Sandown Chase 20.1f Soft 3/5; 18 Apr Ayr Chase 24.1f Heavy 6/11; 29 Oct Ffos Las Chase 19.5f Good 3/6 fig 119
    DATA for: Best recent form figure 119, 14 lb above field average; Good recent finishing positions
- Risk de Pluie (hrs_35148981) | 7yo G | 164lb | OR 121 | draw 0 | jockey Tom Bellamy | trainer Ben Clarke (14d 0/3) | headgear t | wind surgery | last run 232 days | form 32124- | MARKET 15.8% | 09:00 median 5.50 | Matchbook 6.00
    comment: Risk de Pluie has finished in the first four in each of his last five starts, including a win three starts back, but he's now fourth last time out and returns after 232 days off.
    DATA: model 25.9% | style Leader (led 29% of runs) | runs in data 5 | last 3: 21 Feb Chepstow Chase 19.4f Soft 1/7; 15 Mar Chepstow Chase 19.4f Soft 2/5; 17 Apr Ayr Chase 16.5f Soft 4/9
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Returns from a 232-day break
- Willmount (hrs_28824530) | 8yo G | 167lb | OR 124 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/14) | headgear - | wind surgery | last run 295 days | form 5/F3P- | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.40
    comment: The big risk is fitness, as he returns after 295 days off and was pulled up last time out.
    DATA: model 8.4% | style Unknown | runs in data 1 | last 3: 13 Feb Chepstow Chase 19.4f Soft PU/4
    DATA for: Official rating 124, 8 lb above field average
    DATA against: Carries 8 lb more than average; Returns from a 295-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Miralago (hrs_26023669) | 8yo G | 157lb | OR 114 | draw 0 | jockey Lorcan Murtagh | trainer Georgina Nicholls (14d 2/7) | headgear tp | last run 51 days | form 33P5-6 | MARKET 8.3% | 09:00 median 9.50 | Matchbook 13.00
    comment: Miralago is yet to win in his last five starts, though two thirds, a fifth and a sixth last time out show he's competitive, and he has run over today's trip.
    DATA: model 8.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 24 Jan Cheltenham Chase 29.3f Soft PU/16; 2 Apr Chepstow Chase 19.4f Good To Soft 5/6; 15 Oct Fontwell Chase 19.5f Good To Soft 6/7
    DATA for: Trainer 29% wins (2/7), last 14 days
    DATA against: Last-run finishing speed -4.5% vs that field (faded); Pulled up in 1 of its last 3 jumps runs
- A Moments Madness (hrs_38884594) | 7yo G | 162lb | OR 119 | draw 0 | jockey Mr Albi Tufnell(7) | trainer Fergal O'Brien (14d 2/32) | headgear - | last run 7 days | form 1/30-R | MARKET 5.2% | 09:00 median 15.00 | Matchbook 20.00
    comment: A Moments Madness refused last time out and was unplaced the run before, so his win four starts back feels a long way off, and he's back quickly after seven days. He has run over today's trip and a third three starts back is a plus, but 162 lb is a big burden.
    DATA: model 9.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 8 Mar Carlisle Chase 20.9f Good To Soft 3/6; 9 Apr Aintree Chase 21.1f Good To Soft 11/24; 28 Nov Bangor-on-Dee Chase 17.5f Soft RO/9
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs; Fell or unseated in 1 of its last 3 jumps runs
- Jasmin de Cotte (hrs_34759858) | 7yo G | 143lb | OR 100 | draw 0 | jockey Ben Poste | trainer Tom Symonds (14d 0/6) | headgear - | last run 12 days | form 13-465 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 23.00
    comment: Jasmin de Cotte has slid since winning five starts back, finishing a third, a fourth, a sixth, then a fifth last time out, which makes him hard to fancy.
    DATA: model 6.4% | style Held up (led 5% of runs) | runs in data 8 | last 3: 8 May Market Rasen Chase 21.4f Good 4/7; 12 Oct Worcester Chase 16.5f Good To Soft 6/6; 23 Nov Bangor-on-Dee Chase 17.5f Good To Soft 5/8 fig 86
    DATA for: Has won at this trip or further; Carries 16 lb less than average
    DATA against: Best recent form figure 86, 19 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Official rating 100, 16 lb below field average; Last-run finishing speed -3.1% vs that field (faded)
- The Folkes Tiara (hrs_27566056) | 10yo G | 160lb | OR 117 | draw 0 | jockey Troy Walsh(7) | trainer David Brace (14d 0/1) | headgear t | last run 26 days | form 7707-5 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 65.00
    comment: His 127 rating is the best in this field of nine, though he is yet to win in his last five starts and carries 160 lb.
    DATA: model 7.9% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 10 Apr Wexford Chase 19.5f Good To Yielding 10/15; 2 May Punchestown Chase 24.4f Yielding 7/15; 9 Nov Stratford Chase 22.5f Good To Soft 5/8 fig 115
    DATA for: Best recent form figure 115, 10 lb above field average
- Can You Call (hrs_20496196) | 11yo G | 168lb | OR 125 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 1/17) | headgear t | last run 274 days | form 73148- | MARKET 1.8% | 09:00 median 34.00 | Matchbook 80.00
    comment: The main risk is a 274-day absence, with an eighth last time out and 168 lb to carry.
    DATA: model 13.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 3 Jan Sandown Chase 20.1f Good 4/4; 6 Mar Exeter Chase 19.2f Good To Soft 8/9
    DATA for: Official rating 125, 9 lb above field average
    DATA against: Last-run finishing speed -7.7% vs that field (faded); Carries 9 lb more than average; Returns from a 274-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Aged 11, older than most of this field

## 3:27 Chepstow | race_id rac_32306693627 | Coral 'Pipped-At-The Post' And Win Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m0f16y | going Good | Turf | 10 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 3 of 10 runners.
- Uncle Cc (hrs_17394953436) | 4yo G | 156lb | OR - | draw 0 | jockey Freddie Gingell | trainer Joe Tizzard (14d 4/25) | headgear - | last run 31 days | form 1-2 | MARKET 31.9% | 09:00 median 2.63 | Matchbook 2.88
    comment: Uncle Cc arrives in cracking nick, a second last time out and a winner two starts back, and he has run over today's trip before.
    DATA: model 15.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 4 Nov Chepstow NH Flat 16f Good To Soft 2/13 fig 110
    DATA for: Last-run finishing speed +14.4% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Charlwood Street (hrs_17396408421) | 4yo G | 156lb | OR - | draw 0 | jockey Tom Bellamy | trainer Kim Bailey & Mat Nicholls (14d 4/13) | headgear - | last run - days | form - | MARKET 15.0% | 09:00 median 5.50 | Matchbook 6.40
    comment: Charlwood Street is unexposed with no recorded form to go on, so this gelding's debut is a step into the unknown. He carries 156 lb, and with a clean slate there should be scope for improvement.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (4/13), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Whereweallbelong (hrs_17396533581) | 4yo G | 156lb | OR - | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 1/14) | headgear - | last run 251 days | form 1- | MARKET 13.3% | 09:00 median 6.00 | Matchbook 7.00
    comment: Won his only recent start last time out, but that was 251 days ago, so he returns after a long absence. Lightly raced and unexposed, he looks open to improvement carrying 156 lb.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 251-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lexington Flyer (hrs_17396447012) | 4yo G | 156lb | OR - | draw 0 | jockey Lorcan Murtagh | trainer Paul Nicholls (14d 6/29) | headgear t (1st time) | wind surgery | last run 245 days | form 2- | MARKET 11.4% | 09:00 median 7.00 | Matchbook 8.40
    comment: Lightly raced and unexposed, Lexington Flyer was a second on his only recent start, so there should be more to come, though he returns after 245 days off and carries 156 lb.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (6/29), last 14 days; First-time headgear
    DATA against: Returns from a 245-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Straw Merchant (hrs_17394534150) | 4yo G | 156lb | OR - | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 4/25) | headgear - | last run 38 days | form 2 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 11.50
    comment: Straw Merchant filled the runner-up spot last time out and returns after 38 days, a fair break, having already run over today's trip.
    DATA: model 8.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 28 Oct Newton Abbot NH Flat 17f Good To Soft 2/7 fig 104
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Soldier Boy (hrs_17396531495) | 4yo G | 156lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 2/32) | headgear - | last run 258 days | form 2- | MARKET 5.4% | 09:00 median 15.00 | Matchbook 18.50
    comment: Lightly raced and unexposed, Soldier Boy finished second last time out and returns after 258 days off, so he's open to improvement. He's yet to win in his last start but shows promise, and he carries 156 lb.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 258-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Raynesy's Lad (hrs_17396530452) | 4yo G | 156lb | OR - | draw 0 | jockey Shane Fenelon(5) | trainer Mickey Bowen (14d 1/11) | headgear - | last run - days | form - | MARKET 5.2% | 09:00 median 17.00 | Matchbook 18.00
    comment: Unexposed and open to improvement, Raynesy's Lad has no recorded form to go on, so this debut is a step into the unknown. He carries 156 lb, and any progress would be a bonus rather than a surprise.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Business Class (hrs_17394726062) | 4yo G | 156lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Jonjo & A.J. O'Neill (14d 4/29) | headgear - | last run 34 days | form U2-3 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 24.00
    comment: Business Class has been in the frame twice in a row, third last time out and a second two starts back, and comes in fresh after 34 days off. He is yet to win in that spell, though, and 156 lb is a hefty burden, which is the main risk.
    DATA: model 9.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 1 Nov Carlisle NH Flat 17f Good To Soft 3/7 fig 109
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Have Another Look (hrs_17395975576) | 4yo G | 156lb | OR - | draw 0 | jockey Rex Dingle | trainer Alan King (14d 2/21) | headgear - | last run - days | form - | MARKET 4.4% | 09:00 median 19.00 | Matchbook 23.00
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Whatimedoucallthis (hrs_17396532538) | 4yo G | 156lb | OR - | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 1/17) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 51.00 | Matchbook 90.00
    comment: Whatimedoucallthis is an unexposed gelding with no recorded form to lean on, so he arrives with plenty to prove and scope to improve. He carries 156 lb, a big weight for a debut.
    DATA: model 9.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
