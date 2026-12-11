# Card review packet: Cheltenham, 2026-12-11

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


## 12:05 Cheltenham | race_id rac_32307212743 | British EBF 'National Hunt' Novices' Hurdle Race (Qualifier) (GBB Race)
Hurdle | Class 3 | 2m0f87y | going Good | Turf | 6 runners | rating band - | age 4-6yo
DATA pace: Lone leader - Roccontier is the only habitual front-runner and may be allowed an easy lead.
- Roccontier (hrs_62582072) | 4yo G | 154lb | OR - | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 4/26) | headgear - | last run 271 days | form 1- | MARKET 45.3% | 09:00 median 2.00 | Matchbook 2.16
    DATA: model 13.1% | style Leader (led 57% of runs) | runs in data 1 | last 3: 15 Mar Market Rasen Hurdle 16.6f Good To Soft 1/6
    DATA for: Last-run finishing speed +4.5% vs that field (finished strongly); Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Returns from a 271-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Cooltobecareless (hrs_50188859) | 5yo G | 164lb | OR 130 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 22/92) | headgear - | last run 15 days | form 10-131 | MARKET 25.1% | 09:00 median 3.50 | Matchbook 3.95
    DATA: model 29.0% | style Held up (led 8% of runs) | runs in data 5 | last 3: 9 Oct Chepstow Hurdle 16.1f Good To Soft 1/10; 23 Oct Cheltenham Hurdle 16.5f Good To Soft 3/10 fig 122; 26 Nov Market Rasen Hurdle 16.5f Good To Soft 1/8 fig 122
    DATA for: Trainer 24% wins (22/92), last 14 days; Last-run finishing speed +6.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Crookhaven (hrs_17395398797) | 5yo G | 160lb | OR - | draw 0 | jockey Jonathan Burke | trainer Olly Murphy (14d 8/51) | headgear - | last run 22 days | form 21-1 | MARKET 9.7% | 09:00 median 9.00 | Matchbook 10.50
    DATA: model 8.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 19 Nov Warwick Hurdle 16f Soft 1/14 fig 119
    DATA for: Last-run finishing speed +7.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Saint Jeannais (hrs_57942038) | 6yo G | 164lb | OR 128 | draw 0 | jockey Jamie Brace(5) | trainer Nigel & Willy Twiston-Davies (14d 5/31) | headgear - | last run 20 days | form 14-115 | MARKET 8.8% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 24.7% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 16 May Bangor-on-Dee Hurdle 16.7f Good 1/11; 9 Oct Chepstow Hurdle 16.1f Good To Soft 1/10; 21 Nov Haydock Hurdle 15.5f Good 5/8 fig 130
    DATA for: Best recent form figure 130, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- Lion Rose Sivola (hrs_49577997) | 5yo G | 154lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/34) | headgear - | last run 26 days | form /22-2F | MARKET 6.6% | 09:00 median 13.00 | Matchbook 15.50
    DATA: model 7.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 13 Feb Kelso NH Flat 16.2f Heavy 2/9; 11 Oct Chepstow Hurdle 16.1f Good To Soft 2/6; 15 Nov Cheltenham Hurdle 16.5f Good F/11
    DATA against: Fell or unseated in 1 of its last 2 jumps runs
- No Way Jay (hrs_58534819) | 5yo G | 164lb | OR 124 | draw 0 | jockey Harry Cobden | trainer Joe Tizzard (14d 5/25) | headgear - | last run 21 days | form 490-21 | MARKET 4.6% | 09:00 median 19.00 | Matchbook 22.00
    DATA: model 18.1% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 21 Mar Newbury NH Flat 16.3f Good To Soft 14/20; 31 Oct Ascot Hurdle 15.5f Good To Firm 2/5 fig 114; 20 Nov Ascot Hurdle 19.5f Good 1/7 fig 115
    DATA for: Trainer 20% wins (5/25), last 14 days; Last-run finishing speed +5.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 115, 6 lb below field average

