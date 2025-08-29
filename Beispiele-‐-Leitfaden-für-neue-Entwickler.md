# 1. Neue Karte hinzufügen (End-to-End)
## Ziele:
* Card-Typ in Shared definieren
* Server-Seite: Effekt implementieren + Factory registrieren
* Client-Seite: Kaufen/Wirken ermöglichen + Icon/Assets integrieren
* Netzwerk: Message-Flow für Kauf/Wirken
## Schritte:
* Shared: neuen Typ und Stats definieren
* src/WaterWizard.Shared/CardType.cs: neuen Enum-Eintrag, z. B. Freeze
* src/WaterWizard.Shared/CardStats.cs: Default-Werte hinterlegen (Kosten, Reichweite, etc.)
* src/WaterWizard.Shared/Cards.cs: Kartenlogik-Metadaten falls notwendig (z. B. Targets)
```cs
// Shared – CardType.cs
public enum CardType {
    // ...
    Freeze
}

// Shared – CardStats.cs
public static class CardStats {
    public static int Cost(CardType type) => type switch {
        // ...
        CardType.Freeze => 3,
        _ => 1
    };
    public static int Range(CardType type) => type switch {
        // ...
        CardType.Freeze => 3,
        _ => 1
    };
}
```

* Server: Effekt implementieren
* * Datei: src/WaterWizard.Server/Card/utility/FreezeCard.cs (je nach Kategorie)
* * Interface: je nach Kategorie IUtilityCard/IDamageCard usw.
* * Wirkung auf Board/Ships in Handler/Abilities oder direkt in Karte (je nach bestehendem Muster)
```cs
// Server – Card/utility/FreezeCard.cs
using WaterWizard.Server.Interface;
using WaterWizard.Shared;

namespace WaterWizard.Server.Card.utility {
    public class FreezeCard : IUtilityCard {
        public CardType Type => CardType.Freeze;

        public void Apply(GameState state, int targetX, int targetY) {
            var cell = state.Board.GetCell(targetX, targetY);
            if (cell?.Ship != null) {
                cell.Ship.IsParalyzed = true;
                cell.Ship.ParalyzeTurns = 2; // Beispiel
            }
        }
    }
}
```

* Server: Factory registrieren
* * In UtilityCardFactory.cs (oder passender Factory) FreezeCard erzeugen
```cs
// Server – UtilityCardFactory.cs (Ausschnitt)
public static IUtilityCard Create(CardType type) => type switch {
    // ...
    CardType.Freeze => new FreezeCard(),
    _ => throw new UnknownCardTypeException(type)
};
```

1. Server: Handler akzeptiert Cast-Nachricht
* Falls CardHandler die Utility-Karten dispatcht, muss CardType.Freeze unterstützt werden.
* Prüfe Reichweite/Validierung hier oder im State/Handler.
2. Client: Icon/Asset
* PNG in src/WaterWizard.Client/Assets/Cards/ ablegen
* Optional: ActiveCards/CastingUI anpassen, um visuelles Feedback zu geben.
3. Client: Karte kaufen/ausspielen
* Kaufen: NetworkManager.RequestCardBuy(cardType) nutzt HandleCards.RequestCardBuy(string)
* Ausspielen: NetworkManager.HandleCast(card, coords) delegiert an HandleCards.HandleCast(...)
* Stelle sicher, dass HandleCards Freeze als gültigen Typ serialisiert:
```cs
// Client – HandleCards.cs (Ausschnitt)
public void HandleCast(Cards card, GameBoard.Point target) {
    var writer = new NetDataWriter();
    writer.Put("CastCard");
    writer.Put(card.Type.ToString()); // "Freeze"
    writer.Put(target.X);
    writer.Put(target.Y);
    NetworkManager.Instance.clientService.Send(writer, DeliveryMethod.ReliableOrdered);
}
```
1. Netzwerk Protokoll (Server Receive)
* In Server.Program im Switch-Case „CastCard“ an CardHandler weiterreichen, falls nicht schon vorhanden:
```cs
// Server – Program.cs (Ausschnitt in NetworkReceiveEvent)
case "CastCard":
    string type = reader.GetString(); // "Freeze"
    int x = reader.GetInt();
    int y = reader.GetInt();
    CardHandler.HandleCast(peer, type, x, y, gameStateManager);
    break;
```

## 1. Server: Broadcast für State-Update
* Nach erfolgreicher Anwendung Effekt an alle Clients broadcasten (z. B. „EffectApplied“ oder „BoardUpdate“).

// Server – CardHandler.cs (Ausschnitt)
public static void HandleCast(NetPeer peer, string type, int x, int y, ServerGameStateManager gsm) {
    if (!Enum.TryParse<CardType>(type, true, out var cardType)) return;

    if (IsUtility(cardType)) {
        var card = UtilityCardFactory.Create(cardType);
        var state = (gsm.CurrentState as InGameState)!;
        card.Apply(state.GameState, x, y);
        BroadcastBoardUpdate(gsm.Server);
    }
}|

1. Tests
* WaterWizardTests: Teste Stats, CardFactory, Effektanwendung auf GameState (Serverseitige Logik ist testbar ohne Rendering).

