# Card review packet: Dundalk (AW), 2026-12-16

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


## 4:30 Dundalk (AW) | race_id rac_32307698930 | Christmas Party Nights At Dundalk Stadium Handicap
Flat |  | 5f | going Standard | AW | 11 runners | rating band - | age 3yo+
DATA pace: Even - Two likely leaders (Ballysax Lil' Mick, Art Of Unity). A fair, even gallop is most likely.
- Collective Power (hrs_21714882) | 8yo G | 145lb | OR 75 | draw 6 | jockey Patrick McGettigan(5) | trainer Edward Lynam (14d 0/4) | headgear - | last run 12 days | form 382533 | MARKET 28.5% | 09:00 median 3.00 | Matchbook 3.25 | CHECK (skip line 2.85)
    comment: Collective Power arrives in fine heart, third on each of his last two outings and just 12 days since his latest run, with experience of both today's trip and the going.
    DATA: model 18.2% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 5/9 fig 74; 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 3/13 fig 78; 4 Dec Dundalk (AW) (IRE) Flat 5f Standard 3/11 fig 77
    DATA for: Best recent form figure 78, 17 lb above field average; Official rating 75, 17 lb above field average; Good recent finishing positions
    DATA against: Carries 14 lb more than average
- Jordan Breeze (hrs_53390176) | 4yo G | 132lb | OR 62 | draw 7 | jockey Robyn Donaghue-Leahy(7) | trainer Patrick J Flynn (14d 0/3) | headgear - | last run 35 days | form 678517 | MARKET 19.7% | 09:00 median 4.33 | Matchbook 4.80
    comment: Jordan Breeze signed off with a seventh last time out, though he won two starts back, and he has run over today's trip and going before.
    DATA: model 13.7% | style Prominent (led 5% of runs) | runs in data 10 | last 3: 15 Oct Curragh (IRE) Flat 5f Soft 5/17 fig 63; 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 1/14 fig 61; 11 Nov Dundalk (AW) (IRE) Flat 5f Standard 7/13 fig 60
    DATA for: Has won at this trip or further
- Cuban Grey (hrs_28533918) | 6yo G | 136lb | OR 66 | draw 9 | jockey Rory Mulligan(5) | trainer Patrick J McKenna (14d 0/2) | headgear tp | last run 5 days | form 808570 | MARKET 17.6% | 09:00 median 5.00 | Matchbook 5.10
    comment: Cuban Grey is winless in his last six, with a fifth three starts back his best finish, but he has run over today's trip and on this going and is back quickly after five days off.
    DATA: model 8.8% | style Prominent (led 4% of runs) | runs in data 20 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 5f Standard 5/13 fig 70; 4 Dec Dundalk (AW) (IRE) Flat 5f Standard 7/11 fig 60; 11 Dec Dundalk (AW) (IRE) Flat 6f Standard 11/13 fig 55
    DATA for: Best recent form figure 70, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 66, 8 lb above field average; Has won at this trip or further
    DATA against: Carries 5 lb more than average
- Saint Acclaim (hrs_66198846) | 3yo G | 141lb | OR 71 | draw 2 | jockey Seamie Heffernan | trainer Jordan Kidd (14d 0/0) | headgear t (1st time) | last run 19 days | form 02336 | MARKET 9.9% | 09:00 median 7.50 | Matchbook 10.50
    comment: The risk is a sixth last time out, still winless, under 141 lb.
    DATA: model 18.9% | style Prominent (led 4% of runs) | runs in data 5 | last 3: 21 Oct Navan (IRE) Flat 5f Yielding 3/9 fig 74; 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/8 fig 84; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/13 fig 68
    DATA for: Best recent form figure 84, 23 lb above field average; Recent figures 13 lb above its current mark (looks well handicapped); Official rating 71, 13 lb above field average; Good recent finishing positions; First-time headgear
    DATA against: Carries 10 lb more than average
- My Cubby Bear (hrs_55211184) | 3yo F | 141lb | OR 71 | draw 1 | jockey Adam Grant(7) | trainer Henry de Bromhead (14d 5/36) | headgear t (1st time) | last run 19 days | form 28-238 | MARKET 6.2% | 09:00 median 11.00 | Matchbook 20.00
    comment: My Cubby Bear is winless in her last five but has been in the frame three times, including a third two starts back, and she has run over today's trip and going. A eighth last time out and 141 lb from stall 1 hold her back, though only 19 days since that run keeps her fit.
    DATA: model 24.4% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 29 Sep Cork Flat 6f Soft 2/8; 7 Oct Navan Flat 5.8f Yielding 3/13; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 8/13 fig 66
    DATA for: Best recent form figure 66, 5 lb above field average; Official rating 71, 13 lb above field average; Good recent finishing positions; First-time headgear
    DATA against: Carries 10 lb more than average
- Harry's Hill (hrs_22250802) | 8yo G | 131lb | OR 61 | draw 11 | jockey Colin Keane | trainer Martin Hassett (14d 0/3) | headgear - | last run 35 days | form 109800 | MARKET 5.2% | 09:00 median 15.00 | Matchbook 19.00
    comment: The main risk is a poor recent spell, unplaced last time out 35 days ago, and carrying 131 lb from draw 11.
    DATA: model 2.7% | style Held up (led 4% of runs) | runs in data 13 | last 3: 15 Oct Curragh (IRE) Flat 5f Soft 8/17 fig 70; 1 Nov Curragh (IRE) Flat 5f Yielding To Soft 13/13 fig 53; 11 Nov Dundalk (AW) (IRE) Flat 5f Standard 11/13 fig 51
    DATA for: Best recent form figure 70, 9 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Poor recent finishing positions
- Shadow Of The Moon (hrs_54998111) | 4yo F | 137lb | OR 67 | draw 3 | jockey Nathan Crosse | trainer John James Feane (14d 0/2) | headgear - | last run 12 days | form 802009 | MARKET 3.9% | 09:00 median 21.00 | Matchbook 27.00
    comment: Shadow Of The Moon has run over today's trip and going and is back quickly after 12 days, with a second four starts back the best of her recent form, though she's yet to win and was ninth last time out.
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 28 Jun Curragh Flat 5f Good 13/16; 9 Sep Cork Flat 6f Good 13/22; 4 Dec Dundalk (AW) (IRE) Flat 5f Standard 9/11 fig 53
    DATA for: Official rating 67, 9 lb above field average
    DATA against: Best recent form figure 53, 8 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Poor recent finishing positions; Carries 6 lb more than average
- Ballysax Lil' Mick (hrs_30208199) | 8yo G | 119lb | OR 45 | draw 4 | jockey Killian Leonard | trainer Miss Katy Brown (14d 0/0) | headgear p | last run 56 days | form 605528 | MARKET 2.7% | 09:00 median 29.00 | Matchbook 44.00
    comment: Winless in his last six, Ballysax Lil' Mick was eighth last time out 56 days ago, and he has a second two starts back as his only real highlight.
    DATA: model 1.5% | style Leader (led 63% of runs) | runs in data 7 | last 3: 5 Sep Navan Flat 5f Good 5/18; 1 Oct Bellewstown Flat 5f Soft To Heavy 2/9; 21 Oct Navan (IRE) Flat 5f Yielding 8/8 fig 15
    DATA for: Carries 12 lb less than average
    DATA against: Best recent form figure 15, 46 lb below field average; Recent figures 30 lb below its current mark (looks high in the weights); Official rating 45, 13 lb below field average
- Phil's Dream (hrs_30208178) | 6yo G | 119lb | OR 45 | draw 8 | jockey Rory Cleary | trainer Adrian McGuinness (14d 1/15) | headgear tv | last run 14 days | form 058030 | MARKET 2.5% | 09:00 median 29.00 | Matchbook 48.00
    comment: He has run over today's trip and going and is back after 14 days, but 119 lb from draw 8 offers little encouragement.
    DATA: model 2.5% | style Held up (led 4% of runs) | runs in data 10 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 10/14 fig 42; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 3/11 fig 49; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 13/14 fig 29
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Carries 12 lb less than average
    DATA against: Best recent form figure 49, 12 lb below field average; Official rating 45, 13 lb below field average
- Luminessa (hrs_59862453) | 3yo F | 119lb | OR 36 | draw 10 | jockey Siobhan Rutledge | trainer Andrew Kinirons (14d 0/3) | headgear h (1st time) | last run 133 days | form 457088 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 75.00
    comment: Luminessa is winless in her last six, with two eighths most recently, and she returns after 133 days off, so she is hard to fancy.
    DATA: model 1.0% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 12 Jun Fairyhouse Flat 6f Good 10/16; 3 Aug Naas Flat 5f Good 8/15; 5 Aug Sligo Flat 6f Yielding 8/12
    DATA for: Carries 12 lb less than average; First-time headgear
    DATA against: Official rating 36, 22 lb below field average; Last-run finishing speed -2.2% vs that field (faded); Poor recent finishing positions; Returns from a 133-day break
- Art Of Unity (hrs_10782394) | 11yo G | 119lb | OR 40 | draw 5 | jockey Orla Tynan(7) | trainer Miss Katy Brown (14d 0/0) | headgear - | last run 211 days | form 0-3055 | MARKET 1.7% | 09:00 median 34.00 | Matchbook 100.00
    comment: Winless in his last five, Art Of Unity has finished fifth in each of his last two and a third four starts back, but he returns after 211 days off and has run over today's trip and going.
    DATA: model 1.6% | style Leader (led 43% of runs) | runs in data 4 | last 3: 19 Apr Curragh Flat 6f Soft 12/21; 9 May Naas Flat 5f Good 5/16; 19 May Cork Flat 5f Soft To Heavy 5/9
    DATA for: Carries 12 lb less than average
    DATA against: Official rating 40, 18 lb below field average; Returns from a 211-day break; Aged 11, older than most of this field

## 5:00 Dundalk (AW) | race_id rac_32307700867 | Happy Christmas From All At Dundalk Stadium Nursery Handicap
Flat |  | 7f | going Standard | AW | 17 runners | rating band - | age 2yo
DATA pace: Lone leader - Shafters Legacy is the only habitual front-runner and may be allowed an easy lead.
- Maxims Of Equity (hrs_17392264582) | 2yo F | 123lb | OR 54 | draw 4 | jockey Leigh Roche | trainer M. D. O'Callaghan (14d 0/1) | headgear t | last run 14 days | form 08662 | MARKET 12.9% | 09:00 median 5.25 | Matchbook 6.60 | CHECK (skip line 4.99)
    comment: Maxims Of Equity was second last time out, but before that she was sixth, sixth and eighth, and she is winless in her last five.
    DATA: model 3.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 29 Oct Punchestown (IRE) Flat 7f Yielding 6/11 fig 44; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/12 fig 54; 2 Dec Dundalk (AW) (IRE) Flat 8f Standard 2/9 fig 51
    DATA for: Carries 8 lb less than average
    DATA against: Official rating 54, 8 lb below field average
- Closefield Beau (hrs_65869559) | 2yo G | 138lb | OR 69 | draw 9 | jockey Nathan Crosse | trainer Daniel McLoughlin (14d 0/0) | headgear - | last run 26 days | form 844132 | MARKET 12.8% | 09:00 median 6.00 | Matchbook 6.00
    comment: Closefield Beau booked a second last time out, a third two starts back and a win three starts back, and he has run over today's trip and going before, so he arrives in rude health after 26 days off.
    DATA: model 9.9% | style Prominent (led 8% of runs) | runs in data 8 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 1/7 fig 67; 13 Nov Dundalk (AW) (IRE) Flat 8f Standard 3/6 fig 63; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/7 fig 73
    DATA for: Best recent form figure 73, 16 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 69, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Fire Thunder (hrs_64460256) | 2yo F | 138lb | OR 69 | draw 5 | jockey Reese Holohan(5) | trainer Denis Gerard Hogan (14d 2/17) | headgear - | last run 14 days | form 215253 | MARKET 11.4% | 09:00 median 6.00 | Matchbook 7.40
    comment: Fire Thunder arrives fresh from a third last time out just 14 days ago, with a second three starts back and a win five starts back, and she has run over today's trip and going before.
    DATA: model 8.3% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 15 Aug Newmarket Flat 7f Good To Firm 2/5; 26 Sep Newmarket Flat 7f Good To Firm 5/10; 2 Dec Dundalk (AW) (IRE) Flat 8f Standard 3/9 fig 66
    DATA for: Best recent form figure 66, 9 lb above field average; Official rating 69, 7 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Elzante (hrs_17391307108) | 2yo G | 130lb | OR 61 | draw 15 | jockey W. J. Lee | trainer Charles Byrnes (14d 0/7) | headgear v | last run 14 days | form 9005 | MARKET 7.6% | 09:00 median 9.00 | Matchbook 12.00
    comment: Elzante was a fifth last time out just 14 days ago and has run over today's distance and going before, but he is winless in his last four starts and was unplaced in the two runs before that fifth.
    DATA: model 3.3% | style Held up (led 5% of runs) | runs in data 4 | last 3: 20 Oct Curragh (IRE) Flat 6f Yielding 10/13 fig 44; 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 13/14 fig 46; 2 Dec Dundalk (AW) (IRE) Flat 8f Standard 5/9 fig 57
- Carafinn (hrs_65101379) | 2yo F | 143lb | OR 74 | draw 14 | jockey  | trainer Henry de Bromhead (14d 5/36) | headgear - | last run 26 days | form 445 | MARKET 7.4% | 09:00 median 9.00 | Matchbook 12.50
    comment: Carafinn is yet to win in her last three starts, but she's consistent, finishing fifth last time out, with a fourth two starts back and another fourth three starts back, and she has run over today's trip and going.
    DATA: model 17.7% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 14 Jun Cork Flat 6f Good 4/14; 9 Jul Leopardstown Flat 7.2f Good 4/13; 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/13 fig 58
    DATA for: Official rating 74, 12 lb above field average
    DATA against: Recent figures 16 lb below its current mark (looks high in the weights); Carries 12 lb more than average
- Proper Naughty (hrs_62169219) | 2yo F | 137lb | OR 68 | draw 17 | jockey Nicola Burns(5) | trainer Miss Natalia Lupini (14d 1/9) | headgear - | last run 7 days | form 3003 | MARKET 7.2% | 09:00 median 9.00 | Matchbook 12.50
    comment: The main risk is that she's yet to win in her last four starts, with 137 lb from stall 17 to carry.
    DATA: model 8.2% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 22 Aug Newmarket Flat 6f Good 13/18; 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 10/13 fig 46; 9 Dec Dundalk (AW) (IRE) Flat 6f Standard 3/13 fig 70
    DATA for: Best recent form figure 70, 13 lb above field average; Official rating 68, 6 lb above field average
    DATA against: Carries 6 lb more than average
- Sevengrandchildren (hrs_17393393108) | 2yo C | 123lb | OR 54 | draw 11 | jockey Rory Mulligan(5) | trainer Michael Mulvany (14d 1/8) | headgear t | last run 7 days | form 00096 | MARKET 5.6% | 09:00 median 12.00 | Matchbook 15.50
    comment: Winless in his last five, Sevengrandchildren was sixth last time out, a ninth two starts back and unplaced in the three runs before, so he is hard to fancy. Back within a week and having run over this trip and going, he offers little else from draw 11 off 123 lb.
    DATA: model 3.0% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/14 fig 47; 2 Dec Dundalk (AW) (IRE) Flat 8f Standard 9/9 fig 45; 9 Dec Dundalk (AW) (IRE) Flat 6f Standard 6/13 fig 52
    DATA for: Carries 8 lb less than average
    DATA against: Best recent form figure 52, 5 lb below field average; Official rating 54, 8 lb below field average; Poor recent finishing positions
- Armarone's Girl (hrs_17389196076) | 2yo F | 133lb | OR 64 | draw 12 | jockey Seamie Heffernan | trainer Cian Hughes (14d 0/3) | headgear - | last run 90 days | form 6007 | MARKET 5.6% | 09:00 median 11.00 | Matchbook 13.50
    comment: Armarone's Girl is winless in her last four, finishing seventh last time out, and returns after 90 days off, though she has run over today's trip before.
    DATA: model 2.2% | style Midfield (led 8% of runs) | runs in data 4 | last 3: 23 Aug Naas Flat 7f Good 14/16; 8 Sep Galway Flat 7f Soft 11/12; 17 Sep Naas Flat 8f Yielding 7/13
    DATA for: Last-run finishing speed +2.5% vs that field (finished strongly)
    DATA against: Poor recent finishing positions; Returns from a 90-day break
- Littlepacer (hrs_65287152) | 2yo F | 133lb | OR 64 | draw 13 | jockey Ben Coen | trainer J. P. Murtagh (14d 0/8) | headgear b (1st time) | last run 42 days | form 003514 | MARKET 5.3% | 09:00 median 12.00 | Matchbook 18.50
    comment: Littlepacer was a fourth last time out, and a winner two starts back, and she has run over today's trip and going before, though 42 days off and 133 lb from draw 13 leave her with plenty to prove.
    DATA: model 11.5% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 2 Oct Dundalk Flat 7f Standard 5/9; 19 Oct Gowran Park (IRE) Flat 7f Yielding 1/12 fig 65; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/7 fig 59
    DATA for: Best recent form figure 65, 8 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Cudawudashuda (hrs_66399459) | 2yo C | 126lb | OR 57 | draw 2 | jockey Chris Hayes | trainer M M Rice (14d 0/2) | headgear - | last run 58 days | form 67423 | MARKET 5.2% | 09:00 median 11.00 | Matchbook 19.50
    comment: Cudawudashuda arrives with a third last time out and a second two starts back, so he slipped a place last time, and he has run over today's trip. Yet he's winless in recent starts, has been off 58 days and carries 126 lb from draw 2.
    DATA: model 7.3% | style Held up (led 4% of runs) | runs in data 5 | last 3: 17 Sep Naas Flat 8f Yielding 4/10; 21 Sep Fairyhouse Flat 7f Good 2/6; 19 Oct Gowran Park (IRE) Flat 7f Yielding 3/12 fig 58
    DATA for: Last-run finishing speed +2.1% vs that field (finished strongly); Good recent finishing positions
- Mutamarid Lsk (hrs_65869573) | 2yo G | 122lb | OR 53 | draw 10 | jockey  | trainer Daniel James Murphy (14d 0/6) | headgear p (1st time) | last run 14 days | form 004246 | MARKET 4.2% | 09:00 median 15.00 | Matchbook 23.00
    comment: Sixth last time out, a fourth two starts back and a second three starts back show his form has tailed off, though he has run over today's trip and going before after just 14 days off.
    DATA: model 3.5% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/7 fig 55; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/12 fig 57; 2 Dec Dundalk (AW) (IRE) Flat 8f Standard 6/9 fig 49
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Carries 9 lb less than average; First-time headgear
    DATA against: Official rating 53, 9 lb below field average
- Se Per Caso (hrs_17395962017) | 2yo C | 133lb | OR 64 | draw 7 | jockey Declan McDonogh | trainer Joseph Patrick O'Brien (14d 5/22) | headgear - | last run 7 days | form 000 | MARKET 3.4% | 09:00 median 17.00 | Matchbook 32.00
    comment: He has run over today's trip and going, but that is about the only plus.
    DATA: model 4.6% | style Held up (led 8% of runs) | runs in data 3 | last 3: 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 30; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 13/14 fig 40; 9 Dec Dundalk (AW) (IRE) Flat 7f Standard 10/14 fig 48
    DATA for: Trainer 23% wins (5/22), last 14 days
    DATA against: Best recent form figure 48, 9 lb below field average; Recent figures 16 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Dear Theodosia (hrs_7000000518) | 2yo F | 122lb | OR 53 | draw 3 | jockey  | trainer Daniel McLoughlin (14d 0/0) | headgear - | last run 26 days | form 996316 | MARKET 3.0% | 09:00 median 23.00 | Matchbook 34.00
    comment: Dear Theodosia was sixth last time out, but she won two starts back and was third three starts back, and she has run over today's trip and going.
    DATA: model 3.3% | style Held up (led 4% of runs) | runs in data 8 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 6f Standard 3/8 fig 54; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 1/12 fig 57; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/7 fig 34
    DATA for: Recent figures 4 lb above its current mark (looks well handicapped); Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average
    DATA against: Official rating 53, 9 lb below field average
- Lucy's Promise (hrs_65519860) | 2yo F | 124lb | OR 55 | draw 1 | jockey Camillus Byrne(7) | trainer Adrian McGuinness (14d 1/15) | headgear - | last run 7 days | form 680378 | MARKET 2.9% | 09:00 median 26.00 | Matchbook 29.00
    comment: Lucy's Promise is winless in her last six, with an eighth last time out and a seventh before that, though she has run over today's trip and going and a third three starts back shows some ability. Back in just seven days from stall 1, she looks mid-pack at best off 124 lb.
    DATA: model 4.9% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 27 Aug Navan Flat 5.8f Good 3/8; 5 Sep Navan Flat 5.8f Good 7/13; 9 Dec Dundalk (AW) (IRE) Flat 6f Standard 8/13 fig 51
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 51, 6 lb below field average; Official rating 55, 7 lb below field average
- Silent Promise (hrs_17392277098) | 2yo F | 134lb | OR 65 | draw 6 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 1/15) | headgear - | last run 12 days | form 908 | MARKET 2.5% | 09:00 median 26.00 | Matchbook 38.00
    comment: Silent Promise is winless in her last three, finishing eighth last time out, unplaced two starts back and ninth three starts back, so she is hard to fancy.
    DATA: model 2.3% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 15 Oct Curragh (IRE) Flat 8f Soft 9/15 fig 51; 1 Nov Curragh (IRE) Flat 8f Yielding To Soft 12/23 fig 52; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 8/14 fig 48
    DATA against: Best recent form figure 52, 5 lb below field average; Recent figures 13 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Evie's Delight (hrs_17391407236) | 2yo F | 124lb | OR 55 | draw 16 | jockey Patrick McGettigan(5) | trainer Michael Mulvany (14d 1/8) | headgear - | last run 12 days | form 000 | MARKET 1.7% | 09:00 median 51.00 | Matchbook 50.00
    comment: Evie's Delight is winless and unplaced in each of her last three starts, so she is hard to fancy, though she is back quickly after 12 days and has run over today's trip and going before.
    DATA: model 0.6% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 1 Sep Gowran Park Flat 7f Yielding 15/16; 8 Sep Galway Flat 7f Soft 12/12; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 10/14 fig 41
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 41, 16 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Official rating 55, 7 lb below field average; Poor recent finishing positions
- Shafters Legacy (hrs_64294783) | 2yo F | 136lb | OR 67 | draw 8 | jockey Feenagh Moran(10) | trainer Andrew Slattery (14d 2/10) | headgear - | last run 7 days | form 80350 | MARKET 1.4% | 09:00 median 51.00 | Matchbook 65.00
    comment: Winless in her last five, Shafters Legacy was unplaced last time out, though a third three starts back shows some ability, and she has run over today's trip and going before.
    DATA: model 5.7% | style Leader (led 43% of runs) | runs in data 5 | last 3: 19 Jun Down Royal Flat 5f Soft 3/8; 17 Jul Down Royal Flat 5f Good 5/5; 9 Dec Dundalk (AW) (IRE) Flat 6f Standard 12/13 fig 53
    DATA for: Official rating 67, 5 lb above field average; Trainer 20% wins (2/10), last 14 days; Pace: may get an uncontested lead
    DATA against: Best recent form figure 53, 4 lb below field average; Recent figures 14 lb below its current mark (looks high in the weights); Carries 5 lb more than average

