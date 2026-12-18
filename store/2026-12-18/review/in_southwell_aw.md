# Card review packet: Southwell (AW), 2026-12-18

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
{"meeting": "southwell_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 1:28 Southwell (AW) | race_id rac_32307925559 | AWC Finals Day At Newcastle 26th March Restricted Novice Stakes (For Horses In Bands B, C And D) (GBB Race)
Flat | Class 5 | 4f214y | going Standard | AW | 6 runners | rating band - | age 2yo
DATA pace: Even - Two likely leaders (Cyberspace, Madeleine). A fair, even gallop is most likely.
- Cyberspace (hrs_17391718050) | 2yo G | 130lb | OR 70 | draw 2 | jockey Conor Whiteley(5) | trainer Bryan & Beth Smart (14d 0/6) | headgear - | last run 14 days | form 522223 | MARKET 50.1% | 09:00 median 1.80 | Matchbook 1.89
    DATA: model 26.4% | style Leader (led 72% of runs) | runs in data 6 | last 3: 27 Oct Catterick Flat 5f Soft 2/9 fig 66; 23 Nov Newcastle (AW) Flat 5f Standard 2/7 fig 69; 4 Dec Newcastle (AW) Flat 5f Standard 3/5 fig 69
    DATA for: Best recent form figure 69, 12 lb above field average; Good recent finishing positions; Course: front-runners have won 1.3× their fair share at 5f here
- Madeleine (hrs_60820697) | 2yo F | 125lb | OR 66 | draw 6 | jockey Luke Morris | trainer Archie Watson (14d 2/8) | headgear - | last run 14 days | form 32 | MARKET 29.3% | 09:00 median 3.00 | Matchbook 3.30
    DATA: model 44.6% | style Leader (led 57% of runs) | runs in data 2 | last 3: 17 Apr Bath Flat 5f Good To Soft 3/13; 4 Dec Newcastle (AW) Flat 5f Standard 2/5 fig 69
    DATA for: Best recent form figure 69, 12 lb above field average; Trainer 25% wins (2/8), last 14 days; Good recent finishing positions; Course: front-runners have won 1.3× their fair share at 5f here
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Scenic Blue (hrs_17391203851) | 2yo C | 133lb | OR - | draw 4 | jockey Marco Ghiani | trainer Dylan Cunha (14d 0/15) | headgear - | last run 111 days | form 9 | MARKET 9.2% | 09:00 median 10.00 | Matchbook 10.00
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 29 Aug Windsor Flat 6.1f Soft 9/9
    DATA against: Trainer 0 wins from 15 runs, last 14 days; Returns from a 111-day break; Lightly raced: 1 run in our data, so the model has little to go on; Course: hold-up horses have won 0.6× their fair share at 5f here
- Miss Roxie Hart (hrs_17395545860) | 2yo F | 125lb | OR - | draw 1 | jockey Megan Smith(7) | trainer George Boughey (14d 4/21) | headgear - | last run 18 days | form 82 | MARKET 8.9% | 09:00 median 8.00 | Matchbook 13.50
    DATA: model 13.0% | style Unknown | runs in data 2 | last 3: 18 Nov Kempton (AW) Flat 6f Standard / Slow 8/11 fig 32; 30 Nov Wolverhampton (AW) Flat 6f Standard 2/9 fig 39
    DATA against: Best recent form figure 39, 18 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Wafflebomb (hrs_17396002694) | 2yo F | 122lb | OR - | draw 5 | jockey Kieran O'Neill | trainer Bryan & Beth Smart (14d 0/6) | headgear - | last run 23 days | form 8 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 160.00
    DATA: model 5.9% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Nov Newcastle (AW) Flat 6f Standard 8/8 fig 49
    DATA against: Best recent form figure 49, 8 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- On Top Secret (hrs_17397063425) | 2yo F | 122lb | OR - | draw 3 | jockey Tyler Heard | trainer Michael & David Easterby (14d 1/15) | headgear - | last run - days | form - | MARKET 1.2% | 09:00 median 67.00 | Matchbook 180.00
    DATA: model 8.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 1:58 Southwell (AW) | race_id rac_32307927496 | AWC Season 14 Handicap Stakes
Flat | Class 5 | 1m3f23y | going Standard | AW | 8 runners | rating band 0-75 | age 3yo
DATA pace: Lone leader - Fille Imbassee is the only habitual front-runner and may be allowed an easy lead.
- Brave Leader (hrs_57255660) | 3yo G | 127lb | OR 67 | draw 3 | jockey Jason Watson | trainer James Owen (14d 7/36) | headgear tp | last run 15 days | form 693122 | MARKET 26.3% | 09:00 median 3.50 | Matchbook 3.45 | CHECK (skip line 3.32)
    comment: Brave Leader arrives in solid form, second last time out and again two starts back, with a win three starts back, and he's fresh enough after 15 days off, having run over today's trip and going.
    DATA: model 17.0% | style Held up (led 3% of runs) | runs in data 8 | last 3: 26 Oct Kempton (AW) Flat 11f Standard / Slow 1/10 fig 65; 21 Nov Lingfield (AW) Flat 12f Standard 2/12 fig 66; 3 Dec Southwell (AW) Flat 11f Standard 2/10 fig 66
    DATA for: Has won at this trip or further; Good recent finishing positions
- Oracle Mission (hrs_58843428) | 3yo G | 135lb | OR 75 | draw 2 | jockey Kaiya Fraser | trainer Harry Eustace (14d 0/6) | headgear - | last run 27 days | form 1-8652 | MARKET 20.6% | 09:00 median 4.00 | Matchbook 4.80
    comment: Oracle Mission bids to build on a second last time out, a 27-day break looking ideal, and he has run over today's trip and going before.
    DATA: model 16.2% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 1 Oct Salisbury Flat 9.9f Soft 6/12; 27 Oct Catterick Flat 12f Soft 5/10 fig 70; 21 Nov Lingfield (AW) Flat 10f Standard 2/12 fig 72
- Moonlit Surf (hrs_57718661) | 3yo F | 135lb | OR 75 | draw 1 | jockey Callum Rodriguez | trainer Owen Burrows (14d 1/11) | headgear h | last run 137 days | form -65422 | MARKET 18.6% | 09:00 median 4.50 | Matchbook 5.30
    DATA: model 20.2% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 13 Jun Sandown Flat 8f Good 4/11; 18 Jul Nottingham Flat 8.3f Good To Firm 2/5; 3 Aug Nottingham Flat 8.3f Good To Firm 2/5
    DATA for: Last-run finishing speed +4.4% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 137-day break
- Felix Gem (hrs_49142723) | 3yo G | 135lb | OR 75 | draw 6 | jockey Callum Hutchinson | trainer Eve Johnson Houghton (14d 0/8) | headgear - | last run 32 days | form -21404 | MARKET 17.1% | 09:00 median 5.00 | Matchbook 5.70
    comment: The risk is a 32-day break, and he's been unplaced and fourth since that win.
    DATA: model 12.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 20 Mar Lingfield Flat 10f Standard 4/6; 1 Oct Salisbury Flat 9.9f Soft 11/12; 16 Nov Wolverhampton (AW) Flat 9.5f Standard 4/12 fig 74
    DATA for: Best recent form figure 74, 4 lb above field average; Last-run finishing speed +2.9% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Pace Attack (hrs_62908510) | 3yo G | 130lb | OR 70 | draw 4 | jockey Luke Morris | trainer Tony Carroll (14d 5/53) | headgear p | last run 67 days | form 041367 | MARKET 8.1% | 09:00 median 9.50 | Matchbook 13.00
    comment: Pace Attack has run over today's trip and going, and was a winner four starts back with a third three starts back, but he's tailed off since with a sixth and a seventh last time out, and returns from a 67-day break.
    DATA: model 12.2% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 12 Sep Lingfield Flat 12f Standard 3/9; 3 Oct Redcar Flat 14f Good 6/9; 12 Oct Yarmouth Flat 11.5f Good To Soft 7/12
    DATA for: Has won at this trip or further
- Moontune (hrs_17390014831) | 3yo F | 128lb | OR 68 | draw 5 | jockey Marco Ghiani | trainer Stuart Williams (14d 2/14) | headgear - | last run 23 days | form 4427 | MARKET 3.6% | 09:00 median 26.00 | Matchbook 28.00
    comment: She has run over today's trip and is back after 23 days, but 128 lb from stall five is no easy task.
    DATA: model 6.1% | style Held up (led 8% of runs) | runs in data 4 | last 3: 4 Sep Kempton Flat 8f Standard To Slow 4/4; 5 Oct Yarmouth Flat 8f Good To Firm 2/5; 25 Nov Kempton (AW) Flat 11f Standard / Slow 7/11 fig 62
    DATA against: Best recent form figure 62, 8 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Helga (hrs_59831247) | 3yo F | 133lb | OR 73 | draw 9 | jockey George Bass | trainer Jack Channon (14d 1/5) | headgear - | last run 25 days | form 8-1506 | MARKET 3.5% | 09:00 median 26.00 | Matchbook 28.00
    comment: Helga has run over today's trip and going, and she won four starts back, but she has only managed a sixth last time out and a fifth three starts back since.
    DATA: model 5.2% | style Prominent (led 29% of runs) | runs in data 4 | last 3: 25 Feb Kempton Flat 11f Standard To Slow 5/5; 29 Oct Bath Flat 10f Soft 11/12 fig 54; 23 Nov Wolverhampton (AW) Flat 12f Standard 6/11 fig 75
    DATA for: Best recent form figure 75, 5 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
- Fille Imbassee (hrs_54090848) | 3yo F | 127lb | OR 67 | draw 7 | jockey Ryan Sexton | trainer Julie Camacho (14d 2/10) | headgear h | last run 118 days | form 404122 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 65.00
    comment: She has run over today's trip and going before.
    DATA: model 10.2% | style Leader (led 83% of runs) | runs in data 8 | last 3: 25 Jun Leicester Flat 10f Good To Firm 1/3; 14 Jul Leicester Flat 10f Good To Firm 2/4; 22 Aug Redcar Flat 10f Good 2/9
    DATA for: Trainer 20% wins (2/10), last 14 days; Good recent finishing positions; Pace: may get an uncontested lead
    DATA against: Returns from a 118-day break

## 2:33 Southwell (AW) | race_id rac_32308287778 | AW Trials Day At Newcastle 13th Feb Handicap Stakes (Div I)
Flat | Class 6 | 1m13y | going Standard | AW | 11 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - Travis is the only habitual front-runner and may be allowed an easy lead.
- Kingcharles (hrs_58347590) | 3yo G | 125lb | OR 46 | draw 11 | jockey George Wood | trainer James Owen (14d 7/36) | headgear t (1st time) | last run 60 days | form 808074 | MARKET 23.5% | 09:00 median 3.75 | Matchbook 3.85 | CHECK (skip line 3.56)
    comment: Kingcharles showed a flicker last time with a fourth, but he is winless in his last six and was eighth or worse in most of those, and returns after 60 days off.
    DATA: model 9.8% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 5 Sep Navan Flat 10f Good 12/21; 9 Oct Dundalk Flat 10.7f Standard 7/14; 19 Oct Gowran Park (IRE) Flat 8.5f Soft 4/16 fig 55
    DATA for: Recent figures 9 lb above its current mark (looks well handicapped); Last-run finishing speed +2.6% vs that field (finished strongly); Carries 6 lb less than average; First-time headgear
    DATA against: Official rating 46, 5 lb below field average
- Splinterwood (hrs_59609879) | 4yo G | 128lb | OR 48 | draw 4 | jockey Jason Watson | trainer Michael Appleby (14d 6/29) | headgear - | last run 22 days | form -67934 | MARKET 16.7% | 09:00 median 5.00 | Matchbook 5.70
    comment: The risk is that he's yet to win in his last five starts.
    DATA: model 9.6% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 6 Jul Wolverhampton Flat 8.6f Standard 9/13; 16 Aug Southwell Flat 8.1f Standard 3/13; 26 Nov Chelmsford (AW) Flat 7f Standard 4/12 fig 51
    DATA for: Trainer 21% wins (6/29), last 14 days
- Travis (hrs_39848648) | 5yo G | 133lb | OR 53 | draw 3 | jockey Sean Kirrane | trainer Geoffrey Harker (14d 1/3) | headgear p | last run 16 days | form 006044 | MARKET 12.3% | 09:00 median 7.00 | Matchbook 7.60
    comment: Travis arrives fit after a run 16 days ago, finishing fourth last time out and fourth again two starts back, and he has run over today's trip and on this going before.
    DATA: model 10.7% | style Leader (led 29% of runs) | runs in data 14 | last 3: 16 Oct Redcar Flat 7f Good 13/18 fig 44; 7 Nov Southwell (AW) Flat 7f Standard 4/12 fig 57; 2 Dec Southwell (AW) Flat 7f Standard 4/11 fig 58
    DATA for: Best recent form figure 58, 5 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Pace: may get an uncontested lead
- Anncanya (hrs_66494127) | 3yo F | 132lb | OR 53 | draw 2 | jockey Marco Ghiani | trainer Peter Chapple-Hyam (14d 0/2) | headgear - | last run 27 days | form 6662 | MARKET 11.0% | 09:00 median 7.00 | Matchbook 9.20
    comment: Anncanya was second last time out, but that follows three sixths in her previous runs and she is yet to win in her last four starts.
    DATA: model 3.6% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 25 Aug Lingfield Flat 10f Standard 6/7; 26 Oct Kempton (AW) Flat 7f Standard / Slow 6/9 fig 32; 21 Nov Lingfield (AW) Flat 8f Standard 2/10 fig 54
    DATA for: Last-run finishing speed +2.9% vs that field (finished strongly)
- Yoko (hrs_52710378) | 3yo F | 133lb | OR 54 | draw 6 | jockey Hector Crouch | trainer David Loughnane (14d 3/14) | headgear - | last run 64 days | form -59463 | MARKET 7.8% | 09:00 median 11.00 | Matchbook 12.00
    comment: The risk is a 64-day layoff, with 133 lb from draw 6 and yet to win in her last five.
    DATA: model 11.6% | style Prominent (led 5% of runs) | runs in data 5 | last 3: 30 Aug Yarmouth Flat 7f Good To Soft 4/11; 27 Sep Ffos Las Flat 8f Soft 6/10; 15 Oct Southwell (AW) Flat 8f Standard 3/14 fig 57
    DATA for: Best recent form figure 57, 4 lb above field average; Trainer 21% wins (3/14), last 14 days; Last-run finishing speed +3.0% vs that field (finished strongly)
- Equion (hrs_27054447) | 8yo G | 135lb | OR 55 | draw 7 | jockey Luke Morris | trainer Tony Carroll (14d 5/53) | headgear p (1st time) | last run 50 days | form 498158 | MARKET 7.2% | 09:00 median 9.00 | Matchbook 17.50
    DATA: model 23.8% | style Held up (led 3% of runs) | runs in data 8 | last 3: 21 Sep Ffos Las Flat 8f Soft 1/9; 29 Sep Wolverhampton Flat 8.6f Standard 5/8; 29 Oct Bath Flat 8f Soft 8/14 fig 52
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Aged 8, older than most of this field
- Aplaceinthesun (hrs_55454168) | 3yo F | 126lb | OR 47 | draw 10 | jockey David Egan | trainer Ollie Sangster (14d 4/19) | headgear - | last run 18 days | form -74002 | MARKET 6.8% | 09:00 median 11.00 | Matchbook 16.00
    comment: Aplaceinthesun is yet to win in her last five starts, though a second last time out, 18 days ago, is a genuine plus, and she has run over today's trip and going.
    DATA: model 4.8% | style Held up (led 5% of runs) | runs in data 5 | last 3: 11 Aug Lingfield Flat 7f Standard 10/10; 31 Aug Chepstow Flat 7.1f Good To Soft 10/11; 30 Nov Kempton (AW) Flat 7f Standard / Slow 2/13 fig 56
    DATA for: Recent figures 9 lb above its current mark (looks well handicapped); Trainer 21% wins (4/19), last 14 days
- Supreme Lillia (hrs_58931201) | 3yo F | 134lb | OR 55 | draw 5 | jockey Conor Whiteley(5) | trainer Gemma Tutty (14d 1/7) | headgear - | last run 16 days | form -65876 | MARKET 5.6% | 09:00 median 15.00 | Matchbook 17.50
    comment: Supreme Lillia has been beaten in each of her last five, with a sixth last time out and a seventh two starts back, though she has run over today's trip and going and is fresh enough after 16 days.
    DATA: model 7.5% | style Held up (led 3% of runs) | runs in data 5 | last 3: 12 Oct Newcastle Flat 6f Standard 8/11; 30 Oct Newcastle (AW) Flat 7f Standard 7/10 fig 51; 2 Dec Southwell (AW) Flat 8f Standard 6/12 fig 53
    DATA against: Poor recent finishing positions
- Typeface (hrs_50590337) | 4yo G | 135lb | OR 55 | draw 9 | jockey Charles Bishop | trainer Ian Williams (14d 2/15) | headgear tp | last run 15 days | form 432108 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 26.00
    comment: Typeface was beaten into eighth last time out and unplaced the run before, so the form has tailed off since a win three starts back. He has run over today's trip and going and is fresh enough after 15 days, but carrying 135 lb from draw 9, he is hard to fancy.
    DATA: model 8.6% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 23 Oct Wolverhampton (AW) Flat 8.5f Standard 1/11 fig 55; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 12/12 fig 27; 3 Dec Southwell (AW) Flat 8f Standard 8/9 fig 45
    DATA for: Has won at this trip or further
- Walk On Walk On (hrs_53148704) | 3yo G | 130lb | OR 51 | draw 8 | jockey Ryan Sexton | trainer Philip Kirby (14d 0/12) | headgear p | last run 25 days | form 271670 | MARKET 3.7% | 09:00 median 23.00 | Matchbook 27.00
    DATA: model 6.3% | style Prominent (led 29% of runs) | runs in data 11 | last 3: 19 Sep Newcastle Flat 8f Standard 6/10; 6 Nov Newcastle (AW) Flat 8f Standard 7/14 fig 48; 23 Nov Newcastle (AW) Flat 8f Standard 11/14 fig 37
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 48, 5 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Last-run finishing speed -2.5% vs that field (faded); Poor recent finishing positions
- Rogue Desire (hrs_55795012) | 3yo F | 126lb | OR 47 | draw 1 | jockey Jack Doughty | trainer Tony Carroll (14d 5/53) | headgear - | last run 27 days | form 755706 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 100.00
    comment: Rogue Desire is yet to win in her last six, with a sixth last time out and a run of fifth and seventh finishes before that, but she has run over today's trip and going and sits on an official mark of 47.
    DATA: model 3.8% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 22 Sep Southwell Flat 16.5f Standard 7/9; 24 Oct Southwell (AW) Flat 8f Standard 10/13 fig 43; 21 Nov Lingfield (AW) Flat 8f Standard 6/10 fig 41
    DATA against: Best recent form figure 43, 10 lb below field average; Poor recent finishing positions

## 3:08 Southwell (AW) | race_id rac_32307929433 | AW Trials Day At Newcastle 13th Feb Handicap Stakes (Div II)
Flat | Class 6 | 1m13y | going Standard | AW | 11 runners | rating band 0-55 | age 3yo+
DATA pace: Lone leader - Double Time is the only habitual front-runner and may be allowed an easy lead.
- Double Time (hrs_29906261) | 8yo G | 135lb | OR 55 | draw 2 | jockey Callum Hutchinson | trainer Mitchell Hunt & Tim Vaughan (14d 0/6) | headgear ht | last run 9 days | form 700883 | MARKET 20.0% | 09:00 median 4.33 | Matchbook 4.50 | CHECK (skip line 4.11)
    comment: Double Time steps up in fitness terms after a third last time out just nine days ago, and he has run over today's trip and going before.
    DATA: model 13.2% | style Prominent (led 43% of runs) | runs in data 6 | last 3: 14 Oct Kempton (AW) Flat 8f Standard / Slow 8/9 fig 42; 27 Nov Southwell (AW) Flat 8f Standard 8/13 fig 53; 9 Dec Kempton (AW) Flat 8f Standard / Slow 3/13 fig 57
    DATA for: Best recent form figure 57, 5 lb above field average
- The Ormer Gatherer (hrs_25286387) | 7yo G | 128lb | OR 48 | draw 9 | jockey Laura Coughlan(3) | trainer Henrietta C Knight (14d 1/8) | headgear - | last run 10 days | form -73332 | MARKET 17.2% | 09:00 median 5.00 | Matchbook 5.30
    comment: He is fit after ten days off and has run over today's trip and going.
    DATA: model 17.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 24 Oct Southwell (AW) Flat 12f Standard 3/14 fig 41; 1 Dec Wolverhampton (AW) Flat 8.5f Standard 3/12 fig 51; 8 Dec Southwell (AW) Flat 7f Standard 2/14 fig 53
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
- Gressington (hrs_37026010) | 5yo G | 134lb | OR 54 | draw 5 | jockey Ryan Sexton | trainer Julie Camacho (14d 2/10) | headgear hp | last run 23 days | form 745405 | MARKET 14.3% | 09:00 median 5.50 | Matchbook 6.80
    comment: The risk is a winless run, with a fifth last time out and a fourth five starts back his best recent finishes.
    DATA: model 9.1% | style Prominent (led 4% of runs) | runs in data 14 | last 3: 1 Oct Newcastle Flat 8f Standard 4/8; 20 Oct Newcastle (AW) Flat 7f Standard 12/14 fig 47; 25 Nov Newcastle (AW) Flat 7f Standard 5/12 fig 52
    DATA for: Trainer 20% wins (2/10), last 14 days
- Mercurius Power (hrs_21963634) | 8yo G | 131lb | OR 51 | draw 4 | jockey Lewis Edmunds | trainer Jessica Macey (14d 1/4) | headgear tp | last run 14 days | form 254442 | MARKET 14.1% | 09:00 median 6.00 | Matchbook 6.60
    comment: Mercurius Power arrives fresh from a second last time out, 14 days ago, and has run over today's trip and going before, though he is yet to win in his last six starts.
    DATA: model 11.8% | style Midfield (led 3% of runs) | runs in data 14 | last 3: 10 Oct Southwell Flat 8.1f Standard 4/12; 31 Oct Southwell (AW) Flat 8f Standard 4/12 fig 50; 4 Dec Newcastle (AW) Flat 8f Standard 2/12 fig 53
- Riyadh Gem (hrs_45855124) | 4yo G | 135lb | OR 55 | draw 3 | jockey George Wood | trainer Faye Bramley (14d 0/10) | headgear p | last run 25 days | form -85000 | MARKET 9.7% | 09:00 median 9.00 | Matchbook 9.40
    comment: The risk is a recent form line of three straight unplaced runs, leaving him yet to win in his last five starts.
    DATA: model 3.1% | style Midfield (led 8% of runs) | runs in data 5 | last 3: 15 May Newbury Flat 8f Good 13/13; 29 Oct Bath Flat 8f Soft 13/14 fig 34; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 11/12 fig 34
    DATA against: Best recent form figure 34, 18 lb below field average; Recent figures 21 lb below its current mark (looks high in the weights); Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions
- African Spirit (hrs_37289504) | 5yo G | 133lb | OR 53 | draw 1 | jockey Charles Bishop | trainer Ian Williams (14d 2/15) | headgear tb (1st time) | last run 25 days | form 333173 | MARKET 8.8% | 09:00 median 9.00 | Matchbook 11.50
    comment: African Spirit was third last time out and has finished in the first three in five of his last six, including a win three starts back, while he has run over today's trip and going.
    DATA: model 15.9% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 29 Sep Wolverhampton Flat 8.6f Standard 1/8; 24 Oct Southwell (AW) Flat 8f Standard 7/13 fig 49; 23 Nov Newcastle (AW) Flat 8f Standard 3/14 fig 62
    DATA for: Best recent form figure 62, 10 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Last-run finishing speed +3.9% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; First-time headgear
- Star Suepreme (hrs_60395013) | 3yo F | 129lb | OR 50 | draw 6 | jockey Sean Levey | trainer Lemos De Souza (14d 0/5) | headgear p | last run 48 days | form 591734 | MARKET 6.0% | 09:00 median 13.00 | Matchbook 17.00
    comment: Star Suepreme was a fourth last time out and a third two starts back, so she has been running with credit, and she has run over today's trip and going before.
    DATA: model 7.3% | style Prominent (led 4% of runs) | runs in data 8 | last 3: 22 Sep Beverley Flat 9.9f Good 7/12; 12 Oct Yarmouth Flat 8f Good To Soft 3/12; 31 Oct Southwell (AW) Flat 8f Standard 4/14 fig 53
    DATA for: Has won at this trip or further
- Back From Dubai (hrs_20016514) | 9yo G | 126lb | OR 46 | draw 10 | jockey Finley Marsh | trainer Roy Bowring (14d 0/2) | headgear - | last run 93 days | form 406377 | MARKET 3.9% | 09:00 median 19.00 | Matchbook 30.00
    comment: Back From Dubai has been beaten in his last two outings, finishing a seventh both times, though a third three starts back shows he can get closer, and he has run over today's trip and going before.
    DATA: model 5.3% | style Prominent (led 23% of runs) | runs in data 11 | last 3: 13 Aug Beverley Flat 8.5f Good To Firm 3/10; 31 Aug Ripon Flat 9.8f Soft 7/10; 16 Sep Beverley Flat 8.5f Good 7/10
    DATA against: Returns from a 93-day break; Aged 9, older than most of this field
- A Daughters Love (hrs_51273152) | 3yo F | 132lb | OR 53 | draw 8 | jockey Kaiya Fraser | trainer David Flood (14d 0/4) | headgear tp | last run 24 days | form 568748 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 44.00
    comment: A Daughters Love is winless in her last six, with an eighth last time out and a fourth two starts back her best recent effort, but she has run over today's trip and going and returns after 24 days.
    DATA: model 8.5% | style Held up (led 3% of runs) | runs in data 20 | last 3: 26 Oct Leicester Flat 12f Soft 7/13 fig 44; 21 Nov Lingfield (AW) Flat 8f Standard 4/10 fig 53; 24 Nov Lingfield (AW) Flat 10f Standard 8/14 fig 47
    DATA for: Has won at this trip or further
- Hey Crackers (hrs_40820416) | 5yo G | 126lb | OR 45 | draw 7 | jockey Faye McManoman | trainer Suzzanne France (14d 0/0) | headgear - | wind surgery | last run 364 days | form 9/604- | MARKET 2.0% | 09:00 median 34.00 | Matchbook 80.00
    comment: Winless in his last four, Hey Crackers returns after 364 days off and has finished no better than a fourth last time out, so he is hard to fancy at 126 lb from stall seven.
    DATA: model 6.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Official rating 45, 5 lb below field average; Returns from a 364-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Lady Margret (hrs_54875422) | 4yo F | 126lb | OR 44 | draw 11 | jockey Luke Morris | trainer Tony Carroll (14d 5/53) | headgear - | last run 95 days | form 806047 | MARKET 1.5% | 09:00 median 51.00 | Matchbook 120.00
    comment: Winless in her last six, Lady Margret was seventh last time out, 95 days ago, and has been no better than a fourth two starts back, so she is hard to fancy from draw 11 under 126 lb. On the plus side, she has run over today's trip and going, and an official mark of 44 is low.
    DATA: model 2.5% | style Held up (led 3% of runs) | runs in data 6 | last 3: 14 Aug Epsom Downs Flat 10.1f Good To Firm 10/10; 31 Aug Chepstow Flat 7.1f Good To Soft 4/11; 14 Sep Kempton Flat 8f Standard To Slow 7/10
    DATA against: Official rating 44, 6 lb below field average; Returns from a 95-day break

## 3:40 Southwell (AW) | race_id rac_32307931370 | ARC All Weather Bonus Nursery Handicap Stakes
Flat | Class 6 | 7f14y | going Standard | AW | 14 runners | rating band 0-65 | age 2yo
DATA pace: Lone leader - Re Shardana is the only habitual front-runner and may be allowed an easy lead.
- Harry Who (hrs_66272290) | 2yo C | 126lb | OR 56 | draw 8 | jockey Oisin Orr | trainer Richard & Peter Fahey (14d 4/14) | headgear - | last run 13 days | form 4449 | MARKET 15.8% | 09:00 median 5.00 | Matchbook 5.70 | CHECK (skip line 4.75)
    comment: The risk is a ninth last time out, and he is yet to win in recent starts.
    DATA: model 10.0% | style Held up (led 3% of runs) | runs in data 4 | last 3: 31 Aug Ripon Flat 6f Soft 4/8; 17 Sep Southwell Flat 6.1f Standard 4/12; 5 Dec Newcastle (AW) Flat 7f Standard 9/14 fig 50
    DATA for: Trainer 29% wins (4/14), last 14 days
    DATA against: Best recent form figure 50, 6 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights)
