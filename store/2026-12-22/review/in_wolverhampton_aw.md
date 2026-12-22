# Card review packet: Wolverhampton (AW), 2026-12-22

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
{"meeting": "wolverhampton_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 4:30 Wolverhampton (AW) | race_id rac_32308318770 | Midnite A Next Generation Betting App Novice Stakes (GBB Race)
Flat | Class 3 | 1m1f104y | going Standard | AW | 9 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Why Not Win (hrs_64072246) | 3yo C | 131lb | OR - | draw 7 | jockey Oliver Stammers | trainer Charlie Johnston (14d 6/18) | headgear - | last run 237 days | form 5 | MARKET 35.2% | 09:00 median 2.50 | Matchbook 2.62
    DATA: model 5.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Apr Pontefract Flat 10f Good 5/6
    DATA for: Trainer 33% wins (6/18), last 14 days
    DATA against: Returns from a 237-day break; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Sergei Breeze (hrs_56219394) | 3yo G | 131lb | OR 73 | draw 8 | jockey Charlie Tucker(7) | trainer Kathy Turner (14d 0/5) | headgear p (1st time) | last run 11 days | form 325322 | MARKET 27.1% | 09:00 median 3.25 | Matchbook 3.45
    DATA: model 25.1% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 29 Oct Bath Flat 10f Soft 3/12 fig 77; 24 Nov Lingfield (AW) Flat 12f Standard 2/7 fig 64; 11 Dec Southwell (AW) Flat 11f Standard 2/7 fig 54
    DATA for: Best recent form figure 77, 14 lb above field average; Good recent finishing positions; First-time headgear
- Provencal (hrs_17396177918) | 3yo F | 126lb | OR - | draw 3 | jockey Cieren Fallon | trainer William Haggas (14d 2/9) | headgear - | last run 20 days | form 3 | MARKET 15.4% | 09:00 median 5.50 | Matchbook 6.40
    DATA: model 14.7% | style Held up (led 8% of runs) | runs in data 1 | last 3: 2 Dec Newcastle (AW) Flat 8f Standard 3/7 fig 53
    DATA for: Trainer 22% wins (2/9), last 14 days
    DATA against: Best recent form figure 53, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Zaffiro (hrs_17396964340) | 3yo G | 131lb | OR - | draw 1 | jockey Billy Loughnane | trainer George Boughey (14d 4/21) | headgear - | last run - days | form - | MARKET 12.8% | 09:00 median 6.50 | Matchbook 7.20
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Mohave Desert (hrs_17395641816) | 3yo G | 131lb | OR - | draw 5 | jockey Elle-May Croot(5) | trainer Ivan Furtado (14d 2/21) | headgear h | wind surgery | last run 7 days | form 6 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 29.00
    DATA: model 15.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 15 Dec Wolverhampton (AW) Flat 8.5f Standard 6/11 fig 44
    DATA against: Best recent form figure 44, 19 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Mt Rushmore (hrs_57878044) | 3yo G | 131lb | OR - | draw 9 | jockey George Wood | trainer Des Donovan (14d 2/6) | headgear - | last run 428 days | form 6- | MARKET 2.0% | 09:00 median 34.00 | Matchbook 75.00
    DATA: model 7.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 33% wins (2/6), last 14 days
    DATA against: Returns from a 428-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Fridaysman (hrs_57471085) | 4yo G | 133lb | OR - | draw 6 | jockey Cam Hardie | trainer Philip Kirby (14d 0/15) | headgear - | last run 20 days | form 5 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 180.00
    DATA: model 15.5% | style Held up (led 5% of runs) | runs in data 2 | last 3: 21 Mar Kelso NH Flat 16.2f Good To Soft 4/8; 2 Dec Newcastle (AW) Flat 12.5f Standard 5/8 fig 71
    DATA for: Best recent form figure 71, 8 lb above field average
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Last Man Standing (hrs_51124843) | 6yo G | 133lb | OR - | draw 10 | jockey Aiden Brookes | trainer Philip Kirby (14d 0/15) | headgear - | wind surgery | last run 20 days | form 4 | MARKET 1.0% | 09:00 median 67.00 | Matchbook 180.00
    DATA: model 3.1% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 20 Mar Musselburgh Hurdle 17.4f Good To Soft 10/10; 4 Apr Carlisle Hurdle 19.3f Good PU/10; 2 Dec Newcastle (AW) Flat 12.5f Standard 4/8 fig 72
    DATA for: Best recent form figure 72, 9 lb above field average
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Aged 6, older than most of this field
- Micro Flame (hrs_17395998522) | 3yo G | 131lb | OR - | draw 4 | jockey Luke Morris | trainer John Butler (14d 3/23) | headgear - | last run 12 days | form 89 | MARKET 0.9% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 5.3% | style Held up (led 5% of runs) | runs in data 2 | last 3: 28 Nov Southwell (AW) Flat 8f Standard 8/8; 10 Dec Chelmsford (AW) Flat 7.5f Standard 9/9
    DATA against: Last-run finishing speed -5.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 5:00 Wolverhampton (AW) | race_id rac_32308320707 | Midnite It's Actually Pretty Good Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 1m4f51y | going Standard | AW | 9 runners | rating band 0-85 | age 4yo+
DATA pace: Lone leader - Barachiel is the only habitual front-runner and may be allowed an easy lead.
- Barachiel (hrs_49695086) | 5yo G | 123lb | OR 68 | draw 7 | jockey Luke Morris | trainer Robert Stephens (14d 1/6) | headgear - | last run 8 days | form 662151 | MARKET 28.8% | 09:00 median 3.00 | Matchbook 3.15 | CHECK (skip line 2.85)
    DATA: model 11.3% | style Prominent (led 43% of runs) | runs in data 9 | last 3: 3 Nov Wolverhampton (AW) Flat 12f Standard 1/7 fig 64; 23 Nov Wolverhampton (AW) Flat 12f Standard 5/11 fig 69; 14 Dec Wolverhampton (AW) Flat 12f Standard 1/4 fig 73
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 68, 10 lb below field average
- Brasil Power (hrs_25795280) | 7yo G | 137lb | OR 87 | draw 2 | jockey Billy Loughnane | trainer George Boughey (14d 4/21) | headgear tv | last run 24 days | form 909806 | MARKET 17.7% | 09:00 median 4.50 | Matchbook 5.50
    DATA: model 8.1% | style Held up (led 8% of runs) | runs in data 12 | last 3: 21 Oct Kempton (AW) Flat 16f Standard / Slow 8/14 fig 85; 18 Nov Kempton (AW) Flat 8f Standard / Slow 12/14 fig 75; 28 Nov Southwell (AW) Flat 12f Standard 6/6 fig 73
    DATA for: Best recent form figure 85, 9 lb above field average; Official rating 87, 9 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 8 lb more than average
- Liam Mera Kai (hrs_51186842) | 5yo G | 132lb | OR 82 | draw 6 | jockey Edward Greatrex | trainer Warren Greatrex (14d 3/21) | headgear - | last run 57 days | form 5325 | MARKET 11.1% | 09:00 median 7.50 | Matchbook 8.60
    comment: Liam Mera Kai is yet to win in his last four starts but has been in the frame, finishing second two starts back and third three starts back before a fifth last time out.
    DATA: model 21.2% | style Midfield (led 5% of runs) | runs in data 6 | last 3: 3 Sep Southwell Flat 12.1f Standard 3/7; 26 Sep Southwell Flat 11.1f Standard 2/13; 26 Oct Kempton (AW) Flat 12f Standard / Slow 5/9 fig 62
    DATA for: Good recent finishing positions
    DATA against: Best recent form figure 62, 14 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights)