## 5:30 Dundalk (AW) | race_id rac_32307702804 | BAR 1 Betting Best Odds Overnight Handicap
Flat |  | 7f | going Standard | AW | 9 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Chicago Critic (hrs_37110857) | 5yo G | 141lb | OR 101 | draw 1 | jockey Ben Coen | trainer J. P. Murtagh (14d 0/8) | headgear - | last run 132 days | form 648446 | MARKET 23.0% | 09:00 median 3.50 | Matchbook 4.30 | CHECK (skip line 3.32)
    comment: The risk is a 132-day absence, and he is yet to win in his last six starts.
    DATA: model 15.2% | style Held up (led 3% of runs) | runs in data 4 | last 3: 6 Jun Epsom Downs Flat 7f Soft 4/8; 27 Jun York Flat 7f Good 4/6; 6 Aug Leopardstown Flat 8f Good 6/8
    DATA for: Official rating 101, 12 lb above field average
    DATA against: Trainer 0 wins from 8 runs, last 14 days; Carries 12 lb more than average; Returns from a 132-day break; Pace: steady gallop likely, hard to come from off the pace
- Go Just Do It (hrs_54463682) | 3yo C | 132lb | OR 92 | draw 9 | jockey J M Sheridan | trainer Joseph Patrick O'Brien (14d 5/22) | headgear - | last run 45 days | form 32-199 | MARKET 13.9% | 09:00 median 6.50 | Matchbook 6.20
    comment: The main risk is a 45-day break and 132 lb from stall nine.
    DATA: model 11.2% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 22 Apr Gowran Park Flat 7f Soft 1/7; 23 May Curragh Flat 8f Good 9/9; 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 9/9 fig 76
    DATA for: Trainer 23% wins (5/22), last 14 days; Has won at this trip or further
    DATA against: Recent figures 16 lb below its current mark (looks high in the weights)
