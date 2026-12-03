---
title: "CinemaSub"
summary: "Android-App, die im Kino Untertitel auf dem Handy anzeigt, mit Start-Timer, Bibliothek und Untertitelsuche."
role: "Einzelprojekt"
context: "Eigenes Projekt"
---

**Das Problem:** In Korea wollte ich in ein Open-Air-Kino. Der Film war japanisch, im Original mit koreanischen Untertiteln, und damit für mich sehr schwer zu verstehen. Ich wollte trotzdem unbedingt hin und fragte mich, ob ich die Untertitel herunterladen und mir mit ein wenig HTML-Code während des Films auf dem Handy abspielen könnte. Das hat grundsätzlich gut funktioniert: Ich saß im Open-Air-Kino, schaute den Film und las die Untertitel auf dem Handy mit. Danach dachte ich, dass sich das als App zu einem besseren Erlebnis machen lässt, in der man Untertitel für mehrere Filme speichern kann und die so für mehr Menschen zugänglich wird.

CinemaSub ist diese App: Untertiteldatei aufs Handy laden, beim Filmstart eine Uhr starten, und die Untertitel laufen mit. Das Display lässt sich abdunkeln und sperren, damit es die Leute neben dir nicht stört. Der erste Prototyp war eine einzelne HTML-Seite, danach folgte eine frühe Android-Version namens Subtitle App.

Spätere Versionen wuchsen zu einer vollständigen Bibliothek: Suche, Sortierung und Filter, Serien als aufklappbare Karten, Untertitelsuche über SubDL mit TMDB-Postern und Folgentiteln, ein schwebendes Untertitelfenster mit „Film beginnt in“-Timer, Fortsetzen nach dem Beenden der App, einstellbares Untertitel-Aussehen sowie Sicherung und Wiederherstellung. Findet die App den Titel bei TMDB, zeigt die Kino-Ansicht den richtigen Filmtitel statt des Dateinamens. Im Oktober 2026 kam ein Videoplayer für lokale Dateien dazu, der auf Next Player aufbaut.

**Technische Entscheidungen:** Kotlin habe ich gewählt, weil ich eine Android-App programmieren wollte, es dafür die gängigste Sprache ist und ich in einem Android-Kurs bereits eine App damit gebaut hatte (MyWatchlist). TMDB liefert die Filmposter; ich habe es genutzt, weil es schon in MyWatchlist im Einsatz war und ich einen Key hatte. Über SubDL holt die App Untertitel direkt, sodass man sie nicht erst im Internet suchen muss.

**Mein Anteil:** Die App habe ich mir selbst angeschaut und grob getestet. Was mir aufgefallen ist, habe ich angepasst.
