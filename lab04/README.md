# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Mr.Supakorn Buthsak |
| **Nickname** | Phil |
| **Student ID** | 692115042 |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/hello` | 200, a welcome message |
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, only the items in that category |
| `GET /api/menu/F01` | 200, one item · unknown id: 404 `{ error }` |
| `POST /api/orders` with `{ "itemId": "D01", "qty": 2 }` | 201, the new order · unknown item or bad qty: 400 `{ error }` |
| `GET /api/orders` | 200, all orders |
| `DELETE /api/orders/1` | 204, no body · unknown id: 404 `{ error }` |
| any other `/api/...` | 404 `{ error: "No route GET /api/pizza" }` |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

A 404 means the address is wrong or the thing does not exist, like `GET /api/menu/X99`. 
A 400 means the address is right but the data I sent is wrong, like a POST to `/api/orders` with `qty: 0`.
My orders are gone after a restart because the `orders` array is only in the server's memory, not in a database.
I also learned that order matters in `app.js`: when I forgot `express.json()`, `req.body` was empty and every order got 400, and the 404 handler must be last or it answers everything. 

## AI-use statement

I used AI to help me write and explain my code errors. I fix it and ran npm wamrup amd npm test and npm start to check it.
