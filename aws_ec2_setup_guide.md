# 🚀 Payment Gateway - AWS EC2 Complete Setup Guide

Yeh guide tumhare payment gateway ko AWS EC2 pe step-by-step setup karne ke liye hai.

---

## 📋 Requirements

| Item | Details |
|------|---------|
| **AWS Account** | Active AWS account with billing enabled |
| **Domain Name** | e.g., `pay.yourdomain.com` (HTTPS zaroori hai) |
| **EC2 Instance** | Ubuntu 22.04/24.04 LTS |
| **Instance Type** | `t3.small` (2 GB RAM) minimum for production |
| **Storage** | 20 GB SSD minimum |

---

## Step 1: EC2 Instance Launch Karo

1. AWS Console → **EC2** → **Launch Instance**
2. Settings:
   - **Name**: `Payment-Gateway`
   - **AMI**: Ubuntu Server 24.04 LTS (Free tier eligible)
   - **Instance Type**: `t3.small` (production) ya `t2.micro` (testing)
   - **Key Pair**: New key pair create karo (`.pem` file download hogi — **isko safe rakho!**)
   - **Storage**: 20 GB gp3

3. **Security Group** (Network Settings):

| Type | Port | Source | Purpose |
|------|------|--------|---------|
| SSH | 22 | My IP | Server access |
| HTTP | 80 | 0.0.0.0/0 | Website |
| HTTPS | 443 | 0.0.0.0/0 | SSL Website |
| MySQL | 3306 | 127.0.0.1 only | Database (local only) |

4. **Launch Instance** click karo

---

## Step 2: EC2 Se Connect Karo (SSH)

```bash
# Permission set karo key file ki
chmod 400 your-key.pem

# SSH se connect karo
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

---

## Step 3: Server Update + LAMP Stack Install

```bash
# System update
sudo apt update && sudo apt upgrade -y

# Apache install
sudo apt install apache2 -y

# PHP install (with all required extensions)
sudo apt install php php-mysql php-curl php-gd php-mbstring php-zip php-xml php-json libapache2-mod-php -y

# MySQL install
sudo apt install mysql-server -y

# Apache modules enable
sudo a2enmod rewrite
sudo a2enmod ssl
sudo a2enmod headers

# Apache restart
sudo systemctl restart apache2
sudo systemctl enable apache2
```

### Verify Installation:
```bash
php -v          # PHP version dikhega
apache2 -v      # Apache version dikhega
mysql --version # MySQL version dikhega
```

---

## Step 4: MySQL Database Setup

```bash
# MySQL me login karo
sudo mysql

# Database create karo
CREATE DATABASE payment_gateway CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# User create karo (password strong rakho!)
CREATE USER 'gateway_user'@'localhost' IDENTIFIED BY 'YourStr0ng@P@ssw0rd!';

# Permissions do
GRANT ALL PRIVILEGES ON payment_gateway.* TO 'gateway_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## Step 5: Code Upload Karo

### Option A: SCP se upload (Local machine se)
```bash
# Apne local machine se ye command run karo
# Pehle code ko zip karo
cd /Users/raushankumar/Downloads/
zip -r gateway.zip "2026 gateway/"

# EC2 pe upload karo
scp -i your-key.pem gateway.zip ubuntu@YOUR_EC2_PUBLIC_IP:/tmp/
```

### Option B: Git se (agar GitHub pe hai)
```bash
# EC2 pe:
cd /tmp
git clone https://github.com/your-repo/gateway.git
```

### EC2 pe code extract karo:
```bash
# EC2 pe SSH karo, phir:
cd /tmp
sudo apt install unzip -y
unzip gateway.zip

# Code ko web directory me move karo
sudo rm -rf /var/www/html/*
sudo cp -r "2026 gateway/"* /var/www/html/

# Permissions set karo
sudo chown -R www-data:www-data /var/www/html/
sudo chmod -R 755 /var/www/html/
```

---

## Step 6: Database Import Karo

```bash
# SQL file import karo
mysql -u gateway_user -p payment_gateway < /var/www/html/Database.sql
```

> [!IMPORTANT]
> Password enter karne ke baad import ho jayega. File badi hai (~122KB) toh thoda wait karo.

---

## Step 7: Database Config Update Karo

```bash
sudo nano /var/www/html/pages/dbInfo.php
```

File me ye values change karo:

