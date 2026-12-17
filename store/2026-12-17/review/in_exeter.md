# Card review packet: Exeter, 2026-12-17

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
{"meeting": "exeter", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 12:45 Exeter | race_id rac_32307819024 | PricedUp Boosted Prices Daily 'Chasing Excellence' Mares' Novices' Steeple Chase (GBB Race)
Chase | Class 3 | 2m1f109y | going Good | Turf | 3 runners | rating band - | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- A Path To Ronda (hrs_48499402) | 6yo M | 156lb | OR 125 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/20) | headgear p (1st time) | last run 256 days | form 23317- | MARKET 55.6% | 09:00 median 1.67 | Matchbook 1.72
    DATA: model 43.1% | style Held up (led 5% of runs) | runs in data 3 | last 3: 7 Feb Warwick Hurdle 19f Heavy 3/9; 28 Feb Kelso Hurdle 16.2f Good To Soft 1/8; 5 Apr Fairyhouse Hurdle 20f Yielding To Soft 7/11
    DATA for: Official rating 125, 13 lb above field average; Trainer 30% wins (6/20), last 14 days; Good recent finishing positions; First-time headgear
    DATA against: Returns from a 256-day break; First run over fences in our data; Pace: steady gallop likely, hard to come from off the pace
- Star Walking (hrs_34859685) | 7yo M | 156lb | OR 123 | draw 0 | jockey Jonathan Burke | trainer Harry Fry (14d 1/7) | headgear t | wind surgery | last run 13 days | form 21P2-2 | MARKET 41.8% | 09:00 median 2.20 | Matchbook 2.34
    DATA: model 29.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 21 Mar Kelso Hurdle 24.5f Good To Soft PU/9; 24 Apr Chepstow Hurdle 23.6f Good 2/4; 4 Dec Exeter Chase 17.5f Good 2/3 fig 115
    DATA for: Official rating 123, 11 lb above field average
    DATA against: Pulled up in 1 of its last 3 jumps runs
- Glance At Me (hrs_29091419) | 8yo M | 162lb | OR 87 | draw 0 | jockey Dillon Butler(10) | trainer Andrew Martin (14d 0/1) | headgear - | last run 61 days | form P/99P1 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 55.00
    DATA: model 27.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 26 Sep Market Rasen Hurdle 18.6f Good 9/11; 8 Oct Market Rasen Chase 19.2f Good PU/6; 17 Oct Stratford Chase 17f Good 1/4 fig 81
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Has won at this trip or further
    DATA against: Official rating 87, 25 lb below field average; Pulled up in 1 of its last 4 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 1:15 Exeter | race_id rac_32307815150 | PricedUp Bet Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m161y | going Good | Turf | 12 runners | rating band - | age 4yo+
DATA pace: Lone leader - Frenati is the only habitual front-runner and may be allowed an easy lead.
- Quickkick (hrs_49578214) | 5yo G | 158lb | OR 116 | draw 0 | jockey Sean Houlihan | trainer Philip Hobbs & Johnson White (14d 3/19) | headgear h | last run 29 days | form 431-22 | MARKET 52.7% | 09:00 median 1.62 | Matchbook 1.70
    DATA: model 31.9% | style Held up (led 8% of runs) | runs in data 5 | last 3: 14 Apr Newton Abbot NH Flat 16.8f Good 1/8; 22 Oct Ffos Las Hurdle 16f Soft 2/11 fig 108; 18 Nov Ffos Las Hurdle 16f Good To Soft 2/7 fig 114
    DATA for: Best recent form figure 114, 16 lb above field average; Has won at this trip or further; Good recent finishing positions
