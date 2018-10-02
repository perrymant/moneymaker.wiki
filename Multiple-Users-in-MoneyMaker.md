# Multiple Users in MoneyMaker

## Scenario:
- Let's imagine there are 2 users, Alice and Bob.
- They shall each have their own account.
- When an account is generated, each user shall register using a username and password.
- The application shall generate an Id (of `long` data type), which will increment by 1 from 1 for each successive user registered to the system.
- To log into an account they shall need a username and password (login system).
- All user's accounts shall be stored in the same file named "accounts". This is to be considered the persistent database.

## Format of Persistent Storage
- The "accounts" file shall use a JSON format.
- The format of the "accounts.json" file shall be as follows:
<pre>
{
  "accounts": [
    {
      "id": 1,
      "username": "Alice",
      "password": "Password1",
      "transactions": [
        {
          "description": ...,
          "date": ...,
          "amount": ...,
          "transactionType": ...,
          "balance": ...,
        },
        ...
      ]
    },
    ...
  ]
}
</pre>
## Verification
- The login system shall need a verification stage.
- Initially the login system shall be simple - it will check the username and password in "accounts.json".
- It will be desirable that the username and password are kept in a secure location, and that this information is kept hidden from malicious entities, using appropriate encryption.

## Multiple users
- Multiple users should be able to make use of the system at the same time. 
- Further consideration is needed for simultaneous transactions. For example, if Alice makes a transaction to Bob, and Bob makes a transaction to Alice at the same time then this needs to be carefully handled.
- All modifications of persistent objects performed within the boundary of the transaction will either [(link to SO article)](https://stackoverflow.com/questions/34832758/how-to-handle-transactions-with-concurrency-access-in-spring):
1. be commited at the end of the transaction (i.e. all modification are persisted in the DB)
1. be rollbacked at the end of the transaction (i.e. none of the modifications are persisted in the DB) 

## Locking and Concurrency 
`Locking` is a technique for handling database transaction concurrency (`concurrency`: the ability to work with the data on more than one queue at the same time.) When two or more database transactions concurrently access the same data, locking is used to ensure that only one transaction at a time can change the data.
There are generally two locking approaches: `optimistic` and `pessimistic`. Optimistic locking assumes that there
will be infrequent conflicts between concurrent transactions, that is, they won't often try to read and change the
same data at the same time. In optimistic locking, the objective is to give concurrent transactions a lot of freedom to process simultaneously, but to detect and prevent collisions. Two transactions can access
the same data simultaneously. However, to prevent collisions, a check is made to detect any changes made to the data since the data was last read.
[(information from Oracle.com)](https://blogs.oracle.com/enterprisetechtips/locking-and-concurrency-in-java-persistence-20)

`Pessimistic concurrency control` – This implies that the service locks the resource so that a client cannot updated it. While the resource is locked, no other client can modify it.

`Optimistic concurrency control` – This implies that a client first obtains a token for the update operation. Once the token is received, it allows the client to perform the update. However, the changes will only apply if the token is still valid.
[(information from 4psa.com)](https://blog.4psa.com/rest-best-practices-managing-concurrent-updates/)