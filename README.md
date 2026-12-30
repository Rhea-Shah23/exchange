# Quant@Illinois Trading Exchange

The exchange behind the Quant@Illinois 2026 trading competition, used by more than 200 people. Traders place orders from the web console or their own code, and the exchange matches them in real time.

This is a fork of [jamxu88/exchange](https://github.com/jamxu88/exchange), built by James Xu. I am learning the architecture and maintaining it for this year's competition.

![Trading console](screenshots/trading.png)

## What is an exchange?

An exchange is where buyers and sellers meet. You send an order saying what you want to trade, which side (buy or sell), how much, and at what price.

Orders that cannot trade yet wait in the **order book**. When a new order crosses a waiting one, the two **match** and a trade (a **fill**) happens. Better prices match first, and at the same price the earlier order goes first. The gap between the highest buy price and the lowest sell price is the **spread**.

## Using the exchange

Organizers give each competitor an API key.

**In the browser:** log in with your key, pick a market, choose buy or sell, set a price and quantity, and submit. Your positions, open orders and profit and loss are on the left.

**From code:** send the key in the `x-api-key` header.

```bash
curl -X POST http://localhost:8080/api/v1/orders \
  -H "x-api-key: YOUR_KEY" \
  -H "content-type: application/json" \
  -d '{"market":"BTC-USD","side":"BUY","price":1000,"quantity":5}'
```

For live order books and fills, connect to the WebSocket at `/ws`. The full API reference is in [`docs/`](docs/).

Prices and quantities are whole numbers. By default you can hold at most 1000 units long or short per market, and send 500 requests every 10 seconds.

## How it works

| Part | What it does |
|---|---|
| [`exchange/`](exchange/) | Rust (Axum) server with REST and WebSocket APIs. Each market has its own in-memory order book and engine thread. |
| [`client/`](client/) | Next.js trading console and admin panel. |
| Storage | Trading state lives in memory and is saved in the background, so disk writes do not slow down order entry. |
