# CITY SENSE Full Project Documentation

## 1. Project Overview

CITY SENSE is a full-stack AI-assisted city cost-of-living intelligence platform.

Its main purpose is to help a user answer one question:

Can I sustainably live in a selected city based on my salary, household size, and lifestyle?

The application currently supports:

- Multi-country city selection
- Currency-aware cost analysis
- AI-style guided onboarding chatbot on the home page
- Expense prediction using a trained machine learning model
- Survival score and financial stress interpretation
- Affordable neighborhood recommendations
- City comparison and satellite map exploration

Core flow:

1. User opens the home page.
2. The AI-style chatbot asks guided questions.
3. Answers are analyzed and sent to the prediction API.
4. Backend predicts monthly cost and savings.
5. Dashboard displays charts, score, and recommendations.
6. City Explorer compares cities and neighborhoods on a map.

---

## 2. Technology Stack

### Frontend

- React
- React Router
- Tailwind CSS
- Chart.js
- React Chart.js 2
- React Leaflet
- Leaflet

### Backend

- FastAPI
- Pandas
- NumPy
- scikit-learn
- psycopg2
- joblib

### Database

- PostgreSQL

### AI / ML

- RandomForestRegressor

---

## 3. Top-Level Folder Structure

```text
city sense/
├── backend/
├── frontend/
├── ai-model/
├── README.md
└── CITY_SENSE_FULL_DOCUMENTATION.md
```

### What each top-level folder does

- `backend/`
  Contains the FastAPI server, routes, services, data, schema, and model file.

- `frontend/`
  Contains the React application, UI components, pages, styling, API client, and build output.

- `ai-model/`
  Contains the training script that generates the ML model file used by the backend.

---

## 4. Backend Structure

```text
backend/
├── main.py
├── requirements.txt
├── routes/
│   ├── prediction_routes.py
│   └── city_routes.py
├── services/
│   ├── cost_predictor.py
│   ├── survival_score.py
│   └── inflation_analysis.py
├── database/
│   ├── db.py
│   └── schema.sql
├── data/
│   └── city_cost_dataset.csv
└── models/
    └── expense_model.pkl
```

### 4.1 `backend/main.py`

This is the FastAPI entry point.

Responsibilities:

- Creates the FastAPI app
- Enables CORS for the React frontend
- Registers prediction and city routes
- Exposes `/health`

Why it exists:

- It is the backend bootstrap file
- `uvicorn main:app --reload` runs this module

### 4.2 `backend/routes/prediction_routes.py`

This file defines prediction-related endpoints.

Main endpoint:

- `POST /predict-expenses`

What it does:

1. Validates incoming user input using `PredictionRequest`
2. Calls `CostPredictor.predict(...)`
3. Builds final output using `build_prediction_response(...)`
4. Saves prediction history to PostgreSQL if DB is configured

Input fields:

- `city`
- `salary`
- `family_size`
- `lifestyle`

### 4.3 `backend/routes/city_routes.py`

This file handles city metadata and location-based support APIs.

Endpoints:

- `GET /cities`
- `GET /neighborhoods/{city}`
- `GET /city-comparison`

What they do:

- `/cities`
  Returns available cities with country and currency metadata.

- `/neighborhoods/{city}`
  Returns neighborhood data for the selected city.
  If salary, family size, and lifestyle are passed as query params, affordability is ranked.

- `/city-comparison`
  Returns inflation-adjusted monthly city cost data for visualization.

### 4.4 `backend/services/cost_predictor.py`

This is the central business logic file of the backend.

It is responsible for:

- Loading the city dataset
- Loading the trained ML model if available
- Falling back to formula-based estimation if the model is missing
- Predicting cost components
- Managing global city metadata
- Managing neighborhood lists
- Managing currency conversion metadata

Important internal concepts:

- `LIFESTYLE_MULTIPLIERS`
  Adjust cost depending on `student`, `moderate`, or `premium`

