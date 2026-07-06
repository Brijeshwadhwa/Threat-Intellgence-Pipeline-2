# Threat Intelligence Pipeline

A production-ready Python pipeline that collects, normalizes, enriches, and visualizes threat intelligence from multiple sources.

## Features

- **Multi-source collection**: AbuseIPDB, AlienVault OTX, and security blog RSS feeds
- **STIX 2.1 normalization**: Deduplication, private IP filtering, false positive removal
- **Enrichment**: GeoIP (ip-api.com), WHOIS (domains), MITRE ATT&CK mapping, confidence scoring
- **SQLite storage**: Persistent indicator and report storage
- **Streamlit dashboard**: Interactive maps, charts, search, and statistics
- **Export**: CSV, JSON, and STIX bundle output
- **Alerting**: Console and optional email alerts for high-confidence threats
- **Scheduler**: APScheduler for periodic pipeline runs
- **Mock mode**: Test end-to-end without API keys

## Project Structure

```
threat-intel-pipeline/
├── src/
│   ├── collectors/       # AbuseIPDB, AlienVault OTX, RSS collectors
│   ├── processors/       # STIX 2.1 normalizer
│   ├── analyzers/        # GeoIP, WHOIS, MITRE enricher
│   ├── storage/          # SQLite database layer
│   ├── dashboard/        # Streamlit web UI
│   ├── utils/            # Retry logic and HTTP helpers
│   └── main.py           # Pipeline orchestrator
├── config/config.yaml    # Configuration
├── docker/               # Dockerfile and docker-compose
├── data/                 # Database and exports (created at runtime)
├── logs/                 # Pipeline logs (created at runtime)
├── requirements.txt
└── .env.example
```

## Quick Start

### 1. Prerequisites

- Python 3.10+
- pip

### 2. Setup

```bash
cd threat-intel-pipeline

# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Linux/macOS)
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
copy .env.example .env   # Windows
# cp .env.example .env   # Linux/macOS
```

### 3. API Keys (Optional for Testing)

Get free API keys and add them to `.env`:

| Service | Registration |
|---------|-------------|
| AbuseIPDB | https://www.abuseipdb.com/register |
| AlienVault OTX | https://otx.alienvault.com/api |

```env
ABUSEIPDB_API_KEY=your_key_here
ALIENVAULT_API_KEY=your_key_here
```

### 4. Run the Pipeline

```bash
# Test with mock data (no API keys needed)
python src/main.py --mock

# Run with live API keys
python src/main.py

# Run on schedule (every hour by default)
python src/main.py --schedule --mock
```

### 5. Launch Dashboard

```bash
streamlit run src/dashboard/app.py
```

Open http://localhost:8501 in your browser.

## Docker Deployment

```bash
cd docker
docker-compose up --build
```

- Pipeline runs on schedule (port internal)
- Dashboard available at http://localhost:8501

## Configuration

Edit `config/config.yaml`:

```yaml
pipeline:
  run_interval: 3600          # seconds between scheduled runs
  max_indicators: 1000
  confidence_threshold: 0.6  # filter during normalization

alerting:
  confidence_alert_threshold: 0.85
```

## CLI Options

```
python src/main.py [--mock] [--config PATH] [--schedule]
```

| Flag | Description |
|------|-------------|
| `--mock` | Use sample data, no API calls |
| `--config` | Custom config file path |
| `--schedule` | Run periodically per `run_interval` |

## Output

After each run, find exports in `data/exports/`:

- `indicators_YYYYMMDD_HHMMSS.csv`
- `indicators_YYYYMMDD_HHMMSS.json`
- `stix_bundle_YYYYMMDD_HHMMSS.json`

Logs are written to `logs/pipeline.log`.

## Pipeline Flow

```
Collectors → Normalizer → Enricher → Database → Export/Alerts
     │            │            │
 AbuseIPDB    Deduplicate    GeoIP
 AlienVault   STIX 2.1       WHOIS
 RSS Feeds    Filter IPs     MITRE ATT&CK
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No data in dashboard | Run `python src/main.py --mock` first |
| API rate limits | Increase `rate_limit_delay` in config |
| Import errors | Run from project root; `PYTHONPATH` is set automatically |
| WHOIS failures | Some domains block lookups; enrichment continues without WHOIS |

## License

MIT