- Orfilia (hrs_17391206980) | 2yo F | 132lb | OR 62 | draw 12 | jockey Callum Rodriguez | trainer David O'Meara (14d 1/13) | headgear - | last run 13 days | form 48452 | MARKET 13.6% | 09:00 median 5.50 | Matchbook 7.00
    comment: Yet to win in her last five starts, though, and 132 lb from stall 12 is the main risk.
    DATA: model 12.7% | style Held up (led 4% of runs) | runs in data 5 | last 3: 22 Sep Southwell Flat 7.1f Standard 4/10; 20 Nov Wolverhampton (AW) Flat 7f Standard 5/11 fig 57; 5 Dec Newcastle (AW) Flat 7f Standard 2/14 fig 62
    DATA for: Best recent form figure 62, 6 lb above field average
- Admiral Leach (hrs_62168820) | 2yo G | 127lb | OR 57 | draw 4 | jockey Rowan Scott | trainer Ed Dunlop (14d 2/6) | headgear p (1st time) | last run 23 days | form 09059 | MARKET 12.1% | 09:00 median 6.50 | Matchbook 7.60
    comment: Winless in his last five, Admiral Leach was ninth last time out, 23 days ago, though he has run over today's trip and going before and a fifth two starts back is his best recent finish.
    DATA: model 8.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 18 Sep Newbury Flat 6f Good 12/15; 6 Nov Newcastle (AW) Flat 7f Standard 5/11 fig 60; 25 Nov Kempton (AW) Flat 8f Standard / Slow 9/14 fig 51
    DATA for: Best recent form figure 60, 4 lb above field average; Trainer 33% wins (2/6), last 14 days; First-time headgear
