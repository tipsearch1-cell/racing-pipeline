# Card review packet: Navan, 2026-12-13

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
{"meeting": "navan", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:10 Navan | race_id rac_32307524600 | Irish Stallion Farms EBF Handicap Hurdle
Hurdle |  | 2m0f0y | going Yielding | Turf | 18 runners | rating band - | age 3yo+
DATA pace: Strong pace - 3 habitual front-runners (Radiator Springs, Mo Ghille Mar, Rockbrook). A contested lead should set things up for horses coming from behind.
- Young Rebel (hrs_51434404) | 5yo G | 157lb | OR 111 | draw 0 | jockey Mark Walsh | trainer Emmet Mullins (14d 1/9) | headgear - | last run 21 days | form 1-523 | MARKET 22.2% | 09:00 median 3.25 | Matchbook 4.00 | CHECK (skip line 3.09)
    comment: Young Rebel arrives in sound recent form, third last time out and second two starts back, and has run over today's trip and going, but he's a winner only four starts back and carries 157 lb off 21 days' rest.
    DATA: model 18.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 1 Aug Galway Hurdle 16.8f Good To Yielding 5/19; 6 Oct Galway Hurdle 16.6f Yielding 2/20; 22 Nov Cork (IRE) Hurdle 17f Soft 3/15 fig 113
    DATA for: Best recent form figure 113, 5 lb above field average; Good recent finishing positions
- Radiator Springs (hrs_52709412) | 6yo M | 166lb | OR 120 | draw 0 | jockey Alan O'Sullivan(5) | trainer Henry de Bromhead (14d 4/33) | headgear t (1st time) | last run 29 days | form 128-46 | MARKET 12.7% | 09:00 median 5.50 | Matchbook 7.40
    comment: Radiator Springs signed off with a sixth last time out, but a fourth two starts back and a win five starts back show she can perform, and she has run over today's trip and on this going.
    DATA: model 11.6% | style Leader (led 43% of runs) | runs in data 5 | last 3: 29 Apr Punchestown Hurdle 19.3f Yielding 8/24; 20 Sep Listowel Hurdle 18.5f Good 4/18; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 6/15 fig 119
    DATA for: Best recent form figure 119, 11 lb above field average; Official rating 120, 10 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Carries 10 lb more than average; Pace: likely to be taken on for the lead
- Papagei (hrs_36614942) | 5yo G | 141lb | OR 95 | draw 0 | jockey Dylan Kidd(7) | trainer Thomas Gibney (14d 0/3) | headgear - | last run 36 days | form -45422 | MARKET 8.6% | 09:00 median 8.50 | Matchbook 10.50
    comment: Yet to win in his last five, Papagei has been placed second in each of his last two, but he is still a hard one to fancy, with a 36-day break and a 141 lb burden to carry.
    DATA: model 6.3% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 19 Sep Navan Hurdle 19f Good 4/16; 9 Oct Downpatrick Hurdle 17.3f Good 2/5; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 2/8 fig 95
    DATA for: Good recent finishing positions; Carries 15 lb less than average
    DATA against: Best recent form figure 95, 13 lb below field average; Official rating 95, 15 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Theflyingbee (hrs_36614354) | 9yo M | 160lb | OR 114 | draw 0 | jockey Mr J R Martin(7) | trainer F G Hand (14d 1/2) | headgear t | last run 31 days | form -22565 | MARKET 8.5% | 09:00 median 8.00 | Matchbook 12.00
    comment: Theflyingbee is yet to win in her last five starts, though two seconds four and five starts back show she can get involved, and she has run over today's trip and going.
    DATA: model 6.9% | style Prominent (led 8% of runs) | runs in data 10 | last 3: 11 Sep Ballinrobe Hurdle 21.9f Good To Yielding 6/11; 21 Oct Navan (IRE) Flat 14f Yielding 2/23 fig 62; 12 Nov Thurles (IRE) Hurdle 20f Good 5/10 fig 108
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Aged 9, older than most of this field
- Theanniversary Man (hrs_35446369) | 7yo G | 140lb | OR 94 | draw 0 | jockey Daniel King | trainer James M Barcoe (14d 0/2) | headgear - | last run 12 days | form 767143 | MARKET 7.1% | 09:00 median 9.00 | Matchbook 14.50
    comment: Third last time out, and a winner three starts back, Theanniversary Man is fresh from a run 12 days ago and has experience over today's trip and going.
    DATA: model 3.0% | style Held up (led 3% of runs) | runs in data 8 | last 3: 17 Nov Limerick (IRE) Hurdle 16f Heavy 1/9 fig 89; 22 Nov Cork (IRE) Hurdle 17f Soft 4/13 fig 78; 1 Dec Clonmel (IRE) Hurdle 16.5f Yielding To Soft 3/16 fig 95
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 16 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 95, 13 lb below field average; Official rating 94, 16 lb below field average
- Combs (hrs_43228087) | 4yo G | 166lb | OR 120 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 6/50) | headgear tb | last run 29 days | form -10481 | MARKET 7.1% | 09:00 median 9.50 | Matchbook 13.50
    comment: Combs arrives fresh from a win last time out, one of two victories in his last five starts, and has run over today's trip and going before after 29 days off. Carrying 166 lb off 120 is the main risk, given an eighth two starts back.
    DATA: model 4.1% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 23 Oct Sligo (IRE) Hurdle 17.5f Yielding 4/5; 31 Oct Down Royal (IRE) Hurdle 17f Good 8/12 fig 110; 14 Nov Wetherby Hurdle 19.5f Good 1/3 fig 109
    DATA for: Official rating 120, 10 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Barrys Spirit (hrs_55545546) | 5yo G | 160lb | OR 114 | draw 0 | jockey Sean Flanagan | trainer Adrian Murray (14d 1/3) | headgear - | last run 22 days | form 15-048 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 15.50
    comment: Beaten into eighth last time out, Barrys Spirit has since been a fourth two starts back and last won five starts back, though he has run over today's trip and going before and returns after 22 days.
    DATA: model 4.1% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 2 Aug Galway Hurdle 16.7f Good 10/17; 31 Oct Down Royal (IRE) Hurdle 17f Good 4/12 fig 112; 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 8/18 fig 111
    DATA for: Best recent form figure 112, 4 lb above field average
- Tir Og (hrs_46450215) | 5yo M | 159lb | OR 113 | draw 0 | jockey Thomas O'Connor(7) | trainer E Seymour (14d 0/0) | headgear p | last run 31 days | form 04041F | MARKET 4.4% | 09:00 median 17.00 | Matchbook 19.50
    DATA: model 6.3% | style Prominent (led 3% of runs) | runs in data 10 | last 3: 6 Oct Galway Hurdle 22.3f Yielding To Soft 4/7; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding 1/14 fig 111; 12 Nov Thurles (IRE) Hurdle 20f Good F/10
    DATA for: Has won at this trip or further
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Serienmond (hrs_32967102) | 6yo G | 163lb | OR 117 | draw 0 | jockey Danny Mullins | trainer H D McGuigan (14d 0/2) | headgear - | last run 55 days | form 09-633 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 22.00
    comment: Serienmond has finished third in each of his last two outings, yet he is without a win in his last five starts, and a 55-day break leaves a fitness question.
    DATA: model 4.2% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 26 Aug Bellewstown Hurdle 20.5f Good 3/11; 26 Sep Listowel Hurdle 20f Good 3/14; 19 Oct Gowran Park (IRE) Flat 12f Soft 10/14 fig 62
    DATA for: Official rating 117, 7 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Likealightswitch (hrs_53328261) | 5yo M | 151lb | OR 105 | draw 0 | jockey Harry Sexton(7) | trainer Adrian Sexton (14d 0/0) | headgear - | last run 21 days | form 10-404 | MARKET 3.3% | 09:00 median 23.00 | Matchbook 27.00
    comment: Likealightswitch was fourth last time out, but she has been unplaced in two of her last four and her only win came five starts back, so she is hard to fancy.
    DATA: model 3.1% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 2 Oct Gowran Park Hurdle 16.4f Good 4/6; 17 Oct Limerick (IRE) Hurdle 17f Good To Yielding 12/15; 22 Nov Punchestown (IRE) Hurdle 18f Good To Yielding 4/7 fig 110
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
- Hesgonethatway (hrs_57877918) | 5yo G | 152lb | OR 106 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/26) | headgear - | last run 49 days | form 8150-8 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 32.00
    comment: Hesgonethatway won four starts back but has managed only an eighth last time out and a fifth three starts back since, and he returns after 49 days off carrying 152 lb.
    DATA: model 3.4% | style Held up (led 3% of runs) | runs in data 4 | last 3: 19 Feb Thurles Hurdle 16.5f Soft To Heavy 5/17; 6 Apr Fairyhouse Hurdle 16f Yielding To Soft 18/21; 25 Oct Galway (IRE) Hurdle 16f Soft 8/8 fig 99
    DATA for: Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Best recent form figure 99, 9 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Sopelana (hrs_42226191) | 4yo F | 163lb | OR 117 | draw 0 | jockey Josh Williamson(3) | trainer Patrick Magee (14d 0/6) | headgear t | last run 228 days | form 1742P- | MARKET 2.4% | 09:00 median 23.00 | Matchbook 55.00
    comment: Sopelana showed some promise with a second two starts back and has run over today's trip, but she was pulled up last time out and returns after 228 days off.
    DATA: model 5.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 21 Feb Fairyhouse Hurdle 16.5f Heavy 4/6; 21 Mar Navan Hurdle 16f Soft To Heavy 2/12; 29 Apr Punchestown Hurdle 19.3f Yielding PU/24
    DATA for: Official rating 117, 7 lb above field average; Has won at this trip or further; Pace: a contested lead should suit its hold-up style
    DATA against: Carries 7 lb more than average; Returns from a 228-day break; Pulled up in 1 of its last 5 jumps runs
