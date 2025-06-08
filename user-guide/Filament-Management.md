# Filament Management

The Filament Management system in 3DQ allows you to track and manage your 3D printing filaments, including their costs, which is essential for accurate quote generation.

## Accessing Filament Management

To access the Filament Management page:
1. Click on **Filaments** in the sidebar navigation

## Filament List

The Filament Management page displays a list of all your filaments with key information:
- Name
- Type (PLA, PETG, ABS, etc.)
- Color
- Price per kg
- Status (Active or Archived)

You can:
- Sort the list by clicking on column headers
- Filter by name or type using the search box
- Toggle between viewing all filaments or only active filaments

## Adding a New Filament

To add a new filament:

1. Click the **Add Filament** button
2. Fill in the following information:
   - **Name**: A descriptive name (e.g., "Prusament PLA Galaxy Black")
   - **Type**: The material type (PLA, PETG, ABS, TPU, etc.)
   - **Diameter**: Filament diameter in mm (typically 1.75 or 2.85)
   - **Spool Weight**: Total weight of filament in grams
   - **Spool Price**: The price you paid for the spool
   - **Density**: Material density (optional, used for advanced calculations)
   - **Color**: The color of the filament
   - **Link**: Optional URL to purchase the filament
3. Click **Save**

The system automatically calculates the price per kg based on the spool weight and price:
```
price_per_kg = (spool_price / spool_weight) * 1000
```

## Editing a Filament

To edit an existing filament:

1. Find the filament in the list
2. Click the **Edit** button (pencil icon)
3. Update the filament information
4. Click **Save**

## Archiving/Unarchiving Filaments

Rather than deleting filaments (which could break historical quotes), 3DQ uses an archiving system:

1. Find the filament in the list
2. Click the **Archive/Unarchive** button (archive icon)
3. Confirm your action

Archived filaments:
- Will not appear in dropdown menus when creating new quotes
- Will still be available for viewing historical quotes
- Can be unarchived at any time
- Are visible when you toggle "Show All" in the filament list

## Deleting a Filament

Deleting a filament should be done with caution, as it may affect historical quotes:

1. Find the filament in the list
2. Click the **Delete** button (trash icon)
3. Confirm the deletion

**Note**: You cannot delete a filament that is used in existing quotes. You must archive it instead.

## Spoolman Integration

3DQ can integrate with [Spoolman](https://github.com/Donkie/Spoolman), a filament management system for 3D printing. This allows you to synchronize your filament data from Spoolman to 3DQ.

To use this feature:

1. Navigate to **Settings**
2. Enable Spoolman integration
3. Enter your Spoolman URL
4. Return to the Filaments page
5. Click the **Sync with Spoolman** button

For more details on this integration, see the [Spoolman Integration](./Spoolman-Integration.md) guide.