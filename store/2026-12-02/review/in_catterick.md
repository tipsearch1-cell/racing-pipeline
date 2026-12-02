# Card review packet: Catterick, 2026-12-02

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
{"meeting": "catterick", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:20 Catterick | race_id rac_32306201629 | racingtv.com Conditional Jockeys' Handicap Hurdle Race
Hurdle | Class 5 | 3m1f71y | going Good | Turf | 6 runners | rating band 0-105 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- East Eagle (hrs_40687493) | 6yo G | 168lb | OR 98 | draw 0 | jockey Charlie Maggs | trainer Mike Sowersby (14d 0/7) | headgear t | last run 12 days | form 6P1322 | MARKET 27.3% | 09:00 median 3.00 | Matchbook 3.75 | CHECK (skip line 2.85)
    comment: East Eagle booked a second last time out, a second two starts back and a third three starts back, having won four starts back, and he returns just 12 days later with experience of today's trip and going. The main risk is the 168 lb he carries off an official mark of 98.
    DATA: model 23.0% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 9 Sep Sedgefield Hurdle 27f Good 3/5; 13 Oct Southwell Hurdle 24.3f Good 2/6; 20 Nov Catterick Hurdle 25.5f Good 2/8 fig 96
    DATA for: Best recent form figure 96, 11 lb above field average; Official rating 98, 10 lb above field average; Last-run finishing speed +4.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 10 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Monsieur Le Fuzz (hrs_34788817) | 7yo G | 163lb | OR 93 | draw 0 | jockey Benjamin Macey | trainer Rebecca Menzies (14d 1/20) | headgear tp | last run 14 days | form 028P-5 | MARKET 26.2% | 09:00 median 3.50 | Matchbook 3.60
    DATA: model 18.2% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 20 Mar Musselburgh Hurdle 23.8f Good To Soft 8/13; 22 Apr Perth Hurdle 23.9f Good PU/10; 18 Nov Hexham Hurdle 20f Good To Soft 5/10 fig 91
    DATA for: Best recent form figure 91, 6 lb above field average; Official rating 93, 6 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Carries 6 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Masterminding (hrs_25427598) | 7yo G | 154lb | OR 84 | draw 0 | jockey Leah Noreci(8) | trainer James Moffatt (14d 0/5) | headgear - | last run 7 days | form 324936 | MARKET 21.3% | 09:00 median 4.00 | Matchbook 4.70
    comment: Winless in his last six, Masterminding was only sixth last time out and just seven days ago, so he's hard to fancy. A third two starts back and a second five starts back show he can get close, and he has run at today's trip and going, but 154 lb is a big burden.
    DATA: model 14.9% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 23 Sep Perth Hurdle 23.9f Good 9/12; 6 Nov Hexham Hurdle 23.5f Good 3/10 fig 83; 25 Nov Wetherby Hurdle 24f Good 6/12 fig 81
    DATA for: Last-run finishing speed +3.5% vs that field (finished strongly)
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Moonlightinthepark (hrs_52236695) | 5yo M | 157lb | OR 87 | draw 0 | jockey Ben Smith(6) | trainer Oliver Greenall & Josh Guerriero (14d 5/30) | headgear t | last run 30 days | form P-4324 | MARKET 15.5% | 09:00 median 5.50 | Matchbook 6.40
    comment: Moonlightinthepark arrives in solid, consistent form, fourth last time out, and a second two starts back, with a third three starts back, and she has run on today's going before. The main risk is that she is yet to win in her last five starts and carries 157 lb after a 30-day break.
    DATA: model 18.4% | style Held up (led 4% of runs) | runs in data 7 | last 3: 16 Sep Kelso Chase 21.6f Good To Firm 3/4; 12 Oct Worcester Chase 23f Good 2/9; 2 Nov Southwell Chase 24.5f Good 4/8 fig 76
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 76, 9 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Last-run finishing speed -4.8% vs that field (faded); Pulled up in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Luminaries (hrs_32046462) | 9yo G | 152lb | OR 82 | draw 0 | jockey Murray Dodd | trainer Ewan Whillans (14d 1/9) | headgear tb | last run 19 days | form 211226 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 23.00
    comment: Still, he has run over today's trip and going, and returns after just 19 days.
    DATA: model 16.1% | style Prominent (led 3% of runs) | runs in data 10 | last 3: 27 Oct Newcastle Chase 23.5f Good 2/4 fig 79; 3 Nov Sedgefield Chase 26.5f Good 2/4 fig 80; 13 Nov Southwell Hurdle 24.5f Good 6/6 fig 70
    DATA for: Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 80, 5 lb below field average; Official rating 82, 6 lb below field average
- Rebel Intentions (hrs_27846609) | 9yo G | 151lb | OR 81 | draw 0 | jockey Tom Midgley | trainer Annabelle Sowray (14d 0/0) | headgear tp | last run 250 days | form 32P65- | MARKET 4.6% | 09:00 median 21.00 | Matchbook 21.00
    comment: The risk is a 250-day absence, with a fifth last time out and 151 lb to carry.
    DATA: model 9.5% | style Prominent (led 23% of runs) | runs in data 4 | last 3: 30 Jan Catterick Hurdle 25.3f Soft PU/8; 24 Feb Catterick Hurdle 25.3f Good To Soft 6/9; 27 Mar Wetherby Hurdle 24.1f Good 5/15
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 81, 6 lb below field average; Returns from a 250-day break; Pulled up in 1 of its last 4 jumps runs

## 12:50 Catterick | race_id rac_32306203566 | Download The Raceday Ready App Novices' Claiming Hurdle Race
Hurdle | Class 4 | 1m7f156y | going Good | Turf | 8 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Rose Warrior (hrs_51491454) | 4yo G | 162lb | OR - | draw 0 | jockey I. J. Power | trainer Jennie Candlish (14d 8/23) | headgear p | last run 18 days | form 8441 | MARKET 35.8% | 09:00 median 2.25 | Matchbook 2.74
    DATA: model 16.0% | style Held up (led 3% of runs) | runs in data 6 | last 3: 8 Sep Bangor-on-Dee Hurdle 16.7f Good 4/8; 4 Oct Uttoxeter Hurdle 15.8f Good 4/8; 14 Nov Uttoxeter Hurdle 16f Good 1/7 fig 104
    DATA for: Best recent form figure 104, 14 lb above field average; Trainer 35% wins (8/23), last 14 days; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Princess of Ballea (hrs_57471092) | 4yo F | 143lb | OR 83 | draw 0 | jockey Brian Hughes | trainer Daisy Hitchins (14d 0/5) | headgear - | last run 65 days | form -U6642 | MARKET 21.8% | 09:00 median 4.00 | Matchbook 4.30
    DATA: model 13.0% | style Held up (led 4% of runs) | runs in data 6 | last 3: 3 Jul Newton Abbot Hurdle 16.8f Good 6/8; 25 Aug Stratford Hurdle 18.7f Good To Firm 4/8; 28 Sep Newton Abbot Hurdle 16.8f Good 2/5
    DATA for: Official rating 83, 7 lb above field average
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Mac's Max (hrs_58686824) | 4yo G | 150lb | OR - | draw 0 | jockey Richie McLernon | trainer Ben Haslam (14d 1/8) | headgear v (1st time) | last run 19 days | form 26-544 | MARKET 14.3% | 09:00 median 6.00 | Matchbook 6.40
    DATA: model 3.8% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 12 Oct Newcastle Flat 10.2f Standard RR/7; 27 Oct Newcastle Hurdle 17f Good 4/6 fig 110; 13 Nov Sedgefield Hurdle 17f Good 4/7 fig 97
    DATA for: Best recent form figure 110, 20 lb above field average; First-time headgear
- Yanka Blue (hrs_53359033) | 5yo M | 147lb | OR 75 | draw 0 | jockey Robert Dunne | trainer Barry Murphy (14d 0/4) | headgear - | last run 29 days | form P44394 | MARKET 10.8% | 09:00 median 8.00 | Matchbook 9.00
    DATA: model 18.1% | style Held up (led 5% of runs) | runs in data 13 | last 3: 13 Oct Hereford Hurdle 19.7f Good To Firm 3/7; 29 Oct Stratford Hurdle 18.5f Good To Soft 9/11 fig 68; 3 Nov Sedgefield Hurdle 20f Good 4/5 fig 82
    DATA against: Best recent form figure 82, 8 lb below field average; Last-run finishing speed -3.7% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Royal Blaze (hrs_35336700) | 5yo G | 154lb | OR - | draw 0 | jockey Craig Nichol | trainer Ewan Whillans (14d 1/9) | headgear t | last run 11 days | form - | MARKET 8.7% | 09:00 median 9.00 | Matchbook 12.00
    DATA: model 7.9% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 10 Aug Ayr Flat 10f Good To Soft 10/11; 8 Oct Ayr Flat 10f Heavy 8/12; 21 Nov Newcastle (AW) Flat 12.5f Standard 5/9 fig 57
    DATA against: First run over hurdles in our data
- Mr Globalist (hrs_26145763) | 7yo G | 150lb | OR 71 | draw 0 | jockey Sean Quinlan | trainer Lizzie Quinlan (14d 1/8) | headgear p | last run 19 days | form 836564 | MARKET 5.9% | 09:00 median 15.00 | Matchbook 16.50
    DATA: model 18.8% | style Prominent (led 4% of runs) | runs in data 14 | last 3: 7 Oct Sedgefield Hurdle 16.8f Good 5/10; 3 Nov Sedgefield Hurdle 17f Good 6/11 fig 62; 13 Nov Sedgefield Chase 19.5f Good 4/5
    DATA against: Best recent form figure 62, 28 lb below field average; Official rating 71, 5 lb below field average; Last-run finishing speed -7.5% vs that field (faded); Aged 7, older than most of this field
- Nymphaea (hrs_46384135) | 4yo F | 151lb | OR - | draw 0 | jockey Lewis Stones(3) | trainer Jennie Candlish (14d 8/23) | headgear p | last run 11 days | form 0 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 75.00
    DATA: model 9.0% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 13 Oct Wolverhampton Flat 12.2f Standard 4/11; 24 Oct Southwell (AW) Flat 12f Standard 11/14; 21 Nov Huntingdon Hurdle 16f Good 13/13
    DATA for: Trainer 35% wins (8/23), last 14 days
- Chilly Breeze (hrs_40687486) | 4yo G | 158lb | OR - | draw 0 | jockey Philip Armson(3) | trainer Michael Chapman (14d 0/1) | headgear h | last run 8 days | form 0 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 240.00
    DATA: model 13.6% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 29 Sep Bath Flat 8f Good To Firm 1/12; 10 Oct Southwell Flat 8.1f Standard 4/12; 24 Nov Southwell Hurdle 16f Good 11/12

## 1:20 Catterick | race_id rac_32306205503 | Bet At racingtv.com Mares' Handicap Hurdle Race (GBB Race)
Hurdle | Class 2 | 1m7f156y | going Good | Turf | 5 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Miss Maverick, Our Peggy). A fair, even gallop is most likely.
- Our Peggy (hrs_57878156) | 5yo M | 154lb | OR 109 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Joe Tizzard (14d 10/30) | headgear h | last run 42 days | form 642P-1 | MARKET 41.5% | 09:00 median 2.25 | Matchbook 2.30
    comment: The risk is a 42-day break, plus a pulled up two starts back, with 154 lb to carry.
    DATA: model 27.6% | style Leader (led 72% of runs) | runs in data 4 | last 3: 5 Mar Wincanton Hurdle 15.2f Good To Soft 2/13; 21 Mar Kelso Hurdle 16.2f Good To Soft PU/15; 21 Oct Worcester Hurdle 16f Good To Soft 1/9 fig 119
    DATA for: Recent figures 10 lb above its current mark (looks well handicapped); Trainer 33% wins (10/30), last 14 days; Last-run finishing speed +4.7% vs that field (finished strongly); Has won at this trip or further
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Made U Blush (hrs_45007396) | 4yo F | 164lb | OR 119 | draw 0 | jockey Brian Hughes | trainer Dan Skelton (14d 29/106) | headgear t | wind surgery | last run 53 days | form 112-5F | MARKET 24.2% | 09:00 median 3.50 | Matchbook 4.10
    comment: Won twice in her last five starts, a winner four and five starts back before a second, a fifth and then a fall last time out, and she has run over today's trip and going. A 53-day absence and 164 lb are the main risk, though the in-form yard helps.
    DATA: model 16.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 25 Apr Sandown Hurdle 16f Good 2/8; 9 May Haydock Hurdle 15.7f Good To Soft 5/16; 10 Oct Chepstow Hurdle 16.1f Good To Soft F/12
    DATA for: Official rating 119, 7 lb above field average; Trainer 27% wins (29/106), last 14 days; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Fell or unseated in 1 of its last 4 jumps runs
