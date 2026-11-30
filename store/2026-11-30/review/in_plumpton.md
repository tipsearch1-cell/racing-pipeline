# Card review packet: Plumpton, 2026-11-30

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
{"meeting": "plumpton", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:45 Plumpton | race_id rac_32306007929 | Southern Cranes & Access Conditional Jockeys' Handicap Steeple Chase
Chase | Class 5 | 2m3f166y | going Good To Soft | Turf | 7 runners | rating band 0-105 | age 4yo+
DATA pace: Lone leader - Sea Thrift is the only habitual front-runner and may be allowed an easy lead.
- Onewayortother (hrs_28985068) | 8yo G | 168lb | OR 105 | draw 0 | jockey Freddie Mitchell | trainer Jamie Moore & Josh Moore (14d 4/28) | headgear - | last run 27 days | form /603-1 | MARKET 32.9% | 09:00 median 2.75 | Matchbook 2.84
    DATA: model 20.0% | style Held up (led 8% of runs) | runs in data 1 | last 3: 3 Nov Lingfield Chase 20f Good 1/7 fig 105
    DATA for: Best recent form figure 105, 5 lb above field average; Last-run finishing speed +4.9% vs that field (finished strongly); Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Purple Owl (hrs_41052130) | 6yo G | 165lb | OR 102 | draw 0 | jockey Rian Corcoran(3) | trainer David Pipe (14d 3/23) | headgear p | wind surgery | last run 127 days | form 0P-245 | MARKET 15.4% | 09:00 median 5.50 | Matchbook 6.60
    comment: Yet to win in his last five, Purple Owl has still been creeping closer, with a second three starts back and a fourth two runs ago, and he has run over today's trip and going before.
    DATA: model 22.6% | style Held up (led 3% of runs) | runs in data 5 | last 3: 11 Jun Worcester Hurdle 16f Good 2/8; 1 Jul Worcester Hurdle 16f Good 4/11; 26 Jul Uttoxeter Hurdle 19.9f Good 5/10
    DATA against: Returns from a 127-day break; Pulled up in 1 of its last 5 jumps runs; First run over fences in our data
- Thankyouandplease (hrs_40920096) | 6yo G | 166lb | OR 103 | draw 0 | jockey Jack Stenhouse(5) | trainer Syd Hosie (14d 1/5) | headgear - | last run 28 days | form 2U2-03 | MARKET 14.2% | 09:00 median 6.00 | Matchbook 7.00
    DATA: model 7.1% | style Held up (led 3% of runs) | runs in data 8 | last 3: 17 Apr Ayr Hurdle 20.5f Soft 2/9; 23 Oct Cheltenham Hurdle 16.5f Good To Soft 11/11 fig 98; 2 Nov Plumpton Hurdle 16f Good 3/6 fig 107
    DATA for: Best recent form figure 107, 7 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days; Good recent finishing positions
    DATA against: Fell or unseated in 1 of its last 5 jumps runs
- Sea Thrift (hrs_41052375) | 7yo M | 161lb | OR 98 | draw 0 | jockey Robbie David | trainer Daisy Hitchins (14d 0/4) | headgear - | last run 239 days | form F1212- | MARKET 11.4% | 09:00 median 7.50 | Matchbook 8.80
    comment: Sea Thrift's recent form reads well, a second last time out and a winner two starts back, but she returns after 239 days off and carries 161 lb, which makes her hard to fancy.
    DATA: model 18.1% | style Leader (led 63% of runs) | runs in data 4 | last 3: 4 Feb Sedgefield Chase 16.4f Good To Soft 2/6; 2 Mar Southwell Chase 15.8f Soft 1/3; 5 Apr Plumpton Chase 17f Good 2/4
    DATA for: Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Returns from a 239-day break
- Painted Wolf (hrs_29621984) | 8yo G | 165lb | OR 102 | draw 0 | jockey Toby McCain-Mitchell | trainer Ben Case (14d 1/6) | headgear tp (1st time) | wind surgery | last run 46 days | form 5P21-4 | MARKET 10.6% | 09:00 median 8.00 | Matchbook 9.40
    comment: Painted Wolf won two starts back and was second the run before, a solid recent profile, and he has run over today's trip and going before. A fourth last time out and 46 days off are the main worries, with 165 lb to carry.
    DATA: model 13.0% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 13 Mar Fakenham Hurdle 20f Good To Soft 2/4; 6 Apr Fakenham Hurdle 20f Good 1/7; 15 Oct Fontwell Hurdle 21.5f Good To Soft 4/6 fig 90
    DATA for: Has won at this trip or further; Good recent finishing positions; First-time headgear
    DATA against: Best recent form figure 90, 10 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Last-run finishing speed -2.8% vs that field (faded); Pulled up in 1 of its last 5 jumps runs; First run over fences in our data
- Birdman Bob (hrs_27315750) | 9yo G | 156lb | OR 93 | draw 0 | jockey Chad Bament | trainer Andy Irvine (14d 0/3) | headgear p | last run 364 days | form 2P/12- | MARKET 8.8% | 09:00 median 10.00 | Matchbook 11.00
    comment: Birdman Bob has shown a lot lately, with a second last time out and a winner two starts back, and he has run over today's trip and going.
    DATA: model 10.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 93, 8 lb below field average; Returns from a 364-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Alright Dai (hrs_33081741) | 8yo G | 165lb | OR 102 | draw 0 | jockey Harriet Tucker(3) | trainer Neil Mulholland (14d 0/14) | headgear p | last run 33 days | form 133-46 | MARKET 6.8% | 09:00 median 13.00 | Matchbook 14.50
    comment: Alright Dai has been consistent, with a third four starts back and a third three starts back, but he has slipped to a fourth two starts back and a sixth last time out.
    DATA: model 9.2% | style Held up (led 8% of runs) | runs in data 5 | last 3: 27 Mar Fontwell Chase 19.5f Good To Soft 3/8; 1 Oct Southwell Chase 24.3f Good 4/4; 28 Oct Newton Abbot Chase 21f Good To Soft 6/6 fig 98
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs

## 1:15 Plumpton | race_id rac_32306011803 | Theo's Charm Memorial Novices' Hurdle Race (GBB Race)
Hurdle | Class 4 | 1m7f207y | going Good To Soft | Turf | 9 runners | rating band - | age 4yo+
DATA pace: Even - Two likely leaders (L'Aurige, Orchard). A fair, even gallop is most likely.
- L'Aurige (hrs_52055458) | 5yo G | 154lb | OR - | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 2/12) | headgear - | last run 260 days | form P/214- | MARKET 31.9% | 09:00 median 2.75 | Matchbook 2.84
    DATA: model 15.7% | style Leader (led 57% of runs) | runs in data 1 | last 3: 15 Mar Chepstow NH Flat 16.1f Soft 4/8
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Returns from a 260-day break; Lightly raced: 1 run in our data, so the model has little to go on
- The Lightmaker (hrs_53081553) | 5yo G | 154lb | OR - | draw 0 | jockey Paul O'Brien | trainer Dan Horsford (14d 2/3) | headgear - | last run 26 days | form 23-2 | MARKET 31.3% | 09:00 median 2.75 | Matchbook 2.94
    DATA: model 18.0% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 5 Mar Wincanton NH Flat 15.2f Good To Soft 3/12; 4 Nov Chepstow Hurdle 16f Good To Soft 2/12 fig 102
    DATA for: Good recent finishing positions
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- So Alex (hrs_51650235) | 4yo G | 154lb | OR - | draw 0 | jockey Jonathan Burke | trainer James Owen (14d 5/41) | headgear - | last run 51 days | form - | MARKET 11.8% | 09:00 median 7.50 | Matchbook 7.80
    DATA: model 8.7% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 3 Jul Sandown Flat 14f Good 5/8; 18 Aug Wolverhampton Flat 14f Standard UR/9; 10 Oct Southwell Flat 14.1f Standard 4/7
    DATA against: First run over hurdles in our data
- Raulin (hrs_44384480) | 4yo G | 154lb | OR 107 | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 4/28) | headgear b (1st time) | last run 27 days | form 22 | MARKET 9.7% | 09:00 median 8.00 | Matchbook 10.50
    DATA: model 15.6% | style Prominent (led 29% of runs) | runs in data 8 | last 3: 24 Aug Windsor Flat 11.4f Good To Firm 7/7; 20 Sep Plumpton Hurdle 15.9f Good 2/3; 3 Nov Lingfield Hurdle 16f Good 2/11 fig 112
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions; First-time headgear
- The Green Mile (hrs_45126095) | 4yo G | 154lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Neil Mulholland (14d 0/14) | headgear h | last run 69 days | form /- | MARKET 5.1% | 09:00 median 15.00 | Matchbook 20.00
    DATA: model 8.0% | style Held up (led 4% of runs) | runs in data 6 | last 3: 29 Jun Kempton Flat 11f Standard To Slow 1/12; 12 Aug Kempton Flat 12f Standard To Slow 7/12; 22 Sep Southwell Flat 12.1f Standard 10/10
    DATA against: Trainer 0 wins from 14 runs, last 14 days; Last-run finishing speed -8.5% vs that field (faded); First run over hurdles in our data
- Look Back Smiling (hrs_30245845) | 6yo G | 154lb | OR - | draw 0 | jockey Richie McLernon | trainer Neil Mulholland (14d 0/14) | headgear - | last run 26 days | form /- | MARKET 3.6% | 09:00 median 23.00 | Matchbook 30.00
    DATA: model 16.1% | style Held up (led 4% of runs) | runs in data 9 | last 3: 21 Sep Wolverhampton Flat 9.5f Standard 6/11; 29 Oct Bath Flat 8f Soft 1/14 fig 78; 4 Nov Nottingham Flat 8.5f Soft 3/15 fig 67
    DATA for: Last-run finishing speed +5.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 14 runs, last 14 days; First run over hurdles in our data
- Masked Mistress (hrs_47773817) | 5yo M | 147lb | OR - | draw 0 | jockey Adam Wedge | trainer Jim & Suzi Best (14d 0/3) | headgear - | last run 283 days | form 11034- | MARKET 3.5% | 09:00 median 20.00 | Matchbook 32.00
    DATA: model 1.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 18 Jan Fakenham Hurdle 20f Good To Soft 4/7; 12 Feb Lingfield Flat 10f Standard 4/4; 20 Feb Southwell Flat 12.1f Standard 11/13
    DATA against: Returns from a 283-day break
- Orchard (hrs_44199162) | 4yo G | 154lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Warren Greatrex (14d 6/24) | headgear h | last run 15 days | form P | MARKET 1.9% | 09:00 median 34.00 | Matchbook 70.00
    DATA: model 8.4% | style Leader (led 38% of runs) | runs in data 6 | last 3: 22 Aug Lingfield Flat 10f Standard 1/9; 7 Oct Nottingham Flat 10.2f Good To Soft 5/13; 15 Nov Fontwell Hurdle 17.5f Soft PU/13
    DATA for: Trainer 25% wins (6/24), last 14 days
    DATA against: Pulled up in 1 of its last 1 jumps runs
- Monrocco Moonlight (hrs_34166776) | 7yo G | 154lb | OR - | draw 0 | jockey David Bass | trainer Lawney Hill (14d 0/1) | headgear ht (1st time) | last run 198 days | form 12P-14 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 110.00
    DATA: model 7.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Returns from a 198-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 1:45 Plumpton | race_id rac_32306009866 | Extech Cloud Managed IT & T Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m4f116y | going Good To Soft | Turf | 10 runners | rating band - | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Le Cold Grey, Mint Approved, Scotto). A contested lead should set things up for horses coming from behind.
