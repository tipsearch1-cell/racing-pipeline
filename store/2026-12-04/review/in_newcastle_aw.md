# Card review packet: Newcastle (AW), 2026-12-04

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
{"meeting": "newcastle_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 2:45 Newcastle (AW) | race_id rac_32306509612 | Midnite It's Actually Pretty Good Handicap Stakes
Flat | Class 5 | 2m56y | going Standard | AW | 10 runners | rating band 0-75 | age 4yo+
DATA pace: Strong pace - 3 habitual front-runners (Clansman, Free World, Uncle Liam). A contested lead should set things up for horses coming from behind.
- Sycamore Gap (hrs_38648876) | 6yo G | 126lb | OR 64 | draw 2 | jockey Oliver Stammers | trainer Grant Tuer (14d 0/8) | headgear - | last run 2 days | form 891314 | MARKET 28.9% | 09:00 median 3.00 | Matchbook 3.20 | CHECK (skip line 2.85)
    comment: Sycamore Gap has won twice in his last six, including a victory two starts back, but he was only fourth last time out and is back after just two days, which is a worry.
    DATA: model 23.6% | style Held up (led 3% of runs) | runs in data 7 | last 3: 29 Oct Southwell (AW) Flat 14f Standard 3/12 fig 55; 7 Nov Southwell (AW) Flat 16.5f Standard 1/10 fig 62; 2 Dec Southwell (AW) Flat 14f Standard 4/9 fig 62
    DATA for: Best recent form figure 62, 7 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Pace: a contested lead should suit its hold-up style
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Haveyoumissedme (hrs_22354612) | 8yo G | 135lb | OR 73 | draw 3 | jockey Andrew Mullen | trainer Iain Jardine (14d 0/15) | headgear - | last run 55 days | form 732482 | MARKET 22.8% | 09:00 median 3.75 | Matchbook 4.20
    comment: Haveyoumissedme steps out on the back of a second last time out, with a second and a third also among his last six runs, and he has run over today's trip and going before.
    DATA: model 14.9% | style Held up (led 3% of runs) | runs in data 9 | last 3: 25 Jul Newcastle Flat 12.4f Standard To Slow 4/13; 12 Sep Chester Flat 12.3f Soft 8/11; 10 Oct York Flat 13.9f Good To Soft 2/12
    DATA for: Official rating 73, 7 lb above field average; Last-run finishing speed +4.9% vs that field (finished strongly); Pace: a contested lead should suit its hold-up style
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Carries 7 lb more than average
- Naval Command (hrs_45192602) | 4yo G | 130lb | OR 68 | draw 8 | jockey Kaiya Fraser | trainer Rebecca Menzies (14d 1/20) | headgear tp | last run 13 days | form 595584 | MARKET 9.6% | 09:00 median 8.50 | Matchbook 10.50
    comment: The risk is a winless recent run, with a trainer struggling at 1/20 in the last 14 days.
    DATA: model 5.0% | style Held up (led 5% of runs) | runs in data 7 | last 3: 10 Sep Epsom Downs Flat 12f Good To Soft 5/6; 5 Nov Southwell (AW) Flat 12f Standard 8/9 fig 53; 21 Nov Newcastle (AW) Flat 12.5f Standard 4/9 fig 67
    DATA for: Best recent form figure 67, 12 lb above field average; Pace: a contested lead should suit its hold-up style
- Matched (hrs_27358926) | 7yo G | 131lb | OR 69 | draw 10 | jockey Oisin Orr | trainer Ruth Jefferson (14d 1/6) | headgear - | last run 265 days | form 5714/3 | MARKET 9.3% | 09:00 median 8.50 | Matchbook 11.50
    comment: The one real risk is a 265-day absence, which raises doubts over his fitness.
    DATA: model 9.2% | style Unknown | runs in data 1 | last 3: 14 Mar Southwell Flat 16.5f Standard 3/6
    DATA against: Returns from a 265-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Spooky Wooky (hrs_53960179) | 4yo G | 119lb | OR 57 | draw 1 | jockey Aiden Brookes | trainer Simon West (14d 0/2) | headgear tp | last run 13 days | form 6-74P2 | MARKET 8.7% | 09:00 median 9.00 | Matchbook 12.00
    comment: Winless in his last five, Spooky Wooky is hard to fancy, with a pulled up two starts back and a seventh four starts back hardly encouraging, but he was second last time out, only 13 days ago, and has run over today's trip and going.
    DATA: model 7.0% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 8 Aug Redcar Flat 14f Good To Firm 4/9; 11 Sep Chester Flat 15.9f Good To Soft PU/12; 21 Nov Newcastle (AW) Flat 12.5f Standard 2/9 fig 54
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 57, 9 lb below field average
- Free World (hrs_46881380) | 5yo G | 128lb | OR 66 | draw 5 | jockey Cieren Fallon | trainer Micky Hammond & Becky Smith (14d 1/14) | headgear t | last run 60 days | form 941482 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 16.00
    DATA: model 11.8% | style Leader (led 54% of runs) | runs in data 7 | last 3: 14 Aug Newmarket Flat 16f Good To Firm 4/6; 11 Sep Chester Flat 15.9f Good To Soft 8/12; 5 Oct Pontefract Flat 18f Good 2/6
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly)
    DATA against: Pace: likely to be taken on for the lead
- Sure And Stedfast (hrs_43604316) | 4yo G | 135lb | OR 73 | draw 4 | jockey Greg Fairley | trainer Ewan Whillans (14d 1/11) | headgear - | last run 46 days | form 531529 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.50
    comment: Sure And Stedfast arrives off a ninth last time out and a 46-day break, though a second two starts back and a win four starts back show he can perform, and he has run on today's going.
    DATA: model 10.0% | style Held up (led 5% of runs) | runs in data 9 | last 3: 21 Sep Hamilton Flat 12.1f Soft 5/12; 3 Oct Redcar Flat 14f Good 2/9; 19 Oct Pontefract Flat 18f Heavy 9/9
    DATA for: Official rating 73, 7 lb above field average; Pace: a contested lead should suit its hold-up style
    DATA against: Last-run finishing speed -4.9% vs that field (faded); Carries 7 lb more than average
- Clansman (hrs_22064812) | 8yo G | 131lb | OR 69 | draw 6 | jockey Billy Garritty | trainer Liam Bailey (14d 0/8) | headgear - | last run 64 days | form 331078 | MARKET 3.4% | 09:00 median 23.00 | Matchbook 32.00
    DATA: model 6.2% | style Leader (led 57% of runs) | runs in data 9 | last 3: 27 Jun Newcastle Flat 16.3f Standard To Slow 17/20; 29 Aug Beverley Flat 12.1f Soft 7/8; 1 Oct Newcastle Flat 12.4f Standard 8/11
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Pace: likely to be taken on for the lead
- Fleurman (hrs_20663391) | 8yo G | 129lb | OR 67 | draw 7 | jockey Dylan Hogan | trainer Patrick Morris (14d 2/19) | headgear p | last run 177 days | form 851355 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 42.00
    comment: The risk is a 177-day absence, plus back-to-back fifths and 129 lb.
    DATA: model 6.5% | style Prominent (led 8% of runs) | runs in data 8 | last 3: 6 Apr Kempton Flat 16f Standard To Slow 3/9; 21 May Haydock Flat 16.2f Soft 5/6; 10 Jun Kempton Flat 16f Standard To Slow 5/8
    DATA for: Has won at this trip or further
    DATA against: Returns from a 177-day break
- Uncle Liam (hrs_45256764) | 4yo G | 119lb | OR 57 | draw 9 | jockey Lauren Young(5) | trainer Jim Goldie (14d 1/21) | headgear h | last run 11 days | form 541330 | MARKET 2.2% | 09:00 median 34.00 | Matchbook 50.00
    comment: Unplaced last time out and a winner four starts back, Uncle Liam has drifted since, though a third two starts back and another three starts back show he can still hit the frame, and he has run on today's going.
    DATA: model 5.9% | style Leader (led 57% of runs) | runs in data 9 | last 3: 20 Sep Hamilton Flat 12.1f Heavy 3/6; 28 Sep Hamilton Flat 12.1f Soft 3/10; 23 Nov Newcastle (AW) Flat 10f Standard 10/11 fig 37
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 37, 18 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights); Official rating 57, 9 lb below field average; Pace: likely to be taken on for the lead

## 3:15 Newcastle (AW) | race_id rac_32306511549 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 6 | 1m2f42y | going Standard | AW | 14 runners | rating band 0-65 | age 3yo+
DATA pace: Lone leader - Saahir is the only habitual front-runner and may be allowed an easy lead.
- Titian (hrs_21926786) | 8yo G | 138lb | OR 63 | draw 11 | jockey Tom Kiely-Marshall(3) | trainer Julie Camacho (14d 1/17) | headgear b | last run 11 days | form 447733 | MARKET 15.8% | 09:00 median 5.00 | Matchbook 6.20 | CHECK (skip line 4.75)
    comment: Titian arrives in good heart, a third last time out and another third two starts back, only 11 days since his last run and he has run over today's trip and going before.
    DATA: model 9.8% | style Held up (led 5% of runs) | runs in data 8 | last 3: 25 Sep Haydock Flat 10.2f Soft 7/7; 30 Oct Newcastle (AW) Flat 10f Standard 3/14 fig 62; 23 Nov Newcastle (AW) Flat 10f Standard 3/11 fig 64
    DATA for: Best recent form figure 64, 9 lb above field average; Official rating 63, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Aged 8, older than most of this field
