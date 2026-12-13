# Hotel Risk Monitoring Agent

A daily monitor for hotel revenue managers. It scans world news feeds and current weather around each hotel, flags high-risk events (natural disasters, unrest, security incidents, transport shutdowns), and sends one briefing with an impact assessment for each alert.

## How it works

```mermaid
flowchart LR
  H[config/hotels.json] --> A[Agent]
  R["RSS feeds<br/>Reuters · BBC · AP · ABC · Al Jazeera"] --> A
  W[OpenWeatherMap<br/>current conditions] --> A
  A --> C[Classify<br/>severity + event type]
  C --> F[Filter<br/>false positives + proximity]
  F --> I[Impact assessment<br/>+ rank by confidence]
  I --> E[HTML email<br/>or console briefing]
```

1. **Collect:** fetch all RSS feeds once per run (6 requests, whatever the number of hotels), plus current weather at each hotel's coordinates.
2. **Classify:** keyword rules sort each article into HIGH or MEDIUM severity and an event type (`natural_disaster`, `civil_unrest`, `security_incident`, `hotel_incident`, `transport_disruption`).
3. **Filter false positives:** drop forecasts, anniversaries and "on this day" stories, political metaphors ("landslide victory"), and anything older than the lookback window.
4. **Check proximity:** use a distance in km when the article states one. Otherwise the article must name the hotel's city.
5. **Alert:** write an impact assessment for each event type, rank by confidence, cap the number of alerts per run, and send an HTML email. A WhatsApp-style text version is also available.

## Run it

Requires Python 3.8+.

```bash
git clone https://github.com/vankhaiphan/hotel-risk-monitoring-agent.git
cd hotel-risk-monitoring-agent
./setup.sh                 # creates a venv, installs dependencies, copies .env.example to .env
```

Edit `.env`. Both keys are optional: without email settings, alerts print to the console. Then list your hotels in `config/hotels.json`:

```json
[{ "name": "Hotel name", "city": "City", "country": "Country", "lat": 0.0, "lon": 0.0 }]
```

```bash
python -m src.scheduler --mode once                  # one run now
python -m src.scheduler --mode daemon --time 09:00   # every day at 09:00
```

## Project layout

```
src/
├── main.py             # agent: collects, classifies, filters and alerts per hotel
├── scheduler.py        # one-off or daily runs
├── news_analyzer.py    # RSS fetching (cached per run) and deduplication
├── weather_analyzer.py # OpenWeatherMap extreme-condition checks
├── risk_classifier.py  # severity rules, false-positive filters, confidence score
├── proximity.py        # haversine distance and city matching
├── alerter.py          # HTML email and WhatsApp-style formatting
└── config.py           # settings and keyword lists
```

## Limitations and next steps

- **The classification is keyword-based.** The next step is an LLM classification pass, which would understand context ("fire drill" vs "hotel fire") and write better impact assessments.
- **Proximity is approximate** for news without a stated distance, because it relies on city-name matching. Geocoding the place names in each article would give real distances.
- **No automated tests yet,** and the daily run needs a machine that stays on. Next: pytest around the classifier and filters, plus a scheduled GitHub Actions workflow.