- Big Gossey (hrs_20085702) | 9yo G | 138lb | OR 98 | draw 5 | jockey W. J. Lee | trainer Charles O'Brien (14d 0/3) | headgear - | last run 67 days | form 590252 | MARKET 13.8% | 09:00 median 5.50 | Matchbook 6.80
    DATA: model 30.3% | style Midfield (led 3% of runs) | runs in data 12 | last 3: 27 Sep Curragh Flat 6f Heavy 2/7; 4 Oct Curragh Flat 7f Soft 5/10; 10 Oct Naas Flat 5.9f Soft 2/9
    DATA for: Official rating 98, 9 lb above field average; Last-run finishing speed +2.3% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 9 lb more than average; Aged 9, older than most of this field
- Send Harry (hrs_46013667) | 4yo G | 120lb | OR 80 | draw 3 | jockey Rory Mulligan(5) | trainer Miss Evanna McCutcheon (14d 0/2) | headgear ht | last run 26 days | form 028102 | MARKET 13.7% | 09:00 median 6.50 | Matchbook 6.40
    DATA: model 10.2% | style Prominent (led 5% of runs) | runs in data 12 | last 3: 9 Oct Dundalk Flat 7f Standard 1/14; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 11/14 fig 70; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/12 fig 74
    DATA for: Has won at this trip or further; Good recent finishing positions; Carries 9 lb less than average
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Official rating 80, 9 lb below field average
- Goal Exceeded (hrs_36387393) | 5yo G | 119lb | OR 77 | draw 7 | jockey Reese Holohan(5) | trainer Adrian McGuinness (14d 1/15) | headgear t | last run 26 days | form 416003 | MARKET 11.5% | 09:00 median 7.00 | Matchbook 8.20
    comment: Goal Exceeded was third last time out, 26 days ago, and has a win five starts back, but he was unplaced in the two runs before that and a sixth four starts back is modest.
    DATA: model 4.1% | style Midfield (led 3% of runs) | runs in data 11 | last 3: 10 Oct Naas Flat 7f Soft 10/10; 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 20/25 fig 64; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 3/12 fig 78
    DATA for: Has won at this trip or further; Carries 10 lb less than average
    DATA against: Official rating 77, 12 lb below field average
- City House (hrs_35895608) | 5yo G | 122lb | OR 82 | draw 2 | jockey Cillian Rowan(10) | trainer Adrian McGuinness (14d 1/15) | headgear tv | last run 5 days | form 861258 | MARKET 10.6% | 09:00 median 8.50 | Matchbook 8.20
    comment: Beaten into eighth last time out and fifth the run before, City House has been going the wrong way since a second three starts back, and he returns after just five days.
    DATA: model 11.6% | style Held up (led 5% of runs) | runs in data 18 | last 3: 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 2/10 fig 84; 20 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/12 fig 77; 11 Dec Dundalk (AW) (IRE) Flat 6f Standard 8/13 fig 77
    DATA for: Best recent form figure 84, 8 lb above field average; Carries 7 lb less than average
    DATA against: Official rating 82, 7 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- She's A Nation (hrs_54178453) | 4yo F | 129lb | OR 89 | draw 4 | jockey Luke McAteer | trainer Rory Anthony Devine (14d 0/4) | headgear - | last run 225 days | form 13-09 | MARKET 6.3% | 09:00 median 13.75 | Matchbook 14.50
    comment: She's A Nation won four starts back but has since drifted, a third three starts back followed by an unplaced run and a ninth last time out, and a 225-day absence raises fitness doubts.
    DATA: model 4.1% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 3 Apr Curragh Flat 8f Soft To Heavy 10/10; 5 May Gowran Park Flat 9.5f Good To Yielding 9/9
    DATA against: Last-run finishing speed -6.0% vs that field (faded); Returns from a 225-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Daamberdiplomat (hrs_30469817) | 6yo G | 127lb | OR 87 | draw 8 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 1/15) | headgear h | last run 33 days | form 0761-8 | MARKET 5.0% | 09:00 median 11.00 | Matchbook 30.00
    comment: Eighth last time out after a win two starts back, Daamberdiplomat has run over today's trip and going and returns fresh after 33 days, but he's been inconsistent in his last five.
    DATA: model 9.1% | style Unknown | runs in data 1 | last 3: 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 8/10 fig 77
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Lightly raced: 1 run in our data, so the model has little to go on
- Wiltshire (hrs_30540783) | 6yo G | 134lb | OR 94 | draw 6 | jockey Jared Huggan(10) | trainer Denis Gerard Hogan (14d 2/17) | headgear b (1st time) | last run 14 days | form 000000 | MARKET 2.2% | 09:00 median 41.00 | Matchbook 40.00
    comment: The risk is plain: he hasn't finished in the frame lately, and he carries 134 lb from stall six.
    DATA: model 4.3% | style Held up (led 4% of runs) | runs in data 10 | last 3: 2 Oct Ascot Flat 6f Good To Firm 15/18; 10 Oct York Flat 6f Good To Soft 21/21; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 64
    DATA for: Official rating 94, 5 lb above field average; First-time headgear
    DATA against: Best recent form figure 64, 12 lb below field average; Recent figures 30 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace

## 6:00 Dundalk (AW) | race_id rac_32308016598 | Dundalk Stadium Gift Vouchers Available Online Handicap (Div I)
Flat |  | 7f | going Standard | AW | 17 runners | rating band 0-60 | age 3yo+
DATA pace: Lone leader - Desert Of The Sea is the only habitual front-runner and may be allowed an easy lead.
- One Cool Bear (hrs_53960053) | 3yo G | 142lb | OR 60 | draw 1 | jockey Camillus Byrne(7) | trainer Adrian McGuinness (14d 1/15) | headgear p | last run 14 days | form 323825 | MARKET 13.5% | 09:00 median 5.50 | Matchbook 5.70 | CHECK (skip line 5.22)
    comment: One Cool Bear has been placed in four of his last six, including a second two starts back, and he returns just 14 days after a fifth last time out, with experience of today's trip and going. Yet to win in that spell, though, and 142 lb is the main risk.
    DATA: model 10.9% | style Prominent (led 4% of runs) | runs in data 17 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 8/14 fig 53; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 2/11 fig 63; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 5/14 fig 63
    DATA for: Best recent form figure 63, 11 lb above field average; Official rating 60, 11 lb above field average
    DATA against: Carries 10 lb more than average
- Desert Of The Sea (hrs_46013611) | 5yo G | 132lb | OR 50 | draw 17 | jockey Rory Mulligan(5) | trainer T G McCourt (14d 0/9) | headgear tp | last run 12 days | form 506514 | MARKET 13.1% | 09:00 median 5.00 | Matchbook 6.40
    comment: Fit after just 12 days, Desert Of The Sea was fourth last time out and a winner two starts back, and he has run over today's trip and going before.
    DATA: model 8.2% | style Leader (led 72% of runs) | runs in data 13 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 40; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/14 fig 58; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 4/14 fig 52
    DATA for: Best recent form figure 58, 6 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped); Has won at this trip or further; Pace: may get an uncontested lead
    DATA against: Trainer 0 wins from 9 runs, last 14 days
- Chester Nimitz (hrs_43859977) | 4yo G | 141lb | OR 59 | draw 3 | jockey Danny O'Leary(10) | trainer Gerard O'Leary (14d 0/5) | headgear t | last run 14 days | form 090944 | MARKET 12.4% | 09:00 median 6.00 | Matchbook 6.20
    DATA: model 10.7% | style Midfield (led 5% of runs) | runs in data 9 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 9/14 fig 53; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 65; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 4/14 fig 63
    DATA for: Best recent form figure 65, 13 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 59, 10 lb above field average
    DATA against: Carries 9 lb more than average
