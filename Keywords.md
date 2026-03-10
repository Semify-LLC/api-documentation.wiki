# Keyword Research & Management

## Keyword Budget Estimation

**Endpoint:** `POST /api/v1/keywords/budget/estimate`

**Purpose:** Generate comprehensive budget estimates for organic keywords based on SEMrush data analysis. Budgets are calculated using incremental traffic opportunity - the cost of improving from a keyword's current search position to position #1.

**Authentication:** Required - Bearer Token (JWT)

**Base URL:** `https://uat.services.semify.com/api/v1/keywords/budget/estimate` or `https://services.semify.com/api/v1/keywords/budget/estimate`

---

## Request

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `url` | string | Client business domain URL to analyze (e.g., "https://www.example.com") |

### Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `seeds` | array | `[]` | Seed keywords for analysis (array of strings) |
| `market` | string | `"us"` | Country/locale code (e.g., "us", "uk", "ca") |
| `language` | string | `"en"` | Language code (e.g., "en", "es", "fr") |
| `max_keywords` | integer | `25` | Maximum number of keywords to return (1-25) - defaults to 20 if not submitted|

### Request Example

```json
{
"url": "https://www.morganhvac.net/",
"seeds": ["hvac service","air conditioning","air conditioning repair"],
"market": "us",
"language": "en",
"max_keywords": "5"
}
```

---

## Response Structure

### Success Response (200 OK)

