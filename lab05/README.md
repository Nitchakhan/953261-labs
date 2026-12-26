# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | Nitchakhan Wongprateepsiri |
| **Nickname** | Foam |
| **Student ID** | 692115015 |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| `/menu` | `menu.ejs` | `title`, `items`, `shop` |
| `/menu/:id` | `item.ejs` | | `title`, `item`, `shop` |
| `/about` | `about.ejs` | `title`, `shop` |
| `any other address` | `404.ejs` | `title`, `shop` |

## Screenshot

![My Kad Café menu page](screenshot.png)

## What I learned today

<% %> run without showing anything, <%= %> print safe text and escape HTML character, <%- %> print raw HTML(only for include). 
Partials is used to write shared parts like head, header and footer so they stay the same on every page and easy to update in 1 place.

## AI-use statement

Yes, I use AI to explain the error message and the cause of the error.
