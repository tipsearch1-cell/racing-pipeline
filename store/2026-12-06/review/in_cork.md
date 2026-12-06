# Card review packet: Cork, 2026-12-06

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
{"meeting": "cork", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:55 Cork | race_id rac_32306773044 | Irish Stallion Farms EBF Fillies Academy Hurdle
Hurdle |  | 2m1f75y | going Yielding To Soft | Turf | 6 runners | rating band - | age 3yo
DATA pace: Unclear - Running styles known for only 2 of 6 runners.
- Glenageary (hrs_17395210014) | 3yo F | 149lb | OR - | draw 0 | jockey Danny Mullins | trainer W. P. Mullins (14d 16/46) | headgear - | last run 27 days | form 6 | MARKET 37.4% | 09:00 median 2.38 | Matchbook 2.50
    comment: Glenageary is unexposed, with just one recent outing to go on, a sixth last time out 27 days ago, and she remains yet to win. Carrying 149 lb, she has scope for improvement, and her yard is in cracking form with 16 from 46 in the last fortnight.
    DATA: model 23.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 9 Nov Punchestown (IRE) Hurdle 18.5f Good To Yielding 6/9
    DATA for: Trainer 35% wins (16/46), last 14 days
    DATA against: Last-run finishing speed -4.9% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Zephyrus Power (hrs_17396562785) | 3yo F | 149lb | OR - | draw 0 | jockey Sean Flanagan | trainer Liz Doyle (14d 1/4) | headgear - | last run - days | form - | MARKET 21.5% | 09:00 median 4.00 | Matchbook 4.50
    comment: Zephyrus Power is unexposed on her debut, with no recorded form to go on, so she is open to improvement. She carries 149 lb, and her first run should reveal plenty about her profile.
    DATA: model 15.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Media Star (hrs_17396359400) | 3yo F | 149lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 4/42) | headgear - | last run - days | form - | MARKET 18.2% | 09:00 median 4.50 | Matchbook 5.70
    comment: Media Star is a debutant with no recorded form, so she is unexposed and open to improvement. She carries 149 lb, and there is nothing yet to judge her on beyond that.
    DATA: model 15.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Silk's Legacy (hrs_17395213143) | 3yo F | 149lb | OR - | draw 0 | jockey Sam Ewing | trainer Gordon Elliott (14d 8/73) | headgear - | last run 27 days | form P | MARKET 9.6% | 09:00 median 9.00 | Matchbook 10.00
    comment: Silk's Legacy is lightly raced and unexposed, pulled up on her latest outing 27 days ago, so she is yet to show what she can do and may have more to offer. She carries 149 lb here.
    DATA: model 13.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 9 Nov Punchestown (IRE) Hurdle 18.5f Good To Yielding PU/9
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Lupe Lamora (hrs_17396560699) | 3yo F | 149lb | OR - | draw 0 | jockey Josh Williamson(3) | trainer Ian Patrick Donoghue (14d 0/9) | headgear - | last run - days | form - | MARKET 8.7% | 09:00 median 10.00 | Matchbook 11.50
    comment: Lupe Lamora is a complete unknown on her debut, so there's no form to lean on and plenty of scope for improvement. She is lightly raced in the truest sense, carrying 149 lb, and looks open to progress as an unexposed filly.
    DATA: model 15.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 0 runs in our data, so the model has little to go on
- Try Once More (hrs_17396561742) | 3yo F | 149lb | OR - | draw 0 | jockey Benjamin P Kennedy(7) | trainer Francis J Flood (14d 0/1) | headgear - | last run - days | form - | MARKET 4.7% | 09:00 median 19.00 | Matchbook 22.00
    comment: She shoulders 149 lb on what looks a debut, which makes the weight an intriguing angle.
    DATA: model 15.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 12:25 Cork | race_id rac_32307084901 | BAR 1 Betting Maiden Hurdle (Div I)
Hurdle |  | 2m1f75y | going Yielding To Soft | Turf | 23 runners | rating band - | age 4yo+
DATA pace: Unclear - Running styles known for only 6 of 23 runners.
- Bon Bon Fizz (hrs_59895906) | 6yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/73) | headgear - | last run 33 days | form FF12-6 | MARKET 32.6% | 09:00 median 2.20 | Matchbook 2.32
    DATA: model 14.7% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 5 Mar Thurles NH Flat 16.6f Soft To Heavy 1/8; 30 Apr Punchestown NH Flat 16.4f Yielding 2/10; 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 6/15 fig 107
    DATA for: Best recent form figure 107, 10 lb above field average; Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 2 jumps runs
- Granite Bay (hrs_37576525) | 5yo G | 166lb | OR - | draw 0 | jockey Aidan Kelly | trainer Jarlath P Fahey (14d 0/0) | headgear - | last run 70 days | form /- | MARKET 17.0% | 09:00 median 3.75 | Matchbook 5.00
    DATA: model 9.1% | style Leader (led 29% of runs) | runs in data 5 | last 3: 27 Jul Galway Flat 16.8f Good 7/20; 12 Sep Chester Flat 15.9f Soft 2/10; 27 Sep Curragh Flat 16.8f Heavy 24/30
    DATA against: Last-run finishing speed -7.5% vs that field (faded); First run over hurdles in our data
- Coral Sunset (hrs_17396566957) | 6yo M | 159lb | OR - | draw 0 | jockey Mike O'Connor | trainer Henry de Bromhead (14d 3/38) | headgear - | last run 567 days | form 1- | MARKET 9.8% | 09:00 median 6.00 | Matchbook 9.60
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 567-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Carey's Road (hrs_17396361486) | 4yo G | 166lb | OR - | draw 0 | jockey Mark Walsh | trainer James Joseph Mangan (14d 0/1) | headgear - | last run - days | form - | MARKET 7.3% | 09:00 median 8.00 | Matchbook 13.50
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Elusive Legend (hrs_17395469721) | 5yo G | 166lb | OR - | draw 0 | jockey Sean Flanagan | trainer Barry Connell (14d 0/1) | headgear - | last run 22 days | form 6 | MARKET 3.9% | 09:00 median 13.00 | Matchbook 28.00
    DATA: model 2.7% | style Unknown | runs in data 1 | last 3: 14 Nov Navan (IRE) NH Flat 16f Good To Yielding 6/9 fig 103
    DATA for: Best recent form figure 103, 6 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Ocean Warrior (hrs_17396236326) | 5yo G | 166lb | OR - | draw 0 | jockey Ben Harvey | trainer Karl Thornton (14d 1/3) | headgear - | last run 245 days | form F- | MARKET 3.4% | 09:00 median 19.00 | Matchbook 28.00
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 245-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Clounanna (hrs_17396558613) | 4yo G | 166lb | OR - | draw 0 | jockey  | trainer Connor King (14d 1/2) | headgear - | last run 252 days | form P- | MARKET 3.2% | 09:00 median 21.00 | Matchbook 27.00
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 252-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Watty Dobbin (hrs_17395967232) | 6yo G | 166lb | OR - | draw 0 | jockey Danny Mullins | trainer J P Flavin (14d 1/5) | headgear - | last run - days | form - | MARKET 3.0% | 09:00 median 21.00 | Matchbook 32.00
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Ballydawley (hrs_17395862932) | 4yo G | 166lb | OR - | draw 0 | jockey Phillip Enright | trainer Robert Tyner (14d 0/2) | headgear - | last run - days | form - | MARKET 2.2% | 09:00 median 29.00 | Matchbook 44.00
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Kheops Succes (hrs_17396568000) | 4yo G | 166lb | OR - | draw 0 | jockey  | trainer Robert Tyner (14d 0/2) | headgear - | last run - days | form - | MARKET 2.1% | 09:00 median 29.00 | Matchbook 55.00
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Miracle Mile (hrs_17396569043) | 6yo G | 166lb | OR - | draw 0 | jockey Tiernan Power Roche | trainer P. J. Rothwell (14d 1/30) | headgear - | last run - days | form - | MARKET 1.6% | 09:00 median 41.00 | Matchbook 60.00
    DATA: model 4.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Racing Royalty (hrs_25746084) | 7yo G | 166lb | OR - | draw 0 | jockey Alan O'Sullivan(5) | trainer Gillian Scott (14d 0/5) | headgear - | last run 38 days | form /- | MARKET 1.5% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 5.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 8 Sep Galway Flat 7f Soft 7/11; 5 Oct Killarney Flat 8.1f Soft 14/15; 29 Oct Punchestown (IRE) Flat 7f Yielding 7/12 fig 42
    DATA against: Poor recent finishing positions; First run over hurdles in our data
