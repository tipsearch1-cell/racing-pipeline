# Card review packet: Ffos Las, 2026-12-17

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


## 12:21 Ffos Las | race_id rac_32307844205 | Adept GRP Cabinets Conditional Jockeys' Handicap Hurdle Race
Hurdle | Class 4 | 2m4f0y | going Good To Soft | Turf | 10 runners | rating band 0-110 | age 3yo+
DATA pace: Lone leader - Face d'Music is the only habitual front-runner and may be allowed an easy lead.
- Mister des Places (hrs_53181128) | 4yo G | 165lb | OR 107 | draw 0 | jockey Troy Walsh(10) | trainer Olly Murphy (14d 6/40) | headgear - | last run 36 days | form P2-332 | MARKET 21.2% | 09:00 median 4.00 | Matchbook - | CHECK (skip line 3.80)
    comment: Mister des Places has been in the frame in four of his last five, finishing second last time out and third two and three starts back, yet he's still without a win.
    DATA: model 17.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 21 Oct Worcester Hurdle 16f Good To Soft 3/7 fig 105; 11 Nov Warwick Hurdle 19f Good 2/5 fig 103
    DATA for: Best recent form figure 105, 6 lb above field average; Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Ballyvango (hrs_34637869) | 7yo G | 165lb | OR 107 | draw 0 | jockey Freddie Keighley | trainer Martin Keighley (14d 1/12) | headgear h | last run 42 days | form 6221/8 | MARKET 17.0% | 09:00 median 5.00 | Matchbook -
    comment: Ballyvango won two starts back and was second in the two runs before that, so the form is solid despite an eighth last time out, and he has run over today's trip and going before. A 42-day break should help him, though 165 lb is a notable burden.
    DATA: model 14.1% | style Unknown | runs in data 1 | last 3: 5 Nov Newbury Hurdle 16.5f Good To Soft 8/16 fig 102
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Necronaut (hrs_48617324) | 6yo G | 158lb | OR 100 | draw 0 | jockey Jay Tidball | trainer Paul Nicholls (14d 4/25) | headgear - | last run 372 days | form 4/588- | MARKET 14.1% | 09:00 median 6.00 | Matchbook -
    comment: The main risk is a 372-day absence, with 158 lb to carry.
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 372-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Five Quarters (hrs_47807151) | 6yo G | 164lb | OR 106 | draw 0 | jockey Sean Clarke(7) | trainer Max Comley (14d 0/21) | headgear - | last run 637 days | form 2231/ | MARKET 13.3% | 09:00 median 6.50 | Matchbook -
    comment: The main risk is a 637-day absence, with his yard 0/21 lately.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 21 runs, last 14 days; Returns from a 637-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Emerald Tir (hrs_56559321) | 5yo G | 156lb | OR 98 | draw 0 | jockey Toby McCain-Mitchell | trainer Ryan Hatch (14d 0/1) | headgear t (1st time) | last run 38 days | form 4354 | MARKET 11.4% | 09:00 median 7.50 | Matchbook -
    comment: Emerald Tir is winless in his last four, finishing fourth last time out and fifth two starts back, which makes him hard to fancy, and 156 lb is a big burden.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 10 Sep Worcester Hurdle 16f Good 3/12; 29 Oct Stratford Hurdle 16.5f Good To Soft 5/9; 9 Nov Stratford Hurdle 16.5f Good To Soft 4/12 fig 95
    DATA for: Carries 5 lb less than average; First-time headgear
    DATA against: Official rating 98, 5 lb below field average
- Its A Vibe (hrs_17392704728) | 4yo F | 162lb | OR 104 | draw 0 | jockey Joe Anderson | trainer Grace Harris (14d 1/7) | headgear - | last run 18 days | form P-44 | MARKET 8.7% | 09:00 median 9.50 | Matchbook -
    comment: She has run over today's trip and on the going, and 18 days since her last run is fine.
    DATA: model 3.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 24 Sep Listowel Hurdle 16f Good 4/14; 29 Nov Ffos Las Hurdle 20f Good To Soft 4/14 fig 96
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on
- Bold Recruit (hrs_34166811) | 7yo G | 166lb | OR 108 | draw 0 | jockey Billy Marshall(7) | trainer Billy Aprahamian (14d 1/9) | headgear - | last run 607 days | form 23133/ | MARKET 6.0% | 09:00 median 12.00 | Matchbook -
    comment: Bold Recruit has been consistent, with a third last time out, another third two starts back and a win three starts back, and he has run over today's trip and going before. The big risk is a 607-day layoff, while 166 lb is a hefty burden.
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 607-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Face d'Music (hrs_35243341) | 7yo G | 168lb | OR 110 | draw 0 | jockey Shane Quinlan | trainer Katy Price (14d 0/3) | headgear b | last run 276 days | form 43123- | MARKET 4.8% | 09:00 median 17.00 | Matchbook -
    DATA: model 26.6% | style Leader (led 54% of runs) | runs in data 5 | last 3: 13 Feb Chepstow Hurdle 23.6f Soft 1/10; 1 Mar Ffos Las Chase 19.4f Heavy 2/6; 16 Mar Ffos Las Chase 23.8f Soft 3/8
    DATA for: Official rating 110, 7 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Carries 7 lb more than average; Returns from a 276-day break
- Churchstone Rover (hrs_41190296) | 8yo G | 163lb | OR 105 | draw 0 | jockey Jamie Brace | trainer Rebecca Curtis (14d 0/10) | headgear t (1st time) | last run 39 days | form 30/P | MARKET 2.8% | 09:00 median 29.00 | Matchbook -
    comment: Churchstone Rover was pulled up last time out after being unplaced two starts back, though a third three starts back shows he has some ability, and he has run over today's trip and going.
    DATA: model 5.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 8 Nov Ffos Las Hurdle 20f Soft PU/9
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Lara K (hrs_17392410602) | 5yo M | 145lb | OR 87 | draw 0 | jockey James Turner | trainer Mrs C. Williams (14d 0/28) | headgear - | last run 29 days | form 76739 | MARKET 0.8% | 09:00 median 101.00 | Matchbook -
    comment: Lara K was beaten into ninth last time out and is winless in her last five, with just a third two starts back to show, while a yard going 0/28 offers little encouragement.
    DATA: model 1.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 4 Oct Uttoxeter Hurdle 15.8f Good 7/8; 22 Oct Ffos Las Hurdle 20f Soft 3/8 fig 95; 18 Nov Ffos Las Hurdle 20f Good To Soft 9/11
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Carries 16 lb less than average
    DATA against: Official rating 87, 16 lb below field average; Trainer 0 wins from 28 runs, last 14 days

## 12:51 Ffos Las | race_id rac_32307846142 | Mickey Bowen Racing Mares' 'National Hunt' Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f182y | going Good To Soft | Turf | 15 runners | rating band - | age 3yo+
DATA pace: Lone leader - Storm Cracker is the only habitual front-runner and may be allowed an easy lead.
- Port And Brandy (hrs_49974358) | 6yo M | 160lb | OR 107 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 0/12) | headgear t (1st time) | last run 33 days | form 232-22 | MARKET 23.9% | 09:00 median 3.25 | Matchbook - | CHECK (skip line 3.09)
    DATA: model 14.9% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 16 Mar Ffos Las NH Flat 15.8f Soft 2/5; 24 May Uttoxeter Hurdle 19.9f Good 2/7; 14 Nov Uttoxeter Hurdle 20f Good 2/7 fig 103
    DATA for: Best recent form figure 103, 9 lb above field average; Good recent finishing positions; First-time headgear
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Aeropress (hrs_17394074187) | 4yo F | 160lb | OR - | draw 0 | jockey James Bowen | trainer Harry Derham (14d 2/17) | headgear - | last run 57 days | form U-4 | MARKET 20.7% | 09:00 median 3.75 | Matchbook -
    DATA: model 13.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 21 Oct Worcester Hurdle 16f Good To Soft 4/10 fig 97
    DATA for: Last-run finishing speed +5.0% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Emerald Quest (hrs_42680638) | 6yo M | 160lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 4/32) | headgear t | last run 63 days | form 3/14-4 | MARKET 19.0% | 09:00 median 4.00 | Matchbook -
    DATA: model 10.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 22 Jan Huntingdon NH Flat 15.8f Soft 1/10; 9 Apr Aintree NH Flat 16.9f Good To Soft 4/20; 15 Oct Fontwell Hurdle 17.5f Good To Soft 4/6 fig 97
    DATA for: Has won at this trip or further
