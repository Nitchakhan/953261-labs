# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Nitchakhan Wongprateepsiri |
| **Nickname** | Foam |
| **Student ID** | 692115015 |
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
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, filtered menu items with category drink |
| `GET /api/menu/F01` | 200, matching menu item |
| `POST /api/orders ({ "itemId": "D01", "qty": 2 })` | 201, { "id": 1, "itemId": "D01", "name": "Thai Iced Tea", "qty": 2, "total": 90} |
| `GET /api/orders` | 200, all orders |
| `DELETE /api/orders/1` | 204, empty body |
| `any other /api/...` | 404 { error: "No route GET /api/pizza" } |

## Screenshot

![My Kad Café order page](screenshot.png)

## What I learned today

400 error mean the data you sent to server is invalid but 404 error mean the page, route or item you request doesn't exist.
Your orders gone after a restart because they're stored temporarily. When the server restart, it reset to empty list.

## AI-use statement

Yes, I use AI to explain the error message in some task.