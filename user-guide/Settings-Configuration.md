# Settings Configuration

The Settings page in 3DQ allows you to configure global application settings that affect quotes, invoices, and the overall user experience.

## Accessing Settings

To access the Settings page:
1. Click on **Settings** in the sidebar navigation

## Available Settings

### General Settings

- **Company Name**: Your business name, displayed in the application and on invoices
- **Quote Prefix**: The prefix used for quote numbers (e.g., "3DQ" results in quote numbers like "3DQ-0001")
- **Currency Symbol**: The currency symbol used throughout the application (e.g., $, £, €)
- **Accent Color**: The primary color used for the application theme and branding

### Financial Settings

- **Electricity Cost**: The cost per kilowatt-hour (kWh) for electricity
- **Labour Rate**: The hourly rate charged for labor
- **Default Markup**: The default markup percentage applied to new quotes
- **Tax Rate**: The tax rate percentage applied to quotes and invoices (only displayed when greater than zero)

### Spoolman Integration

- **Enable Spoolman**: Toggle to enable/disable Spoolman integration
- **Spoolman URL**: The URL of your Spoolman instance (e.g., http://localhost:7912)

## Updating Settings

To update a setting:

1. Find the setting you want to change
2. Enter the new value in the input field
3. The setting is automatically saved when you click outside the input field or press Enter

## How Settings Affect Calculations

### Electricity Cost

The electricity cost setting is used to calculate power costs for 3D printing:
```
power_cost = print_time * printer_power_usage * electricity_cost_per_kwh
```

### Labour Rate

The labour rate setting is used to calculate labor costs:
```
labour_cost = (total_minutes / 60) * labour_rate_per_hour
```

### Default Markup

The default markup percentage is pre-filled when creating new quotes. It can be adjusted on a per-quote basis.

### Tax Rate

When the tax rate is greater than zero, tax is calculated and displayed on quotes and invoices:
```
tax = total_after_discount * (tax_rate / 100)
```

Tax is applied after markup and discount calculations.

## Branding Customization

### Company Name

The company name is displayed:
- In the application header
- On all generated invoices
- In the browser tab title

### Accent Color

The accent color is used throughout the application:
- In the sidebar
- For buttons and interactive elements
- In the logo (for elements with the "accent-color" class)
- In invoice headers

To change the accent color:
1. Click on the color picker in the Settings page
2. Select your desired color
3. The application theme will update immediately

## Best Practices

1. **Set realistic labor rates**: Ensure your labor rate covers your time appropriately
2. **Update electricity costs**: Keep your electricity cost up to date with your current utility rates
3. **Choose a professional accent color**: Select a color that matches your brand identity
4. **Use a consistent currency symbol**: Make sure all your quotes use the same currency
5. **Set an appropriate default markup**: Choose a markup that works for most of your quotes to minimize adjustments