```json
{
    "data": {
        "language": "en",
        "debug_info": {},
        "market": "us",
        "estimated_budget": {
            "average_cpc": "13.79",
            "estimated_quarterly_budget": "37.39",
            "average_competition": "0.371",
            "total_traffic_cost": "35.61",
            "estimated_monthly_budget": "12.46",
            "total_monthly_searches": "493840",
            "estimated_yearly_budget": "149.56",
            "total_keywords": 8
        },
        "total_keywords": 8,
        "url": "https://www.morganhvac.net/",
        "keywords": [
            {
                "traffic_cost": "20.10",
                "budget_estimate": {
                    "yearly_budget": "4800.00",
                    "incremental_traffic_metrics": {
                        "incremental_traffic_opportunity": "30682.80",
                        "current_traffic": "151.20",
                        "position_1_traffic_opportunity": "30834.00",
                        "position_1_ctr": "22.84%",
                        "current_position_ctr": "0.11%",
                        "incremental_traffic_cost": "283509.07"
                    },
                    "monthly_budget": "400.00",
                    "cost_per_acquisition": "0.01",
                    "value_description": "Premium Value",
                    "recommendation": "Premium opportunity - high budget with strong upward trend",
                    "quarterly_budget": "1200.00",
                    "value_score": 5
                },
                "monthly_searches": "135000",
                "keyword": "air duct cleaning near me",
                "url": "https://www.morganhvac.net/residential/duct-cleaning/",
                "previous_position": "39",
                "traffic": "13.15",
                "position": "39",
                "monthly_trends": [
                    "0.45",
                    "0.54",
                    "0.54",
                    "0.45",
                    "0.54",
                    "0.67",
                    "0.82",
                    "0.82",
                    "0.82",
                    "0.82",
                    "1.00",
                    "0.82"
                ],
                "search_intent": "transactional",
                "competition": "0.520",
                "cpc": "9.24",
                "position_difference": "0",
                "trend_summary": {
                    "lowest_month": 0.45,
                    "trend_strength": 0.55,
                    "peak_month": 1.0,
                    "description": "Explosive growth - high opportunity",
                    "category": "exploding",
                    "direction": "accelerating",
                    "strength": "Moderate",
                    "average_trend": 0.6908333333333334
                },
                "number_of_results": "0",
                "current_trend": 0.82
            },
            {
                "traffic_cost": "11.49",
                "budget_estimate": {
                    "yearly_budget": "4800.00",
                    "incremental_traffic_metrics": {
                        "incremental_traffic_opportunity": "16818.72",
                        "current_traffic": "82.88",
                        "position_1_traffic_opportunity": "16901.60",
                        "position_1_ctr": "22.84%",
                        "current_position_ctr": "0.11%",
                        "incremental_traffic_cost": "161964.27"
                    },
                    "monthly_budget": "400.00",
                    "cost_per_acquisition": "0.02",
                    "value_description": "Premium Value",
                    "recommendation": "Premium opportunity - high budget with strong upward trend",
                    "quarterly_budget": "1200.00",
                    "value_score": 5
                },
                "monthly_searches": "74000",
                "keyword": "air duct cleaning services near me",
                "url": "https://www.morganhvac.net/residential/duct-cleaning/",
                "previous_position": "38",
                "traffic": "7.23",
                "position": "38",
                "monthly_trends": [
                    "0.01",
                    "0.54",
                    "0.54",
                    "0.36",
                    "0.44",
                    "0.44",
                    "0.67",
                    "0.67",
                    "0.67",
                    "0.81",
                    "0.81",
                    "1.00"
                ],
                "search_intent": "transactional",
                "competition": "0.340",
                "cpc": "9.63",
                "position_difference": "0",
                "trend_summary": {
                    "lowest_month": 0.01,
                    "trend_strength": 0.99,
                    "peak_month": 1.0,
                    "description": "Explosive growth - high opportunity",
                    "category": "exploding",
                    "direction": "accelerating",
                    "strength": "Very High",
                    "average_trend": 0.5800000000000001
                },
                "number_of_results": "61600000",
                "current_trend": 1.0
            },
            {
                "traffic_cost": "1.79",
                "budget_estimate": {
                    "yearly_budget": "300.00",
                    "incremental_traffic_metrics": {
                        "incremental_traffic_opportunity": "0.00",
                        "current_traffic": "20.56",
                        "position_1_traffic_opportunity": "20.56",
                        "position_1_ctr": "22.84%",
                        "current_position_ctr": "22.84%",
                        "incremental_traffic_cost": "0.00"
                    },
                    "monthly_budget": "25.00",
                    "cost_per_acquisition": "0.28",
                    "value_description": "Moderate Value",
                    "recommendation": "Low-budget keyword - minimal investment for testing",
                    "quarterly_budget": "75.00",
                    "value_score": 3
                },
                "monthly_searches": "90",
                "keyword": "morgans heating and air",
                "url": "https://www.morganhvac.net/",
                "previous_position": "1",
                "traffic": "1.64",
                "position": "1",
                "monthly_trends": [
                    "0.42",
                    "0.53",
                    "0.34",
                    "0.34",
                    "0.42",
                    "0.53",
                    "0.65",
                    "1.00",
                    "0.00",
                    "0.00",
                    "0.00",
                    "0.00"
                ],
                "search_intent": "commercial",
                "competition": "0.280",
                "cpc": "6.70",
                "position_difference": "0",
                "trend_summary": {
                    "lowest_month": 0.0,
                    "trend_strength": 1.0,
                    "peak_month": 1.0,
                    "description": "Stable search volume - reliable",
                    "category": "stable",
                    "direction": "decelerating",
                    "strength": "Very High",
                    "average_trend": 0.35250000000000004
                },
                "number_of_results": "218000",
                "current_trend": 0.0
            },
            {
                "traffic_cost": "2.23",
                "budget_estimate": {
                    "yearly_budget": "4800.00",
                    "incremental_traffic_metrics": {
                        "incremental_traffic_opportunity": "1500.05",
                        "current_traffic": "7.39",
                        "position_1_traffic_opportunity": "1507.44",
                        "position_1_ctr": "22.84%",
                        "current_position_ctr": "0.11%",
                        "incremental_traffic_cost": "15480.50"
                    },
                    "monthly_budget": "400.00",
                    "cost_per_acquisition": "0.27",
                    "value_description": "Premium Value",
                    "recommendation": "Premium opportunity - high budget with strong upward trend",
                    "quarterly_budget": "1200.00",
                    "value_score": 5
                },
                "monthly_searches": "6600",
                "keyword": "hvac duct cleaning",
                "url": "https://www.morganhvac.net/residential/duct-cleaning/",
                "previous_position": "41",
                "traffic": "1.31",
                "position": "31",
                "monthly_trends": [
                    "0.44",
                    "0.36",
                    "0.44",
                    "0.81",
                    "0.36",
                    "0.66",
                    "0.81",
                    "1.00",
                    "0.81",
                    "0.66",
                    "0.66",
                    "0.66"
                ],
                "search_intent": "commercial",
                "competition": "0.680",
                "cpc": "10.32",
                "position_difference": "10",
                "trend_summary": {
                    "lowest_month": 0.36,
                    "trend_strength": 0.64,
                    "peak_month": 1.0,
                    "description": "Strong upward trend - good opportunity",
                    "category": "rising",
                    "direction": "accelerating",
                    "strength": "High",
                    "average_trend": 0.6391666666666667
                },
                "number_of_results": "0",
                "current_trend": 0.66
            },
            {
                "traffic_cost": "0.00",
                "budget_estimate": {
                    "yearly_budget": "300.00",
                    "incremental_traffic_metrics": {
                        "incremental_traffic_opportunity": "6.65",
                        "current_traffic": "4.78",
                        "position_1_traffic_opportunity": "11.42",
                        "position_1_ctr": "22.84%",
                        "current_position_ctr": "9.55%",
                        "incremental_traffic_cost": "18.27"
                    },
                    "monthly_budget": "25.00",
                    "cost_per_acquisition": "3.76",
                    "value_description": "Budget-Friendly",
                    "recommendation": "Low-budget keyword - minimal investment for testing",
                    "quarterly_budget": "75.00",
                    "value_score": 2
                },
                "monthly_searches": "50",
                "keyword": "ac repair paint lick ky",
                "url": "https://www.morganhvac.net/city/paint-lick-ky/",
                "previous_position": "3",
                "traffic": "0.98",
                "position": "3",
                "monthly_trends": [
                    "0.33",
                    "0.77",
                    "0.77",
                    "1.00",
                    "0.55",
                    "0.77",
                    "0.55"
                ],
                "search_intent": "informational",
                "competition": "0.000",
                "cpc": "0.00",
                "position_difference": "0",
                "trend_summary": {
                    "lowest_month": 0.33,
                    "trend_strength": 0.6699999999999999,
                    "peak_month": 1.0,
                    "description": "Moderate growth - steady opportunity",
                    "category": "growing",
                    "direction": "accelerating",
                    "strength": "High",
                    "average_trend": 0.677142857142857
                },
                "number_of_results": "188000",
                "current_trend": 0.55
            },
            {
                "budget_estimate": {
                    "yearly_budget": "4800.00",
                    "incremental_traffic_metrics": {
                        "incremental_traffic_opportunity": "30834.00",
                        "current_traffic": "0.00",
                        "position_1_traffic_opportunity": "30834.00",
                        "position_1_ctr": "22.84%",
                        "current_position_ctr": "0.00%",
                        "incremental_traffic_cost": "816484.32"
                    },
                    "monthly_budget": "400.00",
                    "cost_per_acquisition": "0.01",
                    "value_description": "Premium Value",
                    "recommendation": "Premium opportunity - high budget with strong upward trend",
                    "quarterly_budget": "1200.00",
                    "value_score": 5
                },
                "monthly_searches": "135000",
                "keyword": "hvac service",
                "previous_position": "0",
                "position": "0",
                "monthly_trends": [
                    "0.01",
                    "0.02",
                    "0.02",
                    "0.03",
                    "0.03",
                    "0.04",
                    "0.04",
                    "0.10",
                    "0.07",
                    "0.06",
                    "0.54",
                    "1.00"
                ],
                "search_intent": "commercial",
                "competition": "0.480",
                "cpc": "26.48",
                "trend_summary": {
                    "lowest_month": 0.01,
                    "trend_strength": 0.99,
                    "peak_month": 1.0,
                    "description": "Explosive growth - high opportunity",
                    "category": "exploding",
                    "direction": "accelerating",
                    "strength": "Very High",
                    "average_trend": 0.16333333333333333
                },
                "number_of_results": "456000000",
                "current_trend": 1.0
            },
            {
                "budget_estimate": {
                    "yearly_budget": "4800.00",
                    "incremental_traffic_metrics": {
                        "incremental_traffic_opportunity": "7560.04",
                        "current_traffic": "0.00",
                        "position_1_traffic_opportunity": "7560.04",
                        "position_1_ctr": "22.84%",
                        "current_position_ctr": "0.00%",
                        "incremental_traffic_cost": "95861.31"
                    },
                    "monthly_budget": "400.00",
                    "cost_per_acquisition": "0.05",
                    "value_description": "Premium Value",
                    "recommendation": "High budget keyword - monitor ROI closely",
                    "quarterly_budget": "1200.00",
                    "value_score": 5
                },
                "monthly_searches": "33100",
                "keyword": "air conditioning",
                "previous_position": "0",
                "position": "0",
                "monthly_trends": [
                    "0.20",
                    "0.24",
                    "0.30",
                    "0.20",
                    "0.20",
                    "0.30",
                    "0.36",
                    "0.45",
                    "0.36",
                    "0.30",
                    "0.24",
                    "0.20"
                ],
                "search_intent": "commercial",
                "competition": "0.550",
                "cpc": "12.68",
                "trend_summary": {
                    "lowest_month": 0.2,
                    "trend_strength": 0.25,
                    "peak_month": 0.45,
                    "description": "Stable search volume - reliable",
                    "category": "stable",
                    "direction": "stable",
                    "strength": "Low",
                    "average_trend": 0.2791666666666666
                },
                "number_of_results": "5720000000",
                "current_trend": 0.2
            },
            {
                "budget_estimate": {
                    "yearly_budget": "4800.00",
                    "incremental_traffic_metrics": {
                        "incremental_traffic_opportunity": "25124.00",
                        "current_traffic": "0.00",
                        "position_1_traffic_opportunity": "25124.00",
                        "position_1_ctr": "22.84%",
                        "current_position_ctr": "0.00%",
                        "incremental_traffic_cost": "885118.52"
                    },
                    "monthly_budget": "400.00",
                    "cost_per_acquisition": "0.02",
                    "value_description": "Premium Value",
                    "recommendation": "High budget keyword - monitor ROI closely",
                    "quarterly_budget": "1200.00",
                    "value_score": 5
                },
                "monthly_searches": "110000",
                "keyword": "air conditioning repair",
                "previous_position": "909",
                "position": "296",
                "monthly_trends": [
                    "0.07",
                    "0.45",
                    "0.54",
                    "0.54",
                    "0.45",
                    "0.54",
                    "0.54",
                    "1.00",
                    "0.82",
                    "0.54",
                    "0.45",
                    "0.30"
                ],
                "search_intent": "commercial",
                "competition": "0.120",
                "cpc": "35.23",
                "trend_summary": {
                    "lowest_month": 0.07,
                    "trend_strength": 0.9299999999999999,
                    "peak_month": 1.0,
                    "description": "Stable search volume - reliable",
                    "category": "stable",
                    "direction": "accelerating",
                    "strength": "Very High",
                    "average_trend": 0.5200000000000001
                },
                "number_of_results": "965000000",
                "current_trend": 0.3
            }
        ]
    },
    "messages": [
        "Budget estimate generated successfully."
    ],
    "pagination": {
        "maxRows": 0,
        "totalPages": 1,
        "offset": 0,
        "page": 1,
        "totalRecords": 8
    },
    "error": false
}
```