- Bailly's Comet (hrs_56559419) | 4yo G | 157lb | OR - | draw 0 | jockey Rex Dingle | trainer Anthony Honeyball (14d 1/15) | headgear - | last run 28 days | form 139-2 | MARKET 24.2% | 09:00 median 3.50 | Matchbook 3.80 | CHECK (skip line 3.32)
    DATA: model 16.9% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 1 Jan Cheltenham NH Flat 16.8f Good 3/16; 21 Mar Newbury NH Flat 16.3f Good To Soft 9/20; 2 Nov Plumpton Hurdle 20.5f Good 2/7 fig 113
    DATA for: Best recent form figure 113, 8 lb above field average; Last-run finishing speed +7.2% vs that field (finished strongly); Good recent finishing positions
- Mint Approved (hrs_42880768) | 6yo G | 158lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Jamie Moore & Josh Moore (14d 4/28) | headgear - | last run 22 days | form 1221-3 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 6.00
    DATA: model 12.0% | style Leader (led 54% of runs) | runs in data 3 | last 3: 9 Mar Plumpton NH Flat 17.8f Good To Soft 2/7; 6 Apr Plumpton NH Flat 17.8f Good 1/4; 8 Nov Sandown Hurdle 16f Good 3/7 fig 100
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 100, 5 lb below field average; Pace: likely to be taken on for the lead
- A Real Banter (hrs_49974414) | 5yo G | 158lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/21) | headgear t (1st time) | wind surgery | last run 372 days | form F/2- | MARKET 14.7% | 09:00 median 5.50 | Matchbook 6.60
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 29% wins (6/21), last 14 days; First-time headgear
    DATA against: Returns from a 372-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Le Cold Grey (hrs_58196488) | 5yo G | 158lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 6/34) | headgear - | wind surgery | last run 28 days | form 32-3 | MARKET 14.4% | 09:00 median 5.00 | Matchbook 7.40
    DATA: model 14.0% | style Leader (led 38% of runs) | runs in data 3 | last 3: 19 Jan Lingfield NH Flat 16f Soft 3/6; 5 Mar Wincanton NH Flat 15.2f Good To Soft 2/12; 2 Nov Plumpton Hurdle 20.5f Good 3/7 fig 109
    DATA for: Last-run finishing speed +5.9% vs that field (finished strongly); Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Scotto (hrs_64779799) | 5yo G | 158lb | OR - | draw 0 | jockey Jonathan Burke | trainer James Owen (14d 5/41) | headgear t | last run 33 days | form 113 | MARKET 12.0% | 09:00 median 7.00 | Matchbook 8.00
    DATA: model 15.4% | style Leader (led 29% of runs) | runs in data 3 | last 3: 26 May Plumpton NH Flat 17.8f Good 1/6; 19 Jun Market Rasen NH Flat 16.6f Good 1/6; 28 Oct Huntingdon Hurdle 19.5f Good 3/6 fig 110
    DATA for: Best recent form figure 110, 5 lb above field average; Good recent finishing positions
    DATA against: Pace: likely to be taken on for the lead