- Miss Maverick (hrs_29623125) | 9yo M | 168lb | OR 123 | draw 0 | jockey Benjamin Macey(5) | trainer Gary Hanmer (14d 1/7) | headgear - | last run 11 days | form 843153 | MARKET 11.8% | 09:00 median 8.00 | Matchbook 8.00
    comment: Third last time out and only 11 days ago, Miss Maverick arrives fit and in form, with a winner three starts back and experience of both today's trip and the going.
    DATA: model 21.4% | style Leader (led 54% of runs) | runs in data 7 | last 3: 10 Jul Worcester Hurdle 20f Good 1/6; 16 Oct Uttoxeter Hurdle 20f Good 5/6 fig 109; 21 Nov Haydock Hurdle 19f Good 3/6 fig 121
    DATA for: Best recent form figure 121, 6 lb above field average; Official rating 123, 11 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 11 lb more than average; Aged 9, older than most of this field
- Jolie Coeur Allen (hrs_34990977) | 7yo M | 148lb | OR 103 | draw 0 | jockey Richie McLernon | trainer Ben Haslam (14d 1/8) | headgear t | last run 64 days | form 3-4233 | MARKET 11.5% | 09:00 median 8.00 | Matchbook 8.40
    comment: Winless in her last five, though she has been placed in four of them, including a third last time out and a third two starts back, which shows she is consistent without ever getting her head in front.
    DATA: model 12.0% | style Prominent (led 38% of runs) | runs in data 5 | last 3: 18 Jul Market Rasen Hurdle 16.6f Good 2/4; 28 Aug Sedgefield Hurdle 16.8f Good 3/6; 29 Sep Sedgefield Hurdle 16.8f Good 3/7
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Official rating 103, 9 lb below field average
- Roarin' Success (hrs_32197235) | 6yo M | 151lb | OR 106 | draw 0 | jockey Peter Kavanagh | trainer Donald McCain (14d 2/34) | headgear t | last run 18 days | form 132321 | MARKET 11.0% | 09:00 median 7.50 | Matchbook 9.60
    comment: Roarin' Success arrives fresh from a win last time out, with a second two starts back and a third before that, and she has run over today's trip and going before after 18 days off.
    DATA: model 22.8% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 17 Oct Stratford Hurdle 16.5f Good 3/6 fig 101; 27 Oct Newcastle Hurdle 17f Good 2/6 fig 106; 14 Nov Wetherby Hurdle 16f Good 1/4 fig 101
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Best recent form figure 106, 9 lb below field average; Official rating 106, 6 lb below field average