---

## Search Intent

The API returns search intent classification for each keyword, indicating the primary user intent behind the search query. This data is provided by SEMrush and helps identify the type of content or action users are seeking.

### Search Intent Values

The API returns one of four search intent classifications:

| Value | Description | Use Case |
|-------|-------------|----------|
| `commercial` | User is researching products/services with commercial intent | Keywords like "best [product]", "compare [service]", "top [product] reviews" |
| `informational` | User is seeking information or answers | Keywords like "what is", "how to", "why does", "guide to" |
| `navigational` | User is looking for a specific website or brand | Keywords like brand names, specific website names, or "login [brand]" |
| `transactional` | User is ready to make a purchase or complete an action | Keywords like "buy [product]", "order [service]", "[product] for sale" |

**Note:** Search intent is determined by SEMrush's algorithm based on search query patterns and SERP analysis. If search intent data is not available for a keyword, the field will be an empty string.

---

## Budget Calculation Methodology

### Overview

The budget calculation determines the **monthly budget** needed to optimize a keyword from its current search position to position #1. The calculation is based on **incremental traffic opportunity** and does **NOT** use trend multipliers.

### Key Principles

1. **Incremental Traffic Opportunity**: The budget represents the cost of gaining additional traffic by moving from current position to position #1
2. **Position-Based CTR**: Uses industry-standard click-through rates (CTR) based on search position
3. **No Trend Multipliers**: Trend data is used for recommendations only, not budget calculations
4. **Constraint-Based**: All budgets are bounded by minimum ($25) and maximum ($400) limits