- Ben Cruachan (hrs_40353474) | 7yo G | 158lb | OR - | draw 0 | jockey Ben Jones | trainer Philip Hobbs & Johnson White (14d 3/18) | headgear - | last run 40 days | form 3-6 | MARKET 8.8% | 09:00 median 9.50 | Matchbook 10.50
    DATA: model 12.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 21 Oct Fontwell Hurdle 19f Soft 6/11 fig 99
    DATA against: Best recent form figure 99, 6 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Geissler (hrs_17394943006) | 4yo G | 157lb | OR - | draw 0 | jockey Nico de Boinville | trainer Nicky Henderson (14d 3/26) | headgear h | last run 25 days | form 54-6 | MARKET 7.2% | 09:00 median 12.00 | Matchbook 13.00
    DATA: model 9.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 5 Nov Newbury NH Flat 16.5f Good To Soft 6/11 fig 103
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Squib (hrs_61910688) | 4yo G | 157lb | OR - | draw 0 | jockey Will Featherstone(7) | trainer Joe Tizzard (14d 10/31) | headgear - | last run 26 days | form 9-6P | MARKET 1.4% | 09:00 median 34.00 | Matchbook 210.00
    DATA: model 2.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 22 Feb Hereford NH Flat 16.2f Soft 9/10; 17 Oct Newton Abbot Hurdle 17f Good 6/8; 4 Nov Chepstow Hurdle 16f Good To Soft PU/12
    DATA for: Trainer 32% wins (10/31), last 14 days; Pace: a contested lead should suit its hold-up style
    DATA against: Poor recent finishing positions; Pulled up in 1 of its last 2 jumps runs
