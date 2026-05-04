# DiscordRPCWrapper

**Namespace:** `BepInEx.DiscordSocialSDK.RPC`

`DiscordRPCWrapper` is a convenience wrapper for managing Discord Rich Presence (RPC). It provides methods for setting the activity name, details, images, party info, timestamps, and buttons.

---

## Constructor

```csharp
public DiscordRPCWrapper(ClientWrapper client)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `client` | `ClientWrapper` | An initialized `ClientWrapper` instance |

---

## Properties

### State

| Property | Type | Description |
|----------|------|-------------|
| `IsReady` | `bool` | `true` if the wrapper is ready to use (client is ready and the wrapper is initialized) |
| `ActivityType` | `ActivityTypes?` | The type of the current activity, `null` if no activity is set |

### Images

| Property | Type | Description |
|----------|------|-------------|
| `CurrentLargeImage` | `string?` | Large image identifier or URL |
| `CurrentLargeImageText` | `string?` | Tooltip shown when hovering over the large image |
| `CurrentSmallImage` | `string?` | Small image identifier or URL (rendered as a circle over the large image) |
| `CurrentSmallImageText` | `string?` | Tooltip shown when hovering over the small image |

### Activity Text

| Property | Type | Description |
|----------|------|-------------|
| `CurrentName` | `string?` | Name of the activity |
| `CurrentDetails` | `string?` | Details line shown in the status |
| `CurrentDetailsUrl` | `string?` | URL opened when the user clicks the details text |
| `CurrentState` | `string?` | State line shown in the status |
| `CurrentStateUrl` | `string?` | URL opened when the user clicks the state text |

### Party

| Property | Type | Description |
|----------|------|-------------|
| `CurrentPartyId` | `string?` | Party identifier |
| `CurrentPartyCurrentSize` | `int?` | Current number of party members |
| `CurrentPartyMaxSize` | `int?` | Maximum number of party members |
| `CurrentPartyPrivacy` | `ActivityPartyPrivacy?` | Privacy setting of the party |

### Timestamps

| Property | Type | Description |
|----------|------|-------------|
| `CurrentStartTimestamp` | `DateTime?` | Activity start time (UTC) |
| `CurrentEndTimestamp` | `DateTime?` | Activity end time (UTC) |

### Buttons

| Property | Type | Description |
|----------|------|-------------|
| `CurrentButtons` | `ActivityButton[]?` | Array of buttons on the current activity |

---

## Methods

### `SetActivityType(ActivityTypes)`
```csharp
public void SetActivityType(ActivityTypes activityType)
```
Sets the type of the current activity.

---

### `SetInfo(...)`
```csharp
public void SetInfo(string name, string details, string detailsURL = null, string state = null, string stateURL = null)
```
Sets the main text fields of the Rich Presence.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Activity name |
| `details` | `string` | Details line. If `null`, the current value is preserved |
| `detailsURL` | `string` | URL for the details line. If `null`, the current value is preserved |
| `state` | `string` | State line. If `null`, the current value is preserved |
| `stateURL` | `string` | URL for the state line. If `null`, the current value is preserved |

---

### `SetAssets(...)`
```csharp
public void SetAssets(string largeImage, string largeText = null, string smallImage = null, string smallText = null)
```
Sets the activity images and their tooltips.

| Parameter | Type | Description |
|-----------|------|-------------|
| `largeImage` | `string` | Large image identifier or URL (required) |
| `largeText` | `string?` | Tooltip for the large image |
| `smallImage` | `string?` | Small image identifier or URL |
| `smallText` | `string?` | Tooltip for the small image (only applied if `smallImage` is set) |

---

### `SetParty(...)`
```csharp
public void SetParty(string partyId, int current, int max, ActivityPartyPrivacy privacy)
```
Sets the current party information.

---

### `SetTimestamps(...)`
```csharp
public void SetTimestamps(DateTime? start = null, DateTime? end = null)
```
Sets the activity timestamps. If both parameters are `null`, timestamps are cleared.

---

### `StartTimerNow()`
```csharp
public void StartTimerNow()
```
Starts the activity timer from the current moment (`DateTime.UtcNow` as start).

---

### `ClearTimestamps()`
```csharp
public void ClearTimestamps()
```
Removes timestamps from the current activity.

---

### `AddButton(string, string)` / `AddButton(ActivityButton)`
```csharp
public void AddButton(string label, string url)
public void AddButton(ActivityButton button)
```
Adds a button to the Rich Presence. Discord supports a maximum of **2 buttons** — calls beyond this limit are silently ignored.

---

### `ClearButtons()`
```csharp
public void ClearButtons()
```
Removes all buttons from the current activity. Internally recreates the activity from a button-free copy (`noButtons`), since the Discord SDK does not expose a native `ClearButtons` method.

---

### `Clear()`
```csharp
public void Clear()
```
Resets the Rich Presence to its default empty state.

---

### `Wipe()`
```csharp
public void Wipe()
```
Removes Rich Presence from the user's profile entirely (`ClearRichPresence`).

---

## Notes

- All methods check `IsReady` before executing — calls made before initialization are silently ignored.
- The wrapper maintains two internal `Activity` objects: `currentActivity` (may have buttons) and `noButtons` (a copy without buttons). This is required because the Discord SDK does not allow removing buttons from an existing activity.
- Timestamps are stored and returned in **UTC**.

---

## Example

```csharp
DiscordRPCWrapper rpc = new DiscordRPCWrapper(client);

rpc.SetActivityType(ActivityTypes.Playing);
rpc.SetInfo("My Game", "In a match", state: "3 vs 3");
rpc.SetAssets("game_logo", "My Game", "map_icon", "Forest Map");
rpc.SetParty("party-123", 2, 6, ActivityPartyPrivacy.Public);
rpc.StartTimerNow();
rpc.AddButton("Join server", "https://example.com/join");
```
