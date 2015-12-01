Storing assets on Amazon S3
---------------------------

Set the following environment variables to use S3 to store and serve media files:

```
AWS_ACCESS_KEY_ID='<your key id>'
AWS_SECRET_ACCESS_KEY='<your access key>'
AWS_MEDIA_BUCKET_NAME='<your bucket name>'
```

Saleor supports serving static files through [WhiteNoise](https://warehouse.python.org/project/whitenoise/) by default. 

If you intend to use S3 for your static files as well, set this additional environment variable:
    
```
AWS_STATIC_BUCKET_NAME='<your bucket name>'
```
