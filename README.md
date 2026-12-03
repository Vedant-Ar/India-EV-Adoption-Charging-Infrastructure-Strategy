# India EV Adoption & Charging Infrastructure Strategy

> **A state-level assessment of India's EV market, adoption dynamics and public charging infrastructure distribution (2020–2025).**

## Executive summary

India's electric-vehicle market expanded rapidly between 2020 and 2025, but adoption and the listed public charging infrastructure are not distributed uniformly across states. This project brings together vehicle-registration data, public charging records and projected population data to assess market growth, vehicle-segment composition, geographic concentration and the relationship between EV registrations and charging-infrastructure representation.

The analysis combines seven datasets covering **36 states and Union Territories**, including **7.49 million EV registrations**, **143.36 million total vehicle registrations** and **31,213 listed charging records**. It finds that annual EV registrations increased **18.7×**, EV penetration rose from **0.64% to 8.05%**, and two- and three-wheelers accounted for **93.88%** of category-wise EV registrations. The integrated assessment also identifies a **25× difference** between Goa and Bihar in listed charging records per million projected residents.

The findings are intended to inform further investigation and evidence-led infrastructure planning. The indicators are comparative measures; they do not independently establish charger utilisation, operational status, accessibility or an actual infrastructure shortage.

## 1. Project context

### What is this project about?

This project examines the development of India's electric-vehicle market and the geographic distribution of public charging infrastructure. It moves beyond national growth figures to investigate how adoption differs by state, which vehicle categories account for registrations, how charging records are distributed across states and districts, and whether infrastructure representation varies in line with EV registrations and population.

The analysis is structured as a business case study: identify the scale and composition of the market, assess geographic concentration, integrate demand-side and infrastructure-side indicators, and develop a shortlist of regions that merit closer infrastructure assessment.

### Why this project?

National EV growth alone is not sufficient to guide infrastructure decisions. A state with a large number of registrations may also have a large population and vehicle market; another state may have fewer registrations but a higher EV penetration rate. Similarly, a high count of charging records does not necessarily mean that infrastructure is evenly distributed across a state's population or districts.

The project was selected to explore these differences using multiple datasets rather than relying on a single headline metric. It combines market size, adoption intensity, vehicle mix, charging-record distribution and population-normalised comparisons to build a more nuanced view of India's EV ecosystem.

### Core business question

**How should India assess regional priorities for public charging-infrastructure planning in light of differences in EV adoption, market size, vehicle composition and the geographic distribution of listed charging infrastructure?**

## 2. Business questions addressed

1. How rapidly did India's EV market expand between 2020 and 2025, and how did EV penetration change relative to total vehicle registrations?
2. Are there recurring monthly patterns in EV registrations, and how do monthly and year-on-year growth rates vary?
3. Which states lead in absolute EV registrations, and which lead in EV penetration?
4. How concentrated is EV adoption across states, and what share of registrations is represented by the largest markets?
5. Which vehicle categories account for the majority of EV registrations?
6. How are listed public charging records distributed across states, ownership groups, charging-point operators, charger types and districts?
7. Do states with higher EV registrations also have more listed charging records?
8. How does charging-record representation change after adjusting for projected population?
9. Which states show relatively high EV registrations per listed charging record and therefore merit further investigation?

## 3. Data scope and sources

The analysis uses seven datasets assembled from public and government sources.

| Dataset | Source | Analytical use |
|---|---|---|
| Annual EV registrations by state (2020–2025) | VAHAN Public Dashboard | State-level EV market size and adoption |
| Annual total vehicle registrations by state (2020–2025) | VAHAN Public Dashboard | EV penetration denominator |
| Monthly EV registrations by state (2020–2025) | VAHAN Public Dashboard | Monthly trends, MoM and YoY analysis |
| Monthly total vehicle registrations by state (2020–2025) | VAHAN Public Dashboard | Monthly comparison with the wider vehicle market |
| EV registrations by vehicle category (2020–2025) | VAHAN Public Dashboard | Segment mix and category trends |
| Public charging infrastructure records | Bureau of Energy Efficiency (BEE) | State, operator, ownership, charger and district analysis |
| Projected population by state/UT for 2025 | Government of India, Population Projection Report 2011–2036 | Population-normalised infrastructure comparison |