- Breac In The Box (hrs_17396360443) | 4yo F | 159lb | OR - | draw 0 | jockey Carl Millar(5) | trainer David Kenneth Budds (14d 0/1) | headgear - | last run - days | form - | MARKET 1.4% | 09:00 median 51.00 | Matchbook 75.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Midnight Reign (hrs_17392523246) | 4yo G | 166lb | OR - | draw 0 | jockey Jordan Gainford | trainer Paul Nolan (14d 0/15) | headgear - | last run 32 days | form 07 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 75.00
    DATA: model 2.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 23 Sep Listowel Hurdle 16f Good 12/16; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 7/14 fig 82
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Best recent form figure 82, 15 lb below field average; Trainer 0 wins from 15 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Sumdreamer (hrs_17396366701) | 5yo M | 159lb | OR - | draw 0 | jockey Niall Moore(5) | trainer Donncha Duggan (14d 1/5) | headgear - | last run - days | form - | MARKET 1.4% | 09:00 median 51.00 | Matchbook 75.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Raging Raptor (hrs_17394779255) | 4yo G | 166lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Paul Nolan (14d 0/15) | headgear h (1st time) | last run 33 days | form 0 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 80.00
    DATA: model 4.1% | style Unknown | runs in data 1 | last 3: 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 13/15
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Tarasorder (hrs_17396571129) | 4yo F | 159lb | OR - | draw 0 | jockey I. J. Power | trainer Paul Patrick Moloney (14d 0/0) | headgear - | last run 231 days | form 4- | MARKET 1.3% | 09:00 median 51.00 | Matchbook 80.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 231-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Straight Bourbon (hrs_17395152649) | 5yo G | 166lb | OR - | draw 0 | jockey Peter Smithers(5) | trainer Maike Magnussen (14d 0/2) | headgear - | last run 28 days | form P/5F-3 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 75.00
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Nov Naas (IRE) Hurdle 19f Good To Yielding 3/10
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Onlyonecece (hrs_17396570086) | 4yo F | 159lb | OR - | draw 0 | jockey  | trainer Donncha Duggan (14d 1/5) | headgear - | last run - days | form - | MARKET 1.2% | 09:00 median 51.00 | Matchbook 85.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Well Eliot (hrs_17394416291) | 5yo G | 166lb | OR - | draw 0 | jockey Jordan Canavan(7) | trainer J P Flavin (14d 1/5) | headgear - | last run 12 days | form P43-0 | MARKET 1.2% | 09:00 median 81.00 | Matchbook 75.00
    DATA: model 2.2% | style Unknown | runs in data 1 | last 3: 24 Nov Tramore (IRE) Hurdle 16f Soft To Heavy 13/15
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- She'stakingchances (hrs_17396365658) | 4yo F | 159lb | OR - | draw 0 | jockey Danny Power(7) | trainer James William Hannon (14d 0/1) | headgear - | last run - days | form - | MARKET 1.1% | 09:00 median 81.00 | Matchbook 80.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Berkshire Echo (hrs_52451651) | 6yo G | 166lb | OR - | draw 0 | jockey Liam McKenna(3) | trainer Martin Hassett (14d 0/1) | headgear - | last run 14 days | form 0/4-0 | MARKET 0.4% | 09:00 median 126.00 | Matchbook 220.00
    DATA: model 2.4% | style Unknown | runs in data 1 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 12/15
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Moonquake (hrs_17395532301) | 5yo G | 166lb | OR - | draw 0 | jockey J. J. Slevin | trainer W J Martin (14d 0/1) | headgear t (1st time) | last run 14 days | form P/9-P0 | MARKET 0.4% | 09:00 median 126.00 | Matchbook 270.00
    DATA: model 2.6% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 10/15
    DATA for: First-time headgear
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 12:55 Cork | race_id rac_32306774981 | BAR 1 Betting Maiden Hurdle (Div II)
Hurdle |  | 2m1f75y | going Yielding To Soft | Turf | 23 runners | rating band - | age 4yo+
DATA pace: Unclear - Running styles known for only 11 of 23 runners.
- The Wager (hrs_49757687) | 5yo G | 166lb | OR - | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 16/46) | headgear - | last run 221 days | form 2/177- | MARKET 31.4% | 09:00 median 2.20 | Matchbook 2.62
    DATA: model 9.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 14 Jan Fairyhouse NH Flat 16f Yielding 1/9; 11 Mar Cheltenham NH Flat 16.4f Good 7/21; 29 Apr Punchestown NH Flat 16.6f Yielding 7/10
    DATA for: Trainer 35% wins (16/46), last 14 days
    DATA against: Returns from a 221-day break; First run over hurdles in our data
- Broadway Ted (hrs_59186085) | 5yo G | 166lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/73) | headgear - | last run 270 days | form 110- | MARKET 24.6% | 09:00 median 2.63 | Matchbook 3.50
    DATA: model 7.9% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 2 Feb Leopardstown NH Flat 16f Heavy 1/7; 11 Mar Cheltenham NH Flat 16.4f Good 17/21
    DATA against: Last-run finishing speed -2.3% vs that field (faded); Returns from a 270-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Liberator (hrs_59928729) | 5yo G | 166lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 3/38) | headgear - | last run 301 days | form 2- | MARKET 13.9% | 09:00 median 4.50 | Matchbook 6.60
    DATA: model 12.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 8 Feb Navan NH Flat 16f Heavy 2/7
    DATA for: Last-run finishing speed +8.8% vs that field (finished strongly)
    DATA against: Returns from a 301-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Zagor (hrs_42041559) | 4yo G | 166lb | OR - | draw 0 | jockey J. J. Slevin | trainer Joseph Patrick O'Brien (14d 2/29) | headgear - | last run 154 days | form /- | MARKET 7.7% | 09:00 median 9.00 | Matchbook 11.00
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 154-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Flick Of The Wrist (hrs_17396559656) | 4yo G | 166lb | OR - | draw 0 | jockey Daniel King | trainer Connor King (14d 1/2) | headgear - | last run 294 days | form 2- | MARKET 7.4% | 09:00 median 8.50 | Matchbook 13.00
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 294-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Shannonwatersflow (hrs_17394382915) | 4yo G | 166lb | OR - | draw 0 | jockey Simon Torrens | trainer John Queally (14d 0/1) | headgear - | last run - days | form - | MARKET 2.3% | 09:00 median 29.00 | Matchbook 46.00
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Two Tall (hrs_17396563828) | 4yo F | 159lb | OR - | draw 0 | jockey  | trainer Robert Tyner (14d 0/2) | headgear h (1st time) | last run - days | form - | MARKET 1.6% | 09:00 median 41.00 | Matchbook 60.00
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Builtforglory (hrs_17396564871) | 4yo G | 166lb | OR - | draw 0 | jockey Sean Flanagan | trainer James William Hannon (14d 0/1) | headgear - | last run - days | form - | MARKET 1.4% | 09:00 median 51.00 | Matchbook 70.00
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Bresil Star (hrs_63202734) | 4yo G | 166lb | OR - | draw 0 | jockey Sam Ewing | trainer Michael G Kennedy (14d 0/0) | headgear - | last run - days | form - | MARKET 1.3% | 09:00 median 81.00 | Matchbook 70.00
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Jimjohn Kittkath (hrs_17393224142) | 4yo F | 159lb | OR - | draw 0 | jockey I. J. Power | trainer Conor Houlihan (14d 0/3) | headgear h | last run 63 days | form 6 | MARKET 1.1% | 09:00 median 81.00 | Matchbook 90.00
    DATA: model 2.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Oct Killarney Hurdle 17f Good 6/8
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Lair Du Laube (hrs_50188474) | 5yo G | 166lb | OR - | draw 0 | jockey Ms C E Gunn(7) | trainer M A Gunn (14d 0/0) | headgear h (1st time) | last run 301 days | form P/41- | MARKET 1.0% | 09:00 median 81.00 | Matchbook 95.00
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 301-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Mineola Farloe (hrs_17396363572) | 5yo G | 166lb | OR - | draw 0 | jockey Mike O'Connor | trainer James Joseph Mangan (14d 0/1) | headgear - | last run 602 days | form 3P4/ | MARKET 0.9% | 09:00 median 126.00 | Matchbook 90.00
    DATA: model 4.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 602-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Kildinan Lass (hrs_17394783427) | 5yo M | 159lb | OR - | draw 0 | jockey Aidan Kelly | trainer Jonathan Sweeney (14d 0/2) | headgear - | last run 35 days | form 6 | MARKET 0.9% | 09:00 median 126.00 | Matchbook 100.00
    DATA: model 3.7% | style Unknown | runs in data 1 | last 3: 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 6/19
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- D'mighty Porkchop (hrs_17396233197) | 4yo F | 159lb | OR - | draw 0 | jockey Ricky Doyle | trainer Eoin Griffin (14d 0/2) | headgear - | last run - days | form - | MARKET 0.8% | 09:00 median 126.00 | Matchbook 120.00
    DATA: model 3.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Anunnaki (hrs_17392537848) | 6yo G | 166lb | OR - | draw 0 | jockey Tiernan Power Roche | trainer P. J. Rothwell (14d 1/30) | headgear - | last run 41 days | form F/6 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    DATA: model 7.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 6/20
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Darby Hill (hrs_60343339) | 5yo M | 159lb | OR - | draw 0 | jockey Sean O'Keeffe | trainer Paul Nolan (14d 0/15) | headgear - | last run 21 days | form 410-60 | MARKET 0.7% | 09:00 median 126.00 | Matchbook 140.00
    DATA: model 2.3% | style Held up (led 5% of runs) | runs in data 3 | last 3: 14 Apr Clonmel Hurdle 19.8f Yielding 12/17; 13 May Punchestown Hurdle 16f Good To Yielding 6/16; 15 Nov Navan (IRE) Hurdle 16f Good To Yielding 11/17 fig 84
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Poor recent finishing positions
- Tommie K (hrs_17393984489) | 5yo G | 166lb | OR - | draw 0 | jockey Phillip Enright | trainer Robert Tyner (14d 0/2) | headgear t | last run 14 days | form FP-7 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 200.00
    DATA: model 2.9% | style Unknown | runs in data 1 | last 3: 22 Nov Cork (IRE) Hurdle 17f Soft 7/15
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Wungudi (hrs_43164597) | 5yo M | 159lb | OR - | draw 0 | jockey Carl Millar(5) | trainer David Kenneth Budds (14d 0/1) | headgear ht (1st time) | last run 59 days | form /- | MARKET 0.4% | 09:00 median 151.00 | Matchbook 230.00
    DATA: model 3.5% | style Unknown | runs in data 2 | last 3: 5 Aug Sligo Flat 13.3f Yielding 11/14; 8 Oct Thurles Flat 12.7f Yielding 4/14
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly); First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Toor Beag (hrs_40941845) | 8yo G | 166lb | OR - | draw 0 | jockey Liam Quinlan | trainer Ms M Flynn (14d 0/2) | headgear - | last run 276 days | form 7/P- | MARKET 0.4% | 09:00 median 201.00 | Matchbook 230.00
    DATA: model 4.0% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 5 Mar Thurles Hurdle 16.6f Soft PU/18
    DATA against: Returns from a 276-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs; Aged 8, older than most of this field