- The Resdev Tyke (hrs_48499318) | 5yo G | 131lb | OR 81 | draw 8 | jockey Joanna Mason | trainer Michael & David Easterby (14d 1/15) | headgear - | last run 20 days | form 221 | MARKET 9.8% | 09:00 median 7.50 | Matchbook 11.00
    comment: The Resdev Tyke won last time out after two seconds before that, and he's fresh enough off 20 days' rest, having run over today's trip and going.
    DATA: model 16.4% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 26 Oct Redcar Flat 10f Heavy 2/10 fig 56; 4 Nov Nottingham Flat 14f Soft 2/10 fig 77; 2 Dec Newcastle (AW) Flat 12.5f Standard 1/8 fig 84
    DATA for: Best recent form figure 84, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- Way of Life (hrs_23324980) | 8yo G | 136lb | OR 86 | draw 3 | jockey Olivia Tubb(5) | trainer Jonathan Portman (14d 1/9) | headgear - | last run 143 days | form -13136 | MARKET 8.4% | 09:00 median 10.50 | Matchbook 11.00
    comment: The risk is a 143-day absence after a sixth last time out.
    DATA: model 13.2% | style Prominent (led 8% of runs) | runs in data 5 | last 3: 27 Apr Lingfield Flat 12f Standard 1/8; 17 Jul Newmarket Flat 10f Good To Firm 3/6; 1 Aug Newmarket Flat 12f Good To Firm 6/8
    DATA for: Official rating 86, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Returns from a 143-day break
- Charlie's Choice (hrs_34775195) | 6yo G | 120lb | OR 70 | draw 9 | jockey Jack Dace(5) | trainer David Simcock (14d 2/11) | headgear - | last run 15 days | form 487473 | MARKET 7.2% | 09:00 median 11.00 | Matchbook 13.50
    comment: Charlie's Choice is winless in his last six, with a seventh, an eighth and another seventh in that spell, so he is hard to fancy, though a third last time out and a fresh 15-day gap give some encouragement.
    DATA: model 5.3% | style Held up (led 4% of runs) | runs in data 17 | last 3: 23 Nov Wolverhampton (AW) Flat 12f Standard 4/11 fig 75; 26 Nov Chelmsford (AW) Flat 10f Standard 7/10 fig 66; 7 Dec Lingfield (AW) Flat 12f Standard 3/7 fig 67
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; Carries 9 lb less than average
    DATA against: Official rating 70, 8 lb below field average
- The Dark Baron (hrs_42615769) | 4yo G | 117lb | OR 67 | draw 4 | jockey Kieran O'Neill | trainer Kathy Turner (14d 0/5) | headgear - | last run 14 days | form 419531 | MARKET 6.5% | 09:00 median 12.00 | Matchbook 16.00
    comment: The Dark Baron won last time out and has two wins in his last six, with a third two starts back, and he's fresh from a 14-day turnaround, having run over today's trip and going.
    DATA: model 7.1% | style Held up (led 4% of runs) | runs in data 13 | last 3: 29 Oct Bath Flat 10f Soft 5/12 fig 63; 20 Nov Wolverhampton (AW) Flat 9.5f Standard 3/12 fig 65; 8 Dec Wolverhampton (AW) Flat 12f Standard 1/10 fig 66
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average
    DATA against: Best recent form figure 66, 10 lb below field average; Official rating 67, 11 lb below field average
- Duc de Kent (hrs_31660937) | 6yo G | 131lb | OR 81 | draw 1 | jockey Ryan Kavanagh(3) | trainer Ian Williams (14d 2/26) | headgear - | last run 80 days | form 0/6011 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.50
    comment: The one concern is an 80-day absence.
    DATA: model 9.8% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 12 Aug Kempton Flat 12f Standard To Slow 10/12; 10 Sep Epsom Downs Flat 12f Good To Soft 1/6; 3 Oct Redcar Flat 14f Good 1/9
    DATA for: Has won at this trip or further; Good recent finishing positions
- Rajapour (hrs_31518613) | 6yo G | 134lb | OR 84 | draw 5 | jockey Mark Winn | trainer David O'Meara (14d 2/13) | headgear tp | last run 17 days | form 209257 | MARKET 4.3% | 09:00 median 21.00 | Matchbook 22.00
    DATA: model 7.4% | style Held up (led 3% of runs) | runs in data 23 | last 3: 26 Oct Redcar Flat 8f Heavy 2/10 fig 89; 6 Nov Newcastle (AW) Flat 10f Standard 5/14 fig 81; 5 Dec Newcastle (AW) Flat 10f Standard 7/11 fig 79
    DATA for: Best recent form figure 89, 13 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 84, 6 lb above field average
    DATA against: Carries 5 lb more than average

## 5:30 Wolverhampton (AW) | race_id rac_32308322644 | AWC Finals Day - Newcastle 26th March Fillies' Handicap Stakes
Flat | Class 4 | 1m1f104y | going Standard | AW | 5 runners | rating band 0-85 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Samra Green (hrs_55516034) | 3yo F | 141lb | OR 81 | draw 4 | jockey Pierre-Louis Jamin | trainer K. R. Burke (14d 5/11) | headgear p | last run 8 days | form -20551 | MARKET 35.6% | 09:00 median 2.44 | Matchbook 2.80
    comment: Samra Green arrives in cracking nick, a last-time-out winner just eight days ago, and she has run over today's trip and going before.
    DATA: model 37.2% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 12 Oct Musselburgh Flat 7.1f Good To Soft 5/7; 25 Nov Newcastle (AW) Flat 8f Standard 5/12 fig 82; 14 Dec Wolverhampton (AW) Flat 8.5f Standard 1/5 fig 79
    DATA for: Best recent form figure 82, 8 lb above field average; Official rating 81, 6 lb above field average; Trainer 45% wins (5/11), last 14 days
    DATA against: Carries 10 lb more than average
- Al Durry (hrs_52205188) | 4yo F | 140lb | OR 84 | draw 1 | jockey Callum Rodriguez | trainer Owen Burrows (14d 1/13) | headgear - | last run 221 days | form 321-10 | MARKET 24.5% | 09:00 median 3.75 | Matchbook 3.80
    comment: The risk is a 221-day absence and an unplaced effort last time out.
    DATA: model 18.5% | style Unknown | runs in data 2 | last 3: 30 Mar Wolverhampton Flat 9.5f Standard 1/12; 15 May Newbury Flat 10f Good 10/11
    DATA for: Official rating 84, 9 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -2.5% vs that field (faded); Carries 9 lb more than average; Returns from a 221-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Sibling Rivelry (hrs_50282155) | 4yo F | 129lb | OR 73 | draw 2 | jockey Jack Dace(5) | trainer David Simcock (14d 2/11) | headgear - | last run 15 days | form 422124 | MARKET 14.2% | 09:00 median 6.50 | Matchbook 6.80
    comment: Sibling Rivelry has been consistent, with a fourth last time out, a second two starts back and a win three starts back, and she has run over today's trip and going.
    DATA: model 19.2% | style Held up (led 4% of runs) | runs in data 9 | last 3: 3 Sep Lingfield Flat 12f Standard 1/6; 1 Dec Wolverhampton (AW) Flat 12f Standard 2/6 fig 73; 7 Dec Lingfield (AW) Flat 10f Standard 4/7 fig 66
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Melody de Vega (hrs_56591052) | 3yo F | 127lb | OR 73 | draw 5 | jockey Billy Loughnane | trainer Jamie Insole (14d 1/3) | headgear - | last run 73 days | form 821630 | MARKET 13.9% | 09:00 median 6.50 | Matchbook 7.00
    comment: Melody de Vega has a solid recent profile, a winner four starts back and a third two starts back, and she has run over today's trip and going before. The main risk is a 73-day absence, with an unplaced effort last time out too.
    DATA: model 11.0% | style Prominent (led 8% of runs) | runs in data 8 | last 3: 29 Jul Sandown Flat 9.9f Good To Firm 6/10; 24 Sep Southwell Flat 11.1f Standard 3/12; 10 Oct Southwell Flat 12.1f Standard 11/11
    DATA for: Has won at this trip or further
