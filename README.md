# Quant@Illinois Trading Exchange

The exchange behind the Quant@Illinois 2026 trading competition, used by more than 200 people. Traders place orders from the web console or their own code, and the exchange matches them in real time.

This is a fork of [jamxu88/exchange](https://github.com/jamxu88/exchange), built by James Xu. I am learning the architecture and maintaining it for this year's competition.

![Trading console](screenshots/trading.png)

## What is an exchange?

An exchange is where buyers and sellers meet. You send an order saying what you want to trade, which side (buy or sell), how much, and at what price.

Orders that cannot trade yet wait in the **order book**. When a new order crosses a waiting one, the two **match** and a trade (a **fill**) happens. Better prices match first, and at the same price the earlier order goes first. The gap between the highest buy price and the lowest sell price is the **spread**.
