# API specification design

Please see the accompanying [Product Design](product-design.md) & [Engineering Design](engineering-design.md).
Personal notes about REST API design [here](https://github.com/perrymant/learning-notes/blob/master/17-rest-api-design.md)

## Overview
```
               +-------+
  ~o/    CLI   |       |
  /O  --------->       |         +---+
  / \          |  APP  |  local  |   |\
               |       +--------->   +-+
               |       <---------+     |
 ╔═══╗   HTTP  |       |         |     |
 ║  ║ -------->       |         +-----+
 ╚═══╝ <-------+       |     moneymaker.json
/═com═\        |       |
               +-------+
```

## 1. report
The `report` request obtains a report of their account.
```
+--------+     +------------------------+
|        +----->    ReportController    |
|        |     +----------+-------------+
|        |                |
|  USER  |                |
|        |     +----------v-------------+
|        |     |  ReportService         |
|        |     |  - fetch Transactions  |     +-------+\
|        <-----+  - Calculate balance   +----->       | \
|        |     |  - data mapping        <-----+       |  \
+--------+     +----------+-------------+     |       +--+
                          |                   |          |
                          |                   |          |
               +----------v-------------+     |          |
               |  ReportRepository      +----->          |
               +------------------------+     +----------+
                                             moneymaker.json
```

#### Request
| Method | URL         |
|--------|-------------|
| GET    | api/report  |

#### Response
- 200: a `report statement` will be sent:
```json
{
  "report": [
    {
      "date": "2018-11-28T17:34:45Z",
      "amount": 1234,
      "balance": 12345678,
      "description": "blah"
    }
  ]
}
```

- 500:  "Something went wrong. Please try again later.":
```json
{
    "message" : "Something went wrong. Please try again later."
}
```

## 2. transaction
A `transaction` request is sent to append a new transaction to an account.
```
+------+
|      |      +--------------------------------------+
| USER +------>         TransactionController        |
|      |      +------------------+-------------------+
+---^--+                         |
    |                            |
    |         +------------------v-------------------+
    |         |   TransactionService                 |
    |         |   - validation                       |
    |         |       - if fail: `status code 400`   |
    |         +------------------+-------------------+
    |                            |
    |                            |
    |         +------------------v-------------------+
    |         |  - data mapping (if neccessary)      |
    +---------+  - update transactionlist in file    |
              |      - exception: `status code 500`  |
              +--------------------------------------+
```

#### Request
| Method | URL             |
|--------|-----------------|
| POST   | api/transaction |

#### Response

- 200: A `transaction statement` will be sent:
```json
{
  "transaction": {
    "date": "2018-11-28T17:34:45Z",
    "amount": 1234,
    "description": "blah"
  }
}
```

- 400:  "The request contains bad syntax or cannot be completed.":
```json
{
    "data" : { "Error" : "The request contains bad syntax or cannot be completed." }
}
```

- 500:  "Something went wrong. Please try again later.":
```json
{
    "message" : "Something went wrong. Please try again later."
}
```
