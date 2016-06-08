In this file: https://github.com/AugurProject/augur/blob/b8c9210a187f1218019ba7ce42588fe040349ca5/src/modules/transactions/actions/add-transactions.js#L13

you added a convenience `id` prop to the transaction object:

```
const transactionID = makeTransactionID();
transaction.id = transactionID;
p[transactionID] = transaction;
```

This is an important one to bring up with the @all as it is a non-obvious anti-pattern for our setup.

I'm sure u've all noticed that our state (aka `getState()`) is primarily composed of objects, who's keys are the id of the object, and has few/no arrays. This is so we can keep our state very flat and flexible to be easily composed later on in selectors in any which way. So for example, instead of having an array for `marketsData` which has an array of `outcomes`, making it difficult to pull out a specific outcome for another purpose, we instead have these flatter objects allowing us to directly get the outcome we need: `outcomesData[marketID][outcomeID]`

Since the keys are the ids themselves you will notice that in various places, the code makes sure to remove any `id` property from the objects themselves:

`[{ id: 1, name: 'yo' }, {id: 2, name: 'bo'}]` becomes `{ 1: { name: 'yo' } , 2: { name: 'bo'} }` << notice the new object doesn't have the id property any more

This is a very important pattern because it avoids very hard to find esoteric bugs later on that arise when the `id` property was, for some reason not kept in sync with the key. By removing the `id` property, we ensure that the rest of the code remains consistent on what the `id` of the object really is (one source of truth), and does not require us to keep various properties in sync.

Once we come to selectors we can do whatever we like, and u will notice very often we re-add the id property back to the object when we build our array structures.

Tomas this should be changed back to exclude the id.