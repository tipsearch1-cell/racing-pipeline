# Card review packet: Dundalk (AW), 2026-12-04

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


## 4:55 Dundalk (AW) | race_id rac_32306620021 | Christmas Party Nights At Dundalk Stadium Handicap
Flat |  | 5f | going Standard | AW | 11 runners | rating band - | age 3yo+
DATA pace: Lone leader - Lethimfly is the only habitual front-runner and may be allowed an easy lead.
- Lethimfly (hrs_41228803) | 4yo G | 135lb | OR 75 | draw 2 | jockey Colin Keane | trainer Gerard Keane (14d 0/4) | headgear t | last run 23 days | form 000712 | MARKET 17.1% | 09:00 median 5.00 | Matchbook 5.10 | CHECK (skip line 4.75)
    comment: Lethimfly arrives in good heart after a second last time out, and a winner two starts back, having run over today's trip and going before after 23 days off.
    DATA: model 13.1% | style Leader (led 72% of runs) | runs in data 8 | last 3: 5 Sep Navan Flat 5f Good 7/18; 19 Oct Wolverhampton (AW) Flat 5f Standard 1/11 fig 75; 11 Nov Dundalk (AW) (IRE) Flat 5f Standard 2/13 fig 78
    DATA for: Best recent form figure 78, 4 lb above field average; Has won at this trip or further; Good recent finishing positions; Pace: may get an uncontested lead
- Surpass And Shine (hrs_37110843) | 5yo G | 130lb | OR 70 | draw 1 | jockey Robyn Donaghue-Leahy(7) | trainer Patrick J Flynn (14d 1/5) | headgear - | last run 14 days | form 000011 | MARKET 15.7% | 09:00 median 5.00 | Matchbook 5.90
    comment: Surpass And Shine arrives off back-to-back wins, last time out and two starts back, and has run over today's trip and going, but he was unplaced in the four runs before that.
    DATA: model 11.9% | style Prominent (led 8% of runs) | runs in data 6 | last 3: 29 Sep Cork Flat 6f Soft 10/19; 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 1/14 fig 55; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 1/14 fig 72
    DATA for: Trainer 20% wins (1/5), last 14 days; Has won at this trip or further; Good recent finishing positions
- Gerrit's Gem (hrs_37673566) | 6yo G | 135lb | OR 75 | draw 11 | jockey Nathan Crosse | trainer J G Coogan (14d 0/2) | headgear b | last run 9 days | form 402222 | MARKET 15.1% | 09:00 median 5.00 | Matchbook 6.40
    comment: Gerrit's Gem arrives fit after a run nine days ago, having finished second in each of his last four starts, and he has run over today's trip and going before. The single risk is that he remains yet to win, carrying 135 lb from draw 11.
    DATA: model 16.9% | style Prominent (led 5% of runs) | runs in data 11 | last 3: 21 Oct Navan (IRE) Flat 5f Yielding 2/8 fig 75; 1 Nov Curragh (IRE) Flat 5f Yielding To Soft 2/13 fig 76; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 2/13 fig 78
    DATA for: Best recent form figure 78, 4 lb above field average; Last-run finishing speed +2.2% vs that field (finished strongly); Good recent finishing positions
- Collective Power (hrs_21714882) | 8yo G | 136lb | OR 76 | draw 10 | jockey Patrick McGettigan(5) | trainer Edward Lynam (14d 0/2) | headgear - | last run 9 days | form 538253 | MARKET 10.5% | 09:00 median 8.00 | Matchbook 8.60
    comment: Collective Power arrives in good heart after a third last time out just nine days ago, and he has also been second, in a run three starts back, with experience of today's trip and going.
    DATA: model 12.9% | style Midfield (led 5% of runs) | runs in data 11 | last 3: 10 Sep Laytown Flat 6f Standard 2/10; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/9 fig 74; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 3/13 fig 78
    DATA for: Best recent form figure 78, 4 lb above field average; Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Cuban Grey (hrs_28533918) | 6yo G | 128lb | OR 68 | draw 6 | jockey Rory Mulligan(5) | trainer Patrick J McKenna (14d 0/1) | headgear - | last run 9 days | form 088085 | MARKET 9.8% | 09:00 median 8.00 | Matchbook 9.60
    comment: Cuban Grey is winless in his last six, with three eighths and a fifth last time out the best of it, so he is hard to fancy.
    DATA: model 5.5% | style Prominent (led 4% of runs) | runs in data 18 | last 3: 15 Oct Curragh (IRE) Flat 5f Soft 15/17 fig 48; 11 Nov Dundalk (AW) (IRE) Flat 5f Standard 8/13 fig 66; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 5/13 fig 70
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Best recent form figure 70, 4 lb below field average; Official rating 68, 6 lb below field average
- Prairie Girl (hrs_43417990) | 4yo F | 139lb | OR 79 | draw 5 | jockey Adam Caffrey | trainer Daniel James Murphy (14d 0/8) | headgear p | last run 93 days | form -11046 | MARKET 9.6% | 09:00 median 8.00 | Matchbook 10.00
    comment: Won twice four and five starts back, but she has slipped to a fourth two starts back and a sixth last time out, and a 93-day absence adds a fitness question.
    DATA: model 5.7% | style Midfield (led 3% of runs) | runs in data 5 | last 3: 20 Feb Dundalk Flat 6f Standard 10/10; 9 Aug Curragh Flat 5f Good To Firm 4/12; 2 Sep Navan Flat 5f Good 6/16
    DATA for: Official rating 79, 5 lb above field average; Has won at this trip or further
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 5 lb more than average; Returns from a 93-day break
- What's Enough (hrs_17393013456) | 4yo G | 130lb | OR 70 | draw 4 | jockey Luke McAteer | trainer Patrick T Foley (14d 0/8) | headgear - | last run 16 days | form 3623 | MARKET 6.4% | 09:00 median 13.00 | Matchbook 15.00
    comment: What's Enough has been in the frame in three of his last four, including a third last time out, and has run over today's trip and going, but he is yet to win in that spell.
    DATA: model 5.9% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 7 Oct Navan Flat 5.8f Yielding 6/13; 6 Nov Dundalk (AW) (IRE) Flat 5f Standard 2/5 fig 61; 18 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/12 fig 72
    DATA for: Good recent finishing positions
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Clonmacash (hrs_35513198) | 5yo G | 134lb | OR 74 | draw 8 | jockey Camillus Byrne(10) | trainer Adrian McGuinness (14d 3/18) | headgear v | last run 65 days | form 375166 | MARKET 5.3% | 09:00 median 15.00 | Matchbook 18.50
    comment: The risk is two sixths since and a 65-day absence, so fitness is the question from stall 8.
    DATA: model 7.6% | style Prominent (led 3% of runs) | runs in data 19 | last 3: 22 Aug Curragh Flat 6f Good 1/27; 21 Sep Fairyhouse Flat 6f Good 6/17; 30 Sep Bellewstown Flat 5f Soft To Heavy 6/6
    DATA for: Has won at this trip or further
- Shadow Of The Moon (hrs_54998111) | 4yo F | 129lb | OR 69 | draw 3 | jockey Gavin Ryan | trainer John James Feane (14d 1/2) | headgear - | last run 86 days | form -80200 | MARKET 4.7% | 09:00 median 18.50 | Matchbook 19.50
    DATA: model 4.2% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 19 Jun Down Royal Flat 5f Soft 2/6; 28 Jun Curragh Flat 5f Good 13/16; 9 Sep Cork Flat 6f Good 13/22
- Frescobaldi (hrs_51766603) | 3yo G | 136lb | OR 76 | draw 9 | jockey Danny O'Leary(10) | trainer Daniel James Murphy (14d 0/8) | headgear - | last run 9 days | form 600598 | MARKET 4.4% | 09:00 median 19.00 | Matchbook 21.00
    comment: Frescobaldi is winless in his last six, with an eighth last time out and a ninth two starts back, though he is quick back after nine days and has run over today's trip and going.
    DATA: model 8.4% | style Held up (led 8% of runs) | runs in data 8 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 6f Standard 5/8 fig 77; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 9/10 fig 68; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 8/13 fig 71
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Xerling (hrs_54525450) | 3yo F | 140lb | OR 80 | draw 7 | jockey Donagh O'Connor | trainer Miss Natalia Lupini (14d 1/10) | headgear - | last run 9 days | form 120770 | MARKET 1.3% | 09:00 median 51.00 | Matchbook 100.00
    comment: Xerling returns quickly after nine days, and she has run over today's trip and going before, having won six starts back and been second five starts back.
    DATA: model 7.9% | style Prominent (led 3% of runs) | runs in data 7 | last 3: 30 Aug Cork Flat 5f Yielding 7/8; 2 Oct Dundalk Flat 5f Standard 7/8; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 12/13 fig 67
    DATA for: Official rating 80, 6 lb above field average; Has won at this trip or further
    DATA against: Best recent form figure 67, 7 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average

