# Card review packet: Taunton, 2026-12-10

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


## 12:35 Taunton | race_id rac_32307115893 | King's College EBF Fillies' Junior 'National Hunt' Hurdle Race (£50,000 Cheltenham Bonus Qualifier) (GBB Race)
Hurdle | Class 4 | 2m0f104y | going Good To Firm | Turf | 4 runners | rating band - | age 3yo
DATA pace: Unclear - Running styles known for only 1 of 4 runners.
- Hera d'Inor (hrs_17395612612) | 3yo F | 161lb | OR - | draw 0 | jockey Rex Dingle | trainer Warren Greatrex (14d 3/15) | headgear - | wind surgery | last run 21 days | form 1 | MARKET 57.9% | 09:00 median 1.57 | Matchbook 1.63
    DATA: model 34.0% | style Unknown | runs in data 1 | last 3: 19 Nov Warwick Hurdle 16f Soft 1/4 fig 73
    DATA for: Trainer 20% wins (3/15), last 14 days; Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Catch Your Dreams (hrs_17396171660) | 3yo F | 154lb | OR - | draw 0 | jockey Harry Reed | trainer Harry Derham (14d 4/27) | headgear - | last run - days | form - | MARKET 20.8% | 09:00 median 3.75 | Matchbook 5.20
    comment: Unraced and unexposed, Catch Your Dreams makes her debut with no form to assess, so there's plenty of scope for improvement. She carries 154 lb, and she's one to learn from rather than judge on this first look.
    DATA: model 26.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mighty Mouse (hrs_17396716106) | 3yo F | 154lb | OR - | draw 0 | jockey Chad Bament(5) | trainer Jeremy Scott (14d 0/10) | headgear - | last run - days | form - | MARKET 20.3% | 09:00 median 4.50 | Matchbook 4.70
    comment: Mighty Mouse is unraced and makes her debut, so she is completely unexposed with no form to judge her on, and any improvement is there to be found. She carries 154 lb.
    DATA: model 26.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Poppy's Mist (hrs_17394610289) | 3yo F | 154lb | OR - | draw 0 | jockey Sean Houlihan | trainer Mitchell Hunt & Tim Vaughan (14d 0/5) | headgear - | last run 7 days | form 7U | MARKET 1.0% | 09:00 median 101.00 | Matchbook 90.00
    DATA: model 13.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 11 Nov Warwick NH Flat 16f Good 7/7 fig 90; 3 Dec Wincanton Hurdle 15f Good To Firm UR/6
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 1 jumps runs

## 1:05 Taunton | race_id rac_32307117830 | St Austell Brewery Novices' Hurdle Race (£50,000 Cheltenham Bonus Qualifier) (GBB Race)
Hurdle | Class 4 | 2m0f104y | going Good To Firm | Turf | 7 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Great Dance (hrs_57845473) | 5yo M | 147lb | OR 109 | draw 0 | jockey Lorcan Williams | trainer Chester Williams (14d 1/4) | headgear p (1st time) | last run 36 days | form 34-253 | MARKET 68.4% | 09:00 median 1.33 | Matchbook 1.35
    DATA: model 52.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 4 May Warwick Hurdle 16f Good 2/13; 10 Oct Chepstow Hurdle 19.5f Good To Soft 5/13; 4 Nov Chepstow Chase 19.5f Good 3/8 fig 105
    DATA for: Good recent finishing positions; First-time headgear
- Mighty Mass (hrs_60310761) | 6yo G | 154lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/30) | headgear - | last run 293 days | form 2- | MARKET 17.6% | 09:00 median 4.50 | Matchbook 5.90
    DATA: model 13.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Feb Exeter NH Flat 16.7f Heavy 2/6
    DATA for: Last-run finishing speed +3.6% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 30 runs, last 14 days; Returns from a 293-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Orchard (hrs_44199162) | 4yo G | 154lb | OR - | draw 0 | jockey Craig Nichol | trainer Warren Greatrex (14d 3/15) | headgear h | last run 10 days | form P7 | MARKET 7.0% | 09:00 median 12.00 | Matchbook 14.50
    DATA: model 6.7% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 7 Oct Nottingham Flat 10.2f Good To Soft 5/13; 15 Nov Fontwell Hurdle 17.5f Soft PU/13; 30 Nov Plumpton Hurdle 16f Good To Soft 7/9 fig 104
    DATA for: Trainer 20% wins (3/15), last 14 days
    DATA against: Pulled up in 1 of its last 2 jumps runs
