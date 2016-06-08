First steps
-----------

```
$ heroku create --buildpack https://github.com/mbuchetics/heroku-buildpack-nodejs-grunt.git
$ heroku buildpacks:add --index 1 https://github.com/heroku/heroku-buildpack-python.git
$ heroku addons:add heroku-postgresql
$ heroku addons:add heroku-redis
$ heroku config:set SECRET_KEY='<your secret key here>'
$ heroku config:set ALLOWED_HOSTS='<your hosts here>'
```

> :warning: Heroku's storage is volatile. This means that all instances of your application will have separate disks and will lose all changes made to the local disk each time the application is restarted. The best approach is to use cloud storage such as [[Amazon S3|Storage: Amazon S3]].

Deploy
------

```
$ git push heroku master
```

Prepare the database
--------------------
    
```
$ heroku run python manage.py migrate
```