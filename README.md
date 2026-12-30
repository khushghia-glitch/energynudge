# EnergyNudge — Smart Home Energy Manager

Track home electricity simply, one habit at a time.

EnergyNudge is a browser-based energy dashboard for estimating household electricity use, setting a monthly goal, planning switch-off alarms, and making smarter cooling decisions with weather and air-quality context.

## Features

- **Sign-in and quick setup:** Demo email sign-in/sign-up, Google demo, or guest access. Choose a supported country, electricity rate, monthly goal, and appliances.
- **Realistic kWh estimates:** Duty-cycle estimates for 14 appliance presets, including air conditioners, water heaters, fridges, fans, washers, kettles, and LEDs.
- **Live weather and AQI:** Uses the free Open-Meteo forecast and air-quality APIs with a built-in offline fallback.
- **Four focused tabs:** Home (usage summary and top bill savers), Schedule (switch-off alarm settings), Savings (interactive daily-hour sliders), and Setup (country, rate, goal, and appliances).
- **Built-in energy coach:** Ask for a home audit, AC-vs-fan comparison, device wattage estimate, guest-hosting plan, or an energy fact.
- **Light and night mode, plus sharing:** Responsive on desktop and mobile browsers; share an energy report from the dashboard.

## Run locally

Download or clone this repository, then open `index.html` in a browser. No build tools or installation are needed. The page loads version-pinned React, ReactDOM, Babel, and Tailwind CSS assets from CDNs and checks their Subresource Integrity hashes before execution. Open-Meteo provides live weather and air-quality data, so an internet connection is required for the full experience. Weather falls back to sample conditions when the API is unavailable.

## GitHub Pages

1. Open **Settings → Pages** in your GitHub repository.
2. Under **Build and deployment**, choose branch `main` and folder `/(root)`, then save.
3. Your site will be available at `https://<your-username>.github.io/<your-repo-name>/`.

## Demo limitations

Authentication and Google sign-in are UI demos and do not create or verify accounts; do not enter a real password. Appliance and alarm settings currently live in the page state and reset when the page is reloaded. Alarm times can be configured and toggled in the Schedule tab; browser notifications are not implemented.