- Out In de Wild (hrs_52495779) | 5yo G | 158lb | OR - | draw 0 | jockey Jonathan Burke | trainer Alan King (14d 1/22) | headgear - | wind surgery | last run 39 days | form 2-2 | MARKET 26.8% | 09:00 median 2.75 | Matchbook 3.75
    DATA: model 16.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 8 Nov Sandown NH Flat 16f Good To Soft 2/6 fig 112
    DATA for: Best recent form figure 112, 14 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Wild Wescht (hrs_17395223573) | 6yo G | 158lb | OR - | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 3/27) | headgear - | last run 13 days | form 44/26 | MARKET 9.4% | 09:00 median 8.00 | Matchbook 11.00
    DATA: model 4.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 10 Nov Lingfield Hurdle 19.5f Good 2/5 fig 105; 4 Dec Exeter Hurdle 16.5f Good 6/14 fig 107
    DATA for: Best recent form figure 107, 9 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Tythingman (hrs_61910674) | 4yo G | 158lb | OR - | draw 0 | jockey Freddie Gingell | trainer Joe Tizzard (14d 3/27) | headgear - | wind surgery | last run 21 days | form 1-05 | MARKET 2.9% | 09:00 median 23.00 | Matchbook 42.00
    DATA: model 10.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Feb Hereford NH Flat 16.2f Soft 1/10; 24 Oct Cheltenham NH Flat 16.5f Good To Soft 10/10; 26 Nov Lingfield Hurdle 16f Good 5/8 fig 85
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 85, 13 lb below field average
- Mr Tambourine (hrs_63103593) | 4yo G | 158lb | OR - | draw 0 | jockey Robert Dunne | trainer Mickey Bowen (14d 0/12) | headgear - | last run 228 days | form 4F- | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Returns from a 228-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Frenati (hrs_59150574) | 4yo F | 151lb | OR - | draw 0 | jockey Chad Bament(5) | trainer Anthony Honeyball (14d 2/20) | headgear - | last run 190 days | form 812-F5 | MARKET 1.9% | 09:00 median 41.00 | Matchbook 55.00
    DATA: model 7.4% | style Prominent (led 43% of runs) | runs in data 4 | last 3: 4 Apr Newton Abbot NH Flat 16.8f Good 2/12; 27 May Newton Abbot Hurdle 16.8f Good F/10; 10 Jun Fontwell Hurdle 19.1f Good 5/6
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -2.5% vs that field (faded); Returns from a 190-day break; Fell or unseated in 1 of its last 2 jumps runs
- Intrastellar (hrs_61242566) | 5yo G | 158lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Jonjo & A.J. O'Neill (14d 2/31) | headgear h | last run 21 days | form 7 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 190.00
    DATA: model 3.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 26 Nov Lingfield Hurdle 16f Good 7/8 fig 74
    DATA against: Best recent form figure 74, 24 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Triple Edge (hrs_62235824) | 4yo G | 158lb | OR - | draw 0 | jockey Conor Ring | trainer Chester Williams (14d 2/6) | headgear - | last run 28 days | form 84-68 | MARKET 0.9% | 09:00 median 101.00 | Matchbook 160.00
    DATA: model 3.1% | style Midfield (led 23% of runs) | runs in data 4 | last 3: 7 Apr Exeter NH Flat 16.7f Good 4/6; 8 Nov Sandown Hurdle 16f Good 6/7; 19 Nov Warwick Hurdle 16f Soft 8/15
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Last-run finishing speed -2.3% vs that field (faded)
- Back The Park (hrs_17397015447) | 4yo G | 158lb | OR - | draw 0 | jockey Liam Harrison | trainer Dean Summersby (14d 0/4) | headgear - | last run 68 days | form 35-42 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 280.00
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Timmie Two (hrs_62393982) | 4yo G | 158lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Ian Chanin (14d 1/3) | headgear - | last run 21 days | form 23-P4 | MARKET 0.7% | 09:00 median 126.00 | Matchbook 200.00
    DATA: model 3.5% | style Held up (led 5% of runs) | runs in data 3 | last 3: 22 Mar Exeter NH Flat 16.7f Good 4/7; 4 Nov Chepstow Hurdle 16f Good To Soft PU/13; 26 Nov Taunton Hurdle 16.5f Good To Firm 4/6
    DATA against: Pulled up in 1 of its last 2 jumps runs
- Maya L'Abeille (hrs_59246936) | 4yo F | 151lb | OR - | draw 0 | jockey James Best | trainer Nigel Hawke (14d 2/10) | headgear - | last run 48 days | form 9-5 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 400.00
    DATA: model 3.3% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 30 Oct Uttoxeter NH Flat 16f Good 5/8 fig 94
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Finisk Wings (hrs_17393890619) | 6yo G | 158lb | OR - | draw 0 | jockey Freddie Gordon | trainer Jimmy Frost (14d 0/3) | headgear - | last run 7 days | form FPF/04 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 400.00
    DATA: model 3.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 4 Dec Exeter Hurdle 16.5f Good 10/14; 10 Dec Taunton Hurdle 16.5f Good To Firm 4/7
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on

