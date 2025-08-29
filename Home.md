# Architektur-Übersicht
Ziel: WaterWizards ist ein Zwei-Spieler-Strategiespiel mit Raylib-Client und LiteNetLib-Server.
Architektur-Stil:
Client/Server, zustandsgetrieben (State Machines auf Client und Server).
Nachrichtenorientierte Kommunikation via LiteNetLib (UDP, reliable ordered bei Bedarf).
Geteiltes Domänenmodell in WaterWizard.Shared.
Projekte im Solution-Layout:
WaterWizard.Client: Raylib-Rendering, Input, UI, Client-Netzwerk, Spielzustände.
WaterWizard.Server: Lobby, Match-Flow, Regeln und Effekte, Netzwerk-Events.
WaterWizard.Shared: Gemeinsame Typen (Cards, Board, Effects, SessionId, Ressourcen).
analytics: Repository- und Code-Analysen (lokal/CI), Skripte für Blames und Metriken.
WaterWizardTests: Unit- und Integrationstests für Kernlogik.

---
# High-Level-Komponenten

---

Client-Architektur

---
Zustandsmanagement im Client

---

Server-Architektur



---

Shared-Ordner

---