- `NEIGHBORHOODS`
  Hardcoded affordable neighborhoods with rents and map coordinates

- `USD_TO_INR`
  Used for USD conversion fallback math

Important methods:

- `get_supported_cities()`
  Returns all cities with country and currency metadata

- `_get_city_row(city)`
  Finds one row from the CSV dataset

- `_build_conversion_rates(city_row)`
  Builds local-to-INR and local-to-USD rates

- `_build_currency_conversions(amount, city_row)`
  Converts one monetary amount into:
  - local
  - INR
  - USD

- `_predict_total_expense(...)`
  Uses the trained model if available; otherwise applies deterministic logic

- `predict(...)`
  Builds the full structured prediction response for one user

- `get_affordable_neighborhoods(...)`
  Returns neighborhood recommendations and affordability labels

### 4.5 `backend/services/survival_score.py`

This file adds financial interpretation to raw predicted cost.

Functions:

- `calculate_survival_score(salary, predicted_expenses)`
- `classify_financial_stress(score)`
- `build_recommendations(score, lifestyle, savings)`
- `build_prediction_response(salary, prediction)`

What it contributes:

- savings
- survival score
- financial stress label
- recommendation list
- converted savings values

### 4.6 `backend/services/inflation_analysis.py`

This service reads the CSV dataset and computes city-level projected costs.

Main logic:

- total base monthly cost
- inflation adjustment
- projected city comparison cost

Used by:

- `GET /city-comparison`

### 4.7 `backend/database/db.py`

This file manages PostgreSQL connectivity.

Responsibilities:

- reads `DATABASE_URL`
- opens DB connection when available
- gracefully returns `None` if DB is not configured
- saves prediction history

Important design choice:

- The app still works even if PostgreSQL is unavailable
- Predictions are never blocked by DB failure

### 4.8 `backend/database/schema.sql`

Defines three tables:

- `city_costs`
- `neighborhoods`
- `prediction_history`

Most important table in actual runtime:

- `prediction_history`
  stores city, salary, family size, lifestyle, expenses, savings, and survival score

### 4.9 `backend/data/city_cost_dataset.csv`

This is the seed data source for supported cities.

Columns:

- `city`
- `country`
- `currency_code`
- `currency_symbol`
- `exchange_rate_to_inr`
- `avg_rent`
- `food_cost`
- `transport_cost`
- `utilities_cost`
- `lifestyle_cost`
- `inflation_index`

This dataset is used by:

- prediction service
- city comparison endpoint
- model training script

### 4.10 `backend/models/expense_model.pkl`

This is the trained RandomForest model used by the backend.

It is generated by:

- `ai-model/train_model.py`

If this file is missing:

- backend still works
- formula-based fallback is used

---

## 5. AI / ML Structure

```text
ai-model/
└── train_model.py
```

### `ai-model/train_model.py`

This script trains the cost prediction model.

How it works:

1. Reads the city dataset from `backend/data/city_cost_dataset.csv`
2. Generates synthetic training examples for:
   - multiple family sizes
   - multiple lifestyle types
3. Builds features:
   - city
   - family_size
   - lifestyle
   - inflation_index
4. Uses:
   - `OneHotEncoder` for categorical features
   - `RandomForestRegressor` for prediction
5. Saves the trained pipeline to:
   - `backend/models/expense_model.pkl`

Why synthetic rows are generated:

- The base CSV has one row per city
- Machine learning needs more samples
- Synthetic expansion creates meaningful combinations across user profiles

---

## 6. Frontend Structure

```text
frontend/
├── public/
│   └── index.html
├── src/
│   ├── App.jsx
│   ├── index.js
│   ├── index.css
│   ├── api/
│   │   └── api.js
│   ├── context/
│   │   └── CurrencyContext.jsx
│   ├── utils/
│   │   └── currency.js
│   ├── components/
│   │   ├── CitySelector.jsx
│   │   ├── ExpenseChart.jsx
│   │   ├── SurvivalScoreCard.jsx
│   │   └── HomeChatbot.jsx
│   └── pages/
│       ├── Home.jsx
│       ├── Dashboard.jsx
│       └── CityExplorer.jsx
├── package.json
├── tailwind.config.js
└── postcss.config.js
```