## 5:30 Dundalk (AW) | race_id rac_32306621958 | Irishinjuredjockeys.com Maiden
Flat |  | 1m | going Standard | AW | 15 runners | rating band - | age 2yo
DATA pace: Lone leader - Bull Shark is the only habitual front-runner and may be allowed an easy lead.
- On Just Terms (hrs_65774919) | 2yo C | 133lb | OR - | draw 9 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 2/27) | headgear - | last run 28 days | form 24 | MARKET 41.8% | 09:00 median 1.80 | Matchbook 1.86
    DATA: model 22.5% | style Unknown | runs in data 2 | last 3: 18 Jun Ascot Flat 7f Good To Firm 2/14; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/10 fig 69
    DATA for: Best recent form figure 69, 20 lb above field average; Last-run finishing speed +2.4% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Montana Territory (hrs_17396504377) | 2yo G | 133lb | OR - | draw 4 | jockey Colin Keane | trainer M. D. O'Callaghan (14d 0/2) | headgear - | last run - days | form - | MARKET 15.0% | 09:00 median 5.00 | Matchbook 6.40
    DATA: model 4.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Searrach (hrs_17394523720) | 2yo G | 133lb | OR - | draw 10 | jockey W. J. Lee | trainer Henry de Bromhead (14d 4/41) | headgear - | last run 28 days | form 7 | MARKET 13.9% | 09:00 median 5.00 | Matchbook 5.90
    DATA: model 5.3% | style Unknown | runs in data 1 | last 3: 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/10 fig 66
    DATA for: Best recent form figure 66, 16 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Bull Shark (hrs_62168043) | 2yo G | 133lb | OR 81 | draw 15 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 1/8) | headgear - | last run 14 days | form 332077 | MARKET 9.0% | 09:00 median 7.50 | Matchbook 10.50
    DATA: model 8.3% | style Prominent (led 54% of runs) | runs in data 7 | last 3: 16 Jun Ascot Flat 6f Good To Firm 20/21; 27 Jun Curragh Flat 7f Good To Firm 7/8; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 7/7 fig 62
    DATA for: Best recent form figure 62, 12 lb above field average
    DATA against: Last-run finishing speed -4.2% vs that field (faded); Poor recent finishing positions
- Unstoppable Army (hrs_17394009521) | 2yo G | 133lb | OR - | draw 6 | jockey Jack Kearney | trainer Gavin Cromwell (14d 4/47) | headgear - | last run 14 days | form 75 | MARKET 4.9% | 09:00 median 12.00 | Matchbook 20.00
    DATA: model 7.4% | style Held up (led 8% of runs) | runs in data 2 | last 3: 19 Oct Gowran Park (IRE) Flat 8.5f Soft 7/14 fig 48; 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/13 fig 61
    DATA for: Best recent form figure 61, 12 lb above field average; Last-run finishing speed +2.8% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Shadiya (hrs_17396506463) | 2yo F | 128lb | OR - | draw 2 | jockey Adam Grant(7) | trainer Henry de Bromhead (14d 4/41) | headgear - | last run - days | form - | MARKET 3.8% | 09:00 median 21.00 | Matchbook 24.00
    DATA: model 4.7% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- No More Questions (hrs_17396505420) | 2yo G | 133lb | OR - | draw 13 | jockey Gavin Ryan | trainer Mark Fahey (14d 0/7) | headgear - | last run - days | form - | MARKET 2.3% | 09:00 median 34.00 | Matchbook 42.00
    DATA: model 4.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Se Per Caso (hrs_17395962017) | 2yo C | 133lb | OR - | draw 5 | jockey  | trainer Joseph Patrick O'Brien (14d 2/27) | headgear - | last run 9 days | form 0 | MARKET 1.9% | 09:00 median 51.00 | Matchbook 50.00
    DATA: model 6.9% | style Unknown | runs in data 1 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 30
    DATA against: Best recent form figure 30, 20 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Bajans (hrs_17391295635) | 2yo F | 128lb | OR - | draw 12 | jockey Chris Hayes | trainer Josh Halley (14d 0/0) | headgear t (1st time) | last run 70 days | form 70 | MARKET 1.6% | 09:00 median 51.00 | Matchbook 75.00
    DATA: model 5.2% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 23 Aug Naas Flat 5.9f Good 7/15; 25 Sep Dundalk Flat 7f Standard 13/13
    DATA for: First-time headgear
    DATA against: Last-run finishing speed -3.7% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Theboysbirthday (hrs_17395782621) | 2yo G | 133lb | OR - | draw 1 | jockey Robbie Colgan | trainer David Marnane (14d 0/4) | headgear - | last run 14 days | form 9 | MARKET 1.5% | 09:00 median 67.00 | Matchbook 70.00
    DATA: model 6.8% | style Held up (led 8% of runs) | runs in data 1 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 9/13 fig 50
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Sea The Sol (hrs_17395963060) | 2yo G | 133lb | OR - | draw 3 | jockey  | trainer Paul W Flynn (14d 0/5) | headgear - | last run 9 days | form 0 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 90.00
    DATA: model 5.5% | style Unknown | runs in data 1 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 14/14 fig 17
    DATA against: Best recent form figure 17, 32 lb below field average; Last-run finishing speed -2.8% vs that field (faded); Lightly raced: 1 run in our data, so the model has little to go on
- Silent Promise (hrs_17392277098) | 2yo F | 128lb | OR - | draw 8 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 3/18) | headgear - | last run 33 days | form 90 | MARKET 0.9% | 09:00 median 101.00 | Matchbook 150.00
    DATA: model 4.3% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 15 Oct Curragh (IRE) Flat 8f Soft 9/15 fig 51; 1 Nov Curragh (IRE) Flat 8f Yielding To Soft 12/23 fig 52
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Evie's Delight (hrs_17391407236) | 2yo F | 128lb | OR - | draw 14 | jockey Wesley Joyce | trainer Michael Mulvany (14d 1/6) | headgear - | last run 87 days | form 00 | MARKET 0.7% | 09:00 median 151.00 | Matchbook 200.00
    DATA: model 1.7% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 1 Sep Gowran Park Flat 7f Yielding 15/16; 8 Sep Galway Flat 7f Soft 12/12
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Lake Havasu (hrs_17395564634) | 2yo F | 128lb | OR - | draw 7 | jockey Nestor Kashuba(10) | trainer Kevin Thomas Coleman (14d 1/5) | headgear t | last run 16 days | form 0 | MARKET 0.7% | 09:00 median 151.00 | Matchbook 200.00
    DATA: model 5.2% | style Held up (led 8% of runs) | runs in data 1 | last 3: 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 39
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 39, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Pauseathought (hrs_17393548515) | 2yo C | 133lb | OR - | draw 11 | jockey Killian Leonard | trainer Miss Natalia Lupini (14d 1/10) | headgear - | last run 14 days | form 00 | MARKET 0.6% | 09:00 median 151.00 | Matchbook 220.00
    DATA: model 6.6% | style Held up (led 8% of runs) | runs in data 2 | last 3: 9 Oct Dundalk Flat 7f Standard 10/14; 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 10/13 fig 49
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on

## 6:00 Dundalk (AW) | race_id rac_32306623895 | BAR 1 Betting 'Proud Sponsors Of Irish Racing' Handicap
Flat |  | 1m | going Standard | AW | 9 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Carolina Jetstream, Exquisite Acclaim). A fair, even gallop is most likely.
- Son Of Beauty (hrs_59862467) | 3yo G | 122lb | OR 83 | draw 3 | jockey Patrick McGettigan(5) | trainer Stephen Thorne (14d 0/4) | headgear - | last run 35 days | form 653351 | MARKET 20.1% | 09:00 median 4.00 | Matchbook 4.70 | CHECK (skip line 3.80)
    comment: Son Of Beauty arrives a last-time-out winner, with a third and a third also in his last six, and he has run over today's trip and going before.
    DATA: model 14.2% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 12 Jun Gowran Park Flat 9.5f Yielding 3/5; 18 Oct Leopardstown (IRE) Flat 8.5f Good 5/16 fig 77; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 1/14 fig 86
    DATA for: Best recent form figure 86, 4 lb above field average; Has won at this trip or further; Good recent finishing positions
- Carolina Jetstream (hrs_42780941) | 4yo F | 141lb | OR 101 | draw 6 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 1/8) | headgear - | last run 28 days | form 682805 | MARKET 19.9% | 09:00 median 4.00 | Matchbook 4.70
    DATA: model 20.7% | style Leader (led 79% of runs) | runs in data 11 | last 3: 12 Sep Leopardstown Flat 8f Good 8/9; 4 Oct Curragh Flat 7f Soft 10/10; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 96
    DATA for: Best recent form figure 96, 14 lb above field average; Official rating 101, 18 lb above field average; Has won at this trip or further
    DATA against: Carries 16 lb more than average
- Booyea (hrs_34874343) | 6yo G | 123lb | OR 83 | draw 11 | jockey Chris Hayes | trainer Thomas Gibney (14d 1/1) | headgear - | last run 28 days | form 840501 | MARKET 16.9% | 09:00 median 4.50 | Matchbook 5.60
    comment: The main risk is consistency, as only one of his last six starts produced a win, with a fourth five starts back his next best finish.
    DATA: model 10.4% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 19 Sep Gowran Park Flat 7f Yielding To Soft 5/8; 18 Oct Leopardstown (IRE) Flat 8.5f Good 13/16 fig 74; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/8 fig 81
    DATA for: Has won at this trip or further
- Golddream (hrs_62779164) | 3yo G | 119lb | OR 78 | draw 9 | jockey Rebecca Parsons(10) | trainer David Marnane (14d 0/4) | headgear - | last run 16 days | form 505641 | MARKET 13.2% | 09:00 median 6.50 | Matchbook 6.80
    comment: Golddream won last time out, 16 days ago, and has run over today's trip and going, but that came after a fourth, a sixth and a fifth in his previous starts, so the form is patchy.
    DATA: model 12.8% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 9 Oct Dundalk Flat 8f Standard 6/13; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 4/14 fig 79; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/13 fig 77
    DATA for: Has won at this trip or further; Carries 6 lb less than average
    DATA against: Official rating 78, 5 lb below field average
