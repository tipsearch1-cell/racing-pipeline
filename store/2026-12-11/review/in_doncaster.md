# Card review packet: Doncaster, 2026-12-11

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
{"meeting": "doncaster", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 11:40 Doncaster | race_id rac_32307222428 | Download The At The Races App Juvenile Maiden Hurdle Race (GBB Race)
Hurdle | Class 4 | 2m0f128y | going Good | Turf | 8 runners | rating band - | age 3yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Darius Dark (hrs_57878023) | 3yo G | 158lb | OR - | draw 0 | jockey Robert Dunne | trainer James Owen (14d 5/38) | headgear - | last run 54 days | form - | MARKET 30.9% | 09:00 median 2.88 | Matchbook 3.05
    DATA: model 9.0% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 20 Aug Leopardstown Flat 13f Good To Yielding 4/11; 10 Sep Doncaster Flat 10.2f Good To Soft 7/11; 18 Oct Leopardstown (IRE) Flat 10f Good 6/15 fig 79
    DATA against: First run over hurdles in our data
- Adel (hrs_55061979) | 3yo G | 158lb | OR - | draw 0 | jockey Danny McMenamin | trainer Charlie Longsdon (14d 6/14) | headgear - | last run 60 days | form - | MARKET 24.7% | 09:00 median 3.50 | Matchbook 3.95
    DATA: model 7.9% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 30 Jun Roscommon Flat 10.3f Good 10/10; 31 Aug Roscommon Flat 12.1f Good To Yielding 12/15; 12 Oct Roscommon Flat 12.2f Soft 2/16
    DATA for: Trainer 43% wins (6/14), last 14 days
    DATA against: First run over hurdles in our data
- Kelly Burn (hrs_58283043) | 3yo F | 151lb | OR - | draw 0 | jockey Liam Harrison | trainer Dan Skelton (14d 22/92) | headgear h | last run 38 days | form 2 | MARKET 16.1% | 09:00 median 5.00 | Matchbook 6.40
    DATA: model 11.1% | style Unknown | runs in data 9 | last 3: 28 Aug Goodwood Flat 12f Good To Firm 1/6; 24 Sep Newmarket Flat 16f Good 8/10; 3 Nov Warwick Hurdle 16f Good 2/7 fig 101
    DATA for: Trainer 24% wins (22/92), last 14 days; Last-run finishing speed +3.2% vs that field (finished strongly); Good recent finishing positions
- Reveur (hrs_59429671) | 3yo G | 158lb | OR - | draw 0 | jockey Conor O'Farrell | trainer Oli Rix (14d 1/2) | headgear h (1st time) | last run 49 days | form - | MARKET 7.7% | 09:00 median 11.00 | Matchbook 13.00
    DATA: model 11.8% | style Held up (led 5% of runs) | runs in data 3 | last 3: 11 Sep Doncaster Flat 10.2f Good 10/17; 5 Oct Wolverhampton Flat 9.5f Standard 6/10; 23 Oct Doncaster Flat 10f Heavy 1/18 fig 76
    DATA for: First-time headgear
    DATA against: First run over hurdles in our data; Pace: steady gallop likely, hard to come from off the pace
- Emberelle (hrs_17391709706) | 3yo F | 151lb | OR - | draw 0 | jockey Brian Hughes | trainer Adrian Keatley (14d 1/6) | headgear - | last run 53 days | form - | MARKET 7.1% | 09:00 median 11.00 | Matchbook 15.50
    DATA: model 8.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 26 Sep Curragh Flat 9f Yielding 14/17; 5 Oct Killarney Flat 8.1f Soft 3/9; 19 Oct Gowran Park (IRE) Flat 9.5f Soft 3/9 fig 55
    DATA for: Good recent finishing positions
    DATA against: First run over hurdles in our data
- Beau Chastang (hrs_17392925844) | 3yo G | 158lb | OR - | draw 0 | jockey Gavin Sheehan | trainer Billy Aprahamian (14d 1/3) | headgear - | last run 79 days | form - | MARKET 6.4% | 09:00 median 13.50 | Matchbook 16.00
    DATA: model 10.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Diligo (hrs_63422576) | 3yo G | 158lb | OR - | draw 0 | jockey Freddie Mitchell(3) | trainer Max Comley (14d 0/13) | headgear tp | wind surgery | last run 217 days | form - | MARKET 3.8% | 09:00 median 23.00 | Matchbook 27.00
    DATA: model 18.4% | style Unknown | runs in data 2 | last 3: 9 Apr Gowran Park Flat 9.6f Soft 4/8; 8 May Ballinrobe Flat 12.8f Good To Yielding 3/10
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 13 runs, last 14 days; Returns from a 217-day break; Lightly raced: 2 runs in our data, so the model has little to go on; First run over hurdles in our data
- James Choice (hrs_55948228) | 3yo G | 158lb | OR - | draw 0 | jockey Craig Nichol | trainer Warren Greatrex (14d 4/17) | headgear - | last run 18 days | form 6 | MARKET 3.3% | 09:00 median 26.00 | Matchbook 30.00
    DATA: model 23.2% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 17 Aug Wolverhampton Flat 12.2f Standard 2/10; 12 Sep Lingfield Flat 12f Standard 1/9; 23 Nov Kempton Hurdle 16f Good 6/10 fig 88
    DATA for: Trainer 24% wins (4/17), last 14 days; Good recent finishing positions

## 12:15 Doncaster | race_id rac_32307224365 | Doncaster 2027 Annual Membership Novices' Handicap Hurdle Race
Hurdle | Class 5 | 2m3f88y | going Good | Turf | 8 runners | rating band 0-100 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Luckie Devil (hrs_48953142) | 6yo G | 146lb | OR 74 | draw 0 | jockey Ella McGarry(10) | trainer Nicky Richards (14d 2/15) | headgear - | last run 38 days | form PP-971 | MARKET 24.8% | 09:00 median 3.50 | Matchbook 3.85 | CHECK (skip line 3.32)
    comment: Luckie Devil won last time out, but that came after a seventh, a ninth and two pulled-up efforts, so the consistency isn't there, and 146 lb after a 38-day break is a lot to ask.
    DATA: model 13.2% | style Midfield (led 8% of runs) | runs in data 6 | last 3: 2 Jul Perth Hurdle 16.2f Good 9/9; 23 Sep Perth Hurdle 23.9f Good 7/12; 3 Nov Sedgefield Hurdle 20f Good 1/11 fig 77
    DATA for: Last-run finishing speed +5.4% vs that field (finished strongly); Has won at this trip or further; Carries 12 lb less than average
    DATA against: Best recent form figure 77, 8 lb below field average; Official rating 74, 12 lb below field average; Pulled up in 2 of its last 5 jumps runs
- Drumlee Orders (hrs_52267236) | 6yo G | 166lb | OR 94 | draw 0 | jockey Conor O'Farrell | trainer Kerry Lee (14d 0/1) | headgear t | last run 32 days | form /96-72 | MARKET 19.3% | 09:00 median 4.50 | Matchbook 5.00
    comment: Drumlee Orders bounced back with a second last time out after a seventh, a sixth and a ninth, and has run over today's trip, but he is yet to win in his last four starts and carries 166 lb off 94.
    DATA: model 6.9% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 24 Apr Chepstow Hurdle 19.5f Good 6/8; 7 Oct Worcester Hurdle 16f Good 7/12; 9 Nov Stratford Hurdle 18.5f Good To Soft 2/7 fig 93
    DATA for: Best recent form figure 93, 8 lb above field average; Official rating 94, 8 lb above field average
    DATA against: Carries 8 lb more than average
- Gone Country (hrs_46483066) | 6yo G | 166lb | OR 94 | draw 0 | jockey Tabitha Worsley | trainer Nick Gifford (14d 2/6) | headgear - | last run 15 days | form 6-1151 | MARKET 18.4% | 09:00 median 4.50 | Matchbook 5.40
    comment: Gone Country arrives in fine heart, a winner last time out and three wins in his last five starts, fresh from a run 15 days ago and with experience of today's trip and going.
    DATA: model 27.2% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 19 Oct Plumpton Hurdle 20.5f Good 1/7 fig 86; 8 Nov Sandown Hurdle 20f Good To Soft 5/8; 26 Nov Taunton Hurdle 19f Good To Firm 1/10 fig 92
    DATA for: Best recent form figure 92, 7 lb above field average; Official rating 94, 8 lb above field average; Trainer 33% wins (2/6), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Moi Mon Vieux (hrs_64621466) | 4yo G | 151lb | OR 79 | draw 0 | jockey Paul O'Brien | trainer Richard Hobson (14d 1/5) | headgear t | last run 14 days | form 244634 | MARKET 15.9% | 09:00 median 5.50 | Matchbook 6.00
    comment: The main risk is that he's yet to win in his last six starts and carries 151 lb.
    DATA: model 6.2% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 15 Oct Fontwell Hurdle 19f Good To Soft 6/7; 14 Nov Uttoxeter Hurdle 16f Good 3/12 fig 85; 27 Nov Doncaster Hurdle 16.5f Good 4/9 fig 78
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days; Carries 6 lb less than average
    DATA against: Official rating 79, 6 lb below field average
- Bouboule (hrs_48700470) | 4yo G | 145lb | OR 73 | draw 0 | jockey Danny McMenamin | trainer Gillian Boanas (14d 0/2) | headgear tb | last run 14 days | form 655344 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 13.50
    comment: Winless in his last six, Bouboule has been creeping closer with a fourth last time out and another fourth two starts back, and he's fresh enough after 14 days, having run over today's trip and going.
    DATA: model 6.1% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 27 Oct Newcastle Hurdle 17f Good 3/10 fig 78; 12 Nov Market Rasen Hurdle 20.5f Good To Soft 4/6; 27 Nov Doncaster Hurdle 19.5f Good 4/8 fig 71
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 12 lb less than average
    DATA against: Best recent form figure 78, 7 lb below field average; Official rating 73, 12 lb below field average
- Popalot (hrs_58900359) | 5yo G | 150lb | OR 78 | draw 0 | jockey Ryan Mania | trainer Peter Niven (14d 0/1) | headgear - | last run 65 days | form 35-656 | MARKET 7.2% | 09:00 median 13.00 | Matchbook 12.50
    DATA: model 6.1% | style Held up (led 3% of runs) | runs in data 4 | last 3: 8 May Market Rasen Hurdle 16.6f Good 6/10; 28 May Market Rasen Hurdle 18.6f Good 5/8; 7 Oct Sedgefield Hurdle 16.8f Good 6/9
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 78, 8 lb below field average; Last-run finishing speed -3.4% vs that field (faded); Pace: steady gallop likely, hard to come from off the pace
- Shadow Chaser (hrs_34860210) | 7yo G | 168lb | OR 96 | draw 0 | jockey Jamie Hamilton | trainer Mark Walford (14d 2/20) | headgear b | last run 311 days | form 27720- | MARKET 4.4% | 09:00 median 17.00 | Matchbook 26.00
    comment: Shadow Chaser showed enough with a second two starts back, and he has run over today's trip, so a strong threat on his day at 168 lb off a mark of 96; the big risk is a 311-day absence after an unplaced latest effort, and he is yet to win in his last five.
    DATA: model 22.6% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 2 Jan Ayr Hurdle 20.5f Soft 7/19; 15 Jan Newcastle Chase 23.4f Good To Soft 2/11; 3 Feb Carlisle Chase 24.5f Good To Soft 10/14
    DATA for: Official rating 96, 10 lb above field average
    DATA against: Last-run finishing speed -6.5% vs that field (faded); Carries 10 lb more than average; Returns from a 311-day break
- Norah's Legacy (hrs_37987880) | 6yo G | 168lb | OR 96 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/14) | headgear - | last run 666 days | form 55246/ | MARKET 2.5% | 09:00 median 29.00 | Matchbook 48.00
    comment: Norah's Legacy is yet to win in his last five starts, but a second three starts back and a fourth two runs ago show he is competitive, and he has run over today's trip and going before.
    DATA: model 11.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 96, 10 lb above field average
    DATA against: Carries 10 lb more than average; Returns from a 666-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 12:50 Doncaster | race_id rac_32307226302 | Alfa Site Services Novices' Handicap Steeple Chase (Go North Forgive 'N Forget Series Qualifier) (GBB Race)
