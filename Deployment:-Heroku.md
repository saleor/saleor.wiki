First steps
-----------

```
$ heroku create --buildpack https://github.com/ddollar/heroku-buildpack-multi.git
$ heroku addons:add heroku-postgresql
$ heroku addons:add heroku-redis
$ heroku config:set SECRET_KEY='<your secret key here>'
$ heroku config:set ALLOWED_HOSTS='<your hosts here>'
```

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