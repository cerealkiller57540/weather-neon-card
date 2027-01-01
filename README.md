<div align="center">

<img src="https://raw.githubusercontent.com/cerealkiller57540/weather-neon-card/main/images/logo.png" alt="Weather Neon Card" width="480">

**A neon weather card for Home Assistant with a live WebGL sky: rain on the glass, drifting fog, frost, falling snow, lightning, and a real moon.**

[![HACS Default][hacs-badge]][hacs-url]
[![Release][release-badge]][release-url]
[![Validate][validate-badge]][validate-url]
[![License: MIT][license-badge]][license-url]

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=cerealkiller57540&repository=weather-neon-card&category=plugin)

<img src="https://raw.githubusercontent.com/cerealkiller57540/weather-neon-card/main/images/timelapse.webp" alt="A whole year on the card in thirty-five seconds: snow, frost, wind, rain on the glass, the Death Star on May 4th, hail, a summer sunrise, fireworks, a heatwave, a thunderstorm, a bicycle crossing the moon, fog, a blood moon on Halloween, an aurora, Santa in the snow and New Year fireworks" width="640">

*One year in 35 seconds. Every scene is the real card.*

<img src="https://raw.githubusercontent.com/cerealkiller57540/weather-neon-card/main/images/scenes.jpg?v=3.13.0" alt="Weather Neon Card in eight conditions: frost on a sunny freezing day, cloudy, light rain, heavy rain, snow with frost, fog, thunderstorm at night with the moon, and a clear night with an aurora" width="900">

</div>

The card reads your `weather.*` entity and turns the condition into a scene. Rain runs down the glass and blurs what is behind it, fog drifts in layers in front of the text, frost grows from the edges when it freezes, snow falls behind the glass, and lightning branches across the sky. At night the sky goes dark and the moon shows its real phase for today. Below the scene: five forecast tiles with a min/max temperature bar, wind, and optional air-quality and pollen badges.

## 🥚 Easter eggs

<img src="https://raw.githubusercontent.com/cerealkiller57540/weather-neon-card/main/images/et.gif" alt="A bicycle silhouette crossing the full moon at night, slowed down three times" width="520">

- **Full moon, clear night**: a familiar bicycle crosses the moon once when the card appears, and again every time you tap the moon. *(Slowed down ×3 above.)*
- **New moon, clear night**: an aurora lights up the sky. Only on the five or so darkest nights of the month, never otherwise.

Both follow the real moon phase. To see them without waiting, set `fx_et_toujours: true` or `fx_aurore_toujours: true` (demo modes, not meant to stay on).

Three more come back on fixed dates, at night only (a night counts as the date of its evening, so after midnight still counts):

- **October 31 and every Friday the 13th**: a blood-red moon with a skull imprinted on the lunar seas.
- **May 4**: the moon is replaced by a battle station that is definitely not a moon.
- **Every night of December**: Santa's sleigh and his reindeer (Rudolph leading, red nose on) fly across the moon, once when the card appears and again on every tap on the moon. It takes E.T.'s place for the month.

To see them on any day: `fx_lune_rouge_toujours: true`, `fx_lune_etoile_toujours: true` (wins over the red moon if both are on) or `fx_noel_toujours: true` (demo modes, not meant to stay on). `fx_lune_dates: false` turns the date triggers off.

- **Fireworks on your holiday nights**: on each date of `fx_feu_dates` (default `07-14`, comma-separated, e.g. `07-04,11-05`) the night sky gets a fireworks show in `fx_feu_couleurs`. On December 31 it is gold, after Santa's sleigh has passed; tap the moon for another salvo. Demo: `fx_feu_toujours: true`.
- **April 1st**: the card shows an absurd forecast for three seconds, then owns up with "April fool! 🐟". Demo: `fx_avril_toujours: true`.

<img src="https://raw.githubusercontent.com/cerealkiller57540/weather-neon-card/main/images/death-star.jpg" alt="The moon replaced by the Death Star above a clear night sky" width="520">

## ✨ Features

- **A live WebGL sky and glass effects**, with a canvas fallback when WebGL is not available.
- **Animated neon SVG icons**, and an accent colour that follows the condition.
- **Forecast tiles**, daily or hourly, through `weather.get_forecasts`, with a min/max bar coloured by temperature.
- **Day and night from the sun**, not from the provider's fixed time slots, optionally refined by a light sensor (`lux_entity`).
- **Weather warnings** (`alert_entity`, e.g. a Météo-France vigilance sensor) and **Atmo France** air-quality and pollen badges.
- **Heva or Hulk, the pixel-art cats**, pop out of the forecast divider from time to time (one of the two at random, or the one you pick) and react to the weather: sunglasses in the sun, a drifting cloud, half-closed eyes when overcast, a swaying umbrella in the rain, a flashing bolt and panic in storms, gusts and a flapping scarf in the wind, snowflakes, bouncing hailstones, mist in fog, sweat in a heatwave, a blinking "!" for exceptional weather, asleep at night. They come out more often when the weather is busy, and one setting (`fx_glitch_frequence`) makes them rarer or more frequent overall. During a weather warning the cat takes the warning's colour, and a violent-wind warning is enough to bring out the gusts and the scarf. Accessory colours follow your theme (`--warning-color`, `--error-color`, `--info-color`, primary text and card background).

