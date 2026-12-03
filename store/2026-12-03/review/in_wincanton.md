# Card review packet: Wincanton, 2026-12-03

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
{"meeting": "wincanton", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:32 Wincanton | race_id rac_32306418573 | CDS DS Mares' Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m5f82y | going Good To Firm | Turf | 5 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Just A Heartbeat (hrs_46449844) | 7yo M | 154lb | OR 99 | draw 0 | jockey Ciaran O'Shea(7) | trainer Harry Fry (14d 2/10) | headgear ht | last run 32 days | form 2992-2 | MARKET 33.4% | 09:00 median 2.75 | Matchbook 2.88
    DATA: model 32.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 9 Apr Taunton Hurdle 16.5f Good 2/8; 1 Nov Huntingdon Hurdle 20.5f Good 2/7 fig 97
    DATA for: Trainer 20% wins (2/10), last 14 days; Last-run finishing speed +3.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Another Classic (hrs_17394833491) | 5yo M | 154lb | OR - | draw 0 | jockey Isabelle Ryder(5) | trainer Jamie Snowden (14d 5/21) | headgear - | last run 30 days | form 51-2 | MARKET 25.5% | 09:00 median 3.50 | Matchbook 3.85
    DATA: model 13.7% | style Unknown | runs in data 1 | last 3: 3 Nov Sedgefield Hurdle 20f Good 2/5 fig 95
    DATA for: Trainer 24% wins (5/21), last 14 days; Last-run finishing speed +3.5% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Roxy Russet (hrs_59710847) | 4yo F | 161lb | OR 109 | draw 0 | jockey Harry Atkins(5) | trainer Charlie Longsdon (14d 3/12) | headgear - | last run 30 days | form F20-21 | MARKET 22.0% | 09:00 median 4.00 | Matchbook 4.50
    DATA: model 41.3% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 9 Apr Aintree NH Flat 16.9f Good To Soft 13/20; 15 Oct Fontwell Hurdle 17.5f Good To Soft 2/6 fig 111; 3 Nov Sedgefield Hurdle 20f Good 1/5 fig 103
    DATA for: Best recent form figure 111, 12 lb above field average; Trainer 25% wins (3/12), last 14 days; Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
- Maxi Mirage (hrs_17395298669) | 4yo F | 154lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Seamus Mullins (14d 1/4) | headgear - | last run 19 days | form F2-24 | MARKET 13.8% | 09:00 median 6.50 | Matchbook 7.20
    DATA: model 7.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Windsor Hurdle 16f Good 4/14 fig 92
    DATA against: Best recent form figure 92, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Briery Bluebelle (hrs_60884859) | 5yo M | 154lb | OR - | draw 0 | jockey Kielan Woods | trainer Jonjo & A.J. O'Neill (14d 5/38) | headgear - | last run 34 days | form P2-P | MARKET 5.3% | 09:00 median 13.00 | Matchbook 25.00
    DATA: model 5.4% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 22 Jan Huntingdon NH Flat 15.8f Soft PU/10; 1 Apr Southwell NH Flat 15.8f Good 2/10; 30 Oct Uttoxeter Hurdle 16f Good PU/13
    DATA against: Pulled up in 1 of its last 1 jumps runs

## 1:07 Wincanton | race_id rac_32306414699 | McCreery Military Forces Amateur Jockeys' Handicap Hurdle Race
Hurdle | Class 4 | 2m3f179y | going Good To Firm | Turf | 4 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Ellerton is the only habitual front-runner and may be allowed an easy lead.
- Snatch A Glance (hrs_51124871) | 6yo G | 169lb | OR 111 | draw 0 | jockey Mrs Vicki Sollitt(7) | trainer Fergal O'Brien (14d 3/32) | headgear p (1st time) | last run 20 days | form 3-3430 | MARKET 30.4% | 09:00 median 3.00 | Matchbook 3.30
    comment: Snatch A Glance is yet to win in his last five, but three thirds and a fourth in that spell show consistency, and he has run over today's trip and going before.
    DATA: model 30.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 30 Jun Stratford Hurdle 22f Good To Firm 4/7; 12 Jul Stratford Hurdle 18.7f Good To Firm 3/5; 13 Nov Cheltenham Hurdle 21f Good 10/18 fig 106
    DATA for: Best recent form figure 106, 8 lb above field average; Official rating 111, 10 lb above field average; First-time headgear
    DATA against: Carries 9 lb more than average
- Ellerton (hrs_34788572) | 6yo G | 163lb | OR 105 | draw 0 | jockey Lt Billy Aprahamian(7) | trainer Joe Tizzard (14d 11/31) | headgear t | last run 66 days | form 12P123 | MARKET 29.4% | 09:00 median 3.25 | Matchbook 3.25
    comment: Ellerton arrives in rich form, third last time out, a second two starts back and a winner three starts back, and he has run over today's trip and going before, with a trainer going well. The one risk is a 66-day absence, while 163 lb is a notable burden.
    DATA: model 35.4% | style Leader (led 23% of runs) | runs in data 6 | last 3: 27 Aug Newton Abbot Hurdle 18.5f Good To Firm 1/2; 7 Sep Newton Abbot Hurdle 16.8f Good 2/4; 28 Sep Newton Abbot Hurdle 21.6f Good 3/4
    DATA for: Trainer 35% wins (11/31), last 14 days; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Thankyouandplease (hrs_40920096) | 6yo G | 165lb | OR 107 | draw 0 | jockey Maj Will Kellard(7) | trainer Syd Hosie (14d 1/6) | headgear - | last run 3 days | form U2-034 | MARKET 20.9% | 09:00 median 4.33 | Matchbook 4.90
    DATA: model 17.4% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 23 Oct Cheltenham Hurdle 16.5f Good To Soft 11/11 fig 98; 2 Nov Plumpton Hurdle 16f Good 3/6 fig 107; 30 Nov Plumpton Chase 20f Good To Soft 4/7 fig 100
    DATA for: Best recent form figure 107, 9 lb above field average; Official rating 107, 6 lb above field average
    DATA against: Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Western Soldier (hrs_24216962) | 8yo G | 142lb | OR 80 | draw 0 | jockey Miss Milica Jovana Dusanovic(7) | trainer Seamus Mullins (14d 1/4) | headgear - | last run 23 days | form 45P454 | MARKET 19.3% | 09:00 median 5.00 | Matchbook 5.00
    comment: The risk is that he is still winless in his last six starts.
    DATA: model 16.8% | style Held up (led 4% of runs) | runs in data 9 | last 3: 5 Sep Stratford Hurdle 16.3f Good 4/9; 15 Oct Fontwell Hurdle 17.5f Good To Soft 5/9 fig 82; 10 Nov Lingfield Hurdle 16f Good 4/9 fig 76
    DATA for: Carries 18 lb less than average
    DATA against: Best recent form figure 82, 16 lb below field average; Official rating 80, 21 lb below field average; Pulled up in 1 of its last 5 jumps runs

## 1:42 Wincanton | race_id rac_32306416636 | Team Forces EBF Junior 'National Hunt' Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f50y | going Good To Firm | Turf | 6 runners | rating band - | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Our Wee Horse (hrs_17393186594) | 3yo G | 154lb | OR - | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 2/28) | headgear - | last run 11 days | form 252 | MARKET 35.8% | 09:00 median 2.50 | Matchbook 2.68
    DATA: model 32.3% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 3 Oct Fontwell Hurdle 17.7f Good 2/8; 26 Oct Hereford Hurdle 16f Good To Firm 5/9; 22 Nov Exeter Hurdle 16.5f Good 2/5 fig 56
    DATA for: Good recent finishing positions
- Mystery Guest (hrs_17395090069) | 3yo G | 154lb | OR - | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 11/31) | headgear - | last run - days | form - | MARKET 21.5% | 09:00 median 4.00 | Matchbook 4.70
    comment: Unraced so far, Mystery Guest is entirely unexposed and open to improvement, with no form to judge him on. He carries 154 lb, and the yard is firing, having taken 11 of its last 31 runners in the past fortnight.
    DATA: model 15.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 35% wins (11/31), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Ready Steady Go (hrs_17395914039) | 3yo G | 154lb | OR - | draw 0 | jockey Lorcan Williams | trainer Joe Tizzard (14d 11/31) | headgear - | last run - days | form - | MARKET 19.0% | 09:00 median 4.85 | Matchbook 5.00
    comment: Unraced and open to improvement, Ready Steady Go makes his debut carrying 154 lb, so there is no form to lean on and plenty to learn. He is one to note given his yard is in fine form, with 11 from 31 in the last 14 days.
    DATA: model 15.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 35% wins (11/31), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Top Railer (hrs_17396412593) | 3yo G | 154lb | OR - | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 2/17) | headgear - | last run - days | form - | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.60
    comment: He carries 154 lb, and with no form to lean on, he's one to judge on what he shows.
    DATA: model 15.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Roly Mo (hrs_17393579805) | 3yo G | 154lb | OR - | draw 0 | jockey Ciaran Gethings | trainer Mrs Jane Williams (14d 3/8) | headgear - | last run 38 days | form P6 | MARKET 8.8% | 09:00 median 10.00 | Matchbook 11.50
    comment: Roly Mo is lightly raced and yet to win, finishing sixth last time out after being pulled up two starts back, so he remains unexposed with scope for improvement. He returns after 38 days off and carries 154 lb.
    DATA: model 12.4% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 10 Oct Chepstow Hurdle 16.1f Good To Soft PU/11; 26 Oct Hereford Hurdle 16f Good To Firm 6/8
    DATA for: Trainer 38% wins (3/8), last 14 days
    DATA against: Last-run finishing speed -5.9% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Poppy's Mist (hrs_17394610289) | 3yo F | 147lb | OR - | draw 0 | jockey Charlie Price | trainer Mitchell Hunt & Tim Vaughan (14d 1/7) | headgear - | last run 22 days | form 7 | MARKET 1.8% | 09:00 median 51.00 | Matchbook 60.00
    comment: Poppy's Mist has run over today's trip and returns after 22 days, a sensible gap, though she was seventh last time out and is yet to win in her recent form.
    DATA: model 7.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 11 Nov Warwick NH Flat 16f Good 7/7 fig 90
    DATA against: Last-run finishing speed -3.6% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 2:17 Wincanton | race_id rac_32306420510 | Weatherbys Stallion Book Handicap Hurdle Race (Challenger Two Mile Hurdle Series Qualifier)
