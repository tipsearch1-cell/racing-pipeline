# Card review packet: Dundalk (AW), 2026-12-18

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


## 4:20 Dundalk (AW) | race_id rac_32308022409 | BAR 1 Betting Merry Christmas Maiden
Flat |  | 6f | going Standard | AW | 17 runners | rating band - | age 2yo
DATA pace: Lone leader - Bull Shark is the only habitual front-runner and may be allowed an easy lead.
- National Debate (hrs_17394528935) | 2yo F | 128lb | OR - | draw 5 | jockey Conor Cusack(7) | trainer Henry de Bromhead (14d 3/34) | headgear - | last run 51 days | form 4 | MARKET 20.4% | 09:00 median 3.50 | Matchbook 3.95 | CHECK (skip line 3.32)
    DATA: model 9.8% | style Unknown | runs in data 1 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 63
    DATA for: Best recent form figure 63, 5 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- There's A Starman (hrs_66272409) | 2yo G | 133lb | OR - | draw 4 | jockey Jack Kearney | trainer Stephen Thorne (14d 0/0) | headgear - | last run 23 days | form 4 | MARKET 12.7% | 09:00 median 6.00 | Matchbook 6.20
    DATA: model 7.5% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 65
    DATA for: Best recent form figure 65, 7 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Bull Shark (hrs_62168043) | 2yo G | 133lb | OR 78 | draw 8 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 3/6) | headgear - | last run 14 days | form 320773 | MARKET 12.3% | 09:00 median 6.50 | Matchbook 6.40
    DATA: model 5.5% | style Leader (led 63% of runs) | runs in data 8 | last 3: 27 Jun Curragh Flat 7f Good To Firm 7/8; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 7/7 fig 62; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 63
    DATA for: Best recent form figure 63, 5 lb above field average; Trainer 50% wins (3/6), last 14 days; Pace: may get an uncontested lead
- Scrap The Lot (hrs_17393234572) | 2yo G | 133lb | OR - | draw 10 | jockey Ben Coen | trainer Mark Fahey (14d 0/8) | headgear - | last run 16 days | form 92 | MARKET 11.0% | 09:00 median 7.00 | Matchbook 7.20
    DATA: model 5.0% | style Held up (led 5% of runs) | runs in data 2 | last 3: 4 Oct Curragh Flat 7f Soft 9/12; 2 Dec Dundalk (AW) (IRE) Flat 5f Standard 2/12 fig 61
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 2 runs in our data, so the model has little to go on
- Moyanna Castle (hrs_17390841930) | 2yo F | 128lb | OR 81 | draw 13 | jockey Rory Mulligan(5) | trainer Jamie Heavey (14d 0/1) | headgear - | last run 21 days | form 923 | MARKET 9.5% | 09:00 median 8.00 | Matchbook 8.40
    DATA: model 25.3% | style Prominent (led 8% of runs) | runs in data 3 | last 3: 15 Aug Dundalk Flat 6f Standard 9/14; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 2/11 fig 55; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/14 fig 52
    DATA for: Good recent finishing positions
- Tairn (hrs_17397244907) | 2yo C | 133lb | OR - | draw 14 | jockey Shane Foley | trainer Mrs John Harrington (14d 0/7) | headgear t (1st time) | last run - days | form - | MARKET 7.5% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Kilcullen (hrs_17391308151) | 2yo G | 133lb | OR 75 | draw 17 | jockey Colin Keane | trainer Tracey Collins (14d 0/1) | headgear - | last run 16 days | form 035 | MARKET 5.9% | 09:00 median 11.00 | Matchbook 18.00
    DATA: model 3.0% | style Held up (led 8% of runs) | runs in data 3 | last 3: 23 Aug Naas Flat 5.9f Good 12/15; 17 Sep Naas Flat 5f Yielding 3/8; 2 Dec Dundalk (AW) (IRE) Flat 5f Standard 5/12 fig 56
- Marcescence (hrs_66655358) | 2yo F | 128lb | OR 72 | draw 11 | jockey Robert Whearty | trainer Gavin Cromwell (14d 1/45) | headgear - | last run 28 days | form 3344 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 18.50
    DATA: model 8.0% | style Midfield (led 29% of runs) | runs in data 4 | last 3: 7 Oct Navan Flat 5.8f Yielding 3/21; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 62; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/7 fig 67
    DATA for: Best recent form figure 67, 9 lb above field average
- Flying Bryan (hrs_17397241778) | 2yo G | 133lb | OR - | draw 3 | jockey Luke McAteer | trainer Paul W Flynn (14d 0/7) | headgear - | last run - days | form - | MARKET 4.8% | 09:00 median 12.00 | Matchbook 24.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Rattle The Boards (hrs_17397243864) | 2yo G | 133lb | OR - | draw 16 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 2/17) | headgear - | last run - days | form - | MARKET 1.8% | 09:00 median 41.00 | Matchbook 65.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Swietenia (hrs_17396168531) | 2yo F | 128lb | OR - | draw 15 | jockey  | trainer Robson De Aguiar (14d 3/6) | headgear - | last run 21 days | form 8 | MARKET 1.6% | 09:00 median 41.00 | Matchbook 80.00
    DATA: model 4.7% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 8/14 fig 44
    DATA for: Trainer 50% wins (3/6), last 14 days
    DATA against: Best recent form figure 44, 14 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Father D (hrs_17397240735) | 2yo G | 133lb | OR - | draw 2 | jockey Gavin Ryan | trainer Kieran P Cotter (14d 0/3) | headgear - | last run - days | form - | MARKET 1.5% | 09:00 median 51.00 | Matchbook 60.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Lira Na Realta (hrs_17396348970) | 2yo G | 133lb | OR - | draw 9 | jockey James Ryan | trainer Daniel James Murphy (14d 0/4) | headgear t | last run 7 days | form 95 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 80.00
    DATA: model 5.0% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 2 Dec Dundalk (AW) (IRE) Flat 5f Standard 9/12 fig 47; 11 Dec Dundalk (AW) (IRE) Flat 5f Standard 5/8 fig 52
    DATA against: Best recent form figure 52, 6 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Nakota River (hrs_17392270840) | 2yo C | 133lb | OR - | draw 7 | jockey  | trainer T J O'Mara (14d 0/0) | headgear - | last run - days | form - | MARKET 1.4% | 09:00 median 41.00 | Matchbook 100.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Avista (hrs_17397239692) | 2yo F | 128lb | OR - | draw 6 | jockey Robbie Colgan | trainer William Delahunty (14d 0/3) | headgear - | last run - days | form - | MARKET 1.2% | 09:00 median 67.00 | Matchbook 80.00
    DATA: model 3.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Ferronniere (hrs_17391408279) | 2yo G | 133lb | OR - | draw 1 | jockey Jared Huggan(10) | trainer Denis Gerard Hogan (14d 2/13) | headgear - | last run 92 days | form 49 | MARKET 1.2% | 09:00 median 101.00 | Matchbook 46.00
    DATA: model 2.3% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 27 Aug Navan Flat 8.1f Good 4/6; 17 Sep Naas Flat 8f Yielding 9/10
    DATA against: Last-run finishing speed -3.9% vs that field (faded); Returns from a 92-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Sadie Rose (hrs_17390842973) | 2yo F | 128lb | OR - | draw 12 | jockey  | trainer F G Hand (14d 1/3) | headgear t | last run 92 days | form 000 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 190.00
    DATA: model 1.0% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 15 Aug Dundalk Flat 6f Standard 12/14; 23 Aug Naas Flat 5.9f Good 14/15; 17 Sep Naas Flat 5.9f Yielding 16/21
    DATA against: Last-run finishing speed -4.0% vs that field (faded); Poor recent finishing positions; Returns from a 92-day break

## 4:50 Dundalk (AW) | race_id rac_32308024346 | Happy Christmas From Dundalk Stadium Handicap
Flat |  | 2m | going Standard | AW | 16 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Tyson Fury, Feud). A fair, even gallop is most likely.
- Zoffman (hrs_25825562) | 7yo G | 134lb | OR 74 | draw 14 | jockey Colin Keane | trainer Noel Meade (14d 1/7) | headgear - | last run 21 days | form 302433 | MARKET 19.6% | 09:00 median 3.75 | Matchbook 4.00 | CHECK (skip line 3.56)
    comment: Zoffman has been consistent, finishing third last time out and third two starts back, and he has run over today's trip and going, but he is yet to win in his last six starts.
    DATA: model 7.5% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 12f Standard 3/9 fig 72; 5 Nov Clonmel (IRE) Hurdle 24f Good 5/7 fig 114; 27 Nov Dundalk (AW) (IRE) Flat 16f Standard 3/9 fig 74
    DATA for: Best recent form figure 74, 6 lb above field average; Good recent finishing positions