- Gaelic Storm (hrs_17396030855) | 7yo G | 154lb | OR - | draw 0 | jockey Bryan Carver | trainer Chris Honour (14d 0/5) | headgear - | last run - days | form - | MARKET 2.8% | 09:00 median 34.00 | Matchbook 48.00
    DATA: model 9.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Thunderous Sea (hrs_61750164) | 5yo G | 154lb | OR - | draw 0 | jockey Ben Godfrey | trainer Nigel Hawke (14d 0/8) | headgear t | wind surgery | last run 37 days | form 86-8 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 90.00
    DATA: model 5.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 25 Mar Hereford NH Flat 16.2f Good 8/9; 9 Apr Taunton NH Flat 16.5f Good 6/7; 3 Nov Lingfield NH Flat 16f Standard / Slow 8/8 fig 99
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; First run over hurdles in our data
- West Hill Rosie (hrs_61110924) | 4yo F | 147lb | OR - | draw 0 | jockey Jack Stenhouse(7) | trainer Seamus Mullins (14d 2/8) | headgear - | last run 26 days | form 0-P0 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 200.00
    DATA: model 5.7% | style Held up (led 4% of runs) | runs in data 9 | last 3: 28 Aug Ffos Las Flat 8f Good To Soft 7/8; 26 Oct Hereford Hurdle 16f Good To Firm PU/12; 14 Nov Windsor Hurdle 16f Good 11/14
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 2 runs; Pulled up in 1 of its last 2 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Finisk Wings (hrs_17393890619) | 6yo G | 154lb | OR - | draw 0 | jockey Rex Dingle | trainer Jimmy Frost (14d 0/2) | headgear - | last run 6 days | form FPF/0 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 5.8% | style Unknown | runs in data 1 | last 3: 4 Dec Exeter Hurdle 16.5f Good 10/14
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 1:35 Taunton | race_id rac_32307119767 | Jim Woodborne & Colin Dyer Memorial Novices' Handicap Hurdle Race
Hurdle | Class 5 | 2m0f104y | going Good To Firm | Turf | 8 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Jerseygeordie is the only habitual front-runner and may be allowed an easy lead.
- Crest of Arms (hrs_56559447) | 4yo G | 168lb | OR 100 | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 4/21) | headgear t | last run 7 days | form P-2322 | MARKET 50.5% | 09:00 median 1.80 | Matchbook 1.85
    comment: Crest of Arms arrives in cracking nick, runner-up last time out and again two starts back, with a third three starts back, and he's back quickly after just seven days.
    DATA: model 20.2% | style Held up (led 4% of runs) | runs in data 6 | last 3: 22 May Worcester Hurdle 16f Good 3/9; 5 Nov Plumpton Hurdle 16f Good 2/4 fig 96; 3 Dec Wincanton Hurdle 15f Good To Firm 2/6 fig 105
    DATA for: Best recent form figure 105, 22 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 100, 11 lb above field average; Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 12 lb more than average
- Louie The Legend (hrs_42554225) | 4yo G | 154lb | OR 86 | draw 0 | jockey Jamie Brace(5) | trainer Shaun Lycett (14d 0/1) | headgear p (1st time) | last run 10 days | form 55-369 | MARKET 11.5% | 09:00 median 7.00 | Matchbook 9.00
    comment: Louie The Legend is winless in his last five, with a ninth last time out following a sixth two starts back, though a third three starts back shows he can get closer.
    DATA: model 11.9% | style Prominent (led 23% of runs) | runs in data 10 | last 3: 15 Jun Chepstow Flat 10f Good 9/9; 15 Jul Uttoxeter Hurdle 15.8f Good 9/12; 30 Nov Wolverhampton (AW) Flat 9.5f Standard 10/12 fig 31
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions
- Devon Dude (hrs_39768624) | 6yo G | 166lb | OR 98 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/30) | headgear - | last run 259 days | form P67PP- | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.80
    comment: The main risk is a yard going 0/30 lately.
    DATA: model 11.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 20 Jan Leicester Chase 22.7f Heavy 7/9; 22 Feb Hereford Hurdle 21.7f Soft PU/7; 26 Mar Chepstow Hurdle 23.6f Good To Soft PU/15
    DATA for: Official rating 98, 9 lb above field average
    DATA against: Trainer 0 wins from 30 runs, last 14 days; Poor recent finishing positions; Carries 10 lb more than average; Returns from a 259-day break; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 2 of its last 3 jumps runs
