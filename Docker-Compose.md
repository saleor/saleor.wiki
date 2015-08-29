## Local prerequisites

Docker and [docker-compose](https://docs.docker.com/compose/install/) is required to be installed. 

## Usage 

1. Build and run `Saleor` with Compose
    ```
    $ docker-compose up
    ```

2. Prepare the database
    ```
    $ docker-compose run web saleor migrate
    $ docker-compose run web saleor populatedb --createsuperuser
    ```
By default, the application is configured to listen on port `8000`.