- Gallo Dell Cielo (hrs_35650216) | 6yo G | 135lb | OR 75 | draw 9 | jockey Robyn Donaghue-Leahy(7) | trainer Patrick J Flynn (14d 1/1) | headgear - | last run 51 days | form 151271 | MARKET 12.9% | 09:00 median 5.00 | Matchbook 7.00
    DATA: model 12.7% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 16 Sep Clonmel Flat 16.8f Yielding 2/7; 15 Oct Curragh (IRE) Flat 14f Yielding To Soft 7/21 fig 59; 28 Oct Dundalk (AW) (IRE) Flat 12f Standard 1/13 fig 76
    DATA for: Best recent form figure 76, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- Yogini (hrs_65068675) | 3yo C | 129lb | OR 74 | draw 2 | jockey Gavin Ryan | trainer Donnacha Aidan O'Brien (14d 0/1) | headgear tb | last run 71 days | form 62036 | MARKET 10.8% | 09:00 median 7.00 | Matchbook 7.40
    comment: Yogini has been in and around the frame, with a third two starts back and a second four starts back, but he was only sixth last time and returns after 71 days off. He has run over today's trip and going, yet is yet to win in his last five starts and carries 129 lb off 74.
    DATA: model 5.3% | style Held up (led 3% of runs) | runs in data 5 | last 3: 12 Aug Gowran Park Flat 9.5f Good To Firm 10/12; 4 Sep Down Royal Flat 18.6f Good 3/13; 8 Oct Thurles Flat 16.6f Yielding To Soft 6/9
- Chutzpal (hrs_26328757) | 7yo G | 133lb | OR 73 | draw 12 | jockey Conor Cusack(7) | trainer Henry de Bromhead (14d 3/34) | headgear b | last run 35 days | form 2-0564 | MARKET 6.9% | 09:00 median 9.00 | Matchbook 13.50
    comment: Chutzpal has finished fourth last time out, with a sixth and a fifth before that, and has run over today's trip and going, but he's winless in his last five and returns after 35 days off.
    DATA: model 8.0% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 21 Aug Killarney Flat 14.4f Good 4/10; 24 Sep Listowel Hurdle 20f Good 2/15; 13 Nov Cheltenham Hurdle 21f Good 15/18 fig 108
    DATA against: Last-run finishing speed -2.3% vs that field (faded)
- Palmezzano (hrs_46697357) | 4yo G | 130lb | OR 70 | draw 7 | jockey J M Sheridan | trainer Denis Gerard Hogan (14d 2/13) | headgear b | last run 9 days | form 461902 | MARKET 6.4% | 09:00 median 11.00 | Matchbook 13.50
    comment: Palmezzano arrives in good heart after a second last time out, just nine days ago, and he has won once in his last six starts, with a win four starts back and experience of today's going.
    DATA: model 5.1% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 12f Standard 9/9 fig 57; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 10/11; 9 Dec Dundalk (AW) (IRE) Flat 12f Standard 2/8 fig 78
    DATA for: Best recent form figure 78, 10 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped)
- Granville Street (hrs_27902630) | 8yo G | 130lb | OR 70 | draw 15 | jockey Ben Coen | trainer Ciaran Murphy (14d 0/8) | headgear b | last run 23 days | form 480325 | MARKET 6.2% | 09:00 median 9.50 | Matchbook 16.50
    comment: Granville Street is winless in his last six but has been in the frame twice, a second two starts back and a third three starts back, before a fifth last time out 23 days ago. He has run over today's trip and going, though carrying 130 lb off 70 looks a stiff ask.
    DATA: model 6.7% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 15 Oct Curragh (IRE) Flat 14f Yielding To Soft 2/21 fig 74; 10 Nov Fairyhouse (IRE) Hurdle 20.5f Good To Yielding 3/11 fig 112; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 5/11 fig 67
    DATA for: Best recent form figure 74, 6 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Tyson Fury (hrs_19207909) | 9yo G | 142lb | OR 82 | draw 8 | jockey Erin Dunseath(10) | trainer Noel C. Kelly (14d 0/6) | headgear - | last run 9 days | form 060813 | MARKET 5.7% | 09:00 median 13.00 | Matchbook 14.00
    comment: The risk is a patchy record before that, with an eighth three starts back.
    DATA: model 18.3% | style Leader (led 38% of runs) | runs in data 17 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 1/13 fig 56; 9 Nov Carlisle Hurdle 17f Good To Soft 1/14 fig 108; 9 Dec Dundalk (AW) (IRE) Flat 12f Standard 3/8 fig 73
    DATA for: Best recent form figure 73, 5 lb above field average; Official rating 82, 11 lb above field average; Good recent finishing positions
    DATA against: Recent figures 9 lb below its current mark (looks high in the weights); Carries 12 lb more than average
- Delta (hrs_43797138) | 4yo G | 145lb | OR 85 | draw 5 | jockey  | trainer Denis Gerard Hogan (14d 2/13) | headgear tp | last run 14 days | form 024753 | MARKET 5.4% | 09:00 median 9.50 | Matchbook 23.00
    comment: Third last time out just 14 days ago, Delta has run over today's trip and on this going, and he's yet to win in his last six, though a second five starts back shows his ability.
    DATA: model 11.4% | style Prominent (led 23% of runs) | runs in data 7 | last 3: 25 Sep Listowel Flat 14f Good To Yielding 7/13; 27 Nov Dundalk (AW) (IRE) Flat 16f Standard 5/9 fig 78; 4 Dec Dundalk (AW) (IRE) Flat 12f Standard 3/6 fig 84
    DATA for: Best recent form figure 84, 16 lb above field average; Official rating 85, 14 lb above field average
    DATA against: Carries 15 lb more than average
- Black Gem (hrs_41091155) | 5yo G | 122lb | OR 62 | draw 4 | jockey Siobhan Rutledge | trainer Ross O'Sullivan (14d 3/16) | headgear b | last run 310 days | form /00-28 | MARKET 4.6% | 09:00 median 15.00 | Matchbook 18.50
    comment: Black Gem returns after 310 days off, having finished eighth last time out and yet to win in his last four starts, which makes him hard to fancy, though a second two starts back and previous experience over today's trip and going count in his favour.
    DATA: model 2.5% | style Unknown | runs in data 2 | last 3: 16 Jan Dundalk Flat 16f Standard 2/10; 11 Feb Dundalk Flat 16f Standard 8/10
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 62, 9 lb below field average; Returns from a 310-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- The Mediator (hrs_23921618) | 9yo G | 137lb | OR 77 | draw 16 | jockey Nina Doherty(10) | trainer Gordon Elliott (14d 6/63) | headgear - | last run 23 days | form 505463 | MARKET 4.3% | 09:00 median 13.00 | Matchbook 26.00
    DATA: model 2.3% | style Held up (led 3% of runs) | runs in data 10 | last 3: 14 Oct Punchestown (IRE) Hurdle 20f Good 10/13 fig 98; 20 Oct Curragh (IRE) Flat 12f Yielding 6/8 fig 82; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 3/11 fig 76
    DATA for: Best recent form figure 82, 14 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 77, 6 lb above field average
    DATA against: Carries 7 lb more than average
- Dancing Steve (hrs_412712174) | 5yo G | 120lb | OR 60 | draw 3 | jockey  | trainer Adrian McGuinness (14d 2/17) | headgear v | last run 7 days | form 062577 | MARKET 3.6% | 09:00 median 15.00 | Matchbook 36.00
    comment: Dancing Steve is winless in his last six, with back-to-back seventh-place finishes and a second four starts back his only real highlight, so he is hard to fancy. He is back quickly after seven days and has run on today's going, which is about all in his favour.
    DATA: model 4.0% | style Midfield (led 5% of runs) | runs in data 12 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/14 fig 60; 20 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 7/13 fig 57; 11 Dec Dundalk (AW) (IRE) Flat 12f Standard 7/14 fig 60
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 60, 8 lb below field average; Official rating 60, 11 lb below field average
- Tribal Moon (hrs_36665132) | 5yo G | 124lb | OR 64 | draw 1 | jockey Rory Mulligan(5) | trainer Noel C. Kelly (14d 0/6) | headgear tb | last run 21 days | form 067700 | MARKET 3.6% | 09:00 median 17.00 | Matchbook 28.00
    comment: Tribal Moon is hard to fancy, winless in his last six starts with unplaced efforts last time out and two runs back, and sevenths three and four starts back.
    DATA: model 2.2% | style Held up (led 5% of runs) | runs in data 11 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 12f Standard 7/9 fig 59; 20 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 10/13 fig 53; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 13/14 fig 48
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 59, 9 lb below field average; Official rating 64, 7 lb below field average; Poor recent finishing positions
- Eskimo Komet (hrs_27427876) | 7yo C | 126lb | OR 66 | draw 10 | jockey Luke McAteer | trainer Luke Comer (14d 1/2) | headgear - | last run 23 days | form 4839/8 | MARKET 3.4% | 09:00 median 16.50 | Matchbook 42.00
    comment: Eskimo Komet is winless in his last five and has finished eighth and ninth in his last two, though a third three starts back shows he can hit the frame, and he has run over today's trip and going.
    DATA: model 3.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 8/11 fig 53
    DATA against: Best recent form figure 53, 15 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on
- Feud (hrs_32061225) | 6yo G | 132lb | OR 72 | draw 11 | jockey Jack Cleary(5) | trainer Gerard Edmund O'Leary (14d 0/2) | headgear b | last run 26 days | form 30/40- | MARKET 3.1% | 09:00 median 23.00 | Matchbook 30.00
    comment: Feud is yet to win in his last four, with a fourth two starts back and a third four starts back the best of it, but he was unplaced last time out, 26 days ago.
    DATA: model 5.5% | style Leader (led 38% of runs) | runs in data 6 | last 3: 14 Oct Punchestown (IRE) Hurdle 20f Good 3/13 fig 120; 1 Nov Cork (IRE) Hurdle 20f Good To Yielding PU/14; 22 Nov Punchestown (IRE) Hurdle 24f Good To Yielding 11/13
