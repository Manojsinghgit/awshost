# TOPUPGO — AWS Deployment Guide

This guide will walk you through deploying the TOPUPGO Django backend on Amazon Web Services (AWS) using **EC2**, **RDS (PostgreSQL)**, **Gunicorn**, and **Nginx**.

---

## Architecture Overview
- **Database:** AWS RDS (PostgreSQL)
- **Web Server:** AWS EC2 (Ubuntu 22.04 LTS or 24.04 LTS)
- **Application Server:** Gunicorn
- **Reverse Proxy:** Nginx
- **SSL Certificate:** Let's Encrypt (Certbot)

---

## Phase 1: Set up the Database (AWS RDS)

1. Log into your AWS Console and go to **RDS**.
2. Click **Create database**.
3. Select **PostgreSQL** (version 15 or 16).
4. Choose **Free tier** (if testing) or **Production** (if live).
5. **Settings:**
    *   **DB instance identifier:** `topupgo-db`
    *   **Master username:** `topupgo_user`
    *   **Master password:** `YourStrongDBPassword123!`
6. **Connectivity:**
    *   **VPC:** Default VPC.
    *   **Public access:** **No** (Security best practice; EC2 will connect internally).
    *   **VPC security group:** Create a new one named `topupgo-db-sg`.
7. Expand **Additional configuration**:
    *   **Initial database name:** `topupgo_db`
8. Click **Create database**. 
9. *Once created, copy the **Endpoint** (e.g., `topupgo-db.xxxxxxxx.ap-south-1.rds.amazonaws.com`). This will be your `DB_HOST`.*

---

## Phase 2: Set up the Server (AWS EC2)

1. Go to **EC2** and click **Launch instance**.
2. **Name:** `topupgo-server`
3. **OS:** Ubuntu (22.04 LTS or 24.04 LTS).
4. **Instance type:** `t2.micro` (free tier) or `t3.small` (for production).
5. **Key pair:** Create a new key pair (e.g., `topupgo-key.pem`) and download it.
6. **Network Settings:**
    *   Check **Allow SSH traffic** (Port 22).
    *   Check **Allow HTTP traffic** (Port 80).
    *   Check **Allow HTTPS traffic** (Port 443).
7. Click **Launch instance**.

### Configure RDS Security Group to allow EC2 access:
1. Go to your RDS Database's Security Group (`topupgo-db-sg`).
2. Edit Inbound Rules.
3. Add a rule: Type: `PostgreSQL`, Port: `5432`, Source: Choose the Security Group of your EC2 instance.
4. Save.

---

## Phase 3: Server Configuration & Code Setup

Open your terminal and connect to your EC2 instance:
```bash
chmod 400 topupgo-key.pem
ssh -i "topupgo-key.pem" ubuntu@<YOUR_EC2_PUBLIC_IP>
```

### 1. Update Server & Install Dependencies
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip python3-venv python3-dev libpq-dev postgresql-client nginx curl -y
```

### 2. Clone the Repository
Upload your code to a Git repository (like GitHub/GitLab), then clone it onto the server:
```bash
git clone https://github.com/yourusername/TOPUPGO.git
cd TOPUPGO
```
*(Alternatively, you can use `scp` to upload the code from your local machine to EC2).*

### 3. Set up Python Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install gunicorn
```

### 4. Configure Environment Variables (`.env`)
```bash
nano .env
```
Paste your production settings:
```ini
SECRET_KEY=generate_a_new_secure_key_here
DEBUG=False
ALLOWED_HOSTS=yourdomain.com,api.yourdomain.com,<YOUR_EC2_PUBLIC_IP>
DJANGO_SETTINGS_MODULE=topupgo.settings.production

# RDS Database Configuration
DB_NAME=topupgo_db
DB_USER=topupgo_user
DB_PASSWORD=YourStrongDBPassword123!
DB_HOST=topupgo-db.xxxxxxxx.ap-south-1.rds.amazonaws.com
DB_PORT=5432

# Encryption & Blockchain keys
ENCRYPTION_KEY=your_fernet_key
ETH_MAINNET_RPC_URL=https://mainnet.infura.io/v3/YOUR_KEY
ETH_TESTNET_RPC_URL=https://sepolia.infura.io/v3/YOUR_KEY
ETH_MAINNET_CHAIN_ID=1
ETH_TESTNET_CHAIN_ID=11155111
PLATFORM_WALLET_ADDRESS=0xYourPlatformWalletHere

CORS_ALLOWED_ORIGINS=https://yourfrontend.com
```

### 5. Run Migrations & Collect Static Files
```bash
python manage.py makemigrations
python manage.py migrate
python manage.py seed_data
python manage.py collectstatic --noinput
```

---

## Phase 4: Configure Gunicorn (Application Server)

We will set up Gunicorn as a systemd service so it runs automatically in the background.

### 1. Create a Gunicorn socket file
```bash
sudo nano /etc/systemd/system/gunicorn.socket
```
Paste:
```ini
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
```

### 2. Create a Gunicorn service file
```bash
sudo nano /etc/systemd/system/gunicorn.service
```
Paste (Replace `/home/ubuntu/TOPUPGO` if your path is different):
```ini
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/TOPUPGO
ExecStart=/home/ubuntu/TOPUPGO/venv/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn.sock \
          topupgo.wsgi:application

[Install]
WantedBy=multi-user.target
```

### 3. Start & Enable Gunicorn
```bash
sudo systemctl start gunicorn.socket
sudo systemctl enable gunicorn.socket
sudo systemctl status gunicorn.socket
```
*(You should see "Active: active (listening)")*

---

## Phase 5: Configure Nginx (Reverse Proxy)

Nginx will receive web traffic on port 80/443 and forward it to Gunicorn.

### 1. Create Nginx Configuration
```bash
sudo nano /etc/nginx/sites-available/topupgo
```
Paste:
```nginx
server {
    listen 80;
    server_name yourdomain.com <YOUR_EC2_PUBLIC_IP>;

    location = /favicon.ico { access_log off; log_not_found off; }
    
    # Serve static files directly
    location /static/ {
        root /home/ubuntu/TOPUPGO;
    }
    
    # Serve media files directly (if any)
    location /media/ {
        root /home/ubuntu/TOPUPGO;
    }

    # Proxy all other requests to Gunicorn
    location / {
        include proxy_params;
        proxy_pass http://unix:/run/gunicorn.sock;
    }
}
```

### 2. Enable the Configuration
```bash
sudo ln -s /etc/nginx/sites-available/topupgo /etc/nginx/sites-enabled
```

### 3. Test and Restart Nginx
```bash
sudo nginx -t
sudo systemctl restart nginx
```

If `nginx -t` says "successful", your API is now live at `http://<YOUR_EC2_PUBLIC_IP>`!

---

## Phase 6: Secure with HTTPS (Let's Encrypt / Certbot)

Once you point your domain name (e.g., `api.yourdomain.com`) to your EC2 Public IP using Route 53 or your DNS provider, install an SSL certificate:

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d api.yourdomain.com
```
Follow the prompts, and Certbot will automatically configure Nginx to use HTTPS and handle auto-renewals.

---

## 🎉 Congratulations!
Your TOPUPGO crypto wallet backend is now running securely on AWS! 🚀

### Useful Commands for Maintenance:
- **Restart App:** `sudo systemctl restart gunicorn`
- **View App Logs:** `sudo journalctl -u gunicorn -f`
- **View Django Logs:** `tail -f /home/ubuntu/TOPUPGO/logs/app.log`
- **View Nginx Error Logs:** `sudo tail -f /var/log/nginx/error.log`