- Pon Pon Dalia (hrs_64555652) | 2yo F | 135lb | OR 65 | draw 6 | jockey Marco Ghiani | trainer Marco Botti (14d 4/18) | headgear - | last run 32 days | form 52189 | MARKET 11.6% | 09:00 median 6.50 | Matchbook 8.20
    comment: Two modest latest runs are the only reservation, but she is fresh after 32 days off.
    DATA: model 10.6% | style Prominent (led 29% of runs) | runs in data 5 | last 3: 7 Sep Wolverhampton Flat 6.1f Standard 1/6; 3 Oct Newmarket Flat 7f Good To Firm 8/15; 16 Nov Wolverhampton (AW) Flat 6f Standard 9/9 fig 54
    DATA for: Official rating 65, 6 lb above field average; Trainer 22% wins (4/18), last 14 days
    DATA against: Recent figures 11 lb below its current mark (looks high in the weights); Carries 6 lb more than average
- Sheephavenbay (hrs_65642500) | 2yo C | 132lb | OR 62 | draw 9 | jockey George Wood | trainer James Horton (14d 1/4) | headgear - | last run 17 days | form 764 | MARKET 11.3% | 09:00 median 6.50 | Matchbook 8.60
    comment: He does have experience of today's trip and going, and he's fit enough after 17 days off, though 132 lb from draw 9 is a stiff ask.
    DATA: model 8.8% | style Held up (led 4% of runs) | runs in data 3 | last 3: 13 Jun Leicester Flat 7f Good 7/8; 5 Nov Chelmsford (AW) Flat 7.5f Standard 6/12 fig 48; 1 Dec Kempton (AW) Flat 7f Standard / Slow 4/7 fig 49
    DATA against: Best recent form figure 49, 7 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights)