### Source links

- **VAHAN Public Dashboard:** https://www.analytics.parivahan.gov.in/analytics/publicdashboard/vahan
- **BEE – E-Mobility:** https://beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345
- **BEE charging infrastructure snapshot (PDF):** http://beeindia.gov.in/WriteReadData/RTF1984/EV_PCS_Data_29277.pdf
- **Population Projection Report 2011–2036:** https://www.mohfw.gov.in/sites/default/files/Population%20Projection%20Report%202011-2036%20-%20upload_compressed_0.pdf

### Data scope and definitions

- VAHAN EV registrations include the selected electric vehicle fuel types **ELECTRIC (BOV)** and **PURE EV**. Hybrid vehicles are not included in this EV definition.
- Registrations are **new registration flows during a period**, not the number of active EVs on the road.
- The BEE charging dataset is a snapshot dated **26 October 2025**. The analysis retains **31,213 listed charging records** after exact duplicate-row removal. A record should not automatically be interpreted as a unique, independently verified physical charging station.
- The BEE file contains **35,440 listed connectors** across the 31,213 records. Record count and connector count are different measures.
- Population values are **2025 projections** from the Government of India's 2019 report, not actual 2025 Census counts.
- EDA 5 uses **January–October 2025 EV registrations** to align the registration period as closely as possible with the 26 October 2025 infrastructure snapshot.

## 4. Methodology and analytical workflow

1. **Data acquisition:** Collected annual and monthly VAHAN registration data, BEE charging infrastructure records and state/UT population projections.
2. **Data quality assessment:** Checked dataset dimensions, data types, missing values, duplicate rows, category consistency and state-name variations.
3. **Cleaning and standardisation:** Standardised state labels, converted numeric fields, retained unresolved missing values where imputation was not justified, and removed exact duplicate BEE rows.
4. **Data integration:** Combined monthly EV and total vehicle registrations using state, year, month and month number. EDA 5 then integrated state-level EV registrations, charging records and projected population across all 36 states/UTs.
5. **Exploratory analysis:** Applied aggregation, growth calculations, market-share analysis, rankings, correlation analysis and population-normalised ratios.
6. **Visual communication:** Used time-series charts, bar charts, Pareto analysis, scatter plots, pie/donut charts and correlation heatmaps to communicate patterns and comparisons.

### Key analytical measures

**EV penetration**

`EV Penetration (%) = (EV Registrations / Total Vehicle Registrations) × 100`

**Year-on-year growth**

`YoY Growth (%) = ((Current Year Registrations / Previous Year Registrations) − 1) × 100`

**Compound annual growth rate**

`CAGR (%) = ((Ending Value / Beginning Value)^(1 / Number of Years) − 1) × 100`

**State contribution to EV registrations**

`State Contribution (%) = (State EV Registrations / National EV Registrations) × 100`

**Charging-record density**

`Charging Records per Million = (Listed Charging Records / Projected Population) × 1,000,000`

**EV registrations per listed charging record**

`EVs per Charging Record = EV Registrations / Listed Charging Records`

The final two measures are comparative indicators, not direct measures of charger utilisation, sufficiency, accessibility or operational capacity.

---

## 5. Exploratory data analysis and findings

### EDA 1 — National EV market growth (2020–2025)

**Business question:** How quickly is India's EV market expanding, and is EV adoption gaining share of the overall vehicle market?

The annual EV and total-vehicle datasets were aggregated to calculate annual registrations, EV penetration and year-on-year growth. CAGR was used to summarise the overall change across the five-year interval.

**Key findings**

- Annual EV registrations increased from **125,973 in 2020** to **2,356,813 in 2025**, an expansion of approximately **18.7×**.
- EV registrations recorded a **79.64% CAGR** over 2020–2025.
- EV penetration increased from **0.64% in 2020** to **8.05% in 2025**.
- EV year-on-year growth peaked at **210.52% in 2022**, then moderated to **16.31% in 2025**.
- In 2025, EV registrations still grew faster than total vehicle registrations: **16.31% versus 7.54%**.

