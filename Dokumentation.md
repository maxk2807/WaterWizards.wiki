# Anforderungen
* Map wird zufällig generiert (Steine als Blocker für Platz)
* Schiffe können versenkt werden mit magischen Fähigkeiten
* Fähigkeiten über Karten 
  * Beispiel-Einteilung: Utility, Damage, Environment
* Realtime Multiplayer 
* Zeitbegrenztes Spiel in einem 1v1
* Instant/Overtime Karteneinteilung

# Techstack
* C#
  * [Raylib](https://www.raylib.com/) für die grafische Oberfläche
  * [LiteNetLib](https://revenantx.github.io/LiteNetLib/index.html) für die Multiplayer Connection
  * [Nuke](https://nuke.build/) für die CI Pipeline
  * [XUnit](https://xunit.net/), das Testing Environment
* [CodeQL](https://codeql.github.com/) für statische Code Analyse

## Raylib

## CI Pipeline mit [Nuke](https://nuke.build/)
* Wird automatisch mit jedem Push getriggert auf jedem Branch, bei jedem Pull Request und bei jedem Merge 
  * Führt am Ende eine Code Analyse durch mit CodeQL, dabei wird die Sicherheit des Codes geprüft und "Boilerplate Code" erkannt und dementsprechend angekreidet was bei einem Pull Request beachtet werden sollte und **nicht approved werden darf**
