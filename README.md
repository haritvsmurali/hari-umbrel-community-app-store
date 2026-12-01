# Hari's Umbrel Community App Store

A small community app store for my Umbrel installations.

## Included apps

- **Pocket ID** — self-hosted OpenID Connect identity provider with passkey authentication.
- **Kodi** — lightweight headless Kodi server with browser-based library browsing and playback control.

## Add this store to umbrelOS

1. Open **App Store**.
2. Open the menu and choose **Community app stores**.
3. Add this repository URL:

   `https://github.com/haritvsmurali/hari-umbrel-community-app-store`

4. Open **Hari's Umbrel Apps**, choose an app, and install it.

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

- https://github.com/matthuisman/docker-kodi-headless
- https://github.com/xbmc/chorus2
- https://pocket-id.org/docs/setup/installation
- https://pocket-id.org/docs/configuration/environment-variables
- https://pocket-id.org/docs/setup/reverse-proxy
