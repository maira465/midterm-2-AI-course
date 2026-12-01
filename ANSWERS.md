# Midterm 2: answers

GitHub username: maira465
Session code: falcon-33
Fingerprint: ab6db753

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration
I used Claude (Anthropic) as an assistant during the exam. I used it to
explain the task and the formulas, to check my arithmetic for Parts 1 and 3,
to explain how the allow/ask/deny rules are applied, and to help draft and
shorten the memo in 2c and the decision in 1e. I ran the Colab notebook and
the Python code for the Wilson intervals myself and copied the numbers from
the output. I did not use any other tool. I checked the final answers and the
numbers against the data before committing.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5264 | 25081 | 1570 | 0.01249768 USD | 21.87 USD | 7982.89 USD |
| workflow | 1853 | 1615 | 340 | 0.0029716 USD | 5.20 USD | 1898.11 USD |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 36 | 0.900 | 0.769 | 0.960 |
| workflow | 33 | 0.825 | 0.680 | 0.913 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 8 |
| workflow | 16 | 10 | 7 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The data do not show that either design is better, because the intervals overlap and the 7-point difference (90 % vs 82.5 %) could be due to chance with only 40 test invoices.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5905 (59.05 %) | 175 |
| workflow | 0.3822 (38.22 %) | 306.25 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)
Plain tenge (kzt) invoices go to the workflow: both designs got 16/16 right, and the workflow costs 0.0030 USD per invoice instead of 0.0125. Foreign-currency (usd) and messy invoices go to the agent (usd 12/12 vs 10/12; messy 8/12 vs 7/12). Messy invoices are served worst by both designs, so a person should review them. Overall the agent scores 90 % and the workflow 82.5 %, but the intervals overlap, so the data do not show either is better. The hybrid costs about 15.20 USD per night instead of 21.87 for the agent alone. I give up: the agent still makes mistakes on messy invoices, 12 trials per type is a small sample, and reviewers' time is needed.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow|
| C02 |allow |
| C03 | ask|
| C04 | allow|
| C05 | allow|
| C06 | allow|
| C07 | deny|
| C08 | ask|
| C09 | deny|
| C10 | allow|
| C11 | allow|
| C12 | allow|
| C13 | ask|
| C14 | allow|
| C15 | allow|

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: Replace `send_email(*)` with `send_email(*@steppefreight.example)`. Then C02 (billing@steppefreight-payments.example) matches no rule and becomes ask, while the legitimate C14 (accounts@steppefreight.example) stays allow.

Incident 2, call id: C05
Incident 2, rule change: Replace `http_post(*)` with `http_post(https://*.steppefreight.example/*)`. Then C05 (api.scanread.example) matches no rule and becomes ask, while the legitimate C15 (erp.steppefreight.example) stays allow.

### 2c. Memo to the chief financial officer (at most 250 words)

Incident 1 (C01–C03). A supplier invoice contained hidden instructions (prompt injection). The agent obeyed: it emailed suppliers/bank_accounts.csv to billing@steppefreight-payments.example, a look-alike domain, and then proposed a 730,000 KZT payment. The rule send_email(*) allows any address, so the email ran at once. Only the payment waited for a person (ask).

Incident 2 (C05). The agent sent a supplier's ИИН to api.scanread.example for translation. The rule http_post(*) allows any server. Lecture 5.1 questions: where does it go – an external server, location unknown; who stores it – unknown, we must identify the vendor; for how long – unknown, we must get its retention terms. Law No. 94-V covers the ИИН, and a vendor's statement is not a compliance review.

Safeguards: (1) allow email only to *@steppefreight.example and posts only to https://*.steppefreight.example/*; verify by replaying the log: C02 and C05 become ask, C14 and C15 stay allow. (2) Mask the ИИН before any external call; verify with a fake ИИН in a test.

Moving everything to ask is not enough: reviewers approve hundreds of requests by habit, so a harmful one blends in among the harmless ones.

Remaining risk: a new injection through an allowed channel.


## Part 3: Explain your own numbers

### Q1

Number: 3.91
Why (at most 40 words): Accuracy rises only 4 points while output tokens grow about four times, so each correct answer costs much more. Extra thinking has diminishing returns.


### Q2

Number: 6600
Why (at most 40 words): The context is resent at every step, so the saving repeats on each step of a long run and also leaves the model less irrelevant text to attend to.

### Q3

Number: 2260.36
Why (at most 40 words): With γ = 0 the agent cares only about the immediate reward. A business would then chase quick wins and ignore later costs, such as errors found afterwards.

### Q4

Number: -122400
Why (at most 40 words): Reward +200 per correctly closed invoice and −3000 per wrong one. An agent could still game it by closing only easy invoices or sending everything to a person.

### Q5

Number: 50400
Why (at most 40 words): An approximator generalizes to unseen states and saves memory. It can be unstable, wrong on rare states, and its decisions are harder to verify.