- Profit Surge (hrs_44450672) | 5yo M | 135lb | OR 53 | draw 7 | jockey Colin Keane | trainer Ian Patrick Donoghue (14d 1/12) | headgear tv | last run 12 days | form 409066 | MARKET 8.7% | 09:00 median 8.00 | Matchbook 9.40
    comment: Profit Surge is yet to win in her last six starts, though back-to-back sixths and a quick 12-day turnaround show she's fit, and she has run over today's trip and going.
    DATA: model 5.5% | style Held up (led 4% of runs) | runs in data 15 | last 3: 9 Oct Dundalk Flat 7f Standard 12/14; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 55; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 6/13 fig 59
    DATA for: Best recent form figure 59, 7 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Has won at this trip or further
    DATA against: Poor recent finishing positions
- Roman Harry (hrs_36036714) | 6yo G | 142lb | OR 60 | draw 8 | jockey Patrick McGettigan(5) | trainer S M Duffy (14d 0/0) | headgear p | last run 21 days | form 982915 | MARKET 7.4% | 09:00 median 9.00 | Matchbook 12.00
    comment: Roman Harry is a fifth last time out, and a winner two starts back, so he arrives in fair recent form after 21 days off, and he has run over today's trip and going before. Mixed finishes before that and 142 lb from stall 8 keep him in the midfield bracket.
    DATA: model 16.5% | style Held up (led 4% of runs) | runs in data 11 | last 3: 10 Sep Laytown Flat 7f Standard 9/10; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 1/13 fig 58; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 56
    DATA for: Best recent form figure 58, 6 lb above field average; Official rating 60, 11 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average
- Ocean Echo (hrs_63875329) | 3yo G | 136lb | OR 54 | draw 12 | jockey Reese Holohan(5) | trainer Mark Fahey (14d 0/7) | headgear t | last run 14 days | form 600549 | MARKET 7.3% | 09:00 median 11.00 | Matchbook 10.00
    comment: Ocean Echo is winless in his last six and was ninth last time out, though a fourth two starts back and a fifth three starts back show he isn't far off, and he has run over today's trip and going.
    DATA: model 6.9% | style Midfield (led 8% of runs) | runs in data 12 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 56; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/8 fig 57; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 9/14 fig 57
    DATA for: Best recent form figure 57, 5 lb above field average; Official rating 54, 5 lb above field average
- Exceeding (hrs_37821560) | 5yo G | 122lb | OR 37 | draw 6 | jockey  | trainer Andrew Slattery (14d 2/10) | headgear t | last run 5 days | form 010093 | MARKET 7.2% | 09:00 median 9.00 | Matchbook 12.50
    comment: Exceeding rates a fair midfielder: he was third last time out only five days ago and has run over today's trip and going, but a ninth two starts back and a single win in his last six starts, a victory five starts back, show how inconsistent he has been.
    DATA: model 2.6% | style Midfield (led 29% of runs) | runs in data 7 | last 3: 10 Jun Limerick Flat 7f Yielding 11/13; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 9/14 fig 30; 11 Dec Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 43
    DATA for: Recent figures 6 lb above its current mark (looks well handicapped); Trainer 20% wins (2/10), last 14 days; Has won at this trip or further; Carries 10 lb less than average
    DATA against: Best recent form figure 43, 9 lb below field average; Official rating 37, 12 lb below field average
- Thaloria (hrs_52995131) | 4yo F | 142lb | OR 60 | draw 11 | jockey Kian McNally(10) | trainer Miss Natalia Lupini (14d 1/9) | headgear - | last run 14 days | form 046605 | MARKET 6.8% | 09:00 median 10.00 | Matchbook 12.50
    comment: The risk is a winless run in her last six, with a fifth last time out her best recent finish bar one.
    DATA: model 8.0% | style Midfield (led 4% of runs) | runs in data 12 | last 3: 11 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 59; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 13/13 fig 37; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 5/14 fig 61
    DATA for: Best recent form figure 61, 9 lb above field average; Official rating 60, 11 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average
- Phoenix Pairc (hrs_52962805) | 4yo F | 142lb | OR 60 | draw 16 | jockey W. J. Lee | trainer W. McCreery (14d 0/2) | headgear t | last run 14 days | form 716350 | MARKET 6.4% | 09:00 median 11.00 | Matchbook 12.50
    comment: The risk is a modest recent trend, unplaced last time and a fifth two starts back, with 142 lb to carry from stall 16.
    DATA: model 9.3% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 65; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/13 fig 60; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 14/14 fig 38
    DATA for: Best recent form figure 65, 13 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 60, 11 lb above field average; Has won at this trip or further
    DATA against: Carries 10 lb more than average
- Push Harder (hrs_54712406) | 3yo F | 127lb | OR 45 | draw 4 | jockey Robbie Colgan | trainer Chris Timmons (14d 0/2) | headgear t | last run 157 days | form 53-673 | MARKET 4.0% | 09:00 median 15.00 | Matchbook 26.00
    comment: Push Harder was third last time out and another third four starts back, yet she is winless in her last five and has finished seventh and sixth in between.
    DATA: model 4.1% | style Midfield (led 4% of runs) | runs in data 3 | last 3: 23 Apr Dundalk Flat 8f Standard 6/10; 14 Jun Cork Flat 8f Good 7/12; 12 Jul Dundalk Flat 7f Standard 3/11
    DATA against: Returns from a 157-day break
- All Hail (hrs_53081217) | 3yo G | 130lb | OR 48 | draw 5 | jockey Siobhan Rutledge | trainer John McConnell (14d 2/24) | headgear p (1st time) | last run 19 days | form 804007 | MARKET 3.0% | 09:00 median 26.00 | Matchbook 28.00
    comment: All Hail is winless in his last six, with a seventh last time out and a fourth four starts back his best recent efforts, though he has run over today's trip and going and returns after 19 days.
    DATA: model 3.6% | style Held up (led 4% of runs) | runs in data 10 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 12/13 fig 46; 20 Nov Dundalk (AW) (IRE) Flat 6f Standard 10/14 fig 40; 27 Nov Dundalk (AW) (IRE) Flat 6f Standard 7/13 fig 44
    DATA for: First-time headgear
    DATA against: Best recent form figure 46, 6 lb below field average; Poor recent finishing positions
- Spirit Of Eagles (hrs_31451448) | 6yo M | 125lb | OR 43 | draw 10 | jockey Declan McDonogh | trainer William Delahunty (14d 0/3) | headgear - | last run 47 days | form 386890 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 40.00
    comment: Winless in her last six, Spirit Of Eagles was unplaced last time out and a ninth two starts back, though she has run over today's trip and going, and a third six starts back is her best recent effort.
    DATA: model 2.8% | style Held up (led 5% of runs) | runs in data 10 | last 3: 7 Aug Gowran Park Flat 7f Good 8/12; 10 Sep Laytown Flat 6f Standard 9/10; 30 Oct Dundalk (AW) (IRE) Flat 5f Standard 12/14 fig 34
    DATA for: Carries 7 lb less than average
    DATA against: Best recent form figure 34, 18 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 43, 6 lb below field average; Poor recent finishing positions
- Trovao Dourado (hrs_7000002520) | 4yo G | 123lb | OR 41 | draw 9 | jockey Nathan Crosse | trainer Ciaran Murphy (14d 0/7) | headgear - | last run 12 days | form 500507 | MARKET 2.3% | 09:00 median 29.00 | Matchbook 40.00
    comment: Winless in his last six, Trovao Dourado was seventh last time out, 12 days ago, and has finished a fifth three starts back as his best recent effort, so he is hard to fancy.
    DATA: model 2.4% | style Held up (led 4% of runs) | runs in data 6 | last 3: 6 Nov Dundalk (AW) (IRE) Flat 5f Standard 5/5 fig 39; 20 Nov Dundalk (AW) (IRE) Flat 12f Standard 12/14 fig 16; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 7/13 fig 46
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Carries 9 lb less than average
    DATA against: Best recent form figure 46, 6 lb below field average; Official rating 41, 8 lb below field average
- Draiocht (hrs_44295377) | 6yo G | 122lb | OR 38 | draw 14 | jockey  | trainer T J O'Mara (14d 0/0) | headgear h | last run 65 days | form 436958 | MARKET 2.1% | 09:00 median 29.00 | Matchbook 50.00
    comment: Draiocht is winless in his last six, beaten in eighth last time out after a ninth and a fifth, and returns from 65 days off.
    DATA: model 3.5% | style Midfield (led 3% of runs) | runs in data 6 | last 3: 8 Sep Galway Flat 7f Soft 9/11; 5 Oct Killarney Flat 8.1f Soft 5/15; 12 Oct Roscommon Flat 7.5f Soft 8/13
    DATA for: Carries 10 lb less than average
    DATA against: Official rating 38, 11 lb below field average
- Hasiyna (hrs_31188213) | 6yo M | 122lb | OR 40 | draw 2 | jockey Nicola Burns(5) | trainer John McConnell (14d 2/24) | headgear - | last run 14 days | form 790090 | MARKET 1.8% | 09:00 median 41.00 | Matchbook 46.00
    comment: Winless in her last six, Hasiyna has finished unplaced last time out and has been no better than a seventh in that spell, so she is hard to fancy.
    DATA: model 2.0% | style Midfield (led 4% of runs) | runs in data 9 | last 3: 23 Oct Dundalk (AW) (IRE) Flat 6f Standard 13/14 fig 31; 27 Nov Dundalk (AW) (IRE) Flat 5f Standard 9/11 fig 23; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 11/14 fig 47
    DATA for: Recent figures 7 lb above its current mark (looks well handicapped); Carries 10 lb less than average
    DATA against: Best recent form figure 47, 5 lb below field average; Official rating 40, 9 lb below field average; Poor recent finishing positions
- Pure Valour (hrs_62583115) | 4yo F | 122lb | OR 35 | draw 13 | jockey  | trainer J G Coogan (14d 0/2) | headgear b (1st time) | last run 21 days | form 760600 | MARKET 1.0% | 09:00 median 51.00 | Matchbook 180.00
    comment: Pure Valour is winless in her last six, with unplaced efforts last time out and two starts back and no finish better than sixth, so she is hard to fancy. She has run over today's trip and going and is back after 21 days, but 122 lb from stall 13 looks a lot to ask.
    DATA: model 1.1% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 16 Aug Curragh Flat 5f Good 6/11; 29 Aug Curragh Flat 6f Yielding 17/19; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 11/14 fig 26
    DATA for: Carries 10 lb less than average; First-time headgear
    DATA against: Best recent form figure 26, 26 lb below field average; Recent figures 9 lb below its current mark (looks high in the weights); Official rating 35, 14 lb below field average; Poor recent finishing positions
