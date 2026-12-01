# DingGo! data

`events.json` feeds the **What's happening** page and the **Things to do** cards in the DingGo! app.
It is refreshed automatically every 2 days (Singapore midnight) from public event listings: facts only
(name, place, dates, time, price, link), short descriptions written fresh, and a link to each source.
To remove an event, delete it from `events.json` and commit.

This repo needs to be **public** so the app can read the file without a key. It contains no secrets.