## 1:45 Exeter | race_id rac_32307817087 | PricedUp Now With Best Odds Guaranteed Juvenile Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m161y | going Good | Turf | 8 runners | rating band - | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Hotissimo (hrs_17397012318) | 3yo G | 156lb | OR - | draw 0 | jockey Ian Power | trainer Jennie Candlish (14d 5/24) | headgear - | last run 202 days | form - | MARKET 28.0% | 09:00 median 3.00 | Matchbook 3.50 | CHECK (skip line 2.85)
    DATA: model 10.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (5/24), last 14 days
    DATA against: Returns from a 202-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Electric Gambler (hrs_65938537) | 3yo G | 156lb | OR - | draw 0 | jockey Benjamin Macey(5) | trainer Jonjo & A.J. O'Neill (14d 2/31) | headgear t | last run 14 days | form 4 | MARKET 19.8% | 09:00 median 4.33 | Matchbook 4.90
    DATA: model 24.1% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 5 Oct Wolverhampton Flat 12.2f Standard 6/11; 26 Oct Kempton (AW) Flat 16f Standard / Slow 1/12 fig 58; 3 Dec Market Rasen Hurdle 16.5f Good To Soft 4/11 fig 89
- Stepanov (hrs_59551359) | 3yo G | 156lb | OR - | draw 0 | jockey Jonathan Burke | trainer Emma Lavelle (14d 1/17) | headgear - | last run 24 days | form 45 | MARKET 17.6% | 09:00 median 5.00 | Matchbook 5.40
    DATA: model 16.4% | style Held up (led 5% of runs) | runs in data 7 | last 3: 17 Jun Hamilton Flat 11.1f Good 2/7; 26 Oct Hereford Hurdle 16f Good To Firm 4/9 fig 90; 23 Nov Kempton Hurdle 16f Good 5/10 fig 89
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Mathoura (hrs_54304586) | 3yo F | 149lb | OR - | draw 0 | jockey Taylor Fisher | trainer Joe Tickle (14d 0/8) | headgear - | last run 24 days | form 4 | MARKET 16.4% | 09:00 median 5.50 | Matchbook 5.70
    DATA: model 9.0% | style Held up (led 4% of runs) | runs in data 7 | last 3: 12 Sep Bath Flat 10.2f Good 3/5; 8 Oct Bath Flat 10.2f Good 4/9; 23 Nov Kempton Hurdle 16f Good 4/10 fig 88
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Diligo (hrs_63422576) | 3yo G | 156lb | OR - | draw 0 | jockey David Bass | trainer Max Comley (14d 0/21) | headgear tp | wind surgery | last run 223 days | form - | MARKET 14.8% | 09:00 median 5.50 | Matchbook 6.80
    DATA: model 22.1% | style Unknown | runs in data 2 | last 3: 9 Apr Gowran Park Flat 9.6f Soft 4/8; 8 May Ballinrobe Flat 12.8f Good To Yielding 3/10
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 21 runs, last 14 days; Returns from a 223-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- Royal Castle (hrs_17395276766) | 3yo G | 156lb | OR - | draw 0 | jockey James Best | trainer Nigel Hawke (14d 2/10) | headgear t (1st time) | last run 25 days | form 64 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 6.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 11 Nov Bangor-on-Dee Hurdle 16.5f Good 6/7; 22 Nov Exeter Hurdle 16.5f Good 4/5
    DATA for: Trainer 20% wins (2/10), last 14 days; First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Kiss For An Angel (hrs_54242657) | 3yo G | 156lb | OR - | draw 0 | jockey Caoilin Quinn | trainer Simon Hodgson (14d 0/5) | headgear - | last run 9 days | form 96 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 200.00
    DATA: model 5.8% | style Held up (led 8% of runs) | runs in data 6 | last 3: 19 Oct Southwell (AW) Flat 8f Standard 13/14 fig 36; 23 Nov Kempton Hurdle 16f Good 9/10; 8 Dec Fontwell Hurdle 17.5f Good To Soft 6/6
    DATA against: Last-run finishing speed -4.7% vs that field (faded); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Mick The Hat (hrs_62549263) | 3yo G | 156lb | OR - | draw 0 | jockey Sean Houlihan | trainer Bernard Llewellyn & Robert Williams (14d 0/3) | headgear p | last run 52 days | form P | MARKET 0.6% | 09:00 median 101.00 | Matchbook 500.00
    DATA: model 5.7% | style Held up (led 4% of runs) | runs in data 9 | last 3: 25 Jul Lingfield Flat 14f Good To Firm 3/4; 21 Sep Ffos Las Flat 10f Soft 8/9; 26 Oct Hereford Hurdle 16f Good To Firm PU/8
    DATA against: Pulled up in 1 of its last 1 jumps runs; Pace: steady gallop likely, hard to come from off the pace

