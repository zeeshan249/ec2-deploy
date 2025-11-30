# AWS EC2 Laravel Deployment Guide 🚀

This documentation outlines the step-by-step process for setting up a production-ready Laravel application on an AWS EC2 Ubuntu instance using the Apache web server.

---

## 1. EC2 Setup ☁️
**Goal:** Create and configure an AWS EC2 instance with Ubuntu.

* **Instance Selection:** How to choose the correct instance type (e.g., t2.micro, t3.small).
* **Security Groups:** Configuring firewall rules (Allow SSH, HTTP, HTTPS).
* **SSH Keys:** Generating and managing Key Pairs (`.pem` / `.ppk`).


## 2. SSH Into Server 🔑
**Goal:** Securely connect to your remote EC2 machine.

**Supported Clients:**
* **Windows:** PuTTY, PowerShell, or CMD.
* **Cross-Platform:** Git Bash.
* **Unix-based:** Linux or macOS Terminal.

## 3. PHP + Git + Composer Setup 🐘
**Goal:** Install the core software stack required for Laravel.

* **PHP:** Installing the latest PHP version via the `ondrej/php` PPA.
* **Extensions:** Installing required Laravel extensions (bcmath, mbstring, xml, mysql, etc.).
* **Git & cURL:** Installing version control and transfer tools.
* **Composer:** Installing the PHP dependency manager globally.
* **Utilities:** Installing `zip` and `unzip` tools.

## 4. Apache Web Server Setup ⚙️
**Goal:** Configure Apache specifically to serve a Laravel application.

* **Installation:** Installing the Apache2 web server.
* **Permissions:** Setting correct ownership for `/var/www`.
* **Rewrite Module:** Enabling `mod_rewrite` for Laravel routing.
* **Virtual Hosts:** Creating `.conf` files for the domain.
* **DocumentRoot:** Pointing the server to the `/public` directory.

## 5. Common Apache Configurations 🛠️
**Goal:** Master the Apache directory structure and troubleshooting.

* **Structure:** Understanding `/etc/apache2`.
* **Key Directories:**
    * `sites-available` vs `sites-enabled`
    * `mods-enabled`
    * `apache2.conf` 
* **Site Management:** Commands to enable (`a2ensite`) and disable (`a2dissite`) sites.
* **Troubleshooting:** Fixing common file permission errors (403 Forbidden).
* **Deployment Strategy:** Running Laravel on a subfolder vs. root domain.
* **Maintenance:** Restarting and reloading Apache safely.

## 6. Make Your Website Live 🌍
**Goal:** Final production configuration and deployment.

* **Database:** Connecting the project to MySQL/MariaDB.

* **Environment:** Configuring the `.env` file (Database credentials, Debug mode = false).
* **Permissions:** Setting `775` permissions for `storage/` and `bootstrap/cache`.
* **App Key:** Generating the production application key.
* **Final Vhost:** locking down the Virtual Host configuration.