- Gidge (hrs_50842008) | 6yo M | 160lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 7/34) | headgear t | last run 285 days | form 2/548- | MARKET 11.4% | 09:00 median 7.00 | Matchbook -
    DATA: model 4.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 7 Mar Sandown NH Flat 16f Soft 8/10
    DATA for: Trainer 21% wins (7/34), last 14 days
    DATA against: Last-run finishing speed -2.2% vs that field (faded); Returns from a 285-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Miskia (hrs_17397011275) | 4yo F | 160lb | OR - | draw 0 | jockey Harry Bannister | trainer Richard Phillips (14d 0/8) | headgear - | last run 228 days | form 231-1 | MARKET 10.1% | 09:00 median 8.00 | Matchbook -
    DATA: model 5.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Returns from a 228-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Shallow River Run (hrs_17397027963) | 4yo F | 160lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Clive Boultbee-Brooks (14d 1/7) | headgear - | last run - days | form - | MARKET 2.8% | 09:00 median 29.00 | Matchbook -
    DATA: model 5.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Analitheia (hrs_59025512) | 5yo M | 160lb | OR - | draw 0 | jockey David Noonan | trainer Nicky Martin (14d 0/1) | headgear h (1st time) | last run 313 days | form 1P6- | MARKET 2.4% | 09:00 median 26.00 | Matchbook -
    DATA: model 6.3% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 16 Jan Market Rasen NH Flat 16.6f Good To Soft PU/9; 7 Feb Warwick NH Flat 16f Heavy 6/8
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Returns from a 313-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Luna Marquesa (hrs_58099342) | 5yo M | 160lb | OR - | draw 0 | jockey Dylan Johnston | trainer Joe Tizzard (14d 3/27) | headgear - | last run 41 days | form 5-53 | MARKET 2.0% | 09:00 median 34.00 | Matchbook -
    DATA: model 4.1% | style Held up (led 8% of runs) | runs in data 3 | last 3: 16 Mar Plumpton NH Flat 17.8f Good To Soft 5/5; 21 Oct Worcester Hurdle 16f Good To Soft 5/10 fig 93; 6 Nov Hexham Hurdle 16f Good 3/4 fig 88
- Crazy Alice (hrs_17394677041) | 4yo F | 160lb | OR - | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 2/10) | headgear - | last run 24 days | form 1-85 | MARKET 1.7% | 09:00 median 51.00 | Matchbook -
    DATA: model 8.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 30 Oct Uttoxeter Hurdle 16f Good 8/13 fig 86; 23 Nov Bangor-on-Dee Hurdle 16.5f Good To Soft 5/12 fig 94
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Molly Hastings (hrs_61842067) | 5yo M | 160lb | OR - | draw 0 | jockey Ben Poste | trainer Tom Symonds (14d 3/12) | headgear h | last run 28 days | form 0 | MARKET 1.4% | 09:00 median 81.00 | Matchbook -
    DATA: model 3.3% | style Unknown | runs in data 1 | last 3: 19 Nov Warwick NH Flat 16f Soft 10/16 fig 90
    DATA for: Trainer 25% wins (3/12), last 14 days
    DATA against: Best recent form figure 90, 4 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Megatothemax (hrs_64938097) | 4yo F | 160lb | OR - | draw 0 | jockey Ellis Collier(5) | trainer Bernard Llewellyn & Robert Williams (14d 0/3) | headgear h | last run 10 days | form 3648 | MARKET 1.1% | 09:00 median 101.00 | Matchbook -
    DATA: model 7.7% | style Held up (led 5% of runs) | runs in data 4 | last 3: 28 Aug Sedgefield NH Flat 16.8f Good 6/9; 10 Sep Worcester NH Flat 16f Good 4/8; 7 Dec Ffos Las Hurdle 16f Good To Soft 8/12
- Storm Cracker (hrs_59710875) | 4yo F | 160lb | OR - | draw 0 | jockey Rex Dingle | trainer Ben Clarke (14d 1/11) | headgear - | last run 9 days | form 92-3P | MARKET 1.1% | 09:00 median 67.00 | Matchbook -
    DATA: model 5.6% | style Leader (led 54% of runs) | runs in data 3 | last 3: 22 Feb Hereford NH Flat 16.2f Soft 2/10; 28 Oct Newton Abbot NH Flat 17f Good To Soft 3/7 fig 97; 8 Dec Fontwell Hurdle 19f Good To Soft PU/12
    DATA for: Pace: may get an uncontested lead
    DATA against: Pulled up in 1 of its last 1 jumps runs
- Full of Charm (hrs_46449802) | 6yo M | 160lb | OR - | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/10) | headgear - | last run 18 days | form 99/9 | MARKET 1.0% | 09:00 median 126.00 | Matchbook -
    DATA: model 3.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 29 Nov Ffos Las Hurdle 16f Good To Soft 9/15
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Nuala Rocket (hrs_63323596) | 4yo F | 160lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/28) | headgear - | last run 18 days | form B-60 | MARKET 0.8% | 09:00 median 201.00 | Matchbook -
    DATA: model 1.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 Apr Newton Abbot NH Flat 16.8f Good BD/12; 21 Oct Worcester Hurdle 16f Good To Soft 6/10 fig 84; 29 Nov Ffos Las Hurdle 16f Good To Soft 11/15
    DATA against: Best recent form figure 84, 10 lb below field average; Trainer 0 wins from 28 runs, last 14 days; Poor recent finishing positions
- Sunshine Sally (hrs_52055388) | 6yo M | 160lb | OR - | draw 0 | jockey Ned Fox(3) | trainer Matt Sheppard (14d 0/3) | headgear - | last run 458 days | form 3/P8- | MARKET 0.6% | 09:00 median 151.00 | Matchbook -
    DATA: model 5.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 458-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:21 Ffos Las | race_id rac_32307848079 | Adept GRP Cabinets Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f0y | going Good To Soft | Turf | 15 runners | rating band - | age 4yo+
