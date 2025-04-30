# CI Pipeline
  * Wenn die CI Pipeline nicht durch läuft, für den Building oder Test Prozess, dann haben wir ein anderes Problem auf dem Branch, als das der nicht gemerged ist.
  * Nachdem die CI durchgelaufen ist und das Projekt builden und testen konnte, läuft CodeQL(static code analysis) durch und prüft den Code auf "Errors" oder "Warnings" sollten sich welche im Code befinden, sollten diese resolved sein bevor der Merge approved wird.

# CodeQL
  * Der Code muss ohne **Warnings** und ohne **Errors** durch die CodeQL-Prüfung laufen.

# Docstrings
  * Am besten Funktionen bei denen nicht sofort klar ist, was diese machen auskommentieren in Docstrings(`///<summary>...`).

# Neue Branches erstellen:
   * Alle neuen Branches **müssen immer von der `dev`-Branch** aus erstellt werden.
     * Dies stellt sicher, dass alle aktuellen Änderungen und Funktionen aus der Entwicklungsumgebung (dev) enthalten sind.
   * Naming-Scheme: **(F/B)(IssueNr.)-(IssueNameKurz)**
     * Beispiel: ** F55-LoremIpsum **
     * F/B => Feature/Bug
     * Bitte PascalCase nutzen bei dem Issue Name im Branch