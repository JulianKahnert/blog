---
date: 2026-12-01 00:00
title: Privacy
description: CodeReview
---

This privacy policy covers the CodeReview app for macOS. The website you are reading it on is covered by the [privacy policy of juliankahnert.de](/privacy/).

## Who is responsible

Julian Kahnert, Postfach 53 29, 26043 Oldenburg, Germany. All contact details are in the [imprint](/imprint/).

## Your code stays with you

CodeReview has no account, no tracking, no analytics, no advertising and no crash reporting of its own. It sends nothing to me on its own.

When you review a working tree, CodeReview reads the repository on your Mac and makes no network connection. Your marks, your recent reviews and the app's settings are stored on your Mac. If you turn on the optional local MCP server, it listens only on 127.0.0.1, which no other computer can reach.

## Pull requests

To review a pull request, CodeReview talks to GitHub's API at api.github.com, with the access token you give it, and only with it. The token is stored in your Mac's keychain. If you take it from the GitHub CLI, the app asks `gh` for it once and stores a copy in the keychain.

Through this connection the app loads the pull requests you open or that are waiting for you, with their files, diffs and comments, and sends the comments and reviews you post. GitHub sees your IP address and the token, and handles both under GitHub's privacy statement. Nothing of this passes through me.

## Support mails

When you click the support address in Settings, or the offer to ask for a file type CodeReview does not color yet, the app opens an email to support@kahnert.me in your mail app. It fills in only the subject, which can name the file extension. Nothing is sent until you send that email yourself.

I use your email only to answer your request and to improve the app, and delete it when it is no longer needed for that. The legal basis is Art. 6 (1) (b) GDPR, and Art. 6 (1) (f) GDPR for improving the app.

**Older versions.** Version 1.0.0 showed a Kickstart Exchange banner on its start screen. Version 1.1.0 and later do not; update to stop this connection.

## Apple

Apple distributes the app through the App Store. If you agreed to share analytics and crash data with app developers in your Mac's settings, Apple passes anonymized crash reports and usage statistics on to me. You can change this in System Settings → Privacy & Security → Analytics & Improvements.

## Your rights

You have the right to access, rectification, erasure, restriction of processing, data portability and objection under Art. 15 to 21 GDPR, and the right to lodge a complaint with a supervisory authority, for example the State Commissioner for Data Protection of Lower Saxony. Write to the address in the [imprint](/imprint/) for anything concerning your data.