- Senor Campanaro (hrs_55634292) | 3yo G | 135lb | OR 62 | draw 9 | jockey Luke Morris | trainer David Killahena & Graeme McPherson (14d 0/9) | headgear - | last run 58 days | form 1-0829 | MARKET 13.2% | 09:00 median 6.00 | Matchbook 6.40
    comment: Senor Campanaro was a second two starts back but beaten into ninth last time out, and he returns after 58 days off, so fitness is a question.
    DATA: model 9.7% | style Held up (led 8% of runs) | runs in data 4 | last 3: 22 May Haydock Flat 8f Good To Soft 8/11; 17 Jun Ffos Las Flat 7.4f Soft 2/7; 7 Oct Kempton Flat 7f Standard To Slow 9/14
    DATA for: Official rating 62, 5 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Spirit of Nature (hrs_55731998) | 4yo G | 125lb | OR 50 | draw 4 | jockey Lauren Young(5) | trainer Jim Goldie (14d 1/21) | headgear - | last run 13 days | form 067204 | MARKET 9.7% | 09:00 median 8.00 | Matchbook 9.80
    comment: Winless in his last six, Spirit of Nature was a fourth last time out and a second three starts back, but he's been unplaced or beaten out of the frame otherwise, and the yard is 1/21 lately.
    DATA: model 7.7% | style Held up (led 3% of runs) | runs in data 7 | last 3: 25 Sep Newcastle Flat 12.4f Standard 2/12; 24 Oct Southwell (AW) Flat 12f Standard 13/14; 21 Nov Newcastle (AW) Flat 12.5f Standard 4/9 fig 44
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 44, 11 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 50, 7 lb below field average
- Saahir (hrs_55978580) | 4yo G | 131lb | OR 56 | draw 5 | jockey Tom Eaves | trainer Gihan Arnolda (14d 1/8) | headgear b (1st time) | last run 29 days | form -65002 | MARKET 9.6% | 09:00 median 8.00 | Matchbook 9.80
    comment: Saahir bounced back to form with a second last time out after a quiet spell, and he has run over today's trip and going before, but he is yet to win in his last five starts.
    DATA: model 8.7% | style Leader (led 29% of runs) | runs in data 5 | last 3: 30 Jan Southwell Flat 11.1f Standard 11/11; 26 Oct Redcar Flat 10f Heavy 11/14; 5 Nov Chelmsford (AW) Flat 10f Standard 2/14 fig 64
    DATA for: Best recent form figure 64, 9 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); First-time headgear; Pace: may get an uncontested lead
- Kartini (hrs_412692889) | 4yo F | 137lb | OR 62 | draw 7 | jockey Paul Mulrennan | trainer Simon Whitaker (14d 0/2) | headgear - | last run 13 days | form 547126 | MARKET 9.0% | 09:00 median 9.00 | Matchbook 10.00
    comment: Kartini was sixth last time out after a second two starts back and a win three starts back, and she is fresh enough after 13 days, having run over today's trip and going before.
    DATA: model 20.5% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 26 Oct Redcar Flat 10f Heavy 1/14 fig 65; 4 Nov Musselburgh Flat 12.5f Soft 2/11 fig 64; 21 Nov Newcastle (AW) Flat 12.5f Standard 6/9 fig 55
    DATA for: Best recent form figure 65, 10 lb above field average; Official rating 62, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Sutton Hoo (hrs_55303773) | 3yo G | 134lb | OR 61 | draw 6 | jockey Conor Whiteley(5) | trainer Stephen Hanlon (14d 0/12) | headgear tb | last run 35 days | form 100985 | MARKET 8.6% | 09:00 median 8.50 | Matchbook 11.50
    comment: The risk is a poor run of form, with a win six starts back his only success in his last six.
    DATA: model 7.1% | style Midfield (led 23% of runs) | runs in data 6 | last 3: 9 Sep Redcar Flat 10f Good 9/9; 25 Sep Newcastle Flat 12.4f Standard 8/12; 30 Oct Newcastle (AW) Flat 10f Standard 5/14 fig 60
    DATA for: Best recent form figure 60, 5 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Far Ahead (hrs_40919424) | 4yo G | 122lb | OR 47 | draw 3 | jockey Ethan Tindall(5) | trainer Richard & Peter Fahey (14d 0/13) | headgear - | last run 12 days | form 022278 | MARKET 6.0% | 09:00 median 11.00 | Matchbook 19.50
    comment: Far Ahead is winless in his last six, and an eighth last time out followed by a seventh two starts back is hard to like, though he was second three starts back, a second four starts back and another second five starts back.
    DATA: model 4.3% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 29 Jun Pontefract Flat 8f Good 2/9; 31 Oct Southwell (AW) Flat 8f Standard 7/12 fig 44; 22 Nov Lingfield (AW) Flat 10f Standard 8/12 fig 42
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 44, 11 lb below field average; Official rating 47, 10 lb below field average; Trainer 0 wins from 13 runs, last 14 days
- Naturalia (hrs_35881223) | 5yo M | 132lb | OR 57 | draw 12 | jockey Shay Farmer(5) | trainer Donald Whillans (14d 0/1) | headgear - | last run 30 days | form 184434 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 17.50
    comment: Fourth last time out, a third two starts back and another fourth three starts back show Naturalia is consistent, and she has run over today's trip and going before after 30 days off.
    DATA: model 10.6% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 8 Oct Ayr Flat 10f Heavy 4/12; 23 Oct Doncaster Flat 10f Heavy 3/18 fig 64; 4 Nov Musselburgh Flat 12.5f Soft 4/11 fig 64
    DATA for: Best recent form figure 64, 9 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Last-run finishing speed +3.3% vs that field (finished strongly); Has won at this trip or further
- Magic Runner (hrs_46078081) | 4yo F | 122lb | OR 47 | draw 14 | jockey James Sullivan | trainer Ruth Carr (14d 3/18) | headgear - | last run 31 days | form 768934 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 18.50
    comment: Winless in her last six, Magic Runner is hard to fancy, though a fourth last time out and a third two starts back show some improvement, and she has run over today's trip and going before.
    DATA: model 3.8% | style Held up (led 3% of runs) | runs in data 14 | last 3: 29 Sep Wolverhampton Flat 9.5f Standard 9/13; 19 Oct Southwell (AW) Flat 11f Standard 3/9 fig 50; 3 Nov Wolverhampton (AW) Flat 12f Standard 4/11 fig 50
    DATA for: Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further; Carries 10 lb less than average
    DATA against: Best recent form figure 50, 5 lb below field average; Official rating 47, 10 lb below field average
- Lone Piper (hrs_40514670) | 5yo G | 140lb | OR 65 | draw 8 | jockey Rowan Scott | trainer Phillip Makin (14d 1/6) | headgear p | last run 11 days | form 77-879 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 17.00
    comment: The big risk is form figures of ninth last time out and no better than a seventh in his last five, leaving him winless.
    DATA: model 4.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 12 Oct Musselburgh Flat 8.9f Good To Soft 8/8; 30 Oct Newcastle (AW) Flat 8f Standard 7/10 fig 61; 23 Nov Newcastle (AW) Flat 10f Standard 9/11 fig 49
    DATA for: Best recent form figure 61, 6 lb above field average; Official rating 65, 8 lb above field average
    DATA against: Poor recent finishing positions; Carries 8 lb more than average
- Palavar (hrs_49389277) | 4yo G | 134lb | OR 59 | draw 10 | jockey Oisin Orr | trainer Daragh Bourke (14d 1/5) | headgear - | last run 58 days | form 46790- | MARKET 4.6% | 09:00 median 17.00 | Matchbook 20.00
    comment: The main risk is a 58-day absence and a 134 lb burden from stall 10.
    DATA: model 2.0% | style Held up (led 5% of runs) | runs in data 3 | last 3: 24 Apr Perth Hurdle 16.2f Good 7/8; 9 May Hexham Hurdle 16.2f Good To Soft PU/6; 7 Oct Sedgefield Hurdle 16.8f Good PU/9
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Poor recent finishing positions
- Nita (hrs_52054079) | 6yo M | 129lb | OR 54 | draw 2 | jockey Shane Gray | trainer G A Kingston (14d 0/0) | headgear - | last run 44 days | form 730-00 | MARKET 4.0% | 09:00 median 19.00 | Matchbook 27.00
    comment: Nita is winless in her last five and unplaced in her last three, though a third four starts back shows she can pick up a cheque, and she has run over today's trip and going.
    DATA: model 5.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 7 Jun Navan Flat 13f Good 11/14; 21 Oct Navan (IRE) Flat 14f Yielding 10/23 fig 49
    DATA against: Best recent form figure 49, 6 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Tiberio Force (hrs_29931608) | 7yo G | 125lb | OR 50 | draw 13 | jockey Lewis Edmunds | trainer Simon Whitaker (14d 0/2) | headgear v | last run 49 days | form 891370 | MARKET 2.0% | 09:00 median 29.00 | Matchbook 75.00
    comment: Tiberio Force was unplaced last time out and a seventh two starts back, so it's hard to fancy him, though he did win four starts back and has run over today's trip and going before.
    DATA: model 2.8% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 22 Sep Beverley Flat 9.9f Good 3/12; 2 Oct Newcastle Flat 10.2f Standard 7/9; 16 Oct Redcar Flat 10f Good 10/14 fig 41
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 41, 14 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 50, 7 lb below field average
- Chicago Storm (hrs_29593102) | 7yo G | 139lb | OR 64 | draw 1 | jockey Amie Waugh(3) | trainer Barry Murtagh (14d 0/2) | headgear - | last run 13 days | form 5-4167 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    comment: Chicago Storm has run over today's trip and going and was a winner three starts back, but he has slipped to a sixth and then a seventh since, so he arrives 13 days after his last run needing a revival.
    DATA: model 2.5% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 22 Oct Carlisle Hurdle 20f Good 13/13; 3 Nov Sedgefield Hurdle 17f Good PU/11; 21 Nov Newcastle (AW) Flat 12.5f Standard 7/9 fig 49
    DATA for: Official rating 64, 7 lb above field average; Has won at this trip or further
    DATA against: Best recent form figure 49, 6 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 7 lb more than average

