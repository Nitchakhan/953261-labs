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
| _add one row for each of your routes_ | |

## Screenshot

![My Kad Café order page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_
400 error mean the data you sent to server is invalid but 404 error mean the page, route or item you request doesn't exist.
Your orders gone after a restart because they're stored temporarily. When the server restart, it reset to empty list.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
Yes, I use AI to explain the error message in some task.