Hurdle | Class 4 | 1m7f50y | going Good To Firm | Turf | 4 runners | rating band 0-120 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Woodstock City (hrs_32733463) | 6yo G | 156lb | OR 106 | draw 0 | jockey Troy Walsh(10) | trainer Olly Murphy (14d 11/46) | headgear t | last run 10 days | form 43/311 | MARKET 43.3% | 09:00 median 2.10 | Matchbook 2.28
    comment: Woodstock City arrives in cracking nick, a winner last time out and again two starts back, with a third three starts back before that, and he's fresh from a run just 10 days ago. He has run over today's trip, and a sound profile outweighs a hefty 156 lb.
    DATA: model 40.0% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 26 Sep Market Rasen Hurdle 18.6f Good 3/11; 3 Nov Warwick Hurdle 16f Good 1/11 fig 108; 23 Nov Kempton Hurdle 16f Good 1/9 fig 115
    DATA for: Best recent form figure 115, 6 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Trainer 24% wins (11/46), last 14 days; Has won at this trip or further; Good recent finishing positions
- Religous Cross (hrs_51090914) | 6yo G | 168lb | OR 118 | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 0/17) | headgear - | last run 55 days | form 2149-2 | MARKET 28.1% | 09:00 median 3.25 | Matchbook 3.50
    comment: Second last time out, and a winner four starts back, this gelding has been in the frame in three of his last five and has run on today's going before.
    DATA: model 27.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 2 Feb Kempton Hurdle 21f Good To Soft 4/15; 6 Apr Plumpton Hurdle 20.5f Good 9/12; 9 Oct Chepstow Hurdle 19.5f Good To Soft 2/15
    DATA for: Official rating 118, 8 lb above field average; Last-run finishing speed +5.1% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 17 runs, last 14 days; Carries 8 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Secret Sniper (hrs_46265506) | 5yo G | 157lb | OR 107 | draw 0 | jockey Paul O'Brien | trainer Hughie Morrison (14d 1/9) | headgear - | last run 33 days | form 7229-5 | MARKET 21.7% | 09:00 median 4.33 | Matchbook 4.50
    comment: Secret Sniper bids to bounce back after a fifth last time out, having finished second three and four starts back, and he has run over today's trip and going before.
    DATA: model 22.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 9 Apr Taunton Hurdle 16.5f Good 2/7; 25 Apr Sandown Hurdle 16f Good 9/15; 31 Oct Ascot Hurdle 19.5f Good To Firm 5/9 fig 104
    DATA against: Best recent form figure 104, 5 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Maasai Mara (hrs_31189564) | 6yo G | 158lb | OR 108 | draw 0 | jockey Kielan Woods | trainer John O'Shea (14d 1/4) | headgear - | last run 21 days | form 5/97-2 | MARKET 6.9% | 09:00 median 13.00 | Matchbook 14.50
    comment: The risk is that he's yet to win in recent starts and carries 158 lb.
    DATA: model 9.4% | style Held up (led 4% of runs) | runs in data 6 | last 3: 12 Jun Goodwood Flat 14f Soft 7/8; 6 Aug Brighton Flat 11.9f Good To Firm 5/5; 12 Nov Hereford Hurdle 16f Good To Firm 2/9 fig 108
    DATA for: Last-run finishing speed +3.2% vs that field (finished strongly)
    DATA against: Pace: steady gallop likely, hard to come from off the pace