```php
<?php
error_reporting(0);
date_default_timezone_set('Asia/Kolkata');

function connect_database() {
    $fetchType = "array";
    $dbHost = "localhost";
    $dbLogin = "gateway_user";                  // ← Change
    $dbPwd = "YourStr0ng@P@ssw0rd!";           // ← Change
    $dbName = "payment_gateway";                // ← Change
    $con = mysqli_connect($dbHost, $dbLogin, $dbPwd, $dbName);
    if (!$con) {
        die("Database Connection failed: " . mysqli_connect_errno());
    }
    return ($con);
}

// Database configuration
define('ADMIN_TOKEN', '4f4f2d5860edb2ee76ba899d3b63bd02');
define('DB_HOST', 'localhost');
define('DB_USERNAME', 'gateway_user');           // ← Change
define('DB_PASSWORD', 'YourStr0ng@P@ssw0rd!');  // ← Change
define('DB_NAME', 'payment_gateway');            // ← Change
?>
```

Save: `Ctrl+O`, Enter, `Ctrl+X`

---

## Step 8: Apache Virtual Host Configure Karo

```bash
sudo nano /etc/apache2/sites-available/gateway.conf
```

Ye paste karo (domain apna daalo):

```apache
<VirtualHost *:80>
    ServerName pay.yourdomain.com
    DocumentRoot /var/www/html

    <Directory /var/www/html>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/gateway_error.log
    CustomLog ${APACHE_LOG_DIR}/gateway_access.log combined
</VirtualHost>
```

```bash
# Site enable karo
sudo a2ensite gateway.conf
sudo a2dissite 000-default.conf

# Apache restart
sudo systemctl restart apache2
```

---

## Step 9: .htaccess Fix Karo

Tumhare `.htaccess` me cPanel-specific line hai, usse hatao:

```bash
sudo nano /var/www/html/.htaccess
```

**Ye lines DELETE karo** (file ke end me):
```apache
# php -- BEGIN cPanel-generated handler, do not edit
<IfModule mime_module>
  AddHandler application/x-httpd-ea-php73 .php .php7 .phtml
</IfModule>
# php -- END cPanel-generated handler, do not edit
```

Save karo.

---

## Step 10: Domain + SSL Setup (HTTPS)

### 10a. Domain Point Karo
Apne domain registrar me jaao aur **A Record** add karo:

| Type | Name | Value |
|------|------|-------|
| A | pay | YOUR_EC2_PUBLIC_IP |

> [!TIP]
> **Elastic IP** allocate karo EC2 instance ko, nahi toh restart pe IP badal jayega.
> EC2 → Elastic IPs → Allocate → Associate with instance

### 10b. SSL Certificate (Let's Encrypt - FREE)

```bash
# Certbot install karo
sudo apt install certbot python3-certbot-apache -y

# SSL certificate generate karo
sudo certbot --apache -d pay.yourdomain.com

# Auto-renew test
sudo certbot renew --dry-run
```

> [!CAUTION]
> **HTTPS zaroori hai!** UPI payment links bina HTTPS ke kaam nahi karte.

---

## Step 11: PHP Settings Optimize Karo

```bash
sudo nano /etc/php/8.3/apache2/php.ini
```

> [!NOTE]
> PHP version check karo: `php -v`. Agar 8.1 hai toh path me `8.3` ki jagah `8.1` daalo.

Ye values find karo (Ctrl+W se search karo) aur change karo:

```ini
upload_max_filesize = 50M
post_max_size = 50M
max_execution_time = 300
memory_limit = 256M
```

```bash
sudo systemctl restart apache2
```

---

## Step 12: QR Code Directory Permissions

```bash
# QR code images ke liye write permission
sudo chmod -R 777 /var/www/html/Qrcode/image/
sudo chown -R www-data:www-data /var/www/html/Qrcode/image/
```

---

## Step 13: Cron Jobs Setup Karo ⏰

Yeh sabse important step hai — cron jobs payment auto-confirm karte hain!

```bash
# Crontab edit karo
sudo crontab -e
```

Ye lines add karo (end me paste karo):

```cron
# ============================================
# Payment Gateway Cron Jobs
# Run every 1 minute for auto payment checking
# ============================================

# Main payment auto-fetch (all gateways)
* * * * * curl -s -o /dev/null https://pay.yourdomain.com/crons/cron_all.php

# Paytm/GPay specific cron (dedicated check)
* * * * * curl -s -o /dev/null https://pay.yourdomain.com/crons/paytm.php

# Master payment checker (10 API version)
* * * * * curl -s -o /dev/null https://pay.yourdomain.com/crons/pay.php

# Failed orders cleanup (every 5 minutes)
*/5 * * * * curl -s -o /dev/null https://pay.yourdomain.com/crons/fail.php

# Daily report (once daily at midnight)
0 0 * * * curl -s -o /dev/null https://pay.yourdomain.com/crons/daily_report.php
```

Save: `Ctrl+O`, Enter, `Ctrl+X`

### Verify Crons:
```bash
sudo crontab -l
```

> [!IMPORTANT]
> `pay.yourdomain.com` ki jagah apna actual domain daalo!

---

## Step 14: Security Hardening 🔒