- Tommy Tipa (hrs_63680477) | 5yo G | 158lb | OR - | draw 0 | jockey Charlie Hammond | trainer Sara Bradstock (14d 0/1) | headgear - | last run 33 days | form 55 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 180.00
    DATA: model 7.2% | style Held up (led 5% of runs) | runs in data 2 | last 3: 6 May Fontwell NH Flat 17.7f Good 5/9; 28 Oct Huntingdon NH Flat 16f Good 5/9 fig 103
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Horethorne (hrs_63390236) | 4yo G | 157lb | OR - | draw 0 | jockey Freddie Gingell | trainer Joe Tizzard (14d 10/31) | headgear - | last run 26 days | form 3-078 | MARKET 0.5% | 09:00 median 151.00 | Matchbook 600.00
    DATA: model 2.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 14 May Fontwell NH Flat 17.7f Good 10/12; 17 Oct Newton Abbot Hurdle 17f Good 7/8; 4 Nov Chepstow Hurdle 16f Good To Soft 8/13
    DATA for: Trainer 32% wins (10/31), last 14 days
    DATA against: Last-run finishing speed -5.9% vs that field (faded); Poor recent finishing positions

## 2:20 Plumpton | race_id rac_32306013740 | Tysers Handicap Hurdle Race
Hurdle | Class 3 | 2m4f116y | going Good To Soft | Turf | 9 runners | rating band 0-125 | age 3yo+
DATA pace: Lone leader - Goodwin is the only habitual front-runner and may be allowed an easy lead.
- Zarakerjack (hrs_49821576) | 4yo G | 145lb | OR 102 | draw 0 | jockey Freddie Mitchell(3) | trainer Jamie Moore & Josh Moore (14d 4/28) | headgear - | last run 16 days | form 23P-13 | MARKET 21.1% | 09:00 median 4.30 | Matchbook 4.30 | CHECK (skip line 4.08)
    comment: Zarakerjack was third last time out and a winner two starts back, but a pulled up three starts back shows his form can fall apart, and he carries 145 lb off 102.
    DATA: model 10.1% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 27 Sep Epsom Downs Flat 12f Good 1/13; 5 Nov Newbury Hurdle 16.5f Good To Soft 1/16 fig 103; 14 Nov Windsor Hurdle 16f Good 3/10 fig 103
    DATA for: Good recent finishing positions; Carries 15 lb less than average
    DATA against: Best recent form figure 103, 6 lb below field average; Official rating 102, 14 lb below field average; Pulled up in 1 of its last 3 jumps runs