Chase | Class 4 | 2m7f214y | going Good | Turf | 6 runners | rating band 0-120 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Shabalko d'Herm, Torrent, Breezethroughlife). A contested lead should set things up for horses coming from behind.
- Firm But Fair (hrs_51831773) | 5yo G | 161lb | OR 113 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 4/25) | headgear t | last run 29 days | form 2333-2 | MARKET 25.3% | 09:00 median 3.50 | Matchbook 3.90 | CHECK (skip line 3.32)
    comment: Firm But Fair is consistently in the frame, a second last time out, then a third two starts back, and he's fresh enough after 29 days off, having run over today's trip before. Yet to win in his last five, he carries 161 lb off 113, and that big weight is the main risk.
    DATA: model 23.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 2 Feb Southwell Hurdle 20.4f Good To Soft 3/9; 17 Mar Exeter Hurdle 21.6f Good To Soft 3/11; 12 Nov Market Rasen Chase 24f Good To Soft 2/6 fig 110
    DATA for: Good recent finishing positions
- Shabalko d'Herm (hrs_45855369) | 6yo G | 169lb | OR 121 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Nigel & Willy Twiston-Davies (14d 5/31) | headgear - | last run 34 days | form 567-32 | MARKET 24.1% | 09:00 median 3.75 | Matchbook 4.00
    comment: Shabalko d'Herm arrives in good heart after a second last time out and a third two starts back, and he has run on today's going before.
    DATA: model 20.5% | style Leader (led 83% of runs) | runs in data 4 | last 3: 12 Apr Ffos Las Hurdle 20f Good To Soft 7/10; 8 Oct Market Rasen Chase 21.4f Good 3/4; 7 Nov Uttoxeter Chase 20f Good 2/7 fig 115
    DATA for: Best recent form figure 115, 7 lb above field average; Official rating 121, 8 lb above field average; Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Carries 8 lb more than average; Pace: likely to be taken on for the lead
