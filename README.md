# Tayseer - Mobile Banking

A simple, friendly mobile banking app for young Egyptians.

Full-stack concept application: a **React 18** single-page client, a **PHP 8 REST API**
(framework-free, PDO with prepared statements) and a **MySQL** database.

## Features

- Account overview with real-time balances across multiple accounts
- IBAN-to-IBAN transfers inside a locked database transaction (no overdraft race)
- Transaction history with account, category and limit filters
- 30-day spending insights aggregated by category

## Interface

The client ships a hand-written motion layer - CSS keyframes plus a few small React
helpers, no animation library: staged entrances with per-card stagger, hover lift and
cover zoom, numbers that count up, charts that draw themselves, an animated seat map and
boarding pass, confetti only on real success states, and shimmering skeletons while a
request is in flight. All of it switches off under `prefers-reduced-motion: reduce`.

## Tech stack

| Layer | Tech |
| --- | --- |
| Front end | React 18, Vite, React Router |
| Back end | PHP 8.1+, PDO (native prepared statements), PHP sessions |
| Database | MySQL 8 (InnoDB, foreign keys, transactions) |

## Screenshots

| Screen | Desktop | Mobile |
| --- | --- | --- |
| Dashboard with balances and recent activity | ![dashboard](screenshots/dashboard.png) | ![dashboard mobile](screenshots/dashboard-mobile.png) |
| IBAN transfer form | ![transfer](screenshots/transfer.png) | ![transfer mobile](screenshots/transfer-mobile.png) |
| Spending insights by category | ![insights](screenshots/insights.png) | ![insights mobile](screenshots/insights-mobile.png) |

## Source code

The full source code for this project - the React client, the PHP REST API, and the
database schema with seed data - is kept in a **private repository**.

It is available on request: reach out through my
[GitHub profile](https://github.com/ahmed-ghalwash) and I will be happy to share it.
