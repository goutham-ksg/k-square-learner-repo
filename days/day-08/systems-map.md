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

- **What it holds:** every claim: claim id, customer id, policy number, type, amount claimed, incident date, date received, status.
- **Trusted source for:** claims and their status.
- **Owner (who says yes to access):** Claims Operations. Technical contact: IT team.
- **How we connect (ladder step and how):** step 1, official API — a web API that answers in JSON (`GET /claims/{claim_id}`). It answered in 0.0–0.1 s on every pull.
- **How fresh is the data:** real-time — handlers update the status by hand in ClaimDesk, so what we read is what they see.
- **Does the IT guide match what you saw?** Yes. Every field the guide lists is what the system gave us, including the `received_on` date.
- **Exit plan:** this is already the official connection. If it changes, ask Claims Operations and the IT team for the updated API. No copy of its data exists elsewhere, so nothing else breaks.

## CustomerHub

- **What it holds:** customers: customer id, name, city, phone, the date they became a customer, and their policies — each with a `policy_start` copy.
- **Trusted source for:** customer contact details (name, city, phone).
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** step 1, official API — a web API that answers in JSON (`GET /customers/{customer_id}`), answered in 0.0 s.
- **How fresh is the data:** real-time for contact details. The `policy_start` copy is not: for C-1208 it said 2021 when the real policy started in 2026 — five years stale.
- **Does the IT guide match what you saw?** No — Mismatch 2. The guide says the copy is "kept up to date, so the two systems always show the same start date"; C-1208 proved otherwise. Only the date format agreed (YYYY-MM-DD vs DD/MM/YYYY).
- **Exit plan:** never use the copy for policy dates — read PolicyMaster, the trusted source. Ask Sales and Service or IT to re-sync the copy, and treat it as display-only until they confirm.

## PolicyMaster

- **What it holds:** every policy: holder, product, status, start date, sum insured, members covered, waiting periods.
- **Trusted source for:** policies and what they cover.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer (the only person who knows this system well).
- **How we connect (ladder step and how):** step 1, official but old — an XML web service (`GET /policy?no={policy_no}`), answers in about 1 s. Read-only: the guide forbids writing to it from any new program. Real call limit measured at about 10 per minute for all users together (the guide says 60 — Mismatch 3).
- **How fresh is the data:** real-time, but rationed — the ~10-call budget is shared with 25 handlers and the branch offices.
- **Does the IT guide match what you saw?** No — Mismatch 3. Fifteen calls in a row: the first 10 answered, the last 5 refused with `(429): TOO MANY CALLS. TRY LATER.`
- **Exit plan:** build politely — one call per claim, cache the answer per policy, and retry with a wait when refused. If we ever need more volume, ask Underwriting for a read-only database copy (ladder step 2) instead of calling the live service more.

## Finance file (from FinPay)

- **What it holds:** the premiums received this year, one row per payment: policy_no, period, amount, paid_on, receipt_no.
- **Trusted source for:** money received.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** step 3, file drop. FinPay has no API for other teams; every night at 2 am it writes `premiums_paid_YYYY-MM-DD.csv` into the shared folder (`finance-drop`).
- **How fresh is the data:** one day behind — the file is complete for the day before; payments made today appear tomorrow.
- **Does the IT guide match what you saw?** No — Mismatch 1. The guide says `amount` is in rupees (example 14800); the file stores paise (1845000 = Rs 18,450). Our program divides by 100 before printing or checking.
- **Exit plan:** get the paise unit confirmed with Finance in writing (it is one of the questions in the message to Farhan). If we ever need same-day payment status, ask Finance for an API — until then the nightly file is enough, and the paise conversion lives in one place in the program.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | Handlers update the status by hand there; the guide names it trusted for claims and status, and every pull matched. |
| Customer's phone | CustomerHub | The guide's trusted source for contact details; every phone number on our page came straight from it. |
| Policy start date | PolicyMaster | Trusted for policies and what they cover; CustomerHub's copy proved five years stale on C-1208. |
| Premium paid | Finance file (FinPay) | Trusted for money received; amounts are in paise, so the program divides by 100 (Mismatch 1). |