- Dschingis Dragon (hrs_42944377) | 5yo M | 153lb | OR 107 | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 4/33) | headgear - | last run 400 days | form F310- | MARKET 2.2% | 09:00 median 23.00 | Matchbook 65.00
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 400-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rockbrook (hrs_29104593) | 9yo G | 155lb | OR 109 | draw 0 | jockey Shane O'Callaghan(3) | trainer P. J. Rothwell (14d 2/26) | headgear - | last run 49 days | form 1157-6 | MARKET 1.9% | 09:00 median 29.00 | Matchbook 70.00
    comment: Rockbrook won twice in his last five starts, a win four starts back and another five starts back, but he's slipped to a seventh two starts back and a sixth last time out.
    DATA: model 3.7% | style Leader (led 54% of runs) | runs in data 5 | last 3: 19 Feb Thurles Chase 18f Soft To Heavy 5/13; 5 Apr Fairyhouse Chase 16.6f Yielding To Soft 7/12; 25 Oct Galway (IRE) Hurdle 16f Soft 6/8 fig 104
    DATA for: Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Aged 9, older than most of this field; Pace: likely to be taken on for the lead
- Duke Of Leggagh (hrs_30208157) | 6yo G | 156lb | OR 110 | draw 0 | jockey Jordan Gainford | trainer Michael Mulvany (14d 1/7) | headgear t | last run 15 days | form P/9-70 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 60.00
    comment: The risk is form of unplaced, seventh and ninth in his last three outings, and he is winless in recent starts.
    DATA: model 2.9% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 30 Sep Bellewstown Flat 12.5f Soft To Heavy 5/12; 14 Nov Navan (IRE) Hurdle 16f Good To Yielding 7/15 fig 114; 28 Nov Fairyhouse (IRE) Hurdle 20f Yielding 14/18 fig 106
    DATA for: Best recent form figure 114, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Verbal Sparring (hrs_25156719) | 7yo G | 150lb | OR 104 | draw 0 | jockey Carl Millar(5) | trainer Tom Dreaper (14d 0/1) | headgear - | last run 313 days | form 8/F12- | MARKET 1.6% | 09:00 median 29.00 | Matchbook 100.00
    comment: Carrying 150 lb off an official mark of 104 looks a stiff ask.
    DATA: model 4.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 20 Jan Down Royal Hurdle 17.1f Soft 1/16; 3 Feb Fairyhouse Hurdle 16f Soft To Heavy 2/12
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average; Pace: a contested lead should suit its hold-up style
    DATA against: Official rating 104, 6 lb below field average; Returns from a 313-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Cappucino (hrs_33660242) | 7yo G | 156lb | OR 110 | draw 0 | jockey Simon Torrens | trainer Liz Doyle (14d 0/2) | headgear - | last run 154 days | form 2P-947 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 65.00
    DATA: model 4.0% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 7 May Wexford Chase 16f Good To Yielding 9/10; 1 Jun Listowel Hurdle 16f Yielding 4/8; 12 Jul Sligo Hurdle 17.4f Good 7/12
    DATA against: Last-run finishing speed -2.5% vs that field (faded); Returns from a 154-day break; Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Mo Ghille Mar (hrs_36035454) | 5yo M | 156lb | OR 110 | draw 0 | jockey Paddy Hanlon(5) | trainer John Joseph Hanlon (14d 0/6) | headgear p | last run 36 days | form 415352 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 110.00
    comment: Mo Ghille Mar has placed twice recently, a second last time out and a third three starts back, and has run over today's trip and going, but a fifth two starts back and a single win five starts back make her hard to fancy.
    DATA: model 3.5% | style Prominent (led 43% of runs) | runs in data 13 | last 3: 10 Oct Fairyhouse Chase 16.5f Good 3/6; 28 Oct Newton Abbot Chase 16.5f Good To Soft 5/5; 7 Nov Gowran Park (IRE) Chase 16f Good 2/4 fig 108
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs

## 12:40 Navan | race_id rac_32307526537 | Irish Stallion Farms EBF Handicap Hurdle
Hurdle |  | 2m4f0y | going Yielding | Turf | 23 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Faceman, Red Acres Georgie). A fair, even gallop is most likely.
- Who's Going (hrs_61684518) | 4yo G | 160lb | OR 110 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 6/50) | headgear - | last run 29 days | form 080-41 | MARKET 18.8% | 09:00 median 3.75 | Matchbook 4.50 | CHECK (skip line 3.56)
    comment: Who's Going won last time out and was fourth two starts back, so the form has an upturn, but he's been unplaced or well beaten in the other recent runs.
    DATA: model 3.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 4 Apr Fairyhouse Hurdle 20f Yielding To Soft 12/25; 4 Aug Roscommon Hurdle 20.2f Yielding To Soft 4/16; 14 Nov Wetherby Hurdle 21.5f Good 1/6 fig 109
    DATA for: Last-run finishing speed +5.7% vs that field (finished strongly); Has won at this trip or further
- Tutu Twist (hrs_52709188) | 5yo M | 154lb | OR 104 | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/33) | headgear tp (1st time) | last run 31 days | form 33-223 | MARKET 11.6% | 09:00 median 6.50 | Matchbook 7.00
    comment: Winless in her last five, Tutu Twist has been placed every time, with a third last time out and a second two starts back, but she is yet to get her head in front.
    DATA: model 7.3% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 3 Sep Kilbeggan Hurdle 19f Good To Yielding 2/11; 8 Oct Tramore Hurdle 20.3f Yielding 2/7; 12 Nov Thurles (IRE) Hurdle 20f Good 3/10 fig 104
    DATA for: Good recent finishing positions; First-time headgear
- Red Acres Georgie (hrs_41190079) | 6yo M | 163lb | OR 113 | draw 0 | jockey Danny Mullins | trainer Anthony Mullins (14d 0/3) | headgear - | last run 30 days | form -F4226 | MARKET 8.8% | 09:00 median 8.00 | Matchbook 10.00
    DATA: model 8.9% | style Prominent (led 54% of runs) | runs in data 6 | last 3: 10 Oct Fairyhouse Hurdle 16f Good 2/12; 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 2/12 fig 100; 13 Nov Cheltenham Hurdle 21f Good 6/8 fig 114
    DATA for: Best recent form figure 114, 8 lb above field average; Official rating 113, 5 lb above field average; Good recent finishing positions
    DATA against: Carries 5 lb more than average; Fell or unseated in 1 of its last 5 jumps runs
- Champagne Venture (hrs_39169312) | 7yo M | 165lb | OR 115 | draw 0 | jockey Josh Williamson(3) | trainer D Broad (14d 0/1) | headgear p | last run 28 days | form 5331-4 | MARKET 7.3% | 09:00 median 9.50 | Matchbook 12.00
    comment: Fourth last time out, after a win two starts back, and a third three and four starts back, Champagne Venture has been consistent, and she has run over today's trip and going before.
    DATA: model 6.8% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 15 Jan Fairyhouse Hurdle 20f Soft 3/12; 21 Mar Navan Hurdle 20f Soft To Heavy 1/8; 15 Nov Navan (IRE) Hurdle 21f Good To Yielding 4/16 fig 113
    DATA for: Best recent form figure 113, 7 lb above field average; Official rating 115, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- It's Bobsled Time (hrs_57654513) | 4yo G | 156lb | OR 106 | draw 0 | jockey Mr B T Stone(7) | trainer Declan Queally (14d 1/4) | headgear - | last run 28 days | form F0-406 | MARKET 6.1% | 09:00 median 10.00 | Matchbook 16.50
    comment: Winless in his last five, It's Bobsled Time was sixth last time out 28 days ago, and a fourth three starts back is his best finish in that run.
    DATA: model 1.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 8 Aug Wexford Hurdle 20.2f Good 4/6; 24 Sep Listowel Hurdle 16f Good 11/13; 15 Nov Navan (IRE) Hurdle 21f Good To Yielding 6/16 fig 99
    DATA against: Best recent form figure 99, 7 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Ms Agartha Yeats (hrs_32668433) | 8yo M | 163lb | OR 113 | draw 0 | jockey Daniel King | trainer F G Hand (14d 1/2) | headgear p | last run 15 days | form /F0P-2 | MARKET 5.5% | 09:00 median 12.00 | Matchbook 16.50
    comment: The main risk is a patchy record, with a pulled up and a fell in her last four starts, and she carries 163 lb.
    DATA: model 3.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 28 Nov Fairyhouse (IRE) Hurdle 20f Yielding 2/18 fig 115
    DATA for: Best recent form figure 115, 9 lb above field average; Official rating 113, 5 lb above field average
    DATA against: Carries 5 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Kinturk Nelson (hrs_50402422) | 7yo G | 143lb | OR 93 | draw 0 | jockey Harry Sexton(7) | trainer Thomas Gibney (14d 0/3) | headgear - | last run 295 days | form 07337- | MARKET 4.3% | 09:00 median 13.00 | Matchbook 26.00
    comment: Kinturk Nelson is winless in his last five and returns from a 295-day absence after a seventh last time out, so he is hard to fancy under 143 lb. On the plus side, he has run over today's trip and was third, two starts back, and third again three starts back.
    DATA: model 4.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 12 Jan Punchestown Hurdle 19.3f Soft To Heavy 3/16; 21 Feb Fairyhouse Hurdle 20.2f Heavy 7/16
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 93, 15 lb below field average; Last-run finishing speed -5.0% vs that field (faded); Returns from a 295-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Nelson County (hrs_40095671) | 6yo G | 163lb | OR 113 | draw 0 | jockey Shane Markey(7) | trainer Ross O'Sullivan (14d 0/8) | headgear - | last run 267 days | form /4133- | MARKET 4.2% | 09:00 median 15.00 | Matchbook 23.00
    comment: Nelson County makes plenty of appeal, having finished third last time out, third two starts back and a winner three starts back, and he has run over today's trip and going before. The one concern is a 267-day absence, so fitness is the question under 163 lb.
    DATA: model 6.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 14 Jan Fairyhouse Chase 21.7f Yielding 1/9; 21 Feb Fairyhouse Chase 26f Heavy 3/8; 21 Mar Navan Chase 23.7f Soft To Heavy 3/12
    DATA for: Official rating 113, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 5 lb more than average; Returns from a 267-day break; First run over hurdles in our data