- Lunella (hrs_64460249) | 3yo F | 120lb | OR 66 | draw 3 | jockey Joanna Mason | trainer Gemma Tutty (14d 1/12) | headgear - | last run 7 days | form 324482 | MARKET 11.8% | 09:00 median 7.50 | Matchbook 8.60
    comment: Lunella arrives in good heart after a second last time out just seven days ago, and she has run over today's distance and going before, so she looks a real threat from stall three. Still yet to win in her last six, though, and an eighth two starts back shows she can be inconsistent.
    DATA: model 14.1% | style Midfield (led 29% of runs) | runs in data 6 | last 3: 2 Nov Wolverhampton (AW) Flat 9.5f Standard 4/9 fig 66; 25 Nov Kempton (AW) Flat 11f Standard / Slow 8/11 fig 56; 15 Dec Wolverhampton (AW) Flat 8.5f Standard 2/7 fig 61
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 66, 8 lb below field average; Official rating 66, 9 lb below field average

## 6:00 Wolverhampton (AW) | race_id rac_32308520218 | Midnite Built Different Handicap Stakes (Div I)
Flat | Class 6 | 6f20y | going Standard | AW | 8 runners | rating band 0-65 | age 3yo+
DATA pace: Lone leader - Fuseboard is the only habitual front-runner and may be allowed an easy lead.
- Macanudo (hrs_35767543) | 5yo G | 131lb | OR 61 | draw 7 | jockey Billy Loughnane | trainer Ian Williams (14d 2/26) | headgear b | last run 8 days | form 132333 | MARKET 21.1% | 09:00 median 4.33 | Matchbook 4.40 | CHECK (skip line 4.11)
    comment: Macanudo has finished third in each of his last three starts, and a second four starts back, so he is consistently in the frame but short of a win since the one six starts back.
    DATA: model 18.0% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 5 Nov Southwell (AW) Flat 5f Standard 3/13 fig 67; 26 Nov Chelmsford (AW) Flat 6f Standard 3/8 fig 61; 14 Dec Wolverhampton (AW) Flat 5f Standard 3/8 fig 59
    DATA for: Best recent form figure 67, 9 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Good recent finishing positions
- Monsieur Patat (hrs_21686462) | 9yo G | 133lb | OR 63 | draw 1 | jockey David Egan | trainer Adrian Wintle (14d 0/10) | headgear - | last run 29 days | form 753225 | MARKET 16.0% | 09:00 median 5.50 | Matchbook 6.00
    comment: The one concern is that he is yet to win in his last six and was only fifth last time out.
    DATA: model 15.3% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 29 Sep Bath Flat 5.7f Good To Firm 2/9; 4 Nov Kempton (AW) Flat 6f Standard / Slow 2/11 fig 66; 23 Nov Wolverhampton (AW) Flat 7f Standard 5/11 fig 61
    DATA for: Best recent form figure 66, 8 lb above field average; Good recent finishing positions
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Aged 9, older than most of this field
- Fuseboard (hrs_58380287) | 3yo G | 133lb | OR 63 | draw 5 | jockey Joey Haynes | trainer Chelsea Banham (14d 1/7) | headgear - | last run 31 days | form -64110 | MARKET 14.8% | 09:00 median 5.50 | Matchbook 7.00
    comment: He has run over today's trip and going, yet 133 lb from stall five looks a lot to carry.
    DATA: model 16.1% | style Leader (led 38% of runs) | runs in data 5 | last 3: 7 Jul Wolverhampton Flat 5.1f Standard 1/7; 20 Aug Lingfield Flat 6f Standard 1/11; 21 Nov Lingfield (AW) Flat 6f Standard 10/10 fig 33
    DATA for: Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Best recent form figure 33, 25 lb below field average; Recent figures 30 lb below its current mark (looks high in the weights); Last-run finishing speed -5.1% vs that field (faded)
- Macarone (hrs_35713769) | 5yo G | 134lb | OR 64 | draw 4 | jockey Kieran O'Neill | trainer Grace Harris (14d 1/7) | headgear - | last run 22 days | form 111167 | MARKET 14.1% | 09:00 median 6.25 | Matchbook 6.60
    comment: Macarone won four on the bounce before a sixth and a seventh last time out, so he arrives in need of a revival, though he has run over today's trip and going and is back after 22 days.
    DATA: model 11.6% | style Midfield (led 3% of runs) | runs in data 18 | last 3: 2 Nov Wolverhampton (AW) Flat 6f Standard 1/10 fig 63; 21 Nov Lingfield (AW) Flat 6f Standard 6/10 fig 61; 30 Nov Kempton (AW) Flat 6f Standard / Slow 7/10 fig 64
    DATA for: Best recent form figure 64, 6 lb above field average; Has won at this trip or further
- Far Too Fizzy (hrs_52054849) | 3yo G | 135lb | OR 65 | draw 3 | jockey Laura Pearson | trainer David Loughnane (14d 4/15) | headgear - | last run 8 days | form 547194 | MARKET 12.9% | 09:00 median 7.00 | Matchbook 7.40
    comment: The risk is inconsistency, with a ninth two starts back among his recent efforts.
    DATA: model 16.9% | style Held up (led 3% of runs) | runs in data 15 | last 3: 13 Oct Wolverhampton Flat 6.1f Standard 1/12; 5 Nov Chelmsford (AW) Flat 6f Standard 9/10 fig 50; 14 Dec Wolverhampton (AW) Flat 5f Standard 4/8 fig 61
    DATA for: Trainer 27% wins (4/15), last 14 days; Has won at this trip or further
    DATA against: Course: hold-up horses have won 0.7× their fair share at 6f here
