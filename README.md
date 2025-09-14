How to use this applicaion
just clone it and follow this step

## Step 1: Install LAMP Stack

On your Ubuntu EC2, run step by step:

1. Update Packages
```javascript
sudo apt update -y
sudo apt upgrade -y
```
2. Install Apache
```javascript
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl start apache2
```
3. Install PHP & Extensions

WordPress requires PHP + extensions:
```javascript
sudo apt install php php-mysql php-gd php-curl php-mbstring php-xml php-xmlrpc -y
sudo systemctl restart apache2
```
4. Install MySQL Client (to connect to AWS RDS)
```javascript
sudo apt install mysql-client -y
```
5. Test connection to AWS RDS:
```javascript
mysql -h <RDS_ENDPOINT> -u wpadmin -p
```
6. Set permissions:
```javascript
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

---
## Step 2: Configure WordPress

1. Create wp-config.php:
```javascript
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```
2. Edit DB details:
```javascript
define('DB_NAME', 'wordpressdb');
define('DB_USER', 'wpadmin');
define('DB_PASSWORD', 'YourStrongPassword');
define('DB_HOST', '<RDS_ENDPOINT>:3306');
```
## Step 3: Configure Apache
sudo nano /etc/apache2/sites-available/wordpress.conf
add:
```javascript
<VirtualHost *:80>
    ServerAdmin admin@example.com
    DocumentRoot /var/www/html
    ServerName example.com
    ServerAlias www.example.com

    <Directory /var/www/html>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
Enable configuration:
```javascript
sudo a2ensite wordpress.conf
sudo a2enmod rewrite
sudo systemctl restart apache2
```
---
## Step 4: Complete WordPress Setup via Browser

Open your EC2 public IP in a browser: http://<EC2_PUBLIC_IP>

WordPress setup screen appears:

Choose language

Set site title, admin user, password, email

Finish setup and login.