- Paradise Lost (hrs_30672040) | 7yo G | 154lb | OR 104 | draw 0 | jockey Gavin Brouder | trainer Charles O'Brien (14d 0/2) | headgear p | last run 59 days | form 7533-5 | MARKET 3.3% | 09:00 median 21.00 | Matchbook 27.00
    comment: Paradise Lost has been consistent without a win, finishing a fifth last time out, with a third two starts back and another third three starts back, and he has run over today's trip and going.
    DATA: model 4.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 12 Jun Fairyhouse Flat 14.2f Good 5/18; 2 Oct Gowran Park Hurdle 20.2f Good 5/14; 15 Oct Curragh (IRE) Flat 14f Yielding To Soft 6/21 fig 63
- Coolboy Christy (hrs_50906268) | 5yo G | 143lb | OR 93 | draw 0 | jockey Shane O'Callaghan(3) | trainer P. J. Rothwell (14d 2/26) | headgear b | last run 24 days | form 505093 | MARKET 3.1% | 09:00 median 19.00 | Matchbook 34.00
    comment: Winless in his last six, Coolboy Christy is hard to fancy, though a third last time out, 24 days ago, is a respectable return to form and he has run over today's trip.
    DATA: model 2.5% | style Held up (led 3% of runs) | runs in data 12 | last 3: 4 Oct Killarney Hurdle 22.8f Good To Yielding 10/13; 18 Oct Limerick (IRE) Hurdle 19.5f Good To Yielding 9/14; 19 Nov Thurles (IRE) Hurdle 20f Good 3/13 fig 91
    DATA for: Carries 15 lb less than average
    DATA against: Best recent form figure 91, 15 lb below field average; Official rating 93, 15 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Mossy Way (hrs_47620874) | 6yo G | 164lb | OR 114 | draw 0 | jockey Kieren Buckley | trainer Edward Buckley (14d 0/0) | headgear v (1st time) | last run 40 days | form 743-96 | MARKET 3.1% | 09:00 median 21.00 | Matchbook 32.00
    comment: Mossy Way is winless in his last five, though a third three starts back shows he has some ability, and he has run over today's trip and going before.
    DATA: model 2.5% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 5 Apr Fairyhouse Hurdle 16.5f Yielding To Soft 3/25; 2 Oct Gowran Park Hurdle 20.2f Good 9/17; 3 Nov Fairyhouse (IRE) Chase 24.5f Good To Yielding 6/7 fig 106
    DATA for: Official rating 114, 6 lb above field average; First-time headgear
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Last-run finishing speed -2.4% vs that field (faded); Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs
- Bhean Saibhre (hrs_35337568) | 5yo M | 161lb | OR 111 | draw 0 | jockey Peter Smithers(5) | trainer Aidan Anthony Howard (14d 0/2) | headgear t | last run 18 days | form -4P821 | MARKET 3.1% | 09:00 median 17.00 | Matchbook 40.00
    comment: Bhean Saibhre arrives in cracking nick, a winner last time out and second two starts back, and she is fresh enough after 18 days.
    DATA: model 6.1% | style Prominent (led 3% of runs) | runs in data 10 | last 3: 25 Sep Dundalk Flat 12f Standard 6/14; 27 Sep Curragh Flat 10f Heavy 12/18; 25 Nov Dundalk (AW) (IRE) Flat 16f Standard 3/14 fig 46
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Slane Hill (hrs_28706825) | 9yo G | 166lb | OR 116 | draw 0 | jockey Sean Flanagan | trainer Barry Connell (14d 0/2) | headgear b | last run 61 days | form 450-70 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 32.00
    comment: The main risk is 166 lb after 61 days off.
    DATA: model 3.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 6 Apr Fairyhouse Hurdle 21.5f Yielding To Soft 11/15; 2 Oct Gowran Park Hurdle 20.2f Good 7/14; 13 Oct Punchestown Hurdle 23.4f Good 14/18
    DATA for: Official rating 116, 8 lb above field average
    DATA against: Poor recent finishing positions; Carries 8 lb more than average
- Cala Gracioneta (hrs_56559279) | 4yo F | 152lb | OR 102 | draw 0 | jockey James Smith(3) | trainer Matthew J Smith (14d 0/2) | headgear - | last run 28 days | form 567 | MARKET 2.6% | 09:00 median 21.00 | Matchbook 44.00
    comment: Cala Gracioneta is winless in her last three, finishing fifth, then sixth, then seventh last time out, so the trend is the wrong way, and 152 lb off an official 102 is a stiff ask.
    DATA: model 3.6% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 13 Oct Punchestown Hurdle 20f Good 5/13; 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 6/12; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 7/17 fig 93
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 93, 13 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 102, 6 lb below field average
- Annaghbeg (hrs_30122890) | 8yo G | 159lb | OR 109 | draw 0 | jockey Sam Ewing | trainer W R Crawford (14d 0/2) | headgear - | last run 566 days | form 442/2- | MARKET 2.4% | 09:00 median 26.00 | Matchbook 42.00
    comment: Annaghbeg ran second last time out, and a second two starts back, though he is yet to win in his last four and returns after 566 days off.
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 566-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Rockymountainbleu (hrs_35054887) | 8yo G | 166lb | OR 116 | draw 0 | jockey Tiernan Power Roche | trainer P. J. Rothwell (14d 2/26) | headgear - | last run 22 days | form 29-6P6 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 44.00
    comment: Rockymountainbleu has run over today's trip and on this going, and he is fresh enough after 22 days off, though a second five starts back is the only top-three finish in a winless recent run.
    DATA: model 4.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 14 Oct Punchestown (IRE) Hurdle 20f Good 6/13 fig 111; 8 Nov Naas (IRE) Hurdle 20f Good To Yielding PU/20; 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 6/18 fig 113
    DATA for: Best recent form figure 113, 7 lb above field average; Official rating 116, 8 lb above field average
    DATA against: Poor recent finishing positions; Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs
- In For The Night (hrs_34486753) | 8yo G | 165lb | OR 115 | draw 0 | jockey Charlie O'Dwyer(3) | trainer Conor O'Dwyer (14d 0/2) | headgear - | last run 42 days | form 8-7136 | MARKET 1.8% | 09:00 median 26.00 | Matchbook 85.00
    comment: In For The Night returns after 42 days off with a sixth last time out, though he was third two starts back and a winner three starts back, and he has run over today's trip and going. A big weight of 165 lb and a patchy record in his last five hold him back.
    DATA: model 5.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 24 Jul Kilbeggan Hurdle 18.9f Good 1/10; 2 Oct Gowran Park Hurdle 20.2f Good 3/14; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding 6/14
    DATA for: Official rating 115, 7 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Faceman (hrs_45474849) | 7yo G | 163lb | OR 113 | draw 0 | jockey Mr R Sugrue(7) | trainer David Harry Kelly (14d 1/5) | headgear - | last run 156 days | form 35F-1P | MARKET 1.8% | 09:00 median 26.00 | Matchbook 80.00
    comment: Faceman won two starts back and has run over today's trip and going, but he was pulled up last time out, has been off 156 days and carries 163 lb.
    DATA: model 4.7% | style Leader (led 54% of runs) | runs in data 3 | last 3: 20 Apr Tramore Chase 21.7f Good To Yielding F/12; 15 May Kilbeggan Hurdle 24.2f Good 1/8; 10 Jul Kilbeggan Hurdle 20f Good PU/14
    DATA for: Official rating 113, 5 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Carries 5 lb more than average; Returns from a 156-day break; Fell or unseated in 1 of its last 3 jumps runs; Pulled up in 1 of its last 3 jumps runs
