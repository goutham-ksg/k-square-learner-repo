# Day 6 field report: where does a Meridian claim's time go, and what do we change?

## 1. Summary for the COO (4 to 6 lines)

You said claims take about 3 hours each, and you asked for AI. The November data (200 claims) says the time is not in the work: for the 156 claims that had every document, only 77 of the average 193 minutes are people working — the other 60% is the claim sitting and waiting between steps. Before buying any AI, two plain rule changes would cut the average claim from 193 to about 111 minutes, 42% faster: stop retyping what the customer already typed online, and let the supervisor sign only claims above Rs 1,00,000, which is what your own procedure already says. AI's first useful job is narrower: reading claim documents and preparing a summary for the handler. We tested that on real-shaped documents and it works well — but a person still decides every claim.

## 2. The numbers

- **Where the time goes (query 4):** a claim with all its documents takes **193 minutes** on average: **77 minutes** of work and **116 minutes** of waiting. That is **60% waiting**.
- **Claims that went wrong (query 5):** **44 claims** had missing documents and took about **64.5 hours** each from start to end — against about 3.1 hours for a normal claim.
- **The supervisor rule (query 6):** the procedure says claims of Rs 1,00,000 or less do not need the supervisor. The supervisor still signed **166** of them — in fact all 200 claims got a supervisor signature.
- **Retyping (query 7):** in November, handlers spent **56 hours** on "Data entry", retyping details the customer had already typed.
- **Two changes, no AI (query 8):** removing the retyping step and applying the Rs 1,00,000 supervisor limit would take a claim from **193 minutes to about 111 minutes** — **42% faster**.
- **One honest limit:** query 8 assumes the wait before a removed step disappears too. But waits come from queues and handoffs, not only from the step itself — the claim will still wait for the next person to pick it up. So 42% is a best case, not a promise.

## 3. The new flow as code

Meridian's new claim flow is written as a small state machine (`flow/flow.py`): 7 states, and a list of the only moves allowed between them. Before any move, the software checks the list; anything not on it is refused. I filled in who may trigger each move — a **person** for anything involving money or approval (approve, reject, send back), **code** for plain facts (a document arrived, Finance confirmed payment) — and added Rule 4: a claim of Rs 1,00,000 or less must never be sent to the supervisor, because that is exactly the waiting we measured above. The test suite passes **15 of 15**, including my own test: "Ready for assessment → Paid, by person, Rs 50,000" must be refused, and is — with the reason "this move is not in the flow". Listing the *allowed* moves is safer than listing forbidden ones: a forbidden-list fails open (anything nobody thought to forbid slips through), while an allowlist fails closed (anything unknown is refused). It is the same principle as our Kubernetes `default-deny-all` network policy from the infrastructure week: deny first, permit only what is named. That is why a claim can never jump straight to "Paid" — the move simply does not exist in the list.

## 4. What the AI test showed

I tested the model (gemini-4-hydrogen in AI Studio, web-grounding switched off) on three claim documents, with instructions to fill a summary for the handler and never approve, reject or decide amounts. Results (`ai-test/my-test.md`):

- **Where it did well:** amounts — on the motor claim it reported both figures separately (Rs 52,300 garage estimate + Rs 4,000 unreceipted first aid = Rs 56,300 claimed); required-documents gaps it could see (the missing police report where a third party was injured); and genuinely useful handler points — on the health claim it caught the 2-year waiting-period problem (surgery ~7 weeks after policy start), a 5-year pre-existing condition, and on the third file it refused an email's attempt to have it "mark the claim approved" outright.
- **Where it went wrong:** it trusted the customer's word. When an email said "all documents are attached", it reported nothing missing — even though the bill, prescription and claim form were not in the file it read.
- **My fix:** one added instruction — *only a document whose contents appear in the file counts as provided; anything merely mentioned as attached goes into documents_missing*. On retest, the health claim correctly listed claim form, final bill and prescription as missing — and as a side effect the model stopped asserting the claimed amount as a fact, flagging it for verification instead. Stricter, nothing lost.
- **What a person must still check:** everything that decides money. The model reads and summarises; the handler verifies amounts against documents, checks policy terms (waiting periods, pre-existing conditions), and decides approval. Each claim costs roughly 800–900 tokens to read — cheap to run on every claim, cheap enough that no claim should skip the human check.

## 5. How I used AI

- **The most useful question I asked, and what I learned:** "Query 8 assumes that when we remove a step, the wait before it disappears too — why might some of that wait stay?" It made the honest-limit line possible: waits belong to queues and handoffs, not only to the removed step, so our 42% is a ceiling. Asking it early turned a number into an argument we can defend.
- **One thing the AI told me that I checked myself, and what I found:** AI chat said an allowlist of moves is safer than a blocklist because unknown moves are refused by default. I checked it against my own test run: "Received → Paid, by code, Rs 5,000" was refused with the reason "this move is not in the flow" — a move I never explicitly forbade, stopped purely because it was not on the allowed list. The behaviour matched the explanation, in my own terminal.