## 3:45 Newcastle (AW) | race_id rac_32306513486 | All-Weather Championship Is Back EBF Restricted Novice Stakes (For Horses In Bands C And D) (GBB Race)
Flat | Class 4 | 5f | going Standard | AW | 5 runners | rating band - | age 2yo
DATA pace: Strong pace - 3 habitual front-runners (Cyberspace, Ranting Duke, Madeleine). A contested lead should set things up for horses coming from behind.
- Ranting Duke (hrs_63033985) | 2yo G | 133lb | OR 80 | draw 2 | jockey Oisin Orr | trainer Edward Bethell (14d 2/16) | headgear p (1st time) | last run 123 days | form 5D79 | MARKET 41.0% | 09:00 median 2.10 | Matchbook 2.42
    DATA: model 10.5% | style Prominent (led 54% of runs) | runs in data 4 | last 3: 14 May York Flat 6f Good 2/15; 4 Jul Naas Flat 8f Good 7/7; 3 Aug Naas Flat 5.9f Good 9/11
    DATA for: Official rating 80, 8 lb above field average; First-time headgear
    DATA against: Last-run finishing speed -2.3% vs that field (faded); Returns from a 123-day break
- Cyberspace (hrs_17391718050) | 2yo G | 133lb | OR 70 | draw 5 | jockey Conor Whiteley(5) | trainer Bryan Smart (14d 0/11) | headgear - | last run 11 days | form 52222 | MARKET 34.4% | 09:00 median 2.63 | Matchbook 2.76
    DATA: model 48.0% | style Leader (led 54% of runs) | runs in data 5 | last 3: 28 Sep Hamilton Flat 5f Soft 2/6; 27 Oct Catterick Flat 5f Soft 2/9 fig 66; 23 Nov Newcastle (AW) Flat 5f Standard 2/7 fig 69
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Pace: likely to be taken on for the lead
- Eleven Eighty Two (hrs_65036111) | 2yo F | 125lb | OR 67 | draw 4 | jockey Andrew Mullen | trainer Ben Haslam (14d 0/11) | headgear - | last run 11 days | form 422684 | MARKET 8.8% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 16.0% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 27 Jul Ripon Flat 6f Good To Firm 6/6; 30 Aug Beverley Flat 5f Heavy 8/13; 23 Nov Newcastle (AW) Flat 5f Standard 4/7 fig 59
    DATA against: Official rating 67, 5 lb below field average; Trainer 0 wins from 11 runs, last 14 days
- Madeleine (hrs_60820697) | 2yo F | 128lb | OR - | draw 1 | jockey Luke Morris | trainer Archie Watson (14d 0/4) | headgear - | last run 231 days | form 3 | MARKET 8.2% | 09:00 median 11.00 | Matchbook 12.00
    DATA: model 19.1% | style Leader (led 57% of runs) | runs in data 1 | last 3: 17 Apr Bath Flat 5f Good To Soft 3/13
    DATA against: Returns from a 231-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: likely to be taken on for the lead
- Melody Man (hrs_63811006) | 2yo G | 133lb | OR - | draw 3 | jockey James Sullivan | trainer John & Sean Quinn (14d 0/9) | headgear - | last run 66 days | form 63 | MARKET 7.7% | 09:00 median 11.00 | Matchbook 13.50
    DATA: model 6.3% | style Held up (led 8% of runs) | runs in data 2 | last 3: 14 Aug Thirsk Flat 6f Good 6/11; 29 Sep Ayr Flat 6f Heavy 3/6
    DATA for: Pace: a contested lead should suit its hold-up style
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on

## 4:15 Newcastle (AW) | race_id rac_32306515423 | AWC Finals Day At Newcastle 26th March Handicap Stakes
Flat | Class 5 | 1m5y | going Standard | AW | 6 runners | rating band 0-75 | age 3yo
DATA pace: Even - Two likely leaders (Keogie, Warning Symbol). A fair, even gallop is most likely.
- Yimmna (hrs_65036055) | 3yo F | 135lb | OR 74 | draw 4 | jockey Cieren Fallon | trainer William Haggas (14d 4/27) | headgear - | last run 9 days | form 722322 | MARKET 43.4% | 09:00 median 2.10 | Matchbook 2.20
    comment: Yimmna arrives fit, back after nine days, and has been runner-up last time out and two starts back, plus a third three starts back, while having run over today's trip and going before.
    DATA: model 30.7% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 9 Sep Kempton Flat 7f Standard To Slow 3/7; 26 Oct Southwell (AW) Flat 8f Standard 2/9 fig 80; 25 Nov Newcastle (AW) Flat 8f Standard 2/9 fig 73
    DATA for: Best recent form figure 80, 17 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
- Warning Symbol (hrs_52054310) | 3yo G | 134lb | OR 73 | draw 5 | jockey George Wood | trainer James Owen (14d 6/51) | headgear - | last run 51 days | form -1P593 | MARKET 22.7% | 09:00 median 4.00 | Matchbook 4.30
    comment: The risk is a 51-day layoff, with a ninth two starts back showing his form can be patchy.
    DATA: model 14.5% | style Leader (led 72% of runs) | runs in data 5 | last 3: 24 Sep Newmarket Flat 8f Good 5/12; 5 Oct Yarmouth Flat 10.1f Good To Firm 9/9; 14 Oct Kempton (AW) Flat 8f Standard / Slow 3/10 fig 77
    DATA for: Best recent form figure 77, 14 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Darkwing (hrs_54644730) | 3yo F | 128lb | OR 67 | draw 6 | jockey Callum Rodriguez | trainer David O'Meara (14d 3/13) | headgear h (1st time) | last run 39 days | form 55-5 | MARKET 13.7% | 09:00 median 6.50 | Matchbook 7.00
    comment: Darkwing has finished fifth in each of her last three starts and is yet to win in that spell, which makes her hard to fancy, though she has run over today's trip and going and returns after 39 days.
    DATA: model 11.1% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 26 Oct Southwell (AW) Flat 6f Standard 5/10 fig 44
    DATA for: Trainer 23% wins (3/13), last 14 days; First-time headgear
    DATA against: Best recent form figure 44, 19 lb below field average; Recent figures 23 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on
- Ephron (hrs_56065982) | 3yo G | 130lb | OR 69 | draw 1 | jockey Conor Whiteley(5) | trainer Gemma Tutty (14d 3/14) | headgear - | last run 9 days | form 271675 | MARKET 12.5% | 09:00 median 7.00 | Matchbook 8.00
    comment: Ephron showed he can win when successful four starts back, and he's quick to return after nine days, having run over today's trip and going before.
    DATA: model 13.7% | style Held up (led 8% of runs) | runs in data 8 | last 3: 19 Aug Carlisle Flat 7.8f Soft 6/9; 15 Sep Redcar Flat 8f Good 7/13; 25 Nov Newcastle (AW) Flat 8f Standard 5/9 fig 64
    DATA for: Trainer 21% wins (3/14), last 14 days; Has won at this trip or further
- Keogie (hrs_62583087) | 3yo G | 134lb | OR 73 | draw 2 | jockey P. J. McDonald | trainer Geoffrey Harker (14d 1/4) | headgear h (1st time) | last run 35 days | form 386245 | MARKET 6.0% | 09:00 median 15.00 | Matchbook 17.00
    comment: Keogie has been in the frame without a win lately, with a second three starts back and a fourth two runs ago, and he has run over today's trip and going before.
    DATA: model 22.0% | style Leader (led 43% of runs) | runs in data 8 | last 3: 1 Sep Gowran Park Flat 7f Yielding 2/14; 21 Sep Listowel Flat 8f Yielding 4/14; 30 Oct Newcastle (AW) Flat 7f Standard 5/9 fig 63
    DATA for: First-time headgear
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights)
- Kody B (hrs_56127701) | 3yo G | 129lb | OR 68 | draw 3 | jockey Shane Gray | trainer Craig Lidster (14d 0/5) | headgear p | last run 35 days | form 667189 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 70.00
    comment: Kody B has finished ninth and eighth in his last two outings after a win three starts back, and he has been beaten in three other recent runs, so he is hard to fancy.
    DATA: model 8.0% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 1 Oct Newcastle Flat 7.1f Standard 1/10; 17 Oct Southwell (AW) Flat 7f Standard 8/9 fig 52; 30 Oct Newcastle (AW) Flat 6f Standard 9/9 fig 49
    DATA against: Best recent form figure 52, 11 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights)

## 4:45 Newcastle (AW) | race_id rac_32306517360 | Make The Move To Midnite Handicap Stakes
Flat | Class 4 | 5f | going Standard | AW | 10 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Paddy's Day (hrs_29227226) | 6yo G | 135lb | OR 79 | draw 5 | jockey Alex Jary(3) | trainer Nigel Tinkler (14d 0/3) | headgear t | last run 15 days | form 966354 | MARKET 21.2% | 09:00 median 4.00 | Matchbook 4.50 | CHECK (skip line 3.80)
    DATA: model 16.7% | style Prominent (led 5% of runs) | runs in data 14 | last 3: 16 Oct Newcastle (AW) Flat 5f Standard 3/11 fig 79; 30 Oct Newcastle (AW) Flat 5f Standard 5/12 fig 83; 19 Nov Newcastle (AW) Flat 5f Standard 4/14 fig 79
    DATA for: Best recent form figure 83, 11 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 79, 5 lb above field average
    DATA against: Carries 5 lb more than average
