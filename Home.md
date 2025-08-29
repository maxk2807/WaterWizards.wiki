# Architektur-Übersicht
1.  Ziel: WaterWizards ist ein Zwei-Spieler-Strategiespiel mit Raylib-Client und LiteNetLib-Server.
2. Architektur-Stil:
* * Client/Server, zustandsgetrieben (State Machines auf Client und Server).
* * Nachrichtenorientierte Kommunikation via LiteNetLib (UDP, reliable ordered bei Bedarf).
* * Geteiltes Domänenmodell in WaterWizard.Shared.
3. Projekte im Solution-Layout:
* * WaterWizard.Client: Raylib-Rendering, Input, UI, Client-Netzwerk, Spielzustände.
* * WaterWizard.Server: Lobby, Match-Flow, Regeln und Effekte, Netzwerk-Events.
* * WaterWizard.Shared: Gemeinsame Typen (Cards, Board, Effects, SessionId, Ressourcen).
* * analytics: Repository- und Code-Analysen (lokal/CI), Skripte für Blames und Metriken.
* * WaterWizardTests: Unit- und Integrationstests für Kernlogik.

---
# High-Level-Komponenten
<img width="1922" height="566" alt="image" src="https://github.com/user-attachments/assets/21771555-0fdc-4a97-a03d-c342cfba85e8" />

---

# Client-Architektur

* Einstieg: Program.Main initialisiert Audio/Window, erstellt GameStateManager, führt Render-/Update-Loop (~60 FPS) und skaliert UI auf Fensteränderungen.
* Zustandssteuerung: GameStateManager
* * Kennt aktuellen IGameState (z. B. MainMenuState, ConnectingMenuState, LobbyListMenuState, PreStartLobbyState, PlacementPhaseState, InGameState, GameOverState).
* * Verwaltet GameTimer, GamePauseManager, ChatLogManager und den GameScreen.
* * Pollt pro Frame NetworkManager.Instance.PollEvents() und delegiert UpdateAndDraw an den State.
* Rendering/Interaktion: GameScreen
* * Initialisiert Assets und Layout (Boards 12x10, Hände, aktive Karten, Ressourcen, Schiffe).
* * Zeichnet Boards, Hände, Timer, Graveyard, ActiveCards, CardStacksField, RessourceField, ShipField.
* * Reagiert auf Spielphase (Schiff-Placement vs. InGame) und passt Layout an Fenstergröße an.
* Netzwerk: NetworkManager
* * Singleton, kapselt HostService (lokaler Host), ClientService (Remote-Client), ServerConnection (Verbindungsaufbau).
* * Discovery (Unconnected Messages), Lobby-Countdown, Broadcasts, Chat, GameOver-Handling.
* * Delegiert Fachaktionen an Handler im Client (HandleCards, HandleAttacks, HandleShips, HandlePlayer, LobbyHandler, ChatHandler, etc.).
* UI/Audio: TextureManager, SoundManager (Laden/Entladen in Program-try/finally).
---
# Zustandsmanagement im Client

* GameStateManager hält IGameState und wechselt orchestriert:
* * SetStateToMainMenu(), SetStateToConnectingMenu(), SetStateToLobbyList(), SetStateToHostingMenu(), SetStateToLobby(), SetStateToPlacementPhase(), SetStateToInGame(), SetStateToGameOver(isWinner, message).
* Pro Frame:
* * Polling Netz, Eingabe (Pause, Chat in Lobby), Timer-Update (nur in spielrelevanten Zuständen), Rendering.
* * Auf Screen-Resize reagiert UpdateScreenSize, GameScreen.Initialize() passt Layout dynamisch an.
<img width="364" height="974" alt="image" src="https://github.com/user-attachments/assets/65f822af-a69c-44e4-a7d2-308eb8b01b34" />

---

# Server-Architektur