## 2:15 Exeter | race_id rac_32307820961 | PricedUp BOG From 10am 'Christmas Cup' Handicap Steeple Chase (GBB Race)
Chase | Class 3 | 3m0f54y | going Good | Turf | 5 runners | rating band 0-130 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Tommie Beau, Ede'iffs Rock, Muskoka). A contested lead should set things up for horses coming from behind.
- Gyenyame (hrs_22641969) | 8yo G | 157lb | OR 118 | draw 0 | jockey Brendan Powell | trainer Joe Tizzard (14d 3/27) | headgear b | last run 13 days | form 422-23 | MARKET 29.2% | 09:00 median 3.00 | Matchbook 3.35 | CHECK (skip line 2.85)
    comment: Gyenyame arrives in fine heart, third last time out and a second three starts back, with another second four starts back, and he's back quickly after just 13 days.
    DATA: model 16.2% | style Prominent (led 38% of runs) | runs in data 4 | last 3: 24 Mar Taunton Chase 23f Good 2/6; 14 Oct Ffos Las Chase 24f Soft 2/6 fig 119; 4 Dec Exeter Chase 19f Good 3/3 fig 111
    DATA for: Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 4 runs
- Muskoka (hrs_33229329) | 8yo G | 156lb | OR 117 | draw 0 | jockey Liam Harrison | trainer Emma Lavelle (14d 1/17) | headgear v | last run 27 days | form PP-F22 | MARKET 25.4% | 09:00 median 3.50 | Matchbook 3.75
    comment: Muskoka arrives in good heart with a second last time out and another second two starts back, and he has run over today's trip and on this going before. The risk is that he is yet to win in recent form and carries 156 lb, a hefty burden.
    DATA: model 11.6% | style Leader (led 63% of runs) | runs in data 6 | last 3: 12 Oct Worcester Chase 23f Good To Soft F/5; 29 Oct Ffos Las Chase 25.5f Good 2/5 fig 115; 20 Nov Ascot Chase 24f Good 2/9 fig 117
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly)
    DATA against: Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 2 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Charles Ritz (hrs_23274083) | 10yo G | 163lb | OR 124 | draw 0 | jockey Jonathan Burke | trainer Tom George (14d 0/6) | headgear p | last run 37 days | form 1435-1 | MARKET 20.8% | 09:00 median 4.33 | Matchbook 4.70
    comment: The main risk is a 37-day break under a hefty 163 lb, which could blunt his edge.
    DATA: model 19.5% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 14 Mar Kempton Chase 24f Good 3/8; 24 Apr Chepstow Chase 26.2f Good 5/6; 10 Nov Huntingdon Chase 23.5f Good 1/5 fig 126
    DATA for: Best recent form figure 126, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
- Ede'iffs Rock (hrs_34789825) | 8yo M | 161lb | OR 122 | draw 0 | jockey Robbie David(5) | trainer Kathy Turner (14d 1/4) | headgear p | last run 268 days | form /F511- | MARKET 16.8% | 09:00 median 5.50 | Matchbook 5.80
    comment: She has run over today's trip and going before.
    DATA: model 36.4% | style Leader (led 57% of runs) | runs in data 3 | last 3: 12 Jan Hereford Chase 20.9f Soft 5/11; 26 Feb Taunton Chase 23f Good To Soft 1/8; 24 Mar Taunton Chase 23f Good 1/6
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 268-day break; Pace: likely to be taken on for the lead
- Tommie Beau (hrs_20749792) | 11yo G | 166lb | OR 127 | draw 0 | jockey Benjamin Macey(5) | trainer Seamus Mullins (14d 1/7) | headgear p | last run 45 days | form 12415P | MARKET 7.7% | 09:00 median 12.00 | Matchbook 13.00
    DATA: model 16.3% | style Leader (led 83% of runs) | runs in data 8 | last 3: 31 Aug Cartmel Chase 25.5f Good To Soft 1/5; 18 Oct Sedgefield Chase 29f Good 5/7 fig 119; 2 Nov Plumpton Chase 25.5f Good PU/6
    DATA for: Official rating 127, 5 lb above field average; Has won at this trip or further
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Carries 5 lb more than average; Pulled up in 1 of its last 5 jumps runs; Aged 11, older than most of this field; Pace: likely to be taken on for the lead