## 1:50 Catterick | race_id rac_32306207440 | Jumps Look Better On Racing TV Handicap Steeple Chase (Challenger Staying Chase Series Qualifier) (GBB Race)
Chase | Class 3 | 3m1f54y | going Good | Turf | 4 runners | rating band 0-125 | age 4yo+
DATA pace: Even - Two likely leaders (Yes Day, Illogical Logic). A fair, even gallop is most likely.
- Royal Time (hrs_37687419) | 7yo G | 146lb | OR 96 | draw 0 | jockey Ellis Collier(5) | trainer Christian Williams (14d 0/20) | headgear - | last run 12 days | form 353116 | MARKET 28.0% | 09:00 median 3.25 | Matchbook 3.45
    comment: Royal Time won two starts back and three starts back before a sixth last time out, and he's fresh enough after 12 days, with experience of today's trip and going. The main risk is a stable struggling at 0/20 over the last 14 days, while he carries 146 lb.
    DATA: model 28.0% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 18 Oct Sedgefield Chase 21f Good 1/7 fig 92; 27 Oct Newcastle Chase 23.5f Good 1/4 fig 89; 20 Nov Ascot Chase 24f Good 6/9 fig 83
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 92, 6 lb below field average; Official rating 96, 7 lb below field average; Trainer 0 wins from 20 runs, last 14 days; Last-run finishing speed -3.8% vs that field (faded)
- In The Trenches (hrs_29227114) | 6yo G | 165lb | OR 115 | draw 0 | jockey Sean Quinlan | trainer Jennie Candlish (14d 8/23) | headgear t | last run 19 days | form P47122 | MARKET 27.5% | 09:00 median 3.13 | Matchbook 3.70
    comment: In The Trenches arrives in cracking form, runner-up last time out and again two starts back, with a winner three starts back, and he has run over today's trip and going before. The main risk is the 165 lb he carries, though the yard's 8 winners from 23 in the last 14 days is encouraging.
    DATA: model 28.1% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 22 Sep Warwick Chase 24f Good To Firm 1/3; 14 Oct Wetherby Chase 19.4f Good To Firm 2/2; 13 Nov Sedgefield Hurdle 21f Good 2/3 fig 106
    DATA for: Best recent form figure 106, 8 lb above field average; Official rating 115, 12 lb above field average; Trainer 35% wins (8/23), last 14 days; Good recent finishing positions
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Carries 10 lb more than average
- Yes Day (hrs_33080866) | 8yo G | 168lb | OR 118 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Jonjo & A.J. O'Neill (14d 5/38) | headgear b | last run 12 days | form 24131P | MARKET 24.2% | 09:00 median 3.75 | Matchbook 4.00
    comment: Yes Day won two starts back and four starts back, and he was third three starts back, so he arrives with a solid body of recent form, having run only 12 days ago.
    DATA: model 21.7% | style Leader (led 63% of runs) | runs in data 13 | last 3: 14 Oct Ffos Las Chase 28f Soft 3/7 fig 106; 11 Nov Warwick Chase 24f Good 1/4 fig 113; 20 Nov Ascot Chase 24f Good PU/9
    DATA for: Best recent form figure 113, 15 lb above field average; Official rating 118, 15 lb above field average; Has won at this trip or further
    DATA against: Carries 13 lb more than average; Pulled up in 1 of its last 5 jumps runs