# * Einstieg: Server.Program.Main
* * Erstellt EventBasedNetListener, NetManager, initialisiert GameSessionTimer.
* * Legt ServerGameStateManager an und startet mit LobbyState.
* * Verarbeitet Discovery, ConnectionRequest, PeerConnected/Disconnected, NetworkReceive, NetworkError.
# * Zustandsmaschine: ServerGameStateManager
* * Schnittstelle IServerGameState, Zustände: LobbyState, PlacementState, InGameState.
* * Zustandswechsel z. B. wenn alle ConnectedPlayers bereit sind (PlayerReady) oder Lobby leer wird (Reset).
# * Nachrichtenverarbeitung:
* * Generische Cases in Program (z. B. PlayerJoin, PlayerReady, PlayerNotReady, ChatMessage).
* * Fachnachrichten werden an gameStateManager.CurrentState.HandleNetworkEvent(...) delegiert.
* * Handler: AttackHandler, CardHandler, UtilityCardHandler, RockHandler, ManaHandler, GoldHandler, WindHandler, ParalizeHandler, ShipHandler steuern Regeln und Spielwelt.
# * Karten & Effekte:
* * Kartenkategorien in Card/*: damage, environment, healing, utility.
* * Fabriken: DamageCardFactory, EnvironmentCardFactory, HealingCardFactory, UtilityCardFactory.
* * CardAbilities bündelt Fähigkeitseffekte über das Board/Ships hinweg.
# * Verwaltung:
* * Program hält ConnectedPlayers, PlacementReadyPlayers, PlayerNames.
* * GameSessionTimer kann Zeitlimit broadcasten und verwalten.


---

# Shared-Ordner

* Board und Zellen: Cell, CellState (auch im Client-Teil nochmal für Rendering), Spielfelder 12x10.
* Einheiten/Objekte: Ship, Effekte ShieldEffect, ThunderEffect.
* Ressourcen: Gold, Mana.
* Karten: Cards, CardType, CardVariant, CardTarget, CardStats.
* Verbindung/Netz: NetworkUtils (IP-Ermittlung), GameSessionId.
* Protokoll: String-basierte MessageTypes (z. B. "LobbyInfo", "EnterLobby", "PlayerList", "LobbyCountdown", Fach-Events). Serialisierung via LiteNetLib NetDataWriter/NetPacketReader.
<img width="1913" height="60" alt="image" src="https://github.com/user-attachments/assets/c9a8a348-ecf8-43b3-b2a3-2b1ede361c5c" />

---

# Netzwerkprotokoll

## * Verbindungslose Discovery:
* * Client sendet "DiscoverLobbies" (Unconnected).
* * Server antwortet "LobbyInfo" mit Name, Spielerzahl.
## * Verbindungsbezogene Nachrichten (reliable ordered wo nötig):
* * "EnterLobby" (Server -> Client)
* * "PlayerList" (Server -> All)
* * "LobbyCountdown" (Server -> All)
* * "PlayerJoin", "PlayerReady", "PlayerNotReady" (Client -> Server)
* * "ChatMessage" (bidirektional, Server broadcastet)
* * Spielspezifisch: z. B. "ShipPlacement", "CastCard", "Attack", "GoldSync", "ManaSync", etc. (über State/Handler geleitet)

---

# Rendering & UI

* Raylib wird direkt im Game-Loop angesteuert (BeginDrawing, ClearBackground, DrawTexturePro, EndDrawing).
* Layout ist responsive: Kartenbreiten, Grid-CellSize und Zonen-Paddings sind abhängig von Fenstergröße.
* GameScreen zerlegt UI in Teilbereiche: Boards, Hände, Graveyard, Aktive Karten, Ressourcenfeld, Schifffeld, Casting UI, Back-Button.
* Texturen/Sounds werden zentral über TextureManager und SoundManager geladen und beim Exit entladen.
---

# Testbarkeit

* WaterWizardTests enthält Unit- und Integrations-Tests (GameBoardTests, GameStateTests, ShipHandlerTests, …).
* Geteilte Logik in Shared erleichtert testbare, UI-freie Domäne.
* Netzwerklogik kann auf Nachrichtenebene getestet werden (MessageType-Dispatch, State-Transitions).

---

# Analytics

* Skripte (git_analytic_blame.ps1/.sh, insert_blame_comments.py) augmentieren Dateien mit Autoren-/Statistik-Headern und generieren Reports (analytics/).
* Können per Policy-Bypass temporär ausgeführt werden (siehe Ausführungsrichtlinien in Windows PowerShell).
---


# Deployment/Start

* Server: WaterWizard.Server/Dockerfile vorhanden; Start über Docker oder lokal via dotnet run bzw. durch den Client als Host (HostService).
* Client: Start über WaterWizard.Client (Raylib-Fenster), Fullscreen-Toggle (F/F11), Exit-Key ESC.
* Hilfsskripte: start-game.*, start-clients.bat, build.*.

---

# Nichtfunktionale Aspekte

* Performance: Fixe Ziel-FPS, einfacher Zeitakkumulator; UI-Redraw pro Frame; Netzwerk-Polling mit kurzem Sleep auf Server.
* Stabilität: Try/finally im Client für Ressourcenfreigabe; Server fängt Exceptions pro NetworkReceive.
* Erweiterbarkeit: Neue Karten via Fabriken; zusätzliche Effekte über Handler; neue States einfach integrierbar.
---

# Risiken/Trade-offs

* String-basierte MessageTypes erfordern Sorgfalt/Refactoring-Disziplin (keine zentralen Contracts).
* UDP mit LiteNetLib: selbst gesetzte Zuverlässigkeit je Nachricht; Paketverlust muss bedacht werden.
* Rendering und Logik eng gekoppelt im GameScreen (monolithischer Umfang) – Refactoring in UI-Komponenten möglich.
---