- Admiral Stewart (hrs_38305218) | 7yo G | 163lb | OR 115 | draw 0 | jockey Gavin Sheehan | trainer Jamie Snowden (14d 5/23) | headgear tp | last run 27 days | form 4342-2 | MARKET 20.3% | 09:00 median 4.33 | Matchbook 5.00
    comment: Admiral Stewart has been consistent, second last time out and second two starts back, and he returns after 27 days having run on today's going before. Yet to win in his last five, he still gets the nod on overall profile despite carrying 163 lb.
    DATA: model 20.6% | style Midfield (led 29% of runs) | runs in data 5 | last 3: 28 Mar Uttoxeter Chase 20f Good To Soft 4/7; 18 Apr Bangor-on-Dee Chase 20.3f Good 2/7; 14 Nov Windsor Chase 20f Good 2/5 fig 113
    DATA for: Best recent form figure 113, 5 lb above field average; Trainer 22% wins (5/23), last 14 days; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs
- Breezethroughlife (hrs_51123751) | 5yo G | 148lb | OR 100 | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/8) | headgear t | wind surgery | last run 36 days | form 3-8344 | MARKET 12.1% | 09:00 median 7.50 | Matchbook 8.20
    comment: Yet to win in his last five starts, Breezethroughlife has been a fourth last time out and a fourth two starts back, so he is hard to fancy carrying 148 lb off a mark of 100.
    DATA: model 8.2% | style Leader (led 43% of runs) | runs in data 7 | last 3: 19 May Huntingdon Hurdle 20.7f Good To Firm 3/3; 4 Jun Uttoxeter Hurdle 23.3f Good 4/7; 5 Nov Plumpton Chase 20f Good 4/4 fig 92
    DATA for: Carries 13 lb less than average
    DATA against: Best recent form figure 92, 16 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 100, 13 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -2.4% vs that field (faded); Pace: likely to be taken on for the lead