- Maxwell Smart (hrs_37563750) | 5yo G | 152lb | OR 102 | draw 0 | jockey Eoghan Finegan(5) | trainer T G McCourt (14d 0/10) | headgear - | last run 53 days | form 4U8-39 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 70.00
    comment: Winless in his last five, Maxwell Smart was a ninth last time out and has had 53 days off, which makes him hard to fancy carrying 152 lb. On the plus side, he has run on today's going before and was third two starts back.
    DATA: model 5.8% | style Held up (led 4% of runs) | runs in data 13 | last 3: 4 Sep Down Royal Flat 12.9f Good 6/13; 1 Oct Bellewstown Flat 12.3f Soft To Heavy 1/11; 21 Oct Navan (IRE) Flat 14f Yielding 7/23 fig 55
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 102, 6 lb below field average; Trainer 0 wins from 10 runs, last 14 days
- Petit King (hrs_21614964) | 10yo G | 150lb | OR 100 | draw 0 | jockey Phillip Enright | trainer Edward Cawley (14d 0/4) | headgear p | last run 271 days | form 470P7- | MARKET 1.6% | 09:00 median 34.00 | Matchbook 70.00
    comment: Winless in his last five, Petit King was seventh last time out and returns after 271 days off, with a pulled-up and a seventh in the book before that.
    DATA: model 2.6% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 14 Feb Gowran Park Chase 19.3f Heavy PU/9; 17 Mar Wexford Chase 19.5f Soft 7/16
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 100, 8 lb below field average; Returns from a 271-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over hurdles in our data; Aged 10, older than most of this field
- Getaway Charlie (hrs_24555454) | 10yo G | 156lb | OR 106 | draw 0 | jockey Mr D Doyle(5) | trainer Timothy Doyle (14d 0/2) | headgear b | last run 24 days | form 015768 | MARKET 1.4% | 09:00 median 34.00 | Matchbook 95.00
    comment: Getaway Charlie has run over today's trip and going and last won five starts back, but he has finished eighth, sixth, seventh and fifth since, so the form is drifting.
    DATA: model 2.3% | style Held up (led 3% of runs) | runs in data 9 | last 3: 13 Oct Punchestown Hurdle 23.4f Good 7/18; 10 Nov Fairyhouse (IRE) Hurdle 20.5f Good To Yielding 6/11 fig 98; 19 Nov Thurles (IRE) Hurdle 20f Good 8/13 fig 104
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly); Has won at this trip or further
    DATA against: Poor recent finishing positions; Aged 10, older than most of this field
- Insouciant Dallier (hrs_32881569) | 8yo G | 157lb | OR 107 | draw 0 | jockey Miss H Heffernan(7) | trainer James Andrew Fahey (14d 0/2) | headgear - | last run 262 days | form 16286- | MARKET 1.3% | 09:00 median 51.00 | Matchbook 100.00
    comment: Sixth last time out after a eighth two starts back, though he did score five starts back and was second three starts back, and he has run over today's trip and going.
    DATA: model 2.8% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 29 Jan Thurles Chase 20.9f Heavy 2/9; 22 Feb Naas Chase 20f Heavy 8/12; 26 Mar Clonmel Chase 23.6f Soft 6/14
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Returns from a 262-day break; Race comments mention jumping mistakes in 2 of its last 4 runs
- On The Steel (hrs_37276008) | 7yo G | 154lb | OR 104 | draw 0 | jockey Ricky Doyle | trainer Conor O'Dwyer (14d 0/2) | headgear - | last run 700 days | form 1P050/ | MARKET 1.1% | 09:00 median 81.00 | Matchbook 100.00
    comment: On The Steel returns after 700 days off, having won five starts back but managed only a fifth two starts back and been unplaced last time out.
    DATA: model 3.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 700-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:10 Navan | race_id rac_32307528474 | Irish Stallion Farms EBF Handicap Hurdle
Hurdle |  | 3m1f0y | going Yielding | Turf | 14 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Fuusland (hrs_66272430) | 5yo G | 154lb | OR 102 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 6/50) | headgear - | last run 33 days | form U45223 | MARKET 19.4% | 09:00 median 4.33 | Matchbook 4.40 | CHECK (skip line 4.11)
    comment: Fuusland has been running well, finishing third last time out, with a second two starts back and another second three starts back, yet he is winless in his last six and has run over today's trip before.
    DATA: model 8.6% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 9 Oct Downpatrick Hurdle 21.8f Good 2/6; 23 Oct Sligo (IRE) Hurdle 25.5f Yielding To Soft 2/5 fig 111; 10 Nov Fairyhouse (IRE) Hurdle 24.5f Good To Yielding 3/11 fig 102
    DATA for: Best recent form figure 111, 9 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Good recent finishing positions
- The Rebel Fox (hrs_59429580) | 6yo G | 166lb | OR 114 | draw 0 | jockey Keith Donoghue | trainer Ross O'Sullivan (14d 0/8) | headgear - | last run 21 days | form 25-232 | MARKET 13.5% | 09:00 median 5.50 | Matchbook 7.00
    comment: Placed in four of his last five, including a second last time out and a third two starts back, The Rebel Fox is consistent and fresh enough after 21 days, and has run over today's trip; the main risk is that he remains yet to win, carrying 166 lb.
    DATA: model 16.3% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 13 May Punchestown Hurdle 24f Good To Yielding 2/7; 13 Oct Punchestown Hurdle 20f Good 3/13; 22 Nov Cork (IRE) Hurdle 24f Soft 2/16 fig 114
    DATA for: Best recent form figure 114, 12 lb above field average; Official rating 114, 10 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 10 lb more than average
- Drumconnor Hill (hrs_58132655) | 5yo G | 157lb | OR 105 | draw 0 | jockey Jordan Gainford | trainer Cian Collins (14d 0/15) | headgear p | last run 21 days | form 70P031 | MARKET 12.1% | 09:00 median 5.50 | Matchbook 8.60
    comment: Fresh enough after 21 days, and he has run over today's trip.
    DATA: model 8.0% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 12/20; 30 Oct Down Royal (IRE) Hurdle 24.5f Good To Yielding 3/20 fig 93; 22 Nov Cork (IRE) Hurdle 24f Soft 1/16 fig 101
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Private Policy (hrs_29522689) | 8yo G | 156lb | OR 104 | draw 0 | jockey Paddy Cleary(7) | trainer Nigel Thomas Slevin (14d 0/0) | headgear t | last run 29 days | form -15143 | MARKET 8.7% | 09:00 median 8.50 | Matchbook 11.00
    DATA: model 13.2% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 1 Oct Clonmel Hurdle 22.8f Good 1/15; 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 4/13 fig 100; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 3/12 fig 103
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Good recent finishing positions
- Bergamasquo (hrs_50221297) | 5yo G | 158lb | OR 106 | draw 0 | jockey Eoin Staples(5) | trainer Gavin Cromwell (14d 3/37) | headgear b | last run 21 days | form 44F-P5 | MARKET 8.2% | 09:00 median 10.00 | Matchbook 11.00
    comment: Bergamasquo, winless in his last five, signed off with a fifth last time out 21 days ago, though a pulled up and a fall before that raise doubts, and he has run over today's trip.
    DATA: model 3.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 29 Mar Downpatrick Hurdle 21.8f Yielding To Soft F/10; 30 Sep Sligo Chase 25.8f Good PU/8; 22 Nov Cork (IRE) Hurdle 24f Soft 5/16 fig 103
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Dolly Watkins (hrs_36371230) | 7yo M | 147lb | OR 95 | draw 0 | jockey Simon Torrens | trainer Aidan Anthony Howard (14d 0/2) | headgear t | last run 233 days | form 3/21F- | MARKET 7.8% | 09:00 median 11.00 | Matchbook 11.00
    comment: Dolly Watkins is hard to fancy after a fall last time out and a long 233-day absence, and she carries 147 lb.
    DATA: model 9.0% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 17 Mar Down Royal Hurdle 20.4f Good To Yielding 2/18; 31 Mar Limerick Hurdle 21.3f Soft 1/14; 24 Apr Kilbeggan Hurdle 24.7f Good To Yielding F/16
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 95, 9 lb below field average; Returns from a 233-day break; Fell or unseated in 1 of its last 3 jumps runs
- Belladona Princess (hrs_58931131) | 5yo M | 158lb | OR 106 | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 4/33) | headgear - | last run 251 days | form 37923- | MARKET 7.3% | 09:00 median 9.50 | Matchbook 14.00
    comment: Winless in her last five, Belladona Princess did finish third last time out and a second two starts back, but she returns after 251 days off and carries 158 lb.
    DATA: model 8.1% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 8 Feb Navan Hurdle 21.8f Heavy 9/11; 12 Mar Limerick Hurdle 24f Heavy 2/6; 6 Apr Cork Hurdle 23.2f Good To Yielding 3/13
    DATA for: Last-run finishing speed +5.8% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 251-day break; Race comments mention jumping mistakes in 2 of its last 3 runs
- Gunnery Sergeant (hrs_40095629) | 6yo G | 157lb | OR 105 | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 6/50) | headgear tp | last run 22 days | form 553217 | MARKET 7.2% | 09:00 median 9.00 | Matchbook 15.50
    comment: Gunnery Sergeant arrives fresh from a seventh last time out, but he was a winner two starts back and a second three starts back, and he has run on today's going.
    DATA: model 5.5% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 23 Oct Sligo (IRE) Hurdle 20.5f Yielding 2/9 fig 99; 12 Nov Thurles (IRE) Hurdle 20f Good 1/11 fig 105; 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 7/18 fig 101
    DATA for: Good recent finishing positions