- Echinacea (hrs_50875293) | 4yo F | 125lb | OR 65 | draw 6 | jockey Killian Leonard | trainer Noel C. Kelly (14d 0/6) | headgear p | last run 37 days | form -69220 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 38.00
    comment: She has run over today's trip and going and has had 37 days off, but 125 lb is a big ask.
    DATA: model 1.4% | style Held up (led 4% of runs) | runs in data 9 | last 3: 28 Jun Cartmel Hurdle 17.2f Good 6/9; 31 Aug Downpatrick Hurdle 17.8f Good PU/11; 11 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 14/14 fig 42
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 42, 26 lb below field average; Recent figures 23 lb below its current mark (looks high in the weights); Official rating 65, 6 lb below field average; Poor recent finishing positions
- Sargent Lightfoot (hrs_20085632) | 12yo G | 122lb | OR 62 | draw 13 | jockey Wesley Joyce | trainer Sabrina J Harty (14d 0/2) | headgear - | last run 14 days | form 809 | MARKET 1.0% | 09:00 median 51.00 | Matchbook 180.00
    comment: Sargent Lightfoot is hard to fancy, having finished ninth last time out after an unplaced run and an eighth in his last three starts, and he is yet to win in that spell.
    DATA: model 3.3% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 1 Nov Curragh (IRE) Flat 12f Yielding 8/19 fig 56; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 10/14 fig 59; 4 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 9/14 fig 39
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 59, 9 lb below field average; Official rating 62, 9 lb below field average; Poor recent finishing positions; Aged 12, older than most of this field

## 5:20 Dundalk (AW) | race_id rac_32308289715 | ML Quinn Construction Ltd Handicap (Div I)
Flat |  | 7f | going Standard | AW | 14 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Send Harry, Leveraging). A fair, even gallop is most likely.
- Send Harry (hrs_46013667) | 4yo G | 140lb | OR 80 | draw 4 | jockey Rory Mulligan(5) | trainer Miss Evanna McCutcheon (14d 0/4) | headgear ht | last run 2 days | form 281022 | MARKET 25.8% | 09:00 median 3.00 | Matchbook 3.45 | CHECK (skip line 2.85)
    comment: Send Harry arrives in solid form, runner-up last time out and a second two starts back, with a win four starts back, and he has run over today's trip and going before.
    DATA: model 15.6% | style Leader (led 38% of runs) | runs in data 13 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 11/14 fig 70; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/12 fig 74; 16 Dec Dundalk (AW) (IRE) Flat 7f Standard 2/8 fig 84
    DATA for: Best recent form figure 84, 13 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 80, 9 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 9 lb more than average
- I Bid You Ajou (hrs_37890356) | 5yo G | 135lb | OR 75 | draw 6 | jockey Reese Holohan(5) | trainer Mark Fahey (14d 0/8) | headgear p | last run 23 days | form 260033 | MARKET 16.7% | 09:00 median 5.00 | Matchbook 5.10
    comment: Thirds last time out and two starts back show I Bid You Ajou is in good heart, and he has run over today's trip and on this going, with a 23-day break suggesting he's fresh.
    DATA: model 9.8% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 4 Oct Curragh Flat 6f Soft 10/22; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/9 fig 73; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 73
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Chicago Pope (hrs_55061650) | 3yo G | 140lb | OR 80 | draw 8 | jockey Ben Coen | trainer J. P. Murtagh (14d 0/10) | headgear p | last run 28 days | form 140067 | MARKET 10.0% | 09:00 median 7.75 | Matchbook 9.00
    comment: Chicago Pope has won once in his last six starts, six starts back, and has run over today's trip and going before, while a 28-day break means he should come in fresh.
    DATA: model 8.0% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 15 Oct Curragh (IRE) Flat 6f Soft 12/13 fig 69; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/10 fig 77; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 7/12 fig 79
    DATA for: Best recent form figure 79, 8 lb above field average; Official rating 80, 9 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Poor recent finishing positions; Carries 9 lb more than average
- Apache Outlaw (hrs_30123702) | 6yo G | 137lb | OR 77 | draw 3 | jockey W. J. Lee | trainer Denis Gerard Hogan (14d 2/13) | headgear tb (1st time) | last run 16 days | form 695105 | MARKET 7.9% | 09:00 median 9.00 | Matchbook 12.50
    comment: Apache Outlaw was fifth last time out, 16 days ago, and has a win three starts back, but he's been unplaced since and has run over today's trip and going before.
    DATA: model 9.1% | style Prominent (led 4% of runs) | runs in data 19 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 1/8 fig 77; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/12 fig 72; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 79
    DATA for: Best recent form figure 79, 8 lb above field average; Official rating 77, 6 lb above field average; First-time headgear
    DATA against: Carries 6 lb more than average
- Little Empire (hrs_38999975) | 6yo G | 139lb | OR 79 | draw 14 | jockey Luke McAteer | trainer Anthony McCann (14d 1/5) | headgear - | last run 105 days | form 542634 | MARKET 6.7% | 09:00 median 11.00 | Matchbook 14.00
    comment: Little Empire has been consistent without a win, finishing fourth last time out, a third two starts back, and a second four starts back, and he has run over today's trip and going before.
    DATA: model 6.7% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 22 Jul Naas Flat 7f Good 6/8; 12 Aug Gowran Park Flat 7f Good To Firm 3/7; 4 Sep Ascot Flat 8f Good 4/11
    DATA for: Official rating 79, 8 lb above field average; Trainer 20% wins (1/5), last 14 days
    DATA against: Carries 8 lb more than average; Returns from a 105-day break
- Cash Me (hrs_47282312) | 4yo F | 122lb | OR 62 | draw 9 | jockey Chris Hayes | trainer A Oliver (14d 0/3) | headgear - | last run 16 days | form 9-3033 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.00
    comment: Cash Me is winless in her last five but has finished third in three of them, including last time out, and returns after 16 days having run over today's trip and going.
    DATA: model 5.1% | style Prominent (led 3% of runs) | runs in data 4 | last 3: 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 22/25 fig 31; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 3/13 fig 63; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 62
    DATA for: Good recent finishing positions; Carries 9 lb less than average
    DATA against: Best recent form figure 63, 8 lb below field average; Official rating 62, 9 lb below field average
- Ninth Crusade (hrs_53572610) | 3yo G | 134lb | OR 74 | draw 12 | jockey Shane Foley | trainer Ross O'Sullivan (14d 3/16) | headgear t | last run 108 days | form 2-6302 | MARKET 5.0% | 09:00 median 13.00 | Matchbook 22.00
    comment: The one concern is a 108-day layoff, and he is yet to win in recent starts while carrying 134 lb from stall 12.
    DATA: model 7.5% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 20 Aug Leopardstown Flat 7f Good To Yielding 3/14; 31 Aug Roscommon Flat 7.4f Good To Yielding 10/12; 1 Sep Gowran Park Flat 7f Yielding 2/11
    DATA for: Good recent finishing positions
    DATA against: Returns from a 108-day break
- Shoot To Kill (hrs_19208000) | 9yo G | 129lb | OR 69 | draw 1 | jockey Erin Dunseath(10) | trainer Noel C. Kelly (14d 0/6) | headgear - | last run 16 days | form 369213 | MARKET 4.7% | 09:00 median 17.00 | Matchbook 21.00
    DATA: model 10.1% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 74; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/8 fig 65; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 67
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 9, older than most of this field
- Blue Anthem (hrs_43951131) | 4yo G | 119lb | OR 55 | draw 5 | jockey Rory Cleary | trainer Adrian McGuinness (14d 2/17) | headgear tv | last run 7 days | form 584436 | MARKET 4.6% | 09:00 median 17.00 | Matchbook 20.00
    comment: Blue Anthem is winless in his last six, with a sixth last time out and just one podium finish, a third two starts back, so he is hard to fancy.
    DATA: model 4.6% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 57; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/13 fig 60; 11 Dec Dundalk (AW) (IRE) Flat 6f Standard 6/13 fig 54
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 12 lb less than average
    DATA against: Best recent form figure 60, 11 lb below field average; Official rating 55, 16 lb below field average
- Leveraging (hrs_55633830) | 3yo G | 132lb | OR 72 | draw 10 | jockey Robbie Colgan | trainer Ms Sheila Lavery (14d 0/3) | headgear - | last run 23 days | form 607510 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 21.00
    comment: Leveraging bounced back to winning ways two starts back but was unplaced last time out, and he's had 23 days since, having run over today's trip and going before.
    DATA: model 7.9% | style Leader (led 38% of runs) | runs in data 7 | last 3: 9 Oct Dundalk Flat 7f Standard 5/14; 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 1/12 fig 72; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 11/14 fig 65
    DATA for: Has won at this trip or further
- Nikki Swango (hrs_35306768) | 5yo M | 134lb | OR 74 | draw 2 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 2/17) | headgear - | last run 266 days | form 11-207 | MARKET 3.2% | 09:00 median 17.00 | Matchbook 50.00
    comment: Nikki Swango won twice in her last five starts, but a seventh last time out and 266 days off the track temper the appeal; she has run over today's trip and going, though 134 lb from stall two is a notable burden.
    DATA: model 4.7% | style Held up (led 5% of runs) | runs in data 3 | last 3: 16 Jan Newcastle Flat 7.1f Standard 2/11; 6 Mar Dundalk Flat 7f Standard 14/14; 27 Mar Dundalk Flat 7f Standard 7/8
    DATA against: Returns from a 266-day break