## 12:40 Cheltenham | race_id rac_32307214680 | Hotham Hall Estate 'Chasing Excellence' Novices' Steeple Chase (GBB Race)
Chase | Class 2 | 2m4f44y | going Good | Turf | 4 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Bossman Jack (hrs_44975007) | 6yo G | 163lb | OR 148 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 22/92) | headgear - | last run 24 days | form 1161-1 | MARKET 59.2% | 09:00 median 1.57 | Matchbook 1.65
    DATA: model 39.8% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 11 Mar Cheltenham Hurdle 21f Good 6/21; 11 Apr Aintree Hurdle 20f Good To Soft 1/12; 17 Nov Carlisle Chase 20f Good 1/6 fig 127
    DATA for: Official rating 148, 7 lb above field average; Trainer 24% wins (22/92), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 5 of its last 5 runs
- Potters Charm (hrs_34961836) | 7yo G | 163lb | OR 147 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 5/31) | headgear - | last run 40 days | form 115-12 | MARKET 25.5% | 09:00 median 3.50 | Matchbook 3.95
    DATA: model 22.6% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 9 Apr Aintree Hurdle 20f Good To Soft 5/6; 12 Oct Worcester Chase 23f Good To Soft 1/3; 1 Nov Carlisle Chase 20f Good 2/3 fig 142
    DATA for: Best recent form figure 142, 16 lb above field average; Official rating 147, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
- Koktail Brut (hrs_40786515) | 6yo G | 158lb | OR 143 | draw 0 | jockey Sean Bowen | trainer Gordon Elliott (14d 11/80) | headgear - | last run 33 days | form 4815-5 | MARKET 10.5% | 09:00 median 8.50 | Matchbook 9.60
    DATA: model 17.2% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 5 Apr Fairyhouse Hurdle 16f Yielding To Soft 1/7; 28 Apr Punchestown Hurdle 16.6f Yielding 5/8; 8 Nov Naas (IRE) Chase 16f Good To Yielding 5/8 fig 124
- Kaka's Cousin (hrs_412693491) | 6yo G | 158lb | OR 127 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/34) | headgear - | last run 24 days | form 2140-5 | MARKET 4.7% | 09:00 median 19.00 | Matchbook 23.00
    DATA: model 20.3% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 7 Mar Sandown Hurdle 19.8f Soft 4/17; 11 Apr Aintree Hurdle 24.7f Good To Soft 11/22; 17 Nov Carlisle Chase 20f Good 5/6 fig 111
    DATA against: Best recent form figure 111, 15 lb below field average; Official rating 127, 14 lb below field average