## 2:52 Wincanton | race_id rac_32306422447 | Nigel Phillips Memorial Novices' Handicap Hurdle Race
Hurdle | Class 5 | 1m7f50y | going Good To Firm | Turf | 6 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Rangatira Jack is the only habitual front-runner and may be allowed an easy lead.
- Crest of Arms (hrs_56559447) | 4yo G | 168lb | OR 100 | draw 0 | jockey Ben Godfrey | trainer Anthony Honeyball (14d 3/19) | headgear t | last run 28 days | form 7P-232 | MARKET 37.8% | 09:00 median 2.38 | Matchbook 2.58
    comment: Crest of Arms comes in with a second last time out, a third two starts back and a second three starts back, a consistent run after 28 days off, and he has run over today's trip.
    DATA: model 35.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 2 May Hexham Hurdle 16.2f Good 2/9; 22 May Worcester Hurdle 16f Good 3/9; 5 Nov Plumpton Hurdle 16f Good 2/4 fig 96
    DATA for: Official rating 100, 12 lb above field average; Good recent finishing positions
    DATA against: Carries 12 lb more than average
- Bouquet de Paris (hrs_50401638) | 4yo G | 160lb | OR 92 | draw 0 | jockey Dylan Johnston | trainer Rebecca Curtis (14d 1/16) | headgear h | wind surgery | last run 13 days | form 546-4P | MARKET 17.5% | 09:00 median 5.00 | Matchbook 5.70
    DATA: model 18.5% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 6 Apr Hereford Hurdle 16.2f Good 6/10; 8 May Market Rasen Hurdle 16.6f Good 4/9; 20 Nov Chepstow Hurdle 16f Soft PU/10
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Rangatira Jack (hrs_34637981) | 8yo G | 156lb | OR 88 | draw 0 | jockey Sean Houlihan | trainer Linda Blackford (14d 0/0) | headgear - | last run 29 days | form 7D-21F | MARKET 16.3% | 09:00 median 5.50 | Matchbook 6.00
    comment: Rangatira Jack fell last time out, a setback after a win two starts back and a second three starts back, and he returns after 29 days under 156 lb.
    DATA: model 19.4% | style Leader (led 23% of runs) | runs in data 6 | last 3: 5 May Ffos Las Chase 21.5f Good 2/7; 20 May Warwick Chase 20f Good 1/3; 4 Nov Chepstow Chase 19.5f Good F/8
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Aged 8, older than most of this field
- Giddyupadingdong (hrs_37489753) | 6yo G | 146lb | OR 78 | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 0/17) | headgear - | last run 17 days | form 4-5367 | MARKET 12.3% | 09:00 median 7.00 | Matchbook 8.20
    comment: Giddyupadingdong is a consistent sort who was third three starts back and has finished no worse than seventh in his last five, returning after 17 days and having run over today's trip.
    DATA: model 14.6% | style Held up (led 3% of runs) | runs in data 6 | last 3: 16 Jun Stratford Hurdle 16.3f Good 3/12; 15 Jul Uttoxeter Hurdle 15.8f Good 6/12; 16 Nov Plumpton Hurdle 16f Good To Soft 7/8
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 78, 10 lb below field average; Trainer 0 wins from 17 runs, last 14 days; Last-run finishing speed -3.8% vs that field (faded)
- Mach Ten (hrs_34471843) | 5yo G | 148lb | OR 80 | draw 0 | jockey Bryan Carver | trainer Syd Hosie (14d 1/6) | headgear t | last run 342 days | form /88P9- | MARKET 11.3% | 09:00 median 8.00 | Matchbook 8.80
    comment: The main risk is fitness after 342 days off.
    DATA: model 10.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 80, 8 lb below field average; Returns from a 342-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Look Don't Stare (hrs_58844009) | 4yo G | 157lb | OR 89 | draw 0 | jockey Isabelle Ryder(5) | trainer Harriet Dickin (14d 0/1) | headgear - | last run 42 days | form 997-78 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 22.00
    comment: Look Don't Stare is hard to fancy, with finishes of eighth last time out, seventh, seventh, ninth and ninth in his last five starts and yet to win in that spell.
    DATA: model 2.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 11 Apr Chepstow Hurdle 16.1f Good To Soft 7/7; 9 Oct Chepstow Hurdle 16.1f Good To Soft 7/10; 22 Oct Ffos Las Hurdle 16f Soft 8/10
    DATA against: Last-run finishing speed -7.5% vs that field (faded); Poor recent finishing positions

