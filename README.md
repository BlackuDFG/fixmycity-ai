# FixMyCity AI – AI-Assisted Damage Reporting for Cities

> Smart City Hackathon Pforzheim, 5–8 November 2026 · Team of 7
> This is my working branch of the team project. Team repository: [oezkansi/fixmycity-ai](https://github.com/oezkansi/fixmycity-ai)

A Streamlit web app that lets citizens report damage in public spaces with a photo, a description and their GPS location. AI checks and classifies the report, duplicates are rejected, and a transparent formula ranks all reports for the city administration, taking road type, waiting time and the current weather into account.


## The problem

Cities receive many damage reports through different channels. The same pothole is reported several times, reports are hard to verify, and limited repair crews have to decide what to fix first. FixMyCity AI turns a photo into a checked, classified and prioritised report, while humans keep the final decision.

## How it works

```
Citizen report (photo + description + GPS)
  → 1. AI validation: does the photo really show the reported damage?
  → 2. AI classification: category, subcategory, responsible department
  → 3. Duplicate check against active reports
  → 4. Priority score (severity, main road, urgency, waiting time, weather)
  → 5. Damage prognosis over time
  → 6. Saved to the database → admin dashboard with capacity planning
```

The app has two tabs: a **citizen reporting form** and an **administration dashboard** that splits reports into active repair sites and a waiting list.

## Damage categories

12 main categories, each with 4–8 subcategories, for example:

| Category | Department | Example subcategories |
|---|---|---|
| Pothole | Road Maintenance | minor, deep, large, exposed road base |
| Fallen tree | Parks Department | blocking road, blocking sidewalk, on power line |
| Broken traffic light | Traffic Engineering | signal off, incorrect signal, pedestrian signal failure |
| Illegal dumping | Waste Management | bulky waste, chemical waste, suspected asbestos |

Further categories: road crack, sidewalk damage, damaged road sign, fallen branch, streetlight failure, water leak, blocked drain, damaged bench.

Each subcategory carries a **safety baseline (0–100)**, a **deterioration rate**, a **weather sensitivity** and a flag for **mandatory human review** (e.g. a tree on a power line).

## Duplicate detection

Before a report is saved, the system checks whether an **active** report with the **same location, category and subcategory** already exists. If so, the new report is rejected as a duplicate and the citizen sees the ID of the existing case. This keeps the same pothole from appearing on the list five times.

## Prioritisation formula

```
score = (base_severity × 10 × road_bonus
         + 1.2 × citizen_urgency
         + 0.5 × days_waiting) × weather_multiplier
```

| Factor | Value | Source |
|---|---|---|
| `road_bonus` | 1.5 on main roads, otherwise 1.0 | OpenStreetMap Overpass API (road type within 25 m) |
| `citizen_urgency` | 1–5, rated by the citizen | Reporting form |
| `days_waiting` | days since the report | Database |
| `weather_multiplier` | 1.0, +0.4 with rain (> 0.5 mm), +0.6 with frost (< 0 °C) | Open-Meteo API |

Why weather? Rain and frost make potholes and cracks grow faster, so the same damage becomes more urgent in winter. A background worker also raises the score of reports that have waited 10 days or more, so nothing gets stuck at the bottom of the list. Every score comes with a breakdown of its factors, so the administration can see why a report ranks where it does.

## Capacity planning

Each district has a limit on simultaneous repair sites, and only two sites on main roads may be open at the same time. Reports are filled into these slots by score; the rest go to the waiting list.

## Tech stack

| Component | Technology |
|---|---|
| Language | Python |
| Frontend | Streamlit |
| AI (validation, classification) | Google Gemini API (`google-genai`) |
| Database | SQLite |
| Geodata | OpenStreetMap Overpass API |
| Weather | Open-Meteo API |

## Getting started

```bash
git clone https://github.com/BlackuDFG/fixmycity-ai.git
cd fixmycity-ai
git checkout MaxTest
pip install streamlit streamlit-geolocation python-dotenv google-genai google-generativeai pillow requests
```

Create a `.env` file with `GEMINI_API_KEY=your_api_key`, then start two terminals:

```bash
python worker.py        # background worker
streamlit run app.py    # web app
```

## My contribution

This was a team project with seven people. My parts were:

- **AI classification and validation:** Gemini API (`google-genai`) and Pillow check whether photo and description match and assign one of 12 damage categories with subcategories
- **Processing pipeline:** validation → classification → duplicate check → prioritisation → storage
- **Prioritisation formula:** weighted score with main-road bonus, waiting time and weather factor
- **Data layer:** SQLite storage with duplicate detection
- **Streamlit app:** citizen reporting form, administration dashboard and background worker
- Together with a teammate: multimodal image analysis (`ai_analysis.py`) and AI risk rating (`ai_priority.py`)

## Setup notes

Things I ran into while setting up the project:

- Use a **Gemini API key** from Google AI Studio, not an OAuth or Google Cloud token
- Call `load_dotenv()` **before** the Gemini client is created, otherwise the key is not found
- Do not keep the project in a **OneDrive** folder: the sync can lock the SQLite database file

## Next steps

- Match duplicates within a radius (e.g. 20 m) instead of the exact GPS position
- Calibrate the weights with real data from the city administration

## Status

Hackathon showcase, built in three days to demonstrate the idea and what the app can already do. It is an unfinished prototype, not a production-ready application.
