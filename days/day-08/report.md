# Day 8 field report: Meridian's systems

For the COO of Meridian Mutual. Written after one afternoon testing our one-page policy-check program against the four systems behind the claims team, using only read-only access. Every fact below comes from a command we ran or from Farhan Ali's IT guide (March 2022).

## 1. Summary for the COO (4 to 6 lines)

Your claims data lives in four systems, and they disagree with the IT guide in three places, all found in one afternoon: the finance file stores amounts in paise while the guide says rupees; CustomerHub's copy of the policy start date is five years stale; and PolicyMaster accepts about 10 calls a minute, not the 60 the guide promises. The one thing to know before we build: the program must read each fact from the system that owns it — on the policy start date, trusting the wrong copy would have approved a Rs 3,40,000 claim that the policy does not cover. All three mismatches are fixable with a short conversation with IT, not with new systems.

## 2. The four systems, in one line each

- **ClaimDesk** — every claim and its status, real-time through an official API, owned by Claims Operations; our page starts by pulling the claim here.
- **CustomerHub** — customer contact details, real-time official API, owned by Sales and Service; its policy start date is a copy we must not trust.
- **PolicyMaster** — the policies and what they cover; official but old: XML answers in about a second, limited to about 10 calls a minute for all users together, owned by Underwriting.
- **Finance file** — the premiums received, a nightly CSV file from FinPay that is one day behind, owned by Finance; amounts are stored in paise.

## 3. The three mismatches, and why they matter for claims

1. **Finance units.** The guide says the `amount` column is in rupees; the file stores paise — policy MM-POL-23310's row reads 1845000, and the real premium is Rs 18,450 (proof: `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`). Trust the guide and every premium looks 100 times too big: the premium check against the sum insured fires on every policy and becomes noise nobody reads.
2. **CustomerHub's stale copy.** The guide says the `policy_start` copy in the customer record is "kept up to date, so the two systems always show the same start date"; on claim C-1208 the copy says 2021-10-01 while PolicyMaster says 01/10/2026 (proof: `python3 pull_claim.py C-1208`). Trust the copy and a handler believes the policy is five years old — she approves a claim the policy does not cover, and Meridian pays Rs 3,40,000.
3. **PolicyMaster's call limit.** The guide says 60 calls per minute for all users; our test made 15 calls in a row, twice, and both times the first 10 were answered and the last 5 refused with "429: TOO MANY CALLS" (proof: `python3 check_limit.py`). Trust the guide and our program calls PolicyMaster once per claim without slowing down — on a busy Monday morning the ten-call budget is gone in seconds, the policy check dies mid-run, handlers fall back to the 14-minute manual check, and the branch offices sharing the limit get squeezed out too.

## 4. Trusted sources

The policy start date comes from **PolicyMaster**. The guide itself names it the trusted source for policies and what they cover, and its date agreed with the money: the premium for C-1208's policy was paid on 1 October 2026, the same day the policy started, while CustomerHub's copy said 2021. On claim C-1208 (knee replacement, Rs 3,40,000): the policy was seven weeks old at the surgery, inside the 2-year joint-replacement waiting period — so the claim is not covered. A handler working from CustomerHub's 2021 copy would have believed the waiting period ended in 2023, approved the claim, and Meridian would have paid Rs 3,40,000 for treatment the policy never covered. One honest limit: today's program check looks at the claim status, the policy being ACTIVE, and the premium being paid — it does not yet read the waiting period, which is why it said OK on C-1208. The waiting periods and the members list are already on our page, so that check is a small next step.

## 5. What we still need from IT

Our message to Farhan asks exactly three things, all easy to say yes to: confirm in writing that the finance file is in paise; confirm PolicyMaster is the source of truth for the policy start date and re-sync CustomerHub's copy; and confirm the real PolicyMaster call limit, letting us keep the current budget for a two-week pilot. Everything stays read-only, nothing is written to any system, end date 6 January 2027.
