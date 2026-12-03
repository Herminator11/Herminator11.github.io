---
title: "Der Dümmste fliegt"
summary: "Host interface and phone voting for the quiz game “Der Dümmste fliegt”, with lives, avatars and a game screen for the TV."
role: "Solo project"
context: "Personal project"
---

**The problem:** The format is a well-known quiz that became popular through YouTubers and Twitch streamers. Back then I wrote down the questions from those videos and streams and played them many times with friends, who all liked it. But we had none of the nice animations or quality-of-life features that streamers have when they play it online. I wanted to bring all of that in and build a game show that can be played in person but also online on Discord, with lives on display, the questions that were asked, and who answered correctly or wrongly, all laid out clearly. That led to the idea of a website that, like my other projects, anyone can join with a smartphone or laptop.

A web app for hosting the quiz game “Der Dümmste fliegt” with friends. The host runs the game on a laptop: timer, the current question with its answer, lives per player and an order that goes around the table. A separate game screen for a TV or screen share shows players, lives and results, and keeps answers hidden until the round is over.

Players can vote from their own phones: the host opens a room, players join with a four-digit code or a link, and everyone votes secretly for the weakest answer. Ties lead to a runoff. Each player gets an avatar that can be built from a set of styles or drawn by hand. The server is a small Node program without any packages, and it comes with 499 starting questions.

**My part:** I tested the game myself: AI bots took over the other seats while I played as a real player, and I also tried it with several devices at once. When something stood out, I adjusted it.