---

## Calculation Formula

### Step-by-Step Calculation

#### Step 1: Apply Input Constraints

```javascript
constrained_monthly_searches = max(25, monthly_searches)
constrained_cpc = max(2.75, min(60.00, cpc))
```

**Constraints:**
- Minimum monthly searches: **25**
- Minimum CPC: **$2.75**
- Maximum CPC: **$60.00**

#### Step 2: Get Click-Through Rate (CTR) Values

CTR values are retrieved from position-based lookup table:

```javascript
current_position_ctr = CTR[current_position]
position_1_ctr = CTR[1] = 0.2284  // Always 22.84%
```

**Key CTR Values:**

| Position | CTR (%) | Decimal Value |
|----------|---------|---------------|
| 1 | 22.84% | 0.2284 |
| 2 | 13.71% | 0.1371 |
| 3 | 9.55% | 0.0955 |
| 4 | 6.71% | 0.0671 |
| 5 | 5.35% | 0.0535 |
| 10 | 3.19% | 0.0319 |
| 20 | 2.70% | 0.0270 |
| 30 | 0.56% | 0.0056 |
| 50 | 0.0224% | 0.000224 |
| 100 | 0.0001% | 0.0000001 |
| 999 (outside top 100) | 0% | 0.0 |

#### Step 3: Calculate Current Traffic

