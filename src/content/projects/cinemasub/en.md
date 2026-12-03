---
title: "CinemaSub"
summary: "Android app that shows subtitles on your phone during a cinema screening, with a start timer, library and subtitle search."
role: "Solo project"
context: "Personal project"
---

**The problem:** In Korea I wanted to go to an open-air cinema. The film was Japanese, in the original language with Korean subtitles, which I could barely follow. I still wanted to go, so I wondered whether I could download the subtitles and play them on my phone with a small piece of HTML code, in time with the film. That worked well: I sat in the open-air cinema with my phone and read along while watching. Afterwards I thought it could be a better experience as an app, where you can keep subtitles for several films and so make it accessible to more people.

CinemaSub is that app: load a subtitle file onto the phone, start a clock when the film begins, and the subtitles follow along. The display can be dimmed and locked so the screen does not disturb the people around you. The first prototype was a single HTML page, followed by an early Android version called Subtitle App.

Later versions grew into a full library: search, sorting and filters, series grouped into expandable cards, subtitle search through SubDL with TMDB posters and episode titles, a floating subtitle window with a "film starts in" timer, resuming after the app was closed, adjustable subtitle appearance, and backup and restore. When a title matches on TMDB, the cinema view shows the film's proper title instead of the file name. In October 2026 I added a video player for local files, based on Next Player.

**Technical decisions:** I chose Kotlin because I wanted to build an Android app, it is the most common language for that, and I had already built an app in an Android course with it (MyWatchlist). TMDB supplies the film posters; I used it because MyWatchlist already used it and I had a key. SubDL lets the app fetch subtitles directly, so you do not have to search for them on the internet first.

**My part:** I looked at the app myself and tested it roughly. When something stood out, I adjusted it.