## 1:15 Cheltenham | race_id rac_32307216617 | Catesby Estates Handicap Hurdle Race
Hurdle | Class 3 | 2m0f87y | going Good | Turf | 6 runners | rating band 0-140 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Made In Reugny (hrs_58099503) | 4yo G | 158lb | OR 122 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 22/92) | headgear - | last run 17 days | form 2-1 | MARKET 36.4% | 09:00 median 2.50 | Matchbook 2.62
    comment: Made In Reugny arrives in good heart, a winner last time out and second two starts back, and he has run over today's trip and going before.
    DATA: model 12.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 24 Nov Southwell Hurdle 16f Good 1/12 fig 122
    DATA for: Trainer 24% wins (22/92), last 14 days; Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lexington Wood (hrs_51766309) | 5yo G | 158lb | OR 122 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 8/51) | headgear h | last run 28 days | form 28-241 | MARKET 23.5% | 09:00 median 3.75 | Matchbook 4.20
    comment: Lexington Wood won last time out and has run over today's trip and going, but carrying 158 lb off an official mark of 122 is a big ask.
    DATA: model 30.2% | style Held up (led 5% of runs) | runs in data 4 | last 3: 14 May Perth Hurdle 16.2f Good To Soft 2/13; 7 Oct Worcester Hurdle 16f Good 4/12; 13 Nov Cheltenham Hurdle 16.5f Good 1/16 fig 118
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Continuance (hrs_36515808) | 5yo G | 161lb | OR 125 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 0/9) | headgear - | last run 49 days | form 422921 | MARKET 18.9% | 09:00 median 4.50 | Matchbook 5.40
    comment: Continuance won last time out and was second two starts back, a solid recent profile, and he has run over today's trip and going before.
    DATA: model 16.2% | style Prominent (led 38% of runs) | runs in data 7 | last 3: 18 Jul Market Rasen Hurdle 16.6f Good 9/13; 16 Sep Kelso Hurdle 20.9f Good To Firm 2/5; 23 Oct Cheltenham Hurdle 16.5f Good To Soft 1/11 fig 124
    DATA for: Best recent form figure 124, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Gibbs Island (hrs_35499457) | 5yo G | 166lb | OR 130 | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 2/9) | headgear - | last run 41 days | form 77-970 | MARKET 10.5% | 09:00 median 8.00 | Matchbook 9.80
    comment: Carrying 166 lb after 41 days off is the one concern.
    DATA: model 9.7% | style Held up (led 4% of runs) | runs in data 5 | last 3: 9 May Haydock Hurdle 15.7f Good To Soft 9/16; 9 Oct Chepstow Hurdle 16.1f Good To Soft 7/17; 31 Oct Ascot Hurdle 15.5f Good To Firm 13/16 fig 116
    DATA for: Official rating 130, 6 lb above field average; Trainer 22% wins (2/9), last 14 days
    DATA against: Recent figures 14 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- King's Scholar (hrs_40819548) | 5yo G | 156lb | OR 120 | draw 0 | jockey Tom Broughton(3) | trainer Olly Murphy (14d 8/51) | headgear t | last run 28 days | form -11246 | MARKET 5.9% | 09:00 median 15.00 | Matchbook 16.50
    comment: A winner two starts in a row before that, King's Scholar has since gone second, fourth, then sixth last time out, but he has run over today's trip and going and returns after 28 days. The main risk is that slide in form under 156 lb.
    DATA: model 16.5% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 5 Sep Stratford Hurdle 16.3f Good 2/6; 9 Oct Chepstow Hurdle 16.1f Good To Soft 4/10; 13 Nov Cheltenham Hurdle 16.5f Good 6/16 fig 120
    DATA for: Has won at this trip or further
- Without Burlington (hrs_45950674) | 4yo G | 160lb | OR 124 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/34) | headgear - | last run 21 days | form 12 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 22.00
    comment: Without Burlington arrives in decent nick, a second last time out and a winner two starts back, with 21 days since his last run and experience of today's trip and going.
    DATA: model 14.7% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 22 Jul Worcester Hurdle 16f Good 1/9; 20 Nov Ascot Hurdle 15.5f Good 2/5 fig 118
    DATA for: Last-run finishing speed +5.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on

## 1:50 Cheltenham | race_id rac_32307615639 | DPD Novices' Limited Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 1m7f199y | going Good | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Emid'io Pepe (hrs_50401876) | 5yo G | 164lb | OR 140 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 22/92) | headgear - | last run 32 days | form /714-1 | MARKET 31.4% | 09:00 median 2.88 | Matchbook 3.15
    DATA: model 26.8% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 10 Apr Aintree Hurdle 20f Good To Soft 4/22; 9 Nov Stratford Chase 21f Good To Soft 1/2 fig 140
    DATA for: Best recent form figure 140, 13 lb above field average; Official rating 140, 13 lb above field average; Trainer 24% wins (22/92), last 14 days; Has won at this trip or further
    DATA against: Carries 12 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on