## 2. Neues Netzwerk-Event definieren
Empfehlung: zentrale Definition der MessageTypes (Konstanten/Enum) in Shared, um Tippfehler zu vermeiden.
* Shared: MessageTypes
```cs
// Shared – NetworkMessages.cs
public static class NetworkMessages {
    public const string DiscoverLobbies = "DiscoverLobbies";
    public const string LobbyInfo = "LobbyInfo";
    public const string CastCard = "CastCard";
    public const string EffectApplied = "EffectApplied";
    // ...
}
```
* Client: Senden
```cs
// Client – irgendein Handler
var writer = new NetDataWriter();
writer.Put(NetworkMessages.EffectApplied);
writer.Put(/* payload */);
NetworkManager.Instance.clientService.Send(writer, DeliveryMethod.ReliableOrdered);
```
Server: Empfangen
```cs
// Server – Program.cs
listener.NetworkReceiveEvent += (peer, reader, channel, dm) => {
    string msg = reader.GetString();
    switch (msg) {
        case NetworkMessages.CastCard:
            // ...
            break;
        // ...
    }
    reader.Recycle();
};
```
* Server: Broadcast
```cs
var writer = new NetDataWriter();
writer.Put(NetworkMessages.EffectApplied);
writer.Put(x); writer.Put(y);
BroadcastMessage(server, writer, DeliveryMethod.ReliableOrdered);
```
* Client: Empfangen und UI aktualisieren (z. B. ActiveCards/GameScreen bei „EffectApplied“).

## 3. Neuen Client-State hinzufügen
* Interface: src/WaterWizard.Client/gamestates/IGameState.cs
* Beispiel-State: ShopState (z. B. Karten kaufen/anzeigen)

```cs
// Client – gamestates/ShopState.cs
using Raylib_cs;

namespace WaterWizard.Client.gamestates {
    public class ShopState : IGameState {
        public void UpdateAndDraw(GameStateManager gsm) {
            Raylib.DrawText("Shop", 50, 50, 30, Color.Black);
            // Eingabe, Auswahl, Kauf:
            // if (Raylib.IsKeyPressed(KeyboardKey.One)) NetworkManager.RequestCardBuy("Freeze");
        }
    }
}
```
* State-Wechsel im GameStateManager:
```cs
// Client – GameStateManager.cs (Ausschnitt)
public void SetStateToShop() => currentState = new ShopState();
```
## 4. Neuer Server-Handler / Domänenregel
* Neuen Handler in src/WaterWizard.Server/handler/ anlegen, z. B. FreezeHandler.cs.
* Handler über den zuständigen State (InGameState) aufrufen, wenn die Nachricht ankommt.
* Einhaltung der Single-Responsibility: Handler pro Domäne (Angriff, Karte, Ressourcen, …).
```cs
// Server – handler/FreezeHandler.cs
public static class FreezeHandler {
    public static void ApplyFreeze(GameState state, int x, int y, int turns = 2) {
        var cell = state.Board.GetCell(x, y);
        if (cell?.Ship != null) {
            cell.Ship.IsParalyzed = true;
            cell.Ship.ParalyzeTurns = turns;
        }
    }
}
```

## 5. UI/Rendering anpassen (GameScreen)
* Assets laden: TextureManager.LoadTexture("Cards/Freeze.png")
* ActiveCards oder CardStacksField erweitern, damit neue Karte erscheint
* Rendering – kleine Beispiel-Ergänzung:
```cs
// Client – gamescreen/ActiveCards.cs (Ausschnitt)
public void Draw() {
    foreach (var card in activeCards) {
        var tex = TextureManager.GetTextureForCard(card.Type); // Map Type -> Texture
        Raylib.DrawTexture(tex, card.X, card.Y, Color.White);
    }
}
```
* Responsivität: nutze screenWidth, screenHeight aus GameScreen, um Positionen/Größen zu berechnen.

## 6. Discovery/Join Flow erweitern
* Discovery ist Unconnected (Server antwortet mit LobbyInfo)
* Wenn du Zusatzinfos anzeigen willst (z. B. Kartenregeln aktiv), erweitere Payload:
```cs
// Server – Unconnected LobbyInfo
var response = new NetDataWriter();
response.Put(NetworkMessages.LobbyInfo);
response.Put("WaterWizards Server");
response.Put(ConnectedPlayers.Count);
response.Put("ruleset:v2"); // Zusatz
server.SendUnconnectedMessage(response, remoteEndPoint);
```
* Client: LobbyHandler beim Parsen um Zusatzfelder erweitern.

## 7. Tests (kurzer Startpunkt)
* Serverseitig: Card-/Handler-Logik gegen GameState testen
* Beispiel (NUnit/xUnit-ähnlich):
```cs
// Tests – FreezeCardTests.cs
[Test]
public void FreezeCard_ParalyzesShip_ForTwoTurns() {
    var state = TestHelpers.CreateGameStateWithShipAt(5,5);
    var card = new FreezeCard();
    card.Apply(state, 5, 5);
    var ship = state.Board.GetCell(5,5).Ship;

    Assert.True(ship.IsParalyzed);
    Assert.AreEqual(2, ship.ParalyzeTurns);
}
```