- Dublin's Knight (hrs_17393888533) | 4yo C | 140lb | OR 100 | draw 10 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 2/27) | headgear t (1st time) | last run 47 days | form 221-7 | MARKET 13.1% | 09:00 median 6.50 | Matchbook 6.60
    DATA: model 17.7% | style Unknown | runs in data 1 | last 3: 18 Oct Leopardstown (IRE) Flat 8.5f Good 7/7 fig 82
    DATA for: Official rating 100, 17 lb above field average; First-time headgear
    DATA against: Recent figures 18 lb below its current mark (looks high in the weights); Carries 15 lb more than average; Lightly raced: 1 run in our data, so the model has little to go on
- Exquisite Acclaim (hrs_24907491) | 7yo G | 119lb | OR 79 | draw 2 | jockey R. P. Cleary | trainer Adrian McGuinness (14d 3/18) | headgear tp | last run 9 days | form 342557 | MARKET 5.8% | 09:00 median 13.00 | Matchbook 18.50
    comment: Exquisite Acclaim is winless in his last six, with a seventh last time out, though he was second four starts back and has run over today's trip and going before.
    DATA: model 7.6% | style Leader (led 38% of runs) | runs in data 17 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 5/12 fig 80; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/8 fig 76; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/14 fig 76
    DATA for: Carries 6 lb less than average
- Howyoulikethat (hrs_23119621) | 9yo G | 119lb | OR 73 | draw 5 | jockey Julian Pietropaolo(5) | trainer Miss Hilary McLoughlin (14d 1/3) | headgear - | last run 37 days | form 473094 | MARKET 5.0% | 09:00 median 17.00 | Matchbook 17.00
    comment: Fourth last time out after a fourth-start-back third suggests Howyoulikethat retains some ability amid erratic form, and he has run over today's trip and going, but he is winless in his last six and returns after 37 days off.
    DATA: model 3.7% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 28 Jul Galway Flat 8.6f Good 11/17; 9 Aug Curragh Flat 8f Good To Firm 9/10; 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 4/12 fig 74
    DATA for: Last-run finishing speed +3.1% vs that field (finished strongly); Carries 6 lb less than average
    DATA against: Best recent form figure 74, 8 lb below field average; Official rating 73, 10 lb below field average; Aged 9, older than most of this field
- Eddie G (hrs_37576595) | 5yo G | 119lb | OR 77 | draw 7 | jockey Nathan Crosse | trainer Adrian McGuinness (14d 3/18) | headgear t | last run 14 days | form 320376 | MARKET 3.6% | 09:00 median 21.00 | Matchbook 29.00
    comment: Eddie G is winless in his last six, with a sixth last time out and a seventh before that, so he is hard to fancy, though a third three starts back and a second five starts back show he can get involved.
    DATA: model 7.8% | style Held up (led 8% of runs) | runs in data 13 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 6f Standard 3/8 fig 78; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 7/10 fig 70; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/12 fig 64
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 78, 4 lb below field average; Official rating 77, 6 lb below field average
- Alfred Tennyson (hrs_40918633) | 4yo G | 119lb | OR 73 | draw 1 | jockey Mel Sheridan(7) | trainer Denis Gerard Hogan (14d 1/17) | headgear tb | last run 85 days | form 031582 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 50.00
    comment: Alfred Tennyson ran second last time out, but that followed an eighth and a fifth, and an 85-day break raises fitness questions.
    DATA: model 5.1% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 12 Aug Gowran Park Flat 7f Good To Firm 5/7; 27 Aug Navan Flat 5.8f Good 8/9; 10 Sep Laytown Flat 7f Standard 2/10
    DATA for: Last-run finishing speed +3.0% vs that field (finished strongly); Carries 6 lb less than average
    DATA against: Official rating 73, 10 lb below field average

## 6:30 Dundalk (AW) | race_id rac_32306889264 | Caroline Coleman-McLernon Memorial Handicap (Div I)
Flat |  | 1m | going Standard | AW | 17 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Pocket Jacks (hrs_59025295) | 3yo F | 141lb | OR 60 | draw 4 | jockey W. J. Lee | trainer A Oliver (14d 0/2) | headgear - | last run 16 days | form 632612 | MARKET 22.1% | 09:00 median 3.25 | Matchbook 3.55 | CHECK (skip line 3.09)
    comment: Pocket Jacks arrives in good heart after a second last time out and a win two starts back, fresh from a 16-day break, and she has run over today's trip and going before.
    DATA: model 19.9% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 19 Oct Gowran Park (IRE) Flat 7f Yielding 6/13 fig 51; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 59; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 66
    DATA for: Best recent form figure 66, 18 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 60, 10 lb above field average; Good recent finishing positions
    DATA against: Carries 9 lb more than average
- Desert Of The Sea (hrs_46013611) | 5yo G | 132lb | OR 50 | draw 6 | jockey Sadhbh Tormey(7) | trainer T G McCourt (14d 1/6) | headgear tp | last run 9 days | form 850651 | MARKET 12.8% | 09:00 median 5.50 | Matchbook 6.40
    comment: Fresh from a win last time out just nine days ago, he has run over today's trip and going, but a fifth and a sixth in the two runs before that show a patchy record.
    DATA: model 9.5% | style Prominent (led 38% of runs) | runs in data 12 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 47; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 40; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/14 fig 58
    DATA for: Best recent form figure 58, 10 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further
- Aghadrum Boy (hrs_66655253) | 3yo G | 127lb | OR 46 | draw 14 | jockey Gavin Ryan | trainer P J F Murphy (14d 0/2) | headgear - | last run 28 days | form 480002 | MARKET 12.0% | 09:00 median 6.00 | Matchbook 6.80
    comment: Aghadrum Boy was second last time out after three unplaced runs, and he has run over today's trip and going before after 28 days off, yet he is winless in his last six.
    DATA: model 3.0% | style Held up (led 5% of runs) | runs in data 6 | last 3: 2 Sep Navan Flat 8.1f Good 10/16; 8 Oct Thurles Flat 8.3f Yielding 11/14; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 2/14 fig 49
    DATA for: Last-run finishing speed +2.6% vs that field (finished strongly); Carries 5 lb less than average
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Miss Americana (hrs_46697336) | 4yo F | 123lb | OR 41 | draw 3 | jockey Declan McDonogh | trainer Charles O'Brien (14d 0/1) | headgear p | last run 36 days | form 273552 | MARKET 8.9% | 09:00 median 7.00 | Matchbook 10.00
    comment: Miss Americana is winless in her last six, though she was second last time out and has been placed in a third four starts back, so she's not without credit.
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 15 Sep Punchestown Flat 9.1f Good 5/13; 19 Oct Gowran Park (IRE) Flat 8.5f Soft 5/15 fig 43; 29 Oct Punchestown (IRE) Flat 7f Yielding 2/11 fig 47
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Last-run finishing speed +3.9% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Official rating 41, 9 lb below field average
- Local Lad (hrs_41596842) | 4yo G | 141lb | OR 59 | draw 7 | jockey Danny O'Leary(10) | trainer G. O'Leary (14d 0/7) | headgear b | last run 9 days | form -00006 | MARKET 7.5% | 09:00 median 10.00 | Matchbook 10.50
    comment: Fit after just nine days off, Local Lad has run over today's trip and on this going, and his sixth last time out is his best recent finish, though he's yet to win in his last five starts.
    DATA: model 6.4% | style Held up (led 5% of runs) | runs in data 5 | last 3: 4 Oct Curragh Flat 8f Soft 12/16; 20 Oct Curragh (IRE) Flat 10f Yielding 23/24; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 6/14 fig 55
    DATA for: Best recent form figure 55, 7 lb above field average; Official rating 59, 9 lb above field average
    DATA against: Poor recent finishing positions; Carries 9 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Steppinoncats (hrs_17390848188) | 3yo G | 126lb | OR 45 | draw 5 | jockey Rory Mulligan(5) | trainer Rory Anthony Devine (14d 0/0) | headgear - | last run 16 days | form 00705 | MARKET 5.1% | 09:00 median 13.00 | Matchbook 19.00
    comment: Steppinoncats is winless in his last five, with a fifth last time out the best of a poor bunch and three unplaced runs besides, so he is hard to fancy.
    DATA: model 2.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 19 Sep Gowran Park Flat 9.5f Yielding To Soft 7/10; 8 Oct Thurles Flat 8.3f Yielding 13/13; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 43
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 43, 5 lb below field average
- Virgil Tibbs (hrs_53504122) | 4yo G | 127lb | OR 45 | draw 12 | jockey Camillus Byrne(10) | trainer John McConnell (14d 0/17) | headgear - | last run 70 days | form 0-7904 | MARKET 4.8% | 09:00 median 13.00 | Matchbook 19.00
    comment: Virgil Tibbs shaped better when fourth last time out, though he's winless in his last five and was unplaced or ninth before that, and returns after 70 days off.
    DATA: model 3.5% | style Held up (led 3% of runs) | runs in data 4 | last 3: 2 Sep Navan Flat 8.1f Good 9/16; 19 Sep Gowran Park Flat 8f Yielding To Soft 13/16; 25 Sep Dundalk Flat 8f Standard 4/14
    DATA for: Carries 5 lb less than average
    DATA against: Trainer 0 wins from 17 runs, last 14 days; Pace: steady gallop likely, hard to come from off the pace
- Glamazon (hrs_52526103) | 3yo F | 138lb | OR 57 | draw 13 | jockey Luke McAteer | trainer Paul W Flynn (14d 0/5) | headgear p | last run 21 days | form 303603 | MARKET 4.3% | 09:00 median 17.00 | Matchbook 21.00
    comment: Glamazon arrives off a third last time out and has finished third three times in her last six starts, yet she is winless in that spell.
    DATA: model 5.7% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 8 Oct Thurles Flat 8.3f Yielding 6/14; 19 Oct Gowran Park (IRE) Flat 7f Yielding 13/13 fig 14; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 3/10 fig 56
    DATA for: Best recent form figure 56, 8 lb above field average; Official rating 57, 7 lb above field average; Has won at this trip or further
    DATA against: Carries 6 lb more than average