**Interpretation**

The market continued to expand, but the rate of annual growth moderated after the exceptionally high growth recorded in 2022. Penetration is therefore an important complement to growth rates: it indicates the EV share of new vehicle registrations and provides context that percentage growth alone cannot provide.

**Business implication**

Infrastructure planning should account for both the expanding EV registration base and the pace at which EVs are gaining share of new vehicle registrations. National growth, however, does not reveal where infrastructure is most unevenly represented; that requires state-level analysis.

**Visualisations**

![Annual EV registrations](assets/eda/01_annual_ev_registrations.png)

![EV penetration trend](assets/eda/02_annual_ev_penetration.png)


| Visual | Purpose |
|---|---|
| Annual EV registrations | Shows the scale and trajectory of EV market expansion |
| EV penetration trend | Tracks EV share of total new vehicle registrations |

### EDA 2 — Monthly EV trends and seasonality (2020–2025)

**Business question:** Are EV registrations distributed evenly across the year, or do recurring monthly patterns emerge?

Monthly EV registrations were aggregated nationally. Month-on-month growth was used to compare consecutive months, while year-on-year growth compared each month with the corresponding month in the previous year. Average monthly registrations and average contribution to annual registrations were also examined.

**Key findings**

- **October** recorded the highest average monthly EV registrations at approximately **131,408**.
- **November** recorded the highest average contribution to annual EV registrations at **10.98%**.
- October and December also showed relatively high average monthly contributions.
- **April** recorded the lowest average monthly contribution at approximately **5.59%**.
- April and May 2020 showed exceptionally low registrations during the COVID-19 disruption, which creates a low comparison base for subsequent year-on-year growth rates.

**Interpretation**

The October–December period appears stronger in the historical monthly profile. This pattern may be associated with festive-season purchases, promotional activity or product launches, but the notebook does not test these explanations; they should be treated as hypotheses rather than established causes.

The analysis also demonstrates why unusually high year-on-year growth rates should be interpreted alongside absolute registrations and EV penetration. A high percentage increase can arise from a relatively small starting base.

**Business implication**

Monthly patterns can inform the timing of monitoring and demand assessment. However, the six-year historical pattern should not be treated as a forecast, and the 2020 disruption should be considered when interpreting growth comparisons.

**Visualisations**

![Monthly MoM and YoY growth](assets/eda/03_monthly_mom_yoy_growth.png)

![Monthly growth comparison](assets/eda/04_monthly_growth_comparison.png)

![Monthly EV registrations](assets/eda/03_monthly_ev_registrations.png)

![Average monthly contribution](assets/eda/04_average_monthly_contribution.png)


| Visual | Purpose |
|---|---|
| Monthly EV registration trend | Shows month-by-month movement over the six-year period |
| Average monthly contribution | Compares each month's average share of annual EV registrations |
| MoM and YoY growth series | Distinguishes short-term movement from same-month annual comparisons |

### EDA 3 — State-wise EV adoption and market concentration (2020–2025)

**Business question:** Is EV adoption distributed evenly across India, or concentrated in a limited number of states? Do the largest EV markets also have the highest penetration?

State-level EV registrations were aggregated across 2020–2025 and compared with total vehicle registrations. The analysis examined state rankings, national contribution, cumulative contribution, absolute growth, CAGR and EV penetration. Market size and penetration were compared rather than treated as interchangeable measures.

**Key findings**

- **Uttar Pradesh** was the largest EV market with **1,313,766 registrations**, representing approximately **17.53%** of the six-year total.
- **Maharashtra** and **Karnataka** ranked second and third, with **875,479** and **674,367** registrations, respectively.
- The top five states accounted for approximately **50.44%** of cumulative EV registrations; the top ten accounted for **74.19%**.
- **Tripura** recorded the highest six-year aggregate EV penetration, while **Delhi** and **Goa** were also among the leading states by this measure.
- Uttar Pradesh recorded the largest absolute increase in EV registrations between 2020 and 2025.
- High CAGR values in states with very small initial registration bases require caution; absolute growth provides necessary context.

