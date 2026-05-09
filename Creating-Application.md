# Creating a Discord Application

Follow these steps to set up a Discord application for use with the SDK.

---

## 1. Create a New Application

Go to the **Discord Developer Portal**: [https://discord.com/developers/applications](https://discord.com/developers/applications) and create a new application.

---

## 2. Complete the Getting Started Flow

Navigate to the **Games** -> **Social SDK** section of your application and submit it

---

## 3. Configure OAuth2

Open the **OAuth2** tab in the developer portal and configure the following:

### Add a Redirect URL

Add a redirect URL for your application. For desktop applications (you are working with BepInEx, so it should be this), it should be:

```
http://127.0.0.1/callback
```

### Enable Public Client

Enable the **Public Client** toggle. This allows you to test the SDK without a backend setup, but you should re-evaluate whether this setting is appropriate before shipping your application
---


## Notes
- Once your application is created, copy your **Application ID** - you will need it when constructing a `ClientWrapper` instance. See the `ClientWrapper` documentation for usage details.