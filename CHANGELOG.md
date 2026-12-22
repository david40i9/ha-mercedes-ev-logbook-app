# Changelog

What changed in each release, in plain words. The newest is at the top.

## 0.3.2 (December 2026)

- **No more stuck connection.** If Home Assistant doesn't answer within 30 seconds, the app now drops that connection and opens a fresh one on your next tap, instead of waiting on the dead one again and again.
- **Fewer false "connection lost" messages.** When an old connection closes late, it no longer cancels what the app is loading over the new one.
- **Tests run again.** A new version of a Bluetooth library broke the test kit, so the tests stay on the older version for now. This doesn't affect the app itself.

## 0.3.1 (December 2026)

- **Safer sign-in.** The check that makes sure a login really came from this page now uses a proper random number.
- **Ready for the Marketplace.** The app now says what it is for (cars), and the install steps start with Settings › Marketplace on Home Assistant 2026.11 and later.
