# CRM Tracker

A lightweight, multi-store customer relationship tracker for retail, built on
Google Apps Script and Google Sheets. Store teams log every customer lead live
from their phone; Head Office sees performance update in real time — no shared
file, no overwriting.

## The Problem
Customer relationships were fragmented — held in staff memory, scattered across
WhatsApp, and logged in a shared spreadsheet that failed under multiple users.
Analysis of 30,854 legacy records revealed ~45% duplicate entries and 31.5%
invalid phone numbers, leaving no single, reliable source of truth.

## What It Does
- **Live lead capture** across 6 channels: walk-in, call, WhatsApp, home visit,
  Instagram, and website enquiry.
- **Phone-based customer identity** — one permanent ID per customer across every
  store and channel; auto-detects new vs repeat.
- **Self-building summaries** — a daily log and a live dashboard (by store, by
  activity, new vs repeat, revenue) that update the moment a store saves.
- **Role-based access** — each store signs in with its own PIN and sees only its
  own data; Head Office sees everything.
- **Data validation at entry** — digit-only phone, Indian pincode check,
  mandatory follow-up dates so no lead goes cold.

## Architecture
- **Frontend:** HTML/CSS/JS served by Apps Script (`Index.html`)
- **Backend & auth:** Google Apps Script (`Code.gs`) — PINs verified server-side
- **Database:** Google Sheets (Lead Log, Daily Log, Dashboard, Setup)

## Setup
1. Create a Google Sheet → Extensions → Apps Script.
2. Add `Code.gs` and an HTML file named `Index`; paste the code in.
3. Deploy → New deployment → Web app → Execute as *Me*, Access *Anyone*.
4. Open the web-app URL once; the Sheet tabs auto-create.
5. In the **Setup** tab, set your real stores, staff, and PINs.

## Tech
Google Apps Script · JavaScript · Google Sheets automation · HTML/CSS
