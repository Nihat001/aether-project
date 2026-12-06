# Project Aether

Aether is a university project for exploring air quality across the Netherlands. Its Python API accepts readings from configured sensors and turns measurements of PM2.5, PM10, NO₂ and O₃ into interactive maps and charts.

## Try it locally

From a terminal with Python 3.11 or later:

```bash
git clone https://github.com/Nihat001/aether-project.git
cd aether-project
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in Windows PowerShell. Run the following from the repository root so the application can find its configuration and dataset:

```bash
python -m pip install -r requirements.txt
python -m uvicorn aether.main:app --app-dir src --reload
```

Open [the local homepage](http://127.0.0.1:8000/) for the map and example charts. Open [Swagger UI](http://127.0.0.1:8000/docs) to send a sample reading to `POST /ingest`:

```json
{
  "sensor_id": "sensor_amsterdam_001",
  "readings": {"pm25": 20, "pm10": 30, "no2": 15, "o3": 50}
}
```

The service checks the sensor ID against its configured list. Anyone who knows a listed ID can submit readings in this demo.

## Explore the data

| Route | What you can see |
| --- | --- |
| `GET /status` | Service and sensor statistics |
| `GET /map` | Sensor locations and their latest readings |
| `GET /history/sensor_amsterdam_001` | Pollutant levels over time for the Amsterdam sensor |
| `GET /distribution/2024/1` | Provincial air quality distributions for January 2024 |

## How it works

```mermaid
flowchart LR
    Client -->|HTTP| API[FastAPI routes]
    API --> Manager[SensorManager]
    Config[Sensor configuration] --> Manager
    CSV[Historical CSV] -->|Clean with pandas| Manager
    Manager -->|Save incoming readings| JSON[Local JSON storage]
    Manager -->|Chart data| Views[Plotly maps and charts]
    Views -->|HTML via FastAPI| Client
```

## Run the tests

From the repository root with the virtual environment active:

```bash
python -m pytest -o pythonpath=src
```

The tests cover ingestion and status responses. Ingestion tests write to the configured readings file, so use a disposable checkout when preserving local readings matters.

## Coursework

This project was developed for a university course and is shared for portfolio and demonstration purposes. Reusing or submitting it as coursework may violate academic integrity rules.