## 2:45 Exeter | race_id rac_32307822898 | PricedUp Boosts And BOG Handicap Steeple Chase
Chase | Class 5 | 2m3f48y | going Good | Turf | 8 runners | rating band 0-100 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (L'Empire Vert, Mountain Port, Rangatira Jack). A contested lead should set things up for horses coming from behind.
- Universal Secret (hrs_25040813) | 9yo G | 156lb | OR 85 | draw 0 | jockey Robert Dunne | trainer Helen Nelmes (14d 0/1) | headgear tp | last run 26 days | form P12-42 | MARKET 26.8% | 09:00 median 3.25 | Matchbook 3.60 | CHECK (skip line 3.09)
    comment: He has run over today's trip and going before, and 26 days off is no concern.
    DATA: model 21.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 1 Apr Wincanton Chase 20.2f Good 2/7; 16 May Uttoxeter Chase 20.9f Good 4/10; 21 Nov Huntingdon Chase 20f Good 2/9 fig 81
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
- Rangatira Jack (hrs_34637981) | 8yo G | 158lb | OR 87 | draw 0 | jockey Sean Houlihan | trainer Linda Blackford (14d 1/2) | headgear - | last run 14 days | form 4-21F6 | MARKET 17.8% | 09:00 median 5.00 | Matchbook 5.40
    comment: Rangatira Jack was sixth last time out, 14 days ago, after a fall two starts back, though he won three starts back and has run over today's trip and going before.
    DATA: model 12.1% | style Leader (led 29% of runs) | runs in data 7 | last 3: 20 May Warwick Chase 20f Good 1/3; 4 Nov Chepstow Chase 19.5f Good F/8; 3 Dec Wincanton Hurdle 15f Good To Firm 6/6 fig 69
    DATA for: Has won at this trip or further
    DATA against: Recent figures 18 lb below its current mark (looks high in the weights); Last-run finishing speed -4.5% vs that field (faded); Fell or unseated in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Georges Street (hrs_51341724) | 5yo G | 153lb | OR 82 | draw 0 | jockey Chad Bament(5) | trainer Harry Ryall (14d 0/1) | headgear p | last run 45 days | form 59-62P | MARKET 17.1% | 09:00 median 5.00 | Matchbook 5.70
    comment: Georges Street was pulled up last time out and has been without a win in his last five starts, though a second two starts back shows some ability.
    DATA: model 9.6% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 4 May Warwick Hurdle 25f Good 6/8; 27 May Newton Abbot Chase 21f Good 2/5; 2 Nov Plumpton Chase 20f Good PU/9
    DATA for: Carries 6 lb less than average
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs; Pulled up in 1 of its last 5 jumps runs
- Kingcormac (hrs_22856050) | 10yo G | 168lb | OR 97 | draw 0 | jockey Taylor Fisher | trainer Joe Tickle (14d 0/8) | headgear - | last run 260 days | form 73114- | MARKET 14.5% | 09:00 median 6.00 | Matchbook 6.80
    comment: Kingcormac won two starts back and three starts back, then ran a fourth last time out, and he has run over today's trip and going before. The big risk is a 260-day absence, with 168 lb to carry off a mark of 97.
    DATA: model 25.0% | style Held up (led 3% of runs) | runs in data 5 | last 3: 6 Mar Exeter Chase 19.2f Good To Soft 1/11; 18 Mar Hereford Chase 20.9f Good 1/6; 1 Apr Wincanton Chase 20.2f Good 4/7
    DATA for: Official rating 97, 10 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 10 lb more than average; Returns from a 260-day break; Race comments mention jumping mistakes in 2 of its last 5 runs
- Mountain Port (hrs_38002461) | 7yo G | 166lb | OR 95 | draw 0 | jockey Robbie David(5) | trainer Daisy Hitchins (14d 1/3) | headgear ht (1st time) | last run 37 days | form 70-065 | MARKET 8.7% | 09:00 median 10.50 | Matchbook 11.50
    DATA: model 7.8% | style Prominent (led 54% of runs) | runs in data 3 | last 3: 3 Jul Wexford Hurdle 17.2f Good 12/14; 5 Sep Stratford Hurdle 18.7f Good 6/7; 10 Nov Huntingdon Chase 20f Good 5/6
    DATA for: Official rating 95, 8 lb above field average; First-time headgear
    DATA against: Carries 8 lb more than average
- L'Empire Vert (hrs_37757881) | 6yo G | 167lb | OR 96 | draw 0 | jockey Caoilin Quinn | trainer Sheila Lewis (14d 0/6) | headgear t | last run 43 days | form 821-4P | MARKET 6.5% | 09:00 median 13.00 | Matchbook 16.00
    comment: L'Empire Vert showed he can win when successful three starts back, and has also run a second four starts back, while he has run over today's trip and going before. The risk is a pulled-up effort last time out, with 43 days since and 167 lb to carry.
    DATA: model 11.4% | style Leader (led 63% of runs) | runs in data 6 | last 3: 12 Apr Ffos Las Chase 19.4f Good To Soft 1/11; 12 Oct Worcester Chase 16.5f Good To Soft 4/9; 4 Nov Chepstow Chase 19.5f Good PU/8
    DATA for: Official rating 96, 9 lb above field average; Has won at this trip or further
    DATA against: Carries 8 lb more than average; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead
- Lelant (hrs_33303865) | 8yo G | 158lb | OR 87 | draw 0 | jockey Conor Ring | trainer Mrs C. Williams (14d 0/28) | headgear - | last run 73 days | form 1P8-54 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 24.00
    comment: The main risk is a 73-day absence, with his yard 0/28 in the last 14 days.
    DATA: model 7.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 25 Mar Hereford Chase 20.9f Good 8/9; 5 May Ffos Las Chase 21.5f Good 5/7; 5 Oct Stratford Chase 19.4f Good To Firm 4/4
    DATA against: Trainer 0 wins from 28 runs, last 14 days
- Senor Diaz (hrs_35553266) | 7yo G | 142lb | OR 64 | draw 0 | jockey James Best | trainer Jimmy Frost (14d 0/3) | headgear - | last run 151 days | form PP5-3P | MARKET 3.7% | 09:00 median 23.00 | Matchbook 27.00
    DATA: model 5.6% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 17 Apr Exeter Hurdle 16.7f Good 5/9; 27 May Newton Abbot Chase 21f Good 3/5; 19 Jul Newton Abbot Chase 21f Good To Firm PU/8
    DATA for: Carries 16 lb less than average
    DATA against: Official rating 64, 23 lb below field average; Returns from a 151-day break; Pulled up in 2 of its last 4 jumps runs

## 3:15 Exeter | race_id rac_32307824835 | The Passage House Inn, Topsham Mares' Handicap Hurdle Race (Challenger Mares' Hurdle Series Qualifier)
Hurdle | Class 4 | 2m5f137y | going Good | Turf | 4 runners | rating band 0-120 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- La Trinite (hrs_49110537) | 4yo F | 156lb | OR 106 | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/9) | headgear - | last run 19 days | form 362 | MARKET 29.8% | 09:00 median 3.00 | Matchbook 3.40
    comment: La Trinite arrives in decent heart after a second last time out, a third three starts back also on her card, and she has run on today's going before, so 19 days since her last outing looks ideal. The risk is she's yet to win in her last three starts and shoulders 156 lb.
    DATA: model 9.5% | style Prominent (led 23% of runs) | runs in data 9 | last 3: 26 Oct Kempton (AW) Flat 16f Standard / Slow 7/12 fig 41; 5 Nov Newbury Hurdle 16.5f Good To Soft 6/10 fig 105; 28 Nov Doncaster Hurdle 19.5f Good To Soft 2/7 fig 95
    DATA for: Last-run finishing speed +5.0% vs that field (finished strongly); Carries 7 lb less than average
    DATA against: Official rating 106, 7 lb below field average; Trainer 0 wins from 9 runs, last 14 days
