# Tax Configuration

3DQ includes a configurable tax rate feature that allows you to apply tax to your quotes and invoices. This guide explains how to configure and use the tax feature.

## Configuring the Tax Rate

The tax rate is a global setting that applies to all quotes and invoices:

1. Navigate to the **Settings** page
2. Find the "Tax Rate" field in the Financial Settings section
3. Enter your desired tax rate as a percentage (e.g., 20 for 20%)
4. The change is automatically saved and applied immediately

By default, the tax rate is set to 0, which means no tax will be displayed or calculated.

## How Tax is Calculated

Tax is calculated after markup and discount have been applied:

```
subtotal = filament_cost + hardware_cost + power_cost + depreciation_cost + labour_cost
markup = subtotal * (markup_percent / 100)
total_before_discount = subtotal + markup
discount = total_before_discount * (discount_percent / 100)
total_after_discount = total_before_discount - discount
tax = total_after_discount * (tax_rate / 100)
final_total = total_after_discount + tax
```

## Tax Display in Quotes

When the tax rate is greater than zero, the Quote Summary page will display:
- The subtotal after markup and discount
- The tax amount as a separate line item
- The final total including tax

If the tax rate is set to zero, no tax information will be displayed in the quote summary.

## Tax Display in Invoices

Both client and internal invoices will show tax information when the tax rate is greater than zero:

### Client Invoice
- Shows the subtotal after markup and discount
- Shows the tax amount as a separate line item
- Shows the final total including tax

### Internal Invoice
- Shows the detailed cost breakdown
- Shows the subtotal after markup and discount
- Shows the tax amount as a separate line item
- Shows the final total including tax

## Updating Tax for Existing Quotes

When you change the tax rate in Settings:
- New quotes will use the updated tax rate
- Existing quotes will continue to use the tax rate that was in effect when they were created
- When viewing an existing quote, you'll see tax calculations based on the current global tax rate

## Tax Considerations

### Regional Tax Requirements

Different regions have different tax requirements. Make sure to set your tax rate according to your local regulations.

### Tax-Inclusive vs. Tax-Exclusive Pricing

3DQ uses tax-exclusive pricing, which means the tax is calculated and added after the price has been determined. The final total includes the tax amount.

### Tax on Labor vs. Materials

3DQ applies the same tax rate to all components of a quote (materials, labor, etc.). If your local tax regulations require different tax rates for different components, you may need to adjust your pricing strategy accordingly.

## Best Practices

1. **Verify your tax rate**: Ensure your tax rate is set correctly according to your local regulations
2. **Update when necessary**: Update your tax rate whenever there are changes to tax regulations
3. **Consider tax in markup**: If you're in a region with high tax rates, you might want to adjust your markup strategy
4. **Be transparent**: Make sure your clients understand that tax will be added to the final price
5. **Include tax information**: When discussing prices with clients, be clear about whether quoted prices include or exclude tax