- Noelies Dream (hrs_52452078) | 3yo G | 135lb | OR 65 | draw 6 | jockey Edward Greatrex | trainer Dylan Cunha (14d 1/20) | headgear tb | last run 14 days | form -05205 | MARKET 9.7% | 09:00 median 9.00 | Matchbook 9.60
    comment: The main risk is a yard out of form, just 1/20 in the last fortnight, while he is winless in his last five.
    DATA: model 12.1% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 6 Nov Newcastle (AW) Flat 6f Standard 2/14 fig 69; 23 Nov Newcastle (AW) Flat 6f Standard 10/10 fig 33; 8 Dec Southwell (AW) Flat 5f Standard 5/8 fig 60
    DATA for: Best recent form figure 69, 11 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Guernsey Angel (hrs_54337367) | 3yo F | 132lb | OR 62 | draw 2 | jockey Tom Eaves | trainer David Evans (14d 0/8) | headgear - | last run 80 days | form 250752 | MARKET 8.3% | 09:00 median 8.00 | Matchbook 15.50
    comment: A break of 80 days is the one question, though she is yet to win in her last six.
    DATA: model 7.8% | style Unknown | runs in data 11 | last 3: 11 Sep Salisbury Flat 6f Soft 7/12; 24 Sep Southwell Flat 5f Standard 5/7; 3 Oct Southwell Flat 5f Standard 2/10
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- King of Charm (hrs_37275420) | 5yo G | 123lb | OR 53 | draw 8 | jockey Luke Morris | trainer Martin Dunne (14d 0/5) | headgear p | last run 19 days | form 780990 | MARKET 3.1% | 09:00 median 29.00 | Matchbook 32.00
    comment: He has run over today's trip and going and is fit enough after 19 days, but that is thin comfort off 123 lb.
    DATA: model 2.3% | style Held up (led 4% of runs) | runs in data 10 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 9/10 fig 49; 7 Nov Southwell (AW) Flat 8f Standard 9/11 fig 47; 3 Dec Southwell (AW) Flat 8f Standard 10/10 fig 35
    DATA for: Has won at this trip or further; Carries 9 lb less than average
    DATA against: Best recent form figure 49, 9 lb below field average; Official rating 53, 9 lb below field average; Last-run finishing speed -3.0% vs that field (faded); Poor recent finishing positions; Course: hold-up horses have won 0.7× their fair share at 6f here

## 6:30 Wolverhampton (AW) | race_id rac_32308324581 | Midnite Built Different Handicap Stakes (Div II)
Flat | Class 6 | 6f20y | going Standard | AW | 8 runners | rating band 0-65 | age 3yo+
DATA pace: Lone leader - Surgeon Commander is the only habitual front-runner and may be allowed an easy lead.
- Dark Mandate (hrs_53294423) | 3yo G | 132lb | OR 62 | draw 4 | jockey Callum Hutchinson | trainer Eve Johnson Houghton (14d 1/7) | headgear p | last run 5 days | form 212442 | MARKET 45.4% | 09:00 median 2.00 | Matchbook 2.06
    comment: Dark Mandate has been consistent, finishing second last time out and winning five starts back, and he has run over today's trip and going before. Back in just five days, though, he carries 132 lb from draw 4, and that quick turnaround is the main risk.
    DATA: model 26.4% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 2 Nov Chelmsford (AW) Flat 7f Standard 4/13 fig 69; 23 Nov Wolverhampton (AW) Flat 7f Standard 4/11 fig 63; 17 Dec Lingfield (AW) Flat 7f Standard 2/5 fig 61
    DATA for: Best recent form figure 69, 10 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Has won at this trip or further
- Present Times (hrs_45475612) | 4yo G | 135lb | OR 65 | draw 1 | jockey Callum Rodriguez | trainer Tony Culhane & Stella Barclay (14d 0/3) | headgear - | last run 256 days | form 009-73 | MARKET 15.6% | 09:00 median 5.50 | Matchbook 6.20
    comment: Present Times signed off with a third last time out, but that came 256 days ago and he is yet to win in his last five starts, with a seventh and a ninth before it. He has run on today's going and carries 135 lb from stall one.
    DATA: model 15.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 20 Mar Wolverhampton Flat 8.6f Standard 7/9; 10 Apr Wolverhampton Flat 7.2f Standard 3/12
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly)
    DATA against: Returns from a 256-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Course: hold-up horses have won 0.7× their fair share at 6f here
- Night Mission (hrs_54494468) | 3yo G | 133lb | OR 63 | draw 5 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 5/31) | headgear - | last run 14 days | form 597488 | MARKET 12.1% | 09:00 median 7.00 | Matchbook 8.20
    comment: The risk is a winless run, with two eighth-place finishes latest.
    DATA: model 14.0% | style Held up (led 5% of runs) | runs in data 6 | last 3: 17 Jul Nottingham Flat 6.1f Good To Firm 4/7; 26 Aug Wolverhampton Flat 6.1f Standard 8/8; 8 Dec Southwell (AW) Flat 6f Standard 8/13 fig 58
    DATA against: Course: hold-up horses have won 0.7× their fair share at 6f here
- HK Fourteen (hrs_42042126) | 6yo G | 131lb | OR 61 | draw 6 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 5/51) | headgear tb (1st time) | last run 19 days | form 465005 | MARKET 10.5% | 09:00 median 8.50 | Matchbook 9.00
    comment: The risk is clear, though: he is winless in his last six starts.
    DATA: model 6.2% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 13 Oct Leicester Flat 6f Good To Soft 14/18; 4 Nov Kempton (AW) Flat 6f Standard / Slow 11/11 fig 34; 3 Dec Southwell (AW) Flat 6f Standard 5/8 fig 58
    DATA for: First-time headgear
- Evocative Spark (hrs_26088307) | 7yo G | 134lb | OR 64 | draw 7 | jockey Ethan Tindall(5) | trainer John David Riches (14d 0/2) | headgear v | last run 56 days | form 479566 | MARKET 6.2% | 09:00 median 13.00 | Matchbook 16.50
    comment: Evocative Spark has run over today's trip and going before, and a 56-day break should have him fresh after consecutive sixth-place finishes.
    DATA: model 12.9% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 14 Sep Thirsk Flat 7f Good 5/12; 30 Sep Catterick Flat 7f Good 6/10; 27 Oct Catterick Flat 7f Soft 6/15 fig 68
    DATA for: Best recent form figure 68, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Red Walls (hrs_21986076) | 8yo G | 116lb | OR 45 | draw 2 | jockey Isobelle Chalmers(7) | trainer Lisa Williamson (14d 0/3) | headgear - | last run 14 days | form -38063 | MARKET 3.7% | 09:00 median 21.00 | Matchbook 30.00
    comment: He is fresh enough after 14 days and has run over today's trip and going.
    DATA: model 5.8% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 10 Aug Ayr Flat 6f Good To Soft 12/13; 28 Sep Wolverhampton Flat 7.2f Standard 6/11; 8 Dec Wolverhampton (AW) Flat 6f Standard 3/9 fig 45
    DATA for: Carries 14 lb less than average
    DATA against: Best recent form figure 45, 14 lb below field average; Official rating 45, 15 lb below field average; Aged 8, older than most of this field
- Surgeon Commander (hrs_53211648) | 3yo G | 128lb | OR 58 | draw 3 | jockey Finley Marsh | trainer Adrian Wintle (14d 0/10) | headgear p (1st time) | last run 76 days | form 641660 | MARKET 3.4% | 09:00 median 19.00 | Matchbook 44.00
    comment: Surgeon Commander won four starts back but has managed only a sixth, another sixth and an unplaced effort since, and he returns after 76 days off.
    DATA: model 6.5% | style Leader (led 29% of runs) | runs in data 9 | last 3: 31 Aug Southwell Flat 6.1f Standard 6/12; 19 Sep Newcastle Flat 6f Standard 6/9; 7 Oct Kempton Flat 7f Standard To Slow 13/14
    DATA for: Has won at this trip or further; First-time headgear; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions
