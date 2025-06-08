# Security Notice

3DQ was developed with the use of AI technologies (Windsurf with Claude 3.7 Sonnet). We cannot verify that security best practices were followed during development or that the code is free of vulnerabilities.

## Important Security Considerations

### Local Network Only

For optimal security, run 3DQ on your local network rather than exposing it directly to the internet. This limits access to only devices connected to your network.

### Use VPN for Remote Access

If remote access is needed, consider using a VPN (Virtual Private Network) solution rather than exposing the application directly to the internet. This provides an encrypted tunnel to your local network.

Popular VPN solutions include:
- OpenVPN
- WireGuard
- Tailscale
- ZeroTier

## Data Protection

### Regular Backups

Keep regular backups of your database file located in the config directory. This ensures you can recover your data in case of hardware failure or other issues.

Simple backup command example:
```bash
# Create a backup of the database file
cp ~/3dq-data/3dq.sqlite ~/3dq-backups/3dq-backup-$(date +%Y%m%d).sqlite
```

### Container Updates

Check for updates regularly as security improvements may be released. To update your installation:

```bash
# Using docker run
docker pull ghcr.io/migz93/3dq:latest
docker stop 3dq
docker rm 3dq
docker run -d --name 3dq -p 6123:6123 -v ~/3dq-data:/config -e CONFIG_DIR=/config ghcr.io/migz93/3dq:latest

# Using docker-compose
docker-compose pull
docker-compose down
docker-compose up -d
```

## Additional Security Measures (Optional)

### Strong Passwords

If you implement authentication in front of 3DQ (e.g., using a reverse proxy), use strong, unique passwords.

### Reverse Proxy

For advanced users, placing 3DQ behind a reverse proxy like Nginx or Traefik can provide additional security features:
- SSL/TLS encryption
- Authentication
- Rate limiting
- Additional logging

## Reporting Issues

If you discover any security concerns with 3DQ, please report them by creating an issue on the project's GitHub repository.