- Hello You Ten (hrs_66655519) | 2yo G | 129lb | OR 59 | draw 10 | jockey Kieran O'Neill | trainer Scott Dixon (14d 5/21) | headgear t | last run 13 days | form 382743 | MARKET 10.6% | 09:00 median 8.00 | Matchbook 8.40
    DATA: model 7.3% | style Prominent (led 29% of runs) | runs in data 9 | last 3: 19 Oct Wolverhampton (AW) Flat 7f Standard 7/12 fig 61; 23 Nov Wolverhampton (AW) Flat 9.5f Standard 4/5 fig 52; 5 Dec Newcastle (AW) Flat 7f Standard 3/14 fig 60
    DATA for: Best recent form figure 61, 5 lb above field average; Trainer 24% wins (5/21), last 14 days
- Wintour (hrs_65225209) | 2yo F | 133lb | OR 63 | draw 1 | jockey Hector Crouch | trainer Clive Cox (14d 0/7) | headgear - | last run 50 days | form 9640 | MARKET 7.4% | 09:00 median 10.00 | Matchbook 13.50
    comment: The risk is a 50-day absence after an unplaced run last time out, and she is yet to win in recent form.
    DATA: model 6.4% | style Held up (led 4% of runs) | runs in data 4 | last 3: 15 Sep Yarmouth Flat 7f Good To Soft 6/9; 9 Oct Kempton Flat 6f Standard To Slow 4/8; 29 Oct Southwell (AW) Flat 7f Standard 12/13 fig 56
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights)
- Better Nature (hrs_64780646) | 2yo G | 131lb | OR 61 | draw 3 | jockey Callum Hutchinson | trainer Jonathan Portman (14d 1/10) | headgear p | last run 28 days | form 265517 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 21.00
    comment: Better Nature won two starts back but was only seventh last time out, and he has run over today's trip and going before.
    DATA: model 7.6% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 18 Sep Wolverhampton Flat 7.2f Standard 5/12; 19 Oct Wolverhampton (AW) Flat 7f Standard 1/10 fig 60; 20 Nov Wolverhampton (AW) Flat 7f Standard 7/11 fig 55
    DATA for: Best recent form figure 60, 4 lb above field average; Has won at this trip or further
