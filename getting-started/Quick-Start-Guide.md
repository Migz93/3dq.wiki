# Quick Start Guide

This guide will help you get started with 3DQ after installation.

## First Login

After installing 3DQ and accessing it at `http://localhost:6123` (or your server's IP address), you'll be greeted with the home page.

## Exploring the Interface

### Navigation

The application has a sidebar menu with the following sections:

- **Home**: Overview dashboard
- **Quick Cost**: Generate fast cost calculations with minimal inputs
- **Quotes**: View and manage all quotes
- **Filaments**: Manage your filament inventory
- **Printers**: Configure your 3D printers
- **Hardware**: Manage additional components
- **Settings**: Configure global application settings

## Initial Setup

Before creating quotes, it's recommended to configure your settings and resources:

### 1. Configure Settings

Navigate to the **Settings** page to configure:

- Company name and branding
- Default markup percentage
- Labor rate per hour
- Electricity cost per kWh
- Currency symbol
- Tax rate (if applicable)
- Quote numbering prefix

### 2. Set Up Printers

Navigate to the **Printers** page to add your 3D printers:

1. Click "Add Printer"
2. Enter printer details:
   - Name
   - Material diameter
   - Purchase price
   - Depreciation time (hours)
   - Service cost
   - Power usage (watts)
3. Save the printer

### 3. Add Filaments

Navigate to the **Filaments** page to add your filaments:

1. Click "Add Filament"
2. Enter filament details:
   - Name
   - Type (PLA, PETG, etc.)
   - Diameter
   - Spool weight
   - Spool price
   - Color
   - Optional: link to purchase
3. Save the filament

### 4. Add Hardware Components

Navigate to the **Hardware** page to add components:

1. Click "Add Hardware"
2. Enter hardware details:
   - Name
   - Unit price
   - Optional: link to purchase
3. Save the hardware item

## Quick Cost Calculation

For a quick estimate of print costs:

1. Navigate to **Quick Cost**
2. Select your filament from the dropdown
3. Enter the filament weight in grams
4. Select your printer
5. Enter the estimated print time in hours

The page will display a breakdown of costs including:
- Filament cost
- Power usage
- Printer depreciation
- Total estimated cost

## Creating Your First Quote

### Detailed Quote

For a comprehensive quote:

1. Navigate to **Quotes** and click "Create Quote"
2. Follow the step-by-step process:
   - General Info: Enter customer name, quote title, and date
   - Filament: Select filament(s) and enter grams used
   - Hardware: Add any hardware components
   - Print Setup: Select printer and enter print time
   - Labor: Enter time spent on design, preparation, and post-processing
   - Summary: Review all costs and adjust markup/discount if needed
3. Save the quote

## Generating Invoices

From a saved quote:

1. Navigate to **Quotes** and select the quote
2. Click either:
   - "Generate Client Invoice" for a customer-facing invoice
   - "Generate Internal Invoice" for a detailed cost breakdown
3. Use the "Print/Save as PDF" button to save or print the invoice

## Next Steps

Explore the following guides for more detailed information:

- [Quote Builder](./Quote-Builder.md) for advanced quoting features
- [Filament Management](./Filament-Management.md) for filament inventory management
- [Spoolman Integration](./Spoolman-Integration.md) if you use Spoolman for filament tracking
