# Frappe Framework & ERPNext Installation Guide

A comprehensive guide for preparing your system, overcoming environment dependency roadblocks, and successfully setting up a stable Frappe Bench instance on Ubuntu/Debian environments.

---

## 1. System Update & User Configuration

Never install or manage Frappe Bench using the `root` user account. Create a dedicated `frappe` user with administrative `sudo` privileges:

```bash
# Update core operating system repositories
sudo apt-get update -y && sudo apt-get upgrade -y

# Create a dedicated system user
sudo adduser frappe
sudo usermod -aG sudo frappe

# Switch to the new user environment
su - frappe
```

---

## 2. Dependencies & Core Prerequisites Installation

Run the following commands sequentially to pull down essential runtime packages, database components, caching servers, and layout engines required by the framework:


      Python 3.6+
      Node.js 14+
      Redis 5                                       (caching and real time updates)
      MariaDB 10.3.x / Postgres 9.5.x               (to run database driven apps)
      yarn 1.12+                                    (js dependency manager)
      pip 20+                                       (py dependency manager)
      wkhtmltopdf (version 0.12.5 with patched qt)  (for pdf generation)
      cron                                          (bench's scheduled jobs: automated certificate renewal, scheduled backups)
      NGINX                                         (proxying multitenant sites in production)


```bash
# Core utilities, Python dev files, background tasking engines, and PDF layout tools
sudo apt-get install git python3-dev python3-setuptools python3-pip python3.12-venv software-properties-common curl redis-server xvfb libfontconfig wkhtmltopdf -y

# Install database server and client packages
sudo apt-get install mariadb-server mariadb-client -y

# Secure database access configurations
sudo mysql_secure_installation
```

### MariaDB Configuration
Frappe requires explicit internal configurations for character mappings and engine behaviors. Open your configuration block:

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Ensure your configuration file incorporates these exact keys inside the designated blocks:

```ini
[mysqld]
innodb-file-per-table=1
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci      

[mysql]
default-character-set = utf8mb4
```

Save (`Ctrl+O`, then `Enter`) and exit (`Ctrl+X`). Restart the database instance to push adjustments live:

```bash
sudo systemctl restart mariadb
```

---

## 3. Resolving Critical Ecosystem Roadblocks

Modern operating systems introduce specific isolation protocols that can disrupt vanilla installation steps. Use the solutions below to navigate past common dependency and compilation failures:

### Solution A: Resolving "This environment is externally managed" (PEP 668)
* **The Problem:** Modern Linux distributions explicitly protect the system-wide Python environment from being mutated by standard `pip3` invocations.
* **The Fix:** Deploy `pipx` to cleanly partition CLI binaries inside isolated global virtual environments:
  ```bash
  sudo apt install pipx -y
  pipx ensurepath
  source ~/.bashrc
  pipx install frappe-bench
  ```

### Solution B: Resolving `FileNotFoundError: [Errno 2] No such file or directory: 'uv'`
* **The Problem:** Modern iterations of Frappe Bench depend heavily on `uv` (a highly optimized Python package manager) to orchestrate local virtual environments (`env/bin/python`). If missing from the host, workspace initialization fails.
* **The Fix:** Globally expose the `uv` tool across your environment infrastructure using `pipx`:
  ```bash
  pipx install uv
  source ~/.bashrc
  ```

### Solution C: Resolving `FileNotFoundError: [Errno 2] No such file or directory: 'yarn'`
* **The Problem:** During build execution, Python calls out to a background terminal command utilizing `yarn` to fetch JavaScript libraries. The process halts if Node.js runtime layers or Yarn are missing from your current session `$PATH`.
* **The Fix:** Setup NVM to manage stable Node.js runtime packages, then mount Yarn globally using `npm`:
  ```bash
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
  source ~/.bashrc
  nvm install 18 && nvm use 18
  npm install -g yarn
  ```

### Solution D: Python Constraints & Dev Version Collisions
* **The Problem:** Intending a clean run of `bench init frappe-bench` without version specifications automatically fetches the cutting-edge development branch (`version-17-dev`). This unreleased branch strictly relies on unreleased Python specifications (`Python >=3.14`). When matched against your native system runtime (e.g., Python 3.12.3), dependency resolution errors trigger a hard stop.
* **The Fix:** Explicitly pull down stable, native-compatible lines such as `version-15`. Always clear out corrupted workspace folders before re-executing your build commands:
  ```bash
  # Purge old corrupted folders from the namespace
  rm -rf /home/sai/frappe-bench
  ```

---

## 4. Initializing the Bench & Creating Your Site

With environment blocks safely positioned, clear past remnant folders and deploy your application instances:

```bash
# Initialize a stable Frappe version-15 environment
bench init frappe-bench --frappe-branch version-15
cd frappe-bench/

# Create a new local website container (input your SQL root credentials when prompted)
bench new-site dcode.com

# Lock active focus onto your site configurations
bench use dcode.com

# Fetch and install the ERPNext ecosystem app
bench get-app erpnext --branch version-15
bench --site dcode.com install-app erpnext

# Launch the development servers
bench start
```