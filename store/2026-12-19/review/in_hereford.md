# Card review packet: Hereford, 2026-12-19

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
{"meeting": "hereford", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:50 Hereford | race_id rac_32308055338 | Tallis Amos Group Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m0f53y | going Good To Soft | Turf | 14 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Lairig Mor, Moscow Star). A fair, even gallop is most likely.
- Soviet Sailor (hrs_17394320335) | 5yo G | 156lb | OR - | draw 0 | jockey Daniel Sansom(3) | trainer Seamus Mullins (14d 1/10) | headgear - | last run 29 days | form 13 | MARKET 33.7% | 09:00 median 2.38 | Matchbook 2.78
    DATA: model 8.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 25 Oct Market Rasen NH Flat 16.5f Good To Soft 1/4 fig 98; 20 Nov Chepstow Hurdle 16f Soft 3/13 fig 104
    DATA for: Last-run finishing speed +7.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Legend d'Airy (hrs_62908475) | 5yo G | 163lb | OR - | draw 0 | jockey Beau Morgan(5) | trainer Ben Pauling (14d 5/19) | headgear - | last run 24 days | form 2-361 | MARKET 25.4% | 09:00 median 3.25 | Matchbook 3.65
    DATA: model 11.3% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 9 May Warwick NH Flat 16f Good 3/5; 27 Oct Bangor-on-Dee Hurdle 16.5f Good 6/11 fig 100; 25 Nov Hereford Hurdle 16f Good 1/10 fig 108
    DATA for: Best recent form figure 108, 6 lb above field average; Trainer 26% wins (5/19), last 14 days; Last-run finishing speed +5.4% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Stars Align (hrs_59710777) | 4yo F | 149lb | OR - | draw 0 | jockey Robert Dunne | trainer Nicky Henderson (14d 5/19) | headgear - | last run 338 days | form 1- | MARKET 15.7% | 09:00 median 4.50 | Matchbook 6.80
    DATA: model 15.8% | style Unknown | runs in data 1 | last 3: 15 Jan Ludlow NH Flat 15.8f Good To Soft 1/11
    DATA for: Trainer 26% wins (5/19), last 14 days; Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 338-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Moscow Star (hrs_60250064) | 4yo G | 156lb | OR 107 | draw 0 | jockey David Bass | trainer Oliver Signy (14d 0/1) | headgear t | last run 37 days | form 54-022 | MARKET 12.0% | 09:00 median 7.00 | Matchbook 7.40
    DATA: model 12.7% | style Prominent (led 43% of runs) | runs in data 6 | last 3: 6 May Fontwell Hurdle 17.7f Good 10/14; 18 Oct Sedgefield Hurdle 17f Good 2/8 fig 104; 12 Nov Hereford Hurdle 16f Good To Firm 2/12 fig 107
    DATA for: Best recent form figure 107, 5 lb above field average; Last-run finishing speed +4.2% vs that field (finished strongly); Good recent finishing positions
- Lairig Mor (hrs_63323554) | 4yo G | 156lb | OR - | draw 0 | jockey Tom Cannon | trainer Ben Case (14d 1/7) | headgear h | last run 200 days | form 1 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 19.00
    DATA: model 11.2% | style Leader (led 57% of runs) | runs in data 1 | last 3: 2 Jun Southwell NH Flat 15.8f Good 1/6
    DATA for: Last-run finishing speed +4.9% vs that field (finished strongly); Has won at this trip or further
    DATA against: Returns from a 200-day break; Lightly raced: 1 run in our data, so the model has little to go on
- The Mad Poet (hrs_50907157) | 5yo G | 156lb | OR - | draw 0 | jockey Harry Atkins(5) | trainer Dan Skelton (14d 18/87) | headgear - | last run 13 days | form /56-48 | MARKET 3.4% | 09:00 median 26.00 | Matchbook 28.00
    DATA: model 10.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 21 Mar Newbury NH Flat 16.3f Good To Soft 6/20; 6 Nov Fontwell Hurdle 17.5f Good 4/10; 6 Dec Huntingdon Hurdle 20.5f Good 8/9 fig 98
    DATA for: Trainer 21% wins (18/87), last 14 days
    DATA against: Best recent form figure 98, 4 lb below field average
