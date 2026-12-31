# Indian Festival Dates 2027, by Diary of India

50 festivals in 13 places: India and 12 cities abroad. 650 dates, each with how sure it is.

Published by [Diary of India](https://diaryofindia.com/). The same dates are on the site's [festival pages](https://diaryofindia.com/festivals/).

## Files

| File | What |
|---|---|
| `data/indian-festival-dates-2027.csv` | One row per festival and place. Opens in any spreadsheet. |
| `data/indian-festival-dates-2027.json` | The same rows, with the places and what each status means. |

## Columns

| Column | Meaning |
|---|---|
| `festival_id` | A short name that stays the same every year |
| `festival`, `festival_hindi` | The festival's name in English and in Hindi |
| `region` | Where in India the festival is mainly kept |
| `place_id`, `place`, `time_zone` | The place the date is for. "India" is New Delhi, except for a regional festival, which uses its home city |
| `date`, `weekday` | The day, as year-month-day, in that place |
| `date_to` | A second possible day, where a festival follows the sighting of the moon |
| `status` | How sure the date is (below) |
| `note` | Why this date was chosen, where sources differ |

## How sure each date is

| Status | Meaning | Dates |
|---|---|---|
| `checked` | Matches Drik Panchang for this place | 455 |
| `listed` | From a published holiday list or community calendar | 26 |
| `fixed` | Fixed date: the same date in the calendar every year | 78 |
| `church` | Set by the church calendar (Western Easter) | 26 |
| `expected` | Expected: follows the moon sighting | 65 |

Dates marked `expected` follow the sighting of the moon and can move by a day. They are never final until the day is announced.

A festival can fall on different days in different cities, because the day is counted from the sun and moon as seen from each place.
A public holiday can also fall on another day than the festival: check your own government's list before booking leave.

## Licence

[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). You may copy, change and use these dates, also in paid work,
if you give credit: **Diary of India (diaryofindia.com)**, with a link.

The licence covers the dates in these files. The printed calendar's design, the site's pictures and the Diary of India name and logo are not part of it.

## Corrections

Found a date that is wrong for your city? [Open an issue](https://github.com/diaryofindia/indian-festival-dates/issues/new/choose) or [tell the diary](https://diaryofindia.com/ask/?kind=wrong), with the place, the festival and your source.