- Moon Over America (hrs_41052102) | 6yo G | 160lb | OR 116 | draw 0 | jockey Sam Twiston-Davies | trainer Nigel & Willy Twiston-Davies (14d 2/19) | headgear - | last run 23 days | form 12/1-2 | MARKET 18.7% | 09:00 median 4.50 | Matchbook 5.20
    comment: The one risk is the 160 lb he carries, a big burden off an official mark of 116.
    DATA: model 12.9% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 7 Nov Kelso Hurdle 21f Good 2/11 fig 113
    DATA for: Best recent form figure 113, 4 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Mr Jukebox (hrs_51273327) | 5yo G | 163lb | OR 119 | draw 0 | jockey Caoilin Quinn | trainer Warren Greatrex (14d 6/24) | headgear - | last run 18 days | form 3812-1 | MARKET 15.3% | 09:00 median 5.50 | Matchbook 6.40
    comment: Mr Jukebox arrives in cracking form, a winner last time out, a second two starts back and a winner three starts back, fresh from an 18-day break and with experience of today's trip and going.
    DATA: model 24.2% | style Held up (led 3% of runs) | runs in data 6 | last 3: 17 Apr Exeter Hurdle 18.5f Good 1/10; 24 Apr Perth Hurdle 20.2f Good 2/10; 12 Nov Hereford Hurdle 21.5f Good To Firm 1/7 fig 111
    DATA for: Trainer 25% wins (6/24), last 14 days; Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights)
- Talakan (hrs_47743689) | 4yo G | 159lb | OR 116 | draw 0 | jockey Kevin Brogan | trainer Toby Lawes (14d 0/3) | headgear - | wind surgery | last run 219 days | form 3227- | MARKET 11.9% | 09:00 median 7.00 | Matchbook 8.20
    comment: The main risk is a 219-day absence, which leaves fitness a question under 159 lb.
    DATA: model 9.6% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 4 Feb Ludlow Hurdle 15.8f Soft 2/8; 8 Mar Warwick Hurdle 16f Good To Soft 2/11; 25 Apr Sandown Hurdle 16f Good 7/15
    DATA for: Good recent finishing positions
    DATA against: Returns from a 219-day break
- Moab (hrs_32808923) | 6yo G | 153lb | OR 109 | draw 0 | jockey Paul O'Brien | trainer Henrietta C Knight (14d 1/11) | headgear - | last run 22 days | form 43-132 | MARKET 10.6% | 09:00 median 8.00 | Matchbook 9.20
    comment: Moab arrives in solid nick, second last time out, third two starts back, and a winner three starts back, and he has run over today's trip and going before after 22 days off.
    DATA: model 9.1% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 29 Sep Bath Flat 13.1f Good To Firm 5/13; 15 Oct Fontwell Hurdle 19f Good To Soft 3/5 fig 108; 8 Nov Sandown Hurdle 20f Good 2/6 fig 110
    DATA for: Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 109, 7 lb below field average