- La Campanella (hrs_57255212) | 4yo F | 122lb | OR 38 | draw 17 | jockey  | trainer Gerard Keane (14d 0/4) | headgear b | last run 9 days | form 547404 | MARKET 3.5% | 09:00 median 17.00 | Matchbook 32.00
    comment: She has run over this trip and going and is fit after nine days, yet that is thin support from stall 17.
    DATA: model 5.7% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 25 Aug Bellewstown Flat 7.9f Good To Yielding 4/15; 31 Aug Roscommon Flat 7.4f Good To Yielding 12/14; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/14 fig 38
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 38, 10 lb below field average; Official rating 38, 12 lb below field average
- Morning Approach (hrs_23208983) | 8yo M | 130lb | OR 48 | draw 9 | jockey Megan Telford-Kelly(7) | trainer W. McCreery (14d 0/3) | headgear p | last run 23 days | form 000033 | MARKET 3.4% | 09:00 median 19.00 | Matchbook 32.00
    comment: Morning Approach has been third in her last two outings, a sign of improving form after four unplaced runs before that, and she has run over today's trip and going before.
    DATA: model 2.4% | style Held up (led 5% of runs) | runs in data 12 | last 3: 7 Oct Navan Flat 10.1f Yielding 12/16; 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 3/11 fig 59; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 3/8 fig 46
    DATA for: Best recent form figure 59, 11 lb above field average; Recent figures 11 lb above its current mark (looks well handicapped); Last-run finishing speed +3.7% vs that field (finished strongly); Good recent finishing positions
    DATA against: Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- U S S Constitution (hrs_29227303) | 6yo G | 140lb | OR 58 | draw 2 | jockey James Ryan | trainer T G McCourt (14d 1/6) | headgear - | last run 16 days | form -13560 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 34.00
    comment: The risk is a form line that has tailed off since, with an unplaced run last time out, while he carries 140 lb from stall two.
    DATA: model 12.1% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 25 Apr Doncaster Flat 8f Good To Firm 5/12; 27 May Kempton Flat 8f Standard To Slow 6/14; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/14 fig 48
    DATA for: Official rating 58, 8 lb above field average
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Carries 8 lb more than average
- Spanish Princess (hrs_54842753) | 5yo M | 137lb | OR 55 | draw 16 | jockey Nicola Burns(5) | trainer John McConnell (14d 0/17) | headgear - | last run 16 days | form 0-6008 | MARKET 2.7% | 09:00 median 26.00 | Matchbook 36.00
    comment: Spanish Princess has run over today's trip and on this going, but she is winless in her last five, with an eighth last time out, 16 days ago.
    DATA: model 6.5% | style Held up (led 4% of runs) | runs in data 4 | last 3: 7 Oct Navan Flat 10.1f Yielding 10/16; 19 Oct Gowran Park (IRE) Flat 8.5f Soft 11/16 fig 49; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 8/13 fig 46
    DATA for: Official rating 55, 5 lb above field average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Trainer 0 wins from 17 runs, last 14 days; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Private Peaceful (hrs_66655281) | 3yo G | 141lb | OR 60 | draw 10 | jockey Seamie Heffernan | trainer H D McGuigan (14d 0/0) | headgear - | last run 50 days | form 6580 | MARKET 2.6% | 09:00 median 29.00 | Matchbook 36.00
    comment: Winless in his last four, Private Peaceful was unplaced last time and has finished eighth and fifth before that, though he has run over today's trip and is off a 50-day break.
    DATA: model 4.5% | style Midfield (led 3% of runs) | runs in data 4 | last 3: 21 Sep Listowel Flat 8f Yielding 5/14; 5 Oct Killarney Flat 8.1f Soft 8/9; 15 Oct Curragh (IRE) Flat 9f Yielding To Soft 18/19 fig 24
    DATA for: Official rating 60, 10 lb above field average
    DATA against: Best recent form figure 24, 24 lb below field average; Recent figures 36 lb below its current mark (looks high in the weights); Carries 9 lb more than average
- River Derwent (hrs_22939973) | 8yo G | 122lb | OR 37 | draw 1 | jockey  | trainer Thomas Coyle (14d 0/2) | headgear - | last run 9 days | form 040045 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 40.00
    comment: River Derwent is winless in his last six, with a fifth last time out and a fourth two starts back his best efforts, so he is hard to fancy.
    DATA: model 2.5% | style Held up (led 4% of runs) | runs in data 9 | last 3: 25 Sep Dundalk Flat 8f Standard 11/14; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/13 fig 39; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 34
    DATA for: Last-run finishing speed +7.6% vs that field (finished strongly); Carries 10 lb less than average
    DATA against: Best recent form figure 39, 9 lb below field average; Official rating 37, 13 lb below field average; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Lady Chartwell (hrs_43003331) | 4yo F | 139lb | OR 57 | draw 15 | jockey Patrick McGettigan(5) | trainer P Sweeney (14d 0/2) | headgear - | last run 28 days | form 0-0000 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 46.00
    comment: The risk is that sequence of unplaced runs, plus 139 lb from stall 15.
    DATA: model 2.7% | style Held up (led 5% of runs) | runs in data 4 | last 3: 11 Jul Navan Flat 10.2f Good 11/11; 20 Jul Ballinrobe Flat 9.6f Good To Yielding 12/12; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 10/14 fig 47
    DATA for: Official rating 57, 7 lb above field average
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 7 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Oreeda (hrs_45378270) | 4yo F | 122lb | OR 32 | draw 11 | jockey  | trainer Patrick J Flynn (14d 1/5) | headgear - | last run 176 days | form 008-00 | MARKET 1.7% | 09:00 median 41.00 | Matchbook 65.00
    comment: Oreeda is hard to fancy, unplaced in four of her last five starts with an eighth three starts back the best of it, and she returns after 176 days off. In her favour, she has run over today's trip and going before, and she runs from draw 11 off an official mark of 32.
    DATA: model 0.9% | style Held up (led 8% of runs) | runs in data 2 | last 3: 20 May Gowran Park Flat 8f Good To Yielding 11/16; 11 Jun Leopardstown Flat 9f Soft 12/17
    DATA for: Trainer 20% wins (1/5), last 14 days; Carries 10 lb less than average
    DATA against: Official rating 32, 18 lb below field average; Returns from a 176-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- True Statesman (hrs_29227289) | 6yo G | 137lb | OR 55 | draw 8 | jockey Wesley Joyce | trainer Michael Mulvany (14d 1/6) | headgear - | last run 855 days | form 67080/ | MARKET 1.7% | 09:00 median 41.00 | Matchbook 60.00
    comment: The big risk is a 855-day absence, with nothing better than a sixth in his last five starts.
    DATA: model 6.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA for: Official rating 55, 5 lb above field average
    DATA against: Returns from a 855-day break; Lightly raced: 0 runs in our data, so the model has little to go on

## 7:00 Dundalk (AW) | race_id rac_32306625832 | Caroline Coleman-McLernon Memorial Handicap (Div II)
Flat |  | 1m | going Standard | AW | 17 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Polanco (hrs_54304369) | 3yo G | 137lb | OR 56 | draw 14 | jockey Chris Hayes | trainer P F O'Donnell (14d 0/0) | headgear ht (1st time) | last run 28 days | form 003431 | MARKET 17.9% | 09:00 median 3.75 | Matchbook 4.90 | CHECK (skip line 3.56)
    comment: Won last time out and has been placed in two of the three runs before that, a decent run of form for a gelding who has run over today's trip and on this going, but 137 lb from stall 14 and an official mark of 56 leave little room for error.
    DATA: model 16.2% | style Prominent (led 8% of runs) | runs in data 8 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 47; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 56; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/14 fig 57
    DATA for: Best recent form figure 57, 8 lb above field average; Official rating 56, 7 lb above field average; Has won at this trip or further; Good recent finishing positions; First-time headgear
    DATA against: Carries 6 lb more than average
- Magna Gee Gee (hrs_45193463) | 4yo G | 141lb | OR 59 | draw 11 | jockey Leigh Roche | trainer Patrick J Flynn (14d 1/5) | headgear - | last run 9 days | form 631071 | MARKET 13.5% | 09:00 median 5.00 | Matchbook 6.40
    comment: Won last time out and again four starts back, so he arrives in good heart after just nine days, though a seventh and an unplaced run in between show his inconsistency.
    DATA: model 9.5% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 14 Oct Punchestown (IRE) Hurdle 16.5f Good 15/15; 13 Nov Dundalk (AW) (IRE) Flat 12f Standard 7/14 fig 50; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/14 fig 57
    DATA for: Best recent form figure 57, 8 lb above field average; Official rating 59, 10 lb above field average; Trainer 20% wins (1/5), last 14 days; Has won at this trip or further
    DATA against: Carries 10 lb more than average