- Smithfield (hrs_55484443) | 4yo G | 166lb | OR - | draw 0 | jockey Cian Quirke | trainer L Young (14d 0/2) | headgear h | last run 10 days | form 80 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 2.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 15 Oct Curragh (IRE) Flat 7f Soft 20/20; 19 Nov Thurles (IRE) Hurdle 16f Good 8/12 fig 91; 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 13/18
    DATA against: Last-run finishing speed -4.9% vs that field (faded); Poor recent finishing positions
- The Poitin Maker (hrs_17395572978) | 7yo G | 166lb | OR - | draw 0 | jockey Niall Moore(5) | trainer Donncha Duggan (14d 1/5) | headgear - | last run 5 days | form UPP/0 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 2.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 10/18
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Bridgie Browne (hrs_63171724) | 6yo M | 159lb | OR - | draw 0 | jockey John Shinnick | trainer W J Martin (14d 0/1) | headgear - | last run 156 days | form 8-0P | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 1.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Apr Clonmel NH Flat 19.5f Soft 8/9; 16 May Wexford NH Flat 16f Good To Yielding 11/14; 3 Jul Wexford Hurdle 24.5f Good PU/11
    DATA against: Poor recent finishing positions; Returns from a 156-day break; Pulled up in 1 of its last 1 jumps runs
- Saint Herblaine (hrs_17394421506) | 4yo F | 159lb | OR - | draw 0 | jockey Jordan Canavan(7) | trainer J P Flavin (14d 1/5) | headgear - | last run 12 days | form 0 | MARKET 0.2% | 09:00 median 201.00 | Matchbook 1000.00
    DATA: model 1.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 24 Nov Tramore (IRE) NH Flat 16f Soft To Heavy 11/12
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on

## 1:25 Cork | race_id rac_32306776918 | Joe Buckley Construction Stayers Novice Hurdle (Grade 3)
Hurdle | Class 1 | 3m80y | going Yielding To Soft | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (Captains Speech, Casey West). A fair, even gallop is most likely.
- Theflyingking (hrs_41052116) | 6yo G | 154lb | OR 129 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/73) | headgear t | last run 14 days | form F2-521 | MARKET 33.2% | 09:00 median 2.50 | Matchbook 2.92
    DATA: model 17.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 4 May Down Royal Hurdle 17.4f Good 5/19; 1 Nov Cork (IRE) Hurdle 24.5f Good To Yielding 2/6 fig 121; 22 Nov Punchestown (IRE) Hurdle 22f Good To Yielding 1/15 fig 115
    DATA for: Best recent form figure 121, 11 lb above field average; Official rating 129, 8 lb above field average; Good recent finishing positions
- Captains Speech (hrs_39699058) | 6yo G | 154lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 3/38) | headgear - | last run 240 days | form 1/22- | MARKET 17.4% | 09:00 median 5.00 | Matchbook 5.40
    DATA: model 13.3% | style Leader (led 38% of runs) | runs in data 2 | last 3: 19 Mar Cork Hurdle 20f Yielding 2/21; 10 Apr Wexford Hurdle 20f Good To Yielding 2/12
    DATA for: Last-run finishing speed +7.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 240-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Emerald Enigma (hrs_61750262) | 6yo M | 147lb | OR 117 | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 16/46) | headgear - | last run 50 days | form 1-1313 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 6.20
    DATA: model 19.3% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 3 Aug Cork Hurdle 17f Good 3/18; 19 Sep Navan Hurdle 21f Good 1/15; 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 3/6 fig 116
    DATA for: Best recent form figure 116, 6 lb above field average; Trainer 35% wins (16/46), last 14 days; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- Minella Emperor (hrs_41190226) | 7yo G | 157lb | OR 126 | draw 0 | jockey Donagh Meyler | trainer Emmet Mullins (14d 1/7) | headgear - | last run 17 days | form 0P-1P1 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 5.90
    DATA: model 14.1% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 11 Oct Cork Hurdle 24.2f Good 1/3; 1 Nov Cork (IRE) Hurdle 24.5f Good To Yielding PU/6; 19 Nov Thurles (IRE) Hurdle 22.5f Good 1/4 fig 112
    DATA for: Official rating 126, 5 lb above field average; Last-run finishing speed +4.4% vs that field (finished strongly); Has won at this trip or further
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 2 of its last 5 jumps runs
- Brady Hartsfield (hrs_61684525) | 4yo G | 153lb | OR - | draw 0 | jockey Alex Harvey | trainer John McConnell (14d 0/19) | headgear - | last run 15 days | form 226-22 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 16.50
    DATA: model 7.8% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 18 Apr Ayr NH Flat 16f Heavy 6/9; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 2/12 fig 107; 21 Nov Punchestown (IRE) Hurdle 19.5f Good To Yielding 2/22 fig 116
    DATA for: Best recent form figure 116, 6 lb above field average; Last-run finishing speed +6.5% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 19 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 2 runs
- Jury Time (hrs_51124087) | 5yo M | 147lb | OR - | draw 0 | jockey Phillip Enright | trainer S Curling (14d 0/1) | headgear - | last run 17 days | form 323-51 | MARKET 5.7% | 09:00 median 15.00 | Matchbook 17.00
    DATA: model 7.1% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 12 Mar Limerick NH Flat 16.9f Heavy 3/7; 26 Oct Galway (IRE) Hurdle 16.5f Soft To Heavy 5/10; 19 Nov Thurles (IRE) Hurdle 22.5f Good 1/14 fig 100
    DATA for: Last-run finishing speed +5.3% vs that field (finished strongly); Good recent finishing positions
    DATA against: Best recent form figure 100, 10 lb below field average
- Zambezi Moon (hrs_51341815) | 6yo G | 154lb | OR 111 | draw 0 | jockey J. J. Slevin | trainer David Richard Barry (14d 0/0) | headgear - | last run 24 days | form 1-5621 | MARKET 3.7% | 09:00 median 21.00 | Matchbook 29.00
    DATA: model 11.5% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 25 May Ballinrobe Hurdle 22.5f Good 6/15; 25 Sep Listowel Hurdle 18.6f Good To Yielding 2/15; 12 Nov Thurles (IRE) Hurdle 23f Good 1/7 fig 108
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Official rating 111, 10 lb below field average
- Master Locksley (hrs_17393182422) | 5yo G | 154lb | OR - | draw 0 | jockey Ben Harvey | trainer W. Harvey (14d 0/3) | headgear - | last run 37 days | form 243 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 75.00
    DATA: model 4.5% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 2 Oct Gowran Park Hurdle 20.2f Good 4/17; 30 Oct Down Royal (IRE) Hurdle 22.5f Yielding 3/9 fig 100
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly)
    DATA against: Best recent form figure 100, 10 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Casey West (hrs_23281202) | 10yo G | 154lb | OR - | draw 0 | jockey Tiernan Power Roche | trainer P. J. Rothwell (14d 1/30) | headgear - | last run 269 days | form 256P3- | MARKET 0.4% | 09:00 median 151.00 | Matchbook 600.00
    DATA: model 4.5% | style Leader (led 29% of runs) | runs in data 3 | last 3: 8 Feb Navan Chase 24f Heavy 6/17; 14 Feb Gowran Park Chase 19.3f Heavy PU/9; 12 Mar Limerick Chase 22.8f Heavy 3/6
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Returns from a 269-day break; Pulled up in 1 of its last 3 jumps runs; First run over hurdles in our data; Aged 10, older than most of this field

## 1:55 Cork | race_id rac_32306778855 | Coolmore N.H. Sires Luxembourg Irish EBF Mares Novice Steeplechase (Grade 2)
Chase | Class 1 | 2m200y | going Yielding To Soft | Turf | 6 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (La Note Verte, Sixandahalf, Torpille Dagrostis). A contested lead should set things up for horses coming from behind.
- Zanoosh (hrs_40553877) | 6yo M | 153lb | OR - | draw 0 | jockey Brian Hayes | trainer C A Murphy (14d 0/5) | headgear t | last run 14 days | form 1112-2 | MARKET 42.4% | 09:00 median 2.10 | Matchbook 2.30
    DATA: model 16.9% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 1/11; 29 Apr Punchestown Hurdle 23.9f Yielding 2/14; 22 Nov Punchestown (IRE) Chase 16f Good To Yielding 2/6 fig 136
    DATA for: Best recent form figure 136, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