- Livingonaprayer (hrs_50187872) | 5yo M | 168lb | OR 118 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 6/20) | headgear p (1st time) | last run 26 days | form 11P8-P | MARKET 28.4% | 09:00 median 3.25 | Matchbook 3.50
    comment: Livingonaprayer won twice in her last five starts, four and five starts back, and has run over today's trip and going before, with a yard in cracking form (6/20 in the last 14 days). The risk is two pulled-up efforts in her last three outings, including last time out.
    DATA: model 19.0% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 28 Feb Doncaster Hurdle 24.4f Soft PU/8; 15 Apr Haydock Hurdle 21.2f Good 8/8; 21 Nov Huntingdon Chase 23.5f Good PU/6
    DATA for: Official rating 118, 5 lb above field average; Trainer 30% wins (6/20), last 14 days; First-time headgear
    DATA against: Poor recent finishing positions; Carries 5 lb more than average; Pulled up in 2 of its last 3 jumps runs
- Made U Blush (hrs_45007396) | 4yo F | 167lb | OR 117 | draw 0 | jockey Robert Dunne | trainer Dan Skelton (14d 19/95) | headgear t | wind surgery | last run 15 days | form 12-5F5 | MARKET 24.5% | 09:00 median 3.75 | Matchbook 4.10
    comment: Made U Blush is fresh from a run 15 days ago, fifth last time out, and she has a win and a second in her last five starts, a second four starts back and a winner five starts back.
    DATA: model 45.6% | style Held up (led 4% of runs) | runs in data 5 | last 3: 9 May Haydock Hurdle 15.7f Good To Soft 5/16; 10 Oct Chepstow Hurdle 16.1f Good To Soft F/12; 2 Dec Catterick Hurdle 15.5f Good 5/5 fig 104
    DATA for: Trainer 20% wins (19/95), last 14 days
    DATA against: Recent figures 13 lb below its current mark (looks high in the weights); Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Queens Venture (hrs_39827088) | 6yo M | 160lb | OR 110 | draw 0 | jockey Liam Harrison | trainer Dean Summersby (14d 0/4) | headgear - | last run 50 days | form -42256 | MARKET 17.4% | 09:00 median 5.50 | Matchbook 5.60
    comment: Queens Venture is yet to win in her last five starts, but a pair of seconds three and four starts back show she can get involved, and she has run over today's trip and going before.
    DATA: model 25.9% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 3 Jun Newton Abbot Hurdle 26.5f Good To Soft 2/5; 4 Sep Worcester Hurdle 20f Good 5/8; 28 Oct Huntingdon Hurdle 25f Good 6/6
    DATA against: Last-run finishing speed -3.4% vs that field (faded)

