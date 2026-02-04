# phpMyAdmin Docker

A Docker setup for phpMyAdmin to manage MySQL databases.

## Prerequisites

- Docker
- Docker Compose
- MySQL running on your host machine

## Quick Start

1. **Navigate to this directory:**
   ```bash
   cd phpmyadmin-docker
   ```

2. **Configure environment variables (optional):**

   Edit the `.env` file if needed:
   ```env
   DB_PORT=3306
   DB_USERNAME=root
   DB_PASSWORD=your_password
   ```

3. **Start phpMyAdmin:**
   ```bash
   docker-compose up -d
   ```

4. **Access phpMyAdmin:**

   Open your browser and navigate to: http://localhost:8080

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PMA_HOST` | MySQL host address | `127.0.0.1` |
| `DB_PORT` | MySQL port | `3306` |
| `DB_USERNAME` | MySQL username | `root` |
| `DB_PASSWORD` | MySQL password | - |
| `UPLOAD_LIMIT` | Max upload size for SQL imports | `2G` |
| `APACHE_PORT` | Port for phpMyAdmin web interface | `8080` |

### Changing the Port

To use a different port (e.g., 9090), edit `docker-compose.yml`:
```yaml
environment:
  - APACHE_PORT=9090
```

### Network Mode

This setup uses `network_mode: host` which allows phpMyAdmin to connect directly to MySQL on `127.0.0.1`. This works without modifying MySQL's bind-address configuration.

## Commands

```bash
# Start phpMyAdmin
docker-compose up -d

# Stop phpMyAdmin
docker-compose down

# View logs
docker-compose logs -f

# Restart
docker-compose restart
```

## Troubleshooting

### Cannot connect to MySQL

1. **Check if MySQL is running:**
   ```bash
   sudo systemctl status mysql
   ```

2. **Verify MySQL credentials:**
   ```bash
   mysql -u root -p
   ```

3. **Check the .env file has correct credentials**

### Port already in use

Change `APACHE_PORT` in `docker-compose.yml`:
```yaml
environment:
  - APACHE_PORT=8081
```

### Access denied for user

Ensure the MySQL user has proper permissions:
```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'your_password';
FLUSH PRIVILEGES;
```

## Project Structure

```
phpmyadmin-docker/
├── docker-compose.yml    # Docker Compose configuration
├── .env                  # Environment variables
└── README.md             # This file
```
