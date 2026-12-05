# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Nitchakhan Wongprateepsiri |
| **Nickname** | Foam |
| **Student ID** | 692115015 |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

![My Kad Café page](lab03\screenshot.png)

## What I learned today

The reason why fetch need await twice is because getting data take 2 steps which are 1.wait for server to response 2.wait to download response.
The page show "Loading menu..." while it wait for the data to load and the page show "Sorry, the menu could not be loaded (HTTP 500). Please try again later." when it fails.

## AI-use statement

Yes, I used AI to explain the cause of the error that happen in Part D.
