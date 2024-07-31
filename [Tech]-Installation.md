# Prérequis
- [Git](https://git-scm.com/downloads)
- [PHP](https://windows.php.net/download/)
- [Composer](https://getcomposer.org/Composer-Setup.exe)

# Installation
Pour installer le projet, il suffit de suivre les étapes suivantes:

- 15 minutes seront nécessaires si vous partez de zéro

- 5 minutes seront nécessaires si votre environnement est déjà configuré avec PHP et Composer

### Installer php 8.1

```bash
Linux: sudo apt install php
windows : https://windows.php.net/download/
```
> [!WARNING]
> Prendre une version Stable **"VS16 x64 Thread Safe"** en fichier **".Zip"**

> [!NOTE] 
> Pour Windows: Suivre les étapes de l'installation de php sur votre machine de [geeksforgeeks](https://www.geeksforgeeks.org/how-to-install-php-in-windows-10/)

-----

### Installer composer
```bash	
Linux: sudo apt install composer
windows : https://getcomposer.org/Composer-Setup.exe
```
> [!NOTE] 
> Pour Windows: Suivre les étapes de l'installateur normalement 

-----

# Mise en route de l'application 

Ouvrerez votre terminal de commande, copier est collé les éléments ci-dessous dedans  

```bash
git clone https://github.com/alexcaussades/ivatrac.git
cd Gestion_biogaz
composer install
php -r "file_exists('.env') || copy('.env.example', '.env');"
php artisan key:generate
php artisan migrate
php artisan serve
````