- I'm Spartacus (hrs_35925561) | 5yo G | 121lb | OR 61 | draw 11 | jockey Leigh Roche | trainer Adrian McGuinness (14d 2/17) | headgear - | last run 21 days | form 480055 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 100.00
    comment: I'm Spartacus is winless in his last six, with a fifth last time out, another fifth two starts back and nothing better than a fourth six starts back, so he is hard to fancy. In his favour, he has run over today's trip and going and returns after 21 days from draw 11.
    DATA: model 2.2% | style Midfield (led 4% of runs) | runs in data 15 | last 3: 29 Aug Curragh Flat 6f Yielding 19/19; 10 Sep Laytown Flat 7f Standard 5/10; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/13 fig 62
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 62, 9 lb below field average; Official rating 61, 10 lb below field average
- Isambard Kingdom (hrs_52054205) | 3yo G | 123lb | OR 63 | draw 7 | jockey Declan McDonogh | trainer Denis Gerard Hogan (14d 2/13) | headgear - | last run 457 days | form 55127- | MARKET 1.6% | 09:00 median 34.00 | Matchbook 100.00
    comment: A win three starts back and a second two runs ago, plus experience over today's trip, offer some mitigation from stall 7.
    DATA: model 4.5% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 63, 8 lb below field average; Returns from a 457-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Andaman Fifty (hrs_55303801) | 3yo F | 129lb | OR 69 | draw 13 | jockey Wayne Lordan | trainer Miss Natalia Lupini (14d 2/11) | headgear - | last run 21 days | form 2599 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 120.00
    comment: Andaman Fifty has been beaten into ninth in her last two outings, though a second four starts back shows she has more to offer, and she's fresh enough after 21 days off.
    DATA: model 4.3% | style Held up (led 3% of runs) | runs in data 4 | last 3: 24 Jul Cork Flat 6f Good To Firm 5/13; 18 Aug Roscommon Flat 7.5f Good To Yielding 9/15; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 9/13 fig 61
    DATA against: Best recent form figure 61, 10 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights)

## 5:50 Dundalk (AW) | race_id rac_32308026283 | ML Quinn Construction Ltd Handicap (Div II)
Flat |  | 7f | going Standard | AW | 14 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Moyassr, Time Bender). A fair, even gallop is most likely.
- Goal Exceeded (hrs_36387393) | 5yo G | 137lb | OR 77 | draw 14 | jockey Declan McDonogh | trainer Adrian McGuinness (14d 2/17) | headgear t | last run 2 days | form 160034 | MARKET 15.2% | 09:00 median 5.50 | Matchbook 5.40 | CHECK (skip line 5.22)
    comment: Goal Exceeded was a fourth last time out and a third two starts back, so he's in decent heart, though a quick return after just two days and a lone win six starts back temper the appeal.
    DATA: model 10.7% | style Held up (led 4% of runs) | runs in data 12 | last 3: 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 20/25 fig 64; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 3/12 fig 78; 16 Dec Dundalk (AW) (IRE) Flat 7f Standard 4/8 fig 78
    DATA for: Best recent form figure 78, 5 lb above field average; Has won at this trip or further
- Go Out (hrs_50282106) | 4yo G | 130lb | OR 70 | draw 9 | jockey Colin Keane | trainer Daniel James Murphy (14d 0/4) | headgear tp | last run 16 days | form 021322 | MARKET 15.2% | 09:00 median 4.50 | Matchbook 6.60
    comment: He has run over today's trip and going and is fit after 16 days, which is in his favour.
    DATA: model 8.9% | style Held up (led 5% of runs) | runs in data 19 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 68; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 2/13 fig 69; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 70
    DATA for: Has won at this trip or further; Good recent finishing positions
- Bishopton (hrs_43826930) | 4yo G | 137lb | OR 77 | draw 12 | jockey Ben Coen | trainer Miss Natalia Lupini (14d 2/11) | headgear - | last run 7 days | form 650550 | MARKET 12.6% | 09:00 median 6.50 | Matchbook 6.80
    comment: Bishopton is yet to win in his last six starts, with fifth-place finishes two, three and five runs back, and he returned quickly, only seven days after his latest unplaced effort.
    DATA: model 11.4% | style Midfield (led 8% of runs) | runs in data 9 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 83; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 77; 11 Dec Dundalk (AW) (IRE) Flat 6f Standard 10/13 fig 68
    DATA for: Best recent form figure 83, 10 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further
- Mehman (hrs_24287914) | 7yo G | 136lb | OR 76 | draw 2 | jockey W. J. Lee | trainer Denis Gerard Hogan (14d 2/13) | headgear b | last run 16 days | form 735182 | MARKET 10.5% | 09:00 median 7.50 | Matchbook 8.60
    comment: Mehman steps up after a second last time out, 16 days ago, and has run over today's trip and going, but an eighth two starts back and a mixed six-run record show his inconsistency.
    DATA: model 8.3% | style Held up (led 5% of runs) | runs in data 18 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 79; 30 Oct Dundalk (AW) (IRE) Flat 6f Standard 8/8 fig 61; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 81
    DATA for: Best recent form figure 81, 8 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions
    DATA against: Aged 7, older than most of this field
- Moyassr (hrs_36738751) | 5yo G | 134lb | OR 74 | draw 4 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 2/17) | headgear t | last run 16 days | form 260841 | MARKET 9.5% | 09:00 median 8.50 | Matchbook 9.40
    DATA: model 9.0% | style Leader (led 38% of runs) | runs in data 20 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 8/14 fig 64; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/13 fig 69; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 72
    DATA for: Has won at this trip or further
- Watch Tower (hrs_55061706) | 3yo G | 138lb | OR 78 | draw 1 | jockey Shane Foley | trainer Derek McCormack (14d 0/1) | headgear p (1st time) | last run 149 days | form 22-418 | MARKET 8.4% | 09:00 median 10.00 | Matchbook 10.50
    comment: The main risk is a 149-day absence after an eighth last time out.
    DATA: model 7.6% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 19 Jun Limerick Flat 7f Soft 4/6; 9 Jul Leopardstown Flat 7.2f Good 1/10; 22 Jul Naas Flat 7f Good 8/8
    DATA for: Has won at this trip or further; First-time headgear
    DATA against: Returns from a 149-day break
- Brewing (hrs_32597908) | 7yo G | 126lb | OR 66 | draw 5 | jockey Wayne Lordan | trainer Kevin Thomas Coleman (14d 0/3) | headgear p | last run 16 days | form 940006 | MARKET 6.2% | 09:00 median 12.00 | Matchbook 16.00
    comment: Winless in his last six, Brewing was sixth last time out 16 days ago and unplaced in three runs before that, so he is hard to fancy.
    DATA: model 2.9% | style Held up (led 5% of runs) | runs in data 11 | last 3: 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 10/10 fig 57; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 14/14 fig 46; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 64
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 64, 9 lb below field average; Official rating 66, 7 lb below field average; Poor recent finishing positions; Aged 7, older than most of this field
- Carrigans Grove (hrs_42912933) | 5yo M | 121lb | OR 61 | draw 13 | jockey Robyn Donaghue-Leahy(7) | trainer Patrick J Flynn (14d 1/1) | headgear b | last run 21 days | form 345152 | MARKET 4.5% | 09:00 median 17.00 | Matchbook 22.00
    comment: Carrigans Grove was second last time out, and she won three starts back, with 21 days since that run and experience of today's trip and going.
    DATA: model 5.8% | style Midfield (led 8% of runs) | runs in data 12 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 1/13 fig 63; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 60; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 2/13 fig 66
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 12 lb less than average
    DATA against: Best recent form figure 66, 7 lb below field average; Official rating 61, 12 lb below field average
- Coincidental Glory (hrs_54842501) | 3yo G | 134lb | OR 74 | draw 3 | jockey Camillus Byrne(7) | trainer Adrian McGuinness (14d 2/17) | headgear v | last run 23 days | form 231410 | MARKET 4.1% | 09:00 median 17.00 | Matchbook 27.00
    comment: Coincidental Glory won two and four starts back and was placed in the two runs before that, but he was unplaced last time out, and he returns 23 days later.
    DATA: model 7.4% | style Held up (led 8% of runs) | runs in data 19 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 4/9 fig 63; 11 Nov Dundalk (AW) (IRE) Flat 5f Standard 1/13 fig 77; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 10/13 fig 65
- Phantom Watch (hrs_54178565) | 3yo G | 134lb | OR 74 | draw 6 | jockey Patrick McGettigan(5) | trainer P Sweeney (14d 0/0) | headgear - | last run 57 days | form 125246 | MARKET 3.8% | 09:00 median 17.00 | Matchbook 30.00
    comment: Phantom Watch has run over today's trip and going, and was a second three starts back, but he has finished a sixth last time out and a fourth two starts back after 57 days off.
    DATA: model 6.7% | style Held up (led 5% of runs) | runs in data 7 | last 3: 14 Sep Windsor Flat 8.1f Good To Soft 2/12; 1 Oct Nottingham Flat 8.3f Good 4/9; 22 Oct Newmarket Flat 10f Soft 6/9 fig 72
    DATA for: Has won at this trip or further
