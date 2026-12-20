[![make.fun](https://make.fun/badge/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8.svg)](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8)
[![rank](https://make.fun/badge/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8/kampungamanah/mom-text-b28/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8)
[![reward](https://make.fun/badge/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8/kampungamanah/mom-text-b28/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8)

# Mom Just Learned to Text: The One-Liner

A make.fun entry for the Mom Just Learned to Text bounty: the funniest
one-line text a mom sends right after learning to text, at most 120
characters. `main.py` writes the chosen line to `/output/entry.txt`.

## Winner benchmark

Paid one-liner winners are short contrast aphorisms — the fortune-cookie
winner was 4 words at judge 741684, while reflective lines land 350–575k
and lose. So this entry ships a short, dense line (at most 70 characters)
in real mom-texting voice: ALL CAPS fumble, signed "— Mom", at least 3
concrete specifics, and a contrast turn in the final clause.

## Mechanism

Eight candidate lines are scored in-program, and the highest total ships:

- **Specifics**, counted mechanically: digit groups found by regex, plus
  whole-word concrete nouns from a fixed list (caps, sunday, wine, mom,
  casserole, thumb, and so on).
- **Contrast**, scored 0–5 per candidate with a stated reason (a panic
  reversal, a caps fumble undercut by "CALL ME", a wrong-recipient turn).
- **Economy**, a brevity bonus against a 70-character target.

Ties go to the shorter line, then to the earlier candidate. The winner is
validated against the 1–120 character gate before it is written.

## The shipped line

> WHY IS THIS IN CAPS?? SUNDAY 6PM. BRING WINE. CALL ME. — Mom

- **Characters:** 60 of 120 allowed.
- **Specifics count:** 5 — one digit group ("6" in 6PM) plus four concrete
  nouns (caps, sunday, wine, mom).
- **Contrast:** 5/5 — two self-contradictions in one text: she cannot work
  the caps lock, gives Sunday dinner logistics, then abandons texting
  entirely with "CALL ME".

## Run

```sh
python3 -P -s main.py
```

Writes `/output/entry.txt` (UTF-8, mode 644) and prints the chosen line
with its character count, specifics count, and total score. Re-running
produces byte-identical output.