- Spellacy's Cross (hrs_34571362) | 7yo G | 144lb | OR 92 | draw 0 | jockey Daniel King | trainer James M Barcoe (14d 0/2) | headgear - | last run 12 days | form 347310 | MARKET 4.6% | 09:00 median 15.00 | Matchbook 23.00
    comment: In his favour, he has run over today's trip and going, and is fresh enough after 12 days.
    DATA: model 4.0% | style Held up (led 3% of runs) | runs in data 9 | last 3: 4 Nov Wexford (IRE) Hurdle 20f Yielding 3/13 fig 80; 17 Nov Limerick (IRE) Hurdle 24.5f Heavy 1/10 fig 85; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 12/16
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average
    DATA against: Best recent form figure 85, 17 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 92, 12 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- Grandy Lane (hrs_51124185) | 6yo G | 154lb | OR 102 | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 3/37) | headgear t | last run 29 days | form 6F-P00 | MARKET 3.8% | 09:00 median 19.00 | Matchbook 27.00
    comment: Grandy Lane has been unplaced in his last two outings and is winless in his last five, with a pulled up and a fall further back, though he has run on today's going and returns after 29 days.
    DATA: model 3.3% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 27 May Wexford Hurdle 20f Good To Yielding PU/11; 6 Oct Galway Hurdle 16.6f Yielding To Soft 11/11; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 10/12 fig 97
    DATA against: Best recent form figure 97, 5 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Cool Native (hrs_47621147) | 6yo M | 159lb | OR 107 | draw 0 | jockey Eoghan Finegan(5) | trainer Gordon Elliott (14d 6/50) | headgear tp | last run 28 days | form 3U4-3P | MARKET 3.0% | 09:00 median 26.00 | Matchbook 32.00
    comment: Cool Native was pulled up last time out, though she had been third two starts back and a fourth three starts back, so the profile is steady rather than spectacular.
    DATA: model 10.5% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 12 Apr Down Royal Hurdle 19.8f Good 4/15; 14 Jul Downpatrick Hurdle 17.8f Good 3/11; 15 Nov Navan (IRE) Hurdle 21f Good To Yielding PU/16
    DATA against: Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Starzov (hrs_29907038) | 9yo G | 149lb | OR 97 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/26) | headgear p | last run 76 days | form PP-700 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 48.00
    DATA: model 3.9% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Aug Roscommon Hurdle 24f Yielding To Soft 7/15; 4 Sep Kilbeggan Hurdle 24.9f Good To Yielding 10/13; 28 Sep Roscommon Hurdle 24.1f Good To Yielding 10/11
    DATA for: Carries 7 lb less than average
    DATA against: Official rating 97, 7 lb below field average; Poor recent finishing positions; Aged 9, older than most of this field
- Toor Khov (hrs_34268514) | 8yo G | 158lb | OR 106 | draw 0 | jockey Liam Quinlan | trainer Ms M Flynn (14d 0/3) | headgear - | last run 21 days | form 24-0P0 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 60.00
    comment: Toor Khov has been below par lately, unplaced last time and pulled up two starts back, but a second five starts back shows his ability, and he has run over today's trip and going before.
    DATA: model 3.3% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 26 Sep Listowel Chase 23.8f Good 12/14; 19 Nov Thurles (IRE) Chase 22f Good PU/12; 22 Nov Cork (IRE) Hurdle 24f Soft 14/16
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Hartur d'Arc (hrs_27237539) | 9yo G | 164lb | OR 112 | draw 0 | jockey Dylan Kidd(7) | trainer John McConnell (14d 2/24) | headgear p | last run 29 days | form 0P8P-9 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 110.00
    DATA: model 2.6% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 22 Feb Naas Hurdle 23.1f Heavy 8/9; 6 Apr Fairyhouse Chase 29.1f Yielding To Soft PU/30; 14 Nov Cheltenham Hurdle 24f Good 9/10
    DATA for: Official rating 112, 8 lb above field average
    DATA against: Last-run finishing speed -13.1% vs that field (faded); Poor recent finishing positions; Carries 8 lb more than average; Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 2 of its last 4 jumps runs; Aged 9, older than most of this field

## 1:42 Navan | race_id rac_32307530411 | Irish Stallion Farms EBF Handicap Steeplechase
Chase |  | 2m0f0y | going Yielding | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Kotkito Bello, Mount Frisco). A fair, even gallop is most likely.
- Park That (hrs_40260563) | 6yo G | 165lb | OR 117 | draw 0 | jockey Mark Walsh | trainer E Bolger (14d 0/0) | headgear - | last run 190 days | form 932-62 | MARKET 21.4% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    comment: Park That arrives off a second last time out, and he has been in the frame in three of his last five, with a third and another second along the way; he has run over today's trip and on this going. The one concern is a 190-day absence, with 165 lb to carry.
    DATA: model 23.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 21 Mar Navan Chase 17f Soft To Heavy 2/9; 15 May Kilbeggan Chase 20.4f Good 6/14; 6 Jun Punchestown Chase 16.2f Good To Yielding 2/10
    DATA for: Official rating 117, 8 lb above field average; Last-run finishing speed +3.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 8 lb more than average; Returns from a 190-day break; Race comments mention jumping mistakes in 2 of its last 4 runs
- Champagne Jury (hrs_40096035) | 7yo G | 166lb | OR 118 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 3/37) | headgear t | last run 29 days | form 3154-5 | MARKET 17.5% | 09:00 median 4.50 | Matchbook 5.40
    comment: A win four starts back also stands out, though 166 lb is a big weight to carry.
    DATA: model 8.1% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 14 Feb Gowran Park Chase 19.3f Heavy 5/8; 8 Mar Naas Chase 20f Soft To Heavy 4/7; 14 Nov Navan (IRE) Chase 17f Yielding 5/7
    DATA for: Official rating 118, 10 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs
- Stoneyford Lady (hrs_38649737) | 7yo M | 157lb | OR 109 | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 4/33) | headgear tp | last run 31 days | form 534F21 | MARKET 16.3% | 09:00 median 4.50 | Matchbook 6.40
    comment: In her favour, she has run over today's trip and going before, and a 31-day break is no concern.
    DATA: model 18.5% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 11 Sep Ballinrobe Chase 17.2f Good To Yielding F/16; 4 Oct Killarney Chase 17f Good To Yielding 2/10; 12 Nov Thurles (IRE) Chase 18f Good 1/12 fig 110
    DATA for: Best recent form figure 110, 8 lb above field average; Last-run finishing speed +6.5% vs that field (finished strongly); Has won at this trip or further
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Piccolo Player (hrs_58347555) | 5yo G | 143lb | OR 95 | draw 0 | jockey Michael Kenneally(3) | trainer John Patrick Ryan (14d 0/7) | headgear - | last run 12 days | form 334588 | MARKET 12.9% | 09:00 median 6.50 | Matchbook 7.40
    comment: Piccolo Player has slid from thirds six and five starts back to back-to-back eighths, and he's yet to win in his last six, though 12 days since his last run keeps him fresh and he has run over today's trip and going.
    DATA: model 6.1% | style Held up (led 3% of runs) | runs in data 13 | last 3: 11 Oct Cork Chase 17.6f Good 5/8; 25 Oct Galway (IRE) Chase 18f Soft To Heavy 8/13 fig 86; 1 Dec Clonmel (IRE) Chase 18f Yielding To Soft 8/14 fig 87
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 87, 14 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 95, 14 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Saveforarainyday (hrs_50188831) | 5yo M | 163lb | OR 115 | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 3/37) | headgear h | last run 22 days | form 100-50 | MARKET 11.2% | 09:00 median 8.00 | Matchbook 8.20
    comment: Saveforarainyday has run over today's trip and on the going, and a win five starts back shows she has the ability, while 22 days since her last run suggests she's fresh enough.
    DATA: model 10.0% | style Held up (led 4% of runs) | runs in data 5 | last 3: 1 May Punchestown Hurdle 16.2f Yielding 11/24; 4 Nov Wexford (IRE) Chase 15.5f Yielding 5/9 fig 107; 21 Nov Punchestown (IRE) Chase 19f Good To Yielding 10/18
    DATA for: Best recent form figure 107, 6 lb above field average; Official rating 115, 6 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Carries 6 lb more than average
- Oh Janey (hrs_40920390) | 6yo M | 150lb | OR 102 | draw 0 | jockey Sam Ewing | trainer S. R. B. Crawford (14d 2/11) | headgear t | last run 34 days | form -65835 | MARKET 8.6% | 09:00 median 9.50 | Matchbook 11.50
    comment: She has run over today's trip and going and has a 34-day break behind her, but 150 lb is a big ask.
    DATA: model 8.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 9 Aug Downpatrick Hurdle 21.8f Good 8/10; 9 Oct Downpatrick Chase 19.5f Good 3/8; 9 Nov Carlisle Chase 20f Good 5/7 fig 102
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 102, 6 lb below field average
- Kotkito Bello (hrs_39959402) | 6yo G | 160lb | OR 112 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/26) | headgear p | last run 238 days | form 115P8- | MARKET 5.8% | 09:00 median 15.00 | Matchbook 16.00
    comment: The risk is a 238-day absence after an eighth last time out and a pulled up two starts back.
    DATA: model 9.2% | style Leader (led 79% of runs) | runs in data 3 | last 3: 1 Feb Leopardstown Hurdle 16f Heavy 5/19; 4 Apr Fairyhouse Hurdle 16f Yielding To Soft PU/18; 19 Apr Tramore Chase 15.5f Yielding 8/8
    DATA against: Last-run finishing speed -10.9% vs that field (faded); Returns from a 238-day break; Pulled up in 1 of its last 3 jumps runs