Current traffic = clicks currently received at the keyword's position:

```javascript
current_traffic = constrained_monthly_searches × current_position_ctr
```

**Example:**
- Monthly searches: 1,200
- Position: 5 (CTR: 5.35%)
- Current traffic = 1,200 × 0.0535 = **64.2 clicks/month**

#### Step 4: Calculate Position #1 Traffic Opportunity

Traffic opportunity if ranking at position #1:

```javascript
position_1_traffic_opportunity = constrained_monthly_searches × position_1_ctr
```

**Example:**
- Monthly searches: 1,200
- Position 1 CTR: 22.84%
- Position 1 opportunity = 1,200 × 0.2284 = **274.08 clicks/month**

#### Step 5: Calculate Incremental Traffic Opportunity

The additional clicks gained by moving from current position to position #1:

```javascript
incremental_traffic_opportunity = position_1_traffic_opportunity - current_traffic
```

**Example:**
- Position 1 opportunity: 274.08 clicks/month
- Current traffic: 64.2 clicks/month
- Incremental opportunity = 274.08 - 64.2 = **209.88 clicks/month**

**Note:** If result is negative, it's set to 0 (shouldn't happen since position 1 has highest CTR).

#### Step 6: Calculate Incremental Traffic Cost (Base Budget)

This is the core budget calculation - the cost of the incremental traffic:

```javascript
incremental_traffic_cost = incremental_traffic_opportunity × constrained_cpc
```

**Example:**
- Incremental opportunity: 209.88 clicks/month
- CPC: $3.45
- Incremental traffic cost = 209.88 × $3.45 = **$724.09/month**

#### Step 7: Apply Budget Constraints

Apply minimum and maximum budget limits:

```javascript
final_monthly_budget = max(25.00, min(400.00, incremental_traffic_cost))
```

**Constraints:**
- Minimum budget: **$25.00**
- Maximum budget: **$400.00**

**Example:**
- Base budget: $724.09
- After constraints: min($400, max($25, $724.09)) = **$400.00/month**

#### Step 8: Calculate Quarterly and Yearly Budgets

Simple multipliers:

```javascript
quarterly_budget = monthly_budget × 3
yearly_budget = monthly_budget × 12
```

**Example:**
- Monthly: $400.00
- Quarterly: $400.00 × 3 = **$1,200.00**
- Yearly: $400.00 × 12 = **$4,800.00**

#### Step 9: Calculate Cost Per Acquisition (CPA)

Cost per incremental click/acquisition:

```javascript
if (incremental_traffic_opportunity > 0) {
    cost_per_acquisition = final_monthly_budget / incremental_traffic_opportunity
} else {
    cost_per_acquisition = final_monthly_budget / monthly_searches
}
```

**Example:**
- Final monthly budget: $400.00
- Incremental opportunity: 209.88 clicks
- CPA = $400.00 / 209.88 = **$1.91 per click**

---

## Complete Calculation Example

### Input Data:
- **Monthly Searches**: 1,200
- **CPC**: $3.45
- **Current Position**: 5

### Calculation:

1. **Apply Constraints:**
   - Constrained searches: 1,200 ✓
   - Constrained CPC: $3.45 ✓

2. **Get CTR Values:**
   - Current position (5) CTR: 5.35% (0.0535)
   - Position 1 CTR: 22.84% (0.2284)

3. **Calculate Traffic:**
   - Current traffic = 1,200 × 0.0535 = **64.2 clicks/month**
   - Position 1 opportunity = 1,200 × 0.2284 = **274.08 clicks/month**

