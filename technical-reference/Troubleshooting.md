# Troubleshooting

This guide provides solutions to common issues you might encounter while using 3DQ.

## Database Issues

### Database Errors or Corruption

If you encounter database errors or suspect database corruption:

1. Stop the 3DQ container
2. Back up your current database file (even if corrupted)
3. Reinitialize the database:

```bash
# Stop the container
docker stop 3dq

# Back up the current database
cp ~/3dq-data/3dq.sqlite ~/3dq-data/3dq.sqlite.backup

# Remove the corrupted database
rm ~/3dq-data/3dq.sqlite

# Restart the container
docker start 3dq
```

The application will automatically create a new database with default data when it starts.

### Missing Data

If quotes, filaments, printers, or hardware items are missing:

1. Check if they are archived rather than deleted
2. For archived items, use the "Show All" toggle on the respective page
3. If truly missing, check your database backups

## Docker Issues

### Container Won't Start

If the 3DQ container fails to start:

1. Check the container logs:
```bash
docker logs 3dq
```

2. Common issues include:
   - Port conflicts: Another application is using port 6123
   - Permission issues: The container can't write to the mounted volume
   - Database corruption: The SQLite database is corrupted

### Port Conflicts

If another application is using port 6123:

```bash
# Stop the container
docker stop 3dq

# Remove the container
docker rm 3dq

# Run with a different port (e.g., 6124)
docker run -d \
  --name 3dq \
  -p 6124:6123 \
  -v ~/3dq-data:/config \
  -e CONFIG_DIR=/config \
  ghcr.io/migz93/3dq:latest
```

Then access 3DQ at http://localhost:6124

### Permission Issues

If the container can't write to the mounted volume:

```bash
# Fix permissions on the data directory
sudo chown -R 1000:1000 ~/3dq-data

# Restart the container
docker restart 3dq
```

## Application Issues

### Frontend Not Loading

If the frontend doesn't load or shows errors:

1. Clear your browser cache
2. Try a different browser
3. Check if the container is running:
```bash
docker ps | grep 3dq
```

### Calculation Errors

If you notice incorrect calculations in quotes:

1. Verify your settings (electricity cost, labor rate, etc.)
2. Check the filament and printer configurations
3. Manually verify the calculations using the [Calculations Reference](./Calculations-Reference.md)

### Spoolman Integration Issues

If the Spoolman integration isn't working:

1. Verify your Spoolman URL in Settings
2. Ensure Spoolman is running and accessible
3. Check the Spoolman API response by visiting `{spoolman_url}/api/v1/spool` in your browser
4. Try disabling and re-enabling the integration

## Invoice Generation Issues

### Invoices Not Generating

If invoices aren't generating:

1. Ensure the quote has all required data
2. Check if your browser is blocking pop-ups
3. Try using a different browser

### Invoice Styling Issues

If invoices don't look right when printed:

1. Use Chrome or Edge for best printing results
2. Ensure print settings are set to include background graphics
3. Try the "Save as PDF" option instead of printing directly

## Performance Issues

### Slow Application

If the application is running slowly:

1. Check your server resources (CPU, memory)
2. Consider increasing resources allocated to Docker
3. If you have many quotes, consider archiving old ones

## Node.js Version Issues

As noted in the technical documentation, 3DQ requires Node.js v20 for proper compatibility with the better-sqlite3 module. If you're running into issues related to Node.js version:

1. Ensure you're using the official Docker image which includes the correct Node.js version
2. If building from source, make sure to use Node.js v20:
```bash
# Check Node.js version
node --version

# Should output v20.x.x
```

## Getting Help

If you continue to experience issues:

1. Check the server logs for more detailed error messages:
```bash
docker logs 3dq
```

2. Create an issue on the project's GitHub repository with:
   - A detailed description of the problem
   - Steps to reproduce the issue
   - Error messages from the logs
   - Your environment details (Docker version, browser, etc.)
