---
name: choosing-sky-tools
description: Use whenever the Open Ephemeris Sky connector is available and the user asks about sunrise, sunset, golden or blue hour, twilight, darkness, the Moon, planets, stars rising, the Milky Way, eclipses or solunar fishing and hunting times. Maps each kind of question to the right Sky tool.
---

# Choosing the right Open Ephemeris Sky tool

Almost every Sky tool needs a place as latitude and longitude. Resolve a place name with `location_search` first, then call the tool below.

| The user asks | Tool |
|---|---|
| "What's in the sky tonight", "what planets can I see", "is Jupiter up" | `sky_tonight` |
| "When is golden hour", "blue hour on Saturday", "when does it get dark", sunrise, sunset, twilight | `sky_light` |
| "When does Sirius rise", "when does the Moon set Friday", "how high does Saturn get" | `sky_rise_set` |
| "Where will the Moon be at 9 pm", "which direction does Jupiter rise", a body's path across the sky | `sky_track` |
| "Can I see the Milky Way core tonight", "best night this month for Milky Way photos" | `sky_milky_way` |
| "Will I see the next eclipse from here", "how much of the Sun will be covered" | `sky_eclipse` |
| "What's the Moon's phase", "is it a supermoon", "can I see the first crescent" | `sky_moon` (set `crescent` and give a place for crescent visibility) |
| To see the Moon right now as a picture | `explore_moon_phase` (no arguments needed) |
| "When should I fish this weekend", "best hunting times", a solunar table | `sky_solunar` |
| A place name to coordinates | `location_search` |
| The time zone of a place | `timezone_resolve` |
| How many credits are left | `account_usage` |

## Ranges, not single calls

`sky_light`, `sky_rise_set`, `sky_milky_way` and `sky_solunar` take a date range. For "this week" or "this month", make one call over the whole range rather than one call per day. It is faster and uses fewer credits.

## Combine when the question has two parts

"What is the Moon's phase tonight and when does it rise" needs `sky_moon` for the phase and `sky_rise_set` (or `sky_light`, which includes moonrise) for the time.
