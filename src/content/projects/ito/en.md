---
title: "ito"
summary: "Unofficial Android version of the card game ito: the host app runs a local server, players join by QR code from their phones."
role: "Solo project"
context: "Personal project"
---

**The problem:** ito is a card game I showed to many friends and everyone liked it. One day we wanted to play and I did not have the game with me. I thought it would be great to turn it into something everyone can join. I built an Android app for my own phone first, but not everyone has an Android phone, and not everyone would download a game just to play one round. So I needed a way for everyone to take part without installing anything. The answer is a server: the host app runs it, and the others join in their phone's browser.

**My part:** I had the design in my head and first wireframed it in Figma. I then gave the wireframes to an AI agent, which built the app and the game flow from my ideas. I tested the result myself: AI bots took over the other seats while I played as a real player, and I also tried it with several devices at once. When something stood out, I adjusted it.

This project is an unofficial digital version of the card game ito, for playing together in one room. The host runs the Android app, which starts a small local web server. Everyone else scans a QR code and joins in the browser on their own phone with a name and an avatar, for two to eight players.

The app guides the group through the round: lobby, a vote on one of three suggested topics with the final topic drawn by a roulette, a hint phase in which each player sees a secret number on a card and gives a clue for it, a presentation, putting the cards in order by dragging, and a reveal in which the cards flip over one by one. At the end the app shows whether the order held and marks the cards that are out of place.

The host switches the whole game between German and English: the host app, the topic pool and every browser client follow the choice. Each language has 120 topics in 12 categories. Players who reload the page stay in the game, and the host's screen stays on while the server runs.
