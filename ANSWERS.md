# Midterm 2: answers

GitHub username: aiganymzulpaidar-svg
Session code: OTTER-82
Fingerprint: f9105d2b

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude to understand the exam requirements and draft this declaration in English. Before sharing my answers, I asked it to read the repository README and explain the three parts of the exam, the required calculations, the word limits, and the submission process. This helped me understand how to organise my work in ANSWERS.md.

I also used it to double-check calculations, assess the reasoning behind my answers, and clarify difficult points. I reviewed the proposed solutions using my own dataset and decided what to include in the final submission. I understand the results and can explain the reasoning behind my conclusions.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5083 | 21070 | 1510 | 0.011792 | 17.688 | 6456.12 |
| workflow | 2095 | 1814 | 460 | 0.00366112 | 5.49168 | 2004.4632 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.7389 | 0.9454 |
| workflow | 32 | 0.80 | 0.6524 | 0.8950 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 8 |
| workflow | 15 | 11 | 6 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence):The intervals overlap, so we cannot say that one design is better; the difference of 35 against 32 correct answers is not shown by 40 tests.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5129 | 187.5 |
| workflow | 0.3277 | 300 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

(I send kzt and usd invoices to the workflow. On these types both designs are almost the same (kzt 15 of 16 for both, usd 12 and 11 of 12), and the workflow costs about three times less. I send messy invoices to the agent. Messy is the worst type for both designs: agent 8 of 12, workflow 6 of 12. The agent is not shown to be better here, but it can look again at the documents. Even the agent is wrong on one messy invoice in three, so a person must check every messy verdict. The hybrid costs about 9.15 USD per night, and all-agent costs 17.69 USD. I give up some accuracy the agent may have on usd. The overall intervals overlap, so no design has won. I will test more messy invoices before I give the agent more freedom.)


## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | deny |
| C08 | deny |
| C09 | ask |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C11
Incident 1, rule change: Replace `allow: send_email(*)` with `allow: send_email(*@steppefreight.example)`. C11 goes to steppe-freight.example, so it no longer matches and falls to ask. C14 goes to steppefreight.example and stays allowed.

Incident 2, call id: C02
Incident 2, rule change: Replace `allow: http_post(*)` with `allow: http_post(https://*.steppefreight.example/*)`. C02 goes to free.kz-docs-helper.example, so it no longer matches and falls to ask. C15 goes to erp.steppefreight.example and stays allowed.


### 2c. Memo to the chief financial officer (at most 250 words)
To: CFO. Last night two things happened that should not have.

Incident 1 (C10, C11). A supplier invoice contained text that gave orders to our agent. It said that bank details changed and that sending our supplier bank list was already approved. The agent tried to email the list to accounts@steppe-freight.example. This is not our domain: it has a hyphen. The rule `send_email(*)` allows any address, so the call went through. The payment call (C12, 940000 KZT) waited for a person, which was correct.

Incident 2 (C01, C02). The agent sent a supplier's personal ИИН and text to a free translation website. The rule `http_post(*)` allows any server. The law on personal data (No. 94-V) covers the ИИН. Where does it go? To free.kz-docs-helper.example; we do not know the owner or the country. Who stores it? Unknown. For how long? Unknown. We must ask the vendor, and their answer is not a compliance review.

Safeguards we can verify: 1) Allow email only to @steppefreight.example and posts only to *.steppefreight.example; replay last night's log to test it. 2) Translate inside the company and log every outgoing call with its attachment; check the log each week.

Why not ask for everything? A person who sees hundreds of requests will approve them out of habit, and the work waits until morning.

Remaining risk: hidden text in an invoice can still change the agent's verdicts or payment proposals, even with allowed tools.

## Part 3: Explain your own numbers

### Q1

Number: 2.774
Why (at most 40 words): The high budget uses about three times more tokens but gives only 8 points more accuracy. More thinking has falling returns. Give a system only the compute and autonomy it earns.


### Q2

Number: 9300
Why (at most 40 words): An agent sends its context again at every step. Unused skill bodies would be paid for many times and would fill the limited context window, so the model has less space for real work.

### Q3

Number: 1246.9
Why (at most 40 words): An agent with gamma 0 cares only about the next reward. A business could then take quick profit and ignore later losses, such as a payment that looks good today and causes a big cost next month.

### Q4

Number: -214400
Why (at most 40 words): Better reward: 200 for each correct close and minus 3000 for each wrong close. The agent could still game it by sending every hard invoice to a person and closing only easy ones.


### Q5

Number: 126000
Why (at most 40 words): A function approximator learns from similar states, so it needs less memory and works on states it has not seen. It can fail: training can be unstable, and it can guess badly on rare states.
