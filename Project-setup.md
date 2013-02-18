1. Clone
1. run ``./setup.py develop``
1. develop

There is a shortcut to ``python manage.py`` command. Just use ``saleor``.

To enable warnings about invalid html5 in development server install ``tidy`` in version that can deal with html 5 from [here](https://github.com/w3c/tidy-html5#building-the-tidy-command-line-tool) and set ``WARN_ABOUT_INVALID_HTML5_OUTPUT=True`` in settings. It will print warnings in your ``runserver`` console.