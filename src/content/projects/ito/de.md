---
title: "ito"
summary: "Inoffizielle Android-Version des Kartenspiels ito: Die Host-App startet einen lokalen Server, Spieler treten per QR-Code am Handy bei."
role: "Einzelprojekt"
context: "Eigenes Projekt"
---

**Das Problem:** ito ist ein Kartenspiel, das ich vielen Freunden gezeigt und mit ihnen gespielt habe, und jedem hat es gefallen. Als ich es einmal nicht dabeihatte und wir spielen wollten, dachte ich, es wäre toll, daraus ein Spiel zu machen, bei dem jeder mitspielen kann. Ich baute zuerst eine Android-App für mein Handy. Aber nicht jeder hat ein Android-Handy, und nicht jeder lädt sich für eine Runde ein Spiel herunter. Es brauchte also einen Weg, auf dem alle ohne Installation mitspielen können. Das ist ein Server: Die Host-App startet ihn, die anderen treten im Browser ihres Handys bei.

**Mein Anteil:** Das Design hatte ich im Kopf und habe es zuerst in Figma als Wireframe entworfen. Diese Wireframes habe ich einem KI-Agenten gegeben, der anhand meiner Vorstellungen die App und den Spielablauf gebaut hat. Das Ergebnis habe ich selbst getestet: KI-Bots übernahmen die anderen Plätze, während ich als Spieler selbst mitgespielt habe, und ich habe es mit mehreren Geräten gleichzeitig ausprobiert. Was mir aufgefallen ist, habe ich angepasst.

Dieses Projekt ist eine inoffizielle digitale Umsetzung des Kartenspiels ito, um zusammen in einem Raum zu spielen. Der Host startet die Android-App, die einen kleinen lokalen Webserver betreibt. Alle anderen scannen einen QR-Code und treten im Browser ihres eigenen Handys mit Namen und Avatar bei, für zwei bis acht Spieler.

Die App führt die Gruppe durch die Runde: Lobby, Abstimmung über eines von drei vorgeschlagenen Themen, wobei ein Roulette das endgültige Thema auslost, eine Hinweisphase, in der jeder Spieler eine geheime Zahl auf einer Karte sieht und dazu einen Hinweis gibt, das Vorstellen, das Sortieren der Karten per Ziehen und das Aufdecken, bei dem die Karten nacheinander umgedreht werden. Am Ende zeigt die App, ob die Reihenfolge gestimmt hat, und markiert die Karten, die falsch liegen.

Der Host stellt das ganze Spiel auf Deutsch oder Englisch um: Host-App, Themenpool und alle Browser folgen der Wahl. Je Sprache gibt es 120 Themen in 12 Kategorien. Wer die Seite neu lädt, bleibt im Spiel, und der Bildschirm des Hosts bleibt an, solange der Server läuft.
