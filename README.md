# Oostvaardersplassen Ecosystem Simulator

A web-based population dynamics simulator for the **Oostvaardersplassen** rewilding reserve in the Netherlands. The application models interactions between herbivore species (cattle, horses, deer) and wolves over a 10-year forecast horizon, incorporating grass availability, climate factors, and inter-species competition.

---

## Overview

The Oostvaardersplassen is one of Europe's largest rewilding experiments. This tool lets you explore how different wolf population sizes affect the balance of the ecosystem — predicting population trajectories for all species and grass resources year by year.

The simulation is built on established ecological models:
- **Logistic growth with Lotka-Volterra competition** for herbivore populations
- **Predator-prey dynamics** (Lotka-Volterra) for wolf population growth
- **Polynomial regression grass model** calibrated to historical rainfall and temperature data

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Java 21, Spring Boot, Maven |
| Frontend | HTML5, JavaScript, Chart.js |
| Data processing | Python 3, Pandas, NumPy |
| Data | Excel (`.xlsx`) |

---

## Project Structure

```
.
├── Group_7/                        # Spring Boot application
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/com/example/Group_7/
│           │   ├── Group7Application.java
│           │   ├── Classes/        # Species models (Cattle, Horse, Deer, Wolf, Herbivore)
│           │   ├── Models/         # Simulation engines (EcoSystem, FinalModel, grassModel, PredatorPopulation)
│           │   └── controller/     # REST API (SimulationController)
│           └── resources/
│               └── static/
│                   └── index.html  # Web UI
├── Clean_Data.xlsx                 # Cleaned population/birth/death data
└── population.xlsx                 # Raw source data
```

---

## Running the Application

**Prerequisites:** Java 21+, Maven

```bash
cd Group_7
./mvnw spring-boot:run
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

---

## REST API

| Endpoint | Description |
|----------|-------------|
| `GET /api/prediction-2024?wolves={n}` | Run 10-year simulation with `n` wolves |
| `GET /api/grass-data?start={year}&end={year}` | Grass availability for a year range |
| `GET /api/load-data` | Initial populations and model parameters |

**Example response** from `/api/prediction-2024`:
```json
[
  {
    "year": 2024,
    "cattle": 375,
    "horses": 350,
    "deer": 870,
    "predators": 10,
    "grassHeight": 42.3,
    "grassMass": 237000,
    "temperature": 10.5
  },
  ...
]
```

---

## Ecological Model

### Initial Populations (2024 baseline)

| Species | Population | Body Mass (kg) | Growth Rate | Annual Consumption (kg) |
|---------|-----------|----------------|-------------|------------------------|
| Cattle  | 375       | 750            | 0.0296      | 4,603                  |
| Horses  | 350       | 450            | 0.0588      | 4,701                  |
| Deer    | 870       | 240            | 0.0513      | 2,003                  |
| Wolves  | 10        | —              | dynamic     | 1,825 (5 kg/day)       |

### Herbivore Population (per year)

```
N(t+1) = N(t) + r·N(t)·(1 - (N + a₁·N₁ + a₂·N₂) / K) - huntRate·wolves·N(t)
```

Where `K` is the carrying capacity derived from available grass mass and `a₁`, `a₂` are competition coefficients between species.

### Wolf Population (per year)

```
wolves(t+1) = wolves(t) + (conversionEfficiency × 0.5 × totalPreyKilled) - (wolves(t) / 3)
```

Wolves go extinct if the population drops below 1.5.

### Grass Model

Polynomial regression over rainfall and temperature:

```
height = -75.63 + rain·(-0.12) + temp·(26.17)
        + rain²·(2×10⁻⁶) + temp²·(-1.60) + rain·temp·(0.011)
grassMass = height × 5600 ha × 100 kg/ha
```

---

## License

Academic project — Group 7 Inholland University.
