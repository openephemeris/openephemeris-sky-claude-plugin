# Open Ephemeris Sky plugin for Claude

This plugin adds four skills that make Claude accurate when it uses the
[Open Ephemeris Sky](https://openephemeris.com/sky) connector. Open Ephemeris Sky computes the real sky from the
NASA JPL DE440 ephemeris (sub-arcsecond precision): sunrise and sunset, golden and blue hour, twilight, moonrise and
the Moon's phase, the planets you can see, the Milky Way core, eclipses and solunar fishing and hunting times, for any
place and date, in the place's local time zone.

## What is in the bundle

| Piece | What it does |
|---|---|
| `.mcp.json` | Connects to the hosted server `https://mcp.openephemeris.com/sky`, the same server as the Open Ephemeris Sky connector. Sign-in is OAuth in the browser. There are no keys to paste. |
| `skills/choosing-sky-tools` | Which Sky tool answers which question, and how to ask for a whole week or month in one call. |
| `skills/places-dates-and-timezones` | Turn place names into coordinates with `location_search`, pick the right date for "tonight", and give every time a time zone. |
| `skills/ground-sky-answers-in-tool-results` | Every time, direction and percentage comes from a tool result, never a rule of thumb. Also says what the connector does not cover (weather, light pollution, astrology). |
| `skills/planning-sky-photography` | Turn results into a plan for golden hour, blue hour, Milky Way, moonrise and eclipse photos: the best date, the time window and where to point. |

## Example questions

- "When is golden hour and blue hour this Saturday at Arches National Park?"
- "What planets can I see tonight from London, and where should I look?"
- "Best night this month to photograph the Milky Way core from Joshua Tree?"
- "Will I see the next solar eclipse from Madrid, and how far am I from totality?"
- "What is the Moon's phase tonight in Sydney, and when does it rise?"

## Before you use it

- You need a free Open Ephemeris account. The first sign-in creates it. New accounts get starter credits that do not expire.
- Each tool call uses a few credits (1 to 4 for most questions). When credits run out, the tool returns a clear message with a link, and the skills tell Claude to pass it on.
- Astronomy only. No weather forecasts and no astrology.

## Data and privacy

The place you ask about (latitude and longitude) is sent to the Open Ephemeris API only to compute the answer, and it
is not stored. No other services are contacted. The API keeps usage metadata (which tool, when, how many credits).
Full detail: <https://openephemeris.com/privacy>. Support: support@openephemeris.com.

## Install

Add the plugin from the Claude directory (Customize > Plugins) and connect the Open Ephemeris Sky connector when prompted.

To try it locally in Claude Code, clone this repository and run `claude --plugin-dir ./openephemeris-sky-claude-plugin`.

## Licence

MIT. See `LICENSE`.