- La Note Verte (hrs_39996684) | 6yo M | 156lb | OR 141 | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 16/46) | headgear - | last run 45 days | form -33111 | MARKET 25.3% | 09:00 median 3.50 | Matchbook 3.90
    DATA: model 46.3% | style Prominent (led 43% of runs) | runs in data 5 | last 3: 16 Aug Tramore Chase 22f Good To Yielding 1/7; 23 Sep Listowel Chase 19f Good 1/6; 22 Oct Clonmel (IRE) Chase 18.5f Good 1/5 fig 125
    DATA for: Trainer 35% wins (16/46), last 14 days; Last-run finishing speed +4.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Sixandahalf (hrs_40095615) | 6yo M | 153lb | OR - | draw 0 | jockey Conor Stone-Walsh | trainer Gavin Cromwell (14d 4/42) | headgear - | last run 29 days | form 240-21 | MARKET 11.4% | 09:00 median 7.50 | Matchbook 9.00
    DATA: model 13.1% | style Leader (led 57% of runs) | runs in data 3 | last 3: 13 Mar Cheltenham Hurdle 16.8f Good To Soft 17/23; 30 Sep Sligo Chase 17.7f Good 2/2; 7 Nov Gowran Park (IRE) Chase 16f Good 1/4 fig 129
    DATA for: Best recent form figure 129, 5 lb above field average; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Amen Kate (hrs_45445295) | 6yo M | 153lb | OR - | draw 0 | jockey Daniel King | trainer Thomas Cooper (14d 0/4) | headgear - | last run 49 days | form R10P-1 | MARKET 9.6% | 09:00 median 9.50 | Matchbook 10.00
    DATA: model 6.2% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 12 Mar Cheltenham Hurdle 16.8f Good 15/22; 5 Apr Fairyhouse Hurdle 20f Yielding To Soft PU/11; 18 Oct Limerick (IRE) Chase 19.5f Good To Yielding 1/4 fig 117
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 117, 7 lb below field average; Pulled up in 1 of its last 3 jumps runs
- Quart D'Espoir (hrs_63389424) | 4yo F | 147lb | OR - | draw 0 | jockey Jordan Gainford | trainer Henry de Bromhead (14d 3/38) | headgear ht (1st time) | last run 88 days | form 11-71 | MARKET 7.5% | 09:00 median 12.00 | Matchbook 13.50
    DATA: model 8.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Torpille Dagrostis (hrs_46233621) | 6yo M | 153lb | OR - | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/73) | headgear p | last run 27 days | form 2216-2 | MARKET 3.9% | 09:00 median 23.00 | Matchbook 26.00
    DATA: model 8.9% | style Prominent (led 43% of runs) | runs in data 5 | last 3: 3 Mar Leopardstown Hurdle 20.8f Soft 1/8; 15 Apr Haydock Hurdle 21.2f Good 6/8; 9 Nov Punchestown (IRE) Chase 16.5f Good To Yielding 2/7 fig 114
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 114, 10 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs

## 2:30 Cork | race_id rac_32306780792 | BAR 1 Betting Hilly Way Steeplechase (Grade 2)
Chase | Class 1 | 2m200y | going Yielding To Soft | Turf | 6 runners | rating band - | age 5yo+
DATA pace: Even - Two likely leaders (Kargese, Dinoblue). A fair, even gallop is most likely.
- Kargese (hrs_34733055) | 6yo M | 161lb | OR 154 | draw 0 | jockey Paul Townend | trainer W. P. Mullins (14d 16/46) | headgear h | last run 271 days | form /2121- | MARKET 31.2% | 09:00 median 2.88 | Matchbook 3.10
    comment: Kargese arrives with a win last time out, a second two starts back and another win three starts back, and she has run over today's trip and going before, while the yard is in cracking form. The one concern is a 271-day absence, which makes fitness the main risk under 161 lb.
    DATA: model 13.6% | style Leader (led 72% of runs) | runs in data 2 | last 3: 2 Feb Leopardstown Chase 17f Heavy 2/3; 10 Mar Cheltenham Chase 15.9f Good To Soft 1/6
    DATA for: Official rating 154, 8 lb above field average; Trainer 35% wins (16/46), last 14 days; Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 271-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Dinoblue (hrs_28191121) | 9yo M | 157lb | OR 159 | draw 0 | jockey Mark Walsh | trainer W. P. Mullins (14d 16/46) | headgear t | last run 219 days | form 21111- | MARKET 27.6% | 09:00 median 3.25 | Matchbook 3.50
    comment: Dinoblue arrives with four wins in her last five starts, including a victory last time out, and has run over today's trip and going before, while the yard is in cracking form. The one concern is a 219-day layoff, plus 157 lb to carry.
    DATA: model 28.9% | style Leader (led 43% of runs) | runs in data 4 | last 3: 7 Feb Naas Chase 16f Soft To Heavy 1/4; 13 Mar Cheltenham Chase 20.6f Good To Soft 1/8; 1 May Punchestown Chase 20.2f Yielding 1/5
    DATA for: Official rating 159, 13 lb above field average; Trainer 35% wins (16/46), last 14 days; Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 219-day break
- Found A Fifty (hrs_27794151) | 9yo G | 164lb | OR 160 | draw 0 | jockey Jack Kennedy | trainer Gordon Elliott (14d 8/73) | headgear - | last run 22 days | form 34P3-1 | MARKET 21.4% | 09:00 median 4.00 | Matchbook 4.70
    comment: Found A Fifty arrives in winning form, having scored last time out and finished third two starts back, with just 22 days since that run.
    DATA: model 20.1% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 11 Mar Cheltenham Chase 15.9f Good PU/10; 6 Apr Fairyhouse Chase 19.8f Yielding To Soft 3/6; 14 Nov Navan (IRE) Chase 16f Yielding 1/6 fig 158
    DATA for: Best recent form figure 158, 23 lb above field average; Official rating 160, 14 lb above field average
    DATA against: Race comments mention jumping mistakes in 3 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Salvator Mundi (hrs_35150724) | 6yo G | 168lb | OR 157 | draw 0 | jockey Danny Mullins | trainer W. P. Mullins (14d 16/46) | headgear t | last run 220 days | form 26121- | MARKET 14.6% | 09:00 median 6.50 | Matchbook 6.40
    comment: Won last time out and three starts back, with a second in between, but a 220-day layoff is a worry and he carries 168 lb off 157.
    DATA: model 23.5% | style Held up (led 8% of runs) | runs in data 3 | last 3: 5 Feb Thurles Chase 18f Soft 1/10; 11 Apr Aintree Chase 15.8f Good To Soft 2/8; 30 Apr Punchestown Chase 16.3f Yielding 1/5
    DATA for: Official rating 157, 11 lb above field average; Trainer 35% wins (16/46), last 14 days; Last-run finishing speed +5.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 220-day break
- Touch Me Not (hrs_34557796) | 7yo G | 158lb | OR 152 | draw 0 | jockey Danny Gilligan | trainer Gordon Elliott (14d 8/73) | headgear - | last run 22 days | form 3200-2 | MARKET 4.9% | 09:00 median 19.00 | Matchbook 20.00
    comment: Touch Me Not comes here in decent order, second last time out just 22 days ago, and has also been second and third in his last five starts, while he has run over today's trip and on this going. The risk is that he is yet to win in that spell and carries 158 lb.
    DATA: model 8.4% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 11 Mar Cheltenham Chase 15.9f Good 14/20; 28 Apr Punchestown Hurdle 16.6f Yielding 20/21; 14 Nov Navan (IRE) Chase 16f Yielding 2/6 fig 151
    DATA for: Best recent form figure 151, 16 lb above field average; Official rating 152, 6 lb above field average
- Aleish Lass (hrs_34457010) | 7yo M | 151lb | OR 93 | draw 0 | jockey Mike O'Connor | trainer Michael Winters (14d 0/2) | headgear tp (1st time) | last run 5 days | form 5P-020 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 1000.00
    comment: Winless in her last five and unplaced last time, Aleish Lass is hard to fancy, though a second two starts back and previous experience of today's trip and going help.
    DATA: model 5.5% | style Held up (led 3% of runs) | runs in data 5 | last 3: 5 Nov Clonmel (IRE) Chase 17f Good To Yielding 12/15; 17 Nov Limerick (IRE) Hurdle 16f Heavy 2/9 fig 96; 1 Dec Clonmel (IRE) Hurdle 19.5f Yielding To Soft 10/15 fig 86
    DATA for: First-time headgear
    DATA against: Best recent form figure 96, 39 lb below field average; Official rating 93, 53 lb below field average; Pulled up in 1 of its last 5 jumps runs

## 3:08 Cork | race_id rac_32306782729 | BAR 1 Betting Handicap Hurdle
Hurdle |  | 2m4f | going Yielding To Soft | Turf | 27 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Mi Lucky Cailin, Sock It To Me). A fair, even gallop is most likely.
- Harty Cup (hrs_50667218) | 5yo G | 155lb | OR 99 | draw 0 | jockey Mark Walsh | trainer Robert Tyner (14d 0/2) | headgear - | last run 42 days | form 9413-P | MARKET 13.7% | 09:00 median 4.50 | Matchbook 6.40 | CHECK (skip line 4.27)
    comment: Harty Cup was pulled up last time out and has only a ninth and a fourth before one win in his last five, so he is hard to fancy off 155 lb after 42 days off. In his favour, he has won three starts back, was third two starts back and has run on today's going before.
    DATA: model 5.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 26 Feb Clonmel Hurdle 16.3f Heavy 1/9; 17 Mar Wexford Hurdle 16f Soft 3/10; 25 Oct Galway (IRE) Chase 18f Soft To Heavy PU/13
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Mystic Malina (hrs_41052340) | 7yo M | 166lb | OR 110 | draw 0 | jockey Phillip Enright | trainer Daniel G Murphy (14d 0/0) | headgear - | last run 205 days | form 1P17-2 | MARKET 9.7% | 09:00 median 6.00 | Matchbook 9.20
    DATA: model 7.7% | style Held up (led 3% of runs) | runs in data 4 | last 3: 19 Mar Cork Hurdle 24.2f Yielding 1/10; 4 Apr Fairyhouse Hurdle 23.8f Yielding To Soft 7/20; 15 May Kilbeggan Hurdle 24.2f Good 2/8
    DATA for: Official rating 110, 7 lb above field average; Last-run finishing speed +4.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Returns from a 205-day break; Pulled up in 1 of its last 4 jumps runs
- Allo Al Khawaneej (hrs_28014084) | 6yo G | 162lb | OR 106 | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/9) | headgear v | last run 17 days | form 403254 | MARKET 6.9% | 09:00 median 8.50 | Matchbook 12.50
    comment: The risk is 162 lb off an official mark of 106, and he is yet to win in his last six.
    DATA: model 6.6% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 1 Oct Clonmel Hurdle 19.7f Good 2/13; 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 5/9 fig 106; 19 Nov Thurles (IRE) Hurdle 20f Good 4/13 fig 104
    DATA for: Best recent form figure 106, 9 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs
- Airds Moss (hrs_52236387) | 5yo G | 165lb | OR 109 | draw 0 | jockey Cian Quirke | trainer David Harry Kelly (14d 1/6) | headgear - | last run 21 days | form -14456 | MARKET 6.8% | 09:00 median 10.00 | Matchbook 12.00
    comment: The risk is that 165 lb is a big burden and his recent finishes have slipped.
    DATA: model 7.0% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 19 Sep Navan Hurdle 21f Good 4/15; 5 Oct Fairyhouse Hurdle 20f Good 5/10; 15 Nov Cheltenham Hurdle 16.5f Good 6/11
    DATA for: Official rating 109, 6 lb above field average
    DATA against: Carries 6 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs
- Macshadow Des Crai (hrs_58132907) | 4yo G | 164lb | OR 108 | draw 0 | jockey Keith Donoghue | trainer Ian Patrick Donoghue (14d 0/9) | headgear tp (1st time) | last run 22 days | form 527-35 | MARKET 6.7% | 09:00 median 9.00 | Matchbook 13.00
    comment: Winless in his last five, Macshadow Des Crai has still been consistent, finishing fifth last time out, a third two starts back, and a second four starts back, and he has run over today's trip and going.
    DATA: model 4.4% | style Held up (led 5% of runs) | runs in data 5 | last 3: 29 Mar Ascot Hurdle 15.7f Good 7/10; 29 Jul Galway Hurdle 22f Good 3/19; 14 Nov Navan (IRE) Hurdle 20f Good To Yielding 5/12 fig 106
    DATA for: Best recent form figure 106, 9 lb above field average; First-time headgear
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Whispering Willow (hrs_51341759) | 5yo M | 152lb | OR 96 | draw 0 | jockey Eoin Staples(5) | trainer Gavin Cromwell (14d 4/42) | headgear t | last run 24 days | form 602284 | MARKET 5.1% | 09:00 median 12.00 | Matchbook 17.50
    comment: Winless in her last six, Whispering Willow was a fourth last time out and has been beaten into eighth since a pair of seconds, so she is hard to fancy carrying 152 lb off 96.
    DATA: model 5.6% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 18 Sep Downpatrick Chase 17.8f Good 2/12; 5 Oct Fairyhouse Hurdle 16f Good 8/16; 12 Nov Thurles (IRE) Chase 18f Good 4/10 fig 90
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 90, 7 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 96, 7 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Low Style (hrs_26849137) | 9yo G | 153lb | OR 97 | draw 0 | jockey Sean Flanagan | trainer Barry Connell (14d 0/1) | headgear b | last run 194 days | form 349-37 | MARKET 5.0% | 09:00 median 12.00 | Matchbook 17.00
    comment: Winless in his last five, Low Style has twice finished third, though he was only seventh last time out and returns after a 194-day absence.
    DATA: model 5.6% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 5 Mar Thurles Hurdle 22.9f Soft 9/13; 13 May Punchestown Hurdle 16f Good To Yielding 3/19; 26 May Ballinrobe Hurdle 22.1f Good 7/15
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 97, 6 lb below field average; Last-run finishing speed -3.2% vs that field (faded); Returns from a 194-day break
- Bop Wont Stop (hrs_46697182) | 6yo G | 159lb | OR 103 | draw 0 | jockey I. J. Power | trainer Rodger Sweeney (14d 0/0) | headgear t (1st time) | last run 65 days | form 06/490 | MARKET 4.9% | 09:00 median 13.00 | Matchbook 17.50
    comment: Winless in his last five, Bop Wont Stop was unplaced last time out after a ninth two starts back, though a fourth three starts back shows he can be competitive, and he has run over today's trip and going.
    DATA: model 2.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 10 May Cork Hurdle 19.2f Good 4/15; 30 May Listowel Hurdle 20.4f Yielding 9/13; 2 Oct Gowran Park Hurdle 20.2f Good 10/14
    DATA for: First-time headgear
- Galavanting George (hrs_54304495) | 5yo G | 160lb | OR 104 | draw 0 | jockey Eoghan Finegan(5) | trainer Gavin Cromwell (14d 4/42) | headgear - | last run 35 days | form 32F-FP | MARKET 4.1% | 09:00 median 15.00 | Matchbook 21.00
    comment: Galavanting George has been pulled up last time out after two falls in his previous two runs, though a second and a third four and five starts back show some ability.
    DATA: model 3.4% | style Held up (led 3% of runs) | runs in data 5 | last 3: 18 Apr Bellewstown Hurdle 17.1f Yielding F/12; 10 May Cork Hurdle 19.2f Good F/15; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding PU/14
    DATA against: Poor recent finishing positions; Fell or unseated in 2 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Crowsatedappletart (hrs_27565923) | 9yo G | 162lb | OR 106 | draw 0 | jockey Mike O'Connor | trainer Michael Winters (14d 0/2) | headgear tp | last run 17 days | form 65P627 | MARKET 3.8% | 09:00 median 15.00 | Matchbook 25.00
    DATA: model 5.2% | style Held up (led 4% of runs) | runs in data 8 | last 3: 18 Oct Limerick (IRE) Hurdle 19.5f Good To Yielding 6/14 fig 91; 25 Oct Wexford (IRE) Hurdle 17f Soft 2/13 fig 107; 19 Nov Thurles (IRE) Hurdle 20f Good 7/13 fig 105
    DATA for: Best recent form figure 107, 10 lb above field average
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Jerk (hrs_35025522) | 7yo G | 163lb | OR 107 | draw 0 | jockey Patrick M O'Brien(5) | trainer William Durkan (14d 0/2) | headgear v (1st time) | last run 288 days | form 5/F9P- | MARKET 3.4% | 09:00 median 15.00 | Matchbook 32.00
    comment: Jerk is yet to win in his last four starts, having been pulled up last time and fallen three starts back, and he returns after 288 days off.
    DATA: model 2.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Feb Fairyhouse Chase 23.8f Heavy PU/13
    DATA for: First-time headgear
    DATA against: Returns from a 288-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pulled up in 1 of its last 1 jumps runs
- Happy Dreams (hrs_27251630) | 9yo G | 166lb | OR 110 | draw 0 | jockey Sean O'Keeffe | trainer Michael J McDonagh (14d 0/4) | headgear - | last run 273 days | form 21660- | MARKET 3.0% | 09:00 median 21.00 | Matchbook 29.00
    comment: The risk is a 273-day absence, with his last two runs both a sixth and an unplaced finish last time.
    DATA: model 3.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 11 Jan Punchestown Hurdle 20.8f Soft To Heavy 6/15; 14 Feb Gowran Park Chase 19.3f Heavy 6/9; 8 Mar Naas Hurdle 19f Soft To Heavy 14/17
    DATA for: Official rating 110, 7 lb above field average
    DATA against: Last-run finishing speed -4.8% vs that field (faded); Poor recent finishing positions; Carries 7 lb more than average; Returns from a 273-day break
- Largy Spirit (hrs_40352403) | 7yo G | 159lb | OR 103 | draw 0 | jockey Erin Dunseath(7) | trainer Noel C. Kelly (14d 0/5) | headgear - | last run 320 days | form 62/75- | MARKET 2.5% | 09:00 median 21.00 | Matchbook 44.00
    comment: Largy Spirit is hard to fancy after a 320-day absence, with a fifth last time out and a seventh before it, and he is winless in his last four starts. He has run over today's trip and going and was second three starts back, but 159 lb is a big burden.
    DATA: model 2.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Jan Down Royal Hurdle 17.1f Soft 5/20
    DATA for: Last-run finishing speed +6.1% vs that field (finished strongly)
    DATA against: Returns from a 320-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Old Saxony (hrs_40859553) | 5yo G | 158lb | OR 102 | draw 0 | jockey Conor Stone-Walsh | trainer Paul Nolan (14d 0/15) | headgear t (1st time) | last run 32 days | form 079-47 | MARKET 2.4% | 09:00 median 23.00 | Matchbook 50.00
    comment: Winless in his last five, Old Saxony was seventh last time out, and a fourth two starts back is the best of a modest recent run.
    DATA: model 3.2% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 5 Apr Fairyhouse Hurdle 16.5f Yielding To Soft 9/25; 27 May Wexford Hurdle 20f Good To Yielding 4/11; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 7/8 fig 88
    DATA for: First-time headgear
    DATA against: Best recent form figure 88, 9 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Trainer 0 wins from 15 runs, last 14 days; Last-run finishing speed -3.4% vs that field (faded)
- Sock It To Me (hrs_57071770) | 5yo G | 147lb | OR 91 | draw 0 | jockey  | trainer P. J. Rothwell (14d 1/30) | headgear p (1st time) | last run 269 days | form 0502P- | MARKET 2.3% | 09:00 median 23.00 | Matchbook 55.00
    comment: Hard to fancy: Sock It To Me was pulled up last time out and returns after 269 days off, while his trainer is 1 from 30 lately and he carries 147 lb. On the plus side, he was second two starts back and has run over today's trip and going.
    DATA: model 3.7% | style Prominent (led 54% of runs) | runs in data 3 | last 3: 12 Jan Punchestown Hurdle 22f Soft To Heavy 12/16; 21 Feb Fairyhouse Hurdle 20.2f Heavy 2/16; 12 Mar Limerick Hurdle 22.8f Heavy PU/15
    DATA for: Carries 12 lb less than average; First-time headgear
    DATA against: Official rating 91, 12 lb below field average; Returns from a 269-day break; Pulled up in 1 of its last 3 jumps runs
- I'll Be Handy (hrs_45007431) | 4yo G | 166lb | OR 110 | draw 0 | jockey James Smith(3) | trainer Matthew J Smith (14d 0/0) | headgear - | last run 130 days | form 224-8P | MARKET 2.3% | 09:00 median 26.00 | Matchbook 40.00
    comment: I'll Be Handy showed enough earlier with a second five and four starts back, but he was pulled up last time and returns after 130 days off. He has run on today's going, though he's winless in his last five and carries 166 lb off 110.
    DATA: model 2.6% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 22 May Downpatrick Hurdle 18.8f Good To Yielding 8/10; 29 Jul Galway Hurdle 22f Good PU/19
    DATA for: Official rating 110, 7 lb above field average
    DATA against: Carries 7 lb more than average; Returns from a 130-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs; Pulled up in 1 of its last 2 jumps runs
