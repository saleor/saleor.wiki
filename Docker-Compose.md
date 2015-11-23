## Local prerequisites

Docker and [docker-compose](https://docs.docker.com/compose/install/) is required to be installed. 

## Usage 

1. Build `Saleor` with Compose
    ```
    $ docker-compose build
    ```

2. Prepare the database
    ```
    $ docker-compose run web python manage.py migrate
    $ docker-compose run web python manage.py populatedb --createsuperuser
    ```

3. Install front-end dependencies
    ```
    $ docker-compose run web npm install
    $ docker-compose run web bower install
    $ docker-compose run web grunt
    ```

4. Run `Saleor`
    ```
    $ docker-compose up
    ```

By default, the application is configured to listen on port `8000`.