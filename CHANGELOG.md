# Changelog

What changed in each release, in plain words. The newest is at the top.

## 0.3.3 (December 2026)

- **Missed trips now look missed.** A drive that happened while Home Assistant wasn't watching shows "missed · by 19:06" in the list, as on Android and in Home Assistant. Its page explains that the distance comes from the odometer and the time is only roughly known, and no longer shows a made-up drive time.
- **Enter saves a new trip type.** Typing a new type under "Other…" and pressing Enter (or Done on the iPhone keyboard) now saves it. Before, it quietly closed the box and threw the name away.
- **"Parked before", not "Parked after".** The parking figure on a trip's page is the time the car stood before that trip, so it now says so.
- **No more endless grey page at sign-in.** If Home Assistant doesn't answer the sign-in within 15 seconds, the app now says so and lets you try again.
- **Your first tap after holding a trip always counts.** After holding a trip to pick its type, the first tap on the list of types could be ignored on some phones.
- **Figures fit on small screens.** On narrow phones, or with larger text, amounts such as "£1,234.56" and labels such as "Range at 100%" are no longer cut off.
- **Easier with a keyboard.** The Escape key closes the pop-up lists and the trip page, and trip rows can be opened with Tab and Enter.

## 0.3.2 (December 2026)

- **No more stuck connection.** If Home Assistant doesn't answer within 30 seconds, the app now drops that connection and opens a fresh one on your next tap, instead of waiting on the dead one again and again.
- **Fewer false "connection lost" messages.** When an old connection closes late, it no longer cancels what the app is loading over the new one.
- **Tests run again.** A new version of a Bluetooth library broke the test kit, so the tests stay on the older version for now. This doesn't affect the app itself.

## 0.3.1 (December 2026)

- **Safer sign-in.** The check that makes sure a login really came from this page now uses a proper random number.
- **Ready for the Marketplace.** The app now says what it is for (cars), and the install steps start with Settings › Marketplace on Home Assistant 2026.11 and later.