- Nzuri (hrs_49143696) | 3yo F | 135lb | OR 65 | draw 8 | jockey Nicola Currie | trainer Barry Brennan (14d 0/8) | headgear - | wind surgery | last run 13 days | form 451109 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 50.00
    DATA: model 12.3% | style Midfield (led 29% of runs) | runs in data 11 | last 3: 21 Sep Wolverhampton Flat 6.1f Standard 1/10; 21 Oct Kempton (AW) Flat 6f Standard / Slow 11/11 fig 31; 9 Dec Kempton (AW) Flat 6f Standard / Slow 9/11 fig 54
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 54, 5 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Trainer 0 wins from 8 runs, last 14 days

## 7:00 Wolverhampton (AW) | race_id rac_32308326518 | Make The Move To Midnite Handicap Stakes
Flat | Class 4 | 6f20y | going Standard | AW | 8 runners | rating band 0-85 | age 3yo+
DATA pace: Lone leader - Akirra is the only habitual front-runner and may be allowed an easy lead.
- American Style (hrs_40919753) | 4yo G | 137lb | OR 87 | draw 4 | jockey Tom Eaves | trainer Kevin Ryan (14d 0/3) | headgear - | last run 95 days | form 063128 | MARKET 31.1% | 09:00 median 2.88 | Matchbook 2.98
    comment: The main risk is an eighth last time out, followed by a 95-day layoff.
    DATA: model 25.8% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 31 Jul Wolverhampton Flat 6.1f Standard 1/10; 22 Aug Chester Flat 6.1f Good To Soft 2/11; 18 Sep Ayr Flat 6f Soft 8/24
    DATA for: Official rating 87, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average; Returns from a 95-day break
- Artagnan (hrs_41782391) | 4yo G | 130lb | OR 80 | draw 5 | jockey Billy Loughnane | trainer Ian Williams (14d 2/26) | headgear - | last run 31 days | form 403894 | MARKET 28.7% | 09:00 median 3.00 | Matchbook 3.35
    comment: The risk is a winless run in his last six starts, including a ninth and an eighth in that spell.
    DATA: model 9.2% | style Held up (led 4% of runs) | runs in data 7 | last 3: 5 Oct Pontefract Flat 6f Good 8/10; 19 Oct Wolverhampton (AW) Flat 6f Standard 9/12 fig 78; 21 Nov Lingfield (AW) Flat 6f Standard 4/11 fig 77
    DATA for: Best recent form figure 78, 7 lb above field average
    DATA against: Course: hold-up horses have won 0.7× their fair share at 6f here
- Yes I'm Mali (hrs_39961831) | 4yo G | 134lb | OR 84 | draw 2 | jockey Mark Winn | trainer David O'Meara (14d 2/13) | headgear - | last run 10 days | form 104204 | MARKET 16.1% | 09:00 median 5.50 | Matchbook 5.90
    comment: The main risk is a single win in his last six starts, with that success six starts back.
    DATA: model 20.9% | style Midfield (led 3% of runs) | runs in data 17 | last 3: 22 Oct Newmarket Flat 6f Soft 2/12 fig 85; 19 Nov Newcastle (AW) Flat 6f Standard 13/14 fig 68; 12 Dec Newcastle (AW) Flat 6f Standard 4/9 fig 81
    DATA for: Best recent form figure 85, 14 lb above field average; Has won at this trip or further
- Archer Royal (hrs_56065968) | 3yo G | 135lb | OR 85 | draw 3 | jockey Conor Whiteley(5) | trainer Gemma Tutty (14d 1/12) | headgear - | last run 71 days | form -70850 | MARKET 14.9% | 09:00 median 5.50 | Matchbook 6.40
    DATA: model 13.7% | style Held up (led 8% of runs) | runs in data 5 | last 3: 13 Jun Sandown Flat 7f Good 8/10; 29 Aug Sandown Flat 7f Good To Soft 5/8; 12 Oct Kempton Flat 8f Standard To Slow 13/14
    DATA against: Course: hold-up horses have won 0.7× their fair share at 6f here
- Lipsink (hrs_20184745) | 9yo G | 132lb | OR 82 | draw 6 | jockey Alistair Rawlinson | trainer Michael Appleby (14d 5/31) | headgear - | last run 14 days | form 020100 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 48.00
    comment: Lipsink is a gelding who won three starts back but has been unplaced in his last two, though he's fresh enough after 14 days and has run over today's trip and going.
    DATA: model 8.6% | style Midfield (led 5% of runs) | runs in data 7 | last 3: 30 Sep Musselburgh Flat 5f Good To Soft 1/12; 3 Nov Wolverhampton (AW) Flat 6f Standard 11/12 fig 67; 8 Dec Wolverhampton (AW) Flat 5f Standard 10/10 fig 64
    DATA against: Best recent form figure 67, 4 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Aged 9, older than most of this field
- Tarkhan (hrs_35039599) | 7yo G | 135lb | OR 85 | draw 1 | jockey William Carver | trainer Jamie Osborne (14d 1/7) | headgear - | last run 12 days | form 00-007 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 48.00
    DATA: model 10.7% | style Held up (led 8% of runs) | runs in data 3 | last 3: 28 Mar Doncaster Flat 8f Good To Soft 18/21; 18 Nov Kempton (AW) Flat 8f Standard / Slow 14/14 fig 73; 10 Dec Chelmsford (AW) Flat 7.5f Standard 7/7 fig 71
    DATA against: Recent figures 12 lb below its current mark (looks high in the weights); Poor recent finishing positions; Course: hold-up horses have won 0.7× their fair share at 6f here
- Mumayaz (hrs_24907519) | 7yo G | 117lb | OR 67 | draw 8 | jockey Kieran O'Neill | trainer Tony Carroll (14d 5/51) | headgear - | last run 15 days | form 751080 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 70.00
    comment: Mumayaz has been well beaten of late, unplaced last time out and an eighth two starts back, with just one win in his last six, four starts back.
    DATA: model 3.9% | style Held up (led 3% of runs) | runs in data 19 | last 3: 29 Oct Bath Flat 5.5f Soft 10/12 fig 48; 16 Nov Wolverhampton (AW) Flat 7f Standard 8/11 fig 59; 7 Dec Wolverhampton (AW) Flat 7f Standard 10/11 fig 50
    DATA for: Has won at this trip or further; Carries 13 lb less than average
    DATA against: Best recent form figure 59, 12 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 67, 13 lb below field average; Poor recent finishing positions; Course: hold-up horses have won 0.7× their fair share at 6f here
- Akirra (hrs_54242636) | 3yo G | 123lb | OR 73 | draw 7 | jockey George Wood | trainer Conrad Allen (14d 1/6) | headgear h | last run 13 days | form 14-587 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 65.00
    comment: Akirra is hard to fancy after a seventh last time out and an eighth two starts back, with his only win five starts back, though he has run over today's trip and going and is fresh enough after 13 days.
    DATA: model 7.2% | style Leader (led 57% of runs) | runs in data 3 | last 3: 28 May Sandown Flat 5f Good 5/8; 19 Jun Goodwood Flat 5f Good 8/8; 9 Dec Lingfield (AW) Flat 6f Standard 7/9 fig 64
    DATA for: Carries 7 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 64, 7 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 73, 7 lb below field average; Last-run finishing speed -2.3% vs that field (faded)