- Oriental Prince (hrs_40205844) | 5yo G | 131lb | OR 75 | draw 1 | jockey Paul Mulrennan | trainer Jim Goldie (14d 1/21) | headgear - | last run 15 days | form 261492 | MARKET 21.0% | 09:00 median 3.75 | Matchbook 4.70
    comment: Oriental Prince bounces back from a ninth with a second last time out, and he has run over today's trip and going before, but one win in his last six and a yard in poor form (1/21) temper the enthusiasm.
    DATA: model 10.4% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 17 Sep Ayr Flat 5f Soft 4/20; 23 Oct Doncaster Flat 6f Heavy 9/11 fig 51; 19 Nov Newcastle (AW) Flat 5f Standard 2/14 fig 76
    DATA for: Best recent form figure 76, 4 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further
- Big Fun (hrs_50433670) | 3yo G | 129lb | OR 73 | draw 10 | jockey Kevin Stott | trainer Kevin Ryan (14d 0/5) | headgear - | last run 57 days | form 476249 | MARKET 19.1% | 09:00 median 4.33 | Matchbook 4.90
    comment: The main risk is a ninth last time out and 57 days off, so he must bounce back from 129 lb in stall 10.
    DATA: model 8.5% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 22 Aug Chester Flat 5.1f Good To Soft 2/6; 13 Sep Doncaster Flat 5f Good 4/10; 8 Oct Ayr Flat 6f Heavy 9/11
    DATA against: Last-run finishing speed -2.2% vs that field (faded)
- Changeofmind (hrs_30765112) | 6yo G | 131lb | OR 75 | draw 9 | jockey David Nolan | trainer Declan Carroll (14d 1/6) | headgear - | last run 15 days | form 307549 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 7.00
    DATA: model 14.4% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 19 Oct Pontefract Flat 5f Heavy 5/9 fig 78; 7 Nov Southwell (AW) Flat 5f Standard 4/14 fig 78; 19 Nov Newcastle (AW) Flat 5f Standard 9/14 fig 70
    DATA for: Best recent form figure 78, 6 lb above field average; Has won at this trip or further
- Beaumadier (hrs_29748383) | 6yo G | 130lb | OR 74 | draw 8 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 2/26) | headgear - | last run 10 days | form 558104 | MARKET 6.9% | 09:00 median 12.00 | Matchbook 14.50
    comment: Beaumadier is hard to fancy, having won only once in his last six outings, with a fourth last time out the best of his recent efforts since a win three starts back.
    DATA: model 14.4% | style Midfield (led 29% of runs) | runs in data 17 | last 3: 20 Oct Newcastle (AW) Flat 5f Standard 1/13 fig 74; 17 Nov Southwell (AW) Flat 5f Standard 11/13 fig 61; 24 Nov Wolverhampton (AW) Flat 5f Standard 4/9 fig 78
    DATA for: Best recent form figure 78, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Sea Cookie (hrs_54337437) | 3yo G | 135lb | OR 79 | draw 3 | jockey James Sullivan | trainer Ruth Carr (14d 3/18) | headgear - | last run 80 days | form 110203 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 19.00
    comment: Sea Cookie arrives with a third last time out, a second three starts back and a pair of wins five and six starts back, and he has run over today's trip and going before.
    DATA: model 13.9% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 9 Aug Leicester Flat 6f Good To Firm 2/4; 22 Aug Newmarket Flat 6f Good 11/13; 15 Sep Yarmouth Flat 5.2f Good To Soft 3/6
    DATA for: Official rating 79, 5 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 5 lb more than average
- Dark Kestrel (hrs_31492755) | 6yo G | 123lb | OR 67 | draw 4 | jockey Cam Hardie | trainer Antony Brittain (14d 1/15) | headgear tv | last run 17 days | form 673860 | MARKET 4.7% | 09:00 median 15.00 | Matchbook 24.00
    comment: Dark Kestrel is yet to win in his last six, with just a third four starts back to show and unplaced last time out, so he's hard to fancy.
    DATA: model 3.9% | style Held up (led 4% of runs) | runs in data 14 | last 3: 6 Jul Wolverhampton Flat 6.1f Standard 8/11; 21 Jul Nottingham Flat 6.1f Good To Firm 6/8; 17 Nov Southwell (AW) Flat 5f Standard 10/13 fig 60
    DATA for: Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 60, 12 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 67, 7 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Our Absent Friends (hrs_20977796) | 8yo G | 127lb | OR 71 | draw 7 | jockey Rowan Scott | trainer Tristan Davidson (14d 0/1) | headgear - | last run 15 days | form 339200 | MARKET 3.3% | 09:00 median 23.00 | Matchbook 34.00
    comment: Unplaced in his last two outings and yet to win in his last six starts, he is hard to fancy, though a second three starts back and a third five starts back show he can get involved.
    DATA: model 4.8% | style Prominent (led 23% of runs) | runs in data 20 | last 3: 3 Oct Redcar Flat 5f Good 2/13; 16 Oct Haydock Flat 5f Heavy 14/14 fig 17; 19 Nov Newcastle (AW) Flat 5f Standard 11/14 fig 60
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 60, 12 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights)
- Curious Rover (hrs_36555512) | 5yo G | 127lb | OR 71 | draw 2 | jockey William Pyle | trainer Katie Scott (14d 0/8) | headgear t (1st time) | last run 15 days | form 400530 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 34.00
    comment: Curious Rover was unplaced last time out, though he managed a third two starts back, and he's yet to win in his last six outings.
    DATA: model 9.1% | style Midfield (led 23% of runs) | runs in data 12 | last 3: 16 Oct Newcastle (AW) Flat 5f Standard 5/11 fig 71; 5 Nov Southwell (AW) Flat 6f Standard 3/9 fig 75; 19 Nov Newcastle (AW) Flat 5f Standard 14/14 fig 51
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Master of My Fate (hrs_35840875) | 5yo G | 131lb | OR 75 | draw 6 | jockey Tom Eaves | trainer John & Sean Quinn (14d 0/9) | headgear - | last run 15 days | form 078000 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 50.00
    comment: Master of My Fate has been unplaced in his last three outings and is winless in his last six, but he is back after just 15 days and has run over today's trip and going before.
    DATA: model 3.9% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 25 Jul Chester Flat 5.1f Good 11/11; 7 Nov Southwell (AW) Flat 5f Standard 13/14 fig 64; 19 Nov Newcastle (AW) Flat 5f Standard 13/14 fig 62
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 64, 8 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Trainer 0 wins from 9 runs, last 14 days; Poor recent finishing positions

## 5:15 Newcastle (AW) | race_id rac_32306519297 | AWC Season 14 Has Begun Handicap Stakes (Div I)
Flat | Class 6 | 1m5y | going Standard | AW | 14 runners | rating band 0-55 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Victory Sound (hrs_39961719) | 4yo G | 131lb | OR 51 | draw 9 | jockey Rhys Elliott(5) | trainer Mark Usher (14d 2/13) | headgear - | last run 2 days | form 532616 | MARKET 24.7% | 09:00 median 3.25 | Matchbook 3.70 | CHECK (skip line 3.09)
    comment: The main risk is a quick turnaround, just two days after a sixth last time out.
    DATA: model 10.9% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 21 Nov Lingfield (AW) Flat 8f Standard 6/11 fig 49; 25 Nov Newcastle (AW) Flat 7f Standard 1/12 fig 59; 2 Dec Newcastle (AW) Flat 7f Standard 6/10 fig 48
    DATA for: Best recent form figure 59, 8 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped)
- Perfect Judgement (hrs_36234625) | 5yo G | 135lb | OR 55 | draw 13 | jockey Clifford Lee | trainer Hugo Palmer (14d 1/10) | headgear - | last run 77 days | form 750258 | MARKET 19.9% | 09:00 median 4.00 | Matchbook 4.70
    DATA: model 14.0% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 12 Aug Gowran Park Flat 9.5f Good To Firm 2/16; 2 Sep Navan Flat 8.1f Good 5/16; 18 Sep Dundalk Flat 8f Standard 8/14
    DATA for: Official rating 55, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Concert Boy (hrs_29917818) | 6yo G | 135lb | OR 55 | draw 2 | jockey Sean Dylan Bowen | trainer Katie Scott (14d 0/8) | headgear b | last run 11 days | form 064152 | MARKET 13.0% | 09:00 median 6.00 | Matchbook 7.20
    comment: The risk is a mixed record, with a fifth two starts back, while he carries 135 lb from draw 2.
    DATA: model 13.3% | style Held up (led 3% of runs) | runs in data 18 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 1/11 fig 55; 21 Nov Newcastle (AW) Flat 8f Standard 5/13 fig 52; 23 Nov Newcastle (AW) Flat 8f Standard 2/14 fig 65
    DATA for: Best recent form figure 65, 14 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Official rating 55, 6 lb above field average; Last-run finishing speed +5.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Labiche (hrs_50435105) | 3yo G | 127lb | OR 48 | draw 10 | jockey Cieren Fallon | trainer James Owen (14d 6/51) | headgear - | last run 13 days | form 035469 | MARKET 8.6% | 09:00 median 9.00 | Matchbook 11.00
    comment: Labiche is yet to win in his last six, with a ninth last time out following a sixth and a fourth, though a third five starts back shows he can reach the frame. He's fresh from a 13-day break and has run over today's trip and going, but he's drifting in the wrong direction.
    DATA: model 9.7% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 2 Nov Wolverhampton (AW) Flat 8.5f Standard 4/8 fig 47; 5 Nov Chelmsford (AW) Flat 10f Standard 6/14 fig 52; 21 Nov Lingfield (AW) Flat 8f Standard 9/10 fig 33
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
- Mercurius Power (hrs_21963634) | 8yo G | 130lb | OR 50 | draw 1 | jockey Lewis Edmunds | trainer Jessica Macey (14d 0/1) | headgear tp | last run 34 days | form 525444 | MARKET 6.3% | 09:00 median 13.00 | Matchbook 15.00
    comment: Mercurius Power has finished fourth in each of his last three starts and was second five runs back, so he's consistent but yet to win in that spell. He has run over today's trip and going, though 130 lb from stall 1 and a 34-day break leave questions.
    DATA: model 8.8% | style Midfield (led 3% of runs) | runs in data 13 | last 3: 24 Sep Southwell Flat 8.1f Standard 4/13; 10 Oct Southwell Flat 8.1f Standard 4/12; 31 Oct Southwell (AW) Flat 8f Standard 4/12 fig 50
    DATA against: Aged 8, older than most of this field
