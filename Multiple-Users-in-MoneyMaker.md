# Multiple Users in MoneyMaker

## Scenario:
- Let's imagine there are 2 users, Alice and Bob.
- They shall each have their own account
- To log into an account they shall need a username and password (login system).
- All user's accounts shall be stored in the same file.
- The file shall use a JSON format
- The format of the JSON file shall be as follows:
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
- the login system shall need a verification stage.
