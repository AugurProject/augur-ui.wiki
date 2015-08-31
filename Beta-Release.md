## Augur Beta Release - December 25th, 2015

In an effort to be live for the 2016 US Presidential Primaries, we're aiming to have a feature complete Augur by December 25, 2015.  Merry Christmas!

#### Client Automated Testing

Using data/rpc fixtures, we'll implement an automated testing suite on the client to reduce regression.

#### Categorical Markets

Going beyond just yes or no, we'll implement a categorical market type that allows for more and custom outcomes.  

#### Scalar Markets

Another market-type allowing for a range of possible outcomes.

#### Price History

A pretty graph of previous prices for each market.

#### Market Commenting

Basic commenting on markets with support for up/down voting and flagging.

#### Market Metadata

Due to cost of on-chain data, some of a market's less critical data will be stored in some off-chain, yet secure strategy. This is such things as a market's related resource URLs, a more detailed description, images, etc.

#### Market Searching and Sorting

As the market population grows it'll become essential to be able to easily search for markets of interest and sort them by various properties.

#### Holdings Improvements

At-a-glance improvement to a user's holdings such as profit/loss, buy price, limit orders, etc.

#### Limit Orders

You're welcome.

#### Market Load Optimizations

As Augur scales in market population, the current loading of markets and their related data will become less practical.  We'll be exploring various strategies to overcome this.

#### Artificial Economy

To better test the system without real money, we'll be deprecating unlimited faucets and implementing some form of an artificial economy with scarcity and incentives.

#### Stack Failure Tolerance

We're building on top of a fairly complex stack that can fail in various ways especially in it's infancy.  The client should not make any assumptions and fail gracefully. 

#### User Documentation / Tutorial

Similar to when you use gmail for the first time, walk a new user through what's possible on the platform.