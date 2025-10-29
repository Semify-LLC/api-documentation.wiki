# Budget Estimate Service - Complete Scoring & Rules Documentation

## Table of Contents
1. [Configuration Settings](#1-configuration-settings)
2. [Monthly Budget Calculation](#2-monthly-budget-calculation)
3. [Value Score Calculation (1-5 Scale)](#3-value-score-calculation-1-5-scale)
4. [Trend Analysis System](#4-trend-analysis-system)
5. [Position-Based Calculations](#5-position-based-calculations)
6. [Budget Efficiency Scoring](#6-budget-efficiency-scoring)
7. [Recommendation Engine](#7-recommendation-engine)
8. [Trend Classification Categories](#8-trend-classification-categories)
9. [Calculation Examples](#9-calculation-examples)

---

## 1. Configuration Settings

### Base Configuration Values (`get_user_budget_settings`)

All scoring uses these configurable thresholds and multipliers:

#### Budget Constraints
- **`base_budget_percentage`**: `0.35` (35% of traffic cost)
  - Used as the base multiplier for budget calculations
- **`min_budget`**: `$25.00`
  - Minimum monthly budget allocation (FLOOR)
  - All budgets below this are clamped to $25.00
- **`max_budget`**: `$400.00`
  - Maximum monthly budget allocation (CEILING)
  - All budgets above this are clamped to $400.00

#### CPC (Cost Per Click) Constraints
- **`min_cpc`**: `$2.75`
  - Minimum CPC used in calculations (prevents unrealistically low CPCs)
- **`max_cpc`**: `$60.00`
  - Maximum CPC used in calculations (prevents outliers from skewing results)

#### Search Volume Constraints
- **`min_monthly_searches`**: `25`
  - Minimum monthly search volume used in calculations
  - Values below 25 are treated as 25

#### CTR (Click-Through Rate) Base
- **`ctr_percentage`**: `0.1` (10%)
  - Base CTR percentage used for click calculations
  - Adjusted based on position

---

### Trend Multipliers

These multipliers adjust the budget based on trend direction:

| Trend Category | Threshold | Multiplier | Effect |
|----------------|-----------|------------|--------|
| **Strong Upward** | `≥ 0.6` | `1.2x` | +20% budget boost |
| **Moderate Growth** | `≥ 0.4` (but < 0.6) | `1.1x` | +10% budget boost |
| **Normal/Stable** | Between -0.2 and 0.4 | `1.0x` | No adjustment |
| **Slight Decline** | `≤ -0.2` (but > -0.4) | `0.9x` | -10% budget reduction |
| **Strong Decline** | `≤ -0.4` | `0.8x` | -20% budget reduction |

**Application**: Multiplied AFTER base budget and position adjustments.

---

### Value Score Thresholds (1-5 Scale)

Used to categorize keyword value based on calculated budget:

| Score | Budget Range | Label | Description |
|-------|-------------|-------|-------------|
| **1** | `≤ $25.00` | Low Value | Minimum threshold, minimal investment |
| **2** | `$25.01 - $50.00` | Budget-Friendly | Entry-level investment |
| **3** | `$50.01 - $100.00` | Moderate Value | Balanced investment |
| **4** | `$100.01 - $199.99` | High Value | Significant investment |
| **5** | `≥ $200.00` | Premium Value | High-end investment opportunity |

**Note**: Value score is calculated using the `process_keyword_estimation` function which applies position credits.

---

### Budget Tiers (for Recommendations)

Used by the recommendation engine to categorize keywords:

| Tier | Budget Range | Description |
|------|--------------|-------------|
| **High Budget** | `≥ $300.00` | Premium tier keywords |
| **Medium-High Budget** | `≥ $200.00` (but < $300) | Significant investment |
| **Medium Budget** | `≥ $100.00` (but < $200) | Moderate investment |
| **Low-Medium Budget** | `≥ $50.00` (but < $100) | Budget-friendly |
| **Low Budget** | `< $50.00` | Minimal investment |

---

### Volume Thresholds (for Recommendations)

Search volume categories for recommendation logic:

| Category | Monthly Searches | Description |
|----------|------------------|-------------|
| **High Volume** | `≥ 2,000` | Very popular keyword |
| **Medium Volume** | `≥ 1,000` (but < 2,000) | Popular keyword |
| **Decent Volume** | `≥ 500` (but < 1,000) | Moderate popularity |
| **Low Volume** | `< 500` | Less popular keyword |

---

## 2. Monthly Budget Calculation

### Primary Function: `calculate_keyword_budget()`

The main budget calculation uses a **hybrid approach** combining two calculation methods:

#### Step 1: Calculate Two Base Budgets

**Method 1: Traffic Cost Based**
```
traffic_cost_budget = traffic_cost × 0.35
```

**Method 2: Search Volume Based** (accounts for position)
```
1. Constrain inputs:
   cpc = max($2.75, min($60.00, raw_cpc))
   monthly_searches = max(25, raw_monthly_searches)

2. Calculate position-adjusted CTR:
   IF position ≤ 100:
     position_ctr_factor = (101 - position) / 100
     expected_ctr = 0.1 × (1 + (2 × position_ctr_factor))
   
   Example:
     Position 1:  expected_ctr = 0.1 × (1 + 2×1.0) = 0.3 (30%)
     Position 10: expected_ctr = 0.1 × (1 + 2×0.91) = 0.282 (28.2%)
     Position 50: expected_ctr = 0.1 × (1 + 2×0.51) = 0.202 (20.2%)
     Position 100: expected_ctr = 0.1 × (1 + 2×0.01) = 0.102 (10.2%)

3. Calculate potential clicks and budget:
   potential_monthly_clicks = monthly_searches × expected_ctr
   search_volume_budget = potential_monthly_clicks × cpc × 0.35
```

#### Step 2: Select Base Budget

```
base_monthly_budget = max(traffic_cost_budget, search_volume_budget)
```
Uses the **higher** of the two calculations to ensure adequate budget.

---

#### Step 3: Apply Position Multiplier

Position multipliers favor better rankings:

**Formula:**
```
IF position ≤ 100:
  position_factor = (101 - position) / 100
  normalized_position = √(position_factor)
  position_multiplier = 0.5 + (0.9 × normalized_position)
ELSE IF position > 100:
  position_multiplier = 0.3
```

**Multiplier Examples:**

| Position | Calculation | Multiplier | Effect |
|----------|-------------|------------|--------|
| **1** | 0.5 + (0.9 × √1.0) | **1.40x** | +40% boost |
| **3** | 0.5 + (0.9 × √0.98) | **1.39x** | +39% boost |
| **5** | 0.5 + (0.9 × √0.96) | **1.38x** | +38% boost |
| **10** | 0.5 + (0.9 × √0.91) | **1.36x** | +36% boost |
| **14** | 0.5 + (0.9 × √0.87) | **1.34x** | +34% boost |
| **20** | 0.5 + (0.9 × √0.81) | **1.31x** | +31% boost |
| **30** | 0.5 + (0.9 × √0.71) | **1.26x** | +26% boost |
| **50** | 0.5 + (0.9 × √0.51) | **1.14x** | +14% boost |
| **75** | 0.5 + (0.9 × √0.26) | **0.96x** | -4% reduction |
| **100** | 0.5 + (0.9 × √0.01) | **0.59x** | -41% reduction |
| **>100** | Fixed | **0.30x** | -70% reduction |

**Logic**: Better positions get higher budgets because:
1. They generate more traffic (higher CTR)
2. They're more valuable to maintain/grow
3. The opportunity cost of losing a top position is high

---

#### Step 4: Apply Trend Multiplier

Trend multiplier is applied based on `current_trend` value:

```
trend_multiplier = 
  IF current_trend ≥ 0.6:  1.2
  ELSE IF ≥ 0.4:          1.1
  ELSE IF ≤ -0.4:         0.8
  ELSE IF ≤ -0.2:         0.9
  ELSE:                   1.0
```

---

#### Step 5: Calculate Final Budget

```
position_and_trend_budget = base_monthly_budget × position_multiplier × trend_multiplier
final_monthly_budget = max($25.00, min($400.00, position_and_trend_budget))
```

**Final Clamping:**
- If result < $25.00 → becomes $25.00 (MIN)
- If result > $400.00 → becomes $400.00 (MAX)

---

#### Step 6: Calculate Quarterly and Yearly

```
quarterly_budget = final_monthly_budget × 3
yearly_budget = final_monthly_budget × 12
```

---

#### Step 7: Calculate Cost Per Acquisition

```
cost_per_acquisition = 
  IF monthly_searches > 0:
    final_monthly_budget / monthly_searches
  ELSE:
    0
```

---

## 3. Value Score Calculation (1-5 Scale)

### Function: `process_keyword_estimation()`

This function calculates a **separate value score** (different from budget calculation) that considers position credits.

#### Step 1: Constrain Inputs

```
cpc = max($2.75, min($60.00, raw_cpc))
monthly_searches = max(25, raw_monthly_searches)
```

#### Step 2: Calculate Base Cost

```
base_cost = monthly_searches × cpc × 0.35
```

#### Step 3: Calculate Position Credit

**IF position ≤ 100:**
```
position_factor = (101 - position) / 100
position_credit = monthly_searches × cpc × position_factor × 0.1
```

**Position Credit Examples:**

| Position | position_factor | Example Credit Calculation* |
|----------|----------------|----------------------------|
| **1** | 1.0 (100%) | Full credit applied |
| **10** | 0.91 (91%) | 91% credit applied |
| **50** | 0.51 (50%) | 50% credit applied |
| **100** | 0.01 (1%) | 1% credit applied |

*\*Credit reduces the final cost, representing savings from already ranking well*

#### Step 4: Calculate Final Cost

```
cost = base_cost - position_credit
final_cost = max($25.00, min($400.00, cost))
```

#### Step 5: Assign Value Score

Value score is based on `final_cost`:

| final_cost | Value Score | Label |
|------------|-------------|-------|
| `≤ $25.00` | **1** | Low Value |
| `$25.01 - $50.00` | **2** | Budget-Friendly |
| `$50.01 - $100.00` | **3** | Moderate Value |
| `$100.01 - $199.99` | **4** | High Value |
| `≥ $200.00` | **5** | Premium Value |

**Note**: This value score is **separate** from the monthly budget calculation. It uses position credits (which reduce cost) whereas the budget calculation uses position multipliers (which increase budget).

---

## 4. Trend Analysis System

The system analyzes monthly trend data from SEMRush (12 months of trend values).

### Trend Categories (`get_trend_category()`)

Based on the **current_trend** value (most recent month):

| Category | Threshold | Description |
|----------|-----------|-------------|
| **exploding** | `≥ 0.8` | Explosive growth |
| **rising** | `≥ 0.6` (but < 0.8) | Strong upward trend |
| **growing** | `≥ 0.4` (but < 0.6) | Moderate growth |
| **stable** | `≥ -0.2` (but < 0.4) | Stable search volume |
| **declining** | `≥ -0.4` (but < -0.2) | Declining interest |
| **falling** | `≥ -0.6` (but < -0.4) | Falling trend |
| **crashing** | `< -0.6` | Crashing trend |

### Trend Descriptions (`get_trend_description()`)

| Threshold | Description |
|-----------|-------------|
| `≥ 0.8` | "Explosive growth - high opportunity" |
| `≥ 0.6` | "Strong upward trend - good opportunity" |
| `≥ 0.4` | "Moderate growth - steady opportunity" |
| `≥ -0.2` | "Stable search volume - reliable" |
| `≥ -0.4` | "Declining interest - monitor closely" |
| `≥ -0.6` | "Falling trend - consider alternatives" |
| `< -0.6` | "Crashing trend - avoid or pivot" |

### Trend Direction (`get_trend_direction()`)

Compares most recent month vs. oldest month:

```
recent = last_month_trend_value
older = first_month_trend_value

IF recent > (older × 1.1):
  return "accelerating"
ELSE IF recent < (older × 0.9):
  return "decelerating"
ELSE:
  return "stable"
```

### Trend Strength (`calculate_trend_strength()`)

Calculates the **range** of variation across all 12 months:

```
strength = max_trend_value - min_trend_value
```

**Strength Descriptions** (`get_trend_strength_description()`):

| Strength | Label |
|----------|-------|
| `≥ 0.8` | Very High |
| `≥ 0.6` | High |
| `≥ 0.4` | Moderate |
| `≥ 0.2` | Low |
| `< 0.2` | Very Low |

### Average Trend (`calculate_average_trend()`)

Simple average of all 12 monthly trend values.

### Peak/Lowest Months

- **Peak Month**: Highest trend value across 12 months
- **Lowest Month**: Lowest trend value across 12 months

---

## 5. Position-Based Calculations

### Position Factor Formula

```
IF position ≤ 100:
  position_factor = (101 - position) / 100
ELSE:
  position_factor = 0 (or very low)
```

**Position Factor Examples:**

| Position | Factor | Percentage |
|----------|--------|------------|
| 1 | 1.0 | 100% |
| 5 | 0.96 | 96% |
| 10 | 0.91 | 91% |
| 20 | 0.81 | 81% |
| 30 | 0.71 | 71% |
| 50 | 0.51 | 51% |
| 75 | 0.26 | 26% |
| 100 | 0.01 | 1% |
| 101+ | 0 | 0% |

### Usage in Calculations

1. **Position Credit** (for value score):
   ```
   position_credit = monthly_searches × cpc × position_factor × 0.1
   ```

2. **Position Multiplier** (for budget):
   ```
   normalized_position = √(position_factor)
   position_multiplier = 0.5 + (0.9 × normalized_position)
   ```

3. **CTR Adjustment** (for search volume budget):
   ```
   expected_ctr = 0.1 × (1 + (2 × position_factor))
   ```

---

## 6. Budget Efficiency Scoring

### Function: `calculate_budget_efficiency()`

Calculates efficiency score (0-100) based on how well the budget aligns with potential clicks.

**Formula:**
```
IF monthly_budget == 0: return 0

potential_clicks = monthly_searches × 0.1
cost_per_click_actual = monthly_budget / potential_clicks
efficiency_ratio = cpc / cost_per_click_actual

Score assignment:
  IF efficiency_ratio ≤ 0.5:  100 (Excellent)
  ELSE IF ≤ 0.75:             80 (Good)
  ELSE IF ≤ 1.0:              60 (Average)
  ELSE IF ≤ 1.25:             40 (Below average)
  ELSE:                        20 (Poor)
```

**Interpretation:**
- Lower `efficiency_ratio` = better efficiency
- Score of 100 = Excellent (actual CPC is much lower than potential cost per click)
- Score of 20 = Poor (actual CPC is much higher than allocated cost per click)

**Note**: This function is defined but may not be actively used in the current implementation.

---

## 7. Recommendation Engine

### Function: `get_budget_recommendation()`

Generates contextual recommendations based on budget tier, trend, and search volume.

### Decision Tree

#### Tier 1: High Budget (≥ $300.00)

```
IF current_trend ≥ 0.6 (strong upward):
  → "Premium opportunity - high budget with strong upward trend"
ELSE IF current_trend ≤ -0.4 (strong decline):
  → "High budget risk - declining trend, consider reducing spend"
ELSE:
  → "High budget keyword - monitor ROI closely"
```

#### Tier 2: Medium-High Budget ($200.00 - $299.99)

```
IF current_trend ≥ 0.6 (strong upward):
  → "Strong investment - trending upward with good budget allocation"
ELSE IF current_trend ≥ 0.4 (moderate growth):
  → "Solid investment - moderate growth trend"
ELSE IF current_trend ≤ -0.4 (strong decline):
  → "Caution - declining trend despite medium budget"
ELSE:
  → "Moderate investment - stable performance"
```

#### Tier 3: Medium Budget ($100.00 - $199.99)

```
IF current_trend ≥ 0.6 (strong upward):
  → "Good opportunity - trending upward with reasonable budget"
ELSE IF monthly_searches ≥ 2,000 (high volume):
  → "High-volume opportunity - good search volume"
ELSE IF current_trend ≤ -0.2 (slight decline):
  → "Monitor closely - slight decline in trend"
ELSE:
  → "Balanced investment - moderate budget and stable trend"
```

#### Tier 4: Low-Medium Budget ($50.00 - $99.99)

```
IF monthly_searches ≥ 1,000 (medium volume):
  → "Low-cost, high-volume opportunity"
ELSE IF current_trend ≥ 0.4 (moderate growth):
  → "Emerging opportunity - growing trend with low cost"
ELSE:
  → "Budget-friendly option - low cost entry point"
```

#### Tier 5: Low Budget (< $50.00)

```
IF monthly_searches ≥ 500 (decent volume):
  → "Low-budget, decent volume - good for testing"
ELSE IF current_trend ≥ 0.6 (strong upward):
  → "Emerging trend - low cost, high potential"
ELSE:
  → "Low-budget keyword - minimal investment for testing"
```

---

## 8. Trend Classification Categories

### Trend Category Mapping

Complete mapping of trend values to categories:

| current_trend Value | Category | Description |
|---------------------|----------|-------------|
| `≥ 0.8` | exploding | Explosive growth - high opportunity |
| `0.6 to 0.79` | rising | Strong upward trend - good opportunity |
| `0.4 to 0.59` | growing | Moderate growth - steady opportunity |
| `-0.19 to 0.39` | stable | Stable search volume - reliable |
| `-0.39 to -0.2` | declining | Declining interest - monitor closely |
| `-0.59 to -0.4` | falling | Falling trend - consider alternatives |
| `< -0.6` | crashing | Crashing trend - avoid or pivot |

---

## 9. Calculation Examples

### Example 1: Position 1 Keyword

**Inputs:**
- Monthly searches: 1,000
- CPC: $10.00
- Traffic cost: $5,000.00
- Position: 1
- Current trend: 0.7 (rising)

**Calculation Steps:**

1. **Traffic Cost Budget**: $5,000 × 0.35 = $1,750.00
2. **Search Volume Budget**:
   - Position factor: (101-1)/100 = 1.0
   - Expected CTR: 0.1 × (1 + 2×1.0) = 0.3 (30%)
   - Potential clicks: 1,000 × 0.3 = 300
   - Search volume budget: 300 × $10 × 0.35 = $1,050.00
3. **Base Budget**: max($1,750, $1,050) = $1,750.00
4. **Position Multiplier**:
   - Position factor: 1.0
   - Normalized: √1.0 = 1.0
   - Multiplier: 0.5 + (0.9 × 1.0) = 1.4x
5. **Trend Multiplier**: 1.1x (current_trend 0.7 is moderate growth)
6. **Position & Trend Budget**: $1,750 × 1.4 × 1.1 = $2,695.00
7. **Final Budget**: min($400, $2,695) = **$400.00** (capped at max)

**Result:**
- Monthly Budget: $400.00
- Value Score: 5 (Premium Value)
- Recommendation: "Premium opportunity - high budget with strong upward trend"

---

### Example 2: Position 14 Keyword (Same Traffic)

**Inputs:**
- Monthly searches: 1,000
- CPC: $10.00
- Traffic cost: $5,000.00
- Position: 14
- Current trend: 0.7 (rising)

**Calculation Steps:**

1. **Traffic Cost Budget**: $5,000 × 0.35 = $1,750.00
2. **Search Volume Budget**:
   - Position factor: (101-14)/100 = 0.87
   - Expected CTR: 0.1 × (1 + 2×0.87) = 0.274 (27.4%)
   - Potential clicks: 1,000 × 0.274 = 274
   - Search volume budget: 274 × $10 × 0.35 = $959.00
3. **Base Budget**: max($1,750, $959) = $1,750.00
4. **Position Multiplier**:
   - Position factor: 0.87
   - Normalized: √0.87 ≈ 0.933
   - Multiplier: 0.5 + (0.9 × 0.933) ≈ 1.34x
5. **Trend Multiplier**: 1.1x
6. **Position & Trend Budget**: $1,750 × 1.34 × 1.1 ≈ $2,579.50
7. **Final Budget**: min($400, $2,579.50) = **$400.00** (capped at max)

**Result:**
- Monthly Budget: $400.00
- Value Score: 5 (Premium Value)
- Recommendation: "Premium opportunity - high budget with strong upward trend"

**Note**: In this example, both hit the max cap. With lower traffic costs, position differences would be more apparent.

---

### Example 3: Low Volume Keyword - Position 1 vs Position 14

**Inputs:**
- Monthly searches: 100
- CPC: $5.00
- Traffic cost: $200.00
- Position: 1
- Current trend: 0.3 (stable)

**Position 1 Calculation:**
1. Traffic cost budget: $200 × 0.35 = $70.00
2. Search volume budget:
   - Expected CTR: 0.3 (30%)
   - Potential clicks: 100 × 0.3 = 30
   - Search volume budget: 30 × $5 × 0.35 = $52.50
3. Base budget: max($70, $52.50) = $70.00
4. Position multiplier: 1.4x
5. Trend multiplier: 1.0x
6. Final: $70 × 1.4 × 1.0 = **$98.00**

**Position 14 Calculation (same inputs, position=14):**
1. Traffic cost budget: $200 × 0.35 = $70.00
2. Search volume budget:
   - Expected CTR: 0.274 (27.4%)
   - Potential clicks: 100 × 0.274 = 27.4
   - Search volume budget: 27.4 × $5 × 0.35 = $47.95
3. Base budget: max($70, $47.95) = $70.00
4. Position multiplier: 1.34x
5. Trend multiplier: 1.0x
6. Final: $70 × 1.34 × 1.0 = **$93.80**

**Difference**: Position 1 gets **$98.00**, Position 14 gets **$93.80** - a **$4.20 difference** (4.3% higher for position 1).

---

## Summary of Key Rules

### Budget Calculation Priority:
1. **Base Budget**: Higher of traffic_cost-based or search_volume-based
2. **Position Adjustment**: Apply position multiplier (1.4x for pos 1, decreasing as position worsens)
3. **Trend Adjustment**: Apply trend multiplier (+20% to -20%)
4. **Clamping**: Enforce min ($25) and max ($400) constraints

### Value Score Calculation:
- **Separate** from budget calculation
- Uses position **credits** (subtracts from cost)
- Scores 1-5 based on final calculated cost

### Key Differences:
- **Budget calculation**: Position **increases** budget (better position = higher budget)
- **Value score**: Position **decreases** cost (better position = lower cost needed)

This dual approach reflects:
- **Budget**: Investment needed to maintain/grow (higher for valuable positions)
- **Value**: Cost efficiency considering current ranking (lower for better positions)