- Ballysax Boo (hrs_17389579900) | 3yo F | 132lb | OR 50 | draw 15 | jockey Killian Leonard | trainer Miss Katy Brown (14d 0/0) | headgear - | last run 57 days | form 9070 | MARKET 0.8% | 09:00 median 67.00 | Matchbook 200.00
    comment: Ballysax Boo is winless in her last four, with unplaced efforts last time out and three starts back plus a seventh two starts back, and she returns after 57 days off. She has run over today's trip and drops in at an official 50, but 132 lb from stall 15 is a lot to ask.
    DATA: model 1.8% | style Midfield (led 4% of runs) | runs in data 4 | last 3: 26 Sep Curragh Flat 9f Yielding 16/17; 10 Oct Naas Flat 8f Soft 7/13; 20 Oct Curragh (IRE) Flat 10f Yielding 21/24
    DATA against: Poor recent finishing positions

## 6:30 Dundalk (AW) | race_id rac_32307704741 | Dundalk Stadium Gift Vouchers Available Online Handicap (Div II)
Flat |  | 7f | going Standard | AW | 17 runners | rating band 0-60 | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Sedro Woolley (hrs_52205090) | 4yo G | 138lb | OR 55 | draw 14 | jockey W. J. Lee | trainer W. McCreery (14d 0/2) | headgear v | last run 21 days | form -56712 | MARKET 21.2% | 09:00 median 3.00 | Matchbook 4.40 | CHECK (skip line 2.85)
    comment: Sedro Woolley arrives in good heart, a second last time out and a winner two starts back, with 21 days since that run and experience of today's trip and going.
    DATA: model 13.1% | style Midfield (led 5% of runs) | runs in data 5 | last 3: 12 Apr Leopardstown Flat 8f Yielding 7/20; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 59; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 2/14 fig 56
    DATA for: Best recent form figure 59, 9 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 55, 7 lb above field average; Last-run finishing speed +3.1% vs that field (finished strongly); Has won at this trip or further; Good recent finishing positions
    DATA against: Carries 6 lb more than average
- Hooves Your Daddy (hrs_53328366) | 3yo F | 137lb | OR 54 | draw 16 | jockey Camillus Byrne(7) | trainer Jarlath P Fahey (14d 0/2) | headgear - | last run 7 days | form 600452 | MARKET 13.5% | 09:00 median 5.00 | Matchbook 6.60
    DATA: model 17.2% | style Held up (led 5% of runs) | runs in data 8 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 4/14 fig 60; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 50; 9 Dec Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 58
    DATA for: Best recent form figure 60, 10 lb above field average; Recent figures 6 lb above its current mark (looks well handicapped); Official rating 54, 6 lb above field average
    DATA against: Carries 5 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- This Guy (hrs_51897622) | 3yo G | 140lb | OR 57 | draw 5 | jockey Joseph Harnett(7) | trainer Mark Fahey (14d 0/7) | headgear tp | last run 14 days | form 678462 | MARKET 8.8% | 09:00 median 9.00 | Matchbook 8.60
    comment: The risk is a winless run in his last six, with 140 lb to carry from stall five.
    DATA: model 8.2% | style Prominent (led 4% of runs) | runs in data 9 | last 3: 29 May Down Royal Flat 5f Good 4/10; 19 Jun Down Royal Flat 5f Soft 6/7; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 2/14 fig 62
    DATA for: Best recent form figure 62, 12 lb above field average; Recent figures 5 lb above its current mark (looks well handicapped); Official rating 57, 9 lb above field average
    DATA against: Carries 8 lb more than average
- Whistling Jamesie (hrs_55453965) | 3yo G | 134lb | OR 51 | draw 2 | jockey Ben Coen | trainer Miss Natalia Lupini (14d 1/9) | headgear v | last run 12 days | form 050094 | MARKET 8.6% | 09:00 median 9.00 | Matchbook 9.20
    comment: Fourth last time out and back quickly after 12 days, Whistling Jamesie has run over today's trip and on this going, but he's yet to win in his last six starts and was only ninth two runs back.
    DATA: model 4.3% | style Held up (led 8% of runs) | runs in data 8 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 12/13 fig 30; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 9/14 fig 46; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 4/13 fig 59
    DATA for: Best recent form figure 59, 9 lb above field average; Recent figures 8 lb above its current mark (looks well handicapped)
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Liamo (hrs_36809577) | 5yo G | 123lb | OR 40 | draw 8 | jockey Jimmy Dalton(7) | trainer Brendan Maurice Walsh (14d 0/5) | headgear tp | last run 7 days | form 205643 | MARKET 7.5% | 09:00 median 11.00 | Matchbook 9.80
    comment: Liamo bounces back quickly after seven days, having finished third last time out, and he has run over today's trip and on this going before.
    DATA: model 5.2% | style Prominent (led 5% of runs) | runs in data 8 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 37; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/14 fig 43; 9 Dec Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 42
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 43, 7 lb below field average; Official rating 40, 8 lb below field average
- Four Blondes (hrs_36387379) | 5yo M | 139lb | OR 56 | draw 1 | jockey Siobhan Rutledge | trainer Ross O'Sullivan (14d 3/14) | headgear - | last run 28 days | form 569036 | MARKET 6.4% | 09:00 median 11.00 | Matchbook 14.50
    comment: A third two starts back is her best recent finish, though she is yet to win in her last six outings.
    DATA: model 8.8% | style Midfield (led 4% of runs) | runs in data 8 | last 3: 7 Oct Navan Flat 5.8f Yielding 10/22; 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 60; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 53
    DATA for: Best recent form figure 60, 10 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped); Official rating 56, 8 lb above field average; Trainer 21% wins (3/14), last 14 days
    DATA against: Carries 7 lb more than average
- Aughlish (hrs_62101641) | 3yo F | 133lb | OR 50 | draw 11 | jockey Colin Keane | trainer Ms Claire O'Connell (14d 0/7) | headgear - | last run 7 days | form 000676 | MARKET 6.1% | 09:00 median 11.00 | Matchbook 15.00
    comment: Aughlish is winless in her last six, though a sixth last time out and a quick seven-day turnaround show she's fit, and she has run over today's trip and going before.
    DATA: model 5.6% | style Prominent (led 8% of runs) | runs in data 12 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 6f Standard 6/8 fig 54; 2 Dec Dundalk (AW) (IRE) Flat 6f Standard 7/14 fig 52; 9 Dec Dundalk (AW) (IRE) Flat 7f Standard 6/14 fig 51
    DATA for: Best recent form figure 54, 4 lb above field average; Recent figures 4 lb above its current mark (looks well handicapped)
    DATA against: Poor recent finishing positions
- Una Matata (hrs_37701258) | 5yo M | 139lb | OR 56 | draw 17 | jockey Adam Caffrey | trainer Adrian McGuinness (14d 1/15) | headgear - | last run 40 days | form 507360 | MARKET 5.5% | 09:00 median 13.00 | Matchbook 17.50
    comment: Una Matata is winless in her last six, yet a third three starts back shows she can pick up a cheque, and she has run over today's trip and going before.
    DATA: model 7.3% | style Prominent (led 8% of runs) | runs in data 18 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 7f Standard 3/14 fig 65; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 6/13 fig 54; 6 Nov Dundalk (AW) (IRE) Flat 8f Standard 11/14 fig 46
    DATA for: Best recent form figure 65, 15 lb above field average; Recent figures 9 lb above its current mark (looks well handicapped); Official rating 56, 8 lb above field average; Has won at this trip or further
    DATA against: Last-run finishing speed -2.8% vs that field (faded); Carries 7 lb more than average
- Leannespour (hrs_56559216) | 3yo F | 123lb | OR 40 | draw 6 | jockey Chris Hayes | trainer Edward Lynam (14d 0/4) | headgear p (1st time) | last run 7 days | form 485740 | MARKET 4.9% | 09:00 median 15.00 | Matchbook 17.50
    comment: Leannespour has been quick to return, back after seven days, and has run over today's trip and on this going, but she is winless in her last six and unplaced last time, with a fourth two starts back her best recent effort.
    DATA: model 4.4% | style Held up (led 5% of runs) | runs in data 7 | last 3: 25 Sep Dundalk Flat 8f Standard 7/14; 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 4/13 fig 39; 9 Dec Dundalk (AW) (IRE) Flat 7f Standard 12/14 fig 24
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Best recent form figure 39, 11 lb below field average; Official rating 40, 8 lb below field average; Pace: steady gallop likely, hard to come from off the pace
- U S S Constitution (hrs_29227303) | 6yo G | 139lb | OR 56 | draw 9 | jockey James Ryan | trainer T G McCourt (14d 0/9) | headgear p (1st time) | last run 12 days | form 135607 | MARKET 3.6% | 09:00 median 19.00 | Matchbook 27.00
    comment: Beaten in his last three, including a seventh last time out 12 days ago, this gelding has slipped since winning six starts back, though he has run over today's trip and going before.
    DATA: model 6.6% | style Midfield (led 4% of runs) | runs in data 6 | last 3: 27 May Kempton Flat 8f Standard To Slow 6/14; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 10/14 fig 48; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 7/14 fig 54
    DATA for: Best recent form figure 54, 4 lb above field average; Official rating 56, 8 lb above field average; Has won at this trip or further; First-time headgear
    DATA against: Trainer 0 wins from 9 runs, last 14 days; Poor recent finishing positions; Carries 7 lb more than average
- Alex Belardo (hrs_36035937) | 5yo G | 138lb | OR 55 | draw 7 | jockey Nicola Burns(5) | trainer John McConnell (14d 2/24) | headgear v | last run 7 days | form 106708 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 28.00
    comment: Beaten in each of his last five outings after a win six starts back, Alex Belardo has run over today's trip and on this going and is back quickly after seven days, but an eighth last time out shows he's slipping.
    DATA: model 6.8% | style Prominent (led 3% of runs) | runs in data 12 | last 3: 28 Sep Down Royal Flat 7.1f Good To Yielding 7/14; 12 Oct Roscommon Flat 7.5f Soft 10/14; 9 Dec Dundalk (AW) (IRE) Flat 7f Standard 8/14 fig 52
    DATA for: Official rating 55, 7 lb above field average; Has won at this trip or further
    DATA against: Poor recent finishing positions; Carries 6 lb more than average
- Hastily (hrs_24686312) | 7yo M | 129lb | OR 46 | draw 15 | jockey Killian Leonard | trainer Tom McGuinness (14d 0/4) | headgear p | last run 7 days | form 965917 | MARKET 2.9% | 09:00 median 29.00 | Matchbook 30.00
    DATA: model 5.6% | style Midfield (led 5% of runs) | runs in data 12 | last 3: 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 9/13 fig 33; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 51; 9 Dec Dundalk (AW) (IRE) Flat 7f Standard 7/14 fig 42
    DATA for: Recent figures 5 lb above its current mark (looks well handicapped); Has won at this trip or further