- Jerseygeordie (hrs_59895766) | 3yo G | 153lb | OR 100 | draw 0 | jockey Calum Hogan(5) | trainer Harry Derham (14d 4/27) | headgear tp (1st time) | last run 45 days | form 323 | MARKET 9.1% | 09:00 median 8.50 | Matchbook 12.00
    comment: Jerseygeordie is consistent, finishing third last time out, a second two starts back and a third three starts back, and he has run over today's trip and going before.
    DATA: model 26.0% | style Leader (led 54% of runs) | runs in data 6 | last 3: 7 Sep Newton Abbot Hurdle 16.8f Good 3/7; 29 Sep Sedgefield Hurdle 16.8f Good 2/7; 26 Oct Hereford Hurdle 16f Good To Firm 3/8 fig 86
    DATA for: Official rating 100, 11 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly); Good recent finishing positions; First-time headgear; Pace: may get an uncontested lead
    DATA against: Recent figures 14 lb below its current mark (looks high in the weights)
- Thepassingcyclone (hrs_61046657) | 6yo G | 167lb | OR 99 | draw 0 | jockey Sean Houlihan | trainer Dominic Ffrench Davis (14d 0/2) | headgear - | wind surgery | last run 43 days | form 6-U537 | MARKET 7.0% | 09:00 median 11.00 | Matchbook 15.50
    comment: Thepassingcyclone was beaten into seventh last time, though he was third two starts back and has run over today's trip.
    DATA: model 12.4% | style Held up (led 8% of runs) | runs in data 6 | last 3: 10 Sep Worcester Hurdle 16f Good 5/12; 3 Oct Fontwell Hurdle 17.7f Good 3/11; 28 Oct Huntingdon Hurdle 16f Good 7/9 fig 88
    DATA for: Best recent form figure 88, 5 lb above field average; Official rating 99, 10 lb above field average
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Carries 11 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Happy Chandler (hrs_36137234) | 5yo G | 156lb | OR 88 | draw 0 | jockey Harry Reed | trainer Michael Blake (14d 0/1) | headgear b | last run 28 days | form 5437 | MARKET 4.6% | 09:00 median 19.00 | Matchbook 23.00
    comment: Happy Chandler has been consistent without a win, finishing third two starts back and fourth three starts back, and he has run over today's trip and going before.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 7 Sep Newton Abbot Hurdle 16.8f Good 4/6; 28 Sep Newton Abbot Hurdle 16.8f Good 3/6; 12 Nov Hereford Hurdle 16f Good To Firm 7/9 fig 75
    DATA against: Best recent form figure 75, 8 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Last-run finishing speed -3.0% vs that field (faded)
- Future Times (hrs_30765154) | 6yo G | 142lb | OR 69 | draw 0 | jockey Jack Stenhouse(7) | trainer Gordon Edwards (14d 0/0) | headgear p | last run 14 days | form 4808-6 | MARKET 4.2% | 09:00 median 19.00 | Matchbook 26.00
    comment: Future Times is winless in his last five, with a sixth last time out, an eighth two starts back and an eighth four starts back, so he is hard to fancy.
    DATA: model 5.2% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 7 Apr Exeter Hurdle 21.6f Good 11/13; 22 Apr Taunton Hurdle 19f Good 8/10; 26 Nov Taunton Hurdle 19f Good To Firm 6/10 fig 59
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 59, 24 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Official rating 69, 20 lb below field average; Poor recent finishing positions
- Freddie Fleetfoot (hrs_29212582) | 8yo G | 142lb | OR 69 | draw 0 | jockey Lilly Pinchin | trainer Carroll Gray (14d 0/1) | headgear - | last run 14 days | form 22-P7P | MARKET 1.7% | 09:00 median 41.00 | Matchbook 75.00
    comment: Winless in his last five and pulled up last time out, Freddie Fleetfoot is hard to fancy, with a seventh and another pulled up before that.
    DATA: model 5.3% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 15 Jan Wincanton Hurdle 15.2f Heavy 6/13; 3 Oct Fontwell Hurdle 19.1f Good 7/9; 26 Nov Taunton Hurdle 19f Good To Firm PU/10
    DATA for: Carries 14 lb less than average
    DATA against: Official rating 69, 20 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 3 jumps runs

