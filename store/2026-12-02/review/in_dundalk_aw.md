# Card review packet: Dundalk (AW), 2026-12-02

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
{"meeting": "dundalk_aw", "races": [
  {"race_id": "rac_...", "changes": [{"horse_id": "hrs_...", "horse": "Name", "chance_pct": 12.5, "reason": "..."}],
    "checks": [{"horse_id": "hrs_...", "horse": "Name", "verdict": "BET", "reason": "..."}]}
]}
Include every race (empty lists are fine). chance_pct is the new win chance in percent.


## 3:40 Dundalk (AW) | race_id rac_32306259739 | Irish Stallion Farms EBF Maiden
Flat |  | 0m5f0y | going Standard | AW | 13 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- New World Order (hrs_17390487310) | 2yo G | 133lb | OR - | draw 13 | jockey Patrick McGettigan(5) | trainer J. P. Murtagh (14d 3/9) | headgear t (1st time) | last run 42 days | form 04 | MARKET 22.5% | 09:00 median 3.25 | Matchbook 4.20 | CHECK (skip line 3.09)
    DATA: model 11.6% | style Held up (led 5% of runs) | runs in data 2 | last 3: 9 Aug Curragh Flat 6f Good To Firm 15/19; 21 Oct Navan (IRE) Flat 5f Yielding 4/10 fig 62
    DATA for: Best recent form figure 62, 12 lb above field average; Trainer 33% wins (3/9), last 14 days; First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Eagle Eclipse (hrs_17390802296) | 2yo C | 133lb | OR - | draw 8 | jockey Seamie Heffernan | trainer J A Stack (14d 0/1) | headgear - | last run 43 days | form 99 | MARKET 16.8% | 09:00 median 5.00 | Matchbook 5.00
    DATA: model 14.8% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 14 Aug Cork Flat 5f Good 9/16; 20 Oct Curragh (IRE) Flat 6f Yielding 9/13 fig 54
    DATA for: Best recent form figure 54, 4 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Sapphire Sun (hrs_17391290420) | 2yo F | 128lb | OR 72 | draw 6 | jockey Rory Mulligan(5) | trainer J. P. Murtagh (14d 3/9) | headgear - | last run 12 days | form 6048 | MARKET 13.4% | 09:00 median 5.00 | Matchbook 7.80
    DATA: model 16.4% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 13 Sep Curragh Flat 6.3f Yielding 12/15; 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 4/13 fig 46; 20 Nov Dundalk (AW) (IRE) Flat 5f Standard 8/9 fig 58
    DATA for: Best recent form figure 58, 8 lb above field average; Trainer 33% wins (3/9), last 14 days
    DATA against: Last-run finishing speed -2.6% vs that field (faded)
- Lira Na Realta (hrs_17396348970) | 2yo G | 133lb | OR - | draw 5 | jockey Colin Keane | trainer Daniel James Murphy (14d 1/6) | headgear - | last run - days | form - | MARKET 11.8% | 09:00 median 7.50 | Matchbook 7.00
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Kilcullen (hrs_17391308151) | 2yo G | 133lb | OR - | draw 4 | jockey R. P. Cleary | trainer Tracey Collins (14d 0/0) | headgear - | last run 76 days | form 03 | MARKET 8.9% | 09:00 median 8.50 | Matchbook 10.50
    DATA: model 3.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 23 Aug Naas Flat 5.9f Good 12/15; 17 Sep Naas Flat 5f Yielding 3/8
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Scrap The Lot (hrs_17393234572) | 2yo G | 133lb | OR - | draw 9 | jockey Gavin Ryan | trainer Mark Fahey (14d 0/3) | headgear - | last run 59 days | form 9 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 13.00
    DATA: model 5.4% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 4 Oct Curragh Flat 7f Soft 9/12
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- The Little Things (hrs_17396350013) | 2yo C | 133lb | OR - | draw 11 | jockey Julian Pietropaolo(5) | trainer Jack Foley (14d 0/0) | headgear - | last run - days | form - | MARKET 5.6% | 09:00 median 12.00 | Matchbook 18.50
    DATA: model 5.6% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Sonny Hayes (hrs_17392272926) | 2yo C | 133lb | OR 60 | draw 2 | jockey W. M. Lordan | trainer Robson De Aguiar (14d 2/11) | headgear - | last run 19 days | form 400 | MARKET 5.1% | 09:00 median 17.00 | Matchbook 17.00
    DATA: model 14.6% | style Prominent (led 38% of runs) | runs in data 3 | last 3: 29 Sep Cork Flat 5f Soft 4/12; 20 Oct Curragh (IRE) Flat 6f Yielding 11/13 fig 42; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 10/11 fig 46
- Rosay Queen (hrs_17392457537) | 2yo F | 128lb | OR - | draw 1 | jockey J M Sheridan | trainer Diego Dias (14d 0/1) | headgear t (1st time) | last run - days | form - | MARKET 3.4% | 09:00 median 19.00 | Matchbook 38.00
    DATA: model 5.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Cafe Oh Lait (hrs_17393025972) | 2yo F | 128lb | OR - | draw 12 | jockey Killian Leonard | trainer Kevin Thomas Coleman (14d 1/4) | headgear - | last run 19 days | form 79 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 46.00
    DATA: model 7.2% | style Unknown | runs in data 2 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 6f Standard 7/13 fig 37; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 9/11 fig 43
    DATA against: Best recent form figure 43, 7 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- James Anthony (hrs_17394341195) | 2yo C | 133lb | OR - | draw 3 | jockey Adam Browne-Souza(7) | trainer Donal Commins (14d 0/0) | headgear - | last run 28 days | form 08 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 80.00
    DATA: model 3.3% | style Unknown | runs in data 2 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 8f Standard 14/14 fig 46; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 8/11 fig 54
    DATA for: Best recent form figure 54, 4 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Yacht Club (hrs_17393027015) | 2yo F | 128lb | OR - | draw 7 | jockey Nathan Crosse | trainer Daniel McLoughlin (14d 1/8) | headgear - | last run 33 days | form 0 | MARKET 1.2% | 09:00 median 51.00 | Matchbook 110.00
    DATA: model 4.7% | style Unknown | runs in data 1 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 13/13 fig 31
    DATA against: Best recent form figure 31, 19 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Nando The Great (hrs_7000000567) | 2yo G | 133lb | OR - | draw 10 | jockey Leigh Roche | trainer Paul W Flynn (14d 0/5) | headgear - | last run 110 days | form 00 | MARKET 0.9% | 09:00 median 176.00 | Matchbook 140.00
    DATA: model 1.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 9 Aug Curragh Flat 6f Good To Firm 19/19; 14 Aug Cork Flat 5f Good 11/16
    DATA against: Returns from a 110-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace

## 4:10 Dundalk (AW) | race_id rac_32306261676 | Irishinjuredjockeys.com Claiming Race
Flat |  | 0m7f0y | going Standard | AW | 15 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Time Bender, Sayonara). A fair, even gallop is most likely.
- Go Athletico (hrs_21666736) | 8yo G | 137lb | OR 80 | draw 7 | jockey Camillus Byrne(10) | trainer Adrian McGuinness (14d 1/20) | headgear tp | last run 5 days | form 049821 | MARKET 25.6% | 09:00 median 2.63 | Matchbook 2.64
    comment: The main risk is a stable struggling at one winner from twenty in the last fortnight.
    DATA: model 19.0% | style Midfield (led 5% of runs) | runs in data 17 | last 3: 20 Oct Curragh (IRE) Flat 6f Yielding 8/17 fig 73; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 2/8 fig 66; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 1/13 fig 85
    DATA for: Best recent form figure 85, 23 lb above field average; Official rating 80, 11 lb above field average; Good recent finishing positions