- Jungle Ruler (hrs_57622159) | 3yo G | 140lb | OR 80 | draw 7 | jockey Siobhan Rutledge | trainer John McConnell (14d 2/23) | headgear - | last run 64 days | form 432760 | MARKET 3.0% | 09:00 median 21.00 | Matchbook 44.00
    comment: Jungle Ruler has been without a win in his last six starts, though a second four starts back and a third five back show he can get involved, and he has run over today's trip and going. Fading to a sixth and a seventh since, plus 64 days off, keeps him in the midfield pack from stall seven.
    DATA: model 6.7% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 5 Sep Haydock Flat 8f Soft 7/12; 27 Sep Epsom Downs Flat 8.5f Good 6/8; 15 Oct Southwell (AW) Flat 8f Standard 11/11 fig 58
    DATA for: Official rating 80, 7 lb above field average
    DATA against: Best recent form figure 58, 15 lb below field average; Recent figures 22 lb below its current mark (looks high in the weights); Last-run finishing speed -4.7% vs that field (faded); Poor recent finishing positions; Carries 7 lb more than average
- Alfred Tennyson (hrs_40918633) | 4yo G | 133lb | OR 73 | draw 11 | jockey Mel Sheridan(7) | trainer Denis Gerard Hogan (14d 2/13) | headgear tb | last run 14 days | form 315827 | MARKET 2.9% | 09:00 median 21.00 | Matchbook 48.00
    comment: Alfred Tennyson is fresh enough after 14 days off, and he has run over today's trip and going, with a second two starts back and a win five starts back in his last six outings.
    DATA: model 4.4% | style Midfield (led 4% of runs) | runs in data 17 | last 3: 27 Aug Navan Flat 5.8f Good 8/9; 10 Sep Laytown Flat 7f Standard 2/10; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 7/9 fig 65
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 65, 8 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights)
- Time Bender (hrs_54842592) | 3yo G | 130lb | OR 70 | draw 8 | jockey Robert Whearty | trainer William Durkan (14d 1/3) | headgear - | last run 16 days | form 6-5808 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 38.00
    comment: The risk is a run of finishes outside the first four.
    DATA: model 3.4% | style Leader (led 54% of runs) | runs in data 4 | last 3: 29 Jul Galway Flat 8.6f Good 8/11; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 10/14 fig 70; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 8/14 fig 82
    DATA for: Best recent form figure 82, 9 lb above field average; Recent figures 12 lb above its current mark (looks well handicapped)
    DATA against: Poor recent finishing positions
- Kullazain (hrs_44481318) | 4yo G | 138lb | OR 78 | draw 10 | jockey J M Sheridan | trainer Denis Gerard Hogan (14d 2/13) | headgear - | last run 7 days | form 376800 | MARKET 1.4% | 09:00 median 34.00 | Matchbook 180.00
    comment: The main risk is a poor recent run of form, with just a third six starts back to show for his last six outings.
    DATA: model 6.9% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 19 Oct Wolverhampton (AW) Flat 6f Standard 8/12 fig 82; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/12 fig 62; 11 Dec Dundalk (AW) (IRE) Flat 6f Standard 13/13 fig 65
    DATA for: Best recent form figure 82, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Poor recent finishing positions

## 6:20 Dundalk (AW) | race_id rac_32308028220 | EIS - Equine International Shipping Maiden
Flat |  | 1m | going Standard | AW | 17 runners | rating band - | age 3yo+
DATA pace: Lone leader - Fleur De Provence is the only habitual front-runner and may be allowed an easy lead.
- Poker (hrs_56218596) | 3yo C | 134lb | OR 80 | draw 15 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 3/6) | headgear - | last run 132 days | form 2-2089 | MARKET 15.1% | 09:00 median 5.50 | Matchbook 4.50 | CHECK (skip line 5.22)
    DATA: model 4.2% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 25 Apr Haydock Flat 11.8f Good To Firm 2/4; 6 Jun Epsom Downs Flat 12f Soft 13/13; 9 Jul Doncaster Flat 11.9f Good To Firm 8/8
    DATA for: Official rating 80, 7 lb above field average; Trainer 50% wins (3/6), last 14 days
    DATA against: Last-run finishing speed -5.0% vs that field (faded); Returns from a 132-day break
- Three Graces (hrs_17397250122) | 3yo F | 129lb | OR - | draw 5 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 4/19) | headgear t (1st time) | last run - days | form - | MARKET 13.3% | 09:00 median 5.00 | Matchbook 7.00
    DATA: model 3.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (4/19), last 14 days; First-time headgear
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- My Shayla (hrs_65869468) | 3yo F | 129lb | OR 70 | draw 6 | jockey Robbie Colgan | trainer David Marnane (14d 0/5) | headgear t | last run 9 days | form 6263 | MARKET 12.6% | 09:00 median 6.00 | Matchbook 6.40
    DATA: model 20.9% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 20 Aug Leopardstown Flat 8f Good To Yielding 2/13; 5 Sep Navan Flat 8.1f Good 6/18; 9 Dec Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 68
    DATA for: Best recent form figure 68, 9 lb above field average; Good recent finishing positions
- Wedding (hrs_54463640) | 3yo F | 129lb | OR 69 | draw 7 | jockey Wayne Lordan | trainer Aidan O'Brien (14d 0/5) | headgear - | last run 11 days | form 5672 | MARKET 10.5% | 09:00 median 7.00 | Matchbook 7.60
    DATA: model 5.4% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 10 May Leopardstown Flat 10f Good 6/10; 17 May Naas Flat 8f Good 7/8; 7 Dec Wolverhampton (AW) Flat 7f Standard 2/7 fig 63
    DATA for: Best recent form figure 63, 4 lb above field average; Last-run finishing speed +2.1% vs that field (finished strongly)
- Jeffnjoe (hrs_17395392539) | 3yo G | 134lb | OR - | draw 13 | jockey Robyn Donaghue-Leahy(7) | trainer Patrick J Flynn (14d 1/1) | headgear - | last run 14 days | form 64 | MARKET 7.1% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 5.9% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 6/9 fig 45; 4 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 4/14 fig 61
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Fleur De Provence (hrs_62677685) | 3yo F | 129lb | OR 73 | draw 2 | jockey Chris Hayes | trainer D K Weld (14d 0/2) | headgear p | last run 60 days | form 22935 | MARKET 7.0% | 09:00 median 10.00 | Matchbook 12.50
    DATA: model 8.1% | style Leader (led 38% of runs) | runs in data 5 | last 3: 4 Jun Leopardstown Flat 10f Soft To Heavy 9/12; 15 Sep Punchestown Flat 9.1f Good 3/14; 19 Oct Gowran Park (IRE) Flat 9.5f Soft 5/9 fig 53
    DATA for: Pace: may get an uncontested lead
    DATA against: Best recent form figure 53, 6 lb below field average
- Transatlantico (hrs_17394892942) | 3yo G | 134lb | OR - | draw 1 | jockey Ben Coen | trainer Miss Natalia Lupini (14d 2/11) | headgear - | last run 7 days | form 64 | MARKET 6.1% | 09:00 median 11.00 | Matchbook 14.00
    DATA: model 8.7% | style Held up (led 5% of runs) | runs in data 2 | last 3: 18 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/12 fig 66; 11 Dec Dundalk (AW) (IRE) Flat 7f Standard 4/13 fig 61
    DATA for: Best recent form figure 66, 7 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Cleasai (hrs_17396833965) | 3yo G | 134lb | OR - | draw 14 | jockey W. J. Lee | trainer Richard John O'Brien (14d 1/3) | headgear - | last run 7 days | form 5 | MARKET 5.7% | 09:00 median 12.00 | Matchbook 16.00
    DATA: model 9.5% | style Held up (led 8% of runs) | runs in data 1 | last 3: 11 Dec Dundalk (AW) (IRE) Flat 7f Standard 5/13 fig 57
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Staravina (hrs_17397248036) | 3yo F | 129lb | OR - | draw 8 | jockey Declan McDonogh | trainer Joseph Patrick O'Brien (14d 4/19) | headgear - | last run - days | form - | MARKET 4.0% | 09:00 median 19.00 | Matchbook 23.00
    DATA: model 3.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (4/19), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Heavenly Source (hrs_17397245950) | 3yo F | 129lb | OR - | draw 11 | jockey Mohammed Tabti(5) | trainer Joseph Patrick O'Brien (14d 4/19) | headgear - | last run - days | form - | MARKET 3.9% | 09:00 median 21.00 | Matchbook 21.00
    DATA: model 3.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 21% wins (4/19), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- All About Noa (hrs_17394889813) | 3yo F | 129lb | OR - | draw 10 | jockey James Ryan | trainer Jack W Davison (14d 0/0) | headgear - | last run 44 days | form 5 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 27.00
    DATA: model 3.5% | style Unknown | runs in data 1 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/8 fig 59
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- The Kelvin (hrs_17397249079) | 3yo G | 134lb | OR - | draw 4 | jockey Robert Whearty | trainer Paul W Flynn (14d 0/7) | headgear - | last run - days | form - | MARKET 2.7% | 09:00 median 34.00 | Matchbook 30.00
    DATA: model 3.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Jabuti (hrs_17397246993) | 3yo G | 134lb | OR - | draw 12 | jockey Leigh Roche | trainer Robson De Aguiar (14d 3/6) | headgear - | last run - days | form - | MARKET 2.5% | 09:00 median 34.00 | Matchbook 36.00
    DATA: model 3.9% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Trainer 50% wins (3/6), last 14 days
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Marasi Bay (hrs_63034097) | 3yo G | 134lb | OR - | draw 3 | jockey Luke McAteer | trainer Anthony McCann (14d 1/5) | headgear t (1st time) | last run 265 days | form 7 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 46.00
    DATA: model 2.3% | style Held up (led 8% of runs) | runs in data 1 | last 3: 28 Mar Doncaster Flat 10.2f Good To Soft 7/9
    DATA for: Trainer 20% wins (1/5), last 14 days; First-time headgear
    DATA against: Returns from a 265-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Monodora (hrs_17395965146) | 3yo F | 129lb | OR - | draw 9 | jockey  | trainer Mark Fahey (14d 0/8) | headgear - | last run 23 days | form 8 | MARKET 1.8% | 09:00 median 34.00 | Matchbook 65.00
    DATA: model 5.3% | style Unknown | runs in data 1 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 8/14 fig 62
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Lightly raced: 1 run in our data, so the model has little to go on
- Yolanda Be Cool (hrs_17395966189) | 3yo F | 129lb | OR - | draw 17 | jockey  | trainer Andrew Slattery (14d 3/13) | headgear - | last run 23 days | form 0 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 90.00
    DATA: model 3.1% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 13/14
    DATA for: Trainer 23% wins (3/13), last 14 days
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Ferreshana (hrs_17395281981) | 3yo F | 129lb | OR - | draw 16 | jockey  | trainer Daniel James Murphy (14d 0/4) | headgear p (1st time) | last run 23 days | form 00 | MARKET 1.1% | 09:00 median 81.00 | Matchbook 95.00
    DATA: model 3.4% | style Held up (led 8% of runs) | runs in data 2 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 10/13 fig 36; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 12/14 fig 39
    DATA for: First-time headgear
    DATA against: Best recent form figure 39, 20 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 6:50 Dundalk (AW) | race_id rac_32308030157 | MCM Surfacing Rated Race
