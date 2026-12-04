# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Mr.Supakorn Buthsak |
| **Nickname** | Phil |
| **Student ID** | 692115042 |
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

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

fetch needs await twice because the first one waits for the server’s response, while the second waits for the response body to be read and converted from JSON into usable data. While my page waits, it shows “Loading menu…”, and if loading fails, it shows a clear error message so the user knows what happened.

## AI-use statement

I used AI to help write and explain my code errors. I fix it and ran npm test and npm start to check it.