- Mi Lucky Cailin (hrs_32401999) | 8yo M | 162lb | OR 106 | draw 0 | jockey Caragh Monaghan(7) | trainer William J McLernon (14d 0/0) | headgear - | last run 221 days | form 214P0- | MARKET 2.3% | 09:00 median 26.00 | Matchbook 38.00
    comment: Mi Lucky Cailin won four starts back and was a fourth three starts back, but she was pulled up two runs ago, unplaced last time and now returns after 221 days off.
    DATA: model 3.0% | style Leader (led 63% of runs) | runs in data 6 | last 3: 8 Feb Navan Hurdle 20f Heavy 4/7; 5 Apr Fairyhouse Hurdle 20f Yielding To Soft PU/20; 29 Apr Punchestown Hurdle 19.3f Yielding 10/24
    DATA for: Has won at this trip or further
    DATA against: Returns from a 221-day break; Pulled up in 1 of its last 5 jumps runs
- Ivybrook (hrs_38002398) | 8yo G | 162lb | OR 106 | draw 0 | jockey P J O'Hanlon | trainer Dermot A McLoughlin (14d 0/8) | headgear - | last run 145 days | form 6/50-0 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 40.00
    comment: Ivybrook has been winless in his last four, with a sixth and a fifth followed by two unplaced runs, and he returns after 145 days off.
    DATA: model 1.7% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 14 Jul Downpatrick Hurdle 21.8f Good 13/13
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -12.1% vs that field (faded); Returns from a 145-day break; Lightly raced: 1 run in our data, so the model has little to go on
- River Vale (hrs_28930930) | 10yo G | 161lb | OR 105 | draw 0 | jockey Kevin A Murphy(7) | trainer Michael Winters (14d 0/2) | headgear - | last run 14 days | form F41-P7 | MARKET 2.0% | 09:00 median 29.00 | Matchbook 50.00
    comment: River Vale returns just 14 days after a seventh last time out, with a win three starts back the highlight of a patchy recent book that also includes a pulled up and a fall.
    DATA: model 3.9% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 6 Apr Cork Chase 17.2f Good To Yielding 1/6; 25 Oct Wexford (IRE) Hurdle 17f Soft PU/13; 22 Nov Cork (IRE) Hurdle 17f Soft 7/13
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs; Aged 10, older than most of this field
- Maciver (hrs_24569188) | 9yo G | 148lb | OR 92 | draw 0 | jockey  | trainer A M O'Grady (14d 0/1) | headgear p | last run 19 days | form P250-P | MARKET 1.8% | 09:00 median 34.00 | Matchbook 55.00
    comment: Maciver is hard to fancy, pulled up last time out and again five starts back, and yet to win in his last five, though a second four starts back shows some ability.
    DATA: model 3.2% | style Prominent (led 4% of runs) | runs in data 4 | last 3: 19 Mar Cork Hurdle 24.2f Yielding 5/11; 19 Apr Tramore Hurdle 20.5f Yielding 10/16; 17 Nov Limerick (IRE) Hurdle 16f Heavy PU/9
    DATA for: Carries 11 lb less than average
    DATA against: Official rating 92, 11 lb below field average; Pulled up in 1 of its last 4 jumps runs
- Buddy Holly (hrs_52267369) | 5yo G | 163lb | OR 107 | draw 0 | jockey Gearoid Brouder(5) | trainer E McNamara (14d 0/2) | headgear - | last run 35 days | form 356-8P | MARKET 1.7% | 09:00 median 41.00 | Matchbook 55.00
    comment: Buddy Holly was pulled up last time out and has been without a win in his last five starts, with a third five starts back his best recent effort, though he has run over today's trip and going.
    DATA: model 2.7% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 27 Feb Newbury Hurdle 20.5f Good To Soft 6/6; 25 Sep Listowel Hurdle 18.6f Good To Yielding 8/14; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding PU/14
    DATA against: Poor recent finishing positions; Race comments mention jumping mistakes in 2 of its last 4 runs; Pulled up in 1 of its last 4 jumps runs
- Ellaat (hrs_16449188) | 10yo G | 163lb | OR 107 | draw 0 | jockey G B Noonan | trainer Ian O'Connor (14d 0/0) | headgear - | last run 179 days | form 3/74-2 | MARKET 1.6% | 09:00 median 34.00 | Matchbook 65.00
    comment: Ellaat was second last time out and has run over today's trip and going, but he's yet to win in his last four starts and returns after 179 days off.
    DATA: model 3.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 25 Apr Limerick Flat 11.9f Yielding 16/16; 26 May Ballinrobe Hurdle 22.1f Good 2/15; 10 Jun Limerick Flat 17f Yielding 7/14
    DATA against: Returns from a 179-day break; Aged 10, older than most of this field
- Courtmac Gesture (hrs_51155979) | 5yo M | 158lb | OR 102 | draw 0 | jockey Daniel King | trainer Colin Motherway (14d 0/2) | headgear - | last run 66 days | form 6430-9 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 60.00
    comment: Winless in her last five and beaten into ninth last time, Courtmac Gesture returns after 66 days off and carries 158 lb, which makes her hard to fancy. In her favour, she has run over today's trip and going before, and was third three starts back.
    DATA: model 2.8% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 3 Mar Leopardstown Hurdle 20.8f Soft 3/8; 5 Apr Cork Hurdle 19f Yielding 13/14; 1 Oct Clonmel Hurdle 19.7f Good 9/11
- Man Down (hrs_17391270603) | 5yo G | 148lb | OR 92 | draw 0 | jockey  | trainer Donncha Duggan (14d 1/5) | headgear - | last run 12 days | form 0679U9 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 65.00
    comment: Man Down is winless in his last six, with a ninth last time out, an unseated two starts back and a ninth three runs ago, so he is hard to fancy off 148 lb.
    DATA: model 2.0% | style Held up (led 3% of runs) | runs in data 6 | last 3: 17 Oct Limerick (IRE) Hurdle 19f Good To Yielding 9/18 fig 84; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding UR/14; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 9/15
    DATA for: Trainer 20% wins (1/5), last 14 days; Carries 11 lb less than average
    DATA against: Best recent form figure 84, 13 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 92, 11 lb below field average; Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs
- Joya Del Mar (hrs_35025536) | 8yo M | 160lb | OR 104 | draw 0 | jockey Alix Balfe(7) | trainer Dermot A McLoughlin (14d 0/8) | headgear - | last run 62 days | form 6135P0 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 120.00
    comment: Joya Del Mar has been out of sorts lately, unplaced last time and pulled up the start before, after a win five starts back, and she returns from 62 days off under 160 lb.
    DATA: model 2.5% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 9 Aug Downpatrick Hurdle 21.8f Good 5/10; 11 Sep Ballinrobe Chase 23.3f Good To Yielding PU/9; 5 Oct Fairyhouse Hurdle 24f Good 12/13
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -5.8% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Duleek Street (hrs_26116755) | 8yo G | 159lb | OR 103 | draw 0 | jockey Dylan Kidd(7) | trainer John McConnell (14d 0/19) | headgear tp | last run 23 days | form 514/6- | MARKET 0.9% | 09:00 median 67.00 | Matchbook 120.00
    comment: Duleek Street was a sixth last time out after a fourth two starts back, though he did win three starts back and has run on today's going before.
    DATA: model 1.7% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 12 Oct Roscommon Flat 12.2f Soft 12/16; 13 Nov Dundalk (AW) (IRE) Flat 12f Standard 13/14 fig 23
    DATA against: Trainer 0 wins from 19 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Custers Mistake (hrs_18780965) | 9yo G | 163lb | OR 107 | draw 0 | jockey Harry Sexton(7) | trainer Peter McCreery (14d 0/0) | headgear - | last run 58 days | form 821-PP | MARKET 0.7% | 09:00 median 81.00 | Matchbook 200.00
    comment: Custers Mistake has been pulled up in his last two starts, which tempers a winning effort three starts back and a second four starts back, and he returns after 58 days off.
    DATA: model 1.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 11 Sep Ballinrobe Chase 17.2f Good To Yielding PU/16; 9 Oct Downpatrick Chase 23.7f Good PU/14
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 2 of its last 2 jumps runs; First run over hurdles in our data

## 3:38 Cork | race_id rac_32306784666 | BAR 1 Betting Novice Handicap Hurdle
Hurdle |  | 2m4f | going Yielding To Soft | Turf | 27 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- El Arco (hrs_50965600) | 5yo G | 143lb | OR 75 | draw 0 | jockey Josh Williamson(3) | trainer Gordon Elliott (14d 8/73) | headgear tb | last run 33 days | form 5-0803 | MARKET 6.4% | 09:00 median 9.00 | Matchbook 13.50
    comment: El Arco was third last time out, but he is winless in his last five and was unplaced or beaten in the other four, which makes him hard to fancy. A 33-day break and 143 lb off a mark of 75 don't help, though he has run over today's trip.
    DATA: model 3.7% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 7 Sep Galway Hurdle 22.4f Yielding 8/19; 1 Oct Clonmel Hurdle 22.8f Good 11/15; 3 Nov Fairyhouse (IRE) Hurdle 20f Good To Yielding 3/15 fig 75
    DATA for: Last-run finishing speed +4.3% vs that field (finished strongly); Carries 13 lb less than average
    DATA against: Best recent form figure 75, 13 lb below field average; Official rating 75, 13 lb below field average