- De Temps En Temps (hrs_41052298) | 7yo G | 150lb | OR 126 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 0/9) | headgear - | last run 48 days | form 16U3-3 | MARKET 21.8% | 09:00 median 4.33 | Matchbook 4.40
    DATA: model 11.5% | style Held up (led 8% of runs) | runs in data 2 | last 3: 14 Feb Ascot Hurdle 19.3f Good To Soft 3/15; 24 Oct Cheltenham Chase 20f Good 3/9 fig 123
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 123, 4 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Larzac (hrs_45855740) | 5yo G | 148lb | OR 124 | draw 0 | jockey Harry Cobden | trainer Faye Bramley (14d 0/8) | headgear t | last run 26 days | form 840-12 | MARKET 18.0% | 09:00 median 5.00 | Matchbook 5.60
    DATA: model 17.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 28 Apr Punchestown Hurdle 16.6f Yielding 11/21; 4 Oct Uttoxeter Hurdle 15.8f Good 1/7; 15 Nov Cheltenham Chase 16f Good 2/9 fig 123
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 123, 4 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Doctors Hill (hrs_47837363) | 6yo G | 145lb | OR 120 | draw 0 | jockey Jack Stenhouse(7) | trainer Philip Hobbs & Johnson White (14d 3/24) | headgear - | last run 13 days | form 663-41 | MARKET 14.6% | 09:00 median 6.00 | Matchbook 7.00
    comment: Doctors Hill won last time out and has a third and a fourth in his last five starts, with a quick 13-day turnaround and experience of today's trip and going.
    DATA: model 18.5% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 11 Apr Chepstow Hurdle 16.1f Good To Soft 3/9; 22 Oct Ffos Las Chase 16f Soft 4/6 fig 107; 28 Nov Bangor-on-Dee Chase 17.5f Soft 1/9 fig 122
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 122, 5 lb below field average; Official rating 120, 7 lb below field average
- Helnwein (hrs_29012753) | 8yo G | 153lb | OR 129 | draw 0 | jockey Jonathan Burke | trainer Alan King (14d 0/14) | headgear - | last run 26 days | form 52U-48 | MARKET 9.5% | 09:00 median 9.50 | Matchbook 10.50
    comment: The risk is a disappointing eighth last time out and 153 lb on his back, and he is yet to win in his last five starts.
    DATA: model 13.0% | style Unknown | runs in data 4 | last 3: 5 Apr Plumpton Hurdle 15.9f Good UR/14; 9 May Haydock Hurdle 15.7f Good To Soft 4/16; 15 Nov Cheltenham Hurdle 16.5f Good 8/17
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Fell or unseated in 1 of its last 4 jumps runs; First run over fences in our data
- Kingston James (hrs_35137081) | 7yo G | 149lb | OR 125 | draw 0 | jockey Derek Fox | trainer Lucinda Russell & Michael Scudamore (14d 3/41) | headgear - | last run 609 days | form 42812/ | MARKET 4.7% | 09:00 median 19.00 | Matchbook 21.00
    comment: The one big risk is a 609-day absence, with 149 lb to carry too.
    DATA: model 12.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 609-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 2:25 Cheltenham | race_id rac_32306288794 | Angry Birds Movie 3 Coming Soon Handicap Steeple Chase (Premier Handicap) (Registered As The George Stevens) (GBB Race)
Chase | Class 1 | 3m1f117y | going Good | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Lone leader - L'homme Presse is the only habitual front-runner and may be allowed an easy lead.
- In d'Or (hrs_29379490) | 8yo G | 143lb | OR 137 | draw 0 | jockey Jonathan Burke | trainer Fergal O'Brien (14d 4/35) | headgear - | last run 230 days | form 6/334- | MARKET 23.8% | 09:00 median 3.75 | Matchbook 4.10 | CHECK (skip line 3.56)
    comment: In d'Or has been in the frame without getting his head in front in his last four starts, finishing a fourth last time out and a third two starts back, but a 230-day absence and 143 lb are hard to overlook.
    DATA: model 21.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 17 Jan Ascot Chase 23.8f Soft 3/11; 25 Apr Sandown Chase 28.7f Good 4/11
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 137, 10 lb below field average; Returns from a 230-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- The Changing Man (hrs_23033395) | 9yo G | 149lb | OR 143 | draw 0 | jockey Harry Cobden | trainer Joe Tizzard (14d 5/25) | headgear tp | last run 377 days | form 23/23- | MARKET 21.8% | 09:00 median 4.00 | Matchbook 4.60
    comment: The single main risk is a 377-day absence, which makes fitness the question under 149 lb.
    DATA: model 13.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (5/25), last 14 days
    DATA against: Returns from a 377-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- King Turgeon (hrs_27206879) | 8yo G | 145lb | OR 139 | draw 0 | jockey Sam Twiston-Davies | trainer David Pipe (14d 1/17) | headgear tp | last run 13 days | form 66F-22 | MARKET 20.2% | 09:00 median 4.50 | Matchbook 4.80
    comment: Runner-up in his last two starts and out just 13 days ago, King Turgeon is fit and has run over today's trip and going, but he's yet to win in recent form.
    DATA: model 13.4% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 21 Mar Newbury Chase 23.4f Good To Soft F/7; 6 Nov Aintree Chase 25f Good To Soft 2/12 fig 133; 28 Nov Newcastle Chase 24f Good 2/10 fig 137
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Carries 8 lb less than average
    DATA against: Official rating 139, 8 lb below field average; Fell or unseated in 1 of its last 3 jumps runs
