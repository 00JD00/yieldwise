---
title: Yieldwise Privacy Policy
permalink: /privacy.html
---

# Yieldwise — Privacy Policy

_Last updated: December 2, 2026_

Yieldwise ("the app") is made by Jeremy Gower. This policy explains what happens to your information
when you use the app. The short version: **your portfolio stays on your device, there's no account, and we don't
collect, sell or share personal data.**

## Your portfolio stays on your device

Everything you enter (portfolios, holdings, purchases, notes, dividend records, prices you type in, and your
settings) is stored only on your iPhone or iPad. It isn't uploaded to us or to anyone else. There's no account and
no sign-in. If you delete the app, or use **Settings › Data › Delete all data**, that information is gone. If you
added your own FMP key, choose **Delete All Data and My API Key** to remove the key from the Keychain as well (iOS
can keep Keychain items after an app is deleted, so remove the key in the app first if you want it gone).

The app doesn't use iCloud sync, analytics, crash-reporting services or advertising trackers.

## Live prices and dividends

To show current prices and dividend history, the app asks for public market data about the **ticker symbols** in
your portfolio (for example "SCHD"). It does this in one of two ways:

- **Our data server (default).** The app sends the ticker symbol to our server, which runs on Cloudflare. Our server
  fetches the data from Financial Modeling Prep (FMP), a market data provider, and sends it back. Our server
  receives only the symbol and the technical information any internet request carries, such as your IP address.
  It uses the IP address only to limit how many requests one device can make: a per-minute count kept in memory
  for about a minute, and a daily count stored under a one-way scrambled (hashed) form of the address that can't be
  turned back into it, changes every day and is deleted at the end of each day (UTC). Cloudflare may keep short-lived operational logs of requests (time,
  address requested, IP address) for security and troubleshooting, as described in Cloudflare's privacy policy.
  We don't use these to identify you, and we don't combine them with anything else. FMP receives the symbol from
  our server, not from your device, and doesn't receive your IP address.
- **Your own FMP key (optional).** If you add your own Financial Modeling Prep API key in Settings, the app sends
  the ticker symbol and your key directly to FMP, and FMP's privacy policy applies. Your key is stored in the
  device's Keychain and isn't sent to us.

The app never sends your number of shares, cost basis, portfolio value, notes or any other portfolio details.

## Purchases

Premium subscriptions are sold and processed by Apple through the App Store. We don't receive your payment details,
name or Apple ID. The app only checks with Apple whether your subscription is active. Manage or cancel your
subscription in your device's Settings under your Apple ID › Subscriptions.

## Ads

The free version currently shows a placeholder banner promoting Premium. It's part of the app itself and collects
no data. If we add an advertising network in the future, we'll update this policy and ask for any permission the
law or Apple requires (such as App Tracking Transparency) before any tracking happens.

## Children

The app isn't directed at children under 13 and doesn't knowingly collect information from anyone.

## Your choices

- Delete all your data in **Settings › Data › Delete all data**, or by deleting the app.
- Use your own FMP key (Settings › Market data) if you prefer the app not to contact our server.
- Turn off network access for the app in iOS Settings; it then works with saved data only.

Because we don't hold personal data about you, there's nothing for us to access, correct or delete on our side. If
you have questions, contact us below.

## Not financial advice

The app shows information and estimates for your own records. Projections are estimates, not guarantees, and
nothing in the app is financial advice.

## Changes

If this policy changes, we'll update the date above and, for significant changes, mention it in the app's release
notes.

## Contact

[jeremy.d.gower@gmail.com](mailto:jeremy.d.gower@gmail.com)