- Daler (hrs_42296870) | 4yo G | 142lb | OR 81 | draw 15 | jockey James Ryan | trainer G. M. Lyons (14d 0/3) | headgear tp | last run 26 days | form 353327 | MARKET 12.0% | 09:00 median 5.50 | Matchbook 4.40
    comment: The risk is a seventh last time out, and he is yet to win in that spell, with 142 lb to carry from stall 15.
    DATA: model 14.5% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 9 Oct Dundalk Flat 8f Standard 3/13; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 2/14 fig 86; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/8 fig 69
    DATA for: Best recent form figure 86, 24 lb above field average; Official rating 81, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -2.1% vs that field (faded)
- Alissam (hrs_58596475) | 3yo G | 135lb | OR 76 | draw 8 | jockey Jack Kearney | trainer Stephen Thorne (14d 0/4) | headgear t | last run 12 days | form 33-578 | MARKET 9.8% | 09:00 median 7.50 | Matchbook 4.30
    comment: Alissam is winless in his last five and has slipped from a third four starts back to an eighth last time out, though he's fresh enough after 12 days and has run over today's trip and going.
    DATA: model 8.8% | style Prominent (led 5% of runs) | runs in data 3 | last 3: 9 Oct Dundalk Flat 8f Standard 5/13; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 7/14 fig 79; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 8/12 fig 72
    DATA for: Best recent form figure 79, 17 lb above field average; Official rating 76, 7 lb above field average
- Shoot To Kill (hrs_19208000) | 9yo G | 134lb | OR 70 | draw 14 | jockey Erin Dunseath(10) | trainer Noel C. Kelly (14d 0/3) | headgear - | last run 21 days | form 836921 | MARKET 9.3% | 09:00 median 7.00 | Matchbook 7.20
    DATA: model 6.4% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 21 Aug Hamilton Flat 6f Good To Soft 9/11; 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 74; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/8 fig 65
    DATA for: Best recent form figure 74, 12 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 9, older than most of this field
- Apache Outlaw (hrs_30123702) | 6yo G | 142lb | OR 81 | draw 3 | jockey Julian Pietropaolo(5) | trainer Denis Gerard Hogan (14d 1/15) | headgear tv | last run 12 days | form 969510 | MARKET 6.9% | 09:00 median 11.00 | Matchbook 3.90
    DATA: model 15.4% | style Midfield (led 4% of runs) | runs in data 18 | last 3: 20 Oct Curragh (IRE) Flat 6f Yielding 5/17 fig 67; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 1/8 fig 77; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/12 fig 72
    DATA for: Best recent form figure 77, 15 lb above field average; Official rating 81, 12 lb above field average
- Mehman (hrs_24287914) | 7yo G | 142lb | OR 77 | draw 2 | jockey Conor Cusack(7) | trainer P J F Murphy (14d 0/2) | headgear b | last run 33 days | form 573518 | MARKET 5.8% | 09:00 median 15.00 | Matchbook 5.20
    comment: Mehman won two starts back but was beaten into eighth last time out, and he has been mixed in his other recent runs, with a third four starts back his best other effort.
    DATA: model 9.5% | style Midfield (led 5% of runs) | runs in data 17 | last 3: 9 Oct Dundalk Flat 7f Standard 5/14; 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 79; 30 Oct Dundalk (AW) (IRE) Flat 6f Standard 8/8 fig 61
    DATA for: Best recent form figure 79, 17 lb above field average; Official rating 77, 8 lb above field average; Has won at this trip or further
- Wiltshire (hrs_30540783) | 6yo G | 142lb | OR 94 | draw 11 | jockey Nicola Burns(5) | trainer Denis Gerard Hogan (14d 1/15) | headgear - | last run 53 days | form 100000 | MARKET 5.4% | 09:00 median 15.00 | Matchbook 3.70
    DATA: model 4.1% | style Held up (led 5% of runs) | runs in data 9 | last 3: 19 Sep Ayr Flat 6f Heavy 24/24; 2 Oct Ascot Flat 6f Good To Firm 15/18; 10 Oct York Flat 6f Good To Soft 21/21
    DATA for: Official rating 94, 25 lb above field average
    DATA against: Last-run finishing speed -4.6% vs that field (faded); Poor recent finishing positions
- Jolly Jack Tar (hrs_39604719) | 5yo G | 142lb | OR 90 | draw 13 | jockey Leigh Roche | trainer Denis Gerard Hogan (14d 1/15) | headgear - | last run 89 days | form 3/10-0 | MARKET 5.2% | 09:00 median 17.00 | Matchbook 1.10
    comment: The risk is two unplaced runs since and an 89-day absence, which may leave him short of peak fitness.
    DATA: model 8.5% | style Unknown | runs in data 1 | last 3: 4 Sep Ascot Flat 8f Good 13/13
    DATA for: Official rating 90, 21 lb above field average
    DATA against: Last-run finishing speed -5.3% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Time Bender (hrs_54842592) | 3yo G | 141lb | OR 76 | draw 12 | jockey Robert Whearty | trainer William Durkan (14d 0/2) | headgear p (1st time) | last run 33 days | form 66-580 | MARKET 4.8% | 09:00 median 19.00 | Matchbook 1.10
    comment: Time Bender is yet to win in his last five starts, finishing sixth, sixth, fifth, eighth and then unplaced last time out, though he has run over today's trip and going and returns after 33 days.
    DATA: model 5.5% | style Leader (led 38% of runs) | runs in data 3 | last 3: 9 Jul Leopardstown Flat 7.2f Good 5/10; 29 Jul Galway Flat 8.6f Good 8/11; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 10/14 fig 70
    DATA for: Best recent form figure 70, 8 lb above field average; Official rating 76, 7 lb above field average; First-time headgear
- Ocean Echo (hrs_63875329) | 3yo G | 127lb | OR 56 | draw 10 | jockey Nina Doherty(10) | trainer Mark Fahey (14d 0/3) | headgear tp | last run 21 days | form 860054 | MARKET 3.5% | 09:00 median 19.00 | Matchbook 19.50
    comment: Ocean Echo comes into this off a fourth last time out and a fifth two starts back, a bit of improvement for a gelding yet to win in his last six, and he has run over today's trip and going before.
    DATA: model 2.1% | style Held up (led 5% of runs) | runs in data 11 | last 3: 5 Oct Killarney Flat 8.1f Soft 10/10; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 56; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/8 fig 57
    DATA against: Best recent form figure 57, 5 lb below field average; Official rating 56, 13 lb below field average
- Notforalongtime (hrs_18518927) | 9yo G | 127lb | OR 51 | draw 5 | jockey Robbie Colgan | trainer Laura Hourigan (14d 0/0) | headgear b | last run 14 days | form 858000 | MARKET 3.1% | 09:00 median 51.00 | Matchbook 1.10
    comment: Notforalongtime is winless in his last six, unplaced in his last three and no better than a fifth five starts back, so he is hard to fancy at 127 lb from stall five.
    DATA: model 0.5% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 16 Jul Leopardstown Flat 7.2f Good 12/14; 9 Sep Cork Flat 7f Good 19/22; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 14/14 fig 15
    DATA against: Best recent form figure 15, 47 lb below field average; Official rating 51, 18 lb below field average; Poor recent finishing positions; Aged 9, older than most of this field
