# Yield Curve Construction and Bond Pricing (RBA Data)

## Overview
This project constructs zero-coupon discount factors from Australian Government bond yields and uses them to price fixed-income securities.

The analysis is based on daily yield data published by the Reserve Bank of Australia (RBA).

## Objectives
- Bootstrap discount factors from par yields (2Y, 3Y, 5Y, 10Y)
- Interpolate missing maturities using log-linear interpolation
- Construct a full yield curve
- Price bonds using derived discount factors

## Data
- Source: Reserve Bank of Australia (RBA)
- Frequency: Daily
- Maturities: 2, 3, 5, 10 years

## Methodology
1. Clean and preprocess raw yield data
2. Bootstrap discount factors assuming semi-annual coupons
3. Interpolate discount factors for intermediate maturities
4. Construct a full yield curve
5. Price bonds using the term structure

## Key Concepts
- Term structure of interest rates
- Discount factors
- Bootstrapping
- Log-linear interpolation
- Bond pricing

## Results
The model successfully:
- Generates a consistent term structure
- Prices bonds using derived discount factors
- Demonstrates the impact of interpolation choices on valuation

## Next Steps
- Compare interpolation methods (linear vs log-linear)
- Extend to forward rate estimation
- Apply to portfolio valuation