- Teleleo (hrs_64938118) | 4yo G | 156lb | OR - | draw 0 | jockey James Best | trainer Martin Keighley (14d 1/14) | headgear - | last run 24 days | form 144 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 170.00
    DATA: model 9.7% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 22 May Worcester NH Flat 16f Good 1/10; 7 Jul Uttoxeter NH Flat 15.8f Good 4/7; 25 Nov Hereford Hurdle 19.5f Good 4/6
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -2.3% vs that field (faded)
- Silverhill Freya (hrs_17394795943) | 4yo F | 149lb | OR - | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 0/6) | headgear - | last run 15 days | form P5-47 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 280.00
    DATA: model 3.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 2 Nov Plumpton Hurdle 20.5f Good 4/7 fig 95; 4 Dec Uttoxeter Hurdle 16f Good To Soft 7/14 fig 83
    DATA against: Best recent form figure 95, 7 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Sharu (hrs_59928645) | 5yo G | 156lb | OR 100 | draw 0 | jockey Sean Houlihan | trainer Carroll Gray (14d 0/1) | headgear - | last run 24 days | form -62244 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 7.2% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 21 Jul Ballinrobe Hurdle 17.4f Good 2/13; 9 Oct Chepstow Hurdle 16.1f Good To Soft 4/10; 25 Nov Hereford Hurdle 16f Good 4/10
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly)
- Egor Flight (hrs_62941081) | 4yo G | 156lb | OR - | draw 0 | jockey Ben Poste | trainer Rosemary Gasson (14d 0/1) | headgear h | last run 13 days | form 6-9 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 310.00
    DATA: model 1.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 26 Mar Chepstow NH Flat 16.1f Good To Soft 6/10; 6 Dec Huntingdon Hurdle 20.5f Good 9/9
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Sky Charmer (hrs_17392478397) | 5yo G | 156lb | OR - | draw 0 | jockey Sam Burton(7) | trainer Alexander Gibbons (14d 0/0) | headgear - | last run 14 days | form P-P96 | MARKET 0.3% | 09:00 median 151.00 | Matchbook 310.00
    DATA: model 1.6% | style Unknown | runs in data 2 | last 3: 18 Sep Downpatrick Hurdle 17.8f Good 9/15; 5 Dec Chepstow Hurdle 19.5f Good 6/9
    DATA against: Last-run finishing speed -7.9% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Mahbury (hrs_17395939071) | 7yo G | 156lb | OR - | draw 0 | jockey Miss Clara Brewitt(7) | trainer Max Young (14d 0/2) | headgear t | last run 8 days | form P2/6U | MARKET 0.3% | 09:00 median 151.00 | Matchbook 1000.00
    DATA: model 2.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 28 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 6/8; 11 Dec Bangor-on-Dee Hurdle 16.5f Good To Soft UR/12
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs
- He's Tailor Made (hrs_62582100) | 5yo G | 156lb | OR - | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Adrian Wintle (14d 0/6) | headgear h | last run 153 days | form 85-04 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 2.3% | style Held up (led 4% of runs) | runs in data 4 | last 3: 16 Apr Hereford NH Flat 16.2f Good 5/11; 1 Jul Worcester Hurdle 16f Good 10/11; 19 Jul Stratford Hurdle 16.3f Good To Firm 4/4
    DATA against: Last-run finishing speed -7.3% vs that field (faded); Returns from a 153-day break
- Rightwillbedone (hrs_17394319292) | 4yo G | 156lb | OR - | draw 0 | jockey Tom Broughton(3) | trainer John O'Shea (14d 0/6) | headgear h (1st time) | last run 14 days | form 0P | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 2.1% | style Unknown | runs in data 2 | last 3: 5 Nov Newbury NH Flat 16.5f Good To Soft 11/11; 5 Dec Chepstow Hurdle 19.5f Good PU/9
    DATA for: First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 12:25 Hereford | race_id rac_32308057275 | Sunshine Radio Handicap Steeple Chase
Chase | Class 5 | 3m1f44y | going Good To Soft | Turf | 8 runners | rating band 0-100 | age 4yo+
DATA pace: Even - Two likely leaders (I Love You Sivola, Could Be You). A fair, even gallop is most likely.
- I Love You Sivola (hrs_29647457) | 8yo G | 157lb | OR 89 | draw 0 | jockey David Bass | trainer Max Comley (14d 0/24) | headgear p | last run 6 days | form 1D4112 | MARKET 27.8% | 09:00 median 3.00 | Matchbook 3.55 | CHECK (skip line 2.85)
    comment: I Love You Sivola arrives in cracking form, second last time out and a winner two and three starts back, and he has run over today's trip and going before. Against that, he's quick back after six days, carries 157 lb off a mark of 89, and his yard is 0/24 in the last fortnight.
    DATA: model 26.0% | style Leader (led 43% of runs) | runs in data 9 | last 3: 3 Nov Warwick Chase 25.5f Good 1/3 fig 80; 6 Nov Fontwell Hurdle 26f Good 1/4 fig 79; 13 Dec Southwell Hurdle 24.5f Good To Soft 2/7 fig 89
    DATA for: Best recent form figure 89, 9 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 24 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs
- Could Be You (hrs_49974435) | 6yo G | 149lb | OR 81 | draw 0 | jockey Dylan Johnston | trainer Neil Mulholland (14d 5/28) | headgear p (1st time) | last run 25 days | form -F8513 | MARKET 20.3% | 09:00 median 4.33 | Matchbook 4.70
    DATA: model 15.1% | style Leader (led 38% of runs) | runs in data 8 | last 3: 1 Oct Southwell Hurdle 24.3f Good 5/8; 2 Nov Plumpton Chase 25.5f Good 1/4 fig 76; 24 Nov Southwell Chase 24.5f Good 3/9 fig 74
    DATA for: Has won at this trip or further; Good recent finishing positions; First-time headgear
    DATA against: Best recent form figure 76, 4 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Johnny Boy (hrs_38580577) | 7yo G | 159lb | OR 91 | draw 0 | jockey Murray Dodd(5) | trainer Venetia Williams (14d 3/20) | headgear - | last run 311 days | form /76P2- | MARKET 14.4% | 09:00 median 6.00 | Matchbook 6.80
    comment: The main risk is a 311-day absence, and he also carries 159 lb.
    DATA: model 9.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 30 Jan Ffos Las Hurdle 23.9f Heavy PU/10; 11 Feb Hereford Chase 25.2f Heavy 2/5
    DATA for: Official rating 91, 5 lb above field average
    DATA against: Carries 5 lb more than average; Returns from a 311-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Crac de Megaudais (hrs_35796593) | 7yo G | 146lb | OR 78 | draw 0 | jockey Benjamin Macey(5) | trainer Tom Gretton (14d 0/4) | headgear t | last run 37 days | form P-3415 | MARKET 10.9% | 09:00 median 8.50 | Matchbook 8.60
    comment: Crac de Megaudais won two starts back but was only fifth last time out, and he was pulled up five runs ago, so the form is patchy.
    DATA: model 11.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 25 May Huntingdon Chase 23.6f Good To Firm 4/4; 17 Oct Stratford Chase 22.5f Good 1/7 fig 76; 12 Nov Market Rasen Chase 21.5f Good To Soft 5/7 fig 74
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 76, 4 lb below field average; Official rating 78, 8 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Constantinian (hrs_48953170) | 6yo G | 164lb | OR 96 | draw 0 | jockey Charlie Price | trainer Oliver Signy (14d 0/1) | headgear - | last run 43 days | form 43-P85 | MARKET 10.1% | 09:00 median 8.00 | Matchbook 10.50
    comment: The main risk is a winless run in his last five starts and a 164 lb burden after 43 days off.
    DATA: model 13.9% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 5 May Ffos Las Hurdle 23.9f Good PU/7; 7 Oct Worcester Hurdle 20f Good 8/10; 6 Nov Fontwell Chase 19.5f Good To Soft 5/6
    DATA for: Official rating 96, 10 lb above field average
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Carries 10 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Tommys Charm (hrs_37701461) | 8yo G | 168lb | OR 100 | draw 0 | jockey Conor O'Farrell | trainer Kerry Lee (14d 1/6) | headgear t | last run 29 days | form P654-9 | MARKET 7.2% | 09:00 median 12.00 | Matchbook 14.00
    comment: Tommys Charm is yet to win in his last five, but a fourth two starts back shows he's capable of better than his ninth last time, and a 29-day break should have him fresh.
    DATA: model 12.0% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 15 Mar Chepstow Chase 19.4f Soft 5/5; 21 Apr Ffos Las Chase 23.8f Good 4/9; 20 Nov Chepstow Chase 23.5f Good 9/11
    DATA for: Official rating 100, 14 lb above field average
    DATA against: Last-run finishing speed -5.1% vs that field (faded); Carries 14 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Pawpaw (hrs_19902526) | 9yo G | 145lb | OR 77 | draw 0 | jockey Jamie Brace(5) | trainer D. J. Jeffreys (14d 0/4) | headgear tp | last run 16 days | form 1/P667 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.50
    comment: Pawpaw has run over today's trip and going and won five starts back, but he's finished seventh, sixth and sixth since, so the form is on a slide.
    DATA: model 4.7% | style Held up (led 5% of runs) | runs in data 4 | last 3: 12 Oct Worcester Chase 23f Good 6/9; 6 Nov Fontwell Chase 26f Good To Soft 6/6; 3 Dec Market Rasen Chase 24f Good To Soft 7/11
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 77, 9 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 4 jumps runs
- Wishful Wings (hrs_52709356) | 5yo M | 142lb | OR 74 | draw 0 | jockey Sean Houlihan | trainer Sheila Lewis (14d 0/7) | headgear - | last run 37 days | form 84U4-P | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    comment: A fourth two starts back and experience over today's trip offer a little, though 142 lb is a big ask.
    DATA: model 7.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 30 Mar Ludlow Chase 20.1f Good UR/6; 22 Apr Ludlow Hurdle 21.2f Good 4/11; 12 Nov Hereford Hurdle 25.5f Good To Firm PU/5
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 74, 12 lb below field average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs

## 1:00 Hereford | race_id rac_32308059212 | 7One7 Novices' Handicap Hurdle Race
Hurdle | Class 5 | 3m1f119y | going Good To Soft | Turf | 8 runners | rating band 0-105 | age 4yo+
DATA pace: Even - Two likely leaders (Definite Call, Of Corse I Can). A fair, even gallop is most likely.
- Wistmans Prince (hrs_40942090) | 6yo G | 149lb | OR 83 | draw 0 | jockey Conor O'Farrell | trainer Kerry Lee (14d 1/6) | headgear tp | last run 24 days | form F46-85 | MARKET 25.3% | 09:00 median 3.50 | Matchbook 3.65 | CHECK (skip line 3.32)
    comment: Wistmans Prince is yet to win in his last five, though a fifth last time out and a fourth four starts back show he's rarely disgraced, and he has run on today's going; 149 lb off a mark of 83 and a slide to eighth two starts back hold him back.
    DATA: model 17.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 Nov Fontwell Hurdle 17.5f Good 8/10; 25 Nov Hereford Hurdle 19.5f Good 5/11 fig 84
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Doctor Midas (hrs_40805576) | 6yo G | 168lb | OR 102 | draw 0 | jockey Charlie Bell(10) | trainer Henrietta C Knight (14d 1/7) | headgear t | last run 14 days | form 83-UP4 | MARKET 22.6% | 09:00 median 4.00 | Matchbook 4.00
    DATA: model 10.4% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 14 Nov Windsor Chase 22f Good UR/6; 25 Nov Hereford Chase 25f Good PU/5; 5 Dec Aintree Hurdle 24.5f Good 4/9 fig 102
    DATA for: Best recent form figure 102, 16 lb above field average; Official rating 102, 17 lb above field average
    DATA against: Carries 16 lb more than average; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Of Corse I Can (hrs_27040510) | 9yo G | 147lb | OR 81 | draw 0 | jockey Bradley Harris(3) | trainer Neil Mulholland (14d 5/28) | headgear p | last run 16 days | form 541212 | MARKET 16.5% | 09:00 median 4.50 | Matchbook 6.60
    comment: Of Corse I Can arrives in cracking form, second last time out and a winner two starts back, but carrying 147 lb off an official mark of 81 looks a tall order.
    DATA: model 10.7% | style Leader (led 38% of runs) | runs in data 7 | last 3: 3 Oct Fontwell Chase 26f Good 2/4; 16 Nov Plumpton Hurdle 25f Good To Soft 1/7 fig 75; 3 Dec Wincanton Hurdle 24.5f Good To Firm 2/6 fig 74
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 75, 10 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Ocean Walz (hrs_39808146) | 6yo G | 148lb | OR 82 | draw 0 | jockey Ben Poste | trainer Rosemary Gasson (14d 0/1) | headgear - | last run 25 days | form 8286-5 | MARKET 15.5% | 09:00 median 5.80 | Matchbook 6.00
    comment: Ocean Walz is yet to win in his last five, but a second four starts back and a fifth last time out, plus 25 days' rest and experience on today's going, make him a genuine threat; the risk is a run of a sixth and an eighth before that fifth, while he shoulders 148 lb.
    DATA: model 15.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 11 Mar Huntingdon Hurdle 20.7f Good 8/14; 31 Mar Bangor-on-Dee Hurdle 23.1f Good 6/8; 24 Nov Southwell Hurdle 24.5f Good 5/9 fig 81
    DATA against: Best recent form figure 81, 4 lb below field average