- Sayonara (hrs_59246964) | 3yo G | 127lb | OR 45 | draw 1 | jockey Jimmy Dalton(7) | trainer A. Slattery (14d 0/12) | headgear t | last run 7 days | form 300078 | MARKET 2.4% | 09:00 median 41.00 | Matchbook 1.10
    comment: Sayonara is winless in his last six, with an eighth last time out and a seventh two starts back, so he is hard to fancy, and he is back quickly after seven days. On the plus side, he has run over today's trip and going, and a third six starts back shows he has some ability off an official mark of 45.
    DATA: model 1.5% | style Leader (led 57% of runs) | runs in data 13 | last 3: 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 14/14 fig 36; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 7/14 fig 46; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 8/14 fig 42
    DATA against: Best recent form figure 46, 16 lb below field average; Official rating 45, 24 lb below field average; Trainer 0 wins from 12 runs, last 14 days; Poor recent finishing positions
- Zabriskie Point (hrs_35625681) | 5yo G | 125lb | OR 47 | draw 9 | jockey R. P. Cleary | trainer Adrian McGuinness (14d 1/20) | headgear tv | last run 12 days | form 535875 | MARKET 2.3% | 09:00 median 51.00 | Matchbook 1.10
    comment: Zabriskie Point is winless in his last six, finishing fifth last time out and no better than a third five starts back, while a yard going 1/20 lately offers little encouragement. On the plus side, he has run over today's trip and going, and he's back quickly after 12 days off.
    DATA: model 1.5% | style Prominent (led 3% of runs) | runs in data 17 | last 3: 29 Oct Southwell (AW) Flat 7f Standard 8/13 fig 47; 31 Oct Southwell (AW) Flat 8f Standard 7/14 fig 48; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/14 fig 49
    DATA against: Best recent form figure 49, 13 lb below field average; Official rating 47, 22 lb below field average
- Hasiyna (hrs_31188213) | 6yo M | 125lb | OR 36 | draw 6 | jockey  | trainer John McConnell (14d 0/15) | headgear - | last run 5 days | form 979009 | MARKET 1.9% | 09:00 median 67.00 | Matchbook 1.10
    comment: Hasiyna is hard to fancy, having finished ninth last time out and without a win in her last six starts, with a seventh five starts back her best recent effort.
    DATA: model 0.4% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 2 Oct Dundalk Flat 5f Standard 12/12; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 13/14 fig 31; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 9/11 fig 23
    DATA against: Best recent form figure 31, 31 lb below field average; Official rating 36, 33 lb below field average; Trainer 0 wins from 15 runs, last 14 days; Poor recent finishing positions
- Callhimasulike (hrs_17396351056) | 3yo G | 125lb | OR - | draw 4 | jockey Orla Tynan(7) | trainer Jack Foley (14d 0/0) | headgear - | last run - days | form - | MARKET 1.9% | 09:00 median 41.00 | Matchbook 38.00
    comment: Callhimasulike is an unexposed gelding with no recorded form to go on, so he's open to improvement on debut. He carries 125 lb from stall four, and there's little to go on beyond that.
    DATA: model 2.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on

## 4:40 Dundalk (AW) | race_id rac_32306263613 | Irish Stallion Farms EBF Median Auction Race
Flat |  | 0m7f0y | going Standard | AW | 5 runners | rating band - | age 2yo
DATA pace: Even - Two likely leaders (Edward Thatch, Supreme Lord). A fair, even gallop is most likely.
- Avalon Queen (hrs_65225258) | 2yo F | 127lb | OR 86 | draw 4 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 3/31) | headgear - | last run 125 days | form 431 | MARKET 28.1% | 09:00 median 3.25 | Matchbook 3.15 | CHECK (skip line 3.09)
    comment: She has run over today's trip, but 127 lb from an official 86 looks a lot to carry.
    DATA: model 19.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 1 Jun Newbury Flat 6.5f Good To Firm 4/12; 2 Jul Newbury Flat 6f Good To Firm 3/13; 30 Jul Goodwood Flat 7f Good To Firm 1/13
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Returns from a 125-day break
- The Pipeman (hrs_65869594) | 2yo G | 132lb | OR 95 | draw 1 | jockey W. M. Lordan | trainer Miss Natalia Lupini (14d 1/9) | headgear - | last run 54 days | form 2751 | MARKET 25.9% | 09:00 median 3.50 | Matchbook 3.55
    comment: Won last time out and a second four starts back give The Pipeman a solid recent profile, and he has run over today's trip and going before. The risk is a 54-day absence, while he carries 132 lb from draw 1.
    DATA: model 34.1% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 16 Aug Curragh Flat 6f Good 7/18; 18 Sep Dundalk Flat 6f Standard 5/12; 9 Oct Dundalk Flat 7f Standard 1/14
    DATA for: Official rating 95, 6 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly); Has won at this trip or further
- Edward Thatch (hrs_62168071) | 2yo C | 138lb | OR - | draw 6 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 2/11) | headgear - | last run 213 days | form 31 | MARKET 19.2% | 09:00 median 4.33 | Matchbook 5.10
    comment: The main risk is a 213-day absence, so fitness is the question.
    DATA: model 19.0% | style Leader (led 72% of runs) | runs in data 2 | last 3: 3 Apr Curragh Flat 5f Soft To Heavy 3/8; 3 May Cork Flat 5f Soft To Heavy 1/10
    DATA for: Good recent finishing positions
    DATA against: Returns from a 213-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Barrow Boy (hrs_64073135) | 2yo C | 134lb | OR - | draw 3 | jockey Robert Whearty | trainer Gavin Cromwell (14d 3/47) | headgear - | last run 200 days | form 21 | MARKET 16.4% | 09:00 median 5.50 | Matchbook 5.70
    DATA: model 16.9% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 25 Apr Navan Flat 5.8f Good To Yielding 2/8; 16 May Navan Flat 5.8f Yielding 1/10
    DATA for: Last-run finishing speed +5.0% vs that field (finished strongly); Good recent finishing positions
    DATA against: Returns from a 200-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Supreme Lord (hrs_62168253) | 2yo G | 138lb | OR 85 | draw 5 | jockey Colin Keane | trainer Robson De Aguiar (14d 2/11) | headgear - | last run 19 days | form 551744 | MARKET 10.4% | 09:00 median 8.00 | Matchbook 9.40
    comment: Fresh enough after 19 days, his main risk is carrying 138 lb from an official mark of 85.
    DATA: model 10.3% | style Leader (led 54% of runs) | runs in data 7 | last 3: 5 Sep Navan Flat 5.8f Good 7/10; 18 Sep Dundalk Flat 5f Standard 4/5; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 4/11 fig 67

