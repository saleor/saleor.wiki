Usage
-----

1. Use `django-admin.py` to start a new project using Saleor as template:

   ```
   $ django-admin.py startproject \
   --template=https://github.com/mirumee/saleor/archive/master.zip myproject
   ```

2. Enter the directory:

   ```
   $ cd myproject/
   ```

3. Install it in development mode:

   ```
   $ python setup.py develop
   ```
   (For production use `python setup.py install` instead.)

4. Prepare the database:

   ```
   $ saleor syncdb
   ```

   `saleor` is a shortcut for running `python manage.py` so you can use it to execute all management commands.

5. Install frontend dependencies:

   ```
   $ npm install
   $ ./node_modules/.bin/bower install 
   ```
   
6. Prepare assets:

  ```
  $ ./node_modules/.bin/grunt
  ```

Convenience utils
-----------------

There is a shortcut to ``python manage.py`` command. Just use ``saleor``.


Tests
-----

To run the test suite use `./setup.py test` or `pytest`.