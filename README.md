<div align="center">

<img src="docs/banner.svg" alt="MoodSky" width="100%" />

**A playful weather app where a cloud character's face shows you the forecast.**

<p>
  <a href="https://moodsky-bay.vercel.app/"><img src="https://img.shields.io/badge/Live_demo-moodsky--bay.vercel.app-f45b9b?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo" /></a>
</p>
<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/shadcn/ui-000000?style=for-the-badge&logo=shadcnui&logoColor=white" alt="shadcn/ui" />
  <img src="https://img.shields.io/badge/Open--Meteo-1E88E5?style=for-the-badge&logo=icloud&logoColor=white" alt="Open-Meteo" />
</p>

<a href="https://moodsky-bay.vercel.app/">
  <img src="docs/screenshots/home.png" alt="MoodSky showing a happy cloud, 29° sunny skies in Lagos, and a week-ahead strip of mood clouds" width="100%" />
</a>

</div>

## Why

Weather apps are all numbers and grey icons. MoodSky tells you the same thing with a mood: a big cloud character whose face changes with the conditions, plus a friendly one-line description ("It's sunny and warm — perfect for iced coffee outside.").

## Features

- **Mood cloud:** sunny, rainy, cloudy, stormy and chilly each get their own expression, sparkles or raindrops
- **City search with live data:** search any city (with suggestions) for current temperature, feels-like, humidity, wind and sunset
- **Look back in time:** pick a past date to see what the weather was like that day
- **Local clock and time zones:** switch between Lagos, New York, London and Tokyo
- **Week-ahead strip:** scrollable day cards, each with its own mini mood cloud and high/low temperatures
- **Accessibility touches:** the cloud character has an ARIA label and the time zone picker has a screen-reader label

## How it works

All weather data comes from [Open-Meteo](https://open-meteo.com/), which is free and needs **no API key**:

| Feature | Open-Meteo API |
|---|---|
| City → coordinates | Geocoding API |
| Current conditions | Forecast API |
| Past dates | Historical (archive) API |

The app maps each weather condition to one of five moods, and that mood decides the cloud's face, the background gradient and the description.

## Run locally

```bash
git clone https://github.com/oyedelemartins480-lab/moodsky.git
cd moodsky
npm install
npm run dev
```

Open http://localhost:3000. No API key or `.env` file needed.

## Roadmap

- [ ] Live 7-day forecast in the week-ahead strip (it currently shows sample days)
- [ ] Auto-detect location with the browser Geolocation API
- [ ] More moods: fog and snow
- [ ] Hourly forecast view
- [ ] Dark mode

---

<div align="center">

Built by **[Martins Oyedele](https://github.com/oyedelemartins480-lab)** · Lagos, Nigeria

<img src="docs/footer.svg" width="100%" alt="" />

</div>