- Gasmani (hrs_34652597) | 7yo G | 161lb | OR 113 | draw 0 | jockey Danny McMenamin | trainer David Dennis (14d 0/4) | headgear - | last run 13 days | form 2-842P | MARKET 11.6% | 09:00 median 8.00 | Matchbook 8.40
    comment: Gasmani is hard to fancy after being pulled up last time out and remaining winless in his last five, though a second two starts back and another five starts back show he can get involved.
    DATA: model 14.7% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 7 Oct Worcester Hurdle 20f Good 4/10; 27 Oct Bangor-on-Dee Chase 24f Good To Soft 2/13 fig 111; 28 Nov Bangor-on-Dee Chase 24f Soft PU/12
    DATA for: Has won at this trip or further
    DATA against: Pulled up in 1 of its last 5 jumps runs
- Torrent (hrs_36970423) | 5yo G | 165lb | OR 117 | draw 0 | jockey David Noonan | trainer Nigel Hawke (14d 0/8) | headgear p | last run 19 days | form 33321P | MARKET 6.6% | 09:00 median 13.00 | Matchbook 16.00
    comment: Torrent won two starts back and has finished in the first three in five of his last six, with a 19-day break suggesting he's fresh, and he has run over today's trip and going before. The one concern is a pulled-up effort last time out, plus 165 lb to carry.
    DATA: model 12.7% | style Leader (led 29% of runs) | runs in data 10 | last 3: 10 Oct Chepstow Hurdle 23.6f Good To Soft 2/17; 14 Nov Uttoxeter Chase 24f Good 1/7 fig 108; 22 Nov Exeter Chase 24f Good PU/5
    DATA for: Has won at this trip or further
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days; Pulled up in 1 of its last 5 jumps runs; Pace: likely to be taken on for the lead

## 1:25 Doncaster | race_id rac_32307228239 | Skill Step Group Handicap Steeple Chase (Go North One Man Series Qualifier) (GBB Race)
Chase | Class 4 | 2m0f78y | going Good | Turf | 6 runners | rating band 0-110 | age 4yo+
DATA pace: Even - Two likely leaders (Supreme George, Touquet). A fair, even gallop is most likely.
- Midnight View (hrs_48818952) | 6yo G | 151lb | OR 93 | draw 0 | jockey Harry Reed | trainer Matt Sheppard (14d 0/1) | headgear - | last run 30 days | form -35471 | MARKET 22.1% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    comment: Midnight View won last time out, but a seventh and a fourth before that make him hard to fancy, and he carries 151 lb off 93 after 30 days off.
    DATA: model 17.2% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 6 Oct Huntingdon Chase 23.6f Good 4/5; 30 Oct Uttoxeter Chase 20f Good 7/11; 11 Nov Warwick Chase 16f Good 1/6 fig 90
    DATA for: Has won at this trip or further; Carries 12 lb less than average
    DATA against: Best recent form figure 90, 5 lb below field average; Official rating 93, 12 lb below field average
- Killycarn (hrs_47837342) | 6yo G | 162lb | OR 104 | draw 0 | jockey Peter Kavanagh | trainer Joel Parkinson & Sue Smith (14d 2/17) | headgear - | last run 232 days | form 16423- | MARKET 20.9% | 09:00 median 4.33 | Matchbook 4.70
    comment: The main risk is a 232-day absence, with 162 lb on his back too.
    DATA: model 25.7% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 27 Feb Doncaster Hurdle 16.6f Good To Soft 4/8; 20 Mar Musselburgh Hurdle 19.8f Good To Soft 2/10; 23 Apr Warwick Hurdle 19f Good 3/9
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 232-day break; First run over fences in our data
- Supreme George (hrs_39431742) | 6yo G | 168lb | OR 110 | draw 0 | jockey Brian Hughes | trainer Donald McCain (14d 2/26) | headgear - | last run 30 days | form 1-5525 | MARKET 18.2% | 09:00 median 4.50 | Matchbook 5.80
    DATA: model 13.0% | style Leader (led 54% of runs) | runs in data 8 | last 3: 15 Sep Uttoxeter Chase 16f Good 5/5; 16 Oct Uttoxeter Hurdle 16f Good 2/10 fig 100; 11 Nov Bangor-on-Dee Chase 20.5f Good 5/5
    DATA for: Best recent form figure 100, 5 lb above field average; Official rating 110, 5 lb above field average; Has won at this trip or further
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Last-run finishing speed -12.2% vs that field (faded); Carries 5 lb more than average; Race comments mention jumping mistakes in 2 of its last 5 runs
- Touquet (hrs_37987957) | 7yo G | 165lb | OR 107 | draw 0 | jockey Tabitha Worsley | trainer Nick Gifford (14d 2/6) | headgear t | last run 38 days | form 1122-8 | MARKET 16.8% | 09:00 median 5.50 | Matchbook 5.80
    comment: Touquet was beaten into eighth last time out after a second and another second in the two runs before, so that drop in form after 38 days off is hard to ignore, and 165 lb is a big burden.
    DATA: model 18.9% | style Leader (led 54% of runs) | runs in data 4 | last 3: 5 Mar Wincanton Chase 15.7f Good To Soft 2/4; 2 Apr Chepstow Chase 16.1f Good To Soft 2/5; 3 Nov Lingfield Chase 16f Good 8/8 fig 85
    DATA for: Trainer 33% wins (2/6), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 85, 10 lb below field average; Recent figures 22 lb below its current mark (looks high in the weights); Last-run finishing speed -6.2% vs that field (faded); Race comments mention jumping mistakes in 2 of its last 4 runs
