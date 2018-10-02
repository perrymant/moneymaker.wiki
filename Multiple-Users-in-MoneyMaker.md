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