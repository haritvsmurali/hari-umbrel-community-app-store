# Hari's Umbrel Community App Store

A small community app store for my Umbrel installations.

## Included apps

- **Pocket ID** — self-hosted OpenID Connect identity provider with passkey authentication.
- **Kodi** — full Kodi graphical interface accessible in a browser through noVNC.

## Add this store to umbrelOS

1. Open **App Store**.
2. Open the menu and choose **Community app stores**.
3. Add this repository URL:

   `https://github.com/haritvsmurali/umbrel-community-app-store`

4. Open **Hari's Umbrel Apps**, choose **Pocket ID** or **Kodi**, and install it.

## Kodi notes

- The package uses `fhriley/kodi-headless-novnc:Omega` (Kodi 21 / Omega) and publishes the browser-based noVNC GUI through Umbrel on port `8000`.
- Kodi settings, add-ons, and its library configuration persist under the app data directory mounted at `/data`.
- The noVNC interface does not add its own login. Keep access to this Umbrel app restricted to your trusted LAN or private VPN; do not expose it directly to the public internet.
- The image also documents VNC on port `5900`, Kodi web UI on `8080`, websockets on `9090`, and event server on UDP `9777`; this Umbrel package exposes the noVNC GUI only.

## Pocket ID notes

- The package uses the official `ghcr.io/pocket-id/pocket-id:v2` image.
- Pocket ID listens on port `1411`; Umbrel's app proxy publishes the app.
- Its database and uploads persist under Umbrel's app data directory.
- The Umbrel-generated `APP_PASSWORD` is used as Pocket ID's encryption key. Keep the app's generated password/configuration intact and back up the app data.
- Analytics and automatic version checks are disabled.
- The configured `APP_URL` is `https://$DEVICE_DOMAIN_NAME:1411`. Pocket ID passkeys require HTTPS and the exact same URL must be used consistently. Umbrel supports HTTPS app access; if you use a different hostname for remote access, configure a matching HTTPS reverse-proxy URL before creating passkeys or OIDC clients.
- This is a community package, not an officially supported Pocket ID or Umbrel release.

## Upstream documentation

- https://pocket-id.org/docs/setup/installation
- https://pocket-id.org/docs/configuration/environment-variables
- https://pocket-id.org/docs/setup/reverse-proxy
