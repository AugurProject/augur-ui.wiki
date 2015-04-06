# The Augur Client UI Specification

## Pagetypes and URI scheme
* Home/Main (/)
* Branch View (/_branch-slug_)
* Market View (/_branch-slug_/market/_id_)
* Event View (/_branch-slug_/event/_id_)
* Reporting (/reports)
* Ethereum (modal)
* Reputation management (modal)
* Account details and settings (modal)

**Notes:**

The home page should have several components such as featured markets, summary dashboard of users assets and perhaps and alternate navigation to branches/markets.

While branches are the parent of markets and events, there will only be one branch in the initial implementations of this PM. It might behoove us to forgo the branch slug from the URI and implement that when need.  Naked market and event URIs could be redirected to the root branch later if needed.

The market view will be the heart of this app and contain components like current percentage, price history graph, current price and volume, buy/sell, holdings and user commenting.

It's likely that the most common (at least at first) markets will be binary and the initial market trading UI should probably focus on this type.  It's likely that markets with many states will be need to be treated in a significantly different manner that may warrant a different page-type entirely.

Adding markets and events will be implemented as modal dialogs from the relevant view.

Reporting will show, at a glance, all the events a user needs to report/vote on.  It should reveal as much metadata about the events as comfortable to the viewport, with further details available in 0-1 clicks.

All views should be responsive and mobile-friendly.