- Aj's Diamond (hrs_50123500) | 6yo M | 159lb | OR 115 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 2/12) | headgear h | last run 239 days | form 46312- | MARKET 9.3% | 09:00 median 8.25 | Matchbook 11.50
    comment: Aj's Diamond has sound recent form, a second last time out and a win two starts back, but 239 days off is a long layoff and 159 lb is a hefty burden.
    DATA: model 9.1% | style Held up (led 4% of runs) | runs in data 5 | last 3: 25 Feb Wincanton Hurdle 15.2f Good To Soft 3/18; 26 Mar Warwick Hurdle 16f Good 1/6; 5 Apr Plumpton Hurdle 15.9f Good 2/14
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 239-day break
- Caspari (hrs_59551331) | 5yo G | 168lb | OR 124 | draw 0 | jockey Bryan Carver | trainer Harry Fry (14d 2/9) | headgear - | last run 252 days | form 011- | MARKET 6.8% | 09:00 median 12.00 | Matchbook 15.50
    comment: The one concern is a 252-day absence, so fitness is the question.
    DATA: model 12.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 1 Mar Huntingdon Hurdle 15.8f Good To Soft 1/7; 23 Mar Kempton Hurdle 21f Good 1/5
    DATA for: Official rating 124, 8 lb above field average; Trainer 22% wins (2/9), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 8 lb more than average; Returns from a 252-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Goodwin (hrs_32733505) | 8yo G | 163lb | OR 119 | draw 0 | jockey Tom Cannon | trainer Chris Gordon (14d 2/12) | headgear v | last run 28 days | form 81-350 | MARKET 4.2% | 09:00 median 21.00 | Matchbook 24.00
    comment: Goodwin has a win and a third in his last five starts, and he has run over today's trip and on this going before.
    DATA: model 4.4% | style Leader (led 63% of runs) | runs in data 7 | last 3: 26 May Plumpton Hurdle 20.5f Good 3/4; 15 Oct Fontwell Hurdle 19f Good To Soft 5/5 fig 108; 2 Nov Plumpton Hurdle 20.5f Good 11/12
    DATA for: Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Last-run finishing speed -6.0% vs that field (faded)
- Tankardstown Diva (hrs_35055027) | 7yo M | 168lb | OR 124 | draw 0 | jockey Jack Andrews | trainer Tom Ellis (14d 0/12) | headgear - | last run 254 days | form 2F116- | MARKET 2.1% | 09:00 median 41.00 | Matchbook 50.00
    comment: Tankardstown Diva won two starts back and three starts back, but a sixth last time out and a 254-day absence temper the appeal.
    DATA: model 8.6% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 26 Jan Plumpton Hurdle 25f Soft 1/5; 26 Feb Ludlow Hurdle 23.8f Good To Soft 1/6; 21 Mar Kelso Hurdle 24.5f Good To Soft 6/9
    DATA for: Official rating 124, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Carries 8 lb more than average; Returns from a 254-day break

## 2:50 Plumpton | race_id rac_32306015677 | Southern Cranes Platforms Handicap Steeple Chase (GBB Race)
Chase | Class 4 | 2m0f219y | going Good To Soft | Turf | 7 runners | rating band 0-110 | age 4yo+
DATA pace: Lone leader - Sanitiser is the only habitual front-runner and may be allowed an easy lead.
- Walk In The West (hrs_47685008) | 5yo G | 154lb | OR 96 | draw 0 | jockey Sam Twiston-Davies | trainer Anthony Honeyball (14d 1/15) | headgear t | last run 28 days | form P26-41 | MARKET 24.0% | 09:00 median 3.75 | Matchbook 3.95 | CHECK (skip line 3.56)
    comment: Winning last time out is a plus, and he has run over today's trip after 28 days off, but a fourth and a sixth before that, plus a pulled up five starts back, make him hard to fancy.
    DATA: model 16.1% | style Held up (led 3% of runs) | runs in data 4 | last 3: 1 Apr Wincanton Hurdle 19.8f Good 6/11; 5 May Ffos Las Hurdle 15.8f Good 4/12; 2 Nov Plumpton Chase 20f Good 1/9 fig 91
    DATA for: Last-run finishing speed +6.3% vs that field (finished strongly); Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 91, 10 lb below field average; Official rating 96, 8 lb below field average