- L'homme Presse (hrs_18687144) | 11yo G | 168lb | OR 162 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/24) | headgear - | last run 273 days | form /2225- | MARKET 17.5% | 09:00 median 5.00 | Matchbook 5.70
    comment: The main risk is a 273-day absence, plus 168 lb on his back.
    DATA: model 18.5% | style Leader (led 57% of runs) | runs in data 3 | last 3: 24 Jan Cheltenham Chase 25.3f Soft 2/4; 7 Feb Newbury Chase 23.4f Heavy 2/4; 13 Mar Cheltenham Chase 26.3f Good To Soft 5/10
    DATA for: Official rating 162, 15 lb above field average; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Carries 15 lb more than average; Returns from a 273-day break
- Monbeg Genius (hrs_22567573) | 10yo G | 148lb | OR 142 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 4/34) | headgear tb | last run 26 days | form 5735-F | MARKET 8.6% | 09:00 median 10.00 | Matchbook 12.00
    comment: The risk is a fall last time out and no win in his last five starts, with 148 lb to carry.
    DATA: model 16.7% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 12 Mar Cheltenham Chase 26.3f Good 3/23; 6 Apr Fairyhouse Chase 29.1f Yielding To Soft 5/30; 15 Nov Cheltenham Chase 27.5f Good F/8
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 142, 5 lb below field average; Fell or unseated in 1 of its last 4 jumps runs
- Gerri Colombe (hrs_21327712) | 10yo G | 166lb | OR 160 | draw 0 | jockey Sean Bowen | trainer Gordon Elliott (14d 11/80) | headgear p | last run 15 days | form 321F-6 | MARKET 8.1% | 09:00 median 11.00 | Matchbook 12.50
    comment: Gerri Colombe looks a solid pick on profile: he has run over today's trip and on this going, won three starts back and returns just 15 days after a sixth last time out.
    DATA: model 16.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 17 Mar Down Royal Chase 26.2f Good To Yielding 1/4; 11 Apr Aintree Chase 34.3f Good To Soft F/34; 26 Nov Thurles (IRE) Chase 22f Good 6/7
    DATA for: Official rating 160, 13 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Carries 13 lb more than average; Fell or unseated in 1 of its last 5 jumps runs