- Gimme A Buzz (hrs_45598476) | 6yo G | 158lb | OR 110 | draw 0 | jockey Simon Torrens | trainer E Bolger (14d 0/0) | headgear - | last run 530 days | form 6/117- | MARKET 3.0% | 09:00 median 26.00 | Matchbook 36.00
    comment: Won twice in his last four starts, taking a first two and three starts back, but he was seventh last time out and returns after a 530-day absence, carrying 158 lb off an official mark of 110.
    DATA: model 7.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 530-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Mount Frisco (hrs_35025529) | 7yo G | 153lb | OR 105 | draw 0 | jockey Daniel King | trainer John Patrick Ryan (14d 0/7) | headgear - | last run 36 days | form 33F-07 | MARKET 2.1% | 09:00 median 41.00 | Matchbook 50.00
    comment: Mount Frisco has twice finished third, four and five starts back, and has run over today's trip and going, but he was only seventh last time out after a fall and an unplaced effort.
    DATA: model 4.8% | style Leader (led 23% of runs) | runs in data 12 | last 3: 19 Apr Tramore Chase 21.6f Yielding F/12; 25 Oct Galway (IRE) Chase 18f Soft To Heavy 10/13; 7 Nov Gowran Park (IRE) Chase 16f Good 7/7
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs
- Workinonadream (hrs_37068143) | 8yo M | 150lb | OR 102 | draw 0 | jockey Alix Balfe(7) | trainer Tom Dreaper (14d 0/1) | headgear - | last run 29 days | form 30P-46 | MARKET 1.3% | 09:00 median 81.00 | Matchbook 110.00
    comment: She has run over today's trip and going, but 150 lb is a big ask.
    DATA: model 3.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) Chase 17f Yielding 6/7
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 102, 6 lb below field average; Last-run finishing speed -4.0% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on

## 2:17 Navan | race_id rac_32307532348 | Irish Stallion Farms EBF Handicap Steeplechase
Chase |  | 2m4f120y | going Yielding | Turf | 17 runners | rating band - | age 4yo+
DATA pace: Lone leader - Minella Post is the only habitual front-runner and may be allowed an easy lead.
- Potters Pal (hrs_50188432) | 5yo G | 162lb | OR 115 | draw 0 | jockey Daniel King | trainer G Mangan (14d 1/1) | headgear ht | last run 12 days | form P-3121 | MARKET 17.4% | 09:00 median 4.50 | Matchbook 5.00 | CHECK (skip line 4.27)
    comment: Potters Pal arrives in cracking form, a winner last time out, a second two starts back, and a winner three starts back, and he's fresh from a run 12 days ago, with experience of today's going.
    DATA: model 7.0% | style Held up (led 3% of runs) | runs in data 9 | last 3: 25 Sep Listowel Chase 19f Good To Yielding 1/14; 12 Nov Thurles (IRE) Chase 18f Good 2/12 fig 112; 1 Dec Clonmel (IRE) Chase 18f Yielding To Soft 1/14 fig 111
    DATA for: Best recent form figure 112, 12 lb above field average; Official rating 115, 9 lb above field average; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Takenasred (hrs_37890734) | 8yo G | 157lb | OR 110 | draw 0 | jockey Sam Ewing | trainer S. R. B. Crawford (14d 2/11) | headgear h | last run 35 days | form 40-352 | MARKET 13.9% | 09:00 median 4.50 | Matchbook 7.60
    comment: Takenasred showed his hand with a second last time out, backed by a third three starts back, and he has run over today's trip and on this going before.
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 6 | last 3: 4 May Down Royal Chase 19.7f Good 3/6; 10 Oct Fairyhouse Chase 16.5f Good 5/6; 8 Nov Naas (IRE) Chase 20f Good To Yielding 2/9 fig 109
    DATA for: Best recent form figure 109, 9 lb above field average; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Prince Palace (hrs_34361320) | 8yo G | 147lb | OR 100 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/26) | headgear p | last run 49 days | form 057P2D | MARKET 10.6% | 09:00 median 7.00 | Matchbook 8.60
    DATA: model 5.4% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 4 Sep Kilbeggan Chase 20.4f Good To Yielding PU/13; 6 Oct Galway Chase 22.5f Yielding To Soft 2/8; 25 Oct Galway (IRE) Chase 18f Soft To Heavy 12/13
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 100, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Another Challenge (hrs_39996418) | 6yo G | 141lb | OR 94 | draw 0 | jockey Phillip Enright | trainer Oliver McKiernan (14d 0/4) | headgear - | last run 40 days | form 2-7110 | MARKET 7.4% | 09:00 median 10.00 | Matchbook 12.50
    comment: He has run over today's trip and going, yet 90 against an official 94 makes him hard to fancy.
    DATA: model 12.9% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 4 Aug Roscommon Chase 21.6f Yielding To Soft 1/13; 13 Oct Punchestown Hurdle 20f Good 1/15; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 12/15
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average
    DATA against: Official rating 94, 12 lb below field average; Last-run finishing speed -3.0% vs that field (faded)
- Bigbraveboy (hrs_37890664) | 8yo G | 148lb | OR 101 | draw 0 | jockey Brian Hayes | trainer James William Hannon (14d 0/2) | headgear - | last run 49 days | form 437P-4 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 11.50
    DATA: model 4.6% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 8 Feb Navan Chase 24f Heavy 7/17; 5 Mar Thurles Chase 21.5f Soft PU/15; 25 Oct Galway (IRE) Chase 18f Soft To Heavy 4/13 fig 98
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 101, 5 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Jupiter Du Gite (hrs_33205151) | 7yo G | 159lb | OR 112 | draw 0 | jockey Keith Donoghue | trainer T Hogan (14d 0/0) | headgear ht | last run 21 days | form -22986 | MARKET 6.6% | 09:00 median 11.00 | Matchbook 14.00
    DATA: model 8.0% | style Held up (led 3% of runs) | runs in data 9 | last 3: 11 Sep Ballinrobe Hurdle 21.9f Good To Yielding 9/14; 25 Oct Galway (IRE) Chase 22.5f Soft To Heavy 8/9; 22 Nov Cork (IRE) Chase 21f Yielding To Soft 6/16 fig 106
    DATA for: Best recent form figure 106, 6 lb above field average; Official rating 112, 6 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average
- Minella Post (hrs_38305260) | 7yo G | 156lb | OR 109 | draw 0 | jockey James Smith(3) | trainer Thomas Gibney (14d 0/3) | headgear - | last run 36 days | form FP2644 | MARKET 5.4% | 09:00 median 12.00 | Matchbook 19.50
    comment: Minella Post has been fourth in his last two outings, and a second four starts back shows he can get involved, but he is winless in his last six and has a pulled up and a fall further back. He has run over today's trip and going, though 156 lb and a 36-day break give him plenty to do.
    DATA: model 7.1% | style Leader (led 43% of runs) | runs in data 7 | last 3: 19 Sep Navan Hurdle 15.8f Good 6/16; 10 Oct Fairyhouse Chase 16.5f Good 4/6; 7 Nov Gowran Park (IRE) Chase 20f Good 4/10 fig 90
    DATA for: Pace: may get an uncontested lead
    DATA against: Best recent form figure 90, 10 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 5 jumps runs
- Bridie's Beau (hrs_39109581) | 7yo G | 166lb | OR 119 | draw 0 | jockey Eoin Staples(5) | trainer Gavin Cromwell (14d 3/37) | headgear t | last run 196 days | form 20P0-P | MARKET 4.9% | 09:00 median 15.00 | Matchbook 19.00
    comment: The main risk is fitness, given he was pulled up last time out and has been off for 196 days.
    DATA: model 5.8% | style Held up (led 3% of runs) | runs in data 4 | last 3: 21 Mar Navan Chase 23.7f Soft To Heavy PU/12; 30 Apr Punchestown Hurdle 23.5f Yielding 13/24; 31 May Kilbeggan Chase 20.4f Yielding PU/11
    DATA for: Official rating 119, 13 lb above field average
    DATA against: Poor recent finishing positions; Carries 13 lb more than average; Returns from a 196-day break; Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 2 of its last 4 jumps runs
- Three In A Row (hrs_33274724) | 8yo G | 153lb | OR 106 | draw 0 | jockey Ricky Doyle | trainer A L T Moore (14d 0/1) | headgear - | last run 212 days | form 2642-P | MARKET 4.9% | 09:00 median 15.00 | Matchbook 19.00
    comment: Pulled up last time out and off for 212 days since, he's yet to win in his last five, though a second two starts back and another five starts back show he can go close, and he has run over today's distance and going.
    DATA: model 8.1% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 21 Mar Navan Chase 17f Soft To Heavy 4/9; 10 Apr Wexford Chase 19.5f Good To Yielding 2/9; 15 May Kilbeggan Chase 20.4f Good PU/14
    DATA against: Returns from a 212-day break; Pulled up in 1 of its last 5 jumps runs
- Duffys Hodey (hrs_23961623) | 9yo G | 150lb | OR 103 | draw 0 | jockey Shane O'Callaghan(3) | trainer P. J. Rothwell (14d 2/26) | headgear p | last run 49 days | form 7813-7 | MARKET 4.6% | 09:00 median 15.00 | Matchbook 23.00
    comment: Beaten into seventh last time out and a seventh five starts back too, Duffys Hodey is hard to fancy after 49 days off, though he has a win three starts back and a third two starts back, and has run over today's trip and going.
    DATA: model 6.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 31 Mar Limerick Chase 19.6f Soft 1/11; 10 Apr Wexford Chase 19.5f Good To Yielding 3/9; 25 Oct Wexford (IRE) Chase 19.5f Soft 7/10 fig 92
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 92, 8 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 3 of its last 5 runs
- Along The Way (hrs_39698995) | 6yo G | 147lb | OR 100 | draw 0 | jockey Simon Torrens | trainer Eddie & Patrick Harty (14d 1/5) | headgear ht | last run 49 days | form /064-7 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 21.00
    comment: Along The Way is winless in his last four, finishing seventh last time out and a fourth two starts back, and he returns after 49 days off.
    DATA: model 2.0% | style Held up (led 4% of runs) | runs in data 4 | last 3: 3 Mar Leopardstown Chase 21.5f Soft 6/9; 2 Apr Clonmel Chase 20f Soft 4/5; 25 Oct Galway (IRE) Chase 18f Soft To Heavy 7/13 fig 92
    DATA for: Trainer 20% wins (1/5), last 14 days; Carries 6 lb less than average
    DATA against: Best recent form figure 92, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 100, 6 lb below field average
