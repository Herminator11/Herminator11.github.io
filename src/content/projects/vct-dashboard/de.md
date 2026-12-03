---
title: "VCT Dashboard"
summary: "Web-Dashboard zur Valorant Champions Tour mit Matches, Ergebnissen, Teams, Events und gespeicherten Lieblingsteams."
role: "Einzelprojekt"
context: "Hochschulprojekt, Kurs Fullstack-Entwicklung"
---

**Das Problem:** Im Kurs ging es darum, eine Web-App zu bauen, und ich wollte eine eigene Idee umsetzen statt der üblichen Aufgaben wie eine Wetter-App oder etwas mit einer ähnlichen API. Also habe ich eine API gesucht, die genau für dieses Projekt geeignet ist, und einen personalisierten Valorant-Esport-Tracker gebaut.

**Technische Entscheidungen:** Next.js und Prisma waren die Vorgaben für das Projekt, die uns in den Vorlesungen nähergebracht und erklärt wurden. Für die Daten habe ich vlrggapi gewählt, weil sie zur Idee passte.

VCT Dashboard bündelt, was in der Valorant Champions Tour passiert: kommende Matches und letzte Ergebnisse, Turniere nach Region, Teamseiten mit Regionenfilter, eine Suche und eine Liste der Lieblingsteams.

**Zusammenspiel:** Ein lokaler Python-Dienst, der Open-Source-Scraper vlrggapi, liest die Daten von vlr.gg. Die Web-App ist mit Next.js und TypeScript gebaut und holt die Daten über eigene API-Routen, im Browser mit TanStack Query. Konten und Lieblingsteams werden über Prisma in SQLite gespeichert.

**Mein Anteil:** Die Idee stammt von mir. Die App habe ich mir selbst angeschaut und grob getestet. Was mir aufgefallen ist, habe ich angepasst.
