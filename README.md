# Profit Distribution for Partnerships and an Investment Pool on ERPNext

**Showcase.** A working profit-sharing system for an Islamic investment company, built on ERPNext (Frappe v16). The
company does two kinds of business. It is a partner in small businesses (Musharakah), where profit is shared by an agreed
ratio and a loss by capital. It also manages one investment pool for sixty investors (Mudarabah), where every month's
profit is shared by balance, weight and days, after two reserves and the manager's share. The system keeps the records,
shares each month by the written rules, clears every month to zero, posts the journal entries and prints a statement for
the board. Every entry is a real, balanced debit and credit in the ERPNext ledger.

The client is fictional: **Barakah Investment Partners Limited**, with 8 partnerships and a pool of 61 accounts (60
investors and the company's own funds). Every name and amount is demonstration data, in PKR.

## What the client gets

| Part | What it gives the client |
|---|---|
| Partnership register | One form per partnership: working partner, profit shares, who controls it, capital added and taken back, and each month's result |
| Written rules | A partnership that breaks a rule is refused and the screen names the rule, for example a company profit share above its capital share |
| Pool accounts and entries | Every account with its type and weight, every deposit and withdrawal, and the pool's income and costs for each month |
| Monthly distribution | One button shares every month that is not done yet and posts its journal entries; pressing it again changes nothing |
| Two reserves | A reserve that keeps the rate of return steady, and a reserve against investment risk, each compared with its adequate level every month |
| Board statement | A printable statement for the board and the Shariah adviser from each month |
| Proof | The ledger is checked against the records, account by account, and agrees |
| Home page | Banner, count cards, charts, gauges and eight daily buttons, one click to each screen |
| Client guide | A plain PDF that teaches each button, step by step, for ordinary employees |

## The rules the system enforces

| Book | Rule |
|---|---|
| Partnerships | A profit share is a percentage of profit, never a fixed sum. The two shares add up to 100 |
| Partnerships | The company puts in money and does not manage, so its profit share may not be higher than its capital share |
| Partnerships | A loss is shared by capital, whatever the profit ratio is. Capital added during a month counts from the day it came in |
| Partnerships | Profit is released only from profit already earned and only above the capital line |
| Pool | The manager's share is a percentage of profit, never a fixed amount |
| Pool | Profit is shared by balance multiplied by weight and by days. The weights are 0.50 for savings, 0.80 for a 6-month term, 1.00 for a 12-month term and 1.00 for the company's own funds |
| Pool | The order is fixed: direct costs and the bad-debt allowance, then the reserve for a steady return, then the manager's share, then the reserve against risk, then the rest to the accounts |
| Pool | The manager takes no share on the company's own money in the pool |
| Pool | The target rate of 13 per cent a year is an expectation, never a promise |
| Pool | Every rupee of income ends in exactly one of five places, and the five add up to the income to the cent |

## How one month is shared

The distribution of November 2026:

| Step | PKR |
|---|---|
| Gross income of the pool | 1,668,849.00 |
| Direct expenses | -13,350.00 |
| Allowance for bad debts | -25,032.74 |
| Income to distribute | 1,630,466.26 |
| Reserve for a steady return, set aside | -48,913.99 |
| **Distributable profit** | **1,581,552.27** |
| Manager's share, on the investors' money | -513,840.60 |
| Reserve against investment risk, set aside | -53,385.58 |
| **Investors' net profit** | **732,222.94** |
| Company's own funds, net profit | 282,103.15 |
| Left undistributed | 0.00 |

After the month the reserve for a steady return stands at 416,502.86 and the reserve against risk at 460,327.20. Both are
below their adequate levels, and the statement says so.

## The journal entries

| Moment | Debit | Credit |
|---|---|---|
| Partnership: the company's share of profit | Investment in participatory venture | Share of profit from participatory ventures |
| Partnership: profit received from the partner | Cash and bank | Investment in participatory venture |
| Partnership: the company's share of a loss | Share of loss from participatory ventures | Investment in participatory venture |
| Partnership: capital taken back | Cash and bank | Investment in participatory venture |
| Pool: the month is shared | Pool income (undistributed) | Investors' profit payable, Own funds profit, Manager's fee income, Profit equalisation reserve, Investment risk reserve |

An entry that does not balance cannot be created.

**Worked example, partnership V03, March 2026 (a loss month).** The result is a loss of 135,000. The company's capital
share is one third, so the company takes 45,000 even though its profit share is 30 per cent:
Dr Share of loss from participatory ventures 45,000, Cr Investment in participatory venture 45,000.

**Worked example, partnership V05, November 2026 (a profit month).** The result is a profit of 180,500 and the company's
share is 81,225. It is booked as Dr Investment in participatory venture, Cr Share of profit from participatory ventures,
and when the partner pays it, Dr Cash and bank, Cr Investment in participatory venture.

## The partnerships at 30 November 2026

| Venture | Company capital (PKR) | Company profit share | Company share to date (PKR) |
|---|---|---|---|
| V01 | 4,000,000 | 35% | 556,500 |
| V02 | 3,000,000 | 45% | 409,950 |
| V03 | 2,500,000 | 30% | 207,000 |
| V04 | 1,500,000 | 45% | 202,500 |
| V05 | 4,500,000 | 45% | 798,075 |
| V06 | 2,000,000 | 30% | 184,400 |
| V07 | 4,500,000 | 38% | 439,470 |
| V08 | 1,000,000 | 30% | 97,400 |

## Headline figures

| | |
|---|---|
| Partnerships | 8, with PKR 23,000,000 of the company's capital |
| Pool | PKR 131,324,500 in 61 accounts, with 90 deposits and withdrawals |
| Monthly distributions | 11 (January to November 2026), every one cleared to zero |
| Journal entries in the ledger | 283, all submitted |
| Ledger against the records | agrees, account by account |

## Screens

**Home page: banner, count cards, charts, gauges and the eight daily buttons**

![Home page: banner, count cards, charts, gauges and the eight daily buttons](screenshots/01_home_page.png)

**The eight partnerships: working partner, trade, profit shares and the company's share to date**

![The eight partnerships: working partner, trade, profit shares and the company's share to date](screenshots/02_venture_list.png)

**One partnership (V03): the terms the rules check, and the loss shared by capital**

![One partnership (V03): the terms the rules check, and the loss shared by capital](screenshots/03_one_venture.png)

**The monthly distribution for 2026-11: how the income was shared, cleared to zero**

![The monthly distribution for 2026-11: how the income was shared, cleared to zero](screenshots/04_monthly_distribution.png)

**The board statement printed from the monthly distribution**

![The board statement printed from the monthly distribution](screenshots/05_board_statement.png)

**The trial balance: the reserves, the investors' profit payable and the ventures held**

![The trial balance: the reserves, the investors' profit payable and the ventures held](screenshots/06_trial_balance.png)

## In this repository

| File | What it is |
|---|---|
| `CLIENT_BRIEF.md` | What the client asked for |
| `DEMO_SCRIPT.md` | A ten-minute walk-through of the screens |
| `screenshots/` | The screens of the finished system |

## What is not published

The rules engine, the ERPNext app and the automated checks are not published here. The full source and the sealed
handover pack are delivered in a paid engagement.

## Limits

- The adequate levels of the two reserves (0.5 and 1.5 per cent of the average pool balance) are assumptions. The standard
  asks for levels based on the client's own risk work, which the client must supply.
- Not built: a month in which the pool makes a loss, a partnership that the company alone controls, the impairment of a
  partnership, and tax taken from investors' profit.
- The order of the deductions, the manager's share, the weights, the target rate and the net investment approach for the
  partnerships are policy choices. They need confirmation by the company's Shariah supervisory board and auditor before real use.
- This is a portfolio build for a fictional client. It has not been audited, and nothing here is a Shariah ruling. The
  licensed text of the AAOIFI standards was not reproduced; the rules are described in my own words.

## Rights

All rights reserved. See `LICENSE`. Enquiries: through my LinkedIn profile, linked on my GitHub profile.