- Illogical Logic (hrs_32982299) | 8yo G | 142lb | OR 84 | draw 0 | jockey James Best | trainer David Thompson (14d 0/5) | headgear p | last run 12 days | form 211445 | MARKET 20.3% | 09:00 median 4.50 | Matchbook 4.80
    comment: Carrying 142 lb off 84, he's only 12 days since his last run, and he has run over today's trip and going.
    DATA: model 22.2% | style Leader (led 29% of runs) | runs in data 12 | last 3: 18 Oct Sedgefield Chase 21f Good 4/7 fig 80; 5 Nov Newcastle Chase 20f Good 4/9 fig 82; 20 Nov Catterick Chase 25f Good 5/8 fig 79
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 82, 16 lb below field average; Official rating 84, 19 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs

## 2:20 Catterick | race_id rac_32306209377 | Book Now For New Year's Day Handicap Hurdle Race
Hurdle | Class 5 | 1m7f156y | going Good | Turf | 8 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Littletown Lad (hrs_41072759) | 6yo G | 160lb | OR 97 | draw 0 | jockey Richie McLernon | trainer Sam England (14d 6/22) | headgear t | last run 43 days | form U21131 | MARKET 25.1% | 09:00 median 3.25 | Matchbook 3.90 | CHECK (skip line 3.09)
    comment: Littletown Lad won last time out and has three wins in his last six starts, with a third in between, so the form is hard to knock, but he's been off 43 days and carries 160 lb off an official 97.
    DATA: model 37.3% | style Held up (led 3% of runs) | runs in data 9 | last 3: 14 Sep Sedgefield Hurdle 16.8f Good 1/10; 7 Oct Sedgefield Hurdle 16.8f Good 3/10; 20 Oct Hexham Hurdle 16f Good 1/10 fig 95
    DATA for: Trainer 27% wins (6/22), last 14 days; Last-run finishing speed +3.5% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pace: steady gallop likely, hard to come from off the pace
