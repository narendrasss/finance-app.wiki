# 13 December 2018

While writing the tests for the category class today I noticed a problem with the current data structure I am using. Currently the category class implements the new `Map` data structure from `ES6`.

Having a map as the collection of transactions allows me to retrieve, insert, and remove items quickly; `O(1)` time. However a map has no order, which will be an issue when implementing the 'recent transactions' list.

If I were to implement a recent transactions with a map I will have to:

1. Retrieve **all** transactions.
2. Sort the transactions by date.
3. Get the first 4 (or however many I will need to qualify as 'recent') transactions.

It felt quite unnecessary for me to both retrieve **and** sort for me to get efficiently. I should be able to just do the last step to get the recent transactions.

## Options

One possible option for me is to use a simple array of Transaction objects, and have the id of each transaction be its index in the array. This allows me to retrieve, insert and remove as quickly as before but also allows me to have a sense of order to get recent transactions quickly. 

We have some problems though:

+ Removing transactions may lead to gaps. For example if we have `[0,1,2,3]` and we remove transaction 2, we have `[0,1,?,3]`. This is very memory inefficent. Of course we could move all the remaining elements over, but that seems unnecessary.
+ Same issue as above for additions.

The option that I ended up going for is to keep the map and add an additional fixed-size array that represents the most recent transactions. The addition operation will simply add to this array and the removal operation will additionally check if the array contains the transaction to be removed.