## 7:30 Wolverhampton (AW) | race_id rac_32308328455 | AW Trials Day - Lingfield 2nd January Handicap Stakes
Flat | Class 5 | 7f36y | going Standard | AW | 9 runners | rating band 0-75 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Knowledge (hrs_60752741) | 3yo G | 131lb | OR 71 | draw 9 | jockey Isobelle Chalmers(7) | trainer Jamie Insole (14d 1/3) | headgear h | last run 7 days | form 853021 | MARKET 24.0% | 09:00 median 3.50 | Matchbook 3.95 | CHECK (skip line 3.32)
    comment: Won last time out and second two starts back, so Knowledge arrives in good heart, and he has run over today's trip and going before.
    DATA: model 12.6% | style Held up (led 5% of runs) | runs in data 9 | last 3: 14 Sep Windsor Flat 8.1f Good To Soft 12/12; 14 Oct Kempton (AW) Flat 8f Standard / Slow 2/10 fig 75; 15 Dec Wolverhampton (AW) Flat 8.5f Standard 1/7 fig 73
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Stratocracy (hrs_36428126) | 5yo G | 134lb | OR 74 | draw 5 | jockey David Egan | trainer Kevin & Lauren Frost (14d 0/8) | headgear - | last run 109 days | form 655359 | MARKET 15.4% | 09:00 median 5.65 | Matchbook 6.20
    comment: The main risk is a ninth last time out and a 109-day absence, which raises fitness doubts.
    DATA: model 7.0% | style Held up (led 5% of runs) | runs in data 6 | last 3: 24 Jul York Flat 7f Good To Firm 3/18; 14 Aug Newbury Flat 7f Good To Firm 5/7; 4 Sep Ascot Flat 8f Good 9/11
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -3.1% vs that field (faded); Returns from a 109-day break; Pace: steady gallop likely, hard to come from off the pace
- Follow Your Heart (hrs_22616804) | 8yo G | 133lb | OR 73 | draw 6 | jockey Billy Loughnane | trainer Mark Loughnane (14d 1/21) | headgear t | last run 15 days | form 007583 | MARKET 11.8% | 09:00 median 7.50 | Matchbook 8.00
    comment: The main risk is a yard out of form, with just one success from 21 in the last fortnight.
    DATA: model 10.1% | style Prominent (led 3% of runs) | runs in data 9 | last 3: 2 Nov Wolverhampton (AW) Flat 7f Standard 5/9 fig 71; 23 Nov Wolverhampton (AW) Flat 7f Standard 8/10 fig 61; 7 Dec Wolverhampton (AW) Flat 7f Standard 3/11 fig 73
    DATA against: Aged 8, older than most of this field
- Stanage (hrs_40996823) | 5yo G | 135lb | OR 75 | draw 1 | jockey Joanna Mason | trainer Michael & David Easterby (14d 1/15) | headgear - | last run 14 days | form 731538 | MARKET 11.8% | 09:00 median 7.50 | Matchbook 8.00
    comment: Stanage has been in and around the frame, with a third two starts back and a win four starts back, and he returns quickly after 14 days with experience of today's trip and going.
    DATA: model 14.7% | style Held up (led 3% of runs) | runs in data 8 | last 3: 24 Oct Doncaster Flat 7f Heavy 5/12 fig 78; 7 Nov Doncaster Flat 7f Good To Soft 3/12 fig 77; 8 Dec Southwell (AW) Flat 8f Standard 8/10 fig 67
    DATA for: Best recent form figure 78, 6 lb above field average; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Giorgio M (hrs_37276246) | 5yo G | 135lb | OR 75 | draw 7 | jockey Hope Regan(7) | trainer Mark Loughnane (14d 1/21) | headgear tp | last run 2 days | form 791122 | MARKET 10.4% | 09:00 median 8.50 | Matchbook 9.20
    DATA: model 25.1% | style Prominent (led 29% of runs) | runs in data 13 | last 3: 21 Nov Lingfield (AW) Flat 6f Standard 1/10 fig 67; 23 Nov Wolverhampton (AW) Flat 7f Standard 2/11 fig 66; 20 Dec Lingfield (AW) Flat 7f Standard 2/8 fig 69
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Mighty Vega (hrs_51273138) | 3yo G | 127lb | OR 67 | draw 3 | jockey Kieran O'Neill | trainer Scott Dixon (14d 3/21) | headgear tp | last run 7 days | form 750092 | MARKET 9.9% | 09:00 median 8.50 | Matchbook 9.80
    comment: Mighty Vega bounced back with a second last time out just seven days ago, but he is winless in his last six and has finished unplaced or ninth in three of the four runs before that, so he is hard to fancy.
    DATA: model 7.4% | style Prominent (led 5% of runs) | runs in data 17 | last 3: 22 Nov Lingfield (AW) Flat 7f Standard 10/11 fig 60; 1 Dec Wolverhampton (AW) Flat 7f Standard 9/11 fig 62; 15 Dec Wolverhampton (AW) Flat 7f Standard 2/10 fig 65
    DATA for: Has won at this trip or further; Carries 5 lb less than average
    DATA against: Best recent form figure 65, 7 lb below field average; Official rating 67, 5 lb below field average
- Marlborough Place (hrs_53390183) | 4yo G | 135lb | OR 75 | draw 8 | jockey Taryn Langley(5) | trainer Adrian Wintle (14d 0/10) | headgear - | last run 22 days | form 459024 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 13.50
    comment: Marlborough Place was fourth last time out and a second two starts back, so he arrives in decent order after 22 days off, and he has run over today's trip.
    DATA: model 7.8% | style Held up (led 3% of runs) | runs in data 6 | last 3: 11 Sep Chester Flat 7f Good To Soft 12/12; 21 Oct Kempton (AW) Flat 6f Standard / Slow 2/12 fig 79; 30 Nov Kempton (AW) Flat 6f Standard / Slow 4/11 fig 72
    DATA for: Best recent form figure 79, 7 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- City Cyclone (hrs_31919636) | 6yo G | 132lb | OR 72 | draw 2 | jockey William Carson | trainer Tony Carroll (14d 5/51) | headgear - | last run 15 days | form 185097 | MARKET 7.1% | 09:00 median 11.00 | Matchbook 15.00
    comment: The risk is form: he has not finished better than a fifth since winning six starts back.
    DATA: model 5.9% | style Held up (led 3% of runs) | runs in data 8 | last 3: 26 Oct Kempton (AW) Flat 7f Standard / Slow 12/12 fig 32; 23 Nov Wolverhampton (AW) Flat 7f Standard 9/10 fig 59; 7 Dec Wolverhampton (AW) Flat 7f Standard 7/11 fig 68
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 68, 4 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Variety Act (hrs_59025505) | 3yo G | 130lb | OR 70 | draw 4 | jockey Luke Morris | trainer Gary Hanmer (14d 1/9) | headgear p | last run 21 days | form 344137 | MARKET 2.0% | 09:00 median 26.00 | Matchbook 85.00
    comment: In his favour, he has run over today's trip and going, is fresh enough after 21 days, and was third two starts back.
    DATA: model 9.5% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 28 Sep Wolverhampton Flat 9.5f Standard 1/11; 16 Oct Newcastle (AW) Flat 10f Standard 3/11 fig 71; 1 Dec Wolverhampton (AW) Flat 9.5f Standard 7/7 fig 29
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -6.1% vs that field (faded)

