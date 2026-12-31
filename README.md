# Indian Festival Dates 2027, by Diary of India

50 festivals in 13 places: India and 12 cities abroad. 650 dates, each with how sure it is.

Published by [Diary of India](https://diaryofindia.com/). The data has its own page on the site, with the same two files: [open data](https://diaryofindia.com/data/). The festivals that have a page there show the same dates.

## Files

| File | What |
|---|---|
| `indian-festival-dates-2027.csv` | One row per festival and place. Opens in any spreadsheet. |
| `indian-festival-dates-2027.json` | The same rows, with the places and what each status means. |

## Columns

| Column | Meaning |
|---|---|
| `festival_id` | A short name for the festival, meant to stay the same in later years |
| `festival`, `festival_hindi` | The festival's name in English and in Hindi |
| `region` | Where in India the festival is mainly kept |
| `place_id`, `place`, `time_zone` | The place the date is for. "India" is New Delhi, except for a regional festival, which uses its home city |
| `date`, `weekday` | The day, as year-month-day, in that place |
| `date_to` | A second possible day, for a festival that follows the sighting of the moon. Empty where the sources give one day |
| `status` | How sure the date is (below) |
| `announced_by` | For a date that follows the moon: whose published list or calendar the day was read from, where there is one |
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

## How the dates are made

1. Most days (the Hindu, Sikh, Jain and Buddhist festivals) are worked out for each place by the rules of the panchang, the traditional Indian calendar: the lunar day at the right time of day,
   or the sun's entry into a sign, as seen from that place and in its time zone. The astronomy comes from the open-source library astronomy-engine.
2. Each result is compared with Drik Panchang's page for the same place. A date that matches is `checked`.
3. Where a holiday list or a community calendar was chosen over the panchang, the date is marked `listed`. Either way, the `note` says what the other source has.
4. Ramadan, Eid al-Fitr, Eid al-Adha, Ashura and Milad are not worked out per city. They are taken from a published list where one exists (named in `announced_by`), otherwise from other calendars or our own reading of the moon, with a second day where the sources leave room. They are always `expected`.
5. National days are `fixed`. Good Friday and Easter follow the church calendar.

More on the method: [How the diary is made](https://diaryofindia.com/how-this-is-made/).

## Use it

Python:

```python
import pandas as pd
dates = pd.read_csv("https://raw.githubusercontent.com/diaryofindia/indian-festival-dates/main/data/indian-festival-dates-2027.csv", parse_dates=["date", "date_to"])
print(dates[(dates.festival_id == "diwali")][["place", "date", "status"]])
```

The same files are on [Kaggle](https://www.kaggle.com/datasets/diaryofindia/indian-festival-dates-2027). A printable calendar with these dates, for each of the 13 places, is [free here](https://diaryofindia.gumroad.com/l/calendar-2027).

## Versions

| Version | Date | What changed |
|---|---|---|
| 2027.1 | 31 Dec 2026 | First release: 650 dates |
| 2027.2 | 31 Dec 2026 | New column `announced_by`. No date changed |

Rows are grouped by festival, not sorted by date. The files are UTF-8. When a date changes, the files get a new version here and the reason goes in the `note`.

## Licence

[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). You may copy, change and use these dates, also in paid work,
if you give credit: **Diary of India (diaryofindia.com)**, with a link.

The licence covers the dates in these files. The printed calendar's design, the site's pictures and the Diary of India name and logo are not part of it.

## Corrections

Found a date that is wrong for your city? [Open an issue](https://github.com/diaryofindia/indian-festival-dates/issues/new/choose) or [tell the diary](https://diaryofindia.com/ask/?kind=wrong), with the place, the festival and your source.
