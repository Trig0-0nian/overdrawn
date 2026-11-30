# Overdrawn

**A city's water, read like a bank statement.**

Overdrawn treats a city's water as an account. Rain is income, demand is spending, and reservoirs and aquifers are balances that can be overdrawn. It shows the date the balance hits zero (Day Zero) and lets you test what it takes to avoid it. It supports UN SDG 6, clean water and sanitation.

The whole app is one `index.html` file. No backend, no login, no API keys.

## What it does

- **Water ledger model.** Each city has inputs for reservoir storage, demand, aquifer draw, inflow and losses. The model runs month by month under dry, middle and wet rain futures and finds the Day Zero date, or the lowest balance if the city avoids it.
- **Six benchmark cities.** Tehran, Cape Town, Mexico City, Bengaluru, São Paulo and Dhaka open instantly. Cape Town can be replayed with its real 2018 cuts. Dhaka uses live rainfall and a sourced 70% groundwater share.
- **Search any city.** Open-Meteo Geocoding finds the place and the Open-Meteo Archive API returns 10 years of rainfall. If that fails, the app falls back to NASA POWER daily data, then NASA POWER climatology, then a clearly labelled model estimate. Every input is tagged Sourced, Model estimate or Yours.
- **Restructure.** Change pumping, demand cuts and losses and watch the balance and the Day Zero date move.
- **25 L Day Zero allocator.** Shows what one person's 25 litres a day has to cover once the taps go off.
- **Policy Advisor.** Writes a short brief and ranked priorities for the active city from the model's own numbers. You can type your own question. A topic guard checks that it is about water, drought, reservoirs, groundwater, Day Zero, rationing, policy or climate, and shows a clear message if it is not.
- **Daily ticker.** Scrolls today's forecast for each city (Open-Meteo, fetched once a day and cached) next to key model figures and a UN Water Conference countdown, with pause and play. If the forecast fails or you are offline, it shows model notes only.
- **Four languages.** English, Bangla, Spanish and French.
- **Responsive.** Tested from 320 px to 1440 px wide, with a collapsible, resizable sidebar and saved cities.

These are scenario models, not forecasts. For example, Tehran's Day Zero of 16 Nov 2027 is what the model gives if nothing changes and the drought deepens.

## Run it

Open `index.html` in a browser. That is all.

It loads Tailwind, Chart.js, Lucide and Google Fonts from CDNs, and calls the Open-Meteo and NASA POWER APIs for city search and the ticker, so it needs an internet connection for those parts. Without a connection the benchmark cities and the advisor still work.

To deploy, upload the file to any static host (GitHub Pages, Netlify, Vercel or similar). No build step.

Useful details:

- `/` or `Ctrl+K` opens the city search.
- `?city=tehran` and `?lang=fr` in the URL open a city or language directly.
- Saved cities and settings live in your browser's `localStorage`. Nothing is sent to a server.

## Data sources

| Source | Used for |
|---|---|
| Open-Meteo Geocoding API | Finding a city |
| Open-Meteo Archive API (ERA5) | 10 years of rainfall |
| NASA POWER (daily and climatology) | Rainfall fallback |
| Open-Meteo Forecast API | The daily ticker |
| Utility and public reporting | Benchmark inputs, such as Dhaka's groundwater share (DWASA) |

The full list with links is in the app under Sources and methodology.

## Optional AI endpoint

The advisor works with fixed rules and needs nothing else. If you want an AI service to rewrite answers, set `window.OVERDRAWN_AI` in the small script at the bottom of `index.html`:

```html
<script>
  window.OVERDRAWN_AI = {
    endpoint: 'http://localhost:11434/v1/chat/completions', // any OpenAI-compatible endpoint
    model: 'llama3.2',
    apiKey: ''
  };
</script>
```

It is off by default. When it is on, only the typed question and the active city's figures are sent. If the call fails or times out, the built-in answer is shown. A free local option is Ollama, started with `OLLAMA_ORIGINS=*`. Do not put a paid API key in a published page, because anyone can read it.

## Limits

- The models are simplified. Benchmark inputs come from public reporting and are approximations, and searched cities use rough estimates, tagged as such.
- The topic guard is keyword based, so an unusual wording can be read as off-topic.
- Live APIs can be rate-limited or unavailable. The app falls back and says which source it used.

## Built with

HTML5, CSS3, vanilla JavaScript, Tailwind CSS (CDN), Chart.js, Lucide icons, Google Fonts, Open-Meteo APIs, NASA POWER.