- Granny Hawkins (hrs_35512659) | 7yo M | 164lb | OR 106 | draw 0 | jockey Luke Scott(3) | trainer Dr Richard Newland (14d 2/15) | headgear - | last run 18 days | form 1-3553 | MARKET 16.6% | 09:00 median 5.50 | Matchbook 5.90
    comment: Granny Hawkins arrives fit after 18 days, having finished third last time out, and she has run over today's trip and going before, with a win five starts back. The risk is that she has been fifth in two of her last three outings and carries 164 lb.
    DATA: model 12.2% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 1 Oct Southwell Hurdle 15.8f Good 5/8; 17 Oct Stratford Hurdle 16.5f Good 5/6 fig 97; 23 Nov Huntingdon Chase 16.5f Good 3/7 fig 105
    DATA for: Best recent form figure 105, 10 lb above field average; Has won at this trip or further
- Yes Indeed (hrs_21387275) | 9yo G | 167lb | OR 109 | draw 0 | jockey Kevin Brogan | trainer Jonjo & A.J. O'Neill (14d 4/34) | headgear b (1st time) | last run 18 days | form 5-3356 | MARKET 5.3% | 09:00 median 17.00 | Matchbook 18.50
    comment: Yes Indeed is yet to win in his last five starts, but he has been placed twice, with a third three starts back and another third four starts back, and he returns just 18 days after a sixth last time out.
    DATA: model 13.1% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 23 May Bangor-on-Dee Chase 17.4f Good 3/7; 4 Jun Uttoxeter Chase 20.9f Good 5/5; 23 Nov Huntingdon Chase 16.5f Good 6/7
    DATA for: First-time headgear
    DATA against: Race comments mention jumping mistakes in 2 of its last 5 runs

## 2:00 Doncaster | race_id rac_32307230176 | M&D Foundations Nationwide Piling Contractors Handicap Hurdle Race
Hurdle | Class 3 | 2m3f88y | going Good | Turf | 7 runners | rating band 0-140 | age 3yo+
DATA pace: Even - Two likely leaders (Hillberry Hill, Cuban Court). A fair, even gallop is most likely.
- Hillberry Hill (hrs_57654632) | 5yo G | 161lb | OR 123 | draw 0 | jockey Gavin Sheehan | trainer Kim Bailey & Mat Nicholls (14d 2/16) | headgear - | last run 27 days | form 611-2 | MARKET 46.9% | 09:00 median 1.83 | Matchbook 2.04
    comment: Hillberry Hill arrives in cracking form, second last time out after back-to-back wins, and he has run over today's trip and on this going before.
    DATA: model 27.0% | style Leader (led 29% of runs) | runs in data 3 | last 3: 18 Jan Thurles Hurdle 20f Yielding 1/11; 24 Mar Southwell Hurdle 20.4f Good 1/6; 14 Nov Cheltenham Hurdle 21f Good 2/6 fig 120
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Race comments mention jumping mistakes in 2 of its last 3 runs
- North of Richmond (hrs_41190429) | 6yo G | 154lb | OR 116 | draw 0 | jockey Brian Hughes | trainer Alex Hales (14d 1/8) | headgear - | last run 20 days | form 34P-13 | MARKET 13.9% | 09:00 median 6.00 | Matchbook 7.20
    comment: North of Richmond arrives fit after 20 days, a third last time out following a win two starts back, and he has run on today's going before.
    DATA: model 15.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 27 Feb Doncaster Hurdle 16.6f Good To Soft PU/8; 27 Oct Newcastle Hurdle 17f Good 1/6 fig 118; 21 Nov Huntingdon Hurdle 16f Good 3/11 fig 115
    DATA against: Pulled up in 1 of its last 4 jumps runs