### 6.1 `frontend/src/index.js`

React entry point.

Responsibilities:

- mounts the React app
- wraps app in `BrowserRouter`
- imports global CSS
- imports Leaflet CSS
- fixes Leaflet marker asset paths

### 6.2 `frontend/src/App.jsx`

Main shell of the frontend.

Responsibilities:

- sets header branding
- sets page navigation
- provides routing between:
  - Home
  - Dashboard
  - City Explorer
- wraps the app with `CurrencyProvider`
- exposes the global currency switcher

### 6.3 `frontend/src/context/CurrencyContext.jsx`

This file manages global display currency state.

Supported display modes:

- `local`
- `inr`
- `usd`

Responsibilities:

- stores user preference
- persists it in `localStorage`
- provides currency mode to all pages and components

### 6.4 `frontend/src/utils/currency.js`

Central formatting and conversion display utilities.

Functions:

- `formatCurrency(...)`
- `formatConvertedAmounts(...)`
- `formatAmountForMode(...)`
- `getModeLabel(...)`
- `convertAmountByMode(...)`

This file is important because:

- local amounts are not always the same display currency
- charts and UI cards need one consistent utility

### 6.5 `frontend/src/api/api.js`

Frontend API layer.

Functions:

- `getCities()`
- `predictExpenses(payload)`
- `getNeighborhoods(city, options)`
- `getCityComparison()`

Purpose:

- keeps `fetch()` logic in one place
- centralizes API base URL handling
- centralizes error handling

### 6.6 `frontend/src/components/CitySelector.jsx`

Reusable city dropdown component.

Input:

- city list from backend

Output:

- selected city value

Display format:

- `City, Country`

### 6.7 `frontend/src/components/ExpenseChart.jsx`

Responsible for dashboard charts.

Charts:

- Expense Pie Chart
- Savings vs Expenses Bar Chart

Behavior:

- reads the global currency mode
- uses converted values depending on selected display currency
- updates tooltip formatting dynamically

### 6.8 `frontend/src/components/SurvivalScoreCard.jsx`

Displays:

- survival score
- stress classification
- estimated expense
- projected savings

It also shows the current display mode:

- Local
- INR
- USD

### 6.9 `frontend/src/components/HomeChatbot.jsx`

This is the AI-style guided onboarding component on the home page.

This file is the main conversational layer.

What it does:

1. Greets the user
2. Asks a sequence of targeted questions
3. Stores answers in state
4. Adapts follow-up phrasing based on answers
5. Calls `predictExpenses(...)`
6. Produces a summary result
7. Sends user to the full dashboard

Question flow:

- city
- salary
- family size
- lifestyle
- move priority

Why it is “AI-style” and not fake chat:

- it asks context-aware questions
- it changes its wording based on earlier answers
- it analyzes user input through the real prediction engine
- it produces result-oriented output rather than static form submission

Internal helper functions:

- `buildFollowUp(...)`
  creates adaptive assistant responses

- `buildResultSummary(...)`
  generates the final affordability summary

- `answersToPayload(...)`
  converts chatbot answers into dashboard-compatible payload

### 6.10 `frontend/src/pages/Home.jsx`

The landing page of the application.

Current responsibilities:

- loads city list
- shows animated aesthetic hero content
- renders the AI chatbot instead of the old form

Design goals:

- premium landing look
- animated but not inconvenient
- clear visual hierarchy
- guided first interaction

### 6.11 `frontend/src/pages/Dashboard.jsx`

The main result page.

Displays:

- AI summary
- survival score card
- salary and conversion details
- expense chart
- expense breakdown
- recommended neighborhoods
- AI recommendation engine text

Important behavior:

- fully currency-switchable
- uses backend prediction response directly