## 3:45 Exeter | race_id rac_32307826772 | Corinthian Spirit Amateur Jockeys' Handicap Hurdle Race
Hurdle | Class 5 | 2m5f137y | going Good | Turf | 9 runners | rating band 0-100 | age 3yo+
DATA pace: Lone leader - Poet's Muse is the only habitual front-runner and may be allowed an easy lead.
- Bredon Hill Dart (hrs_38499293) | 7yo G | 161lb | OR 90 | draw 0 | jockey Mr Hugo Hunt(3) | trainer Susan Gardner (14d 1/7) | headgear p | last run 13 days | form 43PP-1 | MARKET 18.0% | 09:00 median 4.50 | Matchbook 5.50 | CHECK (skip line 4.27)
    comment: Fresh from a win last time out just 13 days ago, Bredon Hill Dart has run over today's trip and going, but two pulled-up efforts before that and a hefty 161 lb on an official mark of 90 temper enthusiasm.
    DATA: model 20.0% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 26 Mar Chepstow Hurdle 23.6f Good To Soft PU/15; 14 Apr Newton Abbot Hurdle 21.6f Good PU/9; 4 Dec Exeter Hurdle 23f Good 1/7 fig 88
    DATA for: Official rating 90, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Pulled up in 2 of its last 5 jumps runs
- The Padster (hrs_43385377) | 5yo G | 153lb | OR 82 | draw 0 | jockey Miss Aimee Jones(7) | trainer Joe Tickle (14d 0/8) | headgear tp | last run 13 days | form -24P33 | MARKET 17.1% | 09:00 median 5.00 | Matchbook 5.50
    comment: The main risk is that he remains winless in his last five and shoulders 153 lb.
    DATA: model 7.3% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 4 Nov Chepstow Hurdle 19.5f Good To Soft PU/16; 26 Nov Taunton Hurdle 19f Good To Firm 3/10 fig 81; 4 Dec Exeter Hurdle 18.5f Good 3/10 fig 84
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs
- Deauville Lady (hrs_48244560) | 5yo M | 149lb | OR 78 | draw 0 | jockey Miss Shannon Holmes(7) | trainer Nigel Hawke (14d 2/10) | headgear - | last run 25 days | form 760-93 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 7.20
    comment: Deauville Lady was third last time out, but she is winless in her last five starts, with a ninth two runs back and a sixth four starts back in that sequence.
    DATA: model 5.3% | style Held up (led 3% of runs) | runs in data 5 | last 3: 1 Apr Sedgefield Hurdle 19.9f Good 10/11; 4 Nov Chepstow Hurdle 19.5f Good To Soft 9/16; 22 Nov Exeter Hurdle 21.5f Good 3/8 fig 72
    DATA for: Trainer 20% wins (2/10), last 14 days; Carries 5 lb less than average
    DATA against: Best recent form figure 72, 15 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 78, 5 lb below field average
- Hillsin (hrs_27565944) | 8yo G | 162lb | OR 91 | draw 0 | jockey Mr James King | trainer Alan Jones (14d 0/1) | headgear - | last run 13 days | form P-P793 | MARKET 12.4% | 09:00 median 7.00 | Matchbook 7.60
    DATA: model 7.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 4 Jun Uttoxeter Hurdle 19.9f Good 7/7; 22 Aug Newton Abbot Hurdle 18.5f Good To Firm 9/10; 4 Dec Exeter Hurdle 23f Good 3/7 fig 90
    DATA for: Official rating 91, 8 lb above field average
    DATA against: Carries 8 lb more than average; Pulled up in 2 of its last 5 jumps runs