- No Panic (hrs_51957101) | 6yo G | 160lb | OR 94 | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/6) | headgear t | wind surgery | last run 249 days | form 6094P- | MARKET 9.1% | 09:00 median 8.50 | Matchbook 12.00
    comment: The big risk is fitness: he was pulled up last time and returns after 249 days off, carrying 160 lb.
    DATA: model 26.6% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 23 Mar Wincanton Hurdle 19.8f Good 4/12; 14 Apr Newton Abbot Hurdle 21.6f Good PU/9
    DATA for: Official rating 94, 9 lb above field average
    DATA against: Carries 8 lb more than average; Returns from a 249-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Definite Call (hrs_30454494) | 8yo G | 164lb | OR 98 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Sara Bradstock (14d 0/3) | headgear p (1st time) | last run 37 days | form 13/P-P | MARKET 6.6% | 09:00 median 13.00 | Matchbook 14.50
    comment: The big risk is two pulled-up efforts in his last two outings, while he also carries 164 lb.
    DATA: model 7.5% | style Leader (led 57% of runs) | runs in data 1 | last 3: 12 Nov Market Rasen Hurdle 20.5f Good To Soft PU/9
    DATA for: Official rating 98, 13 lb above field average; First-time headgear
    DATA against: Carries 12 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- After Midnight (hrs_29479198) | 9yo M | 142lb | OR 72 | draw 0 | jockey Miss Jessica Milly Smith(7) | trainer Julian Smith (14d 0/0) | headgear - | last run 280 days | form /7884- | MARKET 3.3% | 09:00 median 21.00 | Matchbook 38.00
    comment: After Midnight showed a bit of promise with a fourth last time out after two eighths, and she has run over today's trip and going, but she's yet to win in her last four starts and returns after 280 days off. Carrying 142 lb off 72 is a sizeable ask.
    DATA: model 8.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 14 Mar Fontwell Hurdle 25.8f Soft 4/6
    DATA for: Last-run finishing speed +2.0% vs that field (finished strongly); Carries 10 lb less than average
    DATA against: Official rating 72, 13 lb below field average; Returns from a 280-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Tis But A Scratch (hrs_24907883) | 10yo G | 142lb | OR 68 | draw 0 | jockey Tabitha Worsley | trainer Georgie Howell (14d 0/1) | headgear p | last run 100 days | form P/35-0 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 180.00
    comment: Winless in his last four, Tis But A Scratch was unplaced last time, a fifth two starts back, and returns after 100 days off, which makes him hard to fancy.
    DATA: model 3.7% | style Unknown | runs in data 1 | last 3: 10 Sep Worcester Hurdle 23f Good 11/11
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 68, 17 lb below field average; Last-run finishing speed -10.0% vs that field (faded); Returns from a 100-day break; Lightly raced: 1 run in our data, so the model has little to go on; Aged 10, older than most of this field

