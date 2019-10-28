# Documentation

## Installation

### Preparation

* Docker
  * Run containers `docker-compose up -d`
  * Start bash for php-fpm - `docker-compose exec php-fpm bash`
* Local
  * Clone project `git clone git@github.com:xeurun/gameofkingsbot.git`
  * Install composer `https://getcomposer.org/`

### Setting 

* Make `.env` file from `.env.dist` `cp .env.dist .env`
* Edit `.env` file, set next params:
  * `ADMIN_ID` - admin id
  * `API_KEY` - bot api key
  * `BOT_USERNAME` - bot name (example `@gameofkingsbot`)
  * `HOOK_URL` - absolute url to your hook
  * `CERT_PATH` - **(optional)** certificate path for bot (https://core.telegram.org/bots/self-signed)
  * `DATABASE_URL` - dsn connection to database
* Load dependency
  * For docker `docker-composer run --rm composer install`
  * For local `composer install`
* Create database `bin/console doctrine:database:create`
* Create database schema `bin/console doctrine:schema:update --force`
* Load migration `bin/console doctrine:migration:migrate`
* Set hook, open <your domain>/hook/set

### Debug

Default common log
```
TelegramLog::initErrorLog('php://stderr');
TelegramLog::initDebugLog('php://stdout');
TelegramLog::initUpdateLog('php://stdout');
```

Debug fake requests
* /hook/fake/message
* /hook/fake/command
* /hook/fake/callback