## 8:00 Wolverhampton (AW) | race_id rac_32308330392 | Midnite: Built For 2026 Not 2006 Handicap Stakes
Flat | Class 6 | 5f21y | going Standard | AW | 10 runners | rating band 0-60 | age 3yo+
DATA pace: Even - Two likely leaders (A Lott of Kane, Ellie's de Vega). A fair, even gallop is most likely.
- A Lott of Kane (hrs_56406784) | 3yo G | 135lb | OR 60 | draw 4 | jockey Joey Haynes | trainer Chelsea Banham (14d 1/7) | headgear - | last run 14 days | form 114122 | MARKET 25.4% | 09:00 median 3.25 | Matchbook 3.80 | CHECK (skip line 3.09)
    comment: A Lott of Kane arrives in cracking form, with a second last time out, another second two starts back and three wins in his last six, and he has run over today's trip and going.
    DATA: model 19.7% | style Leader (led 38% of runs) | runs in data 12 | last 3: 5 Oct Wolverhampton Flat 6.1f Standard 1/11; 19 Oct Wolverhampton (AW) Flat 6f Standard 2/13 fig 59; 8 Dec Wolverhampton (AW) Flat 6f Standard 2/9 fig 63
    DATA for: Best recent form figure 63, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
- Showtime Mahomes (hrs_24593625) | 7yo G | 135lb | OR 60 | draw 5 | jockey Oliver Stammers | trainer Grant Tuer (14d 0/6) | headgear - | last run 8 days | form 044342 | MARKET 16.5% | 09:00 median 5.00 | Matchbook 5.70
    comment: Showtime Mahomes is in cracking nick, runner-up last time out just eight days ago and consistently in the frame, with a third three starts back, and he has run over today's trip and going before.
    DATA: model 18.7% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 24 Nov Wolverhampton (AW) Flat 5f Standard 3/9 fig 65; 4 Dec Newcastle (AW) Flat 5f Standard 4/14 fig 67; 14 Dec Wolverhampton (AW) Flat 5f Standard 2/8 fig 59
    DATA for: Best recent form figure 67, 8 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 7, older than most of this field
- Harry Mole (hrs_53181527) | 4yo G | 126lb | OR 51 | draw 2 | jockey David Egan | trainer Steph Hollinshead (14d 0/4) | headgear p | last run 11 days | form 334340 | MARKET 13.3% | 09:00 median 6.50 | Matchbook 7.00
    comment: Winless in his last six, Harry Mole has been thereabouts with a third, a fourth and another third before an unplaced run last time out, and he's back after 11 days having run over today's trip and going.
    DATA: model 7.6% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 15 Sep Wolverhampton Flat 5.1f Standard 3/9; 15 Oct Brighton Flat 5.5f Good 4/9 fig 48; 11 Dec Southwell (AW) Flat 5f Standard 10/12 fig 44
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 48, 11 lb below field average; Official rating 51, 6 lb below field average
- Little Jaybee (hrs_52055031) | 3yo F | 135lb | OR 60 | draw 7 | jockey Billy Loughnane | trainer David Evans (14d 0/8) | headgear - | last run 30 days | form 217492 | MARKET 13.0% | 09:00 median 6.00 | Matchbook 7.80
    comment: Little Jaybee comes here fresh off a second last time out, a month ago, and she has also won five starts back while having run over today's trip and going.
    DATA: model 11.7% | style Prominent (led 3% of runs) | runs in data 13 | last 3: 19 Oct Wolverhampton (AW) Flat 5f Standard 4/11 fig 59; 5 Nov Southwell (AW) Flat 5f Standard 9/13 fig 52; 22 Nov Lingfield (AW) Flat 5f Standard 2/10 fig 66
    DATA for: Best recent form figure 66, 7 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Kipp Kelly (hrs_39128726) | 5yo G | 126lb | OR 51 | draw 1 | jockey Joanna Mason | trainer Derek Shaw (14d 0/7) | headgear - | last run 8 days | form 256516 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 12.50
    comment: Kipp Kelly was sixth last time out, and though he won two starts back, his other recent finishes are a fifth, a sixth and a fifth, so he is hard to fancy.
    DATA: model 9.2% | style Midfield (led 5% of runs) | runs in data 12 | last 3: 3 Nov Wolverhampton (AW) Flat 5f Standard 5/9 fig 46; 30 Nov Wolverhampton (AW) Flat 5f Standard 1/10 fig 51; 14 Dec Wolverhampton (AW) Flat 5f Standard 6/8 fig 45
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 51, 8 lb below field average; Official rating 51, 6 lb below field average
- Midnight Call (hrs_36527981) | 5yo M | 133lb | OR 58 | draw 6 | jockey Darragh O'Sullivan(7) | trainer Tony Carroll (14d 5/51) | headgear - | last run 14 days | form 027598 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 14.00
    comment: Midnight Call has been below her best lately, finishing eighth last time out, then a ninth, though she's only 14 days off the track and has run over today's trip and going before.
    DATA: model 6.7% | style Prominent (led 29% of runs) | runs in data 15 | last 3: 8 Oct Bath Flat 5f Good 5/14; 21 Nov Lingfield (AW) Flat 6f Standard 9/10 fig 53; 8 Dec Wolverhampton (AW) Flat 6f Standard 8/10 fig 50
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 53, 6 lb below field average; Last-run finishing speed -2.8% vs that field (faded)
- Mayflyer (hrs_60279968) | 3yo F | 133lb | OR 58 | draw 3 | jockey Zak Wheatley | trainer Tony Culhane & Stella Barclay (14d 0/3) | headgear - | last run 47 days | form 433762 | MARKET 5.5% | 09:00 median 15.00 | Matchbook 18.50
    comment: Mayflyer arrives bang in the mix after a second last time out, with a third four and five starts back, and she has run over today's trip and going before. Yet to win in her last six, she has had 47 days off and carries 133 lb from stall three.
    DATA: model 7.9% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 1 Oct Newcastle Flat 5f Standard 7/9; 17 Oct Southwell (AW) Flat 6f Standard 6/12 fig 56; 5 Nov Southwell (AW) Flat 5f Standard 2/13 fig 66
    DATA for: Best recent form figure 66, 7 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped)
- Ellie's de Vega (hrs_52418114) | 3yo G | 131lb | OR 56 | draw 11 | jockey Cam Hardie | trainer Philip Kirby (14d 0/15) | headgear b | last run 46 days | form 261510 | MARKET 4.9% | 09:00 median 17.00 | Matchbook 20.00
    comment: Two wins in his last six, including a victory two starts back, give Ellie's de Vega some credit, and he has run over today's trip and going.
    DATA: model 8.2% | style Leader (led 29% of runs) | runs in data 13 | last 3: 19 Sep Newcastle Flat 5f Standard 5/9; 20 Oct Newcastle (AW) Flat 5f Standard 1/10 fig 55; 6 Nov Newcastle (AW) Flat 6f Standard 10/14 fig 51
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 15 runs, last 14 days
- Dontwaste A Moment (hrs_55392841) | 3yo G | 135lb | OR 60 | draw 8 | jockey Tom Eaves | trainer Tony Culhane & Stella Barclay (14d 0/3) | headgear - | last run 70 days | form 017505 | MARKET 4.1% | 09:00 median 21.00 | Matchbook 23.00
    DATA: model 6.4% | style Prominent (led 4% of runs) | runs in data 6 | last 3: 31 Jul Newcastle Flat 5f Standard To Slow 5/12; 5 Sep Newcastle Flat 6f Standard 12/14; 13 Oct Wolverhampton Flat 6.1f Standard 5/12
    DATA for: Has won at this trip or further