4. **Calculate Incremental:**
   - Incremental opportunity = 274.08 - 64.2 = **209.88 clicks/month**

5. **Calculate Base Budget:**
   - Base budget = 209.88 × $3.45 = **$724.09/month**

6. **Apply Constraints:**
   - Final budget = min($400, max($25, $724.09)) = **$400.00/month**

7. **Calculate Extended Budgets:**
   - Quarterly = $400.00 × 3 = **$1,200.00**
   - Yearly = $400.00 × 12 = **$4,800.00**

8. **Calculate CPA:**
   - CPA = $400.00 / 209.88 = **$1.91 per click**

### Final Result:
```json
{
  "monthly_budget": "400.00",
  "quarterly_budget": "1,200.00",
  "yearly_budget": "4,800.00",
  "cost_per_acquisition": "1.91",
  "incremental_traffic_metrics": {
    "current_traffic": "64.20",
    "position_1_traffic_opportunity": "274.08",
    "incremental_traffic_opportunity": "209.88",
    "incremental_traffic_cost": "724.09",
    "current_position_ctr": "5.35%",
    "position_1_ctr": "22.84%"
  }
}
```

---

## Response Fields

### Top-Level Response

| Field | Type | Description |
|-------|------|-------------|
| `data` | object | Response data object |
| `messages` | array | Array of status messages |
| `pagination` | object | Pagination information |
| `error` | boolean | Error flag (false on success) |

### Data Object

| Field | Type | Description |
|-------|------|-------------|
| `url` | string | Requested URL |
| `market` | string | Market/locale code used |
| `language` | string | Language code used |
| `total_keywords` | integer | Total number of keywords returned |
| `keywords` | array | Array of keyword objects |
| `estimated_budget` | object | Summary budget estimates |
| `debug_info` | object | Debug information (empty if no errors) |

### Keyword Object

| Field | Type | Description |
|-------|------|-------------|
| `keyword` | string | The keyword phrase |
| `monthly_searches` | string | Monthly search volume |
| `cpc` | string | Cost per click |
| `position` | string | Current search position (1-100, or "999" for outside top 100) |
| `previous_position` | string | Previous search position |
| `position_difference` | string | Change in position |
| `url` | string | Landing page URL |
| `traffic` | string | Current traffic estimate |
| `traffic_cost` | string | Traffic cost estimate |
| `competition` | string | Competition level (0.0-1.0) |
| `number_of_results` | string | Total search results |
| `search_intent` | string | Search intent classification from SEMrush (see Search Intent Values below) |
| `monthly_trends` | array | Array of 12 monthly trend values |
| `current_trend` | number | Most recent trend value |
| `trend_summary` | object | Trend analysis summary |
| `budget_estimate` | object | Budget calculation results |

### Budget Estimate Object

| Field | Type | Description |
|-------|------|-------------|
| `monthly_budget` | string | Monthly budget (formatted to 2 decimals) |
| `quarterly_budget` | string | Quarterly budget (monthly × 3) |
| `yearly_budget` | string | Yearly budget (monthly × 12) |
| `cost_per_acquisition` | string | Cost per incremental click |
| `value_score` | integer | Value score (1-5 scale) |
| `value_description` | string | Value description (Low Value, Budget-Friendly, Moderate Value, High Value, Premium Value) |
| `recommendation` | string | Budget recommendation text |
| `incremental_traffic_metrics` | object | Detailed incremental traffic calculations |

### Incremental Traffic Metrics Object

| Field | Type | Description |
|-------|------|-------------|
| `current_traffic` | string | Current clicks/month at current position |
| `position_1_traffic_opportunity` | string | Potential clicks/month at position #1 |
| `incremental_traffic_opportunity` | string | Additional clicks available (position 1 - current) |
| `incremental_traffic_cost` | string | Base budget before constraints (incremental opportunity × CPC) |
| `current_position_ctr` | string | CTR at current position (as percentage) |
| `position_1_ctr` | string | CTR at position #1 (always 22.84%) |

### Trend Summary Object

| Field | Type | Description |
|-------|------|-------------|
| `direction` | string | Trend direction (accelerating, decelerating, stable) |
| `strength` | string | Trend strength (Very High, High, Moderate, Low, Very Low) |
| `category` | string | Trend category (exploding, rising, growing, stable, declining, falling, crashing) |
| `description` | string | Human-readable trend description |
| `average_trend` | number | Average of all monthly trend values |
| `trend_strength` | number | Range of variation in trend values |
| `peak_month` | number | Highest trend value |
| `lowest_month` | number | Lowest trend value |