## 5:10 Dundalk (AW) | race_id rac_32306265550 | Saddle Cocktail Bar At Dundalk Stadium Handicap
Flat |  | 0m7f0y | going Standard | AW | 17 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Go Out (hrs_50282106) | 4yo G | 139lb | OR 68 | draw 7 | jockey Colin Keane | trainer Daniel James Murphy (14d 1/6) | headgear tb | last run 14 days | form 002132 | MARKET 20.2% | 09:00 median 3.50 | Matchbook 4.10 | CHECK (skip line 3.32)
    comment: Go Out arrives in fine heart, second last time out and third the run before, with a winner three starts back, and he has run over today's trip and going before after just 14 days off.
    DATA: model 10.8% | style Held up (led 8% of runs) | runs in data 18 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 1/14 fig 69; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 68; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 2/13 fig 69
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Jazzit (hrs_47868625) | 4yo G | 137lb | OR 66 | draw 1 | jockey James Ryan | trainer T G McCourt (14d 1/5) | headgear - | last run 14 days | form 204121 | MARKET 13.3% | 09:00 median 5.00 | Matchbook 6.80
    comment: Jazzit arrives in cracking form, a winner last time out, a second two starts back, and a winner three starts back, and he has run over today's trip and going.
    DATA: model 14.8% | style Held up (led 8% of runs) | runs in data 14 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 56; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 60; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 64
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Lahore Da King (hrs_53181415) | 4yo G | 135lb | OR 64 | draw 4 | jockey Rory Mulligan(5) | trainer Anthony Mullins (14d 0/2) | headgear t | last run 54 days | form 070058 | MARKET 10.5% | 09:00 median 6.50 | Matchbook 8.00
    comment: Lahore Da King is yet to win in his last six, with an eighth last time out and a fifth two starts back, and he returns after 54 days off.
    DATA: model 4.3% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 3 Jul Bellewstown Flat 7.9f Good 11/15; 1 Sep Gowran Park Flat 8f Yielding 5/15; 9 Oct Dundalk Flat 7f Standard 8/14
    DATA for: Has won at this trip or further
- Coasting (hrs_63551180) | 3yo G | 139lb | OR 68 | draw 9 | jockey Robbie Colgan | trainer David Marnane (14d 0/6) | headgear - | last run 35 days | form 459028 | MARKET 8.1% | 09:00 median 10.50 | Matchbook 9.00
    DATA: model 8.2% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 9 Sep Cork Flat 8f Good 13/18; 9 Oct Dundalk Flat 7f Standard 2/14; 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 8/12 fig 60
    DATA against: Best recent form figure 60, 6 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights)
- Moyassr (hrs_36738751) | 5yo G | 140lb | OR 69 | draw 8 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 1/20) | headgear t | last run 14 days | form 226084 | MARKET 7.0% | 09:00 median 9.50 | Matchbook 13.50
    comment: Moyassr was fourth last time out and has run over today's trip and going, though he is winless in his last six and was an eighth two starts back. Fit after 14 days off, he carries 140 lb from stall eight, and a yard cold at one from 20 holds him back.
    DATA: model 5.8% | style Prominent (led 38% of runs) | runs in data 19 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 10/12 fig 62; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 8/14 fig 64; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/13 fig 69
    DATA for: Has won at this trip or further
- Cash Me (hrs_47282312) | 4yo F | 133lb | OR 62 | draw 13 | jockey J M Sheridan | trainer A Oliver (14d 0/1) | headgear - | last run 14 days | form 69-303 | MARKET 6.2% | 09:00 median 11.00 | Matchbook 14.50
    comment: Cash Me is winless in her last five, though she was third last time out and a third three starts back, so she is not without a little credit. Fourteen days since that run is fine, and she has run over today's trip and going, but 133 lb from draw 13 makes her hard to fancy.
    DATA: model 6.8% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 29 Oct Punchestown (IRE) Flat 8f Yielding 3/14 fig 67; 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 22/25 fig 31; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 3/13 fig 63
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Good recent finishing positions
- Alfred Tennyson (hrs_40918633) | 4yo G | 144lb | OR 73 | draw 6 | jockey  | trainer Denis Gerard Hogan (14d 1/15) | headgear tb | last run 83 days | form 031582 | MARKET 5.1% | 09:00 median 13.00 | Matchbook 20.00
    DATA: model 6.8% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 12 Aug Gowran Park Flat 7f Good To Firm 5/7; 27 Aug Navan Flat 5.8f Good 8/9; 10 Sep Laytown Flat 7f Standard 2/10
    DATA for: Official rating 73, 8 lb above field average; Last-run finishing speed +3.0% vs that field (finished strongly); Has won at this trip or further
    DATA against: Carries 8 lb more than average
- Real Force (hrs_18323571) | 9yo G | 138lb | OR 67 | draw 2 | jockey Danny O'Leary(10) | trainer G. O'Leary (14d 0/5) | headgear - | last run 14 days | form 400607 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 18.50
    DATA: model 5.1% | style Held up (led 3% of runs) | runs in data 6 | last 3: 20 Oct Curragh (IRE) Flat 6f Yielding 6/17 fig 76; 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 10/25 fig 72; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/13 fig 66
    DATA for: Best recent form figure 76, 10 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped)
    DATA against: Poor recent finishing positions; Aged 9, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Phoenix Pairc (hrs_52962805) | 4yo F | 132lb | OR 61 | draw 16 | jockey Leigh Roche | trainer W. McCreery (14d 0/4) | headgear t | last run 14 days | form 071635 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 19.00
    comment: Phoenix Pairc was fifth last time out, a third two starts back, and a winner four starts back, and she's fresh enough after 14 days, having run over today's trip and going before.
    DATA: model 6.7% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 21 Sep Fairyhouse Flat 7f Good 6/18; 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 65; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/13 fig 60
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Tai Tam Bay (hrs_35881118) | 5yo M | 134lb | OR 63 | draw 14 | jockey Jessica O'Gorman(7) | trainer Eddie & Patrick Harty (14d 0/2) | headgear b | last run 34 days | form 259071 | MARKET 3.5% | 09:00 median 17.00 | Matchbook 29.00
    DATA: model 6.0% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 4 May Curragh Flat 6f Good 16/20; 15 Oct Curragh (IRE) Flat 7f Soft 7/20 fig 57; 29 Oct Punchestown (IRE) Flat 7f Yielding 1/12 fig 66
    DATA for: Has won at this trip or further
- Brewing (hrs_32597908) | 7yo G | 138lb | OR 67 | draw 3 | jockey W. M. Lordan | trainer Kevin Thomas Coleman (14d 1/4) | headgear p | last run 7 days | form 094000 | MARKET 3.5% | 09:00 median 19.00 | Matchbook 27.00
    comment: The risk is a worrying run of unplaced efforts, with a fourth four starts back his best finish in recent outings.
    DATA: model 3.9% | style Held up (led 8% of runs) | runs in data 10 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 12/12 fig 56; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 10/10 fig 57; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 14/14 fig 46
    DATA against: Best recent form figure 57, 9 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Albion Power (hrs_39259878) | 5yo G | 133lb | OR 62 | draw 5 | jockey R. P. Cleary | trainer Keith Henry Clarke (14d 0/1) | headgear - | last run 54 days | form -84900 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 30.00
    comment: Winless in his last five, Albion Power has finished unplaced twice most recently after a fourth four starts back, and returns from 54 days off carrying 133 lb from stall five.
    DATA: model 2.6% | style Midfield (led 23% of runs) | runs in data 5 | last 3: 24 May Curragh Flat 8f Good 9/19; 26 Jun Curragh Flat 8f Good 19/20; 9 Oct Dundalk Flat 7f Standard 10/14
    DATA against: Poor recent finishing positions
