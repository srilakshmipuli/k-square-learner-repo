# Meridian's systems map

Fill in one block for each system. Use your own words. Write only what you saw yourself, or what the IT guide says and you checked.

**The connection ladder (best first):**

1. **Official API:** the system answers programs on purpose. It is the owner's promise.
2. **Database copy:** read-only, from a copy of the database, never the live one.
3. **File drop:** the system puts a file in a folder on a schedule.
4. **Screen automation:** a robot clicks the screens like a person. Only if nothing else exists.

**Exit plan:** if this connection stops working, or the system changes, what do we do?

---

## ClaimDesk

- **What it holds:** every claim: claim id, customer id, policy number, type, amount claimed, incident date, date received and status.
- **Trusted source for:** claims and their status (the guide says so, and our pulls match: C-1208 showed "Ready for assessment" here and nowhere else).
- **Owner (who says yes to access):** Claims Operations. Technical contact: IT team.
- **How we connect (ladder step and how):** step 1, official API — `GET /claims/{claim_id}`, answers in JSON. That is what `pull_claim.py` calls.
- **How fresh is the data:** live — handlers update the status by hand in ClaimDesk.
- **Does the IT guide match what you saw?** Yes. Claim type, incident date, received date (after the class fix) and status all matched what the claim really is.
- **Exit plan:** nothing else carries claim ids or status, so if this API stops, the program stops with it. Keep all ClaimDesk reads in one place (pull_claim.py), and ask IT to tell us before any API change — the guide is their promise.

## CustomerHub

- **What it holds:** customers: customer id, name, city, phone, the date they became a customer, and their policies (with a `policy_start` copy per policy).
- **Trusted source for:** customer contact details only.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** step 1, official API — `GET /customers/{customer_id}`, answers in JSON.
- **How fresh is the data:** live for contact details — but the `policy_start` copy inside it is **stale** (four years out of date on C-1208).
- **Does the IT guide match what you saw?** Mostly. Name, city and phone matched — but the guide's promise that the policy_start copy "always shows the same start date" is wrong: CustomerHub said 2021-10-01, PolicyMaster said 01/10/2026 (Mismatch 2). Read contact details here; read policy fields from PolicyMaster, never from the copy.
- **Exit plan:** if this API stops, we lose addresses and phones — data the automated policy check does not need. The check can run without CustomerHub; the handler phone-calls the customer as today. For anything policy-shaped, the fallback is PolicyMaster, never a copy.

## PolicyMaster

- **What it holds:** every policy: holder, product, status, start date, sum insured, members covered and waiting periods. In use since 2009.
- **Trusted source for:** policies and what they cover — including the policy start date (Mismatch 2) and the members/waiting periods the automated check still does not look at.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer — the guide says he is the only person who knows this system well, which is itself a risk.
- **How we connect (ladder step and how):** step 1, old-style web service: `GET /policy?no={policy_no}`, answers in XML, dates as DD/MM/YYYY.
- **How fresh is the data:** live.
- **Does the IT guide match what you saw?** Contents yes. But the guide's call limit is wrong: the guide says 60 calls per minute; our test answered 10 calls and refused the 11th with 429 — twice, including after a clean minute (Mismatch 3). The rule "do not write to PolicyMaster from any new program" is one we obeyed.
- **Exit plan:** read-only, so nothing we build can break it. If it is slow or down, the program must say "coverage unknown — check by hand" instead of stopping assessment. Build for the real 10/minute limit: cache answers, batch queries, retry with backoff after a 429. And do not let access depend on one person.

## Finance file (from FinPay)

- **What it holds:** the premiums received this year, one row per payment (policy_no, period, amount, paid_on, receipt_no).
- **Trusted source for:** money received.
- **Owner (who says yes to access):** Finance (FinPay has no API for other teams).
- **How we connect (ladder step and how):** step 3, file drop — every night at 2 am a CSV lands in `finance-drop`, named `premiums_paid_YYYY-MM-DD.csv`. Our program reads the newest file in the folder.
- **How fresh is the data:** one day behind: the file is complete for the day before, so a premium paid today shows up tomorrow.
- **Does the IT guide match what you saw?** Structure yes, units no: the guide says amounts are in rupees ("for example 14800"), but the file stores **paise** — MM-POL-23310's row reads 1845000 for a Rs 18,450 premium (Mismatch 1).
- **Exit plan:** if the file stops arriving, "premium paid" becomes unknown — the program must say so and let a human look, not silently treat it as unpaid. Agree with Finance on an alert when the nightly file is missing, and keep the column list in the guide up to date.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | The guide's trusted source for claims and their status; handlers update it there by hand. |
| Customer's phone | CustomerHub | The trusted source for customer contact details — and our pull matched reality. |
| Policy start date | PolicyMaster | Trusted source for policies; the CustomerHub copy is four years stale (Mismatch 2). |
| Premium paid | Finance file | Trusted source for money received — read as paise and divide by 100 (Mismatch 1). |