- Bathgate (hrs_38532235) | 6yo G | 166lb | OR 103 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/18) | headgear - | last run 27 days | form 9-7774 | MARKET 19.9% | 09:00 median 4.33 | Matchbook 4.80
    comment: Bathgate showed a step forward with a fourth last time out after three sevenths, and at 27 days since that run he is fresh, having already run over today's trip and on this going.
    DATA: model 8.8% | style Held up (led 4% of runs) | runs in data 8 | last 3: 7 Oct Sedgefield Hurdle 21.2f Good 7/7; 18 Oct Sedgefield Hurdle 17f Good 7/9 fig 99; 5 Nov Newcastle Hurdle 20.5f Good 4/8 fig 100
    DATA for: Best recent form figure 100, 4 lb above field average; Official rating 103, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Jambearee (hrs_54059642) | 3yo G | 150lb | OR 102 | draw 0 | jockey Brian Hughes | trainer Brian Ellison (14d 0/11) | headgear p | last run 29 days | form 5321 | MARKET 15.6% | 09:00 median 5.50 | Matchbook 6.20
    comment: Jambearee won last time out, with a second two starts back and a third three starts back, and he has run over today's trip and going before after 29 days off.
    DATA: model 13.2% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 31 Aug Cartmel Hurdle 17.2f Good To Soft 3/6; 14 Oct Wetherby Hurdle 16f Good To Firm 2/7 fig 93; 3 Nov Sedgefield Hurdle 17f Good 1/8 fig 91
    DATA for: Official rating 102, 6 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 8 lb less than average
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days
- Lightening Company (hrs_22626156) | 8yo G | 167lb | OR 104 | draw 0 | jockey Jonjo O'Neill Jr. | trainer Ben Haslam (14d 1/8) | headgear - | last run 76 days | form 31P-52 | MARKET 12.0% | 09:00 median 7.25 | Matchbook 7.80
    comment: Runner-up last time out, he has run over today's trip and going and won four starts back, but a 76-day break and a pulled up three runs ago temper the appeal.
    DATA: model 9.3% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 26 Jun Cartmel Hurdle 17.2f Good 5/9; 29 Aug Cartmel Hurdle 17.2f Good 2/11; 17 Sep Pontefract Flat 12f Good 5/5
    DATA for: Official rating 104, 8 lb above field average
    DATA against: Last-run finishing speed -2.6% vs that field (faded); Carries 9 lb more than average
