# Changelog

## 1.2.0

- Based on the Familienhub image `ghcr.io/brottuetchen/familienhub:1.2.0`.
- New in Familienhub: plugin cards with a switch and a moving picture (for example a camera), photos that open large inside the app, a menu at the bottom on upright tablets, and a Today screen that refreshes itself every five minutes.
- Fixed: photos on a card were cut to a flat strip, swipeable cards could not be pulled with the mouse, and the weather was missing on Today. Full list: https://github.com/Brottuetchen/familienhub/blob/main/CHANGELOG.md
- No database changes since 1.1.1.

## 1.1.1

- Based on the Familienhub image `ghcr.io/brottuetchen/familienhub:1.1.1`.
- The web app no longer loads fonts from Google; emojis and other scripts come from the hub.
- Fixed: a named list for someone else showed an error although it was created, the profile mentioned Authentik on hubs without it, and the browser's back button did nothing after opening the app from a notification or a sign-in.
- No database changes since 1.1.0.

## 1.1.0

- Based on the Familienhub image `ghcr.io/brottuetchen/familienhub:1.1.0`.
- **Familienhub in the Home Assistant sidebar.** After updating, turn on **Show in sidebar** on the add-on page. All Home Assistant users see the entry, not only admins. You sign in to Familienhub once inside the panel. Port 8000 stays available for the Android/iOS app and other browsers.
- New in Familienhub since 1.0.0-beta.3: faster opening, a settings screen of its own, named lists, hiding unused areas, resetting forgotten passwords, access keys with limited rights, plugins with their own pages, and two more plugins in the store (Recap and Advent calendar, both in German). Full list: https://github.com/Brottuetchen/familienhub/blob/main/CHANGELOG.md
- The database migrates on start. Make a Home Assistant backup of the add-on before updating.

## 1.0.0-beta.3

- Based on the Familienhub image `ghcr.io/brottuetchen/familienhub:1.0.0-beta.3`.
- New in Familienhub: seven official plugins in the store (Immich, WebUntis, screen time, DWD warnings and pollen, departures, Grocy, Tandoor) and more plugin extension points. Fixed: a server freeze under load, creating a person with capital letters in the username. Full list: https://github.com/Brottuetchen/familienhub/blob/main/CHANGELOG.md
- The database migrates on start. Make a Home Assistant backup of the add-on before updating.

## 1.0.0-beta.2

- Based on the Familienhub image `ghcr.io/brottuetchen/familienhub:1.0.0-beta.2`.
- New in Familienhub: plugin and theme store, customisable Today screen, backup and restore, update notice, recipe import from a link, kids mode (stars and rewards), birthdays, timetable for children, template lists, voice assistant via Home Assistant Assist. Full list: https://github.com/Brottuetchen/familienhub/blob/main/CHANGELOG.md
- The database migrates on start. Make a Home Assistant backup of the add-on before updating.

## 1.0.0-beta.1

- First release of the add-on, based on the Familienhub image `ghcr.io/brottuetchen/familienhub:1.0.0-beta.1`.
- SQLite database, generated secret key and Web Push keys are kept in `/data`.
- Options: time zone, log level, setup code, secure cookies, public address, CORS, disabled plugins, OIDC.