## 1:32 Hereford | race_id rac_32308061149 | Treehouse Sporting Colours Handicap Hurdle Race
Hurdle | Class 5 | 2m0f53y | going Good To Soft | Turf | 9 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Saxons Pride (hrs_58566018) | 4yo F | 167lb | OR 99 | draw 0 | jockey Tom Cannon | trainer Alan King (14d 1/19) | headgear - | last run 24 days | form 283-32 | MARKET 23.4% | 09:00 median 3.75 | Matchbook 3.95 | CHECK (skip line 3.56)
    comment: Saxons Pride arrives in cracking order, second last time out and third in each of the two runs before that, yet she's winless in her last five and has to carry 167 lb. She has run over today's trip and going, but that weight and an eighth four starts back temper the enthusiasm.
    DATA: model 18.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 31 Mar Bangor-on-Dee Hurdle 16.7f Good 3/7; 26 Oct Hereford Hurdle 16f Good To Firm 3/12 fig 100; 25 Nov Hereford Hurdle 16f Good 2/11 fig 100
    DATA for: Best recent form figure 100, 8 lb above field average; Official rating 99, 5 lb above field average; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Thetype Istitle (hrs_61911752) | 4yo F | 167lb | OR 99 | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 0/6) | headgear t | last run 24 days | form 179331 | MARKET 19.1% | 09:00 median 4.33 | Matchbook 5.10
    comment: Won last time out and twice placed in the two runs before, so she arrives in good heart after 24 days off, and has run over today's trip.
    DATA: model 9.8% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 20 Sep Plumpton Hurdle 20.5f Good 3/6; 12 Nov Hereford Hurdle 16f Good To Firm 3/12 fig 83; 25 Nov Hereford Hurdle 16f Good 1/11 fig 99
    DATA for: Best recent form figure 99, 7 lb above field average; Official rating 99, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Postponed Legacy (hrs_41051962) | 5yo G | 165lb | OR 97 | draw 0 | jockey James Best | trainer Martin Keighley (14d 1/14) | headgear - | last run 285 days | form 11216- | MARKET 17.1% | 09:00 median 5.00 | Matchbook 5.50
    comment: Three wins in his last five starts is a strong profile, but he was only sixth last time out, hasn't run for 285 days and carries 165 lb off an official 97. He has run over today's trip and going, which helps, yet that long layoff and 165 lb make him hard to fancy.
    DATA: model 28.4% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 15 Jan Wincanton Hurdle 15.2f Heavy 2/13; 19 Feb Huntingdon Hurdle 15.8f Heavy 1/9; 9 Mar Taunton Hurdle 16.5f Good 6/10
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 285-day break
- In This World (hrs_27343834) | 8yo G | 160lb | OR 92 | draw 0 | jockey Robert Dunne | trainer Rob Summers (14d 0/0) | headgear t | last run 46 days | form -5F243 | MARKET 13.9% | 09:00 median 6.00 | Matchbook 7.00
    comment: The one concern is a 46-day break, plus 160 lb is a hefty burden.
    DATA: model 7.2% | style Held up (led 3% of runs) | runs in data 6 | last 3: 25 Aug Stratford Chase 17f Good To Firm 2/4; 5 Sep Stratford Chase 17f Good 4/5; 3 Nov Warwick Hurdle 16f Good 3/11 fig 91
    DATA for: Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Wallquatari (hrs_45834859) | 5yo G | 167lb | OR 99 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Donald McCain (14d 1/19) | headgear - | last run 40 days | form F22/6 | MARKET 10.4% | 09:00 median 8.00 | Matchbook 9.60
    comment: Wallquatari was beaten into sixth last time out after back-to-back seconds, and he has run over today's trip and going, but he is winless in recent starts, carries 167 lb and returns after 40 days off.
    DATA: model 15.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 9 Nov Stratford Hurdle 16.5f Good To Soft 6/12 fig 95
    DATA for: Official rating 99, 5 lb above field average
    DATA against: Carries 5 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- No Guarantee (hrs_37489739) | 6yo G | 149lb | OR 81 | draw 0 | jockey Sam Burton(7) | trainer Alexander Gibbons (14d 0/0) | headgear t | last run 251 days | form 563P6- | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.00
    comment: Winless in his last five, No Guarantee was sixth last time out and pulled up two starts back, and a 251-day absence makes him hard to fancy under 149 lb. On the plus side, he has run over today's trip and going, and was third three starts back.
    DATA: model 8.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 26 Feb Ludlow Hurdle 15.8f Good To Soft 3/5; 18 Mar Hereford Chase 16f Good PU/8; 12 Apr Wincanton Chase 15.7f Good 6/6
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 81, 13 lb below field average; Last-run finishing speed -2.7% vs that field (faded); Returns from a 251-day break; Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Run Away Joe (hrs_40786613) | 6yo G | 162lb | OR 94 | draw 0 | jockey Tom Broughton(3) | trainer Fergal O'Brien (14d 5/27) | headgear - | last run 338 days | form 4U909- | MARKET 5.8% | 09:00 median 13.00 | Matchbook 18.50
    comment: Winless in his last five, with a ninth last time out and a fourth five starts back his best recent effort, Run Away Joe returns after 338 days off and carries 162 lb.
    DATA: model 3.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 15 Jan Wincanton Hurdle 15.2f Heavy 9/13
    DATA against: Last-run finishing speed -6.9% vs that field (faded); Returns from a 338-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Amalfina (hrs_45921631) | 4yo F | 158lb | OR 90 | draw 0 | jockey Jamie Brace(5) | trainer D. J. Jeffreys (14d 0/4) | headgear - | last run 26 days | form 737V0 | MARKET 2.4% | 09:00 median 29.00 | Matchbook 50.00
    comment: She has run over today's trip and had a third four starts back, but 158 lb is a big burden.
    DATA: model 4.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 7 Jul Uttoxeter Hurdle 15.8f Good 3/10; 24 Jul Uttoxeter Hurdle 15.8f Good 7/13; 23 Nov Huntingdon Hurdle 16f Good 10/11 fig 76
    DATA against: Best recent form figure 76, 16 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights)
- Valenciaga (hrs_55882407) | 5yo G | 160lb | OR 92 | draw 0 | jockey Sean Houlihan | trainer Sheila Lewis (14d 0/7) | headgear - | last run 12 days | form 79-54P | MARKET 1.9% | 09:00 median 34.00 | Matchbook 70.00
    DATA: model 5.0% | style Held up (led 5% of runs) | runs in data 3 | last 3: 26 Oct Hereford Hurdle 19.5f Good To Firm 5/6; 12 Nov Hereford Hurdle 16f Good To Firm 4/12; 7 Dec Ffos Las Hurdle 20f Good To Soft PU/14
    DATA against: Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 2:03 Hereford | race_id rac_32308063086 | Merry Christmas Spectra Handicap Hurdle Race