- Pick A Window (hrs_53743242) | 4yo G | 123lb | OR 38 | draw 4 | jockey  | trainer Seamus G O'Donnell (14d 0/0) | headgear - | last run 42 days | form 058005 | MARKET 2.4% | 09:00 median 34.00 | Matchbook 40.00
    comment: Pick A Window is hard to fancy, winless in his last six with a fifth last time out his best recent effort, and he returns after 42 days off. He has run over today's trip and going, and an official mark of 38 is low, but he carries 123 lb from draw 4.
    DATA: model 1.1% | style Prominent (led 5% of runs) | runs in data 7 | last 3: 22 Jul Naas Flat 8f Good 17/18; 9 Sep Cork Flat 7f Good 22/22; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 5/13 fig 37
    DATA for: Carries 9 lb less than average
    DATA against: Best recent form figure 37, 13 lb below field average; Official rating 38, 10 lb below field average
- River Derwent (hrs_22939973) | 8yo G | 123lb | OR 37 | draw 13 | jockey  | trainer Thomas Coyle (14d 0/2) | headgear - | last run 21 days | form 040045 | MARKET 2.3% | 09:00 median 34.00 | Matchbook 40.00
    comment: He has run over today's trip and going before and returns after 21 days, but he carries 123 lb from stall 13.
    DATA: model 1.5% | style Held up (led 4% of runs) | runs in data 9 | last 3: 25 Sep Dundalk Flat 8f Standard 11/14; 4 Nov Dundalk (AW) (IRE) Flat 7f Standard 4/13 fig 39; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 34
    DATA for: Last-run finishing speed +7.6% vs that field (finished strongly); Carries 9 lb less than average
    DATA against: Best recent form figure 39, 11 lb below field average; Official rating 37, 11 lb below field average; Aged 8, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Never Mind Me (hrs_37890405) | 5yo G | 130lb | OR 47 | draw 12 | jockey Seamie Heffernan | trainer David Geraghty (14d 0/0) | headgear - | last run 82 days | form 790/00 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 100.00
    comment: Without a win in his last five starts, with a seventh five starts back and a ninth four starts back the best of it, Never Mind Me returns after 82 days off.
    DATA: model 1.0% | style Prominent (led 8% of runs) | runs in data 2 | last 3: 15 Aug Dundalk Flat 8f Standard 13/14; 25 Sep Dundalk Flat 8f Standard 13/14
    DATA against: Last-run finishing speed -3.1% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Anaverna (hrs_65519895) | 3yo F | 128lb | OR 45 | draw 10 | jockey Rory Mulligan(5) | trainer M M Rice (14d 0/2) | headgear t | last run 7 days | form 00090 | MARKET 0.9% | 09:00 median 51.00 | Matchbook 200.00
    comment: Anaverna is winless in her last five, unplaced last time out and a ninth two starts back, so she is hard to fancy back quickly after just seven days.
    DATA: model 2.5% | style Held up (led 5% of runs) | runs in data 5 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 14/14 fig 31; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 9/9; 9 Dec Dundalk (AW) (IRE) Flat 8f Standard 13/14 fig 34
    DATA against: Best recent form figure 34, 16 lb below field average; Recent figures 11 lb below its current mark (looks high in the weights); Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Kayamite (hrs_42615951) | 4yo F | 123lb | OR 36 | draw 3 | jockey  | trainer Chris Timmons (14d 0/2) | headgear tb (1st time) | last run 7 days | form 803000 | MARKET 0.9% | 09:00 median 51.00 | Matchbook 200.00
    comment: Kayamite is hard to fancy, unplaced in her last three outings and yet to win in her last six, with a third four starts back her only top-three finish. She has run over today's trip and going and is back quickly after seven days, but she carries 123 lb from draw 3.
    DATA: model 1.0% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 19 Oct Gowran Park (IRE) Flat 8.5f Soft 14/16 fig 10; 29 Oct Punchestown (IRE) Flat 7f Yielding 10/11 fig 12; 9 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 10/12 fig 26
    DATA for: Carries 9 lb less than average; First-time headgear
    DATA against: Best recent form figure 26, 24 lb below field average; Recent figures 10 lb below its current mark (looks high in the weights); Official rating 36, 12 lb below field average; Poor recent finishing positions

## 7:00 Dundalk (AW) | race_id rac_32307706678 | BAR 1 Casino Slots Games & Live Casino Race
Flat |  | 1m | going Standard | AW | 8 runners | rating band - | age 2yo
DATA pace: Even - Two likely leaders (Tosca No Candis, Waysong). A fair, even gallop is most likely.
- Celestial Order (hrs_17393765459) | 2yo F | 131lb | OR - | draw 7 | jockey Ben Coen | trainer Miss Natalia Lupini (14d 1/9) | headgear - | last run 21 days | form 71 | MARKET 38.7% | 09:00 median 2.15 | Matchbook 2.26
    comment: Celestial Order arrives in good heart after winning last time out, a fresh 21 days ago, and has run over today's trip and going before, so she looks a strong threat from stall seven. The risk is a seventh two starts back and the 131 lb she must carry.
    DATA: model 15.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 15 Oct Curragh (IRE) Flat 8f Soft 7/15 fig 51; 25 Nov Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 73
    DATA for: Best recent form figure 73, 18 lb above field average; Last-run finishing speed +3.8% vs that field (finished strongly)
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Larry Curly Moe (hrs_17395084854) | 2yo C | 136lb | OR - | draw 2 | jockey Wayne Lordan | trainer Robson De Aguiar (14d 2/8) | headgear - | last run 26 days | form 1 | MARKET 30.4% | 09:00 median 2.69 | Matchbook 2.90
    DATA: model 23.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 20 Nov Dundalk (AW) (IRE) Flat 8f Standard 1/13 fig 67
    DATA for: Best recent form figure 67, 12 lb above field average; Trainer 25% wins (2/8), last 14 days; Has won at this trip or further
    DATA against: Lightly raced: 1 run in our data, so the model has little to go on
- Tosca No Candis (hrs_64555743) | 2yo F | 131lb | OR 89 | draw 5 | jockey Donagh O'Connor | trainer Robson De Aguiar (14d 2/8) | headgear - | last run 26 days | form 551764 | MARKET 16.8% | 09:00 median 4.50 | Matchbook 5.60
    comment: She has run over today's trip and going before, and the main reservation is a modest run of recent finishes.
    DATA: model 18.7% | style Leader (led 23% of runs) | runs in data 6 | last 3: 15 Aug Dundalk Flat 6f Standard 1/14; 29 Aug Curragh Flat 8f Yielding 7/10; 27 Sep Curragh Flat 7f Heavy 6/8
    DATA for: Trainer 25% wins (2/8), last 14 days
    DATA against: Last-run finishing speed -4.4% vs that field (faded)
- Bull Market (hrs_17395779492) | 2yo C | 131lb | OR - | draw 6 | jockey W. J. Lee | trainer Henry de Bromhead (14d 5/36) | headgear - | last run - days | form - | MARKET 8.5% | 09:00 median 9.50 | Matchbook 10.00
    comment: Bull Market is totally unexposed on debut, so there's no form to lean on and plenty of scope for improvement. The colt carries 131 lb from stall six, and his first run will reveal plenty about what he can do.
    DATA: model 8.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Waysong (hrs_17393665331) | 2yo G | 131lb | OR 68 | draw 3 | jockey J M Sheridan | trainer Diego Dias (14d 0/2) | headgear b | last run 19 days | form 58D | MARKET 3.0% | 09:00 median 19.00 | Matchbook 55.00
    comment: Waysong is hard to fancy, being winless in his last three starts, with a disqualification last time out after an eighth and a fifth before that.
    DATA: model 9.6% | style Leader (led 57% of runs) | runs in data 3 | last 3: 11 Oct Naas Flat 5.9f Soft 5/7; 13 Nov Dundalk (AW) (IRE) Flat 6f Standard 8/11 fig 44; 27 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/9 fig 53
- Miyamoto Musashi (hrs_17391309194) | 2yo G | 131lb | OR - | draw 4 | jockey Robbie Colgan | trainer Ms Sheila Lavery (14d 1/3) | headgear - | last run - days | form - | MARKET 1.3% | 09:00 median 51.00 | Matchbook 50.00
    comment: Miyamoto Musashi is unexposed on debut with no form to assess, so he remains open to improvement. He carries 131 lb from stall four, and his first public run should reveal plenty.
    DATA: model 8.8% | style Unknown | runs in data 0 | last 3: none in our data
    DATA against: Lightly raced: 0 runs in our data, so the model has little to go on
- Alpha Betty (hrs_17392880995) | 2yo F | 126lb | OR - | draw 8 | jockey Rory Cleary | trainer C. W. J. Farrell (14d 0/1) | headgear - | last run 68 days | form 40 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    comment: Alpha Betty has run over today's trip and going before, and her fourth two starts back is the better of her recent efforts.
    DATA: model 8.8% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 28 Sep Down Royal Flat 7.1f Good To Yielding 4/8; 9 Oct Dundalk Flat 7f Standard 10/14
    DATA against: Last-run finishing speed -3.5% vs that field (faded); Lightly raced: 2 runs in our data, so the model has little to go on
- Shadiya (hrs_17396506463) | 2yo F | 126lb | OR - | draw 1 | jockey Conor Cusack(7) | trainer Henry de Bromhead (14d 5/36) | headgear - | last run 12 days | form 0 | MARKET 0.6% | 09:00 median 101.00 | Matchbook 300.00
    comment: Shadiya was unplaced last time out just 12 days ago and is yet to win in her recent form, so she is hard to fancy.
    DATA: model 6.4% | style Held up (led 8% of runs) | runs in data 1 | last 3: 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 12/14 fig 28
    DATA against: Best recent form figure 28, 27 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on

## 7:30 Dundalk (AW) | race_id rac_32307708615 | Floodlit Fridays At Dundalk Stadium Maiden
Flat |  | 1m4f | going Standard | AW | 13 runners | rating band - | age 3yo+
DATA pace: Lone leader - Donna Time is the only habitual front-runner and may be allowed an easy lead.
- Theorist (hrs_58931089) | 3yo G | 134lb | OR 75 | draw 3 | jockey Ross Coakley | trainer D P Coakley (14d 0/0) | headgear - | last run 33 days | form 3-900D | MARKET 28.9% | 09:00 median 2.88 | Matchbook 3.15
    DATA: model 15.6% | style Prominent (led 5% of runs) | runs in data 4 | last 3: 23 May Curragh Flat 10f Good 10/15; 21 Sep Listowel Flat 12f Yielding 13/15; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 2/9 fig 68
    DATA for: Best recent form figure 68, 7 lb above field average; Official rating 75, 6 lb above field average
- Testaverde (hrs_17391711792) | 3yo G | 134lb | OR 70 | draw 6 | jockey Colin Keane | trainer John Joseph Murphy (14d 0/5) | headgear - | last run 54 days | form 665 | MARKET 24.9% | 09:00 median 3.25 | Matchbook 3.70
    DATA: model 9.8% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 2 Sep Navan Flat 8.1f Good 6/13; 15 Sep Punchestown Flat 9.1f Good 6/6; 23 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 5/14 fig 70
    DATA for: Best recent form figure 70, 9 lb above field average
