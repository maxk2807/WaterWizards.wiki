# Neue Branches erstellen:
   * Alle neuen Branches **müssen immer von dem `dev`-Branch** aus erstellt werden.
     * Dies stellt sicher, dass alle aktuellen Änderungen und Funktionen aus der Entwicklungsumgebung (dev) enthalten sind.
   * Naming-Scheme: **(F/B)(IssueNr.)-(IssueNameKurz)**
     * Beispiel: **F55-LoremIpsum**
     * F/B => Feature/Bug
     * Bitte PascalCase nutzen bei dem Issue Name im Branch

# CI Pipeline
  * Wenn die CI Pipeline nicht durch läuft, für den Building oder Test Prozess, dann haben wir ein anderes Problem auf dem Branch, als das der nicht gemerged ist.
  * Nachdem die CI durchgelaufen ist und das Projekt builden und testen konnte, läuft CodeQL(static code analysis) durch und prüft den Code auf "Errors" oder "Warnings" sollten sich welche im Code befinden, sollten diese resolved sein bevor der Merge approved wird.

# CodeQL
  * Der Code muss ohne **Warnings** und ohne **Errors** durch die CodeQL-Prüfung laufen.

# Code Review Pflicht:
  * Jeder Pull Request **muss von mindestens einer weiteren Person** überprüft werden, bevor er gemerged werden darf.
    * Wenn mehrere Reviewer angegeben werden, sind diese als optional zu sehen, außer es ist explizit angegeben, dass alle drüber gucken sollen
  * Selbst erstellte Änderungen dürfen **nicht ohne externe Überprüfung** in einen Branch integriert werden.

# Docstrings
  * Am besten Funktionen bei denen nicht sofort klar ist, was diese machen auskommentieren in Docstrings(`///<summary>...`).

# Zusammenarbeit bei Konflikten:
  * Bei Merge-Konflikten **müssen mindestens zwei Personen (Reviewer, PR-Ersteller)** zusammenarbeiten, um die Konflikte zu lösen.
  * Ziel ist es, sicherzustellen, dass die Konfliktlösung korrekt und im Sinne des Projektziels erfolgt.

# Issues in Pull Requests einpflegen:
  * Jeder Pull Request **muss ein zugehöriges Issue referenzieren**.
    * Das Issue sollte im Pull Request klar angegeben und mit der Umsetzung verknüpft sein (z. B. im PR-Beschreibungstext mit `Closes #<IssueNr>`).
    * Ziel ist es, die Nachverfolgbarkeit zwischen Aufgaben und Codeänderungen sicherzustellen und die Übersicht im Projekt zu verbessern.
