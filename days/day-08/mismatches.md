# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

- **The guide says:** the finance CSV's `amount` column holds the premium received **in rupees** ("for example 14800").
- **What I saw (and the command):** `Select-String MM-POL-23310 days\day-08\finance-drop\premiums_paid_2026-12-22.csv` (in Cloud Shell: `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`) gives the row `MM-POL-23310,2026-27,1845000,10/06/2026,FP-88103`. The amount is **1845000**, not 18450. The file stores money in the smallest unit, **paise** — 1845000 paise = Rs 18,450, the premium our pull printed for C-1204.
- **What would go wrong if we trusted the guide:** a program would read the premium as **Rs 18,45,000** — 100 times too big. Compared with the sum insured, the "premium bigger than the cover" check would fire on almost every claim; the page would fill with false warnings until handlers stopped reading them. The real version divides by 100 always, and treats "premium still bigger than the cover" as a rare CHECK THIS for a human.

## Mismatch 2

- **System:** CustomerHub's copy of `policy_start` (PolicyMaster is the trusted source for policies)
- **The guide says:** the copy in CustomerHub "is kept up to date by IT, so the two systems always show the same start date. You can read it from either one."
- **What I saw (and the command):** `python3 pull_claim.py C-1208` — CustomerHub prints `Policy start: 2021-10-01` and PolicyMaster prints `Policy start: 01/10/2026` for the same policy MM-POL-28807. The two dates are four years apart. The guide is right about the *formats* (YYYY-MM-DD vs DD/MM/YYYY) but wrong that the values match: the copy went stale.
- **What would go wrong if we trusted the guide:** a handler who reads the start date from CustomerHub believes the policy is five years old, so the 2-year waiting period for joint replacement looks long passed — she approves a Rs 3,40,000 knee replacement that the policy (started 1 October 2026, seven weeks before surgery) does not cover. The fix: read policy fields from PolicyMaster only — it is the guide's own "trusted source for policies and what they cover" — and treat every copy in a CRM as a copy that can rot.

## Mismatch 3

- **System:** PolicyMaster (the call limit)
- **The guide says:** "Call limit: 60 calls per minute for all users together."
- **What I saw (and the command):** `python3 check_limit.py` fired 15 calls in a row. **Round 1: calls 1–10 answered (about 3 s each), calls 11–15 refused with HTTP 429 "TOO MANY CALLS. TRY LATER."** After a clean one-minute wait, **round 2 repeated it exactly: 10 answered, refused from call 11.** So the real limit is **10 calls per minute**, not 60.
- **What would go wrong if we trusted the guide:** our program makes one PolicyMaster call per claim. Meridian has about 25 handlers and the branch offices share this one limit. If we built to the guide's 60, the first busy Monday would break us: pull claim number 11 in any minute and the page ends with "The system said no (429)" — and every claim after that in the minute fails too. Worse, our program would eat the shared quota that the branch offices need, so our tooling would slow the rest of the company. The real version must be built around 10/minute: cache answers, batch queries, and retry politely with backoff after a 429 — the subject of tomorrow's class. And Farhan must correct the guide.
