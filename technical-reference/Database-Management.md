# Database Management

3DQ uses SQLite for data storage, which provides a lightweight, file-based database solution. This guide explains how to manage the 3DQ database.

## Database Location

The 3DQ database is stored in the `/config` directory inside the container, which is mapped to a directory on your host system (e.g., `~/3dq-data` or `./data`). The database file is named `3dq.sqlite`.

## Database Backup

Regular backups are essential to prevent data loss. Here's how to back up your 3DQ database:

### Manual Backup

```bash
# Stop the container to ensure data integrity
docker stop 3dq

# Copy the database file to a backup location
cp ~/3dq-data/3dq.sqlite ~/3dq-backups/3dq-backup-$(date +%Y%m%d).sqlite

# Restart the container
docker start 3dq
```

### Automated Backup

You can create a simple cron job to automate backups:

```bash
# Create a backup script
cat > ~/backup-3dq.sh << 'EOF'
#!/bin/bash
BACKUP_DIR=~/3dq-backups
mkdir -p $BACKUP_DIR
docker stop 3dq
cp ~/3dq-data/3dq.sqlite $BACKUP_DIR/3dq-backup-$(date +%Y%m%d).sqlite
docker start 3dq
# Keep only the last 7 backups
ls -t $BACKUP_DIR/3dq-backup-* | tail -n +8 | xargs rm -f
EOF

# Make it executable
chmod +x ~/backup-3dq.sh

# Add to crontab (runs every Sunday at 2 AM)
(crontab -l 2>/dev/null; echo "0 2 * * 0 ~/backup-3dq.sh") | crontab -
```

## Database Restoration

If you need to restore from a backup:

```bash
# Stop the container
docker stop 3dq

# Backup the current database (just in case)
cp ~/3dq-data/3dq.sqlite ~/3dq-data/3dq.sqlite.before-restore

# Copy the backup file to the data directory
cp ~/3dq-backups/3dq-backup-20230101.sqlite ~/3dq-data/3dq.sqlite

# Restart the container
docker start 3dq
```

## Database Reinitialization

If your database becomes corrupted or you want to start fresh:

```bash
# Stop the container
docker stop 3dq

# Backup the current database (just in case)
cp ~/3dq-data/3dq.sqlite ~/3dq-data/3dq.sqlite.backup

# Remove the database file
rm ~/3dq-data/3dq.sqlite

# Restart the container
docker start 3dq
```

The application will automatically create a new database with default data when it starts.

## Database Schema

The 3DQ database consists of several tables:

### Settings Table
Stores application settings as key-value pairs.

### Filaments Table
Stores information about filaments, including name, type, price, and color.

### Printers Table
Stores information about printers, including name, price, depreciation, and power usage.

### Hardware Table
Stores information about hardware components, including name and unit price.

### Quotes Table
Stores information about quotes, including title, customer name, markup, and total cost.

### Quote Filaments Table
Stores the filaments used in each quote, including quantity and cost.

### Quote Hardware Table
Stores the hardware components used in each quote, including quantity and cost.

### Quote Print Setup Table
Stores the print setup for each quote, including printer, print time, and costs.

### Quote Labour Table
Stores the labor information for each quote, including design time, preparation time, and cost.

For a detailed schema reference, see the [technical documentation](../assets/docs/README_TECHNICAL.md).

## Advanced Database Management

### Accessing the Database Directly

For advanced users who need to access the database directly:

```bash
# Enter the container
docker exec -it 3dq /bin/bash

# Access the SQLite database
sqlite3 /config/3dq.sqlite

# Run SQL commands
.tables
SELECT * FROM settings;
.quit

# Exit the container
exit
```

### Database Optimization

SQLite databases can benefit from occasional optimization:

```bash
# Enter the container
docker exec -it 3dq /bin/bash

# Optimize the database
sqlite3 /config/3dq.sqlite 'VACUUM;'

# Exit the container
exit
```

The `VACUUM` command rebuilds the database file, repacking it into a minimal amount of disk space.

## Troubleshooting

### Database Locked Errors

If you encounter "database is locked" errors:

1. Stop the 3DQ container
2. Wait a few seconds for any pending transactions to complete
3. Restart the container

### Database Corruption

Signs of database corruption include:
- Application crashes
- Error messages mentioning "malformed" or "corrupt" database
- Missing or incomplete data

If you suspect corruption, follow the database reinitialization steps above.

## Best Practices

1. **Regular backups**: Schedule regular backups of your database
2. **Version control**: Include the date in backup filenames
3. **Test restores**: Periodically test restoring from backups
4. **Monitor disk space**: Ensure sufficient disk space for database growth
5. **Update the application**: Keep 3DQ updated to benefit from database improvements
