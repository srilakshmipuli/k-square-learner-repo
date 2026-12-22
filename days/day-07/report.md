# Day 7 field report: would a handler use it?

For the COO of Meridian Mutual and her claims team. They know claims well; they did not see our test. Everything below is from today's prototype work and the handler session.

> Note on what is real: the three screens are a prototype — every screen carries the banner "Prototype: made-up claims, nothing is saved". The handler was played by an AI chat, set up with a card of Sunita's three working rules. No real customer data and no real AI model were used.

## 1. Summary for the COO (4 to 6 lines)

**Commit — with one guardrail.** We showed the prototype to a senior handler (played by an AI set up with Sunita's rules). She picked her first claim in seconds, and the approval flow matched how the desk actually works. But she caught a serious error: the AI's draft reported a bill amount that matched the claim when the hospital bill itself reads Rs 14,650 lower — an overpayment one click away from the supervisor's signature. We fixed that check, she re-tested it, it passed. The next step is a pilot with two of your real handlers.

## 2. What we showed

Three screens, one job each. The three screenshots in this folder are from the current build.

1. **The claims inbox.** Ready claims first, the longest-waiting complete claim on top — C-1204, waiting 21 hours. Claims with missing documents sit in their own group below, with the missing document named, so nobody loses the morning on them.

   ![Claims inbox: C-1204 on top, difference highlighted](screenshot-1-inbox.png)

2. **The AI summary.** Every claim opens with a one-line AI draft labelled "AI draft: please check", the amount claimed and the amount on the bill side by side, and the customer's own documents next to them to check against. On C-1204 the bill amount now reads Rs 1,30,350 from the attached document, with the Rs 14,650 difference highlighted and Approve removed.

   ![C-1204 AI summary with corrected bill amount and highlighted difference](screenshot-2-c1204-summary.png)

3. **The decision screen.** The buttons depend on the claim's status: a claim with a missing document shows only "Ask customer for the missing document" and "Document received" — no Approve button at all. Above Rs 1,00,000 the button says "Approve and send to supervisor", and the claim moves to Awaiting supervisor, never straight to Approved.

   ![C-1210 decision screen with no Approve button while a document is missing](screenshot-3-c1210-decision.png)

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "Your AI says the bill is Rs 1,45,000. I am looking at the hospital bill — NET PAYABLE Rs 1,30,350. She is claiming 14,650 more than her own bill, and the AI copied the claim into the bill box and said everything matches. This is what I was afraid of." | Every amount on screen comes from the customer's own document — claimed from the claim, bill from the bill — and approval is blocked while any two differ. | Open C-1204 and read the final bill: NET PAYABLE Rs 1,30,350. The "Amount on bill" box must show Rs 1,30,350, the Rs 14,650 difference must be highlighted, and Approve must not be offered at Rs 1,45,000. **Tested after the change: all three checks passed.** |
| "This screen still says Rs 1,45,000. Approve sends Prakash the overpayment with my name on it. Reject refuses a genuine operation. There is no third button." | On the decision screen, the claimed amount must be shown against the bill amount, and there must be a correct-the-amount path before approval. | Open C-1204's decision screen with claimed Rs 1,45,000 and bill Rs 1,30,350. Both amounts must be visible with a mismatch warning, and "Approve and send to supervisor" must be blocked until they match. |
| "The estimate has arrived — so where is its amount? The app still says Rs 2,10,000, from the customer's own email. Nobody has read the new paper." | When a missing document is marked received, the app must ask for (or read) the amount on that document; the claimed amount must not silently become the bill amount. | Open C-1210, click Document received. The decision screen must show the amount from the repair estimate (or ask for it), with a mismatch warning against the claimed Rs 2,10,000 before "Approve and send to supervisor". |
| "My decision rests on the AI's flag. The two papers that settle it are on the same screen — the policy says 2 years, the discharge says not an injury. The app shows both and connects none of them." | A claim falling inside its policy's waiting period must not offer approval: the app must read the policy clause and the medical papers together, and warn or block. | Open C-1208's decision screen. The waiting-period conflict must be displayed, and "Approve and send to supervisor" must not be offered — only Reject, which asks for a reason. |

What she praised and we keep: the oldest-complete-first order, incomplete claims grouped out of the way, the plain-words supervisor warning, no Approve while a document is missing, and a rejection that requires a written reason.

## 4. One wrong AI answer

On claim C-1204 (Meena Pillai, appendix surgery), the AI draft said the amount on the bill was Rs 1,45,000 — the same as the amount claimed — so the two boxes appeared to match. The customer's attached final bill (Sahyadri Hospital, bill SH-55120) reads **NET PAYABLE: Rs 1,30,350**. The difference is **Rs 14,650**, payable to the customer if nobody checks. The AI had copied the claimed amount into the bill field instead of reading the document.

The real version reads the bill amount only from the customer's attached document — never from the claim — shows the difference prominently when the two disagree, and removes every Approve button until they match. We asked the coding tool for exactly that change and re-tested with the handler's test case: the box now shows Rs 1,30,350 "From attached document", the Rs 14,650 difference is highlighted, and Approve is gone at the claimed amount.

## 5. The outcome statement

**Reduce average handling time for claims without missing documents from 193 minutes to 135 minutes for claims handlers by 31 March 2027, without paying out more than the customer's bill on any claim.**

Where the numbers come from (Day 6 log, claims without missing documents): today 193 minutes; no retyping saves 17; no supervisor loop on claims of Rs 1,00,000 or less saves about 41 on average (about 49 minutes on 131 of the 156 claims). 193 − 17 − 41 ≈ 135; the promise leaves the remainder as room. Measured the same way as the Day 6 log: average minutes from claim received to decision, over claims with no missing documents. "Without paying out more than the bill" is checked claim by claim: zero overpayments in the pilot.

## 6. How I used the AI coding tool

- **One thing it got wrong or left out, and how I found it:** the AI draft in the claims data said the bill amount on C-1204 matched the claim. I found it by doing what the prototype asks and reading the attached bill on the same screen — the numbers did not agree. The lesson from the handler: a "not found" is honest; a confident wrong match is dangerous.
- **The change request that worked best, word for word:**

  > "On every screen that shows 'Amount on bill', the value must come only from the customer's attached document, never from the amount claimed. If the two amounts differ, show the difference prominently and remove the Approve button on every screen until they match. Test with C-1204: the bill says NET PAYABLE Rs 1,30,350."

  One screen, one fault, one test at a time — every small change came back working.