### Estimated Budget Summary Object

| Field | Type | Description |
|-------|------|-------------|
| `total_keywords` | integer | Total number of keywords |
| `total_monthly_searches` | string | Sum of all monthly search volumes |
| `average_cpc` | string | Average CPC across all keywords |
| `total_traffic_cost` | string | Total traffic cost |
| `estimated_monthly_budget` | string | Estimated monthly budget (traffic_cost × 0.35) |
| `estimated_quarterly_budget` | string | Estimated quarterly budget (monthly × 3) |
| `estimated_yearly_budget` | string | Estimated yearly budget (monthly × 12) |
| `average_competition` | string | Average competition level |

---

## Value Scoring

Keywords are assigned a value score (1-5) based on budget thresholds:

| Score | Description | Budget Range |
|-------|-------------|--------------|
| 1 | Low Value | ≤ $25.00 |
| 2 | Budget-Friendly | $25.01 - $50.00 |
| 3 | Moderate Value | $50.01 - $100.00 |
| 4 | High Value | $100.01 - $199.99 |
| 5 | Premium Value | ≥ $200.00 |

---

## Budget Recommendations

Recommendations are generated based on budget tiers and trend analysis:

### Budget Tiers

| Tier | Monthly Budget Range |
|------|---------------------|
| High Budget | ≥ $300.00 |
| Medium-High Budget | $200.00 - $299.99 |
| Medium Budget | $100.00 - $199.99 |
| Low-Medium Budget | $50.00 - $99.99 |
| Low Budget | < $50.00 |

### Trend Thresholds

| Category | Trend Value | Multiplier (Historical - No Longer Used) |
|----------|------------|------------------------------------------|
| Strong Upward | ≥ 0.6 | 1.2 (historical) |
| Moderate Growth | ≥ 0.4 | 1.1 (historical) |
| Stable | -0.2 to 0.4 | 1.0 |
| Slight Decline | ≤ -0.2 | 0.9 (historical) |
| Strong Decline | ≤ -0.4 | 0.8 (historical) |

**Note:** Trend multipliers are **no longer applied** to budget calculations. Trend data is used only for recommendations.

---

## Edge Cases

### Keyword Already at Position #1

- **Incremental opportunity**: 0
- **Budget**: $25.00 (minimum)
- **Reason**: No incremental traffic to gain

### Keyword Outside Top 100 (Position 999)

- **Current CTR**: 0%
- **Incremental opportunity**: Full position 1 opportunity
- **Budget**: Maximum opportunity cost (capped at $400)

### Low Search Volume

- **Searches < 25**: Constrained to 25
- **Budget**: May still be calculated but will be minimal

### High Budget Calculation

- **Budget > $400**: Capped at $400
- **Incremental cost**: Still calculated and shown in `incremental_traffic_metrics`

### Zero Incremental Opportunity

- **CPA calculation**: Falls back to monthly searches if incremental opportunity is 0

---

## Error Responses

### 400 Bad Request

```json
{
  "error": true,
  "messages": [
    "Please enter a client business domain URL."
  ],
  "status_code": 400
}
```

**Common Causes:**
- Missing required `url` field
- Invalid URL format
- Invalid parameter types

### 401 Unauthorized

```json
{
  "error": true,
  "messages": [
    "Authentication required"
  ],
  "status_code": 401
}
```

**Common Causes:**
- Missing or invalid Bearer token
- Expired token
- Invalid authentication credentials

### 500 Internal Server Error

```json
{
  "error": true,
  "messages": [
    "The keywords budget estimate api is not available."
  ],
  "status_code": 500
}
```

**Common Causes:**
- API service unavailable
- SEMrush API errors
- Database connection issues

---

## Best Practices

### 1. Run Budget Estimates First

Always run budget estimates before creating accounts or campaigns to understand investment requirements.

### 2. Analyze Incremental Traffic Metrics

Review `incremental_traffic_metrics` to understand:
- Current traffic potential
- Opportunity for improvement
- Cost efficiency (CPA)

### 3. Consider Value Scores