- Darkdeserthighway (hrs_23208948) | 8yo M | 138lb | OR 67 | draw 10 | jockey Seamie Heffernan | trainer M. D. O'Callaghan (14d 0/0) | headgear b | last run 21 days | form 247005 | MARKET 2.8% | 09:00 median 23.00 | Matchbook 38.00
    comment: The risk is a winless run in her last six starts, with a second six starts back her best finish.
    DATA: model 3.3% | style Held up (led 5% of runs) | runs in data 11 | last 3: 15 Sep Punchestown Flat 9.1f Good 10/14; 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 11/11 fig 56; 11 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/14 fig 69
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Thaloria (hrs_52995131) | 4yo F | 134lb | OR 63 | draw 15 | jockey Kian McNally(10) | trainer Miss Natalia Lupini (14d 1/9) | headgear - | last run 5 days | form 004660 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 46.00
    comment: Thaloria is winless in her last six, with an unplaced run last time out and a pair of sixths before that, and she's back after just five days.
    DATA: model 5.6% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 9 Oct Dundalk Flat 7f Standard 6/14; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 59; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 13/13 fig 37
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 59, 7 lb below field average; Poor recent finishing positions
- Zheleznaya Dama (hrs_53602269) | 3yo F | 132lb | OR 61 | draw 12 | jockey  | trainer Brendan W Duke (14d 0/0) | headgear - | last run 65 days | form P52100 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 44.00
    DATA: model 4.4% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 3 Aug Naas Flat 7f Good 1/16; 20 Aug Leopardstown Flat 7f Good To Yielding 12/14; 28 Sep Down Royal Flat 7.1f Good To Yielding 11/14
    DATA for: Has won at this trip or further
    DATA against: Last-run finishing speed -2.9% vs that field (faded)
- True Statesman (hrs_29227289) | 6yo G | 126lb | OR 55 | draw 17 | jockey  | trainer Michael Mulvany (14d 1/5) | headgear - | last run 853 days | form 67080/ | MARKET 1.8% | 09:00 median 41.00 | Matchbook 60.00
    comment: True Statesman is winless in his last five, with an eighth two starts back and a sixth five starts back, and he returns after 853 days off.
    DATA: model 3.3% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 20% wins (1/5), last 14 days; Carries 10 lb less than average
    DATA against: Official rating 55, 10 lb below field average; Returns from a 853-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Ransom (hrs_21676816) | 9yo G | 132lb | OR 61 | draw 11 | jockey Luke McAteer | trainer P Sweeney (14d 0/3) | headgear t | last run 264 days | form 000-90 | MARKET 1.3% | 09:00 median 34.00 | Matchbook 140.00
    DATA: model 1.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 20 Feb Dundalk Flat 7f Standard 9/14; 13 Mar Dundalk Flat 8f Standard 14/14
    DATA against: Last-run finishing speed -15.7% vs that field (faded); Returns from a 264-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Aged 9, older than most of this field; Pace: steady gallop likely, hard to come from off the pace

## 5:40 Dundalk (AW) | race_id rac_32306267487 | Now Racing Every Wednesday At Dundalk Handicap
Flat |  | 0m6f0y | going Standard | AW | 17 runners | rating band 0-60 | age 3yo+
DATA pace: Lone leader - Caislean Ni Cuan is the only habitual front-runner and may be allowed an easy lead.
- The Cosy Corner (hrs_55700785) | 3yo F | 134lb | OR 45 | draw 2 | jockey Adam Grant(7) | trainer Patrick Magee (14d 1/3) | headgear p | last run 5 days | form 004361 | MARKET 14.2% | 09:00 median 5.00 | Matchbook 5.70 | CHECK (skip line 4.75)
    DATA: model 8.7% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 3/14 fig 45; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/14 fig 44; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 1/11 fig 53
    DATA for: Recent figures 8 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Official rating 45, 7 lb below field average
- One Cool Bear (hrs_53960053) | 3yo G | 142lb | OR 60 | draw 17 | jockey Camillus Byrne(10) | trainer Adrian McGuinness (14d 1/20) | headgear p | last run 5 days | form 732382 | MARKET 10.9% | 09:00 median 5.50 | Matchbook 8.80
    comment: One Cool Bear was second last time out and has been in the frame in four of his last six, yet he's winless in that spell and the yard is cold at 1/20. He has run over today's trip and going, and returns after just five days from stall 17.
    DATA: model 13.6% | style Prominent (led 5% of runs) | runs in data 16 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 5f Standard 3/13 fig 63; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 8/14 fig 53; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 2/11 fig 63
    DATA for: Best recent form figure 63, 9 lb above field average; Official rating 60, 8 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Inishmot Prince (hrs_27166538) | 8yo G | 134lb | OR 52 | draw 9 | jockey James Ryan | trainer T G McCourt (14d 1/5) | headgear p | last run 12 days | form 587003 | MARKET 10.3% | 09:00 median 7.00 | Matchbook 7.80
    comment: Inishmot Prince bounced back with a third last time out just 12 days ago, and he has run over today's trip and going, but he is winless in his last six and was unplaced in the two runs before that.
    DATA: model 4.1% | style Held up (led 5% of runs) | runs in data 9 | last 3: 2 Oct Dundalk Flat 5f Standard 10/12; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 11/14 fig 46; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/14 fig 58
    DATA for: Best recent form figure 58, 4 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
- Treasured Royal (hrs_55882253) | 3yo F | 134lb | OR 52 | draw 1 | jockey Robert Whearty | trainer Gavin Cromwell (14d 3/47) | headgear t | last run 12 days | form 000552 | MARKET 9.3% | 09:00 median 8.10 | Matchbook 8.40
    comment: Treasured Royal arrives fresh from a second last time out, just 12 days ago, and has run over today's trip and on this going, but she is winless in her last six and was a fifth two starts back, so the 134 lb from stall one is a task.
    DATA: model 7.3% | style Midfield (led 5% of runs) | runs in data 14 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 5/14 fig 52; 11 Nov Dundalk (AW) (IRE) Flat 5f Standard 5/13 fig 54; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 2/14 fig 59
    DATA for: Best recent form figure 59, 5 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped)
- Phil's Dream (hrs_30208178) | 6yo G | 132lb | OR 50 | draw 16 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 1/20) | headgear tp | last run 5 days | form 805803 | MARKET 9.2% | 09:00 median 6.00 | Matchbook 11.50
    comment: Phil's Dream was third last time out, but he is yet to win in his last six starts and was eighth or worse in three of the others, so he is hard to fancy with a yard struggling at 1/20. Quick back-out after five days and previous experience over today's trip and going are small positives, and he runs from draw 16 off 132 lb.
    DATA: model 3.7% | style Held up (led 4% of runs) | runs in data 9 | last 3: 2 Oct Dundalk Flat 5f Standard 8/12; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 10/14 fig 42; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 3/11 fig 49
    DATA against: Best recent form figure 49, 5 lb below field average
- Chester Nimitz (hrs_43859977) | 4yo G | 141lb | OR 59 | draw 8 | jockey Danny O'Leary(10) | trainer G. O'Leary (14d 0/5) | headgear b | last run 14 days | form 909094 | MARKET 9.0% | 09:00 median 8.00 | Matchbook 8.80
    comment: Winless in his last six, he does carry 141 lb from stall eight.
    DATA: model 9.5% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 22 Aug Curragh Flat 6f Good 23/27; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 9/14 fig 53; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 65
    DATA for: Best recent form figure 65, 11 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 59, 7 lb above field average
    DATA against: Carries 6 lb more than average
- This Guy (hrs_51897622) | 3yo G | 139lb | OR 57 | draw 10 | jockey Joseph Harnett(7) | trainer Mark Fahey (14d 0/3) | headgear tp | last run 166 days | form 567846 | MARKET 6.3% | 09:00 median 11.00 | Matchbook 14.00
    comment: The risk is a 166-day absence after six straight finishes outside the places, the latest a sixth.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 4 May Curragh Flat 6f Good 8/20; 29 May Down Royal Flat 5f Good 4/10; 19 Jun Down Royal Flat 5f Soft 6/7
    DATA against: Returns from a 166-day break
