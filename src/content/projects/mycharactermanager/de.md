---
title: "MyCharacterManager"
summary: "Selbst gehostetes Live-Dashboard für D&D-5e-Charaktere, gebaut fürs Handy am Spieltisch."
role: "Einzelprojekt"
context: "Eigenes Projekt"
---

**Das Problem:** MyCharacterManager entstand aus der Idee, eine Website für ein Hobby zu bauen: Dungeons & Dragons, das ich mit Freunden spiele. Mit Stift und Papier ist es manchmal schwer, alles im Blick zu behalten, zum Beispiel wie viele Lebenspunkte man hat, welche Zauberplätze noch offen sind oder, im Kampf, ob man seine Bonusaktion noch hat und was man jetzt noch nutzen könnte. Das wollte ich beheben und hatte dabei Baldur's Gate 3 im Kopf, das Spiel, das Game of the Year wurde und mir mit seiner Leiste unten einen guten Überblick verschafft hat. Es gibt andere Plattformen, auch die offizielle von den Machern von D&D, Wizards of the Coast, nämlich D&D Beyond, aber ich wollte mich davon abwenden und eine persönlichere Version bauen, die genau auf mich zugeschnitten ist.

Ein Dashboard für meine eigenen Dungeons-&-Dragons-5e-Charaktere, gedacht fürs Handy am Spieltisch und nicht als Regelwerk-Datenbank. Trefferpunkte ändern oder einen Zauberplatz verbrauchen ist je ein Tipper, und Handy und Laptop zeigen denselben Stand, ohne neu zu laden.

Ein Kampfmodus bleibt während einer Begegnung offen: oben Aktion, Bonusaktion und Reaktion, per Tipp verbraucht und mit „Zug beenden“ zurückgesetzt, darunter die Lieblingszauber als Knöpfe und ein Kampflog, das sich aus Schaden, Heilung, gewirkten Zaubern und Zuständen selbst schreibt.

Charaktere lassen sich aus einem ausfüllbaren PDF-Charakterbogen importieren (der offizielle D&D-Bogen oder ein erweitertes Format). Der Import zeigt alles Gefundene an, bevor etwas gespeichert wird. Nach einem Levelaufstieg kann derselbe Charakter aktualisiert werden, wobei der Spielstand wie aktuelle Trefferpunkte und verbrauchte Zauberplätze erhalten bleibt. Die Oberfläche lässt sich pro Gerät auf Deutsch, Deutsch mit englischen Regelbegriffen oder Englisch stellen; SRD-Inhalte wie Zauber- und Klassennamen bleiben englisch. Alles liegt in einer SQLite-Datei, und die App lässt sich zum Homescreen des Handys hinzufügen.

**Mein Anteil:** Die App habe ich mir selbst angeschaut und grob getestet, auch mit mehreren Geräten gleichzeitig. Was mir aufgefallen ist, habe ich angepasst. Die Seite ist noch nicht vollständig aufgebaut, aber der Versuch hat mir gezeigt, wie wichtig es ist, vorab genaue Vorgaben und Vorstellungen zu machen, um ein gutes Ergebnis zu erzielen.
