Welcome to the auction wiki!

This is an auction platform desiged in Node.js.  A node server will be required to run this program.  Once node has been setup, you may start the application by calling auction.js.  By default, this will startup the server on port 3000.

**Auctioneer:**
browse to: localhost:3000/auction


**bidders:**
browser to: localhost:3000/bidder

All bidders will initially see "waiting for auction to begin":

![](https://i.ibb.co/W38DB9X/bidder1.png)

The auctioneer, will be able to set the item's description and starting bid:

![](https://i.ibb.co/dGPxzCL/auction.png)

Once the auction has started, a timer will start from 30 seconds and countdown to 0.  All bidders must submit their bids at this time.

Auctioneer will see:

![](https://i.ibb.co/xHBHgBf/auction-started.png)

Bidders will see:

![](https://i.ibb.co/1sN4Xcj/bidder-auction-Started.png)

All bidders and the auctioneer will be able to see who has the highest bid, and what their bid is.  

Bidders will see:

![](https://i.ibb.co/hVWHHsr/make-bid.png)

Auctioner will see:

![](https://i.ibb.co/7bcmBKL/view-top-bidder.png)

Once the timer has reached zero, the highest will will be deemed the winner of the auction.