- Ten of Clubs (hrs_65710876) | 2yo G | 124lb | OR 54 | draw 13 | jockey Christian Howarth(3) | trainer Scott Dixon (14d 5/21) | headgear p | last run 17 days | form 030837 | MARKET 4.2% | 09:00 median 17.00 | Matchbook 27.00
    DATA: model 3.7% | style Midfield (led 23% of runs) | runs in data 8 | last 3: 19 Oct Wolverhampton (AW) Flat 7f Standard 8/12 fig 48; 5 Nov Chelmsford (AW) Flat 7f Standard 3/11 fig 63; 1 Dec Wolverhampton (AW) Flat 6f Standard 7/10 fig 49
    DATA for: Best recent form figure 63, 7 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Trainer 24% wins (5/21), last 14 days; Last-run finishing speed +2.0% vs that field (finished strongly)
- Halcon (hrs_65322390) | 2yo F | 123lb | OR 53 | draw 2 | jockey Sean Kirrane | trainer Tim Easterby (14d 0/8) | headgear b | last run 13 days | form 680857 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 48.00
    comment: On the plus side, she has run over today's trip and going before, and is back quickly after 13 days.
    DATA: model 5.3% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 6 Nov Newcastle (AW) Flat 7f Standard 8/11 fig 53; 19 Nov Newcastle (AW) Flat 6f Standard 5/12 fig 59; 5 Dec Newcastle (AW) Flat 7f Standard 7/14 fig 51
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Carries 6 lb less than average
    DATA against: Official rating 53, 6 lb below field average; Trainer 0 wins from 8 runs, last 14 days
- Holliesthedollie (hrs_60821502) | 2yo F | 134lb | OR 64 | draw 7 | jockey Harry Davies | trainer Jonathan Portman (14d 1/10) | headgear - | last run 56 days | form 480109 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 60.00
    comment: Holliesthedollie won three starts back but has been well beaten since, including a ninth last time out, and returns after 56 days off.
    DATA: model 9.7% | style Held up (led 8% of runs) | runs in data 7 | last 3: 29 Aug Windsor Flat 6.1f Soft 1/11; 6 Oct Leicester Flat 6f Good To Firm 12/13; 23 Oct Wolverhampton (AW) Flat 6f Standard 9/13 fig 54
    DATA for: Official rating 64, 5 lb above field average
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Carries 5 lb more than average
- State of America (hrs_17389805188) | 2yo F | 134lb | OR 64 | draw 5 | jockey Lewis Edmunds | trainer Jessica Macey (14d 1/4) | headgear - | last run 20 days | form 865 | MARKET 2.0% | 09:00 median 34.00 | Matchbook 80.00
    comment: State of America is yet to win in her last three, finishing fifth last time out, then a sixth and an eighth, though she's fresh enough after 20 days and has run over today's trip and going.
    DATA: model 5.4% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 26 Aug Newbury Flat 6f Good To Firm 8/10; 27 Oct Wolverhampton (AW) Flat 7f Standard 6/6 fig 56; 28 Nov Southwell (AW) Flat 7f Standard 5/8 fig 57
    DATA for: Official rating 64, 5 lb above field average
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Carries 5 lb more than average
- Tidal Force (hrs_65973397) | 2yo G | 117lb | OR 47 | draw 11 | jockey Luke Morris | trainer Hugo Palmer (14d 1/7) | headgear b | last run 53 days | form 9680 | MARKET 1.3% | 09:00 median 67.00 | Matchbook 120.00
    comment: Tidal Force is hard to fancy, unplaced last time out after an eighth and a sixth in his previous runs and yet to win in his last four starts, with 53 days off the track too.
    DATA: model 2.4% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 12 Sep Chester Flat 7f Soft 6/8; 21 Sep Wolverhampton Flat 7.2f Standard 8/11; 26 Oct Leicester Flat 7f Soft 12/12
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 47, 12 lb below field average; Poor recent finishing positions
- Re Shardana (hrs_17390333989) | 2yo G | 123lb | OR 53 | draw 14 | jockey Jack Doughty | trainer Clare Hobson (14d 1/4) | headgear tp | last run 22 days | form 796 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 170.00
    comment: Re Shardana is hard to fancy, having finished sixth, ninth and seventh in his last three starts and yet to win in that spell.
    DATA: model 1.8% | style Leader (led 72% of runs) | runs in data 3 | last 3: 7 Aug Newmarket Flat 7f Good To Firm 7/8; 5 Nov Chelmsford (AW) Flat 7.5f Standard 9/12 fig 41; 26 Nov Chelmsford (AW) Flat 7f Standard 6/6 fig 31
    DATA for: Carries 6 lb less than average; Pace: may get an uncontested lead
    DATA against: Best recent form figure 41, 15 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 53, 6 lb below field average; Poor recent finishing positions

