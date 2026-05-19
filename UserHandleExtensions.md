# UserHandleExtensions
**Namespace:** `BepInEx.DiscordSocialSDK.Extensions`

`UserHandleExtensions` is a static class providing extension methods for `UserHandle`. It offers a convenient way to retrieve a Discord user's avatar as raw PNG bytes or as a Unity `Texture2D` object - both synchronously and via Unity coroutines.

---

## Extension Methods

### `GetAvatarAsBytes(AvatarSize)`
```csharp
public static byte[] GetAvatarAsBytes(this UserHandle userHandle, AvatarSize size)
```
Downloads the user's avatar and returns it as a PNG byte array.
Uses `UnityWebRequest` to perform a synchronous download.

| Parameter | Type | Description |
|-----------|------|-------------|
| `userHandle` | `UserHandle` | The Discord user |
| `size` | `AvatarSize` | Desired avatar size |

**Returns:** `byte[]` - raw bytes of the PNG avatar image.

---

### `GetAvatarAsTexture(AvatarSize)`
```csharp
public static Texture2D GetAvatarAsTexture(this UserHandle userHandle, AvatarSize size)
```
Downloads the user's avatar and returns it as a Unity `Texture2D`.
Uses the legacy `WWW` class for synchronous download. The returned texture has the following properties set automatically:
- `filterMode = FilterMode.Point`
- `name = "{username}Avatar"`

| Parameter | Type | Description |
|-----------|------|-------------|
| `userHandle` | `UserHandle` | The Discord user |
| `size` | `AvatarSize` | Desired avatar size |

**Returns:** `Texture2D` - a Unity texture containing the user's avatar.

---

### `GetAvatarAsBytes(AvatarSize, Action<byte[]>)`
```csharp
public static IEnumerator GetAvatarAsBytes(this UserHandle userHandle, AvatarSize size, Action<byte[]> onFinished)
```
Coroutine version of [`GetAvatarAsBytes`](#getavatarasbytesavatarsize). Downloads the user's avatar asynchronously and delivers the result via a callback, without blocking the main thread.

Must be started with `StartCoroutine()`. The provided `onFinished` callback is invoked once the download completes, receiving the raw PNG bytes.

| Parameter | Type | Description |
|-----------|------|-------------|
| `userHandle` | `UserHandle` | The Discord user |
| `size` | `AvatarSize` | Desired avatar size |
| `onFinished` | `Action<byte[]>` | Callback invoked with the downloaded PNG bytes upon completion |

**Returns:** `IEnumerator` — to be used with `StartCoroutine()`.

---

### `GetAvatarAsTexture(AvatarSize, Action<Texture2D>)`
```csharp
public static IEnumerator GetAvatarAsTexture(this UserHandle userHandle, AvatarSize size, Action<Texture2D> onFinished)
```
Coroutine version of [`GetAvatarAsTexture`](#getavatarastextureavatarsize). Downloads the user's avatar asynchronously and delivers the result as a `Texture2D` via a callback, without blocking the main thread.

Must be started with `StartCoroutine()`. Uses `UnityWebRequest.GetTexture()` under the hood. The returned texture has the following properties set automatically:
- `filterMode = FilterMode.Point`
- `name = "{username}Avatar"`

If the request fails or returns a non-200 status code, the callback is invoked with `null`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `userHandle` | `UserHandle` | The Discord user |
| `size` | `AvatarSize` | Desired avatar size |
| `onFinished` | `Action<Texture2D>` | Callback invoked with the downloaded texture upon completion, or `null` if the request failed |

**Returns:** `IEnumerator` — to be used with `StartCoroutine()`.

---

## `AvatarSize` Enum

The size is passed directly as a numeric value in the `?size=` URL query parameter. Standard Discord avatar sizes are expected:

| Value | Size |
|-------|------|
| 16 | 16×16 |
| 32 | 32×32 |
| 64 | 64×64 |
| 128 | 128×128 |
| 256 | 256×256 |
| 512 | 512×512 |
| 1024 | 1024×1024 |
| 2048 | 2048×2048 |
| 4096 | 4096×4096 |

* Specific enum members are defined in `BepInEx.DiscordSocialSDK.Enums.AvatarSize`.

---

## Notes

- **Synchronous methods** (`GetAvatarAsBytes(AvatarSize)` and `GetAvatarAsTexture(AvatarSize)`) block the calling thread until the download completes (`while (!operation.isDone) {}`). Calling them from the Unity main thread will cause a freeze - prefer the coroutine variants for runtime usage.
- **Coroutine methods** are the recommended approach for in-game use, as they yield execution each frame and do not stall the main thread.
- If a coroutine-based download fails, `GetAvatarAsTexture` with a callback will invoke the callback with `null`. Always check for `null` before using the texture.

---

## Example

```csharp
UserHandle user = client.GetSelfUser();

// Synchronous, blocks the thread, use only outside of runtime (e.g. editor tooling)
byte[] pngBytes = user.GetAvatarAsBytes(AvatarSize._128x128);

Texture2D avatarTexture = user.GetAvatarAsTexture(AvatarSize._1024x1024);
rawImage.texture = avatarTexture;

// Coroutine, recommended for runtime use
StartCoroutine(user.GetAvatarAsBytes(AvatarSize._128x128, (bytes) =>
{
    Debug.Log($"Downloaded {bytes.Length} bytes");
}));

StartCoroutine(user.GetAvatarAsTexture(AvatarSize._256x256, (texture) =>
{
    if (texture != null)
        rawImage.texture = texture;
    else
        Debug.LogWarning("Failed to load avatar texture.");
}));
```