- Howyasox (hrs_52710462) | 6yo M | 160lb | OR 92 | draw 0 | jockey Mr S P Queally(7) | trainer John Queally (14d 0/1) | headgear - | last run 12 days | form -76F54 | MARKET 6.3% | 09:00 median 10.00 | Matchbook 14.00
    comment: The main risk is that she is winless in her last five, with a fifth and a fall in that spell.
    DATA: model 2.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 10 Jul Cork Hurdle 24f Good F/11; 1 Oct Clonmel Hurdle 19.7f Good 5/11; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 4/10 fig 102
    DATA for: Best recent form figure 102, 14 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped)
    DATA against: Fell or unseated in 1 of its last 4 jumps runs
- Lucky Valley (hrs_51341773) | 6yo M | 168lb | OR 100 | draw 0 | jockey Alan O'Sullivan(5) | trainer Michael Barry (14d 0/1) | headgear - | last run 12 days | form 25-532 | MARKET 6.1% | 09:00 median 7.50 | Matchbook 19.00
    comment: Lucky Valley arrives fit after a second last time out just 12 days ago, with a third two starts back, though she is yet to win in her last five and carries a hefty 168 lb.
    DATA: model 4.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 18 Oct Limerick (IRE) Hurdle 16.5f Good To Yielding 5/7 fig 84; 4 Nov Wexford (IRE) Hurdle 16.5f Yielding 3/14 fig 91; 24 Nov Tramore (IRE) Hurdle 21f Soft To Heavy 2/10 fig 100
    DATA for: Best recent form figure 100, 12 lb above field average; Official rating 100, 12 lb above field average; Good recent finishing positions
    DATA against: Carries 12 lb more than average
- Roc My Haarth (hrs_46515259) | 7yo G | 160lb | OR 92 | draw 0 | jockey Brian Barry(7) | trainer Ray Hackett (14d 0/4) | headgear - | last run 41 days | form 61-664 | MARKET 5.8% | 09:00 median 11.00 | Matchbook 14.00
    comment: Fourth last time out and a winner four starts back, but sixth in two of the other three since, Roc My Haarth has run over today's trip and going before.
    DATA: model 8.4% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 7 Sep Galway Hurdle 16.7f Yielding 6/20; 28 Sep Roscommon Hurdle 24.1f Good To Yielding 6/11; 26 Oct Galway (IRE) Hurdle 24f Heavy 4/19 fig 85
    DATA for: Has won at this trip or further
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Race comments mention jumping mistakes in 2 of its last 5 runs
- Poet's Gale (hrs_57008322) | 5yo G | 163lb | OR 95 | draw 0 | jockey Daniel King | trainer A. J. Martin (14d 0/7) | headgear t (1st time) | last run 226 days | form 76F03- | MARKET 5.7% | 09:00 median 10.00 | Matchbook 15.00
    comment: The one concern is a 226-day absence, so fitness is the question.
    DATA: model 3.9% | style Held up (led 3% of runs) | runs in data 6 | last 3: 5 Apr Fairyhouse Hurdle 20f Yielding To Soft F/20; 6 Apr Fairyhouse Hurdle 16f Yielding To Soft 10/21; 24 Apr Perth Hurdle 20.2f Good 3/8
    DATA for: Official rating 95, 7 lb above field average; Last-run finishing speed +3.9% vs that field (finished strongly); First-time headgear
    DATA against: Carries 7 lb more than average; Returns from a 226-day break; Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Diamond Secret (hrs_60818408) | 5yo G | 159lb | OR 91 | draw 0 | jockey Niall Moore(5) | trainer Philip Fenton (14d 0/3) | headgear - | last run 27 days | form -75R06 | MARKET 5.5% | 09:00 median 11.00 | Matchbook 15.00
    comment: Diamond Secret has been beaten in his recent runs, finishing sixth last time out and fifth four starts back, though he has run over today's trip and returns after 27 days.
    DATA: model 3.7% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 16 Jul Killarney Hurdle 20.4f Good RO/15; 13 Aug Tramore Hurdle 20.5f Good 14/16; 9 Nov Punchestown (IRE) Hurdle 20.5f Good To Yielding 6/22 fig 91
    DATA against: Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs
- Wakey Wakey Man (hrs_39431756) | 6yo G | 157lb | OR 89 | draw 0 | jockey Jack Kennedy | trainer Cian Collins (14d 0/15) | headgear p (1st time) | last run 108 days | form 643-5B | MARKET 5.3% | 09:00 median 12.00 | Matchbook 15.50
    comment: Wakey Wakey Man is yet to score in his last five, though a third three starts back and a fifth two starts back show he is competitive, and he has run over today's trip and going. Carrying 157 lb after 108 days off and a brought-down last time out leaves questions.
    DATA: model 5.6% | style Held up (led 3% of runs) | runs in data 6 | last 3: 14 Apr Clonmel Hurdle 23f Yielding 3/15; 13 May Punchestown Hurdle 24f Good To Yielding 5/18; 20 Aug Killarney Chase 23.5f Good BD/12
    DATA for: First-time headgear
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Returns from a 108-day break; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Agent Tequila (hrs_34166587) | 8yo G | 158lb | OR 90 | draw 0 | jockey Alex Harvey | trainer John McConnell (14d 0/19) | headgear tp | last run 32 days | form 90P-01 | MARKET 5.2% | 09:00 median 11.00 | Matchbook 15.00
    comment: Agent Tequila won last time out and has run over today's trip and going, but that sits among a pulled up and two unplaced efforts in his other recent starts.
    DATA: model 5.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 17 Mar Wexford Chase 19.5f Soft PU/16; 7 Sep Galway Hurdle 22.4f Yielding 10/19; 4 Nov Wexford (IRE) Hurdle 20f Yielding 1/13 fig 82
    DATA for: Last-run finishing speed +5.3% vs that field (finished strongly); Has won at this trip or further
    DATA against: Best recent form figure 82, 6 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Trainer 0 wins from 19 runs, last 14 days; Pulled up in 1 of its last 3 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Jaynemax (hrs_51156007) | 5yo G | 165lb | OR 97 | draw 0 | jockey Jordan Gainford | trainer Thomas Dowling (14d 0/0) | headgear - | last run 232 days | form 45293- | MARKET 5.2% | 09:00 median 11.00 | Matchbook 16.50
    comment: Jaynemax signed off with a third last time out and also has a second three starts back, and he has run over today's trip and going before, but he's winless in recent starts and returns after 232 days off while carrying 165 lb off 97.
    DATA: model 6.0% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 2 Mar Leopardstown Hurdle 18.3f Soft To Heavy 2/18; 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 9/20; 18 Apr Bellewstown Hurdle 17.1f Yielding 3/12
    DATA for: Official rating 97, 9 lb above field average; Last-run finishing speed +5.5% vs that field (finished strongly); Good recent finishing positions
    DATA against: Carries 9 lb more than average; Returns from a 232-day break
