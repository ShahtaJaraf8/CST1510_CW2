# Earthquake Data App

An interactive Streamlit app for exploring recent earthquake data and managing the underlying records.
It is designed for students and users who want to search, visualize and manage earthquake information.

**Data:** Earthquake data from the [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/fdsnws/event/1/query).

## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
streamlit run main.py
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml`
and add your Groq or OpenAI API key. Never upload `secrets.toml`.

When deployed, the app initializes its records table from the committed `DATA/raw.csv`
if the SQLite database does not yet contain one. The SQLite database is local to the
running app, so changes made through Manage may not persist across redeployments.

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets earthquake data from the USGS API |
| `load_data.py` | copies it into the SQLite database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | database, users, records, login state and AI code |
| `tests/test_project.py` | offline automated tests |

## Test it

```
python -m pytest
```