**Interpretation**

The results reveal two distinct dimensions of adoption:

- **Market size** identifies where the largest volumes of EV registrations are occurring.
- **EV penetration** identifies where EVs account for a larger share of new vehicle registrations.

A state can rank highly on one measure without leading on the other. Therefore, state prioritisation should not rely on absolute EV registrations alone.

**Business implication**

Large-volume markets such as Uttar Pradesh, Maharashtra and Karnataka are important when assessing the scale of potential charging demand. High-penetration markets such as Tripura, Delhi and Goa warrant a different lens: their adoption intensity may be significant even when their absolute registration volumes are smaller.

**Visualisations**

![Top states by EV registrations](assets/eda/05_top_states_ev_registrations.png)

![Top states by EV penetration](assets/eda/06_top_states_ev_penetration.png)

![State contribution Pareto chart](assets/eda/07_state_contribution_pareto.png)

![EV penetration change from 2020 to 2025](assets/eda/08_penetration_change_2020_2025.png)

![State market size versus EV penetration](assets/eda/09_market_size_vs_penetration.png)


| Visual | Purpose |
|---|---|
| Top 10 states by EV registrations | Identifies the largest EV markets |
| Top 10 states by EV penetration | Identifies states with the highest relative adoption |
| State contribution Pareto chart | Shows how much of national adoption is concentrated in leading states |
| Penetration change, 2020 vs 2025 | Compares improvement in EV adoption across states |
| Market size vs EV penetration scatter plot | Distinguishes large markets from high-penetration markets |

### Vehicle-category analysis — EV adoption by vehicle segment (2020–2025)

**Business question:** Which vehicle categories account for India's EV registrations, and what does the category mix imply for understanding the market?

The annual category dataset was reshaped for year-wise analysis and aggregated to calculate cumulative registrations and category contribution. Five major categories were highlighted in the visual analysis while all categories were retained in the source dataset.

**Key findings**

- **Two-wheelers:** **4,314,796 registrations (57.88%)**.
- **Three-wheelers:** **2,683,799 registrations (36.00%)**.
- **Four-wheelers:** **418,796 registrations (5.62%)**.
- Goods vehicles and public service vehicles contributed approximately **0.30%** and **0.20%**, respectively.
- Two- and three-wheelers together represented approximately **93.88%** of category-wise EV registrations.

**Interpretation**

The category mix is heavily weighted towards two- and three-wheelers. This is a central characteristic of the registration data and should inform how the market is segmented in subsequent analysis. The category distribution alone does not establish the charging behaviour or infrastructure requirements of each vehicle segment.

**Business implication**

Charging-infrastructure planning should not assume that India's EV market is primarily made up of private electric cars. The dominant two- and three-wheeler segments deserve explicit consideration, while the smaller four-wheeler and commercial categories should be assessed according to their own usage and charging needs.

**Visualisations**

![EV registrations by vehicle category](assets/eda/10_ev_registrations_by_category.png)

![EV category mix](assets/eda/11_category_mix.png)

![Annual EV registrations by major category](assets/eda/12_annual_category_trends.png)


| Visual | Purpose |
|---|---|
| Cumulative EV registrations by category | Compares the scale of each vehicle segment |
| Category contribution chart | Highlights the share of each category in total category-wise registrations |
| Annual registrations by major category | Shows how the leading vehicle segments evolved from 2020 to 2025 |

**Data reconciliation note:** The category-wise dataset totals **7,455,264** registrations, while the state-wise EV dataset totals **7,492,414**. The difference is **37,150 registrations** (approximately 0.5%). These totals are not silently combined; the discrepancy should be reconciled against the source extracts and reporting dimensions before producing a single consolidated total.

### EDA 4 — Public charging infrastructure analysis