- Sovereign Banter (hrs_42226079) | 4yo G | 132lb | OR 50 | draw 4 | jockey  | trainer A. Slattery (14d 0/12) | headgear tb | last run 12 days | form 200024 | MARKET 5.5% | 09:00 median 12.00 | Matchbook 16.50
    comment: Fourth last time out and a second two starts back suggest Sovereign Banter is in decent shape, and he's fresh from a 12-day break with experience of today's trip and going.
    DATA: model 7.1% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 24 Jul Cork Flat 6f Good To Firm 11/19; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 2/14 fig 50; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 4/14 fig 54
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Trainer 0 wins from 12 runs, last 14 days
- Hero Of The Hour (hrs_16763194) | 9yo G | 132lb | OR 50 | draw 13 | jockey J M Sheridan | trainer William Delahunty (14d 0/0) | headgear v | last run 130 days | form 354001 | MARKET 4.5% | 09:00 median 15.00 | Matchbook 20.00
    comment: Won last time out, but that came after two unplaced runs, and he returns after 130 days off, so fitness is a question.
    DATA: model 5.7% | style Prominent (led 23% of runs) | runs in data 8 | last 3: 24 Jun Naas Flat 5f Good 12/21; 1 Jul Fairyhouse Flat 6f Good 10/17; 25 Jul Gowran Park Flat 7f Good 1/14
    DATA for: Has won at this trip or further
    DATA against: Returns from a 130-day break; Aged 9, older than most of this field
- Platino Bianco (hrs_35499513) | 5yo M | 134lb | OR 52 | draw 3 | jockey R. P. Cleary | trainer Conor David Maxwell (14d 0/2) | headgear tv | last run 63 days | form 556017 | MARKET 4.1% | 09:00 median 17.00 | Matchbook 21.00
    comment: Platino Bianco was a seventh last time out 63 days ago, and her win came two starts back amid a run of modest finishes, so she is hard to fancy.
    DATA: model 6.6% | style Prominent (led 4% of runs) | runs in data 16 | last 3: 22 Aug Curragh Flat 6f Good 12/27; 22 Sep Listowel Flat 7.1f Yielding 1/15; 30 Sep Bellewstown Flat 7.9f Soft To Heavy 7/14
    DATA for: Has won at this trip or further
- Perfect Base (hrs_45255931) | 4yo F | 140lb | OR 58 | draw 14 | jockey W. M. Lordan | trainer Miss Natalia Lupini (14d 1/9) | headgear b | last run 40 days | form D-0908 | MARKET 4.0% | 09:00 median 17.00 | Matchbook 22.00
    comment: The main risk is form figures of eighth, ninth and unplaced runs, plus 140 lb from stall 14 after 40 days off.
    DATA: model 5.2% | style Held up (led 5% of runs) | runs in data 4 | last 3: 1 Sep Gowran Park Flat 7f Yielding 9/14; 21 Sep Fairyhouse Flat 6f Good 13/17; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 8/14 fig 55
    DATA for: Official rating 58, 6 lb above field average
    DATA against: Poor recent finishing positions; Carries 5 lb more than average
- Whatswrongnow (hrs_39259913) | 5yo G | 124lb | OR 42 | draw 5 | jockey  | trainer Batt Burke (14d 0/0) | headgear - | last run 33 days | form 239000 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 29.00
    comment: Whatswrongnow has been unplaced in his last three outings and is yet to win in his last six starts, though a third five starts back and a second six starts back show he has been closer.
    DATA: model 2.6% | style Prominent (led 4% of runs) | runs in data 18 | last 3: 30 Sep Bellewstown Flat 7.9f Soft To Heavy 12/14; 21 Oct Navan (IRE) Flat 6f Yielding 11/21 fig 42; 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 11/14 fig 35
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 42, 12 lb below field average; Official rating 42, 10 lb below field average; Poor recent finishing positions
- Aughlish (hrs_62101641) | 3yo F | 134lb | OR 52 | draw 12 | jockey Colin Keane | trainer Ms Claire O'Connell (14d 1/9) | headgear - | last run 28 days | form 770006 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 42.00
    comment: Aughlish is winless in her last six, with a sixth last time out her best finish in that spell, though she has run over today's trip and on this going and comes back after 28 days.
    DATA: model 2.1% | style Held up (led 5% of runs) | runs in data 10 | last 3: 15 Oct Curragh (IRE) Flat 5f Soft 10/17 fig 55; 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 13/14 fig 46; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/8 fig 54
    DATA against: Poor recent finishing positions
- Pansy Poe (hrs_36696212) | 5yo M | 135lb | OR 53 | draw 11 | jockey Keithen Kennedy(5) | trainer Mark Fahey (14d 0/3) | headgear t | last run 56 days | form 60-020 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 44.00
    comment: Pansy Poe was second two starts back but unplaced in three of her last five, and she returns after 56 days off.
    DATA: model 6.6% | style Held up (led 5% of runs) | runs in data 3 | last 3: 23 Aug Naas Flat 5f Good 13/19; 29 Sep Cork Flat 6f Soft 2/19; 7 Oct Navan Flat 5.8f Yielding 17/22
- Call The Cavalry (hrs_59862418) | 3yo G | 137lb | OR 55 | draw 6 | jockey  | trainer Chris Timmons (14d 0/1) | headgear b (1st time) | last run 40 days | form 256000 | MARKET 2.2% | 09:00 median 26.00 | Matchbook 55.00
    comment: Winless in his last six, Call The Cavalry has been unplaced in his last three after a sixth four starts back, though a second six starts back shows he has a bit of ability.
    DATA: model 2.8% | style Held up (led 4% of runs) | runs in data 6 | last 3: 15 Aug Dundalk Flat 7f Standard 10/14; 29 Aug Curragh Flat 6f Yielding 15/19; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 12/14 fig 49
    DATA for: First-time headgear
    DATA against: Best recent form figure 49, 5 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Caislean Ni Cuan (hrs_57255065) | 3yo F | 137lb | OR 55 | draw 15 | jockey Donagh O'Connor | trainer Thomas Mullins (14d 1/7) | headgear - | last run 33 days | form 004300 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 48.00
    comment: The risk is that she has been unplaced in her last two outings, and she returns off 33 days with 137 lb from stall 15.
    DATA: model 6.0% | style Leader (led 29% of runs) | runs in data 9 | last 3: 10 Oct Naas Flat 7f Soft 3/11; 19 Oct Gowran Park (IRE) Flat 7f Yielding 11/13 fig 43; 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 10/14 fig 46
    DATA for: Pace: may get an uncontested lead
    DATA against: Best recent form figure 46, 8 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Venerated (hrs_50875272) | 3yo F | 127lb | OR 45 | draw 7 | jockey Jimmy Dalton(7) | trainer J A Berry (14d 0/0) | headgear - | last run 63 days | form 790-07 | MARKET 1.1% | 09:00 median 67.00 | Matchbook 95.00
    comment: Venerated is winless in her last five, finishing seventh last time out and unplaced in her two runs before that, and she returns after 63 days off.
    DATA: model 0.8% | style Held up (led 8% of runs) | runs in data 2 | last 3: 21 Sep Fairyhouse Flat 7f Good 14/17; 30 Sep Bellewstown Flat 5f Soft To Heavy 7/7
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 45, 7 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 6:10 Dundalk (AW) | race_id rac_32306269424 | Christmas Party Nights At Dundalk Stadium Nursery Handicap
Flat |  | 1m0f0y | going Standard | AW | 9 runners | rating band - | age 2yo
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Yellow Sky (hrs_66198811) | 2yo G | 141lb | OR 73 | draw 4 | jockey Rory Mulligan(5) | trainer J. P. Murtagh (14d 3/9) | headgear tb (1st time) | last run 47 days | form 5653 | MARKET 39.5% | 09:00 median 2.20 | Matchbook 2.26
    comment: Yellow Sky steps up from a third last time out, a clear improvement on a fifth, a sixth and another fifth before that, and he has run over today's trip and going.
    DATA: model 25.5% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 27 Jul Galway Flat 7f Good 6/8; 27 Sep Curragh Flat 7f Heavy 5/13; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 3/13 fig 75
    DATA for: Best recent form figure 75, 16 lb above field average; Official rating 73, 9 lb above field average; Trainer 33% wins (3/9), last 14 days; First-time headgear
    DATA against: Carries 9 lb more than average
