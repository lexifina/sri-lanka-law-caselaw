# Sri Lanka: case law

Part of lexifina/global-law: the judgments of Sri Lankan courts as a git history, one commit per judgment, dated noon
Colombo time on the day it was decided and authored by the court.

- `court-of-appeal/<year>/<case-number>.md`: Court of Appeal judgments from the court's own site
  (https://courtofappeal.lk/judgments, 2010 onwards), with the listing's case number, parties, judge, keywords and
  legislation, and the text of the court's PDF (its own text layer; no OCR here).
- `data/sources.csv` lists every judgment held; `data/held.csv` those not built (no text layer); `data/excluded.csv`
  those left out on purpose, by case number only.

Left out on purpose: family, divorce, matrimonial, maintenance, custody, adoption and child matters, sexual offences,
suits between parties who share a surname, and parties named by initials only.

The Supreme Court's site (supremecourt.lk) refuses our requests (HTTP 403), so its judgments are not here.