- Vibrato (hrs_39848655) | 5yo G | 132lb | OR 50 | draw 12 | jockey Camillus Byrne(10) | trainer Cian Collins (14d 2/15) | headgear p | last run 30 days | form -00790 | MARKET 9.1% | 09:00 median 8.00 | Matchbook 9.00
    comment: Vibrato is winless in his last five and was unplaced last time out, after a ninth two starts back and a seventh three back, so the form is modest.
    DATA: model 5.7% | style Held up (led 4% of runs) | runs in data 5 | last 3: 13 Feb Dundalk Flat 5f Standard 7/11; 27 Mar Dundalk Flat 7f Standard 9/14; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/13 fig 44
    DATA against: Best recent form figure 44, 5 lb below field average; Recent figures 6 lb below its current mark (looks high in the weights); Last-run finishing speed -2.3% vs that field (faded); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Jenny Spider (hrs_17394041854) | 3yo F | 141lb | OR 60 | draw 4 | jockey Colin Keane | trainer G. M. Lyons (14d 0/3) | headgear t | last run 30 days | form 876 | MARKET 7.6% | 09:00 median 9.00 | Matchbook 12.50
    comment: Jenny Spider is winless in her last three, finishing sixth last time out after a seventh and an eighth, though she has run over today's trip and going before and returns after 30 days.
    DATA: model 4.8% | style Held up (led 8% of runs) | runs in data 3 | last 3: 21 Oct Navan (IRE) Flat 7f Yielding 8/13 fig 57; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 7/14 fig 52; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/8 fig 48
    DATA for: Best recent form figure 57, 8 lb above field average; Official rating 60, 11 lb above field average
    DATA against: Poor recent finishing positions; Carries 10 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Spiritofthedawn (hrs_53602234) | 3yo F | 128lb | OR 47 | draw 3 | jockey Robert Whearty | trainer F G Hand (14d 0/2) | headgear t | last run 9 days | form 002752 | MARKET 6.3% | 09:00 median 11.00 | Matchbook 15.50
    comment: Yet to win in her last six, Spiritofthedawn bounced back with a second last time out, nine days ago, and has run over today's trip and going.
    DATA: model 6.8% | style Prominent (led 5% of runs) | runs in data 6 | last 3: 15 Sep Punchestown Flat 9.1f Good 7/14; 1 Oct Bellewstown Flat 7.9f Soft To Heavy 5/9; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 2/14 fig 54
    DATA for: Best recent form figure 54, 5 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped)
- Whistling Jamesie (hrs_55453965) | 3yo G | 133lb | OR 52 | draw 16 | jockey W. J. Lee | trainer Miss Natalia Lupini (14d 1/10) | headgear v | last run 9 days | form 005009 | MARKET 6.3% | 09:00 median 11.00 | Matchbook 14.50
    comment: Whistling Jamesie is winless in his last six, with a ninth last time out and just a fifth four starts back, though he's back quickly after nine days and has run over today's trip and going.
    DATA: model 5.7% | style Prominent (led 8% of runs) | runs in data 7 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 10/13 fig 49; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/13 fig 30; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 9/14 fig 46
    DATA against: Poor recent finishing positions
- Princess Chloe (hrs_60626790) | 3yo F | 141lb | OR 60 | draw 9 | jockey Siobhan Rutledge | trainer John McConnell (14d 0/17) | headgear - | last run 46 days | form 455329 | MARKET 6.2% | 09:00 median 11.00 | Matchbook 16.00
    comment: Princess Chloe was runner-up two starts back and third three starts back before a ninth last time out, and she has run over today's trip and going before.
    DATA: model 15.0% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 19 Sep Gowran Park Flat 8f Yielding To Soft 3/16; 8 Oct Thurles Flat 8.3f Yielding 2/14; 19 Oct Gowran Park (IRE) Flat 8.5f Soft 9/15 fig 53
    DATA for: Best recent form figure 53, 4 lb above field average; Official rating 60, 11 lb above field average; Good recent finishing positions
    DATA against: Recent figures 7 lb below its current mark (looks high in the weights); Trainer 0 wins from 17 runs, last 14 days; Carries 10 lb more than average
- Micasso (hrs_44450630) | 4yo G | 130lb | OR 48 | draw 7 | jockey James Ryan | trainer Conor David Maxwell (14d 0/1) | headgear tp | last run 36 days | form 040762 | MARKET 6.1% | 09:00 median 10.00 | Matchbook 15.00
    comment: Micasso was second last time out after a sixth and a seventh in his previous two, so the form is trending up, and he has run over today's trip and going. Yet to win in his last six starts and carrying 130 lb from stall 7 after 36 days off, he looks a midfield type.
    DATA: model 7.4% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 5 Oct Killarney Flat 8.1f Soft 7/15; 21 Oct Navan (IRE) Flat 6f Yielding 6/21 fig 47; 29 Oct Punchestown (IRE) Flat 7f Yielding 2/12 fig 53
    DATA for: Best recent form figure 53, 4 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
- God Knows (hrs_31149090) | 7yo M | 137lb | OR 55 | draw 6 | jockey Patrick McGettigan(5) | trainer P Sweeney (14d 0/2) | headgear p | last run 36 days | form 700525 | MARKET 5.0% | 09:00 median 13.00 | Matchbook 18.00
    comment: The risk is she's yet to win in her last six, and a fifth last time out came 36 days ago.
    DATA: model 10.8% | style Held up (led 4% of runs) | runs in data 9 | last 3: 7 Oct Navan Flat 10.1f Yielding 5/16; 20 Oct Curragh (IRE) Flat 8f Yielding 2/23 fig 65; 29 Oct Punchestown (IRE) Flat 7f Yielding 5/11 fig 53
    DATA for: Best recent form figure 65, 16 lb above field average; Recent figures 10 lb above its current mark (looks well handicapped); Official rating 55, 6 lb above field average
    DATA against: Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Rampage (hrs_30231985) | 7yo G | 123lb | OR 41 | draw 2 | jockey Sadhbh Tormey(7) | trainer T G McCourt (14d 1/6) | headgear tp | last run 9 days | form 268057 | MARKET 4.4% | 09:00 median 17.00 | Matchbook 18.50
    comment: Rampage is yet to win in his last six, with a seventh last time out and a fifth two starts back, though he has run over today's trip and going and is quick back after nine days.
    DATA: model 2.1% | style Midfield (led 4% of runs) | runs in data 16 | last 3: 19 Oct Gowran Park (IRE) Flat 8.5f Soft 10/15 fig 31; 28 Oct Dundalk (AW) (IRE) Flat 8f Standard 5/11 fig 45; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/14 fig 37
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Carries 8 lb less than average
    DATA against: Official rating 41, 8 lb below field average
- Auguste Gusteau (hrs_56127792) | 3yo G | 124lb | OR 43 | draw 1 | jockey Luke McAteer | trainer M A Cahill (14d 0/3) | headgear p (1st time) | last run 16 days | form 797049 | MARKET 3.3% | 09:00 median 26.00 | Matchbook 24.00
    comment: Winless in his last six, Auguste Gusteau was ninth last time out and has finished no better than a fourth two starts back, so he is hard to fancy.
    DATA: model 2.8% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 24 Jul Cork Flat 6f Good To Firm 13/19; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 42; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 9/14 fig 34
    DATA for: Carries 7 lb less than average; First-time headgear
    DATA against: Best recent form figure 42, 7 lb below field average; Official rating 43, 6 lb below field average
- Free Solo (hrs_18504633) | 9yo G | 137lb | OR 55 | draw 17 | jockey Conor Cusack(7) | trainer P J F Murphy (14d 0/2) | headgear t/es | last run 23 days | form 289409 | MARKET 3.2% | 09:00 median 26.00 | Matchbook 25.00
    comment: The risk is plain, though: he is winless in his last six and finished ninth last time out.
    DATA: model 6.0% | style Midfield (led 4% of runs) | runs in data 13 | last 3: 15 Oct Curragh (IRE) Flat 7f Soft 4/20 fig 67; 29 Oct Punchestown (IRE) Flat 7f Yielding 10/12 fig 46; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 9/14 fig 49
    DATA for: Best recent form figure 67, 18 lb above field average; Recent figures 12 lb above its current mark (looks well handicapped); Official rating 55, 6 lb above field average
    DATA against: Carries 6 lb more than average; Aged 9, older than most of this field
- Exceeding (hrs_37821560) | 5yo G | 122lb | OR 37 | draw 13 | jockey  | trainer A. Slattery (14d 0/9) | headgear t | last run 28 days | form 201009 | MARKET 2.8% | 09:00 median 26.00 | Matchbook 36.00
    comment: Exceeding has run over today's trip and going, and he won four starts back, but he's been unplaced in two of his last three outings and was only ninth last time out, 28 days ago.
    DATA: model 1.4% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 31 May Listowel Flat 7f Good 14/15; 10 Jun Limerick Flat 7f Yielding 11/13; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 9/14 fig 30
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 30, 19 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Official rating 37, 12 lb below field average; Trainer 0 wins from 9 runs, last 14 days; Poor recent finishing positions
- Profit Surge (hrs_44450672) | 5yo M | 138lb | OR 56 | draw 8 | jockey Adam Caffrey | trainer Ian Patrick Donoghue (14d 0/8) | headgear tb | last run 16 days | form 140906 | MARKET 2.6% | 09:00 median 26.00 | Matchbook 40.00
    comment: Profit Surge has run over today's trip and going, and returns just 16 days after a sixth last time out, having won six starts back.
    DATA: model 2.7% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 25 Sep Dundalk Flat 6f Standard 9/13; 9 Oct Dundalk Flat 7f Standard 12/14; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 55
    DATA for: Best recent form figure 55, 6 lb above field average; Official rating 56, 7 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Poor recent finishing positions; Carries 7 lb more than average
- Trovao Dourado (hrs_7000002520) | 4yo G | 126lb | OR 44 | draw 10 | jockey Nathan Crosse | trainer Ciaran Murphy (14d 0/8) | headgear - | last run 14 days | form 50050 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 44.00
    comment: Trovao Dourado is hard to fancy, unplaced last time out and in two of his other recent runs, with a fifth two starts back and another five starts back his best efforts. He is yet to win in that spell, though he has run over today's trip and going and is back quickly after 14 days.
    DATA: model 0.7% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 15 Aug Dundalk Flat 7f Standard 14/14; 6 Nov Dundalk (AW) (IRE) Flat 5f Standard 5/5 fig 39; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 12/14 fig 16
    DATA for: Carries 5 lb less than average
    DATA against: Best recent form figure 39, 10 lb below field average; Official rating 44, 5 lb below field average; Trainer 0 wins from 8 runs, last 14 days; Last-run finishing speed -5.7% vs that field (faded)