- Saxon Prince (hrs_57471113) | 3yo G | 132lb | OR 53 | draw 3 | jockey James Sullivan | trainer John & Sean Quinn (14d 0/9) | headgear tb | last run 15 days | form 096406 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 18.00
    DATA: model 7.3% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 8 Oct Ayr Flat 7.2f Heavy 4/10; 16 Oct Redcar Flat 7f Good 12/18 fig 47; 19 Nov Newcastle (AW) Flat 7f Standard 6/13 fig 54
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Sovereign Class (hrs_48818924) | 4yo F | 128lb | OR 48 | draw 8 | jockey Oliver Stammers | trainer Grant Tuer (14d 0/8) | headgear - | last run 9 days | form 600626 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 22.00
    comment: Sovereign Class was sixth last time out just nine days ago, though a second two starts back shows she can pick up a cheque, and she has run over today's trip and going.
    DATA: model 5.8% | style Held up (led 3% of runs) | runs in data 7 | last 3: 21 Sep Hamilton Flat 6f Soft 6/7; 29 Oct Southwell (AW) Flat 7f Standard 2/12 fig 62; 25 Nov Newcastle (AW) Flat 7f Standard 6/12 fig 45
    DATA for: Best recent form figure 62, 11 lb above field average; Recent figures 14 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Bantz (hrs_39059769) | 4yo G | 126lb | OR 45 | draw 4 | jockey Tom Eaves | trainer Alan Brown (14d 0/6) | headgear b | last run 92 days | form 797073 | MARKET 4.9% | 09:00 median 13.00 | Matchbook 24.00
    comment: Bantz showed a bit of promise when third last time out, but he is winless in his last six and was a seventh two starts back, while a 92-day absence raises fitness questions.
    DATA: model 3.4% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 12 Aug Beverley Flat 7.3f Good To Firm 11/13; 24 Aug Musselburgh Flat 8f Good 7/13; 3 Sep Newcastle Flat 7.1f Standard 3/12
    DATA against: Returns from a 92-day break
- Elias Escape (hrs_64168104) | 3yo C | 129lb | OR 50 | draw 7 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 0/13) | headgear - | last run 31 days | form 588397 | MARKET 3.4% | 09:00 median 21.00 | Matchbook 32.00
    comment: Winless in his last six, Elias Escape was seventh last time out 31 days ago, though he has run over today's trip and going before and was third three starts back.
    DATA: model 4.4% | style Held up (led 4% of runs) | runs in data 6 | last 3: 18 Sep Wolverhampton Flat 7.2f Standard 3/8; 2 Oct Newcastle Flat 7.1f Standard 9/12; 3 Nov Wolverhampton (AW) Flat 7f Standard 7/10 fig 42
    DATA against: Best recent form figure 42, 9 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Trainer 0 wins from 13 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Lady Delila (hrs_32401635) | 6yo M | 127lb | OR 47 | draw 12 | jockey Alexandra Egan(5) | trainer Patrick Morris (14d 2/19) | headgear p | last run 10 days | form 848150 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 48.00
    comment: Lady Delila was unplaced last time out and a fifth two starts back, so the form is patchy despite a win three starts back, and she has run over today's trip and going.
    DATA: model 6.3% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 13 Oct Wolverhampton Flat 7.2f Standard 1/9; 27 Oct Wolverhampton (AW) Flat 7f Standard 5/11 fig 43; 24 Nov Lingfield (AW) Flat 7f Standard 12/13 fig 34
    DATA against: Best recent form figure 43, 8 lb below field average
- Kinross Claret (hrs_42326529) | 4yo G | 133lb | OR 53 | draw 6 | jockey Lexie Clarkson(7) | trainer Lucinda Russell & Michael Scudamore (14d 1/22) | headgear - | last run 30 days | form 63-709 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 55.00
    comment: Kinross Claret has been out of sorts, a ninth last time out and winless in his last five, though a third four starts back shows he can run a bit and he has run over today's trip and going.
    DATA: model 6.5% | style Held up (led 4% of runs) | runs in data 3 | last 3: 29 Mar Doncaster Flat 8f Good To Soft 7/22; 23 Oct Doncaster Flat 10f Heavy 14/18; 4 Nov Musselburgh Flat 12.5f Soft 9/11 fig 30
    DATA against: Best recent form figure 30, 21 lb below field average; Recent figures 23 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Sorted (hrs_52709475) | 3yo G | 127lb | OR 48 | draw 14 | jockey Luke Morris | trainer Mark Loughnane (14d 2/26) | headgear - | last run 164 days | form -42349 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 50.00
    comment: Winless in his last five and beaten into ninth last time out, 164 days ago, Sorted is hard to fancy, though a second four starts back and a third three starts back show he can get involved, and he has run over today's trip and going.
    DATA: model 4.7% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 24 Mar Wolverhampton Flat 8.6f Standard 3/8; 16 Jun Wolverhampton Flat 8.6f Standard 4/10; 23 Jun Ffos Las Flat 8f Good 9/10
    DATA against: Last-run finishing speed -7.2% vs that field (faded); Returns from a 164-day break
- Top Gun Tina (hrs_36515731) | 6yo M | 126lb | OR 44 | draw 11 | jockey Gina Mangan | trainer David Thompson (14d 1/6) | headgear - | last run 95 days | form 658546 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 85.00
    comment: Top Gun Tina is winless in her last six, with finishes of sixth last time out, a fourth two starts back and nothing better since, and a 95-day layoff adds to the doubts. She has run over today's trip and going, and an official mark of 44 is low, but she is hard to fancy.
    DATA: model 3.0% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 20 Apr Newcastle Flat 8f Standard 5/14; 4 Jul Carlisle Flat 7.8f Good 4/9; 31 Aug Ripon Flat 9.8f Soft 6/10
    DATA for: Last-run finishing speed +2.8% vs that field (finished strongly)
    DATA against: Official rating 44, 5 lb below field average; Returns from a 95-day break
- Wheres The Crumpet (hrs_28399903) | 8yo M | 126lb | OR 42 | draw 5 | jockey Aiden Brookes | trainer David Thompson (14d 1/6) | headgear p | last run 95 days | form 009885 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 170.00
    comment: Winless in her last six, Wheres The Crumpet has finished eighth and eighth before a fifth last time out, but that run was 95 days ago and she looks short of the class needed.
    DATA: model 1.7% | style Held up (led 3% of runs) | runs in data 9 | last 3: 4 Jul Carlisle Flat 7.8f Good 8/9; 25 Jul Newcastle Flat 8f Standard To Slow 8/12; 31 Aug Ripon Flat 9.8f Soft 5/10
    DATA against: Official rating 42, 7 lb below field average; Returns from a 95-day break; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 5:45 Newcastle (AW) | race_id rac_32306887327 | AWC Season 14 Has Begun Handicap Stakes (Div II)
Flat | Class 6 | 1m5y | going Standard | AW | 13 runners | rating band 0-55 | age 3yo+
DATA pace: Even - Two likely leaders (Pallas Lord, One More Bottle). A fair, even gallop is most likely.
- Spent All Me Money (hrs_51308348) | 4yo G | 135lb | OR 55 | draw 3 | jockey Clifford Lee | trainer Hugo Palmer (14d 1/10) | headgear p | last run 86 days | form -00030 | MARKET 26.2% | 09:00 median 3.00 | Matchbook 3.50 | CHECK (skip line 2.85)
    DATA: model 8.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 1 Aug Galway Flat 7f Good To Yielding 11/13; 7 Aug Gowran Park Flat 7f Good 3/12; 9 Sep Cork Flat 7f Good 11/22
    DATA for: Official rating 55, 6 lb above field average
    DATA against: Carries 5 lb more than average
- Book of Life (hrs_31966137) | 6yo G | 132lb | OR 52 | draw 12 | jockey David Nolan | trainer Patrick Morris (14d 2/19) | headgear p | last run 14 days | form 324433 | MARKET 20.0% | 09:00 median 4.00 | Matchbook 4.50
    comment: Book of Life is a consistent sort, third last time out, another third two starts back and a second five starts back, and he returns after just 14 days having run over today's trip and going. Yet to win in his last six, that lack of a recent success is the one concern.
    DATA: model 16.6% | style Held up (led 3% of runs) | runs in data 19 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 4/10 fig 52; 6 Nov Newcastle (AW) Flat 8f Standard 3/14 fig 53; 20 Nov Wolverhampton (AW) Flat 8.5f Standard 3/13 fig 55
    DATA for: Best recent form figure 55, 13 lb above field average; Good recent finishing positions
- Pallas Lord (hrs_24651375) | 8yo G | 129lb | OR 49 | draw 11 | jockey Sean Kirrane | trainer Donald Whillans (14d 0/1) | headgear t | last run 11 days | form 400005 | MARKET 10.0% | 09:00 median 7.50 | Matchbook 9.40
    comment: Pallas Lord is winless in his last six, though a fifth last time out, just 11 days ago, offers some encouragement, and he has run over today's trip and going before.
    DATA: model 3.3% | style Leader (led 43% of runs) | runs in data 16 | last 3: 30 Oct Newcastle (AW) Flat 7f Standard 10/10 fig 23; 6 Nov Newcastle (AW) Flat 8f Standard 11/14 fig 43; 23 Nov Newcastle (AW) Flat 8f Standard 5/14 fig 57
    DATA for: Best recent form figure 57, 15 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped)
    DATA against: Aged 8, older than most of this field
