---
title: Shotbox — Privacy Policy
description: Shotbox iOS app
layout: default
---

# Shotbox — Privacy Policy

_Last updated: 2026-05-18_

This document describes how the Shotbox iPhone app handles your data. It is the in-app text rendered by Settings → Privacy Policy, kept in sync with `Shotbox/Features/Settings/PolicyView.swift`.

## What Shotbox does with your data

Shotbox reads the photos you give it access to through the system Photos picker, filters to screenshots inside the app, and runs Apple's on-device Vision OCR to extract text from each one. The resulting text, the screenshot's Photos identifier, and a small thumbnail are stored locally on your iPhone.

## What we don't do

Shotbox never uploads your screenshots, OCR text, thumbnails, or any identifiers to any server. The app contains:

- No analytics SDK
- No advertising SDK
- No third-party tracker
- No network calls of any kind beyond Apple's StoreKit for handling your subscription

## Subscriptions

Subscription state is managed by Apple's App Store. Shotbox only sees a verified entitlement (Pro / Free) — never your payment details.

## Notifications

Local notifications you schedule on a saved card are scheduled directly with iOS. They never leave your device.

## Your control

- **Settings → Delete all app data** wipes every record Shotbox keeps on your device (saved cards, reminders, OCR records, counters, thumbnails, preferences).
- **Settings → Export saved cards (JSON)** exports every saved card to a JSON file for your records.
- **Cancel subscription** in Settings → [your Apple ID] → Subscriptions on your iPhone.

## Contact

Questions about your data? Email **support@shotbox.app** or use Settings → Contact support inside the app.
