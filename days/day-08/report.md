# Day 8 field report: Meridian's systems

For the COO of Meridian Mutual. She knows claims very well; she does not know the IT systems in detail. Every fact below comes from a command I ran this week or from Farhan's IT guide (March 2022).

> What is real: the four "systems" are small stand-in programs on our own machines that behave like Meridian's systems, so we could test without touching the company. The program we wrote only reads — it never changes anything in any system.

## 1. Summary for the COO (4 to 6 lines)

Your systems are good enough to build on: we wrote a small read-only program that pulls one claim from all four systems onto a single page and does the policy check in seconds — the job that costs a handler about 14 minutes per claim today. But the written IT guide no longer matches three details of how the systems actually behave, and one of those details — a stale copy of a policy's start date — would have made us approve claim C-1208 for Rs 3,40,000 inside a 2-year waiting period. Before we build: pick one trusted source per piece of data, and ask IT to correct the guide. The money-risk is not in the technology; it is in trusting the wrong copy.

## 2. The four systems, in one line each

- **ClaimDesk** — the claims system of record: every claim, its dates and its status, readable by a proper API; our pulls matched the guide exactly.
- **CustomerHub** — the customer database (our CRM): names, cities, phones match reality, but its copy of the policy start date is four years out of date, so we read nothing policy-related from it.
- **PolicyMaster** — the old policy system (in use since 2009): policies, cover, members and waiting periods; answers in XML, is the trusted source for what a policy covers — and refuses more than 10 calls per minute, not the guide's 60.
- **Finance file (FinPay)** — no API: every night at 2 am it drops a CSV of premiums received into a shared folder; amounts are stored in **paise** (1/100 of a rupee) and the file is one day behind.

## 3. The three mismatches, and why they matter for claims

1. **Finance stores paise, the guide says rupees.** The guide's example says "14800" means Rs 14,800; the file's row for MM-POL-23310 reads 1845000 for a premium of Rs 18,450 (command: `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`). A program that trusts the guide would think premiums are 100× bigger and flood the page with false "premium exceeds the cover" warnings — until handlers ignore warnings completely. Our program now divides by 100 always, and treats a premium still bigger than the cover as a rare "CHECK THIS" for a human.
2. **The policy start date copy is stale.** The guide says CustomerHub's `policy_start` "always shows the same start date" as PolicyMaster; for policy MM-POL-28807, CustomerHub says 2021-10-01 and PolicyMaster says 01/10/2026 (command: `python3 pull_claim.py C-1208`). Copies of data rot. A handler reading the CRM's date would believe the policy is five years old.
3. **PolicyMaster's real call limit is 10 per minute, not 60.** Our test called 15 times: calls 1–10 answered, the 11th was refused with "TOO MANY CALLS" — twice, including after a clean minute (command: `python3 check_limit.py`). If we build to the guide's 60, the first busy Monday breaks: every claim from the 11th in any minute fails, and our program would also eat the quota the branch offices share. The real version must cache, batch and retry politely after a refusal.

## 4. Trusted sources

We trust **PolicyMaster** for the policy start date — the guide itself names it "trusted source for policies and what they cover", while the CRM's copy is demonstrably stale. Applied to claim C-1208: with the true start date (1 October 2026), Sneha's knee replacement on 20 November 2026 sits seven weeks into a 24-month joint-replacement waiting period, so the claim must be refused — trusting the stale copy would have paid Rs 3,40,000 for surgery the policy does not cover. Our full table: claim status → ClaimDesk; customer phone → CustomerHub; policy start → PolicyMaster; premium paid → Finance file, read as paise. One honest gap: today's automated policy check prints "OK" for C-1208 because it does not yet compare the start date with the surgery date or check the covered members — that check is the next thing to build.

## 5. What we still need from IT

From Farhan (message sent, nothing we run writes to any system): a corrected guide — Finance amounts are paise, the policy_start copy in CustomerHub is not reliable so policy dates are read from PolicyMaster, and the PolicyMaster limit is 10 calls per minute; a small share of the PolicyMaster quota for the new tool, read-only and well under 10 per minute; and, ideally, an alert when the nightly finance file does not arrive, since today the "premium paid" check would silently read a stale file. With those three answers, we can build the real version without learning the systems' limits the expensive way.