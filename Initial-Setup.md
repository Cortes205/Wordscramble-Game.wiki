# Wordscramble game setup

## Things You Will Need

- [Docker](https://www.docker.com/)
- [Nginx & MySql Docker Environment](https://github.com/Cortes205/Nginx-Sql-Docker-Env)
    - You can follow [this setup guide](https://github.com/Cortes205/Nginx-Sql-Docker-Env/wiki/Setup)
- [Git](https://git-scm.com/)

## Project Directory

- Run your docker containers if they are not running already!
- On your local computer, `cd` into the `vhosts` directory of the docker project directory
- You can clone this project by using `git clone https://github.com/Cortes205/Wordscramble-Game.git`, or by downloading it manually as a zip file
- Run the following commands:
    - `cd Wordscramble-Game`
    - `cp Wordscramble.com.conf ../../nginx/conf.d/`
- The previous will copy the server configuration file for the nginx server to recognize the web app, and where to retrieve the files
- Next, open your docker `app` container's terminal
    - If you want to open it in your local terminal as opposed to the docker app, just type the command `docker exec -it app bash`
- Run the following commands in the docker terminal:
    - `cd Wordscramble-Game`
    - `chown -R $(whoami):www-data`
- The previous will allow nginx and php-fpm servers to read your website's files

## App & Database Configuration

- On your local terminal, in the `Wordscramble-Game` directory, run `cp .env.example .env`
    - There is no need to modify the `.env` file (unless you want to) as it has the right configurations for the app and db
- Next, you will need to login to [phpMyAdmin](http://phpmyadmin.localhost:8080), as `root` with the password `secretpassword` (unless you changed it)

<img width="242" height="262" alt="Screenshot 2025-10-31 at 20 32 50" src="https://github.com/user-attachments/assets/c89bf981-dcea-4a1e-93f2-d6eb0397d8d0" />

- On the left sidebar, you will need to create a new database (with the default configurations) named db_words
- After, in the docker terminal, in the Wordscramble-Game directory, run the following commands:
    - `npm install`
    - `npm run build`
    - `composer install`
    - `php artisan optimize`
    - `php artisan migrate`
- Afterwards, in [phpMyAdmin](http://phpmyadmin.localhost:8080), you should see that `db_words` has some tables!
- Success!! The app is configured and ready to use! [Wordscramble Game](http://wordscramble.com.localhost:8080)

## Customization

- [Laravel Docs](https://laravel.com/docs/12.x)
- [Vue Docs](https://vuejs.org/guide/introduction)
