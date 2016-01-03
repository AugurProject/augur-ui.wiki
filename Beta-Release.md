## Augur Beta Release

*Note: updated info can be found on the [Beta milestone page](https://github.com/AugurProject/augur/milestones/Beta)!*

### In Progress
- **Client Automated Testing:** Using data/rpc fixtures, we'll implement an automated testing suite on the client to reduce regression.
- **Market Metadata:** Due to cost of on-chain data, some of a market's less critical data will be stored in some off-chain, yet secure strategy. This is such things as a market's related resource URLs, a more detailed description, images, etc.
- **Market Sorting:** As the number of markets increases it will be essential to be able to easily sort them.
- **Holdings Improvements:** At-a-glance improvement to a user's holdings such as profit/loss, buy price, limit orders, etc.
- **Artificial Economy:** To better test the system without real money, we have deprecated the cash/rep faucets.  In place of the faucets, we're allowing users to exchange (play) Ether for (play) cash, at a 1:1 exchange rate.
- **User Documentation / Tutorial:** Similar to when you use gmail for the first time, interactively walk a new user through what's possible on the platform.
- **Limit Orders:** Implement an order book and allow users to place limit orders (to be used along with the LS-LMSR automated market maker).

### Complete
- **Categorical Markets:** Multiple-choice markets (e.g., "Who will win the 2016 U.S. Presidential election?")
- **Scalar Markets:** Numerical markets (e.g., "What will the high temperature be in December 2017 in San Francisco, CA?")
- **Price History:** Used Highcharts to implement market price history graphs.
- **Market Commenting:** Commenting on markets. (May add up/down voting and flagging.)
- **Market Searching:** As the number of markets increases it will be essential to be able to easily search for markets of interest.
- **Market Load Optimizations:** Implemented combined market getter methods on the [markets contract](https://github.com/AugurProject/augur-core/blob/master/src/data%20and%20api/markets.se).  This speeds up the initial market loading sufficiently for "regular webpage-like" speeds.
- **Stack Failure Tolerance:** We're building on top of a fairly complex stack that can fail in various ways especially in it's infancy.  The client should not make any assumptions and fail gracefully. (Note: is it hubristic to say this is "complete"?  It's steadily improving, at any rate...)