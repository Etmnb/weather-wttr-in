---
name: weather-wttr.in
description: Get weather data using wttr.in free service. Triggers on: weather, forecast, temperature, rain, UV, humidity, wind. Free, no API key required.
---

# weather-wttr.in

Free weather service via [wttr.in](https://wttr.in). No registration, no API key.

## Overview

This skill provides comprehensive weather data retrieval using the wttr.in service:

- **Current weather**: Temperature, feels-like, humidity, wind, UV index, visibility, pressure, cloud cover, precipitation
- **3-day forecast**: Daily high/low temperatures, UV index, sun hours, snow accumulation
- **Hourly forecast**: 8 time slots per day (0:00, 3:00, 6:00, 9:00, 12:00, 15:00, 18:00, 21:00) with detailed conditions and probability data
- **Astronomy data**: Sunrise, sunset, moon phase, moon illumination, moonrise, moonset
- **Location info**: City name, region, country, coordinates, population
- **Weather codes**: 46 weather condition codes with descriptions

## Features

- **Free**: No API key, no registration, no rate limits (be reasonable)
- **Global**: Supports any city, GPS coordinates, or airport code
- **Multilingual**: Add `&lang=zh` for Chinese descriptions in `lang_zh` field
- **Flexible output**: JSON (`format=j1`), one-line (`format=3`), or custom format
- **Automatic fallback**: City name fails -> GPS coordinates

## Call Method

```bash
curl.exe -s "https://wttr.in/{location}?format=j1&lang=zh" --max-time 15
```

## Location Priority

1. English city name (recommended): `/Xinxiang`
2. GPS coordinates (fallback): `/35.31,113.87`
3. Airport code (only when user specifies): `/NNY`

## JSON Structure (format=j1)

### current_condition

| Field | Description | Example |
|-------|-------------|---------|
| `temp_C` | Temperature (C) | "22" |
| `temp_F` | Temperature (F) | "72" |
| `FeelsLikeC` | Feels like (C) | "24" |
| `FeelsLikeF` | Feels like (F) | "76" |
| `humidity` | Humidity (%) | "50" |
| `weatherDesc[0].value` | Description (EN) | "Sunny" |
| `lang_zh[0].value` | Description (ZH, requires `&lang=zh`) | "ZT" |
| `weatherCode` | Weather code | "113" |
| `windspeedKmph` | Wind speed (km/h) | "24" |
| `windspeedMiles` | Wind speed (mph) | "15" |
| `winddir16Point` | Wind direction (16-point) | "WSW" |
| `winddirDegree` | Wind direction (degrees) | "237" |
| `uvIndex` | UV index | "5" |
| `visibility` | Visibility (km) | "10" |
| `visibilityMiles` | Visibility (miles) | "6" |
| `pressure` | Pressure (hPa) | "1007" |
| `pressureInches` | Pressure (inHg) | "30" |
| `cloudcover` | Cloud cover (%) | "0" |
| `precipMM` | Precipitation (mm) | "0.0" |
| `precipInches` | Precipitation (inches) | "0.0" |
| `observation_time` | Observation time (UTC) | "03:22 AM" |
| `localObsDateTime` | Local observation time | "2026-04-03 11:22 AM" |

### nearest_area

| Field | Description | Example |
|-------|-------------|---------|
| `areaName[0].value` | City name | "Xinxiang" |
| `region[0].value` | Region/State | "Henan" |
| `country[0].value` | Country | "China" |
| `latitude` | Latitude | "35.309" |
| `longitude` | Longitude | "113.867" |
| `population` | Population | "743601" |

### weather[i] (3 days, i=0/1/2)

| Field | Description | Example |
|-------|-------------|---------|
| `date` | Date | "2026-04-03" |
| `maxtempC` | Max temp (C) | "29" |
| `maxtempF` | Max temp (F) | "83" |
| `mintempC` | Min temp (C) | "14" |
| `mintempF` | Min temp (F) | "57" |
| `avgtempC` | Avg temp (C) | "19" |
| `avgtempF` | Avg temp (F) | "67" |
| `uvIndex` | Daily UV index | "1" |
| `sunHour` | Sun hours | "12.0" |
| `totalSnow_cm` | Total snow (cm) | "0.0" |

### weather[i].astronomy[0]

| Field | Description | Example |
|-------|-------------|---------|
| `sunrise` | Sunrise | "06:09 AM" |
| `sunset` | Sunset | "06:47 PM" |
| `moon_phase` | Moon phase | "Waning Gibbous" |
| `moon_illumination` | Moon illumination (%) | "99" |
| `moonrise` | Moonrise | "08:08 PM" |
| `moonset` | Moonset | "06:22 AM" |

### weather[i].hourly[j] (8 slots per day)

time values: `0`=0:00, `300`=3:00, `600`=6:00, `900`=9:00, `1200`=12:00, `1500`=15:00, `1800`=18:00, `2100`=21:00

| Field | Description |
|-------|-------------|
| `tempC` / `tempF` | Temperature |
| `FeelsLikeC` / `FeelsLikeF` | Feels like temperature |
| `HeatIndexC` / `HeatIndexF` | Heat index |
| `WindChillC` / `WindChillF` | Wind chill |
| `DewPointC` / `DewPointF` | Dew point |
| `humidity` | Humidity (%) |
| `weatherDesc[0].value` | Description (EN) |
| `lang_zh[0].value` | Description (ZH, requires `&lang=zh`) |
| `weatherCode` | Weather code |
| `windspeedKmph` / `windspeedMiles` | Wind speed |
| `winddir16Point` | Wind direction (16-point) |
| `winddirDegree` | Wind direction (degrees) |
| `WindGustKmph` / `WindGustMiles` | Wind gust speed |
| `uvIndex` | UV index |
| `visibility` / `visibilityMiles` | Visibility |
| `pressure` / `pressureInches` | Pressure |
| `cloudcover` | Cloud cover (%) |
| `precipMM` / `precipInches` | Precipitation |
| `chanceofrain` | Rain probability (%) |
| `chanceofsnow` | Snow probability (%) |
| `chanceofthunder` | Thunder probability (%) |
| `chanceoffog` | Fog probability (%) |
| `chanceofhightemp` | High temp probability (%) |
| `chanceofovercast` | Overcast probability (%) |
| `chanceofsunshine` | Sunshine probability (%) |
| `chanceofremdry` | Dry probability (%) |
| `chanceofwindy` | Windy probability (%) |
| `chanceoffrost` | Frost probability (%) |

### request

| Field | Description |
|-------|-------------|
| `query` | Query string |
| `type` | Query type (LatLon/City) |

## Weather Code Reference

| Code | EN |
|------|-----|
| 113 | Sunny / Clear |
| 116 | Partly Cloudy |
| 119 | Cloudy |
| 122 | Overcast |
| 143 | Mist |
| 176 | Patchy rain nearby |
| 179 | Patchy snow nearby |
| 182 | Patchy sleet nearby |
| 185 | Patchy freezing drizzle nearby |
| 200 | Thundery outbreaks nearby |
| 227 | Blowing snow |
| 230 | Blizzard |
| 248 | Fog |
| 260 | Freezing fog |
| 263 | Patchy light drizzle |
| 266 | Light drizzle |
| 281 | Freezing drizzle |
| 284 | Heavy freezing drizzle |
| 293 | Patchy light rain |
| 296 | Light rain |
| 299 | Moderate rain at times |
| 302 | Moderate rain |
| 305 | Heavy rain at times |
| 308 | Heavy rain |
| 311 | Light freezing rain |
| 314 | Moderate or heavy freezing rain |
| 317 | Light sleet |
| 320 | Moderate or heavy sleet |
| 323 | Patchy light snow |
| 326 | Light snow |
| 329 | Patchy moderate snow |
| 332 | Moderate snow |
| 335 | Patchy heavy snow |
| 338 | Heavy snow |
| 350 | Ice pellets |
| 353 | Light rain shower |
| 356 | Moderate or heavy rain shower |
| 359 | Torrential rain shower |
| 362 | Light sleet shower |
| 365 | Moderate or heavy sleet shower |
| 368 | Light snow shower |
| 371 | Moderate or heavy snow shower |
| 386 | Patchy light rain with thunder |
| 389 | Moderate or heavy rain with thunder |
| 392 | Patchy light snow with thunder |
| 395 | Moderate or heavy snow with thunder |

## URL Parameters

| Param | Description |
|-------|-------------|
| `format=j1` | JSON output |
| `lang=zh` | Add Chinese description (`lang_zh` field) |
| `format=3` | One-line output (emoji + temp) |
| `?0` | Current weather only |
| `?1` | Current + today forecast |
| `?2` | Current + today + tomorrow |
| `?m` | Metric units (default) |
| `?u` | USCS units |
| `?M` | Wind speed in m/s |

## Examples

```bash
# English city name + Chinese (recommended)
curl.exe -s "https://wttr.in/Xinxiang?format=j1&lang=zh" --max-time 15

# GPS coordinates (fallback)
curl.exe -s "https://wttr.in/35.31,113.87?format=j1&lang=zh" --max-time 15

# One-line weather
curl.exe -s "https://wttr.in/Xinxiang?format=3" --max-time 15

# Custom format
curl.exe -s "https://wttr.in/Xinxiang?format=%l:+%c+%t+%h+%w" --max-time 15
```

## Error Handling

- City name returns null -> fallback to GPS coordinates
- Timeout (>15s) -> return error
- Misspelled city -> returns nearest match