DATA pace: Lone leader - Merry Away is the only habitual front-runner and may be allowed an easy lead.
- Merry Away (hrs_58745876) | 5yo G | 163lb | OR - | draw 0 | jockey Ben Jones | trainer Ben Pauling (14d 3/19) | headgear - | last run 29 days | form 314-1 | MARKET 38.3% | 09:00 median 2.20 | Matchbook -
    DATA: model 9.5% | style Leader (led 57% of runs) | runs in data 3 | last 3: 8 Mar Warwick NH Flat 16f Good To Soft 1/10; 11 Apr Aintree NH Flat 16.9f Good To Soft 4/20; 18 Nov Ffos Las Hurdle 20f Good To Soft 1/12 fig 110
    DATA for: Best recent form figure 110, 10 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Moments In Time (hrs_50433096) | 5yo G | 163lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 19/95) | headgear - | wind surgery | last run 27 days | form 1/44-1 | MARKET 22.7% | 09:00 median 3.25 | Matchbook -
    DATA: model 13.1% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 20 Feb Exeter NH Flat 16.7f Heavy 4/6; 20 Nov Chepstow Hurdle 19.5f Soft 1/12 fig 109
    DATA for: Best recent form figure 109, 9 lb above field average; Trainer 20% wins (19/95), last 14 days; Last-run finishing speed +5.6% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Bande Organisee (hrs_51558206) | 5yo G | 156lb | OR - | draw 0 | jockey Sean Bowen | trainer Rebecca Curtis (14d 0/10) | headgear - | last run 27 days | form F/31-3 | MARKET 17.4% | 09:00 median 4.50 | Matchbook -
    DATA: model 15.8% | style Unknown | runs in data 2 | last 3: 21 Feb Chepstow NH Flat 16.1f Soft 1/8; 20 Nov Chepstow Hurdle 19.5f Soft 3/12 fig 101
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Walk of Faith (hrs_39996663) | 6yo G | 163lb | OR - | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 2/31) | headgear - | last run 49 days | form 5/1 | MARKET 5.9% | 09:00 median 13.00 | Matchbook -
    DATA: model 13.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 29 Oct Ffos Las Hurdle 20f Heavy 1/11 fig 109
    DATA for: Best recent form figure 109, 9 lb above field average; Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Kaylan (hrs_45759616) | 6yo G | 156lb | OR - | draw 0 | jockey Kielan Woods | trainer Fergal O'Brien (14d 7/34) | headgear - | last run 39 days | form 1/4 | MARKET 5.5% | 09:00 median 13.00 | Matchbook -
    DATA: model 7.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Nov Sandown Hurdle 16f Good 4/7 fig 98
    DATA for: Trainer 21% wins (7/34), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Bygone Era (hrs_40920397) | 6yo G | 156lb | OR - | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/11) | headgear t (1st time) | wind surgery | last run 970 days | form 1/ | MARKET 2.6% | 09:00 median 29.00 | Matchbook -
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 970-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Noble Fleet (hrs_17396414679) | 5yo G | 156lb | OR - | draw 0 | jockey James Bowen | trainer Warren Greatrex (14d 3/17) | headgear - | last run 263 days | form 22- | MARKET 1.7% | 09:00 median 51.00 | Matchbook -
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 263-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lancelot du Large (hrs_17394928404) | 5yo G | 156lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 4/25) | headgear - | last run 39 days | form 1/6 | MARKET 1.2% | 09:00 median 51.00 | Matchbook -
    DATA: model 5.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Nov Ffos Las NH Flat 16f Soft 6/9 fig 91
    DATA against: Best recent form figure 91, 9 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Tokyo Tom (hrs_40920061) | 6yo G | 156lb | OR - | draw 0 | jockey Kevin Brogan | trainer Toby Lawes (14d 0/4) | headgear - | last run 676 days | form 284/ | MARKET 1.0% | 09:00 median 101.00 | Matchbook -
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 676-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Crushalion (hrs_17393417097) | 4yo G | 156lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 4/32) | headgear - | last run 63 days | form P2-4 | MARKET 0.9% | 09:00 median 101.00 | Matchbook -
    DATA: model 4.4% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 15 Oct Fontwell Hurdle 19f Good To Soft 4/7 fig 88
    DATA against: Best recent form figure 88, 12 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Vernon (hrs_17394954479) | 4yo G | 156lb | OR - | draw 0 | jockey Callum Pritchard | trainer Philip Hobbs & Johnson White (14d 3/19) | headgear - | last run 42 days | form 0 | MARKET 0.8% | 09:00 median 151.00 | Matchbook -
    DATA: model 2.3% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newbury NH Flat 16.5f Good To Soft 10/11 fig 93
    DATA against: Best recent form figure 93, 7 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Litaque (hrs_52709069) | 5yo G | 156lb | OR - | draw 0 | jockey Shane Fenelon(5) | trainer Mickey Bowen (14d 0/12) | headgear - | last run 10 days | form -13290 | MARKET 0.6% | 09:00 median 201.00 | Matchbook -
    DATA: model 3.9% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 5 Jul Market Rasen NH Flat 16.6f Good 2/11; 8 Nov Ffos Las NH Flat 16f Soft 9/9; 7 Dec Ffos Las Hurdle 20f Good To Soft 10/16
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Widdybank (hrs_46265513) | 5yo G | 156lb | OR - | draw 0 | jockey Lorcan Williams | trainer Polly Gundry (14d 0/1) | headgear - | last run 728 days | form 64/ | MARKET 0.6% | 09:00 median 201.00 | Matchbook -
    DATA: model 5.0% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 728-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Grandorado (hrs_17395918211) | 6yo G | 156lb | OR - | draw 0 | jockey David Noonan | trainer David Pipe (14d 1/15) | headgear - | last run 23 days | form UP21-8 | MARKET 0.5% | 09:00 median 151.00 | Matchbook -
    DATA: model 2.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 24 Nov Southwell Hurdle 16f Good 8/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Put The Lights On (hrs_47162129) | 6yo G | 156lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/28) | headgear - | last run 39 days | form P | MARKET 0.2% | 09:00 median 251.00 | Matchbook -
    DATA: model 1.8% | style Unknown | runs in data 1 | last 3: 8 Nov Ffos Las Hurdle 20f Soft PU/9
    DATA against: Trainer 0 wins from 28 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs

## 1:51 Ffos Las | race_id rac_32307850016 | Janine's 50th Birthday Novices' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m3f83y | going Good To Soft | Turf | 14 runners | rating band 0-120 | age 4yo+
DATA pace: Lone leader - Tommy Pickles is the only habitual front-runner and may be allowed an easy lead.
- Catch On Me (hrs_45314990) | 6yo G | 163lb | OR 115 | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/19) | headgear - | last run 18 days | form 3321-2 | MARKET 27.0% | 09:00 median 3.00 | Matchbook - | CHECK (skip line 2.85)
    comment: Catch On Me arrives in cracking form, runner-up last time out, a winner two starts back and placed in each of his other recent runs, and he has run over today's trip and going before.
    DATA: model 15.2% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 26 Jan Plumpton Hurdle 20.5f Soft 2/8; 14 Mar Fontwell Hurdle 17.7f Soft 1/11; 29 Nov Ffos Las Chase 16f Good To Soft 2/8 fig 117
    DATA for: Best recent form figure 117, 14 lb above field average; Good recent finishing positions
- Tommy Pickles (hrs_39959262) | 6yo G | 170lb | OR 122 | draw 0 | jockey Isabelle Ryder(5) | trainer Jamie Snowden (14d 6/20) | headgear t | last run 60 days | form 3221-1 | MARKET 17.1% | 09:00 median 4.50 | Matchbook -
    comment: Tommy Pickles arrives in cracking form, a winner last time out and again two starts back, with a second three starts back, and he has run over today's trip and going before.
    DATA: model 15.6% | style Leader (led 23% of runs) | runs in data 4 | last 3: 22 Feb Hereford Hurdle 19.7f Soft 2/7; 21 Mar Bangor-on-Dee Hurdle 19.6f Good 1/10; 18 Oct Sedgefield Hurdle 20f Good 1/3 fig 106
    DATA for: Official rating 122, 11 lb above field average; Trainer 30% wins (6/20), last 14 days; Last-run finishing speed +2.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Recent figures 16 lb below its current mark (looks high in the weights); Carries 10 lb more than average; First run over fences in our data
