# Data Modeling Notes

## Dataset Overview
- Source: British Airways customer review data
- Grain: One row represents one customer review
- Time Dimension: Date Flown (used for trend analysis)

## Core Metrics Definitions

### 1. Overall Rating
- Field: rating
- Scale: 1–10
- Aggregation: Average
- Description: Captures overall customer satisfaction for a given flight experience

### 2. Seat Comfort
- Field: seat_comfort
- Scale: 1–5
- Aggregation: Average
- Description: Measures perceived seating comfort across different cabin classes

### 3. Cabin Staff Service
- Field: cabin_staff_service
- Scale: 1–5
- Aggregation: Average
- Description: Reflects passenger satisfaction with onboard staff behavior and service quality

### 4. Food & Beverages
- Field: food_beverages
- Scale: 1–5
- Aggregation: Average
- Description: Measures satisfaction with meal quality and beverage offerings

### 5. Ground Service
- Field: ground_service
- Scale: 1–5
- Aggregation: Average
- Description: Evaluates airport experience including check-in, boarding, and ground handling

### 6. Value for Money
- Field: value_for_money
- Scale: 1–5
- Aggregation: Average
- Description: Indicates perceived fairness of ticket pricing relative to experience delivered

## Calculated Fields

### Metric Selected
- Logic:
  CASE [Metric Parameter]
    WHEN 'Overall Rating' THEN AVG([rating])
    WHEN 'Seat Comfort' THEN AVG([seat_comfort])
    WHEN 'Cabin Staff Service' THEN AVG([cabin_staff_service])
    WHEN 'Food & Beverages' THEN AVG([food_beverages])
    WHEN 'Ground Service' THEN AVG([ground_service])
    WHEN 'Value for Money' THEN AVG([value_for_money])
  END

- Purpose:
  Enables dynamic KPI switching across dashboard

## Date Handling
- Date Field Used: date_flown
- Level: Month (Continuous)
- Used for trend analysis
