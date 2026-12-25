# Help Me Survive This

A retro, NES-styled terminal that writes you a (very sarcastic) survival guide for whatever disaster you're in.
Describe your doom, say where you are, list what you have on you, and press **RUN**.

Live: https://help-me-survive-this.vercel.app

## How it works

- **Frontend (this repo):** React 19 + Vite, deployed on Vercel.
- **Backend:** [ampbreaker](https://github.com/recklessradiance/ampbreaker), a Spring Boot REST service that asks a free-tier AI provider for the guide.
- The request to the backend starts as soon as you press RUN, while the status log types out, so a sleeping
  backend has time to wake up. If there is no answer within 60 seconds, or the backend returns an error, the
  app shows a built-in offline guide instead, so the page always gives you something.
- Three language modes: English, Tenglish (Telugu in English letters) and Hinglish (Hindi in English letters).
  The chosen mode is sent to the backend in the `X-Language` header.

## API contract

`POST /api/survival/generate`

```json
{ "scenario": "Stuck in a lift", "location": "Office tower, Hyderabad", "inventory": ["phone", "umbrella"] }
```

The response is a guide with `scenarioName`, `threatLevel`, `steps` (each with `title`, `description`,
`survivalRateMultiplier`), `recommendedGear` and `humorousQuote`.

On `localhost` the app calls `http://localhost:8080`; everywhere else it calls `https://ampbreaker.onrender.com`.

## Run locally

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/
npm run lint
```

To use a local backend, start ampbreaker on port 8080 first.
