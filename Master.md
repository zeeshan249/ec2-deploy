# Creating AWS EC2 instance

First go to settings search for ec2 in window and clik on the result  
after launching an instance choose application and os images

Provide A Virtual Server Name

Make sure to choose Ubuntu

Note that if You choose a Different linux distro the username will change automatically

![Image](https://prnt.sc/rFwOGk5JF2o-)

For Instance Type Choose Any Free tier machine in beginning

Next part is Choosing A mechanism for login into the server

We Will use SSH To login in to the server so We Have to Generate a New Key Pair

Basically WE Will be SSH into the sytem from our local terminal

![Image](https://prnt.sc/aoghEgxuvZid)

For this tutorial we will download Putty its Pretty Famous for Connecting to remote systems

Download The pem file (This is mostly for mac but there is a workaround)  
refer to my **GenerateSSH.md** file.

If you Downloaded the PPK file (Would suggest you to use putty to connect it)  
I will show you another bonus how to convert the PPK file to PEM for easier access

---

## Using PuTTY (Windows)

PuTTY is widely used for connecting to remote systems, especially when you have a **.ppk** file.  
If you downloaded a `.ppk` key pair, open PuTTY and use it directly to connect to your EC2 instance.

---

## Bonus: Converting PPK to PEM

If you only have a `.ppk` file and want a `.pem` file, you can convert it using **PuTTYgen**:

1. Open **PuTTYgen**.
2. Click **Load** and choose your `.ppk` file.
3. Go to **Conversions → Export OpenSSH key**.
4. Save the exported file as `.pem`.

For More information refer to my **GenerateSSH.md** file.

---

## Network Settings

For Network setting You choose **0.0.0.0** each time to allow traffic from anywhere.  
If it's a secure application that only a specific IP should access, then enter a **custom IP address**.

![Image](https://prnt.sc/X9bASXSU34Dy)

Then Click on **Launch instance**.

Next Navigate to **Instances → See running instances**  
and click on your running instance.

You will see something like this:

Click on **Instance ID**

![Instance ID](https://prnt.sc/sIDjHcUPpGKn)

On the next page click on **Connect**

![Connect Button](https://prnt.sc/HLSiR2u9n6or)

We Will Connect using **SSH client** by clicking on the option:

![SSH Client Option](https://prnt.sc/ETwdgCsMW7Vr)

It’s the best and secure one — nothing wrong with going through the other processes.

Navigate to **GenerateSSH.md** file. for conversion of ppk or pem
i have listed some common problems found while doing so

---

# Connecting to The AWS Machine

After following the instructions in **GenerateSSH.md** file, please connect using PowerShell, Git Bash, or any terminal tool.

Use the following SSH command:

```
ssh -i "Demo.pem" ubuntu@machinename.ap-south-1.compute.amazonaws.com
```

This command will be shown in the AWS dashboard when you click **Connect** on your EC2 instance.  
See the example below:

![SSH Image](https://prnt.sc/NXOBCADUIMo8)

Follow the instructions in the command prompt — it's self-explanatory.  
And voila! You are now connected to a **fresh AWS instance with Ubuntu installed**.

---

## Update the Machine

Run:

```
sudo apt update
```

Then upgrade all packages:

```
sudo apt upgrade -y
```

(The `-y` flag auto-approves all prompts.)

---

## Install Apache2

Install Apache:

```
sudo apt install apache2 -y
```

Check the status:

```
systemctl status apache2
```

![Below Image](https://prnt.sc/4rHShs2jPJWV)

If it is **not running**, start the service:

```
sudo systemctl start apache2
```

Next Install 3 packages

## Installing GIT & PHP
```
sudo apt install -y git curl unzip
```

---
# 1. Add the repository
```
sudo add-apt-repository ppa:ondrej/php -y
```
The official Ubuntu repositories often have older versions of PHP. This command adds the "Ondrej PPA," which is the gold standard in the Linux community for getting the absolute latest PHP versions (like PHP 8.2, 8.3, etc.) safely.

# 2. Update the package list

```
sudo apt update -y
```
Note that update  -y should be discouraged in already  running production environment it may break the system so use it carefully

# 3. Install PHP and extensions (Skipping the full system upgrade)
```
sudo apt install php php-cli php-fpm php-mbstring php-bcmath php-curl php-xml php-sqlite3 php-mysql php-zip php-gd php-intl php-opcache php-imagick -y
```
---

---

Note this will install latest version of php if you need other versions adjust accordingly

# 4.Install MySql 

```
sudo apt update
sudo apt install mysql-server -y
sudo systemctl status MySQL  (To Check the MySql Server Is Running Or Not)
```

We Have Installed

# 5.Install phpmyadmin (For Accessing The DB)
```
sudo apt install phpmyadmin -y
```
---
You’ll be asked to select a web server — choose Apache2 using the Spacebar → then press Enter.

When prompted to configure the database for phpMyAdmin, select Yes.

Then set a phpMyAdmin application password (you can use something simple like mytestapp for local setup).

**Enable The PHP MySql Extension If Not Already**

```
sudo apt install php-mbstring php-zip php-gd php-json php-curl -y
sudo phpenmod mbstring
sudo systemctl restart apache2

```
# 6.Create A Symlink In Case phpmyadmin isnt auto linked

```
sudo ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin
```
# 7. Restart Apache

```
sudo systemctl restart apache2
```
# 8. Access Restart EC2

```
http://YOUR_PUBLIC_IP/phpmyadmin
```


**We have installed all the necessary software required. Now we will begin setting up the environment.**


---

# 1. Setting Up Mysql As Root

```
    sudo mysql
```
# 2. Create the user and grant permissions

Run These commands inside Mysql Prompt To Create a User To Logging into Mysql 

```
CREATE USER 'laraveluser'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON *.* TO 'laraveluser'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;

```
**Replace laraveluser with your username password by your password**

**This command grants full permissions to the user.**

- **ALL PRIVILEGES:** Full rights (create, update, delete, drop, etc.)
- **ON *.*:** Applies to all databases (`*`) and all tables (`*`)
- **WITH GRANT OPTION:** Allows this user to grant privileges to other users.

⚠️ **Warning:**  
Giving `ALL PRIVILEGES` + `GRANT OPTION` makes this user **as powerful as root**.  
For Laravel projects, this is usually **too much** and not recommended in production.


---

## Cloning A Test Project For This ##

**Note Wherever You ARe In The Linux Directory navigate to /var/www/html/ to proceed furthur**
**For Refference My Project Name is test repo will be using the name in multiple places**

```
sudo git clone  https://your_username@github.com/username/test-repo.git
```
# 1. Providing Ownership For This

```
sudo chown -R ubuntu:www-data /var/www/html/test-repo
```

 This Means change ownership of files/folders Recursively For the following Directory
 with username **ubuntu**  this was created while choosing our ec2 OS as **Ubuntu Os**
 **www-data** Refers To The Apache Nginx Web Server 

 # 2. Providing File Permissions 

 ```
 sudo chmod -R 775 /var/www/html/test-repo
 sudo chmod -R 777 /var/www/html/test-repo/storage
 sudo chmod -R 777 /var/www/html/test-repo/bootstrap/cache
 ```

 This basically Provides Read Write Execute Permission To Owner,Group 

 # 2. Installing Composer 

  Navigate to https://getcomposer.org/download/

There Is A Specific Set oF Commands for composer setup refer to this website before
executing the below commands


```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'c8b085408188070d5f52bcfe4ecfbee5f727afa458b2573b8eaaf77b3419b0bf2768dc67c86944da1544f06fa544fd47') { echo 'Installer verified'.PHP_EOL; } else { echo 'Installer corrupt'.PHP_EOL; unlink('composer-setup.php'); exit(1); }"
php composer-setup.php
php -r "unlink('composer-setup.php');"

sudo mv composer.phar /usr/local/bin/composer
```
# 3. Navigate to The Project Path

when you are inside /var/www/html/test-repo

Copy the .env.example to .env file

using 

```
cp .env.example .env

```
# 4. Run Composer Install  commands for new Project setup

**You might get errors while running composer commands due to a missing project dependency or a missing PHP extension.  You will need to fix these issues in order to proceed.**

# 5. Setting Up The MySQL Database

We have already set up phpMyAdmin previously. If we want, we can create the database there, but there is a better way.

Run MySQL as root user or a particular user:

```
sudo mysql 

CREATE DATABASE my_database;
CREATE USER 'mytestapp'@'localhost' IDENTIFIED BY 'mytestapp';
GRANT ALL PRIVILEGES ON my_database.* TO 'mytestapp'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
```

Replace `my_database` with your database.

This creates a new MySQL user with:

- **Username:** mytestapp  
- **Host:** localhost (user can connect only from the same server)  
- **Password:** mytestapp  

`GRANT ALL PRIVILEGES ON my_database.* TO 'mytestapp'@'localhost' WITH GRANT OPTION;`

# 6. Setting Up the `.env` File

After creating your database and MySQL user, you need to update your Laravel `.env` file with the correct database credentials.

First, open the `.env` file using the nano editor:



Inside the file, update the following lines with your database details:


```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=my_database
DB_USERNAME=mytestapp
DB_PASSWORD=mytestapp
```

---

The Important part Is Coming UP Probaly the most important

For studying Apache2 configuration, refer to **Apache2Docs.md**.

Here are some generic commands used to enable your site for viewing on a webpage with proper navigation.  
For a more detailed explanation, you can refer to **Apache2Docs.md**.


## Enabling Virtual Host Apache config to navigate the user site 

 Go To /etc/apache2 for naviagtion of User directory

- apache2.conf
- conf-available
- conf-enabled
- envvars
- magic
- mods-available
- mods-enabled
- ports.conf
- sites-available
- sites-enabled

We Will Use **mods-available**  , **mods-enabled** ,**sites-available** ,**sites-enabled**

# Apache2 Configuration Guide

## Understanding Apache2 Default Configuration

Inside the Apache2 directory, most folders contain **default configuration files** that should not be modified directly.  
These default configs help Apache run smoothly and support multiple applications on the same server.

---

## 🎯 Objective

We will create **new configuration files** for each website or application we host.  
This ensures:

- Each project is isolated  
- No conflicts between apps  
- No accidental breakage of the default Apache setup  

---

## 🚫 Do NOT Modify Default Apache Config

The default Apache configuration file is:

/etc/apache2/sites-available/000-default.conf

This file controls the **Apache default website**, which loads its content from:


**Never edit this file.**  
Changes made here will affect everything inside `/var/www/html` and can break the default Apache behavior.

---

## ✔️ Correct Approach — Create New Site Configurations

Instead of modifying the default file, each project or application should have **its own configuration file** inside:


Navigate to 
/etc/apache2/sites-available/

Run

```
sudo nano test-repo.conf
```

Keep Configuration name Same As project name for easy understanding

Copy paste this Configuration

```
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    ServerName YOUR_PUBLIC_IP_OR_DOMAIN

    DocumentRoot /var/www/html/test-repo/public

    <Directory /var/www/html/test-repo/public>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/laravel-error.log
    CustomLog ${APACHE_LOG_DIR}/laravel-access.log combined
</VirtualHost>

```

Save and Exit From The File

```
sudo a2ensite test-repo.conf
```
Reload apache Server

```
sudo systemctl reload apache2
```
Do Mod Rewrite

```
sudo a2enmod rewrite
```

Next Go To /etc/apache2/mods-available/

```
sudo ln -s /etc/apache2/mods-available/rewrite.load /etc/apache2/mods-enabled/rewrite.load
```


Reload and Restart the server once more

```
sudo systemctl reload apache2
sudo systemctl restart apache2
```

Your Website now should be up and running with t he active site 

navigate your website  with the ip address provided by your provider 

Ex 

```
http://YOUR_IP/
```

**Note that each time you made changes to the existing configuration on 
/sites-available or sites enabled you  need to reload or restart your apache server 
configuration**

**If that doesnt work edit the config file in sites available and go through the steps one more time**

# Installing Nodejs npm for New Laravel Dependencies

```
sudo apt install nodejs npm - y
```
check the version on node and npm with -v flag

Later navigate to the project folder 
and do the following

```
npm install
npm run build
```
npm run build is to build the assets in the production site we need to run this command each time
we make a change in the code we need build the frontend assets otherwise The UI will be broken


## Conclusion

These steps mentioned are more than enough to build and deploy a site in production 
Some Md files will be added later for Refference if i find any update later 

---





 


