**Business question:** How are listed public charging records distributed across states, ownership groups, operators, charger types and districts?

The BEE snapshot was assessed for missing values, duplicates, inconsistent state labels and numeric-field quality. The cleaned dataset contains **31,213 listed charging records** and **35,440 listed connectors**. Analysis was conducted at state, operator, charger-type and district levels.

#### 4.1 Data quality and preparation

- The cleaned file contains **31,213 records** and **12 fields**.
- The source extraction contained 39,641 rows; **8,428 exact duplicate rows** were removed.
- State-name variations were standardised to 36 state/UT labels for analysis.
- Three city/village values and one longitude value were missing in the inspected data; missing information was not filled without verification.
- **185 Connector Rating values** were missing, all associated with combination charger types. These were retained as missing rather than imputed using unrelated ratings.
- The dataset contains **70 CPO name labels**, **19 charger-type labels** and **1,288 distinct district labels**. District labels should not be interpreted as a verified count of current administrative districts.

#### 4.2 State-wise distribution

**Key findings**

- Karnataka ranked first with **6,325 charging records**, followed by Maharashtra (**4,513**), Uttar Pradesh (**2,433**) and Delhi (**2,134**).
- The top two states accounted for **34.72%** of all listed records; the top four accounted for **49.35%**.
- The top ten states represented approximately **77.47%** of listed charging records.
- Very low record counts were observed in several smaller states and UTs, including Ladakh and Lakshadweep.

**Interpretation:** Listed charging infrastructure is geographically concentrated. A high state-level count does not, by itself, establish broad geographic coverage within that state.

#### 4.3 Government and private ownership

| Ownership classification | Listed records | Share of records | Listed connectors |
|---|---:|---:|---:|
| Government | 18,720 | 59.98% | 22,605 |
| Private | 12,493 | 40.02% | 12,835 |
| **Total** | **31,213** | **100%** | **35,440** |

The ownership split varies substantially by state. For example, the listed records in Karnataka and Delhi were predominantly private, while Uttar Pradesh and Tamil Nadu had a much larger government-listed share.

**Interpretation:** The national ownership split conceals considerable state-level variation. Public-sector and private-sector participation should therefore be assessed geographically, not only at the national level.

#### 4.4 Charging Point Operator (CPO) concentration

| CPO label | Listed records | Share |
|---|---:|---:|
| IOCL | 8,045 | 25.77% |
| UJOY | 7,238 | 23.19% |
| BPCL | 6,501 | 20.83% |
| HPCL | 2,298 | 7.36% |
| Tata Power | 1,954 | 6.26% |

The top three CPO labels accounted for **69.79%** of listed charging records; the top four accounted for **77.15%**.

**Interpretation:** The BEE snapshot shows substantial concentration among a small number of operator labels. These are dataset labels and should not be interpreted as a verified ranking of market share, utilisation or operational capacity.

#### 4.5 Charger-type and connector distribution

- **LEV AC Charge point** was the most frequently listed charger type, with **13,612 records (43.61%)**.
- CCS represented **13.50%**, and Type-II AC represented **10.65%**.
- The top three charger-type labels accounted for approximately **67.76%** of records.
- **27,181 records (87.08%)** listed one connector; 3,837 listed two and 195 listed three.
- The dataset contained **35,440 connectors**, averaging approximately **1.14 connectors per record**.

**Interpretation:** The listed infrastructure is dominated by LEV AC charge-point records, while connector configurations vary. Charger-type counts should not be directly translated into vehicle compatibility or charging capacity without additional technical and operational data.

#### 4.6 District-level distribution

The district-level aggregation produced approximately **1,300 state–district groups** and **1,288 distinct district labels**.

- **Bengaluru Urban** led with **4,695 records**.
- **Pune** ranked second with **2,041 records**.
- Together, Bengaluru Urban and Pune represented approximately **21.58%** of all listed charging records.
- Other prominent district labels included Mumbai, West Delhi, South Delhi, Ernakulam and Hyderabad.