- Cuban Court (hrs_29593011) | 8yo G | 150lb | OR 112 | draw 0 | jockey Jack Quinlan | trainer Neil King (14d 0/8) | headgear t | last run 14 days | form 114-32 | MARKET 10.3% | 09:00 median 8.50 | Matchbook 9.40
    comment: Cuban Court looks sound on recent form, a second last time out, a third and a fourth before that, plus a winner four and five starts back, and he has run over today's trip and going.
    DATA: model 6.7% | style Leader (led 54% of runs) | runs in data 6 | last 3: 14 Apr Market Rasen Chase 19.2f Good 4/4; 28 Oct Huntingdon Chase 20f Good 3/9 fig 111; 27 Nov Doncaster Chase 19f Good 2/6 fig 120
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 112, 7 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Race comments mention jumping mistakes in 2 of its last 5 runs; First run over hurdles in our data
- Smokeringinthedark (hrs_41378407) | 6yo G | 160lb | OR 122 | draw 0 | jockey Danny McMenamin | trainer Nicky Richards (14d 2/15) | headgear - | last run 20 days | form 512-44 | MARKET 10.0% | 09:00 median 8.50 | Matchbook 9.80
    comment: The main risk is the 160 lb he carries off an official mark of 122.
    DATA: model 17.0% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 15 Apr Haydock Hurdle 24.3f Good 2/10; 15 May Aintree Hurdle 20f Good 4/10; 21 Nov Haydock Hurdle 19f Good 4/6 fig 117
    DATA for: Has won at this trip or further
- Cavalier du Luy (hrs_49757806) | 5yo G | 147lb | OR 109 | draw 0 | jockey Bruce Lynn | trainer N. W. Alexander (14d 3/20) | headgear t | last run 24 days | form 215-P6 | MARKET 10.0% | 09:00 median 8.50 | Matchbook 9.80
    comment: Cavalier du Luy is hard to fancy after a sixth last time out and a pulled up two starts back, with just one win in his last five, a victory four starts back.
    DATA: model 11.8% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 29 Jan Ayr Hurdle 16f Soft 5/8; 31 Oct Ayr Chase 20.5f Good To Soft PU/10; 17 Nov Carlisle Hurdle 17f Soft 6/16 fig 105
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 105, 14 lb below field average; Official rating 109, 10 lb below field average; Pulled up in 1 of its last 3 jumps runs
- My Chiquita (hrs_31395378) | 7yo M | 161lb | OR 123 | draw 0 | jockey Leah Noreci(7) | trainer James Moffatt (14d 3/5) | headgear - | last run 20 days | form 174842 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 17.00
    comment: The risk is carrying 161 lb against an official mark of 123.
    DATA: model 10.4% | style Held up (led 3% of runs) | runs in data 7 | last 3: 24 Sep Perth Hurdle 23.9f Good 8/11; 14 Oct Wetherby Hurdle 19.5f Good To Firm 4/5; 21 Nov Haydock Hurdle 19f Good 2/6 fig 125
    DATA for: Best recent form figure 125, 6 lb above field average; Trainer 60% wins (3/5), last 14 days; Last-run finishing speed +2.7% vs that field (finished strongly)
- Kamsinas (hrs_29117102) | 9yo G | 168lb | OR 130 | draw 0 | jockey Liam Harrison | trainer Fergal O'Brien (14d 4/35) | headgear t | last run 13 days | form 5F3-60 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 44.00
    DATA: model 11.8% | style Held up (led 3% of runs) | runs in data 6 | last 3: 19 Apr Plumpton Hurdle 25f Good 3/10; 1 Nov Carlisle Hurdle 20f Good To Soft 6/10 fig 128; 28 Nov Newbury Hurdle 20.5f Good To Soft 13/17
    DATA for: Best recent form figure 128, 9 lb above field average; Official rating 130, 11 lb above field average
    DATA against: Last-run finishing speed -3.2% vs that field (faded); Carries 11 lb more than average; Fell or unseated in 1 of its last 5 jumps runs; Aged 9, older than most of this field

## 2:35 Doncaster | race_id rac_32307232113 | Polypipe Building Products Handicap Hurdle Race (Go North Sea Pigeon Series Qualifier)
Hurdle | Class 4 | 2m0f128y | going Good | Turf | 5 runners | rating band 0-110 | age 3yo+
DATA pace: Even - Two likely leaders (Belaya River, Ez Tiger). A fair, even gallop is most likely.
- Nobody Told Me (hrs_31259193) | 6yo G | 162lb | OR 87 | draw 0 | jockey Harry Atkins(5) | trainer Dan Skelton (14d 22/92) | headgear - | last run 2 days | form -11111 | MARKET 56.9% | 09:00 median 1.62 | Matchbook 1.72
    comment: He has run over today's trip and going before.
    DATA: model 20.6% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 3 Dec Leicester Hurdle 15.5f Soft (g/s Places (straight) Good, G/f Places (r)) 1/4 fig 82; 6 Dec Huntingdon Hurdle 20.5f Good 1/6 fig 88; 9 Dec Leicester Hurdle 20.5f Good 1/5 fig 90
    DATA for: Trainer 24% wins (22/92), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 90, 8 lb below field average; Official rating 87, 13 lb below field average; Race comments mention jumping mistakes in 3 of its last 5 runs
- Belaya River (hrs_51650207) | 4yo G | 163lb | OR 102 | draw 0 | jockey Paul O'Brien | trainer Harry Derham (14d 4/25) | headgear - | last run 238 days | form 41255- | MARKET 14.3% | 09:00 median 6.50 | Matchbook 6.80
    comment: The big risk is a 238-day absence, with fifth-place finishes in his last two runs before the break.
    DATA: model 15.8% | style Prominent (led 54% of runs) | runs in data 5 | last 3: 28 Feb Kelso Hurdle 16.2f Good To Soft 2/7; 1 Apr Sedgefield Hurdle 16.8f Good 5/7; 17 Apr Ayr Hurdle 16f Soft 5/15
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly)
    DATA against: Returns from a 238-day break