- Kap Boy (hrs_37520952) | 7yo G | 164lb | OR 116 | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 6/40) | headgear - | wind surgery | last run 244 days | form 13395- | MARKET 10.1% | 09:00 median 8.00 | Matchbook -
    comment: Kap Boy has run over today's trip and going and was third twice before a ninth and a fifth last time out, but he returns after 244 days off and carries 164 lb.
    DATA: model 7.5% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 18 Jan Windsor Hurdle 24f Soft 9/15; 17 Apr Ayr Hurdle 20.5f Soft 5/9
    DATA against: Last-run finishing speed -2.1% vs that field (faded); Returns from a 244-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Knead A Win (hrs_46233222) | 6yo G | 167lb | OR 119 | draw 0 | jockey Dylan Johnston | trainer Sam Thomas (14d 1/11) | headgear t | last run 24 days | form 3/22-P | MARKET 8.4% | 09:00 median 9.50 | Matchbook -
    comment: Knead A Win produced two seconds and a third in the three runs before being pulled up last time, and he has run over today's trip and on this going, with 24 days since that outing.
    DATA: model 12.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 12 Apr Ffos Las Hurdle 20f Good To Soft 2/11; 23 Nov Bangor-on-Dee Chase 24f Good To Soft PU/12
    DATA for: Official rating 119, 8 lb above field average
    DATA against: Carries 7 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Prophesea (hrs_35232085) | 7yo G | 162lb | OR 114 | draw 0 | jockey Callum Pritchard | trainer Ian Chanin (14d 1/3) | headgear - | last run 18 days | form 3131/4 | MARKET 7.1% | 09:00 median 11.00 | Matchbook -
    comment: Prophesea has won twice in his last five starts, a winner two starts back and another four starts back, and he returns just 18 days after a fourth last time out.
    DATA: model 3.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 29 Nov Ffos Las Chase 16f Good To Soft 4/8 fig 107
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on
- Hors Jeu (hrs_41534402) | 6yo G | 155lb | OR 107 | draw 0 | jockey James Bowen | trainer Clive Boultbee-Brooks (14d 1/7) | headgear t | last run 325 days | form 7/4U2- | MARKET 6.6% | 09:00 median 11.00 | Matchbook -
    comment: Hors Jeu was second last time out and has run over today's trip and going, but that came 325 days ago, and he unseated two starts back.
    DATA: model 5.8% | style Unknown | runs in data 1 | last 3: 26 Jan Hereford Chase 16f Soft 2/5
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Returns from a 325-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Emerald Breeze (hrs_48112204) | 6yo G | 166lb | OR 118 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Ryan Hatch (14d 0/1) | headgear - | last run 24 days | form 3231-9 | MARKET 4.1% | 09:00 median 17.00 | Matchbook -
    comment: On the plus side, he has finished in the first three in four of his last five starts and is back after 24 days.
    DATA: model 8.2% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 13 Feb Chepstow Hurdle 16.1f Soft 3/14; 5 Apr Market Rasen Hurdle 20.6f Good 1/5; 23 Nov Huntingdon Hurdle 19.5f Good 9/10
    DATA for: Official rating 118, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average; First run over fences in our data
- Sparkling Duke (hrs_34932842) | 7yo G | 158lb | OR 110 | draw 0 | jockey Ben Jones | trainer Kayley Woollacott (14d 1/6) | headgear p | last run 39 days | form 1711-P | MARKET 3.8% | 09:00 median 19.00 | Matchbook -
    comment: Against that, he won two and three starts back, and has run over today's trip and going.
    DATA: model 7.9% | style Held up (led 4% of runs) | runs in data 3 | last 3: 30 Jan Ffos Las Hurdle 23.9f Heavy 1/10; 1 Mar Ffos Las Hurdle 23.9f Heavy 1/7; 8 Nov Ffos Las Hurdle 24f Soft PU/11
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 3 jumps runs; First run over fences in our data
- Razzle Dazzle Boy (hrs_41662327) | 6yo G | 161lb | OR 113 | draw 0 | jockey Lorcan Murtagh | trainer Mitchell Hunt & Tim Vaughan (14d 0/5) | headgear - | last run 34 days | form 2125-0 | MARKET 3.4% | 09:00 median 19.00 | Matchbook -
    comment: Razzle Dazzle Boy has solid form figures, with a win four starts back and a second five starts back, though he was unplaced last time out and a fifth two starts back suggests he has tailed off. He has run over today's trip and going, but 161 lb is a big weight to carry after 34 days off.
    DATA: model 5.3% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 21 Feb Chepstow Hurdle 16.1f Soft 2/9; 24 Apr Chepstow Hurdle 16.1f Good 5/5; 13 Nov Cheltenham Hurdle 21f Good 12/18 fig 107
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); First run over fences in our data
- Disco Davis (hrs_35054453) | 7yo G | 142lb | OR 90 | draw 0 | jockey Conor O'Farrell | trainer Sarah-Jayne Davies (14d 0/6) | headgear p | last run 29 days | form P65P42 | MARKET 3.0% | 09:00 median 23.00 | Matchbook -
    comment: Disco Davis showed his best last time with a second, and a fourth two starts back backs that up, but he has been pulled up twice in his last six and is yet to win in that spell.
    DATA: model 2.0% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 25 Sep Worcester Chase 20f Good PU/12; 12 Oct Worcester Chase 20f Good 4/9; 18 Nov Ffos Las Chase 19.5f Good To Soft 2/9 fig 89
    DATA for: Carries 18 lb less than average
    DATA against: Best recent form figure 89, 14 lb below field average; Official rating 90, 21 lb below field average; Pulled up in 1 of its last 5 jumps runs
- W B Easy (hrs_40553772) | 6yo G | 147lb | OR 99 | draw 0 | jockey Lorcan Williams | trainer Robert Stephens (14d 1/6) | headgear t | last run 342 days | form 45044- | MARKET 2.8% | 09:00 median 23.00 | Matchbook -
    comment: W B Easy is winless in his last five, with a fourth last time out and a fourth two starts back, and a 342-day layoff is a big hurdle at 147 lb.
    DATA: model 3.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 9 Jan Exeter Chase 17.5f Good To Soft 4/11
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Carries 13 lb less than average
    DATA against: Official rating 99, 12 lb below field average; Returns from a 342-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Calme Olympien (hrs_45192749) | 7yo G | 155lb | OR 107 | draw 0 | jockey David Noonan | trainer Mitchell Hunt & Tim Vaughan (14d 0/5) | headgear t | last run 45 days | form 453-46 | MARKET 2.4% | 09:00 median 29.00 | Matchbook -
    comment: Sixth last time out after a fourth two starts back and a third three starts back, he is winless in his last five and returns after 45 days off; he has run over today's trip and going, though 155 lb is a hefty burden for an official 107.
    DATA: model 4.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 1 Apr Wincanton Hurdle 21.4f Good 3/8; 9 Oct Chepstow Hurdle 19.5f Good To Soft 4/15; 2 Nov Plumpton Hurdle 20.5f Good 6/7 fig 95
    DATA against: Best recent form figure 95, 8 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Last-run finishing speed -4.8% vs that field (faded); First run over fences in our data
- Willmount (hrs_28824530) | 8yo G | 169lb | OR 121 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 0/10) | headgear - | wind surgery | last run 12 days | form /F3P-P | MARKET 2.1% | 09:00 median 34.00 | Matchbook -
    comment: He has run on today's going and carries 169 lb off an official mark of 121, though two pulled-up efforts since are the one worry.
    DATA: model 3.6% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 13 Feb Chepstow Chase 19.4f Soft PU/4; 5 Dec Chepstow Chase 19.5f Good To Soft PU/9
    DATA for: Official rating 121, 10 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 9 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 2 of its last 2 jumps runs