**Interpretation:** Charging records are concentrated not only across states but also within selected urban districts. However, district-name standardisation and administrative-boundary validation are required before treating the district counts as definitive geographic coverage measures.

**Visualisations**

![Charging records by state](assets/eda/13_charging_records_by_state.png)

![Government and private ownership mix](assets/eda/14_government_private_mix.png)

![Top charging point operators](assets/eda/15_top_charging_point_operators.png)

![Charger type distribution](assets/eda/16_charger_type_distribution.png)

![Connector distribution](assets/eda/17_connector_distribution.png)

![Top districts by charging records](assets/eda/18_top_districts_charging_records.png)

![District labels and charging record distribution](assets/eda/19_district_label_coverage_vs_records.png)

![Charging infrastructure correlation heatmap](assets/eda/20_charging_infrastructure_correlation.png)


| Visual | Purpose |
|---|---|
| Top 10 states by charging records | Compares state-level infrastructure representation |
| Government vs private distribution | Shows ownership composition |
| Top CPOs by listed records | Highlights operator concentration |
| Charger-type distribution | Shows the composition of charger records |
| Connector distribution | Compares records by connector count |
| Top 15 districts | Identifies district-level concentration |
| District labels vs charging records | Compares recorded district coverage with record volume |
| Infrastructure correlation heatmap | Examines relationships among record, connector and district-label counts |

### EDA 5 — Integrated EV adoption vs charging infrastructure

**Business question:** Is listed charging infrastructure distributed in line with EV adoption and population across Indian states?

This is the integrated stage of the analysis. It combines the state-level EV adoption results from EDA 3, the BEE charging-record data from EDA 4 and the 2025 projected population dataset.

The three datasets were standardised and merged across **all 36 states/UTs**, with no unmatched states in the final merge. EV registrations were restricted to **January–October 2025** to align the registration period as closely as possible with the BEE snapshot dated 26 October 2025.

#### 5.1 EV registrations vs listed charging records

The state-level scatter plot compares EV registrations with listed charging records.

**Finding:** The Pearson correlation between state EV registrations and charging records was **0.774**, indicating a positive association.

**Interpretation:** States with more EV registrations generally tend to have more listed charging records. However, the relationship is not uniform, and correlation does not establish that EV registrations cause infrastructure deployment or vice versa.

#### 5.2 Population-normalised charging-record density

To account for differences in state population, charging records were divided by projected 2025 population and expressed per million residents.

**Key findings**

- **Goa ranked first** with **103.08 listed charging records per million population**.
- **Delhi ranked second** at **96.36**.
- **Karnataka ranked third** at approximately **92.28**.
- **Maharashtra ranked fifth** at approximately **35.17**.
- **Bihar ranked 35th** at **4.14**, the second-lowest state/UT value in the comparison.

The difference between Goa and Bihar was approximately **25×**.

**Interpretation:** Absolute charging-record counts and population-normalised density can produce very different state rankings. Goa's leading density reflects a small population denominator as well as its listed records; the measure should not be interpreted as proof of adequate coverage. Similarly, Bihar's low density signals a reason for closer investigation, not conclusive evidence of a shortage.

#### 5.3 EV registrations per listed charging record

This ratio compares January–October 2025 EV registrations with the BEE listed charging-record count.

**Selected findings**

- **Assam:** approximately **194.66 EV registrations per listed charging record**, ranking second-highest.
- **Bihar:** approximately **182.99**, ranking third-highest.
- **Tripura:** approximately **148.12**, ranking fourth-highest.
- **Uttar Pradesh:** approximately **136.65**, ranking fifth-highest.
- **Karnataka:** approximately **27.09**, reflecting a much lower ratio despite having the highest listed record count.

**Interpretation:** Assam, Bihar and other high-ratio states warrant further investigation into the location, type, operational status and capacity of listed charging infrastructure. The ratio is not a utilisation metric: it does not measure active EV stock, charging sessions, connector throughput or actual charger availability.

**Visualisations**

![EV registrations versus charging records](assets/eda/21_ev_adoption_vs_charging_records.png)

![Charging records per million population](assets/eda/22_charging_records_per_million.png)

