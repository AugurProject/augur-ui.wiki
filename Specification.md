# The Augur Client UI Specification

Concepts
========

* Event: A future event with outcomes to (optionally) be predicted.  
* Market: A grouping of events that are typically mutually exclusive. Grouping them makes it easier to see associated events, and allows each event to share the liquidity provided by the market creator's deposit. Traders purchase a given state of the market. An election market might have events "Hillary Clinton wins the 2016 Presidential Election" and "Unemployment by the end of 2016 will be below 5%." Then users could see the correlation between unemployment rates if Hillary were or weren't elected.
* Branch: Each "branch" in Augur has its own markets, events and reputation balances. If someone creates a Football branch, reporters who don't report on the outcomes of its events will only lose reputation in the Football branch, not in the General or any other branch. This allows the system to scale without requiring reporters to verify every single event.
* Period: The amount of time between votes on a given branch.
* Ballot: Each voting period, reporters are presented with a ballot of matured decisions to vote on.

Personas
========

**Traders** want to purchase outcomes in markets that are currently active.

**Market Makers** want to create new markets and events to make a profit from trading fees.

**Reporters** want to cast their ballot on outcomes of closed markets to make a profit from their trading fees.

UI
==

All views should are responsive and mobile-friendly.

### Branches

While branches are the parent of markets and events, there will only be one branch in the initial implementations of this PM. The UI excludes branches in the interim.

### Market List

The market list view lists the markets in the current branch, displaying their volumes and maturation date. We use the earliest maturation date of the events in a market to display.

Above the list is a button to add a new market.

### Add Market + Events

The add market screen displays the fields needed to create a market, and allows for the creation of events inline. 

The maturation date field is displayed once for the whole market, and is saved for each event.

The maturation date for a whole market is obtained via the market's tradingPeriod. The trading period is the same as the last expiring event expiration date in the market. Once reporting has begun for that period, users can no longer buy/sell shares in that market.

### Market Detail

The market detail view is the heart of this app and contains components like current percentage, price history graph, current price and volume, holdings and user commenting. Price information is charted for each event in the market, and the events are listed with their price of the "yes" outcome, volume and respective color in the charts. The events link to their detail pages.

It's likely that the most common markets in the early days will be binary markets, so the initial market trading UI focuses on this type. Markets with many states will be need to be treated in a significantly different manner that may warrant a different page-type entirely.

### Event Detail

The event detail page pares down the market detail page to display most of the same information, but only for one event. 

### No Event List

Until there's a use case for a list of all of the events in a branch, we'll leave this out. The market detail page functions as a per-market event list.

### Holdings

The holdings page displays a list of event outcomes with the number of shares held, their current price, and the current total value of the user's holdings of a given outcome. It also displays the total value of all held event outcomes. Each outcome links to its corresponding event detail page, where the user can buy and sell shares.

Users can send reputation to other accounts from the holdings page.

### Ballots

Ballots show, at a glance, all the events a reporter needs to vote on. It shows the most useful information for reporters (particularly the highest priced outcome), and should link to the market detail page for the given event. Reporters indicate their vote for each event, then click a "cast ballot" button. Then hashes the ballot and salt and broadcasts it to the network.

If a quorum has been reached and the reporting period is over, the client automatically broadcasts the users salt and ballot. When there's a use case for making that process manual, we'll add a way to disable automatic ballot broadcasting.

### Tour + Demo

On first launch, Augur explains itself to users. This is either a guided tour with tooltips that explain parts of the app, or a mobile-style app slideshow that explains the app with text and images. After the tour, users are prompted to enable demo mode if they don't have an Ethereum daemon running. Demo mode is also available from a menu so users can toggle over if the live data is too boring.

Key points:

* Augur is a decentralized prediction market platform that forecasts future events by letting people like you trade shares of future outcomes.
* Augur runs on a token called Reputation. The system figures out which outcomes actually happened by letting reporters—people who own Reputation tokens—vote on what happened. The more Reputation you have, the more your vote counts. Half of the trading fees are allocated to reporters who vote accurately by the amount of Reputation tokens they own.
* Market makers create new events to trade, and keep the markets trading smoothly by providing a deposit to smooth out unbalanced trades in a market. They are rewarded with the other half of the trading fees.
* Start trading, reporting, and making markets today! Let's forecast the future together.