- Paddys Policy (hrs_40095692) | 6yo G | 168lb | OR 105 | draw 0 | jockey Harry Brown(7) | trainer Donald McCain (14d 2/34) | headgear h | last run 23 days | form 37P-5B | MARKET 11.8% | 09:00 median 7.50 | Matchbook 7.80
    DATA: model 13.0% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 21 Mar Bangor-on-Dee Chase 17.4f Good PU/5; 8 Oct Market Rasen Hurdle 16.6f Good 5/6; 9 Nov Carlisle Hurdle 17f Good To Soft BD/14
    DATA for: Official rating 105, 9 lb above field average
    DATA against: Carries 10 lb more than average; Race comments mention jumping mistakes in 2 of its last 4 runs; Fell or unseated in 1 of its last 4 jumps runs; Pulled up in 1 of its last 4 jumps runs
- Zenato (hrs_37774513) | 5yo G | 165lb | OR 102 | draw 0 | jockey Fern O'Brien(5) | trainer Fergal O'Brien (14d 3/31) | headgear t | last run 20 days | form 115-PP | MARKET 7.8% | 09:00 median 10.00 | Matchbook 12.50
    comment: The risk is two pulled-up efforts since, though a 20-day break and 165 lb leave him with plenty to prove.
    DATA: model 11.1% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 16 Feb Wolverhampton Flat 12.2f Standard 2/8; 16 Oct Uttoxeter Hurdle 16f Good PU/10; 12 Nov Hereford Hurdle 16f Good To Firm PU/9
    DATA for: Official rating 102, 6 lb above field average
    DATA against: Carries 7 lb more than average; Pulled up in 2 of its last 2 jumps runs
- Art Dancer (hrs_57845480) | 5yo G | 142lb | OR 75 | draw 0 | jockey Charlie Maggs | trainer Chris Grant (14d 1/6) | headgear p | wind surgery | last run 29 days | form 0P87-9 | MARKET 5.9% | 09:00 median 12.00 | Matchbook 19.00
    DATA: model 3.5% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 24 Feb Catterick Hurdle 15.7f Good To Soft 8/9; 22 Mar Carlisle Hurdle 17f Good To Soft 7/9; 3 Nov Sedgefield Hurdle 20f Good 9/11
    DATA for: Carries 16 lb less than average
    DATA against: Official rating 75, 21 lb below field average; Last-run finishing speed -5.9% vs that field (faded); Poor recent finishing positions; Pulled up in 1 of its last 5 jumps runs
