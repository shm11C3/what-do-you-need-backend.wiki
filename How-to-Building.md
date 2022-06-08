# Building a Development Environment
## Required
- git  
- MySQL database in local environment
- Auth0 account

## Setup
Please clone the repository.
```
$ git clone https://github.com/shm11C3/strn-backend.git
```
**Ubuntu Server only**  
docker & docker-compose will be installed and git will be configured.
```
$ ./init.sh
```
Please reload the terminal.
```
$ exit
```
Building docker
```
$ docker-compose up -d --build
```
Entering app container
```
$ docker-compose exec app bash
```
Setup Laravel
```
# composer install && \
 cp .env.example .env && \
 cp .env.example .env.testing && \
 php artisan key:generate && \
 php artisan storage:link
```
Edit `.env.testing` & `.env` to suit your local environment
```
# php artisan migrate
```
Make DB seed
```
# php artisan db:seed
```

***

If you want to delete the container completely
```
$ docker-compose down --rmi all --volumes
```

***

If log permission error occurs, please change the owner of `app/storage` to `www-data`.