- Minella Apprentice (hrs_50906338) | 6yo G | 156lb | OR 108 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/28) | headgear - | last run 403 days | form 1/24- | MARKET 2.0% | 09:00 median 34.00 | Matchbook -
    comment: Fourth last time out, with a second and a win before that, reads respectably, but Minella Apprentice returns after 403 days off, carries 156 lb and comes from a yard 0/28 lately.
    DATA: model 5.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 28 runs, last 14 days; Returns from a 403-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 2:21 Ffos Las | race_id rac_32307851953 | Adept GRP Cabinets Handicap Steeple Chase
Chase | Class 5 | 3m1f60y | going Good To Soft | Turf | 18 runners | rating band 0-105 | age 4yo+
DATA pace: Lone leader - Amateur is the only habitual front-runner and may be allowed an easy lead.
- River Voyage (hrs_29907157) | 8yo G | 165lb | OR 102 | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 0/10) | headgear - | last run 39 days | form 3P14-1 | MARKET 16.1% | 09:00 median 4.50 | Matchbook - | CHECK (skip line 4.27)
    comment: River Voyage won last time out and also three starts back, with a fourth two starts back in between, and he has run on today's going before.
    DATA: model 13.0% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 20 Feb Ffos Las Chase 23.8f Heavy 1/7; 26 Mar Chepstow Chase 30.6f Good To Soft 4/9; 8 Nov Ffos Las Hurdle 24f Soft 1/11 fig 104
    DATA for: Best recent form figure 104, 12 lb above field average; Official rating 102, 7 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 7 lb more than average
- Klic Boum (hrs_39901120) | 6yo G | 161lb | OR 98 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/28) | headgear - | last run 18 days | form 25-222 | MARKET 13.5% | 09:00 median 5.50 | Matchbook -
    comment: Klic Boum has been second in four of his last five starts, including last time out, and he's fit enough after 18 days, having run on today's going before. Yet to win in that spell and carrying 161 lb, he's held back by a yard without a winner in 28 runners lately.
    DATA: model 9.2% | style Held up (led 3% of runs) | runs in data 5 | last 3: 28 Oct Newton Abbot Chase 16.5f Good To Soft 2/5 fig 94; 5 Nov Plumpton Chase 20f Good 2/4 fig 95; 29 Nov Ffos Las Chase 19.5f Good To Soft 2/10 fig 101
    DATA for: Best recent form figure 101, 9 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 28 runs, last 14 days
- Ted The Thief (hrs_40786634) | 6yo G | 150lb | OR 87 | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/21) | headgear - | last run 41 days | form 3212-5 | MARKET 8.6% | 09:00 median 9.00 | Matchbook -
    comment: Ted The Thief has a solid recent record, with a win three starts back and a second two starts back, but he was only fifth last time and returns after 41 days.
    DATA: model 9.5% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 12 Feb Taunton Chase 23f Heavy 1/10; 6 Mar Exeter Chase 24.2f Good To Soft 2/9; 6 Nov Fontwell Chase 26f Good To Soft 5/6 fig 78
    DATA for: Good recent finishing positions; Carries 8 lb less than average
    DATA against: Best recent form figure 78, 14 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 87, 8 lb below field average; Trainer 0 wins from 21 runs, last 14 days
- Mr Griffiths (hrs_47898823) | 6yo G | 168lb | OR 105 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 2/31) | headgear b | last run 18 days | form 1F5-54 | MARKET 8.5% | 09:00 median 8.50 | Matchbook -
    comment: Fourth last time out and fit after 18 days, Mr Griffiths has run over today's trip and going before, and his win came five starts back.
    DATA: model 9.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 23 Mar Wincanton Hurdle 24.7f Good 5/10; 24 May Uttoxeter Chase 24f Good 5/7; 29 Nov Carlisle Chase 26f Good To Soft 4/9 fig 105
    DATA for: Best recent form figure 105, 13 lb above field average; Official rating 105, 10 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs
- Jack's Jury (hrs_39959241) | 6yo G | 154lb | OR 91 | draw 0 | jockey Callum Pritchard | trainer Barry Murphy (14d 0/3) | headgear tp | last run 32 days | form 3U1534 | MARKET 7.7% | 09:00 median 9.00 | Matchbook -
    comment: Jack's Jury was fourth last time out, with a third two starts back and a win four starts back, and he has run over today's trip and going before after 32 days off.
    DATA: model 6.4% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 22 Oct Ffos Las Chase 19.5f Soft 5/9 fig 80; 8 Nov Ffos Las Chase 24f Good 3/6 fig 89; 15 Nov Fontwell Chase 27.5f Soft 4/11 fig 89
    DATA for: Has won at this trip or further
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- The Scorpion King (hrs_28677026) | 8yo G | 156lb | OR 93 | draw 0 | jockey Ben Jones | trainer Oliver Signy (14d 0/0) | headgear p | last run 261 days | form 4P638- | MARKET 7.2% | 09:00 median 9.75 | Matchbook -
    DATA: model 5.4% | style Held up (led 4% of runs) | runs in data 3 | last 3: 11 Jan Fontwell Chase 26f Soft 6/10; 6 Mar Exeter Chase 24.2f Good To Soft 3/9; 31 Mar Bangor-on-Dee Chase 24.1f Good 8/10
    DATA against: Returns from a 261-day break
- Back On Track (hrs_48644036) | 6yo G | 145lb | OR 82 | draw 0 | jockey Tom Cannon | trainer J Hill (14d 0/0) | headgear p (1st time) | last run 303 days | form 2/P88- | MARKET 5.7% | 09:00 median 13.00 | Matchbook -
    comment: Back On Track returns after 303 days off, with a second four starts back his best recent finish, then a pulled up and two eighths since. He is winless in that spell, so he's unexposed and could still improve, carrying 145 lb.
    DATA: model 0.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 26 Jan Plumpton Hurdle 15.9f Soft 8/8; 17 Feb Newbury Hurdle 16.3f Soft 8/11
    DATA for: Carries 13 lb less than average; First-time headgear
    DATA against: Official rating 82, 13 lb below field average; Last-run finishing speed -2.6% vs that field (faded); Returns from a 303-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Esperti (hrs_25427703) | 9yo G | 167lb | OR 104 | draw 0 | jockey Sean Bowen | trainer David Rees (14d 0/2) | headgear - | last run 10 days | form 1-2375 | MARKET 5.5% | 09:00 median 13.00 | Matchbook -
    comment: Esperti has been on the slide since a win five starts back, finishing a third, then a seventh, and a fifth last time out, though he's fresh enough after ten days and has run over today's trip and going. Carrying 167 lb off a mark of 104 looks a lot to ask.
    DATA: model 3.9% | style Held up (led 5% of runs) | runs in data 9 | last 3: 30 May Stratford Chase 27.5f Good To Firm 3/5; 20 Nov Chepstow Chase 23.5f Good 7/11; 7 Dec Ffos Las Chase 25.5f Good To Soft 5/13 fig 100
    DATA for: Best recent form figure 100, 8 lb above field average; Official rating 104, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 9 lb more than average
- Bataillon (hrs_38159870) | 8yo G | 165lb | OR 102 | draw 0 | jockey Jack Stenhouse(7) | trainer Philip Hobbs & Johnson White (14d 3/19) | headgear b (1st time) | last run 51 days | form 1243-0 | MARKET 4.5% | 09:00 median 17.00 | Matchbook -
    comment: Bataillon has a consistent profile, with a third two starts back and a win five starts back, and he has run over today's trip and going, but he was unplaced last time and returns after 51 days off.
    DATA: model 8.9% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 5 Mar Wincanton Chase 25.1f Good To Soft 4/8; 21 Apr Ffos Las Chase 23.8f Good 3/9; 27 Oct Bangor-on-Dee Chase 24f Good To Soft 11/13
    DATA for: Official rating 102, 7 lb above field average; First-time headgear
    DATA against: Last-run finishing speed -11.6% vs that field (faded); Carries 7 lb more than average