Flat |  | 1m | going Standard | AW | 10 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Venosa, Nakasero). A fair, even gallop is most likely.
- Booyea (hrs_34874343) | 6yo G | 138lb | OR 86 | draw 2 | jockey W. J. Lee | trainer Thomas Gibney (14d 1/6) | headgear - | last run 14 days | form 405012 | MARKET 33.8% | 09:00 median 2.50 | Matchbook 2.64
    comment: Booyea arrives in cracking nick, second last time out and a winner two starts back, with just 14 days since that run and experience of both today's trip and the going.
    DATA: model 21.2% | style Midfield (led 5% of runs) | runs in data 10 | last 3: 18 Oct Leopardstown (IRE) Flat 8.5f Good 13/16 fig 74; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/8 fig 81; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 2/9 fig 84
    DATA for: Best recent form figure 84, 6 lb above field average; Official rating 86, 8 lb above field average; Has won at this trip or further; Good recent finishing positions
- Temperance (hrs_44721971) | 4yo F | 128lb | OR 76 | draw 10 | jockey Colin Keane | trainer Miss Kate McGivern (14d 0/0) | headgear b | last run 23 days | form 787382 | MARKET 15.7% | 09:00 median 4.50 | Matchbook 6.60
    comment: Temperance bounced back with a second last time out after an eighth, and she has run over today's trip and going before, back after 23 days.
    DATA: model 8.1% | style Held up (led 5% of runs) | runs in data 9 | last 3: 2 Oct Dundalk Flat 7f Standard 3/5; 9 Oct Dundalk Flat 8f Standard 8/13; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 2/14 fig 75
    DATA for: Good recent finishing positions
- Gavoo (hrs_52496150) | 3yo G | 126lb | OR 73 | draw 4 | jockey Declan McDonogh | trainer David Marnane (14d 0/5) | headgear - | last run 23 days | form 779730 | MARKET 10.8% | 09:00 median 8.50 | Matchbook 8.00
    comment: Gavoo is yet to win in his last six starts, with a third two starts back the pick of a modest run, but he has run over today's trip and going before and returns after 23 days.
    DATA: model 9.0% | style Held up (led 5% of runs) | runs in data 11 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 7/12 fig 67; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 78; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 10/14 fig 68
    DATA against: Official rating 73, 5 lb below field average
- Exquisite Acclaim (hrs_24907491) | 7yo G | 129lb | OR 77 | draw 1 | jockey Cillian Rowan(10) | trainer Adrian McGuinness (14d 2/17) | headgear tp | last run 14 days | form 425576 | MARKET 8.4% | 09:00 median 9.00 | Matchbook 13.00
    comment: The main risk is a winless run, with a sixth last time out and a seventh the start before.
    DATA: model 8.1% | style Prominent (led 8% of runs) | runs in data 18 | last 3: 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/8 fig 76; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/14 fig 76; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 6/9 fig 71
- Pink Oxalis (hrs_37505048) | 5yo M | 137lb | OR 85 | draw 5 | jockey Reese Holohan(5) | trainer Stephen Thorne (14d 0/0) | headgear b | last run 42 days | form 566540 | MARKET 8.1% | 09:00 median 11.00 | Matchbook 11.50
    comment: Pink Oxalis has been consistent without a win, finishing fifth, sixth, sixth, fifth and a fourth two starts back, and she has run over today's trip and going before.
    DATA: model 12.1% | style Held up (led 5% of runs) | runs in data 12 | last 3: 7 Oct Navan Flat 8.2f Yielding 5/9; 18 Oct Leopardstown (IRE) Flat 8.5f Good 4/16 fig 82; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 11/14 fig 86
    DATA for: Best recent form figure 86, 8 lb above field average; Official rating 85, 7 lb above field average
- Venosa (hrs_54178432) | 3yo F | 134lb | OR 83 | draw 6 | jockey Wayne Lordan | trainer Aidan O'Brien (14d 0/5) | headgear - | last run 137 days | form 83-067 | MARKET 7.0% | 09:00 median 11.00 | Matchbook 15.50
    comment: Venosa has been without a win in her last five starts, with a seventh last time out and a third four starts back her best finish, and she returns after 137 days off.
    DATA: model 6.0% | style Leader (led 72% of runs) | runs in data 2 | last 3: 10 Jul Newmarket Flat 8f Good To Firm 6/7; 3 Aug Naas Flat 8f Good 7/17
    DATA against: Returns from a 137-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Howyoulikethat (hrs_23119621) | 9yo G | 128lb | OR 76 | draw 3 | jockey Chris Hayes | trainer Miss Hilary McLoughlin (14d 0/2) | headgear - | last run 14 days | form 730945 | MARKET 6.0% | 09:00 median 15.00 | Matchbook 16.50
    comment: The risk is plain: he's yet to win in his last six starts.
    DATA: model 7.6% | style Held up (led 4% of runs) | runs in data 8 | last 3: 9 Aug Curragh Flat 8f Good To Firm 9/10; 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 4/12 fig 74; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 5/9 fig 68
    DATA against: Best recent form figure 74, 4 lb below field average; Aged 9, older than most of this field
- Spodo Komodo (hrs_51056362) | 4yo G | 127lb | OR 73 | draw 9 | jockey Nathan Crosse | trainer John James Feane (14d 0/2) | headgear - | last run 16 days | form 074096 | MARKET 4.0% | 09:00 median 21.00 | Matchbook 25.00
    comment: He has run over today's trip and going and is fit enough after 16 days, but that is about all he has going for him.
    DATA: model 6.0% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 20 Oct Curragh (IRE) Flat 6f Yielding 11/17 fig 67; 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 9/25 fig 74; 2 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 6/9 fig 66
    DATA against: Best recent form figure 74, 4 lb below field average; Official rating 73, 5 lb below field average; Poor recent finishing positions
- Nakasero (hrs_36823990) | 5yo G | 128lb | OR 76 | draw 8 | jockey Adam Grant(7) | trainer Henry de Bromhead (14d 3/34) | headgear t | last run 84 days | form 889270 | MARKET 3.2% | 09:00 median 29.00 | Matchbook 30.00
    comment: Nakasero is winless in his last six, with an eighth, an eighth and a ninth before a second three starts back, and he returned a seventh and an unplaced run last time, so he is hard to fancy after 84 days off.
    DATA: model 8.3% | style Leader (led 54% of runs) | runs in data 7 | last 3: 3 Aug Naas Flat 10.8f Good 2/11; 18 Sep Dundalk Flat 12f Standard 7/10; 25 Sep Dundalk Flat 10.7f Standard 14/14
    DATA against: Last-run finishing speed -5.7% vs that field (faded)
- Lough Leane (hrs_32808748) | 6yo G | 128lb | OR 76 | draw 7 | jockey Nina Doherty(10) | trainer Maurice Andrew Ahern (14d 0/0) | headgear tv | last run 84 days | form 064120 | MARKET 3.0% | 09:00 median 29.00 | Matchbook 34.00
    comment: Lough Leane was unplaced last time out after a second two starts back and a win three starts back, and he now returns from 84 days off, which is hard to ignore.
    DATA: model 13.4% | style Midfield (led 3% of runs) | runs in data 10 | last 3: 4 Sep Down Royal Flat 10.7f Good 1/14; 16 Sep Clonmel Flat 9.8f Yielding 2/9; 25 Sep Dundalk Flat 10.7f Standard 11/14
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Last-run finishing speed -2.2% vs that field (faded)

