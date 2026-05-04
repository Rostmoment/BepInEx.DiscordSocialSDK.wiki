# IDiscordMetaDataSerializable

**Namespace:** `BepInEx.DiscordSocialSDK.Interfaces`

`IDiscordMetaDataSerializable` is an interface for objects that can be serialized into Discord message metadata and restored from it.

Discord message metadata is a simple `Dictionary<string, string>` - key/value string pairs that are transmitted alongside a message through the Discord Social SDK.

---

## Methods

### `Serialize()`
```csharp
public Dictionary<string, string> Serialize();
```
Serializes the object into a string dictionary that will be attached to the message as metadata.

**Returns:** `Dictionary<string, string>` - a set of key/value pairs representing the object's state.

---

### `Deserialize(Dictionary<string, string>)`
```csharp
public void Deserialize(Dictionary<string, string> data);
```
Restores the object's state from a metadata dictionary received from an incoming message.

| Parameter | Type | Description |
|-----------|------|-------------|
| `data` | `Dictionary<string, string>` | Metadata dictionary from the message |

---

## Usage with `ClientWrapper`

`ClientWrapper.SendMessageToUser` accepts an `IDiscordMetaDataSerializable[]` array and automatically merges all their dictionaries before sending. If two objects produce the same key, an `ArgumentException` is thrown.

```csharp
// Example implementation
public class PlayerState : IDiscordMetaDataSerializable
{
    public int Level { get; set; }
    public string Map { get; set; }

    public Dictionary<string, string> Serialize() => new Dictionary<string, string>
    {
        { "level", Level.ToString() },
        { "map", Map }
    };

    public void Deserialize(Dictionary<string, string> data)
    {
        Level = int.Parse(data["level"]);
        Map = data["map"];
    }
}
```

```csharp
// Sending with metadata
PlayerState state = new PlayerState { Level = 5, Map = "forest" };

client.SendMessageToUser(userId, "Hello!", new IDiscordMetaDataSerializable[] { state });
```

---