Hurdle | Class 3 | 2m3f147y | going Good To Soft | Turf | 8 runners | rating band 0-140 | age 3yo+
DATA pace: Lone leader - The Kemble Brewery is the only habitual front-runner and may be allowed an easy lead.
- Watamu (hrs_46547179) | 5yo M | 158lb | OR 130 | draw 0 | jockey Stan Sheppard | trainer Emma Lavelle (14d 2/17) | headgear - | last run 35 days | form 3P1-12 | MARKET 39.6% | 09:00 median 2.25 | Matchbook 2.32
    comment: Watamu arrives in good heart, second last time out and a winner two and three starts back, though a pulled up four starts back shows the occasional blip.
    DATA: model 24.5% | style Held up (led 5% of runs) | runs in data 5 | last 3: 28 Mar Stratford Hurdle 16.3f Good 1/11; 17 Oct Stratford Hurdle 16.5f Good 1/6 fig 121; 14 Nov Windsor Hurdle 16f Good 2/10 fig 131
    DATA for: Best recent form figure 131, 11 lb above field average; Official rating 130, 5 lb above field average; Good recent finishing positions
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Good To Be Alive (hrs_49609042) | 5yo G | 160lb | OR 132 | draw 0 | jockey Robert Dunne | trainer Olly Murphy (14d 6/39) | headgear p | last run 38 days | form 212P-4 | MARKET 14.6% | 09:00 median 5.50 | Matchbook 7.00
    comment: Good To Be Alive arrives fresh after 38 days, a fourth last time out following a second five starts back and a win four starts back, and he has run over today's trip and going before. The risk is a pulled up two starts back, plus 160 lb to carry.
    DATA: model 10.9% | style Held up (led 4% of runs) | runs in data 4 | last 3: 28 Feb Kelso Hurdle 20.9f Good To Soft 2/8; 11 Apr Aintree Hurdle 24.7f Good To Soft PU/22; 11 Nov Bangor-on-Dee Hurdle 19.5f Good 4/4 fig 126
    DATA for: Best recent form figure 126, 6 lb above field average; Official rating 132, 7 lb above field average; Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 6 lb more than average; Pulled up in 1 of its last 4 jumps runs
- The Kemble Brewery (hrs_34789832) | 7yo G | 170lb | OR 142 | draw 0 | jockey David Bass | trainer Kim Bailey & Mat Nicholls (14d 0/10) | headgear tp | last run 34 days | form F21-10 | MARKET 13.5% | 09:00 median 6.00 | Matchbook 7.40
    comment: The Kemble Brewery has won two of his last five, taking victories two and three starts back after a second four starts back, and he's top-weight on 170 lb. He has run on today's going, but the risk is an unplaced effort last time out after 34 days off.
    DATA: model 18.6% | style Leader (led 72% of runs) | runs in data 4 | last 3: 24 Apr Chepstow Hurdle 16.1f Good 1/5; 24 May Kelso Hurdle 16.2f Good 1/4; 15 Nov Cheltenham Hurdle 16.5f Good 13/17
    DATA for: Official rating 142, 17 lb above field average; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 16 lb more than average
- Fire Flyer (hrs_32653761) | 8yo G | 160lb | OR 132 | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 5/28) | headgear - | last run 43 days | form P2PP/1 | MARKET 9.5% | 09:00 median 9.00 | Matchbook 10.50
    comment: The risk is consistency, with three pulled-up efforts in his last five starts, and 160 lb is a stiff burden.
    DATA: model 9.9% | style Held up (led 8% of runs) | runs in data 1 | last 3: 6 Nov Fontwell Hurdle 19f Good 1/8 fig 127
    DATA for: Best recent form figure 127, 7 lb above field average; Official rating 132, 7 lb above field average; Last-run finishing speed +4.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 6 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Serious Challenge (hrs_31149062) | 6yo G | 160lb | OR 132 | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 5/27) | headgear - | last run 34 days | form 123-00 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 13.50
    comment: Serious Challenge booked a win, a second and a third across his earlier runs, and although he's been unplaced in his last two, he has run over today's trip and going before and returns after 34 days off.
    DATA: model 8.1% | style Held up (led 4% of runs) | runs in data 4 | last 3: 5 Apr Plumpton Hurdle 15.9f Good 3/14; 9 Oct Chepstow Hurdle 16.1f Good To Soft 16/17; 15 Nov Cheltenham Hurdle 16.5f Good 11/17
    DATA for: Official rating 132, 7 lb above field average
    DATA against: Carries 6 lb more than average
- Maasai Mara (hrs_31189564) | 6yo G | 142lb | OR 109 | draw 0 | jockey Murray Dodd(5) | trainer John O'Shea (14d 0/6) | headgear - | last run 16 days | form /97-21 | MARKET 7.2% | 09:00 median 12.00 | Matchbook 13.50
    DATA: model 6.8% | style Held up (led 3% of runs) | runs in data 7 | last 3: 6 Aug Brighton Flat 11.9f Good To Firm 5/5; 12 Nov Hereford Hurdle 16f Good To Firm 2/9 fig 108; 3 Dec Wincanton Hurdle 15f Good To Firm 1/4 fig 108
    DATA for: Good recent finishing positions; Carries 12 lb less than average
    DATA against: Best recent form figure 108, 12 lb below field average; Official rating 109, 16 lb below field average
- Rock On Pedro (hrs_25455752) | 8yo G | 142lb | OR 110 | draw 0 | jockey Lewis Saunders(5) | trainer Olly Murphy (14d 6/39) | headgear - | last run 28 days | form 8133-2 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.50
    comment: Rock On Pedro has been running well, with a second last time out, a third two starts back, a third three starts back and a win four starts back.
    DATA: model 13.2% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 27 Oct Catterick Flat 16f Soft 3/12 fig 53; 21 Nov Huntingdon Hurdle 16f Good 2/11 fig 110
    DATA for: Good recent finishing positions; Carries 12 lb less than average
    DATA against: Best recent form figure 110, 10 lb below field average; Official rating 110, 15 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Gris Majeur (hrs_24592827) | 9yo G | 142lb | OR 111 | draw 0 | jockey Harry Atkins(5) | trainer Sheila Lewis (14d 0/7) | headgear - | last run 174 days | form 223-15 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    comment: Gris Majeur has solid recent form, with a win two starts back and a second five starts back, but he was only fifth last time out and returns after 174 days off.
    DATA: model 8.0% | style Held up (led 4% of runs) | runs in data 5 | last 3: 22 Apr Ludlow Chase 23.8f Good 3/7; 23 May Bangor-on-Dee Chase 17.4f Good 1/7; 28 Jun Uttoxeter Chase 16f Good 5/6
    DATA for: Good recent finishing positions; Carries 12 lb less than average
    DATA against: Official rating 111, 14 lb below field average; Last-run finishing speed -3.4% vs that field (faded); Returns from a 174-day break; First run over hurdles in our data

