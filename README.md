# Smart Library — Web Dashboard (main export)

An exported copy of the **Smart Library web dashboard** (PHP/HTML/CSS), including the server-side endpoints that the hardware posts to. Contents live under `SmartLibrary-main/`.

---

## What it does

Same student-facing library dashboard as `smartlibrary`, bundled with the server scripts (`server_1.php`, `server_2.php`, `server_3.php`, `updatebooks.php`) that receive book-status updates from the ESP8266 and update the catalogue.

## Tech stack

| | |
|---|---|
| Frontend | HTML + CSS |
| Backend | PHP (login + `server_*.php`, `updatebooks.php`) |

## Project structure

```
SmartLibrary-main/
  index.html / Login.css / login.php   Login entry point
  server_1.php · server_2.php · server_3.php · updatebooks.php
  Derrick/ · Kheri/ · Linah/           Per-area dashboards
  Images/                              Shared assets
```

## Related repos

- `smartlibrary` — the working web dashboard copy
- `smart_library` / `smart_library_connection` — hardware + Wi-Fi bridge

## Getting started

1. Serve `SmartLibrary-main/` with PHP.
2. Configure the database connection in the `*.php` files and open the login page.

---

© MwarandusLab. All rights reserved.
