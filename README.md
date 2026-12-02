# Hari's Umbrel Community App Store

A small community app store for my Umbrel installations.

## Included apps

- **Pocket ID** — self-hosted OpenID Connect identity provider with passkey authentication.
- **Kodi** — lightweight headless Kodi server with browser-based library browsing and playback control.
- **Filen WebDAV** — connect Filen through Rclone and expose it as a password-protected WebDAV service.
- **Notesnook Sync Server** — self-host the official Notesnook sync, identity, SSE, Monograph and attachment-storage backend.
- **Bitwarden** — official Bitwarden Lite self-hosted password manager server (not Vaultwarden).

## Add this store to umbrelOS

1. Open **App Store**.
2. Open the menu and choose **Community app stores**.
3. Add this repository URL:

   `https://github.com/haritvsmurali/hari-umbrel-community-app-store`

4. Open **Hari's Umbrel Apps**, choose an app, and install it.

## Bitwarden notes

- Uses Bitwarden's official `ghcr.io/bitwarden/lite` image from `bitwarden/self-host`; it does not use Vaultwarden.
- Uses SQLite and stores the database and server data persistently under the app data directory mounted at `/etc/bitwarden`.
- Before relying on the server, generate an Installation ID and Installation Key at https://bitwarden.com/host/. Then replace the two clearly marked placeholder values (`BW_INSTALLATION_ID` and `BW_INSTALLATION_KEY`) in the installed app's `docker-compose.yml` and restart the app. Do not commit your generated key to this public repository.
- The app proxy provides HTTPS to clients. The Bitwarden Lite container listens internally on HTTP port 8080; SSL is terminated by Umbrel's proxy.
- Use the Bitwarden app's **Self-hosted environment** setting and enter `https://<your-umbrel-device-domain>:8443`. Use the same URL consistently on your phone, browser extension and desktop client.
- The first account can be registered through the web vault. Once the intended account(s) have been created, disable public registration by setting `globalSettings__disableUserRegistration: "true"` in the service environment and restarting.
- Keep this service on a trusted LAN/private VPN. Do not port-forward it directly to the public internet.
- Back up the complete app data directory regularly. The SQLite database contains your encrypted vault data; losing it means losing access to the self-hosted vault.
- This is a community Umbrel package, not an official Umbrel release. The server image itself is published by Bitwarden.

## Filen WebDAV notes

- Open the app in Umbrel and sign in to the Rclone web interface using username `hari` and the app-generated password shown by Umbrel.
- In the Rclone interface, create a remote named `filen`, choose the `Filen` storage type, and enter your Filen email and password. Complete the two-factor authentication prompt if your Filen account uses 2FA.
- Rclone's official Filen backend was introduced in Rclone 1.73. The container uses the official `rclone/rclone` image.
- Once the `filen` remote is saved, the WebDAV service starts automatically on port `8686`. It uses username `hari` and the same Umbrel-generated app password.
- Connect a WebDAV client on your home network using `http://<UMBREL-LAN-IP>:8686`, or remotely through Tailscale using `http://<UMBREL-TAILSCALE-IP>:8686`.
- No router port forwarding is required. Do not expose the Rclone management interface or WebDAV port to the public internet.
- The Rclone management interface has powerful remote-control capabilities. Keep it restricted to your trusted Umbrel access path and use a strong Umbrel app password.
- Filen credentials and the Rclone configuration are stored persistently under the app data directory. Back up this directory securely.
- This package is a community integration, not an official Filen or Umbrel release.

## Kodi notes

- Uses `matthuisman/kodi-headless:Omega` (Kodi 21 / Omega), without a virtual desktop or noVNC.
- The app proxy opens Kodi's web interface on port `8080`. Kodi's HTTP web server is enabled on first start, with HTTP Basic Authentication.
- Sign in to the Kodi web interface with username `kodi` and the Umbrel-generated app password.
- The first-start configuration enables Kodi's web server and remote-control interface. It is written only if `advancedsettings.xml` does not already exist.
- Kodi configuration is stored persistently under the app data directory mounted at `/config/.kodi`.
- Keep this app on a trusted LAN/private VPN and do not expose it directly to the public internet.
- The previous noVNC container's data directory is not automatically migrated to the new image's configuration layout. Back up the old app data before updating if you need to preserve settings or add-ons.

## Pocket ID notes

- The package uses the official `ghcr.io/pocket-id/pocket-id:v2` image.
- Pocket ID listens on port `1411`; Umbrel's app proxy publishes the app.
- Its database and uploads persist under Umbrel's app data directory.
- The Umbrel-generated `APP_PASSWORD` is used as Pocket ID's encryption key. Keep the app's generated password/configuration intact and back up the app data.
- Analytics and automatic version checks are disabled.
- The configured `APP_URL` is `https://$DEVICE_DOMAIN_NAME:1411`. Pocket ID passkeys require HTTPS and the exact same URL must be used consistently. Umbrel supports HTTPS app access; if you use a different hostname for remote access, configure a matching HTTPS reverse-proxy URL before creating passkeys or OIDC clients.
- This is a community package, not an officially supported Pocket ID or Umbrel release.

## Upstream documentation

- https://rclone.org/filen/
- https://rclone.org/commands/rclone_gui/
- https://rclone.org/commands/rclone_serve_webdav/
- https://github.com/matthuisman/docker-kodi-headless
- https://github.com/xbmc/chorus2
- https://pocket-id.org/docs/setup/installation
- https://pocket-id.org/docs/configuration/environment-variables
- https://pocket-id.org/docs/setup/reverse-proxy

## Notesnook self-hosting notes

- The package runs the official Streetwriters stack: MongoDB, Silo (S3-compatible attachment storage), identity, sync API, SSE and Monograph.
- It is configured for this Umbrel's Tailscale MagicDNS hostname: `hari-umbrel.tail9236ff.ts.net`. Notesnook devices must be connected to the same tailnet.
- The four client URLs are Sync `http://hari-umbrel.tail9236ff.ts.net:5264`, Auth `http://hari-umbrel.tail9236ff.ts.net:8264`, Events/SSE `http://hari-umbrel.tail9236ff.ts.net:7264`, and Monograph `http://hari-umbrel.tail9236ff.ts.net:6264`.
- Silo attachments are served on port `9000`; this URL is configured on the server and is not entered into the Notesnook client.
- The app password is used as the Notesnook API secret and Silo root password. Keep it safe.
- SMTP is not configured. Switch the first account's 2FA to an authenticator app immediately; email-based 2FA and password resets will not work without SMTP.
- After creating the account(s), set `DISABLE_SIGNUPS=true` in the identity, sync and SSE service environments and redeploy.
- This is experimental/unsupported self-hosting according to Streetwriters. Back up both MongoDB and Silo data. Do not port-forward the service ports to the public internet.
- The app's landing page provides the client configuration steps. If your Tailscale hostname changes, update the URLs in `hari-notesnook/docker-compose.yml` and redeploy.
- Upstream: https://github.com/streetwriters/notesnook-sync-server
