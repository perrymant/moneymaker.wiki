# Engineering design

Please see the accompanying [Product Design](Product-Design.md).

This document seeks to convey how the commands flow through the code, and will highlight the public methods available.

#### An overview:

The transactions are stored and retrieved in a JSON format to and from the user’s home directory on their local drive. However, it is the filename that decides which account is being used to store transactions - therefor the system could (out of scope for this design) implement the possibility of allowing the user to choose the account, and view all historical transactions. Furthermore, a report can be generated from these stored transactions for the user to view historic transactions and their balance. If no choice is made, or an erroneous choice is selected, then the application will print out a help file with the list of commands (out of scope for this design).

When `Main` is called, it starts the `Application` class, where a choice may be made to create a `transaction`. When a transaction is made by an `amount`, the application will infer via the presence of a negative sign if it is a deposit or withdrawal. The transaction **must** include a `description` in quotation marks so as to parse this as the description and to infer the `date` component of the command. The command may finally include a `date` (in ISO 8601 date format [YYYY-MM-DD]) - but if this is not given then the application will automatically register the transaction as taking place on the day that the command was given.

## User requesting `report`:

The `report` command will display all historic transactions in JSON.

## The file format of the stored transactions

The JSON file is sored in the user’s home directory at the following locations:
- For MacOS and Linux: `~/.moneymaker.json`
- For Windows: `C:\Users\Home\.moneymaker.json`

#### An example of a stored account will follow this structure:

```JSON
{
  "transactions": [
    {
      "description": "...",
      "date": "...",
      "amount": "...",
      "transactionType": "...",
      "balance": "...",
    },
    "..."
  ]
}
```

## 1. report

```
+--------+     +------------------------+
|        +~~~~~>    ReportController    |
|        |     +----------^-------------+
|        |                |
|  USER  |                |
|        |     +----------v-------------+
|        |     |  ReportService         |
|        |     |  - fetch Transactions  |     +-------+\
|        |     |  - Calculate balance   |     |       | \
|        |     |  - data mapping: RR    |     |       |  \
+--------+     +----------^-------------+     |       +--+
                          |                   |          |
                          |                   |          |
               +----------v-------------+     |          |
               |  ReportRepository      <======          |
               +------------------------+     +----------+§
                                             moneymaker.json
```

## 2. transaction

```
+------+
|      |      +--------------------------------------+
| USER +~~~~~~>         TransactionController        |
|      |      +------------------+-------------------+
+------+                         |
                                 |
              +------------------v-------------------+
              |   TransactionService                 |
              |   - validation                       |
              |       - if fail: `status code 400`   |
              +------------------+-------------------+
                                 |
                                 |
              +------------------v-------------------+
              |  - data mapping (if neccessary)      |
              |  - update transactionlist in file    |
              |      - if excepn: `status code 500`  |
              +--------------------------------------+
```

## Task Breakdown:

1. JSON file with seed data of a report (data the same as with the DefaultTransactionMaker data).

1. Read the JSON file via a CLI command, replace Report to now read from this file.


# Create GET endpoint ("report") to read the JSON file.

1. Main CLI to Spring App.
1. Add a ReportController that always returns a hard-coded String. Test this.
1. Get this ReportController to read from the JSON file.

# Add a ReportService that calculates the balance.

1. Make Account hold list of Transactions instead of ReportLines. (no balance here.). Create a ReportRepository that reads the JSON file, into an Account object.

1. Create a new ReportResponse POJO
Field: A list of ReportLines
looks like:
```JSON
{
  "transactions": [
    {
      "description": "...",
      "date": "...",
      "amount": "...",
      "transactionType": "...",
      "balance": "...",
    },
    "..."
  ]
}
```

1. Create a Mapper class that turns Account into ReportResponse.

1. Create a ReportService that takes the Account obj and turns it into a ReportResponse (data mapping). Return the ReportResponse mapped data.

Clean up CLI code
