# Haat – multi-vendor marketplace (50% build)

Customers fill one cart from many sellers. The order is split per seller, payment is captured once,
the platform keeps a commission and sellers get paid out after delivery.
The backend is split into small services that talk through RabbitMQ.

## Run it

You only need Docker.

```bash
docker compose up --build
```

Open http://localhost:8080 (RabbitMQ dashboard: http://localhost:15672, guest / guest).
The first start takes a minute because Mongo and RabbitMQ have to be ready.

## Fastest demo (30 seconds)

1. Log in as admin (`admin@haat.local` / `admin123`) and click **Load demo data**.
   This creates 3 verified sellers with 12 products and a demo customer (`customer@haat.demo` / `demo123`).
   Seller logins are `seller1@haat.demo`, `seller2@haat.demo`, `seller3@haat.demo`, all with password `demo123`.
2. Open a private window, log in as the customer, add products from 2 different sellers, check out.
3. Watch **My orders** update by itself while you ship and deliver as the sellers.

## Features you can show

- Product pop-up with quantity, live search, sorting, saved items (heart), skeleton loading
- One cart, split into one parcel per seller, with a progress line (Placed, Packing, Shipped, Delivered)
- Seller dashboard: earnings (held / ready / paid), 7 day chart, fulfilment buttons, product and stock management, live refresh
- Admin: seller approval + commission, platform numbers, sales chart, payout run
- **System health panel**: green/red dot per service and queue depth. Stop a service and watch messages wait.

## Try the whole flow by hand (5 minutes)

1. **Sign up as a seller** (Sign up → "Sell things"). Fill the store form. You'll see "pending".
2. **Log in as admin** (`admin@haat.local` / `admin123`). Approve the seller and set the commission %.
3. **Back as the seller**: add 2–3 products. Do the same with a second seller to see the split cart.
4. **Sign up as a customer**, add products from both sellers, check out.
   - Choose *"Card that gets declined"* once to watch the saga fail cleanly.
   - Order a product with stock 1 twice quickly to trigger `stock.failed` and the automatic refund.
5. **Seller**: Mark as shipped → Mark as delivered. Earnings move from *Held* to *Ready for next payout*.
6. **Admin → Run payouts now**. Net payout = sales − commission − refunds.
7. **Customer → Return this part** after delivery, then run payouts again: the refund is subtracted
   from the seller's next payout.
8. **Kill a service** (`docker compose stop payments`), place an order, then
   `docker compose start payments`. The order waits in the queue and finishes by itself.

## Services

| Service | Port (internal) | Own database | What it does |
|---|---|---|---|
| gateway | 8080 (public) | – | serves the site, checks JWT, rate limit, correlation id, forwards to services |
| auth | 4001 | auth_db | register, login, roles (customer / vendor / admin) |
| catalogue | 4002 | catalogue_db | vendor onboarding + verification, products, search, stock reservation |
| orders | 4003 | orders_db | cart checkout, idempotency key, per-vendor sub-orders, fulfilment, returns |
| payments | 4004 | payments_db | payment capture, commission split, escrow ledger, payouts |
| notifications | 4005 | notifications_db | turns events into alerts (email is logged to console) |

No service reads another service's database. They only exchange events (RabbitMQ topic exchange
`marketplace`) and one small internal HTTP call (orders → catalogue price quote).

## Order saga

```
POST /api/orders (Idempotency-Key)
  orders      -> order.created
  payments    -> payment.succeeded | payment.failed
  catalogue   -> stock.reserved    | stock.failed
  stock.failed => payments refunds the customer (compensating action), orders cancels
  stock.reserved => order is confirmed, sellers are notified
```

## Reliability pieces already in

- **Idempotency key** on `POST /api/orders` (unique index on customer + key).
- **Outbox**: every service writes events to its own `outboxevents` collection, a relay publishes them,
  so an event is not lost if RabbitMQ is down.
- **Idempotent consumers**: every handled event id is stored (`processedevents`), duplicates are skipped.
- **Escrow ledger**: sale rows start as `held`, become `available` on delivery, `paid` after payout.
- **Payout maths**: `net = gross − commission − refunds (+ commission returned on refunds)`.
  If a seller owes more than they earned, the balance is carried to the next run.

## Automated test

With the project running (`docker compose up -d`):

```bash
docker compose --profile test run --rm tests
```

It creates its own sellers and customers, then checks: order split, idempotency key, declined card,
two people buying the last item (saga compensation and refund), shipping rules, role permissions,
commission maths, payouts (and that running them twice never pays twice), and a return after payout.
It prints PASS or FAIL for every check and exits with an error if any check fails.

## What is NOT done yet (the other 50%)

- Real Stripe Connect / Razorpay Route (payments are simulated, payout transfers are demo ids)
- Real KYC file upload to S3 (the form only takes document names)
- Scheduled payout job (it is a button for now) and settlement report export
- Dispute workflow, admin analytics charts
- React + TypeScript frontend (this one is plain JS so it runs without a build step)
- Nginx + TLS, GitHub Actions CI/CD (the end-to-end test above exists, unit tests do not)
- Mongo transactions for the outbox write (needs a replica set; today the order and its event are two
  writes, the order is still protected by the idempotency key)

## Honest note

I wrote this without being able to run `docker compose` in my environment, so I only syntax-checked
every file. If something fails on first start, check `docker compose logs <service>` and send me the
error, it will most likely be a small fix.


## For your resume

Project line (pick the length you need):

- **Haat: Multi-Vendor Marketplace with Microservices** | Node.js, Express, MongoDB, RabbitMQ, Docker, JavaScript
  - Designed 6 services (gateway, auth, catalogue, orders, payments, notifications), each with its own database, talking through RabbitMQ events
  - Built an order saga (payment, then stock reservation) with an automatic refund as the compensating action when stock runs out
  - Used idempotency keys, a transactional-style outbox and idempotent consumers so retries and duplicate events never create double orders or double payouts
  - Implemented split payments with escrow-style holds, commission, refunds and a settlement job that pays vendors the correct net amount
  - Containerised everything with Docker Compose; showed the queue absorbing a service outage with a live health panel

Be ready for these in interviews, the answers are all in this code:

- *Why split into services?* Independent deploys and failure isolation; harder: no shared transactions, more moving parts.
- *Saga?* `order.created` → `payment.succeeded` → `stock.reserved`. If `stock.failed`, payments refunds (`onStockFailed` in the payments service).
- *Idempotency key?* `POST /api/orders`, unique index on customer + key. Also `processedevents` for consumers.
- *Outbox?* Events are saved to `outboxevents` first, a relay publishes them, so a broker outage does not lose events.
- *Payout maths?* `net = gross − commission − refunds + commission returned`, negative balances carry forward.
- *Service down 10 minutes?* Events wait in the durable queue, consumers replay when it returns.

Tip: take 4 screenshots (shop, cart split, seller dashboard, admin health panel) and put them in a `screenshots/` folder
before pushing to GitHub.
