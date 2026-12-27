# Client brief: Barakah Investment Partners Limited (fictional)

## The client

Barakah Investment Partners is a small Shariah-compliant investment company in Karachi. It does two kinds of
business, both of which end each month with a profit (or a loss) that must be divided correctly:

- **Musharakah partnerships**: the company puts money into eight small businesses as a partner, next to the
  owner of each business. Profit is shared in the ratio written in the partnership agreement. A loss is
  shared only in proportion to each partner's capital. Partners add or take back capital during the year.
- **Mudarabah investment pool**: sixty investors put money into one pool, and the company manages it as
  the mudarib (manager). The pool earns income from the company's financing. The company keeps an agreed
  share of the profit as manager, the rest belongs to the investors, divided by how much each had in the pool
  and for how many days. The company's own money is in the pool too.

The accountant now divides the profit in a spreadsheet. The reserves (profit equalisation and investment risk)
are kept in a separate sheet, no one can show how the month's profit was divided, and twice the shares added up
to a few rupees more than the profit.

## What the client asks for

1. A register of each partnership with its partners, capital movements and agreed profit ratio.
2. A monthly result for each partnership and its division between the company and the partner, with a loss
   divided by capital.
3. A monthly pool distribution: income, direct expenses, the two reserves, the manager's share and each
   investor's share, using daily balances and the account weightage.
4. Distribution that clears to zero: the shares and reserves always add up to exactly the month's profit.
5. The right accounting entries for each step, and a monthly report for the board and the Shariah adviser.

## What the client does not ask for

- Handling of customer deposits for payment or cash withdrawal on demand, and investor logins or statements
  by post.
- Tax deducted at source from investors' profit; the client will decide this with its tax adviser.
- Transfer of assets between pools; there is only one pool.

## Points to confirm with the Shariah adviser and the auditor

- That the profit equalisation reserve is set aside from gross income before the manager's share and the
  investment risk reserve from the investors' share after it, as the client's policy says.
- That the company's own money in the pool may earn the investors' share besides its manager's share.
- Whether the reserve may top up the investors' share when the month's profit falls short of the target,
  and that the target is only an expectation, never a promise.
- That a loss in a partnership is always divided by capital, and that profit is shared only from the actual
  monthly result.
- That in the pool a loss falls on the investors unless the manager was negligent or broke the terms.

## Standards

The curriculum names FAS 51 and FAS 35 (risk reserves) for this project, with FAS 1 for presentation. Their
paragraph references are added in Stage 2 after the standards' text has been checked; the rules are written in
the project's own words and no text is copied from the standards.

## Files received

- `data/input/partnerships.csv`: the eight partnerships, the partner and the agreed profit ratio.
- `data/input/capital_movements.csv`: every contribution and withdrawal of capital by each partner.
- `data/input/venture_results.csv`: the monthly result of each partnership, profit or loss.
- `data/input/investors.csv`: the sixty investment accounts and the company's own funds, with type and weightage.
- `data/input/pool_transactions.csv`: every deposit and withdrawal in the pool.
- `data/input/pool_income.csv`: the pool's gross income and direct expenses for each month.
- `data/input/client_settings.csv`: the manager's share, reserve rates, weightages and rules.
