---
name: places-dates-and-timezones
description: Use before any Open Ephemeris Sky call that needs a place, a date or a clock time. Covers turning place names into coordinates, choosing the right place when a name is ambiguous, and giving every time a time zone.
---

# Places, dates and time zones

## Places

- Resolve every place name with `location_search` before calling a sky tool. Do not type coordinates from memory.
- If the search returns several matches (Springfield, Portland, a park with many trailheads), pick the one the user clearly means from context, or ask in one short question.
- Latitude and longitude are decimal degrees, north and east positive. West longitudes are negative.
- For a national park or a viewpoint, use the specific spot the user names (a trailhead, an arch, a beach) when the search finds it. Sunrise over a canyon rim and in the town nearby can differ by minutes.

## Dates

- "Tonight", "this Saturday", "next weekend" mean dates in the user's place, not in UTC. Work out the calendar date before the call.
- A night belongs to the evening it starts. "Saturday night" starts on Saturday's date.

## Times and time zones

- Every clock time needs a zone. Pass a local time as written, with the IANA zone of the place in the `timezone` argument (for example `America/Denver`). Do not convert to UTC yourself.
- If you do not know the zone, call `timezone_resolve` with the coordinates.
- Give answers in the local time of the place, and say which zone it is. If the user asked about a trip somewhere else, say the times are local to the destination.
