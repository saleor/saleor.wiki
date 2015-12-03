Installation
------------

1. Clone the repository (or use your fork):

   ```
   $ git clone https://github.com/mirumee/saleor.git
   ```

2. Enter the directory:

   ```
   $ cd saleor/
   ```

3. Install all dependencies:

   ```
   $ pip install -r requirements.txt
   ```

4. Prepare the database:

   ```
   $ python manage.py migrate
   ```

5. Install front-end dependencies.

   > :warning: This step requires that you have Node.js installed. On Debian and Ubuntu systems you will also need to install the `nodejs-legacy` package.

   ```
   $ npm install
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