![EV registrations per listed charging record](assets/eda/23_ev_registrations_per_charging_record.png)


| Visual | Purpose |
|---|---|
| EV registrations vs charging records scatter plot | Assesses the state-level association between EV adoption and listed infrastructure |
| Charging records per million population | Compares population-normalised infrastructure representation |
| EV registrations per listed charging record | Identifies states with relatively high EV registrations compared with listed records |

---

## 6. Consolidated findings

1. **EV adoption has expanded substantially:** annual registrations rose from **125,973 in 2020** to **2.36 million in 2025**, while penetration increased from **0.64% to 8.05%**.
2. **Growth is moderating but remains positive:** EV registration growth slowed to **16.31% in 2025**, yet remained above total vehicle-registration growth of **7.54%**.
3. **The market is segment-concentrated:** two- and three-wheelers account for **93.88%** of category-wise EV registrations.
4. **EV adoption is concentrated geographically:** the top ten states account for **74.19%** of cumulative registrations.
5. **Charging records are also concentrated:** the top ten states account for approximately **77.47%** of BEE listed charging records, with Bengaluru Urban and Pune alone representing **21.58%**.
6. **Operator representation is concentrated:** the top three CPO labels account for **69.79%** of listed records.
7. **Population adjustment changes the infrastructure picture:** Goa has the highest listed charging-record density, while Bihar ranks near the bottom, illustrating why absolute record counts alone are insufficient.
8. **Some high-adoption states have high EV-to-record ratios:** Assam and Bihar rank second and third, respectively, warranting further investigation into infrastructure distribution and operational capacity.
9. **A positive correlation is not a complete infrastructure assessment:** the **0.774** correlation indicates association across states, but does not explain local accessibility, capacity or utilisation.

## 7. Strategic recommendations

The recommendations below are **screening priorities for further assessment**, not definitive site-selection or investment decisions. The available data does not include charging sessions, utilisation, uptime, connector-level availability, power capacity, traffic flows, land costs or detailed travel patterns.

### 7.1 Use a differentiated state-prioritisation framework

Evaluate states across at least three dimensions: absolute EV registrations, EV penetration and population-normalised charging-record density. This avoids prioritising solely by market size or a single ratio.

- **Large-volume markets:** Uttar Pradesh, Maharashtra and Karnataka should remain central to demand-scale assessments.
- **High EV-to-record ratios:** Assam and Bihar merit detailed validation of charging coverage, location and operational status.
- **High-penetration markets:** Tripura, Delhi and Goa should be assessed for their distinct adoption and infrastructure profiles.

### 7.2 Investigate geographic concentration within states

State-level totals can conceal local gaps. The concentration observed in Bengaluru Urban and Pune supports a district- and corridor-level review before selecting new locations. Validate district labels against a consistent administrative geography and add traffic, fleet and travel-demand information.

### 7.3 Match infrastructure assessment to vehicle-segment composition

With two- and three-wheelers contributing **93.88%** of category-wise EV registrations, infrastructure planning should explicitly assess the charging needs, operating patterns and charging preferences of these segments. Four-wheelers and commercial vehicles should be assessed separately rather than assumed to have identical requirements.

### 7.4 Validate operator and ownership coverage

The concentration among the top three CPO labels and the variation in government/private representation across states justify an operator-level review. Confirm whether listed records are operational, accessible to the public, maintained and correctly classified before using them in deployment decisions.

### 7.5 Build a stronger infrastructure-demand evidence base

For investment-grade decisions, supplement the current datasets with:
- Charging-session volume and energy dispensed.
- Charger uptime, downtime and maintenance history.
- Connector-level availability and power ratings.
- Location coordinates validated against administrative boundaries.
- Road traffic, intercity corridors, fleet depots and urban mobility demand.
- EV stock estimates or active-vehicle data, where available.
- Land, grid-connection and installation costs.

These additions would help move from comparative screening indicators towards a more complete assessment of infrastructure adequacy and site-level investment potential.

## 8. Limitations and interpretation safeguards