## 2:05 Taunton | race_id rac_32307121704 | Prestige Travel With Dave Criddle Travel Handicap Hurdle Race
Hurdle | Class 3 | 2m3f1y | going Good To Firm | Turf | 7 runners | rating band 0-130 | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Fidendum, Lightning Flash, Ellerton). A contested lead should set things up for horses coming from behind.
- Lightning Flash (hrs_37686894) | 6yo G | 158lb | OR 110 | draw 0 | jockey Amber Jackson-Fennell(7) | trainer Nigel & Willy Twiston-Davies (14d 5/30) | headgear - | last run 7 days | form -34161 | MARKET 28.9% | 09:00 median 3.00 | Matchbook 3.45 | CHECK (skip line 2.85)
    comment: Lightning Flash heads here in fine heart, a winner last time out and again three starts back, and he's back quickly after just seven days, having run over today's trip and going before. The main risk is the 158 lb burden, a hefty weight to carry.
    DATA: model 12.4% | style Leader (led 29% of runs) | runs in data 6 | last 3: 25 Oct Market Rasen Hurdle 16.5f Good To Soft 1/6 fig 110; 12 Nov Hereford Hurdle 21.5f Good To Firm 6/7 fig 101; 3 Dec Market Rasen Hurdle 16.5f Good To Soft 1/6 fig 115
    DATA for: Best recent form figure 115, 6 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: likely to be taken on for the lead
- Dakota Star (hrs_57909600) | 4yo G | 161lb | OR 113 | draw 0 | jockey Jack Stenhouse(7) | trainer Philip Hobbs & Johnson White (14d 4/23) | headgear t | last run 35 days | form 331-9 | MARKET 20.5% | 09:00 median 4.33 | Matchbook 4.60
    comment: Dakota Star was beaten into ninth last time out after a win two starts back, and a 35-day absence does little to help his case.
    DATA: model 22.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 9 Mar Taunton Hurdle 16.5f Good 3/8; 22 Mar Exeter Hurdle 16.7f Good 1/9; 5 Nov Newbury Hurdle 16.5f Good To Soft 9/16 fig 108
    DATA for: Good recent finishing positions; Pace: a contested lead should suit its hold-up style
- Fidendum (hrs_40942118) | 7yo G | 168lb | OR 120 | draw 0 | jockey Nick Slatter(3) | trainer David Killahena & Graeme McPherson (14d 0/10) | headgear ht | last run 17 days | form 131262 | MARKET 16.5% | 09:00 median 5.50 | Matchbook 5.80
    comment: Fidendum arrives in good heart, second last time out, 17 days ago, and a winner four starts back, with two wins in his last six and experience of today's trip and going.
    DATA: model 27.2% | style Leader (led 72% of runs) | runs in data 7 | last 3: 15 Aug Perth Hurdle 16.2f Good 2/8; 31 Oct Ascot Hurdle 19.5f Good To Firm 6/9 fig 113; 23 Nov Huntingdon Hurdle 19.5f Good 2/10 fig 119
    DATA for: Best recent form figure 119, 10 lb above field average; Official rating 120, 10 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 10 lb more than average; Pace: likely to be taken on for the lead
