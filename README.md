# PulseBoard — CMC Market Pulse

Live demo: https://gameshopbd21.github.io/pulseboard-cmc/

PulseBoard is a market-pulse dashboard for the Build with CMC hackathon. It calls the CoinMarketCap Pro API endpoint `GET /v1/cryptocurrency/listings/latest?limit=25&convert=USD` with the user's own `X-CMC_PRO_API_KEY`, then shows price, 24h change, market cap, advancers and a 0-100 pulse score.

## Run
Open `index.html` or the GitHub Pages demo, paste your CMC API key (stored only in your browser localStorage, never committed), and click Load live CMC data. Browsers may block direct CMC calls via CORS; in that case run the same fetch behind a small proxy/server that injects your key. Sample rows are clearly labelled until live data loads.

## CMC API feedback
Listings/latest is easy to parse, but browser CORS and key handling make hackathon demos need a proxy; a sandbox key or CORS-enabled demo endpoint would help builders show real responses quickly.
