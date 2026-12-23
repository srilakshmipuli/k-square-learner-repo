# Message to Farhan Ali, IT Manager

Write a short message (8 to 12 lines) to Farhan about what you found. It should be easy to say yes to.

**A good message:**

- Starts with thanks, and what you were doing.
- Gives each mismatch as a fact: what the guide says, what you saw, and how he can check it in one minute.
- Does not blame anyone. Guides get old.
- Asks one clear question for each mismatch.
- Asks for nothing more than you need (read-only, a test copy, an end date).

---

> Dear Farhan,
>
> Thank you for the guide — we used it to write a small, read-only program that pulls one claim from all four systems onto one page for the claims team, and it works. While testing it against your guide this week, three details no longer match the systems. Guides get old; this one is from 2022. Each check below should take you about a minute.
>
> 1. **Finance amounts.** The guide says the CSV `amount` column is in rupees ("for example 14800"). The latest drop shows `MM-POL-23310,2026-27,1845000,...` — the file reads as **paise** (Rs 18,450). Check: `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`. Should the guide say paise, or is a unit change planned in FinPay?
>
> 2. **Policy start in CustomerHub.** The guide says the `policy_start` copy there is kept up to date and always matches PolicyMaster. For policy MM-POL-28807, CustomerHub shows **2021-10-01** and PolicyMaster shows **01/10/2026**. Check: open that policy in both systems. Until the copy is fixed, should the claims team read policy dates only from PolicyMaster?
>
> 3. **PolicyMaster call limit.** The guide says 60 calls per minute in total. Our test script was refused on the 11th call in a row (HTTP 429) — twice, including after a clean minute. Check: our `check_limit.py` takes 15 seconds, or run any 11 calls within a minute. Is **10 per minute** the real limit — and if we promise to stay under it, may the new tool have a small share of the quota? We only ever read.
>
> Nothing we run writes to any system, and we are happy to send you the script to review. Thank you again — and five minutes of your time this week would be a great help.
>
> [Your name]
