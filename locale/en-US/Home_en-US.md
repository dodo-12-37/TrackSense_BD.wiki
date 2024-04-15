# Database Installation Guide

On this page, you will find the procedure for installing the online database on your server.

## Required Hardware

- A web server on SmarterASP.NET
- A script.sql file containing the database creation script
- Internet access

## Installation

To install the database, you need to log in to your SmarterASP.NET account and access your database. You can access your database by clicking on "Control Panel" on your account's homepage:

![controlPanel](./images/controlPanel.png)

You will be taken to a page that looks like this; click on "Databases" and select the type of your database:

![databases](./images/databases.png)

Next, click on "Restore Database" to access your database:

![Restore Database](./images/restore.png)

You can then select the script.sql file for creating the database and click "Upload," then click "Restore" to install the database:

![upload_store](./images/upload_store.png)

## Managing the Database with phpMyAdmin

You can manage your database with phpMyAdmin. To access it, click on "phpMyAdmin" in the "Databases" tab of your SmarterASP.NET account:

![phpMyAdmin](./images/phpMyAdmin.png)

To log in to phpMyAdmin, use the login information for your database, which you can find in the "Databases" tab of your SmarterASP.NET account. Replace "YOUR_DB_PASSWORD" with your database password:

![connexion](./images/connexion.png)

You can then manage your database with phpMyAdmin in your web browser:

![phpMyAdmin login](./images/phpMyAdminLogin.png)