## 2:33 Hereford | race_id rac_32308065023 | Perilla Luxury Socks Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 3m1f44y | going Good To Soft | Turf | 5 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - Mountain Mike is the only habitual front-runner and may be allowed an easy lead.
- Better Off Alone (hrs_34859818) | 7yo G | 156lb | OR 108 | draw 0 | jockey Freddie Keighley(5) | trainer Martin Keighley (14d 1/14) | headgear v | last run 29 days | form P-3123 | MARKET 31.6% | 09:00 median 2.88 | Matchbook 3.00
    comment: Better Off Alone arrives in good heart, third last time out, second two starts back and a winner three starts back, and he has run over today's trip and going.
    DATA: model 34.4% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 4 Oct Uttoxeter Chase 24f Good 1/7; 23 Oct Cheltenham Chase 25f Good To Soft 2/11 fig 106; 20 Nov Chepstow Chase 23.5f Good 3/11 fig 98
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 108, 6 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Mountain Mike (hrs_35243348) | 7yo G | 164lb | OR 116 | draw 0 | jockey Luke Scott(3) | trainer Dr Richard Newland (14d 1/13) | headgear - | last run 20 days | form 32F4-3 | MARKET 30.9% | 09:00 median 3.00 | Matchbook 3.00
    comment: The main risk is that he is yet to win in his last five, having been placed without scoring in that spell.
    DATA: model 23.8% | style Leader (led 72% of runs) | runs in data 5 | last 3: 1 Apr Sedgefield Chase 26.3f Good F/5; 23 Apr Perth Chase 23.8f Good 4/7; 29 Nov Ffos Las Chase 24f Good To Soft 3/11 fig 118
    DATA for: Best recent form figure 118, 9 lb above field average; Pace: may get an uncontested lead
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Jupiter des Bordes (hrs_46384233) | 7yo G | 154lb | OR 106 | draw 0 | jockey Charlie Price | trainer Richard Hobson (14d 0/2) | headgear tv | wind surgery | last run 38 days | form 559-74 | MARKET 17.3% | 09:00 median 5.50 | Matchbook 5.30
    comment: The risk is that he is winless in his last five and carries 154 lb after 38 days off.
    DATA: model 11.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 4 Apr Haydock Chase 25.6f Good 9/11; 23 Oct Cheltenham Chase 25f Good To Soft 7/11; 11 Nov Warwick Chase 24f Good 4/4 fig 100
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 100, 9 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 106, 8 lb below field average
- Mumford's Magic (hrs_33165153) | 8yo G | 167lb | OR 119 | draw 0 | jockey Harry Atkins(5) | trainer Dan Skelton (14d 18/87) | headgear p | last run 21 days | form 7-612F | MARKET 16.7% | 09:00 median 4.50 | Matchbook 7.20
    comment: The one concern is a fall last time out, plus 167 lb is a hefty burden.
    DATA: model 21.1% | style Held up (led 5% of runs) | runs in data 6 | last 3: 13 Oct Southwell Chase 25.8f Good 1/3; 24 Oct Kelso Chase 26f Good 2/4 fig 111; 28 Nov Doncaster Chase 26f Good To Soft F/5
    DATA for: Official rating 119, 5 lb above field average; Trainer 21% wins (18/87), last 14 days; Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Carries 5 lb more than average; Race comments mention jumping mistakes in 3 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Now Where Or When (hrs_21035721) | 11yo G | 168lb | OR 120 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Alex Hales (14d 0/7) | headgear - | last run 225 days | form 334P-5 | MARKET 3.5% | 09:00 median 26.00 | Matchbook 30.00
    DATA: model 8.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 5 Apr Fairyhouse Chase 24.8f Yielding To Soft 4/9; 1 May Punchestown Chase 24.7f Yielding PU/14
    DATA for: Official rating 120, 6 lb above field average
    DATA against: Carries 6 lb more than average; Returns from a 225-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; Aged 11, older than most of this field