## 7:25 Dundalk (AW) | race_id rac_32308032094 | Deeside Décor Handicap
Flat |  | 1m4f | going Standard | AW | 16 runners | rating band 0-60 | age 3yo+
DATA pace: Lone leader - Tintinabulla is the only habitual front-runner and may be allowed an easy lead.
- Spy (hrs_27027315) | 7yo G | 140lb | OR 58 | draw 13 | jockey Ben Coen | trainer Charles Byrnes (14d 0/10) | headgear v | last run 59 days | form 61-054 | MARKET 15.1% | 09:00 median 4.50 | Matchbook 5.20 | CHECK (skip line 4.27)
    comment: Spy brings a winner four starts back and a fourth last time out, and he has run over today's trip and going before.
    DATA: model 10.1% | style Held up (led 4% of runs) | runs in data 7 | last 3: 18 Aug Roscommon Flat 12.2f Good To Yielding 15/16; 4 Sep Down Royal Flat 12.9f Good 5/12; 20 Oct Curragh (IRE) Flat 10f Yielding 4/24 fig 59
    DATA for: Best recent form figure 59, 14 lb above field average; Official rating 58, 9 lb above field average
    DATA against: Trainer 0 wins from 10 runs, last 14 days; Carries 10 lb more than average
- Prada's World (hrs_45007403) | 4yo F | 133lb | OR 51 | draw 8 | jockey Shane B Kelly | trainer Noel C. Kelly (14d 0/6) | headgear p | last run 30 days | form 0-0425 | MARKET 14.9% | 09:00 median 4.33 | Matchbook 6.20
    comment: Prada's World is winless in her last five but showed some form with a second two starts back, and she was fifth last time out 30 days ago.
    DATA: model 9.5% | style Midfield (led 5% of runs) | runs in data 4 | last 3: 8 Oct Thurles Flat 8.3f Yielding 4/14; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 2/14 fig 55; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/13 fig 50
    DATA for: Best recent form figure 55, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
- Connova (hrs_52267831) | 3yo F | 131lb | OR 53 | draw 17 | jockey Robbie Colgan | trainer Ms Sheila Lavery (14d 0/3) | headgear - | last run 14 days | form 423841 | MARKET 14.3% | 09:00 median 5.00 | Matchbook 5.20
    comment: Fresh from a win last time out and back after just 14 days, Connova has run over today's trip and going, though she's mixed it with a fourth two starts back and an eighth three starts back.
    DATA: model 10.8% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 7 Oct Navan Flat 10.1f Yielding 8/16; 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 4/14 fig 45; 4 Dec Dundalk (AW) (IRE) Flat 12f Standard 1/14 fig 48
    DATA for: Has won at this trip or further
- Captain Hanley (hrs_47064955) | 6yo G | 130lb | OR 48 | draw 7 | jockey Colin Keane | trainer Eamonn O'Connell (14d 0/1) | headgear tp | last run 9 days | form 256473 | MARKET 11.6% | 09:00 median 5.50 | Matchbook 7.40
    comment: Captain Hanley showed up well when third last time out and is back quickly after nine days, having run over today's trip and going, but he is yet to win in his last six starts and a seventh two starts back shows his inconsistency. Carrying 130 lb off 48, he looks a midfield sort.
    DATA: model 6.8% | style Held up (led 3% of runs) | runs in data 14 | last 3: 16 Aug Tramore Hurdle 16.6f Good To Yielding 5/8; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 7/14 fig 46; 9 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 3/12 fig 47
- Syosset (hrs_44450707) | 5yo G | 141lb | OR 59 | draw 14 | jockey Nicola Burns(5) | trainer John McConnell (14d 2/23) | headgear - | last run 9 days | form 3-7001 | MARKET 8.0% | 09:00 median 8.00 | Matchbook 11.50
    comment: Won last time out just nine days ago, so Syosset arrives fresh and in form, and he has run over today's trip and going before.
    DATA: model 11.1% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 18 Sep Dundalk Flat 10.7f Standard 11/14; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 11/13 fig 39; 9 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 1/13 fig 57
    DATA for: Best recent form figure 57, 12 lb above field average; Official rating 59, 10 lb above field average
    DATA against: Carries 12 lb more than average
- Not Even Maybe (hrs_31287669) | 6yo M | 123lb | OR 41 | draw 11 | jockey Declan McDonogh | trainer William Delahunty (14d 0/3) | headgear - | last run 14 days | form 94-653 | MARKET 7.2% | 09:00 median 10.00 | Matchbook 10.50
    comment: Winless in her last five, Not Even Maybe is hard to fancy, though a third last time out, just 14 days ago, shows some promise, and she has run over today's trip and going before.
    DATA: model 4.6% | style Held up (led 4% of runs) | runs in data 3 | last 3: 13 Feb Dundalk Flat 10.7f Standard 6/11; 20 Feb Dundalk Flat 10.7f Standard 5/14; 4 Dec Dundalk (AW) (IRE) Flat 12f Standard 3/14 fig 39
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 39, 6 lb below field average; Official rating 41, 8 lb below field average
- Without Love (hrs_57654135) | 4yo G | 129lb | OR 47 | draw 6 | jockey  | trainer Cian Hughes (14d 0/3) | headgear - | last run 91 days | form 226866 | MARKET 6.9% | 09:00 median 9.50 | Matchbook 13.50
    comment: Without Love has been in the frame twice, a second five and six starts back, but he has finished sixth, sixth and eighth in his last three outings and is yet to win in recent form.
    DATA: model 5.3% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 27 Aug Navan Flat 14f Good 8/22; 4 Sep Down Royal Flat 12.9f Good 6/12; 18 Sep Dundalk Flat 10.7f Standard 6/14
    DATA against: Poor recent finishing positions; Returns from a 91-day break
- Legato (hrs_17391875543) | 3yo G | 126lb | OR 48 | draw 1 | jockey Wesley Joyce | trainer Michael Mulvany (14d 1/11) | headgear - | last run 9 days | form 00994 | MARKET 3.6% | 09:00 median 19.00 | Matchbook 23.00
    comment: Legato is winless in his last five and was only a ninth twice before a fourth last time out, so he is hard to fancy at 126 lb off an official mark of 48.
    DATA: model 6.5% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 10 Oct Naas Flat 8f Soft 9/13; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 9/13 fig 34; 9 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 4/12 fig 47
- Doctor Grace (hrs_31188206) | 6yo M | 136lb | OR 54 | draw 4 | jockey Camillus Byrne(7) | trainer Adrian McGuinness (14d 2/17) | headgear v | last run 9 days | form 041388 | MARKET 3.5% | 09:00 median 17.00 | Matchbook 29.00
    comment: The risk is two eighth-place finishes in her last two outings, though she is back quickly after nine days.
    DATA: model 8.5% | style Held up (led 5% of runs) | runs in data 21 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 3/14 fig 57; 4 Dec Dundalk (AW) (IRE) Flat 12f Standard 8/14 fig 47; 9 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 8/13 fig 46
    DATA for: Best recent form figure 57, 12 lb above field average; Official rating 54, 5 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- Ms Messi (hrs_41565545) | 5yo M | 133lb | OR 51 | draw 10 | jockey  | trainer Paul W Flynn (14d 0/7) | headgear - | last run 71 days | form 80-300 | MARKET 3.5% | 09:00 median 15.00 | Matchbook 34.00
    comment: Ms Messi is winless in her last five, with a third three starts back her best effort and two unplaced runs since, while 71 days off is a concern.
    DATA: model 7.9% | style Held up (led 5% of runs) | runs in data 3 | last 3: 7 Aug Gowran Park Flat 12.5f Good 3/9; 27 Aug Navan Flat 14f Good 12/22; 8 Oct Thurles Flat 12.7f Yielding 10/14
    DATA against: Last-run finishing speed -2.2% vs that field (faded)
- Queen Of Astolat (hrs_57654373) | 3yo F | 126lb | OR 48 | draw 5 | jockey Mel Sheridan(7) | trainer Denis Gerard Hogan (14d 2/13) | headgear p | last run 23 days | form 607306 | MARKET 3.0% | 09:00 median 21.00 | Matchbook 36.00
    comment: Queen Of Astolat was sixth last time out and is winless in her last six, though a third three starts back shows she can pick up a cheque, and she has run over today's trip and going before.
    DATA: model 1.9% | style Midfield (led 4% of runs) | runs in data 11 | last 3: 12 Oct Roscommon Flat 12.2f Soft 11/16; 9 Nov Punchestown (IRE) Hurdle 16f Good To Yielding 8/10; 25 Nov Dundalk (AW) (IRE) Flat 16f Standard 6/14 fig 44
    DATA against: Poor recent finishing positions
