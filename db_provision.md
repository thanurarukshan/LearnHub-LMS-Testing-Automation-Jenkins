# LearnHub — Database Provisioning Guide

This document contains every SQL/shell command you need to run **once** on the host MySQL server to prepare it for the LearnHub application.  
The rest of the stack (API + Frontend) is deployed via `docker compose up`.

---

## Prerequisites

- MySQL 8.0 is installed and running on your machine
- You have the root password: `Hello_there123`

Verify MySQL is running:

```bash
sudo systemctl status mysql
```

If it is not running, start it:

```bash
sudo systemctl start mysql
```

---

## Step 1 — Log in as Root

```bash
mysql -u root -p
```

Enter the password when prompted: `Hello_there123`

You should see the `mysql>` prompt.

---

## Step 2 — Create the Application Database

```sql
CREATE DATABASE IF NOT EXISTS learnhub
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

Verify it was created:

```sql
SHOW DATABASES;
```

You should see `learnhub` in the list.

---

## Step 3 — Create the Application User

```sql
CREATE USER IF NOT EXISTS 'learnhub'@'localhost' IDENTIFIED BY 'LearnHub2024!';
CREATE USER IF NOT EXISTS 'learnhub'@'%'         IDENTIFIED BY 'LearnHub2024!';
```

> **Why two entries?**  
> - `'learnhub'@'localhost'` — for connections from the host machine itself.  
> - `'learnhub'@'%'` — for connections from Docker containers (they appear as remote clients even though they run on the same machine).

---

## Step 4 — Grant Privileges

```sql
GRANT ALL PRIVILEGES ON learnhub.* TO 'learnhub'@'localhost';
GRANT ALL PRIVILEGES ON learnhub.* TO 'learnhub'@'%';
FLUSH PRIVILEGES;
```

---

## Step 5 — Exit MySQL Shell

```sql
EXIT;
```

---

## Step 6 — Import the Schema and Seed Data

Run the following command from the **project root** directory (`softwareTestingAndQA/`):

```bash
mysql -u root -p learnhub < db/learnhub_schema_fresh.sql
```

Enter root password `Hello_there123` when prompted.

This imports:
| Table | Description |
|---|---|
| `users` | User accounts (students, instructors) |
| `courses` | Course catalog with metadata |
| `course_modules` | Modules belonging to each course |
| `enrollments` | Student ↔ course enrollment records |
| `module_progress` | Per-module completion tracking |
| `notifications` | In-app notification messages |

And seeds sample data (2 users, 2 courses, 7 modules, 1 enrollment).

---

## Step 7 — Verify Tables Were Created

```bash
mysql -u learnhub -p'LearnHub2024!' learnhub -e "SHOW TABLES;"
```

Expected output:
```
+--------------------+
| Tables_in_learnhub |
+--------------------+
| course_modules     |
| courses            |
| enrollments        |
| module_progress    |
| notifications      |
| users              |
+--------------------+
```

---

## Step 8 — Allow Docker Containers to Connect

Docker containers on Linux connect to the host MySQL through the Docker host gateway IP.  
MySQL must be configured to listen on all interfaces (not just `127.0.0.1`).

### Check current bind-address:

```bash
sudo grep -r "bind-address" /etc/mysql/
```

### If it shows `bind-address = 127.0.0.1`, change it:

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Find the line:
```
bind-address = 127.0.0.1
```

Change it to:
```
bind-address = 0.0.0.0
```

Save and restart MySQL:

```bash
sudo systemctl restart mysql
```

### Verify MySQL is now listening on all interfaces:

```bash
sudo ss -tlnp | grep 3306
```

You should see `0.0.0.0:3306` in the output.

---

## ✅ Database is Ready

You can now deploy the full application stack with a single command:

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3001 |
| Backend API | http://localhost:5000 |
| MySQL (host) | localhost:3306 |

---

## Useful Maintenance Commands

### Reset the database (drop and re-import):

```bash
mysql -u root -p -e "DROP DATABASE IF EXISTS learnhub; CREATE DATABASE learnhub CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -p learnhub < db/learnhub_schema_fresh.sql
```

### Backup the current database:

```bash
mysqldump -u root -p learnhub > backup_$(date +%Y%m%d_%H%M%S).sql
```

### Quick health check (row counts per table):

```bash
mysql -u learnhub -p'LearnHub2024!' learnhub -e "
  SELECT 'users'           AS TableName, COUNT(*) AS Rows FROM users
  UNION ALL
  SELECT 'courses',                      COUNT(*)         FROM courses
  UNION ALL
  SELECT 'course_modules',               COUNT(*)         FROM course_modules
  UNION ALL
  SELECT 'enrollments',                  COUNT(*)         FROM enrollments
  UNION ALL
  SELECT 'module_progress',              COUNT(*)         FROM module_progress
  UNION ALL
  SELECT 'notifications',                COUNT(*)         FROM notifications;
"
```

### Check which user Docker containers connect as:

```bash
docker exec learnhub-api node -e "
  const mysql = require('mysql2/promise');
  mysql.createConnection({host:'host-gateway',user:'learnhub',password:'LearnHub2024!',database:'learnhub'})
    .then(c => c.query('SELECT USER()'))
    .then(([r]) => console.log(r))
    .catch(console.error);
"
```
