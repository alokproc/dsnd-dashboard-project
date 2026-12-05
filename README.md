
# Employee Performance Dashboard

A FastHTML dashboard that lets managers monitor the productivity of an **employee or a whole team** and see their
**predicted risk of being recruited** by another company. Data comes from the `employee_events` SQLite database through
a small, tested Python package (`employee_events`), and the dashboard is built by subclassing the team's reusable
FastHTML component classes.

![Dashboard screenshot](assets/dashboard.png)

## Features

- **Employee / Team toggle** – radio buttons refresh the dropdown with HTMX (no page reload); submitting redirects to
  `/employee/<id>` or `/team/<id>`, so every view has a shareable URL.
- **Cumulative event counts** – line chart of positive vs negative performance events over time.
- **Predicted recruitment risk** – logistic-regression probability for an employee, or the team's average,
  drawn with a green-to-red colour scale.
- **Manager notes** table, and a title that switches between *Employee Performance* and *Team Performance*.

## Project layout

| Path | Purpose |
|------|---------|
| `python-package/employee_events/` | SQL API: `QueryMixin` (connection handling), `QueryBase`, `Employee`, `Team` |
| `python-package/dist/` | built source distribution `employee_events-0.0.tar.gz` |
| `report/dashboard.py` | dashboard components (subclasses of `base_components` / `combined_components`) and routes |
| `report/utils.py` | project paths and model loading |
| `assets/model.pkl` | trained recruitment-risk model |
| `tests/` | pytest suite for the database |
| `.github/workflows/` | GitHub Actions: tests (Python 3.10 and 3.11) and flake8 lint |

## Setup

Requires Python 3.10+.

```bash
git clone https://github.com/alokproc/dsnd-dashboard-project.git
cd dsnd-dashboard-project
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate

# build the package distribution, then install everything (including the package)
cd python-package && python setup.py sdist && cd ..
pip install -r requirements.txt
```

`requirements.txt` pins `python-fasthtml==0.8.0` together with compatible versions of `fastcore`, `fastlite` and
`starlette` – newer releases of those libraries break FastHTML 0.8.0.

## Run the dashboard

```bash
cd report
python dashboard.py
```

Open http://localhost:5001 – or go directly to `/employee/<id>` or `/team/<id>`.

## Tests and linting

```bash
pytest -v       # from the repository root
flake8 .        # configuration in .flake8
```

Both run automatically on every push and pull request to `main` via GitHub Actions.

## Using the package

```python
from employee_events import Employee, Team

Employee().names()          # [(full name, employee_id), ...]
Employee().event_counts(1)  # DataFrame: event_date, positive_events, negative_events
Team().notes(2)             # DataFrame: note_date, note
Team().model_data(2)        # model features for every employee in the team
```

## Repository Structure
```
├── README.md
├── assets
│   ├── model.pkl
│   └── report.css
├── python-package
│   ├── employee_events
│   │   ├── __init__.py
│   │   ├── employee.py
│   │   ├── employee_events.db
│   │   ├── query_base.py
│   │   ├── sql_execution.py
│   │   └── team.py
│   ├── requirements.txt
│   ├── setup.py
├── report
│   ├── base_components
│   │   ├── __init__.py
│   │   ├── base_component.py
│   │   ├── data_table.py
│   │   ├── dropdown.py
│   │   ├── matplotlib_viz.py
│   │   └── radio.py
│   ├── combined_components
│   │   ├── __init__.py
│   │   ├── combined_component.py
│   │   └── form_group.py
│   ├── dashboard.py
│   └── utils.py
├── requirements.txt
├── tests
    └── test_employee_events.py
```

### employee_events.db

```mermaid
erDiagram

  employee {
    INTEGER employee_id PK
    TEXT first_name
    TEXT last_name
    INTEGER team_id
    
  }

  employee_events {
    TEXT event_date
    INTEGER employee_id FK
    INTEGER team_id FK
    INTEGER positive_events
    INTEGER negative_events
  }

  notes {
    INTEGER employee_id PK
    INTEGER team_id PK
    TEXT note
    TEXT note_date PK
  }

  team {
    INTEGER team_id PK
    TEXT team_name
    TEXT shift
    TEXT manager_name
  }

  team ||--o{ employee_events : "team_id"
  employee ||--o{ employee_events : "employee_id"
  notes }o--o{ employee_events : ""
```
