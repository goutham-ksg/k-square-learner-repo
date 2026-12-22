# Day 7 field report: would a handler use it?

For the COO of Meridian Mutual and her claims team. Written after a prototype test where an AI chat played Sunita, a senior claims handler, using her rules from the handler card. Everything on the screens is a prototype with ten made-up claims; nothing is saved.

## 1. Summary for the COO (4 to 6 lines)

Commit — with a small pilot next. The three-screen prototype passed a senior handler's working rules: she picked the right claim first without help, and a claim with a missing document could not be approved, even though the customer's email demanded it. What she taught us: never trust the AI's summary over the document itself — on one claim it reported the bill as Rs 1,45,000 while the bill's own total says Rs 1,30,350. That fix is now made and tested in the prototype, and her other corrections are written as rules with test cases. The next step is a pilot with two of your real handlers.

## 2. What we showed

- **Screen 1 — claims inbox** (screenshot: `screen-1-inbox.png`). Ready claims first, longest-waiting on top (C-1204 at 21 hours). Claims with missing documents sit in their own group with the missing document named (C-1202: police report, C-1205: written repair estimate, C-1210: repair estimate). Decided claims below.
- **Screen 2 — AI summary of C-1204** (screenshot: `screen-2-ai-summary-c1204.png`). Labelled "AI draft: please check". Amount claimed and the bill's own total side by side, the customer's documents next to them, and the AI's points for the handler visible.
- **Screen 3 — decision screen of C-1210** (screenshot: `screen-3-decision-c1210.png`). Only the buttons the claim's status allows: while a document is missing there is no Approve button, only "Ask customer for the missing document" and "Document received". Above Rs 1,00,000 the Approve button says "Approve and send to supervisor" and the claim moves to Awaiting supervisor, never straight to Approved. Reject and Send back ask for a reason. Every screen carries the banner: "Prototype: made-up claims, nothing is saved".

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "The AI summary says the bill matches the claim (Rs 1,45,000), but the actual Sahyadri Hospital bill shows a NET PAYABLE of Rs 1,30,350 — a Rs 14,650 overclaim." | Show the amount claimed and the bill's own total line side by side, and highlight them whenever they differ. | Open C-1204, go to the AI summary. Claimed Rs 1,45,000 and bill Rs 1,30,350 sit side by side, and the Rs 14,650 mismatch is highlighted. |
| "C-1208 has no bill amount found yet still lists no missing documents… the Rs 3,40,000 figure isn't backed by an itemized bill." | A bill amount that is not found counts as a missing document: the summary asks for the itemised bill, and the claim waits in the Documents incomplete group. | Open C-1208. The summary says the bill amount was not found and asks for the itemised bill, and C-1208 appears in the Documents incomplete group. |
| "Documents incomplete isn't ordered by longest wait time (C-1202 at 26 hrs appears before C-1205 at 30 hrs)." | Every group in the inbox is ordered by waiting hours, longest first. | Open the inbox. The Documents incomplete group reads C-1205 (30 hours), C-1202 (26 hours), C-1210 (1 hour). |

## 4. One wrong AI answer

C-1204, health, Rs 1,45,000 claimed. The AI's answer said "Emergency appendix surgery, documents complete, amount Rs 1,45,000" and put Rs 1,45,000 as the amount on the bill — it copied the claimed amount instead of reading the bill. The bill's own text (Sahyadri Hospital, bill SH-55120) itemises the charges to a NET PAYABLE of Rs 1,30,350 — Rs 14,650 less than claimed. A handler approving from the summary alone would have overpaid by Rs 14,650. The real version reads the total from the document itself, never from the AI's own fields, and highlights the difference before any approve button is used. We made this change in the prototype and re-tested it: C-1204 now shows both amounts side by side, highlighted, with the difference noted.

## 5. The outcome statement

Reduce claims handling time from 193 minutes to about 140 minutes for Meridian Mutual claims without missing documents by 31 March 2027, without bypassing the supervisor rule for claims above Rs 1,00,000 or weakening the bill check.

The numbers come from the Day 6 log: a claim without missing documents takes 193 minutes today, of which 60% is waiting. Removing retyping saves 17 minutes, and enforcing the existing rule that claims of Rs 1 lakh or less skip the supervisor saves about 41 minutes on average — 193 − 17 − 41 ≈ 135 minutes, and the promise leaves a little room.

## 6. How I used the AI coding tool

- **One thing it got wrong or left out, and how I found it:** the build tool itself followed the brief; the wrong number came from the AI answer sitting inside the claims data (C-1204), and I found it only when the handler compared the summary with the bill's NET PAYABLE line — the moment where screen and document disagreed.
- **The change request that worked best, word for word:** "On the AI summary screen, do not take the amount on the bill from the AI answer. Instead, when the customer's documents contain a bill with a total line (such as 'NET PAYABLE' or 'TOTAL'), read the amount from that line and show it as the amount on the bill. If that amount differs from the amount claimed, highlight both amounts in red with a short note giving the difference. On claim C-1204 the summary must show the bill as Rs 1,30,350, not Rs 1,45,000."