- Aeroplane Blonde (hrs_40766705) | 6yo G | 161lb | OR 100 | draw 0 | jockey Robert Dunne | trainer Samuel Drinkwater (14d 0/4) | headgear - | last run 234 days | form 24584- | MARKET 14.2% | 09:00 median 6.00 | Matchbook 7.40
    comment: The main risk is a 234-day absence, plus 161 lb on an official mark of 100.
    DATA: model 18.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 21 Feb Chepstow Hurdle 16.1f Soft 8/9; 21 Apr Ffos Las Hurdle 15.8f Good 4/7
    DATA for: Last-run finishing speed +2.2% vs that field (finished strongly)
    DATA against: Returns from a 234-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Rewired (hrs_22488018) | 8yo G | 168lb | OR 107 | draw 0 | jockey Harry Reed | trainer Tristan Davidson (14d 0/2) | headgear - | last run 24 days | form 13-878 | MARKET 7.5% | 09:00 median 12.00 | Matchbook 13.50
    comment: Rewired has run over today's trip and on this going before, and he last won five starts back, with a third four starts back too.
    DATA: model 12.3% | style Held up (led 4% of runs) | runs in data 5 | last 3: 18 Oct Sedgefield Hurdle 17f Good 8/9 fig 102; 6 Nov Aintree Hurdle 17f Good To Soft 7/10 fig 104; 17 Nov Carlisle Hurdle 17f Soft 8/16
    DATA for: Best recent form figure 104, 6 lb above field average; Official rating 107, 7 lb above field average
    DATA against: Poor recent finishing positions
- Ez Tiger (hrs_24141264) | 9yo G | 163lb | OR 102 | draw 0 | jockey Toby McCain-Mitchell(3) | trainer Alex Hales (14d 1/8) | headgear t | last run 36 days | form -27913 | MARKET 7.1% | 09:00 median 13.00 | Matchbook 14.00
    comment: Ez Tiger bids to build on a third last time out, and a winner two starts back, having run over today's trip and going before.
    DATA: model 32.5% | style Leader (led 43% of runs) | runs in data 5 | last 3: 23 Aug Worcester Hurdle 16f Good 9/13; 19 Oct Plumpton Hurdle 16f Good 1/6 fig 100; 5 Nov Plumpton Hurdle 16f Good 3/4 fig 98
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 9, older than most of this field

## 3:10 Doncaster | race_id rac_32307234050 | Winter Family Raceday 29th December Mares' Handicap Hurdle Race
Hurdle | Class 5 | 3m0f84y | going Good | Turf | 9 runners | rating band 0-105 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Keep On Cobbling (hrs_42226289) | 6yo M | 167lb | OR 104 | draw 0 | jockey Gavin Sheehan | trainer Henry Daly (14d 2/18) | headgear - | last run 28 days | form 632-32 | MARKET 23.2% | 09:00 median 3.75 | Matchbook 4.20 | CHECK (skip line 3.56)
    comment: Keep On Cobbling arrives bang in form, a second last time out, a third two starts back and a second three starts back, and she has run over today's trip and going before after 28 days off. The one concern is she's yet to win in her last five and carries 167 lb.
    DATA: model 23.6% | style Held up (led 4% of runs) | runs in data 4 | last 3: 23 Apr Warwick Hurdle 21f Good 2/10; 23 May Cartmel Hurdle 25.4f Good 3/7; 13 Nov Southwell Hurdle 24.5f Good 2/6 fig 103
    DATA for: Best recent form figure 103, 7 lb above field average; Official rating 104, 9 lb above field average; Good recent finishing positions
    DATA against: Carries 8 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Crystal Spring (hrs_46547172) | 5yo M | 168lb | OR 105 | draw 0 | jockey Harry Reed | trainer Stuart Edmunds (14d 1/9) | headgear p | last run 22 days | form 126-74 | MARKET 19.1% | 09:00 median 4.50 | Matchbook 5.10
    comment: Crystal Spring was fourth last time out, 22 days ago, and has a win to her name five starts back plus a second four starts back, while she has run on today's going before.
    DATA: model 17.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 27 Oct Bangor-on-Dee Hurdle 19.5f Good 7/10 fig 98; 19 Nov Warwick Hurdle 21f Soft 4/9 fig 94
    DATA for: Official rating 105, 10 lb above field average
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 9 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Race comments mention jumping mistakes in 2 of its last 2 runs
- Sevarana (hrs_53081483) | 6yo M | 168lb | OR 105 | draw 0 | jockey Jack Quinlan | trainer Richard Bandey (14d 0/3) | headgear h | last run 34 days | form 1213-3 | MARKET 17.4% | 09:00 median 5.00 | Matchbook 5.60
    comment: She has run on today's going and returns after 34 days, though 168 lb is a hefty burden.
    DATA: model 21.6% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 3 Feb Carlisle Hurdle 19.3f Good To Soft 1/7; 5 Mar Wincanton Hurdle 15.2f Good To Soft 3/13; 7 Nov Uttoxeter Hurdle 20f Good 3/9 fig 105
    DATA for: Best recent form figure 105, 9 lb above field average; Official rating 105, 10 lb above field average; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Race comments mention jumping mistakes in 2 of its last 3 runs