## 4:10 Southwell (AW) | race_id rac_32307933307 | AWC Season 14 Has Begun EBF Fillies' Novice Stakes (GBB Race)
Flat | Class 3 | 7f14y | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Unclear - Running styles known for only 3 of 8 runners.
- Bessie Smith (hrs_17397064468) | 2yo F | 128lb | OR - | draw 4 | jockey Callum Shepherd | trainer Simon Crisford (14d 4/13) | headgear - | last run - days | form - | MARKET 26.4% | 09:00 median 3.25 | Matchbook 3.55 | CHECK (skip line 3.09)
    DATA: model 11.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (4/13), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sassy Simone (hrs_17397068640) | 2yo F | 128lb | OR - | draw 8 | jockey Callum Hutchinson | trainer Andrew Balding (14d 8/36) | headgear - | last run - days | form - | MARKET 22.3% | 09:00 median 4.00 | Matchbook 4.10
    DATA: model 11.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 22% wins (8/36), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Swanepoel (hrs_17395884835) | 2yo F | 128lb | OR - | draw 3 | jockey Tyler Heard | trainer John & Thady Gosden (14d 4/13) | headgear - | last run - days | form - | MARKET 14.4% | 09:00 median 5.00 | Matchbook 7.60
    DATA: model 11.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 31% wins (4/13), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Spell Catcher (hrs_17393093767) | 2yo F | 128lb | OR - | draw 1 | jockey Joe Leavy | trainer Richard Hannon (14d 3/22) | headgear - | last run 11 days | form 44 | MARKET 10.7% | 09:00 median 8.00 | Matchbook 9.00
    DATA: model 15.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 7 Oct Nottingham Flat 6.1f Good 4/8; 7 Dec Wolverhampton (AW) Flat 7f Standard 4/10 fig 59
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Dalanijujo Clan (hrs_17394187874) | 2yo F | 128lb | OR - | draw 6 | jockey George Bass | trainer Jack Channon (14d 1/5) | headgear - | last run 18 days | form 7 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 13.00
    DATA: model 18.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 30 Nov Kempton (AW) Flat 7f Standard / Slow 7/14 fig 51
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Costa Verde (hrs_63811153) | 2yo F | 128lb | OR - | draw 5 | jockey Rowan Scott | trainer Kevin Philippart de Foy (14d 0/6) | headgear - | last run 84 days | form 90 | MARKET 6.9% | 09:00 median 13.00 | Matchbook 13.50
    DATA: model 9.2% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 14 Jul Wolverhampton Flat 7.2f Standard 9/12; 25 Sep Haydock Flat 7f Soft 10/10
    DATA against: Last-run finishing speed -9.9% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Reeler (hrs_17396180004) | 2yo F | 128lb | OR - | draw 2 | jockey David Egan | trainer Tom Clover (14d 0/1) | headgear - | last run - days | form - | MARKET 6.5% | 09:00 median 13.00 | Matchbook 15.00
    DATA: model 11.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Miracoli (hrs_17395544817) | 2yo F | 128lb | OR - | draw 7 | jockey Jason Watson | trainer Brian Meehan (14d 0/2) | headgear - | last run - days | form - | MARKET 5.0% | 09:00 median 19.00 | Matchbook 19.00
    DATA: model 11.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 4:40 Southwell (AW) | race_id rac_32307935244 | ARC AW Bonus Is One Of A Kind Handicap Stakes
Flat | Class 5 | 7f14y | going Standard | AW | 9 runners | rating band 0-75 | age 4yo+
DATA pace: Lone leader - Bay Breeze is the only habitual front-runner and may be allowed an easy lead.
- Mini Mac (hrs_45193456) | 4yo G | 132lb | OR 72 | draw 6 | jockey Marco Ghiani | trainer James Owen (14d 7/36) | headgear b | last run 16 days | form 041111 | MARKET 28.4% | 09:00 median 3.00 | Matchbook 3.35 | CHECK (skip line 2.85)
    DATA: model 28.7% | style Held up (led 3% of runs) | runs in data 12 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 1/13 fig 57; 3 Nov Wolverhampton (AW) Flat 7f Standard 1/10 fig 54; 2 Dec Southwell (AW) Flat 8f Standard 1/12 fig 72
    DATA for: Has won at this trip or further; Good recent finishing positions
- Split Elevens (hrs_21713517) | 8yo G | 134lb | OR 74 | draw 2 | jockey David Egan | trainer John Butler (14d 2/21) | headgear - | last run 17 days | form 222311 | MARKET 15.2% | 09:00 median 5.00 | Matchbook 6.80
    comment: Split Elevens arrives in cracking form, a winner last time out and again two starts back, with a third three starts back and seconds before that, and he has run over today's trip and going.
    DATA: model 15.1% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 16 Nov Wolverhampton (AW) Flat 7f Standard 3/11 fig 72; 25 Nov Kempton (AW) Flat 7f Standard / Slow 1/13 fig 76; 1 Dec Kempton (AW) Flat 7f Standard / Slow 1/10 fig 76
    DATA for: Best recent form figure 76, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Phoenix of Dreams (hrs_38058132) | 5yo G | 135lb | OR 75 | draw 7 | jockey Rowan Scott | trainer John & Sean Quinn (14d 0/4) | headgear - | last run 23 days | form 321815 | MARKET 13.7% | 09:00 median 6.50 | Matchbook 6.80
    comment: The one concern is a fifth last time out, and he carries 135 lb from draw 7.
    DATA: model 10.8% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 26 Oct Redcar Flat 7f Heavy 8/12 fig 61; 17 Nov Southwell (AW) Flat 7f Standard 1/11 fig 77; 25 Nov Kempton (AW) Flat 7f Standard / Slow 5/13 fig 67
    DATA for: Best recent form figure 77, 7 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly); Has won at this trip or further
- Stenmark (hrs_41939156) | 4yo G | 135lb | OR 75 | draw 4 | jockey Rhys Clutterbuck | trainer Gihan Arnolda (14d 0/1) | headgear - | last run 20 days | form 826082 | MARKET 13.4% | 09:00 median 6.00 | Matchbook 7.60
    DATA: model 8.6% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 31 Oct Newmarket Flat 7f Good To Soft 12/16 fig 62; 22 Nov Lingfield (AW) Flat 7f Standard 8/11 fig 68; 28 Nov Southwell (AW) Flat 7f Standard 2/10 fig 73