## 3:23 Wincanton | race_id rac_32306424384 | ServiceNow 'National Hunt' Novices' Handicap Hurdle Race
Hurdle | Class 5 | 3m0f150y | going Good To Firm | Turf | 6 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Black Dakota (hrs_57654415) | 7yo G | 158lb | OR 95 | draw 0 | jockey Robbie David(5) | trainer Daisy Hitchins (14d 0/7) | headgear p | last run 18 days | form 464352 | MARKET 27.5% | 09:00 median 3.25 | Matchbook 3.50 | CHECK (skip line 3.09)
    comment: The main risk is that he's yet to win in his last six starts and carries 158 lb off 95.
    DATA: model 36.3% | style Held up (led 4% of runs) | runs in data 7 | last 3: 3 Oct Fontwell Hurdle 17.7f Good 3/8; 29 Oct Stratford Hurdle 18.5f Good To Soft 5/11 fig 89; 15 Nov Fontwell Hurdle 21.5f Soft 2/8 fig 91
    DATA for: Best recent form figure 91, 6 lb above field average; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Of Corse I Can (hrs_27040510) | 9yo G | 142lb | OR 78 | draw 0 | jockey Bradley Harris(3) | trainer Neil Mulholland (14d 0/17) | headgear p | last run 17 days | form 554121 | MARKET 20.8% | 09:00 median 4.50 | Matchbook 4.50
    DATA: model 12.7% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 6 Sep Fontwell Chase 26f Good 1/6; 3 Oct Fontwell Chase 26f Good 2/4; 16 Nov Plumpton Hurdle 25f Good To Soft 1/7 fig 75
    DATA for: Last-run finishing speed +3.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average
    DATA against: Best recent form figure 75, 10 lb below field average; Official rating 78, 12 lb below field average; Trainer 0 wins from 17 runs, last 14 days