- Ellerton (hrs_34788572) | 6yo G | 153lb | OR 105 | draw 0 | jockey Lorcan Williams | trainer Joe Tizzard (14d 4/21) | headgear t | last run 7 days | form 2P1233 | MARKET 16.2% | 09:00 median 5.50 | Matchbook 6.00
    comment: Ellerton arrives in solid recent form, third last time out and third again two starts back, but he is winless since scoring four starts back, and a quick seven-day turnaround plus 153 lb makes him hard to fancy.
    DATA: model 7.6% | style Leader (led 23% of runs) | runs in data 7 | last 3: 7 Sep Newton Abbot Hurdle 16.8f Good 2/4; 28 Sep Newton Abbot Hurdle 21.6f Good 3/4; 3 Dec Wincanton Hurdle 20f Good To Firm 3/4 fig 103
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 5 lb less than average
    DATA against: Best recent form figure 103, 6 lb below field average; Official rating 105, 5 lb below field average; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Bandjo (hrs_58195515) | 4yo G | 160lb | OR 112 | draw 0 | jockey Robert Dunne | trainer Georgina Nicholls (14d 0/8) | headgear p (1st time) | last run 18 days | form 05-884 | MARKET 9.2% | 09:00 median 10.00 | Matchbook 10.00
    comment: The risk is 160 lb, a big burden for a gelding yet to win in his last five starts.
    DATA: model 12.6% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 29 Mar Ascot Hurdle 15.7f Good 5/10; 2 Nov Plumpton Hurdle 20.5f Good 8/12 fig 108; 22 Nov Exeter Hurdle 16.5f Good 4/6 fig 105
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Arms Park (hrs_56961765) | 5yo G | 153lb | OR 105 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/30) | headgear - | last run 14 days | form 31-P43 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 15.00
    comment: The main risk is a stable struggling at 0/30 over the last 14 days.
    DATA: model 9.8% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 7 Oct Sedgefield Hurdle 16.8f Good PU/9; 22 Oct Ffos Las Hurdle 16f Soft 4/11 fig 101; 26 Nov Taunton Hurdle 16.5f Good To Firm 3/6 fig 103
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 103, 6 lb below field average; Official rating 105, 5 lb below field average; Trainer 0 wins from 30 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Martin's Denuo (hrs_54678442) | 4yo G | 154lb | OR 106 | draw 0 | jockey Ellis Collier(5) | trainer David Pipe (14d 1/19) | headgear ht | wind surgery | last run 10 days | form 1142PU | MARKET 1.4% | 09:00 median 67.00 | Matchbook 80.00
    comment: Martin's Denuo won twice in his last six starts, a first five starts back and another six back, but he unseated last time out and was pulled up the run before that.
    DATA: model 7.7% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 6 Sep Fontwell Chase 21.6f Good 2/3; 25 Sep Worcester Chase 20f Good PU/12; 30 Nov Plumpton Chase 17f Good To Soft UR/6
    DATA against: Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs; First run over hurdles in our data

## 2:35 Taunton | race_id rac_32307123641 | Sandals & Jetset With Dave Criddle Travel Handicap Hurdle Race
Hurdle | Class 5 | 2m7f198y | going Good To Firm | Turf | 10 runners | rating band 0-100 | age 3yo+
DATA pace: Even - Two likely leaders (Diamond Days, Anothermanicmonday). A fair, even gallop is most likely.
- Black Dakota (hrs_57654415) | 7yo G | 175lb | OR 95 | draw 0 | jockey Robbie David(5) | trainer Daisy Hitchins (14d 1/5) | headgear p | last run 7 days | form 643521 | MARKET 28.6% | 09:00 median 3.00 | Matchbook 3.30 | CHECK (skip line 2.85)
    comment: Black Dakota arrives a last-time-out winner, with a second two starts back, and he's only seven days since that success, so he should be fit and sharp. He has run over today's trip and going before, though 175 lb is a hefty burden and the main risk.
    DATA: model 13.5% | style Held up (led 5% of runs) | runs in data 8 | last 3: 29 Oct Stratford Hurdle 18.5f Good To Soft 5/11 fig 89; 15 Nov Fontwell Hurdle 21.5f Soft 2/8 fig 91; 3 Dec Wincanton Hurdle 24.5f Good To Firm 1/6 fig 93
    DATA for: Best recent form figure 93, 12 lb above field average; Official rating 95, 14 lb above field average; Trainer 20% wins (1/5), last 14 days; Last-run finishing speed +3.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 20 lb more than average