- Rubys Legacy (hrs_40373865) | 7yo G | 152lb | OR 89 | draw 0 | jockey Jay Tidball(5) | trainer David Rees (14d 0/2) | headgear t | last run 29 days | form 4/26-5 | MARKET 4.4% | 09:00 median 17.00 | Matchbook -
    comment: Rubys Legacy is winless in his last four, though a second three starts back shows he can go close, and he has run on today's going before. Fifth last time out and 29 days off leave him a midfield type, while 152 lb is a handy burden to shoulder.
    DATA: model 3.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 18 Nov Ffos Las Chase 24f Good To Soft 5/15 fig 85
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 85, 7 lb below field average; Official rating 89, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Skin Full (hrs_34860217) | 7yo G | 145lb | OR 82 | draw 0 | jockey David Noonan | trainer David Pipe (14d 1/15) | headgear - | last run 647 days | form 94621/ | MARKET 3.4% | 09:00 median 19.00 | Matchbook -
    comment: Skin Full won last time out and was second two starts back, but that came 647 days ago, and he faces a huge test of fitness after such a layoff.
    DATA: model 3.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 13 lb less than average
    DATA against: Official rating 82, 13 lb below field average; Returns from a 647-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Valirann Gold (hrs_23643305) | 9yo G | 142lb | OR 77 | draw 0 | jockey Isabelle Ryder(5) | trainer Harriet Brown (14d 0/3) | headgear t | last run 13 days | form 2-5544 | MARKET 3.1% | 09:00 median 23.00 | Matchbook -
    comment: Without a win in his last five, Valirann Gold has finished fourth, fourth, fifth and fifth since a second five starts back, and he's hard to fancy off 142 lb.
    DATA: model 2.4% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 12 Oct Worcester Chase 23f Good 5/9; 15 Nov Fontwell Chase 21.5f Soft 4/9 fig 69; 4 Dec Exeter Chase 30.5f Good 4/5 fig 72
    DATA for: Carries 16 lb less than average
    DATA against: Best recent form figure 72, 20 lb below field average; Official rating 77, 18 lb below field average
- Karuma Grey (hrs_29116955) | 8yo G | 163lb | OR 100 | draw 0 | jockey Kielan Woods | trainer Barry Murphy (14d 0/3) | headgear - | wind surgery | last run 64 days | form F5P-P5 | MARKET 2.2% | 09:00 median 29.00 | Matchbook -
    comment: The risk is the 64-day break and a patchy completion record.
    DATA: model 4.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 25 Mar Hexham Chase 31.9f Soft PU/11; 5 May Ffos Las Chase 23.8f Good PU/9; 14 Oct Ffos Las Chase 28f Soft 5/7
    DATA for: Official rating 100, 5 lb above field average
    DATA against: Carries 5 lb more than average; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 2 of its last 5 jumps runs
- Shuil Rocco (hrs_52709034) | 5yo G | 152lb | OR 89 | draw 0 | jockey Shane Fenelon(5) | trainer Mickey Bowen (14d 0/12) | headgear b (1st time) | last run 29 days | form 704-67 | MARKET 2.1% | 09:00 median 29.00 | Matchbook -
    comment: Shuil Rocco is winless in his last five, finishing seventh last time out and a sixth two starts back, so he is hard to fancy off 152 lb.
    DATA: model 3.4% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 24 Apr Chepstow Hurdle 19.5f Good 4/8; 17 May Stratford Hurdle 22f Good To Firm 6/6; 18 Nov Ffos Las Chase 24f Good To Soft 7/15
    DATA for: Carries 6 lb less than average; First-time headgear
    DATA against: Official rating 89, 6 lb below field average; Trainer 0 wins from 12 runs, last 14 days
- Fame And Fun (hrs_27414709) | 9yo G | 160lb | OR 97 | draw 0 | jockey James Bowen | trainer Mickey Bowen (14d 0/12) | headgear tp | last run 39 days | form /323-P | MARKET 2.1% | 09:00 median 23.00 | Matchbook -
    comment: Fame And Fun is yet to win in his last four starts, though a third, a second and a third before last time's pulled-up effort show he can get involved, and he has run on today's going. Carrying 160 lb off 97 after 39 days off, he needs to bounce back.
    DATA: model 3.0% | style Unknown | runs in data 1 | last 3: 8 Nov Ffos Las Chase 24f Good PU/6
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Welcheston Warrier (hrs_40942111) | 6yo G | 157lb | OR 94 | draw 0 | jockey Ned Fox(3) | trainer Clive Boultbee-Brooks (14d 1/7) | headgear t (1st time) | last run 29 days | form P223-P | MARKET 2.0% | 09:00 median 34.00 | Matchbook -
    comment: Welcheston Warrier is hard to fancy after being pulled up last time out, and he is yet to win in his last five starts, though a third two starts back and a second three starts back show some ability.
    DATA: model 5.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 7 Mar Hereford Hurdle 25.5f Good 2/6; 14 Apr Newton Abbot Hurdle 26.5f Good 3/6; 18 Nov Ffos Las Chase 24f Good To Soft PU/15
    DATA for: First-time headgear
    DATA against: Pulled up in 2 of its last 5 jumps runs
- Astronomic View (hrs_25606189) | 9yo G | 168lb | OR 105 | draw 0 | jockey Lucy Gardner | trainer Susan Gardner (14d 1/7) | headgear p | last run 225 days | form 236P-P | MARKET 1.9% | 09:00 median 34.00 | Matchbook -
    comment: The risk is two pulled-up efforts since and a 225-day absence.
    DATA: model 5.0% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 25 Feb Bangor-on-Dee Chase 29.6f Soft 6/11; 17 Mar Exeter Hurdle 21.6f Good To Soft PU/11; 6 May Newton Abbot Chase 25.8f Good PU/5
    DATA for: Official rating 105, 10 lb above field average
    DATA against: Poor recent finishing positions; Carries 10 lb more than average; Returns from a 225-day break; Pulled up in 2 of its last 5 jumps runs
- Amateur (hrs_8767668) | 13yo G | 168lb | OR 105 | draw 0 | jockey Lorcan Williams | trainer John & Rhys Flint (14d 0/3) | headgear p | last run 237 days | form 8/3U4- | MARKET 1.5% | 09:00 median 41.00 | Matchbook -
    DATA: model 3.0% | style Leader (led 38% of runs) | runs in data 2 | last 3: 26 Mar Chepstow Chase 30.6f Good To Soft UR/9; 24 Apr Chepstow Chase 26.2f Good 4/6
    DATA for: Official rating 105, 10 lb above field average; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -2.8% vs that field (faded); Carries 10 lb more than average; Returns from a 237-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Fell or unseated in 1 of its last 2 jumps runs; Aged 13, older than most of this field

