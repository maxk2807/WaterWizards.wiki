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

@startuml
title WaterWizards – High-Level Komponenten

package "Client (Raylib)" {
  [Program] --> [GameStateManager]
  [GameStateManager] --> [GameScreen]
  [GameStateManager] --> [GameTimer]
  [GameStateManager] --> [GamePauseManager]
  [GameStateManager] --> [ChatLogManager]
  [GameStateManager] ..> [IGameState] : setzt/wechseln
  [GameScreen] --> [cards/*, ships/*, handler/*]
  [NetworkManager] --> [HostService]
  [NetworkManager] --> [ClientService]
  [NetworkManager] --> [ServerConnection]
  [GameStateManager] --> [NetworkManager] : PollEvents, Aktionen
}

package "Shared (Domain)" {
  [Cards]
  [CardType]
  [CardTarget]
  [CardVariant]
  [Cell]
  [CellState]
  [Ship]
  [Gold]
  [Mana]
  [ShieldEffect]
  [ThunderEffect]
  [NetworkUtils]
  [GameSessionId]
}

package "Server (LiteNetLib)" {
  [Program] --> [ServerGameStateManager]
  [ServerGameStateManager] ..> [IServerGameState]
  [LobbyState]
  [PlacementState]
  [InGameState]
  [AttackHandler]
  [CardHandler]
  [UtilityCardHandler]
  [RockHandler]
  [ManaHandler]
  [GoldHandler]
  [WindHandler]
  [ParalizeHandler]
  [ShipHandler]
  [RockFactory]
  [CardAbilities]
  [GameSessionTimer]
}

[Client (Raylib)] ..> [Shared (Domain)] : nutzt
[Server (LiteNetLib)] ..> [Shared (Domain)] : nutzt
[Client (Raylib)] <..> [Server (LiteNetLib)] : LiteNetLib Messages
@enduml
---

Client-Architektur

---
Zustandsmanagement im Client

---

Server-Architektur



---

Shared-Ordner

---

Netzwerkprotokoll

---

Rendering & UI


---

Testbarkeit


---

Analytics

---


Deployment/Start



---

Nichtfunktionale Aspekte


---

Risiken/Trade-offs


---






