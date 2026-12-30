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

## Run it locally

You need [Rust](https://rustup.rs) and Node.js. Start the server with your own admin token:

```bash
ADMIN_API_TOKEN=choose-a-token cargo run --release --manifest-path exchange/Cargo.toml
```

In a second terminal, start the web client at http://localhost:3000:

```bash
cd client
cp .env.example .env.local
npm install
npm run dev
```

In a third terminal, create a market, create a trader and open trading:

```bash
AUTH="authorization: Bearer choose-a-token"
JSON="content-type: application/json"

curl -X POST localhost:8080/api/v1/admin/markets -H "$AUTH" -H "$JSON" \
  -d '{"market_id":"BTC-USD","display_name":"Bitcoin","base_asset":"BTC","quote_asset":"USD","tick_size":1,"min_order_quantity":1,"reference_price":1000,"enabled":true}'

curl -X POST localhost:8080/api/v1/admin/users -H "$AUTH" -H "$JSON" \
  -d '{"username":"alice"}'

curl -X POST localhost:8080/api/v1/admin/trading/start -H "$AUTH" -H "$JSON" -d '{}'
```

The second command returns an `api_key`. Use it to log in as a trader, or log in with your admin token to open the admin panel.

## Admin panel

Organizers can start and stop trading, manage markets and bots, send messages to teams and watch system health.

![Admin panel](screenshots/admin.png)
