Installation
------------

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
   $ pip install -e .
   ```
   (For production use `python setup.py install` instead.)

4. Prepare the database:

   ```
   $ saleor syncdb
   ```

   `saleor` is a shortcut for running `python manage.py` so you can use it to execute all management commands.

5. Install front-end dependencies.

   :warning: This step requires that you have Node.js installed. On Debian and Ubuntu systems you will also need to install the `nodejs-legacy` package.

   ```
   $ npm install
   $ ./node_modules/.bin/bower install 
   ```
   
6. Prepare assets:

  ```
  $ ./node_modules/.bin/grunt
  ```

Tests
-----

To run the test suite use:

```
$ python setup.py test
```

or:

```
$ py.test
```