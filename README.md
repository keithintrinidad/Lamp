# Lamp — Daily Readings Journal

*"Your word is a lamp to my feet and a light to my path." — Psalm 119:105*

Lamp shows the day's Mass readings for the Caribbean calendar from [Universalis](https://universalis.com/caribbean) and gives you a quiet place to pray with them using Lectio Divina: *lectio, meditatio, oratio, contemplatio* and *actio*.

**Live app:** https://keithintrinidad.github.io/Lamp/

## Features

- **Today's readings**, with the feast or day in the Church's calendar: First Reading, Psalm, Second Reading (Sundays and solemnities), Acclamation and Gospel.
- **Lectio Divina journal** that saves automatically for each day.
- **Use selection:** select a phrase in the readings and bring it into your reflection.
- **Sunday button** to prepare for next Sunday's readings ahead of time.
- **Archive** of past reflections, searchable, plus "On this day last year".
- **Keeping your reflections** the same way as the other prayer apps: copy a day or the whole journal, save it as a text file, download a .json backup, restore it, or erase everything.
- **Fold-aware layout:** one screen with Readings / Reflect tabs on the cover screen or a phone; readings on the left and journal on the right when unfolded, on a tablet, or on desktop.
- **Low-connectivity friendly:** a cache-first service worker opens the app instantly. Today's and tomorrow's readings are saved as they load, and the menu can save the coming week for offline use.
- **Open in Universalis:** on Android, a button opens the Universalis app if you have it (otherwise the day's readings on universalis.com). It can be hidden in settings.
- Light / dark mode and an About screen.

## Privacy

Your reflections are stored only in your browser on this device (localStorage). Nothing is sent anywhere. Use the backup option to keep a copy.

## Readings

Readings are fetched in your browser from the free Universalis JSONP service for webmasters and remain © Universalis Publishing; their copyright notice and a link back are shown under each day's readings, as Universalis asks. The calendar defaults to `Caribbean` and can be changed in **Your reflections & settings**.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS and JavaScript) |
| `sw.js` | Service worker (offline app shell) |
| `manifest.webmanifest` | PWA manifest |
| `icon.svg`, `icon-192.png`, `icon-512.png` | App icons |

## Licence

Built by Claude using material provided by and under the guidance of Keith Francis.
Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Readings remain under the copyright of their owners.