- Enjoy The Night (hrs_53390393) | 3yo G | 127lb | OR 52 | draw 10 | jockey Cieren Fallon | trainer Joe Tickle (14d 1/7) | headgear - | wind surgery | last run 95 days | form 7-5366 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 48.00
    comment: Enjoy The Night has been consistent without threatening, finishing sixth last time out and sixth two starts back, with a third three starts back his best recent effort, and he has run over today's trip and going.
    DATA: model 3.9% | style Unknown | runs in data 4 | last 3: 14 Jul Beverley Flat 7.4f Good To Firm 3/8; 4 Aug Catterick Flat 6f Good To Firm 6/8; 18 Sep Wolverhampton Flat 7.2f Standard 6/8
    DATA against: Last-run finishing speed -4.1% vs that field (faded); Returns from a 95-day break

## 8:30 Wolverhampton (AW) | race_id rac_32308332329 | Make The Move To Midnite Handicap Stakes
Flat | Class 6 | 2m120y | going Standard | AW | 9 runners | rating band 0-65 | age 4yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Tassarolo (hrs_46077367) | 5yo G | 128lb | OR 58 | draw 9 | jockey Cieren Fallon | trainer Hugo Palmer (14d 1/11) | headgear tp | last run 85 days | form 837544 | MARKET 31.6% | 09:00 median 2.75 | Matchbook 3.00
    comment: Tassarolo has been consistent without cracking it, finishing fourth last time out and a fourth two starts back, and he has run over today's trip and going before.
    DATA: model 12.7% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 15 Aug Tramore Flat 12f Good To Yielding 5/9; 4 Sep Down Royal Flat 12.9f Good 4/12; 28 Sep Down Royal Flat 11f Good To Yielding 4/14
- Stitching Wheel (hrs_45126039) | 4yo F | 124lb | OR 54 | draw 6 | jockey Luke Morris | trainer James Owen (14d 7/45) | headgear t | last run 13 days | form 256541 | MARKET 17.2% | 09:00 median 5.00 | Matchbook 5.60
    DATA: model 13.2% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 17 Oct Catterick Flat 14f Good 5/10 fig 50; 26 Nov Chelmsford (AW) Flat 13.5f Standard 4/13 fig 50; 9 Dec Lingfield (AW) Flat 16f Standard 1/7 fig 50
    DATA for: Has won at this trip or further
- Fram Castle (hrs_38089177) | 5yo G | 132lb | OR 62 | draw 7 | jockey Alexandra Egan(5) | trainer Michael Wigham (14d 0/5) | headgear v | last run 8 days | form 241286 | MARKET 15.8% | 09:00 median 5.50 | Matchbook 5.90
    comment: Fram Castle brings solid recent credentials, having won four starts back and finished second three starts back, and he's fit after just eight days off, with experience of today's trip and going. The risk is his form tailing off, with a sixth last time out and an eighth before that.
    DATA: model 16.4% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 7 Nov Southwell (AW) Flat 16.5f Standard 2/10 fig 61; 2 Dec Southwell (AW) Flat 14f Standard 8/9 fig 53; 14 Dec Wolverhampton (AW) Flat 16.5f Standard 6/9 fig 54
    DATA for: Best recent form figure 61, 14 lb above field average; Official rating 62, 8 lb above field average
    DATA against: Carries 6 lb more than average
- Pappa Louis (hrs_41304746) | 4yo G | 135lb | OR 65 | draw 1 | jockey Billy Loughnane | trainer Mark Loughnane (14d 1/21) | headgear - | last run 19 days | form 22-497 | MARKET 14.6% | 09:00 median 6.00 | Matchbook 6.60
    comment: He has run on today's going, though the yard's form is a slight concern.
    DATA: model 17.0% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 29 Oct Southwell (AW) Flat 11f Standard 4/10 fig 63; 18 Nov Kempton (AW) Flat 12f Standard / Slow 9/13 fig 62; 3 Dec Southwell (AW) Flat 11f Standard 7/10 fig 59
    DATA for: Best recent form figure 63, 16 lb above field average; Official rating 65, 11 lb above field average
    DATA against: Carries 9 lb more than average
- Spooky Wooky (hrs_53960179) | 4yo G | 126lb | OR 56 | draw 8 | jockey Aiden Brookes | trainer Simon West (14d 0/2) | headgear tb (1st time) | last run 18 days | form -74P25 | MARKET 10.8% | 09:00 median 8.00 | Matchbook 9.00
    comment: The risk is a fifth last time out and a pulled up before that, so consistency is the worry.
    DATA: model 10.7% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 11 Sep Chester Flat 15.9f Good To Soft PU/12; 21 Nov Newcastle (AW) Flat 12.5f Standard 2/9 fig 54; 4 Dec Newcastle (AW) Flat 16.5f Standard 5/10 fig 53
    DATA for: Best recent form figure 54, 7 lb above field average; First-time headgear
- Sneaky Blinder (hrs_37164218) | 5yo G | 122lb | OR 52 | draw 4 | jockey William Carson | trainer Robert Stephens (14d 1/6) | headgear v | last run 21 days | form 732749 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 25.00
    comment: He does have experience of today's trip and going, plus a second and a third in recent form, and returns after 21 days off.
    DATA: model 3.6% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 27 Aug Ffos Las Flat 16f Good 7/7; 12 Oct Kempton Flat 16f Standard To Slow 4/9; 1 Dec Kempton (AW) Flat 16f Standard / Slow 9/12 fig 37
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 37, 10 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights)
- Abila (hrs_55882344) | 4yo F | 116lb | OR 45 | draw 5 | jockey Kieran O'Neill | trainer Ian Williams (14d 2/26) | headgear p | last run 13 days | form 066784 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 50.00
    comment: Abila is winless in her last six, though a fourth last time out, just 13 days ago, is her best finish in that run of form.
    DATA: model 4.7% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 25 Jun Leicester Flat 11.8f Good To Firm 7/8; 26 Nov Chelmsford (AW) Flat 13.5f Standard 8/13 fig 39; 9 Dec Lingfield (AW) Flat 16f Standard 4/7 fig 37
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 39, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Official rating 45, 9 lb below field average
- Three Dons (hrs_23568321) | 7yo G | 134lb | OR 64 | draw 2 | jockey Molly Gunn(5) | trainer Tony Carroll (14d 5/51) | headgear - | last run 29 days | form 940-99 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 100.00
    DATA: model 18.2% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 9 Feb Catterick Hurdle 15.7f Soft 2/7; 28 Mar Doncaster Flat 10.2f Good To Soft 9/14; 23 Nov Wolverhampton (AW) Flat 12f Standard 9/11 fig 46
    DATA for: Official rating 64, 10 lb above field average
    DATA against: Recent figures 18 lb below its current mark (looks high in the weights); Carries 8 lb more than average
- Stopherandgo (hrs_28824859) | 9yo M | 116lb | OR 34 | draw 3 | jockey Ethan Tindall(5) | trainer David Flood (14d 0/7) | headgear tp | last run 5 days | form 746956 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 230.00
    comment: Stopherandgo is winless in her last six, finishing sixth last time out and a fifth two starts back, and she's back quickly after just five days.
    DATA: model 3.6% | style Held up (led 5% of runs) | runs in data 14 | last 3: 10 Nov Huntingdon Hurdle 16f Good 4/6 fig 59; 25 Nov Hereford Hurdle 16f Good 6/11 fig 68; 17 Dec Exeter Hurdle 21.5f Good 5/8 fig 64
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 23, 24 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 34, 20 lb below field average; Aged 9, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