<img src="https://raw.githubusercontent.com/cerealkiller57540/weather-neon-card/main/images/cat.gif" alt="The cat in twelve weathers, animated: sunglasses in the sun, a pixel cloud when partly cloudy or cloudy, an umbrella in the rain, a lightning bolt in a storm, gusts in the wind, snowflakes and a scarf in snow, hailstones on its head, mist bands in fog, a red exclamation mark for exceptional weather, closed eyes and pixel z's at night, sweat drops in a heatwave" width="620">
- **Visual editor** with grouped sections; every effect has its own slider and a "force visible" switch to tune it in any weather.
- **One WebGL context** shared by every layer and every instance, kept alive when you change views: it stays well under the 8-context limit of Android WebViews. Pauses when off-screen, falls back to canvas rendering without WebGL, and scales the whole block down on narrow columns instead of squeezing it.

## 📦 Installation

### HACS (recommended)

1. In HACS, search for **Weather Neon Card** and open it (or click the **Open in HACS** button above).
2. Click **Download**.
3. Reload your browser.

HACS registers one resource, `weather-neon-card.js`. The card type is `custom:weather-neon-card-webgl`.

The former `custom:weather-neon-card` type still works: it is now an alias of the same card.

### Manual

1. Copy [`dist/weather-neon-card.js`](dist/weather-neon-card.js) to `config/www/weather-neon-card/`.
2. Add a dashboard resource: URL `/local/weather-neon-card/weather-neon-card.js`, type **JavaScript module**.

## 🚀 Usage

```yaml
type: custom:weather-neon-card-webgl
entity: weather.home
forecast_type: daily
forecast_count: 5
```

With every optional sensor:

```yaml
type: custom:weather-neon-card-webgl
entity: weather.home
name: Home
alert_entity: sensor.<dept>_weather_alert
lux_entity: sensor.outdoor_illuminance
air_entity: sensor.atmo_france_qualite_globale_<zone>
pollen_entity: sensor.atmo_france_qualite_globale_pollen_<zone>
```

## ⚙️ Options

**Card**

| Option | Default | Description |
|---|---|---|
| `entity` | **required** | A `weather.*` entity |
| `name` / `show_name` | cleaned `friendly_name` / `true` | Place label under the temperature |
| `forecast_type` | `daily` | `daily`, `hourly` or `twice_daily` (if your integration supports it) |
| `forecast_count` | `5` | Number of forecast tiles |
| `alert_entity` | — | Weather warning sensor (Météo-France vigilance) |
| `sun_entity` | `sun.sun` | Sunrise and sunset, and the day/night fallback |
| `night_from_sun` | `true` | Decide day/night from the sun; `false` keeps the raw condition |
| `lux_entity` | — | Light sensor, checked first for day/night |
| `wind_entity`, `rain_chance_entity`, `snow_chance_entity` | auto | Detected from the weather entity name when left empty |
| `show_humidity` / `show_wind` / `show_pressure` | `true` | Detail badges |
| `show_aside` | `true` | Right column: sunrise, sunset, gusts |
| `show_atmo` | `true` | Atmo France badges |
| `air_entity` (+ `air_entity_next`), `pollen_entity` (+ `pollen_entity_next`) | — | Air quality and pollen, today and tomorrow |
| `reactive_bg` | `false` | Gradient background from the weather instead of the theme |
| `mood_accent` | `true` | Accent colour follows the condition |
| `glitch` | `true` | The cat (Heva or Hulk) |
| `mascot` | `random` | `random`, `heva` or `hulk` |
| `fx_glitch_taille` / `fx_glitch_halo` | `52` / `7` | Cat height and glow, in px |
| `particles` | `true` | All atmospheric effects |
| `neon_fx` | `true` | Scanlines and glitched temperature |
| `frost` / `frost_below` | `true` / `3` | Frost below this temperature (°C) |
| `orbitron` | `false` | Orbitron font for temperature and days (embedded, no request to Google Fonts; see `NOTICE.md`) |
| `respect_reduced_motion` | `true` | Freeze every animation when the system asks for reduced motion |