- Superstylin (hrs_24206119) | 9yo G | 169lb | OR 111 | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 2/12) | headgear t | last run 27 days | form 2122-1 | MARKET 19.4% | 09:00 median 4.50 | Matchbook 5.00
    comment: Superstylin arrives in cracking form, a winner last time out and a second two starts back, with two wins and three seconds in his last five outings, and he has run over today's trip and going before. The single risk is his 169 lb burden, a hefty weight to carry off an official mark of 111.
    DATA: model 24.4% | style Held up (led 8% of runs) | runs in data 5 | last 3: 5 Apr Plumpton Chase 19.8f Good 2/4; 24 Apr Fontwell Hurdle 19.1f Good 2/12; 3 Nov Lingfield Chase 16f Good 1/8 fig 111
    DATA for: Best recent form figure 111, 10 lb above field average; Official rating 111, 7 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Aged 9, older than most of this field
- Away For The Night (hrs_47684994) | 7yo G | 162lb | OR 104 | draw 0 | jockey Bryan Carver | trainer Alex Hales (14d 0/8) | headgear - | last run 27 days | form 21-213 | MARKET 19.3% | 09:00 median 4.50 | Matchbook 5.00
    comment: Away For The Night arrives in cracking order, third last time out after a win two starts back and another four starts back, never out of the first three in his last five. He has run over today's trip and going, though 162 lb is a hefty burden.
    DATA: model 21.6% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 5 May Hereford Chase 16f Good 2/9; 12 Oct Worcester Chase 16.5f Good To Soft 1/9; 3 Nov Lingfield Chase 16f Good 3/8 fig 107
    DATA for: Best recent form figure 107, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Reteti (hrs_30850470) | 6yo G | 159lb | OR 101 | draw 0 | jockey Marc Goldstein | trainer Sheena West (14d 0/2) | headgear - | last run 14 days | form 213344 | MARKET 14.1% | 09:00 median 6.00 | Matchbook 7.20
    comment: Reteti has been consistent, finishing fourth last time out, another fourth two starts back and a third three starts back, and he returns fresh enough after 14 days.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 17 Oct Newton Abbot Chase 16.5f Good 3/5 fig 101; 3 Nov Lingfield Chase 16f Good 4/8 fig 104; 16 Nov Plumpton Chase 17f Good 4/6 fig 102
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Our Amigo (hrs_51558269) | 6yo G | 164lb | OR 106 | draw 0 | jockey Tabitha Worsley | trainer Nick Gifford (14d 1/5) | headgear - | last run 27 days | form /356-5 | MARKET 8.7% | 09:00 median 10.00 | Matchbook 11.50
    comment: The risk is a winless run, with a fifth last time out and a sixth before that, while he also carries 164 lb.
    DATA: model 12.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 16 Mar Plumpton Hurdle 20.5f Good To Soft 6/8; 3 Nov Lingfield Hurdle 16f Good 5/11 fig 98
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on; First run over fences in our data
- Sanitiser (hrs_24386236) | 7yo G | 159lb | OR 101 | draw 0 | jockey Cian Murphy(10) | trainer Jamie Moore & Josh Moore (14d 4/28) | headgear v | last run 24 days | form 1123-4 | MARKET 8.0% | 09:00 median 11.00 | Matchbook 12.00
    comment: Sanitiser has slipped from a win to a second, a third and a fourth in his last four outings, and he now carries 159 lb off an official mark of 101, which makes him hard to fancy.
    DATA: model 8.9% | style Prominent (led 54% of runs) | runs in data 7 | last 3: 5 Apr Plumpton Chase 19.8f Good 3/4; 19 Oct Bath Flat 17f Good To Soft 11/11; 6 Nov Fontwell Chase 19.5f Good To Soft 4/6 fig 94
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 94, 7 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Martin's Denuo (hrs_54678442) | 4yo G | 156lb | OR 106 | draw 0 | jockey Rian Corcoran(5) | trainer David Pipe (14d 3/23) | headgear ht | wind surgery | last run 66 days | form 11142P | MARKET 6.5% | 09:00 median 13.00 | Matchbook 16.00
    comment: Three wins in his last six starts shows he has plenty of ability, and he has run over today's trip, but he was pulled up last time out and returns after 66 days off.
    DATA: model 6.8% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 28 Aug Fontwell Chase 17.8f Good 4/6; 6 Sep Fontwell Chase 21.6f Good 2/3; 25 Sep Worcester Chase 20f Good PU/12
    DATA against: Pulled up in 1 of its last 3 jumps runs

