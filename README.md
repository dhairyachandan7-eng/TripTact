# TripTact

A browser-based trip planning tool that turns travel preferences into an editable itinerary and budget.

- Choose a destination, trip length, group size, pace and interests.
- Generate a starter itinerary using curated activity ideas.
- Edit, add or remove activities; adjust group budget allocations.
- Download a plain-text itinerary.

## Run locally

Open `dist/index.html` in a modern browser, or serve it with `python -m http.server 8000 --directory dist`.

## Deploy

Copy the contents of `dist/` into a GitHub Pages repository root or use `dist` as the publish directory on a static host. No backend, API key or account is required.

This is a planning prototype, not a booking service. Activity suggestions and budget allocations are illustrative, not live availability, verified opening hours, routing, or market prices. Plans are saved in browser storage on the current device.
