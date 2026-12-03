---
title: "VCT Dashboard"
summary: "Web dashboard for the Valorant Champions Tour with matches, results, teams, events and saved favourite teams."
role: "Solo project"
context: "University project, Fullstack Development course"
---

**The problem:** The course was about building a web app, and I wanted to realise an idea of my own instead of the usual exercises such as a weather app or something around a similar API. So I looked for an API that suited the project exactly and built a personalised Valorant esports tracker.

**Technical decisions:** Next.js and Prisma were the requirements for the project, introduced and explained in the lectures. For the data I chose vlrggapi, which fitted the idea.

VCT Dashboard collects what happens in the Valorant Champions Tour in one place: upcoming matches and latest results, tournaments by region, team pages with a region filter, a search and a list of favourite teams.

**How it fits together:** a local Python service, the open-source scraper vlrggapi, reads the data from vlr.gg. The web app is built with Next.js and TypeScript and fetches that data through its own API routes, with TanStack Query on the client. Accounts and favourite teams are stored in SQLite through Prisma.

**My part:** The idea was my own. I looked at the app myself and tested it roughly. When something stood out, I adjusted it.