- Berry Edge (hrs_22626219) | 8yo G | 168lb | OR 97 | draw 0 | jockey Mr Harry Rimell(7) | trainer Dan Skelton (14d 19/95) | headgear t | last run 8 days | form 3-2142 | MARKET 11.9% | 09:00 median 6.50 | Matchbook 8.60
    comment: Berry Edge arrives fresh from a second last time out just eight days ago, with a win three starts back and a third five starts back in a consistent recent profile, and he has run on today's going before. The main risk is the 168 lb he carries off an official mark of 97.
    DATA: model 30.3% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 4 Oct Uttoxeter Hurdle 15.8f Good 1/11; 3 Nov Warwick Hurdle 16f Good 4/11 fig 93; 9 Dec Leicester Hurdle 15.5f Good 2/4 fig 95
    DATA for: Best recent form figure 95, 8 lb above field average; Official rating 97, 14 lb above field average; Trainer 20% wins (19/95), last 14 days; Good recent finishing positions
    DATA against: Carries 14 lb more than average
- Poet's Muse (hrs_51618973) | 5yo M | 149lb | OR 78 | draw 0 | jockey Mr Freddie Robson(7) | trainer Ian Chanin (14d 1/3) | headgear p | last run 21 days | form 7PF625 | MARKET 10.8% | 09:00 median 8.00 | Matchbook 8.60
    comment: Poet's Muse comes here fresh enough after 21 days, with a second two starts back the pick of her recent form and a fifth last time out, and she has run on today's going before.
    DATA: model 6.5% | style Leader (led 29% of runs) | runs in data 10 | last 3: 26 Oct Hereford Hurdle 25.5f Good To Firm 6/8 fig 77; 22 Nov Exeter Hurdle 23f Good 2/5 fig 110; 26 Nov Taunton Hurdle 24f Good To Firm 5/8 fig 76
    DATA for: Best recent form figure 110, 23 lb above field average; Recent figures 32 lb above its current mark (looks well handicapped); Carries 5 lb less than average; Pace: may get an uncontested lead
    DATA against: Official rating 78, 5 lb below field average; Race comments mention jumping mistakes in 2 of its last 5 runs; Fell or unseated in 1 of its last 5 jumps runs; Pulled up in 1 of its last 5 jumps runs
- Western Soldier (hrs_24216962) | 8yo G | 155lb | OR 84 | draw 0 | jockey Miss Milica Jovana Dusanovic | trainer Seamus Mullins (14d 1/7) | headgear - | last run 14 days | form 5P4542 | MARKET 10.3% | 09:00 median 8.00 | Matchbook 9.40
    comment: Runner-up last time out and a fourth two starts back, Western Soldier is in decent shape after 14 days off, and has run on today's going before. Yet to win in his last six, he carries 155 lb off an official mark of 84, which looks a stiff ask.
    DATA: model 7.7% | style Held up (led 5% of runs) | runs in data 10 | last 3: 15 Oct Fontwell Hurdle 17.5f Good To Soft 5/9 fig 82; 10 Nov Lingfield Hurdle 16f Good 4/9 fig 76; 3 Dec Wincanton Hurdle 20f Good To Firm 2/4 fig 79
    DATA against: Best recent form figure 82, 5 lb below field average; Pulled up in 1 of its last 5 jumps runs
- Stopherandgo (hrs_28824859) | 9yo M | 143lb | OR 72 | draw 0 | jockey Miss Louise Chance(7) | trainer David Flood (14d 0/3) | headgear tp | last run 22 days | form 9-8546 | MARKET 3.4% | 09:00 median 26.00 | Matchbook 27.00
    comment: Winless in her last five, Stopherandgo was sixth last time out, with a fourth two starts back the best of a modest run, so she is hard to fancy.
    DATA: model 5.2% | style Held up (led 5% of runs) | runs in data 13 | last 3: 1 Nov Huntingdon Hurdle 16f Good 5/5 fig 77; 10 Nov Huntingdon Hurdle 16f Good 4/6 fig 59; 25 Nov Hereford Hurdle 16f Good 6/11 fig 68
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 11 lb less than average
    DATA against: Best recent form figure 77, 10 lb below field average; Official rating 72, 11 lb below field average
- Henry Box Brown (hrs_24141278) | 9yo G | 149lb | OR 78 | draw 0 | jockey Mr G Devitt(7) | trainer Mrs C. Williams (14d 0/28) | headgear - | last run 23 days | form U61636 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 42.00
    comment: Henry Box Brown was sixth last time out and has finished sixth in three of his last six starts, with just the one win four starts back.
    DATA: model 9.9% | style Midfield (led 29% of runs) | runs in data 8 | last 3: 7 Sep Newton Abbot Hurdle 26.5f Good 6/7; 7 Oct Sedgefield Chase 26.3f Good 3/3; 24 Nov Southwell Chase 20.5f Good 6/10
    DATA for: Has won at this trip or further; Carries 5 lb less than average
    DATA against: Official rating 78, 5 lb below field average; Trainer 0 wins from 28 runs, last 14 days