## 2:51 Ffos Las | race_id rac_32307853890 | Mickey Bowen Racing Mares' Handicap Hurdle Race
Hurdle | Class 5 | 2m7f191y | going Good To Soft | Turf | 12 runners | rating band 0-100 | age 4yo+
DATA pace: Lone leader - Jurassic Pet is the only habitual front-runner and may be allowed an easy lead.
- Seventeenothree (hrs_48499241) | 6yo M | 158lb | OR 82 | draw 0 | jockey Ben Jones | trainer Kayley Woollacott (14d 1/6) | headgear t | last run 25 days | form 9452-1 | MARKET 24.7% | 09:00 median 3.25 | Matchbook - | CHECK (skip line 3.09)
    comment: Seventeenothree arrives in cracking nick, a winner last time out and a second two starts back, and she is fresh enough after 25 days off.
    DATA: model 8.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Nov Exeter Hurdle 23f Good 1/5 fig 113
    DATA for: Best recent form figure 113, 27 lb above field average; Recent figures 31 lb above its current mark (looks well handicapped)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Sweet Honey B (hrs_34652562) | 8yo M | 162lb | OR 86 | draw 0 | jockey Ned Fox(3) | trainer Clive Boultbee-Brooks (14d 1/7) | headgear p (1st time) | last run 67 days | form 56-066 | MARKET 17.5% | 09:00 median 4.50 | Matchbook -
    comment: The risk is a 67-day absence and a winless run of four sixth-or-worse finishes in her last five starts, with 162 lb to carry.
    DATA: model 16.6% | style Held up (led 3% of runs) | runs in data 4 | last 3: 19 Aug Worcester Hurdle 16f Good 10/14; 10 Sep Worcester Hurdle 20f Good 6/10; 11 Oct Chepstow Hurdle 19.5f Good To Soft 6/13
    DATA for: Official rating 86, 6 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly); First-time headgear
    DATA against: Poor recent finishing positions; Carries 6 lb more than average
- Good Girl Rachel (hrs_58132662) | 6yo M | 151lb | OR 75 | draw 0 | jockey Sam Twiston-Davies | trainer Ben Clarke (14d 1/11) | headgear tv | last run 31 days | form 89-435 | MARKET 10.9% | 09:00 median 7.50 | Matchbook -
    comment: On the plus side, she was third two starts back and has run over today's trip and going.
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 20 May Ffos Las Hurdle 23.9f Good To Soft 4/8; 10 Jun Fontwell Hurdle 25.8f Good 3/5; 16 Nov Plumpton Hurdle 25f Good To Soft 5/7 fig 68
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 68, 18 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 75, 5 lb below field average; Last-run finishing speed -3.9% vs that field (faded)
- Jurassic Pet (hrs_41597129) | 6yo M | 166lb | OR 90 | draw 0 | jockey Miss Lily Bradstock(7) | trainer Sara Bradstock (14d 0/2) | headgear t | last run 31 days | form 430-76 | MARKET 8.3% | 09:00 median 9.00 | Matchbook -
    comment: Jurassic Pet is winless in her last five, with a sixth last time out and a seventh before that, though a third four starts back shows she can pick up a cheque, and she has run on today's going.
    DATA: model 5.0% | style Leader (led 54% of runs) | runs in data 5 | last 3: 17 Mar Exeter Hurdle 23.1f Good To Soft 10/17; 1 Oct Southwell Hurdle 24.3f Good 7/8; 16 Nov Plumpton Hurdle 25f Good To Soft 6/7 fig 85
    DATA for: Official rating 90, 10 lb above field average; Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -3.0% vs that field (faded); Poor recent finishing positions; Carries 10 lb more than average
- Stamina Chope (hrs_15566649) | 10yo M | 156lb | OR 80 | draw 0 | jockey Lewis Saunders(5) | trainer Dave Roberts (14d 0/1) | headgear - | last run 41 days | form 43-633 | MARKET 8.3% | 09:00 median 9.50 | Matchbook -
    comment: Stamina Chope has been placed in three of her last five, including a third last time out and another third two starts back, and she has run over today's trip and going before. However, she is winless in that spell, 156 lb is a big burden and 41 days off is a fair break.
    DATA: model 11.6% | style Held up (led 3% of runs) | runs in data 6 | last 3: 4 Sep Worcester Hurdle 23f Good 6/10; 19 Oct Plumpton Hurdle 25f Good 3/5 fig 78; 6 Nov Fontwell Hurdle 26f Good 3/4
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 78, 8 lb below field average; Last-run finishing speed -3.8% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 5 runs; Aged 10, older than most of this field
- Dawn's Desire (hrs_49389172) | 6yo M | 145lb | OR 69 | draw 0 | jockey Harry Kimber | trainer Max Comley (14d 0/21) | headgear - | last run 254 days | form 46438- | MARKET 7.7% | 09:00 median 11.00 | Matchbook -
    comment: Dawn's Desire is winless in her last five, beaten into eighth last time out, and returns after 254 days off with a yard 0 from 21 lately. A third two starts back is the one bright spot, but 145 lb off a mark of 69 is a stiff ask.
    DATA: model 12.0% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 11 Feb Hereford Hurdle 21.7f Heavy 4/6; 14 Mar Fontwell Hurdle 21.7f Soft 3/5; 7 Apr Exeter Hurdle 21.6f Good 8/13
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 69, 11 lb below field average; Trainer 0 wins from 21 runs, last 14 days; Returns from a 254-day break
- Paradise Park (hrs_40959247) | 8yo M | 154lb | OR 78 | draw 0 | jockey Tabitha Worsley | trainer Thomas Faulkner (14d 0/3) | headgear - | last run 249 days | form /6972- | MARKET 7.0% | 09:00 median 11.00 | Matchbook -
    comment: Paradise Park showed a spark when second last time out, though she was beaten in the three runs before that, and a 249-day absence raises fitness questions.
    DATA: model 5.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 21 Feb Chepstow Hurdle 16.1f Soft 9/9; 7 Mar Hereford Hurdle 16.2f Good 7/8; 12 Apr Ffos Las Hurdle 20f Good To Soft 2/12
    DATA for: Last-run finishing speed +8.7% vs that field (finished strongly)
    DATA against: Returns from a 249-day break
- Tottie's Moon (hrs_65549967) | 4yo F | 153lb | OR 78 | draw 0 | jockey Sean Bowen | trainer Mickey Bowen (14d 0/12) | headgear t | last run 39 days | form 54880 | MARKET 5.1% | 09:00 median 13.00 | Matchbook -
    comment: Tottie's Moon is winless in her last five, with an unplaced effort last time and a pair of eighth-placed runs before that, though a fourth four starts back shows she can go close.
    DATA: model 2.7% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 7 Oct Worcester Hurdle 16f Good 8/12; 29 Oct Ffos Las Hurdle 16f Heavy 8/9 fig 82; 8 Nov Ffos Las Hurdle 16f Soft 10/11
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Best recent form figure 82, 4 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Last-run finishing speed -8.1% vs that field (faded); Poor recent finishing positions
- Where's Cato (hrs_39827298) | 7yo M | 168lb | OR 92 | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 0/28) | headgear - | last run 28 days | form 23-54P | MARKET 4.3% | 09:00 median 17.00 | Matchbook -
    comment: The risk is a pulled-up effort last time out, with her yard 0/28 and carrying 168 lb.
    DATA: model 12.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 10 Oct Chepstow Hurdle 19.5f Good To Soft 5/9; 19 Oct Plumpton Hurdle 25f Good 4/5 fig 92; 19 Nov Warwick Chase 20f Soft PU/7
    DATA for: Best recent form figure 92, 6 lb above field average; Official rating 92, 12 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 28 runs, last 14 days; Carries 12 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Nowherenearmilan (hrs_61046699) | 5yo M | 159lb | OR 83 | draw 0 | jockey Freddie Mitchell(3) | trainer Max Comley (14d 0/21) | headgear v (1st time) | last run 21 days | form 358-0P | MARKET 2.8% | 09:00 median 26.00 | Matchbook -
    comment: The main risk is a yard going 0/21 lately, with 159 lb to carry.
    DATA: model 7.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 24 Apr Chepstow Hurdle 16.1f Good 8/12; 4 Nov Chepstow Hurdle 19.5f Good To Soft 10/16; 26 Nov Taunton Hurdle 24f Good To Firm PU/8
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 21 runs, last 14 days; Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Roberta Bishop (hrs_58534987) | 6yo M | 155lb | OR 79 | draw 0 | jockey Shane Quinlan(3) | trainer Katy Price (14d 0/3) | headgear - | last run 5 days | form 9058-0 | MARKET 1.9% | 09:00 median 41.00 | Matchbook -
    comment: Roberta Bishop is winless in her last five, with an unplaced effort last time, an eighth two starts back and a ninth five back, so she is hard to fancy.
    DATA: model 6.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 13 Feb Chepstow Hurdle 16.1f Soft 5/14; 15 Mar Chepstow Hurdle 19.5f Soft 8/10; 12 Dec Lingfield Hurdle 19.5f Good To Soft 10/15
    DATA against: Last-run finishing speed -8.0% vs that field (faded)
