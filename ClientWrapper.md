# ClientWrapper

**Namespace:** `BepInEx.DiscordSocialSDK.Client`

`ClientWrapper` is a high-level wrapper around the Discord Social SDK `Client`. It encapsulates OAuth authorization, token management, message sending, and online status management.

---

## Constructor

```csharp
public ClientWrapper(ulong appId)
```

Initializes the client with the specified Application ID. If a saved refresh token exists, it is used immediately to re-authenticate; otherwise the full OAuth flow is started.

| Parameter | Type | Description |
|-----------|------|-------------|
| `appId` | `ulong` | Discord Application ID |

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `Status` | `Client.Status` | Current client status. Returns `Disconnected` if the client has not been created yet |
| `IsReady` | `bool` | `true` if the client status is `Ready` |
| `ApplicationID` | `ulong` | Discord Application ID |
| `Client` | `Client` | The underlying `Client` instance from the Discord Social SDK |

---

## Events

| Event | Type | Description |
|-------|------|-------------|
| `onMessageReceived` | `Client.MessageCreatedCallback` | Fired when a new message is received |
| `onMessageDeleted` | `Client.MessageDeletedCallback` | Fired when a message is deleted |
| `onMessageUpdated` | `Client.MessageUpdatedCallback` | Fired when a message is updated |

---

## Methods

### Users

#### `GetSelfUser()`
```csharp
public UserHandle GetSelfUser()
```
Returns the `UserHandle` of the currently authenticated user.

---

#### `GetUser(ulong userId)`
```csharp
public UserHandle GetUser(ulong userId)
```
Returns the `UserHandle` of the user with the given ID.

---

#### `GetID()`
```csharp
public ulong GetID()
```
Returns the Discord ID of the current user.

---

#### `GetUsername()`
```csharp
public string GetUsername()
```
Returns the username of the current client user.

---

#### `GetOnlineStatus()`
```csharp
public StatusType GetOnlineStatus()
```
Returns the current online status of the client user.

---

#### `SetOnlineStatus(StatusType, Client.UpdateStatusCallback?)`
```csharp
public void SetOnlineStatus(StatusType status, Client.UpdateStatusCallback callback)
public void SetOnlineStatus(StatusType status)
```
Sets the online status of the current user. Valid values: `Online`, `Dnd`, `Idle`, `Invisible`.

**Exceptions:**

| Exception | Condition |
|-----------|-----------|
| `InvalidStatusException` | The provided status cannot be set as the user's own status |

---

### Messages

#### `GetMessage(ulong messageId)`
```csharp
public MessageHandle GetMessage(ulong messageId)
```
Returns a `MessageHandle` for the given message ID.

---

#### `SendMessageToUser` — overloads

Sends a message to a user. Four overloads are available:

```csharp
// 1. Text + metadata dictionary
public void SendMessageToUser(ulong userID, string text, Dictionary<string, string> metadata)

// 2. Text + metadata dictionary + callback
public void SendMessageToUser(ulong userID, string text, Dictionary<string, string> metadata, Client.SendUserMessageCallback callback)

// 3. Text + IDiscordMetaDataSerializable array (no callback)
public void SendMessageToUser(ulong userID, string text, IDiscordMetaDataSerializable[] metadataObjects)

// 4. Text + IDiscordMetaDataSerializable array + callback
public void SendMessageToUser(ulong userID, string text, IDiscordMetaDataSerializable[] metadataObjects, Client.SendUserMessageCallback callback)
```

When passing an `IDiscordMetaDataSerializable[]` array, all objects are serialized and merged into a single dictionary before sending. If two objects produce the same key, an `ArgumentException` is thrown.

**Exceptions:**

| Exception | Condition |
|-----------|-----------|
| `CannotSendMessageToThisUserException` | The target user cannot receive messages |
| `CannotSendEmptyMessageException` | The message text is empty |
| `UknownDiscordException` | An unknown Discord SDK error occurred |
| `ArgumentException` | Duplicate metadata keys across serializable objects |

---

#### `OpenMessageInDiscordIfCan` — overloads

```csharp
public bool OpenMessageInDiscordIfCan(ulong messageId)
public bool OpenMessageInDiscordIfCan(ulong messageId, Client.OpenMessageInDiscordCallback callback)
public bool OpenMessageInDiscordIfCan(ulong messageId, Client.ProvisionalUserMergeRequiredCallback provisionalUserMergeRequiredCallback, Client.OpenMessageInDiscordCallback callback)
```

Opens a message in Discord if possible (`Client.CanOpenMessageInDiscord`). Returns `true` on success.

---

## Authorization Flow

Authorization is triggered automatically when the object is constructed:

```
ClientWrapper(appId)
  └── Initialize()
        ├── [RefreshToken exists] → Client.RefreshToken() → OnRefreshTokenReceived()
        └── [no token]           → StartOAuthFlow() → AuthCallback() → GetToken()
              └── OnTokenReceived() → Client.UpdateToken() → OnTokenUpdated()
                    └── Client.Connect() + subscribe to message events
```

The refresh token is persisted via `PlayerPrefs` under the key `RefreshToken{ApplicationID}`.

---

## Example

```csharp
ClientWrapper client = new ClientWrapper(123456789012345678UL);

// Once IsReady == true:
client.SetOnlineStatus(StatusType.Idle);

client.SendMessageToUser(
    targetUserId,
    "Hello!",
    new Dictionary<string, string> { { "source", "game" } }
);
```