- Daring To Dream (hrs_50841924) | 5yo M | 142lb | OR 76 | draw 0 | jockey Isabelle Ryder(5) | trainer Harriet Dickin (14d 0/1) | headgear ht | last run 30 days | form -84435 | MARKET 20.6% | 09:00 median 4.50 | Matchbook 4.60
    comment: Daring To Dream is winless in her last five, finishing fifth last time out, with a third two starts back her best effort, so she is hard to fancy under 142 lb off an official mark of 76.
    DATA: model 16.5% | style Held up (led 4% of runs) | runs in data 9 | last 3: 4 Sep Bangor-on-Dee Hurdle 16.7f Good 4/4; 19 Oct Plumpton Hurdle 16f Good 3/6 fig 73; 3 Nov Lingfield Hurdle 16f Good 5/9 fig 79
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 79, 6 lb below field average; Official rating 76, 14 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Saint Invictus (hrs_49578025) | 5yo G | 168lb | OR 105 | draw 0 | jockey Ciaran O'Shea(7) | trainer Syd Hosie (14d 1/6) | headgear - | last run 29 days | form 57-076 | MARKET 19.4% | 09:00 median 4.50 | Matchbook 5.10
    comment: The risk is a winless run in his last five starts, with finishes of seventh and seventh in that spell, while he carries 168 lb off 105.
    DATA: model 4.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 10 Oct Chepstow Hurdle 19.5f Good To Soft 12/13; 23 Oct Cheltenham Hurdle 20f Good To Soft 7/7; 4 Nov Chepstow Hurdle 19.5f Good To Soft 6/14 fig 97
    DATA for: Best recent form figure 97, 12 lb above field average; Official rating 105, 15 lb above field average; Last-run finishing speed +3.1% vs that field (finished strongly)
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 14 lb more than average
- Lacrima (hrs_45920595) | 5yo G | 166lb | OR 103 | draw 0 | jockey Nathan Andrews(10) | trainer Nick Scholfield (14d 0/11) | headgear tb | last run 23 days | form 451455 | MARKET 6.4% | 09:00 median 11.00 | Matchbook 19.50
    comment: Lacrima won four starts back and has been consistent since, finishing a fourth, then a fifth, then a fifth last time out, and he returns after 23 days off.
    DATA: model 20.4% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 10 Jul Worcester Hurdle 20f Good 4/5; 22 Sep Warwick Hurdle 26f Good To Firm 5/5; 10 Nov Lingfield Hurdle 23f Good 5/5
    DATA for: Official rating 103, 13 lb above field average
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Last-run finishing speed -16.8% vs that field (faded); Carries 12 lb more than average
- Great d'Ange (hrs_22907164) | 10yo G | 147lb | OR 84 | draw 0 | jockey Liam Harrison | trainer Alexander Gibbons (14d 0/0) | headgear tb | last run 35 days | form 92266P | MARKET 5.2% | 09:00 median 15.00 | Matchbook 22.00
    comment: Without a win in his last six, Great d'Ange still showed enough with a second four starts back and another second five starts back, and he has run over today's trip and on this going.
    DATA: model 9.9% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 22 Aug Newton Abbot Chase 25.8f Good To Firm 6/6; 18 Sep Newton Abbot Chase 25.8f Good 6/7; 29 Oct Stratford Chase 22.5f Good To Soft PU/6
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 84, 6 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs; Aged 10, older than most of this field