- Bad Habits (hrs_45791935) | 4yo G | 125lb | OR 65 | draw 5 | jockey Luke Morris | trainer Ruth Carr (14d 0/11) | headgear - | last run 6 days | form 360112 | MARKET 12.9% | 09:00 median 7.00 | Matchbook 7.20
    comment: Quick back-out after six days and 125 lb from stall five make this hard to fancy.
    DATA: model 12.1% | style Held up (led 5% of runs) | runs in data 17 | last 3: 26 Nov Chelmsford (AW) Flat 7f Standard 1/12 fig 70; 2 Dec Southwell (AW) Flat 7f Standard 1/11 fig 67; 12 Dec Wolverhampton (AW) Flat 7f Standard 2/10 fig 68
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 65, 7 lb below field average; Trainer 0 wins from 11 runs, last 14 days
- Packetofbiscuits (hrs_39960368) | 4yo G | 128lb | OR 68 | draw 1 | jockey Tyler Heard | trainer John Mackie (14d 1/8) | headgear - | last run 17 days | form 607528 | MARKET 9.4% | 09:00 median 9.50 | Matchbook 9.80
    comment: Without a win in his last six starts, Packetofbiscuits was eighth last time out, though a second two starts back shows he can go close, and he has run over today's trip and going before.
    DATA: model 6.5% | style Midfield (led 3% of runs) | runs in data 18 | last 3: 5 Nov Southwell (AW) Flat 8f Standard 5/12 fig 60; 17 Nov Southwell (AW) Flat 7f Standard 2/11 fig 72; 1 Dec Wolverhampton (AW) Flat 7f Standard 8/11 fig 63
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Maldevious (hrs_43796683) | 4yo F | 134lb | OR 74 | draw 8 | jockey Harry Russell | trainer Brian Ellison (14d 1/8) | headgear tp | last run 24 days | form 544515 | MARKET 4.8% | 09:00 median 17.00 | Matchbook 21.00
    comment: Maldevious showed she can win when scoring two starts back, and she's fit after 24 days off, with experience of today's trip and going.
    DATA: model 10.4% | style Held up (led 3% of runs) | runs in data 13 | last 3: 5 Nov Southwell (AW) Flat 6f Standard 5/9 fig 67; 17 Nov Southwell (AW) Flat 7f Standard 1/9 fig 74; 24 Nov Wolverhampton (AW) Flat 7f Standard 5/10 fig 63
    DATA for: Best recent form figure 74, 4 lb above field average; Has won at this trip or further
- Ceo Stealth Mode (hrs_50965033) | 4yo G | 134lb | OR 74 | draw 3 | jockey Gina Mangan | trainer Suzzanne France (14d 0/0) | headgear - | last run 55 days | form 1-560 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 140.00
    comment: The main risk is his form since, unplaced last time out and 55 days off the track.
    DATA: model 3.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 5 Sep Newcastle Flat 7.1f Standard 5/9; 13 Oct Wolverhampton Flat 7.2f Standard 6/9; 24 Oct Doncaster Flat 7f Heavy 11/13 fig 44
    DATA against: Best recent form figure 44, 26 lb below field average; Recent figures 30 lb below its current mark (looks high in the weights)
- Bay Breeze (hrs_24846409) | 7yo G | 128lb | OR 68 | draw 9 | jockey Duran Fentiman | trainer Tim Easterby (14d 0/8) | headgear p | last run 31 days | form 117710 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 150.00
    comment: Bay Breeze won three of his last six, including two starts back, but was unplaced last time and has twice finished seventh in that spell, so consistency is a worry.
    DATA: model 4.3% | style Prominent (led 43% of runs) | runs in data 13 | last 3: 31 Oct Newmarket Flat 6f Good To Soft 7/10 fig 58; 4 Nov Musselburgh Flat 7f Soft 1/12 fig 69; 17 Nov Southwell (AW) Flat 7f Standard 11/11 fig 53
    DATA for: Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -3.3% vs that field (faded)

## 5:10 Southwell (AW) | race_id rac_32307937181 | Midnite Aint Your Grandads Bookie Handicap Stakes (GBBPlus Race)
Flat | Class 4 | 2m102y | going Standard | AW | 5 runners | rating band 0-80 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Hello Friend (hrs_64460235) | 3yo F | 137lb | OR 80 | draw 2 | jockey Pierre-Louis Jamin | trainer K. R. Burke (14d 3/9) | headgear p (1st time) | last run 18 days | form 425222 | MARKET 27.0% | 09:00 median 3.50 | Matchbook 3.45 | CHECK (skip line 3.32)
    comment: Runner-up last time out, and a second two and three starts back too, Hello Friend has been consistent without a win, and she's fit after 18 days off.
    DATA: model 33.6% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 7 Oct Nottingham Flat 14f Good To Soft 2/7; 4 Nov Nottingham Flat 16f Soft 2/13 fig 80; 30 Nov Wolverhampton (AW) Flat 16.5f Standard 2/5 fig 75
    DATA for: Best recent form figure 80, 10 lb above field average; Official rating 80, 6 lb above field average; Trainer 33% wins (3/9), last 14 days; Good recent finishing positions; First-time headgear
- Gemmari (hrs_45475591) | 4yo G | 133lb | OR 71 | draw 3 | jockey Sean Levey | trainer Richard Hannon (14d 3/22) | headgear - | last run 46 days | form 750823 | MARKET 26.3% | 09:00 median 3.25 | Matchbook 3.85
    comment: The main risk is that he is yet to win in his last six starts and returns after 46 days off.
    DATA: model 13.4% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 18 Sep Newbury Flat 10f Good 8/8; 7 Oct Kempton Flat 16f Standard To Slow 2/9; 2 Nov Chelmsford (AW) Flat 13.5f Standard 3/6 fig 66
    DATA for: Good recent finishing positions
- King Kernow (hrs_43002533) | 4yo G | 129lb | OR 67 | draw 5 | jockey Finley Marsh | trainer J. S. Moore (14d 1/10) | headgear p | last run 16 days | form 222-82 | MARKET 19.9% | 09:00 median 4.50 | Matchbook 4.90
    comment: King Kernow has been second in four of his last five starts, including last time out 16 days ago, and has run on today's going before, so he's a solid threat. The risk is that he's yet to win, and 129 lb is a hefty burden.
    DATA: model 16.9% | style Prominent (led 38% of runs) | runs in data 2 | last 3: 18 Nov Kempton (AW) Flat 12f Standard / Slow 8/13 fig 60; 2 Dec Southwell (AW) Flat 14f Standard 2/9 fig 65
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 65, 5 lb below field average; Official rating 67, 7 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Tarbat Ness (hrs_29295357) | 7yo G | 138lb | OR 76 | draw 4 | jockey Gina Mangan | trainer John Berry (14d 0/2) | headgear b | last run 30 days | form 032217 | MARKET 15.5% | 09:00 median 5.50 | Matchbook 6.80
    comment: Seventh last time out after a win two starts back, Tarbat Ness has been in the frame often enough, with a second three starts back among the better efforts, and he has run over today's trip and going.
    DATA: model 14.1% | style Held up (led 8% of runs) | runs in data 15 | last 3: 26 Sep Ripon Flat 16f Good 2/5; 26 Oct Southwell (AW) Flat 16.5f Standard 1/6 fig 67; 18 Nov Kempton (AW) Flat 16f Standard / Slow 7/7 fig 62
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Aged 7, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Brosna Town (hrs_37110850) | 5yo G | 138lb | OR 76 | draw 1 | jockey Conor Whiteley(5) | trainer Jessica Bedi (14d 1/9) | headgear tp | last run 1 days | form 6-0026 | MARKET 11.4% | 09:00 median 8.00 | Matchbook 8.40
    comment: The main risk is that he's yet to win in his last five starts and was sixth last time out.
    DATA: model 22.0% | style Midfield (led 23% of runs) | runs in data 10 | last 3: 2 Nov Chelmsford (AW) Flat 13.5f Standard 2/6 fig 71; 1 Dec Sedgefield Hurdle 17f Good 3/4 fig 100; 17 Dec Lingfield (AW) Flat 16f Standard 6/8 fig 66
    DATA for: Good recent finishing positions