- Diamond Days (hrs_46449795) | 6yo G | 155lb | OR 82 | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 4/21) | headgear - | wind surgery | last run 30 days | form 5P-4F6 | MARKET 17.6% | 09:00 median 4.50 | Matchbook 5.70
    comment: Diamond Days is winless in recent starts, with a sixth last time out following a fall, and a fourth three starts back is his best finish of late.
    DATA: model 17.2% | style Leader (led 29% of runs) | runs in data 5 | last 3: 15 Oct Fontwell Hurdle 17.5f Good To Soft 4/9 fig 84; 2 Nov Plumpton Chase 20f Good F/9; 10 Nov Lingfield Hurdle 16f Good 6/9 fig 72
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Anothermanicmonday (hrs_52772209) | 6yo G | 147lb | OR 74 | draw 0 | jockey Sean Houlihan | trainer Susan Gardner (14d 1/6) | headgear - | last run 14 days | form -571P3 | MARKET 16.9% | 09:00 median 5.00 | Matchbook 5.70
    comment: On the plus side, he was third last time out, only 14 days ago, and has run over today's trip and going.
    DATA: model 6.1% | style Leader (led 57% of runs) | runs in data 7 | last 3: 21 Oct Fontwell Hurdle 21.5f Soft 1/7 fig 73; 16 Nov Plumpton Hurdle 25f Good To Soft PU/7; 26 Nov Taunton Hurdle 24f Good To Firm 3/8 fig 72
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 73, 8 lb below field average; Official rating 74, 7 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Dalcassian Girl (hrs_49578200) | 6yo M | 149lb | OR 76 | draw 0 | jockey Bryan Carver | trainer Chris Honour (14d 0/5) | headgear - | last run 14 days | form 62-4P2 | MARKET 12.3% | 09:00 median 7.45 | Matchbook 7.40
    comment: Runner-up last time out and just 14 days ago, Dalcassian Girl is fit and has run over today's trip and going, though she's yet to win in her last five and was pulled up two starts back.
    DATA: model 5.7% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 29 Oct Ffos Las Hurdle 16f Heavy 4/7; 14 Nov Windsor Hurdle 20f Good PU/11; 26 Nov Taunton Hurdle 24f Good To Firm 2/8 fig 73
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 73, 8 lb below field average; Official rating 76, 5 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Jefe Triunfo (hrs_35580734) | 7yo G | 167lb | OR 94 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 4/16) | headgear p | last run 24 days | form -54130 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 13.00
    comment: The risk is an unplaced effort last time out, plus 167 lb.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 20 Sep Plumpton Hurdle 25f Good 1/6; 3 Oct Fontwell Hurdle 21.7f Good 3/4; 16 Nov Plumpton Hurdle 20.5f Good To Soft 10/12
    DATA for: Official rating 94, 13 lb above field average; Trainer 25% wins (4/16), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -8.7% vs that field (faded); Carries 12 lb more than average