- Tintinabulla (hrs_64073205) | 3yo F | 124lb | OR 46 | draw 12 | jockey Siobhan Rutledge | trainer Ms Sheila Lavery (14d 0/3) | headgear t | last run 28 days | form 870430 | MARKET 2.2% | 09:00 median 29.00 | Matchbook 44.00
    comment: Tintinabulla is hard to fancy, unplaced last time out and winless in her last six, with a third two starts back her only finish in the frame.
    DATA: model 5.3% | style Prominent (led 43% of runs) | runs in data 7 | last 3: 31 Aug Roscommon Flat 12.1f Good To Yielding 4/16; 1 Oct Bellewstown Flat 12.3f Soft To Heavy 3/11; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 11/14 fig 26
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 26, 19 lb below field average; Recent figures 20 lb below its current mark (looks high in the weights); Last-run finishing speed -3.7% vs that field (faded)
- Desert Friend (hrs_15441307) | 10yo G | 129lb | OR 47 | draw 16 | jockey Conor Cusack(7) | trainer P J F Murphy (14d 0/1) | headgear t | last run 58 days | form 044050 | MARKET 2.0% | 09:00 median 29.00 | Matchbook 55.00
    comment: Desert Friend has been winless in his last six, with a fifth two starts back and two fourths the best of it, and he returns after 58 days off.
    DATA: model 3.6% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 27 Aug Navan Flat 14f Good 16/22; 8 Oct Thurles Flat 12.7f Yielding 5/14; 21 Oct Navan (IRE) Flat 14f Yielding 11/23 fig 35
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 35, 10 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Aged 10, older than most of this field
- Sir Trancealot (hrs_63069671) | 3yo G | 128lb | OR 50 | draw 2 | jockey Luke McAteer | trainer Noel C. Kelly (14d 0/6) | headgear - | last run 14 days | form 350060 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 48.00
    comment: The risk is a poor recent book, with only a third six starts back to show in his last six outings.
    DATA: model 4.2% | style Midfield (led 3% of runs) | runs in data 9 | last 3: 31 Aug Roscommon Flat 12.1f Good To Yielding 13/16; 1 Oct Bellewstown Flat 12.3f Soft To Heavy 6/11; 4 Dec Dundalk (AW) (IRE) Flat 12f Standard 10/14 fig 42
    DATA against: Recent figures 8 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Quinchy Lady (hrs_64847440) | 3yo F | 121lb | OR 43 | draw 3 | jockey Chris Hayes | trainer John McConnell (14d 2/23) | headgear - | last run 35 days | form 007009 | MARKET 1.2% | 09:00 median 41.00 | Matchbook 120.00
    comment: Quinchy Lady is hard to fancy, having finished ninth last time out and yet to win in her last six starts, with nothing better than a seventh four starts back.
    DATA: model 1.0% | style Held up (led 8% of runs) | runs in data 6 | last 3: 4 Sep Down Royal Flat 12.9f Good 11/13; 8 Oct Thurles Flat 12.7f Yielding 11/14; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 9/10 fig 35
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 35, 10 lb below field average; Recent figures 8 lb below its current mark (looks high in the weights); Official rating 43, 6 lb below field average; Poor recent finishing positions
- Futurum Regem (hrs_14995246) | 10yo G | 122lb | OR 40 | draw 15 | jockey  | trainer Hugh Paul Finegan (14d 0/0) | headgear - | last run 15 days | form 80900- | MARKET 1.0% | 09:00 median 41.00 | Matchbook 200.00
    comment: Futurum Regem is hard to fancy, unplaced last time and again two starts back, with a ninth three starts back and an eighth five starts back, and he is winless in his last five. In his favour, he ran just 15 days ago and has experience of today's trip and going, while 122 lb off an official 40 is not demanding.
    DATA: model 3.0% | style Held up (led 4% of runs) | runs in data 3 | last 3: 10 Nov Fairyhouse (IRE) Hurdle 20.5f Good To Yielding 8/11 fig 83; 19 Nov Thurles (IRE) Hurdle 20f Good 10/13 fig 88; 3 Dec Thurles (IRE) Chase 21.5f Good 9/16
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 40, 9 lb below field average; Last-run finishing speed -4.8% vs that field (faded); Poor recent finishing positions; Aged 10, older than most of this field

## 8:00 Dundalk (AW) | race_id rac_32308034031 | PrivateSickPay.co.uk - The UK's Personal Sick Pay Handicap
Flat |  | 1m2f150y | going Standard | AW | 8 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Serenity Blue (hrs_46295816) | 4yo G | 140lb | OR 93 | draw 8 | jockey Cillian Rowan(10) | trainer Adrian McGuinness (14d 2/17) | headgear - | last run 14 days | form 441431 | MARKET 21.9% | 09:00 median 3.75 | Matchbook 4.20 | CHECK (skip line 3.56)
    comment: Winner last time out and again four starts back, Serenity Blue is in cracking nick after just 14 days, and he has run over today's trip and going before; the one concern is a 140 lb burden from draw eight.
    DATA: model 22.3% | style Prominent (led 38% of runs) | runs in data 9 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 12f Standard 4/9 fig 84; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 3/10 fig 86; 4 Dec Dundalk (AW) (IRE) Flat 12f Standard 1/6 fig 89
    DATA for: Best recent form figure 89, 7 lb above field average; Official rating 93, 10 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 11 lb more than average
- Star Harbour (hrs_23500323) | 8yo G | 135lb | OR 88 | draw 4 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 2/17) | headgear v | last run 14 days | form 300222 | MARKET 19.6% | 09:00 median 4.33 | Matchbook 4.70
    comment: He has run over today's trip and going, though he is yet to win in his last six starts.
    DATA: model 16.5% | style Midfield (led 5% of runs) | runs in data 15 | last 3: 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 2/10 fig 87; 27 Nov Dundalk (AW) (IRE) Flat 16f Standard 2/9 fig 87; 4 Dec Dundalk (AW) (IRE) Flat 12f Standard 2/6 fig 88
    DATA for: Best recent form figure 88, 6 lb above field average; Official rating 88, 5 lb above field average; Good recent finishing positions
    DATA against: Carries 6 lb more than average; Aged 8, older than most of this field
- Son Of Beauty (hrs_59862467) | 3yo G | 126lb | OR 82 | draw 2 | jockey Reese Holohan(5) | trainer Stephen Thorne (14d 0/0) | headgear - | last run 14 days | form 533514 | MARKET 13.9% | 09:00 median 6.00 | Matchbook 6.60
    comment: The main risk is a modest strike rate, with just one win in his last six starts.
    DATA: model 11.4% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 18 Oct Leopardstown (IRE) Flat 8.5f Good 5/16 fig 77; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 1/14 fig 86; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 4/9 fig 78
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped)
- Ohailbhic (hrs_38632832) | 5yo G | 124lb | OR 77 | draw 3 | jockey Gavin Ryan | trainer John James Feane (14d 0/2) | headgear - | last run 16 days | form 176741 | MARKET 10.2% | 09:00 median 9.00 | Matchbook 8.80
    comment: Fresh enough after 16 days, he's hard to fancy from stall three.
    DATA: model 6.2% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 9 Oct Dundalk Flat 8f Standard 7/13; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 4/12 fig 72; 2 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 1/9 fig 73
    DATA for: Has won at this trip or further; Carries 5 lb less than average
    DATA against: Best recent form figure 73, 9 lb below field average; Official rating 77, 6 lb below field average
- Flying Fortress (hrs_43951047) | 4yo G | 126lb | OR 79 | draw 6 | jockey Camillus Byrne(7) | trainer Gavin Cromwell (14d 1/45) | headgear b | last run 21 days | form 400413 | MARKET 9.8% | 09:00 median 9.00 | Matchbook 9.40
    comment: Flying Fortress arrives in decent shape, third last time out and a winner two starts back, and he has run over today's trip and going before, though the yard's 1/45 record in the last 14 days is a worry.
    DATA: model 11.3% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 4/14 fig 72; 20 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 1/13 fig 74; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 3/14 fig 78
    DATA for: Has won at this trip or further; Good recent finishing positions
    DATA against: Best recent form figure 78, 4 lb below field average
- Letiza (hrs_34333677) | 6yo M | 122lb | OR 75 | draw 1 | jockey Declan McDonogh | trainer Andrew Slattery (14d 3/13) | headgear - | last run 23 days | form 441642 | MARKET 9.3% | 09:00 median 9.00 | Matchbook 10.50
    comment: Letiza was second last time out, 23 days ago, and has run over today's trip and going, but she has won once in her last six and was only sixth three starts back.
    DATA: model 7.4% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 11 Oct Naas Flat 10.7f Soft 6/11; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 4/10 fig 73; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 2/11 fig 76
    DATA for: Trainer 23% wins (3/13), last 14 days; Has won at this trip or further; Carries 7 lb less than average
    DATA against: Best recent form figure 76, 6 lb below field average; Official rating 75, 8 lb below field average
- Unterberg (hrs_30300004) | 7yo G | 129lb | OR 82 | draw 5 | jockey Rory Mulligan(5) | trainer Laura Hourigan (14d 0/0) | headgear - | last run 16 days | form 948672 | MARKET 8.7% | 09:00 median 8.50 | Matchbook 13.00
    comment: Unterberg bounced back with a second last time out, only 16 days ago, and has run over today's trip and going, but he's yet to win in his last six starts and a seventh and sixth before that show the inconsistency. Carrying 129 lb from draw 5, he looks a midfield sort.
    DATA: model 7.6% | style Held up (led 5% of runs) | runs in data 14 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 12f Standard 6/9 fig 79; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 7/10 fig 74; 2 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 2/9 fig 80
    DATA for: Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Thyer (hrs_36137262) | 5yo G | 132lb | OR 85 | draw 9 | jockey Nina Doherty(10) | trainer Maurice Andrew Ahern (14d 0/0) | headgear tv | last run 61 days | form 653251 | MARKET 6.6% | 09:00 median 13.00 | Matchbook 14.50
    comment: Thyer won last time out and has been in the frame in two of the three runs before that, a second three starts back and a third four starts back, so he arrives in good heart and has run over today's trip. The one concern is a 61-day break, which leaves a fitness question to answer.
    DATA: model 17.4% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 16 Aug Curragh Flat 10f Good 2/12; 31 Aug Roscommon Flat 12.1f Good To Yielding 5/15; 18 Oct Leopardstown (IRE) Flat 10f Good 1/15 fig 88
    DATA for: Best recent form figure 88, 6 lb above field average; Has won at this trip or further; Good recent finishing positions