- Kelya (hrs_46697742) | 6yo M | 154lb | OR 107 | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 1/9) | headgear t (1st time) | last run 21 days | form 37/53P | MARKET 3.9% | 09:00 median 19.00 | Matchbook 23.00
    comment: Pulled up last time out, Kelya is winless in her last five and hard to fancy, though a third two starts back and a third five starts back show she can get involved, and she has run on today's going before.
    DATA: model 8.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 8 Aug Wexford Chase 19.1f Good 5/6; 25 Oct Wexford (IRE) Chase 19.5f Soft 3/13 fig 98; 22 Nov Cork (IRE) Chase 21f Yielding To Soft PU/13
    DATA for: First-time headgear
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 3 jumps runs
- Must Go Now (hrs_32401943) | 9yo G | 151lb | OR 104 | draw 0 | jockey Philip Byrnes | trainer Edward Cawley (14d 0/4) | headgear p | last run 28 days | form 09-08P | MARKET 2.8% | 09:00 median 27.00 | Matchbook 34.00
    comment: Carrying 151 lb off 104 is the burden to overcome.
    DATA: model 3.8% | style Held up (led 4% of runs) | runs in data 8 | last 3: 25 May Ballinrobe Chase 17.2f Good 10/12; 8 Jun Roscommon Chase 16.5f Yielding To Soft 8/14; 15 Nov Navan (IRE) Hurdle 21f Good To Yielding PU/16
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Soloman Lane (hrs_23111326) | 11yo G | 161lb | OR 114 | draw 0 | jockey Liam McKenna(3) | trainer Martin Hassett (14d 0/2) | headgear - | last run 14 days | form /410-P | MARKET 2.6% | 09:00 median 21.00 | Matchbook 60.00
    comment: Soloman Lane won three starts back and has run over today's trip and going, but he was pulled up last time out and unplaced the run before, so the form has tailed off.
    DATA: model 4.6% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 11 Jan Punchestown Chase 22.6f Soft 11/13; 29 Nov Fairyhouse (IRE) Chase 21f Yielding PU/11
    DATA for: Official rating 114, 8 lb above field average
    DATA against: Carries 8 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Aged 11, older than most of this field
- Secrecies Of Stone (hrs_29226568) | 8yo G | 141lb | OR 94 | draw 0 | jockey Conor Stone-Walsh | trainer Paul Nolan (14d 1/16) | headgear b | last run 144 days | form 9-4PPP | MARKET 1.4% | 09:00 median 34.00 | Matchbook 100.00
    comment: Pulled up in each of his last three starts and winless in his last five, Secrecies Of Stone returns after 144 days off, though he has run over today's trip and going before.
    DATA: model 3.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 6 Jun Punchestown Chase 24.7f Good To Yielding PU/16; 30 Jun Wexford Chase 23f Good PU/12; 22 Jul Wexford Chase 24.7f Good PU/15
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 94, 12 lb below field average; Poor recent finishing positions; Returns from a 144-day break; Pulled up in 3 of its last 5 jumps runs
- One Horse Army (hrs_23906106) | 9yo G | 154lb | OR 107 | draw 0 | jockey Aidan Kelly | trainer Padraig Roche (14d 0/3) | headgear - | last run 211 days | form 591F-P | MARKET 1.3% | 09:00 median 41.00 | Matchbook 120.00
    comment: One Horse Army pulled up last time out and fell two starts back, so his only recent bright spot is a win three starts back, and he returns after 211 days off.
    DATA: model 5.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 21 Feb Fairyhouse Chase 23.8f Heavy 1/13; 20 Mar Newbury Chase 22.4f Good To Soft F/11; 16 May Wexford Chase 25.5f Good To Yielding PU/11
    DATA for: Has won at this trip or further
    DATA against: Returns from a 211-day break; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Secret She Keeps (hrs_24228596) | 9yo M | 155lb | OR 108 | draw 0 | jockey Mr D Doyle(5) | trainer Timothy Doyle (14d 0/2) | headgear - | last run 14 days | form 4/P4-P | MARKET 0.7% | 09:00 median 81.00 | Matchbook 240.00
    comment: The risk is plain: she is winless in recent starts and has been pulled up twice, off 155 lb.
    DATA: model 2.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 4 Apr Fairyhouse Chase 21.2f Yielding To Soft 4/10; 29 Nov Fairyhouse (IRE) Chase 21f Yielding PU/11
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs

## 2:52 Navan | race_id rac_32307534285 | Irish Stallion Farms EBF Handicap Steeplechase
Chase |  | 3m0f0y | going Yielding | Turf | 13 runners | rating band - | age 4yo+
DATA pace: Lone leader - Anodandawink is the only habitual front-runner and may be allowed an easy lead.
- Daydream Nation (hrs_41190002) | 6yo G | 166lb | OR 120 | draw 0 | jockey Alan O'Sullivan(5) | trainer William Harvey (14d 0/2) | headgear p | last run 44 days | form 30-535 | MARKET 20.8% | 09:00 median 4.00 | Matchbook 4.30 | CHECK (skip line 3.80)
    DATA: model 7.2% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 7 Sep Galway Chase 18.2f Yielding 5/6; 3 Oct Gowran Park Chase 20f Good To Yielding 3/8; 30 Oct Down Royal (IRE) Chase 20f Good 5/7 fig 117
    DATA for: Best recent form figure 117, 12 lb above field average; Official rating 120, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- So They Tell Me (hrs_34775083) | 7yo G | 151lb | OR 105 | draw 0 | jockey Aidan Kelly | trainer Padraig Roche (14d 0/3) | headgear t (1st time) | last run 286 days | form P8P35- | MARKET 12.7% | 09:00 median 6.00 | Matchbook 7.40
    comment: Winless in his last five, with two pulled up and an eighth in that sequence, and a 286-day absence adds rust to the worry, so he is hard to fancy under 151 lb. On the plus side, he was third two starts back, was fifth last time, and has run over today's trip and going.
    DATA: model 10.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 1 Jan Fairyhouse Chase 21.8f Yielding PU/7; 8 Feb Navan Chase 24f Heavy 3/17; 2 Mar Leopardstown Chase 28.3f Soft To Heavy 5/13
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Official rating 105, 6 lb below field average; Returns from a 286-day break; Race comments mention jumping mistakes in 2 of its last 3 runs; Pulled up in 1 of its last 3 jumps runs
- Maxi Mac Gold (hrs_34253772) | 7yo G | 163lb | OR 117 | draw 0 | jockey Eoin Staples(5) | trainer Paul Nolan (14d 1/16) | headgear tb | last run 166 days | form 82P4-3 | MARKET 10.1% | 09:00 median 7.50 | Matchbook 9.60
    comment: The risk is a 166-day absence, with 163 lb to carry.
    DATA: model 9.1% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 21 Mar Navan Chase 23.7f Soft To Heavy PU/12; 24 Apr Kilbeggan Chase 22.3f Good To Yielding 4/12; 30 Jun Wexford Chase 19.5f Good 3/10
    DATA for: Official rating 117, 6 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Carries 6 lb more than average; Returns from a 166-day break; Pulled up in 1 of its last 4 jumps runs
- Leni's Law (hrs_59961454) | 7yo G | 145lb | OR 99 | draw 0 | jockey Simon Torrens | trainer Liz Doyle (14d 0/2) | headgear - | last run 19 days | form 0-7454 | MARKET 9.3% | 09:00 median 9.00 | Matchbook 9.60
    comment: Leni's Law is yet to win in his last five starts, finishing a fourth last time out, a fifth two starts back and a fourth three starts back, which makes him hard to fancy under 145 lb. On the plus side, he's back after just 19 days and has run on today's going before.
    DATA: model 6.0% | style Held up (led 3% of runs) | runs in data 8 | last 3: 3 Oct Gowran Park Chase 20f Good To Yielding 4/8; 25 Oct Galway (IRE) Chase 18f Soft To Heavy 5/13 fig 97; 24 Nov Tramore (IRE) Chase 21.5f Soft 4/13 fig 96
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 97, 8 lb below field average; Official rating 99, 12 lb below field average
- Onethreefivenotout (hrs_23274237) | 10yo G | 156lb | OR 110 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 6/50) | headgear p | last run 14 days | form P2FU-3 | MARKET 8.6% | 09:00 median 8.00 | Matchbook 12.50
    comment: Onethreefivenotout is back quickly after a third last time out, and he has run over today's trip and going before, but a fall and an unseated rider in his last three starts raise doubts over jumping.
    DATA: model 6.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Anodandawink (hrs_50188852) | 5yo G | 164lb | OR 118 | draw 0 | jockey Mark Walsh | trainer Ciaran Murphy (14d 0/7) | headgear p | last run 64 days | form 921116 | MARKET 8.3% | 09:00 median 8.50 | Matchbook 13.00
    comment: Three wins in his last six starts, including a hat-trick before a sixth last time out, shows he has ability, and he has run over today's trip and going.
    DATA: model 16.6% | style Leader (led 43% of runs) | runs in data 9 | last 3: 8 Aug Kilbeggan Chase 25.2f Good 1/4; 18 Sep Downpatrick Chase 23.5f Good 1/15; 10 Oct Fairyhouse Chase 24.5f Good 6/9
    DATA for: Official rating 118, 7 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Mywayofthinkin (hrs_38649653) | 7yo G | 160lb | OR 114 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 3/37) | headgear t | last run 35 days | form 9040-8 | MARKET 7.6% | 09:00 median 10.00 | Matchbook 12.50
    comment: The risk is the 160 lb burden.
    DATA: model 6.1% | style Held up (led 5% of runs) | runs in data 2 | last 3: 22 Feb Naas Chase 20f Heavy 10/12; 8 Nov Naas (IRE) Chase 20f Good To Yielding 8/9
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- Ney (hrs_24372733) | 8yo G | 166lb | OR 120 | draw 0 | jockey Kieren Buckley | trainer Edward Buckley (14d 0/0) | headgear p | last run 21 days | form 5627-6 | MARKET 5.4% | 09:00 median 15.00 | Matchbook 18.00
    comment: Ney has run over today's trip and on this going, and a second three starts back shows he can get involved, but he's finished sixth and seventh in his last two and is yet to win in recent starts.
    DATA: model 12.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 11 Jan Punchestown Chase 22.6f Soft 2/13; 15 Feb Punchestown Chase 27.3f Heavy 7/14; 22 Nov Cork (IRE) Hurdle 24f Soft 6/16 fig 103
    DATA for: Official rating 120, 9 lb above field average
    DATA against: Recent figures 17 lb below its current mark (looks high in the weights); Carries 9 lb more than average