- Razzo Italiano (hrs_28891653) | 9yo G | 144lb | OR 81 | draw 0 | jockey Tabitha Worsley | trainer Gary Hanmer (14d 1/7) | headgear tb | last run 19 days | form 7857/P | MARKET 1.9% | 09:00 median 41.00 | Matchbook 65.00
    comment: Razzo Italiano is hard to fancy, pulled up last time out after a seventh two starts back, and he is winless in his last five with nothing better than a fifth three starts ago.
    DATA: model 3.8% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 11 Sep Chester Flat 15.9f Good To Soft 11/12; 29 Sep Wolverhampton Flat 16.5f Standard 9/11; 13 Nov Southwell Hurdle 16f Good PU/11
    DATA for: Carries 14 lb less than average
    DATA against: Official rating 81, 15 lb below field average; Poor recent finishing positions; Pulled up in 1 of its last 1 jumps runs; Aged 9, older than most of this field

## 2:50 Catterick | race_id rac_32306211314 | Every Race Live On Racing TV Novices' Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 1m7f145y | going Good | Turf | 5 runners | rating band 0-110 | age 4yo+
DATA pace: Even - Two likely leaders (Start Again, Applejack Poet). A fair, even gallop is most likely.
- Myrighthandman (hrs_51558304) | 5yo G | 160lb | OR 102 | draw 0 | jockey Stan Sheppard | trainer Tom Lacey (14d 2/10) | headgear t | last run 29 days | form 248-52 | MARKET 44.0% | 09:00 median 2.00 | Matchbook 2.16
    comment: Myrighthandman bounces in on a second last time out and another runner-up finish five starts back, and he returns after 29 days with experience of both today's trip and going.
    DATA: model 16.9% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 22 Apr Taunton Hurdle 19f Good 8/9; 17 Oct Newton Abbot Chase 16.5f Good 5/5 fig 96; 3 Nov Lingfield Chase 16f Good 2/8 fig 105
    DATA for: Best recent form figure 105, 7 lb above field average; Trainer 20% wins (2/10), last 14 days
- Ade Boy (hrs_52677093) | 5yo G | 161lb | OR 103 | draw 0 | jockey Brian Hughes | trainer Charlie Longsdon (14d 2/11) | headgear tp | last run 19 days | form 34-230 | MARKET 22.9% | 09:00 median 3.75 | Matchbook 4.40
    comment: Ade Boy has been consistent, finishing third two starts back and second three starts back, and he returns just 19 days after his last run, with experience of today's trip and going.
    DATA: model 18.6% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 25 Sep Worcester Hurdle 20f Good 2/9; 16 Oct Uttoxeter Hurdle 16f Good 3/10 fig 111; 13 Nov Cheltenham Hurdle 16.5f Good 12/16 fig 97
    DATA for: Best recent form figure 111, 13 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: First run over fences in our data
- Disco Annie (hrs_29409814) | 8yo M | 151lb | OR 93 | draw 0 | jockey Richie McLernon | trainer Sam England (14d 6/22) | headgear t | last run 23 days | form 530-67 | MARKET 13.1% | 09:00 median 6.75 | Matchbook 7.80
    comment: The risk is a form line of a seventh last time out, a sixth two starts back and yet to win in her last five.
    DATA: model 13.4% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 20 Mar Musselburgh Hurdle 17.4f Good To Soft 14/14; 6 May Kelso Hurdle 20.9f Good 6/8; 9 Nov Carlisle Chase 20f Good 7/7 fig 88
    DATA for: Trainer 27% wins (6/22), last 14 days; Carries 6 lb less than average
    DATA against: Best recent form figure 88, 10 lb below field average; Official rating 93, 6 lb below field average; Poor recent finishing positions
