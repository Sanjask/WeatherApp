# ☀️ EchoWeather — Android Weather Application

**EchoWeather** is an Android application built as part of a Mobile Computing project that provides **real-time weather updates**, **location-based forecasts**, and **historical temperature analysis** through an intuitive and responsive user interface.

---

## Overview

EchoWeather combines live weather data, manual location search, and historical climate insights into a single Android application. The app is designed to demonstrate practical mobile computing concepts including location services, REST API integration, data visualization, and local storage.

Key capabilities include:
- Current weather based on user location
- Weather search for any city or country
- Historical temperature trend analysis over the past decade

---

## App Architecture

The application consists of **three primary activities**, each responsible for a distinct functionality.

---

## Home Activity

**Purpose:** Display real-time weather information for the user’s current location.

### Features
- Retrieves user location using **Google FusedLocationProvider**
- Fetches live weather data via REST API
- Displays:
  - Current temperature
  - Minimum and maximum temperature
  - Day/night weather icon

### Implementation Highlights
- Runtime permission handling for location access
- Network requests using **OkHttp**
- JSON parsing using **Gson**
- Dynamic UI updates based on API response

---

## Search Activity

**Purpose:** Allow users to manually search weather data for a specific location.

### Features
- Location input via EditText
- Converts location name to coordinates using **Geocoder**
- Fetches and displays:
  - Current temperature
  - Daily min/max temperatures
  - Weather icons

### Implementation Highlights
- Input validation before API calls
- Dynamic UI updates for searched locations
- Reusable API logic shared across activities

---

## History Activity

**Purpose:** Visualize historical weather data and analyze long-term temperature trends.

### Features
- Manual location input
- Fetches weather data for the past **10 years**
- Displays temperature trends using line graphs
- Compares current temperature with historical averages

### Implementation Highlights
- Data visualization using **MPAndroidChart**
- Trend computation and percentage change analysis
- Clear graphical representation for climate insights

---

## Libraries & Tools Used

- **Kotlin** — Core application logic
- **XML** — UI layouts
- **OkHttp** — Network requests
- **Gson** — JSON parsing
- **FusedLocationProvider** — Location services
- **Geocoder** — Location-to-coordinate mapping
- **MPAndroidChart** — Graph and chart visualization
- **Room Database** — Local storage for historical entries

---

## Data Source

- Weather data fetched from **api.open-meteo.com**
- Supports real-time forecasts and historical temperature data