- Jackandthefox (hrs_32554165) | 7yo G | 122lb | OR 35 | draw 5 | jockey  | trainer Miss Jennifer Anne Lynch (14d 0/0) | headgear p | last run 30 days | form 455007 | MARKET 2.0% | 09:00 median 41.00 | Matchbook 48.00
    comment: Jackandthefox is hard to fancy, winless in his last six and coming off a seventh last time out, with a fifth four starts back his best recent effort bar a fourth six starts back.
    DATA: model 1.4% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 5 Sep Navan Flat 5f Good 13/18; 7 Oct Navan Flat 5.8f Yielding 20/22; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 7/13 fig 31
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 31, 18 lb below field average; Official rating 35, 14 lb below field average; Poor recent finishing positions
- Alandownunder (hrs_56624953) | 3yo F | 121lb | OR 38 | draw 15 | jockey  | trainer Kieran P Cotter (14d 0/1) | headgear - | last run 49 days | form 099070 | MARKET 1.7% | 09:00 median 51.00 | Matchbook 55.00
    comment: Alandownunder is winless in her last six, with a seventh two starts back her best finish, and she returns after 49 days off.
    DATA: model 1.0% | style Held up (led 5% of runs) | runs in data 6 | last 3: 24 Jul Cork Flat 6f Good To Firm 19/19; 29 Sep Cork Flat 6f Soft 7/19; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 13/14 fig 27
    DATA for: Carries 10 lb less than average
    DATA against: Best recent form figure 27, 22 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Official rating 38, 11 lb below field average; Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 7:30 Dundalk (AW) | race_id rac_32306627769 | Gorman Gearboxes Ltd. Maiden
Flat |  | 1m2f150y | going Standard | AW | 14 runners | rating band - | age 3yo+
DATA pace: Lone leader - Let's Smash It is the only habitual front-runner and may be allowed an easy lead.
- Sunatia (hrs_65974475) | 3yo F | 129lb | OR 77 | draw 14 | jockey Chris Hayes | trainer D K Weld (14d 0/2) | headgear - | last run 47 days | form 02222 | MARKET 43.9% | 09:00 median 1.67 | Matchbook 2.12
    DATA: model 42.8% | style Prominent (led 3% of runs) | runs in data 5 | last 3: 2 Sep Navan Flat 10f Good 2/21; 26 Sep Curragh Flat 9f Yielding 2/17; 18 Oct Leopardstown (IRE) Flat 9f Good 2/15 fig 63
    DATA for: Best recent form figure 63, 5 lb above field average; Official rating 77, 6 lb above field average; Good recent finishing positions
- Let's Smash It (hrs_59367210) | 3yo G | 134lb | OR 78 | draw 2 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 1/8) | headgear - | last run 9 days | form 334953 | MARKET 33.9% | 09:00 median 2.25 | Matchbook 2.54
    DATA: model 10.9% | style Leader (led 38% of runs) | runs in data 6 | last 3: 2 Sep Navan Flat 8.1f Good 9/13; 26 Sep Curragh Flat 10f Yielding 5/18; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 3/14 fig 81
    DATA for: Best recent form figure 81, 23 lb above field average; Official rating 78, 7 lb above field average; Pace: may get an uncontested lead
- Nicator (hrs_53359551) | 4yo G | 137lb | OR 75 | draw 7 | jockey Leigh Roche | trainer Maurice Andrew Ahern (14d 0/0) | headgear - | last run 51 days | form -42740 | MARKET 9.8% | 09:00 median 7.00 | Matchbook 11.50
    DATA: model 12.3% | style Held up (led 8% of runs) | runs in data 5 | last 3: 10 Jul York Flat 11.9f Good To Firm 7/10; 30 Sep Kempton Flat 11f Standard To Slow 4/10; 14 Oct Kempton (AW) Flat 11f Standard / Slow 10/13 fig 67
    DATA for: Best recent form figure 67, 9 lb above field average
- Meet The Day (hrs_17395964103) | 3yo G | 134lb | OR - | draw 3 | jockey Luke McAteer | trainer J S Bolger (14d 0/1) | headgear - | last run 9 days | form 7 | MARKET 3.6% | 09:00 median 17.00 | Matchbook 40.00
    DATA: model 4.8% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 7/14 fig 68
    DATA for: Best recent form figure 68, 10 lb above field average
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Strikewhileitshot (hrs_54998090) | 3yo G | 134lb | OR 68 | draw 13 | jockey Nathan Crosse | trainer David Marnane (14d 0/4) | headgear - | last run 142 days | form 026-7 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 65.00
    DATA: model 2.8% | style Midfield (led 8% of runs) | runs in data 1 | last 3: 15 Jul Killarney Flat 8.2f Good 7/9
    DATA against: Returns from a 142-day break; Lightly raced: 1 run in our data, so the model has little to go on
- Jeffnjoe (hrs_17395392539) | 3yo G | 134lb | OR - | draw 12 | jockey Robyn Donaghue-Leahy(7) | trainer Patrick J Flynn (14d 1/5) | headgear - | last run 21 days | form 6 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    DATA: model 2.9% | style Unknown | runs in data 1 | last 3: 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 6/9 fig 45
    DATA for: Trainer 20% wins (1/5), last 14 days
    DATA against: Best recent form figure 45, 13 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Duchess Of Down (hrs_56127799) | 3yo F | 129lb | OR - | draw 6 | jockey Seamie Heffernan | trainer Mrs Caroline McCaldin (14d 0/0) | headgear - | last run 467 days | form 6- | MARKET 1.4% | 09:00 median 41.00 | Matchbook 120.00
    DATA: model 2.1% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Returns from a 467-day break; Lightly raced: 0 runs in our data, so the model has little to go on
- Sargent Lightfoot (hrs_20085632) | 12yo G | 137lb | OR 95 | draw 8 | jockey Adam Browne-Souza(7) | trainer Sabrina J Harty (14d 0/1) | headgear b (1st time) | last run 9 days | form 80 | MARKET 1.1% | 09:00 median 51.00 | Matchbook 150.00
    DATA: model 13.7% | style Midfield (led 5% of runs) | runs in data 2 | last 3: 1 Nov Curragh (IRE) Flat 12f Yielding 8/19 fig 56; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 10/14 fig 59
    DATA for: Official rating 95, 24 lb above field average; First-time headgear
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on; Aged 12, older than most of this field
- Bugsy Siegel (hrs_17394891899) | 3yo G | 134lb | OR - | draw 4 | jockey James Ryan | trainer Edward Lynam (14d 0/2) | headgear - | last run 23 days | form 8 | MARKET 0.8% | 09:00 median 81.00 | Matchbook 220.00
    DATA: model 3.1% | style Unknown | runs in data 1 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 8/13 fig 48
    DATA against: Best recent form figure 48, 10 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Queen Creek (hrs_17395284067) | 3yo F | 129lb | OR - | draw 1 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 2/27) | headgear - | last run 16 days | form 00 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    DATA: model 1.7% | style Held up (led 8% of runs) | runs in data 2 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 12/13 fig 27; 18 Nov Dundalk (AW) (IRE) Flat 6f Standard 12/12 fig 34
    DATA against: Best recent form figure 34, 24 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Queen Of Chenab (hrs_45855208) | 6yo M | 132lb | OR - | draw 10 | jockey Ghulam Abbas(7) | trainer Patrick J Flynn (14d 1/5) | headgear /bes (1st time) | last run 69 days | form 060 | MARKET 0.5% | 09:00 median 126.00 | Matchbook 380.00
    DATA: model 0.6% | style Held up (led 4% of runs) | runs in data 3 | last 3: 2 Sep Navan Flat 10f Good 20/21; 16 Sep Clonmel Flat 9.8f Yielding 6/7; 26 Sep Curragh Flat 9f Yielding 15/17
    DATA for: Trainer 20% wins (1/5), last 14 days; First-time headgear
    DATA against: Last-run finishing speed -2.6% vs that field (faded); Poor recent finishing positions
- Boptothetop (hrs_17393693492) | 3yo G | 134lb | OR - | draw 5 | jockey R. P. Cleary | trainer Kieran P Cotter (14d 0/1) | headgear - | last run 53 days | form 9 | MARKET 0.4% | 09:00 median 151.00 | Matchbook 380.00
    DATA: model 1.1% | style Held up (led 8% of runs) | runs in data 1 | last 3: 12 Oct Roscommon Flat 10.4f Soft 9/11
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Ard Ri Na Heireann (hrs_64294986) | 4yo G | 137lb | OR - | draw 11 | jockey Wesley Joyce | trainer Craig O'Neill (14d 0/0) | headgear - | last run 44 days | form 0000 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 380.00
    DATA: model 0.7% | style Held up (led 4% of runs) | runs in data 5 | last 3: 18 Sep Dundalk Flat 10.7f Standard 11/11; 12 Oct Roscommon Flat 10.4f Soft 10/11; 21 Oct Navan (IRE) Flat 14f Yielding 11/12
    DATA against: Poor recent finishing positions