- Pennsylvania Ave (hrs_66399466) | 2yo C | 143lb | OR 75 | draw 9 | jockey Declan McDonogh | trainer Joseph Patrick O'Brien (14d 3/31) | headgear p (1st time) | last run 21 days | form 496 | MARKET 15.4% | 09:00 median 5.00 | Matchbook 6.60
    comment: The risk is form that is yet to produce a win, with a sixth last time out and a ninth before that.
    DATA: model 32.6% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 3 Jul Bellewstown Flat 7.9f Good 4/9; 31 Jul Galway Flat 7f Yielding To Soft 9/15; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 61
    DATA for: Official rating 75, 11 lb above field average; First-time headgear
    DATA against: Recent figures 14 lb below its current mark (looks high in the weights); Carries 11 lb more than average
- Mutamarid Lsk (hrs_65869573) | 2yo G | 123lb | OR 55 | draw 5 | jockey Nathan Crosse | trainer Daniel James Murphy (14d 1/6) | headgear b | last run 14 days | form 800424 | MARKET 13.7% | 09:00 median 6.00 | Matchbook 7.00
    comment: Fourth last time out and a second two starts back suggest Mutamarid Lsk is in decent nick, and he's back quickly after 14 days, having run over today's trip and going.
    DATA: model 9.9% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 2 Oct Dundalk Flat 7f Standard 4/9; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/7 fig 55; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/12 fig 57
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 55, 9 lb below field average
- Fire Thunder (hrs_64460256) | 2yo F | 137lb | OR 69 | draw 8 | jockey J M Sheridan | trainer Denis Gerard Hogan (14d 1/15) | headgear - | last run 67 days | form 221525 | MARKET 9.2% | 09:00 median 9.00 | Matchbook 10.00
    comment: The risk is a 67-day layoff, plus a fifth last time out.
    DATA: model 14.5% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 1 Aug Newmarket Flat 6f Good To Firm 5/9; 15 Aug Newmarket Flat 7f Good To Firm 2/5; 26 Sep Newmarket Flat 7f Good To Firm 5/10
- Maxims Of Equity (hrs_17392264582) | 2yo F | 121lb | OR 53 | draw 6 | jockey Leigh Roche | trainer M. D. O'Callaghan (14d 0/0) | headgear - | last run 14 days | form 0866 | MARKET 7.8% | 09:00 median 10.00 | Matchbook 13.00
    comment: Winless in her last four, Maxims Of Equity was sixth last time out and sixth again two starts back, so she is hard to fancy at this level.
    DATA: model 1.5% | style Held up (led 4% of runs) | runs in data 4 | last 3: 15 Oct Curragh (IRE) Flat 6f Soft 8/12 fig 31; 29 Oct Punchestown (IRE) Flat 7f Yielding 6/11 fig 44; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/12 fig 54
    DATA for: Carries 11 lb less than average
    DATA against: Best recent form figure 54, 5 lb below field average; Official rating 53, 11 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Angel Invincible (hrs_17393029101) | 2yo F | 138lb | OR 70 | draw 3 | jockey Conor Cusack(7) | trainer Daniel McLoughlin (14d 1/8) | headgear - | last run 12 days | form 09043 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 18.00
    comment: Angel Invincible comes here in rising form after a third last time out and a fourth two starts back, back quickly after just 12 days, and she has run over today's trip and going before. Yet to win in her last five, she carries 138 lb from stall three, which is the main risk.
    DATA: model 9.0% | style Held up (led 4% of runs) | runs in data 5 | last 3: 29 Oct Punchestown (IRE) Flat 7f Yielding 10/11 fig 13; 13 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/6 fig 65; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 3/7 fig 71
    DATA for: Best recent form figure 71, 12 lb above field average; Official rating 70, 6 lb above field average
    DATA against: Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Elzante (hrs_17391307108) | 2yo G | 130lb | OR 62 | draw 7 | jockey Luke McAteer | trainer Charles Byrnes (14d 0/11) | headgear v (1st time) | last run 21 days | form 900 | MARKET 4.8% | 09:00 median 19.00 | Matchbook 22.00
    comment: Elzante has been unplaced in his last two outings and finished a ninth three starts back, so he is yet to win in recent form, though 21 days since his last run is a fair gap.
    DATA: model 3.3% | style Held up (led 8% of runs) | runs in data 3 | last 3: 23 Aug Naas Flat 5.9f Good 9/15; 20 Oct Curragh (IRE) Flat 6f Yielding 10/13 fig 44; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 13/14 fig 46
    DATA for: First-time headgear
    DATA against: Best recent form figure 46, 13 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Trainer 0 wins from 11 runs, last 14 days; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Gus Mccrae (hrs_17391706577) | 2yo G | 123lb | OR 55 | draw 2 | jockey Siobhan Rutledge | trainer Noel Meade (14d 3/16) | headgear - | last run 76 days | form 788 | MARKET 3.4% | 09:00 median 26.00 | Matchbook 30.00
    comment: A modest official mark of 55 and a light 123 lb from draw 2 are about all he has going for him.
    DATA: model 1.8% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 2 Sep Navan Flat 5f Good 7/8; 4 Sep Down Royal Flat 5f Good 8/11; 17 Sep Naas Flat 5f Yielding 8/8
    DATA for: Carries 9 lb less than average
    DATA against: Official rating 55, 9 lb below field average; Last-run finishing speed -3.6% vs that field (faded); Poor recent finishing positions
- Sevengrandchildren (hrs_17393393108) | 2yo C | 133lb | OR 65 | draw 1 | jockey Wesley Joyce | trainer Michael Mulvany (14d 1/5) | headgear t | last run 14 days | form 000 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 90.00
    comment: He has run over today's trip and going and is fresh enough after 14 days, but little else stands out.
    DATA: model 1.9% | style Prominent (led 4% of runs) | runs in data 3 | last 3: 10 Oct Naas Flat 8f Soft 17/18; 21 Oct Navan (IRE) Flat 6f Yielding 14/14 fig 33; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/14 fig 47
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 47, 12 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 6:45 Dundalk (AW) | race_id rac_32306271361 | Dundalk Stadium Gift Vouchers Available Online Handicap
Flat |  | 1m2f150y | going Standard | AW | 11 runners | rating band - | age 3yo+
DATA pace: Lone leader - Nakasero is the only habitual front-runner and may be allowed an easy lead.
- Drummond Hill (hrs_17391956897) | 3yo C | 133lb | OR 76 | draw 1 | jockey Keithen Kennedy(5) | trainer Mrs J. Harrington (14d 0/4) | headgear t | last run 40 days | form 941 | MARKET 33.1% | 09:00 median 2.61 | Matchbook 2.58
    comment: Drummond Hill won last time out and has run over today's trip and going, but a fourth and a ninth before that make him hard to trust, and 133 lb from stall 1 after 40 days off is a big ask.
    DATA: model 12.9% | style Held up (led 8% of runs) | runs in data 3 | last 3: 9 Sep Cork Flat 8f Good 9/18; 18 Sep Dundalk Flat 10.7f Standard 4/11; 23 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 1/14 fig 80
    DATA for: Best recent form figure 80, 4 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further
