# station.blood

A live departure board for any Indian Railways station, in one Blood file. Red dot-matrix on black, station search as you type, a board that refreshes itself every 60 seconds, the trains running between any two stations, and a tracking page for any train. All the data comes from the [RailCore](https://railcore.tech) API.

One file, standard library only, plus `curl`. The key is read at run time and is never stored in the file.

## What you need

- **Blood** (pre-alpha). Install it with:

  ```sh
  curl -fsSL https://blood-lang.org/install.sh | sh
  export PATH="$HOME/.blood/bin:$PATH"
  ```

  Prebuilt toolchains exist for macOS arm64, Linux x86_64 and Linux arm64. Compiling needs Clang 16 or newer (on macOS: `xcode-select --install`).
- **curl** on your PATH. The server shells out to curl for each API call.
- **A RailCore key.** Sign up at [railcore.tech](https://railcore.tech), verify your email, then create a key with the `live:read` scope in Dashboard > Developer > API keys. The free plan needs no card. Docs: [railcore.tech/docs](https://railcore.tech/docs).

## Run it

```sh
export RAILCORE_KEY=rk_live_your_key_here
blood run station.blood
```

Then open <http://127.0.0.1:8787>.

If you would rather not put the key in your shell, write it to `~/.railcore.key` and skip the export. The server checks `RAILCORE_KEY` first, then that file.

```sh
printf '%s\n' 'rk_live_your_key_here' > ~/.railcore.key
chmod 600 ~/.railcore.key
```

## Using it

- Type a station name or code (`howrah`, `SDAH`, `KGP`) and matching stations appear under the box as you type. Arrow keys move, Enter opens the highlighted one, or open a board directly: `http://127.0.0.1:8787/?station=SDAH`
- The window is 4 hours by default; the link in the footer switches it to 8. `?station=SDAH&hours=8` also works. Any other value falls back to 4.
- **FIND TRAINS** takes a From and a To and lists what runs between them on a date, today by default.
- Click any train, on a board or in a find list, to see its run: the stations it has passed, the one it is at, and everything ahead with ETD and platform, plus progress, speed and ETA at the destination.
- A list longer than the board shows gets a **SHOW ALL** link that renders the whole list on a URL of its own.
- The board refreshes every 60 seconds and pauses while the search box has focus. Answers are cached for 45 seconds per station, per pair and per train, and 10 minutes per search, so a refresh does not spend a lookup.

Routes: `/` and `/board` for the board, `/suggest?q=` for the type-ahead list, `/find?from=&to=&date=` for trains between stations, `/train?no=` for one train's run. Add `all=1` to a board or find URL for the full list.

## RailCore endpoints it calls

Four, all `GET`, all with the key in an `X-RailCore-Key` header:

- `https://ir.railcore.tech/v1/stations/search?q=<query>&limit=<n>` - station lookup
- `https://ir.railcore.tech/v1/stations/<CODE>/live?window_hours=<n>` - the station board
- `https://ir.railcore.tech/v1/routes/trains?from=<A>&to=<B>&date=<YYYY-MM-DD>` - trains between two stations
- `https://ir.railcore.tech/v1/trains/<number>/live` - one train's run, every stop with its times

Nothing else leaves your machine.

## The free plan, and what breaks first

RailCore Free is 500 requests a month, 100 a day and 60 a minute. Only successful responses count, and failed requests are free.

Two things worth knowing before you share the link:

- **The budget is per account, not per key**, and it is shared with everyone who opens the page. A second key does not reset anything. Ten people refreshing a board can use up a day's 100 in an hour.
- **Free is for evaluation and personal projects.** A public site with real users is outside those terms. RailCore gives students and open-source projects Starter free for six months (40,000 requests a month, no daily cap): email [billing@railcore.tech](mailto:billing@railcore.tech) with a college address or a link to your public repo.

When the day's requests run out, the board shows "Daily rate limit exceeded" until midnight. That message comes from RailCore, not from this file.

## Tests

The bottom of the file has its own `test` blocks for the parsers, the ranking and the pages.

## Licence

MIT. See [LICENSE](LICENSE).
