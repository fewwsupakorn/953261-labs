# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | Mr.Supakorn Buthsak |
| **Nickname** | Phil |
| **Student ID** | 692115042 |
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
| `/menu` | `menu.ejs` | `title`, `items` (all 9 items) |
| `/menu?category=drink` | `menu.ejs` | `title`, `items` (only that category) |
| `/menu/F01` | `item.ejs` | `title`, `item` · unknown id: status 404, `404.ejs` with `title` |
| `/about` | `about.ejs` | `title`, `shop` |
| any other address | `404.ejs` | `title`, with status 404 |

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between `<% %>`, `<%= %>` and `<%- %>`? Why do we use partials?_
`<% %>` runs code like a loop or an `if` and shows nothing. 
`<%= %>` shows a value safely, because it escapes HTML. 
`<%- %>` does not escape HTML, so I use it only to include partials.
We use partials because the head, header and footer are the same on every page. When I added the About link, I changed only `header.ejs` and the link was on every page.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
I used AI to help me write and explain my code errors. I fix it and ran npm wamrup amd npm test and npm start to check it.
