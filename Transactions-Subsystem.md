Most transactions that hit the ethereum blockchain, such as trade, createmarket, register - are not invoked directly by user actions

Instead, we have a transaction sub-system that keeps track of and manages transactions as they run

This means to accomplish something like createMarket, we need two actions, one to add the transaction to the transaction subsystem, and a second the defines how that transaction should run

If you take a look under transactions/actions, you will see examples of various add transaction actions:

- `add-create-market-transaction`
- `add-report-transaction`
- `add-trade-transaction`


Adding a transaction is simply creating a transaction object and dispatching it, so that it gets added to the `transactions` reducer for later processing

A transaction object looks something like this:

```
{
    type: BUY_SHARES, (required)
    shares: numShares, (optional)
    ether: amountEther, (optional)
    gas: amountGas, (optional but will be required soon)
    data: {}, (optional, any data u want to use later on for processing or display)
    action: (transactionID) => dispatch(tradeShares(transactionID, marketID)) (required)
}
```

The most important properties are `type` and `action`, technically a transaction can simply be:

```
{
   type: SOME_TYPE,
   action: (transactionID) => dispatch(someAction(transactionID))
}
```

`action` is automatically invoked by the transaction system, and passed into it the transaction id

If normally u would have written and called `createMarket(marketID, someProp)`

With the transaction system u would do:

```
{
   type: SOME_TYPE,
   action: (transactionID) => dispatch(createMarket(transactionID, marketID, someProp))
}
```

The `createMarket` function can be written as it normally would have been, except for one thing: it should also update the status of the transaction. That's what the transaction id is for

So if `createMarket` was something like:

```
function createMarket() {
   // do step 1
   // do step 2
   //do step3
}
```

now it would be:

```
function createMarket() {
   // do step 1
   // update transaction status
   // do step 2
   // update transaction status
   //do step3
   // update transaction status
}
```

The updates are arbitrary and only what makes sense depending on the use-case and what events are happening - generally the more updates the better

To update a transaction status you simply call: `dispatch(updateExistingTransaction(transactionID, { status: CREATING_MARKET }));`

You can write anything u want in the `status`:

`dispatch(updateExistingTransaction(transactionID, { status: 'yo momma so fiiiine' }));`

and it will be displayed in the ui in the status field

There are a couple of special statuses tho, found under `transactions/constants/statuses`:

```
export const PENDING = 'pending';
export const SUCCESS = 'success';
export const FAILED = 'failed';
export const INTERRUPTED = 'interrupted';
```

`PENDING` is automatically set when u first add the transaction, and is the starting state
`SUCCESS` and `FAILED ` are the ending states to mark the transaction is done (edited)
`INTERRUPTED ` is for a later feature

There is additionally one other useful field that you could choose to make use called `message`:

`dispatch(updateExistingTransaction(transactionID, { status: FAILED, message: 'this is a longer message in very small font displayed under the status in the ui' }));`

or

`dispatch(updateExistingTransaction(transactionID, { status: SUCCESS, message: 'what a success this was!'  }));`

or

`dispatch(updateExistingTransaction(transactionID, { status: 'still processing!', message: 'i am still processing!'  }));`