- Kameel (hrs_48258714) | 4yo G | 131lb | OR 51 | draw 13 | jockey Lewis Edmunds | trainer Jessica Macey (14d 0/1) | headgear p | last run 63 days | form 445526 | MARKET 8.1% | 09:00 median 9.50 | Matchbook 11.50
    comment: Kameel is yet to win in his last six starts but has been consistent, a second two starts back the pick of them, though he was only sixth last time out and returns after 63 days off.
    DATA: model 9.9% | style Held up (led 3% of runs) | runs in data 12 | last 3: 2 Sep Newcastle Flat 10.2f Standard 5/7; 16 Sep Beverley Flat 8.5f Good 2/10; 2 Oct Newcastle Flat 10.2f Standard 6/9
- Dragonflame (hrs_43287741) | 4yo G | 135lb | OR 55 | draw 9 | jockey Kaiya Fraser | trainer Rebecca Menzies (14d 1/20) | headgear v (1st time) | last run 13 days | form -90607 | MARKET 6.8% | 09:00 median 11.00 | Matchbook 14.50
    comment: The main risk is a poor recent record, with a seventh last time out and a stable out of form.
    DATA: model 3.8% | style Prominent (led 23% of runs) | runs in data 5 | last 3: 25 Sep Haydock Flat 10.2f Soft 6/7; 17 Oct Catterick Flat 14f Good 10/10 fig 45; 21 Nov Newcastle (AW) Flat 12.5f Standard 7/9 fig 48
    DATA for: Best recent form figure 48, 6 lb above field average; Official rating 55, 6 lb above field average; First-time headgear
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 5 lb more than average
- Hale Bopp (hrs_21714889) | 8yo G | 126lb | OR 44 | draw 2 | jockey Shane Gray | trainer Daragh Bourke (14d 1/5) | headgear v (1st time) | last run 74 days | form 003766 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.00
    comment: Hale Bopp is hard to fancy, having finished sixth last time out, and another sixth two starts back, and he is yet to win in his last six outings after a 74-day break.
    DATA: model 4.6% | style Held up (led 3% of runs) | runs in data 14 | last 3: 27 Aug Navan Flat 8.1f Good 7/12; 12 Sep Musselburgh Flat 8f Good 6/8; 21 Sep Hamilton Flat 8.3f Soft 6/7
    DATA for: Trainer 20% wins (1/5), last 14 days; First-time headgear
    DATA against: Poor recent finishing positions; Aged 8, older than most of this field
- Take The A Train (hrs_45475584) | 4yo G | 129lb | OR 49 | draw 4 | jockey Barry McHugh | trainer Stephen Hanlon (14d 0/12) | headgear - | last run 9 days | form -20274 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.00
    comment: Fourth last time out and back after just nine days, Take The A Train has run over today's trip and going and was second five starts back, but he is yet to win in his last five and carries 129 lb from stall four.
    DATA: model 11.9% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 20 Apr Newcastle Flat 8f Standard 2/14; 26 Oct Redcar Flat 10f Heavy 7/14 fig 39; 25 Nov Newcastle (AW) Flat 7f Standard 4/10 fig 46
    DATA for: Best recent form figure 46, 4 lb above field average
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Positive Thoughts (hrs_56961681) | 3yo F | 133lb | OR 54 | draw 6 | jockey Roisin Leech(7) | trainer John & Sean Quinn (14d 0/9) | headgear - | last run 14 days | form 368643 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 17.00
    DATA: model 19.9% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 19 Sep Newcastle Flat 8f Standard 4/10; 9 Oct Kempton Flat 8f Standard To Slow 3/13; 20 Nov Catterick Hurdle 15.5f Good 5/10 fig 80
    DATA for: Official rating 54, 5 lb above field average
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- No Release (hrs_43827014) | 4yo G | 127lb | OR 47 | draw 1 | jockey Luke Morris | trainer David Killahena & Graeme McPherson (14d 0/9) | headgear t | last run 424 days | form 24983- | MARKET 3.6% | 09:00 median 21.00 | Matchbook 26.00
    comment: No Release returns from 424 days off having finished third last time out, though he's yet to win in his last five and had a eighth and a ninth before that.
    DATA: model 5.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 424-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- One More Bottle (hrs_35895825) | 5yo G | 126lb | OR 44 | draw 5 | jockey Aiden Brookes | trainer Lizzie Quinlan (14d 1/8) | headgear v | last run 39 days | form 689074 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 38.00
    comment: One More Bottle is winless in his last six, though a fourth last time out is his best finish in that spell, and he has run over today's trip and going.
    DATA: model 5.0% | style Leader (led 38% of runs) | runs in data 7 | last 3: 25 Sep Newcastle Flat 8f Standard 10/11; 1 Oct Newcastle Flat 8f Standard 7/8; 26 Oct Redcar Flat 10f Heavy 4/14 fig 43
    DATA for: Last-run finishing speed +4.0% vs that field (finished strongly)
- Ten Sixty Six (hrs_55392834) | 3yo F | 127lb | OR 48 | draw 10 | jockey Mark Winn | trainer David O'Meara (14d 3/13) | headgear - | last run 39 days | form 652499 | MARKET 2.8% | 09:00 median 23.00 | Matchbook 38.00
    comment: Ten Sixty Six has run over today's trip and going, and a second four starts back shows she can get competitive, but she's come back with a pair of ninths and is winless in her last six.
    DATA: model 7.4% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 19 Sep Newcastle Flat 12.4f Standard 4/11; 2 Oct Wolverhampton Flat 12.2f Standard 9/10; 26 Oct Redcar Flat 10f Heavy 9/14 fig 21
    DATA for: Trainer 23% wins (3/13), last 14 days
    DATA against: Best recent form figure 21, 21 lb below field average; Recent figures 27 lb below its current mark (looks high in the weights)
- My Dad Frank (hrs_61943385) | 3yo G | 128lb | OR 49 | draw 7 | jockey Tom Eaves | trainer Alan Brown (14d 0/6) | headgear - | last run 202 days | form 66909 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 85.00
    comment: Winless in his last five, My Dad Frank was a ninth last time out and a ninth three starts back, and he returns after 202 days off, so he is hard to fancy.
    DATA: model 2.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 26 Mar Southwell Flat 8.1f Standard 9/11; 23 Apr Beverley Flat 9.9f Good To Firm 10/12; 16 May Thirsk Flat 12f Good 9/11
    DATA against: Poor recent finishing positions; Returns from a 202-day break
- Mystic Wave (hrs_17389764511) | 4yo F | 126lb | OR 35 | draw 8 | jockey Gina Mangan | trainer David Thompson (14d 1/6) | headgear p | last run 49 days | form 78996 | MARKET 0.9% | 09:00 median 67.00 | Matchbook 200.00
    comment: Winless in her last five, with finishes of sixth last time out and a run of eighth and ninth places before that, Mystic Wave is hard to fancy after 49 days off.
    DATA: model 1.1% | style Held up (led 4% of runs) | runs in data 5 | last 3: 2 Sep Newcastle Flat 6f Standard 9/10; 2 Oct Newcastle Flat 10.2f Standard 9/9; 16 Oct Newcastle (AW) Flat 7f Standard 6/8 fig 24
    DATA against: Best recent form figure 24, 18 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 35, 14 lb below field average; Poor recent finishing positions

## 6:15 Newcastle (AW) | race_id rac_32306521234 | Midnite A Next Generation Betting App Handicap Stakes
Flat | Class 6 | 5f | going Standard | AW | 14 runners | rating band 0-60 | age 3yo+
DATA pace: Even - Two likely leaders (Water of Leith, Until Dawn). A fair, even gallop is most likely.
- Too Much (hrs_33177837) | 6yo M | 135lb | OR 60 | draw 6 | jockey Kaiya Fraser | trainer David Thompson (14d 1/6) | headgear h | last run 11 days | form 486282 | MARKET 15.8% | 09:00 median 5.00 | Matchbook 5.60 | CHECK (skip line 4.75)
    comment: The risk is a winless record in her last six starts, with two eighths in that run.
    DATA: model 13.8% | style Held up (led 5% of runs) | runs in data 11 | last 3: 6 Nov Newcastle (AW) Flat 6f Standard 2/14 fig 66; 21 Nov Newcastle (AW) Flat 6f Standard 8/13 fig 52; 23 Nov Newcastle (AW) Flat 5f Standard 2/13 fig 61
    DATA for: Best recent form figure 66, 15 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 60, 9 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 8 lb more than average
- Showtime Mahomes (hrs_24593625) | 7yo G | 135lb | OR 60 | draw 12 | jockey Oliver Stammers | trainer Grant Tuer (14d 0/8) | headgear - | last run 10 days | form 520443 | MARKET 15.1% | 09:00 median 5.00 | Matchbook 6.00
    comment: Showtime Mahomes arrives fit after just ten days, a third last time out, and he has run over today's trip and going before.
    DATA: model 17.5% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 6 Nov Newcastle (AW) Flat 6f Standard 4/14 fig 63; 21 Nov Newcastle (AW) Flat 6f Standard 4/13 fig 57; 24 Nov Wolverhampton (AW) Flat 5f Standard 3/9 fig 65
    DATA for: Best recent form figure 65, 14 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 60, 9 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 8 lb more than average