## 5:40 Southwell (AW) | race_id rac_32307939118 | Midnite A Next Generation Betting App Fillies' Handicap Stakes
Flat | Class 5 | 6f16y | going Standard | AW | 9 runners | rating band 0-70 | age 3yo+
DATA pace: Lone leader - Sibyl Charm is the only habitual front-runner and may be allowed an easy lead.
- Insuspense (hrs_45950660) | 4yo F | 131lb | OR 66 | draw 9 | jockey Kaiya Fraser | trainer Ross Burdon (14d 0/4) | headgear t | last run 22 days | form 531524 | MARKET 20.5% | 09:00 median 4.50 | Matchbook 4.30 | CHECK (skip line 4.27)
    comment: Fourth last time out, after a second two starts back and a win four starts back, Insuspense is in solid recent form and returns fresh after 22 days, having run over today's trip and going before.
    DATA: model 19.5% | style Held up (led 4% of runs) | runs in data 13 | last 3: 6 Oct Southwell Flat 6.1f Standard 5/10; 28 Oct Kempton (AW) Flat 6f Standard / Slow 2/11 fig 68; 26 Nov Chelmsford (AW) Flat 6f Standard 4/8 fig 63
    DATA for: Has won at this trip or further
- Starsong (hrs_25938808) | 7yo M | 121lb | OR 56 | draw 5 | jockey Harry Davies | trainer Michael Appleby (14d 6/29) | headgear p | last run 7 days | form 520412 | MARKET 16.0% | 09:00 median 5.50 | Matchbook 5.60
    comment: Starsong arrives in good heart, second last time out and a winner two starts back, and she has run over today's trip and going before, though only seven days since her last run leaves little time to recover.
    DATA: model 11.5% | style Prominent (led 5% of runs) | runs in data 12 | last 3: 2 Sep Bath Flat 5.7f Good 4/8; 26 Nov Chelmsford (AW) Flat 6f Standard 1/12 fig 68; 11 Dec Southwell (AW) Flat 5f Standard 2/12 fig 66
    DATA for: Recent figures 12 lb above its current mark (looks well handicapped); Trainer 21% wins (6/29), last 14 days; Last-run finishing speed +2.2% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions; Carries 7 lb less than average
    DATA against: Official rating 56, 7 lb below field average; Aged 7, older than most of this field
- Mayo County (hrs_38719548) | 5yo M | 127lb | OR 57 | draw 2 | jockey Ryan Sexton | trainer Julie Camacho (14d 2/10) | headgear - | last run 10 days | form 033881 | MARKET 15.8% | 09:00 median 5.50 | Matchbook 5.90
    comment: Mayo County won last time out just ten days ago and has run over today's trip and going, but two eighths before that show the inconsistency.
    DATA: model 6.4% | style Prominent (led 4% of runs) | runs in data 13 | last 3: 20 Oct Newcastle (AW) Flat 6f Standard 8/12 fig 53; 5 Nov Southwell (AW) Flat 7f Standard 8/10 fig 44; 8 Dec Southwell (AW) Flat 6f Standard 1/13 fig 60
    DATA for: Trainer 20% wins (2/10), last 14 days; Has won at this trip or further
    DATA against: Best recent form figure 60, 7 lb below field average; Official rating 57, 6 lb below field average
- Fair Y Isle (hrs_58316370) | 3yo F | 134lb | OR 69 | draw 7 | jockey Joe Leavy | trainer James Evans (14d 0/6) | headgear - | last run 18 days | form -12885 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 6.40
    DATA: model 9.9% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 8 May Ascot Flat 6f Good 8/19; 5 Nov Southwell (AW) Flat 6f Standard 8/9 fig 57; 30 Nov Wolverhampton (AW) Flat 6f Standard 5/10 fig 75
    DATA for: Best recent form figure 75, 8 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 69, 6 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Duskaura (hrs_52862740) | 3yo F | 134lb | OR 69 | draw 6 | jockey Charlie Tucker(7) | trainer Tony Carroll (14d 5/53) | headgear - | last run 16 days | form 186522 | MARKET 11.3% | 09:00 median 7.00 | Matchbook 8.80
    comment: Duskaura arrives fresh from a second last time out, and a second two starts back, after just 16 days off, and she has run over today's trip and on this going before. She carries 134 lb from draw 6, and her one reservation is a single win six starts back.
    DATA: model 8.9% | style Midfield (led 5% of runs) | runs in data 11 | last 3: 6 Oct Brighton Flat 5.3f Good To Firm 5/9; 21 Oct Kempton (AW) Flat 6f Standard / Slow 2/11 fig 68; 2 Dec Southwell (AW) Flat 5f Standard 2/8 fig 69
    DATA for: Official rating 69, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Storm Esme (hrs_52054758) | 3yo F | 135lb | OR 70 | draw 1 | jockey Sean Kirrane | trainer Tim Easterby (14d 0/8) | headgear p | last run 13 days | form 418217 | MARKET 7.2% | 09:00 median 12.00 | Matchbook 13.00
    DATA: model 15.6% | style Held up (led 3% of runs) | runs in data 11 | last 3: 30 Oct Newcastle (AW) Flat 6f Standard 2/9 fig 65; 23 Nov Newcastle (AW) Flat 6f Standard 1/10 fig 70; 5 Dec Newcastle (AW) Flat 6f Standard 7/9 fig 57
    DATA for: Official rating 70, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 7 lb more than average
- Up The Anti (hrs_39961782) | 4yo F | 122lb | OR 57 | draw 4 | jockey Myla Coppins(5) | trainer Tony Carroll (14d 5/53) | headgear - | last run 9 days | form P92228 | MARKET 5.8% | 09:00 median 15.00 | Matchbook 16.50
    comment: Up The Anti is yet to win in her last six, and an eighth last time out follows three seconds in a row before that, so she is hard to fancy.
    DATA: model 7.8% | style Held up (led 3% of runs) | runs in data 11 | last 3: 29 Oct Bath Flat 5.5f Soft 2/16 fig 64; 7 Nov Southwell (AW) Flat 6f Standard 2/11 fig 55; 9 Dec Kempton (AW) Flat 7f Standard / Slow 8/11 fig 48
    DATA for: Recent figures 7 lb above its current mark (looks well handicapped); Good recent finishing positions; Carries 6 lb less than average
    DATA against: Official rating 57, 6 lb below field average
- Opal Storm (hrs_35895818) | 6yo M | 128lb | OR 63 | draw 8 | jockey Faye McManoman | trainer Brian Rothwell (14d 0/1) | headgear tp | last run 10 days | form 718493 | MARKET 5.4% | 09:00 median 13.00 | Matchbook 22.00
    comment: Opal Storm was third last time out, but she was ninth and eighth either side of a fourth in the other recent runs, with a win five starts back her only success in her last six.
    DATA: model 10.8% | style Held up (led 5% of runs) | runs in data 18 | last 3: 17 Nov Southwell (AW) Flat 5f Standard 4/13 fig 63; 3 Dec Southwell (AW) Flat 5f Standard 9/12 fig 53; 8 Dec Southwell (AW) Flat 5f Standard 3/8 fig 64
- Sibyl Charm (hrs_31660713) | 6yo M | 124lb | OR 59 | draw 3 | jockey Luke Morris | trainer Tony Carroll (14d 5/53) | headgear - | last run 339 days | form 3738-2 | MARKET 3.0% | 09:00 median 21.00 | Matchbook 48.00
    comment: Winless in her last five and absent 339 days, Sibyl Charm is hard to fancy, though she was second last time out and has run over today's trip and going before.
    DATA: model 9.7% | style Leader (led 57% of runs) | runs in data 1 | last 3: 13 Jan Newcastle Flat 6f Standard 2/7
    DATA for: Pace: may get an uncontested lead
    DATA against: Returns from a 339-day break; Lightly raced: 1 run in our data, so the model has little to go on