- Start Again (hrs_41189925) | 6yo G | 169lb | OR 111 | draw 0 | jockey Tom Broughton(3) | trainer Fergal O'Brien (14d 3/31) | headgear tp | last run 10 days | form P65115 | MARKET 11.4% | 09:00 median 8.00 | Matchbook 8.40
    comment: Back-to-back winners two and three starts back, Start Again has run over today's trip and going before, and a fifth last time out only 10 days ago keeps him fit; the risk is 169 lb, a big weight to carry off a mark of 111.
    DATA: model 30.0% | style Leader (led 83% of runs) | runs in data 6 | last 3: 6 Oct Huntingdon Chase 19.9f Good 1/4; 14 Oct Wetherby Chase 19.4f Good To Firm 1/2; 22 Nov Exeter Chase 19f Good 5/8 fig 102
    DATA for: Best recent form figure 102, 4 lb above field average; Official rating 111, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Carries 12 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Applejack Poet (hrs_30541329) | 9yo G | 142lb | OR 84 | draw 0 | jockey Callum Pritchard | trainer Barry Murphy (14d 0/4) | headgear p | last run 29 days | form P8F321 | MARKET 8.7% | 09:00 median 9.00 | Matchbook 12.50
    DATA: model 21.1% | style Leader (led 72% of runs) | runs in data 10 | last 3: 25 Sep Worcester Chase 16.5f Good 3/9; 17 Oct Stratford Chase 17f Good 2/4 fig 75; 3 Nov Sedgefield Chase 16.5f Good 1/8 fig 84
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 15 lb less than average
    DATA against: Best recent form figure 84, 14 lb below field average; Official rating 84, 15 lb below field average; Fell or unseated in 1 of its last 5 jumps runs; Aged 9, older than most of this field

## 3:22 Catterick | race_id rac_32306213251 | Racing Again 17th December Mares' Open National Hunt Flat Race (Category 1 Elimination) (GBB Race)
NH Flat | Class 4 | 1m7f156y | going Good | Turf | 5 runners | rating band - | age 3-5yo
DATA pace: Unclear - Running styles known for only 2 of 5 runners.
- Moorland Belle (hrs_17392989467) | 4yo F | 158lb | OR - | draw 0 | jockey Charlie Todd | trainer Dan Skelton (14d 29/106) | headgear - | last run 25 days | form 8 | MARKET 35.3% | 09:00 median 2.50 | Matchbook 2.78
    comment: Moorland Belle has run over today's trip and on this going, and the filly returns fresh after 25 days off.
    DATA: model 17.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 7 Nov Uttoxeter NH Flat 16f Good 8/14 fig 108
    DATA for: Best recent form figure 108, 11 lb above field average; Trainer 27% wins (29/106), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Royal Salamah (hrs_17394611332) | 3yo F | 143lb | OR - | draw 0 | jockey Robbie David(5) | trainer Daisy Hitchins (14d 0/5) | headgear - | last run 34 days | form 4 | MARKET 25.4% | 09:00 median 3.55 | Matchbook 3.75
    comment: The one concern is that she is yet to win in her recent form.
    DATA: model 22.2% | style Unknown | runs in data 1 | last 3: 29 Oct Stratford NH Flat 16.5f Good To Soft 4/9 fig 99
    DATA for: Last-run finishing speed +5.4% vs that field (finished strongly)
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Wicked Intentions (hrs_17396347927) | 4yo F | 158lb | OR - | draw 0 | jockey Harry Brown(7) | trainer Donald McCain (14d 2/34) | headgear - | last run - days | form - | MARKET 23.3% | 09:00 median 4.00 | Matchbook 4.10
    comment: Wicked Intentions is unraced, so she is a blank canvas with no form to go on, and that leaves her unexposed and open to improvement. She shoulders 158 lb on debut, so there is plenty to learn about her.
    DATA: model 21.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Kiki K (hrs_62908482) | 4yo F | 158lb | OR - | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/18) | headgear - | last run 21 days | form 3 | MARKET 9.6% | 09:00 median 8.00 | Matchbook 11.50
    DATA: model 15.3% | style Unknown | runs in data 1 | last 3: 11 Nov Ayr NH Flat 16f Good 3/6 fig 84
    DATA against: Best recent form figure 84, 13 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Belle Justice (hrs_63875441) | 4yo F | 158lb | OR - | draw 0 | jockey Ben Poste | trainer Sam Allwood (14d 1/8) | headgear - | last run 224 days | form 0- | MARKET 6.4% | 09:00 median 12.00 | Matchbook 17.50
    DATA: model 24.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 22 Apr Ludlow NH Flat 15.8f Good 11/14
    DATA against: Returns from a 224-day break; Lightly raced: 1 run in our data, so the model has little to go on