- Tradonthebay (hrs_49145110) | 5yo G | 163lb | OR 95 | draw 0 | jockey Danny Gilligan | trainer Paul John Gilligan (14d 0/0) | headgear - | last run 42 days | form 539083 | MARKET 5.1% | 09:00 median 13.00 | Matchbook 15.00
    comment: Tradonthebay was third last time out and has run over today's trip and going, but he is winless in his last six and was only eighth and ninth in two of the three runs before that.
    DATA: model 3.3% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 19 Aug Sligo Hurdle 17.7f Good 10/13; 6 Oct Galway Hurdle 16.6f Yielding To Soft 8/11; 25 Oct Galway (IRE) Hurdle 20.5f Soft 3/5 fig 98
    DATA for: Best recent form figure 98, 10 lb above field average; Official rating 95, 7 lb above field average
    DATA against: Carries 7 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Political Stance (hrs_52742032) | 6yo G | 163lb | OR 95 | draw 0 | jockey Philip Byrnes | trainer Charles Byrnes (14d 0/9) | headgear tp | last run 19 days | form -0051P | MARKET 4.9% | 09:00 median 10.00 | Matchbook 22.00
    comment: Pulled up last time out, Political Stance is hard to fancy despite a win two starts back, with a fifth three starts back and two unplaced runs before that, while 163 lb is a big burden.
    DATA: model 5.5% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 4 Oct Killarney Hurdle 22.8f Good To Yielding 5/13; 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding 1/16 fig 93; 17 Nov Limerick (IRE) Hurdle 24.5f Heavy PU/10
    DATA for: Best recent form figure 93, 5 lb above field average; Official rating 95, 7 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Carries 7 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Kellys Corner (hrs_52055500) | 5yo G | 160lb | OR 92 | draw 0 | jockey Ben Harvey | trainer Cian Collins (14d 0/15) | headgear t | last run 69 days | form 5P45-8 | MARKET 4.9% | 09:00 median 13.00 | Matchbook 16.00
    comment: Recent finishes are patchy, though, with an eighth last time out after 69 days off the main concern.
    DATA: model 6.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 7 Mar Gowran Park Hurdle 20f Heavy 4/13; 12 Apr Down Royal Hurdle 24f Good 5/19; 28 Sep Roscommon Hurdle 20.2f Good To Yielding 8/16
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Trackman Tommy (hrs_33478942) | 8yo G | 152lb | OR 84 | draw 0 | jockey J. J. Slevin | trainer J P Broderick (14d 0/0) | headgear - | last run 50 days | form PR1-4P | MARKET 3.6% | 09:00 median 17.00 | Matchbook 22.00
    comment: Trackman Tommy won three starts back and was fourth two runs ago, but he was pulled up last time out 50 days ago, and he refused and was pulled up in two of his last five. He has run over today's trip and going, and carries 152 lb off 84.
    DATA: model 4.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 28 Sep Roscommon Hurdle 20.2f Good To Yielding 4/16; 17 Oct Limerick (IRE) Hurdle 21.5f Good To Yielding PU/18
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs
- Lily Milan (hrs_48289829) | 7yo M | 153lb | OR 85 | draw 0 | jockey I. J. Power | trainer Paul Stephen Kiely (14d 0/0) | headgear p (1st time) | last run 49 days | form 586-93 | MARKET 3.5% | 09:00 median 21.00 | Matchbook 22.00
    comment: Lily Milan comes in off a third last time out, though she's yet to win in her last five starts and a ninth two starts back shows the inconsistency.
    DATA: model 2.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 19 Mar Cork NH Flat 16f Yielding 8/13; 5 Apr Cork Hurdle 19f Yielding 6/14; 27 May Wexford Hurdle 24f Good To Yielding 9/14
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions
- The Eggler (hrs_51155958) | 5yo G | 159lb | OR 91 | draw 0 | jockey  | trainer Brian M McMahon (14d 0/0) | headgear - | last run 147 days | form 58P-16 | MARKET 3.1% | 09:00 median 19.00 | Matchbook 30.00
    comment: The Eggler won two starts back but was only sixth last time out, and he returns after 147 days off, so fitness is a question.
    DATA: model 7.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 May Sligo Hurdle 20f Good 1/16; 12 Jul Sligo Hurdle 20.5f Good 6/14
    DATA for: Has won at this trip or further
    DATA against: Returns from a 147-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Youknowthecode (hrs_61684476) | 4yo G | 165lb | OR 97 | draw 0 | jockey  | trainer Gordon Elliott (14d 8/73) | headgear - | last run 50 days | form 60-075 | MARKET 3.0% | 09:00 median 17.00 | Matchbook 36.00
    comment: Youknowthecode was fifth last time out, but he is winless in his last five and has been beaten in the lower half of the field on three of those starts.
    DATA: model 4.8% | style Held up (led 3% of runs) | runs in data 6 | last 3: 1 Aug Galway Hurdle 16.8f Good To Yielding 10/19; 31 Aug Downpatrick Hurdle 17.8f Good 7/11; 17 Oct Limerick (IRE) Hurdle 19f Good To Yielding 5/18 fig 93
    DATA for: Best recent form figure 93, 5 lb above field average; Official rating 97, 9 lb above field average
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Papanell (hrs_54842466) | 5yo G | 155lb | OR 87 | draw 0 | jockey Sam Ewing | trainer John Joseph Murphy (14d 0/0) | headgear p (1st time) | last run 49 days | form 30-008 | MARKET 3.0% | 09:00 median 24.00 | Matchbook 25.00
    comment: Papanell was a third five starts back but has been beaten in his last four, finishing eighth last time out, and he returns after 49 days off.
    DATA: model 1.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 22 Aug Killarney Hurdle 16.5f Good 15/16; 7 Sep Galway Hurdle 16.7f Yielding 13/20; 18 Oct Limerick (IRE) Hurdle 16.5f Good To Yielding 8/11
    DATA for: First-time headgear
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Chef's Kiss (hrs_39431721) | 6yo G | 161lb | OR 93 | draw 0 | jockey Mr R Sugrue(7) | trainer P. J. Rothwell (14d 1/30) | headgear - | last run 544 days | form 373/8- | MARKET 2.6% | 09:00 median 21.00 | Matchbook 40.00
    comment: Chef's Kiss has twice finished third in his last four, but he was eighth last time out and returns after 544 days off, with a cold yard (1/30) too.
    DATA: model 2.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 544-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Atlantic Gamble (hrs_38306254) | 5yo G | 161lb | OR 93 | draw 0 | jockey Danny Mullins | trainer Paul John Gilligan (14d 0/0) | headgear - | last run 118 days | form 47-670 | MARKET 2.5% | 09:00 median 24.00 | Matchbook 36.00
    comment: Atlantic Gamble is winless in his last five, with a seventh and a sixth in the middle of that run and an unplaced effort last time out, and he returns after 118 days off under 161 lb.
    DATA: model 4.5% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 12 May Sligo Hurdle 17.8f Good 6/15; 26 May Ballinrobe Hurdle 16.1f Good 7/15; 10 Aug Ballinrobe Hurdle 16.5f Good 10/14
    DATA against: Poor recent finishing positions; Returns from a 118-day break
- Fenian Maxios (hrs_61307211) | 5yo G | 155lb | OR 87 | draw 0 | jockey Kevin A Murphy(7) | trainer Michael Winters (14d 0/2) | headgear - | last run 19 days | form 08-PP4 | MARKET 2.4% | 09:00 median 23.00 | Matchbook 48.00
    comment: Fourth last time out just 19 days ago is a step in the right direction, but Fenian Maxios was pulled up in two of the three starts before that and is winless in his last five.
    DATA: model 2.0% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 8 Oct Tramore Hurdle 16f Yielding PU/9; 18 Oct Limerick (IRE) Hurdle 19.5f Good To Yielding PU/14; 17 Nov Limerick (IRE) Hurdle 21f Heavy 4/10
    DATA against: Pulled up in 2 of its last 5 jumps runs
- Deep Warrior (hrs_62645296) | 4yo G | 159lb | OR 91 | draw 0 | jockey Keith Donoghue | trainer Gavin Cromwell (14d 4/42) | headgear t | last run 35 days | form 807-00 | MARKET 2.3% | 09:00 median 26.00 | Matchbook 40.00
    comment: Deep Warrior has been well beaten in his last five starts, unplaced last time and a seventh three starts back, and he returns after 35 days off.
    DATA: model 1.9% | style Held up (led 3% of runs) | runs in data 5 | last 3: 20 Apr Tramore Hurdle 16.4f Good To Yielding 7/11; 23 Sep Listowel Hurdle 18.6f Good 11/18; 1 Nov Cork (IRE) Hurdle 16f Good To Yielding 11/21 fig 81
    DATA against: Best recent form figure 81, 7 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Bayswater Bloom (hrs_57071777) | 5yo M | 154lb | OR 86 | draw 0 | jockey Philip Donovan | trainer Miss Evanna McCutcheon (14d 0/0) | headgear t | last run 24 days | form 87839U | MARKET 1.9% | 09:00 median 34.00 | Matchbook 48.00
    comment: Bayswater Bloom is hard to fancy, unseating last time and finishing only ninth two starts back, with a third three starts back the one bright spot in a winless recent spell.
    DATA: model 1.3% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 13 Oct Punchestown NH Flat 16.2f Good 3/14; 22 Oct Clonmel (IRE) Hurdle 20f Good To Yielding 9/12; 12 Nov Thurles (IRE) Hurdle 20f Good UR/11
    DATA against: Fell or unseated in 1 of its last 4 jumps runs
- Knowing Me (hrs_43605520) | 6yo G | 154lb | OR 86 | draw 0 | jockey  | trainer Declan Queally (14d 1/3) | headgear t (1st time) | last run 230 days | form 4/000- | MARKET 1.6% | 09:00 median 34.00 | Matchbook 70.00
    comment: Knowing Me is hard to fancy: he has been unplaced in his last three starts, following a fourth four runs back, and returns after 230 days off.
    DATA: model 1.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 8 Mar Naas Hurdle 19f Soft To Heavy 13/14; 26 Mar Clonmel Hurdle 16f Soft 11/16; 20 Apr Tramore Hurdle 16.4f Good To Yielding 11/11
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -4.4% vs that field (faded); Poor recent finishing positions; Returns from a 230-day break; Pace: steady gallop likely, hard to come from off the pace
- God Help Us (hrs_23858352) | 10yo G | 149lb | OR 81 | draw 0 | jockey Simon Torrens | trainer Eamonn Francis Gallagher (14d 1/3) | headgear p | last run 12 days | form 613P-0 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 65.00
    DATA: model 3.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 Mar Limerick Chase 22.8f Heavy PU/16; 24 Nov Tramore (IRE) Chase 21.5f Soft 10/13 fig 73
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 73, 15 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 81, 7 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on; Pulled up in 1 of its last 2 jumps runs; First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Alright George (hrs_40076071) | 6yo G | 144lb | OR 76 | draw 0 | jockey Shane O'Callaghan(3) | trainer P. J. Rothwell (14d 1/30) | headgear - | last run 678 days | form 00060/ | MARKET 1.2% | 09:00 median 51.00 | Matchbook 75.00
    comment: Alright George is winless in his last five, with a sixth two starts back the best of a poor run, and he returns after 678 days off from a yard going 1/30 lately.
    DATA: model 2.2% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 76, 12 lb below field average; Returns from a 678-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lucky Crystal (hrs_58962925) | 5yo G | 141lb | OR 73 | draw 0 | jockey Phillip Enright | trainer Brendan Maurice Walsh (14d 0/5) | headgear - | last run 236 days | form 04000- | MARKET 0.9% | 09:00 median 67.00 | Matchbook 140.00
    comment: Lucky Crystal returns after 236 days off, unplaced in his last three and yet to win in recent form, though a fourth four starts back is his best finish; he looks unexposed and could improve, carrying 141 lb.
    DATA: model 1.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 5 Mar Thurles Hurdle 16.6f Soft 14/18; 26 Mar Clonmel Hurdle 18.9f Soft 15/16; 14 Apr Clonmel Hurdle 17f Yielding 12/16
    DATA for: Carries 15 lb less than average
    DATA against: Official rating 73, 15 lb below field average; Last-run finishing speed -3.4% vs that field (faded); Poor recent finishing positions; Returns from a 236-day break
- Ooksoo (hrs_18414662) | 12yo G | 142lb | OR 74 | draw 0 | jockey Ms A Power(7) | trainer Patrick John Kiely (14d 0/2) | headgear - | last run 59 days | form 1PP8/7 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 200.00
    comment: Ooksoo has a win five starts back, but he's since managed a seventh last time out, an eighth and two pulled-up efforts, and he returns after 59 days off.
    DATA: model 0.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 8 Oct Tramore Hurdle 16f Yielding 7/8
    DATA for: Carries 14 lb less than average
    DATA against: Official rating 74, 14 lb below field average; Last-run finishing speed -6.4% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on; Aged 12, older than most of this field