## 3:00 Cheltenham | race_id rac_32307218554 | Unibet Middle Distance Veterans' Chase Series Handicap Steeple Chase (Qualifier)
Chase | Class 2 | 2m4f44y | going Good | Turf | 8 runners | rating band 0-150 | age 9yo+
DATA pace: Lone leader - Glengouly is the only habitual front-runner and may be allowed an easy lead.
- Thunder Rock (hrs_21453943) | 10yo G | 161lb | OR 142 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 8/51) | headgear - | last run 28 days | form 110-11 | MARKET 29.9% | 09:00 median 3.00 | Matchbook 3.20 | CHECK (skip line 2.85)
    comment: Thunder Rock arrives in cracking form, a winner last time out and again two starts back, four wins in his last five starts, and he has run over today's trip and going before. The main risk is the 161 lb he must carry after 28 days off.
    DATA: model 25.0% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 9 Apr Aintree Chase 21.1f Good To Soft 16/24; 15 Oct Perth Chase 24f Soft 1/6 fig 132; 13 Nov Cheltenham Chase 20f Good 1/8 fig 137
    DATA for: Best recent form figure 137, 5 lb above field average; Official rating 142, 6 lb above field average; Last-run finishing speed +3.0% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Triple Trade (hrs_23979872) | 10yo G | 149lb | OR 130 | draw 0 | jockey Harry Cobden | trainer Joe Tizzard (14d 5/25) | headgear - | last run 28 days | form 4U6-13 | MARKET 19.9% | 09:00 median 4.50 | Matchbook 4.80
    DATA: model 17.5% | style Held up (led 3% of runs) | runs in data 7 | last 3: 15 Apr Haydock Chase 19.9f Good 6/11; 25 Oct Market Rasen Chase 21.5f Good To Soft 1/5 fig 130; 13 Nov Cheltenham Chase 20f Good 3/8 fig 129
    DATA for: Trainer 20% wins (5/25), last 14 days; Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 130, 6 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- Gemirande (hrs_21955059) | 10yo G | 153lb | OR 134 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/24) | headgear - | last run 616 days | form 16700/ | MARKET 15.7% | 09:00 median 5.50 | Matchbook 6.20
    comment: The big risk is a 616-day absence, plus 153 lb and four modest finishes since that success.
    DATA: model 8.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 616-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Hitman (hrs_21290003) | 10yo G | 168lb | OR 149 | draw 0 | jockey Freddie Keighley(5) | trainer Paul Nicholls (14d 3/25) | headgear tp | last run 41 days | form 13PF-5 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 9.80
    comment: A fifth last time out and a fall two starts back temper things, while 168 lb is a hefty burden.
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 17 Jan Ascot Chase 21.1f Soft PU/9; 10 Apr Aintree Chase 21.1f Good To Soft F/27; 31 Oct Wetherby Chase 24f Good 5/6
    DATA for: Official rating 149, 13 lb above field average
    DATA against: Carries 13 lb more than average; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs
- Glengouly (hrs_22738744) | 10yo G | 152lb | OR 133 | draw 0 | jockey Caoilin Quinn | trainer Faye Bramley (14d 0/8) | headgear tp | last run 28 days | form P-176F | MARKET 9.1% | 09:00 median 9.00 | Matchbook 11.50
    comment: Glengouly is hard to fancy after a fall last time out, a sixth two starts back and a seventh three starts back, with his only win in his last five starts coming four starts back.
    DATA: model 5.4% | style Leader (led 38% of runs) | runs in data 8 | last 3: 11 Oct Chepstow Hurdle 16.1f Good To Soft 7/8; 31 Oct Ascot Chase 17f Good 6/11 fig 131; 13 Nov Cheltenham Chase 20f Good F/8
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Guard Your Dreams (hrs_21378623) | 10yo G | 157lb | OR 138 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 5/31) | headgear t | last run 58 days | form 21B4-P | MARKET 8.3% | 09:00 median 10.00 | Matchbook 12.50
    DATA: model 17.2% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 10 Mar Cheltenham Chase 20.2f Good To Soft BD/23; 4 Apr Haydock Chase 19.9f Good 4/17; 14 Oct Ffos Las Chase 24f Soft PU/8
    DATA for: Has won at this trip or further
    DATA against: Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Copperhead (hrs_12127458) | 12yo G | 151lb | OR 132 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Joe Tizzard (14d 5/25) | headgear tp | last run 28 days | form 7U13-4 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 18.50
    comment: Copperhead has been in the frame lately, a fourth last time out, a third two starts back, and a winner three starts back, and he has run over today's trip and going.
    DATA: model 12.4% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 28 Feb Newbury Chase 26f Good To Soft 1/9; 29 Mar Ascot Chase 23.8f Good 3/3; 13 Nov Cheltenham Chase 20f Good 4/8 fig 129
    DATA for: Trainer 20% wins (5/25), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 4 jumps runs