## 3:20 Plumpton | race_id rac_32306017614 | Extech Cloud Managed IT & T Open National Hunt Flat Race (Category 2 Elimination) (GBB Race)
NH Flat | Class 5 | 2m1f169y | going Good To Soft | Turf | 7 runners | rating band - | age 4-5yo
DATA pace: Unclear - Running styles known for only 3 of 7 runners.
- Bielle Biarrey (hrs_17395096327) | 4yo G | 156lb | OR - | draw 0 | jockey Sam Twiston-Davies | trainer Paul Nicholls (14d 6/34) | headgear - | last run 219 days | form F- | MARKET 35.6% | 09:00 median 2.38 | Matchbook 2.70
    comment: Unexposed gelding with just one recent start, which ended in a fall last time out, so he returns after 219 days off with plenty to prove and scope for improvement. He carries 156 lb and remains yet to win in recent form.
    DATA: model 13.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 219-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Sea Glorya (hrs_17393251260) | 4yo G | 156lb | OR - | draw 0 | jockey Freddie Gordon | trainer Chris Gordon (14d 2/12) | headgear - | last run 44 days | form 4-4 | MARKET 18.2% | 09:00 median 4.50 | Matchbook 5.50
    comment: The main risk is that he's yet to win in his last two starts and carries 156 lb after 44 days off.
    DATA: model 25.9% | style Leader (led 57% of runs) | runs in data 1 | last 3: 17 Oct Newton Abbot NH Flat 17f Good 4/7 fig 101
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Hollywood Nights (hrs_17395097370) | 4yo G | 156lb | OR - | draw 0 | jockey Tom Cannon | trainer Nick Gifford (14d 1/5) | headgear - | last run 205 days | form 1 | MARKET 15.9% | 09:00 median 5.60 | Matchbook 6.00
    comment: Unexposed gelding who won his only recent start, and he returns after 205 days off with 156 lb on his back. Lightly raced and open to improvement, though the long absence adds a question over fitness.
    DATA: model 13.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Returns from a 205-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Masked Diamond (hrs_17395108843) | 4yo G | 156lb | OR - | draw 0 | jockey Rex Dingle | trainer Ben Clarke (14d 0/3) | headgear - | last run 190 days | form F2 | MARKET 12.4% | 09:00 median 7.00 | Matchbook 8.00
    comment: Lightly raced and unexposed, Masked Diamond filled the runner-up spot last time out, after a fall two starts back, so there could be more to come. He returns after 190 days off and is yet to win in his last two starts, carrying 156 lb.
    DATA: model 13.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 190-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Motivaspeed Essef (hrs_17393553730) | 4yo G | 156lb | OR - | draw 0 | jockey Adam Wedge | trainer Mrs C. Williams (14d 1/25) | headgear - | last run 50 days | form 5 | MARKET 11.2% | 09:00 median 8.00 | Matchbook 8.80
    comment: The 156 lb burden and a stable out of sorts are the concerns.
    DATA: model 8.2% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 11 Oct Chepstow NH Flat 16.1f Good To Soft 5/6
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Cheese (hrs_61874463) | 5yo M | 149lb | OR - | draw 0 | jockey Freddie Mitchell(3) | trainer Laura Mongan (14d 0/3) | headgear - | last run 27 days | form 6-3 | MARKET 4.7% | 09:00 median 15.00 | Matchbook 26.00
    comment: Cheese arrives in decent order after a third last time out, a sixth two starts back, and she has run over today's trip, so a strong threat on 27 days' rest. The risk is that she is still winless in her last two starts and shoulders 149 lb.
    DATA: model 12.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 19 Apr Plumpton NH Flat 17.8f Good 6/7; 3 Nov Lingfield NH Flat 16f Standard / Slow 3/8 fig 97
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Jack Dandy (hrs_17394539365) | 4yo G | 156lb | OR - | draw 0 | jockey Richie McLernon | trainer Jim & Suzi Best (14d 0/3) | headgear - | last run 218 days | form 35P- | MARKET 2.0% | 09:00 median 41.00 | Matchbook 55.00
    comment: Jack Dandy is unexposed and open to improvement, though he was pulled up last time out after a fifth two starts back and a third three starts back, and he returns from 218 days off. He is yet to win in his last three starts and carries 156 lb.
    DATA: model 13.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 218-day break; Lightly raced: 0 runs in our data, so the model has little to go on
