# Build(Ubuntu20.04 only)
### required
- git  

***
### Setup
Please clone the repository.
```
$ git clone https://github.com/shm11C3/strn-backend.git
```
docker & docker-compose will be installed.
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
 php artisan key:generate && \
 php artisan storage:link
```
Edit the .env to suit your local environment
```
# php artisan migrate
```
Make DB seed
```
# php artisan db:seed
```