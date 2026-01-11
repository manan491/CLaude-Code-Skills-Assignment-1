# Prayer Times Reference

## API Source

Use Al Adhan API for accurate prayer times:
- Website: https://aladhan.com/prayer-times-api
- Endpoint: `http://api.aladhan.com/v1/timingsByCity`

## API Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| city | City name | Lahore |
| country | Country name | Pakistan |
| method | Calculation method | 1 (University of Islamic Sciences, Karachi) |

## Example Request

```
GET http://api.aladhan.com/v1/timingsByCity?city=Lahore&country=Pakistan&method=1
```

## Pakistani Cities Coordinates

| City | Latitude | Longitude |
|------|----------|-----------|
| Lahore | 31.5204 | 74.3587 |
| Karachi | 24.8607 | 67.0011 |
| Islamabad | 33.6844 | 73.0479 |
| Rawalpindi | 33.5651 | 73.0169 |
| Faisalabad | 31.4504 | 73.1350 |
| Multan | 30.1575 | 71.5249 |
| Peshawar | 34.0151 | 71.5249 |
| Quetta | 30.1798 | 66.9750 |

## Calculation Methods for Pakistan

- **Method 1**: University of Islamic Sciences, Karachi (recommended)
- **Method 2**: Islamic Society of North America
- **Method 4**: Umm Al-Qura University, Makkah

## Typical Prayer Time Ranges (Winter - January)

| City | Fajr | Zuhr | Asr | Maghrib | Isha |
|------|------|------|-----|---------|------|
| Lahore | 5:30-5:45 | 12:25-12:35 | 3:30-3:45 | 5:40-5:50 | 7:00-7:10 |
| Karachi | 5:40-5:55 | 12:35-12:45 | 3:40-3:55 | 5:55-6:05 | 7:10-7:20 |
| Islamabad | 5:25-5:40 | 12:20-12:30 | 3:20-3:35 | 5:35-5:45 | 6:55-7:05 |

## Notes

- Times shift ~1-2 minutes daily
- Always verify with current API data
- Ramadan times differ significantly
- Summer times are 1-2 hours earlier for Fajr, later for Maghrib/Isha