## 3:10 Hereford | race_id rac_32308066960 | Hereford Festive Family Raceday 27th December "Junior" National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 2m0f53y | going Good To Soft | Turf | 13 runners | rating band - | age 3yo
DATA pace: Unclear - Running styles known for only 6 of 13 runners.
- Lady Loki (hrs_17394434022) | 3yo F | 149lb | OR - | draw 0 | jockey Lee Edwards | trainer Gihan Arnolda (14d 0/3) | headgear - | last run 21 days | form 22 | MARKET 22.6% | 09:00 median 3.25 | Matchbook 4.40 | CHECK (skip line 3.09)
    comment: Lady Loki is consistent, runner-up last time out and a second two starts back, and she returns after 21 days having run over today's trip and going before.
    DATA: model 12.1% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 29 Oct Stratford NH Flat 16.5f Good To Soft 2/9 fig 107; 28 Nov Doncaster NH Flat 16.5f Good To Soft 2/8 fig 112
    DATA for: Best recent form figure 112, 15 lb above field average; Last-run finishing speed +2.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Waverley (hrs_17395410270) | 3yo G | 156lb | OR - | draw 0 | jockey Tom Cannon | trainer Alan King (14d 1/19) | headgear h | last run 35 days | form 3 | MARKET 19.4% | 09:00 median 4.33 | Matchbook 4.70
    comment: The one concern is that he is yet to win in recent form and must shoulder 156 lb.
    DATA: model 6.5% | style Unknown | runs in data 1 | last 3: 14 Nov Windsor NH Flat 16f Good 3/9 fig 104
    DATA for: Best recent form figure 104, 7 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Harbour Music (hrs_17393316969) | 3yo G | 156lb | OR - | draw 0 | jockey David Bass | trainer Henry Daly (14d 1/12) | headgear - | last run 74 days | form 3 | MARKET 11.4% | 09:00 median 7.50 | Matchbook 7.80
    comment: The one concern is a 74-day break, so fitness could leave him short.
    DATA: model 10.1% | style Unknown | runs in data 1 | last 3: 6 Oct Huntingdon NH Flat 15.8f Good 3/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Will Adam (hrs_17395094241) | 3yo G | 156lb | OR - | draw 0 | jockey Jamie Brace(5) | trainer Nigel & Willy Twiston-Davies (14d 5/18) | headgear - | last run 42 days | form 3 | MARKET 10.6% | 09:00 median 6.50 | Matchbook 10.50
    comment: The one concern is that he is yet to win in recent form, so he must prove he can get his head in front.
    DATA: model 10.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 7 Nov Aintree NH Flat 17f Good To Soft 3/6 fig 102
    DATA for: Best recent form figure 102, 5 lb above field average; Trainer 28% wins (5/18), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Camelot Voyager (hrs_64257977) | 3yo G | 156lb | OR - | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 5/27) | headgear - | last run - days | form - | MARKET 8.2% | 09:00 median 10.00 | Matchbook 11.50
    comment: Camelot Voyager is unexposed with no recorded form to go on, so this gelding is an unknown quantity on debut. He carries 156 lb, and any improvement is there to be found as he begins his career.
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Birth of An Angel (hrs_17397259509) | 3yo G | 156lb | OR - | draw 0 | jockey Charlie Bell(10) | trainer Henrietta C Knight (14d 1/7) | headgear - | last run - days | form - | MARKET 7.2% | 09:00 median 12.00 | Matchbook 13.00
    comment: Birth of An Angel is totally unexposed with no recorded form to go on, so he's one to treat as open to improvement. He shoulders 156 lb on what looks a stiff task for a debutant.
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Logical Dreamer (hrs_17393319055) | 3yo G | 156lb | OR - | draw 0 | jockey Luke Scott(3) | trainer Dr Richard Newland (14d 1/13) | headgear h (1st time) | last run 28 days | form 6 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 17.50
    comment: Logical Dreamer was only sixth last time out and is yet to win in his recent form, which makes him hard to fancy, though he has run over today's trip and returns after 28 days.
    DATA: model 5.6% | style Held up (led 8% of runs) | runs in data 1 | last 3: 21 Nov Huntingdon NH Flat 16f Good 6/12 fig 80
    DATA for: First-time headgear
    DATA against: Best recent form figure 80, 17 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Backward Glance (hrs_17397258466) | 3yo G | 156lb | OR - | draw 0 | jockey Stan Sheppard | trainer Ben Case (14d 1/7) | headgear t (1st time) | last run - days | form - | MARKET 5.1% | 09:00 median 17.00 | Matchbook 18.00
    comment: Backward Glance is unexposed with no recorded form to go on, so this debut is a real step into the unknown for the gelding. Carrying 156 lb, he is open to improvement, though he has nothing yet to back that up on the page.
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Intakt (hrs_17397261595) | 3yo F | 149lb | OR - | draw 0 | jockey Ben Poste | trainer Tom Symonds (14d 1/6) | headgear - | last run - days | form - | MARKET 4.4% | 09:00 median 21.00 | Matchbook 22.00
    comment: Intakt is an unexposed filly with no recorded form to go on, so this is a pure debut watch. She carries 149 lb, and there should be plenty of room for improvement once she gets a run under her belt.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Orangatango (hrs_17397263681) | 3yo G | 156lb | OR - | draw 0 | jockey Charlie Price | trainer Oliver Signy (14d 0/1) | headgear - | last run - days | form - | MARKET 3.1% | 09:00 median 21.00 | Matchbook 44.00
    comment: Unraced and open to plenty of improvement, Orangatango makes his debut with no form to go on, so he's a pure unknown. The gelding shoulders 156 lb, and he is very much an unexposed sort.
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Nord Langy (hrs_17396511678) | 3yo G | 156lb | OR - | draw 0 | jockey Robert Dunne | trainer Tom Weston (14d 0/0) | headgear - | last run 14 days | form 9 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 120.00
    comment: Nord Langy was only ninth last time out and is yet to win in his recent form, which makes him hard to fancy, though he is fresh enough after 14 days and has run over today's trip.
    DATA: model 5.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Dec Wetherby NH Flat 16f Good 9/15 fig 86
    DATA against: Best recent form figure 86, 11 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Coronation Hill (hrs_17395006629) | 3yo G | 156lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Jonjo & A.J. O'Neill (14d 1/33) | headgear t | wind surgery | last run 44 days | form 9 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 200.00
    comment: Lightly raced and unexposed, Coronation Hill was ninth on his latest outing 44 days ago and is yet to win in recent form, so there should be scope for improvement, though he carries 156 lb and his yard is quiet at 1/33 over the last fortnight.
    DATA: model 5.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newcastle NH Flat 17f Good 9/9
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Fancymeetinguhere (hrs_17394602988) | 3yo F | 149lb | OR - | draw 0 | jockey Cameron Iles(5) | trainer Ed de Giles (14d 0/3) | headgear - | last run 51 days | form 9 | MARKET 0.8% | 09:00 median 101.00 | Matchbook 290.00
    comment: Lightly raced and unexposed, Fancymeetinguhere managed only a ninth on her latest outing 51 days ago, so she's yet to win in her recent form, but she should have scope to improve and carries 149 lb here.
    DATA: model 5.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Oct Stratford NH Flat 16.5f Good To Soft 9/9
    DATA against: Last-run finishing speed -20.4% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
