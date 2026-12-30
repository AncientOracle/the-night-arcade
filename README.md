# The Night Arcade

*Vibe-coded with Claude.*

A lofi web radio set beside a night photograph of a vaulted stone arcade. The hanging lamps glow amber and flicker, fog rolls over the wet cobblestones and a fine drizzle falls, while a soft glass console plays lofi and chill stations. The console shows the station, where it comes from, the time, tonight's moon phase and, if you allow it, your own sunrise, sunset and weather.

Press play, step through stations with the arrows or tap a station's name. The Optics menu at the top right picks Mobile, Tablet, E-ink or Desktop and closes itself once you choose. The set picks one from the screen and remembers your choice. On a landscape screen the photo sits on the left with the console beside it; held upright, the console docks under the photo. E-ink shows the photo still, in black and white, with nothing moving.

## Stations

Each was heard playing in a browser on 30 December 2026.

| Station | Home | Sound |
|---|---|---|
| Code Radio (freeCodeCamp) | Plano, Texas, United States | Jazzy beats for coding |
| Hunter.FM Lo-Fi | Brazil | Lofi hip hop around the clock |
| Kalizo Radio Lo-fi | France | Relax and study beats |
| Radio Isla Negra, Slowbeat | Chile | Slow beats and downtempo |
| ISEKOI Radio, Chill Zone | France | Warm, steady chill electronica |

Stations belong to their broadcasters. The radio only points your browser at each station's own public stream; nothing is relayed or recorded. A station whose own terms bar outside players is left off. Streams can move or close; edit the `stations` list in the `CFG` line at the top of the script in `index.html` to change them.

## Sunrise, sunset and weather

Tap **Show sunrise, sunset and weather here** and allow location. Your browser gives the radio a rough position (rounded to about a kilometre), which goes only to the free [Open-Meteo](https://open-meteo.com/) forecast service; nothing is stored anywhere but your own browser, which remembers that you said yes. Say no and the radio simply leaves the weather out. Temperatures show in °F where the browser's language is set to the US, °C elsewhere.

## Use it

Open `index.html` in a browser, or host the folder on GitHub Pages.

- Streams must be `https://`. Browsers block `http://` audio on a secure page.
- On iPhone and iPad, use the side buttons for volume.

## Credits

Backdrop photo: Citizen of the World.

## Licence

MIT, © 2026 Cosmopolite.
