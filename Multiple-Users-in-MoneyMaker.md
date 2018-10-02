# Multiple Users in MoneyMaker

## Scenario:
- Let's imagine there are 2 users, Alice and Bob.
- They shall each have their own account.
- To log into an account they shall need a username and password (login system).
- All user's accounts shall be stored in the same file named "accounts". This is to be considered the persistent database.
- The "accounts" file shall use a JSON format.
- The format of the "accounts.json" file shall be as follows:
<pre>
{
  "accounts": [
    {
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
- Multiple users should be able to make use of the system at the same time. 
- Further consideration is needed for simultaneous transactions. For example, if Alice makes a transaction to Bob, and Bob makes a transaction to Alice at the same time then this needs to be carefully handled.
- All modifications of persistent objects performed within the boundary of the transaction will either [(link to SO article)](https://stackoverflow.com/questions/34832758/how-to-handle-transactions-with-concurrency-access-in-spring):
1. be commited at the end of the transaction (i.e. all modification are persisted in the DB)
1. be rollbacked at the end of the transaction (i.e. none of the modifications are persisted in the DB) 
- The login system shall need a verification stage.
- Initially the login system shall be simple - it will check the username and password in "accounts.json".
- It will be desirable that the username and password are kept in a secure location, and that this information is kept hidden from malicious entities, using appropriate encryption.