| Option | Default | Description |
|---|---|---|
| `sky` / `fx_gl` | `true` | The sky layer / the glass post-process |
| `sky_opacite` | `0.55` | Master volume of clouds, haze and glow |
| `fx_pluie`, `fx_brouillard`, `fx_givre`, `fx_neige`, `fx_chaleur` | `0.70`, `0.80`, `1.00`, `0.75`, `0.95` | Rain, fog, frost, snow and heat-haze strength |
| `fx_pluie_toujours`, `fx_brouillard_toujours`, `fx_givre_toujours`, `fx_neige_toujours`, `fx_vent_toujours`, `fx_chaleur_toujours` | `false` | Force one effect on, whatever the weather (for tuning) |
| `fx_lune` / `fx_lune_taille` | `true` / `96` | Photographic moon with its real phase, size in px |
| `fx_aurore` / `fx_aurore_toujours` | `true` / `false` | Aurora easter egg / demo mode |
| `fx_et` / `fx_et_toujours` | `true` / `false` | Full-moon easter egg / demo mode |
| `fx_lune_dates` | `true` | Fixed-date moon easter eggs (Oct 31 and Friday the 13th: red moon; May 4: battle station) |
| `fx_lune_rouge_toujours` / `fx_lune_etoile_toujours` | `false` / `false` | Blood-red moon with skull / battle-station moon, demo switches (tune them in the editor's moon easter egg group) |
| `fx_noel` / `fx_noel_toujours` | `true` / `false` | December sleigh easter egg / demo mode (size, reindeer count, path, gallop and Rudolph's nose in the editor) |
| `fx_feu` / `fx_feu_toujours` | `true` / `false` | Fireworks easter egg / demo mode |
| `fx_feu_dates` / `fx_feu_couleurs` | `07-14` / `#2f6bff,#f4f7ff,#ff2a3a` | Holiday dates (MM-DD, comma-separated) / fireworks palette; Dec 31 is always on, in gold |
| `fx_avril` / `fx_avril_toujours` | `true` / `false` | April fool easter egg / demo mode |
| `fx_glitch_frequence` | `100` | How often the cat comes out, in %: `50` = half as often, above `100` = more often |
| `fx_glitch_*` | | The cat's weather reactions: squint, wind threshold for the scarf (`fx_glitch_vent_seuil`, 35 km/h), sleep, shiver, lightning blink, how often it comes out (all in the editor's cat group) |
| `largeur_ref` | `380` | Width the card is drawn at; narrower columns scale the whole block |
| `show_clock` | `false` | Time banner at the top of the card (the card grows by about 18 px) |
| `clock_align` / `clock_size` | `center` / `18` | `center` or `left`; time size in px |
| `clock_format` | `auto` | `auto` (your Home Assistant setting), `12h` or `24h` |
| `clock_date` / `clock_seconds` | `true` / `false` | Short date next to the time / show seconds |

More than a hundred other `sky_*`, `fx_*` and `fogx_*` settings (cloud scale, drop size, frost branches, snow depth, moon relief…) are easiest to tune from the visual editor, where each is a slider with its range.

## ❓ FAQ

**Which weather integrations work?** Any `weather.*` entity. The card was built with Météo-France, whose extra sensors (rain chance, warnings) it picks up automatically. Other integrations simply show fewer badges.

**Why is it night on the card when my provider says "sunny"?** Some providers switch to night on fixed time slots. The card follows the sun (and your light sensor, if set). Set `night_from_sun: false` to keep the provider's condition.

**Some cards go blank on my Android phone.** Android WebViews keep at most 8 WebGL contexts per page and drop the oldest one. This card uses a single context for all its layers and all its instances, and keeps it across view changes.

**Which languages are supported?** English and French (conditions, days, alerts and the editor). Names that come from your sensors are shown as they are. The editor and the card texts follow your Home Assistant language: French if it is French, English otherwise. Reload the page after changing the language. Every option can also be set in YAML.

**Which theme is in the screenshots?** Neo Tokyo, the author's own dark theme (not published). The card works with any theme. The weather data in the screenshots is made up.

## 🌃 More neon cards

## 🧱 How this repository is built

`dist/weather-neon-card.js` is the file HACS installs. It is built from the version running on the author's own Home Assistant: personal defaults are replaced with neutral ones, the version number is stamped, and the build stops if a local IP address or a token is found. That working copy is not published; bugs and suggestions are welcome as issues.

This card is part of a family. See the full collection at [**Home-Assistant-Neon-Cards**](https://github.com/cerealkiller57540/Home-Assistant-Neon-Cards).

---

## 🐾 Support this project

If you enjoy these cards, please consider donating to **Quatre Pattes**, an animal rescue organization.

[![Sauver des animaux](https://img.shields.io/badge/🐾%20Sauver%20des%20animaux-Faire%20un%20don-ff69b4?style=for-the-badge)](https://www.four-paws.org/)

> 💛 No need to support me — just help the animals. Thank you!

---

## 🤝 Contributing

1. Fork the repo
2. Create your branch: `git checkout -b feature/my-card`
3. Commit and push
4. Open a Pull Request

---

## 📄 License

[MIT License][license-url]

[hacs-badge]: https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=for-the-badge
[hacs-url]: https://hacs.xyz
[release-badge]: https://img.shields.io/github/v/release/cerealkiller57540/weather-neon-card?style=for-the-badge
[release-url]: https://github.com/cerealkiller57540/weather-neon-card/releases
[validate-badge]: https://img.shields.io/github/actions/workflow/status/cerealkiller57540/weather-neon-card/validate.yml?branch=main&label=HACS&style=for-the-badge
[validate-url]: https://github.com/cerealkiller57540/weather-neon-card/actions/workflows/validate.yml
[license-badge]: https://img.shields.io/github/license/cerealkiller57540/weather-neon-card?style=for-the-badge
[license-url]: LICENSE
