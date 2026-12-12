---
layout: privacy
lang: en
title: Media Companion Privacy Policy
permalink: /privacy.en.html
---

# Media Companion Privacy Policy

Effective December 12, 2026

This policy applies to Media Companion. The services your device contacts and the information it shares depend on the features available in your version and the services you choose to use.

## Search, media libraries, and playback

- **TMDB and film information**: When you search, browse, or sync movie and TV information, the app sends the necessary details to your configured TMDB endpoint. These may include search terms, title or person IDs, language, region, and authentication information. Your device requests posters and cast photos from the corresponding image service. If you open an external link, such as IMDb, your device contacts that website.
- **Media libraries**: When you connect to a media server such as Emby, Jellyfin, or Fygo TV, the app uses the server address and credentials you provide to read your library, media versions, audio tracks, subtitles, and viewing status. The server may receive a device ID and app version to identify sessions.
- **Playback and progress sync**: The app passes the playback URL and other information needed to start playback to the external player you choose. It syncs playback progress and watched status to the corresponding media server according to your settings. Playback URLs may contain access credentials. Please keep them private.
- **MoviePilot**: When you manage subscriptions, the app sends the title ID and the information needed for the requested action to your configured MoviePilot server. It also reads subscription status and history from that server.
- **Demo mode**: You can browse the sample library and try simulated subscriptions using examples included with the app, without entering credentials for a personal media server.

## Device storage and iCloud

Media Companion stores connection settings, preferences, and cached media information on your device.

If you enable iCloud sync, the app saves information such as your preferences, lists, and service connection details in encrypted fields in your Apple Account’s private CloudKit database. This may include server addresses, access tokens, and API keys.

Turning off sync in Settings keeps the cloud copy. Choosing Delete iCloud Data turns off sync and removes the cloud copy without affecting local settings or records on your media servers.

## Purchases and online services

Apple handles purchases and restores for Media Companion Pro. The app uses StoreKit to verify your purchase and unlock Pro features. Apple does not provide the developer with your payment card number.

The app reads preset lists from Apple’s public CloudKit database.

The servers, image services, and websites your device contacts may receive your IP address and other information needed to process a request. Each service operator determines how long it keeps its request logs.

## Managing and deleting information

You can manage service connections and clear cached data in the app. You can manage viewing history on your media server and title subscriptions in MoviePilot. If you manually export a backup, you can delete the file from the location where you saved it. To invalidate an access token, revoke it with the service that issued it.

## User support {#support}

For help with Media Companion, privacy questions, or a request to delete information you sent to support, [email Media Companion support](mailto:finly@outlook.com).

If you email support, the developer receives your email address and the information you choose to send and uses them to respond to your request. The app automatically redacts sensitive information from the diagnostic report on your device. We recommend reviewing the report before sending. You can also remove it. Please leave out passwords, API keys, and playback URLs containing access tokens.
