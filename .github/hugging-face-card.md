---
license: cc-by-4.0
language:
- en
- hi
pretty_name: Indian Festival Dates 2027
size_categories:
- n<1K
tags:
- tabular
- india
- festivals
- holidays
- calendar
source_datasets:
- original
configs:
- config_name: "2027"
  default: true
  data_files: indian-festival-dates-2027.csv
---

# Indian Festival Dates 2027

Dates in 2027 for 50 Indian festivals, in India and in 12 cities abroad: London, Toronto, Vancouver, New York, Chicago, San Jose, Dubai, Singapore, Kuala Lumpur, Sydney, Auckland and Durban. There is one row for each festival in each place, 650 in all, as CSV and JSON.

Diwali is on Friday 29 October in New Delhi and Thursday 28 October in London. Many Indian festivals are set by the sun and moon as seen from a place, so the day in another city can be one day earlier or later than in India. In 2027 that is true of 29 of the 50 festivals. Five Muslim dates also differ between places, because communities fix the start of the month in different ways.

Diary of India is a website about India's places, people, food, crafts, traditions and festivals. The data has its own page there: https://diaryofindia.com/data/

## Columns

| Column | Meaning |
|---|---|
| `festival_id` | A short name for the festival, meant to stay the same in later years |
| `festival`, `festival_hindi` | The festival's name in English and in Hindi |
| `region` | Where in India the festival is mainly kept |
| `place_id`, `place`, `time_zone` | The place the date is for. "India" is New Delhi, except for a regional festival, which uses its home city |
| `date`, `weekday` | The day, as year-month-day, in that place |
| `date_to` | A second possible day, for a festival that follows the moon. Empty where we give one day |
| `status` | How sure the date is (below) |
| `announced_by` | For 9 of the dates that follow the moon: the list or calendar the day was read from. Empty for the rest |
| `note` | Why this date was chosen, where sources differ |

## How sure each date is

| Status | Meaning | Dates |
|---|---|---|
| `checked` | Matches Drik Panchang for this place | 455 |
| `listed` | From a published holiday list or community calendar | 26 |
| `fixed` | Fixed date: the same date in the calendar every year | 78 |
| `church` | Set by the church calendar (Western Easter) | 26 |
| `expected` | Expected: follows the moon sighting | 65 |

## How the dates are made

Most Hindu, Sikh, Jain and Buddhist festivals are worked out for each place by the rules of the panchang, the traditional Indian calendar, using the open-source library astronomy-engine. Each result is compared with Drik Panchang's page for that city. Regional festivals in India are compared with its New Delhi page. Where the two differ, the data has Drik Panchang's date, unless the row is marked `listed`.

Where a holiday list or a community calendar was followed instead, the date is marked `listed`, and the note says what kind of list it was.

Ramadan, Eid al-Fitr, Eid al-Adha, Ashura and Milad follow the moon. For 9 of these 65 dates, the day comes from a government holiday list or Singapore's Islamic calendar, named in `announced_by`. The others come from other calendars and websites, or from our own estimate of when the crescent can be seen.

Republic Day, Independence Day, Gandhi Jayanti, Jamshedi Navroz, Christmas and the opening of the Hornbill Festival have the same date every year. Good Friday and Easter follow the Western church calendar.

There is more on the method at [How the diary is made](https://diaryofindia.com/how-this-is-made/).

## Limits

- The 65 dates marked `expected` can move by a day once the moon is sighted. 49 of them give a second possible day in `date_to`.
- India has one row per festival: New Delhi's day, or the home city's for a regional festival. States can differ. This data has Holi in India on 23 March, as in the Government of India's list. Maharashtra's list and Drik Panchang have 22 March.
- `checked` means the date agrees with one outside source, Drik Panchang.
- Communities can keep different days. Parsi New Year here is the Shahenshahi date.
- Some of these days, such as Ashura and Good Friday, are days of mourning or fasting.
- A public holiday can be on another day. Singapore's Deepavali holiday is 28 October, and Lakshmi Puja there is 29 October.
- The dates come with no guarantee. Look at your own government's list before you book leave.

## Versions

| Version | Date | What changed |
|---|---|---|
| 2027.1 | 31 Dec 2026 | First release: 650 dates |
| 2027.2 | 31 Dec 2026 | New column `announced_by`. No date changed |

## Use it

```python
from datasets import load_dataset
dates = load_dataset("diaryofindia/indian-festival-dates", "2027", split="train").to_pandas()
print(dates[dates.festival_id == "diwali"][["place", "date", "status"]])
```

Hugging Face calls a single table "train". The data has no splits.

## Cite it

Diary of India (2026). *Indian Festival Dates 2027*, version 2027.2. https://diaryofindia.com/data/

```bibtex
@misc{diaryofindia2027,
  author = {{Diary of India}},
  title = {Indian Festival Dates 2027},
  year = {2026},
  version = {2027.2},
  url = {https://diaryofindia.com/data/}
}
```

## Licence

[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). You may copy, change and use the data, also in paid work, if you credit Diary of India with a link, link to this licence, and say what you changed. The licence does not cover the Diary of India name and logo.

## Corrections

If a date is wrong for your city, [open an issue on GitHub](https://github.com/diaryofindia/indian-festival-dates/issues/new/choose) with the place, the festival and your source. The files are kept there, and each change gets a new version.
