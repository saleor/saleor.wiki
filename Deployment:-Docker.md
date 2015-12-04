## Local prerequisites

You will need to install Docker and [docker-compose](https://docs.docker.com/compose/install/) before performing the following steps.

## Usage 

1. Build `Saleor` with `docker-compose`
    ```
    $ docker-compose build
    ```

2. Prepare the database
    ```
    $ docker-compose run web python manage.py migrate
    $ docker-compose run web python manage.py populatedb --createsuperuser
    ```
    The `--createsuperuser` switch creates an admin acccount for `admin@example.com` with the password set to `admin`.

3. Install front-end dependencies
    ```
    $ docker-compose run web npm install
    $ docker-compose run web grunt
    ```

4. Run `Saleor`
    ```
    $ docker-compose up
    ```

By default, the application is configured to listen on port `8000`.