- Bibendum (hrs_35796677) | 5yo G | 127lb | OR 52 | draw 9 | jockey Kevin Stott | trainer Julie Camacho (14d 1/17) | headgear v | last run 28 days | form 655870 | MARKET 13.8% | 09:00 median 6.00 | Matchbook 6.20
    comment: Bibendum is winless in his last six, with an unplaced effort last time out and a seventh two starts back, though he has run over today's trip and going before and returns after 28 days.
    DATA: model 4.5% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 9 Sep Carlisle Flat 5f Good 8/12; 10 Oct Southwell Flat 6.1f Standard 7/9; 6 Nov Newcastle (AW) Flat 6f Standard 11/14 fig 49
    DATA for: Has won at this trip or further
    DATA against: Poor recent finishing positions
- South Shore Island (hrs_42005376) | 4yo G | 121lb | OR 46 | draw 7 | jockey Andrew Mullen | trainer Lizzie Quinlan (14d 1/8) | headgear tp | last run 9 days | form 424533 | MARKET 11.4% | 09:00 median 6.00 | Matchbook 8.80
    comment: South Shore Island arrives fit after nine days off, third last time out and third again two starts back, and has run over today's trip and going before, but he is yet to win in his last six starts.
    DATA: model 10.4% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 22 Aug Redcar Flat 6f Good 5/16; 19 Sep Newcastle Flat 5f Standard 3/9; 25 Nov Newcastle (AW) Flat 5f Standard 3/14 fig 51
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 46, 5 lb below field average
- Water of Leith (hrs_21972587) | 8yo G | 134lb | OR 59 | draw 5 | jockey Paul Mulrennan | trainer Jim Goldie (14d 1/21) | headgear - | last run 11 days | form 536506 | MARKET 11.2% | 09:00 median 6.50 | Matchbook 8.60
    DATA: model 9.5% | style Prominent (led 54% of runs) | runs in data 17 | last 3: 27 Jul Ayr Flat 6f Good To Firm 5/9; 8 Aug Ayr Flat 5f Good 12/12; 23 Nov Newcastle (AW) Flat 5f Standard 6/13 fig 55
    DATA for: Best recent form figure 55, 4 lb above field average; Official rating 59, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 7 lb more than average; Aged 8, older than most of this field
- Until Dawn (hrs_42451892) | 4yo F | 132lb | OR 57 | draw 3 | jockey Tom Eaves | trainer Alan Brown (14d 0/6) | headgear - | last run 9 days | form -73677 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 11.50
    comment: Until Dawn is winless in her last five, with two sevenths most recently, though a third four starts back shows she has a bit of ability. She has run over today's trip and going, is back quickly after nine days, and carries 132 lb off an official 57 from stall three.
    DATA: model 12.0% | style Leader (led 57% of runs) | runs in data 5 | last 3: 15 May Hamilton Flat 5f Good 6/10; 27 May Beverley Flat 5f Good To Firm 7/9; 25 Nov Newcastle (AW) Flat 5f Standard 7/14 fig 53
    DATA for: Official rating 57, 6 lb above field average
    DATA against: Poor recent finishing positions
- Auntie Jo (hrs_41877675) | 4yo F | 127lb | OR 52 | draw 10 | jockey Sean Dylan Bowen | trainer Katie Scott (14d 0/8) | headgear v | last run 9 days | form 537368 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 18.00
    DATA: model 5.8% | style Held up (led 4% of runs) | runs in data 19 | last 3: 20 Oct Newcastle (AW) Flat 5f Standard 3/10 fig 53; 7 Nov Southwell (AW) Flat 6f Standard 6/11 fig 49; 25 Nov Newcastle (AW) Flat 5f Standard 8/14 fig 48
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Golden Havana (hrs_55665876) | 3yo G | 134lb | OR 59 | draw 1 | jockey Rhys Elliott(5) | trainer Michael Dods (14d 2/12) | headgear v | last run 9 days | form 250656 | MARKET 5.1% | 09:00 median 15.00 | Matchbook 18.50
    comment: The risk is a winless run in his last six, with a sixth last time out.
    DATA: model 9.4% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 1 Oct Newcastle Flat 5f Standard 6/9; 20 Oct Newcastle (AW) Flat 5f Standard 5/13 fig 57; 25 Nov Newcastle (AW) Flat 5f Standard 6/14 fig 57
    DATA for: Best recent form figure 57, 6 lb above field average; Official rating 59, 8 lb above field average
    DATA against: Carries 7 lb more than average
- Contorno (hrs_55061832) | 3yo G | 128lb | OR 53 | draw 13 | jockey Clifford Lee | trainer Tom Tate (14d 0/2) | headgear - | last run 11 days | form 159800 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 21.00
    comment: Contorno won six starts back but has been unplaced in his last two and finished eighth and ninth before that, so form is on the slide, though he's fresh enough after 11 days and has run over today's trip and going.
    DATA: model 4.0% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 9 May Nottingham Flat 5f Good To Firm 8/9; 25 Jun Newcastle Flat 5f Standard To Slow 10/12; 23 Nov Newcastle (AW) Flat 5f Standard 13/13 fig 37
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 37, 14 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Monticristo Boy (hrs_42042161) | 4yo G | 121lb | OR 45 | draw 8 | jockey Mark Winn | trainer Peter Niven (14d 0/2) | headgear - | wind surgery | last run 13 days | form 785-90 | MARKET 2.6% | 09:00 median 34.00 | Matchbook 34.00
    comment: Monticristo Boy is winless in his last five, with a ninth, a fifth, an eighth and a seventh before an unplaced run last time, so he is hard to fancy.
    DATA: model 3.5% | style Held up (led 8% of runs) | runs in data 2 | last 3: 11 May Catterick Flat 5f Good 9/11; 21 Nov Newcastle (AW) Flat 5f Standard 12/14 fig 33
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 33, 18 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 45, 6 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Beneficiary (hrs_28332171) | 7yo G | 121lb | OR 44 | draw 14 | jockey Cam Hardie | trainer Liam Bailey (14d 0/8) | headgear b | last run 220 days | form 272706 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 48.00
    comment: Beneficiary has twice finished second in his last six, the latest a runner-up four starts back, and he has run over today's trip and going, but he's yet to win and comes back after 220 days off, last seen finishing sixth.
    DATA: model 2.1% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 24 Mar Wolverhampton Flat 6.1f Standard 7/11; 8 Apr Catterick Flat 5f Good 12/12; 28 Apr Southwell Flat 5f Standard 6/8
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 44, 7 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Returns from a 220-day break
- Wait For It (hrs_45887548) | 4yo F | 123lb | OR 48 | draw 11 | jockey Luke Morris | trainer Liam Bailey (14d 0/8) | headgear - | last run 38 days | form 234017 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 44.00
    comment: Beaten into seventh last time out after a win two starts back, Wait For It is hard to fancy on form, and she returns after 38 days off.
    DATA: model 5.0% | style Midfield (led 8% of runs) | runs in data 8 | last 3: 20 Aug Newcastle Flat 6f Standard 14/14; 30 Sep Catterick Flat 6f Good 1/10; 27 Oct Catterick Flat 6f Soft 7/10 fig 39
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 39, 12 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days
- Sally Anne's Dream (hrs_38434151) | 5yo M | 121lb | OR 43 | draw 4 | jockey Gina Mangan | trainer Suzzanne France (14d 0/0) | headgear - | last run 132 days | form 687-04 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 90.00
    comment: Winless in her last five, Sally Anne's Dream is hard to fancy after a 132-day break, though a fourth last time out was her best finish in that run of form.
    DATA: model 2.0% | style Unknown | runs in data 2 | last 3: 26 Jun Newcastle Flat 6f Standard To Slow 12/13; 25 Jul Newcastle Flat 5f Standard To Slow 4/10
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 43, 8 lb below field average; Returns from a 132-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Rohini (hrs_55304207) | 3yo F | 121lb | OR 39 | draw 2 | jockey Faye McManoman | trainer Brian Rothwell (14d 0/1) | headgear - | last run 123 days | form 87-876 | MARKET 1.1% | 09:00 median 101.00 | Matchbook 85.00
    comment: Rohini is winless in her last five, finishing sixth last time out and no better than a seventh, eighth or seventh before that, and she returns after 123 days off.
    DATA: model 0.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 8 Jun Leicester Flat 5f Good 8/9; 7 Jul Wolverhampton Flat 5.1f Standard 7/7; 3 Aug Ripon Flat 6f Good 6/6
    DATA for: Carries 6 lb less than average
    DATA against: Official rating 39, 12 lb below field average; Last-run finishing speed -3.3% vs that field (faded); Poor recent finishing positions; Returns from a 123-day break

## 6:45 Newcastle (AW) | race_id rac_32306523171 | Midnite Built Different Handicap Stakes
Flat | Class 6 | 6f | going Standard | AW | 13 runners | rating band 0-65 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Havanagreattime (hrs_36302553) | 5yo G | 133lb | OR 63 | draw 13 | jockey Joanna Mason | trainer Ruth Carr (14d 3/18) | headgear - | last run 13 days | form 800992 | MARKET 19.5% | 09:00 median 4.00 | Matchbook 4.40 | CHECK (skip line 3.80)
    comment: The risk is a patchy record, with two ninths in the three runs before that and yet to win in his last six.
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 12 Oct Newcastle Flat 6f Standard 9/12; 6 Nov Newcastle (AW) Flat 6f Standard 9/14 fig 60; 21 Nov Newcastle (AW) Flat 6f Standard 2/13 fig 64
    DATA for: Best recent form figure 64, 10 lb above field average; Official rating 63, 8 lb above field average
    DATA against: Carries 7 lb more than average
