# Personal Finance Ontology (PFO)

An RDF vocabulary for personal finance data. Extends [schema.org](https://schema.org/) with classes and properties for double-entry bookkeeping, bank statements, investment securities, and transaction scheduling.

## Namespace

```
https://sflinter.github.io/personal-finance-ontology#
```

Preferred prefix: `pfo:`

## Usage

```turtle
@prefix schema: <http://schema.org/> .
@prefix skos:   <http://www.w3.org/2004/02/skos/core#> .
@prefix pfo:    <https://sflinter.github.io/personal-finance-ontology#> .

<urn:example:account:1> a schema:BankAccount ;
    schema:name "Main Checking" ;
    schema:currency "EUR" ;
    pfo:accountType "Checking" ;
    pfo:accountClass 1001 .

<urn:example:category:100> a pfo:ExpenseCategory ;
    schema:name "Food" ;
    pfo:categoryType "expense" .

<urn:example:category:101> a pfo:ExpenseCategory ;
    schema:name "Groceries" ;
    pfo:fullName "Food:Groceries" ;
    skos:broader <urn:example:category:100> .

<urn:example:transaction:1> a pfo:Transaction ;
    schema:name "Weekly Shop" ;
    schema:dateCreated "2026-03-15"^^xsd:date ;
    pfo:lineItem <urn:example:lineitem:1> , <urn:example:lineitem:2> .
```

## Schema.org Reuse

PFO reuses schema.org types where they map well:

| PFO Usage | schema.org Type |
|---|---|
| Bank/savings/cash accounts | `schema:BankAccount` |
| Credit card accounts | `schema:CreditCard` |
| Investment accounts | `schema:InvestmentOrDeposit` |
| Loan accounts | `schema:LoanOrCredit` |
| Securities (stocks, funds) | `schema:FinancialProduct` |
| Security trades | `schema:TradeAction` |
| Tags | `schema:DefinedTerm` |

Common schema.org properties used: `schema:name`, `schema:description`, `schema:currency`, `schema:amount`, `schema:price`, `schema:tickerSymbol`, `schema:dateCreated`, `schema:startDate`, `schema:endDate`, `schema:startTime`.

Category hierarchies use `skos:broader` from [SKOS](https://www.w3.org/2004/02/skos/).

## Classes

- **pfo:Account** — Generic financial account (base class)
- **pfo:RealEstateAccount** — Real estate property tracking
- **pfo:IncomeCategory** — Income classification
- **pfo:ExpenseCategory** — Expense classification
- **pfo:Transaction** — Financial transaction with line items
- **pfo:LineItem** — Split within a transaction
- **pfo:BankStatement** — Reconciliation statement
- **pfo:Holding** — Portfolio position
- **pfo:SecurityIncome** — Dividend/interest event
- **pfo:SecurityPrice** — Historical OHLCV price data
- **pfo:TransactionTemplate** — Reusable transaction template
- **pfo:LineItemTemplate** — Template line item
- **pfo:ImportRule** — Bank import matching rule
- **pfo:ScheduledTransaction** — Recurring transaction schedule

## License

MIT