- Midnight It Is (hrs_23165478) | 10yo G | 149lb | OR 130 | draw 0 | jockey Jonathan Burke | trainer Tom Gretton (14d 0/6) | headgear t | last run 226 days | form /970P- | MARKET 1.8% | 09:00 median 41.00 | Matchbook 70.00
    comment: Midnight It Is has been pulled up last time out after a seventh three starts back and a ninth four starts back, and he returns from 226 days off, but he has run over today's trip and going.
    DATA: model 6.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 Jan Fairyhouse Chase 17.1f Yielding 7/12; 10 Mar Cheltenham Chase 20.2f Good To Soft 10/23; 29 Apr Punchestown Chase 20.4f Yielding PU/14
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 130, 6 lb below field average; Poor recent finishing positions; Returns from a 226-day break; Pulled up in 1 of its last 3 jumps runs

## 3:35 Cheltenham | race_id rac_32307220491 | Citipost Handicap Hurdle Race (GBB Race)
Hurdle | Class 2 | 2m7f208y | going Good | Turf | 11 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Glancing Jack (hrs_48240094) | 5yo G | 147lb | OR 125 | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 22/92) | headgear - | last run 28 days | form 5212-3 | MARKET 31.8% | 09:00 median 2.75 | Matchbook 3.00
    comment: Glancing Jack arrives in decent heart, third last time out, a second two starts back and a winner three starts back, and he has run on today's going before.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 22 Feb Hereford Hurdle 19.7f Soft 1/7; 21 Mar Newbury Hurdle 18.8f Good To Soft 2/9; 13 Nov Cheltenham Hurdle 21f Good 3/18 fig 124
    DATA for: Trainer 24% wins (22/92), last 14 days; Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 125, 7 lb below field average
- Walden (hrs_40132799) | 6yo G | 157lb | OR 135 | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 2/9) | headgear - | last run 34 days | form 1311-2 | MARKET 17.0% | 09:00 median 5.00 | Matchbook 5.70
    comment: Runner-up last time out after winning two and three starts back, Walden has three wins in his last five and has run over today's trip and going, but a 34-day break and 157 lb are against him.
    DATA: model 12.2% | style Held up (led 5% of runs) | runs in data 3 | last 3: 14 Feb Ascot Hurdle 23.6f Good To Soft 1/18; 4 Apr Haydock Hurdle 24.3f Good 1/9; 7 Nov Aintree Hurdle 24.5f Good To Soft 2/14 fig 131
    DATA for: Best recent form figure 131, 5 lb above field average; Trainer 22% wins (2/9), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Sir Galahad (hrs_37207975) | 5yo G | 157lb | OR 135 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 8/51) | headgear b (1st time) | last run 27 days | form 0-2103 | MARKET 9.8% | 09:00 median 8.50 | Matchbook 10.00
    DATA: model 9.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 24 May Uttoxeter Hurdle 19.9f Good 1/11; 1 Aug Galway Hurdle 22.5f Good To Yielding 16/20; 14 Nov Cheltenham Hurdle 24f Good 3/10 fig 132
    DATA for: Best recent form figure 132, 6 lb above field average; Last-run finishing speed +8.8% vs that field (finished strongly); Good recent finishing positions; First-time headgear