- **Registration flows are not active vehicle stock.** The VAHAN measures used here represent registrations during each period, not the number of EVs currently in operation.
- **BEE records are not verified unique stations.** The analysis counts listed records after exact duplicate-row removal. Multiple records may relate to the same location or site but different charger types/configurations.
- **The infrastructure file is a snapshot.** The BEE dataset is dated 26 October 2025 and does not support historical infrastructure-growth analysis.
- **Population is projected.** The 2025 state/UT population values are projections from the Government of India's 2019 report, not observed 2025 Census values.
- **Ratios are proxies.** Charging records per million and EV registrations per record do not measure utilisation, operational availability, accessibility, charging capacity or actual shortage.
- **Correlation is not causation.** The 0.774 state-level correlation indicates association only.
- **Category and state-wise EV totals differ.** The category-wise total is 7,455,264 compared with 7,492,414 in the state-wise dataset. The 37,150 difference should be reconciled before combining the totals.
- **District labels require validation.** The 1,288 distinct district labels are dataset labels, not a verified count of current administrative districts.
- **Geographic and temporal alignment is approximate.** January–October 2025 registrations are compared with an infrastructure snapshot from 26 October 2025; this is a close period match, not a perfect point-in-time measure.

## 9. Repository structure

The repository is organised to separate source data, cleaned outputs, analysis notebooks, SQL work and dashboard deliverables.

```text
India_EV_Analytics_Project/
│
├── README.md
├── DATA_SOURCES.md
│
├── 01_Raw_Data/
│   ├── VAHAN_EV_Registrations/
│   ├── VAHAN_Total_Registrations/
│   ├── VAHAN_Monthly_Data/
│   ├── EV_Category_Data/
│   ├── BEE_Charging_Infrastructure/
│   └── Population_Projections/
│
├── 02_Cleaned_Data/
│   ├── EV_Charging_Stations_Cleaned.xlsx
│   └── India_EV_Market_Monthly_2020_2025.xlsx
│
├── 03_Python_Notebooks/
│   └── 01_Cleaning.ipynb
│
├── 04_SQL_Analysis/
│
├── 05_PowerBI/
│
├── 06_Reports_and_Insights/
│
└── assets/
    └── eda/
```

*Adjust the folder names in this diagram to match the final repository before publishing.*

## 10. Tools and technologies

- **Python:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Data preparation:** Excel, CSV, Jupyter Notebook
- **Data sources:** VAHAN, Bureau of Energy Efficiency, Government of India population projections

SQL and Power BI folders are reserved for subsequent stages of the project and should be populated when those analyses and dashboard deliverables are complete.

## 11. Conclusion

India's EV market has moved from a relatively small registration base to a substantially larger market in six years. Yet the growth is not uniform across vehicle segments or states, and the listed public charging infrastructure is geographically concentrated. The integrated analysis demonstrates why market size, penetration, population and infrastructure distribution must be considered together.

The most important conclusion is not that one state definitively has enough or too little infrastructure. Rather, the evidence identifies **where further investigation should be prioritised**: large-volume markets require demand-scale planning; states with high EV registrations relative to listed charging records warrant infrastructure validation; and concentrated urban clusters require finer-grained geographic assessment.

A robust investment strategy should combine these screening insights with verified operational, utilisation, grid, traffic and cost data before committing capital.

---

## 12. How to reproduce the analysis

1. Clone or download this repository.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```

3. Place the source datasets in the corresponding `01_Raw_Data/` folders.
4. Update file paths in the notebook to match your local directory structure.
5. Open and run `03_Python_Notebooks/01_Cleaning.ipynb` in Jupyter Notebook or JupyterLab.
6. Review the generated cleaned datasets, summary tables and visualisations.

**Reproducibility note:** The original notebook contains local file paths. These should be converted to relative paths or a configurable project data directory before the notebook is run on another machine.

## Author

**India EV Adoption & Charging Infrastructure Strategy**  
A data analytics case study focused on EV market intelligence, state-level adoption patterns and public charging infrastructure assessment.