- Frisky Whiskey (hrs_58469236) | 5yo M | 167lb | OR 104 | draw 0 | jockey Brian Hughes | trainer Brian Ellison (14d 0/9) | headgear t | last run 15 days | form 432125 | MARKET 14.4% | 09:00 median 6.00 | Matchbook 6.80
    comment: Frisky Whiskey was fifth last time out after a second two starts back and a win three starts back, so she's been consistent and is fresh enough after 15 days, and she has run over today's trip and going.
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 2 Oct Hexham Hurdle 23.3f Good 1/5; 13 Nov Sedgefield Hurdle 27f Good 2/5 fig 103; 26 Nov Market Rasen Hurdle 23f Good To Soft 5/9 fig 100
    DATA for: Best recent form figure 103, 7 lb above field average; Official rating 104, 9 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Carries 8 lb more than average
- Man Maid (hrs_59678808) | 5yo M | 159lb | OR 96 | draw 0 | jockey Isabelle Ryder(5) | trainer Harriet Dickin (14d 1/7) | headgear - | last run 37 days | form 4U43-5 | MARKET 12.7% | 09:00 median 7.00 | Matchbook 7.40
    comment: Winless in her last five and fifth last time out, Man Maid is hard to fancy, though a third two starts back shows she can get involved and she has run over today's trip.
    DATA: model 9.2% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 16 Mar Ffos Las Hurdle 20f Soft 4/6; 2 Apr Chepstow Hurdle 23.6f Good To Soft 3/9; 4 Nov Chepstow Hurdle 19.5f Good To Soft 5/16 fig 85
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Best recent form figure 85, 11 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Fell or unseated in 1 of its last 5 jumps runs
- Laysoft (hrs_57686986) | 4yo F | 157lb | OR 95 | draw 0 | jockey Peter Kavanagh | trainer Joel Parkinson & Sue Smith (14d 2/17) | headgear - | last run 17 days | form 235-30 | MARKET 5.0% | 09:00 median 15.00 | Matchbook 22.00
    comment: Laysoft is winless in her last five but has been in the frame regularly, with a third two starts back and a second five starts back, though she was unplaced last time out. She has run on today's going and returns after 17 days, but 157 lb is a hefty burden for a midfield sort.
    DATA: model 5.3% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 26 Feb Wetherby Hurdle 19.7f Soft 5/6; 27 Oct Bangor-on-Dee Hurdle 19.5f Good 3/10 fig 95; 24 Nov Southwell Hurdle 20.5f Good 10/15
- Asa (hrs_32868115) | 7yo M | 155lb | OR 92 | draw 0 | jockey Joe Williamson | trainer Philip Kirby (14d 2/14) | headgear - | last run 34 days | form 38-7F9 | MARKET 3.8% | 09:00 median 23.00 | Matchbook 26.00
    comment: Asa has been out of form, finishing ninth last time out after a fall two starts back, and she has finished no better than seventh since a third five starts back.
    DATA: model 5.4% | style Held up (led 8% of runs) | runs in data 7 | last 3: 24 Sep Perth Hurdle 20.2f Good 7/12; 18 Oct Sedgefield Hurdle 20f Good F/8; 7 Nov Kelso Hurdle 21f Good 9/11 fig 84
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 84, 12 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions; Fell or unseated in 1 of its last 5 jumps runs; Pace: steady gallop likely, hard to come from off the pace
- Jax Belle (hrs_55148618) | 6yo M | 145lb | OR 82 | draw 0 | jockey David Noonan | trainer Lucy Wadham (14d 1/4) | headgear p | last run 29 days | form 036-67 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 32.00
    comment: The main risk is a 145 lb burden after a seventh last time out and two sixths before that.
    DATA: model 4.3% | style Held up (led 5% of runs) | runs in data 3 | last 3: 4 Feb Ludlow Hurdle 21.2f Soft 6/12; 29 Oct Stratford Hurdle 22f Good To Soft 6/9; 12 Nov Market Rasen Hurdle 20.5f Good To Soft 7/9
    DATA for: Carries 14 lb less than average
    DATA against: Official rating 82, 13 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Annie Nail (hrs_25026246) | 9yo M | 142lb | OR 76 | draw 0 | jockey Oscar Palmer(5) | trainer Peter Winks (14d 0/1) | headgear - | last run 39 days | form 12-36P | MARKET 1.1% | 09:00 median 67.00 | Matchbook 110.00
    comment: Annie Nail is hard to fancy after pulling up last time out, and her form has tailed off since a win five starts back, with a sixth two starts back following a third and a second.
    DATA: model 5.0% | style Held up (led 3% of runs) | runs in data 7 | last 3: 4 May Fakenham Chase 21.2f Good 3/5; 16 May Uttoxeter Chase 20.9f Good 6/10; 2 Nov Southwell Hurdle 24.5f Good PU/8
    DATA for: Carries 17 lb less than average
    DATA against: Official rating 76, 19 lb below field average; Pulled up in 1 of its last 5 jumps runs; Aged 9, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