Use value scores (1-5) to prioritize keywords:
- **Premium Value (5)**: High investment, high return potential
- **High Value (4)**: Good balance of cost and opportunity
- **Budget-Friendly (2-3)**: Lower cost entry points

### 4. Review Recommendations

Budget recommendations provide contextual guidance:
- High budget + strong upward trend = Premium opportunity
- High budget + declining trend = Risk warning
- Low budget + high volume = Testing opportunity

### 5. Understand Budget Constraints

All budgets are constrained between $25-$400:
- Budgets below $25 are increased to minimum
- Budgets above $400 are capped at maximum
- Check `incremental_traffic_cost` in metrics to see unconstrained value

### 6. Monitor Trend Data

While trends don't affect budget calculations, they provide valuable insights:
- **Exploding/Rising trends**: Growing market opportunity
- **Declining trends**: Market may be shrinking
- Use trends for strategic planning, not budget adjustments

---

## Example Use Cases

### Use Case 1: New Client Onboarding

**Goal:** Understand budget requirements for a new client's keyword portfolio.

**Process:**
1. Submit client's website URL
2. Review `estimated_budget` summary for total investment
3. Analyze individual keyword budgets
4. Prioritize based on value scores
5. Create budget plan based on recommendations

### Use Case 2: Keyword Prioritization

**Goal:** Identify which keywords offer the best ROI.

**Process:**
1. Run budget estimate for keyword set
2. Sort by `cost_per_acquisition` (lower is better)
3. Filter by `value_score` (4-5 for high priority)
4. Review `incremental_traffic_opportunity` for potential impact
5. Focus on keywords with high opportunity and reasonable CPA

### Use Case 3: Budget Planning

**Goal:** Create quarterly/annual budget projections.

**Process:**
1. Run budget estimates for all target keywords
2. Sum `monthly_budget` values
3. Multiply by 3 for quarterly, 12 for yearly
4. Use `estimated_budget` summary for quick totals
5. Adjust based on business priorities

---

## Technical Notes

### CTR Position Mapping

CTR values are based on industry-standard search result click-through rate studies. Position 1 receives the highest CTR (22.84%), with CTR decreasing significantly for lower positions.

### Budget Calculation Philosophy

The incremental traffic cost approach ensures budgets reflect:
- **Real opportunity**: Based on actual position improvement potential
- **Transparency**: All calculations visible in `incremental_traffic_metrics`
- **Fairness**: Position-based, not arbitrary multipliers

### Trend Data Usage

Trend data is collected and analyzed but **not used in budget calculations**. This ensures:
- Budgets are based on current opportunity, not historical trends
- More predictable and transparent pricing
- Focus on actual traffic potential rather than trend speculation

### Performance Considerations

- API response time: Typically 2-10 seconds per request
- Rate limiting: Recommended 1-2 second delay between requests
- Token expiration: Tokens expire after 120 minutes

---

## Support & Resources

For additional support or questions:
- Review error messages in response for specific issues
- Verify authentication token is valid and not expired
- Ensure input data meets required format and constraints

---

## Version History

### Current Version
- **Removed**: Trend multipliers from budget calculations
- **Added**: Incremental traffic metrics in response
- **Enhanced**: Detailed CTR and traffic calculations
- **Improved**: Transparent budget calculation methodology

### Previous Version
- Used trend multipliers for budget adjustments
- Less detailed traffic metrics
- Trend-based budget modifications

---

## Formula Summary

```
Step 1: Constrain Inputs
  constrained_searches = max(25, monthly_searches)
  constrained_cpc = max(2.75, min(60.00, cpc))

Step 2: Get CTRs
  current_ctr = CTR[current_position]
  position_1_ctr = CTR[1] = 0.2284

Step 3: Calculate Traffic
  current_traffic = constrained_searches × current_ctr
  position_1_opportunity = constrained_searches × position_1_ctr

Step 4: Calculate Incremental
  incremental_opportunity = position_1_opportunity - current_traffic

Step 5: Calculate Base Budget
  base_budget = incremental_opportunity × constrained_cpc

Step 6: Apply Constraints
  monthly_budget = max(25, min(400, base_budget))

Step 7: Extend Budgets
  quarterly_budget = monthly_budget × 3
  yearly_budget = monthly_budget × 12

Step 8: Calculate CPA
  cpa = monthly_budget / incremental_opportunity
```

---

**Last Updated:** November 6 2025  
**API Version:** v1  
**Endpoint:** `/api/v1/keywords/budget/estimate`