- Elfride (hrs_30330230) | 10yo M | 145lb | OR 69 | draw 0 | jockey Aamilah Aswat(7) | trainer Richard Phillips (14d 0/8) | headgear tp | last run 154 days | form 69P5-P | MARKET 1.5% | 09:00 median 51.00 | Matchbook -
    comment: Elfride is hard to fancy, pulled up last time out and again three starts back, with a fifth two starts back her best recent effort and a 154-day absence to overcome.
    DATA: model 3.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 17 Mar Exeter Hurdle 23.1f Good To Soft PU/17; 17 Apr Exeter Hurdle 23.1f Good 5/8; 16 Jul Worcester Chase 23f Good PU/8
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 69, 11 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Returns from a 154-day break; Pulled up in 2 of its last 3 jumps runs; Aged 10, older than most of this field

## 3:21 Ffos Las | race_id rac_32307855827 | Adept GRP Cabinets 'Newcomers' National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 5 | 1m7f182y | going Good To Soft | Turf | 14 runners | rating band - | age 3-5yo
DATA pace: Unclear - Running styles known for only 0 of 14 runners.
- Posh Park (hrs_17397036307) | 4yo G | 160lb | OR - | draw 0 | jockey Harry Skelton | trainer Dan Skelton (14d 19/95) | headgear - | last run - days | form - | MARKET 33.5% | 09:00 median 2.38 | Matchbook -
    comment: Posh Park is an unexposed debutant with no recorded form to go on, so he is open to any amount of improvement. He carries 160 lb, and it is a case of taking him on trust first time out.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (19/95), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mabel's Dream (hrs_17397033178) | 4yo G | 160lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 4/25) | headgear - | last run - days | form - | MARKET 16.0% | 09:00 median 4.50 | Matchbook -
    comment: Mabel's Dream is unexposed on his debut with no recorded form to go on, so he's open to improvement. He carries 160 lb.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Gunbarrell (hrs_17396036070) | 4yo G | 160lb | OR - | draw 0 | jockey Sean Bowen | trainer Olly Murphy (14d 6/40) | headgear - | last run - days | form - | MARKET 15.2% | 09:00 median 5.00 | Matchbook -
    comment: Gunbarrell is unraced, so this is a clean-sheet debut with nothing to go on but potential, and he is open to plenty of improvement.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Major Gold (hrs_17396449098) | 4yo G | 160lb | OR - | draw 0 | jockey Adam Wedge | trainer Emma Lavelle (14d 1/17) | headgear - | last run - days | form - | MARKET 8.1% | 09:00 median 9.50 | Matchbook -
    comment: Major Gold is unexposed on debut with no form to assess, so he is open to any amount of improvement. He carries 160 lb, which gives little else to go on.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Swift Exit (hrs_17397039436) | 5yo G | 160lb | OR - | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 2/20) | headgear - | last run - days | form - | MARKET 7.6% | 09:00 median 10.75 | Matchbook -
    comment: Swift Exit is a completely unexposed gelding with no recorded form to go on, so he arrives open to improvement on debut. He carries 160 lb, and it's a clean slate with plenty to find out.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Baby Rhino (hrs_17397029006) | 5yo G | 160lb | OR - | draw 0 | jockey Jamie Brace(5) | trainer Rebecca Curtis (14d 0/10) | headgear - | last run - days | form - | MARKET 3.6% | 09:00 median 23.00 | Matchbook -
    comment: Baby Rhino is an unraced gelding with no recorded form, so he is totally unexposed and open to improvement.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Ask Ernie (hrs_63203448) | 5yo G | 160lb | OR - | draw 0 | jockey Ned Fox(3) | trainer Venetia Williams (14d 2/19) | headgear - | last run - days | form - | MARKET 3.4% | 09:00 median 26.00 | Matchbook -
    comment: Ask Ernie is an unraced gelding with no form to go on, so he's a fully unexposed sort who is open to improvement. He carries 160 lb on his first outing.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Bluberry Tart (hrs_17396041285) | 5yo M | 153lb | OR - | draw 0 | jockey James Bowen | trainer Nicky Martin (14d 0/1) | headgear - | last run - days | form - | MARKET 2.5% | 09:00 median 34.00 | Matchbook -
    comment: Bluberry Tart is unraced, so she's a clean slate and wholly unexposed, with any improvement still to be shown. She carries 153 lb on debut, and there's no form to lean on yet.
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Remco's Friend (hrs_17397037350) | 4yo G | 160lb | OR - | draw 0 | jockey Nick Slatter(3) | trainer David Killahena & Graeme McPherson (14d 0/11) | headgear - | last run - days | form - | MARKET 2.3% | 09:00 median 51.00 | Matchbook -
    comment: Remco's Friend is unexposed with no recorded form, so there's plenty of scope for improvement on debut.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Past Midnight (hrs_17396032941) | 4yo F | 153lb | OR - | draw 0 | jockey Lorcan Williams | trainer Jeremy Scott (14d 0/10) | headgear - | last run - days | form - | MARKET 2.3% | 09:00 median 41.00 | Matchbook -
    comment: Past Midnight is an unraced filly with no form to assess, so she is a pure unknown and open to plenty of improvement.
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Piran Moon (hrs_17397035264) | 4yo G | 160lb | OR - | draw 0 | jockey Lucy Gardner | trainer Susan Gardner (14d 1/7) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 81.00 | Matchbook -
    comment: Piran Moon is unexposed with no recorded form to go on, so this gelding's debut is a real step into the unknown, and he carries 160 lb. Being lightly raced, he is open to improvement, though there is nothing to judge him on yet.
    DATA: model 7.4% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Full of Ambition (hrs_17397031092) | 5yo M | 153lb | OR - | draw 0 | jockey Bradley Harris(3) | trainer Neil Mulholland (14d 4/32) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 51.00 | Matchbook -
    comment: Full of Ambition is unexposed, with no recorded form to go on, so any improvement is a bonus for this mare.
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Poetic Vision (hrs_17396529409) | 5yo M | 153lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 4/32) | headgear - | last run - days | form - | MARKET 1.7% | 09:00 median 41.00 | Matchbook -
    comment: Poetic Vision is unexposed on her debut, so there's no form to lean on and plenty of scope for improvement.
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- El Fire Girl (hrs_17397025877) | 4yo F | 153lb | OR - | draw 0 | jockey Kielan Woods | trainer Debra Hamer (14d 0/0) | headgear - | last run - days | form - | MARKET 0.5% | 09:00 median 201.00 | Matchbook -
    comment: Unraced and open to any amount of improvement, El Fire Girl makes her debut with no form to assess, so she's an unexposed filly who must be judged on what she shows first time. She carries 153 lb.
    DATA: model 6.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
