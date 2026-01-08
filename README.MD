# FCC Broadband Map Data Methodology

> **Powering [FindBetterInternet.com](https://findbetterinternet.com)** — Helping Americans discover and compare internet service providers at their address.

---

## Overview

This repository documents our methodology for processing and scoring nationwide broadband serviceability data from the FCC Broadband Map. We transform raw FCC data into actionable insights that help consumers understand their internet options.

## Data Sources

### Primary: FCC Broadband Map

**Source:** [FCC Nationwide Data Download](https://broadbandmap.fcc.gov/data-download/nationwide-data?pubDataVer=jun2025)

The FCC Broadband Map is the authoritative source for broadband availability data in the United States. It contains provider-reported data on:
- Internet service availability at the census block level
- Technology types (Fiber, Cable, DSL, Fixed Wireless, Satellite)
- Advertised download and upload speeds
- Provider information and brand names

**Download Approach:** We download data for each state individually, then consolidate into a unified database for nationwide analysis.

### Secondary: HUD USPS Crosswalk Files

**Source:** [HUD User USPS Crosswalk](https://www.huduser.gov/portal/datasets/usps_crosswalk.html)

The HUD-USPS crosswalk files enable us to map between:
- Census Block GEOIDs
- ZIP Codes
- County/State identifiers

This allows us to provide address-level serviceability lookups and geographic aggregations.

---

## Technology Types

The FCC categorizes broadband technologies using standardized codes. We process the following technology types:

| Technology ID | Technology Type | Description |
|--------------|-----------------|-------------|
| 50 | **Fiber to the Premises** | Fiber optic connection directly to the home |
| 40 | **Cable (DOCSIS)** | Coaxial cable internet |
| 10 | **Copper (DSL)** | Digital Subscriber Line over phone lines |
| 71 | **Licensed Fixed Wireless** | Point-to-point wireless with licensed spectrum |
| 72 | **LBR Fixed Wireless** | Licensed-by-Rule fixed wireless |
| 60 | **GSO Satellite** | Geostationary satellite internet |
| 61 | **NGSO Satellite** | Non-geostationary satellite (e.g., Starlink) |

---

## Serviceability Score Methodology

### The Challenge

Not all internet connections are created equal. A 100 Mbps fiber connection provides a fundamentally different experience than a 100 Mbps satellite connection due to latency, reliability, and consistency factors.

### Our Solution: Technology-Weighted Scoring

We developed a composite scoring system that accounts for both **speed** and **technology quality**.

#### Technology Quality Multipliers

Each technology type receives a quality multiplier based on real-world performance characteristics:

| Technology | Multiplier | Rationale |
|------------|------------|-----------|
| Fiber (50) | **1.00** | Gold standard — lowest latency, highest reliability, symmetric speeds |
| Cable (40) | **0.85** | Excellent performance, shared bandwidth can cause congestion |
| Licensed Fixed Wireless (71) | **0.70** | Good speeds, weather-dependent, lower latency than satellite |
| Copper/DSL (10) | **0.65** | Reliable but speed-limited by distance from DSLAM |
| LBR Fixed Wireless (72) | **0.60** | Variable performance, interference susceptible |
| NGSO Satellite (61) | **0.40** | Low-earth orbit — better latency than GSO, weather-dependent |
| GSO Satellite (60) | **0.15** | High latency (~600ms), weather-dependent, data caps common |

#### Speed Weighting

We weight download and upload speeds to reflect typical consumer usage patterns:

```
Weighted Speed = (Download Speed × 0.70) + (Upload Speed × 0.30)
```

**Why 70/30?**
- Most consumer internet activity is download-heavy (streaming, browsing, downloads)
- Upload matters increasingly for video calls, cloud backups, and content creation
- This ratio balances typical usage while rewarding symmetric connections

### Final Score Calculation

```sql
Score = Technology_Multiplier × Weighted_Speed
```

**Example Calculations:**

| Provider | Technology | Download | Upload | Calculation | Score |
|----------|------------|----------|--------|-------------|-------|
| Fiber ISP | Fiber | 1000 | 1000 | 1.00 × (1000×0.7 + 1000×0.3) | **1000** |
| Cable ISP | Cable | 1000 | 35 | 0.85 × (1000×0.7 + 35×0.3) | **604** |
| DSL ISP | Copper | 100 | 20 | 0.65 × (100×0.7 + 20×0.3) | **49.4** |
| Starlink | NGSO Sat | 200 | 20 | 0.40 × (200×0.7 + 20×0.3) | **58.4** |

---

## Percentile Rankings

We calculate state-level percentile rankings to help users understand how their options compare:

```sql
Percentile = Running_Sum_of_Block_Counts / Total_Blocks_in_State
```

This answers the question: *"What percentage of locations in my state have internet options at or below this quality level?"*

### Interpretation

- **90th percentile**: Top 10% of service quality in the state
- **50th percentile**: Median service quality
- **10th percentile**: Bottom 10% — likely rural or underserved areas

---

## Data Pipeline

### Step 1: Ingest Raw FCC Data

Download and load state-by-state CSVs for each technology type:
- `FiberToPremises`
- `CableToPremises`
- `CopperToPremises`
- `LicensedFixedWireless`
- `LBRFixedWireless`
- `GSOSatellite`
- `NGSOSatellite`

### Step 2: Filter Residential Services

```sql
WHERE business_residential_code <> 'B'
```

We focus on residential service availability, excluding business-only offerings.

### Step 3: Create Unified Serviceability Table

Consolidate all technology types into a single table with standardized fields:
- `block_geoid` — Census block identifier
- `technology_id` — FCC technology code
- `technology` — Human-readable technology name
- `provider_id` — FCC provider identifier
- `brand_name` — Consumer-facing provider name
- `max_advertised_download_speed`
- `max_advertised_upload_speed`
- `low_latency` — Provider-reported latency indicator

### Step 4: Calculate Scores & Percentiles

Apply the scoring methodology and compute state-level percentile rankings.

---

## Database Schema

### `Serviceability` Table

| Column | Type | Description |
|--------|------|-------------|
| block_geoid | VARCHAR(15) | Census block GEOID |
| technology_id | INT | FCC technology code |
| technology | VARCHAR(50) | Technology name |
| provider_id | INT | FCC provider ID |
| brand_name | VARCHAR(100) | Provider brand |
| max_advertised_download_speed | INT | Mbps |
| max_advertised_upload_speed | INT | Mbps |
| low_latency | BIT | Latency indicator |

### `ServiceabilityScore` Table

| Column | Type | Description |
|--------|------|-------------|
| stateid | CHAR(2) | State FIPS code |
| technology_id | INT | FCC technology code |
| technology | VARCHAR(50) | Technology name |
| max_advertised_download_speed | INT | Mbps |
| max_advertised_upload_speed | INT | Mbps |
| score | DECIMAL | Calculated quality score |
| geos | INT | Count of census blocks |
| percentile | DECIMAL | State percentile ranking |

---

## Key Insights

Our analysis reveals several patterns in U.S. broadband availability:

1. **Technology Matters More Than Raw Speed**
   - A 500 Mbps fiber connection scores higher than a 1000 Mbps satellite connection due to latency and reliability factors.

2. **Urban-Rural Divide**
   - Fiber availability heavily concentrated in urban and suburban areas
   - Rural areas often limited to fixed wireless, DSL, or satellite options

3. **Provider Competition**
   - Areas with 3+ providers typically have better service options
   - Single-provider areas often have lower-tier technology available

---

## Usage

This data powers [FindBetterInternet.com](https://findbetterinternet.com), where users can:

- Go to their city pages to find the objective best providers in their city
- Compare service options with quality-adjusted scores
- Understand how their options rank vs. state/national averages
- Make informed decisions about internet service

---

## Data Freshness

- **FCC Data:** June 2025 release
- **HUD Crosswalk:** Updated quarterly
- **Refresh Cadence:** We update our database with each new FCC data release

---

## References

- [FCC Broadband Map](https://broadbandmap.fcc.gov/)
- [FCC Broadband Data Collection](https://www.fcc.gov/BroadbandData)
- [HUD USPS Crosswalk Documentation](https://www.huduser.gov/portal/datasets/usps_crosswalk.html)
- [Census GEOID Reference](https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html)

---

## License

Data sourced from public government datasets. Methodology and derived calculations are proprietary to FindBetterInternet.com.

---

<p align="center">
  <strong><a href="https://findbetterinternet.com">FindBetterInternet.com</a></strong><br>
  <em>Making broadband data accessible for everyone.</em>
</p>
