---
title: Privacy policy of you-mast
description: What the you-mast browser extension stores and sends
lang: en
---

[Español](es.html)

# Privacy policy of you-mast

Applies to version 0.2.7.

you-mast is a browser extension that replaces YouTube's recommendations with a limited batch for each day. This page says what it stores, what it sends and to whom.

The option of a YouTube Data API key, which some rows below mention, is **not in the version of the Chrome Web Store**: it exists only in copies installed from the project's repository.

**In short:** what you watch and what you search stays in your browser. The project has no server and receives nothing. There are no accounts, no advertising and no usage statistics.

## What is stored in your browser

| Data | What for |
|---|---|
| Topics, languages, rules and settings | to choose your videos |
| What was shown, what you opened, for how long, and your answers and actions (like, dislike, "Not interested", "Watch later", the extension's buttons) | to avoid repeats and learn which searches work for you |
| **The text you type in YouTube's search box, linked to the videos you open from it** | to offer you, as a question, a search that you repeat |
| Minutes of videos and Shorts per day, and the daily limit you set | the counter and the limit |
| Videos found by the searches: title, channel, duration, views, description | the pool the daily batch comes from |
| Channels: name, picture address, subscribers, description, and which ones you are subscribed to if you allowed it | to suggest channels and know their topic |
| Your YouTube Data API key, only if you enter one | to make requests with it |

This log is a detailed picture of what you watch. Anyone who can use your browser profile can read it.

The extension does not read or store cookies, and does not store your YouTube account name or e-mail address, your IP address, or complete pages from YouTube.

## Your YouTube session

The searches and the reading of channel pages are made **without your session**: YouTube does not receive your account with them.

**There is one exception: the list of channels you are subscribed to.**

- It is read only when you press the button, on the first-run page or in the options.
- It uses the session of YouTube that is open in the browser, so YouTube can see that the request comes from your account.
- Only this is kept of each channel: id, name, handle, picture address, number of subscribers and short description.
- Only the first page of the list is read. It holds a few hundred channels; a longer list is read in part.
- The browser sends your session with that request, as it does when you open the page. The extension does not see your password or your cookies.
- **The list does not leave your browser.**

The extension never reads your YouTube watch history, likes, playlists or account details.

## What leaves your browser

| Sent to | What | When |
|---|---|---|
| `www.youtube.com` | the text of the searches for your topics; requests for channel pages and video details | every day, at most 150 requests by default |
| `suggestqueries.google.com` | the names of your topics, or what you ask for ideas about | every day, and when you ask for suggestions |
| `i.ytimg.com`, `yt3.ggpht.com`, `yt3.googleusercontent.com` | requests for thumbnails and channel pictures | when the extension's pages show them |
| `www.googleapis.com` | ids of videos and channels, and your key | only if you entered a key and turned the API on |

If you accept a suggestion based on something you searched, that text becomes one of the extension's searches and is sent to YouTube like the others.

As with any web request, those services see your IP address. They are run by Google, under [Google's privacy policy](https://policies.google.com/privacy).

Nothing is sent to the authors of the extension or to anyone else, and nothing is sold or shared.

## How the data is used

Data handled by you-mast is used only to build and improve your daily batch and to count your time. It is not sold, not transferred to anyone for other purposes, not used for advertising or credit decisions, and no person reads it.

The use of information received from Google APIs will adhere to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements.

## How long it is kept

- The complete results of the searches are deleted after 90 days.
- Videos that are no longer of use are reduced to their id after about six months.
- The log of what you watched is compressed month by month and is **not** deleted by itself.
- Data that comes from the YouTube Data API is not deleted by age.

## How to delete it or take it with you

- **Delete everything:** remove the extension from the browser. One thing stays outside it: the copy of the last batch (titles and channels of that day) that youtube.com needs in order to show it. It is in the site data of youtube.com and goes away when you clear the site data of YouTube, which also signs you out. Files that you exported are yours to delete.
- **Take it with you:** options page → **Advanced options** → **Data** → **Export**. The file contains what you searched and watched, so keep it somewhere private. It does not contain the API key.
- **Delete the API key:** options page → **Advanced options** → **YouTube API** → **Delete key**. The permission to contact `www.googleapis.com` is removed with it.

## Permissions

| Permission | What for |
|---|---|
| `www.youtube.com` | change the recommendations on YouTube, make the searches, and read your subscriptions if you ask |
| `suggestqueries.google.com` | search suggestions for your topics |
| `www.googleapis.com` (optional) | the YouTube Data API, only with your key |
| `storage`, `unlimitedStorage` | keep the data described above in the browser |
| `alarms` | start the new day at 04:00 and resume an interrupted search |
| `offscreen` | run the language model, which is included in the extension |
| `declarativeNetRequestWithHostAccess` | remove the `Origin` header from the extension's own requests to YouTube. The requests of your tabs are not touched |

The extension does not download code: all of it is in the package.

## Contact

Questions about privacy: [mmgjeko@gmail.com](mailto:mmgjeko@gmail.com)

## Changes

If a new version stores or sends something different, this page will say so, with the version it applies to.