- Threebiggulps (hrs_63069678) | 3yo G | 134lb | OR 33 | draw 9 | jockey Patrick McGettigan(5) | trainer J G Coogan (14d 0/2) | headgear h | last run 31 days | form 009909 | MARKET 0.3% | 09:00 median 201.00 | Matchbook 600.00
    DATA: model 0.5% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 2 Jul Bellewstown Flat 8f Good 11/15; 15 Aug Dundalk Flat 10.7f Standard 9/14; 3 Nov Fairyhouse (IRE) Hurdle 16f Good To Yielding 11/13
    DATA against: Official rating 33, 38 lb below field average; Last-run finishing speed -9.3% vs that field (faded); Poor recent finishing positions

## 8:00 Dundalk (AW) | race_id rac_32306629706 | Now Racing Every Wednesday At Dundalk Apprentice Handicap
Flat |  | 1m4f | going Standard | AW | 17 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- In The Minus (hrs_42451850) | 4yo G | 137lb | OR 55 | draw 17 | jockey Sam Coen | trainer Brian Francis Cawley (14d 0/0) | headgear - | last run 21 days | form 80-502 | MARKET 21.7% | 09:00 median 3.25 | Matchbook 3.60 | CHECK (skip line 3.09)
    comment: He is yet to win in his last five starts, but his official mark of 55 looks workable.
    DATA: model 6.5% | style Held up (led 5% of runs) | runs in data 10 | last 3: 11 Sep Ballinrobe Hurdle 21.9f Good To Yielding 2/14; 24 Oct Cheltenham Hurdle 16.5f Good To Soft 6/7; 13 Nov Dundalk (AW) (IRE) Flat 12f Standard 2/14 fig 56
    DATA for: Best recent form figure 56, 8 lb above field average; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Showyoutheropes (hrs_51866388) | 4yo G | 138lb | OR 56 | draw 15 | jockey Danny O'Leary(7) | trainer G. O'Leary (14d 0/7) | headgear tb | last run 14 days | form 906022 | MARKET 15.3% | 09:00 median 4.33 | Matchbook 5.40
    comment: Showyoutheropes arrives in good heart after two seconds in a row, last time out and again two starts back, and he has run over today's trip and on the going before.
    DATA: model 9.5% | style Midfield (led 4% of runs) | runs in data 10 | last 3: 20 Oct Curragh (IRE) Flat 10f Yielding 22/24; 6 Nov Dundalk (AW) (IRE) Flat 12f Standard 2/10 fig 51; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 2/14 fig 59
    DATA for: Best recent form figure 59, 11 lb above field average; Last-run finishing speed +2.6% vs that field (finished strongly); Good recent finishing positions
- Connova (hrs_52267831) | 3yo F | 124lb | OR 46 | draw 11 | jockey Nina Doherty(7) | trainer Ms Sheila Lavery (14d 0/2) | headgear - | last run 30 days | form 342384 | MARKET 13.1% | 09:00 median 6.00 | Matchbook 6.20
    comment: Connova was a fourth last time out, with a third six starts back and a second four starts back among her recent efforts, and she has run over today's trip and going, yet she's winless in her last six.
    DATA: model 8.8% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 25 Sep Dundalk Flat 12f Standard 3/14; 7 Oct Navan Flat 10.1f Yielding 8/16; 4 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 4/14 fig 45
    DATA for: Last-run finishing speed +2.7% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Official rating 46, 7 lb below field average
- Doctor Grace (hrs_31188206) | 6yo M | 136lb | OR 54 | draw 7 | jockey Unknown Jockey | trainer Adrian McGuinness (14d 3/18) | headgear v | last run 14 days | form 390413 | MARKET 8.4% | 09:00 median 7.50 | Matchbook 10.50
    comment: Doctor Grace arrives fresh from a third last time out, and a winner two starts back, just 14 days ago, and she has run over today's trip and going.
    DATA: model 9.1% | style Midfield (led 8% of runs) | runs in data 19 | last 3: 6 Nov Dundalk (AW) (IRE) Flat 12f Standard 4/10 fig 45; 13 Nov Dundalk (AW) (IRE) Flat 12f Standard 1/14 fig 54; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 3/14 fig 57
    DATA for: Best recent form figure 57, 9 lb above field average; Last-run finishing speed +4.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
- Celtic Druid (hrs_43860033) | 5yo G | 142lb | OR 60 | draw 14 | jockey Sadhbh Tormey(7) | trainer T G McCourt (14d 1/6) | headgear - | last run 37 days | form 278800 | MARKET 6.7% | 09:00 median 9.00 | Matchbook 13.50
    comment: The risk is a run of unplaced and eighth-place finishes since, and he's yet to show he's rediscovered that form.
    DATA: model 6.4% | style Unknown | runs in data 11 | last 3: 30 Sep Bellewstown Flat 12.5f Soft To Heavy 8/12; 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 10/14 fig 58; 28 Oct Dundalk (AW) (IRE) Flat 12f Standard 13/13 fig 33
    DATA for: Best recent form figure 58, 10 lb above field average; Official rating 60, 7 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 9 lb more than average
- Almenfee (hrs_55545686) | 5yo M | 131lb | OR 49 | draw 6 | jockey Adam Browne-Souza(7) | trainer Charles Byrnes (14d 0/12) | headgear - | last run 177 days | form 00-890 | MARKET 5.8% | 09:00 median 12.00 | Matchbook 14.50
    comment: Winless in her last five, with a ninth two starts back and an eighth three starts back, Almenfee returns after 177 days off and is hard to fancy at 131 lb.
    DATA: model 2.5% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 11 Apr Bellewstown Flat 11.4f Soft 8/12; 25 Apr Limerick Flat 11.9f Yielding 9/16; 10 Jun Limerick Flat 17f Yielding 12/14
    DATA against: Trainer 0 wins from 12 runs, last 14 days; Poor recent finishing positions; Returns from a 177-day break
- Rising Sky (hrs_42326592) | 4yo F | 137lb | OR 55 | draw 3 | jockey Adam Grant(7) | trainer A. McCann (14d 0/9) | headgear tp | last run 111 days | form 030754 | MARKET 4.9% | 09:00 median 13.00 | Matchbook 19.50
    comment: Rising Sky was fourth last time out and has run over today's trip and going, but she is winless in her last six and returns after 111 days off, while 137 lb is a notable burden from an official mark of 55.
    DATA: model 7.1% | style Midfield (led 8% of runs) | runs in data 9 | last 3: 11 Jul Navan Flat 10.2f Good 7/12; 17 Jul Down Royal Flat 13f Good 5/7; 15 Aug Dundalk Flat 10.7f Standard 4/14
    DATA for: Last-run finishing speed +3.7% vs that field (finished strongly)
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Returns from a 111-day break
- Desert Friend (hrs_15441307) | 10yo G | 129lb | OR 47 | draw 8 | jockey  | trainer P J F Murphy (14d 0/2) | headgear t | last run 44 days | form 044050 | MARKET 3.6% | 09:00 median 17.00 | Matchbook 24.00
    comment: Desert Friend has run over today's trip and going, but he is winless in his last six and unplaced last time out after 44 days off.
    DATA: model 4.3% | style Midfield (led 3% of runs) | runs in data 15 | last 3: 27 Aug Navan Flat 14f Good 16/22; 8 Oct Thurles Flat 12.7f Yielding 5/14; 21 Oct Navan (IRE) Flat 14f Yielding 11/23 fig 35
    DATA for: Has won at this trip or further
    DATA against: Best recent form figure 35, 13 lb below field average; Recent figures 12 lb below its current mark (looks high in the weights); Official rating 47, 6 lb below field average; Aged 10, older than most of this field
- Sir Trancealot (hrs_63069671) | 3yo G | 130lb | OR 52 | draw 5 | jockey Patrick McGettigan | trainer Noel C. Kelly (14d 0/4) | headgear - | last run 64 days | form 735006 | MARKET 3.1% | 09:00 median 19.00 | Matchbook 36.00
    comment: Winless in his last six, Sir Trancealot was a sixth last time out and a third five starts back, so he can run to a level, but a 64-day break and 130 lb leave him with plenty to prove.
    DATA: model 4.2% | style Prominent (led 3% of runs) | runs in data 8 | last 3: 13 Jul Killarney Flat 11.3f Good 14/14; 31 Aug Roscommon Flat 12.1f Good To Yielding 13/16; 1 Oct Bellewstown Flat 12.3f Soft To Heavy 6/11
    DATA against: Poor recent finishing positions
- Montevetro (hrs_54494314) | 3yo G | 135lb | OR 57 | draw 2 | jockey Jared Huggan(7) | trainer Denis Gerard Hogan (14d 1/17) | headgear p | last run 21 days | form 390807 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 36.00
    comment: Montevetro has been below par recently, finishing seventh last time out, and is winless in his last six, with a third six starts back his best finish in that spell.
    DATA: model 3.1% | style Held up (led 5% of runs) | runs in data 8 | last 3: 4 Oct Curragh Flat 8f Soft 8/16; 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 13/14 fig 22; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 7/10 fig 54
    DATA for: Best recent form figure 54, 6 lb above field average
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Not Even Maybe (hrs_31287669) | 6yo M | 122lb | OR 40 | draw 16 | jockey Shay Wallace(7) | trainer William Delahunty (14d 1/1) | headgear - | last run 287 days | form /94-65 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 36.00
    comment: Not Even Maybe is hard to fancy: winless in her last four, with a fifth last time out, a sixth two starts back and a ninth four starts back, and she returns after 287 days off.
    DATA: model 2.8% | style Held up (led 5% of runs) | runs in data 2 | last 3: 13 Feb Dundalk Flat 10.7f Standard 6/11; 20 Feb Dundalk Flat 10.7f Standard 5/14
    DATA for: Last-run finishing speed +3.3% vs that field (finished strongly); Carries 11 lb less than average
    DATA against: Official rating 40, 13 lb below field average; Returns from a 287-day break; Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Among The Pines (hrs_52205104) | 5yo G | 134lb | OR 52 | draw 4 | jockey Rory Mulligan | trainer Kieran Callaghan (14d 0/1) | headgear - | last run 28 days | form -06200 | MARKET 2.5% | 09:00 median 34.00 | Matchbook 30.00
    comment: He has run over today's trip and going and is fresh after 28 days off, but back-to-back unplaced runs are the worry.
    DATA: model 6.3% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 1 Oct Bellewstown Flat 12.3f Soft To Heavy 2/11; 12 Oct Roscommon Flat 12.2f Soft 10/16; 6 Nov Dundalk (AW) (IRE) Flat 12f Standard 10/10 fig 43
    DATA against: Best recent form figure 43, 5 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights)