- Honouramongthieves (hrs_54304341) | 3yo G | 132lb | OR 75 | draw 10 | jockey R. P. Cleary | trainer C. W. J. Farrell (14d 0/1) | headgear - | last run 19 days | form 667691 | MARKET 12.1% | 09:00 median 6.00 | Matchbook 8.40
    comment: In his favour, he has run over today's trip and going, is back after 19 days, and runs from draw 10.
    DATA: model 11.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 30 Jun Roscommon Flat 10.3f Good 6/10; 10 Oct Southwell Flat 12.1f Standard 9/11; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 1/9 fig 68
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 68, 8 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights)
- Unterberg (hrs_30300004) | 7yo G | 140lb | OR 80 | draw 5 | jockey Rory Mulligan(5) | trainer Laura Hourigan (14d 0/0) | headgear - | last run 19 days | form 094867 | MARKET 8.2% | 09:00 median 9.00 | Matchbook 12.50
    comment: The risk is a winless run, with no finish better than a fourth four starts back in his last six.
    DATA: model 9.0% | style Midfield (led 8% of runs) | runs in data 13 | last 3: 15 Oct Curragh (IRE) Flat 9f Yielding To Soft 8/19 fig 67; 30 Oct Dundalk (AW) (IRE) Flat 12f Standard 6/9 fig 79; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 7/10 fig 74
    DATA for: Official rating 80, 6 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 6 lb more than average; Aged 7, older than most of this field
- Ohailbhic (hrs_38632832) | 5yo G | 133lb | OR 73 | draw 9 | jockey Gavin Ryan | trainer John James Feane (14d 0/0) | headgear - | last run 47 days | form 117674 | MARKET 8.0% | 09:00 median 8.50 | Matchbook 13.50
    comment: Ohailbhic is hard to fancy after a fourth last time out, with a seventh, a sixth and another seventh before that, and he returns after 47 days off.
    DATA: model 7.3% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 12 Aug Gowran Park Flat 7f Good To Firm 6/7; 9 Oct Dundalk Flat 8f Standard 7/13; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 4/12 fig 72
- Calm The Jets (hrs_48818994) | 4yo G | 126lb | OR 66 | draw 8 | jockey Leigh Roche | trainer C. W. J. Farrell (14d 0/1) | headgear - | last run 53 days | form 980800 | MARKET 7.2% | 09:00 median 12.00 | Matchbook 12.50
    comment: The risk is a poor recent book, unplaced last time and winless in his last six, plus 53 days off.
    DATA: model 4.8% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 10 Jun Limerick Flat 8f Yielding 8/9; 30 Jul Galway Flat 8.4f Yielding To Soft 12/13; 10 Oct Southwell Flat 8.1f Standard 11/12
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 66, 8 lb below field average; Poor recent finishing positions
- Spodo Komodo (hrs_51056362) | 4yo G | 134lb | OR 74 | draw 3 | jockey Nathan Crosse | trainer John James Feane (14d 0/0) | headgear - | last run 31 days | form 007409 | MARKET 6.9% | 09:00 median 13.00 | Matchbook 13.00
    comment: Spodo Komodo is winless in his last six, with a ninth last time out and a fourth three starts back his best recent finish, though he has run on today's going and returns after 31 days off.
    DATA: model 10.2% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 10 Oct Naas Flat 7f Soft 4/10; 20 Oct Curragh (IRE) Flat 6f Yielding 11/17 fig 67; 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 9/25 fig 74
- Nakasero (hrs_36823990) | 5yo G | 136lb | OR 76 | draw 4 | jockey Adam Grant(7) | trainer Henry de Bromhead (14d 5/45) | headgear t | last run 68 days | form 889270 | MARKET 6.1% | 09:00 median 13.00 | Matchbook 15.50
    comment: Nakasero is winless in his last six, though a second three starts back shows he can get involved, and he has run over today's trip and going before.
    DATA: model 9.3% | style Leader (led 54% of runs) | runs in data 7 | last 3: 3 Aug Naas Flat 10.8f Good 2/11; 18 Sep Dundalk Flat 12f Standard 7/10; 25 Sep Dundalk Flat 10.7f Standard 14/14
    DATA for: Pace: may get an uncontested lead
    DATA against: Last-run finishing speed -5.7% vs that field (faded)
- Anvika (hrs_36528016) | 5yo M | 133lb | OR 73 | draw 6 | jockey Robbie Colgan | trainer Ms Sheila Lavery (14d 0/3) | headgear t | last run 19 days | form 6501U5 | MARKET 6.1% | 09:00 median 12.00 | Matchbook 17.00
    comment: Fifth last time out and a winner three starts back, Anvika is fit enough after 19 days and has run over today's trip and going, though the unseated two runs ago and a modest record otherwise keep her in the pack.
    DATA: model 10.8% | style Held up (led 4% of runs) | runs in data 11 | last 3: 15 Oct Curragh (IRE) Flat 9f Yielding To Soft 1/19 fig 73; 20 Oct Curragh (IRE) Flat 10f Yielding UR/24; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/10 fig 67
- Sinbad My Dad (hrs_36986173) | 5yo G | 135lb | OR 75 | draw 7 | jockey Camillus Byrne(10) | trainer Seamus Fahey (14d 0/1) | headgear b | last run 20 days | form 928165 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 20.00
    comment: Sinbad My Dad was fifth last time out, 20 days ago, and a winner three starts back, with a second five starts back, so the ability is there, though a sixth and an eighth show the inconsistency.
    DATA: model 7.5% | style Held up (led 3% of runs) | runs in data 12 | last 3: 18 Oct Leopardstown (IRE) Flat 10f Good 5/15 fig 78; 7 Nov Gowran Park (IRE) Hurdle 16f Good To Yielding 4/8 fig 92; 12 Nov Thurles (IRE) Hurdle 16f Good 8/17 fig 88
- New Radical (hrs_61649252) | 3yo G | 134lb | OR 77 | draw 11 | jockey James Ryan | trainer Jack W Davison (14d 0/2) | headgear p | last run 7 days | form 31700 | MARKET 4.1% | 09:00 median 21.00 | Matchbook 22.00
    comment: New Radical comes in quick off a seven-day break, and he's a winner four starts back who has run on today's going before, though his last two efforts were unplaced.
    DATA: model 7.6% | style Held up (led 3% of runs) | runs in data 5 | last 3: 17 May Naas Flat 8f Good 7/7; 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 11/25 fig 80; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 12/14 fig 72
    DATA for: Best recent form figure 80, 4 lb above field average
    DATA against: Poor recent finishing positions
- Selenic (hrs_48886306) | 4yo F | 133lb | OR 73 | draw 2 | jockey Donagh O'Connor | trainer Miss Hilary McLoughlin (14d 1/2) | headgear - | last run 173 days | form 163484 | MARKET 3.6% | 09:00 median 17.00 | Matchbook 38.00
    comment: The main risk is a 173-day absence, so fitness is the question from stall 2 under 133 lb.
    DATA: model 8.8% | style Prominent (led 29% of runs) | runs in data 7 | last 3: 3 Apr Lingfield Flat 15.8f Standard 4/14; 27 May Kempton Flat 16f Standard To Slow 8/11; 12 Jun Goodwood Flat 14f Soft 4/8
    DATA for: Has won at this trip or further
    DATA against: Returns from a 173-day break