- Makinbecon (hrs_41378393) | 6yo G | 154lb | OR 81 | draw 0 | jockey Robert Dunne | trainer Barry Murphy (14d 0/7) | headgear tp | last run 14 days | form 1665P4 | MARKET 7.3% | 09:00 median 12.00 | Matchbook 13.00
    comment: Fourth last time out and fresh enough after 14 days, Makinbecon has run over today's trip and going before, but he has only one win in his last six, six starts back, and was pulled up two starts back.
    DATA: model 16.9% | style Midfield (led 5% of runs) | runs in data 13 | last 3: 7 Sep Newton Abbot Hurdle 21.6f Good 5/8; 11 Oct Chepstow Hurdle 19.5f Good To Soft PU/13; 26 Nov Taunton Hurdle 24f Good To Firm 4/8 fig 78
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Jack's A Legend (hrs_18582249) | 11yo G | 156lb | OR 83 | draw 0 | jockey Miss Imogen Mathias(7) | trainer John & Rhys Flint (14d 0/2) | headgear tb (1st time) | last run 22 days | form 7403PP | MARKET 4.4% | 09:00 median 15.00 | Matchbook 29.00
    comment: The main risk is two pulled-up efforts in his last two outings, while he remains without a win in recent starts.
    DATA: model 17.9% | style Held up (led 5% of runs) | runs in data 7 | last 3: 17 Oct Stratford Chase 22.5f Good 3/7 fig 85; 28 Oct Huntingdon Chase 23.5f Good PU/6; 18 Nov Ffos Las Chase 24f Good To Soft PU/15
    DATA for: Best recent form figure 85, 4 lb above field average; First-time headgear
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs; First run over hurdles in our data; Aged 11, older than most of this field
- Katana (hrs_40553604) | 6yo G | 162lb | OR 89 | draw 0 | jockey Adam Wedge | trainer Robert Stephens (14d 0/4) | headgear - | last run 13 days | form 635-27 | MARKET 3.1% | 09:00 median 26.00 | Matchbook 34.00
    comment: Katana is yet to win in his last five starts, but a second two starts back and a third four starts back show he's capable at this level, and he's fresh from a 13-day break and has run over today's trip.
    DATA: model 2.4% | style Held up (led 3% of runs) | runs in data 6 | last 3: 26 Oct Kempton (AW) Flat 12f Standard / Slow 8/9 fig 47; 2 Nov Wolverhampton (AW) Flat 9.5f Standard 9/10 fig 36; 27 Nov Southwell (AW) Flat 16.5f Standard 10/13 fig 42
    DATA for: Official rating 89, 8 lb above field average
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Poor recent finishing positions; Carries 7 lb more than average
- Talap (hrs_19709403) | 9yo G | 147lb | OR 74 | draw 0 | jockey Jack Stenhouse(7) | trainer Gordon Edwards (14d 0/0) | headgear p | last run 287 days | form 7P025- | MARKET 1.3% | 09:00 median 51.00 | Matchbook 90.00
    comment: Carrying 147 lb off 74 doesn't help.
    DATA: model 8.5% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 15 Jan Wincanton Hurdle 15.2f Heavy 10/13; 12 Feb Taunton Hurdle 19f Heavy 2/10; 26 Feb Taunton Hurdle 19f Good To Soft 5/9
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 74, 7 lb below field average; Last-run finishing speed -5.4% vs that field (faded); Returns from a 287-day break
- Poet's Reflection (hrs_16929052) | 11yo M | 142lb | OR 63 | draw 0 | jockey Ben Godfrey | trainer Linda Blackford (14d 1/2) | headgear p | last run 247 days | form P0977- | MARKET 0.9% | 09:00 median 81.00 | Matchbook 180.00
    comment: Poet's Reflection is hard to fancy: she was seventh last time out, and a seventh two starts back, with a pulled up five starts back, and she returns after 247 days off.
    DATA: model 4.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 6 Mar Exeter Hurdle 18.5f Good To Soft 9/11; 24 Mar Taunton Hurdle 23.9f Good 7/10; 7 Apr Exeter Chase 19.2f Good 7/10
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 63, 18 lb below field average; Last-run finishing speed -2.6% vs that field (faded); Poor recent finishing positions; Returns from a 247-day break; Aged 11, older than most of this field

## 3:05 Taunton | race_id rac_32307125578 | Christmas Sparkle Mares' Handicap Hurdle Race
Hurdle | Class 5 | 2m3f1y | going Good To Firm | Turf | 7 runners | rating band 0-105 | age 3yo+
DATA pace: Lone leader - Leave Her To Me is the only habitual front-runner and may be allowed an easy lead.
- Barafundle Bay (hrs_37275357) | 5yo M | 152lb | OR 84 | draw 0 | jockey Mr J. J. Murphy-Knight(7) | trainer Christian Williams (14d 2/20) | headgear - | last run 26 days | form 780411 | MARKET 26.1% | 09:00 median 3.25 | Matchbook 3.75 | CHECK (skip line 3.09)
    comment: Barafundle Bay arrives in cracking form, a winner last time out and again two starts back, and she has run over today's trip and going before after a fair 26-day break. The main risk is the 152 lb she carries, with her official mark of 84 likely to be tested.
    DATA: model 20.6% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 22 Sep Warwick Hurdle 19f Good To Firm 4/6; 13 Oct Hereford Hurdle 19.7f Good To Firm 1/7; 14 Nov Windsor Hurdle 20f Good 1/11 fig 84
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Freddiemissmolli (hrs_48112183) | 6yo M | 146lb | OR 78 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/30) | headgear - | last run 24 days | form U0-643 | MARKET 16.1% | 09:00 median 5.50 | Matchbook 5.90
    comment: Freddiemissmolli arrives in improving shape, third last time out and a fourth two starts back after 24 days off, yet she is still winless in her last five and carries 146 lb.
    DATA: model 7.1% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 20 May Ffos Las Hurdle 20f Good To Soft 6/7; 9 Oct Chepstow Hurdle 16.1f Good To Soft 4/8; 16 Nov Plumpton Hurdle 16f Good To Soft 3/8 fig 77
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Best recent form figure 77, 8 lb below field average; Official rating 78, 9 lb below field average; Trainer 0 wins from 30 runs, last 14 days
- Yanka Blue (hrs_53359033) | 5yo M | 143lb | OR 75 | draw 0 | jockey Robert Dunne | trainer Barry Murphy (14d 0/7) | headgear - | last run 8 days | form 443942 | MARKET 15.5% | 09:00 median 5.50 | Matchbook 6.40
    comment: Yanka Blue is winless in her last six, though a second last time out, only eight days ago, shows she is in good heart, and she has run over today's trip and going.
    DATA: model 7.8% | style Prominent (led 38% of runs) | runs in data 14 | last 3: 29 Oct Stratford Hurdle 18.5f Good To Soft 9/11 fig 68; 3 Nov Sedgefield Hurdle 20f Good 4/5 fig 82; 2 Dec Catterick Hurdle 15.5f Good 2/8 fig 82
    DATA for: Recent figures 7 lb above its current mark (looks well handicapped); Carries 12 lb less than average
    DATA against: Official rating 75, 12 lb below field average
