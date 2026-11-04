# Connections

The local apps work without signing in. Connections are optional and each service has its own setup.

## Spotify

1. Create a Spotify developer app for your own use.
2. Register this redirect URI exactly:

   ```text
   indicaos://oauth/spotify
   ```

3. In Swift UI, open **Settings → Developer Integrations** and enter the Spotify client ID.
4. Open the Spotify connection and choose **Connect Spotify**.
5. Complete Spotify's sign-in and consent flow.

The client uses PKCE and does not need a Spotify client secret. It requests a profile and top tracks. Account eligibility and API access depend on Spotify's current developer rules.

Tokens stay in the device Keychain. Disconnect removes the local tokens. If you also want to revoke the provider grant, remove the app from your Spotify account's app settings.

A live Spotify account has not been used to verify this release. If sign-in succeeds but data fails to load, include the error message when reporting it.

## Optional assistant

The ChatGPT catalog entry uses an OpenAI developer API key. A consumer ChatGPT subscription does not supply API credit or access to your chat history.

Open the connection screen to save your key. It is kept in Keychain. Choose a model available to your API account in **Assistant Settings**. The shipped default has not been verified against a live account, so check it before your first request.

A saved key is not a successful connection test. Invalid credentials, unavailable models, and billing limits can still cause a request to fail. API usage may incur separate charges.

Messages remain in the current app session rather than a saved local transcript. Sending a prompt transmits it to the provider; local session storage does not imply that the provider keeps no records.

## Other services

YouTube, Gmail, Outlook, Notion, Discord, and Telegram have external app links or setup screens. Adding a developer ID alone does not enable a full account integration. Use the official app or website for features Swift UI does not implement.

Do not add API keys or tokens to the source tree, screenshots, or issue reports.

[Home](https://github.com/Bryce-Whittsette/indica-os/wiki)