- Horaces Pearl (hrs_32751355) | 8yo G | 154lb | OR 132 | draw 0 | jockey Tom Broughton(3) | trainer Fergal O'Brien (14d 4/35) | headgear - | last run 384 days | form 153/5- | MARKET 9.1% | 09:00 median 9.50 | Matchbook 10.50
    comment: Horaces Pearl has been consistent, with a fifth last time out, a third two starts back and a win four starts back, and he has run over today's trip and going.
    DATA: model 7.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 384-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Grand Conqueror (hrs_52055787) | 5yo G | 149lb | OR 127 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Neil Mulholland (14d 3/38) | headgear h | last run 25 days | form 22-314 | MARKET 7.8% | 09:00 median 11.00 | Matchbook 12.50
    DATA: model 15.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 4 May Fakenham Hurdle 20f Good 3/12; 21 Oct Fontwell Hurdle 19f Soft 1/7 fig 121; 16 Nov Plumpton Hurdle 20.5f Good To Soft 4/10 fig 122
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 122, 4 lb below field average
- Mount Anglesby (hrs_34598200) | 7yo G | 145lb | OR 123 | draw 0 | jockey Joe Anderson(3) | trainer Tom Britten (14d 0/4) | headgear - | last run 27 days | form 14-F12 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 19.00
    comment: Mount Anglesby arrives in decent heart, a second last time out and a winner two starts back, after 27 days off, and he has run over today's trip and going.
    DATA: model 6.0% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 5 May Hereford Hurdle 19.7f Good F/7; 17 Oct Newton Abbot Hurdle 21.5f Good 1/6 fig 120; 14 Nov Windsor Hurdle 24f Good 2/12 fig 121
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 121, 5 lb below field average; Official rating 123, 9 lb below field average; Fell or unseated in 1 of its last 5 jumps runs
- French Ship (hrs_39507853) | 6yo G | 168lb | OR 146 | draw 0 | jockey Harry Cobden | trainer Philip Hobbs & Johnson White (14d 3/24) | headgear - | last run 34 days | form 7U03-0 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 19.50
    comment: Fresh after 34 days off, he carries 168 lb off 146, and that top-class weight is his one concern.
    DATA: model 8.6% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 14 Mar Uttoxeter Hurdle 23.3f Soft 15/17; 25 Apr Sandown Hurdle 21.5f Good 3/4; 7 Nov Aintree Hurdle 24.5f Good To Soft 11/14
    DATA for: Official rating 146, 14 lb above field average
    DATA against: Carries 14 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Moon Rocket (hrs_39959745) | 6yo G | 152lb | OR 130 | draw 0 | jockey Sam Twiston-Davies | trainer Kim Bailey & Mat Nicholls (14d 2/16) | headgear - | last run 48 days | form 26PP-0 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 23.00
    comment: The main risk is a 48-day absence after an unplaced run, preceded by two pulled-up efforts.
    DATA: model 7.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 12 Mar Cheltenham Chase 20.6f Good PU/18; 15 Apr Haydock Hurdle 24.3f Good PU/10; 24 Oct Cheltenham Hurdle 24f Good 12/19 fig 123
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 2 of its last 4 jumps runs
- Act of Authority (hrs_29522528) | 8yo G | 157lb | OR 135 | draw 0 | jockey Lewis Saunders(5) | trainer Olly Murphy (14d 8/51) | headgear p | wind surgery | last run 32 days | form 4859-2 | MARKET 4.0% | 09:00 median 19.00 | Matchbook 27.00
    comment: The risk is carrying 157 lb, with him yet to win in his last five starts.
    DATA: model 6.9% | style Unknown | runs in data 5 | last 3: 13 Mar Cheltenham Hurdle 20.3f Good To Soft 5/24; 10 Apr Aintree Hurdle 20f Good To Soft 9/22; 9 Nov Stratford Chase 21f Good To Soft 2/2 fig 128
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- Lucky Lyreen (hrs_29523193) | 8yo G | 150lb | OR 128 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 0/9) | headgear v | last run 27 days | form 105-P4 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 32.00
    comment: Fourth last time out and a winner five starts back, Lucky Lyreen has run over today's trip and going and returns after 27 days, but a pulled up two starts back and 150 lb temper enthusiasm.
    DATA: model 6.0% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 4 Apr Fairyhouse Chase 21.2f Yielding To Soft 5/17; 25 May Ballinrobe Chase 23.4f Good PU/16; 14 Nov Cheltenham Hurdle 24f Good 4/10 fig 126
    DATA for: Last-run finishing speed +4.7% vs that field (finished strongly); Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Ace of Spades (hrs_38306268) | 7yo G | 157lb | OR 135 | draw 0 | jockey Jonathan Burke | trainer Dan Skelton (14d 22/92) | headgear - | last run 13 days | form 108-00 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 44.00
    comment: The risk is that he has been unplaced in two of his last three outings, and he carries 157 lb.
    DATA: model 12.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 11 Apr Aintree Hurdle 24.7f Good To Soft 8/22; 24 Oct Cheltenham Hurdle 24f Good 10/19 fig 130; 28 Nov Newbury Hurdle 20.5f Good To Soft 11/17
    DATA for: Trainer 24% wins (22/92), last 14 days; Has won at this trip or further
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 5 runs