### 14a. Crons folder ko direct access se protect karo
```bash
sudo nano /var/www/html/crons/.htaccess
```

```apache
# Only allow from localhost and server IP
Order Deny,Allow
Deny from all
Allow from 127.0.0.1
Allow from ::1
Allow from YOUR_EC2_PUBLIC_IP
```

### 14b. Sensitive files protect karo
```bash
sudo nano /var/www/html/pages/.htaccess
```

```apache
<Files "dbInfo.php">
    Order Allow,Deny
    Deny from all
</Files>
```

### 14c. Database.sql delete karo (production pe)
```bash
# Import hone ke baad SQL file hatao
sudo rm /var/www/html/Database.sql
```

### 14d. track.php delete karo (suspicious file)
```bash
# Yeh file suspicious hai — tracking script hai
sudo rm /var/www/html/crons/track.php
```

### 14e. Firewall setup
```bash
sudo ufw allow 22
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
```

---

## Step 15: Website Settings Update Karo

Browser me jaao: `https://pay.yourdomain.com`

1. **Admin Login**: 
   - Mobile: `12345`
   - Password: Check `users` table in database (hashed hai, reset kar sakte ho)

2. **phpMyAdmin** se `website_settings` table update karo:
   - `title` → Apna gateway name
   - `logo` → Apna logo path
   - `contact_email` → Apna email
   - `contact_phone` → Apna number
   - `recaptcha_site_key` → Google reCAPTCHA key
   - `recaptcha_secret_key` → Google reCAPTCHA secret

3. **siteconfig** table update karo:
   - `baseurl` → `pay.yourdomain.com`
   - `protocol` → `https://`

---

## Step 16: Testing Checklist ✅

| # | Test | How |
|---|------|-----|
| 1 | Website loads | Browser me `https://pay.yourdomain.com` open karo |
| 2 | Admin login works | Login page try karo |
| 3 | SSL working | URL me 🔒 lock icon dikhna chahiye |
| 4 | API works | `https://pay.yourdomain.com/api/create-order` POST karo |
| 5 | Payment page loads | Payment link se QR code dikhna chahiye |
| 6 | Cron running | `sudo crontab -l` se verify karo |
| 7 | Auto-success works | Payment karo aur 1-2 min wait karo, auto SUCCESS hona chahiye |
| 8 | Webhook sent | `callback_report` table me entry check karo |

---

## 🔧 Troubleshooting

### Problem: .htaccess not working / 404 errors
```bash
# mod_rewrite enable hai ya nahi check karo
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### Problem: Permission denied errors
```bash
sudo chown -R www-data:www-data /var/www/html/
sudo chmod -R 755 /var/www/html/
```

### Problem: Database connection error
```bash
# MySQL running hai check karo
sudo systemctl status mysql

# Credentials verify karo
mysql -u gateway_user -p payment_gateway
```

### Problem: Cron not working
```bash
# Cron service check
sudo systemctl status cron

# Manual test karo
curl -v https://pay.yourdomain.com/crons/paytm.php
```

### Problem: SSL error
```bash
# Certificate renew karo
sudo certbot renew

# Apache restart
sudo systemctl restart apache2
```

### Useful Log Commands:
```bash
# Apache error log
sudo tail -f /var/log/apache2/gateway_error.log

# Apache access log
sudo tail -f /var/log/apache2/gateway_access.log

# PHP errors
sudo tail -f /var/log/php_errors.log
```

---

## 📁 Final Directory Structure on EC2

```
/var/www/html/
├── .htaccess              ← URL routing rules
├── index.php              ← Main website
├── pages/
│   ├── dbInfo.php         ← Database credentials
│   └── dbFunctions.php    ← DB helper functions
├── merchant/
│   └── config.php         ← Merchant config
├── api/                   ← API endpoints
├── payment/               ← PhonePe payments
├── payment2/              ← Payment method 2
├── payment3/              ← Paytm Business
├── payment5/              ← Google Pay
├── crons/                 ← Auto-payment cron jobs
│   ├── cron_all.php       ← Master cron (calls all)
│   ├── paytm.php          ← Paytm/GPay specific
│   ├── pay.php            ← All API checker
│   └── fail.php           ← Failed order handler
├── Qrcode/                ← QR code generator
├── PHPMailer/             ← Email sending
└── assets/                ← CSS, JS, images
```

---

> [!WARNING]
> **Production Checklist:**
> - ✅ HTTPS enabled with valid SSL
> - ✅ Database credentials changed from defaults
> - ✅ `Database.sql` file deleted
> - ✅ `track.php` deleted (suspicious tracking script)
> - ✅ Crons directory protected
> - ✅ Firewall enabled (UFW)
> - ✅ Admin password changed
> - ✅ Regular backups configured