- Reel Orange (hrs_412694800) | 7yo M | 167lb | OR 99 | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 4/21) | headgear tp | last run 30 days | form -21414 | MARKET 14.9% | 09:00 median 6.00 | Matchbook 6.40
    comment: Reel Orange has won twice in her last five starts, taking a first two starts back and another four starts back, and she was a fourth last time out after 30 days off.
    DATA: model 24.3% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 27 May Newton Abbot Hurdle 18.5f Good 4/9; 9 Oct Chepstow Hurdle 16.1f Good To Soft 1/8; 10 Nov Lingfield Hurdle 19.5f Good 4/5
    DATA for: Official rating 99, 12 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -6.6% vs that field (faded); Carries 12 lb more than average
- Leave Her To Me (hrs_30738134) | 8yo M | 168lb | OR 100 | draw 0 | jockey Nick Slatter(3) | trainer David Killahena & Graeme McPherson (14d 0/10) | headgear - | last run 27 days | form P-6271 | MARKET 10.4% | 09:00 median 8.50 | Matchbook 9.40
    comment: Leave Her To Me arrives in good heart after winning last time out, 27 days ago, and has run over today's trip before, though a seventh two starts back is a small blemish.
    DATA: model 20.5% | style Leader (led 38% of runs) | runs in data 4 | last 3: 5 Sep Stratford Hurdle 22f Good 2/9; 8 Oct Market Rasen Hurdle 23.1f Good 7/8; 13 Nov Sedgefield Hurdle 21f Good 1/4 fig 98
    DATA for: Best recent form figure 98, 13 lb above field average; Official rating 100, 13 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 13 lb more than average; Aged 8, older than most of this field
- Rhythm of Life (hrs_50402401) | 5yo M | 163lb | OR 95 | draw 0 | jockey Harry Reed | trainer Nick Scholfield (14d 0/8) | headgear - | last run 7 days | form 344442 | MARKET 10.0% | 09:00 median 8.50 | Matchbook 9.80
    comment: Rhythm of Life arrives sharp after a second last time out, just seven days ago, and has run over today's trip before. Yet to win in her last six, she's finished fourth in four of the previous five, and 163 lb is the main risk.
    DATA: model 14.5% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 2 Oct Hexham Hurdle 16.2f Good 4/6; 6 Oct Huntingdon Hurdle 19.6f Good 4/5; 3 Dec Leicester Hurdle 20.5f Soft (g/s Places (straight) Good, G/f Places (r)) 2/3 fig 95
    DATA for: Best recent form figure 95, 10 lb above field average; Official rating 95, 8 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 8 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs
- Ashpriors (hrs_59710798) | 4yo F | 148lb | OR 80 | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 4/23) | headgear h | last run 15 days | form 07F-89 | MARKET 7.0% | 09:00 median 13.00 | Matchbook 14.00
    comment: Ashpriors is hard to fancy, having finished ninth last time out, an eighth two starts back and a faller three starts back, so she is winless in her last five outings.
    DATA: model 5.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 23 Mar Wincanton Hurdle 15.2f Good F/12; 3 Nov Lingfield Hurdle 16f Good 8/9 fig 70; 25 Nov Hereford Hurdle 16f Good 9/11 fig 75
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 75, 10 lb below field average; Official rating 80, 7 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 4 jumps runs
