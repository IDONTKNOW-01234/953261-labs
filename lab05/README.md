# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | _Kanokporn Chanta_ |
| **Nickname** | _Bam_ |
| **Student ID** | _692115001_ |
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
| `/menu` | `menu.ejs` | `title`, `shop`, `items` |
| `/menu/:id` | `item.ejs` or `404.ejs` | `title`, `shop`, `item` (when found) |
| `/about` | `about.ejs` | `title`, `shop` |
| Any unknown address | `404.ejs` | `title`, `shop` |

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between `<% %>`, `<%= %>` and `<%- %>`? Why do we use partials?_
`<% %>` still run the code but didn't show anything on the browser. `<%= %>` shows a value on the browser, like text or variables.`<%- %>`shows raw HTML, Like partials, rich text. We use partials because it like a template that we use in many pages, we don't have to change new link in every file and eazy to fix.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
Yes, I used AI to explain some code for me.
