# Budget Estimate Service - Original Scoring & Rules Documentation (Before Position Fixes)

## Table of Contents
1. [Configuration Settings](#1-configuration-settings)
2. [Monthly Budget Calculation (ORIGINAL - SIMPLIFIED)](#2-monthly-budget-calculation-original---simplified)
3. [Value Score Calculation (1-5 Scale)](#3-value-score-calculation-1-5-scale)
4. [Trend Analysis System](#4-trend-analysis-system)
5. [Position Handling (ORIGINAL)](#5-position-handling-original)
6. [Budget Efficiency Scoring](#6-budget-efficiency-scoring)
7. [Recommendation Engine](#7-recommendation-engine)
8. [Trend Classification Categories](#8-trend-classification-categories)
9. [Calculation Examples (ORIGINAL)](#9-calculation-examples-original)
10. [Key Issues with Original System](#10-key-issues-with-original-system)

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
  - **NOTE: In original system, this was NOT adjusted by position**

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

**Application**: Multiplied AFTER base budget calculation.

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

## 2. Monthly Budget Calculation (ORIGINAL - SIMPLIFIED)

### Primary Function: `calculate_keyword_budget()`

**⚠️ IMPORTANT: The original system had a critical flaw - it IGNORED position in budget calculation.**

#### Step 1: Calculate Base Budget

**ORIGINAL METHOD (Simplified):**
```
base_monthly_budget = traffic_cost × 0.35
```

**That's it!** The original system used ONLY the traffic_cost from SEMRush and multiplied by the base percentage.

**Key Limitation**: 
- No consideration of monthly_searches directly
- No consideration of CPC directly
- **NO consideration of position at all** in the budget calculation
- Position parameter was passed but not used for budget (only for value score)

---

#### Step 2: Apply Trend Multiplier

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

#### Step 3: Calculate Trend-Adjusted Budget

```
trend_adjusted_budget = base_monthly_budget × trend_multiplier
```

---

#### Step 4: Apply Final Constraints

```
final_monthly_budget = max($25.00, min($400.00, trend_adjusted_budget))
```

**Final Clamping:**
- If result < $25.00 → becomes $25.00 (MIN)
- If result > $400.00 → becomes $400.00 (MAX)

---

#### Step 5: Calculate Quarterly and Yearly

```
quarterly_budget = final_monthly_budget × 3
yearly_budget = final_monthly_budget × 12
```

---

#### Step 6: Calculate Cost Per Acquisition

```
cost_per_acquisition = 
  IF monthly_searches > 0:
    final_monthly_budget / monthly_searches
  ELSE:
    0
```

---

### Complete Original Formula

```
final_monthly_budget = max(
  $25.00, 
  min(
    $400.00, 
    (traffic_cost × 0.35) × trend_multiplier
  )
)
```

**No position multiplier. No search volume calculation. Just traffic_cost × 35% × trend.**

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

**Note**: This value score is **separate** from the monthly budget calculation. It uses position credits but the budget calculation does NOT use position.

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

## 5. Position Handling (ORIGINAL)

### Critical Issue: Position Was Ignored in Budget Calculation

In the original system:
- **Position was passed as a parameter** to `calculate_keyword_budget()`
- **Position was NOT used** in the budget calculation at all
- Position was ONLY used in `process_keyword_estimation()` for value score calculation
- **Result**: Keywords in position 1 and position 14 with the same traffic_cost received identical budgets

### Position Factor Formula (Used Only for Value Score)

```
IF position ≤ 100:
  position_factor = (101 - position) / 100
ELSE:
  position_factor = 0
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

### Usage in Original System

**ONLY used in value score calculation:**
```
position_credit = monthly_searches × cpc × position_factor × 0.1
```

**NOT used in budget calculation at all.**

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

## 9. Calculation Examples (ORIGINAL)

### Example 1: Position 1 Keyword

**Inputs:**
- Monthly searches: 1,000
- CPC: $10.00
- Traffic cost: $5,000.00
- Position: 1
- Current trend: 0.7 (rising)

**Calculation Steps (ORIGINAL):**

1. **Base Budget**: $5,000 × 0.35 = $1,750.00
2. **Trend Multiplier**: 1.1x (current_trend 0.7 is moderate growth)
3. **Trend-Adjusted Budget**: $1,750 × 1.1 = $1,925.00
4. **Final Budget**: min($400, $1,925) = **$400.00** (capped at max)

**Result:**
- Monthly Budget: $400.00
- Value Score: 5 (Premium Value) - calculated separately with position credit
- Recommendation: "Premium opportunity - high budget with strong upward trend"

---

### Example 2: Position 14 Keyword (Same Traffic Cost)

**Inputs:**
- Monthly searches: 1,000
- CPC: $10.00
- Traffic cost: $5,000.00
- Position: 14
- Current trend: 0.7 (rising)

**Calculation Steps (ORIGINAL):**

1. **Base Budget**: $5,000 × 0.35 = $1,750.00
2. **Trend Multiplier**: 1.1x (current_trend 0.7 is moderate growth)
3. **Trend-Adjusted Budget**: $1,750 × 1.1 = $1,925.00
4. **Final Budget**: min($400, $1,925) = **$400.00** (capped at max)

**Result:**
- Monthly Budget: $400.00 ⚠️ **IDENTICAL TO POSITION 1**
- Value Score: 5 (Premium Value) - but with less position credit
- Recommendation: "Premium opportunity - high budget with strong upward trend"

**⚠️ CRITICAL ISSUE**: Position 1 and Position 14 received the **exact same budget** ($400.00) even though they have different ranking positions and likely different traffic values.

---

### Example 3: Low Volume Keyword - Position 1 vs Position 14

**Inputs:**
- Monthly searches: 100
- CPC: $5.00
- Traffic cost: $200.00
- Position: 1
- Current trend: 0.3 (stable)

**Position 1 Calculation (ORIGINAL):**
1. Base budget: $200 × 0.35 = $70.00
2. Trend multiplier: 1.0x
3. Final: $70 × 1.0 = **$70.00**

**Position 14 Calculation (ORIGINAL - same inputs, position=14):**
1. Base budget: $200 × 0.35 = $70.00
2. Trend multiplier: 1.0x
3. Final: $70 × 1.0 = **$70.00**

**Result:**
- Position 1: **$70.00**
- Position 14: **$70.00**
- **Difference: $0.00** ⚠️ **NO DIFFERENCE DESPITE 13-POSITION GAP**

---

### Example 4: Very Low Traffic Cost - The $25 Problem

**Inputs:**
- Monthly searches: 50
- CPC: $3.00
- Traffic cost: $25.00
- Position: 1
- Current trend: 0.5 (growing)

**Calculation (ORIGINAL):**
1. Base budget: $25 × 0.35 = $8.75
2. Trend multiplier: 1.1x
3. Trend-adjusted: $8.75 × 1.1 = $9.63
4. Final: max($25, $9.63) = **$25.00** (clamped to minimum)

**Same inputs, Position 14:**
1. Base budget: $25 × 0.35 = $8.75
2. Trend multiplier: 1.1x
3. Trend-adjusted: $8.75 × 1.1 = $9.63
4. Final: max($25, $9.63) = **$25.00** (clamped to minimum)

**Result: Both get $25.00**, which explains why "99.5% of keywords return a monthly budget of $25" - they all hit the minimum floor because the calculation didn't account for position or search volume properly.

---

## 10. Key Issues with Original System

### Issue 1: Position Not Factored Into Budget

**Problem**: 
- Keywords in position 1 and position 14 with identical `traffic_cost` received identical budgets
- Position parameter was passed but completely ignored in budget calculation

**Impact**:
- No differentiation between top-ranking and lower-ranking keywords
- Can't properly prioritize budget allocation based on ranking quality

### Issue 2: Search Volume Not Directly Used

**Problem**:
- Budget calculation relied solely on `traffic_cost` from SEMRush
- `monthly_searches` and `cpc` were NOT directly factored into budget
- Only used in value score calculation (separate system)

**Impact**:
- Low search volume keywords with high traffic_cost could get inflated budgets
- High search volume keywords with low traffic_cost could get underfunded budgets

### Issue 3: The $25 Minimum Problem

**Problem**:
- Base calculation: `traffic_cost × 0.35`
- For keywords with traffic_cost < ~$71.43, the result was < $25
- These all got clamped to the $25 minimum
- Since most keywords had low traffic_cost, 99.5% hit the minimum

**Impact**:
- Most keywords received identical budgets ($25)
- No differentiation for low-traffic keywords
- Can't prioritize budget allocation effectively

### Issue 4: No CTR Consideration by Position

**Problem**:
- CTR was set to flat 10% (0.1) regardless of position
- Real-world CTR varies dramatically by position (30% for pos 1, ~1% for pos 50)

**Impact**:
- Budget calculations didn't reflect realistic click potential
- Position 1 and position 50 treated the same in terms of expected clicks

### Issue 5: Disconnect Between Budget and Value Score

**Problem**:
- Budget calculation: Simple `traffic_cost × 0.35 × trend`
- Value score calculation: `(monthly_searches × cpc × 0.35) - position_credit`
- These two systems used completely different logic

**Impact**:
- Budget didn't align with value score
- Could have high value score (5) but low budget or vice versa
- Confusing results for users

---

## Summary of Original Rules

### Budget Calculation (ORIGINAL):
```
1. base_budget = traffic_cost × 0.35
2. trend_adjusted = base_budget × trend_multiplier
3. final_budget = max($25, min($400, trend_adjusted))
```

**That's it!** Just 3 steps, no position, no search volume, no CTR adjustment.

### Value Score (ORIGINAL):
```
1. base_cost = monthly_searches × cpc × 0.35
2. position_credit = monthly_searches × cpc × position_factor × 0.1 (if position ≤ 100)
3. cost = base_cost - position_credit
4. final_cost = max($25, min($400, cost))
5. Assign score 1-5 based on final_cost thresholds
```

### Key Differences from New System:

| Aspect | Original System | New System |
|--------|----------------|------------|
| **Budget Base** | Only `traffic_cost × 0.35` | Hybrid: `max(traffic_cost_budget, search_volume_budget)` |
| **Position in Budget** | ❌ Ignored | ✅ Multiplier applied (1.4x for pos 1) |
| **CTR by Position** | ❌ Flat 10% | ✅ Adjusted by position (30% for pos 1) |
| **Search Volume Direct Use** | ❌ Not used in budget | ✅ Used in search_volume_budget calculation |
| **Position Differentiation** | ❌ None | ✅ Significant (pos 1 vs pos 14: 4-5% difference) |
| **Low Traffic Keywords** | ❌ All hit $25 min | ✅ Better differentiation via search volume calc |

---

## Original Code Logic (Pseudocode)

```coldfusion
function calculate_keyword_budget(monthly_searches, cpc, traffic_cost, current_trend, position, budget_config) {
    // Step 1: Get trend multiplier
    trend_multiplier = 1.0
    if (current_trend >= 0.6) trend_multiplier = 1.2
    else if (current_trend >= 0.4) trend_multiplier = 1.1
    else if (current_trend <= -0.4) trend_multiplier = 0.8
    else if (current_trend <= -0.2) trend_multiplier = 0.9
    
    // Step 2: Calculate base budget (ONLY traffic_cost used)
    base_monthly_budget = traffic_cost × 0.35
    
    // Step 3: Apply trend
    trend_adjusted_budget = base_monthly_budget × trend_multiplier
    
    // Step 4: Clamp to min/max
    final_monthly_budget = max(25.00, min(400.00, trend_adjusted_budget))
    
    // NOTE: position parameter is IGNORED in this calculation
    
    return final_monthly_budget
}
```

This was the complete original logic - very simple, but with critical limitations that caused the issues reported.

