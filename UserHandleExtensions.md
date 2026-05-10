# UserHandleExtensions

**Namespace:** `BepInEx.DiscordSocialSDK.Extensions`

`UserHandleExtensions` is a static class providing extension methods for `UserHandle`. It offers a convenient way to retrieve a Discord user's avatar as raw PNG bytes or as a Unity `Texture2D` object.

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

> Specific enum members are defined in `BepInEx.DiscordSocialSDK.Enums.AvatarSize`.

---

## Notes

- **Synchronous download.** Both methods block the calling thread until the download completes (`while (!operation.isDone) {}`). Calling from the Unity main thread will cause a freeze

---

## Example

```csharp
UserHandle user = client.GetSelfUser();

// Get avatar as raw bytes
byte[] pngBytes = user.GetAvatarAsBytes(AvatarSize._128x128);

// Get avatar as a Unity texture
Texture2D avatarTexture = user.GetAvatarAsTexture(AvatarSize._1024x1024);
rawImage.texture = avatarTexture;
```
