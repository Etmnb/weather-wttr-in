# 🌤️ weather-wttr-in

> Free weather data via [wttr.in](https://wttr.in) — no registration, no API key required.

[![ClawHub](https://img.shields.io/badge/ClawHub-Install-blue)](https://clawhub.ai/etmnb/weather-wttr-in)
[![License](https://img.shields.io/badge/license-MIT--0-green)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/)

---

## ✨ Features

- ✅ **No API Key Required** — 完全免费，无需注册
- ✅ **3-Day Forecast** — 3 天天气预报
- ✅ **Hourly Breakdown** — 每小时天气详情
- ✅ **Chinese Language Support** — 支持中文输出
- ✅ **Cross-Platform** — Windows / macOS / Linux 全支持
- ✅ **Zero Dependencies** — 仅需 Python 3.6+ 标准库
- ✅ **Multi-Location** — 支持城市名、GPS 坐标、IP 自动定位

## 🚀 Quick Start

### Install via ClawHub (Recommended)

```bash
clawhub install weather-wttr-in
```

### Manual Install

```bash
# Clone this repository
git clone https://github.com/Etmnb-OpenClaw-Skills/weather-wttr-in.git
cd weather-wttr-in
```

## 📖 Usage

```bash
# 当前天气 + 3 天预报 (自动 IP 定位)
python scripts/weather.py

# 指定城市
python scripts/weather.py Beijing
python scripts/weather.py "New York"
python scripts/weather.py Tokyo

# GPS 坐标
python scripts/weather.py "35.31,113.87"

# 仅显示天气预报 (--today 显示每日摘要)
python scripts/weather.py Beijing --today

# JSON 格式输出 (适合程序调用)
python scripts/weather.py Beijing --json

# 中文语言输出
python scripts/weather.py Beijing --lang=zh
```

## 🌐 Supported Location Formats

| Type | Format | Example |
|------|--------|---------|
| City name | Text | `Beijing`, `Tokyo`, `London` |
| GPS coordinates | `lat,lon` | `"35.31,113.87"` |
| IP address | IPv4/IPv6 | `"8.8.8.8"` |
| Airport code | IATA | `"PEK"` |

## 💡 Example Output

```
📍 Nanjing, Jiangsu, China

🌡️ 实况: 24°C  体感: 24°C  Sunny
💧 湿度: 36%  💨 风: WNW 3级 11km/h
👁️ 能见度: 10km  ☁️ 云量: 25%

📅 2026-04-04 | 13°C ~ 24°C | Sunny → Clear
  ☀️ UV: 7 | 🌅 日出: 05:50 AM  日落: 06:26 PM
```

## 📋 Requirements

| Requirement | Details |
|-------------|---------|
| Python | 3.6+ (stdlib only) |
| Modules | `urllib`, `json`, `sys` (all built-in) |
| OS | Windows / macOS / Linux |
| API Key | **None required** |

## ⚙️ Command Line Options

| Flag | Description |
|------|-------------|
| `<location>` | City name, coordinates, or leave empty for auto-detect |
| `--today` | Show daily forecast summary only |
| `--json` | Output raw JSON for programmatic use |
| `--lang=zh` | Output descriptions in Chinese |

## 📊 Output Format

### Current Weather
- Temperature, feels like
- Weather condition (text + icon)
- Humidity, wind direction/speed
- Visibility, cloud cover

### 3-Day Forecast
- High / low temperatures
- Weather conditions
- Sunrise / sunset times
- UV index

## 🔗 Links

- [ClawHub Page](https://clawhub.ai/etmnb/weather-wttr-in)
- [wttr.in Website](https://wttr.in)
- [OpenClaw Documentation](https://docs.openclaw.ai)

## 📝 License

[MIT-0](LICENSE) — No attribution required.

## 🙏 Acknowledgments

- [wttr.in](https://github.com/chubin/wttr.in) by Igor Chubin — the amazing free weather service that powers this skill
