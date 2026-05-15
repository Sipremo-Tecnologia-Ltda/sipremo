# Sipremo — Climate Decision Intelligence Platform

> *Translating climate complexity into actionable, real-time intelligence.*

---

## Overview

Sipremo is an AI-driven predictive intelligence platform that forecasts **when, where, and what** climate events will occur with hyperlocal precision resolution. The platform translates trillions of atmospheric and environmental data points into facility-level risk scores, automated early warnings, and coordinated response protocols for health authorities, civil defense agencies, and frontline workers.

This repository documents Sipremo's **technical architecture, open data integrations, API reference, and sample datasets** in support of the UNICEF Venture Fund Climate Ventures application. The core AI engine is proprietary; this repository focuses on the open interfaces and data ecosystem that connect Sipremo to public health and disaster resilience infrastructure.

---

## Problem Statement

In the Global South, health systems face a critical **Information-Action Gap**: national weather forecasts lack the hyperlocal resolution needed to protect specific health facilities, schools, and communities. Without granular, predictive data, resource allocation remains reactive. For children, this means:

- Preventable exposure to extreme heat, flooding, and air quality crises
- Disrupted access to pediatric care during climate-driven surges
- Delayed emergency response when facilities become isolated by floodwaters
- Lost cold-chain medical supplies during unforecast extreme weather events

Sipremo addresses this by providing facility-level vulnerability scores and automated early warnings that give health authorities the predictive lead time needed to act **before** a hazard arrives.

---

## Solution Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        DATA INGESTION LAYER                      │
│  Satellites · Radar · Weather Stations · IoT Sensors · Public DB │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                     SIPREMO AI ENGINE (Proprietary)              │
│   ML Risk Models · Atmospheric Forecasting · Anomaly Detection   │
│   Vulnerability Mapping · Facility-Level Risk Scoring    │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                    INTELLIGENCE OUTPUT LAYER                     │
│   REST API · Real-Time Dashboard · Automated Alert Module        │
└──────────┬──────────────────────────┬───────────────────────────┘
           │                          │
┌──────────▼──────────┐   ┌───────────▼────────────────────────────┐
│   Health Authorities │  │  Frontline Workers / Community Leaders│
│   Civil Defense      │      
│   Local Government   │  │       
└─────────────────────┘   └────────────────────────────────────────┘
```

---

## Key Capabilities

| Capability | Description |
|---|---|
| **Hyperlocal Forecasting** | Risk predictions high resolution for floods, extreme heat, storms, landslides, air quality, drought and more |
| **Facility-Level Vulnerability Scores** | Risk scores mapped against health facility and school registries |
| **Early Warning System** | Automated alerts delivered 6–48 hours in advance via API, dashboard, and mobile channels |
| **Coordinated Response Module** | Automates multi-stakeholder emergency coordination with full traceability |
| **Predictive Surge Planning** | Models for heatwave onset, respiratory disease spikes, and seasonal health anomalies |
| **API-First Architecture** | Cloud-native, no hardware required, integrates with existing health information systems |

---

## Open Data Integration

Sipremo is committed to the open data ecosystem. The platform actively integrates and contributes to the following public data sources:

- **OpenStreetMap** — Base infrastructure mapping for health facilities, schools, and road networks
- **INMET (Brazil)** — National meteorological observation network
- **NOAA / ERA5 (ECMWF)** — Global atmospheric reanalysis datasets
- **NASA FIRMS** — Active fire and wildfire monitoring
- **Copernicus Emergency Management Service** — Satellite-based flood and disaster mapping
- **Brasil.io / DataSUS** — Brazilian public health facility geodata
- **OpenAQ** — Global open air quality data


## API Reference (Public Endpoints)

Base URL: `https://api.sipremo.com/v1`

| Endpoint | Method | Description |
|---|---|---|
| `/risk/facility/{id}` | GET | Current risk score for a specific health facility |
| `/risk/region` | POST | Vulnerability map for a defined geographic region |
| `/alerts/active` | GET | All active alerts for subscribed facilities |
| `/forecast/hazard` | POST | 6–48h hazard forecast for coordinates |
| `/data/open/facilities` | GET | Public health facility dataset (OpenStreetMap-derived) |



---

## Technical Credentials

- **TRL 7–8** — Commercially deployed in real-world critical infrastructure
- **UN AI for Good** — Global stage winner, AI for Climate Action
- **TCFD Member** — First South American company to join
- **CMINE Member** — First non-European organization admitted
- **IE Business School** — Top public-sector innovator, 3 consecutive years

---

## Open Source Commitment

While Sipremo maintains a proprietary AI core to ensure institutional-grade security and reliability, we are deeply committed to the open data ecosystem. We:

- Actively integrate and attribute OpenStreetMap and public national databases
- Publish open data schemas for all output formats (see above)
- Are open to API-based data-sharing models with UNICEF and public health research institutions
- Support interoperability with existing health information systems (DHIS2, OpenMRS)
- Align with the spirit of Digital Public Goods through data transparency and open interfaces

---

## Contact

**Sipremo Inc.**
Florida, USA · São Paulo, Brazil

- Website: [sipremo.com](https://www.sipremo.com)
- Partnership inquiries: contact@sipremo.com
- UNICEF Venture Fund contact: Gabriel Savio, CEO — gabriel@sipremo.com
- LinkedIn: [linkedin.com/company/sipremo](https://www.linkedin.com/company/sipremo)

---

*This repository is maintained for transparency and partnership purposes. Core AI models, training data, and proprietary algorithms are not included. Documentation is licensed under CC BY 4.0.*
