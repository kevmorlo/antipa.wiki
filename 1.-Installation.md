## Prérequis
- Composer (Laravel)
- Node
- Apache
- PHP version 8.2 ou plus récente
- MySQL ou MariaDB

## Installation
1. Clonez le dépôt 
```bash
git clone git@github.com:kevmorlo/antipa.git
```
2. Installez les dépendances :
```bash
composer install
npm install
```
3. Configurez l'environnement :
```bash
cp .env.example .env
```
4. Ajoutez une clé de chiffrement à votre application :
```bash
php artisan key:generate
```
5. Migrez la base de données et les Seeders : 
```bash
php artisan migrate --seed
```
6. Lancez l'application ainsi que votre environnement web:
```bash
php artisan serve
npm run dev
```