- Essential Comedy (hrs_65745680) | 3yo F | 129lb | OR 66 | draw 2 | jockey Rory Mulligan(5) | trainer Ms Claire O'Connell (14d 0/7) | headgear - | last run 28 days | form 530572 | MARKET 11.1% | 09:00 median 8.50 | Matchbook 7.40
    DATA: model 10.1% | style Midfield (led 8% of runs) | runs in data 7 | last 3: 16 Sep Clonmel Flat 9.8f Yielding 5/8; 28 Oct Dundalk (AW) (IRE) Flat 12f Standard 7/13 fig 62; 18 Nov Dundalk (AW) (IRE) Flat 12f Standard 2/9 fig 69
    DATA for: Best recent form figure 69, 8 lb above field average
- Seventh Sea (hrs_17391323796) | 3yo F | 129lb | OR - | draw 5 | jockey Chris Hayes | trainer D K Weld (14d 1/3) | headgear - | last run 21 days | form 04 | MARKET 8.1% | 09:00 median 10.00 | Matchbook 11.50
    DATA: model 7.2% | style Prominent (led 5% of runs) | runs in data 2 | last 3: 26 Sep Curragh Flat 9f Yielding 12/17; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 4/14 fig 73
    DATA for: Best recent form figure 73, 12 lb above field average
    DATA against: Lightly raced: 2 runs in our data, so the model has little to go on
- Strikewhileitshot (hrs_54998090) | 3yo G | 134lb | OR 68 | draw 7 | jockey Nathan Crosse | trainer David Marnane (14d 0/6) | headgear - | last run 12 days | form 026-75 | MARKET 5.7% | 09:00 median 12.00 | Matchbook 20.00
    DATA: model 12.0% | style Midfield (led 8% of runs) | runs in data 2 | last 3: 15 Jul Killarney Flat 8.2f Good 7/9; 4 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 5/14 fig 54
    DATA against: Best recent form figure 54, 7 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on
- Donna Time (hrs_61078766) | 3yo F | 129lb | OR 70 | draw 8 | jockey Rory Cleary | trainer C. W. J. Farrell (14d 0/1) | headgear - | last run 35 days | form 76204 | MARKET 5.3% | 09:00 median 13.00 | Matchbook 22.00
    DATA: model 4.9% | style Leader (led 54% of runs) | runs in data 5 | last 3: 4 Jul Naas Flat 8f Good 2/8; 15 Jul Killarney Flat 8.2f Good 10/10; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/13 fig 55
    DATA for: Pace: may get an uncontested lead
    DATA against: Best recent form figure 55, 6 lb below field average
- Kigalienne (hrs_17391396806) | 3yo F | 129lb | OR 64 | draw 11 | jockey Seamie Heffernan | trainer Mrs John Harrington (14d 1/7) | headgear tb (1st time) | last run 21 days | form 035 | MARKET 4.9% | 09:00 median 13.00 | Matchbook 24.00
    DATA: model 8.3% | style Midfield (led 5% of runs) | runs in data 3 | last 3: 8 Sep Galway Flat 12f Soft 17/17; 18 Nov Dundalk (AW) (IRE) Flat 12f Standard 3/9 fig 64; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 5/14 fig 71
    DATA for: Best recent form figure 71, 10 lb above field average; First-time headgear
- Lilannbee (hrs_56746270) | 5yo M | 133lb | OR - | draw 1 | jockey Luke McAteer | trainer S G Carey (14d 0/4) | headgear - | last run 21 days | form 56 | MARKET 4.8% | 09:00 median 11.00 | Matchbook 32.00
    DATA: model 10.3% | style Midfield (led 23% of runs) | runs in data 7 | last 3: 5 Oct Fairyhouse Hurdle 16f Good 2/6; 1 Nov Curragh (IRE) Flat 12f Yielding 5/19 fig 62; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 6/14 fig 66
    DATA for: Best recent form figure 66, 5 lb above field average
- Cool Steel (hrs_17393613181) | 3yo G | 134lb | OR - | draw 9 | jockey W. J. Lee | trainer John Joseph Murphy (14d 0/5) | headgear - | last run 59 days | form 9 | MARKET 3.5% | 09:00 median 26.00 | Matchbook 26.00
    DATA: model 4.5% | style Prominent (led 8% of runs) | runs in data 1 | last 3: 18 Oct Leopardstown (IRE) Flat 9f Good 9/15 fig 41
    DATA against: Best recent form figure 41, 20 lb below field average; Lightly raced: 1 run in our data, so the model has little to go on
- Tommy's Ticket (hrs_59928652) | 5yo G | 138lb | OR - | draw 13 | jockey Milo Malone | trainer Chris Timmons (14d 0/2) | headgear - | last run 129 days | form - | MARKET 0.9% | 09:00 median 67.00 | Matchbook 190.00
    DATA: model 10.9% | style Prominent (led 29% of runs) | runs in data 3 | last 3: 15 Jun Kilbeggan NH Flat 15.9f Good 6/14; 21 Jul Ballinrobe NH Flat 15.5f Good 3/13; 9 Aug Downpatrick NH Flat 18.8f Good 4/6
    DATA against: Last-run finishing speed -4.5% vs that field (faded); Returns from a 129-day break
- Spry (hrs_65905742) | 3yo F | 129lb | OR - | draw 10 | jockey James Ryan | trainer John McConnell (14d 2/24) | headgear t | last run 152 days | form 07 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 200.00
    DATA: model 1.9% | style Held up (led 5% of runs) | runs in data 2 | last 3: 1 Jul Fairyhouse Flat 12f Good 11/12; 17 Jul Down Royal Flat 10.6f Good 7/7
    DATA against: Returns from a 152-day break; Lightly raced: 2 runs in our data, so the model has little to go on
- Mischievous Fun (hrs_59961489) | 4yo G | 138lb | OR - | draw 12 | jockey Jimmy Dalton(7) | trainer Andrew Slattery (14d 2/10) | headgear - | last run 155 days | form 67 | MARKET 0.7% | 09:00 median 101.00 | Matchbook 220.00
    DATA: model 2.1% | style Held up (led 8% of runs) | runs in data 3 | last 3: 9 May Killarney NH Flat 17f Good To Yielding 12/13; 22 Jun Ballinrobe Flat 9.7f Yielding 6/10; 14 Jul Killarney Flat 8.1f Good 7/7
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Poor recent finishing positions; Returns from a 155-day break
- Boptothetop (hrs_17393693492) | 3yo G | 134lb | OR - | draw 4 | jockey Robert Whearty | trainer Kieran P Cotter (14d 0/3) | headgear - | last run 12 days | form 90 | MARKET 0.4% | 09:00 median 201.00 | Matchbook 310.00
    DATA: model 2.4% | style Held up (led 5% of runs) | runs in data 2 | last 3: 12 Oct Roscommon Flat 10.4f Soft 9/11; 4 Dec Dundalk (AW) (IRE) Flat 10.5f Standard 10/14 fig 45
    DATA against: Best recent form figure 45, 16 lb below field average; Lightly raced: 2 runs in our data, so the model has little to go on

## 8:00 Dundalk (AW) | race_id rac_32307710552 | DundalkStadium.com Handicap
Flat |  | 1m2f150y | going Standard | AW | 17 runners | rating band - | age 3yo+
DATA pace: Slow / tactical - No established front-runner. Expect a steady early pace; prominent racers favoured, hold-up horses may find it hard to close.
- Movin And Groovin (hrs_42451878) | 4yo F | 138lb | OR 68 | draw 17 | jockey Nathan Crosse | trainer David Marnane (14d 0/6) | headgear - | last run 19 days | form 373812 | MARKET 18.6% | 09:00 median 3.75 | Matchbook 4.20 | CHECK (skip line 3.56)
    comment: Runner-up last time out and a winner two starts back, she arrives fit after 19 days and has run over today's trip and going before.
    DATA: model 8.9% | style Midfield (led 4% of runs) | runs in data 7 | last 3: 29 Oct Punchestown (IRE) Flat 7f Yielding 8/12 fig 36; 11 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 1/14 fig 64; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 2/14 fig 67
    DATA for: Best recent form figure 67, 7 lb above field average; Has won at this trip or further; Good recent finishing positions
- Pocket Jacks (hrs_59025295) | 3yo F | 130lb | OR 63 | draw 15 | jockey Robert Whearty | trainer A Oliver (14d 1/3) | headgear - | last run 12 days | form 326121 | MARKET 13.8% | 09:00 median 4.00 | Matchbook 7.60
    comment: Pocket Jacks won last time out and again three starts back, with a second in between, and she's fresh from just 12 days ago and has run on today's going.
    DATA: model 9.6% | style Held up (led 5% of runs) | runs in data 7 | last 3: 28 Oct Dundalk (AW) (IRE) Flat 7f Standard 1/14 fig 59; 18 Nov Dundalk (AW) (IRE) Flat 7f Standard 2/14 fig 66; 4 Dec Dundalk (AW) (IRE) Flat 8f Standard 1/14 fig 62
    DATA for: Best recent form figure 66, 6 lb above field average; Good recent finishing positions
    DATA against: Pace: steady gallop likely, hard to come from off the pace
- Queen Aethelflaed (hrs_53539563) | 4yo F | 132lb | OR 62 | draw 6 | jockey Orla Tynan(7) | trainer Andrew Slattery (14d 2/10) | headgear - | last run 59 days | form 400932 | MARKET 9.0% | 09:00 median 8.45 | Matchbook 8.40
    comment: Queen Aethelflaed comes in on an upswing, second last time out and third two starts back, and has run over today's trip and going, but she's yet to win in her last six starts and returns after 59 days off carrying 132 lb from stall six.
    DATA: model 6.6% | style Prominent (led 29% of runs) | runs in data 10 | last 3: 19 Sep Gowran Park Flat 9.5f Yielding To Soft 9/14; 8 Oct Thurles Flat 8.3f Yielding 3/14; 18 Oct Leopardstown (IRE) Flat 7f Good 2/14 fig 64
    DATA for: Trainer 20% wins (2/10), last 14 days; Good recent finishing positions
- Usuario Amigo (hrs_40805534) | 5yo G | 140lb | OR 70 | draw 10 | jockey Adam Grant(7) | trainer Richard John O'Brien (14d 1/2) | headgear - | last run 19 days | form 617626 | MARKET 8.0% | 09:00 median 8.50 | Matchbook 10.50
    comment: Usuario Amigo was sixth last time out, 19 days ago, though he did finish second two starts back and won five starts back; he has run over today's trip and going before.
    DATA: model 8.0% | style Held up (led 4% of runs) | runs in data 16 | last 3: 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 6/13 fig 61; 20 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 2/13 fig 68; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 6/14 fig 66
    DATA for: Best recent form figure 68, 8 lb above field average
    DATA against: Carries 6 lb more than average; Pace: steady gallop likely, hard to come from off the pace