- Born Bright (hrs_39021472) | 7yo M | 156lb | OR 110 | draw 0 | jockey James Smith(3) | trainer Ms Claire O'Connell (14d 0/7) | headgear p | last run 17 days | form -34PP6 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 23.00
    comment: Born Bright is winless in her last five, with a sixth last time out following two pulled-up runs, though she was third five starts back and is back after 17 days.
    DATA: model 4.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 26 Sep Listowel Chase 23.8f Good PU/14; 3 Oct Gowran Park Hurdle 24.2f Good To Yielding PU/11; 26 Nov Thurles (IRE) Chase 25.5f Good 6/14 fig 108
    DATA against: Poor recent finishing positions; Pulled up in 2 of its last 5 jumps runs
- Kingkong Ciergues (hrs_40786319) | 6yo G | 147lb | OR 101 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 2/26) | headgear p | last run 285 days | form 421PP- | MARKET 3.8% | 09:00 median 21.00 | Matchbook 26.00
    comment: Pulled up in his last two starts and absent for 285 days, Kingkong Ciergues is hard to fancy, though he has run over today's trip and going and was a winner three starts back.
    DATA: model 6.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 22 Jan Gowran Park Hurdle 23.5f Heavy PU/15; 3 Mar Leopardstown Hurdle 24f Soft PU/10
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 101, 10 lb below field average; Returns from a 285-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 2 of its last 2 jumps runs; First run over fences in our data
- Smallcraftwarning (hrs_31083213) | 9yo G | 144lb | OR 98 | draw 0 | jockey Daniel King | trainer John Patrick Ryan (14d 0/7) | headgear - | last run 17 days | form 12F640 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 32.00
    comment: Hard to fancy after an unplaced effort last time, a sixth three starts back and a fall four starts back, with his only win coming six runs ago.
    DATA: model 3.7% | style Held up (led 4% of runs) | runs in data 18 | last 3: 5 Nov Clonmel (IRE) Hurdle 24f Good 6/7 fig 106; 19 Nov Thurles (IRE) Chase 22f Good 4/12 fig 96; 26 Nov Thurles (IRE) Chase 25.5f Good 12/14
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Carries 13 lb less than average
    DATA against: Official rating 98, 13 lb below field average; Last-run finishing speed -7.4% vs that field (faded); Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- No Time To Wait (hrs_29226225) | 8yo G | 164lb | OR 118 | draw 0 | jockey Danny Mullins | trainer John McConnell (14d 2/24) | headgear tv | last run 71 days | form 04PP-4 | MARKET 3.3% | 09:00 median 23.00 | Matchbook 30.00
    DATA: model 6.6% | style Held up (led 3% of runs) | runs in data 4 | last 3: 12 Mar Cheltenham Chase 26.3f Good PU/23; 2 May Punchestown Chase 24.5f Yielding PU/21; 3 Oct Gowran Park Chase 24f Good To Yielding 4/6
    DATA for: Official rating 118, 7 lb above field average
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 3 of its last 4 runs; Pulled up in 2 of its last 4 jumps runs
- Clonmeen (hrs_23165324) | 11yo G | 158lb | OR 112 | draw 0 | jockey Brian Hayes | trainer William P Murphy (14d 0/0) | headgear b | last run 14 days | form 941P-9 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 50.00
    comment: Clonmeen won three starts back, but he was pulled up two runs ago and finished ninth last time out, so the form is patchy.
    DATA: model 4.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 6 Apr Fairyhouse Chase 24.5f Yielding To Soft 1/17; 2 May Punchestown Chase 24.5f Yielding PU/21; 29 Nov Fairyhouse (IRE) Chase 29.5f Yielding 9/14 fig 99
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 99, 6 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Pulled up in 1 of its last 4 jumps runs; Aged 11, older than most of this field

## 3:27 Navan | race_id rac_32307536222 | Irish Stallion Farms EBF Future Champions Flat Race (Listed)
NH Flat | Class 1 | 2m0f0y | going Yielding | Turf | 7 runners | rating band - | age 4-6yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Oh My Word (hrs_58745827) | 5yo G | 168lb | OR - | draw 0 | jockey Mr Finian Maguire | trainer A. J. Martin (14d 0/6) | headgear - | last run 364 days | form 11- | MARKET 26.5% | 09:00 median 3.25 | Matchbook 3.45 | CHECK (skip line 3.09)
    comment: Back-to-back winners in his last two starts, Oh My Word has won last time out and again two starts back, and he has run over today's trip before.
    DATA: model 13.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 364-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Ealu (hrs_51558052) | 5yo M | 157lb | OR - | draw 0 | jockey Mr J L Gleeson | trainer S Curling (14d 0/2) | headgear - | last run 285 days | form F1- | MARKET 22.7% | 09:00 median 3.95 | Matchbook 3.95
    comment: Ealu won last time out, but she fell two starts back and returns after 285 days off, which is a lot to ask under 157 lb.
    DATA: model 17.2% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 3 Mar Leopardstown NH Flat 16f Soft 1/8
    DATA for: Last-run finishing speed +9.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 285-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Ifuknowuknow (hrs_57718808) | 5yo G | 164lb | OR - | draw 0 | jockey Miss A B O'Connor | trainer S G Carey (14d 0/3) | headgear - | last run 22 days | form 67-121 | MARKET 14.4% | 09:00 median 6.00 | Matchbook 6.60
    comment: Ifuknowuknow arrives in cracking nick, a winner last time out, a second two starts back, and a winner three starts back, with a fresh 22 days since his last run and experience of today's trip and going. The one risk is the hefty 164 lb he must carry.
    DATA: model 11.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 18 Sep Downpatrick NH Flat 17.8f Good 1/12; 30 Oct Down Royal (IRE) NH Flat 17f Good To Yielding 2/8 fig 111; 21 Nov Punchestown (IRE) NH Flat 16.5f Good To Yielding 1/9 fig 111
    DATA for: Has won at this trip or further; Good recent finishing positions
- Klassical Kid (hrs_17393626740) | 4yo G | 164lb | OR - | draw 0 | jockey Mr P. W. Mullins | trainer Colm Ryan (14d 0/1) | headgear - | last run 63 days | form 1 | MARKET 12.7% | 09:00 median 7.00 | Matchbook 7.20
    DATA: model 13.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Oct Cork NH Flat 19f Good 1/7
    DATA for: Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Heron Hill (hrs_17395255906) | 4yo G | 164lb | OR - | draw 0 | jockey Mr D G Lavery | trainer Gavin Cromwell (14d 3/37) | headgear - | last run 33 days | form 1-1 | MARKET 10.8% | 09:00 median 7.00 | Matchbook 10.50
    comment: The main risk is a 33-day break since that latest win, plus 164 lb on his back.
    DATA: model 10.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 10 Nov Fairyhouse (IRE) NH Flat 16f Good To Yielding 1/5 fig 112
    DATA for: Best recent form figure 112, 4 lb above field average; Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Nine Toes Tim (hrs_59429482) | 5yo G | 164lb | OR - | draw 0 | jockey Mr E Mahon | trainer S. R. B. Crawford (14d 2/11) | headgear - | last run 29 days | form 2-2 | MARKET 6.7% | 09:00 median 13.00 | Matchbook 14.00
    comment: Nine Toes Tim has finished second last time out, and a second two starts back, though he is still yet to win in recent form.
    DATA: model 7.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Nov Navan (IRE) NH Flat 16f Good To Yielding 2/9 fig 109
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Ballydonagh Girl (hrs_17394410033) | 5yo M | 157lb | OR - | draw 0 | jockey Mr H C Swan | trainer Gordon Elliott (14d 6/50) | headgear - | last run 35 days | form 1-1 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 16.00
    comment: Ballydonagh Girl arrives off back-to-back wins, the latest last time out 35 days ago, and has run over today's trip, but carrying 157 lb is a hefty burden.
    DATA: model 26.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 8 Nov Naas (IRE) NH Flat 16f Good To Yielding 1/17 fig 100
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 100, 8 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
