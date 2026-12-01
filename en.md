---
title: LiveReceipt - Privacy Policy
---

[Versione italiana](./)

# LiveReceipt Privacy Policy

Last updated: 1 December 2026

This policy covers the LiveReceipt Android app (`com.livereceipt.app`), distributed free of charge as a test version.
Data controller: Leandro Cannizzaro. Contact: leandro.cannizzaro@gmail.com.

## Data kept on your device

The app photographs receipts and reads amount, date, merchant, VAT number and, if requested, items and categories.
Images, extracted data, PDFs, settings and the session archive are stored on your device. Passwords, API keys and
sign-in tokens are stored encrypted. LiveReceipt has no server of its own and no user accounts.

A receipt can contain sensitive data, such as a tax identification code or pharmacy purchases.

If Android backup is enabled, the system may copy the app's data to your Google account.

## Permissions

- **Camera:** to frame and photograph receipts.
- **Network:** for cloud recognition, email, sign-in and the technical data described below.

## Data that may leave your device

### Cloud AI recognition

Basic recognition runs on the device. The receipt image is sent to an AI provider when you ask for it to be read again
with AI, when you test the configuration (with a sample image), or automatically if you chose a mode that uses AI for
uncertain receipts or always.

Selectable providers are DeepSeek, Google Gemini, Anthropic, OpenAI, xAI, Mistral, OpenRouter, or a server you specify.

The app contains no API keys: cloud recognition works only with a key you enter yourself (or with your own server).
If the selected provider has no key but you have saved a Google Gemini key, the image goes to Google Gemini. Some
providers, for example DeepSeek, may process data outside the European Economic Area.

Each provider processes data under its own privacy policy.

### Email and sharing

When you send or share a receipt, the PDF, text and addresses go to the service you choose (your mail server,
Microsoft, Google or another app) and to the recipient.

### Microsoft or Google sign-in

Credentials are entered on Microsoft's or Google's pages. The app keeps the required tokens on your device.

### Technical data collected by included components

- **Google ML Kit** (text reading): text is recognised on the device, but the component sends Google device and app
  information, performance and diagnostic data
  ([details](https://developers.google.com/ml-kit/android-data-disclosure)).
- **Microsoft ONNX Runtime** (recognition models): may send Microsoft technical usage data (telemetry).

The app contains no advertising. The developer does not sell data and does not receive usage statistics of their own;
Google Play may show the developer aggregated data about installs and crashes.

## Purpose

Data is used only to provide the features described, which you choose to use.

## Retention and deletion

Data on your device is kept until you delete it. Deleting a receipt in the app deletes its images, its PDF and its
copies in the session archive; with the last receipt of a closed session the whole session folder is deleted. At startup
the app also removes files left without a receipt (for example after deletions made with earlier versions or after
cancelled captures), if they have not changed for at least an hour.

**These may remain:** PDFs that collect several receipts, .zip files already exported, the diagnostic data of a session
that still has other receipts or never saved one, and anything you have sent or shared. Earlier test versions did not
delete the files: please update the app.

To delete everything the app keeps on the device, use Android Settings › Apps › LiveReceipt › Storage › Clear data, or
uninstall the app. Backups are managed from your Google account; for copies sent to third parties, ask them.

## Security

Connections to AI providers, Microsoft and Google are encrypted. Encryption towards a mail server depends on the
settings you choose.

## Children

The app is intended for adults.

## Your rights

You can write to leandro.cannizzaro@gmail.com to request access, rectification, erasure, restriction or to object. The developer
holds no copy of your receipts unless you send one. You may lodge a complaint with your data protection authority.

## Changes

Changes to this policy are published on this page with a new date.