- Tero d'Rosa (hrs_53602164) | 4yo G | 131lb | OR 61 | draw 2 | jockey  | trainer Ross O'Sullivan (14d 3/14) | headgear - | last run 26 days | form 646203 | MARKET 7.6% | 09:00 median 9.00 | Matchbook 11.00
    comment: Third last time out and a second three starts back show Tero d'Rosa is competitive, and he has run over today's trip and going, but he is yet to win in his last six starts.
    DATA: model 5.8% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 15 Sep Punchestown Flat 9.1f Good 2/13; 15 Oct Curragh (IRE) Flat 9f Yielding To Soft 16/19 fig 53; 20 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 3/13 fig 59
    DATA for: Trainer 21% wins (3/14), last 14 days; Good recent finishing positions
- Tachos (hrs_35337617) | 5yo M | 141lb | OR 71 | draw 14 | jockey  | trainer D K Weld (14d 1/3) | headgear t | last run 21 days | form 310334 | MARKET 7.0% | 09:00 median 8.00 | Matchbook 14.50
    comment: Tachos arrives fit after 21 days, a fourth last time out following back-to-back thirds, and she has run over today's trip and going before.
    DATA: model 7.3% | style Prominent (led 4% of runs) | runs in data 10 | last 3: 1 Oct Bellewstown Flat 7.9f Soft To Heavy 3/5; 18 Oct Leopardstown (IRE) Flat 7f Good 3/14 fig 73; 25 Nov Dundalk (AW) (IRE) Flat 8f Standard 4/14 fig 68
    DATA for: Best recent form figure 73, 13 lb above field average; Official rating 71, 6 lb above field average; Good recent finishing positions
    DATA against: Carries 7 lb more than average
- Riyazanka (hrs_17391710749) | 3yo F | 128lb | OR 61 | draw 4 | jockey  | trainer J. P. Murtagh (14d 0/8) | headgear - | last run 19 days | form 7365 | MARKET 6.0% | 09:00 median 11.00 | Matchbook 13.50
    comment: Riyazanka was a fifth last time out, 19 days ago, and was a third three starts back, though she is winless in her last four and has been beaten in her other two runs.
    DATA: model 6.2% | style Prominent (led 8% of runs) | runs in data 4 | last 3: 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 3/14 fig 58; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 6/13 fig 53; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/14 fig 59
    DATA for: Carries 6 lb less than average
    DATA against: Trainer 0 wins from 8 runs, last 14 days
- Flame Of Forest (hrs_52176572) | 4yo G | 138lb | OR 68 | draw 12 | jockey Nicola Burns(5) | trainer Miss Natalia Lupini (14d 1/9) | headgear - | last run 19 days | form 079908 | MARKET 4.7% | 09:00 median 15.00 | Matchbook 17.00
    comment: The risk is a winless recent run, with a seventh five starts back the best of his last six.
    DATA: model 3.7% | style Held up (led 5% of runs) | runs in data 7 | last 3: 16 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 9/11 fig 68; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 13/14 fig 48; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 8/14 fig 65
    DATA for: Best recent form figure 68, 8 lb above field average
    DATA against: Poor recent finishing positions; Pace: steady gallop likely, hard to come from off the pace
- Eleanor Shelby (hrs_54555557) | 3yo F | 136lb | OR 69 | draw 3 | jockey Shay Wallace(7) | trainer Joseph Patrick O'Brien (14d 5/22) | headgear - | last run 54 days | form 236-17 | MARKET 4.3% | 09:00 median 13.00 | Matchbook 24.00
    comment: Eleanor Shelby was only seventh last time out, 54 days ago, and her sixth three starts back shows the inconsistency, though she has a win two starts back and has run on today's going.
    DATA: model 10.1% | style Held up (led 8% of runs) | runs in data 2 | last 3: 2 Oct Dundalk Flat 7f Standard 1/13; 23 Oct Dundalk (AW) (IRE) Flat 7f Standard 7/9 fig 59
    DATA for: Trainer 23% wins (5/22), last 14 days
    DATA against: Recent figures 10 lb below its current mark (looks high in the weights); Lightly raced: 2 runs in our data, so the model has little to go on; Pace: steady gallop likely, hard to come from off the pace
- Positive Thinking (hrs_17392944618) | 3yo G | 132lb | OR 65 | draw 9 | jockey Robyn Donaghue-Leahy(7) | trainer John McConnell (14d 2/24) | headgear - | last run 35 days | form 053 | MARKET 4.2% | 09:00 median 17.00 | Matchbook 20.00
    comment: Positive Thinking is winless in his last three, though a third last time out is a respectable effort and he has run on today's going before.
    DATA: model 3.0% | style Midfield (led 8% of runs) | runs in data 3 | last 3: 26 Sep Curragh Flat 10f Yielding 18/18; 30 Oct Dundalk (AW) (IRE) Flat 8f Standard 5/14 fig 59; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 3/13 fig 61
- Real Force (hrs_18323571) | 9yo G | 135lb | OR 65 | draw 11 | jockey Danny O'Leary(10) | trainer Gerard O'Leary (14d 0/5) | headgear - | last run 14 days | form 006077 | MARKET 3.3% | 09:00 median 19.00 | Matchbook 29.00
    comment: The main risk is that he is yet to win in his last six, carrying 135 lb from stall 11.
    DATA: model 5.7% | style Held up (led 3% of runs) | runs in data 7 | last 3: 1 Nov Curragh (IRE) Flat 7f Yielding To Soft 10/25 fig 72; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/13 fig 66; 2 Dec Dundalk (AW) (IRE) Flat 7f Standard 7/14 fig 64
    DATA for: Best recent form figure 72, 12 lb above field average; Recent figures 7 lb above its current mark (looks well handicapped)
    DATA against: Poor recent finishing positions; Aged 9, older than most of this field; Pace: steady gallop likely, hard to come from off the pace
- Western Bandit (hrs_63422632) | 4yo C | 132lb | OR 62 | draw 8 | jockey Jack Kearney | trainer Luke Comer (14d 1/1) | headgear t | last run 21 days | form 773007 | MARKET 3.2% | 09:00 median 19.00 | Matchbook 32.00
    comment: The risk is form: seventh last time out and yet to win in his last six starts.
    DATA: model 1.7% | style Midfield (led 3% of runs) | runs in data 8 | last 3: 11 Jul Limerick Flat 6.7f Good 10/11; 30 Jul Galway Flat 12f Yielding To Soft 17/17; 25 Nov Dundalk (AW) (IRE) Flat 12f Standard 7/11 fig 55
    DATA against: Best recent form figure 55, 5 lb below field average; Recent figures 7 lb below its current mark (looks high in the weights); Poor recent finishing positions
- Wild Berries (hrs_53743235) | 3yo F | 130lb | OR 63 | draw 7 | jockey Julian Pietropaolo(5) | trainer Ross O'Sullivan (14d 3/14) | headgear p | last run 19 days | form 700109 | MARKET 2.7% | 09:00 median 23.00 | Matchbook 38.00
    comment: Wild Berries was beaten in a ninth last time out, though she was a winner three starts back and has run over today's trip and going before, back after 19 days.
    DATA: model 6.0% | style Midfield (led 3% of runs) | runs in data 7 | last 3: 18 Sep Dundalk Flat 10.7f Standard 1/14; 25 Sep Dundalk Flat 12f Standard 11/14; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 9/14 fig 57
    DATA for: Trainer 21% wins (3/14), last 14 days; Has won at this trip or further
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights)
- Mendez (hrs_62360851) | 3yo G | 135lb | OR 68 | draw 5 | jockey Keithen Kennedy(5) | trainer Chris Timmons (14d 0/2) | headgear p (1st time) | last run 54 days | form 460 | MARKET 2.4% | 09:00 median 26.00 | Matchbook 42.00
    comment: Mendez is winless in his last three, finishing unplaced last time, then a sixth two starts back, and a fourth three starts back, though he has run over today's trip and going.
    DATA: model 3.1% | style Held up (led 5% of runs) | runs in data 3 | last 3: 6 Mar Dundalk Flat 8f Standard 4/14; 23 Apr Dundalk Flat 12f Standard 6/7; 23 Oct Dundalk (AW) (IRE) Flat 10.5f Standard 13/14 fig 50
    DATA for: First-time headgear
    DATA against: Best recent form figure 50, 10 lb below field average; Recent figures 18 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Shamacid (hrs_41189764) | 4yo G | 132lb | OR 62 | draw 13 | jockey Siobhan Rutledge | trainer John McConnell (14d 2/24) | headgear - | last run 28 days | form 058410 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 50.00
    comment: Shamacid won two starts back and has run on today's going, but he was unplaced last time out 28 days ago, and a fourth three starts back is his only other top-four finish.
    DATA: model 5.1% | style Held up (led 8% of runs) | runs in data 10 | last 3: 15 Aug Lingfield Flat 8f Standard 4/6; 26 Aug Wolverhampton Flat 8.6f Standard 1/12; 18 Nov Dundalk (AW) (IRE) Flat 8f Standard 11/13 fig 43
    DATA against: Best recent form figure 43, 17 lb below field average; Recent figures 19 lb below its current mark (looks high in the weights); Pace: steady gallop likely, hard to come from off the pace
- Michinaga (hrs_17390260979) | 3yo G | 137lb | OR 70 | draw 16 | jockey Jimmy Dalton(7) | trainer Charles Weld (14d 0/1) | headgear p | last run 33 days | form 96905 | MARKET 1.9% | 09:00 median 34.00 | Matchbook 50.00
    comment: Michinaga is winless in his last five, with a fifth last time out his best finish in that run and a pair of ninth-place efforts either side of a sixth.
    DATA: model 5.8% | style Midfield (led 4% of runs) | runs in data 5 | last 3: 5 Sep Navan Flat 10f Good 9/21; 28 Sep Down Royal Flat 12.9f Good To Yielding 14/14; 13 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 5/9 fig 47
    DATA against: Best recent form figure 47, 13 lb below field average; Recent figures 23 lb below its current mark (looks high in the weights)
- Emily Estherfaye (hrs_17389581986) | 3yo F | 130lb | OR 63 | draw 1 | jockey Adam Browne-Souza(7) | trainer Andrew Slattery (14d 2/10) | headgear h | last run 19 days | form 054770 | MARKET 1.4% | 09:00 median 41.00 | Matchbook 80.00
    comment: Emily Estherfaye is winless in her last six, with a seventh two starts back and another seventh three starts back, and unplaced last time out, so she is hard to fancy. In her favour, she has run over today's trip and going and is fresh enough after 19 days, though 130 lb from stall one is a lot to carry off a mark of 63.
    DATA: model 3.4% | style Prominent (led 29% of runs) | runs in data 6 | last 3: 5 Oct Killarney Flat 11.2f Soft 7/7; 11 Nov Dundalk (AW) (IRE) Flat 8f Standard 7/13 fig 45; 27 Nov Dundalk (AW) (IRE) Flat 10.5f Standard 10/14 fig 57
    DATA for: Trainer 20% wins (2/10), last 14 days
    DATA against: Recent figures 6 lb below its current mark (looks high in the weights); Poor recent finishing positions
