---
name: planning-sky-photography
description: Use when the user plans a photo shoot or a night out under the sky with the Open Ephemeris Sky connector, such as golden hour portraits, blue hour cityscapes, Milky Way photos, moonrise shots or eclipse viewing. Turns tool results into a clear plan with times, directions and the best date.
---

# Planning a sky photo or viewing session

## Golden and blue hour

- Call `sky_light` for the place and date. It returns the morning and evening golden and blue hour windows, sunrise, sunset and the three twilights.
- Give the windows the user asked about, with start and end times. If they did not say morning or evening, give both.
- Say which direction the Sun rises or sets (from `sky_rise_set`) so they can frame the shot.

## Milky Way

- Call `sky_milky_way` over the range the user is considering (a weekend, a month). It returns, per night, the window when the Galactic Centre is up while the sky is truly dark (no Sun, no Moon), its peak altitude and direction, and the Moon's lit fraction.
- Recommend the night with the longest window and the highest peak. Give the start and end times and where to point the camera.
- If no night in the range works, say why (the core is below the horizon in that season, or the Moon is up all night) and give the next good dates.

## The Moon

- For a moonrise or moonset shot, use `sky_rise_set` for the time and direction and `sky_moon` for the phase and lit fraction.
- Confirm timing with the tool result rather than stating it as a rule.

## Eclipses

- Call `sky_eclipse` with the place. It returns the next eclipse visible from there, how much of the Sun is covered, where the Sun is in the sky, and for a total or annular eclipse how far the place is from the path.
- Remind the user that watching a partial solar eclipse needs certified eclipse glasses or a solar filter.

## Hand over a short plan

End with a short plan: the date, the time window, the direction to face, and the Moon's phase. Mention that weather is not covered.