### 6.12 `frontend/src/pages/CityExplorer.jsx`

This page combines comparison charts and interactive map exploration.

Features:

- city comparison tool
- inflation-adjusted bar chart
- satellite map
- street map layer
- label overlay
- affordable neighborhood list
- marker popups
- animated focus when neighborhood is selected

Important currency behavior:

- if display mode is `local`, cross-city comparison chart falls back to `INR`
- reason: a single comparison chart must use one comparable unit

### 6.13 `frontend/src/index.css`

Global styling and animation layer.

Contains:

- background gradients
- shell texture
- glassmorphism card surfaces
- hero lighting effects
- grid overlay
- fade-up animation
- floating card animation
- motion-reduction safety

---

## 7. End-to-End Runtime Flow

### Home Page Flow

1. React loads `Home.jsx`
2. `getCities()` fetches supported cities
3. `HomeChatbot.jsx` begins guided conversation
4. User answers questions
5. Chatbot sends final payload to `/predict-expenses`
6. Result preview is shown
7. User opens full dashboard

### Dashboard Flow

1. `Dashboard.jsx` reads navigation state
2. Calls:
   - `/predict-expenses`
   - `/neighborhoods/{city}`
3. Renders:
   - score
   - summary
   - charts
   - neighborhood cards
4. Currency mode changes display instantly without new API calls

### City Explorer Flow

1. Loads city list
2. Loads city comparison data
3. Loads neighborhood data for selected city
4. Renders comparison chart
5. Renders satellite/street map layers
6. Clicking a neighborhood card or marker updates map focus

---

## 8. API Contracts

### `POST /predict-expenses`

Request:

```json
{
  "city": "London",
  "salary": 4500,
  "family_size": 2,
  "lifestyle": "moderate"
}
```

Response includes:

- city
- country
- salary
- family_size
- lifestyle
- currency metadata
- conversion rates
- rent
- groceries
- transport
- utilities
- lifestyle_cost
- total_expense
- converted_amounts
- savings
- survival_score
- financial_stress_level
- recommendations

### `GET /cities`

Returns all supported cities with:

- city
- country
- currency code
- currency symbol

### `GET /neighborhoods/{city}`

Returns neighborhood list with:

- neighborhood name
- average rent
- coordinates
- affordability
- converted rent

### `GET /city-comparison`

Returns city comparison rows with:

- city
- country
- currency metadata
- exchange rate
- base monthly cost
- inflation index
- projected cost

### `GET /health`

Simple health response:

```json
{
  "status": "ok"
}
```

---

## 9. Cost Calculation Logic

### Base city cost

For each city:

```text
base_total =
  avg_rent +
  food_cost +
  transport_cost +
  utilities_cost +
  lifestyle_cost
```

### Lifestyle multiplier

- student: `0.82`
- moderate: `1.00`
- premium: `1.35`

### Family multiplier

```text
family_factor = 1 + (family_size - 1) * 0.18
```

### Inflation adjustment

```text
inflation_factor = 1 + ((inflation_index - 100) / 1000)
```

### Survival score

```text
survival_score = ((salary - predicted_expenses) / salary) * 100
```

Interpretation:

- `> 40` = safe city
- `20 to 40` = moderate risk
- `< 20` = financial stress

---

## 10. Currency Conversion Logic

Each city stores:

- local currency code
- symbol
- `exchange_rate_to_inr`

From this, backend derives:

- local to INR
- local to USD

For every predicted amount, backend returns:

- `local`
- `inr`
- `usd`

Frontend then chooses which one to display based on global currency mode.

This design is important because:

- the backend stays deterministic
- the frontend can switch display instantly
- charts do not need extra API requests to change currency

---

## 11. AI Chatbot Logic

The chatbot is not using an external LLM yet.

Current design:

- guided question engine on the frontend
- real prediction analysis through backend API
- adaptive assistant copy based on user answers

Why this is useful:

