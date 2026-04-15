# Apache Setup with DNS (Networking Lab Guide)

## Example Environment

Domain: **www.s39.zhjlab.bd**\
DNS IP: **172.17.100.39**\
Web directory: **/var/www/deyversonmygoat**

------------------------------------------------------------------------

# 1. Install Apache

``` bash
sudo apt update
sudo apt install apache2
```

Verify installation:

``` bash
systemctl status apache2
```

Expected:

    Active: active (running)

If not running:

``` bash
sudo systemctl start apache2
sudo systemctl enable apache2
```

------------------------------------------------------------------------

# 2. Check Apache Listening Port

``` bash
ss -tln
```

Expected output should include:

    0.0.0.0:80

This means Apache is listening for HTTP requests.

------------------------------------------------------------------------

# 3. Rename Default Apache Page

Go to default directory:

``` bash
cd /var/www/html
```

Rename default page:

``` bash
sudo mv index.html index.html.orig
```

This prevents Apache from showing the default page.

------------------------------------------------------------------------

# 4. Create Virtual Host Configuration

Go to configuration directory:

``` bash
cd /etc/apache2/sites-available
```

Copy default config:

``` bash
sudo cp 000-default.conf 001-mysite.conf
```

Edit the new configuration:

``` bash
sudo nano 001-mysite.conf
```

Example configuration:

``` apache
<VirtualHost *:80>

    ServerName www.s39.zhjlab.bd
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/deyversonmygoat

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

Explanation:

-   **ServerName** → domain name for the site
-   **DocumentRoot** → directory where website files exist
-   **ErrorLog** → stores error logs
-   **CustomLog** → records access logs

------------------------------------------------------------------------

# 5. Create Website Directory

``` bash
cd /var/www
sudo mkdir deyversonmygoat
```

Go into directory:

``` bash
cd deyversonmygoat
```

Create index page:

``` bash
sudo nano index.html
```

Example content:

``` html
<!DOCTYPE html>
<html>
<head>
<title>My Apache Site</title>
</head>
<body>

<h1>Welcome to www.s39.zhjlab.bd</h1>
<p>Apache server is working.</p>

</body>
</html>
```

------------------------------------------------------------------------

# 6. Configure Hosts File

Edit hosts file:

``` bash
sudo nano /etc/hosts
```

Example:

    127.0.0.1 localhost
    172.17.100.39 www.s39.zhjlab.bd
    172.17.100.25 www.s25.zhjlab.bd
    172.17.100.47 www.s47.zhjlab.bd
    172.17.100.49 www.s49.zhjlab.bd
    172.17.100.55 www.s55.zhjlab.bd

Explanation:

The hosts file maps domain names to IP addresses locally.

Example:

    www.s39.zhjlab.bd → 172.17.100.39

------------------------------------------------------------------------

# 7. Check Apache Configuration

``` bash
sudo apachectl configtest
```

Expected:

    Syntax OK

------------------------------------------------------------------------

# 8. Enable Your Site

``` bash
sudo a2ensite 001-mysite.conf
```

Disable default site:

``` bash
sudo a2dissite 000-default.conf
```

------------------------------------------------------------------------

# 9. Reload Apache

``` bash
sudo systemctl reload apache2
```

or restart:

``` bash
sudo systemctl restart apache2
```

------------------------------------------------------------------------

# 10. Verify Enabled Sites

``` bash
ls -l /etc/apache2/sites-enabled/
```

You should see:

    001-mysite.conf

------------------------------------------------------------------------

# 11. Test Website

Open browser:

    http://www.s39.zhjlab.bd

Or test using terminal:

``` bash
curl http://www.s39.zhjlab.bd
```

------------------------------------------------------------------------

# 12. Access Friend's Website

Example friend domain:

    www.s25.zhjlab.bd

Add to hosts file:

    172.17.100.25 www.s25.zhjlab.bd

Test:

``` bash
ping www.s25.zhjlab.bd
curl http://www.s25.zhjlab.bd
```

If your friend's Apache server is running, the website will load.

------------------------------------------------------------------------

# 13. How DNS + Apache Works

1.  Browser requests:

```{=html}
<!-- -->
```
    www.s39.zhjlab.bd

2.  DNS resolves:

```{=html}
<!-- -->
```
    www.s39.zhjlab.bd → 172.17.100.39

3.  Browser connects to:

```{=html}
<!-- -->
```
    172.17.100.39:80

4.  Apache serves:

```{=html}
<!-- -->
```
    /var/www/deyversonmygoat/index.html

------------------------------------------------------------------------

# 14. Common Problems

### Apache inactive

Start service:

``` bash
sudo systemctl start apache2
```

### Default page showing

Disable default site:

``` bash
sudo a2dissite 000-default.conf
```

### Domain not resolving

Check hosts file:

``` bash
sudo nano /etc/hosts
```

### Config errors

``` bash
sudo apachectl configtest
```

------------------------------------------------------------------------

# Quick Command Summary

``` bash
sudo apt install apache2
systemctl status apache2
ss -tln

cd /var/www/html
sudo mv index.html index.html.orig

cd /etc/apache2/sites-available
sudo cp 000-default.conf 001-mysite.conf
sudo nano 001-mysite.conf

cd /var/www
sudo mkdir deyversonmygoat
cd deyversonmygoat
sudo nano index.html

sudo nano /etc/hosts

sudo apachectl configtest
sudo a2ensite 001-mysite.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```
