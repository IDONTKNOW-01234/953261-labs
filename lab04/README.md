# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Kanokporn Chanta_ |
| **Nickname** | _Bam_ |
| **Student ID** | _692115001_ |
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
| `GET /api/hello` | 200, greeting message |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, only the drinks |
| `GET /api/menu/:id` | 200, one item; 404 for an unknown id |
| `POST /api/orders` | 201, the new order; 400 for an unknown item or a bad qty |
| `GET /api/orders` | 200, all orders |
| `DELETE /api/orders/:id` | 204, no body; 404 for an unknown id |
| any other `/api` address | 404, an error message |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_

400 is Bad Request happened when send wrong address. like qty is 0. 404 is Not Found happened when send wrong data. like a broken or mistyped URL.
the orders gone after a restart because the old process terminates and its memory is completely cleared when restart.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_

Yes, I used AI to explain some code for me.