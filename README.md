# Arth example data

The starting repo for [Arth](https://github.com/RSamyak/arth-tracker).  On GitHub, use this template and choose Private.

The repo is the book.  `chart/` holds the accounts and commodities, `journal/` the transactions by month, `prices/` the prices by year, and `statements/` a folder of lines for each account that has a statement.  `book.json` names the base currency.  The git log is the history.

Everything here is invented, from January to April 2026.  It shows a bank account in rupees and one in dollars, a card, a friend, a fund held at cost and valued at its price, a pension known only from its yearly statement, a payslip, and a remittance.  One repayment has no statement line, so the first page has something to show.

To start your own book, delete `journal/`, `prices/`, and `statements/`, then edit `chart/all.json`.  Keep the `opening` and `unsorted` accounts: the first takes opening balances, the second what is not yet sorted.