- reliable
- fast
- no API key required
- still feels conversational
- keeps output structured and accurate

Future upgrade path:

- connect OpenAI API
- let the assistant generate dynamic next questions
- add long-term conversation memory
- support free-text affordability planning

---

## 12. Build and Run Process

### Backend

Install:

```bash
cd backend
pip install -r requirements.txt
```

Run:

```bash
uvicorn main:app --reload
```

### Model Training

```bash
cd ai-model
python train_model.py
```

### Frontend

Install:

```bash
cd frontend
npm install
```

Run:

```bash
npm start
```

Production build:

```bash
npm run build
```

---

## 13. How the Application Was Built

The project was built in layers:

### Step 1. Base architecture

- FastAPI backend
- React frontend
- Tailwind styling
- PostgreSQL schema

### Step 2. Prediction engine

- dataset creation
- model training script
- prediction service
- survival score logic

### Step 3. Frontend user experience

- landing page
- dashboard
- charts
- city explorer
- map integration

### Step 4. Globalization

- multi-country city support
- currency metadata
- INR and USD conversions
- global display currency switcher

### Step 5. Guided AI-style onboarding

- replaced static home form with chatbot flow
- connected it to the same prediction backend
- added answer-based follow-up phrasing

### Step 6. Visual refinement

- upgraded home page to aesthetic animated hero
- improved map with satellite view
- improved dashboard and brand styling

---

## 14. Important Design Decisions

### Why FastAPI

- fast to build
- strong validation via Pydantic
- clean route structure

### Why RandomForestRegressor

- handles non-linear patterns well
- simple and stable for small structured tabular data
- good fit for generated cost combinations

### Why frontend currency switching instead of refetching

- instant UI updates
- less API traffic
- simpler state model

### Why chatbot first on home page

- feels more intelligent
- lowers cognitive load
- creates guided onboarding
- better storytelling than a plain form

### Why keep fallback logic in backend

- app should not fail if model file is missing
- prediction must still work in a degraded mode

---

## 15. Current Capabilities Summary

CITY SENSE currently supports:

- AI-style onboarding chatbot
- international city selection
- cost prediction by city and lifestyle
- savings estimation
- survival score
- financial stress classification
- affordable neighborhood suggestions
- city comparison
- satellite map experience
- global currency switcher
- PostgreSQL prediction history storage

---

## 16. Current Limitations

- chatbot is guided, not yet powered by an external LLM
- city dataset is seeded, not live-fetched
- exchange rates are stored locally, not real-time
- neighborhood data is curated, not pulled from live map providers

---

## 17. Best Next Improvements

1. Add OpenAI-powered natural language chat
2. Add live exchange-rate API integration
3. Add live cost-of-living data ingestion pipeline
4. Add authentication and saved user profiles
5. Add city history, favorites, and session memory
6. Add downloadable affordability reports in PDF

---

## 18. Source Files That Matter Most

If someone wants to understand the project quickly, they should read these first:

- `backend/main.py`
- `backend/routes/prediction_routes.py`
- `backend/routes/city_routes.py`
- `backend/services/cost_predictor.py`
- `backend/services/survival_score.py`
- `ai-model/train_model.py`
- `frontend/src/App.jsx`
- `frontend/src/pages/Home.jsx`
- `frontend/src/components/HomeChatbot.jsx`
- `frontend/src/pages/Dashboard.jsx`
- `frontend/src/pages/CityExplorer.jsx`
- `frontend/src/utils/currency.js`
- `frontend/src/context/CurrencyContext.jsx`

---

## 19. Final Summary

CITY SENSE is built as a modular, scalable, full-stack city affordability platform.

The backend performs structured financial prediction.
The frontend presents the analysis through an elegant, interactive, and guided experience.
The ML layer provides cost estimation.
The chatbot improves onboarding.
The currency system makes the app globally usable.

This architecture is already strong enough for:

- demo presentation
- academic project showcase
- MVP product prototype
- portfolio-quality full-stack AI application
