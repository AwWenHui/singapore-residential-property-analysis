# Singapore Residential Property Price Analysis (2006–2015)

A data analytics and visualisation project analysing Singapore residential property transactions from 2006 to 2015. The project explores how property type, location, floor level and nearby amenities relate to residential property prices, and identifies areas that offer better value for money.

**Course:** Data Analytics & Visualisation (DAVI), Diploma in Applied AI & Analytics, Singapore Polytechnic  
**Type:** Individual project  
**Tools:** Python, pandas, Jupyter Notebook, Tableau

## Project Goal

The project aimed to analyse Singapore residential property transactions from 2006 to 2015 to understand factors associated with property prices.

The analysis focused on:
- Exploring property price trends across different property types.
- Comparing average property prices across planning areas.
- Investigating the relationship between floor level and property prices.
- Examining nearby amenities and their relationship with property prices.
- Identifying planning areas that offer better value for money.

## Project Overview & Key Findings

The analysis identified property type, location and floor level as important factors associated with residential property prices.

| Analysis | Key Finding |
|---|---|
| Property prices by type | In 2015, Condominium averaged approximately $1,289 psf and Apartment approximately $1,286 psf, compared with HDB flats at approximately $421 psf. |
| Property prices by location | Orchard recorded approximately $2,896 psf, Newton approximately $2,166 psf and Downtown Core approximately $1,916 psf. |
| Price distribution by floor level | Median property prices generally increased with floor level, although the highest prices did not rise consistently across higher floors. |
| Nearby amenities and property prices | There was a weak positive relationship between the number of nearby amenities and property prices. |
| Value-for-money planning areas | Jurong West averaged approximately $434 psf, Jurong East $480 psf and Woodlands $376 psf. |

## Recommendations

Based on the analysis:

- Buyers with tighter budgets could consider non-central planning areas for more affordable housing options.
- Jurong East offers a reasonable balance, with an average price of approximately $480 psf, 16 nearby amenities and an average travel time of 60 minutes to Raffles Place.
- Woodlands offers a lower average price of approximately $376 psf, although its average travel time to Raffles Place is longer at approximately 77 minutes.
- Buyers should consider their priorities when balancing property prices, nearby amenities and accessibility to the city.

## Data Preparation and Cleaning

Five datasets were combined to create a master dataset for analysis and visualisation.

| Dataset | Description |
|---|---|
| SalesTransactions | Transaction price, date, floor level and property type. |
| PropertySpatialMetricAssets | Travel time to the city and airport, and nearby amenities. |
| PrivatePropertiesAmenities | Facilities in private properties. |
| PointOfInterests | MRT stations, bus stops and schools. |
| Subzones | Subzone and planning area information. |

Python and pandas were used for data cleaning, transformation and integration.

Examples of data preparation included:
- Removing duplicate records from sales and private property data.
- Removing rows with negative floor values and selected extreme price-per-square-foot outliers.
- Standardising inconsistent labels, such as changing `BUSstop` to `Bus Stop`.
- Removing a row with missing coordinates.
- Replacing `NIL` values and missing facility values with 0.
- Converting relevant columns to numeric data types.
- Converting travel time from seconds to minutes.
- Merging datasets using `PropertyID` and `SubzoneId`.

### Feature Engineering

Additional features were created to support the analysis:

- `TransactionYear`
- `PriceTier` (Affordable, Mid Range, Premium)
- `TotalAmenities` (schools, MRT stations and bus stops within 500m)
- `Accessibility` (within 20 minutes of Raffles Place by public transport)
- `TotalFacilities`

## Tableau Visualisations

Two interactive dashboards were developed to communicate the analysis findings.

### Dashboard 1: What Drives Residential Property Prices?

![Dashboard 1](screenshots/dashboard-1.png)

**1. Price Trends by Property Type (2006–2015)**

![Price Trends](screenshots/chart-1-price-trends.png)

**2. Top N Planning Areas by Average Property Price**

![Top Planning Areas](screenshots/chart-2-top-planning-areas.png)

**3. Property Price Distribution by Floor Level**

![Floor Level Distribution](screenshots/chart-3-floor-level-distribution.png)

### Dashboard 2: Which Areas Offer Better Value for Money?

![Dashboard 2](screenshots/dashboard-2.png)

**4. Nearby Amenities vs Property Price**

![Amenities vs Price](screenshots/chart-4-amenities-vs-price.png)

**5. Property Price Distribution Across Singapore**

![Property Price Map](screenshots/chart-5-property-price-map.png)

**6. Value-for-Money Planning Areas**

![Value for Money](screenshots/chart-6-value-for-money.png)

## Tableau Features

- Created calculated fields to convert property type and transaction type codes into readable labels.
- Built a Top N planning areas parameter with values ranging from 5 to 20.
- Added filters for transaction year, property type and transaction type.
- Used reference lines to compare average property prices and average travel time.
- Created a map using colour to represent property prices and circle size to represent nearby amenities.

## What I Learned

Through this project, I gained experience in:
- Cleaning and combining multiple datasets using Python and pandas.
- Performing data preparation and feature engineering.
- Selecting suitable visualisation techniques to communicate different findings.
- Building interactive Tableau dashboards using parameters, filters and calculated fields.
- Interpreting data and translating analytical findings into practical recommendations.

## Repository Structure

```text
singapore-residential-property-analysis/
├── screenshots/
│   ├── dashboard-1.png
│   ├── dashboard-2.png
│   ├── chart-1-price-trends.png
│   ├── chart-2-top-planning-areas.png
│   ├── chart-3-floor-level-distribution.png
│   ├── chart-4-amenities-vs-price.png
│   ├── chart-5-property-price-map.png
│   └── chart-6-value-for-money.png
├── DAVI_CA1_2518495.ipynb
├── README.md
└── .gitignore
```

**Note:** The original datasets are not included in this repository.
