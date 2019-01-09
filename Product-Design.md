# Product design

### The basic outline of the Moneymaker app is that a user can:
- make a `transaction`
- generate a `report` to view transactions

Please see the accompanying [Engineering Design](Engineering-Eesign.md).

The budget calculator should have a way of reporting and adding transactions to an account.

Notes:
- The amount can be positive and negative.
- A description **must** be included and surrounded by quotation marks.
- the date **must** be given in the ISO 8601 format.
- If no arguments, or erroneous arguments are given to `moneymaker` then the application will return an errror message in the body as well as the status code.
- Moneymaker is able to take credit and debit transactions, and then display these as a report.
- To add credit you must add a description.
- If no date is provided then the current date will be used.

# API specification design

Please see the accompanying [Product Design](product-design.md) & [Engineering Design](engineering-design.md).
Personal notes about REST API design [here](https://github.com/perrymant/learning-notes/blob/master/17-rest-api-design.md)

## Overview
```
               +-------+
               |       |
               |       |         +---+
               |  APP  |  local  |   |\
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