- Bright (hrs_34874399) | 6yo G | 133lb | OR 63 | draw 7 | jockey Cieren Fallon | trainer Mark Loughnane (14d 2/26) | headgear p (1st time) | last run 13 days | form 870089 | MARKET 17.1% | 09:00 median 4.33 | Matchbook 5.40
    DATA: model 8.2% | style Held up (led 3% of runs) | runs in data 9 | last 3: 1 Oct Nottingham Flat 6.1f Good 13/15; 30 Oct Newcastle (AW) Flat 6f Standard 8/11 fig 59; 21 Nov Newcastle (AW) Flat 6f Standard 9/13 fig 55
    DATA for: Best recent form figure 59, 6 lb above field average; Official rating 63, 8 lb above field average; First-time headgear
    DATA against: Poor recent finishing positions; Carries 7 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Blazing Son (hrs_21648984) | 8yo G | 135lb | OR 65 | draw 8 | jockey Paul Mulrennan | trainer Bryan Smart (14d 0/11) | headgear - | last run 28 days | form 530813 | MARKET 15.8% | 09:00 median 4.50 | Matchbook 6.00
    comment: Blazing Son arrives in good heart after a third last time out, and a winner two starts back, with 28 days since that run and experience over today's trip and going.
    DATA: model 14.9% | style Prominent (led 29% of runs) | runs in data 11 | last 3: 5 Sep Newcastle Flat 7.1f Standard 8/9; 2 Oct Newcastle Flat 6f Standard 1/10; 6 Nov Newcastle (AW) Flat 6f Standard 3/14 fig 66
    DATA for: Best recent form figure 66, 12 lb above field average; Official rating 65, 10 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 11 runs, last 14 days; Carries 9 lb more than average; Aged 8, older than most of this field
- Habrdi (hrs_36454159) | 5yo G | 133lb | OR 63 | draw 2 | jockey James Sullivan | trainer Ruth Carr (14d 3/18) | headgear p | last run 13 days | form 862342 | MARKET 10.1% | 09:00 median 8.00 | Matchbook 9.00
    comment: Habrdi arrives fresh from a second last time out just 13 days ago, with a fourth and a third before that, and he has run over today's trip and going, but he's winless in his last six and carries 133 lb from stall 2.
    DATA: model 13.1% | style Prominent (led 8% of runs) | runs in data 11 | last 3: 20 May Ayr Flat 7.2f Good To Firm 3/8; 11 Jun Catterick Flat 7f Good To Soft 4/6; 21 Nov Newcastle (AW) Flat 6f Standard 2/13 fig 64
    DATA for: Best recent form figure 64, 10 lb above field average; Official rating 63, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Infinity Blue (hrs_36386868) | 5yo G | 132lb | OR 62 | draw 6 | jockey Tom Kiely-Marshall(3) | trainer Julie Camacho (14d 1/17) | headgear h | last run 29 days | form 307-47 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 10.50
    comment: The risk is a winless recent run, including a seventh last time out, with 132 lb to carry.
    DATA: model 8.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 Aug Beverley Flat 5f Good To Firm 4/10; 5 Nov Southwell (AW) Flat 6f Standard 7/9 fig 63
    DATA for: Best recent form figure 63, 10 lb above field average; Official rating 62, 7 lb above field average
    DATA against: Carries 6 lb more than average; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Woolridge (hrs_54712217) | 4yo G | 129lb | OR 59 | draw 1 | jockey Kieran O'Neill | trainer Scott Dixon (14d 2/30) | headgear p | last run 9 days | form 481304 | MARKET 6.9% | 09:00 median 10.00 | Matchbook 14.50
    comment: Woolridge was fourth last time out just nine days ago, and he has a win four starts back, a third three starts back and experience of both today's trip and the going.
    DATA: model 9.7% | style Prominent (led 29% of runs) | runs in data 12 | last 3: 20 Oct Newcastle (AW) Flat 6f Standard 3/12 fig 55; 5 Nov Chelmsford (AW) Flat 6f Standard 10/10 fig 42; 25 Nov Newcastle (AW) Flat 5f Standard 4/14 fig 61
    DATA for: Best recent form figure 61, 8 lb above field average; Has won at this trip or further
- Indy's Angel (hrs_42680505) | 4yo F | 117lb | OR 47 | draw 10 | jockey Aiden Brookes | trainer Philip Kirby (14d 3/20) | headgear p | last run 65 days | form 227302 | MARKET 5.4% | 09:00 median 13.00 | Matchbook 18.50
    comment: Indy's Angel was second last time out and has been second or third in four of her last six, yet she's winless in that spell and returns after 65 days off.
    DATA: model 6.1% | style Midfield (led 29% of runs) | runs in data 11 | last 3: 5 Aug Yarmouth Flat 6f Good To Firm 3/7; 22 Aug Redcar Flat 6f Good 11/16; 30 Sep Catterick Flat 6f Good 2/10
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Official rating 47, 8 lb below field average
- Asadjumeirah (hrs_21964040) | 8yo G | 129lb | OR 59 | draw 11 | jockey Ethan Tindall(5) | trainer Antony Brittain (14d 1/15) | headgear tp | last run 58 days | form 916123 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 18.50
    comment: Asadjumeirah arrives in good heart, third last time out, second two starts back and a winner three starts back, and he has run over today's trip and going.
    DATA: model 15.9% | style Prominent (led 3% of runs) | runs in data 16 | last 3: 3 Sep Newcastle Flat 6f Standard 1/7; 19 Sep Newcastle Flat 6f Standard 2/10; 7 Oct Nottingham Flat 6.1f Good To Soft 3/14
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Eldeyaar (hrs_28577640) | 7yo G | 124lb | OR 54 | draw 5 | jockey Cam Hardie | trainer Antony Brittain (14d 1/15) | headgear v | last run 14 days | form 523910 | MARKET 2.6% | 09:00 median 34.00 | Matchbook 38.00
    comment: Eldeyaar was a winner two starts back and is fresh from a run 14 days ago, though he went unplaced last time out and was ninth three starts back.
    DATA: model 7.1% | style Prominent (led 3% of runs) | runs in data 16 | last 3: 15 Oct Southwell (AW) Flat 7f Standard 9/13 fig 39; 27 Oct Catterick Flat 6f Soft 1/10 fig 69; 20 Nov Wolverhampton (AW) Flat 6f Standard 13/13 fig 33
    DATA for: Best recent form figure 69, 16 lb above field average; Recent figures 15 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Last-run finishing speed -2.9% vs that field (faded)
- Kitaab (hrs_26342974) | 7yo G | 116lb | OR 45 | draw 4 | jockey William Pyle | trainer Philip Kirby (14d 3/20) | headgear - | last run 35 days | form 847099 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    comment: Kitaab is hard to fancy, having finished ninth in each of his last two outings and yet to win in his last six, with a fourth five starts back his best recent effort.
    DATA: model 1.4% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 31 Jul Newcastle Flat 6f Standard To Slow 11/13; 16 Oct Newcastle (AW) Flat 7f Standard 9/9 fig 28; 30 Oct Newcastle (AW) Flat 7f Standard 9/10 fig 19
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 28, 26 lb below field average; Recent figures 17 lb below its current mark (looks high in the weights); Official rating 45, 10 lb below field average; Poor recent finishing positions
- East Tyrone (hrs_41130110) | 4yo G | 116lb | OR 44 | draw 12 | jockey Rhys Elliott(5) | trainer Philip Kirby (14d 3/20) | headgear p | last run 182 days | form 373399 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    comment: East Tyrone is hard to fancy after back-to-back ninth-place finishes and a 182-day absence, and he is yet to win in his last six starts. He has run over today's trip and going, though, and three thirds in that spell offer some hope from a lowly mark of 44.
    DATA: model 1.3% | style Held up (led 3% of runs) | runs in data 13 | last 3: 28 Apr Southwell Flat 6.1f Standard 3/10; 21 May Catterick Flat 7f Good 9/11; 5 Jun Thirsk Flat 6f Good 9/10
    DATA for: Has won at this trip or further; Carries 10 lb less than average
    DATA against: Official rating 44, 11 lb below field average; Returns from a 182-day break; Pace: steady gallop likely, hard to come from off the pace
- Penny Mountain (hrs_42195531) | 5yo M | 120lb | OR 50 | draw 3 | jockey Greg Fairley | trainer Gary Rutherford (14d 0/4) | headgear - | last run 2 days | form 355006 | MARKET 2.5% | 09:00 median 34.00 | Matchbook 42.00
    comment: Penny Mountain is winless in her last six, with a sixth last time out and a third six starts back her only finish in the first three, so she's hard to fancy.
    DATA: model 4.5% | style Midfield (led 3% of runs) | runs in data 16 | last 3: 6 Nov Newcastle (AW) Flat 6f Standard 13/14 fig 25; 23 Nov Newcastle (AW) Flat 8f Standard 12/14 fig 33; 2 Dec Newcastle (AW) Flat 6f Standard 6/14 fig 44
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 44, 10 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 50, 5 lb below field average; Poor recent finishing positions
- Container Express (hrs_56188860) | 3yo G | 116lb | OR 43 | draw 9 | jockey Amie Waugh(3) | trainer Philip Kirby (14d 3/20) | headgear - | last run 15 days | form 534590 | MARKET 1.7% | 09:00 median 51.00 | Matchbook 65.00
    comment: Container Express is winless in his last six, unplaced last time and a ninth two starts back, so he is hard to fancy, though a third five starts back shows he has a bit of ability.
    DATA: model 1.2% | style Held up (led 4% of runs) | runs in data 7 | last 3: 19 Mar Newcastle Flat 7.1f Standard 5/10; 27 Oct Catterick Flat 6f Soft 9/10 fig 16; 19 Nov Newcastle (AW) Flat 7f Standard 13/13 fig 17
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 17, 36 lb below field average; Recent figures 26 lb below its current mark (looks high in the weights); Official rating 43, 12 lb below field average; Pace: steady gallop likely, hard to come from off the pace
