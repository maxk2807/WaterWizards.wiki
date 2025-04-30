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
* Wird verwendet, um die grafische Oberfläche des Spiels zu erstellen.
* Unterstützt einfache und intuitive API-Aufrufe zur Erstellung von 2D- und 3D-Grafiken.
* Die Integration erlaubt die Darstellung der Map, der Schiffe und Spezialeffekte für Fähigkeiten.
* Vorteile:
  * Plattformübergreifend.
  * Schnelle Setup-Option für prototypische Spiele.

## CI Pipeline mit Nuke
* **Verwendung:** Nuke wird für die Erstellung und Ausführung der CI-Pipeline verwendet.
* **Trigger:** Die Pipeline wird automatisch bei folgenden Ereignissen ausgelöst:
  - Jeder Push auf allen Branches.
  - Jeder Pull Request.
  - Jeder Merge auf einen Branch.

## XUnit
* Wird verwendet, um die grafische Oberfläche des Spiels zu erstellen.
* Unterstützt einfache und intuitive API-Aufrufe zur Erstellung von 2D- und 3D-Grafiken.
* Die Integration erlaubt die Darstellung der Map, der Schiffe und Spezialeffekte für Fähigkeiten.
* Vorteile:
  * Plattformübergreifend.
  * Schnelle Setup-Option für prototypische Spiele.

## CodeQL
* Wird für die statische Codeanalyse verwendet.
* Die Integration erfolgt in der CI-Pipeline und wird mit jedem Push, Pull Request und Merge ausgeführt.
* Identifiziert Sicherheitsprobleme, ineffizienten Code und Boilerplate-Code.
* Vorteile:
  * Ermöglicht Sicherheits- und Qualitätskontrollen im Entwicklungsprozess.
  * Stellt sicher, dass fehlerhafte Pull Requests nicht genehmigt werden.
