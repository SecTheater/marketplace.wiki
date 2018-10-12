
## Installation Steps

### 1. Require the Package

After creating your new Laravel application you can include the marketplace package with the following command: 

```bash
composer require sectheater/marketplace:dev-master
```

### 2. Add the DB Credentials & APP_URL

Next make sure to create a new database and add your database credentials to your .env file:

```
DB_HOST=localhost
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret
```

You will also want to update your website URL inside of the `APP_URL` variable inside the .env file:

```
APP_URL=http://localhost:8000
```

### 3. Getting Your Environment Ready.

#### Just Run The following command.


```bash

 php artisan sectheater-market:install     
 
 ```

##### Command Interpretation
- The command just publishes the marketplace's config, migrations,helpers and seeder.

Notice : You may need to run the autoload composer command to reload the changes.

```
 composer dump-autoload -o 
```
Another Notice : Don't forget to delete the default users table migration, as marketplace ships with a default one as well.