- Ginnos Oasis (hrs_17393614224) | 3yo G | 129lb | OR 51 | draw 13 | jockey  | trainer Cian Hughes (14d 0/2) | headgear - | last run 44 days | form 009 | MARKET 2.4% | 09:00 median 21.00 | Matchbook 60.00
    comment: Ginnos Oasis is hard to fancy, having finished ninth last time out and unplaced in the two runs before, so he is winless in his last three starts.
    DATA: model 1.2% | style Held up (led 4% of runs) | runs in data 3 | last 3: 10 Oct Naas Flat 8f Soft 12/13; 18 Oct Leopardstown (IRE) Flat 9f Good 12/15; 21 Oct Navan (IRE) Flat 14f Yielding 9/12 fig 48
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Sonic Invader (hrs_50875342) | 4yo G | 141lb | OR 59 | draw 10 | jockey Nicola Burns(2) | trainer Noel Meade (14d 3/16) | headgear h (1st time) | last run 8 days | form -03370 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 46.00
    comment: Sonic Invader showed some promise with thirds three and four starts back, but he's unplaced last time out and yet to win in his last five, with only eight days since that run.
    DATA: model 12.0% | style Prominent (led 23% of runs) | runs in data 6 | last 3: 15 Jul Killarney Flat 14.4f Good 7/11; 6 Aug Leopardstown Flat 9f Good 17/22; 26 Nov Thurles (IRE) Hurdle 16f Good To Yielding 10/18
    DATA for: Official rating 59, 6 lb above field average; First-time headgear
    DATA against: Last-run finishing speed -4.3% vs that field (faded); Poor recent finishing positions; Carries 8 lb more than average
- Smoker Bellamy (hrs_52329256) | 3yo G | 138lb | OR 60 | draw 9 | jockey Mel Sheridan(7) | trainer Denis Gerard Hogan (14d 1/17) | headgear - | last run 100 days | form 076436 | MARKET 2.1% | 09:00 median 34.00 | Matchbook 44.00
    comment: Winless in his last six, Smoker Bellamy was sixth last time out and returns after 100 days off, which is a lot to ask; he has run over today's trip and going, and a third two starts back is the best of his form.
    DATA: model 11.5% | style Prominent (led 4% of runs) | runs in data 7 | last 3: 13 Jul Lingfield Flat 12f Standard 4/13; 23 Jul Southwell Flat 11.1f Standard 3/10; 26 Aug Wolverhampton Flat 12.2f Standard 6/11
    DATA for: Official rating 60, 7 lb above field average
    DATA against: Returns from a 100-day break
- Legato (hrs_17391875543) | 3yo G | 127lb | OR 49 | draw 12 | jockey  | trainer Michael Mulvany (14d 1/6) | headgear - | last run 16 days | form 0099 | MARKET 1.8% | 09:00 median 34.00 | Matchbook 55.00
    comment: Legato is hard to fancy, having finished ninth last time out and another ninth two starts back, and he is winless in his last four.
    DATA: model 1.3% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 21 Sep Listowel Flat 8f Yielding 11/14; 10 Oct Naas Flat 8f Soft 9/13; 18 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 9/13 fig 34
    DATA for: Carries 6 lb less than average
    DATA against: Best recent form figure 34, 14 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Whiskey And Beer (hrs_42296891) | 4yo G | 138lb | OR 56 | draw 1 | jockey Jimmy Dalton(4) | trainer Charles Coakley (14d 0/0) | headgear - | last run 49 days | form 0/0000 | MARKET 1.2% | 09:00 median 67.00 | Matchbook 80.00
    comment: Winless in his last five and unplaced each time, Whiskey And Beer returns after 49 days off, which raises fitness questions.
    DATA: model 3.4% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 21 Sep Listowel Flat 8f Yielding 12/15; 4 Oct Curragh Flat 8f Soft 11/16; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 41
    DATA against: Best recent form figure 41, 7 lb below field average; Recent figures 15 lb below its current mark (looks high in the weights); Poor recent finishing positions

## 8:30 Dundalk (AW) | race_id rac_32306631643 | Book Online At DundalkStadium.com Handicap
Flat |  | 1m4f | going Standard | AW | 6 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Aeronautic (hrs_40260612) | 5yo G | 140lb | OR 100 | draw 5 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 2/27) | headgear t | last run 125 days | form 7-3643 | MARKET 33.8% | 09:00 median 2.63 | Matchbook 2.78
    comment: A 125-day absence is the one reservation, but 140 lb off an official 100 looks manageable.
    DATA: model 28.5% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 16 Jun Ascot Flat 14.2f Good To Firm 4/16; 1 Aug Goodwood Flat 14f Good To Firm 3/13
    DATA for: Official rating 100, 10 lb above field average
    DATA against: Carries 10 lb more than average; Returns from a 125-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Serenity Blue (hrs_46295816) | 4yo G | 127lb | OR 87 | draw 3 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 3/18) | headgear - | last run 21 days | form 044143 | MARKET 24.8% | 09:00 median 3.50 | Matchbook 3.95
    comment: Serenity Blue is a hard horse to fancy, with just one win in his last six and four of those runs ending in a fourth or worse, though a third last time out and a win three starts back show he can still deliver.
    DATA: model 19.4% | style Midfield (led 5% of runs) | runs in data 8 | last 3: 9 Oct Dundalk Flat 12f Standard 1/7; 30 Oct Dundalk (AW) (IRE) Flat 12f Standard 4/9 fig 84; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 3/10 fig 86
    DATA for: Has won at this trip or further; Good recent finishing positions
- Tatateo (hrs_36614963) | 5yo G | 132lb | OR 92 | draw 4 | jockey Chris Hayes | trainer Denis Gerard Hogan (14d 1/17) | headgear tp | last run 7 days | form 2-1781 | MARKET 18.9% | 09:00 median 4.50 | Matchbook 5.30
    comment: Won last time out and quick back after seven days, Tatateo has two wins in his last five starts and has run over today's trip and going. The risk is a lofty 132 lb on an official mark of 92, with a pair of modest finishes in between.
    DATA: model 8.6% | style Held up (led 3% of runs) | runs in data 9 | last 3: 10 Oct Fairyhouse Chase 16.5f Good 6/6; 9 Nov Punchestown (IRE) Chase 16.5f Good To Yielding 7/7; 27 Nov Dundalk (AW) (IRE) Flat 16f Standard 1/9 fig 89
    DATA for: Best recent form figure 89, 4 lb above field average; Has won at this trip or further
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Star Harbour (hrs_23500323) | 8yo G | 128lb | OR 88 | draw 6 | jockey Camillus Byrne(10) | trainer Adrian McGuinness (14d 3/18) | headgear v | last run 7 days | form 230022 | MARKET 18.2% | 09:00 median 5.00 | Matchbook 5.10
    comment: Star Harbour has finished second in each of his last two starts, back on track after just seven days, and he has run over today's trip and going before.
    DATA: model 17.6% | style Midfield (led 4% of runs) | runs in data 14 | last 3: 21 Sep Listowel Flat 12f Yielding 12/15; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 2/10 fig 87; 27 Nov Dundalk (AW) (IRE) Flat 16f Standard 2/9 fig 87
    DATA for: Good recent finishing positions
    DATA against: Aged 8, older than most of this field
- Delta (hrs_43797138) | 4yo G | 128lb | OR 88 | draw 2 | jockey Nicola Burns(5) | trainer Denis Gerard Hogan (14d 1/17) | headgear tp | last run 7 days | form 402475 | MARKET 2.9% | 09:00 median 34.00 | Matchbook 38.00
    DATA: model 17.4% | style Prominent (led 3% of runs) | runs in data 6 | last 3: 15 Aug Tramore Flat 16f Good To Yielding 4/8; 25 Sep Listowel Flat 14f Good To Yielding 7/13; 27 Nov Dundalk (AW) (IRE) Flat 16f Standard 5/9 fig 78
    DATA against: Best recent form figure 78, 7 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights)
- Kilt (hrs_37860599) | 5yo G | 125lb | OR 85 | draw 1 | jockey Seamie Heffernan | trainer P. J. Rothwell (14d 1/34) | headgear - | last run 21 days | form 20/40- | MARKET 1.5% | 09:00 median 51.00 | Matchbook 85.00
    comment: Kilt is winless in his last four, unplaced last time out and again three starts back, with a fourth two runs ago his only recent signs of life bar a second four starts back.
    DATA: model 8.6% | style Held up (led 3% of runs) | runs in data 9 | last 3: 24 Sep Listowel Hurdle 16f Good 1/13; 10 Oct Fairyhouse Hurdle 16f Good 8/9; 13 Nov Cheltenham Hurdle 16.5f Good 8/16 fig 103
    DATA for: Carries 5 lb less than average
    DATA against: Official rating 85, 5 lb below field average; Pace: steady gallop likely, hard to come from off the pace
