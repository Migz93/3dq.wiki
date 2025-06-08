# Quick Cost

The Quick Cost feature in 3DQ provides a simple way to calculate the basic cost of a 3D print. It's designed to give you a quick estimate of material and machine costs without any markups or additional fees.

## Accessing Quick Cost

To access the Quick Cost feature:
1. Click on **Quick Cost** in the sidebar navigation

## Using Quick Cost

The Quick Cost page provides a minimal interface with only the essential inputs:

### Filament Information
- **Filament**: Select a filament from your inventory
- **Grams Used**: Enter the amount of filament used in grams

The system automatically calculates the filament cost using:
```
filament_cost = (grams_used / 1000) * price_per_kg
```

### Print Information
- **Printer**: Select the printer used for the job
- **Print Time (hours)**: Enter the estimated print time in hours

The system automatically calculates:
```
power_cost = print_time * power_usage * electricity_cost_per_kwh
depreciation_cost = print_time * depreciation_per_hour
```

## Cost Summary

The Quick Cost page shows a simple cost breakdown:
- Filament cost
- Power cost
- Printer depreciation cost
- **Total Cost**: The sum of all above costs

## Notes
- This is a quick estimate only and doesn't include labor, hardware, markups, or other business costs
- For a comprehensive quote with all options, use the full Quote Builder
- Calculations are not saved to the database
